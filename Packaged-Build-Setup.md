To ensure the plugin works correctly in a packaged build, follow these steps:

1. **Copy Plugin DLLs**  
   All DLLs located in `[YourProject]/Plugins/VoxCore/Binaries/Win64` must be copied to `[YourProject]/Binaries/Win64`.  

   This can be done **manually** or **automatically** by modifying your project's `Build.cs`:

   ```csharp
   string PluginBinariesPath = Path.Combine(ModuleDirectory, "..", "..", "Plugins", "VoxCore", "Binaries", "Win64");
   string[] DLLs = { "libvosk.dll", "libgcc_s_seh-1.dll", "libstdc++-6.dll", "libwinpthread-1.dll" };

   foreach (var dll in DLLs)
   {
    string FullPath = Path.Combine(PluginBinariesPath, dll);
    if (File.Exists(FullPath))
    {
        RuntimeDependencies.Add(
            Path.Combine("$(ProjectDir)", "Binaries", "Win64", dll),
            FullPath,
            StagedFileType.NonUFS
        );
    }
    else
    {
        System.Console.WriteLine($"Warning: {dll} not found in {PluginBinariesPath}. Skipping RuntimeDependency.");
    }
   }
   ```

2. **Copy Vosk Models**
   After packaging, manually copy the `VoskModels` folder (or whatever name you used for the models folder) into the packaged version of the project, at the same level as the `Content` folder. This ensures that the voice recognition system can access the models at runtime.