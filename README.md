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
<img src="https://img.shields.io/badge/Test-16%20Test%20Cases-brightgreen" alt="16 Test Cases">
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

Dự án tập trung vào các nội dung quan trọng trong lập trình nhân Linux:

- Xây dựng và đăng ký Character Device Driver.
- Quản lý dữ liệu bằng Ring Buffer.
- Đồng bộ hóa truy cập đồng thời bằng Mutex.
- Tổ chức tiến trình chờ và đánh thức bằng Wait Queue.
- Hỗ trợ chế độ Blocking và Non-blocking.
- Xử lý tín hiệu, EOF, lỗi truy cập bộ nhớ và sự kiện Poll.
- Kiểm thử tính toàn vẹn dữ liệu khi nhiều tiến trình đọc và ghi đồng thời.
- Kiểm chứng khả năng phát hiện lỗi đồng bộ hóa thông qua các biến thể driver có lỗi.

## 3. Kiến trúc và nguyên lý hoạt động

### 3.1. Kiến trúc tổng thể

Mỗi thiết bị SBPIPE được quản lý bởi một cấu trúc dữ liệu `struct sbpipe_dev` riêng biệt.

Cấu trúc dữ liệu chính:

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

Các điều kiện bất biến:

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

Driver sử dụng hai cơ chế chính.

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
| `O_NONBLOCK` | Không chờ; trả về `EAGAIN` khi thao tác chưa thể tiếp tục |
| Atomic Write | Đảm bảo tính nguyên tử đối với thao tác ghi không quá 64 byte theo điều kiện dung lượng |
| EOF | Trả về 0 khi không còn writer và bộ đệm đã rỗng |
| `poll()` | Hỗ trợ kiểm tra trạng thái sẵn sàng đọc và ghi |
| Signal | Cho phép ngắt thao tác đang chờ |
| `EFAULT` | Xử lý con trỏ người dùng không hợp lệ |
| `stream_open()` | Thiết lập chế độ hoạt động dạng luồng, không hỗ trợ truy cập theo vị trí |

## 4. Môi trường phát triển và kiểm thử

Dự án được phát triển trên WSL2 Ubuntu và kiểm thử trong máy ảo QEMU ARM64 chạy Debian GNU/Linux 12.

| Hạng mục | Cấu hình |
|---|---|
| Hệ điều hành máy chủ | Windows 11 kết hợp WSL2 |
| Môi trường phát triển | Ubuntu trên WSL2 |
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

*Lưu ý: Cây thư mục trên mô tả các thành phần chính của dự án. Một số tệp phụ trợ có thể thay đổi theo phiên bản repository.*

### 5.1. Chức năng các thành phần

| Thành phần | Chức năng |
|---|---|
| `driver/` | Chứa mã nguồn và Makefile biên dịch kernel module |
| `tests/` | Chứa chương trình kiểm thử C |
| `scripts/` | Chứa script khởi động QEMU và kiểm chứng driver lỗi |
| `docs/` | Chứa tài liệu mô tả các test case |
| `logs/` | Lưu kết quả kiểm thử và thông báo Kernel |
| `Makefile` | Quản lý quá trình biên dịch dự án |
| `run_tests.sh` | Tự động thực hiện bộ kiểm thử chính |
| `run_capacity_test.sh` | Kiểm thử riêng các mức dung lượng Ring Buffer |
| `README.md` | Tài liệu hướng dẫn dự án |

## 6. Hướng dẫn cài đặt và biên dịch

### 6.1. Lấy mã nguồn

Trên WSL2 Ubuntu:

```bash
git clone https://github.com/TuanZcode/QuachThanhTuan_23020878_LTDKTB.git

cd QuachThanhTuan_23020878_LTDKTB
```

Nếu đã có mã nguồn:

```bash
cd ~/QuachThanhTuan_23020878_LTDKTB
```

### 6.2. Cài đặt công cụ cần thiết

