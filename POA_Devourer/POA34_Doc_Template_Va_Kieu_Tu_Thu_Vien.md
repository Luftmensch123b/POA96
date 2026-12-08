# PATH OF AWAKENING — BÀI 034: ĐỌC TEMPLATE VÀ KIỂU TỪ THƯ VIỆN
**Bản Chất Khuôn Đúc Kiểu Lúc Biên Dịch (*Template Blueprint & Instantiation*) · Giải Mã Tham Số `<T>` Trong `std::vector<T>` & `std::unique_ptr<T>` · Đặt Bí Danh Sáng Rõ Với `using` · Quy Tắc Suy Luận Thật Sự Của `auto` (Và Bẫy Đánh Rơi `&` / `const`) · Phương Pháp 5 Bước Đọc Chữ Ký API, Điều Kiện Trước Khi Gọi (*Preconditions*) & Hợp Đồng *Lifetime* · Đọc Hiểu *Function Template* Đơn Giản (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Phần 05 — Đọc code hiện đại và hoàn tất lập trình nền (*Đọc và kiểm — Bài thứ 2/8 của chặng hoàn thiện C++ nền tảng trước khi sang Unreal Engine 5 ở Bài 041*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:**
  - **Bài 010 & 022:** Chữ ký hàm (*Function Signature*), tham số, kiểu trả về và phân tách Header `.h` / Source `.cpp`.
  - **Bài 017 & 018:** `std::vector<T>`, vòng lặp duyệt danh sách và từ khóa `auto` ở mức làm quen.
  - **Bài 021, 029 & 030:** Tham chiếu `T&` / `const T&`, thời gian sống (*Lifetime*), con trỏ sở hữu `std::unique_ptr<T>` và `std::make_unique<T>`.
- **Mức độ mục tiêu của Bài 034 (`Đọc và kiểm`):** **Chưa học Template Metaprogramming** (không đụng tới `SFINAE`, `std::enable_if`, hay kỹ thuật biến đổi kiểu nâng cao). Mục tiêu cốt lõi của bài là giúp anh **hết sạch cảm giác choáng ngợp** khi nhìn thấy những kiểu C++ nhiều dấu ngoặc nhọn `<...>` trong thư viện chuẩn hay code do AI sinh, đọc vanh vách chữ ký một API từ tài liệu, nắm chắc quy tắc thật của `auto` & `using`, và đọc/gọi chuẩn xác một *Function Template* đơn giản.
- **Đích cần đạt của Bài 034:**
  1. Giải thích được ý nghĩa của tham số kiểu `T` bên trong `std::vector<T>`, `std::unique_ptr<T>` và các kiểu lồng nhau như `std::vector<std::unique_ptr<BioHealth>>`.
  2. Dùng đúng `using` để đặt bí danh kiểu rõ nghĩa và nắm vững cơ chế suy luận thật sự của `auto` / `const auto&` / `auto&` (không để `auto` vô tình tạo bản sao hoặc làm tràn số không dấu).
  3. Tra cứu được hợp đồng của một chữ ký API từ tài liệu: xác định đúng **kiểu phần tử**, **đầu vào**, **kiểu trả về**, **điều kiện trước khi gọi (*Preconditions*)** và **yêu cầu thời gian sống (*Lifetime*)**.
  4. Đọc hiểu và gọi đúng kiểu một **Function Template đơn giản** (`template <typename T>`), nhận biết khi nào trình biên dịch tự suy luận được `T` và khi nào cần chỉ định rõ `<T>`.

> [!TIP]
> **Vì sao Bài 034 là "tấm hộ chiếu đọc code" cực kỳ quan trọng trước khi vào Unreal Engine 5?**
> Khi bước sang C++ của Unreal Engine 5 (từ Bài 049–054), gần như mọi công cụ cốt lõi anh chạm vào đều mang hình dáng Template y hệt STL hôm nay: `TArray<T>`, `TMap<K, V>`, `TObjectPtr<T>`, `TWeakObjectPtr<T>`, `TSubclassOf<T>`, hay hàm khuôn `Cast<T>(Obj)` và `CreateDefaultSubobject<T>(...)`. Một khi anh đã nắm thấu bản chất `<T>` ở Bài 034 này trên C++20 thuần, sau này gặp toàn bộ hệ sinh thái `T...<...>` của UE5 anh sẽ đọc thông suốt ngay từ cái nhìn đầu tiên!

---

## Bản đồ 6 Chặng Tự Học — Bài 034

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :---: | :---: |
| **Chặng 1** | **Phần I** | Bản chất **Template là khuôn đúc kiểu lúc biên dịch** (*Compile-time Blueprint*); cơ chế đúc kiểu (*Instantiation*) trên RAM; kỹ thuật "bóc củ hành" đọc kiểu `<...>` lồng nhau; từ điển 6 tên kiểu thành viên (`value_type`, `size_type`...) khi tra tài liệu | `01 – 04` | ~25 phút |
| **Chặng 2** | **Phần II** | Đặt bí danh kiểu sáng rõ bằng `using` (*Type Alias*); giải phẫu quy tắc suy luận thật của `auto` (vì sao `auto` lột bỏ `const` và `&`!); bẫy `auto` với `size_t` không dấu; đọc hiểu một *Function Template* đơn giản (`template <typename T>`) | `05 – 08` | ~25 phút |
| **Chặng 3** | **Phần III** | Phương pháp **5 Câu Hỏi Vàng** đọc chữ ký API từ tài liệu (Phần tử · Đầu vào · Trả về · *Precondition* · *Lifetime*); mổ xẻ 4 chữ ký STL thật (`std::clamp`, `front/back`, `operator[]/at`, `make_unique`); vì sao hàm template phải nằm trong file `.h` | `09 – 12` | ~25 phút |
| **Chặng 4** | **Phần IV** | 4 bẫy đọc kiểu & template kiểm chứng trên GCC 13.3: mâu thuẫn suy luận kiểu `T`, `auto` lột `&` đòi copy `unique_ptr`, gọi `front()`/`back()` trên vector rỗng vi phạm *Precondition*, và truyền `struct` thiếu `operator<` vào hàm template | `13 – 16` | ~20 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** Lab 01 thực hành đọc kiểu, bẫy `auto` vs `auto&`, gọi `ClampStat<T>` & `TryPeekElementAt<T>` + Lab 02 project `5` file (`MyceliumSectorCatalog` + header template tiện ích) đạt `16/16 PASS` trên Debug, Release & ASan | `17 – 20` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Quy trình cùng AI giải nghĩa kiểu dài / chữ ký API thư viện, 8 bài tập thực chiến (bóc tách chữ ký, truy vết `auto`, bắt lỗi *Precondition* & *Lifetime*, sửa suy luận `<T>`, Debugger soi kiểu thật) & Checklist | `21 – 22` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. GIẢI MÃ KHUÔN ĐÚC KIỂU (*TEMPLATE*) TỪ GỐC BỘ NHỚ & CÁC KIỂU THƯ VIỆN `<T>`

### 01. Vì Sao Code C++ Thư Viện Trông Đáng Sợ, Và Sự Thật Giản Dị Đằng Sau Cặp Ngoặc Nhọn `<T>`

Bất kỳ ai mới học C++ khi mở một file header thư viện hoặc nhìn dòng báo lỗi của trình biên dịch thấy những cụm chữ như:

```cpp
const std::vector<std::unique_ptr<BioHealth>>& ObserveGarrisonRoster() const;
```

đều rất dễ có phản xạ co rúm lại vì quá nhiều dấu `::`, `<`, `>`, `const`, `&` dính chùm vào nhau. Nhưng anh yên tâm: cảm giác "rối như tơ vò" đó chỉ xảy ra khi mắt mình cố đọc cả cụm một lúc từ trái sang phải mà chưa biết bản chất của dấu `<...>`.

Hãy bắt đầu từ câu hỏi nền tảng nhất: **Tại sao C++ phải sinh ra dấu ngoặc nhọn `<T>` (*Template*)?**

Giả sử những người viết Thư viện Chuẩn C++ (STL) muốn tặng cho anh một cấu trúc **Mảng động tự co giãn trên Heap**. Trong game *Prototype of Devourer*, anh cần:
- Một mảng động chứa các mã tín hiệu số nguyên `int`;
- Một mảng động chứa các chuỗi nhật ký `std::string`;
- Một mảng động chứa các mảnh tinh thể `TheitiSupplyEntry`;
- Một mảng động chứa các hồ sơ sinh mệnh `BioHealth`.

Thuật toán quản lý mảng động (cấp phát mảng trên Heap, đếm `size`, gấp đôi `capacity` khi đầy, tự động `delete[]` trong Destructor) của cả 4 mảng trên là **giống hệt nhau 100%**, chỉ khác duy nhất **"kiểu dữ liệu của mỗi viên gạch đặt bên trong ô mảng"**!
- Nếu C++ không có Template, anh sẽ phải tự copy-paste ra 4 class rời rạc: `IntVector`, `StringVector`, `SupplyVector`, `BioHealthVector` — sửa 1 lỗi nhỏ là phải đi sửa ở cả 4 nơi!
- Thay vào đó, C++ cho phép viết **MỘT bản thiết kế khung duy nhất** có chừa sẵn một ô trống đặt tên tạm là `T` (*Type* — kiểu dữ liệu). Bản thiết kế có ô trống đó được gọi là **Template (*Khuôn mẫu*)**!

> **Định nghĩa cốt lõi cần khắc cốt ghi tâm:**
> **Template KHÔNG phải là một biến hay một đối tượng nằm trong RAM lúc game đang chạy.**
> Template là một **Chiếc Khuôn Đúc Kiểu hoạt động lúc Biên Dịch (*Compile-Time Blueprint / Mold*)**: khi anh điền một kiểu thật vào giữa cặp ngoặc nhọn `<...>` (ví dụ điền `int` vào `std::vector<int>`), trình biên dịch mới lấy chiếc khuôn ra **đúc thành một class C++ hoàn chỉnh dành riêng cho `int`** rồi mới dịch sang mã máy!

---

### 02. Mở Nắp Quá Trình Biên Dịch & RAM: *Template Instantiation* (*Đúc Kiểu*) Và Ý Nghĩa Của `<T>`

Vì `std::vector` tự bản thân nó mới chỉ là **cái khuôn chưa đổ nguyên liệu**, nếu anh viết trơ trọi:

```cpp
std::vector myBag{}; // LỖI BIÊN DỊCH NGAY: Khuôn chưa biết đúc cho kiểu phần tử T nào!
```

trình biên dịch sẽ từ chối ngay lập tức, bởi nó không thể biết mỗi phần tử trong `myBag` nặng `4 bytes` (như `int`) hay nặng `40 bytes` (như `TheitiSupplyEntry`) để tính bước nhảy địa chỉ trên Heap!

Chỉ khi anh điền **tham số kiểu (*Template Type Argument*)** vào trong `<...>`, quá trình **Template Instantiation (*Khởi đúc khuôn*)** mới diễn ra lúc build:

```mermaid
flowchart LR
    Mold["Khuôn gốc: template (typename T) class vector"]
    Mold -- "Điền T = int" --> VecInt["Class cụ thể 1: vector of int (Mỗi ô Heap = 4 bytes)"]
    Mold -- "Điền T = TheitiShard" --> VecShard["Class cụ thể 2: vector of TheitiShard (Mỗi ô Heap = 40 bytes)"]
```

Từ sơ đồ trên, anh rút ra ngay **3 hệ quả vật lý cực kỳ rõ ràng**:
1. **`std::vector<int>` và `std::vector<TheitiShard>` là HAI KIỂU DỮ LIỆU KHÁC NHAU 100%!** Anh không bao giờ gán lẫn hay truyền `std::vector<int>` vào hàm đang chờ `std::vector<TheitiShard>` được — trình biên dịch bảo vệ an toàn kiểu tuyệt đối ngay từ lúc gõ code.
2. **Ý nghĩa của `T` phụ thuộc vào "vỏ khuôn" bọc bên ngoài nó:**
   - Trong **`std::vector<T>`**: Khuôn `vector` là *"danh sách mảng động liên tiếp"* -> `T` là **kiểu của từng phần tử nằm trong dải mảng trên Heap** (có thể chứa `0`, `1` hoặc `10.000` phần tử kiểu `T`).
   - Trong **`std::unique_ptr<T>`**: Khuôn `unique_ptr` là *"sổ đỏ sở hữu độc quyền 1 đối tượng"* (Bài 030) -> `T` là **kiểu của đối tượng đơn lẻ nằm trên Heap mà chiếc sổ đỏ này đang nắm giữ và sẽ tự `delete` khi hết phạm vi** (chỉ nắm `0` đối tượng nếu `nullptr`, hoặc đúng `1` đối tượng kiểu `T`).

---

### 03. Kỹ Thuật "Bóc Củ Hành 4 Lớp" Để Đọc Mọi Kiểu Dài Ngoằng Của Thư Viện Trong 5 Giây

Khi gặp các khuôn lồng vào nhau (một khuôn làm nguyên liệu `T` cho một khuôn khác!), anh đừng đọc lướt chữ cái mà hãy **tách từng lớp vỏ từ ngoài vào trong** như bóc các lớp của một củ hành.

Hãy thực hành ngay trên cái kiểu "dài nửa màn hình" lúc nãy:

```cpp
const std::vector<std::unique_ptr<BioHealth>>&
```

| Bước bóc vỏ | Lớp ký hiệu nhìn thấy | Dịch sang tiếng Việt cơ học (Stack / Heap / Quyền hạn) |
| :---: | :--- | :--- |
| **Lớp 1 (Ngoài cùng)** | `const ... &` | **Tham chiếu hằng chỉ-đọc** (`0` byte sao chép!): Người nhận chỉ được đứng nhìn qua tấm kính, cấm thêm/xóa phần tử. |
| **Lớp 2** | `std::vector< ... >` | Đối tượng được mượn nhìn là **một danh sách mảng động** quản lý một dải các ô liên tiếp trên Heap. |
| **Lớp 3** | `std::unique_ptr< ... >` | **Mỗi một ô** trong dải mảng đó là **một chiếc sổ đỏ sở hữu độc quyền (`8 bytes`)** (nghĩa là danh sách này là *Move-Only*, không thể bị sao chép cả danh sách!). |
| **Lớp 4 (Lõi trong cùng)** | `BioHealth` | Mỗi chiếc sổ đỏ đó đang trỏ tới và làm chủ **một hồ sơ máu/khiên `BioHealth` thật nằm trên Heap**. |

**Ghép lại thành 1 câu tiếng Việt trôi chảy:**
> *"Đây là một tham chiếu chỉ-đọc mượn nhìn vào một danh sách mảng động, trong đó mỗi phần tử của danh sách nắm quyền sở hữu độc quyền một hồ sơ `BioHealth` trên Heap."*

Thấy không anh? Khi bóc từng lớp từ ngoài vào trong, dù kiểu thư viện có lồng `2` hay `3` tầng `<...>`, không còn một ký tự nào có thể dọa được anh nữa!

---

### 04. Từ Điển Bỏ Túi: 6 Tên Kiểu Nội Bộ Hay Gặp Khi Tra Cứu Tài Liệu C++ (`value_type`, `size_type`...)

Khi anh đưa chuột lên một hàm của `std::vector` trong Visual Studio (IntelliSense Tooltip) hoặc mở trang tài liệu chuẩn `cppreference.com`, anh sẽ rất hay thấy chữ ký hàm không viết thẳng chữ `T` mà lại viết những tên như `value_type`, `const_reference`, hay `size_type`:

```cpp
// Chữ ký nguyên bản anh thấy trong tài liệu của std::vector<T>:
reference       front();
const_reference front() const;
size_type       size() const noexcept;
```

Thực ra bên trong class khuôn `std::vector<T>`, các tác giả thư viện chỉ đặt sẵn mấy **tên gọi tắt nội bộ** để thống nhất cho mọi container STL mà thôi! Dưới đây là bảng dịch 1-đối-1 anh có thể dùng để tra cứu suốt đời (ví dụ đang xét `std::vector<TheitiShard>`):

| Tên kiểu trong tài liệu STL | Bản chất thật khi `T = TheitiShard` | Ý nghĩa thực tế khi anh đọc chữ ký API |
| :--- | :--- | :--- |
| **`value_type`** | `TheitiShard` | Chính là kiểu phần tử gốc `T` mà anh đã điền vào `<T>`! |
| **`reference`** | `TheitiShard&` | Tham chiếu cho phép sửa trực tiếp phần tử thật nằm trong mảng Heap của vector. |
| **`const_reference`** | `const TheitiShard&` | Tham chiếu hằng chỉ-đọc bám vào phần tử thật trong mảng Heap (không tạo bản sao). |
| **`pointer` / `const_pointer`** | `TheitiShard*` / `const TheitiShard*` | Địa chỉ con trỏ trỏ thẳng vào phần tử trên mảng Heap (ví dụ kết quả của `.data()`). |
| **`size_type`** | `std::size_t` *(số nguyên **không dấu** `64-bit` trên máy 64-bit)* | Kiểu dùng để đếm số lượng phần tử (`.size()`, `.capacity()`). **Cẩn thận: không bao giờ âm!** |
| **`iterator` / `const_iterator`** | Bộ chạy đánh dấu vị trí phần tử | "Ngón tay chỉ vị trí" dùng cho vòng lặp hoặc các thuật toán tìm/xóa (`.begin()`, `.end()`). |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> Cho kiểu dữ liệu: `std::unique_ptr<std::vector<std::string>>`.
> Hãy bóc củ hành từ ngoài vào trong để xem kiểu này **khác gì** với `std::vector<std::unique_ptr<std::string>>`? Và `std::vector<std::string>::value_type` chính là kiểu gì?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> 1. **`std::unique_ptr<std::vector<std::string>>`:** Ngoài cùng là **1 chiếc sổ đỏ `unique_ptr` duy nhất** sở hữu nguyên cả 1 đối tượng `std::vector` trên Heap, bên trong vector đó chứa các chuỗi `std::string` thông thường.
> 2. **`std::vector<std::unique_ptr<std::string>>`:** Ngoài cùng là **1 danh sách `std::vector`**, nhưng mỗi phần tử bên trong danh sách lại là một chiếc sổ đỏ `unique_ptr` riêng lẻ sở hữu 1 chuỗi `std::string` trên Heap! (Đảo thứ tự lớp vỏ `<...>` là đổi hoàn toàn cấu trúc bộ nhớ!).
> 3. **`std::vector<std::string>::value_type`** chính là kiểu phần tử **`std::string`**.
> </details>

---

# CHẶNG 2 — PHẦN II. BÍ DANH KIỂU `using`, QUY TẮC SUY LUẬN THẬT CỦA `auto` & FUNCTION TEMPLATE ĐƠN GIẢN

### 05. Từ Khóa `using` (*Type Alias*): Thu Gọn Kiểu Thư Viện Dài Ngoằng Thành Ngôn Ngữ Thiết Kế Game

Sau khi đã biết đọc kiểu dài `std::vector<std::unique_ptr<BioHealth>>`, câu hỏi tiếp theo của một lập trình viên thực chiến là: *"Chẳng lẽ ở 15 hàm khác nhau trong project, chỗ nào mình cũng phải gõ lặp đi lặp lại cả cụm dài ngoằng ấy sao?"*

Tất nhiên là **KHÔNG**! C++ hiện đại cung cấp từ khóa **`using` (*Type Alias — Bí danh kiểu*)** với cú pháp giống hệt một phép gán trực quan `using TênDễĐọc = KiểuGốcDàiNgoằng;`:

```cpp
// Đặt bí danh kiểu mang đậm ngôn ngữ nghiệp vụ của Prototype of Devourer:
using SupplyEntryList      = std::vector<TheitiSupplyEntry>;
using DuplioHealthOwner    = std::unique_ptr<BioHealth>;
using GarrisonHealthRoster = std::vector<DuplioHealthOwner>;
```

Nhìn phép màu xảy ra trên chữ ký hàm trước và sau khi dùng `using`:
- **Trước khi có `using` (nặng nề chi tiết kỹ thuật):**
  `bool EnlistGarrisonUnit(std::unique_ptr<BioHealth> unitHealth);`
  `const std::vector<TheitiSupplyEntry>& Supplies() const;`
- **Sau khi có `using` (đọc lên hiểu ngay luật gameplay trong 2 giây):**
  `bool EnlistGarrisonUnit(DuplioHealthOwner unitHealth);`
  `const SupplyEntryList& Supplies() const;`

**Hai sự thật bản chất cần nhớ rõ về `using`:**
1. **`using` chỉ là một tờ nhãn dán tên gọi, KHÔNG tạo ra kiểu dữ liệu mới tách biệt!**
   Đối với trình biên dịch, `SupplyEntryList` và `std::vector<TheitiSupplyEntry>` là **100% cùng một kiểu duy nhất** (`0` byte chi phí phụ thêm lúc chạy, truyền qua lại cho nhau hoàn toàn hợp lệ — trong `CA-01` của Lab 02 ta dùng `std::is_same_v` kiểm chứng trực tiếp điều này!).
2. **Vì sao chuẩn C++ hiện đại ưu tiên `using` thay cho `typedef` cổ điển của ngôn ngữ C?**
   Trong code cũ anh có thể gặp `typedef std::vector<TheitiSupplyEntry> SupplyEntryList;`. Cả hai làm đúng cùng một việc, nhưng `using` đưa **cái tên mới lên đầu bên trái dấu `=`** cực kỳ dễ tìm bằng mắt, và sau này còn kết hợp mượt mà với cả Template — nên trong code C++20 mới, anh cứ dùng thống nhất `using` 100%!

---

### 06. Giải Phẫu Cơ Chế Suy Luận Thật Sự Của `auto`: Cái Bẫy Lột Bỏ `const` Và `&`!

Ở Bài 018, anh đã làm quen với `for (const auto& item : list)` khi duyệt mảng. Hôm nay ở Bài 034, ta mở nắp trình biên dịch để hiểu **quy tắc suy luận thật sự của `auto`** trong mọi tình huống — vì nếu không nắm quy tắc này, dùng `auto` bừa bãi sẽ đẻ ra hàng tá bản sao ngầm hoặc lỗi sửa nhầm bản sao!

> **Quy luật sắt đá của C++:**
> **Một chữ `auto` đứng trần trụi một mình LUÔN LUÔN LỘT BỎ cả khóa `const` lẫn dấu tham chiếu `&` của biểu thức vế phải, để tạo ra MỘT BIẾN GIÁ TRỊ BẢN SAO ĐỘC LẬP MỚI trên Stack!**

Hãy nhìn bảng truy vết 4 cách viết khi gọi cùng một hàm `const SupplyEntryList& Supplies() const;` (vốn trả về tham chiếu hằng mượn kho gốc với `0` byte sao chép):

| Câu lệnh bên nơi gọi | Kiểu thật mà compiler suy ra cho biến `x` | Chuyện gì xảy ra trên Stack & Heap? | Khi nào dùng? |
| :--- | :--- | :--- | :--- |
| **`auto x{sector.Supplies()};`** | `SupplyEntryList` *(MẤT sạch cả `const` lẫn `&`!)* | **SAO CHÉP TOÀN BỘ VECTOR!** Xin mảng Heap mới, chép lại từng phần tử một từ kho gốc sang `x`! | Chỉ dùng khi anh **cố ý** muốn tạo một bản sao riêng biệt để sửa nháp. |
| **`const auto& x{sector.Supplies()};`** | `const SupplyEntryList&` | **`0` byte sao chép!** `x` bám trực tiếp vào vector gốc trong `sector` ở chế độ chỉ-đọc an toàn. | **Mặc định khuyên dùng số 1** khi hứng kết quả tham chiếu hoặc duyệt danh sách chỉ đọc! |
| **`auto& x{mutableVec.front()};`** | `TheitiSupplyEntry&` | **`0` byte sao chép!** `x` bám trực tiếp vào phần tử đầu tiên trong mảng Heap để **sửa thẳng vào kho gốc**. | Khi cần sửa trực tiếp phần tử thật bên trong container (Cảnh 2 Lab 01). |
| **`const auto* p{sector.PeekSupplyAt(0)};`** *(hoặc `auto*`)* | `const TheitiSupplyEntry*` | Hứng địa chỉ con trỏ (`8 bytes`), nhìn thấy ngay dấu `*` trên mặt chữ để nhớ kiểm tra `if (p != nullptr)`! | Khi hứng API trả về con trỏ có thể `nullptr` (luôn viết rõ `auto*` thay vì `auto` trơ để thấy rõ đây là pointer!). |

---

### 07. Kỷ Luật Dùng `auto`: Ba Nơi `auto` Tỏa Sáng Và Hai Nơi `auto` Thành Bẫy Ngầm

Nhiều người mới thấy `auto` tiện quá liền viết `auto` ở khắp mọi dòng code. Các chuẩn mực C++ công nghiệp (như *C++ Core Guidelines* và chuẩn code của Epic Games / Google) đều dặn một nguyên tắc rất tỉnh táo: **Dùng `auto` để bỏ sự lặp chữ thừa thãi, KHÔNG dùng `auto` để giấu mất kiểu dữ liệu quan trọng trước mắt người đọc!**

- **3 nơi `auto` cực kỳ sáng sủa nên dùng:**
  1. **Kiểu đã hiện rõ mồn một ngay ở vế phải:**
     `auto core{std::make_unique<BioHealth>("DUP-01", 100, 20)};` *(Viết lặp `std::unique_ptr<BioHealth>` ở vế trái chỉ làm dòng code dài gấp đôi vô ích!)*.
  2. **Vòng lặp duyệt container với tham chiếu rõ ràng:**
     `for (const auto& entry : sector.Supplies())` *(hoặc `for (auto& entry : ...)` khi cần sửa)*.
  3. **Kiểu iterator nội bộ dài lê thê của STL:**
     `auto it{supplies.begin()};` thay cho ` std::vector<TheitiSupplyEntry>::iterator it{supplies.begin()};`.

- **2 nơi tuyệt đối TRÁNH lạm dụng `auto` mù quáng:**
  1. **Biến số học đếm chỉ số từ `.size()` — Bẫy tràn ngược số không dấu `std::size_t`!**
     Hàm `vec.size()` trả về `size_type` tức `std::size_t` (**số nguyên không dấu 64-bit**). Nếu anh viết:
     ```cpp
     std::vector<int> emptyVec{};
     auto count{emptyVec.size()}; // count mang kiểu std::size_t (KHÔNG DẤU!)
     // Nếu tính (count - 1): 0 trừ 1 trên số không dấu KHÔNG RA -1,
     // mà TRÀN NGƯỢC thành 18.446.744.073.709.551.615 -> Vòng lặp chạy điên loạn crash RAM!
     ```
     Khi làm việc với chỉ số số nguyên có thể trừ hoặc kiểm `< 0`, hãy ép kiểu rõ ràng sang `const int count{static_cast<int>(emptyVec.size())};`!
  2. **Khi nhìn vào dòng code không đoán nổi kiểu trả về là gì:** Nếu thấy `auto info{ProcessNode(node)};`, người đọc phải mở file khác tra mới biết `info` là `bool`, `int`, con trỏ hay cả một `struct` lớn -> những chỗ như vậy viết thẳng kiểu tường minh `const DamageReport report{...};` giúp code tự giải thích tốt hơn gấp bội!

---

### 08. Đọc Hiểu Một *Function Template* Đơn Giản (`template <typename T>`)

Bên cạnh các **Class Template** đúc ra kiểu dữ liệu (như `std::vector<T>`, `std::unique_ptr<T>`), thư viện chuẩn C++ còn có hàng trăm **Function Template (*Khuôn đúc hàm*)** như `std::max`, `std::min`, `std::clamp`, `std::swap`, `std::make_unique`.

Tin vui cho anh là cấu tạo của một Function Template đơn giản chỉ gồm **một dòng đội mũ `template <typename T>` đặt ngay phía trên một hàm bình thường**:

```cpp
// Tầng 1 (Chiếc mũ khai báo khuôn): "Này compiler, chữ T dưới đây là 1 ô trống kiểu dữ liệu!"
template <typename T>
// Tầng 2 (Hàm bình thường dùng T như một kiểu đã biết):
T ClampMetric(const T& value, const T& minVal, const T& maxVal) {
    if (value < minVal) {
        return minVal;
    }
    if (maxVal < value) {
        return maxVal;
    }
    return value;
}
```
*(Ghi chú nhỏ khi đọc tài liệu cũ: Anh sẽ thấy có tài liệu viết `template <class T>` thay vì `template <typename T>`. Ở vị trí khai báo tham số khuôn này, hai từ khóa `typename` và `class` có ý nghĩa **giống hệt nhau 100%** — cả kiểu `int`, `double` lẫn `class` đều truyền vào `template <class T>` được! Code C++20 hiện đại chuộng viết `typename T` hơn vì chữ `typename` nói đúng bản chất "bất kỳ tên kiểu nào".)*

#### Hai cách gọi một Function Template trong thực tế:

1. **Cách 1 — Để trình biên dịch tự đoán `T` (*Template Argument Deduction*):**
   Khi anh gọi `ClampMetric(145, 0, 100)`, trình biên dịch nhìn thấy cả 3 đối số `145`, `0`, `100` đều mang kiểu `int` -> nó tự suy luận `T = int` và tự đúc ra hàm `int ClampMetric(const int&, const int&, const int&)` mà anh không cần gõ `<int>`!
2. **Cách 2 — Chỉ định rõ `<Kiểu>` khi các đối số khác kiểu nhau hoặc không có đối số để đoán:**
   - Nếu anh gọi `ClampMetric(1.25, 0, 1.0)`: đối số thứ nhất là `double`, đối số thứ hai `0` lại là `int`! Khuôn yêu cầu cả 3 tham số cùng một kiểu `T` nên trình biên dịch bối rối báo lỗi ngay. Lúc này anh hoặc viết đồng nhất `ClampMetric(1.25, 0.0, 1.0)`, hoặc chỉ định rõ **`ClampMetric<double>(1.25, 0, 1.0)`** để ra lệnh *"đúc bản `T = double` và tự đổi số `0` sang `0.0` cho tôi!"*.
   - Còn với những hàm như `std::make_unique<BioHealth>("DUP-01", 100, 20)` (hay sau này trong UE5 là `Cast<AMyDuplio>(Actor)`): tham số truyền vào không phải là `BioHealth` mà là các tham số của Constructor, trình biên dịch không thể tự đoán `T` từ đối số, nên ta **luôn viết rõ `<BioHealth>`** ngay sau tên hàm!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Cho `std::vector<TheitiShard> bag{TheitiShard{"S1", 80, 15}};`.
> 1. Nếu viết `auto item{bag.back()}; item.weightGrams = 50;`, hỏi `bag.back().weightGrams` bằng `15` hay `50`?
> 2. Vì sao lời gọi `std::max(25, 40.5)` bị lỗi biên dịch, và sửa thế nào cho đúng?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> 1. **Vẫn bằng `15`!** Vì `bag.back()` trả về `TheitiShard&`, nhưng từ khóa `auto` đứng một mình đã **lột bỏ dấu `&`** và tạo bản sao độc lập `item` trên Stack. Muốn sửa phần tử thật trong `bag`, phải viết `auto& item{bag.back()};`!
> 2. Khuôn `std::max` có chữ ký `template <typename T> const T& max(const T& a, const T& b);` đòi cả `a` và `b` cùng một kiểu `T`. Truyền `25` (`int`) và `40.5` (`double`) làm suy luận kiểu mâu thuẫn! Sửa gọn bằng `std::max(25.0, 40.5)` hoặc chỉ định rõ `std::max<double>(25, 40.5)`.
> </details>

---

# CHẶNG 3 — PHẦN III. PHƯƠNG PHÁP 5 BƯỚC ĐỌC CHỮ KÝ API TỪ TÀI LIỆU (HỢP ĐỒNG KIỂU, PRECONDITION & LIFETIME)

### 09. Quy Trình 5 Câu Hỏi Vàng Khi Tra Cứu Bất Kỳ Chữ Ký API Nào Trong Tài Liệu

Khi anh dùng một hàm từ thư viện chuẩn STL, từ thư viện bên thứ ba, hoặc đọc một API mà AI gợi ý, chỉ nhìn tên hàm thôi là công thức dẫn tới crash ngầm! Để đạt chuẩn *"Tra được hợp đồng một API và gọi đúng kiểu; nhận ra điều kiện trước khi gọi"*, anh hãy soi chữ ký API qua đúng **5 Câu Hỏi Vàng** sau:

```mermaid
flowchart TD
    Sig["Đọc một chữ ký API thư viện / tài liệu"]
    Q1["1. KIỂU PHẦN TỬ (T): API đang thao tác trên kiểu dữ liệu gốc nào?"]
    Q2["2. ĐẦU VÀO: Mượn đọc (const ref), mượn sửa (ref), hay chiếm sở hữu (value / rvalue)?"]
    Q3["3. TRẢ VỀ: Bản sao mới (T), con trỏ có thể nullptr (const T*), hay tham chiếu ruột container?"]
    Q4["4. PRECONDITION: Điều kiện TRƯỚC khi gọi (cấm rỗng !empty, chỉ số trong biên, lo không vượt hi)?"]
    Q5["5. LIFETIME CONTRACT: Nếu trả về tham chiếu / con trỏ / iterator, sự kiện nào làm nó hết hiệu lực?"]
    Sig --> Q1 --> Q2 --> Q3 --> Q4 --> Q5
```

Hãy đặc biệt lưu ý **Câu hỏi số 4 (*Precondition*)** và **Câu hỏi số 5 (*Lifetime Contract*)** — vì đây là hai phần **KHÔNG nằm hết trên dòng code chữ ký**, mà nằm ở dòng chữ ghi chú trong tài liệu của hàm:
- **Precondition (*Điều kiện tiên quyết trước khi gọi*):** Trong C++ hiệu năng cao (cả STL lẫn game engine), rất nhiều hàm truy cập nhanh **không tự kiểm tra lỗi giùm anh ở mỗi lần gọi** để tiết kiệm từng xung nhịp CPU. Thay vào đó, tài liệu ghi rõ *"Calling `front()` on an empty container causes Undefined Behavior"*. Nghĩa là trách nhiệm kiểm tra `if (!vec.empty())` trước khi bấm cò gọi `vec.front()` thuộc về **người gọi**!
- **Lifetime Contract (*Hợp đồng thời gian sống*):** Nếu một API trả về **bản sao giá trị `T`**, anh mang đi đâu dùng bao lâu cũng được. Nhưng hễ API trả về **tham chiếu `const T&`, con trỏ `const T*`, hoặc `iterator`** chĩa vào bên trong một đối tượng chủ (như `std::vector`), thì kết quả đó **chỉ là vé mượn tạm thời**: ngay khi đối tượng chủ bị hủy, `clear()`, `erase()`, hoặc `push_back()` làm cấp phát lại mảng Heap (Bài 029!), tấm vé mượn đó hóa thành *dangling reference/pointer* ngay lập tức!

---

### 10. Thực Hành Mổ Xẻ Trực Tiếp 4 Chữ Ký API Thật Của Thư Viện Chuẩn C++20

Hãy áp dụng ngay 5 Câu Hỏi Vàng trên để "khám nghiệm" 4 chữ ký API thật mà anh gặp liên tục trong các bài trước và suốt phần còn lại của dự án:

#### API 1: `std::clamp` (trong `<algorithm>`)
```cpp
template <class T>
constexpr const T& clamp(const T& v, const T& lo, const T& hi);
```
1. **Kiểu `T`:** Bất kỳ kiểu nào so sánh thứ tự được bằng phép `<` (`int`, `double`, `float`...).
2. **Đầu vào:** Ba tham chiếu hằng `const T&` (mượn chỉ-đọc, `0` copy, cả 3 **bắt buộc cùng một kiểu `T`**!).
3. **Trả về:** `const T&` — trả lại tham chiếu trỏ tới một trong ba đối số `v`, `lo`, hoặc `hi`!
4. **Precondition sống còn trong tài liệu:** **`lo` KHÔNG ĐƯỢC LỚN HƠN `hi` (`!(hi < lo)`)!** Nếu anh truyền nhầm `std::clamp(hp, 100, 0)` (cận dưới `100` lớn hơn cận trên `0`), chuẩn C++ quy định đó là **Undefined Behavior**! *(Chính vì thế trong Lab 02 lát nữa, hàm `ClampMetric<T>` của chúng ta tự động kiểm tra và đảo lại nếu người gọi truyền ngược `minVal > maxVal`!).*
5. **Lifetime nguy hiểm ít ai ngờ:** Vì `std::clamp` trả về **tham chiếu `const T&`**, anh luôn nên hứng kết quả vào **biến giá trị** `const int cleanHp{std::clamp(rawHp, 0, maxHp)};` (sao chép ngay con số ra biến mới), **TUYỆT ĐỐI KHÔNG** hứng bằng `const int& ref{std::clamp(rawHp, 0, maxHp + 10)};` vì đối số tạm `maxHp + 10` chết ngay cuối dấu chấm phẩy làm `ref` treo lơ lửng (*dangling*)!

#### API 2: `std::vector<T>::back()` (trong `<vector>`)
```cpp
reference       back();
const_reference back() const;
```
1. **Kiểu phần tử:** `T` (`value_type` của vector).
2. **Đầu vào:** Không có tham số (thao tác trên chính đối tượng vector hiện tại). Nếu vector là biến thường thì gọi bản trên trả về `T&`; nếu vector là `const` thì gọi bản dưới trả về `const T&`.
3. **Precondition sống còn:** **`!empty()` (vector phải có ít nhất 1 phần tử)!** Gọi `vec.back()` hay `vec.front()` khi `vec.empty() == true` là **Undefined Behavior** tức khắc (chọc thẳng vào địa chỉ `nullptr - sizeof(T)`!).
4. **Lifetime:** Tham chiếu trả về mất hiệu lực ngay khi phần tử cuối bị `pop_back()`, vector bị hủy, hoặc vector `push_back()` vượt `capacity()` làm dời mảng Heap.

#### API 3: `std::vector<T>::operator[]` so với `std::vector<T>::at()`
```cpp
const_reference operator[](size_type pos) const; // Nhanh tối đa, KHÔNG tự kiểm biên!
const_reference at(size_type pos) const;         // Có tự kiểm biên, ném ngoại lệ std::out_of_range!
```
- `vec[pos]` có **Precondition cứng `pos < vec.size()`**: vượt biên là UB (chỉ bắt được khi bật cờ kiểm tra thư viện `-D_GLIBCXX_ASSERTIONS` + Sanitizer).
- Trong code gameplay (và đặc biệt trong môi trường game engine thường tắt Exception để tối ưu tốc độ), mẫu an toàn và rõ ràng nhất là bọc qua hàm kiểm biên trả con trỏ `TryBorrowAt(vec, index)` trả về `nullptr` khi ngoài miền như anh đã rèn luyện từ Bài 028–032!

#### API 4: `std::make_unique<T>` (trong `<memory>`)
```cpp
template <class T, class... Args>
std::unique_ptr<T> make_unique(Args&&... args);
```
*(Đừng sợ dấu ba chấm `Args&&...` — anh chỉ cần đọc ý nghĩa sử dụng của nó: "nhận vào bất kỳ danh sách đối số nào khớp với Constructor của lớp `T`"!)*
- **Đầu vào:** Các đối số dùng để khởi tạo `T` (ví dụ `("DUP-01", 120, 30)`).
- **Trả về:** Một chiếc sổ đỏ `std::unique_ptr<T>` mới tinh vừa cấp phát `T` trên Heap.
- **Precondition & Lifetime:** Không có precondition khắt khe nào; quyền sở hữu thuộc hoàn toàn về biến nhận `std::unique_ptr<T>` ở bên ngoài, tự động giải phóng khi biến nhận kết thúc vòng đời.

---

### 11. Hai Quy Luật Đặc Thù Của Function Template: Yêu Cầu Ngầm Trên `T` & Vì Sao Phải Viết Ngay Trong File `.h`!

Khi đọc hoặc viết một Function Template nhỏ như `ClampMetric<T>` hay `TryBorrowAt<T>`, có **hai điểm khác biệt căn bản** so với hàm thường mà anh đã học ở Bài 022:

1. **Quy luật 1 — Khuôn hàm đặt ra "Yêu cầu ngầm" lên kiểu `T`:**
   Trong thân hàm `ClampMetric<T>`, ta có viết biểu thức `if (value < minVal)`.
   - Nếu anh truyền `T = int`, `double`, hay `std::string`: cả 3 kiểu này đều có sẵn phép toán `<`, nên khuôn đúc thành công mỹ mãn!
   - Nhưng nếu anh truyền `T = TheitiShard` (một `struct` tự định nghĩa chưa dạy cho C++ biết so sánh shard nào "nhỏ hơn" shard nào bằng dấu `<`), trình biên dịch lúc đúc khuôn sẽ dừng lại báo lỗi `no match for 'operator<'`! *(Tới C++20 nâng cao, người ta có thêm từ khóa `concepts` để viết yêu cầu này nổi lên mặt chữ, còn ở mức nền tảng hiện tại anh chỉ cần nhìn xem thân hàm khuôn gọi phép toán gì trên `T` là biết ngay điều kiện của `T`!).*

2. **Quy luật 2 — Vì sao Function Template BẮT BUỘC đặt cả phần định nghĩa thân hàm ngay trong file Header `.h`?**
   Ở Bài 022, với hàm thường `int ClampInt(int v, int lo, int hi)`, ta khai báo dòng đầu ở `.h` và giấu phần thân `{ ... }` sang `.cpp`.
   **Nhưng với Function Template `template <typename T> T ClampMetric(...)`, anh PHẢI để toàn bộ phần thân hàm ngay trong file `.h`!**
   - **Lý do cơ học:** Như ta đã biết ở Mục 01, bản thân cái khuôn `ClampMetric<T>` chưa phải là mã máy! Nếu anh giấu cái khuôn vào `utils.cpp` mà trong `utils.cpp` chưa hề gọi `ClampMetric<double>`, thì lúc biên dịch `utils.cpp` trình biên dịch **chẳng đúc ra bản mã máy nào cả**. Đến khi `main.cpp` chỉ `#include "utils.h"` (thấy mỗi dòng tiêu đề, không thấy ruột khuôn!) mà đòi dùng `ClampMetric<double>`, bước ghép nối cuối cùng (**Linker**) sẽ nổ lỗi `undefined reference to ClampMetric<double>` ngay!
   - Đặt trọn vẹn Function Template trong file `.h` (có `#pragma once` ở đầu) giúp bất kỳ file `.cpp` nào `#include` cũng nhìn thấy trọn chiếc khuôn để tự đúc đúng kiểu `T` nó cần (và Linker C++ đủ thông minh để tự gộp các bản đúc trùng kiểu lại không hề bị lỗi trùng lặp!).

---

### 12. Bảng Tổng Hợp Đối Chiếu Nhanh: Các Khuôn & Công Cụ Kiểu Hiện Đại Trong Bài 034

| Công cụ / Cú pháp C++20 | Bản chất thật sự | Lỗi dùng sai phổ biến nhất cần tránh |
| :--- | :--- | :--- |
| **`std::vector<T>`** | Khuôn mảng động sở hữu `0..N` phần tử kiểu `T` liên tiếp trên Heap | Gọi `.front()` / `.back()` khi `.empty()` (UB); giữ `&vec[i]` qua lệnh `push_back()` (dangling!). |
| **`std::unique_ptr<T>`** | Khuôn sổ đỏ sở hữu độc quyền `0..1` đối tượng kiểu `T` trên Heap | Dùng `for (auto x : vecOfUniquePtr)` (đòi copy `unique_ptr` -> lỗi compile! Phải dùng `const auto&`). |
| **`using Alias = Type;`** | Nhãn dán bí danh dễ đọc cho một kiểu sẵn có (`100%` cùng một kiểu) | Tưởng nhầm `using` tạo ra kiểu mới ngăn truyền lẫn với kiểu gốc. |
| **`auto` vs `const auto&` / `auto&`** | `auto` lột bỏ `const` & `&` tạo bản sao; `const auto&` / `auto&` giữ tham chiếu `0` copy | Dùng `auto` hứng hàm trả về `T&` rồi sửa biến đó mà tưởng đang sửa kho gốc! |
| **`template <typename T> Fn(...)`** | Khuôn đúc hàm lúc biên dịch, đặt trọn định nghĩa ngay trong file `.h` | Truyền 2 đối số lệch kiểu (`int` vs `double`) làm gãy suy luận `T`; hoặc đem thân hàm khuôn giấu sang `.cpp`. |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Tra chữ ký `const std::string& FrontLog(const std::vector<std::string>& logs)` (bên trong thân hàm viết `return logs.front();`):
> 1. **Precondition** bắt buộc người gọi phải đảm bảo trước khi gọi `FrontLog(myLogs)` là gì?
> 2. Nếu người gọi viết `const std::string& first{FrontLog(myLogs)}; myLogs.clear(); std::cout << first;`, hợp đồng nào đã bị phá vỡ?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> 1. **Precondition:** `!myLogs.empty()` (`myLogs` phải có ít nhất 1 chuỗi), vì bên trong gọi `logs.front()` sẽ gây Undefined Behavior ngay nếu danh sách rỗng!
> 2. **Vi phạm hợp đồng Lifetime (*Dangling Reference*):** `first` chỉ là tham chiếu mượn trực tiếp phần tử `myLogs[0]` trên Heap. Lệnh `myLogs.clear()` đã hủy sạch các phần tử `std::string` trong vector, khiến `std::cout << first;` đọc vào vùng nhớ đã chết!
> </details>

---

# CHẶNG 4 — PHẦN IV. TRƯỜNG HỢP BIÊN & 4 BẪY ĐỌC KIỂU / TEMPLATE KIỂM CHỨNG TRÊN GCC 13.3

Một trong những rào cản lớn nhất khiến người mới "sợ" Template C++ là các dòng báo lỗi biên dịch của Template thường dài hơn hàm thường. Thực ra chúng dài chỉ vì trình biên dịch lịch sự **in kèm toàn bộ gia phả từ dòng anh gọi dẫn tới dòng bên trong khuôn bị kẹt**! Dưới đây là **4 bẫy thật 100%** em đã biên dịch và chạy trên **GCC 13.3**, kèm hướng dẫn anh đọc đúng "dòng chốt hạ" chỉ trong 3 giây.

---

### 13. Bẫy 1 — Suy Luận Kiểu Mâu Thuẫn Khi Pha Trộn Đối Số (`deduced conflicting types`)

Khi gọi một Function Template đòi các tham số có cùng kiểu `T` (như `std::max`, `std::min`, `std::clamp`, hoặc `ClampMetric<T>` của ta), chỉ cần vô tình truyền lẫn một biến `double` với hai hằng số nguyên `0, 1`:

```cpp
void BadClampDeduction() {
    double ratio{1.35};
    auto res{ClampMetric(ratio, 0, 1)}; // ratio la double, nhung 0 va 1 la int!
}
```

Trình biên dịch GCC 13.3 báo lỗi như sau:

```text
error: no matching function for call to 'ClampMetric(double&, int, int)'
   13 |     auto res{ClampMetric(ratio, 0, 1)};
      |              ~~~~~~~~~~~^~~~~~~~~~~~~
note: candidate: 'template<class T> T ClampMetric(const T&, const T&, const T&)'
note:   template argument deduction/substitution failed:
note:   deduced conflicting types for parameter 'const T' ('double' and 'int')
```

**Mẹo đọc thông báo lỗi Template trong 3 giây:**
- Đừng hoảng vì 4 dòng chữ — hãy nhìn thẳng xuống **dòng `note:` cuối cùng**: `deduced conflicting types for parameter 'const T' ('double' and 'int')` (*"Suy luận ra các kiểu mâu thuẫn nhau cho ô trống `T`: chỗ thì bảo `double`, chỗ lại bảo `int`!"*).
- **2 cách sửa sạch gọn:**
  1. Viết đồng nhất các hằng số theo kiểu số thực: `ClampMetric(ratio, 0.0, 1.0)`.
  2. Hoặc chỉ định rõ nguyên liệu cho khuôn: `ClampMetric<double>(ratio, 0, 1)`.

---

### 14. Bẫy 2 — Vòng Lặp `for (auto unit : roster)` Vô Tình Đòi Sao Chép `std::unique_ptr`!

Khi duyệt một danh sách thông thường `std::vector<int>`, nếu ai đó lỡ tay quên dấu `&` mà viết `for (auto x : vec)` thì chương trình vẫn chạy (chỉ âm thầm tốn công chép giá trị). Nhưng khi danh sách là `GarrisonHealthRoster` (`std::vector<std::unique_ptr<BioHealth>>`), quên dấu `&` sẽ làm nổ tung trình biên dịch ngay lập tức:

```cpp
void BadAutoCopiesUniquePtr(const GarrisonHealthRoster& roster) {
    for (auto unit : roster) { // QUEN '&' -> auto doi COPY tung chiec unique_ptr!
        // ...
    }
}
```

Chẩn đoán nguyên văn của GCC 13.3:

```text
error: use of deleted function 'std::unique_ptr<_Tp, _Dp>::unique_ptr(const std::unique_ptr<_Tp, _Dp>&) [with _Tp = BioHealth; _Dp = std::default_delete<BioHealth>]'
   21 |     for (auto unit : roster) {
      |                      ^~~~~~
note: declared here
  522 |       unique_ptr(const unique_ptr&) = delete;
```

**Bản chất:** Như anh đã nắm ở Mục 06, chữ `auto` đứng trơ trọi lột bỏ `const` và `&`, cố tạo ra một biến `std::unique_ptr<BioHealth> unit` mới tinh bằng cách gọi Copy Constructor trên từng phần tử của `roster`!
**Cách sửa chuẩn mực:** Luôn mượn tham chiếu hằng `for (const auto& unit : roster)` (chỉ đọc `0` copy, không đụng vào quyền sở hữu!).

---

### 15. Bẫy 3 — Gọi `.front()` / `.back()` Trên Vector Rỗng: Bắt Quả Tang Lỗi Vi Phạm *Precondition* Bằng `-D_GLIBCXX_ASSERTIONS`!

Trong tài liệu chuẩn của `std::vector<T>::front()`, điều kiện trước khi gọi (*Precondition*) ghi rõ: **`!empty()`**. Nếu ở chế độ Release bình thường anh gọi `emptyVec.front()`, chương trình không hề có `if` bảo vệ mà đâm sầm vào vùng nhớ rác gây **Undefined Behavior**.

Nhưng khi anh bật cờ kiểm tra hợp đồng thư viện **`-D_GLIBCXX_ASSERTIONS`** (cờ mà em luôn cài sẵn trong lệnh kiểm thử Sanitizer của chúng ta!), hãy xem thư viện chuẩn của GCC 13.3 bắt sống và in ra thông báo gì khi chạy đoạn code `std::vector<int> empty{}; return empty.front();`:

```text
/usr/include/c++/13/bits/stl_vector.h:1211:
constexpr std::vector<_Tp, _Alloc>::reference std::vector<_Tp, _Alloc>::front()
[with _Tp = int; _Alloc = std::allocator<int>; reference = int&]:
Assertion '!this->empty()' failed.
```

Anh hãy nhìn dòng thông báo thực tế tuyệt đẹp trên:
1. Cụm `[with _Tp = int; ... reference = int&]` chính là minh chứng sống động cho bảng từ điển ở Mục 04: bên trong khuôn `vector`, kiểu trả về `reference` được thay thế thành `int&`!
2. Cụm `Assertion '!this->empty()' failed.` chỉ đích danh điều kiện tiên quyết mà người gọi đã vi phạm!
- **Quy tắc thực chiến:** Không bao giờ gọi trực tiếp `.front()` hay `.back()` nếu chưa kiểm tra `!vec.empty()`, hoặc hãy đi qua hàm khuôn bọc an toàn `TryBorrowFront(vec)` / `TryBorrowBack(vec)` trả về `nullptr` khi danh sách rỗng!

---

### 16. Bẫy 4 — Truyền `struct` Chưa Có Phép Toán `<` Vào Khuôn Đòi So Sánh Thứ Tự (`In instantiation of ...`)

Giả sử anh có một `struct UncomparableNode { std::string id; int power; };` và truyền thẳng nó vào `ClampMetric(a, a, b)`:

```text
sector_catalog.h: In instantiation of 'T ClampMetric(const T&, const T&, const T&) [with T = UncomparableNode]':
verify_poa34_traps_and_ex.cpp:36:23:   required from here
sector_catalog.h:34:15: error: no match for 'operator<' (operand types are 'const UncomparableNode' and 'const UncomparableNode')
   34 |     if (value < actualLow) {
      |         ~~~~~~^~~~~~~~~~~
```

**Cách đọc thông báo `In instantiation of ...` cực nhanh:**
1. Dòng `In instantiation of ... [with T = UncomparableNode]` báo: *"Lỗi xảy ra trong lúc đúc khuôn `ClampMetric` với nguyên liệu `T = UncomparableNode`."*
2. Dòng `required from here` chỉ **chính xác số dòng trong code của anh** đã ra lệnh đúc khuôn này (`verify_poa34_traps_and_ex.cpp:36`).
3. Dòng `error: no match for 'operator<'` chốt nguyên nhân: *"Kiểu `UncomparableNode` không có phép so sánh `<`, nên không thỏa điều kiện của khuôn `ClampMetric`!"* (Lúc này anh chỉ việc truyền trường số nguyên `ClampMetric(a.power, 0, 100)` là đúng ý đồ ngay!).

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> Khi trình biên dịch báo `note: deduced conflicting types for parameter 'const T' ('int' and 'long unsigned int')` tại dòng `std::max(0, vec.size())`, vì sao lỗi này xảy ra và sửa thế nào an toàn nhất?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> - Số `0` mang kiểu `int` (có dấu), còn `vec.size()` trả về `size_type` tức `std::size_t` (`long unsigned int` — không dấu) -> hai đối số khác kiểu làm `std::max` không suy luận được `T`!
> - **Cách sửa an toàn nhất** (tránh luôn bẫy số không dấu): ép `vec.size()` sang `int` có dấu trước khi tính toán: `std::max(0, static_cast<int>(vec.size()))`.
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB: THỰC HÀNH ĐỌC TEMPLATE, `using`, `auto` & DANH MỤC HẠCH RỄ `MyceliumSectorCatalog` (16/16 PASS)

Cả 2 bài Lab dưới đây đều viết bằng **100% Standard C++20 thuần túy**, đầy đủ từng dòng không lược bỏ, biên dịch sạch tuyệt đối với `-std=c++20 -Wall -Wextra -Wpedantic -Werror` và đã chạy kiểm chứng đầu ra giống hệt nhau trên cả **3 chế độ**: **Debug (`-g`)**, **Release (`-O2 -DNDEBUG`)**, và **ASan + UBSan + LSan (`-fsanitize=address,undefined -D_GLIBCXX_ASSERTIONS`)**!

---

### 17. Lab 01 (1 File Độc Lập): Kiểm Chứng 2 Bản Đúc `<T>`, Bí Danh `using`, Bẫy `auto` Đánh Rơi `&` & Gọi *Function Template*

#### Mã nguồn hoàn chỉnh: `poa34_lab1_reading_templates_auto_and_using.cpp`

```cpp
// poa34_lab1_reading_templates_auto_and_using.cpp
// Lab 01 - Bai 034: Giai ma khuon kieu Template <T>, bi danh using,
// quy tac suy luan that su cua auto, va doc/goi Function Template don gian!
#include <algorithm>
#include <cstddef>
#include <iostream>
#include <memory>
#include <string>
#include <vector>

struct TheitiShard {
    std::string shardCode{"THEITI-00"};
    int purityPercent{50};
    int weightGrams{10};
};

// 1. Dat bi danh kieu (Type Alias) bang 'using' giup chu ky ham sang ro nhu tieng Viet:
using ShardBatch = std::vector<TheitiShard>;
using ExclusiveShardPtr = std::unique_ptr<TheitiShard>;

// 2. Mot Function Template don gian: Kep gia tri bat ky kieu T nao co phep so sanh '<'
//    Hop dong:
//    - Yeu cau tren T: T ho tro phep '<' va sao chep duoc.
//    - Precondition (dieu kien truoc khi goi): lowLimit <= highLimit.
template <typename T>
T ClampStat(const T& value, const T& lowLimit, const T& highLimit) {
    if (value < lowLimit) {
        return lowLimit;
    }
    if (highLimit < value) {
        return highLimit;
    }
    return value;
}

// 3. Function Template tra con tro quan sat an toan (khong bao gio UB khi vector rong / vuot bien!):
//    Hop dong Lifetime: Con tro tra ve chi hop le chug nao 'items' chua bi huy va chua doi dung luong!
template <typename T>
const T* TryPeekElementAt(const std::vector<T>& items, int index) {
    if (index < 0 || index >= static_cast<int>(items.size())) {
        return nullptr;
    }
    return &items[static_cast<std::size_t>(index)];
}

template <typename T>
const T* TryPeekLastElement(const std::vector<T>& items) {
    if (items.empty()) {
        return nullptr;
    }
    return &items.back();
}

int main() {
    std::cout << "=== CANH 1: Hai ban duc Template khac nhau & Bi danh kieu 'using' ===\n";
    std::vector<int> signalCodes{101, 204, 309};
    ShardBatch collectedShards{
        TheitiShard{"SHARD-Alpha", 80, 15},
        TheitiShard{"SHARD-Beta", 95, 25}};

    // Moi std::vector<T> co kieu thanh vien ::value_type chinh la T da truyen vao khuon!
    std::cout << "  sizeof(vector<int>::value_type)         = "
              << sizeof(std::vector<int>::value_type) << " bytes\n";
    std::cout << "  sizeof(ShardBatch::value_type)          = "
              << sizeof(ShardBatch::value_type) << " bytes\n";

    ExclusiveShardPtr rareCore{
        std::make_unique<TheitiShard>(TheitiShard{"CORE-Prime", 100, 50})};
    std::cout << "  ExclusiveShardPtr giu loi: " << rareCore->shardCode
              << " (purity=" << rareCore->purityPercent << "%)\n";

    std::cout << "\n=== CANH 2: Bay 'auto' danh roi tham chieu '&' vs 'auto&' ===\n";
    // API collectedShards.front() co chu ky tra ve tham chieu: TheitiShard& front();
    auto accidentalCopy{collectedShards.front()}; // BAY: auto lot bo '&' -> tao BAN SAO!
    accidentalCopy.weightGrams = 999;
    std::cout << "  [auto]  Sau khi sua accidentalCopy=999g, kho goc van la: "
              << collectedShards.front().weightGrams << "g (ban goc KHONG DOI!)\n";

    auto& directRef{collectedShards.front()}; // CHUAN: auto& giu tham chieu toi o nho goc!
    directRef.weightGrams = 30;
    std::cout << "  [auto&] Sau khi sua directRef=30g, kho goc cap nhat thanh: "
              << collectedShards.front().weightGrams << "g (sua DUNG ban goc!)\n";

    std::cout << "\n=== CANH 3: Doc & goi Function Template (Suy luan tu dong vs Chi dinh ro <T>) ===\n";
    // Compiler tu suy luan T = int vi ca 3 doi so deu la int:
    const int clampedHp{ClampStat(145, 0, 100)};
    // Chi dinh tuong minh <double> khi doi so tron giua double (1.25) va int (0):
    const double clampedRatio{ClampStat<double>(1.25, 0, 1.0)};
    std::cout << "  ClampStat(145, 0, 100)          -> T=int    -> " << clampedHp << "\n";
    std::cout << "  ClampStat<double>(1.25, 0, 1.0) -> T=double -> " << clampedRatio << "\n";

    std::cout << "\n=== CANH 4: Kiem tra Precondition & Hop dong Lifetime khi goi API ===\n";
    const ShardBatch emptyBatch{};
    // KHONG goi emptyBatch.back() truc tiep vi vi pham Precondition (!empty()) gay UB!
    const TheitiShard* safeEmptyLast{TryPeekLastElement(emptyBatch)};
    const TheitiShard* safeValidFirst{TryPeekElementAt(collectedShards, 0)};
    const TheitiShard* safeValidSecond{TryPeekElementAt(signalCodes, 1) != nullptr
                                           ? TryPeekLastElement(collectedShards)
                                           : nullptr};

    std::cout << "  TryPeekLastElement(emptyBatch)      = "
              << ((safeEmptyLast == nullptr) ? "nullptr (An toan!)" : "LOI") << "\n";
    if (safeValidFirst != nullptr && safeValidSecond != nullptr) {
        std::cout << "  Phan tu dau: " << safeValidFirst->shardCode
                  << " | Phan tu cuoi: " << safeValidSecond->shardCode << "\n";
    }
    return 0;
}
```

---

### 18. Lệnh Biên Dịch & Kết Quả Thực Thi Đã Kiểm Chứng Của Lab 01

#### Lệnh biên dịch & chạy

```bash
# Trên Linux / macOS (GCC hoặc Clang):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 \
    poa34_lab1_reading_templates_auto_and_using.cpp -o poa34_lab1
./poa34_lab1

# Trên Windows (Visual Studio 2022 Developer Command Prompt):
cl /EHsc /std:c++20 /W4 /WX poa34_lab1_reading_templates_auto_and_using.cpp
poa34_lab1.exe
```

#### Kết quả chạy thực tế (đồng nhất 100% trên Debug, Release & ASan+LSan)

```text
=== CANH 1: Hai ban duc Template khac nhau & Bi danh kieu 'using' ===
  sizeof(vector<int>::value_type)         = 4 bytes
  sizeof(ShardBatch::value_type)          = 40 bytes
  ExclusiveShardPtr giu loi: CORE-Prime (purity=100%)

=== CANH 2: Bay 'auto' danh roi tham chieu '&' vs 'auto&' ===
  [auto]  Sau khi sua accidentalCopy=999g, kho goc van la: 15g (ban goc KHONG DOI!)
  [auto&] Sau khi sua directRef=30g, kho goc cap nhat thanh: 30g (sua DUNG ban goc!)

=== CANH 3: Doc & goi Function Template (Suy luan tu dong vs Chi dinh ro <T>) ===
  ClampStat(145, 0, 100)          -> T=int    -> 100
  ClampStat<double>(1.25, 0, 1.0) -> T=double -> 1

=== CANH 4: Kiem tra Precondition & Hop dong Lifetime khi goi API ===
  TryPeekLastElement(emptyBatch)      = nullptr (An toan!)
  Phan tu dau: SHARD-Alpha | Phan tu cuoi: SHARD-Beta
```

---

### 19. Lab 02 (Project 5 File Chuẩn Công Nghiệp): Danh Mục Khu Vực Hạch Rễ `MyceliumSectorCatalog` Với Bí Danh `using` & Header-Only Function Templates

Trong Lab 02, ta tổ chức một module `5` file chuẩn công nghiệp:
- Tái sử dụng nguyên vẹn `bio_health.h` / `bio_health.cpp` (kiểm chứng tính tái sử dụng xuyên suốt từ Bài 026 -> 034).
- Trong `sector_catalog.h`, ta định nghĩa **3 bí danh `using` rõ nghĩa** (`SupplyEntryList`, `DuplioHealthOwner`, `GarrisonHealthRoster`), đặt **4 Function Template tiện ích an toàn** (`ClampMetric<T>`, `TryBorrowAt<T>`, `TryBorrowFront<T>`, `TryBorrowBack<T>`) ngay trong Header, và thiết kế lớp `MyceliumSectorCatalog` quản lý cả danh sách vật tư lẫn đội hình đồn trú `std::vector<std::unique_ptr<BioHealth>>` theo đúng **Rule of Zero**!

```mermaid
classDiagram
    class TheitiSupplyEntry {
        +string entryCode
        +int purityPercent
        +int massGrams
    }
    class MyceliumSectorCatalog {
        -string sectorId_
        -int maxSupplyCapacityGrams_
        -int currentSupplyGrams_
        -SupplyEntryList supplies_
        -GarrisonHealthRoster garrison_
        +RegisterSupply(code, rawPurity, grams) bool
        +EnlistGarrisonUnit(DuplioHealthOwner) bool
        +Supplies() const SupplyEntryList&
        +PeekSupplyAt(index) const TheitiSupplyEntry*
        +PeekLatestSupply() const TheitiSupplyEntry*
        +ObserveGarrisonUnitAt(index) const BioHealth*
    }
    MyceliumSectorCatalog *-- TheitiSupplyEntry : "supplies_ (SupplyEntryList)"
    MyceliumSectorCatalog *-- BioHealth : "garrison_ (GarrisonHealthRoster)"
```

#### File 1/5: `bio_health.h`

```cpp
#pragma once

#include <string>

struct DamageReport {
    bool accepted{false};
    int shieldAbsorbed{0};
    int hpLost{0};
    bool becameFatal{false};
};

// Tai su dung NGUYEN VEN tu Bai 026: 0 dong biet ve kho hang hay chuyen di!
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

#### File 2/5: `bio_health.cpp`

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

#### File 3/5: `sector_catalog.h`

```cpp
#pragma once

#include <cstddef>
#include <memory>
#include <string>
#include <vector>

#include "bio_health.h"

struct TheitiSupplyEntry {
    std::string entryCode{"SUP-00"};
    int purityPercent{50};
    int massGrams{10};
};

// ============================================================================
// PHAN 1: BI DANH KIEU NGON NGU NGHIEP VU ('using' Type Aliases)
// Giup doc chu ky API dai ngoang cua thu vien STL trong 2 giay!
// ============================================================================
using SupplyEntryList = std::vector<TheitiSupplyEntry>;
using DuplioHealthOwner = std::unique_ptr<BioHealth>;
using GarrisonHealthRoster = std::vector<DuplioHealthOwner>;

// ============================================================================
// PHAN 2: CAC FUNCTION TEMPLATE TIEN ICH (Bat buoc dinh nghia ngay trong .h!)
// ============================================================================

// 1. Kep gia tri bat ky kieu T nao ho tro phep '<' vao doan [minVal, maxVal].
//    Neu nguoi goi truyen nham minVal > maxVal, ham tu dong dao lai cho an toan!
template <typename T>
T ClampMetric(const T& value, const T& minVal, const T& maxVal) {
    const T& actualLow{(maxVal < minVal) ? maxVal : minVal};
    const T& actualHigh{(maxVal < minVal) ? minVal : maxVal};
    if (value < actualLow) {
        return actualLow;
    }
    if (actualHigh < value) {
        return actualHigh;
    }
    return value;
}

// 2. Muon con tro chi-doc toi phan tu tai 'index' cua bat ky std::vector<T> nao.
//    - Precondition duoc bao ve: index am hoac >= size() tra nullptr an toan.
//    - Lifetime contract: Con tro tra ve HET HIEU LUC ngay khi 'list' bi huy,
//      clear, erase hoac push_back gay cap phat lai Heap!
template <typename T>
const T* TryBorrowAt(const std::vector<T>& list, int index) {
    if (index < 0 || index >= static_cast<int>(list.size())) {
        return nullptr;
    }
    return &list[static_cast<std::size_t>(index)];
}

// 3. Muon con tro chi-doc toi phan tu dau tien / cuoi cung ma KHONG vi pham
//    Precondition !list.empty() cua std::vector<T>::front() va back()!
template <typename T>
const T* TryBorrowFront(const std::vector<T>& list) {
    return list.empty() ? nullptr : &list.front();
}

template <typename T>
const T* TryBorrowBack(const std::vector<T>& list) {
    return list.empty() ? nullptr : &list.back();
}

// ============================================================================
// PHAN 3: DANH MUC KHU VUC HACH RE (MyceliumSectorCatalog - Rule of Zero!)
// Ket hop cac kieu vector<T>, vector<unique_ptr<T>>, using va Function Template
// ============================================================================
class MyceliumSectorCatalog {
public:
    MyceliumSectorCatalog(const std::string& sectorId, int maxSupplyCapacityGrams);

    // Nap mau vat Theiti (tu dong clamp purityPercent ve [0, 100] bang ClampMetric<int>)
    bool RegisterSupply(const std::string& entryCode, int rawPurityPercent, int massGrams);

    // Tiep nhan quyen so huu doc quyen 1 ho so BioHealth cua Duplio don tru
    bool EnlistGarrisonUnit(DuplioHealthOwner unitHealth);

    // Tra ve tham chieu hang toi toan bo danh sach vat tu (0 copy!)
    // Lifetime contract: Tham chieu song gan voi doi tuong MyceliumSectorCatalog nay.
    const SupplyEntryList& Supplies() const;

    // Muon con tro quan sat vat tu (dung Function Template TryBorrowAt / TryBorrowBack)
    const TheitiSupplyEntry* PeekSupplyAt(int index) const;
    const TheitiSupplyEntry* PeekLatestSupply() const;

    // Muon con tro quan sat BioHealth cua don vi don tru (KHONG chuyen ownership!)
    const BioHealth* ObserveGarrisonUnitAt(int index) const;

    int SupplyCount() const;
    int TotalSupplyGrams() const;
    int RemainingCapacityGrams() const;
    int GarrisonCount() const;
    int AliveGarrisonCount() const;
    const std::string& SectorId() const;

private:
    std::string sectorId_{"SECTOR-00"};
    int maxSupplyCapacityGrams_{100};
    int currentSupplyGrams_{0};
    SupplyEntryList supplies_{};
    GarrisonHealthRoster garrison_{};
};
```

#### File 4/5: `sector_catalog.cpp`

```cpp
#include "sector_catalog.h"

#include <utility>

MyceliumSectorCatalog::MyceliumSectorCatalog(
    const std::string& sectorId,
    int maxSupplyCapacityGrams)
    : sectorId_{sectorId.empty() ? std::string{"SECTOR-00"} : sectorId},
      maxSupplyCapacityGrams_{ClampMetric(maxSupplyCapacityGrams, 10, 100000)} {
}

bool MyceliumSectorCatalog::RegisterSupply(
    const std::string& entryCode,
    int rawPurityPercent,
    int massGrams) {
    if (entryCode.empty() || massGrams <= 0) {
        return false;
    }
    if (currentSupplyGrams_ + massGrams > maxSupplyCapacityGrams_) {
        return false;
    }

    const int cleanPurity{ClampMetric(rawPurityPercent, 0, 100)};
    supplies_.push_back(TheitiSupplyEntry{entryCode, cleanPurity, massGrams});
    currentSupplyGrams_ += massGrams;
    return true;
}

bool MyceliumSectorCatalog::EnlistGarrisonUnit(DuplioHealthOwner unitHealth) {
    if (unitHealth == nullptr || !unitHealth->IsAlive()) {
        return false;
    }
    garrison_.push_back(std::move(unitHealth));
    return true;
}

const SupplyEntryList& MyceliumSectorCatalog::Supplies() const {
    return supplies_;
}

const TheitiSupplyEntry* MyceliumSectorCatalog::PeekSupplyAt(int index) const {
    return TryBorrowAt(supplies_, index);
}

const TheitiSupplyEntry* MyceliumSectorCatalog::PeekLatestSupply() const {
    return TryBorrowBack(supplies_);
}

const BioHealth* MyceliumSectorCatalog::ObserveGarrisonUnitAt(int index) const {
    // Chu y doc kieu long nhau: garrison_ la std::vector<std::unique_ptr<BioHealth>>
    // -> TryBorrowAt(garrison_, index) tra ve 'const std::unique_ptr<BioHealth>*'
    const DuplioHealthOwner* slotPtr{TryBorrowAt(garrison_, index)};
    if (slotPtr == nullptr) {
        return nullptr;
    }
    return slotPtr->get();
}

int MyceliumSectorCatalog::SupplyCount() const {
    return static_cast<int>(supplies_.size());
}

int MyceliumSectorCatalog::TotalSupplyGrams() const {
    return currentSupplyGrams_;
}

int MyceliumSectorCatalog::RemainingCapacityGrams() const {
    return maxSupplyCapacityGrams_ - currentSupplyGrams_;
}

int MyceliumSectorCatalog::GarrisonCount() const {
    return static_cast<int>(garrison_.size());
}

int MyceliumSectorCatalog::AliveGarrisonCount() const {
    int alive{0};
    // Can than voi auto: garrison_ chua std::unique_ptr<BioHealth> (Move-Only!),
    // neu viet 'for (auto unit : garrison_)' se LOI BIEN DICH vi auto doi COPY unique_ptr!
    // Bat buoc phai muon tham chieu hang 'const auto&':
    for (const auto& unitPtr : garrison_) {
        if (unitPtr != nullptr && unitPtr->IsAlive()) {
            ++alive;
        }
    }
    return alive;
}

const std::string& MyceliumSectorCatalog::SectorId() const {
    return sectorId_;
}
```

#### File 5/5: `template_reading_test_suite.cpp`

```cpp
#include "bio_health.h"
#include "sector_catalog.h"

#include <iostream>
#include <memory>
#include <string>
#include <type_traits>
#include <utility>
#include <vector>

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
    std::cout << "=== POA34 LAB 02: BO KIEM THU 16 CA DOC TEMPLATE, AUTO, USING & HOP DONG API ===\n";
    TestSummary summary{};

    // CA-01: Bi danh 'using' KHONG tao kieu moi ma trung khop 100% voi kieu goc cua STL
    {
        constexpr bool sameSupplyType{
            std::is_same_v<SupplyEntryList, std::vector<TheitiSupplyEntry>>};
        constexpr bool sameElementValueType{
            std::is_same_v<SupplyEntryList::value_type, TheitiSupplyEntry>};
        constexpr bool sameOwnerType{
            std::is_same_v<DuplioHealthOwner, std::unique_ptr<BioHealth>>};
        VerifyCase(
            summary,
            "CA-01",
            "Bi danh 'using' trung khop 100% kieu STL goc va ::value_type chinh la TheitiSupplyEntry",
            sameSupplyType && sameElementValueType && sameOwnerType);
    }

    // CA-02: ClampMetric<T> tu suy luan T=int va T=double chinh xac
    {
        const int lowClamped{ClampMetric(-15, 0, 100)};
        const int highClamped{ClampMetric(180, 0, 100)};
        const double ratioClamped{ClampMetric(0.75, 0.0, 1.0)};
        VerifyCase(
            summary,
            "CA-02",
            "ClampMetric<T> suy luan dung T=int (-15->0, 180->100) va T=double (0.75->0.75)",
            lowClamped == 0 && highClamped == 100 && ratioClamped == 0.75);
    }

    // CA-03: ClampMetric<T> voi chi dinh kieu tuong minh <double> khi doi so pha tron int & double
    {
        const double mixedClamped{ClampMetric<double>(2.5, 0, 1.5)};
        const int invertedBounds{ClampMetric(50, 100, 0)}; // minVal > maxVal van an toan!
        VerifyCase(
            summary,
            "CA-03",
            "ClampMetric<double>(2.5, 0, 1.5) -> 1.5 va tu bao ve khi truyen nguoc minVal > maxVal",
            mixedClamped == 1.5 && invertedBounds == 50);
    }

    // CA-04: TryBorrowFront / TryBorrowBack / TryBorrowAt tren vector RONG tra nullptr an toan (0 UB!)
    {
        const std::vector<int> emptySignals{};
        VerifyCase(
            summary,
            "CA-04",
            "TryBorrowFront/Back/At tren vector<int> rong tra nullptr thay vi gay UB nhu front()/back()",
            TryBorrowFront(emptySignals) == nullptr
                && TryBorrowBack(emptySignals) == nullptr
                && TryBorrowAt(emptySignals, 0) == nullptr
                && TryBorrowAt(emptySignals, -1) == nullptr);
    }

    // CA-05: Cung 1 khuon TryBorrowAt<T> dung duoc cho ca vector<int>, vector<string> va SupplyEntryList
    {
        const std::vector<int> codes{11, 22, 33};
        const std::vector<std::string> tags{"NODE-A", "NODE-B"};
        const int* c1{TryBorrowAt(codes, 2)};
        const std::string* t0{TryBorrowAt(tags, 0)};
        VerifyCase(
            summary,
            "CA-05",
            "Cung 1 Function Template TryBorrowAt<T> hoat dong tren ca vector<int> va vector<string>",
            c1 != nullptr && *c1 == 33
                && t0 != nullptr && *t0 == "NODE-A"
                && TryBorrowAt(tags, 2) == nullptr);
    }

    // CA-06: MyceliumSectorCatalog sanitize suc chua va ma sector khi khoi tao sai mien
    {
        MyceliumSectorCatalog sector{"", -50}; // Suc chua toi thieu duoc ClampMetric ve 10g
        VerifyCase(
            summary,
            "CA-06",
            "MyceliumSectorCatalog sanitize ma rong -> SECTOR-00 va suc chua -50g -> 10g",
            sector.SectorId() == "SECTOR-00" && sector.RemainingCapacityGrams() == 10);
    }

    // CA-07: RegisterSupply clamp do tinh khiet purityPercent ve [0, 100] va chan mau rong/am
    {
        MyceliumSectorCatalog sector{"SECTOR-North", 100};
        const bool bad1{sector.RegisterSupply("", 80, 10)};
        const bool bad2{sector.RegisterSupply("SUP-X", 80, 0)};
        const bool ok1{sector.RegisterSupply("SUP-Low", -20, 15)};
        const bool ok2{sector.RegisterSupply("SUP-High", 150, 25)};
        VerifyCase(
            summary,
            "CA-07",
            "RegisterSupply chan du lieu rac va kep purity ve 0% / 100% chinh xac",
            !bad1 && !bad2 && ok1 && ok2
                && sector.PeekSupplyAt(0)->purityPercent == 0
                && sector.PeekSupplyAt(1)->purityPercent == 100
                && sector.TotalSupplyGrams() == 40);
    }

    // CA-08: RegisterSupply tu choi lo hang vuot qua suc chua toi da cua Sector
    {
        MyceliumSectorCatalog sector{"SECTOR-Tight", 30};
        const bool ok1{sector.RegisterSupply("SUP-01", 90, 20)};
        const bool over{sector.RegisterSupply("SUP-02", 90, 15)}; // 20 + 15 > 30!
        VerifyCase(
            summary,
            "CA-08",
            "RegisterSupply tu choi mau vat vuot tran suc chua (giu nguyen 20g, du 10g)",
            ok1 && !over
                && sector.SupplyCount() == 1
                && sector.TotalSupplyGrams() == 20
                && sector.RemainingCapacityGrams() == 10);
    }

    // CA-09: PeekLatestSupply tren kho rong vs sau khi nap nhieu mau vat
    {
        MyceliumSectorCatalog sector{"SECTOR-Peek", 100};
        const bool emptyNull{sector.PeekLatestSupply() == nullptr};
        sector.RegisterSupply("SUP-A", 60, 10);
        sector.RegisterSupply("SUP-B", 85, 20);
        const TheitiSupplyEntry* latest{sector.PeekLatestSupply()};
        VerifyCase(
            summary,
            "CA-09",
            "PeekLatestSupply tra nullptr khi kho rong va tro dung toi SUP-B sau khi nap",
            emptyNull && latest != nullptr && latest->entryCode == "SUP-B");
    }

    // CA-10: Chung minh khac biet dia chi giua 'const auto&' (0 copy) va 'auto' (tao ban sao) tren Supplies()
    {
        MyceliumSectorCatalog sector{"SECTOR-RefCheck", 100};
        sector.RegisterSupply("SUP-Ref", 75, 15);

        // Chu ky: const SupplyEntryList& Supplies() const;
        const auto& borrowedList{sector.Supplies()}; // Giu nguyen tham chieu hang (0 copy!)
        auto clonedList{sector.Supplies()};          // auto lot bo 'const' & '&' -> COPY ca vector!

        VerifyCase(
            summary,
            "CA-10",
            "'const auto&' tro dung dia chi vector goc trong Catalog, con 'auto' tao ban sao doc lap",
            &borrowedList == &sector.Supplies()
                && &clonedList != &sector.Supplies()
                && borrowedList.data() == sector.Supplies().data()
                && clonedList.data() != sector.Supplies().data());
    }

    // CA-11: EnlistGarrisonUnit tiep nhan DuplioHealthOwner (unique_ptr<BioHealth>) bang Move
    {
        MyceliumSectorCatalog sector{"SECTOR-Garrison", 100};
        auto unitA{std::make_unique<BioHealth>("DUP-Guard-01", 120, 30)};
        const BioHealth* rawUnitAddr{unitA.get()};

        const bool ok{sector.EnlistGarrisonUnit(std::move(unitA))};
        VerifyCase(
            summary,
            "CA-11",
            "EnlistGarrisonUnit chuyen ownership unique_ptr vao vector<unique_ptr<BioHealth>> (unitA == nullptr)",
            ok && unitA == nullptr
                && sector.GarrisonCount() == 1
                && sector.ObserveGarrisonUnitAt(0) == rawUnitAddr);
    }

    // CA-12: EnlistGarrisonUnit tu choi nullptr va tu choi don vi da tu tran (0 HP)
    {
        MyceliumSectorCatalog sector{"SECTOR-Filter", 100};
        auto fallen{std::make_unique<BioHealth>("DUP-Fallen", 40, 0)};
        fallen->ApplyDamage(40);

        const bool okNull{sector.EnlistGarrisonUnit(nullptr)};
        const bool okDead{sector.EnlistGarrisonUnit(std::move(fallen))};
        VerifyCase(
            summary,
            "CA-12",
            "EnlistGarrisonUnit chan nullptr va don vi 0 HP, GarrisonCount giu nguyen 0",
            !okNull && !okDead && sector.GarrisonCount() == 0);
    }

    // CA-13: ObserveGarrisonUnitAt kiem bien am / vuot kich thuoc an toan va AliveGarrisonCount chinh xac
    {
        MyceliumSectorCatalog sector{"SECTOR-Roster", 100};
        sector.EnlistGarrisonUnit(std::make_unique<BioHealth>("DUP-01", 90, 10));
        sector.EnlistGarrisonUnit(std::make_unique<BioHealth>("DUP-02", 110, 20));
        VerifyCase(
            summary,
            "CA-13",
            "ObserveGarrisonUnitAt(-1) va (2) tra nullptr; AliveGarrisonCount dem dung 2 don vi",
            sector.ObserveGarrisonUnitAt(-1) == nullptr
                && sector.ObserveGarrisonUnitAt(2) == nullptr
                && sector.ObserveGarrisonUnitAt(1)->OwnerTag() == "DUP-02"
                && sector.AliveGarrisonCount() == 2);
    }

    // CA-14: Rule of Zero tren MyceliumSectorCatalog: std::move di tan ca vector vat tu lan vector<unique_ptr>!
    {
        MyceliumSectorCatalog oldHub{"SECTOR-Old", 200};
        oldHub.RegisterSupply("SUP-Core", 95, 50);
        oldHub.EnlistGarrisonUnit(std::make_unique<BioHealth>("DUP-Veteran", 150, 40));

        const TheitiSupplyEntry* oldSupplyHeap{oldHub.Supplies().data()};
        const BioHealth* oldUnitHeap{oldHub.ObserveGarrisonUnitAt(0)};

        MyceliumSectorCatalog newHub{std::move(oldHub)};
        VerifyCase(
            summary,
            "CA-14",
            "std::move(MyceliumSectorCatalog) sang ten O(1) ca SupplyEntryList lan GarrisonHealthRoster",
            newHub.Supplies().data() == oldSupplyHeap
                && newHub.ObserveGarrisonUnitAt(0) == oldUnitHeap
                && newHub.TotalSupplyGrams() == 50
                && newHub.AliveGarrisonCount() == 1);
    }

    // CA-15: Duyet SupplyEntryList bang 'const auto&' tinh tong tinh khiet ma 0 byte sao chep chuoi
    {
        MyceliumSectorCatalog sector{"SECTOR-Loop", 200};
        sector.RegisterSupply("SUP-Long-Identifier-String-Alpha-001", 80, 20);
        sector.RegisterSupply("SUP-Long-Identifier-String-Beta-002", 90, 30);

        int weightedPuritySum{0};
        for (const auto& entry : sector.Supplies()) {
            weightedPuritySum += entry.purityPercent * entry.massGrams;
        }
        VerifyCase(
            summary,
            "CA-15",
            "Duyet sector.Supplies() bang 'const auto&' tinh dung tong (80*20 + 90*30 = 4300)",
            weightedPuritySum == 4300);
    }

    // CA-16: Hop dong Lifetime cua con tro muon tu vector: lay lai con tro sau khi RegisterSupply them phan tu!
    {
        MyceliumSectorCatalog sector{"SECTOR-Lifetime", 500};
        sector.RegisterSupply("SUP-First", 70, 10);
        // KHONG giu con tro cu qua cac lenh RegisterSupply tiep theo (vi push_back co the doi mang Heap!)
        for (int i{0}; i < 16; ++i) {
            sector.RegisterSupply("SUP-Extra", 85, 10);
        }
        // Lay lai con tro MOI sau khi nap xong -> an toan 100% duoi ASan!
        const TheitiSupplyEntry* freshFirst{sector.PeekSupplyAt(0)};
        const TheitiSupplyEntry* freshLast{sector.PeekLatestSupply()};
        VerifyCase(
            summary,
            "CA-16",
            "Lay lai con tro quan sat sau chuoi 16 lan RegisterSupply an toan 100% duoi ASan (17 mau)",
            sector.SupplyCount() == 17
                && freshFirst != nullptr && freshFirst->entryCode == "SUP-First"
                && freshLast != nullptr && freshLast->entryCode == "SUP-Extra");
    }

    std::cout << "----------------------------------------------------------------------\n";
    std::cout << "KET QUA: " << summary.passed << "/"
              << (summary.passed + summary.failed) << " PASS\n";
    return (summary.failed == 0) ? 0 : 1;
}
```

---

### 20. Lệnh Biên Dịch & Kết Quả Thực Thi 16/16 PASS Của Lab 02

#### Lệnh biên dịch & chạy 3 chế độ

```bash
# 1. Chế độ Release chuẩn C++20 nghiêm ngặt:
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 -DNDEBUG \
    bio_health.cpp sector_catalog.cpp template_reading_test_suite.cpp -o poa34_lab2_rel
./poa34_lab2_rel

# 2. Chế độ AddressSanitizer + UBSan + LeakSanitizer + Kiểm tra Precondition STL:
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -O1 \
    -fsanitize=address,undefined -fno-omit-frame-pointer -D_GLIBCXX_ASSERTIONS \
    bio_health.cpp sector_catalog.cpp template_reading_test_suite.cpp -o poa34_lab2_san
ASAN_OPTIONS=detect_leaks=1 ./poa34_lab2_san

# 3. Trên Windows (Visual Studio 2022 Developer Command Prompt):
cl /EHsc /std:c++20 /W4 /WX bio_health.cpp sector_catalog.cpp template_reading_test_suite.cpp /Fe:poa34_lab2.exe
poa34_lab2.exe
```

#### Kết quả chạy thực tế (đồng nhất 100% trên Debug, Release & ASan+LSan)

```text
=== POA34 LAB 02: BO KIEM THU 16 CA DOC TEMPLATE, AUTO, USING & HOP DONG API ===
  [PASS] CA-01: Bi danh 'using' trung khop 100% kieu STL goc va ::value_type chinh la TheitiSupplyEntry
  [PASS] CA-02: ClampMetric<T> suy luan dung T=int (-15->0, 180->100) va T=double (0.75->0.75)
  [PASS] CA-03: ClampMetric<double>(2.5, 0, 1.5) -> 1.5 va tu bao ve khi truyen nguoc minVal > maxVal
  [PASS] CA-04: TryBorrowFront/Back/At tren vector<int> rong tra nullptr thay vi gay UB nhu front()/back()
  [PASS] CA-05: Cung 1 Function Template TryBorrowAt<T> hoat dong tren ca vector<int> va vector<string>
  [PASS] CA-06: MyceliumSectorCatalog sanitize ma rong -> SECTOR-00 va suc chua -50g -> 10g
  [PASS] CA-07: RegisterSupply chan du lieu rac va kep purity ve 0% / 100% chinh xac
  [PASS] CA-08: RegisterSupply tu choi mau vat vuot tran suc chua (giu nguyen 20g, du 10g)
  [PASS] CA-09: PeekLatestSupply tra nullptr khi kho rong va tro dung toi SUP-B sau khi nap
  [PASS] CA-10: 'const auto&' tro dung dia chi vector goc trong Catalog, con 'auto' tao ban sao doc lap
  [PASS] CA-11: EnlistGarrisonUnit chuyen ownership unique_ptr vao vector<unique_ptr<BioHealth>> (unitA == nullptr)
  [PASS] CA-12: EnlistGarrisonUnit chan nullptr va don vi 0 HP, GarrisonCount giu nguyen 0
  [PASS] CA-13: ObserveGarrisonUnitAt(-1) va (2) tra nullptr; AliveGarrisonCount dem dung 2 don vi
  [PASS] CA-14: std::move(MyceliumSectorCatalog) sang ten O(1) ca SupplyEntryList lan GarrisonHealthRoster
  [PASS] CA-15: Duyet sector.Supplies() bang 'const auto&' tinh dung tong (80*20 + 90*30 = 4300)
  [PASS] CA-16: Lay lai con tro quan sat sau chuoi 16 lan RegisterSupply an toan 100% duoi ASan (17 mau)
----------------------------------------------------------------------
KET QUA: 16/16 PASS
```

---

# CHẶNG 6 — PHẦN VI & VII. QUY TRÌNH LÀM VIỆC VỚI AI, 8 BÀI TẬP THỰC CHIẾN & CHECKLIST NGHIỆM THU BÀI 034

### 21. Quy Trình Phối Hợp Cùng AI Ở Bài 034: Nhờ AI Giải Nghĩa Kiểu Dài & Kiểm Tra Hợp Đồng API

Đúng với mục tiêu thực hành cùng AI của Bài 034 (*"AI giải nghĩa một kiểu dài hoặc chữ ký API đang dùng; anh xác định kiểu phần tử, đầu vào, trả về và yêu cầu lifetime"*), mỗi khi anh gặp một chữ ký API lạ trong thư viện STL (hoặc sau này là một hàm Template của Unreal Engine 5), anh đừng đoán mò mà hãy quăng chữ ký đó cho AI theo đúng khung 5 mục dưới đây:

```text
Anh đang đọc chữ ký API / kiểu dữ liệu này trong bối cảnh Bài 034 POA96 (chưa dùng metaprogramming):
[Dán chữ ký hàm hoặc kiểu dài vào đây]

Hãy bóc tách ngắn gọn, chính xác theo đúng 5 mục:
1. Kiểu phần tử gốc (T / value_type) là gì và cấu trúc sở hữu từ ngoài vào trong ra sao?
2. Đầu vào (Parameters) mượn chỉ-đọc, mượn để sửa, hay nhận chuyển quyền sở hữu?
3. Giá trị trả về là bản sao độc lập, con trỏ có thể nullptr, hay tham chiếu bám vào dữ liệu gốc?
4. Preconditions (điều kiện bắt buộc người gọi phải kiểm tra TRƯỚC khi gọi để không dính UB)?
5. Lifetime contract (nếu kết quả là tham chiếu / con trỏ / iterator thì sự kiện nào làm nó hết hiệu lực)?
Cuối cùng, cho 1 ví dụ gọi an toàn 5 dòng và gợi ý 1 bí danh `using` nếu kiểu quá dài.
```

**Bước tự kiểm của anh sau khi đọc câu trả lời của AI:**
- Tự che câu trả lời lại và chỉ bằng tay vào chữ ký xem mình đã tự đọc ra được `5` ý đó chưa.
- Kiểm tra xem trong ví dụ gọi hàm của AI có dùng `auto` trần trụi làm rơi mất `&` hay có gọi hàm mà quên kiểm tra Precondition (như `!empty()` hoặc `!= nullptr`) không!

---

### 22. Tám Bài Tập Tự Luyện Thực Chiến (`Bài A – Bài H`)

---

#### Bài A (Truy vết `auto` vs `auto&` trên API của `std::vector`)
Cho đoạn code đã kiểm chứng thực tế sau:

```cpp
std::vector<int> energy{10, 20, 30};
auto x{energy.front()};
x += 5;
auto& y{energy.back()};
y += 5;
std::cout << "front=" << energy.front() << " back=" << energy.back()
          << " x=" << x << "\n";
```

Hãy xác định kiểu dữ liệu thật của `x`, kiểu dữ liệu thật của `y`, và dòng chữ chính xác được in ra màn hình!

<details>
<summary>👉 Bấm để xem lời giải kiểm chứng Bài A</summary>

- `energy.front()` trả về `int&`, nhưng vì khai báo bằng **`auto x`**, dấu `&` bị lột bỏ -> `x` mang kiểu **`int` (bản sao độc lập trên Stack)**. Lệnh `x += 5` chỉ tăng biến nháp `x` từ `10` lên `15`, còn `energy[0]` vẫn đứng yên ở `10`!
- `energy.back()` trả về `int&`, và khai báo bằng **`auto& y`** giữ nguyên tham chiếu -> `y` mang kiểu **`int&` bám trực tiếp vào ô nhớ `energy[2]` trên Heap**. Lệnh `y += 5` tăng thẳng `energy[2]` từ `30` lên `35`!
- Kết quả kiểm chứng in ra: **`front=10 back=35 x=15`**.
</details>

---

#### Bài B (Bóc củ hành 2 chữ ký API dài & Đặt bí danh `using`)
Hãy áp dụng kỹ thuật bóc củ hành từ ngoài vào trong để giải nghĩa tiếng Việt từng lớp và chỉ ra sự khác biệt sống còn giữa hai chữ ký sau:
1. `const std::vector<std::unique_ptr<BioHealth>>& PeekSquad() const;`
2. `std::unique_ptr<std::vector<BioHealth>> ExtractSquadCopy() const;`

Sau đó, đặt bí danh `using` gọn đẹp cho kiểu trả về của cả hai hàm!

<details>
<summary>👉 Bấm để xem lời giải Bài B</summary>

1. **Chữ ký 1 (`const std::vector<std::unique_ptr<BioHealth>>&`):**
   - Bóc từ ngoài vào trong: Tham chiếu hằng chỉ-đọc (`0` copy) -> mượn nhìn vào một danh sách mảng động -> mỗi phần tử trong danh sách là một sổ đỏ sở hữu độc quyền `unique_ptr` -> quản lý 1 `BioHealth` trên Heap.
   - **Lifetime & Quyền sở hữu:** Quyền sở hữu vẫn thuộc về đối tượng chủ; tham chiếu trả về chết ngay khi đối tượng chủ bị hủy.
2. **Chữ ký 2 (`std::unique_ptr<std::vector<BioHealth>>`):**
   - Bóc từ ngoài vào trong: Trả về theo giá trị **1 chiếc sổ đỏ độc quyền mới** -> chiếc sổ đỏ này sở hữu nguyên 1 đối tượng `std::vector` trên Heap -> bên trong vector đó chứa trực tiếp các bản trị `BioHealth` nằm liền kề nhau!
   - **Lifetime & Quyền sở hữu:** Người gọi nhận trọn quyền sở hữu chiếc sổ đỏ mới, sống độc lập hoàn toàn với đối tượng đã tạo ra nó!
3. **Đặt bí danh `using` sáng rõ:**
   ```cpp
   using OwnedHealthPtr   = std::unique_ptr<BioHealth>;
   using SquadOwnerRoster = std::vector<OwnedHealthPtr>;
   using HeapHealthTable  = std::unique_ptr<std::vector<BioHealth>>;

   const SquadOwnerRoster& PeekSquad() const;
   HeapHealthTable ExtractSquadCopy() const;
   ```
</details>

---

#### Bài C (Bẫy tràn ngược số không dấu `size_type` khi lạm dụng `auto`)
Một lập trình viên muốn duyệt tất cả các cặp phần tử kề nhau trong danh sách `nodes` nên viết vòng lặp sau:

```cpp
void LinkAdjacentNodes(const std::vector<int>& nodes) {
    for (auto i{nodes.size() * 0}; i < nodes.size() - 1; ++i) {
        std::cout << nodes[i] << " -> " << nodes[i + 1] << "\n";
    }
}
```

Chuyện kinh hoàng gì xảy ra khi người gọi truyền vào một danh sách **rỗng** `const std::vector<int> emptyVec{};`? Hãy giải thích từ kiểu `size_type` và viết lại vòng lặp an toàn tuyệt đối!

<details>
<summary>👉 Bấm để xem lời giải kiểm chứng Bài C</summary>

- **Giải phẫu vụ nổ bộ nhớ:**
  - `nodes.size()` có kiểu trả về là `std::vector<int>::size_type`, tức **`std::size_t` (số nguyên KHÔNG DẤU 64-bit)**.
  - Khi `nodes` rỗng (`nodes.size() == 0`), phép tính không dấu `0 - 1` **KHÔNG BAO GIỜ ra `-1`**! Nó bị tràn ngược (*unsigned underflow*) thành số dương khổng lồ lớn nhất 64-bit: `18.446.744.073.709.551.615`!
  - Kết quả kiểm chứng thực tế: biểu thức `(emptyVec.size() - 1) > 0` trả về **`1` (Đúng!)**, làm vòng lặp lao vào đọc `nodes[0]`, `nodes[1]`... trên mảng rỗng gây **Out-of-Bounds Crash / Undefined Behavior** ngay vòng đầu tiên!
- **Cách viết lại an toàn tuyệt đối (ép sang `int` có dấu hoặc kiểm tra số lượng trước):**
  ```cpp
  void LinkAdjacentNodes(const std::vector<int>& nodes) {
      const int count{static_cast<int>(nodes.size())};
      for (int i{0}; i + 1 < count; ++i) {
          std::cout << nodes[static_cast<std::size_t>(i)] << " -> "
                    << nodes[static_cast<std::size_t>(i + 1)] << "\n";
      }
  }
  ```
  *(Viết `i + 1 < count` trên số nguyên có dấu `int` vừa rõ nghĩa "cần ít nhất 2 phần tử", vừa miễn nhiễm 100% với tràn ngược số không dấu!)*
</details>

---

#### Bài D (Tra cứu Hợp đồng 5 Câu Hỏi Vàng trên API `std::string_view` hoặc `std::string::c_str()`)
Trong tài liệu của lớp `std::string`, phương thức lấy con trỏ chuỗi kiểu C để truyền vào các hàm hệ thống có chữ ký:

```cpp
const char* c_str() const noexcept;
```

Tài liệu ghi chú:
- *Returns a pointer to a null-terminated character array with data equivalent to those stored in the string.*
- *The pointer obtained from `c_str()` may be invalidated by: passing a non-const reference to the string to any standard library function, or calling non-const member functions on the string (e.g., `operator+=`, `append`, `clear`), or when the string object is destroyed.*

Dựa vào hợp đồng tài liệu trên, hãy chỉ ra dòng gây lỗi **Dangling Pointer** trong đoạn code sau và sửa lại cho đúng:

```cpp
const char* BuildBannerPtr(const std::string& sectorName) {
    std::string banner{"[SAFE-ZONE] " + sectorName};
    return banner.c_str();
}
```

<details>
<summary>👉 Bấm để xem lời giải Bài D</summary>

- **Phân tích theo Câu hỏi số 5 (*Lifetime Contract*):** Con trỏ `const char*` do `banner.c_str()` trả về chỉ trỏ vào bộ đệm chữ nội bộ thuộc quyền sở hữu của biến cục bộ `banner`.
- Ngay khi hàm `BuildBannerPtr` chạy qua dấu `}`, biến cục bộ `banner` bị hủy (**Destructor chạy giải phóng bộ đệm chữ!**), biến con trỏ trả về thành **Dangling Pointer** chỉ vào vùng nhớ đã chết!
- **Cách sửa chuẩn C++20:** Trả về nguyên đối tượng tự quản **`std::string` theo giá trị** (nhờ NRVO / Move tốn `0` copy!), để người gọi giữ đối tượng sống rồi mới lấy `.c_str()` khi cần:
  ```cpp
  std::string BuildBanner(const std::string& sectorName) {
      std::string banner{"[SAFE-ZONE] " + sectorName};
      return banner;
  }
  ```
</details>

---

#### Bài E (Sửa 3 lỗi gọi Function Template trong code do AI sinh)
AI viết đoạn code tính toán thông số Hạch Rễ dưới đây nhưng không biên dịch nổi hoặc tiềm ẩn UB:

```cpp
int maxNodes{12};
std::vector<std::string> activeNodes{};

