<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <b>Tiếng Việt</b></p>

<p align="center"><img src="assets/banner.png" width="880" alt="LiteMiner. Light, yet fast."></p>

<p align="center"><b>Cách đơn giản để đào Pearl, Quantus và các coin khác bằng GPU NVIDIA và AMD, cùng Monero trên bộ xử lý.</b></p>

<p align="center">
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/liteminergpu/liteminer?label=release&color=6b5bff"></a>
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Downloads" src="https://img.shields.io/github/downloads/liteminergpu/liteminer/total?label=downloads&logo=github"></a>
<a href="https://hub.docker.com/r/liteminer/liteminer"><img alt="Docker pulls" src="https://img.shields.io/docker/pulls/liteminer/liteminer?logo=docker&logoColor=white"></a>
<a href="#bắt-đầu-nhanh"><img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20HiveOS-0a7bbb"></a>
<a href="#gpu-và-hashrate"><img alt="GPUs" src="https://img.shields.io/badge/GPU-NVIDIA%20%7C%20AMD-76b900?logo=nvidia&logoColor=white"></a>
<a href="#coin-thuật-toán-và-phí-nhà-phát-triển"><img alt="Coins" src="https://img.shields.io/badge/coins-PRL%20%7C%20QTC%20%7C%20Z0%20%7C%20qhash%20%7C%20NOID%20%7C%20TRAI%20%7C%20XMR-e8a33d"></a>
<a href="#coin-thuật-toán-và-phí-nhà-phát-triển"><img alt="Dev fee" src="https://img.shields.io/badge/dev%20fee-2%25-555555"></a>
<a href="https://www.virustotal.com/gui/file/51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f"><img alt="VirusTotal" src="https://img.shields.io/badge/VirusTotal-report-394eff?logo=virustotal&logoColor=white"></a>
<a href="#hỗ-trợ"><img alt="Support" src="https://img.shields.io/badge/support-lmsupp%40proton.me-6d4aff?logo=protonmail&logoColor=white"></a>
<a href="https://t.me/liteminergpu"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-%40liteminergpu-26A5E4?logo=telegram&logoColor=white"></a>
<a href="https://discord.com/users/1572214196995624980"><img alt="Discord" src="https://img.shields.io/badge/Discord-liteminer.support-5865F2?logo=discord&logoColor=white"></a>
<a href="#giấy-phép"><img alt="License" src="https://img.shields.io/badge/license-freeware%2C%20closed%20source-lightgrey"></a>
</p>

LiteMiner là phần mềm đào mà bạn luôn mong muốn: thuật toán mới nhất được tinh chỉnh cho từng kiến trúc GPU, ứng dụng giao diện (GUI) tiện lợi hoặc trình đào dòng lệnh (CLI), tự động chọn coin, pool dự phòng, mẹo hữu ích và nhật ký dễ đọc. Nó có thể chạy hết tốc độ trên máy đào, hoặc lặng lẽ chạy nền trên chiếc máy tính bạn dùng hằng ngày, nhường card đồ họa cho game và các chương trình khác. Dành cho Windows, Linux và HiveOS.

## Mục lục

