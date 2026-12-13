### Hi, I build fast, exact AI that runs on your own laptop.

Co-founder of **[Nantiro](https://nantiro.com)**. I work on 1.58-bit (ternary) language models and the
CPU engines that run them: no GPU, no cloud, and the same answers bit-for-bit on every Mac and PC.

#### Shipped

| Project | Result | Try it |
|---|---|---|
| **Nantiro-150M-5.6B**: our own 1.58-bit chat model, trained from scratch on 5.6B tokens (124 MB) | **1,225 tok/s** on an Apple M2 CPU, **820 tok/s** on an Intel Core i5 laptop: 3.6–4.3× faster than SmolLM2-135M on llama.cpp, with 3.8× less energy per token (M2) | [GitHub](https://github.com/Nantiro/nantiro-150m) · [Hugging Face](https://huggingface.co/Nantiro/Nantiro-150M-5.6B) |
| **Microsoft BitNet b1.58 2B4T on the Nantiro engine** | **2.7× faster than Microsoft's bitnet.cpp** on an M2 (82.2 vs 30.4 tok/s), and exact: **1,664 / 1,664** tokens match a float64 reference (bitnet.cpp: 645) | [GitHub](https://github.com/Nantiro/bitnet-b1.58-2b-engine) · [Hugging Face](https://huggingface.co/namanvr/bitnet-b1.58-2B-4T-nantiro-engine) |

Our engines' speed and exactness can be re-checked on your own computer with one command (`bash mac/speed.sh`,
or `windows\speed.bat` for Nantiro-150M on Windows).

#### Working on

- OCR for Indian languages (Gujarati, Hindi and more)
- A 1.58-bit 2B model for chat, maths and code
- Launchers for Linux and NVIDIA GPUs

[nantiro.com](https://nantiro.com) · [Nantiro on GitHub](https://github.com/Nantiro) · [Hugging Face](https://huggingface.co/Nantiro)
