# 01 - Buying: pick parts that fit together

Three things to avoid when buying a build:

1. **The parts don't fit together** (wrong socket, wrong form factor, PSU too small). Much of this guide exists to prevent this.
2. **You buy the wrong GPU for your models.** VRAM decides which models fit.
3. **You overspend** on things that don't help (top-end CPUs, premium cases and cooling).

Start from the models you want to run, pick the GPU, then build the rest around it.

## Step 1 — what do you want to run?

Rough VRAM needs for common LLM sizes at 4-bit quantization (Q4_K_M), with room for the KV cache:

| Model size | Weights at Q4 (rough) | Comfortable VRAM | Notes |
| --- | --- | --- | --- |
| 7–8B | ~5-6 GB | 8–16 GB | great starter; even runs on a laptop GPU |
| 13B | ~9-10 GB | 16 GB | good quality/size balance |
| 30B | ~19-20 GB | 24 GB | needs a 24+ GB card (3090/4090-class) |
| 70B | ~40-42 GB | 48 GB+ | 2×24 GB, a 48–64 GB card, or CPU offload (slow) |

- These are rough guides. Long context, batching, and image models eat extra VRAM.
- Image models (e.g. Flux) want roughly 12–24 GB depending on resolution.
- If you're unsure, **24 or 32 GB is the sweet spot between cost and performance** for LLMs right now.

## Step 2 — pick the GPU first

> Did you know that GPUs are just special cards? We'll be describing them as such throughout this guide, so if you see "card", it means GPU!

For LLMs, a cheaper card with more VRAM beats a faster card with less.

- With new cards, check the VRAM specifications for that particular card, not the brand name.
- Different cards might have different GPU architectures, so it can be useful to search around for the particular architecture and see if people can easily run larger models or if people run into issues.
- Used cards are a completely legitimate path. A used 24 GB card is often half the price of a new one and runs the same models. (One of our 2017 machines with two 11 GB cards still does useful work, see below.)
- GPU pricing is very volatile right now; so sadly the advice is not to wait for a perfect moment.

## Step 3 — build the rest around it

The full shopping list:

| Component | What to check | Notes |
| --- | --- | --- |
| **GPU** | VRAM (above); power connectors (12VHPWR vs. adapters) | the single most important part |
| **CPU** | Socket matches the board; enough cores for CPU offload | don't overspend; a mid-range 8–16 core is plenty |
| **Motherboard** | Socket, form factor, RAM type, M.2 slots, CPU support list | see the compatibility checklist |
| **RAM** | Type (DDR4/DDR5) and speed supported by the board; 32–64 GB+ | more system RAM = bigger models you can CPU-offload |
| **Storage** | M.2 NVMe; 2–4 TB | models are big; you want them local |
| **CPU cooler** | Socket, TDP rating fits CPU, height fits case clearance | air coolers are cheap and quiet; and include thermal paste |
| **Case** | Form factor; GPU length; cooler height; PSU length | check the case maker's compatibility list |
| **Power supply (PSU)** | Wattage ≥ total TDP + ~30% headroom; right connectors | Ensure reputable brand |
| **USB stick (16–64 GB)** | USB 3.0 | for the OS install, this is easy to forget! |
| **Monitor + keyboard + mouse** | any | whatever ones you have lying around at home are fine |
| **Power strip / surge protection** | rated for the load | machine + monitor + switch all need power |
| **Zip ties / cable combs** | optional | for taming cables |
| **Ethernet cable** | long enough to reach the switch | the machine plugs into the party LAN |

## Compatibility checklist (do this *before* ordering)

- [ ] CPU socket = motherboard socket (e.g. AM5 <-> AM5)
- [ ] Board form factor = case form factor (ATX / mATX / mini-ITX)
- [ ] RAM type (DDR4 vs. DDR5) supported by the board
- [ ] Cooler: right socket, TDP rating greater or equal to your CPU, height fits in case "CPU cooler clearance"
- [ ] GPU: length ≤ case max GPU/card length; power connectors match the power supply (or you have the adapter)
- [ ] Power supply wattage ≥ (CPU thermal design power (TDP) + GPU TDP + ~100 W) + ~30% headroom
- [ ] Board has enough M.2 slots for your storage plans
- [ ] Your CPU is on the board's support list (older BIOS may need an update, or you can ask the seller to flash the latest BIOS or do it yourself)
- [ ] (For a party) the machine's network interface card (NIC) matches the switch (gigabit or 10GbE)

### The "lego geometry" check (dimensions)

Everything has to fit together physically, like legos and the largest pieces set the constraints:

