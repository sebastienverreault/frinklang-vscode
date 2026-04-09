# Frink Language for Visual Studio Code

Language support for the [Frink programming language](https://frinklang.org/) — a practical calculating tool and programming language designed for physical calculations with units of measure tracking.

## Features

- **Syntax highlighting** for `.frink` files
- **Bracket matching** and auto-closing for `{}`, `[]`, `()`, `""`, and date literals `##`
- **Code snippets** for common patterns (functions, loops, classes, etc.)
- **Comment toggling** (line `//` and block `/* */`)
- **Code folding** for brace-delimited blocks

## Highlighted Language Elements

- Keywords: `if`, `else`, `for`, `while`, `until`, `do`, `var`, `class`, `return`, `use`, etc.
- Function definitions and calls: `name[args] :=`
- Operators: arithmetic, comparison, logical, unit conversion (`->`, `:->`), conformance (`conforms`)
- Numbers: integers, floats, hex (`0x`), binary (`0b`), base-N (`\16`), exact exponents (`ee`), scientific notation
- Strings with interpolation: `"value is $x or ${x+1}"`
- Date literals: `#2024-01-01#`
- Regular expressions
- Constants: `true`, `false`, `undef`, `pi`, `e`, `i`, `c`, etc.
- Classes, interfaces, and constructors
- Comments: line (`//`) and nested block (`/* */`)

## Snippets

| Prefix     | Description                     |
|------------|---------------------------------|
| `func`     | Multi-line function definition  |
| `funci`    | Inline function definition      |
| `if`       | If/else block                   |
| `for`      | For loop with range             |
| `foreach`  | For-each loop over array        |
| `while`    | While loop                      |
| `dowhile`  | Do-while loop                   |
| `class`    | Class definition                |
| `try`      | Try/finally block               |
| `trycatch` | Try/catch block                 |
| `println`  | Print with newline              |
| `var`      | Variable declaration            |
| `varis`    | Variable with type constraint   |
| `conv`     | Unit conversion                 |
| `multifor` | Multifor nested loop            |
| `use`      | Import a Frink file             |

## Installation

### From Source

1. Clone this repository
2. Copy or symlink it into your VS Code extensions directory:
   - Linux: `~/.vscode/extensions/`
   - macOS: `~/.vscode/extensions/`
   - Windows: `%USERPROFILE%\.vscode\extensions\`
3. Restart VS Code

### From VSIX

```bash
npm install -g @vscode/vsce
vsce package
code --install-extension frink-language-*.vsix
```

## About Frink

Frink is a programming language designed for physical calculations. It tracks units of measure through all calculations, ensuring dimensional correctness. It supports arbitrary-precision arithmetic, date/time calculations, interval arithmetic, and includes a massive built-in library of physical units and constants.

Learn more at [frinklang.org](https://frinklang.org/).
