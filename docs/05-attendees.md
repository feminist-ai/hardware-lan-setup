# 05 · Attendees: bring a laptop, join the LAN

You don't need to have built anything to get a lot out of a Feminist AI LAN party. A laptop and a cable (with adapter if needed) are enough.

## What to bring

| Item | Why |
| --- | --- |
| Laptop | for chatting with models, browsing, tinkering |
| **USB-to-Ethernet adapter** | many laptops have no Ethernet port. Match the USB type to your laptop (A vs. C) or ask the organizers if unsure, they'll have spares |
| Power strip / long power cable | wall sockets are never where you need them |
| Your own models running locally (optional) | Check out the repos for setup instructions for local testing |

## How to join

1. Plug into the switch with the cable + your adapter.
2. Get an IP from the switch: laptops can take DHCP from the switch.
3. Find the hosts:

   ```bash
   ping ai-01          # mDNS name, or ask for the IP (10.0.0.10+)
   ```

4. Open the shared file server (SMB) if set up by the organizers to see the models and datasets there. See [04 - Software -> Shared party services](04-software.md#7--shared-party-services) for how the share is set up.
5. Check the inference endpoint: Follow the organizers instructions via the workshop notebooks or by using your browser or `curl` to test that you can reach one or more of the inference servers.

## What's on the party LAN

- **Shared file server**: models (GGUF + safetensors) and datasets.
- **Inference server(s)**: vLLM/llama.cpp endpoints; point any OpenAI-compatible client at them, e.g. `http://ai-01:8000/v1`.
- **Optional:** shared Postgres, ComfyUI for image gen (port 8188).

## Quick start: run a model on your own laptop

If your laptop has no GPU (or you aren't sure):

1. Grab a **llamafiles** bundle from the shared server (single file, CPU-only).
2. Run it locally. No need to install anything.

If your laptop has a GPU or a performant (newer) CPU and plenty of RAM, the organizers will happily help you set up [Ollama](04-software.md#6--serving-models-to-the-lan).

If you have a larger GPU you can also set up llama.cpp. It will be the same flow as the host machines, just smaller models.

## House rules

- **Support each other.** This is a feminist space: no harassment, no gatekeeping, no assumptions. Help people who are new, we were all new at some point.
- **Don't touch other people's hardware unless asked.** No explanation needed.
- **Power:** no daisy-chaining power strips; if your power charging gets unstable, tell an organizer.
- **Downloads:** big files come from the shared server, not the internet (better experience for everyone).
- **No benchmark or blasting the server**: it's a shared resource!
- **Leave the space as you found it.**

## Who to ask

The organizers know where everything is, which ports are open, and which machine is doing what. Ask: that's what we're here for.

---

Back to [04 - Software](04-software.md) or Forward to: [06 - Use cases](06-use-cases.md)
