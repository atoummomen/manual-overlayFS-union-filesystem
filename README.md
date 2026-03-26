# Manual OverlayFS Union Filesystem

A hands-on Linux lab that builds a union filesystem from scratch using OverlayFS — without Docker, without any container runtime, and without any automation tool. Two fully isolated containers are created manually using only Linux kernel primitives: `mount`, `unshare`, and `pivot_root`.

---

## What is OverlayFS?

OverlayFS is a union mount filesystem built into the Linux kernel. It allows multiple directory trees to be stacked on top of each other and presented as a single unified view. It is the foundation of how Docker and container runtimes manage filesystem layers under the hood.

It works with three core layers:

| Layer | Role |
|---|---|
| `lowerdir` | Read-only base image — never modified |
| `upperdir` | Writable layer — all container writes land here |
| `workdir` | Required by the OverlayFS kernel internally |
| `merged` | The union view — what the container sees as `/` |

When a process reads a file, OverlayFS checks the `upperdir` first. If the file is not there, it falls back to the `lowerdir`. When a process writes, changes go only to the `upperdir` — the `lowerdir` stays untouched. This is called **copy-on-write (CoW)**.

---

## Project Goal

This project demonstrates two key principles:

**1. Shared base image** — both containers mount the same single `base-image` directory as their `lowerdir`. The rootfs is extracted once and never duplicated. This mirrors exactly how Docker shares image layers across containers.

**2. Filesystem isolation** — each container has its own `upperdir`. Writes made inside one container never appear in the other. The isolation is enforced at the kernel level by OverlayFS itself.

---

## Project Structure

```
manual-overlayFS-union-filesystem/
├── README.md                        ← you are here
├── .gitignore                       ← excludes runtime directories
├── LICENSE                          ← MIT license
│
├── scripts/
│   ├── setup                        ← builds both containers step by step
│   └── cleanup                      ← tears down mounts and removes all directories
│
├── architecture/
│   ├── manual-overlayFS-union-filesystem.drawio   ← editable architecture diagram
│   └── manual-overlayFS-union-filesystem.png      ← exported architecture diagram
│
└── screenshots/
    └── screenshot1.png              ← terminal output showing isolation proof
```

---

## How it Works

The lab creates the following directory structure at runtime inside `/home/ubuntu/OverlayFS-Union-Filesystem/`:

```
OverlayFS-Union-Filesystem/
├── base-image/              ← shared lowerdir (read-only Alpine Linux rootfs)
├── container1/
│   ├── upperdir/            ← container1 writable layer
│   ├── workdir/             ← OverlayFS kernel requirement
│   └── merged/              ← container1 union view (its /)
└── container2/
    ├── upperdir/            ← container2 writable layer
    ├── workdir/             ← OverlayFS kernel requirement
    └── merged/              ← container2 union view (its /)
```

Both `container1` and `container2` point their `lowerdir` to the same single `base-image/` directory — no duplication, one shared read-only rootfs.

Each container is launched inside a fully isolated Linux namespace using `unshare`, which isolates the mount, UTS, IPC, network, and PID namespaces. The container root is then switched using `pivot_root` so the process sees the OverlayFS merged view as its `/`.

---

## Architecture

![OverlayFS Architecture](architecture/manual-overlayFS-union-filesystem.png)

The diagram shows how the three OverlayFS layers combine into the merged view that each container process sees, and how the single shared `base-image` sits at the bottom serving both containers simultaneously.

---

## Isolation Proof

After running the lab, the host filesystem shows:

```
container1/upperdir → hello-from-container1.txt
container2/upperdir → hello-from-container2.txt
base-image/         → untouched (bin, boot, etc, home, lib, sbin, usr, var...)
```

Each container wrote only to its own `upperdir`. The shared `base-image` was never modified. This is the core proof that OverlayFS union filesystem isolation works correctly.

See `screenshots/screenshot1.png` for the actual terminal output from the lab run.

---

## Prerequisites

- Linux machine or VM (Ubuntu 20.04+ recommended)
- Kernel 3.18+ (OverlayFS merged into mainline)
- `sudo` privileges
- A root filesystem tarball `rootfs.tar.xz` placed at `/home/ubuntu/` (Alpine Linux rootfs recommended)

> `rootfs.tar.xz` is not included in this repository due to its size. You can obtain an Alpine Linux minimal rootfs from the official Alpine Linux downloads page.

---

## Scripts

| Script | Purpose |
|---|---|
| `scripts/setup` | Creates the full directory structure, extracts the base image, mounts OverlayFS for both containers, and runs the isolation test |
| `scripts/cleanup` | Unmounts all OverlayFS mounts and removes all generated directories to fully reset the lab |

> These scripts are not meant to be run as a single automated pipeline. `setup` contains manual steps that require you to open a namespace shell with `unshare` and run commands inside it by hand. Read the inline comments carefully before executing.

---

## Key Linux Concepts Used

**`mount -t overlay`** — mounts an OverlayFS union by combining a lowerdir, upperdir, and workdir into a merged view.

**`unshare`** — creates a new isolated Linux namespace. Used here with `--mount --uts --ipc --net --pid` to give each container full namespace isolation without any container runtime.

**`pivot_root`** — changes the root filesystem of the current process. Used to make the container see the OverlayFS merged view as its `/` instead of the host root.

**`mount --make-rprivate /`** — makes all mounts private so changes inside the namespace do not propagate back to the host.

---

## Why This Matters

Understanding OverlayFS at this level gives you direct insight into how Docker, containerd, and Kubernetes manage container filesystems. Every `docker run` creates an upperdir for that container. Every image layer is a lowerdir. The merged view is what you see when you exec into a running container. This lab builds that exact mechanism by hand.

---

## License

MIT — see `LICENSE` for details.
