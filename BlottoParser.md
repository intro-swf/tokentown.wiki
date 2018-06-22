**BlottoParser** is a helper class for reading a special language that was designed for this project called **Blotto**, building an **abstract syntax tree** structure as it goes.

Basic usage is as follows:
- instantiate a new **BlottoParser** object (no constructor arguments are necessary)
- optional: override the `.revive()` method with your own, to customize how values are interpreted
- call the `.parse()` method, passing in a string of Blotto code

# Blotto

Blotto is a simple scripting language with undefined semantics. While there are fixed grammatical rules, all actual meaning is left to the host program. There are no statements in Blotto, only expressions, and there are no reserved keywords &mdash; so for example, to return a value, you would write something like `return(0)` instead of the more familiar `return 0`, and it would be up to the host program to determine that "return" means something special here instead of a call to a function with that name. It does allow for chaining several expressions into one snippet by using a semicolon `;`, which arguably acts most like the [comma operator](https://en.wikipedia.org/wiki/Comma_operator) seen in C/C++ derived languages.

It is not intended that you would write entire programs directly in Blotto &mdash; only short **snippets**, embedded in the context of a **JSON document** that defines the entire program.

## Expressions

### Named Values

Blotto's idea of a **name** is any sequence of one or more characters, each of which are among the following:
- the letters of the ASCII Latin alphabet, `A-Z`/`a-z`
- the decimal digits `0-9`, **unless** this is the **first** character in the name, in which case these are invalid
- `_` `$`
- the entire Unicode range above U+007F

Named values are handled by calling `.revive("(name)", the_name)` where `the_name` is the name as a string.

### Number Literals

Blotto supports the same kinds of number literals that JavaScript does &mdash; or more precisely, that ECMAScript 2015 in `'use strict'` mode does. This includes exponentiation with the `e`/`E` suffix, and hexadecimal/binary/octal with `0x`/`0b`/`0o` prefixes respectively &mdash; but it does *not* allow octal with a `0` prefix/decimal with leading zeros. *(TODO: support C99-style hex fractions and `p`/`P` binary exponentiation?)*

Usually, number literals are handled by calling `.revive("#", the_literal)` where `the_literal` is the literal as a string. If there was a unary minus `-` before the literal, this is included in `the_literal` instead of a separate operation, with any whitespace in-between removed. If there was a unary plus `+`, this is simply ignored. *(TODO: Is this unop handling against the intended spirit of semantic agnosticism...?)* However, if a number literal is suffixed by a name token (other than `e`/`E`/`p`/`P`, which are reserved in this context), this suffix is concatenated onto the `"#"`. For example, `0x100000000LL` is handled as `.revive("#LL", "0x100000000")`.

### String Literals

In Blotto, a string literal must **always** be be enclosed in `'`single quotes`'`, never double quotes. Single quotes/apostrophes can be included in the text by using two in a row `''`. Otherwise, there are **no** invalid characters inside a Blotto string literal, including newline characters, control characters and so on, and there is no other kind of character escaping. (But remember: Blotto is intended to be used in the context of JSON strings, so in practice backslash-escaping *is* still involved &mdash; just not at the Blotto language level.)

Usually, string literals are handled by calling `.revive("''", text)` where `text` is the content of the string. If a string literal is prefixed by a name token, then this is concatenated with the `"''"`. For example, `L'hello'` is handled as `.revive("L''", "hello")`.

### Tracts

In Blotto, a **tract** is a generic structure of zero or more semicolon-separated sub-expressions, enclosed by `{`curly braces`}`. The name "tract" was chosen to mean a self-contained linear sequence, without implying any particular kind of semantics for the structure.

A tract is handled by calling `.revive("{}", values)` where `values` is an array of contained values, after they have themselves been revived. Similar to strings, you can prefix a tract with an optional name token which is concatenated with the `"{}"`.

For example, `A{1;2;3}` is handled as:
```
bp.revive("A{}", [ bp.revive("#","1"), bp.revive("#","2"), bp.revive("#","3") ])
```

### Operators

Blotto supports all binary/unary **symbol-based** operators that are supported by ECMAScript 2015, with the same precedence and associativity rules. "Symbol-based" means this does not include keyword operators like `in` or `instanceof`, and binary/unary means it does not include the ternary operator `a ? b : c`. In addition, Blotto supports unary `*` and `&` operators, as used in C for "dereference" and "address-of" respectively.

Unary operators are handled by calling `.revive(operator+"@", operand)` where `operator` is the operator as a string and `operand` is the result of reviving the operand expression. Similarly, binary operators are handled by calling `.revive("@"+operator+"@", left_operand, right_operand)`.

Note that there is no special handling for assignment operators, they are treated the same as any other kind of binary operator.

#### Member Access

Named member access like `a.b` is handled as `.revive("@.(name)", operand, name)` where `operand` is the previously-revived container expression and `name` is the member name as a string.

Indexer access like `a[b]` is handled as `.revive("@[@]", container_operand, index_operand)`.

#### Call Invocation

A call operation like `myfunc(1,2,3)` is handled as `.revive("@()", func, args)` where `func` is the revived "function" object and `args` is an array of the revived argument values.

Note that semicolon separators are not allowed directly in function parameters, but it works if you wrap that section in parentheses. For example, this is invalid:
```
func(a, b; c; d, e)
```
...but you could do:
```
func(a, (b; c; d), e)
```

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
1. `<` `<=` `>` `>=` `!=` `!==`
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

