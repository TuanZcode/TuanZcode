# SBPIPE — Character Device với Ring Buffer và Đồng bộ hóa

**Bài tập lớn cuối học phần:** Lập trình điều khiển thiết bị  
**Học kỳ:** I, năm học 2026–2027  
**Sinh viên:** Quách Thanh Tuấn  
**Mã sinh viên:** 23020878  
**Đơn vị:** Khoa Điện tử – Viễn thông, Trường Đại học Công nghệ, ĐHQGHN  
**Repository:** `TuanZcode/QuachThanhTuan_23020878_BTL`

---

## 1. Giới thiệu

`sbpipe` là Linux Character Device Driver mô phỏng cơ chế hoạt động của pipe, sử dụng ring buffer để lưu trữ dữ liệu và hỗ trợ nhiều tiến trình đọc/ghi đồng thời.

Driver được phát triển từ nền tảng `simplebuf`, mở rộng thành hai thiết bị độc lập:

- `/dev/sbpipe0`
- `/dev/sbpipe1`

Mỗi thiết bị có ring buffer, mutex và wait queue riêng. Driver hỗ trợ các thao tác `open()`, `read()`, `write()`, `poll()` và `release()`.

Mục tiêu của dự án là đảm bảo tính đúng đắn khi truy cập đồng thời, tránh mất dữ liệu, đọc trùng dữ liệu và truy cập sai trạng thái ring buffer.

### Các chức năng chính

- Hai character device hoạt động độc lập.
- Ring buffer có dung lượng cấu hình được.
- Đồng bộ hóa bằng mutex.
- Hai wait queue riêng cho hoạt động đọc và ghi.
- Hỗ trợ blocking và non-blocking I/O.
- Hỗ trợ ghi nguyên tử với kích thước tối đa 64 byte trong điều kiện dung lượng phù hợp.
- Hỗ trợ `poll()` để theo dõi trạng thái đọc và ghi.
- Phát hiện EOF khi writer cuối cùng đóng thiết bị.
- Ngăn unload module khi vẫn còn file đang mở.
- Kiểm thử đồng thời bằng pthreads và stress test.

---

## 2. Môi trường phát triển và kiểm thử

Dự án được phát triển trong WSL2 và kiểm thử trên máy ảo ARM64 sử dụng QEMU.

| Thành phần | Cấu hình |
|---|---|
| Host OS | Windows + WSL2 |
| Môi trường Linux host | Ubuntu trên WSL2 |
| Kiến trúc host | x86-64 |
| QEMU | 10.2.1 |
| Máy ảo | ARM64 `virt` |
| CPU giả lập | Cortex-A57 |
| Số CPU | 4 |
| RAM | 2048 MB |
| Kernel guest | Linux 7.0.0 |
| Guest OS | Debian 12 ARM64 |
| Cross compiler | `aarch64-linux-gnu-gcc` |
| Driver | `sbpipe.ko` |
| Chia sẻ thư mục | Virtio 9p |

### 2.1. Phân chia môi trường

**WSL2:**

- Lưu trữ source code của dự án.
- Quản lý Git và GitHub.
- Chứa kernel source Linux 7.0.
- Cross-compile kernel module ARM64 khi cần.
- Khởi động QEMU.

**Debian 12 ARM64 trên QEMU:**

- Chạy kernel Linux 7.0.0.
- Nạp và gỡ character device driver.
- Biên dịch chương trình kiểm thử userspace.
- Chạy test suite và stress test.
- Kiểm tra kernel log bằng `dmesg`.

Thư mục dự án được chia sẻ giữa hai môi trường bằng Virtio 9p. Vì vậy, không cần chép source code qua lại mỗi lần chỉnh sửa.

---

## 3. Cấu trúc thư mục

```text
QuachThanhTuan_23020878_BTL/
├── driver/
│   ├── sbpipe.c
│   ├── Makefile
│   ├── sbpipe.ko
│   ├── sbpipe_nolock.ko
│   └── sbpipe_sleep_lock.ko
│
├── tests/
│   ├── test_sbpipe.c
│   ├── Makefile
│   └── test_sbpipe
│
├── scripts/
│   ├── run_qemu.sh
│   ├── run_qemu.ps1
│   └── demo_bugs.sh
│
├── logs/
│   ├── latest_test_run.log
│   ├── latest_dmesg.log
│   └── buggy_demo.log
│
├── run_tests.sh
├── Makefile
└── README.md
```

Chức năng các thành phần:

