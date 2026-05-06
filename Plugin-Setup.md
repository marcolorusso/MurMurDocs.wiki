This page explains how to **enable the MurMur plugin** and configure the **microphone input** in your Unreal Engine project.

---

## Steps

1. **Create a new Unreal Project** or open an existing Unreal project.

2. **Enable the Plugin**
   - Go to `Edit` → `Plugins`
   - Type `MurMur` in the search box
   - Tick the checkbox to enable the plugin  
     *(Editor restart needed)*

3. **Copy required DLLs**

Copy all DLL files from:
```text
[PluginFolder]/Source/ThirdParty/VoskLib/Bin/Win64
```
to
```text
[PluginFolder]/Binaries/Win64
```

4. **Add the following lines** to your project's `Config/DefaultEngine.ini`:

```ini
[Voice]
bEnabled=True
```

Next: [Download Languade Models](./Download%20Language%20Models)


