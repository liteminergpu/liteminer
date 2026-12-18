<p align="center"><b>English</b> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.vi.md">Tiếng Việt</a></p>

<p align="center"><img src="assets/banner.png" width="880" alt="LiteMiner. Light, yet fast."></p>

<p align="center"><b>The simple way to mine Pearl (PRL) and Quantus (QTC) on NVIDIA and AMD GPUs.</b></p>

<p align="center">
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/liteminergpu/liteminer?label=release&color=6b5bff"></a>
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Downloads" src="https://img.shields.io/github/downloads/liteminergpu/liteminer/total?label=downloads&logo=github"></a>
<a href="https://hub.docker.com/r/liteminer/liteminer"><img alt="Docker pulls" src="https://img.shields.io/docker/pulls/liteminer/liteminer?logo=docker&logoColor=white"></a>
<a href="#quick-start"><img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20HiveOS-0a7bbb"></a>
<a href="#gpus-and-hashrate"><img alt="GPUs" src="https://img.shields.io/badge/GPU-NVIDIA%20%7C%20AMD-76b900?logo=nvidia&logoColor=white"></a>
<a href="#coins-algorithms-and-dev-fee"><img alt="Coins" src="https://img.shields.io/badge/coins-PRL%20%7C%20QTC-e8a33d"></a>
<a href="#coins-algorithms-and-dev-fee"><img alt="Dev fee" src="https://img.shields.io/badge/dev%20fee-2%25-555555"></a>
<a href="https://www.virustotal.com/gui/file/7d3f9bca12ed1a0be672158e55cf06d28662f6be6bdd1577563b4f8647267eef"><img alt="VirusTotal" src="https://img.shields.io/badge/VirusTotal-report-394eff?logo=virustotal&logoColor=white"></a>
<a href="#support"><img alt="Support" src="https://img.shields.io/badge/support-lmsupp%40proton.me-6d4aff?logo=protonmail&logoColor=white"></a>
<a href="https://t.me/liteminergpu"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-%40liteminergpu-26A5E4?logo=telegram&logoColor=white"></a>
<a href="https://discord.com/users/1572214196995624980"><img alt="Discord" src="https://img.shields.io/badge/Discord-liteminer.support-5865F2?logo=discord&logoColor=white"></a>
<a href="#license"><img alt="License" src="https://img.shields.io/badge/license-freeware%2C%20closed%20source-lightgrey"></a>
</p>

LiteMiner is the miner you have always wanted: up-to-date algorithms tuned for every GPU architecture, a convenient desktop app (GUI) or a terminal miner (CLI), automatic coin choice, backup pools, practical tips and a log that is easy to read. Run it at full speed on a rig, or let it work quietly in the background of your everyday PC, giving way to games and other programs. For Windows, Linux and HiveOS.

## Contents

