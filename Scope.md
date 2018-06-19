
# Names

Valid scope member names must not contain whitespace or any of the following characters:

`.,[](){}<>=!+-*/%^&|'"~\;?:`

# Members

## `scope.parentScope`
The **Scope** that spawned this one, or `null` if this is a root.

## `scope.open()`
Spawns a new **Scope** from this one and returns it.

## `scope.close()`
Closing a scope means that no new members can be added to it. This is an irreversible action that should only be done once you are sure the scope is complete. Returns `scope`.

## `scope.defineConstant()`
`scope.defineConstant(name, value [, typeDef])` adds a read-only value member to the scope. An error will be thrown if the scope is closed, or if there is any existing member with the same name at this scope depth. Returns `scope`.

## `scope.declareVariable()`
`scope.declareVariable(name, value [, typeDef])` adds a read/write value member to the scope. An error will be thrown if the scope is closed, or if there is any existing member with the same name at this scope depth. Returns `scope`.

## `scope.find()`
`scope.find(name)` looks through the scope hierarchy for a member that has the given name.

If it is found, the **Scope** object that the member was defined on is returned.

If no member was found, then:
- if every scope level is closed, an error is thrown
- otherwise (i.e. if at least one scope level has not yet been closed), `null` is returned

## `scope.getHiddenMembers()`
If this scope has defined any members with the same name as a member defined in one of the scope's ancestors, this method will return a plain object where each key is the name of one of these members and each corresponding value is the **Scope** object that defined the member that has been hidden.

If there were no such members, `null` is returned.
