A macro is a kind of [[Op]] that cannot have sub-ops (`.length` is always `0`).

### `new Op.Macro(jsonForm)`

Constructor for a macro. `jsonForm` must either be:
- an array where the first element is a string and the rest (if any) are JSON-compatible values
- a string that can be parsed as JSON to produce an array where the first element is a string
