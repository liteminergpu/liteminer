<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <b>Tiếng Việt</b></p>

<p align="center"><img src="assets/banner.png" width="880" alt="LiteMiner. Light, yet fast."></p>

<p align="center"><b>Cách đơn giản để đào Pearl (PRL) và Quantus (QTC) bằng GPU NVIDIA và AMD.</b></p>

<p align="center">
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/liteminergpu/liteminer?label=release&color=6b5bff"></a>
<a href="https://github.com/liteminergpu/liteminer/releases/latest"><img alt="Downloads" src="https://img.shields.io/github/downloads/liteminergpu/liteminer/total?label=downloads&logo=github"></a>
<a href="https://hub.docker.com/r/liteminer/liteminer"><img alt="Docker pulls" src="https://img.shields.io/docker/pulls/liteminer/liteminer?logo=docker&logoColor=white"></a>
<a href="#bắt-đầu-nhanh"><img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20HiveOS-0a7bbb"></a>
<a href="#gpu-và-hashrate"><img alt="GPUs" src="https://img.shields.io/badge/GPU-NVIDIA%20%7C%20AMD-76b900?logo=nvidia&logoColor=white"></a>
<a href="#coin-thuật-toán-và-phí-nhà-phát-triển"><img alt="Coins" src="https://img.shields.io/badge/coins-PRL%20%7C%20QTC-e8a33d"></a>
<a href="#coin-thuật-toán-và-phí-nhà-phát-triển"><img alt="Dev fee" src="https://img.shields.io/badge/dev%20fee-2%25-555555"></a>
<a href="https://www.virustotal.com/gui/file/bf030ef0766274f5fda61d354c392d3655ed438e714aa87b329009c9cde419ee"><img alt="VirusTotal" src="https://img.shields.io/badge/VirusTotal-report-394eff?logo=virustotal&logoColor=white"></a>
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
<p align="center"><img src="assets/gui-wizard-vi.png" width="49%" alt="Trợ lý thiết lập"> <img src="assets/gui-settings-vi.png" width="49%" alt="Cài đặt"></p>
</details>

## Điểm nổi bật

**1. Bắt đầu đào chỉ với vài cú nhấp chuột, không cần lục tìm tài liệu.** Giải nén, mở `LiteMiner-GUI` và trả lời vài câu hỏi đơn giản. Trợ lý thiết lập giải thích ví và pool là gì, chọn máy chủ pool gần nhất, kiểm tra địa chỉ của bạn và bắt đầu đào, kể cả khi bạn chưa từng đụng tới tiền mã hóa. Ứng dụng có sẵn 11 ngôn ngữ. Thích dòng lệnh hơn? Chính trình đào đó khởi động ở đó chỉ bằng một lệnh.

