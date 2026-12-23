# SBPIPE — Character Device với Ring Buffer và Đồng bộ hóa

**Bài tập lớn cuối học phần: Lập trình điều khiển thiết bị**

<p align="center">
  <strong>ĐẠI HỌC QUỐC GIA HÀ NỘI</strong><br>
  <strong>TRƯỜNG ĐẠI HỌC CÔNG NGHỆ</strong><br>
  Khoa Điện tử Viễn thông
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Linux-Kernel%20Driver-blue?logo=linux" alt="Linux Kernel Driver">
  <img src="https://img.shields.io/badge/Architecture-ARM64-green" alt="ARM64">
  <img src="https://img.shields.io/badge/QEMU-10.2.1-orange" alt="QEMU">
  <img src="https://img.shields.io/badge/Test-PASS-brightgreen" alt="Test Passed">
</p>

---

## 1. Thông tin dự án

| Hạng mục | Thông tin |
|---|---|
| Tên dự án | SBPIPE |
| Đề tài | Character Device với Ring Buffer và Đồng bộ hóa |
| Học phần | Lập trình điều khiển thiết bị |
| Mã học phần | ELT3297_1 |
| Học kỳ | I, năm học 2026–2027 |
| Sinh viên | **Quách Thanh Tuấn** |
| Mã sinh viên | 23020878 |
| Lớp | ELT3297_1 |
| Giảng viên hướng dẫn | TS. Hoàng Gia Hưng |
| Giảng viên hướng dẫn | ThS. Dương Minh Ngọc |
| Đơn vị | Khoa Điện tử Viễn thông – Trường Đại học Công nghệ, ĐHQGHN |

## 2. Giới thiệu

**SBPIPE** là Linux Character Device Driver mô phỏng cơ chế truyền dữ liệu dạng Pipe thông qua cấu trúc dữ liệu **Ring Buffer (bộ đệm vòng)**.

Driver cung cấp hai thiết bị ký tự độc lập:

- `/dev/sbpipe0`
- `/dev/sbpipe1`

Các tiến trình có thể trao đổi dữ liệu thông qua hai thao tác chuẩn `read()` và `write()`. Dữ liệu được xử lý theo nguyên tắc FIFO (*First In, First Out*), nghĩa là dữ liệu được ghi trước sẽ được đọc trước.

Dự án tập trung vào việc triển khai và kiểm chứng các vấn đề quan trọng trong lập trình nhân Linux:

- Xây dựng và đăng ký Character Device Driver.
- Quản lý dữ liệu bằng Ring Buffer.
- Đồng bộ hóa truy cập đồng thời bằng Mutex.
- Tổ chức tiến trình chờ và đánh thức bằng Wait Queue.
- Hỗ trợ chế độ Blocking và Non-blocking.
- Xử lý tín hiệu, EOF, lỗi truy cập bộ nhớ và sự kiện Poll.
- Kiểm thử tính toàn vẹn dữ liệu khi nhiều tiến trình đọc và ghi đồng thời.

Mục tiêu của dự án không chỉ là xây dựng một driver hoạt động đúng chức năng mà còn đánh giá tính an toàn, khả năng đồng bộ hóa và độ ổn định thông qua các kịch bản kiểm thử có kiểm soát.

## 3. Kiến trúc và nguyên lý hoạt động

### 3.1. Kiến trúc tổng thể

Mỗi thiết bị SBPIPE được quản lý bởi một cấu trúc dữ liệu `struct sbpipe_dev` riêng biệt.

```c
struct sbpipe_dev {
    struct cdev cdev;
    struct device *device;

    struct mutex lock;

    wait_queue_head_t read_wq;
    wait_queue_head_t write_wq;

    u8 *buf;

    size_t capacity;
    size_t head;
    size_t tail;
    size_t count;

    unsigned int readers;
    unsigned int writers;
};
```

Chức năng chính của các thành phần:

| Thành phần | Chức năng |
|---|---|
| `cdev` | Quản lý thiết bị ký tự |
| `device` | Quản lý đối tượng thiết bị trong Linux |
| `lock` | Mutex bảo vệ dữ liệu dùng chung |
| `read_wq` | Hàng đợi chờ dành cho tiến trình đọc |
| `write_wq` | Hàng đợi chờ dành cho tiến trình ghi |
| `buf` | Vùng nhớ lưu trữ dữ liệu |
| `capacity` | Dung lượng tối đa của Ring Buffer |
| `head` | Vị trí ghi tiếp theo |
| `tail` | Vị trí đọc tiếp theo |
| `count` | Số byte dữ liệu hiện có |
| `readers` | Số file đang mở có quyền đọc |
| `writers` | Số file đang mở có quyền ghi |

