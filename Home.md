<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Eymenium Language Wiki</h1><p>Welcome to the official Eymenium Language Wiki — the documentation hub for learning, using, and developing with Eymenium.</p><p>Eymenium is an independent programming language implemented in C++. It uses the <code inline="">.eym</code> file extension and features a custom keyword system, indentation-sensitive syntax, and a runtime designed for writing readable programs.</p><p>This wiki explains the language from the basics to its internal implementation.</p><h2>Quick Navigation</h2><h3>Getting Started</h3><ul><li><p><strong>Getting Started</strong> — Install Eymenium and prepare your environment.</p></li><li><p><strong>Your First Program</strong> — Write and execute your first <code inline="">.eym</code> script.</p></li><li><p><strong>Running Programs</strong> — Learn about the command-line runner and interactive REPL.</p></li><li><p><strong>Syntax and Indentation</strong> — Understand the basic structure of Eymenium code.</p></li></ul><h3>Language Reference</h3><ul><li><p><strong>Variables and Data Types</strong> — Numbers, strings, booleans, lists, dictionaries, and null values.</p></li><li><p><strong>Operators and Expressions</strong> — Arithmetic, comparisons, and logical operations.</p></li><li><p><strong>Control Flow</strong> — Conditions, loops, and flow-control statements.</p></li><li><p><strong>Functions</strong> — Define functions, pass arguments, and return values.</p></li><li><p><strong>Collections</strong> — Work with lists, dictionaries, indexing, and iteration.</p></li><li><p><strong>Classes and Objects</strong> — Organize code using classes and object-oriented programming.</p></li><li><p><strong>Modules</strong> — Organize programs and reuse code.</p></li><li><p><strong>Exception Handling</strong> — Handle errors with Eymenium's exception syntax.</p></li><li><p><strong>Built-in Functions</strong> — Reference for the functions provided by the runtime.</p></li></ul><h3>Tools and Development</h3><ul><li><p><strong>Command-Line Reference</strong> — Available commands and execution options.</p></li><li><p><strong>Debugging and Errors</strong> — Diagnose syntax, indentation, and runtime problems.</p></li><li><p><strong>Standard Library</strong> — Reference for available modules and their functions.</p></li><li><p><strong>Language Internals</strong> — Explore the lexer, parser, and interpreter.</p></li><li><p><strong>Contributing</strong> — Help improve Eymenium and its documentation.</p></li></ul><h2>A First Look at Eymenium</h2><p>A simple program:</p><pre><code class="language-eymenium">exp greet(name):
    out("Hello, " + name)

greet("World")
</code></pre><p>Expected output:</p><pre><code class="language-text">Hello, World
</code></pre><p>A conditional:</p><pre><code class="language-eymenium">age = 16

chk age &gt;= 18:
    out("Adult")
orchk age &gt;= 13:
    out("Teenager")
nah:
    out("Child")
</code></pre><p>A loop:</p><pre><code class="language-eymenium">loop i within nums(1, 5):
    out(i)
</code></pre><p>These examples demonstrate Eymenium's custom keywords and indentation-based block structure.</p><h2>Core Language Keywords</h2>
Keyword | Purpose
-- | --
exp | Define a function
back | Return a value
chk | Test a condition
orchk | Test an alternative condition
nah | Define the fallback branch
spin | Repeat while a condition holds
loop | Iterate over an iterable
within | Express membership or iteration
blueprint | Define a class
attempt | Begin an exception-handling block
catch | Handle an exception
atlast | Execute a finalization block
throw | Raise an exception
stop | Exit a loop
skip | Skip to the next iteration
nop | Represent a no-operation statement

<p>See the individual language-reference pages for complete syntax and examples.</p><h2>Running Eymenium</h2><p>Eymenium scripts use the <code inline="">.eym</code> extension.</p><p>If the Eymenium executable is installed and available on your system path, run a script with:</p><pre><code class="language-bash">eym hello.eym
</code></pre><p>To start the interactive shell:</p><pre><code class="language-bash">eym
</code></pre><p>The exact installation and build process depends on the version and distribution you use. Follow the Getting Started page for the appropriate instructions.</p><h2>Understanding the Runtime</h2><p>The native C++ implementation processes source code through lexical analysis, parsing, and evaluation.</p><p>The source code is the definitive reference for implementation details. Features described on the website should be checked against the corresponding runtime version before being considered part of the supported language specification.</p><h2>Debugging</h2><p>When a program does not work as expected:</p><ol><li><p>Read the complete error message.</p></li><li><p>Check the line where the error occurred.</p></li><li><p>Verify indentation and colons after block-opening statements.</p></li><li><p>Check variable names, operators, and function arguments.</p></li><li><p>Reduce the program to a small example that reproduces the issue.</p></li><li><p>Check whether the feature is supported by your installed version.</p></li><li><p>Report reproducible bugs through the GitHub issue tracker.</p></li></ol><p>See <strong>Debugging and Errors</strong> for examples and troubleshooting procedures.</p><h2>Official Resources</h2><ul><li><p><strong>Website:</strong> <a href="https://eymenium.pages.dev/">https://eymenium.pages.dev</a></p></li><li><p><strong>Learning Guide:</strong> <a href="https://eymenium.pages.dev/learn">https://eymenium.pages.dev/learn</a></p></li><li><p><strong>Source Code:</strong> <a href="https://github.com/ishowdih/Eymenium-Language">https://github.com/ishowdih/Eymenium-Language</a></p></li><li><p><strong>Issues and Bug Reports:</strong> <a href="https://github.com/ishowdih/Eymenium-Language/issues">https://github.com/ishowdih/Eymenium-Language/issues</a></p></li></ul><h2>Contributing</h2><p>Contributions to the language, documentation, examples, and tooling are welcome. Before proposing a language feature or documenting new behavior, verify that it is implemented in the relevant runtime version.</p><p>When reporting a bug, include a minimal code example, the expected behavior, the actual behavior, and the version or build being used.</p><h2>Documentation Status</h2><p>Eymenium is under development. Syntax, runtime behavior, built-in functions, and available modules may change between versions.</p><p>Where behavior is uncertain, this wiki should distinguish confirmed functionality from planned features.</p><p><strong>The goal of this wiki is to make Eymenium understandable, practical to use, and easier to develop.</strong></p></body></html><!--EndFragment-->
</body>
</html># Eymenium Language Wiki