// Dòng 1: Muốn lấy số lớn hơn giữa 1 và số lượng node hiện tại:
auto displaySlots{std::max(1, activeNodes.size())};

// Dòng 2: Muốn kẹp hệ số hồi phục (kiểu float) vào đoạn [0.5, 2.0]:
float healMultiplier{1.8f};
auto finalMult{std::clamp(healMultiplier, 0.5, 2.0)};

// Dòng 3: Muốn kẹp thưởng sát thương vào đoạn [minBonus, maxBonus] nhưng truyền ngược cận:
int bonus{std::clamp(15, 30, 10)};
```

Hãy giải thích lỗi ở từng dòng `1`, `2`, `3` và viết lại cả 3 dòng chuẩn C++20!

<details>
<summary>👉 Bấm để xem lời giải Bài E</summary>

1. **Dòng 1 (`std::max(1, activeNodes.size())`):** Lỗi biên dịch suy luận kiểu mâu thuẫn giữa `1` (`int`) và `activeNodes.size()` (`std::size_t`).
   -> Sửa: `const int displaySlots{std::max(1, static_cast<int>(activeNodes.size()))};`
2. **Dòng 2 (`std::clamp(healMultiplier, 0.5, 2.0)`):** Lỗi biên dịch suy luận kiểu mâu thuẫn! `healMultiplier` mang kiểu `float` (`1.8f`), nhưng hằng số `0.5` và `2.0` không có hậu tố `f` nên mang kiểu `double`!
   -> Sửa: `const float finalMult{std::clamp(healMultiplier, 0.5f, 2.0f)};` (hoặc `std::clamp<float>(healMultiplier, 0.5f, 2.0f)`).
3. **Dòng 3 (`std::clamp(15, 30, 10)`):** Biên dịch lọt qua không báo lỗi, nhưng **vi phạm Precondition `lo <= hi` của `std::clamp`** (`30 > 10`) -> gây **Undefined Behavior** lúc chạy!
   -> Sửa đúng thứ tự cận dưới trước, cận trên sau: `const int bonus{std::clamp(15, 10, 30)};` (hoặc dùng `ClampMetric(15, 30, 10)` của Lab 02 vốn đã tự đảo cận bảo vệ).
</details>

---

#### Bài F (Vì sao tách Function Template sang `.cpp` gây lỗi Linker?)
Một bạn học viên bắt chước quy tắc tách hàm thường của Bài 022 để tách hàm khuôn `TryBorrowFront`:
- Trong `list_helpers.h`: chỉ viết dòng khai báo `template <typename T> const T* TryBorrowFront(const std::vector<T>& list);`
- Trong `list_helpers.cpp`: mới viết phần thân `{ return list.empty() ? nullptr : &list.front(); }`
- Trong `main.cpp`: `#include "list_helpers.h"` và gọi `TryBorrowFront(myShards);`.

