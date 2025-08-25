## Can I add multi-word phrases in a GrammarRecognizer?
✅ Yes. You can add composed phrases (e.g. `"open door"`) as a **single grammar element**.  
The recognizer will treat the whole phrase as one unit, not as separate words.  

---

## Unreal Engine crashes when executing a voice command
This usually happens if the cpp command function is executed outside the **GameThread**.  
To fix it, make sure your cpp function is dispatched safely on the GameThread.
No need to handle GameThread manually in BP.

---

## My microphone is not detected, even if capturing started
- Make sure your microphone is physically connected  
- Verify it is enabled in your OS settings  
- Restart Unreal after plugging it in (sometimes UE does not refresh devices automatically)  
- Check your `DefaultEngine.ini` and ensure that the **Voice system is enabled**:

```ini
[Voice]
bEnabled=true
```

---

## My command is recognized with StableResult but not with PartialResult

This can happen if:

- The phrase is too long, and  
- The **Chunk Duration** is too small.  

If chunks are too short, the model only sees fragments of the phrase, making recognition unreliable.  
Try increasing the chunk size until the phrase is detected correctly.

👉 **Trade-off**:  
- Larger chunks = higher latency, but more reliable recognition (especially for long phrases)  
- Smaller chunks = lower latency, but better suited for short commands  

💡 **Best practice**: Keep commands short and concise, and use smaller chunk durations for responsiveness.

---

## Performance impact with large models

Large models can use significant **CPU** and **RAM**.
If performance is an issue:
- Use smaller Vosk models where possible  
- Consider reducing **Chunk Duration** (smaller buffers = faster response)

