<p align="center"><a href="README.md">English</a> · <b>简体中文</b> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.vi.md">Tiếng Việt</a></p>

<p align="center"><img src="assets/banner.png" width="880" alt="LiteMiner. Light, yet fast."></p>

<p align="center"><b>用 NVIDIA 和 AMD 显卡挖 Pearl、Quantus 等币种，用处理器挖 Monero 的简单方法。</b></p>

<p align="center">
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/liteminergpu/liteminer?label=release&color=6b5bff"></a>
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Downloads" src="https://img.shields.io/github/downloads/liteminergpu/liteminer/total?label=downloads&logo=github"></a>
<a href="https://hub.docker.com/r/liteminer/liteminer"><img alt="Docker pulls" src="https://img.shields.io/docker/pulls/liteminer/liteminer?logo=docker&logoColor=white"></a>
<a href="#快速开始"><img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20HiveOS-0a7bbb"></a>
<a href="#显卡与算力"><img alt="GPUs" src="https://img.shields.io/badge/GPU-NVIDIA%20%7C%20AMD-76b900?logo=nvidia&logoColor=white"></a>
<a href="#币种算法与开发者费用"><img alt="Coins" src="https://img.shields.io/badge/coins-PRL%20%7C%20QTC%20%7C%20Z0%20%7C%20qhash%20%7C%20NOID%20%7C%20TRAI%20%7C%20XMR-e8a33d"></a>
<a href="#币种算法与开发者费用"><img alt="Dev fee" src="https://img.shields.io/badge/dev%20fee-2%25-555555"></a>
<a href="https://www.virustotal.com/gui/file/51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f"><img alt="VirusTotal" src="https://img.shields.io/badge/VirusTotal-report-394eff?logo=virustotal&logoColor=white"></a>
<a href="#技术支持"><img alt="Support" src="https://img.shields.io/badge/support-lmsupp%40proton.me-6d4aff?logo=protonmail&logoColor=white"></a>
<a href="https://t.me/liteminergpu"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-%40liteminergpu-26A5E4?logo=telegram&logoColor=white"></a>
<a href="https://discord.com/users/1572214196995624980"><img alt="Discord" src="https://img.shields.io/badge/Discord-liteminer.support-5865F2?logo=discord&logoColor=white"></a>
<a href="#许可证"><img alt="License" src="https://img.shields.io/badge/license-freeware%2C%20closed%20source-lightgrey"></a>
</p>

LiteMiner 就是你一直想要的挖矿软件：针对每种显卡架构调校的最新算法，好用的图形界面（GUI）或终端（CLI），自动选择币种，备用矿池，实用的提示，以及易读的日志。它可以在矿机上全速运行，也可以在日常使用的电脑上安静地在后台运行，为游戏和其他程序让出显卡。支持 Windows、Linux 和 HiveOS。

## 目录