Hai thiết bị `/dev/sbpipe0` và `/dev/sbpipe1` có Ring Buffer, Mutex và Wait Queue độc lập. Vì vậy, dữ liệu của hai thiết bị không ảnh hưởng lẫn nhau.

### 3.2. Nguyên lý Ring Buffer

Ring Buffer lưu trữ dữ liệu trong một vùng nhớ có dung lượng cố định. Khi chỉ số đọc hoặc ghi đi đến cuối vùng nhớ, chỉ số sẽ quay lại vị trí đầu tiên.

Các điều kiện bất biến được duy trì:

```text
0 <= count <= capacity

0 <= head, tail < capacity

head = (tail + count) % capacity

available = capacity - count
```

Trong đó:

- `head`: vị trí ghi dữ liệu tiếp theo.
- `tail`: vị trí đọc dữ liệu tiếp theo.
- `count`: số byte đang được lưu trữ.
- `available`: dung lượng còn trống.

### 3.3. Cơ chế đồng bộ hóa

Driver sử dụng hai cơ chế chính:

**Mutex**

Mỗi thiết bị có một Mutex riêng để bảo vệ các thao tác truy cập và cập nhật Ring Buffer. Mutex được lựa chọn thay vì Spinlock vì quá trình sao chép dữ liệu giữa không gian người dùng và nhân Linux có thể phát sinh page fault và cần ngủ.

**Wait Queue**

Hai hàng đợi chờ được sử dụng:

- `read_wq`: tiến trình đọc chờ khi bộ đệm rỗng nhưng vẫn còn writer.
- `write_wq`: tiến trình ghi chờ khi bộ đệm không còn đủ dung lượng.

Trình tự đồng bộ hóa:

1. Tiến trình lấy Mutex.
2. Kiểm tra điều kiện đọc hoặc ghi.
3. Nếu chưa thỏa mãn, nhả Mutex.
4. Chờ trên Wait Queue.
5. Khi được đánh thức, lấy lại Mutex.
6. Kiểm tra lại điều kiện trước khi tiếp tục.

Cách tổ chức này giúp tránh việc giữ Mutex trong khi ngủ và hạn chế các lỗi tranh chấp dữ liệu hoặc deadlock.

### 3.4. Các chức năng hỗ trợ

| Chức năng | Mô tả |
|---|---|
| FIFO | Đảm bảo thứ tự dữ liệu |
| Blocking | Chờ khi chưa đủ điều kiện đọc hoặc ghi |
| `O_NONBLOCK` | Không chờ; trả về `EAGAIN` khi thao tác không thể tiếp tục |
| Atomic Write | Yêu cầu ghi không quá 64 byte được thực hiện toàn vẹn |
| EOF | Trả về 0 khi không còn writer và bộ đệm đã rỗng |
| `poll()` | Hỗ trợ `POLLIN`, `POLLOUT`, `POLLHUP` |
| Signal | Cho phép ngắt thao tác đang chờ |
| `EFAULT` | Xử lý con trỏ người dùng không hợp lệ |
| `stream_open()` | Không hỗ trợ truy cập dữ liệu theo vị trí |

## 4. Môi trường phát triển và kiểm thử

Dự án được phát triển trên WSL2 Ubuntu và kiểm thử trong máy ảo QEMU ARM64 chạy Debian GNU/Linux 12.

| Hạng mục | Cấu hình |
|---|---|
| Hệ điều hành máy chủ | Windows 11 kết hợp WSL2 |
| Môi trường phát triển | Ubuntu 26.04.1 LTS |
| Kernel máy chủ | Linux 6.18.58.1-microsoft-standard-WSL2 |
| Kiến trúc máy chủ | x86_64 |
| CPU máy chủ | Intel Core i5-11400H |
| QEMU | 10.2.1 |
| Kiến trúc máy ảo | ARM64 (aarch64) |
| Machine | `virt` |
| CPU mô phỏng | Cortex-A57 |
| Số CPU ảo | 4 |
| RAM máy ảo | 2048 MB |
| Chế độ mô phỏng | TCG |
| Hệ điều hành máy ảo | Debian GNU/Linux 12 |
| Kernel máy ảo | Linux 7.0.0 |
| Trình biên dịch chéo | aarch64-linux-gnu-gcc 15.2.0 |
| Trình biên dịch trong máy ảo | GCC 12.2.0 |
| Giao thức chia sẻ | Virtio 9p – 9p2000.L |
| Dung lượng Ring Buffer mặc định | 4096 byte/thiết bị |

