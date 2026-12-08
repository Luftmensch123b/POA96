# PATH OF AWAKENING — BÀI 017: DANH SÁCH BẰNG `std::vector`
**`std::vector<T>` · Bộ nhớ liên tiếp động · `{}` vs `()` · `.push_back()` · `.size()` vs Chỉ số cuối · Kiểm biên `vec[i]` vs `vec.at(i)` (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Mở đầu **Phần 03 — Danh sách và mô hình dữ liệu** (*Nền dùng được*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:** Bài 004–006 (khởi tạo `{}`, `int`/`double`/`bool`/`const`, `static_cast`), Bài 007 & 009 (`if/else`, `&&`, `||`), Bài 010–011 (hàm, `scope`, `lifetime`, *pass-by-value*), Bài 012 (`std::string`, `.size()`, `.empty()`, kiểu không dấu `std::size_t`), Bài 013–015 (nhập số an toàn, `while`, vòng `for` khoảng nửa mở `[0, N)` & Visual Studio Debugger).
- **Đích cần đạt của Bài 017:**
  1. Đọc hiểu `std::vector<T>` như một danh sách động chứa các phần tử đồng nhất kiểu `T` nằm liên tiếp nhau trong bộ nhớ, tự động mở rộng khi thêm mới và tự thu hồi sạch bộ nhớ khi hết vòng đời.
  2. Phân biệt sắc bén cạm bẫy cú pháp khởi tạo ngoặc nhọn **`{}`** (*danh sách phần tử*) và ngoặc tròn **`()`** (*số lượng phần tử lặp lại*) trên `std::vector`.
  3. Thành thạo `.push_back()`, `.pop_back()`, `.empty()`, `.size()`, `.front()`, `.back()` và giải thích tận gốc định lý sống còn: **"`size()` KHÔNG PHẢI là chỉ số cuối cùng!"**.
  4. Làm chủ truy cập theo chỉ số `0`-based (`vec[i]` vs `vec.at(i)`) kèm công thức kiểm biên vạn năng chống lỗi vượt biên (*Out-of-Bounds / Undefined Behavior*) trên cả danh sách rỗng lẫn danh sách có dữ liệu.

> [!TIP]
> **Nhịp tự học gợi ý (Chia 6 Chặng × 15–25 phút):**
> `std::vector` là cấu trúc dữ liệu quan trọng số 1 của toàn bộ thư viện chuẩn C++ (90% danh sách quái, kho đồ, hạch rễ, đạn bay trong game C++ đều đứng trên vai mảng động liên tiếp giống `std::vector`!). Anh cứ đi thong thả từng chặng và chốt **Trạm tự kiểm 30 giây** cuối mỗi chặng nhé!

---

## Bản đồ 6 Chặng Tự Học — Bài 017

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :--- | :--- |
| **Chặng 1** | **Phần I** | Bước ngoặt Phần 03, đọc hiểu `vector<T>`, kiến trúc bộ nhớ liên tiếp (`size` vs `capacity`), bẫy `{}` vs `()` & `Pass-by-Value` | `01 – 06` | ~20 phút |
| **Chặng 2** | **Phần II** | `.push_back()`, `.pop_back()`, `.empty()`, `.size()` và Định lý bất tử: "`size()` KHÔNG PHẢI chỉ số cuối!" | `07 – 11` | ~20 phút |
| **Chặng 3** | **Phần III** | Đọc/ghi theo chỉ số, `vec[i]` vs `vec.at(i)`, công thức kiểm biên vạn năng, quy đổi Khe `1..N` ↔ Index `0..N-1` & duyệt bằng `for` | `12 – 16` | ~20 phút |
| **Chặng 4** | **Phần IV** | 4 mẫu thực chiến với `std::vector` trong *Prototype of Devourer* (Túi `Theiti`, Mạng `MyceliumNode`, Log từng dòng, Lọc danh sách) | `17 – 20` | ~20 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** 2 chương trình C++20 hoàn chỉnh (Máy kiểm định biên & Trạm quản lý túi sinh khối động), Contract & 10 ca biên | `21 – 24` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Hệ thống 8 bài tập truy vết bộ nhớ `vector`, bẫy `{}`/`()`, bắt bug vượt biên, AI Code Review (có đáp án ẩn) & Checklist | `Bài A – H` | ~30 phút |

---

# CHẶNG 1 — PHẦN I. BẢN CHẤT BỘ NHỚ CỦA `std::vector<T>` & CÚ PHÁP KHỞI TẠO

### 01. Giới hạn của "Biến Rời" và Sự ra đời của Danh Sách Động trong *Prototype of Devourer*

Ở Bài 016 (`Night Foraging Run v0.2`), mỗi khi `Duplio` nhặt được một mảnh tinh thể `Theiti`, ta mới chỉ cộng gộp tất cả vào một biến số đơn `int carriedTheiti{0};`.

Nhưng trong gameplay thật của *Prototype of Devourer*, mỗi mảnh `Theiti` vỡ ra từ các cá thể `Devouka` cổ đại có **độ tinh khiết (*purity*) riêng biệt** (mảnh thứ nhất tinh khiết `4`, mảnh thứ hai tinh khiết `9`, mảnh thứ ba chỉ `2`...). Nếu vẫn cố dùng các biến đơn lẻ như Phần 01–02:
```cpp
int shard0{4};
int shard1{9};
int shard2{2};
// Nhỡ trong chuyến đi người chơi nâng cấp túi nhặt tới 30 mảnh thì sao?!
```
Ba bức tường chắn ngang lập tức xuất hiện:
1. **Không co giãn động lúc chạy:** Lúc viết code anh không thể biết trước ván này người chơi sẽ nhặt `0` mảnh, `3` mảnh hay `25` mảnh.
2. **Không duyệt bằng vòng lặp được:** Vòng `for (int i{0}; i < N; ++i)` (Bài 015) không có cách nào ghép số `i` vào tên biến `shard0`, `shard1`, `shard2`!
3. **Không truyền gọn qua hàm được:** Chẳng lẽ viết hàm có 30 tham số?

Để giải quyết trọn gói bài toán **"một tập hợp có kích thước co giãn tự do lúc chạy và truy cập tức thì theo vị trí `0, 1, 2...`"**, thư viện chuẩn C++ (**STL**) cung cấp **`std::vector`** trong header `<vector>`:

```cpp
#include <vector>

std::vector<int> theitiPouch{4, 9, 2}; // Danh sách đang giữ 3 mảnh Theiti!
```

---

### 02. Cách đọc `std::vector<T>` ở mức sử dụng (Chưa tự viết Template)

Khi nhìn thấy cặp ngoặc nhọn `<...>` gắn ngay sau chữ `std::vector`, anh hãy đọc nó thật tự nhiên như một **nhãn dán trên chiếc thùng chứa**:
- `std::vector` bản thân nó chưa phải là một kiểu hoàn chỉnh, mà là một **khuôn danh sách tổng quát** (*class template* — anh sẽ học đọc sâu chữ ký template ở **Bài 034**, hiện tại tuyệt đối chưa cần tự viết `template`!).
- Khi điền một kiểu dữ liệu cụ thể `T` vào giữa `<T>`, anh tạo ra một kiểu danh sách hoàn chỉnh mà **100% các phần tử bên trong đều phải mang cùng kiểu `T` đó**:

| Cách khai báo | Đọc thành lời | Ứng dụng trong *Prototype of Devourer* |
| :--- | :--- | :--- |
| `std::vector<int>` | Danh sách các số nguyên `int` | Độ tinh khiết của từng mảnh `Theiti` trong túi `Duplio`; bán kính của các `MyceliumNode`. |
| `std::vector<double>` | Danh sách các số thực `double` | Khoảng cách đo được tới từng chùm đèn pha tuần tra của `Invader`. |
| `std::vector<std::string>` | Danh sách các chuỗi `std::string` | Danh sách tên định danh các hạch rễ đã chiếm; các dòng Nhật ký chiến đấu rời nhau. |

> [!NOTE]
> **Tại sao C++ bắt mọi phần tử trong một `vector<T>` phải cùng một kiểu `T`?**
> Vì mỗi kiểu `T` có kích thước byte cố định bằng nhau (ví dụ mỗi `int` đều dài đúng `4` byte). Khi xếp hàng trăm phần tử `int` nằm sát khít cạnh nhau trong RAM, muốn nhảy thẳng tới phần tử thứ `i`, CPU chỉ cần làm đúng 1 phép nhân địa chỉ: `Địa_chỉ_đầu + (i * 4 byte)`! Nhờ vậy, đọc phần tử thứ `0` hay phần tử thứ `10,000` đều nhanh **tức thì như nhau (`O(1)`)**!

---

### 03. Bên dưới nắp máy: Bộ nhớ liên tiếp (*Contiguous Memory*), `size` vs `capacity`

Nếu ở Bài 012 anh đã hiểu cơ chế bên dưới của `std::string` (quản lý dãy `char`), thì cấu trúc bộ nhớ của `std::vector<int>` gần như là **người anh em song sinh** của nó!

Một đối tượng `std::vector<int> pouch{4, 9, 2};` gồm 2 phần phối hợp nhịp nhàng:
1. **Khối điều khiển nhỏ cố định nằm trên *Stack*** (thường 24 byte trên máy 64-bit): giữ **con trỏ địa chỉ** trỏ ra kho *Heap*, **số phần tử thực có (`size`)**, và **sức chứa đã cấp sẵn (`capacity`)**.
2. **Dãy ô nhớ dữ liệu nằm LIÊN TIẾP NHAU 100% trên *Heap*** (*Contiguous Heap Array*):

```mermaid
flowchart LR
    subgraph Stack["Vùng nhớ Stack (Biến điều khiển)"]
        V["pouch<br/>size = 3<br/>capacity = 4"]
    end
    subgraph Heap["Vùng nhớ Heap (Các ô int 4-byte nằm liền kề sát vách nhau)"]
        direction LR
        E0["[0]: 4"] --- E1["[1]: 9"] --- E2["[2]: 2"] --- E3["(Ô dự phòng trống)"]
    end
    V -->|"Trỏ tới đầu dãy"| E0
```

**Ba cơ chế sống còn bên dưới nắp máy:**
1. **Phân biệt `size` và `capacity`:**
   - `size` (`pouch.size()`): số phần tử **đang thực sự tồn tại và hợp lệ để đọc** (ở hình trên là `3`, ứng với chỉ số `0, 1, 2`). **Ô dự phòng thứ 4 chưa phải là phần tử hợp lệ — cấm đọc!**
   - `capacity` (`pouch.capacity()`): tổng số ghế mà `vector` đã xí chỗ sẵn trên *Heap* để các lần thêm phần tử kế tiếp nhét thẳng vào luôn không tốn công xin RAM mới.
2. **Chuyện gì xảy ra khi thêm phần tử mới mà `size == capacity` (Hết ghế dự phòng)?**
   `std::vector` tự động xin một dãy *Heap* mới rộng hơn (thường gấp `1.5` lần trên MSVC Visual Studio hoặc gấp `2` lần trên GCC/Clang), chép toàn bộ các phần tử cũ sang nhà mới, đặt phần tử mới vào cuối, rồi **trả lại dãy *Heap* cũ**! Nhờ nhân lên theo cấp số nhân, chi phí trung bình của thao tác thêm cuối cực rẻ (*amortized `O(1)`*).
3. **Tự động dọn sạch bộ nhớ khi hết `Scope` (RAII — Nối Bài 011 & 012):**
   Ngay khi biến `pouch` đi qua dấu `}` kết thúc phạm vi của nó, hàm hủy của `std::vector` tự động giải phóng hoàn toàn vùng nhớ *Heap*. Anh không bao giờ phải `free` hay `delete` thủ công!

---

### 04. Cạm bẫy Cú pháp Nổi Tiếng Nhất Của `std::vector`: Ngoặc Nhọn `{}` vs Ngoặc Tròn `()`!

Từ Bài 004, ta luôn ưu tiên khởi tạo bằng ngoặc nhọn `{}`. Riêng với `std::vector`, anh **bắt buộc phải phân biệt sắc bén** ý nghĩa hoàn toàn trái ngược giữa `{}` và `()` khi truyền 1 hoặc 2 con số:

| Dòng khai báo | Dùng dấu gì? | `.size()` kết quả | Các phần tử thực sự bên trong | Giải thích cơ chế |
| :--- | :--- | :--- | :--- | :--- |
| `std::vector<int> v1{};` | `{}` rỗng | **`0`** | `[]` *(Danh sách rỗng)* | ✅ Chuẩn mực tạo túi rỗng ban đầu. |
| `std::vector<int> v2{5};` | **`{}`** | **`1`** | **`[5]`** | `{...}` liệt kê **giá trị từng phần tử**: có 1 phần tử mang giá trị `5`! |
| `std::vector<int> v3(5);` | **`()`** | **`5`** | **`[0, 0, 0, 0, 0]`** | `(count)` yêu cầu tạo **`5` phần tử mặc định bằng `0`**! |
| `std::vector<int> v4{5, 2};` | **`{}`** | **`2`** | **`[5, 2]`** | Liệt kê **2 phần tử**: phần tử đầu là `5`, phần tử sau là `2`! |
| `std::vector<int> v5(5, 2);` | **`()`** | **`5`** | **`[2, 2, 2, 2, 2]`** | `(count, value)` yêu cầu tạo **`5` phần tử, mỗi phần tử đều bằng `2`**! |
| `std::vector<std::string> v6(3, "hide");` | **`()`** | **`3`** | `["hide", "hide", "hide"]` | Với chuỗi: `{3, "hide"}` lỗi compile (vì `3` không phải `string`), nên `(3, "hide")` tạo 3 chuỗi `"hide"`. |

> [!WARNING]
> **Quy tắc nhớ 1 lần không bao giờ nhầm:**
> - Muốn tạo danh sách rỗng hoặc **liệt kê đích danh các giá trị phần tử ban đầu** → dùng ngoặc nhọn **`{}`** (`std::vector<int> shards{4, 9, 2};`).
> - Chỉ khi muốn **đặt trước `N` ô giống hệt nhau** (ví dụ tạo bảng `6` hạch rễ đều khởi đầu ở bán kính `10m`) → mới chủ đích dùng ngoặc tròn **`()`** (`std::vector<int> radii(6, 10);`).

---

### 05. Bản sao độc lập (`Deep Copy`) & Truyền `std::vector` vào hàm bằng giá trị (`Pass-by-Value`)

Giống hệt `std::string` ở Bài 012, khi anh gán `vecB = vecA;` hoặc truyền `std::vector<int>` vào hàm theo kiểu *pass-by-value* (Bài 010–011), C++ cấp phát một vùng nhớ mới và **sao chép độc lập toàn bộ danh sách phần tử**:

```cpp
void TryAddShardInside(std::vector<int> copyPouch) {
    copyPouch.push_back(99); // Chỉ thêm vào BẢN SAO cục bộ copyPouch!
}

std::vector<int> AddBonusShard(std::vector<int> pouch) {
    pouch.push_back(10);
    return pouch;            // Trả danh sách mới ra ngoài
}
```
- Gọi `TryAddShardInside(myPouch);` → `myPouch` ngoài `main()` **không hề có thêm phần tử `99` nào**!
- Muốn cập nhật ở giai đoạn Bài 017, phải hứng giá trị trả về: `myPouch = AddBonusShard(myPouch);`.
- *(Góc nhìn hiệu năng hẹn Bài 021)*: Sao chép một `vector` có 10.000 phần tử mỗi lần gọi hàm chỉ để tính tổng là rất tốn kém. Ngay ở **Bài 021 (`Reference và const reference`)**, anh sẽ học viết `int Sum(const std::vector<int>& pouch)` để đọc thẳng danh sách gốc trong `0` byte sao chép!

---

### 06. Vì sao C++ hiện đại dùng `std::vector` thay cho mảng thô kiểu C (`int arr[10]`)?

Khi đọc tài liệu C cũ, anh có thể thấy `int arr[10];`. Trong phát triển phần mềm và game C++20 hiện đại, `std::vector` vượt trội toàn diện cho danh sách động vì:
1. Mảng C đóng cứng kích thước lúc biên dịch, không thể `.push_back()` mở rộng khi nhặt thêm đồ.
2. Mảng C không có `.size()` hay `.empty()`, và khi truyền vào hàm nó tự bị *thoái hóa* thành con trỏ trần làm mất sạch thông tin kích thước — nguồn cơn của vô số lỗi tràn bộ đệm (*buffer overflow*).

#### ⏸️ Trạm tự kiểm Chặng 1 (30 giây)
1. Khai báo `std::vector<int> a{4, 1};` và `std::vector<int> b(4, 1);`. Hãy nêu chính xác `a.size()`, `b.size()` và các phần tử bên trong `a` và `b`!
2. Khi một biến `std::vector<int> temp{1, 2, 3, 4};` khai báo bên trong một hàm chạy tới dấu `}` kết thúc hàm đó, vùng nhớ *Heap* chứa 4 con số kia có cần anh viết lệnh giải phóng thủ công không?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 1</summary>

1. - `a{4, 1}` dùng `{}` (liệt kê phần tử): `a.size() == 2`, bên trong là **`[4, 1]`**.
   - `b(4, 1)` dùng `()` (lặp số lượng): `b.size() == 4`, bên trong là **`[1, 1, 1, 1]`**.
2. **Không cần!** Theo cơ chế *Lifetime* & RAII, hàm hủy của `std::vector` tự động trả sạch toàn bộ vùng nhớ *Heap* ngay khoảnh khắc biến `temp` ra khỏi phạm vi `{}`.
</details>

---

# CHẶNG 2 — PHẦN II. THÊM PHẦN TỬ, `.size()`, `.empty()` & ĐỊNH LÝ "`size()` KHÔNG PHẢI CHỈ SỐ CUỐI!"

### 07. Thêm và Bớt Phần Tử Ở Đuôi Danh Sách: `.push_back()`, `.pop_back()`, `.clear()`

Ba thao tác biến đổi kích thước danh sách thông dụng nhất ở Bài 017:

```cpp
std::vector<int> theitiPouch{}; // []           (size = 0, empty = true)

theitiPouch.push_back(4);       // [4]          (size = 1)
theitiPouch.push_back(9);       // [4, 9]       (size = 2)
theitiPouch.push_back(3);       // [4, 9, 3]    (size = 3)

if (!theitiPouch.empty()) {
    theitiPouch.pop_back();     // [4, 9]       (size = 2 - gỡ bỏ phần tử cuối cùng là 3!)
}

theitiPouch.clear();            // []           (size = 0 - xóa sạch toàn bộ phần tử!)
```

- **`.push_back(value)`:** Đặt bản sao của `value` nối vào **ngay phía sau phần tử cuối cùng hiện có**, tăng `.size()` thêm `1`.
- **`.pop_back()`:** Gỡ bỏ phần tử cuối cùng, giảm `.size()` đi `1`. *(Lưu ý: `.pop_back()` có kiểu trả về là `void` — nó chỉ xóa chứ không trả giá trị vừa xóa; muốn lấy giá trị trước khi xóa thì đọc `.back()` trước rồi mới `.pop_back()`!).*
- **LUẬT SẮT BẢO VỆ BỘ NHỚ:** Tuyệt đối **cấm gọi `.pop_back()` khi `vector` đang rỗng (`empty() == true`)** — gọi trên danh sách rỗng gây *Undefined Behavior* ngay lập tức!

---

### 08. `.empty()` và `.size()` — Sự đồng nhất tuyệt đẹp với `std::string` (Bài 012)

Nhờ thiết kế chuẩn hóa của STL, `.empty()` và `.size()` trên `std::vector` có chữ ký và quy tắc **giống hệt 100%** trên `std::string` mà anh đã học kỹ ở Bài 012:
- `pouch.empty()` trả về `bool` (`true` khi `size() == 0`). Luôn ưu tiên `if (pouch.empty())` khi kiểm tra rỗng.
- `pouch.size()` chạy trong thời gian hằng số `O(1)` và trả về kiểu **số nguyên KHÔNG DẤU `std::size_t`** (`std::vector<T>::size_type`).
- **Nhắc lại bẫy tử thần `0 - 1`:** Khi `pouch` đang rỗng (`pouch.size() == 0`), biểu thức `pouch.size() - 1` **KHÔNG BẰNG `-1`**, mà bị tràn ngược không dấu (*wrap-around*) thành **`18,446,744,073,709,551,615`** trên máy 64-bit!

---

### 09. ĐỊNH LÝ BẤT TỬ CỦA BÀI 017: "`size()` KHÔNG PHẢI LÀ CHỈ SỐ CUỐI CÙNG!"

Đây là câu hỏi kiểm tra tiêu chí hoàn thành chính thức của Bài 017 trong lộ trình `POA96`. Hãy khắc sâu sơ đồ bộ nhớ này vào trực giác của anh:

Giả sử `std::vector<int> shards{4, 9, 3, 7};` đang chứa **`4` mảnh `Theiti`** (`shards.size() == 4`):

```text
Vị trí phần tử (mắt người đếm):   Mảnh thứ 1   Mảnh thứ 2   Mảnh thứ 3   Mảnh thứ 4    (Ngoài mảng!)
                                 ┌──────────┬──────────┬──────────┬──────────┐ ░░░░░░░░░░░░░
Giá trị lưu trong Heap:          │    4     │    9     │    3     │    7     │ ░ RÁC / CẤM ░
                                 └──────────┴──────────┴──────────┴──────────┘ ░░░░░░░░░░░░░
Chỉ số C++ (0-based index):           0          1          2          3             4  <-- shards.size()!
                                      ▲                                ▲             ▲
                                 Chỉ số ĐẦU                       Chỉ số CUỐI   VÙNG NHỚ BẤT HỢP PHÁP!
                                                                 (size() - 1)   (shards[shards.size()])
```

**Tại sao `size()` không bao giờ là một chỉ số hợp lệ để đọc?**
1. Vì C++ đánh chỉ số xuất phát từ **`0`** (khoảng dịch từ đầu mảng: phần tử đầu tiên cách đầu mảng `0` ô!).
2. Nếu có `N` phần tử (`N = shards.size()`), đã mất `1` phần tử đứng ở vị trí `0`, nên `N - 1` phần tử còn lại chỉ trải dài tới vị trí **`N - 1`** (`shards.size() - 1`)!
3. Do đó, tập hợp mọi chỉ số hợp lệ luôn là **khoảng nửa mở `[0, size())`** (khớp hoàn hảo 100% với vòng lặp `for (int i{0}; i < count; ++i)` ở Bài 015!).
4. Đặc biệt, khi danh sách rỗng (`size() == 0`), khoảng `[0, 0)` không chứa bất kỳ con số nào — lúc đó **cả chỉ số `0` cũng nằm ngoài biên!**

---

### 10. Truy cập Phần tử Đầu và Phần tử Cuối An Toàn (`.front()` và `.back()`)

Khi (và chỉ khi!) đã xác nhận danh sách **không rỗng (`!pouch.empty()`)**, anh có 2 cách tương đương để lấy đầu mút:

| Mục tiêu truy cập | Viết qua chỉ số `[]` | Viết qua hàm thành viên ngữ nghĩa | Khuyên dùng |
| :--- | :--- | :--- | :--- |
| **Phần tử đầu tiên** | `pouch[0]` | `pouch.front()` | Cả hai đều rõ; `.front()` đi cặp đẹp với `.back()`. |
| **Phần tử cuối cùng** | `pouch[pouch.size() - 1]` | **`pouch.back()`** | **Ưu tiên `pouch.back()`** — ngắn gọn, đọc lên thấy ngay "phần tử cuối" và không bao giờ sợ gõ nhầm phép trừ `size() - 1`! |

> [!CAUTION]
> **Nhớ kỹ tiền điều kiện:** Cả `pouch[0]`, `pouch.front()` lẫn `pouch.back()` đều **KHÔNG tự kiểm tra rỗng**! Gọi bất kỳ cái nào trong 3 cái đó trên một `vector` đang rỗng (`empty() == true`) đều gây **Undefined Behavior**! Luôn đặt chúng sau rào chắn `if (!pouch.empty())`.

---

### 11. Sửa Giá Trị Phần Tử Đã Có vs Lỗi Dùng `pouch[i] = ...` Để "Tạo Mới" Phần Tử

- Nếu phần tử ở chỉ số `i` **đã tồn tại** (`0 <= i < size()`), anh có thể gán đè giá trị mới cho ô đó bình thường:
  ```cpp
  std::vector<int> nodeRadii{10, 12, 15};
  nodeRadii[1] = 20; // ✅ Hợp lệ: chỉ số 1 đã tồn tại (< size 3) -> nâng cấp từ 12 lên 20!
  ```
- **Bẫy sai lầm cực nặng của người mới:** Khởi tạo `std::vector<int> pouch{};` (đang rỗng, `size == 0`) rồi viết `pouch[0] = 5;` với ý nghĩ *"gán mảnh đầu tiên bằng 5"*!
  - ❌ **SAI TUYỆT ĐỐI!** Toán tử `pouch[0]` **không bao giờ tự mở rộng `vector`**! Khi `pouch` đang rỗng, ô `0` chưa hề được cấp phát → `pouch[0] = 5;` ghi thẳng số `5` đè vào vùng nhớ bất hợp pháp làm sập chương trình!
  - ✅ Muốn thêm phần tử mới vào `vector` đang rỗng (hoặc nối thêm ô mới vào cuối), **bắt buộc phải gọi `pouch.push_back(5);`**!

#### ⏸️ Trạm tự kiểm Chặng 2 (30 giây)
1. Một danh sách `std::vector<int> radii{12, 18, 25, 30, 14};` có `.size()` bằng mấy và chỉ số của phần tử cuối cùng (`14`) là mấy?
2. Đoạn code `std::vector<int> v{}; v[0] = 10;` bị lỗi gì và sửa lại thế nào cho đúng?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 2</summary>

1. `radii.size()` bằng **`5`**, và chỉ số của phần tử cuối cùng là `5 - 1 =` **`4`** (các chỉ số hợp lệ là `0, 1, 2, 3, 4`).
2. Lỗi ghi vượt biên vào vùng nhớ chưa tồn tại (*Undefined Behavior*) vì `v` đang rỗng (`size == 0`, chưa có ô `0`). Sửa đúng: dùng `v.push_back(10);` để cấp phát và thêm phần tử đầu tiên.
</details>

---

# CHẶNG 3 — PHẦN III. ĐỌC THEO CHỈ SỐ, KIỂM BIÊN (`[]` vs `.at()`) & DUYỆT BẰNG `for`

### 12. Giải phẫu hai cửa đọc phần tử: `pouch[i]` (`operator[]`) vs `pouch.at(i)`

C++ cung cấp cho `std::vector` hai cú pháp để đọc/ghi phần tử tại vị trí `i`, mang hai triết lý đánh đổi giữa **Hiệu năng cực đại** và **Lưới bảo hiểm tự động**:

| Tiêu chí so sánh | `pouch[i]` (`operator[]`) | `pouch.at(i)` |
| :--- | :--- | :--- |
| **Kiểm tra biên tự động lúc chạy?** | **Không** (ở bản build tối ưu Release, nó nhảy thẳng tới ô nhớ `base + i * sizeof(T)` trong 1 lệnh máy duy nhất, 0 chi phí thừa!). | **Có!** Luôn chạy một câu `if (i >= size())` ngầm bên trong ở mọi lần gọi. |
| **Chuyện gì xảy ra nếu `i` vượt biên (`i >= size()`)?** | **Undefined Behavior (UB)!** Có thể âm thầm đọc ra một con số rác vô nghĩa như `-858993460`, làm lệch máu/sát thương mà game vẫn chạy tiếp như ma ám, hoặc crash bất thình lình! *(Trên Visual Studio ở chế độ Debug `F5`, thư viện MSVC có bật hộp cảnh báo `vector subscript out of range` giúp bắt lỗi).* | Dừng ngay hành vi đọc rác và ném ra ngoại lệ chuẩn **`std::out_of_range`** (dừng chương trình an toàn với thông báo rõ ràng thay vì âm thầm phá hỏng RAM). |
| **Khi nào dùng trong thực tế?** | Dùng bên trong vòng lặp `for (int i{0}; i < count; ++i)` hoặc ngay sau dòng `if` đã kiểm biên chặt chẽ (nơi ta biết chắc chắn 100% chỉ số hợp lệ). | Rất hữu ích khi mới tập làm quen hoặc ở những đoạn truy cập lẻ không nằm trên đường nóng hiệu năng (*hot path*). |

> [!IMPORTANT]
> **Tư duy của kỹ sư C++ chuyên nghiệp:** Đừng ỷ lại vào `.at(i)` để "cứ truyền đại chỉ số sai rồi mặc kệ chương trình văng `std::out_of_range` tắt phụt trước mặt người chơi"! Trong một tựa game đang chạy, người chơi gõ số khe túi đồ `99` không được phép làm game văng — **anh phải chủ động viết câu `if` kiểm biên để báo nhẹ trên HUD `"Khe #99 không tồn tại"` và giữ game chạy tiếp mượt mà!**

---

### 13. Công thức Kiểm Biên Vạn Năng (*Canonical Bounds Check*)

Khi nhận một chỉ số `int index` (có thể âm, bằng `0`, dương, hoặc bằng/vượt `size()`), công thức kiểm biên an toàn tuyệt đối trong C++20 luôn gồm **đúng 2 vế nối bằng `&&`**:

```cpp
bool IsValidVectorIndex(int index, int vectorSize) {
    return index >= 0 && index < vectorSize;
}
// Cách gọi với vector bất kỳ:
const int count{static_cast<int>(theitiPouch.size())};
if (index >= 0 && index < count) {
    // ✅ AN TOÀN TUYỆT ĐỐI 100% (kể cả khi theitiPouch đang RỖNG count == 0!)
    int shardValue{theitiPouch[static_cast<std::size_t>(index)]};
}
```

**Hãy kiểm chứng công thức này trên mọi trường hợp hiểm nhất:**
1. **Khi `theitiPouch` đang RỖNG (`count == 0`):**
   - Nhập `index = 0` → `0 >= 0` (`true`) **VÀ** `0 < 0` (**`false`!**) → **Chặn đứng ngay lập tức!**
2. **Khi nhập số âm (`index = -1`):**
   - Vế đầu `-1 >= 0` là **`false`** → nhờ cơ chế *short-circuit* của `&&` (Bài 009), dừng kết luận `false` ngay!
   - *(Cảnh báo cạm bẫy cực hiểm nếu không chặn `index >= 0` mà đem ép thẳng `static_cast<std::size_t>(-1) < theitiPouch.size()`)*: số `-1` khi ép sang không dấu `std::size_t` biến thành `18,446,744,073,709,551,615`; hoặc ngược lại nếu để trình biên dịch tự chuyển ngầm `int` sang `size_t` trong phép so sánh `index < theitiPouch.size()`, trình biên dịch `-Wall -Wextra` / `/W4` sẽ báo cảnh báo đỏ *signed/unsigned mismatch* ngay! Ép `count = static_cast<int>(vec.size())` một lần rồi so hai số `int` với nhau là sạch, rõ và an toàn nhất ở quy mô game thông thường.
3. **Khi nhập đúng `index == count` (ví dụ `count == 4`, nhập `4`):**
   - `4 < 4` là **`false`** → chặn gọn lỗi *Off-by-One*!

---

### 14. Cầu nối Giao Diện Game (Khe `1..N`) ↔ Bộ Nhớ C++ (Index `0..N-1`)

Trong *Prototype of Devourer*, trên giao diện túi đồ của `Duplio`, các khe chứa mảnh `Theiti` được đánh số cho người chơi là **Khe #1, Khe #2, ..., Khe #N**. Không game thủ nào muốn thấy "Khe #0"!

Chỉ cần giữ đúng **quy ước chuyển đổi 2 chiều** ở ranh giới UI:
1. **Từ C++ in ra màn hình cho người chơi:** `const int displaySlot{i + 1};` (`0 -> Khe #1`).
2. **Từ phím bấm `slotNumber` của người chơi đưa vào C++:**
   ```cpp
   const int index{slotNumber - 1}; // Đổi từ 1-based về 0-based NGAY LẬP TỨC!
   if (index >= 0 && index < count) {
       // Đọc theitiPouch[static_cast<std::size_t>(index)] an toàn!
   }
   ```
   Thử kiểm tra: người chơi gõ `Khe #0` → `index = -1` (`< 0`, bị chặn!); người chơi gõ `Khe #1` → `index = 0` (đọc phần tử đầu!); người chơi gõ `Khe #(count + 1)` → `index = count` (`>= count`, bị chặn!). Khớp từng milimet!

---

### 15. Duyệt `std::vector` Bằng Vòng Lặp `for` Đếm (Nối Mạch Bài 015)

Ghép khoảng nửa mở `[0, count)` của Bài 015 với `std::vector` của Bài 017, vòng lặp duyệt danh sách chuẩn mực có dạng:

```cpp
const int count{static_cast<int>(theitiPouch.size())};
for (int i{0}; i < count; ++i) {
    std::cout << "Slot #" << (i + 1) << ": "
              << theitiPouch[static_cast<std::size_t>(i)] << '\n';
}
```
- **Thử nghiệm với danh sách rỗng (`count == 0`):** `i = 0`, kiểm tra `0 < 0` (`false`) → vòng lặp chạy `0` lần, không bao giờ chạm vào `theitiPouch[0]`!
- *(Ghi chú nối sang Bài 018)*: Khi anh chỉ muốn đọc xuôi qua mọi phần tử từ đầu đến cuối mà không cần số thứ tự `i`, ngay ở **Bài 018** anh sẽ được mở khóa cú pháp `for (auto shard : theitiPouch)` ngắn chỉ bằng một nửa! Nhưng nắm chắc vòng `for` theo chỉ số `i` ở Bài 017 là nền tảng bắt buộc vì rất nhiều bài toán game cần biết chính xác vị trí `i`, cần so sánh phần tử `i` với phần tử kế bên `i + 1`, hoặc chỉ duyệt nửa danh sách.

---

### 16. Cạm bẫy: Vừa Duyệt `vector` Bằng Vòng `for`, Vừa `push_back` / `pop_back` Lên Chính Nó!

```cpp
// ❌ NGUY HIỂM CHẾT NGƯỜI:
const int count{static_cast<int>(pouch.size())};
for (int i{0}; i < count; ++i) {
    pouch.pop_back(); // Làm co rút pouch.size() ngay trong lúc i vẫn đang tăng tiến tới count cũ!
}
```
- Ở nhịp sau, `pouch.size()` đã tụt nhỏ hơn `i`, khiến `pouch[i]` lao thẳng ra ngoài biên! Ngược lại, nếu viết `for (std::size_t i{0}; i < pouch.size(); ++i)` mà bên trong lại gọi `pouch.push_back(...)`, thì `pouch.size()` cứ dài thêm mãi mỗi nhịp → **vòng lặp vô tận nhồi đầy nổ tung RAM**!
- **Quy tắc kỷ luật:** Khi đang ở bên trong vòng `for` duyệt một `vector`, **không thêm/xóa làm thay đổi kích thước của chính `vector` đó** (nếu cần lọc ra tập hợp mới, hãy `push_back` sang một biến `vector` kết quả thứ hai độc lập!).

#### ⏸️ Trạm tự kiểm Chặng 3 (30 giây)
1. Với `std::vector<int> v{10, 20, 30};`, tại sao viết `for (int i{0}; i <= static_cast<int>(v.size()); ++i)` chắc chắn dẫn tới lỗi đọc vượt biên ở nhịp cuối?
2. Túi đang có `3` mảnh (`Khe #1, #2, #3`). Người chơi muốn soi `Khe #3` (gõ số `3`), công thức quy đổi sang chỉ số C++ `0`-based trả về `index` bằng mấy?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 3</summary>

1. Vì `v.size()` là `3`, dùng dấu `<= 3` khiến nhịp cuối chạy với `i = 3` và đọc `v[3]` — trong khi `v` chỉ có các ô hợp lệ là `0, 1, 2`!
2. `index = slotNumber - 1 = 3 - 1 =` **`2`** (đúng chỉ số của phần tử thứ ba cuối mảng `v[2] = 30`).
</details>

---

# CHẶNG 4 — PHẦN IV. BỐN MẪU THỰC CHIẾN VỚI `std::vector` TRONG *PROTOTYPE OF DEVOURER*

### 17. Mẫu 1 — Thống Kê Tổng Năng Lượng & Tìm Mảnh `Theiti` Tinh Khiết Nhất Trong Túi

Lưu ý cách xử lý trường hợp biên khi túi rỗng ngay ở cổng đầu hàm:
```cpp
int FindHighestPurityShard(std::vector<int> pouch) {
    if (pouch.empty()) {
        return 0; // Túi rỗng -> không có mảnh nào
    }

    // Vì đã chắn !empty(), pouch[0] chắc chắn tồn tại an toàn 100%!
    int bestPurity{pouch[0]};
    const int count{static_cast<int>(pouch.size())};

    // Bắt đầu so từ chỉ số 1 trở đi (không cần tự so pouch[0] với chính nó!)
    for (int i{1}; i < count; ++i) {
        const int current{pouch[static_cast<std::size_t>(i)]};
        if (current > bestPurity) {
            bestPurity = current;
        }
    }
    return bestPurity;
}
```
*(Tại sao khởi tạo `bestPurity{pouch[0]}` tốt hơn `bestPurity{0}`? Vì nếu sau này danh sách chứa nhiệt độ âm `{-12, -5, -20}`, khởi tạo bằng `0` sẽ trả kết quả sai là `0` — một con số không hề có trong danh sách! Lấy phần tử đầu tiên `list[0]` sau khi chắn `!empty()` là chuẩn thuật toán mọi trường hợp).*

---

### 18. Mẫu 2 — Quản Lý & Cường Hóa Một Hạch Rễ Trong Mạng Lưới `MyceliumNode`

```cpp
// Trả về danh sách bán kính mới sau khi nâng cấp hạch rễ tại nodeIndex
std::vector<int> UpgradeNodeRadiusAt(std::vector<int> nodeRadii, int nodeIndex, int bonusMeters) {
    const int count{static_cast<int>(nodeRadii.size())};
    if (nodeIndex < 0 || nodeIndex >= count) {
        std::cout << "-> [Tu choi] Ma hach re #" << nodeIndex << " vuot bien!\n";
        return nodeRadii; // Bảo toàn danh sách gốc
    }

    nodeRadii[static_cast<std::size_t>(nodeIndex)] += bonusMeters;
    return nodeRadii;
}
```

---

### 19. Mẫu 3 — Nâng Cấp Nhật Ký Chiến Đấu Thành Danh Sách Dòng Rời (`std::vector<std::string>`)

Ở Bài 016, ta phải nhồi mọi dòng sự kiện vào chung 1 biến `std::string runChronicle` nối bằng `\n`. Với `std::vector<std::string>`, mỗi biến cố là **1 phần tử độc lập** — anh biết ngay trận đánh có bao nhiêu sự kiện (`logs.size()`), lấy ngay sự kiện vừa mới xảy ra tích tắc trước (`logs.back()`), hoặc chỉ in 3 dòng cảnh báo gần nhất lên góc màn hình HUD!

```cpp
std::vector<std::string> combatLogs{};
combatLogs.push_back("00:15 - Duplio roi khoi vung an toan MyceliumNode.");
combatLogs.push_back("00:42 - Phat hien chum den pha Invader o huong Dong.");
combatLogs.push_back("01:05 - Thu hoach thanh cong manh Theiti tinh khiet cao!");

if (!combatLogs.empty()) {
    std::cout << "Su kien moi nhat: " << combatLogs.back() << '\n';
}
```

---

### 20. Mẫu 4 — Mẫu Lọc Danh Sách Sạch (*Filter Into New Vector*)

Như đã cảnh báo ở Mục 16, không xóa trực tiếp trên `vector` đang duyệt bằng `for`. Khi `Devouka` chỉ muốn tách riêng các mảnh `Theiti` đạt chuẩn đột biến (`purity >= 6`) từ túi thô, ta rót chúng sang một `vector` kết quả mới:

```cpp
std::vector<int> FilterMutationGradeShards(std::vector<int> rawPouch, int minGradePurity) {
    std::vector<int> eliteShards{}; // Túi kết quả mới khởi đầu rỗng

    const int count{static_cast<int>(rawPouch.size())};
    for (int i{0}; i < count; ++i) {
        const int purity{rawPouch[static_cast<std::size_t>(i)]};
        if (purity >= minGradePurity) {
            eliteShards.push_back(purity); // An toàn tuyệt đối vì push vào vector KHÁC!
        }
    }
    return eliteShards;
}
```

#### ⏸️ Trạm tự kiểm Chặng 4 (30 giây)
1. Trong hàm `FindHighestPurityShard` ở Mẫu 1, nếu bỏ quên khối `if (pouch.empty()) { return 0; }` ở đầu hàm, dòng nào ngay bên dưới sẽ gây lỗi nghiêm trọng khi truyền túi rỗng vào?
2. Nếu gọi `FilterMutationGradeShards({3, 8, 5, 9, 2}, 6)`, danh sách trả về có `.size()` bằng mấy và chứa những số nào?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 4</summary>

1. Ngay dòng `int bestPurity{pouch[0]};` sẽ đọc vượt biên vào vùng nhớ bất hợp pháp (*Undefined Behavior*) vì túi rỗng không hề có phần tử `pouch[0]`!
2. Danh sách trả về có `.size() == 2` và chứa **`[8, 9]`** (theo đúng thứ tự xuất hiện ban đầu).
</details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB: MÁY KIỂM ĐỊNH BIÊN & TRẠM QUẢN LÝ TÚI SINH KHỐI ĐỘNG

> [!NOTE]
> Cả 2 chương trình Lab dưới đây đều viết bằng **100% Standard C++20**, đã được biên dịch kiểm chứng thực tế với `g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror` (0 lỗi, 0 cảnh báo) qua đầy đủ các ca danh sách rỗng, phần tử đầu/cuối, chỉ số âm `-1`, chỉ số cấm `index == size()`, `pop_back` khi rỗng và đầy trần khe túi.

### 21A. Bản Lab 1 (Chuẩn đặc tả thực hành Bài 017) — `Duplio Shard Pouch & Boundary Inspector v0.1`

**Đặc tả yêu cầu:**
1. Thay thế các biến khoáng lẻ bằng một danh sách động `std::vector<int> theitiPouch{}`.
2. Kiểm chứng tường minh 3 trạng thái cốt lõi: *(a) Khi danh sách đang rỗng*, *(b) Đọc phần tử đầu (`0`) và phần tử cuối (`size() - 1` / `.back()`) sau khi nạp dữ liệu*, và *(c) Thử nghiệm đọc một chỉ số do người chơi nhập vào để chứng minh `index == size()` là vùng cấm ngoài biên*.

```cpp
#include <iostream>
#include <limits>
#include <string>
#include <vector>

void DiscardRemainingLine() {
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
}

// Kiểm tra chỉ số 0-based có nằm trong khoảng nửa mở hợp lệ [0, list.size()) hay không
bool IsValidIndex(int index, std::vector<int> list) {
    const int count{static_cast<int>(list.size())};
    return index >= 0 && index < count;
}

// Báo cáo phần tử đầu/cuối an toàn (chắn riêng trường hợp danh sách rỗng!)
void InspectPouchEndpoints(std::vector<int> pouch) {
    if (pouch.empty()) {
        std::cout << "[Trang thai tui] Tui dang RONG (size = 0) -> "
                  << "Khong co phan tu dau va khong co phan tu cuoi!\n";
        return;
    }

    const std::size_t lastIndex{pouch.size() - 1};
    std::cout << "[Trang thai tui] So phan tu (size) = " << pouch.size()
              << " | Chi so hop le: [0.." << lastIndex << "]\n";
    std::cout << "  -> Phan tu DAU  (index 0)         : " << pouch[0] << " Theiti\n";
    std::cout << "  -> Phan tu CUOI (index size - 1=" << lastIndex << "): "
              << pouch[lastIndex] << " Theiti (khop .back() = " << pouch.back() << ")\n";
}

int main() {
    std::cout << "=== DUPLIO SHARD POUCH & BOUNDARY INSPECTOR v0.1 (POA17 - LAB 1) ===\n\n";

    // 1. Bắt đầu với danh sách rỗng {} và kiểm chứng an toàn
    std::vector<int> theitiPouch{};
    std::cout << "Buoc 1 - Khi vua khoi tao theitiPouch{}:\n";
    InspectPouchEndpoints(theitiPouch);

    // 2. Thêm 4 mảnh Theiti có độ tinh khiết khác nhau bằng push_back
    theitiPouch.push_back(4);
    theitiPouch.push_back(9);
    theitiPouch.push_back(3);
    theitiPouch.push_back(7);

    std::cout << "\nBuoc 2 - Sau khi push_back 4 manh Theiti:\n";
    InspectPouchEndpoints(theitiPouch);

    const int count{static_cast<int>(theitiPouch.size())};
    std::cout << "Danh sach chi tiet: ";
    for (int i{0}; i < count; ++i) {
        std::cout << "[" << i << "]=" << theitiPouch[static_cast<std::size_t>(i)] << ' ';
    }
    std::cout << "\n(Luu y: size() bang " << count
              << ", nhung chi so " << count << " la VUNG CAM ngoai bien!)\n\n";

    // 3. Cho người chơi thử truy cập theo chỉ số 0-based có kiểm biên
    std::cout << "Buoc 3 - Nhap mot chi so 0-based muon doc thu (thu 0, 3, -1, hoac 4): ";
    int queryIndex{};
    if (!(std::cin >> queryIndex)) {
        if (std::cin.eof()) {
            std::cout << "-> [EOF] Ket thuc kiem thu an toan.\n";
            return 0;
        }
        std::cin.clear();
        DiscardRemainingLine();
        std::cout << "-> [Loi dinh dang] Chi so phai la so nguyen!\n";
        return 0;
    }
    DiscardRemainingLine();

    if (!IsValidIndex(queryIndex, theitiPouch)) {
        std::cout << "-> [CHAN VUOT BIEN] Chi so " << queryIndex
                  << " nam ngoai khoang hop le [0.." << (count - 1) << "]! ";
        if (queryIndex == count) {
            std::cout << "(Day chinh la bay kinh dien: index == size()!)";
        }
        std::cout << '\n';
    } else {
        const int value{theitiPouch[static_cast<std::size_t>(queryIndex)]};
        std::cout << "-> [Doc an toan] theitiPouch[" << queryIndex
                  << "] = " << value << " do tinh khiet Theiti.\n";
    }

    return 0;
}
```

---

### 21B. Bản Lab 2 (Hệ thống Quản lý Túi Động Thực Chiến của `Duplio`) — `Duplio Dynamic Theiti Pouch Console v0.1`

Ghép `std::vector<int>` vào vòng lặp điều phối thực chiến: người chơi nhặt từng mảnh `Theiti` mới vào khe trống (`push_back`), xem báo cáo toàn bộ túi, soi riêng một khe theo số giao diện `1..N` (quy đổi an toàn về `0..N-1`), hoặc vứt bỏ mảnh cuối (`pop_back` có chắn `!empty()`) khi cần nhẹ gánh thoát đèn pha `Invader`:

```cpp
#include <iostream>
#include <limits>
#include <string>
#include <vector>

void DiscardRemainingLine() {
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
}

int CalculateTotalPurity(std::vector<int> pouch) {
    int total{0};
    const int count{static_cast<int>(pouch.size())};
    for (int i{0}; i < count; ++i) {
        total += pouch[static_cast<std::size_t>(i)];
    }
    return total;
}

void PrintPouchReport(std::vector<int> pouch, int maxSlots) {
    const int count{static_cast<int>(pouch.size())};
    std::cout << "\n--- BAO CAO TUI SINH KHOI DUPLIO (" << count
              << "/" << maxSlots << " khe) ---\n";

    if (pouch.empty()) {
        std::cout << "  (Tui dang trong rong - chua co manh Theiti nao)\n";
        return;
    }

    for (int i{0}; i < count; ++i) {
        std::cout << "  Khe #" << (i + 1) << " (index " << i << "): "
                  << pouch[static_cast<std::size_t>(i)] << " tinh khiet\n";
    }
    std::cout << "  -> Manh dau tien : " << pouch.front()
              << " | Manh moi nhat: " << pouch.back()
              << " | Tong nang luong: " << CalculateTotalPurity(pouch) << '\n';
}

int main() {
    const int kMaxSlots{5};
    const int kMinPurity{1};
    const int kMaxPurity{10};

    std::vector<int> theitiPouch{};
    bool isRunning{true};

    std::cout << "=== DUPLIO DYNAMIC THEITI POUCH CONSOLE v0.1 (POA17 - LAB 2) ===\n";

    while (isRunning) {
        std::cout << "\n[Tui: " << theitiPouch.size() << "/" << kMaxSlots << "] "
                  << "1: Nhat manh moi | 2: Xem toan bo tui | 3: Soi 1 khe | "
                  << "4: Vut manh cuoi | 5: Rut ve MyceliumNode: ";

        int choice{};
        if (!(std::cin >> choice)) {
            if (std::cin.eof()) {
                std::cout << "\n-> [EOF] Ngat tin hieu dieu phoi. Thoat an toan.\n";
                break;
            }
            std::cin.clear();
            DiscardRemainingLine();
            std::cout << "-> [Loi dinh dang] Vui long nhap so 1..5!\n";
            continue;
        }
        DiscardRemainingLine();

        if (choice == 1) {
            if (static_cast<int>(theitiPouch.size()) >= kMaxSlots) {
                std::cout << "-> [Day tui] Da dat gioi han " << kMaxSlots
                          << " khe! Hay chon [4] vut bot hoac [5] rut ve.\n";
                continue;
            }

            std::cout << "   Nhap do tinh khiet manh Theiti vua nhat ["
                      << kMinPurity << ".." << kMaxPurity << "]: ";
            int purity{};
            if (!(std::cin >> purity)) {
                if (std::cin.eof()) {
                    std::cout << "\n-> [EOF] Ngat tin hieu khi dang nhap manh.\n";
                    break;
                }
                std::cin.clear();
                DiscardRemainingLine();
                std::cout << "   -> [Loi dinh dang] Huy thao tac nhat.\n";
                continue;
            }
            DiscardRemainingLine();

            if (purity < kMinPurity || purity > kMaxPurity) {
                std::cout << "   -> [Ngoai mien] Do tinh khiet phai trong ["
                          << kMinPurity << ".." << kMaxPurity << "]!\n";
                continue;
            }

            theitiPouch.push_back(purity);
            std::cout << "   -> [Da nhat] Them vao Khe #" << theitiPouch.size()
                      << " (index " << (theitiPouch.size() - 1) << ")!\n";
        } else if (choice == 2) {
            PrintPouchReport(theitiPouch, kMaxSlots);
        } else if (choice == 3) {
            if (theitiPouch.empty()) {
                std::cout << "-> [Tu choi] Tui dang rong, khong co khe nao de soi!\n";
                continue;
            }

            const int count{static_cast<int>(theitiPouch.size())};
            std::cout << "   Nhap so Khe muon soi [1.." << count << "]: ";
            int slotNumber{};
            if (!(std::cin >> slotNumber)) {
                if (std::cin.eof()) {
                    std::cout << "\n-> [EOF] Ngat tin hieu.\n";
                    break;
                }
                std::cin.clear();
                DiscardRemainingLine();
                std::cout << "   -> [Loi dinh dang] So khe phai la so nguyen!\n";
                continue;
            }
            DiscardRemainingLine();

            const int index{slotNumber - 1}; // Quy đổi 1-based UI -> 0-based C++
            if (index < 0 || index >= count) {
                std::cout << "   -> [Vuot bien] Khe #" << slotNumber
                          << " (index " << index << ") khong ton tai! Chi co Khe 1.."
                          << count << ".\n";
                continue;
            }

            std::cout << "   -> [Ket qua soi] Khe #" << slotNumber
                      << " (index " << index << ") chua manh Theiti tinh khiet = "
                      << theitiPouch[static_cast<std::size_t>(index)] << '\n';
        } else if (choice == 4) {
            if (theitiPouch.empty()) {
                std::cout << "-> [Chan loi] Tui dang rong, khong the pop_back()!\n";
                continue;
            }
            const int droppedPurity{theitiPouch.back()};
            theitiPouch.pop_back();
            std::cout << "-> [Nhe ganh] Da vut bo manh cuoi (tinh khiet "
                      << droppedPurity << "). Tui con " << theitiPouch.size() << " manh.\n";
        } else if (choice == 5) {
            isRunning = false;
            std::cout << "-> [Rut lui] Duplio mang tui Theiti ve MyceliumNode!\n";
        } else {
            std::cout << "-> [Ngoai mien] Chi chon tu 1 den 5!\n";
        }
    }

    std::cout << "\n=== TONG KET KHO MYCELIUMNODE ===\n";
    std::cout << "So manh Theiti mang ve : " << theitiPouch.size() << '\n';
    std::cout << "Tong nang luong tinh the: " << CalculateTotalPurity(theitiPouch) << '\n';
    return 0;
}
```

---

### 22. Giải phẫu Hợp Đồng Hàm & Bất Biến Truy Cập Mảng (`Contracts & Bounds Invariants`)

| Hàm / Thao tác | Tiền điều kiện & Kiểm biên bắt buộc | Bất biến bảo toàn |
| :--- | :--- | :--- |
| `IsValidIndex(idx, list)` | Nhận `idx` (`int` có dấu bất kỳ). | Trả về `true` khi và chỉ khi `0 <= idx < static_cast<int>(list.size())`; luôn trả về `false` nếu `list.empty()`. |
| `InspectPouchEndpoints(pouch)` | Kiểm tra `if (pouch.empty())` ngay dòng đầu tiên trước khi chạm `pouch[0]`, `pouch.size() - 1`, hoặc `pouch.back()`. | Không bao giờ gây tràn ngược `0 - 1` hay đọc vượt biên khi túi rỗng. |
| `CalculateTotalPurity(pouch)` | Duyệt `0 .. count - 1`. | Với túi rỗng (`count == 0`), trả về `0` an toàn tuyệt đối. |
| Nhánh `[4]` (`pop_back`) ở Lab 2 | Bắt buộc chắn `if (theitiPouch.empty())` trước khi gọi `.back()` và `.pop_back()`. | `0 <= theitiPouch.size() <= kMaxSlots` (`5`) ở mọi thời điểm. |

---

### 23. Ma Trận Kiểm Thử 10 Ca Biên (`Test Matrix` trên Lab 1 & Lab 2)

| Mã ca | Thao tác kiểm thử | Kết quả hệ thống | Rủi ro C++ được chặn đứng |
| :--- | :--- | :--- | :--- |
| **T1 (Lab 1)** | Vừa khởi tạo `theitiPouch{}` gọi `InspectPouchEndpoints` | Báo rõ túi rỗng (`size = 0`), không có đầu/cuối | Chặn UB `pouch[0]` và tràn ngược `0 - 1` trên danh sách rỗng. |
| **T2 (Lab 1)** | Túi `4` phần tử, nhập `queryIndex = 0` | Đọc đúng phần tử đầu `4` | Kiểm chứng biên dưới `index == 0`. |
| **T3 (Lab 1)** | Túi `4` phần tử, nhập `queryIndex = 3` | Đọc đúng phần tử cuối `7` | Kiểm chứng biên trên hợp lệ `index == size() - 1`. |
| **T4 (Lab 1)** | Túi `4` phần tử, nhập **`queryIndex = 4`** | **`[CHAN VUOT BIEN]`** cảnh báo bẫy `index == size()`! | Chặn lỗi *Off-by-One* phổ biến số 1 của `std::vector`! |
| **T5 (Lab 1)** | Túi `4` phần tử, nhập `queryIndex = -1` | **`[CHAN VUOT BIEN]`** | Chặn lỗi ép số âm `-1` sang `std::size_t` khổng lồ! |
| **T6 (Lab 2)** | Túi đang `0/5` → bấm `3` (Soi khe) hoặc `4` (Vứt cuối) | Báo túi đang rỗng, từ chối an toàn | Chặn `.pop_back()` và đọc khe trên `vector` rỗng. |
| **T7 (Lab 2)** | Nhặt 2 mảnh (`8`, `5`) → bấm `3` soi `Khe #3` | Báo vượt biên (`Khe #3` ứng với `index 2 >= size 2`) | Kiểm chứng quy đổi `slotNumber - 1` tại biên trên. |
| **T8 (Lab 2)** | Đang có 2 mảnh → bấm `3` soi `Khe #0` | Báo vượt biên (`index = -1 < 0`) | Kiểm chứng quy đổi `slotNumber - 1` tại biên dưới. |
| **T9 (Lab 2)** | Nhặt đủ `5/5` mảnh → bấm `1` nhặt thêm mảnh thứ 6 | Báo đầy túi `5/5`, yêu cầu vứt bớt hoặc rút về | Bảo toàn giới hạn thiết kế gameplay `size <= kMaxSlots`. |
| **T10 (Lab 2)** | Bấm `4` vứt mảnh cuối (`5`) → bấm `5` rút về | Túi giảm còn `1` mảnh (`8`), tổng năng lượng = `8` | Kiểm chứng `.back()` + `.pop_back()` cập nhật đúng kích thước. |

---

### 24. Mẹo Vàng Soi Bên Trong Ruột `std::vector` Bằng Visual Studio Debugger (Nối Bài 015)

Khi anh đặt Breakpoint **`F9`** trong `main()` của Lab 1 hoặc Lab 2 rồi nhấn **`F5`** trên Visual Studio:
- Nhìn xuống cửa sổ **`Locals`** hoặc gõ `theitiPouch` vào bảng **`Watch 1`**.
- Visual Studio có bộ hiển thị riêng (*Natvis*) cực xịn cho `std::vector`: anh sẽ thấy ngay dòng `theitiPouch | { size=4 }`!
- Bấm vào mũi tên nhỏ **`▶`** bên trái chữ `theitiPouch`, nó sẽ xổ ra toàn bộ nội tạng thật trong RAM:
  - `[size]` : `4`
  - `[capacity]` : `4` (hoặc `6` sau vài lần mở rộng — anh có thể bấm `F10` qua từng dòng `push_back` để tận mắt thấy khoảnh khắc `[capacity]` tự nhảy vọt lên!)
  - `[0]` : `4`
  - `[1]` : `9`
  - `[2]` : `3`
  - `[3]` : `7`

Nhìn thấy tận mắt bảng này một lần trên Visual Studio, khái niệm `size`, `capacity` và chỉ số `0..size-1` sẽ in sâu vào trí nhớ trực quan của anh mãi mãi!

---

# CHẶNG 6 — PHẦN VI & VII. BÀI TẬP TRUY VẾT BỘ NHỚ, BẪY `{}`/`()`, AI CODE REVIEW & CHECKLIST

> [!IMPORTANT]
> Hãy tự nhẩm truy vết từng ô của `std::vector` cho các bài **Bài A → Bài H** trước khi bấm mở **🔑 Đáp án & Giải thích đối chiếu** ở cuối Phần VI nhé!

### Bài A. Phân Biệt Sắc Bén `{}` và `()` Khi Khởi Tạo `std::vector`
Cho 5 khai báo sau. Hãy ghi chính xác **`.size()`** và **danh sách các phần tử bên trong** của từng biến:
1. `std::vector<int> a{};`
2. `std::vector<int> b{6};`
3. `std::vector<int> c(6);`
4. `std::vector<int> d{4, 10};`
5. `std::vector<int> e(4, 10);`

---

### Bài B. Truy Vết Biến Đổi Kích Thước & Đầu/Cuối Qua Từng Dòng
```cpp
std::vector<int> radii{10, 15};
radii.push_back(22);
radii[0] = 12;
radii.pop_back();
radii.push_back(radii.back() + 5);
```
1. Sau khi chạy xong cả 5 dòng trên: `radii.size()` bằng mấy?
2. Liệt kê giá trị tại từng chỉ số hợp lệ của `radii`, giá trị của `radii.front()` và `radii.back()`.
3. Ở trạng thái cuối đó, chỉ số hợp lệ lớn nhất là số mấy, và chuyện gì xảy ra nếu ai đó đọc `radii[radii.size()]`?

---

### Bài C. Truy Vết `Pass-by-Value` Với `std::vector` (Nối Bài 011)
```cpp
#include <iostream>
#include <vector>

void TryInjectInside(std::vector<int> list) {
    list.push_back(50);
    list[0] = 99;
}

std::vector<int> InjectAndReturn(std::vector<int> list) {
    list.push_back(30);
    return list;
}

int main() {
    std::vector<int> shards{5, 8};

    TryInjectInside(shards);
    std::cout << "1: size=" << shards.size() << ", first=" << shards[0] << '\n';

    shards = InjectAndReturn(shards);
    std::cout << "2: size=" << shards.size() << ", last=" << shards.back() << '\n';
}
```
- **Yêu cầu:** Dự đoán chính xác 2 dòng in ra (`1:` và `2:`) và giải thích vì sao hai thao tác sửa bên trong `TryInjectInside` không làm suy suyển `shards` ngoài `main()`.

---

### Bài D. Bắt 3 Lỗi Vượt Biên Kinh Điển
Chỉ rõ chính xác dòng nào và ở giá trị chỉ số nào mỗi đoạn code sau sẽ đạp vào vùng nhớ bất hợp pháp (*Undefined Behavior*):

- **Đoạn D1:**
  ```cpp
  std::vector<int> v{};
  v[0] = 7;
  ```
- **Đoạn D2:**
  ```cpp
  std::vector<int> v{3, 6, 9};
  int sum{0};
  for (int i{0}; i <= static_cast<int>(v.size()); ++i) {
      sum += v[static_cast<std::size_t>(i)];
  }
  ```
- **Đoạn D3:**
  ```cpp
  int GetLastShard(std::vector<int> v) {
      return v[v.size() - 1];
  }
  // Khi gọi GetLastShard(std::vector<int>{})!
  ```

---

### Bài E. AI Code Review — Bắt 3 Lỗi Ngầm Trong Hàm Kiểm Tra Vùng Phủ Sóng `MyceliumNode`
Giả sử anh nhờ AI viết hàm nhận danh sách khoảng cách từ `Duplio` tới các hạch rễ `MyceliumNode` và trả về khoảng cách gần nhất, cộng thêm hàm đọc khoảng cách của hạch rễ theo số thứ tự người chơi gõ (`1..N`). AI đưa đoạn code sau:
```cpp
int FindClosestNodeDistance(std::vector<int> distances) {
    int minDist{0};
    for (std::size_t i{0}; i < distances.size(); ++i) {
        if (distances[i] < minDist) {
            minDist = distances[i];
        }
    }
    return minDist;
}

int GetDistanceByHumanSlot(std::vector<int> distances, int slotNumber) {
    if (slotNumber <= static_cast<int>(distances.size())) {
        return distances[static_cast<std::size_t>(slotNumber)];
    }
    return -1;
}
```
Hãy soi ra **3 lỗi chí mạng** trong hai hàm trên:
1. Trong `FindClosestNodeDistance`: Chuyện gì xảy ra khi truyền danh sách khoảng cách dương `{25, 12, 40}` vào hàm trên? Tại sao nó luôn trả về kết quả sai bét là `0`?! (Và sửa thế nào để đúng cho cả danh sách rỗng lẫn không rỗng?).
2. Trong `GetDistanceByHumanSlot`: Lỗi quên quy đổi `slotNumber - 1` làm lệch dữ liệu và gây **đọc vượt biên** ở ngay giá trị `slotNumber` hợp lệ nào?
3. Trong `GetDistanceByHumanSlot`: Thiếu điều kiện kiểm biên dưới nào khiến người chơi nhập `slotNumber = -2` vẫn lọt qua câu `if (slotNumber <= ...)` và làm nổ tung bộ nhớ?!
Hãy viết lại cả 2 hàm chuẩn C++20 sạch sẽ!

---

### Bài F. So Sánh `vec[i]` và `vec.at(i)` Bằng Lời
Giả sử `std::vector<std::string> nodes{"Alpha", "Beta"};` (`size == 2`).
1. Khác biệt về hành vi giữa `nodes[5]` và `nodes.at(5)` lúc chạy chương trình là gì?
2. Vì sao dù có `.at()`, trong một hàm nhận số khe từ bàn phím người chơi ta vẫn phải viết `if (index < 0 || index >= count)` để từ chối êm ái thay vì gọi thẳng `nodes.at(index)` mà không kiểm tra?

---

### Bài G. Nhiệm Vụ Thực Hành Đổi Luật Sản Phẩm (Hands-on trên Visual Studio)
Mở mã nguồn **Bản Lab 2 (`Duplio Dynamic Theiti Pouch Console v0.1` ở Mục 21B)** trên Visual Studio và nâng cấp thêm lựa chọn chiến thuật mới:
1. Thêm chức năng **`[5] Tinh Luyện Túi Sinh Khối (Lọc bỏ mảnh tạp chất < 5)`** (đẩy nút *Rút về `MyceliumNode`* sang số **`[6]`**):
   - Khi người chơi chọn `[5]`, dùng kỹ thuật **Mẫu 4 (Mục 20)** tạo một `std::vector<int> refinedPouch{};`, duyệt qua `theitiPouch` và chỉ `push_back` giữ lại những mảnh có độ tinh khiết **`>= 5`**, sau đó gán `theitiPouch = refinedPouch;` và in báo cáo đã lọc bỏ bao nhiêu mảnh tạp chất để dọn chỗ trống trong túi!
2. Đặt Breakpoint `F9` ngay sau dòng `theitiPouch = refinedPouch;`, mở bảng `Watch 1` bấm mũi tên `▶` xổ `theitiPouch` ra để tận mắt kiểm chứng các mảnh `< 5` đã biến mất sạch sẽ!

---

### Bài H. Câu Hỏi Tư Duy Sâu: Tại Sao `size()` Không Phải Chỉ Số Cuối, Và Mở Đường Sang Bài 018–019
1. Hãy giải thích ngắn gọn trong 2–3 câu cho một người mới học lập trình hiểu: *"Tại sao một `std::vector` có `size() == 5` lại không có phần tử `vec[5]`?"*
2. Ở Bài 017 hôm nay, mỗi phần tử trong `theitiPouch` mới chỉ là **một con số `int` đơn lẻ** (độ tinh khiết). Nếu mỗi hạch rễ `MyceliumNode` cần lưu **cùng lúc 4 thông tin đi dính liền nhau** (Tên định danh `std::string`, Tọa độ `x`, Tọa độ `y`, Bán kính an toàn `radius`) nằm trong **1 phần tử của `std::vector`**, theo anh việc dùng 4 cái `vector` rời rạc (`names`, `xs`, `ys`, `radii`) có nhược điểm gì? *(Gợi ý mở đường cho **Bài 018: Duyệt danh sách với `auto`** và **Bài 019: Gom dữ liệu bằng `struct` -> `std::vector<MyceliumNode>`**!).*

---

<details>
<summary>🔑 Mở Gợi ý & Đáp án đối chiếu toàn bộ Bài A → Bài H (Chỉ mở sau khi anh đã tự suy luận!)</summary>

#### Đáp án Bài A
1. `a{}` → `size = 0`, `[]` (rỗng).
2. `b{6}` → `size = 1`, `[6]`.
3. `c(6)` → `size = 6`, `[0, 0, 0, 0, 0, 0]`.
4. `d{4, 10}` → `size = 2`, `[4, 10]`.
5. `e(4, 10)` → `size = 4`, `[10, 10, 10, 10]`.

#### Đáp án Bài B
1. Lần theo từng dòng: `{10, 15}` → `push_back(22)` thành `{10, 15, 22}` → `radii[0] = 12` thành `{12, 15, 22}` → `pop_back()` gỡ `22` còn `{12, 15}` (`back()` lúc này là `15`) → `push_back(15 + 5)` thành **`{12, 15, 20}`**. Vậy **`radii.size() == 3`**.
2. `[0] = 12`, `[1] = 15`, `[2] = 20`; `radii.front() == 12`, `radii.back() == 20`.
3. Chỉ số hợp lệ lớn nhất là **`2`** (`size() - 1`). Đọc `radii[radii.size()]` tức `radii[3]` sẽ truy cập vượt biên ra vùng nhớ cấm (*Undefined Behavior*)!

#### Đáp án Bài C
- `1: size=2, first=5` (vì `TryInjectInside` nhận bản sao *pass-by-value*, mọi lệnh `push_back(50)` và `list[0] = 99` chỉ xảy ra trên bản sao cục bộ rồi bị hủy khi hàm kết thúc!).
- `2: size=3, last=30` (nhờ hàm `InjectAndReturn` trả danh sách mới ra và biến `shards` hứng lại bằng phép gán `=`).

#### Đáp án Bài D
- **Đoạn D1:** `v[0] = 7;` gây UB ngay lập tức vì `v` đang rỗng (`size == 0`, chưa có ô `0`).
- **Đoạn D2:** Ở nhịp lặp cuối khi `i == 3` (do viết sai `i <= 3` thay vì `i < 3`), `v[3]` đọc vượt ra ngoài mảng `3` phần tử `{0, 1, 2}`!
- **Đoạn D3:** Khi truyền `vector` rỗng, `v.size()` bằng `0` kiểu không dấu `std::size_t` → `0 - 1` cuộn thành `18,446,744,073,709,551,615` → `v[...]` đọc nổ bộ nhớ ngay lập tức!

#### Đáp án Bài E (AI Code Review)
1. **Lỗi khởi tạo `minDist{0}`:** Mọi khoảng cách `{25, 12, 40}` đều `> 0`, nên điều kiện `distances[i] < minDist` (`< 0`) **không bao giờ đúng** → hàm luôn trả về `0` thay vì `12`! Phải chắn `if (distances.empty()) return -1;` (mã rỗng), rồi khởi tạo `int minDist{distances[0]};`!
2. **Lỗi quên `- 1` và đọc vượt biên:** Khi người chơi nhập `slotNumber == distances.size()` (ví dụ có `3` hạch rễ, người chơi gõ số `3` để xem hạch rễ thứ 3 — hoàn toàn hợp lệ!), `3 <= 3` là `true`, rồi code đọc thẳng `distances[3]` → **vượt biên ngay tại `index == size()`**! (Và khi gõ `1` lại đọc nhầm `distances[1]` là hạch rễ thứ 2, bỏ sót hoàn toàn `distances[0]`!).
3. **Lỗi thiếu chặn biên dưới:** Nhập `slotNumber = 0` (đổi ra `index = -1`) hoặc `slotNumber = -2` đều thỏa `<= size()`, khi ép sang `std::size_t` biến thành số dương khổng lồ đọc sập bộ nhớ!
- **Bản sửa chuẩn C++20:**
  ```cpp
  int FindClosestNodeDistance(std::vector<int> distances) {
      if (distances.empty()) {
          return -1; // Mã báo hiệu danh sách rỗng
      }
      int minDist{distances[0]};
      const int count{static_cast<int>(distances.size())};
      for (int i{1}; i < count; ++i) {
          const int current{distances[static_cast<std::size_t>(i)]};
          if (current < minDist) {
              minDist = current;
          }
      }
      return minDist;
  }

  int GetDistanceByHumanSlot(std::vector<int> distances, int slotNumber) {
      const int count{static_cast<int>(distances.size())};
      const int index{slotNumber - 1};
      if (index < 0 || index >= count) {
          return -1;
      }
      return distances[static_cast<std::size_t>(index)];
  }
  ```

#### Đáp án Bài F
1. `nodes[5]` không kiểm tra biên, gây *Undefined Behavior* (đọc vùng nhớ rác / crash ngẫu nhiên). `nodes.at(5)` có kiểm tra `5 >= 2` và chủ động ném ngoại lệ `std::out_of_range`.
2. Vì nếu không bắt ngoại lệ mà gọi thẳng `nodes.at(index)` với số sai do người chơi gõ, ngoại lệ `std::out_of_range` chưa được xử lý sẽ gọi `std::terminate()` **tắt phụt toàn bộ game ngay trước mặt người chơi**! Kiểm biên bằng `if` cho phép in thông báo hướng dẫn nhẹ nhàng và tiếp tục vòng lặp game.

#### Đáp án Bài G (Đoạn code gợi ý cho nhánh `[5] Tinh Luyện`)
```cpp
} else if (choice == 5) {
    const int kMinRefineGrade{5};
    const int oldCount{static_cast<int>(theitiPouch.size())};
    std::vector<int> refinedPouch{};

    for (int i{0}; i < oldCount; ++i) {
        const int purity{theitiPouch[static_cast<std::size_t>(i)]};
        if (purity >= kMinRefineGrade) {
            refinedPouch.push_back(purity);
        }
    }

    const int removedCount{oldCount - static_cast<int>(refinedPouch.size())};
    theitiPouch = refinedPouch;
    std::cout << "-> [Tinh luyen] Da loai bo " << removedCount
              << " manh tap chat (< 5). Tui con " << theitiPouch.size() << " manh tinh anh!\n";
}
```

#### Đáp án Bài H
1. Vì chỉ số mảng trong C++ là độ dịch tính từ đầu vùng nhớ nên bắt đầu từ **`0`**; `5` phần tử đã chiếm gọn các vị trí `0, 1, 2, 3, 4` (`0` đến `size() - 1`), nên vị trí `5` nằm ở ô thứ 6 bên ngoài vùng nhớ đã cấp phát của `vector`.
2. Dùng 4 `vector` song song rời rạc rất dễ bị **lệch đồng bộ** (xóa hay thêm nhầm ở `names` mà quên xóa ở `radii` là toàn bộ tọa độ và bán kính gắn sai hết sang hạch rễ khác!). Sang **Bài 019 (`struct`)**, anh sẽ gom cả 4 trường đó vào một `struct MyceliumNode` duy nhất và quản lý bằng một danh sách thống nhất `std::vector<MyceliumNode>` cực sạch!
</details>

---

## PHẦN VII. TỔNG KẾT 6 NGUYÊN LÝ CỐT LÕI & CHECKLIST HOÀN THÀNH BÀI 017

### Sáu nguyên lý cốt lõi cần khắc sâu
1. **`std::vector<T>` là danh sách động chứa các phần tử đồng nhất kiểu `T` nằm liên tiếp trên *Heap*:** đọc phần tử theo chỉ số cực nhanh `O(1)`, tự động mở rộng sức chứa khi `.push_back()` và tự động giải phóng bộ nhớ khi hết `scope` (RAII).
2. **Phân biệt dứt khoát `{}` và `()`:** `std::vector<int> v{5, 2};` tạo **2 phần tử `[5, 2]`**, còn `std::vector<int> v(5, 2);` tạo **5 phần tử `[2, 2, 2, 2, 2]`**; khởi tạo rỗng chuẩn luôn là `std::vector<int> v{};`.
3. **Định lý sống còn: "`size()` KHÔNG PHẢI chỉ số cuối cùng!"** — mọi chỉ số hợp lệ nằm trong khoảng nửa mở **`[0, size())`** (từ `0` đến `size() - 1`). Khi `empty() == true` (`size() == 0`), không có cả phần tử đầu lẫn phần tử cuối!
4. **Không bao giờ dùng `v[i] = ...` để thêm phần tử mới và không gọi `.front()`, `.back()`, `.pop_back()` khi chưa chắn `!v.empty()`:** muốn mở rộng phần tử mới phải dùng `.push_back()`.
5. **Công thức kiểm biên chuẩn cho chỉ số `int index`:** `index >= 0 && index < static_cast<int>(v.size())` (và luôn quy đổi số thứ tự khe giao diện `1..N` về `index = slotNumber - 1` ngay trước khi kiểm biên).
6. **Không thay đổi kích thước (`push_back` / `pop_back` / `clear`) của chính `vector` đang được duyệt trong vòng `for`:** nếu cần lọc phần tử, hãy đẩy kết quả sang một `vector` mới độc lập.

### Checklist tự rà soát trước khi bước sang Bài 018 (`Duyệt danh sách và đọc auto`)
- [ ] Đọc hiểu `std::vector<int>`, `std::vector<double>`, `std::vector<std::string>` và phân biệt được `size` với `capacity`.
- [ ] Không bao giờ nhầm giữa `std::vector<int>{5, 2}` và `std::vector<int>(5, 2)`.
- [ ] Giải thích trôi chảy vì sao `size()` không phải chỉ số cuối và viết đúng điều kiện kiểm biên cho cả danh sách rỗng, chỉ số âm và `index >= size()`.
- [ ] Phân biệt được `v[i]` và `v.at(i)`, cũng như hành vi sao chép khi truyền `std::vector` bằng giá trị.
- [ ] Hoàn thành tự truy vết và đối chiếu các bài tập ở Phần VI.