Khi bấm Build, bước Compile từng file `.cpp` đều báo thành công, nhưng bước **Link** cuối cùng lại nổ lỗi `undefined reference to 'const TheitiShard* TryBorrowFront<TheitiShard>(...)'` (trên MSVC là `LNK2019: unresolved external symbol`). Hãy giải thích bằng cơ chế **Khuôn Đúc Kiểu** vì sao lỗi này xảy ra và sửa lại bố cục file cho đúng!

<details>
<summary>👉 Bấm để xem lời giải Bài F</summary>

- **Giải thích cơ học:**
  - Trình biên dịch dịch từng file `.cpp` độc lập hoàn toàn với nhau.
  - Khi dịch `list_helpers.cpp`: trình biên dịch thấy chiếc khuôn `TryBorrowFront<T>`, nhưng bên trong `list_helpers.cpp` không có dòng nào gọi `TryBorrowFront<TheitiShard>`, nên nó **không đúc ra bất kỳ hàm mã máy nào** vào file `list_helpers.obj`!
  - Khi dịch `main.cpp`: trình biên dịch chỉ nhìn thấy dòng tiêu đề ở `list_helpers.h` (không thấy thân hàm để tự đúc!), nên nó đánh dấu *"tạm nợ hàm `TryBorrowFront<TheitiShard>`, chờ Linker đi tìm ở file `.obj` khác"*.
  - Đến lúc Linker ghép 2 file `.obj` lại: chẳng bên nào đã đúc hàm đó cả -> nổ lỗi `undefined reference / LNK2019`!
