# 🥜 N.U.T.S. (Neural Understanding & Text Synthesizer)

> *"Because building your own LLM from scratch sounds completely nuts."*

**N.U.T.S.** is an experimental, built-from-scratch Large Language Model (LLM) that speaks Spanish and will eventually boss a humanoid robot around. It is a hands-on learning project with a simple goal. Demystify tokenization, attention, and training by building every core component from the ground up.

---

### 🌟 Features / Scope
* **Custom Architecture.** A small GPT-style decoder-only transformer (~10M to 30M parameters) built with Python & PyTorch. No Hugging Face `transformers` for the core model.
* **Homemade Tokenizer.** Byte-level BPE written from scratch and trained on a Spanish corpus, because `ñ` deserves respect.
* **Attention Mechanism.** Multi-Head Causal Self-Attention implemented line by line.
* **Fine-Tuned for Real Tasks.** Supervised fine-tuning for chat and for turning voice commands into robot actions.
* **Lightweight.** Quantized to run on a regular CPU. No data center required.
* **100% Honest Output.** It might hallucinate, it might loop infinitely, but hey, it's *our* Frankenstein's monster.

---

### ❓ Why N.U.T.S.?
Most modern AI projects rely on pre-built libraries and API calls. **N.U.T.S.** was created to crack open the black box and understand the raw math, linear algebra, and code that powers modern generative models. No shortcuts, no magic, just a lot of tensors and a lot of debugging.

---

### 🧑‍💻 Built by a Human (Mostly)
Yes, the irony of building an AI while trying not to let AI write it is not lost on me.
* The tokenizer, model, and training code are written by hand.
* AI is allowed to explain concepts and error messages, not to write the core code.
* The code might not be the cleanest in the world. That's the point. Every ugly line was understood before it was committed.

---

### 🏗️ Architecture

```mermaid
flowchart LR
    A[🎙️ Voice] --> B[Whisper STT]
    B --> C[🥜 N.U.T.S.]
    D[💬 Chat Demo] --> C
    C --> E[JSON Action]
    E --> F[🛡️ Safety Layer]
    F --> G[🤖 Unitree Robot]
```

**Training** happens on free or rented GPUs (Colab / Kaggle). **Inference** runs on CPU with a quantized model, small enough to live on a laptop next to the robot.

---

### 🛠️ Tech Stack
| Area | Tools |
|---|---|
| Model & Training | Python, PyTorch, NumPy, Weights & Biases |
| Serving | FastAPI, Hugging Face Spaces |
| Voice & Robotics | Whisper, Unitree SDK, YOLO |

---

### 🚀 Status
⚠️ **Work in Progress / Active Learning Project**

**Phase 0. Warming Up the Neurons**
* [ ] Project setup
* [ ] Autograd engine from scratch (micrograd)
* [ ] Character-level bigram model (makemore)

**Phase 1. The Brain**
* [ ] Spanish corpus collection & cleaning
* [ ] Custom BPE Tokenizer
* [ ] Transformer Blocks & Multi-Head Attention
* [ ] Training Loop & Loss Function
* [ ] Inference & Text Generation

**Phase 2. Teaching It Manners**
* [ ] Supervised fine-tuning for chat
* [ ] Voice command to JSON fine-tuning
* [ ] INT8 quantization for CPU inference

**Phase 3. Out in the Wild**
* [ ] Public chat demo on Hugging Face Spaces
* [ ] Model card & weights on Hugging Face

**Phase 4. Giving It a Body**
* [ ] Speech-to-text with Whisper
* [ ] Robot command parser with safety whitelist
* [ ] Integration with the Unitree humanoid

---

### 📚 Standing on the Shoulders of Giants
This project would not exist without these resources.
* [Neural Networks Zero to Hero](https://karpathy.ai/zero-to-hero.html) by Andrej Karpathy
* [Build a Large Language Model From Scratch](https://github.com/rasbt/LLMs-from-scratch) by Sebastian Raschka
* [Attention Is All You Need](https://arxiv.org/abs/1706.03762) by Vaswani et al.
* [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) by Jay Alammar

---

### 📜 Disclaimer
This model is built for **educational and research purposes**. Expect unexpected outputs, absurd grammar, and occasional total gibberish. That's just **N.U.T.S.** being **N.U.T.S.**

When connected to the robot, every command passes through a hard-coded safety layer with limited actions, distances, and speeds, plus an emergency stop word. N.U.T.S. may be nuts, but the robot shouldn't be.