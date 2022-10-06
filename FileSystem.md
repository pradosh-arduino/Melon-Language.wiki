## importing library
```lua
importl
FileSystem
```

## Creating File
```lua
createFile("test.txt")
```

## Writing to a File
```lua
writeFile("test.txt", "This%0aFile%0ais%0aTest!")
```

## Appending a text to file
```lua
appendFile("test.txt", "%0bNicee!")
```

## Reading a file
```lua
foo = readFile("test.txt")
```

## Renaming or Moving a file
```lua
moveFile("test.txt", "test2.txt")
```

## Deleting a file
```lua
deleteFile("test2.txt");
```