- **Cách sửa chuẩn:** Xóa file `list_helpers.cpp` (nếu chỉ chứa template) và **đặt toàn bộ phần định nghĩa thân hàm `template <typename T> ... { ... }` ngay bên trong `list_helpers.h`** (dưới `#pragma once`) y như `sector_catalog.h` ở Lab 02!
</details>

---

#### Bài G (Đọc và viết 1 Function Template nhỏ thực tế: `CountNonEmptyStrings` vs `HasAtLeastNElements<T>`)
Hãy viết ngay trong header một Function Template đơn giản tên là `HasEnoughElements`:
- Nhận vào một danh sách mảng động bất kỳ `const std::vector<T>& items` và số lượng yêu cầu `int requiredCount`.
- Trả về `bool`:
  - Nếu `requiredCount <= 0` thì luôn trả về `true`.
  - Ngược lại trả về `true` khi và chỉ khi số phần tử hiện có trong `items` lớn hơn hoặc bằng `requiredCount` (lưu ý **không so sánh trực tiếp `int` có dấu với `size_t` không dấu** để không bị cảnh báo `-Wsign-compare` khi bật `-Wall -Wextra -Werror`!).

<details>
<summary>👉 Bấm để xem lời giải chuẩn C++20 Bài G</summary>

```cpp
template <typename T>
bool HasEnoughElements(const std::vector<T>& items, int requiredCount) {
    if (requiredCount <= 0) {
        return true;
    }
    return static_cast<int>(items.size()) >= requiredCount;
}
```
- **Kiểm tra hợp đồng:**
  - Mượn `items` qua `const std::vector<T>&` -> `0` byte sao chép, làm việc được ngay cả với vector chứa `std::unique_ptr` (*Move-Only*)!
  - Không đặt bất kỳ yêu cầu phép toán nào lên `T`, nên đúc được cho mọi kiểu `T` trong toàn dự án.
  - Không dính cảnh báo so sánh lệch dấu `-Wsign-compare`.
