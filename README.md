# Dual-Boot Model Server Guide
## Ubuntu 26.04 Desktop LTS 

**Target hardware:** [example]: Gaming PC with RTX 3090 (24 GB VRAM), 32 GB RAM, minimum 50 GB unallocated space for Linux

**Goal:** Stable Ubuntu Desktop dual-boot next to Windows 10/11 that serves local LLMs via vLLM. Streams ChatGPT open-model weights (for example `gpt-oss-20b`) from a NAS, exposes an OpenAI-compatible API for OpenCode (and optional Grok subscription sign-in inside OpenCode), and stays light when idle.

**Linux account used in this guide (testing defaults):** username=`admin` / password=`admin`

**Recommended ISO:** Ubuntu 26.04 LTS **Desktop** (not Server). Gives a normal GUI, easier driver setup, and the best everyday Ubuntu experience while still letting you run the vLLM service in the background.

---

## 1. Partitioning (minimum 50 GB unallocated)

This guide assumes you have **at least 50 GB of unallocated free space** on the same disk as Windows 10. Model weights live on the NAS, so the local Linux partition only needs space for the OS, packages, and temporary files.

### Create the unallocated space (from Windows 10/11)

Do this **before** booting the Ubuntu USB:

1. Open **Disk Management**:
   - Right-click the Start button → **Disk Management**
   - Or press `Win + R`, type `diskmgmt.msc`, Enter
2. Find the main Windows drive (usually Disk 0, the large NTFS partition).
3. Right-click the large Windows (C:) partition → **Shrink Volume**.
4. Enter the amount to shrink (minimum **50000 MB** for 50 GB; more is better if available).
5. Click **Shrink**. You should now see a black “Unallocated” region of at least 50 GB.
6. Leave that space unallocated — do **not** create a new volume or format it. The Ubuntu installer will use it.

**Notes:**
- If Shrink is limited, disable hibernation (`powercfg /h off` in an admin Command Prompt) or move the page file temporarily, then try again.
- Back up important data first. Shrinking is usually safe but not risk-free.

## 2. Download the Ubuntu Desktop ISO and Create the Bootable USB

### Download the ISO
Download it here:

