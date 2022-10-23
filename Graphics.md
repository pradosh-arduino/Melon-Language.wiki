## println
If you want to print a word and goto next line you can use println here is an example
```c
{
    println
    "Hello%0aWorld!"
}
```
### casting variables
```c
{
    println
    {test}
}
```
### casting variables with format
```c
{
    println
    {test.hex}
}
```
It prints the value in hexadecimal format.

but make sure you import graphics, if not use this
```c
{
    importl
    graphics

    println
    "Hello%0aWorld!"
}
```

![sep](https://github.com/pradosh-arduino/Melon-Language/blob/main/seperator.png)
## printf
If you want to print a word you can use printf here is an example
```js
{
    importl
    graphics

    printf
    "Hello%0aWorld!"
}
```

![sep](https://github.com/pradosh-arduino/Melon-Language/blob/main/seperator.png)
## colour
If you want to change the colour of the background or foreground colour use colour
here is a chart of all colour numbers
| colour | code |
|--------|------|
| Black |0|
| Blue|	9|
| Cyan|	11|
| DarkBlue|1|
| DarkCyan|3|
| DarkGray|8|
| DarkGreen|2|
| DarkMagenta|5|
| DarkRed|4|
| DarkYellow|6|
| Gray|7|
| Green|10|
| Magenta|13|
| Red|12|
| White|15|
| Yellow|14|

- Example
```lua
{
    colour 0, 2
}
```

![sep](https://github.com/pradosh-arduino/Melon-Language/blob/main/seperator.png)
## set-cursor-pos
it sets the cursor pos
`set-cursor-pos <next line> x, y`