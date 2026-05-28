# Programming Language
## When to Use
Use this page when the user wants to...
- learn how compilers/interpreters execute source code
- build a tiny language with parser and evaluator
- practice AST design and code generation
## Recommended Project Order
1. Build Your Own Lisp - http://www.buildyourownlisp.com/
2. The Super Tiny Compiler - https://github.com/hazbo/the-super-tiny-compiler
3. Kaleidoscope: Implementing a Language with LLVM - https://llvm.org/docs/tutorial/MyFirstLanguageFrontend/index.html
## Important Concepts
- lexing and parsing
- ast and semantic analysis
- evaluation or code generation
## Beginner Project
Create an expression parser and REPL with variables.
First milestone: evaluate arithmetic expressions interactively.
## Intermediate Project
Add functions, scope, and basic type checks.
First milestone: define and call user functions in the REPL.
## Advanced Project
Emit bytecode or LLVM IR for a small subset.
First milestone: compile and run one scripted function end-to-end.
## Agent Guidance
Keep grammar intentionally tiny in v1 and add tests per grammar rule. Avoid advanced optimizations until parser, evaluator, and error messages are stable.
