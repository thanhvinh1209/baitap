# Samsung Innovation Campus (SIC) - IoT Program (Chapter 4)
## Bài Tập Thực Hành: Raspberry Pi với Python

Dự án này chứa mã nguồn hoàn chỉnh cho 3 bài tập thực hành trong chương trình **Samsung Innovation Campus - Vạn Vật Kết Nối (IoT)**, cụ thể là Chương 4: Lập trình Raspberry Pi bằng Python.

Các bài tập được thiết kế thông minh với **Chế độ giả lập (Simulation Mode)** tích hợp, cho phép bạn chạy thử, gỡ lỗi và demo trực tiếp trên máy tính cá nhân (Windows/macOS) trước khi nạp vào mạch Raspberry Pi thật.

---

## 📋 Danh Sách Bài Tập

### 📍 Bài 1: Đọc Cảm Biến DHT11 & Ghi Log Hệ Thống
- **Mô tả:** Đọc dữ liệu nhiệt độ và độ ẩm từ cảm biến DHT11 nối với Raspberry Pi. Hệ thống ghi lại lịch sử đo đạc vào file `log.txt` định dạng chuẩn.
- **Định dạng ghi log:** `yyyy-mm-dd hh-mm-ss xxoC xx%` *(thời gian lấy từ hệ thống).*
- **Mã nguồn:** [`bai1_dht11_logger.py`](./bai1_dht11_logger.py)

### 📍 Bài 2: Mô Hình Hóa Dữ Liệu Log Dạng Đồ Thị Line
- **Mô tả:** Đọc dữ liệu từ file `log.txt` do Bài 1 tạo ra và sử dụng thư viện `matplotlib` để trực quan hóa dữ liệu dưới dạng biểu đồ đường (line chart) với hai trục Y độc lập (trục trái biểu thị Nhiệt độ, trục phải biểu thị Độ ẩm).
- **Tính năng phụ:** Tự động lưu biểu đồ trực quan ra file ảnh `chart.png`.
- **Mã nguồn:** [`bai2_data_visualizer.py`](./bai2_data_visualizer.py)

### 📍 Bài 3: Chuyển Đổi Giọng Nói Thành Văn Bản (Speech-to-Text)
- **Mô tả:** Thu âm lệnh điều khiển dài 2 giây từ microphone (hoặc đọc file `input.wav` có sẵn) và gửi đến mô hình OpenAI Whisper API để nhận dạng giọng nói, chuyển đổi thành văn bản hiển thị lên Terminal.
- **Mã nguồn:** [`bai3_speech_to_text.py`](./bai3_speech_to_text.py)

---

## 🛠️ Sơ Đồ Đấu Nối Phần Cứng (Trên Raspberry Pi)

### 1. Đấu nối cảm biến DHT11 (Bài 1)
| Chân cảm biến DHT11 | Chân Raspberry Pi | Ghi chú |
| :--- | :--- | :--- |
| **VCC** | **5V Power** (Chân số 2 hoặc 4) | Nguồn cấp cho cảm biến |
| **GND** | **Ground** (Chân số 6 hoặc 9) | Chân nối đất |
| **DOUT (Data)** | **GPIO 20** (Chân số 38) | Chân truyền tín hiệu dữ liệu |

### 2. Thiết bị âm thanh (Bài 3)
- Kết nối **Microphone USB** trực tiếp vào một trong các cổng USB của Raspberry Pi.
- Kiểm tra kết nối bằng lệnh: `arecord -l`

---

## ⚙️ Hướng Dẫn Cài Đặt Thư Viện

### 1. Cài đặt các gói hệ thống (Chỉ áp dụng trên Raspberry Pi)
Đảm bảo hệ thống Raspberry Pi của bạn đã được cài đặt các thư viện xử lý âm thanh cấp thấp:
```bash
sudo apt-get update
# Cài đặt thư viện âm thanh
sudo apt-get install -y libportaudio2 libportaudiocpp0 portaudio19-dev
# Cài đặt thư viện xử lý toán học
sudo apt-get install -y libatlas-base-dev
```

### 2. Cài đặt thư viện Python (Chạy được trên cả PC và Pi)
Cài đặt các gói thư viện Python cần thiết thông qua `pip`:
```bash
pip install matplotlib numpy openai sounddevice wavio
```
*(Lưu ý: Nếu chạy trên Raspberry Pi thật, bạn cần cài đặt thêm thư viện đọc cảm biến của Adafruit: `pip install Adafruit_DHT`)*

---

## 🚀 Hướng Dẫn Chạy Chương Trình

### Bài 1: Chạy ghi log dữ liệu cảm biến
Chạy lệnh sau để hệ thống bắt đầu đọc cảm biến và ghi log:
```bash
python bai1_dht11_logger.py
```
*(Nếu chạy trên PC, chương trình sẽ tự động sinh dữ liệu nhiệt độ/độ ẩm ngẫu nhiên để ghi vào file `log.txt`)*

### Bài 2: Vẽ biểu đồ trực quan hóa dữ liệu
Đảm bảo đã có tệp `log.txt` trong thư mục (nếu chưa có, chương trình sẽ tự tạo dữ liệu mẫu). Chạy lệnh:
```bash
python bai2_data_visualizer.py
```
Biểu đồ trực quan sẽ hiển thị trên màn hình và tự động lưu lại dưới dạng file ảnh `chart.png` trong thư mục gốc.

### Bài 3: Chạy nhận dạng giọng nói Speech-to-Text
**Bước 1:** Thiết lập API Key của bạn (do hệ thống sử dụng OpenAI API):
- **Windows (PowerShell):**
  ```powershell
  $env:OPENAI_API_KEY="sk-proj-key_cua_ban_o_day"
  ```
- **Linux/Raspberry Pi (Terminal):**
  ```bash
  export OPENAI_API_KEY="sk-proj-key_cua_ban_o_day"
  ```

**Bước 2:** Chạy chương trình:
```bash
python bai3_speech_to_text.py
```
Chương trình sẽ hỏi bạn muốn ghi âm mới qua Micro hay chạy từ file `input.wav` có sẵn, sau đó in kết quả nhận dạng văn bản ra màn hình.

---

## 📌 Cấu Trúc Thư Mục GitHub Repo
```text
.
├── .gitignore                   # Loại bỏ các file tạm thời khi push git
├── README.md                    # Tài liệu hướng dẫn sử dụng (File này)
├── bai1_dht11_logger.py         # Script log cảm biến DHT11
├── bai2_data_visualizer.py      # Script vẽ đồ thị line chart
└── bai3_speech_to_text.py       # Script Speech-to-Text OpenAI
```
