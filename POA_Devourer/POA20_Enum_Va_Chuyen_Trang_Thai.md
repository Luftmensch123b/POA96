# PATH OF AWAKENING — BÀI 020: `ENUM` VÀ CHUYỂN TRẠNG THÁI
**Kiểu Liệt Kê Phạm Vi `enum class` · Câu lệnh Rẽ Nhánh `switch` & Kiểm Tra Vét Cạn · Tư duy Máy Trạng Thái Hữu Hạn (*FSM*: `Preparing` → `Exploring` → `Finished`) (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Phần 03 — Danh sách và mô hình dữ liệu (*Nền dùng được*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:** Bài 007 (`if / else if / else`, kiểm ngưỡng), Bài 009 (điều kiện kết hợp `&&`, `||`, `!` và diễn đạt luật hợp lệ), Bài 011 (`scope` khối `{}`), Bài 014 (vòng lặp `while` và kết thúc an toàn), Bài 019 (`struct` gom dữ liệu liên quan & trả gói kết quả từ hàm).
- **Đích cần đạt của Bài 020:**
  1. Hiểu bản chất của **các trạng thái loại trừ lẫn nhau (*mutually exclusive states*)** và cơ chế bộ nhớ dưới phần cứng của **`enum class`** — xóa sổ hoàn toàn thói quen dùng "rừng biến `bool` mâu thuẫn", con số ma thuật `int` hay chuỗi `std::string` dễ sai chính tả.
  2. Làm chủ câu lệnh rẽ nhánh **`switch`**, phòng tránh triệt để 2 cạm bẫy kinh điển (*quên `break;` gây trôi xuyên tầng* và *khai báo biến trong `case` không bọc `{}`*), đồng thời biết tận dụng cảnh báo kiểm tra vét cạn của trình biên dịch.
  3. Thiết kế và vẽ được **Máy Trạng Thái Hữu Hạn (*Finite State Machine — FSM*)** 3 trạng thái chuẩn (`Preparing` → `Exploring` → `Finished`) với đầy đủ: **Trạng thái hiện tại**, **Sự kiện/Lệnh**, và **Điều kiện bảo vệ chuyển đổi (*Transition Guard*)**.
  4. Bảo vệ tuyệt đối bất biến vàng của mọi hệ thống gameplay: **Hành động không hợp lệ với trạng thái hiện tại phải bị từ chối sạch sẽ — không tự ý đổi `state` và không làm rò rỉ thay đổi dữ liệu dở dang.**

> [!TIP]
> **Nhịp tự học gợi ý (Chia 6 Chặng × 15–25 phút):**
> Bài 020 là chiếc chìa khóa mở ra tư duy kiến trúc cốt lõi bậc nhất của lập trình game: từ vòng đời một lượt chơi (*Run Flow*), hành vi AI của lính tuần tra `Invader` (Bài 067), cho tới khóa nhận thưởng lặp khi kết thúc màn (Bài 076) đều đứng trên nền móng của bài học hôm nay!

---

## Bản đồ 6 Chặng Tự Học — Bài 020

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :--- | :--- |
| **Chặng 1** | **Phần I** | Trạng thái loại trừ nhau vs Rừng `bool` mâu thuẫn; giải phẫu bộ nhớ `enum class`, so sánh với `enum` C cũ & hàm đổi sang chữ | `01 – 05` | ~20 phút |
| **Chặng 2** | **Phần II** | Giải phẫu `switch`, bẫy trôi tầng (*fallthrough*), bẫy scope biến trong `case`, bàn cân `switch` vs `if` & kiểm tra vét cạn | `06 – 09` | ~20 phút |
| **Chặng 3** | **Phần III** | **Tư duy Máy Trạng Thái (*FSM*):** State · Event · Guard, sơ đồ `Preparing → Exploring → Finished` & Luật thép từ chối lệnh sai | `10 – 13` | ~20 phút |
| **Chặng 4** | **Phần IV** | 4 kịch bản thực chiến trong *Prototype of Devourer* (Tách Lý do kết thúc, Chuyển tự động khi HP=0, Guard kép, Biên giới nhập số) | `14 – 17` | ~20 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** 2 chương trình C++20 hoàn chỉnh (FSM Đèn pha `Invader` & Bộ điều phối chuyến đi `Duplio`), Contract & 10 ca biên | `18 – 21` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Hệ thống 8 bài tập vẽ bảng state, truy vết FSM, bắt lỗi `switch`, AI Code Review (có đáp án ẩn) & Checklist hoàn thành | `Bài A – H` | ~25 phút |

---

# CHẶNG 1 — PHẦN I. TRẠNG THÁI LOẠI TRỪ LẪN NHAU & GIẢI PHẪU `enum class` DƯỚI TẦNG BỘ NHỚ

### 01. Thảm họa "Rừng Biến `bool` Mâu Thuẫn" (*Boolean Soup*) và "Con Số Ma Thuật"

Hãy tiếp nối ngay câu hỏi tư duy ở cuối Bài 019: một chuyến trinh sát ban đêm của cá thể `Duplio` luôn đi qua **3 giai đoạn tách biệt**:
1. **Chuẩn bị tại Hạch Rễ (`Preparing`):** Đang đứng trong vùng an toàn sinh học của `MyceliumNode`, được phép nạp gói Gel hồi phục, chưa chạm trán kẻ địch.
2. **Thám hiểm ngoài bóng tối (`Exploring`):** Đã bước ra ngoài vùng rễ, chịu suy yếu sinh học, được phép nhặt mảnh `Theiti`, dùng Gel ẩn nấp hoặc rút lui về tổ.
3. **Đã kết thúc chuyến đi (`Finished`):** Đã rút về `MyceliumNode` an toàn hoặc đã ngã xuống trước đèn pha `Invader`; mọi hành động điều khiển cá thể này trong chuyến đi đều phải dừng lại.

Điểm mấu chốt về mặt logic là: **3 giai đoạn này LOẠI TRỪ LẪN NHAU (*Mutually Exclusive*)** — tại bất kỳ khoảnh khắc nào, chuyến đi chỉ được phép nằm ở **ĐÚNG MỘT** trong 3 giai đoạn trên, không thể "nửa nọ nửa kia", càng không thể "chẳng ở giai đoạn nào"!

Thế nhưng khi chưa có công cụ chuyên dụng, lập trình viên mới thường biểu diễn trạng thái bằng 3 cách đầy rủi ro sau:

| Cách biểu diễn thô sơ | Ví dụ khai báo trong `struct` | Tử huyệt chí mạng khi dự án lớn dần |
| :--- | :--- | :--- |
| **1. Rừng biến `bool` rời rạc** (*Boolean Soup*) | `bool isPreparing{true};`<br>`bool isExploring{false};`<br>`bool isFinished{false};` | 3 biến `bool` tạo ra `2 x 2 x 2 = 8` tổ hợp trong bộ nhớ, trong khi chỉ có `3` tổ hợp hợp lệ! Chỉ cần một chỗ gán `isFinished = true;` mà quên tắt `isExploring = false;` là sinh ra **"trạng thái ma"**: `Duplio` đã tử trận nhưng vẫn tiếp tục nhặt `Theiti` và bị trừ máu âm! |
| **2. Số nguyên ma thuật** (*Magic `int`*) | `int state{0};` *(0=chuẩn bị, 1=đi, 2=xong)* | Đọc `if (run.state == 1)` sau 2 tuần không ai nhớ `1` là gì; và tệ hơn, trình biên dịch hoàn toàn cho phép gán nhầm `run.state = 99;` hoặc `run.state = -3;` mà không báo một lời cảnh báo! |
| **3. Chuỗi văn bản tự do** (`std::string`) | `std::string state{"Preparing"};` | Tốn từ `24–32` byte khung chuỗi (và có thể cấp phát *Heap*), so sánh từng ký tự chậm chạp, và nguy hiểm nhất: gõ sai 1 chữ hoa/thường `if (run.state == "exploring")` vẫn biên dịch ngon lành nhưng nhánh điều kiện âm thầm sai vĩnh viễn! |

Chúng ta cần một kiểu dữ liệu hội tụ cả **3 phẩm chất hoàn hảo**:
1. **Đọc sáng rõ bằng tên chữ tiếng Anh đúng nghiệp vụ** (không phải đoán mò số `0, 1, 2`);
2. **Tại mỗi thời điểm chỉ chứa được đúng 1 giá trị hợp lệ duy nhất** trong tập danh sách đã khóa chặt ngay lúc biên dịch (gõ sai tên 1 ký tự là báo lỗi đỏ ngay!);
3. **Dưới phần cứng nhẹ và nhanh y hệt một con số nguyên `int`!**

Công cụ sinh ra để làm chính xác nhiệm vụ đó trong C++ hiện đại là **`enum class`** (*Scoped Enumeration* — Kiểu liệt kê có phạm vi chặt chẽ).

---

### 02. Cú pháp Khai báo `enum class` Chuẩn C++20 & Nhúng vào `struct`

Để định nghĩa một tập hợp hữu hạn các hằng trạng thái loại trừ lẫn nhau, anh viết từ khóa **`enum class`** theo sau là tên kiểu (`PascalCase`), danh sách các giá trị liệt kê (*enumerators*) cách nhau bởi dấu phẩy `,`, và **kết thúc bằng dấu chấm phẩy `;`** (giống hệt quy tắc kết thúc `struct` ở Bài 019!):

```cpp
// Định nghĩa kiểu liệt kê gồm đúng 3 trạng thái loại trừ lẫn nhau
enum class ExpeditionState {
    Preparing,
    Exploring,
    Finished
}; // <--- NHỚ DẤU CHẤM PHẨY KẾT THÚC ĐỊNH NGHĨA KIỂU!
```

Khi đã định nghĩa xong khuôn kiểu `ExpeditionState`, anh sử dụng nó tự nhiên như mọi kiểu dữ liệu chuẩn trong C++20:

```cpp
// 1. Tạo biến độc lập với khởi tạo {} và toán tử phạm vi ::
ExpeditionState currentPhase{ExpeditionState::Preparing};

// 2. So sánh trực tiếp bằng == và != (Hợp lệ 100% và cực nhanh!)
if (currentPhase == ExpeditionState::Preparing) {
    // Đang ở trong vùng an toàn của MyceliumNode
}

// 3. Nhúng làm thành viên có giá trị mặc định an toàn bên trong struct (Bài 019)
struct DuplioExpedition {
    std::string duplioCode{"DUP-11"};
    ExpeditionState state{ExpeditionState::Preparing}; // Mặc định luôn khởi đầu ở Preparing!
    int hp{40};
};
```

> **Quy tắc gọi tên bắt buộc có `TênKiểu::TênTrạngThái`:**
> Với `enum class`, anh **luôn luôn** phải viết đầy đủ cả họ lẫn tên qua toán tử phạm vi hai dấu hai chấm `::` (ví dụ `ExpeditionState::Exploring`). Nếu viết trơ trọi `Exploring`, trình biên dịch sẽ từ chối ngay vì tên `Exploring` được gói kín an toàn bên trong phạm vi của `ExpeditionState`!

---

### 03. Giải phẫu Bản chất Bộ nhớ Dưới Phần Cứng của `enum class`

Nhiều người mới thấy `ExpeditionState::Preparing` dài tới hai chục chữ cái thì lo lắng: *"Liệu lưu nó trong RAM có tốn bộ nhớ chuỗi như `std::string` không?"*

Câu trả lời là: **HOÀN TOÀN KHÔNG! Tốn `0` byte chuỗi!**
- Những cái tên chữ `Preparing`, `Exploring`, `Finished` **chỉ tồn tại trong mã nguồn lúc biên dịch** để con người đọc hiểu và trình biên dịch kiểm tra kiểu (cùng công cụ Debugger hiển thị cho anh xem).
- Ngay khi trình biên dịch xuất ra mã máy, nó tự động ánh xạ từng tên theo thứ tự từ trên xuống dưới thành các **hằng số nguyên liên tiếp bắt đầu từ `0`**:
  - `ExpeditionState::Preparing` → mã máy lưu số **`0`**
  - `ExpeditionState::Exploring` → mã máy lưu số **`1`**
  - `ExpeditionState::Finished`  → mã máy lưu số **`2`**
- Mặc định trong C++, kiểu nguyên nằm dưới nền (*underlying type*) của mọi `enum class` chính là **`int` (`4` byte trên Stack)**. Vì vậy:
  - `sizeof(ExpeditionState)` bằng đúng **`4` byte**!
  - Phép gán `run.state = ExpeditionState::Exploring;` hay phép so sánh `run.state == ExpeditionState::Finished` thực chất chỉ là **1 lệnh CPU duy nhất** ghi/so sánh thanh ghi số nguyên `4` byte — tốc độ đạt mức tối đa của phần cứng!

```
Trong mã nguồn C++20 của anh:          Dưới thanh ghi / ô nhớ Stack (4 bytes):
┌─────────────────────────────┐        ┌──────────────────────────────────────┐
│ ExpeditionState::Preparing  │  ===>  │  0x00 0x00 0x00 0x00   (số nguyên 0) │
│ ExpeditionState::Exploring  │  ===>  │  0x01 0x00 0x00 0x00   (số nguyên 1) │
│ ExpeditionState::Finished   │  ===>  │  0x02 0x00 0x00 0x00   (số nguyên 2) │
└─────────────────────────────┘        └──────────────────────────────────────┘
```

*(Mở rộng nhận biết nhẹ: Sau này khi tối ưu mạng hoặc hàng vạn hạt bào tử cần gói gọn trạng thái vào đúng `1` byte thay vì `4` byte, C++ cho phép ghi rõ kiểu nguyên nền phía sau dấu hai chấm đơn như `enum class SporePhase : unsigned char { ... };`. Còn ở mọi bài toán logic thông thường, để mặc định không ghi gì — tức nền `int` `4` byte — là chuẩn mực và tự nhiên nhất!)*

---

### 04. Vì sao Luôn Dùng `enum class` Thay Cho `enum` Kiểu C Cổ Điển?

Trong các giáo trình C++ cũ trước chuẩn C++11, anh sẽ bắt gặp từ khóa `enum` đứng một mình (không có chữ `class` đi kèm — gọi là *unscoped enum*). Trong C++ hiện đại (C++17/C++20 và *C++ Core Guidelines Enum.3*), chúng ta **luôn ưu tiên `enum class`** vì `enum` cổ điển mắc 2 lỗ hổng thiết kế rất nguy hiểm:

| Tiêu chí đối chiếu | `enum` cổ điển (Kiểu C — ❌ Tránh dùng mới) | `enum class` hiện đại (Chuẩn C++11/20 — ✅ Chuẩn mực) |
| :--- | :--- | :--- |
| **1. Đụng độ tên (*Name Collision*)** | Tung toàn bộ tên phần tử ra không gian bên ngoài! Nếu khai báo `enum NodeState { Dormant, Active };` và `enum LightMode { Dormant, Sweeping };` ở cùng phạm vi → **LỖI BIÊN DỊCH trùng tên `Dormant`**! | Gói kín tên trong phạm vi riêng: `NodeState::Dormant` và `LightMode::Dormant` sống chung hòa bình 100%, không bao giờ đụng độ! |
| **2. Tự động biến thành số `int` (*Implicit Conversion*)** | Cho phép cộng nhầm `Dormant + 50`, gán thẳng vào biến `int hp = Active;`, thậm chí **so sánh nhầm 2 enum khác hẳn bản chất** `if (nodeState == lightMode)` mà vẫn chạy trót lọt! | **Khóa chặt kiểu (*Strongly Typed*)**: Cấm cộng trừ số học vô nghĩa, cấm tự ép thành `int`, cấm tuyệt đối so sánh `nodeState == lightMode` (bắt lỗi ngay lúc biên dịch!). |

---

### 05. Đổi `enum class` Sang Chuỗi Hiển Thị (`StateToText`) & Chặn Rác Khi Đổi Từ Số Nhập

Vì `enum class` khóa chặt không cho tự động ép kiểu ngầm sang `int`, nên nếu anh viết thẳng:
```cpp
ExpeditionState st{ExpeditionState::Exploring};
// ❌ LỖI BIÊN DỊCH: std::cout không biết phải in st ra con số 1 hay chữ "Exploring"!
// std::cout << st;
```
Đây không phải sự bất tiện, mà là **sự bảo vệ cố ý**: người chơi trên màn hình HUD của *Prototype of Devourer* không bao giờ muốn nhìn thấy dòng chữ vô hồn `Trang thai: 1`! Thay vào đó, anh viết một hàm tự do nhỏ gọn chuyên trách đổi `enum class` sang chuỗi hiển thị thân thiện (ta sẽ xem cú pháp `switch` tối ưu ngay ở Chặng 2, hoặc hình dung logic ánh xạ như sau):

```cpp
std::string StateToText(ExpeditionState state) {
    if (state == ExpeditionState::Preparing) {
        return "PREPARING (Chuan bi tai Hach Re)";
    }
    if (state == ExpeditionState::Exploring) {
        return "EXPLORING (Tham hiem ngoai bong toi)";
    }
    return "FINISHED (Chuyen di da khep lai)";
}
```

> [!CAUTION]
> **Cấm ép kiểu mù quáng `static_cast<ExpeditionState>(userNumber)` từ bàn phím!**
> Dù C++ cho phép dùng `static_cast<int>(st)` để xem mã số nguyên bên dưới khi cần ghi file nhị phân, anh **tuyệt đối không được** lấy thẳng con số người chơi vừa gõ `int x` rồi ép mù quáng `static_cast<ExpeditionState>(x)`! Nếu người chơi gõ `x = 99`, phép `static_cast` sẽ nhét con số rác `99` vào bên trong biến `ExpeditionState` — tạo ra một giá trị "ngoài danh sách liệt kê" làm hỏng toàn bộ logic rẽ nhánh phía sau! Luôn kiểm tra số nhập bằng `switch` hoặc `if` rõ ràng rồi mới gán hằng `ExpeditionState::...` tương ứng.

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> Cho hai định nghĩa sau trong cùng một file `.cpp`:
> ```cpp
> enum class DuplioMood { Calm, Panicked };
> enum class InvaderAlert { Calm, Hunting };
> ```
> 1. Hai dòng định nghĩa trên cùng chứa tên `Calm` thì có bị lỗi trùng tên không?
> 2. Biểu thức `if (DuplioMood::Calm == InvaderAlert::Calm)` sẽ in ra đúng, in ra sai, hay **báo lỗi biên dịch**?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> 1. **KHÔNG hề trùng tên!** Vì là `enum class`, mỗi chữ `Calm` nằm gọn trong phạm vi riêng (`DuplioMood::Calm` và `InvaderAlert::Calm`).
> 2. **Báo lỗi biên dịch ngay lập tức!** Dù cả hai đều được biểu diễn bằng số nguyên `0` dưới phần cứng, `enum class` có kiểm tra kiểu mạnh nên ngăn chặn triệt để lỗi so sánh "tâm trạng bào tử" với "mức báo động kẻ xâm lược"!
> </details>

---

# CHẶNG 2 — PHẦN II. CÂU LỆNH RẼ NHÁNH `switch` — CƠ CHẾ, 2 CẠM BẪY KINH ĐIỂN & VŨ KHÍ KIỂM TRA VÉT CẠN

### 06. Giải phẫu Luồng Chạy của Câu Lệnh `switch`

Khi cần rẽ nhánh dựa trên các giá trị rời rạc của **một biến `enum class` duy nhất** (hoặc một số nguyên `int` / ký tự `char` như phím chọn menu), C++ cung cấp câu lệnh **`switch`** gọn gàng và có khả năng kiểm lỗi biên dịch mạnh hơn hẳn chuỗi `if / else if` dài dòng:

```cpp
switch (expedition.state) {
    case ExpeditionState::Preparing:
        std::cout << "Dang duong suc trong vung re MyceliumNode.\n";
        break; // <--- CỬA THOÁT KHỎI KHỐI SWITCH!

    case ExpeditionState::Exploring:
        std::cout << "Dang luon lach duoi bong dem ngoai vung re.\n";
        break;

    case ExpeditionState::Finished:
        std::cout << "Chuyen trinh sat da khep lai.\n";
        break;
}
```

**Cơ chế hoạt động dưới luồng điều khiển:**
1. Máy tính giá trị biểu thức trong ngoặc đơn `switch (expedition.state)` **đúng 1 lần duy nhất**.
2. Nhảy thẳng tới nhãn `case` có hằng số khớp với giá trị đó (trình biên dịch thường tối ưu thành bảng nhảy *jump table* cực nhanh).
3. Thực thi các câu lệnh bên dưới nhãn `case` đó cho tới khi gặp câu lệnh **`break;`** (thoát ra sau ngoặc đóng `}` của `switch`) hoặc **`return ...;`** (thoát luôn khỏi hàm hiện tại).
4. Nếu có viết thêm nhánh **`default:`**, máy sẽ nhảy vào `default:` khi không có bất kỳ nhãn `case` nào bên trên khớp giá trị.

> **Giới hạn kiểu dữ liệu bắt buộc phải nhớ của `switch`:**
> Trong C++, biểu thức trong `switch (...)` và các nhãn `case ...:` **CHỈ chấp nhận kiểu liệt kê (`enum class`, `enum`) hoặc kiểu nguyên / ký tự (`int`, `char`, `long`...) và nhãn `case` phải là hằng số biết ngay lúc biên dịch**.
> Anh **KHÔNG THỂ** viết `switch (itemId)` với `std::string itemId`, và cũng **KHÔNG THỂ** viết `case (hp < 20):` trong `switch` — những bài toán chuỗi và khoảng giá trị đó thuộc về lãnh địa của `if / else if` (Bài 007)!

---

### 07. Cạm Bẫy Kinh Điển Số 1 của `switch`: Quên `break;` Gây "Trôi Xuyên Tầng" (*Accidental Fallthrough*)!

Đây là con bug khét tiếng nhất lịch sử ngôn ngữ C và C++ mà ai học `switch` cũng phải nhìn tận mắt một lần để không bao giờ mắc phải!

Khác với `if / else if` (chạy xong khối `{}` của nhánh đúng là tự động đi ra ngoài), các nhãn `case ...:` trong `switch` **chỉ là những tấm biển chỉ đường đặt dọc một hành lang thông suốt**, không phải những bức tường ngăn phòng! Nếu anh quên đặt lệnh `break;` (hoặc `return;`) ở cuối một nhánh `case`, CPU sẽ **cứ thế tuột thẳng xuống thực thi luôn câu lệnh của nhánh `case` nằm ngay bên dưới nó** mà chẳng thèm kiểm tra xem nhãn dưới có khớp hay không!

Hãy truy vết tai nạn kinh hoàng dưới đây khi `state` đang là `Preparing`:
```cpp
// ❌ BUG CHẾT NGƯỜI: Quên break; ở các nhánh case!
switch (state) {
    case ExpeditionState::Preparing:
        hp += 5; // 1. Khớp Preparing -> Hồi +5 HP... NHƯNG QUÊN break;!
    case ExpeditionState::Exploring:
        hp -= 8; // 2. TRÔI XUYÊN TẦNG xuống chạy luôn dòng này -> Tự dưng mất -8 HP! QUÊN break; tiếp!
    case ExpeditionState::Finished:
        std::cout << "Ket thuc!\n"; // 3. TRÔI TIẾP xuống in luôn "Ket thuc!"!
}
```

| Nhánh `case` | Giá trị `state` thật | Có chạy dòng lệnh trong nhánh không? | Biến `hp` (ban đầu `35`) | Nguyên nhân cơ chế |
| :--- | :--- | :--- | :--- | :--- |
| `case Preparing:` | `Preparing` | **CÓ** (khớp nhãn) | `35 + 5 = 40` | Điểm nhảy vào hợp lệ. |
| `case Exploring:` | Vẫn là `Preparing`! | **CÓ (Chạy oan!)** | `40 - 8 = 32` | Không có `break;` chắn cuối nhánh trên nên CPU tuột thẳng xuống! |
| `case Finished:` | Vẫn là `Preparing`! | **CÓ (Chạy oan!)** | `32` (in `"Ket thuc!"`) | Tiếp tục tuột thẳng xuống cho tới hết `switch`! |

> [!TIP]
> **Hai trường hợp hợp lệ duy nhất không có `break;` ở cuối `case`:**
> 1. Nhánh `case` đó đã kết thúc bằng lệnh **`return ...;`** (vì `return` đã thoát hẳn khỏi hàm nên viết thêm `break;` phía sau `return` là thừa).
> 2. Anh **chủ đích gom nhiều nhãn `case` rỗng xếp chồng sát nhau** vì chúng chia sẻ chung một cách xử lý y hệt nhau (rất hữu ích trong FSM khi từ chối một nhóm lệnh không hợp lệ!):
>    ```cpp
>    // ✅ Hợp lệ & rất sạch: Ba lệnh này khi đang ở Preparing đều bị từ chối giống hệt nhau!
>    case RunAction::ForageTheiti:
>    case RunAction::UseGelAndHide:
>    case RunAction::RetreatToNode:
>        std::cout << "[Tu choi] Chua roi Hach Re!\n";
>        break;
>    ```
>    *(Với GCC `-Wextra` / Visual Studio hiện đại, nếu một nhánh `case` đã có câu lệnh bên trong mà lại cố tình không `break;` để trôi xuống dưới, trình biên dịch sẽ lập tức bật cảnh báo `-Wimplicit-fallthrough` bắt lỗi giúp anh!)*

---

### 08. Cạm Bẫy Số 2 của `switch`: Khai Báo Biến Mới Trong `case` Không Bọc Khối `{ ... }`

Khi xử lý logic phức tạp bên trong một nhánh `case`, anh thường muốn tạo thêm biến tạm `const int damage{...};`. Nếu viết trần không có cặp ngoặc nhọn `{ ... }`:
```cpp
switch (action) {
    case RunAction::ForageTheiti:
        const int damage{8}; // ❌ LỖI BIÊN DỊCH: crosses initialization of 'const int damage'!
        hp -= damage;
        break;
    case RunAction::RetreatToNode:
        break;
}
```
**Vì sao trình biên dịch cấm điều này?**
Hãy nhớ lại kiến thức `Scope` ở **Bài 011**: toàn bộ cặp `{ ... }` lớn của `switch` là **một phạm vi chung duy nhất**. Nếu biến `damage` được khai báo trần ở `case ForageTheiti`, phạm vi tên của `damage` kéo dài xuống tận `case RetreatToNode` bên dưới; thế nhưng khi `action == RetreatToNode`, CPU lại nhảy cóc qua dòng khởi tạo `const int damage{8}`! C++ tuyệt đối cấm nhảy cóc qua dòng khởi tạo biến trong cùng một scope.

**Cách hóa giải đẹp và chuẩn kỷ luật 100%:** Bất cứ khi nào nhánh `case` có khai báo biến cục bộ (hoặc dài hơn 2 dòng), hãy **bọc thân nhánh `case` vào một cặp ngoặc nhọn `{ ... }` riêng**:
```cpp
switch (action) {
    case RunAction::ForageTheiti: { // <-- Mở scope cục bộ riêng cho nhánh này!
        const int damage{8};        // Sống và hủy gọn gàng ngay trong cặp {} này!
        hp -= damage;
        break;
    }
    case RunAction::RetreatToNode: {
        break;
    }
}
```

---

### 09. Bàn Cân `switch` vs `if / else if` & Vũ Khí "Kiểm Tra Vét Cạn" (*Exhaustive Switch*)

Khi nào ta dùng `switch`, khi nào ta giữ `if / else if` (Bài 007 & 009)?

| Tình huống kiểm tra điều kiện | Công cụ tối ưu | Lý do kỹ thuật |
| :--- | :--- | :--- |
| Rẽ nhánh theo **mọi trạng thái của 1 biến `enum class`** | **`switch`** | Cấu trúc phẳng, rõ ràng và kích hoạt được **Kiểm tra vét cạn của trình biên dịch**! |
| Rẽ nhánh theo **mã lệnh menu số nguyên** (`0, 1, 2, 3...`) | **`switch`** (kèm `default:`) | Gom gọn các mã lệnh hợp lệ, nhánh `default:` bắt trọn mọi số ngoài miền! |
| Kiểm tra **khoảng giá trị / ngưỡng** (`hp < 20`, `weight > maxW`) | **`if / else if`** | `switch` chuẩn không so sánh được bất đẳng thức `<`, `<=`, `>`, `>=`. |
| Điều kiện **kết hợp nhiều biến** (`hp > 0 && gelCount >= 1`) hoặc so sánh **`std::string`** | **`if / else if`** | Cần toán tử logic `&&`, `||`, `!` (Bài 009) và phép `==` của đối tượng chuỗi. |

#### Bí quyết Thực Chiến C++: Biến Trình Biên Dịch Thành "Vệ Sĩ Canh Sót Trạng Thái"!
Giả sử hôm nay game có 3 trạng thái `Preparing`, `Exploring`, `Finished`, và anh viết hàm `StateToBadge(ExpeditionState state)` như sau:
```cpp
std::string StateToBadge(ExpeditionState state) {
    switch (state) {
        case ExpeditionState::Preparing:
            return "PREPARING";
        case ExpeditionState::Exploring:
            return "EXPLORING";
        case ExpeditionState::Finished:
            return "FINISHED";
    } // <-- CHỦ ĐÍCH KHÔNG VIẾT default: Ở BÊN TRONG SWITCH!
    return "UNKNOWN"; // Dòng dự phòng đặt BÊN NGOÀI switch
}
```
Hãy xem điều kỳ diệu xảy ra vào tuần sau, khi anh mở rộng game thêm trạng thái thứ 4 `Evacuating` vào `enum class ExpeditionState`:
- Nếu trong `switch` anh lỡ viết `default: return "UNKNOWN";`, trình biên dịch sẽ nghĩ *"À, mọi trạng thái mới đã có `default:` lo rồi"* nên **im lặng hoàn toàn** — đến lúc vào game trạng thái mới hiện chữ `"UNKNOWN"` lỗi ngầm!
- Nhưng khi anh **không đặt `default:` bên trong `switch` trên biến `enum class`** và bật cờ `-Wall` (hoặc cảnh báo mức W4 trên Visual Studio), ngay giây phút anh bấm Build sau khi thêm `Evacuating`, trình biên dịch lập tức chỉ điểm chính xác từng hàm một:
  > `warning: enumeration value 'Evacuating' not handled in switch [-Wswitch]`
- Anh không bao giờ phải lục tìm bằng mắt thường xem toàn bộ dự án có bao nhiêu chỗ cần cập nhật khi thêm trạng thái mới — **trình biên dịch tìm giúp anh chính xác 100%!** *(Ngược lại, khi `switch` trên một biến `int` thô từ bàn phím người dùng như `switch (input.choice)`, ta **bắt buộc phải có `default:`** vì `int` có hàng tỷ số ngoài các phím menu `1..5`!).*

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Truy vết nhanh đoạn code sau khi gọi với `mode = LightMode::Sweeping`:
> ```cpp
> enum class LightMode { Off, Sweeping, Locked };
> int drain{0};
> switch (mode) {
>     case LightMode::Off:
>         drain = 0;
>         break;
>     case LightMode::Sweeping:
>         drain = 5;
>     case LightMode::Locked:
>         drain += 12;
>         break;
> }
> ```
> Kết thúc khối `switch`, biến `drain` mang giá trị bao nhiêu và lỗi nằm ở đâu?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> Biến `drain` mang giá trị **`17`** (chứ không phải `5`!) vì cuối nhánh `case LightMode::Sweeping:` bị **quên lệnh `break;`**, làm luồng chạy trôi xuyên tầng (*fallthrough*) xuống thực hiện luôn cả dòng `drain += 12;` của nhánh `Locked`!
> </details>

---

# CHẶNG 3 — PHẦN III. TƯ DUY MÁY TRẠNG THÁI HỮU HẠN (*FINITE STATE MACHINE — FSM*): STATE · EVENT · GUARD · BẤT BIẾN TỪ CHỐI

### 10. Bốn Viên Gạch Cấu Thành Mọi Máy Trạng Thái (*FSM*) Trong Game

Có `enum class` và `switch` trong tay mới chỉ là có "gạch và vữa". Để xây thành hệ thống điều khiển chuyến đi không bao giờ loạn logic, chúng ta tổ chức chúng thành mô hình **Máy Trạng Thái Hữu Hạn (*Finite State Machine — viết tắt là FSM*)**.

Nghe tên học thuật nhưng bản chất của FSM xoay quanh đúng **4 khái niệm cực kỳ đời thường**:
1. **Tập trạng thái hữu hạn (*States*):** Danh sách kín các trạng thái mà thực thể có thể mang, tại mỗi thời điểm chỉ ở đúng 1 trạng thái (`ExpeditionState`: `Preparing`, `Exploring`, `Finished`).
2. **Sự kiện / Hành động kích hoạt (*Events / Actions*):** Tín hiệu tác động vào hệ thống đòi thực hiện một việc gì đó (`RunAction`: `PackSporeGel`, `StepIntoDarkness`, `ForageTheiti`, `UseGelAndHide`, `RetreatToNode`).
3. **Điều kiện bảo vệ (*Transition Guard* — ứng dụng Bài 007 & 009):** Điều kiện logic bắt buộc phải thỏa mãn thì hành động hoặc bước chuyển mới được phép diễn ra (ví dụ: đang ở `Preparing` và nhận lệnh `StepIntoDarkness`, nhưng **Guard yêu cầu `hp >= 20`** — nếu `hp < 20` thì chặn lại, không cho bước ra bóng tối tự sát!).
4. **Chuyển đổi & Hệ quả (*Transition & Effects*):** Cập nhật các chỉ số liên quan (HP, Gel, mảnh `Theiti`) và chuyển biến `state` sang trạng thái đích mới (hoặc giữ nguyên trạng thái hiện tại nếu đó là hành động nội bộ trong cùng 1 state).

---

### 11. Vẽ Sơ Đồ & Bảng Ma Trận Trạng Thái Trước Khi Gõ Dòng Code Đầu Tiên!

Kỷ luật vàng của kỹ sư gameplay: **Không bao giờ lao vào gõ `switch` khi chưa vẽ sơ đồ trạng thái ra giấy (hoặc sơ đồ Mermaid)!** Một bức hình 3 hộp dưới đây giúp anh khóa chặt mọi con đường hợp lệ chỉ trong 10 giây nhìn:

```mermaid
stateDiagram-v2
    [*] --> Preparing : Khoi tao chuyen di tai MyceliumNode

    Preparing --> Preparing : PackSporeGel (khi Gel < maxGel -> +1 Gel, +5 HP)
    Preparing --> Exploring : StepIntoDarkness [Guard: hp >= 20]

    Exploring --> Exploring : ForageTheiti [Neu sau sat thuong hp > 0 -> +2 Theiti]
    Exploring --> Exploring : UseGelAndHide [Guard: Gel >= 1 -> -1 Gel, +15 HP, Heat=0]
    Exploring --> Finished : RetreatToNode (ExtractedAtNode - Bao toan Theiti!)
    Exploring --> Finished : ForageTheiti [Neu sau sat thuong hp <= 0 -> LostInDarkness]

    Finished --> Finished : Moi lenh hanh dong deu bi KHOA CUNG (Khong doi state!)
```

Từ sơ đồ trên, ta trải phẳng thành **Bảng Ma Trận Trạng Thái × Hành Động (*State-Action Matrix*)** — đây chính là bản thiết kế kỹ thuật 1-đối-1 với code C++:

| Trạng thái hiện tại ↓ \ Hành động gửi vào → | `PackSporeGel` (Nạp Gel ở tổ) | `StepIntoDarkness` (Xuất phát) | `ForageTheiti` (Nhặt `Theiti`) | `UseGelAndHide` (Hồi máu & ẩn) | `RetreatToNode` (Rút về tổ) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`Preparing`** | ✅ Nếu `gel < max`: `+1 Gel`, giữ `Preparing`. Đầy rồi → ❌ Từ chối, giữ `Preparing`. | ✅ Nếu `hp >= 20`: **Chuyển → `Exploring`**. Nếu `hp < 20` → ❌ Từ chối, giữ `Preparing`. | ❌ **Từ chối!** (Chưa rời Hạch Rễ) — Giữ `Preparing`. | ❌ **Từ chối!** (Đang ở vùng an toàn rồi) — Giữ `Preparing`. | ❌ **Từ chối!** (Chưa từng xuất phát) — Giữ `Preparing`. |
| **`Exploring`** | ❌ **Từ chối!** (Đã rời kho Hạch Rễ) — Giữ `Exploring`. | ❌ **Từ chối!** (Đang ở ngoài bóng tối rồi) — Giữ `Exploring`. | ✅ Trừ HP suy yếu/đèn pha: nếu `hp > 0` nhận `+2 Theiti`, giữ `Exploring`; nếu `hp <= 0` → **Chuyển → `Finished`**. | ✅ Nếu `gel >= 1`: `-1 Gel, +15 HP, Heat=0`, giữ `Exploring`. Hết Gel → ❌ Từ chối, giữ `Exploring`. | ✅ **Chuyển → `Finished`** (`ExtractedAtNode`). |
| **`Finished`** | ❌ **Khóa cứng!** Giữ `Finished`. | ❌ **Khóa cứng!** Giữ `Finished`. | ❌ **Khóa cứng!** Giữ `Finished`. | ❌ **Khóa cứng!** Giữ `Finished`. | ❌ **Khóa cứng!** Giữ `Finished`. |

Hãy nhìn bảng trên: `3` hàng × `5` cột = **`15` ô tổ hợp** đều có câu trả lời dứt khoát, không bỏ trống bất kỳ góc khuất nào!

---

### 12. Quy Tắc Thép Bảo Vệ Bất Biến Của FSM: "Kiểm Tra Xong Hết Mới Ghi — Hành Động Sai Không Tự Đổi State!"

Tiêu chí hoàn thành quan trọng nhất của Bài 020 là: **Một hành động không hợp lệ tuyệt đối không được tự ý làm đổi `state` và không làm hỏng dữ liệu đang có.**

Để đạt được sự vững chắc đó, mọi nhánh xử lý trong FSM phải tuân thủ **2 nguyên tắc bất biến**:

1. **Nguyên tắc 1 — Kiểm tra xong hết mới Ghi (*Validate Before Mutate*):**
   - Cấm tuyệt đối sửa dữ liệu (như trừ `-1` gói Gel, tăng `stepNumber++`, hay đổi `run.state`) ở đầu hàm rồi mới kiểm tra điều kiện ở giữa hàm!
   - Nếu anh trừ `run.sporeGelCount -= 1;` trước, rồi dòng dưới mới phát hiện `run.state == ExpeditionState::Preparing` không cho dùng Gel ngoài đồng và `return` báo lỗi → người chơi vừa bị từ chối lệnh vừa **mất oan 1 gói Gel**!
   - Luôn đặt các chốt chặn kiểm tra `state` và kiểm tra *Guard* ở trên cùng; nếu thất bại thì trả nguyên vẹn bản ghi `run` ban đầu, không một con số nào bị sứt mẻ!

2. **Nguyên tắc 2 — Trạng thái Đích Hấp Thụ (*Terminal State Lock* — `Finished`):**
   - Trong một lượt đi đơn lẻ (*single run*), `Finished` là trạng thái một chiều không quay đầu: không có bất kỳ mũi tên nào đi ra từ `Finished` lùi ngược về `Exploring` hay `Preparing`.
   - Khóa cứng toàn bộ hành động tại `case ExpeditionState::Finished:` chính là chốt chặn ngăn cản mọi lỗi kinh điển của game hành động/roguelite: *"bấm nút rút lui liên thanh 2 lần trong 1 khung hình để nhận thưởng `Theiti` nhân đôi"*, hay *"vừa tử trận `HP = 0` vẫn kịp bấm bơm bình máu sống dậy ma"!* *(Muốn chơi lượt mới với cá thể `Duplio` mới, hệ thống bên ngoài sẽ khởi tạo một đối tượng `DuplioExpedition freshRun{};` mới tinh từ đầu, chứ không bẻ ngược lịch sử của chuyến đã `Finished`!).*

---

### 13. Kiến trúc Hàm Chuyển Trạng Thái 2 Tầng `switch` Trả Về `struct ActionOutcome`

Kết hợp **`struct` (Bài 019)** với **`enum class` + `switch` (Bài 020)**, ta có mẫu thiết kế hàm chuyển trạng thái vừa thuần khiết, vừa dễ đọc, vừa dễ viết ca kiểm thử tự động:

```cpp
struct ActionOutcome {
    bool accepted{false};          // Lệnh vừa gửi có hợp lệ và được thực thi không?
    bool stateChanged{false};      // Lệnh này có kích hoạt bước chuyển sang state mới không?
    std::string logMessage{""};    // Thông điệp giải thích rõ cho HUD / Nhật ký debug
    DuplioExpedition nextRun{};    // Trạng thái chuyến đi sau khi xử lý xong lệnh
};

ActionOutcome ApplyExpeditionAction(DuplioExpedition run, RunAction action) {
    switch (run.state) {
        case ExpeditionState::Preparing: {
            // Tầng trong chỉ tập trung phán xét 5 action dưới góc nhìn của PREPARING!
            switch (action) { ... }
            break;
        }
        case ExpeditionState::Exploring: {
            // Tầng trong chỉ tập trung phán xét 5 action dưới góc nhìn của EXPLORING!
            switch (action) { ... }
            break;
        }
        case ExpeditionState::Finished: {
            // Chặn gọn 1 chỗ duy nhất cho mọi action khi đã FINISHED!
            return ActionOutcome{false, false, "[Khoa] Chuyen di da ket thuc!", run};
        }
    }
    return ActionOutcome{false, false, "[Loi]", run};
}
```
Nhờ cấu trúc **Tầng ngoài chia theo `run.state` → Tầng trong chia theo `action`** (kèm kiểm tra vét cạn của trình biên dịch ở cả 2 tầng `switch`!), bất kỳ khi nào anh thêm một trạng thái mới hay thêm một hành động mới của `Duplio`, trình biên dịch sẽ dẫn đường cho anh điền đủ không sót một ô nào trong ma trận!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Cá thể `Duplio` đang ở trạng thái `ExpeditionState::Preparing` với `hp = 15` (dưới ngưỡng Guard `20`). Người chơi bấm lệnh `RunAction::StepIntoDarkness`.
> Theo đúng quy tắc FSM của chúng ta:
> 1. `outcome.accepted` bằng `true` hay `false`?
> 2. `outcome.nextRun.state` sau lệnh đó mang giá trị gì?
> 3. Nếu ngay sau đó người chơi bấm tiếp `RunAction::RetreatToNode`, `state` có chuyển sang `Finished` không?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> 1. `outcome.accepted` bằng **`false`** (vì điều kiện bảo vệ *Guard* `hp >= 20` bị trượt!).
> 2. `outcome.nextRun.state` **giữ nguyên là `ExpeditionState::Preparing`** (hành động bị chặn không được tự đổi state!).
> 3. **KHÔNG!** Vì vẫn đang ở `Preparing` (chưa từng rời Hạch Rễ), lệnh `RetreatToNode` không hợp lệ ở trạng thái `Preparing` nên tiếp tục bị từ chối và giữ nguyên `Preparing`!
> </details>

---

# CHẶNG 4 — PHẦN IV. BỐN KỊCH BẢN PHỐI HỢP `enum class` + `struct` TRONG *PROTOTYPE OF DEVOURER*

### 14. Kịch bản 1: Khi Nào Gộp, Khi Nào Tách Hai `enum class` Trong Cùng Một `struct`?

Khi thiết kế trạng thái kết thúc cho chuyến đi của `Duplio`, nhiều bạn phân vân giữa 2 cách:
- **Cách A (Nhồi tất cả vào 1 enum):** `enum class State { Preparing, Exploring, WonAtNode, DiedInDark };`
- **Cách B (Tách tiến trình chính và lý do kết thúc):**
  - `ExpeditionState { Preparing, Exploring, Finished }` (trả lời câu hỏi: *"Chuyến đi đang ở pha điều khiển nào?"*)
  - `EndReason { None, ExtractedAtNode, LostInDarkness }` (trả lời câu hỏi: *"Nếu đã `Finished`, kết cục cụ thể là gì?"*)

**Kinh nghiệm thực chiến khi thiết kế dữ liệu game:**
- Ở những máy trạng thái nhỏ mà hành vi của các trạng thái đích giống hệt nhau (ví dụ: dù thắng hay thua thì mọi nút điều khiển hành động đều bị khóa giống nhau dưới cái ô **`Finished`**, vòng lặp kiểm tra kết thúc chỉ cần hỏi đúng 1 câu gọn nhẹ `if (run.state == ExpeditionState::Finished)`), **Cách B** giúp sơ đồ FSM chính cực kỳ gọn (`3` đỉnh chuẩn mực) mà vẫn mở rộng được hàng chục lý do kết thúc chi tiết (`LostToSearchlight`, `StarvedOutsideZone`, `ExtractedAtAlpha`, `ExtractedAtBeta`...) trong `EndReason` mà không làm phình to mọi khối `switch (run.state)` trong dự án!
- Đi kèm Cách B là một **bất biến cặp đôi** rất dễ nhớ:
  - Khi `state != ExpeditionState::Finished` → `endReason` luôn là `EndReason::None`.
  - Khi `state == ExpeditionState::Finished` → `endReason` bắt buộc khác `EndReason::None`!

---

### 15. Kịch bản 2: Chuyển Đổi Tự Động Do Hậu Điều Kiện Gameplay (*Condition-Driven Transition*) & Kỷ Luật Không Trao Thưởng Nhịp Tử Trận

Không phải mọi bước chuyển trạng thái đều do người chơi bấm nút trực tiếp kiểu *"Tôi muốn chuyển state"* (như nút Xuất phát hay nút Rút lui). Trong gameplay thật, rất nhiều bước chuyển xảy ra như **hệ quả tất yếu sau khi tính toán sát thương/môi trường**:

Hãy lần theo luồng dữ liệu của hành động `RunAction::ForageTheiti` khi `Duplio` đang ở `Exploring`:
1. `Duplio` mạo hiểm bới tìm mảnh vỡ ngoài bóng tối → tăng độ lộ diện trước đèn pha `searchlightHeat += 1`.
2. Tính tổng sát thương phải gánh trong nhịp này: `-8 HP` suy yếu sinh học ngoài vùng rễ; nếu `searchlightHeat >= 3` (đèn pha `Invader` đã khóa trúng tọa độ!), cộng bồi thêm `-20 HP` hỏa lực áp đảo!
3. Trừ `run.hp -= damageTaken;`.
4. **Ngã ba sinh tử quyết định State và Chiến lợi phẩm:**
   - **Nhánh Tử trận (`if (run.hp <= 0)`):** Kẹp sàn `run.hp = 0;` (không bao giờ để HP âm trên HUD!), **KHÔNG cộng `+2` mảnh `Theiti` của nhịp này** (vì `Duplio` đã gục trước khi thu hồi xong mẫu vật — chỉ bảo toàn số `Theiti` đã nhặt ở các nhịp sống sót trước đó!), rồi kích hoạt cưỡng bức chuyển `run.state = ExpeditionState::Finished;` kèm `run.endReason = EndReason::LostInDarkness;`.
   - **Nhánh Sống sót (`run.hp > 0`):** Cộng thưởng `run.gatheredTheiti += 2;` và giữ nguyên `run.state = ExpeditionState::Exploring`.

Chỉ một nhánh `case` ngắn gọn nhưng kết hợp nhuần nhuyễn **kiểm ngưỡng (Bài 007)** + **bất biến không âm HP** + **bất biến không trao thưởng nhịp tử trận** + **chuyển trạng thái FSM (Bài 020)**!

---

### 16. Kịch bản 3: Điều Kiện Bảo Vệ Kép (*Compound Transition Guard* — Dùng Lại Bài 009)

Ở Chapter 2 của *Prototype of Devourer*, cá thể mẹ `Devouka` khi hấp thụ đủ tinh thể `Theiti` bị khai thác dở có thể kích hoạt phản vệ đột biến: **bứng rễ khỏi mặt đất để di chuyển chậm** sang vị trí chiến thuật mới!
Hãy xem cách dùng các biến `bool` có tên tự giải thích (Bài 009) làm *Transition Guard* cho bước chuyển từ `DevoukaPhase::Rooted` sang `DevoukaPhase::UprootedMoving`:

```cpp
enum class DevoukaPhase {
    Rooted,
    UprootedMoving,
    Hibernating
};

struct DevoukaEntity {
    DevoukaPhase phase{DevoukaPhase::Rooted};
    int absorbedTheiti{0};
    int hp{120};
    bool underSearchlightFire{false};
};

DevoukaEntity TryTriggerUprootMutation(DevoukaEntity boss, int requiredTheiti) {
    // 1. Kiểm tra đúng trạng thái nguồn trước tiên
    if (boss.phase != DevoukaPhase::Rooted) {
        return boss; // Đang di chuyển hoặc đang ngủ đông -> Không tự đổi state!
    }

    // 2. Diễn đạt Điều kiện bảo vệ kép (Bài 009) thành từng mệnh đề rõ nghĩa
    const bool hasEnoughCatalyst{boss.absorbedTheiti >= requiredTheiti};
    const bool healthyEnoughToUproot{boss.hp >= 50};
    const bool safeFromDirectFire{!boss.underSearchlightFire};

    if (hasEnoughCatalyst && healthyEnoughToUproot && safeFromDirectFire) {
        boss.absorbedTheiti -= requiredTheiti; // Chỉ trừ chi phí KHI mọi Guard đã qua!
        boss.phase = DevoukaPhase::UprootedMoving;
    }

    return boss;
}
```
Chú ý dòng `boss.absorbedTheiti -= requiredTheiti;` chỉ chạy **bên trong** khối `if` sau khi cả trạng thái nguồn lẫn 3 điều kiện Guard đều bằng `true` — chuẩn bị trực tiếp cho tư duy giao dịch an toàn ở các bài nâng cấp về sau!

---

### 17. Kịch bản 4: Biên Giới Chuyển Đổi Giữa Số Nhập Bàn Phím (`int`) và Lệnh Nội Bộ (`RunAction`)

Trong ứng dụng Console (và sau này là hệ thống đọc gói tin mạng hoặc file Save), dữ liệu từ thế giới bên ngoài đi vào luôn ở dạng thô (`int` hoặc `std::string`).
Kiến trúc sạch sẽ luôn chia **2 lớp tách biệt**:
- **Lớp Vỏ Nhập Liệu (trong `main`):** Dùng `switch (input.choice)` có nhánh `default:` để lọc các con số nguyên hợp lệ `1..5` thành đúng giá trị `enum class RunAction` (hoặc xử lý riêng phím `0` thoát trạm và từ chối mọi số lạ `9, -4...`).
- **Lớp Lõi Gameplay (`ApplyExpeditionAction`):** Chỉ nhận tham số `RunAction` sạch 100%, hoàn toàn không dính dáng đến `std::cin` hay con số phím bấm `"phím số 3 là gì"`. Nhờ vậy mai mốt anh đổi phím tắt từ phím `3` sang phím `F`, hàm lõi FSM `ApplyExpeditionAction` **không phải sửa dù chỉ một dấu chấm phẩy**!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> Nhìn lại hàm `TryTriggerUprootMutation` ở Mục 16: Giả sử `boss` đang ở `DevoukaPhase::Rooted`, có `absorbedTheiti = 10` (yêu cầu `requiredTheiti = 8`), `hp = 100`, nhưng đang bị đèn pha bắn trực diện (`underSearchlightFire = true`).
> Sau lời gọi `boss = TryTriggerUprootMutation(boss, 8);`, `boss.phase` và `boss.absorbedTheiti` mang giá trị gì?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> - `boss.phase` vẫn giữ nguyên là **`DevoukaPhase::Rooted`**.
> - `boss.absorbedTheiti` vẫn giữ nguyên là **`10`** (không bị trừ mất `8` viên oan uổng!) vì mệnh đề thứ ba `safeFromDirectFire` (`!true == false`) làm điều kiện `&&` trượt trước khi chạm tới dòng trừ chi phí!
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB — 2 CHƯƠNG TRÌNH C++20 HOÀN CHỈNH & MA TRẬN KIỂM THỬ

Cả 2 chương trình Lab dưới đây đều giữ đúng ranh giới kiến thức **Bài 001 → Bài 020** (thuần `enum class` + `switch` + `struct` + hàm tự do, chưa dùng tham chiếu `&` hay `class`), và đã được biên dịch kiểm chứng thực tế với `g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror` (`0` lỗi, `0` cảnh báo).

### 18. Lab 20.1: Giải phẫu `enum class`, `switch` Vét Cạn & Máy Trạng Thái Đèn Pha `Invader` (`lab20_1_searchlight_fsm.cpp`)

Chương trình đầu tiên chứng minh trực tiếp 3 đặc tính cốt lõi: hai `enum class` khác nhau cùng chứa phần tử tên `Dormant` sống chung an toàn không đụng độ, kích thước `sizeof` gọn đúng `4` byte như một biến `int`, và bảng truy vết 6 bước chuyển trạng thái của chùm đèn pha `Invader`.

```cpp
#include <iostream>
#include <string>
#include <vector>

// 1. Hai enum class độc lập CÙNG có phần tử tên 'Dormant' -> KHÔNG HỀ ĐỤNG ĐỘ TÊN!
enum class NodeLinkStatus {
    Dormant,
    Resonating,
    Overloaded
};

enum class InvaderLightMode {
    Dormant,
    Sweeping,
    LockedOn
};

// Sự kiện cảm biến gửi vào đèn pha của Invader
enum class SensorEvent {
    NightFalls,
    NoiseDetected,
    TargetLostInDark,
    PowerCutByMycelium
};

// Dùng switch vét cạn (không dùng default che khuất) để trình biên dịch canh gác khi thêm state mới!
std::string NodeStatusToText(NodeLinkStatus status) {
    switch (status) {
        case NodeLinkStatus::Dormant:
            return "Dormant (Ngu dong)";
        case NodeLinkStatus::Resonating:
            return "Resonating (Cong huong)";
        case NodeLinkStatus::Overloaded:
            return "Overloaded (Qua tai)";
    }
    return "Unknown";
}

std::string LightModeToText(InvaderLightMode mode) {
    switch (mode) {
        case InvaderLightMode::Dormant:
            return "Dormant (Tat den)";
        case InvaderLightMode::Sweeping:
            return "Sweeping (Quet tia)";
        case InvaderLightMode::LockedOn:
            return "LockedOn (Khoa muc tieu!)";
    }
    return "Unknown";
}

std::string EventToText(SensorEvent ev) {
    switch (ev) {
        case SensorEvent::NightFalls:
            return "NightFalls";
        case SensorEvent::NoiseDetected:
            return "NoiseDetected";
        case SensorEvent::TargetLostInDark:
            return "TargetLostInDark";
        case SensorEvent::PowerCutByMycelium:
            return "PowerCutByMycelium";
    }
    return "Unknown";
}

// Hàm chuyển trạng thái thuần khiết: (State hiện tại + Sự kiện) -> State mới
InvaderLightMode NextSearchlightMode(InvaderLightMode current, SensorEvent ev) {
    // Sự kiện cắt nguồn điện từ rễ nấm luôn tắt đèn từ bất kỳ trạng thái nào
    if (ev == SensorEvent::PowerCutByMycelium) {
        return InvaderLightMode::Dormant;
    }

    switch (current) {
        case InvaderLightMode::Dormant:
            if (ev == SensorEvent::NightFalls) {
                return InvaderLightMode::Sweeping;
            }
            // Đèn đang tắt mà có tiếng động nhỏ chưa bật nguồn -> giữ nguyên Dormant!
            return current;

        case InvaderLightMode::Sweeping:
            if (ev == SensorEvent::NoiseDetected) {
                return InvaderLightMode::LockedOn;
            }
            return current;

        case InvaderLightMode::LockedOn:
            if (ev == SensorEvent::TargetLostInDark) {
                return InvaderLightMode::Sweeping;
            }
            return current;
    }
    return current;
}

int main() {
    std::cout << "=== LAB 20.1: GIAI PHAU ENUM CLASS, SWITCH & FSM DEN PHA INVADER ===\n\n";

    const NodeLinkStatus nodeState{NodeLinkStatus::Dormant};
    InvaderLightMode lightMode{InvaderLightMode::Dormant};

    std::cout << "[Kiem tra kich thuoc bo nho] sizeof(InvaderLightMode) = "
              << sizeof(InvaderLightMode) << " bytes (gon nhe bang dung 1 bien int!)\n";
    std::cout << "[Khong dung do ten Dormant] Node=" << NodeStatusToText(nodeState)
              << " | Light=" << LightModeToText(lightMode) << "\n\n";

    // Kịch bản 6 sự kiện liên tiếp tác động lên đèn pha Invader
    const std::vector<SensorEvent> timeline{
        SensorEvent::NoiseDetected,       // 1. Đang tắt đèn -> Không tự nhảy sang LockedOn!
        SensorEvent::NightFalls,          // 2. Đêm xuống -> Dormant -> Sweeping
        SensorEvent::NoiseDetected,       // 3. Có tiếng động -> Sweeping -> LockedOn
        SensorEvent::NightFalls,          // 4. Sự kiện không hợp lệ ở LockedOn -> giữ nguyên LockedOn
        SensorEvent::TargetLostInDark,    // 5. Duplio lẩn vào bóng tối -> LockedOn -> Sweeping
        SensorEvent::PowerCutByMycelium   // 6. Rễ nấm cắt nguồn -> Sweeping -> Dormant
    };

    std::cout << "--- TRUY VET CHUYEN TRANG THAI DEN PHA ---\n";
    const int stepCount{static_cast<int>(timeline.size())};
    for (int idx{0}; idx < stepCount; ++idx) {
        const InvaderLightMode before{lightMode};
        const SensorEvent ev{timeline[idx]};
        lightMode = NextSearchlightMode(lightMode, ev);

        std::cout << "Buoc #" << (idx + 1) << " [" << EventToText(ev) << "]: "
                  << LightModeToText(before) << "  --->  "
                  << LightModeToText(lightMode);
        if (before == lightMode) {
            std::cout << "  (Giu nguyen state)";
        }
        std::cout << "\n";
    }

    return 0;
}
```

#### Kết quả chạy thực tế đã kiểm chứng của Lab 20.1
```text
=== LAB 20.1: GIAI PHAU ENUM CLASS, SWITCH & FSM DEN PHA INVADER ===

[Kiem tra kich thuoc bo nho] sizeof(InvaderLightMode) = 4 bytes (gon nhe bang dung 1 bien int!)
[Khong dung do ten Dormant] Node=Dormant (Ngu dong) | Light=Dormant (Tat den)

--- TRUY VET CHUYEN TRANG THAI DEN PHA ---
Buoc #1 [NoiseDetected]: Dormant (Tat den)  --->  Dormant (Tat den)  (Giu nguyen state)
Buoc #2 [NightFalls]: Dormant (Tat den)  --->  Sweeping (Quet tia)
Buoc #3 [NoiseDetected]: Sweeping (Quet tia)  --->  LockedOn (Khoa muc tieu!)
Buoc #4 [NightFalls]: LockedOn (Khoa muc tieu!)  --->  LockedOn (Khoa muc tieu!)  (Giu nguyen state)
Buoc #5 [TargetLostInDark]: LockedOn (Khoa muc tieu!)  --->  Sweeping (Quet tia)
Buoc #6 [PowerCutByMycelium]: Sweeping (Quet tia)  --->  Dormant (Tat den)
```

---

### 19. Lab 20.2: Bộ Điều Phối Chuyến Trinh Sát Đêm Của `Duplio` (`Preparing` → `Exploring` → `Finished`) (`lab20_2_duplio_expedition_fsm.cpp`)

Chương trình thứ hai hiện thực hóa trọn vẹn mô hình thực hành trọng tâm của Bài 020: ba trạng thái `Preparing`, `Exploring`, `Finished` với 5 lệnh tương tác từ bàn phím.
Đặc biệt, khi chuyến đi đã chạm trạng thái `Finished` (dù do rút lui thành công hay do bị đèn pha `Invader` bắn gục), bảng điều phối **chủ đích vẫn giữ mở cho đến khi anh bấm `[0]`** để anh tự tay bấm thử các phím `[1]..[5]` sau khi kết thúc và kiểm chứng tận mắt chốt khóa trạng thái đích!

```cpp
#include <iostream>
#include <limits>
#include <string>

// 1. Ba trạng thái loại trừ lẫn nhau của một chuyến đi (Đúng trọng tâm Đề cương Bài 020)
enum class ExpeditionState {
    Preparing,
    Exploring,
    Finished
};

// 2. Lý do kết thúc chuyến đi (chỉ có ý nghĩa khi state == ExpeditionState::Finished)
enum class EndReason {
    None,
    ExtractedAtNode,
    LostInDarkness
};

// 3. Các lệnh điều khiển người chơi có thể gửi vào bộ điều phối FSM
enum class RunAction {
    PackSporeGel,
    StepIntoDarkness,
    ForageTheiti,
    UseGelAndHide,
    RetreatToNode
};

// 4. Struct gom toàn bộ trạng thái hiện tại của chuyến trinh sát (Dùng lại Bài 019)
struct DuplioExpedition {
    std::string duplioCode{"DUP-11"};
    std::string homeNode{"NODE-ALPHA"};
    ExpeditionState state{ExpeditionState::Preparing};
    EndReason endReason{EndReason::None};
    int hp{35};
    int maxHp{50};
    int maxGelCapacity{3};
    int sporeGelCount{1};
    int gatheredTheiti{0};
    int searchlightHeat{0}; // 0..3: chạm 3 sẽ bị đèn pha Invader bắn bồi!
    int stepNumber{0};
};

// Kết quả xử lý 1 lệnh trên FSM: vừa trả bản ghi chuyến đi mới, vừa kèm thông điệp phản hồi rõ ràng
struct ActionOutcome {
    bool accepted{false};
    bool stateChanged{false};
    std::string logMessage{""};
    DuplioExpedition nextRun{};
};

std::string StateToBadge(ExpeditionState state) {
    switch (state) {
        case ExpeditionState::Preparing:
            return "PREPARING (Chuan bi tai Hach Re)";
        case ExpeditionState::Exploring:
            return "EXPLORING (Tham hiem ngoai bong toi)";
        case ExpeditionState::Finished:
            return "FINISHED  (Chuyen di da khep lai)";
    }
    return "UNKNOWN";
}

std::string EndReasonToText(EndReason reason) {
    switch (reason) {
        case EndReason::None:
            return "Chua ket thuc";
        case EndReason::ExtractedAtNode:
            return "Rut lui an toan ve MyceliumNode";
        case EndReason::LostInDarkness:
            return "Duplio nga xuong ngoai vung re";
    }
    return "Khong ro";
}

// Trái tim của Bài 020: Bộ xử lý chuyển trạng thái bảo vệ chặt mọi bất biến!
ActionOutcome ApplyExpeditionAction(DuplioExpedition run, RunAction action) {
    const ExpeditionState initialState{run.state};

    switch (run.state) {
        // =====================================================================
        // TRẠNG THÁI 1: PREPARING (Đang ở trong vùng an toàn của MyceliumNode)
        // =====================================================================
        case ExpeditionState::Preparing: {
            switch (action) {
                case RunAction::PackSporeGel: {
                    if (run.sporeGelCount >= run.maxGelCapacity) {
                        return ActionOutcome{
                            .accepted = false,
                            .stateChanged = false,
                            .logMessage = "[Tu choi] Tui Gel da day (" +
                                          std::to_string(run.maxGelCapacity) +
                                          " goi). Van giu nguyen PREPARING.",
                            .nextRun = run
                        };
                    }
                    run.sporeGelCount += 1;
                    run.hp += 5;
                    if (run.hp > run.maxHp) {
                        run.hp = run.maxHp;
                    }
                    run.stepNumber += 1;
                    return ActionOutcome{
                        .accepted = true,
                        .stateChanged = false,
                        .logMessage = "[Chuan bi] Nap +1 Gel & duong suc tai Hach Re (+5 HP).",
                        .nextRun = run
                    };
                }

                case RunAction::StepIntoDarkness: {
                    // Điều kiện bảo vệ (Transition Guard - Bài 007 & 009)
                    if (run.hp < 20) {
                        return ActionOutcome{
                            .accepted = false,
                            .stateChanged = false,
                            .logMessage = "[Chan xuat phat] HP qua thap (< 20). Khong doi state!",
                            .nextRun = run
                        };
                    }
                    run.state = ExpeditionState::Exploring;
                    run.stepNumber += 1;
                    return ActionOutcome{
                        .accepted = true,
                        .stateChanged = (run.state != initialState),
                        .logMessage = "[CHUYEN TRANG THAI] PREPARING -> EXPLORING! Roi khoi vung re an toan.",
                        .nextRun = run
                    };
                }

                case RunAction::ForageTheiti:
                case RunAction::UseGelAndHide:
                case RunAction::RetreatToNode:
                    return ActionOutcome{
                        .accepted = false,
                        .stateChanged = false,
                        .logMessage = "[Sai trang thai] Dang o PREPARING trong Hach Re, chua buoc ra ngoai bong toi! State khong doi.",
                        .nextRun = run
                    };
            }
            break;
        }

        // =====================================================================
        // TRẠNG THÁI 2: EXPLORING (Đang luồn lách ngoài vùng rễ dưới đèn pha)
        // =====================================================================
        case ExpeditionState::Exploring: {
            switch (action) {
                case RunAction::PackSporeGel:
                case RunAction::StepIntoDarkness:
                    return ActionOutcome{
                        .accepted = false,
                        .stateChanged = false,
                        .logMessage = "[Sai trang thai] Da roi Hach Re (EXPLORING), khong the nap kho xuat phat hay xuat phat lai!",
                        .nextRun = run
                    };

                case RunAction::ForageTheiti: {
                    run.stepNumber += 1;
                    run.searchlightHeat += 1;
                    int damageTaken{8}; // Suy yếu sinh học tự nhiên khi ở ngoài vùng rễ
                    std::string detail{"Mo mam ngoai vung re (-8 HP suy yeu)"};

                    if (run.searchlightHeat >= 3) {
                        damageTaken += 20;
                        detail += " + BI DEN PHA INVADER KHOA BAN (-20 HP)!";
                    }

                    run.hp -= damageTaken;
                    if (run.hp <= 0) {
                        run.hp = 0;
                        run.state = ExpeditionState::Finished;
                        run.endReason = EndReason::LostInDarkness;
                        return ActionOutcome{
                            .accepted = true,
                            .stateChanged = true,
                            .logMessage = "[BI HA GUC] " + detail +
                                          " -> HP=0! Khong kip nhat manh moi. Chuyen EXPLORING -> FINISHED.",
                            .nextRun = run
                        };
                    }

                    run.gatheredTheiti += 2;
                    return ActionOutcome{
                        .accepted = true,
                        .stateChanged = false,
                        .logMessage = "[Thu thap] " + detail + " -> Nhat thanh cong +2 manh Theiti. Van o EXPLORING.",
                        .nextRun = run
                    };
                }

                case RunAction::UseGelAndHide: {
                    if (run.sporeGelCount <= 0) {
                        return ActionOutcome{
                            .accepted = false,
                            .stateChanged = false,
                            .logMessage = "[Tu choi] Da can sach Gel hoi phuc (0 goi)! Van o EXPLORING.",
                            .nextRun = run
                        };
                    }
                    run.stepNumber += 1;
                    run.sporeGelCount -= 1;
                    run.hp += 15;
                    if (run.hp > run.maxHp) {
                        run.hp = run.maxHp;
                    }
                    run.searchlightHeat = 0;
                    return ActionOutcome{
                        .accepted = true,
                        .stateChanged = false,
                        .logMessage = "[An nap] Dung 1 Gel (+15 HP) & xoa dau vet den pha (Heat=0).",
                        .nextRun = run
                    };
                }

                case RunAction::RetreatToNode: {
                    run.stepNumber += 1;
                    run.state = ExpeditionState::Finished;
                    run.endReason = EndReason::ExtractedAtNode;
                    return ActionOutcome{
                        .accepted = true,
                        .stateChanged = true,
                        .logMessage = "[CHUYEN TRANG THAI] EXPLORING -> FINISHED! Rut ve " +
                                      run.homeNode + " bao toan " +
                                      std::to_string(run.gatheredTheiti) + " manh Theiti!",
                        .nextRun = run
                    };
                }
            }
            break;
        }

        // =====================================================================
        // TRẠNG THÁI 3: FINISHED (Trạng thái đích bất biến - Khóa mọi lệnh!)
        // =====================================================================
        case ExpeditionState::Finished: {
            return ActionOutcome{
                .accepted = false,
                .stateChanged = false,
                .logMessage = "[KHOA TRANG THAI] Chuyen di da FINISHED (" +
                              EndReasonToText(run.endReason) +
                              "). Moi hanh dong deu bi tu choi, state khong bao gio tu lui!",
                .nextRun = run
            };
        }
    }

    return ActionOutcome{false, false, "[Loi khong xac dinh]", run};
}

void PrintExpeditionHud(DuplioExpedition run) {
    std::cout << "\n==================================================================\n";
    std::cout << " [FSM DUPLIO] Ca the: " << run.duplioCode
              << " | Node goc: " << run.homeNode
              << " | Nhip: #" << run.stepNumber << "\n";
    std::cout << " TRANG THAI : " << StateToBadge(run.state) << "\n";
    if (run.state == ExpeditionState::Finished) {
        std::cout << " KET CUC    : " << EndReasonToText(run.endReason) << "\n";
    }
    std::cout << " Chi so     : HP " << run.hp << "/" << run.maxHp
              << " | Gel: " << run.sporeGelCount << "/" << run.maxGelCapacity
              << " | Theiti: " << run.gatheredTheiti
              << " | Muc bao dong den pha: " << run.searchlightHeat << "/3\n";
    std::cout << "==================================================================\n";
}

struct MenuReadResult {
    bool ok{false};
    bool eofReached{false};
    int choice{0};
};

MenuReadResult ReadMenuChoice() {
    std::cout << "Chon lenh [0-5]: ";
    int num{0};
    std::cin >> num;
    if (std::cin.eof()) {
        return MenuReadResult{.ok = false, .eofReached = true, .choice = 0};
    }
    if (std::cin.fail()) {
        std::cin.clear();
        std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
        return MenuReadResult{.ok = false, .eofReached = false, .choice = 0};
    }
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
    return MenuReadResult{.ok = true, .eofReached = false, .choice = num};
}

int main() {
    DuplioExpedition expedition{};

    std::cout << "=== LAB 20.2: BO DIEU PHOI TRANG THAI CHUYEN DI DUPLIO (C++20) ===\n";

    bool consoleOpen{true};
    while (consoleOpen) {
        PrintExpeditionHud(expedition);
        std::cout << "  [1] Nap Gel tai Hach Re (Chi PREPARING)\n"
                  << "  [2] Buoc ra ngoai bong toi (PREPARING -> EXPLORING)\n"
                  << "  [3] Nhat manh Theiti ngoai vung re (Chi EXPLORING)\n"
                  << "  [4] Dung Gel & an minh xoa vet den pha (Chi EXPLORING)\n"
                  << "  [5] Rut lui ve MyceliumNode (EXPLORING -> FINISHED)\n"
                  << "  [0] Dong bang dieu phoi\n";

        const MenuReadResult input{ReadMenuChoice()};
        if (input.eofReached) {
            std::cout << "\n[EOF] Ngat tin hieu dieu phoi. Ket thuc an toan.\n";
            break;
        }
        if (!input.ok) {
            std::cout << "[Loi nhap] Vui long nhap so nguyen [0-5]! State giu nguyen.\n";
            continue;
        }

        if (input.choice == 0) {
            std::cout << "[Dong tram] Ket thuc phien quan sat tai state: "
                      << StateToBadge(expedition.state) << ".\n";
            consoleOpen = false;
            continue;
        }

        RunAction selectedAction{RunAction::PackSporeGel};
        switch (input.choice) {
            case 1:
                selectedAction = RunAction::PackSporeGel;
                break;
            case 2:
                selectedAction = RunAction::StepIntoDarkness;
                break;
            case 3:
                selectedAction = RunAction::ForageTheiti;
                break;
            case 4:
                selectedAction = RunAction::UseGelAndHide;
                break;
            case 5:
                selectedAction = RunAction::RetreatToNode;
                break;
            default:
                std::cout << "[Canh bao] Ma lenh " << input.choice
                          << " khong ton tai trong [0-5]! State giu nguyen.\n";
                continue;
        }

        const ActionOutcome outcome{ApplyExpeditionAction(expedition, selectedAction)};
        expedition = outcome.nextRun;
        std::cout << ">>> " << outcome.logMessage << "\n";
    }

    return 0;
}
```

---

### 20. Bảng Hợp Đồng Hàm (*Function Contracts*), Ma Trận 10 Ca Kiểm Thử & Mẹo Quan Sát `enum class` Trong Visual Studio Debugger

#### Bảng Hợp đồng Hàm của Lab 20.2
| Tên hàm | Đầu vào & Điều kiện tiên quyết (*Preconditions*) | Trạng thái thay đổi | Đầu ra & Hậu điều kiện (*Postconditions / Invariants*) |
| :--- | :--- | :--- | :--- |
| `StateToBadge(state)` | Một giá trị hợp lệ của `ExpeditionState` | Không đổi trạng thái ngoài (*pure*) | Trả về chuỗi nhãn trạng thái rõ nghĩa; dùng `switch` không `default` để trình biên dịch canh sót `case`. |
| `EndReasonToText(reason)` | Một giá trị hợp lệ của `EndReason` | Không đổi trạng thái ngoài (*pure*) | Trả về chuỗi giải thích kết cục chuyến đi. |
| `ApplyExpeditionAction(run, action)` | Bản sao `DuplioExpedition` hợp lệ (`0 <= hp <= maxHp`) và 1 lệnh `RunAction` | Không đổi biến bên ngoài (trả về gói `ActionOutcome` mới) | **Bất biến 1:** Nếu `accepted == false`, `nextRun` giống hệt `run` ban đầu (`state` và mọi chỉ số không đổi).<br>**Bất biến 2:** Nếu `run.state == Finished`, `accepted` luôn bằng `false` và `nextRun.state` luôn giữ `Finished`.<br>**Bất biến 3:** `0 <= nextRun.hp <= nextRun.maxHp` luôn đúng ở mọi đường thoát. |

#### Ma Trận 10 Ca Kiểm Thử Chuyển Trạng Thái Đã Xác Minh Thực Tế

| Mã ca | Trạng thái đầu | Đầu vào / Hành động | Kết quả thực tế & Bất biến được chứng minh |
| :--- | :--- | :--- | :--- |
| **TC-01** | `Preparing` | Gõ chữ `"abc"` hoặc số `9` | Chặn ngay ở tầng Menu; `ApplyExpeditionAction` không bị gọi, giữ nguyên `Preparing` & `stepNumber = 0`. |
| **TC-02** | `Preparing` | Bấm `[3]` (Nhặt `Theiti`) hoặc `[5]` (Rút lui) | Bị từ chối (`accepted = false`); không tăng `Theiti`, không trừ HP, giữ nguyên `Preparing`! |
| **TC-03** | `Preparing` (`Gel=1/3`) | Bấm `[1]` hai lần liên tiếp, rồi bấm `[1]` lần thứ 3 | Hai lần đầu nạp lên `3/3 Gel`, `HP` tăng lên `45/50`; lần thứ 3 bị từ chối vì đầy túi, giữ `Preparing`. |
| **TC-04** | `Preparing` (`HP=45`) | Bấm `[2]` (`StepIntoDarkness`) | **Chuyển đổi #1 thành công:** `Preparing → Exploring` (`stateChanged = true`). |
| **TC-05** | `Exploring` | Bấm `[1]` (Nạp Gel ở tổ) hoặc `[2]` (Xuất phát lại) | Bị từ chối (`accepted = false`); giữ nguyên `Exploring`. |
| **TC-06** | `Exploring` | Bấm `[3]` hai lần (`ForageTheiti`) | Nhặt `+4 Theiti`, `Heat` tăng lên `2/3`, `HP` giảm `45 -> 37 -> 29`, giữ nguyên `Exploring`. |
| **TC-07** | `Exploring` (`Heat=2`) | Bấm `[4]` (`UseGelAndHide`) | Trừ `1 Gel`, hồi `+15 HP` (`29 -> 44`), xóa dấu vết `Heat` về `0/3`, giữ nguyên `Exploring`. |
| **TC-08** | `Exploring` (`Theiti=6`) | Bấm `[5]` (`RetreatToNode`) | **Chuyển đổi #2a thành công:** `Exploring → Finished` với `EndReason::ExtractedAtNode`! |
| **TC-09** | `Finished` (Đã rút lui) | Bấm tiếp `[3]` (Nhặt `Theiti`) và `[5]` (Rút lui lần 2) | **Khóa cứng hoàn toàn!** Cả hai lệnh bị từ chối, `Theiti` giữ nguyên `6` (chống nhân đôi thưởng), `state` không lùi! |
| **TC-10** | `Exploring` (Nhánh mới) | Bấm `[3]` liên tiếp 3 lần không ẩn nấp (`Heat` chạm `3/3`) | Lần thứ 3 bị đèn pha `Invader` bắn bồi `-28 HP` kéo `HP` về `0` → **Chuyển đổi #2b:** `Exploring → Finished` (`LostInDarkness`), không cộng `+2 Theiti` của nhịp tử trận! |

> [!TIP]
> **Trải nghiệm "Sướng mắt" với Visual Studio Debugger (Bài 015 + Bài 020):**
> Khác với thời dùng `int state = 1;` mà khi dừng *Breakpoint* (`F9`) anh chỉ thấy con số `1` khô khốc trong cửa sổ *Autos / Watch*, với **`enum class`** Visual Studio Debugger tự động hiển thị nguyên tên chữ **`ExpeditionState::Exploring (1)`**! Anh vừa thấy tên nghiệp vụ rõ mồn một, vừa thấy mã nguyên bên dưới trong ngoặc đơn — việc lần theo luồng chuyển trạng thái bằng phím `F10` (*Step Over*) trở nên trực quan như xem sơ đồ sống!

---

### 21. Workflow Phối Hợp Cùng AI Ở Bài 020: Ra Đề Bằng Bảng Trạng Thái Trước Khi Xin Code

Khi nhờ AI viết một hệ thống có trạng thái (như chuyến đi, cửa sập căn cứ, AI lính gác `Invader`), nếu anh chỉ mô tả bằng văn xuôi mơ hồ, AI rất hay tự bịa ra các nhánh chuyển ngầm hoặc trộn thêm vài cờ `bool isDead, bool hasStarted` làm nát tính loại trừ của `enum class`!

**Quy trình 2 bước làm chủ AI với FSM:**
1. **Bước 1 — Chốt Bảng Ma Trận Trạng Thái × Hành Động:** Anh liệt kê rõ danh sách `enum class` các trạng thái, danh sách sự kiện, và quy định rõ *"Những ô không liệt kê chuyển đổi thì bắt buộc từ chối và giữ nguyên state, chỉ sửa chỉ số sau khi mọi điều kiện Guard đã đạt"*.
2. **Bước 2 — 4 Câu Hỏi Nghiệm Thu Code FSM Do AI Trả Về:**
   - Trong `struct` còn sót biến `bool` nào trùng ý nghĩa với một giá trị trong `enum class` không (ví dụ vừa có `ExpeditionState::Finished` lại vừa có `bool isFinished` → **xóa ngay biến `bool` thừa**!)?
   - Mọi nhánh `case` không có `return` đã có đủ `break;` và bọc `{}` khi khai báo biến cục bộ chưa?
   - Có dòng trừ tài nguyên / tăng bộ đếm nào nằm **trước** dòng kiểm tra từ chối lệnh không?
   - Trạng thái kết thúc (`Finished`) đã chặn kín 100% lệnh hành động chưa?

---

# CHẶNG 6 — PHẦN VI. HỆ THỐNG 8 BÀI TẬP THỰC HÀNH TỰ LUYỆN (CÓ ĐÁP ÁN ĐỐI CHIẾU)

### Bài A. Thiết kế Mô hình 3 Trạng Thái Cho Hạch Rễ `MyceliumNode`
Khi cá thể `Duplio` gieo một Hạch Rễ mới xuống lòng đất tối, Hạch Rễ đó đi qua 3 trạng thái loại trừ lẫn nhau:
- `Seedling` (*Mầm non mới cắm*: chưa tạo vùng an toàn, cần được bơm đủ sinh khối để trưởng thành)
- `ActiveZone` (*Đang tỏa vùng phủ sóng an toàn*: hồi máu cho `Duplio`, nhưng có thể bị pháo `Invader` bắn sập)
- `Withered` (*Đã khô héo / bị phá hủy*: trạng thái kết thúc của Hạch Rễ đó)

Với 3 sự kiện tác động: `FeedBiomass` (bơm sinh khối), `PulseHealDuplio` (phát xung hồi máu cho `Duplio`), và `TakeArtilleryShell` (trúng đạn pháo của `Invader` làm độ bền `integrity <= 0`).
1. Hãy viết định nghĩa `enum class NodeLifecycle` và `enum class NodeEvent` chuẩn C++20.
2. Hãy vẽ (hoặc lập bảng) chỉ rõ: ở từng trạng thái `Seedling`, `ActiveZone`, `Withered`, sự kiện nào **được phép**, sự kiện nào kích hoạt **2 bước chuyển đổi trạng thái**, và sự kiện nào **bị từ chối giữ nguyên state**!

---

### Bài B. Truy Vết Chuỗi 7 Lệnh Liên Tiếp Trên Máy Trạng Thái Lab 20.2
Giả sử khởi tạo một chuyến đi với cấu hình ban đầu hơi yếu sức:
`DuplioExpedition run{ .duplioCode = "DUP-19", .homeNode = "NODE-Z", .state = ExpeditionState::Preparing, .endReason = EndReason::None, .hp = 16, .maxHp = 50, .maxGelCapacity = 3, .sporeGelCount = 1, .gatheredTheiti = 0, .searchlightHeat = 0, .stepNumber = 0 };`
*(Chú ý: `hp` ban đầu là **`16`**, thấp hơn ngưỡng Guard xuất phát `20`!).*

Không chạy máy, hãy truy vết giá trị của `(state, hp, sporeGelCount, gatheredTheiti)` sau từng lệnh trong chuỗi 7 lệnh liên tiếp sau:
1. `StepIntoDarkness`
2. `ForageTheiti`
3. `PackSporeGel`
4. `StepIntoDarkness`
5. `ForageTheiti`
6. `RetreatToNode`
7. `ForageTheiti`

---

### Bài C. Tinh Mắt Bắt 4 Lỗi Biên Dịch & Logic Trong `enum class` + `switch`
Đoạn code dưới đây mắc **3 lỗi biên dịch** và **1 lỗi logic trôi xuyên tầng cực nặng**. Hãy chỉ rõ từng lỗi và sửa lại cho chuẩn C++20:

```cpp
#include <iostream>
#include <string>

enum class MutationTier {
    Dormant,
    Awakened,
    ApexPredator
};

int main() {
    MutationTier tier{Awakened}; // <-- Lỗi 1

    int bonusAttack{0};
    switch (tier) {
        case MutationTier::Dormant:
            bonusAttack = 0;
            break;
        case MutationTier::Awakened:
            int scale{5}; // <-- Lỗi 2
            bonusAttack = scale * 2;
            // <-- Chú ý kỹ chỗ này! (Lỗi 3)
        case MutationTier::ApexPredator:
            bonusAttack += 50;
            break;
    }

    std::cout << "Cap dot bien: " << tier // <-- Lỗi 4
              << " | Cong cong kich: " << bonusAttack << "\n";
    return 0;
}
```

---

### Bài D. Thiết Kế Máy Trạng Thái Ẩn Nấp `DuplioStealthLevel` Dùng Điều Kiện Kết Hợp (Bài 009 + 020)
1. Định nghĩa `enum class DuplioStealthLevel { Hidden, Glanced, Exposed };` (*Ẩn kín hoàn toàn* · *Bị tia sáng lướt qua* · *Bị lộ diện hoàn toàn*).
2. Viết hàm tự do `DuplioStealthLevel EvaluateNextStealth(DuplioStealthLevel current, bool inShadow, bool isMovingFast, bool insideNodeMist)` theo luật sau:
   - Nếu `insideNodeMist == true` (đang đứng trong màn sương bào tử che phủ của `MyceliumNode`): từ bất kỳ trạng thái nào cũng lập tức hạ xuống **`Hidden`**!
   - Nếu không ở trong sương mù Node:
     - Đang `Hidden`: nếu `(!inShadow) && isMovingFast` thì nhảy thẳng lên `Exposed`; còn nếu chỉ `!inShadow` (nhưng đi chậm) thì chuyển sang `Glanced`; ngược lại giữ `Hidden`.
     - Đang `Glanced`: nếu `!inShadow` thì leo thang lên `Exposed`; còn nếu `inShadow && (!isMovingFast)` thì lẩn lại về `Hidden`; ngược lại giữ `Glanced`.
     - Đang `Exposed`: chỉ hạ xuống `Glanced` được khi đồng thời `inShadow && (!isMovingFast)`; ngược lại vẫn bị giữ ở `Exposed`!

---

### Bài E. AI Code Review — Bắt 4 Lỗi Thiết Kế FSM Nghiêm Trọng Trong Code Do AI Viết
Một bạn học nhờ AI viết hàm xử lý cổng sập sinh học của Hạch Rễ (`BioGate`), và AI trả về đoạn code dưới đây (vẫn biên dịch chạy được!). Anh hãy chỉ ra **4 lỗi thiết kế & bất biến FSM nghiêm trọng** và viết lại bản sạch:

```cpp
enum class GateState { Closed, Opening, Open, Destroyed };

struct BioGate {
    GateState state{GateState::Closed};
    bool isDestroyed{false}; // Lỗi thiết kế 1!
    int bioEnergy{20};
};

BioGate ProcessGateCommandBroken(BioGate gate, int cmd) {
    // cmd: 1 = Mở cổng (tốn 10 năng lượng), 2 = Đóng cổng, 3 = Bị pháo bắn nổ
    gate.bioEnergy -= 10; // Lỗi bất biến 2: Trừ năng lượng ngay đầu hàm!

    switch (gate.state) {
        case GateState::Closed:
            if (cmd == 1 && gate.bioEnergy >= 0) {
                gate.state = GateState::Open;
            }
            break;
        case GateState::Destroyed:
            if (cmd == 2) {
                gate.state = GateState::Closed; // Lỗi FSM 3: Cổng đã nổ tan xác lại đóng lại như mới?!
            }
            break;
        default: // Lỗi bảo trì 4: Nuốt lặng lẽ Opening và Open mà không rõ luật!
            break;
    }
    return gate;
}
```

---

### Bài F. Thực Hành Mở Rộng Trên Visual Studio: Thêm Trạng Thái Thứ 4 & Xem Trình Biên Dịch Dẫn Đường!
Mở `lab20_2_duplio_expedition_fsm.cpp` trên Visual Studio 2022 (bật mức cảnh báo `/W4`):
1. Thêm trạng thái thứ 4 mang tên **`RestingInShadow`** (*Nằm bất động hồi sức dưới hốc đá tối ngoài đồng*) vào `enum class ExpeditionState`.
2. Ngay trước khi sửa các hàm bên dưới, hãy bấm **Build (`Ctrl + Shift + B`)** và quan sát cửa sổ *Error List / Output*: trình biên dịch sẽ lập tức chỉ thẳng vào `StateToBadge` và `ApplyExpeditionAction` nhắc rằng giá trị `RestingInShadow` chưa được xử lý trong `switch`!
3. Hãy quy định luật cho `RestingInShadow`:
   - Khi đang ở `Exploring`, bấm lệnh `UseGelAndHide` sẽ chuyển sang `RestingInShadow` (thay vì đứng lại `Exploring`).
   - Khi đang ở `RestingInShadow`: chỉ cho phép `StepIntoDarkness` (để đứng dậy đi tiếp → quay lại `Exploring`) hoặc `RetreatToNode` (rút thẳng về tổ → `Finished`); lệnh `ForageTheiti` bị từ chối vì đang nằm ẩn mình!

---

### Bài G. Viết Hàm Kiểm Tra Trước `CanExecuteAction` Để Hiển Thị Menu Thông Minh
Trong các game chiến thuật xịn (như *StarCraft 2* hay *Baldur's Gate 3*), những nút lệnh không hợp lệ ở trạng thái hiện tại sẽ hiện chữ mờ `[KHOA]` ngay trên giao diện trước cả khi người chơi bấm vào!
Dựa trên `DuplioExpedition` và `RunAction` của Lab 20.2, hãy viết một hàm tự do thuần chỉ đọc:
`bool CanExecuteAction(DuplioExpedition run, RunAction action)`
trả về `true` khi và chỉ khi lệnh `action` **được phép thực hiện thành công** tại trạng thái và chỉ số hiện tại của `run` (bao gồm cả kiểm tra đầy túi Gel, kiểm tra Guard `hp >= 20`, và kiểm tra còn Gel khi `UseGelAndHide`).

---

### Bài H. Câu Hỏi Tư Duy Sâu — Cầu Nối Trực Tiếp Mở Ra Bài 021 (`Reference và const reference`)
Hãy nhìn sự kết hợp giữa **Bài 019** và **Bài 020**:
Giả sử bây giờ anh nhét nguyên khoang hành lý `DuplioCargoPod cargo` (bên trong chứa `std::vector<SporeItem>` gồm 15 loại vật phẩm, mỗi vật phẩm có 2 chuỗi `std::string`) vào làm một thành viên bên trong `struct DuplioExpedition`!
Khi đó:
1. Mỗi lần gọi hàm chỉ đọc `PrintExpeditionHud(DuplioExpedition run)` hoặc `CanExecuteAction(DuplioExpedition run, RunAction action)`, vì truyền theo giá trị (*pass-by-value*), C++ phải **sao chép toàn bộ `DuplioExpedition` (kèm cả `vector` 15 món đồ và 30 chuỗi `std::string` trên Heap!)** chỉ để đọc vài con số rồi vứt bản sao đi!
2. Mỗi lần gọi `expedition = ApplyExpeditionAction(expedition, selectedAction);`, máy lại phải chép toàn bộ kho đồ đi vào `run`, rồi chép vào `outcome.nextRun`, rồi lại chép đè ngược ra `expedition`!

Nếu C++ có một cơ chế cho phép:
- Hàm sửa đổi (`ApplyExpeditionAction`) **chạm và sửa trực tiếp ngay trên biến `expedition` gốc** mà không cần chép đi chép về;
- Và hàm chỉ đọc (`PrintExpeditionHud`, `CanExecuteAction`) **nhìn thẳng vào biến `expedition` gốc với khóa an toàn cấm sửa (`const`) và tốn `0` byte sao chép dữ liệu**;
thì hiệu năng và độ gọn của code sẽ nhảy vọt đến mức nào? *(Đó chính là sức mạnh của Tham chiếu `&` và `const &` đang chờ anh ngay ở **Bài 021** tiếp theo!).*

---

<details>
<summary>🔑 Mở Gợi ý & Đáp án đối chiếu toàn bộ Bài A → Bài H (Chỉ mở sau khi anh đã tự suy luận!)</summary>

#### Đáp án Bài A (Mô hình 3 trạng thái `MyceliumNode`)
1. Định nghĩa 2 `enum class`:
   ```cpp
   enum class NodeLifecycle {
       Seedling,
       ActiveZone,
       Withered
   };

   enum class NodeEvent {
       FeedBiomass,
       PulseHealDuplio,
       TakeArtilleryShell
   };
   ```
2. Bảng quy tắc chuyển trạng thái:
   - Đang ở **`Seedling`**:
     - `FeedBiomass`: Hợp lệ! Cộng sinh khối; khi `biomass >= growthThreshold` → **Chuyển đổi #1: `Seedling → ActiveZone`**.
     - `PulseHealDuplio`: **Từ chối!** (Mầm non chưa mở được vùng an toàn) — Giữ `Seedling`.
     - `TakeArtilleryShell`: Trừ độ bền; nếu `integrity <= 0` → **Chuyển sang `Withered`**.
   - Đang ở **`ActiveZone`**:
     - `PulseHealDuplio`: Hợp lệ! Hồi máu cho `Duplio`, giữ `ActiveZone`.
     - `FeedBiomass`: Có thể từ chối (đã trưởng thành) hoặc chỉ tích trữ kho, giữ `ActiveZone`.
     - `TakeArtilleryShell`: Trừ độ bền; khi `integrity <= 0` → **Chuyển đổi #2: `ActiveZone → Withered`**.
   - Đang ở **`Withered`**: **Khóa cứng!** Mọi sự kiện `FeedBiomass`, `PulseHealDuplio`, `TakeArtilleryShell` đều bị từ chối và giữ nguyên `Withered`.

#### Đáp án Bài B (Truy vết chuỗi 7 lệnh với `hp` đầu bằng `16`)
- Khởi đầu: `(Preparing, HP=16, Gel=1, Theiti=0)`
1. `StepIntoDarkness`: **Bị chặn bởi Guard `hp < 20`!** → `(Preparing, HP=16, Gel=1, Theiti=0)` *(State không đổi!)*.
2. `ForageTheiti`: **Bị từ chối** (vẫn đang ở `Preparing`!) → `(Preparing, HP=16, Gel=1, Theiti=0)`.
3. `PackSporeGel`: Hợp lệ ở `Preparing`! `+1 Gel`, `+5 HP` → `(Preparing, HP=21, Gel=2, Theiti=0)`.
4. `StepIntoDarkness`: Nay `HP=21 >= 20` (qua Guard!) → **Chuyển state!** `(Exploring, HP=21, Gel=2, Theiti=0)`.
5. `ForageTheiti`: Hợp lệ ở `Exploring`! `Heat=1`, `-8 HP` (`21 - 8 = 13 > 0`), `+2 Theiti` → `(Exploring, HP=13, Gel=2, Theiti=2)`.
6. `RetreatToNode`: Hợp lệ ở `Exploring`! → **Chuyển state!** `(Finished [ExtractedAtNode], HP=13, Gel=2, Theiti=2)`.
7. `ForageTheiti`: **Bị khóa cứng ở `Finished`!** → Kết quả cuối cùng giữ nguyên: **`(Finished, HP=13, Gel=2, Theiti=2)`**.

#### Đáp án Bài C (4 Lỗi trong `enum class` + `switch`)
1. **Lỗi 1 (Thiếu toán tử phạm vi `::`):** `MutationTier tier{Awakened};` lỗi biên dịch → sửa thành `MutationTier tier{MutationTier::Awakened};`.
2. **Lỗi 2 (Khai báo biến `int scale{5};` trần trong `case` không bọc `{}`):** Nhảy qua khởi tạo biến trong cùng scope `switch` → bọc cặp `{ ... }` quanh thân `case MutationTier::Awakened:`.
3. **Lỗi 3 (Lỗi logic trôi xuyên tầng — thiếu `break;`):** Cuối nhánh `Awakened` không có `break;`, khiến `bonusAttack` sau khi tính bằng `10` sẽ tuột xuống cộng thêm `+= 50` của `ApexPredator` thành `60`! Phải thêm `break;` trước khi đóng `}` của nhánh `Awakened`.
4. **Lỗi 4 (`std::cout << tier` trực tiếp trên `enum class`):** Không có phép ép kiểu ngầm sang `int`/chuỗi → viết hàm `TierToText(tier)` dùng `switch` rồi in `std::cout << TierToText(tier)`.

#### Đáp án Bài D (`EvaluateNextStealth`)
```cpp
enum class DuplioStealthLevel {
    Hidden,
    Glanced,
    Exposed
};

DuplioStealthLevel EvaluateNextStealth(
    DuplioStealthLevel current,
    bool inShadow,
    bool isMovingFast,
    bool insideNodeMist) {
    if (insideNodeMist) {
        return DuplioStealthLevel::Hidden;
    }

    switch (current) {
        case DuplioStealthLevel::Hidden:
            if ((!inShadow) && isMovingFast) {
                return DuplioStealthLevel::Exposed;
            }
            if (!inShadow) {
                return DuplioStealthLevel::Glanced;
            }
            return DuplioStealthLevel::Hidden;

        case DuplioStealthLevel::Glanced:
            if (!inShadow) {
                return DuplioStealthLevel::Exposed;
            }
            if (inShadow && (!isMovingFast)) {
                return DuplioStealthLevel::Hidden;
            }
            return DuplioStealthLevel::Glanced;

        case DuplioStealthLevel::Exposed:
            if (inShadow && (!isMovingFast)) {
                return DuplioStealthLevel::Glanced;
            }
            return DuplioStealthLevel::Exposed;
    }
    return current;
}
```

#### Đáp án Bài E (AI Code Review — 4 Lỗi Nghiêm Trọng)
1. **Dư thừa biến `bool isDestroyed` mâu thuẫn với `GateState::Destroyed`:** Khi `state` chuyển sang `Destroyed` hay ngược lại mà quên đồng bộ biến `isDestroyed`, hệ thống rơi ngay vào trạng thái mâu thuẫn! Phải xóa hẳn `bool isDestroyed`.
2. **Vi phạm *Validate Before Mutate*:** Dòng `gate.bioEnergy -= 10;` đặt ngay đầu hàm khiến bấm lệnh đóng cổng (`cmd == 2`), hay bấm lệnh khi cổng đã hỏng (`Destroyed`), hay không đủ năng lượng (`bioEnergy == 5 -> -5`) **đều bị trừ mất 10 năng lượng** (thậm chí làm năng lượng âm!).
3. **Phá vỡ trạng thái đích `Destroyed`:** Cho phép `Destroyed` nhận lệnh đóng cổng `cmd == 2` để tự hồi sinh về `Closed`!
4. **Dùng `default:` lười biếng bỏ quên `Opening` và `Open`** + dùng số ma thuật `int cmd` thay vì `enum class GateCommand`!
- **Bản sửa sạch chuẩn C++20:**
  ```cpp
  enum class GateState { Closed, Open, Destroyed };
  enum class GateCommand { OpenGate, CloseGate, HitByShell };

  struct CleanBioGate {
      GateState state{GateState::Closed};
      int bioEnergy{20};
  };

  CleanBioGate ProcessGateClean(CleanBioGate gate, GateCommand cmd) {
      if (gate.state == GateState::Destroyed) {
          return gate; // Đã nổ hủy -> Khóa cứng mọi lệnh!
      }
      if (cmd == GateCommand::HitByShell) {
          gate.state = GateState::Destroyed;
          return gate;
      }

      switch (gate.state) {
          case GateState::Closed:
              if (cmd == GateCommand::OpenGate && gate.bioEnergy >= 10) {
                  gate.bioEnergy -= 10; // Chỉ trừ KHI đúng state & đủ năng lượng!
                  gate.state = GateState::Open;
              }
              break;
          case GateState::Open:
              if (cmd == GateCommand::CloseGate) {
                  gate.state = GateState::Closed;
              }
              break;
          case GateState::Destroyed:
              break;
      }
      return gate;
  }
  ```

#### Đáp án Bài F (Thêm trạng thái thứ 4 `RestingInShadow`)
Khi thêm `RestingInShadow` vào `ExpeditionState`:
- Trong `StateToBadge`: thêm `case ExpeditionState::RestingInShadow: return "RESTING (Nam an minh duoi bong da)";`.
- Trong `ApplyExpeditionAction`:
  - Tại `case ExpeditionState::Exploring:` → nhánh `UseGelAndHide` đổi `run.state = ExpeditionState::RestingInShadow;` (và `stateChanged = true`).
  - Bổ sung nhánh mới `case ExpeditionState::RestingInShadow:`:
    - `StepIntoDarkness`: chuyển `run.state = ExpeditionState::Exploring;`
    - `RetreatToNode`: chuyển `run.state = ExpeditionState::Finished;` (`ExtractedAtNode`)
    - Các lệnh còn lại (`PackSporeGel`, `ForageTheiti`, `UseGelAndHide`): trả về `accepted = false`, giữ nguyên `RestingInShadow`!

#### Đáp án Bài G (`CanExecuteAction`)
```cpp
bool CanExecuteAction(DuplioExpedition run, RunAction action) {
    switch (run.state) {
        case ExpeditionState::Preparing:
            if (action == RunAction::PackSporeGel) {
                return run.sporeGelCount < run.maxGelCapacity;
            }
            if (action == RunAction::StepIntoDarkness) {
                return run.hp >= 20;
            }
            return false;

        case ExpeditionState::Exploring:
            if (action == RunAction::ForageTheiti || action == RunAction::RetreatToNode) {
                return true;
            }
            if (action == RunAction::UseGelAndHide) {
                return run.sporeGelCount > 0;
            }
            return false;

        case ExpeditionState::Finished:
            return false;
    }
    return false;
}
```
*(Thậm chí anh có thể gọi chính `CanExecuteAction(run, action)` làm chốt kiểm tra đầu tiên bên trong `ApplyExpeditionAction` để luật mở khóa trên giao diện HUD và luật thực thi bên dưới khớp nhau 100% không bao giờ lệch!)*

#### Đáp án Bài H (Cầu nối sang Bài 021: `Reference và const reference`)
Đúng như anh nhận thấy: khi `struct` lồng cả `std::vector<SporeItem>`, việc truyền *pass-by-value* ở mọi hàm chỉ đọc như `PrintExpeditionHud` hay `CanExecuteAction` tạo ra hàng loạt đợt cấp phát và chép chuỗi trên *Heap* hoàn toàn không cần thiết! Ngay ở **Bài 021**, chỉ cần đổi chữ ký hàm chỉ đọc sang **`const DuplioExpedition& run`** và hàm cập nhật sang **`DuplioExpedition& run`**, ta giữ trọn độ an toàn kiểu dữ liệu mà tốc độ truyền tham số nhanh tức thì (`0` lần chép mảng/chuỗi)!
</details>

---

## PHẦN VII. TỔNG KẾT 6 NGUYÊN LÝ CỐT LÕI & CHECKLIST HOÀN THÀNH BÀI 020

### Sáu nguyên lý cốt lõi cần khắc sâu
1. **Dùng `enum class` cho mọi tập trạng thái loại trừ lẫn nhau:** xóa sổ hoàn toàn "rừng biến `bool` mâu thuẫn", con số ma thuật `int` và chuỗi dễ sai chính tả, trong khi vẫn gọn nhẹ đúng `4` byte như một biến `int` dưới phần cứng.
2. **Luôn ưu tiên `enum class` thay cho `enum` kiểu C cổ điển:** bắt buộc gọi qua `TênKiểu::TênGiáTrị` giúp chống đụng độ tên tuyệt đối và chặn mọi phép ép kiểu ngầm sang số nguyên hay so sánh nhầm 2 enum khác loại.
3. **Kỷ luật thép khi viết `switch`:** mọi nhánh `case` không `return` đều phải chốt bằng **`break;`** để chống trôi xuyên tầng (*fallthrough*), và mọi nhánh `case` có khai báo biến cục bộ đều phải bọc trong khối **`{ ... }`** riêng.
4. **Biến trình biên dịch thành vệ sĩ canh sót trạng thái:** khi `switch` trên biến `enum class`, tránh đặt `default:` che mắt bên trong `switch` để cờ cảnh báo (`-Wswitch` / `/W4`) tự động chỉ điểm mọi nơi quên xử lý khi game thêm trạng thái mới.
5. **Vẽ Sơ đồ & Bảng Ma Trận Trạng Thái × Hành Động trước khi code FSM:** xác định rõ *Current State*, *Event/Action*, và *Transition Guard* cho từng ô trong bảng.
6. **Luật bất biến sống còn của FSM (*Validate Before Mutate* & *Terminal Lock*):** hành động sai trạng thái hoặc trượt điều kiện Guard phải bị từ chối trước khi sửa bất kỳ con số nào (không tự đổi `state`, không mất oan tài nguyên); và trạng thái kết thúc `Finished` phải khóa cứng không tự lùi!

### Checklist tự rà soát trước khi bước sang Bài 021 (`Reference và const reference`)
- [ ] Tự định nghĩa được `enum class` chuẩn C++20 (có dấu `;` cuối) và nhúng làm thành viên có giá trị mặc định `{}` trong `struct`.
- [ ] Viết được hàm chuyển đổi `enum class` sang chuỗi hiển thị bằng `switch` không dính lỗi quên `break;` hay lỗi scope biến trong `case`.
- [ ] Tự tay vẽ được sơ đồ 3 trạng thái `Preparing`, `Exploring`, `Finished` cùng các mũi tên chuyển đổi và điều kiện bảo vệ *Guard*.
- [ ] Kiểm chứng được rằng mọi hành động không hợp lệ (kể cả bấm tiếp sau khi đã `Finished`) đều không làm đổi `state` hay làm sai lệch chỉ số.
- [ ] Hoàn thành tự suy luận và đối chiếu các bài tập ở Phần VI.
