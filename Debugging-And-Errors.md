# Debugging and Errors

Debugging is the process of identifying, understanding, and correcting problems in a program.

When working with Eymenium, start by identifying whether the problem comes from syntax, indentation, program logic, or runtime behavior.

## 1. Check Indentation

Eymenium uses indentation to define code blocks. Statements belonging to the same block must use consistent indentation.

Correct:

```eymenium
chk score >= 50:
    out("Passed")
```

Incorrect:

```eymenium
chk score >= 50:
    out("Passed")
  out("Finished")
```

The second example uses an inconsistent indentation level. Depending on the surrounding code, this can produce an indentation error or an unexpected block structure.

Use spaces consistently and follow the indentation rules of the runtime version you are using.

## 2. Check Block Syntax

Block-opening statements generally use a colon followed by an indented body.

Correct:

```eymenium
exp add(a, b):
    back a + b
```

Incorrect:

```eymenium
exp add(a, b)
    back a + b
```

The second example omits the colon.

## 3. Check Variable Names

Variable names must match their intended identifiers.

For example:

```eymenium
username = "Developer"
out(usernme)
```

The second line contains a likely spelling mistake: `usernme` instead of `username`.

Check the spelling of variables and make sure the value is available in the scope where it is used.

## 4. Check Function Arguments

Verify that a function receives the arguments it expects.

```eymenium
exp greet(name):
    out("Hello, " + name)

greet("Alex")
```

If you modify this function or call it elsewhere, check that the number and types of arguments match what the function can handle.

## 5. Check Loop Conditions

A loop may continue longer than expected if its condition never becomes false.

```eymenium
count = 3

spin count > 0:
    out(count)
    count -= 1
```

The counter decreases on every iteration, eventually making the condition false.

When debugging a loop, check:

* The loop condition.
* The variables changed inside the loop.
* Whether the loop can reach its termination condition.
* Whether `stop` or `skip` is being used correctly.

## 6. Handle Exceptions

Exception handling allows a program to respond to supported runtime errors.

```eymenium
attempt:
    result = 10 / 0
catch ZeroDivisionError called err:
    out("An error occurred:", err)
atlast:
    out("Operation finished")
```

This illustrates the documented exception-handling syntax. Confirm the exception names and supported behavior against the version of the interpreter you are using.

Do not use exception handling to hide every error. Handle errors that your program can meaningfully recover from, and preserve enough information to diagnose unexpected failures.

## 7. Reduce the Problem

When a large program fails, create a smaller program that reproduces the same issue.

For example, if a function behaves incorrectly, test the function independently before investigating unrelated modules or classes.

A minimal example makes the problem easier to understand and report.

## 8. Report a Bug

If the behavior appears to be a bug in Eymenium itself, open an issue in the official repository:

https://github.com/ishowdih/Eymenium-Language/issues

Include:

* The Eymenium version or source revision.
* Your operating system and relevant environment details.
* The smallest code example that reproduces the problem.
* The exact command used to run the program.
* The complete error message.
* The behavior you expected.
* The behavior you actually observed.

Remove passwords, access tokens, and other private information before sharing logs or source code.

## Debugging Checklist

Before reporting a problem, check:

* [ ] Block-opening colons are present.
* [ ] Indentation is consistent.
* [ ] Variable names are spelled correctly.
* [ ] Functions receive the intended arguments.
* [ ] Operators and conditions behave as intended.
* [ ] Imported files and modules are available.
* [ ] The feature exists in the runtime version being used.
* [ ] The issue can be reproduced with a minimal example.
