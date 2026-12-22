# AI From the Gates Up: The Underpinnings of AI and Running It Locally, for Hardware People

**A free audiobook and companion PDF about the underpinnings of AI and running it locally, for hardware people.**

[![Cover: AI From the Gates Up](assets/cover.jpg)](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/)

**[Listen and download on the book's web page](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/)** · [PDF (7.0 MB, 119 pages)](book/AI-Gates-Up-Companion.pdf) · [Release v1.1 (full M4B, MP3 listening files, chapter zip)](https://github.com/PoseidonRobotics2024/ai-from-the-gates-up/releases/tag/v1.1)

## What it is

AI From the Gates Up is a hands-on course on how AI works, written for people who already think in volts, clocks and buses. It starts where digital electronics starts, with the gates. It builds from a single artificial neuron to networks that learn, then to language, attention and the transformer. After that it goes down into the silicon and the power supply, and back up into a working home system that can answer questions with the internet unplugged.

Its central idea is that a large language model is a very large pile of numbers (weights) plus a recipe of multiply-and-accumulate operations. At home, its practical limits are hardware limits: memory capacity, memory bandwidth, power and heat. That gives hardware people an edge in understanding it.

The book follows a 13-week hands-on plan, grouped into 8 parts. Every chapter has a matching section in the companion guide with a summary, key terms, diagrams, short tested Python programs, "Try this" bench exercises and links.

## Who it is for

Electronics and hardware engineers and technicians who know circuits, op amps, logic, embedded systems, signal processing, power and Linux basics, but do not know machine learning.

## Listen and download

Total narration: about 6 h 46 min (38 chapters plus 2 bonus chapters).

### Part 1: The Gates, and a Working Box

| # | Chapter | Length | Links |
|---|---|---|---|
| 1 | Welcome to the Bench | 7:21 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-1) · [MP3](chapters/01-welcome.mp3) |
| 2 | From Perceptrons to Transformers | 8:55 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-2) · [MP3](chapters/02-history.mp3) |
| 3 | Standing Up Your First AI Box | 8:55 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-3) · [MP3](chapters/03-first-box.mp3) |
| 4 | The Math by Intuition | 9:19 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-4) · [MP3](chapters/04-math.mp3) |
| 5 | The Artificial Neuron | 9:35 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-5) · [MP3](chapters/05-neuron.mp3) |
| 6 | Loss and Gradient Descent | 8:45 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-6) · [MP3](chapters/06-gradient-descent.mp3) |
| 7 | Backpropagation, and Building micrograd | 10:49 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-7) · [MP3](chapters/07-backprop.mp3) |
| 8 | Training in Practice | 9:37 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-8) · [MP3](chapters/08-training.mp3) |

### Part 2: Text Becomes Numbers

| # | Chapter | Length | Links |
|---|---|---|---|
| 9 | Tokenization | 10:17 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-9) · [MP3](chapters/09-tokenization.mp3) |
| 10 | Embeddings: Meaning as Geometry | 9:14 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-10) · [MP3](chapters/10-embeddings.mp3) |
| 11 | Your First Language Model: Bigrams and makemore | 9:28 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-11) · [MP3](chapters/11-bigrams.mp3) |
| 12 | A Chat Page on Your Own Network | 8:58 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-12) · [MP3](chapters/12-chat-page.mp3) |

### Part 3: Inside the Transformer

| # | Chapter | Length | Links |
|---|---|---|---|
| 13 | Attention: Queries, Keys and Values | 9:13 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-13) · [MP3](chapters/13-attention.mp3) |
| 14 | Many Heads, a Mask, and a Sense of Position | 9:22 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-14) · [MP3](chapters/14-heads-mask-position.mp3) |
| 15 | The Transformer Block and the Residual Stream | 9:56 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-15) · [MP3](chapters/15-block.mp3) |
| 16 | From Logits to Text | 9:09 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-16) · [MP3](chapters/16-logits-to-text.mp3) |
| 17 | Building a GPT From Scratch | 9:36 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-17) · [MP3](chapters/17-build-gpt.mp3) |

### Part 4: How the Big Ones Are Made

| # | Chapter | Length | Links |
|---|---|---|---|
| 18 | Pretraining at Scale | 9:56 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-18) · [MP3](chapters/18-pretraining.mp3) |
| 19 | From Base Model to Assistant | 10:06 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-19) · [MP3](chapters/19-assistant.mp3) |
| 20 | Variations on the Theme | 9:34 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-20) · [MP3](chapters/20-variations.mp3) |

