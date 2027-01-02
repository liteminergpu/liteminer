<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <b>Deutsch</b> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.vi.md">Tiếng Việt</a></p>

<p align="center"><img src="assets/banner.png" width="880" alt="LiteMiner. Light, yet fast."></p>

<p align="center"><b>Der einfache Weg, Pearl, Quantus und andere Coins auf NVIDIA- und AMD-GPUs zu minen, und Monero auf dem Prozessor.</b></p>

<p align="center">
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/liteminergpu/liteminer?label=release&color=6b5bff"></a>
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Downloads" src="https://img.shields.io/github/downloads/liteminergpu/liteminer/total?label=downloads&logo=github"></a>
<a href="https://hub.docker.com/r/liteminer/liteminer"><img alt="Docker pulls" src="https://img.shields.io/docker/pulls/liteminer/liteminer?logo=docker&logoColor=white"></a>
<a href="#schnellstart"><img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20HiveOS-0a7bbb"></a>
<a href="#gpus-und-hashrate"><img alt="GPUs" src="https://img.shields.io/badge/GPU-NVIDIA%20%7C%20AMD-76b900?logo=nvidia&logoColor=white"></a>
<a href="#coins-algorithmen-und-entwicklergebühr"><img alt="Coins" src="https://img.shields.io/badge/coins-PRL%20%7C%20QTC%20%7C%20Z0%20%7C%20qhash%20%7C%20NOID%20%7C%20TRAI%20%7C%20XMR-e8a33d"></a>
<a href="#coins-algorithmen-und-entwicklergebühr"><img alt="Dev fee" src="https://img.shields.io/badge/dev%20fee-2%25-555555"></a>
<a href="https://www.virustotal.com/gui/file/51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f"><img alt="VirusTotal" src="https://img.shields.io/badge/VirusTotal-report-394eff?logo=virustotal&logoColor=white"></a>
<a href="#support"><img alt="Support" src="https://img.shields.io/badge/support-lmsupp%40proton.me-6d4aff?logo=protonmail&logoColor=white"></a>
<a href="https://t.me/liteminergpu"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-%40liteminergpu-26A5E4?logo=telegram&logoColor=white"></a>
<a href="https://discord.com/users/1572214196995624980"><img alt="Discord" src="https://img.shields.io/badge/Discord-liteminer.support-5865F2?logo=discord&logoColor=white"></a>
<a href="#lizenz"><img alt="License" src="https://img.shields.io/badge/license-freeware%2C%20closed%20source-lightgrey"></a>
</p>

LiteMiner ist der Miner, den Sie sich schon immer gewünscht haben: aktuelle Algorithmen, abgestimmt auf jede GPU-Architektur, eine komfortable Desktop-App (GUI) oder ein Terminal-Miner (CLI), automatische Coin-Wahl, Reserve-Pools, praktische Tipps und ein gut lesbares Log. Er läuft mit voller Geschwindigkeit auf einem Rig oder arbeitet leise im Hintergrund Ihres Alltags-PCs und überlässt die GPU Spielen und anderen Programmen. Für Windows, Linux und HiveOS.

## Inhalt

