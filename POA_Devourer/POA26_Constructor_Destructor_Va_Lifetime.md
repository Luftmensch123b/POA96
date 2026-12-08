# PATH OF AWAKENING — BÀI 026: CONSTRUCTOR, DESTRUCTOR VÀ LIFETIME
**Constructor & Member Initializer List · Default Constructor & `= default` · Thứ tự Khởi tạo Theo Khai báo · Delegating Constructor · `explicit` · Destructor `~T()` · Vòng đời Đối tượng (*Object Lifetime*) trên Stack · Đối tượng Tạm · Bẫy Dùng Object Ngoài Thời Gian Sống (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Phần 04 — Đối tượng và tài nguyên an toàn (*Nền dùng được — Bài thứ 2/8*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:** Bài 011 (phạm vi biến `{}` và vòng đời biến cục bộ), Bài 021 (tham chiếu `T&`, `const T&` và bẫy tham chiếu treo), Bài 023 (`assert` & ca thử), Bài 025 (`class`, `private`/`public`, bất biến lớp, `method const`, con trỏ ẩn `this`).
- **Ràng buộc phạm vi của Bài 026:** **Chưa tự quản lý bộ nhớ cấp phát tay** — toàn bài **không dùng `new`/`delete`**. Mọi đối tượng sống trên *Stack* (biến cục bộ) hoặc là thành viên của đối tượng khác.
- **Đích cần đạt của Bài 026:**
  1. Viết được **Constructor** dùng **Member Initializer List** để đối tượng **hợp lệ ngay từ khoảnh khắc chào đời** (xóa sổ kiểu "khai báo trước, nhớ gọi `ConfigurePool` sau" của Bài 025).
  2. Hiểu chính xác **thứ tự khởi tạo thành viên** (theo thứ tự *khai báo*), dùng được **Delegating Constructor** và **`explicit`**.
  3. Hiểu **Destructor** và **vòng đời đối tượng**: dự đoán đúng **khi nào** và **theo thứ tự nào** các object được tạo/hủy trong phạm vi lồng nhau, vòng lặp, đối tượng tạm và đối tượng có thành viên.
  4. Nhận diện và giải thích được **vì sao không được dùng object ngoài thời gian sống** qua 4 bẫy thực tế đã kiểm chứng bằng GCC 13 và AddressSanitizer.

> [!TIP]
> **Nhịp tự học gợi ý (Chia 6 Chặng × 20–25 phút):**
> Bài 025 đã trao cho `BioHealth` một lớp màng `private` bảo vệ bất biến. Nhưng màng bọc đó vẫn có một khe hở ở **khoảnh khắc sinh ra**: `BioHealth scout{};` tạo ra một sinh vật mang tên tạm `"Unassigned-Entity"`, và chỉ trở thành `Duplio-DUP09` khi ai đó *nhớ* gọi `ConfigurePool(...)`. Bài 026 bịt khe hở đó bằng **Constructor**, rồi đi tiếp tới đầu kia của sự sống: **Destructor** — nơi C++ tự động dọn dẹp mọi đối tượng ngay khi chúng rời phạm vi, theo một trật tự chính xác tuyệt đối mà anh sẽ học cách dự đoán trước khi chạy.

---

## Bản đồ 6 Chặng Tự Học — Bài 026

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :--- | :--- |
| **Chặng 1** | **Phần I** | Lỗ hổng khởi tạo hai bước, giải phẫu Constructor, Member Initializer List vs gán trong thân, Default Constructor biến mất & `= default` | `01 – 04` | ~20 phút |
| **Chặng 2** | **Phần II** | Constructor không có giá trị trả về thì báo lỗi thế nào (chiến lược kẹp biên), thứ tự khởi tạo theo khai báo (`-Wreorder`), Delegating Constructor, `explicit` | `05 – 08` | ~25 phút |
| **Chặng 3** | **Phần III** | Giải phẫu Destructor, vòng đời & phạm vi trên Stack (LIFO), thứ tự tạo/hủy thành viên, đối tượng tạm chết ở cuối biểu thức | `09 – 12` | ~20 phút |
| **Chặng 4** | **Phần IV** | 4 bẫy dùng object ngoài thời gian sống: trả tham chiếu biến cục bộ, tham chiếu vào thành viên của đối tượng tạm, bóng ma sao chép, thành viên chưa khởi tạo + Rule of Zero | `13 – 16` | ~25 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** Lab 01 truy vết vòng đời 6 cảnh & Lab 02 project 3 file kèm 14 ca thử Constructor/Lifetime chạy sạch Debug/Release | `17 – 20` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Quy trình AI thêm log tạo/hủy & anh dự đoán trước, 8 bài tập (truy vết, bắt lỗi, AI review, Debugger Call Stack) + đáp án & Checklist | `21 – 22` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. CONSTRUCTOR: ĐỐI TƯỢNG HỢP LỆ NGAY TỪ KHOẢNH KHẮC CHÀO ĐỜI

### 01. Lỗ Hổng "Khởi Tạo Hai Bước" Còn Sót Lại Từ Bài 025

Ở Bài 025, để có một chiến binh `Duplio` `80 HP`, `25 Shield`, chúng ta phải viết **hai câu lệnh rời nhau**:

```cpp
BioHealth duplioScout{};                                   // Bước 1: sinh ra với giá trị mặc định
duplioScout.ConfigurePool("Duplio-DUP09", 80, 80, 25, 25); // Bước 2: nhớ cấu hình lại
```

Kiểu **khởi tạo hai bước (*two-phase initialization*)** này để lại ba vết nứt:

1. **Quên bước 2 vẫn biên dịch xanh:** Nếu ai đó (hoặc AI) chỉ viết dòng 1, `duplioScout` vẫn hợp lệ *về kỹ thuật* (`100/100 HP`, tên `"Unassigned-Entity"`), nhưng **sai về gameplay**: một `Duplio` trinh sát lại trâu như hạch rễ, và log chiến dịch ghi tên một sinh vật vô danh.
2. **Khoảng thời gian "sống sai danh tính":** Giữa dòng 1 và dòng 2, đối tượng đã tồn tại với chỉ số không mong muốn. Trong project lớn, giữa hai dòng đó có thể chen vào hàng chục dòng code khác đọc nhầm trạng thái tạm.
3. **Đối tượng `const` bị kẹt vĩnh viễn ở giá trị mặc định:**
   ```cpp
   const BioHealth gateCore{};                          // Muốn lõi cổng thành bất biến suốt trận
   gateCore.ConfigurePool("NODE-Gate", 500, 500, 0, 0); // ❌ LỖI BIÊN DỊCH: ConfigurePool không phải method const!
   ```
   Một đối tượng `const` chỉ gọi được `method const` (Bài 025, Mục 10), nên **không có cách nào cấu hình nó sau khi sinh ra**. Muốn có `const BioHealth` mang chỉ số riêng, ta **bắt buộc** phải truyền chỉ số vào **ngay lúc khai báo**.

Lời giải của C++ cho cả ba vết nứt là **Constructor (hàm khởi tạo)**:

```cpp
const BioHealth gateCore{"NODE-Gate", 500, 0}; // ✅ Một dòng duy nhất: sinh ra là đúng danh tính, đúng chỉ số, và const được!
```

---

### 02. Giải Phẫu Constructor: Hàm Đặc Biệt Chạy Đúng Một Lần Khi Đối Tượng Ra Đời

**Constructor** (*hàm khởi tạo*, viết tắt *ctor*) là một **phương thức đặc biệt** mà C++ **tự động gọi đúng một lần** khi một đối tượng được tạo ra. Nhiệm vụ duy nhất của nó: **đưa vùng nhớ thô của đối tượng về trạng thái thỏa mãn mọi bất biến lớp**.

| Đặc điểm | Constructor | Method thường (Bài 025) |
| :--- | :--- | :--- |
| **Tên hàm** | **Trùng y hệt tên `class`** (`BioHealth(...)`) | Tên tùy ý (`ApplyDamage`, `CurrentHp`) |
| **Kiểu trả về** | **Không có**, kể cả `void` cũng không được viết | Bắt buộc có (`int`, `bool`, `void`, ...) |
| **Ai gọi?** | **C++ tự gọi** tại câu lệnh khai báo đối tượng | Lập trình viên gọi tường minh `obj.Method()` |
| **Gọi bao nhiêu lần?** | **Đúng 1 lần** trong cả đời đối tượng | Bao nhiêu lần cũng được |
| **Nạp chồng (*overload*)** | Được: nhiều constructor khác danh sách tham số | Được |
| **`const` ở đuôi** | **Không được** (constructor luôn phải ghi vào đối tượng) | Có thể (`method const`) |

**Luồng chạy thực tế khi CPU gặp dòng `BioHealth scout{"Duplio-DUP11", 80, 25};`:**

```mermaid
flowchart TD
    S1["1. Chừa sẵn sizeof(BioHealth) bytes trên Stack frame của hàm hiện tại (vùng nhớ thô, chưa phải object)"]
    S2["2. Chọn constructor khớp danh sách đối số: BioHealth(const std::string&, int, int)"]
    S3["3. Khởi tạo TỪNG thành viên theo THỨ TỰ KHAI BÁO trong class (dùng Member Initializer List nếu có, nếu không dùng giá trị {} mặc định)"]
    S4["4. Chạy phần thân {...} của constructor (lúc này mọi thành viên đã sống)"]
    S5["5. Constructor hoàn tất: VÒNG ĐỜI của scout chính thức BẮT ĐẦU"]
    S1 --> S2 --> S3 --> S4 --> S5
```

> [!IMPORTANT]
> **Định nghĩa chuẩn về vòng đời (*lifetime*):** Theo chuẩn C++, vòng đời của một đối tượng kiểu `class` **bắt đầu khi constructor chạy xong** và **kết thúc khi destructor bắt đầu chạy**. Ngoài khoảng đó, vùng nhớ có thể vẫn còn, nhưng **đối tượng thì không** — mọi thao tác đọc/ghi lên nó là *hành vi không xác định (undefined behavior — UB)*: chương trình có thể chạy "có vẻ đúng", in ra rác, hoặc sập, và kết quả có thể đổi giữa Debug/Release hay giữa hai lần chạy.

---

### 03. Member Initializer List: Khởi Tạo Thật Sự vs "Gán Lại Sau Khi Đã Sinh"

Có hai cách viết constructor nhìn qua tưởng tương đương, nhưng **bản chất bộ nhớ khác nhau hoàn toàn**:

```cpp
// ❌ CÁCH A: Gán trong thân constructor
BioHealth::BioHealth(const std::string& ownerTag, int maxHp, int maxShield) {
    ownerTag_ = ownerTag;   // Lúc này ownerTag_ ĐÃ được tạo xong rồi (bằng "Unassigned-Entity")!
    maxHp_ = maxHp;         // -> đây là phép GÁN ĐÈ, không phải khởi tạo
    // ...
}

// ✅ CÁCH B: Member Initializer List (danh sách khởi tạo thành viên)
BioHealth::BioHealth(const std::string& ownerTag, int maxHp, int maxShield)
    : ownerTag_{ownerTag},   // Thành viên được SINH RA trực tiếp với giá trị này
      maxHp_{maxHp},
      currentHp_{maxHp},
      maxShield_{maxShield},
      bioShield_{maxShield} {
    // Thân constructor: dành cho việc phụ (log, assert), không phải để khởi tạo
}
```

**Member Initializer List** là đoạn bắt đầu bằng dấu **`:`** nằm giữa dấu `)` của danh sách tham số và dấu `{` của thân hàm, gồm các mục `tenThanhVien_{giaTri}` cách nhau bởi dấu phẩy.

Hãy lần theo **Bước 3 và Bước 4** của sơ đồ ở Mục 02:
- Ở **Bước 3**, *mọi* thành viên đều **phải** được tạo ra — nếu anh không ghi nó trong initializer list, C++ dùng giá trị `{}` mặc định ở phần khai báo `private` (ví dụ `ownerTag_{"Unassigned-Entity"}`).
- Khi CPU bước vào **Bước 4** (dấu `{` của thân), tất cả thành viên **đã sống**. Một phép `ownerTag_ = ownerTag;` lúc này là **gán đè** lên một `std::string` đã được dựng xong.

**Hậu quả của Cách A:**

| Tiêu chí | Cách A — gán trong thân | Cách B — Member Initializer List |
| :--- | :--- | :--- |
| `std::string ownerTag_` | Dựng chuỗi `"Unassigned-Entity"` rồi **vứt đi**, gán chuỗi mới (làm việc 2 lần) | Dựng **1 lần** đúng chuỗi cần thiết |
| Thành viên `const` (`const std::string id_;`) | ❌ **Lỗi biên dịch** — không thể gán vào hằng | ✅ Khởi tạo được |
| Thành viên tham chiếu (`int& counter_;`) | ❌ **Lỗi biên dịch** — tham chiếu phải gắn ngay khi sinh | ✅ Khởi tạo được |
| Đối tượng được bảo đảm hợp lệ ở dấu `{`? | Không — thân hàm thấy trạng thái "tạm" | Có |

Hai lỗi biên dịch ở bảng trên đã được em kiểm chứng thật bằng GCC 13.3 với `-std=c++20 -Wall -Wextra -Wpedantic -Werror`:

```text
// Thành viên tham chiếu int& counter_ không có trong initializer list:
error: uninitialized reference member in 'int&' [-fpermissive]

// Thành viên const std::string id_ bị gán trong thân constructor:
error: no match for 'operator=' (operand types are 'const std::string' ... and 'const std::string' ...)
```

Lý do gốc nối thẳng về **Bài 021**: một tham chiếu **bắt buộc phải gắn vào biến thật ngay lúc sinh ra** và không bao giờ gắn lại được; một hằng `const` **chỉ nhận giá trị đúng một lần lúc sinh ra**. Mà "lúc sinh ra" của thành viên chính là **Bước 3 — initializer list**, không phải thân hàm.

> **Quy tắc thép của Bài 026:** Mọi thành viên cần giá trị khác mặc định đều được khởi tạo trong **Member Initializer List**. Thân constructor chỉ dùng cho việc phụ trợ như `AssertInvariant()` hoặc in log.

---

### 04. Bẫy "Default Constructor Biến Mất" & Từ Khóa `= default`

Ở Bài 025, `BioHealth scout{};` biên dịch được dù anh không viết constructor nào. Đó là vì C++ **tự sinh ngầm** một **default constructor** (*constructor mặc định* — constructor không nhận tham số nào) nếu lớp chưa khai báo constructor nào.

Nhưng ngay khi anh viết **một constructor bất kỳ có tham số**, C++ kết luận: *"Lập trình viên đã tự quyết cách sinh đối tượng, mình không tự sinh constructor rỗng nữa."* Kết quả:

```cpp
class BioHealth {
public:
    BioHealth(const std::string& tag, int maxHp, int maxShield); // Chỉ khai báo constructor 3 tham số
    // ...
};

BioHealth scout{}; // ❌ LỖI BIÊN DỊCH
```

```text
error: no matching function for call to 'BioHealth::BioHealth(<brace-enclosed initializer list>)'
```

Bẫy này rất hay nổ khi anh thêm constructor vào một lớp **đã được dùng ở nhiều chỗ** với cú pháp `T obj{};`, hoặc khi đặt `BioHealth` làm thành viên của lớp khác mà không truyền đối số.

**Hai cách xử lý đúng:**
1. **Nếu trạng thái mặc định có ý nghĩa** (ví dụ một đối tượng `"Unassigned-Entity"` `100/100` vẫn thỏa mọi bất biến), khai báo tường minh:
   ```cpp
   BioHealth() = default; // "Hãy sinh constructor mặc định như cũ, dùng các giá trị {} ở phần private"
   ```
   `= default` nghĩa là: *"Trình biên dịch ơi, hãy tự viết phần thân chuẩn cho tôi"*. Constructor này khởi tạo mỗi thành viên bằng giá trị `{}` mặc định của nó.
2. **Nếu đối tượng không có trạng thái mặc định hợp lý** (ví dụ một liên kết rễ bắt buộc phải biết hai đầu nối), **cố ý không khai báo** default constructor — để trình biên dịch chặn mọi chỗ tạo đối tượng thiếu thông tin. Đây là một quyết định thiết kế, không phải thiếu sót.

**Quan hệ giữa giá trị `{}` mặc định và initializer list:** Khi một constructor ghi `maxHp_{maxHp}` trong initializer list, giá trị đó **thay thế** giá trị `{100}` ở phần khai báo. Giá trị `{100}` chỉ được dùng ở những constructor **không nhắc tới** `maxHp_` (như `BioHealth() = default;`).

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> 1. Vì sao `const BioHealth gate{}; gate.ConfigurePool(...)` không biên dịch được, còn `const BioHealth gate{"NODE-Gate", 500, 0};` lại được?
> 2. Một lớp có thành viên `int& liveCounter_;`. Anh có thể gán `liveCounter_ = counter;` trong thân constructor không? Vì sao?
>
> <details>
> <summary>💡 Bấm để đối chiếu đáp án</summary>
>
> 1. `ConfigurePool` là method không-`const`, mà đối tượng `const` chỉ gọi được method `const` — nên sau khi sinh ra, `gate` không thể được cấu hình lại. Constructor thì khác: nó chạy **trong lúc** đối tượng được dựng (trước khi tính `const` có hiệu lực), nên là con đường duy nhất để một đối tượng `const` mang chỉ số riêng.
> 2. **Không.** Tham chiếu phải được gắn vào biến thật **ngay lúc sinh ra** (Bài 021), và thời điểm sinh ra của thành viên là ở Member Initializer List. Tới thân constructor, `liveCounter_` lẽ ra đã phải được gắn rồi — GCC báo `uninitialized reference member`. Phải viết `: liveCounter_{counter}`.
> </details>

---

# CHẶNG 2 — PHẦN II. THIẾT KẾ CONSTRUCTOR CHẶT CHẼ

### 05. Constructor Không Có Giá Trị Trả Về — Vậy Báo Lỗi Đầu Vào Thế Nào?

`ConfigurePool` ở Bài 025 trả về `bool` để báo *"dữ liệu sai, tôi từ chối"*. Constructor thì **không có kiểu trả về**. Vậy khi ai đó viết `BioHealth broken{"", -20, 999, -5, 50};`, constructor phản ứng ra sao?

C++ có ba chiến lược, và mỗi chiến lược thuộc một giai đoạn khác nhau của lộ trình:

| Chiến lược | Cách làm | Ưu điểm | Nhược điểm | Dùng ở POA96 |
| :--- | :--- | :--- | :--- | :--- |
| **1. Kẹp biên (*sanitize / clamp*)** | Constructor tự sửa mọi đầu vào về miền hợp lệ gần nhất và ghi lại cờ `sanitized_` | Đối tượng **luôn** hợp lệ; không cần cơ chế mới | Lỗi đầu vào bị "nuốt" nếu không ai kiểm tra cờ | ✅ **Dùng ngay ở Bài 026** |
| **2. Ném ngoại lệ (*exception*)** | Constructor `throw` khi đầu vào sai, đối tượng không được sinh ra | Không thể vô tình dùng đối tượng sai | Cần học cơ chế `try`/`catch` và an toàn ngoại lệ | Chưa dùng (nằm ngoài phạm vi bài này) |
| **3. Hàm nhà máy (*factory*) trả về "có thể rỗng"** | Một hàm kiểm tra trước, chỉ tạo đối tượng khi hợp lệ | Lỗi tường minh ở kiểu trả về | Cần công cụ thư viện chuẩn chưa học | Chưa dùng (sẽ gặp khi đọc C++ hiện đại) |

Ở Bài 026, `BioHealth` dùng **chiến lược 1** với luật kẹp biên cụ thể như sau:

| Tham số đầu vào | Miền hợp lệ | Luật kẹp biên trong constructor |
| :--- | :--- | :--- |
| `ownerTag` | Không rỗng | Rỗng → thay bằng `"Unassigned-Entity"` |
| `maxHp` | `>= 1` | `< 1` → kẹp thành `1` |
| `initialHp` | `[1, maxHp_]` (**sinh ra phải còn sống**) | Kẹp vào đoạn `[1, maxHp_]` |
| `maxShield` | `>= 0` | `< 0` → kẹp thành `0` |
| `initialShield` | `[0, maxShield_]` | Kẹp vào đoạn `[0, maxShield_]` |
| *(cờ ghi nhận)* `sanitized_` | — | `true` nếu **bất kỳ** tham số nào bị sửa |

Để kẹp gọn một giá trị vào đoạn `[lo, hi]`, ta dùng hàm chuẩn **`std::clamp(value, lo, hi)`** trong `<algorithm>` (có từ C++17): trả về `lo` nếu `value < lo`, trả về `hi` nếu `value > hi`, ngược lại trả về chính `value`.

> [!WARNING]
> **Tiền điều kiện của `std::clamp`:** bắt buộc `lo <= hi`. Nếu `lo > hi`, kết quả là *undefined behavior*. Vì vậy `maxHp_` phải được kẹp về `>= 1` **trước**, rồi mới dùng làm cận trên trong `std::clamp(initialHp, 1, maxHp_)`. Đây chính là lý do thứ tự khởi tạo ở Mục 06 quan trọng đến vậy.

**Bảng truy vết kẹp biên với 4 lời gọi constructor:**

| Lời gọi | `ownerTag_` | `maxHp_` | `currentHp_` | `maxShield_` | `bioShield_` | `sanitized_` |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `{"DUP-Alpha", 80, 80, 25, 25}` | `"DUP-Alpha"` | `80` | `80` | `25` | `25` | `false` |
| `{"", 60, 60, 0, 0}` | `"Unassigned-Entity"` | `60` | `60` | `0` | `0` | `true` |
| `{"DUP-Dead", 80, 0, 0, 0}` | `"DUP-Dead"` | `80` | **`1`** | `0` | `0` | `true` |
| `{"INV-Gate", 200, 200, 40, 90}` | `"INV-Gate"` | `200` | `200` | `40` | **`40`** | `true` |

---

### 06. Thứ Tự Khởi Tạo = Thứ Tự KHAI BÁO, Không Phải Thứ Tự Viết Trong Initializer List

Đây là luật mà rất nhiều người dùng C++ nhiều năm vẫn hiểu sai:

> **Các thành viên luôn được khởi tạo theo đúng thứ tự chúng được KHAI BÁO trong `class`.** Thứ tự anh viết trong Member Initializer List **không có tác dụng gì** đối với thứ tự chạy.

Lý do nằm ở bộ nhớ: thành viên khai báo trước nằm ở địa chỉ thấp hơn trong đối tượng, và destructor phải hủy chúng theo thứ tự ngược lại **một cách cố định**, bất kể đối tượng được tạo ra bằng constructor nào. Nếu mỗi constructor được tự chọn thứ tự khởi tạo riêng, destructor sẽ không biết phải hủy theo thứ tự nào.

**Ca bẫy kinh điển** — đọc một thành viên **chưa được sinh ra**:

```cpp
class Pool {
public:
    explicit Pool(int maxHp)
        : currentHp_{maxHp_},  // Viết TRƯỚC trong list, nhưng đọc maxHp_ lúc nó CHƯA được khởi tạo?
          maxHp_{maxHp} {
    }
private:
    int maxHp_{100};     // Khai báo thứ 1 -> được khởi tạo THỨ 1
    int currentHp_{100}; // Khai báo thứ 2 -> được khởi tạo THỨ 2
};
```

Ở ví dụ này, may mắn là `maxHp_` khai báo trước nên được khởi tạo trước, `currentHp_{maxHp_}` đọc được giá trị `80`. Nhưng initializer list đang **đánh lừa người đọc**. GCC với `-Wall` bắt được ngay (đã kiểm chứng):

```text
error: 'Pool::currentHp_' will be initialized after [-Werror=reorder]
error:   'int Pool::maxHp_' [-Werror=reorder]
error:   when initialized here [-Werror=reorder]
```

Còn nếu một ngày ai đó **đảo thứ tự khai báo** (đưa `currentHp_` lên trên `maxHp_` cho "đẹp"), `currentHp_{maxHp_}` sẽ đọc một `int` **chưa được khởi tạo** — giá trị rác, *undefined behavior*.

**Ba quy tắc an toàn:**
1. **Viết initializer list đúng thứ tự khai báo** (bật `-Wall` / `/W4` để trình biên dịch canh giúp).
2. **Chỉ đọc thành viên khai báo phía trên** thành viên đang khởi tạo. Trong `BioHealth`, `currentHp_{std::clamp(initialHp, 1, maxHp_)}` hợp lệ vì `maxHp_` khai báo ngay phía trên `currentHp_`.
3. **Ghi chú tường minh ở phần `private`** khi có phụ thuộc thứ tự, để không ai vô tình đảo dòng:
   ```cpp
   // THỨ TỰ KHAI BÁO = THỨ TỰ KHỞI TẠO (currentHp_ phụ thuộc maxHp_, bioShield_ phụ thuộc maxShield_)
   std::string ownerTag_{"Unassigned-Entity"};
   int maxHp_{100};
   int currentHp_{100};
   int maxShield_{0};
   int bioShield_{0};
   bool sanitized_{false};
   ```

---

### 07. Delegating Constructor: Một Nguồn Sự Thật Duy Nhất Cho Luật Kẹp Biên

`BioHealth` cần hai cách sinh ra phổ biến:
- **Đầy máu, đầy giáp** (đa số `Duplio` mới ấp, `Invader` mới đổ bộ): `BioHealth{"DUP-Alpha", 80, 25}`.
- **Chỉ số tùy chỉnh** (hạch rễ đang bị thương, `Duplio` sinh ra từ bể ấp thiếu sinh khối): `BioHealth{"NODE-Root", 300, 270, 50, 10}`.

Nếu viết hai constructor độc lập, luật kẹp biên ở Mục 05 sẽ bị **chép hai lần** — sửa một chỗ quên chỗ kia là lệch luật. C++11 trở đi cho phép **Delegating Constructor** (*constructor ủy quyền*): một constructor **gọi sang constructor khác của cùng lớp** ngay trong initializer list:

```cpp
// Constructor 3 tham số: "sinh ra đầy" = chuyển cho constructor 5 tham số với initialHp = maxHp, initialShield = maxShield
BioHealth::BioHealth(const std::string& ownerTag, int maxHp, int maxShield)
    : BioHealth{ownerTag, maxHp, maxHp, maxShield, maxShield} {
}
```

**Luồng chạy của `BioHealth scout{"DUP-Alpha", 80, 25};`:**
1. Constructor 3 tham số được chọn.
2. Initializer list của nó **chuyển toàn bộ việc khởi tạo** sang constructor 5 tham số `{"DUP-Alpha", 80, 80, 25, 25}`.
3. Constructor 5 tham số khởi tạo mọi thành viên + chạy thân (`AssertInvariant()`).
4. Quay lại chạy thân của constructor 3 tham số (ở đây rỗng).

**Hai luật của Delegating Constructor:**
- Khi đã ủy quyền, initializer list **chỉ được chứa đúng lời ủy quyền đó** — không được viết thêm `maxHp_{...}` bên cạnh.
- **Không được ủy quyền vòng tròn** (A gọi B, B gọi lại A) — chương trình sẽ đệ quy vô hạn lúc chạy.

---

### 08. `explicit`: Chặn Chuyển Đổi Ngầm Qua Constructor Một Tham Số

Một constructor **nhận đúng một tham số** có một tác dụng phụ ít ai để ý: C++ được phép dùng nó để **tự động chuyển đổi ngầm** kiểu tham số sang kiểu lớp.

```cpp
class SporeCarapace {
public:
    SporeCarapace(int thickness) : thickness_{thickness} {} // KHÔNG có explicit
    int Thickness() const { return thickness_; }
private:
    int thickness_{0};
};

int ArmorRating(const SporeCarapace& carapace) { return carapace.Thickness(); }

ArmorRating(12); // Biên dịch được! C++ ngầm tạo một SporeCarapace tạm từ số 12
```

Dòng `ArmorRating(12)` trông như truyền một con số "12" bâng quơ — người đọc không thấy có một đối tượng `SporeCarapace` nào được tạo ra cả. Khi lớp có log, cấp tài nguyên hoặc kiểm tra bất biến, những chuyển đổi ngầm như vậy làm luồng chạy khó lần theo.

Thêm từ khóa **`explicit`** trước constructor một tham số để **cấm chuyển đổi ngầm**:

```cpp
explicit SporeCarapace(int thickness) : thickness_{(thickness < 0) ? 0 : thickness} {}

ArmorRating(12);                 // ❌ Lỗi biên dịch (đã kiểm chứng):
                                 // error: invalid initialization of reference of type
                                 // 'const SporeCarapace&' from expression of type 'int'
ArmorRating(SporeCarapace{12});  // ✅ Tường minh: người đọc thấy rõ một đối tượng được tạo
```

> **Quy tắc mặc định (C++ Core Guidelines C.46):** Mọi constructor **một tham số** đều nên gắn `explicit`, trừ khi anh **cố ý** muốn kiểu đó được chuyển đổi ngầm.

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Một lớp khai báo `int currentHp_{100};` **trước** `int maxHp_{100};`. Constructor viết `: maxHp_{maxHp}, currentHp_{maxHp_}`. Khi gọi với `maxHp = 80`, `currentHp_` nhận giá trị gì, và vì sao `-Wall` cảnh báo?
>
> <details>
> <summary>💡 Bấm để đối chiếu đáp án</summary>
>
> Thành viên khởi tạo theo **thứ tự khai báo**: `currentHp_` được khởi tạo **trước**, lúc đó `maxHp_` **chưa được khởi tạo**. Vì initializer list có ghi `maxHp_{maxHp}`, giá trị mặc định `{100}` của `maxHp_` **không được dùng** — `currentHp_` đọc phải một `int` chưa khởi tạo, giá trị là **rác (*undefined behavior*)**, không phải `80` cũng không chắc là `100`. `-Wreorder` cảnh báo vì thứ tự viết trong list khác thứ tự khai báo. Sửa: đưa `maxHp_` lên khai báo trước, hoặc khởi tạo `currentHp_` trực tiếp từ tham số đã kẹp biên.
> </details>

---

# CHẶNG 3 — PHẦN III. DESTRUCTOR VÀ VÒNG ĐỜI ĐỐI TƯỢNG

### 09. Giải Phẫu Destructor: Đầu Kia Của Sự Sống

**Destructor** (*hàm hủy*, viết tắt *dtor*) là phương thức đặc biệt mà C++ **tự động gọi đúng một lần** khi vòng đời của đối tượng kết thúc.

```cpp
class BioHealth {
public:
    ~BioHealth() {
        std::cout << "    [DESTROY] BioHealth '" << ownerTag_ << "'\n";
    }
    // ...
};
```

| Đặc điểm | Destructor |
| :--- | :--- |
| **Tên** | Dấu ngã **`~`** + tên lớp: `~BioHealth()` |
| **Tham số** | **Không có** — nên mỗi lớp có **đúng một** destructor (không nạp chồng được) |
| **Kiểu trả về** | Không có |
| **Ai gọi?** | **C++ tự gọi** khi đối tượng hết vòng đời. **Không bao giờ tự tay gọi** `obj.~BioHealth()` với đối tượng trên Stack — C++ sẽ gọi thêm một lần nữa ở dấu `}`, hủy hai lần là *undefined behavior* |
| **Nếu không viết?** | C++ tự sinh ngầm một destructor rỗng; nó vẫn hủy từng thành viên đúng thứ tự |

**Destructor làm gì theo trình tự?**
1. Chạy **phần thân** `{...}` của destructor (lúc này mọi thành viên **vẫn còn sống**, nên log ở đây đọc được `ownerTag_`).
2. Sau đó **hủy từng thành viên theo thứ tự NGƯỢC thứ tự khai báo**: `sanitized_`, `bioShield_`, `maxShield_`, `currentHp_`, `maxHp_`, rồi cuối cùng `ownerTag_` — chính destructor của `std::string` sẽ trả lại vùng nhớ chứa ký tự của chuỗi.

Điểm 2 giải thích một sự thật quan trọng: **`std::string` và `std::vector` tự dọn dẹp bộ nhớ của chúng trong destructor của chính chúng.** Đó là lý do suốt Bài 012–025, anh dùng chuỗi và danh sách mà chưa bao giờ phải tự giải phóng gì — cơ chế này có tên là **RAII**, sẽ được mổ xẻ ở **Bài 030**.

---

### 10. Vòng Đời & Phạm Vi Trên Stack: Sinh Theo Thứ Tự, Chết Theo Thứ Tự Ngược Lại (LIFO)

Ở **Bài 011**, anh đã biết biến cục bộ chỉ sống trong phạm vi `{}` chứa nó. Với đối tượng có constructor/destructor, luật đó trở nên **quan sát được**:

> **Đối tượng cục bộ (*automatic storage duration*)** được tạo khi luồng chạy đi qua câu lệnh khai báo, và bị hủy khi luồng chạy **ra khỏi phạm vi `{}`** chứa nó. Trong cùng một phạm vi, các đối tượng bị hủy theo **thứ tự ngược với thứ tự tạo** — *LIFO (Last In, First Out — vào sau, ra trước)*, giống hệt cách Stack hoạt động.

Trích kết quả chạy thật của **Lab 01, Cảnh 1**:

```text
  -> Vao block do tham
    [CREATE ] BioHealth 'Duplio-DUP11' (80/80 HP)
    [CREATE ] BioHealth 'Invader-INV02' (160/160 HP)
  -> Sap ra khoi block '}'
    [DESTROY] BioHealth 'Invader-INV02' (con 160/160 HP)
    [DESTROY] BioHealth 'Duplio-DUP11' (con 70/80 HP)
  -> Da ra khoi block do tham
```

**Vì sao phải hủy ngược?** Vì đối tượng tạo sau **có thể phụ thuộc** vào đối tượng tạo trước. Ở Lab 02, `ScopeProbe` giữ một **tham chiếu** tới biến đếm `live` khai báo phía trên nó. Destructor của probe ghi `--liveCounter_`. Nếu C++ hủy `live` trước probe, destructor của probe sẽ ghi vào một biến đã chết — *undefined behavior*. Hủy theo LIFO bảo đảm: **khi một đối tượng chết, mọi thứ nó có thể phụ thuộc (được tạo trước nó) vẫn còn sống.**

```mermaid
sequenceDiagram
    participant Main as "main()"
    participant Node as "node (MyceliumNode-Alpha)"
    participant Scout as "scout (Duplio-DUP11)"
    participant Sentry as "sentry (Invader-INV02)"
    Main->>Node: "Constructor (dòng khai báo)"
    Main->>Scout: "Vào block: Constructor"
    Main->>Sentry: "Constructor"
    Note over Main: "Gặp dấu } của block"
    Main->>Sentry: "Destructor (tạo sau nên chết trước)"
    Main->>Scout: "Destructor"
    Note over Main: "return 0 của main"
    Main->>Node: "Destructor (sống lâu nhất)"
```

**Vòng lặp — mỗi lượt là một vòng đời mới.** Thân vòng lặp `for` là một phạm vi `{}`, nên đối tượng khai báo bên trong được **tạo ở đầu mỗi lượt và hủy ở cuối mỗi lượt** (Lab 01, Cảnh 2):

```text
  -> Dau vong lap wave 1
    [CREATE ] BioHealth 'Hatchling-W1' (40/40 HP)
  -> Cuoi vong lap wave 1
    [DESTROY] BioHealth 'Hatchling-W1' (con 40/40 HP)
  -> Dau vong lap wave 2
    [CREATE ] BioHealth 'Hatchling-W2' (40/40 HP)
  -> Cuoi vong lap wave 2
    [DESTROY] BioHealth 'Hatchling-W2' (con 40/40 HP)
```

Hệ quả gameplay: muốn một `Duplio` **sống qua nhiều lượt**, nó phải được khai báo **bên ngoài** vòng lặp. Khai báo bên trong nghĩa là mỗi lượt ấp một cá thể mới và tiêu hủy nó ở cuối lượt.

---

### 11. Thứ Tự Tạo/Hủy Khi Đối Tượng Có Thành Viên Là Đối Tượng Khác

Khi một lớp chứa thành viên là đối tượng của lớp khác (quan hệ "có một" — *Bài 027* sẽ dạy cách thiết kế quan hệ này; ở đây ta chỉ quan sát **thứ tự sống/chết**), luật được mở rộng tự nhiên:

```cpp
class DuplioBody {
public:
    DuplioBody(const std::string& tag, int maxHp, int carapaceThickness)
        : health_{tag, maxHp, 0},
          carapace_{carapaceThickness} {
        std::cout << "    [CREATE ] DuplioBody (than constructor chay SAU khi moi thanh vien da song)\n";
    }
    ~DuplioBody() {
        std::cout << "    [DESTROY] DuplioBody (than destructor chay TRUOC khi thanh vien bi huy)\n";
    }
private:
    BioHealth health_;       // khai báo thứ 1
    SporeCarapace carapace_; // khai báo thứ 2
};
```

```mermaid
flowchart LR
    subgraph Create["Tạo DuplioBody"]
        C1["1. health_ (khai báo trước)"] --> C2["2. carapace_"] --> C3["3. Thân constructor DuplioBody"]
    end
    subgraph Destroy["Hủy DuplioBody"]
        D1["1. Thân destructor DuplioBody"] --> D2["2. carapace_ (khai báo sau, chết trước)"] --> D3["3. health_"]
    end
    Create --> Destroy
```

Kết quả chạy thật (Lab 01, Cảnh 5) khớp chính xác sơ đồ:

```text
    [CREATE ] BioHealth 'Duplio-DUP13' (70/70 HP)
    [CREATE ] SporeCarapace (day 12)
    [CREATE ] DuplioBody (than constructor chay SAU khi moi thanh vien da song)
  -> Sap ra khoi block body
    [DESTROY] DuplioBody (than destructor chay TRUOC khi thanh vien bi huy)
    [DESTROY] SporeCarapace (day 12)
    [DESTROY] BioHealth 'Duplio-DUP13' (con 70/70 HP)
```

Hai điểm then chốt:
- **Thân constructor của lớp ngoài luôn thấy mọi thành viên đã sống** → an toàn để dùng chúng.
- **Thân destructor của lớp ngoài chạy khi mọi thành viên vẫn còn sống** → an toàn để đọc chúng lần cuối (ví dụ ghi log tổng kết chuyến đi).

---

### 12. Đối Tượng Tạm (*Temporary*): Chết Ngay Ở Cuối Biểu Thức Đầy Đủ

Một **đối tượng tạm** là đối tượng được tạo ra **không có tên biến**, ví dụ `BioHealth{"TMP-Echo", 30, 0}` đứng giữa một biểu thức. Luật vòng đời của nó:

> Đối tượng tạm bị hủy khi **biểu thức đầy đủ (*full-expression*)** chứa nó kết thúc — trên thực tế là **ngay tại dấu `;`** của câu lệnh đó.

Lab 01, Cảnh 3:

```cpp
const int echoHp{BioHealth{"TMP-Echo", 30, 0}.CurrentHp()};
std::cout << "  -> echoHp = " << echoHp << " (doi tuong tam da bi huy truoc dong nay)\n";
```

```text
    [CREATE ] BioHealth 'TMP-Echo' (30/30 HP)
    [DESTROY] BioHealth 'TMP-Echo' (con 30/30 HP)
  -> echoHp = 30 (doi tuong tam da bi huy truoc dong nay)
```

Dòng này **an toàn** vì `CurrentHp()` trả về một **bản sao `int`** — con số `30` đã được chép vào `echoHp` trước khi đối tượng tạm chết. Nhưng nếu hàm trả về một **tham chiếu** vào bên trong đối tượng tạm thì sao? Đó chính là bẫy số 2 của Chặng 4.

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Trong một hàm, anh khai báo lần lượt `BioHealth a{...}; BioHealth b{...};`, rồi một block `{ BioHealth c{...}; }`, rồi `BioHealth d{...};`. Viết thứ tự đầy đủ các dòng `CREATE`/`DESTROY` khi hàm chạy xong.
>
> <details>
> <summary>💡 Bấm để đối chiếu đáp án</summary>
>
> `CREATE a` → `CREATE b` → `CREATE c` → `DESTROY c` (ra khỏi block) → `CREATE d` → khi hàm kết thúc hủy ngược các đối tượng còn sống: `DESTROY d` → `DESTROY b` → `DESTROY a`. Đối tượng `c` sống và chết trọn vẹn bên trong block của nó, nên không tham gia vào thứ tự hủy cuối hàm.
> </details>

---

# CHẶNG 4 — PHẦN IV. BẪY DÙNG ĐỐI TƯỢNG NGOÀI THỜI GIAN SỐNG

> Cả 4 bẫy dưới đây đều đã được em dựng lại thành chương trình nhỏ và biên dịch thật bằng **GCC 13.3** (`-std=c++20 -Wall -Wextra -Wpedantic -Werror`). Thông báo lỗi được trích nguyên văn. Trên Visual Studio (MSVC), nội dung thông báo khác nhưng **bản chất lỗi giống hệt**.

### 13. Bẫy 1 — Trả Về Tham Chiếu Tới Biến Cục Bộ

```cpp
const std::string& MakeDuplioTag() {
    std::string tag{"DUP-77"};
    return tag;              // ❌ tag chết ngay khi hàm return!
}
```

```text
error: reference to local variable 'tag' returned [-Werror=return-local-addr]
```

**Lần theo bộ nhớ:** `tag` sống trong *Stack frame* của `MakeDuplioTag`. Khi hàm `return`, destructor của `tag` chạy (trả lại vùng nhớ chứa ký tự), rồi Stack frame bị thu hồi. Người gọi nhận về một tham chiếu trỏ vào **vùng nhớ của một đối tượng đã chết** — chính là *tham chiếu treo (dangling reference)* mà anh đã gặp ở Bài 021. Lần gọi hàm kế tiếp sẽ ghi đè lên đúng vùng Stack đó.

**Sửa:** Trả về **theo giá trị** — `std::string MakeDuplioTag()`. C++ hiện đại tối ưu việc trả về này rất tốt (không tốn thêm chi phí sao chép đáng kể).

---

### 14. Bẫy 2 — Giữ Tham Chiếu Vào Thành Viên Của Đối Tượng Tạm

Bài 025 cho `OwnerTag()` trả về `const std::string&` để tránh sao chép, kèm lời cảnh báo: *"an toàn chừng nào đối tượng còn sống"*. Đây là nơi lời cảnh báo đó thành hiện thực:

```cpp
const std::string& tag{BioHealth{"TMP-Ghost", 10, 0}.OwnerTag()};
std::cout << tag.size() << "\n"; // ❌ Đối tượng tạm đã chết ở dấu ';' dòng trên!
```

- Đối tượng tạm `BioHealth{"TMP-Ghost", 10, 0}` chết ở cuối biểu thức đầy đủ (Mục 12).
- `tag` là tham chiếu vào `ownerTag_` — **một thành viên bên trong** đối tượng tạm đó → tham chiếu treo.

**Vì sao "gắn `const&` vào đối tượng tạm thì kéo dài vòng đời" không cứu được?** C++ có luật **kéo dài vòng đời (*lifetime extension*)**: nếu anh gắn `const T&` **trực tiếp** vào một đối tượng tạm (`const BioHealth& h{BioHealth{...}};`), đối tượng tạm sống bằng tham chiếu đó. Nhưng ở đây, `tag` gắn vào **giá trị trả về của một hàm** (`OwnerTag()`) — trình biên dịch không biết tham chiếu đó trỏ vào đâu, nên **luật kéo dài vòng đời không áp dụng**.

**Công cụ phát hiện (đều đã kiểm chứng):**
- **GCC 13 trở lên** cảnh báo ngay lúc biên dịch:
  ```text
  error: possibly dangling reference to a temporary [-Werror=dangling-reference]
  ```
- **AddressSanitizer** (biên dịch với `-fsanitize=address`, hoặc `/fsanitize=address` trên Visual Studio 2022) bắt lỗi lúc chạy:
  ```text
  ERROR: AddressSanitizer: stack-use-after-scope on address ...
  ```
- **MSVC** hiện không có cảnh báo tương đương `-Wdangling-reference` ở mức `/W4` → trên Visual Studio, AddressSanitizer là lưới an toàn chính.

**Sửa:** Nhận về **bản sao**: `const std::string tag{BioHealth{"TMP-Ghost", 10, 0}.OwnerTag()};` (bỏ dấu `&`), hoặc đặt tên cho đối tượng để nó sống đủ lâu.

---

### 15. Bẫy 3 — "Bóng Ma Sao Chép": Destructor Chạy Mà Không Thấy Constructor

Lab 01, Cảnh 4 truyền cùng một đối tượng vào hai hàm:

```cpp
void InspectByConstRef(const BioHealth& view);  // nhận tham chiếu hằng
void InspectByValue(BioHealth copy);            // nhận THEO GIÁ TRỊ
```

```text
    [CREATE ] BioHealth 'Duplio-DUP12' (90/90 HP)
  -> [const&] Doc 'Duplio-DUP12': 90/90 HP (khong tao ban sao)
  -> [by value] Ban sao 'Duplio-DUP12' bi ban 50 dmg: 40/90 HP
    [DESTROY] BioHealth 'Duplio-DUP12' (con 40/90 HP)      <-- DESTROY nhưng không hề có CREATE tương ứng!
  -> Ban goc vanguard van con: 90/90 HP
```

**Chuyện gì đã xảy ra?** Khi truyền theo giá trị, C++ phải tạo **một đối tượng mới** cho tham số `copy`. Đối tượng đó **không** được tạo bằng constructor có log của anh, mà bằng **copy constructor** (*constructor sao chép*) — một constructor đặc biệt mà C++ **tự sinh ngầm**, sao chép từng thành viên từ đối tượng gốc. Copy constructor ngầm **không in log**, nhưng khi hàm kết thúc, bản sao vẫn bị hủy bằng destructor **có log** của anh.

Hậu quả thực tế:
- Log tạo/hủy **lệch cặp** → nếu chỉ đếm `CREATE`/`DESTROY`, anh sẽ tưởng có lỗi hủy hai lần.
- Ở Lab 02, `ScopeProbe` tăng bộ đếm trong constructor và giảm trong destructor. Truyền nó theo giá trị sẽ làm bộ đếm **âm** (đây là Bài tập F).
- Sát thương bắn vào `copy` (`40/90`) **không** ảnh hưởng tới bản gốc (`90/90`) — đúng như Bài 021 đã dạy.

**Quy tắc ở Bài 026:** Đối tượng lớp được truyền bằng **`const T&`** (chỉ đọc) hoặc **`T&`** (cần sửa). Cách **chủ động kiểm soát hoặc cấm sao chép** (`= delete`, quy tắc 3/5) sẽ được dạy ở **Bài 029–030** khi bàn về quyền sở hữu tài nguyên.

---

### 16. Bẫy 4 — Thành Viên Chưa Khởi Tạo & Quy Tắc "Không Viết Destructor Khi Không Cần" (*Rule of Zero*)

```cpp
class TheitiTank {
public:
    TheitiTank() {}                         // Constructor rỗng, không khởi tạo stored_
    int Stored() const { return stored_; }
private:
    int stored_;                            // ❌ Không có {} -> giá trị rác
};
```

Đây là ca *"object chưa được khởi tạo đúng"* mà syllabus yêu cầu anh thử. Kiểm chứng thật cho thấy một điều đáng sợ:
- Ở **`-O0` (Debug)**: GCC **không cảnh báo gì cả**, chương trình in ra một con số tùy vùng nhớ lúc đó.
- Ở **`-O2` (Release)**: GCC mới phát hiện được nhờ phân tích luồng dữ liệu:
  ```text
  error: 't.TheitiTank::stored_' is used uninitialized [-Werror=uninitialized]
  ```

Tức là **build Debug xanh không chứng minh được gì** — đúng tinh thần Bài 023. Đọc một `int` chưa khởi tạo là *undefined behavior*.

**Sửa triệt để:** Gắn `{}` cho **mọi** thành viên kiểu cơ bản ngay tại khai báo: `int stored_{0};`. Đây là lý do toàn bộ lộ trình POA96 ưu tiên khởi tạo bằng `{}`.

**Khi nào cần tự viết destructor?** Lab 01 viết destructor chỉ để **in log quan sát**. Lab 02 thì `BioHealth` **không có destructor tự viết** — và đó là thiết kế đúng: mọi thành viên (`std::string`, `int`, `bool`) đã tự dọn dẹp chính mình. **Rule of Zero**: nếu mọi thành viên tự quản lý tài nguyên của chúng, đừng viết destructor (cũng như copy constructor). Destructor tự viết chỉ cần khi lớp **trực tiếp** giữ một tài nguyên cần trả lại (file, kết nối, bộ nhớ cấp phát tay) — chủ đề của **Bài 030 (RAII)**.

**Bảng tổng hợp 4 bẫy & công cụ phát hiện:**

| Bẫy | Dấu hiệu | Công cụ bắt được (đã kiểm chứng) | Cách sửa |
| :--- | :--- | :--- | :--- |
| **1. Trả `T&` tới biến cục bộ** | Hàm trả `const T&` tới biến khai báo trong hàm | GCC `-Wreturn-local-addr` (cả `-O0`) | Trả theo giá trị |
| **2. `T&` vào thành viên của đối tượng tạm** | `const T& x{TenLop{...}.Getter()};` | GCC 13 `-Wdangling-reference`; ASan `stack-use-after-scope` | Nhận bản sao hoặc đặt tên đối tượng |
| **3. Bóng ma sao chép** | Log `DESTROY` nhiều hơn `CREATE`; bộ đếm lệch | Quan sát log / Debugger Call Stack | Truyền `const T&` / `T&` |
| **4. Thành viên chưa khởi tạo** | Thành viên kiểu cơ bản thiếu `{}` | GCC `-Wuninitialized` **chỉ ở `-O2`** | `{}` cho mọi thành viên |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> Dòng nào an toàn, dòng nào treo? (a) `const int hp{BioHealth{"T", 30, 0}.CurrentHp()};` (b) `const std::string& t{BioHealth{"T", 30, 0}.OwnerTag()};` (c) `const BioHealth& h{BioHealth{"T", 30, 0}};`
>
> <details>
> <summary>💡 Bấm để đối chiếu đáp án</summary>
>
> - **(a) An toàn:** `CurrentHp()` trả về bản sao `int`, được chép vào `hp` trước khi đối tượng tạm chết.
> - **(b) Treo:** `t` tham chiếu vào `ownerTag_` của đối tượng tạm, mà đối tượng đó chết ở dấu `;`. Luật kéo dài vòng đời không áp dụng vì `t` gắn vào giá trị trả về của hàm, không gắn trực tiếp vào đối tượng tạm.
> - **(c) An toàn:** `const&` gắn **trực tiếp** vào đối tượng tạm → luật kéo dài vòng đời áp dụng, đối tượng tạm sống tới khi `h` ra khỏi phạm vi.
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB: 2 CHƯƠNG TRÌNH C++20 ĐÃ KIỂM CHỨNG THỰC TẾ

> Toàn bộ mã nguồn dưới đây đã được biên dịch thật bằng `g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror` ở **cả Debug (`-g`) và Release (`-O2 -DNDEBUG`)**: `0` lỗi, `0` cảnh báo. Đầu ra của Lab 01 giống hệt nhau ở hai chế độ (đã so bằng `diff`).

### 17. Lab 01 (File Đơn): Truy Vết Vòng Đời Qua 6 Cảnh

**Trước khi chạy, hãy che phần kết quả ở Mục 18 lại và tự viết ra giấy thứ tự các dòng `[CREATE ]`/`[DESTROY]`** — đó chính là phần thực hành "anh dự đoán thứ tự" trong syllabus.

```cpp
// File: poa26_lab1_lifetime_trace.cpp
#include <iostream>
#include <string>

// Sinh mệnh có log tạo/hủy để quan sát vòng đời trên Stack
class BioHealth {
public:
    BioHealth(const std::string& ownerTag, int maxHp, int maxShield)
        : ownerTag_{ownerTag.empty() ? std::string{"Unassigned-Entity"} : ownerTag},
          maxHp_{(maxHp < 1) ? 1 : maxHp},
          currentHp_{maxHp_},
          maxShield_{(maxShield < 0) ? 0 : maxShield},
          bioShield_{maxShield_} {
        std::cout << "    [CREATE ] BioHealth '" << ownerTag_ << "' ("
                  << currentHp_ << "/" << maxHp_ << " HP)\n";
    }

    ~BioHealth() {
        std::cout << "    [DESTROY] BioHealth '" << ownerTag_ << "' (con "
                  << currentHp_ << "/" << maxHp_ << " HP)\n";
    }

    int ApplyDamage(int rawDamage) {
        if (rawDamage <= 0 || currentHp_ == 0) {
            return 0;
        }
        const int shieldAbsorbed{(rawDamage < bioShield_) ? rawDamage : bioShield_};
        bioShield_ -= shieldAbsorbed;
        const int remaining{rawDamage - shieldAbsorbed};
        const int hpLost{(remaining < currentHp_) ? remaining : currentHp_};
        currentHp_ -= hpLost;
        return hpLost;
    }

    const std::string& OwnerTag() const { return ownerTag_; }
    int CurrentHp() const { return currentHp_; }
    int MaxHp() const { return maxHp_; }

private:
    std::string ownerTag_{"Unassigned-Entity"};
    int maxHp_{100};
    int currentHp_{100};
    int maxShield_{0};
    int bioShield_{0};
};

// Vỏ giáp bào tử: một kiểu nhỏ dùng để quan sát thứ tự tạo/hủy thành viên
class SporeCarapace {
public:
    explicit SporeCarapace(int thickness)
        : thickness_{(thickness < 0) ? 0 : thickness} {
        std::cout << "    [CREATE ] SporeCarapace (day " << thickness_ << ")\n";
    }

    ~SporeCarapace() {
        std::cout << "    [DESTROY] SporeCarapace (day " << thickness_ << ")\n";
    }

    int Thickness() const { return thickness_; }

private:
    int thickness_{0};
};

// Thân Duplio có 2 thành viên: health_ khai báo TRƯỚC, carapace_ khai báo SAU
class DuplioBody {
public:
    DuplioBody(const std::string& tag, int maxHp, int carapaceThickness)
        : health_{tag, maxHp, 0},
          carapace_{carapaceThickness} {
        std::cout << "    [CREATE ] DuplioBody (than constructor chay SAU khi moi thanh vien da song)\n";
    }

    ~DuplioBody() {
        std::cout << "    [DESTROY] DuplioBody (than destructor chay TRUOC khi thanh vien bi huy)\n";
    }

private:
    BioHealth health_;
    SporeCarapace carapace_;
};

void InspectByConstRef(const BioHealth& view) {
    std::cout << "  -> [const&] Doc '" << view.OwnerTag() << "': "
              << view.CurrentHp() << "/" << view.MaxHp() << " HP (khong tao ban sao)\n";
}

void InspectByValue(BioHealth copy) {
    copy.ApplyDamage(50);
    std::cout << "  -> [by value] Ban sao '" << copy.OwnerTag() << "' bi ban 50 dmg: "
              << copy.CurrentHp() << "/" << copy.MaxHp() << " HP\n";
}

int main() {
    std::cout << "=== CANH 0: Bat dau main ===\n";
    BioHealth node{"MyceliumNode-Alpha", 300, 50};

    std::cout << "\n=== CANH 1: Pham vi long nhau (LIFO) ===\n";
    {
        std::cout << "  -> Vao block do tham\n";
        BioHealth scout{"Duplio-DUP11", 80, 25};
        BioHealth sentry{"Invader-INV02", 160, 40};
        scout.ApplyDamage(35);
        std::cout << "  -> Sap ra khoi block '}'\n";
    }
    std::cout << "  -> Da ra khoi block do tham\n";

    std::cout << "\n=== CANH 2: Moi vong lap la mot vong doi moi ===\n";
    for (int wave{1}; wave <= 2; ++wave) {
        std::cout << "  -> Dau vong lap wave " << wave << "\n";
        BioHealth hatchling{"Hatchling-W" + std::to_string(wave), 40, 0};
        std::cout << "  -> Cuoi vong lap wave " << wave << "\n";
    }

    std::cout << "\n=== CANH 3: Doi tuong tam (temporary) ===\n";
    const int echoHp{BioHealth{"TMP-Echo", 30, 0}.CurrentHp()};
    std::cout << "  -> echoHp = " << echoHp
              << " (doi tuong tam da bi huy truoc dong nay)\n";

    std::cout << "\n=== CANH 4: Truyen const& vs truyen by value ===\n";
    BioHealth vanguard{"Duplio-DUP12", 90, 0};
    InspectByConstRef(vanguard);
    InspectByValue(vanguard);
    std::cout << "  -> Ban goc vanguard van con: " << vanguard.CurrentHp()
              << "/" << vanguard.MaxHp() << " HP\n";

    std::cout << "\n=== CANH 5: Thu tu tao/huy thanh vien ===\n";
    {
        DuplioBody body{"Duplio-DUP13", 70, 12};
        std::cout << "  -> Sap ra khoi block body\n";
    }

    std::cout << "\n=== CANH 6: Ket thuc main (huy nguoc thu tu khai bao) ===\n";
    return 0;
}
```

---

### 18. Kết Quả Chạy Thực Tế Của Lab 01 & Giải Mã

```text
=== CANH 0: Bat dau main ===
    [CREATE ] BioHealth 'MyceliumNode-Alpha' (300/300 HP)

=== CANH 1: Pham vi long nhau (LIFO) ===
  -> Vao block do tham
    [CREATE ] BioHealth 'Duplio-DUP11' (80/80 HP)
    [CREATE ] BioHealth 'Invader-INV02' (160/160 HP)
  -> Sap ra khoi block '}'
    [DESTROY] BioHealth 'Invader-INV02' (con 160/160 HP)
    [DESTROY] BioHealth 'Duplio-DUP11' (con 70/80 HP)
  -> Da ra khoi block do tham

=== CANH 2: Moi vong lap la mot vong doi moi ===
  -> Dau vong lap wave 1
    [CREATE ] BioHealth 'Hatchling-W1' (40/40 HP)
  -> Cuoi vong lap wave 1
    [DESTROY] BioHealth 'Hatchling-W1' (con 40/40 HP)
  -> Dau vong lap wave 2
    [CREATE ] BioHealth 'Hatchling-W2' (40/40 HP)
  -> Cuoi vong lap wave 2
    [DESTROY] BioHealth 'Hatchling-W2' (con 40/40 HP)

=== CANH 3: Doi tuong tam (temporary) ===
    [CREATE ] BioHealth 'TMP-Echo' (30/30 HP)
    [DESTROY] BioHealth 'TMP-Echo' (con 30/30 HP)
  -> echoHp = 30 (doi tuong tam da bi huy truoc dong nay)

=== CANH 4: Truyen const& vs truyen by value ===
    [CREATE ] BioHealth 'Duplio-DUP12' (90/90 HP)
  -> [const&] Doc 'Duplio-DUP12': 90/90 HP (khong tao ban sao)
  -> [by value] Ban sao 'Duplio-DUP12' bi ban 50 dmg: 40/90 HP
    [DESTROY] BioHealth 'Duplio-DUP12' (con 40/90 HP)
  -> Ban goc vanguard van con: 90/90 HP

=== CANH 5: Thu tu tao/huy thanh vien ===
    [CREATE ] BioHealth 'Duplio-DUP13' (70/70 HP)
    [CREATE ] SporeCarapace (day 12)
    [CREATE ] DuplioBody (than constructor chay SAU khi moi thanh vien da song)
  -> Sap ra khoi block body
    [DESTROY] DuplioBody (than destructor chay TRUOC khi thanh vien bi huy)
    [DESTROY] SporeCarapace (day 12)
    [DESTROY] BioHealth 'Duplio-DUP13' (con 70/70 HP)

=== CANH 6: Ket thuc main (huy nguoc thu tu khai bao) ===
    [DESTROY] BioHealth 'Duplio-DUP12' (con 90/90 HP)
    [DESTROY] BioHealth 'MyceliumNode-Alpha' (con 300/300 HP)
```

**Giải mã từng cảnh:**

| Cảnh | Hiện tượng | Luật vòng đời đứng sau |
| :---: | :--- | :--- |
| **0 & 6** | `node` tạo đầu tiên, hủy cuối cùng — **sau** cả dòng `return 0;` | Đối tượng cục bộ của `main` chết khi `main` kết thúc; `vanguard` tạo sau `node` nên chết trước |
| **1** | `INV02` tạo sau nhưng chết trước `DUP11`; `DUP11` chết với `70/80` | LIFO trong cùng phạm vi; trạng thái đối tượng được giữ tới tận lúc hủy |
| **2** | Mỗi lượt lặp một cặp `CREATE`/`DESTROY` riêng | Thân vòng lặp là một phạm vi mới ở mỗi lượt |
| **3** | `TMP-Echo` chết **trước** dòng in `echoHp` | Đối tượng tạm chết ở cuối biểu thức đầy đủ |
| **4** | Có `DESTROY ... 40/90` mà không có `CREATE` tương ứng | Copy constructor ngầm tạo bản sao tham số, không chạy constructor có log |
| **5** | Thành viên sinh trước thân, chết sau thân; `carapace_` chết trước `health_` | Thành viên khởi tạo theo thứ tự khai báo, hủy theo thứ tự ngược lại |

---

### 19. Lab 02 (Project 3 File): `BioHealth` Có Constructor + Bộ Kiểm Thử 14 Ca Vòng Đời

Lab 02 nâng `BioHealth` của Bài 025 lên phiên bản **khởi tạo một bước**: bỏ hẳn `ConfigurePool`, thay bằng 3 constructor (mặc định, ủy quyền, đầy đủ có kẹp biên). Bộ kiểm thử dùng thêm lớp **`ScopeProbe`** có **thành viên tham chiếu** để *đo* vòng đời một cách tự động thay vì nhìn log bằng mắt.

#### Tệp 1/3: `bio_health.h`
```cpp
#pragma once

#include <string>

// Gói kết quả đòn đánh (dữ liệu báo cáo thụ động -> struct)
struct DamageReport {
    bool accepted{false};
    int shieldAbsorbed{0};
    int hpLost{0};
    bool becameFatal{false};
};

// Sinh mệnh & màng nhầy sinh học: hợp lệ ngay từ khoảnh khắc chào đời
class BioHealth {
public:
    // 1. Constructor mặc định: dùng nguyên các giá trị {} ở phần private
    BioHealth() = default;

    // 2. Constructor "sinh ra đầy máu, đầy giáp" -> ủy quyền cho constructor 5 tham số
    BioHealth(const std::string& ownerTag, int maxHp, int maxShield);

    // 3. Constructor đầy đủ: tự kẹp (sanitize) mọi đầu vào ngoài miền
    BioHealth(
        const std::string& ownerTag,
        int maxHp,
        int initialHp,
        int maxShield,
        int initialShield);

    // --- Mutator ---
    DamageReport ApplyDamage(int rawDamage);
    int RegenerateOnMycelium(int healAmount);

    // --- Query (const) ---
    const std::string& OwnerTag() const;
    int CurrentHp() const;
    int MaxHp() const;
    int BioShield() const;
    int MaxShield() const;
    bool IsAlive() const;
    bool WasSanitized() const;

private:
    void AssertInvariant() const;

    // THỨ TỰ KHAI BÁO = THỨ TỰ KHỞI TẠO (không phụ thuộc thứ tự viết trong init list)
    std::string ownerTag_{"Unassigned-Entity"};
    int maxHp_{100};
    int currentHp_{100};
    int maxShield_{0};
    int bioShield_{0};
    bool sanitized_{false};
};
```

#### Tệp 2/3: `bio_health.cpp`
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

**Ba chi tiết đáng soi trong `bio_health.cpp`:**
1. **`namespace { ... }` không tên** (*anonymous namespace*): các hàm phụ `SanitizeMaxHp`, `SanitizeMaxShield` và hằng `kFallbackTag` chỉ nhìn thấy được **bên trong tệp `.cpp` này** — không lộ ra `bio_health.h`, không đụng tên với tệp khác khi liên kết (nối tiếp tinh thần đóng gói của Bài 022/025).
2. **`sanitized_` khai báo cuối cùng** nên được khởi tạo sau cùng → nó đọc được mọi thành viên đã kẹp biên phía trên và so với tham số gốc.
3. **Không có destructor tự viết** → *Rule of Zero* (Mục 16).

#### Tệp 3/3: `lifetime_test_suite.cpp`
```cpp
#include "bio_health.h"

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

bool CheckSnapshot(
    const BioHealth& view,
    const std::string& expectedTag,
    int expectedHp,
    int expectedMaxHp,
    int expectedShield,
    int expectedMaxShield,
    bool expectedSanitized) {
    return (view.OwnerTag() == expectedTag)
        && (view.CurrentHp() == expectedHp)
        && (view.MaxHp() == expectedMaxHp)
        && (view.BioShield() == expectedShield)
        && (view.MaxShield() == expectedMaxShield)
        && (view.WasSanitized() == expectedSanitized);
}

// Đầu dò vòng đời: tăng bộ đếm khi sinh, giảm bộ đếm và ghi ID vào sổ tử khi bị hủy.
// Thành viên tham chiếu (&) BẮT BUỘC phải khởi tạo trong member initializer list.
class ScopeProbe {
public:
    ScopeProbe(int& liveCounter, std::string& deathLog, char id)
        : liveCounter_{liveCounter},
          deathLog_{deathLog},
          id_{id} {
        ++liveCounter_;
    }

    ~ScopeProbe() {
        --liveCounter_;
        deathLog_.push_back(id_);
    }

    char Id() const { return id_; }

private:
    int& liveCounter_;
    std::string& deathLog_;
    char id_{'?'};
};

int main() {
    std::cout << "=== BO KIEM THU CONSTRUCTOR & VONG DOI (14 CA THU) ===\n";
    TestSummary summary{};

    // TC-01: Constructor mặc định (= default) dùng các giá trị {} trong private
    const BioHealth unnamed{};
    VerifyCase(summary, "TC-01",
        "BioHealth{} -> Unassigned-Entity 100/100 HP, 0/0 Shield",
        CheckSnapshot(unnamed, "Unassigned-Entity", 100, 100, 0, 0, false));

    // TC-02: Constructor 3 tham số (ủy quyền) sinh ra đầy máu đầy giáp
    const BioHealth scout{"DUP-Alpha", 80, 25};
    VerifyCase(summary, "TC-02",
        "Constructor uy quyen {tag, 80, 25} -> 80/80 HP, 25/25 Shield",
        CheckSnapshot(scout, "DUP-Alpha", 80, 80, 25, 25, false));

    // TC-03: Constructor 5 tham số hợp lệ, sinh ra chưa đầy
    const BioHealth node{"NODE-Root", 300, 270, 50, 10};
    VerifyCase(summary, "TC-03",
        "Constructor day du hop le -> 270/300 HP, 10/50 Shield",
        CheckSnapshot(node, "NODE-Root", 270, 300, 10, 50, false));

    // TC-04: Tag rỗng -> thay bằng tag dự phòng
    const BioHealth noTag{"", 60, 0};
    VerifyCase(summary, "TC-04",
        "Tag rong -> 'Unassigned-Entity' va danh dau sanitized",
        CheckSnapshot(noTag, "Unassigned-Entity", 60, 60, 0, 0, true));

    // TC-05: maxHp <= 0 -> kẹp lên 1
    const BioHealth zeroMax{"DUP-Zero", 0, 0};
    const BioHealth negMax{"DUP-Neg", -20, 5};
    VerifyCase(summary, "TC-05",
        "maxHp 0 va -20 -> kep thanh 1/1 HP",
        CheckSnapshot(zeroMax, "DUP-Zero", 1, 1, 0, 0, true)
            && CheckSnapshot(negMax, "DUP-Neg", 1, 1, 5, 5, true));

    // TC-06: initialHp ngoài [1, maxHp] -> kẹp (sinh ra phải còn sống)
    const BioHealth overHp{"DUP-Over", 80, 999, 0, 0};
    const BioHealth deadBorn{"DUP-Dead", 80, 0, 0, 0};
    VerifyCase(summary, "TC-06",
        "initialHp 999 -> 80/80, initialHp 0 -> 1/80 (khong sinh ra xac chet)",
        CheckSnapshot(overHp, "DUP-Over", 80, 80, 0, 0, true)
            && CheckSnapshot(deadBorn, "DUP-Dead", 1, 80, 0, 0, true)
            && deadBorn.IsAlive());

    // TC-07: maxShield âm -> 0, và giáp hiện tại theo đó cũng 0
    const BioHealth negShield{"INV-Bare", 120, 120, -30, 10};
    VerifyCase(summary, "TC-07",
        "maxShield -30 -> 0/0 Shield",
        CheckSnapshot(negShield, "INV-Bare", 120, 120, 0, 0, true));

    // TC-08: initialShield vượt trần hoặc âm -> kẹp vào [0, maxShield]
    const BioHealth overShield{"INV-Gate", 200, 200, 40, 90};
    const BioHealth minusShield{"INV-Gate2", 200, 200, 40, -7};
    VerifyCase(summary, "TC-08",
        "initialShield 90 -> 40/40, initialShield -7 -> 0/40",
        CheckSnapshot(overShield, "INV-Gate", 200, 200, 40, 40, true)
            && CheckSnapshot(minusShield, "INV-Gate2", 200, 200, 0, 40, true));

    // TC-09: Object được khởi tạo đúng vẫn hoạt động bình thường sau đó
    BioHealth vanguard{"DUP-Vanguard", 100, 90, 30, 20};
    const DamageReport hit{vanguard.ApplyDamage(45)};
    const int healed{vanguard.RegenerateOnMycelium(60)};
    VerifyCase(summary, "TC-09",
        "Sau khoi tao: ban 45 (20 Shield + 25 HP) roi hoi 60 -> 100/100",
        hit.accepted && (hit.shieldAbsorbed == 20) && (hit.hpLost == 25)
            && (healed == 35)
            && CheckSnapshot(vanguard, "DUP-Vanguard", 100, 100, 0, 30, false));

    // TC-10: Hai object tạo từ cùng constructor vẫn độc lập
    BioHealth twinA{"DUP-TwinA", 50, 0};
    const BioHealth twinB{"DUP-TwinB", 50, 0};
    twinA.ApplyDamage(50);
    VerifyCase(summary, "TC-10",
        "TwinA tu tran khong anh huong TwinB (van 50/50)",
        (!twinA.IsAlive())
            && CheckSnapshot(twinB, "DUP-TwinB", 50, 50, 0, 0, false));

    // TC-11: Vào scope -> bộ đếm tăng; ra scope -> bộ đếm về 0
    int live{0};
    std::string deathLog{};
    int liveInside{-1};
    {
        ScopeProbe a{live, deathLog, 'A'};
        ScopeProbe b{live, deathLog, 'B'};
        liveInside = live;
    }
    VerifyCase(summary, "TC-11",
        "Trong scope live=2, ra khoi '}' live=0",
        (liveInside == 2) && (live == 0));

    // TC-12: Thứ tự hủy NGƯỢC thứ tự tạo (LIFO)
    deathLog.clear();
    {
        ScopeProbe first{live, deathLog, 'A'};
        ScopeProbe second{live, deathLog, 'B'};
        ScopeProbe third{live, deathLog, 'C'};
    }
    VerifyCase(summary, "TC-12",
        "Tao A -> B -> C, so tu ghi 'CBA'",
        (deathLog == "CBA") && (live == 0));

    // TC-13: Mỗi vòng lặp tạo và hủy trọn vẹn một object
    deathLog.clear();
    int maxLiveInLoop{0};
    for (char id{'1'}; id <= '3'; ++id) {
        ScopeProbe hatchling{live, deathLog, id};
        if (live > maxLiveInLoop) {
            maxLiveInLoop = live;
        }
    }
    VerifyCase(summary, "TC-13",
        "3 vong lap: luc nao cung chi 1 object song, so tu '123', live=0",
        (maxLiveInLoop == 1) && (deathLog == "123") && (live == 0));

    // TC-14: Đối tượng tạm (temporary) bị hủy ngay cuối biểu thức đầy đủ
    deathLog.clear();
    const char tempId{ScopeProbe{live, deathLog, 'T'}.Id()};
    const int echoHp{BioHealth{"TMP-Echo", 30, 0}.CurrentHp()};
    VerifyCase(summary, "TC-14",
        "Temporary 'T' da chet ngay sau dong khai bao (live=0, so tu 'T')",
        (tempId == 'T') && (deathLog == "T") && (live == 0) && (echoHp == 30));

    std::cout << "--------------------------------------------------------\n";
    std::cout << "TONG KET: " << summary.passed << "/14 PASS | "
              << summary.failed << " FAIL\n";

    return (summary.failed == 0) ? 0 : 1;
}
```

**Vì sao các ca TC-11 → TC-14 đáng tin hơn nhìn log bằng mắt?** `ScopeProbe` biến vòng đời thành **dữ liệu kiểm được**: `live` cho biết *có bao nhiêu* đầu dò đang sống, `deathLog` ghi lại *thứ tự* chúng chết. Thay vì đọc 20 dòng log, bộ kiểm thử chỉ cần so `deathLog == "CBA"`. Đây là cách biến luật LIFO thành một **ca thử tự động** đúng tinh thần Bài 023.

**Câu hỏi thiết kế nhỏ:** vì sao `live` và `deathLog` được khai báo **trước** mọi `ScopeProbe`? Vì probe giữ tham chiếu tới chúng — theo LIFO (Mục 10), chúng phải sống lâu hơn mọi probe.

---

### 20. Lệnh Biên Dịch (Debug & Release) Và Kết Quả `14/14 PASS`

```bash
# Debug (-g, assert bật):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -c bio_health.cpp -o bh_dbg.o
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -c lifetime_test_suite.cpp -o ts_dbg.o
g++ bh_dbg.o ts_dbg.o -o lab2_dbg && ./lab2_dbg

# Release (-O2 -DNDEBUG, assert tắt):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 -DNDEBUG -c bio_health.cpp -o bh_rel.o
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 -DNDEBUG -c lifetime_test_suite.cpp -o ts_rel.o
g++ bh_rel.o ts_rel.o -o lab2_rel && ./lab2_rel
```

```text
=== BO KIEM THU CONSTRUCTOR & VONG DOI (14 CA THU) ===
  [PASS] TC-01: BioHealth{} -> Unassigned-Entity 100/100 HP, 0/0 Shield
  [PASS] TC-02: Constructor uy quyen {tag, 80, 25} -> 80/80 HP, 25/25 Shield
  [PASS] TC-03: Constructor day du hop le -> 270/300 HP, 10/50 Shield
  [PASS] TC-04: Tag rong -> 'Unassigned-Entity' va danh dau sanitized
  [PASS] TC-05: maxHp 0 va -20 -> kep thanh 1/1 HP
  [PASS] TC-06: initialHp 999 -> 80/80, initialHp 0 -> 1/80 (khong sinh ra xac chet)
  [PASS] TC-07: maxShield -30 -> 0/0 Shield
  [PASS] TC-08: initialShield 90 -> 40/40, initialShield -7 -> 0/40
  [PASS] TC-09: Sau khoi tao: ban 45 (20 Shield + 25 HP) roi hoi 60 -> 100/100
  [PASS] TC-10: TwinA tu tran khong anh huong TwinB (van 50/50)
  [PASS] TC-11: Trong scope live=2, ra khoi '}' live=0
  [PASS] TC-12: Tao A -> B -> C, so tu ghi 'CBA'
  [PASS] TC-13: 3 vong lap: luc nao cung chi 1 object song, so tu '123', live=0
  [PASS] TC-14: Temporary 'T' da chet ngay sau dong khai bao (live=0, so tu 'T')
--------------------------------------------------------
TONG KET: 14/14 PASS | 0 FAIL
```

Kết quả giống hệt nhau ở cả bản Debug lẫn Release.

---

# CHẶNG 6 — PHẦN VI & VII. PHỐI HỢP AI, BÀI TẬP & CHECKLIST

### 21. Quy Trình Phối Hợp AI Ở Bài 026: AI Thêm Log, Anh Dự Đoán Trước

Syllabus của Bài 026 yêu cầu: *"AI thêm log tạo/hủy `Health` trong các scope. Anh dự đoán thứ tự và thử một object chưa được khởi tạo đúng."* Quy trình 4 bước:

1. **Giao việc cho AI có ràng buộc:**
   > *"Thêm constructor dùng member initializer list (đúng thứ tự khai báo) và destructor in log `[CREATE ]`/`[DESTROY]` kèm `ownerTag_` cho lớp `BioHealth`. Không dùng `new`/`delete`, không đổi luật kẹp biên. Viết `main` có: 2 block lồng nhau, 1 vòng lặp 2 lượt, 1 đối tượng tạm, 1 hàm nhận theo giá trị. Không chạy thử, không in kết quả mong đợi."*
2. **Anh dự đoán trước khi chạy:** Viết ra giấy toàn bộ thứ tự `CREATE`/`DESTROY`. Đánh dấu những chỗ anh *không chắc*.
3. **Chạy & đối chiếu từng dòng:** Mỗi dòng lệch dự đoán phải giải thích được bằng một luật ở Chặng 3–4 (LIFO, thứ tự khai báo, temporary, copy constructor ngầm).
4. **Thử một object khởi tạo sai:** Yêu cầu AI xóa `{}` của một thành viên `int` và để constructor rỗng không khởi tạo nó. Biên dịch ở `-O0` rồi `-O2` — ghi lại chế độ nào cảnh báo (Mục 16).

**Checklist 5 điểm nghiệm thu constructor/destructor do AI viết:**
- [ ] Mọi thành viên được khởi tạo trong **initializer list** (không gán trong thân), đúng **thứ tự khai báo**?
- [ ] Constructor một tham số có `explicit`?
- [ ] Nếu có constructor có tham số mà code vẫn dùng `T obj{};` → đã khai báo `T() = default;` chưa?
- [ ] Destructor có thật sự cần không, hay chỉ để log? (Lớp chỉ chứa `std::string`/`std::vector`/kiểu cơ bản → không cần.)
- [ ] Có hàm nào trả về `T&`/`const T&` tới biến cục bộ, hoặc nhận đối tượng lớn theo giá trị không cần thiết không?

---

### 22. Hệ Thống 8 Bài Tập Thực Chiến

#### Bài A — Truy Vết Thứ Tự Tạo/Hủy (Dự Đoán Trước Khi Chạy)

Lớp `BioHealth` in `C:<tag> ` khi tạo và `D:<tag> ` khi hủy. Viết ra **toàn bộ chuỗi in** khi gọi `Patrol()`:

```cpp
void Patrol() {
    BioHealth a{"A", 10, 0};
    for (int i{0}; i < 2; ++i) {
        BioHealth b{"B" + std::to_string(i), 10, 0};
    }
    {
        BioHealth c{"C", 10, 0};
        const int t{BioHealth{"T", 5, 0}.CurrentHp()};
        BioHealth d{"D", 10, 0};
        (void)t;
    }
    BioHealth e{"E", 10, 0};
}
```

<details>
<summary>✅ Đáp án Bài A (đã chạy thật để đối chiếu)</summary>

```text
C:A C:B0 D:B0 C:B1 D:B1 C:C C:T D:T C:D D:D D:C C:E D:E D:A
```

- `B0`, `B1`: mỗi lượt lặp tạo và hủy trọn vẹn một đối tượng.
- `T`: đối tượng tạm chết ngay ở dấu `;` → `D:T` xuất hiện **trước** `C:D`.
- Block `{c, d}`: LIFO → `D:D` trước `D:C`.
- Cuối hàm: `e` tạo sau `a` nên `D:E` trước `D:A`.
- `(void)t;` chỉ để tránh cảnh báo biến không dùng — không ảnh hưởng vòng đời.
</details>

---

#### Bài B — Chẩn Đoán 4 Lỗi Biên Dịch

Mỗi đoạn dưới đây gây đúng **một** lỗi biên dịch. Chỉ ra nguyên nhân và cách sửa:

```cpp
// (1)
class BioHealth {
public:
    BioHealth(const std::string& tag, int maxHp, int maxShield);
    // ...
};
BioHealth reserve{};

// (2)
class Hatchling {
public:
    Hatchling(const std::string& id) { id_ = id; }
private:
    const std::string id_;
};

// (3)
class Probe {
public:
    Probe(int& counter) { counter_ = counter; }
private:
    int& counter_;
};

// (4)
class SporeCarapace {
public:
    explicit SporeCarapace(int thickness) : thickness_{thickness} {}
    int Thickness() const { return thickness_; }
private:
    int thickness_{0};
};
int ArmorRating(const SporeCarapace& c) { return c.Thickness(); }
int rating{ArmorRating(12)};
```

<details>
<summary>✅ Đáp án Bài B (thông báo GCC 13.3 đã kiểm chứng)</summary>

1. **Default constructor biến mất:** Đã khai báo constructor có tham số nên C++ không tự sinh constructor rỗng → `no matching function for call to 'BioHealth::BioHealth(<brace-enclosed initializer list>)'`. **Sửa:** thêm `BioHealth() = default;` nếu trạng thái mặc định có nghĩa, hoặc truyền đủ đối số.
2. **Gán vào thành viên `const` trong thân:** `const std::string id_` chỉ nhận giá trị lúc sinh ra → `no match for 'operator='`. **Sửa:** `Hatchling(const std::string& id) : id_{id} {}` (và nên thêm `explicit`).
3. **Thành viên tham chiếu không có trong initializer list** → `uninitialized reference member in 'int&'`. **Sửa:** `explicit Probe(int& counter) : counter_{counter} {}`.
4. **`explicit` chặn chuyển đổi ngầm `int` → `SporeCarapace`** → `invalid initialization of reference of type 'const SporeCarapace&' from expression of type 'int'`. **Sửa:** `ArmorRating(SporeCarapace{12})`. Lỗi này là **có chủ đích** — `explicit` đang làm đúng việc của nó.
</details>

---

#### Bài C — Bẫy Thứ Tự Khởi Tạo

```cpp
class MyceliumLink {
public:
    MyceliumLink(int maxThroughput)
        : maxThroughput_{(maxThroughput < 1) ? 1 : maxThroughput},
          currentLoad_{maxThroughput_ / 2} {
    }
    int Load() const { return currentLoad_; }
private:
    int currentLoad_{0};
    int maxThroughput_{10};
};
```

1. Với `MyceliumLink link{80};`, `link.Load()` có chắc chắn bằng `40` không? Vì sao?
2. Trình biên dịch có cảnh báo gì với `-Wall`?
3. Đề xuất **hai** cách sửa.

<details>
<summary>✅ Đáp án Bài C</summary>

1. **Không chắc chắn.** `currentLoad_` khai báo trước nên được khởi tạo **trước**, lúc đó `maxThroughput_` chưa được khởi tạo (và giá trị `{10}` mặc định không được dùng vì initializer list có ghi `maxThroughput_`). `maxThroughput_ / 2` đọc một giá trị chưa khởi tạo → *undefined behavior*.
2. `-Wreorder`: `'MyceliumLink::maxThroughput_' will be initialized after 'int MyceliumLink::currentLoad_'` (và dưới `-Werror` thì thành lỗi).
3. **Cách 1:** Đảo thứ tự **khai báo**: `maxThroughput_` lên trước `currentLoad_`, kèm ghi chú phụ thuộc. **Cách 2:** Không đọc thành viên khác — tính từ tham số: `currentLoad_{((maxThroughput < 1) ? 1 : maxThroughput) / 2}`, hoặc tách luật kẹp ra hàm phụ trong `namespace {}` như Lab 02. Đồng thời nên gắn `explicit`.
</details>

---

#### Bài D — AI Code Review: Kho Sinh Khối Viết Theo Kiểu "Hai Bước Trá Hình"

AI trả về đoạn code sau cho kho sinh khối của `MyceliumNode`. Chỉ ra **4 vấn đề** về khởi tạo và vòng đời:

```cpp
class MyceliumBiomassVault {
public:
    MyceliumBiomassVault() {}
    MyceliumBiomassVault(std::string nodeId, int capacityGrams) {
        nodeId_ = nodeId;
        capacityGrams_ = capacityGrams;
    }
    ~MyceliumBiomassVault() {}
    const std::string& NodeId() const { return nodeId_; }
    int StoredGrams() const { return storedGrams_; }
private:
    std::string nodeId_;
    int capacityGrams_;
    int storedGrams_;
};

const std::string& FindVaultTag(MyceliumBiomassVault vault) {
    return vault.NodeId();
}
```

<details>
<summary>✅ Đáp án Bài D</summary>

1. **Thành viên chưa khởi tạo:** `capacityGrams_`, `storedGrams_` không có `{}`; constructor rỗng không khởi tạo chúng; constructor hai tham số cũng bỏ quên `storedGrams_` → đọc `StoredGrams()` là *undefined behavior*. **Sửa:** `int capacityGrams_{500}; int storedGrams_{0};`, `std::string nodeId_{"NODE-00"};`.
2. **Gán trong thân thay vì initializer list, và không kẹp biên:** `capacityGrams = -50` lọt thẳng vào đối tượng, phá bất biến `capacityGrams_ >= 1`; `nodeId` rỗng cũng lọt. **Sửa:** dùng initializer list có kẹp biên (xem Bài E).
3. **Destructor rỗng tự viết vô ích:** `~MyceliumBiomassVault() {}` không làm gì, chỉ gây nhiễu (và sau này cản trở một số tối ưu của trình biên dịch). **Sửa:** xóa đi — *Rule of Zero*.
4. **Tham chiếu treo trong `FindVaultTag`:** `vault` là **bản sao theo giá trị** (bóng ma sao chép), chết khi hàm `return`; trả `const std::string&` tới thành viên của nó là trả tham chiếu vào đối tượng đã chết. **Sửa:** nhận `const MyceliumBiomassVault& vault` (khi đó tham chiếu trả về trỏ vào đối tượng của người gọi), hoặc trả `std::string` theo giá trị.
</details>

---

#### Bài E — Chuyển `MyceliumBiomassVault` (Bài 025, Bài F) Sang Constructor

Thay hàm `ConfigureVault(nodeId, capacityGrams, initialGrams)` bằng 3 constructor:
- `MyceliumBiomassVault()` — mặc định `"NODE-00"`, `0/500`.
- `MyceliumBiomassVault(const std::string& nodeId, int capacityGrams)` — kho rỗng, **ủy quyền** cho constructor 3 tham số.
- `MyceliumBiomassVault(const std::string& nodeId, int capacityGrams, int initialGrams)` — kẹp biên: `nodeId` rỗng → `"NODE-00"`, `capacityGrams < 1` → `1`, `initialGrams` kẹp vào `[0, capacityGrams_]`.

Dự đoán kết quả của: `{}`, `{"NODE-Beta", 800}`, `{"", -5, 40}`, `{"NODE-Gamma", 300, 999}`.

<details>
<summary>✅ Đáp án Bài E (đã biên dịch và chạy thật)</summary>

```cpp
#include <algorithm>
#include <cassert>
#include <string>

class MyceliumBiomassVault {
public:
    MyceliumBiomassVault() = default;

    MyceliumBiomassVault(const std::string& nodeId, int capacityGrams)
        : MyceliumBiomassVault{nodeId, capacityGrams, 0} {
    }

    MyceliumBiomassVault(const std::string& nodeId, int capacityGrams, int initialGrams)
        : nodeId_{nodeId.empty() ? std::string{"NODE-00"} : nodeId},
          capacityGrams_{(capacityGrams < 1) ? 1 : capacityGrams},
          storedGrams_{std::clamp(initialGrams, 0, capacityGrams_)} {
        AssertInvariant();
    }

    const std::string& NodeId() const { return nodeId_; }
    int StoredGrams() const { return storedGrams_; }
    int CapacityGrams() const { return capacityGrams_; }
    bool IsSealed() const { return isSealed_; }

private:
    void AssertInvariant() const {
        assert(!nodeId_.empty());
        assert(capacityGrams_ >= 1);
        assert(storedGrams_ >= 0 && storedGrams_ <= capacityGrams_);
    }

    // capacityGrams_ khai báo TRƯỚC storedGrams_ vì storedGrams_ dùng nó làm cận trên
    std::string nodeId_{"NODE-00"};
    int capacityGrams_{500};
    int storedGrams_{0};
    bool isSealed_{false};
};
```

Kết quả chạy thật:
```text
NODE-00 0/500
NODE-Beta 0/800
NODE-00 1/1
NODE-Gamma 300/300
```
Ca `{"", -5, 40}` đáng chú ý: sức chứa bị kẹp lên `1`, nên `40` gram ban đầu bị kẹp xuống `1` — luật kẹp biên chạy **theo thứ tự khai báo**, sức chứa được chốt trước rồi mới kẹp lượng chứa.
</details>

---

#### Bài F — Bóng Ma Sao Chép Làm Bộ Đếm Âm

Dùng lại `ScopeProbe` của Lab 02, thêm hàm nhận **theo giá trị**:

```cpp
void Report(ScopeProbe probe) { std::cout << "  Report probe " << probe.Id() << "\n"; }

int live{0};
std::string deathLog{};
{
    ScopeProbe a{live, deathLog, 'A'};
    Report(a);
}
```

Dự đoán `live` ngay sau `Report(a)` và sau khi ra khỏi block, cùng nội dung `deathLog`. Giải thích và sửa.

<details>
<summary>✅ Đáp án Bài F (đã chạy thật)</summary>

```text
  live sau khi tao a = 1
  Report probe A
  live sau Report(a) = 0
  live cuoi = -1, deathLog = 'AA'
```

- Truyền theo giá trị → **copy constructor ngầm** tạo `probe`: chép tham chiếu `liveCounter_`, `deathLog_` và `id_`, nhưng **không chạy** `++liveCounter_`.
- Khi `Report` kết thúc, destructor của `probe` chạy `--liveCounter_` → `live = 0` dù `a` vẫn sống.
- Ra khỏi block, `a` bị hủy → `live = -1`, sổ tử ghi `'A'` hai lần.
- **Sửa:** `void Report(const ScopeProbe& probe)`. Cách **cấm hẳn** việc sao chép một đầu dò (`ScopeProbe(const ScopeProbe&) = delete;`) sẽ được dạy chính thức ở Bài 029–030.
</details>

---

#### Bài G — Tham Chiếu Vào Thành Viên Của Đối Tượng Tạm

```cpp
const std::string& ghostTag{BioHealth{"TMP-Ghost-Long-Name-Over-SSO", 10, 0}.OwnerTag()};
std::cout << ghostTag.size() << "\n";
```

1. Vì sao dòng thứ hai là *undefined behavior* dù trên một số máy nó vẫn in ra `28`?
2. Công cụ nào bắt được lỗi này trên GCC 13 và trên Visual Studio?
3. Sửa bằng hai cách.

<details>
<summary>✅ Đáp án Bài G</summary>

1. Đối tượng tạm chết ở cuối biểu thức đầy đủ của dòng 1; `ghostTag` tham chiếu vào `ownerTag_` của nó. Luật kéo dài vòng đời không áp dụng vì `ghostTag` gắn vào giá trị trả về của `OwnerTag()`, không gắn trực tiếp vào đối tượng tạm. Có thể vẫn in `28` vì vùng nhớ cũ chưa bị ghi đè — nhưng "chạy có vẻ đúng" chính là dạng nguy hiểm nhất của UB: chỉ cần đổi chế độ build hoặc thêm một lời gọi hàm, kết quả sẽ khác.
2. **GCC 13+:** `-Wdangling-reference` (`possibly dangling reference to a temporary`). **Lúc chạy:** AddressSanitizer báo `stack-use-after-scope` (GCC/Clang: `-fsanitize=address`; Visual Studio 2022: `/fsanitize=address`).
3. **Cách 1:** Nhận bản sao `const std::string ghostTag{BioHealth{...}.OwnerTag()};`. **Cách 2:** Đặt tên cho đối tượng: `const BioHealth ghost{"TMP-Ghost-...", 10, 0}; const std::string& ghostTag{ghost.OwnerTag()};` — tham chiếu hợp lệ chừng nào `ghost` còn sống.
</details>

---

#### Bài H — Visual Studio Debugger: Ai Đã Gọi Destructor?

1. Mở Lab 01 trên **Visual Studio 2022**. Đặt **Breakpoint (`F9`)** ở dòng đầu thân `~BioHealth()`.
2. Bấm **`F5`**. Mỗi lần dừng, mở cửa sổ **Call Stack** (`Ctrl + Alt + C`) và cửa sổ **Locals**:
   - Dòng thứ hai trong Call Stack cho biết **hàm nào, dòng nào** đã kích hoạt destructor.
   - Trong Locals, xem `this->ownerTag_` để biết đối tượng nào đang chết.
3. Trả lời:
   - Ở lần dừng đầu tiên, Call Stack trỏ về dòng nào của `main`?
   - Ở lần dừng có `ownerTag_ = "Duplio-DUP12"` và `currentHp_ = 40`, Call Stack trỏ về hàm nào?
   - Ở hai lần dừng cuối, Call Stack trỏ về đâu?
4. **Bonus:** Đặt con trỏ lệnh ở dấu `}` đóng block của Cảnh 1, bấm **`F11` (Step Into)** — quan sát Debugger nhảy thẳng vào destructor dù dòng đó không có lời gọi hàm nào.

<details>
<summary>✅ Hiện tượng quan sát được & Ý nghĩa Bài H</summary>

- **Lần dừng đầu:** `this->ownerTag_ = "Invader-INV02"`, Call Stack trỏ về dòng **`}`** đóng block Cảnh 1 trong `main` — chứng minh destructor được gọi **tại dấu `}`**, không phải tại một câu lệnh nào.
- **Lần dừng `Duplio-DUP12` với `40` HP:** Call Stack trỏ về dấu `}` cuối của **`InspectByValue`** — đây là bản sao tham số chết khi hàm kết thúc. Debugger cho thấy rõ bóng ma sao chép đến từ đâu.
- **Hai lần dừng cuối:** `Duplio-DUP12` (`90` HP — bản gốc) rồi `MyceliumNode-Alpha`, Call Stack trỏ về dấu `}` cuối của **`main`** (sau `return 0;`).
- **Bonus `F11` ở `}`:** Debugger nhảy vào `~BioHealth()` của `sentry` rồi `scout` — thứ tự LIFO hiện ra từng bước một.
</details>

---

### 📋 Checklist Tự Kiểm Trước Khi Bước Sang Bài 027 (`Composition và chia trách nhiệm`)

Syllabus chốt Bài 026 khi anh **giải thích được khi nào hai object được tạo/hủy và vì sao không dùng object ngoài thời gian sống**. Hãy tự tích:

- [ ] **Constructor & initializer list:** Giải thích được vì sao thành viên `const` và tham chiếu chỉ khởi tạo được trong initializer list, và vì sao gán trong thân là "sinh rồi gán đè".
- [ ] **Default constructor & `= default`:** Biết vì sao `T obj{};` hỏng ngay khi thêm constructor có tham số, và khi nào nên/không nên khai báo `T() = default;`.
- [ ] **Thứ tự khởi tạo:** Nói được luật "theo thứ tự khai báo", nhận ra cảnh báo `-Wreorder` và ca đọc thành viên chưa khởi tạo.
- [ ] **Delegating constructor & `explicit`:** Gom luật kẹp biên về một constructor duy nhất; gắn `explicit` cho constructor một tham số.
- [ ] **Destructor & LIFO:** Dự đoán đúng thứ tự `CREATE`/`DESTROY` qua block lồng nhau, vòng lặp, đối tượng tạm và đối tượng có thành viên (Lab 01, Bài A).
- [ ] **Ngoài thời gian sống:** Nhận diện 4 bẫy (trả `T&` tới biến cục bộ, `T&` vào thành viên của đối tượng tạm, bóng ma sao chép, thành viên chưa khởi tạo) và biết công cụ nào bắt được từng bẫy.

> 🚀 **Điểm nối sang Bài 027 (`Composition và chia trách nhiệm`):**
> Ở Cảnh 5 của Lab 01, `DuplioBody` đã *chứa* một `BioHealth` và một `SporeCarapace` — nhưng mới chỉ để quan sát thứ tự sống/chết. Bài 027 sẽ biến quan hệ "**có một**" đó thành công cụ thiết kế thực thụ: tách sinh mệnh (`BioHealth`), khoang chứa (`CargoPod`) và luật chuyến đi thành các lớp riêng biệt, sao cho **đổi sức chứa không buộc phải sửa luật sát thương** — và tránh xa "God Class", lớp ôm đồm mọi việc.
