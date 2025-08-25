This section explains how to create **DataTables** for the MurMur plugin.  
DataTables are used to map **Vosk models** to languages and optionally associate **voice commands** to actions.

---

## 1. Language Models DataTable

Create a DataTable to map each **language** to its **Vosk model path**.  

- **Row Structure:** `VoxLanguageModelData`  
  - **Language:** Enum with the languages supported by Vosk  
  - **ModelPath:** Path to the corresponding Vosk model **relative to the project's `Content/` folder**  

**Example Table:**

[[https://github.com/marcolorusso/MurMurDocs/blob/main/images/DT_models.jpg|alt=DT_models]]

| Language | ModelPath                                    |
|----------|---------------------------------------------|
| English       | VoskModels/vosk-model-small-en-us-0.15 |
| Italian      | VoskModels/vosk-model-small-it-0.4    |

> This DataTable tells the plugin **where to find the model** corresponding to each specific language.

---

## 2. Voice Commands DataTable (optional but recommended)

> This DataTable is used to **associate a recognized phrase** with a **command or function** in your game.  

- **Row Structure:** `VoiceCommandData`  
  - **Language:** Language enum (to filter commands by language)  
  - **Phrase:** The word or phrase to recognize  
  - **CommandName:** The name of the function or action to trigger  
  - **IncludeInGrammar:** Whether to include this phrase in the recognition grammar  

**Example Table:**

[[https://github.com/marcolorusso/MurMurDocs/blob/main/images/DT_commands.jpg|alt=DT_commands]]

> This table is optional, but highly recommended.

> Detailed explanation of the fields is provided in the dedicated **Voice Commands** section.

---

Next: [Components](./Components)