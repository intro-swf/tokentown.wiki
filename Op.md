
## `op.evaluator`

`op.evaluator` must be defined, and is always a function. It takes the same number of arguments as the number of subops in `op`, and the values that it is called with are the evaluated results of those subops. The return value of the evaluator may be a literal value or a `Promise`, unless the evaluator has its `.doNotBlock` flag set (see below).

There are a number of **optional** members that can be defined on `op.evaluator`:

### `op.evaluator.doesNotBlock`
If this member is present it must be set to `true`. This is a guarantee that the evaluator will never return a `Promise`, only a direct value. (If an evaluator makes this guarantee and then *does* return a `Promise`, the resulting behavior is undefined.)

### `op.evaluator.blocksForever`
If this member is present it must be set to `true`. This is a guarantee that **if** the evaluator returns a `Promise`, that `Promise` is guaranteed to **never resolve**.

### `op.evaluator.doesNotModify`
If this member is present it must be set to `true`. This is a guarantee that the evaluator's operation is "read-only": it does not change any kind of internal state, it does not send output or make HTTP requests or play a sound or have any kind of other side-effects.

### `op.evaluator.isDeterministic`
If this member is present it must be set to `true`. This is a guarantee that the evaluator's return value will always be the same if it is given the same set of input values, and has no "hidden state". Here the definition of **same value** is according to `Object.is(a, b)` equality rules.

**Note:** It is acceptable for a deterministic evaluator called with the same input values to sometimes return a value and sometimes return a `Promise` that resolves to that same value (providing it is not also marked `.doNotBlock`, of course).

### `op.evaluator.lazy`
If this member is present it must be a function that provides equivalent functionality to `op.evaluator`, except that instead of taking the entire set of values from its subops as arguments, it receives those values one-at-a-time through a special interface.