- [Screenshots](#screenshots)
- [Highlights](#highlights)
- [Quick start](#quick-start): [Windows](#windows) · [Linux](#linux) · [HiveOS](#hiveos) · [Docker and GPU rentals](#docker-and-gpu-rentals-vastai-cloreai-runpod-and-other-gpu-clouds)
- [Downloads and checksums](#downloads-and-checksums)
- [Coins, algorithms and dev fee](#coins-algorithms-and-dev-fee)
- [Supported pools](#supported-pools)
- [CLI reference](#cli-reference)
- [Stats and logs](#stats-and-logs)
- [GPUs and hashrate](#gpus-and-hashrate)
- [Where LiteMiner keeps its files](#where-liteminer-keeps-its-files)
- [Troubleshooting](#troubleshooting)
- [Support](#support)
- [License](#license)

## Screenshots

<p align="center"><img src="assets/gui-dashboard-en.png" width="880" alt="Graphical interface (GUI)"><br><sub>Graphical interface (GUI)</sub></p>

<p align="center"><img src="assets/cli-rig.png" width="880" alt="Miner in the terminal (CLI)"><br><sub>Miner in the terminal (CLI)</sub></p>

<details>
<summary><b>More screenshots: setup assistant and settings</b></summary>
<br>
<p align="center"><img src="assets/gui-wizard-en.png" width="49%" alt="Setup assistant"> <img src="assets/gui-settings-en.png" width="49%" alt="Settings"></p>
</details>

## Highlights

**1. Start mining in a couple of clicks instead of digging through documentation.** Unpack the archive, start `LiteMiner-GUI` and answer a few simple questions. The setup assistant explains what a wallet and a pool are, picks the nearest pool server, checks your address and starts mining, even if you have never dealt with crypto before. The app is available in 11 languages. Prefer the terminal? The same miner starts there with a single command.

**2. Fast, with honest numbers.** Every GPU architecture gets its own built-in settings, and for Pearl the miner can also fine-tune them on your card. After every change we measure the speed again on our own and rented GPUs. The [hashrate table](#gpus-and-hashrate) shows what LiteMiner actually achieved on each card we tested: real measurements only, no estimates and no rounding up.

**3. The features you were missing.** Mine the coin that pays more right now and switch automatically when the other one becomes more profitable. The miner notices when you start a game or put the GPU to other use, and lowers its load so it never gets in your way. Pause on battery power, keep the PC awake only while mining, protect the GPU from overheating, recover from pool and network failures on its own, and much more. Each of these features is set up with a single click.

And a few things you will never have to think about:

- **Boost and Eco for your GPU, if you want them.** LiteMiner can tune the card for you: *Boost* looks for the highest hashrate, *Eco* for the most hashrate per watt, so the card runs cooler and quieter. Settings change in small steps, the results are checked, and at the first sign of trouble LiteMiner steps back. The power limit and the voltage never go above the factory values, and your own settings come back as soon as mining pauses or stops. Until you turn it on, the card's settings stay as they are, and undervolting or a power limit set in your own tool keeps working. NVIDIA GPUs for now.
- **Three mining modes:** *Maximum speed*; *Automatic*, which runs at full speed while the GPU is free and gives way when you need it; *Only when the computer is idle*.
- **One process per GPU.** If a card fails or its driver hangs, only that card is restarted, not the whole rig.
- **Pools that keep working:** TLS with certificate verification, automatic choice of the nearest server, up to eight backup pools, plain TCP where TLS is blocked, SOCKS5 proxies and DNS over HTTPS.
- **A read-only local API** for dashboards and scripts, and JSON logs on request.
- **Every share is verified on the CPU** before it is sent, so a faulty GPU calculation never turns into rejected shares.

## Quick start

### Windows

1. [Download the latest release](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-0.9.1-windows-x64-portable.zip) (`LiteMiner-0.9.1-windows-x64-portable.zip`).
2. Unpack the archive into any folder.
3. Start **`LiteMiner-GUI.exe`**. The setup assistant will guide you through the rest.

Or download only [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-GUI.exe): the same desktop app in one file, it starts without unpacking.

Prefer the terminal? Enter your wallet (and your pool, if you use another one) at the top of `start_LiteMiner_pearl.bat` or `start_LiteMiner_quantus.bat` and run it, or start the miner directly:

```bat
LiteMiner.exe -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
LiteMiner.exe -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1 --background
```

Or download, unpack and start it with a single PowerShell command:

```powershell
irm https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-0.9.1-windows-x64-portable.zip -OutFile LiteMiner.zip; Expand-Archive LiteMiner.zip .; .\LiteMiner-0.9.1-windows-x64\LiteMiner-GUI.exe
```

Requirements: Windows 10 or 11 (x64) and an up-to-date graphics driver. The desktop app needs Windows 10 version 1809 or newer; the terminal miner (`LiteMiner.exe` and the `.bat` files) runs on any Windows 10 x64.

> [!TIP]
> No wallet yet? A free [Kryptex account](https://www.kryptex.com/register?ref=b629c482) works for both coins: enter its username (`krxXXXXXX`) as the wallet, and Kryptex will pay out in BTC or USDT, whichever you choose.

### Linux

The fastest way: one command downloads, unpacks and starts mining. Replace `YOUR_WALLET` with your wallet (and the pool, if you use another one):

Pearl:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-0.9.1-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-0.9.1-linux-x64 && ./LiteMiner -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
```

Quantus:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-0.9.1-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-0.9.1-linux-x64 && ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1
```

The same folder contains the desktop app: `./LiteMiner-GUI`.

Packages for different distributions:

```bash
# Debian, Ubuntu, Linux Mint, Pop!_OS
wget https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/liteminer_0.9.1_amd64.deb https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/liteminer-gui_0.9.1_amd64.deb
sudo apt install ./liteminer_0.9.1_amd64.deb ./liteminer-gui_0.9.1_amd64.deb
```

```bash
# Fedora, RHEL, AlmaLinux, Rocky Linux (openSUSE: sudo zypper install ...)
sudo dnf install https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/liteminer-0.9.1-1.x86_64.rpm https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/liteminer-gui-0.9.1-1.x86_64.rpm
```

```bash
# Flatpak
wget https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-0.9.1.flatpak
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install --user ./LiteMiner-0.9.1.flatpak
flatpak run org.liteminer.LiteMiner
```

The `liteminer` package contains the terminal miner for servers and rigs; `liteminer-gui` adds the desktop app. To run the miner as a service, use `sudo systemctl enable --now liteminer@YOUR_USER`; the service reads `~/.local/share/liteminer/miner.json`. More details: `man liteminer`.

Requirements: x86-64; glibc 2.28 or newer for the terminal miner (Ubuntu 20.04, Debian 10, RHEL 8 or later) and 2.34 or newer for the desktop app (Ubuntu 22.04, Debian 12, Fedora 35, RHEL 9 or later); X11 or Wayland. NVIDIA needs the proprietary driver (the CUDA Toolkit is not needed), AMD an OpenCL driver such as ROCm. Minimal systems and containers also need the `ca-certificates` package for TLS pools.

### HiveOS

For faster setup, import the PRL or QTC flight sheet from the README.md inside the HiveOS archive, then select your wallet.

In HiveOS, Pearl is the coin **PRL** and Quantus is **QUAN**: the ticker QTC there belongs to another coin (QubitCoin).

Create a flight sheet: **Coin**: your coin, **Wallet**: your wallet, **Pool**: *Configure in miner*, **Miner**: *Custom*. Then click **Setup Miner Config** and fill in:

| Field | Value |
|---|---|
| Miner name | `liteminer` (filled in from the URL) |
| Installation URL | `https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/liteminer-0.9.1.tar.gz` |
| Hash algorithm | `pearlhash` or `quantus` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` or `%WAL%/%WORKER_NAME%` |
| Pool URL | `stratum+ssl://prl.kryptex.network:8048` (Pearl) or `stratum+ssl://qtc.kryptex.network:8049` (Quantus) |
| Pass | `x` |
| Extra config arguments | optional, for example `--devices 0,2` or `--thermal off` |

Apply the flight sheet to the rig. All GPUs mine under your worker name (`--worker-per-gpu` in Extra config arguments makes each a separate worker, `<worker>_gpuN`), Hive shows the hashrate of every GPU, and overclocking stays in your Hive OC profile: LiteMiner never touches it. Log: `/var/log/miner/custom/liteminer.log`; console: `miner` in the Hive shell. Only the first Pool URL is used; an address without `stratum+ssl://` or `stratum+tcp://` is checked for TLS automatically. Extra config arguments may take several lines.

### Docker and GPU rentals (Vast.ai, Clore.ai, RunPod and other GPU clouds)

Docker needs a Linux host (or Windows with Docker Desktop and WSL 2) with the NVIDIA driver and the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html). The container supports NVIDIA GPUs only.

```bash
docker run -d --name liteminer --gpus all --restart unless-stopped -v liteminer-data:/data \
  liteminer/liteminer:0.9.1 -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
docker logs -f liteminer
```

Instead of options, the container also accepts the environment variables `LITEMINER_ALGORITHM`, `LITEMINER_POOL`, `LITEMINER_WALLET`, `LITEMINER_WORKER`, `LITEMINER_PASSWORD` and `LITEMINER_DEVICES`. Keep the `/data` volume: it holds the logs and the tuning results of each GPU, so a restart does not tune again. `docker stop -t 60 liteminer` lets every GPU finish its current work.

In a GPU cloud, choose the `liteminer/liteminer:0.9.1` image and set `LITEMINER_ALGORITHM`, `LITEMINER_POOL` and `LITEMINER_WALLET` in the environment variables of the template. Or take any Ubuntu image with CUDA (for example `nvidia/cuda:12.4.1-base-ubuntu22.04`) and use this as the on-start script:

```bash
apt-get update && apt-get install -y --no-install-recommends ca-certificates curl
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-0.9.1-linux-x64-portable.tar.gz | tar -xz -C /opt
cd /opt/LiteMiner-0.9.1-linux-x64 && nohup ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w cloud1 > /var/log/liteminer.log 2>&1 &
```

All GPUs of the instance will mine. Follow the log with `tail -f /var/log/liteminer.log`. Rented servers often run hot by design: if the provider controls the temperatures, `--thermal off` leaves them to it.

## Downloads and checksums

All files of release 0.9.1 are on the [releases page](https://github.com/liteminergpu/liteminer/releases/latest). To check a download against `SHA256SUMS.txt`, run `certutil -hashfile FILE SHA256` on Windows or `sha256sum -c --ignore-missing SHA256SUMS.txt` on Linux.

| Platform | File | Size | SHA-256 | Scan |
|---|---|---:|---|---|
| Windows x64 (portable) | [`LiteMiner-0.9.1-windows-x64-portable.zip`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-0.9.1-windows-x64-portable.zip) | 119.8 MB | <sub>`7d3f9bca12ed1a0be672158e55cf06d28662f6be6bdd1577563b4f8647267eef`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/7d3f9bca12ed1a0be672158e55cf06d28662f6be6bdd1577563b4f8647267eef) |
| Windows x64 (desktop app only) | [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-GUI.exe) | 133.8 MB | <sub>`da6df1d908c9506ccc1b706c76232f08631bbad46f6bc1e3ab1b2873c3f686fd`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/da6df1d908c9506ccc1b706c76232f08631bbad46f6bc1e3ab1b2873c3f686fd) |
| Linux x64 | [`LiteMiner-0.9.1-linux-x64-portable.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-0.9.1-linux-x64-portable.tar.gz) | 116.1 MB | <sub>`5ba58404493e86857be5229413b5576e8632ef04f7ad90a40df9d1ea8d75c806`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5ba58404493e86857be5229413b5576e8632ef04f7ad90a40df9d1ea8d75c806) |
| HiveOS | [`liteminer-0.9.1.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/liteminer-0.9.1.tar.gz) | 34.2 MB | <sub>`898c89511be04d6e8bdc7a54878a3e4d0c4e1cdfa23f7e10eb61d389967f00f2`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/898c89511be04d6e8bdc7a54878a3e4d0c4e1cdfa23f7e10eb61d389967f00f2) |
| Docker build context | [`LiteMiner-0.9.1-docker.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-0.9.1-docker.tar.gz) | 34.2 MB | <sub>`8d00434f3d574b19b7ea9b559c6e6cc92252041273b9890376d097fb90fa02c3`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/8d00434f3d574b19b7ea9b559c6e6cc92252041273b9890376d097fb90fa02c3) |
| Debian / Ubuntu | [`liteminer_0.9.1_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/liteminer_0.9.1_amd64.deb) | 34.3 MB | <sub>`a193bbf73451f66af4f7809ee0275b424f08231222dd5dcc25099e5669f9444c`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/a193bbf73451f66af4f7809ee0275b424f08231222dd5dcc25099e5669f9444c) |
| Debian / Ubuntu | [`liteminer-gui_0.9.1_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/liteminer-gui_0.9.1_amd64.deb) | 47.8 MB | <sub>`0bb642ee8af453f4821dca0c554ba4ddfa1272aaf7a3cfa57cab01c06cc93e44`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/0bb642ee8af453f4821dca0c554ba4ddfa1272aaf7a3cfa57cab01c06cc93e44) |
| Fedora / RHEL / openSUSE | [`liteminer-0.9.1-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/liteminer-0.9.1-1.x86_64.rpm) | 28.0 MB | <sub>`94c5426912ab9ac5c4b681ceb76ca5369c2167952a2198556e6c7e1a253f01ec`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/94c5426912ab9ac5c4b681ceb76ca5369c2167952a2198556e6c7e1a253f01ec) |
| Fedora / RHEL / openSUSE | [`liteminer-gui-0.9.1-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/liteminer-gui-0.9.1-1.x86_64.rpm) | 32.8 MB | <sub>`aec5d6d6f799e74bb80752acb9b448d96d25ccc7809d47fc8408e080887035d3`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/aec5d6d6f799e74bb80752acb9b448d96d25ccc7809d47fc8408e080887035d3) |
| Flatpak (any distribution) | [`LiteMiner-0.9.1.flatpak`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-0.9.1.flatpak) | 61.6 MB | <sub>`21900748b54a7251d0db902aa0f539c10f1d71aa2a9b15bd4c979d4b58f49d7e`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/21900748b54a7251d0db902aa0f539c10f1d71aa2a9b15bd4c979d4b58f49d7e) |

> [!IMPORTANT]
> Antivirus programs flag almost every miner as a "potentially unwanted program" or a "coin miner". This is a category, not a specific threat, which is why the VirusTotal reports are linked openly above. Download LiteMiner only from this page and compare the checksum. If Windows Defender removes the file, add the LiteMiner folder to its exclusions. Windows 11 Smart App Control, if it is on, blocks programs without a publisher signature, LiteMiner included, and offers no "run anyway" button; LiteMiner then runs only with Smart App Control switched off (Windows Security → App & browser control).

## Coins, algorithms and dev fee

| Coin | Algorithm | NVIDIA (CUDA) | AMD / Intel (OpenCL) | Devfee |
|---|---|---|---|---:|
| [Pearl (PRL)](https://pool.kryptex.com/prl) | Pearl (int8 MatMul PoW), `-a pearl` | Pascal (GTX 10) and newer | yes (not benchmarked yet) | 2% |
| [Quantus (QTC)](https://pool.kryptex.com/qtc) | QPoW (Poseidon2), `-a quantus` | Maxwell (GTX 900) and newer | yes | 2% |

We add a coin when you ask for it or when it becomes worth mining. When there is nothing new worth adding, we do not pad the list; instead, we make the existing algorithms faster on your GPU.

## Supported pools

LiteMiner works with any pool that supports the coin's Stratum protocol, over TLS (`stratum+ssl://`, with certificate verification) or plain TCP (`stratum+tcp://`). The pools below are built into the app: it picks the server with the lowest latency, keeps another region as an automatic backup and checks that your login has the right format for the pool.

| Pool | PRL | QTC | Login | Servers |
|---|---|---|---|---:|
| **[Kryptex](https://pool.kryptex.com/prl)**<br><sub>[sign up](https://www.kryptex.com/register?ref=b629c482)</sub> | `stratum+ssl://prl.kryptex.network:8048`<br><sub>TLS, TCP 7048</sub> | `stratum+ssl://qtc.kryptex.network:8049`<br><sub>TLS, TCP 7049</sub> | Kryptex account or wallet | 8 |
| **[PearlFortune](https://pearlfortune.org/)** | `stratum+ssl://global.pearlfortune.org:443`<br><sub>TLS, pinned certificate</sub> | - | wallet address | 1 |
| **[LuckyPool](https://pearl.luckypool.io/)** | `stratum+ssl://pearl-eu1.luckypool.io:3360`<br><sub>TLS, pinned certificate</sub> | `stratum+ssl://eu.lproute.com:5660`<br><sub>TLS, pinned certificate</sub> | wallet address | 19 |
| **[F2Pool](https://www.f2pool.com/coin/pearl)**<br><sub>[sign up](https://www.f2pool.com/user/signup)</sub> | `stratum+tcp://pearl.f2pool.com:5500`<br><sub>TCP only</sub> | `stratum+tcp://qtc.f2pool.com:4500`<br><sub>TCP only</sub> | pool account name | 1 |
| **[HeroMiners](https://pearl.herominers.com/)** | `stratum+ssl://de.pearl.herominers.com:1200`<br><sub>TLS</sub> | `stratum+ssl://de.quantus.herominers.com:1155`<br><sub>TLS</sub> | wallet address | 15 |
| **[2Miners](https://2miners.com/prl-mining-pool)** | `stratum+ssl://prl.2miners.com:11818`<br><sub>TLS, TCP 1818</sub> | `stratum+ssl://qtc.2miners.com:13636`<br><sub>TLS, TCP 3636</sub> | wallet address | 3 |

The terminal miner offers the same in its configuration file (`LiteMiner --init` writes an example):

```json
{
  "pool_host": "prl.kryptex.network", "pool_port": 8048, "tls": true, "tcp_port": 7048, "tcp_fallback": true,
  "wallet": "YOUR_WALLET", "worker": "rig1", "password": "x",
  "backup_pools": [
    {"pool_host": "prl-eu.kryptex.network", "pool_port": 8048},
    {"pool_host": "de.pearl.herominers.com", "pool_port": 1200, "wallet": "YOUR_PRL_ADDRESS"}
  ],
  "proxy": "socks5://127.0.0.1:9050"
}
```

`backup_pools` holds up to eight pools; the miner returns to the main pool by itself once it works again. `tcp_fallback` uses the unencrypted port only when TLS cannot connect at all. `proxy` routes the pool connection through SOCKS5 (the login and password go in `LITEMINER_PROXY_USERNAME` and `LITEMINER_PROXY_PASSWORD`), and `doh_url` resolves the pool address over DNS over HTTPS.

## CLI reference

**In the desktop app, all of this is set up with checkboxes, so you can skip this section.** For the terminal, here is every option of the miner, taken from the program itself for this release:

| Option | Description |
|---|---|
| `-V`, `--version` | show the version and build, then exit |
| `-a`, `--algorithm` `ALGORITHM` | pearl (default), quantus / qpow / qtc |
| `--config` `CONFIG` | JSON configuration (default miner.json for Pearl, quantus.json for Quantus) |
| `-o`, `--pool` `POOL` | pool address, including port (stratum+ssl://host:port or stratum+tcp://host:port) |
| `-u`, `--wallet` `WALLET` | wallet address or pool account |
| `-w`, `--worker` `WORKER` | worker name (default rig1) |
| `-p`, `--password` `PASSWORD` | pool password (default x) |
| `--devices` `DEVICES` | all (default: CUDA/Metal GPUs plus non-NVIDIA OpenCL GPUs), or comma-separated indices / opencl:N; one isolated worker per GPU |
| `--list-devices` | list the GPUs and the coins each can mine, then exit (--log-format json: JSON) |
| `-B`, `--benchmark` | benchmark: on your own pool and wallet when they are set, otherwise online with automatic offline fallback |
| `--benchmark-seconds` `BENCHMARK_SECONDS` | benchmark duration after GPU preparation (default 900 seconds; 0 runs until stopped) |
| `--worker-per-gpu` | with several GPUs: a separate worker on the pool for each one, named <worker>_gpuN; by default all GPUs mine under one worker name |
| `--stop-file` `PATH` | stop cleanly (each GPU finishes its current work) as soon as this file exists |
| `--no-autotune` | keep configured full geometry; load/VRAM adaptation remains enabled |
| `--autotune` | Pearl full speed: measure geometries at startup (up to 4 min without mining) instead of the built-in per-architecture settings; a saved result is used on later starts |
| `--background` | automatic mode: full speed on a free GPU, gives way to games and other GPU programs and pauses while they need the whole card |
| `--idle-only` | full speed only while nobody uses the computer (no keyboard/mouse input for --idle-seconds); paused otherwise, the pool stays connected; on Windows also gives way to other GPU programs like the automatic mode |
| `--idle-seconds` `IDLE_SECONDS` | seconds without keyboard/mouse input before mining starts (10..86400, default 120); selects --idle-only |
| `--no-load-pause` | keep mining at the lowest level instead of pausing while other programs load the GPU heavily; selects --background unless --idle-only is given |
| `--mine-on-battery` | keep mining while the computer runs on battery (default: paused until it is on mains power again; on battery the hash rate is usually much lower) |
| `--allow-sleep` | let the computer go to sleep by its idle timer while mining (default: it stays awake while a GPU mines; the display may still turn off) |
| `--oc` `{off,eco,profit,boost}` | GPU clocks and power limit: off (default) leaves them alone; eco finds the best hash rate per watt (lower core voltage, power limit and the clocks the coin does not need); profit measures settings from the working clock down and runs the one that earns the most after electricity (--power-price; checked every 6 hours by the prices of the last 6 hours, a change only for 3% more; paused while every setting loses money); boost finds the highest hash rate (a higher core clock while it pays and the results stay correct). The power limit and the voltage never go above the factory values. NVIDIA only for now; needs administrator rights (Windows asks once per session) or root. The original settings return on pause, slowdown and exit |
| `--oc-replace` | with --oc eco, profit or boost: start from the factory settings on GPUs whose clocks or power limit another program (MSI Afterburner, HiveOS OC) or the user changed; without it those settings are the starting point. Either way they return when mining stops |
| `--oc-search-while-drawing` | with --oc: search the settings even while another program draws on the GPU (a monitor, a remote desktop); by default the search waits for that to end, as the drawing makes its measurements wrong |
| `--power-price` `PRICE` | with --oc profit: the electricity price per kWh (in --power-currency); without it profit mode runs the settings with the most hash rate per watt, as eco |
| `--power-currency` `CODE` | the currency of --power-price (default USD; others by public daily exchange rates) |
| `--fan-target` `C` | keep each GPU near this temperature while it mines (50..85 C) by setting its fan speed: hotter - faster at once, cooler - slower after a while, no change near the target. Off by default (the driver or another program sets the fans). NVIDIA only for now; administrator rights (Windows asks once per session) or root. The fans return to their earlier control when the GPU stops mining; a program that sets the fans itself (MSI Afterburner) turns it off |
| `--fan-min` `PERCENT` | with --fan-target: the lowest fan speed in percent (default 0: the lowest the driver allows) |
| `--oc-reset` | forget the settings --oc found and its failure records on every GPU, after showing them and asking; the next --oc run searches again. The GPU settings themselves do not change. Stop mining first; on Linux run it as root, as --oc |
| `--api-port` `API_PORT` | local read-only JSON API port (default 4280, automatic if busy) |
| `--api-endpoint-file` `PATH` | write the bound local API port and session ID to this file |
| `--api-bind` `API_BIND` | API listen address: 127.0.0.1 (default), ::1 or localhost only |
| `--no-api` | disable the local read-only JSON API (the GUI needs it) |
| `--thermal` `{auto,custom,off}` | thermal protection: auto (default: the chip slows down above 85 C, pauses at 90 C and resumes below 80 C on every GPU; memory follows the driver limit where the driver reports a memory temperature), custom (--thermal-soft/hard/resume; selected automatically when they are given) or off |
| `--thermal-gpu` `LABEL=SOFT:HARD:RESUME` | own chip limits for one GPU, e.g. gpu1=80:88:75 (repeat per GPU; not with --thermal off) |
| `--thermal-soft` `THERMAL_SOFT` | custom chip soft temperature in C |
| `--thermal-hard` `THERMAL_HARD` | custom chip hard temperature in C |
| `--thermal-resume` `THERMAL_RESUME` | custom chip resume temperature in C |
| `--thermal-memory-soft` `THERMAL_MEMORY_SOFT` | custom memory soft temperature in C |
| `--thermal-memory-hard` `THERMAL_MEMORY_HARD` | custom memory hard temperature in C |
| `--thermal-memory-resume` `THERMAL_MEMORY_RESUME` | custom memory resume temperature in C |
| `-v`, `--verbose` | show additional operational diagnostics |
| `--no-color` | plain console output without colors |
| `--log-file` `LOG_FILE` | log file (default logs/liteminer.log in the user runtime directory; rotated at 10 MB, 3 kept) |
| `--no-log-file` | do not write a log file |
| `--log-format` `{text,json}` | console output: text (default) or one JSON record per line (for scripts) |
| `--no-update-check` | do not look for a new version (default: every 3-4 hours the public release page is read; only the program name and version are sent) |
| `--gui` | open the desktop program (on Windows also `LiteMiner-GUI.exe`) |
| `--init` | write the example configurations `miner.example.json` and `quantus.example.json` into the current folder |
| `--runtime-info` | print the folder where the unpacked program files live |
| `--verify-package` | check every program file against its built-in checksums |

Common recipes:

```bash
LiteMiner --list-devices                                # what LiteMiner sees and which coins each GPU can mine
LiteMiner -a quantus ... --devices 0,2                  # mine on GPUs 0 and 2 only (one worker each)
LiteMiner -a pearl ... --background                     # automatic mode: give way to games and other GPU programs
LiteMiner -a pearl ... --idle-only --idle-seconds 300   # mine only after 5 minutes without keyboard or mouse input
LiteMiner -a quantus ... --thermal-gpu gpu1=78:86:72    # custom temperature limits for one card
LiteMiner -B -a pearl --benchmark-seconds 300           # 5-minute benchmark, no wallet needed
```

## Stats and logs

**Console.** Every 30 seconds the miner prints a table with the speed, temperature, fan, power, efficiency, accepted and rejected shares and state of each GPU; in between, one line per event (new job, share, reconnection, temperature protection). With `--log-format json`, the console prints one JSON record per line instead, ready for `jq` or a log collector.

**Log file.** `logs/liteminer.log` in the per-user runtime directory. It is rotated at 10 MB, and three files are kept. `--log-file` moves it, `--no-log-file` turns it off.
With parallel runs in the same directory, each instance gets its own default log (`liteminer.log`, `liteminer-2.log`, and so on).

**Local API.** A small read-only JSON API on `127.0.0.1:4280`. The desktop app uses it, and so can your scripts and dashboards:

In the CLI, when the default port is busy, a free port is selected and the actual URL is logged. Use `--api-port` to pin a port.

| Endpoint | Returns |
|---|---|
| `GET /api/v1/summary` | rig totals: version, algorithm, uptime, health, total speed and its unit, shares (accepted, rejected, pending), maximum temperature, power, energy, pools |
| `GET /api/v1/devices` | the same for each GPU: name, state, speed, shares, temperature, fan, power, pool |
| `GET /api/v1/health` | `ok`, `starting`, `degraded` or `down` (HTTP 503 when down), for watchdogs |
| `GET /api/v1/history` | the last hour of each GPU in 5-second steps: speed, temperature, power |

```bash
curl -s http://127.0.0.1:4280/api/v1/summary
```

```json
{"api_version":1,"product":"LiteMiner","version":"0.9.1","algorithm":"quantus","uptime_seconds":180.4,
 "health":"ok","devices":1,"device_states":{"mining":1},"rate":518.6,"unit":"MH/s","rate_window_seconds":60,
 "shares":{"accepted":2,"rejected":0,"submitted":2,"lost_unacknowledged":0,"discarded_stale":0,"verification_rejected":0,"pending":0},
 "max_temperature_c":64,"power_w":196.0,"pools":["qtc.kryptex.network:8049"]}
```

The API listens only on the loopback interface (`--api-bind` accepts `127.0.0.1`, `::1` or `localhost`), checks the `Host` header to block DNS rebinding and never returns a wallet, a password or any configuration value. By design, it has **no control endpoints**: nothing on the network can stop, reconfigure or redirect your miner. To stop it from a script, use `--stop-file PATH` (once the file exists, each GPU finishes its current work and the miner exits) or send Ctrl+C / SIGINT.

**HiveOS** receives the hashrate of each GPU (matched by PCI bus) through the standard custom miner statistics; temperatures and fans come from Hive itself.

## GPUs and hashrate

Real results of LiteMiner 0.9.1 and its recent builds on 70 GPU models. A `?` means we have not measured that combination yet, not that it does not work.

#### GeForce and TITAN

| GPU | PRL, TH/s | QTC, MH/s | Last test |
|---|---:|---:|---|
| RTX 5090 | 407.7 | 1620.6 | 2026-11 |
| RTX 5090 Laptop | 156.3 | 545.1 | 2026-11 |
| RTX 5080 | 260.8 | 1044.7 | 2026-11 |
| RTX 5070 | 150.3 | 636.6 | 2026-11 |
| RTX 5070 Ti | 223.7 | 893.7 | 2026-11 |
| RTX 5060 | 91.2 | 374.1 | 2026-11 |
| RTX 5060 Ti | 109.4 | 448.3 | 2026-11 |
| RTX 4090 | 363.7 | 1476.4 | 2026-12 |
| RTX 4080 | 229.8 | 904.9 | 2026-11 |
| RTX 4080 SUPER | 235.4 | 930.8 | 2026-11 |
| RTX 4070 | 139.8 | 551.3 | 2026-11 |
| RTX 4070 SUPER | 139.1 | 485.6 | 2026-11 |
| RTX 4070 Ti SUPER | 186.2 | 730.0 | 2026-11 |
| RTX 4060 | 70.3 | 283.6 | 2026-11 |
| RTX 4060 Laptop | 55.5 | 154.7 | 2026-11 |
| RTX 4060 Ti | 104.1 | 403.2 | 2026-11 |
| RTX 3090 | 164.2 | 687.5 | 2026-12 |
| RTX 3090 Ti | 163.8 | 660.5 | 2026-11 |
| RTX 3080 | 131.3 | 538.6 | 2026-11 |
| RTX 3080 Ti | 153.6 | 628.0 | 2026-11 |
| RTX 3070 | 88.2 | 353.6 | 2026-11 |
| RTX 3070 Ti | 103.9 | 415.1 | 2026-11 |
| RTX 3060 | 58.3 | 242.9 | 2026-12 |
| RTX 3060 Laptop | 57.8 | 206.4 | 2026-11 |
| RTX 3060 Ti | 77.3 | 315.5 | 2026-11 |
| RTX 3050 | 39.8 | 164.8 | 2026-11 |
| RTX 3050 Laptop | 32.3 | 100.2 | 2026-11 |
| RTX 2080 | 90.0 | 394.1 | 2026-11 |
| RTX 2080 Ti | 103.8 | 443.1 | 2026-11 |
| RTX 2070 | 63.8 | 272.5 | 2026-11 |
| RTX 2070 SUPER | 62.8 | 289.9 | 2026-11 |
| RTX 2060 | 52.0 | 240.7 | 2026-11 |
| RTX 2060 SUPER | 58.0 | 248.1 | 2026-11 |
| GTX 1660 | 2.75 | 50.3 | 2026-11 |
| GTX 1660 SUPER | 9.37 | 172.2 | 2026-11 |
| GTX 1660 Ti | 9.41 | 188.7 | 2026-11 |
| GTX 1650 | 3.83 | 81.1 | 2026-11 |
| GTX 1080 | 8.70 | 90.5 | 2026-11 |
| GTX 1080 Ti | 14.3 | 127.3 | 2026-11 |
| GTX 1070 | 7.83 | 67.8 | 2026-11 |
| GTX 1070 Ti | 10.1 | 86.1 | 2026-11 |
| GTX 1060 | 5.59 | 48.9 | 2026-11 |
| GTX TITAN X | ? | 36.0 | 2026-10 |
| TITAN RTX | 101.6 | 464.8 | 2026-11 |
| TITAN V | 37.3 | 423.1 | 2026-11 |
| TITAN Xp | 8.30 | 67.1 | 2026-10 |

#### Mining cards (CMP, P104)

| GPU | PRL, TH/s | QTC, MH/s | Last test |
|---|---:|---:|---|
| CMP 90HX | 65.4 | 345.5 | 2026-12 |
| CMP 70HX | 55.2 | 211.8 | 2026-11 |
| CMP 50HX | 43.9 | 371.5 | 2026-11 |
| CMP 40HX | 55.2 | 250.8 | 2026-11 |
| CMP 30HX | 1.16 | 159.0 | 2026-11 |
| P104-100 | 6.17 | 50.2 | 2026-11 |

#### Workstation and data center

| GPU | PRL, TH/s | QTC, MH/s | Last test |
|---|---:|---:|---|
| A10 | 92.8 | 396.6 | 2026-11 |
| A100 PCIe | 194.7 | 404.8 | 2026-10 |
| A100 SXM4 | 237.8 | 602.0 | 2026-12 |
| Quadro P4000 | 6.12 | 47.5 | 2026-11 |
| RTX A2000 | 31.9 | 146.7 | 2026-10 |
| RTX A4000 | 80.1 | 313.7 | 2026-11 |
| RTX A5000 | 101.7 | 421.4 | 2026-11 |
| RTX A6000 | 143.7 | 594.5 | 2026-11 |
| Tesla P40 | 11.6 | 118.2 | 2026-11 |
| Tesla P100 | ? | 88.8 | 2026-11 |
| Tesla T4 | 35.2 | 170.2 | 2026-11 |
| Tesla V100 | 41.2 | 486.3 | 2026-11 |
| Tesla V100 SXM2 16 GB | 30.6 | 347.1 | 2026-11 |

#### AMD Radeon

| GPU | PRL, TH/s | QTC, MH/s | Last test |
|---|---:|---:|---|
| RX 9070 XT | 137.7 | 293.2 | 2026-11 |
| RX 9060 XT | 70.7 | 160.3 | 2026-11 |
| RX 7900 XT | 48.0 | 334.3 | 2026-11 |
| RX 7900 XTX | 59.6 | 396.4 | 2026-11 |
| RX 7800 XT | 31.8 | 235.2 | 2026-11 |

Your card is missing, or slower than shown here? Run `LiteMiner -B` (15 minutes by default) and send the result to [lmsupp@proton.me](mailto:lmsupp@proton.me).

## Where LiteMiner keeps its files

| What | Windows | Linux |
|---|---|---|
| Desktop app settings | `%LOCALAPPDATA%\LiteMiner\data` | `~/.local/share/liteminer` |
| Terminal miner configuration | `miner.json` and `quantus.json` in the current folder | the same; for the packages, `~/.local/share/liteminer` |
| Logs | `%LOCALAPPDATA%\LiteMiner\runtime\logs\liteminer.log` | `~/.cache/LiteMiner/runtime/logs/liteminer.log` |

The program is portable: each EXE contains everything it needs and checks its own files at every start. A new version unpacked into another folder keeps your settings, and old unpacked versions are removed automatically.

## Troubleshooting

<details>
<summary><b>"No GPU found that LiteMiner can use"</b></summary>

Install the latest driver from [NVIDIA](https://www.nvidia.com/Download/index.aspx) or [AMD](https://www.amd.com/en/support). On NVIDIA, Pearl needs Pascal (GTX 10) or newer and Quantus needs Maxwell (GTX 900) or newer. `LiteMiner --list-devices` shows which GPUs the miner sees and which coins each of them can mine.
</details>

<details>
<summary><b>The antivirus deleted LiteMiner</b></summary>

Most antivirus programs flag miners by category, not because of a specific threat. Compare the file with `SHA256SUMS.txt` and the VirusTotal report in [Downloads and checksums](#downloads-and-checksums), then add the LiteMiner folder to the exclusions. LiteMiner first tries to unpack its program files into `.liteminer-runtime-v2` under `%TEMP%`, then beside the EXE, then under `%LOCALAPPDATA%`. If it still does not start, the error message names the folders it tried: add them to the exclusions too, or allow them in AppLocker.
</details>

<details>
<summary><b>"Another LiteMiner is already mining on this GPU" (exit code 8)</b></summary>

Only one copy of LiteMiner can use a GPU at a time. Close the other copy (or the desktop app, which runs its own miner), or give each copy its own GPUs with `--devices`.
</details>

<details>
<summary><b>TLS errors on a minimal Linux system or in a container</b></summary>

Install `ca-certificates`: LiteMiner verifies pool certificates against the system store and does not mine over an unverified connection.
</details>

<details>
<summary><b>Mining does not start in HiveOS</b></summary>

Open the console with `miner` or read `/var/log/miner/custom/liteminer.log`; the arguments built from the flight sheet are in `/hive/miners/custom/liteminer/liteminer.args`. Common causes: the Pool URL belongs to another coin (LiteMiner takes the coin from a known pool address); the pool refuses the login (check the wallet or the `krx...` login; an e-mail login needs `%WAL%/%WORKER_NAME%`); the rig runs out of memory (each GPU needs about 200 MB for Pearl and 300 MB for Quantus); a broken copy after a failed download (`/hive/miners/custom/custom-get <Installation URL> -f`); an old HiveOS image (`hive-replace -s -y`). The pool shows its statistics 15-20 minutes after the start; the Hive dashboard and the `miner` console show the hashrate first. "Its mining kernel failed the startup check": reset the overclocking profile (one tuned for another algorithm often computes wrong results here). A slow card can go 30 minutes or more without a share (Pearl on a GTX 10 / P104-100): do not set the watchdog's "no shares" restart shorter than that. A hot card slows down from 85 C and pauses at 90 C, so the dashboard shows less or 0: let Hive's autofan cool it, or add `--thermal off` to Extra config when Hive's fan control and critical temperature already guard the rig.
</details>

<details>
<summary><b>Games stutter while mining</b></summary>

Choose the *Automatic* mode in the app (`--background` in the terminal): it gives way to games and pauses while they need the whole card. The *Only when the computer is idle* mode (`--idle-only`) mines only while you are away.
</details>

## Support

Questions, bug reports and benchmark results: [lmsupp@proton.me](mailto:lmsupp@proton.me).

Or message us: Telegram [@liteminergpu](https://t.me/liteminergpu) · Discord [liteminer.support](https://discord.com/users/1572214196995624980)

Before you write, run `LiteMiner --list-devices` and attach its output together with `logs/liteminer.log`.

## License

LiteMiner is free to download and use, with the 2% dev fee listed above. The source code is not published.

Mining uses electricity: keep an eye on temperatures, your power bill and the laws of your country. LiteMiner is provided as is, without any warranty. Decompiling, modifying or otherwise tampering with the program, except for the third-party libraries it includes, is strictly prohibited. Redistributing LiteMiner as part of software that may harm computers ("viruses"), or in any other case that breaks the laws of your country, is prohibited. Using LiteMiner on computers whose owners have not allowed you to install and/or use a cryptocurrency miner is prohibited.