</details>

---

#### Bài H (Thực hành Visual Studio IntelliSense & Debugger — Soi Kiểu Thật Đằng Sau `auto` Và `using`)
Khi anh mở `sector_catalog.h` và `template_reading_test_suite.cpp` trên **Visual Studio 2022**:
1. Trong code tại `CA-10`:
   ```cpp
   const auto& borrowedList{sector.Supplies()};
   auto clonedList{sector.Supplies()};
   ```
   Anh hãy **rê chuột (Hover)** lần lượt lên chữ `borrowedList` và chữ `clonedList` (chưa cần chạy Debug!). Hộp thoại IntelliSense của Visual Studio sẽ hiện chính xác kiểu thật đã giải mã là gì?
2. Đặt Breakpoint (`F9`) ngay sau 2 dòng đó, bấm `F5` và mở cửa sổ **Watch 1** gõ `borrowedList.data()` và `clonedList.data()`: hai con số địa chỉ Heap giống nhau hay khác nhau?

<details>
<summary>👉 Bấm để đối chiếu kết quả trên Visual Studio 2022</summary>

1. **Khi rê chuột (IntelliSense Hover):**
   - Trên `borrowedList`: Visual Studio hiện rõ **`const SupplyEntryList &borrowedList`** (và mở ngoặc chú thích bí danh gốc `aka const std::vector<TheitiSupplyEntry> &`) -> giữ trọn cả `const` lẫn `&`!
   - Trên `clonedList`: Visual Studio hiện **`SupplyEntryList clonedList`** (`aka std::vector<TheitiSupplyEntry>`) -> mất sạch cả `const` lẫn `&`, lộ nguyên hình là một biến vector bản sao mới! *(Mẹo cực hay: bất cứ khi nào anh đọc code có chữ `auto` mà chưa chắc nó suy ra kiểu gì, chỉ cần rê chuột lên tên biến 1 giây trong Visual Studio là thấy ngay kiểu thật 100%!)*