| File | Chức năng |
|---|---|
| `driver/sbpipe.c` | Mã nguồn Linux character device driver |
| `driver/Makefile` | Biên dịch kernel module |
| `tests/test_sbpipe.c` | Chương trình kiểm thử userspace |
| `tests/Makefile` | Biên dịch chương trình test |
| `scripts/run_qemu.sh` | Khởi động máy ảo QEMU từ WSL |
| `scripts/demo_bugs.sh` | Demo các phiên bản driver có lỗi đồng bộ hóa |
| `run_tests.sh` | Điều phối quá trình kiểm thử |
| `logs/` | Lưu kết quả chạy test và kernel log |
| `Makefile` | Makefile tổng của dự án |

---

## 4. Chuẩn bị môi trường WSL

Cài đặt các công cụ cần thiết:

```bash
sudo apt update

sudo apt install -y \
    build-essential \
    flex \
    bison \
    bc \
    libssl-dev \
    libelf-dev \
    gcc-aarch64-linux-gnu \
    qemu-system-arm \
    debootstrap \
    qemu-user-binfmt \
    e2fsprogs \
    dos2unix \
    rsync
```

Kiểm tra công cụ:

```bash
qemu-system-aarch64 --version
aarch64-linux-gnu-gcc --version
```

Kiểm tra kernel image:

```bash
ls -lh ~/linux-7.0/arch/arm64/boot/Image
```

Kiểm tra root filesystem:

```bash
ls -lh ~/rootfs-arm64.img
```

Di chuyển vào thư mục dự án:

```bash
cd ~/QuachThanhTuan_23020878_BTL
```

---

## 5. Khởi động QEMU ARM64

Từ WSL:

```bash
cd ~/QuachThanhTuan_23020878_BTL

sudo ./scripts/run_qemu.sh
```

Script sử dụng kernel image và root filesystem đã chuẩn bị trên WSL.

Cấu hình máy ảo:

- Machine: `virt`
- CPU: `cortex-a57`
- CPU count: 4
- RAM: 2048 MB
- Architecture: ARM64

Sau khi máy ảo khởi động, đăng nhập Debian 12 bằng tài khoản đã cấu hình trong root filesystem.

Kiểm tra kernel:

```bash
uname -a
uname -r
uname -m
nproc
```

Kết quả cần xác nhận:

```text
Kernel: Linux 7.0.0
Architecture: aarch64
CPU count: 4
```

---

## 6. Mount thư mục dự án vào QEMU

Trong Debian guest:

```bash
sudo mkdir -p /mnt/host
```

Mount thư mục chia sẻ:

```bash
sudo mount -t 9p \
    -o trans=virtio,version=9p2000.L \
    hostshare /mnt/host
```

Truy cập dự án:

```bash
cd /mnt/host
```

Kiểm tra:

```bash
ls -la
ls driver
ls tests
ls scripts
```

Sau khi mount thành công, `/mnt/host` truy cập trực tiếp thư mục dự án trên WSL.

**Lưu ý:** Nếu khởi động lại QEMU, cần mount lại thư mục chia sẻ trước khi chạy test.

---

## 7. Biên dịch driver

Driver phải được biên dịch tương thích với kernel Linux 7.0.0 ARM64 của máy ảo.

Có thể cross-compile trên WSL bằng kernel build tree Linux 7.0.

Ví dụ:

```bash
cd ~/QuachThanhTuan_23020878_BTL

make -C driver \
    KDIR=$HOME/linux-7.0 \
    ARCH=arm64 \
    CROSS_COMPILE=aarch64-linux-gnu-
```

Kiểm tra module:

```bash
file driver/sbpipe.ko
```

Kiểm tra thông tin module:

```bash
modinfo driver/sbpipe.ko
```

Kiểm tra phiên bản kernel trong module:

```bash
modinfo driver/sbpipe.ko | grep vermagic
```

Phiên bản module phải tương thích với kernel đang chạy trong Debian guest.

**Quan trọng:** Không sử dụng kernel headers của WSL để tạo module dành cho QEMU ARM64. Kernel WSL và kernel guest là hai môi trường khác nhau.

---

## 8. Biên dịch chương trình kiểm thử

Chương trình `test_sbpipe` là chương trình userspace sử dụng pthreads để kiểm tra hoạt động đồng thời của driver.

Trong Debian guest:

```bash
cd /mnt/host
```

Biên dịch:

```bash
gcc -Wall -Wextra -O2 -pthread \
    tests/test_sbpipe.c \
    -o tests/test_sbpipe
```