- [Screenshots](#screenshots)
- [Das Wichtigste](#das-wichtigste)
- [Schnellstart](#schnellstart): [Windows](#windows) · [Linux](#linux) · [HiveOS](#hiveos) · [Docker und GPU-Miete](#docker-und-gpu-miete-vastai-cloreai-runpod-und-andere-gpu-clouds)
- [Downloads und Prüfsummen](#downloads-und-prüfsummen)
- [Coins, Algorithmen und Entwicklergebühr](#coins-algorithmen-und-entwicklergebühr)
- [Unterstützte Pools](#unterstützte-pools)
- [CLI-Optionen](#cli-optionen)
- [Statistik und Logs](#statistik-und-logs)
- [GPUs und Hashrate](#gpus-und-hashrate)
- [Wo LiteMiner seine Dateien ablegt](#wo-liteminer-seine-dateien-ablegt)
- [Fehlerbehebung](#fehlerbehebung)
- [Support](#support)
- [Lizenz](#lizenz)

## Screenshots

<p align="center"><img src="assets/gui-dashboard-de.png" width="880" alt="Grafische Oberfläche (GUI)"><br><sub>Grafische Oberfläche (GUI)</sub></p>

<p align="center"><img src="assets/cli-rig.png" width="880" alt="Miner in der Konsole (CLI)"><br><sub>Miner in der Konsole (CLI)</sub></p>

<details>
<summary><b>Weitere Screenshots: Einrichtungsassistent und Einstellungen</b></summary>
<br>
<p align="center"><img src="assets/gui-wizard-de.png" width="49%" alt="Einrichtungsassistent"> <img src="assets/gui-settings-de.png" width="49%" alt="Einstellungen: Coins der Grafikkarten"></p>
<p align="center"><img src="assets/gui-processor-de.png" width="49%" alt="Einstellungen: Coins des Prozessors"> <img src="assets/gui-cards-de.png" width="49%" alt="Einstellungen: Takt und Leistung der Grafikkarten"></p>
</details>

## Das Wichtigste

**1. Mit wenigen Klicks loslegen, statt sich durch Dokumentation zu wühlen.** Archiv entpacken, `LiteMiner-GUI` starten und ein paar einfache Fragen beantworten. Der Einrichtungsassistent erklärt, was eine Wallet und ein Pool sind, wählt den nächstgelegenen Pool-Server, prüft Ihre Adresse und startet das Mining, auch wenn Sie noch nie mit Kryptowährungen zu tun hatten. Die App gibt es in 11 Sprachen. Lieber im Terminal? Dort startet derselbe Miner mit einem einzigen Befehl.

**2. Schnell, mit ehrlichen Zahlen.** Jede GPU-Architektur hat eigene, eingebaute Einstellungen, und bei Pearl kann der Miner sie zusätzlich auf Ihre Karte abstimmen. Nach jeder Änderung messen wir die Geschwindigkeit auf eigenen und gemieteten GPUs neu. Die [Hashrate-Tabelle](#gpus-und-hashrate) zeigt, was LiteMiner auf jeder getesteten Karte tatsächlich erreicht hat: nur echte Messungen, keine Schätzungen und kein Aufrunden.

**3. Die Funktionen, die Ihnen gefehlt haben.** Minen Sie den Coin, der gerade mehr einbringt, und wechseln Sie automatisch, sobald ein anderer rentabler wird. Der Miner merkt, wenn Sie ein Spiel starten oder die GPU anderweitig nutzen, und senkt seine Last, damit er nie stört. Pause im Akkubetrieb, Ruhezustand nur während des Minings verhindern, Schutz der GPU vor Überhitzung, selbstständige Erholung nach Pool- und Netzwerkausfällen und vieles mehr. Jede dieser Funktionen lässt sich mit einem Klick einstellen.

Und ein paar Dinge, um die Sie sich nie kümmern müssen:

- **GPU-Tuning, das Ihnen die Arbeit abnimmt.** Wählen Sie ein Ziel, und LiteMiner findet die Einstellungen für Ihre Karte:
  - **Profit (in der App: Maximaler Gewinn): das meiste Geld nach Abzug der Stromkosten.** *Boost* achtet nicht auf den Strompreis, *Eco* nicht auf den Preis des Coins. *Profit* rechnet mit beidem. Es klingt seltsam, aber *Eco* ist nicht immer der einträglichste Modus: Um nach Abzug der Stromkosten mehr zu verdienen, muss man oft etwas Effizienz aufgeben, weil die zusätzliche Hashrate mehr einbringt, als der zusätzliche Strom kostet. LiteMiner misst Hashrate und Verbrauch Ihrer eigenen Karte bei mehreren Einstellungen und nutzt die, die am meisten einbringt. Alle 6 Stunden prüft er die Preise neu und wechselt zu einer anderen Einstellung, wenn diese nun mehr einbringt. Kostet das Mining mehr, als es einbringt, pausiert es und läuft weiter, sobald es sich wieder lohnt. Sie geben nur Ihren Strompreis ein. Einen solchen Modus haben nur wenige Miner.
  - **Boost (Maximale Hashrate): die höchste Hashrate,** die Ihre Karte innerhalb des Leistungslimits ab Werk erreicht.
  - **Eco (Leise und sparsam): die meiste Hashrate pro Watt.** Die Karte läuft kühler und leiser.
  - **In jedem Modus** ändern sich die Einstellungen in kleinen Schritten, die Ergebnisse werden geprüft, und beim ersten Anzeichen eines Problems geht LiteMiner einen Schritt zurück. Leistungslimit und Spannung steigen nie über die Werkswerte, und Ihre eigenen Einstellungen kehren zurück, sobald das Mining pausiert oder stoppt. Solange Sie keinen Modus wählen, bleiben die Einstellungen der Karte unverändert, und Undervolting oder ein Leistungslimit aus Ihrem eigenen Tool funktionieren weiter. Derzeit für NVIDIA-GPUs.
- **Drei Mining-Modi:** *Maximale Geschwindigkeit*; *Automatisch*: volle Geschwindigkeit, solange die GPU frei ist, doch sobald Sie sie brauchen, tritt der Miner zurück; *Nur wenn der Computer nicht benutzt wird*.
- **Ein Prozess pro GPU.** Fällt eine Karte aus oder hängt ihr Treiber, wird nur diese Karte neu gestartet, nicht das ganze Rig.
- **Für jede Karte der passende Coin.** In einem PC mit verschiedenen Grafikkarten kann die Desktop-App zwei Coins gleichzeitig minen, jeden auf den Karten, die damit mehr verdienen.
- **Auch der Prozessor kann minen:** Monero, QRL, Tari und [weitere Coins](#coins-algorithmen-und-entwicklergebühr), neben den Grafikkarten oder allein. Im Modus *Automatisch* nutzt er weniger Threads, während Sie am PC arbeiten.
- **Pools, die weiterlaufen:** TLS mit Zertifikatsprüfung, automatische Wahl des nächstgelegenen Servers, bis zu acht Reserve-Pools, einfaches TCP, wo TLS blockiert ist, SOCKS5-Proxys und DNS over HTTPS.
- **Eine lokale, schreibgeschützte API** für Dashboards und Skripte, auf Wunsch auch Logs im JSON-Format.
- **Jeder Share wird vor dem Senden auf der CPU geprüft**, sodass ein Rechenfehler der GPU nie zu abgelehnten Shares führt.

## Schnellstart

### Windows

1. [Neueste Version herunterladen](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip) (`LiteMiner-1.0.1-windows-x64-portable.zip`).
2. Das Archiv in einen beliebigen Ordner entpacken.
3. **`LiteMiner-GUI.exe`** starten. Durch den Rest führt Sie der Einrichtungsassistent.

Oder laden Sie nur [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-GUI.exe) herunter: dieselbe Desktop-App als eine Datei, sie startet ohne Entpacken.

Lieber im Terminal? Tragen Sie Ihre Wallet (und Ihren Pool, falls Sie einen anderen nutzen) oben in `start_LiteMiner_pearl.bat` oder `start_LiteMiner_quantus.bat` ein und starten Sie die Datei. Diese Dateien starten im Modus *Boost*, und Windows fragt nach Administratorrechten; mit `OC=off` oben in der Datei bleiben die Einstellungen der Karte unverändert. Oder starten Sie den Miner direkt:

```bat
LiteMiner.exe -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
LiteMiner.exe -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1 --background
```

Oder mit einem einzigen PowerShell-Befehl herunterladen, entpacken und starten:

```powershell
irm https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip -OutFile LiteMiner.zip; Expand-Archive LiteMiner.zip .; .\LiteMiner-1.0.1-windows-x64\LiteMiner-GUI.exe
```

Voraussetzungen: Windows 10 oder 11 (x64) und ein aktueller Grafiktreiber. Die Desktop-App braucht Windows 10 ab Version 1809; der Terminal-Miner (`LiteMiner.exe` und die `.bat`-Dateien) läuft auf jedem Windows 10 x64.

> [!TIP]
> Noch keine Wallet? Ein kostenloses [Kryptex-Konto](https://www.kryptex.com/register?ref=b629c482) funktioniert für Pearl, Quantus, Monero und Tari: Geben Sie den Benutzernamen (`krxXXXXXX`) als Wallet ein, und Kryptex zahlt nach Ihrer Wahl in BTC oder USDT aus.

### Linux

Der schnellste Weg: Ein Befehl lädt herunter, entpackt und startet das Mining. Ersetzen Sie `YOUR_WALLET` durch Ihre Wallet (und den Pool, falls Sie einen anderen nutzen):

Pearl:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-1.0.1-linux-x64 && ./LiteMiner -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
```

Quantus:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-1.0.1-linux-x64 && ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1
```

Im selben Ordner liegt die Desktop-App: `./LiteMiner-GUI`.

Pakete für verschiedene Distributionen:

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

Das Paket `liteminer` enthält den Terminal-Miner für Server und Rigs; `liteminer-gui` fügt die Desktop-App hinzu. Um den Miner als Dienst zu betreiben, verwenden Sie `sudo systemctl enable --now liteminer@YOUR_USER`; der Dienst liest `~/.local/share/liteminer/miner.json`. Weitere Details: `man liteminer`.

Voraussetzungen: x86-64; glibc 2.28 oder neuer für den Terminal-Miner (Ubuntu 20.04, Debian 10, RHEL 8 oder neuer) und 2.34 oder neuer für die Desktop-App (Ubuntu 22.04, Debian 12, Fedora 35, RHEL 9 oder neuer); X11 oder Wayland. NVIDIA braucht den proprietären Treiber (das CUDA Toolkit ist nicht nötig), AMD einen OpenCL-Treiber wie ROCm. Minimale Systeme und Container benötigen für TLS-Pools außerdem das Paket `ca-certificates`.

### HiveOS

Für eine schnelle Einrichtung importieren Sie das PRL- oder QTC-Flight-Sheet aus der README.md im HiveOS-Archiv und wählen Ihre Wallet.

In HiveOS ist Pearl der Coin **PRL** und Quantus **QUAN**: Das Kürzel QTC gehört dort zu einem anderen Coin (QubitCoin).

Legen Sie ein Flight Sheet an: **Coin**: Ihr Coin, **Wallet**: Ihre Wallet, **Pool**: *Configure in miner*, **Miner**: *Custom*. Klicken Sie dann auf **Setup Miner Config** und tragen Sie ein:

| Feld | Wert |
|---|---|
| Miner name | `liteminer` (wird aus der URL übernommen) |
| Installation URL | `https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1.tar.gz` |
| Hash algorithm | `pearlhash`, `quantus`, `z0`, `qubitcoin`, `parano1d` oder `tenrai` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` oder `%WAL%/%WORKER_NAME%` |
| Pool URL | `stratum+ssl://prl.kryptex.network:8048` (Pearl) oder `stratum+ssl://qtc.kryptex.network:8049` (Quantus) |
| Pass | `x` |
| Extra config arguments | optional, zum Beispiel `--devices 0,2` oder `--thermal off` |

Wenden Sie das Flight Sheet auf das Rig an. Alle GPUs minen unter Ihrem Worker-Namen (mit `--worker-per-gpu` in Extra config arguments bekommt jede einen eigenen Worker `<worker>_gpuN`), Hive zeigt die Hashrate jeder GPU, und das Overclocking bleibt in Ihrem Hive-OC-Profil: Ohne `--oc` oder `--fan-target` rührt LiteMiner es nicht an. Log: `/var/log/miner/custom/liteminer.log`; Konsole: `miner` in der Hive-Shell. Nur die erste Pool URL wird verwendet; bei einer Adresse ohne `stratum+ssl://` oder `stratum+tcp://` wird TLS automatisch erkannt. Extra config arguments dürfen mehrere Zeilen umfassen.

### Docker und GPU-Miete (Vast.ai, Clore.ai, RunPod und andere GPU-Clouds)

Docker braucht einen Linux-Host (oder Windows mit Docker Desktop und WSL 2) mit dem NVIDIA-Treiber und dem [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html). Der Container unterstützt nur NVIDIA-GPUs.

```bash
docker run -d --name liteminer --gpus all --restart unless-stopped -v liteminer-data:/data \
  liteminer/liteminer:1.0.1 -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
docker logs -f liteminer
```

Statt Optionen nimmt der Container auch die Umgebungsvariablen `LITEMINER_ALGORITHM`, `LITEMINER_POOL`, `LITEMINER_WALLET`, `LITEMINER_WORKER`, `LITEMINER_PASSWORD` und `LITEMINER_DEVICES` an. Behalten Sie das Volume `/data`: Es enthält die Logs und die Abstimmungsergebnisse jeder GPU, sodass nach einem Neustart nicht erneut abgestimmt wird. `docker stop -t 60 liteminer` lässt jede GPU ihre aktuelle Arbeit beenden.

Wählen Sie in einer GPU-Cloud das Image `liteminer/liteminer:1.0.1` und setzen Sie `LITEMINER_ALGORITHM`, `LITEMINER_POOL` und `LITEMINER_WALLET` in den Umgebungsvariablen der Vorlage. Oder nehmen Sie ein beliebiges Ubuntu-Image mit CUDA (zum Beispiel `nvidia/cuda:12.4.1-base-ubuntu22.04`) und verwenden Sie dies als Startskript (on-start script):

```bash
apt-get update && apt-get install -y --no-install-recommends ca-certificates curl
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz -C /opt
cd /opt/LiteMiner-1.0.1-linux-x64 && nohup ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w cloud1 > /var/log/liteminer.log 2>&1 &
```

Alle GPUs der Instanz minen. Das Log verfolgen Sie mit `tail -f /var/log/liteminer.log`. Gemietete Server laufen oft absichtlich heiß: Wenn der Anbieter die Temperaturen steuert, überlässt `--thermal off` sie ihm.

## Downloads und Prüfsummen

Alle Dateien der Version 1.0.1 finden Sie auf der [Release-Seite](https://github.com/liteminergpu/liteminer/releases/latest). Um einen Download mit `SHA256SUMS.txt` abzugleichen, führen Sie unter Windows `certutil -hashfile DATEI SHA256` oder unter Linux `sha256sum -c --ignore-missing SHA256SUMS.txt` aus.

| Plattform | Datei | Größe | SHA-256 | Prüfung |
|---|---|---:|---|---|
| Windows x64 (portabel) | [`LiteMiner-1.0.1-windows-x64-portable.zip`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip) | 137.8 MB | <sub>`51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f) |
| Windows x64 (nur Desktop-App) | [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-GUI.exe) | 152.9 MB | <sub>`08e13b9411a4f7176e2d3798488618c0cf6590dfdd724eac0b5c833b7b31b76c`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/08e13b9411a4f7176e2d3798488618c0cf6590dfdd724eac0b5c833b7b31b76c) |
| Linux x64 | [`LiteMiner-1.0.1-linux-x64-portable.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz) | 133.6 MB | <sub>`5a5e1d974837d97f4a2a8904c2c54ac28622c2f941f73da5afc78e5bf9532f1c`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5a5e1d974837d97f4a2a8904c2c54ac28622c2f941f73da5afc78e5bf9532f1c) |
| HiveOS | [`liteminer-1.0.1.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1.tar.gz) | 41.6 MB | <sub>`183766b5482c8e4fcb7a4dea521beac703a6780691fe2ceaca8528c21a0977fe`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/183766b5482c8e4fcb7a4dea521beac703a6780691fe2ceaca8528c21a0977fe) |
| Docker (Build-Kontext) | [`LiteMiner-1.0.1-docker.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-docker.tar.gz) | 41.6 MB | <sub>`6508b79d13b743d5b9cc7554b4f88b661dc707e6db3716c0656e00792248e8f7`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/6508b79d13b743d5b9cc7554b4f88b661dc707e6db3716c0656e00792248e8f7) |
| Debian / Ubuntu (Terminal-Miner) | [`liteminer_1.0.1_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer_1.0.1_amd64.deb) | 41.7 MB | <sub>`9f77905d856a70c3194ff069410c5b0273c582ca6b9b7d91bafc2216be77654f`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/9f77905d856a70c3194ff069410c5b0273c582ca6b9b7d91bafc2216be77654f) |
| Debian / Ubuntu (Desktop-App) | [`liteminer-gui_1.0.1_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-gui_1.0.1_amd64.deb) | 50.5 MB | <sub>`5fe506a3491ba01dc5926d66e8d7455ea5f7767c2396d0c3a4d1fab726a62487`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5fe506a3491ba01dc5926d66e8d7455ea5f7767c2396d0c3a4d1fab726a62487) |
| Fedora / RHEL / openSUSE (Terminal-Miner) | [`liteminer-1.0.1-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1-1.x86_64.rpm) | 34.8 MB | <sub>`5608e64c48a61bc4a480b51eaebe516e3bb2e1f76d933fe1ee97c53b13f16ef4`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5608e64c48a61bc4a480b51eaebe516e3bb2e1f76d933fe1ee97c53b13f16ef4) |
| Fedora / RHEL / openSUSE (Desktop-App) | [`liteminer-gui-1.0.1-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-gui-1.0.1-1.x86_64.rpm) | 34.2 MB | <sub>`6b210e7279f8115c3db4d17d23868671545c23a6de4b3bb328d0735299b8adb4`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/6b210e7279f8115c3db4d17d23868671545c23a6de4b3bb328d0735299b8adb4) |
| Flatpak (jede Distribution) | [`LiteMiner-1.0.1.flatpak`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1.flatpak) | 69.4 MB | <sub>`478b5eb5f711ffe644902546b6ff872d26d5aa6fe90802e41e0059aa6cbdc6c1`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/478b5eb5f711ffe644902546b6ff872d26d5aa6fe90802e41e0059aa6cbdc6c1) |

> [!IMPORTANT]
> Virenscanner melden fast jeden Miner als „potenziell unerwünschtes Programm“ oder „Coin-Miner“. Das ist eine Kategorie, keine konkrete Bedrohung, deshalb sind die VirusTotal-Berichte oben offen verlinkt. Laden Sie LiteMiner nur von dieser Seite herunter und vergleichen Sie die Prüfsumme. Wenn Windows Defender die Datei entfernt, fügen Sie den LiteMiner-Ordner seinen Ausschlüssen hinzu. Die intelligente App-Steuerung (Smart App Control) von Windows 11 blockiert, wenn sie aktiv ist, Programme ohne Herausgebersignatur, auch LiteMiner, und bietet keine Schaltfläche „Trotzdem ausführen“; LiteMiner läuft dann nur mit ausgeschalteter Funktion (Windows-Sicherheit → App- und Browsersteuerung).

## Coins, Algorithmen und Entwicklergebühr

| Coin | Algorithmus | NVIDIA (CUDA) | AMD / Intel (OpenCL) | Devfee |
|---|---|---|---|---:|
| [Pearl (PRL)](https://pool.kryptex.com/prl) | Pearl (MatMul PoW: int8, FP8), `-a pearl` | Pascal (GTX 10) und neuer<br><sub>PRL nach dem Hard Fork: TITAN V, RTX 20 und neuer</sub> | ja | 2% |
| [Quantus (QTC)](https://pool.kryptex.com/qtc) | QPoW (Poseidon2), `-a quantus` | Maxwell (GTX 900) und neuer | ja | 2% |
| [z0 (Z0)](https://miners.science/coin/z0) | QPoW (Poseidon2), `-a z0` | Maxwell (GTX 900) und neuer | ja | 2%&nbsp;(QTC) |
| [Qubitcoin (qhash)](https://qtc.luckypool.io/) | qhash (SHA-256 + circuit), `-a qubitcoin` | Maxwell (GTX 900) und neuer | ja | 2% |
| [Parano1d (NOID)](https://noid.luckypool.io/) | Poseidon2b, `-a parano1d` | Ampere (RTX 30) und neuer, Treiber 610+ | nein | 2% |
| [Tenrai (TRAI)](https://trai.suprnova.cc/) | TenQ, `-a tenrai` | Maxwell (GTX 900) und neuer | ja | 2% |

**Auf dem Prozessor**, neben den Grafikkarten oder allein: ein Schalter in der Desktop-App unter Einstellungen, Miner-Einstellungen. Im Terminal nimmt `--cpu` mit `--cpu-coin` den Prozessor zu einem Coin der Grafikkarten hinzu; `-a` mit dem Namen aus der Tabelle mint nur auf dem Prozessor.

| Coin | Im Terminal | Eingebaute Pools | Devfee |
|---|---|---|---:|
| Monero (XMR) | `monero` | Kryptex: `stratum+ssl://xmr.kryptex.network:8029` <sub>TLS</sub><br>HeroMiners: `stratum+ssl://de.monero.herominers.com:1111` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| QRL | `qrl` | HeroMiners: `stratum+ssl://de.qrl.herominers.com:1166` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Tari (XTM) | `tari-rx` | Kryptex: `stratum+ssl://xtm-rx.kryptex.network:8038` <sub>TLS</sub><br>LuckyPool: `stratum+ssl://eu.lproute.com:9118` <sub>TLS, festes Zertifikat</sub> | 2%&nbsp;(XTM) |
| Epic Cash (EPIC) | `epic` | EpicPool: `stratum+ssl://eu1.epicpool.io:3334` <sub>TLS</sub><br>IniAku: `stratum+ssl://eu.epic.iniaku.my.id:3334` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Zephyr (ZEPH) | `zephyr` | HeroMiners: `stratum+ssl://de.zephyr.herominers.com:1123` <sub>TLS</sub><br>2Miners: `stratum+ssl://zeph.2miners.com:12222` <sub>TLS</sub><br>MiningOcean: `stratum+ssl://de-zephyr.miningocean.org:5442` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Salvium (SAL) | `salvium` | MiningOcean: `stratum+ssl://de-salvium.miningocean.org:8442` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| XDAG | `xdag` | XDAG Miner: `stratum+ssl://equal.xdagminer.com:13003` <sub>TLS, festes Zertifikat</sub> | 2%&nbsp;(XMR) |
| Etica (ETI) | `etica` | XdagReef: `stratum+tcp://mine.xdagreef.org:3101` <sub>nur TCP</sub> | 2%&nbsp;(XMR) |

Die Desktop-App kann den rentabelsten dieser Coins selbst wählen; XDAG und Etica wählt sie nie, weil sie kaum gehandelt werden. In Klammern steht der Coin, in dem die Gebühr gemint wird. Die Bibliothek für den Prozessor ist RandomX (BSD-3-Clause, © tevador, The Monero Project); sie steckt im Programm und wird erst auf die Festplatte geschrieben, wenn Sie das Mining auf dem Prozessor einschalten. Entfernt der Virenscanner diese Datei, stoppt nur der Prozessor; die Grafikkarten minen weiter.

Wir nehmen einen Coin auf, wenn Sie danach fragen oder wenn sich sein Mining lohnt. Gibt es nichts Neues, das sich lohnt, blähen wir die Liste nicht auf, sondern machen die vorhandenen Algorithmen auf Ihrer GPU schneller.

## Unterstützte Pools

LiteMiner arbeitet mit jedem Pool, der das Stratum-Protokoll des Coins unterstützt, über TLS (`stratum+ssl://`, mit Zertifikatsprüfung) oder einfaches TCP (`stratum+tcp://`). Die Pools unten sind in die App eingebaut: Sie wählt den Server mit der geringsten Latenz, hält eine andere Region als automatische Reserve bereit und prüft, ob Ihr Login das richtige Format für den Pool hat.

| Pool | PRL | QTC | Z0 | qhash | NOID | TRAI | Login | Server |
|---|---|---|---|---|---|---|---|---:|
| **[Kryptex](https://pool.kryptex.com/prl)**<br><sub>[registrieren](https://www.kryptex.com/register?ref=b629c482)</sub> | `stratum+ssl://prl.kryptex.network:8048`<br><sub>TLS, TCP 7048</sub> | `stratum+ssl://qtc.kryptex.network:8049`<br><sub>TLS, TCP 7049</sub> | - | - | - | - | Kryptex-Konto oder Wallet | 8 |
| **[PearlFortune](https://pearlfortune.org/)** | `stratum+ssl://global.pearlfortune.org:443`<br><sub>TLS, festes Zertifikat</sub> | - | - | - | - | - | Wallet-Adresse | 1 |
| **[LuckyPool](https://pearl.luckypool.io/)** | `stratum+ssl://pearl-eu1.luckypool.io:3360`<br><sub>TLS, festes Zertifikat</sub> | `stratum+ssl://eu.lproute.com:5660`<br><sub>TLS, festes Zertifikat</sub> | - | `stratum+ssl://qtc-eu.lproute.com:8610`<br><sub>TLS, festes Zertifikat</sub> | `stratum+ssl://eu.lproute.com:3338`<br><sub>TLS, festes Zertifikat</sub> | - | Wallet-Adresse | 19 |
| **[F2Pool](https://www.f2pool.com/coin/pearl)**<br><sub>[registrieren](https://www.f2pool.com/user/signup)</sub> | `stratum+tcp://pearl.f2pool.com:5500`<br><sub>nur TCP</sub> | `stratum+tcp://qtc.f2pool.com:4500`<br><sub>nur TCP</sub> | - | - | - | - | Name des Pool-Kontos | 1 |
| **[HeroMiners](https://pearl.herominers.com/)** | `stratum+ssl://de.pearl.herominers.com:1200`<br><sub>TLS</sub> | `stratum+ssl://de.quantus.herominers.com:1155`<br><sub>TLS</sub> | - | `stratum+ssl://de.qubitcoin.herominers.com:1195`<br><sub>TLS</sub> | `stratum+ssl://de.parano1d.herominers.com:1115`<br><sub>TLS</sub> | - | Wallet-Adresse | 15 |
| **[2Miners](https://2miners.com/prl-mining-pool)** | `stratum+ssl://prl.2miners.com:11818`<br><sub>TLS, TCP 1818</sub> | `stratum+ssl://qtc.2miners.com:13636`<br><sub>TLS, TCP 3636</sub> | - | - | - | - | Wallet-Adresse | 3 |
| **[miners.science](https://miners.science/coin/z0)** | - | - | `stratum+ssl://stratum.miners.science:8845`<br><sub>TLS</sub> | - | - | - | Wallet-Adresse | 5 |
| **[InnovPool](https://z0.innovpool.com/)**<br><sub>[registrieren](https://z0.innovpool.com/)</sub> | - | - | `stratum+ssl://global.innovpool.com:24143`<br><sub>TLS, TCP 24133</sub> | - | - | `stratum+tcp://global.innovpool.com:24233`<br><sub>nur TCP</sub> | Wallet-Adresse | 12 |
| **[Suprnova](https://noid.suprnova.cc/)** | - | - | - | - | `stratum+ssl://noid.suprnova.cc:3341`<br><sub>TLS, TCP 3337</sub> | `stratum+ssl://trai.suprnova.cc:8686`<br><sub>TLS, TCP 8684</sub> | Wallet-Adresse | 1 |

Der Terminal-Miner bietet dasselbe in seiner Konfigurationsdatei (`LiteMiner --init` legt ein Beispiel an):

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

`backup_pools` fasst bis zu acht Pools; der Miner kehrt von selbst zum Haupt-Pool zurück, sobald dieser wieder funktioniert. `tcp_fallback` nutzt den unverschlüsselten Port nur, wenn TLS überhaupt keine Verbindung herstellen kann. `proxy` leitet die Pool-Verbindung über SOCKS5 (Benutzername und Passwort in `LITEMINER_PROXY_USERNAME` und `LITEMINER_PROXY_PASSWORD`), und `doh_url` löst die Pool-Adresse über DNS over HTTPS auf.

## CLI-Optionen

**In der Desktop-App lässt sich all das per Häkchen einstellen, Sie können diesen Abschnitt also überspringen.** Für das Terminal finden Sie hier alle Optionen des Miners, direkt aus dem Programm dieser Version übernommen:

| Option | Beschreibung |
|---|---|
| `-V`, `--version` | Version und Build anzeigen, dann beenden |
| `-a`, `--algorithm` `ALGORITHM` | `pearl` (Standard), `quantus` / `qpow` / `qtc`, `z0`, `qubitcoin`, `parano1d`, `tenrai`; auf dem Prozessor: `randomx` (Monero), `qrl`, `tari-rx`, `epic`, `zephyr`, `salvium`, `xdag`, `etica` |
| `--config` `CONFIG` | JSON-Konfigurationsdatei (Standard: `miner.json` für Pearl, `quantus.json` für Quantus, sonst der Name des Coins, etwa `z0.json` oder `monero.json`) |
| `-o`, `--pool` `POOL` | Pool-Adresse mit Port: `stratum+ssl://host:port` oder `stratum+tcp://host:port` |
| `-u`, `--wallet` `WALLET` | Wallet-Adresse oder Pool-Konto |
| `-w`, `--worker` `WORKER` | Worker-Name (Standard: `rig1`) |
| `-p`, `--password` `PASSWORD` | Pool-Passwort (Standard: `x`) |
| `--devices` `DEVICES` | `all` (Standard: GPUs mit CUDA oder Metal sowie Nicht-NVIDIA-GPUs mit OpenCL) oder kommagetrennte Nummern / `opencl:N`; jede GPU läuft in einem eigenen, isolierten Prozess |
| `--list-devices` | GPUs und die Coins, die jede davon minen kann, auflisten und beenden (mit `--log-format json` als JSON) |
| `-B`, `--benchmark` | Benchmark: auf Ihrem Pool und Ihrer Wallet, wenn sie angegeben sind, sonst online mit automatischem Wechsel in den Offline-Modus |
| `--benchmark-seconds` `BENCHMARK_SECONDS` | Dauer des Benchmarks nach der Vorbereitung der GPUs (Standard: 900 Sekunden; `0`: bis zum Stoppen) |
| `--worker-per-gpu` | bei mehreren GPUs: ein eigener Worker im Pool für jede, mit dem Namen <worker>_gpuN; standardmäßig minen alle GPUs unter einem Namen |
| `--stop-file` `PATH` | sauber anhalten (jede GPU beendet ihre aktuelle Arbeit), sobald diese Datei existiert |
| `--no-autotune` | Recheneinstellungen aus der Konfiguration ohne automatische Abstimmung verwenden; die Anpassung an Last und VRAM bleibt aktiv |
| `--autotune` | Pearl mit voller Geschwindigkeit: beim Start die Recheneinstellungen per Messung wählen (bis zu 4 Min. ohne Mining) statt der eingebauten für die Architektur; das Ergebnis wird für spätere Starts gespeichert |
| `--background` | automatischer Modus: volle Geschwindigkeit, solange die GPU frei ist; macht Spielen und anderen GPU-Programmen Platz und pausiert, solange sie die ganze Karte brauchen |
| `--idle-only` | volle Geschwindigkeit nur, solange niemand den Computer benutzt (keine Tastatur- oder Mauseingabe für `--idle-seconds`); sonst pausiert, die Pool-Verbindung bleibt bestehen; unter Windows macht es wie der automatische Modus auch anderen GPU-Programmen Platz |
| `--idle-seconds` `IDLE_SECONDS` | Sekunden ohne Tastatur- und Mauseingabe, bevor das Mining beginnt (10..86400, Standard: 120); aktiviert `--idle-only`, außer mit `--cpu-mode idle` |
| `--no-load-pause` | nicht pausieren, wenn andere Programme die GPU stark auslasten, sondern auf der niedrigsten Stufe weiter minen; aktiviert `--background`, sofern `--idle-only` nicht angegeben ist |
| `--cpu` | zusätzlich Monero oder einen anderen Coin auf dem Prozessor minen, neben den Grafikkarten, mit eigenem Pool und eigener Wallet (`--cpu-pool`, `--cpu-wallet`); nur auf dem Prozessor: `--algorithm randomx` |
| `--cpu-coin` `COIN` | Coin für `--cpu`: `monero` (Standard), `qrl`, `tari-rx`, `epic`, `zephyr`, `salvium`, `xdag`, `etica` |
| `--cpu-pool` `POOL` | Pool dieses Coins für `--cpu` (`stratum+ssl://host:port`) |
| `--cpu-wallet` `WALLET` | Adresse dieses Coins oder Pool-Konto für `--cpu` |
| `--cpu-mode` `{auto,full,idle}` | `auto` (Standard): weniger Threads, solange Sie den Computer benutzen oder Programme den Prozessor brauchen, am wenigsten neben einem Vollbildspiel; `full`: immer alle Threads; `idle`: nur, solange niemand den Computer benutzt |
| `--cpu-threads` `N` | höchste Zahl der Mining-Threads auf dem Prozessor (Standard: nach seinen Caches, einmal gemessen) |
| `--mine-on-battery` | auch im Akkubetrieb weiter minen (Standard: Pause bis zum Netzbetrieb; im Akkubetrieb ist die Hashrate meist deutlich niedriger) |
| `--allow-sleep` | dem Computer erlauben, beim Mining nach dem Leerlauftimer in den Ruhezustand zu gehen (Standard: er bleibt wach, solange eine GPU mint; der Bildschirm kann sich trotzdem abschalten) |
| `--oc` `{off,eco,profit,boost}` | GPU-Takte und Leistungslimit: off (Standard) lässt sie unverändert; eco sucht die beste Hashrate pro Watt (niedrigere Kernspannung, Leistungslimit und die Takte, die die Coin nicht braucht); profit misst Einstellungen vom Arbeitstakt abwärts und nutzt die, die nach Abzug des Stroms am meisten einbringt (--power-price; Prüfung alle 6 Stunden anhand der Preise der letzten 6 Stunden, Wechsel nur bei mindestens 3 % mehr; Pause, solange jede Einstellung Verlust macht); boost sucht die höchste Hashrate (höherer Kerntakt, solange es sich lohnt und die Ergebnisse korrekt bleiben). Leistungslimit und Spannung steigen nie über die Werkswerte. Vorerst nur NVIDIA; erfordert Administratorrechte (Windows fragt einmal pro Sitzung) oder root. Die ursprünglichen Einstellungen kehren bei Pause, Drosselung und Beenden zurück |
| `--oc-replace` | mit --oc eco, profit oder boost: bei GPUs, deren Takte oder Leistungslimit ein anderes Programm (MSI Afterburner, HiveOS-OC) oder der Benutzer geändert hat, mit den Werkseinstellungen beginnen; ohne diese Option sind diese Einstellungen der Ausgangspunkt. In jedem Fall kehren sie zurück, wenn das Mining stoppt |
| `--oc-search-while-drawing` | mit --oc: die Einstellungen auch suchen, während ein anderes Programm auf der GPU zeichnet (ein Monitor, ein Remote-Desktop); standardmäßig wartet die Suche, bis das endet, da das Zeichnen ihre Messungen verfälscht |
| `--power-price` `PRICE` | mit --oc profit: der Strompreis pro kWh (in --power-currency); ohne ihn nutzt der Modus profit die Einstellung mit der höchsten Hashrate pro Watt, wie eco |
| `--power-currency` `CODE` | die Währung von --power-price (Standard USD; andere über öffentliche tägliche Wechselkurse) |
| `--fan-target` `C` | jede GPU beim Mining nahe dieser Temperatur halten (50..85 C), indem die Lüfterdrehzahl gesetzt wird: wärmer - sofort schneller, kühler - nach einer Weile langsamer, nahe am Ziel keine Änderung. Standardmäßig aus (Treiber oder ein anderes Programm steuert die Lüfter). Vorerst nur NVIDIA; Administratorrechte (Windows fragt einmal pro Sitzung) oder root. Die Lüfter kehren zur vorherigen Steuerung zurück, wenn die GPU aufhört zu minen; ein Programm, das die Lüfter selbst steuert (MSI Afterburner), schaltet es ab |
| `--fan-min` `PERCENT` | mit --fan-target: die niedrigste Lüfterdrehzahl in Prozent (Standard 0: die niedrigste, die der Treiber erlaubt) |
| `--oc-reset` | die von --oc gefundenen Einstellungen und seine Fehlereinträge auf allen GPUs vergessen, nachdem sie angezeigt wurden und nachgefragt wurde; der nächste --oc-Lauf sucht erneut. Die GPU-Einstellungen selbst ändern sich nicht. Zuerst das Mining stoppen; unter Linux als root ausführen, wie --oc |
| `--api-port` `API_PORT` | Port der lokalen, schreibgeschützten JSON-API (Standard 4280, automatisch falls belegt) |
| `--api-endpoint-file` `PATH` | Port der lokalen API und Sitzungs-ID in diese Datei schreiben |
| `--api-bind` `API_BIND` | Adresse der API: nur `127.0.0.1` (Standard), `::1` oder `localhost` |
| `--no-api` | lokale JSON-API abschalten (die Desktop-App braucht sie) |
| `--thermal` `{auto,custom,off}` | Temperaturschutz: `auto` (Standard: der Chip wird über 85 °C langsamer, pausiert bei 90 °C und läuft unter 80 °C weiter, auf jeder GPU; der Speicher folgt der Treibergrenze, wenn der Treiber seine Temperatur meldet), `custom` (`--thermal-soft/hard/resume`; wird automatisch gewählt, wenn sie angegeben sind) oder `off` |
| `--thermal-gpu` `LABEL=SOFT:HARD:RESUME` | eigene Chip-Grenzen für eine GPU, z. B. `gpu1=80:88:75` (pro GPU wiederholen; nicht zusammen mit `--thermal off`) |
| `--thermal-soft` `THERMAL_SOFT` | eigene Chiptemperatur in °C, ab der gedrosselt wird |
| `--thermal-hard` `THERMAL_HARD` | eigene Chiptemperatur in °C, bei der das Mining pausiert |
| `--thermal-resume` `THERMAL_RESUME` | Chiptemperatur in °C, unter der das Mining fortgesetzt wird |
| `--thermal-memory-soft` `THERMAL_MEMORY_SOFT` | eigene Speichertemperatur in °C, ab der gedrosselt wird |
| `--thermal-memory-hard` `THERMAL_MEMORY_HARD` | eigene Speichertemperatur in °C, bei der das Mining pausiert |
| `--thermal-memory-resume` `THERMAL_MEMORY_RESUME` | Speichertemperatur in °C, unter der das Mining fortgesetzt wird |
| `-v`, `--verbose` | zusätzliche Diagnosemeldungen anzeigen |
| `--no-color` | Konsolenausgabe ohne Farben |
| `--log-file` `LOG_FILE` | logs/liteminer.log - Protokolldatei (standardmäßig im Laufzeitverzeichnis des Benutzers; Rotation bei 10 MB, 3 Dateien bleiben erhalten) |
| `--no-log-file` | keine Logdatei schreiben |
| `--log-format` `{text,json}` | Konsolenausgabe: `text` (Standard) oder ein JSON-Datensatz pro Zeile (für Skripte) |
| `--no-update-check` | nicht nach einer neuen Version suchen (Standard: alle 3-4 Stunden wird die öffentliche Release-Seite gelesen; gesendet werden nur Programmname und Version) |
| `--no-anonymous-telemetry` | keine anonymen Nutzungsdaten senden (Standard: etwa einmal am Tag Hashrate, Grafikkartenmodell, Taktraten, Leistungsaufnahme, Temperaturen und Fehlercodes unter einer zufälligen ID; nie Wallet, Pool, Worker- oder Computername) |
| `--gui` | die Desktop-App öffnen (unter Windows auch `LiteMiner-GUI.exe`) |
| `--init` | die Beispielkonfigurationen aller Coins (`miner.example.json`, `quantus.example.json` und weitere) im aktuellen Ordner anlegen |
| `--runtime-info` | den Ordner mit den entpackten Programmdateien anzeigen |
| `--verify-package` | alle Programmdateien anhand der eingebauten Prüfsummen prüfen |

Häufige Beispiele:

```bash
LiteMiner --list-devices                                # welche GPUs LiteMiner sieht und welche Coins jede minen kann
LiteMiner -a quantus ... --devices 0,2                  # nur auf GPU 0 und 2 minen
LiteMiner -a pearl ... --background                     # automatischer Modus: Spielen und anderen GPU-Programmen Platz machen
LiteMiner -a pearl ... --idle-only --idle-seconds 300   # erst nach 5 Minuten ohne Tastatur- und Mauseingabe minen
LiteMiner -a quantus ... --thermal-gpu gpu1=78:86:72    # eigene Temperaturgrenzen für eine Karte
LiteMiner -B -a pearl --benchmark-seconds 300           # 5-Minuten-Benchmark, keine Wallet nötig
LiteMiner -a pearl ... --oc eco                         # die meiste Hashrate pro Watt; braucht Administratorrechte

# Monero auf dem Prozessor neben den GPUs
LiteMiner -a pearl ... --cpu --cpu-coin monero --cpu-pool stratum+ssl://xmr.kryptex.network:8029 --cpu-wallet YOUR_XMR_WALLET

# Monero nur auf dem Prozessor
LiteMiner -a monero -o stratum+ssl://xmr.kryptex.network:8029 -u YOUR_XMR_WALLET -w rig1
```

## Statistik und Logs

**Konsole.** Alle 30 Sekunden zeigt der Miner eine Tabelle mit Geschwindigkeit, Temperatur, Lüfter, Leistung, Effizienz, angenommenen und abgelehnten Shares und dem Zustand jeder GPU; dazwischen eine Zeile pro Ereignis (neuer Job, Share, Neuverbindung, Temperaturschutz). Mit `--log-format json` gibt die Konsole stattdessen einen JSON-Datensatz pro Zeile aus, bereit für `jq` oder einen Log-Collector.

**Logdatei.** `logs/liteminer.log` im benutzerspezifischen Laufzeitverzeichnis. Sie wird bei 10 MB rotiert, drei Dateien werden behalten. `--log-file` verlegt sie, `--no-log-file` schaltet sie ab.
Bei parallelen Starts im selben Ordner erhält jede Instanz ihre eigene Standard-Logdatei (`liteminer.log`, `liteminer-2.log` usw.).

**Lokale API.** Eine kleine, schreibgeschützte JSON-API auf `127.0.0.1:4280`. Die Desktop-App nutzt sie, und Ihre Skripte und Dashboards können das auch:

| Endpunkt | Liefert |
|---|---|
| `GET /api/v1/summary` | Summen des Rigs: Version, Algorithmus, Laufzeit, Zustand, Gesamtgeschwindigkeit und ihre Einheit, Shares (angenommen, abgelehnt, ausstehend), Höchsttemperatur, Leistung, Energie, Pools |
| `GET /api/v1/devices` | dasselbe für jede GPU: Name, Zustand, Geschwindigkeit, Shares, Temperatur, Lüfter, Leistung, Pool |
| `GET /api/v1/health` | `ok`, `starting`, `degraded` oder `down` (HTTP 503 bei `down`), für Watchdog-Skripte |
| `GET /api/v1/history` | die letzte Stunde jeder GPU in 5-Sekunden-Schritten: Geschwindigkeit, Temperatur, Leistung |

```bash
curl -s http://127.0.0.1:4280/api/v1/summary
```

```json
{"api_version":1,"product":"LiteMiner","version":"1.0.1","algorithm":"quantus","uptime_seconds":180.4,
 "health":"ok","devices":1,"device_states":{"mining":1},"rate":518.6,"unit":"MH/s","rate_window_seconds":60,
 "shares":{"accepted":2,"rejected":0,"submitted":2,"lost_unacknowledged":0,"discarded_stale":0,"verification_rejected":0,"pending":0},
 "max_temperature_c":64,"power_w":196.0,"pools":["qtc.kryptex.network:8049"]}
```

Ist der Standardport der CLI belegt, wählt sie einen freien Port und protokolliert die tatsächliche URL. Mit `--api-port` legen Sie den Port fest.

Die API lauscht nur auf der Loopback-Schnittstelle (`--api-bind` akzeptiert `127.0.0.1`, `::1` oder `localhost`), prüft den `Host`-Header gegen DNS-Rebinding und gibt niemals eine Wallet, ein Passwort oder einen Konfigurationswert heraus. **Steuerungs-Endpunkte gibt es bewusst nicht:** Nichts im Netzwerk kann Ihren Miner anhalten, umkonfigurieren oder umleiten. Um ihn per Skript anzuhalten, verwenden Sie `--stop-file PFAD` (sobald die Datei existiert, beendet jede GPU ihre aktuelle Arbeit und der Miner schließt sich) oder senden Sie Strg+C / SIGINT.

**HiveOS** erhält die Hashrate jeder GPU (zugeordnet über den PCI-Bus) über die Standardstatistik für Custom-Miner; Temperaturen und Lüfter liest Hive selbst aus.

**Anonyme Telemetrie.** Etwa einmal am Tag sowie nach einem Treiberfehler oder wenn `--oc` Einstellungen gefunden hat, sendet LiteMiner einen kleinen Bericht (bis 32 KB): Grafikkartenmodelle, Hashraten, Taktraten, Leistungsaufnahme, Temperaturen, wie lange jede Karte geschürft, pausiert oder sich die GPU mit anderen Programmen geteilt hat, Treiber- und Systemversion, das Prozessormodell (wenn er mint), ob der PC über Remotedesktop oder im Akkubetrieb läuft, Fehlercodes und eine zufällige ID, die alle 30 Tage wechselt. Er enthält nie Wallet, Pool, Worker- oder Computernamen, Dateipfade oder Seriennummern. Der Server speichert keine IP-Adressen: Er zählt nur Anfragen unter einem Hash, der am Monatsende gelöscht wird. Der letzte Bericht bleibt in `anonymous-telemetry-last.json` (`%LOCALAPPDATA%\LiteMiner`, Linux: `~/.cache/LiteMiner`) und kann dort gelesen werden. Abschalten lässt sich die Telemetrie mit `--no-anonymous-telemetry` oder in der App unter Einstellungen, Erweitert. Nutzt ein Pool einen Proxy oder DoH, wird nichts gesendet.

## GPUs und Hashrate

Echte Ergebnisse von LiteMiner 1.0.1 und seinen jüngsten Builds auf 70 GPU-Modellen. Ein `?` bedeutet, dass wir diese Kombination noch nicht gemessen haben, nicht dass sie nicht funktioniert.

#### GeForce und TITAN

| GPU | PRL jetzt, TH/s | PRL nach dem Hard Fork, TH/s | QTC / z0, MH/s | Qubitcoin, GH/s | Parano1d, MH/s | Tenrai, MH/s | Letzter Test |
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

#### Mining-Karten (CMP, P104)

| GPU | PRL jetzt, TH/s | QTC / z0, MH/s | Letzter Test |
|---|---:|---:|---|
| CMP 90HX | 65.4 | 345.5 | 2026-12 |
| CMP 70HX | 55.2 | 211.8 | 2026-11 |
| CMP 50HX | 43.9 | 371.5 | 2026-11 |
| CMP 40HX | 55.2 | 250.8 | 2026-11 |
| CMP 30HX | 1.16 | 159.0 | 2026-11 |
| P104-100 | 6.17 | 50.2 | 2026-11 |

#### Workstation und Rechenzentrum

| GPU | PRL jetzt, TH/s | QTC / z0, MH/s | Letzter Test |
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

| GPU | PRL jetzt, TH/s | PRL nach dem Hard Fork, TH/s | QTC / z0, MH/s | Qubitcoin, GH/s | Tenrai, MH/s | Letzter Test |
|---|---:|---:|---:|---:|---:|---|
| RX 9070 XT | 137.7 | 71.5 | 304.3 | 2.90 | 3.88 | 2026-12 |
| RX 9060 XT | 70.7 | ? | 160.3 | ? | ? | 2026-11 |
| RX 7900 XT | 48.0 | ? | 334.3 | ? | ? | 2026-11 |
| RX 7900 XTX | 59.6 | 19.3 | 396.4 | 3.54 | 4.91 | 2026-12 |
| RX 7800 XT | 31.8 | ? | 235.2 | ? | ? | 2026-11 |

Ihre Karte fehlt oder ist langsamer als hier? Führen Sie `LiteMiner -B` aus (standardmäßig 15 Minuten) und schicken Sie uns das Ergebnis an [lmsupp@proton.me](mailto:lmsupp@proton.me).

## Wo LiteMiner seine Dateien ablegt

| Was | Windows | Linux |
|---|---|---|
| Einstellungen der Desktop-App | `%LOCALAPPDATA%\LiteMiner\data` | `~/.local/share/liteminer` |
| Konfiguration des Terminal-Miners | `miner.json`, `quantus.json` und `<coin>.json` im aktuellen Ordner | ebenso; bei den Paketen `~/.local/share/liteminer` |
| Logs | `%LOCALAPPDATA%\LiteMiner\runtime\logs\liteminer.log` | `~/.cache/LiteMiner/runtime/logs/liteminer.log` |

Das Programm ist portabel: Jede EXE enthält alles, was sie braucht, und prüft bei jedem Start ihre eigenen Dateien. Eine neue Version, die in einen anderen Ordner entpackt wird, übernimmt Ihre Einstellungen, und alte entpackte Versionen werden automatisch entfernt.

## Fehlerbehebung

<details>
<summary><b>„No GPU found that LiteMiner can use“ (keine nutzbare GPU gefunden)</b></summary>

Installieren Sie den aktuellen Treiber von [NVIDIA](https://www.nvidia.com/Download/index.aspx) oder [AMD](https://www.amd.com/en/support). Bei NVIDIA braucht Pearl Pascal (GTX 10) oder neuer (nach dem Hard Fork: TITAN V, RTX 20 oder neuer) und Quantus Maxwell (GTX 900) oder neuer. `LiteMiner --list-devices` zeigt, welche GPUs der Miner sieht und welche Coins jede davon minen kann.
</details>

<details>
<summary><b>Der Virenscanner hat LiteMiner gelöscht</b></summary>

Die meisten Virenscanner melden Miner wegen ihrer Kategorie, nicht wegen einer konkreten Bedrohung. Vergleichen Sie die Datei mit `SHA256SUMS.txt` und dem VirusTotal-Bericht unter [Downloads und Prüfsummen](#downloads-und-prüfsummen) und fügen Sie dann den LiteMiner-Ordner den Ausschlüssen hinzu. LiteMiner versucht zuerst, seine Programmdateien unter `%TEMP%` in den Ordner `.liteminer-runtime-v2` zu entpacken, dann neben die EXE-Datei und zuletzt unter `%LOCALAPPDATA%`. Startet er weiterhin nicht, nennt die Fehlermeldung die Ordner, die er versucht hat: Fügen Sie auch diese den Ausschlüssen hinzu oder geben Sie sie in AppLocker frei.
</details>

<details>
<summary><b>„Already mining in another LiteMiner“ (Exit-Code 8)</b></summary>

Eine GPU kann immer nur von einer Kopie von LiteMiner genutzt werden. Schließen Sie die andere Kopie (oder die Desktop-App, die ihren eigenen Miner startet), oder geben Sie jeder Kopie mit `--devices` eigene GPUs.
</details>

<details>
<summary><b>LiteMiner mint, aber der Pool zeigt nichts an</b></summary>

Pools zeigen einen neuen Worker erst 15-20 Minuten nach seinem ersten akzeptierten Share, und eine langsame Karte kann 30 Minuten oder länger ohne Share bleiben. Öffnen Sie die Seite genau der Wallet oder des Kontos, die Sie eingetragen haben. Manche Pools nehmen jeden Text als Login an, ein Tippfehler in der Wallet hält das Mining also nicht auf; sieht die Adresse nicht nach diesem Coin aus, steht das im Log. Kommt gar keine Verbindung zustande, prüfen Sie den Port: `stratum+ssl://` gehört zum verschlüsselten, `stratum+tcp://` zum unverschlüsselten, und ohne beides findet LiteMiner es selbst heraus.
</details>

<details>
<summary><b>TLS-Fehler auf einem minimalen Linux oder in einem Container</b></summary>

Installieren Sie `ca-certificates`: LiteMiner prüft die Zertifikate der Pools gegen den Zertifikatsspeicher des Systems und mint nicht über eine ungeprüfte Verbindung.
</details>

<details>
<summary><b>Das Mining startet in HiveOS nicht</b></summary>

Öffnen Sie die Konsole mit `miner` oder das Protokoll `/var/log/miner/custom/liteminer.log`; die aus dem Flight Sheet erzeugten Argumente stehen in `/hive/miners/custom/liteminer/liteminer.args`. Häufige Ursachen: Die Pool URL gehört zu einem anderen Coin (LiteMiner übernimmt den Coin aus der Adresse eines bekannten Pools); der Pool lehnt den Login ab (prüfen Sie die Wallet oder den `krx...`-Login; ein E-Mail-Login braucht `%WAL%/%WORKER_NAME%`); dem Rig fehlt Arbeitsspeicher (jede GPU braucht etwa 200 MB); eine beschädigte Kopie nach einem fehlgeschlagenen Download (`/hive/miners/custom/custom-get <Installation URL> -f`); ein altes HiveOS-Image (`hive-replace -s -y`). Der Pool zeigt seine Statistik 15-20 Minuten nach dem Start; das Hive-Dashboard und die `miner`-Konsole zeigen die Hashrate früher. „Its mining kernel failed the startup check": Setzen Sie das Übertaktungsprofil zurück (eines für einen anderen Algorithmus rechnet hier oft falsch). Eine langsame Karte braucht für eine Share auch 30 Minuten und mehr (Pearl auf einer GTX 10 / P104-100): Stellen Sie den Watchdog-Neustart „keine Shares" nicht kürzer ein. Eine heiße Karte wird ab 85 C langsamer und pausiert bei 90 C, das Dashboard zeigt dann weniger oder 0: Lassen Sie Hives Autofan sie kühlen, oder fügen Sie `--thermal off` in Extra config hinzu, wenn Hives Lüftersteuerung und kritische Temperatur das Rig bereits schützen.
</details>

<details>
<summary><b>Wie aktualisiere ich?</b></summary>

Beenden Sie zuerst die laufende Kopie: Rechtsklick auf das LiteMiner-Symbol neben der Uhr und *Beenden*, im Terminal Strg+C. Laden Sie dann die neue Version herunter und starten Sie sie. Die App speichert ihre Einstellungen in Ihrem Benutzerordner, Sie müssen also nichts neu eingeben. Wenn Sie mit einem Startskript minen, übertragen Sie Wallet und andere Einstellungen aus der alten Datei `start_LiteMiner_*` in die neue, bevor Sie sie ersetzen. Linux-Pakete: Installieren Sie das neue Paket über das alte.
</details>

<details>
<summary><b>Spiele ruckeln beim Mining</b></summary>

Wählen Sie in der App den Modus *Automatisch* (`--background` im Terminal): Er überlässt die GPU Spielen und pausiert, solange sie die ganze Karte brauchen. Der Modus *Nur wenn der Computer nicht benutzt wird* (`--idle-only`) mint nur, solange Sie nicht da sind. Auf AMD-Karten unter Linux funktioniert der Modus *Automatisch* noch nicht: Verwenden Sie dort `--idle-only`.
</details>

## Support

Fragen, Fehlerberichte und Benchmark-Ergebnisse: [lmsupp@proton.me](mailto:lmsupp@proton.me).

Oder schreiben Sie uns: Telegram [@liteminergpu](https://t.me/liteminergpu) · Discord [liteminer.support](https://discord.com/users/1572214196995624980)

Bevor Sie schreiben, führen Sie `LiteMiner --list-devices` aus und hängen Sie die Ausgabe zusammen mit `logs/liteminer.log` an.

## Lizenz

LiteMiner kann kostenlos heruntergeladen und genutzt werden, mit der oben genannten Entwicklergebühr von 2%. Der Quellcode wird nicht veröffentlicht.

Mining verbraucht Strom: Behalten Sie die Temperaturen, Ihre Stromrechnung und die Gesetze Ihres Landes im Blick. LiteMiner wird ohne Mängelgewähr und ohne jede Garantie bereitgestellt. Das Dekompilieren, Verändern und ähnliche Eingriffe in das Programm sind streng untersagt, ausgenommen die darin enthaltenen Bibliotheken von Drittanbietern. Untersagt ist die Weitergabe von LiteMiner als Teil von Programmen, die Computern schaden können („Viren“), sowie in allen anderen Fällen, die gegen die Gesetze Ihres Landes verstoßen. Untersagt ist die Nutzung von LiteMiner auf Computern, deren Eigentümer Ihnen nicht erlaubt haben, einen Kryptowährungs-Miner zu installieren und/oder zu nutzen.
