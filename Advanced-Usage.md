This section explains how to use the **VoskSpeechComponent** in a more flexible way, without relying on the automatic command binding.

---

## Using Delegates

The `VoskSpeechComponent` exposes two main delegates:

- **OnResult**  
  Triggered when a **stable recognition result** is available.  
  Use this if you want to process only confirmed phrases.

- **OnPartialResult**  
  Triggered when a **partial recognition result** is available while the user is still speaking.  
  Useful for fast feedback or interactive applications, but may be less accurate.

---

### C++ Example

```cpp
// Bind stable result
VoiceRecognitionComponent->OnResult.AddDynamic(this, &AMyActor::OnVoiceResult);

// Bind partial result
VoiceRecognitionComponent->OnPartialResult.AddDynamic(this, &AMyActor::OnVoicePartial);

// Implement your functions in the same Actor
void AMyActor::OnVoiceResult(const FString& RecognizedText)
{
    // Handle final result
}

void AMyActor::OnVoicePartial(const FString& PartialText)
{
    // Handle partial result
}
```
---

### Blueprint Example

1. Ensure you have a reference to the `VoskSpeechComponent` in your Actor (it does not need to be on the same Actor).  
2. In the Blueprint editor, drag the **OnResult** and **OnPartialResult** events from the referenced component.  
3. Connect them to your custom logic (e.g., trigger actions based on recognized phrases).  

> Note: You do not need to handle the GameThread in Blueprint; it is managed automatically.

---

## VoxEngineSubsystem

The `UVoxEngineSubsystem` is the **core GameInstance subsystem** of the MurMur plugin.  
It manages the interaction between the engine, the microphone input, and the `VoskSpeechComponent` currently registered with the subsystem.

---

### Main Responsibilities

- **Register and manage a single VoskSpeechComponent**  
  - `RegisterSpeechComponent(UVoskSpeechComponent* InSpeechComponent)`  
  - `GetSpeechComponent()` returns the currently registered component.

- **Language Management**  
  - `SetCurrentLanguage(EVoskLanguage NewLanguage)`  
  - `GetCurrentLanguage()`  
  - `GetAvailableLanguages()`  
  - Delegate: `OnLanguageChanged` (triggered when the language is changed)  
  - `RegisterAvailableLanguages()` allows registering supported languages.  
  - `SaveLanguage()` / `LoadLanguage()` for persistence.

- **Input Device Management**  
  - `SetCurrentInputDevice(FString DeviceName, int32 DeviceIndex)`  
  - `GetCurrentInputDevice() / GetCurrentInputDeviceIndex()`  
  - `IsCapturing() / SetCapturing()`  
  - Delegate: `OnInputDeviceChanged`

- **Recognition Buffer**  
  - `AccumulateResultBuffer(const FVoskRecognitionResult& Result)` stores recognized text over time.  
  - `ResultBuffer` and `LastProcessedText` hold the accumulated or last processed recognition text (mainly for visualization).

---

### Usage Tips

- Access the subsystem from **any Actor or component** via:

```cpp
UVoxEngineSubsystem* VoxSubsystem = = GetWorld()->GetGameInstance()->GetSubsystem<UVoxEngineSubsystem>();
```

Use it for:
* Switching the current language at runtime.
* Accessing or changing the microphone input device.
* Querying or registering the active VoskSpeechComponent.

Delegates (OnLanguageChanged, OnInputDeviceChanged) allow subscribing to events globally, making it useful for UI updates or dynamic logic.

The VoxEngineSubsystem is the central hub for advanced voice recognition usage.
Most custom logic, runtime language switching, or input device handling should go through this subsystem rather than directly via individual VoskSpeechComponent.


> **Important:** Currently, the subsystem supports **only one `VoskSpeechComponent` at a time**.
> The registered component handles all voice recognition, command binding, and audio capture. In future versions, the system may support **multiple `VoskSpeechComponent` instances**