Cài đặt các công cụ biên dịch và thư viện cần thiết trên WSL2 Ubuntu:

```bash
sudo apt update

sudo apt install -y \
    build-essential \
    gcc-aarch64-linux-gnu \
    binutils-aarch64-linux-gnu \
    make \
    bc \
    bison \
    flex \
    libssl-dev \
    libelf-dev \
    qemu-system-arm \
    rsync
```

Kiểm tra trình biên dịch chéo:

```bash
aarch64-linux-gnu-gcc --version
```

Kiểm tra QEMU:

```bash
qemu-system-aarch64 --version
```

### 6.3. Chuẩn bị mã nguồn Kernel

Dự án sử dụng mã nguồn Linux Kernel 7.0.0 và kiến trúc ARM64.

Thư mục mã nguồn Kernel được sử dụng trong ví dụ:

```text
$HOME/linux-7.0
```

Kiểm tra thư mục:

```bash
ls $HOME/linux-7.0
```

Kernel build tree phải được cấu hình và chuẩn bị phù hợp với phiên bản Kernel chạy trong máy ảo QEMU.

### 6.4. Biên dịch driver

Thực hiện tại thư mục gốc của dự án trên WSL2:

```bash
make prebuilt-all \
    KDIR=$HOME/linux-7.0 \
    ARCH=arm64 \
    CROSS_COMPILE=aarch64-linux-gnu-
```

Ý nghĩa các tham số:

| Tham số | Ý nghĩa |
|---|---|
| `prebuilt-all` | Biên dịch các thành phần theo mục tiêu được định nghĩa trong Makefile |
| `KDIR` | Đường dẫn đến Kernel build tree |
| `ARCH=arm64` | Kiến trúc đích ARM64 |
| `CROSS_COMPILE` | Tiền tố bộ công cụ biên dịch chéo |

**Lưu ý quan trọng:** Module phải được biên dịch với cấu hình và Kernel build tree tương thích với Kernel đang chạy trong máy ảo QEMU. Không sử dụng module biên dịch cho Kernel WSL2 x86_64 để nạp vào Kernel ARM64.

Kiểm tra các module đã biên dịch:

```bash
find driver -maxdepth 1 -name "*.ko" -type f
```

Kiểm tra kiến trúc module:

```bash
file driver/sbpipe.ko
```

### 6.5. Khởi động máy ảo QEMU

Trên WSL2, chạy:

```bash
sudo ./scripts/run_qemu.sh
```

Sau khi máy ảo khởi động, đăng nhập vào Debian GNU/Linux 12 ARM64.

Kiểm tra thông tin Kernel:

```bash
uname -a
```

Kiểm tra phiên bản Kernel:

```bash
uname -r
```

Kiểm tra kiến trúc:

```bash
uname -m
```

Kiểm tra số CPU:

```bash
nproc
```

Môi trường kiểm thử cần tương ứng với cấu hình:

```text
Kernel:       7.0.0
Architecture: aarch64
CPU:          4
```

### 6.6. Mount thư mục dự án vào máy ảo

Trong Debian 12 ARM64, tạo thư mục mount:

```bash
sudo mkdir -p /mnt/host
```

Mount thư mục chia sẻ Virtio 9p:

```bash
sudo mount -t 9p \
    -o trans=virtio,version=9p2000.L \
    hostshare /mnt/host
```

Kiểm tra thư mục đã mount:

```bash
mount | grep 9p
```

Kiểm tra nội dung:

```bash
ls /mnt/host
```

Di chuyển đến thư mục dự án:

```bash
cd /mnt/host/QuachThanhTuan_23020878_LTDKTB
```

Nếu thư mục dự án được mount trực tiếp tại `/mnt/host`, sử dụng:

```bash
cd /mnt/host
```

Cơ chế Virtio 9p cho phép máy ảo truy cập trực tiếp mã nguồn và các tệp đã biên dịch trên WSL2 mà không cần sao chép thủ công.

