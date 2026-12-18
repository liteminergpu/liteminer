<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <b>Русский</b> · <a href="README.tr.md">Türkçe</a> · <a href="README.vi.md">Tiếng Việt</a></p>

<p align="center"><img src="assets/banner.png" width="880" alt="LiteMiner. Light, yet fast."></p>

<p align="center"><b>Простой способ майнить Pearl (PRL) и Quantus (QTC) на видеокартах NVIDIA и AMD.</b></p>

<p align="center">
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/liteminergpu/liteminer?label=release&color=6b5bff"></a>
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Downloads" src="https://img.shields.io/github/downloads/liteminergpu/liteminer/total?label=downloads&logo=github"></a>
<a href="https://hub.docker.com/r/liteminer/liteminer"><img alt="Docker pulls" src="https://img.shields.io/docker/pulls/liteminer/liteminer?logo=docker&logoColor=white"></a>
<a href="#быстрый-старт"><img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20HiveOS-0a7bbb"></a>
<a href="#видеокарты-и-хешрейт"><img alt="GPUs" src="https://img.shields.io/badge/GPU-NVIDIA%20%7C%20AMD-76b900?logo=nvidia&logoColor=white"></a>
<a href="#монеты-алгоритмы-и-комиссия"><img alt="Coins" src="https://img.shields.io/badge/coins-PRL%20%7C%20QTC-e8a33d"></a>
<a href="#монеты-алгоритмы-и-комиссия"><img alt="Dev fee" src="https://img.shields.io/badge/dev%20fee-2%25-555555"></a>
<a href="https://www.virustotal.com/gui/file/7d3f9bca12ed1a0be672158e55cf06d28662f6be6bdd1577563b4f8647267eef"><img alt="VirusTotal" src="https://img.shields.io/badge/VirusTotal-report-394eff?logo=virustotal&logoColor=white"></a>
<a href="#поддержка"><img alt="Support" src="https://img.shields.io/badge/support-lmsupp%40proton.me-6d4aff?logo=protonmail&logoColor=white"></a>
<a href="https://t.me/liteminergpu"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-%40liteminergpu-26A5E4?logo=telegram&logoColor=white"></a>
<a href="https://discord.com/users/1572214196995624980"><img alt="Discord" src="https://img.shields.io/badge/Discord-liteminer.support-5865F2?logo=discord&logoColor=white"></a>
<a href="#лицензия"><img alt="License" src="https://img.shields.io/badge/license-freeware%2C%20closed%20source-lightgrey"></a>
</p>

LiteMiner - майнер, который вы всегда хотели: актуальные алгоритмы, настроенные под каждую архитектуру видеокарт, удобный графический интерфейс (GUI) или терминал (CLI), автоматический выбор монеты, резервные пулы, полезные подсказки и понятный журнал. Он может работать на полной скорости на риге или тихо в фоне на вашем обычном компьютере, уступая видеокарту играм и другим программам. Для Windows, Linux и HiveOS.

## Содержание

