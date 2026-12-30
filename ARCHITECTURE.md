# Orchee — System Architecture

This document defines the architecture for **Orchee**, a lightweight container orchestrator built in Go.

---

## 1. High-Level Overview

Orchee follows a classic **Control Plane / Worker Node** architecture communicating over **gRPC**.

```text
                       ┌──────────────────────┐
                       │      orcheectl       │ (CLI Client)
                       └──────────┬───────────┘
                                  │ gRPC (SubmitWorkload, StopWorkload, GetClusterStatus)
                                  ▼
┌──────────────────────────────────────────────────────────────────────┐
│                            CONTROL PLANE                             │
│                                                                      │
│  ┌──────────────┐   ┌──────────────────┐   ┌──────────────────────┐  │
│  │ gRPC Server  │◄─►│   State Store    │◄─►│  Scheduler           │  │
│  │              │   │ (In-Mem + Mutex) │   │ (Least-Loaded + Fit) │  │
│  └──────┬───────┘   └────────▲─────────┘   └──────────────────────┘  │
│         │                    │                                       │
│         │           ┌────────┴─────────┐   ┌──────────────────────┐  │
│         │           │ Heartbeat Monitor│   │ Self-Healing         │  │
│         │           │ (Sub-sec detect) │──►│ Reconciler Loop      │  │
│         │           └──────────────────┘   └──────────────────────┘  │
└─────────┼──────────────────────────┼─────────────────────────────────┘
          │ gRPC (Register,          │ gRPC (RunContainer,
          │ Heartbeat, ReportStatus) │ StopContainer)
    ┌─────┴───────────────┐    ┌─────┴───────────────┐
    ▼                     ▼    ▼                     ▼
┌──────────────────────────────┐  ┌──────────────────────────────┐
│        WORKER NODE 1         │  │        WORKER NODE 2         │
│  ┌────────────────────────┐  │  │  ┌────────────────────────┐  │
│  │ Worker Agent (gRPC)    │  │  │  │ Worker Agent (gRPC)    │  │
│  │ + Heartbeat Goroutine  │  │  │  │ + Heartbeat Goroutine  │  │
│  │ + Process Watcher      │  │  │  │ + Process Watcher      │  │
│  └───────────┬────────────┘  │  │  └───────────┬────────────┘  │
│              ▼               │  │              ▼               │
│  ┌────────────────────────┐  │  │  ┌────────────────────────┐  │
│  │ Container Runtime (Go) │  │  │  │ Container Runtime (Go) │  │
│  │ • Namespaces (UTS,PID, │  │  │  │ • Namespaces (UTS,PID, │  │
│  │   Mount)               │  │  │  │   Mount)               │  │
│  │ • cgroups v2 (CPU/Mem) │  │  │  │ • cgroups v2 (CPU/Mem) │  │
│  └────────────────────────┘  │  │  └────────────────────────┘  │
└──────────────────────────────┘  └──────────────────────────────┘
```

---

## 2. Core Components

### 2.1 Container Runtime (`pkg/runtime`)
The runtime isolates processes directly using Linux kernel primitives without relying on Docker or `runc`.

- **Process Isolation (Namespaces):**
  - `CLONE_NEWUTS`: Gives the container its own hostname (set to the container ID).
  - `CLONE_NEWPID`: Isolates the process tree so the container's main process runs as PID `1`.
  - `CLONE_NEWNS`: Isolates mount points so the container has its own root filesystem (`pivot_root`) and private `/proc` mount.
- **Per-Container Filesystem:** All containers share `./rootfs` as a read-only overlayfs lower layer. Each gets its own writable layer in `/var/lib/orchee/<node_id>/<container_id>/{upper,work,merged}`, so one container cannot change another's files.
- **Re-exec Pattern:**
  1. The parent process creates the cgroup, writes its limits, and opens the cgroup directory.
  2. The parent spawns `/proc/self/exe child <args>` with `Cloneflags`, `UseCgroupFD`/`CgroupFD`, and `Pdeathsig: SIGKILL` set. The child is inside its cgroup from its first instruction.
  3. The child process, in this order: makes all mounts private (`MS_REC|MS_PRIVATE` on `/`), mounts the overlay, sets the hostname, mounts `/proc` at `merged/proc`, calls `pivot_root`, changes to `/`, detaches and removes the old root, and calls `syscall.Exec` to replace itself with the user's target binary.
  4. If setup fails, the child prints the failing step and exits with code `125`.
- **Lifetime:** One goroutine per container calls `runtime.LockOSThread()`, starts the child, and blocks in `cmd.Wait()`. The lock is required because `Pdeathsig` fires when the parent *thread* exits. If the worker is killed, the kernel kills its containers too.
- **Stopping:** Send `SIGTERM`, wait 5 seconds, then send `SIGKILL`. A container's main process is PID 1, which ignores `SIGTERM` unless it installs a handler.
- **Resource Quota Enforcement (cgroups v2):**
  - Each container gets a dedicated directory: `/sys/fs/cgroup/orchee/<node_id>/<container_id>/`. Including the node ID keeps several workers on one machine from colliding.
  - **Controllers:** `+cpu +memory` must be written to `cgroup.subtree_control` at every level above the container: `/sys/fs/cgroup`, `orchee/`, and `orchee/<node_id>/`.
  - **Memory Limit:** Written to `memory.max` (in bytes, e.g., `67108864` for 64MB). `memory.swap.max` is set to `0` so the process cannot swap instead. If exceeded, the Linux OOM killer terminates the container process. After exit, the worker reads `oom_kill` from `memory.events` to report the reason.
  - **CPU Quota:** Written to `cpu.max` (format: `$MAX $PERIOD`, e.g., `50000 100000` for 50% of one CPU core).
  - **Process Assignment:** The container is started inside the cgroup with `CgroupFD`, so it never runs without limits.