### 6.7. Biên dịch chương trình kiểm thử

Thực hiện trong Debian 12 ARM64 tại thư mục dự án:

```bash
gcc -Wall -Wextra -O2 -pthread \
    tests/test_sbpipe.c \
    -o tests/test_sbpipe
```

Kiểm tra chương trình đã được tạo:

```bash
ls -lh tests/test_sbpipe
```

Kiểm tra kiến trúc chương trình:

```bash
file tests/test_sbpipe
```

Chương trình kiểm thử phải tương thích với kiến trúc ARM64 của máy ảo.

## 7. Hướng dẫn chạy kiểm thử

### 7.1. Chạy toàn bộ bộ kiểm thử

Tại thư mục gốc dự án trong máy ảo, thực hiện:

```bash
sudo ./run_tests.sh --no-build
```

Đây là lệnh chạy bộ kiểm thử chính.

**Lưu ý:** Quá trình nạp và gỡ kernel module đã được tích hợp trong `run_tests.sh`. Script tự động quản lý vòng đời module trong quá trình thực hiện các test case. Người dùng không cần tự chạy `insmod` hoặc `rmmod` trước và sau khi kiểm thử.

Tùy chọn của script:

| Tùy chọn | Ý nghĩa |
|---|---|
| `--no-build` | Sử dụng module và chương trình kiểm thử đã được biên dịch trước |
| `--quick` | Chạy chế độ kiểm thử nhanh |
| `--stress-secs=N` | Thiết lập thời gian chạy stress test |

Ví dụ chạy chế độ kiểm thử nhanh:

```bash
sudo ./run_tests.sh --quick
```

Ví dụ thiết lập stress test 65 giây:

```bash
sudo ./run_tests.sh --stress-secs=65
```

Nếu chạy với `--no-build`, cần bảo đảm các tệp cần thiết đã được biên dịch trước.

### 7.2. Cấu trúc bộ kiểm thử

Bộ kiểm thử chính gồm **16 test case**, từ `TC-01` đến `TC-16`.

| Test case | Nội dung |
|---|---|
| TC-01 | Kiểm tra chức năng cơ bản của thiết bị |
| TC-02 | Kiểm tra thao tác đọc và ghi |
| TC-03 | Kiểm tra tính độc lập của hai thiết bị và cơ chế FIFO |
| TC-04 | Kiểm tra Blocking Read |
| TC-05 | Kiểm tra Blocking Write |
| TC-06 | Kiểm tra trạng thái EOF |
| TC-07 | Kiểm tra hoạt động khi bộ đệm đầy |
| TC-08 | Kiểm tra ghi nguyên tử và tính toàn vẹn dữ liệu đồng thời |
| TC-09 | Kiểm tra chế độ `O_NONBLOCK` |
| TC-10 | Kiểm tra ngắt thao tác chờ bằng tín hiệu |
| TC-11 | Kiểm tra xử lý lỗi truy cập bộ nhớ `EFAULT` |
| TC-12 | Kiểm tra trạng thái thông qua `poll()` |
| TC-13 | Kiểm tra tham chiếu module và giải phóng tài nguyên |
| TC-14 | Kiểm thử tải đồng thời |
| TC-15 | Kiểm thử dữ liệu với nhiều kích thước packet |
| TC-16 | Rà soát cảnh báo và lỗi Kernel |

Danh sách chi tiết về mục tiêu, cách thực hiện và điều kiện đạt của từng test case được trình bày trong:

[`docs/TEST_CASES.md`](docs/TEST_CASES.md)

### 7.3. Kiểm tra kết quả

Kết quả kiểm thử được lưu trong thư mục:

```text
logs/
```

Xem các kết quả PASS và FAIL:

```bash
grep -E "PASS|FAIL|FINAL RESULT" logs/latest_test_run.log
```

Kiểm tra mã thoát của lần chạy:

```bash
echo $?
```

Mã thoát `0` cho biết script kết thúc thành công.