2. **Trong cửa sổ Watch 1 khi chạy Debug:**
   - `borrowedList.data()` trùng khớp từng chữ số hex với `sector.supplies_.data()` (`0` copy!).
   - `clonedList.data()` mang một địa chỉ Heap hoàn toàn khác vì nó đã âm thầm cấp phát mảng mới và sao chép lại dữ liệu!
</details>

---

### Bảng Checklist Tự Kiểm Nghiệm Thu Bài 034

Trước khi bước sang Bài 035, anh tự tích kiểm 6 tiêu chí cốt lõi sau:

- [ ] **Hiểu bản chất Template từ gốc:** Giải thích được Template là khuôn đúc kiểu/hàm lúc biên dịch (*Compile-time Blueprint*), không phải biến trong RAM; `std::vector<int>` và `std::vector<TheitiSupplyEntry>` là hai kiểu độc lập hoàn toàn sau khi đúc.
- [ ] **Đọc thông suốt kiểu `<...>` lồng nhau & từ điển STL:** Bóc vỏ từ ngoài vào trong được các kiểu như `const std::vector<std::unique_ptr<BioHealth>>&` và hiểu ngay `value_type`, `reference`, `const_reference`, `size_type` trong tài liệu thư viện.
- [ ] **Sử dụng đúng `using` (*Type Alias*):** Biết dùng `using` để đặt tên nghiệp vụ sáng rõ cho kiểu dài, và hiểu `using` là nhãn dán `100%` cùng một kiểu với kiểu gốc.
- [ ] **Làm chủ quy tắc suy luận của `auto`:** Nhớ nằm lòng `auto` trần trụi luôn lột bỏ `const` và `&` tạo bản sao; chủ động dùng `const auto&` (mượn đọc), `auto&` (mượn sửa), `const auto*` (hứng con trỏ), và không để `auto` với `.size()` gây tràn ngược số không dấu `std::size_t`.
- [ ] **Áp dụng 5 Câu Hỏi Vàng khi tra cứu chữ ký API:** Luôn xác định đủ Kiểu phần tử, Đầu vào, Kiểu trả về, **Preconditions** (như `!empty()` trước `front()`/`back()`, `lo <= hi` trước `std::clamp`) và **Lifetime contract** của tham chiếu/con trỏ trả về.
- [ ] **Đọc & gọi chuẩn Function Template đơn giản:** Hiểu cách compiler tự suy luận `T`, biết chỉ định `<Type>` khi đối số lệch kiểu, và nhớ nguyên tắc đặt định nghĩa Function Template ngay trong file Header `.h`.

---

> 🚀 **Điểm đến tiếp theo — Bài 035: Lambda và callback đơn giản (Hàm nhỏ tại chỗ, Capture `[=]` vs `[&]` & Bẫy Lifetime khi Callback chạy muộn)**
> Ở Bài 034 hôm nay, anh đã biết đọc chữ ký API thư viện chuẩn. Khi mở tài liệu các thuật toán lọc/tìm hiện đại của C++ (như `std::find_if`, `std::erase_if`) hay hệ thống Timer/Sự kiện của game engine, anh sẽ thấy chúng nhận vào một tham số cực kỳ thú vị: **"một hàm nhỏ viết gọn ngay tại chỗ gọi"** mang tên **Lambda (`[capture](params) { ... }`)** hoặc một **Callback**! Sang **Bài 035**, anh em mình sẽ mổ xẻ tận gốc bộ nhớ xem một biểu thức Lambda thực chất được trình biên dịch biến thành cái gì trên Stack, sự khác biệt sống còn giữa chụp giá trị `[x]` với chụp tham chiếu `[&x]`, và cách dập tắt vĩnh viễn lỗi *Dangling Capture* khi một Callback chạy sau khi biến ban đầu đã chết!