- [截图](#截图)
- [亮点](#亮点)
- [快速开始](#快速开始): [Windows](#windows) · [Linux](#linux) · [HiveOS](#hiveos) · [Docker 与 GPU 租用](#docker-与-gpu-租用vastaicloreairunpod-等-gpu-云)
- [下载与校验和](#下载与校验和)
- [币种、算法与开发者费用](#币种算法与开发者费用)
- [支持的矿池](#支持的矿池)
- [CLI 参数](#cli-参数)
- [统计与日志](#统计与日志)
- [显卡与算力](#显卡与算力)
- [LiteMiner 的文件位置](#liteminer-的文件位置)
- [故障排除](#故障排除)
- [技术支持](#技术支持)
- [许可证](#许可证)

## 截图

<p align="center"><img src="assets/gui-dashboard-zh.png" width="880" alt="图形界面（GUI）"><br><sub>图形界面（GUI）</sub></p>

<p align="center"><img src="assets/cli-rig.png" width="880" alt="终端矿工（CLI）"><br><sub>终端矿工（CLI）</sub></p>

<details>
<summary><b>更多截图：设置助手和设置</b></summary>
<br>
<p align="center"><img src="assets/gui-wizard-zh.png" width="49%" alt="设置助手"> <img src="assets/gui-settings-zh.png" width="49%" alt="设置：显卡的币种"></p>
<p align="center"><img src="assets/gui-processor-zh.png" width="49%" alt="设置：处理器的币种"> <img src="assets/gui-cards-zh.png" width="49%" alt="设置：显卡的频率和功耗"></p>
</details>

## 亮点

**1. 点几下就能开始挖矿，无需钻研文档。** 解压压缩包，运行 `LiteMiner-GUI`，回答几个简单的问题。设置助手会解释什么是钱包和矿池，选择最近的矿池服务器，检查你的地址并开始挖矿，即使你以前从未接触过加密货币。应用提供 11 种语言。更喜欢终端？同一个矿工在终端中一条命令即可启动。

**2. 速度快，数据真实。** 每种显卡架构都有内置的专属设置，挖 Pearl 时矿工还能针对你的显卡进一步微调。每次改动之后，我们都会在自有和租用的显卡上重新测速。[算力表](#显卡与算力)列出了 LiteMiner 在每块测试过的显卡上的实际成绩：只有真实测量，没有估算，也不往高处取整。

**3. 你一直缺少的功能。** 挖当前收益更高的币种，当其他币种更赚钱时自动切换。当你启动游戏或以其他方式使用 GPU 时，矿工会自动察觉并降低负载，绝不打扰你。使用电池时暂停，仅在挖矿时阻止电脑睡眠，防止显卡过热，在矿池和网络故障后自行恢复，还有更多。每项功能只需点一下即可设置。

还有一些你永远不必操心的事：

- **替你完成显卡调校。** 选好目标，LiteMiner 会自动为你的显卡找到合适的设置：
  - **利润（应用中叫“最大利润”）：扣除电费后赚得最多。** *增强*不看电价，*节能*不看币价，*利润*两者都算。听起来有些奇怪，但*节能*并不总是最赚钱的模式：想在扣除电费后赚得更多，往往需要牺牲一点能效，因为多出来的算力带来的收入高于多用的电费。LiteMiner 会在多种设置下实测你这张显卡的算力和功耗，然后使用收益最高的那一种。它每 6 小时重新查看价格，如果另一种设置现在赚得更多，就自动切换过去。当挖矿的花费高于收入时，它会暂停，等重新有利可图时再继续。你只需填写自己的电价。很少有挖矿软件提供这样的模式。
  - **增强（“最高算力”）：在出厂功耗上限之内，** 让显卡跑出最高算力。
  - **节能（“安静节能”）：每瓦算力最高。** 显卡更凉、更安静。
  - **无论哪种模式，** 设置都以小步调整并检查结果，一旦出现问题迹象就退回一步。功耗上限和电压绝不会超过出厂值，挖矿暂停或停止时会立即恢复你自己的设置。在你选择模式之前，显卡设置保持不变，你用自己的工具设置的降压或功耗上限也照常有效。目前支持 NVIDIA 显卡。
- **三种挖矿模式：** *最高速度*；*自动*：GPU 空闲时全速运行，你需要时让出 GPU；*仅在电脑空闲时*。
- **每块 GPU 一个进程。** 某块显卡出错或驱动卡死时，只重启这块卡，而不是整台矿机。
- **每张显卡挖合适的币种。** 电脑里有不同的显卡时，桌面应用可以同时挖两个币种，把每个币种交给用它收益更高的显卡。
- **处理器也能挖矿：** Monero、QRL、Tari 和[其他币种](#币种算法与开发者费用)，可与显卡同时进行，也可单独进行。在*自动*模式下，你使用电脑时它会减少线程。
- **稳定可靠的矿池连接：** 带证书验证的 TLS、自动选择最近的服务器、最多八个备用矿池、TLS 被屏蔽时使用普通 TCP、SOCKS5 代理和 DNS over HTTPS。
- **只读的本地 API**，供监控面板和脚本使用，并可按需输出 JSON 日志。
- **每个份额在提交前都经过 CPU 校验**，GPU 计算出错也不会变成被拒绝的份额。

## 快速开始

### Windows

1. [下载最新版本](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip)（`LiteMiner-1.0.1-windows-x64-portable.zip`）。
2. 将压缩包解压到任意文件夹。
3. 运行 **`LiteMiner-GUI.exe`**，接下来设置助手会一步步引导你。

或者只下载 [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-GUI.exe)：同一个桌面应用的单文件版本，无需解压即可运行。

更喜欢终端？在 `start_LiteMiner_pearl.bat` 或 `start_LiteMiner_quantus.bat` 的开头填入你的钱包（如果使用其他矿池，也填入矿池）并运行它。这两个文件以*增强*模式启动，Windows 会请求管理员权限；在文件开头改为 `OC=off`，显卡设置就保持不变。你也可以直接启动矿工：

```bat
LiteMiner.exe -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
LiteMiner.exe -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1 --background
```

或者用一条 PowerShell 命令完成下载、解压和启动：

```powershell
irm https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip -OutFile LiteMiner.zip; Expand-Archive LiteMiner.zip .; .\LiteMiner-1.0.1-windows-x64\LiteMiner-GUI.exe
```

系统要求：Windows 10 或 11（x64）以及最新的显卡驱动。图形界面程序需要 Windows 10 1809 或更高版本；终端矿工（`LiteMiner.exe` 和 `.bat` 文件）可在任何 Windows 10 x64 上运行。

> [!TIP]
> 还没有钱包？免费的 [Kryptex 账户](https://www.kryptex.com/register?ref=b629c482)可用于 Pearl、Quantus、Monero 和 Tari：把它的用户名（`krxXXXXXX`）当作钱包填入，Kryptex 会按你的选择以 BTC 或 USDT 支付收益。

### Linux

最快的方法：一条命令完成下载、解压并开始挖矿。把 `YOUR_WALLET` 换成你的钱包（如果使用其他矿池，也替换矿池）：

Pearl:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-1.0.1-linux-x64 && ./LiteMiner -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
```

Quantus:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-1.0.1-linux-x64 && ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1
```

同一文件夹中还有图形界面程序：`./LiteMiner-GUI`。

适用于不同发行版的软件包：

```bash
# Debian, Ubuntu, Linux Mint, Pop!_OS
wget https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer_1.0.1_amd64.deb https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-gui_1.0.1_amd64.deb
sudo apt install ./liteminer_1.0.1_amd64.deb ./liteminer-gui_1.0.1_amd64.deb
```

```bash
# Fedora, RHEL, AlmaLinux, Rocky Linux (openSUSE: sudo zypper install ...)
sudo dnf install https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1-1.x86_64.rpm https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-gui-1.0.1-1.x86_64.rpm
```

```bash
# Flatpak
wget https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1.flatpak
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install --user ./LiteMiner-1.0.1.flatpak
flatpak run org.liteminer.LiteMiner
```

`liteminer` 软件包包含面向服务器和矿机的终端矿工，`liteminer-gui` 另外提供图形界面程序。要以服务方式运行矿工，请执行 `sudo systemctl enable --now liteminer@YOUR_USER`；服务读取 `~/.local/share/liteminer/miner.json`。详见 `man liteminer`。

系统要求：x86-64；终端矿工需要 glibc 2.28 或更新版本（Ubuntu 20.04、Debian 10、RHEL 8 及更新版本），图形界面程序需要 2.34 或更新版本（Ubuntu 22.04、Debian 12、Fedora 35、RHEL 9 及更新版本）；X11 或 Wayland。NVIDIA 需要官方专有驱动（无需 CUDA Toolkit），AMD 需要 OpenCL 驱动，例如 ROCm。精简系统和容器还需要安装 `ca-certificates` 软件包才能连接 TLS 矿池。

### HiveOS

要快速配置，请从 HiveOS 压缩包中的 README.md 导入 PRL 或 QTC 飞行表，然后选择你的钱包。

在 HiveOS 中，Pearl 的币种是 **PRL**，Quantus 是 **QUAN**：那里的 QTC 代号属于另一种币（QubitCoin）。

创建飞行表（Flight Sheet）：**Coin** 选你的币种，**Wallet** 选你的钱包，**Pool** 选 *Configure in miner*，**Miner** 选 *Custom*。然后点击 **Setup Miner Config** 并填写：

| 字段 | 值 |
|---|---|
| Miner name | `liteminer` (根据 URL 自动填写) |
| Installation URL | `https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1.tar.gz` |
| Hash algorithm | `pearlhash`, `quantus`, `z0`, `qubitcoin`, `parano1d` 或 `tenrai` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` 或 `%WAL%/%WORKER_NAME%` |
| Pool URL | `stratum+ssl://prl.kryptex.network:8048` (Pearl) 或 `stratum+ssl://qtc.kryptex.network:8049` (Quantus) |
| Pass | `x` |
| Extra config arguments | 可选，例如 `--devices 0,2` 或 `--thermal off` |

将飞行表应用到矿机。所有 GPU 使用同一个矿工名挖矿（在 Extra config arguments 中加入 `--worker-per-gpu` 后，每块 GPU 使用单独的矿工名 `<worker>_gpuN`），Hive 会显示每块 GPU 的算力，超频设置保留在你的 Hive 超频配置中：除非你添加 `--oc` 或 `--fan-target`，否则 LiteMiner 不会改动它。日志：`/var/log/miner/custom/liteminer.log`；控制台：在 Hive 终端中运行 `miner`。只使用第一个 Pool URL；没有 `stratum+ssl://` 或 `stratum+tcp://` 的地址会自动判断是否使用 TLS。Extra config arguments 可以写成多行。

### Docker 与 GPU 租用（Vast.ai、Clore.ai、RunPod 等 GPU 云）

Docker 需要 Linux 主机（或安装了 Docker Desktop 和 WSL 2 的 Windows），并安装 NVIDIA 驱动和 [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)。容器仅支持 NVIDIA 显卡。

```bash
docker run -d --name liteminer --gpus all --restart unless-stopped -v liteminer-data:/data \
  liteminer/liteminer:1.0.1 -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
docker logs -f liteminer
```

除了参数，容器也接受环境变量 `LITEMINER_ALGORITHM`、`LITEMINER_POOL`、`LITEMINER_WALLET`、`LITEMINER_WORKER`、`LITEMINER_PASSWORD` 和 `LITEMINER_DEVICES`。请保留 `/data` 卷：其中保存日志和每块 GPU 的调优结果，重启后无需重新调优。`docker stop -t 60 liteminer` 会让每块 GPU 先完成当前工作。

在 GPU 云上，选择 `liteminer/liteminer:1.0.1` 镜像，并在模板的环境变量中设置 `LITEMINER_ALGORITHM`、`LITEMINER_POOL` 和 `LITEMINER_WALLET`。也可以使用任意带 CUDA 的 Ubuntu 镜像（例如 `nvidia/cuda:12.4.1-base-ubuntu22.04`），并把以下内容作为启动脚本（on-start script）：

```bash
apt-get update && apt-get install -y --no-install-recommends ca-certificates curl
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz -C /opt
cd /opt/LiteMiner-1.0.1-linux-x64 && nohup ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w cloud1 > /var/log/liteminer.log 2>&1 &
```

实例中的所有 GPU 都会挖矿。用 `tail -f /var/log/liteminer.log` 查看日志。租用的服务器通常设计为高温运行：如果温度由服务商控制，`--thermal off` 会把温度管理交给它。

## 下载与校验和

1.0.1 版本的所有文件都在[发布页面](https://github.com/liteminergpu/liteminer/releases/latest)上。要用 `SHA256SUMS.txt` 校验下载的文件，在 Windows 上运行 `certutil -hashfile 文件 SHA256`，在 Linux 上运行 `sha256sum -c --ignore-missing SHA256SUMS.txt`。

| 平台 | 文件 | 大小 | SHA-256 | 检测 |
|---|---|---:|---|---|
| Windows x64 (便携版) | [`LiteMiner-1.0.1-windows-x64-portable.zip`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip) | 137.8 MB | <sub>`51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f) |
| Windows x64 (仅桌面应用) | [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-GUI.exe) | 152.9 MB | <sub>`08e13b9411a4f7176e2d3798488618c0cf6590dfdd724eac0b5c833b7b31b76c`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/08e13b9411a4f7176e2d3798488618c0cf6590dfdd724eac0b5c833b7b31b76c) |
| Linux x64 | [`LiteMiner-1.0.1-linux-x64-portable.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz) | 133.6 MB | <sub>`5a5e1d974837d97f4a2a8904c2c54ac28622c2f941f73da5afc78e5bf9532f1c`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5a5e1d974837d97f4a2a8904c2c54ac28622c2f941f73da5afc78e5bf9532f1c) |
| HiveOS | [`liteminer-1.0.1.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1.tar.gz) | 41.6 MB | <sub>`183766b5482c8e4fcb7a4dea521beac703a6780691fe2ceaca8528c21a0977fe`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/183766b5482c8e4fcb7a4dea521beac703a6780691fe2ceaca8528c21a0977fe) |
| Docker（构建上下文） | [`LiteMiner-1.0.1-docker.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-docker.tar.gz) | 41.6 MB | <sub>`6508b79d13b743d5b9cc7554b4f88b661dc707e6db3716c0656e00792248e8f7`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/6508b79d13b743d5b9cc7554b4f88b661dc707e6db3716c0656e00792248e8f7) |
| Debian / Ubuntu (终端矿工) | [`liteminer_1.0.1_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer_1.0.1_amd64.deb) | 41.7 MB | <sub>`9f77905d856a70c3194ff069410c5b0273c582ca6b9b7d91bafc2216be77654f`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/9f77905d856a70c3194ff069410c5b0273c582ca6b9b7d91bafc2216be77654f) |
| Debian / Ubuntu (桌面应用) | [`liteminer-gui_1.0.1_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-gui_1.0.1_amd64.deb) | 50.5 MB | <sub>`5fe506a3491ba01dc5926d66e8d7455ea5f7767c2396d0c3a4d1fab726a62487`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5fe506a3491ba01dc5926d66e8d7455ea5f7767c2396d0c3a4d1fab726a62487) |
| Fedora / RHEL / openSUSE (终端矿工) | [`liteminer-1.0.1-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1-1.x86_64.rpm) | 34.8 MB | <sub>`5608e64c48a61bc4a480b51eaebe516e3bb2e1f76d933fe1ee97c53b13f16ef4`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5608e64c48a61bc4a480b51eaebe516e3bb2e1f76d933fe1ee97c53b13f16ef4) |
| Fedora / RHEL / openSUSE (桌面应用) | [`liteminer-gui-1.0.1-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-gui-1.0.1-1.x86_64.rpm) | 34.2 MB | <sub>`6b210e7279f8115c3db4d17d23868671545c23a6de4b3bb328d0735299b8adb4`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/6b210e7279f8115c3db4d17d23868671545c23a6de4b3bb328d0735299b8adb4) |
| Flatpak（任意发行版） | [`LiteMiner-1.0.1.flatpak`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1.flatpak) | 69.4 MB | <sub>`478b5eb5f711ffe644902546b6ff872d26d5aa6fe90802e41e0059aa6cbdc6c1`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/478b5eb5f711ffe644902546b6ff872d26d5aa6fe90802e41e0059aa6cbdc6c1) |

> [!IMPORTANT]
> 杀毒软件几乎会把所有挖矿软件标记为“潜在有害程序”或“挖矿程序”。这只是一个类别，而不是具体的威胁，所以上面公开列出了 VirusTotal 报告。请只从本页面下载 LiteMiner 并核对校验和。如果 Windows Defender 删除了文件，请把 LiteMiner 文件夹加入它的排除项。 Windows 11 的智能应用控制（Smart App Control）开启时，会阻止没有发布者签名的程序（包括 LiteMiner），且没有“仍要运行”按钮；此时只有关闭该功能后 LiteMiner 才能运行（Windows 安全中心 → 应用和浏览器控制）。

## 币种、算法与开发者费用

| 币种 | 算法 | NVIDIA（CUDA） | AMD / Intel（OpenCL） | Devfee |
|---|---|---|---|---:|
| [Pearl (PRL)](https://pool.kryptex.com/prl) | Pearl (MatMul PoW: int8, FP8), `-a pearl` | Pascal (GTX 10) 及更新<br><sub>PRL（硬分叉后）: TITAN V, RTX 20 及更新</sub> | 支持 | 2% |
| [Quantus (QTC)](https://pool.kryptex.com/qtc) | QPoW (Poseidon2), `-a quantus` | Maxwell (GTX 900) 及更新 | 支持 | 2% |
| [z0 (Z0)](https://miners.science/coin/z0) | QPoW (Poseidon2), `-a z0` | Maxwell (GTX 900) 及更新 | 支持 | 2%&nbsp;(QTC) |
| [Qubitcoin (qhash)](https://qtc.luckypool.io/) | qhash (SHA-256 + circuit), `-a qubitcoin` | Maxwell (GTX 900) 及更新 | 支持 | 2% |
| [Parano1d (NOID)](https://noid.luckypool.io/) | Poseidon2b, `-a parano1d` | Ampere (RTX 30) 及更新, 驱动 610+ | 不支持 | 2% |
| [Tenrai (TRAI)](https://trai.suprnova.cc/) | TenQ, `-a tenrai` | Maxwell (GTX 900) 及更新 | 支持 | 2% |

**用处理器挖矿**，可与显卡同时进行，也可单独进行：在桌面应用的“设置”“挖矿”中打开开关。在终端中，`--cpu` 加 `--cpu-coin` 会在显卡挖矿的同时加上处理器；`-a` 加表中的名称则只用处理器挖矿。

| 币种 | 在终端中 | 内置矿池 | Devfee |
|---|---|---|---:|
| Monero (XMR) | `monero` | Kryptex: `stratum+ssl://xmr.kryptex.network:8029` <sub>TLS</sub><br>HeroMiners: `stratum+ssl://de.monero.herominers.com:1111` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| QRL | `qrl` | HeroMiners: `stratum+ssl://de.qrl.herominers.com:1166` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Tari (XTM) | `tari-rx` | Kryptex: `stratum+ssl://xtm-rx.kryptex.network:8038` <sub>TLS</sub><br>LuckyPool: `stratum+ssl://eu.lproute.com:9118` <sub>TLS，固定证书</sub> | 2%&nbsp;(XTM) |
| Epic Cash (EPIC) | `epic` | EpicPool: `stratum+ssl://eu1.epicpool.io:3334` <sub>TLS</sub><br>IniAku: `stratum+ssl://eu.epic.iniaku.my.id:3334` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Zephyr (ZEPH) | `zephyr` | HeroMiners: `stratum+ssl://de.zephyr.herominers.com:1123` <sub>TLS</sub><br>2Miners: `stratum+ssl://zeph.2miners.com:12222` <sub>TLS</sub><br>MiningOcean: `stratum+ssl://de-zephyr.miningocean.org:5442` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Salvium (SAL) | `salvium` | MiningOcean: `stratum+ssl://de-salvium.miningocean.org:8442` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| XDAG | `xdag` | XDAG Miner: `stratum+ssl://equal.xdagminer.com:13003` <sub>TLS，固定证书</sub> | 2%&nbsp;(XMR) |
| Etica (ETI) | `etica` | XdagReef: `stratum+tcp://mine.xdagreef.org:3101` <sub>仅 TCP</sub> | 2%&nbsp;(XMR) |

桌面应用可以自动选择其中收益最高的币种；XDAG 和 Etica 几乎没有交易，因此不会被自动选中。括号中是挖取费用时所用的币种。处理器使用的库是 RandomX (BSD-3-Clause, © tevador, The Monero Project)；它已包含在程序中，只有在你打开处理器挖矿时才会写入磁盘。如果杀毒软件删除该文件，只有处理器会停止，显卡会继续挖矿。

当你提出需求，或者某个币种值得挖时，我们就会添加它。没有值得添加的新币种时，我们不会凑数，而是让现有算法在你的显卡上跑得更快。

## 支持的矿池

LiteMiner 支持任何兼容该币种 Stratum 协议的矿池，可通过 TLS（`stratum+ssl://`，验证证书）或普通 TCP（`stratum+tcp://`）连接。下列矿池已内置在应用中：它会选择延迟最低的服务器，把另一个地区作为自动备用，并检查你的登录名格式是否适合该矿池。

| 矿池 | PRL | QTC | Z0 | qhash | NOID | TRAI | 登录名 | 服务器数 |
|---|---|---|---|---|---|---|---|---:|
| **[Kryptex](https://pool.kryptex.com/prl)**<br><sub>[注册](https://www.kryptex.com/register?ref=b629c482)</sub> | `stratum+ssl://prl.kryptex.network:8048`<br><sub>TLS, TCP 7048</sub> | `stratum+ssl://qtc.kryptex.network:8049`<br><sub>TLS, TCP 7049</sub> | - | - | - | - | Kryptex 账户或钱包 | 8 |
| **[PearlFortune](https://pearlfortune.org/)** | `stratum+ssl://global.pearlfortune.org:443`<br><sub>TLS，固定证书</sub> | - | - | - | - | - | 钱包地址 | 1 |
| **[LuckyPool](https://pearl.luckypool.io/)** | `stratum+ssl://pearl-eu1.luckypool.io:3360`<br><sub>TLS，固定证书</sub> | `stratum+ssl://eu.lproute.com:5660`<br><sub>TLS，固定证书</sub> | - | `stratum+ssl://qtc-eu.lproute.com:8610`<br><sub>TLS，固定证书</sub> | `stratum+ssl://eu.lproute.com:3338`<br><sub>TLS，固定证书</sub> | - | 钱包地址 | 19 |
| **[F2Pool](https://www.f2pool.com/coin/pearl)**<br><sub>[注册](https://www.f2pool.com/user/signup)</sub> | `stratum+tcp://pearl.f2pool.com:5500`<br><sub>仅 TCP</sub> | `stratum+tcp://qtc.f2pool.com:4500`<br><sub>仅 TCP</sub> | - | - | - | - | 矿池账户名 | 1 |
| **[HeroMiners](https://pearl.herominers.com/)** | `stratum+ssl://de.pearl.herominers.com:1200`<br><sub>TLS</sub> | `stratum+ssl://de.quantus.herominers.com:1155`<br><sub>TLS</sub> | - | `stratum+ssl://de.qubitcoin.herominers.com:1195`<br><sub>TLS</sub> | `stratum+ssl://de.parano1d.herominers.com:1115`<br><sub>TLS</sub> | - | 钱包地址 | 15 |
| **[2Miners](https://2miners.com/prl-mining-pool)** | `stratum+ssl://prl.2miners.com:11818`<br><sub>TLS, TCP 1818</sub> | `stratum+ssl://qtc.2miners.com:13636`<br><sub>TLS, TCP 3636</sub> | - | - | - | - | 钱包地址 | 3 |
| **[miners.science](https://miners.science/coin/z0)** | - | - | `stratum+ssl://stratum.miners.science:8845`<br><sub>TLS</sub> | - | - | - | 钱包地址 | 5 |
| **[InnovPool](https://z0.innovpool.com/)**<br><sub>[注册](https://z0.innovpool.com/)</sub> | - | - | `stratum+ssl://global.innovpool.com:24143`<br><sub>TLS, TCP 24133</sub> | - | - | `stratum+tcp://global.innovpool.com:24233`<br><sub>仅 TCP</sub> | 钱包地址 | 12 |
| **[Suprnova](https://noid.suprnova.cc/)** | - | - | - | - | `stratum+ssl://noid.suprnova.cc:3341`<br><sub>TLS, TCP 3337</sub> | `stratum+ssl://trai.suprnova.cc:8686`<br><sub>TLS, TCP 8684</sub> | 钱包地址 | 1 |

终端矿工通过配置文件提供同样的功能（`LiteMiner --init` 会生成示例）：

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

`backup_pools` 最多可容纳八个矿池；主矿池恢复后，矿工会自动切回。`tcp_fallback` 仅在完全无法通过 TLS 连接时才使用未加密端口。`proxy` 让矿池连接经由 SOCKS5 代理（用户名和密码写在 `LITEMINER_PROXY_USERNAME` 和 `LITEMINER_PROXY_PASSWORD` 中），`doh_url` 通过 DNS over HTTPS 解析矿池地址。

## CLI 参数

**在图形界面中，这些都可以通过勾选完成，你可以跳过本节**。下面是终端矿工的全部参数，直接取自本版本的程序：

| 参数 | 说明 |
|---|---|
| `-V`, `--version` | 显示版本和构建号后退出 |
| `-a`, `--algorithm` `ALGORITHM` | `pearl`（默认）, `quantus` / `qpow` / `qtc`, `z0`, `qubitcoin`, `parano1d`, `tenrai`；处理器：`randomx` (Monero), `qrl`, `tari-rx`, `epic`, `zephyr`, `salvium`, `xdag`, `etica` |
| `--config` `CONFIG` | JSON 配置文件（默认：Pearl 用 `miner.json`，Quantus 用 `quantus.json`，其他币种用币种名称，例如 `z0.json` 或 `monero.json`） |
| `-o`, `--pool` `POOL` | 矿池地址（含端口）：`stratum+ssl://host:port` 或 `stratum+tcp://host:port` |
| `-u`, `--wallet` `WALLET` | 钱包地址或矿池账户 |
| `-w`, `--worker` `WORKER` | 矿工名（默认 `rig1`） |
| `-p`, `--password` `PASSWORD` | 矿池密码（默认 `x`） |
| `--devices` `DEVICES` | `all`（默认：支持 CUDA 或 Metal 的 GPU，以及支持 OpenCL 的非 NVIDIA GPU），或以逗号分隔的编号 / `opencl:N`；每块 GPU 在独立的隔离进程中运行 |
| `--list-devices` | 列出 GPU 及每块 GPU 可挖的币种后退出（配合 `--log-format json` 输出 JSON） |
| `-B`, `--benchmark` | 基准测试：已设置矿池和钱包时在其上运行，否则在线运行，并在需要时自动切换到离线模式 |
| `--benchmark-seconds` `BENCHMARK_SECONDS` | GPU 准备完成后的基准测试时长（默认 900 秒；`0` 表示一直运行到停止） |
| `--worker-per-gpu` | 多显卡时：每张显卡在矿池中使用单独的矿工名 <worker>_gpuN；默认所有显卡共用一个矿工名 |
| `--stop-file` `PATH` | 该文件一出现即平稳停止（每块 GPU 先完成当前工作） |
| `--no-autotune` | 使用配置中的计算设置，不做自动调优；根据负载和显存的调整仍然有效 |
| `--autotune` | Pearl 全速模式：启动时通过实测选择计算设置（最多 4 分钟，期间不挖矿），而不使用该架构的内置设置；结果会保存供以后启动使用 |
| `--background` | 自动模式：GPU 空闲时全速运行，为游戏和其他 GPU 程序让路，当它们需要整块显卡时暂停 |
| `--idle-only` | 仅在无人使用电脑时全速运行（`--idle-seconds` 秒内没有键盘和鼠标输入）；其余时间暂停，与矿池的连接保持；在 Windows 上也会像自动模式一样为其他 GPU 程序让路 |
| `--idle-seconds` `IDLE_SECONDS` | 开始挖矿前需要多少秒没有键盘和鼠标输入（10..86400，默认 120）；会启用 `--idle-only`，与 `--cpu-mode idle` 一起使用时除外 |
| `--no-load-pause` | 其他程序重度占用 GPU 时不暂停，而是以最低档继续挖矿；未指定 `--idle-only` 时会启用 `--background` |
| `--cpu` | 同时用处理器挖 Monero 或其他币种，与显卡并行，使用自己的矿池和钱包（`--cpu-pool`、`--cpu-wallet`）；如果只用处理器挖，请使用 `--algorithm randomx` |
| `--cpu-coin` `COIN` | `--cpu` 挖的币种：`monero` (默认), `qrl`, `tari-rx`, `epic`, `zephyr`, `salvium`, `xdag`, `etica` |
| `--cpu-pool` `POOL` | `--cpu` 使用的该币种矿池（`stratum+ssl://host:port`） |
| `--cpu-wallet` `WALLET` | `--cpu` 使用的该币种地址或矿池账户 |
| `--cpu-mode` `{auto,full,idle}` | `auto`（默认）：你使用计算机或其他程序需要处理器时减少线程，运行全屏游戏时线程最少；`full`：始终使用全部线程；`idle`：仅在无人使用计算机时挖矿 |
| `--cpu-threads` `N` | 处理器挖矿线程的最大数量（默认按其缓存确定，测量一次） |
| `--mine-on-battery` | 使用电池供电时也继续挖矿（默认暂停到重新接通电源：电池供电时算力通常低得多） |
| `--allow-sleep` | 挖矿时允许电脑按空闲计时器进入睡眠（默认 GPU 挖矿期间电脑不睡眠，显示器仍可关闭） |
| `--oc` `{off,eco,profit,boost}` | 显卡频率与功率限制：off（默认）不做更改；eco 寻找每瓦最佳算力（降低核心电压、功率限制以及该币种不需要的频率）；profit 从工作频率向下测量设置，运行扣除电费后收益最高的设置（--power-price；每 6 小时按最近 6 小时的价格检查，仅在高出 3% 时切换；所有设置都亏损时暂停）；boost 寻找最高算力（在有收益且结果正确时提高核心频率）。功率限制和电压绝不会超过出厂值。目前仅支持 NVIDIA；需要管理员权限（Windows 每次会话询问一次）或 root。暂停、降速和退出时恢复原始设置 |
| `--oc-replace` | 与 --oc eco、profit 或 boost 一起使用：对频率或功率限制已被其他程序（MSI Afterburner、HiveOS 超频）或用户更改的显卡从出厂设置开始；不使用时以这些设置为起点。无论哪种情况，停止挖矿时都会恢复这些设置 |
| `--oc-search-while-drawing` | 与 --oc 一起使用：即使另一个程序正在显卡上绘制（显示器、远程桌面）也继续寻找设置；默认情况下会等待其结束，因为绘制会使测量不准确 |
| `--power-price` `PRICE` | 与 --oc profit 一起使用：每千瓦时电价（以 --power-currency 为单位）；未指定时，profit 模式像 eco 一样使用每瓦算力最高的设置 |
| `--power-currency` `CODE` | --power-price 的货币（默认 USD；其他货币按公开的每日汇率换算） |
| `--fan-target` `C` | 挖矿时通过设置风扇转速使每块显卡保持在此温度附近（50..85 C）：温度高则立即加快，温度低则过一段时间后减慢，接近目标时不变。默认关闭（风扇由驱动或其他程序控制）。目前仅支持 NVIDIA；需要管理员权限（Windows 每次会话询问一次）或 root。显卡停止挖矿时风扇恢复原来的控制方式；若有自行控制风扇的程序（MSI Afterburner），此功能会关闭 |
| `--fan-min` `PERCENT` | 与 --fan-target 一起使用：风扇最低转速百分比（默认 0：驱动允许的最低值） |
| `--oc-reset` | 在显示并确认后，清除 --oc 在每块显卡上找到的设置及其失败记录；下次运行 --oc 时重新搜索。显卡本身的设置不会改变。请先停止挖矿；在 Linux 上与 --oc 一样以 root 身份运行 |
| `--api-port` `API_PORT` | 本地只读 JSON API 的端口（默认 4280，占用时自动选择） |
| `--api-endpoint-file` `PATH` | 将本地 API 实际绑定的端口和会话 ID 写入此文件 |
| `--api-bind` `API_BIND` | API 监听地址：仅限 `127.0.0.1`（默认）、`::1` 或 `localhost` |
| `--no-api` | 关闭本地只读 JSON API（图形界面需要它） |
| `--thermal` `{auto,custom,off}` | 温度保护：`auto`（默认：所有 GPU 的芯片高于 85 °C 时减速，90 °C 时暂停，低于 80 °C 时恢复；驱动报告显存温度时，显存按驱动的限值）、`custom`（`--thermal-soft/hard/resume`；指定这些参数时自动启用）或 `off` |
| `--thermal-gpu` `LABEL=SOFT:HARD:RESUME` | 为单块 GPU 设置芯片温度限值，例如 `gpu1=80:88:75`（每块 GPU 重复一次；不能与 `--thermal off` 同用） |
| `--thermal-soft` `THERMAL_SOFT` | 自定义芯片温度（°C），超过后降速 |
| `--thermal-hard` `THERMAL_HARD` | 自定义芯片温度（°C），达到后暂停 |
| `--thermal-resume` `THERMAL_RESUME` | 芯片温度（°C）低于此值时恢复挖矿 |
| `--thermal-memory-soft` `THERMAL_MEMORY_SOFT` | 自定义显存温度（°C），超过后降速 |
| `--thermal-memory-hard` `THERMAL_MEMORY_HARD` | 自定义显存温度（°C），达到后暂停 |
| `--thermal-memory-resume` `THERMAL_MEMORY_RESUME` | 显存温度（°C）低于此值时恢复挖矿 |
| `-v`, `--verbose` | 显示更多运行诊断信息 |
| `--no-color` | 控制台输出不带颜色 |
| `--log-file` `LOG_FILE` | logs/liteminer.log - 日志文件（默认在用户运行目录中，每 10 MB 轮换，保留 3 个文件） |
| `--no-log-file` | 不写日志文件 |
| `--log-format` `{text,json}` | 控制台输出：`text`（默认）或每行一条 JSON 记录（供脚本使用） |
| `--no-update-check` | 不检查新版本（默认每 3-4 小时读取一次公开的发布页面；只发送程序名称和版本） |
| `--no-anonymous-telemetry` | 不发送匿名使用数据（默认约每天一次，以随机 ID 发送算力、显卡型号、频率、功耗、温度和错误代码；绝不发送钱包、矿池、矿工名或计算机名） |
| `--gui` | 打开图形界面程序（在 Windows 上也可用 `LiteMiner-GUI.exe`） |
| `--init` | 在当前文件夹中写入所有币种的示例配置（`miner.example.json`、`quantus.example.json` 等） |
| `--runtime-info` | 显示程序解压文件所在的文件夹 |
| `--verify-package` | 按内置校验和检查程序的所有文件 |

常用示例：

```bash
LiteMiner --list-devices                                # LiteMiner 能识别哪些 GPU，以及每块 GPU 能挖哪些币种
LiteMiner -a quantus ... --devices 0,2                  # 仅用 GPU 0 和 2 挖矿
LiteMiner -a pearl ... --background                     # 自动模式：为游戏和其他 GPU 程序让路
LiteMiner -a pearl ... --idle-only --idle-seconds 300   # 键盘和鼠标闲置 5 分钟后才开始挖矿
LiteMiner -a quantus ... --thermal-gpu gpu1=78:86:72    # 为一块显卡设置自定义温度限值
LiteMiner -B -a pearl --benchmark-seconds 300           # 5 分钟基准测试，无需钱包
LiteMiner -a pearl ... --oc eco                         # 每瓦最高算力；需要管理员权限

# 显卡挖矿的同时用处理器挖 Monero
LiteMiner -a pearl ... --cpu --cpu-coin monero --cpu-pool stratum+ssl://xmr.kryptex.network:8029 --cpu-wallet YOUR_XMR_WALLET

# 只用处理器挖 Monero
LiteMiner -a monero -o stratum+ssl://xmr.kryptex.network:8029 -u YOUR_XMR_WALLET -w rig1
```

## 统计与日志

**控制台。** 矿工每 30 秒输出一张表：每块 GPU 的速度、温度、风扇、功耗、能效、接受和拒绝的份额以及状态；两张表之间，每个事件占一行（新任务、份额、重新连接、温度保护）。使用 `--log-format json` 时，控制台改为每行输出一条 JSON 记录，可直接交给 `jq` 或日志收集器。

**日志文件。** `logs/liteminer.log`，位于用户专属的运行时目录中。达到 10 MB 时轮换，保留三个文件。`--log-file` 可更改位置，`--no-log-file` 可关闭日志文件。
从同一目录并行启动时，每个实例使用独立的默认日志（`liteminer.log`、`liteminer-2.log` 等）。

**本地 API。** 一个位于 `127.0.0.1:4280` 的小型只读 JSON API。图形界面使用它，你的脚本和监控面板也可以使用：

| 地址 | 返回内容 |
|---|---|
| `GET /api/v1/summary` | 矿机汇总：版本、算法、运行时间、状态、总速度及单位、份额（接受、拒绝、待确认）、最高温度、功耗、能耗、矿池 |
| `GET /api/v1/devices` | 每块 GPU 的同类信息：名称、状态、速度、份额、温度、风扇、功耗、矿池 |
| `GET /api/v1/health` | `ok`、`starting`、`degraded` 或 `down`（`down` 时返回 HTTP 503），供看门狗使用 |
| `GET /api/v1/history` | 每块 GPU 最近一小时的数据，每 5 秒一个点：速度、温度、功耗 |

```bash
curl -s http://127.0.0.1:4280/api/v1/summary
```

```json
{"api_version":1,"product":"LiteMiner","version":"1.0.1","algorithm":"quantus","uptime_seconds":180.4,
 "health":"ok","devices":1,"device_states":{"mining":1},"rate":518.6,"unit":"MH/s","rate_window_seconds":60,
 "shares":{"accepted":2,"rejected":0,"submitted":2,"lost_unacknowledged":0,"discarded_stale":0,"verification_rejected":0,"pending":0},
 "max_temperature_c":64,"power_w":196.0,"pools":["qtc.kryptex.network:8049"]}
```

如果 CLI 的默认端口已被占用，程序会选择一个空闲端口并记录实际 URL。使用 `--api-port` 可以固定端口。

API 只监听本机回环接口（`--api-bind` 接受 `127.0.0.1`、`::1` 或 `localhost`），检查 `Host` 请求头以防御 DNS 重绑定攻击，并且从不返回钱包、密码或任何配置值。它**刻意不提供任何控制接口**：网络上的任何东西都无法停止、重新配置或重定向你的矿工。要用脚本停止矿工，请使用 `--stop-file 路径`（文件一出现，每块 GPU 完成当前工作，然后矿工退出），或发送 Ctrl+C / SIGINT。

**HiveOS** 通过标准的自定义矿工统计接口获取每块 GPU 的算力（按 PCI 总线匹配）；温度和风扇数据由 Hive 自己读取。

**匿名遥测。** LiteMiner 大约每天一次，以及在驱动故障后或 `--oc` 找到设置后，发送一份小报告（最多 32 KB）：显卡型号、算力、频率、功耗、温度、每张显卡挖矿、暂停或与其他程序共用 GPU 的时长、驱动和系统版本、处理器型号（用处理器挖矿时）、是否通过远程桌面使用或使用电池供电、错误代码，以及每 30 天更换一次的随机 ID。报告绝不包含钱包、矿池、矿工名或计算机名、文件路径和序列号。服务器不保存 IP 地址，只用一个在月底删除的哈希值统计请求次数。最近一次的报告保存在 `anonymous-telemetry-last.json` (`%LOCALAPPDATA%\LiteMiner`, Linux: `~/.cache/LiteMiner`)，你可以随时查看。要关闭遥测，请使用 `--no-anonymous-telemetry`，或在应用的“设置”“高级”中取消勾选。矿池使用代理或 DoH 时不会发送任何内容。

## 显卡与算力

LiteMiner 1.0.1 及其近期版本在 70 款显卡上的真实成绩。`?` 表示我们还没有测过这一组合，而不是它无法运行。

#### GeForce 和 TITAN

| 显卡 | PRL（当前）, TH/s | PRL（硬分叉后）, TH/s | QTC / z0, MH/s | Qubitcoin, GH/s | Parano1d, MH/s | Tenrai, MH/s | 最近测试 |
|---|---:|---:|---:|---:|---:|---:|---|
| RTX 5090 | 407.7 | 395.0 | 1620.6 | ? | ? | ? | 2026-12 |
| RTX 5090 Laptop | 156.3 | ? | 545.1 | ? | ? | ? | 2026-11 |
| RTX 5080 | 260.8 | ? | 1044.7 | ? | ? | ? | 2026-11 |
| RTX 5070 | 150.3 | ? | 636.6 | ? | ? | ? | 2026-11 |
| RTX 5070 Ti | 223.7 | ? | 893.7 | ? | ? | ? | 2026-11 |
| RTX 5060 | 91.2 | ? | 374.1 | ? | ? | ? | 2026-11 |
| RTX 5060 Ti | 109.4 | 106.7 | 448.3 | ? | ? | ? | 2026-12 |
| RTX 4090 | 363.7 | ? | 1476.4 | ? | ? | ? | 2026-12 |
| RTX 4080 | 229.8 | ? | 904.9 | ? | ? | ? | 2026-11 |
| RTX 4080 SUPER | 235.4 | ? | 930.8 | ? | ? | ? | 2026-11 |
| RTX 4070 | 139.8 | ? | 551.3 | ? | ? | ? | 2026-11 |
| RTX 4070 SUPER | 139.1 | ? | 485.6 | ? | ? | ? | 2026-11 |
| RTX 4070 Ti SUPER | 186.2 | ? | 730.0 | ? | ? | ? | 2026-11 |
| RTX 4060 | 70.3 | 11.4 | 283.6 | ? | ? | ? | 2026-12 |
| RTX 4060 Laptop | 55.5 | ? | 154.7 | ? | ? | ? | 2026-11 |
| RTX 4060 Ti | 104.1 | ? | 403.2 | ? | ? | ? | 2026-11 |
| RTX 3090 | 164.2 | 34.6 | 687.5 | 3.00 | 61.2 | 5.33 | 2026-12 |
| RTX 3090 Ti | 163.8 | ? | 660.5 | ? | ? | ? | 2026-11 |
| RTX 3080 | 131.3 | ? | 538.6 | ? | ? | ? | 2026-11 |
| RTX 3080 Ti | 153.6 | 19.4 | 628.0 | ? | ? | ? | 2026-12 |
| RTX 3070 | 88.2 | ? | 353.6 | ? | ? | ? | 2026-11 |
| RTX 3070 Ti | 103.9 | ? | 415.1 | ? | ? | ? | 2026-11 |
| RTX 3060 | 58.3 | ? | 242.9 | ? | ? | ? | 2026-12 |
| RTX 3060 Laptop | 57.8 | ? | 206.4 | ? | ? | ? | 2026-11 |
| RTX 3060 Ti | 77.3 | ? | 315.5 | ? | ? | ? | 2026-11 |
| RTX 3050 | 39.8 | ? | 164.8 | ? | ? | ? | 2026-11 |
| RTX 3050 Laptop | 32.3 | ? | 100.2 | ? | ? | ? | 2026-11 |
| RTX 2080 | 90.0 | ? | 394.1 | ? | ? | ? | 2026-11 |
| RTX 2080 Ti | 103.8 | ? | 443.1 | ? | ? | ? | 2026-11 |
| RTX 2070 | 63.8 | ? | 272.5 | ? | ? | ? | 2026-11 |
| RTX 2070 SUPER | 62.8 | ? | 289.9 | ? | ? | ? | 2026-11 |
| RTX 2060 | 52.0 | 11.6 | 240.7 | 1.24 | ? | 1.95 | 2026-12 |
| RTX 2060 Laptop | 29.5 | ? | 152.3 | ? | ? | ? | 2026-11 |
| RTX 2060 SUPER | 58.0 | ? | 248.1 | ? | ? | ? | 2026-11 |
| GTX 1660 SUPER | 9.37 | ? | 172.2 | ? | ? | ? | 2026-11 |
| GTX 1660 Ti | 9.41 | ? | 188.7 | ? | ? | ? | 2026-11 |
| GTX 1650 | 3.83 | ? | 81.1 | ? | ? | ? | 2026-11 |
| GTX 1080 | 8.70 | ? | 90.5 | ? | ? | ? | 2026-11 |
| GTX 1080 Ti | 14.3 | ? | 127.3 | ? | ? | ? | 2026-11 |
| GTX 1070 | 7.83 | ? | 67.8 | ? | ? | ? | 2026-11 |
| GTX 1070 Ti | 10.1 | ? | 86.1 | ? | ? | ? | 2026-11 |
| GTX 1060 | 5.59 | ? | 48.9 | ? | ? | ? | 2026-11 |
| GTX TITAN X | ? | ? | 36.0 | ? | ? | ? | 2026-10 |
| TITAN RTX | 101.6 | ? | 464.8 | ? | ? | ? | 2026-11 |
| TITAN V | 37.3 | 17.9 | 423.1 | ? | ? | ? | 2026-12 |
| TITAN Xp | 8.30 | ? | 67.1 | ? | ? | ? | 2026-10 |

#### 矿卡（CMP、P104）

| 显卡 | PRL（当前）, TH/s | QTC / z0, MH/s | 最近测试 |
|---|---:|---:|---|
| CMP 90HX | 65.4 | 345.5 | 2026-12 |
| CMP 70HX | 55.2 | 211.8 | 2026-11 |
| CMP 50HX | 43.9 | 371.5 | 2026-11 |
| CMP 40HX | 55.2 | 250.8 | 2026-11 |
| CMP 30HX | 1.16 | 159.0 | 2026-11 |
| P104-100 | 6.17 | 50.2 | 2026-11 |

#### 工作站和数据中心

| 显卡 | PRL（当前）, TH/s | QTC / z0, MH/s | 最近测试 |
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

| 显卡 | PRL（当前）, TH/s | PRL（硬分叉后）, TH/s | QTC / z0, MH/s | Qubitcoin, GH/s | Tenrai, MH/s | 最近测试 |
|---|---:|---:|---:|---:|---:|---|
| RX 9070 XT | 137.7 | 71.5 | 304.3 | 2.90 | 3.88 | 2026-12 |
| RX 9060 XT | 70.7 | ? | 160.3 | ? | ? | 2026-11 |
| RX 7900 XT | 48.0 | ? | 334.3 | ? | ? | 2026-11 |
| RX 7900 XTX | 59.6 | 19.3 | 396.4 | 3.54 | 4.91 | 2026-12 |
| RX 7800 XT | 31.8 | ? | 235.2 | ? | ? | 2026-11 |

表中没有你的显卡，或者速度比这里慢？运行 `LiteMiner -B`（默认 15 分钟），然后把结果发到 [lmsupp@proton.me](mailto:lmsupp@proton.me)。

## LiteMiner 的文件位置

| 内容 | Windows | Linux |
|---|---|---|
| 图形界面的设置 | `%LOCALAPPDATA%\LiteMiner\data` | `~/.local/share/liteminer` |
| 终端矿工的配置 | 当前文件夹中的 `miner.json`、`quantus.json` 和 `<coin>.json` | 同上；软件包使用 `~/.local/share/liteminer` |
| 日志 | `%LOCALAPPDATA%\LiteMiner\runtime\logs\liteminer.log` | `~/.cache/LiteMiner/runtime/logs/liteminer.log` |

程序是便携的：每个 EXE 都包含所需的一切，并在每次启动时检查自身文件。解压到其他文件夹的新版本会保留你的设置，旧的解压版本会被自动删除。

## 故障排除

<details>
<summary><b>“No GPU found that LiteMiner can use”（找不到 LiteMiner 可用的 GPU）</b></summary>

从 [NVIDIA](https://www.nvidia.com/Download/index.aspx) 或 [AMD](https://www.amd.com/en/support) 官网安装最新驱动。在 NVIDIA 上，Pearl 需要 Pascal（GTX 10）或更新的架构（硬分叉后需要 TITAN V、RTX 20 或更新的显卡），Quantus 需要 Maxwell（GTX 900）或更新的架构。`LiteMiner --list-devices` 会显示矿工能识别哪些 GPU，以及每块 GPU 能挖哪些币种。
</details>

<details>
<summary><b>杀毒软件删除了 LiteMiner</b></summary>

大多数杀毒软件是按类别标记挖矿软件，而不是因为发现了具体威胁。请用 `SHA256SUMS.txt` 和“[下载与校验和](#下载与校验和)”中的 VirusTotal 报告核对文件，然后把 LiteMiner 文件夹加入排除项。LiteMiner 会依次尝试将程序文件解压到 `%TEMP%` 下、EXE 旁边以及 `%LOCALAPPDATA%` 下的 `.liteminer-runtime-v2` 文件夹。如果仍无法启动，错误信息会列出它尝试过的文件夹：请把这些文件夹也加入排除项，或在 AppLocker 中允许它们。
</details>

<details>
<summary><b>“Already mining in another LiteMiner”（退出代码 8）</b></summary>

同一块 GPU 同一时间只能由一个 LiteMiner 使用。请关闭另一个副本（或图形界面程序，它会运行自己的矿工），或用 `--devices` 为每个副本分配不同的 GPU。
</details>

<details>
<summary><b>LiteMiner 正在挖矿，但矿池没有显示</b></summary>

矿池在第一个份额被接受 15-20 分钟后才会显示新矿工，较慢的显卡可能 30 分钟甚至更久都没有份额。请打开与你填写的钱包或账户完全一致的页面。有些矿池接受任何文字作为登录名，所以钱包写错时挖矿也不会停止；如果地址不像该币种的地址，日志中会有提示。如果完全无法连接，请检查端口：`stratum+ssl://` 用于加密端口，`stratum+tcp://` 用于未加密端口，两者都不写时 LiteMiner 会自动判断。
</details>

<details>
<summary><b>精简版 Linux 或容器中出现 TLS 错误</b></summary>

安装 `ca-certificates`：LiteMiner 通过系统证书库验证矿池证书，不会通过未经验证的连接挖矿。
</details>

<details>
<summary><b>HiveOS 中挖矿没有开始</b></summary>

用 `miner` 打开控制台，或查看 `/var/log/miner/custom/liteminer.log`；根据飞行表生成的参数在 `/hive/miners/custom/liteminer/liteminer.args` 中。常见原因：Pool URL 属于另一种币的矿池（对已知矿池，LiteMiner 会根据地址确定币种）；矿池拒绝登录（检查钱包或 `krx...` 登录名；邮箱登录需要 `%WAL%/%WORKER_NAME%`）；矿机内存不足（每张显卡约需 200 MB）；下载失败后留下损坏的副本（`/hive/miners/custom/custom-get <Installation URL> -f`）；HiveOS 镜像过旧（`hive-replace -s -y`）。矿池统计在启动 15-20 分钟后才显示；算力会先出现在 Hive 面板和 `miner` 控制台中。 "Its mining kernel failed the startup check"：请重置超频配置（为其他算法调好的配置在这里常会算错）。慢卡可能 30 分钟以上才找到一个份额（GTX 10 / P104-100 上的 Pearl）：看门狗的"无份额"重启时间不要设得比这更短。 显卡过热时从 85 C 开始降速，到 90 C 暂停，因此面板显示的算力会降低或为 0：让 Hive 的 autofan 为其降温；如果 Hive 的风扇控制和临界温度已在保护矿机，可在 Extra config 中添加 `--thermal off`。
</details>

<details>
<summary><b>如何更新？</b></summary>

先退出正在运行的 LiteMiner：右键点击时钟旁的 LiteMiner 图标并选择“退出”，或在终端中按 Ctrl+C。然后下载并启动新版本。应用的设置保存在你的用户文件夹中，无需重新输入。如果你使用启动脚本挖矿，请在替换之前把旧 `start_LiteMiner_*` 文件中的钱包和其他设置复制到新文件。Linux 安装包：直接安装新包覆盖旧包即可。
</details>

<details>
<summary><b>挖矿时游戏卡顿</b></summary>

在应用中选择“自动”模式（终端中为 `--background`）：它会为游戏让出 GPU，并在游戏需要整块显卡时暂停。“仅在电脑空闲时”模式（`--idle-only`）只在你离开电脑时挖矿。Linux 上的 AMD 显卡暂不支持“自动”模式：请改用 `--idle-only`。
</details>

## 技术支持

问题、错误报告和基准测试结果请发送至：[lmsupp@proton.me](mailto:lmsupp@proton.me)。

也可以给我们发消息： Telegram [@liteminergpu](https://t.me/liteminergpu) · Discord [liteminer.support](https://discord.com/users/1572214196995624980)

写信之前，请运行 `LiteMiner --list-devices`，并把它的输出和 `logs/liteminer.log` 一起附上。

## 许可证

LiteMiner 可免费下载和使用，并收取上文所列的 2% 开发者费用。源代码不公开。

挖矿会消耗电力：请留意温度、电费以及你所在国家的法律。LiteMiner 按“原样”提供，不附带任何担保。严禁对本程序进行反编译、修改及其他类似操作（程序中包含的第三方库除外）。禁止将 LiteMiner 捆绑在可能危害计算机的程序（“病毒”）中分发，或以其他违反你所在国家法律的方式分发。如果计算机的所有者没有允许你在其上安装和/或使用加密货币挖矿程序，禁止在该计算机上使用 LiteMiner。
