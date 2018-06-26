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

Blotto's idea of a **name** is a sequence of one or more characters, each of which is among the following:
- the letters of the ASCII Latin alphabet, `A-Z`/`a-z`
- the decimal digits `0-9`, **unless** this is the **first** character in the name, in which case these are invalid
- these symbols: `_` `$` `@`
- the entire Unicode range above U+007F

If a named value is used as the prefix for a **string literal** or **scoop block**, or the suffix for a **number literal**, this has special handling described below in the corresponding section. Otherwise, named values are handled by calling `.revive("(name)", the_name)` where `the_name` is the name as a string.

### Number Literals

Blotto supports the same kinds of number literals that JavaScript does &mdash; or more precisely, that ECMAScript 2015 in `'use strict'` mode does. This includes exponentiation with the `e`/`E` suffix, and hexadecimal/binary/octal with `0x`/`0b`/`0o` prefixes respectively &mdash; but it does *not* allow octal with a `0` prefix/decimal with leading zeros. *(TODO: support C99-style hex fractions and `p`/`P` binary exponentiation?)*

Usually, number literals are handled by calling `.revive("#", the_literal)` where `the_literal` is the literal as a string. If there was a unary minus `-` before the literal, this is included in `the_literal` instead of a separate operation, with any whitespace in-between removed. If there was a unary plus `+`, this is simply ignored. (If you want to keep these unary operators as operators instead of absorbing them, wrap the literal in `(`parentheses`)`.) However, if a number literal is suffixed by a name token (though the name token cannot begin with any of these characters: `AaBbCcDdEeFfPpXxOo` - use an underscore `_` if necessary), this suffix is concatenated onto the `"#"`. For example, `0x100000000LL` is handled as `.revive("#LL", "0x100000000")`.

### String Literals

In Blotto, a string literal must **always** be be enclosed in `'`single quotes`'`, never double quotes. Single quotes/apostrophes can be included in the text by using two in a row `''`. Otherwise, there are **no** invalid characters inside a Blotto string literal, including newline characters, control characters and so on, and there is no other kind of character escaping. (But remember: Blotto is intended to be used in the context of JSON strings, so in practice backslash-escaping *is* still involved &mdash; just not at the Blotto language level.)

Usually, string literals are handled by calling `.revive("''", text)` where `text` is the content of the string. If a string literal is prefixed by a name token, then this is concatenated with the `"''"`. For example, `L'hello'` is handled as `.revive("L''", "hello")`.

### Scoop Blocks

In Blotto, a **scoop** is what a section enclosed in `{`curly braces`}` is called. But a scoop by itself is not valid Blotto code &mdash; instead, it must appear in the context of a **scoop block**. There are two forms of scoop block, the prefix form and the infix form. The prefix form is a piece of code where:
- The first part must be a name token.
- That initial name token is followed by a series of scoops and/or name tokens.
- The final part must be a scoop.

...whereas in the infix form:
- The first part must be a scoop.
- The second part must be a name token.
- The third and final part must be a scoop.

Internally, the infix form is treated the same as the prefix form, except the first scoop and the name token get swapped around. This is mainly intended to make custom keyword-based binary operators feel a little more natural &mdash; so for example, `{haystack} contains {needle}` is essentially syntax sugar for `contains {haystack} {needle}`.

The rules for what is strictly allowed between the curly braces of a scoop are:
- There must be an even number of single quote/apostrophe `'` characters.
- Between each pair of apostrophes (i.e. when there are an odd number of them between the beginning of the scoop and the current character position), there are no invalid or special characters.
- Otherwise:
  - Each `{` must match up to a `}` later, before the final `}` that closes the scoop. (This is to allow for **scoop nesting**.)
  - The following control characters are not allowed (in regex form): `[\x00-\x08\x0B-\x0C\x0E-\x1F\x7F]`

Using more than one name token in a scoop block is another form of syntax sugar. It is equivalent to having a scoop that encloses everything from the second name token encountered up to the final scoop in the scoop block. For example:

```
A { } { } B { } C { }
```

...is handled as if it had been:

```
A { } { } {B { } C { }}
```

Similarly, `A B C { }` is treated as `A {B C { }}`. So, despite appearances, a scoop block is always effectively one name token followed by one or more scoops.

A scoop block is handled by calling `.revive()` where the first argument is the initial name token concatenated with `{}` for as many (top-level) scoops in the block, and the following argument(s) are the contents of each of those scoops, as strings.

For example:

```
A {1;2;3} {4;5;6}
```
...is handled as `.revive('A{}{}', '1;2;3', '4;5;6')`.

### Binary & Unary Operators

Blotto supports the same set of **symbol-based** binary/unary operators as in JavaScript (ECMAScript 2015), with the same precedence and associativity rules. "Symbol-based" is specified here because this does *not* include the set of keyword-based operators, like `typeof` or `instanceof`. The ternary operator `a ? b : c` is also not supported.

But Blotto *does* also support some additional operators found in other languages:
- from C: unary `*` (dereference) and unary `&` (address-of)
- from Python: floor division `//` and the assignment form `//=`
- from Lua: explicit string concatenation `..` (precedence: above binary shift, but below add/subtract)

Unary operators are handled by calling `.revive(operator+"@", operand)` where `operator` is the operator as a string and `operand` is the result of reviving the operand expression. Similarly, binary operators are handled by calling `.revive("@"+operator+"@", left_operand, right_operand)`.

Note that there is no special handling for assignment operators at the Blotto language level, they are treated the same as any other kind of binary operator.

### Member Access

Named member access like `a.b` is handled as `.revive("@.(name)", operand, name)` where `operand` is the previously-revived container expression and `name` is the member name as a string.

Indexer access like `a[b]` is handled as `.revive("@[@]", container_operand, index_operand)`.

### Call Invocation

A call operation like `myfunc(1,2,3)` is handled as `.revive("@()", func, args)` where `func` is the revived "function" object and `args` is an array of the revived argument values.

Note that semicolon separators are not allowed directly in function parameters, but it works if you wrap that section in parentheses. For example, this is invalid:
```
func(a, b; c; d, e)
```
...but you could do:
```
func(a, (b; c; d), e)
```
