
## JSON Form

The JSON form of an Op is always an array.

### Blotto Snippet

In the most common form, the Op array's first element is a string containing a valid [[Blotto]] expression snippet:

```
["func(1, 2, 3)"]
```

Any placeholders in the snippet are matched up to further elements in the array. For example, an equivalent to the above:

```
["func(@, @, @)", 1, 2, 3]
```

If the final character is exclamation mark `!` then this expands to a function call that uses all available values. So a third equivalent would be:

```
["func!", 1, 2, 3]
```

### Blocks

A **block** can be represented in JSON by an array in which the first element is itself an array, or the array has a length of zero (i.e. an empty block/no-op).

An alternative is to use the Blotto semicolon `;` to join several snippets into one. So for example:

```
["funcA(1,2,3); funcB(4,5,6)"]
```
...is equivalent to:
```
[["funcA(1,2,3)"], ["funcB(4,5,6)"]]
```

## Instance Members

### `op.unexpanded`

`op.unexpanded` must be either:
- a read-only plain object where each key is the name of a macro op that this op relies on to evaluate, and each value is `true`
- `null` if no such macros exist

### `op.expand()`

`op.expand(macros)` takes a set of macro handlers and returns either a new copy of `op` where all MacroOps Have been expanded to full Ops, or if no such substitutions were possible, returns `op` itself. `macros` should be a plain object `{macroName: macroHandler, macroName2: macroHandler2, ...}` where each macro handler is a function that takes a JSON representation of a macro and returns an Op for it.

### `op.evaluator`

`op.evaluator` must be defined, and is always a function. It takes the same number of arguments as the number of subops in `op`, and the values that it is called with are the evaluated results of those subops. The return value of the evaluator may be a literal value or a `Promise`, unless the evaluator has its `.doNotBlock` flag set (see below).

There are a number of **optional** members that can be defined on `op.evaluator`:

#### `op.evaluator.blocksForever`
If this member is present it must be set to `true`. This is a guarantee that **if** the evaluator returns a `Promise`, that `Promise` is guaranteed to **never resolve**.

#### `op.evaluator.doesNotBlock`
If this member is present it must be set to `true`. This is a guarantee that the evaluator will never return a `Promise`, only a direct value.

If an evaluator makes this guarantee and then *does* return a `Promise`, the resulting behavior is undefined.

Note that is technically *not* contradictory for `.blocksForever` and `.doesNotBlock` to both be set, since `.blocksForever` does not *require* blocking to occur &mdash; it only specifies what happens if it does.

#### `op.evaluator.doesNotModify`
If this member is present it must be set to `true`. This is a guarantee that the evaluator's operation is "read-only": it does not change any kind of internal state, it does not send output or make HTTP requests or play a sound or have any kind of other side-effects.

#### `op.evaluator.isDeterministic`
If this member is present it must be set to `true`. This is a guarantee that the evaluator's return value will always be the same if it is given the same set of input values. Here the definition of **same value** is according to `Object.is(a, b)` equality rules.

**Note:** It is acceptable for a deterministic evaluator called with the same input values to sometimes return a value and sometimes return a `Promise` that resolves to that same value (providing it is not also marked `.doNotBlock`, of course).

#### `op.evaluator.lazy`
If this member is present it must be a function that provides equivalent functionality to `op.evaluator` (and must equally honor settings such as `op.evaluator.doesNotBlock`), except that instead of taking the entire set of values from its subops as arguments, it receives those values one-at-a-time across multiple calls with a single argument: a special object called the **lazifier** (see below). One lazifier object will be consistently re-used over the lifetime of one lazy evaluation.

The `.lazy()` alternative will be consulted if and only if:
* it is defined
* `op` has **at least two** subops
* at least one of the subops does not make **all 3** of the following guarantees:
  * it does not block
  * it does not change state/have side-effects
  * it is deterministic

...or, in JavaScript terms:

```
   'lazy' in op.evaluator
&& op.length >= 2
&& [].some.call(op, subop =>
                   !subop.evaluator.doesNotBlock
                || !subop.evaluator.isDeterministic
                || !subop.evaluator.doesNotModify)
```

It is necessary, therefore, to always provide a fully-working `evaluator` function, and not just a dummy function with the only real implementation in `evaluator.lazy`.

##### `lazifier.i`
The index of the subop to be most recently evaluated, `op[0 <= lazifier.i < op.length]`. The first time a lazy evaluator is called, `lazifier.i` will always be zero. When the lazy evaluator returns (and if it returns a `Promise`, after that has been resolved) the value of `lazifier.next_i` will be consulted. If `lazifier.next_i >= lazifier.stop_i`, the returned/resolved value from the lazy evaluator will become the final result of the lazy evaluation. Otherwise, subop `op[lazifier.next_i]` will be evaluated, then the lazifier object will be updated to reflect this new evaluation, and the lazy evaluator is called on it again.

