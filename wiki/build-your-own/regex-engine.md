# Regex Engine
## When to Use
Use this page when the user wants to...
- understand how regex matching works internally
- compare backtracking, NFA, and DFA approaches
- build a lightweight pattern matcher
## Recommended Project Order
1. Build a Regex Engine in Less than 40 Lines of Code - https://nickdrane.com/build-your-own-regex/
2. How to build a regex engine from scratch - https://rhaeguard.github.io/posts/regex
3. Build Your Own Regular Expression Engines: Backtracking, NFA, DFA - https://build-your-own.org/b2a/r0_intro
## Important Concepts
- finite automata
- pattern compilation
- backtracking and capture groups
## Beginner Project
Match literals, `.`, and `*` for single-line input.
First milestone: pass a small suite of literal and wildcard tests.
## Intermediate Project
Add character classes, grouping, and alternation.
First milestone: support patterns like `(ab|cd)+[0-9]`.
## Advanced Project
Implement Thompson NFA and optional DFA optimization.
First milestone: compile regex to NFA and run linear-time matching.
## Agent Guidance
Start from a clear feature matrix and test corpus. Keep parser and matcher separate so new operators can be added without rewriting core execution.