**2. Nhanh, với những con số trung thực.** Mỗi kiến trúc GPU có thiết lập dựng sẵn riêng, và với Pearl, trình đào còn có thể tinh chỉnh thêm cho chính card của bạn. Sau mỗi thay đổi, chúng tôi đo lại tốc độ trên GPU của mình và GPU thuê. [Bảng hashrate](#gpu-và-hashrate) cho thấy những gì LiteMiner thực sự đạt được trên từng card đã thử: chỉ có số đo thật, không ước tính và không làm tròn lên.

**3. Những tính năng bạn còn thiếu.** Đào coin đang mang lại nhiều tiền nhất và tự động chuyển khi coin kia trở nên có lợi hơn. Trình đào tự nhận ra khi bạn mở game hoặc dùng GPU vào việc khác, rồi giảm tải để không làm phiền bạn. Tạm dừng khi chạy bằng pin, chỉ chặn chế độ ngủ trong lúc đào, bảo vệ GPU khỏi quá nhiệt, tự phục hồi sau sự cố pool và mạng, và còn nhiều nữa. Mỗi tính năng đều được thiết lập chỉ bằng một cú nhấp.

Và vài điều bạn sẽ không bao giờ phải bận tâm:

- **Boost và Eco cho GPU, nếu bạn muốn.** LiteMiner có thể tự điều chỉnh card cho bạn: *Boost* tìm hashrate cao nhất, *Eco* tìm hashrate trên mỗi watt cao nhất, giúp card chạy mát và êm hơn. Thiết lập được thay đổi từng bước nhỏ, kết quả được kiểm tra, và khi có dấu hiệu sự cố đầu tiên LiteMiner lùi lại một bước. Giới hạn công suất và điện áp không bao giờ vượt giá trị xuất xưởng, và thiết lập của riêng bạn được khôi phục ngay khi việc đào tạm dừng hoặc dừng lại. Khi bạn chưa bật, thiết lập của card giữ nguyên, và undervolt hay giới hạn công suất từ công cụ của bạn vẫn hoạt động. Hiện dành cho GPU NVIDIA.
- **Ba chế độ đào:** *Tốc độ tối đa*; *Tự động*: chạy hết tốc độ khi GPU rảnh và nhường GPU khi bạn cần; *Chỉ khi máy tính không được dùng*.
- **Mỗi GPU một tiến trình.** Nếu một card gặp lỗi hoặc driver bị treo, chỉ card đó được khởi động lại chứ không phải cả máy đào.
- **Kết nối pool bền bỉ:** TLS có xác minh chứng chỉ, tự động chọn máy chủ gần nhất, tối đa tám pool dự phòng, TCP thường ở nơi TLS bị chặn, proxy SOCKS5 và DNS over HTTPS.
- **API cục bộ chỉ đọc** cho bảng điều khiển và script, cùng nhật ký dạng JSON khi cần.
- **Mỗi share đều được kiểm tra trên CPU** trước khi gửi, nên lỗi tính toán của GPU không bao giờ biến thành share bị từ chối.

## Bắt đầu nhanh

### Windows

1. [Tải bản phát hành mới nhất](https://github.com/liteminergpu/liteminer/releases/download/v0.9.2/LiteMiner-0.9.2-windows-x64-portable.zip) (`LiteMiner-0.9.2-windows-x64-portable.zip`).
2. Giải nén vào thư mục bất kỳ.
3. Mở **`LiteMiner-GUI.exe`**. Trợ lý thiết lập sẽ dẫn bạn qua các bước còn lại.

Hoặc chỉ tải [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.2/LiteMiner-GUI.exe): cùng ứng dụng máy tính trong một tệp, chạy ngay không cần giải nén.

Thích dòng lệnh hơn? Nhập ví của bạn (và pool, nếu bạn dùng pool khác) ở đầu tệp `start_LiteMiner_pearl.bat` hoặc `start_LiteMiner_quantus.bat` rồi chạy tệp đó, hoặc khởi động trình đào trực tiếp:

```bat
LiteMiner.exe -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
LiteMiner.exe -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1 --background
```

Hoặc tải về, giải nén và khởi động chỉ bằng một lệnh PowerShell:

```powershell
irm https://github.com/liteminergpu/liteminer/releases/download/v0.9.2/LiteMiner-0.9.2-windows-x64-portable.zip -OutFile LiteMiner.zip; Expand-Archive LiteMiner.zip .; .\LiteMiner-0.9.2-windows-x64\LiteMiner-GUI.exe
```

Yêu cầu: Windows 10 hoặc 11 (x64) và driver đồ họa mới nhất. Ứng dụng giao diện cần Windows 10 phiên bản 1809 trở lên; trình đào dòng lệnh (`LiteMiner.exe` và các tệp `.bat`) chạy trên mọi Windows 10 x64.

> [!TIP]
> Chưa có ví? Một [tài khoản Kryptex](https://www.kryptex.com/register?ref=b629c482) miễn phí dùng được cho cả hai coin: nhập tên người dùng (`krxXXXXXX`) vào ô ví, và Kryptex sẽ trả bằng BTC hoặc USDT tùy bạn chọn.

### Linux

Cách nhanh nhất: một lệnh duy nhất tải về, giải nén và bắt đầu đào. Thay `YOUR_WALLET` bằng ví của bạn (và pool, nếu bạn dùng pool khác):

Pearl:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v0.9.2/LiteMiner-0.9.2-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-0.9.2-linux-x64 && ./LiteMiner -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
```

Quantus:

```bash
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v0.9.2/LiteMiner-0.9.2-linux-x64-portable.tar.gz | tar -xz && cd LiteMiner-0.9.2-linux-x64 && ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w rig1
```

Cùng thư mục đó có ứng dụng giao diện: `./LiteMiner-GUI`.

Gói cho các bản phân phối khác nhau:

```bash
# Debian, Ubuntu, Linux Mint, Pop!_OS
wget https://github.com/liteminergpu/liteminer/releases/download/v0.9.2/liteminer_0.9.2_amd64.deb https://github.com/liteminergpu/liteminer/releases/download/v0.9.2/liteminer-gui_0.9.2_amd64.deb
sudo apt install ./liteminer_0.9.2_amd64.deb ./liteminer-gui_0.9.2_amd64.deb
```

```bash
# Fedora, RHEL, AlmaLinux, Rocky Linux (openSUSE: sudo zypper install ...)
sudo dnf install https://github.com/liteminergpu/liteminer/releases/download/v0.9.2/liteminer-0.9.2-1.x86_64.rpm https://github.com/liteminergpu/liteminer/releases/download/v0.9.2/liteminer-gui-0.9.2-1.x86_64.rpm
```

```bash
# Flatpak
wget https://github.com/liteminergpu/liteminer/releases/download/v0.9.2/LiteMiner-0.9.2.flatpak
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install --user ./LiteMiner-0.9.2.flatpak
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
| Installation URL | `https://github.com/liteminergpu/liteminer/releases/download/v0.9.2/liteminer-0.9.2.tar.gz` |
| Hash algorithm | `pearlhash` hoặc `quantus` |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` hoặc `%WAL%/%WORKER_NAME%` |
| Pool URL | `stratum+ssl://prl.kryptex.network:8048` (Pearl) hoặc `stratum+ssl://qtc.kryptex.network:8049` (Quantus) |
| Pass | `x` |
| Extra config arguments | không bắt buộc, ví dụ `--devices 0,2` hoặc `--thermal off` |

Áp dụng Flight Sheet cho máy đào. Mọi GPU đào dưới tên worker của bạn (thêm `--worker-per-gpu` vào Extra config arguments thì mỗi GPU là một worker riêng `<worker>_gpuN`), Hive hiển thị hashrate của từng GPU, còn thiết lập ép xung vẫn nằm trong hồ sơ OC của Hive: LiteMiner không bao giờ động tới. Nhật ký: `/var/log/miner/custom/liteminer.log`; console: lệnh `miner` trong shell của Hive. Chỉ Pool URL đầu tiên được dùng; với địa chỉ không có `stratum+ssl://` hay `stratum+tcp://`, TLS được tự động nhận biết. Extra config arguments có thể viết nhiều dòng.

### Docker và thuê GPU (Vast.ai, Clore.ai, RunPod và các dịch vụ GPU đám mây khác)

Docker cần máy chủ Linux (hoặc Windows có Docker Desktop và WSL 2) đã cài driver NVIDIA và [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html). Container chỉ hỗ trợ GPU NVIDIA.

```bash
docker run -d --name liteminer --gpus all --restart unless-stopped -v liteminer-data:/data \
  liteminer/liteminer:0.9.2 -a pearl -o stratum+ssl://prl.kryptex.network:8048 -u YOUR_WALLET -w rig1
docker logs -f liteminer
```

Thay cho tùy chọn, container cũng nhận các biến môi trường `LITEMINER_ALGORITHM`, `LITEMINER_POOL`, `LITEMINER_WALLET`, `LITEMINER_WORKER`, `LITEMINER_PASSWORD` và `LITEMINER_DEVICES`. Hãy giữ volume `/data`: nó lưu nhật ký và kết quả tinh chỉnh của từng GPU, nên khi khởi động lại không phải tinh chỉnh lại. `docker stop -t 60 liteminer` cho mỗi GPU hoàn tất phần việc hiện tại.

Trên dịch vụ GPU đám mây, chọn image `liteminer/liteminer:0.9.2` và đặt `LITEMINER_ALGORITHM`, `LITEMINER_POOL`, `LITEMINER_WALLET` trong biến môi trường của template. Hoặc dùng bất kỳ image Ubuntu nào có CUDA (ví dụ `nvidia/cuda:12.4.1-base-ubuntu22.04`) với script khởi động (on-start script) sau:

```bash
apt-get update && apt-get install -y --no-install-recommends ca-certificates curl
curl -fsSL https://github.com/liteminergpu/liteminer/releases/download/v0.9.2/LiteMiner-0.9.2-linux-x64-portable.tar.gz | tar -xz -C /opt
cd /opt/LiteMiner-0.9.2-linux-x64 && nohup ./LiteMiner -a quantus -o stratum+ssl://qtc.kryptex.network:8049 -u YOUR_WALLET -w cloud1 > /var/log/liteminer.log 2>&1 &
```

Tất cả GPU của instance sẽ cùng đào. Theo dõi nhật ký bằng `tail -f /var/log/liteminer.log`. Máy chủ thuê thường được thiết kế để chạy nóng: nếu nhà cung cấp kiểm soát nhiệt độ, `--thermal off` để việc đó cho họ.

## Tải về và tổng kiểm tra

Mọi tệp của bản 0.9.2 đều có trên [trang phát hành](https://github.com/liteminergpu/liteminer/releases/latest). Để đối chiếu tệp tải về với `SHA256SUMS.txt`, chạy `certutil -hashfile TỆP SHA256` trên Windows hoặc `sha256sum -c --ignore-missing SHA256SUMS.txt` trên Linux.

| Nền tảng | Tệp | Dung lượng | SHA-256 | Quét |
|---|---|---:|---|---|
| Windows x64 (bản di động) | [`LiteMiner-0.9.2-windows-x64-portable.zip`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.2/LiteMiner-0.9.2-windows-x64-portable.zip) | 120.2 MB | <sub>`bf030ef0766274f5fda61d354c392d3655ed438e714aa87b329009c9cde419ee`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/bf030ef0766274f5fda61d354c392d3655ed438e714aa87b329009c9cde419ee) |
| Windows x64 (chỉ ứng dụng máy tính) | [`LiteMiner-GUI.exe`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.2/LiteMiner-GUI.exe) | 134.3 MB | <sub>`a8cd9413173616acf4975d381a2ce0ee0a7187095556c3325aaa73c20eac0655`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/a8cd9413173616acf4975d381a2ce0ee0a7187095556c3325aaa73c20eac0655) |
| Linux x64 | [`LiteMiner-0.9.2-linux-x64-portable.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.2/LiteMiner-0.9.2-linux-x64-portable.tar.gz) | 116.3 MB | <sub>`28833647370a335009dff530559c47590442ed747511aa338b1ea1733a7f7961`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/28833647370a335009dff530559c47590442ed747511aa338b1ea1733a7f7961) |
| HiveOS | [`liteminer-0.9.2.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.2/liteminer-0.9.2.tar.gz) | 34.2 MB | <sub>`8ee6f00ba5630155ae2e7dd07ded976046618844f5ef255d616b94294a9318ff`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/8ee6f00ba5630155ae2e7dd07ded976046618844f5ef255d616b94294a9318ff) |
| Docker (build context) | [`LiteMiner-0.9.2-docker.tar.gz`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.2/LiteMiner-0.9.2-docker.tar.gz) | 34.2 MB | <sub>`614eda583453f8a0fa37cd2f050180d38c9e114ff639f4e707f29d0bae7d082f`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/614eda583453f8a0fa37cd2f050180d38c9e114ff639f4e707f29d0bae7d082f) |
| Debian / Ubuntu | [`liteminer_0.9.2_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.2/liteminer_0.9.2_amd64.deb) | 34.3 MB | <sub>`47eb799669477996d554de918ab689addea7a89c4f9c50c08187ce57e600049a`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/47eb799669477996d554de918ab689addea7a89c4f9c50c08187ce57e600049a) |
| Debian / Ubuntu | [`liteminer-gui_0.9.2_amd64.deb`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.2/liteminer-gui_0.9.2_amd64.deb) | 47.9 MB | <sub>`52bff966fd2ee7db93a1c87837f296ab47b31b51f93a300659a4028433cbdf63`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/52bff966fd2ee7db93a1c87837f296ab47b31b51f93a300659a4028433cbdf63) |
| Fedora / RHEL / openSUSE | [`liteminer-0.9.2-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.2/liteminer-0.9.2-1.x86_64.rpm) | 28.0 MB | <sub>`571ea09f754b8a969d2dbad2a3d0c21ee902a9b3715e4a96d7e1c4b7a88814a3`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/571ea09f754b8a969d2dbad2a3d0c21ee902a9b3715e4a96d7e1c4b7a88814a3) |
| Fedora / RHEL / openSUSE | [`liteminer-gui-0.9.2-1.x86_64.rpm`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.2/liteminer-gui-0.9.2-1.x86_64.rpm) | 32.9 MB | <sub>`303953ada08c68f80828aaabc604171c8eeb84466072a5765d2a5980ac2536af`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/303953ada08c68f80828aaabc604171c8eeb84466072a5765d2a5980ac2536af) |
| Flatpak (mọi bản phân phối) | [`LiteMiner-0.9.2.flatpak`](https://github.com/liteminergpu/liteminer/releases/download/v0.9.2/LiteMiner-0.9.2.flatpak) | 61.7 MB | <sub>`2d0b86490a12978840ebafcf6b8615c1e73e4f8af082349ffbcadbb029200385`</sub> | [VirusTotal](https://www.virustotal.com/gui/file/2d0b86490a12978840ebafcf6b8615c1e73e4f8af082349ffbcadbb029200385) |

> [!IMPORTANT]
> Phần mềm diệt virus đánh dấu gần như mọi trình đào là "chương trình có thể không mong muốn" hoặc "trình đào coin". Đây là một loại phần mềm, không phải một mối đe dọa cụ thể, vì vậy các báo cáo VirusTotal được dẫn công khai ở trên. Chỉ tải LiteMiner từ trang này và đối chiếu tổng kiểm tra. Nếu Windows Defender xóa tệp, hãy thêm thư mục LiteMiner vào danh sách loại trừ của nó. Smart App Control của Windows 11, nếu đang bật, sẽ chặn các chương trình không có chữ ký của nhà phát hành, kể cả LiteMiner, và không có nút "Vẫn chạy"; khi đó LiteMiner chỉ chạy được khi tắt tính năng này (Bảo mật Windows → Kiểm soát ứng dụng và trình duyệt).

## Coin, thuật toán và phí nhà phát triển

| Coin | Thuật toán | NVIDIA (CUDA) | AMD / Intel (OpenCL) | Devfee |
|---|---|---|---|---:|
| [Pearl (PRL)](https://pool.kryptex.com/prl) | Pearl (int8 MatMul PoW), `-a pearl` | Pascal (GTX 10) trở lên | có (chưa đo) | 2% |
| [Quantus (QTC)](https://pool.kryptex.com/qtc) | QPoW (Poseidon2), `-a quantus` | Maxwell (GTX 900) trở lên | có | 2% |

Chúng tôi thêm coin khi bạn yêu cầu hoặc khi coin đó trở nên đáng đào. Khi không có gì mới đáng thêm, chúng tôi không thêm cho dài danh sách mà làm các thuật toán hiện có chạy nhanh hơn trên GPU của bạn.

## Các pool được hỗ trợ

LiteMiner làm việc với mọi pool hỗ trợ giao thức Stratum của coin, qua TLS (`stratum+ssl://`, có xác minh chứng chỉ) hoặc TCP thường (`stratum+tcp://`). Các pool dưới đây được tích hợp sẵn trong ứng dụng: ứng dụng chọn máy chủ có độ trễ thấp nhất, giữ một khu vực khác làm dự phòng tự động và kiểm tra tên đăng nhập của bạn có đúng định dạng cho pool đó hay không.

| Pool | PRL | QTC | Đăng nhập | Máy chủ |
|---|---|---|---|---:|
| **[Kryptex](https://pool.kryptex.com/prl)**<br><sub>[đăng ký](https://www.kryptex.com/register?ref=b629c482)</sub> | `stratum+ssl://prl.kryptex.network:8048`<br><sub>TLS, TCP 7048</sub> | `stratum+ssl://qtc.kryptex.network:8049`<br><sub>TLS, TCP 7049</sub> | tài khoản Kryptex hoặc ví | 8 |
| **[PearlFortune](https://pearlfortune.org/)** | `stratum+ssl://global.pearlfortune.org:443`<br><sub>TLS, chứng chỉ cố định</sub> | - | địa chỉ ví | 1 |
| **[LuckyPool](https://pearl.luckypool.io/)** | `stratum+ssl://pearl-eu1.luckypool.io:3360`<br><sub>TLS, chứng chỉ cố định</sub> | `stratum+ssl://eu.lproute.com:5660`<br><sub>TLS, chứng chỉ cố định</sub> | địa chỉ ví | 19 |
| **[F2Pool](https://www.f2pool.com/coin/pearl)**<br><sub>[đăng ký](https://www.f2pool.com/user/signup)</sub> | `stratum+tcp://pearl.f2pool.com:5500`<br><sub>chỉ TCP</sub> | `stratum+tcp://qtc.f2pool.com:4500`<br><sub>chỉ TCP</sub> | tên tài khoản pool | 1 |
| **[HeroMiners](https://pearl.herominers.com/)** | `stratum+ssl://de.pearl.herominers.com:1200`<br><sub>TLS</sub> | `stratum+ssl://de.quantus.herominers.com:1155`<br><sub>TLS</sub> | địa chỉ ví | 15 |
| **[2Miners](https://2miners.com/prl-mining-pool)** | `stratum+ssl://prl.2miners.com:11818`<br><sub>TLS, TCP 1818</sub> | `stratum+ssl://qtc.2miners.com:13636`<br><sub>TLS, TCP 3636</sub> | địa chỉ ví | 3 |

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
| `-a`, `--algorithm` `ALGORITHM` | `pearl` (mặc định), `quantus` / `qpow` / `qtc` |
| `--config` `CONFIG` | tệp cấu hình JSON (mặc định: `miner.json` cho Pearl, `quantus.json` cho Quantus) |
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
| `--idle-seconds` `IDLE_SECONDS` | số giây không có thao tác bàn phím, chuột trước khi bắt đầu đào (10..86400, mặc định 120); bật `--idle-only` |
| `--no-load-pause` | không tạm dừng khi chương trình khác dùng GPU nhiều mà tiếp tục đào ở mức thấp nhất; bật `--background` nếu không có `--idle-only` |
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
| `--gui` | mở ứng dụng giao diện (trên Windows cũng có thể dùng `LiteMiner-GUI.exe`) |
| `--init` | tạo các cấu hình mẫu `miner.example.json` và `quantus.example.json` trong thư mục hiện tại |
| `--runtime-info` | hiển thị thư mục chứa các tệp đã giải nén của chương trình |
| `--verify-package` | kiểm tra mọi tệp của chương trình theo tổng kiểm tra tích hợp |

Ví dụ thường dùng:

```bash
LiteMiner --list-devices                                # LiteMiner thấy những GPU nào và mỗi GPU đào được coin nào
LiteMiner -a quantus ... --devices 0,2                  # chỉ đào trên GPU 0 và 2 (mỗi GPU một worker)
LiteMiner -a pearl ... --background                     # chế độ tự động: nhường cho game và các chương trình GPU khác
LiteMiner -a pearl ... --idle-only --idle-seconds 300   # chỉ đào sau 5 phút không dùng bàn phím và chuột
LiteMiner -a quantus ... --thermal-gpu gpu1=78:86:72    # giới hạn nhiệt độ riêng cho một card
LiteMiner -B -a pearl --benchmark-seconds 300           # benchmark 5 phút, không cần ví
```

## Thống kê và nhật ký

**Console.** Cứ 30 giây trình đào in một bảng gồm tốc độ, nhiệt độ, quạt, công suất, hiệu suất, số share được chấp nhận và bị từ chối cùng trạng thái của từng GPU; giữa các bảng là một dòng cho mỗi sự kiện (việc mới, share, kết nối lại, bảo vệ nhiệt). Với `--log-format json`, console in mỗi dòng một bản ghi JSON, sẵn sàng cho `jq` hoặc trình thu thập nhật ký.

**Tệp nhật ký.** `logs/liteminer.log`, nằm trong thư mục dữ liệu chạy riêng của người dùng. Tệp được xoay vòng khi đạt 10 MB và giữ lại ba tệp. `--log-file` đổi vị trí, `--no-log-file` tắt tệp nhật ký.
Khi chạy song song trong cùng thư mục, mỗi bản chạy dùng một tệp nhật ký mặc định riêng (`liteminer.log`, `liteminer-2.log`, v.v.).

**API cục bộ.** Một API JSON nhỏ, chỉ đọc, tại `127.0.0.1:4280`. Ứng dụng giao diện dùng API này, và script cũng như bảng điều khiển của bạn cũng dùng được:

Nếu cổng mặc định của CLI đang được dùng, chương trình chọn một cổng trống và ghi URL thực tế vào nhật ký. Dùng `--api-port` để cố định cổng.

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
{"api_version":1,"product":"LiteMiner","version":"0.9.2","algorithm":"quantus","uptime_seconds":180.4,
 "health":"ok","devices":1,"device_states":{"mining":1},"rate":518.6,"unit":"MH/s","rate_window_seconds":60,
 "shares":{"accepted":2,"rejected":0,"submitted":2,"lost_unacknowledged":0,"discarded_stale":0,"verification_rejected":0,"pending":0},
 "max_temperature_c":64,"power_w":196.0,"pools":["qtc.kryptex.network:8049"]}
```

API chỉ lắng nghe trên giao diện loopback (`--api-bind` nhận `127.0.0.1`, `::1` hoặc `localhost`), kiểm tra header `Host` để chặn DNS rebinding và không bao giờ trả về ví, mật khẩu hay bất kỳ giá trị cấu hình nào. **API cố ý không có endpoint điều khiển:** không gì trên mạng có thể dừng, cấu hình lại hay chuyển hướng trình đào của bạn. Để dừng trình đào từ script, dùng `--stop-file ĐƯỜNG_DẪN` (ngay khi tệp xuất hiện, mỗi GPU hoàn tất phần việc hiện tại rồi trình đào thoát) hoặc gửi Ctrl+C / SIGINT.

**HiveOS** nhận hashrate của từng GPU (khớp theo bus PCI) qua thống kê chuẩn dành cho trình đào tùy chỉnh; nhiệt độ và quạt do Hive tự đọc.

## GPU và hashrate

Kết quả thật của LiteMiner 0.9.2 và các bản dựng gần đây trên 70 mẫu GPU. Dấu `?` nghĩa là chúng tôi chưa đo tổ hợp đó, không phải là nó không chạy được.

#### GeForce và TITAN

| GPU | PRL, TH/s | QTC, MH/s | Lần thử gần nhất |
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

#### Card chuyên đào (CMP, P104)

| GPU | PRL, TH/s | QTC, MH/s | Lần thử gần nhất |
|---|---:|---:|---|
| CMP 90HX | 65.4 | 345.5 | 2026-12 |
| CMP 70HX | 55.2 | 211.8 | 2026-11 |
| CMP 50HX | 43.9 | 371.5 | 2026-11 |
| CMP 40HX | 55.2 | 250.8 | 2026-11 |
| CMP 30HX | 1.16 | 159.0 | 2026-11 |
| P104-100 | 6.17 | 50.2 | 2026-11 |

#### Máy trạm và trung tâm dữ liệu

| GPU | PRL, TH/s | QTC, MH/s | Lần thử gần nhất |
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

| GPU | PRL, TH/s | QTC, MH/s | Lần thử gần nhất |
|---|---:|---:|---|
| RX 9070 XT | 137.7 | 293.2 | 2026-11 |
| RX 9060 XT | 70.7 | 160.3 | 2026-11 |
| RX 7900 XT | 48.0 | 334.3 | 2026-11 |
| RX 7900 XTX | 59.6 | 396.4 | 2026-11 |
| RX 7800 XT | 31.8 | 235.2 | 2026-11 |

Card của bạn không có trong bảng, hoặc chậm hơn ở đây? Chạy `LiteMiner -B` (mặc định 15 phút) và gửi kết quả tới [lmsupp@proton.me](mailto:lmsupp@proton.me).

## LiteMiner lưu tệp ở đâu

| Nội dung | Windows | Linux |
|---|---|---|
| Cài đặt của ứng dụng giao diện | `%LOCALAPPDATA%\LiteMiner\data` | `~/.local/share/liteminer` |
| Cấu hình của trình đào dòng lệnh | `miner.json` và `quantus.json` trong thư mục hiện tại | tương tự; với các gói cài đặt là `~/.local/share/liteminer` |
| Nhật ký | `%LOCALAPPDATA%\LiteMiner\runtime\logs\liteminer.log` | `~/.cache/LiteMiner/runtime/logs/liteminer.log` |

Chương trình là bản di động: mỗi tệp EXE chứa mọi thứ cần thiết và tự kiểm tra tệp của mình mỗi lần khởi động. Phiên bản mới giải nén vào thư mục khác vẫn giữ cài đặt của bạn, còn các bản giải nén cũ được tự động xóa.

## Khắc phục sự cố

<details>
<summary><b>"No GPU found that LiteMiner can use" (không tìm thấy GPU dùng được)</b></summary>

Cài driver mới nhất từ [NVIDIA](https://www.nvidia.com/Download/index.aspx) hoặc [AMD](https://www.amd.com/en/support). Với NVIDIA, Pearl cần Pascal (GTX 10) trở lên, Quantus cần Maxwell (GTX 900) trở lên. `LiteMiner --list-devices` cho biết trình đào thấy những GPU nào và mỗi GPU đào được coin nào.
</details>

<details>
<summary><b>Phần mềm diệt virus đã xóa LiteMiner</b></summary>

Hầu hết phần mềm diệt virus đánh dấu trình đào theo loại, chứ không phải vì một mối đe dọa cụ thể. Đối chiếu tệp với `SHA256SUMS.txt` và báo cáo VirusTotal trong mục [Tải về và tổng kiểm tra](#tải-về-và-tổng-kiểm-tra), sau đó thêm thư mục LiteMiner vào danh sách loại trừ. LiteMiner lần lượt thử giải nén các tệp chương trình vào thư mục `.liteminer-runtime-v2` trong `%TEMP%`, cạnh tệp EXE, rồi trong `%LOCALAPPDATA%`. Nếu vẫn không khởi động được, thông báo lỗi sẽ nêu các thư mục nó đã thử: hãy thêm cả các thư mục đó vào danh sách loại trừ hoặc cho phép chúng trong AppLocker.
</details>

<details>
<summary><b>"Another LiteMiner is already mining on this GPU" (mã thoát 8)</b></summary>

Mỗi lúc chỉ một bản LiteMiner được dùng một GPU. Đóng bản kia (hoặc ứng dụng giao diện, vốn chạy trình đào riêng), hoặc giao cho mỗi bản các GPU riêng bằng `--devices`.
</details>

<details>
<summary><b>Lỗi TLS trên Linux tối giản hoặc trong container</b></summary>

Cài `ca-certificates`: LiteMiner xác minh chứng chỉ của pool bằng kho chứng chỉ của hệ thống và không đào qua kết nối chưa được xác minh.
</details>

<details>
<summary><b>Không bắt đầu đào trên HiveOS</b></summary>

Mở console bằng `miner` hoặc xem `/var/log/miner/custom/liteminer.log`; các tham số tạo từ Flight Sheet nằm trong `/hive/miners/custom/liteminer/liteminer.args`. Nguyên nhân thường gặp: Pool URL thuộc pool của coin khác (với pool đã biết, LiteMiner lấy coin từ địa chỉ); pool từ chối đăng nhập (kiểm tra ví hoặc tên đăng nhập `krx...`; đăng nhập bằng email cần `%WAL%/%WORKER_NAME%`); rig hết bộ nhớ (mỗi GPU cần khoảng 200 MB cho Pearl và 300 MB cho Quantus); bản cài hỏng sau lần tải thất bại (`/hive/miners/custom/custom-get <Installation URL> -f`); image HiveOS cũ (`hive-replace -s -y`). Pool hiển thị thống kê sau 15-20 phút kể từ khi bắt đầu; hashrate xuất hiện trước trên bảng điều khiển Hive và trong console `miner`. "Its mining kernel failed the startup check": hãy đặt lại hồ sơ ép xung (hồ sơ chỉnh cho thuật toán khác thường tính sai ở đây). Card chậm có thể mất 30 phút trở lên mới có một share (Pearl trên GTX 10 / P104-100): đừng đặt khởi động lại "không có share" của watchdog ngắn hơn mức đó. Card nóng sẽ chậm lại từ 85 C và tạm dừng ở 90 C, nên bảng điều khiển hiển thị thấp hơn hoặc 0: hãy để autofan của Hive làm mát card, hoặc thêm `--thermal off` vào Extra config nếu điều khiển quạt và nhiệt độ tới hạn của Hive đã bảo vệ rig.
</details>

<details>
<summary><b>Game bị giật khi đang đào</b></summary>

Chọn chế độ *Tự động* trong ứng dụng (`--background` trong dòng lệnh): nó nhường GPU cho game và tạm dừng khi game cần toàn bộ card. Chế độ *Chỉ khi máy tính không được dùng* (`--idle-only`) chỉ đào khi bạn không ngồi trước máy.
</details>

## Hỗ trợ

Câu hỏi, báo lỗi và kết quả benchmark xin gửi về: [lmsupp@proton.me](mailto:lmsupp@proton.me).

Hoặc nhắn tin cho chúng tôi: Telegram [@liteminergpu](https://t.me/liteminergpu) · Discord [liteminer.support](https://discord.com/users/1572214196995624980)

Trước khi viết, hãy chạy `LiteMiner --list-devices` và đính kèm kết quả cùng với `logs/liteminer.log`.

## Giấy phép

LiteMiner được tải về và sử dụng miễn phí, kèm phí nhà phát triển 2% như đã nêu ở trên. Mã nguồn không được công bố.

Việc đào tiêu thụ điện: hãy theo dõi nhiệt độ, hóa đơn tiền điện và luật pháp nơi bạn sống. LiteMiner được cung cấp nguyên trạng, không kèm bất kỳ bảo đảm nào. Nghiêm cấm dịch ngược, sửa đổi và mọi hành vi tương tự đối với chương trình, trừ các thư viện bên thứ ba đi kèm. Cấm phân phối lại LiteMiner như một phần của các chương trình có thể gây hại cho máy tính (“virus”), cũng như trong mọi trường hợp khác vi phạm luật pháp nơi bạn sống. Cấm sử dụng LiteMiner trên những máy tính mà chủ sở hữu chưa cho phép bạn cài đặt và/hoặc sử dụng trình đào tiền mã hóa.
