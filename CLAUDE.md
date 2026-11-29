# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Tổng quan

Thư viện MPU6050 cho STM32F103C8T6 (Keil MDK-ARM + FreeRTOS CMSIS-RTOS2): đọc I²C qua DMA, hiệu chuẩn 500 mẫu, tính Roll/Pitch (complementary filter, alpha=0.98) và Yaw (tích phân gyro). Repo chỉ chứa 2 file thư viện `imu_test.c` / `imu_test.h` + tài liệu — **không có build system, dự án Keil, hoặc test tự động** trong repo này.

## Build

Repo này không build độc lập. `imu_test.c`/`imu_test.h` được đặt vào `Core/Src/` và `Core/Inc/` của dự án Keil tích hợp (STM32CubeMX sinh `main.c`, `main.h`, HAL, `hi2c1`). Việc build/flash thực hiện trong dự án Keil đó, không ở đây. Cần liên kết thư viện toán (`-lm` hoặc tương đương) cho `sqrtf/atan2f/fabsf`.

## Kiến trúc luồng dữ liệu

```
IMU_Test_Run()  [task CMSIS-RTOS2, chu kỳ ~10 ms]
  ├─ MPU_Init(): WHO_AM_I (0x75→0x68), PWR_MGMT_1, SMPLRT_DIV=9 (100Hz), DLPF=3, GYRO ±500°/s, ACCEL ±2g
  ├─ HAL_I2C_Mem_Read_DMA(0x3B, 14 byte) → HAL_I2C_MemRxCpltCallback → osSemaphoreRelease(dma_sem)
  ├─ MPU_Convert(): int16 → g / °/s (16384 LSB/g, 65.5 LSB/(°/s)), cộng dồn 500 mẫu đầu → imu_offset
  └─ IMU_Angle_Update(): Roll/Pitch = gyro tích phân + bù accelerometer (chỉ khi 0.85<acc_norm<1.15), Yaw = ∫gz·dt
```

- Chờ DMA bằng semaphore 20 tick; mọi lỗi DMA/I²C → `imu_error++`, đặt `imu_status` lỗi rồi dừng task vĩnh viễn (vòng `for(;;) osDelay(1000)`).
- `IMU_Test_Run()` gọi **một lần duy nhất** từ task; nó có vòng lặp riêng.
- dt góc tính từ `osKernelGetTickCount()` (tick freq qua `osKernelGetTickFreq()`), không giả định 10 ms cứng.

## Ràng buộc tích hợp (quan trọng)

- `HAL_I2C_MemRxCpltCallback` và `HAL_I2C_ErrorCallback` được **định nghĩa trong `imu_test.c`** — dự án tích hợp **không được định nghĩa lại**, sẽ trùng ký hiệu link.
- Dự án tích hợp phải có: `main.h`, STM32 HAL, `cmsis_os2.h`, `hi2c1` (I²C1 PB6/PB7 100kHz), DMA1_Ch7 RX (+Ch6 TX), IRQ I²C1 EV/ER và DMA ch6/7, `MX_DMA_Init()` chạy trước `MX_I2C1_Init()`.
- Người dùng chỉ đọc biến `imu_data`, `imu_angle`, `imu_calibrated`, `imu_status` từ `main.c` (ví dụ gửi CAN); không sửa thư viện.
- Hiệu chuẩn: cảm biến nằm ngang, Z+ hướng lên, đứng yên trong 500 mẫu đầu.

## Quy ước mã

- Thụt lề 4 cách, `{` mở trên dòng riêng.
- `IMU_*` hàm công khai, `MPU_*` hàm static nội bộ, `imu_*` biến trạng thái, hằng chữ hoa.
- Hàm/bộ đệm nội bộ đều `static`; hằng số dùng hậu tố `U`/`f`.
- Đọc dữ liệu gỡ lỗi qua Keil Watch: các biến `volatile` (`imu_id`, `imu_status`, `imu_count`, `imu_error`, `imu_hal_error`, `imu_cal_count`, `imu_calibrated`, `imu_dt`, `imu_angle_count`, `imu_gz_peak`, `imu_dt_max`).

## Giá trị `imu_status`

1: không tạo được semaphore · 2: đang init · 3: init MPU thất bại · 4: init xong · 5: DMA không start · 6: timeout DMA · 7: callback DMA báo lỗi · 8: đã hiệu chuẩn, chạy bình thường · 9: đang lấy mẫu hiệu chuẩn.

## Lỗi đã biết trong mã

- Comment `/* Gyro +/-250 deg/s */` trước `MPU_GYRO_CFG 0x08` **sai** — giá trị thực là ±500°/s, và hệ số chia 65.5f đã khớp ±500°/s. Lỗi comment, không sửa thanh ghi.
- Yaw là góc tương đối (trôi, không có từ kế). Hiệu chuẩn accel chỉ một tư thế.
- Byte 6–7 (nhiệt độ) trong 14 byte DMA được đọc nhưng cố tình bỏ qua.
