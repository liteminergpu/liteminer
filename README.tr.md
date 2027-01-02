<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a> · <b>Türkçe</b> · <a href="README.vi.md">Tiếng Việt</a></p>

<p align="center"><img src="assets/banner.png" width="880" alt="LiteMiner. Light, yet fast."></p>

<p align="center"><b>NVIDIA ve AMD ekran kartlarıyla Pearl, Quantus ve diğer coinleri, işlemciyle Monero kazmanın basit yolu.</b></p>

<p align="center">
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/liteminergpu/liteminer?label=release&color=6b5bff"></a>
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Downloads" src="https://img.shields.io/github/downloads/liteminergpu/liteminer/total?label=downloads&logo=github"></a>
<a href="https://hub.docker.com/r/liteminer/liteminer"><img alt="Docker pulls" src="https://img.shields.io/docker/pulls/liteminer/liteminer?logo=docker&logoColor=white"></a>
<a href="#hızlı-başlangıç"><img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20HiveOS-0a7bbb"></a>
<a href="#ekran-kartları-ve-hash-hızı"><img alt="GPUs" src="https://img.shields.io/badge/GPU-NVIDIA%20%7C%20AMD-76b900?logo=nvidia&logoColor=white"></a>
<a href="#coinler-algoritmalar-ve-geliştirici-payı"><img alt="Coins" src="https://img.shields.io/badge/coins-PRL%20%7C%20QTC%20%7C%20Z0%20%7C%20qhash%20%7C%20NOID%20%7C%20TRAI%20%7C%20XMR-e8a33d"></a>
<a href="#coinler-algoritmalar-ve-geliştirici-payı"><img alt="Dev fee" src="https://img.shields.io/badge/dev%20fee-2%25-555555"></a>
<a href="https://www.virustotal.com/gui/file/51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f"><img alt="VirusTotal" src="https://img.shields.io/badge/VirusTotal-report-394eff?logo=virustotal&logoColor=white"></a>
<a href="#destek"><img alt="Support" src="https://img.shields.io/badge/support-lmsupp%40proton.me-6d4aff?logo=protonmail&logoColor=white"></a>
<a href="https://t.me/liteminergpu"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-%40liteminergpu-26A5E4?logo=telegram&logoColor=white"></a>
<a href="https://discord.com/users/1572214196995624980"><img alt="Discord" src="https://img.shields.io/badge/Discord-liteminer.support-5865F2?logo=discord&logoColor=white"></a>
<a href="#lisans"><img alt="License" src="https://img.shields.io/badge/license-freeware%2C%20closed%20source-lightgrey"></a>
</p>

LiteMiner her zaman istediğiniz madencilik programı: her GPU mimarisi için ayarlanmış güncel algoritmalar, kullanışlı bir masaüstü uygulaması (GUI) ya da terminal madencisi (CLI), otomatik coin seçimi, yedek havuzlar, işe yarar ipuçları ve kolay okunan bir günlük. Bir rig'de tam hızda çalışabilir ya da günlük kullandığınız bilgisayarda arka planda sessizce çalışıp ekran kartını oyunlara ve diğer programlara bırakabilir. Windows, Linux ve HiveOS için.

## İçindekiler