### Part 5: The Inference Engine

| # | Chapter | Length | Links |
|---|---|---|---|
| 21 | Prefill, Decode and the KV Cache | 9:43 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-21) · [MP3](chapters/21-prefill-decode-kv.mp3) |
| 22 | The Bandwidth-Bound Machine | 9:28 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-22) · [MP3](chapters/22-bandwidth.mp3) |
| 23 | Quantization and GGUF | 10:54 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-23) · [MP3](chapters/23-quantization.mp3) |
| 24 | llama.cpp: Build, Benchmark, Serve | 9:14 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-24) · [MP3](chapters/24-llama-cpp.mp3) |

### Part 6: GPU and System Architecture

| # | Chapter | Length | Links |
|---|---|---|---|
| 25 | Inside a GPU | 12:08 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-25) · [MP3](chapters/25-inside-gpu.mp3) |
| 26 | VRAM, PCIe, NVLink and Multi-GPU | 11:39 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-26) · [MP3](chapters/26-vram-multigpu.mp3) |
| 27 | Power and Thermals on Real Circuits | 10:38 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-27) · [MP3](chapters/27-power-thermals.mp3) |
| 28 | First Time on a Real GPU | 9:09 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-28) · [MP3](chapters/28-real-gpu.mp3) |
| 29 | Choosing and Building a Home AI Rig | 12:01 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-29) · [MP3](chapters/29-home-rig.mp3) |

### Part 7: Making Models Useful, and Knowing Their Limits

| # | Chapter | Length | Links |
|---|---|---|---|
| 30 | Retrieval-Augmented Generation | 12:04 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-30) · [MP3](chapters/30-rag.mp3) |
| 31 | Tool Calling and Agents | 9:18 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-31) · [MP3](chapters/31-agents.mp3) |
| 32 | Prompt Injection and Agent Safety | 9:49 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-32) · [MP3](chapters/32-injection.mp3) |
| 33 | Evaluation, Hallucination and Safe Model Files | 11:16 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-33) · [MP3](chapters/33-evaluation.mp3) |

### Part 8: Your Own Box, Your Own Model, Off the Grid

| # | Chapter | Length | Links |
|---|---|---|---|
| 34 | Running an AI Server Like a Sysadmin | 10:10 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-34) · [MP3](chapters/34-sysadmin.mp3) |
| 35 | Fine-Tuning With LoRA and QLoRA | 11:59 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-35) · [MP3](chapters/35-lora.mp3) |
| 36 | Small Models and Edge Devices | 10:17 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-36) · [MP3](chapters/36-edge.mp3) |
| 37 | The Offline Encyclopedia and the Air-Gap Drill | 10:49 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-37) · [MP3](chapters/37-air-gap.mp3) |
| 38 | Capstone: A Tiny Transformer, and Where to Go Next | 10:36 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-38) · [MP3](chapters/38-capstone.mp3) |

### Bonus: Chapters 39 and 40

