<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <b>Português</b> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.vi.md">Tiếng Việt</a></p>

<p align="center"><img src="assets/banner.png" width="880" alt="LiteMiner. Light, yet fast."></p>

<p align="center"><b>O jeito simples de minerar Pearl, Quantus e outras moedas em GPUs NVIDIA e AMD, e Monero no processador.</b></p>

<p align="center">
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/liteminergpu/liteminer?label=release&color=6b5bff"></a>
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Downloads" src="https://img.shields.io/github/downloads/liteminergpu/liteminer/total?label=downloads&logo=github"></a>
<a href="https://hub.docker.com/r/liteminer/liteminer"><img alt="Docker pulls" src="https://img.shields.io/docker/pulls/liteminer/liteminer?logo=docker&logoColor=white"></a>
<a href="#início-rápido"><img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20HiveOS-0a7bbb"></a>
<a href="#gpus-e-hashrate"><img alt="GPUs" src="https://img.shields.io/badge/GPU-NVIDIA%20%7C%20AMD-76b900?logo=nvidia&logoColor=white"></a>
<a href="#moedas-algoritmos-e-taxa-do-desenvolvedor"><img alt="Coins" src="https://img.shields.io/badge/coins-PRL%20%7C%20QTC%20%7C%20Z0%20%7C%20qhash%20%7C%20NOID%20%7C%20TRAI%20%7C%20XMR-e8a33d"></a>
<a href="#moedas-algoritmos-e-taxa-do-desenvolvedor"><img alt="Dev fee" src="https://img.shields.io/badge/dev%20fee-2%25-555555"></a>
<a href="https://www.virustotal.com/gui/file/51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f"><img alt="VirusTotal" src="https://img.shields.io/badge/VirusTotal-report-394eff?logo=virustotal&logoColor=white"></a>
<a href="#suporte"><img alt="Support" src="https://img.shields.io/badge/support-lmsupp%40proton.me-6d4aff?logo=protonmail&logoColor=white"></a>
<a href="https://t.me/liteminergpu"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-%40liteminergpu-26A5E4?logo=telegram&logoColor=white"></a>
<a href="https://discord.com/users/1572214196995624980"><img alt="Discord" src="https://img.shields.io/badge/Discord-liteminer.support-5865F2?logo=discord&logoColor=white"></a>
<a href="#licença"><img alt="License" src="https://img.shields.io/badge/license-freeware%2C%20closed%20source-lightgrey"></a>
</p>

LiteMiner é o minerador que você sempre quis: algoritmos atualizados e ajustados para cada arquitetura de GPU, um aplicativo de desktop prático (GUI) ou um minerador de terminal (CLI), escolha automática da moeda, pools reserva, dicas úteis e um log fácil de ler. Ele pode rodar em velocidade máxima em um rig ou trabalhar em silêncio, em segundo plano, no seu PC do dia a dia, dando lugar a jogos e outros programas. Para Windows, Linux e HiveOS.

## Conteúdo

