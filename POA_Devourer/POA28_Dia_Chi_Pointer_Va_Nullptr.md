# PATH OF AWAKENING — BÀI 028: ĐỊA CHỈ, POINTER VÀ NULLPTR
**Địa Chỉ Bộ Nhớ (`&obj`) · Giải Phẫu Biến Con Trỏ `8 Bytes` (`T*`) · Giải Tham Chiếu (`*ptr`, `ptr->Method()`) · `nullptr` & Nhánh Không Có Mục Tiêu · Hai Vị Trí Của `const` (`const T*` vs `T* const`) · Giải Mã Con Trỏ Ẩn `this` · Đối Chiếu Toàn Diện `Pointer` vs `Reference` (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Phần 04 — Đối tượng và tài nguyên an toàn (*Nền dùng được — Bài thứ 4/8*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:**
  - **Bài 021:** Tham chiếu `T&` và `const T&` (bí danh gắn cứng ngay lúc khai báo, không thể rỗng).
  - **Bài 025:** `class`, `private`/`public`, `method const` và con trỏ ẩn `this`.
  - **Bài 026 & 027:** Vòng đời đối tượng trên Stack, Constructor/Destructor và Value Composition (*Has-A*).
- **Ràng buộc phạm vi của Bài 028 (Đúng chuẩn Đề cương):**
  1. **Không học số học con trỏ (`ptr + 1`, `ptr++`) để làm gameplay** — danh sách nhiều phần tử đã có `std::vector` (Bài 017–018) đảm nhiệm an toàn.
  2. **Chưa cấp phát bộ nhớ động tay (`new`/`delete`) hay smart pointer (`std::unique_ptr`)** (Bài 030). Mọi con trỏ trong bài này đều trỏ tới các đối tượng đang sống đàng hoàng trên Stack (hoặc thành phần của chúng) với vai trò **quan sát / nhắm mục tiêu không sở hữu**.
- **Đích cần đạt của Bài 028:**
  1. **Nhận ra pointer rỗng (`nullptr`)** và có phản xạ thiết kế **nhánh không có mục tiêu** trước mọi thao tác truy cập qua con trỏ.
  2. **Phân biệt dứt khoát biến con trỏ (`8 bytes` chứa địa chỉ) với đối tượng mà nó trỏ tới**: hiểu rõ khi nào đang đổi tờ giấy ghi địa chỉ (`ptr = &other` / `ptr = nullptr`) và khi nào đang đi theo địa chỉ để tác động lên đối tượng gốc (`*ptr`, `ptr->Method()`).
  3. Đọc và dùng chuẩn `T*`, `const T*`, `T* const` và chọn đúng giữa **Value Composition**, **Reference (`T&`)** và **Pointer (`T*`)**.

> [!TIP]
> **Nhịp tự học gợi ý (Chia 6 Chặng × 20–25 phút):**
> Khi kết hợp `class` với `pointer`, C++ mở ra đúng sự biến hóa kỳ diệu mà hầu hết cơ chế gameplay động đều dựa vào: tháp canh `Invader` quét đèn pha khóa mục tiêu lúc có lúc không, hai tháp canh cùng dồn hỏa lực lên chung một `Duplio`, hay thực thể mẹ `Devouka` chuyển dây thần kinh điều khiển từ cá thể `Duplio` này sang cá thể `Duplio` khác ngay giữa trận. Bí quyết để làm chủ con trỏ mà không bao giờ sợ nó chỉ nằm ở một thói quen duy nhất: **luôn vẽ tách riêng ô nhớ `8 bytes` của con trỏ với ô nhớ của đối tượng gốc**.

---

## Bản đồ 6 Chặng Tự Học — Bài 028

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :---: | :---: |
| **Chặng 1** | **Phần I** | Bài toán mục tiêu "lúc có lúc không" mà `T&` bó tay, địa chỉ RAM & 2 khuôn mặt của `&`, giải phẫu biến con trỏ `8 bytes` (`&ptr` vs `ptr` vs `*ptr`), kỷ luật khởi tạo `{nullptr}` & vì sao không dùng số học con trỏ | `01 – 04` | ~20 phút |
| **Chặng 2** | **Phần II** | 3 khuôn mặt của `*`, thứ tự ưu tiên `.` vs `*` sinh ra `ptr->`, bản chất `nullptr` (`std::nullptr_t` vs `0`/`NULL`), chốt chặn nhánh không có mục tiêu & đoản mạch `&&`, truy vết 4 nhịp chiến trường | `05 – 08` | ~25 phút |
| **Chặng 3** | **Phần III** | Quy tắc vạch kẻ `*` cho 2 vị trí `const` (`const T*` vs `T* const`), bảng đối chiếu 8 tiêu chí `Pointer` vs `Reference`, giải mã 100% con trỏ ẩn `this`, giới hạn vòng đời mở đường sang Bài 029 | `09 – 12` | ~20 phút |
| **Chặng 4** | **Phần IV** | 4 bẫy thực tế trên GCC 13.3 + ASan/UBSan: dereference trước khi kiểm `nullptr`, bẫy truyền con trỏ theo giá trị (`ptr = nullptr` vô tác dụng), lấy địa chỉ đối tượng tạm / biến cục bộ, bẫy nạp chồng `0`/`NULL` | `13 – 16` | ~25 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** Lab 01 giải phẫu địa chỉ & `sizeof` 1 file + Lab 02 project `5` file (`InvaderSpotlightTurret` & `DevoukaNeuralLink`) kèm `16` ca thử tự động xanh `100%` Debug/Release | `17 – 20` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Quy trình cùng AI thêm nhánh không có mục tiêu, 8 bài tập thực chiến (truy vết hai con trỏ chéo, chẩn đoán 5 lỗi GCC 13, AI review, tự viết `MyceliumRelayBeacon`, Debugger Watch địa chỉ) & Checklist | `21 – 22` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. ĐỊA CHỈ BỘ NHỚ & BẢN CHẤT CƠ HỌC CỦA BIẾN CON TRỎ

### 01. Hai Bài Toán Gameplay Mà Cả Composition Lẫn Reference `T&` Đều Bó Tay

Ở Bài 021 và Bài 027, anh đã nắm hai công cụ kết nối đối tượng rất an toàn:
- **Value Composition (`BioHealth health_;` bên trong `Duplio`):** `health_` là bộ phận ruột thịt nằm ngay trong bụng `Duplio`, sinh cùng lúc và chết cùng lúc với `Duplio`.
- **Reference (`BioHealth& ref`):** Bí danh gắn chặt vào một đối tượng có sẵn ngay từ giây khai báo.

Bây giờ hãy bước ra chiến trường đêm của *Prototype of Devourer* và thử giải **hai cơ chế cốt lõi** sau bằng hai công cụ cũ:

1. **Tháp đèn pha `InvaderSpotlightTurret` quét bóng tối:**
   - Khi đêm vừa xuống, chưa có sinh vật nào lọt vào chùm sáng → tháp ở trạng thái **không có mục tiêu**.
   - Nhịp 2, `Duplio-DUP01` trườn qua → tháp **khóa mục tiêu vào `DUP01`** và bắn trừ máu chính `DUP01` đó.
   - Nhịp 3, `DUP01` lặn vào hốc tối trong khi `DUP02` lộ diện → tháp **đổi mục tiêu sang `DUP02`**.
   - Nhịp 4, `DUP02` bị bắn gục (`0 HP`) → tháp **nhả khóa trở về trạng thái không có mục tiêu**.
2. **Dây thần kinh `DevoukaNeuralLink` điều khiển `Duplio` không cố định:**
   - Thực thể trung tâm `Devouka` nằm sâu dưới `MyceliumNode`, lần lượt nhập ý thức vào `DUP01`, rút ý thức ra (ngắt kết nối), rồi chuyển sang điều khiển `DUP02`.

Vì sao cả hai công cụ cũ đều bất lực?
- Dùng **Value Composition** (`BioHealth target_;` bên trong tháp canh)? Sai bản chất! Tháp canh sẽ tự đẻ ra một bản sao `Duplio` nằm trong bụng tháp và tự bắn bản sao đó, còn `DUP01` thật ngoài chiến trường chẳng mất giọt máu nào (bẫy bản sao Mục 16 Bài 027!).
- Dùng **Reference** (`BioHealth& target_;` bên trong tháp canh)? Vỡ ngay từ lúc viết code vì **hai luật sắt của Reference** (Bài 021):
  1. **Không tồn tại "tham chiếu rỗng":** Không có cách nào biểu diễn trạng thái *"hiện chưa khóa mục tiêu nào"*.
  2. **Không thể đổi mục tiêu (*cannot reseat*):** Một khi `ref` đã gắn vào `dup01`, phép gán `ref = dup02;` **không làm `ref` chuyển sang trỏ `dup02`**, mà **chép đè toàn bộ máu/tên của `dup02` đè lên xác `dup01`**!

Để biểu diễn một mối liên kết **"có thể rỗng, và có thể đổi sang đối tượng khác bất cứ lúc nào mà không chạm vào đối tượng cũ"**, C++ cung cấp **Con trỏ (*Pointer*)**.

---

### 02. Địa Chỉ Bộ Nhớ (*Memory Address*) & Hai Khuôn Mặt Của Ký Hiệu `&`

Muốn hiểu con trỏ tận gốc rễ phần cứng, ta chỉ cần nhìn RAM đúng như cách CPU nhìn nó:
- Bộ nhớ RAM là một dãy khổng lồ các ô nhớ **`1 byte`** xếp nối đuôi nhau, mỗi byte mang một **mã số vị trí duy nhất** gọi là **địa chỉ bộ nhớ (*memory address*)**, thường được hiển thị ở hệ thập lục phân (ví dụ `0x7ffd4010`).
- Một đối tượng `BioHealth dup01{"DUP-01", 80, 20};` trên máy 64-bit chiếm **`48 bytes`** liên tiếp (ví dụ từ byte `0x7ffd4010` đến byte `0x7ffd403f`).
- Khi C++ nói **"địa chỉ của `dup01`"**, đó chính là **địa chỉ của byte đầu tiên** (`0x7ffd4010`) — còn chuyện đối tượng đó dài `48 bytes` và trường `currentHp_` nằm lệch bao nhiêu byte bên trong đã có kiểu dữ liệu `BioHealth` lo trọn!

Để hỏi C++ *"Đối tượng có tên này đang nằm ở địa chỉ nào trong RAM?"*, ta đặt **toán tử lấy địa chỉ `&` (*address-of operator*)** ngay trước tên đối tượng: **`&dup01`**.

> [!IMPORTANT]
> **Phân biệt dứt điểm 2 khuôn mặt hoàn toàn khác nhau của ký tự `&`:**
> C++ dùng chung ký tự `&` cho hai việc khác hẳn nhau tùy vị trí đứng trong câu lệnh:
> 1. **Đứng ở phần KIỂU DỮ LIỆU** (bên trái tên biến/tham số): khai báo **Tham chiếu (*Reference*)** — Bài 021.
>    ```cpp
>    BioHealth& alias{dup01};          // '&' gắn với kiểu BioHealth -> alias là tham chiếu
>    void Heal(BioHealth& target);     // '&' gắn với kiểu tham số -> truyền tham chiếu
>    ```
> 2. **Đứng ở phần BIỂU THỨC GIÁ TRỊ** (ngay trước một đối tượng đã tồn tại): **Toán tử lấy địa chỉ (*Address-of*)**.
>    ```cpp
>    std::cout << &dup01 << "\n";      // '&' đứng trước đối tượng -> trả về địa chỉ của dup01
>    std::cout << &alias << "\n";      // In ra Y HỆT &dup01 (vì alias chính là dup01!)
>    ```
> Mẹo đọc 1 giây không bao giờ nhầm: **Trước `&` có tên kiểu (`int`, `BioHealth`, `auto`) → Tham chiếu. Trước `&` là dấu `=`, `{`, `(`, `==` hoặc đầu biểu thức → Lấy địa chỉ!**

---

### 03. Giải Phẫu Biến Con Trỏ (`T*`): "Tờ Giấy Ghi Địa Chỉ" vs "Căn Nhà Ở Địa Chỉ Đó"

**Con trỏ (*Pointer*)** có kiểu `T*` (đọc là *"con trỏ tới kiểu `T`"* — ví dụ `BioHealth*`) đơn giản là **một biến thực thụ có nhiệm vụ cất giữ địa chỉ của một đối tượng kiểu `T`**.

Hãy đóng đinh sự khác biệt cơ học giữa **Reference** và **Pointer** trên Stack:
- Một tham chiếu `BioHealth& ref{dup01};` là bí danh ở tầng ngôn ngữ: mọi phép toán lên `ref` đều tác động thẳng vào `dup01` (`sizeof(ref)` trả về `48` — kích thước của `BioHealth`, và `&ref` trả về đúng địa chỉ của `dup01`).
- Ngược lại, một con trỏ `BioHealth* targetPtr{&dup01};` là **một biến độc lập hoàn toàn mới trên Stack**!
  - Trên hệ điều hành **64-bit** (Windows x64, Linux x86-64, macOS arm64), mọi địa chỉ bộ nhớ đều dài `64 bit = 8 bytes`. Vì thế **`sizeof(int*) == sizeof(BioHealth*) == sizeof(Duplio*) == 8 bytes`**, bất kể đối tượng mà nó trỏ tới nặng `4 bytes` hay `10.000 bytes`! *(Trên hệ 32-bit cũ thì con trỏ rộng `4 bytes`.)*
  - Vì `targetPtr` là một biến `8 bytes` nằm trên Stack, **bản thân biến `targetPtr` cũng có địa chỉ ô nhớ riêng của chính nó (`&targetPtr`)** — khác hẳn với con số địa chỉ mà nó đang ghi bên trong (`targetPtr`)!

Hãy ngắm sơ đồ 3 ô nhớ trên Stack khi ta có `dup01`, `dup02` và biến con trỏ `targetPtr`:

```text
 Địa chỉ RAM       Tên biến trên Stack       Kích thước   Nội dung cất bên trong ô nhớ
+---------------+-------------------------+------------+---------------------------------------------+
| 0x7ffd4010    | dup01 (BioHealth)       | 48 bytes   | tag_="DUP-01", hp_=80/80, shield_=20/20     |
+---------------+-------------------------+------------+---------------------------------------------+
| 0x7ffd4040    | dup02 (BioHealth)       | 48 bytes   | tag_="DUP-02", hp_=60/60, shield_=0/0       |
+---------------+-------------------------+------------+---------------------------------------------+
| 0x7ffd4070    | targetPtr (BioHealth*)  |  8 bytes   | 0x7ffd4010  (đang ghi địa chỉ của dup01!)   |
+---------------+-------------------------+------------+---------------------------------------------+
```

Nhìn vào bảng 3 dòng này, **3 biểu thức cốt tử nhất của con trỏ** hiện ra trong vắt không thể nhầm lẫn:
1. **`&targetPtr`** = `0x7ffd4070` → Địa chỉ nơi đặt "tờ giấy nháp" `targetPtr`.
2. **`targetPtr`** = `0x7ffd4010` → Con số địa chỉ đang được viết trên tờ giấy nháp (bằng `&dup01`).
3. **`*targetPtr`** → Hành động đọc địa chỉ `0x7ffd4010` trên tờ giấy rồi **đi tới tận căn nhà ở `0x7ffd4010`**, tức là chạm vào chính đối tượng **`dup01`**!

Và từ đây, hai phép toán mà đề cương yêu cầu anh phân biệt tuyệt đối trở nên hiển nhiên:
- **Đổi con trỏ (`targetPtr = &dup02;`):** CPU chỉ sửa `8 bytes` bên trong ô `0x7ffd4070` từ `0x7ffd4010` thành `0x7ffd4040` (*tẩy tờ giấy nháp, ghi địa chỉ nhà mới*). Căn nhà cũ `dup01` lẫn căn nhà mới `dup02` **không bị chạm tới dù chỉ 1 bit**!
- **Tác động lên đối tượng được trỏ (`targetPtr->ApplyDamage(25);` hoặc `*targetPtr = ...`):** Tờ giấy `targetPtr` giữ nguyên giá trị `0x7ffd4040`, nhưng CPU đi theo địa chỉ đó tới ô `0x7ffd4040` để **trừ máu thật trên `dup02`**!

---

### 04. Kỷ Luật Khởi Tạo `{}` & Vì Sao Gameplay C++20 Không Dùng Số Học Con Trỏ

#### Kỷ luật 1: Cấm tuyệt đối con trỏ chưa khởi tạo (*Wild Pointer*)

Nếu anh viết `BioHealth* wildPtr;` (bỏ quên `{}`) bên trong một hàm, C++ **không tự điền `nullptr`** cho biến cục bộ kiểu con trỏ! `8 bytes` của `wildPtr` sẽ chứa **rác nhị phân ngẫu nhiên** còn sót lại trên Stack (ví dụ `0x00419a7c8820f113`).

Một con trỏ rác như vậy **nguy hiểm gấp mười lần `nullptr`**, bởi vì chốt kiểm tra `if (wildPtr != nullptr)` sẽ thấy con số rác đó *khác 0*, tưởng nhầm là *"À, có mục tiêu hợp lệ rồi!"*, và lao thẳng vào ghi đè lên vùng nhớ lạ — gây sập chương trình hoặc làm hỏng âm thầm một biến khác!

Quy tắc sắt trong toàn lộ trình POA96:
```cpp
BioHealth* lockedTarget{nullptr}; // ✅ Rõ ràng nhất: khởi tạo rỗng tường minh
BioHealth* backupTarget{};        // ✅ Cũng tạo ra nullptr (brace initialization đưa pointer về nullptr)
BioHealth* activeTarget{&dup01};  // ✅ Khởi tạo trỏ ngay vào một đối tượng đang sống
// BioHealth* wildTarget;         // ❌ CẤM TUYỆT ĐỐI!
```

#### Kỷ luật 2: Vì sao Đề cương chốt *"Không học số học con trỏ để làm gameplay"*?

Trong ngôn ngữ C thập niên 1980 (khi chưa có `std::vector`), người ta thường dùng một con trỏ `itemPtr` trỏ vào đầu mảng rồi cộng trừ địa chỉ `itemPtr + 3`, `++itemPtr` (*pointer arithmetic — số học con trỏ*) để nhảy qua từng phần tử. Chỉ cần tính lệch chỉ số `1` đơn vị, `itemPtr + N` lập tức trượt ra ngoài mảng thành lỗi tràn bộ nhớ (*buffer overrun*) khét tiếng.

Trong **C++20 hiện đại làm gameplay**:
- Mọi tập hợp nhiều phần tử (`slots_`, danh sách kẻ địch, danh sách `MyceliumNode`) đều nằm trong **`std::vector<T>`** (hoặc các container chuẩn STL), duyệt an toàn bằng `for (const auto& ...)` hoặc chỉ số đã kiểm biên (Bài 017–018).
- Một con trỏ `T*` trong code gameplay **chỉ trỏ tới ĐÚNG MỘT đối tượng đơn lẻ** (hoặc bằng `nullptr`), không bao giờ cộng trừ `ptr + 1`! Nhờ bỏ hẳn số học con trỏ, 80% tai nạn bộ nhớ kiểu C cổ điển biến mất ngay từ gốc.

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> Trên hệ thống 64-bit, cho `Duplio boss{"DUP-Titan", 200, 50, 180, 3};` (`sizeof(Duplio) == 120 bytes`) và `Duplio* ptr{&boss};`.
> 1. `sizeof(ptr)` bằng bao nhiêu byte và `sizeof(*ptr)` bằng bao nhiêu byte?
> 2. Hai giá trị `ptr` và `&ptr` có bằng nhau không? Mỗi biểu thức đó mang ý nghĩa gì?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> 1. **`sizeof(ptr)` bằng `8 bytes`** (kích thước của bản thân biến con trỏ 64-bit), còn **`sizeof(*ptr)` bằng `120 bytes`** (vì `*ptr` đi tới chính đối tượng `Duplio` được trỏ!).
> 2. **Không bao giờ bằng nhau!** `ptr` là giá trị lưu bên trong biến con trỏ (chính là địa chỉ `&boss`), còn `&ptr` là địa chỉ ô nhớ `8 bytes` riêng trên Stack nơi bản thân biến `ptr` đang nằm.
> </details>

---

# CHẶNG 2 — PHẦN II. TRUY CẬP QUA CON TRỎ, `nullptr` & NHÁNH KHÔNG CÓ MỤC TIÊU

### 05. Giải Tham Chiếu `*ptr` Và Toán Tử Mũi Tên `ptr->Method()`

Khi đã nắm tờ giấy ghi địa chỉ `BioHealth* ptr{&dup01};` (và chắc chắn tờ giấy không rỗng!), làm sao ta đi tới `dup01` để đọc máu hoặc gây sát thương?

#### 1. Toán tử giải tham chiếu `*ptr` (*Dereference / Indirection Operator*)

Đặt dấu `*` trước biến con trỏ `ptr` có nghĩa là: *"Hãy đi theo địa chỉ ghi trong `ptr` để lấy ra chính đối tượng gốc ở đích đến"*. Kết quả của `*ptr` là một tham chiếu lvalue tới chính `dup01`!

*(Tương tự dấu `&`, hãy phân biệt nhanh **3 vai trò của dấu `*`**: `a * b` là phép nhân hai số; `BioHealth* ptr` ở phần kiểu là khai báo biến con trỏ; `*ptr` ở phần biểu thức là đi tới đối tượng gốc!)*

#### 2. Vì sao cần toán tử mũi tên `ptr->` thay cho `*ptr.`?

Nếu `*ptr` chính là đối tượng `dup01`, hẳn anh sẽ tự hỏi: *"Sao không viết `*ptr.CurrentHp()` cho xong mà C++ phải đẻ thêm dấu mũi tên `->`?"*

Hãy thử gõ `*ptr.CurrentHp()` vào GCC 13.3, trình biên dịch sẽ nổ lỗi ngay lập tức:
```text
error: request for member 'CurrentHp' in 'ptr', which is of pointer type 'const BioHealth*' (maybe you meant to use '->' ?)
```
Lý do nằm ở **bảng độ ưu tiên toán tử**: dấu chấm `.` có độ ưu tiên **cao hơn** dấu sao `*`!
- Viết `*ptr.CurrentHp()` bị trình biên dịch gom nhóm thành **`*(ptr.CurrentHp())`** — nó cố tìm phương thức `.CurrentHp()` trên *tờ giấy `8 bytes` `ptr`*, mà bản thân tờ giấy địa chỉ thì làm gì có máu hay giáp!
- Muốn ép dấu `*` chạy trước dấu `.`, anh phải bọc ngoặc tròn: **`(*ptr).CurrentHp()`**.
- Vì viết `(*ptr).` lặp đi lặp lại rất mỏi tay và rối mắt, C++ định nghĩa toán tử mũi tên **`->`** làm chữ viết tắt tương đương 100%:

```cpp
ptr->CurrentHp()          // Chính xác bằng (*ptr).CurrentHp()
ptr->ApplyDamage(20)      // Chính xác bằng (*ptr).ApplyDamage(20)
```

Khi ghép chuỗi truy cập xuyên nhiều tầng (kết hợp Composition Bài 027 với Pointer Bài 028), quy tắc chọn `.` hay `->` chỉ gói trong 1 câu:
> **Vế bên trái đang là CON TRỎ (`T*`) → dùng `->`. Vế bên trái đang là ĐỐI TƯỢNG hoặc THAM CHIẾU (`T` / `T&`) → dùng `.`!**
> Ví dụ: `turretPtr->TurretHealth().CurrentHp()` (`turretPtr` là con trỏ nên dùng `->`; kết quả của `TurretHealth()` là `const BioHealth&` nên bước tiếp theo dùng `.`!).

---

### 06. `nullptr` Là Gì? Vì Sao C++20 Dùng `nullptr` Thay Hẳn Cho `0` Và `NULL`?

**`nullptr`** là từ khóa chuẩn của C++ (ra đời từ C++11) biểu diễn **giá trị con trỏ rỗng (*null pointer literal*)** — mang cam kết rõ ràng của ngôn ngữ: **`nullptr` không bao giờ là địa chỉ của bất kỳ đối tượng hợp lệ nào trong bộ nhớ**.

Nếu anh từng đọc sách C hoặc C++98 cũ, anh sẽ thấy người xưa hay viết `BioHealth* p = 0;` hoặc `BioHealth* p = NULL;`. Trong C++20 hiện đại, **tuyệt đối chỉ dùng `nullptr`**, không dùng `0` hay `NULL`, vì một lý do kỹ thuật rất sắc bén về hệ thống kiểu:
- Số `0` có kiểu **`int`**, và macro `NULL` của C trong C++ thực chất cũng được định nghĩa là số nguyên `0` hoặc `0L` (`long`), **không phải kiểu con trỏ**!
- Còn `nullptr` có kiểu đặc biệt riêng là **`std::nullptr_t`**: nó chuyển đổi ngầm được sang *mọi kiểu con trỏ* (`BioHealth*`, `const Duplio*`...), nhưng **không bao giờ bị hiểu nhầm thành số nguyên `int`**!

Hãy xem tai nạn thực tế khi một lớp có hai hàm nạp chồng (*function overloading*):
```cpp
void SelectChannel(int slotIndex);            // Chọn khe số 0, 1, 2...
void SelectChannel(const BioHealth* target);  // Chọn theo con trỏ mục tiêu (hoặc rỗng)

SelectChannel(0);        // ❌ TAI NẠN ÂM THẦM: gọi vào SelectChannel(int) với slotIndex = 0!
SelectChannel(NULL);     // ❌ LỖI BIÊN DỊCH trên GCC 13: call of overloaded 'SelectChannel(NULL)' is ambiguous!
SelectChannel(nullptr);  // ✅ CHÍNH XÁC 100%: gọi thẳng vào SelectChannel(const BioHealth*)!
```

---

### 07. Kiểm Tra Trước Khi Dùng & Thiết Kế "Nhánh Không Có Mục Tiêu"

Chuyện gì thực sự xảy ra nếu một con trỏ đang mang giá trị `nullptr` mà code lại cố giải tham chiếu nó (`nullPtr->ApplyDamage(10)` hoặc `*nullPtr`)?

1. **Ở mức phần cứng & hệ điều hành:** Hệ điều hành hiện đại (Windows / Linux) cố tình **khóa cứng trang bộ nhớ ở địa chỉ `0x0`** không cho phép bất kỳ chương trình nào đọc hay ghi. Ngay khoảnh khắc CPU chạm vào vùng `0x0`, phần cứng quản lý bộ nhớ (*MMU*) giật cầu dao báo lỗi:
   - Trên Windows / Visual Studio: **`Exception thrown: read access violation. target was nullptr (0xC0000005)`**.
   - Trên Linux: **`Segmentation fault (core dumped)`**.
2. **Ở mức chuẩn ngôn ngữ C++:** Giải tham chiếu `nullptr` là **Undefined Behavior (UB)**. Nguy hiểm ở chỗ: khi bật tối ưu hóa Release (`-O2`), trình biên dịch được phép suy luận ngược rằng *"Vì lập trình viên đã viết `*ptr` ở dòng 1, nên `ptr` chắc chắn không thể là `nullptr`"* — và từ đó nó có quyền **xóa sạch câu lệnh `if (ptr == nullptr)` mà anh đặt muộn ở dòng 3**!

Vì vậy, kỷ luật bắt buộc mỗi khi làm việc với con trỏ là: **Luôn kiểm tra khác `nullptr` TRƯỚC bất kỳ dấu `*` hoặc `->` nào, và thiết kế rõ ràng hành vi của "nhánh không có mục tiêu"!**

#### Hai mẫu viết chốt chặn `nullptr` chuẩn xác nhất

**Mẫu 1 — Chốt chặn đầu hàm (*Guard Clause* — khuyên dùng cho mọi hành động gameplay):**
```cpp
TurretFireReport InvaderSpotlightTurret::FireSpotlightPulse() {
    // Chốt chặn nhánh không có mục tiêu NGAY ĐẦU HÀM:
    if (lockedTarget_ == nullptr) {
        return TurretFireReport{false, false, 0, false}; // Báo rõ: không bắn, không có mục tiêu!
    }

    // Từ dòng này trở xuống, lockedTarget_ ĐÃ ĐƯỢC CHỨNG MINH khác nullptr!
    const DamageReport dmg{lockedTarget_->ApplyDamage(pulseDamage_)};
    // ...
}
```
*(Ghi chú đọc code: Trong C++, khi đặt con trỏ vào biểu thức điều kiện, `if (ptr)` tương đương `if (ptr != nullptr)` và `if (!ptr)` tương đương `if (ptr == nullptr)`. Khi tự viết luật ở giai đoạn nền tảng, viết tường minh `!= nullptr` / `== nullptr` giúp ý đồ "kiểm tra không có mục tiêu" nổi bật rõ ràng nhất; đồng thời anh đọc hiểu mượt cả cách viết tắt `if (ptr)` khi đọc code AI hay thư viện chuẩn.)*

**Mẫu 2 — Kiểm tra kết hợp trên một dòng bằng phép đoản mạch `&&` (*Short-Circuit Evaluation*):**
```cpp
// ✅ ĐÚNG THỨ TỰ: kiểm tra khác nullptr ở VẾ TRÁI trước, rồi mới gọi '->' ở VẾ PHẢI!
if (candidate != nullptr && candidate->IsAlive()) {
    // Nếu candidate == nullptr, vế trái là false -> C++ DỪNG NGAY, KHÔNG BAO GIỜ chạy vế phải!
}

// ❌ ĐẢO NGƯỢC CHẾT NGƯỜI:
if (candidate->IsAlive() && candidate != nullptr) {
    // Vế trái chạy trước -> nổ Access Violation / Segfault ngay khi candidate == nullptr!
}
```

---

### 08. Lần Theo Đối Tượng Được Trỏ Tới Qua 4 Nhịp Chiến Trường

Hãy áp dụng toàn bộ Chặng 1–2 để lần theo từng bước biến đổi bộ nhớ khi một tháp canh `InvaderSpotlightTurret` (`pulseDamage_ = 25`) đối đầu với hai cá thể `Duplio` trên Stack:
- `dup01`: `"DUP-01"`, `80/80 HP`, `10/10 Shield` (nằm tại địa chỉ giả định `0x1000`).
- `dup02`: `"DUP-02"`, `50/50 HP`, `0/0 Shield` (nằm tại địa chỉ giả định `0x2000`).
- Bên trong `turret` có biến thành viên `BioHealth* lockedTarget_{nullptr};`.

```mermaid
sequenceDiagram
    participant Main as " Kich ban chien truong "
    participant Turret as "turret (lockedTarget_)"
    participant D1 as "dup01 @ 0x1000"
    participant D2 as "dup02 @ 0x2000"

    Main->>Turret: 1. FireSpotlightPulse() (luc khoi dau)
    Note over Turret: lockedTarget_ == nullptr -> Nhanh KHONG CO MUC TIEU!
    Turret-->>Main: fired = false, damageDealt = 0

    Main->>Turret: 2. AcquireTarget(&dup01)
    Note over Turret: lockedTarget_ = 0x1000
    Main->>Turret: FireSpotlightPulse()
    Turret->>D1: lockedTarget_->ApplyDamage(25)
    D1-->>Turret: -10 Shield, -15 HP (con 65/80 HP)

    Main->>Turret: 3. AcquireTarget(&dup02)
    Note over Turret: Doi to giay: lockedTarget_ = 0x2000 (dup01 DUNG YEN!)
    Main->>Turret: FireSpotlightPulse()
    Turret->>D2: lockedTarget_->ApplyDamage(25)
    D2-->>Turret: -25 HP (con 25/50 HP)

    Main->>Turret: 4. FireSpotlightPulse() lan nua len dup02
    Turret->>D2: lockedTarget_->ApplyDamage(25)
    D2-->>Turret: -25 HP -> 0/50 HP (becameFatal = true!)
    Note over Turret: Muc tieu da guc -> tu nha khoa lockedTarget_ = nullptr!
```

Đối chiếu trạng thái 3 vùng nhớ sau từng nhịp:

| Thời điểm | Giá trị `turret.lockedTarget_` | Trạng thái `dup01` (`@0x1000`) | Trạng thái `dup02` (`@0x2000`) | Điều thực sự diễn ra trong RAM |
| :--- | :---: | :---: | :---: | :--- |
| **Khởi tạo** | `nullptr` | `80 HP, 10 Sh` | `50 HP, 0 Sh` | Chưa trỏ vào đâu cả. |
| **Nhịp 1:** `FireSpotlightPulse()` | `nullptr` | `80 HP, 10 Sh` | `50 HP, 0 Sh` | Chạm nhánh `lockedTarget_ == nullptr` → thoát sạch sẽ. |
| **Nhịp 2:** `Acquire(&dup01)` + `Fire()` | `0x1000` (`&dup01`) | **`65 HP, 0 Sh`** | `50 HP, 0 Sh` | Đi theo `0x1000` trừ giáp và máu của chính `dup01`. |
| **Nhịp 3:** `Acquire(&dup02)` + `Fire()` | `0x2000` (`&dup02`) | `65 HP, 0 Sh` *(nguyên!)* | **`25 HP, 0 Sh`** | `8 bytes` của `lockedTarget_` đổi sang `0x2000`; phát bắn trừ máu `dup02`. |
| **Nhịp 4:** `Fire()` kết liễu `dup02` | **`nullptr`** *(tự nhả!)* | `65 HP, 0 Sh` | **`0 HP, 0 Sh`** | `dup02` về `0 HP` → tháp tự gán `lockedTarget_ = nullptr` để nhịp 5 không bắn tiếp vào xác chết! |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Nếu có thêm một tháp canh thứ hai `eastTurret` (`pulseDamage_ = 20`) cũng gọi `eastTurret.AcquireTarget(&dup01)` ngay sau Nhịp 2 của bảng trên rồi bấm `eastTurret.FireSpotlightPulse()`, thì sau phát bắn đó máu của `dup01` còn bao nhiêu?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> Máu của `dup01` giảm từ `65 HP` xuống **`45 / 80 HP`**! Vì cả `turret.lockedTarget_` lẫn `eastTurret.lockedTarget_` đều đang giữ cùng một địa chỉ `0x1000` của đối tượng `dup01` duy nhất trên Stack — hai tháp canh cùng dồn sát thương trực tiếp lên đúng một sinh vật mà không hề nhân bản dữ liệu.
> </details>

---

# CHẶNG 3 — PHẦN III. HAI VỊ TRÍ CỦA `const`, ĐỐI CHIẾU `POINTER` VS `REFERENCE` & GIẢI MÃ `this`

### 09. Quy Tắc "Vạch Kẻ Dấu `*`": Đọc Chuẩn `const T*` vs `T* const`

Ở Bài 021, tham chiếu chỉ có một chỗ đặt `const` (`const BioHealth&`) vì bản thân tham chiếu vốn đã khóa cứng không đổi mục tiêu được. Nhưng với con trỏ, có tới **hai thực thể riêng biệt** trong bộ nhớ (Mục 03): **(1) Đối tượng ở đích đến** và **(2) Tờ giấy `8 bytes` ghi địa chỉ**. Vì vậy từ khóa `const` có thể khóa cái thứ nhất, khóa cái thứ hai, hoặc khóa cả hai!

Mẹo đọc chuẩn xác 100% không bao giờ quên là **lấy dấu `*` làm vạch ngăn cách**:
- `const` nằm **BÊN TRÁI dấu `*`** → khóa **ĐỐI TƯỢNG ĐƯỢC TRỎ** (*không được sửa máu/trạng thái qua con trỏ này, nhưng tờ giấy được đổi sang mục tiêu khác*).
- `const` nằm **BÊN PHẢI dấu `*`** → khóa **TỜ GIẤY CON TRỎ** (*không được đổi sang địa chỉ khác, nhưng được sửa đối tượng ở địa chỉ đó*).

| Cú pháp khai báo | Tên gọi chuẩn | Đổi mục tiêu được không? (`ptr = &other` / `nullptr`) | Sửa đối tượng qua `ptr` được không? (`ptr->ApplyDamage(...)`) | Trỏ tới một `const BioHealth` được không? | Tần suất & Vai trò trong game |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **`BioHealth* ptr`** | Pointer to non-const | ✅ Được | ✅ Được | ❌ Cấm | Rất hay dùng: Tháp canh nhắm bắn trừ máu mục tiêu, dây thần kinh hồi máu cho `Duplio`. |
| **`const BioHealth* ptr`** *(hay `BioHealth const*`)* | **Pointer to `const`** *(Con trỏ tới hằng)* | ✅ Được | ❌ **Cấm** (chỉ gọi được `method const`) | ✅ Được | **Phổ biến nhất cho truy vấn/HUD/Radar:** Quan sát mục tiêu lúc có lúc rỗng mà cam kết không làm biến đổi mục tiêu! |
| **`BioHealth* const ptr{&a}`** | **`const` pointer** *(Con trỏ hằng)* | ❌ **Cấm** (phải gắn ngay lúc khai báo) | ✅ Được | ❌ Cấm | Ít viết tay (vì khi không cần `nullptr` thì dùng `BioHealth&` gọn hơn), nhưng chính là kiểu của **`this`** trong method thường! |
| **`const BioHealth* const ptr{&a}`** | `const` pointer to `const` | ❌ **Cấm** | ❌ **Cấm** | ✅ Được | Khóa cả hai; chính là kiểu của **`this`** bên trong `method const`! |

Hãy nhìn quy tắc an toàn một chiều của `const` được trình biên dịch bảo vệ chặt chẽ:
- Một `const BioHealth* radar` có thể nhận địa chỉ của **cả đối tượng thường (`&dup01`) lẫn đối tượng hằng (`&constNodeCore`)** — vì radar tự cam kết chỉ đọc, không phá hoại gì.
- Ngược lại, nếu anh có `const BioHealth constNodeCore{"NODE-Core", 500, 0};` mà cố gán `BioHealth* attacker{&constNodeCore};`, trình biên dịch **cấm ngay lập tức** (`invalid conversion from 'const BioHealth*' to 'BioHealth*'`) để ngăn kẻ tấn công dùng con trỏ thường bắn thủng đối tượng `const`!

---

### 10. Đối Chiếu Toàn Diện `Pointer` vs `Reference` & Cây Quyết Định Chọn Công Cụ 5 Giây

Đặt `Pointer` (Bài 028) cạnh `Reference` (Bài 021), anh sẽ thấy chúng không phải hai công cụ giẫm chân nhau, mà bổ khuyết chính xác vào chỗ khuyết của nhau:

| Tiêu chí | Reference (`T&` / `const T&`) — Bài 021 | Pointer (`T*` / `const T*`) — Bài 028 |
| :--- | :--- | :--- |
| **1. Có trạng thái rỗng ("không có mục tiêu") không?** | ❌ **Không** — luôn phải gắn với 1 đối tượng lúc khai báo. | ✅ **Có (`nullptr`)** — biểu diễn tự nhiên mục tiêu vắng mặt. |
| **2. Đổi sang đối tượng khác giữa chừng được không?** | ❌ **Không** (`ref = b` là ghi đè giá trị lên đối tượng cũ!). | ✅ **Có** (`ptr = &b` hoặc `ptr = nullptr` chỉ đổi `8 bytes` địa chỉ). |
| **3. Bản chất ô nhớ & địa chỉ riêng** | Là bí danh của đối tượng gốc (`&ref == &obj`). | Là biến `8 bytes` độc lập có địa chỉ riêng (`&ptr != ptr`). |
| **4. Cú pháp truy cập thành viên** | Dùng dấu chấm trực tiếp: `ref.CurrentHp()`. | Phải qua `->` hoặc `(*ptr).`: `ptr->CurrentHp()`. |
| **5. Trách nhiệm kiểm tra rỗng trước khi dùng** | **Không cần** — người nhận `T&` yên tâm đối tượng đã hiện diện. | **Bắt buộc** kiểm tra `ptr != nullptr` trước mọi `*` / `->`! |
| **6. Nhận đối tượng tạm (*rvalue*) khi chỉ đọc?** | ✅ `const BioHealth&` nhận được `BioHealth{"TMP", 10, 0}`. | ❌ C++ **cấm lấy địa chỉ đối tượng tạm** (`&BioHealth{...}` lỗi biên dịch!). |
| **7. Lưu làm thành viên `class` cho liên kết động?** | ❌ Bất tiện (khóa cứng suốt đời object, làm hỏng phép gán mặc định của class). | ✅ **Rất chuẩn** cho liên kết không sở hữu có thể đổi/ngắt (`lockedTarget_`). |
| **8. Trả về từ hàm tìm kiếm có thể thất bại?** | ❌ Không trả về "không tìm thấy" được. | ✅ Trả về `T*` / `const T*` (tìm thấy trả `&obj`, thất bại trả `nullptr`). |

#### Cây quyết định 3 câu hỏi khi thiết kế hàm và lớp C++20

```mermaid
flowchart TD
    Q1{"1. Doi tuong B co phai bo phan ruot thit sinh-tu cung A khong?"}
    A1["Dung VALUE COMPOSITION (Bai 027): khai bao truc tiep 'B part_;'"]
    Q2{"2. Lien ket / tham so nay LUON LUON phai co mat va KHONG can doi muc tieu?"}
    A2["Dung REFERENCE (Bai 021): 'const B&' (chi doc) hoac 'B&' (can sua)"]
    A3["Dung POINTER (Bai 028): 'const B*' (chi quan sat) hoac 'B*' (can tac dong), khoi tao {nullptr} va kiem tra != nullptr!"]

    Q1 -- "Co (Has-A)" --> A1
    Q1 -- "Khong (chi tuong tac / nham muc tieu)" --> Q2
    Q2 -- "Luon co mat" --> A2
    Q2 -- "Co the khong ton tai HOAC can doi muc tieu" --> A3
```

---

### 11. Giải Mã 100% Con Trỏ Ẩn `this` & Con Trỏ Thành Viên "Liên Kết Lỏng Không Sở Hữu"

#### 1. Mảnh ghép hoàn tất từ Bài 025: `this` thực chất mang kiểu gì?

Ở Bài 025 (Mục 09), khi học `class BioHealth`, anh đã biết mọi phương thức không tĩnh đều âm thầm nhận một tham số ẩn tên là **`this`** để biết đang thao tác trên `scout` hay trên `nodeCore`. Giờ đã nắm bảng `const` ở Mục 09, anh nhìn thấu tận đáy cơ chế của trình biên dịch:
- Bên trong một **method thường** (`DamageReport BioHealth::ApplyDamage(int rawDamage)`), tham số ẩn `this` chính là **`BioHealth* const this`** (con trỏ hằng trỏ tới đối tượng đang gọi hàm — không đổi `this` sang đối tượng khác được, nhưng sửa `this->currentHp_` được!).
- Bên trong một **`method const`** (`int BioHealth::CurrentHp() const`), chữ `const` ở cuối hàm chính là lệnh biến `this` thành **`const BioHealth* const this`**!
- Và bây giờ anh hiểu vì sao ở Bài 025 & 027, khi gọi hàm không `const` trên một đối tượng `const`, GCC lại in câu thông báo từng làm người mới bối rối:
  `error: passing 'const BioHealth' as 'this' argument discards qualifiers`
  Dịch sát nghĩa cơ học: *"Anh đang đưa địa chỉ `const BioHealth*` vào tham số ẩn `this` vốn đòi `BioHealth*`, làm đánh rơi mất khóa bảo vệ `const`!"* — Không còn một chữ nào là "phép thuật đen" nữa!

#### 2. Con trỏ làm biến thành viên: Liên kết lỏng không sở hữu (*Non-owning Association*)

Hãy so sánh hai biến thành viên nằm cạnh nhau bên trong `class InvaderSpotlightTurret` của Lab 02:

```cpp
class InvaderSpotlightTurret {
    // ...
private:
    BioHealth turretHealth_;              // (1) Value Composition (Bài 027): SỞ HỮU!
    BioHealth* lockedTarget_{nullptr};    // (2) Non-owning Pointer (Bài 028): KHÔNG SỞ HỮU!
    int pulseDamage_{15};
};
```

Sự đối lập về vòng đời giữa dòng `(1)` và dòng `(2)` là cốt tủy của kiến trúc C++:
- Khi `InvaderSpotlightTurret` sinh ra: `turretHealth_` được khởi tạo ngay bên trong tháp; còn `lockedTarget_` chỉ là `8 bytes` mang giá trị `nullptr` (chẳng tạo ra con `Duplio` nào cả).
- Khi `InvaderSpotlightTurret` bị phá hủy (ra khỏi phạm vi `{}`): `~InvaderSpotlightTurret()` tự động gọi `~BioHealth()` để hủy `turretHealth_` của tháp; nhưng với `lockedTarget_`, trình biên dịch **chỉ thu hồi `8 bytes` tờ giấy ghi địa chỉ**, còn đối tượng `Duplio` ngoài chiến trường mà nó đang trỏ tới **vẫn sống nguyên vẹn 100%**! (Được kiểm chứng trực tiếp ở **`CA-16`** của Lab 02.)

---

### 12. Ranh Giới Trung Thực Về Vòng Đời (Mở Đường Nhận Biết Cho Bài 029)

Trước khi sang Chặng 4, có một sự thật kỹ thuật em muốn chốt thật rõ để anh không bao giờ mang ảo giác an toàn sai lầm:

> Phép kiểm tra **`if (ptr != nullptr)` chỉ chứng minh tờ giấy `ptr` đang có ghi một con số địa chỉ khác rỗng** — nó **KHÔNG có khả năng tự biết đối tượng ở địa chỉ đó hiện còn sống hay đã bị hủy**!

Hãy hình dung: nếu `turret` đứng ở phạm vi ngoài, còn một `Duplio` tạm bợ sinh ra trong một cặp ngoặc `{ ... }` bên trong; `turret.AcquireTarget(&shortLivedDup)` ghi lại địa chỉ `0x7ffd5000`. Ngay khi ra khỏi dấu `}`, `shortLivedDup` bị destructor hủy xong, nhưng biến `turret.lockedTarget_` bên ngoài **không tự động biến thành `nullptr`** — nó vẫn giữ con số `0x7ffd5000` trỏ vào vùng đất chết (*dangling pointer — con trỏ treo*).

Vì thế:
- Trong phạm vi **Bài 028**, ta giữ kỷ luật vòng đời sạch sẽ: **các mục tiêu (`Duplio`) được khai báo ở phạm vi sống bao trùm (lâu hơn hoặc bằng) tháp canh/dây thần kinh đang trỏ tới chúng**, hoặc phải chủ động gọi `ClearTarget()` / `Disconnect()` trước khi mục tiêu rời phạm vi.
- Ngay bài kế tiếp — **Bài 029 (`Ownership và tham chiếu hết hiệu lực`)** — chúng ta sẽ mổ xẻ trực diện toàn bộ hiện tượng *dangling pointer / dangling reference*, cả bẫy `std::vector` cấp phát lại làm mất hiệu lực địa chỉ, cùng cách dùng Sanitizer tóm gọn chúng!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Cho `BioHealth a{"DUP-A", 80, 0};`, `BioHealth b{"DUP-B", 60, 0};`. Hãy cho biết từng dòng có dấu `(?)` dưới đây **biên dịch được hay báo lỗi**, và vì sao:
> ```cpp
> const BioHealth* p1{&a};
> p1 = &b;                  // (?1)
> p1->ApplyDamage(10);      // (?2)
>
> BioHealth* const p2{&a};
> p2->ApplyDamage(10);      // (?3)
> p2 = &b;                  // (?4)
> ```
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> - **`(?1)` Biên dịch ĐƯỢC:** `p1` có `const` bên trái dấu `*` (*con trỏ tới hằng*), bản thân tờ giấy `p1` không bị khóa nên đổi sang `&b` hợp lệ.
> - **`(?2)` LỖI BIÊN DỊCH:** `p1` cấm sửa đối tượng ở đích đến, mà `ApplyDamage` không phải `method const`.
> - **`(?3)` Biên dịch ĐƯỢC:** `p2` có `const` bên phải dấu `*` (*con trỏ hằng*), đối tượng đích không bị khóa nên gọi `ApplyDamage` hợp lệ.
> - **`(?4)` LỖI BIÊN DỊCH:** bản thân tờ giấy `p2` bị khóa hằng nên cấm đổi sang địa chỉ `&b` (`assignment of read-only variable 'p2'`).
> </details>

---

# CHẶNG 4 — PHẦN IV. 4 BẪY CON TRỎ & `nullptr` THỰC TẾ TRÊN TRÌNH BIÊN DỊCH

*(Mọi thông báo lỗi biên dịch và báo cáo sập chương trình dưới đây đều được chạy thật trên GCC 13.3 cùng AddressSanitizer / UndefinedBehaviorSanitizer `-fsanitize=address,undefined`.)*

### 13. Bẫy 1 — Giải Tham Chiếu Trước Khi Kiểm Tra `nullptr` & Bí Mật Con Số `0x00000024`

Khi viết điều kiện kết hợp hoặc khi nhờ AI thêm nhánh kiểm tra rỗng vào hàm có sẵn, lỗi chết người hay gặp nhất là **chạm vào `->` trước khi kịp hỏi `!= nullptr`**:

```cpp
// ❌ SAI THỨ TỰ ĐOẢN MẠCH: vế trái chạy trước -> nổ ngay khi target == nullptr!
int CrashWrongShortCircuit(const BioHealth* target) {
    if (target->IsAlive() && target != nullptr) {
        return target->CurrentHp();
    }
    return 0;
}
```

Khi gọi `CrashWrongShortCircuit(nullptr)` với cờ `-fsanitize=address,undefined`, bộ dò lỗi in ra hai dòng chẩn đoán cực kỳ đắt giá:

```text
runtime error: member call on null pointer of type 'const struct BioHealth'
bio_health.cpp:94:12: runtime error: member access within null pointer of type 'const struct BioHealth'
ERROR: AddressSanitizer: SEGV on unknown address 0x000000000024
The signal is caused by a READ memory access.
Hint: address points to the zero page.
    #0 in BioHealth::IsAlive() const bio_health.cpp:94
    #1 in CrashWrongShortCircuit(BioHealth const*) verify_poa28_traps.cpp:56
```

> [!TIP]
> **Kinh nghiệm đọc Crash Log thực chiến (Vì sao `nullptr` lại nổ ở địa chỉ `0x00000024` chứ không phải `0x0`?):**
> Rất nhiều người mới khi thấy Visual Studio hay ASan báo lỗi đọc bộ nhớ tại `0x00000024` (hoặc `0x00000008`, `0x00000010`) liền bối rối: *"Ủa, con trỏ của tôi khác `0` mà?"*
> Không phải đâu! Hãy cộng kích thước các thành viên đầu tiên của `BioHealth` trên máy 64-bit:
> - `ownerTag_` (`std::string`) nằm ở độ lệch `0 .. 31` (`32 bytes`).
> - `maxHp_` (`int`) nằm ở độ lệch `32 .. 35` (`4 bytes`).
> - `currentHp_` (`int` — biến mà `IsAlive()` đọc!) nằm ở độ lệch **`36`**, đổi sang hệ thập lục phân chính là **`0x24`**!
>
> Khi `this == nullptr` (`0x0`), CPU tính địa chỉ của `this->currentHp_` bằng `0x0 + 0x24 = 0x00000024`! Vì vậy, bất cứ khi nào anh thấy lỗi Access Violation / SEGV tại một **địa chỉ rất nhỏ gần `0x0` (`0x00` đến vài trăm byte — gọi là *zero page*)**, hãy nghĩ ngay `99%` tới một **con trỏ `nullptr` bị gọi `->`**!

---

### 14. Bẫy 2 — Truyền Con Trỏ Theo Giá Trị Rồi Gán `ptr = nullptr` Trong Hàm

Đây là phép thử tốt nhất để kiểm tra xem một lập trình viên đã thực sự phân biệt được **tờ giấy ghi địa chỉ** với **căn nhà ở địa chỉ đó** hay chưa:

```cpp
// ❌ HÀM VÔ TÁC DỤNG: muốn xóa con trỏ của người gọi về nullptr nhưng truyền theo giá trị!
void BrokenResetPointer(BioHealth* localCopyPtr) {
    localCopyPtr = nullptr; // Chỉ tẩy tờ giấy BẢN SAO cục bộ 8 bytes của hàm này!
}

int main() {
    BioHealth dup01{"DUP-01", 80, 0};
    BioHealth* turretLock{&dup01};

    BrokenResetPointer(turretLock);
    // Ở đây: turretLock VẪN BẰNG &dup01 (KHÔNG HỀ VỀ nullptr)!
}
```

**Lần theo Stack để thấy vì sao:**
1. Trong `main`, biến `turretLock` (`8 bytes` tại ô `0x7ffd4070`) chứa địa chỉ `&dup01` (`0x7ffd4010`).
2. Khi gọi `BrokenResetPointer(turretLock)`, C++ **chép `8 bytes` giá trị `0x7ffd4010` sang một ô nhớ tham số mới** `localCopyPtr` (nằm ở `0x7ffd4030` trong khung hàm con).
3. Nếu hàm con gọi `localCopyPtr->ApplyDamage(10)`, nó đi tới `0x7ffd4010` nên trừ máu `dup01` thật. **Nhưng** khi hàm con viết `localCopyPtr = nullptr;`, nó chỉ ghi số `0` vào ô `0x7ffd4030` của riêng nó — ô `0x7ffd4070` (`turretLock`) ở `main` không hề hấn gì!

**Cách thiết kế chuẩn hướng đối tượng:** Con trỏ `lockedTarget_` là trạng thái `private` của lớp `InvaderSpotlightTurret`, nên thao tác xóa mục tiêu phải là **phương thức của chính lớp đó**: `turret.ClearTarget();` (bên trong gán thẳng `this->lockedTarget_ = nullptr;`).

---

### 15. Bẫy 3 — Lấy Địa Chỉ Đối Tượng Tạm (`&T{...}`) & Trả Con Trỏ Tới Biến Cục Bộ

Ở Bài 026, anh đã gặp hai cái bẫy thời gian sống với tham chiếu. Khi sang con trỏ, trình biên dịch GCC 13.3 phản ứng với hai bẫy này như sau:

#### (a) Lấy địa chỉ của một đối tượng tạm (*rvalue*) → Lỗi biên dịch ngay tại chỗ!

```cpp
// ❌ LỖI BIÊN DỊCH: cố lấy địa chỉ của đối tượng tạm sắp chết ở cuối câu lệnh!
const BioHealth* p{&BioHealth{"TMP", 50, 0}};
```
Thông báo GCC 13.3:
```text
error: taking address of rvalue [-fpermissive]
   29 |     const BioHealth* p{&BioHealth{"TMP", 50, 0}};
      |                         ^~~~~~~~~~~~~~~~~~~~~~~
```
C++ cố ý cấm toán tử `&` đặt trước một *rvalue* (đối tượng tạm không tên), vì ngay ở dấu `;`, đối tượng tạm bị hủy sẽ biến `p` thành con trỏ treo ngay từ dòng đầu tiên!

#### (b) Trả về địa chỉ của biến cục bộ từ trong hàm (`return &local;`) → Cảnh báo `-Wreturn-local-addr`!

```cpp
// ❌ CON TRỎ TREO 100%: local chết ngay khi hàm kết thúc!
BioHealth* SpawnBrokenLocalPtr() {
    BioHealth local{"DUP-Local", 60, 0};
    return &local;
}
```
Thông báo GCC 13.3 (thành lỗi cứng dưới `-Werror`):
```text
warning: address of local variable 'local' returned [-Wreturn-local-addr]
   37 |     return &local;
      |            ^~~~~~
```
Nếu hàm muốn **tạo mới và trả ra một đối tượng hoàn chỉnh**, hãy trả **theo giá trị** `BioHealth SpawnScout()` (như Bài 026 — trình biên dịch tối ưu hóa *copy elision* không tốn chi phí chép!). Chỉ trả về con trỏ `BioHealth*` khi hàm đang **tìm và chọn ra một đối tượng vốn đã sống sẵn bên ngoài** (như hàm `SelectWeakestAliveTarget(BioHealth* first, BioHealth* second)` trong Lab 02!).

---

### 16. Bẫy 4 — Gọi Hàm Nạp Chồng Với `0` / `NULL` & Sửa Mục Tiêu Qua `const T*`

Tổng hợp nhanh 3 thông báo lỗi biên dịch kinh điển trên GCC 13.3 mà anh sẽ gặp thường xuyên khi review code AI:

1. **Truyền `NULL` vào cặp hàm nạp chồng `(int)` và `(const BioHealth*)`:**
   ```text
   error: call of overloaded 'SelectChannel(NULL)' is ambiguous
   note: candidate: 'std::string SelectChannel(int)'
   note: candidate: 'std::string SelectChannel(const BioHealth*)'
   ```
   *(Và nếu truyền `0`, trình biên dịch **không báo lỗi** mà âm thầm nhảy vào `SelectChannel(int)`! → Luôn viết `SelectChannel(nullptr)`.)*
2. **Gọi hàm sửa dữ liệu qua `const BioHealth* sensorView`:**
   ```text
   error: passing 'const BioHealth' as 'this' argument discards qualifiers [-fpermissive]
   ```
3. **Đổi mục tiêu trên con trỏ hằng `BioHealth* const pinned`:**
   ```text
   error: assignment of read-only variable 'pinned'
   ```

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> 1. Khi chương trình sập với thông báo `SEGV / Access violation reading location 0x000000000020`, con trỏ gây lỗi nhiều khả năng đang mang giá trị gì, và con số `0x20` (`32` thập phân) từ đâu mà ra?
> 2. Vì sao hàm `BioHealth* PickTarget(BioHealth* a, BioHealth* b) { return a; }` trả về con trỏ là **hợp lệ**, còn hàm `BioHealth* MakeTarget() { BioHealth a{"A", 10, 0}; return &a; }` trả về con trỏ lại là **Undefined Behavior**?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> 1. Con trỏ đó đang bằng **`nullptr` (`0x0`)**! Con số `0x20` (`32 bytes`) chính là độ lệch (*offset*) của biến thành viên bên trong `class`/`struct` được đọc qua `ptr->...` (`0x0 + 0x20 = 0x20`).
> 2. Trong `PickTarget`, đối tượng mà `a` trỏ tới được tạo ở **bên ngoài hàm** nên vẫn tiếp tục sống sau khi `PickTarget` kết thúc. Còn trong `MakeTarget`, `a` là biến cục bộ trên Stack frame của `MakeTarget` nên bị hủy ngay khoảnh khắc `return` — địa chỉ trả ra trỏ vào xác đối tượng đã chết!
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB: 2 CHƯƠNG TRÌNH C++20 ĐÃ KIỂM CHỨNG THỰC TẾ

### 17. Lab 01 (1 File Độc Lập): Giải Phẫu Địa Chỉ, Kích Thước `8 Bytes`, Đổi Mục Tiêu & Nhánh `nullptr`

Lab 01 kiểm chứng trực tiếp bằng code chạy thật 4 chân lý nền tảng của Bài 028 (không phụ thuộc địa chỉ ngẫu nhiên ASLR của hệ điều hành nên xuất kết quả tất định 100% ở mọi lần chạy):
1. `sizeof(SimpleBioHealth)` là `48 bytes`, trong khi `sizeof(SimpleBioHealth*)` chỉ đúng `8 bytes`; `&ref == &dup01`, `targetPtr == &dup01`, nhưng **`&targetPtr != targetPtr`**!
2. Gọi `targetPtr->ApplyDamage(...)` trừ máu đối tượng gốc; gán `targetPtr = &dup02` chỉ đổi mục tiêu, giữ nguyên `dup01`.
3. `const SimpleBioHealth* radarView` lần lượt nhận `nullptr`, địa chỉ của đối tượng `const` (`nodeCore`), rồi địa chỉ của đối tượng thường (`dup01`).
4. Hàm `BrokenResetPointerByValue` thất bại trong việc xóa con trỏ bên ngoài.

```cpp
// poa28_lab1_pointer_anatomy.cpp
// Lab 01 - Bai 028: Giai phau dia chi, bien con tro 8 bytes, doi muc tieu va nhanh nullptr
#include <iostream>
#include <string>

class SimpleBioHealth {
public:
    SimpleBioHealth(const std::string& tag, int maxHp, int maxShield)
        : tag_{tag.empty() ? "Unassigned" : tag},
          maxHp_{(maxHp < 1) ? 1 : maxHp},
          hp_{maxHp_},
          shield_{(maxShield < 0) ? 0 : maxShield} {
    }

    int ApplyDamage(int rawDamage) {
        if (rawDamage <= 0 || hp_ <= 0) {
            return 0;
        }
        const int absorbed{(rawDamage < shield_) ? rawDamage : shield_};
        shield_ -= absorbed;
        const int rem{rawDamage - absorbed};
        const int lost{(rem < hp_) ? rem : hp_};
        hp_ -= lost;
        return lost;
    }

    const std::string& Tag() const { return tag_; }
    int CurrentHp() const { return hp_; }
    int MaxHp() const { return maxHp_; }
    int Shield() const { return shield_; }
    bool IsAlive() const { return hp_ > 0; }

private:
    std::string tag_{"Unassigned"};
    int maxHp_{100};
    int hp_{100};
    int shield_{0};
};

// Ham chi doc nhan const SimpleBioHealth*: xu ly an toan ca nhanh nullptr!
std::string DescribeTarget(const SimpleBioHealth* target) {
    if (target == nullptr) {
        return "[KHONG CO MUC TIEU (nullptr)]";
    }
    return "[" + target->Tag() + " | HP " + std::to_string(target->CurrentHp())
           + "/" + std::to_string(target->MaxHp())
           + " | Shield " + std::to_string(target->Shield()) + "]";
}

// BAY KINH DIEN: Nhan con tro theo gia tri roi gan = nullptr chi xoa ban sao cuc bo!
void BrokenResetPointerByValue(SimpleBioHealth* localCopyPtr) {
    localCopyPtr = nullptr;
    (void)localCopyPtr;
}

int main() {
    std::cout << "=== CANH 1: Kich thuoc & quan he dia chi giua Object, Reference va Pointer ===\n";
    SimpleBioHealth dup01{"Duplio-DUP01", 80, 20};
    SimpleBioHealth dup02{"Duplio-DUP02", 60, 0};

    SimpleBioHealth& refToDup01{dup01};
    SimpleBioHealth* targetPtr{&dup01};

    std::cout << "  sizeof(SimpleBioHealth)  = " << sizeof(SimpleBioHealth) << " bytes (doi tuong goc)\n";
    std::cout << "  sizeof(SimpleBioHealth*) = " << sizeof(SimpleBioHealth*) << " bytes (to giay ghi dia chi)\n";
    std::cout << "  (&refToDup01 == &dup01)  = " << ((&refToDup01 == &dup01) ? "DUNG" : "SAI")
              << " (reference la bi danh cua chinh dup01)\n";
    std::cout << "  (targetPtr   == &dup01)  = " << ((targetPtr == &dup01) ? "DUNG" : "SAI")
              << " (noi dung trong targetPtr la dia chi dup01)\n";
    const bool pointerHasOwnAddress{
        static_cast<const void*>(&targetPtr) != static_cast<const void*>(targetPtr)};
    std::cout << "  (&targetPtr  != targetPtr) = " << (pointerHasOwnAddress ? "DUNG" : "SAI")
              << " (bien con tro nam o o nho RIENG tren Stack!)\n";

    std::cout << "\n=== CANH 2: Doi muc tieu (ptr = &other) vs Tac dong len muc tieu (ptr->Method) ===\n";
    targetPtr->ApplyDamage(35); // -20 Shield, -15 HP tren dup01 -> 65/80 HP
    std::cout << "  Sau khi ban qua targetPtr (dang tro dup01):\n";
    std::cout << "    dup01: " << DescribeTarget(&dup01) << "\n";
    std::cout << "    dup02: " << DescribeTarget(&dup02) << "\n";

    // Doi con tro sang dup02: dup01 KHONG bi anh huong!
    targetPtr = &dup02;
    targetPtr->ApplyDamage(25); // -25 HP tren dup02 -> 35/60 HP
    std::cout << "  Sau khi doi targetPtr = &dup02 va ban 25 sat thuong:\n";
    std::cout << "    dup01 (giu nguyen): " << DescribeTarget(&dup01) << "\n";
    std::cout << "    dup02 (bi trung)  : " << DescribeTarget(&dup02) << "\n";

    std::cout << "\n=== CANH 3: Nhanh nullptr & const SimpleBioHealth* voi doi tuong const ===\n";
    const SimpleBioHealth* radarView{nullptr};
    std::cout << "  Radar luc khoi dong : " << DescribeTarget(radarView) << "\n";

    const SimpleBioHealth nodeCore{"MyceliumNode-Alpha", 400, 50};
    radarView = &nodeCore; // const T* tro duoc toi doi tuong const!
    std::cout << "  Radar quet Hach Re  : " << DescribeTarget(radarView) << "\n";
    radarView = &dup01;    // va doi sang doi tuong thuong cung duoc (o che do chi doc)!
    std::cout << "  Radar chuyen DUP01  : " << DescribeTarget(radarView) << "\n";

    std::cout << "\n=== CANH 4: Bay xoa con tro truyen theo gia tri vs Gan nullptr truc tiep ===\n";
    BrokenResetPointerByValue(targetPtr);
    std::cout << "  Sau BrokenResetPointerByValue(targetPtr): targetPtr con tro dup02 khong? "
              << ((targetPtr == &dup02) ? "VAN CON (chua xoa duoc!)" : "DA XOA") << "\n";

    targetPtr = nullptr;
    std::cout << "  Sau targetPtr = nullptr: " << DescribeTarget(targetPtr) << "\n";
    return 0;
}
```

---

### 18. Kết Quả Chạy Thực Tế Lab 01 (Debug & Release Khớp Nhau 100%)

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g poa28_lab1_pointer_anatomy.cpp -o lab1_dbg
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 -DNDEBUG poa28_lab1_pointer_anatomy.cpp -o lab1_rel
./lab1_dbg
```

Kết quả chạy thật trên GCC 13.3 x86-64:

```text
=== CANH 1: Kich thuoc & quan he dia chi giua Object, Reference va Pointer ===
  sizeof(SimpleBioHealth)  = 48 bytes (doi tuong goc)
  sizeof(SimpleBioHealth*) = 8 bytes (to giay ghi dia chi)
  (&refToDup01 == &dup01)  = DUNG (reference la bi danh cua chinh dup01)
  (targetPtr   == &dup01)  = DUNG (noi dung trong targetPtr la dia chi dup01)
  (&targetPtr  != targetPtr) = DUNG (bien con tro nam o o nho RIENG tren Stack!)

=== CANH 2: Doi muc tieu (ptr = &other) vs Tac dong len muc tieu (ptr->Method) ===
  Sau khi ban qua targetPtr (dang tro dup01):
    dup01: [Duplio-DUP01 | HP 65/80 | Shield 0]
    dup02: [Duplio-DUP02 | HP 60/60 | Shield 0]
  Sau khi doi targetPtr = &dup02 va ban 25 sat thuong:
    dup01 (giu nguyen): [Duplio-DUP01 | HP 65/80 | Shield 0]
    dup02 (bi trung)  : [Duplio-DUP02 | HP 35/60 | Shield 0]

=== CANH 3: Nhanh nullptr & const SimpleBioHealth* voi doi tuong const ===
  Radar luc khoi dong : [KHONG CO MUC TIEU (nullptr)]
  Radar quet Hach Re  : [MyceliumNode-Alpha | HP 400/400 | Shield 50]
  Radar chuyen DUP01  : [Duplio-DUP01 | HP 65/80 | Shield 0]

=== CANH 4: Bay xoa con tro truyen theo gia tri vs Gan nullptr truc tiep ===
  Sau BrokenResetPointerByValue(targetPtr): targetPtr con tro dup02 khong? VAN CON (chua xoa duoc!)
  Sau targetPtr = nullptr: [KHONG CO MUC TIEU (nullptr)]
```

---

### 19. Lab 02 (Project `5` File): Tháp Đèn Pha `InvaderSpotlightTurret` & Liên Kết `DevoukaNeuralLink` + `16` Ca Thử Tự Động

Lab 02 tiếp tục **tái sử dụng nguyên văn `bio_health.h` và `bio_health.cpp` của Bài 026–027** (lần thứ ba liên tiếp không sửa một ký tự nào!) và xây dựng 4 thực thể/hàm minh họa trọn vẹn mọi vai trò của con trỏ trong gameplay:
1. **`InvaderSpotlightTurret`:** Kết hợp cả **Value Composition** (`BioHealth turretHealth_` của chính tháp) lẫn **Non-owning Pointer** (`BioHealth* lockedTarget_{nullptr}` nhắm mục tiêu ngoài chiến trường, tự nhả khóa về `nullptr` khi mục tiêu gục hoặc khi chính tháp bị phá hủy, kèm phép so sánh địa chỉ `candidate == &turretHealth_` cấm tự bắn mình!).
2. **`DevoukaNeuralLink`:** Điều khiển các cá thể `Duplio` không cố định — lúc ngắt kết nối (`nullptr`), lúc truyền hồi phục từ mạng nấm sang `DUP-01`, lúc nhảy sang `DUP-02`.
3. **`SelectWeakestAliveTarget(BioHealth* first, BioHealth* second)`:** Hàm nhận hai con trỏ có thể rỗng và **trả về con trỏ** tới mục tiêu yếu máu nhất còn sống (hoặc `nullptr` nếu không có ai hợp lệ).
4. **`FormatTargetHud(const BioHealth* target)`:** Hàm đọc chỉ số HUD an toàn qua `const BioHealth*`.

#### Tệp 1/5: `bio_health.h` *(Tái sử dụng nguyên vẹn từ Bài 026–027)*
```cpp
#pragma once

#include <string>

struct DamageReport {
    bool accepted{false};
    int shieldAbsorbed{0};
    int hpLost{0};
    bool becameFatal{false};
};

class BioHealth {
public:
    BioHealth() = default;

    BioHealth(const std::string& ownerTag, int maxHp, int maxShield);

    BioHealth(
        const std::string& ownerTag,
        int maxHp,
        int initialHp,
        int maxShield,
        int initialShield);

    DamageReport ApplyDamage(int rawDamage);
    int RegenerateOnMycelium(int healAmount);

    const std::string& OwnerTag() const;
    int CurrentHp() const;
    int MaxHp() const;
    int BioShield() const;
    int MaxShield() const;
    bool IsAlive() const;
    bool WasSanitized() const;

private:
    void AssertInvariant() const;

    std::string ownerTag_{"Unassigned-Entity"};
    int maxHp_{100};
    int currentHp_{100};
    int maxShield_{0};
    int bioShield_{0};
    bool sanitized_{false};
};
```

#### Tệp 2/5: `bio_health.cpp` *(Tái sử dụng nguyên vẹn từ Bài 026–027)*
```cpp
#include "bio_health.h"

#include <algorithm>
#include <cassert>

namespace {

const std::string kFallbackTag{"Unassigned-Entity"};

int SanitizeMaxHp(int maxHp) {
    return (maxHp < 1) ? 1 : maxHp;
}

int SanitizeMaxShield(int maxShield) {
    return (maxShield < 0) ? 0 : maxShield;
}

}  // namespace

BioHealth::BioHealth(const std::string& ownerTag, int maxHp, int maxShield)
    : BioHealth{ownerTag, maxHp, maxHp, maxShield, maxShield} {
}

BioHealth::BioHealth(
    const std::string& ownerTag,
    int maxHp,
    int initialHp,
    int maxShield,
    int initialShield)
    : ownerTag_{ownerTag.empty() ? kFallbackTag : ownerTag},
      maxHp_{SanitizeMaxHp(maxHp)},
      currentHp_{std::clamp(initialHp, 1, maxHp_)},
      maxShield_{SanitizeMaxShield(maxShield)},
      bioShield_{std::clamp(initialShield, 0, maxShield_)},
      sanitized_{ownerTag.empty()
                 || (maxHp_ != maxHp)
                 || (currentHp_ != initialHp)
                 || (maxShield_ != maxShield)
                 || (bioShield_ != initialShield)} {
    AssertInvariant();
}

DamageReport BioHealth::ApplyDamage(int rawDamage) {
    if (rawDamage <= 0 || !IsAlive()) {
        return DamageReport{false, 0, 0, false};
    }

    const int shieldAbsorbed{(rawDamage < bioShield_) ? rawDamage : bioShield_};
    bioShield_ -= shieldAbsorbed;

    const int remainingDamage{rawDamage - shieldAbsorbed};
    const int hpLost{(remainingDamage < currentHp_) ? remainingDamage : currentHp_};
    currentHp_ -= hpLost;

    const bool becameFatal{currentHp_ == 0};
    AssertInvariant();
    return DamageReport{true, shieldAbsorbed, hpLost, becameFatal};
}

int BioHealth::RegenerateOnMycelium(int healAmount) {
    if (healAmount <= 0 || !IsAlive()) {
        return 0;
    }

    const int missing{maxHp_ - currentHp_};
    const int actualHealed{(healAmount < missing) ? healAmount : missing};
    currentHp_ += actualHealed;

    AssertInvariant();
    return actualHealed;
}

const std::string& BioHealth::OwnerTag() const {
    return ownerTag_;
}

int BioHealth::CurrentHp() const {
    return currentHp_;
}

int BioHealth::MaxHp() const {
    return maxHp_;
}

int BioHealth::BioShield() const {
    return bioShield_;
}

int BioHealth::MaxShield() const {
    return maxShield_;
}

bool BioHealth::IsAlive() const {
    return currentHp_ > 0;
}

bool BioHealth::WasSanitized() const {
    return sanitized_;
}

void BioHealth::AssertInvariant() const {
    assert(!ownerTag_.empty() && "Invariant broken: ownerTag_ empty");
    assert(maxHp_ >= 1 && "Invariant broken: maxHp_ < 1");
    assert(currentHp_ >= 0 && currentHp_ <= maxHp_ && "Invariant broken: currentHp_ out of range");
    assert(maxShield_ >= 0 && "Invariant broken: maxShield_ < 0");
    assert(bioShield_ >= 0 && bioShield_ <= maxShield_ && "Invariant broken: bioShield_ out of range");
}
```

#### Tệp 3/5: `target_links.h`
```cpp
#pragma once

#include <string>

#include "bio_health.h"

struct TurretFireReport {
    bool fired{false};
    bool hadTarget{false};
    int damageDealt{0};
    bool targetEliminated{false};
};

// 1. Thap den pha Invader:
//    - CO MOT (Value Composition) BioHealth turretHealth_ cua rieng thap.
//    - NHAM MUC TIEU (Non-owning Pointer) BioHealth* lockedTarget_ co the la nullptr!
class InvaderSpotlightTurret {
public:
    InvaderSpotlightTurret(
        const std::string& turretId,
        int turretMaxHp,
        int turretMaxShield,
        int pulseDamage);

    bool AcquireTarget(BioHealth* candidate);
    void ClearTarget();

    // Ban xung nang luong: xu ly an toan nhanh khong co muc tieu (lockedTarget_ == nullptr)
    TurretFireReport FireSpotlightPulse();

    // Nhan don phan cong: neu thap bi pha huy (0 HP) thi tu dong ClearTarget()
    DamageReport ReceiveCounterAttack(int rawDamage);

    const BioHealth& TurretHealth() const;
    bool HasLockedTarget() const;
    const BioHealth* LockedTarget() const;
    int PulseDamage() const;

private:
    void AssertInvariant() const;

    BioHealth turretHealth_;
    BioHealth* lockedTarget_{nullptr};
    int pulseDamage_{15};
};

// 2. Lien ket than kinh Devouka dieu khien cac ca the Duplio KHONG CO DINH:
//    - Co the o trang thai ngat ket noi (activeHost_ == nullptr).
//    - Co the chuyen quyen dieu khien tu DUP-01 sang DUP-02 ngay trong luc chay.
class DevoukaNeuralLink {
public:
    DevoukaNeuralLink() = default;
    explicit DevoukaNeuralLink(BioHealth* initialHost);

    bool BindToHost(BioHealth* newHost);
    void Disconnect();

    // Truyen sinh luc hoi phuc tu mang re MyceliumNode sang Duplio dang ket noi
    int ChannelMyceliumHeal(int healAmount);

    bool IsConnected() const;
    const BioHealth* ActiveHost() const;

private:
    BioHealth* activeHost_{nullptr};
};

// 3. Ham chon muc tieu con song yeu mau nhat (tra nullptr neu khong co ai hop le)
BioHealth* SelectWeakestAliveTarget(BioHealth* first, BioHealth* second);

// 4. Ham doc HUD an toan qua const pointer (co nhanh nullptr)
std::string FormatTargetHud(const BioHealth* target);
```

#### Tệp 4/5: `target_links.cpp`
```cpp
#include "target_links.h"

#include <cassert>

namespace {

int SanitizePulseDamage(int pulseDamage) {
    return (pulseDamage < 1) ? 1 : pulseDamage;
}

bool IsValidAliveTarget(const BioHealth* target) {
    return (target != nullptr) && target->IsAlive();
}

}  // namespace

InvaderSpotlightTurret::InvaderSpotlightTurret(
    const std::string& turretId,
    int turretMaxHp,
    int turretMaxShield,
    int pulseDamage)
    : turretHealth_{turretId.empty() ? std::string{"INV-Turret"} : turretId,
                    turretMaxHp,
                    turretMaxShield},
      lockedTarget_{nullptr},
      pulseDamage_{SanitizePulseDamage(pulseDamage)} {
    AssertInvariant();
}

bool InvaderSpotlightTurret::AcquireTarget(BioHealth* candidate) {
    AssertInvariant();

    if (!turretHealth_.IsAlive()) {
        return false;
    }
    if (!IsValidAliveTarget(candidate)) {
        return false;
    }
    if (candidate == &turretHealth_) {
        return false;
    }

    lockedTarget_ = candidate;
    AssertInvariant();
    return true;
}

void InvaderSpotlightTurret::ClearTarget() {
    lockedTarget_ = nullptr;
    AssertInvariant();
}

TurretFireReport InvaderSpotlightTurret::FireSpotlightPulse() {
    AssertInvariant();

    if (!turretHealth_.IsAlive()) {
        return TurretFireReport{false, false, 0, false};
    }

    // Nhanh khong co muc tieu: chot chan nullptr truoc moi phep '->'
    if (lockedTarget_ == nullptr) {
        return TurretFireReport{false, false, 0, false};
    }

    // Neu muc tieu da bi ha guc tu ben ngoai (vi du boi thap canh khac) -> nha khoa!
    if (!lockedTarget_->IsAlive()) {
        lockedTarget_ = nullptr;
        AssertInvariant();
        return TurretFireReport{false, false, 0, false};
    }

    const DamageReport dmg{lockedTarget_->ApplyDamage(pulseDamage_)};
    const int totalDealt{dmg.shieldAbsorbed + dmg.hpLost};

    if (dmg.becameFatal || !lockedTarget_->IsAlive()) {
        lockedTarget_ = nullptr;
    }

    AssertInvariant();
    return TurretFireReport{true, true, totalDealt, dmg.becameFatal};
}

DamageReport InvaderSpotlightTurret::ReceiveCounterAttack(int rawDamage) {
    AssertInvariant();

    const DamageReport rep{turretHealth_.ApplyDamage(rawDamage)};
    if (!turretHealth_.IsAlive()) {
        lockedTarget_ = nullptr;
    }

    AssertInvariant();
    return rep;
}

const BioHealth& InvaderSpotlightTurret::TurretHealth() const {
    return turretHealth_;
}

bool InvaderSpotlightTurret::HasLockedTarget() const {
    return lockedTarget_ != nullptr;
}

const BioHealth* InvaderSpotlightTurret::LockedTarget() const {
    return lockedTarget_;
}

int InvaderSpotlightTurret::PulseDamage() const {
    return pulseDamage_;
}

void InvaderSpotlightTurret::AssertInvariant() const {
    assert(pulseDamage_ >= 1 && "Invariant broken: pulseDamage_ < 1");
    assert(
        lockedTarget_ != &turretHealth_
        && "Invariant broken: turret cannot lock onto itself");
    if (!turretHealth_.IsAlive()) {
        assert(
            lockedTarget_ == nullptr
            && "Cross-invariant broken: destroyed turret must release target");
    }
}

DevoukaNeuralLink::DevoukaNeuralLink(BioHealth* initialHost)
    : activeHost_{nullptr} {
    BindToHost(initialHost);
}

bool DevoukaNeuralLink::BindToHost(BioHealth* newHost) {
    if (!IsValidAliveTarget(newHost)) {
        return false;
    }
    activeHost_ = newHost;
    return true;
}

void DevoukaNeuralLink::Disconnect() {
    activeHost_ = nullptr;
}

int DevoukaNeuralLink::ChannelMyceliumHeal(int healAmount) {
    if (activeHost_ == nullptr) {
        return 0;
    }
    if (!activeHost_->IsAlive()) {
        activeHost_ = nullptr;
        return 0;
    }
    return activeHost_->RegenerateOnMycelium(healAmount);
}

bool DevoukaNeuralLink::IsConnected() const {
    return (activeHost_ != nullptr) && activeHost_->IsAlive();
}

const BioHealth* DevoukaNeuralLink::ActiveHost() const {
    return activeHost_;
}

BioHealth* SelectWeakestAliveTarget(BioHealth* first, BioHealth* second) {
    const bool firstOk{IsValidAliveTarget(first)};
    const bool secondOk{IsValidAliveTarget(second)};

    if (!firstOk && !secondOk) {
        return nullptr;
    }
    if (firstOk && !secondOk) {
        return first;
    }
    if (!firstOk && secondOk) {
        return second;
    }
    return (second->CurrentHp() < first->CurrentHp()) ? second : first;
}

std::string FormatTargetHud(const BioHealth* target) {
    if (target == nullptr) {
        return "TARGET: [NONE]";
    }
    return "TARGET: " + target->OwnerTag()
           + " (" + std::to_string(target->CurrentHp())
           + "/" + std::to_string(target->MaxHp()) + " HP)";
}
```

#### Tệp 5/5: `pointer_test_suite.cpp`
```cpp
#include "bio_health.h"
#include "target_links.h"

#include <iostream>
#include <string>

struct TestSummary {
    int passed{0};
    int failed{0};
};

void VerifyCase(
    TestSummary& summary,
    const std::string& caseId,
    const std::string& description,
    bool condition) {
    if (condition) {
        ++summary.passed;
        std::cout << "  [PASS] " << caseId << ": " << description << "\n";
    } else {
        ++summary.failed;
        std::cout << "  [FAIL] " << caseId << ": " << description << "\n";
    }
}

int main() {
    std::cout << "=== POA28 LAB 02: BO KIEM THU 16 CA DIA CHI, POINTER & NULLPTR ===\n";
    TestSummary summary{};

    // CA-01: Thap canh moi sinh ra o trang thai khong co muc tieu (nullptr)
    {
        const InvaderSpotlightTurret turret{"INV-T01", 100, 25, 20};
        VerifyCase(
            summary,
            "CA-01",
            "Thap moi khoi tao co LockedTarget() == nullptr va FormatTargetHud an toan",
            !turret.HasLockedTarget()
                && turret.LockedTarget() == nullptr
                && FormatTargetHud(turret.LockedTarget()) == "TARGET: [NONE]");
    }

    // CA-02: Ban xung khi chua khoa muc tieu -> nhanh nullptr tra ve an toan, khong crash
    {
        InvaderSpotlightTurret turret{"INV-T01", 100, 25, 20};
        const TurretFireReport rep{turret.FireSpotlightPulse()};
        VerifyCase(
            summary,
            "CA-02",
            "FireSpotlightPulse khi nullptr tra ve fired=false, hadTarget=false, damage=0",
            !rep.fired && !rep.hadTarget && rep.damageDealt == 0 && !rep.targetEliminated);
    }

    // CA-03: Tu choi AcquireTarget(nullptr) va tu choi muc tieu da chet (0 HP)
    {
        InvaderSpotlightTurret turret{"INV-T01", 100, 25, 20};
        BioHealth deadScout{"DUP-Dead", 40, 0};
        deadScout.ApplyDamage(40); // 0 HP

        const bool lockNull{turret.AcquireTarget(nullptr)};
        const bool lockDead{turret.AcquireTarget(&deadScout)};
        VerifyCase(
            summary,
            "CA-03",
            "AcquireTarget tu choi nullptr va tu choi doi tuong 0 HP",
            !lockNull && !lockDead && turret.LockedTarget() == nullptr);
    }

    // CA-04: Khoa muc tieu va ban -> tru dung mau cua doi tuong goc tren Stack!
    {
        InvaderSpotlightTurret turret{"INV-T01", 100, 25, 25};
        BioHealth dup01{"DUP-01", 80, 10};
        const bool locked{turret.AcquireTarget(&dup01)};
        const TurretFireReport rep{turret.FireSpotlightPulse()}; // -10 shield, -15 HP -> 65 HP
        VerifyCase(
            summary,
            "CA-04",
            "LockedTarget() == &dup01 va FireSpotlightPulse tru mau chinh dup01 (80->65 HP)",
            locked
                && turret.LockedTarget() == &dup01
                && rep.fired
                && rep.damageDealt == 25
                && dup01.CurrentHp() == 65
                && dup01.BioShield() == 0);
    }

    // CA-05: Doi muc tieu (reseat pointer) sang dup02 -> dup01 giu nguyen mau!
    {
        InvaderSpotlightTurret turret{"INV-T01", 100, 25, 20};
        BioHealth dup01{"DUP-01", 80, 0};
        BioHealth dup02{"DUP-02", 70, 0};

        turret.AcquireTarget(&dup01);
        turret.FireSpotlightPulse(); // dup01: 60 HP
        turret.AcquireTarget(&dup02); // doi con tro sang dup02!
        turret.FireSpotlightPulse(); // dup02: 50 HP, dup01 van 60 HP!
        VerifyCase(
            summary,
            "CA-05",
            "Doi muc tieu sang &dup02 chi ban dup02 (50 HP), giu nguyen dup01 (60 HP)",
            turret.LockedTarget() == &dup02
                && dup01.CurrentHp() == 60
                && dup02.CurrentHp() == 50);
    }

    // CA-06: ClearTarget() dua con tro ve nullptr; dup01 khong bi huy hay mat mau
    {
        InvaderSpotlightTurret turret{"INV-T01", 100, 25, 20};
        BioHealth dup01{"DUP-01", 80, 0};
        turret.AcquireTarget(&dup01);
        turret.ClearTarget();
        const TurretFireReport afterClear{turret.FireSpotlightPulse()};
        VerifyCase(
            summary,
            "CA-06",
            "ClearTarget dua LockedTarget() ve nullptr, dup01 van song nguyen 80 HP",
            turret.LockedTarget() == nullptr
                && !afterClear.fired
                && dup01.CurrentHp() == 80);
    }

    // CA-07: Khi phat ban ha guc muc tieu (0 HP) -> thap tu dong nha khoa ve nullptr!
    {
        InvaderSpotlightTurret turret{"INV-Sniper", 100, 0, 50};
        BioHealth fragile{"DUP-Fragile", 35, 0};
        turret.AcquireTarget(&fragile);
        const TurretFireReport killShot{turret.FireSpotlightPulse()};
        VerifyCase(
            summary,
            "CA-07",
            "Ha guc muc tieu (becameFatal=true) tu dong dua LockedTarget() ve nullptr",
            killShot.fired
                && killShot.targetEliminated
                && !fragile.IsAlive()
                && turret.LockedTarget() == nullptr);
    }

    // CA-08: Hai thap canh cung khoa CHUNG mot Duplio -> sat thuong cong don len cung 1 object!
    {
        InvaderSpotlightTurret northTurret{"INV-North", 100, 0, 20};
        InvaderSpotlightTurret eastTurret{"INV-East", 100, 0, 35};
        BioHealth vanguard{"DUP-Vanguard", 50, 0};

        northTurret.AcquireTarget(&vanguard);
        eastTurret.AcquireTarget(&vanguard);

        northTurret.FireSpotlightPulse(); // vanguard con 30 HP
        eastTurret.FireSpotlightPulse();  // vanguard ve 0 HP -> eastTurret tu nha nullptr!
        // northTurret van giu dia chi cu nhung phat ban ke tiep phat hien !IsAlive() va tu nha nullptr!
        const TurretFireReport northFollowUp{northTurret.FireSpotlightPulse()};
        VerifyCase(
            summary,
            "CA-08",
            "2 thap cung tro &vanguard: east ha guc, north phat hien 0 HP tu nha nullptr",
            !vanguard.IsAlive()
                && eastTurret.LockedTarget() == nullptr
                && !northFollowUp.fired
                && northTurret.LockedTarget() == nullptr);
    }

    // CA-09: Thap canh bi Duplio pha huy (0 HP) -> tu dong nha khoa muc tieu va cam ban/khoa moi
    {
        InvaderSpotlightTurret turret{"INV-Doomed", 40, 10, 20};
        BioHealth dup01{"DUP-01", 80, 0};
        turret.AcquireTarget(&dup01);

        turret.ReceiveCounterAttack(60); // 10 shield + 40 HP -> thap 0 HP!
        const TurretFireReport deadFire{turret.FireSpotlightPulse()};
        const bool relock{turret.AcquireTarget(&dup01)};
        VerifyCase(
            summary,
            "CA-09",
            "Thap 0 HP tu dong xoa LockedTarget() == nullptr, cam ban va cam AcquireTarget",
            !turret.TurretHealth().IsAlive()
                && turret.LockedTarget() == nullptr
                && !deadFire.fired
                && !relock);
    }

    // CA-10: DevoukaNeuralLink khoi dau ngat ket noi (nullptr) -> truyen hoi mau tra ve 0 an toan
    {
        DevoukaNeuralLink link{};
        const int healed{link.ChannelMyceliumHeal(25)};
        VerifyCase(
            summary,
            "CA-10",
            "DevoukaNeuralLink mac dinh ActiveHost() == nullptr, ChannelMyceliumHeal tra 0",
            !link.IsConnected() && link.ActiveHost() == nullptr && healed == 0);
    }

    // CA-11: DevoukaNeuralLink chuyen quyen dieu khien linh hoat giua DUP-01 va DUP-02
    {
        BioHealth dup01{"DUP-01", 80, 0};
        BioHealth dup02{"DUP-02", 90, 0};
        dup01.ApplyDamage(30); // 50/80
        dup02.ApplyDamage(40); // 50/90

        DevoukaNeuralLink link{&dup01};
        const int h1{link.ChannelMyceliumHeal(15)}; // dup01 -> 65/80
        link.BindToHost(&dup02);                    // chuyen than kinh sang dup02!
        const int h2{link.ChannelMyceliumHeal(20)}; // dup02 -> 70/90
        link.Disconnect();
        VerifyCase(
            summary,
            "CA-11",
            "DevoukaNeuralLink hoi DUP-01 (65) roi chuyen sang DUP-02 (70) va Disconnect",
            h1 == 15
                && h2 == 20
                && dup01.CurrentHp() == 65
                && dup02.CurrentHp() == 70
                && link.ActiveHost() == nullptr);
    }

    // CA-12 -> CA-15: SelectWeakestAliveTarget kiem tra du 4 to hop nullptr / chet / song
    {
        BioHealth healthy{"DUP-Healthy", 80, 0}; // 80 HP
        BioHealth wounded{"DUP-Wounded", 80, 0};
        wounded.ApplyDamage(45);                 // 35 HP
        BioHealth fallen{"DUP-Fallen", 80, 0};
        fallen.ApplyDamage(80);                  // 0 HP

        VerifyCase(
            summary,
            "CA-12",
            "SelectWeakestAliveTarget(nullptr, nullptr) tra nullptr",
            SelectWeakestAliveTarget(nullptr, nullptr) == nullptr);

        VerifyCase(
            summary,
            "CA-13",
            "SelectWeakestAliveTarget(&fallen, nullptr) bo qua xac chet -> tra nullptr",
            SelectWeakestAliveTarget(&fallen, nullptr) == nullptr);

        VerifyCase(
            summary,
            "CA-14",
            "SelectWeakestAliveTarget(nullptr, &healthy) tra &healthy",
            SelectWeakestAliveTarget(nullptr, &healthy) == &healthy);

        VerifyCase(
            summary,
            "CA-15",
            "SelectWeakestAliveTarget(&healthy, &wounded) chon dung &wounded (35 < 80 HP)",
            SelectWeakestAliveTarget(&healthy, &wounded) == &wounded);
    }

    // CA-16: Huy thap canh (ra khoi scope) KHONG huy doi tuong Duplio ma no dang tro toi!
    {
        BioHealth survivor{"DUP-Survivor", 80, 15};
        {
            InvaderSpotlightTurret tempTurret{"INV-Temp", 50, 0, 10};
            tempTurret.AcquireTarget(&survivor);
            tempTurret.FireSpotlightPulse(); // -10 shield tren survivor -> con 5 shield, 80 HP
        } // tempTurret bi huy tai day!
        VerifyCase(
            summary,
            "CA-16",
            "tempTurret bi huy nhung survivor van song nguyen ven (80 HP, 5 Shield)",
            survivor.IsAlive()
                && survivor.CurrentHp() == 80
                && survivor.BioShield() == 5);
    }

    std::cout << "----------------------------------------------------------------------\n";
    std::cout << "KET QUA: " << summary.passed << "/"
              << (summary.passed + summary.failed) << " PASS\n";
    return (summary.failed == 0) ? 0 : 1;
}
```

---

### 20. Lệnh Build & Hồ Sơ Nghiệm Thu `16/16 PASS` Của Lab 02

```bash
# Debug (-g, assert bật):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g bio_health.cpp target_links.cpp pointer_test_suite.cpp -o lab2_dbg

# Release (-O2 -DNDEBUG, assert tắt):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 -DNDEBUG bio_health.cpp target_links.cpp pointer_test_suite.cpp -o lab2_rel
./lab2_dbg
```

Kết quả chạy thực tế trên GCC 13.3 (cả Debug và Release đều đạt **`16/16 PASS`**, `diff` giống hệt nhau):

```text
=== POA28 LAB 02: BO KIEM THU 16 CA DIA CHI, POINTER & NULLPTR ===
  [PASS] CA-01: Thap moi khoi tao co LockedTarget() == nullptr va FormatTargetHud an toan
  [PASS] CA-02: FireSpotlightPulse khi nullptr tra ve fired=false, hadTarget=false, damage=0
  [PASS] CA-03: AcquireTarget tu choi nullptr va tu choi doi tuong 0 HP
  [PASS] CA-04: LockedTarget() == &dup01 va FireSpotlightPulse tru mau chinh dup01 (80->65 HP)
  [PASS] CA-05: Doi muc tieu sang &dup02 chi ban dup02 (50 HP), giu nguyen dup01 (60 HP)
  [PASS] CA-06: ClearTarget dua LockedTarget() ve nullptr, dup01 van song nguyen 80 HP
  [PASS] CA-07: Ha guc muc tieu (becameFatal=true) tu dong dua LockedTarget() ve nullptr
  [PASS] CA-08: 2 thap cung tro &vanguard: east ha guc, north phat hien 0 HP tu nha nullptr
  [PASS] CA-09: Thap 0 HP tu dong xoa LockedTarget() == nullptr, cam ban va cam AcquireTarget
  [PASS] CA-10: DevoukaNeuralLink mac dinh ActiveHost() == nullptr, ChannelMyceliumHeal tra 0
  [PASS] CA-11: DevoukaNeuralLink hoi DUP-01 (65) roi chuyen sang DUP-02 (70) va Disconnect
  [PASS] CA-12: SelectWeakestAliveTarget(nullptr, nullptr) tra nullptr
  [PASS] CA-13: SelectWeakestAliveTarget(&fallen, nullptr) bo qua xac chet -> tra nullptr
  [PASS] CA-14: SelectWeakestAliveTarget(nullptr, &healthy) tra &healthy
  [PASS] CA-15: SelectWeakestAliveTarget(&healthy, &wounded) chon dung &wounded (35 < 80 HP)
  [PASS] CA-16: tempTurret bi huy nhung survivor van song nguyen ven (80 HP, 5 Shield)
----------------------------------------------------------------------
KET QUA: 16/16 PASS
```

---

# CHẶNG 6 — PHẦN VI & VII. PHỐI HỢP AI, 8 BÀI TẬP THỰC CHIẾN & CHECKLIST

### 21. Quy Trình Phối Hợp AI Ở Bài 028: Soi Nhánh Không Có Mục Tiêu

Bám sát thực hành đề cương: *"AI cho ví dụ mục tiêu có hoặc không tồn tại. Anh lần theo object được trỏ tới và thêm nhánh không có mục tiêu."*

1. **Prompt giao đề có kiểm soát phạm vi:**
   > *"Viết một lớp C++20 `MyceliumSporeLauncher` có biến thành viên `BioHealth* currentTarget_{nullptr};` để bắn bào tử ăn mòn giáp của `Invader`. Không dùng `new`/`delete`, smart pointer hay số học con trỏ. Hãy viết bản đầu tiên CỐ TÌNH thiếu kiểm tra `nullptr` ở một hàm hành động để tôi tự đọc, lần theo con trỏ và tự tay vá nhánh không có mục tiêu + viết 4 ca thử chứng minh."*
2. **Anh đọc và tự vá theo 3 câu hỏi:**
   - Mọi dấu `->` và `*` trong tệp `.cpp` đã có một chốt `if (ptr == nullptr)` chắn ngay phía trên (hoặc ở vế trái `&&`) chưa?
   - Khi rơi vào nhánh `ptr == nullptr`, hàm trả về giá trị báo cáo gì (`false`, `0`, chuỗi `"[NONE]"`, `struct` báo cáo), và trạng thái của lớp có giữ nguyên bất biến không?
   - Khi mục tiêu bị bắn về `0 HP`, con trỏ có được chủ động dọn về `nullptr` không?

**Checklist 6 điểm nghiệm thu code dùng Pointer do AI viết:**
- [ ] Mọi biến con trỏ (cục bộ lẫn thành viên `class`) đều khởi tạo bằng `{nullptr}` hoặc `{&validObject}`?
- [ ] Dùng `nullptr` thuần C++20 `100%` (tuyệt đối không xuất hiện `NULL` hay `= 0` cho pointer)?
- [ ] Các hàm/con trỏ chỉ đọc thông tin đã dùng **`const T*`** thay vì `T*` chưa?
- [ ] Các tham số **bắt buộc luôn tồn tại** vẫn giữ `const T&` / `T&` (không lạm dụng biến mọi tham số thành `T*`)?
- [ ] Không có hàm nào trả về `&localVariable`, không có biểu thức nào lấy `&Temporary{...}`?
- [ ] Không có số học con trỏ (`ptr + i`, `ptr++`) len lỏi vào logic gameplay?

---

### 22. Hệ Thống 8 Bài Tập Thực Chiến

#### Bài A — Truy Vết Hai Con Trỏ Chéo Nhau (Dự Đoán Trước Khi Chạy)

Theo dõi thật kỹ từng dòng gán con trỏ (`p = q`, `q = &b`, `q = nullptr`) khác với dòng gọi qua `->` như thế nào, rồi dự đoán chính xác dòng in cuối cùng:

```cpp
BioHealth a{"DUP-A", 60, 10};
BioHealth b{"DUP-B", 50, 0};
BioHealth* p{nullptr};
BioHealth* q{&a};

q->ApplyDamage(25);
p = q;
p->ApplyDamage(10);
q = &b;
q->ApplyDamage(20);
q = nullptr;

std::cout << "A=" << a.CurrentHp() << "/" << a.BioShield()
          << " B=" << b.CurrentHp()
          << " pTag=" << ((p != nullptr) ? p->OwnerTag() : "null")
          << " qTag=" << ((q != nullptr) ? q->OwnerTag() : "null") << "\n";
```

<details>
<summary>✅ Đáp án Bài A (đã chạy thật đối chiếu)</summary>

```text
A=35/0 B=30 pTag=DUP-A qTag=null
```

- `q->ApplyDamage(25)` lên `a`: trừ `10` Shield (`0`) và `15` HP → `a` còn `45 HP`.
- `p = q;`: chép địa chỉ `&a` từ `q` sang `p` → cả `p` lẫn `q` cùng trỏ vào `a`.
- `p->ApplyDamage(10)`: trừ tiếp `10` HP trên `a` → `a` còn **`35 HP, 0 Shield`**.
- `q = &b;`: **chỉ mình `q`** đổi sang trỏ `b`; tờ giấy `p` vẫn giữ địa chỉ `&a`!
- `q->ApplyDamage(20)`: trừ `20` HP trên `b` → `b` còn **`30 HP`**.
- `q = nullptr;`: chỉ mình `q` về rỗng (`qTag=null`), còn `b` vẫn `30 HP` và `p` vẫn trỏ `DUP-A` (`pTag=DUP-A`)!
</details>

---

#### Bài B — Chẩn Đoán 5 Lỗi Biên Dịch Với Con Trỏ

Giải thích nguyên nhân và sửa từng đoạn lỗi sau:

```cpp
// (1)
int ReadHp(const BioHealth* ptr) {
    if (ptr == nullptr) { return 0; }
    return *ptr.CurrentHp();
}

// (2)
void InspectOnly(const BioHealth* view) {
    if (view != nullptr) { view->RegenerateOnMycelium(10); }
}

// (3)
void LockForever(BioHealth& first, BioHealth& second) {
    BioHealth* const guard{&first};
    guard = &second;
}

// (4)
const BioHealth* snap{&BioHealth{"TMP-Snap", 40, 0}};

// (5)
void RouteSignal(int port);
void RouteSignal(const BioHealth* node);
// Lời gọi:
RouteSignal(NULL);
```

<details>
<summary>✅ Đáp án Bài B (thông báo GCC 13.3 đã kiểm chứng)</summary>

1. **Độ ưu tiên `.` cao hơn `*`:** `*ptr.CurrentHp()` bị hiểu thành `*(ptr.CurrentHp())` → `request for member 'CurrentHp' in 'ptr', which is of pointer type`. **Sửa:** `return ptr->CurrentHp();` (hoặc `(*ptr).CurrentHp()`).
2. **`const` bên trái dấu `*` cấm sửa đối tượng:** `RegenerateOnMycelium` không phải `method const` → `passing 'const BioHealth' as 'this' argument discards qualifiers`. **Sửa:** nếu hàm thật sự cần hồi máu thì đổi tham số thành `BioHealth* target` và đổi tên hàm cho đúng hành vi.
3. **`const` bên phải dấu `*` cấm đổi địa chỉ:** `guard` là con trỏ hằng → `assignment of read-only variable 'guard'`. **Sửa:** dùng `BioHealth* guard{&first};` nếu cần đổi mục tiêu.
4. **Lấy địa chỉ đối tượng tạm:** `taking address of rvalue`. **Sửa:** tạo biến có tên `const BioHealth named{"Snap", 40, 0}; const BioHealth* snap{&named};` (hoặc dùng `const BioHealth&` nếu chỉ cần tham chiếu hằng kéo dài vòng đời).
5. **Nhập nhằng nạp chồng với `NULL`:** `call of overloaded 'RouteSignal(NULL)' is ambiguous`. **Sửa:** `RouteSignal(nullptr);` nếu muốn gọi bản con trỏ, hoặc `RouteSignal(0);` nếu muốn gọi cổng số nguyên `0`.
</details>

---

#### Bài C — Chọn Đúng Công Cụ: Value Composition, Reference Hay Pointer?

Với mỗi tình huống trong *Prototype of Devourer*, hãy chọn đúng kiểu khai báo (`BioHealth`, `BioHealth&`, `const BioHealth&`, `BioHealth*`, hoặc `const BioHealth*`) và giải thích trong 1 câu:
1. Biến thành viên lưu máu của chính một con quái `InvaderBrute`.
2. Tham số đầu vào của hàm `PrintEntityStatusLine(...)` chỉ in thanh máu lên màn hình cho một thực thể **bắt buộc luôn có mặt**.
3. Tham số đầu vào của hàm `RenderOptionalTargetBracket(...)` vẽ khung ngắm HUD (nếu chưa khóa ai thì vẽ chữ `"-- NO LOCK --"`).
4. Biến thành viên `currentVictim_` trong bẫy gai sinh học dưới đất: lúc không có kẻ địch nào giẫm lên, lúc đang kẹp giữ một `Invader` để rút máu mỗi giây.
5. Giá trị trả về của hàm `FindDamagedNode(...)` tìm giữa 2 Hạch Rễ xem Hạch nào đang mất máu để ưu tiên bơm sinh khối hồi phục (có thể cả 2 Hạch đều đang đầy máu nên không cần bơm Hạch nào).

<details>
<summary>✅ Đáp án Bài C</summary>

1. **`BioHealth` (Value Composition):** Máu là bộ phận cơ thể sinh-tử cùng `InvaderBrute`.
2. **`const BioHealth&`:** Luôn có mặt + chỉ đọc `0`-copy → không tốn công kiểm tra `nullptr`.
3. **`const BioHealth*`:** Có trạng thái "chưa khóa ai" (`nullptr`) + chỉ đọc để vẽ HUD.
4. **`BioHealth*` (khởi tạo `{nullptr}`):** Lúc rỗng lúc có, có thể đổi nạn nhân, và cần gọi hàm trừ máu lên nạn nhân đó.
5. **`BioHealth*`:** Trả về địa chỉ Hạch Rễ cần bơm hồi máu (`RegenerateOnMycelium`), hoặc trả `nullptr` khi cả 2 Hạch đều đã đầy máu!
</details>

---

#### Bài D — AI Code Review: Bắt 4 Lỗi Nguy Hiểm Trong Hàm Của AI

AI viết hàm bắn tia bào tử cho tháp phòng thủ của Hạch Rễ như sau. Hãy bắt đủ **4 lỗi**:

```cpp
int FireSporeBeam(BioHealth* target, int dmg) {
    int beforeHp{target->CurrentHp()};
    if (target == NULL) {
        return 0;
    }
    target->ApplyDamage(dmg);
    if (!target->IsAlive()) {
        target = nullptr; // AI chú thích: "Xóa con trỏ của tháp ở bên ngoài!"
    }
    return beforeHp - target->CurrentHp();
}
```

<details>
<summary>✅ Đáp án Bài D</summary>

1. **Dereference TRƯỚC khi kiểm tra rỗng:** Dòng 1 `target->CurrentHp()` đã nổ Access Violation / SEGV ngay lập tức nếu `target == nullptr`, khiến dòng `if` ở dưới hoàn toàn vô nghĩa!
2. **Dùng macro `NULL` cũ thay vì `nullptr` chuẩn C++20.**
3. **Ngộ nhận truyền con trỏ theo giá trị:** Gán `target = nullptr;` chỉ xóa biến tham số cục bộ của hàm `FireSporeBeam`, con trỏ thành viên bên ngoài người gọi vẫn trỏ nguyên vào xác chết!
4. **Dereference chính `nullptr` vừa tự gán ở dòng cuối!** Khi mục tiêu vừa chết (`!target->IsAlive()`), hàm gán `target = nullptr;` rồi ngay dòng kế tiếp lại gọi `return beforeHp - target->CurrentHp();` trên chính `target` vừa bị gán `nullptr` → **chắc chắn sập 100% mỗi khi bắn chết mục tiêu**! (Đây là lỗi cực kỳ điển hình khi AI thêm code chắp vá mà không truy vết luồng chạy.)
</details>

---

#### Bài E — Tự Viết Lớp `MyceliumRelayBeacon` (Trạm Tiếp Sóng Hồi Phục Tùy Chọn)

Sử dụng `BioHealth` của Lab 02, hãy tự viết `class MyceliumRelayBeacon`:
- Biến `private`: `BioHealth* attachedScout_{nullptr};` và `int pulseHeal_{12};`.
- `explicit MyceliumRelayBeacon(int pulseHeal)` (kẹp `pulseHeal_ >= 1`).
- `bool AttachScout(BioHealth* scout)`: từ chối nếu `scout == nullptr` hoặc `!scout->IsAlive()`; nếu hợp lệ lưu vào `attachedScout_`.
- `void DetachScout()`: đưa `attachedScout_` về `nullptr`.
- `int EmitHealingSpores()`: nếu không có `Duplio` kết nối trả `0`; nếu `Duplio` đang gắn đã gục (`0 HP`) thì tự động ngắt về `nullptr` và trả `0`; ngược lại hồi `pulseHeal_` máu cho `Duplio` và trả lượng máu thực hồi.
- `const BioHealth* AttachedScout() const`: trả về con trỏ chỉ đọc.

<details>
<summary>✅ Đáp án Bài E (đã biên dịch và chạy thật)</summary>

```cpp
#include "bio_health.h"

class MyceliumRelayBeacon {
public:
    explicit MyceliumRelayBeacon(int pulseHeal)
        : pulseHeal_{(pulseHeal < 1) ? 1 : pulseHeal} {
    }

    bool AttachScout(BioHealth* scout) {
        if (scout == nullptr || !scout->IsAlive()) {
            return false;
        }
        attachedScout_ = scout;
        return true;
    }

    void DetachScout() {
        attachedScout_ = nullptr;
    }

    int EmitHealingSpores() {
        if (attachedScout_ == nullptr) {
            return 0;
        }
        if (!attachedScout_->IsAlive()) {
            attachedScout_ = nullptr;
            return 0;
        }
        return attachedScout_->RegenerateOnMycelium(pulseHeal_);
    }

    const BioHealth* AttachedScout() const {
        return attachedScout_;
    }

private:
    BioHealth* attachedScout_{nullptr};
    int pulseHeal_{12};
};
```
</details>

---

#### Bài F — Bẫy "Đổi Mục Tiêu Hụt" Qua Tham Số Hàm

Dự đoán chính xác 3 giá trị in ra (`S1`, `S2`, `lockPointsTo`) của đoạn code dưới đây và giải thích:

```cpp
void BuggyRetarget(BioHealth* current, BioHealth* nextTarget) {
    if (current != nullptr) {
        current->ApplyDamage(10);
    }
    current = nextTarget;
    if (current != nullptr) {
        current->ApplyDamage(5);
    }
}

int main() {
    BioHealth s1{"S1", 50, 0};
    BioHealth s2{"S2", 50, 0};
    BioHealth* lock{&s1};
    BuggyRetarget(lock, &s2);
    std::cout << "S1=" << s1.CurrentHp() << " S2=" << s2.CurrentHp()
              << " lockPointsTo=" << lock->OwnerTag() << "\n";
}
```

<details>
<summary>✅ Đáp án Bài F (đã chạy thật)</summary>

```text
S1=40 S2=45 lockPointsTo=S1
```
- Đầu hàm: `current` là bản sao địa chỉ `&s1` → `current->ApplyDamage(10)` trừ máu `s1` xuống **`40`**.
- Giữa hàm: `current = nextTarget;` đổi biến cục bộ `current` sang giữ `&s2` → `current->ApplyDamage(5)` trừ máu `s2` xuống **`45`**.
- Ra khỏi hàm: biến `lock` ở `main` chưa từng bị thay đổi nên **vẫn trỏ vào `S1`** (`lockPointsTo=S1`)! Muốn đổi mục tiêu rõ ràng mà không dùng cú pháp phức tạp, hàm nên **trả về con trỏ mục tiêu mới**: `BioHealth* Retarget(...) { ... return nextTarget; }` rồi ở `main` viết `lock = Retarget(lock, &s2);`!
</details>

---

#### Bài G — Thiết Kế Hàm Tìm Kiếm Trả Về Con Trỏ Có Thể Rỗng

Viết hàm tự do `const BioHealth* FindCriticalUnit(const BioHealth* u1, const BioHealth* u2, int dangerThresholdHp)`:
- Một đơn vị được coi là *"nguy kịch"* nếu khác `nullptr`, **còn sống** (`IsAlive()`), và có `CurrentHp() <= dangerThresholdHp`.
- Nếu cả hai cùng nguy kịch, trả về đơn vị có `CurrentHp()` thấp hơn (nếu bằng nhau trả `u1`).
- Nếu chỉ một đơn vị nguy kịch, trả về đơn vị đó.
- Nếu không có ai nguy kịch, trả về `nullptr`.

<details>
<summary>✅ Đáp án Bài G</summary>

```cpp
bool IsInCriticalDanger(const BioHealth* unit, int dangerThresholdHp) {
    return (unit != nullptr)
           && unit->IsAlive()
           && (unit->CurrentHp() <= dangerThresholdHp);
}

const BioHealth* FindCriticalUnit(
    const BioHealth* u1,
    const BioHealth* u2,
    int dangerThresholdHp) {
    const bool c1{IsInCriticalDanger(u1, dangerThresholdHp)};
    const bool c2{IsInCriticalDanger(u2, dangerThresholdHp)};

    if (!c1 && !c2) {
        return nullptr;
    }
    if (c1 && !c2) {
        return u1;
    }
    if (!c1 && c2) {
        return u2;
    }
    return (u2->CurrentHp() < u1->CurrentHp()) ? u2 : u1;
}
```
Tách hàm phụ `IsInCriticalDanger` dùng đoản mạch `&&` giúp logic hàm chính sạch sẽ, không lặp điều kiện và không có bất kỳ cơ hội nào giải tham chiếu nhầm `nullptr`!
</details>

---

#### Bài H — Visual Studio 2022 Debugger: Soi Tận Mắt 3 Con Số `&dup01`, `targetPtr` Và `&targetPtr`

1. Mở Lab 01 trên **Visual Studio 2022**, đặt **Breakpoint (`F9`)** ở dòng đầu Cảnh 2 (`targetPtr->ApplyDamage(35);`) rồi bấm **`F5`**.
2. Mở cửa sổ **Watch 1** (`Debug → Windows → Watch → Watch 1`) và gõ lần lượt 5 biểu thức vào 5 dòng:
   - `&dup01`
   - `&dup02`
   - `targetPtr`
   - `&targetPtr`
   - `*targetPtr`
3. Quan sát:
   - Con số hex của `targetPtr` trùng khít từng chữ số với `&dup01`, nhưng **khác hẳn** `&targetPtr`!
   - Bấm **`F10` (Step Over)** qua dòng `targetPtr = &dup02;`: trên cửa sổ Watch, dòng `targetPtr` đổi sang màu đỏ và nhảy sang đúng con số hex của `&dup02`, còn dòng `&targetPtr` đứng im bất động!
   - Tiếp tục bấm `F10` qua dòng `targetPtr = nullptr;` ở Cảnh 4: dòng `targetPtr` hiện `0x0000000000000000 <NULL>`, và nếu bấm mở mũi tên `▸ *targetPtr`, Visual Studio ghi rõ `<Unable to read memory>` — chính là bức tường phần cứng bảo vệ trang `0x0` mà anh đã học ở Mục 07 & 13!

<details>
<summary>✅ Thu hoạch từ Bài H</summary>

Chỉ 2 phút nhìn 5 dòng Watch đó nhảy số trực tiếp, hình ảnh *"tờ giấy `8 bytes` nằm ở `&targetPtr`, bên trên ghi địa chỉ `targetPtr`, dẫn tới căn nhà `*targetPtr`"* sẽ hằn sâu vĩnh viễn vào trực giác của anh — từ nay về sau đọc bất kỳ đoạn code con trỏ nào anh cũng nhìn thấy ngay các ô nhớ thật đang chuyển động!
</details>

---

### 📋 Checklist Tự Kiểm Trước Khi Bước Sang Bài 029 (`Ownership và tham chiếu hết hiệu lực`)

Đề cương chốt hoàn thành Bài 028 khi anh **nhận ra pointer rỗng và phân biệt được pointer với object mà nó trỏ tới**. Hãy tự tích:

- [ ] **Địa chỉ & 2 mặt của `&`:** Phân biệt trong 1 giây `BioHealth& ref` (khai báo tham chiếu) với `&dup01` (lấy địa chỉ đối tượng).
- [ ] **Tờ giấy vs Căn nhà:** Nói rõ được sự khác nhau giữa `&ptr` (địa chỉ của biến con trỏ `8 bytes`), `ptr` (địa chỉ đối tượng đang lưu bên trong), và `*ptr` / `ptr->` (tác động lên đối tượng gốc).
- [ ] **Nhận diện `nullptr` & Nhánh không có mục tiêu:** Khởi tạo mọi pointer bằng `{nullptr}` hoặc `{&obj}`; luôn đặt chốt `ptr == nullptr` / `ptr != nullptr` (đúng chiều đoản mạch `&&`) trước mọi `*` và `->`.
- [ ] **Hai vị trí `const` & Con trỏ ẩn `this`:** Dùng quy tắc vạch kẻ dấu `*` đọc chuẩn `const T*` vs `T* const`, và hiểu vì sao `this` trong `method const` là `const T* const`.
- [ ] **Chọn đúng công cụ:** Phân biệt rành mạch khi nào dùng Value Composition (`T`), khi nào dùng Reference (`T&` / `const T&`), khi nào dùng Pointer (`T*` / `const T*`), và không dùng số học con trỏ cho gameplay.

> 🚀 **Điểm nối sang Bài 029 (`Ownership và tham chiếu hết hiệu lực`):**
> Ở Bài 028, tháp canh `InvaderSpotlightTurret` giữ tờ giấy `BioHealth* lockedTarget_` trỏ tới một `Duplio` ngoài chiến trường. Nhưng hãy đặt câu hỏi gai góc của thực tế làm game: **Ai là chủ sở hữu quyết định sinh mạng vùng nhớ của con `Duplio` đó, và ai chỉ là kẻ đứng ngoài "mượn địa chỉ để ngắm"?** Điều gì xảy ra khi danh sách `std::vector<Duplio>` thêm sinh vật mới làm cả mảng tự động dời sang vùng RAM khác — khiến toàn bộ những tờ giấy `lockedTarget_` mà các tháp canh đang cầm bỗng chốc trỏ vào vùng phế tích đã giải phóng dù chúng **vẫn khác `nullptr`**? Đó chính là trận đánh lớn ở **Bài 029: Ownership, Dangling Pointer/Reference và Undefined Behavior**!
