<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <b>Français</b> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.vi.md">Tiếng Việt</a></p>

<p align="center"><img src="assets/banner.png" width="880" alt="LiteMiner. Light, yet fast."></p>

<p align="center"><b>La façon simple de miner Pearl, Quantus et d'autres monnaies sur GPU NVIDIA et AMD, et Monero sur le processeur.</b></p>

<p align="center">
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/liteminergpu/liteminer?label=release&color=6b5bff"></a>
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Downloads" src="https://img.shields.io/github/downloads/liteminergpu/liteminer/total?label=downloads&logo=github"></a>
<a href="https://hub.docker.com/r/liteminer/liteminer"><img alt="Docker pulls" src="https://img.shields.io/docker/pulls/liteminer/liteminer?logo=docker&logoColor=white"></a>
<a href="#démarrage-rapide"><img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20HiveOS-0a7bbb"></a>
<a href="#gpu-et-hashrate"><img alt="GPUs" src="https://img.shields.io/badge/GPU-NVIDIA%20%7C%20AMD-76b900?logo=nvidia&logoColor=white"></a>
<a href="#monnaies-algorithmes-et-frais-de-développeur"><img alt="Coins" src="https://img.shields.io/badge/coins-PRL%20%7C%20QTC%20%7C%20Z0%20%7C%20qhash%20%7C%20NOID%20%7C%20TRAI%20%7C%20XMR-e8a33d"></a>
<a href="#monnaies-algorithmes-et-frais-de-développeur"><img alt="Dev fee" src="https://img.shields.io/badge/dev%20fee-2%25-555555"></a>
<a href="https://www.virustotal.com/gui/file/51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f"><img alt="VirusTotal" src="https://img.shields.io/badge/VirusTotal-report-394eff?logo=virustotal&logoColor=white"></a>
<a href="#assistance"><img alt="Support" src="https://img.shields.io/badge/support-lmsupp%40proton.me-6d4aff?logo=protonmail&logoColor=white"></a>
<a href="https://t.me/liteminergpu"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-%40liteminergpu-26A5E4?logo=telegram&logoColor=white"></a>
<a href="https://discord.com/users/1572214196995624980"><img alt="Discord" src="https://img.shields.io/badge/Discord-liteminer.support-5865F2?logo=discord&logoColor=white"></a>
<a href="#licence"><img alt="License" src="https://img.shields.io/badge/license-freeware%2C%20closed%20source-lightgrey"></a>
</p>

LiteMiner est le mineur que vous avez toujours voulu : des algorithmes à jour, réglés pour chaque architecture de GPU, une application de bureau pratique (GUI) ou un mineur en terminal (CLI), le choix automatique de la monnaie, des pools de secours, des conseils utiles et un journal facile à lire. Il peut tourner à pleine vitesse sur un rig ou travailler discrètement en arrière-plan sur votre PC de tous les jours, en laissant le GPU aux jeux et aux autres programmes. Pour Windows, Linux et HiveOS.

## Sommaire

