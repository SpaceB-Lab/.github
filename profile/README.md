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

<p align="center">
  <a href="https://spaceb.ai/models.html">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="mac-speed-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="mac-speed-light.svg">
      <img src="mac-speed-dark.svg" alt="Qwen3.5-4B, 64 people at once: SpaceB writing 1,679, code 1,665, docs 1,242 tok/s vs oMLX 845, 834, 704; 1.93x faster on average. Qwen3.5-9B, 32 people at once: SpaceB writing 1,268, code 1,225, docs 809 tok/s vs oMLX 844, 832, 659; 1.41x faster on average. Qwen3.6 35B, 4 people at once: SpaceB writing 533, code 615, docs 470 tok/s vs LM Studio 232, 263, 201; 2.3x faster on average." width="100%">
    </picture>
  </a>
</p>

<details>
<summary>Show the numbers</summary>

| Model | People at once | SpaceB writing | SpaceB code | SpaceB docs | Next-fastest engine | Its writing | Its code | Its docs | Gain |
|:--|:-:|--:|--:|--:|:--|--:|--:|--:|:-:|
| Qwen3.5-4B | 64 | 1,679 (1.99×) | 1,665 (2.00×) | 1,242 (1.76×) | oMLX | 845 | 834 | 704 | 1.93× |
| Qwen3.5-9B | 32 | 1,268 (1.50×) | 1,225 (1.47×) | 809 (1.23×) | oMLX | 844 | 832 | 659 | 1.41× |
| Qwen3.6 35B | 4 | 533 (2.3×) | 615 (2.3×) | 470 (2.3×) | LM Studio | 232 | 263 | 201 | 2.3× |

Tokens a second for everyone together. The figure in brackets is how much faster SpaceB is than the next-fastest engine; Gain is the average of writing, code and documents.

</details>

### Same server, same model, same questions

NVIDIA GH200 · documents · 128 people at once · seconds per person, shorter is better. Every engine is the same vLLM server; SpaceB adds its request layer.

<p align="center">
  <a href="https://spaceb.ai/models.html">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="gh200-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="gh200-light.svg">
      <img src="gh200-dark.svg" alt="Qwen3.6-35B-A3B: SpaceB on vLLM 0.34 + MTP 11.2 s, 99.4% fully correct; vLLM 0.34 + MTP 30.0 s, 90.2%; vLLM 0.34 + MTP with an 850-token thinking budget 13.7 s, 85.9%. 2.69x faster. Gemma-4-26B-A4B: SpaceB on vLLM 0.34 9.3 s, 94.3%; vLLM 0.34 63.2 s, 85.8%; with an 850-token thinking budget 10.5 s, 72.6%. 6.81x faster." width="100%">
    </picture>
  </a>
</p>

<details>
<summary>Show the numbers</summary>

| Model | Engine | Seconds per person | Fully correct | vs SpaceB |
|:--|:--|--:|--:|:--|
| Qwen3.6-35B-A3B · FP8 | SpaceB on vLLM 0.34 + MTP | 11.2 s | 99.4% | |
| | vLLM 0.34 + MTP | 30.0 s | 90.2% | 2.69× slower, −9.2 pts |
| | vLLM 0.34 + MTP, 850-token thinking budget | 13.7 s | 85.9% | 1.22× slower, −13.5 pts |
| Gemma-4-26B-A4B · FP8 | SpaceB on vLLM 0.34 | 9.3 s | 94.3% | |
| | vLLM 0.34 | 63.2 s | 85.8% | 6.81× slower, −8.5 pts |
| | vLLM 0.34, 850-token thinking budget | 10.5 s | 72.6% | 1.13× slower, −21.7 pts |

2.69× faster than vLLM on Qwen3.6-35B-A3B (1.22× faster than vLLM with a thinking budget) and 6.81× faster on Gemma-4-26B-A4B (1.13×).

</details>

### Where we beat the official model

The official model on one side, ours on the other: same questions, same grader. Only locked results, each re-read from the raw files.

<p align="center">
  <a href="https://spaceb.ai/models.html">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="official-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="official-light.svg">
      <img src="official-dark.svg" alt="Qwen3.8-27B Honey: 2.4x fewer wrong answers, 14.8% vs 35.9%; 1.7x more accurate when it answers, 21% vs 12%; says I don't know on 81% vs 59%; 87.9% vs 85.5% tool calls right. Qwen3.6-35B-A3B with the SpaceB request layer: 99.4% vs 90.2% document answers fully correct; 99.1% vs 47.6% false premises caught. Gemma-4-26B-A4B with the SpaceB request layer: 94.3% vs 85.8% fully correct; 88.5% vs 40.4% false premises caught." width="100%">
    </picture>
  </a>
