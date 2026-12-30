# CLAUDE.md : Orchee (Lightweight Container Orchestrator)

This file provides guidance to Claude Code when working in this repository. Follow these architectural rules, coding conventions, and workflows strictly.

## Project Overview
**Orchee** is a lightweight, from-scratch container orchestrator written in Go. It implements:
1. A Linux container runtime using **Linux namespaces** (`CLONE_NEWUTS`, `CLONE_NEWPID`, `CLONE_NEWNS`) and **cgroups v2** for CPU and memory quota enforcement.
2. A **gRPC-based Control Plane** for scheduling workloads, tracking cluster state, and managing worker nodes.
3. **Goroutine-based heartbeat monitoring** achieving sub-second failure detection (< 1s) and a **self-healing reconciliation loop** that automatically restarts failed containers or reschedules them onto healthy nodes.

## Environment & Prerequisites
- **OS:** Linux (Kernel 5.7+, needed to start a process directly inside a cgroup, with cgroups v2 unified hierarchy mounted at `/sys/fs/cgroup`).
  - *Note for macOS/Windows developers:* Always run integration tests and container runtime commands inside a Linux VM (e.g., Lima, Multipass, or Vagrant) or a privileged Linux container.
- **Go Version:** Current stable Go release
- **Protobuf Compiler:** `protoc`, `protoc-gen-go`, `protoc-gen-go-grpc`
- **Root Privileges:** Creating namespaces and writing to `/sys/fs/cgroup` requires `sudo` or `CAP_SYS_ADMIN`.

## Directory Structure
Adhere strictly to this layout:
```text
orchee/
├── api/
│   └── proto/              # .proto definitions and generated Go gRPC code
├── cmd/
│   ├── control-plane/      # Control Plane binary entrypoint
│   ├── worker/             # Worker Agent binary entrypoint
│   └── orcheectl/          # CLI tool for users to submit/inspect workloads
├── pkg/
│   ├── runtime/            # Linux namespaces, overlayfs, pivot_root, cgroups v2
│   ├── controlplane/       # Scheduler, state store, gRPC server, reconciler
│   ├── worker/             # Node agent, container lifecycle, heartbeat sender
│   └── models/             # Shared domain types (ContainerSpec, NodeStatus, etc.)
├── rootfs/                 # Minimal Alpine Linux rootfs for testing (gitignored)
├── scripts/                # Helper scripts (setup-rootfs.sh, gen-proto.sh)
├── ARCHITECTURE.md
├── TODOS.md
├── .github/workflows/      # CI: vet, build, tests
└── README.md
```

## Build, Generate & Test Commands
- **Generate Protobuf/gRPC code:** `make proto` (or `./scripts/gen-proto.sh`)
- **Build all binaries:** `make build`
- **Run unit tests (no root required):** `go test -race ./...` (tests that need root must skip themselves when not run as root)
- **Run runtime integration tests (Linux + root required):** `sudo env "PATH=$PATH" go test -v ./pkg/runtime/...`
- **Format & Vet:** `gofmt -w . && go vet ./...`

## Coding Conventions & Guardrails
1. **Standard Library First:** Avoid heavy external dependencies. Use `syscall` / `golang.org/x/sys/unix` for Linux primitives, `google.golang.org/grpc` for RPCs, and standard library `sync`, `context`, `log/slog` for concurrency and logging.
2. **Thread Safety:** The Control Plane state store and Worker container registry are accessed concurrently by gRPC handlers, heartbeat monitors, and the reconciliation loop. Always guard shared maps with `sync.RWMutex` and verify with `go test -race ./...`.
3. **Structured Logging:** Use Go's `log/slog` package everywhere. Include `node_id` and `container_id` fields in logs so multi-node debugging is easy.
4. **Clean Teardown:** When a container exits or fails, the worker removes its cgroup directory (`/sys/fs/cgroup/orchee/<node_id>/<container_id>`) and its overlay directory (`/var/lib/orchee/<node_id>/<container_id>`). Container mounts live in a private mount namespace, so the kernel removes them. On startup, a worker kills and cleans up anything left under its own `<node_id>`, and nothing else.
5. **Re-exec Pattern for Runtime:** In `pkg/runtime`, use the standard Go `/proc/self/exe` re-exec pattern (`"child"` subcommand) to configure hostname, mounts, and rootfs before `syscall.Exec`ing the target command. The **parent** creates the cgroup, writes its limits, and starts the child inside it with `SysProcAttr.UseCgroupFD`/`CgroupFD`. Never write the PID to `cgroup.procs` after launch.
6. **Incremental Progress:** Always check `TODOS.md` before starting a task. Complete one stage at a time, write tests for it, and check off completed items in `TODOS.md`. Stop at the end of each stage and wait for my go-ahead.
7. **Containers Die With Their Worker:** Set `Pdeathsig: syscall.SIGKILL`. It fires when the parent *thread* exits, so one goroutine must call `runtime.LockOSThread()`, start the container, and stay in `cmd.Wait()` until it exits.
8. **Attempts:** Every launch of a workload gets a new attempt number and container ID (`<workload_id>-<attempt>`). Ignore status reports from any attempt that is not the current one.
9. **Locks and RPCs:** Never hold the store lock during an RPC. Give every RPC a deadline.
10. **Testable Time and Runtime:** The monitor and reconciler take an injected clock, and the worker uses the runtime through an interface, so both can be unit tested without root or sleeps.
11. **Build Tags:** Linux-only files start with `//go:build linux`.
12. **Source of Truth:** If the docs disagree, `ARCHITECTURE.md` wins. Point out the conflict instead of guessing.

## Teaching Mode
I am learning Go and must be able to explain every part of this project in an interview.
- Before each stage, explain the design, the Go features it uses, and the main alternative you rejected. Wait for my go-ahead before writing code.
- Keep changes small enough for me to review, and comment on *why*, not *what*.
- After each stage, ask me 3-5 interview-style questions about it and correct my answers.

## What NOT to Do
- Do NOT shell out to `docker`, `podman`, or `runc`. The entire point of this project is using Linux syscalls (`clone`, `pivot_root`, `mount`, cgroups v2 filesystem) directly in Go.
- Do NOT use cgroups v1 paths (`/sys/fs/cgroup/memory/...`). Target **cgroups v2** exclusively (`/sys/fs/cgroup/...`).
- Do NOT block gRPC handlers with long-running container operations; use goroutines and channels or non-blocking state updates.
- Do NOT add container networking, image pulling, or persistent state. They are out of scope for v1.
- Do NOT put performance numbers in `README.md` unless `scripts/bench-failover.sh` produced them.