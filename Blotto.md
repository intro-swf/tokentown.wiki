Blotto is a simple expression language. It has no built-in control structures and is not intended for writing entire programs &mdash; only short snippets, to be embedded in the context of a JSON document that defines the entire program. It does allow for chaining several expressions into one snippet by using a semicolon `;`, which arguably acts most like the [comma operator](https://en.wikipedia.org/wiki/Comma_operator) seen in C/C++ derived languages.

## Placeholders

In Blotto the at-symbol `@` is used as a **placeholder** for a value that is to be defined separately from the snippet and dropped in later.

In addition, if the final character in a Blotto snippet is the exclamation mark `!` then this expands to `(@,@,@,`...`,@)` where the number of `@`s is taken from the number of placeholder-values available.

## Symbol Tokens

The following are all the symbol tokens currently supported by Blotto:
1. `@`
1. `;`
1. `(` `)` `[` `]` `{` `}` `.`
1. `?` `:`
1. `+` `-` `*` `/` `%` `**`
1. `<` `<=` `>` `>=` `<>` `!=` `!==`
1. `||` `&&` `!`
1. `<<` `>>` `>>>` `|` `&` `^` `~`
1. `+=` `-=` `*=` `/=` `%=` `**=`
1. `<<=` `>>=` `>>>=` `|=` `&=` `^=`
1. `--` `++`

## Word Tokens

A word token is a sequence of characters that must **not** be:
- whitespace
- any of the characters used in any of the Symbol Tokens, above
- `'` or `"`
- `#`

In addition, the first character of a word token cannot be one of the decimal digits `0`-`9`.

## String Literal Tokens

In Blotto, a string literal must **always** be be enclosed in `'`single quotes`'`, never double quotes. Single quotes/apostrophes can be included in the text by using two in a row `''`. Otherwise, there are no invalid characters inside a Blotto string literal, including newline characters and null characters. There is **no backslash escaping**, nor any other kind.

If a word token is followed immediately (i.e. with no whitespace in between) by a string literal, then this is interpreted internally as a function call where the function name is the given word followed by two single quotes `''`. For example, `L'hello'` is transformed to a function call to a function named `L''` with one parameter, `'hello'`.

## Number Literal Tokens

All JavaScript number literals (or more correctly, all strict-mode ECMAScript 2015 number literals) are valid for Blotto as well. This includes exponentiation with the `e`/`E` suffix and hexadecimal/binary/octal with the `0x`/`0b`/`0o` prefixes. (TODO: support wasm-style hex fractions and `p`/`P` suffix?)

Usually number literals are interpreted as a call to a function called `#` where the single parameter is the literal itself, as a string. However, if a number literal is followed immediately (i.e. with no whitespace in between) by a word token that does not contain any decimal digits, the function name is the concatenation of `#` and the suffix word, and the number literal is passed as a string. For example, `0x100000000LL` is interpreted as a call to a function called `*#LL` with one parameter, the string `'0x100000000'`.

## Generic Token Handling

At the beginning of a new expression/sub-expression:
- If it is a string literal, number literal or word token, this forms a complete sub-expression.

After a complete sub-expression:
- If it is a symbol token (for which there is no Special Token Handling defined below) or a word token, it is taken to be a binop that must be followed by another sub-expression for the right-hand side. For example, `a contains b` is the equivalent of `contains(a, b)`.

## Special Token Handling

At the beginning of a new expression/sub-expression:
- `(`: Must be followed by one sub-expression followed by a `)`. Used to override default precedence.
- `[`: If followed by `!` then `]`, this expands to `[@, @, @,`...`, @]` where the number of `@`s is the total number of placeholder values available. Otherwise, must be followed by zero or more comma-separated sub-expressions, followed by a final `]`. Internally this is to be treated like a call to a function named `[]`, which is of course not usually a valid function name to invoke directly, where the argument list is the set of sub-expressions here.
- `@`: the placeholder, as described earlier.
- `)`, `]`, `,`: invalid
- `-`: If followed by a number literal, the number literal is negated. Otherwise, Generic Token Handling is used.

After a complete expression:
- `(`: Must be followed by zero or more comma-separated sub-expressions followed by a `)`. Combined with the previous expression to create a **Call** expression &mdash; if the expression was `(subexpression).(name)`, it is a **Method Call**, otherwise it is a **Function Call**.
- `!`: 
- `@`: invalid

