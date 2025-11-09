## 🧩 Key Concepts in LLMs

---

### 🔹 **Token**

* **Definition:**
  Token is the **smallest unit of text** that the model processes — it can be a **word**, **sub-word**, or even **part of a word**.
* Model text ko directly nahi samajhta; internally sab kuch **numbers (IDs)** ke form me hota hai.

#### 🔸 Process:

1. **Input Text → Tokenization → Numbers**

   * Har word ya word-part ko ek **unique number** assign hota hai.
2. In tokens ko baad me **embeddings** (vector form) me convert kiya jaata hai.
3. Ye process **`tiktoken`** library ke through hota hai (OpenAI models me commonly used).

#### 💰 Pricing:

* Companies **token-based pricing** karti hain.
  Example:

  * 1B tokens per month limit ya pricing plan.
  * Input tokens aur Output tokens ke liye **alag pricing** hoti hai.

    * e.g., $1 → 1.3M input tokens
    * $1 → 1M output tokens

---

### 🔹 **Context**

* **Definition:**
  Context = wo **information** jisse model ko samajh aata hai ki user kya puch raha hai aur kya answer dena chahiye.

#### 🧠 Context Includes:

1. **User input / prompt**
2. **Instruction** (e.g., “Explain in Hinglish”)
3. **Additional info** (like RAG — Retrieval-Augmented Generation)
4. **Chat history** (kyunki LLMs stateless hote hain, history manually bhejni padti hai)

👉 Ye saari combined information model ke liye **context** banati hai.

---

### 🔹 **Context Window**

* **Definition:**
  Maximum number of **tokens** jo ek LLM **ek baar me read & process** kar sakta hai.
* Agar input + history + prompt **context window limit** se zyada ho jaaye → model **truncate (cut)** kar deta hai data.

#### 📏 Examples:

* **GPT-3:** ~2,048 tokens
* **GPT-4.1:** ~1,000,000+ tokens

⚠️ Isliye model select karte waqt **context window size** check karna zaroori hai.
Model me ek **max output token limit** bhi hoti hai (kitne tokens tak model answer generate kar sakta hai).

#### 📅 Knowledge Cutoff:

* Har model ek fixed **training date** tak ke data pe trained hota hai —
  isse kehte hain **knowledge cutoff** (e.g., “Trained till June 2024”).

---

### 🔹 **Inference**

* **Definition:**
  The process where the **LLM takes input tokens** and **generates output tokens** based on its learned knowledge.
  👉 In simple terms: **Text generate karne ka actual process = Inference**

#### ⚙️ Technical Aspects:

* Measured in **tokens per second (TPS)** → kitni fast model output generate karta hai.
* **Fast inference** = better hardware/resources used by the company.

---

### 🧠 Summary Table

| Concept            | Meaning                      | Example / Notes                      |
| ------------------ | ---------------------------- | ------------------------------------ |
| **Token**          | Smallest unit of text        | “ChatGPT” → [“Chat”, “G”, “PT”]      |
| **Context**        | All input info model uses    | User prompt + history + instructions |
| **Context Window** | Max tokens model can process | GPT-4.1 → ~1M tokens                 |
| **Inference**      | Output generation process    | Model generating text response       |