- [Capturas de tela](#capturas-de-tela)
- [Destaques](#destaques)
- [Início rápido](#início-rápido): [Windows](#windows) · [Linux](#linux) · [HiveOS](#hiveos) · [Docker e aluguel de GPUs](#docker-e-aluguel-de-gpus-vastai-cloreai-runpod-e-outras-nuvens-de-gpu)
- [Downloads e somas de verificação](#downloads-e-somas-de-verificação)
- [Moedas, algoritmos e taxa do desenvolvedor](#moedas-algoritmos-e-taxa-do-desenvolvedor)
- [Pools compatíveis](#pools-compatíveis)
- [Opções da CLI](#opções-da-cli)
- [Estatísticas e logs](#estatísticas-e-logs)
- [GPUs e hashrate](#gpus-e-hashrate)
- [Onde o LiteMiner guarda os arquivos](#onde-o-liteminer-guarda-os-arquivos)
- [Solução de problemas](#solução-de-problemas)
- [Suporte](#suporte)
- [Licença](#licença)

## Capturas de tela

<p align="center"><img src="assets/gui-dashboard-pt.png" width="880" alt="Interface gráfica (GUI)"><br><sub>Interface gráfica (GUI)</sub></p>

<p align="center"><img src="assets/cli-rig.png" width="880" alt="Minerador no console (CLI)"><br><sub>Minerador no console (CLI)</sub></p>

<details>
<summary><b>Mais capturas: assistente de configuração e configurações</b></summary>
<br>
<p align="center"><img src="assets/gui-wizard-pt.png" width="49%" alt="Assistente de configuração"> <img src="assets/gui-settings-pt.png" width="49%" alt="Configurações: moedas das placas de vídeo"></p>
<p align="center"><img src="assets/gui-processor-pt.png" width="49%" alt="Configurações: moedas do processador"> <img src="assets/gui-cards-pt.png" width="49%" alt="Configurações: frequências e potência das placas de vídeo"></p>
</details>

## Destaques

**1. Comece a minerar em poucos cliques, sem garimpar a documentação.** Descompacte o arquivo, abra o `LiteMiner-GUI` e responda a algumas perguntas simples. O assistente de configuração explica o que são carteira e pool, escolhe o servidor de pool mais próximo, confere o seu endereço e começa a minerar, mesmo que você nunca tenha mexido com criptomoedas. O aplicativo está disponível em 11 idiomas. Prefere o terminal? O mesmo minerador inicia lá com um único comando.

**2. Rápido e com números honestos.** Cada arquitetura de GPU tem as próprias configurações embutidas, e no Pearl o minerador ainda pode ajustá-las finamente na sua placa. A cada mudança, medimos a velocidade de novo nas nossas GPUs e em GPUs alugadas. A [tabela de hashrate](#gpus-e-hashrate) mostra o que o LiteMiner realmente alcançou em cada placa testada: só medições reais, sem estimativas e sem arredondar para cima.

**3. Os recursos que faltavam para você.** Minere a moeda que paga mais agora e troque automaticamente quando outra ficar mais lucrativa. O minerador percebe quando você abre um jogo ou usa a GPU de outra forma e reduz a carga para não atrapalhar. Pausa na bateria, impede a suspensão só durante a mineração, protege a GPU contra superaquecimento, se recupera sozinho de falhas do pool e da rede, e muito mais. Cada um desses recursos é configurado com um só clique.

E algumas coisas com que você nunca vai precisar se preocupar:

- **Um ajuste da GPU que faz o trabalho por você.** Escolha um objetivo e o LiteMiner encontra as configurações para a sua placa:
  - **Lucro (no aplicativo, Lucro máximo): o máximo de dinheiro depois de paga a eletricidade.** O *Boost* não olha o preço da eletricidade, e o *Eco* não olha o preço da moeda. O *Lucro* considera os dois. Parece estranho, mas o *Eco* nem sempre é o modo mais lucrativo: para ganhar mais depois de paga a eletricidade, muitas vezes é preciso abrir mão de um pouco de eficiência, porque o hashrate a mais rende mais do que custa a eletricidade a mais. O LiteMiner mede o hashrate e o consumo da sua própria placa em várias configurações e usa a que mais rende. A cada 6 horas ele verifica os preços de novo e muda para outra configuração se ela agora render mais. Quando minerar custa mais do que rende, a mineração pausa e continua assim que volta a compensar. Você só informa o preço da sua eletricidade. Poucos mineradores têm um modo assim.
  - **Boost (Hashrate máximo): o maior hashrate** que a sua placa pode dar dentro do limite de potência de fábrica.
  - **Eco (Silencioso e econômico): o maior hashrate por watt.** A placa trabalha mais fria e silenciosa.
  - **Em todos os modos,** as configurações mudam em pequenos passos, os resultados são verificados e, ao primeiro sinal de problema, o LiteMiner volta um passo. O limite de potência e a tensão nunca passam dos valores de fábrica, e as suas próprias configurações voltam assim que a mineração pausa ou para. Enquanto você não escolher um modo, as configurações da placa ficam como estão, e o undervolt ou o limite de potência da sua própria ferramenta continuam funcionando. Por enquanto, para GPUs NVIDIA.
- **Três modos de mineração:** *Velocidade máxima*; *Automático*, que roda em velocidade máxima enquanto a GPU está livre e a libera quando você precisa; *Só quando o computador não está em uso*.
- **Um processo por GPU.** Se uma placa falhar ou o driver travar, só essa placa é reiniciada, não o rig inteiro.
- **Uma moeda para cada placa.** Em um PC com placas de vídeo diferentes, o aplicativo de desktop pode minerar duas moedas ao mesmo tempo, cada uma nas placas que ganham mais com ela.
- **O processador também pode minerar:** Monero, QRL, Tari e [outras moedas](#moedas-algoritmos-e-taxa-do-desenvolvedor), junto com as placas de vídeo ou sozinho. No modo *Automático* ele usa menos threads enquanto você usa o PC.
- **Pools que não deixam na mão:** TLS com verificação de certificado, escolha automática do servidor mais próximo, até oito pools reserva, TCP comum onde o TLS é bloqueado, proxies SOCKS5 e DNS sobre HTTPS.
- **Uma API local somente leitura** para painéis e scripts, e logs em JSON quando você precisar.
- **Cada share é verificado na CPU** antes do envio, então um erro de cálculo da GPU nunca vira share rejeitado.

## Início rápido

### Windows

1. [Baixe a versão mais recente](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip) (`LiteMiner-1.0.1-windows-x64-portable.zip`).
2. Descompacte o arquivo em qualquer pasta.
3. Abra o **`LiteMiner-GUI.exe`**. O assistente de configuração guia você no resto.

Ou baixe só o [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-GUI.exe): o mesmo aplicativo de desktop em um único arquivo, que abre sem descompactar.

Prefere o terminal? Coloque sua carteira (e o pool, se usar outro) no início de `start_LiteMiner_pearl.bat` ou `start_LiteMiner_quantus.bat` e execute o arquivo. Esses arquivos iniciam no modo *Boost*, e o Windows pede direitos de administrador; com `OC=off` no início do arquivo, as configurações da placa ficam como estão. Ou inicie o minerador diretamente:

```bat
LiteMiner.exe -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
LiteMiner.exe -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1 --background
```

Ou baixe, descompacte e inicie com um único comando do PowerShell:

```powershell
irm https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip -OutFile LiteMiner.zip; Expand-Archive LiteMiner.zip .; .\LiteMiner-1.0.1-windows-x64\LiteMiner-GUI.exe
```

Requisitos: Windows 10 ou 11 (x64) e um driver de vídeo atualizado. O aplicativo de desktop precisa do Windows 10 versão 1809 ou mais recente; o minerador de terminal (`LiteMiner.exe` e os arquivos `.bat`) roda em qualquer Windows 10 x64.

> [!TIP]
> Ainda não tem carteira? Uma [conta Kryptex](https://www.kryptex.com/register?ref=b629c482) gratuita serve para Pearl, Quantus, Monero e Tari: use o nome de usuário (`krxXXXXXX`) como carteira, e a Kryptex paga em BTC ou USDT, como você preferir.

### Linux

O jeito mais rápido: um comando baixa, descompacta e começa a minerar. Troque `YOUR_WALLET` pela sua carteira (e o pool, se usar outro):

Pearl:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-1.0.1-linux-x64 && ./LiteMiner -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
```

Quantus:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-1.0.1-linux-x64 && ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1
```

A mesma pasta traz o aplicativo de desktop: `./LiteMiner-GUI`.

Pacotes para diferentes distribuições:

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

O pacote `liteminer` contém o minerador de terminal para servidores e rigs; o `liteminer-gui` adiciona o aplicativo de desktop. Para rodar o minerador como serviço, use `sudo systemctl enable --now liteminer@YOUR_USER`; o serviço lê `~/.local/share/liteminer/miner.json`. Mais detalhes: `man liteminer`.

Requisitos: x86-64; glibc 2.28 ou mais recente para o minerador de terminal (Ubuntu 20.04, Debian 10, RHEL 8 ou mais recentes) e 2.34 ou mais recente para o aplicativo de desktop (Ubuntu 22.04, Debian 12, Fedora 35, RHEL 9 ou mais recentes); X11 ou Wayland. A NVIDIA precisa do driver proprietário (o CUDA Toolkit não é necessário); a AMD, de um driver OpenCL como o ROCm. Sistemas mínimos e contêineres também precisam do pacote `ca-certificates` para pools com TLS.

### HiveOS

Para configurar mais rápido, importe a folha PRL ou QTC do README.md no arquivo do HiveOS e selecione sua carteira.

No HiveOS, Pearl é a moeda **PRL** e Quantus é **QUAN**: lá o ticker QTC pertence a outra moeda (QubitCoin).

Crie uma Flight Sheet: **Coin**: sua moeda; **Wallet**: sua carteira; **Pool**: *Configure in miner*; **Miner**: *Custom*. Depois clique em **Setup Miner Config** e preencha:

| Campo | Valor |
|---|---|
| Miner name | `liteminer` (preenchido a partir da URL) |
| Installation URL | `https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1.tar.gz` |
| Hash algorithm | `pearlhash`, `quantus`, `z0`, `qubitcoin`, `parano1d` ou `tenrai` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` ou `%WAL%/%WORKER_NAME%` |
| Pool URL | `stratum+ssl://prl.kryptex.network:8048` (Pearl) ou `stratum+ssl://qtc.kryptex.network:8049` (Quantus) |
| Pass | `x` |
| Extra config arguments | opcional, por exemplo `--devices 0,2` ou `--thermal off` |

Aplique a Flight Sheet ao rig. Todas as GPUs mineram com o seu nome de worker (com `--worker-per-gpu` em Extra config arguments cada uma tem o seu próprio worker `<worker>_gpuN`), o Hive mostra o hashrate de cada GPU e o overclock fica no seu perfil OC do Hive: o LiteMiner não mexe nele, a menos que você adicione `--oc` ou `--fan-target`. Log: `/var/log/miner/custom/liteminer.log`; console: `miner` no shell do Hive. Só a primeira Pool URL é usada; num endereço sem `stratum+ssl://` nem `stratum+tcp://`, o TLS é detectado automaticamente. Extra config arguments pode ter várias linhas.

### Docker e aluguel de GPUs (Vast.ai, Clore.ai, RunPod e outras nuvens de GPU)

O Docker precisa de um host Linux (ou Windows com Docker Desktop e WSL 2) com o driver da NVIDIA e o [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html). O contêiner é compatível apenas com GPUs NVIDIA.

```bash
docker run -d --name liteminer --gpus all --restart unless-stopped -v liteminer-data:/data \
  liteminer/liteminer:1.0.1 -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
docker logs -f liteminer
```

Em vez de opções, o contêiner também aceita as variáveis de ambiente `LITEMINER_ALGORITHM`, `LITEMINER_POOL`, `LITEMINER_WALLET`, `LITEMINER_WORKER`, `LITEMINER_PASSWORD` e `LITEMINER_DEVICES`. Mantenha o volume `/data`: ele guarda os logs e os resultados do ajuste de cada GPU, então um reinício não refaz o ajuste. `docker stop -t 60 liteminer` deixa cada GPU terminar o trabalho atual.

Em uma nuvem de GPU, escolha a imagem `liteminer/liteminer:1.0.1` e defina `LITEMINER_ALGORITHM`, `LITEMINER_POOL` e `LITEMINER_WALLET` nas variáveis de ambiente do template. Ou use qualquer imagem Ubuntu com CUDA (por exemplo, `nvidia/cuda:12.4.1-base-ubuntu22.04`) com este script de inicialização (on-start script):

```bash
apt-get update && apt-get install -y --no-install-recommends ca-certificates curl
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz -C /opt
cd /opt/LiteMiner-1.0.1-linux-x64 && nohup ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w cloud1 > /var/log/liteminer.log 2>&1 &
```

Todas as GPUs da instância vão minerar. Acompanhe o log com `tail -f /var/log/liteminer.log`. Servidores alugados costumam rodar quentes por projeto: se o provedor controla as temperaturas, `--thermal off` deixa isso com ele.

## Downloads e somas de verificação

Todos os arquivos da versão 1.0.1 estão na [página de versões](https://github.com/liteminergpu/liteminer/releases/latest). Para conferir um download com o `SHA256SUMS.txt`, execute `certutil -hashfile ARQUIVO SHA256` no Windows ou `sha256sum -c --ignore-missing SHA256SUMS.txt` no Linux.

| Plataforma | Arquivo | Tamanho | SHA-256 | Verificação |
|---|---|---:|---|---|
| Windows x64 (portátil) | [`LiteMiner-1.0.1-windows-x64-portable.zip`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip) | 137.8 MB | <sub>`51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f) |
| Windows x64 (só o aplicativo de desktop) | [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-GUI.exe) | 152.9 MB | <sub>`08e13b9411a4f7176e2d3798488618c0cf6590dfdd724eac0b5c833b7b31b76c`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/08e13b9411a4f7176e2d3798488618c0cf6590dfdd724eac0b5c833b7b31b76c) |
| Linux x64 | [`LiteMiner-1.0.1-linux-x64-portable.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz) | 133.6 MB | <sub>`5a5e1d974837d97f4a2a8904c2c54ac28622c2f941f73da5afc78e5bf9532f1c`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5a5e1d974837d97f4a2a8904c2c54ac28622c2f941f73da5afc78e5bf9532f1c) |
| HiveOS | [`liteminer-1.0.1.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1.tar.gz) | 41.6 MB | <sub>`183766b5482c8e4fcb7a4dea521beac703a6780691fe2ceaca8528c21a0977fe`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/183766b5482c8e4fcb7a4dea521beac703a6780691fe2ceaca8528c21a0977fe) |
| Docker (contexto de build) | [`LiteMiner-1.0.1-docker.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-docker.tar.gz) | 41.6 MB | <sub>`6508b79d13b743d5b9cc7554b4f88b661dc707e6db3716c0656e00792248e8f7`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/6508b79d13b743d5b9cc7554b4f88b661dc707e6db3716c0656e00792248e8f7) |
| Debian / Ubuntu (minerador de terminal) | [`liteminer_1.0.1_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer_1.0.1_amd64.deb) | 41.7 MB | <sub>`9f77905d856a70c3194ff069410c5b0273c582ca6b9b7d91bafc2216be77654f`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/9f77905d856a70c3194ff069410c5b0273c582ca6b9b7d91bafc2216be77654f) |
| Debian / Ubuntu (aplicativo de desktop) | [`liteminer-gui_1.0.1_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-gui_1.0.1_amd64.deb) | 50.5 MB | <sub>`5fe506a3491ba01dc5926d66e8d7455ea5f7767c2396d0c3a4d1fab726a62487`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5fe506a3491ba01dc5926d66e8d7455ea5f7767c2396d0c3a4d1fab726a62487) |
| Fedora / RHEL / openSUSE (minerador de terminal) | [`liteminer-1.0.1-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1-1.x86_64.rpm) | 34.8 MB | <sub>`5608e64c48a61bc4a480b51eaebe516e3bb2e1f76d933fe1ee97c53b13f16ef4`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5608e64c48a61bc4a480b51eaebe516e3bb2e1f76d933fe1ee97c53b13f16ef4) |
| Fedora / RHEL / openSUSE (aplicativo de desktop) | [`liteminer-gui-1.0.1-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-gui-1.0.1-1.x86_64.rpm) | 34.2 MB | <sub>`6b210e7279f8115c3db4d17d23868671545c23a6de4b3bb328d0735299b8adb4`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/6b210e7279f8115c3db4d17d23868671545c23a6de4b3bb328d0735299b8adb4) |
| Flatpak (qualquer distribuição) | [`LiteMiner-1.0.1.flatpak`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1.flatpak) | 69.4 MB | <sub>`478b5eb5f711ffe644902546b6ff872d26d5aa6fe90802e41e0059aa6cbdc6c1`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/478b5eb5f711ffe644902546b6ff872d26d5aa6fe90802e41e0059aa6cbdc6c1) |

> [!IMPORTANT]
> Os antivírus marcam quase todo minerador como "programa potencialmente indesejado" ou "minerador de criptomoedas". Isso é uma categoria, não uma ameaça específica, e por isso os relatórios do VirusTotal estão abertamente nos links acima. Baixe o LiteMiner apenas desta página e confira a soma de verificação. Se o Windows Defender remover o arquivo, adicione a pasta do LiteMiner às exclusões dele. O Controle Inteligente de Aplicativos (Smart App Control) do Windows 11, quando ativado, bloqueia programas sem assinatura do editor, incluindo o LiteMiner, e não oferece o botão "Executar assim mesmo"; nesse caso o LiteMiner só funciona com o recurso desativado (Segurança do Windows → Controle de aplicativos e do navegador).

## Moedas, algoritmos e taxa do desenvolvedor

| Moeda | Algoritmo | NVIDIA (CUDA) | AMD / Intel (OpenCL) | Devfee |
|---|---|---|---|---:|
| [Pearl (PRL)](https://pool.kryptex.com/prl) | Pearl (MatMul PoW: int8, FP8), `-a pearl` | Pascal (GTX 10) ou mais recente<br><sub>PRL após o hard fork: TITAN V, RTX 20 ou mais recente</sub> | sim | 2% |
| [Quantus (QTC)](https://pool.kryptex.com/qtc) | QPoW (Poseidon2), `-a quantus` | Maxwell (GTX 900) ou mais recente | sim | 2% |
| [z0 (Z0)](https://miners.science/coin/z0) | QPoW (Poseidon2), `-a z0` | Maxwell (GTX 900) ou mais recente | sim | 2%&nbsp;(QTC) |
| [Qubitcoin (qhash)](https://qtc.luckypool.io/) | qhash (SHA-256 + circuit), `-a qubitcoin` | Maxwell (GTX 900) ou mais recente | sim | 2% |
| [Parano1d (NOID)](https://noid.luckypool.io/) | Poseidon2b, `-a parano1d` | Ampere (RTX 30) ou mais recente, driver 610+ | não | 2% |
| [Tenrai (TRAI)](https://trai.suprnova.cc/) | TenQ, `-a tenrai` | Maxwell (GTX 900) ou mais recente | sim | 2% |

**No processador**, junto com as placas de vídeo ou sozinho: uma chave do aplicativo de desktop em Configurações, Mineração. No terminal, `--cpu` com `--cpu-coin` soma o processador a uma moeda das placas de vídeo, e `-a` com o nome da tabela minera só no processador.

| Moeda | No terminal | Pools integrados | Devfee |
|---|---|---|---:|
| Monero (XMR) | `monero` | Kryptex: `stratum+ssl://xmr.kryptex.network:8029` <sub>TLS</sub><br>HeroMiners: `stratum+ssl://de.monero.herominers.com:1111` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| QRL | `qrl` | HeroMiners: `stratum+ssl://de.qrl.herominers.com:1166` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Tari (XTM) | `tari-rx` | Kryptex: `stratum+ssl://xtm-rx.kryptex.network:8038` <sub>TLS</sub><br>LuckyPool: `stratum+ssl://eu.lproute.com:9118` <sub>TLS, certificado fixado</sub> | 2%&nbsp;(XTM) |
| Epic Cash (EPIC) | `epic` | EpicPool: `stratum+ssl://eu1.epicpool.io:3334` <sub>TLS</sub><br>IniAku: `stratum+ssl://eu.epic.iniaku.my.id:3334` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Zephyr (ZEPH) | `zephyr` | HeroMiners: `stratum+ssl://de.zephyr.herominers.com:1123` <sub>TLS</sub><br>2Miners: `stratum+ssl://zeph.2miners.com:12222` <sub>TLS</sub><br>MiningOcean: `stratum+ssl://de-zephyr.miningocean.org:5442` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Salvium (SAL) | `salvium` | MiningOcean: `stratum+ssl://de-salvium.miningocean.org:8442` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| XDAG | `xdag` | XDAG Miner: `stratum+ssl://equal.xdagminer.com:13003` <sub>TLS, certificado fixado</sub> | 2%&nbsp;(XMR) |
| Etica (ETI) | `etica` | XdagReef: `stratum+tcp://mine.xdagreef.org:3101` <sub>só TCP</sub> | 2%&nbsp;(XMR) |

O aplicativo de desktop pode escolher sozinho a mais lucrativa dessas moedas; ele nunca escolhe XDAG nem Etica, porque quase não são negociadas. Entre parênteses está a moeda em que a taxa é minerada. A biblioteca para o processador é RandomX (BSD-3-Clause, © tevador, The Monero Project); ela está dentro do programa e só é gravada no disco quando você liga a mineração no processador. Se o antivírus remover esse arquivo, só o processador para; as placas de vídeo continuam minerando.

Adicionamos uma moeda quando você pede ou quando ela passa a valer a pena. Quando não há nada novo que valha a pena, não enchemos a lista: deixamos os algoritmos existentes mais rápidos na sua GPU.

## Pools compatíveis

O LiteMiner funciona com qualquer pool compatível com o protocolo Stratum da moeda, via TLS (`stratum+ssl://`, com verificação do certificado) ou TCP comum (`stratum+tcp://`). Os pools abaixo vêm integrados ao aplicativo: ele escolhe o servidor com menor latência, mantém outra região como reserva automática e confere se o seu login tem o formato certo para aquele pool.

| Pool | PRL | QTC | Z0 | qhash | NOID | TRAI | Login | Servidores |
|---|---|---|---|---|---|---|---|---:|
| **[Kryptex](https://pool.kryptex.com/prl)**<br><sub>[cadastrar](https://www.kryptex.com/register?ref=b629c482)</sub> | `stratum+ssl://prl.kryptex.network:8048`<br><sub>TLS, TCP 7048</sub> | `stratum+ssl://qtc.kryptex.network:8049`<br><sub>TLS, TCP 7049</sub> | - | - | - | - | conta Kryptex ou carteira | 8 |
| **[PearlFortune](https://pearlfortune.org/)** | `stratum+ssl://global.pearlfortune.org:443`<br><sub>TLS, certificado fixado</sub> | - | - | - | - | - | endereço da carteira | 1 |
| **[LuckyPool](https://pearl.luckypool.io/)** | `stratum+ssl://pearl-eu1.luckypool.io:3360`<br><sub>TLS, certificado fixado</sub> | `stratum+ssl://eu.lproute.com:5660`<br><sub>TLS, certificado fixado</sub> | - | `stratum+ssl://qtc-eu.lproute.com:8610`<br><sub>TLS, certificado fixado</sub> | `stratum+ssl://eu.lproute.com:3338`<br><sub>TLS, certificado fixado</sub> | - | endereço da carteira | 19 |
| **[F2Pool](https://www.f2pool.com/coin/pearl)**<br><sub>[cadastrar](https://www.f2pool.com/user/signup)</sub> | `stratum+tcp://pearl.f2pool.com:5500`<br><sub>só TCP</sub> | `stratum+tcp://qtc.f2pool.com:4500`<br><sub>só TCP</sub> | - | - | - | - | nome da conta no pool | 1 |
| **[HeroMiners](https://pearl.herominers.com/)** | `stratum+ssl://de.pearl.herominers.com:1200`<br><sub>TLS</sub> | `stratum+ssl://de.quantus.herominers.com:1155`<br><sub>TLS</sub> | - | `stratum+ssl://de.qubitcoin.herominers.com:1195`<br><sub>TLS</sub> | `stratum+ssl://de.parano1d.herominers.com:1115`<br><sub>TLS</sub> | - | endereço da carteira | 15 |
| **[2Miners](https://2miners.com/prl-mining-pool)** | `stratum+ssl://prl.2miners.com:11818`<br><sub>TLS, TCP 1818</sub> | `stratum+ssl://qtc.2miners.com:13636`<br><sub>TLS, TCP 3636</sub> | - | - | - | - | endereço da carteira | 3 |
| **[miners.science](https://miners.science/coin/z0)** | - | - | `stratum+ssl://stratum.miners.science:8845`<br><sub>TLS</sub> | - | - | - | endereço da carteira | 5 |
| **[InnovPool](https://z0.innovpool.com/)**<br><sub>[cadastrar](https://z0.innovpool.com/)</sub> | - | - | `stratum+ssl://global.innovpool.com:24143`<br><sub>TLS, TCP 24133</sub> | - | - | `stratum+tcp://global.innovpool.com:24233`<br><sub>só TCP</sub> | endereço da carteira | 12 |
| **[Suprnova](https://noid.suprnova.cc/)** | - | - | - | - | `stratum+ssl://noid.suprnova.cc:3341`<br><sub>TLS, TCP 3337</sub> | `stratum+ssl://trai.suprnova.cc:8686`<br><sub>TLS, TCP 8684</sub> | endereço da carteira | 1 |

O minerador de terminal oferece o mesmo no arquivo de configuração (`LiteMiner --init` cria um exemplo):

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

`backup_pools` aceita até oito pools; o minerador volta sozinho ao pool principal assim que ele funcionar de novo. `tcp_fallback` usa a porta sem criptografia só quando o TLS não consegue conectar de jeito nenhum. `proxy` passa a conexão com o pool por SOCKS5 (usuário e senha ficam em `LITEMINER_PROXY_USERNAME` e `LITEMINER_PROXY_PASSWORD`), e `doh_url` resolve o endereço do pool via DNS sobre HTTPS.

## Opções da CLI

**No aplicativo de desktop, tudo isso se configura com caixas de seleção, então você pode pular esta seção.** Para o terminal, aqui estão todas as opções do minerador, tiradas do próprio programa desta versão:

| Opção | Descrição |
|---|---|
| `-V`, `--version` | mostrar a versão e a compilação e sair |
| `-a`, `--algorithm` `ALGORITHM` | `pearl` (padrão), `quantus` / `qpow` / `qtc`, `z0`, `qubitcoin`, `parano1d`, `tenrai`; no processador: `randomx` (Monero), `qrl`, `tari-rx`, `epic`, `zephyr`, `salvium`, `xdag`, `etica` |
| `--config` `CONFIG` | arquivo de configuração JSON (padrão: `miner.json` para Pearl, `quantus.json` para Quantus e, para as demais, o nome da moeda, como `z0.json` ou `monero.json`) |
| `-o`, `--pool` `POOL` | endereço do pool com a porta: `stratum+ssl://host:port` ou `stratum+tcp://host:port` |
| `-u`, `--wallet` `WALLET` | endereço da carteira ou conta do pool |
| `-w`, `--worker` `WORKER` | nome do worker (padrão: `rig1`) |
| `-p`, `--password` `PASSWORD` | senha do pool (padrão: `x`) |
| `--devices` `DEVICES` | `all` (padrão: GPUs com CUDA ou Metal e GPUs não NVIDIA com OpenCL) ou números separados por vírgula / `opencl:N`; cada GPU roda em um processo isolado próprio |
| `--list-devices` | listar as GPUs e as moedas que cada uma pode minerar e sair (com `--log-format json`, em JSON) |
| `-B`, `--benchmark` | benchmark: no seu pool e na sua carteira, se estiverem configurados; caso contrário, online, com passagem automática para o modo offline |
| `--benchmark-seconds` `BENCHMARK_SECONDS` | duração do benchmark após a preparação das GPUs (padrão: 900 segundos; `0`: até ser interrompido) |
| `--worker-per-gpu` | com várias GPUs: um worker separado no pool para cada uma, chamado <worker>_gpuN; por padrão todas mineram com um só nome |
| `--stop-file` `PATH` | parar de forma limpa (cada GPU termina o trabalho atual) assim que este arquivo existir |
| `--no-autotune` | usar as configurações de cálculo do arquivo de configuração, sem ajuste automático; a adaptação à carga e à VRAM continua ativa |
| `--autotune` | Pearl em velocidade máxima: ao iniciar, medir e escolher as configurações de cálculo (até 4 min sem minerar) em vez das embutidas para a arquitetura; o resultado fica salvo para as próximas vezes |
| `--background` | modo automático: velocidade máxima enquanto a GPU está livre; dá lugar a jogos e outros programas que usam a GPU e pausa enquanto eles precisam da placa inteira |
| `--idle-only` | velocidade máxima só enquanto ninguém usa o computador (sem teclado nem mouse por `--idle-seconds`); no resto do tempo fica em pausa, com a conexão ao pool mantida; no Windows também dá lugar a outros programas que usam a GPU, como o modo automático |
| `--idle-seconds` `IDLE_SECONDS` | segundos sem teclado nem mouse antes de começar a minerar (10..86400, padrão: 120); ativa `--idle-only`, exceto com `--cpu-mode idle` |
| `--no-load-pause` | não pausar quando outros programas carregam muito a GPU, mas continuar minerando no nível mais baixo; ativa `--background` se `--idle-only` não for informado |
| `--cpu` | minerar também Monero ou outra moeda no processador, junto com as placas de vídeo, com pool e carteira próprios (`--cpu-pool`, `--cpu-wallet`); para minerar só no processador, use `--algorithm randomx` |
| `--cpu-coin` `COIN` | moeda para `--cpu`: `monero` (padrão), `qrl`, `tari-rx`, `epic`, `zephyr`, `salvium`, `xdag`, `etica` |
| `--cpu-pool` `POOL` | pool dessa moeda para `--cpu` (`stratum+ssl://host:port`) |
| `--cpu-wallet` `WALLET` | endereço dessa moeda ou conta do pool para `--cpu` |
| `--cpu-mode` `{auto,full,idle}` | `auto` (padrão): menos threads enquanto você usa o computador ou os programas precisam do processador, e ainda menos junto de um jogo em tela cheia; `full`: sempre todas as threads; `idle`: só enquanto ninguém usa o computador |
| `--cpu-threads` `N` | número máximo de threads de mineração no processador (padrão: conforme os caches, medido uma vez) |
| `--mine-on-battery` | continuar minerando na bateria (por padrão pausa até voltar à tomada: na bateria o hashrate costuma ser bem menor) |
| `--allow-sleep` | permitir que o computador entre em suspensão por inatividade durante a mineração (por padrão ele não suspende enquanto uma GPU minera; a tela ainda pode desligar) |
| `--oc` `{off,eco,profit,boost}` | frequências e limite de potência das GPUs: off (padrão) não os altera; eco busca o melhor hashrate por watt (menor tensão do núcleo, limite de potência e as frequências de que a moeda não precisa); profit mede configurações a partir do clock de trabalho para baixo e usa a que mais rende descontada a eletricidade (--power-price; verificação a cada 6 horas pelos preços das últimas 6 horas, troca só com 3% a mais; pausa enquanto todas as configurações dão prejuízo); boost busca o maior hashrate (mais frequência do núcleo enquanto compensar e os resultados estiverem corretos). O limite de potência e a tensão nunca passam dos valores de fábrica. Por enquanto só NVIDIA; requer direitos de administrador (o Windows pergunta uma vez por sessão) ou root. As configurações originais voltam na pausa, na redução de velocidade e na saída |
| `--oc-replace` | com --oc eco, profit ou boost: começar das configurações de fábrica nas GPUs cujas frequências ou limite de potência foram alterados por outro programa (MSI Afterburner, OC do HiveOS) ou pelo usuário; sem isso, o ponto de partida são essas configurações. Em qualquer caso, elas voltam quando a mineração para |
| `--oc-search-while-drawing` | com --oc: buscar as configurações mesmo enquanto outro programa desenha na GPU (um monitor, uma área de trabalho remota); por padrão a busca espera isso terminar, pois o desenho distorce as medições |
| `--power-price` `PRICE` | com --oc profit: o preço da eletricidade por kWh (em --power-currency); sem ele, o modo profit usa a configuração com mais hashrate por watt, como o eco |
| `--power-currency` `CODE` | a moeda de --power-price (padrão USD; as outras por taxas de câmbio diárias públicas) |
| `--fan-target` `C` | manter cada GPU perto desta temperatura enquanto minera (50..85 C) ajustando a velocidade da ventoinha: mais quente - mais rápida na hora, mais fria - mais lenta depois de um tempo, sem mudança perto do alvo. Desligado por padrão (o driver ou outro programa controla as ventoinhas). Por enquanto só NVIDIA; direitos de administrador (o Windows pergunta uma vez por sessão) ou root. As ventoinhas voltam ao controle anterior quando a GPU para de minerar; um programa que controla as ventoinhas por conta própria (MSI Afterburner) o desliga |
| `--fan-min` `PERCENT` | com --fan-target: a velocidade mínima da ventoinha em porcentagem (padrão 0: a mínima que o driver permite) |
| `--oc-reset` | esquecer as configurações que o --oc encontrou e seus registros de falhas em todas as GPUs, depois de mostrá-los e perguntar; a próxima execução do --oc busca de novo. As configurações da GPU em si não mudam. Pare a mineração antes; no Linux execute como root, como o --oc |
| `--api-port` `API_PORT` | porta da API JSON local somente leitura (4280 por padrão, automática se estiver ocupada) |
| `--api-endpoint-file` `PATH` | gravar neste arquivo a porta usada pela API local e o ID da sessão |
| `--api-bind` `API_BIND` | endereço de escuta da API: apenas `127.0.0.1` (padrão), `::1` ou `localhost` |
| `--no-api` | desativar a API JSON local (o aplicativo de desktop precisa dela) |
| `--thermal` `{auto,custom,off}` | proteção térmica: `auto` (padrão: o chip reduz acima de 85 °C, pausa em 90 °C e retoma abaixo de 80 °C em qualquer GPU; a memória segue o limite do driver quando ele informa a temperatura dela), `custom` (`--thermal-soft/hard/resume`; ativado sozinho quando eles são informados) ou `off` |
| `--thermal-gpu` `LABEL=SOFT:HARD:RESUME` | limites próprios do chip para uma GPU, por exemplo `gpu1=80:88:75` (repita para cada GPU; não junto com `--thermal off`) |
| `--thermal-soft` `THERMAL_SOFT` | temperatura própria do chip (°C) acima da qual a velocidade é reduzida |
| `--thermal-hard` `THERMAL_HARD` | temperatura própria do chip (°C) em que a mineração pausa |
| `--thermal-resume` `THERMAL_RESUME` | temperatura do chip (°C) abaixo da qual a mineração é retomada |
| `--thermal-memory-soft` `THERMAL_MEMORY_SOFT` | temperatura própria da memória (°C) acima da qual a velocidade é reduzida |
| `--thermal-memory-hard` `THERMAL_MEMORY_HARD` | temperatura própria da memória (°C) em que a mineração pausa |
| `--thermal-memory-resume` `THERMAL_MEMORY_RESUME` | temperatura da memória (°C) abaixo da qual a mineração é retomada |
| `-v`, `--verbose` | mostrar mais informações de diagnóstico |
| `--no-color` | saída do console sem cores |
| `--log-file` `LOG_FILE` | logs/liteminer.log - arquivo de log (por padrão no diretório de execução do usuário; rotação a cada 10 MB, mantém 3 arquivos) |
| `--no-log-file` | não gravar arquivo de log |
| `--log-format` `{text,json}` | saída do console: `text` (padrão) ou um registro JSON por linha (para scripts) |
| `--no-update-check` | não procurar novas versões (por padrão a página pública de versões é lida a cada 3-4 horas; só o nome e a versão do programa são enviados) |
| `--no-anonymous-telemetry` | não enviar dados de uso anônimos (por padrão, cerca de uma vez por dia: hashrate, modelo da placa de vídeo, frequências, consumo, temperaturas e códigos de erro com um ID aleatório; nunca a carteira, o pool ou o nome do worker ou do computador) |
| `--gui` | abrir o aplicativo de desktop (no Windows também `LiteMiner-GUI.exe`) |
| `--init` | criar as configurações de exemplo de todas as moedas (`miner.example.json`, `quantus.example.json` e outras) na pasta atual |
| `--runtime-info` | mostrar a pasta com os arquivos descompactados do programa |
| `--verify-package` | verificar todos os arquivos do programa pelas somas de verificação embutidas |

Exemplos comuns:

```bash
LiteMiner --list-devices                                # quais GPUs o LiteMiner vê e quais moedas cada uma pode minerar
LiteMiner -a quantus ... --devices 0,2                  # minerar só nas GPUs 0 e 2
LiteMiner -a pearl ... --background                     # modo automático: dar lugar a jogos e outros programas de GPU
LiteMiner -a pearl ... --idle-only --idle-seconds 300   # minerar só após 5 minutos sem teclado nem mouse
LiteMiner -a quantus ... --thermal-gpu gpu1=78:86:72    # limites de temperatura próprios para uma placa
LiteMiner -B -a pearl --benchmark-seconds 300           # benchmark de 5 minutos, sem carteira
LiteMiner -a pearl ... --oc eco                         # o maior hashrate por watt; precisa de direitos de administrador

# Monero no processador junto com as GPUs
LiteMiner -a pearl ... --cpu --cpu-coin monero --cpu-pool stratum+ssl://xmr.kryptex.network:8029 --cpu-wallet YOUR_XMR_WALLET

# Monero só no processador
LiteMiner -a monero -o stratum+ssl://xmr.kryptex.network:8029 -u YOUR_XMR_WALLET -w rig1
```

## Estatísticas e logs

**Console.** A cada 30 segundos o minerador mostra uma tabela com velocidade, temperatura, ventoinha, potência, eficiência, shares aceitos e rejeitados e o estado de cada GPU; entre as tabelas, uma linha por evento (novo trabalho, share, reconexão, proteção térmica). Com `--log-format json`, o console passa a mostrar um registro JSON por linha, pronto para o `jq` ou um coletor de logs.

**Arquivo de log.** `logs/liteminer.log`, no diretório de dados de execução do usuário. Ele é rotacionado aos 10 MB, e três arquivos são mantidos. `--log-file` muda o local e `--no-log-file` desativa o arquivo.
Ao executar várias instâncias na mesma pasta, cada uma usa seu próprio log padrão (`liteminer.log`, `liteminer-2.log` e assim por diante).

**API local.** Uma pequena API JSON somente leitura em `127.0.0.1:4280`. O aplicativo de desktop usa essa API, e seus scripts e painéis também podem usar:

| Endpoint | Retorna |
|---|---|
| `GET /api/v1/summary` | totais do rig: versão, algoritmo, tempo ativo, estado, velocidade total e sua unidade, shares (aceitos, rejeitados, pendentes), temperatura máxima, potência, energia, pools |
| `GET /api/v1/devices` | o mesmo para cada GPU: nome, estado, velocidade, shares, temperatura, ventoinha, potência, pool |
| `GET /api/v1/health` | `ok`, `starting`, `degraded` ou `down` (HTTP 503 com `down`), para scripts de monitoramento |
| `GET /api/v1/history` | a última hora de cada GPU em passos de 5 segundos: velocidade, temperatura, potência |

```bash
curl -s http://127.0.0.1:4280/api/v1/summary
```

```json
{"api_version":1,"product":"LiteMiner","version":"1.0.1","algorithm":"quantus","uptime_seconds":180.4,
 "health":"ok","devices":1,"device_states":{"mining":1},"rate":518.6,"unit":"MH/s","rate_window_seconds":60,
 "shares":{"accepted":2,"rejected":0,"submitted":2,"lost_unacknowledged":0,"discarded_stale":0,"verification_rejected":0,"pending":0},
 "max_temperature_c":64,"power_w":196.0,"pools":["qtc.kryptex.network:8049"]}
```

Se a porta padrão da CLI estiver ocupada, o programa escolhe uma porta livre e registra a URL efetiva. Use `--api-port` para fixar a porta.

A API escuta só na interface de loopback (`--api-bind` aceita `127.0.0.1`, `::1` ou `localhost`), confere o cabeçalho `Host` para barrar DNS rebinding e nunca retorna carteira, senha ou qualquer valor da configuração. **Ela não tem endpoints de controle, de propósito:** nada na rede consegue parar, reconfigurar ou redirecionar o seu minerador. Para parar o minerador por script, use `--stop-file CAMINHO` (assim que o arquivo existir, cada GPU termina o trabalho atual e o minerador fecha) ou envie Ctrl+C / SIGINT.

O **HiveOS** recebe o hashrate de cada GPU (associado pelo barramento PCI) pelas estatísticas padrão de minerador personalizado; temperaturas e ventoinhas vêm do próprio Hive.

**Telemetria anônima.** Cerca de uma vez por dia, e também após uma falha do driver ou quando o `--oc` encontra ajustes, o LiteMiner envia um pequeno relatório (até 32 KB): modelos das placas de vídeo, hashrates, frequências, consumo, temperaturas, por quanto tempo cada placa minerou, ficou em pausa ou dividiu a GPU com outros programas, versões do driver e do sistema, o modelo do processador (se ele minerar), se o PC é usado pela Área de Trabalho Remota ou na bateria, códigos de erro e um ID aleatório que muda a cada 30 dias. Ele nunca contém carteira, pool, nome do worker ou do computador, caminhos de arquivos nem números de série. O servidor não guarda endereços IP: apenas conta as solicitações com um hash que é apagado no fim do mês. O último relatório fica em `anonymous-telemetry-last.json` (`%LOCALAPPDATA%\LiteMiner`, Linux: `~/.cache/LiteMiner`) e pode ser lido. Para desativar a telemetria, use `--no-anonymous-telemetry` ou a opção do aplicativo em Configurações, Avançado. Se um pool usa proxy ou DoH, nada é enviado.

## GPUs e hashrate

Resultados reais do LiteMiner 1.0.1 e de builds recentes em 70 modelos de GPU. Um `?` significa que ainda não medimos essa combinação, não que ela não funcione.

#### GeForce e TITAN

| GPU | PRL agora, TH/s | PRL após o hard fork, TH/s | QTC / z0, MH/s | Qubitcoin, GH/s | Parano1d, MH/s | Tenrai, MH/s | Último teste |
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

#### Placas de mineração (CMP, P104)

| GPU | PRL agora, TH/s | QTC / z0, MH/s | Último teste |
|---|---:|---:|---|
| CMP 90HX | 65.4 | 345.5 | 2026-12 |
| CMP 70HX | 55.2 | 211.8 | 2026-11 |
| CMP 50HX | 43.9 | 371.5 | 2026-11 |
| CMP 40HX | 55.2 | 250.8 | 2026-11 |
| CMP 30HX | 1.16 | 159.0 | 2026-11 |
| P104-100 | 6.17 | 50.2 | 2026-11 |

#### Estações de trabalho e data centers

| GPU | PRL agora, TH/s | QTC / z0, MH/s | Último teste |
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

| GPU | PRL agora, TH/s | PRL após o hard fork, TH/s | QTC / z0, MH/s | Qubitcoin, GH/s | Tenrai, MH/s | Último teste |
|---|---:|---:|---:|---:|---:|---|
| RX 9070 XT | 137.7 | 71.5 | 304.3 | 2.90 | 3.88 | 2026-12 |
| RX 9060 XT | 70.7 | ? | 160.3 | ? | ? | 2026-11 |
| RX 7900 XT | 48.0 | ? | 334.3 | ? | ? | 2026-11 |
| RX 7900 XTX | 59.6 | 19.3 | 396.4 | 3.54 | 4.91 | 2026-12 |
| RX 7800 XT | 31.8 | ? | 235.2 | ? | ? | 2026-11 |

Sua placa não aparece ou está mais lenta que aqui? Rode `LiteMiner -B` (15 minutos por padrão) e mande o resultado para [lmsupp@proton.me](mailto:lmsupp@proton.me).

## Onde o LiteMiner guarda os arquivos

| O quê | Windows | Linux |
|---|---|---|
| Configurações do aplicativo de desktop | `%LOCALAPPDATA%\LiteMiner\data` | `~/.local/share/liteminer` |
| Configuração do minerador de terminal | `miner.json`, `quantus.json` e `<coin>.json` na pasta atual | o mesmo; nos pacotes, `~/.local/share/liteminer` |
| Logs | `%LOCALAPPDATA%\LiteMiner\runtime\logs\liteminer.log` | `~/.cache/LiteMiner/runtime/logs/liteminer.log` |

O programa é portátil: cada EXE traz tudo de que precisa e confere os próprios arquivos a cada início. Uma versão nova descompactada em outra pasta mantém suas configurações, e as versões antigas descompactadas são removidas automaticamente.

## Solução de problemas

<details>
<summary><b>"No GPU found that LiteMiner can use" (nenhuma GPU utilizável encontrada)</b></summary>

Instale o driver mais recente da [NVIDIA](https://www.nvidia.com/Download/index.aspx) ou da [AMD](https://www.amd.com/en/support). Na NVIDIA, o Pearl precisa de Pascal (GTX 10) ou mais recente (após o hard fork: TITAN V, RTX 20 ou mais recente) e o Quantus, de Maxwell (GTX 900) ou mais recente. `LiteMiner --list-devices` mostra quais GPUs o minerador vê e quais moedas cada uma pode minerar.
</details>

<details>
<summary><b>O antivírus apagou o LiteMiner</b></summary>

A maioria dos antivírus marca mineradores pela categoria, não por uma ameaça específica. Confira o arquivo com o `SHA256SUMS.txt` e o relatório do VirusTotal em [Downloads e somas de verificação](#downloads-e-somas-de-verificação) e depois adicione a pasta do LiteMiner às exclusões. O LiteMiner tenta descompactar seus arquivos de programa na pasta `.liteminer-runtime-v2`, primeiro dentro de `%TEMP%`, depois ao lado do EXE e por último dentro de `%LOCALAPPDATA%`. Se mesmo assim ele não iniciar, a mensagem de erro mostra as pastas que ele tentou usar: adicione-as também às exclusões ou libere-as no AppLocker.
</details>

<details>
<summary><b>"Already mining in another LiteMiner" (código de saída 8)</b></summary>

Só uma cópia do LiteMiner pode usar uma GPU por vez. Feche a outra cópia (ou o aplicativo de desktop, que roda o próprio minerador) ou dê a cada cópia as suas próprias GPUs com `--devices`.
</details>

<details>
<summary><b>O LiteMiner está minerando, mas o pool não mostra nada</b></summary>

Os pools mostram um worker novo de 15 a 20 minutos depois do primeiro share aceito, e uma placa lenta pode ficar 30 minutos ou mais sem nenhum. Abra a página exata da carteira ou da conta que você informou. Alguns pools aceitam qualquer texto como login, então um erro de digitação na carteira não para a mineração; se o endereço não parecer ser dessa moeda, o log avisa. Se não houver conexão nenhuma, confira a porta: `stratum+ssl://` é para a criptografada, `stratum+tcp://` para a não criptografada, e sem nenhum dos dois o LiteMiner descobre sozinho.
</details>

<details>
<summary><b>Erros de TLS em um Linux mínimo ou em um contêiner</b></summary>

Instale o `ca-certificates`: o LiteMiner verifica os certificados dos pools pelo repositório do sistema e não minera por uma conexão não verificada.
</details>

<details>
<summary><b>A mineração não começa no HiveOS</b></summary>

Abra o console com `miner` ou leia `/var/log/miner/custom/liteminer.log`; os argumentos gerados a partir da Flight Sheet ficam em `/hive/miners/custom/liteminer/liteminer.args`. Causas comuns: a Pool URL é de outra moeda (o LiteMiner pega a moeda do endereço de um pool conhecido); o pool recusa o login (confira a carteira ou o login `krx...`; um login de e-mail precisa de `%WAL%/%WORKER_NAME%`); falta memória no rig (cada GPU precisa de cerca de 200 MB); uma cópia danificada após um download com falha (`/hive/miners/custom/custom-get <Installation URL> -f`); uma imagem antiga do HiveOS (`hive-replace -s -y`). O pool mostra suas estatísticas 15-20 minutos após o início; o painel do Hive e o console `miner` mostram o hashrate antes. "Its mining kernel failed the startup check": redefina o perfil de overclock (um ajustado para outro algoritmo muitas vezes calcula errado aqui). Uma placa lenta pode levar 30 minutos ou mais para achar um share (Pearl numa GTX 10 / P104-100): não deixe o reinício do watchdog "sem shares" mais curto que isso. Uma placa quente desacelera a partir de 85 C e pausa a 90 C, então o painel mostra menos ou 0: deixe o autofan do Hive resfriá-la, ou adicione `--thermal off` em Extra config se o controle de ventoinhas e a temperatura crítica do Hive já protegem o rig.
</details>

<details>
<summary><b>Como atualizar?</b></summary>

Primeiro feche a cópia em execução: clique com o botão direito no ícone do LiteMiner ao lado do relógio e escolha *Sair*, ou pressione Ctrl+C no terminal. Depois baixe a nova versão e inicie-a. O aplicativo guarda as configurações na sua pasta de usuário, então não é preciso digitar nada de novo. Se você minera com um script de início, copie a carteira e as outras configurações do arquivo `start_LiteMiner_*` antigo para o novo antes de substituí-lo. Pacotes Linux: instale o pacote novo por cima do antigo.
</details>

<details>
<summary><b>Os jogos travam durante a mineração</b></summary>

Escolha o modo *Automático* no aplicativo (`--background` no terminal): ele libera a GPU para os jogos e pausa enquanto eles precisam da placa inteira. O modo *Só quando o computador não está em uso* (`--idle-only`) minera apenas enquanto você está longe. Em placas AMD no Linux o modo *Automático* ainda não funciona: use `--idle-only` nelas.
</details>

## Suporte

Dúvidas, relatos de erros e resultados de benchmark: [lmsupp@proton.me](mailto:lmsupp@proton.me).

Ou fale com a gente: Telegram [@liteminergpu](https://t.me/liteminergpu) · Discord [liteminer.support](https://discord.com/users/1572214196995624980)

Antes de escrever, rode `LiteMiner --list-devices` e anexe a saída junto com o `logs/liteminer.log`.

## Licença

O LiteMiner é gratuito para baixar e usar, com a taxa do desenvolvedor de 2% indicada acima. O código-fonte não é publicado.

A mineração consome eletricidade: fique de olho nas temperaturas, na conta de luz e nas leis do seu país. O LiteMiner é fornecido como está, sem nenhuma garantia. São totalmente proibidas a descompilação, a modificação e quaisquer ações semelhantes com o programa, exceto nas bibliotecas de terceiros que ele inclui. É proibido redistribuir o LiteMiner como parte de programas que possam prejudicar o computador (“vírus”), bem como em quaisquer outros casos que violem as leis do seu país. É proibido usar o LiteMiner em computadores cujos donos não tenham autorizado você a instalar e/ou usar um minerador de criptomoedas.
