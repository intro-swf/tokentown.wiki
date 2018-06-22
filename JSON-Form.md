The simplest JSON form is an array containing one element, a string, that is interpreted as a [[Blotto]] snippet:

```
["myfunc(1, 2, 3)"]
```

An array of arrays can be used to form a block:

```
[["myfunc_A(1, 2, 3)"], ["myfunc_B(4, 5, 6)"], ["myfunc_C(7, 8, 9)"]]
```

...and an empty array `[]` can be used for an empty block/no-op. Note that you can use the Blotto semicolon `;` to achieve the same result in a single snippet, e.g. `["myfunc_A(1, 2, 3); myfunc_B(4, 5, 6); myfunc_C(7, 8, 9)"]`.

A long snippet can be broken up into two or more strings by ending each piece of the snippet except the last with the formfeed character, which in JSON can be written as `\f`. This works even in the middle of a string:

```
["text = 'This is an incredibly long string that would be \f",
         "uncomfortable to have all on one line so it is split \f",
         "into several chunks.'"]
```

The formfeed character can still be embedded inside a terminated string though, like `["formfeed='\f'"]` &mdash; it only has special meaning when it's the final character in a snippet string.

The at symbol `@` can be used as a placeholder for values that are supplied as array elements after the Blotto snippet. For example:

```
["@ + @", 10, 300]
```

...is equivalent to `["10 + 300"]`. Note that `true`, `false` and `null` are treated like any other named value by Blotto. Arrays are treated as subexpressions. Non-array objects are invalid content, reserved for future use.

If `!` is used as a value suffix in the snippet, then this is expanded to a function call where all placeholder values are used as parameters. For example:

```
["myfunc!", 1, 2, 3]
```

...is equivalent to `["myfunc(@, @, @)", 1, 2, 3]`.

Similarly, a Blotto tract that contains a single `!` character:

```
["tract = {!}", 1, 2, 3]
```

...is expanded to include all the placeholder values, in this case equivalent to:

```
["tract = {@, @, @}", 1, 2, 3]
```
