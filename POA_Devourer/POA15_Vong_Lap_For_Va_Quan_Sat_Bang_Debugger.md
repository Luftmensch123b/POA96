# PATH OF AWAKENING — BÀI 015: VÒNG LẶP `for` VÀ QUAN SÁT BẰNG DEBUGGER
**`for (init; cond; step)` · Chuẩn nửa mở `[0, N)` · Lỗi lệch một đơn vị (*Off-by-One*) · Visual Studio Debugger (`Breakpoint`, `Step Over`, `Step Into`, `Watch`) (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Phần 02 — Hàm và dòng điều khiển (*Nền dùng được*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:** Bài 006 (toán tử số học, `%`, `++i` / `i++`, `static_cast`), Bài 007 & 009 (`<`, `<=`, `&&`, `||`), Bài 010–011 (hàm, `scope`, `lifetime`, *shadowing*), Bài 012–013 (kiểu không dấu `size_t`, nhập số an toàn), Bài 014 (`while`, `break`, `continue`, bất biến vòng lặp).
- **Đích cần đạt của Bài 015:**
  1. Nắm trọn cơ chế 4 pha của vòng lặp đếm `for (init; cond; step)`, phạm vi sống của biến đếm, và lý do `continue` trong `for` an toàn hơn trong `while`.
  2. Hiểu sâu quy ước khoảng nửa mở **`[0, N)` (`0`-based)** so với **`[1, N]` (`1`-based)**, từ đó nhận diện và triệt tiêu căn bệnh **Lệch một đơn vị (*Off-by-One Error — OBOE*)** cũng như bẫy đếm ngược kiểu không dấu.
  3. Làm chủ bộ công cụ **Debugger trên Visual Studio** (`F9` Breakpoint, `F5` Start/Continue, `F10` Step Over, `F11` Step Into, cửa sổ `Locals` / `Watch`) để nhìn xuyên qua trạng thái biến lúc chạy thật.
  4. Áp dụng quy trình **Săn lỗi bằng quan sát thực nghiệm** (thay vì đoán mò / sửa mù) để chẩn đoán và phẫu thuật sạch một chu kỳ mô phỏng 3 nhịp khai thác `Theiti`.

> [!TIP]
> **Nhịp tự học gợi ý (Chia 6 Chặng × 15–25 phút):**
> Bài 015 trang bị cho anh một trong những kỹ năng phân hóa rõ nhất giữa người "chép code chạy hên xui" và người kỹ sư thực thụ: **dùng Debugger chụp cắt lớp từng nhịp vòng lặp**. Anh đọc theo từng chặng và thử mở Visual Studio bấm đúng vài phím `F9`, `F5`, `F10` ở Chặng 5 — cảm giác làm chủ luồng chạy sẽ cực kỳ đã!

---

## Bản đồ 6 Chặng Tự Học — Bài 015

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :--- | :--- |
| **Chặng 1** | **Phần I** | Giải phẫu 4 pha của `for`, `Scope` biến đếm, ưu thế `continue` so với `while` & chuẩn `[0, N)` vs `[1, N]` | `01 – 05` | ~20 phút |
| **Chặng 2** | **Phần II** | Bệnh Lệch một đơn vị (*Off-by-One*), công thức đếm nhịp, bẫy đếm ngược `size_t` & 3 bẫy phá biến đếm | `06 – 10` | ~20 phút |
| **Chặng 3** | **Phần III** | Làm chủ Visual Studio Debugger: `Breakpoint`, `Step Over` vs `Step Into`, bảng `Watch` & Quy trình 5 bước săn bug | `11 – 15` | ~20 phút |
| **Chặng 4** | **Phần IV** | 4 mẫu mô phỏng `for` thực chiến trong *Prototype of Devourer* (Chu kỳ đèn pha, Đếm ngưỡng, Lưới Radar 2D) | `16 – 19` | ~20 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** Phẫu thuật ca bệnh *Mô phỏng 3 nhịp khai thác `Theiti`* (Bản Buggy + Nhật ký Watch + Bản Clean) | `20 – 23` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Hệ thống 8 bài tập truy vết `for`, điền bảng Watch Debugger, AI Code Review, Đổi luật (có đáp án ẩn) & Checklist | `Bài A – H` | ~30 phút |

---

# CHẶNG 1 — PHẦN I. GIẢI PHẪU VÒNG LẶP `for (init; cond; step)`

### 01. Đã có `while` (Bài 014) rồi, vì sao C++ cần thêm `for`?

Ở Bài 014, anh đã biết mọi vòng lặp an toàn đều cần đủ **3 trụ cột**: *(1) Khởi tạo biến điều khiển*, *(2) Điều kiện tiếp tục*, và *(3) Bước tiến cập nhật biến điều khiển*.

Khi viết bằng `while`, 3 trụ cột này nằm **tản mát ở 3 nơi khác nhau** (khởi tạo ở trước `while`, điều kiện ở đỉnh `while`, cập nhật ở tít dưới đáy thân `{}`). Với bài toán chưa biết trước bao giờ kết thúc (như chờ người chơi bấm nút rút về `MyceliumNode`), `while` là lựa chọn tự nhiên nhất.

Nhưng với bài toán **lặp theo số lần xác định (*Counted Loop*)** — chẳng hạn kích hoạt một chu kỳ **đúng `3` nhịp xung cộng hưởng thu hoạch `Theiti`**, hoặc mô phỏng **`5` đợt quét đèn pha liên tiếp của `Invader`** — việc để 3 trụ cột nằm xa nhau rất dễ dẫn đến quên dòng `++i` ở cuối hoặc vướng bẫy `continue` làm treo máy.

Vòng lặp **`for`** ra đời để **gom cả 3 trụ cột điều khiển lên đúng một dòng tiêu đề duy nhất**, giải phóng toàn bộ phần thân `{ ... }` chỉ để tập trung 100% vào logic Gameplay:

```cpp
// Cả 3 trụ cột nằm gọn trong ngoặc tròn trên 1 dòng:
//    [1. Khởi tạo] ; [2. Điều kiện] ; [3. Bước tiến]
for (int i{0};        i < 3;           ++i) {
    std::cout << "Xung khai thac Theiti nhip thu " << (i + 1) << '\n';
}
```
*(Ghi chú lộ trình: C++ còn có một dạng `for` thứ hai gọi là **range-based `for`** dùng để duyệt danh sách `for (auto item : list)` — anh sẽ học chuyên sâu dạng đó ở **Bài 018** sau khi học `std::vector` ở Bài 017).*

---

### 02. Giải phẫu 4 pha thực thi chính xác của `for` & Phạm vi sống (`Scope`) của biến đếm

Hãy quan sát thật kỹ sơ đồ thứ tự thực thi của `for (init; cond; step) { body; }`:

```mermaid
flowchart TD
    P1["Pha 1: init (vd: int i{0})<br/>Chạy ĐÚNG 1 LẦN DUY NHẤT khi bắt đầu"] --> P2{"Pha 2: Kiểm tra cond<br/>(vd: i < 3)"}
    P2 -->|"false"| EXIT["Thoát vòng for<br/>Biến i BỊ HỦY ngay tại đây!"]
    P2 -->|"true"| P3["Pha 3: Chạy thân vòng lặp { body }"]
    P3 -->|"Chạm cuối thân } HOẶC gặp continue;"| P4["Pha 4: Chạy step (vd: ++i)"]
    P4 --> P2
```

**Ba sự thật kỹ thuật phải nắm thật chắc (tránh 2 ngộ nhận kinh điển):**
1. **Pha 1 (`int i{0}`) chỉ chạy ĐÚNG 1 LẦN trước nhịp đầu tiên**, tuyệt đối không chạy lại ở các nhịp sau.
2. **Pha 4 (`++i`) chạy SAU KHI thân `{}` đã thực hiện xong, chứ KHÔNG chạy trước nhịp đầu tiên!**
   - Ở nhịp đầu tiên: Pha 1 tạo `i = 0` → Pha 2 kiểm tra `0 < 3` (`true`) → vào thẳng Pha 3 chạy thân với **`i = 0`** → hết thân mới sang Pha 4 tăng `++i` lên `1`!
3. **`Scope` của biến `i` gói kín trong vòng `for` (Nối Bài 011):**
   Biến `i` khai báo trong `for (int i{0}; ...)` chỉ tồn tại từ đầu câu `for` cho tới dấu `}` kết thúc vòng `for` đó. Ra khỏi dấu `}` là `i` bị hủy sạch — nhờ vậy hai vòng `for` nối tiếp nhau trong cùng một hàm cùng dùng tên `for (int i{0}; ...)` hoàn toàn độc lập, không bao giờ đụng độ hay rò rỉ giá trị cũ sang nhau!

---

### 03. Ưu thế sống còn của `continue` trong `for` so với `while`

Hãy nhớ lại "cái bẫy treo máy" ở Bài 014: trong `while`, nếu gặp `continue;` trước dòng `++step`, chương trình nhảy vọt lên đỉnh kiểm tra điều kiện mà bỏ quên `++step`, gây vòng lặp vô hạn.

Trong vòng lặp `for`, **`continue;` nhảy thẳng tới Pha 4 (`step`, tức `++i`) trước rồi mới sang Pha 2 kiểm tra điều kiện**!

```cpp
for (int i{0}; i < 4; ++i) {
    if (i == 1) {
        continue; // Nhảy thẳng tới ++i (i tăng từ 1 lên 2), KHÔNG BAO GIỜ BỊ KẸT Ở 1!
    }
    std::cout << "Active pulse index: " << i << '\n';
}
// In ra gọn gàng: 0, 2, 3 rồi kết thúc an toàn!
```
*(Còn với `break;`, hành vi trong `for` giống hệt trong `while`: cắt đứt vòng lặp ngay tức khắc, không chạy `++i` và thoát thẳng ra sau dấu `}` đóng của `for`).*

---

### 04. Tiền tố `++i` vs Hậu tố `i++` và các Bước nhảy tùy biến (`+=`, `--`)

1. **Vì sao trong C++ hiện đại ta luôn viết `++i` ở tiêu đề `for` thay vì `i++`?**
   - Ở Pha 4 của `for`, biểu thức `++i` hay `i++` đứng độc lập một mình nên với kiểu số nguyên `int`, cả hai cho kết quả sau cùng **giống hệt nhau** (`i` tăng thêm `1`).
   - Tuy nhiên, thói quen viết tiền tố `++i` (*pre-increment*: tăng trực tiếp rồi dùng luôn, không phải tạo bản sao giá trị cũ trước khi tăng như `i++`) là chuẩn mực vàng trong C++, vì sang các bài STL sau này khi lặp trên *Iterator* phức tạp, `++it` tránh được việc tạo đối tượng tạm dư thừa!
2. **Bước nhảy không bắt buộc luôn là `+1`:**
   - **Nhảy bậc chẵn (`i += 2`):** `for (int meter{0}; meter < 10; meter += 2)` → `0, 2, 4, 6, 8`.
   - **Đếm ngược thời gian (`--sec`):** Đếm ngược 3 giây trước khi `MyceliumNode` phóng xung bào tử mù che mắt `Invader`:
     ```cpp
     for (int sec{3}; sec > 0; --sec) {
         std::cout << "Phong bao tu sau: " << sec << "s...\n";
     }
     // Truy vết: sec = 3 -> 2 -> 1 -> (sec = 0: 0 > 0 là false, dừng!). Đúng 3 nhịp!
     ```

---

### 05. Hai hệ quy chiếu đếm trong Lập trình Game: `0`-based `[0, N)` vs `1`-based `[1, N]`

Để chạy đúng `N = 3` nhịp, anh có 2 cách viết đều đúng về số lần lặp:

| Quy ước | Mẫu tiêu đề `for` | Dãy giá trị biến đếm | Khi nào nên dùng? |
| :--- | :--- | :--- | :--- |
| **Khoảng nửa mở `[0, N)` (`0`-based)** *(Chuẩn xương sống C++)* | `for (int i{0}; i < 3; ++i)` | `0`, `1`, `2` *(không chạm `3`)* | **Mặc định ưu tiên số 1 trong C++!** Khớp hoàn toàn với chỉ số `0..N-1` của `std::string` (Bài 012) và `std::vector` (Bài 017). Khi cần in số thứ tự cho mắt người chơi trên HUD, chỉ cần viết `(i + 1)`. |
| **Khoảng đóng `[1, N]` (`1`-based)** *(Đếm tự nhiên con người)* | `for (int pulse{1}; pulse <= 3; ++pulse)` | `1`, `2`, `3` *(có chạm `3`)* | Hợp lý khi vòng lặp **thuần túy mô phỏng nhịp thời gian / đợt quái (Wave 1..3)** và không hề dùng biến đếm để truy cập chỉ số mảng/chuỗi. |

> [!WARNING]
> **Nguồn gốc của hàng vạn bug trên đời:** Không phải do chọn `0`-based hay `1`-based, mà là **trộn râu ông nọ cắm cằm bà kia** — khởi tạo kiểu `0`-based (`int i{0}`) nhưng lại viết điều kiện dừng kiểu `1`-based (`i <= 3`), hoặc truyền biến `i` (`0, 1, 2`) vào một hàm đang chờ số thứ tự `1, 2, 3`!

#### ⏸️ Trạm tự kiểm Chặng 1 (30 giây)
1. Trong `for (int i{0}; i < 3; ++i)`, sau khi vòng lặp kết thúc hoàn toàn, ngay ở thời khắc điều kiện `i < 3` trả về `false` để thoát vòng lặp thì `i` đang mang giá trị mấy? Và ra phía dưới dấu `}` của `for` ta có in được `std::cout << i;` không?
2. Vòng lặp `for (int wave{4}; wave > 0; --wave)` chạy tất cả mấy lần và in ra dãy `wave` nào?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 1</summary>

1. Ngay khoảnh khắc thoát vòng lặp, `i` vừa được `++i` tăng từ `2` lên **`3`** (nên `3 < 3` mới thành `false`). Tuy nhiên, ra phía sau dấu `}` đóng của vòng `for` thì **KHÔNG in được `i`** (báo lỗi biên dịch *undeclared identifier*) vì `scope` của `i` chỉ sống bên trong vòng `for` đó!
2. Chạy đúng **`4` lần** với các giá trị `wave` lần lượt là: **`4`, `3`, `2`, `1`**.
</details>

---

# CHẶNG 2 — PHẦN II. BỆNH LỆCH MỘT ĐƠN VỊ (`OFF-BY-ONE`) & CÁC BẪY `for` HIỂM HÓC

### 06. Giải phẫu Bệnh "Lệch Một Đơn Vị" (*Off-by-One Error — OBOE*)

Trong kỹ thuật phần mềm có câu nói kinh điển: *"Trong khoa học máy tính chỉ có 2 việc khó nhất: đặt tên biến, xóa bộ nhớ đệm, và lỗi lệch một đơn vị!"* (câu nói đùa nêu 2 việc nhưng liệt kê 3 thứ — chính là minh họa cho lỗi lệch 1 đơn vị!).

Hãy đặt 4 biến thể viết vòng lặp với mục tiêu **"chạy đúng `3` nhịp khai thác `Theiti`"** lên bàn mổ:

| Mẫu tiêu đề vòng `for` | Các giá trị `i` chạy qua | Tổng số nhịp thực chạy | Chẩn đoán |
| :--- | :--- | :--- | :--- |
| `for (int i{0}; i < 3; ++i)` | `0`, `1`, `2` | **`3` nhịp** | ✅ **Chuẩn `0`-based `[0, 3)`** |
| `for (int i{0}; i <= 3; ++i)` | `0`, `1`, `2`, `3` | **`4` nhịp (Dư 1!)** | ❌ **Lỗi OBOE kinh điển nhất:** trộn gốc `0` với dấu `<=`! |
| `for (int i{1}; i < 3; ++i)` | `1`, `2` | **`2` nhịp (Thiếu 1!)** | ❌ **Lỗi OBOE ngược:** trộn gốc `1` với dấu `<`! |
| `for (int i{1}; i <= 3; ++i)` | `1`, `2`, `3` | **`3` nhịp** | ✅ **Chuẩn `1`-based `[1, 3]`** |

**Mẹo hình ảnh "Hàng rào và Cây cọc" (*Fencepost Problem*):**
Nếu một hành lang hang động nối 2 `MyceliumNode` dài `30m`, cứ mỗi `10m` cắm 1 trạm nấm phát sáng ở cả **hai đầu mút** (`0m, 10m, 20m, 30m`), thì có `3` đoạn đường (`30 / 10 = 3`) nhưng có tới **`3 + 1 = 4` cây cọc**!
- Khoảng đóng `[a, b]` (dùng `<=`) đếm số **cây cọc**: `b - a + 1` lần.
- Khoảng nửa mở `[a, b)` (dùng `<`) đếm số **đoạn nối**: **`b - a` lần**!

---

### 07. Công thức nhẩm nhanh 1 giây với Khoảng nửa mở `[start, end)`

Khi anh giữ kỷ luật viết vòng `for` theo khoảng nửa mở `for (int i{start}; i < end; ++i)` (với `start <= end`):
- Số lần lặp luôn bằng đúng **`end - start`** (không cần cộng trừ 1 rối não!).
  - `for (int i{0}; i < 5; ++i)` → `5 - 0 = 5` lần.
  - `for (int i{2}; i < 5; ++i)` → `5 - 2 = 3` lần (`2, 3, 4`).
  - `for (int i{0}; i < 0; ++i)` → `0 - 0 = 0` lần (nếu số nhịp cần chạy bằng `0`, vòng lặp tự bỏ qua an toàn tuyệt đối!).
- Đặc biệt: Hai vòng lặp nối tiếp `for (int i{0}; i < mid; ++i)` rồi `for (int i{mid}; i < total; ++i)` khớp khít vào nhau tại `mid` mà không bao giờ bị trùng phần tử `mid` hay bỏ sót phần tử nào!

---

### 08. Thảm họa Đếm Ngược với Kiểu Không Dấu (`std::size_t` / `unsigned`) — Nối Bài 012!

Ở Bài 012 Mục 11, anh đã biết `text.size()` trả về kiểu số nguyên **không dấu** `std::size_t` (`0 - 1` cuộn ngược thành `18,446,744,073,709,551,615`). Hãy xem chuyện gì xảy ra khi ai đó viết vòng `for` duyệt ngược chuỗi từ cuối về đầu bằng `std::size_t`:

```cpp
std::string signal{"HIDE"};

// ❌ THẢM HỌA SẬP CHƯƠNG TRÌNH (CRASH / INFINITE LOOP):
// for (std::size_t i{signal.size() - 1}; i >= 0; --i) {
//     std::cout << signal[i];
// }
```
**Giải phẫu 2 vết thương chí mạng trong đúng 1 dòng trên:**
1. Nếu `signal` rỗng `""`, ngay ở Pha 1 `signal.size() - 1` đã nổ thành `18,446,744,073,709,551,615`!
2. Dù `signal` không rỗng (`"HIDE"`, `i` bắt đầu từ `3`): nó in `i = 3, 2, 1, 0`. Sau khi in xong `i = 0`, Pha 4 chạy `--i` làm `0 - 1` cuộn vọt lên **`18,446,744,073,709,551,615`**! Rồi sang Pha 2 kiểm tra `i >= 0` — vì `i` là số KHÔNG DẤU nên **`i >= 0` MÃI MÃI ĐÚNG (`true`) với mọi giá trị**! Ngay nhịp tiếp theo, `signal[18446744073709551615]` đọc thẳng vào vùng nhớ cấm làm crash chương trình ngay tức khắc!

**Cách viết đếm ngược an toàn, sáng sủa ở giai đoạn nền tảng (dùng `static_cast<int>` từ Bài 006):**
```cpp
const int length{static_cast<int>(signal.size())};
for (int i{length - 1}; i >= 0; --i) {
    std::cout << signal[static_cast<std::size_t>(i)];
}
// Nếu signal rỗng: length = 0 -> i khởi tạo bằng -1 -> (-1 >= 0) là false -> chạy 0 lần, an toàn 100%!
```

---

### 09. Ba Bẫy Phá Hỏng Chu Kỳ Đếm của `for`

1. **Bẫy 1 — Lén sửa biến đếm `i` ở cả bên trong thân `{}`:**
   ```cpp
   for (int i{0}; i < 5; ++i) {
       // ...
       ++i; // ❌ Bị tăng 2 lần mỗi nhịp (1 lần trong thân, 1 lần ở Pha 4) -> nhảy cóc nhịp!
   }
   ```
   *Kỷ luật:* Một khi đã giao biến đếm `i` cho tiêu đề `for`, thân vòng lặp chỉ nên **đọc `i`**, tuyệt đối không tự ý gán hay `++i` thêm lần nữa!
2. **Bẫy 2 — *Shadowing* biến đếm trong vòng lặp lồng nhau:**
   Khi đặt một vòng `for` bên trong một vòng `for` khác, **bắt buộc đặt 2 tên biến đếm khác nhau có ý nghĩa** (như `row` và `col`, hoặc `wave` và `pulse`), tuyệt đối không viết `for (int i...) { for (int i...) }`!
3. **Bẫy 3 — Dấu chấm phẩy ma `;` ngay sau `for (...)`:**
   ```cpp
   int totalTheiti{0};
   for (int i{0}; i < 3; ++i); { // ❌ Dấu ; thừa ngay trước { !
       totalTheiti += 4;
   }
   ```
   Khác với `while` (bị treo vô hạn), ở đây vòng `for` âm thầm chạy câu lệnh rỗng `;` đủ 3 lần rồi kết thúc; sau đó khối `{ totalTheiti += 4; }` ở ngoài chạy **đúng 1 lần duy nhất** làm `totalTheiti` chỉ bằng `4` thay vì `12`! Không báo lỗi biên dịch (nếu không bật cảnh báo gắt), chạy không treo, nhưng kết quả sai ngầm!

---

### 10. Bảng Quyết Định Thiết Kế: Khi nào dùng `for`, khi nào dùng `while`?

| Đặc điểm bài toán trong *Prototype of Devourer* | Chọn cấu trúc nào? | Lý do kỹ thuật |
| :--- | :--- | :--- |
| Biết rõ số lần lặp `N` ngay trước khi bắt đầu vòng lặp (`3` nhịp xung, `N` đợt quét đèn pha, duyệt `0..length-1`). | **`for`** | Nhìn 1 dòng thấy trọn điểm đầu, điểm cuối, bước nhảy; không sợ `continue` làm kẹt biến đếm; biến `i` tự dọn sạch sau vòng lặp. |
| Chưa biết số lần lặp; lặp cho tới khi một sự kiện/trạng thái xảy ra (người chơi chọn rút lui, hết `EOF`, nén mảnh `Theiti` chừng nào còn đủ). | **`while`** | Diễn đạt trực diện điều kiện duy trì trạng thái mà không ép phải bịa ra một biến đếm giả tạo. |

#### ⏸️ Trạm tự kiểm Chặng 2 (30 giây)
1. Vòng lặp `for (int i{1}; i < 4; ++i)` chạy mấy lần và với những giá trị `i` nào?
2. Vì sao biểu thức điều kiện `i >= 0` đặt trên biến `std::size_t i` luôn là một cái bẫy vòng lặp vô tận?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 2</summary>

1. Theo công thức khoảng nửa mở `[1, 4)`: chạy `4 - 1 =` **`3` lần** với các giá trị `i` là **`1`, `2`, `3`**.
2. Vì `std::size_t` là kiểu số nguyên **không dấu** (mọi giá trị có thể của nó đều `>= 0`). Khi `i = 0` bị trừ `--i`, nó không xuống `-1` mà cuộn vòng lên số dương cực đại, nên `i >= 0` không bao giờ trở thành `false`!
</details>

---

# CHẶNG 3 — PHẦN III. LÀM CHỦ VISUAL STUDIO DEBUGGER — QUAN SÁT THAY VÌ SỬA MÒ

### 11. Tư duy Kỹ sư: "Đoán mò & Sửa mù (*Shotgun Debugging*)" vs "Quan sát bằng Debugger"

Khi thấy chương trình in ra kết quả cuối cùng bị lệch (ví dụ kỳ vọng nhặt được `11` mảnh `Theiti` mà máy lại in ra `14` hoặc `9`), phản xạ tự nhiên của người mới học là **"Sửa mò"**:
- Thử đổi `<` thành `<=` rồi bấm chạy xem có ra `11` không...
- Không được thì thử cộng `+ 1` vào biến truyền hàm rồi bấm chạy lại...
- Thậm chí copy nguyên cục ném cho AI bảo *"Sao sai rồi sửa đi"* mà bản thân không biết nó sai ở nhịp thứ mấy!

Cách sửa mò đó cực kỳ nguy hiểm trong làm game: có thể anh vô tình làm kết quả ca `N = 3` trùng khớp ngẫu nhiên (`9 + 2 = 11`), nhưng ca `N = 5` lại hỏng bét!

**Debugger (Trình gỡ lỗi)** biến máy tính từ một "hộp đen chạy vèo trong 0.001 giây" thành **một cuốn băng quay chậm từng khung hình** do chính tay anh bấm nút nhích từng dòng một, cho phép mắt anh nhìn trực tiếp vào từng ô nhớ RAM (`i`, `duplioHp`, `collectedTheiti`) ngay lúc nó đang biến đổi!

---

### 12. Bộ Tứ Vũ Khí Cốt Lõi của Visual Studio Debugger (Trên Windows của anh)

Anh chỉ cần nhớ đúng **4 thao tác / phím tắt** này là đủ xưng bá trong 90% ca debug C++:

| Thao tác & Phím tắt Visual Studio | Biểu tượng trực quan | Tác dụng chính xác đến từng mili-giây |
| :--- | :--- | :--- |
| **1. Đặt / Bỏ Breakpoint (`F9`)** *(hoặc click chuột vào lề trái sát số dòng)* | Chấm tròn màu đỏ 🔴 ở đầu dòng code | Đánh dấu "trạm phanh thời gian". **QUY TẮC VÀNG:** Khi chương trình dừng ở dòng có mũi tên vàng 🟡 đè lên chấm đỏ 🔴, **dòng lệnh đó CHƯA CHẠY (sắp sửa chạy)**! |
| **2. Start / Continue Debugging (`F5`)** *(Khác với `Ctrl + F5` là chạy thẳng không gắn Debugger!)* | Nút tam giác xanh lá ▶️ (*Local Windows Debugger*) | Khởi động chế độ gỡ lỗi và chạy một mạch cho tới khi chạm Breakpoint 🔴 đầu tiên. Khi đang dừng ở Breakpoint trong vòng `for`, bấm **`F5`** lần nữa sẽ chạy vèo hết nhịp hiện tại để **dừng lại đúng tại Breakpoint đó ở nhịp lặp kế tiếp**! |
| **3. Step Over (`F10`)** | Mũi tên vòng qua dấu chấm | Thực thi **trọn vẹn dòng hiện tại** rồi dừng ở dòng kế tiếp. Nếu dòng hiện tại có gọi hàm `CalculatePulseTheitiGain(...)`, `F10` chạy xong cả hàm đó luôn rồi đứng ở dòng sau (không chui vào ruột hàm). |
| **4. Step Into (`F11`)** *(và `Shift + F11` để Step Out thoát ra)* | Mũi tên cắm thẳng xuống dấu chấm | Nếu dòng hiện tại gọi hàm của anh viết, **`F11` chui thẳng vào dòng đầu tiên bên trong hàm đó** để anh soi tận mắt tham số truyền vào là số mấy và nó rẽ vào nhánh `if` nào! *(Lưu ý nhỏ: chỉ bấm `F11` ở dòng gọi hàm của mình, đừng bấm `F11` ở dòng `std::cout` kẻo chui vào hàng trăm dòng mã thư viện chuẩn `<iostream>` — nếu lỡ chui vào thì bấm **`Shift + F11` (Step Out)** là bật ngược ra code của mình ngay!).* |

*(Muốn thoát hẳn phiên gỡ lỗi bất cứ lúc nào: nhấn **`Shift + F5`**).*

---

### 13. Đọc Cửa Sổ `Locals` / `Autos` và Bảng Theo Dõi Riêng `Watch 1`

Ngay khi chương trình đang tạm dừng tại Breakpoint 🔴🟡 trong Visual Studio, ở nửa dưới màn hình sẽ tự động bật lên các bảng quan sát bộ nhớ:
- **`Locals`:** Liệt kê toàn bộ biến cục bộ đang sống trong phạm vi hàm hiện tại (`i`, `duplioHp`, `collectedTheiti`...). Biến nào **vừa mới đổi giá trị sau cú bấm `F10` vừa rồi sẽ tự động đổi chữ sang MÀU ĐỎ** để mắt anh bắt được ngay!
- **`Watch 1` *(Vũ khí lợi hại nhất)*:** Anh có thể tự gõ tên biến hoặc **cả một biểu thức điều kiện** vào cột *Name* của bảng `Watch 1`, ví dụ:
  - `i`
  - `i + 1`
  - `i < targetPulses`
  - `collectedTheiti`
  - `duplioHp`
  Visual Studio sẽ tính trực tiếp giá trị thật của tất cả các biểu thức đó sau mỗi cú nhích `F10`!
- **Rê chuột trực tiếp (*DataTips*):** Đưa con trỏ chuột lơ lửng lên bất kỳ tên biến nào trên màn hình code, một nhãn nhỏ sẽ hiện ngay giá trị hiện thời của nó trong RAM.

---

### 14. Quy trình 5 Bước Săn Lỗi Khoa Học (*Scientific Debugging Protocol*)

Đừng bao giờ mở Debugger lên rồi bấm `F10` vô định mà chưa biết mình đang tìm cái gì! Hãy làm đúng 5 bước gọn sắc này:

```mermaid
flowchart LR
    S1["1. Lập Bảng Kỳ Vọng<br/>(Nhẩm tay giá trị đúng<br/>cho nhịp 1, 2, 3)"] --> S2["2. Cắm Breakpoint (F9)<br/>tại dòng đầu thân for<br/>rồi nhấn F5"]
    S2 --> S3["3. Nhích F10 / F11<br/>Đọc bảng Watch sau mỗi nhịp"]
    S3 --> S4["4. Bắt Điểm Lệch Đầu Tiên<br/>(Thực tế != Kỳ vọng ở đâu?)"]
    S4 --> S5["5. Sửa đúng gốc rễ<br/>& Chạy kiểm chứng lại"]
```

1. **Bước 1 (Kỳ vọng — *Expected*):** Ghi nhanh ra giấy bảng giá trị đúng phải có sau từng nhịp (ví dụ Nhịp 1: `Theiti = 3, HP = 25`; Nhịp 2: `Theiti = 6, HP = 15`; Nhịp 3: `Theiti = 11, HP = 5`; sau Nhịp 3 phải dừng).
2. **Bước 2 (Đặt trạm — * Trap*):** Đặt Breakpoint `F9` ngay dòng đầu tiên bên trong vòng `for`, nhấn `F5`.
3. **Bước 3 (Quan sát — *Observe*):** Nhấn `F10` (hoặc `F11` nếu nghi hàm con tính sai) đi qua từng nhịp.
4. **Bước 4 (Khoanh vùng điểm lệch đầu tiên — *Pinpoint Divergence*):** Ngay khoảnh khắc con số trên bảng `Watch` khác với giấy nháp (ví dụ ở Nhịp 3 kỳ vọng `+5` mà thấy chỉ cộng `+3`, rồi lại thấy vòng lặp không dừng mà chạy thêm Nhịp 4!), anh đã bắt sống thủ phạm 100%!
5. **Bước 5 (Phẫu thuật & Hồi quy — *Fix & Verify*):** Sửa đúng nguyên nhân gốc và chạy kiểm tra lại cả ca chuẩn lẫn ca biên (`1` nhịp, `5` nhịp).

---

### 15. Mẹo Thực Chiến Khi Vòng Lặp Dài: Conditional Breakpoint

Giả sử sau này anh có một vòng lặp mô phỏng `600` khung hình (`for (int frame{0}; frame < 600; ++frame)`), và lỗi chỉ nổ ra ở đúng khung hình thứ `480`. Chẳng lẽ phải bấm `F5` 480 lần?
- Trên Visual Studio: **Click chuột phải vào chấm đỏ Breakpoint 🔴 → chọn *Conditions...*** → gõ biểu thức `frame == 480` → nhấn *Close*.
- Bấm `F5`: chương trình sẽ phóng vèo qua 479 khung hình đầu trong tích tắc và **phanh két lại chính xác tại khung hình `480`**!

#### ⏸️ Trạm tự kiểm Chặng 3 (30 giây)
1. Giả sử `int theiti{0};` và anh đặt Breakpoint 🔴 tại dòng `theiti += 5;`. Khi bấm `F5` và mũi tên vàng 🟡 vừa dừng ngay tại dòng `theiti += 5;`, bảng `Watch` lúc đó hiển thị `theiti` bằng `0` hay bằng `5`?
2. Đang dừng ở dòng `int gain{CalculatePulseGain(i)};`, muốn chui vào bên trong hàm `CalculatePulseGain` xem nó chạy nhánh `if` nào thì bấm `F10` hay `F11`?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 3</summary>

1. Hiển thị **`0`**! Vì mũi tên vàng dừng ở dòng nào nghĩa là **dòng đó sắp chạy chứ chưa chạy**. Chỉ sau khi anh nhấn `F10` một cái để bước qua dòng đó thì `theiti` trên bảng `Watch` mới đổi sang màu đỏ với giá trị `5`!
2. Bấm **`F11` (*Step Into*)** để chui vào ruột hàm (`F10` là *Step Over* — chạy qua luôn cả hàm).
</details>

---

# CHẶNG 4 — PHẦN IV. BỐN MẪU MÔ PHỎNG `for` THỰC CHIẾN TRONG *PROTOTYPE OF DEVOURER*

### 16. Mẫu 1 — Chu kỳ Đèn Pha Quét Định Kỳ của `Invader` (Kết hợp `for` và Toán tử `%` Bài 006)

Đồn gác của `Invader` quét đèn pha qua `6` nhịp liên tiếp. Bình thường mỗi nhịp rò rỉ bức xạ chỉ gây `2` sát thương lên vỏ bào tử của `Duplio`, nhưng **cứ mỗi nhịp thứ 3 (`3, 6, ...` — tức `humanTick % 3 == 0`)**, chùm đèn pha hội tụ công suất cao quét thẳng qua bụi rậm gây `9` sát thương!

```cpp
int SimulateSearchlightExposure(int initialHp, int totalTicks) {
    int currentHp{initialHp};

    for (int i{0}; i < totalTicks; ++i) {
        const int humanTick{i + 1}; // 1, 2, 3, 4, 5, 6
        int tickDamage{2};

        if (humanTick % 3 == 0) {
            tickDamage = 9; // Pha hội tụ đèn pha mỗi nhịp chia hết cho 3
        }

        currentHp -= tickDamage;
        if (currentHp <= 0) {
            currentHp = 0;
            break; // Duplio đã gục, ngắt mô phỏng sớm!
        }
    }
    return currentHp;
}
```

---

### 17. Mẫu 2 — Thu Thập & Thống Kê `N` Hạch Rễ `MyceliumNode` Liên Tiếp (Kết hợp `for` + `while` nhập an toàn)

Giả sử người chơi cần nhập mức sinh khối đo được của đúng `3` hạch rễ tiền tiêu để tính **Tổng sinh khối mạng lưới** và **Số hạch rễ khỏe mạnh (`>= 15` đơn vị)**.
Hãy xem cách kết hợp vòng **`for` bên ngoài** (đếm đúng `3` trạm rễ) với hàm **`ReadValidBiomass` bên trong** (dùng `while` Bài 014 để nếu nhập sai ở trạm số 2 thì hỏi lại đúng trạm số 2, không bị mất lượt trạm số 2!):

```cpp
int totalNetworkBiomass{0};
int healthyNodeCount{0};
const int kNodeCount{3};
const int kHealthyThreshold{15};

for (int i{0}; i < kNodeCount; ++i) {
    const int nodeNumber{i + 1};
    // Giả sử ReadValidBiomassOrEof() trả về -1 nếu gặp EOF, hoặc số >= 0 nếu hợp lệ:
    const int nodeBiomass{
        PromptValidIntOrEof("Nhap sinh khoi MyceliumNode #" + std::to_string(nodeNumber) + ": ", 0, 100)
    };
    if (nodeBiomass < 0) {
        break; // Chạm EOF -> thoát sạch
    }

    totalNetworkBiomass += nodeBiomass;
    if (nodeBiomass >= kHealthyThreshold) {
        ++healthyNodeCount;
    }
}
```
Đây là sự phối hợp cực đẹp giữa `for` (đếm số trạm cố định) và `while` (lặp chờ nhập hợp lệ ở từng trạm)!

---

### 18. Mẫu 3 — Xây Dựng Thanh Tiến Trình Sinh Học Trực Quan Trên HUD (`std::string` + `for`)

Dùng vòng lặp `for` kết hợp `+=` trên `std::string` (Bài 012) để vẽ thanh máu hoặc thanh tiến trình ấp `Duplio` ngay trên Console cực kỳ trực quan:

```cpp
std::string BuildBiomassBar(int current, int maximum) {
    const int kTotalCells{10};
    // Tính số ô đầy theo tỷ lệ (kẹp biên an toàn trong [0..10])
    int filledCells{(current * kTotalCells) / maximum};
    if (filledCells < 0) {
        filledCells = 0;
    } else if (filledCells > kTotalCells) {
        filledCells = kTotalCells;
    }

    std::string bar{"["};
    for (int i{0}; i < kTotalCells; ++i) {
        if (i < filledCells) {
            bar += '#'; // Ô đã nạp đầy sinh khối
        } else {
            bar += '.'; // Ô còn trống
        }
    }
    bar += "]";
    return bar; // Ví dụ current=7, maximum=10 -> "[#######...]"
}
```

---

### 19. Mẫu 4 — Mở rộng nhận biết: Vòng `for` lồng nhau 2 chiều in Lưới Radar Bóng Tối (`row` × `col`)

Khi đặt vòng `for` duyệt cột (`col`) bên trong vòng `for` duyệt hàng (`row`), ta quét được toàn bộ một mặt phẳng tọa độ 2D trên bản đồ chiến thuật của *Prototype of Devourer* (ví dụ lưới `3` hàng × `5` cột, nơi `(1, 1)` là `MyceliumNode` `[M]`, `(1, 2)` là `Duplio` `[D]`, và `(0, 4)` là tháp đèn pha `Invader` `[I]`):

```cpp
const int kRows{3};
const int kCols{5};

for (int row{0}; row < kRows; ++row) {
    for (int col{0}; col < kCols; ++col) {
        if (row == 1 && col == 1) {
            std::cout << "[M]";
        } else if (row == 1 && col == 2) {
            std::cout << "[D]";
        } else if (row == 0 && col == 4) {
            std::cout << "[I]";
        } else {
            std::cout << " . ";
        }
    }
    std::cout << '\n'; // Hết 1 hàng ngang (5 cột) mới xuống dòng!
}
```
- Tổng số ô được quét chính xác bằng `kRows * kCols` (`3 * 5 = 15` ô). Chú ý hai biến đếm đặt tên rõ nghĩa `row` và `col`, không bao giờ nhầm lẫn!

#### ⏸️ Trạm tự kiểm Chặng 4 (30 giây)
1. Trong hàm `BuildBiomassBar(7, 10)` ở Mẫu 3 (`filledCells = 7`), vòng `for (int i{0}; i < 10; ++i)` nối bao nhiêu dấu `'#'` và bao nhiêu dấu `'.'`?
2. Trong Mẫu 4 (lưới 2D), nếu vô tình đặt `std::cout << '\n';` ở **bên trong** vòng `for` của `col` thay vì ở ngoài sau vòng `col`, hình dạng bản đồ in ra sẽ bị biến thành gì?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 4</summary>

1. Với `i` từ `0` đến `6` (`i < 7`, tổng `7 - 0 = 7` lần) nối **`7` dấu `'#'`**; với `i` từ `7` đến `9` (`10 - 7 = 3` lần) nối **`3` dấu `'.'`** → kết quả `"[#######...]"`.
2. Mỗi một ô in ra xong đều bị xuống dòng ngay lập tức → bản đồ `3x5` bị kéo dãn thành **1 cột dọc dài 15 dòng**!
</details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB: CA PHẪU THUẬT SĂN BUG 3 NHỊP KHAI THÁC `THEITI` BẰNG DEBUGGER

> [!NOTE]
> Đúng theo tinh thần thực hành của Bài 015 trong lộ trình `POA96` (*"Mô phỏng ba nhịp khai thác. AI tạo một lỗi đếm nhỏ; anh theo biến và sửa bằng quan sát thay vì sửa mò"*), Phần Lab này gồm **2 phiên bản đối chiếu thực tế** (đều đã biên dịch kiểm chứng chuẩn C++20):
> - **Mục 20A:** Bản code do AI viết vội có cài lỗi đếm tinh vi + **Bảng nhật ký soi Debugger từng nhịp** vạch trần chính xác hai mắt xích gây sai.
> - **Mục 20B:** Bản hoàn chỉnh chuẩn kiến trúc sau khi phẫu thuật sạch.

### 20A. Bản Ca Bệnh Để Thực Tập Debugger — `Buggy 3-Pulse Simulator`

**Bài toán thiết kế đặt ra:**
- `Duplio` bắt đầu với `duplioHp = 35`, `collectedTheiti = 0`.
- Mô phỏng **đúng `3` nhịp xung khai thác** (Nhịp 1, Nhịp 2, Nhịp 3).
- Mỗi nhịp bình thường thu được **`+3` mảnh `Theiti`** và chịu **`-10 HP`** hao mòn ngoài vùng rễ.
- Đặc biệt: Ở **nhịp thứ 3 (nhịp cuối cùng)**, mạch tinh thể đạt cộng hưởng nên thu được **`+5` mảnh `Theiti`** (thay vì `+3`).
- **Bảng Kỳ Vọng (*Expected*) tính tay chuẩn xác trước khi chạy:**
  - Sau Nhịp 1: `collectedTheiti = 3`, `duplioHp = 25`
  - Sau Nhịp 2: `collectedTheiti = 6`, `duplioHp = 15`
  - Sau Nhịp 3: `collectedTheiti = 11` (`6 + 5`), `duplioHp = 5` → **DỪNG! Kết quả chuẩn: `Theiti = 11, HP = 5`**.

Thế nhưng đoạn code buggy dưới đây khi chạy lại xuất ra **`Ket qua cuoi: Theiti=14, Duplio HP=-5`**!

```cpp
#include <iostream>

int HarvestPulseGainBuggy(int pulseIndex) {
    if (pulseIndex == 3) {
        return 5;
    }
    return 3;
}

int main() {
    const int kTargetPulses{3};
    const int kHpDrainPerPulse{10};

    int duplioHp{35};
    int collectedTheiti{0};

    std::cout << "=== [BUGGY VERSION] MO PHONG 3 NHIP KHAI THAC THEITI ===\n";

    for (int i{0}; i <= kTargetPulses; ++i) { // <-- Đặt Breakpoint F9 ngay dòng kế dưới!
        collectedTheiti += HarvestPulseGainBuggy(i);
        duplioHp -= kHpDrainPerPulse;

        std::cout << "Step i=" << i
                  << " | Theiti=" << collectedTheiti
                  << " | HP=" << duplioHp << '\n';
    }

    std::cout << "Ket qua cuoi: Theiti=" << collectedTheiti
              << ", Duplio HP=" << duplioHp << '\n';
    return 0;
}
```

#### Nhật ký Quan sát Bảng `Watch` Khi Nhích Debugger (`F9` → `F5` → `F10` / `F11`)

| Lần lặp thực tế | Giá trị `i` trên `Watch` | Bấm `F11` vào `HarvestPulseGainBuggy(i)` trả về | `collectedTheiti` (Thực tế vs Kỳ vọng) | `duplioHp` (Thực tế vs Kỳ vọng) | Phát hiện qua ống kính Debugger 🔍 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Lần 1** | `i = 0` | `0 == 3` (`false`) → `3` | `3` *(Khớp `3`)* | `25` *(Khớp `25`)* | Nhịp 1 có vẻ đúng. |
| **Lần 2** | `i = 1` | `1 == 3` (`false`) → `3` | `6` *(Khớp `6`)* | `15` *(Khớp `15`)* | Nhịp 2 vẫn khớp. |
| **Lần 3** | **`i = 2`** | **`2 == 3` (`false`!) → trả về `3`!** | **`9` (LỆCH! Kỳ vọng `11`!)** | `5` *(Khớp `5`)* | 🚨 **ĐIỂM LỆCH #1:** Đây đã là lần lặp thứ 3, nhưng vì `i` đếm từ `0` nên `i = 2`, làm điều kiện `pulseIndex == 3` bị trượt! |
| **Lần 4 (Lố!)** | **`i = 3`** | `3 == 3` (`true`) → `5` | **`14` (Chạy dư nhịp thứ 4!)** | **`-5` (Máu âm!)** | 🚨 **ĐIỂM LỆCH #2 & #3:** Do điều kiện `i <= 3`, vòng lặp chạy dư lần thứ 4 và làm máu tụt xuống số âm `-5`! |

> [!IMPORTANT]
> **Bài học đắt giá chống "Sửa mò":**
> Nếu một người không dùng Debugger mà chỉ nhìn thoáng thấy "chạy dư 4 dòng" rồi sửa mò `i <= kTargetPulses` thành `i < kTargetPulses`, chương trình sẽ chỉ chạy 3 dòng nhưng ra kết quả **`Theiti = 9` (vẫn SAI!)** vì `i` chỉ chạy `0, 1, 2` không bao giờ chạm `3`!
> Nhờ quan sát bảng `Watch`, ta thấy trọn **cặp lỗi liên hoàn**:
> 1. Tiêu đề vòng lặp phải là khoảng nửa mở `0`-based: `for (int i{0}; i < targetPulses; ++i)`.
> 2. Ngay đầu thân vòng lặp, quy đổi tường minh sang số thứ tự nhịp của con người `const int humanPulseNumber{i + 1};` (`1..targetPulses`) trước khi truyền vào hàm tính thưởng (và thêm kẹp đáy `HP >= 0` + `break` khi hết máu)!

---

### 20B. Bản Lab Chuẩn Đã Phẫu Thuật Sạch — `Three-Pulse Theiti Extraction Simulator v0.1`

```cpp
#include <iostream>
#include <limits>
#include <string>

void DiscardRemainingLine() {
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
}

// Tính lượng mảnh Theiti thu được ở nhịp thứ pulseNumber (1-based: 1, 2, ..., totalPulses)
int CalculatePulseTheitiGain(int pulseNumber, int totalPulses) {
    const int kNormalGain{3};
    const int kResonanceFinalGain{5};

    if (pulseNumber == totalPulses) {
        return kResonanceFinalGain;
    }
    return kNormalGain;
}

int ApplyClampedDamage(int currentHp, int damage) {
    int nextHp{currentHp - damage};
    if (nextHp < 0) {
        nextHp = 0;
    }
    return nextHp;
}

int main() {
    const int kMinPulses{1};
    const int kMaxPulses{5};
    const int kHpDrainPerPulse{10};

    int duplioHp{35};
    int collectedTheiti{0};
    int completedPulses{0};

    std::cout << "=== THREE-PULSE THEITI EXTRACTION SIMULATOR v0.1 (POA15 - CLEAN) ===\n";
    std::cout << "Trang thai dau: Duplio HP = " << duplioHp
              << " | Theiti = " << collectedTheiti << "\n";
    std::cout << "Nhap so nhip xung khai thac muon mo phong ["
              << kMinPulses << ".." << kMaxPulses << "] (chuan bai tap = 3): ";

    int targetPulses{};
    if (!(std::cin >> targetPulses)) {
        if (std::cin.eof()) {
            std::cout << "-> [EOF] Khong co tin hieu dau vao. Ket thuc an toan.\n";
            return 0;
        }
        std::cin.clear();
        DiscardRemainingLine();
        std::cout << "-> [Loi dinh dang] So nhip phai la so nguyen!\n";
        return 0;
    }
    DiscardRemainingLine();

    if (targetPulses < kMinPulses || targetPulses > kMaxPulses) {
        std::cout << "-> [Ngoai mien] So nhip " << targetPulses
                  << " nam ngoai gioi han [" << kMinPulses
                  << ".." << kMaxPulses << "]!\n";
        return 0;
    }

    std::cout << "\n--- Bat dau mo phong " << targetPulses << " nhip ---\n";

    // Chuẩn 0-based [0, targetPulses): chạy chính xác (targetPulses - 0) lần!
    for (int i{0}; i < targetPulses; ++i) {
        const int humanPulseNumber{i + 1}; // Đổi sang 1-based (1..targetPulses) cho luật & HUD
        const int gain{CalculatePulseTheitiGain(humanPulseNumber, targetPulses)};

        collectedTheiti += gain;
        duplioHp = ApplyClampedDamage(duplioHp, kHpDrainPerPulse);
        ++completedPulses;

        std::cout << "[Nhip " << humanPulseNumber << "/" << targetPulses
                  << " | i=" << i << "] +" << gain << " Theiti -> Tong Theiti: "
                  << collectedTheiti << " | Duplio HP: " << duplioHp << '\n';

        if (duplioHp == 0) {
            std::cout << "-> [Canh bao] Duplio kiet suc tai nhip "
                      << humanPulseNumber << "! Ngat chu ky khai thac som.\n";
            break;
        }
    }

    std::cout << "\n=== TONG KET CHU KY MO PHONG ===\n";
    std::cout << "So nhip hoan tat : " << completedPulses << "/" << targetPulses << '\n';
    std::cout << "Tong manh Theiti : " << collectedTheiti << '\n';
    std::cout << "Duplio HP cuoi   : " << duplioHp << '\n';
    return 0;
}
```

---

### 21. Giải phẫu Hợp đồng Hàm & Hệ Quy Chiếu Đếm (`Contract & Indexing Policy`)

| Thành phần Hợp đồng (Bản Clean 20B) | Cam kết kỹ thuật |
| :--- | :--- |
| **Hệ quy chiếu vòng lặp (`i`)** | `0`-based nửa mở `[0, targetPulses)` — đảm bảo số vòng tối đa luôn bằng `targetPulses`. |
| **Hệ quy chiếu nghiệp vụ (`humanPulseNumber`)** | `1`-based đóng `[1, targetPulses]` thông qua biến hằng chuyển đổi duy nhất `const int humanPulseNumber{i + 1};`. |
| **Hợp đồng `CalculatePulseTheitiGain`** | Tiền điều kiện: `1 <= pulseNumber <= totalPulses`. Trả về `5` khi `pulseNumber == totalPulses`, ngược lại trả về `3`. Không tác dụng phụ. |
| **Bất biến trạng thái (`Invariants`)** | `0 <= completedPulses <= targetPulses`, `duplioHp >= 0` (không bao giờ âm), và nếu `duplioHp == 0` thì vòng lặp dừng ngay bằng `break` (không chạy nhịp xác sống!). |

---

### 22. Ma trận Kiểm thử 8 Ca Biên (`Test Matrix` trên Bản Clean 20B)

| Mã ca | Nhập `targetPulses` | Số nhịp thực chạy (`completedPulses`) | `collectedTheiti` cuối | `duplioHp` cuối | Bất biến kiểm chứng |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **T1 (Chuẩn)** | `3` | **`3/3`** | **`11`** (`3 + 3 + 5`) | **`5`** | Khớp tuyệt đối bảng kỳ vọng thiết kế! |
| **T2 (Biên dưới)** | `1` | `1/1` | `5` *(nhịp 1 cũng là nhịp cuối!)* | `25` | Kiểm chứng `pulseNumber == totalPulses` tại `1 == 1`. |
| **T3** | `2` | `2/2` | `8` (`3 + 5`) | `15` | Chạy đúng 2 nhịp, cộng hưởng rơi đúng nhịp 2. |
| **T4 (Cắt sớm `break`)** | `5` | **`4/5`** *(dừng sớm tại nhịp 4!)* | **`12`** (`3 + 3 + 3 + 3`) | **`0`** | Máu chạm `0` ở nhịp 4 (`35 -> 25 -> 15 -> 5 -> 0`) nên `break` ngắt trước nhịp 5! |
| **T5** | `0` | `0` *(Từ chối ngoài miền)* | `0` | `35` | Chặn dưới `kMinPulses = 1`. |
| **T6** | `6` | `0` *(Từ chối ngoài miền)* | `0` | `35` | Chặn trên `kMaxPulses = 5`. |
| **T7** | `abc` | `0` *(Từ chối sai định dạng)* | `0` | `35` | Cổng Tầng 1 Bài 013 bảo vệ sạch sẽ. |
| **T8** | `EOF` (`Ctrl+Z`) | `0` *(Thoát an toàn)* | `0` | `35` | Không chạy mô phỏng trên dữ liệu rỗng. |

---

### 23. Bài Tập Thực Hành Bấm Tay 3 Phút Trên Visual Studio Của Anh

Khi mở máy Windows lên học bài này, anh hãy dán **Bản Buggy (20A)** vào Visual Studio và làm đúng 4 thao tác nhỏ này một lần — tay quen rồi sẽ nhớ cả đời:
1. Đưa con trỏ tới dòng `collectedTheiti += HarvestPulseGainBuggy(i);`, nhấn **`F9`** để hiện chấm đỏ 🔴.
2. Nhấn **`F5`** (*Start Debugging*). Mở tab **`Watch 1`** bên dưới, gõ 4 dòng: `i`, `i <= kTargetPulses`, `collectedTheiti`, `duplioHp`.
3. Nhấn **`F11`** (*Step Into*) để tận mắt thấy chương trình nhảy vào trong hàm `HarvestPulseGainBuggy`, rồi nhấn **`F10`** từng bước xem nó trả về `3` hay `5`.
4. Sửa lại thành **Bản Clean (20B)** rồi bấm **`F5`** nhập `3` và `5` để tự tay kiểm chứng sự khác biệt!

---

# CHẶNG 6 — PHẦN VI & VII. BÀI TẬP TRUY VẾT, GIẢ LẬP WATCH TABLE, AI CODE REVIEW & CHECKLIST

> [!IMPORTANT]
> Anh hãy tự điền bảng truy vết và soi lỗi cho các bài **Bài A → Bài H** trước khi bấm mở **🔑 Đáp án & Giải thích đối chiếu** ở cuối Phần VI nhé!

### Bài A. Đếm Chính Xác Số Lần Lặp & Dãy Giá Trị Của 5 Vòng `for`
Không chạy máy, hãy ghi rõ **số lần chạy** và **dãy giá trị của biến đếm** trong thân vòng lặp cho 5 tiêu đề `for` sau:
1. `for (int i{0}; i < 4; ++i)`
2. `for (int i{0}; i <= 4; ++i)`
3. `for (int i{2}; i < 2; ++i)`
4. `for (int step{1}; step <= 7; step += 2)`
5. `for (int sec{4}; sec >= 1; --sec)`

---

### Bài B. Điền Bảng `Watch` Giả Lập Debugger (Kết hợp `continue` và `break` trong `for`)
```cpp
int shards{0};
for (int i{0}; i < 6; ++i) {
    if (i % 2 == 1) {
        continue;
    }
    if (i == 4) {
        break;
    }
    shards += (i + 2);
}
```
1. Hãy lập bảng truy vết từng lần kiểm tra `i < 6` (`i = 0, 1, 2, ...`): ở mỗi giá trị `i`, vòng lặp chạy lệnh nào (`shards += ...`, `continue`, hay `break`) và `shards` đổi thành bao nhiêu?
2. Giá trị cuối cùng của `shards` sau vòng `for` là bao nhiêu?

---

### Bài C. Bắt 3 Lỗi Hiểm Trong Các Vòng `for` Viết Sai
Hãy giải thích chính xác chuyện gì xảy ra khi chạy từng đoạn code dưới đây và cách sửa:

- **Đoạn C1 (Dấu `;` ma):**
  ```cpp
  int hp{40};
  for (int i{0}; i < 3; ++i); {
      hp -= 10;
  }
  std::cout << hp << '\n';
  ```
- **Đoạn C2 (Đếm ngược kiểu không dấu):**
  ```cpp
  std::string code{"NODE"};
  for (std::size_t i{code.size() - 1}; i >= 0; --i) {
      std::cout << code[i];
  }
  ```
- **Đoạn C3 (Tăng kép biến đếm):**
  ```cpp
  for (int i{0}; i < 5; ++i) {
      std::cout << i << ' ';
      ++i;
  }
  ```

---

### Bài D. Câu Hỏi Phản Xạ Thao Tác Debugger
Anh đang gỡ lỗi trên Visual Studio, mũi tên vàng 🟡 đang dừng ngay tại dòng số `18`:
```cpp
17: int totalDamage{0};
18: for (int hit{0}; hit < 3; ++hit) {
19:     int dmg{ComputeInvaderShot(hit)};
20:     totalDamage += dmg;
21: }
```
1. Từ dòng `18`, anh nhấn `F10` đến dòng `19`. Ngay khi mũi tên vàng 🟡 đang đậu tại dòng `19`, anh muốn kiểm tra công thức bên trong hàm `ComputeInvaderShot` thì bấm phím nào?
2. Khi mũi tên vàng 🟡 vừa nhảy xuống đậu tại dòng `20` (ở nhịp `hit = 0`, giả sử `dmg` vừa nhận giá trị `12`), lúc đó trên bảng `Watch`, biến `totalDamage` đang hiển thị giá trị `0` hay `12`? Phải bấm thêm phím gì thì `totalDamage` mới cập nhật thành `12`?

---

### Bài E. AI Code Review — Săn Lỗi Lệch Biên & Chia Nguyên Trong Hàm Mô Phỏng Của AI
Giả sử anh yêu cầu AI viết hàm mô phỏng **`N` giây hồi phục** của `Duplio` khi đứng sát rìa `MyceliumNode` (*"Mỗi giây hồi `+4 HP`, riêng giây đầu tiên vừa bước vào vùng rễ được kích xung hồi `+8 HP`, máu không vượt quá `maxHp`"*), và AI sinh đoạn code sau:
```cpp
int SimulateMyceliumRegen(int startHp, int maxHp, int durationSeconds) {
    int hp{startHp};
    for (int sec{0}; sec <= durationSeconds; ++sec) {
        if (sec == 1) {
            hp += 8;
        } else {
            hp += 4;
        }
    }
    if (hp > maxHp) {
        hp = maxHp;
    }
    return hp;
}
```
1. Hãy lập bảng `Watch` nhẩm 3 bước đầu khi gọi `SimulateMyceliumRegen(10, 50, 3)` để vạch trần **2 lỗi logic nghiêm trọng** trong vòng `for` của AI (cả số giây thực chạy lẫn thời điểm kích xung `+8 HP`!).
2. Việc đặt kẹp trần `if (hp > maxHp)` ở cuối hàm trong bài toán chỉ cộng dương này có làm sai kết quả cuối không, và trong trường hợp nào (ví dụ vừa có nhịp hồi máu vừa có nhịp bị trúng độc trừ máu xen kẽ!) thì đặt kẹp trần ở ngoài vòng `for` sẽ gây **sai kết quả nghiêm trọng**?
3. Viết lại hàm `SimulateMyceliumRegen` chuẩn xác, sạch sẽ.

---

### Bài F. Truy Vết Vòng Lặp `for` Lồng Nhau 2 Chiều
```cpp
int count{0};
for (int zone{1}; zone <= 2; ++zone) {
    for (int node{0}; node < 3; ++node) {
        ++count;
        std::cout << "(" << zone << "," << node << ") ";
    }
    std::cout << "| ";
}
std::cout << "Total=" << count << '\n';
```
- **Yêu cầu:** Ghi chính xác dòng chữ duy nhất được in ra màn hình (chú ý thứ tự cặp `(zone,node)` và dấu `|`).

---

### Bài G. Nhiệm Vụ Thực Hành Đổi Luật Sản Phẩm (Hands-on trên Visual Studio + Tập Bấm Debugger)
Mở mã nguồn **Bản Lab Clean 20B (`Three-Pulse Theiti Extraction Simulator v0.1`)** trên Visual Studio và nâng cấp luật mô phỏng chiến đấu bất đối xứng sau:
1. Thêm cơ chế **Đèn Pha Quét Đột Kích ở Nhịp Chẵn**: ở những nhịp có `humanPulseNumber % 2 == 0` (nhịp `2, 4...`), chùm đèn pha `Invader` quét ngang qua làm sát thương hao mòn của nhịp đó tăng lên **`15 HP`** (thay vì `10 HP` ở nhịp lẻ).
2. Đặt Breakpoint `F9` ngay dòng đầu trong thân `for`, bấm `F5` nhập `targetPulses = 4`, và nhích `F10` theo dõi `duplioHp` qua từng nhịp (`35 -> 25 -> 10 -> 0` và `break` dừng sớm ngay cuối nhịp `3` trước khi kịp bước sang nhịp `4`!).

---

### Bài H. Câu Hỏi Tư Duy Sâu: Tại Sao Khoảng Nửa Mở `[0, N)` Thống Trị C++ và STL?
Giả sử anh có một thanh bộ nhớ gồm `12` ô dữ liệu đánh số từ `0` đến `11`, cần chia đều thành `3` phân vùng liên tiếp mỗi vùng `4` ô để quét bằng 3 vòng `for`.
Hãy viết 3 tiêu đề `for` nối tiếp nhau theo quy ước nửa mở `[start, end)` (`[0, 4)`, `[4, 8)`, `[8, 12)`) và so sánh với cách viết theo quy ước đóng `[start, end]` (`[0, 3]`, `[4, 7]`, `[8, 11]`) để rút ra 2 lý do khiến giới thiết kế ngôn ngữ C++ chọn khoảng nửa mở `[begin, end)` làm chuẩn mực cho toàn bộ thư viện STL!

---

<details>
<summary>🔑 Mở Gợi ý & Đáp án đối chiếu toàn bộ Bài A → Bài H (Chỉ mở sau khi anh đã tự suy luận!)</summary>

#### Đáp án Bài A
1. `for (int i{0}; i < 4; ++i)` → **`4` lần**: `0, 1, 2, 3`.
2. `for (int i{0}; i <= 4; ++i)` → **`5` lần**: `0, 1, 2, 3, 4`.
3. `for (int i{2}; i < 2; ++i)` → **`0` lần** (`2 < 2` là `false` ngay từ Pha 2 đầu tiên!).
4. `for (int step{1}; step <= 7; step += 2)` → **`4` lần**: `1, 3, 5, 7`.
5. `for (int sec{4}; sec >= 1; --sec)` → **`4` lần**: `4, 3, 2, 1`.

#### Đáp án Bài B
1. Bảng truy vết:
   - `i = 0` (`0 < 6` đúng): chẵn, `!= 4` → `shards += (0 + 2)` → **`shards = 2`**.
   - `i = 1` (`1 < 6` đúng): lẻ (`1 % 2 == 1`) → `continue` nhảy tới `++i` (`shards` vẫn `2`).
   - `i = 2` (`2 < 6` đúng): chẵn, `!= 4` → `shards += (2 + 2)` → **`shards = 6`**.
   - `i = 3` (`3 < 6` đúng): lẻ → `continue` nhảy tới `++i` (`shards` vẫn `6`).
   - `i = 4` (`4 < 6` đúng): chẵn, chạm `i == 4` → **`break` thoát thẳng khỏi vòng `for`!**
2. Giá trị cuối cùng: **`shards == 6`**.

#### Đáp án Bài C
- **Đoạn C1:** Dấu `;` thừa ngay sau `for (...)` làm vòng lặp chạy rỗng 3 lần, sau đó khối `{ hp -= 10; }` chỉ chạy đúng **1 lần**, in ra **`30`** thay vì `10`! Sửa: xóa dấu `;` sau `)`.
- **Đoạn C2:** `std::size_t` không dấu nên `i >= 0` luôn đúng → sau khi in `E`, `D`, `O`, `N` (`i = 0`), `--i` cuộn thành số dương khổng lồ và truy cập `code[i]` vượt biên làm sập chương trình! Sửa: ép `const int len{static_cast<int>(code.size())};` và lặp `for (int i{len - 1}; i >= 0; --i)`.
- **Đoạn C3:** `i` bị tăng hai lần mỗi vòng (1 lần trong thân, 1 lần ở Pha 4) nên chỉ in ra **`0 2 4 `** (3 nhịp nhảy cóc thay vì 5 nhịp `0 1 2 3 4`). Sửa: bỏ `++i;` thừa trong thân.

#### Đáp án Bài D
1. Bấm **`F11` (*Step Into*)** để chui thẳng vào ruột hàm `ComputeInvaderShot`.
2. Đang hiển thị **`0`** (vì mũi tên vàng đậu ở dòng `20` nghĩa là dòng `20` sắp chạy nhưng chưa chạy!). Nhấn **`F10` (*Step Over*)** một lần để thực thi dòng `20` thì `totalDamage` mới đổi sang màu đỏ với giá trị **`12`**.

#### Đáp án Bài E (AI Code Review)
1. **Hai lỗi trong vòng `for`:**
   - Dùng `sec = 0; sec <= 3` làm chạy **`4` giây** (`sec = 0, 1, 2, 3`) thay vì `3` giây (`10 + 4 + 8 + 4 + 4 = 30`, trong khi đúng phải là `10 + 8 + 4 + 4 = 26`)!
   - Vì `sec` bắt đầu từ `0`, giây đầu tiên có `sec == 0` chỉ được `+4`, mãi sang **giây thứ hai (`sec == 1`)** mới được kích xung `+8` (sai luật thiết kế!).
2. **Rủi ro đặt kẹp trần ngoài vòng lặp:** Nếu trong các nhịp có xen kẽ sát thương trừ máu (ví dụ `maxHp = 50`, `startHp = 48`: giây 1 hồi `+8` đáng lẽ kẹp ở `50`, giây 2 bị đốt `-10` phải còn **`40`**; nhưng nếu không kẹp trần ngay trong từng giây thì giây 1 lên ảo `56`, giây 2 trừ `10` còn **`46`**, cuối hàm `46 <= 50` lọt qua luôn → tính sai máu!). Vì vậy **bất biến `hp <= maxHp` phải được kẹp ngay bên trong từng nhịp lặp**!
3. **Bản sửa chuẩn C++20:**
   ```cpp
   int SimulateMyceliumRegen(int startHp, int maxHp, int durationSeconds) {
       int hp{startHp};
       for (int i{0}; i < durationSeconds; ++i) {
           const int currentSecond{i + 1};
           if (currentSecond == 1) {
               hp += 8;
           } else {
               hp += 4;
           }
           if (hp > maxHp) {
               hp = maxHp; // Bảo toàn bất biến ngay trong từng nhịp!
           }
       }
       return hp;
   }
   ```

#### Đáp án Bài F
Dòng in ra chính xác:
`(1,0) (1,1) (1,2) | (2,0) (2,1) (2,2) | Total=6`

#### Đáp án Bài G (Đoạn tính hao mòn theo nhịp chẵn/lẻ)
```cpp
const int kOddPulseDrain{10};
const int kEvenSearchlightDrain{15};
int currentDrain{kOddPulseDrain};
if (humanPulseNumber % 2 == 0) {
    currentDrain = kEvenSearchlightDrain;
}
duplioHp = ApplyClampedDamage(duplioHp, currentDrain);
```
Khi chạy với `targetPulses = 4` (`HP` đầu `35`):
- Nhịp 1 (lẻ, `-10`): `HP = 25`, `Theiti = 3`
- Nhịp 2 (chẵn, `-15`): `HP = 10`, `Theiti = 6`
- Nhịp 3 (lẻ, `-10`): `HP = 0`, `Theiti = 9` → chạm `duplioHp == 0` nên `break` ngắt sớm ở `3/4` nhịp!

#### Đáp án Bài H
- Viết theo khoảng nửa mở `[start, end)`:
  `for (int i{0}; i < 4; ++i)`, `for (int i{4}; i < 8; ++i)`, `for (int i{8}; i < 12; ++i)`.
- **Hai lý do khiến `[begin, end)` thống trị C++ & STL:**
  1. **Độ dài đoạn luôn bằng `end - begin`** (`4 - 0 = 4`, `8 - 4 = 4`, `12 - 8 = 4`), và biểu diễn được cả **đoạn rỗng `[0, 0)`** cực kỳ tự nhiên mà không cần số âm `-1`!
  2. **Điểm cuối của đoạn trước chính là điểm đầu của đoạn kế tiếp** (`4` nối `4`, `8` nối `8`) — ghép nối hay cắt đôi vùng dữ liệu không bao giờ phải cộng/trừ `1` dễ trượt biên!
</details>

---

## PHẦN VII. TỔNG KẾT 6 NGUYÊN LÝ CỐT LÕI & CHECKLIST HOÀN THÀNH BÀI 015

### Sáu nguyên lý cốt lõi cần khắc sâu
1. **`for (init; cond; step)` gom trọn 3 trụ cột điều khiển lên 1 dòng cho các chu kỳ biết rõ số lần lặp:** `init` chạy đúng 1 lần đầu; `step` chạy ở cuối mỗi nhịp (kể cả khi gặp `continue;`); và biến đếm tự hủy sạch ngay khi thoát vòng `for`.
2. **Ưu tiên quy ước khoảng nửa mở `0`-based `for (int i{0}; i < N; ++i)` làm xương sống:** chạy chính xác `N - 0 = N` lần với `i` từ `0` đến `N - 1`; khi cần số thứ tự tự nhiên `1..N` cho luật gameplay hoặc hiển thị HUD, quy đổi tường minh một lần qua `const int humanStep{i + 1};`.
3. **Cảnh giác cao độ với lỗi Lệch một đơn vị (*Off-by-One*):** không bao giờ trộn gốc `0` với dấu `<= N` (chạy dư thành `N + 1` lần) hay trộn gốc `1` với dấu `< N` (chạy thiếu chỉ còn `N - 1` lần).
4. **Tuyệt đối không đếm ngược kiểu không dấu bằng điều kiện `i >= 0`:** với `std::size_t`, `i >= 0` luôn đúng và `0 - 1` cuộn ngược gây truy cập nổ bộ nhớ.
5. **Không sửa mò — hãy dùng Visual Studio Debugger (`F9`, `F5`, `F10`, `F11`, bảng `Watch`):** nhớ kỹ mũi tên vàng dừng ở dòng nào nghĩa là **dòng đó sắp chạy chứ chưa chạy**, dùng `F10` bước qua dòng và `F11` chui vào hàm cần soi.
6. **Bảo toàn bất biến ngay bên trong từng nhịp lặp:** kẹp trần/đáy (`0 <= hp <= maxHp`) và kiểm tra điều kiện ngắt sớm (`break` khi `hp == 0`) ngay trong thân vòng lặp thay vì đợi chạy hết mọi nhịp mới kiểm tra.

### Checklist tự rà soát trước khi bước sang Bài 016 (`Thành tựu 2: Một chuyến đi có kết thúc`)
- [ ] Truy vết chính xác thứ tự 4 pha của `for` và hành vi của `continue` / `break` bên trong `for`.
- [ ] Nhẩm ngay lập tức số lần chạy của mọi vòng `for` nửa mở `[start, end)` và bắt được lỗi *Off-by-One* (`<=` vs `<`).
- [ ] Giải thích được tai họa đếm ngược `std::size_t` và dấu `;` ma ngay sau `for (...)`.
- [ ] Phân biệt rành mạch tác dụng của `F9` (Breakpoint), `F5` (Start/Continue), `F10` (Step Over), `F11` (Step Into) và bảng `Watch` trên Visual Studio.
- [ ] Hoàn thành tự truy vết và đối chiếu các bài tập ở Phần VI.
