# PATH OF AWAKENING — BÀI 014: VÒNG LẶP `while` VÀ KẾT THÚC AN TOÀN
**`while (condition)` · Biến điều khiển · `break` & `continue` · Chống vòng lặp vô hạn · Menu lặp chống đạn trước Nhập sai & `EOF` (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Phần 02 — Hàm và dòng điều khiển (*Nền dùng được*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:** Bài 004–007 (khởi tạo `{}`, phép gán `=`, toán tử so sánh, `if / else if / else`), Bài 009 (`&&`, `||`, `!`, định luật phủ định De Morgan), Bài 010–011 (tách hàm, `scope`, `lifetime`, *shadowing*), Bài 012 (`std::string`, `std::getline`, `std::to_string`), Bài 013 (`std::cin >>`, `eof()`, `fail()`, `clear()`, `ignore()`).
- **Đích cần đạt của Bài 014:**
  1. Hiểu tận gốc cơ chế kiểm tra trước (*pre-test*) của vòng lặp `while`, vòng đời biến trong và ngoài khối lặp, và cách viết điều kiện tiếp tục kết hợp bằng định luật phủ định (Bài 009).
  2. Phân biệt rạch ròi 4 công cụ điều hướng vòng lặp: **cập nhật biến cờ**, **`break`**, **`continue`**, và **`return`** — biết rõ khi nào dùng công cụ nào sạch và an toàn nhất.
  3. Chẩn đoán và diệt tận gốc **4 căn bệnh Vòng lặp Vô hạn (*Infinite Loop*)** kinh điển nhất trong C++ (đặc biệt là lỗi khóa luồng `std::cin` và lỗi gọi `clear()` trên `EOF`).
  4. Dựng được **Menu Điều phối Lặp An Toàn** cho `Duplio` có tối thiểu **2 con đường kết thúc sạch** (người chơi chủ động rút lui / hết máu sinh tồn / cạn luồng `EOF`) mà mọi dữ liệu nhập sai không bao giờ làm treo chương trình.

> [!TIP]
> **Nhịp tự học gợi ý (Chia 6 Chặng × 15–25 phút):**
> Bài 014 là thời khắc chương trình của anh lần đầu tiên có **"nhịp thở sống" (Game Loop)**. Anh cứ thong thả đi từng chặng và thử tự nhẩm **Trạm tự kiểm 30 giây** ở cuối mỗi chặng trước khi mở đáp án ẩn nhé!

---

## Bản đồ 6 Chặng Tự Học — Bài 014

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :--- | :--- |
| **Chặng 1** | **Phần I** | Bản chất `while`, 3 trụ cột điều khiển, `Scope`/`Lifetime` qua từng nhịp lặp & luật phủ định điều kiện dừng | `01 – 05` | ~20 phút |
| **Chặng 2** | **Phần II** | Giải phẫu `break` vs `continue`, nhận biết `do-while` & 4 căn bệnh Vòng lặp Vô hạn kinh điển | `06 – 10` | ~20 phút |
| **Chặng 3** | **Phần III** | Kiến trúc Menu Lặp Bất Tử trước Nhập sai & `EOF` (cả Menu phím số `cin >>` lẫn Console dòng chữ `getline`) | `11 – 14` | ~20 phút |
| **Chặng 4** | **Phần IV** | Bất biến vòng lặp (*Loop Invariant*), chốt chặn an toàn & 4 mẫu `while` thực chiến trong *Prototype of Devourer* | `15 – 18` | ~20 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** 2 chương trình C++20 hoàn chỉnh (Menu trạm rễ cơ bản & Vòng lặp sinh tồn mạo hiểm ngoài bóng tối) | `19 – 22` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Hệ thống 8 bài tập truy vết vòng lặp, bắt bug treo máy, AI Code Review, Đổi luật (có đáp án ẩn) & Checklist | `Bài A – H` | ~30 phút |

---

# CHẶNG 1 — PHẦN I. BẢN CHẤT VÒNG LẶP `while`, BIẾN ĐIỀU KHIỂN & PHẠM VI BỘ NHỚ

### 01. Bước ngoặt của Bài 014: Khai sinh "Game Loop" đầu tiên cho *Prototype of Devourer*

Từ Bài 001 đến Bài 013, dù chương trình đã biết rẽ nhánh `if/else`, biết tách hàm và biết đọc chữ/số từ người chơi, nó vẫn là chương trình **"một nhịp rồi tắt"**: người chơi gõ 1 lệnh duy nhất, máy in kết quả rồi đóng cửa sổ.

Nhưng một trò chơi điện tử — từ bản prototype console cho tới một dự án Unreal Engine 5 hoàn chỉnh — đều sống nhờ một **vòng lặp duy trì trạng thái qua thời gian (*Game Loop / Session Loop*)**:
- Cá thể `Duplio` bò ra khỏi vùng phủ sóng sinh học của `MyceliumNode` với `40 HP` và túi rỗng `0/12` mảnh `Theiti`.
- Nhịp 1: Người chơi chọn mạo hiểm nhặt mảnh `Theiti` → túi tăng lên `4/12`, máu giảm còn `25 HP`.
- Nhịp 2: Người chơi gõ nhầm phím chữ → hệ thống báo nhiễu tín hiệu rồi **hỏi lại ngay nhịp đó** mà không làm mất `4` mảnh `Theiti` đang giữ!
- Nhịp 3: Người chơi cân nhắc giữa lòng tham (nhặt tiếp) và nỗi sợ hỏa lực `Invader` (rút về hạch rễ). Phiên chơi chỉ khép lại khi **người chơi chủ động rút về**, hoặc **`Duplio` kiệt máu tử trận**, hoặc **luồng tín hiệu kết thúc (`EOF`)**.

Cấu trúc điều khiển nền tảng nhất của C++ để vận hành một chu kỳ *"chừng nào điều kiện còn đúng thì còn tiếp tục nhịp mới"* chính là vòng lặp **`while`**.

---

### 02. Giải phẫu chu kỳ thực thi của `while (condition)` (*Pre-test Loop*)

```cpp
while (condition) {
    // Thân vòng lặp (Loop Body)
}
// Câu lệnh ngay sau vòng lặp
```

Hãy lần theo từng bước nhảy của CPU:

```mermaid
flowchart TD
    START["Đi tới lệnh while"] --> CHECK{"Đánh giá condition<br/>(true hay false?)"}
    CHECK -->|"false (ngay từ đầu hoặc sau N vòng)"| EXIT["Thoát khỏi while<br/>Chạy lệnh ngay sau dấu }"]
    CHECK -->|"true"| BODY["Thực thi toàn bộ khối lệnh { ... }<br/>(trừ khi gặp break / continue / return)"]
    BODY -->|"Chạm dấu } cuối thân"| CHECK
```

**Hai đặc tính cốt tử của `while`:**
1. **Kiểm tra TRƯỚC khi vào cửa (*Pre-test*):** Nếu ngay lần đầu tiên chạm `while`, biểu thức `condition` đã là `false` (ví dụ `int duplioHp{0}; while (duplioHp > 0)`), thân vòng lặp chạy **đúng `0` lần** — an toàn tuyệt đối, không bao giờ cho một cá thể `Duplio` đã chết được phép hành động dù chỉ 1 nhịp!
2. **Không tự kiểm tra ngắt quãng giữa thân vòng lặp:** Nếu ở dòng thứ 2 bên trong `{ ... }`, máu `duplioHp` giảm xuống `0`, CPU **vẫn chạy nốt các dòng còn lại bên dưới trong thân vòng lặp hiện tại** (trừ khi anh chủ động `break` hoặc `return`), rồi khi chạm dấu `}` cuối thân mới nhảy lên đỉnh kiểm tra lại `duplioHp > 0` để thoát!

---

### 03. Ba trụ cột sống còn của mọi vòng lặp an toàn

Mỗi khi viết hoặc đọc bất kỳ vòng lặp `while` nào (kể cả code do AI sinh), mắt anh phải tìm thấy đủ **3 trụ cột** sau:

```cpp
// Trụ cột 1 — KHỞI TẠO biến điều khiển trước vòng lặp:
bool isSessionActive{true};

// Trụ cột 2 — ĐIỀU KIỆN TIẾP TỤC rõ ràng ở đỉnh while:
while (isSessionActive) {
    // ... xử lý 1 nhịp ...

    // Trụ cột 3 — CẬP NHẬT TRẠNG THÁI tiến tới điểm dừng:
    if (playerChoseRetreat) {
        isSessionActive = false;
    }
}
```
Thiếu Trụ cột 1 → đọc rác bộ nhớ (*Undefined Behavior*). Sai Trụ cột 2 → chạy `0` lần hoặc chạy lố. Thiếu Trụ cột 3 (hoặc Trụ cột 3 không bao giờ chạm tới được) → **treo cứng trong vòng lặp vô hạn**!

---

### 04. Vòng đời biến (`Scope` & `Lifetime` — nối Bài 011) bên trong và bên ngoài `while`

Đây là lỗi làm rất nhiều người mới hoang mang *"Tại sao em nhặt `Theiti` mãi mà kho cứ đứng yên ở số 3, không cộng dồn lên 6, 9?!"*:

```cpp
// ❌ LỖI ĐẶT SAI SCOPE: Khai báo biến tích lũy BÊN TRONG thân while!
while (isForaging) {
    int carriedTheiti{0}; // MỖI VÒNG LẶP TẠO LẠI TỪ 0, CUỐI VÒNG BỊ HỦY SẠCH!
    carriedTheiti += 3;   // Luôn chỉ là 0 + 3 = 3!
}
```

Hãy phân định rạch ròi vị trí khai báo biến theo **vòng đời dữ liệu**:

| Vị trí khai báo biến | Thời gian sống (*Lifetime*) | Dùng cho loại dữ liệu nào trong Game? | Ví dụ thực tế |
| :--- | :--- | :--- | :--- |
| **Bên ngoài (phía trên) `while`** | Sống xuyên suốt toàn bộ các nhịp lặp và **vẫn còn sống sau khi thoát `while`** để in bảng tổng kết. | Trạng thái phiên chơi, tài nguyên tích lũy, máu, bộ đếm số nhịp, cờ điều khiển vòng lặp. | `duplioHp`, `carriedTheiti`, `turnCount`, `isForaging` |
| **Bên trong `{ ... }` của `while`** | **Sinh mới ở đầu mỗi nhịp và bị hủy sạch ngay khi chạm dấu `}` cuối nhịp đó.** | Biến tạm chỉ phục vụ riêng 1 nhịp đơn lẻ (như lựa chọn phím vừa gõ của nhịp này). | `int choice{};`, `int damageThisStep{};` |

---

### 05. Tư duy "Điều kiện Tiếp tục" vs "Điều kiện Dừng" (Ứng dụng Định luật De Morgan — Bài 009)

Con người thường nghĩ tự nhiên theo **Điều kiện Dừng (*Stop Condition*)**:
> *"Phiên thu thập của `Duplio` phải **DỪNG LẠI** khi: người chơi đã rút về hạch rễ (`hasReturned`) **HOẶC** `Duplio` đã hết máu (`duplioHp <= 0`)."*

Nhưng câu lệnh `while (...)` của C++ lại hỏi câu hỏi ngược lại — **Điều kiện Tiếp tục (*Continuation Condition*)**:
> *"Chừng nào thì phiên thu thập còn được **ĐI TIẾP**?"*

Áp dụng trực tiếp **Định luật phủ định De Morgan** từ Bài 009 (`!(A || B)` tương đương `!A && !B`):
- Điều kiện dừng: `hasReturned || (duplioHp <= 0)`
- Điều kiện tiếp tục chuẩn xác: **`!hasReturned && (duplioHp > 0)`** *(Chưa rút về **VÀ** vẫn còn sống!)*

> [!WARNING]
> **Bẫy logic cực hay mắc:** Viết nhầm `while (!hasReturned || duplioHp > 0)` (dùng `||` thay vì `&&`)!
> Hãy thử truy vết khi `Duplio` bị `Invader` bắn tụt máu về `duplioHp = 0` trong khi `hasReturned` vẫn là `false`:
> - `!hasReturned` là **`true`**.
> - `true || (0 > 0)` cho kết quả **`true`**!!
> - Thế là dù `Duplio` đã chết cứng (`0 HP`), vòng lặp vẫn bắt xác của nó đi nhặt `Theiti` tiếp cho tới khi người chơi bấm nút rút lui mới chịu dừng!

#### ⏸️ Trạm tự kiểm Chặng 1 (30 giây)
1. Cho `int energy{0}; while (energy > 0) { std::cout << "Pulse!\n"; }`. Chữ `"Pulse!"` được in ra mấy lần?
2. Muốn vòng lặp dừng lại khi **túi đã đầy (`bag >= maxBag`) HOẶC đèn pha báo động bật (`isAlarmed == true`)**, biểu thức bên trong `while (...)` phải viết thế nào?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 1</summary>

1. In ra **`0` lần**! Vì `while` kiểm tra điều kiện trước khi vào thân (*pre-test*), `0 > 0` là `false` ngay từ đầu nên nhảy qua toàn bộ khối `{}`.
2. Phủ định của `(bag >= maxBag) || isAlarmed` theo luật De Morgan là:
   **`while (bag < maxBag && !isAlarmed)`** *(Túi chưa đầy **VÀ** chưa bị báo động)*.
</details>

---

# CHẶNG 2 — PHẦN II. GIẢI PHẪU `break`, `continue` & 4 CĂN BỆNH VÒNG LẶP VÔ HẠN

### 06. `break` — Cửa thoát hiểm cắt đứt vòng lặp ngay tức khắc

Khi CPU chạm lệnh `break;` bên trong thân `while`:
- Nó **bỏ qua toàn bộ các dòng lệnh còn lại bên dưới `break`** trong thân vòng lặp.
- Nó **không quay lên kiểm tra lại điều kiện `while`** nữa, mà nhảy thẳng ra câu lệnh đứng ngay sau dấu `}` đóng của vòng lặp `while`!

**Khi nào dùng `break` là chuẩn thiết kế nhất?**
Khi xảy ra một **sự kiện ngắt luồng ngay giữa thân vòng lặp** khiến phần xử lý phía dưới của nhịp hiện tại không còn dữ liệu hợp lệ để chạy — điển hình nhất là khi **`std::cin` chạm `EOF` (mất đầu vào)** ngay ở bước đọc menu!

---

### 07. `continue` — Bỏ qua phần còn lại của nhịp lỗi, quay lên bắt đầu nhịp mới

Khi CPU chạm lệnh `continue;` bên trong thân `while`:
- Nó bỏ qua các dòng lệnh đứng phía dưới `continue` **của riêng nhịp hiện tại**.
- Nhưng khác hẳn `break`, nó **KHÔNG thoát vòng lặp**, mà nhảy thẳng về đỉnh `while (condition)` để đánh giá lại điều kiện và bước vào nhịp lặp tiếp theo!

**Khi nào dùng `continue` rất sáng sủa?**
Dùng làm **cổng gác đầu nhịp (*Guard Clause*)** sau khi đã khôi phục lỗi nhập sai định dạng:
```cpp
if (!(std::cin >> choice)) {
    if (std::cin.eof()) {
        break; // Cạn luồng -> Thoát hẳn vòng lặp!
    }
    std::cin.clear();
    DiscardRemainingLine();
    std::cout << "Loi dinh dang! Moi nhap lai.\n";
    continue; // Bỏ qua phần thực thi hành động bên dưới, quay lên in lại Menu ngay!
}
```

---

### 08. Bảng đối chiếu 4 công cụ điều hướng & Cạm bẫy chết người của `continue`

| Công cụ | Tác động tức thời | Lệnh sau vòng `while` trong cùng hàm có chạy không? | Mục đích sử dụng chuẩn |
| :--- | :--- | :--- | :--- |
| **Đổi biến cờ (`isRunning = false;`)** | Vẫn chạy nốt phần cuối của nhịp hiện tại rồi mới thoát ở đỉnh vòng sau. | **Có** (chạy phần tổng kết cuối hàm). | Kết thúc nhịp nhàng theo lựa chọn thoát hoặc chuyển trạng thái gameplay. |
| **`break;`** | Thoát ngay khỏi vòng lặp `while` hiện tại tại chỗ. | **Có** (chạy phần tổng kết cuối hàm). | Thoát sớm khi mất luồng `EOF` hoặc chạm sự kiện ngắt tức thời. |
| **`continue;`** | Huỷ phần còn lại của nhịp này, nhảy lên kiểm tra lại `while (condition)`. | Chưa (vòng lặp vẫn đang tiếp diễn). | Bỏ qua nhịp nhập lỗi sau khi đã `clear()` + `ignore()`. |
| **`return ...;`** | Thoát thẳng khỏi **toàn bộ hàm hiện tại** (nếu trong `main()` là tắt chương trình luôn!). | **Không!** Bỏ qua luôn cả bảng tổng kết cuối hàm. | Chỉ dùng khi muốn kết thúc hẳn hàm ngay lập tức. |

> [!CAUTION]
> **Cạm bẫy kinh điển của `continue` làm treo máy:**
> ```cpp
> int step{0};
> while (step < 5) {
>     if (step == 2) {
>         continue; // ❌ THẢM HỌA: Nhảy vọt lên đỉnh while TRƯỚC KHI kịp chạy ++step!
>     }
>     ++step; // Khi step == 2, dòng này KHÔNG BAO GIỜ chạy tới nữa -> step mãi mãi bằng 2!
> }
> ```
> **Quy tắc an toàn:** Trước khi viết `continue;`, luôn liếc mắt kiểm tra xem biến điều khiển hoặc thao tác dọn bộ đệm `std::cin` đã được cập nhật **trước** dòng `continue;` chưa!

---

### 09. Giải phẫu 4 Căn Bệnh Vòng Lặp Vô Hạn (*Infinite Loop*) Kinh Điển

Khi một chương trình bị dính vòng lặp vô hạn, CPU sẽ quay cuồng 100% ở một lõi mà không bao giờ dừng. Dưới đây là 4 thủ phạm chiếm tới 99% số ca lỗi ngoài thực tế:

| Bệnh | Mẫu code gây bệnh | Bản chất nguyên nhân | Cách chữa tận gốc |
| :--- | :--- | :--- | :--- |
| **1. *Shadowing* biến cờ điều khiển** (Bài 011) | `while (isRunning) { bool isRunning{false}; }` | Tạo biến `isRunning` cục bộ mới bên trong `{}` rồi hủy; biến `isRunning` ở đỉnh `while` mãi mãi là `true`! | Xóa chữ `bool`, chỉ gán `isRunning = false;`. |
| **2. Dấu chấm phẩy ma ngay sau `while`** | `while (duplioHp > 0); { duplioHp -= 10; }` | Dấu `;` ngay sau `)` biến thân vòng lặp thành **câu lệnh rỗng**! Nếu `duplioHp > 0`, CPU đứng dậm chân tại chỗ ở dấu `;` vĩnh viễn! | Tuyệt đối không đặt `;` giữa `while (...)` và `{`. (Bật cờ `-Wall -Wextra` / `/W4` trình biên dịch sẽ cảnh báo ngay!). |
| **3. Khóa luồng `std::cin` không khôi phục** (Bài 013) | `while (isRunning) { std::cin >> choice; ... }` | Gõ chữ `"abc"` làm `failbit = 1`; mỗi vòng sau `std::cin >> choice` bị bỏ qua ngay tức khắc không chờ bàn phím, in menu cuộn điên cuồng! | Luôn kiểm tra `if (!(std::cin >> choice))`, bắt `EOF` để `break`, còn lỗi định dạng phải `clear()` + `ignore()`. |
| **4. Gọi `clear()` rồi lặp tiếp khi đã chạm `EOF`!** | Gặp `EOF` nhưng không `break`, lại `cin.clear()` rồi `continue` | Nguồn dữ liệu đã đóng vĩnh viễn (hết file test / đã đóng ống), mở cờ xong đọc lại va ngay vào `EOF` tiếp → lặp vô tận! | **Khi `std::cin.eof()` là `true`, bắt buộc phải thoát (`break` / `return`), KHÔNG khôi phục lặp lại!** |

---

### 10. Mở rộng nhận biết: Vòng lặp `do ... while` (*Post-test Loop*)

Khi đọc code C++ cũ hoặc code do AI sinh, đôi khi anh sẽ thấy cú pháp:
```cpp
do {
    // Thân vòng lặp luôn chạy ÍT NHẤT 1 LẦN trước khi kiểm tra điều kiện!
} while (condition); // Lưu ý có dấu chấm phẩy ở cuối
```
- Khác biệt duy nhất: `do-while` chạy thân trước rồi mới kiểm tra điều kiện ở đáy (*post-test*).
- **Tại sao trong lộ trình C++ hiện đại ta ưu tiên `while` hơn `do-while`?** Vì trong lập trình game, việc chạy bừa 1 nhịp trước khi kiểm tra bất biến an toàn (`duplioHp > 0`, luồng còn mở...) rất dễ sinh lỗi ở biên; hơn nữa biến khai báo bên trong `{}` của `do` lại không dùng được ở biểu thức `while (...)` bên dưới. Dùng `while` chuẩn mực vừa đồng nhất vừa kiểm soát biên chặt chẽ hơn hẳn.

#### ⏸️ Trạm tự kiểm Chặng 2 (30 giây)
1. Trong vòng lặp menu, nếu `!(std::cin >> choice)` xảy ra và `std::cin.eof()` bằng `true`, ta nên dùng `continue` hay `break`? Vì sao?
2. Đoạn code `int hp{10}; while (hp > 0); { hp -= 5; }` in ra gì hay xảy ra chuyện gì?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 2</summary>

1. Bắt buộc dùng **`break`** (hoặc `return`) để thoát vòng lặp! Vì `EOF` nghĩa là đường ống đầu vào đã cạn/đóng hẳn; nếu dùng `continue` quay lại đọc tiếp thì vòng lặp sẽ va vào `EOF` mãi mãi tạo thành vòng lặp vô hạn.
2. **Treo cứng vĩnh viễn (Infinite Loop)!** Dấu chấm phẩy `;` thừa ngay sau `while (hp > 0)` tách rời khối `{ hp -= 5; }` ra ngoài, khiến vòng lặp chạy câu lệnh rỗng vô tận trong khi `hp` mãi mãi đứng ở `10`.
</details>

---

# CHẶNG 3 — PHẦN III. KIẾN TRÚC MENU LẶP BẤT TỬ TRƯỚC NHẬP SAI & `EOF`

### 11. Khung Xương Vàng cho Menu Phím Số Lặp (`std::cin >> choice` — Nối Bài 013)

Ghép trọn vẹn kiến thức Bài 013 vào `while` của Bài 014, đây là **mẫu kiến trúc chuẩn mực** mà anh có thể tái sử dụng cho mọi menu console bằng số mà không sợ bất kỳ kiểu gõ phá hoại nào:

```cpp
bool isMenuOpen{true};

while (isMenuOpen) {
    // 1. Hiển thị trạng thái tóm tắt & bảng chọn
    std::cout << "\n[1] Thu thap | [2] Xem kho | [3] Rut lui: ";

    // 2. Cổng Tầng 1: Đọc lựa chọn & phân tách EOF vs Lỗi định dạng
    int choice{};
    if (!(std::cin >> choice)) {
        if (std::cin.eof()) {
            std::cout << "\nMat luong dau vao (EOF). Thoat an toan.\n";
            break; // Lối thoát sạch số 2 (Hệ thống)
        }
        std::cin.clear();
        std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
        std::cout << "Loi dinh dang: Vui long nhap so!\n";
        continue; // Quay lên hỏi lại sạch sẽ
    }

    // Dọn phần dư trên dòng (kể cả '\n' hoặc đuôi rác "1abc")
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');

    // 3. Cổng Tầng 2 & 3: Phân nhánh tường minh (Không nhét hành động vào else!)
    if (choice == 1) {
        // Hành động 1
    } else if (choice == 2) {
        // Hành động 2
    } else if (choice == 3) {
        isMenuOpen = false; // Lối thoát sạch số 1 (Người chơi chọn thoát)
    } else {
        std::cout << "Lua chon ngoai mien (chi nhap 1..3)!\n";
    }
}
```

---

### 12. Khung Xương Song Song cho Console Gõ Lệnh Chữ Lặp (`std::getline` — Nối Bài 012)

Nếu bảng điều khiển của `MyceliumNode` dùng lệnh văn bản (`"harvest theiti"`, `"status"`, `"return"`) thay vì phím số `1/2/3`, vòng lặp `while` còn thanh thoát hơn nữa vì `std::getline` không bao giờ bị lỗi định dạng kiểu số — nó chỉ dừng khi chạm `EOF` hoặc gặp lệnh rút lui!

```cpp
bool isConsoleActive{true};

while (isConsoleActive) {
    std::cout << "\nMycelium> ";
    std::string order{};

    if (!std::getline(std::cin, order)) {
        std::cout << "\n[EOF] Ngat ket noi Mycelium Console.\n";
        break; // Lối thoát sạch khi hết luồng
    }

    if (order.empty()) {
        std::cout << "(Chua nhap lenh - Duplio giu vi tri an nap)\n";
        continue;
    }

    if (order == "harvest theiti") {
        // Thực thi thu thập
    } else if (order == "status") {
        // Xem kho & máu
    } else if (order == "return") {
        std::cout << "Rut Duplio ve hach re an toan!\n";
        isConsoleActive = false; // Lối thoát chủ động
    } else {
        std::cout << "Lenh khong ton tai: [" << order << "]\n";
    }
}
```
Nắm được **cả hai mẫu khung xương** ở Mục 11 và Mục 12 nghĩa là anh đã làm chủ hoàn toàn nhập liệu tương tác trên Console C++! (Và nếu trong một menu số ở Mục 11 có mục *"Đặt lại tên Hạch Rễ"* cần gọi `std::getline`, nhờ dòng `std::cin.ignore(..., '\n')` ngay sau `std::cin >> choice`, lệnh `std::getline` bên trong nhánh đó cũng chạy mượt 100% không bao giờ bị trôi!).

---

### 13. Thiết kế "Đa Lối Kết Thúc Sạch" (*Multiple Clean Termination Paths*)

Trong tài liệu đặc tả lộ trình Bài 014, yêu cầu cốt lõi là: **xác định rõ biến điều khiển và các con đường kết thúc sạch**. Trong một vòng lặp gameplay thực thụ của *Prototype of Devourer*, luôn có **3 nhóm lý do kết thúc hợp lệ**:
1. **Kết thúc do quyết định chiến thuật của người chơi:** Người chơi chọn `3` (`"Rút về MyceliumNode"`) để bảo toàn số mảnh `Theiti` đã nhặt được → bật cờ `hasReturnedToNode = true`.
2. **Kết thúc do luật sinh tồn nội tại của thế giới game:** Máu của `Duplio` tụt về `0` (`duplioHp <= 0`) do ở ngoài vùng rễ quá lâu hoặc trúng đạn `Invader` → điều kiện `duplioHp > 0` ở đỉnh `while` tự động thành `false` và dừng vòng lặp!
3. **Kết thúc do môi trường hệ thống (`EOF`):** Luồng `std::cin` đóng đột ngột (người chơi nhấn `Ctrl+Z` + `Enter`, hoặc chạy xong file kịch bản test tự động) → thoát ngay qua `break` kèm cờ `wasSignalLost = true`.

---

### 14. Tách bạch "Thoát Vòng Lặp" và "Phân Loại Kết Cục Sau Vòng Lặp"

Một kỹ thuật thiết kế cực sạch của các lập trình viên game giàu kinh nghiệm là: **Không in bảng tổng kết rải rác ở 4–5 chỗ khác nhau bên trong `while`**, mà để vòng lặp `while` thoát ra một điểm hội tụ duy nhất ở bên dưới, rồi dựa vào trạng thái các biến (`hasReturnedToNode`, `duplioHp`, `wasSignalLost`) để tuyên bố kết cục chuyến đi!

```cpp
// Ngay bên dưới dấu } kết thúc vòng while:
if (hasReturnedToNode) {
    // Kết cục Thắng / Bảo toàn 100% mảnh Theiti đem về MyceliumNode
} else if (duplioHp <= 0) {
    // Kết cục Bi thương Rogue-lite: Duplio hy sinh, mạng rễ chỉ thu hồi được một phần tín hiệu
} else if (wasSignalLost) {
    // Kết cục Hệ thống: Ngắt luồng EOF an toàn
}
```
Cách tổ chức này giúp luồng dữ liệu đi thẳng từ trên xuống dưới, không trùng lặp code và cực kỳ dễ mở rộng ở **Bài 016 (Thành tựu 2 — Một chuyến đi có kết thúc)**!

#### ⏸️ Trạm tự kiểm Chặng 3 (30 giây)
1. Trong Mẫu Menu Số ở Mục 11, nếu ở nhánh `choice == 2` ta thêm tính năng gọi `std::getline(std::cin, note)` để người chơi gõ ghi chú trinh sát, lệnh `getline` đó có bị trôi dòng không? Vì sao?
2. Lợi ích của việc đặt phần in Bảng Tổng Kết ở **bên ngoài (phía sau)** vòng lặp `while` thay vì đặt trước lệnh `return` trong từng nhánh bên trong `while` là gì?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 3</summary>

1. **Không bị trôi dòng!** Vì ngay sau khi `std::cin >> choice` thành công, ta đã gọi `std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n')` rút sạch ký tự `'\n'` của dòng chọn menu khỏi bộ đệm rồi.
2. Mọi con đường kết thúc (người chơi rút lui, `Duplio` hết máu, hoặc chạm `EOF` qua `break`) đều hội tụ về một nơi duy nhất sau vòng lặp — giúp code tổng kết viết đúng 1 lần, không bị quên in tổng kết ở nhánh nào và dễ kiểm tra trạng thái cuối.
</details>

---

# CHẶNG 4 — PHẦN IV. BẤT BIẾN VÒNG LẶP (`LOOP INVARIANT`) & 4 MẪU `while` THỰC CHIẾN

### 15. Bất biến Vòng lặp (*Loop Invariant*) & Chốt chặn an toàn (*Watchdog Cap*)

- **Loop Invariant (Bất biến vòng lặp)** nghe có vẻ hàn lâm nhưng trong làm game nó cực kỳ thực tế: đó là **một cam kết trạng thái luôn đúng trước khi vào vòng lặp, sau mỗi nhịp lặp, và ngay khi vừa thoát vòng lặp**.
  - Ví dụ trong chuyến thu thập của `Duplio`:
    `0 <= carriedTheiti && carriedTheiti <= kMaxCarry` **VÀ** `duplioHp >= 0`.
  - Nếu ở cuối mỗi nhịp lặp anh đều kiểm soát kẹp biên (*clamping*: không cho `carriedTheiti` vượt `kMaxCarry`, không cho `duplioHp` âm dưới `0`), thì dù vòng lặp chạy 1 nhịp hay 500 nhịp, bất biến này không bao giờ vỡ!
- **Mẹo kỹ thuật thực chiến trong Game Engine — Chốt chặn số bước tối đa (*Watchdog / Safety Step Cap*):**
  Khi viết các vòng lặp mô phỏng vật lý hoặc AI tìm đường tự động (không chờ bàn phím người chơi), các kỹ sư game thường kèm thêm một bộ đếm bảo hiểm `const int kMaxSimSteps{1000};` vào điều kiện `while (... && steps < kMaxSimSteps)` để đảm bảo dù công thức toán học có bug biên, game cũng chỉ ghi cảnh báo log chứ **không bao giờ đóng băng toàn bộ màn hình người chơi**!

---

### 16. Bốn mẫu `while` thực chiến trong *Prototype of Devourer*

#### Mẫu 1 — Nén mảnh `Theiti` vụn thành Tinh thể Lõi Hoàn chỉnh (Quy đổi tài nguyên chừng nào còn đủ nguyên liệu)
Mỗi Lõi `Theiti` hoàn chỉnh cần kết tinh từ `4` mảnh vụn (`kShardsPerCore = 4`). Dùng `while` để kết tinh liên tiếp cho tới khi số mảnh lẻ còn lại ít hơn `4`:
```cpp
int rawShards{14};
int completedCores{0};
const int kShardsPerCore{4};

while (rawShards >= kShardsPerCore) {
    rawShards -= kShardsPerCore;
    ++completedCores;
}
// Kết quả sau vòng lặp: completedCores == 3, rawShards dư lại == 2!
// (Đối chiếu nhanh: luôn tiến tới điểm dừng vì mỗi vòng rawShards giảm đi 4 > 0).
```

#### Mẫu 2 — Hồi phục Sinh học dần theo nhịp khi `Duplio` đứng trong vùng phủ sóng `MyceliumNode`
Mỗi nhịp hồi `6 HP` tốn `2` đơn vị sinh khối của hạch rễ, dừng ngay khi `Duplio` đầy máu **HOẶC** hạch rễ hết sinh khối:
```cpp
void HealDuplioInSafeZone(int currentHp, int maxHp, int nodeBiomass) {
    const int kHealPerTick{6};
    const int kBiomassCost{2};
    int tick{0};

    while (currentHp < maxHp && nodeBiomass >= kBiomassCost) {
        ++tick;
        nodeBiomass -= kBiomassCost;
        currentHp += kHealPerTick;
        if (currentHp > maxHp) {
            currentHp = maxHp; // Giữ bất biến currentHp <= maxHp
        }
        std::cout << "Tick #" << tick << " -> HP: " << currentHp
                  << "/" << maxHp << " (Biomass con: " << nodeBiomass << ")\n";
    }
}
```

#### Mẫu 3 — Hàm Tiện ích Độc lập: Hỏi Lặp Lại Cho Tới Khi Nhận Được Số Hợp Lệ (Hoặc `EOF`)
Thay vì viết lại khối `clear` + `ignore` ở nhiều nơi, anh có thể gói gọn một vòng lặp `while (true)` có **2 cửa `return` tường minh** vào một hàm nhập số chuyên trách (trả về số hợp lệ trong `[minVal, maxVal]`, hoặc trả về `-1` làm mã báo hiệu `EOF`):

```cpp
int PromptValidIntOrEof(std::string promptText, int minVal, int maxVal) {
    while (true) {
        std::cout << promptText;
        int value{};

        if (!(std::cin >> value)) {
            if (std::cin.eof()) {
                return -1; // Cửa thoát 1: Báo hiệu mất luồng EOF
            }
            std::cin.clear();
            std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
            std::cout << " -> Loi dinh dang: Hay nhap mot so nguyen!\n";
            continue;
        }

        std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');

        if (value < minVal || value > maxVal) {
            std::cout << " -> Ngoai mien: Chi nhap trong doan ["
                      << minVal << ".." << maxVal << "]!\n";
            continue;
        }

        return value; // Cửa thoát 2: Đã có số sạch 100% trong miền hợp lệ!
    }
}
```

> [!NOTE]
> **Góc nhìn phản biện về `while (true)`:** Trong một hàm ngắn làm nhiệm vụ duy nhất là *"đọc cho tới khi hợp lệ hoặc gặp EOF rồi `return` ngay"* như `PromptValidIntOrEof` ở trên, `while (true)` rất gọn và phổ biến trong C++ thực chiến vì cả 2 cửa thoát `return` đều lộ rõ ngay trước mắt. Ngược lại, ở vòng lặp Gameplay lớn dài hàng chục dòng trong `main()`, anh nên ưu tiên dùng **biến điều khiển có tên rõ nghĩa** như `while (!hasReturnedToNode && duplioHp > 0)` để nhìn ngay lên đỉnh vòng lặp là đọc thấu luật sinh tồn của game!

#### Mẫu 4 — Mô phỏng Đèn Pha `Invader` Quét Thu Hẹp Khoảng Cách Theo Nhịp
```cpp
int distanceToSearchlight{25}; // mét
const int kSweepSpeedPerSec{7};
int secondsSurvived{0};

while (distanceToSearchlight > 0) {
    ++secondsSurvived;
    distanceToSearchlight -= kSweepSpeedPerSec;
}
// Truy vết: 25 -> 18 -> 11 -> 4 -> -3 (dừng). secondsSurvived == 4 giây.
```

---

### 17. Kỷ luật Biến Tích Lũy (*Accumulator*) và Bộ Đếm Nhịp (*Turn Counter*)

Khi thống kê phiên chơi của `Duplio`, hãy chú ý **chỉ tăng bộ đếm nhịp chiến thuật (`++turnCount`) ở những hành động thực sự tiêu tốn lượt trong thế giới game**:
- Người chơi gõ sai chữ `"abc"` hoặc bấm số `9` ngoài menu → **KHÔNG tăng `turnCount`** và **KHÔNG trừ máu hao mòn**!
- Người chơi bấm `2` chỉ để mở xem túi sinh khối hiện tại → **KHÔNG tăng `turnCount`**!
- Chỉ khi người chơi thực hiện hành động thực chiến trong thế giới như `1` (*Thu thập mảnh `Theiti`*) mới tăng `++turnCount`! Đây là sự tinh tế phân biệt một game được thiết kế kỹ với một bài code làm cho có.

---

### 18. Giữ thân `while` gọn sạch bằng cách ủy quyền cho Hàm (Nối Bài 010–011)

Nếu mỗi nhánh `if (choice == 1)`, `else if (choice == 2)` bên trong `while` đều viết dài 25 dòng tính toán chi tiết, toàn bộ vòng lặp sẽ phình lên hơn 100 dòng khiến anh không còn nhìn thấy đỉnh và đáy vòng lặp trên cùng một màn hình.
- **Quy tắc trình bày sạch:** Thân `while` chỉ làm nhiệm vụ **điều phối luồng** (hiển thị lời nhắc → đọc & lọc lỗi nhập → gọi hàm xử lý từng hành động và nhận lại giá trị trạng thái mới).

#### ⏸️ Trạm tự kiểm Chặng 4 (30 giây)
1. Trong Mẫu 1 (`rawShards = 14`, `kShardsPerCore = 4`), nếu lập trình viên viết nhầm điều kiện thành `while (rawShards > kShardsPerCore)` (dùng `>` thay vì `>=`), điều gì bị sai khi `rawShards` ban đầu bằng `8`?
2. Tại sao người chơi gõ phím sai định dạng trong menu lại không nên bị tính tăng `++turnCount` hay bị trừ máu hao mòn của nhịp đó?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 4</summary>

1. Khi `rawShards = 8`: vòng 1 trừ `4` còn `4` (`completedCores = 1`). Lên kiểm tra `4 > 4` bị **`false`** nên dừng sớm! Người chơi còn đủ `4` mảnh để ghép Lõi thứ 2 nhưng bị bỏ sót mất (lỗi lệch biên *off-by-one* do thiếu dấu `=`).
2. Vì gõ sai phím là lỗi giao tiếp ở tầng UI/Input bên ngoài, chưa phải một hành động hợp lệ đã diễn ra trong thế giới gameplay; phạt máu hoặc mất lượt khi gõ nhầm phím sẽ phá vỡ tính công bằng và bất biến giao dịch của game.
</details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB: MENU TRẠM RỄ & VÒNG LẶP SINH TỒN BÓNG TỐI

> [!NOTE]
> Cả 2 chương trình Lab dưới đây đều là **100% Standard C++20**, đã biên dịch kiểm thử thực tế với cờ nghiêm ngặt `g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror` (0 lỗi, 0 cảnh báo) và chạy kiểm chứng qua các kịch bản nhập chữ, số ngoài miền, kẹp trần túi, tử trận, rút lui thành công và ngắt luồng `EOF` giữa chừng.

### 19A. Bản Lab 1 (Chuẩn đặc tả lộ trình Bài 014) — `Mycelium Outpost Menu Loop v0.1`

**Đặc tả yêu cầu:**
1. Vòng lặp menu 3 lựa chọn: **`1` — Thu thập mảnh `Theiti`**, **`2` — Xem túi sinh khối**, **`3` — Rút về `MyceliumNode` (Kết thúc)**.
2. Xác định rõ biến điều khiển vòng lặp (`bool isForaging{true}`) và **2 con đường kết thúc sạch**: người chơi chọn `3` (`isForaging = false`) hoặc cạn luồng đầu vào `EOF` (`break`).
3. Mọi đầu vào sai định dạng (`"hide"`, `"abc"`) hoặc số ngoài menu (`0`, `-2`, `9`) đều được thông báo rõ và quay lại menu mượt mà, tuyệt đối không làm kẹt chương trình hay hỏng số `Theiti` đã nhặt.

```cpp
#include <iostream>
#include <limits>
#include <string>

void DiscardRemainingLine() {
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
}

int HarvestTheitiStep(int currentTheiti, int maxCapacity) {
    if (currentTheiti >= maxCapacity) {
        std::cout << "-> [Tui day] Tui sinh khoi da dat tran ("
                  << currentTheiti << "/" << maxCapacity
                  << "). Hay chon [3] rut ve MyceliumNode!\n";
        return currentTheiti;
    }

    const int kBatchGain{3};
    int updatedTheiti{currentTheiti + kBatchGain};
    if (updatedTheiti > maxCapacity) {
        updatedTheiti = maxCapacity;
    }

    std::cout << "-> [Thu thap] Duplio nhat manh Theiti trong bong toi: "
              << currentTheiti << " -> " << updatedTheiti
              << "/" << maxCapacity << '\n';
    return updatedTheiti;
}

void PrintDuplioCargoStatus(int currentTheiti, int maxCapacity, int turnCount) {
    std::cout << "-> [Kho sinh hoc] Nhip #" << turnCount
              << " | Manh Theiti: " << currentTheiti
              << "/" << maxCapacity << '\n';
}

int main() {
    const int kMaxCapacity{10};
    int carriedTheiti{0};
    int turnCount{0};
    bool isForaging{true}; // Biến điều khiển vòng lặp chính

    std::cout << "=== MYCELIUM OUTPOST MENU LOOP v0.1 (POA14 - LAB 1) ===\n";

    while (isForaging) {
        std::cout << "\n[Menu] 1: Thu thap Theiti | 2: Xem tui sinh khoi | 3: Rut ve MyceliumNode\n";
        std::cout << "Chon hanh dong (1-3): ";

        int choice{};
        if (!(std::cin >> choice)) {
            if (std::cin.eof()) {
                std::cout << "\n-> [EOF] Mat tin hieu dieu khien! Ket thuc phien an toan.\n";
                break; // Con đường kết thúc sạch #2: Thoát ngay khi cạn luồng đầu vào
            }

            // Nhập chữ sai định dạng -> mở khóa + xả dòng rác + lặp lại menu
            std::cin.clear();
            DiscardRemainingLine();
            std::cout << "-> [Loi dinh dang] Vui long nhap so nguyen 1, 2 hoac 3!\n";
            continue;
        }

        DiscardRemainingLine();

        if (choice == 1) {
            ++turnCount;
            carriedTheiti = HarvestTheitiStep(carriedTheiti, kMaxCapacity);
        } else if (choice == 2) {
            PrintDuplioCargoStatus(carriedTheiti, kMaxCapacity, turnCount);
        } else if (choice == 3) {
            // Con đường kết thúc sạch #1: Người chơi chủ động rút về căn cứ
            std::cout << "-> [Rut lui] Duplio mang " << carriedTheiti
                      << " manh Theiti tro ve vung an toan MyceliumNode!\n";
            isForaging = false;
        } else {
            std::cout << "-> [Ngoai mien] Lua chon " << choice
                      << " khong ton tai (chi chon 1..3)!\n";
        }
    }

    std::cout << "\n=== TONG KET CHUYEN TRINH SAT ===\n";
    std::cout << "So nhip thu thap : " << turnCount << '\n';
    std::cout << "Theiti bao toan  : " << carriedTheiti << "/" << kMaxCapacity << '\n';
    return 0;
}
```

---

### 19B. Bản Lab 2 (Trải nghiệm Sinh tồn Bất đối xứng *Prototype of Devourer*) — `Duplio Night Foraging Survival v0.1`

Bản Lab 2 thể hiện trọn vẹn vòng lặp cảm xúc *Decision: Red Daze* × *Alien Shooter 2*:
- `Duplio` rời vùng rễ với `40 HP`. Mỗi nhịp mạo hiểm nhặt `4` mảnh `Theiti` ngoài bóng tối làm `Duplio` mất `15 HP` suy kiệt sinh học dưới áp lực tuần tra của `Invader`.
- Vòng lặp vận hành bằng điều kiện tiếp tục kép `while (!hasReturnedToNode && duplioHp > 0)`:
  - Nếu tham lam nhặt 3 nhịp liên tiếp (`40 -> 25 -> 10 -> 0 HP`), `Duplio` **tử trận ngay ngoài vùng tối**, nhưng đúng tinh thần Rogue-lite của *Prototype of Devourer*, mạng rễ thần kinh `MyceliumNode` vẫn kịp thu hồi `50%` số mảnh `Theiti` đã gom cho thế hệ bào tử sau!
  - Nếu biết điểm dừng ở `10 HP` và bấm `3` rút lui, `Duplio` sống sót đem về **100% số mảnh `Theiti`**!

```cpp
#include <iostream>
#include <limits>
#include <string>

void DiscardRemainingLine() {
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
}

int ClampToMax(int value, int maxValue) {
    if (value > maxValue) {
        return maxValue;
    }
    return value;
}

int ApplyOutsideRootDecay(int currentHp, int drainAmount) {
    int remainingHp{currentHp - drainAmount};
    if (remainingHp < 0) {
        remainingHp = 0;
    }
    return remainingHp;
}

int main() {
    const int kMaxCarry{12};
    const int kHarvestGain{4};
    const int kOutsideDecayDamage{15};

    int duplioHp{40};
    int carriedTheiti{0};
    int stepCount{0};
    bool hasReturnedToNode{false};
    bool wasSignalLost{false};

    std::cout << "=== DUPLIO NIGHT FORAGING SURVIVAL v0.1 (POA14 - LAB 2) ===\n";
    std::cout << "Canh bao: Moi nhip thu thap ngoai vung re MyceliumNode lam Duplio mat "
              << kOutsideDecayDamage << " HP!\n";

    // Điều kiện tiếp tục kết hợp (Bài 009): Chưa rút về VÀ Duplio vẫn còn sống
    while (!hasReturnedToNode && duplioHp > 0) {
        std::cout << "\n[HP: " << duplioHp << " | Theiti: " << carriedTheiti
                  << "/" << kMaxCarry << "] "
                  << "1: Mao hiem nhat Theiti | 2: Kiem tra trang thai | 3: Rut ve MyceliumNode: ";

        int action{};
        if (!(std::cin >> action)) {
            if (std::cin.eof()) {
                std::cout << "\n-> [EOF] Mat ket noi than kinh bao tu! Dung phien khan cap.\n";
                wasSignalLost = true;
                break;
            }

            std::cin.clear();
            DiscardRemainingLine();
            std::cout << "-> [Nhieu tin hieu] Chi nhap phim so 1, 2 hoac 3!\n";
            continue;
        }

        DiscardRemainingLine();

        if (action == 1) {
            ++stepCount;
            carriedTheiti = ClampToMax(carriedTheiti + kHarvestGain, kMaxCarry);
            duplioHp = ApplyOutsideRootDecay(duplioHp, kOutsideDecayDamage);

            std::cout << "-> [Nhip #" << stepCount << "] Nhat Theiti ngoai bong toi! "
                      << "Tui: " << carriedTheiti << "/" << kMaxCarry
                      << " | HP suy giam con: " << duplioHp << '\n';

            if (duplioHp == 0) {
                std::cout << "-> [Tu tran] Duplio kiet suc duoi ap luc den pha Invader!\n";
            }
        } else if (action == 2) {
            std::cout << "-> [Trang thai] Duplio HP: " << duplioHp
                      << " | Theiti: " << carriedTheiti << "/" << kMaxCarry
                      << " | Nhip da di: " << stepCount << '\n';
        } else if (action == 3) {
            hasReturnedToNode = true;
            std::cout << "-> [An toan] Duplio cham vung phu song MyceliumNode!\n";
        } else {
            std::cout << "-> [Ngoai mien] Khong co hanh dong #" << action << " (chon 1..3).\n";
        }
    }

    // Phân loại kết cục tại điểm hội tụ duy nhất sau khi thoát while
    std::string outcome{};
    int bankedTheiti{0};

    if (hasReturnedToNode) {
        outcome = "RUT LUI THANH CONG (Bao toan 100% Theiti)";
        bankedTheiti = carriedTheiti;
    } else if (duplioHp <= 0) {
        outcome = "DUPLIO TU TRAN (Mang re Mycelium thu hoi 50% Theiti)";
        bankedTheiti = carriedTheiti / 2;
    } else if (wasSignalLost) {
        outcome = "MAT TIN HIEU LUONG (EOF - Tam ngung phien)";
        bankedTheiti = carriedTheiti;
    }

    std::cout << "\n=== KET QUA PHIEN DIEU PHOI ===\n";
    std::cout << "Ket cuc          : " << outcome << '\n';
    std::cout << "Theiti tich luy  : " << bankedTheiti << " manh\n";
    return 0;
}
```

---

### 20. Giải phẫu Hợp đồng Vòng lặp & Hàm (`Loop & Function Contract`)

| Thành phần Hợp đồng (Lab 2) | Cam kết kỹ thuật |
| :--- | :--- |
| **Biến điều khiển vòng lặp** | Cặp trạng thái `hasReturnedToNode` (`bool`) và `duplioHp` (`int`) kết hợp qua `!hasReturnedToNode && duplioHp > 0`. |
| **3 Con đường kết thúc sạch** | **(1) Chủ động:** Nhập `3` → `hasReturnedToNode = true`; **(2) Sinh tồn:** `duplioHp` giảm về `0`; **(3) Hệ thống:** `std::cin.eof()` → `wasSignalLost = true` + `break`. |
| **Bất biến vòng lặp (*Invariants*)** | Ở đầu và cuối mọi nhịp lặp: `0 <= carriedTheiti <= 12`, `0 <= duplioHp <= 40`, `stepCount >= 0`, và luồng `std::cin` luôn ở trạng thái `good` trước khi bước vào nhịp đọc kế tiếp. |
| **Đảm bảo chống treo (*Termination*)** | Mọi nhánh lỗi nhập đều được dọn sạch dòng và hỏi lại (với người chơi tương tác) hoặc dừng ngay khi chạm đáy `EOF` (với file kịch bản hữu hạn). |

---

### 21. Ma trận Kiểm thử 9 Kịch bản Phiên Chơi (`Session Test Matrix` trên Lab 2)

| Mã ca | Chuỗi phím nhập qua các nhịp | Số nhịp thực chiến (`stepCount`) | Kết cục thoát vòng lặp | `bankedTheiti` cuối cùng | Bất biến kiểm chứng |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **T1** | `3` *(rút ngay từ đầu)* | `0` | Rút lui thành công | `0` | Thoát sạch ở nhịp đầu mà không tốn máu nào. |
| **T2** | `1` → `1` → `3` | `2` | Rút lui thành công (`HP = 10`) | **`8`** *(100% của 8)* | Cộng dồn trạng thái chuẩn qua nhiều nhịp và rút kịp trước khi hết máu. |
| **T3** | `1` → `1` → `1` *(tham lam)* | `3` | **`Duplio` tử trận (`HP = 0`)** | **`6`** *(50% của 12)* | Vòng lặp tự kết thúc ngay sau nhịp làm `duplioHp == 0`, không hỏi thêm nhịp thứ 4! |
| **T4** | `1` → `abc` → `1` → `3` | `2` | Rút lui thành công (`HP = 10`) | `8` | Gõ sai chữ giữa phiên không làm mất `4` mảnh ở nhịp 1, không trừ oan `15 HP`! |
| **T5** | `0` → `-5` → `99` → `3` | `0` | Rút lui thành công (`HP = 40`) | `0` | Các số ngoài menu `[1..3]` không kích hoạt nhầm hành động nào. |
| **T6** | `2` → `2` → `1` → `2` → `3` | `1` | Rút lui thành công (`HP = 25`) | `4` | Xem kho (`2`) nhiều lần không làm tăng `stepCount` và không hao máu. |
| **T7** | `1abc` → `3` | `1` | Rút lui thành công (`HP = 25`) | `4` | `DiscardRemainingLine()` dọn sạch đuôi `"abc"` nên nhịp gõ `3` sau đó không bị lỗi dây chuyền. |
| **T8** | `Ctrl+Z` + `Enter` ngay đầu phiên | `0` | Mất tín hiệu luồng (`EOF`) | `0` | Thoát sạch ngay lần đọc đầu, không rơi vào vòng lặp vô hạn. |
| **T9** | `1` → `Ctrl+Z` + `Enter` giữa phiên | `1` | Mất tín hiệu luồng (`EOF`) | `4` | Ngắt luồng giữa phiên vẫn chạy xuống bảng tổng kết bảo toàn tiến trình trước đó. |

---

### 22. Phím Cứu Hộ trên Windows Console & Checklist Kiểm Duyệt Vòng Lặp của AI

1. **Phím cứu hộ bắt buộc phải biết khi thực hành vòng lặp trên Visual Studio / Windows:**
   - Trong quá trình tự code thử, nếu lỡ tay viết sót điều kiện làm cửa sổ Console cuộn chữ điên cuồng không dừng, anh không cần tắt nóng cả Visual Studio — chỉ cần bấm vào cửa sổ Console đang chạy rồi nhấn tổ hợp **`Ctrl + C`** để hệ điều hành ngắt tiến trình ngay lập tức!
2. **4 câu hỏi soi nhanh khi AI sinh một vòng lặp `while`:**
   - *Biến nào giữ trạng thái tích lũy — nó có vô tình bị khai báo lại ở bên trong thân `while` không?*
   - *Điều kiện `while (A && B)` đã dùng đúng `&&` / `||` theo luật phủ định De Morgan chưa?*
   - *Nếu có `continue;`, mọi bước dọn stream / tiến biến đếm đã nằm **phía trên** dòng `continue;` chưa?*
   - *Nếu đầu vào đến từ file / ống `stdin` bị chạm `EOF`, vòng lặp có `break` thoát hẳn không hay lại lặp vô tận?*

---

# CHẶNG 6 — PHẦN VI & VII. BÀI TẬP TRUY VẾT, BẮT BUG TREO MÁY, AI CODE REVIEW & CHECKLIST

> [!IMPORTANT]
> Anh hãy tự nhẩm từng vòng lặp trong **Bài A → Bài H** như một trình gỡ lỗi bằng mắt trước khi bấm mở **🔑 Đáp án & Giải thích đối chiếu** ở cuối Phần VI nhé!

### Bài A. Truy vết từng nhịp vòng lặp `while` với `continue` và `break`
```cpp
#include <iostream>

int main() {
    int biomass{0};
    int pulse{0};

    while (pulse < 6) {
        ++pulse;

        if (pulse == 2 || pulse == 4) {
            continue;
        }
        if (pulse == 5) {
            break;
        }

        biomass += 10;
        std::cout << "Pulse " << pulse << " -> Biomass: " << biomass << '\n';
    }

    std::cout << "Final: pulse=" << pulse << ", biomass=" << biomass << '\n';
}
```
- **Yêu cầu:** Ghi ra chính xác tất cả các dòng in lên màn hình từ đầu đến cuối. Vì sao vòng lặp trên không bị treo vô hạn khi gặp `continue` ở `pulse == 2`?

---

### Bài B. Chẩn đoán 3 Ca Bệnh Vòng Lặp Vô Hạn
Mỗi đoạn code nhỏ dưới đây đều có nguy cơ treo máy (hoặc chạy sai nghiêm trọng). Hãy chỉ đích danh nguyên nhân và cách sửa cho từng đoạn:

- **Đoạn B1:**
  ```cpp
  int shards{10};
  while (shards > 0); {
      shards -= 2;
  }
  ```
- **Đoạn B2:**
  ```cpp
  int step{0};
  while (step < 4) {
      if (step == 1) {
          continue;
      }
      ++step;
  }
  ```
- **Đoạn B3:**
  ```cpp
  bool active{true};
  int turn{0};
  while (active) {
      ++turn;
      if (turn == 3) {
          bool active{false};
      }
  }
  ```

---

### Bài C. Bẫy Logic `||` vs `&&` ở Đỉnh Vòng Lặp (Nối Bài 009)
Một cá thể `Duplio` tiếp tục bò đi trinh sát chừng nào **chưa chạm đích (`distanceRemaining > 0`)** VÀ **vẫn còn năng lượng bào tử (`sporeEnergy > 0`)**. Một bạn viết như sau:
```cpp
int distanceRemaining{10};
int sporeEnergy{5};

while (distanceRemaining > 0 || sporeEnergy > 0) {
    distanceRemaining -= 4;
    sporeEnergy -= 5;
    std::cout << "Dist: " << distanceRemaining << " | Energy: " << sporeEnergy << '\n';
}
```
1. Hãy truy vết từng nhịp để xem đoạn code trên chạy mấy nhịp và in ra những dòng nào!
2. Ngay sau nhịp 1, `sporeEnergy` đã bằng `0` — tại sao vòng lặp vẫn không dừng lại ở đó? Sửa điều kiện `while` thế nào cho đúng luật?

---

### Bài D. Truy vết Lỗi Đặt Sai `Scope` Biến Tích Lũy Trong Thân `while`
```cpp
int step{0};
while (step < 3) {
    int totalTheiti{0};
    totalTheiti += 4;
    ++step;
    std::cout << "Step " << step << ": " << totalTheiti << '\n';
}
```
1. Ba dòng in ra màn hình là gì?
2. Nếu muốn sau dòng `}` của `while` in ra tổng `12` mảnh `Theiti` đã nhặt qua 3 nhịp, cần chuyển dòng nào ra đâu?

---

### Bài E. AI Code Review — Bắt 4 Lỗi Nghiêm Trọng Trong Menu Lặp Do AI Viết Vội
Giả sử anh nhờ AI viết menu trạm `MyceliumNode` (`1`: Hồi máu, `2`: Thoát), và AI sinh đoạn code sau:
```cpp
bool running{true};
int hp{20};

while (running) {
    std::cout << "1: Heal | 2: Exit -> ";
    int cmd{};
    if (!(std::cin >> cmd)) {
        std::cin.clear();
        std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
        std::cout << "Invalid number!\n";
        continue;
    }

    if (cmd == 1) {
        hp += 10;
        std::cout << "HP = " << hp << '\n';
    } else {
        running = false;
    }
}
```
Hãy soi ra **4 lỗi / lỗ hổng** trong đoạn code nhìn tưởng rất "sạch" này:
1. **Lỗi treo vô tận khi chạy với file test hoặc khi người chơi nhấn `Ctrl+Z` (`EOF`)!** (Truy vết xem chuyện gì xảy ra khi `std::cin` chạm `EOF` ở đoạn `if (!(std::cin >> cmd))` trên!).
2. **Lỗi nhánh `else` mặc định** (chuyện gì xảy ra khi người chơi bấm nhầm số `3` hoặc `9`?).
3. **Lỗi không kẹp trần `maxHp`** (người chơi bấm `1` một trăm lần thì `hp` lên `1020`!).
4. **Lỗi bỏ sót `ignore` ở nhánh đọc thành công** nếu người chơi gõ `"1abc"`.
Hãy viết lại bản chuẩn C++20 khắc phục đủ 4 điểm trên (với `kMaxHp = 50`).

---

### Bài F. Truy vết Phiên Chơi Thực Tế trên Bản Lab 2
Với mã nguồn **Bản Lab 2 (`Duplio Night Foraging Survival v0.1` ở Mục 19B)** (`duplioHp = 40`, `kMaxCarry = 12`, mỗi lần chọn `1` được `+4 Theiti` và `-15 HP`), hãy nhẩm kết quả cuối cùng (`stepCount`, `duplioHp`, `outcome`, `bankedTheiti`) cho chuỗi đầu vào sau:
`1` → `hide` → `2` → `1` → `9` → `1`

---

### Bài G. Nhiệm vụ Thực hành Đổi luật Sản phẩm (Hands-on trên Visual Studio)
Mở mã nguồn **Bản Lab 2 (Mục 19B)** trên Visual Studio và bổ sung lựa chọn chiến thuật thứ tư vào Menu:
1. Đổi bảng menu thành 4 lựa chọn:
   - `1`: Mạo hiểm nhặt `Theiti` (`+4 Theiti`, `-15 HP`)
   - `2`: **Hấp thụ `1` mảnh `Theiti` khẩn cấp để hồi máu tại chỗ** (nếu `carriedTheiti >= 1` và `duplioHp < 40`, trừ `1` mảnh `Theiti` đang mang để hồi lại `+10 HP`, kẹp trần không vượt quá `40 HP`; nếu chưa có mảnh `Theiti` nào hoặc máu đã đầy `40`, báo từ chối và không tốn lượt!)
   - `3`: Kiểm tra trạng thái
   - `4`: Rút về `MyceliumNode`
2. Thử nghiệm chiến thuật mới: Nhặt 2 lần (`HP` còn `10`, `Theiti = 8`) → dùng lựa chọn `2` ăn `1` mảnh `Theiti` hồi máu lên `20 HP` (`Theiti` còn `7`) → nhặt thêm 1 lần nữa (`HP` còn `5`, `Theiti = 11`) → bấm `4` rút về an toàn với **`11` mảnh `Theiti`** (nhiều hơn mức tối đa `8` mảnh của chiến thuật cũ mà vẫn không chết!).

---

### Bài H. Câu hỏi Tư duy Sâu: Kiểm tra ở Đỉnh `while` vs Hậu quả trong Cùng Nhịp
Trong một vòng lặp có điều kiện `while (duplioHp > 0)`:
```cpp
while (duplioHp > 0) {
    duplioHp -= invaderLaserDamage; // Giả sử tại đây duplioHp tụt xuống 0!
    carriedTheiti += 4;             // Dòng này CÓ CHẠY KHÔNG trong nhịp đó?
}
```
1. Khi `duplioHp` vừa tụt xuống `0` ở dòng đầu tiên, dòng `carriedTheiti += 4;` ngay bên dưới có vẫn được thực thi trong nhịp đó không?
2. Theo góc nhìn thiết kế luật game (*Game Rules Design*), sự khác biệt giữa việc **"cho nhặt nốt mảnh `Theiti` rồi gục ngã cuối nhịp"** (như Bản Lab 2, để mạng rễ thu hồi 50%) so với việc **"trúng đạn gục ngay trước khi chạm tay vào mảnh `Theiti`"** được điều khiển bằng cách sắp xếp thứ tự dòng lệnh hoặc `break` trong thân `while` như thế nào?

---

<details>
<summary>🔑 Mở Gợi ý & Đáp án đối chiếu toàn bộ Bài A → Bài H (Chỉ mở sau khi anh đã tự suy luận!)</summary>

#### Đáp án Bài A
- Các dòng in ra:
  - `Pulse 1 -> Biomass: 10`
  - `Pulse 3 -> Biomass: 20`
  - `Final: pulse=5, biomass=20`
- **Giải thích:** Vòng lặp không bị treo ở `pulse == 2` hay `4` vì câu lệnh `++pulse;` đã được đặt **ở ngay đầu thân vòng lặp (trước `continue`)**! Ở nhịp `pulse == 5`, gặp `break;` nên thoát thẳng ra ngoài trước khi cộng `biomass`.

#### Đáp án Bài B
- **Đoạn B1:** Thừa dấu chấm phẩy ma `;` ngay sau `while (shards > 0)` làm thân vòng lặp biến thành câu lệnh rỗng chạy vĩnh viễn với `shards == 10`. Sửa: xóa dấu `;` sau `)`.
- **Đoạn B2:** Khi `step == 1`, gặp `continue;` nhảy vọt lên đỉnh `while` trước khi chạy `++step;`, khiến `step` kẹt cứng mãi ở `1`. Sửa: đưa `++step;` lên trước khối `if` (hoặc tăng biến trước khi `continue`).
- **Đoạn B3:** *Shadowing*! Dòng `bool active{false};` tạo một biến `active` mới cục bộ trong khối `if` rồi hủy ngay, còn biến `active` của `while` bên ngoài mãi mãi là `true`. Sửa: bỏ từ khóa `bool`, viết `active = false;`.

#### Đáp án Bài C
1. Vòng lặp chạy **3 nhịp** thay vì 1 nhịp:
   - Nhịp 1: `Dist: 6 | Energy: 0` (kiểm tra `6 > 0 || 0 > 0` → `true`!)
   - Nhịp 2: `Dist: 2 | Energy: -5` (kiểm tra `2 > 0 || -5 > 0` → `true`!)
   - Nhịp 3: `Dist: -2 | Energy: -10` (kiểm tra `-2 > 0 || -10 > 0` → `false`, mới chịu dừng!)
2. Vì dùng sai toán tử `||` thay vì `&&`: năng lượng đã âm `-5` nhưng chỉ cần `distanceRemaining > 0` đúng là `||` vẫn cho chạy tiếp! Sửa chuẩn: `while (distanceRemaining > 0 && sporeEnergy > 0)`.

#### Đáp án Bài D
1. In ra: `Step 1: 4`, `Step 2: 4`, `Step 3: 4` (mỗi vòng tạo mới từ `0` rồi hủy).
2. Đưa dòng khai báo `int totalTheiti{0};` ra **phía trên (bên ngoài)** vòng lặp `while`, chỉ giữ `totalTheiti += 4;` ở bên trong thân vòng lặp.

#### Đáp án Bài E (AI Code Review)
1. **Bẫy lặp vô hạn trên `EOF`:** Khi chạm `EOF`, `!(std::cin >> cmd)` là `true`. Code không kiểm tra `std::cin.eof()` để `break`, mà lại gọi `std::cin.clear()` xóa cờ `eofbit`/`failbit`, rồi `continue` quay lên đọc lại luồng đã đóng → lại chạm `EOF` → lại `clear()` → **vòng lặp vô hạn in `"Invalid number!"` hàng triệu dòng!**
2. **Lỗi nhánh `else`:** Gõ nhầm số `3` hay `9` đều rơi vào `else` làm thoát mất phiên chơi (`running = false`)!
3. **Lỗi thiếu trần máu:** Không kẹp `hp` tối đa ở `kMaxHp`.
4. **Lỗi thiếu `ignore` sau khi đọc số thành công:** Nếu người chơi gõ `"1abc"`, vòng 1 nhận `1`, còn `"abc\n"` tràn sang vòng 2 gây báo lỗi giả ở vòng 2.
- **Bản sửa chuẩn C++20:**
  ```cpp
  const int kMaxHp{50};
  bool running{true};
  int hp{20};

  while (running) {
      std::cout << "1: Heal | 2: Exit -> ";
      int cmd{};
      if (!(std::cin >> cmd)) {
          if (std::cin.eof()) {
              std::cout << "\nEOF detected. Exiting safely.\n";
              break;
          }
          std::cin.clear();
          std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
          std::cout << "Invalid number!\n";
          continue;
      }

      std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');

      if (cmd == 1) {
          hp += 10;
          if (hp > kMaxHp) {
              hp = kMaxHp;
          }
          std::cout << "HP = " << hp << "/" << kMaxHp << '\n';
      } else if (cmd == 2) {
          running = false;
      } else {
          std::cout << "Out of range (choose 1 or 2)!\n";
      }
  }
  ```

#### Đáp án Bài F
- Gõ `1`: `stepCount = 1`, `carriedTheiti = 4`, `duplioHp = 25`.
- Gõ `hide`: báo nhiễu tín hiệu, `clear` + `ignore`, giữ nguyên `stepCount = 1`, `Theiti = 4`, `HP = 25`.
- Gõ `2`: in trạng thái hiện tại, không tốn nhịp.
- Gõ `1`: `stepCount = 2`, `carriedTheiti = 8`, `duplioHp = 10`.
- Gõ `9`: báo ngoài miền, giữ nguyên trạng thái.
- Gõ `1`: `stepCount = 3`, `carriedTheiti = 12`, `duplioHp = 0` → in thông báo tử trận → lên đỉnh `while` thấy `duplioHp > 0` là `false` nên **tự thoát vòng lặp ngay**!
- Kết quả cuối: `stepCount = 3`, `duplioHp = 0`, `outcome = "DUPLIO TU TRAN (Mang re Mycelium thu hoi 50% Theiti)"`, `bankedTheiti = 6`.

#### Đáp án Bài G (Nhánh hành động #2 gợi ý)
```cpp
} else if (action == 2) {
    const int kMaxDuplioHp{40};
    const int kEmergencyHeal{10};
    if (carriedTheiti < 1) {
        std::cout << "-> [Tu choi] Chua co manh Theiti nao trong tui de hap thu!\n";
    } else if (duplioHp >= kMaxDuplioHp) {
        std::cout << "-> [Tu choi] Mau Duplio da day (" << duplioHp << " HP)!\n";
    } else {
        --carriedTheiti;
        duplioHp = ClampToMax(duplioHp + kEmergencyHeal, kMaxDuplioHp);
        std::cout << "-> [Hap thu khan cap] Tieu hao 1 Theiti -> Duplio hoi phuc len "
                  << duplioHp << " HP (Tui con: " << carriedTheiti << ")!\n";
    }
}
```

#### Đáp án Bài H
1. **Có!** Vì `while` chỉ kiểm tra `duplioHp > 0` ở **đỉnh mỗi vòng lặp**, nó không tự động ngắt ở giữa thân vòng lặp.
2. Nếu luật game quy định *"bị bắn gục trên đường tới mỏ thì không nhặt được mảnh `Theiti` của nhịp đó"*, ta trừ máu trước rồi kiểm tra ngay:
   ```cpp
   duplioHp = ApplyOutsideRootDecay(duplioHp, kOutsideDecayDamage);
   if (duplioHp <= 0) {
       std::cout << "Duplio guc nga truoc khi cham toi manh Theiti!\n";
       break; // Ngắt ngay tại chỗ, không chạy dòng cộng carriedTheiti phía dưới!
   }
   carriedTheiti = ClampToMax(carriedTheiti + kHarvestGain, kMaxCarry);
   ```
   Hiểu rõ thứ tự từng dòng bên trong một nhịp lặp chính là bản chất của lập trình Gameplay Combat!
</details>

---

## PHẦN VII. TỔNG KẾT 6 NGUYÊN LÝ CỐT LÕI & CHECKLIST HOÀN THÀNH BÀI 014

### Sáu nguyên lý cốt lõi cần khắc sâu
1. **`while (condition)` là vòng lặp kiểm tra trước (*pre-test loop*):** nếu điều kiện sai ngay từ đầu thì chạy `0` lần; nhưng một khi đã vào thân vòng lặp thì sẽ chạy hết khối `{}` rồi mới quay lên kiểm tra lại (trừ khi gặp `break`, `continue`, hoặc `return`).
2. **Vị trí khai báo quyết định vòng đời dữ liệu:** biến tích lũy trạng thái (`duplioHp`, `carriedTheiti`, `turnCount`) phải khai báo **ngoài `while`**; biến tạm của từng nhịp (`choice`) khai báo **bên trong `while`**.
3. **Chuyển từ "Điều kiện Dừng" sang "Điều kiện Tiếp tục" luôn tuân theo Định luật phủ định De Morgan:** dừng khi `A || B` nghĩa là tiếp tục chừng nào `!A && !B`.
4. **Phân biệt sắc bén `break` và `continue`:** `break` cắt đứt hẳn vòng lặp; `continue` hủy phần còn lại của nhịp hiện tại để quay lên đỉnh vòng mới (luôn đảm bảo bước dọn luồng / tiến biến đếm nằm **trước** `continue`).
5. **Trong vòng lặp có đọc `std::cin`, chạm `EOF` bắt buộc phải thoát (`break`), tuyệt đối không `clear()` rồi lặp tiếp;** còn lỗi sai định dạng thì phải `clear()` → `ignore(..., '\n')` → `continue`.
6. **Tách rõ điểm hội tụ sau vòng lặp:** dùng các biến trạng thái để phân loại kết cục phiên chơi ở một nơi duy nhất phía sau dấu `}` của `while`.

### Checklist tự rà soát trước khi bước sang Bài 015 (`Vòng lặp for và quan sát bằng debugger`)
- [ ] Chỉ ra được đủ 3 trụ cột (Khởi tạo — Điều kiện tiếp tục — Cập nhật tiến tới điểm dừng) trong mọi vòng lặp `while`.
- [ ] Nhận diện và sửa được ngay 4 căn bệnh vòng lặp vô hạn (*shadowing* biến cờ, dấu `;` ma sau `while`, quên khôi phục `failbit`, và lặp lại trên `EOF`).
- [ ] Phân biệt được hành vi của `break`, `continue`, `return` và phép gán cờ `isRunning = false`.
- [ ] Hiểu và chạy trơn tru menu lặp có ít nhất 2 lối kết thúc sạch (lựa chọn thoát / hết máu / `EOF`).
- [ ] Hoàn thành tự truy vết và đối chiếu các bài tập ở Phần VI.
