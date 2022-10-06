If you want to add Melon Language to Environment variables, So you can use it anywhere on the system

**Step 1:** Open Search and type `Environment Variables`
![ev1](https://user-images.githubusercontent.com/69463173/188602404-1a28bbf0-b6e8-42c0-bbbb-f41f556178fe.PNG)

**Step 2:** Click `Environment Variables...`

![ev2](https://user-images.githubusercontent.com/69463173/188602718-e2c51f7d-450f-4156-96b5-6dee73c99171.PNG)

**Step 3:** Scroll until you find path and click `Edit`
![ev2](https://user-images.githubusercontent.com/69463173/188602985-d6ef2a18-44e3-4815-abfe-e2933fa6ed06.PNG)

**Step 4:** Click `New` and add the path to `Melon_Language.exe`

**Step 5:** Click `Ok` Multiple times

---
OR
---

**Step 1:** Open `cmd.exe` and type `setx path "<path/to/melon_language.exe>"`

**WARNING:** This Method replaces the last variable of the path, make sure you have a empty value at the end Like:
```
%PATH%=C:\Windows;C:\
```
if it was like that the last, in our case `C:\` will be replaced with Melon's Path

if it was like this:
```
%PATH%=C:\Windows;C:\;
```
You are good to go!