## 5. Cấu trúc repository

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

*Lưu ý: Cây thư mục trên mô tả các thành phần chính được sử dụng trong quá trình phát triển và kiểm thử. Tên hoặc số lượng tệp có thể thay đổi theo phiên bản repository.*

## 6. Hướng dẫn cài đặt và sử dụng

### 6.1. Lấy mã nguồn

```bash
git clone https://github.com/TuanZcode/QuachThanhTuan_23020878_LTDKTB.git

cd QuachThanhTuan_23020878_LTDKTB
```

### 6.2. Chuẩn bị môi trường biên dịch

Cài đặt các công cụ cần thiết trên WSL2 Ubuntu:

```bash
sudo apt update

sudo apt install build-essential \
    gcc-aarch64-linux-gnu \
    binutils-aarch64-linux-gnu \
    make \
    bc \
    bison \
    flex \
    libssl-dev \
    libelf-dev
```

Chuẩn bị mã nguồn Linux Kernel 7.0 và cấu hình ARM64 tương ứng với kernel chạy trong máy ảo.

### 6.3. Biên dịch driver

Thực hiện tại thư mục gốc của dự án:

```bash
make prebuilt-all \
    KDIR=$HOME/linux-7.0 \
    ARCH=arm64 \
    CROSS_COMPILE=aarch64-linux-gnu-
```

Trong đó:

- `KDIR`: đường dẫn đến mã nguồn kernel đã cấu hình.
- `ARCH=arm64`: kiến trúc đích ARM64.
- `CROSS_COMPILE`: tiền tố của bộ công cụ biên dịch chéo.

**Lưu ý:** Kernel headers và cấu hình dùng để biên dịch module phải tương thích với kernel đang chạy trong máy ảo QEMU.

### 6.4. Khởi động máy ảo QEMU

```bash
sudo ./scripts/run_qemu.sh
```

Sau khi máy ảo Debian 12 ARM64 khởi động, đăng nhập bằng tài khoản đã cấu hình trong môi trường QEMU.

### 6.5. Mount thư mục dự án vào máy ảo

```bash
sudo mkdir -p /mnt/host

sudo mount -t 9p -o trans=virtio,version=9p2000.L hostshare /mnt/host

cd /mnt/host/QuachThanhTuan_23020878_LTDKTB
```

Cơ chế Virtio 9p cho phép máy ảo truy cập trực tiếp mã nguồn và các tệp đã biên dịch trên WSL2 mà không cần sao chép thủ công.

### 6.6. Biên dịch chương trình kiểm thử

Thực hiện trong Debian 12 ARM64:

```bash
gcc -Wall -Wextra -O2 -pthread \
    tests/test_sbpipe.c \
    -o tests/test_sbpipe
```

### 6.7. Nạp và kiểm tra driver

Driver sử dụng major number được cấp phát hoặc cấu hình theo tham số module. Ví dụ, nạp module với major number 510, hai thiết bị và dung lượng mặc định 4096 byte:

```bash
sudo insmod driver/sbpipe.ko major=510 devices=2 capacity=4096
```

Kiểm tra hai thiết bị:

```bash
ls -l /dev/sbpipe*
```

Kiểm tra thông tin module:

```bash
lsmod | grep sbpipe
```

Sau khi hoàn tất công việc, gỡ module:

```bash
sudo rmmod sbpipe
```

### 6.8. Kiểm thử chức năng

Chạy toàn bộ bộ kiểm thử với module và chương trình đã được biên dịch trước:

```bash
sudo ./run_tests.sh --no-build
```

Script thực hiện các kiểm tra chức năng, kiểm tra đồng thời, kiểm tra tài nguyên và rà soát lỗi kernel theo cấu hình của bộ kiểm thử.

### 6.9. Kiểm thử dung lượng Ring Buffer

Chạy kiểm thử với các mức dung lượng khác nhau:

```bash
sudo ./run_capacity_test.sh 512

sudo ./run_capacity_test.sh 1024

sudo ./run_capacity_test.sh 4096

sudo ./run_capacity_test.sh 8192
```

Các thử nghiệm này giúp đánh giá ảnh hưởng của dung lượng Ring Buffer đến khả năng hoạt động của driver.

### 6.10. Kiểm chứng các biến thể lỗi đồng bộ hóa

