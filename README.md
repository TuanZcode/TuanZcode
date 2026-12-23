# SBPIPE — Character Device với Ring Buffer và Đồng bộ hóa

<p align="center">
  <strong>TRƯỜNG ĐẠI HỌC CÔNG NGHỆ – ĐHQGHN</strong><br>
  <strong>KHOA ĐIỆN TỬ VIỄN THÔNG</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Linux%20Kernel-blue?style=flat-square">
  <img src="https://img.shields.io/badge/Architecture-ARM64-green?style=flat-square">
  <img src="https://img.shields.io/badge/Kernel-7.0.0-orange?style=flat-square">
  <img src="https://img.shields.io/badge/Test%20Cases-16-success?style=flat-square">
  <img src="https://img.shields.io/badge/Language-C-informational?style=flat-square">
</p>

<p align="center">
  **Đồ án học phần: LẬP TRÌNH ĐIỀU KHIỂN THIẾT BỊ**
</p>

<p align="center">
  **Sinh viên thực hiện:** Quách Thanh Tuấn<br>
  **Mã sinh viên:** 23020878<br>
  **Lớp học phần:** ELT3297_1<br>
  **Học kỳ:** I – Năm học 2026–2027
</p>

---

## 📑 MỤC LỤC TỔNG QUÁT