1. Go to the official site: [ubuntu.com/download/desktop](https://ubuntu.com/download/desktop)
2. Download the latest **Ubuntu 26.04 LTS Desktop** ISO (amd64 / 64-bit).
   Direct: [releases.ubuntu.com/noble/ubuntu-26.04.5.1-desktop-amd64.iso](https://releases.ubuntu.com/noble/ubuntu-26.04.5.1-desktop-amd64.iso)
3. Save the file (usually ~5–6 GB).

**Optional verification** (recommended):
- On the download page or releases site, note the SHA256 checksum.
- On Windows, open PowerShell and run:
  ```powershell
  Get-FileHash .\ubuntu-26.04.5.1-desktop-amd64.iso -Algorithm SHA256
  ```
  Compare the hash [SHA256SUMS](https://releases.ubuntu.com/noble/SHA256SUMS)

### Create the Bootable USB (from Windows 10/11)
You need a USB drive of at least 8 GB (16 GB recommended). **This will erase the USB.**

1. Download **Rufus** (portable version is fine): https://rufus.ie/
2. Insert the USB drive.
3. Launch Rufus.
4. Settings:
   - **Device**: Select your USB drive (double-check the size so you don’t pick the wrong disk).
   - **Boot selection**: Click **SELECT** and choose the Ubuntu Desktop ISO you downloaded.
   - **Partition scheme**: **GPT**
   - **Target system**: **UEFI (non CSM)**
   - Leave other options at defaults.
5. Click **START**.
6. If prompted about ISOHybrid, choose **Write in ISO Image mode (Recommended)**.
7. Confirm the warning that the USB will be erased.
8. Wait until status shows **READY**.

The USB is now bootable.

### Boot from the USB
1. Insert the USB into the gaming PC.
2. Restart and enter the boot menu (common keys: F12, F10, Esc, or Del — depends on motherboard).
3. Select the USB drive.
4. Alternatively, in Windows: Settings → System → Recovery → Advanced startup → Restart now → Use a device → select USB.

### Recommended layout (use the 50 GB unallocated space)

| Partition | Size   | Mount     | Filesystem | Purpose                          |
|-----------|--------|-----------|------------|----------------------------------|
| root      | 42 GB  | `/`       | ext4       | OS, packages, temp files         |
| swap      | 8 GB   | swap      | swap       | CPU offload headroom             |

- Model weights stay on the NAS — never copy large open-model trees onto the local root volume.
- During the Ubuntu install:
  - Choose “Install Ubuntu” (the normal Desktop installer).
  - When prompted for third-party software / proprietary drivers, enable it.
  - Disable Secure Boot (or skip MOK enrollment) to avoid driver signing pain.
  - Dual-boot: the installer detects Windows 10 and sets up GRUB automatically.  
    Choose “Install alongside Windows” if offered, **or** use manual partitioning and select the unallocated space only. Do not touch the Windows partitions.
  - When asked for your name / username / password, set:
    - **Username:** `admin`
    - **Password:** `admin`
    (This guide uses these defaults for testing. Change them later if desired.)
- Complete the install, then reboot and remove the USB.

---

## 3. First Boot — Base System

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y build-essential git curl wget htop cifs-utils python3-pip python3-venv
```

## 4. NVIDIA Driver

```bash
sudo apt install -y ubuntu-drivers-common
sudo ubuntu-drivers install
sudo reboot
```

After reboot verify:
```bash
nvidia-smi
```
You should see the 3090 with a recent driver (570+ series).

Optional power limit:
```bash
sudo nvidia-smi -pl 280   # watts; stock 3090 is 350W
```

## 5. (Optional) Mount the NAS 'CIFS', if this is where your local models live..

```bash
sudo apt install -y cifs-utils smbclient
sudo mkdir -p /mnt/nas-models
sudo nano /etc/samba/credentials
```
Contents:
```
username=YOUR_NAS_USER
password=YOUR_NAS_PASS
```
```bash
sudo chmod 600 /etc/samba/credentials
```

List shares on the NAS (helps confirm the exact share name):
```bash
smbclient -L //192.168.1.X -U YOUR_NAS_USER
```

Add to `/etc/fstab` (adjust IP and share name).  
Many consumer/older NAS boxes require `vers=1.0` because modern kernels default to SMB2.1+:
```
//192.168.1.X/models /mnt/nas-models cifs credentials=/etc/samba/credentials,uid=1000,gid=1000,iocharset=utf8,file_mode=0644,dir_mode=0755,vers=1.0 0 0
```
If the NAS supports newer SMB, prefer `vers=2.1` or `vers=3.0` instead of 1.0.

Test:
```bash
sudo systemctl daemon-reload
sudo mount -a
ls /mnt/nas-models
```
If it fails with error(22), check `sudo dmesg | grep -i cifs | tail -15`.

## 6. Install vLLM

```bash
sudo mkdir -p /opt/vllm
sudo chown $USER:$USER /opt/vllm
python3 -m venv /opt/vllm
source /opt/vllm/bin/activate
pip install --upgrade pip
pip install vllm
```

vLLM’s wheel includes its own CUDA runtime. The NVIDIA driver from step 3 is the only system dependency required.

## 7. vLLM Systemd Service

```bash
sudo nano /etc/systemd/system/vllm.service
```

```ini
[Unit]
Description=vLLM OpenAI-compatible server
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=admin
WorkingDirectory=/opt/vllm
Environment="PATH=/opt/vllm/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin"
ExecStart=/opt/vllm/bin/vllm serve \
  --model MyPath \
  --served-model-name gpt-oss-20b \
  --host 0.0.0.0 \
  --port 8000 \
  --tensor-parallel-size 1 \
  --max-model-len 16384 \
  --gpu-memory-utilization 0.85 \
  --enable-auto-tool-choice \
  --tool-call-parser openai
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Set `--model` to your weights path (`MyPath` in this example). `--enable-auto-tool-choice` plus `--tool-call-parser openai` are required for gpt-oss-20b function/tool calling over `/v1/chat/completions`. Live laptop check against a box serving `gpt-oss-20b`: `curl http://10.2.89.112:8000/v1/models`. The service runs as user `admin`.

Enable and start:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now vllm
sudo systemctl status vllm
journalctl -u vllm -f
```

## 8. Verify the API

From another machine on the same LAN:
```bash
curl http://UBUNTU_SERVER_IP:8000/v1/models
```

Open firewall if needed:
```bash
sudo ufw allow 8000/tcp
```

## 9. Connect OpenCode (laptop client)

OpenCode 2.x can use both your **Grok / SuperGrok subscription** and this LAN vLLM server.

### A. Point OpenCode at this vLLM box

On the laptop (not the GPU box), create or edit `~/.config/opencode/opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "vllm": {
      "name": "vLLM (LAN)",
      "settings": {
        "baseURL": "http://YOUR_SERVER_IP:8000/v1"
      },
      "models": {
        "gpt-oss-20b": {
          "name": "gpt-oss-20b (vLLM)",
          "capabilities": {
            "tools": true
          }
        }
      }
    }
  },
  "model": "vllm/gpt-oss-20b"
}
```

Notes:
- Replace `YOUR_SERVER_IP` with the Ubuntu box LAN address (example from a live setup: `10.2.89.112`).
- Replace `gpt-oss-20b` with whatever `curl http://YOUR_SERVER_IP:8000/v1/models` returns under `data[].id`.
- OpenCode’s built-in `vllm` provider discovers `/v1/models` after a `/health` check. Discovered models start with tools disabled; listing the model explicitly (as above) is the reliable path when you care about tool use.
- Reload config: `opencode reload`, then confirm with `opencode --standalone models` (expect `vllm/gpt-oss-20b`).

Desktop install on Linux also ships a CLI at:

`~/.config/ai.opencode.desktop/cli/<version>-x64/opencode-cli`

### B. Link a Grok / SuperGrok subscription

No API key is required for the subscription path.

```bash
opencode auth login xai --method device
```

OpenCode prints a URL and short code. On any phone/laptop browser:

1. Open `https://accounts.x.ai/oauth2/device`
2. Enter the code (or use the `?user_code=` link OpenCode prints)
3. Approve access

Alternative in the TUI/Desktop: `/connect` → **xAI** → SuperGrok / device OAuth.

API-key fallback (pay-per-token, not the subscription):

```bash
opencode auth login xai --method key
# paste a key from https://console.x.ai
```

Check:

```bash
opencode auth list
opencode --standalone models | rg -i 'xai|grok|vllm'
```

### C. Sanity check from the laptop

```bash
curl http://YOUR_SERVER_IP:8000/v1/models
curl http://YOUR_SERVER_IP:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"gpt-oss-20b","messages":[{"role":"user","content":"ping"}],"max_tokens":16}'
```

---

## 10. OpenSSH on the vLLM box (host keys)

Install and prepare SSH on the **remote box** during setup so a laptop can later manage it. Do this on the box console or an already-open session — do not paste passwords into chat, and do not commit private keys.

### A. Install the SSH server (during apt setup)

On the remote box, with the other packages:

```bash
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
```

On Ubuntu Desktop the unit is usually `ssh`; if `systemctl status ssh` is missing, try `ssh.service` / `openssh-server`.

### B. Generate host keys discreetly

Host keys live under `/etc/ssh/`. If they are missing after install, create them on the box:

```bash
sudo ssh-keygen -A
```

That writes the standard host key pair set into `/etc/ssh/` (for example `ssh_host_ed25519_key` and `ssh_host_ed25519_key.pub`).

Alternative if you prefer the package maintainer path:

```bash
sudo dpkg-reconfigure openssh-server
```

Confirm the public host key exists:

```bash
sudo ls -l /etc/ssh/ssh_host_*_key.pub
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Keep every `ssh_host_*_key` **without** `.pub` private on the box (mode `600`, owned by root). Only the `.pub` files are safe to copy off-box.

### C. Replicate the public host key to the laptop

On the remote box, confirm the ed25519 host public key:

```bash
sudo cat /etc/ssh/ssh_host_ed25519_key.pub
```

On the **laptop**, create `~/.ssh` if needed, then copy that public host key file off the box:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
scp YOUR_USER@YOUR_SERVER_IP:/etc/ssh/ssh_host_ed25519_key.pub ~/.ssh/vllmbox_ssh_host_ed25519_key.pub
chmod 644 ~/.ssh/vllmbox_ssh_host_ed25519_key.pub
```

Replace `YOUR_USER` / `YOUR_SERVER_IP` with the box account and LAN address. The host `.pub` file under `/etc/ssh/` is normally world-readable; use a console or removable media copy instead of `scp` if you are not ready to open SSH from the laptop yet:

```bash
# On the box:
cp /etc/ssh/ssh_host_ed25519_key.pub /media/YOUR_USB/vllmbox_ssh_host_ed25519_key.pub
# On the laptop:
cp /media/YOUR_USB/vllmbox_ssh_host_ed25519_key.pub ~/.ssh/vllmbox_ssh_host_ed25519_key.pub
chmod 644 ~/.ssh/vllmbox_ssh_host_ed25519_key.pub
```

Optional: pin it in `~/.ssh/known_hosts` yourself later (hash or clear form) once you choose how you connect. This guide only covers installing `openssh-server`, generating host keys on the box, and copying the **public** host key material to the laptop for management — not live `ssh-copy-id` or password login from an agent.

### Security notes

- Never commit `/etc/ssh/ssh_host_*_key` private host keys or laptop private keys.
- Never paste box account passwords into chat, tickets, or the repo.
- Only the `.pub` host key leaves the box in this section.

---


## 11. Thermal Monitoring

```bash
watch -n 5 nvidia-smi
```

- Idle: ~30 W
- Under load: stay under ~80–83 °C

## 12. Daily Workflow

- Boot Ubuntu from GRUB when serving models
- Boot Windows 10 for gaming
- Service runs in the background; manage over SSH
- Stop serving: `sudo systemctl stop vllm`

## Troubleshooting

| Symptom                        | Fix                                              |
|--------------------------------|--------------------------------------------------|
| nvidia-smi fails               | Re-run `sudo ubuntu-drivers install`             |
| vLLM OOM                       | Lower `--gpu-memory-utilization` to 0.7–0.75    |
| NAS mount fails at boot        | Check fstab (share name + vers=1.0), credentials perms (600), `sudo dmesg | grep -i cifs` |
| OpenCode cannot reach API      | Firewall (`ufw allow 8000`), correct IP/port     |
| Slow cold start                | NAS bandwidth; consider local NVMe cache later   |
| GRUB menu too slow             | Edit `/etc/default/grub` → `GRUB_TIMEOUT=3`, then `sudo update-grub` |
| USB won’t boot                 | Confirm GPT + UEFI in Rufus; try different USB port or boot menu key |

---

*Tested path: Ubuntu 26.04 LTS Desktop, NVIDIA drivers via ubuntu-drivers, vLLM via pip, ChatGPT open model `gpt-oss-20b` on NAS; OpenCode 2.5.1 laptop client with Grok subscription + LAN vLLM.*
