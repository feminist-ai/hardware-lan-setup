# 04 · Software: from fresh OS to serving the party

If you're new to Linux, be patient with yourself and take it slow. If you've run Linux before, you'll still find the version-matrix section useful, because AI setups require extra attention.

The infrastructure to service layers:

```
your job (train / fine-tune / serve)
   └─ Python or C++ library (PyTorch, vLLM, llama.cpp, ...))
        └─ GPU software (CUDA / ROCm / specialized for your hardware)
             └─ GPU driver
                  └─ OS (Linux)
```

Set up each layer and **test it before moving up**. When something breaks, work down this ladder: check driver, then check GPU software, then check library, finally check the job.

## 1 - Operating system

**Recommendation: Ubuntu LTS** (the current long-term release). It's the default in most AI docs, has the smoothest NVIDIA driver story, and is beginner-friendly.

- Create an installer USB (any 16–64 GB USB 3.0 stick): download the `.iso` from ubuntu.com, write it with whatever ISO-/ disk-writer works on your laptop.
- Connect your GPU machine to the internet (Ethernet cable to your home switch), for faster installation.
- Boot from USB (you set the boot order in [02 - Build](02-building.md)), install.

## 2 - GPU drivers

Check what drivers your GPU supports before installing because GPU vendors can change chip architectures and the open-source driver may not support your card. Look at the GPU's spec page, then search; someone has usually already written about it.

- If open-source drivers work, install those. If only proprietary drivers work, install those.
- On Ubuntu, the supporting packages for GPUs usually start with the GPU brand name. For NVIDIA, the drivers will look like `nvidia-` (e.g. `sudo apt install nvidia-driver-xxx`). Check which package matches the drivers recommended by your operating system and card combination.
- **Reboot** so the driver loads.
- Test:

```bash
nvidia-smi
```

or for AMD:

```bash
rocm-smi
```

You should see your GPU in a table (name, VRAM, drivers, running processes). For special cards or other GPUs the equivalent tool is different, so look up the "-smi" equivalent in the card and driver documentation.

## 3 - GPU software (CUDA / ROCm / other)

- **NVIDIA uses CUDA.** Install from the NVIDIA website for the newest version. Some Python libraries only support newer CUDA. Pick your OS and the right installer type on the download page.
- **AMD uses ROCm** (or OpenCL-based options). Check the ROCm system requirements for your card + OS.
- If you are using a specialty card or another type of GPU/TPU/etc, follow the vendor instructions for what GPU software is needed to run machine learning workloads.

**The version matrix is important:** The driver, GPU software, PyTorch, vLLM or other serving like llama.cpp each have compatibility windows. When in doubt, start with the **newest** GPU software and let the library pick (see below). And know that **upgrading CUDA/ROCm later can break existing inference and Python environments** which is why each project gets its own Python environment, and why we start fresh.

## 4 - If running Jupyter or inference via Python, setup one virtualenv per project

Many beginners prefer **uv** (fast, simple), so use it if you're new to Python; conda works too.

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv venv --python [PUT LATEST STABLE VERSION HERE] .venv
source .venv/bin/activate
```

**One virtual environment per project or use case.** ML/AI libraries pin dependencies on Python version, GPU-software version, and other libraries, so:

1. Pick the **most important library** for the project first (usually PyTorch; sometimes vLLM or Hugging Face).
2. Create a fresh venv with a Python version that library supports.
3. Install the main library with the **recommender**: PyTorch's page gives you the exact command for your OS + GPU software:

```bash
uv pip install torch --index-url https://download.pytorch.org/whl/cu124   # example — use the page's output
```

4. **Test it** in the venv (once you have run activate):

First, get a Python shell by typing: python (or sometimes python3).

```python
import torch
torch.cuda.is_available()          # should be True
torch.cuda.get_device_name(0)      # should match your card
```

5. Install the rest **without letting the main library's version change**. Pin the main library in the install, like `uv pip install your-main-library==1.2.3 new-library` or watch what changes after each install.

## 5 - Models

Where do the model files come from?

- **Hugging Face** (safetensors, full precision): the default for training/fine-tuning:

  ```bash
  uv pip install -U "huggingface_hub[cli]"
  hf download Qwen/Qwen2.5-7B-Instruct --local-dir /srv/shared/models/qwen2.5-7b-instruct
  ```

- **GGUF** (quantized, for llama.cpp/Ollama inference). These are smaller, faster to load, and run with less VRAM.
- **llamafiles** bundle a model + runtime into a single file; great for CPU-only or no-CUDA fallback machines (i.e. attendee laptops). Check out what models [via the llamafile page](https://github.com/mozilla-ai/llamafile).

**Rule of thumb for a party:** the organizer downloads big models **once** to the shared file server; everyone else pulls from there. Don't make ten laptops re-download the same 15 GB over the internet.

## 6 - Serving models to the LAN

Two good options, from simplest to most powerful:

**Ollama** (beginner-friendly, great for quick chats):

```bash
curl -fsSL https://ollama.com/install.sh | sh
OLLAMA_HOST=0.0.0.0 ollama serve &
ollama run qwen2.5:7b
```

**vLLM** (fast, OpenAI-compatible API, multi-GPU):

```bash
uv pip install vllm
vllm serve Qwen/Qwen2.5-7B-Instruct \
  --host 0.0.0.0 --port 8000
