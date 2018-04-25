Welcome to the top-down-ctf wiki!

## Tech Stack

- Unity v2017+
- Visual Studio
- StyleCop

## Conventions

### Git

- One review from someone other than the requester required to merge to master
- Prefer `name-of-feature` style branch names

### Unity

- File system:
```
Assets/
  _Scenes/
  Prefabs/
  Scripts/
  Materials/
  Etc...
```

### Visual Studio

- Full style rules are described in [Settings.StyleCop](https://github.com/Sergeant-Jaeger/top-down-ctf/blob/master/Settings.StyleCop)
  - No tabs allowed
  - Ugly ass brackets, C# style:
    ```
    if (condition)
    {
      // Code here
    }
    else
    {
      // Code here
    }
    ```