</p>

<sub>Right answers overall: Honey 4.0%, official 5.0%: Honey says it doesn't know instead of guessing. On BFCL's live set the two tie: 79.8% vs 79.4%. With vLLM's own thinking budget, official Qwen3.6-35B-A3B gets 85.9% fully correct.</sub>

<details>
<summary>Show the numbers</summary>

| Model | Result | Ours | Official | Gain | Test |
|:--|:--|--:|--:|:--|:--|
| Qwen3.8-27B Honey | Wrong answers (2.4× fewer) | 14.8% | 35.9% | 2.4× fewer wrong | SimpleQA, 1,000 questions with a number for an answer |
| Qwen3.8-27B Honey | Right when it answers (1.7× more accurate) | 21% | 12% | 1.7× more accurate | same test |
| Qwen3.8-27B Honey | Says “I don't know” instead of guessing | 81% | 59% | +22 pts | same test |
| Qwen3.8-27B Honey | Tool calls right | 87.9% | 85.5% | +2.4 pts | BFCL V4 non-live, 1,390 calls |
| Qwen3.6-35B-A3B + SpaceB request layer | Document answers fully correct | 99.4% | 90.2% | +9.2 pts | NVIDIA GH200 · documents · 128 people at once |
| Qwen3.6-35B-A3B + SpaceB request layer | False premises caught | 99.1% | 47.6% | +51.5 pts | NVIDIA GH200 · questions built on a wrong fact |
| Gemma-4-26B-A4B + SpaceB request layer | Document answers fully correct | 94.3% | 85.8% | +8.5 pts | NVIDIA GH200 · documents · 128 people at once |
| Gemma-4-26B-A4B + SpaceB request layer | False premises caught | 88.5% | 40.4% | +48.1 pts | NVIDIA GH200 · 128 people at once |

</details>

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

Something bigger and better is coming.

<p align="center">
  <a href="https://spaceb.ai/#contact">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="coming-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="coming-light.svg">
      <img src="coming-dark.svg" alt="Something bigger and better is coming. SpaceB Hive: one private AI server for a whole team. SpaceB Swarm: several attempts at once, your tests pick the winner. SpaceB for Cursor: local models and test-checked fixes inside Cursor and Claude Code. Honey 9B and 4B: our fine-tunes for 16 GB Macs. All coming soon. Join the preview at spaceb.ai." width="100%">
    </picture>
  </a>
</p>

<details>
<summary>Show as text</summary>

- **SpaceB Hive**: one private AI server for a whole team.
- **SpaceB Swarm**: several attempts at once. Your tests pick the winner.
- **SpaceB for Cursor**: local models and test-checked fixes inside Cursor and Claude Code.
- **Honey 9B and 4B**: our fine-tunes for 16 GB Macs. Coming soon.

[Join the preview →](https://spaceb.ai/#contact) Free during the preview · your files stay on your Mac.

</details>

<details>
<summary><b>How we test</b></summary>

- **1 person:** our one-person race. Each engine runs alone with its own prompts and reply lengths. Qwen3.8-27B Honey at its highest thinking setting.
- **8 people and up:** everyone sends their own prompt at the same time; the number is total tokens a second for all of them. Replies of 300 tokens (Qwen3.5 9B and 4B, Qwen3.8 27B Honey) or 600 tokens (Qwen3.6 35B), temperature 1.
- The same Apple M5 Max (128 GB) and the same 4-bit model for every engine (oMLX runs its MLX 4-bit version).
- Every number is the median of repeated runs.
- LM Studio, with its default settings, could not serve 64 people at once in our test (32 on Qwen3.8-27B Honey): the model would not load, or every request failed, so it shows its last working count.

Every result in one table: [spaceb.ai/models.html](https://spaceb.ai/models.html)
</details>

<p align="center"><sub>Built on <a href="https://spaceb.ai/splash.html">Splash</a>, with thanks to <a href="https://huggingface.co/Qwen">Qwen</a>, <a href="https://github.com/ggml-org/llama.cpp">llama.cpp</a>, <a href="https://github.com/ml-explore/mlx">Apple MLX</a> and <a href="https://github.com/vllm-project/vllm">vLLM</a>.<br>
SpaceB Lab · Melbourne, Australia · <a href="https://spaceb.ai">spaceb.ai</a></sub></p>
