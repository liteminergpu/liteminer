<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <b>日本語</b> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.vi.md">Tiếng Việt</a></p>

<p align="center"><img src="assets/banner.png" width="880" alt="LiteMiner. Light, yet fast."></p>

<p align="center"><b>NVIDIA と AMD の GPU で Pearl、Quantus などのコインを、CPU で Monero を採掘するシンプルな方法。</b></p>

<p align="center">
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/liteminergpu/liteminer?label=release&color=6b5bff"></a>
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Downloads" src="https://img.shields.io/github/downloads/liteminergpu/liteminer/total?label=downloads&logo=github"></a>
<a href="https://hub.docker.com/r/liteminer/liteminer"><img alt="Docker pulls" src="https://img.shields.io/docker/pulls/liteminer/liteminer?logo=docker&logoColor=white"></a>
<a href="#クイックスタート"><img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20HiveOS-0a7bbb"></a>
<a href="#gpu-とハッシュレート"><img alt="GPUs" src="https://img.shields.io/badge/GPU-NVIDIA%20%7C%20AMD-76b900?logo=nvidia&logoColor=white"></a>
<a href="#コインアルゴリズム開発者手数料"><img alt="Coins" src="https://img.shields.io/badge/coins-PRL%20%7C%20QTC%20%7C%20Z0%20%7C%20qhash%20%7C%20NOID%20%7C%20TRAI%20%7C%20XMR-e8a33d"></a>
<a href="#コインアルゴリズム開発者手数料"><img alt="Dev fee" src="https://img.shields.io/badge/dev%20fee-2%25-555555"></a>
<a href="https://www.virustotal.com/gui/file/51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f"><img alt="VirusTotal" src="https://img.shields.io/badge/VirusTotal-report-394eff?logo=virustotal&logoColor=white"></a>
<a href="#サポート"><img alt="Support" src="https://img.shields.io/badge/support-lmsupp%40proton.me-6d4aff?logo=protonmail&logoColor=white"></a>
<a href="https://t.me/liteminergpu"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-%40liteminergpu-26A5E4?logo=telegram&logoColor=white"></a>
<a href="https://discord.com/users/1572214196995624980"><img alt="Discord" src="https://img.shields.io/badge/Discord-liteminer.support-5865F2?logo=discord&logoColor=white"></a>
<a href="#ライセンス"><img alt="License" src="https://img.shields.io/badge/license-freeware%2C%20closed%20source-lightgrey"></a>
</p>

LiteMiner は、あなたがずっと求めていたマイナーです。GPU アーキテクチャごとに調整された最新のアルゴリズム、使いやすいデスクトップアプリ（GUI）またはターミナル（CLI）、コインの自動選択、予備プール、役に立つヒント、読みやすいログを備えています。リグで最大速度で動かすことも、普段使いの PC のバックグラウンドで静かに動かし、ゲームや他のプログラムに GPU を譲ることもできます。Windows、Linux、HiveOS に対応。

## 目次

