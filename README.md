# STM32-DIY
A DIY STM32 for student 
STM32F042K6T7 DIY Board
📌 Giới thiệu
Đây là một bo mạch vi điều khiển DIY sử dụng STM32F042K6T7 (ARM Cortex-M0), được thiết kế để phục vụ học tập, thử nghiệm và phát triển các ứng dụng nhúng. Bo mạch tích hợp sẵn JTAG/SWD, USB, và regulator để dễ dàng cấp nguồn và nạp chương trình.

⚙️ Tính năng chính
MCU: STM32F042K6T7 (ARM Cortex-M0, 32-bit, 48 MHz, 32 KB Flash, 6 KB RAM)

Debug: JTAG/SWD header cho việc nạp và debug firmware

USB: Cổng USB 2.0 Full-Speed (Device)

Nguồn: Regulator 3.3V tích hợp, hỗ trợ cấp nguồn từ USB hoặc nguồn ngoài

GPIO: Header mở rộng toàn bộ chân I/O của MCU

Kích thước: nhỏ gọn, phù hợp breadboard hoặc custom PCB

🔌 Kết nối
Nguồn:

USB 5V → Regulator → 3.3V cho MCU

Hoặc cấp trực tiếp 3.3V qua header

Debug:

Header SWD (SWCLK, SWDIO, GND, 3.3V)

USB:

Micro-USB hoặc USB Type-C (tùy thiết kế)

🛠️ Công cụ phát triển
IDE: STM32CubeIDE, Keil uVision, PlatformIO

Toolchain: ARM GCC

Firmware: STM32CubeMX để cấu hình clock, peripheral, và generate code

🚀 Hướng dẫn sử dụng
Kết nối nguồn qua USB hoặc header 3.3V.

Kết nối SWD/JTAG với ST-Link hoặc tương thích.

Mở STM32CubeIDE, chọn đúng MCU (STM32F042K6T7).

Nạp firmware qua ST-Link.

Sử dụng USB hoặc GPIO để thử nghiệm ứng dụng.
