# Operating System
## When to Use
Use this page when the user wants to...
- understand low-level kernel and memory fundamentals
- build a toy OS kernel or bootloader
- learn scheduling, interrupts, and syscall boundaries
## Recommended Project Order
1. Kernel 101 - https://arjunsreedharan.org/post/82710718100/kernel-101-lets-write-a-kernel
2. How to create an OS from scratch - https://github.com/cfenollosa/os-tutorial
3. Build a minimal multi-tasking kernel for ARM - https://github.com/jserv/mini-arm-os
## Important Concepts
- process scheduling
- memory management
- syscalls and interrupts
## Beginner Project
Boot into protected mode and print to screen.
First milestone: show boot message from your own kernel code.
## Intermediate Project
Add keyboard input and a tiny command shell.
First milestone: support `help`, `echo`, and `clear`.
## Advanced Project
Implement task switching and basic isolation.
First milestone: run two user tasks with timer-driven scheduling.
## Agent Guidance
Prefer emulator-first workflows (QEMU/Bochs) and small milestones. Require repeatable boot scripts and serial logs before adding complex kernel features.