Kiểm tra binary:

```bash
file tests/test_sbpipe
ldd tests/test_sbpipe
```

Việc biên dịch chương trình test trực tiếp trong Debian giúp binary sử dụng thư viện C tương thích với guest.

Trước đây, binary biên dịch trong WSL có thể gặp lỗi:

```text
GLIBC_2.38 not found
```

Do đó, với môi trường hiện tại, nên biên dịch `test_sbpipe` bên trong Debian QEMU.

---

## 9. Chạy bộ kiểm thử chính

Script `run_tests.sh` tự động thực hiện các bước cần thiết để kiểm tra driver.

Các công việc chính:

1. Kiểm tra quyền root.
2. Kiểm tra tài nguyên và file cần thiết.
3. Kiểm tra trạng thái module.
4. Nạp `sbpipe.ko`.
5. Kiểm tra khả năng unload module khi thiết bị còn đang mở.
6. Chạy chương trình kiểm thử userspace.
7. Chạy các bài kiểm thử chức năng và đồng thời.
8. Gỡ module sau khi kiểm thử.
9. Kiểm tra kernel log.
10. Tổng hợp kết quả PASS/FAIL.

### 9.1. Kiểm thử nhanh

```bash
sudo ./run_tests.sh --no-build --quick
```

`--quick` giảm thời gian stress test xuống 5 giây, thích hợp khi kiểm tra nhanh sau khi chỉnh sửa.

### 9.2. Kiểm thử đầy đủ

```bash
sudo ./run_tests.sh --no-build
```

Theo cấu hình mặc định, stress test chạy trong 65 giây.

### 9.3. Tùy chọn của script

| Tùy chọn | Ý nghĩa |
|---|---|
| `--no-build` | Sử dụng driver và binary đã biên dịch |
| `--quick` | Chạy stress test nhanh |
| `--stress-secs=N` | Cấu hình thời gian stress test |
| `--help` | Hiển thị hướng dẫn sử dụng |

Việc chạy test cần quyền root vì script thao tác với kernel module, device node và kernel log.

### 9.4. Kiểm tra kết quả

```bash
grep -E '^\[(PASS|FAIL)\]|FINAL RESULT' \
    logs/latest_test_run.log
```

Xem toàn bộ log:

```bash
cat logs/latest_test_run.log
```

Xem kernel log:

```bash
cat logs/latest_dmesg.log
```

Kết quả mong muốn:

```text
[PASS] TC-01
[PASS] TC-02
[PASS] TC-03
...
FINAL RESULT: ALL TESTS PASSED
```

Số lượng test case thực tế được xác định bởi phiên bản `run_tests.sh` và `tests/test_sbpipe.c` đang sử dụng.

---

## 10. Demo phát hiện lỗi đồng bộ hóa

Ngoài module chuẩn, dự án có các phiên bản driver được cấu hình để cố tình tạo lỗi nhằm đánh giá khả năng phát hiện lỗi của bộ kiểm thử.

Các chế độ demo hiện tại:

| Bug mode | Mô tả |
|---|---|
| `nolock` | Thiếu bảo vệ mutex khi truy cập dữ liệu dùng chung |
| `sleep_lock` | Ngủ trong khi vẫn giữ mutex |

Script sử dụng:

```text
scripts/demo_bugs.sh
```

### 10.1. Chạy demo

Trong Debian:

```bash
cd /mnt/host

sudo ./scripts/demo_bugs.sh --no-build
```

Script sử dụng các module đã biên dịch sẵn:

```text
driver/sbpipe_nolock.ko
driver/sbpipe_sleep_lock.ko
```

### 10.2. Kiểm tra kết quả demo

```bash
cat logs/buggy_demo.log
```

Các thông báo `[EXPECTED FAIL]` thể hiện test đã phát hiện hành vi sai hoặc trường hợp bị timeout ở phiên bản driver cố tình chứa lỗi.

### 10.3. Lưu ý sau demo

Phiên bản `sleep_lock` có thể khiến tiến trình bị treo do deadlock.

Vì vậy, sau khi demo:

1. Tắt máy ảo.
2. Khởi động lại QEMU.
3. Mount lại thư mục dự án.
4. Chạy lại bộ kiểm thử với driver chuẩn.

Không sử dụng kết quả từ phiên bản driver cố tình chứa lỗi làm kết quả kiểm thử cuối cùng.

---

## 11. Thiết kế đồng bộ hóa

### 11.1. Ring buffer