| STT | Nội dung | Truy cập |
|:---:|---|:---:|
| 01 | [Giới thiệu đề tài](#-1-giới-thiệu-đề-tài) | Nhấn vào |
| 02 | [Mục tiêu thực hiện](#-2-mục-tiêu-thực-hiện) | Nhấn vào |
| 03 | [Kiến trúc và nguyên lý hoạt động](#-3-kiến-trúc-và-nguyên-lý-hoạt-động) | Nhấn vào |
| 04 | [Các chức năng chính](#-4-các-chức-năng-chính) | Nhấn vào |
| 05 | [Môi trường phát triển và kiểm thử](#-5-môi-trường-phát-triển-và-kiểm-thử) | Nhấn vào |
| 06 | [Cấu trúc thư mục dự án](#-6-cấu-trúc-thư-mục-dự-án) | Nhấn vào |
| 07 | [Cài đặt và biên dịch](#-7-cài-đặt-và-biên-dịch) | Nhấn vào |
| 08 | [Khởi chạy QEMU và kết nối thư mục](#-8-khởi-chạy-qemu-và-kết-nối-thư-mục) | Nhấn vào |
| 09 | [Chạy bộ kiểm thử tự động](#-9-chạy-bộ-kiểm-thử-tự-động) | Nhấn vào |
| 10 | [Kiểm thử các phiên bản lỗi](#-10-kiểm-thử-các-phiên-bản-lỗi) | Nhấn vào |
| 11 | [Kiểm thử dung lượng Ring Buffer](#-11-kiểm-thử-dung-lượng-ring-buffer) | Nhấn vào |
| 12 | [Kết quả thực nghiệm](#-12-kết-quả-thực-nghiệm) | Nhấn vào |
| 13 | [Log kiểm thử](#-13-log-kiểm-thử) | Nhấn vào |
| 14 | [Xử lý lỗi thường gặp](#-14-xử-lý-lỗi-thường-gặp) | Nhấn vào |
| 15 | [Hạn chế và hướng phát triển](#-15-hạn-chế-và-hướng-phát-triển) | Nhấn vào |
| 16 | [Tài liệu tham khảo](#-16-tài-liệu-tham-khảo) | Nhấn vào |

### ⚡ Truy cập nhanh

- [Chạy toàn bộ 16 test case](#chạy-toàn-bộ-16-test-case)
- [Chạy kiểm thử phiên bản nolock](#kiểm-thử-các-phiên-bản-lỗi)
- [Chạy kiểm thử phiên bản sleep_lock](#kiểm-thử-các-phiên-bản-lỗi)
- [Kiểm tra kết quả TC-01 đến TC-16](#-12-kết-quả-thực-nghiệm)
- [Kiểm tra log thực nghiệm](#-13-log-kiểm-thử)
- [Kiểm thử dung lượng bộ đệm](#-11-kiểm-thử-dung-lượng-ring-buffer)

---

## 📌 1. GIỚI THIỆU ĐỀ TÀI

SBPIPE là một Linux Character Device Driver được xây dựng nhằm tìm hiểu cơ chế lập trình điều khiển thiết bị trong nhân Linux.

Driver cung cấp hai thiết bị ký tự độc lập:

- `/dev/sbpipe0`
- `/dev/sbpipe1`

Mỗi thiết bị sử dụng một Ring Buffer riêng để lưu trữ dữ liệu. Các tiến trình có thể thực hiện thao tác đọc và ghi thông qua giao diện file thông thường của Linux.

Để bảo đảm an toàn khi nhiều tiến trình cùng truy cập, driver sử dụng Mutex và Wait Queue để đồng bộ hóa các thao tác đọc, ghi và chờ dữ liệu.

Dự án được biên dịch và kiểm thử trên môi trường QEMU ARM64 chạy Debian GNU/Linux 12 với Linux Kernel 7.0.0.

**Repository:**  
https://github.com/TuanZcode/QuachThanhTuan_23020878_LTDKTB

---

## 🎯 2. MỤC TIÊU THỰC HIỆN

Các mục tiêu chính của đề tài:

1. Tìm hiểu cấu trúc và nguyên lý hoạt động của Linux Character Device Driver.
2. Xây dựng driver hỗ trợ nhiều thiết bị ký tự độc lập.
3. Cài đặt Ring Buffer để lưu trữ dữ liệu theo cơ chế FIFO.
4. Sử dụng Mutex để bảo vệ dữ liệu khi có nhiều tiến trình truy cập đồng thời.
5. Sử dụng Wait Queue để triển khai cơ chế đọc và ghi có chờ.
6. Hỗ trợ các chế độ Blocking và Non-blocking I/O.
7. Triển khai giao diện `poll()` để theo dõi trạng thái thiết bị.
8. Xây dựng bộ kiểm thử tự động gồm 16 test case.
9. Thử nghiệm các phiên bản driver có chủ đích chứa lỗi đồng bộ hóa.

---

## ⚙️ 3. KIẾN TRÚC VÀ NGUYÊN LÝ HOẠT ĐỘNG

### 3.1. Kiến trúc tổng thể

Hệ thống được tổ chức thành các thành phần:

- **User Space:** Các chương trình ứng dụng thực hiện đọc và ghi dữ liệu.
- **Character Device Interface:** Cung cấp giao diện `/dev/sbpipe0` và `/dev/sbpipe1`.
- **SBPIPE Driver:** Xử lý các thao tác `open()`, `read()`, `write()`, `poll()` và `release()`.
- **Ring Buffer:** Lưu trữ dữ liệu trung gian.
- **Synchronization:** Sử dụng Mutex và Wait Queue để đồng bộ hóa truy cập.

### 3.2. Ring Buffer

Mỗi thiết bị sở hữu một Ring Buffer độc lập với dung lượng mặc định 4096 byte.

Ring Buffer sử dụng hai chỉ số:

- `head`: Vị trí ghi dữ liệu tiếp theo.
- `tail`: Vị trí đọc dữ liệu tiếp theo.

Dữ liệu được xử lý theo nguyên tắc FIFO (First In, First Out).

Khi chỉ số đạt cuối vùng nhớ, nó quay trở lại vị trí đầu tiên, tạo thành bộ đệm vòng.

### 3.3. Cơ chế đồng bộ hóa

**Mutex**

Mutex bảo vệ các thao tác truy cập và cập nhật trạng thái Ring Buffer, tránh Race Condition khi nhiều tiến trình đọc và ghi đồng thời.

**Wait Queue**

Wait Queue được sử dụng để xử lý các trường hợp:

- Tiến trình đọc phải chờ khi bộ đệm đang rỗng.
- Tiến trình ghi phải chờ khi bộ đệm đã đầy.
- Tiến trình được đánh thức khi trạng thái bộ đệm thay đổi.

### 3.4. Luồng hoạt động

1. Tiến trình mở thiết bị bằng `open()`.
2. Driver xác định thiết bị tương ứng.
3. Tiến trình ghi dữ liệu thông qua `write()`.
4. Dữ liệu được đưa vào Ring Buffer.
5. Wait Queue đánh thức tiến trình đang chờ đọc.
6. Tiến trình đọc dữ liệu thông qua `read()`.
7. Khi dữ liệu được lấy ra, vùng đệm được giải phóng.
8. Tiến trình ghi đang chờ có thể tiếp tục hoạt động.
9. Khi đóng thiết bị, driver xử lý trạng thái file và tài nguyên liên quan.

---

## 🔧 4. CÁC CHỨC NĂNG CHÍNH

| Chức năng | Mô tả |
|---|---|
| Character Device | Cung cấp hai thiết bị ký tự độc lập |
| Ring Buffer | Lưu trữ dữ liệu theo FIFO |
| `open()` | Mở thiết bị |
| `read()` | Đọc dữ liệu từ bộ đệm |
| `write()` | Ghi dữ liệu vào bộ đệm |
| `release()` | Đóng thiết bị |
| Blocking I/O | Chờ khi bộ đệm rỗng hoặc đầy |
| Non-blocking I/O | Trả về ngay khi không thể thực hiện thao tác |
| `poll()` | Theo dõi khả năng đọc và ghi |
| Mutex | Bảo vệ dữ liệu khi truy cập đồng thời |
| Wait Queue | Đồng bộ hóa các tiến trình đang chờ |
| EOF | Xử lý trạng thái kết thúc dữ liệu khi không còn writer |

Driver sử dụng `stream_open()` để thiết lập cơ chế truy cập dạng luồng, không hỗ trợ truy cập dữ liệu theo vị trí.

---

## 💻 5. MÔI TRƯỜNG PHÁT TRIỂN VÀ KIỂM THỬ

| Thành phần | Thông số |
|---|---|
| Hệ điều hành máy chủ | Windows 11 |
| Môi trường Linux | WSL2 Ubuntu |
| Kiến trúc máy chủ | x86_64 |
| Công cụ ảo hóa | QEMU 10.2.1 |
| Machine | `virt` |
| CPU giả lập | Cortex-A57 |
| Số CPU | 4 vCPU |
| RAM cấp phát | 2048 MB |
| Tăng tốc | TCG |
| Hệ điều hành máy ảo | Debian GNU/Linux 12 |
| Kiến trúc máy ảo | ARM64 (aarch64) |
| Linux Kernel | 7.0.0 |
| Cross Compiler | aarch64-linux-gnu-gcc |
| Phiên bản Cross Compiler | 15.2.0 |
| Giao thức chia sẻ thư mục | Virtio 9p |
| Phiên bản giao thức | 9p2000.L |
| Dung lượng Ring Buffer mặc định | 4096 byte/thiết bị |
| Số thiết bị | 2 |

---

## 📁 6. CẤU TRÚC THƯ MỤC DỰ ÁN

```text
QuachThanhTuan_23020878_LTDKTB/
│
├── driver/
│   ├── sbpipe.c
│   └── Makefile
│
├── tests/
│   └── test_sbpipe.c
│
├── scripts/
│   ├── run_qemu.sh
│   └── demo_bugs.sh
│
├── docs/
│   └── TEST_CASES.md
│
├── logs/
│
├── run_tests.sh
├── run_capacity_test.sh
├── Makefile
└── README.md
```

### Mô tả các thành phần

| Tệp/thư mục | Chức năng |
|---|---|
| `driver/sbpipe.c` | Mã nguồn Linux Character Device Driver |
| `driver/Makefile` | Biên dịch Kernel Module |
| `tests/test_sbpipe.c` | Chương trình kiểm thử chức năng |
| `scripts/run_qemu.sh` | Khởi chạy máy ảo QEMU |
| `scripts/demo_bugs.sh` | Trình diễn các phiên bản driver có lỗi |
| `docs/TEST_CASES.md` | Mô tả chi tiết các test case |
| `logs/` | Lưu kết quả và log kiểm thử |
| `run_tests.sh` | Tự động thực hiện bộ kiểm thử chính |
| `run_capacity_test.sh` | Kiểm thử dung lượng Ring Buffer |
| `Makefile` | Các mục tiêu biên dịch của dự án |

---

## 🛠️ 7. CÀI ĐẶT VÀ BIÊN DỊCH

### 7.1. Clone repository

```bash
git clone https://github.com/TuanZcode/QuachThanhTuan_23020878_LTDKTB.git
```

### 7.2. Truy cập thư mục dự án

```bash
cd QuachThanhTuan_23020878_LTDKTB
```

### 7.3. Cài đặt các công cụ cần thiết trên Ubuntu WSL2

```bash
sudo apt update
```

```bash
sudo apt install -y build-essential gcc make git qemu-system-arm gcc-aarch64-linux-gnu
```

### 7.4. Biên dịch Kernel Module

Sử dụng Kernel Source Linux 7.0 đã được chuẩn bị trong môi trường WSL2.

```bash
make prebuilt-all KDIR=$HOME/linux-7.0 ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-
```

Sau khi biên dịch thành công, các Kernel Module được tạo ra để sử dụng trong môi trường QEMU.

---

## 🖥️ 8. KHỞI CHẠY QEMU VÀ KẾT NỐI THƯ MỤC

### 8.1. Khởi chạy máy ảo

Từ thư mục dự án trên WSL2, thực hiện:

```bash
sudo ./scripts/run_qemu.sh
```

Máy ảo khởi động Debian GNU/Linux 12 trên kiến trúc ARM64.

Đăng nhập bằng tài khoản đã được cấu hình trong máy ảo.

### 8.2. Kết nối thư mục dự án qua Virtio 9p

Trong máy ảo Debian, tạo thư mục mount:

```bash
sudo mkdir -p /mnt/host
```

Mount thư mục chia sẻ:

```bash
sudo mount -t 9p -o trans=virtio,version=9p2000.L hostshare /mnt/host
```

### 8.3. Truy cập mã nguồn

Nếu thư mục dự án nằm bên trong thư mục chia sẻ:

```bash
cd /mnt/host/QuachThanhTuan_23020878_LTDKTB
```

Nếu thư mục dự án được mount trực tiếp vào `/mnt/host`:

```bash
cd /mnt/host
```

### 8.4. Biên dịch chương trình kiểm thử

```bash
gcc -Wall -Wextra -O2 -pthread tests/test_sbpipe.c -o tests/test_sbpipe
```

---

## 🧪 9. CHẠY BỘ KIỂM THỬ TỰ ĐỘNG

### 9.1. Tổng quan

Dự án xây dựng bộ kiểm thử tự động gồm **16 test case**, từ TC-01 đến TC-16.

Script `run_tests.sh` chịu trách nhiệm điều phối quá trình kiểm thử, bao gồm quản lý vòng đời nạp và gỡ Kernel Module. Người dùng không cần tự thực hiện `insmod` hoặc `rmmod` trong quy trình kiểm thử thông thường.

### 9.2. Chạy toàn bộ 16 test case

<a id="chạy-toàn-bộ-16-test-case"></a>

```bash
sudo ./run_tests.sh --no-build
```

Tùy chọn `--no-build` sử dụng các tệp đã được biên dịch sẵn, không thực hiện lại bước build.

### 9.3. Các tùy chọn kiểm thử

**Chạy chế độ nhanh:**

```bash
sudo ./run_tests.sh --quick
```

**Chạy với thời gian stress tùy chỉnh:**

```bash
sudo ./run_tests.sh --stress-secs=30
```

**Chạy bộ kiểm thử bằng các tệp đã biên dịch:**

```bash
sudo ./run_tests.sh --no-build
```

Thời gian stress mặc định của bộ kiểm thử là 65 giây.

### 9.4. Danh sách 16 test case

| Test case | Nội dung kiểm thử |
|---|---|
| TC-01 | Kiểm tra thiết bị và thao tác mở |
| TC-02 | Kiểm tra đọc và ghi dữ liệu |
| TC-03 | Kiểm tra tính độc lập và FIFO |
| TC-04 | Kiểm tra Blocking Read |
| TC-05 | Kiểm tra Blocking Write |
| TC-06 | Kiểm tra EOF |
| TC-07 | Kiểm tra trạng thái bộ đệm đầy |
| TC-08 | Kiểm tra Atomic Write và tính toàn vẹn dữ liệu |
| TC-09 | Kiểm tra Non-blocking I/O |
| TC-10 | Kiểm tra xử lý tín hiệu |
| TC-11 | Kiểm tra lỗi truy cập bộ nhớ EFAULT |
| TC-12 | Kiểm tra giao diện poll |
| TC-13 | Kiểm tra tham chiếu module và giải phóng tài nguyên |
| TC-14 | Kiểm thử đồng thời kéo dài |
| TC-15 | Kiểm tra nhiều kích thước gói dữ liệu |
| TC-16 | Kiểm tra cảnh báo và lỗi Kernel |

Chi tiết từng trường hợp kiểm thử được trình bày trong `docs/TEST_CASES.md`.

---

## 🐛 10. KIỂM THỬ CÁC PHIÊN BẢN LỖI

### 10.1. Mục đích

Ngoài phiên bản driver hoạt động bình thường, dự án xây dựng hai phiên bản có chủ đích chứa lỗi để đánh giá khả năng phát hiện lỗi đồng bộ hóa.

### 10.2. Phiên bản nolock

Phiên bản `nolock` loại bỏ cơ chế bảo vệ Mutex tại các vị trí cần đồng bộ hóa.

Hậu quả có thể xảy ra:

- Race Condition khi nhiều tiến trình truy cập đồng thời.
- Dữ liệu đọc và ghi không nhất quán.
- Mất dữ liệu hoặc sai lệch dữ liệu.
- Không bảo đảm tính toàn vẹn của Ring Buffer.

### 10.3. Phiên bản sleep_lock

Phiên bản `sleep_lock` tạo tình huống tiến trình phải ngủ trong khi vẫn giữ Mutex.

Hậu quả có thể xảy ra:

- Tiến trình khác không thể lấy được Mutex.
- Hoạt động đọc và ghi có thể bị đình trệ.
- Có nguy cơ gây Deadlock hoặc tình trạng chờ kéo dài.

### 10.4. Chạy chương trình trình diễn lỗi

```bash
sudo ./scripts/demo_bugs.sh --no-build
```

Script sử dụng các phiên bản Kernel Module lỗi đã được biên dịch sẵn và chương trình kiểm thử để trình diễn những vấn đề đồng bộ hóa.

---

## 📊 11. KIỂM THỬ DUNG LƯỢNG RING BUFFER

### 11.1. Mục đích

Ngoài bộ kiểm thử chính gồm 16 test case, dự án cung cấp script riêng để kiểm tra khả năng hoạt động của Ring Buffer với các mức dung lượng khác nhau.

Phần kiểm thử này độc lập với `run_tests.sh` và không được tính vào tổng số 16 test case.

### 11.2. Thực hiện kiểm thử

**Kiểm thử dung lượng 512 byte:**

```bash
sudo ./run_capacity_test.sh 512
```

**Kiểm thử dung lượng 1024 byte:**

```bash
sudo ./run_capacity_test.sh 1024
```

**Kiểm thử dung lượng 4096 byte:**

```bash
sudo ./run_capacity_test.sh 4096
```

**Kiểm thử dung lượng 8192 byte:**

```bash
sudo ./run_capacity_test.sh 8192
```

### 11.3. Ý nghĩa

Việc thay đổi dung lượng giúp đánh giá:

- Khả năng xử lý khi Ring Buffer có kích thước nhỏ.
- Hoạt động khi bộ đệm đầy hoặc rỗng.
- Tính đúng đắn của cơ chế vòng.
- Tính ổn định của thao tác đọc và ghi với nhiều dung lượng khác nhau.

---

## 📈 12. KẾT QUẢ THỰC NGHIỆM

### 12.1. Kết quả tổng quát

Bộ kiểm thử chính được thiết kế với 16 test case, bao phủ các chức năng cơ bản, cơ chế đồng bộ hóa, xử lý lỗi và kiểm thử đồng thời.

| Chỉ tiêu | Kết quả |
|---|---:|
| Tổng số test case | 16 |
| Số test PASS | 16 |
| Số test FAIL | 0 |
| Kết quả | PASS |

### 12.2. Kết quả kiểm thử đồng thời TC-14

TC-14 thực hiện kiểm thử đồng thời với nhiều tiến trình đọc và ghi trong thời gian 65 giây.

Thông số thực nghiệm:

| Thông số | Kết quả |
|---|---:|
| Số Writer | 4 |
| Số Reader | 4 |
| Kích thước mỗi packet | 32 byte |
| Thời gian kiểm thử | 65 giây |
| Tổng packet ghi | 1.389.644 |
| Tổng packet đọc | 1.389.644 |
| Tổng byte ghi | 44.468.608 byte |
| Tổng byte đọc | 44.468.608 byte |
| Tính toàn vẹn dữ liệu | MATCH |

Kết quả cho thấy số lượng dữ liệu ghi và đọc khớp nhau trong lần thực nghiệm được ghi nhận.

### 12.3. Kiểm tra trạng thái Kernel

Trong quá trình kiểm thử, log Kernel được sử dụng để kiểm tra các dấu hiệu bất thường như:

- Kernel Oops.
- BUG.
- WARNING.
- Lockdep.
- KASAN.
- UBSAN.

Kết quả kiểm tra log của lần chạy được ghi nhận không xuất hiện các cảnh báo và lỗi nêu trên.

---

## 📝 13. LOG KIỂM THỬ

### 13.1. Vị trí lưu log

Các tệp log được lưu trong thư mục:

```text
logs/
```

Log giúp theo dõi:

- Kết quả từng test case.
- Thời gian thực hiện.
- Thông tin đọc và ghi dữ liệu.
- Kết quả kiểm thử đồng thời.
- Thông báo lỗi và cảnh báo Kernel.

### 13.2. Kiểm tra danh sách log

```bash
ls -lh logs/
```

### 13.3. Xem nội dung log

```bash
cat logs/test_run_20261222_084320.log
```

### 13.4. Theo dõi log theo thời gian thực

```bash
tail -f logs/test_run_20261222_084320.log
```

Tên tệp trên là ví dụ cho lần chạy kiểm thử được ghi nhận ngày 22/12/2026.

---

## 🔍 14. XỬ LÝ LỖI THƯỜNG GẶP

### 14.1. Không tìm thấy thiết bị `/dev/sbpipe0`

Kiểm tra thiết bị:

```bash
ls -l /dev/sbpipe*
```

Kiểm tra module:

```bash
lsmod | grep sbpipe
```

Lưu ý: Trong quy trình kiểm thử chính, `run_tests.sh` tự quản lý việc nạp và gỡ module.

### 14.2. Không tìm thấy Kernel Build Directory

Kiểm tra đường dẫn Kernel Source:

```bash
ls -ld $HOME/linux-7.0
```

Kiểm tra cấu hình build:

```bash
ls $HOME/linux-7.0/Makefile
```

### 14.3. Không thể truy cập thư mục chia sẻ

Kiểm tra mount:

```bash
mount | grep /mnt/host
```

Nếu chưa mount, thực hiện lại:

```bash
sudo mount -t 9p -o trans=virtio,version=9p2000.L hostshare /mnt/host
```

### 14.4. Không thể chạy script

Cấp quyền thực thi:

```bash
chmod +x run_tests.sh scripts/run_qemu.sh scripts/demo_bugs.sh run_capacity_test.sh
```

### 14.5. Kiểm tra thông tin Kernel

```bash
uname -a
```

### 14.6. Kiểm tra thông tin kiến trúc

```bash
uname -m
```

---

## 🚀 15. HẠN CHẾ VÀ HƯỚNG PHÁT TRIỂN

### 15.1. Hạn chế

- Driver hiện tập trung vào chức năng truyền dữ liệu thông qua Ring Buffer.
- Chưa triển khai cơ chế quản lý dữ liệu phức tạp.
- Chưa đánh giá hiệu năng trên nhiều nền tảng phần cứng vật lý.
- Các kết quả thực nghiệm phụ thuộc vào cấu hình QEMU và môi trường kiểm thử.

### 15.2. Hướng phát triển

- Tối ưu hiệu năng đọc và ghi dữ liệu.
- Mở rộng khả năng hỗ trợ nhiều thiết bị.
- Bổ sung các cơ chế đồng bộ hóa và kiểm thử chuyên sâu.
- Đánh giá hiệu năng trên phần cứng ARM64 thực tế.
- Mở rộng khả năng giám sát trạng thái và thống kê hoạt động của driver.

---

## 📚 16. TÀI LIỆU THAM KHẢO

1. Linux Kernel Documentation – https://docs.kernel.org/
2. Linux Device Drivers, Third Edition – Jonathan Corbet, Alessandro Rubini, Greg Kroah-Hartman.
3. Linux Kernel Source Code – https://github.com/torvalds/linux
4. QEMU Documentation – https://www.qemu.org/docs/master/
5. GNU Compiler Collection – https://gcc.gnu.org/

---

## 👨‍🎓 THÔNG TIN SINH VIÊN

<p align="center">
  **QUÁCH THANH TUẤN**<br>
  Mã sinh viên: 23020878<br>
  Khoa Điện tử Viễn thông<br>
  Trường Đại học Công nghệ – ĐHQGHN
</p>

<p align="center">
  <a href="https://github.com/TuanZcode/QuachThanhTuan_23020878_LTDKTB">GitHub Repository</a>
</p>

<p align="center">
  <strong>SBPIPE – Linux Character Device Driver</strong>
</p>