- [Ekran görüntüleri](#ekran-görüntüleri)
- [Öne çıkanlar](#öne-çıkanlar)
- [Hızlı başlangıç](#hızlı-başlangıç): [Windows](#windows) · [Linux](#linux) · [HiveOS](#hiveos) · [Docker ve GPU kiralama](#docker-ve-gpu-kiralama-vastai-cloreai-runpod-ve-diğer-gpu-bulutları)
- [İndirmeler ve sağlama toplamları](#indirmeler-ve-sağlama-toplamları)
- [Coin'ler, algoritmalar ve geliştirici payı](#coinler-algoritmalar-ve-geliştirici-payı)
- [Desteklenen havuzlar](#desteklenen-havuzlar)
- [CLI seçenekleri](#cli-seçenekleri)
- [İstatistikler ve günlükler](#istatistikler-ve-günlükler)
- [Ekran kartları ve hash hızı](#ekran-kartları-ve-hash-hızı)
- [LiteMiner dosyalarını nerede tutar](#liteminer-dosyalarını-nerede-tutar)
- [Sorun giderme](#sorun-giderme)
- [Destek](#destek)
- [Lisans](#lisans)

## Ekran görüntüleri

<p align="center"><img src="assets/gui-dashboard-tr.png" width="880" alt="Grafik arayüz (GUI)"><br><sub>Grafik arayüz (GUI)</sub></p>

<p align="center"><img src="assets/cli-rig.png" width="880" alt="Konsol madencisi (CLI)"><br><sub>Konsol madencisi (CLI)</sub></p>

<details>
<summary><b>Daha fazla ekran görüntüsü: kurulum yardımcısı ve ayarlar</b></summary>
<br>
<p align="center"><img src="assets/gui-wizard-tr.png" width="49%" alt="Kurulum yardımcısı"> <img src="assets/gui-settings-tr.png" width="49%" alt="Ayarlar: ekran kartlarının coinleri"></p>
<p align="center"><img src="assets/gui-processor-tr.png" width="49%" alt="Ayarlar: işlemcinin coinleri"> <img src="assets/gui-cards-tr.png" width="49%" alt="Ayarlar: ekran kartlarının frekansları ve gücü"></p>
</details>

## Öne çıkanlar

**1. Belgeleri karıştırmak yerine birkaç tıklamayla kazmaya başlayın.** Arşivi açın, `LiteMiner-GUI` uygulamasını başlatın ve birkaç basit soruyu yanıtlayın. Kurulum yardımcısı cüzdanın ve havuzun ne olduğunu açıklar, en yakın havuz sunucusunu seçer, adresinizi kontrol eder ve kazmaya başlar; daha önce kripto parayla hiç uğraşmamış olsanız bile. Uygulama 11 dilde kullanılabilir. Terminali mi tercih ediyorsunuz? Aynı madenci orada tek bir komutla başlar.

**2. Hızlı ve dürüst rakamlarla.** Her GPU mimarisinin kendi yerleşik ayarları vardır; Pearl'de madenci bunları ayrıca kartınıza göre ince ayarlayabilir. Her değişiklikten sonra hızı kendi ve kiralık ekran kartlarımızda yeniden ölçeriz. [Hash hızı tablosu](#ekran-kartları-ve-hash-hızı), LiteMiner'ın test edilen her kartta gerçekte ne elde ettiğini gösterir: yalnızca gerçek ölçümler, tahmin yok, yukarı yuvarlama yok.

**3. Eksikliğini hissettiğiniz özellikler.** Şu anda daha çok kazandıran coin'i kazın, başka bir coin daha kârlı hâle gelince otomatik olarak ona geçin. Bir oyun başlattığınızda ya da GPU'yu başka bir şekilde kullandığınızda madenci bunu fark eder ve sizi rahatsız etmemek için yükünü azaltır. Pille çalışırken duraklama, uyku modunu yalnızca madencilik sırasında engelleme, GPU'yu aşırı ısınmaya karşı koruma, havuz ve ağ arızalarından sonra kendi kendine toparlanma ve çok daha fazlası. Bu özelliklerin her biri tek tıklamayla ayarlanır.

Ve hiç düşünmeniz gerekmeyecek birkaç şey:

- **Ekran kartı ayarını sizin yerinize yapar.** Bir hedef seçin, LiteMiner kartınıza uygun ayarları kendisi bulsun:
  - **Kâr (uygulamada: En yüksek kâr): elektrik faturasından sonra elinizde kalan en yüksek kazanç.** *Boost* elektriğin fiyatına, *Eko* ise coin'in fiyatına bakmaz. *Kâr* ikisini de hesaba katar. Kulağa garip gelse de *Eko* her zaman en kârlı mod değildir: elektrik düşüldükten sonra daha çok kazanmak için çoğu zaman verimlilikten biraz ödün vermek gerekir, çünkü fazladan hashrate, fazladan elektriğin maliyetinden daha çok kazandırır. LiteMiner kendi kartınızın hashrate'ini ve tüketimini farklı ayarlarda ölçer ve en çok kazandıranı kullanır. Fiyatları 6 saatte bir yeniden kontrol eder ve başka bir ayar artık daha çok kazandırıyorsa ona geçer. Madencilik kazandırdığından fazlasına mal olduğunda duraklar, yeniden kârlı olunca devam eder. Sizin yalnızca elektrik fiyatınızı girmeniz yeterlidir. Böyle bir mod çok az madencilik programında var.
  - **Boost (En yüksek hashrate): en yüksek hashrate;** kartın fabrika güç sınırı içinde verebildiği kadar.
  - **Eko (Sessiz ve tasarruflu): watt başına en yüksek hashrate.** Kart daha serin ve sessiz çalışır.
  - **Her modda** ayarlar küçük adımlarla değişir, sonuçlar kontrol edilir ve ilk sorun belirtisinde LiteMiner bir adım geri döner. Güç sınırı ve voltaj asla fabrika değerlerinin üstüne çıkmaz; madencilik duraklar veya durursa kendi ayarlarınız hemen geri gelir. Siz bir mod seçmedikçe kartın ayarları olduğu gibi kalır ve kendi aracınızla yaptığınız undervolt veya güç sınırı çalışmaya devam eder. Şimdilik NVIDIA ekran kartları için.
- **Üç madencilik modu:** *En yüksek hız*; *Otomatik*: GPU boşken tam hız, ihtiyacınız olduğunda ise GPU'yu size bırakır; *Yalnızca bilgisayar kullanılmazken*.
- **Her GPU için ayrı işlem.** Bir kart hata verirse veya sürücüsü takılırsa, rig'in tamamı değil yalnızca o kart yeniden başlatılır.
- **Her karta uygun coin.** Farklı ekran kartları olan bir bilgisayarda masaüstü uygulaması aynı anda iki coin kazabilir; her birini, onunla daha çok kazanan kartlarda.
- **İşlemci de kazabilir:** Monero, QRL, Tari ve [diğer coinler](#coinler-algoritmalar-ve-geliştirici-payı); ekran kartlarının yanında veya tek başına. *Otomatik* modda, siz bilgisayarı kullanırken daha az iş parçacığı kullanır.
- **Çalışmaya devam eden havuzlar:** sertifika doğrulamalı TLS, en yakın sunucunun otomatik seçimi, en fazla sekiz yedek havuz, TLS'nin engellendiği yerlerde düz TCP, SOCKS5 proxy'leri ve DNS over HTTPS.
- **Salt okunur yerel API** panolar ve betikler için; istenirse JSON biçiminde günlükler.
- **Her share gönderilmeden önce CPU'da doğrulanır**; böylece GPU'daki bir hesaplama hatası asla reddedilen share'e dönüşmez.

## Hızlı başlangıç

### Windows

1. [En son sürümü indirin](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip) (`LiteMiner-1.0.1-windows-x64-portable.zip`).
2. Arşivi herhangi bir klasöre çıkarın.
3. **`LiteMiner-GUI.exe`** dosyasını başlatın. Gerisinde kurulum yardımcısı size yol gösterir.

Ya da yalnızca [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-GUI.exe) dosyasını indirin: aynı masaüstü uygulaması tek dosyada, arşivden çıkarmadan çalışır.

Terminali mi tercih ediyorsunuz? Cüzdanınızı (başka bir havuz kullanıyorsanız havuzu da) `start_LiteMiner_pearl.bat` veya `start_LiteMiner_quantus.bat` dosyasının başına yazıp çalıştırın. Bu dosyalar *Boost* modunda başlar ve Windows yönetici izni ister; dosyanın başında `OC=off` yazarsanız kartın ayarları olduğu gibi kalır. Ya da madenciyi doğrudan başlatın:

```bat
LiteMiner.exe -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
LiteMiner.exe -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1 --background
```

Ya da tek bir PowerShell komutuyla indirin, açın ve başlatın:

```powershell
irm https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip -OutFile LiteMiner.zip; Expand-Archive LiteMiner.zip .; .\LiteMiner-1.0.1-windows-x64\LiteMiner-GUI.exe
```

Gereksinimler: Windows 10 veya 11 (x64) ve güncel bir ekran kartı sürücüsü. Masaüstü uygulaması Windows 10 sürüm 1809 veya üstünü gerektirir; terminal madencisi (`LiteMiner.exe` ve `.bat` dosyaları) her Windows 10 x64 üzerinde çalışır.

> [!TIP]
> Henüz cüzdanınız yok mu? Ücretsiz bir [Kryptex hesabı](https://www.kryptex.com/register?ref=b629c482) Pearl, Quantus, Monero ve Tari için geçerlidir: kullanıcı adını (`krxXXXXXX`) cüzdan olarak girin; Kryptex de seçiminize göre BTC veya USDT olarak ödeme yapar.

### Linux

En hızlı yol: tek bir komut indirir, açar ve kazmaya başlar. `YOUR_WALLET` yerine kendi cüzdanınızı yazın (başka bir havuz kullanıyorsanız havuzu da değiştirin):

Pearl:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-1.0.1-linux-x64 && ./LiteMiner -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
```

Quantus:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-1.0.1-linux-x64 && ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1
```

Aynı klasörde masaüstü uygulaması da bulunur: `./LiteMiner-GUI`.

Farklı dağıtımlar için paketler:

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

`liteminer` paketi sunucular ve rig'ler için terminal madencisini içerir; `liteminer-gui` masaüstü uygulamasını ekler. Madenciyi hizmet olarak çalıştırmak için `sudo systemctl enable --now liteminer@YOUR_USER` kullanın; hizmet `~/.local/share/liteminer/miner.json` dosyasını okur. Ayrıntılar: `man liteminer`.

Gereksinimler: x86-64; terminal madencisi için glibc 2.28 veya daha yenisi (Ubuntu 20.04, Debian 10, RHEL 8 veya daha yenisi), masaüstü uygulaması için 2.34 veya daha yenisi (Ubuntu 22.04, Debian 12, Fedora 35, RHEL 9 veya daha yenisi); X11 veya Wayland. NVIDIA için özel sürücü (CUDA Toolkit gerekmez), AMD için ROCm gibi bir OpenCL sürücüsü gerekir. En küçük kurulumlu sistemler ve konteynerler TLS havuzları için ayrıca `ca-certificates` paketine ihtiyaç duyar.

### HiveOS

Hızlı kurulum için HiveOS arşivindeki README.md dosyasından PRL veya QTC uçuş sayfasını içe aktarın ve cüzdanınızı seçin.

HiveOS'ta Pearl'ün coin'i **PRL**, Quantus'unki **QUAN**'dır: oradaki QTC kısaltması başka bir coin'e (QubitCoin) aittir.

Bir Flight Sheet oluşturun: **Coin**: coin'iniz, **Wallet**: cüzdanınız, **Pool**: *Configure in miner*, **Miner**: *Custom*. Ardından **Setup Miner Config** düğmesine tıklayıp şunları doldurun:

| Alan | Değer |
|---|---|
| Miner name | `liteminer` (URL'den otomatik doldurulur) |
| Installation URL | `https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1.tar.gz` |
| Hash algorithm | `pearlhash`, `quantus`, `z0`, `qubitcoin`, `parano1d` veya `tenrai` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` veya `%WAL%/%WORKER_NAME%` |
| Pool URL | `stratum+ssl://prl.kryptex.network:8048` (Pearl) veya `stratum+ssl://qtc.kryptex.network:8049` (Quantus) |
| Pass | `x` |
| Extra config arguments | isteğe bağlı, ör. `--devices 0,2` veya `--thermal off` |

Flight Sheet'i rig'e uygulayın. Tüm GPU'lar sizin worker adınızla kazar (Extra config arguments içinde `--worker-per-gpu` ile her biri ayrı bir worker olur: `<worker>_gpuN`), Hive her GPU'nun hash hızını gösterir ve overclock ayarları Hive OC profilinizde kalır: `--oc` veya `--fan-target` eklemediğiniz sürece LiteMiner onlara dokunmaz. Günlük: `/var/log/miner/custom/liteminer.log`; konsol: Hive kabuğunda `miner`. Yalnızca ilk Pool URL kullanılır; `stratum+ssl://` veya `stratum+tcp://` olmayan bir adreste TLS otomatik algılanır. Extra config arguments birden fazla satır olabilir.

### Docker ve GPU kiralama (Vast.ai, Clore.ai, RunPod ve diğer GPU bulutları)

Docker için NVIDIA sürücüsü ve [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) kurulu bir Linux ana makinesi (ya da Docker Desktop ve WSL 2 kurulu Windows) gerekir. Konteyner yalnızca NVIDIA ekran kartlarını destekler.

```bash
docker run -d --name liteminer --gpus all --restart unless-stopped -v liteminer-data:/data \
  liteminer/liteminer:1.0.1 -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
docker logs -f liteminer
```

Konteyner, seçenekler yerine `LITEMINER_ALGORITHM`, `LITEMINER_POOL`, `LITEMINER_WALLET`, `LITEMINER_WORKER`, `LITEMINER_PASSWORD` ve `LITEMINER_DEVICES` ortam değişkenlerini de kabul eder. `/data` birimini koruyun: günlükler ve her GPU'nun ayar sonuçları oradadır, bu sayede yeniden başlatmadan sonra ayarlama tekrarlanmaz. `docker stop -t 60 liteminer`, her GPU'nun mevcut işini bitirmesini sağlar.

Bir GPU bulutunda `liteminer/liteminer:1.0.1` imajını seçin ve şablonun ortam değişkenlerinde `LITEMINER_ALGORITHM`, `LITEMINER_POOL` ve `LITEMINER_WALLET` değerlerini ayarlayın. Ya da CUDA içeren herhangi bir Ubuntu imajını (örneğin `nvidia/cuda:12.4.1-base-ubuntu22.04`) seçip başlangıç betiği (on-start script) olarak şunu kullanın:

```bash
apt-get update && apt-get install -y --no-install-recommends ca-certificates curl
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz -C /opt
cd /opt/LiteMiner-1.0.1-linux-x64 && nohup ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w cloud1 > /var/log/liteminer.log 2>&1 &
```

Örnekteki tüm ekran kartları kazar. Günlüğü `tail -f /var/log/liteminer.log` ile izleyin. Kiralık sunucular çoğu zaman bilerek sıcak çalışır: sıcaklıkları sağlayıcı yönetiyorsa `--thermal off` bu işi ona bırakır.

## İndirmeler ve sağlama toplamları

1.0.1 sürümünün tüm dosyaları [sürümler sayfasında](https://github.com/liteminergpu/liteminer/releases/latest). İndirdiğiniz dosyayı `SHA256SUMS.txt` ile karşılaştırmak için Windows'ta `certutil -hashfile DOSYA SHA256`, Linux'ta `sha256sum -c --ignore-missing SHA256SUMS.txt` komutunu çalıştırın.

| Platform | Dosya | Boyut | SHA-256 | Tarama |
|---|---|---:|---|---|
| Windows x64 (taşınabilir) | [`LiteMiner-1.0.1-windows-x64-portable.zip`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip) | 137.8 MB | <sub>`51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f) |
| Windows x64 (yalnızca masaüstü uygulaması) | [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-GUI.exe) | 152.9 MB | <sub>`08e13b9411a4f7176e2d3798488618c0cf6590dfdd724eac0b5c833b7b31b76c`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/08e13b9411a4f7176e2d3798488618c0cf6590dfdd724eac0b5c833b7b31b76c) |
| Linux x64 | [`LiteMiner-1.0.1-linux-x64-portable.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz) | 133.6 MB | <sub>`5a5e1d974837d97f4a2a8904c2c54ac28622c2f941f73da5afc78e5bf9532f1c`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5a5e1d974837d97f4a2a8904c2c54ac28622c2f941f73da5afc78e5bf9532f1c) |
| HiveOS | [`liteminer-1.0.1.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1.tar.gz) | 41.6 MB | <sub>`183766b5482c8e4fcb7a4dea521beac703a6780691fe2ceaca8528c21a0977fe`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/183766b5482c8e4fcb7a4dea521beac703a6780691fe2ceaca8528c21a0977fe) |
| Docker (derleme bağlamı) | [`LiteMiner-1.0.1-docker.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-docker.tar.gz) | 41.6 MB | <sub>`6508b79d13b743d5b9cc7554b4f88b661dc707e6db3716c0656e00792248e8f7`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/6508b79d13b743d5b9cc7554b4f88b661dc707e6db3716c0656e00792248e8f7) |
| Debian / Ubuntu (terminal madencisi) | [`liteminer_1.0.1_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer_1.0.1_amd64.deb) | 41.7 MB | <sub>`9f77905d856a70c3194ff069410c5b0273c582ca6b9b7d91bafc2216be77654f`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/9f77905d856a70c3194ff069410c5b0273c582ca6b9b7d91bafc2216be77654f) |
| Debian / Ubuntu (masaüstü uygulaması) | [`liteminer-gui_1.0.1_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-gui_1.0.1_amd64.deb) | 50.5 MB | <sub>`5fe506a3491ba01dc5926d66e8d7455ea5f7767c2396d0c3a4d1fab726a62487`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5fe506a3491ba01dc5926d66e8d7455ea5f7767c2396d0c3a4d1fab726a62487) |
| Fedora / RHEL / openSUSE (terminal madencisi) | [`liteminer-1.0.1-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1-1.x86_64.rpm) | 34.8 MB | <sub>`5608e64c48a61bc4a480b51eaebe516e3bb2e1f76d933fe1ee97c53b13f16ef4`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5608e64c48a61bc4a480b51eaebe516e3bb2e1f76d933fe1ee97c53b13f16ef4) |
| Fedora / RHEL / openSUSE (masaüstü uygulaması) | [`liteminer-gui-1.0.1-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-gui-1.0.1-1.x86_64.rpm) | 34.2 MB | <sub>`6b210e7279f8115c3db4d17d23868671545c23a6de4b3bb328d0735299b8adb4`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/6b210e7279f8115c3db4d17d23868671545c23a6de4b3bb328d0735299b8adb4) |
| Flatpak (her dağıtım) | [`LiteMiner-1.0.1.flatpak`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1.flatpak) | 69.4 MB | <sub>`478b5eb5f711ffe644902546b6ff872d26d5aa6fe90802e41e0059aa6cbdc6c1`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/478b5eb5f711ffe644902546b6ff872d26d5aa6fe90802e41e0059aa6cbdc6c1) |

> [!IMPORTANT]
> Antivirüs programları neredeyse her madenciyi "istenmeyebilecek program" veya "coin madencisi" olarak işaretler. Bu belirli bir tehdit değil, bir kategoridir; bu yüzden VirusTotal raporlarının bağlantıları yukarıda açıkça verilmiştir. LiteMiner'ı yalnızca bu sayfadan indirin ve sağlama toplamını karşılaştırın. Windows Defender dosyayı silerse LiteMiner klasörünü onun dışlamalarına ekleyin. Windows 11 Akıllı Uygulama Denetimi (Smart App Control) açıksa yayımcı imzası olmayan programları, LiteMiner dahil, engeller ve "Yine de çalıştır" düğmesi sunmaz; bu durumda LiteMiner yalnızca bu özellik kapalıyken çalışır (Windows Güvenliği → Uygulama ve tarayıcı denetimi).

## Coin'ler, algoritmalar ve geliştirici payı

| Coin | Algoritma | NVIDIA (CUDA) | AMD / Intel (OpenCL) | Devfee |
|---|---|---|---|---:|
| [Pearl (PRL)](https://pool.kryptex.com/prl) | Pearl (MatMul PoW: int8, FP8), `-a pearl` | Pascal (GTX 10) ve daha yenisi<br><sub>PRL hard fork sonrası: TITAN V, RTX 20 ve daha yenisi</sub> | evet | 2% |
| [Quantus (QTC)](https://pool.kryptex.com/qtc) | QPoW (Poseidon2), `-a quantus` | Maxwell (GTX 900) ve daha yenisi | evet | 2% |
| [z0 (Z0)](https://miners.science/coin/z0) | QPoW (Poseidon2), `-a z0` | Maxwell (GTX 900) ve daha yenisi | evet | 2%&nbsp;(QTC) |
| [Qubitcoin (qhash)](https://qtc.luckypool.io/) | qhash (SHA-256 + circuit), `-a qubitcoin` | Maxwell (GTX 900) ve daha yenisi | evet | 2% |
| [Parano1d (NOID)](https://noid.luckypool.io/) | Poseidon2b, `-a parano1d` | Ampere (RTX 30) ve daha yenisi, sürücü 610+ | hayır | 2% |
| [Tenrai (TRAI)](https://trai.suprnova.cc/) | TenQ, `-a tenrai` | Maxwell (GTX 900) ve daha yenisi | evet | 2% |

**İşlemcide**, ekran kartlarının yanında veya tek başına: masaüstü uygulamasında Ayarlar, Madencilik bölümündeki anahtar. Terminalde `--cpu` ve `--cpu-coin`, ekran kartlarının coin'ine işlemciyi de ekler; tablodaki adla `-a` ise yalnızca işlemcide kazar.

| Coin | Terminalde | Yerleşik havuzlar | Devfee |
|---|---|---|---:|
| Monero (XMR) | `monero` | Kryptex: `stratum+ssl://xmr.kryptex.network:8029` <sub>TLS</sub><br>HeroMiners: `stratum+ssl://de.monero.herominers.com:1111` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| QRL | `qrl` | HeroMiners: `stratum+ssl://de.qrl.herominers.com:1166` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Tari (XTM) | `tari-rx` | Kryptex: `stratum+ssl://xtm-rx.kryptex.network:8038` <sub>TLS</sub><br>LuckyPool: `stratum+ssl://eu.lproute.com:9118` <sub>TLS, sabitlenmiş sertifika</sub> | 2%&nbsp;(XTM) |
| Epic Cash (EPIC) | `epic` | EpicPool: `stratum+ssl://eu1.epicpool.io:3334` <sub>TLS</sub><br>IniAku: `stratum+ssl://eu.epic.iniaku.my.id:3334` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Zephyr (ZEPH) | `zephyr` | HeroMiners: `stratum+ssl://de.zephyr.herominers.com:1123` <sub>TLS</sub><br>2Miners: `stratum+ssl://zeph.2miners.com:12222` <sub>TLS</sub><br>MiningOcean: `stratum+ssl://de-zephyr.miningocean.org:5442` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Salvium (SAL) | `salvium` | MiningOcean: `stratum+ssl://de-salvium.miningocean.org:8442` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| XDAG | `xdag` | XDAG Miner: `stratum+ssl://equal.xdagminer.com:13003` <sub>TLS, sabitlenmiş sertifika</sub> | 2%&nbsp;(XMR) |
| Etica (ETI) | `etica` | XdagReef: `stratum+tcp://mine.xdagreef.org:3101` <sub>yalnızca TCP</sub> | 2%&nbsp;(XMR) |

Masaüstü uygulaması bu coinlerin en kârlısını kendisi seçebilir; XDAG ve Etica'yı hiçbir zaman seçmez, çünkü bunlar neredeyse hiç işlem görmez. Parantez içindeki coin, ücretin kazıldığı coindir. İşlemci için kullanılan kitaplık: RandomX (BSD-3-Clause, © tevador, The Monero Project); programın içindedir ve diske yalnızca işlemcide madenciliği açtığınızda yazılır. Antivirüs bu dosyayı silerse yalnızca işlemci durur; ekran kartları kazmaya devam eder.

Siz istediğinizde ya da kazmaya değer hâle geldiğinde yeni bir coin ekleriz. Eklemeye değer yeni bir şey olmadığında listeyi şişirmeyiz; bunun yerine mevcut algoritmaları ekran kartınızda hızlandırırız.

## Desteklenen havuzlar

LiteMiner, coin'in Stratum protokolünü destekleyen her havuzla TLS (`stratum+ssl://`, sertifika doğrulamalı) veya düz TCP (`stratum+tcp://`) üzerinden çalışır. Aşağıdaki havuzlar uygulamaya yerleşiktir: uygulama gecikmesi en düşük sunucuyu seçer, başka bir bölgeyi otomatik yedek olarak tutar ve oturum açma adınızın o havuz için doğru biçimde olup olmadığını kontrol eder.

| Havuz | PRL | QTC | Z0 | qhash | NOID | TRAI | Oturum adı | Sunucu |
|---|---|---|---|---|---|---|---|---:|
| **[Kryptex](https://pool.kryptex.com/prl)**<br><sub>[kaydol](https://www.kryptex.com/register?ref=b629c482)</sub> | `stratum+ssl://prl.kryptex.network:8048`<br><sub>TLS, TCP 7048</sub> | `stratum+ssl://qtc.kryptex.network:8049`<br><sub>TLS, TCP 7049</sub> | - | - | - | - | Kryptex hesabı veya cüzdan | 8 |
| **[PearlFortune](https://pearlfortune.org/)** | `stratum+ssl://global.pearlfortune.org:443`<br><sub>TLS, sabitlenmiş sertifika</sub> | - | - | - | - | - | cüzdan adresi | 1 |
| **[LuckyPool](https://pearl.luckypool.io/)** | `stratum+ssl://pearl-eu1.luckypool.io:3360`<br><sub>TLS, sabitlenmiş sertifika</sub> | `stratum+ssl://eu.lproute.com:5660`<br><sub>TLS, sabitlenmiş sertifika</sub> | - | `stratum+ssl://qtc-eu.lproute.com:8610`<br><sub>TLS, sabitlenmiş sertifika</sub> | `stratum+ssl://eu.lproute.com:3338`<br><sub>TLS, sabitlenmiş sertifika</sub> | - | cüzdan adresi | 19 |
| **[F2Pool](https://www.f2pool.com/coin/pearl)**<br><sub>[kaydol](https://www.f2pool.com/user/signup)</sub> | `stratum+tcp://pearl.f2pool.com:5500`<br><sub>yalnızca TCP</sub> | `stratum+tcp://qtc.f2pool.com:4500`<br><sub>yalnızca TCP</sub> | - | - | - | - | havuz hesabı adı | 1 |
| **[HeroMiners](https://pearl.herominers.com/)** | `stratum+ssl://de.pearl.herominers.com:1200`<br><sub>TLS</sub> | `stratum+ssl://de.quantus.herominers.com:1155`<br><sub>TLS</sub> | - | `stratum+ssl://de.qubitcoin.herominers.com:1195`<br><sub>TLS</sub> | `stratum+ssl://de.parano1d.herominers.com:1115`<br><sub>TLS</sub> | - | cüzdan adresi | 15 |
| **[2Miners](https://2miners.com/prl-mining-pool)** | `stratum+ssl://prl.2miners.com:11818`<br><sub>TLS, TCP 1818</sub> | `stratum+ssl://qtc.2miners.com:13636`<br><sub>TLS, TCP 3636</sub> | - | - | - | - | cüzdan adresi | 3 |
| **[miners.science](https://miners.science/coin/z0)** | - | - | `stratum+ssl://stratum.miners.science:8845`<br><sub>TLS</sub> | - | - | - | cüzdan adresi | 5 |
| **[InnovPool](https://z0.innovpool.com/)**<br><sub>[kaydol](https://z0.innovpool.com/)</sub> | - | - | `stratum+ssl://global.innovpool.com:24143`<br><sub>TLS, TCP 24133</sub> | - | - | `stratum+tcp://global.innovpool.com:24233`<br><sub>yalnızca TCP</sub> | cüzdan adresi | 12 |
| **[Suprnova](https://noid.suprnova.cc/)** | - | - | - | - | `stratum+ssl://noid.suprnova.cc:3341`<br><sub>TLS, TCP 3337</sub> | `stratum+ssl://trai.suprnova.cc:8686`<br><sub>TLS, TCP 8684</sub> | cüzdan adresi | 1 |

Terminal madencisi aynısını yapılandırma dosyasında sunar (`LiteMiner --init` bir örnek oluşturur):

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

`backup_pools` en fazla sekiz havuz alır; ana havuz yeniden çalışınca madenci kendiliğinden ona döner. `tcp_fallback`, şifresiz portu yalnızca TLS ile hiç bağlanılamadığında kullanır. `proxy`, havuz bağlantısını SOCKS5 üzerinden geçirir (kullanıcı adı ve parola `LITEMINER_PROXY_USERNAME` ile `LITEMINER_PROXY_PASSWORD` içinde), `doh_url` ise havuz adresini DNS over HTTPS ile çözer.

## CLI seçenekleri

**Masaüstü uygulamasında bunların hepsi onay kutularıyla ayarlanır, yani bu bölümü atlayabilirsiniz.** Terminal için, bu sürümün programından doğrudan alınmış tüm madenci seçenekleri:

| Seçenek | Açıklama |
|---|---|
| `-V`, `--version` | sürümü ve derlemeyi gösterip çık |
| `-a`, `--algorithm` `ALGORITHM` | `pearl` (varsayılan), `quantus` / `qpow` / `qtc`, `z0`, `qubitcoin`, `parano1d`, `tenrai`; işlemcide: `randomx` (Monero), `qrl`, `tari-rx`, `epic`, `zephyr`, `salvium`, `xdag`, `etica` |
| `--config` `CONFIG` | JSON yapılandırma dosyası (varsayılan: Pearl için `miner.json`, Quantus için `quantus.json`, diğerleri için `z0.json` veya `monero.json` gibi coin adı) |
| `-o`, `--pool` `POOL` | port dahil havuz adresi: `stratum+ssl://host:port` veya `stratum+tcp://host:port` |
| `-u`, `--wallet` `WALLET` | cüzdan adresi veya havuz hesabı |
| `-w`, `--worker` `WORKER` | worker adı (varsayılan: `rig1`) |
| `-p`, `--password` `PASSWORD` | havuz parolası (varsayılan: `x`) |
| `--devices` `DEVICES` | `all` (varsayılan: CUDA veya Metal destekli GPU'lar ve OpenCL destekli NVIDIA dışı GPU'lar) ya da virgülle ayrılmış numaralar / `opencl:N`; her GPU kendi yalıtılmış işleminde çalışır |
| `--list-devices` | GPU'ları ve her birinin kazabileceği coin'leri listeleyip çık (`--log-format json` ile JSON olarak) |
| `-B`, `--benchmark` | kıyaslama testi: havuz ve cüzdan ayarlıysa onlarla, değilse çevrim içi, gerekirse otomatik olarak çevrim dışına geçerek |
| `--benchmark-seconds` `BENCHMARK_SECONDS` | GPU hazırlığından sonraki test süresi (varsayılan: 900 saniye; `0`: durdurulana kadar) |
| `--worker-per-gpu` | birden çok GPU varsa: havuzda her biri için <worker>_gpuN adlı ayrı bir worker; varsayılan olarak tüm GPU’lar tek adla kazar |
| `--stop-file` `PATH` | bu dosya oluşur oluşmaz düzgünce dur (her GPU mevcut işini bitirir) |
| `--no-autotune` | hesaplama ayarlarını otomatik ayarlama yapmadan yapılandırmadan kullan; yüke ve VRAM'e uyum sağlama açık kalır |
| `--autotune` | Pearl tam hız: başlangıçta mimariye ait yerleşik ayarlar yerine hesaplama ayarlarını ölçerek seç (madencilik yapmadan en fazla 4 dk); sonuç sonraki başlatmalar için kaydedilir |
| `--background` | otomatik mod: GPU boşken tam hız; oyunlara ve diğer GPU programlarına yol verir, kartın tamamına ihtiyaç duyduklarında duraklar |
| `--idle-only` | yalnızca bilgisayarı kimse kullanmazken tam hız (`--idle-seconds` boyunca klavye ve fare girişi yok); diğer zamanlarda duraklar, havuz bağlantısı korunur; Windows'ta otomatik mod gibi diğer GPU programlarına da yol verir |
| `--idle-seconds` `IDLE_SECONDS` | madencilik başlamadan önce klavye ve fare girişi olmadan geçmesi gereken saniye (10..86400, varsayılan: 120); `--idle-only` seçeneğini açar (`--cpu-mode idle` ile birlikte hariç) |
| `--no-load-pause` | diğer programlar GPU'yu yoğun kullanırken duraklamak yerine en düşük seviyede kazmaya devam et; `--idle-only` verilmemişse `--background` seçeneğini açar |
| `--cpu` | ekran kartlarının yanında işlemcide Monero veya başka bir coin de kaz; kendi havuzu ve cüzdanı vardır (`--cpu-pool`, `--cpu-wallet`); yalnızca işlemcide kazmak için `--algorithm randomx` kullanın |
| `--cpu-coin` `COIN` | `--cpu` için coin: `monero` (varsayılan), `qrl`, `tari-rx`, `epic`, `zephyr`, `salvium`, `xdag`, `etica` |
| `--cpu-pool` `POOL` | `--cpu` için bu coinin havuzu (`stratum+ssl://host:port`) |
| `--cpu-wallet` `WALLET` | `--cpu` için bu coinin adresi veya havuz hesabı |
| `--cpu-mode` `{auto,full,idle}` | `auto` (varsayılan): siz bilgisayarı kullanırken veya programlar işlemciye ihtiyaç duyarken daha az iş parçacığı, tam ekran oyunda en az; `full`: her zaman tüm iş parçacıkları; `idle`: yalnızca bilgisayarı kimse kullanmazken |
| `--cpu-threads` `N` | işlemcideki en fazla kazım iş parçacığı (varsayılan: önbelleklerine göre, bir kez ölçülür) |
| `--mine-on-battery` | bilgisayar pille çalışırken de kazmaya devam et (varsayılan: prize takılana kadar duraklar; pilde hash hızı genellikle çok daha düşüktür) |
| `--allow-sleep` | madencilik sırasında bilgisayarın boşta kalma zamanlayıcısıyla uyku moduna geçmesine izin ver (varsayılan: bir GPU kazarken uyanık kalır; ekran yine de kapanabilir) |
| `--oc` `{off,eco,profit,boost}` | GPU frekansları ve güç sınırı: off (varsayılan) dokunmaz; eco watt başına en iyi hashrate’i arar (daha düşük çekirdek voltajı, güç sınırı ve coinin ihtiyaç duymadığı frekanslar); profit, ayarları çalışma saat hızından aşağıya doğru ölçer ve elektrik düşüldükten sonra en çok kazandıranı çalıştırır (--power-price; son 6 saatin fiyatlarıyla 6 saatte bir kontrol, yalnızca %3 fazlası için değişim; her ayar zarar ederken duraklatma); boost en yüksek hashrate’i arar (fayda sağladığı ve sonuçlar doğru kaldığı sürece daha yüksek çekirdek frekansı). Güç sınırı ve voltaj asla fabrika değerlerinin üstüne çıkmaz. Şimdilik yalnızca NVIDIA; yönetici hakları (Windows oturum başına bir kez sorar) veya root gerekir. Duraklatmada, yavaşlamada ve çıkışta özgün ayarlar geri gelir |
| `--oc-replace` | --oc eco, profit veya boost ile: frekanslarını veya güç sınırını başka bir program (MSI Afterburner, HiveOS OC) ya da kullanıcı değiştirmiş GPU’larda fabrika ayarlarından başla; bu seçenek olmadan o ayarlar başlangıç noktasıdır. Her iki durumda da madencilik durduğunda geri gelirler |
| `--oc-search-while-drawing` | --oc ile: başka bir program GPU üzerinde çizim yaparken (bir monitör, uzak masaüstü) de ayarları ara; varsayılan olarak arama bunun bitmesini bekler, çünkü çizim ölçümleri bozar |
| `--power-price` `PRICE` | --oc profit ile: kWh başına elektrik fiyatı (--power-currency cinsinden); verilmezse profit modu, eco gibi watt başına en yüksek hash hızlı ayarla çalışır |
| `--power-currency` `CODE` | --power-price para birimi (varsayılan USD; diğerleri herkese açık günlük döviz kurlarıyla) |
| `--fan-target` `C` | madencilik sırasında fan hızını ayarlayarak her GPU’yu bu sıcaklığa yakın tut (50..85 C): daha sıcak - hemen daha hızlı, daha serin - bir süre sonra daha yavaş, hedefe yakınken değişiklik yok. Varsayılan olarak kapalı (fanları sürücü veya başka bir program yönetir). Şimdilik yalnızca NVIDIA; yönetici hakları (Windows oturum başına bir kez sorar) veya root. GPU madenciliği bıraktığında fanlar önceki denetimine döner; fanları kendisi yöneten bir program (MSI Afterburner) bunu kapatır |
| `--fan-min` `PERCENT` | --fan-target ile: yüzde olarak en düşük fan hızı (varsayılan 0: sürücünün izin verdiği en düşük değer) |
| `--oc-reset` | --oc’un tüm GPU’larda bulduğu ayarları ve hata kayıtlarını, önce gösterip sorduktan sonra unut; sonraki --oc çalıştırması yeniden arar. GPU ayarlarının kendisi değişmez. Önce madenciliği durdurun; Linux’ta --oc gibi root olarak çalıştırın |
| `--api-port` `API_PORT` | yerel, salt okunur JSON API portu (varsayılan 4280, doluysa otomatik) |
| `--api-endpoint-file` `PATH` | yerel API’nin kullandığı bağlantı noktasını ve oturum kimliğini bu dosyaya yaz |
| `--api-bind` `API_BIND` | API dinleme adresi: yalnızca `127.0.0.1` (varsayılan), `::1` veya `localhost` |
| `--no-api` | yerel JSON API'yi kapat (masaüstü uygulaması buna ihtiyaç duyar) |
| `--thermal` `{auto,custom,off}` | sıcaklık koruması: `auto` (varsayılan: her GPU'da çip 85 °C üstünde yavaşlar, 90 °C'de duraklar, 80 °C altında devam eder; bellek, sürücü bellek sıcaklığını bildiriyorsa sürücü sınırını izler), `custom` (`--thermal-soft/hard/resume`; bunlar verilince kendiliğinden seçilir) veya `off` |
| `--thermal-gpu` `LABEL=SOFT:HARD:RESUME` | tek bir GPU için çip sınırları, ör. `gpu1=80:88:75` (her GPU için tekrarlayın; `--thermal off` ile birlikte kullanılmaz) |
| `--thermal-soft` `THERMAL_SOFT` | üzerinde yavaşlanacak çip sıcaklığı (°C) |
| `--thermal-hard` `THERMAL_HARD` | madenciliğin duraklayacağı çip sıcaklığı (°C) |
| `--thermal-resume` `THERMAL_RESUME` | altına inince madenciliğin sürdüğü çip sıcaklığı (°C) |
| `--thermal-memory-soft` `THERMAL_MEMORY_SOFT` | üzerinde yavaşlanacak bellek sıcaklığı (°C) |
| `--thermal-memory-hard` `THERMAL_MEMORY_HARD` | madenciliğin duraklayacağı bellek sıcaklığı (°C) |
| `--thermal-memory-resume` `THERMAL_MEMORY_RESUME` | altına inince madenciliğin sürdüğü bellek sıcaklığı (°C) |
| `-v`, `--verbose` | ek tanılama bilgilerini göster |
| `--no-color` | renksiz konsol çıktısı |
| `--log-file` `LOG_FILE` | logs/liteminer.log - günlük dosyası (varsayılan olarak kullanıcı çalışma dizininde; 10 MB sınırında döndürülür, 3 dosya tutulur) |
| `--no-log-file` | günlük dosyası yazma |
| `--log-format` `{text,json}` | konsol çıktısı: `text` (varsayılan) veya satır başına bir JSON kaydı (betikler için) |
| `--no-update-check` | yeni sürüm denetleme (varsayılan: herkese açık sürüm sayfası 3-4 saatte bir okunur; yalnızca program adı ve sürümü gönderilir) |
| `--no-anonymous-telemetry` | anonim kullanım verilerini gönderme (varsayılan: yaklaşık günde bir kez rastgele bir kimlikle hashrate, ekran kartı modeli, frekanslar, güç, sıcaklıklar ve hata kodları; cüzdan, havuz, worker veya bilgisayar adı asla gönderilmez) |
| `--gui` | masaüstü uygulamasını aç (Windows'ta `LiteMiner-GUI.exe` ile de açılır) |
| `--init` | tüm coin’lerin örnek yapılandırmalarını (`miner.example.json`, `quantus.example.json` ve diğerleri) geçerli klasöre yaz |
| `--runtime-info` | programın açılmış dosyalarının bulunduğu klasörü göster |
| `--verify-package` | tüm program dosyalarını yerleşik sağlama toplamlarıyla denetle |

Sık kullanılan örnekler:

```bash
LiteMiner --list-devices                                # LiteMiner'ın hangi GPU'ları gördüğü ve her birinin hangi coin'leri kazabileceği
LiteMiner -a quantus ... --devices 0,2                  # yalnızca 0 ve 2 numaralı GPU'larda kaz
LiteMiner -a pearl ... --background                     # otomatik mod: oyunlara ve diğer GPU programlarına yol ver
LiteMiner -a pearl ... --idle-only --idle-seconds 300   # yalnızca 5 dakika klavye ve fare kullanılmadığında kaz
LiteMiner -a quantus ... --thermal-gpu gpu1=78:86:72    # tek bir kart için özel sıcaklık sınırları
LiteMiner -B -a pearl --benchmark-seconds 300           # 5 dakikalık kıyaslama testi, cüzdan gerekmez
LiteMiner -a pearl ... --oc eco                         # watt başına en yüksek hashrate; yönetici izni gerekir

# GPU'ların yanında işlemcide Monero
LiteMiner -a pearl ... --cpu --cpu-coin monero --cpu-pool stratum+ssl://xmr.kryptex.network:8029 --cpu-wallet YOUR_XMR_WALLET

# yalnızca işlemcide Monero
LiteMiner -a monero -o stratum+ssl://xmr.kryptex.network:8029 -u YOUR_XMR_WALLET -w rig1
```

## İstatistikler ve günlükler

**Konsol.** Madenci her 30 saniyede bir, her GPU'nun hızını, sıcaklığını, fanını, gücünü, verimliliğini, kabul edilen ve reddedilen share'lerini ve durumunu gösteren bir tablo yazdırır; aralarda her olay için bir satır yazar (yeni iş, share, yeniden bağlanma, sıcaklık koruması). `--log-format json` ile konsol bunun yerine satır başına bir JSON kaydı yazar; `jq` veya bir günlük toplayıcı için hazırdır.

**Günlük dosyası.** Kullanıcının çalışma zamanı dizinindeki `logs/liteminer.log`. 10 MB'ta döndürülür ve üç dosya saklanır. `--log-file` konumunu değiştirir, `--no-log-file` kapatır.
Aynı klasörden birden fazla örnek çalıştırıldığında her biri ayrı bir varsayılan günlük dosyası kullanır (`liteminer.log`, `liteminer-2.log` vb.).

**Yerel API.** `127.0.0.1:4280` üzerinde küçük, salt okunur bir JSON API. Masaüstü uygulaması bunu kullanır; betikleriniz ve panolarınız da kullanabilir:

| Uç nokta | Döndürdüğü |
|---|---|
| `GET /api/v1/summary` | rig toplamları: sürüm, algoritma, çalışma süresi, durum, toplam hız ve birimi, share'ler (kabul edilen, reddedilen, bekleyen), en yüksek sıcaklık, güç, enerji, havuzlar |
| `GET /api/v1/devices` | her GPU için aynısı: ad, durum, hız, share'ler, sıcaklık, fan, güç, havuz |
| `GET /api/v1/health` | `ok`, `starting`, `degraded` veya `down` (`down` iken HTTP 503); izleme betikleri için |
| `GET /api/v1/history` | her GPU'nun son bir saati, 5 saniyelik adımlarla: hız, sıcaklık, güç |

```bash
curl -s http://127.0.0.1:4280/api/v1/summary
```

```json
{"api_version":1,"product":"LiteMiner","version":"1.0.1","algorithm":"quantus","uptime_seconds":180.4,
 "health":"ok","devices":1,"device_states":{"mining":1},"rate":518.6,"unit":"MH/s","rate_window_seconds":60,
 "shares":{"accepted":2,"rejected":0,"submitted":2,"lost_unacknowledged":0,"discarded_stale":0,"verification_rejected":0,"pending":0},
 "max_temperature_c":64,"power_w":196.0,"pools":["qtc.kryptex.network:8049"]}
```

CLI varsayılan portu doluysa boş bir port seçer ve gerçek URL’yi günlüğe yazar. Portu sabitlemek için `--api-port` kullanın.

API yalnızca geri döngü arayüzünde dinler (`--api-bind`; `127.0.0.1`, `::1` veya `localhost` kabul eder), DNS rebinding'e karşı `Host` başlığını denetler ve asla cüzdan, parola ya da herhangi bir yapılandırma değeri döndürmez. **Bilerek hiçbir kontrol uç noktası yoktur:** ağdaki hiçbir şey madencinizi durduramaz, yeniden yapılandıramaz veya yönlendiremez. Bir betikten durdurmak için `--stop-file YOL` kullanın (dosya oluşur oluşmaz her GPU mevcut işini bitirir ve madenci kapanır) ya da Ctrl+C / SIGINT gönderin.

**HiveOS**, standart özel madenci istatistikleri üzerinden her GPU'nun hash hızını alır (PCI veri yoluyla eşleştirilir); sıcaklıkları ve fanları Hive kendisi okur.

**Anonim telemetri.** LiteMiner yaklaşık günde bir kez, ayrıca bir sürücü hatasından sonra veya `--oc` ayarları bulduğunda küçük bir rapor (en fazla 32 KB) gönderir: ekran kartı modelleri, hashrate, frekanslar, güç, sıcaklıklar, her kartın ne kadar süre madencilik yaptığı, duraklatıldığı veya GPU'yu diğer programlarla paylaştığı, sürücü ve sistem sürümleri, işlemci modeli (madencilik yapıyorsa), bilgisayarın Uzak Masaüstü ile mi kullanıldığı ve pille mi çalıştığı, hata kodları ve 30 günde bir değişen rastgele bir kimlik. Raporda cüzdan, havuz, worker veya bilgisayar adı, dosya yolu ve seri numarası hiçbir zaman bulunmaz. Sunucu IP adreslerini saklamaz: istekleri yalnızca ay sonunda silinen bir hash ile sayar. Son rapor `anonymous-telemetry-last.json` (`%LOCALAPPDATA%\LiteMiner`, Linux: `~/.cache/LiteMiner`) dosyasında kalır ve okunabilir. Telemetriyi `--no-anonymous-telemetry` ile veya uygulamada Ayarlar, Gelişmiş bölümünden kapatabilirsiniz. Bir havuz proxy veya DoH kullanıyorsa hiçbir şey gönderilmez.

## Ekran kartları ve hash hızı

LiteMiner 1.0.1 ve son derlemelerinin 70 GPU modelindeki gerçek sonuçları. `?` işareti, o kombinasyonu henüz ölçmediğimiz anlamına gelir, çalışmadığı anlamına gelmez.

#### GeForce ve TITAN

| Ekran kartı | PRL şimdi, TH/s | PRL hard fork sonrası, TH/s | QTC / z0, MH/s | Qubitcoin, GH/s | Parano1d, MH/s | Tenrai, MH/s | Son test |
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

#### Madencilik kartları (CMP, P104)

| Ekran kartı | PRL şimdi, TH/s | QTC / z0, MH/s | Son test |
|---|---:|---:|---|
| CMP 90HX | 65.4 | 345.5 | 2026-12 |
| CMP 70HX | 55.2 | 211.8 | 2026-11 |
| CMP 50HX | 43.9 | 371.5 | 2026-11 |
| CMP 40HX | 55.2 | 250.8 | 2026-11 |
| CMP 30HX | 1.16 | 159.0 | 2026-11 |
| P104-100 | 6.17 | 50.2 | 2026-11 |

#### İş istasyonu ve veri merkezi

| Ekran kartı | PRL şimdi, TH/s | QTC / z0, MH/s | Son test |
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

| Ekran kartı | PRL şimdi, TH/s | PRL hard fork sonrası, TH/s | QTC / z0, MH/s | Qubitcoin, GH/s | Tenrai, MH/s | Son test |
|---|---:|---:|---:|---:|---:|---|
| RX 9070 XT | 137.7 | 71.5 | 304.3 | 2.90 | 3.88 | 2026-12 |
| RX 9060 XT | 70.7 | ? | 160.3 | ? | ? | 2026-11 |
| RX 7900 XT | 48.0 | ? | 334.3 | ? | ? | 2026-11 |
| RX 7900 XTX | 59.6 | 19.3 | 396.4 | 3.54 | 4.91 | 2026-12 |
| RX 7800 XT | 31.8 | ? | 235.2 | ? | ? | 2026-11 |

Kartınız listede yok mu, ya da buradakinden yavaş mı? `LiteMiner -B` komutunu çalıştırın (varsayılan olarak 15 dakika) ve sonucu [lmsupp@proton.me](mailto:lmsupp@proton.me) adresine gönderin.

## LiteMiner dosyalarını nerede tutar

| Ne | Windows | Linux |
|---|---|---|
| Masaüstü uygulamasının ayarları | `%LOCALAPPDATA%\LiteMiner\data` | `~/.local/share/liteminer` |
| Terminal madencisinin yapılandırması | geçerli klasördeki `miner.json`, `quantus.json` ve `<coin>.json` | aynısı; paketlerde `~/.local/share/liteminer` |
| Günlükler | `%LOCALAPPDATA%\LiteMiner\runtime\logs\liteminer.log` | `~/.cache/LiteMiner/runtime/logs/liteminer.log` |

Program taşınabilirdir: her EXE ihtiyaç duyduğu her şeyi içerir ve her başlangıçta kendi dosyalarını denetler. Başka bir klasöre açılan yeni sürüm ayarlarınızı korur; eski açılmış sürümler otomatik olarak silinir.

## Sorun giderme

<details>
<summary><b>"No GPU found that LiteMiner can use" (kullanılabilir GPU bulunamadı)</b></summary>

[NVIDIA](https://www.nvidia.com/Download/index.aspx) veya [AMD](https://www.amd.com/en/support) sitesinden en güncel sürücüyü kurun. NVIDIA'da Pearl için Pascal (GTX 10) veya daha yenisi (hard fork sonrasında TITAN V, RTX 20 veya daha yenisi), Quantus için Maxwell (GTX 900) veya daha yenisi gerekir. `LiteMiner --list-devices`, madencinin hangi GPU'ları gördüğünü ve her birinin hangi coin'leri kazabileceğini gösterir.
</details>

<details>
<summary><b>Antivirüs LiteMiner'ı sildi</b></summary>

Çoğu antivirüs programı madencileri belirli bir tehdit yüzünden değil, kategorileri yüzünden işaretler. Dosyayı `SHA256SUMS.txt` ve [İndirmeler ve sağlama toplamları](#indirmeler-ve-sağlama-toplamları) bölümündeki VirusTotal raporuyla karşılaştırın, ardından LiteMiner klasörünü dışlamalara ekleyin. LiteMiner program dosyalarını `.liteminer-runtime-v2` klasörüne açmayı önce `%TEMP%` altında, sonra EXE’nin yanında ve son olarak `%LOCALAPPDATA%` altında dener. Yine de başlamazsa hata mesajı denediği klasörleri gösterir: bunları da dışlamalara ekleyin veya AppLocker'da izin verin.
</details>

<details>
<summary><b>"Already mining in another LiteMiner" (çıkış kodu 8)</b></summary>

Bir GPU'yu aynı anda yalnızca bir LiteMiner kopyası kullanabilir. Diğer kopyayı (ya da kendi madencisini çalıştıran masaüstü uygulamasını) kapatın veya `--devices` ile her kopyaya ayrı GPU'lar verin.
</details>

<details>
<summary><b>LiteMiner kazıyor, ama havuz hiçbir şey göstermiyor</b></summary>

Havuzlar yeni bir worker'ı ilk kabul edilen share'inden 15-20 dakika sonra gösterir; yavaş bir kart 30 dakika veya daha uzun süre share bulamayabilir. Tam olarak girdiğiniz cüzdanın veya hesabın sayfasını açın. Bazı havuzlar oturum açma adı olarak her metni kabul eder, bu yüzden cüzdandaki bir yazım hatası madenciliği durdurmaz; adres bu coin'in adresine benzemiyorsa günlükte bu yazar. Hiç bağlantı yoksa portu kontrol edin: `stratum+ssl://` şifreli, `stratum+tcp://` şifresiz port içindir; ikisi de yoksa LiteMiner bunu kendisi anlar.
</details>

<details>
<summary><b>En küçük kurulumlu Linux'ta veya bir konteynerde TLS hataları</b></summary>

`ca-certificates` paketini kurun: LiteMiner havuz sertifikalarını sistemin sertifika deposuyla doğrular ve doğrulanmamış bir bağlantı üzerinden kazmaz.
</details>

<details>
<summary><b>HiveOS'ta madencilik başlamıyor</b></summary>

Konsolu `miner` ile açın veya `/var/log/miner/custom/liteminer.log` dosyasına bakın; Flight Sheet'ten oluşturulan argümanlar `/hive/miners/custom/liteminer/liteminer.args` dosyasındadır. Sık nedenler: Pool URL başka bir coin'in havuzudur (bilinen bir havuzda LiteMiner coin'i adresten alır); havuz girişi reddeder (cüzdanı veya `krx...` girişini kontrol edin; e-posta girişi için `%WAL%/%WORKER_NAME%` gerekir); rig'in belleği yetmez (her GPU yaklaşık 200 MB ister); başarısız bir indirmeden sonra bozuk kopya kalmıştır (`/hive/miners/custom/custom-get <Installation URL> -f`); HiveOS imajı eskidir (`hive-replace -s -y`). Havuz istatistiklerini başlangıçtan 15-20 dakika sonra gösterir; hashrate önce Hive panelinde ve `miner` konsolunda görünür. "Its mining kernel failed the startup check": hız aşırtma profilini sıfırlayın (başka bir algoritmaya göre ayarlanmış profil burada sık sık yanlış hesaplar). Yavaş bir kart bir share için 30 dakika veya daha uzun süre bekleyebilir (GTX 10 / P104-100 üzerinde Pearl): watchdog'un "share yok" yeniden başlatmasını bundan kısa ayarlamayın. Sıcak bir kart 85 C'den itibaren yavaşlar ve 90 C'de duraklar, bu yüzden panel daha düşük ya da 0 gösterir: Hive'ın autofan'ı kartı soğutsun ya da Hive'ın fan kontrolü ve kritik sıcaklığı rig'i zaten koruyorsa Extra config'e `--thermal off` ekleyin.
</details>

<details>
<summary><b>Nasıl güncellerim?</b></summary>

Önce çalışan kopyayı kapatın: saatin yanındaki LiteMiner simgesine sağ tıklayıp *Çıkış* seçeneğini seçin ya da terminalde Ctrl+C tuşlarına basın. Ardından yeni sürümü indirip başlatın. Uygulama ayarlarını kullanıcı klasörünüzde saklar, bu yüzden hiçbir şeyi yeniden girmeniz gerekmez. Başlatma betiğiyle madencilik yapıyorsanız, dosyayı değiştirmeden önce cüzdanınızı ve diğer ayarları eski `start_LiteMiner_*` dosyasından yenisine taşıyın. Linux paketleri: yeni paketi eskisinin üzerine kurun.
</details>

<details>
<summary><b>Madencilik sırasında oyunlar takılıyor</b></summary>

Uygulamada *Otomatik* modu seçin (terminalde `--background`): GPU'yu oyunlara bırakır ve kartın tamamına ihtiyaç duydukları sürece duraklar. *Yalnızca bilgisayar kullanılmazken* modu (`--idle-only`) yalnızca siz bilgisayar başında değilken kazar. Linux'ta AMD kartlarda *Otomatik* mod henüz çalışmıyor: orada `--idle-only` kullanın.
</details>

## Destek

Sorular, hata bildirimleri ve kıyaslama sonuçları için: [lmsupp@proton.me](mailto:lmsupp@proton.me).

Ya da bize yazın: Telegram [@liteminergpu](https://t.me/liteminergpu) · Discord [liteminer.support](https://discord.com/users/1572214196995624980)

Yazmadan önce `LiteMiner --list-devices` komutunu çalıştırın ve çıktısını `logs/liteminer.log` ile birlikte ekleyin.

## Lisans

LiteMiner'ı indirmek ve kullanmak ücretsizdir; yukarıda belirtilen %2 geliştirici payı uygulanır. Kaynak kodu yayımlanmaz.

Madencilik elektrik tüketir: sıcaklıkları, elektrik faturanızı ve ülkenizin yasalarını göz önünde bulundurun. LiteMiner olduğu gibi, hiçbir garanti olmaksızın sunulur. Programla birlikte gelen üçüncü taraf kütüphaneler hariç, programın tersine derlenmesi (decompile), değiştirilmesi ve benzeri her türlü işlem kesinlikle yasaktır. LiteMiner'ın bilgisayara zarar verebilecek programların (“virüslerin”) parçası olarak ya da ülkenizin yasalarını ihlal eden başka herhangi bir şekilde yeniden dağıtılması yasaktır. LiteMiner'ın, sahipleri size kripto para madencisi kurma ve/veya kullanma izni vermemiş bilgisayarlarda kullanılması yasaktır.