Mỗi thiết bị có một ring buffer riêng.

Các biến trạng thái chính:

- `head`: vị trí ghi tiếp theo.
- `tail`: vị trí đọc tiếp theo.
- `count`: số byte hiện có.
- `capacity`: dung lượng buffer.

Các bất biến:

```text
0 <= count <= capacity
head < capacity
tail < capacity
```

Khi `head` hoặc `tail` đến cuối buffer, vị trí sẽ quay lại đầu buffer.

### 11.2. Mutex

Mỗi thiết bị sử dụng một mutex riêng để bảo vệ các trạng thái dùng chung.

Mutex bảo vệ:

- Ring buffer.
- `head`.
- `tail`.
- `count`.
- Số lượng reader.
- Số lượng writer.

Việc sử dụng mutex phù hợp vì các thao tác `copy_to_user()` và `copy_from_user()` có thể gây page fault và ngủ.

Không được gọi các thao tác có khả năng ngủ trong khi giữ spinlock.

### 11.3. Wait queue

Mỗi thiết bị sử dụng hai wait queue:

- `read_wq`: chờ khi buffer rỗng.
- `write_wq`: chờ khi buffer đầy.

Khi writer ghi dữ liệu thành công, reader được đánh thức.

Khi reader giải phóng chỗ trong buffer, writer được đánh thức.

Trình tự đồng bộ hóa:

1. Kiểm tra điều kiện dưới mutex.
2. Nhả mutex trước khi ngủ.
3. Chờ bằng `wait_event_interruptible()`.
4. Khi tỉnh, lấy lại mutex.
5. Kiểm tra lại điều kiện trước khi thao tác.

### 11.4. Ghi nguyên tử

Các thao tác ghi có kích thước không vượt quá 64 byte được xử lý nguyên tử theo thiết kế của driver.

Driver chờ đủ dung lượng trống trước khi ghi, tránh tình trạng một lần ghi bị chia nhỏ do buffer chưa đủ chỗ.

### 11.5. Blocking và non-blocking

Với chế độ blocking:

- Reader chờ khi buffer rỗng.
- Writer chờ khi buffer đầy.

Với `O_NONBLOCK`:

- Đọc khi không có dữ liệu trả về `-EAGAIN`.
- Ghi khi không có chỗ trống trả về `-EAGAIN`.

### 11.6. Poll

Driver hỗ trợ `poll()` để thông báo trạng thái:

- Có dữ liệu để đọc.
- Có chỗ trống để ghi.
- Không còn writer và đầu đọc có thể nhận `EPOLLHUP`.

### 11.7. EOF và giải phóng module

Khi writer cuối cùng đóng thiết bị, reader được đánh thức và có thể nhận EOF khi buffer đã được đọc hết.

Module không thể được unload khi vẫn còn file đang mở.

---

## 12. Nạp và gỡ module thủ công

Các lệnh sau được sử dụng khi cần kiểm tra driver riêng biệt.

Nạp module:

```bash
sudo insmod driver/sbpipe.ko
```

Nạp với dung lượng buffer tùy chỉnh:

```bash
sudo insmod driver/sbpipe.ko capacity=512
```

Kiểm tra thiết bị:

```bash
ls -l /dev/sbpipe0 /dev/sbpipe1
```

Kiểm tra tham số:

```bash
cat /sys/module/sbpipe/parameters/capacity
```

Kiểm tra module:

```bash
lsmod | grep sbpipe
```

Xem kernel log:

```bash
dmesg | tail -n 20
```

Gỡ module:

```bash
sudo rmmod sbpipe
```

Nếu vẫn còn file đang mở, thao tác gỡ module có thể thất bại với lỗi:

```text
Device or resource busy
```

Đây là hành vi cần thiết để tránh giải phóng module khi vẫn còn tiến trình sử dụng thiết bị.

---

## 13. Log và kết quả kiểm thử

Các log được lưu trong thư mục:

```text
logs/
```

Các file quan trọng:

| File | Nội dung |
|---|---|
| `latest_test_run.log` | Kết quả kiểm thử gần nhất |
| `latest_dmesg.log` | Kernel log của lần kiểm thử gần nhất |
| `buggy_demo.log` | Kết quả demo driver cố tình chứa lỗi |
| `test_run_*.log` | Log theo từng lần chạy |
| `dmesg_*.log` | Kernel log theo từng lần chạy |

Kiểm tra lỗi:

