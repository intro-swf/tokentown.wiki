Blotto is a simple expression language. It has no built-in control structures and is not intended for writing entire programs &mdash; only short snippets, to be embedded in the context of a JSON document that defines the entire program. It does allow for chaining several expressions into one snippet by using a semicolon `;`, which arguably acts most like the [comma operator](https://en.wikipedia.org/wiki/Comma_operator) seen in C/C++ derived languages.

## Placeholders

In Blotto the at-symbol `@` is used as a **placeholder** for a value that is to be defined separately from the snippet and dropped in later.

In addition, if the final character in a Blotto snippet is the exclamation mark `!` then this expands to `(@,@,@,`...`,@)` where the number of `@`s is taken from the number of placeholder-values available.