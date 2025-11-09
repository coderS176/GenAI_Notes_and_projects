## 🧠 What is GenAI (Generative AI)?

* **GenAI** ka matlab hai **Generative Artificial Intelligence** — yani aisi AI jo **naya content generate** kar sakti hai.
* Ye models **existing data** se seekhte hain aur **similar but original content** create karte hain.

### ✍️ Examples:

* **Text Generation** → ChatGPT, Gemini (e.g., *“Write a story about a robot”*)
* **Image Generation** → DALL·E, Midjourney (e.g., *“Create an image of a dog wearing glasses”*)
* **Voice/Music Generation** → TTS (Text-to-Speech), Suno.ai (e.g., *“Generate a voiceover for this text”*)

---

## 🏗️ Text Generation Before LLMs

### 🔹 Early Models:

* **Statistical Models** → Based on probability: model tries to predict next word using last *n-1* words.
* **Limitation:** Context bahut limited tha — long-term meaning ya relationship samajh nahi paate the.

### 🔹 Then Came RNNs (Recurrent Neural Networks)

* RNNs sequential data handle karte the (ek word ke baad doosra).
* **Problem:** Long sentences me pehle wale context bhool jaate the (limited memory).

---

## 🚀 The Breakthrough: Transformers (2017)

* Google ne 2017 me ek paper publish kiya — **“Attention is All You Need”**
* Isme **Self-Attention Mechanism** introduce hua, jisse model **poore sentence ke sab words ek saath dekh sakta hai.**
* Ye architecture ka naam diya gaya **Transformer**.

---

## 🤖 How LLMs (Large Language Models) Work

* **LLMs** (like GPT) transformer architecture par based hote hain.
* Inko **massive data** (internet text, books, code, etc.) pe train kiya jaata hai.
* **Parameters** (e.g., 8B, 32B) batate hain ki model me kitne learnable connections (neurons ke weights) hain — jitne zyada, utna powerful model.

---

## ⚙️ Basic Working Process

```
User Prompt → LLM Model → Generated Output
```

* User kuch likhta hai (prompt).
* Model us input ko process karke context samajhta hai.
* Model apni training ke base pe naya output (text, image, etc.) generate karta hai.

