In this section, you will learn how to **download and set up Vosk language models** for the MurMur plugin.

Vosk models are required for the plugin to recognize speech in different languages.  
Each model contains the acoustic and language data needed for offline speech recognition.

**Note:** Vosk supports **one language model at a time**, but it is possible to **switch models at runtime**, so you can download multiple models and change them as needed during gameplay.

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

Next: [Data Tables Setup](./Data%20Tables%20Setup)