##### `lazifier.next_i`
The index of the next subop to be evaluated after this one. By default this will be `lazifier.i + 1`, but a lazy evaluator can modify this to **short-circuit** (skip over without evaluating) some of its subops &mdash; or even to loop back and re-evaluate an earlier subop.

##### `lazifier.stop_i`
This is the same as `op.length`, the total number of subops involved. It is consulted when determining if all relevant subops have been processed and evaluation is over, i.e. when `lazifier.next_i >= lazifier.stop_i`.

##### `lazifier.value`
The evaluated result of subop `op[lazifier.i]`.

### `op.doesNotModify`
A read-only property. Will be `true` if and only if the evaluator and every subop is marked as non-modifying.

In JavaScript terms:

```
op.doesNotModify === !!op.evaluator.doesNotModify
                     && [].every.call(op, subop => subop.doesNotModify)
```

### `op.doesNotBlock`
A read-only property. Will be `true` if and only if the evaluator and every subop is marked as non-blocking.

In JavaScript terms:

```
op.doesNotBlock === !!op.evaluator.doesNotBlock
                    && [].every.call(op, subop => subop.doesNotBlock)
```

## `op.doesNotBlockTemporarily`
A read-only property. Will be `true` if and only if the `op`'s evaluator is marked as **either non-blocking or forever-blocking**, and the same holds true recursively for every subop.

In JavaScript terms:

```
op.doesNotBlockTemporarily === (!!op.evaluator.doesNotBlock
                                 || !!op.evaluator.blocksForever)
                               && [].every.call(op,
                                 subop => subop.doesNotBlockTemporarily)
```

### `op.isDeterministic`
A read-only property. Will be `true` if and only if the evaluator and every subop is marked as deterministic.

In JavaScript terms:

```
op.isDeterministic === !!op.evaluator.isDeterministic
                       && [].every.call(op, subop => subop.isDeterministic)
```

### `op.comma()`
`op.comma(op [, op, ...])` or `op.comma(op_array)` produces a new op that evaluates this op and then the list of other ops in turn, and evaluates to the final value of the last op.

Note that there **may** be optimizations to produce the simplest output with equivalent operation, such as merging comma-blocks instead of nesting them, or the elimination of deterministic non-blocking ops without side-effects if they are not the final op in the comma-block. No such optimizations are *required*, however &mdash; this is considered an implementation detail.

### `op.then()`
`op.then(then_op [, else_op])` produces a **conditional** op that first evaluates `op`. If the value is logically true, `then_op` is evaluated and the result of that is the final result. If the value is logically false, `else_op` if evaluated and the final result of that is used -- or, if `else_op` was not specified, the final result value is `undefined`.

### `op.else()`
`op.else(else_op)` is only valid if `op` is a not only a **conditional** op (for example, the result of `op.then()`) but an **open-else** conditional op. An open-else conditional is defined recursively as one where either of the following is true:
* `else_op` was unspecified, or:
* `else_op` is an open-else conditional.

The result is a new conditional op that is a copy of `op`, except that the final unspecified `else_op` in the chain has now been specified.

### `op.switch_full()`
`op.switch_full(case_array)` (where `case_array` is an array of `[case_or_default, case_handler_op]` pair arrays) produces an op that:
* evaluates `op`
* for each entry pair in the `case_array`:
  * if `case_or_default` is an op that evaluates to a value that is `===` equivalent to the value for `op`:
    * evaluate the second entry (`case_handler_op`) for this case, and every subsequent case in `case_array`
    * produce the final value: `undefined`
* if no matching cases were found, iterate `case_array` again:
  * if `case_or_default` is the string `'default'`:
    * evaluate the second entry (`case_handler_op`) for this case, and every subsequent case in `case_array`
* produce the final value: `undefined`

### `op.switch_simple()`
`op.switch_simple(case_array)` (where `case_array` is an array of `[case_or_default, case_handler_op]` pair arrays) produces an op that:
* evaluates `op`
* for each entry pair in the `case_array`:
  * if `case_or_default` is an op that evaluates to a value that is `===` equivalent to the value for `op`:
    * evaluate the second entry (`case_handler_op`) for this case, and use this for the final result value
* if no matching cases were found, iterate `case_array` again:
  * if `case_or_default` is the string `'default'`:
    * evaluate the second entry (`case_handler_op`) for this case, and use this for the final result value
* if no defaults were found either, produce the final value: `undefined`

