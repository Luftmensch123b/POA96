# PATH OF AWAKENING — BÀI 035: LAMBDA VÀ CALLBACK ĐƠN GIẢN
**Hàm Nhỏ Viết Ngay Tại Chỗ (*Lambda Expression*) · Bản Chất Thật Dưới Nắp Ca-Pô: Một `struct` Ẩn Trên Stack (*Closure Object*) · Capture Giá Trị `[x]` So Với Capture Tham Chiếu `[&x]` · Ứng Dụng Với `std::count_if`, `std::erase_if` (C++20) & `std::sort` · Callback Đơn Giản Với `std::function` & Ranh Giới Sống Còn Của *Lifetime* Khi Callback Chạy Muộn (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Phần 05 — Đọc code hiện đại và hoàn tất lập trình nền (*Đọc và kiểm — Bài thứ 3/8 của chặng hoàn thiện C++ nền tảng trước khi sang Unreal Engine 5 ở Bài 041*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:**
  - **Bài 010:** Hàm, tham số đầu vào và giá trị trả về.
  - **Bài 019 & 021:** `struct` gom dữ liệu, tham chiếu `T&` và `const T&`.
  - **Bài 029:** Thời gian sống (*Lifetime*), phạm vi sống trên Stack và tham chiếu/con trỏ hết hiệu lực (*Dangling Reference / Pointer*).
  - **Bài 034:** Đọc kiểu thư viện `<...>`, `using`, `auto` và chữ ký API.
- **Mức độ mục tiêu của Bài 035 (`Đọc và kiểm`):** **Chưa cần tự dựng một framework Callback/Event Bus đồ sộ riêng.** Mục tiêu của bài là tháo bỏ hoàn toàn vẻ "bí ẩn" của cú pháp `[...](...) { ... }`, đọc vanh vách dữ liệu bên trong một Lambda đến từ đâu (tham số truyền vào hay biến ngoài được chụp lại), phân biệt sắc bén **Capture giá trị `[x]`** với **Capture tham chiếu `[&x]`**, và phát hiện ngay từ cái nhìn đầu tiên khi nào một Callback chạy muộn giữ tham chiếu tới biến đã chết!
- **Đích cần đạt của Bài 035:**
  1. Đọc và viết được một Lambda nhỏ tại chỗ cho các thao tác lọc, đếm, xóa (`std::count_if`, `std::erase_if`) hoặc sắp xếp (`std::sort`) danh sách mẫu vật.
  2. Giải thích rành mạch từ gốc bộ nhớ: dữ liệu mà Lambda sử dụng đến từ đâu, `[x]` khác `[&x]` thế nào trên Stack, và vì sao liệt kê đích danh `[minPurity, &total]` an toàn hơn nhiều so với gom mù quáng `[=]` hay `[&]`.
  3. Phân biệt được **Lambda chạy đồng bộ ngay lập tức** với **Callback lưu lại để chạy muộn về sau**, chỉ ra chính xác thời điểm capture tham chiếu `[&local]` hết hiệu lực (*Dangling Capture*) và biết cách sửa sang mẫu an toàn.

> [!TIP]
> **Chiếc cầu nối thẳng tới Timer & Delegate trong Unreal Engine 5!**
> Sau này ở **Bài 058 (Thời gian frame và Timer)** và **Bài 070 (Event, Delegate và phản hồi)** trong Unreal Engine 5, anh sẽ gặp các lệnh hẹn giờ nổ còi sau `2.5` giây hoặc lắng nghe sự kiện máu thay đổi. Toàn bộ những vụ crash bí ẩn nhất của lập trình viên UE5 khi dùng Timer Lambda đều bắt nguồn từ đúng một lỗi duy nhất của Bài 035 hôm nay: **Callback nổ còi sau `2.5` giây, nhưng đối tượng hoặc biến cục bộ mà Lambda chụp tham chiếu đã bị hủy từ giây thứ `1.0`!** Nắm chắc Bài 035 hôm nay là anh đã miễn nhiễm với cả một họ bug khét tiếng trong làm game!

---

## Bản đồ 6 Chặng Tự Học — Bài 035

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :---: | :---: |
| **Chặng 1** | **Phần I** | Nhu cầu "hàm nhỏ ngay tại chỗ"; giải phẫu 4 mảnh ghép `[capture](params) -> Ret { body }`; bí mật dưới nắp ca-pô: compiler biến Lambda thành một `struct` ẩn trên Stack; dùng Lambda với `count_if`, `erase_if`, `sort` | `01 – 04` | ~25 phút |
| **Chặng 2** | **Phần II** | Đối chiếu từng byte trên Stack giữa **Capture giá trị `[x]`** vs **Capture tham chiếu `[&x]`**; vì sao `[x]` mặc định chỉ-đọc (`const`); hiểm họa của `[&]` / `[=]` (bẫy chụp ngầm `this`); khái niệm **Callback đơn giản** & hộp `std::function` | `05 – 08` | ~25 phút |
| **Chặng 3** | **Phần III** | Ranh giới sống còn của *Lifetime*: Lambda chạy ngay (*Immediate*) vs Callback chạy muộn (*Deferred*); bẫy `[&local]` chết theo khung Stack và bẫy chụp con trỏ `[rawPtr]` theo giá trị; 3 mẫu sửa Callback an toàn tuyệt đối | `09 – 12` | ~25 phút |
| **Chặng 4** | **Phần IV** | 4 bẫy kiểm chứng thật trên GCC 13.3 & ASan: biên bản `stack-use-after-return` khi Callback giữ `[&ephemeral]`, lỗi sửa biến `[count]` chỉ-đọc, gọi `std::function` rỗng ném `bad_function_call`, và mâu thuẫn suy luận kiểu `return` | `13 – 16` | ~20 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** Lab 01 thực hành 2 Lambda lọc/xóa mẫu `Theiti`, đối chiếu thời điểm `[x]` vs `[&x]` & Callback ngoài scope + Lab 02 project `5` file (`SporeCargoBay` + `MyceliumPulseLatch`) đạt `16/16 PASS` trên Debug, Release & ASan | `17 – 20` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Quy trình cùng AI kiểm toán capture & lifetime của Lambda/Callback, 8 bài tập thực chiến (vẽ `struct` ẩn, truy vết `[x]` vs `[&x]`, phẫu thuật Callback treo, lọc/sắp xếp lô hàng, Debugger soi Closure) & Checklist | `21 – 22` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. GIẢI MÃ LAMBDA TỪ GỐC BỘ NHỚ — "HÀM NHỎ TẠI CHỖ" THỰC CHẤT LÀ MỘT `struct` ẨN TRÊN STACK!

### 01. Vì Sao C++ Cần "Hàm Nhỏ Ngay Tại Chỗ"?

Hãy nhìn một nhu cầu diễn ra hàng trăm lần trong code gameplay của *Prototype of Devourer*:
Trong khoang hàng của `Duplio` có danh sách `std::vector<TheitiSample> cargo`. Anh muốn hỏi một câu cực ngắn: *"Đếm xem có bao nhiêu mẫu vật không bị nhiễm bẩn và có độ tinh khiết từ `minPurity` trở lên?"*

Thư viện chuẩn STL đã viết sẵn thuật toán đếm `std::count_if(cargo.begin(), cargo.end(), ĐiềuKiệnKiểmTra)`. Thuật toán này sẽ tự duyệt từng mẫu vật `s` trong `cargo`, đưa `s` vào `ĐiềuKiệnKiểmTra(s)`, hễ trả về `true` thì tăng biến đếm lên `1`.

Nhưng trước khi C++11 ra đời, muốn truyền `ĐiềuKiệnKiểmTra` vào `std::count_if`, anh gặp một nỗi khổ cực kỳ phiền toái:
- C++ **cấm** định nghĩa một hàm thường nằm lồng bên trong hàm `main()` hay bên trong một method khác!
- Nếu anh nhảy tót ra tận ngoài đỉnh file `.cpp` để viết một hàm rời `bool IsPureAbove80(const TheitiSample& s)`, thì thứ nhất người đọc đang đọc dở logic trong hàm chính lại phải cuộn chuột ngược lên 200 dòng để xem `IsPureAbove80` làm gì; thứ hai là hàm rời đó **không nhìn thấy biến cục bộ `int minPurity`** đang nằm trong hàm chính (muốn dùng `80`, `85`, `90` lại phải tự gõ cả một `struct` riêng mang biến `minPurity` đi theo!).

Đó chính là lý do **Lambda Expression (*Biểu thức hàm ẩn danh tại chỗ*)** ra đời: cho phép anh **viết gọn một hàm nhỏ không cần đặt tên ngay đúng tại dòng code cần dùng nó**, đồng thời cho phép hàm nhỏ đó **"chụp" (*capture*) có kiểm soát các biến cục bộ xung quanh** mang vào sử dụng!

---

### 02. Giải Phẫu 4 Mảnh Ghép Của Một Biểu Thức Lambda

Lần đầu nhìn thấy dòng chữ `[minPurity](const TheitiSample& s) { return s.purityPercent >= minPurity; }`, mắt người mới hay bị rối vì 3 cặp ngoặc `[]`, `()`, `{}` đứng nối đuôi nhau. Thực ra mỗi cặp ngoặc giữ đúng **một vai trò rành mạch** không bao giờ đổi:

```text
  [ minPurity ] ( const TheitiSample& s ) -> bool { return s.purityPercent >= minPurity; }
  └─────┬─────┘ └───────────┬───────────┘ └───┬──┘ └──────────────────┬──────────────────┘
    (1) Cửa sổ         (2) Tham số          (3) Kiểu             (4) Thân hàm
     CAPTURE            nhận mỗi lần gọi     trả về               xử lý logic
  (Chụp biến ngoài)   (Y hệt hàm thường!)  (Thường tự suy!)    (Y hệt hàm thường!)
```

1. **`[ ... ]` — Cửa sổ Capture (*Lambda Introducer / Danh sách chụp biến ngoài*):**
   - Cặp ngoặc vuông `[]` ở đầu tiên chính là **dấu hiệu nhận diện** báo cho trình biên dịch: *"Bắt đầu một biểu thức Lambda tại đây!"*
   - Bên trong `[]`, anh khai báo rõ **những biến cục bộ nào ở phạm vi bên ngoài** được phép đi vào bên trong thân Lambda. Nếu viết `[]` rỗng, Lambda hoàn toàn tự lập — không chạm tới bất kỳ biến cục bộ nào ở bên ngoài!
2. **`( ... )` — Danh sách Tham số (*Parameter List*):**
   - Giống hệt 100% tham số của hàm thường (Bài 010 & 021)! Ví dụ khi truyền Lambda vào `std::count_if` duyệt `vector<TheitiSample>`, mỗi bước lặp `count_if` sẽ đưa từng phần tử vào cửa này: `(const TheitiSample& s)`.
3. **`-> KiểuTrảVề` — Kiểu trả về (*Trailing Return Type — Tùy chọn*):**
   - Trong `95%` trường hợp (như `return a > b;` rõ ràng là `bool`, hay `return x + 5;` rõ ràng là `int`), trình biên dịch **tự động suy luận kiểu trả về**, nên anh **bỏ qua luôn phần `-> bool`** cho gọn! Chỉ khi thân Lambda có nhiều nhánh `return` khác kiểu nhau ta mới viết rõ `-> double`.
4. **`{ ... }` — Thân hàm (*Function Body*):**
   - Viết câu lệnh và `return` giống hệt một hàm C++ bình thường!

---

### 03. Bí Mật Vàng Dưới Nắp Ca-Pô: Trình Biên Dịch Biến Lambda Thành Một `struct` Ẩn Trên Stack Như Thế Nào?

Đây là mục quan trọng nhất của cả Bài 035 — một khi anh nhìn thấy bức hình dưới đây, anh sẽ **không bao giờ phải học thuộc lòng bất kỳ quy tắc nào về Lambda** nữa, vì mọi thứ chỉ là kiến thức `struct` (Bài 019) và `reference` (Bài 021) mà anh đã biết!

**Sự thật 100% trong trình biên dịch C++:** Không hề có "phép thuật đen" nào cả. Mỗi khi anh viết một biểu thức Lambda:

```cpp
int minPurity{80};
int purgedGrams{0};

auto filterFn = [minPurity, &purgedGrams](const TheitiSample& s) {
    if (s.contaminated) {
        purgedGrams += s.massGrams;
    }
    return !s.contaminated && s.purityPercent >= minPurity;
};
```

Trình biên dịch C++ âm thầm tạo ra một **`struct` vô danh (*Closure Type*)** và khởi tạo một đối tượng của `struct` đó ngay trên Stack (**giống hệt từng byte** với đoạn code viết tay dưới đây):

```cpp
// ĐÂY CHÍNH LÀ CÁI STRUCT MÀ COMPILER TỰ ĐÚC RA ĐẰNG SAU LƯNG ANH:
struct __CompilerGeneratedLambda_Line42 {
    int minPurity_;     // Vì viết [minPurity]  -> tạo BIẾN GIÁ TRỊ BẢN SAO (4 bytes)!
    int& purgedGrams_;  // Vì viết [&purgedGrams] -> tạo BIẾN THAM CHIẾU (8 bytes địa chỉ)!

    // Phép gọi hàm operator() mặc định mang khóa 'const' ở cuối!
    bool operator()(const TheitiSample& s) const {
        if (s.contaminated) {
            purgedGrams_ += s.massGrams; // Ghi xuyên qua tham chiếu ra biến gốc bên ngoài!
        }
        return !s.contaminated && s.purityPercent >= minPurity_;
    }
};

// Và dòng 'auto filterFn = ...' thực chất chỉ là khởi tạo 1 biến struct trên Stack:
__CompilerGeneratedLambda_Line42 filterFn{minPurity, purgedGrams};
```

*(Ghi chú: Chính vì cái tên `__CompilerGeneratedLambda_...` là tên nội bộ chỉ một mình trình biên dịch biết và mỗi Lambda có một kiểu riêng độc nhất, nên khi muốn cất một Lambda vào biến cục bộ, ta **bắt buộc dùng từ khóa `auto`** ở vế trái: `auto filterFn = ...;`!)*

Anh hãy dừng 10 giây chiêm ngưỡng sự tương đương tuyệt đối trên:
- Dữ liệu mà một Lambda dùng chỉ có thể đến từ **2 nguồn duy nhất**:
  1. **Đi qua cửa tham số `(...)`** mỗi lần Lambda được gọi (ví dụ `const TheitiSample& s`);
  2. **Nằm sẵn như biến thành viên trong bụng `struct` Lambda nhờ cửa chụp `[...]`** ngay từ khoảnh khắc Lambda được tạo ra!

---

### 04. Bộ Ba Vũ Khí Thực Chiến: Ghép Lambda Với `std::count_if`, `std::erase_if` (C++20) & `std::sort`

Với chiếc "hàm nhỏ tại chỗ" trong tay, những vòng lặp `for` dài dòng dễ sai chỉ số khi xóa phần tử nay rút gọn thành những câu lệnh chuẩn C++20 sạch như pha lê:

1. **Đếm phần tử thỏa điều kiện — `std::count_if` (`<algorithm>`):**
   ```cpp
   const auto cleanCount{std::count_if(
       cargo.begin(), cargo.end(),
       [minPurity](const TheitiSample& s) {
           return !s.contaminated && s.purityPercent >= minPurity;
       })};
   ```
2. **Xóa sạch mọi phần tử thỏa điều kiện chỉ trong 1 lệnh an toàn — `std::erase_if` (`<vector>`, chuẩn C++20!):**
   *(Ở các phiên bản C++ cũ, tự viết vòng lặp `for` gọi `vec.erase()` rất dễ nhảy cóc phần tử hoặc làm hỏng iterator! Sang C++20, `std::erase_if(vec, lambda)` xử lý trọn gói an toàn 100% và trả về số phần tử đã xóa!)*
   ```cpp
   const auto removed{std::erase_if(
       cargo,
       [](const TheitiSample& s) { return s.contaminated; })};
   ```
3. **Sắp xếp danh sách theo luật ưu tiên tùy ý — `std::sort` (`<algorithm>`):**
   Lambda truyền vào `std::sort` nhận **2 phần tử đứng cạnh nhau** `(const T& lhs, const T& rhs)` và trả về `true` nếu **`lhs` xứng đáng đứng TRƯỚC `rhs`**:
   ```cpp
   // Xếp giảm dần theo độ tinh khiết; nếu bằng nhau thì mẫu nhẹ hơn đứng trước:
   std::sort(cargo.begin(), cargo.end(),
       [](const TheitiSample& lhs, const TheitiSample& rhs) {
           if (lhs.purityPercent != rhs.purityPercent) {
               return lhs.purityPercent > rhs.purityPercent;
           }
           return lhs.massGrams < rhs.massGrams;
       });
   ```

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> Nhìn biểu thức Lambda: `[maxWeight](const TheitiSample& item) { return item.massGrams <= maxWeight; }`.
> 1. Trong Lambda này, đâu là dữ liệu nhận vào mỗi lần gọi, và đâu là dữ liệu đã được cất vào bụng `struct` ẩn lúc tạo Lambda?
> 2. Nếu truyền Lambda này vào `std::erase_if(cargo, ...)`, những mẫu vật nào sẽ **bị xóa** khỏi `cargo`?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> 1. `item` (`const TheitiSample&`) là **tham số nhận vào mỗi lần gọi**; còn `maxWeight` là biến ngoài đã được **sao chép cất vào làm biến thành viên trong bụng `struct` ẩn** lúc tạo Lambda!
> 2. `std::erase_if` xóa những phần tử nào khiến Lambda trả về **`true`** — tức là mọi mẫu vật có `massGrams <= maxWeight` sẽ bị xóa, chỉ giữ lại các mẫu nặng hơn `maxWeight`!
> </details>

---

# CHẶNG 2 — PHẦN II. CAPTURE GIÁ TRỊ `[x]` VS CAPTURE THAM CHIẾU `[&x]`, KỶ LUẬT LIỆT KÊ & HỘP CALLBACK `std::function`

### 05. Đối Chiếu Từng Byte Trên Stack: Capture Giá Trị `[x]` So Với Capture Tham Chiếu `[&x]`

Từ mô hình "`struct` ẩn trên Stack" ở Mục 03, sự khác biệt giữa `[x]` và `[&x]` hiện ra sắc nét cả về **không gian bộ nhớ** lẫn **thời điểm lấy giá trị**:

```text
Giả sử trên Stack đang có:   int threshold = 60;  (@ 0x7FFF_1000)

1. auto byVal = [threshold](int p) { return p >= threshold; };
   -> Bụng byVal chứa BẢN SAO ĐỘC LẬP: [ threshold_ = 60 ] (@ 0x7FFF_1010)

2. auto byRef = [&threshold](int p) { return p >= threshold; };
   -> Bụng byRef chứa ĐỊA CHỈ THAM CHIẾU: [ &threshold_ ──► 0x7FFF_1000 ]

Ngay sau đó ở bên ngoài ta đổi:  threshold = 90;
   - Gọi byVal(75): đọc bản sao riêng (60) -> 75 >= 60 -> TRUE!  (Đóng băng ở mốc lúc chụp!)
   - Gọi byRef(75): đọc xuyên về @0x7FFF_1000 (90) -> 75 >= 90 -> FALSE! (Bám theo biến gốc!)
```

| Tiêu chí đối chiếu | Capture Giá Trị (`[x]`) | Capture Tham Chiếu (`[&x]`) |
| :--- | :--- | :--- |
| **Thứ nằm trong bụng Lambda** | Một **bản sao độc lập** của `x` được chép ngay tại dòng tạo Lambda | Một **tham chiếu (địa chỉ `8 bytes`)** trỏ thẳng về biến `x` ở bên ngoài |
| **Khi biến `x` bên ngoài đổi giá trị sau đó** | Lambda **KHÔNG bị ảnh hưởng** (vẫn giữ giá trị tại thời điểm chụp ảnh) | Lambda **thấy ngay giá trị mới nhất** của `x` |
| **Lambda có sửa được biến `x` gốc bên ngoài không?** | **KHÔNG!** (Mặc định còn cấm sửa cả bản sao nội bộ vì `operator() const`) | **CÓ** (nếu `x` gốc không phải `const`) — rất tiện để cộng dồn tổng như `[&purgedGrams]` |
| **Độ an toàn Thời gian sống (*Lifetime*)** | **An toàn cao:** Dù biến `x` gốc đã chết, bản sao trong bụng Lambda vẫn sống khỏe! *(Trừ khi `x` bản thân nó là con trỏ thô!)* | **Rủi ro cao nếu chạy muộn:** Hễ biến `x` gốc chết trước Lambda là thành **Dangling Reference (UB)** ngay! |

---

### 06. Vì Sao `[x]` Mặc Định Là Hằng Chỉ-Đọc (`const`), Và Cạm Bẫy Của Từ Khóa `mutable`

Nếu anh viết `int count{0}; auto fn = [count]() { ++count; };`, trình biên dịch sẽ **báo lỗi ngay lập tức**: `increment of read-only variable 'count'`!

**Tại sao C++ lại khóa cứng không cho sửa bản sao `[count]` theo mặc định?**
- Đây là một thiết kế bảo vệ người học cực kỳ thông minh! Vì `count` trong `[count]` chỉ là **bản sao nằm trong bụng Lambda**, nếu C++ mặc định cho phép `++count` chạy êm ru, `90%` lập trình viên sẽ tưởng nhầm rằng biến `count` ở bên ngoài đã tăng lên `1` — trong khi biến `count` bên ngoài vẫn bằng `0`!
- C++ có từ khóa `mutable` (`[count]() mutable { ++count; }`) để mở khóa cho phép sửa bản sao nội bộ của riêng Lambda, **nhưng trong thực tế code nền tảng sạch, anh gần như KHÔNG BAO GIỜ nên dùng `mutable`**:
  - Nếu anh thực sự muốn cộng dồn kết quả ra biến bên ngoài (trong một Lambda chạy ngay lập tức): hãy chụp tham chiếu rõ ràng **`[&count]`**!
  - Nếu anh chỉ muốn đếm: hãy dùng thẳng giá trị trả về của `std::count_if`!

---

### 07. Kỷ Luật Vàng Của C++ Hiện Đại: Tránh Gom Bừa `[=]` Và `[&]` — Hãy Liệt Kê Đích Danh!

C++ có hai ký hiệu viết tắt:
- `[=]` (*Default Value Capture*): tự động chụp theo giá trị mọi biến bên ngoài mà thân Lambda có nhắc tới.
- `[&]` (*Default Reference Capture*): tự động chụp theo tham chiếu mọi biến bên ngoài mà thân Lambda có nhắc tới.

Nghe thì có vẻ đỡ gõ phím, nhưng cả *C++ Core Guidelines (F.52, F.53)* lẫn thực tế dự án game lớn đều khuyên anh **HẠN CHẾ TỐI ĐA `[=]` và `[&]`, ưu tiên liệt kê đích danh từng biến `[minPurity, &purgedGrams]`**, vì **2 cái bẫy chết người** mà AI rất hay mắc phải:

1. **Hiểm họa của `[&]`:** Khi một hàm có 10 biến cục bộ, ai đó viết `[&]` cho một Callback cất đi chạy muộn — nhìn vào đầu Lambda `[&]` không ai thấy nổi nó đã lén móc dây tham chiếu vào biến cục bộ nào sắp chết khi thoát hàm!
2. **Cú lừa lịch sử của `[=]` bên trong Method của một `class`:**
   Giả sử bên trong method của lớp `Duplio`, anh có biến thành viên `currentHp_`. Anh viết một Callback hẹn giờ `[=]() { return currentHp_; }` và đinh ninh rằng: *"Mình viết `[=]` là chụp theo giá trị rồi, nên `currentHp_` đã được sao chép an toàn!"*
   **SAI HOÀN TOÀN!** Trong C++, `currentHp_` thực chất là `this->currentHp_`. Khi anh viết `[=]` bên trong class, thứ được sao chép theo giá trị **KHÔNG PHẢI là con số `currentHp_`, mà là con trỏ `this` (`8 bytes` địa chỉ của đối tượng `Duplio`)**! Nếu `Duplio` đó tử trận và bị hủy trước khi Callback chạy, `this->currentHp_` chọc thẳng vào xác chết trên Heap! *(Đó là lý do từ C++20 trở đi, trình biên dịch thậm chí đã đánh dấu cảnh báo phản đối kiểu chụp ngầm `this` qua `[=]`!)*

Khi anh viết tường minh `[minPurity, &purgedGrams]`, người đọc nhìn vào ngoặc vuông `[]` trong 1 giây là lập tức kiểm toán xong 100% nguồn gốc và vòng đời dữ liệu!

---

### 08. Callback Đơn Giản Là Gì? Làm Quen Chiếc Hộp Đựng Hàm `std::function` (Ở Mức Sử Dụng)

Thuật ngữ **Callback (*Hàm gọi lại*)** nghe sang trọng nhưng ý nghĩa đời thường cực kỳ mộc mạc:
- **Gọi hàm bình thường:** Anh gọi hàm `Heal()` -> nó chạy ngay tại chỗ.
- **Callback:** Anh đóng gói một hành động (ví dụ một biểu thức Lambda) rồi **đưa trước cho một hệ thống khác giữ hộ**, kèm lời dặn: *"Bây giờ chưa chạy nhé; lát nữa khi nào Hạch Rễ phát xung năng lượng thì anh hãy lấy cái gói hành động này ra bấm nút gọi giùm tôi!"*

Nhưng ở Mục 03 ta biết mỗi Lambda có một kiểu `struct` ẩn riêng biệt chỉ compiler biết tên. Vậy nếu lớp chốt kích hoạt `MyceliumPulseLatch` muốn khai báo **một biến thành viên** để cất giữ bất kỳ Callback nào có chung chữ ký *"nhận vào `(BioHealth& target, int pulseStrength)` và trả về `void`"*, ta dùng kiểu dữ liệu gì?

Thư viện chuẩn `<functional>` tặng sẵn cho ta chiếc hộp đa năng **`std::function<ChữKýHàm>`**! Kết hợp với bí danh `using` vừa học ở Bài 034:

```cpp
#include <functional>

// Hộp đựng bất kỳ hàm hoặc Lambda nào nhận (BioHealth&, int) và trả về void:
using PulseHandler = std::function<void(BioHealth& target, int pulseStrength)>;
```

**3 thao tác sử dụng `std::function` đơn giản hết mức (chưa cần bất kỳ framework riêng nào!):**
1. **Cất một Lambda vào hộp:**
   `PulseHandler handler = [flatBonus](BioHealth& target, int strength) { target.RegenerateOnMycelium(strength + flatBonus); };`
2. **Kiểm tra hộp có đang rỗng hay không TRƯỚC khi gọi (Bắt buộc!):**
   Một biến `PulseHandler handler{};` mới tạo chưa gán gì sẽ ở trạng thái **rỗng** (giống con trỏ `nullptr`). Trước khi gọi, **luôn kiểm tra `if (handler)`** (hoặc `if (!handler) return false;`).
3. **Bấm nút kích hoạt hoặc gỡ bỏ:**
   - Gọi hàm y hệt hàm thường: `handler(woundedDuplio, 15);`
   - Gỡ bỏ callback đưa hộp về rỗng: `handler = nullptr;`

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Cho đoạn code:
> ```cpp
> int bonus{10};
> auto calc = [bonus](int base) { return base + bonus; };
> bonus = 50;
> int ans{calc(5)};
> ```
> 1. `ans` bằng `15` hay `55`? Vì sao?
> 2. Nếu cất `calc` vào `std::function<int(int)> slot{};` nhưng lại quên gán mà gọi thẳng `slot(5);`, chuyện gì xảy ra?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> 1. **`ans` bằng `15`!** Vì `[bonus]` chụp theo **giá trị** ngay tại dòng tạo `calc` (khi `bonus` đang là `10`). Việc đổi `bonus = 50` ở dòng sau chỉ đổi biến bên ngoài, không đổi bản sao `10` nằm trong bụng `calc`.
> 2. `slot` đang rỗng mà gọi thẳng `slot(5)` sẽ kích hoạt lỗi runtime ném ngoại lệ **`std::bad_function_call`** (làm sập chương trình nếu không bắt)! Luôn phải kiểm tra `if (slot)` trước khi gọi.
> </details>

---

# CHẶNG 3 — PHẦN III. RANH GIỚI SỐNG CÒN CỦA LIFETIME — LAMBDA CHẠY NGAY (*IMMEDIATE*) VS CALLBACK CHẠY MUỘN (*DEFERRED*)

### 09. Hai Kịch Bản Thời Gian Sống Đối Lập: Khi Nào `[&local]` An Toàn, Khi Nào `[&local]` Nổ Tung?

Rất nhiều người mới học nghe dọa về lỗi *Dangling Reference* liền sinh ra tâm lý cực đoan: *"Thế thì cấm tiệt `[&x]` ở mọi nơi luôn cho xong!"* — Hiểu như vậy là chưa thấu bản chất! Để quyết định `[&x]` an toàn hay nguy hiểm, anh chỉ cần đặt **một câu hỏi thời gian sống duy nhất** (Bài 029):

> **"Chiếc Lambda này sẽ CHẠY VÀ KẾT THÚC TRƯỚC khi biến `x` chết, hay nó được CẤT LẠI ĐỂ CHẠY SAU khi biến `x` đã chết?"**

Hãy nhìn sơ đồ đối chiếu hai trục thời gian sống dưới đây:

```mermaid
sequenceDiagram
    participant Stack as "Khung Stack cục bộ (biến x)"
    participant Algo as "Kịch bản A: std::erase_if (Chạy NGAY)"
    participant Latch as "Kịch bản B: MyceliumPulseLatch (Chạy MUỘN)"

    Note over Stack: 1. Biến cục bộ x được tạo trên Stack
    Stack->>Algo: Truyền Lambda [&x] vào std::erase_if
    Algo->>Stack: Đọc/ghi x ngay lập tức (x ĐANG SỐNG 100% -> AN TOÀN!)
    Algo-->>Stack: erase_if kết thúc, Lambda bị hủy ngay tại dấu ';'
    Stack->>Latch: Cất Callback [&x] vào Latch (Latch sống lâu hơn!)
    Note over Stack: 2. Thoát khỏi hàm / scope '}' -> Biến x CHẾT!
    Latch->>Stack: 3. Lát sau Latch nổ còi đọc [&x] -> ĐỌC XÁC CHẾT (UB CRASH!)
```

- **Kịch bản A — Lambda chạy đồng bộ ngay lập tức (*Immediate Execution*):**
  Ví dụ truyền vào `std::count_if`, `std::erase_if`, `std::sort`, `std::find_if`. Toàn bộ vòng đời của Lambda bắt đầu và kết thúc gọn lỏn **bên trong đúng 1 câu lệnh đó**, trong khi các biến cục bộ của hàm vẫn đang đứng sừng sững trên Stack! Do đó ở Kịch bản A, dùng `[&purgedGrams]` hay `[&heavyConfig]` **an toàn tuyệt đối 100%**!
- **Kịch bản B — Callback lưu lại để kích hoạt muộn (*Deferred Execution*):**
  Ví dụ hàm `SetupTrigger(MyceliumPulseLatch& latch)` tạo ra biến cục bộ `int tempBonus{25};`, gắn một Callback vào `latch.SetPulseHandler(...)`, rồi hàm `SetupTrigger` kết thúc (`return`), trong khi `latch` vẫn sống tiếp để sang lượt sau mới gọi `latch.TriggerOnTarget(...)`. Nếu Callback kia chụp **`[&tempBonus]`**, thì ngay khoảnh khắc `SetupTrigger` thoát ra, địa chỉ mà Callback ôm trong bụng đã hóa thành **tham chiếu treo (*Dangling Reference*)**!

---

### 10. Cái Bẫy Tinh Vi Thứ Hai Của Callback Chạy Muộn: Chụp Con Trỏ Thô Theo Giá Trị `[targetPtr]`!

Đây là lỗi mà ngay cả lập trình viên đã đi làm 1–2 năm cũng hay sập bẫy khi review code AI:

```cpp
void RegisterDelayedHealBug(SimplePulseTrigger& trigger) {
    BioHealth localDuplio{"DUP-Temp", 100, 40, 0, 0};
    BioHealth* ptr{&localDuplio};

    // BẪY CHẾT NGƯỜI: Nhìn tưởng capture GIÁ TRỊ [ptr] là an toàn...
    trigger.BindCallback([ptr](int healAmount) {
        ptr->RegenerateOnMycelium(healAmount); // <-- NHƯNG localDuplio ĐÃ CHẾT!
    });
} // <-- localDuplio bị hủy tại đây! Bản sao con số địa chỉ 'ptr' biến thành Dangling Pointer!
```

**Vì sao viết `[ptr]` (không hề có dấu `&`!) mà vẫn nổ tung?**
- Bởi vì thứ được sao chép theo giá trị vào bụng Lambda chỉ là **con số địa chỉ `8 bytes` của con trỏ `ptr`**, chứ **KHÔNG PHẢI bản thân đối tượng `BioHealth`**!
- Khi `localDuplio` chết ở dấu `}`, tờ giấy ghi địa chỉ nhà nằm trong bụng Callback vẫn còn mới tinh, nhưng **ngôi nhà thật tại địa chỉ đó đã bị san phẳng rồi**! (Và như ta đã phân tích ở Mục 07, chụp `[this]` hay `[=]` bên trong method của class chính là y hệt trường hợp chụp `[ptr]` này!).

---

### 11. Ba Mẫu Thiết Kế Callback Chạy Muộn An Toàn Tuyệt Đối (Chuẩn C++20 Nền Tảng)

Khi anh đọc hoặc sửa một Callback chạy muộn mà không cần dựng framework phức tạp, chỉ cần áp dụng đúng **3 mẫu an toàn** sau (được minh họa trọn vẹn trong Lab 02):

1. **Mẫu 1 — Dữ liệu cấu hình của Callback (`int`, `double`, `bool`, `std::string`, `struct` nhỏ): Luôn Capture Theo Giá Trị tường minh `[flatBonus, multiplier, recipeNote]`!**
   - Khi chụp theo giá trị, cả con số `int` lẫn đối tượng tự quản `std::string` đều được **nhân bản vào nằm gọn làm thành viên riêng bên trong bụng Callback**. Hàm tạo có thoát ra hay biến cục bộ ban đầu có bị hủy thì bản sao trong bụng Callback vẫn sống khỏe 100% cho tới ngày Callback bị xóa!
2. **Mẫu 2 — Đối tượng mục tiêu chịu tác động (`BioHealth& target`): Truyền qua CỬA THAM SỐ LÚC KÍCH HOẠT thay vì bắt Callback ôm địa chỉ từ trước!**
   - Thay vì viết `std::function<void()>` ôm khư khư `[&duplio]` từ 5 phút trước (không biết 5 phút sau `duplio` còn sống không!), hãy thiết kế chữ ký Callback là **`std::function<void(BioHealth& target, int pulseStrength)>`**.
   - Lúc cất Callback: nó chỉ giữ công thức hồi máu `[flatBonus, multiplier]`.
   - Đến đúng khoảnh khắc nổ còi `latch.TriggerOnTarget(activeDuplio, 10)`: bên gọi truyền thực thể `activeDuplio` **đang sống ngay tại thời điểm đó** vào tham số `target` -> không bao giờ có con trỏ treo, mà 1 chốt `latch` lại dùng chung được cho hàng chục `Duplio` khác nhau!
3. **Mẫu 3 — Khi bắt buộc ghi kết quả ra một bộ đếm ngoài (`[&sessionAuditTotal]`):**
   - Chỉ được phép chụp tham chiếu `[&ownerObj]` khi anh chứng minh được trên sơ đồ vòng đời rằng **`ownerObj` được tạo TRƯỚC và bị hủy SAU đối tượng nắm giữ Callback** (`CA-15` trong Lab 02), hoặc chủ thể có gọi `latch.ClearPulseHandler()` ngay trong quá trình dọn dẹp trước khi chết!

---

### 12. Bảng Quyết Định Nhanh: Chọn Cách Capture Nào Trong 5 Giây?

| Tình huống thực tế trong *Prototype of Devourer* | Thời điểm chạy | Cách Capture chuẩn C++20 khuyên dùng |
| :--- | :--- | :--- |
| **1. So sánh 2 phần tử trong `std::sort` không dùng biến ngoài** | Chạy ngay (*Immediate*) | **`[]` (Capture rỗng)** — gọn nhẹ nhất, `0` byte dữ liệu mang theo! |
| **2. Lọc / đếm trong `count_if`, `find_if` với ngưỡng số `int`, `float`** | Chạy ngay (*Immediate*) | **`[minPurity]` (Capture giá trị đích danh)** — chép `4 bytes` rõ ràng, tự chứa. |
| **3. Xóa phần tử trong `erase_if` đồng thời cộng dồn thống kê ra biến cục bộ** | Chạy ngay (*Immediate*) | **`[minPurity, &purgedGrams]`** — biến cục bộ còn sống suốt lệnh `erase_if` nên `&` an toàn 100%. |
| **4. Callback cất vào chốt / hẹn giờ chạy sau khi hàm tạo đã `return`** | Chạy muộn (*Deferred*) | **CẤM `[&local]` và CẤM `[ptrToLocal]`!** Chỉ chụp giá trị dữ liệu tự quản **`[bonus, tagString]`** và nhận đối tượng tác động qua **tham số hàm `(BioHealth& target)`**! |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Hàm dưới đây có an toàn không? Nếu không, chỉ sửa đúng dòng `[...]` thế nào để hết lỗi Lifetime ngay lập tức?
> ```cpp
> std::function<int(int)> BuildDamageScaler(int baseAdd) {
>     int bonusScale{3};
>     return [&baseAdd, &bonusScale](int raw) {
>         return (raw * bonusScale) + baseAdd;
>     };
> }
> ```
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> - **KHÔNG AN TOÀN (Undefined Behavior nghiêm trọng — `stack-use-after-return`)!** Cả tham số `baseAdd` lẫn biến cục bộ `bonusScale` đều nằm trên khung Stack của hàm `BuildDamageScaler` và **chết ngay khi hàm `return`**. Khi người nhận ở bên ngoài gọi Callback trả về, cả `&baseAdd` lẫn `&bonusScale` đều đọc vào vùng Stack đã hủy!
> - **Cách sửa chỉ 3 giây:** Đổi sang capture **giá trị** tường minh `return [baseAdd, bonusScale](int raw) { ... };` -> hai con số `int` được sao chép vào sống an toàn ngay trong bụng Callback!
> </details>

---

# CHẶNG 4 — PHẦN IV. TRƯỜNG HỢP BIÊN & 4 BẪY LAMBDA / CALLBACK KIỂM CHỨNG TRÊN GCC 13.3 & ADDRESSSANITIZER

Để thấy rõ trình biên dịch và công cụ Sanitizer bảo vệ anh trước các lỗi Lambda/Callback ra sao, em đã biên dịch và chạy trực tiếp 4 ca lỗi kinh điển dưới đây trên **GCC 13.3**.

---

### 13. Bẫy 1 — `AddressSanitizer: stack-use-after-return` Bắt Quả Tang Callback Chụp `[&ephemeralBonus]`!

Hãy xem một hàm trả về Callback nhưng lại sơ ý đặt dấu `&` trước biến cục bộ:

```cpp
std::function<int()> MakeDanglingCallbackBug() {
    int ephemeralBonus{42};
    // TỘI ÁC LIFETIME: Chụp tham chiếu [&ephemeralBonus] tới biến cục bộ sắp chết!
    return [&ephemeralBonus]() {
        return ephemeralBonus * 2;
    };
}

int main() {
    auto boom{MakeDanglingCallbackBug()};
    std::cout << boom() << "\n"; // Kích hoạt Callback sau khi hàm tạo đã thoát!
}
```

Ở bản build thường không có Sanitizer, dòng `boom()` có thể âm thầm in ra `84` (nếu ô Stack cũ chưa kịp bị ghi đè) hoặc in ra số rác `-14928172` làm anh mất cả ngày tìm bug! Nhưng khi bật `-fsanitize=address` kèm cờ `ASAN_OPTIONS=detect_stack_use_after_return=1`, hãy xem biên bản pháp y tuyệt đẹp mà AddressSanitizer xuất ra ngay tích tắc `boom()` được gọi:

```text
ERROR: AddressSanitizer: stack-use-after-return on address 0x7fef368000b0
READ of size 4 at 0x7fef368000b0 thread T0
    #0 in operator() verify_poa35_traps_and_ex.cpp:34
    #1 in __invoke_impl<int, MakeDanglingCallbackBug()::<lambda()>&> ...
    #4 in std::function<int ()>::operator()() const ...
    #5 in main verify_poa35_traps_and_ex.cpp:39

Address 0x7fef368000b0 is located in stack of thread T0 at offset 48 in frame
    #0 in MakeDanglingCallbackBug() verify_poa35_traps_and_ex.cpp:30
  This frame has 2 object(s):
    [48, 52) 'ephemeralBonus' (line 31) <== Memory access at offset 48 is inside this variable
```

Anh hãy nhìn hai chi tiết đắt giá trong biên bản thật trên:
1. Ở dòng `#0` và `#1`, trình biên dịch ghi rõ tên hàm đang chạy là **`operator()` của `MakeDanglingCallbackBug()::<lambda()>`** — bằng chứng 100% rằng Lambda chính là một `struct` có hàm `operator()` như ta đã học ở Mục 03!
2. Dòng cuối chỉ thẳng vào tử huyệt: **`'ephemeralBonus' (line 31) <== Memory access at offset 48 is inside this variable`** (*"Callback đang đọc 4 bytes của biến `ephemeralBonus` thuộc khung Stack của hàm `MakeDanglingCallbackBug` vốn đã chết sau khi `return`!"*).
- **Cách sửa triệt để:** Bỏ dấu `&`, đổi thành `[ephemeralBonus]()` để bản sao con số `42` nằm gọn bên trong chiếc hộp `boom`!

---

### 14. Bẫy 2 — Cố Sửa Biến Capture Theo Giá Trị `[count]` Gây Lỗi Biên Dịch `read-only variable`

Khi viết một Lambda chụp theo giá trị nhưng lại gõ `++count` bên trong thân hàm:

```cpp
void BadModifyValueCapture() {
    int count{0};
    auto fn = [count]() {
        ++count; // Cố tình tăng biến đã chụp theo giá trị!
    };
    fn();
}
```

Thông báo lỗi nguyên văn từ GCC 13.3:

```text
verify_poa35_traps_and_ex.cpp: In lambda function:
verify_poa35_traps_and_ex.cpp:11:11: error: increment of read-only variable 'count'
   11 |         ++count;
      |           ^~~~~
```

**Vì sao?** Vì phương thức gọi hàm của `struct` ẩn mặc định là `operator()() const` — biến thành viên bản sao `count_` bị khóa `const` để ngăn anh tưởng nhầm mình đang tăng biến `count` ở bên ngoài! Nếu thực sự muốn đếm ra biến `count` bên ngoài trong một thuật toán chạy ngay tại chỗ, hãy viết rõ `[&count]`.

---

### 15. Bẫy 3 — Gọi Hộp `std::function` Đang Rỗng Kích Hoạt `std::bad_function_call`

Khi một chốt sự kiện khai báo `std::function<void()> emptyCb{};` mà chưa ai gắn Lambda vào, nếu bấm cò gọi thẳng `emptyCb();`, chương trình lập tức ném ngoại lệ `std::bad_function_call` (kết quả chạy thực tế: `Caught empty std::function exception: bad_function_call`; và nếu không có `try/catch` hoặc trong môi trường tắt Exception thì chương trình `abort` sập ngay tại chỗ!).
- **Luật bất biến khi dùng `std::function`:** Mọi phương thức kích hoạt Callback (như `FirePulse` ở Lab 01 và `TriggerOnTarget` ở Lab 02) **phải luôn bắt đầu bằng chốt chặn `if (!callback_) { return false; }`**!

---

### 16. Bẫy 4 — Lambda Nhiều Nhánh `return` Khác Kiểu Nhau (`inconsistent types deduced`)

Khi Lambda chỉ có 1 dòng `return` (hoặc nhiều dòng `return` cùng trả về `bool`), trình biên dịch tự suy luận kiểu trả về dễ dàng. Nhưng nếu một nhánh trả về `double`, nhánh kia trả về `int`:

```cpp
auto calc = [](bool half, int x) {
    if (half) {
        return x * 0.5; // Kiểu double
    }
    return x;           // Kiểu int -> Mâu thuẫn!
};
```

GCC 13.3 báo lỗi rõ ràng:

```text
verify_poa35_traps_and_ex.cpp: In lambda function:
verify_poa35_traps_and_ex.cpp:23:16: error: inconsistent types 'double' and 'int' deduced for lambda return type
   23 |         return x;
      |                ^
```

**Cách sửa sạch gọn trong 3 giây:** Khai báo rõ đuôi kiểu trả về `-> double` ngay trước dấu `{`:
```cpp
auto calc = [](bool half, int x) -> double {
    if (half) {
        return x * 0.5;
    }
    return static_cast<double>(x);
};
```

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> Vì sao lỗi `stack-use-after-return` ở Bẫy 1 nhiều khi chạy thử bằng tay ở chế độ Debug/Release thông thường vẫn tình cờ in ra số đúng `84` mà không crash ngay, khiến người mới tưởng code mình an toàn?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> - Khi hàm `MakeDanglingCallbackBug()` vừa thoát ra, CPU chỉ mới lùi con trỏ đỉnh Stack xuống chứ chưa tốn công xóa trắng `4 bytes` cũ chứa số `42` trên RAM. Nếu chưa có hàm nào khác kịp ghi đè lên ô nhớ đó, lệnh đọc trái phép vẫn tình cờ vớt được con số `42` cũ ("bóng ma trên Stack")! Nhưng ngay khi giữa lúc tạo và lúc gọi có thêm vài lời gọi hàm gameplay khác đè lên Stack, con số đó biến thành rác hoặc làm nổ chương trình ngẫu nhiên — đúng bài học xương máu từ Bài 029: **"Chạy một lần chưa crash KHÔNG BAO GIỜ là bằng chứng code không có Undefined Behavior!"**
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB: HAI LAMBDA LỌC MẪU VẬT, ĐỐI CHIẾU CAPTURE & CHỐT CALLBACK AN TOÀN LIFETIME (16/16 PASS)

Toàn bộ mã nguồn của cả 2 bài Lab dưới đây là **100% Standard C++20 thuần túy**, đầy đủ từng dòng, biên dịch sạch với `-std=c++20 -Wall -Wextra -Wpedantic -Werror` và chạy kiểm chứng đầu ra khớp tuyệt đối trên cả **3 chế độ**:
1. **Debug (`-g`)**
2. **Release (`-O2 -DNDEBUG`)**
3. **ASan + UBSan + LSan + Kiểm tra Stack sau Return (`ASAN_OPTIONS=detect_leaks=1:detect_stack_use_after_return=1`)** — xác nhận `0` tham chiếu treo và `0` byte rò rỉ!

---

### 17. Lab 01 (1 File Độc Lập): Hai Lambda Lọc/Xóa Mẫu `Theiti`, Thực Nghiệm `[x]` vs `[&x]` & Callback Sống Qua Khỏi Scope Cục Bộ

#### Mã nguồn hoàn chỉnh: `poa35_lab1_lambda_captures_and_callback_lifetime.cpp`

```cpp
// poa35_lab1_lambda_captures_and_callback_lifetime.cpp
// Lab 01 - Bai 035: Hai Lambda loc/xoa mau vat tai cho, doi chieu Capture gia tri [x]
// vs Capture tham chieu [&x], va Callback chay muon an toan Lifetime!
#include <algorithm>
#include <functional>
#include <iostream>
#include <string>
#include <vector>

struct TheitiSample {
    std::string code{"TH-00"};
    int purityPercent{50};
    int massGrams{10};
    bool contaminated{false};
};

// Mot chot giu Callback don gian (KHONG dung framework phuc tap):
class SimplePulseTrigger {
public:
    using ActionCallback = std::function<void(int)>;

    void BindCallback(ActionCallback cb) {
        callback_ = std::move(cb);
    }

    bool FirePulse(int bonusPower) const {
        if (!callback_) { // Phong thu bat buoc: kiem tra std::function khac rong!
            return false;
        }
        callback_(bonusPower);
        return true;
    }

private:
    ActionCallback callback_{};
};

int main() {
    std::cout << "=== CANH 1: Hai Lambda tai cho de loc & loai bo mau vat (count_if & erase_if) ===\n";
    std::vector<TheitiSample> cargo{
        TheitiSample{"TH-Alpha", 85, 20, false},
        TheitiSample{"TH-Rot01", 30, 15, true},
        TheitiSample{"TH-Beta", 92, 35, false},
        TheitiSample{"TH-Low02", 45, 10, false}};

    const int minPurityRequired{80};

    // Lambda 1: Dem so mau vat tinh khiet >= minPurityRequired va KHONG bi nhiem ban
    // Capture gia tri [minPurityRequired] vi chi can 1 con so int gon nhe:
    const int highGradeCount{static_cast<int>(std::count_if(
        cargo.begin(),
        cargo.end(),
        [minPurityRequired](const TheitiSample& s) {
            return !s.contaminated && s.purityPercent >= minPurityRequired;
        }))};
    std::cout << "  So mau dat chuan (>= " << minPurityRequired << "%): "
              << highGradeCount << "\n";

    // Lambda 2: Xoa tat ca mau bi nhiem ban va CONG DON khoi luong bi tieu huy ra bien ngoai!
    // Capture tham chieu [&purgedGrams] AN TOAN 100% vi std::erase_if chay NGAY LAP TUC!
    int purgedGrams{0};
    const auto removedCount{std::erase_if(
        cargo,
        [&purgedGrams](const TheitiSample& s) {
            if (s.contaminated) {
                purgedGrams += s.massGrams;
                return true;
            }
            return false;
        })};
    std::cout << "  Da tieu huy " << removedCount << " mau nhiem ban ("
              << purgedGrams << "g), con lai " << cargo.size() << " mau.\n";

    std::cout << "\n=== CANH 2: Khac biet thoi diem giua Capture Gia Tri [x] vs Tham Chieu [&x] ===\n";
    int threshold{60};
    auto checkFrozenSnapshot = [threshold](int purity) {
        return purity >= threshold; // Giu BAN SAO threshold = 60 luc tao lambda!
    };
    auto checkLiveReference = [&threshold](int purity) {
        return purity >= threshold; // Bam theo BIEN GOC threshold o ben ngoai!
    };

    // Doi gia tri bien threshold SAU KHI hai lambda da duoc tao:
    threshold = 90;
    std::cout << "  Sau khi doi threshold=90, thu mau purity=75:\n";
    std::cout << "    checkFrozenSnapshot(75) [chup luc =60] -> "
              << (checkFrozenSnapshot(75) ? "DAT" : "TRUOT") << "\n";
    std::cout << "    checkLiveReference(75)  [tham chieu =90] -> "
              << (checkLiveReference(75) ? "DAT" : "TRUOT") << "\n";

    std::cout << "\n=== CANH 3: Callback chay SAU KHI bien cuc bo ban dau da het song ===\n";
    SimplePulseTrigger trigger{};
    std::cout << "  Goi FirePulse khi chua gan callback -> "
              << (trigger.FirePulse(5) ? "DA CHAY" : "BO QUA AN TOAN (false)") << "\n";

    {
        // Khoi scope tam thoi: tempNodeTag va baseHeal SE CHET ngay tai dau '}' ben duoi!
        std::string tempNodeTag{"NODE-DeepRoot-07"};
        int baseHeal{25};

        // AN TOAN: Capture GIA TRI [tempNodeTag, baseHeal] de Callback tu so huu ban sao rieng!
        // (Neu viet [&tempNodeTag, &baseHeal] o day se bi Dangling Reference ngay khi ra khoi '}'!)
        trigger.BindCallback([tempNodeTag, baseHeal](int bonusPower) {
            std::cout << "  [CALLBACK NO COI] Tram " << tempNodeTag
                      << " phat xung hoi phuc tong = " << (baseHeal + bonusPower) << " HP!\n";
        });
    } // <-- tempNodeTag va baseHeal tren Stack DA BI HUY tai day!

    // Callback chay MUON o ngoai scope van an toan 100% duoi AddressSanitizer:
    trigger.FirePulse(15);
    return 0;
}
```

---

### 18. Lệnh Biên Dịch & Kết Quả Thực Thi Đã Kiểm Chứng Của Lab 01

#### Lệnh biên dịch & chạy

```bash
# Trên Linux / macOS (GCC hoặc Clang):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 \
    poa35_lab1_lambda_captures_and_callback_lifetime.cpp -o poa35_lab1
./poa35_lab1

# Trên Windows (Visual Studio 2022 Developer Command Prompt):
cl /EHsc /std:c++20 /W4 /WX poa35_lab1_lambda_captures_and_callback_lifetime.cpp
poa35_lab1.exe
```

#### Kết quả chạy thực tế (đồng nhất 100% trên Debug, Release & ASan `detect_stack_use_after_return=1`)

```text
=== CANH 1: Hai Lambda tai cho de loc & loai bo mau vat (count_if & erase_if) ===
  So mau dat chuan (>= 80%): 2
  Da tieu huy 1 mau nhiem ban (15g), con lai 3 mau.

=== CANH 2: Khac biet thoi diem giua Capture Gia Tri [x] vs Tham Chieu [&x] ===
  Sau khi doi threshold=90, thu mau purity=75:
    checkFrozenSnapshot(75) [chup luc =60] -> DAT
    checkLiveReference(75)  [tham chieu =90] -> TRUOT

=== CANH 3: Callback chay SAU KHI bien cuc bo ban dau da het song ===
  Goi FirePulse khi chua gan callback -> BO QUA AN TOAN (false)
  [CALLBACK NO COI] Tram NODE-DeepRoot-07 phat xung hoi phuc tong = 40 HP!
```

---

### 19. Lab 02 (Project 5 File Chuẩn Công Nghiệp): Khoang Bào Tử `SporeCargoBay` & Chốt Phản Ứng Sinh Học `MyceliumPulseLatch`

Trong Lab 02, ta tách bạch rành mạch **2 mô hình sử dụng Lambda/Callback** trên 2 lớp thực tế của *Prototype of Devourer* (cả hai đều tuân thủ **Rule of Zero**):
1. **`SporeCargoBay` (Lambda chạy ngay tại chỗ — *Immediate*):** Dùng Lambda với `std::count_if` (`CountQualifiedItems`), `std::erase_if` cộng dồn khối lượng qua capture tham chiếu cục bộ (`PurgeUnfitItems`), `std::sort` hai tầng điều kiện (`SortByPurityDescThenLighter`), và Lambda cục bộ có tên (`CollectIdsAbovePurity`).
2. **`MyceliumPulseLatch` (Callback chạy muộn — *Deferred*, không cần framework riêng):** Giữ đúng 1 `std::function<void(BioHealth& target, int pulseStrength)>`, truyền mục tiêu `BioHealth&` ngay lúc kích hoạt thay vì giữ con trỏ treo, và trong `CA-11` kiểm chứng trực tiếp một Callback sinh ra từ khung Stack của hàm đã thoát (`MakeSafeHealingCallbackFromExpiredStack`) vẫn hồi máu chuẩn xác dưới sự giám sát gắt gao nhất của `detect_stack_use_after_return=1`!

```mermaid
classDiagram
    class SporeItem {
        +string itemId
        +int purityPercent
        +int massGrams
        +bool corrupted
    }
    class SporeCargoBay {
        -string bayCode_
        -vector~SporeItem~ items_
        +AddItem(id, purity, grams, corrupted) bool
        +CountQualifiedItems(minPurity) int
        +PurgeUnfitItems(minPurity, outPurgedGrams) int
        +SortByPurityDescThenLighter() void
        +CollectIdsAbovePurity(minPurity) vector~string~
    }
    class MyceliumPulseLatch {
        -string latchTag_
        -PulseHandler handler_
        -int triggeredCount_
        +SetPulseHandler(handler) void
        +ClearPulseHandler() void
        +HasPulseHandler() bool
        +TriggerOnTarget(target, pulseStrength) bool
    }
    SporeCargoBay *-- SporeItem : "items_ (Immediate Lambdas)"
    MyceliumPulseLatch ..> BioHealth : "TriggerOnTarget(BioHealth& target)"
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

#### File 3/5: `spore_filter_and_latch.h`

```cpp
#pragma once

#include <functional>
#include <string>
#include <vector>

#include "bio_health.h"

struct SporeItem {
    std::string itemId{"SPORE-00"};
    int purityPercent{50};
    int massGrams{10};
    bool corrupted{false};
};

// ============================================================================
// 1. KHO BAO TU CHIEN THUAT (SporeCargoBay - Rule of Zero)
//    Ung dung Lambda tai cho (Immediate Execution) voi STL:
//    std::count_if, std::erase_if (C++20) va std::sort.
// ============================================================================
class SporeCargoBay {
public:
    explicit SporeCargoBay(const std::string& bayCode);

    bool AddItem(const std::string& itemId, int purityPercent, int massGrams, bool corrupted);

    // Dung Lambda + std::count_if dem cac mau khong hong va co purity >= minPurity
    int CountQualifiedItems(int minPurity) const;

    // Dung Lambda + std::erase_if (C++20) loai bo mau hong HOAC purity < minPurity,
    // dong thoi cong don tong khoi luong da loai bo qua capture tham chieu cuc bo!
    int PurgeUnfitItems(int minPurity, int& outPurgedGrams);

    // Dung Lambda + std::sort sap xep giam dan theo purityPercent;
    // neu cung purityPercent thi uu tien mau NHE HON (massGrams nho hon) len truoc!
    void SortByPurityDescThenLighter();

    // Trich xuat danh sach ma itemId dat nguong purity >= minPurity
    std::vector<std::string> CollectIdsAbovePurity(int minPurity) const;

    int ItemCount() const;
    int TotalMassGrams() const;
    const SporeItem* PeekItemAt(int index) const;
    const std::string& BayCode() const;

private:
    std::string bayCode_{"BAY-00"};
    std::vector<SporeItem> items_{};
};

// ============================================================================
// 2. CHOT PHAN UNG XUNG SINH HOC DON GIAN (MyceliumPulseLatch - Rule of Zero)
//    Minh hoa Callback chay muon (Deferred Callback) ma KHONG dung framework rieng:
//    - Truyen BioHealth& truc tiep vao tham so luc kich hoat (khong bat callback
//      giu con tro/tham chieu treo toi BioHealth tu truoc!).
//    - Kiem tra rong an toan truoc khi goi, ho tro ClearCallback().
// ============================================================================
class MyceliumPulseLatch {
public:
    using PulseHandler = std::function<void(BioHealth& target, int pulseStrength)>;

    explicit MyceliumPulseLatch(const std::string& latchTag);

    void SetPulseHandler(PulseHandler handler);
    void ClearPulseHandler();
    bool HasPulseHandler() const;

    // Kich hoat callback tren 'target' neu target con song, pulseStrength > 0 va da co handler
    bool TriggerOnTarget(BioHealth& target, int pulseStrength);

    int TriggeredCount() const;
    const std::string& LatchTag() const;

private:
    std::string latchTag_{"LATCH-00"};
    PulseHandler handler_{};
    int triggeredCount_{0};
};
```

#### File 4/5: `spore_filter_and_latch.cpp`

```cpp
#include "spore_filter_and_latch.h"

#include <algorithm>
#include <cstddef>
#include <utility>

SporeCargoBay::SporeCargoBay(const std::string& bayCode)
    : bayCode_{bayCode.empty() ? std::string{"BAY-00"} : bayCode} {
}

bool SporeCargoBay::AddItem(
    const std::string& itemId,
    int purityPercent,
    int massGrams,
    bool corrupted) {
    if (itemId.empty() || massGrams <= 0) {
        return false;
    }
    const int clampedPurity{std::clamp(purityPercent, 0, 100)};
    items_.push_back(SporeItem{itemId, clampedPurity, massGrams, corrupted});
    return true;
}

int SporeCargoBay::CountQualifiedItems(int minPurity) const {
    const int cleanMin{std::clamp(minPurity, 0, 100)};
    // Capture gia tri [cleanMin] tuong minh, khong dung [=] hay [&] bua bai:
    const auto matched{std::count_if(
        items_.begin(),
        items_.end(),
        [cleanMin](const SporeItem& item) {
            return !item.corrupted && item.purityPercent >= cleanMin;
        })};
    return static_cast<int>(matched);
}

int SporeCargoBay::PurgeUnfitItems(int minPurity, int& outPurgedGrams) {
    const int cleanMin{std::clamp(minPurity, 0, 100)};
    int accumulatedGrams{0};

    // Lambda chay DONG BO NGAY LAP TUC ben trong std::erase_if,
    // nen capture [cleanMin, &accumulatedGrams] an toan 100% Lifetime!
    const auto erasedCount{std::erase_if(
        items_,
        [cleanMin, &accumulatedGrams](const SporeItem& item) {
            const bool unfit{item.corrupted || item.purityPercent < cleanMin};
            if (unfit) {
                accumulatedGrams += item.massGrams;
            }
            return unfit;
        })};

    outPurgedGrams = accumulatedGrams;
    return static_cast<int>(erasedCount);
}

void SporeCargoBay::SortByPurityDescThenLighter() {
    // Lambda so sanh 2 phan tu cho std::sort (0 capture -> [] rong, cuc nhe!):
    std::sort(
        items_.begin(),
        items_.end(),
        [](const SporeItem& lhs, const SporeItem& rhs) {
            if (lhs.purityPercent != rhs.purityPercent) {
                return lhs.purityPercent > rhs.purityPercent;
            }
            return lhs.massGrams < rhs.massGrams;
        });
}

std::vector<std::string> SporeCargoBay::CollectIdsAbovePurity(int minPurity) const {
    const int cleanMin{std::clamp(minPurity, 0, 100)};
    std::vector<std::string> result{};

    auto isEligible = [cleanMin](const SporeItem& item) {
        return !item.corrupted && item.purityPercent >= cleanMin;
    };

    for (const auto& item : items_) {
        if (isEligible(item)) {
            result.push_back(item.itemId);
        }
    }
    return result;
}

int SporeCargoBay::ItemCount() const {
    return static_cast<int>(items_.size());
}

int SporeCargoBay::TotalMassGrams() const {
    int sum{0};
    for (const auto& item : items_) {
        sum += item.massGrams;
    }
    return sum;
}

const SporeItem* SporeCargoBay::PeekItemAt(int index) const {
    if (index < 0 || index >= ItemCount()) {
        return nullptr;
    }
    return &items_[static_cast<std::size_t>(index)];
}

const std::string& SporeCargoBay::BayCode() const {
    return bayCode_;
}

MyceliumPulseLatch::MyceliumPulseLatch(const std::string& latchTag)
    : latchTag_{latchTag.empty() ? std::string{"LATCH-00"} : latchTag} {
}

void MyceliumPulseLatch::SetPulseHandler(PulseHandler handler) {
    handler_ = std::move(handler);
}

void MyceliumPulseLatch::ClearPulseHandler() {
    handler_ = nullptr;
}

bool MyceliumPulseLatch::HasPulseHandler() const {
    return static_cast<bool>(handler_);
}

bool MyceliumPulseLatch::TriggerOnTarget(BioHealth& target, int pulseStrength) {
    if (!handler_ || pulseStrength <= 0 || !target.IsAlive()) {
        return false;
    }
    handler_(target, pulseStrength);
    ++triggeredCount_;
    return true;
}

int MyceliumPulseLatch::TriggeredCount() const {
    return triggeredCount_;
}

const std::string& MyceliumPulseLatch::LatchTag() const {
    return latchTag_;
}
```

#### File 5/5: `lambda_callback_test_suite.cpp`

```cpp
#include "bio_health.h"
#include "spore_filter_and_latch.h"

#include <iostream>
#include <string>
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

// Helper tao callback o mot ham RIENG BIET (stack frame se bi huy hoan toan sau khi return!):
// Neu dung [&] o day thi ASan detect_stack_use_after_return se bat chet ngay lap tuc!
// Nho capture GIA TRI [flatBonus, multiplier], callback song doc lap va an toan 100%!
MyceliumPulseLatch::PulseHandler MakeSafeHealingCallbackFromExpiredStack(
    int flatBonus,
    int multiplier) {
    const std::string localRecipeNote{"RECIPE-SafeValueCapture-LongHeapString-035"};
    return [flatBonus, multiplier, localRecipeNote](BioHealth& target, int pulseStrength) {
        if (!localRecipeNote.empty()) {
            const int totalHeal{(pulseStrength * multiplier) + flatBonus};
            target.RegenerateOnMycelium(totalHeal);
        }
    };
}

int main() {
    std::cout << "=== POA35 LAB 02: BO KIEM THU 16 CA LAMBDA, CAPTURE & CALLBACK LIFETIME ===\n";
    TestSummary summary{};

    // CA-01: SporeCargoBay chan mau rong/khoi luong <= 0 va clamp purity ve [0, 100]
    {
        SporeCargoBay bay{"BAY-Alpha"};
        const bool bad1{bay.AddItem("", 80, 10, false)};
        const bool bad2{bay.AddItem("SP-X", 80, 0, false)};
        const bool ok1{bay.AddItem("SP-Low", -10, 15, false)};
        const bool ok2{bay.AddItem("SP-High", 130, 25, false)};
        VerifyCase(
            summary,
            "CA-01",
            "SporeCargoBay chan du lieu sai va clamp purity ve [0, 100] (0% va 100%)",
            !bad1 && !bad2 && ok1 && ok2
                && bay.PeekItemAt(0)->purityPercent == 0
                && bay.PeekItemAt(1)->purityPercent == 100
                && bay.TotalMassGrams() == 40);
    }

    // CA-02: CountQualifiedItems dung Lambda + std::count_if loai tru mau corrupted va < minPurity
    {
        SporeCargoBay bay{"BAY-Count"};
        bay.AddItem("SP-1", 85, 10, false); // Dat
        bay.AddItem("SP-2", 95, 20, true);  // Bi hong (corrupted) -> loai!
        bay.AddItem("SP-3", 70, 15, false); // < 80 -> loai!
        bay.AddItem("SP-4", 80, 12, false); // Dat (== 80)
        VerifyCase(
            summary,
            "CA-02",
            "CountQualifiedItems(80) dem dung 2 mau dat chuan (bo qua mau corrupted du 95%)",
            bay.CountQualifiedItems(80) == 2);
    }

    // CA-03: PurgeUnfitItems dung Lambda + std::erase_if xoa mau hong/kem va cong don khoi luong
    {
        SporeCargoBay bay{"BAY-Purge"};
        bay.AddItem("SP-Good1", 85, 20, false);
        bay.AddItem("SP-Rot", 90, 15, true);
        bay.AddItem("SP-Weak", 40, 25, false);
        bay.AddItem("SP-Good2", 92, 30, false);

        int purgedGrams{-1};
        const int erased{bay.PurgeUnfitItems(75, purgedGrams)};
        VerifyCase(
            summary,
            "CA-03",
            "PurgeUnfitItems(75) xoa dung 2 mau, cong don purgedGrams=40g, giu lai 2 mau (50g)",
            erased == 2
                && purgedGrams == 40
                && bay.ItemCount() == 2
                && bay.TotalMassGrams() == 50);
    }

    // CA-04: PurgeUnfitItems khi tat ca mau deu dat chuan -> xoa 0, outPurgedGrams = 0
    {
        SporeCargoBay bay{"BAY-Clean"};
        bay.AddItem("SP-A", 88, 10, false);
        int purgedGrams{999}; // Gia tri cu phai duoc ghi de ve 0!
        const int erased{bay.PurgeUnfitItems(80, purgedGrams)};
        VerifyCase(
            summary,
            "CA-04",
            "PurgeUnfitItems khi khong co mau hong ghi de outPurgedGrams ve 0 va xoa 0 mau",
            erased == 0 && purgedGrams == 0 && bay.ItemCount() == 1);
    }

    // CA-05: SortByPurityDescThenLighter dung Lambda 0-capture sap xep dung ca tie-breaker
    {
        SporeCargoBay bay{"BAY-Sort"};
        bay.AddItem("SP-Mid", 80, 30, false);
        bay.AddItem("SP-TopHeavy", 95, 40, false);
        bay.AddItem("SP-TopLight", 95, 12, false); // Cung 95% nhung nhe hon -> dung dau!
        bay.AddItem("SP-Low", 60, 10, false);

        bay.SortByPurityDescThenLighter();
        VerifyCase(
            summary,
            "CA-05",
            "SortByPurityDescThenLighter xep dung thu tu: SP-TopLight -> SP-TopHeavy -> SP-Mid -> SP-Low",
            bay.PeekItemAt(0)->itemId == "SP-TopLight"
                && bay.PeekItemAt(1)->itemId == "SP-TopHeavy"
                && bay.PeekItemAt(2)->itemId == "SP-Mid"
                && bay.PeekItemAt(3)->itemId == "SP-Low");
    }

    // CA-06: CollectIdsAbovePurity dung local named lambda loc dung danh sach ID
    {
        SporeCargoBay bay{"BAY-Collect"};
        bay.AddItem("ID-1", 50, 10, false);
        bay.AddItem("ID-2", 90, 10, false);
        bay.AddItem("ID-3", 95, 10, true); // corrupted -> khong lay
        bay.AddItem("ID-4", 85, 10, false);

        const std::vector<std::string> ids{bay.CollectIdsAbovePurity(85)};
        VerifyCase(
            summary,
            "CA-06",
            "CollectIdsAbovePurity(85) tra ve dung 2 ma ['ID-2', 'ID-4']",
            ids.size() == 2 && ids[0] == "ID-2" && ids[1] == "ID-4");
    }

    // CA-07: PeekItemAt kiem bien am va vuot kich thuoc an toan
    {
        SporeCargoBay bay{"BAY-Bounds"};
        bay.AddItem("ID-0", 70, 10, false);
        VerifyCase(
            summary,
            "CA-07",
            "PeekItemAt(-1) va PeekItemAt(1) tra nullptr an toan",
            bay.PeekItemAt(-1) == nullptr
                && bay.PeekItemAt(1) == nullptr
                && bay.PeekItemAt(0) != nullptr);
    }

    // CA-08: Chung minh co hoc Capture Gia Tri [limit] giu ban sao doc lap khi bien ngoai thay doi
    {
        int limit{50};
        auto checkByValue = [limit](int v) { return v >= limit; };
        limit = 95; // Thay doi bien ngoai SAU khi tao lambda!
        VerifyCase(
            summary,
            "CA-08",
            "Lambda capture gia tri [limit] giu nguyen ban sao 50 bat chap limit ngoai doi sang 95",
            checkByValue(60) && !checkByValue(40));
    }

    // CA-09: Chung minh co hoc Capture Tham Chieu [&limit] phan anh ngay gia tri moi cua bien ngoai
    {
        int limit{50};
        auto checkByRef = [&limit](int v) { return v >= limit; };
        limit = 95;
        VerifyCase(
            summary,
            "CA-09",
            "Lambda capture tham chieu [&limit] doc ngay gia tri moi 95 cua bien ngoai",
            !checkByRef(60) && checkByRef(95));
    }

    // CA-10: MyceliumPulseLatch chua gan callback -> TriggerOnTarget tra false an toan (khong bad_function_call!)
    {
        MyceliumPulseLatch latch{"LATCH-Empty"};
        BioHealth duplio{"DUP-01", 100, 50, 20, 20};
        const bool fired{latch.TriggerOnTarget(duplio, 15)};
        VerifyCase(
            summary,
            "CA-10",
            "MyceliumPulseLatch khi chua co callback tu choi TriggerOnTarget an toan (0 crash)",
            !latch.HasPulseHandler()
                && !fired
                && latch.TriggeredCount() == 0
                && duplio.CurrentHp() == 50);
    }

    // CA-11: Callback tao tu ham da thoat (expired stack frame) chay an toan nho Capture Gia Tri!
    {
        MyceliumPulseLatch latch{"LATCH-SafeDeferred"};
        latch.SetPulseHandler(MakeSafeHealingCallbackFromExpiredStack(5, 2));

        BioHealth wounded{"DUP-Wounded", 100, 40, 10, 10};
        // pulseStrength = 10 -> totalHeal = (10 * 2) + 5 = 25 -> HP tu 40 len 65!
        const bool fired{latch.TriggerOnTarget(wounded, 10)};
        VerifyCase(
            summary,
            "CA-11",
            "Callback chay muon sau khi ham tao da thoat van hoi dung +25 HP (40 -> 65 HP, 0 UB duoi ASan)",
            latch.HasPulseHandler()
                && fired
                && wounded.CurrentHp() == 65
                && latch.TriggeredCount() == 1);
    }

    // CA-12: Cung 1 Latch kich hoat duoc tren nhieu doi tuong BioHealth khac nhau nho truyen tham so!
    {
        MyceliumPulseLatch latch{"LATCH-MultiTarget"};
        latch.SetPulseHandler(MakeSafeHealingCallbackFromExpiredStack(0, 1));

        BioHealth dupA{"DUP-A", 100, 50, 0, 0};
        BioHealth dupB{"DUP-B", 120, 70, 0, 0};
        latch.TriggerOnTarget(dupA, 20); // 50 -> 70
        latch.TriggerOnTarget(dupB, 30); // 70 -> 100

        VerifyCase(
            summary,
            "CA-12",
            "Truyen BioHealth& qua tham so callback giup 1 Latch phuc vu nhieu Duplio ma khong giu pointer treo",
            dupA.CurrentHp() == 70
                && dupB.CurrentHp() == 100
                && latch.TriggeredCount() == 2);
    }

    // CA-13: TriggerOnTarget tu choi pulseStrength <= 0 hoac muc tieu da tu tran (0 HP)
    {
        MyceliumPulseLatch latch{"LATCH-Guard"};
        latch.SetPulseHandler(MakeSafeHealingCallbackFromExpiredStack(10, 1));

        BioHealth alive{"DUP-Alive", 100, 60, 0, 0};
        BioHealth fallen{"DUP-Fallen", 50, 50, 0, 0};
        fallen.ApplyDamage(50); // 0 HP

        const bool badZero{latch.TriggerOnTarget(alive, 0)};
        const bool badDead{latch.TriggerOnTarget(fallen, 20)};
        VerifyCase(
            summary,
            "CA-13",
            "TriggerOnTarget chan xung <= 0 va muc tieu 0 HP, TriggeredCount giu nguyen 0",
            !badZero && !badDead && latch.TriggeredCount() == 0 && alive.CurrentHp() == 60);
    }

    // CA-14: ClearPulseHandler go bo callback an toan, dua HasPulseHandler() ve false
    {
        MyceliumPulseLatch latch{"LATCH-Clear"};
        latch.SetPulseHandler([](BioHealth& target, int strength) {
            target.RegenerateOnMycelium(strength);
        });
        const bool hadBefore{latch.HasPulseHandler()};
        latch.ClearPulseHandler();

        BioHealth dup{"DUP-Test", 100, 50, 0, 0};
        const bool firedAfter{latch.TriggerOnTarget(dup, 20)};
        VerifyCase(
            summary,
            "CA-14",
            "ClearPulseHandler dua HasPulseHandler ve false va ngan TriggerOnTarget chay tiep",
            hadBefore && !latch.HasPulseHandler() && !firedAfter && dup.CurrentHp() == 50);
    }

    // CA-15: Thay the callback moi (hoi mau -> gay sat thuong doc) va ghi log dem qua tham chieu song lau hon!
    {
        int sessionAuditTotal{0}; // song BAO TRUM (lau hon) latch!
        {
            MyceliumPulseLatch latch{"LATCH-Scoped"};
            latch.SetPulseHandler([&sessionAuditTotal](BioHealth& target, int acidPulse) {
                const DamageReport rep{target.ApplyDamage(acidPulse)};
                sessionAuditTotal += rep.hpLost;
            });

            BioHealth invaderScout{"INV-Scout", 100, 100, 10, 10};
            latch.TriggerOnTarget(invaderScout, 35); // 10 vao shield, 25 vao HP!
        } // latch bi huy TRƯỚC sessionAuditTotal -> [&sessionAuditTotal] hop le 100%!

        VerifyCase(
            summary,
            "CA-15",
            "Capture [&sessionAuditTotal] an toan khi bien duoc tham chieu song BAO TRUM doi tuong giu callback",
            sessionAuditTotal == 25);
    }

    // CA-16: Rule of Zero tren MyceliumPulseLatch: std::move chuyen nguyen callback sang Latch moi!
    {
        MyceliumPulseLatch oldLatch{"LATCH-Old"};
        oldLatch.SetPulseHandler([](BioHealth& target, int strength) {
            target.RegenerateOnMycelium(strength);
        });

        MyceliumPulseLatch movedLatch{std::move(oldLatch)};
        BioHealth dup{"DUP-MoveLatch", 100, 45, 0, 0};
        const bool ok{movedLatch.TriggerOnTarget(dup, 15)};
        VerifyCase(
            summary,
            "CA-16",
            "MyceliumPulseLatch (Rule of Zero) di chuyen std::function sang movedLatch hoat dong chinh xac",
            ok && dup.CurrentHp() == 60);
    }

    std::cout << "----------------------------------------------------------------------\n";
    std::cout << "KET QUA: " << summary.passed << "/"
              << (summary.passed + summary.failed) << " PASS\n";
    return (summary.failed == 0) ? 0 : 1;
}
```

---

### 20. Lệnh Biên Dịch & Kết Quả Thực Thi 16/16 PASS Của Lab 02

#### Lệnh biên dịch & chạy 3 chế độ (kèm `detect_stack_use_after_return=1`)

```bash
# 1. Chế độ Release chuẩn C++20 nghiêm ngặt:
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 -DNDEBUG \
    bio_health.cpp spore_filter_and_latch.cpp lambda_callback_test_suite.cpp -o poa35_lab2_rel
./poa35_lab2_rel

# 2. Chế độ AddressSanitizer bật kiểm tra Stack sau khi hàm Return:
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -O1 \
    -fsanitize=address,undefined -fno-omit-frame-pointer -D_GLIBCXX_ASSERTIONS \
    bio_health.cpp spore_filter_and_latch.cpp lambda_callback_test_suite.cpp -o poa35_lab2_san
ASAN_OPTIONS=detect_leaks=1:detect_stack_use_after_return=1 ./poa35_lab2_san

# 3. Trên Windows (Visual Studio 2022 Developer Command Prompt):
cl /EHsc /std:c++20 /W4 /WX bio_health.cpp spore_filter_and_latch.cpp lambda_callback_test_suite.cpp /Fe:poa35_lab2.exe
poa35_lab2.exe
```

#### Kết quả chạy thực tế (đồng nhất 100% trên Debug, Release & ASan)

```text
=== POA35 LAB 02: BO KIEM THU 16 CA LAMBDA, CAPTURE & CALLBACK LIFETIME ===
  [PASS] CA-01: SporeCargoBay chan du lieu sai va clamp purity ve [0, 100] (0% va 100%)
  [PASS] CA-02: CountQualifiedItems(80) dem dung 2 mau dat chuan (bo qua mau corrupted du 95%)
  [PASS] CA-03: PurgeUnfitItems(75) xoa dung 2 mau, cong don purgedGrams=40g, giu lai 2 mau (50g)
  [PASS] CA-04: PurgeUnfitItems khi khong co mau hong ghi de outPurgedGrams ve 0 va xoa 0 mau
  [PASS] CA-05: SortByPurityDescThenLighter xep dung thu tu: SP-TopLight -> SP-TopHeavy -> SP-Mid -> SP-Low
  [PASS] CA-06: CollectIdsAbovePurity(85) tra ve dung 2 ma ['ID-2', 'ID-4']
  [PASS] CA-07: PeekItemAt(-1) va PeekItemAt(1) tra nullptr an toan
  [PASS] CA-08: Lambda capture gia tri [limit] giu nguyen ban sao 50 bat chap limit ngoai doi sang 95
  [PASS] CA-09: Lambda capture tham chieu [&limit] doc ngay gia tri moi 95 cua bien ngoai
  [PASS] CA-10: MyceliumPulseLatch khi chua co callback tu choi TriggerOnTarget an toan (0 crash)
  [PASS] CA-11: Callback chay muon sau khi ham tao da thoat van hoi dung +25 HP (40 -> 65 HP, 0 UB duoi ASan)
  [PASS] CA-12: Truyen BioHealth& qua tham so callback giup 1 Latch phuc vu nhieu Duplio ma khong giu pointer treo
  [PASS] CA-13: TriggerOnTarget chan xung <= 0 va muc tieu 0 HP, TriggeredCount giu nguyen 0
  [PASS] CA-14: ClearPulseHandler dua HasPulseHandler ve false va ngan TriggerOnTarget chay tiep
  [PASS] CA-15: Capture [&sessionAuditTotal] an toan khi bien duoc tham chieu song BAO TRUM doi tuong giu callback
  [PASS] CA-16: MyceliumPulseLatch (Rule of Zero) di chuyen std::function sang movedLatch hoat dong chinh xac
----------------------------------------------------------------------
KET QUA: 16/16 PASS
```

---

# CHẶNG 6 — PHẦN VI & VII. QUY TRÌNH LÀM VIỆC VỚI AI, 8 BÀI TẬP THỰC CHIẾN & CHECKLIST NGHIỆM THU BÀI 035

### 21. Quy Trình Phối Hợp Cùng AI Ở Bài 035: Kiểm Toán Nguồn Dữ Liệu & Vòng Đời Capture

Đúng với yêu cầu thực hành của Bài 035 (*"AI cung cấp hai lambda cho lọc item và một callback minh họa; anh đọc dữ liệu được giữ, sửa capture không an toàn; chưa cần framework callback riêng"*), mỗi khi AI viết cho anh một đoạn code có Lambda hoặc đăng ký Callback (và sau này là Timer/Delegate trong Unreal Engine 5!), anh hãy dùng mẫu kiểm toán 4 câu hỏi sau:

```text
Anh đang kiểm tra đoạn Lambda / Callback này theo chuẩn C++20 Bài 035 POA96 (không dựng framework riêng):
[Dán đoạn code chứa Lambda hoặc Callback vào đây]

Hãy phân tích rõ ràng theo đúng 4 câu hỏi:
1. Từng biến dùng bên trong thân Lambda đến từ đâu: qua tham số `(...)` mỗi lần gọi, hay nằm trong bụng Closure qua cửa chụp `[...]`?
2. Nếu có dùng `[=]` hoặc `[&]`, hãy viết tách tường minh thành danh sách đích danh từng biến (đặc biệt cảnh báo nếu `[=]` đang lén chụp con trỏ `this`).
3. Lambda này chạy đồng bộ ngay lập tức (Immediate) hay được cất giữ để chạy muộn về sau (Deferred Callback)?
4. Đối chiếu thời điểm hủy của mọi biến được chụp theo tham chiếu `[&x]` hoặc con trỏ `[ptr]` với thời điểm Callback có thể kích hoạt; đề xuất bản sửa tối giản an toàn 100% Lifetime và có kiểm tra `std::function` rỗng trước khi gọi.
```

---

### 22. Tám Bài Tập Tự Luyện Thực Chiến (`Bài A – Bài H`)

---

#### Bài A (Truy vết mô hình `struct` ẩn trên Stack với Capture hỗn hợp `[factor, &acc]`)
Cho đoạn code đã chạy kiểm chứng thực tế sau:

```cpp
int factor{3};
int acc{0};
auto step = [factor, &acc](int v) {
    acc += v * factor;
    return acc;
};
factor = 100;
const int r1{step(4)};
const int r2{step(2)};
std::cout << "r1=" << r1 << " r2=" << r2 << " acc=" << acc
          << " factor=" << factor << "\n";
```

1. Hãy viết ra `struct` ẩn tương đương mà trình biên dịch đúc ra cho biến `step`.
2. Xác định chính xác dòng chữ in ra màn hình!

<details>
<summary>👉 Bấm để xem lời giải kiểm chứng Bài A</summary>

1. **`struct` ẩn tương đương trên Stack:**
   ```cpp
   struct __StepClosure {
       int factor_; // Ban sao gia tri = 3 ngay luc khoi tao!
       int& acc_;   // Tham chieu tro thang ve bien acc o ben ngoai!

       int operator()(int v) const {
           acc_ += v * factor_;
           return acc_;
       }
   };
   ```
2. **Truy vết từng dòng:**
   - Lúc tạo `step`: `step.factor_` nhận bản sao `3`; `step.acc_` bám vào `acc` (`0`).
   - Dòng `factor = 100;` chỉ đổi biến `factor` bên ngoài lên `100`, **không đụng tới `step.factor_` (`3`)**!
   - Gọi `step(4)`: `acc += 4 * 3` -> `acc` tăng lên `12` -> `r1 = 12`.
   - Gọi `step(2)`: `acc += 2 * 3` -> `acc` tăng từ `12` lên `18` -> `r2 = 18`.
   - Kết quả kiểm chứng in ra: **`r1=12 r2=18 acc=18 factor=100`**.
</details>

---

#### Bài B (Phẫu thuật Callback không an toàn do AI viết bằng `[&]`)
AI viết hàm cấu hình chốt cảnh báo đèn pha `Invader` như sau:

```cpp
void ConfigureSpotlightAlarm(SimplePulseTrigger& alarmLatch, const std::string& zoneCode) {
    std::string prefix{"[INVADER-SPOTLIGHT] Zone=" + zoneCode};
    int basePenalty{10};

    alarmLatch.BindCallback([&](int extraDanger) {
        std::cout << prefix << " | Danger=" << (basePenalty + extraDanger) << "\n";
    });
}
```

Sau khi `ConfigureSpotlightAlarm` chạy xong và thoát ra, `main()` mới gọi `alarmLatch.FirePulse(25);`.
1. Chỉ ra **chính xác những biến nào** bị biến thành *Dangling Reference* ngay khi `ConfigureSpotlightAlarm` kết thúc!
2. Sửa lại hàm trên cho an toàn 100% dưới AddressSanitizer `detect_stack_use_after_return=1`!

<details>
<summary>👉 Bấm để xem lời giải Bài B</summary>

1. Vì AI viết gom bừa **`[&]`**, cả hai biến cục bộ **`prefix`** (`std::string` quản lý mảng chữ trên Heap) lẫn **`basePenalty`** (`int`) đều bị chụp theo **tham chiếu**. Ngay khi `ConfigureSpotlightAlarm` chạy qua dấu `}` cuối hàm:
   - Destructor của `prefix` chạy giải phóng bộ đệm chuỗi!
   - Khung Stack chứa `prefix` và `basePenalty` bị thu hồi!
   - Khi `alarmLatch.FirePulse(25)` nổ còi ở `main()`, Callback đọc thẳng vào xác chết của `prefix` và `basePenalty`!
2. **Bản sửa chuẩn C++20 (liệt kê đích danh capture theo giá trị + có thể `std::move(prefix)` vào capture!):**
   ```cpp
   void ConfigureSpotlightAlarm(SimplePulseTrigger& alarmLatch, const std::string& zoneCode) {
       std::string prefix{"[INVADER-SPOTLIGHT] Zone=" + zoneCode};
       int basePenalty{10};

       alarmLatch.BindCallback([prefix, basePenalty](int extraDanger) {
           std::cout << prefix << " | Danger=" << (basePenalty + extraDanger) << "\n";
       });
   }
   ```
   *(Mẹo nâng cao nối từ Bài 033: Trong C++14/20 anh thậm chí có thể viết `[savedPrefix = std::move(prefix), basePenalty]` để sang tên luôn mảng Heap của `prefix` vào bụng Callback với `0` byte sao chép chuỗi mà vẫn an toàn 100% Lifetime!)*
</details>

---

#### Bài C (Bẫy chụp con trỏ `[unitPtr]` hoặc `[=]` bên trong Method của Class)
Một học viên đọc quy tắc *"Callback chạy muộn hãy dùng capture giá trị"* nên viết đoạn code sau và tin chắc `100%` không thể có Dangling Reference:

```cpp
void BindDelayedShieldBoost(SimplePulseTrigger& trigger) {
    auto tempUnit{std::make_unique<BioHealth>("DUP-Scout", 100, 20)};
    BioHealth* rawPtr{tempUnit.get()};

    // Học viên nghĩ: "Mình chụp [rawPtr] theo GIÁ TRỊ, không có dấu '&' nào cả!"
    trigger.BindCallback([rawPtr](int boost) {
        rawPtr->RegenerateOnMycelium(boost);
    });
} // <-- tempUnit hết phạm vi tại đây!
```

Hãy giải thích vì sao dù không có một dấu `&` nào trong `[rawPtr]`, khi `trigger.FirePulse(15)` chạy ở bên ngoài vẫn gây lỗi nghiêm trọng **Heap-Use-After-Free**!

<details>
<summary>👉 Bấm để xem lời giải Bài C</summary>

- Chụp `[rawPtr]` theo giá trị chỉ sao chép **con số địa chỉ `8 bytes`** lưu trong biến `rawPtr` vào bụng Callback, hoàn toàn **không sao chép đối tượng `BioHealth`** và cũng **không giữ quyền sở hữu**!
- Chủ sở hữu thật sự của đối tượng `BioHealth` là chiếc sổ đỏ `tempUnit` (`std::unique_ptr<BioHealth>`). Ngay tại dấu `}` cuối hàm `BindDelayedShieldBoost`, Destructor của `tempUnit` tự động gọi `delete`, phá hủy đối tượng `BioHealth` trên Heap!
- Lúc `trigger.FirePulse(15)` chạy sau đó, `rawPtr->RegenerateOnMycelium(boost)` chọc thẳng vào vùng Heap đã bị `delete` (**Heap-Use-After-Free**)!
- **Bài học cốt tử:** Capture giá trị chỉ bảo vệ được dữ liệu khi thứ được chụp **tự sở hữu giá trị của nó** (`int`, `std::string`, `SporeItem`...), hoặc hãy thiết kế Callback nhận `BioHealth& target` qua **tham số lúc kích hoạt** như `MyceliumPulseLatch` ở Lab 02!
</details>

---

#### Bài D (Viết 2 Lambda lọc và sắp xếp kho mẫu vật theo yêu cầu nghiệp vụ)
Cho `std::vector<SporeItem> items` (với `struct SporeItem { std::string itemId; int purityPercent; int massGrams; bool corrupted; };`).
Hãy viết 2 đoạn code ngắn chuẩn C++20:
1. Dùng `std::erase_if` xóa tất cả các mẫu có `massGrams > maxAllowedGrams` **hoặc** `corrupted == true`, đồng thời đếm xem có tổng cộng bao nhiêu mẫu bị xóa vì lý do **quá nặng** (không bị hỏng nhưng vượt `maxAllowedGrams`) vào biến cục bộ `int overweightRemoved{0};`.
2. Dùng `std::sort` sắp xếp các mẫu còn lại theo **khối lượng tăng dần** (`massGrams` nhỏ đứng trước); nếu khối lượng bằng nhau thì mẫu có **`purityPercent` cao hơn đứng trước**.

<details>
<summary>👉 Bấm để xem lời giải chuẩn C++20 Bài D</summary>

```cpp
// 1. Xóa bằng std::erase_if (chạy đồng bộ ngay tại chỗ -> capture [&overweightRemoved] an toàn 100%):
int overweightRemoved{0};
std::erase_if(
    items,
    [maxAllowedGrams, &overweightRemoved](const SporeItem& item) {
        if (item.corrupted) {
            return true;
        }
        if (item.massGrams > maxAllowedGrams) {
            ++overweightRemoved;
            return true;
        }
        return false;
    });

