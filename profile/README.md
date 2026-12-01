<p align="center">
  <a href="https://spaceb.ai">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="banner-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="banner-light.svg">
      <img src="banner-dark.svg" alt="SpaceB Lab. Open models on your Mac, ready for real work. Run Qwen and other open models faster than LM Studio and oMLX, on your own Mac. Private by design." width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <b><a href="https://spaceb.ai">Website</a></b> &nbsp;·&nbsp;
  <b><a href="https://spaceb.ai/models.html">Models &amp; benchmarks</a></b> &nbsp;·&nbsp;
  <b><a href="https://spaceb.ai/nvidia.html">NVIDIA</a></b> &nbsp;·&nbsp;
  <b><a href="https://huggingface.co/SpaceB-Lab">Hugging Face</a></b> &nbsp;·&nbsp;
  <b><a href="https://spaceb.ai/#contact">Join the preview</a></b>
</p>

<p align="center"><b>Open models, fast and private, on hardware you own.</b></p>

<p align="center">
  <a href="https://spaceb.ai/models.html">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="results-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="results-light.svg">
      <img src="results-dark.svg" alt="SpaceB results. Apple M5 Max: 1,101 tok/s for 32 people at once on Qwen3.5-9B, 1.41x faster than oMLX. 1,529 tok/s for 64 people at once on Qwen3.5-4B, 1.93x faster than oMLX. 615 tok/s for 4 people at once on Qwen3.6 35B, 2.3x faster than LM Studio. Qwen3.8-27B Honey: 1.7x more accurate when it answers, 2.4x fewer wrong answers. NVIDIA GH200, documents, 128 people at once: Qwen3.6-35B-A3B 2.69x faster than vLLM 0.34 + MTP; Gemma-4-26B-A4B 6.81x faster than vLLM 0.34." width="100%">
    </picture>
  </a>
</p>

### Same Mac, same model, same prompts

Apple M5 Max (128 GB), the same 4-bit model for every engine (oMLX runs its MLX 4-bit version). Tokens a second for everyone together.

| Model | People at once | SpaceB | Other engine | Gain |
|:--|:-:|--:|--:|:-:|
| **Qwen3.5-4B** | 64 | **1,529 tok/s** | 794 · oMLX | **1.93× faster** |
| **Qwen3.5-9B** | 32 | **1,101 tok/s** | 778 · oMLX | **1.41× faster** |
| **Qwen3.6 35B** · writing code | 4 | **615 tok/s** | 263 · LM Studio | **2.3× faster** |

### Same server, same model, same questions

NVIDIA GH200 · documents · 128 people at once · seconds per person, shorter is better · median of 3 rounds, 3,072 answers per engine.

| Model | SpaceB | vLLM 0.34 | Gain | Fully correct |
|:--|--:|--:|:-:|:-:|
| **Qwen3.6-35B-A3B** · FP8, with MTP | **11.2 s** | 30.0 s | **2.69× faster** | **99.4%** vs 90.2% |
| **Gemma-4-26B-A4B** · FP8 | **9.3 s** | 63.2 s | **6.81× faster** | **94.3%** vs 85.8% |

With vLLM's 850-token thinking budget, SpaceB is still 1.22× faster on Qwen3.6-35B-A3B (99.4% vs 85.9% fully correct) and 1.13× faster on Gemma-4-26B-A4B (94.3% vs 72.6%). Every engine is the same vLLM server; SpaceB adds its request layer.

### Where we beat the official model

Same questions, same grader. Only locked results, each re-read from the raw files.

| Model | Result | Official model | Test |
|:--|:--|:--|:--|
| **Qwen3.8-27B Honey** | **2.4× fewer wrong answers**: 14.8% wrong | 35.9% wrong | SimpleQA, 1,000 questions with a number for an answer |
| **Qwen3.8-27B Honey** | Says “I don't know” on **81%** of questions | 59%, guesses instead | same test |
| **Qwen3.8-27B Honey** | **87.9%** tool calls right | 85.5% | BFCL V4 non-live, 1,390 calls |
| **Qwen3.6-35B-A3B** + SpaceB request layer | **99.1%** false premises caught | 47.6% on plain vLLM | NVIDIA GH200, 567 answers to questions built on a wrong fact |
| **Gemma-4-26B-A4B** + SpaceB request layer | **88.5%** false premises caught | 40.4% on plain vLLM | NVIDIA GH200, 128 people at once |

<sub>When it answers, Honey is right 21% of the time vs 12%. Right answers overall: Honey 4.0%, official 5.0%: Honey says it doesn't know instead of guessing. On BFCL's live set the two tie: 79.8% vs 79.4%.</sub>

### 🍯 Qwen3.8-27B Honey

Our fine-tune of Qwen3.8 27B. It answers from your documents, shows where the answer came from, and says so when it isn't there. Apache 2.0 · 262K tokens of context.

| Format | Quant | Size | Best for |
|:--|:--|--:|:--|
| [GGUF](https://huggingface.co/SpaceB-Lab/Qwen3.8-27B-Honey-GGUF) · recommended | Q4_K_M | 18.3 GB | Most Macs with 32 GB or more |
| [GGUF](https://huggingface.co/SpaceB-Lab/Qwen3.8-27B-Honey-GGUF) | Q8_0 | 29.0 GB | Closest to full quality, 48 GB or more |
| [MLX](https://huggingface.co/SpaceB-Lab/Qwen3.8-27B-Honey-MLX-4bit) | 4-bit | 16.1 GB | MLX apps on Apple silicon |
| [MLX](https://huggingface.co/SpaceB-Lab/Qwen3.8-27B-Honey-MLX-8bit) | 8-bit | 29.5 GB | MLX, closest to full quality |

```sh
ollama run hf.co/SpaceB-Lab/Qwen3.8-27B-Honey-GGUF:Q4_K_M
```

### Coming next

**SpaceB Hive**: one private AI server for a whole team. &nbsp;**SpaceB Swarm**: several attempts at once; your tests pick the winner. &nbsp;**SpaceB for Cursor**: local models and test-checked fixes inside Cursor and Claude Code. &nbsp;**Honey 9B and 4B**: our fine-tunes for 16 GB Macs, coming soon.

<details>
<summary><b>How we test</b></summary>

- **1 person:** our one-person race. Each engine runs alone with its own prompts and reply lengths; median of 3 to 6 runs. Qwen3.8-27B Honey at its highest thinking setting.
- **8 people and up:** everyone sends their own prompt at the same time; the number is total tokens a second for all of them, median of 3 runs. Replies of 300 tokens (Qwen3.5 9B and 4B, Qwen3.8 27B Honey) or 600 tokens (Qwen3.6 35B), temperature 1.
- The same Apple M5 Max (128 GB) and the same 4-bit model for every engine (oMLX runs its MLX 4-bit version).
- LM Studio, with its default settings, could not serve 64 people at once in our test (32 on Qwen3.8-27B Honey): the model would not load, or every request failed, so it shows its last working count.

Every result in one table: [spaceb.ai/models.html](https://spaceb.ai/models.html)
</details>

<p align="center"><sub>Built on <a href="https://spaceb.ai/splash.html">Splash</a>, with thanks to <a href="https://huggingface.co/Qwen">Qwen</a>, <a href="https://github.com/ggml-org/llama.cpp">llama.cpp</a>, <a href="https://github.com/ml-explore/mlx">Apple MLX</a> and <a href="https://github.com/vllm-project/vllm">vLLM</a>.<br>
SpaceB Lab · Melbourne, Australia · <a href="https://spaceb.ai">spaceb.ai</a></sub></p>
