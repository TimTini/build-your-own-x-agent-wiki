# Browser
## When to Use
Use this page when the user wants to...
- learn browser internals from network to rendering
- build a toy browser engine with HTML/CSS support
- understand layout and rendering pipelines
## Recommended Project Order
1. Browser Engineering - https://browser.engineering
2. Let's build a browser engine - https://limpet.net/mbrubeck/2014/08/08/toy-layout-engine-1.html
3. Browser Engineering (advanced chapters) - https://browser.engineering
## Important Concepts
- html parsing
- css layout and render tree
- javascript/runtime and network stack
## Beginner Project
Download a page and render plain text content.
First milestone: fetch URL and display parsed text nodes.
## Intermediate Project
Add CSS parsing and block/inline layout.
First milestone: render styled paragraphs with simple box model.
## Advanced Project
Add a minimal JS execution model and reflow updates.
First milestone: run basic DOM-manipulating script and repaint.
## Agent Guidance
Scope aggressively: HTML+CSS first, JS later. Keep rendering deterministic with snapshot tests; avoid full web compatibility goals.