Welcome to the official Eymenium Language Wiki — the documentation hub for learning, using, and developing with Eymenium.

Eymenium is an independent programming language implemented in C++. It uses the `.eym` file extension and features a custom keyword system, indentation-sensitive syntax, and a runtime designed for writing readable programs.

This wiki explains the language from the basics to its internal implementation.

## Quick Navigation

### Getting Started

* **Getting Started** — Install Eymenium and prepare your environment.
* **Your First Program** — Write and execute your first `.eym` script.
* **Running Programs** — Learn about the command-line runner and interactive REPL.
* **Syntax and Indentation** — Understand the basic structure of Eymenium code.

### Language Reference

* **Variables and Data Types** — Numbers, strings, booleans, lists, dictionaries, and null values.
* **Operators and Expressions** — Arithmetic, comparisons, and logical operations.
* **Control Flow** — Conditions, loops, and flow-control statements.
* **Functions** — Define functions, pass arguments, and return values.
* **Collections** — Work with lists, dictionaries, indexing, and iteration.
* **Classes and Objects** — Organize code using classes and object-oriented programming.
* **Modules** — Organize programs and reuse code.
* **Exception Handling** — Handle errors with Eymenium's exception syntax.
* **Built-in Functions** — Reference for the functions provided by the runtime.

### Tools and Development

* **Command-Line Reference** — Available commands and execution options.
* **Debugging and Errors** — Diagnose syntax, indentation, and runtime problems.
* **Standard Library** — Reference for available modules and their functions.
* **Language Internals** — Explore the lexer, parser, and interpreter.
* **Contributing** — Help improve Eymenium and its documentation.

## A First Look at Eymenium

A simple program:

```eymenium
exp greet(name):
    out("Hello, " + name)

greet("World")
```

Expected output:

```text
Hello, World
```

A conditional:

```eymenium
age = 16

chk age >= 18:
    out("Adult")
orchk age >= 13:
    out("Teenager")
nah:
    out("Child")
```

A loop:

```eymenium
loop i within nums(1, 5):
    out(i)
```

These examples demonstrate Eymenium's custom keywords and indentation-based block structure.

## Core Language Keywords

| Keyword     | Purpose                            |
| ----------- | ---------------------------------- |
| `exp`       | Define a function                  |
| `back`      | Return a value                     |
| `chk`       | Test a condition                   |
| `orchk`     | Test an alternative condition      |
| `nah`       | Define the fallback branch         |
| `spin`      | Repeat while a condition holds     |
| `loop`      | Iterate over an iterable           |
| `within`    | Express membership or iteration    |
| `blueprint` | Define a class                     |
| `attempt`   | Begin an exception-handling block  |
| `catch`     | Handle an exception                |
| `atlast`    | Execute a finalization block       |
| `throw`     | Raise an exception                 |
| `stop`      | Exit a loop                        |
| `skip`      | Skip to the next iteration         |
| `nop`       | Represent a no-operation statement |

See the individual language-reference pages for complete syntax and examples.

## Running Eymenium

Eymenium scripts use the `.eym` extension.

If the Eymenium executable is installed and available on your system path, run a script with:

```bash
eym hello.eym
```

To start the interactive shell:

```bash
eym
```

The exact installation and build process depends on the version and distribution you use. Follow the Getting Started page for the appropriate instructions.

## Understanding the Runtime

The native C++ implementation processes source code through lexical analysis, parsing, and evaluation.

The source code is the definitive reference for implementation details. Features described on the website should be checked against the corresponding runtime version before being considered part of the supported language specification.

## Debugging

When a program does not work as expected:

1. Read the complete error message.
2. Check the line where the error occurred.
3. Verify indentation and colons after block-opening statements.
4. Check variable names, operators, and function arguments.
5. Reduce the program to a small example that reproduces the issue.
6. Check whether the feature is supported by your installed version.
7. Report reproducible bugs through the GitHub issue tracker.

See **Debugging and Errors** for examples and troubleshooting procedures.

## Official Resources

* **Website:** https://eymenium.pages.dev/
* **Learning Guide:** https://eymenium.pages.dev/learn
* **Source Code:** https://github.com/ishowdih/Eymenium-Language
* **Issues and Bug Reports:** https://github.com/ishowdih/Eymenium-Language/issues

## Contributing

Contributions to the language, documentation, examples, and tooling are welcome. Before proposing a language feature or documenting new behavior, verify that it is implemented in the relevant runtime version.

When reporting a bug, include a minimal code example, the expected behavior, the actual behavior, and the version or build being used.

## Documentation Status

Eymenium is under development. Syntax, runtime behavior, built-in functions, and available modules may change between versions.

Where behavior is uncertain, this wiki should distinguish confirmed functionality from planned features.

**The goal of this wiki is to make Eymenium understandable, practical to use, and easier to develop.**