```

**llama.cpp** (fast, OpenAI-compatible, can run multiple small models (GGUFs) concurrently)

```bash
curl https://llama.app/install.sh | sh
~/.llama-app/llama serve -hf unsloth/Qwen3-4B-GGUF:Q4_0 \
  --host 0.0.0.0 --port 8000
```

Whatever you chose, you should be able to now check what model is loaded and run a local inference task.

Open up a new shell / terminal on the machine without interrupting your current shell. Then run:

```bash
curl http://127.0.0.1:8000/v1/models
```

You should see a JSON response with a list of the model you loaded above.

Then run:

```bash
curl http://127.0.0.1:8000/v1/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"MODEL_NAME_HERE (copy it directly from above output)","prompt":"Hello!"}'
```

Notes:

- `--host 0.0.0.0` is what makes it reachable by other machines on the LAN (default is localhost only).
- Before the party starts, open the port to the party subnet only:

  ```bash
  sudo ufw allow from 10.0.0.0/24 to any port 8000 proto tcp
  sudo ufw enable
  ```

- An attendee can then use any OpenAI-compatible client, e.g.:

  ```bash
  curl http://ai-01:8000/v1/completions \
    -H "Content-Type: application/json" \
    -d '{"model":"Qwen/Qwen2.5-7B-Instruct","prompt":"Hello from the LAN!","max_tokens":16}'
  ```

- Model names and CLI flags drift between releases, so if a command 404s or errors, check the current docs.
- If you are using llama.cpp, we highly recommend downloading several small models you can run concurrently and serving them via a [config.ini file](https://github.com/ggml-org/llama.cpp/blob/master/docs/preset.md).

**Image generation:** ComfyUI (with Flux or other models) runs great in Docker. The pattern: a container with GPU access (`--gpus all` / NVIDIA Container Toolkit), a host volume for `models/` and `output/`, and port **8188** published to the LAN.

Check [ComfyUI's self-hosting docs](https://docs.comfy.org/development/deploy/self-hosting) for the current advice, and leave time to put the model files in the shared `models/` directory so every machine uses the same copies.

## 7 - Shared party services

### File server (SMB)

One machine (usually the biggest) hosts the shared models + datasets:

```bash
sudo apt install samba
sudo mkdir -p /srv/shared/{models,datasets}
sudo chmod 2775 /srv/shared
sudo usermod -aG sambashare $USER   # or your group name
```

Append to `/etc/samba/smb.conf`:

```ini
[shared]
   path = /srv/shared
   browseable = yes
   writable = yes
   create mask = 0664
   directory mask = 0775
```

Then:

```bash
sudo smbpasswd -a $USER
sudo systemctl restart smbd
```

Attendees mount it (Linux: `smbclient -L //ai-01` to list; `mount -t cifs //ai-01/shared /mnt/shared -o user=you` or via the file manager; macOS: `⌘K` → `smb://ai-01`).

### Sharing models and data via the SMB

All models should be in an easy to navigate `/models` subfolder on the share (`/srv/shared`).

You'll want to download some [llamafiles](https://www.mozilla.ai/llamafile), and maybe a few other model files there. Users can then use a GUI or command line to copy and paste the model files into their working directory.

Many users will have computers that can run ollama. Once they install ollama for their operating system, you can share downloaded ollama files via the SMB and have folks copy them.

```bash
rsync -av /mnt/shared/ ~/.ollama/models/
```

If you have announced you are collecting or hosting data, make any shared data files available in a `/data` subfolder.

### Shared database (Postgres in Docker)

```bash
docker run -d --name lanpg \
  -e POSTGRES_USER=ai -e POSTGRES_PASSWORD=change-me -e POSTGRES_DB=shared \
  -p 5432:5432 \
  -v lanpg-data:/var/lib/postgresql/data \
  postgres:16
```

Connect over the LAN (always TCP when the server is on another machine):

```bash
psql -h ai-01 -U ai -d shared
```

> ⚠️ **Note on psql clients:** some clients and driver defaults look for a *local unix socket* (i.e. "is Postgres on this machine?") and will not play nice with a remote server. For a LAN database, always connect with an explicit host (`-h ai-01` / `host=ai-01` in the connection string).

### Firewall hygiene

- Allow only what the party needs, only from `10.0.0.0/24` (SMB 445, Postgres 5432, vLLM 8000, ComfyUI 8188).
- Keep the internet uplink unplugged unless you've decided otherwise ([03 - Network](03-network.md)).

## 8 · Run your first job

Now test the whole stack: load a small model, run a generation or a tiny fine-tune, and **check that it says it's using your GPU**. If not, restart at the top and verify each layer: driver (`nvidia-smi`), then GPU software, then library (`torch.cuda.is_available()`), and then your job.

If it prints tokens, celebrate! You're ready for [05 - Attendees](05-attendees.md) and [06 - Use cases](06-use-cases.md). If you haven't yet tested over the network, plug into your switch and give it a try from another computer.

---

< Back to [03 - Network](03-network.md)  or Forward to: [05 - Attendees](05-attendees.md) >
