# PATH OF AWAKENING — BÀI 033: COPY, MOVE VÀ RULE OF ZERO
**Sao Chép Giá Trị (*Value Copy*) vs Chuyển Tài Nguyên (*Resource Move*) · Bản Chất Thật Của `std::move` & Cửa Nhận `T&&` · Hợp Đồng Trạng Thái Sau Khi Move (*Valid but Unspecified*) · Ba Ngộ Nhận Khi `std::move` Không Tăng Tốc Hoặc Phản Tác Dụng (`const`, Kiểu Số, `-Wpessimizing-move`) · 5 Thao Tác Đặc Biệt & Triết Lý Vàng *Rule of Zero* (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Mở màn **Phần 05 — Đọc code hiện đại và hoàn tất lập trình nền** (*Đọc và kiểm — Bài thứ 1/8 của chặng nước rút cuối cùng trước khi vào Unreal Engine 5 ở Bài 041!*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:**
  - **Bài 017 & 029:** `std::vector<T>`, vùng nhớ mảng trên Heap (`data()`) và quyền sở hữu (*Ownership*).
  - **Bài 021:** Tham chiếu `T&` và `const T&`.
  - **Bài 026 & 030:** Constructor, Destructor, RAII, `std::unique_ptr` và lần chạm mặt đầu tiên với `std::move`.
- **Mức độ mục tiêu của Bài 033 (`Đọc và kiểm`):** **Chưa cần (và cũng không nên!) tự tay viết bộ 5 hàm Copy/Move thủ công phức tạp.** Mục tiêu của bài là nhìn thấu từng byte Stack/Heap để hiểu khi nào dữ liệu được nhân bản (*Copy*), khi nào tài nguyên được sang tên (*Move*), đập tan những hiểu lầm phổ biến nhất về `std::move`, và biết thiết kế lớp theo **Rule of Zero** để trình biên dịch C++20 tự động sinh mã tối ưu chuẩn xác cho anh.
- **Đích cần đạt của Bài 033:**
  1. Phân biệt rành mạch **sao chép giá trị** với **chuyển tài nguyên**, giải thích được sau một lời gọi hàm nạp kho thì mảng dữ liệu trên Heap đang thuộc về ai.
  2. **Không hiểu nhầm `std::move` là tự sao chép hay tự tăng tốc trong mọi trường hợp** (nhận diện ngay 3 tình huống `std::move` không nhanh hơn hoặc làm code chậm đi).
  3. **Không dựa vào nội dung cũ của đối tượng sau khi đã bị move** khi hợp đồng kiểu dữ liệu không bảo đảm.
  4. Hiểu vì sao ưu tiên lớp chỉ gồm thành viên tự quản (**Rule of Zero**) và nhận ra cái bẫy viết destructor rỗng `~T() {}` làm mất khả năng Move tự động.

> [!TIP]
> **Chào mừng anh bước vào Phần 05 — Chặng hoàn thiện C++ nền tảng trước ngưỡng cửa Unreal Engine 5!**
> Ở Bài 030, anh đã dùng `std::move` để sang tên chiếc "sổ đỏ" `std::unique_ptr`. Sang Bài 033 này, ta mở rộng tầm mắt ra toàn bộ các kiểu dữ liệu giàu tài nguyên như `std::vector`, `std::string` và các `struct`/`class` ghép từ chúng. Tất cả đều được giải thích từ gốc bộ nhớ để dù anh mới học lần đầu cũng nhìn thấy ngay đường đi của từng dải nhớ Heap!

---

## Bản đồ 6 Chặng Tự Học — Bài 033

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :---: | :---: |
| **Chặng 1** | **Phần I** | Bài toán chuyển lô hàng về kho Hạch Rễ; sơ đồ Stack/Heap đối chiếu *Copy* (`O(N)`) vs *Move* (`O(1)`); bản chất thật của `std::move` & ký hiệu `T&&`; hợp đồng đối tượng sau khi move (*valid but unspecified*) | `01 – 04` | ~25 phút |
| **Chặng 2** | **Phần II** | 3 ngộ nhận kinh điển về `std::move` (trên kiểu số `int`, trên đối tượng `const` rơi về Copy, và `return std::move(local)` phá hỏng Copy Elision); bẫy biến có tên bên trong hàm `T&&`; so sánh 2 cách nạp kho | `05 – 08` | ~25 phút |
| **Chặng 3** | **Phần III** | Nhận diện mặt mũi 5 thao tác đặc biệt (*Special Member Functions*); sức mạnh tự động của **Rule of Zero**; bẫy destructor rỗng `~T() {}` âm thầm giết chết Move; khi nào mới cần `= default` / `= delete` | `09 – 12` | ~20 phút |
| **Chặng 4** | **Phần IV** | 4 bẫy thực tế kiểm chứng trên GCC 13.3: cảnh báo `-Wpessimizing-move`, `std::move` đứng trơ trọi vô tác dụng, quên `std::move` khi đẩy tiếp tham số `T&&`, và *Rule of Zero* tự khóa Copy khi chứa `unique_ptr` | `13 – 16` | ~20 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** Lab 01 đo trực tiếp địa chỉ Heap chứng minh Copy vs Move & bẫy `~T() {}` + Lab 02 project `5` file (`FieldCollectorBuffer` → `MyceliumDepot`) đạt `16/16 PASS` trên Debug, Release & ASan | `17 – 20` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Quy trình cùng AI so sánh 2 đoạn chuyển danh sách vào kho, 8 bài tập thực chiến (truy vết địa chỉ Heap, bắt 4 lỗi `std::move`, AI review, sửa lớp gãy Rule of Zero, Debugger soi `size`/`data`) & Checklist | `21 – 22` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. SAO CHÉP GIÁ TRỊ (*COPY*) VS CHUYỂN TÀI NGUYÊN (*MOVE*)

### 01. Bài Toán Thực Tế: Chụp Bản Sao Lô Mẫu Vật Hay Trút Thẳng Lô Mẫu Vật Vào Kho Tổng?

Hãy hình dung một cá thể `Duplio` đi thu thập ngoài bóng tối và gom được một lô chiến lợi phẩm `HarvestBatch` gồm `500` mã mẫu vật bào tử lưu trong `std::vector<std::string> sampleIds`. Khi `Duplio` chạm vùng rễ của `MyceliumNode`, có **hai tình huống nghiệp vụ hoàn toàn khác nhau**:

1. **Tình huống A — Gửi bản chụp cho Trạm Phân Tích Radar (`Snapshot`):**
   - Trạm Radar cần một bản danh sách để chạy mô phỏng đột biến (có thể thêm/xóa ghi chú tạm vào bản danh sách đó), **trong khi `Duplio` vẫn phải giữ nguyên lô hàng gốc trên lưng** để mang đi tiếp.
   - Ở đây ta **bắt buộc phải nhân bản dữ liệu (*Value Copy*)**: tạo ra lô hàng thứ hai độc lập hoàn toàn với lô hàng gốc.
2. **Tình huống B — Bàn giao trút sạch lô hàng vào Kho Tổng `MyceliumDepot` (`Transfer`):**
   - `Duplio` đã hoàn thành chuyến đi, muốn đổ toàn bộ `500` mẫu vật vào Kho Tổng rồi làm trống bộ đệm trên lưng.
   - Nếu dùng *Value Copy* cho Tình huống B, máy tính phải làm một chuỗi việc cực kỳ lãng phí: **xin một mảng lớn mới trên Heap cho Kho Tổng → chép từng chuỗi trong `500` chuỗi sang mảng mới → rồi quay lại đốt bỏ toàn bộ mảng `500` chuỗi cũ trên lưng `Duplio`**!

Từ phiên bản C++11 trở đi (và hoàn thiện rực rỡ ở C++20), ngôn ngữ cung cấp cơ chế thứ hai bên cạnh *Copy* mang tên **Move (*Chuyển tài nguyên*)**: thay vì xin đất xây kho mới rồi khuân từng thùng hàng sang, `Duplio` chỉ việc **trao luôn chùm chìa khóa của dải nhớ Heap đang chứa sẵn `500` mẫu vật cho Kho Tổng**, rồi ghi nhận túi mình đã trống — xong gọn trong vài nano-giây bất kể lô hàng có `5` món hay `5.000.000` món!

---

### 02. Mở Nắp RAM Đối Chiếu Từng Byte: Copy (`O(N)`) vs Move (`O(1)`) Trên `std::vector`

Để không bao giờ học vẹt khái niệm Copy và Move, anh hãy nhìn vào cấu tạo thật của một biến `std::vector<SporeSample> batch` mà ta đã biết từ Bài 029:
- Phần vỏ của `batch` nằm trên **Stack** chỉ nặng vỏn vẹn **`24 bytes`** (gồm `3` con trỏ `8 bytes` quản lý: địa chỉ đầu mảng `begin_`, cuối dữ liệu `end_`, và cuối sức chứa `cap_`).
- Phần ruột nặng nề là **dải phần tử nằm trên Heap** (giả sử tại địa chỉ `0x5060_0100`).

Bây giờ hãy đặt hai câu lệnh cạnh nhau xem CPU làm gì với Stack và Heap:

#### 1. Khi Sao chép giá trị: `std::vector<SporeSample> copied{original};`

```text
Stack:                                  Heap:
  original [ 0x5060_0100 | size=3 ] ──► [ "SHARD-A" | "SHARD-B" | "SHARD-C" ] (@ 0x5060_0100)
                                              │           │           │  (Xin mảng mới & chép từng phần tử!)
                                              ▼           ▼           ▼
  copied   [ 0x5060_0880 | size=3 ] ──► [ "SHARD-A" | "SHARD-B" | "SHARD-C" ] (@ 0x5060_0880 - ĐỊA CHỈ MỚI!)
```
- **Chi phí:** Tỷ lệ thuận với số lượng phần tử `N` (**`O(N)`**) cộng thêm chi phí cấp phát bộ nhớ trên Heap.
- **Quyền sở hữu sau khi chạy:** Hai biến sở hữu **hai mảng Heap riêng biệt** (`copied.data() != original.data()`). Sửa `copied` không ảnh hưởng tới `original`.

#### 2. Khi Chuyển tài nguyên: `std::vector<SporeSample> moved{std::move(original)};`

```text
TRƯỚC khi Move:
  original [ 0x5060_0100 | size=3 ] ──► [ "SHARD-A" | "SHARD-B" | "SHARD-C" ] (@ 0x5060_0100)

SAU khi Move:
  original [   nullptr   | size=0 ]     (Đã nhượng chìa khóa Heap -> về rỗng hợp lệ!)
  moved    [ 0x5060_0100 | size=3 ] ──► [ "SHARD-A" | "SHARD-B" | "SHARD-C" ] (@ 0x5060_0100 - ĐỨNG YÊN CHỖ CŨ!)
```
- **Chi phí:** Chỉ sao chép `24 bytes` (`3` con trỏ trên Stack) từ `original` sang `moved` và gán `nullptr` lại cho `original` — **chi phí cố định `O(1)`**, `0` lần xin Heap mới, `0` phần tử bị chép!
- **Quyền sở hữu sau khi chạy:** Dải nhớ `@0x5060_0100` nay **thuộc hoàn toàn về `moved`** (`moved.data() == 0x5060_0100`)!

*(Ghi chú thêm về `std::string`: Một chuỗi dài vượt quá bộ đệm ngắn nội bộ `15` ký tự — gọi là ngưỡng Small String Optimization / SSO — cũng cấp phát mảng chữ trên Heap và khi Move sẽ sang tên con trỏ Heap `O(1)` y hệt `std::vector`! Còn với chuỗi ngắn `<= 15` ký tự nằm gọn ngay trong `32 bytes` trên Stack, không có mảng Heap nào nên Move chỉ chép thẳng các ký tự ngắn đó trên Stack nhanh tức thì.)*

---

### 03. Sự Thật Gây Bất Ngờ Nhất: Bản Thân `std::move(x)` KHÔNG Di Chuyển Gì Cả!

Vì cái tên hàm trong thư viện `<utility>` là `std::move`, 90% người mới học lần đầu đều tưởng rằng ngay khi CPU chạy qua chữ `std::move(x)` là dữ liệu bên trong `x` lập tức bay đi mất.

**Sự thật cơ học 100%:** **`std::move(x)` KHÔNG HỀ di chuyển, không sao chép, và không xóa một bit nào của `x`!**

Để hiểu `std::move(x)` thực chất là gì, anh chỉ cần nắm hai loại biểu thức rất tự nhiên trong C++:
1. **Biểu thức có tên, có chỗ đứng lâu dài (*lvalue*):** Ví dụ biến `HarvestBatch batch{...};`. Vì `batch` có tên đàng hoàng, anh có thể còn dùng tiếp nó ở 10 dòng phía dưới. Do đó, mặc định C++ **bảo vệ `batch` tuyệt đối**: nếu anh truyền `batch` vào `depot.push_back(batch)`, C++ luôn chọn phiên bản **Copy** để không làm mất dữ liệu trong `batch` của anh!
2. **Biểu thức tạm không tên, sắp biến mất ở cuối câu lệnh (*rvalue*):** Ví dụ kết quả vừa trả ra từ lời gọi hàm `HarvestBatch{"B-Temp", ...}` hoặc `buffer.ExtractBatchForTransfer(...)`. Vì đối tượng tạm này đằng nào cũng sắp bị hủy ở dấu `;`, C++ tự động dẫn nó vào một cánh cửa đặc biệt có ký hiệu hai dấu và **`T&&`** (đọc là ***rvalue reference*** — *"tham chiếu tới đối tượng sắp bỏ đi, cho phép rút ruột tài nguyên"*), kích hoạt phiên bản **Move** siêu tốc!

Vậy nếu anh có một **biến có tên `batch`**, nhưng anh biết chắc *"Từ dòng này trở đi tôi không cần giữ dữ liệu hiện tại trong `batch` nữa"*, làm sao anh bảo C++ dẫn nó vào cửa **Move (`T&&`)** thay vì cửa **Copy (`const T&`)**?

Đó chính là nhiệm vụ duy nhất của **`std::move(batch)`**:
> **`std::move(batch)` chỉ là một phép ÉP KIỂU lúc biên dịch (*compile-time cast* sang `HarvestBatch&&`)** — giống như dán lên ngực biến `batch` tấm biển giấy: *"Tôi tự nguyện nhường tài nguyên, hàm hay biến nào nhận tôi cứ tự nhiên rút ruột mảng Heap của tôi đi!"*
> - **Ai mới là người thực sự rút ruột?** Chính **Move constructor** hoặc **Move assignment (`operator=`)** của biến/hàm **BÊN NHẬN**!
> - **Bằng chứng đanh thép:** Nếu anh viết trơ trọi một dòng `(void)std::move(batch);` mà **không đưa vào hàm hay biến nhận nào** (xem `CA-13` của Lab 02), chỉ có tấm biển được dán lên rồi gỡ xuống — `batch` **không mất một sợi tóc nào**!

---

### 04. Hợp Đồng Về Đối Tượng Sau Khi Bị Move (*Valid but Unspecified State*)

Một khi biến nguồn `src` đã được đưa qua `std::move(src)` vào một bên nhận thực hiện Move (ví dụ `HarvestBatch dst{std::move(src)};`), biến `src` vẫn chưa biến mất khỏi Stack cho tới khi gặp dấu `}` cuối phạm vi của nó. Vậy lúc đó bên trong `src` có gì, và ta được phép làm gì với `src`?

Đề cương Bài 033 nhấn mạnh tiêu chí sống còn: **"Không dựa vào nội dung cũ sau move khi hợp đồng không bảo đảm."**

Hãy phân biệt hai mức cam kết trong chuẩn C++20:

| Kiểu dữ liệu của `src` | Cam kết của chuẩn C++ sau khi `src` bị Move đi | Điều ĐƯỢC PHÉP làm trên `src` | Điều CẤM TUYỆT ĐỐI làm trên `src` |
| :--- | :--- | :--- | :--- |
| **`std::unique_ptr<T>`** *(Bài 030)* | **Cam kết cụ thể 100%:** `src` chắc chắn bằng **`nullptr`**! | Kiểm tra `src == nullptr`, để tự hủy ở `}`, hoặc gán đối tượng mới `src = std::make_unique<...>(...)`. | Cấm gọi `src->...` hoặc `*src` khi chưa gán đối tượng mới! |
| **`std::vector<T>`, `std::string`, và các `struct`/`class` tự quản** | **"Hợp lệ nhưng không cam kết nội dung cụ thể" (*Valid but Unspecified State*)**! | 1. Để yên cho destructor `~src` tự chạy ở `}`.<br>2. Gọi hàm đặt lại trạng thái không phụ thuộc dữ liệu cũ như **`src.clear()`**.<br>3. **Gán đè một giá trị mới hoàn chỉnh:** `src = HarvestBatch{...};`! | ❌ **Cấm đọc/dựa vào giá trị cũ** (không giả định nó vẫn còn phần tử cũ, cũng không viết logic phụ thuộc chuyện nó còn bao nhiêu phần tử khi chưa `clear()` / gán mới; cấm gọi `src[0]`!). |

> [!IMPORTANT]
> **Thói quen vàng giúp code sạch lỗi Use-After-Move 100%:**
> Sau khi viết `std::move(x)` để bàn giao tài nguyên:
> - Nếu `x` là biến cục bộ sắp hết việc → **đặt `std::move(x)` ở dòng dùng cuối cùng** rồi quên `x` đi!
> - Nếu `x` là **biến thành viên `private` của một `class`** (như `stagingBatch_` trong `FieldCollectorBuffer::ExtractBatchForTransfer` của Lab 02) → **ngay dòng kế tiếp phải gán đè một trạng thái mới sạch sẽ** (`stagingBatch_ = HarvestBatch{nextCode, collectorTag_, {}, 0};`) trước khi thoát khỏi phương thức, để đối tượng không bao giờ lưu giữ trạng thái mập mờ giữa hai lần gọi hàm!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> 1. Cho `HarvestBatch a{"B-01", "DUP-1", {"S1", "S2"}, 30};`. Nếu chạy dòng lệnh đứng một mình `std::move(a);` (không gán đi đâu, không truyền vào hàm nào), sau dòng đó `a.sampleIds.size()` bằng bao nhiêu? Vì sao?
> 2. Nếu chạy tiếp `HarvestBatch b{std::move(a)};`, muốn tái sử dụng lại biến `a` để gom lô hàng mới thì bước đầu tiên phải làm gì trên `a`?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> 1. Vẫn bằng **`2` nguyên vẹn**! Vì bản thân `std::move(a)` chỉ là phép ép kiểu sang `HarvestBatch&&` lúc biên dịch chứ không thực hiện di chuyển dữ liệu; không có bên nhận nào rút tài nguyên nên `a` không hề thay đổi.
> 2. Phải **tái lập trạng thái xác định mới** cho `a` — ví dụ gán đè `a = HarvestBatch{"B-02", "DUP-1", {}, 0};` (hoặc `.clear()` từng danh sách và đặt lại các trường số) trước khi tiếp tục thêm mẫu vật mới vào `a`!
> </details>

---

# CHẶNG 2 — PHẦN II. BA NGỘ NHẬN VỀ `std::move` & ĐƯỜNG ĐI DỮ LIỆU VÀO KHO

### 05. Ngộ Nhận 1 & 2: "`std::move` Cứ Gõ Vào Là Tăng Tốc!" — Hai Trường Hợp `std::move` Đứng Im Như Copy

Nhiều người mới biết `std::move` thấy nó sang tên mảng `std::vector` nhanh quá liền nảy sinh tâm lý "thần thánh hóa", hễ thấy phép gán nào cũng bọc `std::move(...)` vào với hy vọng chương trình chạy nhanh gấp đôi. Đó là ngộ nhận mà đề cương Bài 033 yêu cầu anh nhận diện dứt khoát qua **hai trường hợp `std::move` không hề tiết kiệm một chu kỳ CPU nào**:

#### Trường hợp 1 — Kiểu cơ bản và `struct` thuần dữ liệu Stack (`int`, `double`, `DamageReport`...)

```cpp
int shards{42};
int pocket{std::move(shards)}; // Chẳng có vùng nhớ Heap nào để sang tên cả!
// Kết quả: vẫn chép 4 bytes số 42 từ shards sang pocket y hệt 'int pocket{shards};',
// và biến shards sau đó VẪN BẰNG 42!
```
Tương tự với một `struct DamageReport { bool accepted; int shieldAbsorbed; int hpLost; bool becameFatal; }` (`16 bytes` nằm trọn trên Stack, không có `std::vector` hay `std::string` hay `std::unique_ptr` nào bên trong): **Move và Copy tạo ra mã máy giống hệt nhau 100%**. Viết `std::move` lên các kiểu thuần số chỉ làm rối mắt người đọc mà không mang lại bất kỳ lợi ích nào!

#### Trường hợp 2 (Bẫy cực hiểm!) — Gọi `std::move` trên một đối tượng bị khóa `const`

Hãy đọc thật kỹ 3 dòng code trông rất "chuyên nghiệp" mà AI thỉnh thoảng sinh ra dưới đây:

```cpp
const HarvestBatch frozenBatch{"B-Const", "DUP-01", {"S1", "S2", "S3"}, 60};
// ❌ NGỘ NHẬN: Tưởng đang Move siêu tốc, nhưng thực chất đang COPY 100%!
HarvestBatch destination{std::move(frozenBatch)};
```

**Vì sao `std::move(frozenBatch)` lại âm thầm biến thành Copy mà trình biên dịch không hề báo lỗi?**
1. Để thực hiện Move thật sự, hàm nhận phải **sửa đổi** `frozenBatch` (rút con trỏ mảng Heap ra và đặt con trỏ bên trong `frozenBatch` về `nullptr`).
2. Nhưng `frozenBatch` mang khóa **`const` — bất khả xâm phạm, cấm sửa đổi một bit nào**!
3. Do đó, `std::move(frozenBatch)` chỉ ép ra được kiểu **`const HarvestBatch&&`**. Kiểu có chữ `const` này **bị từ chối** ở cửa Move `HarvestBatch(HarvestBatch&&)` (vì cửa Move đòi đối tượng không `const`), và theo quy tắc nạp chồng của C++, nó **khớp hợp lệ vào cửa Copy `HarvestBatch(const HarvestBatch&)`**!
4. Hậu quả: Toàn bộ mảng `sampleIds` bị **cấp phát mới và sao chép 100%**, trong khi tác giả đoạn code vẫn đinh ninh mình vừa tối ưu hiệu năng! *(Được chứng minh bằng địa chỉ Heap ở Cảnh 2b Lab 01 và `CA-12` Lab 02.)*

> **Quy tắc nhớ ngay:** **Muốn Move từ một biến, biến đó TUYỆT ĐỐI KHÔNG ĐƯỢC khai báo `const`!** (`Move` là sửa đổi nguồn, còn `const` là cấm sửa đổi nguồn — hai chữ đó triệt tiêu nhau!)

---

### 06. Ngộ Nhận 3: Viết `return std::move(local);` Ở Cuối Hàm Làm Code CHẬM ĐI!

Đây là lỗi phổ biến số 1 khi review code của lập trình viên mới học Move:

```cpp
HarvestBatch BuildEmergencyBatch() {
    HarvestBatch local{"B-99", "DUP-09", {"THEITI-A", "THEITI-B"}, 45};
    return std::move(local); // ❌ ĐỪNG VIẾT THẾ NÀY! GCC cảnh báo -Wpessimizing-move!
}
```

Người viết nghĩ: *"Biến `local` sắp chết lúc `return`, mình tốt bụng bọc `std::move(local)` cho nó Move ra ngoài khỏi bị Copy!"*
**Nhưng sự thật ngược lại hoàn toàn:**

1. Khi anh viết giản dị **`return local;`** (không có `std::move`), trình biên dịch C++20 kích hoạt tuyệt kỹ tối ưu hóa mang tên **Copy Elision / NRVO (*Named Return Value Optimization*)**: ngay từ đầu hàm, nó **đặt biến `local` nằm chồng khít lên đúng ô nhớ kết quả của người gọi bên ngoài**! Khi hàm `return local;`, đối tượng đã nằm sẵn ở đích đến rồi → tốn **`0` lần Copy VÀ `0` lần Move**! *(Và kể cả trong những hàm rẽ nhánh phức tạp không gộp chung ô nhớ được, chuẩn C++ đã quy định trình biên dịch **tự động dùng Move** cho biến cục bộ ở câu lệnh `return` rồi!)*
2. Ngược lại, khi anh bọc **`return std::move(local);`**, biểu thức trả về không còn là một tên biến cục bộ nữa mà biến thành kết quả của hàm ép kiểu `std::move` → **phá hỏng điều kiện gộp ô nhớ Copy Elision**, ép CPU bắt buộc phải tạo `2` biến rời rồi chạy thêm `1` phép Move thừa thãi!

> **Khẩu quyết đóng đinh khi `return` một biến cục bộ cùng kiểu giá trị trả về của hàm:**
> Luôn viết thẳng **`return local;`** — vừa sạch mắt, vừa đạt tốc độ tối đa (`0` copy, `0` move)! *(Chỉ dùng `std::move` khi anh rút dữ liệu từ một **biến thành viên của lớp** sang biến tạm trước khi trả về, như `HarvestBatch outgoing{std::move(stagingBatch_)}; ... return outgoing;` ở Lab 02!)*

---

### 07. Luật "Cái Gì Có Tên Thì Đều Là Lvalue" Bên Trong Hàm Nhận `T&&`

Khi đọc code thư viện hiện đại (hoặc Lab 02 của bài này), anh sẽ gặp phương thức nạp kho mở cửa nhận *rvalue reference*:

```cpp
bool MyceliumDepot::ArchiveBatchByMove(HarvestBatch&& batch) {
    if (batch.sampleIds.empty() || batch.totalTheitiGrams <= 0) {
        return false;
    }
    // ❓ Đố anh: Ở dòng dưới phải viết push_back(batch) hay push_back(std::move(batch))?
    archivedBatches_.push_back(std::move(batch)); // ✅ BẮT BUỘC phải có std::move(batch)!
    return true;
}
```

Tại sao tham số đầu vào đã là `HarvestBatch&& batch` rồi mà bên trong thân hàm vẫn phải viết `std::move(batch)` một lần nữa khi đẩy vào `archivedBatches_`?
Hãy nhớ quy tắc vàng cực kỳ nhất quán của C++ (Mục 03):
- Ở ngoài cổng hàm, chữ `HarvestBatch&&` kiểm soát xem **ai được phép bước vào hàm** (chỉ đối tượng tạm hoặc đối tượng đã đóng dấu `std::move` bên ngoài mới vào được).
- Nhưng **ngay khi đã bước vào trong thân hàm `{ ... }`**, tham số đó có cái tên là **`batch`**! Anh dùng nó ở dòng `if` kiểm tra `sampleIds.empty()`, dùng tiếp kiểm tra `totalTheitiGrams` — nếu ngay lần chạm đầu tiên C++ đã tự rút ruột nó thì dòng kiểm tra thứ hai hỏng mất!
- Vì vậy, bên trong thân hàm, **mọi biến có tên (kể cả biến có kiểu `T&&`) đều được C++ đối xử an toàn như một *lvalue***. Đến đúng dòng cuối cùng muốn trao hẳn tài nguyên của `batch` vào `archivedBatches_.push_back(...)`, anh đóng dấu **`std::move(batch)`** để chuyền tiếp quả bóng Move vào tận đáy `vector`!

---

### 08. So Sánh Hai Đoạn Chuyển Danh Sách Vào Kho: Dữ Liệu Thuộc Về Đâu?

Đặt hai cách gọi nạp lô hàng vào `MyceliumDepot` cạnh nhau (đúng bài thực hành cùng AI của đề cương), anh sẽ trả lời câu hỏi *"Dữ liệu thuộc về đâu?"* chính xác tới từng địa chỉ RAM:

```cpp
// --- ĐOẠN 1: Nạp kho bằng SAO CHÉP (ArchiveBatchByCopy nhận const HarvestBatch&) ---
HarvestBatch fieldLog{"BATCH-01", "DUP-01", {"THEITI-1", "THEITI-2"}, 35};
depot.ArchiveBatchByCopy(fieldLog);

// --- ĐOẠN 2: Nạp kho bằng CHUYỂN TÀI NGUYÊN (ArchiveBatchByMove nhận HarvestBatch&&) ---
HarvestBatch transitLoad{"BATCH-02", "DUP-02", {"THEITI-3", "THEITI-4"}, 50};
depot.ArchiveBatchByMove(std::move(transitLoad));
```

| Câu hỏi kiểm tra chủ quyền dữ liệu | Đoạn 1 (`ArchiveBatchByCopy(fieldLog)`) | Đoạn 2 (`ArchiveBatchByMove(std::move(transitLoad))`) |
| :--- | :--- | :--- |
| **Có bao nhiêu mảng chuỗi `sampleIds` tồn tại trên Heap sau lời gọi?** | **`2` mảng Heap riêng biệt:** `1` mảng gốc vẫn của `fieldLog`, `1` mảng bản sao mới cấp phát nằm trong `depot`. | **Chỉ DUY NHẤT `1` mảng Heap:** chính mảng ban đầu của `transitLoad` nay đã đổi chủ sang nằm trong `depot`! |
| **Biến bên ngoài của người gọi sau lời gọi thuộc trạng thái gì?** | `fieldLog` giữ nguyên `100%` (`2` mẫu vật, `35g`), đọc/dùng tiếp thoải mái. | `transitLoad` rơi vào trạng thái **moved-from** — tài nguyên đã chuyển giao cho `depot`, không được đọc nội dung cũ của `transitLoad` nữa! |
| **Khi nào chọn cách này?** | Khi người gọi bên ngoài thật sự cần giữ lại bản dữ liệu gốc để dùng tiếp. | Khi người gọi chỉ là trạm trung chuyển, bàn giao xong cho kho là hết nhiệm vụ! |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Chỉ ra câu lệnh nào trong 3 câu dưới đây **thực sự kích hoạt Move sang tên mảng Heap**, và hai câu nào **bị rơi về Copy (hoặc làm chậm code)**:
> 1. `const std::vector<std::string> tags{"A", "B"}; auto dst{std::move(tags)};`
> 2. `std::vector<std::string> MakeTags() { std::vector<std::string> t{"A"}; return std::move(t); }`
> 3. `std::vector<std::string> tags{"A", "B"}; auto dst{std::move(tags)};`
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> - Chỉ có **câu `3` thực sự Move sang tên mảng Heap `O(1)`**!
> - **Câu `1`** vì `tags` là `const` nên `std::move(tags)` âm thầm rơi về **Copy toàn bộ mảng**!
> - **Câu `2`** viết thừa `std::move` ở lệnh `return` biến cục bộ làm phá vỡ tối ưu hóa Copy Elision (NRVO), bị GCC cảnh báo `-Wpessimizing-move` (phải viết thẳng `return t;`)!
> </details>

---

# CHẶNG 3 — PHẦN III. 5 THAO TÁC ĐẶC BIỆT & TRIẾT LÝ VÀNG *RULE OF ZERO*

### 09. Nhận Diện Mặt Mũi 5 Thao Tác Đặc Biệt (*Special Member Functions*) Của Một `class`

Khi đọc mã nguồn C++ hiện đại, đôi khi anh sẽ bắt gặp những dòng khai báo đặc biệt bên trong một `class` có đuôi `= default;` hoặc `= delete;`. Để đọc hiểu chúng ngay trong tích tắc, anh chỉ cần biết mọi `class` `T` trong C++20 có một bộ gồm **5 thao tác vòng đời đặc biệt** (ngoài các constructor khởi tạo thông thường):

```cpp
class ExampleType {
public:
    // 1. Destructor (Hàm hủy khi hết vòng đời - Bài 026):
    ~ExampleType();

    // 2. Copy Constructor (Tạo đối tượng mới bằng cách SAO CHÉP từ other):
    ExampleType(const ExampleType& other);

    // 3. Copy Assignment (Gán đè SAO CHÉP vào đối tượng đang sống: a = b;):
    ExampleType& operator=(const ExampleType& other);

    // 4. Move Constructor (Tạo đối tượng mới bằng cách RÚT TÀI NGUYÊN từ other):
    ExampleType(ExampleType&& other) noexcept;

    // 5. Move Assignment (Gán đè RÚT TÀI NGUYÊN vào đối tượng đang sống: a = std::move(b);):
    ExampleType& operator=(ExampleType&& other) noexcept;
};
```
*(Từ khóa nhỏ `noexcept` anh thấy ở hàm số 4 và 5 chỉ là lời cam kết với trình biên dịch rằng "phép sang tên con trỏ này không bao giờ ném lỗi ngoại lệ", giúp `std::vector` yên tâm dùng Move thay vì Copy mỗi khi `vector` nở rộng sức chứa!)*

---

### 10. Triết Lý Vàng *Rule of Zero* (*Quy Tắc Số Không*): Đừng Tự Viết Tay Cái Mà Compiler Làm Giỏi Hơn!

Nếu lớp nào trong game anh cũng phải tự tay ngồi viết đủ cả 5 hàm trên (*Rule of Five*), mỗi lần thêm 1 biến thành viên mới vào lớp mà quên cập nhật 1 trong 4 hàm Copy/Move là sinh ra bug mất dữ liệu ngay lập tức!

May mắn thay, C++20 hiện đại có một quy tắc thiết kế giải phóng lập trình viên khỏi 99% gánh nặng đó — chính là **Rule of Zero (*Quy tắc Số Không*)** mà ta đã chạm nhẹ ở Bài 026 và nay nhìn thấy trọn vẹn sức mạnh của cả 5 hàm:

> **Rule of Zero:** *Nếu một `struct` hoặc `class` chỉ ghép từ các kiểu dữ liệu cơ bản (`int`, `double`, `bool`, `enum class`) và các kiểu tự quản RAII (`std::string`, `std::vector`, `std::unique_ptr`, hoặc các lớp con tuân thủ Rule of Zero như `BioHealth`), thì hãy viết **ĐÚNG `0` HÀM** trong 5 thao tác đặc biệt trên!*

Khi anh viết `0` hàm đặc biệt, trình biên dịch C++20 tự động suy luận và sinh mã máy hoàn hảo cho cả 5 hàm theo hai kịch bản thông minh tuyệt đối:

1. **Kịch bản 1 — Mọi thành viên đều hỗ trợ cả Copy lẫn Move (ví dụ `struct HarvestBatch`, `class FieldCollectorBuffer`, `class BioHealth`):**
   - Trình biên dịch tự sinh đủ cả Destructor, Copy (chép từng thành viên) và Move (`noexcept` — sang tên mảng Heap của từng `std::string` / `std::vector` trong chớp mắt!).
2. **Kịch bản 2 — Có ít nhất một thành viên chỉ cho Move, cấm Copy (ví dụ `MyceliumDepot` chứa `std::unique_ptr<BioHealth> guardianCore_`):**
   - Trình biên dịch nhìn thấy `guardianCore_` cấm Copy → nó **tự động khóa luôn Copy (`= delete`)** cho cả `MyceliumDepot` (không ai sao chép nhầm cả cái kho được!).
   - Đồng thời nó **tự động mở Move (`noexcept`)** cho cả `MyceliumDepot`: chỉ một dòng `MyceliumDepot newSector{std::move(oldSector)};` là cả danh sách `archivedBatches_` lẫn lõi `guardianCore_` được di tản trọn gói sang khu vực mới với `0` byte mẫu vật phải sao chép (`CA-10` & `CA-11` trong Lab 02)!

---

### 11. Cái Bẫy Phá Vỡ *Rule of Zero* Của AI: Một Cái Destructor Rỗng `~T() {}` Giết Chết Move Tự Sinh!

Tại sao suốt từ Bài 026, 027 tới 030 em luôn nhắc anh xóa bỏ những dòng destructor rỗng `~MyClass() {}` thừa thãi mà AI rất hay viết thêm vào? Hôm nay ở Bài 033, anh sẽ thấy **cái giá hiệu năng đắt đỏ thật sự** của dòng `~MyClass() {}` tưởng như vô hại đó!

Theo quy tắc an toàn ngược của chuẩn C++:
> **Ngay khi lập trình viên tự khai báo Destructor (dù thân hàm rỗng toếch `{}` hay thậm chí `~MyClass() = default;`), trình biên dịch lập tức TẮT KHÔNG TỰ SINH Move Constructor và Move Assignment cho lớp đó nữa!**

Tại sao C++ lại làm vậy? Vì trình biên dịch suy luận: *"Nếu anh phải tự đụng tay vào Destructor, coi chừng lớp này đang nắm con trỏ tài nguyên thủ công lạ; tự động rút ruột Move có thể gây lỗi, nên tôi tắt Move đi cho chắc!"*

Và hậu quả dây chuyền diễn ra hoàn toàn **trong im lặng**:
- Lớp `BrokenEmptyDtorCrate` vẫn còn Copy constructor tự sinh.
- Khi anh gọi `BrokenEmptyDtorCrate dst{std::move(src)};`, vì cửa Move đã bị cái destructor rỗng làm biến mất, biểu thức `std::move(src)` **âm thầm rơi sang gọi Copy constructor** — xin mảng Heap mới và chép lại từng phần tử một! (Ở Cảnh 3 của Lab 01 ngay sau đây, anh sẽ thấy phép đo địa chỉ Heap vạch trần tận mắt vụ giáng cấp ngầm này!)

---

### 12. Bảng Tổng Kết: Khi Nào Dùng *Rule of Zero*, Khi Nào Mới Ghi `= default` / `= delete`?

| Loại lớp trong dự án C++20 | Thiết kế 5 thao tác đặc biệt chuẩn xác nhất |
| :--- | :--- |
| **1. `95%` các `struct` dữ liệu & `class` thực thể/hệ thống thường** (`BioHealth`, `CargoPod`, `Duplio`, `HarvestBatch`, `MyceliumDepot`...) | **Rule of Zero thuần khiết:** Không viết bất kỳ hàm nào trong 5 hàm đặc biệt! Để các thành viên RAII (`string`, `vector`, `unique_ptr`) tự quyết định tất cả. |
| **2. Lớp cơ sở đa hình có hàm `virtual`** (`SporeBioTool`, `DamageMitigator` — Bài 031 & 032) | Bắt buộc viết `virtual ~Base() = default;`, và chủ động khóa sao chép `Base(const Base&) = delete; Base& operator=(const Base&) = delete;` để chặn đứng Object Slicing! |
| **3. Lớp thực thể có các thành viên đều copy được, nhưng luật game CẤM nhân bản** | Chỉ cần khóa 2 dòng Copy `= delete;` (và nếu vẫn muốn cho phép Move thì khai báo thêm 2 dòng Move `= default;`, hoặc giữ nó trong `std::unique_ptr`). |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> AI sinh ra lớp `class PatrolReport { public: ~PatrolReport() {} private: std::string title_; std::vector<std::string> logs_; };`.
> 1. Khi viết `PatrolReport b{std::move(a)};`, mảng `logs_` trên Heap có được sang tên `O(1)` không hay bị sao chép lại từ đầu? Vì sao?
> 2. Sửa lớp `PatrolReport` chỉ bằng **1 thao tác duy nhất** để nó vừa gọn code vừa khôi phục Move `O(1)` tốc độ tối đa!
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> 1. **Bị sao chép lại toàn bộ từ đầu (`O(N)`)!** Vì dòng destructor rỗng `~PatrolReport() {}` do AI viết tay đã làm trình biên dịch tắt chức năng tự sinh Move constructor, buộc `std::move(a)` rơi ngược về Copy constructor!
> 2. **Xóa hẳn dòng `~PatrolReport() {}` đi** để đưa lớp trở về **Rule of Zero** — lập tức cả `title_` lẫn `logs_` đều được trình biên dịch tự sinh Move `O(1)` chuẩn xác!
> </details>
---

# CHẶNG 4 — PHẦN IV. TRƯỜNG HỢP BIÊN & 4 BẪY COPY / MOVE THỰC TẾ TRÊN TRÌNH BIÊN DỊCH

Để anh không bao giờ bỡ ngỡ khi đọc cảnh báo hoặc báo lỗi của trình biên dịch C++20 xoay quanh `std::move` và *Rule of Zero*, em đã biên dịch trực tiếp 4 tình huống bẫy thật trên **GCC 13.3 (`-std=c++20 -Wall -Wextra -Wpedantic`)** và ghi lại nguyên văn thông điệp chẩn đoán dưới đây.

---

### 13. Bẫy 1 — Thói Quen Xấu `return std::move(local);` Bị Trình Biên Dịch Tuýt Còi `[-Wpessimizing-move]`

Nhiều đoạn code trên mạng (hoặc do AI đời cũ sinh ra) viết hàm tạo lô hàng rồi tưởng rằng thêm `std::move` ở dòng `return` sẽ giúp trả kết quả nhanh hơn:

```cpp
HarvestBatch MakeBatchBadReturnMove() {
    HarvestBatch local{"B-01", "DUP-01", {"S1", "S2"}, 30};
    // SAI LẦM PHỔ BIẾN: tự tay bọc std::move quanh biến cục bộ lúc return!
    return std::move(local);
}
```

Khi bật cờ chuẩn `-Wall` (và nếu kèm `-Werror` thì chặn đứng bản build ngay lập tức!), GCC 13.3 chỉ thẳng mặt lỗi làm chậm chương trình này:

```text
warning: moving a local object in a return statement prevents copy elision [-Wpessimizing-move]
   12 |     return std::move(local);
      |            ~~~~~~~~~^~~~~~~
note: remove 'std::move' call
```

**Giải phẫu bản chất từ góc nhìn bộ nhớ:**
- Khi anh viết giản dị `return local;`, trình biên dịch kích hoạt tối ưu **NRVO (*Named Return Value Optimization* — một dạng *Copy Elision*)**: ngay từ dòng đầu tiên khai báo `local`, máy tính đã xây dựng `local` **nằm sẵn ngay bên trong ô nhớ kết quả của người gọi ở ngoài hàm** -> chi phí trả về là **`0` Copy VÀ `0` Move**!
- Ngược lại, khi anh bọc `std::move(local)`, biểu thức không còn là cái tên biến cục bộ `local` thuần khiết nữa mà biến thành một biểu thức ép kiểu `HarvestBatch&&`. Luật C++ buộc trình biên dịch **tắt NRVO** và phải tốn công chạy 1 lần Move Constructor! Vì `std::move` ở đây làm code **tệ đi** (*pessimize* — ngược nghĩa với *optimize*), GCC mới đặt tên cảnh báo rất đắt là `-Wpessimizing-move` và dặn rõ: `note: remove 'std::move' call`!
- *(Lưu ý bổ sung: Ngay cả khi hàm có nhiều nhánh `return` phức tạp khiến trình biên dịch không thể dùng NRVO, chuẩn C++ vẫn tự động ưu tiên gọi Move cho biến cục bộ trong `return local;` mà anh không cần gõ `std::move`!)*

---

### 14. Bẫy 2 — Câu Lệnh `std::move(x);` Đứng Trơ Trọi Một Mình: `0` Byte Nào Nhúc Nhích!

Một người mới học rất dễ viết đoạn code dọn lô hàng kiểu này vì tưởng `std::move` là lệnh "xóa/dời đi":

```cpp
HarvestBatch untouched{"B-Alone", "DUP", {"A", "B"}, 25};
std::move(untouched); // TƯỞNG RẰNG: dòng này làm trống hoặc dọn sạch untouched!
// Thực tế: untouched.sampleIds.size() VẪN BẰNG 2, địa chỉ Heap KHÔNG HỀ ĐỔI!
```

**Vì sao?** Như ta đã mổ xẻ ở Mục 03, `std::move(untouched)` chỉ là một cái nhãn ép kiểu sang `HarvestBatch&&` ("mời ai đó đến rút ruột tôi đi"). Nhưng vì ở dòng trên **không có bất kỳ hàm hay constructor bên nhận nào được gọi**, chẳng có ai bước tới rút chùm chìa khóa Heap cả! Khi dấu chấm phẩy `;` kết thúc câu lệnh, cái nhãn rvalue biến mất và `untouched` vẫn ôm nguyên xi toàn bộ dữ liệu cũ (`CA-13` trong Lab 02 kiểm chứng trực tiếp điều này). Muốn làm rỗng một `vector` hay đặt lại lô hàng, hãy gọi rõ `sampleIds.clear()` hoặc gán giá trị mới `batch = HarvestBatch{...};`.

---

### 15. Bẫy 3 — Gõ Thiếu `std::move` Ở Bước Đẩy Tiếp: Tham Số Mang Kiểu `HarvestBatch&&` Nhưng Vẫn Chép Lại Toàn Bộ!

Hãy so sánh hai hàm tiếp nhận lô hàng vào `warehouse` chỉ khác nhau đúng một chữ `std::move`:

```cpp
// BẪY NGẦM: chữ ký ngoài cửa mở cổng rvalue (HarvestBatch&&),
// nhưng bên trong thân hàm lại truyền thẳng cái tên 'batch' vào push_back!
void IntakeBuggy(std::vector<HarvestBatch>& warehouse, HarvestBatch&& batch) {
    warehouse.push_back(batch);            // <-- BỊ GỌI COPY CONSTRUCTOR O(N)!
}

// CHUẨN XÁC: ép lại cái tên 'batch' sang rvalue để push_back kích hoạt Move!
void IntakeFastMove(std::vector<HarvestBatch>& warehouse, HarvestBatch&& batch) {
    warehouse.push_back(std::move(batch)); // <-- GỌI MOVE CONSTRUCTOR O(1)!
}
```

**Mẹo nhớ suốt đời không bao giờ nhầm:**
> *"Hễ một thứ **có tên biến** (như chữ `batch` đứng bên trong thân hàm), bản thân biểu thức tên biến đó **luôn luôn là lvalue**!"*
> C++ thiết kế quy tắc an toàn này rất có lý: nhỡ trong thân hàm anh có `3` dòng cần đọc `batch.batchCode`, `batch.totalTheitiGrams` trước rồi tới dòng cuối mới đẩy `batch` vào kho — nếu dòng đầu tiên chạm vào chữ `batch` mà nó đã tự động bị rút sạch ruột thì hai dòng sau chết cháy ngay! Bởi vậy, ở **dòng cuối cùng** khi thực sự bàn giao `batch` đi tiếp, anh phải tự tay đóng dấu `std::move(batch)`.

---

### 16. Bẫy 4 — *Rule of Zero* Tự Động Khóa Sao Chép Khi Lớp Chứa `std::unique_ptr`: Đọc Hiểu Thông Báo Lỗi `implicitly deleted`

Trong Lab 02, lớp kho tổng `MyceliumDepot` không viết bất kỳ hàm đặc biệt nào (*Rule of Zero*), nhưng bên trong `private` của nó có thành viên `std::unique_ptr<BioHealth> guardianCore_{nullptr};`. Nếu ai đó vô tình viết câu lệnh sao chép cả cái kho:

```cpp
void TryCopyDepot(const MyceliumDepot& src) {
    MyceliumDepot illegalCopy{src}; // Cố tình sao chép kho chứa unique_ptr!
}
```

Trình biên dịch GCC 13.3 chặn lại ngay từ lúc build với chuỗi giải thích nguyên nhân dây chuyền cực kỳ mạch lạc:

```text
error: use of deleted function 'MyceliumDepot::MyceliumDepot(const MyceliumDepot&)'
   18 |     MyceliumDepot illegalCopy{src};
      |                                  ^
note: 'MyceliumDepot::MyceliumDepot(const MyceliumDepot&)' is implicitly deleted because the default definition would be ill-formed:
   53 | class MyceliumDepot {
      |       ^~~~~~~~~~~~~
error: use of deleted function 'std::unique_ptr<_Tp, _Dp>::unique_ptr(const std::unique_ptr<_Tp, _Dp>&) [with _Tp = BioHealth; _Dp = std::default_delete<BioHealth>]'
```

**Cách đọc thông báo lỗi như một kỹ sư C++ thực thụ (đọc từ dòng `error` xuống dòng `note`):**
1. Dòng đầu báo: *"Không thể gọi Copy Constructor của `MyceliumDepot` vì nó đã bị xóa (`deleted function`)."*
2. Dòng `note` giải thích vì sao anh không hề gõ `= delete` mà nó vẫn bị xóa: *"Hàm này bị xóa ngầm định (`implicitly deleted`) bởi vì bên trong `MyceliumDepot` có thành viên `std::unique_ptr<BioHealth>` vốn đã cấm sao chép (`unique_ptr(const unique_ptr&) = delete`)."*
3. **Cách xử lý đúng theo ý đồ thiết kế:**
   - Nếu anh chỉ muốn **quan sát/đọc thông tin** cái kho trong hàm: nhận tham chiếu hằng `const MyceliumDepot&` (không tạo bản sao!).
   - Nếu anh muốn **di tản/chuyển quyền sở hữu** cả cái kho sang biến mới: dùng `MyceliumDepot movedDepot{std::move(oldDepot)};` — vì *Rule of Zero* vẫn giữ nguyên cửa Move mở toang cho `MyceliumDepot`!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> Nhìn hàm sau:
> ```cpp
> HarvestBatch BuildStarterBatch() {
>     HarvestBatch b{"B-Start", "DUP-01", {"S1"}, 10};
>     return std::move(b);
> }
> ```
> Đoạn code trên dính bẫy nào và cách sửa đúng chỉ tốn 3 giây là gì?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> - Dính **Bẫy 1 (`-Wpessimizing-move`)**: bọc `std::move` quanh biến cục bộ `b` ở câu lệnh `return` làm trình biên dịch mất khả năng tối ưu Copy Elision (NRVO), biến một thao tác `0` chi phí thành `1` lần chạy Move thừa thãi!
> - **Cách sửa chuẩn:** Xóa `std::move`, chỉ viết gọn `return b;`.
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB: KIỂM CHỨNG ĐỊA CHỈ HEAP TRỰC TIẾP & HỆ THỐNG BÀN GIAO LÔ HÀNG RULE OF ZERO (16/16 PASS)

Toàn bộ mã nguồn của cả 2 bài Lab dưới đây là **100% Standard C++20 thuần túy**, không bỏ lược bất kỳ dòng nào, đã được biên dịch nghiêm ngặt với bộ cờ `-std=c++20 -Wall -Wextra -Wpedantic -Werror` và chạy đối chiếu đầu ra giống hệt nhau trên cả **3 chế độ**:
1. **Debug (`-g`)**
2. **Release (`-O2 -DNDEBUG`)**
3. **AddressSanitizer + UndefinedBehaviorSanitizer + LeakSanitizer (`-fsanitize=address,undefined -D_GLIBCXX_ASSERTIONS`)** — xác nhận `0` lỗi bộ nhớ và `0` byte rò rỉ!

---

### 17. Lab 01 (1 File Độc Lập): Đo Tận Tay Địa Chỉ Heap Giữa Copy vs Move, Chứng Minh 2 Ngộ Nhận `std::move` & Bẫy `~T() {}`

Ở Lab 01 này, ta dùng hàm `samples.data()` (trả về địa chỉ thật của dải phần tử trên Heap) để nhìn bằng chứng không thể chối cãi: khi nào một mảng Heap mới bị cấp phát (*Copy*), và khi nào đúng mảng Heap cũ được sang tên nguyên vẹn (*Move*).

#### Mã nguồn hoàn chỉnh: `poa33_lab1_copy_vs_move_and_rule_of_zero.cpp`

```cpp
// poa33_lab1_copy_vs_move_and_rule_of_zero.cpp
// Lab 01 - Bai 033: Chung minh co hoc Copy vs Move qua dia chi Heap data(),
// 3 ngo nhan pho bien ve std::move, va vi sao destructor rong pha hong Rule of Zero!
#include <cstdint>
#include <iostream>
#include <memory>
#include <string>
#include <utility>
#include <vector>

struct SporeSample {
    std::string code{};
    int grams{0};
};

// 1. LOP CHUAN RULE OF ZERO: Khong viet tay destructor, copy hay move -> Compiler tu sinh du ca 5!
class CleanRuleOfZeroCrate {
public:
    explicit CleanRuleOfZeroCrate(const std::string& label)
        : label_{label} {
        samples_.push_back(SporeSample{"THEITI-01", 15});
        samples_.push_back(SporeSample{"THEITI-02", 20});
    }

    std::uintptr_t HeapBufferAddr() const {
        return reinterpret_cast<std::uintptr_t>(samples_.data());
    }
    int SampleCount() const { return static_cast<int>(samples_.size()); }
    const std::string& Label() const { return label_; }

private:
    std::string label_{};
    std::vector<SporeSample> samples_{};
};

// 2. PHAN MAU AI HAY VIET: Them destructor rong ~BrokenEmptyDtorCrate() {} vo ich
//    -> Theo luat C++, tu viet destructor LAM TAT Move constructor tu sinh, ep std::move roi ve COPY!
class BrokenEmptyDtorCrate {
public:
    explicit BrokenEmptyDtorCrate(const std::string& label)
        : label_{label} {
        samples_.push_back(SporeSample{"THEITI-01", 15});
        samples_.push_back(SporeSample{"THEITI-02", 20});
    }

    ~BrokenEmptyDtorCrate() {
        // Rong toech khong lam gi ca, nhung am tham giet chet Move constructor tu sinh!
    }

    std::uintptr_t HeapBufferAddr() const {
        return reinterpret_cast<std::uintptr_t>(samples_.data());
    }
    int SampleCount() const { return static_cast<int>(samples_.size()); }

private:
    std::string label_{};
    std::vector<SporeSample> samples_{};
};

// 3. RULE OF ZERO VOI THANH VIEN MOVE-ONLY (std::unique_ptr):
//    Khong viet 1 dong dtor/copy/move nao -> Compiler tu khoa Copy va tu mo Move!
class BioCoreCarrier {
public:
    BioCoreCarrier(const std::string& carrierId, int coreEnergy)
        : carrierId_{carrierId},
          core_{std::make_unique<int>(coreEnergy)} {
    }

    bool HasCore() const { return core_ != nullptr; }
    int CoreEnergy() const { return (core_ != nullptr) ? *core_ : 0; }
    const std::string& CarrierId() const { return carrierId_; }

private:
    std::string carrierId_{};
    std::unique_ptr<int> core_{nullptr};
};

int main() {
    std::cout << "=== CANH 1: Sao chep gia tri (Copy) vs Chuyen tai nguyen (Move) tren std::vector ===\n";
    std::vector<SporeSample> original{};
    original.push_back(SporeSample{"SHARD-A", 15});
    original.push_back(SporeSample{"SHARD-B", 25});
    original.push_back(SporeSample{"SHARD-C", 30});

    const std::uintptr_t origAddr{
        reinterpret_cast<std::uintptr_t>(original.data())};

    // (A) COPY: Tao mang Heap moi, chep tung phan tu
    std::vector<SporeSample> copied{original};
    const std::uintptr_t copyAddr{
        reinterpret_cast<std::uintptr_t>(copied.data())};
    std::cout << "  [COPY] Mang Heap moi khac mang goc? "
              << ((copyAddr != origAddr) ? "DUNG (2 mang doc lap)" : "SAI")
              << " | original.size=" << original.size()
              << ", copied.size=" << copied.size() << "\n";

    // (B) MOVE: Sang ten con tro mang Heap trong tich tac O(1), KHONG cap phat mang moi!
    std::vector<SporeSample> moved{std::move(original)};
    const std::uintptr_t movedAddr{
        reinterpret_cast<std::uintptr_t>(moved.data())};
    std::cout << "  [MOVE] moved cam DUNG mang Heap cu? "
              << ((movedAddr == origAddr) ? "DUNG (0 byte phan tu bi chep!)" : "SAI")
              << " | moved.size=" << moved.size() << "\n";

    // Tai su dung bien da bi move bang cach clear() hoac gan gia tri moi RACH ROI:
    original.clear();
    original.push_back(SporeSample{"SHARD-FRESH", 10});
    std::cout << "  [REUSE] Sau khi clear() & nap moi, original lai dung an toan: size="
              << original.size() << " (" << original[0].code << ")\n";

    std::cout << "\n=== CANH 2: Hai ngo nhan kinh dien khi std::move KHONG chuyen tai nguyen ===\n";
    int plainCount{42};
    int movedCount{std::move(plainCount)}; // Kieu int khong co Heap -> y het phep chep!
    std::cout << "  (2a) std::move tren int: movedCount=" << movedCount
              << ", plainCount van=" << plainCount << " (khong nhanh hon copy!)\n";

    const std::vector<SporeSample> constLockedBatch{
        SporeSample{"CONST-1", 10}, SporeSample{"CONST-2", 20}};
    const std::uintptr_t constOrigAddr{
        reinterpret_cast<std::uintptr_t>(constLockedBatch.data())};
    // Vi constLockedBatch la CONST (cam rut ruot!), std::move(constLockedBatch) ROI VE COPY!
    std::vector<SporeSample> fromConst{std::move(constLockedBatch)};
    const std::uintptr_t fromConstAddr{
        reinterpret_cast<std::uintptr_t>(fromConst.data())};
    std::cout << "  (2b) std::move tren bien CONST: Co rut duoc mang Heap khong? "
              << ((fromConstAddr == constOrigAddr) ? "CO" : "KHONG (Am tham roi ve COPY!)") << "\n";

    std::cout << "\n=== CANH 3: Rule of Zero vs Destructor rong ~T() {} giet chet Move ===\n";
    CleanRuleOfZeroCrate cleanSrc{"CRATE-Clean"};
    const std::uintptr_t cleanBefore{cleanSrc.HeapBufferAddr()};
    CleanRuleOfZeroCrate cleanDst{std::move(cleanSrc)};
    std::cout << "  CleanRuleOfZeroCrate (0 dtor thu cong) -> Move that su? "
              << ((cleanDst.HeapBufferAddr() == cleanBefore) ? "CO (O(1) sang ten Heap!)" : "KHONG")
              << "\n";

    BrokenEmptyDtorCrate brokenSrc{"CRATE-BrokenDtor"};
    const std::uintptr_t brokenBefore{brokenSrc.HeapBufferAddr()};
    BrokenEmptyDtorCrate brokenDst{std::move(brokenSrc)};
    std::cout << "  BrokenEmptyDtorCrate (co ~T() {} rong) -> Move that su? "
              << ((brokenDst.HeapBufferAddr() == brokenBefore) ? "CO" : "KHONG (Bi giang cap thanh COPY!)")
              << "\n";

    std::cout << "\n=== CANH 4: Rule of Zero tu dong truyen tinh chat Move-Only cua unique_ptr ===\n";
    BioCoreCarrier carrierA{"DUP-CarrierA", 95};
    BioCoreCarrier carrierB{std::move(carrierA)};
    std::cout << "  Sau std::move: carrierA.HasCore()=" << (carrierA.HasCore() ? "CO" : "KHONG")
              << ", carrierB.CoreEnergy()=" << carrierB.CoreEnergy() << "\n";
    return 0;
}
```

---

### 18. Lệnh Biên Dịch & Kết Quả Thực Thi Đã Kiểm Chứng Của Lab 01

#### Lệnh biên dịch & chạy (Linux / GCC / Clang & Windows Visual Studio Developer Command Prompt)

```bash
# Trên Linux / macOS (GCC hoặc Clang):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 \
    poa33_lab1_copy_vs_move_and_rule_of_zero.cpp -o poa33_lab1
./poa33_lab1

# Trên Windows (Developer Command Prompt for VS 2022):
cl /EHsc /std:c++20 /W4 /WX poa33_lab1_copy_vs_move_and_rule_of_zero.cpp
poa33_lab1.exe
```

#### Kết quả chạy thực tế (đồng nhất 100% trên Debug, Release & ASan+LSan)

```text
=== CANH 1: Sao chep gia tri (Copy) vs Chuyen tai nguyen (Move) tren std::vector ===
  [COPY] Mang Heap moi khac mang goc? DUNG (2 mang doc lap) | original.size=3, copied.size=3
  [MOVE] moved cam DUNG mang Heap cu? DUNG (0 byte phan tu bi chep!) | moved.size=3
  [REUSE] Sau khi clear() & nap moi, original lai dung an toan: size=1 (SHARD-FRESH)

=== CANH 2: Hai ngo nhan kinh dien khi std::move KHONG chuyen tai nguyen ===
  (2a) std::move tren int: movedCount=42, plainCount van=42 (khong nhanh hon copy!)
  (2b) std::move tren bien CONST: Co rut duoc mang Heap khong? KHONG (Am tham roi ve COPY!)

=== CANH 3: Rule of Zero vs Destructor rong ~T() {} giet chet Move ===
  CleanRuleOfZeroCrate (0 dtor thu cong) -> Move that su? CO (O(1) sang ten Heap!)
  BrokenEmptyDtorCrate (co ~T() {} rong) -> Move that su? KHONG (Bi giang cap thanh COPY!)

=== CANH 4: Rule of Zero tu dong truyen tinh chat Move-Only cua unique_ptr ===
  Sau std::move: carrierA.HasCore()=KHONG, carrierB.CoreEnergy()=95
```

---

### 19. Lab 02 (Project 5 File Chuẩn Công Nghiệp): Bộ Đệm Thu Thập `FieldCollectorBuffer` & Kho Hạch Rễ `MyceliumDepot` Theo *Rule of Zero*

Ở Lab 02, ta lắp ghép một quy trình hoàn chỉnh của *Prototype of Devourer* với 3 thực thể dữ liệu tuân thủ **100% Rule of Zero** (không một dòng destructor, copy hay move thủ công nào!):
1. **`BioHealth`** (tái sử dụng nguyên vẹn từ Bài 026): hỗ trợ tự động cả Copy độc lập lẫn Move an toàn.
2. **`FieldCollectorBuffer`** (bộ đệm trên lưng `Duplio`): đặt cạnh nhau hai phương thức mang hai hợp đồng sở hữu trái ngược:
   - `CloneInspectionSnapshot() const` -> **Sao chép giá trị** (tạo bản sao cho trạm Radar, dữ liệu trên lưng `Duplio` vẫn nguyên vẹn).
   - `ExtractBatchForTransfer(nextBatchCode)` -> **Chuyển tài nguyên** (rút mảng Heap bàn giao ra ngoài, đồng thời **ngay lập tức tái lập `stagingBatch_` sang lô hàng mới sạch sẽ** để không bao giờ bỏ mặc biến thành viên ở trạng thái *moved-from* mập mờ!).
3. **`MyceliumDepot`** (kho lưu trữ tại `MyceliumNode`): cung cấp song song `ArchiveBatchByCopy(const HarvestBatch&)` và `ArchiveBatchByMove(HarvestBatch&&)`, đồng thời chứa `std::unique_ptr<BioHealth> guardianCore_` để minh chứng *Rule of Zero* tự động khóa Copy nhưng vẫn di tản mượt mà cả cái kho bằng `std::move(oldSector)`!

```mermaid
classDiagram
    class HarvestBatch {
        +string batchCode
        +string collectorTag
        +vector~string~ sampleIds
        +int totalTheitiGrams
        +SampleBufferAddress() uintptr_t
    }
    class FieldCollectorBuffer {
        -string collectorTag_
        -HarvestBatch stagingBatch_
        +RecordSample(sampleId, grams) bool
        +CloneInspectionSnapshot() HarvestBatch
        +ExtractBatchForTransfer(nextCode) HarvestBatch
    }
    class MyceliumDepot {
        -BioHealth depotHealth_
        -vector~HarvestBatch~ archivedBatches_
        -unique_ptr~BioHealth~ guardianCore_
        +ArchiveBatchByCopy(const HarvestBatch&) bool
        +ArchiveBatchByMove(HarvestBatch&&) bool
        +InstallGuardianCore(unique_ptr~BioHealth~) bool
    }
    FieldCollectorBuffer *-- HarvestBatch : "stagingBatch_ (Rule of Zero)"
    MyceliumDepot *-- BioHealth : "depotHealth_ (Value member)"
    MyceliumDepot *-- HarvestBatch : "archivedBatches_ (vector)"
    MyceliumDepot *-- BioHealth : "guardianCore_ (unique_ptr -> Move-Only!)"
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

#### File 3/5: `harvest_depot.h`

```cpp
#pragma once

#include <cstdint>
#include <memory>
#include <string>
#include <vector>

#include "bio_health.h"

// Goi lo mau vat thu thap ngoai bong toi (100% thanh vien tu quan -> Rule of Zero!):
// Ho tro tu dong ca Copy (khi can chup ban sao) lan Move (khi ban giao ve Kho Tong)!
struct HarvestBatch {
    std::string batchCode{"BATCH-00"};
    std::string collectorTag{"DUP-00"};
    std::vector<std::string> sampleIds{};
    int totalTheitiGrams{0};

    // Chi dung cho kiem thu / quan sat xem mang Heap cua sampleIds co doi dia chi khong
    std::uintptr_t SampleBufferAddress() const {
        return reinterpret_cast<std::uintptr_t>(sampleIds.data());
    }
};

// Bo dem thu gom tren lung Duplio (Rule of Zero!):
// Minh hoa ro su khac biet giua:
// 1. CloneInspectionSnapshot() const -> SAO CHEP GIA TRI (du lieu goc van thuoc ve Buffer)
// 2. ExtractBatchForTransfer(...)    -> CHUYEN TAI NGUYEN & TAI LAP TRANG THAI SACH!
class FieldCollectorBuffer {
public:
    FieldCollectorBuffer(const std::string& collectorTag, const std::string& initialBatchCode);

    bool RecordSample(const std::string& sampleId, int theitiGrams);

    // (A) Tao ban sao doc lap cho tram radar soi xet (Buffer van giu nguyen lo hang!)
    HarvestBatch CloneInspectionSnapshot() const;

    // (B) Rut toan bo lo hang ra de ban giao (Move) va lap tuc reset Buffer sang ma lo moi sach se!
    HarvestBatch ExtractBatchForTransfer(const std::string& nextBatchCode);

    const HarvestBatch& CurrentStagingBatch() const;
    int StagedSampleCount() const;
    int StagedTheitiGrams() const;

private:
    std::string collectorTag_{"DUP-00"};
    HarvestBatch stagingBatch_{};
};

// Kho luu tru tai Hach Re MyceliumNode (Rule of Zero!):
// - Chua BioHealth depotHealth_
// - Chua std::vector<HarvestBatch> archivedBatches_
// - Chua std::unique_ptr<BioHealth> guardianCore_ -> bien ca MyceliumDepot thanh Move-Only tu dong!
class MyceliumDepot {
public:
    MyceliumDepot(const std::string& depotCode, int maxHp, int maxShield);

    // Cach 1: Nap lo hang bang SAO CHEP (const HarvestBatch&) -> nguoi goi van giu ban goc
    bool ArchiveBatchByCopy(const HarvestBatch& batch);

    // Cach 2: Nap lo hang bang CHUYEN TAI NGUYEN (HarvestBatch&&) -> sang ten mang Heap O(1)!
    bool ArchiveBatchByMove(HarvestBatch&& batch);

    bool InstallGuardianCore(std::unique_ptr<BioHealth> core);

    int ArchivedBatchCount() const;
    int TotalArchivedTheitiGrams() const;
    const HarvestBatch* PeekBatchAt(int index) const;
    const BioHealth* ObserveGuardianCore() const;
    const BioHealth& DepotHealth() const;

private:
    BioHealth depotHealth_;
    std::vector<HarvestBatch> archivedBatches_{};
    std::unique_ptr<BioHealth> guardianCore_{nullptr};
};
```

#### File 4/5: `harvest_depot.cpp`

```cpp
#include "harvest_depot.h"

#include <utility>

FieldCollectorBuffer::FieldCollectorBuffer(
    const std::string& collectorTag,
    const std::string& initialBatchCode)
    : collectorTag_{collectorTag.empty() ? std::string{"DUP-00"} : collectorTag},
      stagingBatch_{
          initialBatchCode.empty() ? std::string{"BATCH-01"} : initialBatchCode,
          collectorTag_,
          {},
          0} {
}

bool FieldCollectorBuffer::RecordSample(const std::string& sampleId, int theitiGrams) {
    if (sampleId.empty() || theitiGrams <= 0) {
        return false;
    }
    stagingBatch_.sampleIds.push_back(sampleId);
    stagingBatch_.totalTheitiGrams += theitiGrams;
    return true;
}

HarvestBatch FieldCollectorBuffer::CloneInspectionSnapshot() const {
    // Sao chep gia tri: caller nhan 1 ban sao doc lap, stagingBatch_ KHONG DOI!
    return stagingBatch_;
}

HarvestBatch FieldCollectorBuffer::ExtractBatchForTransfer(
    const std::string& nextBatchCode) {
    // 1. Chuyen toan bo tai nguyen (vector sampleIds + chuoi) sang bien outgoing:
    HarvestBatch outgoing{std::move(stagingBatch_)};

    // 2. KY LUAT SAU MOVE: Khong de thanh vien stagingBatch_ o trang thai moved-from map mo!
    //    Gan ngay mot HarvestBatch moi sach se, ro rang 100% bat bien:
    const std::string resolvedNextCode{
        nextBatchCode.empty() ? std::string{"BATCH-NEXT"} : nextBatchCode};
    stagingBatch_ = HarvestBatch{resolvedNextCode, collectorTag_, {}, 0};

    // 3. Tra ve bien cuc bo: KHONG viet 'return std::move(outgoing);' de giu toi uu NRVO!
    return outgoing;
}

const HarvestBatch& FieldCollectorBuffer::CurrentStagingBatch() const {
    return stagingBatch_;
}

int FieldCollectorBuffer::StagedSampleCount() const {
    return static_cast<int>(stagingBatch_.sampleIds.size());
}

int FieldCollectorBuffer::StagedTheitiGrams() const {
    return stagingBatch_.totalTheitiGrams;
}

MyceliumDepot::MyceliumDepot(
    const std::string& depotCode,
    int maxHp,
    int maxShield)
    : depotHealth_{depotCode.empty() ? std::string{"DEPOT-00"} : depotCode,
                   maxHp,
                   maxShield} {
}

bool MyceliumDepot::ArchiveBatchByCopy(const HarvestBatch& batch) {
    if (!depotHealth_.IsAlive()) {
        return false;
    }
    if (batch.sampleIds.empty() || batch.totalTheitiGrams <= 0) {
        return false;
    }
    archivedBatches_.push_back(batch); // Goi Copy constructor cua HarvestBatch
    return true;
}

bool MyceliumDepot::ArchiveBatchByMove(HarvestBatch&& batch) {
    if (!depotHealth_.IsAlive()) {
        return false;
    }
    if (batch.sampleIds.empty() || batch.totalTheitiGrams <= 0) {
        return false;
    }
    // Chu y quan trong: ben trong ham, ten bien 'batch' la mot lvalue co ten,
    // nen phai truyen std::move(batch) vao push_back de kich hoat Move!
    archivedBatches_.push_back(std::move(batch));
    return true;
}

bool MyceliumDepot::InstallGuardianCore(std::unique_ptr<BioHealth> core) {
    if (!depotHealth_.IsAlive() || core == nullptr || !core->IsAlive()) {
        return false;
    }
    guardianCore_ = std::move(core);
    return true;
}

int MyceliumDepot::ArchivedBatchCount() const {
    return static_cast<int>(archivedBatches_.size());
}

int MyceliumDepot::TotalArchivedTheitiGrams() const {
    int total{0};
    for (const auto& batch : archivedBatches_) {
        total += batch.totalTheitiGrams;
    }
    return total;
}

const HarvestBatch* MyceliumDepot::PeekBatchAt(int index) const {
    if (index < 0 || index >= ArchivedBatchCount()) {
        return nullptr;
    }
    return &archivedBatches_[static_cast<std::size_t>(index)];
}

const BioHealth* MyceliumDepot::ObserveGuardianCore() const {
    return guardianCore_.get();
}

const BioHealth& MyceliumDepot::DepotHealth() const {
    return depotHealth_;
}
```

#### File 5/5: `copy_move_test_suite.cpp`

```cpp
#include "bio_health.h"
#include "harvest_depot.h"

#include <cstdint>
#include <iostream>
#include <memory>
#include <string>
#include <utility>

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
    std::cout << "=== POA33 LAB 02: BO KIEM THU 16 CA COPY, MOVE & RULE OF ZERO ===\n";
    TestSummary summary{};

    // CA-01: FieldCollectorBuffer khoi tao sach va tu choi mau vat rong / khoi luong <= 0
    {
        FieldCollectorBuffer buf{"DUP-33", "BATCH-01"};
        const bool badEmpty{buf.RecordSample("", 10)};
        const bool badNeg{buf.RecordSample("SHARD-X", -5)};
        const bool good{buf.RecordSample("SHARD-01", 15)};
        VerifyCase(
            summary,
            "CA-01",
            "FieldCollectorBuffer chan mau rong/am va ghi nhan mau hop le (1 mau, 15g)",
            !badEmpty && !badNeg && good
                && buf.StagedSampleCount() == 1
                && buf.StagedTheitiGrams() == 15);
    }

    // CA-02: CloneInspectionSnapshot() tao BAN SAO doc lap (khac dia chi Heap), Buffer giu nguyen
    {
        FieldCollectorBuffer buf{"DUP-33", "BATCH-01"};
        buf.RecordSample("SHARD-01", 15);
        buf.RecordSample("SHARD-02", 25);
        const std::uintptr_t stagingAddr{buf.CurrentStagingBatch().SampleBufferAddress()};

        HarvestBatch snapshot{buf.CloneInspectionSnapshot()};
        snapshot.sampleIds.push_back("RADAR-NOTE"); // Sua tren ban sao!

        VerifyCase(
            summary,
            "CA-02",
            "CloneInspectionSnapshot tao mang Heap moi; sua ban sao khong cham Buffer goc (2 mau)",
            snapshot.SampleBufferAddress() != stagingAddr
                && snapshot.sampleIds.size() == 3
                && buf.StagedSampleCount() == 2
                && buf.StagedTheitiGrams() == 40);
    }

    // CA-03: ExtractBatchForTransfer() CHUYEN TAI NGUYEN (giu nguyen dia chi Heap!) va reset Buffer!
    {
        FieldCollectorBuffer buf{"DUP-33", "BATCH-01"};
        buf.RecordSample("SHARD-01", 15);
        buf.RecordSample("SHARD-02", 25);
        const std::uintptr_t originalHeapAddr{
            buf.CurrentStagingBatch().SampleBufferAddress()};

        const HarvestBatch extracted{buf.ExtractBatchForTransfer("BATCH-02")};
        VerifyCase(
            summary,
            "CA-03",
            "ExtractBatchForTransfer sang ten dung mang Heap cu va reset Buffer sang BATCH-02 (0g)",
            extracted.SampleBufferAddress() == originalHeapAddr
                && extracted.batchCode == "BATCH-01"
                && extracted.totalTheitiGrams == 40
                && buf.CurrentStagingBatch().batchCode == "BATCH-02"
                && buf.StagedSampleCount() == 0
                && buf.StagedTheitiGrams() == 0);
    }

    // CA-04: Sau ExtractBatchForTransfer, Buffer tiep tuc thu thap lo thu 2 binh thuong 100%
    {
        FieldCollectorBuffer buf{"DUP-33", "BATCH-01"};
        buf.RecordSample("SHARD-01", 15);
        const HarvestBatch first{buf.ExtractBatchForTransfer("BATCH-02")};
        buf.RecordSample("SHARD-99", 50);
        VerifyCase(
            summary,
            "CA-04",
            "Buffer sau khi Extract tiep tuc thu gom lo BATCH-02 doc lap voi lo BATCH-01",
            first.totalTheitiGrams == 15
                && buf.StagedSampleCount() == 1
                && buf.StagedTheitiGrams() == 50);
    }

    // CA-05: ArchiveBatchByCopy sao chep lo hang vao kho -> nguoi goi van giu nguyen lo hang goc!
    {
        HarvestBatch localBatch{"BATCH-Copy", "DUP-01", {"S1", "S2"}, 30};
        const std::uintptr_t callerAddr{localBatch.SampleBufferAddress()};

        MyceliumDepot depot{"DEPOT-Alpha", 300, 50};
        const bool ok{depot.ArchiveBatchByCopy(localBatch)};
        const HarvestBatch* stored{depot.PeekBatchAt(0)};

        VerifyCase(
            summary,
            "CA-05",
            "ArchiveBatchByCopy cap phat mang Heap rieng trong kho; localBatch cua caller nguyen ven",
            ok
                && stored != nullptr
                && stored->SampleBufferAddress() != callerAddr
                && localBatch.sampleIds.size() == 2
                && depot.TotalArchivedTheitiGrams() == 30);
    }

    // CA-06: ArchiveBatchByMove sang ten TRUC TIEP mang Heap vao kho (0 copy phan tu!)
    {
        HarvestBatch transitBatch{"BATCH-Move", "DUP-02", {"S1", "S2", "S3"}, 60};
        const std::uintptr_t transitAddr{transitBatch.SampleBufferAddress()};

        MyceliumDepot depot{"DEPOT-Alpha", 300, 50};
        const bool ok{depot.ArchiveBatchByMove(std::move(transitBatch))};
        const HarvestBatch* stored{depot.PeekBatchAt(0)};

        // Ky luat sau move: gan gia tri moi sach se truoc khi dung lai transitBatch!
        transitBatch = HarvestBatch{"BATCH-Reset", "DUP-02", {}, 0};

        VerifyCase(
            summary,
            "CA-06",
            "ArchiveBatchByMove giu nguyen dia chi mang Heap (storedAddr == transitAddr, 0 copy!)",
            ok
                && stored != nullptr
                && stored->SampleBufferAddress() == transitAddr
                && stored->sampleIds.size() == 3
                && transitBatch.sampleIds.empty());
    }

    // CA-07: Ket noi truc tiep ExtractBatchForTransfer() -> ArchiveBatchByMove() (0 copy xuyen suot!)
    {
        FieldCollectorBuffer buf{"DUP-Express", "BATCH-Fast"};
        buf.RecordSample("THEITI-Prime", 45);
        buf.RecordSample("THEITI-Core", 55);
        const std::uintptr_t bornAddr{buf.CurrentStagingBatch().SampleBufferAddress()};

        MyceliumDepot depot{"DEPOT-Main", 400, 100};
        // Gia tri tra ve tam thoi (rvalue) tu Extract khop thang vao ArchiveBatchByMove(HarvestBatch&&)!
        const bool ok{depot.ArchiveBatchByMove(buf.ExtractBatchForTransfer("BATCH-Next"))};
        const HarvestBatch* inDepot{depot.PeekBatchAt(0)};

        VerifyCase(
            summary,
            "CA-07",
            "Day chuyen Buffer.Extract -> Depot.ArchiveByMove giu DUNG 1 mang Heap tu dau den cuoi!",
            ok
                && inDepot != nullptr
                && inDepot->SampleBufferAddress() == bornAddr
                && depot.TotalArchivedTheitiGrams() == 100);
    }

    // CA-08: Depot tu choi lo hang rong hoac khoi luong <= 0 o ca Copy lan Move
    {
        MyceliumDepot depot{"DEPOT-Guard", 200, 0};
        const HarvestBatch emptyBatch{"B-Empty", "DUP", {}, 0};
        const bool c1{depot.ArchiveBatchByCopy(emptyBatch)};
        const bool m1{depot.ArchiveBatchByMove(HarvestBatch{"B-Bad", "DUP", {"S1"}, 0})};
        VerifyCase(
            summary,
            "CA-08",
            "Depot tu choi lo hang rong hoac totalTheitiGrams <= 0",
            !c1 && !m1 && depot.ArchivedBatchCount() == 0);
    }

    // CA-09: Kiem bien PeekBatchAt tren Depot
    {
        MyceliumDepot depot{"DEPOT-Bounds", 200, 0};
        depot.ArchiveBatchByMove(HarvestBatch{"B-1", "DUP", {"S1"}, 20});
        VerifyCase(
            summary,
            "CA-09",
            "PeekBatchAt(-1) va PeekBatchAt(1) tra nullptr an toan, PeekBatchAt(0) hop le",
            depot.PeekBatchAt(-1) == nullptr
                && depot.PeekBatchAt(1) == nullptr
                && depot.PeekBatchAt(0) != nullptr);
    }

    // CA-10 & CA-11: Rule of Zero tren MyceliumDepot: tu dong di chuyen ca vector lan unique_ptr!
    {
        MyceliumDepot oldSector{"DEPOT-Sector1", 300, 40};
        oldSector.ArchiveBatchByMove(HarvestBatch{"B-1", "DUP-1", {"S1", "S2"}, 35});
        oldSector.ArchiveBatchByMove(HarvestBatch{"B-2", "DUP-2", {"S3"}, 25});
        oldSector.InstallGuardianCore(std::make_unique<BioHealth>("GUARD-Core", 150, 50));

        const std::uintptr_t batch0HeapAddr{
            oldSector.PeekBatchAt(0)->SampleBufferAddress()};
        const BioHealth* coreHeapAddr{oldSector.ObserveGuardianCore()};

        // Di tan toan bo Kho sang Sector moi bang Move constructor TU SINH (Rule of Zero)!
        MyceliumDepot evacuatedSector{std::move(oldSector)};

        VerifyCase(
            summary,
            "CA-10",
            "std::move(MyceliumDepot) chuyen nguyen 2 lo hang (60g) voi 0 byte sao chep mau vat",
            evacuatedSector.ArchivedBatchCount() == 2
                && evacuatedSector.TotalArchivedTheitiGrams() == 60
                && evacuatedSector.PeekBatchAt(0)->SampleBufferAddress() == batch0HeapAddr);

        VerifyCase(
            summary,
            "CA-11",
            "std::move(MyceliumDepot) chuyen luon unique_ptr guardianCore_ (oldSector ve nullptr!)",
            oldSector.ObserveGuardianCore() == nullptr
                && evacuatedSector.ObserveGuardianCore() == coreHeapAddr
                && evacuatedSector.ObserveGuardianCore()->CurrentHp() == 150);
    }

    // CA-12: std::move tren bien CONST HarvestBatch am tham roi ve COPY (chung minh thuc nghiem!)
    {
        const HarvestBatch frozenBatch{"B-Const", "DUP-Const", {"C1", "C2"}, 40};
        const std::uintptr_t frozenAddr{frozenBatch.SampleBufferAddress()};

        // std::move(frozenBatch) tao ra const HarvestBatch&& -> khong the goi Move ctor -> goi Copy ctor!
        const HarvestBatch copyFromConstMove{std::move(frozenBatch)};
        VerifyCase(
            summary,
            "CA-12",
            "std::move tren doi tuong const KHONG di chuyen Heap ma roi ve Copy (khac dia chi Heap)",
            copyFromConstMove.SampleBufferAddress() != frozenAddr
                && frozenBatch.sampleIds.size() == 2);
    }

    // CA-13: std::move dung mot minh khong co ben nhan -> KHONG thay doi bat ky du lieu nao!
    {
        HarvestBatch untouched{"B-Alone", "DUP", {"A", "B"}, 25};
        const std::uintptr_t addrBefore{untouched.SampleBufferAddress()};
        // Chi ep kieu rvalue roi bo day, khong ai rut ruot:
        (void)std::move(untouched);
        VerifyCase(
            summary,
            "CA-13",
            "Bieu thuc std::move(x) dung mot minh khong he di chuyen hay xoa du lieu cua x",
            untouched.SampleBufferAddress() == addrBefore
                && untouched.sampleIds.size() == 2
                && untouched.totalTheitiGrams == 25);
    }

    // CA-14: InstallGuardianCore tu choi nullptr va tu choi loi da hong (0 HP)
    {
        MyceliumDepot depot{"DEPOT-CoreCheck", 200, 0};
        auto deadCore{std::make_unique<BioHealth>("CORE-Dead", 30, 0)};
        deadCore->ApplyDamage(30);

        const bool okNull{depot.InstallGuardianCore(nullptr)};
        const bool okDead{depot.InstallGuardianCore(std::move(deadCore))};
        VerifyCase(
            summary,
            "CA-14",
            "InstallGuardianCore tu choi nullptr va loi 0 HP, giu ObserveGuardianCore() == nullptr",
            !okNull && !okDead && depot.ObserveGuardianCore() == nullptr);
    }

    // CA-15: Thay GuardianCore moi tu dong giai phong GuardianCore cu nho Rule of Zero / RAII
    {
        MyceliumDepot depot{"DEPOT-SwapCore", 200, 0};
        depot.InstallGuardianCore(std::make_unique<BioHealth>("CORE-V1", 100, 10));
        depot.InstallGuardianCore(std::make_unique<BioHealth>("CORE-V2", 180, 40));
        VerifyCase(
            summary,
            "CA-15",
            "InstallGuardianCore lan 2 thay the thanh cong CORE-V2 (180 HP, 0 leak)",
            depot.ObserveGuardianCore() != nullptr
                && depot.ObserveGuardianCore()->OwnerTag() == "CORE-V2"
                && depot.ObserveGuardianCore()->CurrentHp() == 180);
    }

    // CA-16: BioHealth (Rule of Zero) ho tro ca Copy doc lap lan Move an toan
    {
        BioHealth source{"DUP-Long-Owner-Tag-On-Heap-Buffer-33", 85, 20};
        BioHealth cloned{source};
        cloned.ApplyDamage(30); // 85/20 -> 75/0
        BioHealth transferred{std::move(cloned)};
        VerifyCase(
            summary,
            "CA-16",
            "BioHealth theo Rule of Zero: cloned doc lap voi source (85 HP), transferred nhan 75 HP",
            source.CurrentHp() == 85
                && source.BioShield() == 20
                && transferred.CurrentHp() == 75
                && transferred.OwnerTag() == "DUP-Long-Owner-Tag-On-Heap-Buffer-33");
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
    bio_health.cpp harvest_depot.cpp copy_move_test_suite.cpp -o poa33_lab2_rel
./poa33_lab2_rel

# 2. Chế độ AddressSanitizer + UBSan + LeakSanitizer (bắt lỗi bộ nhớ & rò rỉ Heap):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -O1 \
    -fsanitize=address,undefined -fno-omit-frame-pointer -D_GLIBCXX_ASSERTIONS \
    bio_health.cpp harvest_depot.cpp copy_move_test_suite.cpp -o poa33_lab2_san
ASAN_OPTIONS=detect_leaks=1 ./poa33_lab2_san

# 3. Trên Windows (Visual Studio 2022 Developer Command Prompt):
cl /EHsc /std:c++20 /W4 /WX bio_health.cpp harvest_depot.cpp copy_move_test_suite.cpp /Fe:poa33_lab2.exe
poa33_lab2.exe
```

#### Kết quả chạy thực tế (đồng nhất 100% trên Debug, Release & ASan+LSan)

```text
=== POA33 LAB 02: BO KIEM THU 16 CA COPY, MOVE & RULE OF ZERO ===
  [PASS] CA-01: FieldCollectorBuffer chan mau rong/am va ghi nhan mau hop le (1 mau, 15g)
  [PASS] CA-02: CloneInspectionSnapshot tao mang Heap moi; sua ban sao khong cham Buffer goc (2 mau)
  [PASS] CA-03: ExtractBatchForTransfer sang ten dung mang Heap cu va reset Buffer sang BATCH-02 (0g)
  [PASS] CA-04: Buffer sau khi Extract tiep tuc thu gom lo BATCH-02 doc lap voi lo BATCH-01
  [PASS] CA-05: ArchiveBatchByCopy cap phat mang Heap rieng trong kho; localBatch cua caller nguyen ven
  [PASS] CA-06: ArchiveBatchByMove giu nguyen dia chi mang Heap (storedAddr == transitAddr, 0 copy!)
  [PASS] CA-07: Day chuyen Buffer.Extract -> Depot.ArchiveByMove giu DUNG 1 mang Heap tu dau den cuoi!
  [PASS] CA-08: Depot tu choi lo hang rong hoac totalTheitiGrams <= 0
  [PASS] CA-09: PeekBatchAt(-1) va PeekBatchAt(1) tra nullptr an toan, PeekBatchAt(0) hop le
  [PASS] CA-10: std::move(MyceliumDepot) chuyen nguyen 2 lo hang (60g) voi 0 byte sao chep mau vat
  [PASS] CA-11: std::move(MyceliumDepot) chuyen luon unique_ptr guardianCore_ (oldSector ve nullptr!)
  [PASS] CA-12: std::move tren doi tuong const KHONG di chuyen Heap ma roi ve Copy (khac dia chi Heap)
  [PASS] CA-13: Bieu thuc std::move(x) dung mot minh khong he di chuyen hay xoa du lieu cua x
  [PASS] CA-14: InstallGuardianCore tu choi nullptr va loi 0 HP, giu ObserveGuardianCore() == nullptr
  [PASS] CA-15: InstallGuardianCore lan 2 thay the thanh cong CORE-V2 (180 HP, 0 leak)
  [PASS] CA-16: BioHealth theo Rule of Zero: cloned doc lap voi source (85 HP), transferred nhan 75 HP
----------------------------------------------------------------------
KET QUA: 16/16 PASS
```

---

# CHẶNG 6 — PHẦN VI & VII. QUY TRÌNH LÀM VIỆC VỚI AI, 8 BÀI TẬP THỰC CHIẾN & CHECKLIST NGHIỆM THU BÀI 033

### 21. Quy Trình Phối Hợp Cùng AI Ở Bài 033: Bắt AI So Sánh 2 Đoạn Nạp Kho & Truy Vết Quyền Sở Hữu Heap

Đúng với yêu cầu thực hành của Bài 033 (*"AI so sánh hai đoạn chuyển danh sách vào kho; anh giải thích dữ liệu thuộc về đâu; chỉ đọc hoặc sửa một tình huống có thật, chưa viết đủ bộ copy/move thủ công"*), mỗi khi anh nghi ngờ một đoạn code nạp danh sách vào kho đang âm thầm sao chép tốn kém hay dùng sai biến sau khi move, hãy giao cho AI mẫu lệnh kiểm toán 4 điểm sau:

```text
Anh đang rà soát cơ chế Copy/Move và Rule of Zero (Standard C++20, Bài 033 POA96).
Hãy đối chiếu hai đoạn code nạp danh sách vào kho dưới đây theo đúng 4 câu hỏi:
1. Có tổng cộng bao nhiêu lần cấp phát mảng Heap mới (Copy O(N)) và bao nhiêu lần sang tên con trỏ Heap (Move O(1)) từ lúc dữ liệu rời biến nguồn đến khi nằm yên trong vector của kho?
2. Sau khi lời gọi hàm kết thúc, mảng dữ liệu gốc thuộc quyền sở hữu của ai, và biến nguồn ở bên ngoài đang ở trạng thái gì (nguyên vẹn hay moved-from)?
3. Lớp chứa dữ liệu có vô tình tự viết destructor rỗng, copy hay move thủ công làm gãy Rule of Zero hoặc có dòng `return std::move(local)` gây `-Wpessimizing-move` không?
4. Chỉ đề xuất bản sửa tối giản theo Rule of Zero (KHÔNG tự viết bộ 5 hàm Rule of Five thủ công khi thành viên đều là STL/RAII).
```

**3 câu hỏi phản biện nhanh của riêng anh trước khi duyệt code AI trả về:**
1. *"AI có thêm `const` vào biến nguồn rồi lại gọi `std::move` trên chính biến `const` đó không?"* (Nếu có -> đang tự lừa mình, thực chất là Copy!).
2. *"Sau dòng `std::move(x)`, AI có còn đọc tiếp `x.sampleIds[0]` hay giả định `x.totalTheitiGrams == 0` mà chưa gán lại giá trị mới không?"* (Nếu có -> vi phạm hợp đồng *valid but unspecified*!).
3. *"Bên trong hàm nhận tham số theo giá trị hoặc `T&&`, AI đã nhớ truyền `std::move(param)` ở bước đẩy cuối cùng vào `vector` chưa?"*

---

### 22. Tám Bài Tập Tự Luyện Thực Chiến (`Bài A – Bài H`)

Anh hãy tự suy luận trên giấy hoặc nhẩm luồng đi của con trỏ Heap trước khi bấm mở đáp án kiểm chứng nhé!

---

#### Bài A (Truy vết địa chỉ mảng Heap qua chuỗi lệnh Copy -> Move -> Gán mới)
Cho đoạn code đã chạy kiểm chứng sau:

```cpp
HarvestBatch a{"B-A", "DUP-A", {"T1", "T2"}, 30};
const std::uintptr_t addrA{a.SampleBufferAddress()};

HarvestBatch b{a};
HarvestBatch c{std::move(a)};
a = HarvestBatch{"B-Reborn", "DUP-A", {"T9"}, 10};
```

Hãy xác định kết quả đúng/sai (`1` hoặc `0`) và giá trị của 5 biểu thức sau khi chạy hết dòng cuối:
1. `b.SampleBufferAddress() == addrA`
2. `c.SampleBufferAddress() == addrA`
3. `b.sampleIds.size()` và `c.sampleIds.size()`
4. Sau dòng `HarvestBatch c{std::move(a)};` (trước khi gán lại `B-Reborn`), mảng Heap tại `addrA` thuộc quyền sở hữu của biến nào?
5. Việc gán lại `a = HarvestBatch{"B-Reborn", ...};` sau khi `a` đã bị move có hợp lệ và an toàn 100% không? Giá trị `a.batchCode` lúc cuối bằng gì?

<details>
<summary>👉 Bấm để xem lời giải kiểm chứng Bài A</summary>

Kết quả kiểm chứng thực tế trên GCC 13.3 + ASan (`bSameHeap=0 cSameHeap=1 bSize=2 cSize=2 aRebornCode=B-Reborn`):
1. **`b.SampleBufferAddress() == addrA` là `0` (Sai):** Vì `HarvestBatch b{a};` truyền lvalue `a` -> gọi **Copy Constructor**, cấp phát một mảng Heap mới hoàn toàn cho `b`.
2. **`c.SampleBufferAddress() == addrA` là `1` (Đúng):** Vì `HarvestBatch c{std::move(a)};` ép `a` sang rvalue -> gọi **Move Constructor**, rút thẳng con trỏ mảng Heap `@addrA` từ `a` sang cho `c` (`0` phần tử nào phải chép lại!).
3. **`b.sampleIds.size() == 2` và `c.sampleIds.size() == 2`** (hai mảng Heap riêng biệt: `b` cầm bản sao, `c` cầm bản gốc `@addrA`).
4. Mảng Heap tại `addrA` **thuộc quyền sở hữu duy nhất của `c`**.
5. **Hoàn toàn hợp lệ và an toàn 100%!** Hợp đồng *valid but unspecified* bảo đảm đối tượng đã bị move có thể hủy hoặc **gán đè một giá trị mới trọn vẹn**. Sau khi gán mới, `a.batchCode` bằng `"B-Reborn"` và `a.sampleIds.size()` bằng `1`.
</details>

---

#### Bài B (Bắt 3 ngộ nhận về `std::move` trong một hàm ngắn)
Một đồng đội mới học `std::move` quá hào hứng nên chỗ nào cũng nhét `std::move` vào như sau:

```cpp
HarvestBatch PrepareEmergencyBatch(const HarvestBatch& templateBatch, int bonusGrams) {
    int bonus{std::move(bonusGrams)};                     // Dòng (1)
    HarvestBatch result{std::move(templateBatch)};        // Dòng (2)
    result.totalTheitiGrams += bonus;
    return std::move(result);                             // Dòng (3)
}
```

Hãy phân tích từng dòng `(1)`, `(2)`, `(3)`: dòng nào vô ích, dòng nào đánh lừa người đọc (tưởng Move nhưng thật ra là Copy), và dòng nào **làm code chạy chậm hơn**? Viết lại hàm chuẩn C++20 sạch gọn nhất!

<details>
<summary>👉 Bấm để xem lời giải Bài B</summary>

1. **Dòng `(1)` (`std::move(bonusGrams)` trên kiểu `int`):** **Vô ích 100%!** `int` chỉ có `4 bytes` nằm thẳng trên Stack, không quản lý tài nguyên Heap nào. Move một `int` chính là chép `4 bytes` y hệt Copy, chỉ làm rối mắt người đọc.
2. **Dòng `(2)` (`std::move(templateBatch)` trên tham chiếu hằng `const HarvestBatch&`):** **Đánh lừa nguy hiểm!** Vì `templateBatch` mang khóa `const`, `std::move(templateBatch)` tạo ra kiểu `const HarvestBatch&&`. Move Constructor `HarvestBatch(HarvestBatch&&)` từ chối nhận `const`, nên trình biên dịch **âm thầm rơi về gọi Copy Constructor**! Viết `std::move` ở đây khiến đồng đội tưởng đang Move `O(1)` nhưng thực chất là Copy `O(N)`.
3. **Dòng `(3)` (`return std::move(result);`):** **Phản tác dụng — làm code chậm đi (`-Wpessimizing-move`)!** Nó phá hỏng cơ chế tối ưu Copy Elision (NRVO) vốn tốn `0` Copy và `0` Move của trình biên dịch.

**Hàm viết lại chuẩn C++20 trung thực và tối ưu tuyệt đối:**
```cpp
HarvestBatch PrepareEmergencyBatch(const HarvestBatch& templateBatch, int bonusGrams) {
    HarvestBatch result{templateBatch}; // Trung thuc: tao ban sao tu mau const
    result.totalTheitiGrams += bonusGrams;
    return result;                      // De trinh bien dich kich hoat NRVO (0 copy, 0 move!)
}
```
</details>

---

#### Bài C (Hợp đồng trạng thái sau khi Move — Bẫy giả định số nguyên tự về `0`!)
Đọc kỹ đoạn code xử lý lô hàng sau khi bàn giao dưới đây và tìm **lỗi logic nghiêm trọng**:

```cpp
HarvestBatch outgoing{"B-10", "DUP-05", {"SHARD-1", "SHARD-2"}, 50};
depot.ArchiveBatchByMove(std::move(outgoing));

// Lập trình viên nghĩ: "outgoing đã bị move hết vào kho rồi,
// nên tiếp tục dùng luôn biến outgoing để cộng dồn lô tiếp theo!"
outgoing.sampleIds.push_back("SHARD-New");
outgoing.totalTheitiGrams += 20;
std::cout << "Khoi luong lo moi: " << outgoing.totalTheitiGrams << "\n";
```

1. Sau dòng `depot.ArchiveBatchByMove(std::move(outgoing));`, thành viên kiểu cơ bản `outgoing.totalTheitiGrams` (kiểu `int`) bằng `0` hay vẫn bằng `50`? Vì sao?
2. Kết quả in ra sẽ bị sai lệch thế nào và cách sửa đúng kỷ luật sau khi move là gì?

<details>
<summary>👉 Bấm để xem lời giải Bài C</summary>

1. **`outgoing.totalTheitiGrams` VẪN BẰNG `50`!**
   - Move Constructor tự sinh (*Rule of Zero*) của `HarvestBatch` sẽ gọi Move trên từng thành viên một:
     - Với `std::vector<std::string> sampleIds`: nó rút con trỏ mảng Heap và đặt `outgoing.sampleIds` về rỗng.
     - Nhưng với `int totalTheitiGrams`: phép Move của kiểu cơ bản `int` chỉ đơn giản là **chép con số `50` sang biến đích** và **giữ nguyên con số `50` ở biến nguồn** (C++ không tự tốn chu kỳ CPU đi xóa các biến `int` về `0`!).
2. **Hậu quả bug:** Lô mới chỉ có `1` mẫu vật `"SHARD-New"` nặng `20g`, nhưng `outgoing.totalTheitiGrams` lại bị cộng dồn thành `50 + 20 = 70g` (khống thêm `50g` ma!), đồng thời `batchCode` vẫn mang mã cũ `"B-10"` (hoặc chuỗi rỗng không xác định)!
3. **Cách sửa chuẩn kỷ luật:** Không bao giờ đọc tiếp hay cộng dồn nối tiếp trên biến vừa bị move! Trước khi tái sử dụng, phải **gán lại một trạng thái mới trọn vẹn**:
   ```cpp
   outgoing = HarvestBatch{"B-11", "DUP-05", {}, 0};
   outgoing.sampleIds.push_back("SHARD-New");
   outgoing.totalTheitiGrams += 20; // Chuan xac 20g!
   ```
</details>

---

#### Bài D (AI Code Review — Phẫu thuật lớp bị AI phá gãy *Rule of Zero*)
AI sinh cho anh lớp lưu nhật ký radar của Hạch Rễ như sau:

```cpp
class RadarScanHistory {
public:
    explicit RadarScanHistory(const std::string& sectorName)
        : sectorName_{sectorName} {
    }

    // AI tự thêm destructor để "in comment cho rõ vòng đời":
    ~RadarScanHistory() {
        // Nothing to clean up manually, vector handles itself
    }

    void AddPing(const std::string& pingText) {
        pings_.push_back(pingText);
    }

private:
    std::string sectorName_{};
    std::vector<std::string> pings_{};
};
```

Khi hệ thống chứa hàng trăm `RadarScanHistory` bên trong một `std::vector<RadarScanHistory> allSectors` và `allSectors` nở rộng sức chứa (*reallocation*), chuyện gì xảy ra với hàng vạn chuỗi trong `pings_`? Hãy sửa lớp trên về chuẩn *Rule of Zero*!

<details>
<summary>👉 Bấm để xem lời giải Bài D</summary>

- **Chẩn đoán thảm họa hiệu năng ngầm:**
  - Vì AI tự tay khai báo `~RadarScanHistory() {}`, trình biên dịch C++ **tắt không tự sinh Move Constructor (`noexcept`)** cho `RadarScanHistory`.
  - Mỗi khi `std::vector<RadarScanHistory> allSectors` đầy và phải cấp phát mảng mới lớn hơn trên Heap, `std::vector` muốn di chuyển các phần tử cũ sang nhà mới bằng Move `O(1)`. Nhưng vì `RadarScanHistory` đã mất Move Constructor, `std::vector` buộc phải **dùng Copy Constructor sao chép lại từng chuỗi một trong hàng vạn chuỗi `pings_`** rồi hủy bản cũ!
- **Bản sửa chuẩn Rule of Zero (xóa bỏ hoàn toàn destructor rỗng):**
  ```cpp
  class RadarScanHistory {
  public:
      explicit RadarScanHistory(const std::string& sectorName)
          : sectorName_{sectorName} {
      }

      void AddPing(const std::string& pingText) {
          pings_.push_back(pingText);
      }

  private:
      std::string sectorName_{};
      std::vector<std::string> pings_{};
  };
  ```
  Chỉ cần xóa đúng 3 dòng destructor vô tích sự kia, trình biên dịch lập tức tự sinh Move Constructor `noexcept`, giúp `allSectors` nở rộng bằng cách sang tên con trỏ `O(1)` nhanh gấp hàng nghìn lần!
</details>

---

#### Bài E (Đối chiếu 2 đoạn chuyển danh sách vào kho — Đếm số lần cấp phát mảng Heap!)
Xét hai hàm nạp lô hàng và lời gọi thực tế đã được kiểm chứng trong trình biên dịch của chúng ta:

```cpp
// Đoạn 1:
void IntakeSlowCopy(std::vector<HarvestBatch>& warehouse, HarvestBatch batch) {
    warehouse.push_back(batch);
}

// Đoạn 2:
void IntakeFastMove(std::vector<HarvestBatch>& warehouse, HarvestBatch&& batch) {
    warehouse.push_back(std::move(batch));
}
```

Giả sử `w1` và `w2` đã có sẵn chỗ trống (`reserve(4)`), hãy truy vết hai lời gọi:
- **Lời gọi 1:** `HarvestBatch s1{"B-1", "DUP", {"X1", "X2"}, 20}; IntakeSlowCopy(w1, s1);`
- **Lời gọi 2:** `HarvestBatch s2{"B-2", "DUP", {"Y1", "Y2"}, 20}; IntakeFastMove(w2, std::move(s2));`

1. Ở **Lời gọi 1**, mảng `sampleIds` bị **Copy (`O(N)`) mấy lần** trước khi nằm yên trong `w1[0]`? Sau lời gọi, `w1[0].SampleBufferAddress() == s1Addr` là `0` hay `1`?
2. Ở **Lời gọi 2**, mảng `sampleIds` bị **Copy mấy lần** và **Move (`O(1)`) mấy lần**? Sau lời gọi, `w2[0].SampleBufferAddress() == s2Addr` là `0` hay `1`?

<details>
<summary>👉 Bấm để xem lời giải kiểm chứng Bài E</summary>

Kết quả chạy kiểm chứng thực tế (`SlowKeptHeap=0 FastKeptHeap=1`):
1. **Ở Lời gọi 1 (`IntakeSlowCopy(w1, s1)`):** Bị **Copy tốn kém tới `2` lần liên tiếp!**
   - **Copy lần 1:** Truyền lvalue `s1` vào tham số theo giá trị `HarvestBatch batch` -> tạo bản sao thứ nhất trên Heap cho `batch`.
   - **Copy lần 2:** Bên trong thân hàm lại viết `warehouse.push_back(batch)` (quên `std::move(batch)`) -> chép tiếp bản sao thứ hai trên Heap vào `w1[0]`, rồi lúc thoát hàm lại phải `delete[]` mảng Heap tạm của `batch`!
   - Do đó `w1[0].SampleBufferAddress() == s1Addr` bằng **`0`** (khác địa chỉ Heap gốc).
2. **Ở Lời gọi 2 (`IntakeFastMove(w2, std::move(s2))`):** **`0` lần Copy, chỉ `1` lần Move `O(1)` duy nhất!**
   - Lúc truyền tham số: `HarvestBatch&& batch` chỉ là một **tham chiếu** bám vào `s2` (`0` Copy, `0` Move).
   - Dòng `warehouse.push_back(std::move(batch));` thực hiện **đúng `1` lần Move `O(1)`**, sang tên trực tiếp mảng Heap `@s2Addr` từ `s2` thẳng vào `w2[0]`!
   - Do đó `w2[0].SampleBufferAddress() == s2Addr` bằng **`1`** (đúng mảng Heap gốc nằm yên tại chỗ từ đầu chí cuối!).
</details>

---

#### Bài F (Giải mã thông báo lỗi biên dịch khi lớp chứa thành viên Move-Only)
Anh thiết kế lớp `DuplioSquad` theo đúng *Rule of Zero*:

```cpp
class DuplioSquad {
private:
    std::string squadName_{"Alpha"};
    std::vector<std::unique_ptr<BioHealth>> members_{};
};
```

1. Tại sao `std::vector<std::unique_ptr<BioHealth>>` tự bản thân nó không thể bị Copy, kéo theo cả `DuplioSquad` cũng bị khóa Copy (`implicitly deleted`)?
2. Nếu anh có hàm `void InspectSquad(DuplioSquad squad)` và gọi `InspectSquad(mySquad);`, trình biên dịch sẽ báo lỗi ngay! Hãy sửa chữ ký hàm `InspectSquad` cho hai nhu cầu:
   - **(2a)** Hàm chỉ cần đọc thông tin đội hình, sau khi hàm chạy xong `mySquad` bên ngoài vẫn thuộc về người gọi.
   - **(2b)** Hàm tiếp nhận luôn quyền sở hữu toàn bộ đội hình để giải tán hoặc sáp nhập vào căn cứ mới (`mySquad` bên ngoài nhượng lại hoàn toàn).

<details>
<summary>👉 Bấm để xem lời giải Bài F</summary>

1. Một `std::vector<T>` chỉ sao chép được khi kiểu phần tử `T` bên trong nó sao chép được. Vì phần tử ở đây là `std::unique_ptr<BioHealth>` (vốn khóa cứng Copy để bảo vệ quyền sở hữu độc quyền), nên phép Copy của vector này không hợp lệ, và theo *Rule of Zero*, trình biên dịch tự động đánh dấu `DuplioSquad(const DuplioSquad&) = delete` (*implicitly deleted*).
2. Sửa chữ ký đúng chuẩn hợp đồng sở hữu:
   - **(2a) Chỉ quan sát, không chiếm quyền sở hữu:** Nhận tham chiếu hằng `void InspectSquad(const DuplioSquad& squad)` -> gọi tự nhiên `InspectSquad(mySquad);` (`0` copy, `0` move, `mySquad` nguyên vẹn).
   - **(2b) Chuyển giao hẳn quyền sở hữu đội hình:** Nhận theo giá trị `void AbsorbSquad(DuplioSquad squad)` (hoặc `DuplioSquad&&`) và tại nơi gọi viết tường minh `AbsorbSquad(std::move(mySquad));` -> kích hoạt Move Constructor tự sinh của `DuplioSquad`, sang tên toàn bộ vector `members_` trong `O(1)`!
</details>

---

#### Bài G (Thiết kế 1 phương thức thực tế: Rút nhật ký khẩn cấp từ Hộp Đen mà không vỡ bất biến)
Cho lớp hộp đen của `Duplio` đang viết dở dưới đây:

```cpp
class DuplioBlackBox {
public:
    explicit DuplioBlackBox(const std::string& ownerId)
        : ownerId_{ownerId.empty() ? std::string{"DUP-00"} : ownerId} {
    }

    void LogEvent(const std::string& entry) {
        if (!entry.empty()) {
            events_.push_back(entry);
        }
    }

    // TODO: Viết phương thức FlushAllEvents():
    // - Trả về toàn bộ std::vector<std::string> sự kiện hiện có bằng cách CHUYỂN TÀI NGUYÊN (0 copy chuỗi!)
    // - Ngay sau khi gọi xong, DuplioBlackBox vẫn phải ở trạng thái SẠCH RÕ RÀNG:
    //   ownerId_ KHÔNG ĐỔI, events_ RỖNG SẴN SÀNG nhận LogEvent mới!
    std::vector<std::string> FlushAllEvents();

private:
    std::string ownerId_{"DUP-00"};
    std::vector<std::string> events_{};
};
```

Hãy viết thân hàm `FlushAllEvents()` chỉ trong 3–4 dòng code chuẩn C++20 (không dính `-Wpessimizing-move`, không làm hỏng `ownerId_`, đảm bảo `events_` sạch 100%)!

<details>
<summary>👉 Bấm để xem lời giải Bài G</summary>

```cpp
std::vector<std::string> DuplioBlackBox::FlushAllEvents() {
    // 1. Sang ten mang Heap cua events_ sang bien cuc bo outgoing (O(1), khong dung toi ownerId_!):
    std::vector<std::string> outgoing{std::move(events_)};

    // 2. Goi clear() tren events_ de dam bao bang hop dong 100% rang events_.empty() == true
    //    (khong phu thuoc vao trang thai "unspecified", san sang cho LogEvent tiep theo!):
    events_.clear();

    // 3. Tra ve bien cuc bo (KHONG boc std::move de giu NRVO!):
    return outgoing;
}
```
*(Ghi chú tinh tế: Nhờ tách riêng việc `std::move(events_)` chỉ trên thành viên `events_`, thành viên `ownerId_` không hề bị chạm vào; kèm thêm `events_.clear()` tốn `O(1)` vì mảng đã trống sẵn, ta khóa chặt 100% bất biến của `DuplioBlackBox`!)*
</details>

---

#### Bài H (Thực hành Visual Studio Debugger — Tận mắt nhìn Con Trỏ Mảng Heap Nhảy Sang Biến Mới!)
Khi anh mở `poa33_lab1_copy_vs_move_and_rule_of_zero.cpp` trên **Visual Studio 2022**:
1. Đặt một **Breakpoint (`F9`)** tại dòng `std::vector<SporeSample> copied{original};` (dòng 89 của Lab 01).
2. Bấm **`F5`** để chạy Debug, mở cửa sổ **Watch 1** và gõ vào 4 biểu thức theo dõi sau:
   - `original.size()` và `original.data()`
   - `copied.size()` và `copied.data()`
   - `moved.size()` và `moved.data()`
3. Bấm **`F10` (Step Over)** từng dòng qua dòng `copied{original}` rồi qua dòng `moved{std::move(original)}`: hãy mô tả chính xác con số địa chỉ hex của `.data()` thay đổi như thế nào ở 2 bước bấm `F10` đó!

<details>
<summary>👉 Bấm để đối chiếu kết quả quan sát trên Visual Studio Debugger</summary>

1. **Trước khi bấm `F10` đầu tiên:** Giả sử `original.size()` là `3` và `original.data()` hiển thị một địa chỉ Heap cụ thể (ví dụ `0x000001e4a2b04080`).
2. **Sau cú bấm `F10` qua dòng `copied{original}` (Copy):**
   - `original.size()` vẫn là `3`, `original.data()` vẫn giữ nguyên `0x000001e4a2b04080`.
   - `copied.size()` là `3`, nhưng `copied.data()` mang **một địa chỉ Heap hoàn toàn khác** (ví dụ `0x000001e4a2b04920`) -> hai dải nhớ riêng biệt trên RAM!
3. **Sau cú bấm `F10` qua dòng `moved{std::move(original)}` (Move):**
   - `moved.data()` hiện lên **TRÙNG KHỚP TỪNG CHỮ SỐ HEX (`0x000001e4a2b04080`)** với địa chỉ cũ của `original.data()`!
   - Cùng khoảnh khắc đó, `original.data()` nhảy về `0x0000000000000000` (`nullptr`) và `original.size()` nhảy về `0`!
   - Nhìn thấy tận mắt con số địa chỉ hex nhảy từ `original` sang `moved` trong cửa sổ Watch là khoảnh khắc anh không bao giờ còn mơ hồ về Move Semantics nữa!
</details>

---

### Bảng Checklist Tự Kiểm Nghiệm Thu Bài 033

Trước khi bước sang Bài 034, anh tự tích kiểm 6 tiêu chí cốt lõi sau:

- [ ] **Phân biệt từ gốc bộ nhớ:** Giải thích được *Copy* trên `std::vector` cấp phát mảng Heap mới và chép từng phần tử (`O(N)`), còn *Move* chỉ sang tên `3` con trỏ quản lý trên Stack (`O(1)`, `0` phần tử bị chép) rồi đưa biến nguồn về rỗng an toàn.
- [ ] **Hiểu đúng bản chất `std::move`:** Biết chắc `std::move(x)` tự nó không di chuyển byte nào mà chỉ là phép ép kiểu sang rvalue (`T&&`); nếu không có hàm nhận rvalue tiêu thụ thì dữ liệu của `x` đứng yên không đổi.
- [ ] **Không vướng 3 ngộ nhận về `std::move`:** Nhận ra ngay `std::move` trên kiểu cơ bản (`int`, `double`) không nhanh hơn Copy; `std::move` trên biến `const` âm thầm rơi về Copy; và `return std::move(local);` làm mất tối ưu Copy Elision (`-Wpessimizing-move`).
- [ ] **Tuân thủ hợp đồng sau khi Move (*Valid but Unspecified*):** Không bao giờ đọc tiếp dữ liệu cũ hay cộng dồn trên biến vừa bị move; nếu cần dùng lại biến đó thì luôn `clear()` hoặc gán mới một giá trị trọn vẹn trước.
- [ ] **Nhớ quy tắc biến có tên trong hàm `T&&`:** Bên trong thân hàm `void Fn(HarvestBatch&& batch)`, bản thân biểu thức tên biến `batch` là lvalue, nên khi đẩy tiếp vào `vector` phải viết `vec.push_back(std::move(batch))`.
- [ ] **Thiết kế lớp theo *Rule of Zero*:** Khi mọi thành viên trong lớp đều là kiểu cơ bản hoặc kiểu tự quản RAII (`std::string`, `std::vector`, `std::unique_ptr`, `BioHealth`...), tuyệt đối không viết destructor rỗng `~T() {}` để trình biên dịch tự động sinh trọn bộ Destructor/Copy/Move tối ưu nhất.

---

> 🚀 **Điểm đến tiếp theo — Bài 034: Đọc template và kiểu từ thư viện (`vector<T>`, `unique_ptr<T>`, `auto`, `using` & Function Template đơn giản)**
> Từ Bài 017 và Bài 030 đến nay, anh đã dùng quen tay những cặp ngoặc nhọn `<...>` như `std::vector<HarvestBatch>` hay `std::unique_ptr<BioHealth>`. Ở **Bài 034**, chúng ta sẽ giải mã tận gốc "khuôn đúc kiểu" **Template** của C++: cách đọc không sợ hãi những chữ ký kiểu dài ngoằng trong tài liệu thư viện chuẩn (và sau này là API của Unreal Engine 5 như `TArray<T>`, `TUniquePtr<T>`, `Cast<T>`), cách dùng bí danh kiểu `using` cho code sáng sủa, và cách đọc hiểu một hàm template nhỏ gọn!