Kết luận toàn bộ bộ kiểm thử đạt yêu cầu khi log thực tế xác nhận cả 16 test case đều thành công.

## 8. Kiểm chứng các biến thể driver có lỗi

Bên cạnh phiên bản driver chính thức, dự án xây dựng hai biến thể có lỗi nhằm đánh giá khả năng phát hiện lỗi của bộ kiểm thử.

### 8.1. Các biến thể lỗi

| Biến thể | Lỗi được mô phỏng | Ảnh hưởng |
|---|---|---|
| `nolock` | Loại bỏ cơ chế bảo vệ Mutex | Có thể gây Race Condition và làm sai lệch dữ liệu |
| `sleep_lock` | Giữ Mutex trong khi thực hiện thao tác chờ | Có thể gây tắc nghẽn do tiến trình khác không lấy được khóa |

### 8.2. Chạy kiểm chứng

Thực hiện trong máy ảo tại thư mục dự án:

```bash
sudo ./scripts/demo_bugs.sh --no-build
```

Tùy chọn `--no-build` sử dụng các module biến thể lỗi và chương trình kiểm thử đã được biên dịch trước.

Nếu chạy chế độ có biên dịch theo hỗ trợ của script:

```bash
sudo ./scripts/demo_bugs.sh
```

Script thực hiện kiểm chứng hai biến thể lỗi, chạy các kịch bản phù hợp và ghi nhận kết quả.

### 8.3. Ý nghĩa kiểm chứng

**Biến thể `nolock`:**

Cơ chế Mutex bảo vệ dữ liệu dùng chung bị loại bỏ. Khi nhiều tiến trình cùng truy cập Ring Buffer, các thao tác cập nhật chỉ số và dữ liệu có thể xảy ra tranh chấp.

**Biến thể `sleep_lock`:**

Mutex vẫn được giữ trong quá trình tiến trình chờ. Điều này có thể khiến tiến trình khác không lấy được khóa để thay đổi trạng thái cần thiết, dẫn đến tắc nghẽn.

Hai biến thể trên chỉ phục vụ mục đích thực nghiệm và kiểm chứng. Không sử dụng chúng thay cho driver chính thức.

## 9. Kiểm thử dung lượng Ring Buffer

Ngoài bộ kiểm thử chính gồm 16 test case, dự án có thể thực hiện kiểm tra riêng với các mức dung lượng Ring Buffer khác nhau.

Ví dụ:

```bash
sudo ./run_capacity_test.sh 512
```

```bash
sudo ./run_capacity_test.sh 1024
```

```bash
sudo ./run_capacity_test.sh 4096
```

```bash
sudo ./run_capacity_test.sh 8192
```

Các thử nghiệm này giúp đánh giá ảnh hưởng của dung lượng Ring Buffer đến khả năng hoạt động của driver.

**Lưu ý:** Kiểm thử dung lượng là phần kiểm tra tùy chọn, được thực hiện riêng và không tính vào 16 test case của `run_tests.sh`.

## 10. Kết quả thực nghiệm

Kết quả lần chạy kiểm thử được ghi nhận trong môi trường QEMU ARM64.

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

**Kết luận:** Theo kết quả thực nghiệm được ghi nhận, toàn bộ 16 test case đều đạt yêu cầu.

### 10.1. Kiểm thử tải đồng thời

TC-14 sử dụng 4 tiến trình ghi và 4 tiến trình đọc, hoạt động đồng thời trong 65 giây.

- Kích thước mỗi packet: 32 byte.
- Số packet ghi: 1.389.644.
- Số packet đọc: 1.389.644.
- Tổng dữ liệu ghi: 44.468.608 byte.
- Tổng dữ liệu đọc: 44.468.608 byte.
- Kết quả đối chiếu: `MATCH`.

Kết quả cho thấy dữ liệu được truyền giữa các tiến trình đọc và ghi được đối chiếu chính xác trong lần kiểm thử được ghi nhận.

