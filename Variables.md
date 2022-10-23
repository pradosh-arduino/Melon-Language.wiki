![sep](https://github.com/pradosh-arduino/Melon-Language/blob/main/seperator.png)
## What are variables?
variable is a named memory location which stores data. Melon has 3 data types they are `string`, `hex`, `bool`

![sep](https://github.com/pradosh-arduino/Melon-Language/blob/main/seperator.png)
## How to use it?
 **Step: 1:** Open Melon Language CLI and create a new project
 
 **Step: 2** let's say we want to create a hexadecimal variable, we should do:
```js
hex Test = 3E ? Locked = false
```

we can use the same for `string` and `bool`. the `hex` stands for hexadecimal and then the name of your variable then we type `=` to assign a value to the variable. declaration is not possible in melon. then we have `Locked` which makes the variable editable or not if it was `Locked = true` the variable is a constant if not it's dynamic

![sep](https://github.com/pradosh-arduino/Melon-Language/blob/main/seperator.png)
Good Practice : **Always delete the variable at the end of the code**
```lua
delete <varName>
```
or
```lua
delete <var1>, <var1>
```