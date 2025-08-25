## Can I add multi-word phrases in a GrammarRecognizer?
✅ Yes. You can add composed phrases (e.g. `"open door"`) as a **single grammar element**.  
The recognizer will treat the whole phrase as one unit, not as separate words.  

---

## Unreal Engine crashes when executing a voice command
This usually happens if the command function is executed outside the **GameThread**.  
To fix it, make sure your cpp function is dispatched safely on the GameThread.
BP function not need...

---

