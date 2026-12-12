# Dual-Boot Model Server Guide
## Ubuntu 26.04 Desktop LTS 

**Target hardware:** [example]: Gaming PC with RTX 3090 (24 GB VRAM), 32 GB RAM, minimum 50 GB unallocated space for Linux

**Goal:** Stable Ubuntu Desktop dual-boot next to Windows 10/11 that serves local LLMs via vLLM. Streams GGUF weights from a NAS, exposes an OpenAI-compatible API for Cursor + Grok sub-agent delegation (1–5 parallel agents), and stays light when idle.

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

- Model weights stay on the NAS — never copy large GGUFs onto the local root volume.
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
  --model /mnt/nas-models/PATH/TO/YOUR_MODEL.gguf \
  --served-model-name qwen3-30b \
  --host 0.0.0.0 \
  --port 8000 \
  --tensor-parallel-size 1 \
  --max-model-len 8192 \
  --gpu-memory-utilization 0.85
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Replace the model path. The service runs as user `admin`.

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

## 9. Connect Cursor / Grok

In Cursor → Settings → Models → OpenAI-compatible:
- Base URL: `http://YOUR_SERVER_IP:8000/v1`
- API Key: any string
- Model name: `qwen3-30b`

## 10. Thermal Monitoring

```bash
watch -n 5 nvidia-smi
```

- Idle: ~30 W
- Under load: stay under ~80–83 °C

## 10. Daily Workflow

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
| Cursor cannot reach API        | Firewall (`ufw allow 8000`), correct IP/port     |
| Slow cold start                | NAS bandwidth; consider local NVMe cache later   |
| GRUB menu too slow             | Edit `/etc/default/grub` → `GRUB_TIMEOUT=3`, then `sudo update-grub` |
| USB won’t boot                 | Confirm GPT + UEFI in Rufus; try different USB port or boot menu key |

---

*Tested path: Ubuntu 26.04 LTS Server, NVIDIA drivers via ubuntu-drivers, vLLM via pip, Qwen3-style GGUF on NAS.*