1. **GPU length** (often the longest thing) vs. case max GPU/PCIe card length.
2. **CPU cooler height** vs. case cooler clearance.
3. **PSU length** vs. case.
4. **RAM heatspreader height** vs. cooler (rarely a problem, but check with tall kits + big air coolers).
5. **M.2 + heatsink thickness** vs. case backplate (a real problem in compact ITX cases).

The case manufacturer's compatibility list is your friend (usually on the manufacturer website). Check it before ordering, not after.

**Worked example (our build):** the RTX 5090 Phantom is **331.9 mm long, 3.5 slots wide**, and wants **one 16-pin (12V-2×6) power connector** at ~575 W TGP. It fits the Jonsbo Z20, but a shorter or narrower ITX case would not take it, and a PSU without a native 16-pin cable would need an adapter, but our PSU came with all necessary cables for the GPU. That's why we check length *and* slot width *and* connectors, and why the 1200 W PSU is well within power needed (575 W GPU + ~120 W CPU + the rest of the box).

## Budget tiers

| Tier | Rough budget (EUR) | Example | Good for |
| --- | --- | --- | --- |
| **Starter** | ~1.5–3k | used 24 GB GPU, mid CPU, 32–64 GB RAM | running 7–30B models |
| **What we built** | ~4.8k | see below | 30B-class models comfortably (70B with CPU offload), fast inference, headroom |
| **Multi-GPU** | 8k+ | 2×24–32 GB | 70B-class models, tensor parallelism |

We paid about €4,800 for the first LAN party machine, and we'd tell a first-time builder: **you do not need to spend that much to have a great time.** The starter tier runs the models that make a party fun.

## What we actually built

The machine that went to the party (full writeup with photos on the [blog](https://blog.kjamistan.com/building-out-my-home-ai-lab-for-private-and-local-ai.html)):

| Component | What we chose | Price (EUR) |
| --- | --- | --- |
| GPU | [Gainward GeForce RTX 5090 Phantom](https://www.gainward.com/main/vgapro.php?id=1225&tab=ov&lang=en) (32 GB GDDR7) | 2,999.00 |
| CPU | AMD Ryzen 7 9800X3D (8-core, AM5) | 538.79 |
| Storage | Samsung 990 PRO 4 TB NVMe (PCIe 4.0, M.2 2280) | 328.03 |
| Motherboard | GIGABYTE B850I Aorus Pro (mini-ITX, AM5) | 298.99 |
| RAM | G.Skill Trident Z5 48 GB DDR5-8200 (2×24, XMP 3.0) | 260.58 |
| Power supply | Corsair RM1200e (1200 W, 80+ Gold) | 239.90 |
| Case | Jonsbo Z20 (mini-ITX)¹ | 94.90 |
| Cooling | Thermalright Peerless Assassin 120 SE A-RGB | 44.90 |
| Shipping | | 20.98 |
| **Total** | | **€ 4,826.07** |

### The networking kit we brought

| Component | What we chose | Price (EUR) |
| --- | --- | --- |
| Switch | MikroTik CRS328-24P-4S+ (24-port 10G PoE, rackmount) | 400.19 |
| USB-to-Ethernet adapters | TP-Link UE300C gigabit, ×10 | 180.70 |
| **Total** | | **580.89** |

> 📝 **What happened to us:** if you only connect one server and a few laptops, a smaller, cheaper switch will do fine; the 24-port 10G switch is for fast model transfers and lots of machines. We bought parts for the machine and networking from a mix of vendors (MediaMarkt, Alternativ, NotebooksBilliger, CaseKing, OMG.de).

### The 2017 machine (proof that older parts work)

| Component | What it is |
| --- | --- |
| GPUs | Gainward GeForce GTX 1080 Ti ×2 (11 GB each) |
| RAM | Kingston ValueRAM 16 GB DDR4-2400 ×8 (128 GB total) |
| Motherboard | ASUS X99-E WS |
| Power supply | Corsair AX1500i (1500 W, 80+ Titanium) |
| Storage | Intel 480 GB SATA SSD |
| Case | Corsair Carbide Air 540 |
| CPU / cooling | unknown (receipts lost) |

Two 11 GB cards from 2017 still run small LLMs and other models (like diffusion models for image generation) today. **Don't let the "outdated" feeling stop you from using what you have.**

## Pre-order checklist

- [ ] I picked the models I want to run (set my VRAM target)
- [ ] I picked a GPU with that VRAM
- [ ] All items on the compatibility checklist are ticked
- [ ] USB stick for the OS is in the cart
- [ ] I know where the machine will live (power, space, heat)

---

< Back to [README](../README.md)  or Forward to > [02 - Build](02-building.md)
