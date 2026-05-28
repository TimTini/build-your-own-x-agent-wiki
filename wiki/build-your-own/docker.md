# Docker
## When to Use
Use this page when the user wants to...
- learn container/runtime internals beyond Docker CLI usage
- understand namespaces, cgroups, and rootfs isolation
- build a toy container runner for platform intuition
## Recommended Project Order
1. Linux containers in 500 lines of code - https://blog.lizzie.io/linux-containers-in-500-loc.html
2. Build Your Own Container Using Less than 100 Lines of Go - https://www.infoq.com/articles/build-a-container-golang
3. A workshop on Linux containers: Rebuild Docker from Scratch - https://github.com/Fewbytes/rubber-docker
## Important Concepts
- namespaces and cgroups
- rootfs and process isolation
- container runtime lifecycle
## Beginner Project
Run one command inside an isolated rootfs.
First milestone: execute `/bin/sh` in a chroot-like sandbox.
## Intermediate Project
Add PID and mount namespaces plus basic cgroup limits.
First milestone: run a process with separate PID tree and memory cap.
## Advanced Project
Support image layers and minimal container metadata.
First milestone: start a container from a layered filesystem snapshot.
## Agent Guidance
Always warn about host risk and require non-production environments. Prioritize safety checks and explicit cleanup commands before adding features.