```bash
grep -nE \
    '\[FAIL\]|WARNING:|BUG:|Oops|Call Trace' \
    logs/latest_test_run.log \
    logs/latest_dmesg.log
```

Kết quả cuối cùng cần thể hiện:

- Các test case đạt yêu cầu.
- Stress test hoàn thành.
- Module được unload thành công.
- Không có kernel warning hoặc lỗi nghiêm trọng do driver gây ra.

---

## 14. Một số lỗi thường gặp

| Hiện tượng | Nguyên nhân và cách xử lý |
|---|---|
| `Invalid module format` | Module không tương thích kernel guest; kiểm tra `vermagic` |
| `GLIBC_2.38 not found` | Binary test không tương thích userspace; biên dịch lại trong Debian |
| `No such file or directory` với `/dev/sbpipe0` | Module chưa được nạp hoặc device node chưa được tạo |
| `Device or resource busy` khi `rmmod` | Vẫn còn file đang mở |
| `bad interpreter` hoặc `^M` | Script có line ending Windows; dùng `dos2unix` |
| `Permission denied` | Thiếu quyền root |
| Không thấy `/mnt/host` | Chưa mount 9p hoặc mount thất bại |
| Kernel build báo thiếu build tree | Truyền đúng `KDIR` tới kernel Linux 7.0 |
| Binary test không chạy | Kiểm tra kiến trúc bằng `file` và thư viện bằng `ldd` |
| Deadlock khi demo | Reboot QEMU trước khi chạy driver chuẩn |

---

## 15. Quy trình chạy dự án từ đầu đến cuối

### Bước 1: WSL – Khởi động QEMU

```bash
cd ~/QuachThanhTuan_23020878_BTL
sudo ./scripts/run_qemu.sh
```

### Bước 2: Debian – Mount thư mục dự án

```bash
sudo mkdir -p /mnt/host

sudo mount -t 9p \
    -o trans=virtio,version=9p2000.L \
    hostshare /mnt/host

cd /mnt/host
```

### Bước 3: Biên dịch chương trình test nếu cần

```bash
gcc -Wall -Wextra -O2 -pthread \
    tests/test_sbpipe.c \
    -o tests/test_sbpipe
```

### Bước 4: Chạy test nhanh

```bash
sudo ./run_tests.sh --no-build --quick
```

### Bước 5: Demo lỗi đồng bộ hóa

```bash
sudo ./scripts/demo_bugs.sh --no-build
```

Sau demo `sleep_lock`, reboot QEMU và mount lại thư mục.

### Bước 6: Chạy test chuẩn cuối cùng

```bash
sudo ./run_tests.sh --no-build
```

Kiểm tra mã thoát:

```bash
echo $?
```

Mã `0` biểu thị script hoàn thành với kết quả thành công.

### Bước 7: Kiểm tra log

```bash
grep -E '^\[(PASS|FAIL)\]|FINAL RESULT' \
    logs/latest_test_run.log

cat logs/latest_dmesg.log
```

---

## 16. GitHub

Repository:

https://github.com/TuanZcode/QuachThanhTuan_23020878_BTL

Các lệnh cập nhật source code:

```bash
cd ~/QuachThanhTuan_23020878_BTL

git status

git add .

git commit -m "Update SBPIPE driver and test suite"

git push origin main
```

Kiểm tra nhánh hiện tại:

```bash
git branch --show-current
```

Nếu nhánh mặc định không phải `main`, sử dụng đúng tên nhánh khi push.

---

## 17. Kết luận

Dự án SBPIPE xây dựng Linux Character Device Driver mô phỏng cơ chế pipe, sử dụng ring buffer để lưu trữ dữ liệu và mutex cùng wait queue để đồng bộ hóa hoạt động đọc/ghi đồng thời.

Driver cung cấp hai thiết bị độc lập `/dev/sbpipe0` và `/dev/sbpipe1`, hỗ trợ blocking I/O, non-blocking I/O, poll, EOF và kiểm soát vòng đời module.

Quá trình phát triển và kiểm thử được thực hiện trên môi trường QEMU ARM64 với kernel Linux 7.0.0. Bộ kiểm thử userspace được sử dụng để kiểm tra chức năng, đồng thời và khả năng xử lý lỗi. Các phiên bản driver cố tình chứa lỗi đồng bộ hóa được sử dụng để đánh giá khả năng phát hiện lỗi của test suite.

**Tác giả:** `23020878_QuachThanhTuan_UET`  
**Repository:** `TuanZcode/QuachThanhTuan_23020878_BTL`
