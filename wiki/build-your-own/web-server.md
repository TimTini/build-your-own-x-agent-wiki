# Web Server
## When to Use
Use this page when the user wants to...
- learn HTTP over raw sockets
- build routing and middleware from first principles
- debug request/response and concurrency behavior
## Recommended Project Order
1. A Simple Web Server - http://aosabook.org/en/500L/a-simple-web-server.html
2. Let's Build A Web Server - https://ruslanspivak.com/lsbaws-part1/
3. Build Your Own Web Server From Scratch In JavaScript - https://build-your-own.org/webserver/
## Important Concepts
- http parsing
- routing and middleware
- concurrency and socket I/O
## Beginner Project
Serve static text and JSON endpoints over TCP.
First milestone: implement three GET routes with logs.
## Intermediate Project
Add middleware chain and request body parsing.
First milestone: handle POST JSON and return validated responses.
## Advanced Project
Support keep-alive, timeouts, and graceful shutdown.
First milestone: pass a simple load test without dropped responses.
## Agent Guidance
Prioritize robust parsing and timeout handling early. Keep protocol compliance minimal but explicit; document unsupported HTTP features clearly.