| # | Chapter | Length | Links |
|---|---|---|---|
| 39 | Abliteration: Guardrails and Why People Remove Them (bonus) | 13:02 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-39) · [MP3](chapters/39-abliteration.mp3) |
| 40 | Recursive Self-Improvement: Launch Point for AGI? (bonus) | 13:13 | [Listen](https://poseidonrobotics2024.github.io/ai-from-the-gates-up/#chapter-40) · [MP3](chapters/40-self-improvement.mp3) |

Other formats:

- **[Companion guide PDF, 119 pages](book/AI-Gates-Up-Companion.pdf)** with summaries, key terms, diagrams, tested code, exercises and hyperlinked references
- **[Full audiobook (M4B, with 40 chapter markers, including bonus chapters 39 and 40)](https://github.com/PoseidonRobotics2024/ai-from-the-gates-up/releases/download/v1.1/AI-Gates-Up-Complete.m4b)** for audiobook apps
- **Listening files (12 MP3s, with chapter markers):**
  - [01. Part 1A: Welcome, history, your first AI box, and the math (chapters 1 to 4)](https://github.com/PoseidonRobotics2024/ai-from-the-gates-up/releases/download/v1.1/AI-Gates-Up-01-First-Box.mp3) (34:34, 14.5 MB)
  - [02. Part 1B: The neuron, gradient descent, backprop, and training (chapters 5 to 8)](https://github.com/PoseidonRobotics2024/ai-from-the-gates-up/releases/download/v1.1/AI-Gates-Up-02-Learning-Machines.mp3) (38:51, 16.3 MB)
  - [03. Part 2: Tokens, embeddings, bigrams, and a chat page (chapters 9 to 12)](https://github.com/PoseidonRobotics2024/ai-from-the-gates-up/releases/download/v1.1/AI-Gates-Up-03-Text-to-Numbers.mp3) (38:01, 16.0 MB)
  - [04. Part 3: Attention, the block, sampling, and building a GPT (chapters 13 to 17)](https://github.com/PoseidonRobotics2024/ai-from-the-gates-up/releases/download/v1.1/AI-Gates-Up-04-Inside-the-Transformer.mp3) (47:21, 19.9 MB)
  - [05. Part 4: Pretraining, post-training, and variations (chapters 18 to 20)](https://github.com/PoseidonRobotics2024/ai-from-the-gates-up/releases/download/v1.1/AI-Gates-Up-05-Big-Models.mp3) (29:39, 12.5 MB)
  - [06. Part 5: Prefill and decode, bandwidth, quantization, llama.cpp (chapters 21 to 24)](https://github.com/PoseidonRobotics2024/ai-from-the-gates-up/releases/download/v1.1/AI-Gates-Up-06-Inference-Engine.mp3) (39:24, 16.5 MB)
  - [07. Part 6A: Inside a GPU, VRAM and multi-GPU, power and thermals (chapters 25 to 27)](https://github.com/PoseidonRobotics2024/ai-from-the-gates-up/releases/download/v1.1/AI-Gates-Up-07-Inside-the-GPU.mp3) (34:28, 14.5 MB)
  - [08. Part 6B: Renting a GPU, and building a home AI rig (chapters 28 to 29)](https://github.com/PoseidonRobotics2024/ai-from-the-gates-up/releases/download/v1.1/AI-Gates-Up-08-Home-Rig.mp3) (21:12, 8.9 MB)
  - [09. Part 7: RAG, agents, prompt injection, and evaluation (chapters 30 to 33)](https://github.com/PoseidonRobotics2024/ai-from-the-gates-up/releases/download/v1.1/AI-Gates-Up-09-Making-It-Useful.mp3) (42:30, 17.9 MB)
  - [10. Part 8A: Running a server, and fine-tuning with LoRA (chapters 34 to 35)](https://github.com/PoseidonRobotics2024/ai-from-the-gates-up/releases/download/v1.1/AI-Gates-Up-10-Own-Box.mp3) (22:11, 9.3 MB)
  - [11. Part 8B: Edge devices, the air-gap drill, and the capstone (chapters 36 to 38)](https://github.com/PoseidonRobotics2024/ai-from-the-gates-up/releases/download/v1.1/AI-Gates-Up-11-Off-the-Grid.mp3) (31:45, 13.3 MB)
  - [12. Bonus: Abliteration, and Recursive Self-Improvement (chapters 39 to 40)](https://github.com/PoseidonRobotics2024/ai-from-the-gates-up/releases/download/v1.1/AI-Gates-Up-12-Bonus.mp3) (26:16, 11.0 MB)
- **[All 40 chapters as a zip](https://github.com/PoseidonRobotics2024/ai-from-the-gates-up/releases/download/v1.1/AI-Gates-Up_chapters_mp3.zip)**
- All files are also on the [Release v1.1 page](https://github.com/PoseidonRobotics2024/ai-from-the-gates-up/releases/tag/v1.1)

## About the AI narration

The narration uses an AI-generated voice: [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) (open source, Apache-2.0 license), voice "af_heart". The text was drafted with the help of AI assistants and reviewed by people.

## License and credit

© Poseidon Robotics 2026. Licensed under the [Creative Commons Attribution 4.0 International license (CC BY 4.0)](LICENSE). You may share and adapt the book, including commercially, as long as you give appropriate credit, link to the license, and indicate if you made changes.

Suggested credit: *"AI From the Gates Up: The Underpinnings of AI and Running It Locally, for Hardware People," Poseidon Robotics, 2026, CC BY 4.0.*

Product names are trademarks of their owners; no endorsement is implied.

**Poseidon Robotics — [poseidonrov.com](https://poseidonrov.com)**
