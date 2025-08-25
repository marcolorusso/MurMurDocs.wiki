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