- [スクリーンショット](#スクリーンショット)
- [特長](#特長)
- [クイックスタート](#クイックスタート): [Windows](#windows) · [Linux](#linux) · [HiveOS](#hiveos) · [Docker と GPU レンタル](#docker-と-gpu-レンタルvastaicloreairunpod-などの-gpu-クラウド)
- [ダウンロードとチェックサム](#ダウンロードとチェックサム)
- [コイン、アルゴリズム、開発者手数料](#コインアルゴリズム開発者手数料)
- [対応プール](#対応プール)
- [CLI オプション](#cli-オプション)
- [統計とログ](#統計とログ)
- [GPU とハッシュレート](#gpu-とハッシュレート)
- [LiteMiner のファイルの保存場所](#liteminer-のファイルの保存場所)
- [トラブルシューティング](#トラブルシューティング)
- [サポート](#サポート)
- [ライセンス](#ライセンス)

## スクリーンショット

<p align="center"><img src="assets/gui-dashboard-ja.png" width="880" alt="グラフィカルインターフェース（GUI）"><br><sub>グラフィカルインターフェース（GUI）</sub></p>

<p align="center"><img src="assets/cli-rig.png" width="880" alt="コンソール版マイナー（CLI）"><br><sub>コンソール版マイナー（CLI）</sub></p>

<details>
<summary><b>その他のスクリーンショット: セットアップアシスタントと設定</b></summary>
<br>
<p align="center"><img src="assets/gui-wizard-ja.png" width="49%" alt="セットアップアシスタント"> <img src="assets/gui-settings-ja.png" width="49%" alt="設定: グラフィックボードのコイン"></p>
<p align="center"><img src="assets/gui-processor-ja.png" width="49%" alt="設定: CPU のコイン"> <img src="assets/gui-cards-ja.png" width="49%" alt="設定: グラフィックボードのクロックと電力"></p>
</details>

## 特長

**1. ドキュメントを読み込まなくても、数クリックで採掘を始められます。** アーカイブを展開して `LiteMiner-GUI` を起動し、いくつかの簡単な質問に答えるだけです。セットアップアシスタントがウォレットとプールとは何かを説明し、最寄りのプールサーバーを選び、アドレスを確認して採掘を始めます。暗号資産に触れたことがなくても大丈夫です。アプリは 11 言語に対応しています。ターミナル派の方は、同じマイナーをコマンド 1 つで起動できます。

**2. 速さと、正直な数字。** GPU アーキテクチャごとに専用の設定が組み込まれており、Pearl ではお使いのカードに合わせてさらに微調整することもできます。変更のたびに、自前の GPU とレンタル GPU で速度を測り直しています。[ハッシュレート表](#gpu-とハッシュレート)には、テストした各カードで LiteMiner が実際に出した結果を載せています。実測値のみで、推定値も水増しもありません。

**3. 欲しかった機能がそろっています。** 今いちばん稼げるコインを採掘し、別のコインのほうが有利になれば自動で切り替えます。ゲームを起動したり、他の用途で GPU を使い始めたりすると、マイナーがそれを察知して負荷を下げ、作業の邪魔をしません。バッテリー駆動中の一時停止、採掘中だけのスリープ防止、GPU の過熱保護、プールやネットワークの障害からの自動復旧など、ほかにも多くの機能があります。どの機能もワンクリックで設定できます。

さらに、気にする必要のないこともあります。

- **GPU の調整は LiteMiner におまかせ。** 目的を選ぶだけで、お使いのカードに合った設定を自動で探します。
  - **利益（アプリでは「最大利益」）：電気代を差し引いて、手元に残るお金が最大。** *ブースト*は電気料金を、*エコ*はコインの価格を考慮しません。*利益*は両方を計算に入れます。 意外に思えるかもしれませんが、*エコ*がいつも最も稼げるモードとは限りません。電気代を差し引いた利益を増やすには、電力効率を少し下げたほうがよいことがよくあります。増えたハッシュレートの収入が、増えた電気代を上回るからです。LiteMiner はお使いのカードのハッシュレートと消費電力をいくつかの設定で実際に測り、最も稼げる設定を使います。6 時間ごとに価格を確認し直し、別の設定のほうが稼げるようになっていれば自動で切り替えます。採掘の費用が収入を上回ると一時停止し、再び利益が出るようになると再開します。入力するのは電気料金だけです。このようなモードを持つマイナーはほとんどありません。
  - **ブースト（「最大ハッシュレート」）：最高のハッシュレート。** 工場出荷時の電力制限の範囲内で、カードの力を引き出します。
  - **エコ（「静かで省エネ」）：ワットあたりのハッシュレートが最大。** カードはより低温で静かに動作します。
  - **どのモードでも、** 設定は小さなステップで変わり、結果を確認しながら、問題の兆しがあればすぐに 1 ステップ戻します。電力制限と電圧が工場出荷時の値を超えることはなく、マイニングが一時停止または停止するとすぐにあなた自身の設定に戻ります。モードを選ばない限りカードの設定はそのままで、お使いのツールでの低電圧化や電力制限もそのまま有効です。現在は NVIDIA GPU に対応しています。
- **3 つの採掘モード:** *最大速度*、*自動*（GPU が空いている間は最大速度で、あなたが使うときは譲る）、*PCを使っていないときだけ*。
- **GPU ごとに 1 プロセス。** カードの障害やドライバーのハングが起きても、再起動するのはそのカードだけで、リグ全体ではありません。
- **カードごとに合ったコイン。** 異なるグラフィックボードを載せた PC では、デスクトップアプリが 2 つのコインを同時に採掘し、それぞれをより稼げるカードに割り当てられます。
- **CPU でも採掘できます:** Monero、QRL、Tari、[その他のコイン](#コインアルゴリズム開発者手数料)を、グラフィックボードと同時でも単独でも採掘できます。*自動*モードでは、PC の使用中は使うスレッドを減らします。
- **止まらないプール接続:** 証明書を検証する TLS、最寄りサーバーの自動選択、最大 8 つの予備プール、TLS が遮断された環境での通常の TCP、SOCKS5 プロキシ、DNS over HTTPS。
- **読み取り専用のローカル API** をダッシュボードやスクリプト向けに用意し、必要に応じて JSON 形式のログも出力します。
- **すべてのシェアを送信前に CPU で検証**するので、GPU の計算ミスがリジェクトされたシェアになることはありません。

## クイックスタート

### Windows

1. [最新リリースをダウンロード](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip)（`LiteMiner-1.0.1-windows-x64-portable.zip`）します。
2. アーカイブを任意のフォルダーに展開します。
3. **`LiteMiner-GUI.exe`** を起動します。あとはセットアップアシスタントが案内します。

または [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-GUI.exe) だけをダウンロードしてください。同じデスクトップアプリを 1 つのファイルにしたもので、展開せずに起動できます。

ターミナル派の方は、`start_LiteMiner_pearl.bat` または `start_LiteMiner_quantus.bat` の先頭にウォレット（別のプールを使う場合はプールも）を入力して実行します。これらのファイルは*ブースト*モードで起動し、Windows が管理者権限を求めます。ファイルの先頭で `OC=off` にすると、カードの設定はそのままです。マイナーを直接起動することもできます。

```bat
LiteMiner.exe -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
LiteMiner.exe -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1 --background
```

PowerShell のコマンド 1 つで、ダウンロード、展開、起動まで行うこともできます。

```powershell
irm https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip -OutFile LiteMiner.zip; Expand-Archive LiteMiner.zip .; .\LiteMiner-1.0.1-windows-x64\LiteMiner-GUI.exe
```

動作環境: Windows 10 または 11（x64）と最新のグラフィックスドライバー。デスクトップアプリには Windows 10 バージョン 1809 以降が必要です。ターミナル版マイナー（`LiteMiner.exe` と `.bat` ファイル）はすべての Windows 10 x64 で動作します。

> [!TIP]
> ウォレットをまだお持ちでない場合は、無料の [Kryptex アカウント](https://www.kryptex.com/register?ref=b629c482)を Pearl、Quantus、Monero、Tari に使えます。ユーザー名（`krxXXXXXX`）をウォレットとして入力すると、Kryptex が BTC または USDT のお好きなほうで支払います。

### Linux

最速の方法: 1 つのコマンドでダウンロード、展開、採掘開始まで行います。`YOUR_WALLET` をご自分のウォレットに置き換えてください（別のプールを使う場合はプールも）。

Pearl:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-1.0.1-linux-x64 && ./LiteMiner -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
```

Quantus:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-1.0.1-linux-x64 && ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1
```

同じフォルダーにデスクトップアプリもあります: `./LiteMiner-GUI`

ディストリビューション別のパッケージ:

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

`liteminer` パッケージにはサーバーやリグ向けのターミナル版マイナーが含まれ、`liteminer-gui` はデスクトップアプリを追加します。マイナーをサービスとして動かすには `sudo systemctl enable --now liteminer@YOUR_USER` を実行します。サービスは `~/.local/share/liteminer/miner.json` を読み込みます。詳しくは `man liteminer` をご覧ください。

動作環境: x86-64。ターミナル版マイナーには glibc 2.28 以降（Ubuntu 20.04、Debian 10、RHEL 8 以降）、デスクトップアプリには 2.34 以降（Ubuntu 22.04、Debian 12、Fedora 35、RHEL 9 以降）が必要です。X11 または Wayland。NVIDIA にはプロプライエタリドライバー（CUDA Toolkit は不要）、AMD には ROCm などの OpenCL ドライバーが必要です。最小構成のシステムやコンテナで TLS のプールに接続するには、`ca-certificates` パッケージも必要です。

### HiveOS

すばやく設定するには、HiveOS アーカイブ内の README.md から PRL または QTC のフライトシートをインポートし、ウォレットを選びます。

HiveOS では Pearl のコインは **PRL**、Quantus は **QUAN** です。HiveOS の QTC は別のコイン (QubitCoin) です。

フライトシートを作成します。**Coin** にはあなたのコイン、**Wallet** にはあなたのウォレット、**Pool** には *Configure in miner*、**Miner** には *Custom* を選びます。次に **Setup Miner Config** をクリックし、以下を入力します。

| 項目 | 値 |
|---|---|
| Miner name | `liteminer` (URL から自動入力) |
| Installation URL | `https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1.tar.gz` |
| Hash algorithm | `pearlhash`, `quantus`, `z0`, `qubitcoin`, `parano1d` または `tenrai` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` または `%WAL%/%WORKER_NAME%` |
| Pool URL | `stratum+ssl://prl.kryptex.network:8048` (Pearl) または `stratum+ssl://qtc.kryptex.network:8049` (Quantus) |
| Pass | `x` |
| Extra config arguments | 任意。例: `--devices 0,2` や `--thermal off` |

フライトシートをリグに適用します。すべての GPU が同じワーカー名で採掘し（Extra config arguments に `--worker-per-gpu` を書くと GPU ごとに別のワーカー `<worker>_gpuN` になります）、Hive には GPU ごとのハッシュレートが表示されます。オーバークロック設定は Hive の OC プロファイルに残り、`--oc` や `--fan-target` を付けない限り LiteMiner は変更しません。ログ: `/var/log/miner/custom/liteminer.log`。コンソール: Hive のシェルで `miner`。使われるのは最初の Pool URL だけです。`stratum+ssl://` も `stratum+tcp://` も付いていないアドレスでは TLS を自動で判別します。Extra config arguments は複数行で書けます。

### Docker と GPU レンタル（Vast.ai、Clore.ai、RunPod などの GPU クラウド）

Docker には、NVIDIA ドライバーと [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) を導入した Linux ホスト（または Docker Desktop と WSL 2 を導入した Windows）が必要です。コンテナが対応するのは NVIDIA の GPU だけです。

```bash
docker run -d --name liteminer --gpus all --restart unless-stopped -v liteminer-data:/data \
  liteminer/liteminer:1.0.1 -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
docker logs -f liteminer
```

オプションの代わりに、コンテナは環境変数 `LITEMINER_ALGORITHM`、`LITEMINER_POOL`、`LITEMINER_WALLET`、`LITEMINER_WORKER`、`LITEMINER_PASSWORD`、`LITEMINER_DEVICES` も受け付けます。`/data` ボリュームは残しておいてください。ログと GPU ごとのチューニング結果が保存されるので、再起動してもチューニングをやり直さずに済みます。`docker stop -t 60 liteminer` を使うと、各 GPU が現在の作業を終えてから停止します。

GPU クラウドでは、`liteminer/liteminer:1.0.1` イメージを選び、テンプレートの環境変数に `LITEMINER_ALGORITHM`、`LITEMINER_POOL`、`LITEMINER_WALLET` を設定します。または、CUDA 入りの任意の Ubuntu イメージ（例: `nvidia/cuda:12.4.1-base-ubuntu22.04`）を選び、次のスクリプトを起動スクリプト（on-start script）に指定します。

```bash
apt-get update && apt-get install -y --no-install-recommends ca-certificates curl
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz -C /opt
cd /opt/LiteMiner-1.0.1-linux-x64 && nohup ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w cloud1 > /var/log/liteminer.log 2>&1 &
```

インスタンスのすべての GPU が採掘します。ログは `tail -f /var/log/liteminer.log` で確認できます。レンタルサーバーは高温で動く設計のことがよくあります。温度をプロバイダーが管理している場合は、`--thermal off` で温度管理をプロバイダーに任せられます。

## ダウンロードとチェックサム

リリース 1.0.1 のすべてのファイルは[リリースページ](https://github.com/liteminergpu/liteminer/releases/latest)にあります。ダウンロードしたファイルを `SHA256SUMS.txt` と照合するには、Windows では `certutil -hashfile ファイル SHA256`、Linux では `sha256sum -c --ignore-missing SHA256SUMS.txt` を実行します。

| プラットフォーム | ファイル | サイズ | SHA-256 | スキャン |
|---|---|---:|---|---|
| Windows x64 (ポータブル版) | [`LiteMiner-1.0.1-windows-x64-portable.zip`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip) | 137.8 MB | <sub>`51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f) |
| Windows x64 (デスクトップアプリのみ) | [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-GUI.exe) | 152.9 MB | <sub>`08e13b9411a4f7176e2d3798488618c0cf6590dfdd724eac0b5c833b7b31b76c`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/08e13b9411a4f7176e2d3798488618c0cf6590dfdd724eac0b5c833b7b31b76c) |
| Linux x64 | [`LiteMiner-1.0.1-linux-x64-portable.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz) | 133.6 MB | <sub>`5a5e1d974837d97f4a2a8904c2c54ac28622c2f941f73da5afc78e5bf9532f1c`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5a5e1d974837d97f4a2a8904c2c54ac28622c2f941f73da5afc78e5bf9532f1c) |
| HiveOS | [`liteminer-1.0.1.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1.tar.gz) | 41.6 MB | <sub>`183766b5482c8e4fcb7a4dea521beac703a6780691fe2ceaca8528c21a0977fe`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/183766b5482c8e4fcb7a4dea521beac703a6780691fe2ceaca8528c21a0977fe) |
| Docker（ビルドコンテキスト） | [`LiteMiner-1.0.1-docker.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-docker.tar.gz) | 41.6 MB | <sub>`6508b79d13b743d5b9cc7554b4f88b661dc707e6db3716c0656e00792248e8f7`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/6508b79d13b743d5b9cc7554b4f88b661dc707e6db3716c0656e00792248e8f7) |
| Debian / Ubuntu (ターミナル版マイナー) | [`liteminer_1.0.1_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer_1.0.1_amd64.deb) | 41.7 MB | <sub>`9f77905d856a70c3194ff069410c5b0273c582ca6b9b7d91bafc2216be77654f`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/9f77905d856a70c3194ff069410c5b0273c582ca6b9b7d91bafc2216be77654f) |
| Debian / Ubuntu (デスクトップアプリ) | [`liteminer-gui_1.0.1_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-gui_1.0.1_amd64.deb) | 50.5 MB | <sub>`5fe506a3491ba01dc5926d66e8d7455ea5f7767c2396d0c3a4d1fab726a62487`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5fe506a3491ba01dc5926d66e8d7455ea5f7767c2396d0c3a4d1fab726a62487) |
| Fedora / RHEL / openSUSE (ターミナル版マイナー) | [`liteminer-1.0.1-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1-1.x86_64.rpm) | 34.8 MB | <sub>`5608e64c48a61bc4a480b51eaebe516e3bb2e1f76d933fe1ee97c53b13f16ef4`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5608e64c48a61bc4a480b51eaebe516e3bb2e1f76d933fe1ee97c53b13f16ef4) |
| Fedora / RHEL / openSUSE (デスクトップアプリ) | [`liteminer-gui-1.0.1-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-gui-1.0.1-1.x86_64.rpm) | 34.2 MB | <sub>`6b210e7279f8115c3db4d17d23868671545c23a6de4b3bb328d0735299b8adb4`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/6b210e7279f8115c3db4d17d23868671545c23a6de4b3bb328d0735299b8adb4) |
| Flatpak（全ディストリビューション） | [`LiteMiner-1.0.1.flatpak`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1.flatpak) | 69.4 MB | <sub>`478b5eb5f711ffe644902546b6ff872d26d5aa6fe90802e41e0059aa6cbdc6c1`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/478b5eb5f711ffe644902546b6ff872d26d5aa6fe90802e41e0059aa6cbdc6c1) |

> [!IMPORTANT]
> ウイルス対策ソフトは、ほとんどのマイナーを「望ましくない可能性のあるプログラム」や「コインマイナー」として検出します。これは特定の脅威ではなくカテゴリによる検出です。そのため、上の表では VirusTotal のレポートを公開しています。LiteMiner はこのページからのみダウンロードし、チェックサムを照合してください。Windows Defender がファイルを削除した場合は、LiteMiner のフォルダーを除外に追加してください。 Windows 11 のスマート アプリ コントロール (Smart App Control) が有効な場合、発行元の署名がないプログラムは LiteMiner も含めてブロックされ、「実行」を選ぶボタンもありません。この場合 LiteMiner はこの機能をオフにしたときだけ動作します (Windows セキュリティ → アプリとブラウザー コントロール)。

## コイン、アルゴリズム、開発者手数料

| コイン | アルゴリズム | NVIDIA（CUDA） | AMD / Intel（OpenCL） | Devfee |
|---|---|---|---|---:|
| [Pearl (PRL)](https://pool.kryptex.com/prl) | Pearl (MatMul PoW: int8, FP8), `-a pearl` | Pascal (GTX 10) 以降<br><sub>PRL（ハードフォーク後）: TITAN V, RTX 20 以降</sub> | 対応 | 2% |
| [Quantus (QTC)](https://pool.kryptex.com/qtc) | QPoW (Poseidon2), `-a quantus` | Maxwell (GTX 900) 以降 | 対応 | 2% |
| [z0 (Z0)](https://miners.science/coin/z0) | QPoW (Poseidon2), `-a z0` | Maxwell (GTX 900) 以降 | 対応 | 2%&nbsp;(QTC) |
| [Qubitcoin (qhash)](https://qtc.luckypool.io/) | qhash (SHA-256 + circuit), `-a qubitcoin` | Maxwell (GTX 900) 以降 | 対応 | 2% |
| [Parano1d (NOID)](https://noid.luckypool.io/) | Poseidon2b, `-a parano1d` | Ampere (RTX 30) 以降, ドライバー 610+ | 非対応 | 2% |
| [Tenrai (TRAI)](https://trai.suprnova.cc/) | TenQ, `-a tenrai` | Maxwell (GTX 900) 以降 | 対応 | 2% |

**CPU での採掘**は、グラフィックボードと同時でも単独でも可能です。デスクトップアプリでは「設定」「マイニング」のスイッチを使います。ターミナルでは、`--cpu` と `--cpu-coin` でグラフィックボードのコインに CPU を加え、`-a` に表の名前を指定すると CPU だけで採掘します。

| コイン | ターミナルでの指定 | 内蔵プール | Devfee |
|---|---|---|---:|
| Monero (XMR) | `monero` | Kryptex: `stratum+ssl://xmr.kryptex.network:8029` <sub>TLS</sub><br>HeroMiners: `stratum+ssl://de.monero.herominers.com:1111` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| QRL | `qrl` | HeroMiners: `stratum+ssl://de.qrl.herominers.com:1166` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Tari (XTM) | `tari-rx` | Kryptex: `stratum+ssl://xtm-rx.kryptex.network:8038` <sub>TLS</sub><br>LuckyPool: `stratum+ssl://eu.lproute.com:9118` <sub>TLS、証明書固定</sub> | 2%&nbsp;(XTM) |
| Epic Cash (EPIC) | `epic` | EpicPool: `stratum+ssl://eu1.epicpool.io:3334` <sub>TLS</sub><br>IniAku: `stratum+ssl://eu.epic.iniaku.my.id:3334` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Zephyr (ZEPH) | `zephyr` | HeroMiners: `stratum+ssl://de.zephyr.herominers.com:1123` <sub>TLS</sub><br>2Miners: `stratum+ssl://zeph.2miners.com:12222` <sub>TLS</sub><br>MiningOcean: `stratum+ssl://de-zephyr.miningocean.org:5442` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Salvium (SAL) | `salvium` | MiningOcean: `stratum+ssl://de-salvium.miningocean.org:8442` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| XDAG | `xdag` | XDAG Miner: `stratum+ssl://equal.xdagminer.com:13003` <sub>TLS、証明書固定</sub> | 2%&nbsp;(XMR) |
| Etica (ETI) | `etica` | XdagReef: `stratum+tcp://mine.xdagreef.org:3101` <sub>TCP のみ</sub> | 2%&nbsp;(XMR) |

デスクトップアプリは、この中で最も収益の高いコインを自動で選べます。XDAG と Etica はほとんど取引されていないため、自動で選ぶことはありません。かっこ内は手数料の採掘に使うコインです。CPU 用のライブラリは RandomX (BSD-3-Clause, © tevador, The Monero Project) です。プログラムに含まれており、CPU での採掘をオンにしたときだけディスクに書き込まれます。ウイルス対策ソフトがそのファイルを削除しても、止まるのは CPU だけで、グラフィックボードは採掘を続けます。

ご要望があったときや、採掘する価値が出てきたときにコインを追加します。追加する価値のある新しいコインがないときは、リストを水増しせず、既存のアルゴリズムをお使いの GPU でより速くすることに取り組みます。

## 対応プール

LiteMiner は、そのコインの Stratum プロトコルに対応したプールであれば、TLS（`stratum+ssl://`、証明書を検証）でも通常の TCP（`stratum+tcp://`）でも利用できます。下のプールはアプリに組み込まれています。アプリは遅延が最も小さいサーバーを選び、別の地域を自動の予備として確保し、ログイン名の形式がそのプールに合っているかを確認します。

| プール | PRL | QTC | Z0 | qhash | NOID | TRAI | ログイン | サーバー数 |
|---|---|---|---|---|---|---|---|---:|
| **[Kryptex](https://pool.kryptex.com/prl)**<br><sub>[登録](https://www.kryptex.com/register?ref=b629c482)</sub> | `stratum+ssl://prl.kryptex.network:8048`<br><sub>TLS, TCP 7048</sub> | `stratum+ssl://qtc.kryptex.network:8049`<br><sub>TLS, TCP 7049</sub> | - | - | - | - | Kryptex アカウントまたはウォレット | 8 |
| **[PearlFortune](https://pearlfortune.org/)** | `stratum+ssl://global.pearlfortune.org:443`<br><sub>TLS、証明書固定</sub> | - | - | - | - | - | ウォレットアドレス | 1 |
| **[LuckyPool](https://pearl.luckypool.io/)** | `stratum+ssl://pearl-eu1.luckypool.io:3360`<br><sub>TLS、証明書固定</sub> | `stratum+ssl://eu.lproute.com:5660`<br><sub>TLS、証明書固定</sub> | - | `stratum+ssl://qtc-eu.lproute.com:8610`<br><sub>TLS、証明書固定</sub> | `stratum+ssl://eu.lproute.com:3338`<br><sub>TLS、証明書固定</sub> | - | ウォレットアドレス | 19 |
| **[F2Pool](https://www.f2pool.com/coin/pearl)**<br><sub>[登録](https://www.f2pool.com/user/signup)</sub> | `stratum+tcp://pearl.f2pool.com:5500`<br><sub>TCP のみ</sub> | `stratum+tcp://qtc.f2pool.com:4500`<br><sub>TCP のみ</sub> | - | - | - | - | プールのアカウント名 | 1 |
| **[HeroMiners](https://pearl.herominers.com/)** | `stratum+ssl://de.pearl.herominers.com:1200`<br><sub>TLS</sub> | `stratum+ssl://de.quantus.herominers.com:1155`<br><sub>TLS</sub> | - | `stratum+ssl://de.qubitcoin.herominers.com:1195`<br><sub>TLS</sub> | `stratum+ssl://de.parano1d.herominers.com:1115`<br><sub>TLS</sub> | - | ウォレットアドレス | 15 |
| **[2Miners](https://2miners.com/prl-mining-pool)** | `stratum+ssl://prl.2miners.com:11818`<br><sub>TLS, TCP 1818</sub> | `stratum+ssl://qtc.2miners.com:13636`<br><sub>TLS, TCP 3636</sub> | - | - | - | - | ウォレットアドレス | 3 |
| **[miners.science](https://miners.science/coin/z0)** | - | - | `stratum+ssl://stratum.miners.science:8845`<br><sub>TLS</sub> | - | - | - | ウォレットアドレス | 5 |
| **[InnovPool](https://z0.innovpool.com/)**<br><sub>[登録](https://z0.innovpool.com/)</sub> | - | - | `stratum+ssl://global.innovpool.com:24143`<br><sub>TLS, TCP 24133</sub> | - | - | `stratum+tcp://global.innovpool.com:24233`<br><sub>TCP のみ</sub> | ウォレットアドレス | 12 |
| **[Suprnova](https://noid.suprnova.cc/)** | - | - | - | - | `stratum+ssl://noid.suprnova.cc:3341`<br><sub>TLS, TCP 3337</sub> | `stratum+ssl://trai.suprnova.cc:8686`<br><sub>TLS, TCP 8684</sub> | ウォレットアドレス | 1 |

ターミナル版マイナーでは、設定ファイルで同じことができます（`LiteMiner --init` で例を作成できます）。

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

`backup_pools` には最大 8 つのプールを指定できます。メインのプールが復旧すると、マイナーは自動でそちらに戻ります。`tcp_fallback` は、TLS でまったく接続できないときにだけ暗号化なしのポートを使います。`proxy` はプールへの接続を SOCKS5 経由にし（ログイン名とパスワードは `LITEMINER_PROXY_USERNAME` と `LITEMINER_PROXY_PASSWORD` で指定）、`doh_url` はプールのアドレスを DNS over HTTPS で解決します。

## CLI オプション

**デスクトップアプリでは、これらはすべてチェックボックスで設定できるので、このセクションは読み飛ばしてかまいません**。以下は、このリリースのプログラム自体から取得した、ターミナル版マイナーの全オプションです。

| オプション | 説明 |
|---|---|
| `-V`, `--version` | バージョンとビルドを表示して終了 |
| `-a`, `--algorithm` `ALGORITHM` | `pearl`（既定）, `quantus` / `qpow` / `qtc`, `z0`, `qubitcoin`, `parano1d`, `tenrai`。CPU: `randomx` (Monero), `qrl`, `tari-rx`, `epic`, `zephyr`, `salvium`, `xdag`, `etica` |
| `--config` `CONFIG` | JSON 設定ファイル（既定: Pearl は `miner.json`、Quantus は `quantus.json`、その他は `z0.json` や `monero.json` のようにコイン名） |
| `-o`, `--pool` `POOL` | ポート付きのプールアドレス: `stratum+ssl://host:port` または `stratum+tcp://host:port` |
| `-u`, `--wallet` `WALLET` | ウォレットアドレスまたはプールのアカウント |
| `-w`, `--worker` `WORKER` | ワーカー名（既定: `rig1`） |
| `-p`, `--password` `PASSWORD` | プールのパスワード（既定: `x`） |
| `--devices` `DEVICES` | `all`（既定: CUDA または Metal の GPU と、OpenCL 対応の NVIDIA 以外の GPU）、またはカンマ区切りの番号 / `opencl:N`。GPU ごとに独立したプロセスで動作 |
| `--list-devices` | GPU と、それぞれが採掘できるコインを一覧表示して終了（`--log-format json` で JSON 形式） |
| `-B`, `--benchmark` | ベンチマーク: プールとウォレットが設定されていればそれを使い、なければオンラインで実行し、必要に応じて自動でオフラインに切り替え |
| `--benchmark-seconds` `BENCHMARK_SECONDS` | GPU の準備後のベンチマーク時間（既定: 900 秒。`0` は停止するまで） |
| `--worker-per-gpu` | 複数の GPU がある場合：プール上で GPU ごとに別のワーカー <worker>_gpuN を使います。既定ではすべての GPU が1つのワーカー名で採掘します |
| `--stop-file` `PATH` | このファイルが作成されたら正常に停止（各 GPU は現在の作業を終えてから停止） |
| `--no-autotune` | 設定ファイルの計算設定を自動調整せずに使用。負荷と VRAM への適応は有効のまま |
| `--autotune` | Pearl 最大速度: 起動時にアーキテクチャ組み込みの設定ではなく、計測で計算設定を選ぶ（最大 4 分、その間は採掘しない）。結果は次回以降の起動用に保存 |
| `--background` | 自動モード: GPU が空いている間は最大速度。ゲームや他の GPU プログラムに譲り、それらが GPU 全体を必要とする間は一時停止 |
| `--idle-only` | PC が使われていない間だけ最大速度（`--idle-seconds` 秒間キーボードとマウスの入力がない状態）。それ以外は一時停止し、プールへの接続は維持。Windows では自動モードと同様に他の GPU プログラムにも譲る |
| `--idle-seconds` `IDLE_SECONDS` | 採掘を始めるまでのキーボードとマウスの無入力時間（秒、10..86400、既定 120）。`--idle-only` を有効にする（`--cpu-mode idle` と併用する場合を除く） |
| `--no-load-pause` | 他のプログラムが GPU に高い負荷をかけても一時停止せず、最低レベルで採掘を続ける。`--idle-only` がなければ `--background` を有効にする |
| `--cpu` | GPU と並行して CPU でも Monero またはほかのコインを採掘（専用のプールとウォレット: `--cpu-pool`、`--cpu-wallet`）。CPU だけで採掘するには `--algorithm randomx` を使用 |
| `--cpu-coin` `COIN` | `--cpu` のコイン: `monero` (既定), `qrl`, `tari-rx`, `epic`, `zephyr`, `salvium`, `xdag`, `etica` |
| `--cpu-pool` `POOL` | `--cpu` 用のそのコインのプール（`stratum+ssl://host:port`） |
| `--cpu-wallet` `WALLET` | `--cpu` 用のそのコインのアドレスまたはプールのアカウント |
| `--cpu-mode` `{auto,full,idle}` | `auto`（既定）: パソコンの使用中や他のプログラムが CPU を必要とする間はスレッドを減らし、全画面ゲーム中はさらに減らします。`full`: 常に全スレッド。`idle`: 誰も使っていない間だけ |
| `--cpu-threads` `N` | CPU の採掘スレッドの最大数（既定: キャッシュに応じて決め、一度だけ測定） |
| `--mine-on-battery` | バッテリー駆動中も採掘を続ける（既定では電源に接続されるまで一時停止。バッテリー駆動ではハッシュレートが大きく下がるのが普通） |
| `--allow-sleep` | 採掘中でもアイドルタイマーによるスリープを許可（既定では GPU の採掘中はスリープしない。画面の消灯は可能） |
| `--oc` `{off,eco,profit,boost}` | GPU のクロックと電力制限: off（既定）は変更しません。eco はワットあたりの最良のハッシュレートを探します（コア電圧、電力制限、コインに不要なクロックを下げる）。profit は動作クロックから下へ設定を測定し、電気代を差し引いて最も稼げる設定で動かします（--power-price。直近 6 時間の価格で 6 時間ごとに確認し、3% 以上良い場合のみ切り替え。どの設定も赤字の間は一時停止）。boost は最高のハッシュレートを探します（効果があり結果が正しい間はコアクロックを上げる）。電力制限と電圧が工場出荷時の値を超えることはありません。現在は NVIDIA のみ。管理者権限（Windows はセッションごとに 1 回確認）または root が必要です。一時停止、減速、終了時に元の設定に戻ります |
| `--oc-replace` | --oc eco、profit または boost と併用: 他のプログラム（MSI Afterburner、HiveOS OC）またはユーザーがクロックや電力制限を変更した GPU では工場出荷時の設定から始めます。指定しない場合はその設定が出発点です。どちらの場合もマイニング停止時にその設定に戻ります |
| `--oc-search-while-drawing` | --oc と併用：別のプログラムが GPU で描画している間（モニター、リモートデスクトップ）も設定を探索します。既定では描画が測定を狂わせるため、終わるまで探索を待ちます |
| `--power-price` `PRICE` | --oc profit と併用：1 kWh あたりの電気料金（--power-currency の通貨）。指定しない場合、profit モードは eco と同様にワットあたりの算力が最も高い設定で動きます |
| `--power-currency` `CODE` | --power-price の通貨（既定は USD。その他は公開されている日次為替レートで換算） |
| `--fan-target` `C` | マイニング中、ファン速度を設定して各 GPU をこの温度付近に保ちます（50..85 C）。熱いとすぐに速く、冷えるとしばらくしてから遅く、目標付近では変更しません。既定ではオフ（ファンはドライバーまたは他のプログラムが制御）。現在は NVIDIA のみ。管理者権限（Windows がセッションごとに 1 回確認）または root が必要です。GPU がマイニングを止めるとファンは元の制御に戻ります。ファンを自ら制御するプログラム（MSI Afterburner）があるとオフになります |
| `--fan-min` `PERCENT` | --fan-target と併用：ファン速度の下限（%）（既定 0：ドライバーが許す最低値） |
| `--oc-reset` | 表示して確認した後、--oc が各 GPU で見つけた設定と失敗記録を消去します。次回の --oc 実行で再び探索します。GPU の設定そのものは変わりません。先にマイニングを停止してください。Linux では --oc と同様に root で実行します |
| `--api-port` `API_PORT` | ローカルの読み取り専用 JSON API のポート（既定値は 4280、使用中なら自動選択） |
| `--api-endpoint-file` `PATH` | ローカル API が使用するポートとセッション ID をこのファイルに書き込む |
| `--api-bind` `API_BIND` | API の待ち受けアドレス: `127.0.0.1`（既定）、`::1`、`localhost` のみ |
| `--no-api` | ローカル JSON API を無効にする（デスクトップアプリはこれを使用） |
| `--thermal` `{auto,custom,off}` | 温度保護: `auto`（既定: どの GPU でもチップが 85 °C を超えると減速、90 °C で一時停止、80 °C を下回ると再開。メモリはドライバーがメモリ温度を報告する場合にその限界値に従う）、`custom`（`--thermal-soft/hard/resume`。指定すると自動で選択）、`off` |
| `--thermal-gpu` `LABEL=SOFT:HARD:RESUME` | 1 枚の GPU のチップ温度の限界値。例: `gpu1=80:88:75`（GPU ごとに繰り返す。`--thermal off` とは併用不可） |
| `--thermal-soft` `THERMAL_SOFT` | 速度を落とすチップ温度（°C） |
| `--thermal-hard` `THERMAL_HARD` | 採掘を一時停止するチップ温度（°C） |
| `--thermal-resume` `THERMAL_RESUME` | 採掘を再開するチップ温度（°C、これを下回ると再開） |
| `--thermal-memory-soft` `THERMAL_MEMORY_SOFT` | 速度を落とすメモリー温度（°C） |
| `--thermal-memory-hard` `THERMAL_MEMORY_HARD` | 採掘を一時停止するメモリー温度（°C） |
| `--thermal-memory-resume` `THERMAL_MEMORY_RESUME` | 採掘を再開するメモリー温度（°C、これを下回ると再開） |
| `-v`, `--verbose` | 動作に関する追加の診断情報を表示 |
| `--no-color` | コンソール出力を色なしにする |
| `--log-file` `LOG_FILE` | logs/liteminer.log - ログファイル（既定はユーザーのランタイムディレクトリ。10 MB で切り替え、3 ファイルを保持） |
| `--no-log-file` | ログファイルを書き込まない |
| `--log-format` `{text,json}` | コンソール出力: `text`（既定）または 1 行に 1 件の JSON レコード（スクリプト向け） |
| `--no-update-check` | 新しいバージョンを確認しない（既定では 3〜4 時間ごとに公開リリースページを読み込む。送信されるのはプログラム名とバージョンだけ） |
| `--no-anonymous-telemetry` | 匿名の使用データを送信しない（既定では 1 日に約 1 回、ハッシュレート、グラフィックボードのモデル、クロック、消費電力、温度、エラーコードをランダムな ID で送信。ウォレット、プール、ワーカー名、コンピューター名は決して送信されない） |
| `--gui` | デスクトップアプリを開く（Windows では `LiteMiner-GUI.exe` でも可） |
| `--init` | すべてのコインの設定例（`miner.example.json`、`quantus.example.json` など）を現在のフォルダーに作成 |
| `--runtime-info` | プログラムの展開済みファイルがあるフォルダーを表示 |
| `--verify-package` | 組み込みのチェックサムでプログラムの全ファイルを検証 |

よく使う例:

```bash
LiteMiner --list-devices                                # LiteMiner が認識している GPU と、各 GPU が採掘できるコイン
LiteMiner -a quantus ... --devices 0,2                  # GPU 0 と 2 だけで採掘
LiteMiner -a pearl ... --background                     # 自動モード: ゲームや他の GPU プログラムに譲る
LiteMiner -a pearl ... --idle-only --idle-seconds 300   # キーボードとマウスの操作が 5 分間ないときだけ採掘
LiteMiner -a quantus ... --thermal-gpu gpu1=78:86:72    # 1 枚のカードに独自の温度制限を設定
LiteMiner -B -a pearl --benchmark-seconds 300           # 5 分間のベンチマーク（ウォレット不要）
LiteMiner -a pearl ... --oc eco                         # ワットあたり最大のハッシュレート（管理者権限が必要）

# GPU と同時に CPU で Monero を採掘
LiteMiner -a pearl ... --cpu --cpu-coin monero --cpu-pool stratum+ssl://xmr.kryptex.network:8029 --cpu-wallet YOUR_XMR_WALLET

# CPU だけで Monero を採掘
LiteMiner -a monero -o stratum+ssl://xmr.kryptex.network:8029 -u YOUR_XMR_WALLET -w rig1
```

## 統計とログ

**コンソール。** 30 秒ごとに、GPU ごとの速度、温度、ファン、消費電力、効率、承認・リジェクトされたシェア、状態の表を表示します。その間はイベントごとに 1 行（新しいジョブ、シェア、再接続、温度保護）を表示します。`--log-format json` を指定すると、代わりに 1 行に 1 件の JSON レコードを出力するので、`jq` やログ収集ツールでそのまま扱えます。

**ログファイル。** ユーザー別のランタイムディレクトリ内の `logs/liteminer.log` です。10 MB でローテーションし、3 ファイルを保持します。`--log-file` で場所を変更し、`--no-log-file` で無効にできます。
同じフォルダーから複数起動すると、各インスタンスは別々の既定ログ（`liteminer.log`、`liteminer-2.log` など）を使います。

**ローカル API。** `127.0.0.1:4280` で動く、読み取り専用の小さな JSON API です。デスクトップアプリが使っており、あなたのスクリプトやダッシュボードからも利用できます。

| エンドポイント | 返す内容 |
|---|---|
| `GET /api/v1/summary` | リグ全体の集計: バージョン、アルゴリズム、稼働時間、状態、合計速度と単位、シェア（承認、リジェクト、保留）、最高温度、消費電力、電力量、プール |
| `GET /api/v1/devices` | 同じ内容を GPU ごとに: 名前、状態、速度、シェア、温度、ファン、消費電力、プール |
| `GET /api/v1/health` | `ok`、`starting`、`degraded`、`down`（`down` のときは HTTP 503）。監視スクリプト向け |
| `GET /api/v1/history` | GPU ごとの直近 1 時間の 5 秒ごとのデータ: 速度、温度、消費電力 |

```bash
curl -s http://127.0.0.1:4280/api/v1/summary
```

```json
{"api_version":1,"product":"LiteMiner","version":"1.0.1","algorithm":"quantus","uptime_seconds":180.4,
 "health":"ok","devices":1,"device_states":{"mining":1},"rate":518.6,"unit":"MH/s","rate_window_seconds":60,
 "shares":{"accepted":2,"rejected":0,"submitted":2,"lost_unacknowledged":0,"discarded_stale":0,"verification_rejected":0,"pending":0},
 "max_temperature_c":64,"power_w":196.0,"pools":["qtc.kryptex.network:8049"]}
```

CLI の既定ポートが使用中の場合は空いているポートを選び、実際の URL をログに記録します。ポートを固定するには `--api-port` を使います。

API はループバックインターフェースでのみ待ち受け（`--api-bind` には `127.0.0.1`、`::1`、`localhost` を指定可能）、DNS リバインディングを防ぐために `Host` ヘッダーを確認し、ウォレット、パスワード、設定値を返すことはありません。**制御用のエンドポイントは意図的に用意していません。** ネットワーク上の何者も、マイナーを停止、再設定、転送することはできません。スクリプトから停止するには `--stop-file パス` を使うか（ファイルが作成されると、各 GPU が現在の作業を終えてからマイナーが終了）、Ctrl+C / SIGINT を送ります。

**HiveOS** は標準のカスタムマイナー統計を通じて、GPU ごとのハッシュレートを受け取ります（PCI バスで対応付け）。温度とファンの情報は Hive 自身が取得します。

**匿名テレメトリー。** LiteMiner は 1 日に約 1 回、またドライバー障害の後や `--oc` が設定を見つけたときに、小さなレポート（最大 32 KB）を 1 件送信します。内容はグラフィックボードのモデル、ハッシュレート、クロック、消費電力、温度、各カードが採掘していた時間、一時停止していた時間、ほかのプログラムと GPU を共有していた時間、ドライバーとシステムのバージョン、プロセッサーのモデル（CPU でマイニングする場合）、リモート デスクトップ経由かバッテリー駆動か、エラーコード、30 日ごとに変わるランダムな ID です。ウォレット、プール、ワーカー名、コンピューター名、ファイルパス、シリアル番号は決して含まれません。サーバーは IP アドレスを保存せず、月末に削除されるハッシュでリクエスト数を数えるだけです。最後のレポートは `anonymous-telemetry-last.json` (`%LOCALAPPDATA%\LiteMiner`, Linux: `~/.cache/LiteMiner`) に残り、内容を確認できます。無効にするには `--no-anonymous-telemetry` を使うか、アプリの「設定」「詳細」でオフにします。プールがプロキシまたは DoH を使う場合は何も送信されません。

## GPU とハッシュレート

LiteMiner 1.0.1 と最近のビルドによる、70 機種の GPU での実際の結果です。`?` はその組み合わせをまだ測定していないことを示し、動作しないという意味ではありません。

#### GeForce と TITAN

| GPU | PRL（現在）, TH/s | PRL（ハードフォーク後）, TH/s | QTC / z0, MH/s | Qubitcoin, GH/s | Parano1d, MH/s | Tenrai, MH/s | 最終テスト |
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

#### マイニング専用カード（CMP、P104）

| GPU | PRL（現在）, TH/s | QTC / z0, MH/s | 最終テスト |
|---|---:|---:|---|
| CMP 90HX | 65.4 | 345.5 | 2026-12 |
| CMP 70HX | 55.2 | 211.8 | 2026-11 |
| CMP 50HX | 43.9 | 371.5 | 2026-11 |
| CMP 40HX | 55.2 | 250.8 | 2026-11 |
| CMP 30HX | 1.16 | 159.0 | 2026-11 |
| P104-100 | 6.17 | 50.2 | 2026-11 |

#### ワークステーションとデータセンター

| GPU | PRL（現在）, TH/s | QTC / z0, MH/s | 最終テスト |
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

| GPU | PRL（現在）, TH/s | PRL（ハードフォーク後）, TH/s | QTC / z0, MH/s | Qubitcoin, GH/s | Tenrai, MH/s | 最終テスト |
|---|---:|---:|---:|---:|---:|---|
| RX 9070 XT | 137.7 | 71.5 | 304.3 | 2.90 | 3.88 | 2026-12 |
| RX 9060 XT | 70.7 | ? | 160.3 | ? | ? | 2026-11 |
| RX 7900 XT | 48.0 | ? | 334.3 | ? | ? | 2026-11 |
| RX 7900 XTX | 59.6 | 19.3 | 396.4 | 3.54 | 4.91 | 2026-12 |
| RX 7800 XT | 31.8 | ? | 235.2 | ? | ? | 2026-11 |

お使いのカードが表にない、またはここより遅い場合は、`LiteMiner -B`（既定で 15 分）を実行して結果を [lmsupp@proton.me](mailto:lmsupp@proton.me) にお送りください。

## LiteMiner のファイルの保存場所

| 内容 | Windows | Linux |
|---|---|---|
| デスクトップアプリの設定 | `%LOCALAPPDATA%\LiteMiner\data` | `~/.local/share/liteminer` |
| ターミナル版マイナーの設定 | 現在のフォルダーの `miner.json`、`quantus.json`、`<coin>.json` | 同上。パッケージ版は `~/.local/share/liteminer` |
| ログ | `%LOCALAPPDATA%\LiteMiner\runtime\logs\liteminer.log` | `~/.cache/LiteMiner/runtime/logs/liteminer.log` |

プログラムはポータブルです。各 EXE には必要なものがすべて含まれており、起動のたびに自身のファイルを検証します。新しいバージョンを別のフォルダーに展開しても設定は引き継がれ、古い展開済みバージョンは自動で削除されます。

## トラブルシューティング

<details>
<summary><b>「No GPU found that LiteMiner can use」（LiteMiner が使える GPU が見つからない）</b></summary>

[NVIDIA](https://www.nvidia.com/Download/index.aspx) または [AMD](https://www.amd.com/en/support) から最新のドライバーをインストールしてください。NVIDIA の場合、Pearl には Pascal（GTX 10）以降（ハードフォーク後は TITAN V、RTX 20 以降）、Quantus には Maxwell（GTX 900）以降が必要です。`LiteMiner --list-devices` で、マイナーが認識している GPU と、各 GPU が採掘できるコインを確認できます。
</details>

<details>
<summary><b>ウイルス対策ソフトが LiteMiner を削除した</b></summary>

多くのウイルス対策ソフトは、特定の脅威ではなくカテゴリによってマイナーを検出します。ファイルを `SHA256SUMS.txt` と「[ダウンロードとチェックサム](#ダウンロードとチェックサム)」の VirusTotal レポートで照合してから、LiteMiner のフォルダーを除外に追加してください。LiteMiner はプログラムファイルを `.liteminer-runtime-v2` に展開します。展開先は `%TEMP%` 内、EXE と同じフォルダー、`%LOCALAPPDATA%` 内の順に試します。それでも起動しない場合は、LiteMiner が試したフォルダーがエラーメッセージに表示されます。それらのフォルダーも除外に追加するか、AppLocker で許可してください。
</details>

<details>
<summary><b>「Already mining in another LiteMiner」（終了コード 8）</b></summary>

1 枚の GPU を同時に使える LiteMiner は 1 つだけです。もう一方のコピー（または独自のマイナーを動かすデスクトップアプリ）を閉じるか、`--devices` で各コピーに別々の GPU を割り当ててください。
</details>

<details>
<summary><b>LiteMiner は採掘しているのに、プールに何も表示されない</b></summary>

プールに新しいワーカーが表示されるのは、最初のシェアが受理されてから 15～20 分後です。遅いカードでは 30 分以上シェアが出ないこともあります。入力したウォレットまたはアカウントそのもののページを開いてください。どんな文字列でもログインとして受け付けるプールがあるため、ウォレットを打ち間違えても採掘は止まりません。アドレスがそのコインのものらしくない場合は、ログに表示されます。まったく接続できない場合はポートを確認してください。`stratum+ssl://` は暗号化ポート、`stratum+tcp://` は暗号化なしのポート用です。どちらも付けなければ LiteMiner が自動で判別します。
</details>

<details>
<summary><b>最小構成の Linux やコンテナで TLS エラーが出る</b></summary>

`ca-certificates` をインストールしてください。LiteMiner はシステムの証明書ストアでプールの証明書を検証し、検証できない接続では採掘しません。
</details>

<details>
<summary><b>HiveOS でマイニングが始まらない</b></summary>

`miner` でコンソールを開くか、`/var/log/miner/custom/liteminer.log` を確認します。フライトシートから作られた引数は `/hive/miners/custom/liteminer/liteminer.args` にあります。よくある原因: Pool URL が別のコインのプール (既知のプールなら LiteMiner はアドレスからコインを判断します)、プールがログインを拒否 (ウォレットまたは `krx...` ログインを確認。メールアドレスのログインには `%WAL%/%WORKER_NAME%` が必要)、リグのメモリ不足 (GPU 1 枚あたり約 200 MB)、ダウンロード失敗後の壊れたコピー (`/hive/miners/custom/custom-get <Installation URL> -f`)、古い HiveOS イメージ (`hive-replace -s -y`)。プールの統計は起動から 15-20 分後に表示されます。ハッシュレートは先に Hive のダッシュボードと `miner` コンソールに表示されます。 「Its mining kernel failed the startup check」: オーバークロックのプロファイルを初期状態に戻してください (別のアルゴリズム向けに調整したものは、ここで計算を誤ることがよくあります)。遅いカードではシェアが見つかるまで 30 分以上かかることがあります (GTX 10 / P104-100 の Pearl)。ウォッチドッグの「シェアなし」再起動をそれより短くしないでください。 カードが熱くなると 85 C から速度を落とし、90 C で一時停止するため、ダッシュボードの値が下がるか 0 になります。Hive の autofan で冷やすか、Hive のファン制御と臨界温度がすでにリグを守っている場合は Extra config に `--thermal off` を追加してください。
</details>

<details>
<summary><b>更新するには？</b></summary>

まず起動中のLiteMinerを終了します。時計の横のLiteMinerアイコンを右クリックして「終了」を選ぶか、ターミナルでCtrl+Cを押してください。次に新しいバージョンをダウンロードして起動します。アプリの設定はユーザーフォルダーに保存されるため、入力し直す必要はありません。起動スクリプトで採掘している場合は、置き換える前に、古い`start_LiteMiner_*`ファイルのウォレットなどの設定を新しいファイルに書き写してください。Linuxのパッケージは、新しいものを上書きインストールしてください。
</details>

<details>
<summary><b>採掘中にゲームがカクつく</b></summary>

アプリで「自動」モード（ターミナルでは `--background`）を選んでください。ゲームに GPU を譲り、ゲームが GPU 全体を必要とする間は一時停止します。「PCを使っていないときだけ」モード（`--idle-only`）は、あなたが PC から離れている間だけ採掘します。Linux 上の AMD カードでは「自動」モードはまだ使えません。代わりに `--idle-only` を使ってください。
</details>

## サポート

ご質問、不具合の報告、ベンチマーク結果はこちらへ: [lmsupp@proton.me](mailto:lmsupp@proton.me)

メッセージでも受け付けています: Telegram [@liteminergpu](https://t.me/liteminergpu) · Discord [liteminer.support](https://discord.com/users/1572214196995624980)

お問い合わせの前に `LiteMiner --list-devices` を実行し、その出力を `logs/liteminer.log` と一緒に添付してください。

## ライセンス

LiteMiner は無料でダウンロードして使えます。上記の 2% の開発者手数料がかかります。ソースコードは公開していません。

採掘は電力を消費します。温度、電気代、お住まいの国の法律に注意してください。LiteMiner は現状のまま提供され、いかなる保証もありません。本プログラムの逆コンパイル、改変、その他これに類する行為は、同梱のサードパーティ製ライブラリを除き、一切禁止します。コンピューターに害を及ぼすおそれのあるプログラム（「ウイルス」）に LiteMiner を組み込んで再配布すること、およびお住まいの国の法律に違反するその他の方法で再配布することを禁止します。暗号資産マイナーのインストールや使用をコンピューターの所有者から許可されていない場合、そのコンピューターで LiteMiner を使用することを禁止します。