- [Скриншоты](#скриншоты)
- [Главное](#главное)
- [Быстрый старт](#быстрый-старт): [Windows](#windows) · [Linux](#linux) · [HiveOS](#hiveos) · [Docker и аренда GPU](#docker-и-аренда-gpu-vastai-cloreai-runpod-и-другие-gpu-облака)
- [Загрузки и контрольные суммы](#загрузки-и-контрольные-суммы)
- [Монеты, алгоритмы и комиссия](#монеты-алгоритмы-и-комиссия)
- [Поддерживаемые пулы](#поддерживаемые-пулы)
- [Параметры CLI](#параметры-cli)
- [Статистика и журналы](#статистика-и-журналы)
- [Видеокарты и хешрейт](#видеокарты-и-хешрейт)
- [Где LiteMiner хранит файлы](#где-liteminer-хранит-файлы)
- [Решение проблем](#решение-проблем)
- [Поддержка](#поддержка)
- [Лицензия](#лицензия)

## Скриншоты

<p align="center"><img src="assets/gui-dashboard-ru.png" width="880" alt="Графический интерфейс (GUI)"><br><sub>Графический интерфейс (GUI)</sub></p>

<p align="center"><img src="assets/cli-rig.png" width="880" alt="Майнер в консоли (CLI)"><br><sub>Майнер в консоли (CLI)</sub></p>

<details>
<summary><b>Ещё скриншоты: помощник настройки и окно настроек</b></summary>
<br>
<p align="center"><img src="assets/gui-wizard-ru.png" width="49%" alt="Помощник настройки"> <img src="assets/gui-settings-ru.png" width="49%" alt="Настройки"></p>
</details>

## Главное

**1. Начните майнить за пару кликов, а не копайтесь в документации.** Распакуйте архив, запустите `LiteMiner-GUI` и ответьте на несколько простых вопросов. Помощник настройки объяснит, что такое кошелёк и пул, выберет ближайший сервер пула, проверит адрес и запустит майнинг, даже если вы никогда раньше не имели дела с криптовалютой. Приложение доступно на 11 языках. Предпочитаете терминал? Тот же майнер запускается там одной командой.

**2. Высокая скорость и честные цифры.** Для каждой архитектуры видеокарт заложены свои настройки, а для Pearl майнер может дополнительно подобрать их под вашу карту. После каждого изменения мы заново измеряем скорость на своих и арендованных видеокартах. В [таблице хешрейтов](#видеокарты-и-хешрейт) - то, что LiteMiner действительно показал на каждой проверенной карте: только реальные замеры, без оценок и округлений в свою пользу.

**3. Функции, которых вам не хватало.** Майньте монету, которая выгоднее прямо сейчас, и переключайтесь автоматически, когда прибыльнее становится другая. Майнер сам поймёт, когда вы запустили игру или как-либо ещё нагружаете GPU, и снизит нагрузку, чтобы не мешать. Пауза при работе от батареи, запрет спящего режима только на время майнинга, защита видеокарты от перегрева, самостоятельное восстановление после сбоев пула и сети и многое другое. Каждая из этих функций настраивается одним кликом.

И несколько вещей, о которых вам не придётся думать:

- **Буст и Эко для видеокарты - если захотите.** LiteMiner может сам подобрать настройки карты: *Буст* ищет наибольший хешрейт, *Эко* - наибольший хешрейт на ватт, и карта работает холоднее и тише. Настройки меняются маленькими шагами с проверкой результатов, а при первом признаке сбоя майнер возвращается на шаг назад. Лимит мощности и напряжение никогда не поднимаются выше заводских, а ваши собственные настройки возвращаются, как только майнинг встаёт на паузу или останавливается. Пока вы это не включили, настройки карты остаются как есть, а андервольт или лимит мощности из вашей программы продолжают работать. Сейчас - для видеокарт NVIDIA.
- **Три режима майнинга:** *Максимальная скорость*; *Автоматический* - полная скорость, пока видеокарта свободна, и уступает её, когда она нужна вам; *Только когда компьютер не используется*.
- **Отдельный процесс для каждой видеокарты.** Если карта дала сбой или зависла в драйвере, перезапускается только она, а не весь риг.
- **Пулы, которые не подводят:** TLS с проверкой сертификата, автоматический выбор ближайшего сервера, до восьми резервных пулов, обычный TCP там, где TLS заблокирован, прокси SOCKS5 и DNS over HTTPS.
- **Локальный API только для чтения** для панелей мониторинга и скриптов, а также журнал в формате JSON по запросу.
- **Каждая шара проверяется на процессоре** перед отправкой, поэтому ошибка расчёта на видеокарте не превращается в отклонённые шары.

## Быстрый старт

### Windows

1. [Скачайте последний выпуск](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-0.9.1-windows-x64-portable.zip) (`LiteMiner-0.9.1-windows-x64-portable.zip`).
2. Распакуйте архив в любую папку.
3. Запустите **`LiteMiner-GUI.exe`**. Дальше вас проведёт помощник настройки.

Или скачайте только [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-GUI.exe): то же графическое приложение одним файлом, запускается без распаковки.

Предпочитаете терминал? Укажите кошелёк (и пул, если используете другой) в начале `start_LiteMiner_pearl.bat` или `start_LiteMiner_quantus.bat` и запустите его либо запустите майнер напрямую:

```bat
LiteMiner.exe -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
LiteMiner.exe -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1 --background
```

Или скачайте, распакуйте и запустите его одной командой PowerShell:

```powershell
irm https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-0.9.1-windows-x64-portable.zip -OutFile LiteMiner.zip; Expand-Archive LiteMiner.zip .; .\LiteMiner-0.9.1-windows-x64\LiteMiner-GUI.exe
```

Требования: Windows 10 или 11 (x64) и актуальный драйвер видеокарты. Графическому приложению нужна Windows 10 версии 1809 или новее, консольный майнер (`LiteMiner.exe` и `.bat`-файлы) работает на любой Windows 10 x64.

> [!TIP]
> Ещё нет кошелька? Бесплатный [аккаунт Kryptex](https://www.kryptex.com/register?ref=b629c482) подходит для обеих монет: укажите его имя пользователя (`krxXXXXXX`) вместо кошелька, а Kryptex выплатит заработанное в BTC или USDT - как вы выберете.

### Linux

Самый быстрый способ: одна команда скачивает, распаковывает и запускает майнинг. Замените `YOUR_WALLET` на свой кошелёк (и пул, если используете другой):

Pearl:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-0.9.1-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-0.9.1-linux-x64 && ./LiteMiner -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
```

Quantus:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-0.9.1-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-0.9.1-linux-x64 && ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1
```

В той же папке лежит графическое приложение: `./LiteMiner-GUI`.

Пакеты для разных дистрибутивов:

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

Пакет `liteminer` содержит консольный майнер для серверов и ригов, `liteminer-gui` добавляет графическое приложение. Чтобы запустить майнер как службу, выполните `sudo systemctl enable --now liteminer@YOUR_USER`; служба читает `~/.local/share/liteminer/miner.json`. Подробнее: `man liteminer`.

Требования: x86-64; glibc 2.28 или новее для консольного майнера (Ubuntu 20.04, Debian 10, RHEL 8 и новее) и 2.34 или новее для графического приложения (Ubuntu 22.04, Debian 12, Fedora 35, RHEL 9 и новее); X11 или Wayland. Для NVIDIA нужен проприетарный драйвер (CUDA Toolkit не нужен), для AMD - драйвер OpenCL, например ROCm. Минимальным системам и контейнерам для пулов с TLS нужен ещё пакет `ca-certificates`.

### HiveOS

Для быстрой настройки импортируйте лист PRL или QTC из README.md внутри архива HiveOS и выберите свой кошелёк.

В HiveOS Pearl - это монета **PRL**, а Quantus - **QUAN**: тикер QTC там принадлежит другой монете (QubitCoin).

Создайте полётный лист (Flight Sheet): **Coin** - ваша монета, **Wallet** - ваш кошелёк, **Pool** - *Configure in miner*, **Miner** - *Custom*. Затем нажмите **Setup Miner Config** и заполните:

| Поле | Значение |
|---|---|
| Miner name | `liteminer` (заполнится из URL) |
| Installation URL | `https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/liteminer-0.9.1.tar.gz` |
| Hash algorithm | `pearlhash` или `quantus` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` или `%WAL%/%WORKER_NAME%` |
| Pool URL | `stratum+ssl://prl.kryptex.network:8048` (Pearl) или `stratum+ssl://qtc.kryptex.network:8049` (Quantus) |
| Pass | `x` |
| Extra config arguments | необязательно, например `--devices 0,2` или `--thermal off` |

Примените полётный лист к ригу. Все видеокарты майнят под вашим именем воркера (с `--worker-per-gpu` в Extra config arguments у каждой будет свой воркер `<worker>_gpuN`), Hive показывает хешрейт каждой карты, а разгон остаётся в вашем OC-профиле Hive: LiteMiner его не трогает. Журнал: `/var/log/miner/custom/liteminer.log`; консоль: команда `miner` в оболочке Hive. Используется только первый Pool URL; для адреса без `stratum+ssl://` или `stratum+tcp://` TLS определяется автоматически. Extra config arguments можно писать в несколько строк.

### Docker и аренда GPU (Vast.ai, Clore.ai, RunPod и другие GPU-облака)

Docker нужен хост с Linux (или Windows с Docker Desktop и WSL 2), драйвером NVIDIA и [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html). В контейнере поддерживаются только видеокарты NVIDIA.

```bash
docker run -d --name liteminer --gpus all --restart unless-stopped -v liteminer-data:/data \
  liteminer/liteminer:0.9.1 -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
docker logs -f liteminer
```

Вместо параметров контейнер принимает и переменные окружения `LITEMINER_ALGORITHM`, `LITEMINER_POOL`, `LITEMINER_WALLET`, `LITEMINER_WORKER`, `LITEMINER_PASSWORD` и `LITEMINER_DEVICES`. Сохраняйте том `/data`: в нём журналы и результаты подстройки каждой видеокарты, поэтому после перезапуска подстройка не повторяется. `docker stop -t 60 liteminer` даёт каждой видеокарте закончить текущую работу.

В GPU-облаке выберите образ `liteminer/liteminer:0.9.1` и задайте `LITEMINER_ALGORITHM`, `LITEMINER_POOL` и `LITEMINER_WALLET` в переменных окружения шаблона. Или возьмите любой образ Ubuntu с CUDA (например, `nvidia/cuda:12.4.1-base-ubuntu22.04`) и укажите этот скрипт запуска (on-start script):

```bash
apt-get update && apt-get install -y --no-install-recommends ca-certificates curl
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-0.9.1-linux-x64-portable.tar.gz | tar -xz -C /opt
cd /opt/LiteMiner-0.9.1-linux-x64 && nohup ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w cloud1 > /var/log/liteminer.log 2>&1 &
```

Майнить будут все видеокарты инстанса. Журнал можно смотреть командой `tail -f /var/log/liteminer.log`. Арендованные серверы часто работают горячими намеренно: если температурой управляет провайдер, `--thermal off` оставит её ему.

## Загрузки и контрольные суммы

Все файлы выпуска 0.9.1 - на [странице выпусков](https://github.com/liteminergpu/liteminer/releases/latest). Чтобы сверить загруженный файл с `SHA256SUMS.txt`, выполните `certutil -hashfile ФАЙЛ SHA256` в Windows или `sha256sum -c --ignore-missing SHA256SUMS.txt` в Linux.

| Платформа | Файл | Размер | SHA-256 | Проверка |
|---|---|---:|---|---|
| Windows x64 (переносимая версия) | [`LiteMiner-0.9.1-windows-x64-portable.zip`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-0.9.1-windows-x64-portable.zip) | 119.8 МБ | <sub>`7d3f9bca12ed1a0be672158e55cf06d28662f6be6bdd1577563b4f8647267eef`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/7d3f9bca12ed1a0be672158e55cf06d28662f6be6bdd1577563b4f8647267eef) |
| Windows x64 (только графическое приложение) | [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-GUI.exe) | 133.8 МБ | <sub>`da6df1d908c9506ccc1b706c76232f08631bbad46f6bc1e3ab1b2873c3f686fd`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/da6df1d908c9506ccc1b706c76232f08631bbad46f6bc1e3ab1b2873c3f686fd) |
| Linux x64 | [`LiteMiner-0.9.1-linux-x64-portable.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-0.9.1-linux-x64-portable.tar.gz) | 116.1 МБ | <sub>`5ba58404493e86857be5229413b5576e8632ef04f7ad90a40df9d1ea8d75c806`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5ba58404493e86857be5229413b5576e8632ef04f7ad90a40df9d1ea8d75c806) |
| HiveOS | [`liteminer-0.9.1.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/liteminer-0.9.1.tar.gz) | 34.2 МБ | <sub>`898c89511be04d6e8bdc7a54878a3e4d0c4e1cdfa23f7e10eb61d389967f00f2`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/898c89511be04d6e8bdc7a54878a3e4d0c4e1cdfa23f7e10eb61d389967f00f2) |
| Docker (контекст сборки) | [`LiteMiner-0.9.1-docker.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-0.9.1-docker.tar.gz) | 34.2 МБ | <sub>`8d00434f3d574b19b7ea9b559c6e6cc92252041273b9890376d097fb90fa02c3`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/8d00434f3d574b19b7ea9b559c6e6cc92252041273b9890376d097fb90fa02c3) |
| Debian / Ubuntu | [`liteminer_0.9.1_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/liteminer_0.9.1_amd64.deb) | 34.3 МБ | <sub>`a193bbf73451f66af4f7809ee0275b424f08231222dd5dcc25099e5669f9444c`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/a193bbf73451f66af4f7809ee0275b424f08231222dd5dcc25099e5669f9444c) |
| Debian / Ubuntu | [`liteminer-gui_0.9.1_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/liteminer-gui_0.9.1_amd64.deb) | 47.8 МБ | <sub>`0bb642ee8af453f4821dca0c554ba4ddfa1272aaf7a3cfa57cab01c06cc93e44`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/0bb642ee8af453f4821dca0c554ba4ddfa1272aaf7a3cfa57cab01c06cc93e44) |
| Fedora / RHEL / openSUSE | [`liteminer-0.9.1-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/liteminer-0.9.1-1.x86_64.rpm) | 28.0 МБ | <sub>`94c5426912ab9ac5c4b681ceb76ca5369c2167952a2198556e6c7e1a253f01ec`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/94c5426912ab9ac5c4b681ceb76ca5369c2167952a2198556e6c7e1a253f01ec) |
| Fedora / RHEL / openSUSE | [`liteminer-gui-0.9.1-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/liteminer-gui-0.9.1-1.x86_64.rpm) | 32.8 МБ | <sub>`aec5d6d6f799e74bb80752acb9b448d96d25ccc7809d47fc8408e080887035d3`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/aec5d6d6f799e74bb80752acb9b448d96d25ccc7809d47fc8408e080887035d3) |
| Flatpak (любой дистрибутив) | [`LiteMiner-0.9.1.flatpak`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.1/LiteMiner-0.9.1.flatpak) | 61.6 МБ | <sub>`21900748b54a7251d0db902aa0f539c10f1d71aa2a9b15bd4c979d4b58f49d7e`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/21900748b54a7251d0db902aa0f539c10f1d71aa2a9b15bd4c979d4b58f49d7e) |

> [!IMPORTANT]
> Антивирусы помечают почти любой майнер как «потенциально нежелательную программу» или «майнер криптовалюты». Это категория, а не конкретная угроза, поэтому отчёты VirusTotal выше приведены открыто. Скачивайте LiteMiner только с этой страницы и сверяйте контрольную сумму. Если Защитник Windows удалил файл, добавьте папку LiteMiner в его исключения. Интеллектуальное управление приложениями (Smart App Control) в Windows 11, если оно включено, блокирует программы без подписи издателя, в том числе LiteMiner, и не даёт кнопки «Выполнить всё равно»; тогда LiteMiner работает только при выключенной функции (Безопасность Windows → Управление приложениями и браузером).

## Монеты, алгоритмы и комиссия

| Монета | Алгоритм | NVIDIA (CUDA) | AMD / Intel (OpenCL) | Devfee |
|---|---|---|---|---:|
| [Pearl (PRL)](https://pool.kryptex.com/prl) | Pearl (int8 MatMul PoW), `-a pearl` | Pascal (GTX 10) и новее | да (замеров пока нет) | 2% |
| [Quantus (QTC)](https://pool.kryptex.com/qtc) | QPoW (Poseidon2), `-a quantus` | Maxwell (GTX 900) и новее | да | 2% |

Мы добавляем монету, когда вы о ней просите или когда её становится выгодно майнить. Если добавлять пока нечего, мы не раздуваем список, а ускоряем существующие алгоритмы на ваших видеокартах.

## Поддерживаемые пулы

LiteMiner работает с любым пулом, который поддерживает протокол Stratum этой монеты, через TLS (`stratum+ssl://`, с проверкой сертификата) или обычный TCP (`stratum+tcp://`). Пулы ниже встроены в приложение: оно выбирает сервер с наименьшей задержкой, держит другой регион как автоматический резерв и проверяет, что логин подходит по формату для этого пула.

| Пул | PRL | QTC | Логин | Серверов |
|---|---|---|---|---:|
| **[Kryptex](https://pool.kryptex.com/prl)**<br><sub>[регистрация](https://www.kryptex.com/register?ref=b629c482)</sub> | `stratum+ssl://prl.kryptex.network:8048`<br><sub>TLS, TCP 7048</sub> | `stratum+ssl://qtc.kryptex.network:8049`<br><sub>TLS, TCP 7049</sub> | аккаунт Kryptex или кошелёк | 8 |
| **[PearlFortune](https://pearlfortune.org/)** | `stratum+ssl://global.pearlfortune.org:443`<br><sub>TLS, закреплённый сертификат</sub> | - | адрес кошелька | 1 |
| **[LuckyPool](https://pearl.luckypool.io/)** | `stratum+ssl://pearl-eu1.luckypool.io:3360`<br><sub>TLS, закреплённый сертификат</sub> | `stratum+ssl://eu.lproute.com:5660`<br><sub>TLS, закреплённый сертификат</sub> | адрес кошелька | 19 |
| **[F2Pool](https://www.f2pool.com/coin/pearl)**<br><sub>[регистрация](https://www.f2pool.com/user/signup)</sub> | `stratum+tcp://pearl.f2pool.com:5500`<br><sub>только TCP</sub> | `stratum+tcp://qtc.f2pool.com:4500`<br><sub>только TCP</sub> | имя аккаунта на пуле | 1 |
| **[HeroMiners](https://pearl.herominers.com/)** | `stratum+ssl://de.pearl.herominers.com:1200`<br><sub>TLS</sub> | `stratum+ssl://de.quantus.herominers.com:1155`<br><sub>TLS</sub> | адрес кошелька | 15 |
| **[2Miners](https://2miners.com/prl-mining-pool)** | `stratum+ssl://prl.2miners.com:11818`<br><sub>TLS, TCP 1818</sub> | `stratum+ssl://qtc.2miners.com:13636`<br><sub>TLS, TCP 3636</sub> | адрес кошелька | 3 |

Консольный майнер умеет то же самое через файл конфигурации (`LiteMiner --init` создаёт пример):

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

`backup_pools` вмещает до восьми пулов; майнер сам возвращается на основной пул, как только тот снова работает. `tcp_fallback` использует незашифрованный порт, только если через TLS подключиться не удаётся совсем. `proxy` направляет подключение к пулу через SOCKS5 (логин и пароль задаются в `LITEMINER_PROXY_USERNAME` и `LITEMINER_PROXY_PASSWORD`), а `doh_url` определяет адрес пула через DNS over HTTPS.

## Параметры CLI

**В графическом приложении всё это настраивается галочками, так что этот раздел можно пропустить.** Для терминала - все параметры майнера, взятые из самой программы этого выпуска:

| Параметр | Описание |
|---|---|
| `-V`, `--version` | показать версию и сборку и выйти |
| `-a`, `--algorithm` `ALGORITHM` | `pearl` (по умолчанию), `quantus` / `qpow` / `qtc` |
| `--config` `CONFIG` | файл конфигурации JSON (по умолчанию `miner.json` для Pearl и `quantus.json` для Quantus) |
| `-o`, `--pool` `POOL` | адрес пула с портом: `stratum+ssl://host:port` или `stratum+tcp://host:port` |
| `-u`, `--wallet` `WALLET` | адрес кошелька или аккаунт пула |
| `-w`, `--worker` `WORKER` | имя воркера (по умолчанию `rig1`) |
| `-p`, `--password` `PASSWORD` | пароль пула (по умолчанию `x`) |
| `--devices` `DEVICES` | `all` (по умолчанию: видеокарты с CUDA или Metal и видеокарты не NVIDIA с OpenCL) либо номера через запятую или `opencl:N`; каждая видеокарта работает в отдельном изолированном процессе |
| `--list-devices` | показать видеокарты и монеты, которые может майнить каждая из них, и выйти (с `--log-format json` - в формате JSON) |
| `-B`, `--benchmark` | бенчмарк: на вашем пуле и кошельке, если они заданы, иначе онлайн с автоматическим переходом в офлайн |
| `--benchmark-seconds` `BENCHMARK_SECONDS` | длительность бенчмарка после подготовки видеокарт (по умолчанию 900 секунд; `0` - до остановки) |
| `--worker-per-gpu` | при нескольких видеокартах: отдельный worker на пуле для каждой, с именем <worker>_gpuN; по умолчанию все карты майнят под одним именем |
| `--stop-file` `PATH` | аккуратно остановиться (каждая видеокарта закончит текущую работу), как только появится этот файл |
| `--no-autotune` | использовать настройки вычислений из конфигурации без подбора; подстройка под нагрузку и видеопамять остаётся |
| `--autotune` | Pearl на полной скорости: при запуске подобрать настройки вычислений замерами (до 4 минут без майнинга) вместо встроенных для архитектуры; результат сохраняется для следующих запусков |
| `--background` | автоматический режим: полная скорость, пока видеокарта свободна; уступает играм и другим программам на видеокарте и встаёт на паузу, пока им нужна вся карта |
| `--idle-only` | полная скорость, только пока компьютером никто не пользуется (нет ввода с клавиатуры и мыши `--idle-seconds` секунд); в остальное время пауза, подключение к пулу сохраняется; в Windows также уступает другим программам на видеокарте, как автоматический режим |
| `--idle-seconds` `IDLE_SECONDS` | сколько секунд без клавиатуры и мыши ждать перед началом майнинга (10..86400, по умолчанию 120); включает `--idle-only` |
| `--no-load-pause` | не вставать на паузу, когда другие программы сильно нагружают видеокарту, а майнить на минимальном уровне; включает `--background`, если не задан `--idle-only` |
| `--mine-on-battery` | майнить и при работе от батареи (по умолчанию пауза до подключения к сети: от батареи хешрейт обычно намного ниже) |
| `--allow-sleep` | разрешить компьютеру засыпать по таймеру простоя во время майнинга (по умолчанию он не засыпает, пока видеокарта майнит; экран при этом может отключаться) |
| `--oc` `{off,eco,profit,boost}` | частоты и лимит мощности видеокарт: off (по умолчанию) их не трогает; eco ищет лучший хешрейт на ватт (ниже напряжение ядра, лимит мощности и частоты, которые не нужны монете); profit измеряет настройки от рабочей частоты вниз и включает ту, что приносит больше всего за вычетом электричества (--power-price; проверка каждые 6 часов по ценам за последние 6 часов, смена только при выигрыше от 3%; пауза, пока все настройки убыточны); boost ищет наибольший хешрейт (выше частота ядра, пока это окупается и результаты верны). Лимит мощности и напряжение никогда не поднимаются выше заводских. Пока только NVIDIA; нужны права администратора (Windows спросит один раз за сеанс) или root. Исходные настройки возвращаются на паузе, при замедлении и при выходе |
| `--oc-replace` | вместе с --oc eco, profit или boost: начинать с заводских настроек на видеокартах, у которых частоты или лимит мощности изменила другая программа (MSI Afterburner, разгон HiveOS) или пользователь; без него отправная точка - эти настройки. В любом случае они возвращаются, когда майнинг останавливается |
| `--oc-search-while-drawing` | с --oc: подбирать настройки, даже пока на видеокарте рисует другая программа (монитор, удалённый доступ); по умолчанию подбор ждёт, пока это закончится, потому что отрисовка искажает его замеры |
| `--power-price` `PRICE` | с --oc profit: цена электричества за кВт·ч (в валюте --power-currency); без неё режим profit работает на настройке с наибольшим хешрейтом на ватт, как eco |
| `--power-currency` `CODE` | валюта --power-price (по умолчанию USD; другие - по публичным ежедневным курсам) |
| `--fan-target` `C` | держать каждую видеокарту около этой температуры во время майнинга (50..85 C), меняя скорость вентиляторов: горячее - сразу быстрее, холоднее - медленнее через некоторое время, у цели без изменений. По умолчанию выключено (вентиляторами управляет драйвер или другая программа). Пока только NVIDIA; права администратора (Windows спросит один раз за сеанс) или root. Вентиляторы возвращаются к прежнему управлению, когда видеокарта перестаёт майнить; программа, которая сама управляет вентиляторами (MSI Afterburner), выключает эту функцию |
| `--fan-min` `PERCENT` | с --fan-target: наименьшая скорость вентиляторов в процентах (по умолчанию 0: наименьшая, которую позволяет драйвер) |
| `--oc-reset` | забыть настройки, найденные --oc, и записи о сбоях на всех видеокартах (сначала показывает их и спрашивает); следующий запуск --oc ищет заново. Сами настройки видеокарт не меняются. Сначала остановите майнинг; в Linux запускайте от root, как и --oc |
| `--api-port` `API_PORT` | порт локального JSON API только для чтения (по умолчанию 4280, при занятости выбирается автоматически) |
| `--api-endpoint-file` `PATH` | записать фактический порт локального API и идентификатор сеанса в этот файл |
| `--api-bind` `API_BIND` | адрес API: только `127.0.0.1` (по умолчанию), `::1` или `localhost` |
| `--no-api` | отключить локальный JSON API (он нужен графическому приложению) |
| `--thermal` `{auto,custom,off}` | защита от перегрева: `auto` (по умолчанию: чип замедляется выше 85 °C, пауза при 90 °C, продолжение ниже 80 °C на любой видеокарте; память - по пределу драйвера, если он сообщает её температуру), `custom` (`--thermal-soft/hard/resume`; включается сама, если они заданы) или `off` |
| `--thermal-gpu` `LABEL=SOFT:HARD:RESUME` | свои пределы чипа для одной видеокарты, например `gpu1=80:88:75` (повторяйте для каждой; не вместе с `--thermal off`) |
| `--thermal-soft` `THERMAL_SOFT` | своя температура чипа, °C, выше которой майнер замедляется |
| `--thermal-hard` `THERMAL_HARD` | своя температура чипа, °C, при которой майнинг встаёт на паузу |
| `--thermal-resume` `THERMAL_RESUME` | температура чипа, °C, ниже которой майнинг возобновляется |
| `--thermal-memory-soft` `THERMAL_MEMORY_SOFT` | своя температура памяти, °C, выше которой майнер замедляется |
| `--thermal-memory-hard` `THERMAL_MEMORY_HARD` | своя температура памяти, °C, при которой майнинг встаёт на паузу |
| `--thermal-memory-resume` `THERMAL_MEMORY_RESUME` | температура памяти, °C, ниже которой майнинг возобновляется |
| `-v`, `--verbose` | показывать дополнительную рабочую диагностику |
| `--no-color` | вывод в консоль без цветов |
| `--log-file` `LOG_FILE` | logs/liteminer.log - файл журнала (по умолчанию в пользовательском каталоге рабочих данных; ротация при 10 МБ, хранятся 3 файла) |
| `--no-log-file` | не писать журнал в файл |
| `--log-format` `{text,json}` | вывод в консоль: `text` (по умолчанию) или по одной JSON-записи на строку (для скриптов) |
| `--no-update-check` | не проверять наличие новой версии (по умолчанию раз в 3-4 часа читается публичная страница выпусков; передаются только название и версия программы) |
| `--gui` | открыть графическое приложение (в Windows также `LiteMiner-GUI.exe`) |
| `--init` | создать примеры конфигураций `miner.example.json` и `quantus.example.json` в текущей папке |
| `--runtime-info` | показать папку с распакованными файлами программы |
| `--verify-package` | проверить все файлы программы по встроенным контрольным суммам |

Частые сценарии:

```bash
LiteMiner --list-devices                                # что видит LiteMiner и какие монеты может майнить каждая видеокарта
LiteMiner -a quantus ... --devices 0,2                  # майнить только на видеокартах 0 и 2 (по воркеру на каждую)
LiteMiner -a pearl ... --background                     # автоматический режим: уступать играм и другим программам на GPU
LiteMiner -a pearl ... --idle-only --idle-seconds 300   # майнить только после 5 минут без клавиатуры и мыши
LiteMiner -a quantus ... --thermal-gpu gpu1=78:86:72    # свои температурные пределы для одной карты
LiteMiner -B -a pearl --benchmark-seconds 300           # бенчмарк на 5 минут, кошелёк не нужен
```

## Статистика и журналы

**Консоль.** Каждые 30 секунд майнер выводит таблицу: скорость, температура, вентилятор, мощность, эффективность, принятые и отклонённые шары и состояние каждой видеокарты; между таблицами - по строке на событие (новое задание, шара, переподключение, защита от перегрева). С `--log-format json` консоль вместо этого выводит по одной JSON-записи на строку, готовой для `jq` или сборщика журналов.

**Файл журнала.** `logs/liteminer.log` в каталоге рабочих данных пользователя. При 10 МБ он ротируется, хранятся три файла. `--log-file` переносит его, `--no-log-file` отключает.
При параллельных запусках из одной папки каждый экземпляр получает свой журнал по умолчанию (`liteminer.log`, `liteminer-2.log` и так далее).

**Локальный API.** Небольшой JSON API только для чтения на `127.0.0.1:4280`. Его использует графическое приложение, могут использовать и ваши скрипты и панели мониторинга:

Если порт CLI по умолчанию занят, майнер выбирает свободный порт и выводит фактический URL в журнал. Для фиксированного порта укажите `--api-port`.

| Адрес | Что возвращает |
|---|---|
| `GET /api/v1/summary` | итоги рига: версия, алгоритм, время работы, состояние, общая скорость и её единица, шары (принятые, отклонённые, ожидающие), максимальная температура, мощность, энергия, пулы |
| `GET /api/v1/devices` | то же для каждой видеокарты: название, состояние, скорость, шары, температура, вентилятор, мощность, пул |
| `GET /api/v1/health` | `ok`, `starting`, `degraded` или `down` (HTTP 503 при `down`) - для сторожевых скриптов |
| `GET /api/v1/history` | последний час каждой видеокарты с шагом 5 секунд: скорость, температура, мощность |

```bash
curl -s http://127.0.0.1:4280/api/v1/summary
```

```json
{"api_version":1,"product":"LiteMiner","version":"0.9.1","algorithm":"quantus","uptime_seconds":180.4,
 "health":"ok","devices":1,"device_states":{"mining":1},"rate":518.6,"unit":"MH/s","rate_window_seconds":60,
 "shares":{"accepted":2,"rejected":0,"submitted":2,"lost_unacknowledged":0,"discarded_stale":0,"verification_rejected":0,"pending":0},
 "max_temperature_c":64,"power_w":196.0,"pools":["qtc.kryptex.network:8049"]}
```

API слушает только локальный интерфейс (`--api-bind` принимает `127.0.0.1`, `::1` или `localhost`), проверяет заголовок `Host` против атак DNS rebinding и никогда не отдаёт кошелёк, пароль или значения конфигурации. Команд управления в нём **нет намеренно**: ничто в сети не может остановить, перенастроить или перенаправить ваш майнер. Чтобы остановить майнер из скрипта, используйте `--stop-file ПУТЬ` (как только файл появится, каждая видеокарта закончит текущую работу и майнер завершится) или отправьте Ctrl+C / SIGINT.

**HiveOS** получает хешрейт каждой видеокарты (с привязкой по шине PCI) через стандартную статистику custom-майнера; температуры и вентиляторы Hive берёт сам.

## Видеокарты и хешрейт

Реальные результаты LiteMiner 0.9.1 и его недавних сборок на 70 моделях видеокарт. Знак `?` означает, что мы ещё не измеряли эту пару, а не что она не работает.

#### GeForce и TITAN

| Видеокарта | PRL, TH/s | QTC, MH/s | Последний тест |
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

#### Майнинговые карты (CMP, P104)

| Видеокарта | PRL, TH/s | QTC, MH/s | Последний тест |
|---|---:|---:|---|
| CMP 90HX | 65.4 | 345.5 | 2026-12 |
| CMP 70HX | 55.2 | 211.8 | 2026-11 |
| CMP 50HX | 43.9 | 371.5 | 2026-11 |
| CMP 40HX | 55.2 | 250.8 | 2026-11 |
| CMP 30HX | 1.16 | 159.0 | 2026-11 |
| P104-100 | 6.17 | 50.2 | 2026-11 |

#### Рабочие станции и дата-центры

| Видеокарта | PRL, TH/s | QTC, MH/s | Последний тест |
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

| Видеокарта | PRL, TH/s | QTC, MH/s | Последний тест |
|---|---:|---:|---|
| RX 9070 XT | 137.7 | 293.2 | 2026-11 |
| RX 9060 XT | 70.7 | 160.3 | 2026-11 |
| RX 7900 XT | 48.0 | 334.3 | 2026-11 |
| RX 7900 XTX | 59.6 | 396.4 | 2026-11 |
| RX 7800 XT | 31.8 | 235.2 | 2026-11 |

Вашей карты нет или она медленнее, чем здесь? Запустите `LiteMiner -B` (по умолчанию 15 минут) и пришлите результат на [lmsupp@proton.me](mailto:lmsupp@proton.me).

## Где LiteMiner хранит файлы

| Что | Windows | Linux |
|---|---|---|
| Настройки графического приложения | `%LOCALAPPDATA%\LiteMiner\data` | `~/.local/share/liteminer` |
| Конфигурация консольного майнера | `miner.json` и `quantus.json` в текущей папке | так же; для пакетов - `~/.local/share/liteminer` |
| Журналы | `%LOCALAPPDATA%\LiteMiner\runtime\logs\liteminer.log` | `~/.cache/LiteMiner/runtime/logs/liteminer.log` |

Программа переносимая: каждый EXE содержит всё необходимое и проверяет свои файлы при каждом запуске. Новая версия, распакованная в другую папку, сохраняет ваши настройки, а старые распакованные версии удаляются автоматически.

## Решение проблем

<details>
<summary><b>«No GPU found that LiteMiner can use»</b></summary>

Установите свежий драйвер с сайта [NVIDIA](https://www.nvidia.com/Download/index.aspx) или [AMD](https://www.amd.com/en/support). На NVIDIA для Pearl нужна Pascal (GTX 10) или новее, для Quantus - Maxwell (GTX 900) или новее. `LiteMiner --list-devices` покажет, какие видеокарты видит майнер и какие монеты может майнить каждая из них.
</details>

<details>
<summary><b>Антивирус удалил LiteMiner</b></summary>

Большинство антивирусов помечает майнеры по категории, а не из-за конкретной угрозы. Сверьте файл с `SHA256SUMS.txt` и отчётом VirusTotal в разделе [Загрузки и контрольные суммы](#загрузки-и-контрольные-суммы), затем добавьте папку LiteMiner в исключения. LiteMiner сначала пробует распаковать файлы в `.liteminer-runtime-v2` внутри `%TEMP%`, затем рядом с EXE, затем внутри `%LOCALAPPDATA%`. Если он всё равно не запускается, сообщение об ошибке назовёт папки, которые он пробовал: добавьте их тоже в исключения или разрешите в AppLocker.
</details>

<details>
<summary><b>«Another LiteMiner is already mining on this GPU» (код выхода 8)</b></summary>

Видеокарту одновременно может использовать только одна копия LiteMiner. Закройте другую копию (или графическое приложение: оно запускает собственный майнер) либо дайте каждой копии свои видеокарты через `--devices`.
</details>

<details>
<summary><b>Ошибки TLS на минимальном Linux или в контейнере</b></summary>

Установите `ca-certificates`: LiteMiner проверяет сертификаты пулов по системному хранилищу и не майнит через непроверенное соединение.
</details>

<details>
<summary><b>Майнинг не начинается в HiveOS</b></summary>

Откройте консоль командой `miner` или журнал `/var/log/miner/custom/liteminer.log`; аргументы, собранные из полётного листа, лежат в `/hive/miners/custom/liteminer/liteminer.args`. Частые причины: Pool URL ведёт на пул другой монеты (монету LiteMiner берёт из адреса известного пула); пул отклоняет логин (проверьте кошелёк или логин `krx...`; для логина-почты нужен шаблон `%WAL%/%WORKER_NAME%`); ригу не хватает памяти (каждой карте нужно около 200 МБ для Pearl и 300 МБ для Quantus); после неудачной загрузки осталась битая копия (`/hive/miners/custom/custom-get <Installation URL> -f`); старый образ HiveOS (`hive-replace -s -y`). Статистика пула появляется через 15-20 минут после запуска; хешрейт раньше виден в панели Hive и в консоли `miner`. «Its mining kernel failed the startup check»: сбросьте профиль разгона (настроенный под другой алгоритм часто даёт здесь ошибки вычислений). Медленная карта может искать шару 30 минут и дольше (Pearl на GTX 10 / P104-100): не ставьте перезапуск сторожевого таймера «нет шар» короче этого. Горячая карта с 85 C замедляется, а при 90 C встаёт на паузу, и в панели хешрейт ниже или 0: пусть её охладит autofan Hive, а если риг уже защищают вентиляторы и критическая температура Hive, добавьте в Extra config `--thermal off`.
</details>

<details>
<summary><b>Игры подтормаживают во время майнинга</b></summary>

Выберите в приложении режим *Автоматический* (в терминале - `--background`): он уступает видеокарту играм и встаёт на паузу, пока им нужна вся карта. Режим *Только когда компьютер не используется* (`--idle-only`) майнит, только пока вас нет за компьютером.
</details>

## Поддержка

Вопросы, сообщения об ошибках и результаты бенчмарков: [lmsupp@proton.me](mailto:lmsupp@proton.me).

Или напишите нам: Telegram [@liteminergpu](https://t.me/liteminergpu) · Discord [liteminer.support](https://discord.com/users/1572214196995624980)

Перед тем как написать, выполните `LiteMiner --list-devices` и приложите его вывод вместе с `logs/liteminer.log`.

## Лицензия

LiteMiner можно бесплатно скачивать и использовать, с комиссией разработчика 2%, указанной выше. Исходный код не публикуется.

Майнинг расходует электроэнергию: следите за температурой, счетами за электричество и законами вашей страны. LiteMiner предоставляется «как есть», без каких-либо гарантий. Полностью запрещены декомпиляция, изменение и другие подобные действия с программой, за исключением сторонних библиотек в её составе. Запрещено распространять LiteMiner в составе программ, потенциально наносящих вред компьютеру («вирусов»), а также в других случаях, нарушающих законодательство вашей страны. Запрещено использовать LiteMiner на компьютерах, владельцы которых не давали вам разрешения устанавливать и/или использовать майнер криптовалюты.
