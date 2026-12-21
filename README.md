# 🔧 SBPIPE — Linux Character Device Driver with Ring Buffer & Synchronization

> **A Linux Character Device Driver** implementing two independent pipe-like devices using circular buffers, mutex synchronization, wait queues, blocking/non-blocking I/O, polling and concurrent access handling.

🎓 **Final Project — Lập trình điều khiển thiết bị**  
Khoa Điện tử – Viễn thông, Trường Đại học Công nghệ, Đại học Quốc gia Hà Nội (VNU-UET)  
**Sinh viên:** Quách Thanh Tuấn — **MSSV:** 23020878  
**Học kỳ:** I, năm học 2026–2027

---

## 📑 Table of Contents

- [Overview](#-overview)
- [System Architecture](#-system-architecture)
- [Key Features](#-key-features)
- [Development Environment](#-development-environment)
- [Hardware and Software Configuration](#-hardware-and-software-configuration)
- [Technologies and Development Tools](#-technologies-and-development-tools)
- [Technical Details](#-technical-details)
  - [Character Device Architecture](#1-character-device-architecture)
  - [Ring Buffer Implementation](#2-ring-buffer-implementation)
  - [Mutex Synchronization](#3-mutex-synchronization)
  - [Wait Queue Mechanism](#4-wait-queue-mechanism)
  - [Blocking and Non-blocking I/O](#5-blocking-and-non-blocking-io)
  - [Atomic Write](#6-atomic-write)
  - [Polling Interface](#7-polling-interface)
  - [EOF and Module Lifetime](#8-eof-and-module-lifetime)
- [Directory Structure](#-directory-structure)
- [Build and Deployment](#-build-and-deployment)
- [Testing and Verification](#-testing-and-verification)
- [Synchronization Bug Demonstration](#-synchronization-bug-demonstration)
- [Experimental Results and Logs](#-experimental-results-and-logs)
- [Known Limitations](#-known-limitations)
- [References](#-references)
- [Author](#-author)

---

## 🎯 Overview

### 1. Project Introduction

`sbpipe` là một **Linux Character Device Driver** mô phỏng cơ chế truyền dữ liệu của pipe thông qua hai thiết bị ký tự độc lập.

Driver được phát triển từ nền tảng `simplebuf`, mở rộng với cơ chế quản lý dữ liệu bằng **Circular Buffer (Ring Buffer)** và các cơ chế đồng bộ hóa của Linux Kernel.

Hai thiết bị được đăng ký:

```text
/dev/sbpipe0
/dev/sbpipe1
```

Mỗi thiết bị có vùng lưu trữ và trạng thái hoạt động độc lập. Các tiến trình userspace có thể mở thiết bị, ghi dữ liệu, đọc dữ liệu và chờ các điều kiện I/O thông qua các system call tiêu chuẩn.

Mục tiêu của dự án không chỉ là xây dựng một character device có khả năng đọc và ghi dữ liệu, mà còn tập trung vào việc xử lý các tình huống truy cập đồng thời, quản lý trạng thái buffer và đảm bảo an toàn khi tài nguyên kernel được sử dụng bởi nhiều tiến trình.

### 2. Design Objectives

Các mục tiêu thiết kế chính:

- Xây dựng hai character device độc lập trên Linux Kernel.
- Triển khai ring buffer để lưu trữ dữ liệu theo nguyên tắc FIFO.
- Sử dụng mutex để bảo vệ các trạng thái dùng chung.
- Sử dụng wait queue để đồng bộ hóa reader và writer.
- Hỗ trợ blocking và non-blocking I/O.
- Hỗ trợ ghi nguyên tử với kích thước tối đa 64 byte trong điều kiện dung lượng phù hợp.
- Triển khai `poll()` để theo dõi trạng thái sẵn sàng đọc và ghi.
- Xử lý EOF khi writer cuối cùng đóng thiết bị và dữ liệu đã được đọc hết.
- Bảo vệ vòng đời kernel module khi vẫn còn file đang mở.
- Xây dựng test suite để đánh giá tính đúng đắn và khả năng chịu tải đồng thời.

### 3. Project Highlights

| Category | Implementation |
|---|---|
| Device Interface | Hai Linux Character Devices độc lập |
| Data Structure | Circular Buffer / Ring Buffer |
| Synchronization | Per-device Mutex |
| Process Waiting | Read Wait Queue và Write Wait Queue |
| I/O Model | Blocking và Non-blocking |
| Atomicity | Atomic write tối đa 64 byte khi đủ dung lượng |
| Event Notification | `poll()` |
| End-of-Stream | EOF dựa trên trạng thái writer và buffer |
| Resource Management | Module reference counting |
| Verification | Functional tests, concurrency tests và stress tests |
| Bug Validation | `nolock` và `sleep_lock` |

---

## 🏗️ System Architecture

### 1. Overall Architecture

Hệ thống được tổ chức theo mô hình Kernel Space – User Space.

```text
                  USER SPACE
┌─────────────────────────────────────────────────┐
│                 Test Program                    │
│                                                 │
│    open()    read()    write()    poll()         │
│                                                 │
│               test_sbpipe                       │
│                                                 │
│       Functional / Concurrent / Stress Tests    │
└────────────────────────┬────────────────────────┘
                         │
                         │ Linux System Calls
                         ▼
                  KERNEL SPACE
┌─────────────────────────────────────────────────┐
│              SBPIPE Kernel Module               │
│                                                 │
│  ┌────────────────────┐  ┌────────────────────┐ │
│  │     sbpipe0        │  │     sbpipe1        │ │
│  │                    │  │                    │ │
│  │   Ring Buffer      │  │   Ring Buffer      │ │
│  │   Mutex            │  │   Mutex            │ │
│  │   Read Wait Queue  │  │   Read Wait Queue  │ │
│  │   Write Wait Queue │  │   Write Wait Queue │ │
│  │                    │  │                    │ │
│  └────────────────────┘  └────────────────────┘ │
│                                                 │
│          Character Device Operations            │
│                                                 │
│       open / read / write / poll / release      │
└────────────────────────┬────────────────────────┘
                         │
                         ▼
                   Linux Kernel
```

### 2. Data Flow

Driver hoạt động theo mô hình Producer–Consumer:

```text
        WRITER PROCESS
              │
              │ write()
              ▼
      ┌─────────────────┐
      │                 │
      │   RING BUFFER   │
      │                 │
      │  FIFO Storage   │
      │                 │
      └─────────────────┘
              │
              │ read()
              ▼
         READER PROCESS
```

Writer đưa dữ liệu vào buffer. Reader lấy dữ liệu theo thứ tự FIFO.

Khi buffer đầy, writer có thể chờ cho đến khi reader giải phóng dung lượng. Khi buffer rỗng, reader có thể chờ writer cung cấp dữ liệu mới.

Hai wait queue được sử dụng để quản lý riêng hai loại điều kiện chờ này.

### 3. Device Isolation

Hai thiết bị hoạt động độc lập:

```text
/dev/sbpipe0                  /dev/sbpipe1
     │                             │
     ▼                             ▼
┌──────────────┐             ┌──────────────┐
│ Ring Buffer  │             │ Ring Buffer  │
│ Mutex        │             │ Mutex        │
│ Read WQ      │             │ Read WQ      │
│ Write WQ     │             │ Write WQ     │
└──────────────┘             └──────────────┘
```

Mỗi thiết bị có mutex và wait queue riêng, do đó thao tác đồng bộ hóa trên một thiết bị không cần sử dụng chung trạng thái bảo vệ với thiết bị còn lại.

---

## ✨ Key Features

| Category | Feature | Description |
|---|---|---|
| **Device Management** | Multiple Devices | Hai thiết bị `/dev/sbpipe0` và `/dev/sbpipe1` |
| **Data Storage** | Circular Buffer | Quản lý dữ liệu tuần tự theo FIFO |
| **Configuration** | Module Parameter | Cho phép cấu hình dung lượng buffer |
| **Synchronization** | Mutex | Bảo vệ trạng thái dùng chung |
| **Process Scheduling** | Wait Queue | Chờ dữ liệu hoặc dung lượng buffer |
| **I/O** | Blocking I/O | Tiến trình chờ khi điều kiện I/O chưa thỏa mãn |
| **I/O** | Non-blocking I/O | Trả về `EAGAIN` khi chưa thể thực hiện |
| **Atomicity** | Atomic Write | Hỗ trợ ghi nguyên tử tối đa 64 byte khi đủ chỗ |
| **Event Notification** | Polling | Thông báo khả năng đọc và ghi |
| **Stream Handling** | EOF | Xử lý kết thúc luồng dữ liệu |
| **File Management** | Stream Device | Không hỗ trợ seek thông thường |
| **Module Safety** | Reference Counting | Ngăn unload module khi còn file đang mở |
| **Verification** | Stress Testing | Kiểm tra hoạt động đồng thời |
| **Bug Detection** | Bug Demonstration | Đánh giá khả năng phát hiện lỗi đồng bộ hóa |

---

## 🖥️ Development Environment

Dự án được phát triển trên Windows thông qua WSL2 và kiểm thử trên máy ảo Debian 12 ARM64 sử dụng QEMU.

### 1. Host and Guest Architecture

```text
┌───────────────────────────────────────────────┐
│                WINDOWS HOST                   │
│                                               │
│  ┌─────────────────────────────────────────┐  │
│  │               WSL2                      │  │
│  │                                         │  │
│  │  Ubuntu Linux                           │  │
│  │  x86-64                                 │  │
│  │                                         │  │
│  │  - Source Code                          │  │
│  │  - Git / GitHub                         │  │
│  │  - Linux Kernel 7.0 Source              │  │
│  │  - ARM64 Cross Compiler                 │  │
│  │  - QEMU Launcher                        │  │
│  └────────────────────┬────────────────────┘  │
│                       │                       │
│                       │ QEMU                  │
│                       ▼                       │
│  ┌─────────────────────────────────────────┐  │
│  │             QEMU ARM64                  │  │
│  │                                         │  │
│  │  Debian 12                              │  │
│  │  Linux Kernel 7.0.0                     │  │
│  │                                         │  │
│  │  - Load sbpipe.ko                       │  │
│  │  - Access /dev/sbpipe0, /dev/sbpipe1    │  │
│  │  - Compile test_sbpipe                  │  │
│  │  - Run functional tests                 │  │
│  │  - Run concurrency and stress tests     │  │
│  │  - Collect dmesg                        │  │
│  └─────────────────────────────────────────┘  │
└───────────────────────────────────────────────┘
```

### 2. Environment Configuration

| Component | Configuration |
|---|---|
| Host OS | Windows + WSL2 |
| Linux Host | Ubuntu |
| Host Architecture | x86-64 |
| Emulator | QEMU 10.2.1 |
| Machine Type | ARM64 `virt` |
| CPU Model | Cortex-A57 |
| CPU Count | 4 |
| RAM | 2048 MB |
| Guest OS | Debian 12 ARM64 |
| Kernel Version | Linux 7.0.0 |
| Cross Compiler | `aarch64-linux-gnu-gcc` |
| Shared Directory | Virtio 9p |
| Guest Project Path | `/mnt/host` |

### 3. Host and Guest Responsibilities

**WSL2 — Development Environment**

- Quản lý mã nguồn dự án.
- Quản lý repository bằng Git.
- Chứa kernel source Linux 7.0.
- Cross-compile kernel module ARM64.
- Khởi động máy ảo QEMU.

**Debian 12 ARM64 — Testing Environment**

- Chạy Linux Kernel 7.0.0.
- Nạp và gỡ kernel module.
- Truy cập character device.
- Biên dịch chương trình kiểm thử userspace.
- Chạy functional tests và stress tests.
- Kiểm tra kernel log.

### 4. Shared Directory

Dự án sử dụng Virtio 9p để chia sẻ source code giữa WSL và QEMU.

```text
WSL:
~/QuachThanhTuan_23020878_BTL
              │
              │ Virtio 9p
              ▼
QEMU Debian:
/mnt/host
```

Nhờ cơ chế này, source code được quản lý tại WSL nhưng có thể truy cập trực tiếp từ guest.

---

## ⚙️ Hardware and Software Configuration

### 1. Software Environment

| Component | Version / Configuration | Role |
|---|---|---|
| Linux Kernel | 7.0.0 | Kernel chạy trong guest |
| Debian | 12 ARM64 | Guest operating system |
| QEMU | 10.2.1 | ARM64 system emulation |
| GCC | `aarch64-linux-gnu-gcc` | Cross compilation |
| GNU Make | Build system | Build driver và test |
| WSL2 | Ubuntu | Development host |
| Git | Git repository | Version control |

### 2. Driver Configuration

| Parameter | Description |
|---|---|
| Device count | 2 |
| Device 0 | `/dev/sbpipe0` |
| Device 1 | `/dev/sbpipe1` |
| Default capacity | 4096 byte theo cấu hình hiện tại |
| Atomic write limit | 64 byte |
| Synchronization | Mutex |
| Reader waiting | Read wait queue |
| Writer waiting | Write wait queue |

Dung lượng buffer có thể được thay đổi khi nạp module thông qua module parameter `capacity`, ví dụ:

```bash
sudo insmod driver/sbpipe.ko capacity=512
```

Giá trị thực tế cần nằm trong giới hạn mà mã nguồn driver cho phép.

---

## 🛠️ Technologies and Development Tools

| Tool | Type | Role |
|---|---|---|
| C | Programming Language | Cài đặt kernel driver và test program |
| Linux Kernel API | Kernel Development | Character device, mutex, wait queue |
| WSL2 | Development Environment | Môi trường Linux trên Windows |
| QEMU | System Emulator | Giả lập hệ thống ARM64 |
| Debian 12 | Guest OS | Môi trường chạy driver |
| GCC | Compiler | Biên dịch userspace test |
| ARM64 Cross GCC | Cross Compiler | Build kernel module ARM64 |
| GNU Make | Build Automation | Quản lý quá trình build |
| pthread | Concurrency Library | Tạo các luồng kiểm thử đồng thời |
| Git | Version Control | Quản lý source code |
| GitHub | Repository Hosting | Lưu trữ và chia sẻ dự án |
| Shell Script | Automation | Tự động hóa kiểm thử và demo |
| `dmesg` | Kernel Diagnostics | Kiểm tra thông báo kernel |

---

## 🔬 Technical Details

### 1. Character Device Architecture

Linux Character Device cho phép chương trình userspace tương tác với thiết bị thông qua các system call tiêu chuẩn.

Trong SBPIPE, driver cung cấp các thao tác chính:

| Operation | Purpose |
|---|---|
| `open()` | Mở thiết bị |
| `read()` | Đọc dữ liệu từ ring buffer |
| `write()` | Ghi dữ liệu vào ring buffer |
| `poll()` | Kiểm tra trạng thái sẵn sàng I/O |
| `release()` | Đóng file và cập nhật trạng thái reader/writer |

Các thao tác được liên kết với callback trong cấu trúc file operations của Linux Kernel.

Quá trình truy cập:

```text
Userspace Application
        │
        │ open("/dev/sbpipe0")
        ▼
Linux VFS
        │
        ▼
SBPIPE File Operations
        │
        ├── open()
        ├── read()
        ├── write()
        ├── poll()
        └── release()
```

Driver sử dụng cơ chế đăng ký character device của kernel để cung cấp device node cho userspace.

### 2. Ring Buffer Implementation

Ring buffer là cấu trúc dữ liệu có kích thước cố định, sử dụng vùng nhớ theo cơ chế vòng tròn.

Mỗi thiết bị có một ring buffer độc lập.

**State variables:**

| Variable | Meaning |
|---|---|
| `head` | Vị trí ghi tiếp theo |
| `tail` | Vị trí đọc tiếp theo |
| `count` | Số byte hiện có |
| `capacity` | Tổng dung lượng buffer |

**Buffer invariants:**

```text
0 <= count <= capacity

head < capacity

tail < capacity
```

**Write operation:**

```text
          head
            │
            ▼
+---+---+---+---+---+---+---+---+
| D | D | D |   |   |   | D | D |
+---+---+---+---+---+---+---+---+
            │
            └── Next write position
```

Khi ghi dữ liệu, `head` được cập nhật sau khi dữ liệu được đưa vào buffer.

**Read operation:**

```text
          tail
            │
            ▼
+---+---+---+---+---+---+---+---+
| D | D | D |   |   |   | D | D |
+---+---+---+---+---+---+---+---+
            │
            └── Next read position
```

Khi đọc dữ liệu, `tail` được cập nhật và số byte còn lại trong buffer giảm tương ứng.

**Wrap-around:**

Khi vị trí đọc hoặc ghi đến cuối buffer, chỉ số quay lại đầu vùng nhớ.

```c
index = (index + length) % capacity;
```

Điều này cho phép tái sử dụng vùng nhớ mà không cần dịch chuyển dữ liệu.

### 3. Mutex Synchronization

Khi nhiều tiến trình truy cập cùng một thiết bị, các biến trạng thái ring buffer có thể bị thay đổi đồng thời.

Nếu không có bảo vệ, có thể xảy ra race condition.

Các biến cần được bảo vệ bao gồm:

- `head`
- `tail`
- `count`
- Nội dung ring buffer
- Số lượng reader và writer

SBPIPE sử dụng mutex riêng cho từng thiết bị.

**Synchronization model:**

```text
       Process A              Process B
           │                      │
           ▼                      ▼
      mutex_lock()           mutex_lock()
           │                      │
           ▼                      │
      Access Buffer               │
           │                      │
           ▼                      │
      Update State                │
           │                      │
           ▼                      │
      mutex_unlock()              │
                                  ▼
                            Acquire Mutex
                                  │
                                  ▼
                             Access Buffer
```

Mutex đảm bảo tại một thời điểm chỉ có một luồng thực hiện phần cập nhật trạng thái được bảo vệ.

**Why Mutex Instead of Spinlock?**

Các thao tác `copy_to_user()` và `copy_from_user()` có thể gây page fault và có khả năng ngủ.

Vì vậy, mutex phù hợp hơn spinlock trong các vùng xử lý có khả năng ngủ.

Không được thực hiện thao tác có khả năng ngủ trong khi giữ spinlock.

### 4. Wait Queue Mechanism

Wait queue được sử dụng để quản lý các tiến trình đang chờ điều kiện I/O.

SBPIPE có hai wait queue cho mỗi thiết bị:

| Wait Queue | Purpose |
|---|---|
| `read_wq` | Reader chờ khi buffer rỗng |
| `write_wq` | Writer chờ khi buffer không đủ dung lượng |

**Reader waiting:**

```text
Reader calls read()
        │
        ▼
 Is buffer empty?
      /     \
    Yes      No
     │        │
     ▼        ▼
 Wait Queue  Read Data
     │
     ▼
 Writer writes data
     │
     ▼
 Wake up reader
     │
     ▼
 Recheck condition
     │
     ▼
 Read Data
```

**Writer waiting:**

```text
Writer calls write()
        │
        ▼
 Is space available?
      /       \
    No         Yes
     │          │
     ▼          ▼
 Wait Queue   Write Data
     │
     ▼
 Reader consumes data
     │
     ▼
 Wake up writer
     │
     ▼
 Recheck condition
     │
     ▼
 Write Data
```

Driver sử dụng `wait_event_interruptible()` để chờ điều kiện.

Một nguyên tắc quan trọng là không giữ mutex trong khi ngủ chờ điều kiện mà một tiến trình khác cần mutex để thay đổi.

Sau khi được đánh thức, tiến trình cần kiểm tra lại điều kiện vì trạng thái buffer có thể đã thay đổi.

### 5. Blocking and Non-blocking I/O

SBPIPE hỗ trợ hai phương thức I/O.

**Blocking I/O**

Khi buffer rỗng:

- Reader chờ cho đến khi có dữ liệu hoặc điều kiện EOF.

Khi buffer không đủ chỗ:

- Writer chờ cho đến khi reader giải phóng đủ dung lượng.

**Non-blocking I/O**

Khi thiết bị được mở với `O_NONBLOCK`:

| Operation | Condition | Result |
|---|---|---|
| `read()` | Buffer rỗng, chưa EOF | `EAGAIN` |
| `write()` | Không đủ dung lượng | `EAGAIN` |
| `read()` | Có dữ liệu | Đọc dữ liệu hiện có |

Non-blocking I/O cho phép userspace chủ động quản lý thời điểm thực hiện thao tác, thay vì bị chặn chờ điều kiện.

### 6. Atomic Write

SBPIPE hỗ trợ atomic write đối với yêu cầu ghi có kích thước tối đa 64 byte, khi dung lượng buffer phù hợp.

Mục tiêu là đảm bảo một yêu cầu ghi thuộc phạm vi hỗ trợ không bị chia nhỏ thành nhiều phần do buffer chưa đủ chỗ.

Nguyên tắc xử lý:

1. Xác định kích thước yêu cầu ghi.
2. Kiểm tra dung lượng còn trống.
3. Nếu đủ chỗ, thực hiện ghi dữ liệu.
4. Nếu chưa đủ chỗ, writer chờ hoặc nhận `EAGAIN` tùy chế độ I/O.

Đối với blocking write, driver cần chờ đủ dung lượng theo điều kiện nguyên tử trước khi đưa dữ liệu vào buffer.

Đối với non-blocking write, driver không chờ và trả về `EAGAIN` nếu chưa đáp ứng được điều kiện.

### 7. Polling Interface

Driver hỗ trợ `poll()` để userspace có thể kiểm tra trạng thái thiết bị.

Các trạng thái chính:

| Event | Meaning |
|---|---|
| `POLLIN` | Có dữ liệu để đọc |
| `POLLOUT` | Có dung lượng để ghi |
| `POLLHUP` | Không còn writer |

Trong callback polling, driver đăng ký các wait queue liên quan để hệ thống có thể đánh thức tiến trình khi trạng thái I/O thay đổi.

Ứng dụng userspace có thể sử dụng `poll()` hoặc `select()` để theo dõi thiết bị mà không cần liên tục gọi `read()` hoặc `write()`.

### 8. EOF and Module Lifetime

**EOF handling**

EOF được xác định dựa trên số lượng writer và trạng thái ring buffer.

Khi writer cuối cùng đóng thiết bị:

1. Số lượng writer được cập nhật.
2. Reader đang chờ được đánh thức.
3. Reader kiểm tra trạng thái thiết bị.
4. Nếu buffer còn dữ liệu, reader tiếp tục đọc.
5. Khi buffer rỗng và không còn writer, reader nhận EOF.

Điều này đảm bảo dữ liệu đã được ghi vẫn có thể được đọc hết trước khi kết thúc luồng.

**Module lifetime**

Kernel module cần được giữ trong bộ nhớ khi còn file đang sử dụng callback của driver.

SBPIPE sử dụng cơ chế quản lý tham chiếu module gắn với vòng đời file đang mở.

Vì vậy, nếu vẫn còn file descriptor đang hoạt động, lệnh:

```bash
sudo rmmod sbpipe
```

có thể trả về:

```text
Device or resource busy
```

Đây là hành vi cần thiết để tránh giải phóng module khi vẫn còn tiến trình sử dụng thiết bị.

---

## 📂 Directory Structure

```text
QuachThanhTuan_23020878_BTL/
│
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

### Main Source Files

| File | Description |
|---|---|
| `driver/sbpipe.c` | Main Linux character device driver |
| `driver/Makefile` | Kernel module build configuration |
| `tests/test_sbpipe.c` | Userspace functional and concurrency tests |
| `tests/Makefile` | Test program build rules |
| `scripts/run_qemu.sh` | QEMU ARM64 launcher for WSL |
| `scripts/run_qemu.ps1` | PowerShell QEMU launcher |
| `scripts/demo_bugs.sh` | Synchronization bug demonstration |
| `run_tests.sh` | Main automated test runner |
| `logs/` | Test outputs and kernel diagnostics |

**Note:** Các file `.ko`, binary và log có thể được tạo trong quá trình build/test. Việc lưu chúng trong GitHub phụ thuộc vào cấu hình repository và mục đích bàn giao.

---

## 🚀 Build and Deployment

### 1. Install Development Dependencies

Trên Ubuntu WSL2:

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

Kiểm tra compiler:

```bash
aarch64-linux-gnu-gcc --version
qemu-system-aarch64 --version
```

### 2. Prepare Kernel and Root Filesystem

Kiểm tra kernel image:

```bash
ls -lh ~/linux-7.0/arch/arm64/boot/Image
```

Kiểm tra root filesystem:

```bash
ls -lh ~/rootfs-arm64.img
```

### 3. Cross-Compile Kernel Module

Từ WSL:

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

modinfo driver/sbpipe.ko

modinfo driver/sbpipe.ko | grep vermagic
```

**Important:** Module cần được build với kernel build tree tương ứng với Linux 7.0.0 ARM64 đang chạy trong QEMU.

Không sử dụng kernel headers mặc định của WSL để build module cho guest ARM64.

### 4. Start QEMU ARM64

```bash
cd ~/QuachThanhTuan_23020878_BTL

sudo ./scripts/run_qemu.sh
```

Sau khi Debian guest khởi động, đăng nhập vào hệ thống.

### 5. Mount Shared Project Directory

Trong Debian:

```bash
sudo mkdir -p /mnt/host

sudo mount -t 9p \
    -o trans=virtio,version=9p2000.L \
    hostshare /mnt/host

cd /mnt/host
```

Kiểm tra:

```bash
ls -la
```

### 6. Compile Userspace Test

Trong Debian guest:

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

Nên biên dịch binary trong guest để tránh lỗi không tương thích GLIBC giữa WSL và Debian.

### 7. Load Driver Manually

```bash
sudo insmod driver/sbpipe.ko
```

Kiểm tra thiết bị:

```bash
ls -l /dev/sbpipe0 /dev/sbpipe1
```

Kiểm tra module:

```bash
lsmod | grep sbpipe
```

Kiểm tra parameter:

```bash
cat /sys/module/sbpipe/parameters/capacity
```

Gỡ module:

```bash
sudo rmmod sbpipe
```

---

## 🧪 Testing and Verification

### 1. Testing Strategy

Bộ kiểm thử được chia thành các nhóm chức năng:

| Test Category | Verification Objective |
|---|---|
| Device Initialization | Kiểm tra đăng ký thiết bị và device node |
| Device Isolation | Kiểm tra tính độc lập của hai thiết bị |
| FIFO Ordering | Kiểm tra thứ tự dữ liệu |
| Ring Buffer | Kiểm tra wrap-around và quản lý dung lượng |
| Stream Behavior | Kiểm tra thao tác seek không được hỗ trợ |
| Blocking I/O | Kiểm tra tiến trình chờ điều kiện |
| Non-blocking I/O | Kiểm tra phản hồi `EAGAIN` |
| Atomic Write | Kiểm tra tính nguyên tử của thao tác ghi |
| Polling | Kiểm tra trạng thái sẵn sàng đọc/ghi |
| EOF | Kiểm tra trạng thái kết thúc luồng |
| Concurrent I/O | Kiểm tra nhiều reader và writer |
| Module Lifecycle | Kiểm tra khả năng unload module |
| Stress Testing | Kiểm tra độ ổn định dưới tải đồng thời |
| Kernel Diagnostics | Kiểm tra warning và lỗi kernel |

### 2. Quick Test

Chạy trong Debian guest:

```bash
sudo ./run_tests.sh --no-build --quick
```

Chế độ này giảm thời gian stress test xuống khoảng 5 giây theo cấu hình hiện tại.

Phù hợp để kiểm tra nhanh sau khi chỉnh sửa driver.

### 3. Full Test

```bash
sudo ./run_tests.sh --no-build
```

Thời gian stress test mặc định theo cấu hình hiện tại là 65 giây.

Chế độ full test được sử dụng để đánh giá tổng thể driver.

### 4. Available Options

| Option | Description |
|---|---|
| `--no-build` | Sử dụng module và binary đã biên dịch |
| `--quick` | Chạy stress test ngắn |
| `--stress-secs=N` | Thiết lập thời gian stress test |
| `--help` | Hiển thị hướng dẫn |

### 5. Inspect Test Results

Lọc các dòng PASS/FAIL:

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

Kết quả thành công có thể được tổng hợp theo dạng:

```text
[PASS] TC-01
[PASS] TC-02
[PASS] TC-03
...
FINAL RESULT: ALL TESTS PASSED
```

Số lượng và tên test case phụ thuộc vào phiên bản cuối cùng của `tests/test_sbpipe.c` và `run_tests.sh`.

---

## 🐛 Synchronization Bug Demonstration

### 1. Purpose

Một mục tiêu quan trọng của dự án là đánh giá không chỉ khả năng hoạt động của driver chuẩn mà còn khả năng phát hiện lỗi đồng bộ hóa.

Để thực hiện điều này, dự án sử dụng các phiên bản kernel module được cấu hình cố tình chứa lỗi.

Các phiên bản này giúp kiểm tra liệu test suite có thể phát hiện hành vi không đúng khi cơ chế bảo vệ dữ liệu dùng chung bị triển khai sai hay không.

### 2. Implemented Bug Modes

| Bug Mode | Description | Expected Problem |
|---|---|---|
| `nolock` | Thiếu bảo vệ mutex | Race condition, sai trạng thái buffer |
| `sleep_lock` | Ngủ trong khi vẫn giữ mutex | Deadlock hoặc tiến trình bị treo |

### 3. `nolock` — Missing Synchronization

Ở chế độ này, một số thao tác truy cập trạng thái dùng chung không được bảo vệ bằng mutex.

Khi nhiều tiến trình cùng đọc và ghi, các thao tác có thể xen kẽ không đúng thứ tự.

Các hậu quả có thể bao gồm:

- Sai lệch trạng thái ring buffer.
- Mất dữ liệu.
- Dữ liệu bị đọc sai.
- Kết quả không nhất quán khi chạy đồng thời.

### 4. `sleep_lock` — Sleeping While Holding Mutex

Ở chế độ này, driver cố tình giữ mutex trong khi thực hiện thao tác có khả năng ngủ.

Nếu tiến trình khác cần mutex để thay đổi điều kiện chờ, hệ thống có thể xảy ra deadlock.

Bug này minh họa tầm quan trọng của việc tổ chức đúng trình tự khóa, mở khóa và chờ điều kiện trong kernel driver.

### 5. Run Bug Demonstration

Trong Debian guest:

```bash
cd /mnt/host

sudo ./scripts/demo_bugs.sh --no-build
```

Các module được sử dụng:

```text
driver/sbpipe_nolock.ko
driver/sbpipe_sleep_lock.ko
```

### 6. Inspect Bug Demonstration Log

```bash
cat logs/buggy_demo.log
```

Các thông báo `[EXPECTED FAIL]` biểu thị một trường hợp kiểm thử đã phát hiện hành vi sai hoặc tình huống lỗi dự kiến trong biến thể driver cố tình chứa bug.

**Important:** Biến thể `sleep_lock` có thể khiến tiến trình bị treo. Sau demo, nên khởi động lại QEMU trước khi chạy kiểm thử driver chuẩn.

Kết quả demo bug không được sử dụng thay thế kết quả kiểm thử của `sbpipe.ko`.

---

## 📊 Experimental Results and Logs

### 1. Test Result Evaluation

Kết quả kiểm thử cần được đánh giá trên nhiều khía cạnh:

| Evaluation | Expected Observation |
|---|---|
| Device Initialization | Hai thiết bị được khởi tạo đúng |
| Device Isolation | Dữ liệu giữa hai thiết bị độc lập |
| FIFO | Dữ liệu đọc đúng thứ tự |
| Ring Buffer | Không vượt quá dung lượng buffer |
| Blocking I/O | Tiến trình chờ đúng điều kiện |
| Non-blocking I/O | Trả về `EAGAIN` khi chưa sẵn sàng |
| Atomic Write | Đáp ứng điều kiện ghi nguyên tử được hỗ trợ |
| Poll | Phản ánh trạng thái đọc/ghi |
| EOF | Reader nhận EOF sau khi dữ liệu đã hết và không còn writer |
| Concurrent I/O | Không xuất hiện sai lệch dữ liệu ngoài dự kiến |
| Module Lifecycle | Module không bị unload khi còn file đang mở |
| Kernel Diagnostics | Không có warning hoặc lỗi kernel do driver gây ra |

### 2. Log Organization

```text
logs/
│
├── latest_test_run.log
├── latest_dmesg.log
└── buggy_demo.log
```

Các log có vai trò:

- `latest_test_run.log`: kết quả test runner.
- `latest_dmesg.log`: thông báo kernel được thu thập.
- `buggy_demo.log`: kết quả demo biến thể driver có lỗi.

### 3. Kernel Warning Check

```bash
grep -nE \
    '\[FAIL\]|WARNING:|BUG:|Oops|Call Trace' \
    logs/latest_test_run.log \
    logs/latest_dmesg.log
```

Việc kiểm tra kernel log là cần thiết vì một test userspace có thể kết thúc mà chưa phản ánh đầy đủ những vấn đề xảy ra trong kernel.

Kết quả cuối cùng nên được xác nhận bằng cả test summary, trạng thái unload module và kernel diagnostics.

---

## 🚧 Known Limitations

### 1. Current Limitations

- Driver hoạt động trong phạm vi môi trường Linux Kernel và cấu hình QEMU ARM64 đã thiết lập.
- Atomic write tối đa 64 byte phụ thuộc vào dung lượng buffer thực tế.
- Stress test có thể phát hiện nhiều lỗi đồng bộ hóa nhưng không chứng minh tuyệt đối rằng driver không có race condition trong mọi tình huống.
- Các biến thể `nolock` và `sleep_lock` được sử dụng cho mục đích minh họa lỗi, không dùng trong vận hành bình thường.
- Kết quả test cần được đánh giá theo đúng phiên bản source code và cấu hình build tương ứng.

### 2. Future Improvements

Các hướng phát triển có thể xem xét:

- Mở rộng test suite với nhiều tình huống concurrency phức tạp hơn.
- Bổ sung kiểm thử dài hạn với nhiều cấu hình buffer.
- Kiểm thử trên nhiều phiên bản kernel Linux.
- Tăng cường kiểm tra race condition bằng các công cụ hỗ trợ debug kernel.
- Bổ sung cơ chế thống kê số lần read/write và trạng thái buffer.
- Cải thiện tự động hóa build, test và thu thập log.
- Đánh giá hiệu năng khi có nhiều reader và writer cùng hoạt động.

---

## 📚 References

**Linux Kernel Documentation**

[1] Linux Kernel Documentation, *Linux Device Drivers — Character Devices*.  
https://docs.kernel.org/driver-api/char/index.html

[2] Linux Kernel Documentation, *The Linux Kernel API*.  
https://docs.kernel.org/core-api/kernel-api.html

[3] Linux Kernel Documentation, *Mutex Design*.  
https://docs.kernel.org/locking/mutex-design.html

[4] Linux Kernel Documentation, *Wait Queue*.  
https://docs.kernel.org/

[5] Linux Kernel Documentation, *VFS — Virtual Filesystem*.  
https://docs.kernel.org/filesystems/vfs.html

[6] Linux Kernel Documentation, *Kernel Hacking and Locking*.  
https://docs.kernel.org/kernel-hacking/locking.html

**Development Tools**

[7] QEMU Documentation, *System Emulation*.  
https://www.qemu.org/docs/master/system/

[8] Debian Documentation.  
https://www.debian.org/doc/

[9] GNU Compiler Collection Documentation.  
https://gcc.gnu.org/onlinedocs/

[10] Git Documentation.  
https://git-scm.com/doc

[11] GitHub Documentation.  
https://docs.github.com/

---

## 👨‍💻 Author

**Quách Thanh Tuấn**

| Information | Details |
|---|---|
| Student ID | 23020878 |
| University | University of Engineering and Technology — VNU |
| Faculty | Electronics and Telecommunications |
| Course | Lập trình điều khiển thiết bị |
| Academic Year | 2026–2027 |
| Project | SBPIPE — Linux Character Device Driver |

**GitHub Repository:**  
[https://github.com/TuanZcode/QuachThanhTuan_23020878_BTL](https://github.com/TuanZcode/QuachThanhTuan_23020878_BTL)

---

<p align="center">
  <b>SBPIPE — Linux Character Device Driver</b><br>
  Ring Buffer · Mutex Synchronization · Wait Queues · Concurrent I/O
</p>

<p align="center">
  <i>Final Project — Lập trình điều khiển thiết bị</i><br>
  <i>University of Engineering and Technology — VNU Hanoi</i>
</p>
