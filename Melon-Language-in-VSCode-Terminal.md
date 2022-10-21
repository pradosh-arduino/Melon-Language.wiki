**if you want to add Melon Language to VSCode Terminal you can do that**

**Step 1:** Open *VSCode* and Press `Ctrl+Shift+P` and then type `Open User Settings (JSON)`

![vsml1](https://user-images.githubusercontent.com/69463173/197207557-602f8125-4a1d-42c4-9d38-3453b7209a13.png)

**Step 2:** In the *settings.json* find the line where it tells
```js
"terminal.integrated.profiles.windows"
```
and under it paste the following code
```js
"Melon Language": {
    "path": /path/to/Melon_Language.exe",
    "args": [
        "--output-path",
        "#this#",
        "--program-path",
        "#this#",
        "--clear-logs",
        "true"
        // Or any arguments
    ]
}
```

**Step 3:** Save the file!

**Now you should see `Melon Language` On VSCode**

![vsml2](https://user-images.githubusercontent.com/69463173/197208487-0f4d486b-0811-40ef-a7d8-9d194a877da8.png)
