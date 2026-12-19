# AirSensorNode V2.0 — Cảm biến không khí RS485 / Modbus RTU

<table>
  <tr>
    <td width="320" valign="top">
      <img src="docs/sensor-overview.png" width="300" alt="AirSensorNode V2.0" />
    </td>
    <td valign="top">
      <p>Cảm biến không khí 5 thông số: <strong>Nhiệt độ, Độ ẩm, Ánh sáng, CO₂, Áp suất</strong>. Hỗ trợ giao tiếp <strong>RS485 (Modbus RTU)</strong>, đấu nối <strong>daisy-chain</strong> (nối tiếp bus) và cấu hình nhanh firmware bằng phần mềm.</p>
    </td>
  </tr>
</table>

## Thông số kỹ thuật

| Hạng mục | Giá trị / Cấu hình |
| :--- | :--- |
| Điện áp cấp | `6–20 VDC` |
| Dòng đỉnh (peak) | `xx A` *(điền thông số đo thực tế)* |
| Dòng hoạt động bình thường | Xem theo trạng thái đo / cảm biến *(điền thông số thực tế)* |
| Chuẩn giao tiếp | RS485 — Modbus RTU (8N1) |
| Baudrate mặc định | `9600 bps` *(kiểm tra/đổi theo cấu hình board)* |
| Slave ID mặc định | `1` *(dải hợp lệ `1–247`)* |
| Cảm biến & thanh ghi | BH1750 (Lux), BMP280 (Áp suất, Nhiệt độ), SCD4x (CO₂, Nhiệt độ, Độ ẩm), SHT4x (Nhiệt độ, Độ ẩm) |

> Có thể xem giá trị cảm biến, kiểm tra và đổi **Slave ID** nhanh bằng tool ở mục bên dưới.

## Tool cấu hình & kiểm tra nhanh (`.exe`)

Tiện ích đóng gói dạng file `.exe` dùng để xem nhanh thông số cảm biến, kiểm tra trạng thái online/offline trên bus, xem và đổi **Slave ID** nhanh (hỗ trợ cả địa chỉ dò `0xF8` khi bus chỉ có 1 mạch).

- Xem & tải tool tại: [Tools](Tools) *(nếu `Tools` trên repo hiện là file placeholder, hãy chuyển thành thư mục `Tools/` chứa bản `.exe` hoặc trỏ tới GitHub Releases)*

## Đọc cảm biến bằng Gateway & giải thích mã hex

Gateway / Master gửi khung **Modbus RTU** (kèm 2 byte CRC16 ở cuối frame) tới địa chỉ Slave trên bus RS485:

- `0x03` — **Read Holding Registers**: đọc cấu hình/Slave ID (ví dụ thanh ghi `0x0000`).
- `0x04` — **Read Input Registers**: đọc dữ liệu đo từ các cảm biến (`BH1750`, `BMP280`, `SCD4x`, `SHT4x`).
- `0x06` — **Write Single Register**: ghi đổi **Slave ID** (thanh ghi `0x0000`, lưu Flash).
- `0xF8` — **Địa chỉ dò tìm (Discovery ID)**: chỉ dùng khi trên bus chỉ có **1 mạch** duy nhất.
- Giá trị lỗi cảm biến trong thanh ghi: `0x8000` (với thanh ghi `int16` có dấu) hoặc `0xFFFF` (với thanh ghi `uint16` không dấu).

## Code mẫu đọc bằng ESP32

Xem chương trình mẫu tại: [ExampleCodeForESP32/ASN_V2.ino](ExampleCodeForESP32/ASN_V2.ino) (thư mục [ExampleCodeForESP32](ExampleCodeForESP32)).

## Đấu nối kiểu daisy-chain

![Sơ đồ đấu nối Daisy-Chain RS485](docs/daisy-chain-wiring.png)

- Nối song song **A ↔ A**, **B ↔ B** giữa các node trên cùng một tuyến cáp xoắn đôi RS485; cấp nguồn `6–20 VDC` và `GND` đủ sụt áp cho toàn tuyến.
- Tránh rẽ nhánh dài hình sao (star topology) để hạn chế phản xạ tín hiệu.

## Một số lưu ý

- Chỉ dùng địa chỉ `0xF8` hoặc lệnh đổi Slave ID khi **chỉ có 1 board** trên bus để tránh xung đột địa chỉ.
- Sau khi đổi Slave ID (ghi Flash), chờ mạch ổn định rồi đọc lại để xác nhận trước khi gắn vào hệ thống nhiều node.
- Ưu tiên đối chiếu **Nhiệt độ & Độ ẩm của SHT4x**, **Áp suất của BMP280**, **CO₂ của SCD4x** và **Lux của BH1750** khi đánh giá nhanh môi trường.
