
# Static

## `TypeDef.ANY`
Describes any JavaScript value.

## `TypeDef.INTEGER`
Describes a value `v` where `(typeof v === 'number' && Math.floor(v) === v)`.

## `TypeDef.SAFE_INTEGER`
Describes a value `v` where `Number.isSafeInteger(v)` is true.

## `TypeDef.INT32`
Describes a value `v` where `(v|0 === v)`.

## `TypeDef.UINT32`
Describes a value `v` where `(v>>>0 === v)`.

## `TypeDef.INT64`
Describes a value `v` where:

```
(
  Number.isSafeInteger(v)
  ||
  (typeof v === 'object'&& v !== null
   && typeof v.hi === 'number' && typeof v.lo === 'number'
   && v.hi === v.hi|0 && v.lo === v.lo|0)
)
```

## `TypeDef.FLOAT32`
Describes a value `v` where `new Float32Array([v])[0] === v`.

## `TypeDef.FLOAT64`
Describes a value `v` where `typeof v === 'number'`.

## `TypeDef.NUMBER`
Same as `TypeDef.FLOAT64`.

## `TypeDef.STRING`
Describes a value `v` where `typeof v === 'string'`.

## `TypeDef.BOOLEAN`
Describes a value `v` where `typeof v === 'boolean'`.

# Constructor

## `new TypeDef.Match()`
`new TypeDef.Match(regex)` creates a new **TypeDef** that describes a value that matches the given regular expression as a string.