### 10.2. Kiểm chứng lỗi đồng bộ hóa

Hai biến thể lỗi được sử dụng để đánh giá khả năng phát hiện lỗi:

| Biến thể | Nguyên nhân | Test phát hiện |
|---|---|---|
| `nolock` | Loại bỏ cơ chế bảo vệ Mutex | TC-08, TC-14 |
| `sleep_lock` | Giữ Mutex trong khi chờ | TC-04, TC-07 |

Kết quả kiểm chứng được ghi lại trong log của script mô phỏng lỗi.

## 11. Quản lý log

Thư mục `logs/` lưu kết quả kiểm thử và thông báo phát sinh trong quá trình hoạt động của Kernel.

| Tệp log | Nội dung |
|---|---|
| `test_run_*.log` | Kết quả của từng lần kiểm thử |
| `latest_test_run.log` | Kết quả kiểm thử gần nhất |
| `dmesg_*.log` | Thông báo Kernel tương ứng với từng lần kiểm thử |
| `latest_dmesg.log` | Kernel log gần nhất |
| `buggy_demo.log` | Kết quả kiểm chứng hai biến thể driver lỗi |

Có thể xem nhanh kết quả kiểm thử:

```bash
grep -E "PASS|FAIL|FINAL RESULT" logs/latest_test_run.log
```

Kiểm tra thông báo Kernel:

```bash
dmesg | tail -n 100
```

Các tệp log là cơ sở để đánh giá tính đúng đắn, độ ổn định và khả năng xử lý lỗi của trình điều khiển.

## 12. Các sự cố thường gặp

| Hiện tượng | Nguyên nhân và hướng xử lý |
|---|---|
| `Invalid module format` | Module không tương thích với Kernel đang chạy; kiểm tra phiên bản Kernel và `vermagic` |
| `No such file or directory` | Sai đường dẫn module, chương trình kiểm thử hoặc thư mục dự án |
| `Device or resource busy` | Thiết bị vẫn đang được tiến trình sử dụng |
| `Permission denied` | Thiếu quyền truy cập; kiểm tra quyền thực thi và quyền quản trị |
| `bad interpreter` | Script có thể sử dụng ký tự xuống dòng Windows; chạy `dos2unix` |
| `No rule to make target` | Kiểm tra đường dẫn Kernel build tree và tham số `KDIR` |
| Không tìm thấy `hostshare` | Kiểm tra cấu hình chia sẻ Virtio 9p trong QEMU |
| Không tìm thấy `/dev/sbpipe*` | Kiểm tra quá trình nạp module và tạo thiết bị |
| Kiểm thử bị treo | Kiểm tra Mutex, Wait Queue và điều kiện đánh thức |
| Kernel xuất hiện cảnh báo | Kiểm tra `dmesg` và log của lần kiểm thử tương ứng |

## 13. Hạn chế và hướng phát triển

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

## 14. Tài liệu tham khảo

1. Trường Đại học Công nghệ, ĐHQGHN, *Tài liệu thực hành Lập trình điều khiển thiết bị*.
2. J. Corbet, A. Rubini và G. Kroah-Hartman, *Linux Device Drivers*, ấn bản thứ 3, O'Reilly Media, 2005.
3. Linux Kernel Documentation – [Building External Modules](https://docs.kernel.org/kbuild/modules.html).
4. Linux Kernel Documentation – [Driver Basics](https://docs.kernel.org/driver-api/basics.html).
5. Linux Kernel Documentation – [The Linux Device Model](https://docs.kernel.org/driver-api/driver-model/).
6. Linux Kernel Documentation – [Mutex Design](https://docs.kernel.org/locking/mutex-design.html).
7. Linux Kernel Documentation – [Lockdep Design](https://docs.kernel.org/locking/lockdep-design.html).
8. QEMU Documentation – [System Emulation](https://www.qemu.org/docs/master/system/).

## 15. Thông tin mã nguồn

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
