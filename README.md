# AirSensorNode V2.0 — Cảm biến không khí RS485 / Modbus RTU

<table>
  <tr>
    <td width="320" valign="top">
      <img src="docs/sensor-overview.png" width="300" alt="AirSensorNode V2.0" />
    </td>
    <td valign="top">
      <p>Cảm biến không khí 5 thông số: <strong>Nhiệt độ, Độ ẩm, Ánh sáng, CO₂, Áp suất</strong>. Hỗ trợ giao tiếp <strong>RS485 (Modbus RTU)</strong>, đấu nối <strong>daisy-chain</strong> và cấu hình nhanh Slave ID bằng phần mềm.</p>
    </td>
  </tr>
</table>

## Thông số kỹ thuật

| Hạng mục | Giá trị / Cấu hình |
| :--- | :--- |
| Điện áp cấp | `6–26 VDC` |
| Dòng đỉnh (peak) |  |
| Dòng hoạt động bình thường | |
| Chuẩn giao tiếp | RS485 — Modbus RTU (8N1) |
| Baudrate mặc định | `9600 bps`  |
| Slave ID mặc định | `1` |
| Cảm biến & thanh ghi | BH1750 (Lux), BMP280 (Áp suất, Nhiệt độ), SCD4x (CO₂, Nhiệt độ, Độ ẩm), SHT4x (Nhiệt độ, Độ ẩm) |

> Có thể xem giá trị cảm biến, kiểm tra và đổi **Slave ID** nhanh bằng tool ở mục bên dưới.

## Tool cấu hình & kiểm tra nhanh (`.exe`)

Tiện ích đóng gói dạng file `.exe` dùng để xem nhanh thông số cảm biến, kiểm tra trạng thái online/offline trên bus, xem và đổi **Slave ID** nhanh, dò địa chỉ cảm biến.

- Xem & tải tool tại: [Tools](Tools) 
## Đọc cảm biến bằng Gateway & giải thích mã hex

Giao tiếp Modbus RTU (RS485)

 Cấu hình: **9600 baud, 8N1**, CRC16 Modbus (gửi byte thấp trước). Slave ID mặc định **1**, dải hợp lệ: 1 – 247, lưu trong Flash.

- Request luôn dài **đúng 8 byte**. Khung sai độ dài hoặc sai CRC sẽ bị bỏ qua.
- Yêu cầu không hợp lệ cũng **không có phản hồi**, Gateway xử lý như timeout (khuyến nghị **500 ms**, riêng lệnh đổi ID **1500 ms**).
- Chỉ hỗ trợ 3 lệnh: `0x04` đọc dữ liệu cảm biến, `0x03` đọc Slave ID, `0x06` đổi Slave ID.

Thanh ghi dữ liệu (đọc bằng `0x04`)


| Địa chỉ | Dữ liệu | Cảm biến | Kiểu | Quy đổi | Đơn vị | Giá trị lỗi |
|---|---|---|---|---|---|---|
| 0 | Ánh sáng | BH1750 | uint16 | raw ÷ 10 | lux | `0xFFFF` |
| 1 | Nhiệt độ | BMP280 | **int16** | raw ÷ 100 | °C | `0x8000` |
| 2 | Áp suất | BMP280 | uint16 | raw ÷ 10 | hPa | `0xFFFF` |
| 3 | CO₂ | SCD4x | uint16 | raw | ppm | `0xFFFF` |
| 4 | Nhiệt độ | SCD4x | **int16** | raw ÷ 100 | °C | `0x8000` |
| 5 | Độ ẩm | SCD4x | uint16 | raw ÷ 100 | %RH | `0xFFFF` |
| 6 | Nhiệt độ | SHT4x | **int16** | raw ÷ 100 | °C | `0x8000` |
| 7 | Độ ẩm | SHT4x | uint16 | raw ÷ 100 | %RH | `0xFFFF` |

**Nên lấy giá trị nào:** ánh sáng từ BH1750, áp suất từ BMP280, CO₂ từ SCD4x, **nhiệt độ và độ ẩm từ SHT4x** (thanh ghi 6, 7). Nhiệt độ BMP280 và SCD4x chỉ dùng khi board không hàn SHT4x và không cần giá trị nhiệt độ độ ẩm chuẩn xác cao.
### 2. Đọc dữ liệu

Request: `ID | 04 | địa chỉ bắt đầu (2 byte) | số thanh ghi (2 byte) | CRC`

Response: `ID | 04 | số byte dữ liệu | dữ liệu | CRC`

Lệnh mẫu với Slave ID = 1:

| Mục đích | Mã gửi |
|---|---|
| Đọc cả 8 thanh ghi (phản hồi 21 byte) | `01 04 00 00 00 08 F1 CC` |
| BH1750 | `01 04 00 00 00 01 31 CA` |
| BMP280 | `01 04 00 01 00 02 20 0B` |
| SCD4x | `01 04 00 03 00 03 40 0B` |
| SHT4x | `01 04 00 06 00 02 91 CA` |

Slave ID khác thì đổi byte đầu và tính lại CRC.

**Ví dụ phản hồi khi đọc cả 8 thanh ghi:**

```
01 04 10 06 1E 0D AF 27 80 01 F7 0C B7 14 B7 0D A4 12 EB 41 52
```

