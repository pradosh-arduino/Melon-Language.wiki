## Timers
Say your running a code like this:

```lua
{
    +
    ;
}
```

and the code exits soo quickly you can use `sleep` to stop the current thread for a particular amount of time like this

```lua
{
    +
    ;

    sleep
    1000
}
```
the sleep is on milliseconds so 1000 milliseconds is 1 second