// 2. Sắp xếp bằng std::sort với Lambda không cần capture []:
std::sort(
    items.begin(),
    items.end(),
    [](const SporeItem& lhs, const SporeItem& rhs) {
        if (lhs.massGrams != rhs.massGrams) {
            return lhs.massGrams < rhs.massGrams; // Nhẹ hơn đứng trước
        }
        return lhs.purityPercent > rhs.purityPercent; // Cùng cân nặng -> tinh khiết hơn đứng trước
    });
```
</details>

---

#### Bài E (Phân biệt lỗi `mutable` đánh lừa người đọc)
Một đồng đội viết đoạn code đếm mẫu vật tinh khiết cao và thắc mắc: *"Tại sao mình đã thêm chữ `mutable` cho hết lỗi biên dịch rồi mà cuối cùng in `highCount` ra vẫn bằng `0`?!"*

```cpp
int highCount{0};
for (const auto& item : cargo) {
    auto tryCount = [highCount](const SporeItem& s) mutable {
        if (s.purityPercent >= 80) {
            ++highCount;
        }
    };
    tryCount(item);
}
std::cout << "Ket qua: " << highCount << "\n"; // In ra 0?!
```

Hãy giải thích tận gốc bộ nhớ vì sao `highCount` ở ngoài vẫn bằng `0` và sửa lại cho sạch gọn nhất!

<details>
<summary>👉 Bấm để xem lời giải Bài E</summary>

- **Giải phẫu bộ nhớ:**
  - Vì viết `[highCount]` (capture giá trị), ở mỗi vòng lặp trình biên dịch tạo ra một đối tượng `tryCount` mới mang **bản sao riêng `highCount_ = 0`** trong bụng nó.
  - Từ khóa `mutable` chỉ mở khóa `const` cho phép `++highCount` tăng **cái bản sao nội bộ nằm trong bụng `tryCount`** từ `0` lên `1`, rồi hết vòng lặp `tryCount` chết luôn cùng bản sao đó — biến `highCount` thật ở bên ngoài chưa từng được chạm vào một lần nào!
- **Cách sửa chuẩn:** Hoặc dùng `std::count_if`, hoặc nếu dùng Lambda cộng dồn ra biến ngoài thì bỏ hẳn `mutable` và chụp tham chiếu **`[&highCount]`**!
</details>

---

#### Bài F (Đọc chữ ký & kiểm tra rỗng cho `std::function`)
Cho lớp trạm gác nhỏ:

```cpp
class WatchtowerSensor {
public:
    using IntruderAlert = std::function<bool(const std::string& invaderCode, int distanceMeters)>;

