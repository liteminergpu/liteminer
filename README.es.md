<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <b>Español</b> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.vi.md">Tiếng Việt</a></p>

<p align="center"><img src="assets/banner.png" width="880" alt="LiteMiner. Light, yet fast."></p>

<p align="center"><b>La forma sencilla de minar Pearl, Quantus y otras monedas con GPU NVIDIA y AMD, y Monero con el procesador.</b></p>

<p align="center">
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/liteminergpu/liteminer?label=release&color=6b5bff"></a>
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Downloads" src="https://img.shields.io/github/downloads/liteminergpu/liteminer/total?label=downloads&logo=github"></a>
<a href="https://hub.docker.com/r/liteminer/liteminer"><img alt="Docker pulls" src="https://img.shields.io/docker/pulls/liteminer/liteminer?logo=docker&logoColor=white"></a>
<a href="#inicio-rápido"><img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20HiveOS-0a7bbb"></a>
<a href="#gpu-y-hashrate"><img alt="GPUs" src="https://img.shields.io/badge/GPU-NVIDIA%20%7C%20AMD-76b900?logo=nvidia&logoColor=white"></a>
<a href="#monedas-algoritmos-y-comisión-del-desarrollador"><img alt="Coins" src="https://img.shields.io/badge/coins-PRL%20%7C%20QTC%20%7C%20Z0%20%7C%20qhash%20%7C%20NOID%20%7C%20TRAI%20%7C%20XMR-e8a33d"></a>
<a href="#monedas-algoritmos-y-comisión-del-desarrollador"><img alt="Dev fee" src="https://img.shields.io/badge/dev%20fee-2%25-555555"></a>
<a href="https://www.virustotal.com/gui/file/51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f"><img alt="VirusTotal" src="https://img.shields.io/badge/VirusTotal-report-394eff?logo=virustotal&logoColor=white"></a>
<a href="#soporte"><img alt="Support" src="https://img.shields.io/badge/support-lmsupp%40proton.me-6d4aff?logo=protonmail&logoColor=white"></a>
<a href="https://t.me/liteminergpu"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-%40liteminergpu-26A5E4?logo=telegram&logoColor=white"></a>
<a href="https://discord.com/users/1572214196995624980"><img alt="Discord" src="https://img.shields.io/badge/Discord-liteminer.support-5865F2?logo=discord&logoColor=white"></a>
<a href="#licencia"><img alt="License" src="https://img.shields.io/badge/license-freeware%2C%20closed%20source-lightgrey"></a>
</p>

LiteMiner es el minero que siempre has querido: algoritmos actualizados y ajustados para cada arquitectura de GPU, una cómoda aplicación de escritorio (GUI) o un minero de terminal (CLI), elección automática de la moneda, pools de respaldo, consejos prácticos y un registro fácil de leer. Puede funcionar a toda velocidad en un rig o trabajar en silencio, en segundo plano, en tu PC de todos los días, cediendo la GPU a los juegos y a otros programas. Para Windows, Linux y HiveOS.

## Contenido

