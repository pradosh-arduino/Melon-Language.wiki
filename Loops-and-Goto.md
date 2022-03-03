a loop is a sequence of instructions that is continually repeated

# using Loops
Let's say you need to make a script that adds a number infinitely. you can use `goto` for that here is a example

the code you want to loop:
```
{
    +
    ;
}
```
here is how you add a loop:
```
{
    +
    ;
    
    goto
    start
}
```

the `goto \n start` will make the script run forever

you can even use goto with timers like this:
```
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
```
{
    +

    goto
    end

    // this code will not run
    ;
}
```