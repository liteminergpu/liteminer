<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <b>한국어</b> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.vi.md">Tiếng Việt</a></p>

<p align="center"><img src="assets/banner.png" width="880" alt="LiteMiner. Light, yet fast."></p>

<p align="center"><b>NVIDIA와 AMD GPU로 Pearl, Quantus 등 여러 코인을, 프로세서로 Monero를 채굴하는 간단한 방법.</b></p>

<p align="center">
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/liteminergpu/liteminer?label=release&color=6b5bff"></a>
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Downloads" src="https://img.shields.io/github/downloads/liteminergpu/liteminer/total?label=downloads&logo=github"></a>
<a href="https://hub.docker.com/r/liteminer/liteminer"><img alt="Docker pulls" src="https://img.shields.io/docker/pulls/liteminer/liteminer?logo=docker&logoColor=white"></a>
<a href="#빠른-시작"><img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20HiveOS-0a7bbb"></a>
<a href="#gpu와-해시레이트"><img alt="GPUs" src="https://img.shields.io/badge/GPU-NVIDIA%20%7C%20AMD-76b900?logo=nvidia&logoColor=white"></a>
<a href="#코인-알고리즘-개발자-수수료"><img alt="Coins" src="https://img.shields.io/badge/coins-PRL%20%7C%20QTC%20%7C%20Z0%20%7C%20qhash%20%7C%20NOID%20%7C%20TRAI%20%7C%20XMR-e8a33d"></a>
<a href="#코인-알고리즘-개발자-수수료"><img alt="Dev fee" src="https://img.shields.io/badge/dev%20fee-2%25-555555"></a>
<a href="https://www.virustotal.com/gui/file/51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f"><img alt="VirusTotal" src="https://img.shields.io/badge/VirusTotal-report-394eff?logo=virustotal&logoColor=white"></a>
<a href="#지원"><img alt="Support" src="https://img.shields.io/badge/support-lmsupp%40proton.me-6d4aff?logo=protonmail&logoColor=white"></a>
<a href="https://t.me/liteminergpu"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-%40liteminergpu-26A5E4?logo=telegram&logoColor=white"></a>
<a href="https://discord.com/users/1572214196995624980"><img alt="Discord" src="https://img.shields.io/badge/Discord-liteminer.support-5865F2?logo=discord&logoColor=white"></a>
<a href="#라이선스"><img alt="License" src="https://img.shields.io/badge/license-freeware%2C%20closed%20source-lightgrey"></a>
</p>

LiteMiner는 여러분이 늘 원하던 채굴기입니다. GPU 아키텍처마다 맞춰 조정한 최신 알고리즘, 편리한 데스크톱 앱(GUI) 또는 터미널(CLI), 코인 자동 선택, 예비 풀, 유용한 팁, 읽기 쉬운 로그를 갖추고 있습니다. 채굴 리그에서 최대 속도로 돌릴 수도 있고, 평소 쓰는 PC의 백그라운드에서 조용히 돌리면서 게임과 다른 프로그램에 GPU를 양보하게 할 수도 있습니다. Windows, Linux, HiveOS를 지원합니다.

## 목차

