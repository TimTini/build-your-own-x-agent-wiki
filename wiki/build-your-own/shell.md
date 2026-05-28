# Shell
## When to Use
Use this page when the user wants to...
- learn command parsing and process execution on Unix-like systems
- build a minimal interactive shell
- understand pipes, redirection, and job control
## Recommended Project Order
1. Writing a simple shell in Go - https://sj14.gitlab.io/post/2018-07-01-go-unix-shell/
2. Tutorial - Write a Shell in C - https://brennan.io/2015/01/16/write-a-shell-in-c/
3. Build Your Own Shell - https://github.com/tokenrove/build-your-own-shell
## Important Concepts
- command parsing
- process spawning and signals
- pipes and redirection
## Beginner Project
Build a REPL shell with built-ins: `cd`, `pwd`, `exit`.
First milestone: run external commands and print exit codes.
## Intermediate Project
Support pipelines and file redirection.
First milestone: execute `cat file | grep x > out.txt`.
## Advanced Project
Add background jobs and foreground control.
First milestone: run `sleep 10 &` and manage with `jobs`/`fg`.
## Agent Guidance
Separate parser and executor modules from the start. Keep builtin behavior explicit and test with small command fixtures before interactive polishing.
