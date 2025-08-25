In this section, you will learn how to **download and set up Vosk language models** for the MurMur plugin.

Vosk models are required for the plugin to recognize speech in different languages.  
Each model contains the acoustic and language data needed for offline speech recognition.

---

## Steps

1. Visit the official Vosk models page:  
   [https://alphacephei.com/vosk/models](https://alphacephei.com/vosk/models)

2. Choose the model(s) you need for your project.  
   - For English (small model, fast): `vosk-model-small-en-us-0.15`  
   - For other languages, check the list on the website.

3. Download the model and **extract it** into your Unreal project folder, for example:  

```
Content/VoskModels/vosk-model-small-en-us-0.15/
```

Next: [DataTables Setup](./DataTables-Setup)
