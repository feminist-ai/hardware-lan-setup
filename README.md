# hardware-lan-setup

Get your own LAN and hardware running to host a **Feminist AI LAN Party** or bring a machine to one.

This guide walks you through how to build your own GPU-enabled machine so you can serve local models to the whole party. It shows you how to buy compatible parts, build the computer, wire the network, set up the software, and serve the models for the party.

Our goal is that it's written for complete beginners, and it's based on a real build that went to a real party. Feedback and charges are very welcome via pull requests if you use this to build your own.

> **New here?** Read this page, then follow the guides in order.
> **Already have hardware?** Jump to [04 · Software](docs/04-software.md).
> **Attending, not hosting?** Jump to [05 · Attendees](docs/05-attendees.md).

## The flow

1. [**01 - Buy**](docs/01-buying.md): what you actually need, a pre-order compatibility checklist, budget tiers, and the exact build we ran.
2. [**02 - Build**](docs/02-building.md): assembly in the right order (with safety notes), first boot, and troubleshooting for when it doesn't work.
3. [**03 - Network**](docs/03-network.md): the switch, the cables, the IP scheme, and keeping the party LAN separate from the internet.
4. [**04 - Software**](docs/04-software.md): OS, GPU drivers, CUDA, Python, models, and the shared party services (file server, database, model serving).
5. [**05 - Attendees**](docs/05-attendees.md): what people bring, how they join, and the house rules.
6. [**06 - Use cases**](docs/06-use-cases.md): running models bigger than one GPU, sharing files, communal training, and what performance to expect.

## Where this guide comes from

It's documented from a real build that went to one edition of the [Feminist AI LAN party](https://feministai.party). The long-form writeup (photos, prices, the older machine, the software walkthrough) lives on the blog:

- 📝 [Building out my home AI Lab for private and local AI](https://blog.kjamistan.com/building-out-my-home-ai-lab-for-private-and-local-ai.html)
- 🎥 [YouTube explainer](https://youtu.be/3h_JCBVnHBI) and more videos on the [Probably Private channel](https://www.youtube.com/@ProbablyPrivate)

The repo is an enhanced setup guide so please use it as your starting point.

## A quick glossary

| Term | What it means |
| --- | --- |
| **VRAM** | The GPU's own memory. The number that decides which models fit. |
| **Form factor** | Physical size standard for computer cases and mainboards: ATX (full), mATX (mid), mini-ITX (small). Case and board must match. |
| **Socket** | The CPU–board interface (e.g. AM5). CPU and board must match. |
| **PCIe** | The bus the GPU plugs into; "x16" is the full-width slot. |
| **M.2** | Small board-mounted slot for NVMe SSDs (and Wi-Fi cards). |
| **NVMe** | Fast SSD protocol over PCIe (as opposed to older SATA). |
| **BIOS / UEFI** | The board's firmware, shown before the OS starts. |
| **POST** | Power-on self-test — what happens between "press button" and "OS loads". |
| **XMP / EXPO** | One-click BIOS profile that runs RAM at its rated speed. |
| **Quantization (Q4/Q8)** | Storing model weights with fewer bits so they fit in less VRAM, at a small quality cost. |
| **GGUF** | Popular quantized model file format (llama.cpp, Ollama). |
| **safetensors** | The standard Hugging Face model file format (full precision). |
| **KV cache** | Memory the model needs while generating, on top of the weights; grows with context length. |
| **Tensor parallelism** | Splitting one model across several GPUs in one machine (e.g. vLLM). |
| **PoE** | Power over Ethernet — the switch sends power to devices through the cable. |

## Status

- **Last updated:** December 2026
- **Tested platform:** AMD AM5 (Ryzen 7 9800X3D), B850 mini-ITX board, Gainward GeForce RTX 5090 Phantom (32 GB GDDR7), DDR5
- Hardware compatibility and software commands age fast. Please send PRs with updates if you have them.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). The best contribution: document your own build using the template there.

**License:** GPL-3.0. See [LICENSE](LICENSE).