### 2.2 gRPC Control Plane (`pkg/controlplane` & `api/proto`)
The Control Plane is the brain of the cluster.

- **Protobuf Services:**
  - `ControlPlaneService` (exposed by Control Plane):
    - `RegisterNode(NodeInfo) -> RegisterResponse`
    - `SendHeartbeat(HeartbeatRequest) -> HeartbeatResponse` (request: status of every container on the node; response: container IDs to stop, and whether to re-register)
    - `ReportStatus(ContainerStatus) -> ReportStatusResponse` (sent immediately when a container starts or exits)
    - `SubmitWorkload(WorkloadSpec) -> WorkloadResponse`
    - `StopWorkload(WorkloadID) -> StopWorkloadResponse`
    - `GetClusterStatus(Empty) -> ClusterStatus`
  - `WorkerService` (exposed by each Worker Node):
    - `RunContainer(ContainerSpec) -> ContainerResponse` (returns once accepted; the result arrives through `ReportStatus`; repeating a container ID has no effect)
    - `StopContainer(ContainerID) -> StopResponse`
- **State Store:**
  - Thread-safe in-memory store (`sync.RWMutex`) tracking:
    - **Nodes:** ID, instance ID (new each time the worker starts), address, status (`HEALTHY`, `UNHEALTHY`), last heartbeat (control plane's clock), total and reserved resources.
    - **Workloads / Containers:** ID, desired state (`RUNNING`, `STOPPED`), actual state (`PENDING`, `RUNNING`, `COMPLETED`, `FAILED`, `STOPPED`), assigned node ID, current attempt, restart count, restart policy, last exit code and reason, resource limits (CPU, Memory).
  - **Attempts:** Each launch increments the attempt number and uses container ID `<workload_id>-<attempt>`. Reports from older attempts are ignored.
  - **Restart Policy:** `on-failure` (default), `always`, or `never`. Exit code 0 under `on-failure` or `never` means `COMPLETED`.
- **Scheduler:**
  - Selects the least-loaded `HEALTHY` worker node that has enough available CPU/Memory capacity. If none fits, the workload stays `PENDING` and is retried.
  - Reserves the resources in the same locked step as the choice, and releases them when the attempt ends.
  - Node capacity comes from the worker's `--cpu` and `--mem` flags, because several workers on one machine would otherwise each report the whole machine.

### 2.3 Sub-Second Failure Detection & Self-Healing
This directly powers the resilience and sub-second failure detection guarantees.

- **Node-Level Heartbeats:**
  - Each Worker runs a dedicated goroutine sending a lightweight gRPC `SendHeartbeat` every **250ms**.
  - The Control Plane runs a **Heartbeat Monitor goroutine** ticking every **50ms**.
  - If a node's `LastHeartbeat` exceeds **750ms** (3 missed beats), the node is marked `UNHEALTHY`. Detection therefore takes about 500-800ms from the crash, plus network and scheduling delay.
- **Container-Level Process Monitoring:**
  - On each Worker, every running container is watched by a dedicated goroutine calling `cmd.Wait()`.
  - The moment a container exits unexpectedly (crash, `SIGKILL`, or cgroup OOM kill), the watcher detects it in **milliseconds** and immediately calls `ReportStatus`. The next heartbeat repeats the status in case that call fails.
- **Self-Healing Reconciliation Loop:**
  - Runs continuously in the Control Plane (triggered immediately via a Go channel on failure events, plus a **250ms** tick as a safety net).
  - Compares **Desired State** vs. **Actual State**:
    1. **Container Crashed on Healthy Node:** If the restart policy allows it, restarts the container on the same node and increments `RestartCount`. The first restart is immediate, then waits 1s, 2s, 4s, and so on up to 30s. After `MaxRestarts` (default 5) it stays `FAILED`.
    2. **Worker Node Failed:** Marks all containers on that node as `FAILED` and immediately reschedules them onto remaining `HEALTHY` worker nodes. This does not count towards `MaxRestarts`.
    3. **Failed Node Returns:** The heartbeat response lists containers that no longer belong on that node, and the worker stops them.
    4. **Worker Restarts Quickly:** If a known node registers with a new instance ID, its old containers are marked `FAILED` at once, even if no heartbeat was missed.
    5. **`RunContainer` Times Out:** The attempt is marked `FAILED` and a new one starts. If the old one did start, rule 3 stops it.

### 2.4 Known Limitations (v1)
- State is in memory. If the control plane restarts, workloads are lost, and workers stop their containers after re-registering.
- During a network partition, a workload can briefly run on two nodes.
- Containers share the host's network and run as real root. Do not run untrusted code.
- gRPC traffic is not encrypted or authenticated.

---

## 3. Multi-Node Testing Strategy (Local Development)
To demonstrate a multi-node cluster on a single machine (or Linux VM):
- Run 1 `control-plane` process on `:50051`.
- Run 2 or 3 `worker` processes on `:50052`, `:50053`, `:50054` with unique `--node-id` flags (e.g., `worker-1`, `worker-2`) and explicit `--cpu` and `--mem` capacity.
- Kill `worker-1` (`kill -9 <pid>`) to watch the Control Plane detect the failure in < 1 second and reschedule its containers to `worker-2`.
- Check that the old container on `worker-1` is gone.
- Record the final demo on 2-3 VMs, so that "multi-node" is literally true. Run the benchmark on one machine, so that all timestamps share a clock.