    void SetAlertRule(IntruderAlert rule) { rule_ = std::move(rule); }

    bool EvaluateTarget(const std::string& invaderCode, int distanceMeters) const {
        // Dòng bị lỗi tiềm ẩn:
        return rule_(invaderCode, distanceMeters);
    }

private:
    IntruderAlert rule_{};
};
```

1. Chuyện gì xảy ra nếu ai đó tạo `WatchtowerSensor sensor{};` rồi gọi ngay `sensor.EvaluateTarget("INV-Tank", 15);` trước khi gọi `SetAlertRule`?
2. Hãy sửa `EvaluateTarget` để phòng thủ chặt cả trường hợp chưa cài `rule_`, mã `invaderCode` rỗng, và `distanceMeters < 0`!

<details>
<summary>👉 Bấm để xem lời giải Bài F</summary>

1. Khi chưa gọi `SetAlertRule`, biến thành viên `rule_` là một hộp `std::function` **rỗng**. Gọi thẳng `rule_(...)` sẽ ném ngoại lệ **`std::bad_function_call`** làm sập chương trình ngay lúc chạy!
2. **Bản sửa phòng thủ chặt chẽ:**
   ```cpp
   bool EvaluateTarget(const std::string& invaderCode, int distanceMeters) const {
       if (!rule_ || invaderCode.empty() || distanceMeters < 0) {
           return false;
       }
       return rule_(invaderCode, distanceMeters);
   }
   ```
</details>

---

#### Bài G (Sửa lỗi suy luận kiểu trả về của Lambda tính hệ số đột biến)
Đoạn Lambda dưới đây không biên dịch được trên GCC / MSVC:

```cpp
auto computeMutationRate = [](int purityPercent, bool insideMyceliumZone) {
    if (purityPercent <= 0) {
        return 0;
    }
    if (insideMyceliumZone) {
        return purityPercent * 0.015;
    }
    return purityPercent * 0.01;
};
```

Vì sao trình biên dịch báo lỗi `inconsistent types 'int' and 'double' deduced for lambda return type`, và có **2 cách sửa** nào (một cách sửa ở câu lệnh `return`, một cách sửa ở dòng tiêu đề Lambda)?

<details>
<summary>👉 Bấm để xem lời giải Bài G</summary>

- **Nguyên nhân:** Nhánh đầu tiên `return 0;` trả về hằng số nguyên `int`, trong khi hai nhánh dưới nhân với `0.015` / `0.01` trả về kiểu số thực `double` -> trình biên dịch từ chối đoán mò giữa `int` và `double`.
- **Cách sửa 1 (viết đồng nhất hằng số thực `0.0`):** Đổi `return 0;` thành `return 0.0;` -> cả 3 nhánh đều trả về `double`!
- **Cách sửa 2 (khai báo đuôi kiểu trả về tường minh `-> double`):**
  `auto computeMutationRate = [](int purityPercent, bool insideMyceliumZone) -> double { ... };`
</details>

---

#### Bài H (Thực hành Visual Studio 2022 Debugger — Mở Bụng Biến Lambda Xem Tận Mắt Các Trường Của `struct` Ẩn!)
Khi anh mở `poa35_lab1_lambda_captures_and_callback_lifetime.cpp` trên **Visual Studio 2022**:
1. Đặt Breakpoint (`F9`) tại dòng `threshold = 90;` (dòng 77 của Lab 01, ngay sau khi vừa tạo xong hai biến `checkFrozenSnapshot` và `checkLiveReference`).
2. Bấm `F5` chạy Debug, mở cửa sổ **Locals** hoặc **Watch 1** và bấm dấu mũi tên `▶` mở rộng bên trong hai biến `checkFrozenSnapshot` và `checkLiveReference`!
3. Sau đó bấm `F10` bước qua dòng `threshold = 90;`: hãy quan sát xem bên trong bụng hai biến Lambda đó hiển thị những trường gì và con số nào đổi, con số nào đứng yên!

<details>
<summary>👉 Bấm để đối chiếu kết quả quan sát trên Visual Studio Debugger</summary>

1. Khi bấm mũi tên `▶` mở rộng biến Lambda trong cửa sổ **Locals / Watch**, Visual Studio hiển thị nó **y hệt như một biến `struct` bình thường**:
   - Bên trong `checkFrozenSnapshot` có trường thành viên `threshold` mang giá trị `60` (kiểu `int`).
   - Bên trong `checkLiveReference` có trường thành viên `threshold` mang kiểu **`int &`** (kèm địa chỉ trỏ về biến `threshold` gốc!).
2. Ngay khi bấm `F10` bước qua dòng `threshold = 90;`:
   - Trường `threshold` bên trong `checkLiveReference` lập tức đổi màu đỏ nhảy lên **`90`**!
   - Trường `threshold` bên trong `checkFrozenSnapshot` đứng yên không nhúc nhích ở số **`60`**!
   - Một lần mở dấu `▶` đó trên Debugger sẽ đóng đinh vĩnh viễn mô hình *"Lambda chỉ là một `struct` trên Stack"* vào trí nhớ của anh!
</details>

---

### Bảng Checklist Tự Kiểm Nghiệm Thu Bài 035

Trước khi bước sang Bài 036, anh tự tích kiểm 6 tiêu chí cốt lõi sau:

- [ ] **Hiểu bản chất cơ học của Lambda:** Giải thích được trình biên dịch dịch một biểu thức `[capture](params) { body }` thành một `struct` ẩn (*Closure Object*) trên Stack với các biến capture làm thành viên và thân hàm làm `operator() const`.
- [ ] **Phân biệt nguồn gốc dữ liệu:** Nhìn bất kỳ Lambda nào cũng chỉ ra ngay đâu là tham số truyền vào mỗi lần gọi `(...)` và đâu là biến ngoài được chụp từ lúc khởi tạo `[...]`.
- [ ] **Nắm chắc `[x]` so với `[&x]`:** Biết `[x]` sao chép giá trị độc lập tại thời điểm tạo (mặc định chỉ-đọc), còn `[&x]` cất giữ địa chỉ tham chiếu bám trực tiếp vào biến gốc bên ngoài.
- [ ] **Giữ kỷ luật liệt kê đích danh:** Luôn ưu tiên viết rõ `[minPurity, &purgedGrams]` thay vì gom mù quáng `[=]` hay `[&]` (nhớ rõ `[=]` bên trong class lén chụp con trỏ `this` chứ không chép các biến thành viên!).
- [ ] **Phân biệt sắc bén Lifetime của *Immediate* vs *Deferred Callback*:** Biết `[&local]` an toàn khi truyền vào thuật toán chạy ngay (`count_if`, `erase_if`, `sort`), nhưng sẽ gây lỗi *Dangling Reference* (`stack-use-after-return`) nếu cất vào Callback chạy sau khi biến ban đầu đã chết (và chụp con trỏ `[rawPtr]` theo giá trị cũng không cứu được đối tượng đã bị hủy!).
- [ ] **Phòng thủ khi dùng `std::function`:** Luôn kiểm tra hộp Callback khác rỗng (`if (handler_)`) trước khi kích hoạt để không bao giờ dính lỗi runtime `std::bad_function_call`.

---

> 🚀 **Điểm đến tiếp theo — Bài 036: Định danh và tra cứu dữ liệu (ID ổn định vs Chỉ số `vector`, `std::unordered_map` & Bẫy `map[unknownId]` tự đẻ dữ liệu rác!)**
> Từ Bài 017 đến nay, ta mới lưu danh sách vật phẩm và thực thể trong `std::vector<T>`. Nhưng hãy tưởng tượng: nếu anh dùng vị trí `index = 2` trong `vector` làm "mã định danh" lâu dài cho một mẫu vật hoặc một Hạch Rễ, rồi dòng sau vừa gọi `std::erase_if` hay `std::sort` (như ở Bài 035 hôm nay!), lập tức toàn bộ các phần tử trượt chỗ — `index = 2` nay trỏ sang một vật hoàn toàn khác! Sang **Bài 036**, anh em mình sẽ giải quyết bài toán cốt lõi của mọi kiến trúc dữ liệu game: thiết kế **ID ổn định (*Stable ID*)**, tra cứu siêu tốc bằng bảng băm **`std::unordered_map<Key, Value>`**, kết hợp `std::find_if`, và dập tắt cái bẫy khét tiếng nhất của C++: viết `catalog[unknownId]` làm bảng dữ liệu âm thầm tự đẻ ra phần tử rỗng rác!
