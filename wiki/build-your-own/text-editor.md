# Text Editor
## When to Use
Use this page when the user wants to...
- learn text buffer and cursor mechanics deeply
- build an editor with incremental features
- understand rendering, input handling, and persistence
## Recommended Project Order
1. Create a Simple Python Text Editor - http://www.instructables.com/id/Create-a-Simple-Python-Text-Editor/
2. Build Your Own Text Editor (kilo) - https://viewsourcecode.org/snaptoken/kilo/
3. Hecto: Build your own text editor in Rust - https://www.flenker.blog/hecto/
## Important Concepts
- buffer data structure
- cursor movement and editing commands
- file I/O and screen rendering
## Beginner Project
Implement open/edit/save for plain text files.
First milestone: edit lines and save changes back to disk.
## Intermediate Project
Add search, undo/redo, and status bar.
First milestone: searchable editor with one-level undo.
## Advanced Project
Add syntax highlighting and plugin-style command hooks.
First milestone: highlight one language and load one custom command.
## Agent Guidance
Optimize for clarity over micro-performance first. Keep editor commands explicit and testable; only optimize buffer internals after correctness is stable.