- [스크린샷](#스크린샷)
- [주요 특징](#주요-특징)
- [빠른 시작](#빠른-시작): [Windows](#windows) · [Linux](#linux) · [HiveOS](#hiveos) · [Docker와 GPU 임대](#docker와-gpu-임대vastai-cloreai-runpod-등-gpu-클라우드)
- [다운로드와 체크섬](#다운로드와-체크섬)
- [코인, 알고리즘, 개발자 수수료](#코인-알고리즘-개발자-수수료)
- [지원하는 풀](#지원하는-풀)
- [CLI 옵션](#cli-옵션)
- [통계와 로그](#통계와-로그)
- [GPU와 해시레이트](#gpu와-해시레이트)
- [LiteMiner 파일 위치](#liteminer-파일-위치)
- [문제 해결](#문제-해결)
- [지원](#지원)
- [라이선스](#라이선스)

## 스크린샷

<p align="center"><img src="assets/gui-dashboard-ko.png" width="880" alt="그래픽 인터페이스(GUI)"><br><sub>그래픽 인터페이스(GUI)</sub></p>

<p align="center"><img src="assets/cli-rig.png" width="880" alt="콘솔 채굴기(CLI)"><br><sub>콘솔 채굴기(CLI)</sub></p>

<details>
<summary><b>스크린샷 더 보기: 설정 도우미와 설정</b></summary>
<br>
<p align="center"><img src="assets/gui-wizard-ko.png" width="49%" alt="설정 도우미"> <img src="assets/gui-settings-ko.png" width="49%" alt="설정: 그래픽 카드의 코인"></p>
<p align="center"><img src="assets/gui-processor-ko.png" width="49%" alt="설정: 프로세서의 코인"> <img src="assets/gui-cards-ko.png" width="49%" alt="설정: 그래픽 카드의 클럭과 전력"></p>
</details>

## 주요 특징

**1. 문서를 뒤질 필요 없이 클릭 몇 번으로 채굴을 시작하세요.** 압축을 풀고 `LiteMiner-GUI`를 실행한 뒤 간단한 질문 몇 가지에 답하면 됩니다. 설정 도우미가 지갑과 풀이 무엇인지 설명하고, 가장 가까운 풀 서버를 고르고, 주소를 확인한 다음 채굴을 시작합니다. 암호화폐를 처음 접하는 분도 괜찮습니다. 앱은 11개 언어를 지원합니다. 터미널이 더 편하다면 같은 채굴기를 명령 하나로 실행할 수 있습니다.

**2. 빠른 속도, 정직한 수치.** GPU 아키텍처마다 전용 설정이 내장되어 있고, Pearl은 여러분의 그래픽카드에 맞춰 추가로 미세 조정할 수도 있습니다. 변경할 때마다 자체 GPU와 임대 GPU로 속도를 다시 측정합니다. [해시레이트 표](#gpu와-해시레이트)에는 테스트한 각 그래픽카드에서 LiteMiner가 실제로 낸 결과만 있습니다. 추정치도, 부풀린 반올림도 없습니다.

**3. 아쉬웠던 기능을 모두 담았습니다.** 지금 가장 수익이 높은 코인을 채굴하고, 다른 코인이 더 유리해지면 자동으로 전환합니다. 게임을 실행하거나 다른 용도로 GPU를 쓰기 시작하면 채굴기가 이를 알아차리고 부하를 낮춰 방해하지 않습니다. 배터리 사용 시 일시 중지, 채굴하는 동안만 절전 모드 방지, GPU 과열 보호, 풀과 네트워크 장애 후 자동 복구 등 기능이 많습니다. 각 기능은 클릭 한 번으로 설정할 수 있습니다.

그리고 신경 쓰지 않아도 되는 것들:

- **그래픽카드 설정을 대신 찾아 줍니다.** 목표만 고르면 LiteMiner가 사용 중인 카드에 맞는 설정을 알아서 찾습니다.
  - **수익(앱에서는 “최대 수익”): 전기 요금을 내고 남는 돈이 가장 많습니다.** *부스트*는 전기 요금을, *에코*는 코인 가격을 따지지 않습니다. *수익*은 둘 다 계산합니다. 이상하게 들릴 수 있지만 *에코*가 항상 가장 수익이 높은 모드는 아닙니다. 전기 요금을 빼고 더 많이 벌려면 효율을 조금 낮춰야 할 때가 많습니다. 늘어난 해시레이트의 수입이 늘어난 전기 요금보다 크기 때문입니다. LiteMiner는 사용 중인 카드의 해시레이트와 소비 전력을 여러 설정에서 직접 측정하고 가장 많이 버는 설정을 사용합니다. 6시간마다 가격을 다시 확인해 다른 설정이 더 많이 벌게 되면 스스로 바꿉니다. 채굴 비용이 수입보다 커지면 일시 정지하고, 다시 이익이 나면 이어서 채굴합니다. 전기 요금만 입력하면 됩니다. 이런 모드가 있는 채굴 프로그램은 드뭅니다.
  - **부스트(“최대 해시레이트”): 가장 높은 해시레이트.** 공장 출하 전력 제한 안에서 카드의 성능을 끌어냅니다.
  - **에코(“조용하고 절약”): 와트당 해시레이트가 가장 높습니다.** 카드가 더 시원하고 조용하게 작동합니다.
  - **어떤 모드에서든** 설정은 작은 단계로 바뀌고 결과를 확인하며, 문제의 징후가 보이면 바로 한 단계 되돌립니다. 전력 제한과 전압은 공장 출하 값을 넘지 않으며, 채굴이 일시 정지되거나 멈추면 사용자 설정으로 바로 돌아갑니다. 모드를 고르지 않는 한 카드 설정은 그대로이고, 사용하시는 도구의 언더볼팅이나 전력 제한도 계속 적용됩니다. 현재는 NVIDIA 그래픽카드를 지원합니다.
- **세 가지 채굴 모드:** *최대 속도*, *자동*(GPU가 비어 있으면 최대 속도로, 여러분이 GPU를 쓸 때는 양보), *컴퓨터를 사용하지 않을 때만*.
- **GPU마다 별도 프로세스.** 그래픽카드에 오류가 나거나 드라이버가 멈추면 리그 전체가 아니라 그 카드만 다시 시작합니다.
- **그래픽 카드마다 알맞은 코인.** 서로 다른 그래픽 카드가 있는 PC에서 데스크톱 앱은 코인 두 가지를 동시에 채굴하며, 각 코인을 더 많이 버는 카드에 맡길 수 있습니다.
- **프로세서로도 채굴할 수 있습니다:** Monero, QRL, Tari와 [다른 코인](#코인-알고리즘-개발자-수수료)을 그래픽 카드와 함께 또는 단독으로 채굴합니다. *자동* 모드에서는 PC를 사용하는 동안 스레드를 줄입니다.
- **끊기지 않는 풀 연결:** 인증서를 검증하는 TLS, 가장 가까운 서버 자동 선택, 최대 8개의 예비 풀, TLS가 막힌 곳에서는 일반 TCP, SOCKS5 프록시, DNS over HTTPS.
- **읽기 전용 로컬 API**로 대시보드와 스크립트를 지원하고, 필요하면 로그를 JSON으로 출력합니다.
- **모든 셰어를 전송 전에 CPU에서 검증**하므로 GPU 계산 오류가 거부된 셰어로 이어지지 않습니다.

## 빠른 시작

### Windows

1. [최신 릴리스를 다운로드](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip)합니다(`LiteMiner-1.0.1-windows-x64-portable.zip`).
2. 압축을 원하는 폴더에 풉니다.
3. **`LiteMiner-GUI.exe`** 파일을 실행합니다. 나머지는 설정 도우미가 안내합니다.

또는 [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-GUI.exe)만 다운로드하세요. 같은 데스크톱 앱을 파일 하나로 만든 것으로, 압축을 풀지 않고 바로 실행됩니다.

터미널이 더 편하다면 `start_LiteMiner_pearl.bat` 또는 `start_LiteMiner_quantus.bat` 맨 위에 지갑(다른 풀을 쓴다면 풀도)을 입력하고 실행하세요. 이 파일은 *부스트* 모드로 시작하며 Windows가 관리자 권한을 요청합니다. 파일 맨 위에서 `OC=off`로 바꾸면 카드 설정은 그대로 유지됩니다. 채굴기를 직접 실행해도 됩니다.

```bat
LiteMiner.exe -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
LiteMiner.exe -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1 --background
```

또는 PowerShell 명령 하나로 다운로드, 압축 해제, 실행까지 할 수 있습니다.

```powershell
irm https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip -OutFile LiteMiner.zip; Expand-Archive LiteMiner.zip .; .\LiteMiner-1.0.1-windows-x64\LiteMiner-GUI.exe
```

요구 사항: Windows 10 또는 11(x64)과 최신 그래픽 드라이버. 데스크톱 앱은 Windows 10 버전 1809 이상이 필요하고, 터미널 채굴기(`LiteMiner.exe`와 `.bat` 파일)는 모든 Windows 10 x64에서 실행됩니다.

> [!TIP]
> 아직 지갑이 없나요? 무료 [Kryptex 계정](https://www.kryptex.com/register?ref=b629c482)은 Pearl, Quantus, Monero, Tari에 쓸 수 있습니다. 사용자 이름(`krxXXXXXX`)을 지갑 자리에 입력하면 Kryptex가 BTC 또는 USDT 중 원하는 것으로 지급합니다.

### Linux

가장 빠른 방법: 명령 하나로 다운로드, 압축 해제, 채굴 시작까지 합니다. `YOUR_WALLET`을 본인의 지갑으로 바꾸세요(다른 풀을 쓴다면 풀도).

Pearl:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-1.0.1-linux-x64 && ./LiteMiner -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
```

Quantus:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-1.0.1-linux-x64 && ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1
```

같은 폴더에 데스크톱 앱도 있습니다: `./LiteMiner-GUI`

배포판별 패키지:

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

`liteminer` 패키지에는 서버와 리그용 터미널 채굴기가 들어 있고, `liteminer-gui`는 데스크톱 앱을 추가합니다. 채굴기를 서비스로 실행하려면 `sudo systemctl enable --now liteminer@YOUR_USER`를 사용하세요. 서비스는 `~/.local/share/liteminer/miner.json`을 읽습니다. 자세한 내용은 `man liteminer`를 참고하세요.

요구 사항: x86-64. 터미널 채굴기는 glibc 2.28 이상(Ubuntu 20.04, Debian 10, RHEL 8 이상), 데스크톱 앱은 2.34 이상(Ubuntu 22.04, Debian 12, Fedora 35, RHEL 9 이상)이 필요합니다. X11 또는 Wayland. NVIDIA는 독점 드라이버(CUDA Toolkit 불필요), AMD는 ROCm 같은 OpenCL 드라이버가 필요합니다. 최소 구성 시스템과 컨테이너에서 TLS 풀에 연결하려면 `ca-certificates` 패키지도 필요합니다.

### HiveOS

빠르게 설정하려면 HiveOS 아카이브의 README.md에서 PRL 또는 QTC 플라이트 시트를 가져온 뒤 지갑을 선택하세요.

HiveOS에서 Pearl 코인은 **PRL**, Quantus 코인은 **QUAN**입니다. HiveOS의 QTC는 다른 코인(QubitCoin)입니다.

플라이트 시트를 만드세요. **Coin**은 채굴할 코인, **Wallet**은 본인의 지갑, **Pool**은 *Configure in miner*, **Miner**는 *Custom*을 선택합니다. 그런 다음 **Setup Miner Config**를 누르고 다음과 같이 입력합니다.

| 항목 | 값 |
|---|---|
| Miner name | `liteminer` (URL에서 자동 입력) |
| Installation URL | `https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1.tar.gz` |
| Hash algorithm | `pearlhash`, `quantus`, `z0`, `qubitcoin`, `parano1d` 또는 `tenrai` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` 또는 `%WAL%/%WORKER_NAME%` |
| Pool URL | `stratum+ssl://prl.kryptex.network:8048` (Pearl) 또는 `stratum+ssl://qtc.kryptex.network:8049` (Quantus) |
| Pass | `x` |
| Extra config arguments | 선택 사항. 예: `--devices 0,2` 또는 `--thermal off` |

플라이트 시트를 리그에 적용합니다. 모든 GPU가 하나의 워커 이름으로 채굴하고(Extra config arguments에 `--worker-per-gpu`를 넣으면 GPU마다 별도 워커 `<worker>_gpuN`), Hive에는 GPU별 해시레이트가 표시됩니다. 오버클럭 설정은 Hive OC 프로필에 그대로 남으며 `--oc`나 `--fan-target`을 추가하지 않는 한 LiteMiner는 이를 건드리지 않습니다. 로그: `/var/log/miner/custom/liteminer.log`, 콘솔: Hive 셸에서 `miner`. 첫 번째 Pool URL만 사용되며, `stratum+ssl://`이나 `stratum+tcp://`가 없는 주소는 TLS 여부를 자동으로 확인합니다. Extra config arguments는 여러 줄로 써도 됩니다.

### Docker와 GPU 임대(Vast.ai, Clore.ai, RunPod 등 GPU 클라우드)

Docker를 쓰려면 NVIDIA 드라이버와 [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)이 설치된 Linux 호스트(또는 Docker Desktop과 WSL 2가 설치된 Windows)가 필요합니다. 컨테이너는 NVIDIA GPU만 지원합니다.

```bash
docker run -d --name liteminer --gpus all --restart unless-stopped -v liteminer-data:/data \
  liteminer/liteminer:1.0.1 -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
docker logs -f liteminer
```

옵션 대신 환경 변수 `LITEMINER_ALGORITHM`, `LITEMINER_POOL`, `LITEMINER_WALLET`, `LITEMINER_WORKER`, `LITEMINER_PASSWORD`, `LITEMINER_DEVICES`도 사용할 수 있습니다. `/data` 볼륨은 유지하세요. 로그와 GPU별 튜닝 결과가 저장되어, 다시 시작해도 튜닝을 반복하지 않습니다. `docker stop -t 60 liteminer`를 쓰면 각 GPU가 현재 작업을 마친 뒤 멈춥니다.

GPU 클라우드에서는 `liteminer/liteminer:1.0.1` 이미지를 선택하고 템플릿의 환경 변수에 `LITEMINER_ALGORITHM`, `LITEMINER_POOL`, `LITEMINER_WALLET`을 설정하세요. 또는 CUDA가 포함된 아무 Ubuntu 이미지(예: `nvidia/cuda:12.4.1-base-ubuntu22.04`)를 고르고 다음을 시작 스크립트(on-start script)로 지정하세요.

```bash
apt-get update && apt-get install -y --no-install-recommends ca-certificates curl
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz -C /opt
cd /opt/LiteMiner-1.0.1-linux-x64 && nohup ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w cloud1 > /var/log/liteminer.log 2>&1 &
```

인스턴스의 모든 GPU가 채굴합니다. 로그는 `tail -f /var/log/liteminer.log`로 볼 수 있습니다. 임대 서버는 원래 높은 온도로 동작하도록 설계된 경우가 많습니다. 온도를 제공 업체가 관리한다면 `--thermal off`로 온도 관리를 업체에 맡기세요.

## 다운로드와 체크섬

1.0.1 릴리스의 모든 파일은 [릴리스 페이지](https://github.com/liteminergpu/liteminer/releases/latest)에 있습니다. 다운로드한 파일을 `SHA256SUMS.txt`와 대조하려면 Windows에서는 `certutil -hashfile 파일 SHA256`, Linux에서는 `sha256sum -c --ignore-missing SHA256SUMS.txt`를 실행하세요.

| 플랫폼 | 파일 | 크기 | SHA-256 | 검사 |
|---|---|---:|---|---|
| Windows x64 (포터블) | [`LiteMiner-1.0.1-windows-x64-portable.zip`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip) | 137.8 MB | <sub>`51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f) |
| Windows x64 (데스크톱 앱만) | [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-GUI.exe) | 152.9 MB | <sub>`08e13b9411a4f7176e2d3798488618c0cf6590dfdd724eac0b5c833b7b31b76c`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/08e13b9411a4f7176e2d3798488618c0cf6590dfdd724eac0b5c833b7b31b76c) |
| Linux x64 | [`LiteMiner-1.0.1-linux-x64-portable.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz) | 133.6 MB | <sub>`5a5e1d974837d97f4a2a8904c2c54ac28622c2f941f73da5afc78e5bf9532f1c`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5a5e1d974837d97f4a2a8904c2c54ac28622c2f941f73da5afc78e5bf9532f1c) |
| HiveOS | [`liteminer-1.0.1.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1.tar.gz) | 41.6 MB | <sub>`183766b5482c8e4fcb7a4dea521beac703a6780691fe2ceaca8528c21a0977fe`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/183766b5482c8e4fcb7a4dea521beac703a6780691fe2ceaca8528c21a0977fe) |
| Docker(빌드 컨텍스트) | [`LiteMiner-1.0.1-docker.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-docker.tar.gz) | 41.6 MB | <sub>`6508b79d13b743d5b9cc7554b4f88b661dc707e6db3716c0656e00792248e8f7`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/6508b79d13b743d5b9cc7554b4f88b661dc707e6db3716c0656e00792248e8f7) |
| Debian / Ubuntu (터미널 채굴기) | [`liteminer_1.0.1_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer_1.0.1_amd64.deb) | 41.7 MB | <sub>`9f77905d856a70c3194ff069410c5b0273c582ca6b9b7d91bafc2216be77654f`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/9f77905d856a70c3194ff069410c5b0273c582ca6b9b7d91bafc2216be77654f) |
| Debian / Ubuntu (데스크톱 앱) | [`liteminer-gui_1.0.1_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-gui_1.0.1_amd64.deb) | 50.5 MB | <sub>`5fe506a3491ba01dc5926d66e8d7455ea5f7767c2396d0c3a4d1fab726a62487`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5fe506a3491ba01dc5926d66e8d7455ea5f7767c2396d0c3a4d1fab726a62487) |
| Fedora / RHEL / openSUSE (터미널 채굴기) | [`liteminer-1.0.1-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1-1.x86_64.rpm) | 34.8 MB | <sub>`5608e64c48a61bc4a480b51eaebe516e3bb2e1f76d933fe1ee97c53b13f16ef4`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5608e64c48a61bc4a480b51eaebe516e3bb2e1f76d933fe1ee97c53b13f16ef4) |
| Fedora / RHEL / openSUSE (데스크톱 앱) | [`liteminer-gui-1.0.1-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-gui-1.0.1-1.x86_64.rpm) | 34.2 MB | <sub>`6b210e7279f8115c3db4d17d23868671545c23a6de4b3bb328d0735299b8adb4`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/6b210e7279f8115c3db4d17d23868671545c23a6de4b3bb328d0735299b8adb4) |
| Flatpak(모든 배포판) | [`LiteMiner-1.0.1.flatpak`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1.flatpak) | 69.4 MB | <sub>`478b5eb5f711ffe644902546b6ff872d26d5aa6fe90802e41e0059aa6cbdc6c1`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/478b5eb5f711ffe644902546b6ff872d26d5aa6fe90802e41e0059aa6cbdc6c1) |

> [!IMPORTANT]
> 백신 프로그램은 거의 모든 채굴기를 '잠재적으로 원치 않는 프로그램'이나 '코인 채굴기'로 탐지합니다. 이는 특정 위협이 아니라 분류에 따른 탐지이므로 위 표에 VirusTotal 보고서를 공개해 두었습니다. LiteMiner는 이 페이지에서만 다운로드하고 체크섬을 대조하세요. Windows Defender가 파일을 삭제하면 LiteMiner 폴더를 제외 목록에 추가하세요. Windows 11의 스마트 앱 컨트롤(Smart App Control)이 켜져 있으면 게시자 서명이 없는 프로그램은 LiteMiner를 포함해 차단되며 "그래도 실행" 버튼도 없습니다. 이 경우 LiteMiner는 이 기능을 끈 상태에서만 실행됩니다(Windows 보안 → 앱 및 브라우저 컨트롤).

## 코인, 알고리즘, 개발자 수수료

| 코인 | 알고리즘 | NVIDIA(CUDA) | AMD / Intel(OpenCL) | Devfee |
|---|---|---|---|---:|
| [Pearl (PRL)](https://pool.kryptex.com/prl) | Pearl (MatMul PoW: int8, FP8), `-a pearl` | Pascal (GTX 10) 이상<br><sub>PRL (하드포크 후): TITAN V, RTX 20 이상</sub> | 지원 | 2% |
| [Quantus (QTC)](https://pool.kryptex.com/qtc) | QPoW (Poseidon2), `-a quantus` | Maxwell (GTX 900) 이상 | 지원 | 2% |
| [z0 (Z0)](https://miners.science/coin/z0) | QPoW (Poseidon2), `-a z0` | Maxwell (GTX 900) 이상 | 지원 | 2%&nbsp;(QTC) |
| [Qubitcoin (qhash)](https://qtc.luckypool.io/) | qhash (SHA-256 + circuit), `-a qubitcoin` | Maxwell (GTX 900) 이상 | 지원 | 2% |
| [Parano1d (NOID)](https://noid.luckypool.io/) | Poseidon2b, `-a parano1d` | Ampere (RTX 30) 이상, 드라이버 610+ | 미지원 | 2% |
| [Tenrai (TRAI)](https://trai.suprnova.cc/) | TenQ, `-a tenrai` | Maxwell (GTX 900) 이상 | 지원 | 2% |

**프로세서 채굴**은 그래픽 카드와 함께 또는 단독으로 할 수 있습니다. 데스크톱 앱에서는 설정, 채굴의 스위치를 켭니다. 터미널에서는 `--cpu`와 `--cpu-coin`이 그래픽 카드의 코인에 프로세서를 더하고, 표에 있는 이름을 `-a`에 쓰면 프로세서로만 채굴합니다.

| 코인 | 터미널에서 | 내장 풀 | Devfee |
|---|---|---|---:|
| Monero (XMR) | `monero` | Kryptex: `stratum+ssl://xmr.kryptex.network:8029` <sub>TLS</sub><br>HeroMiners: `stratum+ssl://de.monero.herominers.com:1111` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| QRL | `qrl` | HeroMiners: `stratum+ssl://de.qrl.herominers.com:1166` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Tari (XTM) | `tari-rx` | Kryptex: `stratum+ssl://xtm-rx.kryptex.network:8038` <sub>TLS</sub><br>LuckyPool: `stratum+ssl://eu.lproute.com:9118` <sub>TLS, 고정 인증서</sub> | 2%&nbsp;(XTM) |
| Epic Cash (EPIC) | `epic` | EpicPool: `stratum+ssl://eu1.epicpool.io:3334` <sub>TLS</sub><br>IniAku: `stratum+ssl://eu.epic.iniaku.my.id:3334` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Zephyr (ZEPH) | `zephyr` | HeroMiners: `stratum+ssl://de.zephyr.herominers.com:1123` <sub>TLS</sub><br>2Miners: `stratum+ssl://zeph.2miners.com:12222` <sub>TLS</sub><br>MiningOcean: `stratum+ssl://de-zephyr.miningocean.org:5442` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Salvium (SAL) | `salvium` | MiningOcean: `stratum+ssl://de-salvium.miningocean.org:8442` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| XDAG | `xdag` | XDAG Miner: `stratum+ssl://equal.xdagminer.com:13003` <sub>TLS, 고정 인증서</sub> | 2%&nbsp;(XMR) |
| Etica (ETI) | `etica` | XdagReef: `stratum+tcp://mine.xdagreef.org:3101` <sub>TCP만</sub> | 2%&nbsp;(XMR) |

데스크톱 앱은 이 가운데 가장 수익성 높은 코인을 스스로 고를 수 있습니다. XDAG와 Etica는 거의 거래되지 않아 스스로 고르지 않습니다. 괄호 안은 수수료를 채굴하는 코인입니다. 프로세서용 라이브러리는 RandomX (BSD-3-Clause, © tevador, The Monero Project)입니다. 프로그램에 들어 있으며, 프로세서 채굴을 켤 때만 디스크에 기록됩니다. 백신이 이 파일을 삭제해도 프로세서만 멈추고 그래픽 카드는 계속 채굴합니다.

요청이 있거나 채굴할 가치가 생기면 코인을 추가합니다. 추가할 만한 새 코인이 없을 때는 목록을 부풀리지 않고, 대신 기존 알고리즘을 여러분의 GPU에서 더 빠르게 만듭니다.

## 지원하는 풀

LiteMiner는 해당 코인의 Stratum 프로토콜을 지원하는 모든 풀과 TLS(`stratum+ssl://`, 인증서 검증) 또는 일반 TCP(`stratum+tcp://`)로 동작합니다. 아래 풀은 앱에 내장되어 있습니다. 앱은 지연 시간이 가장 짧은 서버를 고르고, 다른 지역을 자동 예비로 두며, 로그인 형식이 해당 풀에 맞는지 확인합니다.

| 풀 | PRL | QTC | Z0 | qhash | NOID | TRAI | 로그인 | 서버 수 |
|---|---|---|---|---|---|---|---|---:|
| **[Kryptex](https://pool.kryptex.com/prl)**<br><sub>[가입](https://www.kryptex.com/register?ref=b629c482)</sub> | `stratum+ssl://prl.kryptex.network:8048`<br><sub>TLS, TCP 7048</sub> | `stratum+ssl://qtc.kryptex.network:8049`<br><sub>TLS, TCP 7049</sub> | - | - | - | - | Kryptex 계정 또는 지갑 | 8 |
| **[PearlFortune](https://pearlfortune.org/)** | `stratum+ssl://global.pearlfortune.org:443`<br><sub>TLS, 고정 인증서</sub> | - | - | - | - | - | 지갑 주소 | 1 |
| **[LuckyPool](https://pearl.luckypool.io/)** | `stratum+ssl://pearl-eu1.luckypool.io:3360`<br><sub>TLS, 고정 인증서</sub> | `stratum+ssl://eu.lproute.com:5660`<br><sub>TLS, 고정 인증서</sub> | - | `stratum+ssl://qtc-eu.lproute.com:8610`<br><sub>TLS, 고정 인증서</sub> | `stratum+ssl://eu.lproute.com:3338`<br><sub>TLS, 고정 인증서</sub> | - | 지갑 주소 | 19 |
| **[F2Pool](https://www.f2pool.com/coin/pearl)**<br><sub>[가입](https://www.f2pool.com/user/signup)</sub> | `stratum+tcp://pearl.f2pool.com:5500`<br><sub>TCP만</sub> | `stratum+tcp://qtc.f2pool.com:4500`<br><sub>TCP만</sub> | - | - | - | - | 풀 계정 이름 | 1 |
| **[HeroMiners](https://pearl.herominers.com/)** | `stratum+ssl://de.pearl.herominers.com:1200`<br><sub>TLS</sub> | `stratum+ssl://de.quantus.herominers.com:1155`<br><sub>TLS</sub> | - | `stratum+ssl://de.qubitcoin.herominers.com:1195`<br><sub>TLS</sub> | `stratum+ssl://de.parano1d.herominers.com:1115`<br><sub>TLS</sub> | - | 지갑 주소 | 15 |
| **[2Miners](https://2miners.com/prl-mining-pool)** | `stratum+ssl://prl.2miners.com:11818`<br><sub>TLS, TCP 1818</sub> | `stratum+ssl://qtc.2miners.com:13636`<br><sub>TLS, TCP 3636</sub> | - | - | - | - | 지갑 주소 | 3 |
| **[miners.science](https://miners.science/coin/z0)** | - | - | `stratum+ssl://stratum.miners.science:8845`<br><sub>TLS</sub> | - | - | - | 지갑 주소 | 5 |
| **[InnovPool](https://z0.innovpool.com/)**<br><sub>[가입](https://z0.innovpool.com/)</sub> | - | - | `stratum+ssl://global.innovpool.com:24143`<br><sub>TLS, TCP 24133</sub> | - | - | `stratum+tcp://global.innovpool.com:24233`<br><sub>TCP만</sub> | 지갑 주소 | 12 |
| **[Suprnova](https://noid.suprnova.cc/)** | - | - | - | - | `stratum+ssl://noid.suprnova.cc:3341`<br><sub>TLS, TCP 3337</sub> | `stratum+ssl://trai.suprnova.cc:8686`<br><sub>TLS, TCP 8684</sub> | 지갑 주소 | 1 |

터미널 채굴기는 설정 파일로 같은 기능을 제공합니다(`LiteMiner --init`으로 예제를 만들 수 있습니다).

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

`backup_pools`에는 풀을 최대 8개까지 넣을 수 있으며, 기본 풀이 다시 동작하면 채굴기가 알아서 돌아갑니다. `tcp_fallback`은 TLS로 전혀 연결할 수 없을 때만 암호화되지 않은 포트를 사용합니다. `proxy`는 풀 연결을 SOCKS5로 보내고(로그인과 비밀번호는 `LITEMINER_PROXY_USERNAME`과 `LITEMINER_PROXY_PASSWORD`에 지정), `doh_url`은 풀 주소를 DNS over HTTPS로 조회합니다.

## CLI 옵션

**데스크톱 앱에서는 이 모든 것을 체크박스로 설정하므로 이 부분은 건너뛰어도 됩니다.** 터미널용으로, 이번 릴리스의 프로그램에서 직접 가져온 채굴기의 모든 옵션을 소개합니다.

| 옵션 | 설명 |
|---|---|
| `-V`, `--version` | 버전과 빌드를 표시하고 종료 |
| `-a`, `--algorithm` `ALGORITHM` | `pearl`(기본값), `quantus` / `qpow` / `qtc`, `z0`, `qubitcoin`, `parano1d`, `tenrai`; 프로세서: `randomx` (Monero), `qrl`, `tari-rx`, `epic`, `zephyr`, `salvium`, `xdag`, `etica` |
| `--config` `CONFIG` | JSON 설정 파일(기본값: Pearl은 `miner.json`, Quantus는 `quantus.json`, 나머지는 `z0.json`이나 `monero.json`처럼 코인 이름) |
| `-o`, `--pool` `POOL` | 포트를 포함한 풀 주소: `stratum+ssl://host:port` 또는 `stratum+tcp://host:port` |
| `-u`, `--wallet` `WALLET` | 지갑 주소 또는 풀 계정 |
| `-w`, `--worker` `WORKER` | 워커 이름(기본값: `rig1`) |
| `-p`, `--password` `PASSWORD` | 풀 비밀번호(기본값: `x`) |
| `--devices` `DEVICES` | `all`(기본값: CUDA 또는 Metal GPU와 OpenCL을 지원하는 NVIDIA 외 GPU) 또는 쉼표로 구분한 번호 / `opencl:N`. GPU마다 별도의 격리된 프로세스에서 실행 |
| `--list-devices` | GPU와 각 GPU가 채굴할 수 있는 코인을 표시하고 종료(`--log-format json`이면 JSON) |
| `-B`, `--benchmark` | 벤치마크: 풀과 지갑이 설정되어 있으면 그것으로, 아니면 온라인으로 실행하고 필요하면 자동으로 오프라인 전환 |
| `--benchmark-seconds` `BENCHMARK_SECONDS` | GPU 준비 후 벤치마크 시간(기본값: 900초, `0`이면 중지할 때까지) |
| `--worker-per-gpu` | GPU가 여러 개일 때: 풀에서 GPU마다 별도 워커 <worker>_gpuN을 사용합니다. 기본적으로 모든 GPU가 하나의 워커 이름으로 채굴합니다 |
| `--stop-file` `PATH` | 이 파일이 생기면 정상적으로 중지(각 GPU는 현재 작업을 마친 뒤 중지) |
| `--no-autotune` | 자동 조정 없이 설정 파일의 연산 설정을 사용. 부하와 VRAM에 대한 적응은 계속 동작 |
| `--autotune` | Pearl 최대 속도: 시작할 때 아키텍처 기본 설정 대신 측정으로 연산 설정을 선택(최대 4분, 그동안 채굴하지 않음). 결과는 다음 실행을 위해 저장 |
| `--background` | 자동 모드: GPU가 비어 있으면 최대 속도, 게임과 다른 GPU 프로그램에 양보하고 그 프로그램이 GPU 전체를 필요로 하는 동안 일시 중지 |
| `--idle-only` | 아무도 컴퓨터를 사용하지 않을 때만 최대 속도(`--idle-seconds`초 동안 키보드와 마우스 입력 없음). 그 외에는 일시 중지하며 풀 연결은 유지. Windows에서는 자동 모드처럼 다른 GPU 프로그램에도 양보 |
| `--idle-seconds` `IDLE_SECONDS` | 채굴을 시작하기 전 키보드와 마우스 입력이 없는 시간(초, 10..86400, 기본값 120). `--idle-only`를 켬(`--cpu-mode idle`과 함께 쓸 때는 제외) |
| `--no-load-pause` | 다른 프로그램이 GPU를 많이 사용해도 일시 중지하지 않고 가장 낮은 단계로 계속 채굴. `--idle-only`가 없으면 `--background`를 켬 |
| `--cpu` | 그래픽 카드와 함께 프로세서로 Monero나 다른 코인도 채굴(전용 풀과 지갑: `--cpu-pool`, `--cpu-wallet`). 프로세서로만 채굴하려면 `--algorithm randomx` 사용 |
| `--cpu-coin` `COIN` | `--cpu`용 코인: `monero` (기본값), `qrl`, `tari-rx`, `epic`, `zephyr`, `salvium`, `xdag`, `etica` |
| `--cpu-pool` `POOL` | `--cpu`용 해당 코인 풀(`stratum+ssl://host:port`) |
| `--cpu-wallet` `WALLET` | `--cpu`용 해당 코인 주소 또는 풀 계정 |
| `--cpu-mode` `{auto,full,idle}` | `auto`(기본값): 컴퓨터를 사용하거나 프로그램에 프로세서가 필요한 동안 스레드를 줄이고 전체 화면 게임 중에는 더 줄임. `full`: 항상 모든 스레드. `idle`: 아무도 컴퓨터를 사용하지 않을 때만 |
| `--cpu-threads` `N` | 프로세서 채굴 스레드의 최대 수(기본값: 캐시에 따라 한 번 측정해 결정) |
| `--mine-on-battery` | 배터리로 동작할 때도 계속 채굴(기본값: 전원에 연결될 때까지 일시 중지. 배터리 사용 시 해시레이트는 보통 훨씬 낮음) |
| `--allow-sleep` | 채굴 중에도 유휴 타이머에 따라 절전 모드 허용(기본값: GPU가 채굴하는 동안 절전하지 않음. 화면은 꺼질 수 있음) |
| `--oc` `{off,eco,profit,boost}` | GPU 클럭과 전력 제한: off(기본값)는 변경하지 않습니다. eco는 와트당 최고 해시레이트를 찾습니다(코어 전압, 전력 제한, 코인에 필요 없는 클럭을 낮춤). profit은 작동 클럭부터 아래로 설정을 측정해 전기 요금을 뺀 수익이 가장 큰 설정으로 실행합니다(--power-price; 최근 6시간 가격으로 6시간마다 확인하고 3% 이상 나을 때만 바꿈; 모든 설정이 손해인 동안 일시 중지). boost는 최고 해시레이트를 찾습니다(효과가 있고 결과가 정확한 동안 코어 클럭을 높임). 전력 제한과 전압은 공장 출하 값을 넘지 않습니다. 현재 NVIDIA만 지원하며 관리자 권한(Windows는 세션마다 한 번 묻습니다) 또는 root가 필요합니다. 일시 정지, 감속, 종료 시 원래 설정으로 돌아갑니다 |
| `--oc-replace` | --oc eco, profit 또는 boost와 함께: 다른 프로그램(MSI Afterburner, HiveOS OC)이나 사용자가 클럭 또는 전력 제한을 바꾼 GPU는 공장 설정에서 시작합니다. 없으면 그 설정이 출발점입니다. 어느 쪽이든 채굴을 멈추면 그 설정으로 돌아갑니다 |
| `--oc-search-while-drawing` | --oc와 함께: 다른 프로그램이 GPU에서 그리는 동안(모니터, 원격 데스크톱)에도 설정을 찾습니다. 기본적으로는 그리기가 측정을 왜곡하므로 끝날 때까지 기다립니다 |
| `--power-price` `PRICE` | --oc profit와 함께: kWh당 전기 요금(--power-currency 통화). 없으면 profit 모드는 eco처럼 와트당 해시레이트가 가장 높은 설정으로 실행합니다 |
| `--power-currency` `CODE` | --power-price의 통화(기본값 USD, 그 외는 공개된 일일 환율로 환산) |
| `--fan-target` `C` | 채굴 중 팬 속도를 설정해 각 GPU를 이 온도 근처로 유지합니다(50..85 C). 뜨거우면 즉시 빠르게, 식으면 잠시 후 느리게, 목표 근처에서는 바꾸지 않습니다. 기본값은 꺼짐(드라이버나 다른 프로그램이 팬을 제어). 현재 NVIDIA만 지원, 관리자 권한(Windows가 세션당 한 번 묻습니다) 또는 root 필요. GPU가 채굴을 멈추면 팬은 이전 제어로 돌아갑니다. 팬을 직접 제어하는 프로그램(MSI Afterburner)이 있으면 꺼집니다 |
| `--fan-min` `PERCENT` | --fan-target와 함께: 최저 팬 속도(%)(기본값 0: 드라이버가 허용하는 최저값) |
| `--oc-reset` | 모든 GPU에서 --oc가 찾은 설정과 실패 기록을 보여 주고 확인한 뒤 지웁니다. 다음 --oc 실행에서 다시 찾습니다. GPU 설정 자체는 바뀌지 않습니다. 먼저 채굴을 멈추세요. Linux에서는 --oc처럼 root로 실행합니다 |
| `--api-port` `API_PORT` | 로컬 읽기 전용 JSON API 포트(기본값 4280, 사용 중이면 자동 선택) |
| `--api-endpoint-file` `PATH` | 로컬 API에 할당된 포트와 세션 ID를 이 파일에 기록 |
| `--api-bind` `API_BIND` | API 수신 주소: `127.0.0.1`(기본값), `::1`, `localhost`만 가능 |
| `--no-api` | 로컬 JSON API 끄기(데스크톱 앱에 필요) |
| `--thermal` `{auto,custom,off}` | 온도 보호: `auto`(기본값: 모든 GPU에서 칩이 85 °C 이상이면 감속, 90 °C에서 일시 중지, 80 °C 미만이면 재개. 메모리는 드라이버가 메모리 온도를 알려 주는 경우 그 한계값을 따름), `custom`(`--thermal-soft/hard/resume`, 지정하면 자동 선택) 또는 `off` |
| `--thermal-gpu` `LABEL=SOFT:HARD:RESUME` | GPU 한 개의 칩 온도 한계값. 예: `gpu1=80:88:75`(GPU마다 반복, `--thermal off`와 함께 사용 불가) |
| `--thermal-soft` `THERMAL_SOFT` | 속도를 낮추기 시작하는 칩 온도(°C) |
| `--thermal-hard` `THERMAL_HARD` | 채굴을 일시 중지하는 칩 온도(°C) |
| `--thermal-resume` `THERMAL_RESUME` | 채굴을 다시 시작하는 칩 온도(°C, 이보다 낮아지면 재개) |
| `--thermal-memory-soft` `THERMAL_MEMORY_SOFT` | 속도를 낮추기 시작하는 메모리 온도(°C) |
| `--thermal-memory-hard` `THERMAL_MEMORY_HARD` | 채굴을 일시 중지하는 메모리 온도(°C) |
| `--thermal-memory-resume` `THERMAL_MEMORY_RESUME` | 채굴을 다시 시작하는 메모리 온도(°C, 이보다 낮아지면 재개) |
| `-v`, `--verbose` | 추가 진단 정보 표시 |
| `--no-color` | 콘솔 출력에 색상 사용 안 함 |
| `--log-file` `LOG_FILE` | logs/liteminer.log - 로그 파일(기본값은 사용자 런타임 디렉터리, 10 MB마다 교체하고 3개 보관) |
| `--no-log-file` | 로그 파일을 쓰지 않음 |
| `--log-format` `{text,json}` | 콘솔 출력: `text`(기본값) 또는 한 줄에 JSON 레코드 하나(스크립트용) |
| `--no-update-check` | 새 버전을 확인하지 않음(기본값: 3~4시간마다 공개 릴리스 페이지를 읽음. 프로그램 이름과 버전만 전송됨) |
| `--no-anonymous-telemetry` | 익명 사용 데이터를 보내지 않음(기본값: 하루에 약 한 번 해시레이트, 그래픽 카드 모델, 클럭, 전력, 온도, 오류 코드를 임의의 ID로 전송. 지갑, 풀, 워커 이름, 컴퓨터 이름은 절대 전송되지 않음) |
| `--gui` | 데스크톱 앱 열기(Windows에서는 `LiteMiner-GUI.exe`로도 가능) |
| `--init` | 모든 코인의 예제 설정(`miner.example.json`, `quantus.example.json` 등)을 현재 폴더에 만들기 |
| `--runtime-info` | 프로그램의 압축 해제된 파일이 있는 폴더 표시 |
| `--verify-package` | 내장 체크섬으로 프로그램의 모든 파일 검사 |

자주 쓰는 예:

```bash
LiteMiner --list-devices                                # LiteMiner가 인식하는 GPU와 각 GPU가 채굴할 수 있는 코인
LiteMiner -a quantus ... --devices 0,2                  # GPU 0과 2에서만 채굴
LiteMiner -a pearl ... --background                     # 자동 모드: 게임과 다른 GPU 프로그램에 양보
LiteMiner -a pearl ... --idle-only --idle-seconds 300   # 키보드와 마우스 입력이 5분간 없을 때만 채굴
LiteMiner -a quantus ... --thermal-gpu gpu1=78:86:72    # 그래픽카드 한 장에 별도 온도 한계 설정
LiteMiner -B -a pearl --benchmark-seconds 300           # 5분 벤치마크, 지갑 불필요
LiteMiner -a pearl ... --oc eco                         # 와트당 최대 해시레이트, 관리자 권한 필요

# GPU와 함께 프로세서로 Monero 채굴
LiteMiner -a pearl ... --cpu --cpu-coin monero --cpu-pool stratum+ssl://xmr.kryptex.network:8029 --cpu-wallet YOUR_XMR_WALLET

# 프로세서로만 Monero 채굴
LiteMiner -a monero -o stratum+ssl://xmr.kryptex.network:8029 -u YOUR_XMR_WALLET -w rig1
```

## 통계와 로그

**콘솔.** 30초마다 GPU별 속도, 온도, 팬, 전력, 효율, 승인·거부된 셰어, 상태를 표로 보여 줍니다. 그 사이에는 이벤트마다 한 줄씩(새 작업, 셰어, 재연결, 온도 보호) 출력합니다. `--log-format json`을 쓰면 대신 한 줄에 JSON 레코드 하나를 출력하므로 `jq`나 로그 수집기에 바로 넘길 수 있습니다.

**로그 파일.** 사용자별 런타임 디렉터리의 `logs/liteminer.log`입니다. 10MB가 되면 교체되고 파일 3개를 보관합니다. `--log-file`로 위치를 바꾸고, `--no-log-file`로 끌 수 있습니다.
같은 폴더에서 여러 인스턴스를 실행하면 각각 별도의 기본 로그(`liteminer.log`, `liteminer-2.log` 등)를 사용합니다.

**로컬 API.** `127.0.0.1:4280`에서 동작하는 작은 읽기 전용 JSON API입니다. 데스크톱 앱이 이 API를 사용하며, 여러분의 스크립트와 대시보드도 쓸 수 있습니다.

| 엔드포인트 | 반환 내용 |
|---|---|
| `GET /api/v1/summary` | 리그 전체 요약: 버전, 알고리즘, 가동 시간, 상태, 총 속도와 단위, 셰어(승인, 거부, 대기), 최고 온도, 전력, 에너지, 풀 |
| `GET /api/v1/devices` | GPU별 같은 정보: 이름, 상태, 속도, 셰어, 온도, 팬, 전력, 풀 |
| `GET /api/v1/health` | `ok`, `starting`, `degraded`, `down`(`down`일 때 HTTP 503). 감시 스크립트용 |
| `GET /api/v1/history` | GPU별 최근 1시간 데이터, 5초 간격: 속도, 온도, 전력 |

```bash
curl -s http://127.0.0.1:4280/api/v1/summary
```

```json
{"api_version":1,"product":"LiteMiner","version":"1.0.1","algorithm":"quantus","uptime_seconds":180.4,
 "health":"ok","devices":1,"device_states":{"mining":1},"rate":518.6,"unit":"MH/s","rate_window_seconds":60,
 "shares":{"accepted":2,"rejected":0,"submitted":2,"lost_unacknowledged":0,"discarded_stale":0,"verification_rejected":0,"pending":0},
 "max_temperature_c":64,"power_w":196.0,"pools":["qtc.kryptex.network:8049"]}
```

CLI 기본 포트가 사용 중이면 빈 포트를 선택하고 실제 URL을 로그에 기록합니다. 포트를 고정하려면 `--api-port`를 사용하세요.

API는 루프백 인터페이스에서만 수신하고(`--api-bind`는 `127.0.0.1`, `::1`, `localhost`만 허용), DNS 리바인딩을 막기 위해 `Host` 헤더를 확인하며, 지갑, 비밀번호, 설정 값을 절대 반환하지 않습니다. **제어용 엔드포인트는 의도적으로 없습니다.** 네트워크의 그 무엇도 채굴기를 멈추거나 다시 설정하거나 다른 곳으로 돌릴 수 없습니다. 스크립트에서 멈추려면 `--stop-file 경로`를 쓰거나(파일이 생기면 각 GPU가 현재 작업을 마치고 채굴기가 종료), Ctrl+C / SIGINT를 보내세요.

**HiveOS**는 표준 커스텀 채굴기 통계를 통해 GPU별 해시레이트를 받습니다(PCI 버스로 매칭). 온도와 팬 정보는 Hive가 직접 읽습니다.

**익명 원격 측정.** LiteMiner는 하루에 약 한 번, 그리고 드라이버 오류가 발생한 뒤나 `--oc`가 설정을 찾았을 때 작은 보고서(최대 32 KB)를 하나 보냅니다. 그래픽 카드 모델, 해시레이트, 클럭, 전력, 온도, 각 카드가 채굴한 시간, 일시 중지된 시간, 다른 프로그램과 GPU를 함께 쓴 시간, 드라이버와 시스템 버전, 프로세서 모델(CPU로 채굴할 때), 원격 데스크톱 사용 여부와 배터리 사용 여부, 오류 코드, 30일마다 바뀌는 임의의 ID가 들어 있습니다. 지갑, 풀, 워커 이름, 컴퓨터 이름, 파일 경로, 일련번호는 절대 포함되지 않습니다. 서버는 IP 주소를 저장하지 않으며, 월말에 삭제되는 해시로 요청 수만 셉니다. 마지막 보고서는 `anonymous-telemetry-last.json` (`%LOCALAPPDATA%\LiteMiner`, Linux: `~/.cache/LiteMiner`)에 남아 있어 직접 읽을 수 있습니다. 끄려면 `--no-anonymous-telemetry` 옵션을 쓰거나 앱의 설정, 고급에서 끄세요. 풀이 프록시나 DoH를 사용하면 아무것도 전송되지 않습니다.

## GPU와 해시레이트

LiteMiner 1.0.1 및 최근 빌드가 70개 GPU 모델에서 낸 실제 결과입니다. `?`는 아직 그 조합을 측정하지 않았다는 뜻이지, 동작하지 않는다는 뜻이 아닙니다.

#### GeForce와 TITAN

| GPU | PRL (현재), TH/s | PRL (하드포크 후), TH/s | QTC / z0, MH/s | Qubitcoin, GH/s | Parano1d, MH/s | Tenrai, MH/s | 최근 테스트 |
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

#### 채굴 전용 카드(CMP, P104)

| GPU | PRL (현재), TH/s | QTC / z0, MH/s | 최근 테스트 |
|---|---:|---:|---|
| CMP 90HX | 65.4 | 345.5 | 2026-12 |
| CMP 70HX | 55.2 | 211.8 | 2026-11 |
| CMP 50HX | 43.9 | 371.5 | 2026-11 |
| CMP 40HX | 55.2 | 250.8 | 2026-11 |
| CMP 30HX | 1.16 | 159.0 | 2026-11 |
| P104-100 | 6.17 | 50.2 | 2026-11 |

#### 워크스테이션과 데이터센터

| GPU | PRL (현재), TH/s | QTC / z0, MH/s | 최근 테스트 |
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

| GPU | PRL (현재), TH/s | PRL (하드포크 후), TH/s | QTC / z0, MH/s | Qubitcoin, GH/s | Tenrai, MH/s | 최근 테스트 |
|---|---:|---:|---:|---:|---:|---|
| RX 9070 XT | 137.7 | 71.5 | 304.3 | 2.90 | 3.88 | 2026-12 |
| RX 9060 XT | 70.7 | ? | 160.3 | ? | ? | 2026-11 |
| RX 7900 XT | 48.0 | ? | 334.3 | ? | ? | 2026-11 |
| RX 7900 XTX | 59.6 | 19.3 | 396.4 | 3.54 | 4.91 | 2026-12 |
| RX 7800 XT | 31.8 | ? | 235.2 | ? | ? | 2026-11 |

여러분의 그래픽카드가 없거나 여기보다 느린가요? `LiteMiner -B`(기본 15분)를 실행하고 결과를 [lmsupp@proton.me](mailto:lmsupp@proton.me)로 보내 주세요.

## LiteMiner 파일 위치

| 항목 | Windows | Linux |
|---|---|---|
| 데스크톱 앱 설정 | `%LOCALAPPDATA%\LiteMiner\data` | `~/.local/share/liteminer` |
| 터미널 채굴기 설정 | 현재 폴더의 `miner.json`, `quantus.json`, `<coin>.json` | 동일. 패키지는 `~/.local/share/liteminer` |
| 로그 | `%LOCALAPPDATA%\LiteMiner\runtime\logs\liteminer.log` | `~/.cache/LiteMiner/runtime/logs/liteminer.log` |

프로그램은 포터블입니다. 각 EXE에는 필요한 모든 것이 들어 있고, 실행할 때마다 자체 파일을 검사합니다. 새 버전을 다른 폴더에 풀어도 설정이 유지되며, 오래된 압축 해제 버전은 자동으로 삭제됩니다.

## 문제 해결

<details>
<summary><b>"No GPU found that LiteMiner can use"(LiteMiner가 사용할 수 있는 GPU 없음)</b></summary>

[NVIDIA](https://www.nvidia.com/Download/index.aspx) 또는 [AMD](https://www.amd.com/en/support)에서 최신 드라이버를 설치하세요. NVIDIA에서는 Pearl에 Pascal(GTX 10) 이상(하드포크 후에는 TITAN V, RTX 20 이상), Quantus에 Maxwell(GTX 900) 이상이 필요합니다. `LiteMiner --list-devices`로 채굴기가 인식하는 GPU와 각 GPU가 채굴할 수 있는 코인을 확인할 수 있습니다.
</details>

<details>
<summary><b>백신 프로그램이 LiteMiner를 삭제함</b></summary>

대부분의 백신 프로그램은 특정 위협이 아니라 분류에 따라 채굴기를 탐지합니다. 파일을 `SHA256SUMS.txt`와 '[다운로드와 체크섬](#다운로드와-체크섬)'의 VirusTotal 보고서로 대조한 다음 LiteMiner 폴더를 제외 목록에 추가하세요. LiteMiner는 프로그램 파일을 `.liteminer-runtime-v2` 폴더에 풉니다. 먼저 `%TEMP%` 아래를 시도하고, 그다음 EXE 옆, 마지막으로 `%LOCALAPPDATA%` 아래를 시도합니다. 그래도 시작되지 않으면 LiteMiner가 시도한 폴더가 오류 메시지에 표시됩니다. 그 폴더들도 제외 목록에 추가하거나 AppLocker에서 허용하세요.
</details>

<details>
<summary><b>"Already mining in another LiteMiner"(종료 코드 8)</b></summary>

한 GPU는 한 번에 LiteMiner 하나만 사용할 수 있습니다. 다른 사본(또는 자체 채굴기를 실행하는 데스크톱 앱)을 닫거나, `--devices`로 사본마다 다른 GPU를 지정하세요.
</details>

<details>
<summary><b>LiteMiner는 채굴 중인데 풀에 아무것도 표시되지 않음</b></summary>

풀에는 첫 셰어가 승인되고 15~20분이 지나야 새 워커가 표시되며, 느린 카드는 30분 이상 셰어가 없을 수도 있습니다. 입력한 바로 그 지갑이나 계정의 페이지를 여세요. 어떤 텍스트든 로그인으로 받아 주는 풀이 있어서 지갑을 잘못 입력해도 채굴은 멈추지 않습니다. 주소가 해당 코인의 주소처럼 보이지 않으면 로그에 표시됩니다. 아예 연결되지 않으면 포트를 확인하세요. `stratum+ssl://`은 암호화 포트, `stratum+tcp://`는 암호화되지 않은 포트용이며, 둘 다 없으면 LiteMiner가 알아서 판별합니다.
</details>

<details>
<summary><b>최소 구성 Linux나 컨테이너에서 TLS 오류 발생</b></summary>

`ca-certificates`를 설치하세요. LiteMiner는 시스템 인증서 저장소로 풀 인증서를 검증하며, 검증되지 않은 연결로는 채굴하지 않습니다.
</details>

<details>
<summary><b>HiveOS에서 채굴이 시작되지 않음</b></summary>

`miner`로 콘솔을 열거나 `/var/log/miner/custom/liteminer.log`를 확인하세요. 플라이트 시트로 만든 인수는 `/hive/miners/custom/liteminer/liteminer.args`에 있습니다. 흔한 원인: Pool URL이 다른 코인의 풀인 경우(알려진 풀이면 LiteMiner가 주소에서 코인을 정합니다), 풀이 로그인을 거부하는 경우(지갑 또는 `krx...` 로그인을 확인하세요. 이메일 로그인에는 `%WAL%/%WORKER_NAME%`가 필요합니다), 리그의 메모리가 부족한 경우(GPU마다 약 200 MB가 필요합니다), 다운로드 실패 후 손상된 사본(`/hive/miners/custom/custom-get <Installation URL> -f`), 오래된 HiveOS 이미지(`hive-replace -s -y`). 풀 통계는 시작 후 15-20분 뒤에 나타나며, 해시레이트는 Hive 대시보드와 `miner` 콘솔에 먼저 표시됩니다. "Its mining kernel failed the startup check": 오버클럭 프로필을 초기화하세요(다른 알고리즘에 맞춘 프로필은 여기서 계산 오류를 내는 경우가 많습니다). 느린 카드는 셰어 하나에 30분 이상 걸릴 수 있습니다(GTX 10 / P104-100의 Pearl). 워치독의 "셰어 없음" 재시작을 그보다 짧게 설정하지 마세요. 카드가 뜨거우면 85 C부터 속도를 낮추고 90 C에서 일시 정지하므로 대시보드에 더 낮은 값이나 0이 표시됩니다. Hive의 autofan으로 식히거나, Hive의 팬 제어와 임계 온도가 이미 리그를 보호한다면 Extra config에 `--thermal off`를 추가하세요.
</details>

<details>
<summary><b>어떻게 업데이트하나요?</b></summary>

먼저 실행 중인 LiteMiner를 종료하세요. 시계 옆 LiteMiner 아이콘을 마우스 오른쪽 버튼으로 클릭해 ‘종료’를 선택하거나, 터미널에서 Ctrl+C를 누르면 됩니다. 그런 다음 새 버전을 다운로드해 실행하세요. 앱 설정은 사용자 폴더에 저장되므로 다시 입력할 필요가 없습니다. 시작 스크립트로 채굴한다면 파일을 바꾸기 전에 이전 `start_LiteMiner_*` 파일의 지갑과 다른 설정을 새 파일로 옮기세요. Linux 패키지는 새 패키지를 기존 패키지 위에 설치하면 됩니다.
</details>

<details>
<summary><b>채굴 중 게임이 끊김</b></summary>

앱에서 '자동' 모드(터미널에서는 `--background`)를 선택하세요. 게임에 GPU를 양보하고, 게임이 GPU 전체를 필요로 하는 동안 일시 중지합니다. '컴퓨터를 사용하지 않을 때만' 모드(`--idle-only`)는 자리를 비웠을 때만 채굴합니다. Linux의 AMD 카드에서는 아직 '자동' 모드가 작동하지 않습니다. 대신 `--idle-only`를 사용하세요.
</details>

## 지원

질문, 버그 신고, 벤치마크 결과는 여기로 보내 주세요: [lmsupp@proton.me](mailto:lmsupp@proton.me)

메시지로도 연락하실 수 있습니다: Telegram [@liteminergpu](https://t.me/liteminergpu) · Discord [liteminer.support](https://discord.com/users/1572214196995624980)

문의하기 전에 `LiteMiner --list-devices`를 실행하고 그 출력을 `logs/liteminer.log`와 함께 첨부해 주세요.

## 라이선스

LiteMiner는 무료로 다운로드하고 사용할 수 있으며, 위에 표시된 2%의 개발자 수수료가 있습니다. 소스 코드는 공개하지 않습니다.

채굴은 전기를 소비합니다. 온도와 전기 요금, 거주 국가의 법률을 잘 살펴보세요. LiteMiner는 있는 그대로 제공되며 어떠한 보증도 하지 않습니다. 프로그램에 포함된 서드파티 라이브러리를 제외하고, 프로그램의 디컴파일, 수정 및 이와 유사한 모든 행위를 엄격히 금지합니다. 컴퓨터에 해를 끼칠 수 있는 프로그램('바이러스')에 LiteMiner를 포함해 재배포하는 것과 거주 국가의 법률을 위반하는 그 밖의 재배포를 금지합니다. 컴퓨터 소유자가 암호화폐 채굴기의 설치 및/또는 사용을 허락하지 않은 컴퓨터에서 LiteMiner를 사용하는 것을 금지합니다.
