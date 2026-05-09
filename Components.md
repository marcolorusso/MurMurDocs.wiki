This section describes the **main components** of the MurMur plugin: `VoskSpeechComponent` and `VoskCommandComponent`.

---

## 1. VoskSpeechComponent

`VoskSpeechComponent` handles **voice recognition**.  
It has several configurable properties:

- **Waveform Mode**  
  - `PCM16 (short)`: audio captured as 16-bit PCM samples. Default and recommended.  
  - `Raw Bytes (char array)`: audio captured as raw byte array.

- **Result Type**  
  - `Partial Result`: returns intermediate recognition results as the user speaks (faster but less stable).  
  - `Stable Result`: returns final confirmed results (more accurate, slightly delayed).

- **Chunk Duration**  
  Determines the **time interval** for processing audio chunks. Shorter chunks give faster partial results but may increase CPU usage.

- **Command Table**  
  Reference to the **DataTable** containing the voice commands.

- **Language Model Table**  
  Reference to the **DataTable** with Vosk language models.

- **Use Grammar**  
  Enables a **recognition grammar** derived from the Command Table.  
  Recommended for applications that need **command-specific recognition**.  
  If disabled, recognition will be purely free-form.

- **Auto Bind Command**  
  If checked, automatically creates a `VoskCommandComponent` to bind commands from the DataTable to functions (see section below).

- **AutoStartCapturing**  
  Automatically starts capturing audio when the application begins.

---

### Useful Methods

- `StartCapture()` → begins audio capture and recognition.  
- `StopCapture()` → stops audio capture.  

> For a full list of methods, see the `.h` file of the component.

---

### Recommendations

- Typically, add this component to a **Character** or any Actor that represents a player.  
- Ensure the owner of the component can handle the commands via functions or Blueprint.

---

## 2. VoskCommandComponent

`VoskCommandComponent` **should not be added manually**.  
It is automatically created if `Auto Bind Command` is checked in `VoskSpeechComponent`.

It handles the **binding of voice commands** (from the Command DataTable) to functions via the **Reflection System**.

> **Important:** The functions that correspond to the commands **must be implemented in the same Actor that owns the `VoskSpeechComponent`**, either in C++ or Blueprint.  
> The component will automatically call these functions when the corresponding phrase is recognized.

### Function Implementation

**C++ Example**

**Header (.h):**

```cpp
UFUNCTION(BlueprintCallable, Category = "YourCategory")
void YourFunction();
```

* Function must have no parameters.
* Function name must match exactly the CommandName in the DataTable.

Implementation (.cpp):

A recommended approach is to place the gameplay logic inside a lambda function, then execute it immediately if already running on the Game Thread, otherwise schedule it on the Game Thread using `AsyncTask`.

```cpp
void AYourActor::YourFunction()
{
    UE_LOG(LogTemp, Log, TEXT("Voice command triggered"));

    auto ExecuteCommand = [this]()
    {
        if (!IsValid(this))
        {
            return;
        }

        UWorld* World = GetWorld();
        if (!IsValid(World))
        {
            return;
        }

        // Safe gameplay logic here.
        // Example: spawn actors, update components, play effects, etc.
    };

    if (!IsInGameThread())
    {
        AsyncTask(ENamedThreads::GameThread, ExecuteCommand);
        return;
    }

    ExecuteCommand();
}
```

Blueprint Alternative
* Create a function in your Actor Blueprint with the same name as in the Command DataTable.
* No need to handle GameThread manually in BP.

[[https://github.com/marcolorusso/MurMurDocs/blob/main/images/BP_example.jpg|alt=BP_example]]

Next: [Advanced Usage](./Advanced%20Usage)
