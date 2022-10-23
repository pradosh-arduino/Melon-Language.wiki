## If conditions
So you have 2 variable let's say those are:
```lua
hex hello = 3F ? Locked = false
hex world = 3F ? Locked = false
```
and you want to check if it's equal or not so we do:
```lua
if(hello == world)
   println
   "Equal"
if-end
```
but there is no else conditions, if you want to get opposite output just use `!=` (user opposite operator instead of else)
```lua
if(hello != world)
   println
   "Not%0aEqual"
if-end
```

### Hex Variable Operators
Hex Variable Operators are:
```lua
==
```
```lua
!=
```
```lua
>=
```
```lua
<=
```
```lua
>
```
```lua
<
```

### String Variable Operators
```lua
==
```
```lua
!=
```

### Bool Variable Operators
```lua
==
```
```lua
!=
```