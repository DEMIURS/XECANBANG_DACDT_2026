# Phân công nhiệm vụ và mã nguồn — Nhóm 4

## 1. Thành viên và phần phụ trách

### Đinh Đức Mạnh — 23021305

**Các phần mã nguồn phụ trách:**

- `src/complementary_filter.cpp` và `include/complementary_filter.h`: lọc kết hợp dữ liệu cảm biến để ước lượng góc.
- `include/angle_estimator.h`: quy ước trục và tính góc từ dữ liệu cảm biến.
- `src/balance.cpp` và `include/balance.h`: logic điều khiển cân bằng.
- `src/pid.cpp` và `include/pid.h`: bộ điều khiển PID.
- `src/stationary_hold.cpp` và `include/stationary_hold.h`: vòng điều khiển tốc độ/giữ vị trí.
- `src/deadzone_compensation.cpp` và `include/deadzone_compensation.h`: bù vùng chết của động cơ.
- `src/balance_timer.cpp` và `include/balance_timer.h`: nhịp timer cho vòng điều khiển.

### Nguyễn Văn Thắng — 23021359

**Các phần mã nguồn phụ trách:**

- `src/bmi160.cpp` và `include/bmi160.h`: giao tiếp, đọc cảm biến BMI160.
- `src/tb6612.cpp` và `include/tb6612.h`: điều khiển driver động cơ TB6612, chiều quay và PWM.
- `src/encoder.cpp` và `include/encoder.h`: đọc encoder và tính chuyển động bánh xe.
- `include/stall_guard.h`: phát hiện tình trạng bánh/động cơ bị kẹt dựa trên lệnh và encoder.
- Các khai báo chân phần cứng trong `include/robot_config.h`.

### Phạm Công Thành — 23021357

- `src/bluetooth.cpp` và `include/bluetooth.h`: giao tiếp UART/Bluetooth, gửi telemetry và nhận lệnh PID.
- `bmi160_balance_monitor.py`: giao diện máy tính để nhận, hiển thị và ghi dữ liệu telemetry.

## 2. Phần tích hợp chung

- `src/main.cpp`
- `include/robot_config.h`
- `platformio.ini`
- `README.md` và `HANDOFF.md`
