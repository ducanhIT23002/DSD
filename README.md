# DSD Midterm Project – T1 APB GPIO Peripheral (DE2 Demo)

Tài liệu tóm tắt phần triển khai **Topic 1 (T1 – APB4 GPIO Peripheral with Edge Interrupts)** đã hoàn thiện từ gói bài tập gốc và tích hợp chạy demo trên kit **Terasic DE2 (Cyclone II EP2C35F672C6)** (không bao gồm cấu hình trong `mid.qsf`).

## 1. Tổng quan kiến trúc
Hệ thống gồm 3 khối chính giao tiếp qua bus APB4:
- **`gpio_demo_seq`**: FSM giả lập CPU đọc `ID`, cấu hình hướng/cạnh ngắt, lặp đọc `DATA_IN` ghi ra `DATA_OUT`, và xử lý ngắt (đọc + xóa W1C `INT_STATUS`, tăng bộ đếm).
- **`apb_master`**: Chuyển mỗi lệnh nội bộ thành giao dịch APB4 (`IDLE -> SETUP -> ACCESS`) và trả kết quả `rsp_*`.
- **`apb_gpio`**: Ngoại vi GPIO 32-bit thanh ghi (byte-strobe, đồng bộ 2 tầng FF, bắt cạnh lên/xuống, chốt cờ ngắt W1C, decode địa chỉ & báo `PSLVERR`).

## 2. Các file RTL đã sửa & file top-level thêm mới
- `rtl/sync_2ff.v` (TODO 1.1): Đồng bộ tín hiệu bất đồng bộ qua 2 tầng flip-flop theo clock.
- `rtl/edge_detect.v` (TODO 1.2): Tạo xung 1 chu kỳ cho cạnh lên (`0->1`) và cạnh xuống (`1->0`).
- `rtl/byte_reg.v` (TODO 2.1): Ghi theo từng byte strobe (`strb`) và áp dụng `MASK`.
- `rtl/gpio_irq.v` (TODO 3.1, 3.2): Cập nhật trạng thái W1C (ưu tiên set thắng clear) và xuất `irq`.
- `rtl/apb_gpio.v` (TODO 4.2, 4.3, 4.5): Giải mã địa chỉ `0x00..0x1C`, kiểm soát lỗi/ghi hợp lệ, mux đọc thanh ghi.
- `rtl/apb_master.v` (TODO 6.1, 6.2): Điều khiển pha `SETUP`/`ACCESS` và chốt phản hồi `PRDATA`/`PSLVERR`.
- `rtl/gpio_demo_seq.v` (TODO 6.3): Điều phối luồng khởi tạo, mirror I/O và phục vụ ngắt.
- `de2_top.v`: Gắn `gpio_system` (`N = 21`) với `KEY`, `SW`, `LEDR`, `LEDG`, `HEX7..0`.

## 3. Cách chạy mô phỏng
```bash
cd T1_apb_gpio/sim
./run_icarus.sh 1
./run_icarus.sh 2
./run_icarus.sh 3
./run_icarus.sh 4
./run_icarus.sh 5
./run_icarus.sh 6
# Hoặc chạy toàn bộ:
./run_all.sh
```
Mỗi bước đạt yêu cầu sẽ in `*** STEP n PASS ***`.

## 4. Kịch bản demo trên kit DE2 thật (khoảng 1.5–2 phút)

### 0. Chuẩn bị trước khi gọi giảng viên
- Cắm nguồn kit DE2, cáp **USB-Blaster (JTAG)** vào máy tính, bật công tắc nguồn đỏ.
- Gạt toàn bộ **18 công tắc `SW[17:0]` về `0`**.
- Mở **Quartus Programmer**, chọn đúng `USB-Blaster`, nạp file **`mid.sof`**, đợi thanh tiến trình đạt **100% (Successful)**.

### Bước 1 – Reset & kiểm tra trạng thái ban đầu (~15s)
- **Thao tác:** Nhấn giữ **`KEY[0]`** (reset tích cực thấp) khoảng 1 giây rồi thả ra.
- **Quan sát & chỉ tay lên kit:**
  - `LEDG[7]` tắt (không báo lỗi ID ngoại vi hay lỗi bus APB).
  - `HEX1..HEX0` về `00` (bộ đếm ngắt đã được xóa).
  - `LEDR[17:0]` và `LEDG[2:0]` tắt.
- **Lời thuyết minh:** *"Sau reset, bộ điều phối đọc thanh ghi ID qua APB, cấu hình chiều GPIO và mặt nạ ngắt rồi vào vòng lặp đọc-ghi."*

### Bước 2 – Demo GPIO In -> Out (mirror) & đọc `DATA_IN` (~25s)
- **Thao tác:** Gạt lần lượt **`SW[0]`**, **`SW[1]`**, **`SW[4]`**, **`SW[17]`** lên `1`, rồi gạt về `0`.
- **Quan sát:**
  - `LEDR[17:0]` sáng/tắt đúng theo từng công tắc.
  - `HEX7..HEX2` đổi giá trị theo `DATA_IN` (đã qua bộ đồng bộ 2 tầng flip-flop và đọc lại qua giao dịch APB).
- **Lời thuyết minh:** *"Tín hiệu công tắc đi qua bộ đồng bộ 2 tầng FF để giảm nguy cơ metastability, được master APB đọc lên và ghi ngược ra `DATA_OUT`."*

### Bước 3 – Demo ngắt cạnh lên (`KEY[1]`, `KEY[2]`) (~20s)
- **Thao tác:** Nhấn rồi thả **`KEY[1]`**, sau đó làm tương tự với **`KEY[2]`**.
- **Quan sát:**
  - **`LEDG[8]`** nháy sáng kéo dài (~0.2s nhờ mạch kéo dài xung).
  - **`HEX1..HEX0`** tăng lên sau mỗi lần ngắt được phục vụ.
- **Lời thuyết minh:** *"Bộ phát hiện cạnh sinh xung 1 chu kỳ, chốt cờ trong `INT_STATUS`, kéo `irq`; sequencer đọc trạng thái rồi ghi W1C để xóa cờ và tăng bộ đếm."*

### Bước 4 – Demo ngắt 2 cạnh & cạnh xuống (`KEY[3]`, `SW[0]`, `SW[1]`) (~30s)
- **Thao tác:**
  1. Nhấn giữ **`KEY[3]`** (cạnh lên) rồi thả **`KEY[3]`** (cạnh xuống).
  2. Gạt **`SW[0]`** lên `1` rồi xuống `0` (cấu hình bắt cả 2 cạnh).
  3. Gạt **`SW[1]`** từ `1` xuống `0` (cạnh xuống).
- **Quan sát:** Mỗi cạnh hợp lệ đều làm `LEDG[8]` nháy và `HEX1..HEX0` tăng thêm.

### Bước 5 – Xử lý tình huống khi giảng viên hỏi vặn / bàn giao
- **Nếu `LEDG[7]` sáng:** Nhấn lại `KEY[0]`; nếu vẫn sáng thì kiểm tra lại kết nối JTAG/file `.sof` hoặc khớp `ID` trong thiết kế.
- **Nếu `HEX1..HEX0` không tăng khi bấm `KEY[1]`:** Kiểm tra xem có đang giữ lì `KEY[0]` không hoặc nạp nhầm bitmask ngắt.
- **Kết thúc:** Nhấn **`KEY[0]`** một lần để đưa `HEX1..HEX0` về `00` trước khi rời bàn.