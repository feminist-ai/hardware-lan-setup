# 06 · Use cases: what a LAN is actually for

A single GPU can run several inference options. A LAN of machines can run more than one at a time. These are some use cases we expect at a party.

## 1 - Running models for inference and workshops

The headline use case: models that don't fit in one card. Tools, roughly in order of ease:

1. **LLM Inference**: Use llama.cpp or vllm to serve LLM models. Use vllm if you just want to serve one main model on the machine. See the vllm [Quick start](https://docs.vllm.ai/en/stable/getting_started/quickstart/). If you want to easily switch models, we recommend using llama.cpp. To get started, use the [llama.cpp install server script](https://github.com/ggml-org/llama-install.sh).

> If you are more of an audio-visual learner there is a Probably Private [how to video for vllm](https://www.youtube.com/watch?v=k930Mtf_rLk) and for [llama.cpp](https://www.youtube.com/watch?v=B-rWk61SKKE).

Note: Once you get the inference running, test the endpoint first on the actual server via a browser or curl. Then test once it's connected to the LAN from another endpoint. You'll want to make sure that the host and port are known and set, and make sure that host attaches to the LAN (usually set host to 0.0.0.0 unless you need to set a static IP for another reason).

2. ComfyUI Diffusion server: If you want to generate images as part of your party, we recommend setting up a ComfyUI server. Follow the [self hosting guide for your operating system](https://docs.comfy.org/development/deploy/self-hosting). This allows attendees to connect to an easy-to-use web interface for prompting the vision models and interacting with the images they generate.

> There's also a video on [Probably Private to get started with ComfyUI](https://www.youtube.com/watch?v=k2QOyzilyU8)

Note: You'll want to download a few of the models and then tell users which ones are available, otherwise they might start downloading models that aren't yet available.

3. Mix and match other models or use cases from your own workshop design, or check out ideas in [our other repositories](https://github.com/feminist-ai). You are also welcome to check out other types of models via [HuggingFace](https://huggingface.co/) and design new experiments, ideas and workshops. If you build one, please consider open-sourcing it and contributing to the [Feminist AI LAN Party Website](https://github.com/feminist-ai/website).

4. Other fun offline areas: We have a guide on [setting up a Zine area](https://feministai.party/kits/zines), other parties have also set up offline workshops on a variety of topics. Ensure there is space in your agenda for all types of activities exploring Feminism and AI.

### If you want to use a model that needs more than one GPU

- **llama.cpp RPC** is the simplest way to spread one model across multiple machines: run `rpc-server` on each machine and point the main process at them.
- **ExLlamaV2** also supports multi-node inference over a network.
- The 10G switch matters here. If you're moving activations across the wire slow links become the bottleneck.

**VRAM math, worked example:** 70B model, Q4_K_M ≈ 42 GB weights + KV cache, which means 2×24 GB GPUs give you a little headroom, or one 48–64 GB card, or a 32 GB card (like the example 5090) with the tail of the layers offloaded to RAM, or a 24 GB card + heavier CPU offload (slow).

## 2 · Sharing model and data files locally

One organizer downloads and hosts and everyone can reuse. The shared SMB server ([04 - Software](04-software.md#7--shared-party-services)) holds:

```
/srv/shared/models/     # ollama, GGUF + safetensors, one copy per model
/srv/shared/datasets/   # shared datasets for training/eval
```

Conventions that save party-day pain:

- Name model files by model + size + quant: `qwen2.5-7b-instruct-q4_k_m.gguf`.
- Keep a `README.md` in `models/` listing what each file is and where it came from.
- Pull from the server, don't re-download from the internet.

## 3 · Communal training

Two levels:

**Level 1: shared data, one trainer (easy).** Everyone contributes datasets to `/srv/shared/datasets/`; one machine (the biggest) does the fine-tuning; logs and checkpoints go back to the shared server so everyone can watch and use the results. This alone makes a party feel communal.

**Level 2: multi-node training (stretch goal).** PyTorch DDP can train across machines over the LAN. Or you can set up a federated learning setup where data stays on each machine, like [FlowerLabs](https://flower.ai/). It will hep to have a fast switch (10G), pinned IPs, and a bit of setup. This is great for a second or third-time host who wants to do something more challenging.

**A good party-sized training job:** LoRA fine-tune of a 7B model on a small curated dataset, on one 24–32 GB GPU. It finishes in hours, not weeks.

## What to expect (performance)

Rough tokens/second at Q4 on a modern 24 GB-class GPU. These are estimates and your system and switch could change the performance, especially under load:

| Model | Rough speed | Feel |
| --- | --- | --- |
| 7–8B | 40–80 tok/s | snappy |
| 13B | 25–40 tok/s | pleasant |
| 30B (on a 24 GB card) | 12–20 tok/s | usable |
| 70B (2×24 GB) | 5–10 tok/s | "wait for it" |

Two things that might need explanations:

- **First token is slow** when the context is long (the model preprocesses everything before tokens are generated).
- **Long context eats VRAM**: the KV cache grows with context, so a model that fit with 4k context might not at 32k.

If a run feels slower than this table, check [04 - Software -> the debug ladder](04-software.md#8--run-your-first-job): it's almost always a layer that isn't actually using the GPU. It could also be the number of requests coming in, so get folks working in pairs first to limit the amount of concurrent requests. 

## Experiments worth running at a party

- Fine-tune a 7B model on a dataset the group curates together, then chat with the result.
- Eval race: same prompts, different models/quants, group votes on the output.
- A shared "model zoo" of GGUFs on the server, each with a one-line review from whoever ran it.
- llamafiles on every laptop: the whole room running the same 3B model on CPU, just to feel it.

---

Back to [05 - Attendees](05-attendees.md) or [to the README](../README.md)
