# PATH OF AWAKENING — BÀI 013: NHẬP SỐ VÀ NHẬN BIẾT NHẬP SAI
**`std::cin >>` · Trạng thái Stream (`iostate`) · `EOF` vs Sai định dạng vs Ngoài miền · `clear()` & `ignore()` (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Phần 02 — Hàm và dòng điều khiển (*Nền dùng được*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:** Bài 005–006 (`int`, `double`, `const`, toán tử số học), Bài 007 & 009 (`if / else if / else`, `<`, `>`, `&&`, `||`, `!`), Bài 010–011 (tách hàm, hợp đồng đầu vào/đầu ra, *pass-by-value*), Bài 012 (`std::string`, `std::to_string`, mô hình đường ống `stream`, `std::getline`, `EOF`).
- **Đích cần đạt của Bài 013:**
  1. Hiểu tận gốc cơ chế trích xuất định dạng của `std::cin >> x` trên bộ đệm ký tự và sự khác biệt bản chất so với `std::getline` (Bài 012).
  2. Đọc hiểu 4 cờ trạng thái của luồng (`goodbit`, `eofbit`, `failbit`, `badbit`) và bản chất của biểu thức `if (!(std::cin >> x))`.
  3. Nhận diện và xử lý rạch ròi **4 ca nhập cốt lõi**: *(1) Số hợp lệ trong miền*, *(2) Số đúng định dạng nhưng ngoài miền Gameplay*, *(3) Dữ liệu sai định dạng / tràn kiểu số*, và *(4) Cạn luồng đầu vào (`EOF`)*.
  4. Nắm vững quy trình 2 bước cứu sống luồng bị khóa: **`std::cin.clear()` trước → `std::cin.ignore(...)` sau**, đồng thời giải quyết triệt để lỗi trôi dòng khi nối `std::cin >>` sang `std::getline`.

> [!TIP]
> **Nhịp tự học gợi ý (Chia 6 Chặng × 15–25 phút):**
> Mỗi chặng bên dưới tương đương một buổi đọc ngắn rất vừa sức. Anh nhớ dừng 30 giây ở **Trạm tự kiểm** cuối mỗi chặng để tự nhẩm luồng dữ liệu trước khi mở đáp án ẩn đối chiếu nhé!

---

## Bản đồ 6 Chặng Tự Học — Bài 013

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :--- | :--- |
| **Chặng 1** | **Phần I** | Cơ chế trích xuất `std::cin >> x` trong bộ đệm, đối chiếu với `std::getline` & giá trị biến đích khi đọc lỗi | `01 – 05` | ~20 phút |
| **Chặng 2** | **Phần II** | 4 cờ trạng thái Stream (`goodbit`, `eofbit`, `failbit`, `badbit`), `if (std::cin >> x)`, luồng bị khóa & Bảng 4 Ca Nhập | `06 – 10` | ~20 phút |
| **Chặng 3** | **Phần III** | Phẫu thuật khôi phục luồng (`clear()` + `ignore()`), giải nợ trộn `std::getline`, bẫy `"12abc"` & tràn số `int` | `11 – 15` | ~20 phút |
| **Chặng 4** | **Phần IV** | Phân tách "Sai định dạng C++" vs "Ngoài miền Gameplay", Kiến trúc cổng nhập 3 tầng & 4 mẫu thực chiến | `16 – 20` | ~20 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** 2 chương trình C++20 hoàn chỉnh (Bộ phân loại 4 ca + Giao dịch nạp `Theiti` nối `getline`), Contract & 10 ca biên | `21 – 24` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Hệ thống 8 bài tập truy vết bộ đệm, AI Code Review, Đổi luật sản phẩm (có đáp án ẩn) & Checklist chốt Bài 013 | `Bài A – H` | ~30 phút |

---

# CHẶNG 1 — PHẦN I. BẢN CHẤT TOÁN TỬ TRÍCH XUẤT `std::cin >> x`

### 01. Từ nhận lệnh chữ (Bài 012) sang nhận đại lượng số trong *Prototype of Devourer*

Ở Bài 012, người chơi đã có thể đặt tên cho hạch rễ `MyceliumNode` (`"Root Sector 04"`) và gõ lệnh điều khiển `Duplio` (`"harvest theiti"`, `"hide"`). Nhưng trong một chiến dịch sinh tồn bất đối xứng kiểu *Decision: Red Daze* × *Alien Shooter 2*, rất nhiều quyết định sống còn là **những con số cần mang đi tính toán ngay**:
- Rút bao nhiêu mảnh tinh thể `Theiti` từ kho dự trữ để bơm vào `MyceliumNode` mở rộng bán kính vùng an toàn? (`1..20` mảnh)
- Tiêu tốn sinh khối của `Devouka` để ấp cùng lúc bao nhiêu cá thể `Duplio` trinh sát đêm? (`1..6` cá thể)
- Đặt ngưỡng máu rút lui tự động cho `Duplio` trước hỏa lực `Invader` là bao nhiêu? (`5..40` HP)

Nếu dùng `std::getline` (Bài 012), thứ anh nhận được là chuỗi văn bản `"15"` — không thể đem nhân với hệ số bán kính hay trừ trực tiếp khỏi kho `storedTheiti`. Công cụ nền tảng nhất mà thư viện `<iostream>` cung cấp để đọc trực tiếp từ luồng ký tự thành biến số (`int`, `double`...) là **toán tử trích xuất định dạng `>>` (*formatted extraction operator*)**:

```cpp
#include <iostream>

int requestedShards{};
std::cin >> requestedShards;
```

Nhưng chuyện gì thực sự diễn ra bên dưới nắp máy khi người chơi không gõ `15`, mà gõ `-9`, `99999999999999`, `"hide"`, `"12abc"`, hoặc nhấn `Ctrl+Z` đóng luồng? Muốn làm chủ nhập liệu C++ và không bao giờ viết ra chương trình bị treo cứng, ta phải mổ xẻ chính xác đường ống `std::cin`.

---

### 02. Giải phẫu 3 pha hoạt động ngầm của `std::cin >> x` trong bộ đệm (`Buffer`)

Hãy nhớ lại Bài 012: bàn phím không ném thẳng một "con số `int` 4 byte" vào RAM của anh. Bàn phím luôn gửi **từng ký tự ASCII nối đuôi nhau** vào bộ đệm đường ống `std::cin`.

Giả sử người chơi gõ: `[Space][Space][-][1][5][Space][\n]` (tức `"  -15 \n"`), và chương trình chạy `std::cin >> requestedShards;` (với `requestedShards` kiểu `int`). Toán tử `>>` luôn vận hành theo **đúng 3 pha cứng**:

```text
Bộ đệm std::cin ban đầu:   [ ' ' ][ ' ' ][ '-' ][ '1' ][ '5' ][ ' ' ][ '\n' ]
                            └─────┬─────┘ └────────┬────────┘  ▲
                         Pha 1: Bỏ qua hết   Pha 2: Gom số    Pha 3: Gặp ký tự không phải chữ số (' ')
                         khoảng trắng đầu    -> tạo int -15   -> DỪNG NGAY & ĐỂ LẠI [' ']['\n'] trong ống!
```

1. **Pha 1 — Tự động nuốt bỏ mọi khoảng trắng dẫn đầu (*Skip leading whitespace*):**
   Mọi dấu cách `' '`, phím Tab `'\t'`, và **cả ký tự xuống dòng `'\n'`** nằm ở đầu đường ống đều bị `>>` rút bỏ cho đến khi gặp ký tự đầu tiên không phải khoảng trắng.
2. **Pha 2 — Đọc và lắp ghép các ký tự hợp lệ với kiểu đích:**
   Với `int`, nó chấp nhận dấu `+` hoặc `-` ở đầu (nếu theo sau ngay bởi chữ số), rồi đọc liên tiếp các chữ số `'0'..'9'` và tính ra giá trị nhị phân `-15` nạp vào biến `requestedShards`.
3. **Pha 3 — Phanh gấp tại byte đầu tiên không khớp & ĐỂ NGUYÊN byte đó lại trong ống:**
   Ngay khi chạm một ký tự không phải chữ số (như `' '`, `'\n'`, `'.'`, `'a'`), toán tử `>>` dừng đọc ngay lập tức. **Nó KHÔNG tiêu thụ ký tự làm nó dừng lại!** Toàn bộ phần từ ký tự đó trở về sau (`[' ']['\n']`) vẫn nằm nguyên trong bộ đệm `std::cin`, chờ câu lệnh đọc tiếp theo.

---

### 03. Đối chiếu trực diện `std::cin >> x` và `std::getline(std::cin, s)` (Nối mạch Bài 012)

Rất nhiều nhầm lẫn của người học C++ tan biến ngay lập tức khi đặt hai cơ chế này cạnh nhau:

| Tình huống / Đặc tính | `std::cin >> intVar` (Bài 013) | `std::getline(std::cin, strVar)` (Bài 012) |
| :--- | :--- | :--- |
| **Người chơi chỉ nhấn phím `Enter` trống 3 lần liên tiếp** | **Vẫn tiếp tục đứng chờ!** (Vì Pha 1 tự nuốt sạch cả 3 dấu `'\n'` dẫn đầu coi như chưa gõ gì). | **Kết thúc ngay ở lần `Enter` đầu tiên!** Đọc thành công (`true`) và trả về chuỗi rỗng `""`. |
| **Khoảng trắng ở đầu (`"   42"`)** | Tự bỏ qua dấu cách đầu, đọc gọn số `42`. | Giữ nguyên toàn bộ dấu cách đầu (`"   42"`). |
| **Ký tự `'\n'` cuối dòng sau khi đọc xong** | **Để sót lại `'\n'` trong bộ đệm `std::cin`!** | **Tiêu thụ (rút bỏ) luôn `'\n'` khỏi bộ đệm.** |
| **Gặp chữ cái khi đang cần số (`"hide\n"`)** | **Thất bại!** Bật cờ lỗi `failbit`, khóa luồng, và **để nguyên `"hide\n"` kẹt lại trong ống**. | Đọc bình thường thành chuỗi `"hide"` (vì với chuỗi thì chữ nào cũng hợp lệ). |

---

### 04. Biến đích `x` chứa giá trị gì khi `std::cin >> x` đọc thất bại? (Chuẩn C++11 / C++20)

Giả sử ta có đoạn code:
```cpp
int shards{15};          // Đang giữ giá trị cũ là 15
std::cin >> shards;      // Người chơi lỡ gõ chữ: "hide" [Enter]
```
Theo chuẩn C++ hiện đại (từ C++11 trở đi, bao gồm C++17 và C++20):

| Nguyên nhân làm `std::cin >> shards` thất bại | Giá trị của `shards` sau lệnh đọc lỗi | Dữ liệu còn kẹt trong bộ đệm `std::cin` |
| :--- | :--- | :--- |
| **1. Sai định dạng ngay từ đầu** (gõ `"hide\n"`) | Bị **ghi đè về `0`**! (Mất giá trị `15` cũ!). | Nguyên vẹn `"hide\n"` vẫn nằm đầu ống. |
| **2. Tràn số dương vượt trần `int`** (gõ `999999999999999\n`) | Bị kẹp về **`INT_MAX` (`2147483647`)** (và bật `failbit`). | Phần `"\n"` còn lại trong ống. |
| **3. Tràn số âm vượt đáy `int`** (gõ `-999999999999999\n`) | Bị kẹp về **`INT_MIN` (`-2147483648`)** (và bật `failbit`). | Phần `"\n"` còn lại trong ống. |
| **4. Chạm `EOF` ngay trước khi thấy ký tự chữ/số nào** | **Giữ nguyên giá trị cũ `15`** (không ghi `0`)! | Ống rỗng hoàn toàn (đã cạn luồng). |

> [!CAUTION]
> **Bẫy tư duy cực kỳ nguy hiểm:** Vì khi người chơi gõ `"hide"`, biến `shards` bị gán về `0`, nhiều người mới nảy ra ý định kiểm tra lỗi bằng `if (shards == 0)`! **SAI HOÀN TOÀN!**
> 1. Nếu người chơi thật sự gõ con số `0` hợp lệ về định dạng, `shards` cũng bằng `0` nhưng luồng **không hề lỗi**!
> 2. Nếu người chơi gõ số quá lớn gây tràn kiểu `int`, `shards` lại bằng `2147483647` chứ **không bằng `0`**!
> 3. Nếu gặp `EOF`, `shards` giữ nguyên giá trị cũ (hoặc `0` nếu vừa khởi tạo `{}`)!
> **Quy tắc sắt:** Muốn biết lệnh đọc thành công hay thất bại, **bắt buộc phải hỏi trạng thái của đối tượng luồng `std::cin`**, tuyệt đối không đoán mò qua giá trị của biến số!

---

### 05. Kỷ luật khởi tạo biến nhận số trước khi đọc

Luôn khai báo biến nhận dữ liệu ngay sát nơi đọc và khởi tạo bằng `{}`:
```cpp
int requestedShards{}; // Luôn khởi tạo về 0 sạch sẽ, không bao giờ để rác bộ nhớ
```
Đặc biệt hơn: **không bao giờ đưa thẳng biến trạng thái đang sống của game vào `std::cin >>`**!
- ❌ **Cách viết tự sát:** `std::cin >> storedTheiti;` — nếu kho đang có `20` mảnh `Theiti` quý giá mà người chơi gõ nhầm chữ `"abc"`, C++ sẽ **xóa trắng `storedTheiti` về `0`** ngay lập tức!
- ✅ **Cách viết an toàn:** Đọc vào một biến tạm trung gian `int requestedShards{};`, chỉ khi vượt qua cả cổng kiểm tra luồng lẫn cổng kiểm tra miền hợp lệ mới đem cập nhật vào `storedTheiti`.

#### ⏸️ Trạm tự kiểm Chặng 1 (30 giây)
1. Người chơi nhấn phím `Enter` trống 2 lần rồi mới gõ `7` và `Enter`. Lệnh `std::cin >> count;` có bị lỗi hay nhận số `0` không?
2. Vì sao không được viết `std::cin >> duplioHp;` trực tiếp lên biến máu hiện tại của `Duplio`?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 1</summary>

1. **Không lỗi và không nhận `0`!** Pha 1 của `operator>>` tự động bỏ qua cả 2 ký tự `'\n'` dẫn đầu, chờ tới khi thấy `'7'` mới đọc thành số `7` thành công.
2. Vì nếu `duplioHp` đang là `35` mà người chơi gõ nhầm ký tự chữ (ví dụ `"w"`), chuẩn C++20 sẽ ghi đè biến đích về `0` khi trích xuất thất bại — làm `Duplio` đột tử oan uổng do mất sạch máu gốc!
</details>

---

# CHẶNG 2 — PHẦN II. BỐN CỜ TRẠNG THÁI STREAM (`iostate`) & BẢNG 4 CA NHẬP CỐT LÕI

### 06. Bên trong hộp đen `std::cin`: 4 cờ trạng thái luồng (`iostate`)

Đối tượng `std::cin` không chỉ quản lý bộ đệm ký tự, mà còn mang trong mình một bảng điều khiển gồm **3 bit cờ lỗi** (khi cả 3 bit đều tắt = `0`, luồng ở trạng thái hoàn hảo gọi là **`goodbit`**):

| Tên cờ trạng thái | Hàm kiểm tra trực tiếp | Khi nào cờ này bật? | Luồng còn đọc tiếp được không? |
| :--- | :--- | :--- | :--- |
| **`goodbit`** *(0 lỗi)* | `std::cin.good()` | Mọi thứ khỏe mạnh, chưa chạm đáy luồng, không lỗi định dạng. | **Có**, sẵn sàng đọc tiếp. |
| **`eofbit`** *(End-Of-File)* | `std::cin.eof()` | Quá trình đọc đã chạm tới đáy/cuối nguồn dữ liệu (`Ctrl+Z` trên Windows, `Ctrl+D` trên Linux, hoặc hết file). | **Không** còn dữ liệu mới phía sau. |
| **`failbit`** *(Logical / Format Failure)* | `std::cin.fail()` | Không trích xuất được dữ liệu đúng kiểu yêu cầu (gõ `"abc"` vào `int`, tràn số `int`, hoặc cố đọc khi đã cạn `EOF`). | **Bị khóa cứng!** Mọi lệnh đọc sau đó bị từ chối ngay cho tới khi gọi `.clear()`. |
| **`badbit`** *(Corrupted Stream)* | `std::cin.bad()` | Hỏng phần cứng / sập đường ống hệ thống tầng thấp (rất hiếm gặp ở console thông thường). *(Lưu ý: `cin.fail()` trả về `true` khi `failbit` HOẶC `badbit` bật).* | **Hỏng nặng**, hầu như không thể phục hồi. |

```mermaid
stateDiagram-v2
    [*] --> Good : Khởi động chương trình (goodbit)
    Good --> Good : Nhập số hợp lệ (vd "15\n", kể cả số âm "-5\n")
    Good --> FailLocked : Gõ sai định dạng ("abc") hoặc tràn kiểu int (failbit = 1)
    Good --> EofAndFail : Hết đầu vào ngay trước khi đọc được số (eofbit = 1, failbit = 1)
    FailLocked --> Good : Gọi std::cin.clear() + std::cin.ignore(...)
```

---

### 07. Giải phẫu biểu thức chuẩn C++: `if (std::cin >> x)` và `if (!(std::cin >> x))`

Khi nhìn dòng code:
```cpp
int shards{};
if (!(std::cin >> shards)) {
    // Xử lý khi đọc số thất bại!
}
```
Anh hãy nắm rõ **2 bước nối tiếp nhau** diễn ra ngay trong ngoặc tròn của `if`:
1. **Bước 1 — Thực thi phép đọc:** Biểu thức `std::cin >> shards` chạy 3 pha trích xuất ở Mục 02. Điều đặc biệt là toán tử `>>` được thiết kế để sau khi đọc xong sẽ **trả về chính đối tượng `std::cin`**.
2. **Bước 2 — Chuyển đổi đối tượng `std::cin` sang `bool`:** Khi `std::cin` đứng ở vị trí điều kiện `if (...)`, nó tự kích hoạt `operator bool()` với quy tắc cực gọn:
   - Trả về **`true`** nếu **`!std::cin.fail()`** (tức cả `failbit` và `badbit` đều tắt — **đã trích xuất được con số vào `shards` thành công!**).
   - Trả về **`false`** nếu **`std::cin.fail()`** là `true` (không đọc được con số hợp lệ nào, dù là do gõ chữ `"abc"`, tràn kiểu `int`, hay do cạn luồng `EOF`).

> [!IMPORTANT]
> **Chi tiết tinh tế giúp hiểu sâu bản chất:** Giả sử một file test chỉ có đúng 2 byte `"15"` rồi kết thúc file luôn (không có dấu `'\n'` cuối file). Khi chạy `std::cin >> shards`:
> - Máy đọc `'1'`, `'5'`, rồi nhìn tiếp để xem còn chữ số thứ ba không thì chạm đáy file → bật `eofbit = 1`.
> - Nhưng vì nó **đã đọc thành công số `15`** vào `shards`, nên `failbit` **KHÔNG bật (`0`)**!
> - Nhờ `operator bool()` kiểm tra `!fail()` (chứ không kiểm tra `!eof()`), biểu thức `if (std::cin >> shards)` trả về **`true` chuẩn xác** để chương trình vẫn xử lý được con số `15` cuối cùng đó!

---

### 08. Vì sao phải kiểm tra `!(std::cin >> x)` TRƯỚC rồi mới hỏi `std::cin.eof()`?

Từ chi tiết ở Mục 07, anh thấy ngay một quy tắc vàng:
- **Không bao giờ** dùng `if (std::cin.eof())` đứng trước lệnh đọc để đoán xem còn dữ liệu không (vì cờ `eofbit` chỉ bật **sau khi** một lệnh đọc thực sự chạm vào đáy luồng!).
- Thứ tự chẩn đoán chuẩn xác 100% luôn là:

```cpp
int shards{};
if (!(std::cin >> shards)) {
    // Đến được đây chắc chắn việc lấy số ĐÃ THẤT BẠI (failbit == true).
    // Bây giờ mới phân nhánh nguyên nhân thất bại:
    if (std::cin.eof()) {
        // Nguyên nhân A (Ca 4): Chạm đáy luồng / mất đầu vào (EOF)
    } else {
        // Nguyên nhân B (Ca 3): Đường ống vẫn còn chữ, nhưng chữ đó sai định dạng số!
    }
}
```

---

### 09. Hiệu ứng "Đóng băng đường ống" (*Locked Stream*) khi `failbit` bật

Hãy lần theo thảm họa xảy ra khi lập trình viên quên kiểm tra và khôi phục `std::cin`:

```cpp
int firstBatch{};
int secondBatch{};

std::cin >> firstBatch;  // Người chơi lỡ gõ: hide [Enter]
std::cin >> secondBatch; // CHUYỆN GÌ XẢY RA Ở ĐÂY?!
```

**Bảng truy vết trạng thái đường ống:**

| Bước | Lệnh thực thi | Bộ đệm `std::cin` | Cờ `failbit` | `firstBatch` | `secondBatch` | Diễn biến thực tế |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Đầu | Khởi tạo `{}` | `['h']['i']['d']['e']['\n']` | `0` (khỏe) | `0` | `0` | Người chơi vừa gõ `hide` + `Enter`. |
| 1 | `std::cin >> firstBatch;` | **`['h']['i']['d']['e']['\n']`** *(nguyên xi!)* | **`1` (KHÓA!)** | `0` | `0` | Gặp `'h'` không phải số → bật `failbit`, giữ nguyên `'h'` lại đầu ống! |
| 2 | `std::cin >> secondBatch;` | **`['h']['i']['d']['e']['\n']`** *(vẫn nguyên!)* | **`1` (KHÓA!)** | `0` | `0` | Thấy `failbit == 1` → **bỏ qua ngay lập tức không dừng chờ bàn phím**, chương trình trôi tuột xuống cuối! |

*(Ghi nhớ hiện tượng này nhé anh: sang **Bài 014** khi đặt `std::cin >> choice` vào vòng lặp `while`, chính đường ống bị khóa + chữ `"hide"` nằm bất động này là thủ phạm gây ra căn bệnh **vòng lặp vô tận in hàng triệu dòng mỗi giây** nổi tiếng nhất của người mới học C++!).*

---

### 10. Tổng hợp Bảng 4 Ca Nhập Cốt Lõi của Bài 013

Giả sử hạch rễ `MyceliumNode` yêu cầu nhập số mảnh `Theiti` cần nạp trong miền hợp lệ **`[1..20]`**:

| Bốn Ca Nhập Cốt Lõi | Ví dụ người chơi nhập | `bool(std::cin >> x)` | `cin.eof()` | `cin.fail()` | Giá trị biến `x` | Phản ứng chuẩn của Hệ thống Game |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Ca 1: Số hợp lệ trong miền** | `12` + `Enter` | **`true`** | `false` | `false` | `12` | Dọn `'\n'` dư; trừ kho `Theiti` và mở rộng vùng rễ `MyceliumNode`. |
| **Ca 2: Số ngoài miền Gameplay** | `-5` hoặc `0` hoặc `45` | **`true`** *(C++ đọc số thành công!)* | `false` | `false` | `-5` / `0` / `45` | Dọn `'\n'` dư; **Tầng luật Gameplay từ chối**, báo rõ phạm vi `[1..20]`, bảo toàn kho `Theiti`. |
| **Ca 3: Sai định dạng / Tràn kiểu** | `"hide"` hoặc `999999999999999` | **`false`** | `false` | **`true`** | `0` *(hoặc `INT_MAX`)* | Báo lỗi định dạng; gọi **`cin.clear()` rồi `cin.ignore(...)`** để mở khóa & dọn rác, bảo toàn kho. |
| **Ca 4: Hết đầu vào (`EOF`)** | `Ctrl+Z` + `Enter` (Win) / hết file | **`false`** | **`true`** | **`true`** | Giữ nguyên (`0`) | Báo mất luồng tín hiệu (`EOF`) và thoát/hủy giao dịch an toàn. |

#### ⏸️ Trạm tự kiểm Chặng 2 (30 giây)
1. Người chơi nhập `-50` vào lệnh `if (!(std::cin >> shards))`. Chương trình nhảy vào bên trong nhánh `if` (thất bại) hay đi sang nhánh `else` (đọc thành công)?
2. Khi `std::cin >> shards` thất bại vì người chơi gõ chữ `"abc"`, chữ `"abc"` đã biến mất khỏi bộ đệm hay vẫn còn nằm trong bộ đệm `std::cin`?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 2</summary>

1. Đi sang nhánh **`else` (đọc thành công)**! Vì `-50` là một số nguyên `int` hoàn toàn hợp lệ với ngôn ngữ C++ (`failbit` không bật). Việc `-50` âm vô lý là chuyện của tầng kiểm tra miền Gameplay ở bên trong nhánh thành công.
2. Chữ **`"abc"` vẫn nằm nguyên xi ở đầu bộ đệm `std::cin`**, và cờ `failbit` bật lên làm khóa cứng đường ống cho tới khi được xử lý.
</details>

---

# CHẶNG 3 — PHẦN III. PHẪU THUẬT KHÔI PHỤC LUỒNG (`clear` + `ignore`) & CÁC CA BIÊN HIỂM HÓC

### 11. Bước cứu hộ 1: `std::cin.clear()` — Mở khóa công tắc cờ lỗi

Nhiều người bị tên hàm `.clear()` đánh lừa, tưởng nó "xóa sạch chữ rác trong bộ đệm bàn phím" giống như `str.clear()` của `std::string` ở Bài 012. **KHÔNG PHẢI!**
- Trên `std::string`, `text.clear()` xóa nội dung chuỗi về `""`.
- Trên luồng `std::cin`, **`std::cin.clear()` chỉ có đúng một nhiệm vụ: đặt lại các cờ trạng thái lỗi (`failbit`, `eofbit`, `badbit`) về trạng thái khỏe mạnh `goodbit`!**
- **Nó không hề xóa dù chỉ 1 byte ký tự nào trong bộ đệm!** Nếu anh chỉ gọi `std::cin.clear()` mà không vứt bỏ chuỗi `"hide\n"` đang kẹt ở đầu ống, thì ngay lệnh `std::cin >> x` kế tiếp sẽ lại va đúng vào chữ `'h'` đó và bật `failbit` trở lại ngay tức khắc!

---

### 12. Bước cứu hộ 2: `std::cin.ignore(...)` & Thư viện `<limits>` — Xả sạch dòng rác

Để rút và vứt bỏ toàn bộ phần ký tự còn kẹt trên dòng hiện tại cho đến hết dấu xuống dòng `'\n'`, ta cần nạp thêm header `<limits>` và gọi:

```cpp
#include <limits>

std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
```

Nhìn dòng lệnh hơi dài nhưng khi tách đôi 2 đối số của `std::cin.ignore(count, delimiter)`, bản chất của nó trong vắt:
1. **Đối số thứ nhất — `std::numeric_limits<std::streamsize>::max()`:**
   Trả về con số kích thước luồng tối đa mà hệ thống biểu diễn được (hiểu nôm na là **"bỏ qua không giới hạn số lượng ký tự"**).
   - *Tại sao không viết đại `std::cin.ignore(100, '\n')` cho ngắn?* Vì nếu người chơi (hoặc mèo chạy ngang bàn phím, hoặc kẻ kiểm thử phá hoại) đè phím gõ 150 ký tự chữ trên 1 dòng, `ignore(100, '\n')` chỉ quét sạch 100 chữ đầu rồi dừng lại — **50 chữ rác còn lại vẫn sống sót trong ống** để làm nổ tung lần nhập tiếp theo! Dùng `max()` của `<limits>` là chuẩn mực tuyệt đối trong C++ hiện đại.
2. **Đối số thứ hai — `'\n'`:**
   Điểm dừng xả: rút bỏ liên tiếp các byte khỏi `std::cin` cho tới khi **gặp và rút bỏ xong luôn ký tự `'\n'` đầu tiên** (hoặc chạm `EOF`). Sau dòng này, đầu đường ống `std::cin` sạch bóng, sẵn sàng đón dòng nhập mới!

---

### 13. Luật Thứ Tự Bất Khả Xâm Phạm: BẮT BUỘC `clear()` TRƯỚC, `ignore()` SAU!

Hãy soi hai đoạn code chỉ đảo thứ tự 2 dòng nhưng một bên cứu sống chương trình, một bên vô dụng hoàn toàn:

```cpp
// ❌ SAI THỨ TỰ (Vô tác dụng hoàn toàn!):
std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n'); // 1. Chạy khi failbit đang = 1 -> BỊ BỎ QUA!
std::cin.clear();                                                   // 2. Mở cờ, nhưng "hide\n" VẪN CÒN NGUYÊN!

// ✅ ĐÚNG THỨ TỰ CHUẨN MỰC:
std::cin.clear();                                                   // 1. Mở khóa đường ống trước (failbit -> 0)
std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n'); // 2. Đường ống đã mở -> xả sạch "hide\n"!
```

**Giải thích cơ chế:** Bản thân `std::cin.ignore(...)` cũng là một thao tác đọc/rút ký tự trên luồng `std::cin`. Khi `failbit` đang bật (đường ống đang khóa), `ignore()` nhìn thấy luồng đang lỗi nên **tự động từ chối hoạt động và thoát ra ngay** mà không rút được byte nào! Vì vậy, mở khóa bằng `clear()` luôn phải đi trước một bước.

---

### 14. Giải quyết dứt điểm món nợ Bài 012: Nối mượt `std::cin >>` sang `std::getline`

Ở Mục 24 của Bài 012, anh đã biết: khi `std::cin >> sectorDepth;` đọc thành công con số `4` từ dòng `"4\n"`, nó **để sót lại byte `'\n'` ngay đầu đường ống**, làm câu lệnh `std::getline(std::cin, nodeName);` phía sau hốt ngay dấu `'\n'` đó và bị trôi thành chuỗi rỗng `""`.

Bây giờ anh đã có lời giải hoàn chỉnh và sạch tuyệt đối: **Ngay sau khi `std::cin >> x` đọc thành công, gọi `ignore(..., '\n')` để dọn sạch phần đuôi dòng (bao gồm dấu `'\n'`)!**

```cpp
int sectorDepth{};
std::string nodeName{};

if (std::cin >> sectorDepth) {
    // Dọn sạch phần còn lại trên dòng nhập số (đặc biệt là ký tự '\n' bị bỏ sót)
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');

    // Bây giờ gọi std::getline nối tiếp mượt mà 100%, dừng chờ người chơi gõ tên đàng hoàng!
    std::getline(std::cin, nodeName);
}
```

---

### 15. Giải phẫu 2 Ca Biên Hiểm Hóc: Trích xuất một phần (`"12abc"`, `"12.75"`) & Tràn số `int`

Một kỹ sư làm việc cùng AI không chỉ biết trường hợp `"15"` hay `"abc"`, mà phải nhìn thấu 2 ca biên lai ghép sau:

#### Ca biên A — Chuỗi bắt đầu bằng số nhưng dính chữ hoặc dấu chấm ở đuôi (`"12abc\n"`, `"12.75\n"`, `"12 99\n"`)
Chuyện gì xảy ra khi chạy `std::cin >> shards;` (với `shards` kiểu `int`)?
1. Pha 2 đọc `'1'`, `'2'` → ghép thành số `12`.
2. Pha 3 chạm `'a'` (hoặc `'.'`, hoặc `' '`) → phanh gấp!
3. Vì đã thu được ít nhất 1 chữ số hợp lệ (`12`), **`std::cin >> shards` TRẢ VỀ `true` (THÀNH CÔNG!)**, `shards` nhận giá trị `12`, còn `"abc\n"` (hoặc `".75\n"`, `" 99\n"`) nằm lại trong bộ đệm!
4. **Tác dụng bảo vệ của `ignore(..., '\n')` sau khi đọc thành công:**
   - Nếu không gọi `ignore(..., '\n')`, chữ `"abc\n"` nằm lại sẽ làm hỏng bước nhập tiếp theo!
   - Khi có gọi `ignore(..., '\n')`, phần đuôi `"abc\n"` bị quét sạch khỏi đường ống (tuy nhiên lưu ý trung thực: với `operator>>` cơ bản của Bài 013, chương trình vẫn chấp nhận phần đầu là số `12`).
   - *(Góc mở rộng kết hợp Bài 012 nếu sau này anh muốn **từ chối luôn cả dòng `"12abc"`**)*: Thay vì `ignore`, ta có thể dùng `std::string tail{}; std::getline(std::cin, tail);` để hứng phần đuôi còn lại trên dòng đó — nếu `tail.find_first_not_of(" \t") != std::string::npos` (tức đuôi có ký tự khác khoảng trắng), ta bác bỏ luôn dòng nhập! Ở Bài 013 chuẩn lộ trình, dùng `ignore(..., '\n')` là đã đạt yêu cầu bảo vệ luồng an toàn mà chưa cần tự viết parser phức tạp.

#### Ca biên B — Con số có toàn chữ số nhưng vượt quá sức chứa 32-bit của `int` (`999999999999999\n`)
- Kiểu `int` 32-bit thông dụng chỉ chứa tối đa `2,147,483,647`.
- Khi người chơi gõ `999999999999999`, `std::cin >> shards` phát hiện **tràn số (*overflow*)** ngay trong lúc lắp ghép → nó **bật `failbit` (`!(std::cin >> shards)` là `true`)** và kẹp `shards` ở `2147483647`.
- Nhờ ta kiểm tra `if (!(std::cin >> shards))` trước tiên, ca tràn số khổng lồ này tự động bị tóm gọn vào **Ca 3 (Sai định dạng / Lỗi trích xuất)** một cách an toàn tuyệt đối, không bao giờ gây tràn bộ nhớ ngầm!

#### ⏸️ Trạm tự kiểm Chặng 3 (30 giây)
1. Nếu gọi `std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');` khi `std::cin.fail()` đang là `true` (chưa gọi `clear()`), chuyện gì xảy ra với các ký tự lỗi trong bộ đệm?
2. Người chơi gõ `15.8` rồi nhấn `Enter` vào lệnh `int hp{}; std::cin >> hp;`. Giá trị `hp` bằng bao nhiêu, `cin.fail()` là `true` hay `false`, và những byte nào còn sót trong bộ đệm ngay trước khi gọi `ignore`?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 3</summary>

1. **Không có ký tự nào được xóa cả!** Vì đường ống đang bị khóa (`failbit == 1`), `ignore()` từ chối chạy và thoát ngay, toàn bộ chuỗi lỗi vẫn kẹt nguyên ở đầu bộ đệm.
2. `hp` nhận giá trị **`15`**, `cin.fail()` là **`false`** (đọc phần nguyên thành công!), và trong bộ đệm vẫn còn sót **`['.']['8']['\n']`**. Nhờ gọi `ignore(..., '\n')` ngay sau đó, phần `".8\n"` được dọn sạch để không làm kẹt lượt đọc kế tiếp.
</details>

---

# CHẶNG 4 — PHẦN IV. PHÂN TÁCH "SAI ĐỊNH DẠNG" VỚI "NGOÀI MIỀN GAMEPLAY" & KIẾN TRÚC 3 TẦNG

### 16. Hai tầng lỗi không bao giờ được gộp chung: Lỗi Định dạng C++ vs Lỗi Miền Gameplay

Hãy đặt mình vào vị trí người chơi đang điều khiển `MyceliumNode` còn `20` mảnh `Theiti` trong đêm tối:
- Nếu người chơi gõ nhầm `"hide"` vào ô hỏi số lượng mảnh `Theiti` cần nạp → đây là **Lỗi Định Dạng (*Format Error*)**: người chơi đang gõ nhầm câu lệnh chữ vào ô nhập số. Thông báo đúng phải là: *"Dữ liệu nhập không phải số nguyên!"*.
- Nếu người chơi gõ `35` (trong khi kho chỉ có `20`), hoặc gõ `0`, hoặc `-5` → đây là **Lỗi Ngoài Miền (*Out-of-Range / Domain Violation*)**: C++ đọc con số hoàn toàn thành công, người chơi hiểu đúng ô này cần gõ số, chỉ là con số đó vượt quá tài nguyên hiện có hoặc vi phạm quy tắc vật lý của game. Thông báo đúng phải chỉ rõ miền: *"Số lượng 35 vượt quá kho dự trữ hiện tại [1..20]!"*.

| Tiêu chí so sánh | Sai định dạng (*Format Error*) | Ngoài miền hợp lệ (*Out-of-Range*) |
| :--- | :--- | :--- |
| **Ai phát hiện ra?** | Bộ trích xuất luồng `std::cin >> x` của C++. | Hàm kiểm tra luật Gameplay của anh (`if (x < min || x > max)`). |
| **Trạng thái `std::cin.fail()`** | **`true`** (cần `clear()` + `ignore()`). | **`false`** (luồng hoàn toàn khỏe mạnh, chỉ cần `ignore()` phần dư dòng). |
| **Biến `x` có chứa ý định của người chơi?** | Không (bị ép về `0` hoặc `INT_MAX`/`INT_MIN`). | **Có!** Chứa đúng con số `-5` hoặc `35` để in phản hồi cụ thể cho người chơi. |

---

### 17. Kiến trúc Cổng Nhập Số 3 Tầng trong *Prototype of Devourer*

Giống như kiến trúc 3 tầng cho chuỗi lệnh ở Bài 012, mọi bước nhập số chuẩn mực đều đi qua phễu 3 tầng:

```mermaid
flowchart TD
    IN["Bộ đệm std::cin"] --> G1{"Tầng 1: std::cin >> x<br/>Đọc định dạng thành công?"}
    G1 -->|"Thất bại (false)"| EOF_CHK{"std::cin.eof()?"}
    EOF_CHK -->|"Có"| C4["Ca 4: EOF<br/>Báo mất luồng & dừng an toàn"]
    EOF_CHK -->|"Không"| C3["Ca 3: Sai định dạng<br/>cin.clear() + cin.ignore()<br/>Bảo toàn trạng thái"]
    G1 -->|"Thành công (true)"| CLEAN["cin.ignore(..., '\\n')<br/>Dọn sạch phần dư dòng"]
    CLEAN --> G2{"Tầng 2: Kiểm miền Gameplay<br/>min <= x && x <= max?"}
    G2 -->|"Sai (Ngoài miền)"| C2["Ca 2: Ngoài miền<br/>Báo rõ [min..max]<br/>Bảo toàn trạng thái"]
    G2 -->|"Đúng (Trong miền)"| C1["Ca 1: Giao dịch Tầng 3<br/>Cập nhật Theiti / MyceliumNode / Duplio"]
```

---

### 18. Bẫy "Trừ tài nguyên trước khi kiểm miền" (*Premature State Mutation*)

Trong game sinh tồn tài nguyên khan hiếm như *Prototype of Devourer*, mỗi mảnh `Theiti` là máu thịt của quần thể `Devouka`. Hãy tránh tuyệt đối lỗi viết vội sau:

```cpp
// ❌ BUG LOGIC NGHIÊM TRỌNG: Trừ kho trước khi xác nhận miền hợp lệ!
int requested{};
if (std::cin >> requested) {
    storedTheiti -= requested; // NẾU requested = -50 -> storedTheiti TỰ DƯNG ĐƯỢC CỘNG THÊM 50 (Hack tài nguyên)!!
    if (requested < 1) {
        std::cout << "So luong khong hop le!\n"; // Báo lỗi nhưng tiền đã mất / đã bị hack xong rồi!
    }
}
```
- **Nguyên tắc giao dịch nguyên tử (*Atomic / All-or-Nothing Update*):** Chỉ khi dữ liệu đi lọt qua **cả Tầng 1 (Stream) lẫn Tầng 2 (Miền `[min, max]`)**, các câu lệnh sửa trạng thái (`storedTheiti -= requested;`, `myceliumRadius = ...`) ở **Tầng 3** mới được phép chạy!

---

### 19. Bốn mẫu kiểm tra số thực chiến trong *Prototype of Devourer*

#### Mẫu 1 — Kiểm duyệt Lô Ấp Bào tử Chiến binh `Duplio` (Giới hạn Trần Sinh khối Kép)
Số lượng `Duplio` ấp ra vừa phải `>= 1`, vừa không vượt quá số khe ấp của ổ (`kMaxHatchSlots`), vừa không vượt quá khả năng chi trả sinh khối hiện có (`availableBiomass / kBiomassPerDuplio`):
```cpp
bool CanHatchDuplioBatch(int count, int availableBiomass) {
    const int kBiomassPerDuplio{8};
    const int kMaxHatchSlots{5};
    const int maxAffordable{availableBiomass / kBiomassPerDuplio};

    return count >= 1 && count <= kMaxHatchSlots && count <= maxAffordable;
}
```

#### Mẫu 2 — Kiểm tra Số thực `double`: Cường độ Chùm Đèn Pha `Invader` (`[0.0 .. 1.0]`)
`std::cin >>` hoạt động cùng một nguyên lý cho `double` (chấp nhận dấu chấm thập phân như `0.75`):
```cpp
bool IsValidSearchlightIntensity(double intensity) {
    return intensity >= 0.0 && intensity <= 1.0;
}
```
*(Lưu ý biên: nếu nhập `"abc"` vào `double`, `failbit` vẫn bật y hệt `int` và khôi phục bằng đúng cặp `clear()` + `ignore()`!).*

#### Mẫu 3 — Chọn Khe Hạch Rễ Trung chuyển (`1`, `2`, hoặc `3` — Menu Số Tường Minh)
Khi làm bảng chọn bằng phím số `1..3`, áp dụng đúng bài học chống bẫy `else` từ Bài 012:
```cpp
std::string DescribeRelayTargetSlot(int slotIndex) {
    if (slotIndex == 1) {
        return "Chuyen sinh khoi toi MyceliumNode Bac";
    } else if (slotIndex == 2) {
        return "Chuyen sinh khoi toi MyceliumNode Nam";
    } else if (slotIndex == 3) {
        return "Rut toan bo ve Hach Re Trung Tam Devouka";
    } else {
        return "Loi ngoai mien: Khe hach re #" + std::to_string(slotIndex) +
               " khong ton tai (chi chon 1..3)";
    }
}
```

#### Mẫu 4 — Đóng gói Hàm Tiện ích Dọn Dòng & Khôi phục Luồng (Tái sử dụng sạch sẽ)
Tách thao tác dọn luồng thành 2 hàm nhỏ có tên tự giải thích giúp `main()` đọc sáng sủa như văn xuôi:
```cpp
void DiscardCurrentInputLine() {
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
}

void RecoverFailedInputStream() {
    std::cin.clear();
    DiscardCurrentInputLine();
}
```

---

### 20. Nhìn xa vừa đủ: Hai trường phái nhập số trong C++ thực tế

Để sau này khi đọc code dự án lớn hoặc code do AI đề xuất anh không bị bỡ ngỡ, trong thế giới C++ có **2 trường phái nhập số từ console**:
1. **Trường phái Stream trực tiếp (`std::cin >> x` + `clear()` + `ignore()`) — Trọng tâm Bài 013:**
   Ngắn gọn, có sẵn ngay trong `<iostream>` + `<limits>`, không cần tự xử lý chuỗi, cực kỳ phổ biến trong các bài học C++ và công cụ console chuẩn. Điểm cần nhớ là hành vi cắt phần đầu trên `"12abc"` (Mục 15).
2. **Trường phái Đọc nguyên dòng rồi phân tích (`std::getline` + `std::from_chars` / `std::stoi`) — Sẽ gặp ở các bài nâng cao:**
   Đọc cả dòng thành `std::string` trước (nhờ vậy đường ống `std::cin` không bao giờ bị bật `failbit` do sai chữ!), rồi mới chuyển chuỗi đó thành số và kiểm tra không còn ký tự rác nào dư ở cuối. Lộ trình `POA96` cố ý chưa ép anh viết bộ parser loại 2 ở Bài 013 để anh nắm thật chắc cơ chế cờ trạng thái `stream` — nền tảng bắt buộc để học đọc/ghi file lưu game (`std::ifstream` / `std::ofstream`) ở **Bài 037**!

#### ⏸️ Trạm tự kiểm Chặng 4 (30 giây)
1. Vì sao khi người chơi nhập `-10` vào ô yêu cầu `[1..20]`, ta **không cần** gọi `std::cin.clear()`, nhưng **vẫn nên** gọi `std::cin.ignore(..., '\n')`?
2. Chuyện gì xảy ra nếu ta viết `storedTheiti -= requested;` trước dòng `if (requested < 1 || requested > storedTheiti)` khi người chơi nhập `-999`?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 4</summary>

1. Không cần `std::cin.clear()` vì `-10` là số nguyên đúng định dạng nên `failbit` không hề bật (`std::cin` đang `good`). Nhưng vẫn cần `std::cin.ignore(..., '\n')` vì `std::cin >>` đã để sót ký tự `'\n'` (hoặc phần dư cuối dòng) trong bộ đệm, cần dọn sạch cho lượt nhập kế tiếp.
2. Phép trừ số âm `storedTheiti - (-999)` biến thành **cộng thêm `999` mảnh `Theiti` khống** vào kho trước khi câu lệnh `if` kịp báo lỗi — tạo ra lỗ hổng nhân bản tài nguyên nghiêm trọng!
</details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB: NHẬN DIỆN 4 CA NHẬP & CỨU LUỒNG THỰC CHIẾN

> [!NOTE]
> Cả 2 chương trình Lab dưới đây đều viết bằng **100% Standard C++20**, đã được biên dịch kiểm thử thực tế với `g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror` (0 lỗi, 0 cảnh báo) qua đầy đủ các kịch bản số hợp lệ, số âm, vượt trần, sai định dạng chữ, tràn kiểu `int` và `EOF`.

### 21A. Bản Lab 1 ( Chuẩn hóa Tầng 1 + Tầng 2) — `Duplio Hatching Batch Validator v0.1`

**Đặc tả yêu cầu:**
1. Yêu cầu người chơi nhập số lượng cá thể `Duplio` cần ấp trong một mẻ (`[1..6]`).
2. Nhận diện và in thông điệp phân biệt chính xác **4 ca nhập**: `EOF`, `Format Error` (kèm khôi phục luồng chuẩn 2 bước), `Out-of-Range` (thấp hơn đáy hoặc vượt trần), và `Valid`.
3. Tách riêng hàm thuần `ClassifyDuplioSpawnBatch(int requestedCount, int minBatch, int maxBatch)` để kiểm miền độc lập với `std::cin`.

```cpp
#include <iostream>
#include <limits>
#include <string>

// Tầng 2 (Domain Validation): Phân loại con số ĐÃ ĐỌC THÀNH CÔNG theo luật Gameplay
std::string ClassifyDuplioSpawnBatch(int requestedCount, int minBatch, int maxBatch) {
    if (requestedCount < minBatch) {
        return "Rejected [Out-of-Range Low]: So luong ap Duplio phai >= " +
               std::to_string(minBatch);
    }
    if (requestedCount > maxBatch) {
        return "Rejected [Out-of-Range High]: Vuot qua tran sinh khoi Devouka (toi da " +
               std::to_string(maxBatch) + ")";
    }
    return "Accepted [Valid]: Bat dau ap " + std::to_string(requestedCount) +
           " ca the Duplio trong bong toi";
}

int main() {
    const int kMinSpawnBatch{1};
    const int kMaxSpawnBatch{6};

    std::cout << "Nhap so luong Duplio can ap [" << kMinSpawnBatch
              << ".." << kMaxSpawnBatch << "]: ";

    int requestedCount{};

    // Tầng 1 (Stream & Format Check): Kiểm tra trích xuất số trên std::cin
    if (!(std::cin >> requestedCount)) {
        if (std::cin.eof()) {
            std::cout << "Result: Signal lost [EOF - Het dau vao]\n";
            return 0;
        }

        // Ca 3: Sai định dạng (failbit bật mà chưa EOF) -> khôi phục luồng chuẩn 2 bước
        std::cin.clear();
        std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
        std::cout << "Result: Rejected [Format Error - Khong phai so nguyen hop le]\n";
        return 0;
    }

    // Đọc số thành công -> dọn sạch phần còn lại trên dòng (bao gồm '\n')
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');

    // Tầng 2: Đối chiếu miền hợp lệ của Gameplay
    std::cout << "Result: "
              << ClassifyDuplioSpawnBatch(requestedCount, kMinSpawnBatch, kMaxSpawnBatch)
              << '\n';
    return 0;
}
```

---

### 21B. Bản Lab 2 (Giao dịch Tầng 3 + Chứng minh Cứu Luồng nối sang `std::getline`) — `Mycelium Theiti Infusion Console v0.1`

Điểm đắt giá nhất của Bản Lab 2 này là nó gồm **2 bước nhập liên tiếp** mà chưa cần vòng lặp (Bài 014):
- **Bước 1:** Nhập số mảnh `Theiti` muốn nạp vào `MyceliumNode` (`[1..20]`). Dù ở Bước 1 người chơi nhập đúng (`5`), nhập ngoài miền (`-4`, `99`), hay **gõ bừa chữ `"hide"` làm khóa luồng `std::cin`**, quy trình `clear()` + `ignore()` của chúng ta đều **cứu sống và dọn sạch đường ống**!
- **Bước 2:** Nhờ đường ống đã được cứu sống và quét sạch `'\n'`, lệnh `std::getline(std::cin, duplioNote)` ở Bước 2 **luôn dừng lại chờ người chơi nhập ghi chú cho `Duplio` một cách hoàn hảo**, không bao giờ bị trôi dòng hay bị đóng băng!

```cpp
#include <iostream>
#include <limits>
#include <string>

// Kiểm tra miền hợp lệ cho lượng Theiti truyền vào MyceliumNode
bool IsValidTheitiBatch(int requestedShards, int minBatch, int availableShards) {
    return requestedShards >= minBatch && requestedShards <= availableShards;
}

// Tính bán kính vùng rễ an toàn mới của MyceliumNode sau khi nạp Theiti
int CalculateExpandedRadius(int currentRadius, int infusedShards) {
    const int kRadiusPerShard{2};
    return currentRadius + (infusedShards * kRadiusPerShard);
}

// Dọn sạch phần còn lại trên dòng hiện tại trong bộ đệm std::cin
void DiscardRemainingLine() {
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
}

int main() {
    const int kMinInfusion{1};
    int storedTheiti{20};
    int myceliumRadius{12};

    std::cout << "=== MYCELIUM THEITI INFUSION CONSOLE v0.1 (POA13) ===\n";
    std::cout << "Kho Theiti: " << storedTheiti
              << " | Ban kinh MyceliumNode: " << myceliumRadius << "m\n\n";

    std::cout << "Nhap so manh Theiti muon nap [" << kMinInfusion
              << ".." << storedTheiti << "]: ";

    int requestedShards{};
    if (!(std::cin >> requestedShards)) {
        if (std::cin.eof()) {
            std::cout << "-> [Ca 4 - EOF] Mat ket noi luong tin hieu. Huy giao dich an toan.\n";
            return 0;
        }

        // Ca 3: Sai định dạng (vd: người chơi gõ "hide" hoặc số tràn kiểu int)
        std::cout << "-> [Ca 3 - Sai dinh dang] Du lieu nhap khong phai so nguyen hop le!\n";
        std::cin.clear();       // Bước A: Mở khóa cờ lỗi failbit trên std::cin
        DiscardRemainingLine(); // Bước B: Rút bỏ chuỗi lỗi còn kẹt trên dòng
    } else {
        // Đọc số thành công -> dọn phần dư trên dòng (bao gồm '\n')
        DiscardRemainingLine();

        if (!IsValidTheitiBatch(requestedShards, kMinInfusion, storedTheiti)) {
            // Ca 2: Đúng định dạng C++ nhưng ngoài miền luật Gameplay
            std::cout << "-> [Ca 2 - Ngoai mien] So luong " << requestedShards
                      << " nam ngoai pham vi cho phep [" << kMinInfusion
                      << ".." << storedTheiti << "]. Kho giu nguyen.\n";
        } else {
            // Ca 1: Hợp lệ cả định dạng lẫn miền Gameplay -> Giao dịch cập nhật trạng thái
            storedTheiti -= requestedShards;
            myceliumRadius = CalculateExpandedRadius(myceliumRadius, requestedShards);
            std::cout << "-> [Ca 1 - Thanh cong] Da nap " << requestedShards
                      << " Theiti! Ban kinh an toan mo rong len "
                      << myceliumRadius << "m.\n";
        }
    }

    // Bước 2: Chứng minh luồng std::cin đã sạch & khỏe mạnh để nối sang std::getline (Bài 012)
    std::cout << "\nNhap lenh ghi chu cho Duplio canh gac: ";
    std::string duplioNote{};
    if (!std::getline(std::cin, duplioNote)) {
        std::cout << "-> [EOF o buoc 2] Khong nhan duoc ghi chu Duplio.\n";
    } else if (duplioNote.empty()) {
        std::cout << "-> [Ghi chu] Khong co ghi chu moi (Duplio giu che do an nap mac dinh).\n";
    } else {
        std::cout << "-> [Ghi chu da luu] [" << duplioNote << "]\n";
    }

    std::cout << "\n[Tong ket] Kho Theiti con: " << storedTheiti
              << " | Ban kinh MyceliumNode: " << myceliumRadius << "m\n";
    return 0;
}
```

---

### 22. Giải phẫu Hợp đồng Hàm (`Function Contract`)

| Thành phần Hợp đồng | `ClassifyDuplioSpawnBatch` (Lab 1) | `IsValidTheitiBatch` & `CalculateExpandedRadius` (Lab 2) |
| :--- | :--- | :--- |
| **Đầu vào (`Inputs`)** | `requestedCount`, `minBatch`, `maxBatch` (đều là `int`). | `requestedShards`, `minBatch`, `availableShards` (`int`); `currentRadius`, `infusedShards` (`int`). |
| **Tiền điều kiện (`Preconditions`)** | `requestedCount` đã được `std::cin >>` trích xuất thành công; `minBatch <= maxBatch`. | `minBatch >= 1`, `availableShards >= 0`; hàm `CalculateExpandedRadius` chỉ được gọi **sau khi** `IsValidTheitiBatch` trả về `true`. |
| **Đầu ra (`Output`)** | `std::string` phân loại rõ `Out-of-Range Low`, `Out-of-Range High`, hoặc `Valid`. | `bool` (`true` nếu nằm trong `[minBatch, availableShards]`) và `int` (bán kính mới). |
| **Bất biến bảo toàn (`Invariants`)** | Không chạm tới `std::cin` hay trạng thái bên ngoài. | Trong `main()`, `0 <= storedTheiti <= 20` và `myceliumRadius >= 12` luôn đúng trong mọi kịch bản nhập lỗi! |
| **Tác dụng phụ (`Side Effects`)** | **Không có** (*Pure Function*). | **Không có** (*Pure Functions*); việc thay đổi `std::cin` được cô lập riêng ở `DiscardRemainingLine()`. |

---

### 23. Ma trận Kiểm thử 10 Ca Biên (`Test Matrix` trên Lab 2)

| Mã ca | Dòng 1 (Số `Theiti`) | Dòng 2 (Ghi chú `Duplio`) | Phân loại Bước 1 | Kho `Theiti` & Bán kính cuối | Ghi chú Bước 2 nhận được | Bất biến kiểm chứng |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **T1** | `5` | `scout north edge` | **Ca 1 (Thành công)** | `15` mảnh, `22m` | `[scout north edge]` | Tính toán đúng; `ignore` dọn sạch `'\n'` nên `getline` không bị trôi! |
| **T2** | `1` *(biên dưới)* | `hold cover` | **Ca 1 (Thành công)** | `19` mảnh, `14m` | `[hold cover]` | Kiểm chứng dấu `>=` tại biên dưới `kMinInfusion = 1`. |
| **T3** | `20` *(biên trên)* | `all in surge` | **Ca 1 (Thành công)** | `0` mảnh, `52m` | `[all in surge]` | Kiểm chứng dấu `<=` tại biên trên `storedTheiti = 20` (vét sạch kho hợp lệ). |
| **T4** | `0` *(sát dưới biên)* | `wait` | **Ca 2 (Ngoài miền)** | `20` mảnh, `12m` *(giữ nguyên)* | `[wait]` | Số `0` không làm bật `failbit`, bị chặn đúng ở Tầng 2. |
| **T5** | `-4` *(số âm)* | `hold dark cover` | **Ca 2 (Ngoài miền)** | `20` mảnh, `12m` *(giữ nguyên)* | `[hold dark cover]` | Chống lỗi trừ số âm làm tăng khống tài nguyên! |
| **T6** | `21` *(vượt trần 1 đơn vị)* | ` abort` | **Ca 2 (Ngoài miền)** | `20` mảnh, `12m` *(giữ nguyên)* | `[ abort]` | Chặn vượt kho dự trữ; `getline` giữ nguyên dấu cách đầu của ghi chú. |
| **T7** | `hide` *(gõ chữ)* | `retreat to node` | **Ca 3 (Sai định dạng)** | `20` mảnh, `12m` *(giữ nguyên)* | **`[retreat to node]`** | **Chứng minh `clear()` + `ignore()` đã cứu sống luồng bị khóa!** |
| **T8** | `99999999999999999999` *(tràn `int`)* | `hold position` | **Ca 3 (Sai định dạng)** | `20` mảnh, `12m` *(giữ nguyên)* | `[hold position]` | Tràn số 32-bit bật `failbit`, không lọt xuống Tầng 2 với giá trị rác. |
| **T9** | `5` | *(chỉ nhấn Enter)* | **Ca 1 (Thành công)** | `15` mảnh, `22m` | *(Ghi chú mặc định rỗng)* | Phân biệt dòng rỗng hợp lệ ở Bước 2 với `EOF`. |
| **T10** | `Ctrl+Z` + `Enter` (Win) / `Ctrl+D` (Linux) | *(dừng ngay)* | **Ca 4 (EOF)** | Dừng an toàn từ Bước 1 | *(không chạy tới)* | Không nhầm `EOF` thành số `0` hay lỗi gõ sai chữ. |

---

### 24. Ghi chú Visual Studio (Windows) & Workflow Kiểm duyệt Code AI

1. **Lưu ý đặc thù trên Windows khi dùng `<limits>`:**
   - Hôm nay ta chỉ dùng `<iostream>`, `<limits>`, `<string>` thuần chuẩn C++20 nên chạy mượt 100% trên Visual Studio.
   - *(Mẹo kinh nghiệm bỏ túi cho tương lai)*: Sau này nếu có lúc nào anh `#include <windows.h>` của hệ điều hành Windows, thư viện cũ của Windows hay định nghĩa macro tên là `max` đè lên `std::numeric_limits<...>::max()` gây lỗi biên dịch kỳ lạ. Khi đó chỉ cần `#define NOMINMAX` trước `<windows.h>` hoặc bọc ngoặc tròn `(std::numeric_limits<std::streamsize>::max)()` là hóa giải ngay!
2. **Checklist 4 điểm khi Review đoạn code nhập số do AI viết:**
   - AI có kiểm tra kết quả của `if (!(std::cin >> x))` không, hay đọc xong dùng `x` luôn?
   - AI có tách riêng `std::cin.eof()` khỏi lỗi gõ sai định dạng không?
   - Trong nhánh lỗi định dạng, AI có gọi **`std::cin.clear()` TRƯỚC `std::cin.ignore(...)`** và dùng `std::numeric_limits<std::streamsize>::max()` thay vì con số cứng `100` / `256` không?
   - Phép kiểm tra miền `[min, max]` có đặt **trước** mọi dòng lệnh trừ máu / trừ tài nguyên không?

---

# CHẶNG 6 — PHẦN VI & VII. BÀI TẬP TRUY VẾT, AI CODE REVIEW, ĐỔI LUẬT & CHECKLIST

> [!IMPORTANT]
> Hãy tự tay nhẩm truy vết bộ đệm `std::cin`, các cờ `eofbit` / `failbit` và giá trị biến cho các bài từ **Bài A → Bài H** trước khi bấm mở mục **🔑 Đáp án & Giải thích đối chiếu** bên dưới nhé!

### Bài A. Truy vết Bộ đệm & Cờ Stream qua 3 kịch bản
Cho đoạn code:
```cpp
int shards{12};
bool ok{static_cast<bool>(std::cin >> shards)};
```
Hãy xác định giá trị của **`ok`**, **`std::cin.fail()`**, **`std::cin.eof()`**, giá trị biến **`shards`** sau lệnh đọc, và **những ký tự còn nằm lại trong bộ đệm `std::cin`** cho 4 trường hợp người chơi nhập sau:
1. `"   8\n"` *(3 dấu cách, số 8, rồi Enter)*
2. `"-3\n"`
3. `"theiti\n"`
4. `"9abc\n"`

---

### Bài B. Thảm họa "Đóng băng đường ống" khi thiếu `clear()` / `ignore()`
```cpp
#include <iostream>

int main() {
    int nodeId{5};
    int theitiAmount{10};

    std::cin >> nodeId;
    std::cin >> theitiAmount;

    std::cout << "Node: " << nodeId << " | Theiti: " << theitiAmount << '\n';
}
```
Giả sử khi chương trình chạy, người chơi lỡ tay gõ `root 7` rồi nhấn `Enter`.
1. Chương trình có dừng lại lần thứ hai để chờ người chơi gõ `theitiAmount` không? Vì sao?
2. Dòng `std::cout` cuối cùng in ra chính xác những con số nào cho `nodeId` và `theitiAmount`?

---

### Bài C. Bẫy đảo ngược thứ tự `ignore()` và `clear()`
Một lập trình viên viết nhánh phục hồi lỗi định dạng như sau:
```cpp
int count{};
if (!(std::cin >> count)) {
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
    std::cin.clear();
}
std::string note{};
std::getline(std::cin, note);
std::cout << "Note: [" << note << "]\n";
```
Giả sử ở bước nhập `count`, người chơi gõ `bad_input` rồi nhấn `Enter`.
1. Chương trình có dừng chờ người chơi gõ `note` ở dòng `std::getline` không?
2. Dòng `Note: [...]` sẽ in ra chính xác nội dung gì? Giải thích từng bước vì sao!

---

### Bài D. Truy vết Phối hợp `std::cin >>` và `std::getline` (Không có vs Có `ignore`)
So sánh 2 đoạn code khi người chơi gõ dòng thứ nhất là `3` + `Enter`, dòng thứ hai là `Dark Mycelium 03` + `Enter`:
- **Đoạn 1:**
  ```cpp
  int level{};
  std::string name{};
  std::cin >> level;
  std::getline(std::cin, name);
  ```
- **Đoạn 2:**
  ```cpp
  int level{};
  std::string name{};
  if (std::cin >> level) {
      std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
      std::getline(std::cin, name);
  }
  ```
Hãy chỉ rõ giá trị của `level` và `name` (kèm `.size()` của `name`) ở cả Đoạn 1 và Đoạn 2.

---

### Bài E. AI Code Review — Bắt 4 lỗi chí mạng trong hàm nạp năng lượng sinh học
Giả sử anh nhờ AI viết đoạn nhập lượng sinh khối chuyển từ `MyceliumNode` sang ấp `Duplio` (tối thiểu `1`, tối đa không quá `currentBiomass`), và AI sinh ra đoạn code sau:
```cpp
int currentBiomass{30};
int transfer{};

std::cout << "Nhap sinh khoi can chuyen: ";
std::cin >> transfer;

if (transfer == 0) {
    std::cout << "Loi: Ban vua nhap chu sai dinh dang!\n";
    std::cin.clear();
    std::cin.ignore(10, '\n');
} else {
    currentBiomass -= transfer;
    if (transfer > currentBiomass) {
        std::cout << "Vuot qua kho du tru!\n";
    }
}
```
Hãy đóng vai Senior Reviewer bắt trọn **4 lỗi nghiêm trọng** trong đoạn code trên:
1. Lỗi dùng `if (transfer == 0)` để đoán lỗi sai định dạng (nêu ít nhất 2 kịch bản làm câu `if` này phán đoán sai bét!).
2. Lỗi dùng con số cứng `10` trong `std::cin.ignore(10, '\n')` và bỏ quên trường hợp `EOF`.
3. Lỗi trừ `currentBiomass -= transfer;` trước khi kiểm tra miền (thử nhập `transfer = -100` và `transfer = 20` khi `currentBiomass = 30` để thấy ngay cái sai động trời của điều kiện `if (transfer > currentBiomass)` sau khi đã trừ!).
4. Viết lại đoạn code chuẩn C++20 sạch sẽ, bảo toàn bất biến.

---

### Bài F. Phân loại nhanh 6 đầu vào theo 4 Ca Cốt Lõi
Với bài toán nhập số cá thể `Duplio` cần ấp có miền hợp lệ **`[1..6]`** trên hệ thống `int` 32-bit, hãy xếp mỗi đầu vào sau vào đúng nhóm (**Ca 1: Hợp lệ**, **Ca 2: Ngoài miền**, **Ca 3: Sai định dạng / Tràn kiểu**, **Ca 4: EOF**):
1. `6` + `Enter`
2. `0` + `Enter`
3. `-2` + `Enter`
4. `duplio` + `Enter`
5. `5000000000` *(5 tỷ)* + `Enter`
6. Nhấn `Ctrl+Z` + `Enter` ngay khi được hỏi

---

### Bài G. Nhiệm vụ Thực hành Đổi luật Sản phẩm (Hands-on trên Visual Studio)
Lấy mã nguồn **Bản Lab 2 (`Mycelium Theiti Infusion Console v0.1` ở Mục 21B)** mở trên Visual Studio và nâng cấp theo luật thiết kế mới của *Prototype of Devourer*:
1. **Luật Lô Tối Thiểu & Chi Phí Rò Rỉ Năng Lượng:** Vì `MyceliumNode` đang ở ngoài vùng tối lạnh giá, mỗi lần kích hoạt nạp `Theiti` bắt buộc nạp **tối thiểu `2` mảnh** (`kMinInfusion = 2`) và **chỉ nhận số chẵn** (`2, 4, 6, ...` — gợi ý dùng phép chia lấy dư `requestedShards % 2 == 0` từ Bài 006!).
2. Nếu người chơi nhập một số nằm trong `[2..storedTheiti]` nhưng là **số lẻ** (ví dụ `5`), hãy báo thông điệp riêng: `"Rejected [Odd Batch]: Hach re chi hap thu cap tinh the Theiti chan (2, 4, 6...)"` và bảo toàn nguyên vẹn `storedTheiti` cũng như `myceliumRadius`.
3. Chạy kiểm thử đủ 5 lần với các đầu vào: `4`, `5`, `1`, `abc`, và `Ctrl+Z` + `Enter`.

---

### Bài H. Câu hỏi Tư duy Sâu: Bẫy nối chuỗi `EOF` không có `'\n'` cuối file
Giả sử một file kiểm thử tự động chỉ chứa đúng 1 byte là chữ số `'5'` (không hề có ký tự xuống dòng `'\n'` ở cuối file).
Khi chạy `if (std::cin >> requestedShards)` trong Bản Lab 2:
1. Ở lệnh `std::cin >> requestedShards`, `requestedShards` có nhận được giá trị `5` không? Lúc vừa đọc xong số `5` đó, cờ `eofbit` bằng mấy và cờ `failbit` bằng mấy?
2. Bước 1 có thực hiện cộng bán kính `MyceliumNode` thành công không? Và chuyện gì tiếp tục xảy ra ở Bước 2 (`std::getline(std::cin, duplioNote)`)?

---

<details>
<summary>🔑 Mở Gợi ý & Đáp án đối chiếu toàn bộ Bài A → Bài H (Chỉ mở sau khi anh đã tự suy luận!)</summary>

#### Đáp án Bài A
1. `"   8\n"`: `ok = true`, `fail() = false`, `eof() = false`, `shards = 8`, bộ đệm còn `['\n']`.
2. `"-3\n"`: `ok = true`, `fail() = false`, `eof() = false`, `shards = -3`, bộ đệm còn `['\n']`.
3. `"theiti\n"`: `ok = false`, `fail() = true`, `eof() = false`, `shards = 0` *(bị ghi đè từ `12` về `0`!)*, bộ đệm còn nguyên `"theiti\n"`.
4. `"9abc\n"`: `ok = true` *(trích xuất một phần thành công!)*, `fail() = false`, `eof() = false`, `shards = 9`, bộ đệm còn `"abc\n"`.

#### Đáp án Bài B
1. **Không dừng lại!** Ở dòng `std::cin >> nodeId;`, gặp chữ `'r'` của `"root 7\n"` không phải chữ số nên `std::cin` bật `failbit = 1` (khóa cứng luồng) và gán `nodeId = 0`. Sang dòng `std::cin >> theitiAmount;`, vì luồng đang bị khóa (`failbit == 1`), lệnh đọc thứ hai bị bỏ qua ngay tức khắc mà không chạm tới bàn phím và cũng không đụng tới biến `theitiAmount`!
2. In ra: **`Node: 0 | Theiti: 10`** (`nodeId` bị ghi về `0` ở lần thất bại đầu; `theitiAmount` giữ nguyên `10` vì lần đọc thứ hai bị hủy ngay từ cửa do luồng đã khóa!).

#### Đáp án Bài C
1. **Không dừng chờ người chơi!**
2. Dòng kết quả in ra: **`Note: [bad_input]`**!
   - *Giải thích từng bước:* Khi `std::cin >> count` gặp `"bad_input\n"`, nó bật `failbit = 1` và để nguyên `"bad_input\n"` trong ống. Dòng `std::cin.ignore(...)` chạy ngay lúc `failbit` đang bằng `1` nên **từ chối làm việc (không xóa chữ nào)**. Sau đó `std::cin.clear()` lại mở khóa đường ống! Thế là câu lệnh `std::getline(std::cin, note)` phía dưới nhìn vào đường ống vừa mở khóa, hốt trọn chuỗi `"bad_input"` còn nằm sẵn trong đó mà không cần hỏi người chơi!

#### Đáp án Bài D
- **Đoạn 1 (Thiếu `ignore`):** `level = 3`, `name = ""` (`name.size() == 0`) — dòng `"Dark Mycelium 03"` vẫn bị bỏ lại trong bộ đệm chưa ai đọc!
- **Đoạn 2 (Có `ignore`):** `level = 3`, `name = "Dark Mycelium 03"` (`name.size() == 16`) — hoạt động chuẩn xác 100%.

#### Đáp án Bài E (AI Code Review)
1. **Lỗi `if (transfer == 0)`:** (a) Nếu người chơi thực sự gõ số `0`, chương trình vu oan người chơi "nhập chữ sai định dạng"; (b) Nếu người chơi gõ số tràn kiểu `int` như `999999999999999`, `transfer` bằng `2147483647` (`!= 0`) nên **lọt thẳng sang nhánh `else`** dù `failbit` đã bật!
2. **Lỗi `ignore(10, '\n')` & thiếu `EOF`:** Gõ sai quá 10 ký tự vẫn còn rác trong ống; đóng luồng `EOF` không được thoát an toàn.
3. **Lỗi kép ở nhánh `else`:** (a) Không chặn số âm `transfer < 1` nên nhập `-100` làm `currentBiomass` tăng vọt từ `30` lên `130`! (b) Trừ `currentBiomass -= transfer;` **trước** rồi mới so `if (transfer > currentBiomass)`! Ví dụ kho có `30`, người chơi nhập `20` (hoàn toàn hợp lệ!): sau khi trừ, `currentBiomass` còn `10`, rồi máy đem `20 > 10` thấy đúng → báo lỗi oan `"Vuot qua kho du tru!"` trong khi đã trừ mất `20` của người ta rồi!
4. **Bản sửa chuẩn C++20:**
   ```cpp
   int currentBiomass{30};
   int transfer{};

   std::cout << "Nhap sinh khoi can chuyen [1.." << currentBiomass << "]: ";
   if (!(std::cin >> transfer)) {
       if (std::cin.eof()) {
           std::cout << "Mat luong dau vao (EOF).\n";
       } else {
           std::cin.clear();
           std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
           std::cout << "Loi: Du lieu khong phai so nguyen hop le!\n";
       }
   } else {
       std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
       if (transfer < 1 || transfer > currentBiomass) {
           std::cout << "Loi ngoai mien: Chi duoc chuyen trong [1.."
                     << currentBiomass << "].\n";
       } else {
           currentBiomass -= transfer;
           std::cout << "Chuyen thanh cong! Sinh khoi con: " << currentBiomass << '\n';
       }
   }
   ```

#### Đáp án Bài F
1. `6` → **Ca 1 (Hợp lệ trong miền)**
2. `0` → **Ca 2 (Ngoài miền Gameplay — thấp hơn 1)**
3. `-2` → **Ca 2 (Ngoài miền Gameplay — số âm)**
4. `duplio` → **Ca 3 (Sai định dạng — chữ cái)**
5. `5000000000` → **Ca 3 (Lỗi trích xuất do tràn trần `int` 32-bit `2,147,483,647` -> bật `failbit`)**
6. `Ctrl+Z` + `Enter` → **Ca 4 (EOF — Hết đầu vào)**

#### Đáp án Bài G (Khung nhánh kiểm tra bổ sung)
```cpp
const int kMinInfusion{2};
// ... sau khi đọc thành công và DiscardRemainingLine():
if (!IsValidTheitiBatch(requestedShards, kMinInfusion, storedTheiti)) {
    std::cout << "-> [Ca 2 - Ngoai mien] So luong " << requestedShards
              << " nam ngoai pham vi [" << kMinInfusion << ".." << storedTheiti << "].\n";
} else if (requestedShards % 2 != 0) {
    std::cout << "-> [Tu choi - Lo le] Hach re chi hap thu cap tinh the Theiti chan (2, 4, 6...).\n";
} else {
    storedTheiti -= requestedShards;
    myceliumRadius = CalculateExpandedRadius(myceliumRadius, requestedShards);
    // ...
}
```

#### Đáp án Bài H
1. **Có!** `requestedShards` nhận giá trị `5` hoàn toàn bình thường. Ngay lúc đó, `eofbit` bằng **`1`** (vì máy đã nhìn chạm đáy file khi tìm chữ số tiếp theo), nhưng `failbit` bằng **`0`** (vì đã trích xuất thành công số `5`!). Do `operator bool()` kiểm tra `!fail()`, điều kiện `!(std::cin >> requestedShards)` là `false` → đi vào nhánh thành công!
2. Bước 1 **vẫn trừ kho `Theiti` và mở rộng bán kính `MyceliumNode` lên `22m` thành công!** Sau đó sang Bước 2, vì luồng đã chạm `EOF` không còn byte nào cho ghi chú, `std::getline(std::cin, duplioNote)` trả về `false` và in gọn gàng `"-> [EOF o buoc 2] Khong nhan duoc ghi chu Duplio."`, giữ nguyên kết quả giao dịch Bước 1.
</details>

---

## PHẦN VII. TỔNG KẾT 6 NGUYÊN LÝ CỐT LÕI & CHECKLIST HOÀN THÀNH BÀI 013

### Sáu nguyên lý cốt lõi cần khắc sâu
1. **`std::cin >> x` bỏ qua khoảng trắng dẫn đầu, đọc chữ số cho tới byte không khớp đầu tiên và ĐỂ NGUYÊN phần đuôi (kể cả `'\n'`) lại trong bộ đệm** — khác hẳn `std::getline` vốn tiêu thụ luôn `'\n'`.
2. **Không bao giờ đoán lỗi nhập qua giá trị biến đích (`if (x == 0)`):** bắt buộc kiểm tra trạng thái luồng qua `if (!(std::cin >> x))` (tương đương `std::cin.fail()`), và không đưa trực tiếp biến tài nguyên/máu gốc của game vào `std::cin >>`.
3. **Phân biệt chính xác 4 Ca Nhập:** *(1) Hợp lệ trong miền*, *(2) Đúng định dạng số nhưng ngoài miền Gameplay*, *(3) Sai định dạng chữ hoặc tràn kiểu `int` (`failbit` bật, chưa `eof`)*, và *(4) Cạn luồng đầu vào (`std::cin.eof()`)*.
4. **Khi `failbit` bật, đường ống `std::cin` bị đóng băng và chữ lỗi vẫn kẹt nguyên ở đầu ống:** muốn cứu luồng bắt buộc tuân thủ đúng thứ tự **`std::cin.clear()` TRƯỚC → `std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n')` SAU**.
5. **Giải pháp dứt điểm khi nối `std::cin >>` sang `std::getline`:** luôn gọi `std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n')` ngay sau khi đọc số thành công để quét sạch dấu `'\n'` còn sót.
6. **Nguyên tắc Giao dịch Nguyên tử (*All-or-Nothing*):** chỉ trừ/cộng tài nguyên ở Tầng 3 sau khi dữ liệu đã vượt qua cả Tầng 1 (Stream) lẫn Tầng 2 (Miền Gameplay).

### Checklist tự rà soát trước khi bước sang Bài 014 (`Vòng lặp while và kết thúc an toàn`)
- [ ] Giải thích được 3 pha hoạt động của `std::cin >> x` và vì sao bấm `Enter` trống không làm `std::cin >> x` kết thúc.
- [ ] Phân biệt được ý nghĩa của `goodbit`, `eofbit`, `failbit`, `badbit` và cách tách `EOF` khỏi `Format Error`.
- [ ] Giải thích được vì sao đảo thứ tự `ignore()` lên trước `clear()` làm hỏng hoàn toàn bước khôi phục luồng.
- [ ] Truy vết được các ca biên `"12abc"`, `"12.5"`, số âm `-5`, và số tràn kiểu `int` `999999999999999`.
- [ ] Hoàn thành tự truy vết và đối chiếu các bài tập ở Phần VI.
