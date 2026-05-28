# Networking
## When to Use
Use this page when the user wants to...
- learn protocol-level networking with sockets
- build practical network services or protocol clients
- debug real I/O and timeout behavior
## Recommended Project Order
1. Beej's Guide to Network Programming - http://beej.us/guide/bgnet/
2. Let's code a TCP/IP stack - http://www.saminiir.com/lets-code-tcp-ip-stack-1-ethernet-arp/
3. Building a BitTorrent client from the ground up in Go - https://blog.jse.li/posts/torrent/
## Important Concepts
- sockets and binary protocols
- connection lifecycle and timeouts
- protocol parsing and state machines
## Beginner Project
Create a TCP echo server/client with robust error handling.
First milestone: handle multiple clients without blocking.
## Intermediate Project
Build a tiny protocol server (chat, key-value, or DNS-like).
First milestone: parse framed messages and return structured replies.
## Advanced Project
Implement a constrained protocol client (BitTorrent-style pieces).
First milestone: download one piece from a peer and verify hash.
## Agent Guidance
Always include packet-level logging and timeout defaults early. Favor protocol test fixtures and local loopback simulations before internet-facing tests.
