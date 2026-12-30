# TODOS.md — Orchee Build Plan

Work through these stages sequentially with Claude Code. Do not move to the next stage until the current stage compiles and passes its tests.

---

## Stage 0: Project Scaffolding & Linux Environment Setup
- [ ] Initialize Go module (`go mod init github.com/<your-username>/orchee`).
- [ ] Create the directory structure defined in `CLAUDE.md` (`api/proto`, `cmd/`, `pkg/`, `scripts/`).
- [ ] Create `Makefile` with targets: `proto`, `build`, `test`, `test-root`, `clean`.
- [ ] Create `scripts/setup-rootfs.sh` to download and extract a minimal Alpine Linux minirootfs into `./rootfs/`.
- [ ] Verify Linux environment has kernel 5.7+, cgroups v2 mounted at `/sys/fs/cgroup`, overlayfs, and `protoc` installed.
- [ ] Add GitHub Actions CI that runs `go vet`, the build, and `go test -race ./...`.

## Stage 1: Standalone Container Runtime (Namespaces)
- [ ] Implement the `/proc/self/exe` re-exec pattern in `pkg/runtime/container.go`.
- [ ] Configure Linux namespaces (`CLONE_NEWUTS`, `CLONE_NEWPID`, `CLONE_NEWNS`) in `SysProcAttr`.
- [ ] Inside the child process: make mounts private, mount the per-container overlay, set the hostname, mount `/proc`, `pivot_root`, and `chdir("/")`, in the order given in `ARCHITECTURE.md` 2.1.
- [ ] Execute a target command (e.g., `/bin/sh -c "hostname && ps aux"`) and verify PID 1 isolation.
- [ ] Set `Pdeathsig` and lock the OS thread that starts and waits on the container.
- [ ] Implement stop: `SIGTERM`, 5s grace period, then `SIGKILL`.
- [ ] Remove the container's overlay directory on exit, and check that no container mounts are visible on the host.
- [ ] Add a `TestMain` that handles the `child` argument. Under `go test`, `/proc/self/exe` is the test binary, so the re-exec fails without it.
- [ ] Write a basic CLI wrapper or integration test (`make test-root`) to verify isolation.
- [ ] Test: a file written in one container is not visible in another or in `./rootfs`.
- [ ] Test: `kill -9` on the parent process also ends the container.
- [ ] Test: stopping `/bin/sleep 1000` succeeds after the grace period.

## Stage 2: Resource Quota Enforcement (cgroups v2)
- [ ] Implement `pkg/runtime/cgroups.go` to manage `/sys/fs/cgroup/orchee/<node_id>/<container_id>`.
- [ ] Enable `cpu` and `memory` controllers in `cgroup.subtree_control` at all three levels: `/sys/fs/cgroup`, `orchee/`, and `orchee/<node_id>/`.
- [ ] Enforce memory limits by writing to `memory.max` and setting `memory.swap.max` to `0`.
- [ ] Enforce CPU limits by writing to `cpu.max` (e.g., `50000 100000` for 50% CPU).
- [ ] Start the container inside its cgroup with `UseCgroupFD`/`CgroupFD`.
- [ ] Implement cleanup to remove the cgroup directory after the container exits, and leftovers for this node at worker startup.
- [ ] Write a test that allocates memory beyond `memory.max` and verifies the kernel OOM-kills the container by checking `oom_kill` in `memory.events`.

## Stage 3: gRPC API & Protobuf Definitions
- [ ] Define `api/proto/orchee.proto` with:
  - `ControlPlaneService`: `RegisterNode`, `SendHeartbeat`, `ReportStatus`, `SubmitWorkload`, `StopWorkload`, `GetClusterStatus`.
  - `WorkerService`: `RunContainer`, `StopContainer`.
- [ ] Create `scripts/gen-proto.sh` and generate Go protobuf/gRPC code.
- [ ] Define shared internal domain models in `pkg/models/types.go`, including attempt number, restart policy, exit code, exit reason, and the `COMPLETED` and `STOPPED` states.

## Stage 4: Control Plane Core & Worker Agent
- [ ] Implement thread-safe in-memory state store in `pkg/controlplane/store.go` (`sync.RWMutex`).
- [ ] Implement a scheduler in `pkg/controlplane/scheduler.go` (selects the least-loaded healthy node that fits, and reserves its resources in the same locked step).
- [ ] Implement Control Plane gRPC server in `pkg/controlplane/server.go` and entrypoint `cmd/control-plane/main.go`.
- [ ] Implement Worker Agent gRPC server in `pkg/worker/agent.go` and entrypoint `cmd/worker/main.go` with flags `--node-id`, `--port`, `--control-plane`, `--cpu`, `--mem`.
- [ ] Connect Worker Agent to `pkg/runtime` so `RunContainer` spawns a real isolated container in a goroutine, and send `ReportStatus` when it starts or exits.
- [ ] Build `cmd/orcheectl/main.go` CLI with commands: `submit`, `stop`, `status`, `nodes`.
- [ ] End-to-end test: start Control Plane + 1 Worker, submit a workload via `orcheectl`, verify it runs, and verify that `/bin/sleep 5` ends as `COMPLETED` and is not restarted.
- [ ] Run `go test -race ./...` from this stage onwards, including a test that submits many workloads at once and checks no node is over-committed.

## Stage 5: Sub-Second Heartbeats & Self-Healing
- [ ] Add a heartbeat goroutine in `pkg/worker/heartbeat.go` sending `SendHeartbeat` every **250ms** (including active container statuses).
- [ ] Extend the per-container `cmd.Wait()` goroutine to report crashes immediately, with exit code and reason.
- [ ] Add a Heartbeat Monitor goroutine in `pkg/controlplane/monitor.go` checking every **50ms** and marking nodes `UNHEALTHY` if silent for > **750ms**.
- [ ] Add a Self-Healing Reconciler in `pkg/controlplane/reconciler.go`:
  - Trigger it through a channel on failure events, with a 250ms tick as a safety net.
  - Automatically restart crashed containers on healthy nodes, following the restart policy, backoff, and `MaxRestarts`.
  - Reschedule containers from `UNHEALTHY` nodes onto `HEALTHY` nodes.
  - Ignore status reports from old attempts.
  - Stop outdated containers on nodes that return, through the heartbeat response.
  - Handle a worker that restarts before any heartbeat is missed (new instance ID).
- [ ] Unit test the monitor and reconciler with a fake clock and fake workers.
- [ ] Log time since the last heartbeat (in milliseconds) whenever a node is marked `UNHEALTHY`.

## Stage 6: Multi-Node Demo, Testing & Polish
- [ ] Run `go test -race ./...` and `make test-root` one final time.
- [ ] Create a demo script (`scripts/demo.sh`) that spins up 1 Control Plane and 2 Workers, deploys a workload, kills Worker 1, shows automatic rescheduling to Worker 2, and checks that the old container is gone.
- [ ] Create `scripts/bench-failover.sh`: kill a worker at random moments 100 times and print p50, p99, and max for detection (kill to `UNHEALTHY`) and recovery (kill to replacement `RUNNING`).
- [ ] Run the demo on 2-3 Linux VMs.
- [ ] Capture terminal output / GIF for the GitHub `README.md`.
- [ ] Finalize `README.md` with architecture diagram, benchmarks (measured detection and recovery times), known limitations, and usage instructions.