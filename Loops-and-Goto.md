a loop is a sequence of instructions that is continually repeated

## Goto Loops
Let's say you need to make a script that adds a number infinitely. you can use `goto` for that here is a example

the code you want to loop:
```lua
{
    +
    ;
}
```
here is how you add a loop:
```lua
{
    +
    ;
    
    goto
    start
}
```

the `goto \n start` will make the script run forever

you can even use goto with timers like this:
```lua
{
    +
    ;

    sleep
    1000
    
    goto
    start
}
```
even you can exit the script by using:
```lua
{
    +

    goto
    last

    // this code will not run
    ;
}
```

![sep](https://github.com/pradosh-arduino/Melon-Language/blob/main/seperator.png)
## For Loops
- `For` Loop Syntax
```js
    for i=0; i-10; i=+1
        // Code here
    fo-end
```
`i` stands for variable name. `i-10` means `0 till 10` equivalent to `i<10` in C. the `i=+1` stands for increment `i` by 1 equivalent to `i++` in C

- For Loops are also castable
**Example:**
```js
    for i={hexvar1}; i-{hexvar2}; i=+1
        // Code here
    fo-end
```