Chạy script mô phỏng lỗi:

```bash
sudo ./scripts/demo_bugs.sh --no-build
```

Script sử dụng các module đã được biên dịch trước để kiểm tra khả năng phát hiện lỗi của bộ kiểm thử.

**Lưu ý:** Đây là các phiên bản driver được cố ý tạo lỗi, chỉ dùng trong môi trường máy ảo kiểm thử. Không sử dụng các module này trong môi trường vận hành thực tế.

## 7. Thiết kế kiểm thử

Bộ kiểm thử được tổ chức thành các nhóm nhằm đánh giá chức năng, tính đúng đắn, đồng bộ hóa và độ ổn định của driver.

| Nhóm kiểm thử | Nội dung |
|---|---|
| TC-01 đến TC-03 | Tính độc lập thiết bị, stream và FIFO |
| TC-04 đến TC-07 | Blocking read/write, EOF và xử lý bộ đệm đầy |
| TC-08 | Ghi nguyên tử và tính toàn vẹn dữ liệu đồng thời |
| TC-09 | Hoạt động của `O_NONBLOCK` |
| TC-10 | Ngắt thao tác chờ bằng tín hiệu |
| TC-11 | Xử lý lỗi truy cập bộ nhớ `EFAULT` |
| TC-12 | Kiểm tra trạng thái thông qua `poll()` |
| TC-13 | Kiểm tra tham chiếu module và giải phóng tài nguyên |
| TC-14 | Kiểm thử tải đồng thời trong 65 giây |
| TC-15 | Kiểm thử dữ liệu với nhiều kích thước packet |
| TC-16 | Rà soát cảnh báo và lỗi kernel |
| CAP | Kiểm tra các mức dung lượng Ring Buffer |

Danh sách test case và điều kiện đạt/không đạt được trình bày chi tiết trong:

[`docs/TEST_CASES.md`](docs/TEST_CASES.md)

## 8. Kết quả thực nghiệm

Kết quả lần chạy kiểm thử cuối cùng trong môi trường QEMU ARM64:

<details>
<summary><strong>Tổng hợp kết quả kiểm thử</strong></summary>

| Chỉ tiêu | Kết quả |
|---|---:|
| Tổng số test case | 16 |
| Số test đạt | 16 |
| Số test không đạt | 0 |
| Thời gian stress test | 65 giây |
| Số writer | 4 |
| Số reader | 4 |
| Kích thước packet TC-14 | 32 byte |
| Số packet ghi | 1.389.644 |
| Số packet đọc | 1.389.644 |
| Tổng byte ghi | 44.468.608 byte |
| Tổng byte đọc | 44.468.608 byte |
| Kết quả đối chiếu dữ liệu | MATCH |
| Lỗi Oops | 0 |
| Lỗi BUG | 0 |
| Cảnh báo WARNING | 0 |
| Lỗi lockdep | 0 |
| Lỗi KASAN | 0 |
| Lỗi UBSAN | 0 |

**Kết luận:** Toàn bộ 16 test case trong lần chạy cuối đều đạt yêu cầu.

</details>

### 8.1. Kiểm thử tải đồng thời

TC-14 sử dụng 4 tiến trình ghi và 4 tiến trình đọc, hoạt động đồng thời trong 65 giây.

- Kích thước mỗi packet: 32 byte.
- Số packet ghi: 1.389.644.
- Số packet đọc: 1.389.644.
- Tổng dữ liệu ghi: 44.468.608 byte.
- Tổng dữ liệu đọc: 44.468.608 byte.
- Kết quả kiểm tra: `MATCH`.

### 8.2. Kiểm chứng lỗi đồng bộ hóa

Hai biến thể lỗi được sử dụng để đánh giá khả năng phát hiện lỗi:

| Biến thể | Nguyên nhân | Test phát hiện |
|---|---|---|
| `nolock` | Loại bỏ cơ chế bảo vệ Mutex | TC-08, TC-14 |
| `sleep_lock` | Giữ Mutex trong khi chờ | TC-04, TC-07 |

Kết quả kiểm chứng cho thấy bộ kiểm thử phát hiện được các lỗi tranh chấp dữ liệu và tắc nghẽn do giữ Mutex trong quá trình chờ.

### 8.3. Nhật ký kiểm thử

Các tệp log được lưu trong thư mục `logs/`, bao gồm:

- Nhật ký chạy bộ kiểm thử chức năng.
- Nhật ký kiểm chứng các biến thể lỗi đồng bộ hóa.
- Nhật ký kernel phục vụ kiểm tra quá trình nạp và gỡ module.