- [Ảnh chụp màn hình](#ảnh-chụp-màn-hình)
- [Điểm nổi bật](#điểm-nổi-bật)
- [Bắt đầu nhanh](#bắt-đầu-nhanh): [Windows](#windows) · [Linux](#linux) · [HiveOS](#hiveos) · [Docker và thuê GPU](#docker-và-thuê-gpu-vastai-cloreai-runpod-và-các-dịch-vụ-gpu-đám-mây-khác)
- [Tải về và tổng kiểm tra](#tải-về-và-tổng-kiểm-tra)
- [Coin, thuật toán và phí nhà phát triển](#coin-thuật-toán-và-phí-nhà-phát-triển)
- [Các pool được hỗ trợ](#các-pool-được-hỗ-trợ)
- [Tùy chọn CLI](#tùy-chọn-cli)
- [Thống kê và nhật ký](#thống-kê-và-nhật-ký)
- [GPU và hashrate](#gpu-và-hashrate)
- [LiteMiner lưu tệp ở đâu](#liteminer-lưu-tệp-ở-đâu)
- [Khắc phục sự cố](#khắc-phục-sự-cố)
- [Hỗ trợ](#hỗ-trợ)
- [Giấy phép](#giấy-phép)

## Ảnh chụp màn hình

<p align="center"><img src="assets/gui-dashboard-vi.png" width="880" alt="Giao diện đồ họa (GUI)"><br><sub>Giao diện đồ họa (GUI)</sub></p>

<p align="center"><img src="assets/cli-rig.png" width="880" alt="Trình đào trong console (CLI)"><br><sub>Trình đào trong console (CLI)</sub></p>

<details>
<summary><b>Thêm ảnh chụp: trợ lý thiết lập và phần cài đặt</b></summary>
<br>
<p align="center"><img src="assets/gui-wizard-vi.png" width="49%" alt="Trợ lý thiết lập"> <img src="assets/gui-settings-vi.png" width="49%" alt="Cài đặt: coin của card đồ họa"></p>
<p align="center"><img src="assets/gui-processor-vi.png" width="49%" alt="Cài đặt: coin của bộ xử lý"> <img src="assets/gui-cards-vi.png" width="49%" alt="Cài đặt: xung nhịp và công suất của card đồ họa"></p>
</details>

## Điểm nổi bật

**1. Bắt đầu đào chỉ với vài cú nhấp chuột, không cần lục tìm tài liệu.** Giải nén, mở `LiteMiner-GUI` và trả lời vài câu hỏi đơn giản. Trợ lý thiết lập giải thích ví và pool là gì, chọn máy chủ pool gần nhất, kiểm tra địa chỉ của bạn và bắt đầu đào, kể cả khi bạn chưa từng đụng tới tiền mã hóa. Ứng dụng có sẵn 11 ngôn ngữ. Thích dòng lệnh hơn? Chính trình đào đó khởi động ở đó chỉ bằng một lệnh.

**2. Nhanh, với những con số trung thực.** Mỗi kiến trúc GPU có thiết lập dựng sẵn riêng, và với Pearl, trình đào còn có thể tinh chỉnh thêm cho chính card của bạn. Sau mỗi thay đổi, chúng tôi đo lại tốc độ trên GPU của mình và GPU thuê. [Bảng hashrate](#gpu-và-hashrate) cho thấy những gì LiteMiner thực sự đạt được trên từng card đã thử: chỉ có số đo thật, không ước tính và không làm tròn lên.

**3. Những tính năng bạn còn thiếu.** Đào coin đang mang lại nhiều tiền nhất và tự động chuyển khi một coin khác trở nên có lợi hơn. Trình đào tự nhận ra khi bạn mở game hoặc dùng GPU vào việc khác, rồi giảm tải để không làm phiền bạn. Tạm dừng khi chạy bằng pin, chỉ chặn chế độ ngủ trong lúc đào, bảo vệ GPU khỏi quá nhiệt, tự phục hồi sau sự cố pool và mạng, và còn nhiều nữa. Mỗi tính năng đều được thiết lập chỉ bằng một cú nhấp.

Và vài điều bạn sẽ không bao giờ phải bận tâm:

- **Tinh chỉnh GPU thay cho bạn.** Hãy chọn mục tiêu, LiteMiner sẽ tự tìm thiết lập cho card của bạn:
  - **Lợi nhuận (trong ứng dụng: Lợi nhuận tối đa): nhiều tiền nhất sau khi trừ tiền điện.** *Boost* không xét đến giá điện, *Eco* không xét đến giá coin. *Lợi nhuận* tính cả hai. Nghe có vẻ lạ, nhưng *Eco* không phải lúc nào cũng là chế độ có lãi nhất: để kiếm được nhiều hơn sau khi trừ tiền điện, thường phải chấp nhận hiệu suất kém đi một chút, vì phần hashrate tăng thêm mang lại nhiều hơn chi phí của phần điện tăng thêm. LiteMiner đo hashrate và điện năng tiêu thụ của chính card bạn ở nhiều thiết lập rồi dùng thiết lập kiếm được nhiều nhất. Cứ 6 giờ nó kiểm tra lại giá và chuyển sang thiết lập khác nếu thiết lập đó giờ kiếm được nhiều hơn. Khi chi phí đào cao hơn số tiền thu về, việc đào tạm dừng và tiếp tục ngay khi có lãi trở lại. Bạn chỉ cần nhập giá điện của mình. Rất ít trình đào có chế độ như vậy.
  - **Boost (Hashrate tối đa): hashrate cao nhất** mà card có thể đạt trong giới hạn công suất xuất xưởng.
  - **Eco (Êm và tiết kiệm): hashrate trên mỗi watt cao nhất.** Card chạy mát và êm hơn.
  - **Ở mọi chế độ,** thiết lập được thay đổi từng bước nhỏ, kết quả được kiểm tra, và khi có dấu hiệu sự cố đầu tiên LiteMiner lùi lại một bước. Giới hạn công suất và điện áp không bao giờ vượt giá trị xuất xưởng, và thiết lập của riêng bạn được khôi phục ngay khi việc đào tạm dừng hoặc dừng lại. Khi bạn chưa chọn chế độ nào, thiết lập của card giữ nguyên, và undervolt hay giới hạn công suất từ công cụ của bạn vẫn hoạt động. Hiện dành cho GPU NVIDIA.
- **Ba chế độ đào:** *Tốc độ tối đa*; *Tự động*: chạy hết tốc độ khi GPU rảnh và nhường GPU khi bạn cần; *Chỉ khi máy tính không được dùng*.
- **Mỗi GPU một tiến trình.** Nếu một card gặp lỗi hoặc driver bị treo, chỉ card đó được khởi động lại chứ không phải cả máy đào.
- **Mỗi card một coin phù hợp.** Trên máy có nhiều card đồ họa khác nhau, ứng dụng giao diện có thể đào hai coin cùng lúc, mỗi coin trên những card kiếm được nhiều hơn với coin đó.
- **Bộ xử lý cũng đào được:** Monero, QRL, Tari và [các coin khác](#coin-thuật-toán-và-phí-nhà-phát-triển), song song với card đồ họa hoặc riêng lẻ. Ở chế độ *Tự động*, nó dùng ít luồng hơn khi bạn đang sử dụng máy.
- **Kết nối pool bền bỉ:** TLS có xác minh chứng chỉ, tự động chọn máy chủ gần nhất, tối đa tám pool dự phòng, TCP thường ở nơi TLS bị chặn, proxy SOCKS5 và DNS over HTTPS.
- **API cục bộ chỉ đọc** cho bảng điều khiển và script, cùng nhật ký dạng JSON khi cần.
- **Mỗi share đều được kiểm tra trên CPU** trước khi gửi, nên lỗi tính toán của GPU không bao giờ biến thành share bị từ chối.

## Bắt đầu nhanh

### Windows

1. [Tải bản phát hành mới nhất](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip) (`LiteMiner-1.0.1-windows-x64-portable.zip`).
2. Giải nén vào thư mục bất kỳ.
3. Mở **`LiteMiner-GUI.exe`**. Trợ lý thiết lập sẽ dẫn bạn qua các bước còn lại.

Hoặc chỉ tải [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-GUI.exe): cùng ứng dụng máy tính trong một tệp, chạy ngay không cần giải nén.

Thích dòng lệnh hơn? Nhập ví của bạn (và pool, nếu bạn dùng pool khác) ở đầu tệp `start_LiteMiner_pearl.bat` hoặc `start_LiteMiner_quantus.bat` rồi chạy tệp đó. Các tệp này khởi động ở chế độ *Boost* và Windows sẽ hỏi quyền quản trị viên; nếu đặt `OC=off` ở đầu tệp, thiết lập của card giữ nguyên. Hoặc khởi động trình đào trực tiếp:

```bat
LiteMiner.exe -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
LiteMiner.exe -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1 --background
```

Hoặc tải về, giải nén và khởi động chỉ bằng một lệnh PowerShell:

```powershell
irm https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip -OutFile LiteMiner.zip; Expand-Archive LiteMiner.zip .; .\LiteMiner-1.0.1-windows-x64\LiteMiner-GUI.exe
```

Yêu cầu: Windows 10 hoặc 11 (x64) và driver đồ họa mới nhất. Ứng dụng giao diện cần Windows 10 phiên bản 1809 trở lên; trình đào dòng lệnh (`LiteMiner.exe` và các tệp `.bat`) chạy trên mọi Windows 10 x64.

> [!TIP]
> Chưa có ví? Một [tài khoản Kryptex](https://www.kryptex.com/register?ref=b629c482) miễn phí dùng được cho Pearl, Quantus, Monero và Tari: nhập tên người dùng (`krxXXXXXX`) vào ô ví, và Kryptex sẽ trả bằng BTC hoặc USDT tùy bạn chọn.

### Linux

Cách nhanh nhất: một lệnh duy nhất tải về, giải nén và bắt đầu đào. Thay `YOUR_WALLET` bằng ví của bạn (và pool, nếu bạn dùng pool khác):

Pearl:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-1.0.1-linux-x64 && ./LiteMiner -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
```

Quantus:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-1.0.1-linux-x64 && ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1
```

Cùng thư mục đó có ứng dụng giao diện: `./LiteMiner-GUI`.

Gói cho các bản phân phối khác nhau:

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

Gói `liteminer` chứa trình đào dòng lệnh cho máy chủ và máy đào; `liteminer-gui` bổ sung ứng dụng giao diện. Để chạy trình đào như một dịch vụ, dùng `sudo systemctl enable --now liteminer@YOUR_USER`; dịch vụ đọc `~/.local/share/liteminer/miner.json`. Chi tiết: `man liteminer`.

Yêu cầu: x86-64; glibc 2.28 trở lên cho trình đào dòng lệnh (Ubuntu 20.04, Debian 10, RHEL 8 trở lên) và 2.34 trở lên cho ứng dụng giao diện (Ubuntu 22.04, Debian 12, Fedora 35, RHEL 9 trở lên); X11 hoặc Wayland. NVIDIA cần driver độc quyền (không cần CUDA Toolkit), AMD cần driver OpenCL như ROCm. Hệ thống tối giản và container còn cần gói `ca-certificates` để kết nối pool TLS.

### HiveOS

Để thiết lập nhanh, nhập bảng cấu hình PRL hoặc QTC từ README.md trong gói HiveOS rồi chọn ví của bạn.

Trong HiveOS, Pearl là coin **PRL** còn Quantus là **QUAN**: mã QTC ở đó thuộc về một coin khác (QubitCoin).

Tạo Flight Sheet: **Coin**: coin của bạn, **Wallet**: ví của bạn, **Pool**: *Configure in miner*, **Miner**: *Custom*. Sau đó bấm **Setup Miner Config** và điền:

| Trường | Giá trị |
|---|---|
| Miner name | `liteminer` (tự điền từ URL) |
| Installation URL | `https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1.tar.gz` |
| Hash algorithm | `pearlhash`, `quantus`, `z0`, `qubitcoin`, `parano1d` hoặc `tenrai` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` hoặc `%WAL%/%WORKER_NAME%` |
| Pool URL | `stratum+ssl://prl.kryptex.network:8048` (Pearl) hoặc `stratum+ssl://qtc.kryptex.network:8049` (Quantus) |
| Pass | `x` |
| Extra config arguments | không bắt buộc, ví dụ `--devices 0,2` hoặc `--thermal off` |

Áp dụng Flight Sheet cho máy đào. Mọi GPU đào dưới tên worker của bạn (thêm `--worker-per-gpu` vào Extra config arguments thì mỗi GPU là một worker riêng `<worker>_gpuN`), Hive hiển thị hashrate của từng GPU, còn thiết lập ép xung vẫn nằm trong hồ sơ OC của Hive: LiteMiner không động tới, trừ khi bạn thêm `--oc` hoặc `--fan-target`. Nhật ký: `/var/log/miner/custom/liteminer.log`; console: lệnh `miner` trong shell của Hive. Chỉ Pool URL đầu tiên được dùng; với địa chỉ không có `stratum+ssl://` hay `stratum+tcp://`, TLS được tự động nhận biết. Extra config arguments có thể viết nhiều dòng.

### Docker và thuê GPU (Vast.ai, Clore.ai, RunPod và các dịch vụ GPU đám mây khác)

Docker cần máy chủ Linux (hoặc Windows có Docker Desktop và WSL 2) đã cài driver NVIDIA và [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html). Container chỉ hỗ trợ GPU NVIDIA.

```bash
docker run -d --name liteminer --gpus all --restart unless-stopped -v liteminer-data:/data \
  liteminer/liteminer:1.0.1 -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
docker logs -f liteminer
```

Thay cho tùy chọn, container cũng nhận các biến môi trường `LITEMINER_ALGORITHM`, `LITEMINER_POOL`, `LITEMINER_WALLET`, `LITEMINER_WORKER`, `LITEMINER_PASSWORD` và `LITEMINER_DEVICES`. Hãy giữ volume `/data`: nó lưu nhật ký và kết quả tinh chỉnh của từng GPU, nên khi khởi động lại không phải tinh chỉnh lại. `docker stop -t 60 liteminer` cho mỗi GPU hoàn tất phần việc hiện tại.

Trên dịch vụ GPU đám mây, chọn image `liteminer/liteminer:1.0.1` và đặt `LITEMINER_ALGORITHM`, `LITEMINER_POOL`, `LITEMINER_WALLET` trong biến môi trường của template. Hoặc dùng bất kỳ image Ubuntu nào có CUDA (ví dụ `nvidia/cuda:12.4.1-base-ubuntu22.04`) với script khởi động (on-start script) sau:

```bash
apt-get update && apt-get install -y --no-install-recommends ca-certificates curl
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz | tar -xz -C /opt
cd /opt/LiteMiner-1.0.1-linux-x64 && nohup ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w cloud1 > /var/log/liteminer.log 2>&1 &
```

Tất cả GPU của instance sẽ cùng đào. Theo dõi nhật ký bằng `tail -f /var/log/liteminer.log`. Máy chủ thuê thường được thiết kế để chạy nóng: nếu nhà cung cấp kiểm soát nhiệt độ, `--thermal off` để việc đó cho họ.

## Tải về và tổng kiểm tra

Mọi tệp của bản 1.0.1 đều có trên [trang phát hành](https://github.com/liteminergpu/liteminer/releases/latest). Để đối chiếu tệp tải về với `SHA256SUMS.txt`, chạy `certutil -hashfile TỆP SHA256` trên Windows hoặc `sha256sum -c --ignore-missing SHA256SUMS.txt` trên Linux.

| Nền tảng | Tệp | Dung lượng | SHA-256 | Quét |
|---|---|---:|---|---|
| Windows x64 (bản di động) | [`LiteMiner-1.0.1-windows-x64-portable.zip`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-windows-x64-portable.zip) | 137.8 MB | <sub>`51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/51351852ba2284bca8ac93914f3e863336e803f818b31611a40b391550781d8f) |
| Windows x64 (chỉ ứng dụng máy tính) | [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-GUI.exe) | 152.9 MB | <sub>`08e13b9411a4f7176e2d3798488618c0cf6590dfdd724eac0b5c833b7b31b76c`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/08e13b9411a4f7176e2d3798488618c0cf6590dfdd724eac0b5c833b7b31b76c) |
| Linux x64 | [`LiteMiner-1.0.1-linux-x64-portable.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-linux-x64-portable.tar.gz) | 133.6 MB | <sub>`5a5e1d974837d97f4a2a8904c2c54ac28622c2f941f73da5afc78e5bf9532f1c`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5a5e1d974837d97f4a2a8904c2c54ac28622c2f941f73da5afc78e5bf9532f1c) |
| HiveOS | [`liteminer-1.0.1.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1.tar.gz) | 41.6 MB | <sub>`183766b5482c8e4fcb7a4dea521beac703a6780691fe2ceaca8528c21a0977fe`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/183766b5482c8e4fcb7a4dea521beac703a6780691fe2ceaca8528c21a0977fe) |
| Docker (build context) | [`LiteMiner-1.0.1-docker.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1-docker.tar.gz) | 41.6 MB | <sub>`6508b79d13b743d5b9cc7554b4f88b661dc707e6db3716c0656e00792248e8f7`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/6508b79d13b743d5b9cc7554b4f88b661dc707e6db3716c0656e00792248e8f7) |
| Debian / Ubuntu (trình đào dòng lệnh) | [`liteminer_1.0.1_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer_1.0.1_amd64.deb) | 41.7 MB | <sub>`9f77905d856a70c3194ff069410c5b0273c582ca6b9b7d91bafc2216be77654f`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/9f77905d856a70c3194ff069410c5b0273c582ca6b9b7d91bafc2216be77654f) |
| Debian / Ubuntu (ứng dụng giao diện) | [`liteminer-gui_1.0.1_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-gui_1.0.1_amd64.deb) | 50.5 MB | <sub>`5fe506a3491ba01dc5926d66e8d7455ea5f7767c2396d0c3a4d1fab726a62487`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5fe506a3491ba01dc5926d66e8d7455ea5f7767c2396d0c3a4d1fab726a62487) |
| Fedora / RHEL / openSUSE (trình đào dòng lệnh) | [`liteminer-1.0.1-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-1.0.1-1.x86_64.rpm) | 34.8 MB | <sub>`5608e64c48a61bc4a480b51eaebe516e3bb2e1f76d933fe1ee97c53b13f16ef4`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/5608e64c48a61bc4a480b51eaebe516e3bb2e1f76d933fe1ee97c53b13f16ef4) |
| Fedora / RHEL / openSUSE (ứng dụng giao diện) | [`liteminer-gui-1.0.1-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/liteminer-gui-1.0.1-1.x86_64.rpm) | 34.2 MB | <sub>`6b210e7279f8115c3db4d17d23868671545c23a6de4b3bb328d0735299b8adb4`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/6b210e7279f8115c3db4d17d23868671545c23a6de4b3bb328d0735299b8adb4) |
| Flatpak (mọi bản phân phối) | [`LiteMiner-1.0.1.flatpak`](https://github.com/liteminergpu/liteminer/releases/download/v1.0.1/LiteMiner-1.0.1.flatpak) | 69.4 MB | <sub>`478b5eb5f711ffe644902546b6ff872d26d5aa6fe90802e41e0059aa6cbdc6c1`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/478b5eb5f711ffe644902546b6ff872d26d5aa6fe90802e41e0059aa6cbdc6c1) |

> [!IMPORTANT]
> Phần mềm diệt virus đánh dấu gần như mọi trình đào là "chương trình có thể không mong muốn" hoặc "trình đào coin". Đây là một loại phần mềm, không phải một mối đe dọa cụ thể, vì vậy các báo cáo VirusTotal được dẫn công khai ở trên. Chỉ tải LiteMiner từ trang này và đối chiếu tổng kiểm tra. Nếu Windows Defender xóa tệp, hãy thêm thư mục LiteMiner vào danh sách loại trừ của nó. Smart App Control của Windows 11, nếu đang bật, sẽ chặn các chương trình không có chữ ký của nhà phát hành, kể cả LiteMiner, và không có nút "Vẫn chạy"; khi đó LiteMiner chỉ chạy được khi tắt tính năng này (Bảo mật Windows → Kiểm soát ứng dụng và trình duyệt).

## Coin, thuật toán và phí nhà phát triển

| Coin | Thuật toán | NVIDIA (CUDA) | AMD / Intel (OpenCL) | Devfee |
|---|---|---|---|---:|
| [Pearl (PRL)](https://pool.kryptex.com/prl) | Pearl (MatMul PoW: int8, FP8), `-a pearl` | Pascal (GTX 10) trở lên<br><sub>PRL sau hard fork: TITAN V, RTX 20 trở lên</sub> | có | 2% |
| [Quantus (QTC)](https://pool.kryptex.com/qtc) | QPoW (Poseidon2), `-a quantus` | Maxwell (GTX 900) trở lên | có | 2% |
| [z0 (Z0)](https://miners.science/coin/z0) | QPoW (Poseidon2), `-a z0` | Maxwell (GTX 900) trở lên | có | 2%&nbsp;(QTC) |
| [Qubitcoin (qhash)](https://qtc.luckypool.io/) | qhash (SHA-256 + circuit), `-a qubitcoin` | Maxwell (GTX 900) trở lên | có | 2% |
| [Parano1d (NOID)](https://noid.luckypool.io/) | Poseidon2b, `-a parano1d` | Ampere (RTX 30) trở lên, driver 610+ | không | 2% |
| [Tenrai (TRAI)](https://trai.suprnova.cc/) | TenQ, `-a tenrai` | Maxwell (GTX 900) trở lên | có | 2% |

**Trên bộ xử lý**, song song với card đồ họa hoặc riêng lẻ: một công tắc trong ứng dụng giao diện ở Cài đặt, Đào. Trong terminal, `--cpu` cùng `--cpu-coin` thêm bộ xử lý vào coin của card đồ họa, còn `-a` với tên trong bảng thì chỉ đào trên bộ xử lý.

| Coin | Trong terminal | Pool tích hợp sẵn | Devfee |
|---|---|---|---:|
| Monero (XMR) | `monero` | Kryptex: `stratum+ssl://xmr.kryptex.network:8029` <sub>TLS</sub><br>HeroMiners: `stratum+ssl://de.monero.herominers.com:1111` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| QRL | `qrl` | HeroMiners: `stratum+ssl://de.qrl.herominers.com:1166` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Tari (XTM) | `tari-rx` | Kryptex: `stratum+ssl://xtm-rx.kryptex.network:8038` <sub>TLS</sub><br>LuckyPool: `stratum+ssl://eu.lproute.com:9118` <sub>TLS, chứng chỉ cố định</sub> | 2%&nbsp;(XTM) |
| Epic Cash (EPIC) | `epic` | EpicPool: `stratum+ssl://eu1.epicpool.io:3334` <sub>TLS</sub><br>IniAku: `stratum+ssl://eu.epic.iniaku.my.id:3334` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Zephyr (ZEPH) | `zephyr` | HeroMiners: `stratum+ssl://de.zephyr.herominers.com:1123` <sub>TLS</sub><br>2Miners: `stratum+ssl://zeph.2miners.com:12222` <sub>TLS</sub><br>MiningOcean: `stratum+ssl://de-zephyr.miningocean.org:5442` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| Salvium (SAL) | `salvium` | MiningOcean: `stratum+ssl://de-salvium.miningocean.org:8442` <sub>TLS</sub> | 2%&nbsp;(XMR) |
| XDAG | `xdag` | XDAG Miner: `stratum+ssl://equal.xdagminer.com:13003` <sub>TLS, chứng chỉ cố định</sub> | 2%&nbsp;(XMR) |
| Etica (ETI) | `etica` | XdagReef: `stratum+tcp://mine.xdagreef.org:3101` <sub>chỉ TCP</sub> | 2%&nbsp;(XMR) |

Ứng dụng giao diện có thể tự chọn coin có lợi nhất trong số này; nó không bao giờ chọn XDAG và Etica vì hai coin này gần như không được giao dịch. Trong ngoặc là coin dùng để đào phần phí. Thư viện cho bộ xử lý là RandomX (BSD-3-Clause, © tevador, The Monero Project); nó nằm sẵn trong chương trình và chỉ được ghi ra đĩa khi bạn bật đào trên bộ xử lý. Nếu phần mềm diệt virus xóa tệp đó, chỉ bộ xử lý dừng lại; card đồ họa vẫn tiếp tục đào.

Chúng tôi thêm coin khi bạn yêu cầu hoặc khi coin đó trở nên đáng đào. Khi không có gì mới đáng thêm, chúng tôi không thêm cho dài danh sách mà làm các thuật toán hiện có chạy nhanh hơn trên GPU của bạn.

## Các pool được hỗ trợ

LiteMiner làm việc với mọi pool hỗ trợ giao thức Stratum của coin, qua TLS (`stratum+ssl://`, có xác minh chứng chỉ) hoặc TCP thường (`stratum+tcp://`). Các pool dưới đây được tích hợp sẵn trong ứng dụng: ứng dụng chọn máy chủ có độ trễ thấp nhất, giữ một khu vực khác làm dự phòng tự động và kiểm tra tên đăng nhập của bạn có đúng định dạng cho pool đó hay không.

| Pool | PRL | QTC | Z0 | qhash | NOID | TRAI | Đăng nhập | Máy chủ |
|---|---|---|---|---|---|---|---|---:|
| **[Kryptex](https://pool.kryptex.com/prl)**<br><sub>[đăng ký](https://www.kryptex.com/register?ref=b629c482)</sub> | `stratum+ssl://prl.kryptex.network:8048`<br><sub>TLS, TCP 7048</sub> | `stratum+ssl://qtc.kryptex.network:8049`<br><sub>TLS, TCP 7049</sub> | - | - | - | - | tài khoản Kryptex hoặc ví | 8 |
| **[PearlFortune](https://pearlfortune.org/)** | `stratum+ssl://global.pearlfortune.org:443`<br><sub>TLS, chứng chỉ cố định</sub> | - | - | - | - | - | địa chỉ ví | 1 |
| **[LuckyPool](https://pearl.luckypool.io/)** | `stratum+ssl://pearl-eu1.luckypool.io:3360`<br><sub>TLS, chứng chỉ cố định</sub> | `stratum+ssl://eu.lproute.com:5660`<br><sub>TLS, chứng chỉ cố định</sub> | - | `stratum+ssl://qtc-eu.lproute.com:8610`<br><sub>TLS, chứng chỉ cố định</sub> | `stratum+ssl://eu.lproute.com:3338`<br><sub>TLS, chứng chỉ cố định</sub> | - | địa chỉ ví | 19 |
| **[F2Pool](https://www.f2pool.com/coin/pearl)**<br><sub>[đăng ký](https://www.f2pool.com/user/signup)</sub> | `stratum+tcp://pearl.f2pool.com:5500`<br><sub>chỉ TCP</sub> | `stratum+tcp://qtc.f2pool.com:4500`<br><sub>chỉ TCP</sub> | - | - | - | - | tên tài khoản pool | 1 |
| **[HeroMiners](https://pearl.herominers.com/)** | `stratum+ssl://de.pearl.herominers.com:1200`<br><sub>TLS</sub> | `stratum+ssl://de.quantus.herominers.com:1155`<br><sub>TLS</sub> | - | `stratum+ssl://de.qubitcoin.herominers.com:1195`<br><sub>TLS</sub> | `stratum+ssl://de.parano1d.herominers.com:1115`<br><sub>TLS</sub> | - | địa chỉ ví | 15 |
| **[2Miners](https://2miners.com/prl-mining-pool)** | `stratum+ssl://prl.2miners.com:11818`<br><sub>TLS, TCP 1818</sub> | `stratum+ssl://qtc.2miners.com:13636`<br><sub>TLS, TCP 3636</sub> | - | - | - | - | địa chỉ ví | 3 |
| **[miners.science](https://miners.science/coin/z0)** | - | - | `stratum+ssl://stratum.miners.science:8845`<br><sub>TLS</sub> | - | - | - | địa chỉ ví | 5 |
| **[InnovPool](https://z0.innovpool.com/)**<br><sub>[đăng ký](https://z0.innovpool.com/)</sub> | - | - | `stratum+ssl://global.innovpool.com:24143`<br><sub>TLS, TCP 24133</sub> | - | - | `stratum+tcp://global.innovpool.com:24233`<br><sub>chỉ TCP</sub> | địa chỉ ví | 12 |
| **[Suprnova](https://noid.suprnova.cc/)** | - | - | - | - | `stratum+ssl://noid.suprnova.cc:3341`<br><sub>TLS, TCP 3337</sub> | `stratum+ssl://trai.suprnova.cc:8686`<br><sub>TLS, TCP 8684</sub> | địa chỉ ví | 1 |

Trình đào dòng lệnh làm được điều tương tự qua tệp cấu hình (`LiteMiner --init` tạo tệp mẫu):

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

`backup_pools` chứa tối đa tám pool; trình đào tự quay về pool chính ngay khi pool đó hoạt động lại. `tcp_fallback` chỉ dùng cổng không mã hóa khi hoàn toàn không thể kết nối bằng TLS. `proxy` đưa kết nối tới pool qua SOCKS5 (tên đăng nhập và mật khẩu đặt trong `LITEMINER_PROXY_USERNAME` và `LITEMINER_PROXY_PASSWORD`), còn `doh_url` phân giải địa chỉ pool qua DNS over HTTPS.

## Tùy chọn CLI

**Trong ứng dụng giao diện, tất cả những điều này được thiết lập bằng các ô đánh dấu, nên bạn có thể bỏ qua phần này.** Dành cho dòng lệnh, đây là mọi tùy chọn của trình đào, lấy trực tiếp từ chương trình của bản này:

| Tùy chọn | Mô tả |
|---|---|
| `-V`, `--version` | hiển thị phiên bản và bản dựng rồi thoát |
| `-a`, `--algorithm` `ALGORITHM` | `pearl` (mặc định), `quantus` / `qpow` / `qtc`, `z0`, `qubitcoin`, `parano1d`, `tenrai`; trên bộ xử lý: `randomx` (Monero), `qrl`, `tari-rx`, `epic`, `zephyr`, `salvium`, `xdag`, `etica` |
| `--config` `CONFIG` | tệp cấu hình JSON (mặc định: `miner.json` cho Pearl, `quantus.json` cho Quantus, các coin khác theo tên coin, ví dụ `z0.json` hoặc `monero.json`) |
| `-o`, `--pool` `POOL` | địa chỉ pool kèm cổng: `stratum+ssl://host:port` hoặc `stratum+tcp://host:port` |
| `-u`, `--wallet` `WALLET` | địa chỉ ví hoặc tài khoản pool |
| `-w`, `--worker` `WORKER` | tên worker (mặc định: `rig1`) |
| `-p`, `--password` `PASSWORD` | mật khẩu pool (mặc định: `x`) |
| `--devices` `DEVICES` | `all` (mặc định: GPU dùng CUDA hoặc Metal và GPU không phải NVIDIA dùng OpenCL) hoặc các số cách nhau bằng dấu phẩy / `opencl:N`; mỗi GPU chạy trong một tiến trình riêng biệt |
| `--list-devices` | liệt kê các GPU và coin mà mỗi GPU có thể đào rồi thoát (với `--log-format json`: dạng JSON) |
| `-B`, `--benchmark` | benchmark: dùng pool và ví của bạn nếu đã đặt, nếu không thì chạy trực tuyến, tự chuyển sang ngoại tuyến khi cần |
| `--benchmark-seconds` `BENCHMARK_SECONDS` | thời lượng benchmark sau khi chuẩn bị GPU (mặc định: 900 giây; `0`: chạy đến khi dừng) |
| `--worker-per-gpu` | khi có nhiều GPU: một worker riêng trên pool cho từng GPU, tên là <worker>_gpuN; mặc định mọi GPU đào dưới một tên |
| `--stop-file` `PATH` | dừng an toàn (mỗi GPU hoàn tất phần việc hiện tại) ngay khi tệp này xuất hiện |
| `--no-autotune` | dùng thiết lập tính toán trong tệp cấu hình, không tự tinh chỉnh; việc thích ứng với tải và VRAM vẫn hoạt động |
| `--autotune` | Pearl tốc độ tối đa: khi khởi động, đo và chọn thiết lập tính toán (tối đa 4 phút, không đào trong lúc đó) thay cho thiết lập dựng sẵn của kiến trúc; kết quả được lưu cho các lần sau |
| `--background` | chế độ tự động: tốc độ tối đa khi GPU rảnh; nhường cho game và các chương trình GPU khác, tạm dừng khi chúng cần toàn bộ card |
| `--idle-only` | chỉ chạy tốc độ tối đa khi không ai dùng máy tính (không có thao tác bàn phím, chuột trong `--idle-seconds`); thời gian còn lại tạm dừng nhưng vẫn giữ kết nối pool; trên Windows cũng nhường cho các chương trình GPU khác như chế độ tự động |
| `--idle-seconds` `IDLE_SECONDS` | số giây không có thao tác bàn phím, chuột trước khi bắt đầu đào (10..86400, mặc định 120); bật `--idle-only`, trừ khi dùng cùng `--cpu-mode idle` |
| `--no-load-pause` | không tạm dừng khi chương trình khác dùng GPU nhiều mà tiếp tục đào ở mức thấp nhất; bật `--background` nếu không có `--idle-only` |
| `--cpu` | đào thêm Monero hoặc coin khác trên bộ xử lý, song song với card đồ họa, bằng pool và ví riêng (`--cpu-pool`, `--cpu-wallet`); để chỉ đào trên bộ xử lý, dùng `--algorithm randomx` |
| `--cpu-coin` `COIN` | coin cho `--cpu`: `monero` (mặc định), `qrl`, `tari-rx`, `epic`, `zephyr`, `salvium`, `xdag`, `etica` |
| `--cpu-pool` `POOL` | pool của coin đó cho `--cpu` (`stratum+ssl://host:port`) |
| `--cpu-wallet` `WALLET` | địa chỉ của coin đó hoặc tài khoản pool cho `--cpu` |
| `--cpu-mode` `{auto,full,idle}` | `auto` (mặc định): ít luồng hơn khi bạn dùng máy hoặc chương trình khác cần bộ xử lý, ít nhất khi có game toàn màn hình; `full`: luôn dùng mọi luồng; `idle`: chỉ khi không ai dùng máy |
| `--cpu-threads` `N` | số luồng đào tối đa trên bộ xử lý (mặc định: theo bộ nhớ đệm, đo một lần) |
| `--mine-on-battery` | vẫn đào khi máy chạy bằng pin (mặc định tạm dừng đến khi cắm điện lại: chạy pin thì hashrate thường thấp hơn nhiều) |
| `--allow-sleep` | cho phép máy tính ngủ theo bộ hẹn giờ khi đang đào (mặc định máy không ngủ khi GPU đang đào; màn hình vẫn có thể tắt) |
| `--oc` `{off,eco,profit,boost}` | xung nhịp và giới hạn công suất GPU: off (mặc định) không thay đổi; eco tìm hashrate trên mỗi watt tốt nhất (giảm điện áp nhân, giới hạn công suất và các xung nhịp đồng coin không cần); profit đo các cài đặt từ xung nhịp làm việc trở xuống và chạy cài đặt kiếm nhiều nhất sau khi trừ tiền điện (--power-price; kiểm tra mỗi 6 giờ theo giá của 6 giờ gần nhất, chỉ đổi khi hơn 3%; tạm dừng khi mọi cài đặt đều lỗ); boost tìm hashrate cao nhất (tăng xung nhịp nhân khi còn có lợi và kết quả vẫn đúng). Giới hạn công suất và điện áp không bao giờ vượt giá trị xuất xưởng. Hiện chỉ hỗ trợ NVIDIA; cần quyền quản trị (Windows hỏi một lần mỗi phiên) hoặc root. Cài đặt gốc được khôi phục khi tạm dừng, giảm tốc và thoát |
| `--oc-replace` | dùng với --oc eco, profit hoặc boost: bắt đầu từ cài đặt gốc trên các GPU có xung nhịp hoặc giới hạn công suất đã bị chương trình khác (MSI Afterburner, OC của HiveOS) hoặc người dùng thay đổi; nếu không dùng, các cài đặt đó là điểm xuất phát. Trong mọi trường hợp, chúng được khôi phục khi dừng đào |
| `--oc-search-while-drawing` | với --oc: tìm cài đặt ngay cả khi chương trình khác đang vẽ trên GPU (màn hình, máy tính từ xa); mặc định việc tìm sẽ chờ đến khi việc đó kết thúc, vì việc vẽ làm sai các phép đo |
| `--power-price` `PRICE` | với --oc profit: giá điện mỗi kWh (theo --power-currency); nếu không có, chế độ profit chạy cài đặt có hashrate trên mỗi watt cao nhất, như eco |
| `--power-currency` `CODE` | đơn vị tiền tệ của --power-price (mặc định USD; các loại khác theo tỷ giá công khai hằng ngày) |
| `--fan-target` `C` | giữ mỗi GPU gần nhiệt độ này khi đào (50..85 C) bằng cách đặt tốc độ quạt: nóng hơn - nhanh hơn ngay, mát hơn - chậm lại sau một lúc, gần mục tiêu thì không đổi. Tắt theo mặc định (quạt do driver hoặc chương trình khác điều khiển). Hiện chỉ NVIDIA; cần quyền quản trị (Windows hỏi một lần mỗi phiên) hoặc root. Quạt trở về cách điều khiển trước đó khi GPU ngừng đào; một chương trình tự điều khiển quạt (MSI Afterburner) sẽ tắt tính năng này |
| `--fan-min` `PERCENT` | với --fan-target: tốc độ quạt thấp nhất theo phần trăm (mặc định 0: mức thấp nhất driver cho phép) |
| `--oc-reset` | xóa các cài đặt mà --oc đã tìm và bản ghi lỗi của nó trên mọi GPU, sau khi hiển thị và hỏi xác nhận; lần chạy --oc tiếp theo sẽ tìm lại. Bản thân cài đặt GPU không thay đổi. Hãy dừng đào trước; trên Linux chạy bằng root, giống --oc |
| `--api-port` `API_PORT` | cổng của API JSON cục bộ chỉ đọc (mặc định 4280, tự chọn nếu đang được dùng) |
| `--api-endpoint-file` `PATH` | ghi cổng thực tế của API cục bộ và ID phiên vào tệp này |
| `--api-bind` `API_BIND` | địa chỉ lắng nghe của API: chỉ `127.0.0.1` (mặc định), `::1` hoặc `localhost` |
| `--no-api` | tắt API JSON cục bộ (ứng dụng giao diện cần API này) |
| `--thermal` `{auto,custom,off}` | bảo vệ nhiệt: `auto` (mặc định: trên mọi GPU, chip giảm tốc trên 85 °C, tạm dừng ở 90 °C và tiếp tục dưới 80 °C; bộ nhớ theo giới hạn của driver nếu driver cung cấp nhiệt độ bộ nhớ), `custom` (`--thermal-soft/hard/resume`; tự chọn khi có các tham số này) hoặc `off` |
| `--thermal-gpu` `LABEL=SOFT:HARD:RESUME` | giới hạn nhiệt độ chip riêng cho một GPU, ví dụ `gpu1=80:88:75` (lặp lại cho từng GPU; không dùng cùng `--thermal off`) |
| `--thermal-soft` `THERMAL_SOFT` | nhiệt độ chip (°C) mà trên mức đó sẽ giảm tốc |
| `--thermal-hard` `THERMAL_HARD` | nhiệt độ chip (°C) mà khi đạt tới sẽ tạm dừng đào |
| `--thermal-resume` `THERMAL_RESUME` | nhiệt độ chip (°C) mà dưới mức đó sẽ đào tiếp |
| `--thermal-memory-soft` `THERMAL_MEMORY_SOFT` | nhiệt độ bộ nhớ (°C) mà trên mức đó sẽ giảm tốc |
| `--thermal-memory-hard` `THERMAL_MEMORY_HARD` | nhiệt độ bộ nhớ (°C) mà khi đạt tới sẽ tạm dừng đào |
| `--thermal-memory-resume` `THERMAL_MEMORY_RESUME` | nhiệt độ bộ nhớ (°C) mà dưới mức đó sẽ đào tiếp |
| `-v`, `--verbose` | hiển thị thêm thông tin chẩn đoán |
| `--no-color` | xuất ra console không có màu |
| `--log-file` `LOG_FILE` | logs/liteminer.log - tệp nhật ký (mặc định trong thư mục chạy của người dùng; xoay vòng ở 10 MB, giữ 3 tệp) |
| `--no-log-file` | không ghi tệp nhật ký |
| `--log-format` `{text,json}` | đầu ra console: `text` (mặc định) hoặc mỗi dòng một bản ghi JSON (cho script) |
| `--no-update-check` | không kiểm tra phiên bản mới (mặc định cứ 3-4 giờ đọc trang phát hành công khai một lần; chỉ gửi tên và phiên bản chương trình) |
| `--no-anonymous-telemetry` | không gửi dữ liệu sử dụng ẩn danh (mặc định khoảng mỗi ngày một lần: hashrate, kiểu card đồ họa, xung nhịp, công suất, nhiệt độ và mã lỗi kèm một ID ngẫu nhiên; không bao giờ gửi ví, pool, tên worker hay tên máy tính) |
| `--gui` | mở ứng dụng giao diện (trên Windows cũng có thể dùng `LiteMiner-GUI.exe`) |
| `--init` | tạo cấu hình mẫu của mọi coin (`miner.example.json`, `quantus.example.json` và các tệp khác) trong thư mục hiện tại |
| `--runtime-info` | hiển thị thư mục chứa các tệp đã giải nén của chương trình |
| `--verify-package` | kiểm tra mọi tệp của chương trình theo tổng kiểm tra tích hợp |

Ví dụ thường dùng:

```bash
LiteMiner --list-devices                                # LiteMiner thấy những GPU nào và mỗi GPU đào được coin nào
LiteMiner -a quantus ... --devices 0,2                  # chỉ đào trên GPU 0 và 2
LiteMiner -a pearl ... --background                     # chế độ tự động: nhường cho game và các chương trình GPU khác
LiteMiner -a pearl ... --idle-only --idle-seconds 300   # chỉ đào sau 5 phút không dùng bàn phím và chuột
LiteMiner -a quantus ... --thermal-gpu gpu1=78:86:72    # giới hạn nhiệt độ riêng cho một card
LiteMiner -B -a pearl --benchmark-seconds 300           # benchmark 5 phút, không cần ví
LiteMiner -a pearl ... --oc eco                         # hashrate trên mỗi watt cao nhất; cần quyền quản trị viên

# đào Monero trên bộ xử lý song song với GPU
LiteMiner -a pearl ... --cpu --cpu-coin monero --cpu-pool stratum+ssl://xmr.kryptex.network:8029 --cpu-wallet YOUR_XMR_WALLET

# chỉ đào Monero trên bộ xử lý
LiteMiner -a monero -o stratum+ssl://xmr.kryptex.network:8029 -u YOUR_XMR_WALLET -w rig1
```

## Thống kê và nhật ký

**Console.** Cứ 30 giây trình đào in một bảng gồm tốc độ, nhiệt độ, quạt, công suất, hiệu suất, số share được chấp nhận và bị từ chối cùng trạng thái của từng GPU; giữa các bảng là một dòng cho mỗi sự kiện (việc mới, share, kết nối lại, bảo vệ nhiệt). Với `--log-format json`, console in mỗi dòng một bản ghi JSON, sẵn sàng cho `jq` hoặc trình thu thập nhật ký.

**Tệp nhật ký.** `logs/liteminer.log`, nằm trong thư mục dữ liệu chạy riêng của người dùng. Tệp được xoay vòng khi đạt 10 MB và giữ lại ba tệp. `--log-file` đổi vị trí, `--no-log-file` tắt tệp nhật ký.
Khi chạy song song trong cùng thư mục, mỗi bản chạy dùng một tệp nhật ký mặc định riêng (`liteminer.log`, `liteminer-2.log`, v.v.).

**API cục bộ.** Một API JSON nhỏ, chỉ đọc, tại `127.0.0.1:4280`. Ứng dụng giao diện dùng API này, và script cũng như bảng điều khiển của bạn cũng dùng được:

| Endpoint | Trả về |
|---|---|
| `GET /api/v1/summary` | tổng của máy đào: phiên bản, thuật toán, thời gian chạy, trạng thái, tổng tốc độ và đơn vị, share (được chấp nhận, bị từ chối, đang chờ), nhiệt độ cao nhất, công suất, điện năng, pool |
| `GET /api/v1/devices` | các thông tin tương tự cho từng GPU: tên, trạng thái, tốc độ, share, nhiệt độ, quạt, công suất, pool |
| `GET /api/v1/health` | `ok`, `starting`, `degraded` hoặc `down` (HTTP 503 khi `down`), dành cho script giám sát |
| `GET /api/v1/history` | một giờ gần nhất của từng GPU theo bước 5 giây: tốc độ, nhiệt độ, công suất |

```bash
curl -s http://127.0.0.1:4280/api/v1/summary
```

```json
{"api_version":1,"product":"LiteMiner","version":"1.0.1","algorithm":"quantus","uptime_seconds":180.4,
 "health":"ok","devices":1,"device_states":{"mining":1},"rate":518.6,"unit":"MH/s","rate_window_seconds":60,
 "shares":{"accepted":2,"rejected":0,"submitted":2,"lost_unacknowledged":0,"discarded_stale":0,"verification_rejected":0,"pending":0},
 "max_temperature_c":64,"power_w":196.0,"pools":["qtc.kryptex.network:8049"]}
```

Nếu cổng mặc định của CLI đang được dùng, chương trình chọn một cổng trống và ghi URL thực tế vào nhật ký. Dùng `--api-port` để cố định cổng.

API chỉ lắng nghe trên giao diện loopback (`--api-bind` nhận `127.0.0.1`, `::1` hoặc `localhost`), kiểm tra header `Host` để chặn DNS rebinding và không bao giờ trả về ví, mật khẩu hay bất kỳ giá trị cấu hình nào. **API cố ý không có endpoint điều khiển:** không gì trên mạng có thể dừng, cấu hình lại hay chuyển hướng trình đào của bạn. Để dừng trình đào từ script, dùng `--stop-file ĐƯỜNG_DẪN` (ngay khi tệp xuất hiện, mỗi GPU hoàn tất phần việc hiện tại rồi trình đào thoát) hoặc gửi Ctrl+C / SIGINT.

**HiveOS** nhận hashrate của từng GPU (khớp theo bus PCI) qua thống kê chuẩn dành cho trình đào tùy chỉnh; nhiệt độ và quạt do Hive tự đọc.

**Dữ liệu ẩn danh.** Khoảng mỗi ngày một lần, và sau khi driver gặp lỗi hoặc khi `--oc` đã tìm được thiết lập, LiteMiner gửi một báo cáo nhỏ (tối đa 32 KB): kiểu card đồ họa, hashrate, xung nhịp, công suất, nhiệt độ, thời gian mỗi card đào, tạm dừng hoặc dùng chung GPU với chương trình khác, phiên bản driver và hệ thống, kiểu bộ xử lý (khi nó đào), máy tính có được dùng qua Remote Desktop hay chạy bằng pin không, mã lỗi và một ID ngẫu nhiên thay đổi sau mỗi 30 ngày. Báo cáo không bao giờ chứa ví, pool, tên worker hay tên máy tính, đường dẫn tệp hoặc số sê-ri. Máy chủ không lưu địa chỉ IP: nó chỉ đếm số yêu cầu bằng một mã băm bị xóa khi hết tháng. Báo cáo gần nhất nằm trong `anonymous-telemetry-last.json` (`%LOCALAPPDATA%\LiteMiner`, Linux: `~/.cache/LiteMiner`) để bạn có thể đọc. Để tắt, dùng `--no-anonymous-telemetry` hoặc tùy chọn trong ứng dụng ở Cài đặt, Nâng cao. Nếu pool dùng proxy hoặc DoH thì không có gì được gửi.

## GPU và hashrate

Kết quả thật của LiteMiner 1.0.1 và các bản dựng gần đây trên 70 mẫu GPU. Dấu `?` nghĩa là chúng tôi chưa đo tổ hợp đó, không phải là nó không chạy được.

#### GeForce và TITAN

| GPU | PRL hiện tại, TH/s | PRL sau hard fork, TH/s | QTC / z0, MH/s | Qubitcoin, GH/s | Parano1d, MH/s | Tenrai, MH/s | Lần thử gần nhất |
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

#### Card chuyên đào (CMP, P104)

| GPU | PRL hiện tại, TH/s | QTC / z0, MH/s | Lần thử gần nhất |
|---|---:|---:|---|
| CMP 90HX | 65.4 | 345.5 | 2026-12 |
| CMP 70HX | 55.2 | 211.8 | 2026-11 |
| CMP 50HX | 43.9 | 371.5 | 2026-11 |
| CMP 40HX | 55.2 | 250.8 | 2026-11 |
| CMP 30HX | 1.16 | 159.0 | 2026-11 |
| P104-100 | 6.17 | 50.2 | 2026-11 |

#### Máy trạm và trung tâm dữ liệu

| GPU | PRL hiện tại, TH/s | QTC / z0, MH/s | Lần thử gần nhất |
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

| GPU | PRL hiện tại, TH/s | PRL sau hard fork, TH/s | QTC / z0, MH/s | Qubitcoin, GH/s | Tenrai, MH/s | Lần thử gần nhất |
|---|---:|---:|---:|---:|---:|---|
| RX 9070 XT | 137.7 | 71.5 | 304.3 | 2.90 | 3.88 | 2026-12 |
| RX 9060 XT | 70.7 | ? | 160.3 | ? | ? | 2026-11 |
| RX 7900 XT | 48.0 | ? | 334.3 | ? | ? | 2026-11 |
| RX 7900 XTX | 59.6 | 19.3 | 396.4 | 3.54 | 4.91 | 2026-12 |
| RX 7800 XT | 31.8 | ? | 235.2 | ? | ? | 2026-11 |

Card của bạn không có trong bảng, hoặc chậm hơn ở đây? Chạy `LiteMiner -B` (mặc định 15 phút) và gửi kết quả tới [lmsupp@proton.me](mailto:lmsupp@proton.me).

## LiteMiner lưu tệp ở đâu

| Nội dung | Windows | Linux |
|---|---|---|
| Cài đặt của ứng dụng giao diện | `%LOCALAPPDATA%\LiteMiner\data` | `~/.local/share/liteminer` |
| Cấu hình của trình đào dòng lệnh | `miner.json`, `quantus.json` và `<coin>.json` trong thư mục hiện tại | tương tự; với các gói cài đặt là `~/.local/share/liteminer` |
| Nhật ký | `%LOCALAPPDATA%\LiteMiner\runtime\logs\liteminer.log` | `~/.cache/LiteMiner/runtime/logs/liteminer.log` |

Chương trình là bản di động: mỗi tệp EXE chứa mọi thứ cần thiết và tự kiểm tra tệp của mình mỗi lần khởi động. Phiên bản mới giải nén vào thư mục khác vẫn giữ cài đặt của bạn, còn các bản giải nén cũ được tự động xóa.

## Khắc phục sự cố

<details>
<summary><b>"No GPU found that LiteMiner can use" (không tìm thấy GPU dùng được)</b></summary>

Cài driver mới nhất từ [NVIDIA](https://www.nvidia.com/Download/index.aspx) hoặc [AMD](https://www.amd.com/en/support). Với NVIDIA, Pearl cần Pascal (GTX 10) trở lên (sau hard fork: TITAN V, RTX 20 trở lên), Quantus cần Maxwell (GTX 900) trở lên. `LiteMiner --list-devices` cho biết trình đào thấy những GPU nào và mỗi GPU đào được coin nào.
</details>

<details>
<summary><b>Phần mềm diệt virus đã xóa LiteMiner</b></summary>

Hầu hết phần mềm diệt virus đánh dấu trình đào theo loại, chứ không phải vì một mối đe dọa cụ thể. Đối chiếu tệp với `SHA256SUMS.txt` và báo cáo VirusTotal trong mục [Tải về và tổng kiểm tra](#tải-về-và-tổng-kiểm-tra), sau đó thêm thư mục LiteMiner vào danh sách loại trừ. LiteMiner lần lượt thử giải nén các tệp chương trình vào thư mục `.liteminer-runtime-v2` trong `%TEMP%`, cạnh tệp EXE, rồi trong `%LOCALAPPDATA%`. Nếu vẫn không khởi động được, thông báo lỗi sẽ nêu các thư mục nó đã thử: hãy thêm cả các thư mục đó vào danh sách loại trừ hoặc cho phép chúng trong AppLocker.
</details>

<details>
<summary><b>"Already mining in another LiteMiner" (mã thoát 8)</b></summary>

Mỗi lúc chỉ một bản LiteMiner được dùng một GPU. Đóng bản kia (hoặc ứng dụng giao diện, vốn chạy trình đào riêng), hoặc giao cho mỗi bản các GPU riêng bằng `--devices`.
</details>

<details>
<summary><b>LiteMiner đang đào nhưng pool không hiển thị gì</b></summary>

Pool hiển thị worker mới sau share được chấp nhận đầu tiên 15-20 phút, và một card chậm có thể không có share nào trong 30 phút hoặc lâu hơn. Hãy mở đúng trang của ví hoặc tài khoản mà bạn đã nhập. Một số pool chấp nhận mọi chuỗi làm tên đăng nhập, nên lỗi gõ sai ví không làm việc đào dừng lại; nếu địa chỉ không giống địa chỉ của coin này, nhật ký sẽ báo. Nếu hoàn toàn không kết nối được, hãy kiểm tra cổng: `stratum+ssl://` dành cho cổng mã hóa, `stratum+tcp://` cho cổng không mã hóa, còn nếu không ghi gì thì LiteMiner tự xác định.
</details>

<details>
<summary><b>Lỗi TLS trên Linux tối giản hoặc trong container</b></summary>

Cài `ca-certificates`: LiteMiner xác minh chứng chỉ của pool bằng kho chứng chỉ của hệ thống và không đào qua kết nối chưa được xác minh.
</details>

<details>
<summary><b>Không bắt đầu đào trên HiveOS</b></summary>

Mở console bằng `miner` hoặc xem `/var/log/miner/custom/liteminer.log`; các tham số tạo từ Flight Sheet nằm trong `/hive/miners/custom/liteminer/liteminer.args`. Nguyên nhân thường gặp: Pool URL thuộc pool của coin khác (với pool đã biết, LiteMiner lấy coin từ địa chỉ); pool từ chối đăng nhập (kiểm tra ví hoặc tên đăng nhập `krx...`; đăng nhập bằng email cần `%WAL%/%WORKER_NAME%`); rig hết bộ nhớ (mỗi GPU cần khoảng 200 MB); bản cài hỏng sau lần tải thất bại (`/hive/miners/custom/custom-get <Installation URL> -f`); image HiveOS cũ (`hive-replace -s -y`). Pool hiển thị thống kê sau 15-20 phút kể từ khi bắt đầu; hashrate xuất hiện trước trên bảng điều khiển Hive và trong console `miner`. "Its mining kernel failed the startup check": hãy đặt lại hồ sơ ép xung (hồ sơ chỉnh cho thuật toán khác thường tính sai ở đây). Card chậm có thể mất 30 phút trở lên mới có một share (Pearl trên GTX 10 / P104-100): đừng đặt khởi động lại "không có share" của watchdog ngắn hơn mức đó. Card nóng sẽ chậm lại từ 85 C và tạm dừng ở 90 C, nên bảng điều khiển hiển thị thấp hơn hoặc 0: hãy để autofan của Hive làm mát card, hoặc thêm `--thermal off` vào Extra config nếu điều khiển quạt và nhiệt độ tới hạn của Hive đã bảo vệ rig.
</details>

<details>
<summary><b>Cập nhật như thế nào?</b></summary>

Trước tiên hãy thoát bản đang chạy: nhấp chuột phải vào biểu tượng LiteMiner cạnh đồng hồ và chọn *Thoát*, hoặc nhấn Ctrl+C trong terminal. Sau đó tải phiên bản mới và chạy. Ứng dụng lưu thiết lập trong thư mục người dùng của bạn nên không cần nhập lại gì. Nếu bạn đào bằng tập lệnh khởi động, hãy chép ví và các thiết lập khác từ tệp `start_LiteMiner_*` cũ sang tệp mới trước khi thay thế. Gói Linux: cài gói mới đè lên gói cũ.
</details>

<details>
<summary><b>Game bị giật khi đang đào</b></summary>

Chọn chế độ *Tự động* trong ứng dụng (`--background` trong dòng lệnh): nó nhường GPU cho game và tạm dừng khi game cần toàn bộ card. Chế độ *Chỉ khi máy tính không được dùng* (`--idle-only`) chỉ đào khi bạn không ngồi trước máy. Trên card AMD chạy Linux, chế độ *Tự động* chưa hoạt động: hãy dùng `--idle-only`.
</details>

## Hỗ trợ

Câu hỏi, báo lỗi và kết quả benchmark xin gửi về: [lmsupp@proton.me](mailto:lmsupp@proton.me).

Hoặc nhắn tin cho chúng tôi: Telegram [@liteminergpu](https://t.me/liteminergpu) · Discord [liteminer.support](https://discord.com/users/1572214196995624980)

Trước khi viết, hãy chạy `LiteMiner --list-devices` và đính kèm kết quả cùng với `logs/liteminer.log`.

## Giấy phép

LiteMiner được tải về và sử dụng miễn phí, kèm phí nhà phát triển 2% như đã nêu ở trên. Mã nguồn không được công bố.

Việc đào tiêu thụ điện: hãy theo dõi nhiệt độ, hóa đơn tiền điện và luật pháp nơi bạn sống. LiteMiner được cung cấp nguyên trạng, không kèm bất kỳ bảo đảm nào. Nghiêm cấm dịch ngược, sửa đổi và mọi hành vi tương tự đối với chương trình, trừ các thư viện bên thứ ba đi kèm. Cấm phân phối lại LiteMiner như một phần của các chương trình có thể gây hại cho máy tính (“virus”), cũng như trong mọi trường hợp khác vi phạm luật pháp nơi bạn sống. Cấm sử dụng LiteMiner trên những máy tính mà chủ sở hữu chưa cho phép bạn cài đặt và/hoặc sử dụng trình đào tiền mã hóa.
