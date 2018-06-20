Blotto is a simple expression language. It has no built-in control structures and is not intended for writing entire programs &mdash; only short snippets, to be embedded in the context of a JSON document that defines the entire program. It does allow for chaining several expressions into one snippet by using a semicolon, which acts more like the [comma operator](https://en.wikipedia.org/wiki/Comma_operator) seen in C/C++ derived languages.

A valid Blotto snippet **must always contain at least one `(` open parenthesis**. The simplest way to ensure this is to always start with `(` and end with `)`.

## Placeholders

In Blotto the at-symbol `@` is used as a **placeholder** for a value that is to be defined separately from the snippet and dropped in later.