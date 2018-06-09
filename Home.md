
### Sub-Tokens

All tokens are array-like: `token.length` must be defined and specifies the number of sub-tokens (which may be zero), while `token[n]` retrieves the `n`th sub-token, where `0 <= n < token.length`.

### Token Flags

*(Note: The following flags should only be set if they can be guaranteed to hold true. If a rule is broken, the results are undefined.)*

If `token.doesNotBlock` is `true`, then evaluating the token **must not** return a `Promise` object.

If `token.doesNotModify` is `true`, then evaluating the token **must not** involve any kind of **side-effects**: there is no state modification, no output, no HTTP requests or anything like that. The evaluation function is **idempotent**.

If `token.isDeterministic` is `true`, then the result of evaluating the token **must be** guaranteed to be identical every time the token is evaluated with the an identical set of input values, regardless of context. By "identical" here we mean according to `Object.is()` equality rules.

### Lazy Evaluation

A `CallToken` can support **lazy evaluation** by providing a `.lazy()` method that takes one parameter: a `LazyEvaluator` object. This method may be called several times for a single expression, each time with the same evaluator object. The lazy method is only consulted if there are two or more subexpression tokens involved, and it **may** also not be consulted if it is determined that none of the subexpression tokens have side-effects.

The members of a lazy evaluator are as follows:

`.i`: The index of the subexpression token starting from 0. Read-only.
`.value`: The value of the last subexpression to be evaluated. Read-only.
`.next_i`: The next index to attempt to read after this. Initially will be `i+1`, but the evaluator may modify it.
`.stop_i`: The total number of subexpressions. Must be at least 2.
`.func`: Initially the equivalent of `callToken.lazy.bind(callToken)`. May be overridden.

### Open Tokens

A token is considered **open** if either of the following is true:
* It is a **ScopeGetToken** or **ScopeSetToken**, but its `.scope` is `null` (i.e. it has not been **bound** to a scope)
* It relies on one or more tokens that are themselves **open** in order to evaluate

### Call Token Targets

The target function of a `FunctionCallToken`, or the target method of a `MethodCallToken`, is called the **target callable**. A target callable **must** be a true function object (i.e. `typeof targetCallable` must be `'function'`) and it **may** have the following optional members:

If `targetCallable.doesNotBlock` is `true`, then `targetCallable()` **must not** return a `Promise` object.

If `targetCallable.isStateless` is `true`, then `targetCallable()` **must always** return the same value given the same parameters &mdash; i.e., it has no **hidden state** that gives different return values at different times. It must be the exact same value (according to `Object.is()` equality rules), not just an "equivalent". Note that it is acceptable for a stateless callable to sometimes return an immediate value and sometimes returns a `Promise` that resolves to that same value -- these are considered equivalent. Note that it is possible for a callable to be considered stateless but not **side effect-free** -- for example, if it writes a message to debug log output, or deliberately pauses for a few seconds before it returns.

If `targetCallable.doesNotModify` is `true`, then calling `targetCallable()` with any set of parameters must have **no side-effects**, meaning it does not change any variables or fields outside of itself, does not write any sort of output or make any sort of request, does not deliberately pause execution for any length of time, and so on. Note that it is possible for a callable to be side effect-free but not **stateless** -- for example, a function that returns the current time.

If `targetCallable.isStateless` and `targetCallable.doesNotModify` are **both** true, then the callable is considered **pure**, which has a number of potentially useful properties, for example:
* The value could be calculated once (for a set of known parameters) and then the return value cached for re-use instead of actually calling the function/method again
* If the return value of a pure callable is not actually getting used for a particular call, it is effectively doing nothing, so that call can be safely eliminated
* It is OK for a token transformation to expand an expression so a pure function is called several times instead of just once. For example, if you have the expression `a() * 3` and for some reason you want to transform it to `a() + a() + a()`, this would be fine if `a()` is known to be pure. If not, you would have to do something like: `(v => v + v + v)(a())`.

Defining `targetCallable.lazy = function(obj) { /* ... */ }` provides a **lazily-evaluating alternative** to calling `targetCallable(...)` with all parameters already evaluated. There must be at least two parameters for lazy evaluation to occur. What happens in lazy evaluation is this: to start, the first parameter is evaluated, and put into an object like `obj = {value:firstValue, next_i:1, stop_i:parameterCount, func:targetCallable.lazy}`. `targetCallable.lazy(obj)` is called, and if this function does not modify `obj` then the second value will be evaluated, and the lazy evaluator will be called again -- this time with `obj.value` set to the second value, and `obj.next_i` is incremented to `2`. The process repeats until `obj.next_i >= obj.stop_i`, indicating that all relevant values have been inspected and the last returned value from the lazy evaluator is the final result of the evaluation. So, the lazy evaluator can **short-circuit** evaluation by setting `obj.next_i = obj.stop_i` before it returns. The evaluator can also replace itself for future values within the same evaluation by replacing `obj.func`, if necessary. Changing `obj.value` has no effect -- it is only the returned value that matters. It is acceptable for a lazy evaluator to return a `Promise` **unless** the original `targetCallable` had its `.doesNotBlock` flag set (at the time that `targetCallable.lazy()` was originally called). If you do return a `Promise` it will need to be resolved before the `obj` object is inspected and the lazy evaluation cycle can continue.
