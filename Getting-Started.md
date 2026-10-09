# Getting Started

This guide explains how to prepare your environment and run your first Eymenium program.

## Requirements

You will need:

* An Eymenium distribution or a working build of the interpreter.
* A terminal or command prompt.
* A text editor.
* Access to the official source repository if you intend to build from source.

Official links:

* [Eymenium Website](https://eymenium.pages.dev/)
* [GitHub Repository](https://github.com/ishowdih/Eymenium-Language)
* [Learning Guide](https://eymenium.pages.dev/learn)

## Step 1: Obtain Eymenium

Visit the official website and check the available downloads.

Alternatively, clone the source repository:

```bash
git clone https://github.com/ishowdih/Eymenium-Language.git
cd Eymenium-Language
```

If you are using a prebuilt distribution, follow the instructions included with that distribution.

## Step 2: Build from Source

The repository contains the C++ source files for the Eymenium runtime.

Before building, check the repository for its current build instructions and required compiler dependencies. The build procedure may differ between releases.

If the current source distribution provides a working CMake configuration, the general workflow is:

```bash
cmake -S . -B build
cmake --build build --config Release
```

These commands require a valid CMake project configuration in the checked-out version. If configuration fails, consult the repository's build files rather than assuming these commands apply to every release.

## Step 3: Create a Program

Create a file named `hello.eym`.

Add the following code:

```eymenium
out("Hello, World!")
```

Save the file.

## Step 4: Run the Program

If the executable is named `eym` and is available on your system path, run:

```bash
eym hello.eym
```

Expected output:

```text
Hello, World!
```

If the command is not recognized, check the installation instructions and verify the location of the executable.

## Step 5: Try Functions

Create a function that accepts a name:

```eymenium
exp greet(name):
    out("Hello, " + name)

greet("Eymenium")
```

The function is defined using `exp`. Its body is indented, and the final line calls the function.

## Step 6: Try Conditions

```eymenium
temperature = 25

chk temperature > 30:
    out("Hot")
orchk temperature >= 20:
    out("Comfortable")
nah:
    out("Cold")
```

Eymenium uses `chk`, `orchk`, and `nah` for conditional branches.

## Step 7: Explore the REPL

If your distribution supports the interactive REPL, start it by running:

```bash
eym
```

You can enter expressions and test small pieces of code without creating a separate script for each experiment.

Consult the Command-Line Reference for the behavior of your specific version.

## What's Next?

Continue with these pages:

1. Syntax and Indentation
2. Variables and Data Types
3. Operators and Expressions
4. Control Flow
5. Functions
6. Collections
7. Debugging and Errors

For additional lessons, visit the [[Eymenium Learning Guide](https://eymenium.pages.dev/learn)](https://eymenium.pages.dev/learn).