## 9. Những vấn đề đã xử lý

Trong quá trình phát triển, dự án tập trung xử lý ba vấn đề chính:

**1. Lỗi Race Condition do thiếu Mutex**

Khi nhiều tiến trình cùng truy cập Ring Buffer mà không có cơ chế bảo vệ, các chỉ số `head`, `tail`, `count` và dữ liệu có thể bị cập nhật không nhất quán.

Giải pháp: sử dụng Mutex riêng cho từng thiết bị và bảo vệ toàn bộ thao tác cập nhật trạng thái bộ đệm.

**2. Lỗi giữ Mutex trong khi chờ**

Nếu tiến trình giữ Mutex khi gọi Wait Queue, tiến trình khác có thể không lấy được khóa để thực hiện thao tác cần thiết, dẫn đến tắc nghẽn.

Giải pháp: nhả Mutex trước khi chờ, lấy lại khóa sau khi được đánh thức và kiểm tra lại điều kiện trong vòng lặp.

**3. Lựa chọn dung lượng Ring Buffer**

Dung lượng bộ đệm quá nhỏ có thể khiến thao tác ghi không đáp ứng được yêu cầu, đặc biệt với thao tác ghi nguyên tử tối đa 64 byte.

Giải pháp: cấu hình dung lượng thông qua tham số module `capacity` và kiểm thử với nhiều mức dung lượng khác nhau.

## 10. Hạn chế và hướng phát triển

Mặc dù các kiểm thử đã đạt kết quả mong muốn, dự án vẫn có một số giới hạn:

- Kết quả đo hiệu năng được thực hiện trên QEMU TCG nên chưa phản ánh đầy đủ hiệu năng trên phần cứng ARM64 thực tế.
- Các phép đo thời gian có thể chịu ảnh hưởng từ cơ chế mô phỏng và tài nguyên máy chủ.
- Chưa đánh giá toàn diện hiệu năng khi số lượng thiết bị và tiến trình truy cập tăng lớn.
- Chưa thực hiện kiểm thử dài hạn trên thiết bị phần cứng thực.

Các hướng phát triển tiếp theo:

- Đánh giá hiệu năng trên thiết bị ARM64 thực tế.
- Mở rộng khả năng cấu hình và quản lý nhiều thiết bị.
- Bổ sung kiểm thử tải dài hạn và các tình huống cạnh tranh phức tạp.
- Phân tích sâu hơn chi phí đồng bộ hóa và hiệu quả sử dụng bộ nhớ.
- Hoàn thiện cơ chế giám sát và thống kê trạng thái hoạt động của driver.

## 11. Tài liệu tham khảo

1. Trường Đại học Công nghệ, ĐHQGHN, *Tài liệu thực hành Lập trình điều khiển thiết bị*.
2. J. Corbet, A. Rubini và G. Kroah-Hartman, *Linux Device Drivers*, ấn bản thứ 3, O'Reilly Media, 2005.
3. Linux Kernel Documentation – [Building External Modules](https://docs.kernel.org/kbuild/modules.html).
4. Linux Kernel Documentation – [Driver Basics](https://docs.kernel.org/driver-api/basics.html).
5. Linux Kernel Documentation – [The Linux Device Model](https://docs.kernel.org/driver-api/driver-model/).
6. Linux Kernel Documentation – [Mutex Design](https://docs.kernel.org/locking/mutex-design.html).
7. Linux Kernel Documentation – [Lockdep Design](https://docs.kernel.org/locking/lockdep-design.html).
8. QEMU Documentation – [System Emulation](https://www.qemu.org/docs/master/system/).

## 12. Thông tin mã nguồn

**Repository:**  
[https://github.com/TuanZcode/QuachThanhTuan_23020878_LTDKTB](https://github.com/TuanZcode/QuachThanhTuan_23020878_LTDKTB)

**Sinh viên thực hiện:** Quách Thanh Tuấn  
**Mã sinh viên:** 23020878  
**Trường:** Trường Đại học Công nghệ – Đại học Quốc gia Hà Nội  
**Khoa:** Điện tử Viễn thông  
**Học phần:** Lập trình điều khiển thiết bị – ELT3297_1

---

<p align="center">
  <strong>SBPIPE — CHARACTER DEVICE DRIVER</strong><br>
  <em>Ring Buffer · Mutex · Wait Queue · Concurrent I/O</em><br>
  Trường Đại học Công nghệ – ĐHQGHN · 2026
</p>