| Thanh ghi | Byte | Raw | Kết quả |
|---|---|---|---|
| 0 | `06 1E` | 1566 | 156,6 lux |
| 1 | `0D AF` | 3503 | 35,03 °C |
| 2 | `27 80` | 10112 | 1011,2 hPa |
| 3 | `01 F7` | 503 | 503 ppm |
| 4 | `0C B7` | 3255 | 32,55 °C |
| 5 | `14 B7` | 5303 | 53,03 %RH |
| 6 | `0D A4` | 3492 | 34,92 °C |
| 7 | `12 EB` | 4843 | 48,43 %RH |

 Giá trị đặc biệt và lưu ý

- **`0xFFFF` (uint16) hoặc `0x8000` (nhiệt độ int16)** nghĩa là cảm biến đó đọc lỗi (không có, hỏng, hoặc rút ra). Gateway phải kiểm tra mã lỗi **trước khi** quy đổi. Giá trị tự hết lỗi khi đọc lại được.
  Ví dụ SHT4x lỗi: `01 04 10 06 1E 0D AF 27 80 01 F7 0C B7 14 B7 80 00 FF FF 66 82`
- **Chưa có dữ liệu sau khi cấp nguồn:** mọi thanh ghi bằng `0` cho đến mẫu đo đầu tiên. SCD4x cần khoảng **5 – 10 s** mới có mẫu đầu, nên CO₂, nhiệt độ và độ ẩm SCD4x (thanh ghi 3 – 5) sẽ bằng `0` trong thời gian này. **Đây không phải lỗi**, Gateway nên bỏ qua hoặc đợi sau khi mạch bật khoảng 10 s.
- **Lux tối đa 6553,4** (raw bị chặn ở 65534 để không trùng mã lỗi `0xFFFF`).
- **Tần suất cập nhật:** BH1750 và BMP280 mỗi 500 ms, SHT4x khoảng 1 s, SCD4x có mẫu mới khoảng mỗi 5 s. Gateway nên đọc **không nhanh hơn 1 s một lần**.
- **Cảm biến chỉ được khởi tạo một lần lúc cấp nguồn.** Nếu cảm biến chưa cắm, mất nguồn hoặc hỏng lúc bật mạch rồi cắm lại sau đó, BH1750, BMP280 và SCD4x có thể **không đo lại được cho đến khi reset hoặc cấp nguồn lại cho mạch** (SHT4x thì tự hồi phục). Hãy cắm đủ cảm biến trước khi bật nguồn.

Đọc và đổi Slave ID

Địa chỉ **`0xF8`** dùng để dò ID khi không biết ID hiện tại, mạch luôn trả lời lệnh `0x03` và `0x06` gửi tới `0xF8`. **Chỉ dùng khi trên bus có đúng 1 mạch**, vì nhiều mạch sẽ trả lời cùng lúc.

**Đọc ID** (`0x03`, địa chỉ thanh ghi 0, số lượng 1):

| Tình huống | Mã gửi | Phản hồi |
|---|---|---|
| Chưa biết ID | `F8 03 00 00 00 01 90 63` | `01 03 02 00 01 79 84` |
| ID đang là 1 | `01 03 00 00 00 01 84 0A` | `01 03 02 00 01 79 84` |

Byte thứ 5 của phản hồi là Slave ID.

**Đổi ID** (`0x06`, địa chỉ thanh ghi 0, giá trị = ID mới), ví dụ dùng `F8`:

| ID mới | Mã gửi |
|---|---|
| 1 | `F8 06 00 00 00 01 5C 63` |
| 2 | `F8 06 00 00 00 02 1C 62` |
| 3 | `F8 06 00 00 00 03 DD A2` |
| 4 | `F8 06 00 00 00 04 9C 60` |
| 5 | `F8 06 00 00 00 05 5D A0` |

Đổi từ ID 1 sang 2 (không dùng `F8`): `01 06 00 00 00 02 08 0B`.

- Thành công: mạch trả lại **đúng khung vừa nhận**, rồi dùng ID mới ngay và lưu vào Flash (mất điện không mất).
- Lỗi: mạch trả khung 5 byte `ID | 0x80 + mã chức năng | mã lỗi | CRC`.

| Mã lỗi | Nguyên nhân | Ví dụ |
|---|---|---|
| `02` | Sai địa chỉ thanh ghi (hoặc số lượng khác 1 khi đọc ID) | `01 83 02 C0 F1` |
| `03` | ID mới ngoài khoảng 1 – 247 | `01 86 03 02 61` |
| `04` | Ghi Flash thất bại | |


## Code mẫu đọc bằng ESP32

Xem chương trình mẫu tại:  [ExampleCodeForESP32](ExampleCodeForESP32).

## Đấu nối kiểu daisy-chain

![Sơ đồ đấu nối Daisy-Chain RS485](docs/daisy-chain-wiring.png)
Lưu ý: Đầu và cuối bus phải có trở 120Ω

## Một số lưu ý

- Chỉ dùng địa chỉ `0xF8` hoặc lệnh đổi Slave ID khi **chỉ có 1 board** trên bus để tránh xung đột địa chỉ.
- Sau khi đổi Slave ID (ghi Flash), chờ mạch ổn định rồi đọc lại để xác nhận trước khi gắn vào hệ thống nhiều node.
- Ưu tiên đối chiếu **Nhiệt độ & Độ ẩm của SHT4x**, **Áp suất của BMP280**, **CO₂ của SCD4x** và **Lux của BH1750** khi đánh giá nhanh môi trường.