- [Captures d'écran](#captures-décran)
- [Points forts](#points-forts)
- [Démarrage rapide](#démarrage-rapide): [Windows](#windows) · [Linux](#linux) · [HiveOS](#hiveos) · [Docker et location de GPU](#docker-et-location-de-gpu-vastai-cloreai-runpod-et-autres-clouds-gpu)
- [Téléchargements et sommes de contrôle](#téléchargements-et-sommes-de-contrôle)
- [Monnaies, algorithmes et frais de développeur](#monnaies-algorithmes-et-frais-de-développeur)
- [Pools pris en charge](#pools-pris-en-charge)
- [Options de la CLI](#options-de-la-cli)
- [Statistiques et journaux](#statistiques-et-journaux)
- [GPU et hashrate](#gpu-et-hashrate)
- [Où LiteMiner range ses fichiers](#où-liteminer-range-ses-fichiers)
- [Dépannage](#dépannage)
- [Assistance](#assistance)
- [Licence](#licence)

## Captures d'écran

<p align="center"><img src="assets/gui-dashboard-fr.png" width="880" alt="Interface graphique (GUI)"><br><sub>Interface graphique (GUI)</sub></p>

<p align="center"><img src="assets/cli-rig.png" width="880" alt="Mineur en console (CLI)"><br><sub>Mineur en console (CLI)</sub></p>

<details>
<summary><b>Plus de captures : assistant de configuration et paramètres</b></summary>
<br>
<p align="center"><img src="assets/gui-wizard-fr.png" width="49%" alt="Assistant de configuration"> <img src="assets/gui-settings-fr.png" width="49%" alt="Paramètres : monnaies des cartes graphiques"></p>
<p align="center"><img src="assets/gui-processor-fr.png" width="49%" alt="Paramètres : monnaies du processeur"> <img src="assets/gui-cards-fr.png" width="49%" alt="Paramètres : fréquences et puissance des cartes graphiques"></p>
</details>

## Points forts

**1. Commencez à miner en quelques clics, sans fouiller dans la documentation.** Décompressez l'archive, lancez `LiteMiner-GUI` et répondez à quelques questions simples. L'assistant de configuration explique ce que sont un portefeuille et un pool, choisit le serveur de pool le plus proche, vérifie votre adresse et lance le minage, même si vous n'avez jamais touché aux cryptomonnaies. L'application existe en 11 langues. Vous préférez le terminal ? Le même mineur s'y lance en une seule commande.

**2. Rapide, avec des chiffres honnêtes.** Chaque architecture de GPU a ses propres réglages intégrés, et pour Pearl le mineur peut en plus les affiner sur votre carte. Après chaque changement, nous mesurons de nouveau la vitesse sur nos propres GPU et sur des GPU loués. Le [tableau des hashrates](#gpu-et-hashrate) montre ce que LiteMiner a réellement obtenu sur chaque carte testée : uniquement des mesures réelles, sans estimation ni arrondi flatteur.

**3. Les fonctions qui vous manquaient.** Minez la monnaie qui rapporte le plus en ce moment et changez automatiquement quand une autre devient plus rentable. Le mineur remarque quand vous lancez un jeu ou utilisez le GPU autrement, et réduit sa charge pour ne jamais vous gêner. Pause sur batterie, mise en veille empêchée seulement pendant le minage, protection du GPU contre la surchauffe, reprise automatique après les pannes du pool et du réseau, et bien plus encore. Chacune de ces fonctions se règle en un clic.

Et quelques points dont vous n'aurez jamais à vous soucier :

- **Un réglage du GPU qui fait le travail pour vous.** Choisissez un objectif et LiteMiner trouve les réglages pour votre carte :
  - **Profit (dans l'application : Profit maximal) : le plus d'argent une fois l'électricité payée.** *Boost* ne regarde pas le prix de l'électricité, *Éco* ne regarde pas le prix de la monnaie. *Profit* tient compte des deux. Cela peut sembler étrange, mais *Éco* n'est pas toujours le mode le plus rentable : pour gagner plus une fois l'électricité payée, il faut souvent sacrifier un peu d'efficacité, car le hashrate supplémentaire rapporte plus que ne coûte l'électricité supplémentaire. LiteMiner mesure le hashrate et la consommation de votre propre carte avec plusieurs réglages et garde celui qui rapporte le plus. Toutes les 6 heures, il vérifie à nouveau les prix et passe à un autre réglage si celui-ci rapporte désormais plus. Quand le minage coûte plus qu'il ne rapporte, il se met en pause, puis reprend dès qu'il redevient rentable. Il vous suffit d'indiquer le prix de votre électricité. Peu de mineurs ont un tel mode.
  - **Boost (Hashrate maximal) : le hashrate le plus élevé** que votre carte peut fournir dans sa limite de puissance d'usine.
  - **Éco (Silencieux et économe) : le meilleur hashrate par watt.** La carte est plus fraîche et plus silencieuse.
  - **Dans tous les modes,** les réglages changent par petites étapes, les résultats sont vérifiés et, au premier signe de problème, LiteMiner revient d'une étape en arrière. La limite de puissance et la tension ne dépassent jamais les valeurs d'usine, et vos propres réglages reviennent dès que le minage est en pause ou s'arrête. Tant que vous ne choisissez pas de mode, les réglages de la carte restent tels quels, et un undervolt ou une limite de puissance définis dans votre propre outil continuent de fonctionner. Pour l'instant, pour les GPU NVIDIA.
- **Trois modes de minage :** *Vitesse maximale* ; *Automatique*, à pleine vitesse tant que le GPU est libre et qui vous le laisse dès que vous en avez besoin ; *Seulement quand l’ordinateur est inutilisé*.
- **Un processus par GPU.** Si une carte tombe en panne ou que son pilote se bloque, seule cette carte redémarre, pas tout le rig.
- **Une monnaie pour chaque carte.** Dans un PC avec des cartes graphiques différentes, l'application de bureau peut miner deux monnaies à la fois, chacune sur les cartes qui gagnent le plus avec elle.
- **Le processeur peut miner aussi :** Monero, QRL, Tari et [d'autres monnaies](#monnaies-algorithmes-et-frais-de-développeur), en plus des cartes graphiques ou seul. En mode *Automatique*, il prend moins de threads pendant que vous utilisez le PC.
- **Des pools qui tiennent :** TLS avec vérification du certificat, choix automatique du serveur le plus proche, jusqu'à huit pools de secours, TCP simple là où TLS est bloqué, proxys SOCKS5 et DNS over HTTPS.
- **Une API locale en lecture seule** pour les tableaux de bord et les scripts, et des journaux en JSON sur demande.
- **Chaque share est vérifié sur le CPU** avant l'envoi : une erreur de calcul du GPU ne se transforme jamais en shares rejetés.

## Démarrage rapide

### Windows

1. [Téléchargez la dernière version](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip) (`LiteMiner-1.0.1-windows-x64-portable.zip`).
2. Décompressez l'archive dans n'importe quel dossier.
3. Lancez **`LiteMiner-GUI.exe`**. L'assistant de configuration vous guidera pour la suite.

Ou téléchargez uniquement [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-GUI.exe) : la même application de bureau en un seul fichier, elle se lance sans décompression.

Vous préférez le terminal ? Indiquez votre portefeuille (et votre pool, si vous en utilisez un autre) en haut de `start_LiteMiner_pearl.bat` ou de `start_LiteMiner_quantus.bat` et lancez-le. Ces fichiers démarrent en mode *Boost* et Windows demande les droits d'administrateur ; avec `OC=off` en haut du fichier, les réglages de la carte restent tels quels. Ou démarrez directement le mineur :

```bat
LiteMiner.exe -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
LiteMiner.exe -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1 --background
```

Ou téléchargez, décompressez et lancez-le avec une seule commande PowerShell :

```powershell
irm https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip -OutFile LiteMiner.zip; Expand-Archive LiteMiner.zip .; .\LiteMiner-1.0.1-windows-x64\LiteMiner-GUI.exe
```

Configuration requise : Windows 10 ou 11 (x64) et un pilote graphique à jour. L'application de bureau nécessite Windows 10 version 1809 ou ultérieure ; le mineur en terminal (`LiteMiner.exe` et les fichiers `.bat`) fonctionne sur tout Windows 10 x64.

> [!TIP]
> Pas encore de portefeuille ? Un [compte Kryptex](https://www.kryptex.com/register?ref=b629c482) gratuit fonctionne pour Pearl, Quantus, Monero et Tari : saisissez son nom d'utilisateur (`krxXXXXXX`) comme portefeuille, et Kryptex vous paiera en BTC ou en USDT, au choix.

### Linux

Le plus rapide : une seule commande télécharge, décompresse et lance le minage. Remplacez `YOUR_WALLET` par votre portefeuille (et le pool, si vous en utilisez un autre) :

Pearl:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-1.0.1-linux-x64 && ./LiteMiner -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
```

Quantus:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-1.0.1-linux-x64 && ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1
```

Le même dossier contient l'application de bureau : `./LiteMiner-GUI`.

Paquets pour différentes distributions :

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

Le paquet `liteminer` contient le mineur en terminal pour les serveurs et les rigs ; `liteminer-gui` ajoute l'application de bureau. Pour exécuter le mineur en tant que service, utilisez `sudo systemctl enable --now liteminer@YOUR_USER` ; le service lit `~/.local/share/liteminer/miner.json`. Plus de détails : `man liteminer`.

Configuration requise : x86-64 ; glibc 2.28 ou plus récente pour le mineur en terminal (Ubuntu 20.04, Debian 10, RHEL 8 ou plus récents) et 2.34 ou plus récente pour l'application de bureau (Ubuntu 22.04, Debian 12, Fedora 35, RHEL 9 ou plus récents) ; X11 ou Wayland. NVIDIA nécessite le pilote propriétaire (le CUDA Toolkit n'est pas nécessaire), AMD un pilote OpenCL comme ROCm. Les systèmes minimaux et les conteneurs ont aussi besoin du paquet `ca-certificates` pour les pools en TLS.

### HiveOS

Pour une configuration rapide, importez la feuille PRL ou QTC du README.md de l’archive HiveOS et sélectionnez votre portefeuille.

Dans HiveOS, Pearl est la monnaie **PRL** et Quantus **QUAN** : le symbole QTC y désigne une autre monnaie (QubitCoin).

Créez une Flight Sheet : **Coin** : votre monnaie, **Wallet** : votre portefeuille, **Pool** : *Configure in miner*, **Miner** : *Custom*. Cliquez ensuite sur **Setup Miner Config** et remplissez :

| Champ | Valeur |
|---|---|
| Miner name | `liteminer` (rempli à partir de l'URL) |
| Installation URL | `https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1.tar.gz` |
| Hash algorithm | `pearlhash`, `quantus`, `z0`, `qubitcoin`, `parano1d` ou `tenrai` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` ou `%WAL%/%WORKER_NAME%` |
| Pool URL | `stratum+ssl://prl.kryptex.network:8048` (Pearl) ou `stratum+ssl://qtc.kryptex.network:8049` (Quantus) |
| Pass | `x` |
| Extra config arguments | facultatif, par exemple `--devices 0,2` ou `--thermal off` |

Appliquez la Flight Sheet au rig. Tous les GPU minent sous votre nom de worker (avec `--worker-per-gpu` dans Extra config arguments, chacun a son propre worker `<worker>_gpuN`), Hive affiche le hashrate de chaque GPU, et l'overclocking reste dans votre profil OC Hive : LiteMiner n'y touche pas, sauf si vous ajoutez `--oc` ou `--fan-target`. Journal : `/var/log/miner/custom/liteminer.log` ; console : `miner` dans le shell Hive. Seule la première Pool URL est utilisée ; pour une adresse sans `stratum+ssl://` ni `stratum+tcp://`, TLS est détecté automatiquement. Extra config arguments peut tenir sur plusieurs lignes.

### Docker et location de GPU (Vast.ai, Clore.ai, RunPod et autres clouds GPU)

Docker nécessite un hôte Linux (ou Windows avec Docker Desktop et WSL 2) équipé du pilote NVIDIA et du [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html). Le conteneur ne prend en charge que les GPU NVIDIA.

```bash
docker run -d --name liteminer --gpus all --restart unless-stopped -v liteminer-data:/data \
  liteminer/liteminer:1.0.1 -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
docker logs -f liteminer
```

Au lieu des options, le conteneur accepte aussi les variables d'environnement `LITEMINER_ALGORITHM`, `LITEMINER_POOL`, `LITEMINER_WALLET`, `LITEMINER_WORKER`, `LITEMINER_PASSWORD` et `LITEMINER_DEVICES`. Conservez le volume `/data` : il contient les journaux et les résultats du réglage de chaque GPU, si bien qu'un redémarrage ne refait pas le réglage. `docker stop -t 60 liteminer` laisse chaque GPU terminer son travail en cours.

Dans un cloud GPU, choisissez l'image `liteminer/liteminer:1.0.1` et définissez `LITEMINER_ALGORITHM`, `LITEMINER_POOL` et `LITEMINER_WALLET` dans les variables d'environnement du modèle. Ou prenez n'importe quelle image Ubuntu avec CUDA (par exemple `nvidia/cuda:12.4.1-base-ubuntu22.04`) et utilisez ceci comme script de démarrage (on-start script) :

```bash
apt-get update && apt-get install -y --no-install-recommends ca-certificates curl
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz -C /opt
cd /opt/LiteMiner-1.0.1-linux-x64 && nohup ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w cloud1 > /var/log/liteminer.log 2>&1 &
```

Tous les GPU de l'instance mineront. Suivez le journal avec `tail -f /var/log/liteminer.log`. Les serveurs loués tournent souvent chaud par conception : si le fournisseur gère les températures, `--thermal off` les lui laisse.

## Téléchargements et sommes de contrôle

Tous les fichiers de la version 1.0.1 se trouvent sur la [page des versions](https://github.com/liteminergpu/liteminer/releases/latest). Pour vérifier un téléchargement avec `SHA256SUMS.txt`, exécutez `certutil -hashfile FICHIER SHA256` sous Windows ou `sha256sum -c --ignore-missing SHA256SUMS.txt` sous Linux.

| Plateforme | Fichier | Taille | SHA-256 | Analyse |
|---|---|---:|---|---|
| Windows x64 (portable) | [`LiteMiner-1.0.1-windows-x64-portable.zip`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip) | 137.8 Mo | <sub>`51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f) |
| Windows x64 (application de bureau seule) | [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-GUI.exe) | 152.9 Mo | <sub>`08e13b9411a4f7176e2d3798488618c0cf6590dfdd724eac0b5c833b7b31b76c`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/08e13b9411a4f7176e2d3798488618c0cf6590dfdd724eac0b5c833b7b31b76c) |
| Linux x64 | [`LiteMiner-1.0.1-linux-x64-portable.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz) | 133.6 Mo | <sub>`5a5e1d974837d97f4a2a8904c2c54ac28622c2f941f73da5afc78e5bf9532f1c`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5a5e1d974837d97f4a2a8904c2c54ac28622c2f941f73da5afc78e5bf9532f1c) |
| HiveOS | [`liteminer-1.0.1.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1.tar.gz) | 41.6 Mo | <sub>`183766b5482c8e4fcb7a4dea521beac703a6780691fe2ceaca8528c21a0977fe`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/183766b5482c8e4fcb7a4dea521beac703a6780691fe2ceaca8528c21a0977fe) |
| Docker (contexte de build) | [`LiteMiner-1.0.1-docker.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-docker.tar.gz) | 41.6 Mo | <sub>`6508b79d13b743d5b9cc7554b4f88b661dc707e6db3716c0656e00792248e8f7`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/6508b79d13b743d5b9cc7554b4f88b661dc707e6db3716c0656e00792248e8f7) |
| Debian / Ubuntu (mineur en terminal) | [`liteminer_1.0.1_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer_1.0.1_amd64.deb) | 41.7 Mo | <sub>`9f77905d856a70c3194ff069410c5b0273c582ca6b9b7d91bafc2216be77654f`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/9f77905d856a70c3194ff069410c5b0273c582ca6b9b7d91bafc2216be77654f) |
| Debian / Ubuntu (application de bureau) | [`liteminer-gui_1.0.1_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-gui_1.0.1_amd64.deb) | 50.5 Mo | <sub>`5fe506a3491ba01dc5926d66e8d7455ea5f7767c2396d0c3a4d1fab726a62487`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5fe506a3491ba01dc5926d66e8d7455ea5f7767c2396d0c3a4d1fab726a62487) |
| Fedora / RHEL / openSUSE (mineur en terminal) | [`liteminer-1.0.1-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1-1.x86_64.rpm) | 34.8 Mo | <sub>`5608e64c48a61bc4a480b51eaebe516e3bb2e1f76d933fe1ee97c53b13f16ef4`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5608e64c48a61bc4a480b51eaebe516e3bb2e1f76d933fe1ee97c53b13f16ef4) |
| Fedora / RHEL / openSUSE (application de bureau) | [`liteminer-gui-1.0.1-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-gui-1.0.1-1.x86_64.rpm) | 34.2 Mo | <sub>`6b210e7279f8115c3db4d17d23868671545c23a6de4b3bb328d0735299b8adb4`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/6b210e7279f8115c3db4d17d23868671545c23a6de4b3bb328d0735299b8adb4) |
| Flatpak (toute distribution) | [`LiteMiner-1.0.1.flatpak`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1.flatpak) | 69.4 Mo | <sub>`478b5eb5f711ffe644902546b6ff872d26d5aa6fe90802e41e0059aa6cbdc6c1`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/478b5eb5f711ffe644902546b6ff872d26d5aa6fe90802e41e0059aa6cbdc6c1) |

> [!IMPORTANT]
> Les antivirus signalent presque tous les mineurs comme « programme potentiellement indésirable » ou « mineur de cryptomonnaie ». C'est une catégorie, pas une menace précise, et c'est pourquoi les rapports VirusTotal sont ouvertement liés ci-dessus. Téléchargez LiteMiner uniquement depuis cette page et vérifiez la somme de contrôle. Si Windows Defender supprime le fichier, ajoutez le dossier de LiteMiner à ses exclusions. Le contrôle intelligent des applications (Smart App Control) de Windows 11, s’il est activé, bloque les programmes sans signature d’éditeur, LiteMiner compris, sans bouton « Exécuter quand même » ; LiteMiner ne fonctionne alors qu’avec cette fonction désactivée (Sécurité Windows → Contrôle des applications et du navigateur).

## Monnaies, algorithmes et frais de développeur

| Monnaie | Algorithme | NVIDIA (CUDA) | AMD / Intel (OpenCL) | Devfee |
|---|---|---|---|---:|
| [Pearl (PRL)](https://pool.kryptex.com/prl) | Pearl (MatMul PoW: int8, FP8), `-a pearl` | Pascal (GTX 10) ou plus récent<br><sub>PRL après le hard fork: TITAN V, RTX 20 ou plus récent</sub> | oui | 2% |
| [Quantus (QTC)](https://pool.kryptex.com/qtc) | QPoW (Poseidon2), `-a quantus` | Maxwell (GTX 900) ou plus récent | oui | 2% |
| [z0 (Z0)](https://miners.science/coin/z0) | QPoW (Poseidon2), `-a z0` | Maxwell (GTX 900) ou plus récent | oui | 2%&nbsp;(QTC) |
| [Qubitcoin (qhash)](https://qtc.luckypool.io/) | qhash (SHA-256 + circuit), `-a qubitcoin` | Maxwell (GTX 900) ou plus récent | oui | 2% |
| [Parano1d (NOID)](https://noid.luckypool.io/) | Poseidon2b, `-a parano1d` | Ampere (RTX 30) ou plus récent, pilote 610+ | non | 2% |
| [Tenrai (TRAI)](https://trai.suprnova.cc/) | TenQ, `-a tenrai` | Maxwell (GTX 900) ou plus récent | oui | 2% |

**Sur le processeur**, en plus des cartes graphiques ou seul : un interrupteur de l'application de bureau dans Paramètres, Minage. Dans le terminal, `--cpu` avec `--cpu-coin` ajoute le processeur à une monnaie des cartes graphiques, et `-a` avec le nom du tableau mine uniquement sur le processeur.

| Monnaie | Dans le terminal | Pools intégrés | Devfee |
|---|---|---|---:|
| Monero (XMR) | `monero` | Kryptex: `stratum+ssl://xmr.kryptex.network:8029` <sub>TLS</sub><br>HeroMiners: `stratum+ssl://de.monero.herominers.com:1111` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| QRL | `qrl` | HeroMiners: `stratum+ssl://de.qrl.herominers.com:1166` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Tari (XTM) | `tari-rx` | Kryptex: `stratum+ssl://xtm-rx.kryptex.network:8038` <sub>TLS</sub><br>LuckyPool: `stratum+ssl://eu.lproute.com:9118` <sub>TLS, certificat épinglé</sub> | 2%&nbsp;(XTM) |
| Epic Cash (EPIC) | `epic` | EpicPool: `stratum+ssl://eu1.epicpool.io:3334` <sub>TLS</sub><br>IniAku: `stratum+ssl://eu.epic.iniaku.my.id:3334` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Zephyr (ZEPH) | `zephyr` | HeroMiners: `stratum+ssl://de.zephyr.herominers.com:1123` <sub>TLS</sub><br>2Miners: `stratum+ssl://zeph.2miners.com:12222` <sub>TLS</sub><br>MiningOcean: `stratum+ssl://de-zephyr.miningocean.org:5442` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Salvium (SAL) | `salvium` | MiningOcean: `stratum+ssl://de-salvium.miningocean.org:8442` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| XDAG | `xdag` | XDAG Miner: `stratum+ssl://equal.xdagminer.com:13003` <sub>TLS, certificat épinglé</sub> | 2%&nbsp;(XMR) |
| Etica (ETI) | `etica` | XdagReef: `stratum+tcp://mine.xdagreef.org:3101` <sub>TCP seulement</sub> | 2%&nbsp;(XMR) |

L'application de bureau peut choisir elle-même la plus rentable de ces monnaies ; elle ne choisit jamais XDAG ni Etica, qui ne s'échangent presque pas. Entre parenthèses figure la monnaie dans laquelle les frais sont minés. La bibliothèque pour le processeur est RandomX (BSD-3-Clause, © tevador, The Monero Project) ; elle est dans le programme et n'est écrite sur le disque que lorsque vous activez le minage sur le processeur. Si l'antivirus supprime ce fichier, seul le processeur s'arrête ; les cartes graphiques continuent de miner.

Nous ajoutons une monnaie quand vous la demandez ou quand elle devient intéressante à miner. Quand il n'y a rien de nouveau qui en vaille la peine, nous ne gonflons pas la liste : nous rendons les algorithmes existants plus rapides sur votre GPU.

## Pools pris en charge

LiteMiner fonctionne avec tout pool compatible avec le protocole Stratum de la monnaie, en TLS (`stratum+ssl://`, avec vérification du certificat) ou en TCP simple (`stratum+tcp://`). Les pools ci-dessous sont intégrés à l'application : elle choisit le serveur avec la latence la plus faible, garde une autre région comme secours automatique et vérifie que votre identifiant a le bon format pour ce pool.

| Pool | PRL | QTC | Z0 | qhash | NOID | TRAI | Identifiant | Serveurs |
|---|---|---|---|---|---|---|---|---:|
| **[Kryptex](https://pool.kryptex.com/prl)**<br><sub>[inscription](https://www.kryptex.com/register?ref=b629c482)</sub> | `stratum+ssl://prl.kryptex.network:8048`<br><sub>TLS, TCP 7048</sub> | `stratum+ssl://qtc.kryptex.network:8049`<br><sub>TLS, TCP 7049</sub> | - | - | - | - | compte Kryptex ou portefeuille | 8 |
| **[PearlFortune](https://pearlfortune.org/)** | `stratum+ssl://global.pearlfortune.org:443`<br><sub>TLS, certificat épinglé</sub> | - | - | - | - | - | adresse du portefeuille | 1 |
| **[LuckyPool](https://pearl.luckypool.io/)** | `stratum+ssl://pearl-eu1.luckypool.io:3360`<br><sub>TLS, certificat épinglé</sub> | `stratum+ssl://eu.lproute.com:5660`<br><sub>TLS, certificat épinglé</sub> | - | `stratum+ssl://qtc-eu.lproute.com:8610`<br><sub>TLS, certificat épinglé</sub> | `stratum+ssl://eu.lproute.com:3338`<br><sub>TLS, certificat épinglé</sub> | - | adresse du portefeuille | 19 |
| **[F2Pool](https://www.f2pool.com/coin/pearl)**<br><sub>[inscription](https://www.f2pool.com/user/signup)</sub> | `stratum+tcp://pearl.f2pool.com:5500`<br><sub>TCP seulement</sub> | `stratum+tcp://qtc.f2pool.com:4500`<br><sub>TCP seulement</sub> | - | - | - | - | nom du compte sur le pool | 1 |
| **[HeroMiners](https://pearl.herominers.com/)** | `stratum+ssl://de.pearl.herominers.com:1200`<br><sub>TLS</sub> | `stratum+ssl://de.quantus.herominers.com:1155`<br><sub>TLS</sub> | - | `stratum+ssl://de.qubitcoin.herominers.com:1195`<br><sub>TLS</sub> | `stratum+ssl://de.parano1d.herominers.com:1115`<br><sub>TLS</sub> | - | adresse du portefeuille | 15 |
| **[2Miners](https://2miners.com/prl-mining-pool)** | `stratum+ssl://prl.2miners.com:11818`<br><sub>TLS, TCP 1818</sub> | `stratum+ssl://qtc.2miners.com:13636`<br><sub>TLS, TCP 3636</sub> | - | - | - | - | adresse du portefeuille | 3 |
| **[miners.science](https://miners.science/coin/z0)** | - | - | `stratum+ssl://stratum.miners.science:8845`<br><sub>TLS</sub> | - | - | - | adresse du portefeuille | 5 |
| **[InnovPool](https://z0.innovpool.com/)**<br><sub>[inscription](https://z0.innovpool.com/)</sub> | - | - | `stratum+ssl://global.innovpool.com:24143`<br><sub>TLS, TCP 24133</sub> | - | - | `stratum+tcp://global.innovpool.com:24233`<br><sub>TCP seulement</sub> | adresse du portefeuille | 12 |
| **[Suprnova](https://noid.suprnova.cc/)** | - | - | - | - | `stratum+ssl://noid.suprnova.cc:3341`<br><sub>TLS, TCP 3337</sub> | `stratum+ssl://trai.suprnova.cc:8686`<br><sub>TLS, TCP 8684</sub> | adresse du portefeuille | 1 |

Le mineur en terminal offre la même chose dans son fichier de configuration (`LiteMiner --init` crée un exemple) :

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

`backup_pools` accepte jusqu'à huit pools ; le mineur revient de lui-même au pool principal dès qu'il fonctionne de nouveau. `tcp_fallback` n'utilise le port non chiffré que si TLS ne parvient pas du tout à se connecter. `proxy` fait passer la connexion au pool par SOCKS5 (l'identifiant et le mot de passe vont dans `LITEMINER_PROXY_USERNAME` et `LITEMINER_PROXY_PASSWORD`), et `doh_url` résout l'adresse du pool via DNS over HTTPS.

## Options de la CLI

**Dans l'application de bureau, tout cela se règle avec des cases à cocher : vous pouvez sauter cette section.** Pour le terminal, voici toutes les options du mineur, tirées du programme lui-même pour cette version :

| Option | Description |
|---|---|
| `-V`, `--version` | afficher la version et le build, puis quitter |
| `-a`, `--algorithm` `ALGORITHM` | `pearl` (par défaut), `quantus` / `qpow` / `qtc`, `z0`, `qubitcoin`, `parano1d`, `tenrai` ; sur le processeur : `randomx` (Monero), `qrl`, `tari-rx`, `epic`, `zephyr`, `salvium`, `xdag`, `etica` |
| `--config` `CONFIG` | fichier de configuration JSON (par défaut : `miner.json` pour Pearl, `quantus.json` pour Quantus et, pour les autres, le nom de la crypto, comme `z0.json` ou `monero.json`) |
| `-o`, `--pool` `POOL` | adresse du pool avec le port : `stratum+ssl://host:port` ou `stratum+tcp://host:port` |
| `-u`, `--wallet` `WALLET` | adresse du portefeuille ou compte du pool |
| `-w`, `--worker` `WORKER` | nom du worker (par défaut : `rig1`) |
| `-p`, `--password` `PASSWORD` | mot de passe du pool (par défaut : `x`) |
| `--devices` `DEVICES` | `all` (par défaut : GPU CUDA ou Metal et GPU non NVIDIA OpenCL) ou numéros séparés par des virgules / `opencl:N` ; chaque GPU tourne dans son propre processus isolé |
| `--list-devices` | lister les GPU et les monnaies que chacun peut miner, puis quitter (avec `--log-format json` : en JSON) |
| `-B`, `--benchmark` | benchmark : sur votre pool et votre portefeuille s’ils sont définis, sinon en ligne, avec passage automatique hors ligne |
| `--benchmark-seconds` `BENCHMARK_SECONDS` | durée du benchmark après la préparation des GPU (par défaut : 900 secondes ; `0` : jusqu’à l’arrêt) |
| `--worker-per-gpu` | avec plusieurs GPU : un worker distinct sur le pool pour chacun, nommé <worker>_gpuN ; par défaut, tous les GPU minent sous un seul nom |
| `--stop-file` `PATH` | s’arrêter proprement (chaque GPU termine son travail en cours) dès que ce fichier existe |
| `--no-autotune` | utiliser les réglages de calcul de la configuration sans réglage automatique ; l’adaptation à la charge et à la VRAM reste active |
| `--autotune` | Pearl à pleine vitesse : au démarrage, mesurer et choisir les réglages de calcul (jusqu’à 4 min sans miner) au lieu de ceux intégrés pour l’architecture ; le résultat est conservé pour les démarrages suivants |
| `--background` | mode automatique : pleine vitesse tant que le GPU est libre ; laisse la place aux jeux et aux autres programmes GPU et se met en pause tant qu’ils ont besoin de toute la carte |
| `--idle-only` | pleine vitesse uniquement quand personne n’utilise l’ordinateur (ni clavier ni souris pendant `--idle-seconds`) ; en pause le reste du temps, la connexion au pool reste ouverte ; sous Windows, laisse aussi la place aux autres programmes GPU, comme le mode automatique |
| `--idle-seconds` `IDLE_SECONDS` | secondes sans clavier ni souris avant de commencer à miner (10..86400, par défaut : 120) ; active `--idle-only`, sauf avec `--cpu-mode idle` |
| `--no-load-pause` | ne pas se mettre en pause quand d’autres programmes chargent fortement le GPU, mais continuer au niveau le plus bas ; active `--background` si `--idle-only` n’est pas indiqué |
| `--cpu` | miner aussi Monero ou une autre crypto sur le processeur, en plus des cartes graphiques, avec son propre pool et son portefeuille (`--cpu-pool`, `--cpu-wallet`) ; pour miner uniquement sur le processeur, utilisez `--algorithm randomx` |
| `--cpu-coin` `COIN` | crypto pour `--cpu` : `monero` (par défaut), `qrl`, `tari-rx`, `epic`, `zephyr`, `salvium`, `xdag`, `etica` |
| `--cpu-pool` `POOL` | pool de cette monnaie pour `--cpu` (`stratum+ssl://host:port`) |
| `--cpu-wallet` `WALLET` | adresse de cette monnaie ou compte du pool pour `--cpu` |
| `--cpu-mode` `{auto,full,idle}` | `auto` (par défaut) : moins de threads pendant que vous utilisez l'ordinateur ou que des programmes ont besoin du processeur, encore moins pendant un jeu en plein écran ; `full` : toujours tous les threads ; `idle` : seulement quand personne n'utilise l'ordinateur |
| `--cpu-threads` `N` | nombre maximal de threads de minage sur le processeur (par défaut : selon ses caches, mesuré une fois) |
| `--mine-on-battery` | continuer à miner sur batterie (par défaut : pause jusqu’au retour sur secteur ; sur batterie, le hashrate est généralement bien plus faible) |
| `--allow-sleep` | laisser l’ordinateur se mettre en veille selon son minuteur d’inactivité pendant le minage (par défaut, il reste éveillé tant qu’un GPU mine ; l’écran peut quand même s’éteindre) |
| `--oc` `{off,eco,profit,boost}` | fréquences et limite de puissance des GPU : off (par défaut) n’y touche pas ; eco cherche le meilleur hashrate par watt (tension du cœur, limite de puissance et fréquences inutiles à la monnaie plus basses) ; profit mesure des réglages à partir de la fréquence de travail vers le bas et utilise celui qui rapporte le plus après l’électricité (--power-price ; vérifié toutes les 6 heures sur les prix des 6 dernières heures, changement seulement pour 3 % de plus ; pause tant que chaque réglage perd de l’argent) ; boost cherche le hashrate le plus élevé (fréquence du cœur plus haute tant que cela rapporte et que les résultats restent corrects). La limite de puissance et la tension ne dépassent jamais les valeurs d’usine. NVIDIA uniquement pour l’instant ; nécessite les droits d’administrateur (Windows demande une fois par session) ou root. Les réglages d’origine reviennent en pause, au ralentissement et à la sortie |
| `--oc-replace` | avec --oc eco, profit ou boost : partir des réglages d’usine sur les GPU dont les fréquences ou la limite de puissance ont été modifiées par un autre programme (MSI Afterburner, OC de HiveOS) ou par l’utilisateur ; sinon, ces réglages servent de point de départ. Dans tous les cas, ils reviennent quand le minage s’arrête |
| `--oc-search-while-drawing` | avec --oc : chercher les réglages même pendant qu'un autre programme dessine sur le GPU (un écran, un bureau à distance) ; par défaut la recherche attend que cela cesse, car le dessin fausse ses mesures |
| `--power-price` `PRICE` | avec --oc profit : le prix de l’électricité par kWh (dans --power-currency) ; sans lui, le mode profit utilise le réglage au meilleur hashrate par watt, comme eco |
| `--power-currency` `CODE` | la devise de --power-price (USD par défaut ; les autres via des taux de change quotidiens publics) |
| `--fan-target` `C` | maintenir chaque GPU près de cette température pendant le minage (50..85 C) en réglant la vitesse des ventilateurs : plus chaud - plus vite tout de suite, plus froid - plus lent après un moment, aucun changement près de la cible. Désactivé par défaut (le pilote ou un autre programme gère les ventilateurs). NVIDIA uniquement pour l’instant ; droits d’administrateur (Windows demande une fois par session) ou root. Les ventilateurs reviennent à leur contrôle précédent quand le GPU cesse de miner ; un programme qui gère lui-même les ventilateurs (MSI Afterburner) le désactive |
| `--fan-min` `PERCENT` | avec --fan-target : la vitesse minimale des ventilateurs en pourcentage (0 par défaut : la plus basse que le pilote permet) |
| `--oc-reset` | oublier les réglages trouvés par --oc et ses relevés d’échecs sur tous les GPU, après les avoir affichés et demandé confirmation ; la prochaine exécution de --oc cherche à nouveau. Les réglages du GPU eux-mêmes ne changent pas. Arrêtez d’abord le minage ; sous Linux, lancez-le en root, comme --oc |
| `--api-port` `API_PORT` | port de l’API JSON locale en lecture seule (4280 par défaut, sélection automatique si occupé) |
| `--api-endpoint-file` `PATH` | écrire le port utilisé par l’API locale et l’identifiant de session dans ce fichier |
| `--api-bind` `API_BIND` | adresse d’écoute de l’API : uniquement `127.0.0.1` (par défaut), `::1` ou `localhost` |
| `--no-api` | désactiver l’API JSON locale (l’application de bureau en a besoin) |
| `--thermal` `{auto,custom,off}` | protection thermique : `auto` (par défaut : le chip ralentit au-dessus de 85 °C, se met en pause à 90 °C et reprend sous 80 °C sur toute carte ; la mémoire suit la limite du pilote quand il fournit sa température), `custom` (`--thermal-soft/hard/resume` ; choisi automatiquement s’ils sont indiqués) ou `off` |
| `--thermal-gpu` `LABEL=SOFT:HARD:RESUME` | limites de la puce pour un GPU, par exemple `gpu1=80:88:75` (à répéter pour chaque GPU ; pas avec `--thermal off`) |
| `--thermal-soft` `THERMAL_SOFT` | température de la puce (°C) au-delà de laquelle le mineur ralentit |
| `--thermal-hard` `THERMAL_HARD` | température de la puce (°C) à laquelle le minage se met en pause |
| `--thermal-resume` `THERMAL_RESUME` | température de la puce (°C) en dessous de laquelle le minage reprend |
| `--thermal-memory-soft` `THERMAL_MEMORY_SOFT` | température de la mémoire (°C) au-delà de laquelle le mineur ralentit |
| `--thermal-memory-hard` `THERMAL_MEMORY_HARD` | température de la mémoire (°C) à laquelle le minage se met en pause |
| `--thermal-memory-resume` `THERMAL_MEMORY_RESUME` | température de la mémoire (°C) en dessous de laquelle le minage reprend |
| `-v`, `--verbose` | afficher davantage d’informations de diagnostic |
| `--no-color` | sortie console sans couleurs |
| `--log-file` `LOG_FILE` | logs/liteminer.log - journal (par défaut dans le répertoire d’exécution de l’utilisateur ; rotation à 10 Mo, 3 fichiers conservés) |
| `--no-log-file` | ne pas écrire de fichier journal |
| `--log-format` `{text,json}` | sortie console : `text` (par défaut) ou un enregistrement JSON par ligne (pour les scripts) |
| `--no-update-check` | ne pas rechercher de nouvelle version (par défaut, la page publique des versions est lue toutes les 3 à 4 heures ; seuls le nom et la version du programme sont envoyés) |
| `--no-anonymous-telemetry` | ne pas envoyer de données d'utilisation anonymes (par défaut, environ une fois par jour : hashrate, modèle de carte graphique, fréquences, consommation, températures et codes d'erreur sous un identifiant aléatoire ; jamais le portefeuille, le pool, ni le nom du worker ou de l'ordinateur) |
| `--gui` | ouvrir l’application de bureau (sous Windows aussi `LiteMiner-GUI.exe`) |
| `--init` | créer les configurations d’exemple de toutes les monnaies (`miner.example.json`, `quantus.example.json` et autres) dans le dossier courant |
| `--runtime-info` | afficher le dossier des fichiers décompressés du programme |
| `--verify-package` | vérifier tous les fichiers du programme avec leurs sommes de contrôle intégrées |

Exemples courants :

```bash
LiteMiner --list-devices                                # quels GPU LiteMiner voit et quelles monnaies chacun peut miner
LiteMiner -a quantus ... --devices 0,2                  # miner uniquement sur les GPU 0 et 2
LiteMiner -a pearl ... --background                     # mode automatique : laisser la place aux jeux et aux autres programmes GPU
LiteMiner -a pearl ... --idle-only --idle-seconds 300   # miner seulement après 5 minutes sans clavier ni souris
LiteMiner -a quantus ... --thermal-gpu gpu1=78:86:72    # limites de température propres à une carte
LiteMiner -B -a pearl --benchmark-seconds 300           # benchmark de 5 minutes, sans portefeuille
LiteMiner -a pearl ... --oc eco                         # le meilleur hashrate par watt ; droits d'administrateur requis

# Monero sur le processeur en plus des GPU
LiteMiner -a pearl ... --cpu --cpu-coin monero --cpu-pool stratum+ssl://xmr.kryptex.network:8029 --cpu-wallet YOUR_XMR_WALLET

# Monero sur le processeur seul
LiteMiner -a monero -o stratum+ssl://xmr.kryptex.network:8029 -u YOUR_XMR_WALLET -w rig1
```

## Statistiques et journaux

**Console.** Toutes les 30 secondes, le mineur affiche un tableau avec la vitesse, la température, le ventilateur, la puissance, l'efficacité, les shares acceptés et rejetés et l'état de chaque GPU ; entre deux tableaux, une ligne par événement (nouveau travail, share, reconnexion, protection thermique). Avec `--log-format json`, la console affiche à la place un enregistrement JSON par ligne, prêt pour `jq` ou un collecteur de journaux.

**Fichier journal.** `logs/liteminer.log`, dans le répertoire de données d’exécution de l’utilisateur. Il tourne à 10 Mo, et trois fichiers sont conservés. `--log-file` le déplace, `--no-log-file` le désactive.
En cas de lancements parallèles depuis le même dossier, chaque instance utilise son propre journal par défaut (`liteminer.log`, `liteminer-2.log`, etc.).

**API locale.** Une petite API JSON en lecture seule sur `127.0.0.1:4280`. L'application de bureau l'utilise, et vos scripts et tableaux de bord le peuvent aussi :

| Point d'accès | Renvoie |
|---|---|
| `GET /api/v1/summary` | totaux du rig : version, algorithme, durée de fonctionnement, état, vitesse totale et son unité, shares (acceptés, rejetés, en attente), température maximale, puissance, énergie, pools |
| `GET /api/v1/devices` | la même chose pour chaque GPU : nom, état, vitesse, shares, température, ventilateur, puissance, pool |
| `GET /api/v1/health` | `ok`, `starting`, `degraded` ou `down` (HTTP 503 si `down`), pour les scripts de surveillance |
| `GET /api/v1/history` | la dernière heure de chaque GPU par pas de 5 secondes : vitesse, température, puissance |

```bash
curl -s http://127.0.0.1:4280/api/v1/summary
```

```json
{"api_version":1,"product":"LiteMiner","version":"1.0.1","algorithm":"quantus","uptime_seconds":180.4,
 "health":"ok","devices":1,"device_states":{"mining":1},"rate":518.6,"unit":"MH/s","rate_window_seconds":60,
 "shares":{"accepted":2,"rejected":0,"submitted":2,"lost_unacknowledged":0,"discarded_stale":0,"verification_rejected":0,"pending":0},
 "max_temperature_c":64,"power_w":196.0,"pools":["qtc.kryptex.network:8049"]}
```

Si le port par défaut de la CLI est occupé, elle choisit un port libre et indique l’URL effective dans le journal. Utilisez `--api-port` pour fixer le port.

L'API n'écoute que sur l'interface de bouclage (`--api-bind` accepte `127.0.0.1`, `::1` ou `localhost`), vérifie l'en-tête `Host` contre le DNS rebinding et ne renvoie jamais de portefeuille, de mot de passe ni aucune valeur de configuration. **Elle n'a volontairement aucun point d'accès de contrôle :** rien sur le réseau ne peut arrêter, reconfigurer ou rediriger votre mineur. Pour l'arrêter depuis un script, utilisez `--stop-file CHEMIN` (dès que le fichier existe, chaque GPU termine son travail en cours et le mineur se ferme) ou envoyez Ctrl+C / SIGINT.

**HiveOS** reçoit le hashrate de chaque GPU (associé par bus PCI) via les statistiques standard des mineurs personnalisés ; les températures et les ventilateurs sont lus par Hive lui-même.

**Télémétrie anonyme.** Environ une fois par jour, ainsi qu'après une panne du pilote ou lorsque `--oc` a trouvé des réglages, LiteMiner envoie un petit rapport (32 Ko au maximum) : modèles de cartes graphiques, hashrates, fréquences, consommation, températures, temps pendant lequel chaque carte a miné, a été en pause ou a partagé le GPU avec d'autres programmes, versions du pilote et du système, modèle du processeur (s'il mine), utilisation du PC via le Bureau à distance ou sur batterie, codes d'erreur et un identifiant aléatoire qui change tous les 30 jours. Il ne contient jamais de portefeuille, de pool, de nom de worker ou d'ordinateur, de chemin de fichier ni de numéro de série. Le serveur ne conserve pas les adresses IP : il compte seulement les requêtes sous un hachage supprimé à la fin du mois. Le dernier rapport reste dans `anonymous-telemetry-last.json` (`%LOCALAPPDATA%\LiteMiner`, Linux: `~/.cache/LiteMiner`) et peut être lu. Pour désactiver la télémétrie, utilisez `--no-anonymous-telemetry` ou la case de l'application dans Paramètres, Avancé. Si un pool passe par un proxy ou DoH, rien n'est envoyé.

## GPU et hashrate

Résultats réels de LiteMiner 1.0.1 et de ses builds récents sur 70 modèles de GPU. Un `?` signifie que nous n'avons pas encore mesuré cette combinaison, pas qu'elle ne fonctionne pas.

#### GeForce et TITAN

| GPU | PRL maintenant, TH/s | PRL après le hard fork, TH/s | QTC / z0, MH/s | Qubitcoin, GH/s | Parano1d, MH/s | Tenrai, MH/s | Dernier test |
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

#### Cartes de minage (CMP, P104)

| GPU | PRL maintenant, TH/s | QTC / z0, MH/s | Dernier test |
|---|---:|---:|---|
| CMP 90HX | 65.4 | 345.5 | 2026-12 |
| CMP 70HX | 55.2 | 211.8 | 2026-11 |
| CMP 50HX | 43.9 | 371.5 | 2026-11 |
| CMP 40HX | 55.2 | 250.8 | 2026-11 |
| CMP 30HX | 1.16 | 159.0 | 2026-11 |
| P104-100 | 6.17 | 50.2 | 2026-11 |

#### Stations de travail et centres de données

| GPU | PRL maintenant, TH/s | QTC / z0, MH/s | Dernier test |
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

| GPU | PRL maintenant, TH/s | PRL après le hard fork, TH/s | QTC / z0, MH/s | Qubitcoin, GH/s | Tenrai, MH/s | Dernier test |
|---|---:|---:|---:|---:|---:|---|
| RX 9070 XT | 137.7 | 71.5 | 304.3 | 2.90 | 3.88 | 2026-12 |
| RX 9060 XT | 70.7 | ? | 160.3 | ? | ? | 2026-11 |
| RX 7900 XT | 48.0 | ? | 334.3 | ? | ? | 2026-11 |
| RX 7900 XTX | 59.6 | 19.3 | 396.4 | 3.54 | 4.91 | 2026-12 |
| RX 7800 XT | 31.8 | ? | 235.2 | ? | ? | 2026-11 |

Votre carte n'y figure pas, ou elle est plus lente qu'ici ? Lancez `LiteMiner -B` (15 minutes par défaut) et envoyez-nous le résultat à [lmsupp@proton.me](mailto:lmsupp@proton.me).

## Où LiteMiner range ses fichiers

| Quoi | Windows | Linux |
|---|---|---|
| Paramètres de l'application de bureau | `%LOCALAPPDATA%\LiteMiner\data` | `~/.local/share/liteminer` |
| Configuration du mineur en terminal | `miner.json`, `quantus.json` et `<coin>.json` dans le dossier courant | idem ; pour les paquets, `~/.local/share/liteminer` |
| Journaux | `%LOCALAPPDATA%\LiteMiner\runtime\logs\liteminer.log` | `~/.cache/LiteMiner/runtime/logs/liteminer.log` |

Le programme est portable : chaque EXE contient tout ce dont il a besoin et vérifie ses propres fichiers à chaque démarrage. Une nouvelle version décompressée dans un autre dossier conserve vos paramètres, et les anciennes versions décompressées sont supprimées automatiquement.

## Dépannage

<details>
<summary><b>« No GPU found that LiteMiner can use » (aucun GPU utilisable trouvé)</b></summary>

Installez le pilote le plus récent de [NVIDIA](https://www.nvidia.com/Download/index.aspx) ou d'[AMD](https://www.amd.com/en/support). Chez NVIDIA, Pearl nécessite Pascal (GTX 10) ou plus récent (après le hard fork : TITAN V, RTX 20 ou plus récent) et Quantus Maxwell (GTX 900) ou plus récent. `LiteMiner --list-devices` montre quels GPU le mineur voit et quelles monnaies chacun peut miner.
</details>

<details>
<summary><b>L'antivirus a supprimé LiteMiner</b></summary>

La plupart des antivirus signalent les mineurs par catégorie, et non à cause d'une menace précise. Comparez le fichier avec `SHA256SUMS.txt` et le rapport VirusTotal de la section [Téléchargements et sommes de contrôle](#téléchargements-et-sommes-de-contrôle), puis ajoutez le dossier de LiteMiner aux exclusions. LiteMiner essaie de décompresser ses fichiers de programme dans `.liteminer-runtime-v2`, d’abord sous `%TEMP%`, puis à côté de l’EXE, puis sous `%LOCALAPPDATA%`. S'il ne démarre toujours pas, le message d'erreur indique les dossiers qu'il a essayés : ajoutez-les aussi aux exclusions ou autorisez-les dans AppLocker.
</details>

<details>
<summary><b>« Already mining in another LiteMiner » (code de sortie 8)</b></summary>

Une seule copie de LiteMiner peut utiliser un GPU à la fois. Fermez l'autre copie (ou l'application de bureau, qui lance son propre mineur), ou attribuez à chaque copie ses propres GPU avec `--devices`.
</details>

<details>
<summary><b>LiteMiner mine, mais le pool n'affiche rien</b></summary>

Les pools affichent un nouveau worker 15 à 20 minutes après son premier share accepté, et une carte lente peut rester 30 minutes ou plus sans en trouver. Ouvrez la page du portefeuille ou du compte exact que vous avez saisi. Certains pools acceptent n'importe quel texte comme identifiant : une faute de frappe dans le portefeuille n'arrête donc pas le minage ; si l'adresse ne ressemble pas à celles de cette monnaie, le journal le signale. S'il n'y a aucune connexion, vérifiez le port : `stratum+ssl://` correspond au port chiffré, `stratum+tcp://` au port non chiffré, et sans l'un ni l'autre LiteMiner le découvre tout seul.
</details>

<details>
<summary><b>Erreurs TLS sur un Linux minimal ou dans un conteneur</b></summary>

Installez `ca-certificates` : LiteMiner vérifie les certificats des pools avec le magasin du système et ne mine pas sur une connexion non vérifiée.
</details>

<details>
<summary><b>Le minage ne démarre pas dans HiveOS</b></summary>

Ouvrez la console avec `miner` ou lisez `/var/log/miner/custom/liteminer.log` ; les arguments créés à partir de la Flight Sheet sont dans `/hive/miners/custom/liteminer/liteminer.args`. Causes fréquentes : la Pool URL est celle d’une autre monnaie (LiteMiner prend la monnaie dans l’adresse d’un pool connu) ; le pool refuse l’identifiant (vérifiez le portefeuille ou l’identifiant `krx...` ; un identifiant e-mail demande `%WAL%/%WORKER_NAME%`) ; le rig manque de mémoire (chaque GPU a besoin d’environ 200 Mo) ; une copie abîmée après un téléchargement raté (`/hive/miners/custom/custom-get <Installation URL> -f`) ; une ancienne image HiveOS (`hive-replace -s -y`). Le pool affiche ses statistiques 15-20 minutes après le démarrage ; le tableau de bord Hive et la console `miner` montrent le hashrate plus tôt. « Its mining kernel failed the startup check » : réinitialisez le profil d’overclocking (un profil réglé pour un autre algorithme calcule souvent faux ici). Une carte lente peut mettre 30 minutes ou plus à trouver un share (Pearl sur une GTX 10 / P104-100) : ne réglez pas le redémarrage du watchdog « pas de shares » plus court que cela. Une carte chaude ralentit dès 85 C et se met en pause à 90 C, le tableau de bord affiche alors moins ou 0 : laissez l'autofan de Hive la refroidir, ou ajoutez `--thermal off` dans Extra config si le contrôle des ventilateurs et la température critique de Hive protègent déjà le rig.
</details>

<details>
<summary><b>Comment mettre à jour ?</b></summary>

Quittez d'abord la copie en cours : clic droit sur l'icône de LiteMiner près de l'horloge puis *Quitter*, ou Ctrl+C dans le terminal. Téléchargez ensuite la nouvelle version et lancez-la. L'application garde ses réglages dans votre dossier utilisateur, il n'y a donc rien à saisir de nouveau. Si vous minez avec un script de démarrage, recopiez votre portefeuille et les autres réglages de l'ancien fichier `start_LiteMiner_*` dans le nouveau avant de le remplacer. Paquets Linux : installez le nouveau paquet par-dessus l'ancien.
</details>

<details>
<summary><b>Les jeux saccadent pendant le minage</b></summary>

Choisissez le mode *Automatique* dans l'application (`--background` dans le terminal) : il laisse le GPU aux jeux et se met en pause tant qu'ils ont besoin de toute la carte. Le mode *Seulement quand l’ordinateur est inutilisé* (`--idle-only`) ne mine que pendant votre absence. Sur les cartes AMD sous Linux, le mode *Automatique* ne fonctionne pas encore : utilisez-y `--idle-only`.
</details>

## Assistance

Questions, signalements de bugs et résultats de benchmark : [lmsupp@proton.me](mailto:lmsupp@proton.me).

Ou écrivez-nous : Telegram [@liteminergpu](https://t.me/liteminergpu) · Discord [liteminer.support](https://discord.com/users/1572214196995624980)

Avant d'écrire, lancez `LiteMiner --list-devices` et joignez sa sortie avec `logs/liteminer.log`.

## Licence

LiteMiner est gratuit à télécharger et à utiliser, avec les frais de développeur de 2% indiqués plus haut. Le code source n'est pas publié.

Le minage consomme de l'électricité : surveillez les températures, votre facture d'électricité et la législation de votre pays. LiteMiner est fourni tel quel, sans aucune garantie. La décompilation, la modification et toute autre opération similaire sur le programme sont strictement interdites, à l'exception des bibliothèques tierces qu'il contient. Il est interdit de redistribuer LiteMiner au sein de programmes susceptibles de nuire à l'ordinateur (« virus »), ainsi que dans tout autre cas contraire à la législation de votre pays. Il est interdit d'utiliser LiteMiner sur des ordinateurs dont les propriétaires ne vous ont pas autorisé à installer et/ou utiliser un mineur de cryptomonnaie.