- [Capturas de pantalla](#capturas-de-pantalla)
- [Lo más destacado](#lo-más-destacado)
- [Inicio rápido](#inicio-rápido): [Windows](#windows) · [Linux](#linux) · [HiveOS](#hiveos) · [Docker y alquiler de GPU](#docker-y-alquiler-de-gpu-vastai-cloreai-runpod-y-otras-nubes-de-gpu)
- [Descargas y sumas de verificación](#descargas-y-sumas-de-verificación)
- [Monedas, algoritmos y comisión del desarrollador](#monedas-algoritmos-y-comisión-del-desarrollador)
- [Pools compatibles](#pools-compatibles)
- [Opciones de la CLI](#opciones-de-la-cli)
- [Estadísticas y registros](#estadísticas-y-registros)
- [GPU y hashrate](#gpu-y-hashrate)
- [Dónde guarda LiteMiner sus archivos](#dónde-guarda-liteminer-sus-archivos)
- [Solución de problemas](#solución-de-problemas)
- [Soporte](#soporte)
- [Licencia](#licencia)

## Capturas de pantalla

<p align="center"><img src="assets/gui-dashboard-es.png" width="880" alt="Interfaz gráfica (GUI)"><br><sub>Interfaz gráfica (GUI)</sub></p>

<p align="center"><img src="assets/cli-rig.png" width="880" alt="Minero en la consola (CLI)"><br><sub>Minero en la consola (CLI)</sub></p>

<details>
<summary><b>Más capturas: asistente de configuración y ajustes</b></summary>
<br>
<p align="center"><img src="assets/gui-wizard-es.png" width="49%" alt="Asistente de configuración"> <img src="assets/gui-settings-es.png" width="49%" alt="Ajustes: monedas de las tarjetas gráficas"></p>
<p align="center"><img src="assets/gui-processor-es.png" width="49%" alt="Ajustes: monedas del procesador"> <img src="assets/gui-cards-es.png" width="49%" alt="Ajustes: frecuencias y potencia de las tarjetas gráficas"></p>
</details>

## Lo más destacado

**1. Empieza a minar en un par de clics, sin rebuscar en la documentación.** Descomprime el archivo, abre `LiteMiner-GUI` y responde a unas pocas preguntas sencillas. El asistente de configuración explica qué son un monedero y un pool, elige el servidor del pool más cercano, comprueba tu dirección y empieza a minar, aunque nunca hayas tenido nada que ver con las criptomonedas. La aplicación está disponible en 11 idiomas. ¿Prefieres la terminal? El mismo minero se inicia allí con un solo comando.

**2. Rápido y con cifras honestas.** Cada arquitectura de GPU tiene sus propios ajustes integrados, y para Pearl el minero puede afinarlos además en tu tarjeta. Después de cada cambio volvemos a medir la velocidad en nuestras GPU y en GPU alquiladas. La [tabla de hashrate](#gpu-y-hashrate) muestra lo que LiteMiner consiguió de verdad en cada tarjeta probada: solo mediciones reales, sin estimaciones y sin redondear al alza.

**3. Las funciones que echabas de menos.** Mina la moneda que más paga ahora mismo y cambia automáticamente cuando otra se vuelva más rentable. El minero detecta cuándo inicias un juego o usas la GPU para otra cosa y reduce su carga para no molestarte. Pausa con batería, evita la suspensión solo mientras mina, protege la GPU del sobrecalentamiento, se recupera solo de los fallos del pool y de la red, y mucho más. Cada una de estas funciones se configura con un solo clic.

Y algunas cosas de las que nunca tendrás que preocuparte:

- **Un ajuste de la GPU que trabaja por ti.** Elige un objetivo y LiteMiner encuentra los ajustes para tu tarjeta:
  - **Beneficio (en la aplicación, Máximo beneficio): el máximo dinero después de pagar la electricidad.** *Boost* no mira el precio de la electricidad y *Eco* no mira el precio de la moneda. *Beneficio* cuenta los dos. Aunque suene extraño, *Eco* no siempre es el modo más rentable: para ganar más después de pagar la electricidad, a menudo hay que ceder un poco de eficiencia, porque el hashrate adicional aporta más de lo que cuesta la electricidad adicional. LiteMiner mide el hashrate y el consumo de tu propia tarjeta con varios ajustes y usa el que más gana. Cada 6 horas vuelve a comprobar los precios y cambia a otro ajuste si ahora gana más. Cuando minar cuesta más de lo que da, la minería se pausa y sigue en cuanto vuelve a compensar. Solo tienes que indicar el precio de tu electricidad. Pocos mineros tienen un modo así.
  - **Boost (Hashrate máximo): el hashrate más alto** que tu tarjeta puede dar dentro de su límite de potencia de fábrica.
  - **Eco (Silencioso y económico): el mayor hashrate por vatio.** La tarjeta funciona más fría y silenciosa.
  - **En todos los modos,** los ajustes cambian en pasos pequeños, se comprueban los resultados y, a la primera señal de problema, LiteMiner retrocede un paso. El límite de potencia y el voltaje nunca superan los valores de fábrica, y tus propios ajustes vuelven en cuanto la minería se pausa o se detiene. Mientras no elijas un modo, los ajustes de la tarjeta se quedan como están, y el undervolt o el límite de potencia de tu propia herramienta siguen funcionando. Por ahora, para GPU NVIDIA.
- **Tres modos de minería:** *Velocidad máxima*; *Automático*, que va a toda velocidad mientras la GPU está libre y te la cede cuando la necesitas; *Solo cuando el equipo no se usa*.
- **Un proceso por GPU.** Si una tarjeta falla o su controlador se bloquea, solo se reinicia esa tarjeta, no todo el rig.
- **Una moneda para cada tarjeta.** En un PC con tarjetas gráficas distintas, la aplicación de escritorio puede minar dos monedas a la vez, cada una en las tarjetas que más ganan con ella.
- **El procesador también puede minar:** Monero, QRL, Tari y [otras monedas](#monedas-algoritmos-y-comisión-del-desarrollador), junto a las tarjetas gráficas o por su cuenta. En el modo *Automático* usa menos hilos mientras utilizas el PC.
- **Pools que no fallan:** TLS con verificación de certificados, elección automática del servidor más cercano, hasta ocho pools de respaldo, TCP normal donde TLS está bloqueado, proxies SOCKS5 y DNS sobre HTTPS.
- **Una API local de solo lectura** para paneles y scripts, y registros en JSON si los necesitas.
- **Cada share se verifica en la CPU** antes de enviarlo, así que un error de cálculo de la GPU nunca se convierte en shares rechazados.

## Inicio rápido

### Windows

1. [Descarga la última versión](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip) (`LiteMiner-1.0.1-windows-x64-portable.zip`).
2. Descomprime el archivo en cualquier carpeta.
3. Abre **`LiteMiner-GUI.exe`**. El asistente de configuración te guiará en el resto.

O descarga solo [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-GUI.exe): la misma aplicación de escritorio en un solo archivo, se abre sin descomprimir.

¿Prefieres la terminal? Escribe tu monedero (y tu pool, si usas otro) al principio de `start_LiteMiner_pearl.bat` o `start_LiteMiner_quantus.bat` y ejecútalo. Estos archivos arrancan en el modo *Boost* y Windows pide permisos de administrador; con `OC=off` al principio del archivo, los ajustes de la tarjeta se quedan como están. O inicia el minero directamente:

```bat
LiteMiner.exe -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
LiteMiner.exe -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1 --background
```

O descárgalo, descomprímelo e inícialo con un solo comando de PowerShell:

```powershell
irm https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip -OutFile LiteMiner.zip; Expand-Archive LiteMiner.zip .; .\LiteMiner-1.0.1-windows-x64\LiteMiner-GUI.exe
```

Requisitos: Windows 10 u 11 (x64) y un controlador gráfico actualizado. La aplicación de escritorio necesita Windows 10 versión 1809 o posterior; el minero de terminal (`LiteMiner.exe` y los archivos `.bat`) funciona en cualquier Windows 10 x64.

> [!TIP]
> ¿Aún no tienes monedero? Una [cuenta de Kryptex](https://www.kryptex.com/register?ref=b629c482) gratuita sirve para Pearl, Quantus, Monero y Tari: escribe su nombre de usuario (`krxXXXXXX`) como monedero y Kryptex te pagará en BTC o en USDT, como prefieras.

### Linux

La forma más rápida: un solo comando descarga, descomprime y empieza a minar. Sustituye `YOUR_WALLET` por tu monedero (y el pool, si usas otro):

Pearl:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-1.0.1-linux-x64 && ./LiteMiner -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
```

Quantus:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-1.0.1-linux-x64 && ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1
```

En la misma carpeta está la aplicación de escritorio: `./LiteMiner-GUI`.

Paquetes para distintas distribuciones:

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

El paquete `liteminer` contiene el minero de terminal para servidores y rigs; `liteminer-gui` añade la aplicación de escritorio. Para ejecutar el minero como servicio, usa `sudo systemctl enable --now liteminer@YOUR_USER`; el servicio lee `~/.local/share/liteminer/miner.json`. Más detalles: `man liteminer`.

Requisitos: x86-64; glibc 2.28 o posterior para el minero de terminal (Ubuntu 20.04, Debian 10, RHEL 8 o posteriores) y 2.34 o posterior para la aplicación de escritorio (Ubuntu 22.04, Debian 12, Fedora 35, RHEL 9 o posteriores); X11 o Wayland. NVIDIA necesita el controlador propietario (no hace falta el CUDA Toolkit); AMD, un controlador OpenCL como ROCm. Los sistemas mínimos y los contenedores también necesitan el paquete `ca-certificates` para los pools con TLS.

### HiveOS

Para agilizar la configuración, importa la hoja PRL o QTC del README.md incluido en el archivo de HiveOS y selecciona tu monedero.

En HiveOS, Pearl es la moneda **PRL** y Quantus es **QUAN**: allí el ticker QTC pertenece a otra moneda (QubitCoin).

Crea una Flight Sheet: **Coin**: tu moneda; **Wallet**: tu monedero; **Pool**: *Configure in miner*; **Miner**: *Custom*. Después pulsa **Setup Miner Config** y rellena:

| Campo | Valor |
|---|---|
| Miner name | `liteminer` (se rellena a partir de la URL) |
| Installation URL | `https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1.tar.gz` |
| Hash algorithm | `pearlhash`, `quantus`, `z0`, `qubitcoin`, `parano1d` o `tenrai` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` o `%WAL%/%WORKER_NAME%` |
| Pool URL | `stratum+ssl://prl.kryptex.network:8048` (Pearl) o `stratum+ssl://qtc.kryptex.network:8049` (Quantus) |
| Pass | `x` |
| Extra config arguments | opcional, por ejemplo `--devices 0,2` o `--thermal off` |

Aplica la Flight Sheet al rig. Todas las GPU minan con tu nombre de worker (con `--worker-per-gpu` en Extra config arguments cada una tiene su propio worker `<worker>_gpuN`), Hive muestra el hashrate de cada GPU y el overclock se queda en tu perfil OC de Hive: LiteMiner no lo toca si no añades `--oc` o `--fan-target`. Registro: `/var/log/miner/custom/liteminer.log`; consola: `miner` en la shell de Hive. Solo se usa la primera Pool URL; en una dirección sin `stratum+ssl://` ni `stratum+tcp://`, TLS se detecta automáticamente. Extra config arguments puede ocupar varias líneas.

### Docker y alquiler de GPU (Vast.ai, Clore.ai, RunPod y otras nubes de GPU)

Docker necesita un host con Linux (o Windows con Docker Desktop y WSL 2) con el controlador de NVIDIA y el [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html). El contenedor solo es compatible con GPU NVIDIA.

```bash
docker run -d --name liteminer --gpus all --restart unless-stopped -v liteminer-data:/data \
  liteminer/liteminer:1.0.1 -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
docker logs -f liteminer
```

En lugar de opciones, el contenedor también acepta las variables de entorno `LITEMINER_ALGORITHM`, `LITEMINER_POOL`, `LITEMINER_WALLET`, `LITEMINER_WORKER`, `LITEMINER_PASSWORD` y `LITEMINER_DEVICES`. Conserva el volumen `/data`: guarda los registros y los resultados del ajuste de cada GPU, así que tras un reinicio no hay que volver a ajustar. `docker stop -t 60 liteminer` deja que cada GPU termine su trabajo actual.

En una nube de GPU, elige la imagen `liteminer/liteminer:1.0.1` y define `LITEMINER_ALGORITHM`, `LITEMINER_POOL` y `LITEMINER_WALLET` en las variables de entorno de la plantilla. O toma cualquier imagen de Ubuntu con CUDA (por ejemplo, `nvidia/cuda:12.4.1-base-ubuntu22.04`) y usa esto como script de inicio (on-start script):

```bash
apt-get update && apt-get install -y --no-install-recommends ca-certificates curl
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz -C /opt
cd /opt/LiteMiner-1.0.1-linux-x64 && nohup ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w cloud1 > /var/log/liteminer.log 2>&1 &
```

Minarán todas las GPU de la instancia. Sigue el registro con `tail -f /var/log/liteminer.log`. Los servidores alquilados suelen funcionar calientes por diseño: si el proveedor controla las temperaturas, `--thermal off` se las deja a él.

## Descargas y sumas de verificación

Todos los archivos de la versión 1.0.1 están en la [página de versiones](https://github.com/liteminergpu/liteminer/releases/latest). Para comprobar una descarga con `SHA256SUMS.txt`, ejecuta `certutil -hashfile ARCHIVO SHA256` en Windows o `sha256sum -c --ignore-missing SHA256SUMS.txt` en Linux.

| Plataforma | Archivo | Tamaño | SHA-256 | Análisis |
|---|---|---:|---|---|
| Windows x64 (portable) | [`LiteMiner-1.0.1-windows-x64-portable.zip`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip) | 137.8 MB | <sub>`51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f) |
| Windows x64 (solo aplicación de escritorio) | [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-GUI.exe) | 152.9 MB | <sub>`08e13b9411a4f7176e2d3798488618c0cf6590dfdd724eac0b5c833b7b31b76c`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/08e13b9411a4f7176e2d3798488618c0cf6590dfdd724eac0b5c833b7b31b76c) |
| Linux x64 | [`LiteMiner-1.0.1-linux-x64-portable.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz) | 133.6 MB | <sub>`5a5e1d974837d97f4a2a8904c2c54ac28622c2f941f73da5afc78e5bf9532f1c`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5a5e1d974837d97f4a2a8904c2c54ac28622c2f941f73da5afc78e5bf9532f1c) |
| HiveOS | [`liteminer-1.0.1.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1.tar.gz) | 41.6 MB | <sub>`183766b5482c8e4fcb7a4dea521beac703a6780691fe2ceaca8528c21a0977fe`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/183766b5482c8e4fcb7a4dea521beac703a6780691fe2ceaca8528c21a0977fe) |
| Docker (contexto de compilación) | [`LiteMiner-1.0.1-docker.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-docker.tar.gz) | 41.6 MB | <sub>`6508b79d13b743d5b9cc7554b4f88b661dc707e6db3716c0656e00792248e8f7`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/6508b79d13b743d5b9cc7554b4f88b661dc707e6db3716c0656e00792248e8f7) |
| Debian / Ubuntu (minero de terminal) | [`liteminer_1.0.1_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer_1.0.1_amd64.deb) | 41.7 MB | <sub>`9f77905d856a70c3194ff069410c5b0273c582ca6b9b7d91bafc2216be77654f`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/9f77905d856a70c3194ff069410c5b0273c582ca6b9b7d91bafc2216be77654f) |
| Debian / Ubuntu (aplicación de escritorio) | [`liteminer-gui_1.0.1_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-gui_1.0.1_amd64.deb) | 50.5 MB | <sub>`5fe506a3491ba01dc5926d66e8d7455ea5f7767c2396d0c3a4d1fab726a62487`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5fe506a3491ba01dc5926d66e8d7455ea5f7767c2396d0c3a4d1fab726a62487) |
| Fedora / RHEL / openSUSE (minero de terminal) | [`liteminer-1.0.1-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1-1.x86_64.rpm) | 34.8 MB | <sub>`5608e64c48a61bc4a480b51eaebe516e3bb2e1f76d933fe1ee97c53b13f16ef4`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5608e64c48a61bc4a480b51eaebe516e3bb2e1f76d933fe1ee97c53b13f16ef4) |
| Fedora / RHEL / openSUSE (aplicación de escritorio) | [`liteminer-gui-1.0.1-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-gui-1.0.1-1.x86_64.rpm) | 34.2 MB | <sub>`6b210e7279f8115c3db4d17d23868671545c23a6de4b3bb328d0735299b8adb4`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/6b210e7279f8115c3db4d17d23868671545c23a6de4b3bb328d0735299b8adb4) |
| Flatpak (cualquier distribución) | [`LiteMiner-1.0.1.flatpak`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1.flatpak) | 69.4 MB | <sub>`478b5eb5f711ffe644902546b6ff872d26d5aa6fe90802e41e0059aa6cbdc6c1`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/478b5eb5f711ffe644902546b6ff872d26d5aa6fe90802e41e0059aa6cbdc6c1) |

> [!IMPORTANT]
> Los antivirus marcan casi cualquier minero como «programa potencialmente no deseado» o «minero de criptomonedas». Es una categoría, no una amenaza concreta, y por eso arriba enlazamos abiertamente los informes de VirusTotal. Descarga LiteMiner solo desde esta página y comprueba la suma de verificación. Si Windows Defender elimina el archivo, añade la carpeta de LiteMiner a sus exclusiones. El Control inteligente de aplicaciones (Smart App Control) de Windows 11, si está activado, bloquea los programas sin firma del editor, LiteMiner incluido, y no ofrece el botón «Ejecutar de todos modos»; en ese caso LiteMiner solo funciona con esa función desactivada (Seguridad de Windows → Control de aplicaciones y explorador).

## Monedas, algoritmos y comisión del desarrollador

| Moneda | Algoritmo | NVIDIA (CUDA) | AMD / Intel (OpenCL) | Devfee |
|---|---|---|---|---:|
| [Pearl (PRL)](https://pool.kryptex.com/prl) | Pearl (MatMul PoW: int8, FP8), `-a pearl` | Pascal (GTX 10) o posterior<br><sub>PRL tras el hard fork: TITAN V, RTX 20 o posterior</sub> | sí | 2% |
| [Quantus (QTC)](https://pool.kryptex.com/qtc) | QPoW (Poseidon2), `-a quantus` | Maxwell (GTX 900) o posterior | sí | 2% |
| [z0 (Z0)](https://miners.science/coin/z0) | QPoW (Poseidon2), `-a z0` | Maxwell (GTX 900) o posterior | sí | 2%&nbsp;(QTC) |
| [Qubitcoin (qhash)](https://qtc.luckypool.io/) | qhash (SHA-256 + circuit), `-a qubitcoin` | Maxwell (GTX 900) o posterior | sí | 2% |
| [Parano1d (NOID)](https://noid.luckypool.io/) | Poseidon2b, `-a parano1d` | Ampere (RTX 30) o posterior, controlador 610+ | no | 2% |
| [Tenrai (TRAI)](https://trai.suprnova.cc/) | TenQ, `-a tenrai` | Maxwell (GTX 900) o posterior | sí | 2% |

**En el procesador**, junto a las tarjetas gráficas o por su cuenta: un interruptor de la aplicación de escritorio en Ajustes, Minería. En la terminal, `--cpu` con `--cpu-coin` suma el procesador a una moneda de las tarjetas gráficas, y `-a` con el nombre de la tabla mina solo en el procesador.

| Moneda | En la terminal | Pools integrados | Devfee |
|---|---|---|---:|
| Monero (XMR) | `monero` | Kryptex: `stratum+ssl://xmr.kryptex.network:8029` <sub>TLS</sub><br>HeroMiners: `stratum+ssl://de.monero.herominers.com:1111` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| QRL | `qrl` | HeroMiners: `stratum+ssl://de.qrl.herominers.com:1166` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Tari (XTM) | `tari-rx` | Kryptex: `stratum+ssl://xtm-rx.kryptex.network:8038` <sub>TLS</sub><br>LuckyPool: `stratum+ssl://eu.lproute.com:9118` <sub>TLS, certificado fijado</sub> | 2%&nbsp;(XTM) |
| Epic Cash (EPIC) | `epic` | EpicPool: `stratum+ssl://eu1.epicpool.io:3334` <sub>TLS</sub><br>IniAku: `stratum+ssl://eu.epic.iniaku.my.id:3334` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Zephyr (ZEPH) | `zephyr` | HeroMiners: `stratum+ssl://de.zephyr.herominers.com:1123` <sub>TLS</sub><br>2Miners: `stratum+ssl://zeph.2miners.com:12222` <sub>TLS</sub><br>MiningOcean: `stratum+ssl://de-zephyr.miningocean.org:5442` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Salvium (SAL) | `salvium` | MiningOcean: `stratum+ssl://de-salvium.miningocean.org:8442` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| XDAG | `xdag` | XDAG Miner: `stratum+ssl://equal.xdagminer.com:13003` <sub>TLS, certificado fijado</sub> | 2%&nbsp;(XMR) |
| Etica (ETI) | `etica` | XdagReef: `stratum+tcp://mine.xdagreef.org:3101` <sub>solo TCP</sub> | 2%&nbsp;(XMR) |

La aplicación de escritorio puede elegir por sí sola la más rentable de estas monedas; nunca elige XDAG ni Etica, porque casi no se negocian. Entre paréntesis está la moneda en la que se mina la comisión. La biblioteca para el procesador es RandomX (BSD-3-Clause, © tevador, The Monero Project); va dentro del programa y solo se escribe en el disco cuando activas la minería en el procesador. Si el antivirus elimina ese archivo, solo se detiene el procesador; las tarjetas gráficas siguen minando.

Añadimos una moneda cuando nos la pides o cuando empieza a merecer la pena minarla. Cuando no hay nada nuevo que valga la pena, no inflamos la lista: hacemos más rápidos los algoritmos existentes en tu GPU.

## Pools compatibles

LiteMiner funciona con cualquier pool compatible con el protocolo Stratum de la moneda, por TLS (`stratum+ssl://`, con verificación del certificado) o por TCP normal (`stratum+tcp://`). Los pools de abajo vienen integrados en la aplicación: elige el servidor con menor latencia, mantiene otra región como respaldo automático y comprueba que tu inicio de sesión tenga el formato correcto para ese pool.

| Pool | PRL | QTC | Z0 | qhash | NOID | TRAI | Inicio de sesión | Servidores |
|---|---|---|---|---|---|---|---|---:|
| **[Kryptex](https://pool.kryptex.com/prl)**<br><sub>[registrarse](https://www.kryptex.com/register?ref=b629c482)</sub> | `stratum+ssl://prl.kryptex.network:8048`<br><sub>TLS, TCP 7048</sub> | `stratum+ssl://qtc.kryptex.network:8049`<br><sub>TLS, TCP 7049</sub> | - | - | - | - | cuenta de Kryptex o monedero | 8 |
| **[PearlFortune](https://pearlfortune.org/)** | `stratum+ssl://global.pearlfortune.org:443`<br><sub>TLS, certificado fijado</sub> | - | - | - | - | - | dirección del monedero | 1 |
| **[LuckyPool](https://pearl.luckypool.io/)** | `stratum+ssl://pearl-eu1.luckypool.io:3360`<br><sub>TLS, certificado fijado</sub> | `stratum+ssl://eu.lproute.com:5660`<br><sub>TLS, certificado fijado</sub> | - | `stratum+ssl://qtc-eu.lproute.com:8610`<br><sub>TLS, certificado fijado</sub> | `stratum+ssl://eu.lproute.com:3338`<br><sub>TLS, certificado fijado</sub> | - | dirección del monedero | 19 |
| **[F2Pool](https://www.f2pool.com/coin/pearl)**<br><sub>[registrarse](https://www.f2pool.com/user/signup)</sub> | `stratum+tcp://pearl.f2pool.com:5500`<br><sub>solo TCP</sub> | `stratum+tcp://qtc.f2pool.com:4500`<br><sub>solo TCP</sub> | - | - | - | - | nombre de la cuenta del pool | 1 |
| **[HeroMiners](https://pearl.herominers.com/)** | `stratum+ssl://de.pearl.herominers.com:1200`<br><sub>TLS</sub> | `stratum+ssl://de.quantus.herominers.com:1155`<br><sub>TLS</sub> | - | `stratum+ssl://de.qubitcoin.herominers.com:1195`<br><sub>TLS</sub> | `stratum+ssl://de.parano1d.herominers.com:1115`<br><sub>TLS</sub> | - | dirección del monedero | 15 |
| **[2Miners](https://2miners.com/prl-mining-pool)** | `stratum+ssl://prl.2miners.com:11818`<br><sub>TLS, TCP 1818</sub> | `stratum+ssl://qtc.2miners.com:13636`<br><sub>TLS, TCP 3636</sub> | - | - | - | - | dirección del monedero | 3 |
| **[miners.science](https://miners.science/coin/z0)** | - | - | `stratum+ssl://stratum.miners.science:8845`<br><sub>TLS</sub> | - | - | - | dirección del monedero | 5 |
| **[InnovPool](https://z0.innovpool.com/)**<br><sub>[registrarse](https://z0.innovpool.com/)</sub> | - | - | `stratum+ssl://global.innovpool.com:24143`<br><sub>TLS, TCP 24133</sub> | - | - | `stratum+tcp://global.innovpool.com:24233`<br><sub>solo TCP</sub> | dirección del monedero | 12 |
| **[Suprnova](https://noid.suprnova.cc/)** | - | - | - | - | `stratum+ssl://noid.suprnova.cc:3341`<br><sub>TLS, TCP 3337</sub> | `stratum+ssl://trai.suprnova.cc:8686`<br><sub>TLS, TCP 8684</sub> | dirección del monedero | 1 |

El minero de terminal ofrece lo mismo en su archivo de configuración (`LiteMiner --init` crea un ejemplo):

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

`backup_pools` admite hasta ocho pools; el minero vuelve solo al pool principal en cuanto este funciona de nuevo. `tcp_fallback` usa el puerto sin cifrar solo cuando TLS no consigue conectar de ninguna manera. `proxy` envía la conexión al pool a través de SOCKS5 (el usuario y la contraseña van en `LITEMINER_PROXY_USERNAME` y `LITEMINER_PROXY_PASSWORD`), y `doh_url` resuelve la dirección del pool mediante DNS sobre HTTPS.

## Opciones de la CLI

**En la aplicación de escritorio todo esto se configura con casillas, así que puedes saltarte esta sección.** Para la terminal, aquí están todas las opciones del minero, tomadas del propio programa de esta versión:

| Opción | Descripción |
|---|---|
| `-V`, `--version` | mostrar la versión y la compilación y salir |
| `-a`, `--algorithm` `ALGORITHM` | `pearl` (predeterminado), `quantus` / `qpow` / `qtc`, `z0`, `qubitcoin`, `parano1d`, `tenrai`; en el procesador: `randomx` (Monero), `qrl`, `tari-rx`, `epic`, `zephyr`, `salvium`, `xdag`, `etica` |
| `--config` `CONFIG` | archivo de configuración JSON (predeterminado: `miner.json` para Pearl, `quantus.json` para Quantus y, para las demás, el nombre de la moneda, como `z0.json` o `monero.json`) |
| `-o`, `--pool` `POOL` | dirección del pool con el puerto: `stratum+ssl://host:port` o `stratum+tcp://host:port` |
| `-u`, `--wallet` `WALLET` | dirección del monedero o cuenta del pool |
| `-w`, `--worker` `WORKER` | nombre del worker (predeterminado: `rig1`) |
| `-p`, `--password` `PASSWORD` | contraseña del pool (predeterminada: `x`) |
| `--devices` `DEVICES` | `all` (predeterminado: GPU con CUDA o Metal y GPU no NVIDIA con OpenCL) o números separados por comas / `opencl:N`; cada GPU funciona en su propio proceso aislado |
| `--list-devices` | mostrar las GPU y las monedas que puede minar cada una, y salir (con `--log-format json`, en JSON) |
| `-B`, `--benchmark` | prueba de rendimiento: en tu pool y monedero si están configurados; si no, en línea, con paso automático al modo sin conexión |
| `--benchmark-seconds` `BENCHMARK_SECONDS` | duración de la prueba tras preparar las GPU (predeterminado: 900 segundos; `0`: hasta que se detenga) |
| `--worker-per-gpu` | con varias GPU: un worker aparte en el pool para cada una, llamado <worker>_gpuN; por defecto todas minan con un solo nombre |
| `--stop-file` `PATH` | detenerse de forma ordenada (cada GPU termina su trabajo actual) en cuanto exista este archivo |
| `--no-autotune` | usar los ajustes de cálculo de la configuración sin ajuste automático; la adaptación a la carga y a la VRAM sigue activa |
| `--autotune` | Pearl a velocidad máxima: al iniciar, medir y elegir los ajustes de cálculo (hasta 4 min sin minar) en lugar de los integrados para la arquitectura; el resultado se guarda para los siguientes inicios |
| `--background` | modo automático: velocidad máxima mientras la GPU está libre; cede el paso a los juegos y a otros programas que usan la GPU y se pausa mientras necesitan toda la tarjeta |
| `--idle-only` | velocidad máxima solo mientras nadie usa el equipo (sin teclado ni ratón durante `--idle-seconds`); el resto del tiempo en pausa, con la conexión al pool abierta; en Windows también cede el paso a otros programas que usan la GPU, como el modo automático |
| `--idle-seconds` `IDLE_SECONDS` | segundos sin teclado ni ratón antes de empezar a minar (10..86400, predeterminado: 120); activa `--idle-only`, salvo con `--cpu-mode idle` |
| `--no-load-pause` | no pausar cuando otros programas cargan mucho la GPU, sino seguir minando al nivel más bajo; activa `--background` si no se indica `--idle-only` |
| `--cpu` | minar además Monero u otra moneda en el procesador, junto a las tarjetas gráficas, con su propio pool y monedero (`--cpu-pool`, `--cpu-wallet`); para minar solo en el procesador, use `--algorithm randomx` |
| `--cpu-coin` `COIN` | moneda para `--cpu`: `monero` (predeterminado), `qrl`, `tari-rx`, `epic`, `zephyr`, `salvium`, `xdag`, `etica` |
| `--cpu-pool` `POOL` | pool de esa moneda para `--cpu` (`stratum+ssl://host:port`) |
| `--cpu-wallet` `WALLET` | dirección de esa moneda o cuenta del pool para `--cpu` |
| `--cpu-mode` `{auto,full,idle}` | `auto` (predeterminado): menos hilos mientras usa el equipo o los programas necesitan el procesador, y aún menos junto a un juego a pantalla completa; `full`: siempre todos los hilos; `idle`: solo mientras nadie usa el equipo |
| `--cpu-threads` `N` | número máximo de hilos de minería en el procesador (predeterminado: según sus cachés, medido una vez) |
| `--mine-on-battery` | seguir minando con batería (de forma predeterminada se pausa hasta volver a la corriente: con batería el hashrate suele ser mucho menor) |
| `--allow-sleep` | permitir que el equipo entre en suspensión por inactividad mientras mina (de forma predeterminada no se suspende mientras una GPU mina; la pantalla sí puede apagarse) |
| `--oc` `{off,eco,profit,boost}` | frecuencias y límite de potencia de las GPU: off (por defecto) no los toca; eco busca el mejor hashrate por vatio (menos voltaje del núcleo, límite de potencia y las frecuencias que la moneda no necesita); profit mide ajustes desde el reloj de trabajo hacia abajo y usa el que más gana descontando la electricidad (--power-price; se revisa cada 6 horas con los precios de las últimas 6 horas, solo cambia con un 3% más; pausa mientras todos los ajustes pierden dinero); boost busca el hashrate más alto (más frecuencia del núcleo mientras compense y los resultados sean correctos). El límite de potencia y el voltaje nunca superan los valores de fábrica. Por ahora solo NVIDIA; requiere derechos de administrador (Windows pregunta una vez por sesión) o root. La configuración original vuelve en pausa, al reducir la velocidad y al salir |
| `--oc-replace` | con --oc eco, profit o boost: empezar desde la configuración de fábrica en las GPU cuyas frecuencias o límite de potencia cambió otro programa (MSI Afterburner, OC de HiveOS) o el usuario; sin esta opción, el punto de partida es esa configuración. En ambos casos vuelve cuando se detiene la minería |
| `--oc-search-while-drawing` | con --oc: buscar los ajustes aunque otro programa dibuje en la GPU (un monitor, un escritorio remoto); por defecto la búsqueda espera a que termine, porque el dibujo falsea sus mediciones |
| `--power-price` `PRICE` | con --oc profit: el precio de la electricidad por kWh (en --power-currency); sin él, el modo profit usa el ajuste con más hashrate por vatio, como eco |
| `--power-currency` `CODE` | la moneda de --power-price (USD por defecto; las demás según tipos de cambio diarios públicos) |
| `--fan-target` `C` | mantener cada GPU cerca de esta temperatura mientras mina (50..85 C) ajustando la velocidad del ventilador: más caliente - más rápido al instante, más fría - más lento tras un rato, sin cambios cerca del objetivo. Desactivado por defecto (los ventiladores los controla el driver u otro programa). Por ahora solo NVIDIA; derechos de administrador (Windows pregunta una vez por sesión) o root. Los ventiladores vuelven a su control anterior cuando la GPU deja de minar; un programa que controla los ventiladores por sí mismo (MSI Afterburner) lo desactiva |
| `--fan-min` `PERCENT` | con --fan-target: la velocidad mínima del ventilador en porcentaje (0 por defecto: la mínima que permite el driver) |
| `--oc-reset` | olvidar los ajustes que encontró --oc y sus registros de fallos en todas las GPU, tras mostrarlos y preguntar; la siguiente ejecución de --oc vuelve a buscar. Los ajustes de la GPU en sí no cambian. Detenga antes la minería; en Linux ejecútelo como root, igual que --oc |
| `--api-port` `API_PORT` | puerto de la API JSON local de solo lectura (4280 por defecto, automático si está ocupado) |
| `--api-endpoint-file` `PATH` | guardar en este archivo el puerto asignado a la API local y el ID de sesión |
| `--api-bind` `API_BIND` | dirección de escucha de la API: solo `127.0.0.1` (predeterminada), `::1` o `localhost` |
| `--no-api` | desactivar la API JSON local (la necesita la aplicación de escritorio) |
| `--thermal` `{auto,custom,off}` | protección térmica: `auto` (predeterminado: el chip se ralentiza por encima de 85 °C, se pausa a 90 °C y se reanuda por debajo de 80 °C en cualquier GPU; la memoria sigue el límite del controlador si este indica su temperatura), `custom` (`--thermal-soft/hard/resume`; se activa sola al indicarlos) u `off` |
| `--thermal-gpu` `LABEL=SOFT:HARD:RESUME` | límites propios del chip para una GPU, por ejemplo `gpu1=80:88:75` (repetir para cada GPU; no junto con `--thermal off`) |
| `--thermal-soft` `THERMAL_SOFT` | temperatura propia del chip (°C) a partir de la cual se reduce la velocidad |
| `--thermal-hard` `THERMAL_HARD` | temperatura propia del chip (°C) a la que se pausa la minería |
| `--thermal-resume` `THERMAL_RESUME` | temperatura del chip (°C) por debajo de la cual se reanuda la minería |
| `--thermal-memory-soft` `THERMAL_MEMORY_SOFT` | temperatura propia de la memoria (°C) a partir de la cual se reduce la velocidad |
| `--thermal-memory-hard` `THERMAL_MEMORY_HARD` | temperatura propia de la memoria (°C) a la que se pausa la minería |
| `--thermal-memory-resume` `THERMAL_MEMORY_RESUME` | temperatura de la memoria (°C) por debajo de la cual se reanuda la minería |
| `-v`, `--verbose` | mostrar más información de diagnóstico |
| `--no-color` | salida de consola sin colores |
| `--log-file` `LOG_FILE` | logs/liteminer.log - archivo de registro (por defecto en el directorio de ejecución del usuario; rota a los 10 MB y conserva 3 archivos) |
| `--no-log-file` | no escribir un archivo de registro |
| `--log-format` `{text,json}` | salida de consola: `text` (predeterminado) o un registro JSON por línea (para scripts) |
| `--no-update-check` | no buscar nuevas versiones (de forma predeterminada se lee cada 3-4 horas la página pública de versiones; solo se envían el nombre y la versión del programa) |
| `--no-anonymous-telemetry` | no enviar datos de uso anónimos (de forma predeterminada, aproximadamente una vez al día: hashrate, modelo de la tarjeta gráfica, frecuencias, consumo, temperaturas y códigos de error con un ID aleatorio; nunca el monedero, el pool ni el nombre del worker o del equipo) |
| `--gui` | abrir la aplicación de escritorio (en Windows también `LiteMiner-GUI.exe`) |
| `--init` | crear las configuraciones de ejemplo de todas las monedas (`miner.example.json`, `quantus.example.json` y otras) en la carpeta actual |
| `--runtime-info` | mostrar la carpeta con los archivos descomprimidos del programa |
| `--verify-package` | comprobar todos los archivos del programa con sus sumas de verificación integradas |

Ejemplos habituales:

```bash
LiteMiner --list-devices                                # qué GPU ve LiteMiner y qué monedas puede minar cada una
LiteMiner -a quantus ... --devices 0,2                  # minar solo en las GPU 0 y 2
LiteMiner -a pearl ... --background                     # modo automático: ceder el paso a juegos y a otros programas de GPU
LiteMiner -a pearl ... --idle-only --idle-seconds 300   # minar solo tras 5 minutos sin usar el teclado ni el ratón
LiteMiner -a quantus ... --thermal-gpu gpu1=78:86:72    # límites de temperatura propios para una tarjeta
LiteMiner -B -a pearl --benchmark-seconds 300           # prueba de rendimiento de 5 minutos, sin monedero
LiteMiner -a pearl ... --oc eco                         # el mayor hashrate por vatio; necesita permisos de administrador

# Monero en el procesador junto a las GPU
LiteMiner -a pearl ... --cpu --cpu-coin monero --cpu-pool stratum+ssl://xmr.kryptex.network:8029 --cpu-wallet YOUR_XMR_WALLET

# Monero solo en el procesador
LiteMiner -a monero -o stratum+ssl://xmr.kryptex.network:8029 -u YOUR_XMR_WALLET -w rig1
```

## Estadísticas y registros

**Consola.** Cada 30 segundos el minero muestra una tabla con la velocidad, la temperatura, el ventilador, la potencia, la eficiencia, los shares aceptados y rechazados y el estado de cada GPU; entre tablas, una línea por evento (trabajo nuevo, share, reconexión, protección térmica). Con `--log-format json`, la consola muestra en su lugar un registro JSON por línea, listo para `jq` o para un recolector de registros.

**Archivo de registro.** `logs/liteminer.log`, en el directorio de datos de ejecución del usuario. Rota al llegar a 10 MB y se conservan tres archivos. `--log-file` lo cambia de sitio y `--no-log-file` lo desactiva.
Al ejecutar varias instancias desde la misma carpeta, cada una usa su propio registro predeterminado (`liteminer.log`, `liteminer-2.log`, etc.).

**API local.** Una pequeña API JSON de solo lectura en `127.0.0.1:4280`. La usa la aplicación de escritorio, y también pueden usarla tus scripts y paneles:

| Endpoint | Devuelve |
|---|---|
| `GET /api/v1/summary` | totales del rig: versión, algoritmo, tiempo activo, estado, velocidad total y su unidad, shares (aceptados, rechazados, pendientes), temperatura máxima, potencia, energía, pools |
| `GET /api/v1/devices` | lo mismo para cada GPU: nombre, estado, velocidad, shares, temperatura, ventilador, potencia, pool |
| `GET /api/v1/health` | `ok`, `starting`, `degraded` o `down` (HTTP 503 con `down`), para scripts de vigilancia |
| `GET /api/v1/history` | la última hora de cada GPU en pasos de 5 segundos: velocidad, temperatura, potencia |

```bash
curl -s http://127.0.0.1:4280/api/v1/summary
```

```json
{"api_version":1,"product":"LiteMiner","version":"1.0.1","algorithm":"quantus","uptime_seconds":180.4,
 "health":"ok","devices":1,"device_states":{"mining":1},"rate":518.6,"unit":"MH/s","rate_window_seconds":60,
 "shares":{"accepted":2,"rejected":0,"submitted":2,"lost_unacknowledged":0,"discarded_stale":0,"verification_rejected":0,"pending":0},
 "max_temperature_c":64,"power_w":196.0,"pools":["qtc.kryptex.network:8049"]}
```

Si el puerto predeterminado de la CLI está ocupado, se elige uno libre y se registra la URL efectiva. Usa `--api-port` para fijar el puerto.

La API solo escucha en la interfaz de bucle local (`--api-bind` acepta `127.0.0.1`, `::1` o `localhost`), comprueba la cabecera `Host` para impedir ataques de DNS rebinding y nunca devuelve un monedero, una contraseña ni ningún valor de la configuración. **No tiene endpoints de control, a propósito:** nada en la red puede detener, reconfigurar ni redirigir tu minero. Para detenerlo desde un script, usa `--stop-file RUTA` (en cuanto el archivo existe, cada GPU termina su trabajo actual y el minero se cierra) o envía Ctrl+C / SIGINT.

**HiveOS** recibe el hashrate de cada GPU (asociado por bus PCI) mediante las estadísticas estándar de minero personalizado; las temperaturas y los ventiladores los lee el propio Hive.

**Telemetría anónima.** Aproximadamente una vez al día, y también tras un fallo del controlador o cuando `--oc` ha encontrado ajustes, LiteMiner envía un pequeño informe (hasta 32 KB): modelos de tarjeta gráfica, hashrates, frecuencias, consumo, temperaturas, cuánto tiempo minó cada tarjeta, estuvo en pausa o compartió la GPU con otros programas, versiones del controlador y del sistema, el modelo del procesador (si mina), si el PC se usa por Escritorio remoto o con batería, códigos de error y un ID aleatorio que cambia cada 30 días. Nunca contiene el monedero, el pool, el nombre del worker o del equipo, rutas de archivos ni números de serie. El servidor no guarda direcciones IP: solo cuenta las solicitudes con un hash que se borra al terminar el mes. El último informe queda en `anonymous-telemetry-last.json` (`%LOCALAPPDATA%\LiteMiner`, Linux: `~/.cache/LiteMiner`) y se puede leer. Para desactivar la telemetría, usa `--no-anonymous-telemetry` o la casilla de la aplicación en Ajustes, Avanzado. Si un pool usa un proxy o DoH, no se envía nada.

## GPU y hashrate

Resultados reales de LiteMiner 1.0.1 y sus compilaciones recientes en 70 modelos de GPU. Un `?` significa que todavía no hemos medido esa combinación, no que no funcione.

#### GeForce y TITAN

| GPU | PRL ahora, TH/s | PRL tras el hard fork, TH/s | QTC / z0, MH/s | Qubitcoin, GH/s | Parano1d, MH/s | Tenrai, MH/s | Última prueba |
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

#### Tarjetas de minería (CMP, P104)

| GPU | PRL ahora, TH/s | QTC / z0, MH/s | Última prueba |
|---|---:|---:|---|
| CMP 90HX | 65.4 | 345.5 | 2026-12 |
| CMP 70HX | 55.2 | 211.8 | 2026-11 |
| CMP 50HX | 43.9 | 371.5 | 2026-11 |
| CMP 40HX | 55.2 | 250.8 | 2026-11 |
| CMP 30HX | 1.16 | 159.0 | 2026-11 |
| P104-100 | 6.17 | 50.2 | 2026-11 |

#### Estaciones de trabajo y centros de datos

| GPU | PRL ahora, TH/s | QTC / z0, MH/s | Última prueba |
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

| GPU | PRL ahora, TH/s | PRL tras el hard fork, TH/s | QTC / z0, MH/s | Qubitcoin, GH/s | Tenrai, MH/s | Última prueba |
|---|---:|---:|---:|---:|---:|---|
| RX 9070 XT | 137.7 | 71.5 | 304.3 | 2.90 | 3.88 | 2026-12 |
| RX 9060 XT | 70.7 | ? | 160.3 | ? | ? | 2026-11 |
| RX 7900 XT | 48.0 | ? | 334.3 | ? | ? | 2026-11 |
| RX 7900 XTX | 59.6 | 19.3 | 396.4 | 3.54 | 4.91 | 2026-12 |
| RX 7800 XT | 31.8 | ? | 235.2 | ? | ? | 2026-11 |

¿Tu tarjeta no aparece o es más lenta que aquí? Ejecuta `LiteMiner -B` (15 minutos de forma predeterminada) y envíanos el resultado a [lmsupp@proton.me](mailto:lmsupp@proton.me).

## Dónde guarda LiteMiner sus archivos

| Qué | Windows | Linux |
|---|---|---|
| Ajustes de la aplicación de escritorio | `%LOCALAPPDATA%\LiteMiner\data` | `~/.local/share/liteminer` |
| Configuración del minero de terminal | `miner.json`, `quantus.json` y `<coin>.json` en la carpeta actual | lo mismo; con los paquetes, `~/.local/share/liteminer` |
| Registros | `%LOCALAPPDATA%\LiteMiner\runtime\logs\liteminer.log` | `~/.cache/LiteMiner/runtime/logs/liteminer.log` |

El programa es portable: cada EXE contiene todo lo que necesita y comprueba sus propios archivos en cada inicio. Una versión nueva descomprimida en otra carpeta conserva tus ajustes, y las versiones descomprimidas antiguas se eliminan automáticamente.

## Solución de problemas

<details>
<summary><b>«No GPU found that LiteMiner can use» (no se encuentra ninguna GPU utilizable)</b></summary>

Instala el controlador más reciente de [NVIDIA](https://www.nvidia.com/Download/index.aspx) o [AMD](https://www.amd.com/en/support). En NVIDIA, Pearl necesita Pascal (GTX 10) o posterior (tras el hard fork: TITAN V, RTX 20 o posterior) y Quantus, Maxwell (GTX 900) o posterior. `LiteMiner --list-devices` muestra qué GPU ve el minero y qué monedas puede minar cada una.
</details>

<details>
<summary><b>El antivirus eliminó LiteMiner</b></summary>

La mayoría de los antivirus marcan los mineros por categoría, no por una amenaza concreta. Compara el archivo con `SHA256SUMS.txt` y con el informe de VirusTotal de [Descargas y sumas de verificación](#descargas-y-sumas-de-verificación) y, después, añade la carpeta de LiteMiner a las exclusiones. LiteMiner intenta descomprimir sus archivos de programa primero en `.liteminer-runtime-v2` dentro de `%TEMP%`, después junto al EXE y por último dentro de `%LOCALAPPDATA%`. Si aun así no se inicia, el mensaje de error indica las carpetas que probó: añádelas también a las exclusiones o permítelas en AppLocker.
</details>

<details>
<summary><b>«Already mining in another LiteMiner» (código de salida 8)</b></summary>

Solo una copia de LiteMiner puede usar una GPU a la vez. Cierra la otra copia (o la aplicación de escritorio, que ejecuta su propio minero), o asigna a cada copia sus propias GPU con `--devices`.
</details>

<details>
<summary><b>LiteMiner está minando, pero el pool no muestra nada</b></summary>

Los pools muestran un worker nuevo entre 15 y 20 minutos después de su primer share aceptado, y una tarjeta lenta puede pasar 30 minutos o más sin ninguno. Abre la página exacta del monedero o de la cuenta que escribiste. Algunos pools aceptan cualquier texto como inicio de sesión, así que un error al escribir el monedero no detiene la minería; si la dirección no parece de esa moneda, el registro lo avisa. Si no hay conexión, comprueba el puerto: `stratum+ssl://` es para el cifrado, `stratum+tcp://` para el que no lo está, y sin ninguno de los dos LiteMiner lo averigua solo.
</details>

<details>
<summary><b>Errores de TLS en un Linux mínimo o en un contenedor</b></summary>

Instala `ca-certificates`: LiteMiner verifica los certificados de los pools con el almacén del sistema y no mina a través de una conexión sin verificar.
</details>

<details>
<summary><b>La minería no empieza en HiveOS</b></summary>

Abre la consola con `miner` o lee `/var/log/miner/custom/liteminer.log`; los argumentos generados a partir de la Flight Sheet están en `/hive/miners/custom/liteminer/liteminer.args`. Causas frecuentes: la Pool URL es de otra moneda (LiteMiner toma la moneda de la dirección de un pool conocido); el pool rechaza el inicio de sesión (revisa el monedero o el usuario `krx...`; un usuario de correo electrónico necesita `%WAL%/%WORKER_NAME%`); el rig se queda sin memoria (cada GPU necesita unos 200 MB); una copia dañada tras una descarga fallida (`/hive/miners/custom/custom-get <Installation URL> -f`); una imagen antigua de HiveOS (`hive-replace -s -y`). El pool muestra sus estadísticas 15-20 minutos después del inicio; el panel de Hive y la consola `miner` muestran el hashrate antes. «Its mining kernel failed the startup check»: restablece el perfil de overclock (uno ajustado para otro algoritmo suele calcular mal aquí). Una tarjeta lenta puede tardar 30 minutos o más en encontrar un share (Pearl en una GTX 10 / P104-100): no pongas el reinicio del watchdog «sin shares» por debajo de eso. Una tarjeta caliente se ralentiza desde 85 C y se pausa a 90 C, así que el panel muestra menos o 0: deje que el autofan de Hive la enfríe, o añada `--thermal off` en Extra config si el control de ventiladores y la temperatura crítica de Hive ya protegen el rig.
</details>

<details>
<summary><b>¿Cómo actualizo?</b></summary>

Primero cierra la copia en marcha: clic derecho en el icono de LiteMiner junto al reloj y *Salir*, o Ctrl+C en el terminal. Después descarga la nueva versión e iníciala. La aplicación guarda la configuración en tu carpeta de usuario, así que no tienes que volver a introducir nada. Si minas con un script de inicio, copia tu monedero y los demás ajustes del archivo `start_LiteMiner_*` antiguo al nuevo antes de reemplazarlo. Paquetes de Linux: instala el paquete nuevo encima del antiguo.
</details>

<details>
<summary><b>Los juegos van a tirones mientras se mina</b></summary>

Elige el modo *Automático* en la aplicación (`--background` en la terminal): cede la GPU a los juegos y se pausa mientras necesitan toda la tarjeta. El modo *Solo cuando el equipo no se usa* (`--idle-only`) mina únicamente mientras no estás. En las tarjetas AMD con Linux el modo *Automático* aún no funciona: usa allí `--idle-only`.
</details>

## Soporte

Preguntas, informes de errores y resultados de pruebas de rendimiento: [lmsupp@proton.me](mailto:lmsupp@proton.me).

O escríbenos: Telegram [@liteminergpu](https://t.me/liteminergpu) · Discord [liteminer.support](https://discord.com/users/1572214196995624980)

Antes de escribir, ejecuta `LiteMiner --list-devices` y adjunta su salida junto con `logs/liteminer.log`.

## Licencia

LiteMiner se puede descargar y usar gratis, con la comisión del desarrollador del 2% indicada arriba. El código fuente no se publica.

La minería consume electricidad: vigila las temperaturas, tu factura de la luz y las leyes de tu país. LiteMiner se ofrece tal cual, sin ninguna garantía. Quedan totalmente prohibidas la descompilación, la modificación y cualquier otra acción similar sobre el programa, salvo en las bibliotecas de terceros que incluye. Se prohíbe redistribuir LiteMiner como parte de programas que puedan dañar el ordenador («virus»), así como en cualquier otro caso que infrinja las leyes de tu país. Se prohíbe usar LiteMiner en ordenadores cuyos propietarios no te hayan autorizado a instalar y/o usar un minero de criptomonedas.
