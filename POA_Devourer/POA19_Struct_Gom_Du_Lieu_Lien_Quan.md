# PATH OF AWAKENING — BÀI 019: `STRUCT` GOM DỮ LIỆU LIÊN QUAN
**Tự thiết kế Kiểu Dữ Liệu Gộp `struct` · Khởi tạo `{}` & *Designated Initializers* C++20 · `std::vector<Struct>` · Tư duy Mô hình hóa Vật phẩm vs Toàn Kho (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Phần 03 — Danh sách và mô hình dữ liệu (*Nền dùng được*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:** Bài 010 (hàm tự do nhận tham số & trả về giá trị), Bài 011 (phạm vi sống & bản sao *pass-by-value*), Bài 012 (`std::string`, `std::getline`), Bài 017 (`std::vector<T>`, `.size()`, `.empty()`, `.push_back()`), Bài 018 (`auto`, `range-based for` vs vòng lặp theo chỉ số `i`, nhận diện bẫy sửa bản sao).
- **Đích cần đạt của Bài 019:**
  1. Thiết kế được kiểu **`struct`** gom các trường dữ liệu gắn bó chặt chẽ vào chung một đơn vị, có **giá trị mặc định an toàn** cho mọi thành viên và khởi tạo thành thạo bằng `{}` (kể cả *Designated Initializers* chuẩn C++20).
  2. Hiểu thấu bố cục bộ nhớ của một biến `struct`, cơ chế **sao chép từng thành viên** (*member-wise copy*), và cách đọc/sửa đúng phần tử bên trong danh sách `std::vector<SporeItem>` qua chuỗi truy cập `pouch[idx].field`.
  3. Nắm vững **Tư duy Mô hình hóa Dữ liệu Game**: phân biệt rạch ròi giữa **thông số mô tả bản chất vật phẩm** với **số lượng đang nắm giữ**, và biết chính xác **trường nào thuộc về MỘT vật phẩm (`SporeItem`) thay vì thuộc về TOÀN KHO (`DuplioCargoPod`)** hay dữ liệu dẫn xuất tính bằng hàm.
  4. Thực hành mở rộng mô hình dữ liệu: tự tay thêm một trường mới vào `struct` và cập nhật đồng bộ phép tính tổng khối lượng khoang mang vác của `Duplio` mà không làm rách logic các nơi khác.

> [!TIP]
> **Nhịp tự học gợi ý (Chia 6 Chặng × 15–25 phút):**
> Bài 019 là bước ngoặt đưa anh từ "người lập trình xoay xở với các biến số/chuỗi rời rạc" thành **người thiết kế mô hình thế giới game**! Lần đầu tiên trong lộ trình, anh tự định nghĩa những kiểu dữ liệu mang đúng tên thực thể của *Prototype of Devourer* như `SporeItem`, `MyceliumNodeRecord`, `DuplioCargoPod`. Cứ thong thả chốt từng Trạm tự kiểm 30 giây cuối mỗi Chặng nhé!

---

## Bản đồ 6 Chặng Tự Học — Bài 019

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :--- | :--- |
| **Chặng 1** | **Phần I** | Thảm họa nhiều `vector` song song, giải phẫu bộ nhớ `struct`, giá trị mặc định, 3 cách khởi tạo `{}` & toán tử `.` | `01 – 05` | ~20 phút |
| **Chặng 2** | **Phần II** | Cơ chế sao chép từng thành viên (*member-wise copy*), truyền/trả `struct` qua hàm tự do & cạm bẫy so sánh `==` | `06 – 09` | ~20 phút |
| **Chặng 3** | **Phần III** | Bộ nhớ 2 tầng của `std::vector<SporeItem>`, biểu thức `pouch[idx].field`, bẫy sửa bản sao & cảnh báo trình biên dịch dẫn tới Bài 021 | `10 – 13` | ~20 phút |
| **Chặng 4** | **Phần IV** | **Tư duy Mô hình hóa:** Mô tả vật phẩm vs Số lượng giữ · Trường của 1 Món vs Trường của Toàn Kho vs Giá trị dẫn xuất | `14 – 17` | ~20 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** 2 chương trình C++20 hoàn chỉnh (Giải phẫu `struct` & Trạm Kiểm toán Khoang `Duplio`), Contract & 10 ca biên | `18 – 21` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Hệ thống 8 bài tập thiết kế mô hình, truy vết bộ nhớ, AI Code Review, nâng cấp luật tải trọng (có đáp án ẩn) & Checklist | `Bài A – H` | ~25 phút |

---

# CHẶNG 1 — PHẦN I. VÌ SAO CẦN `struct` & GIẢI PHẪU BỘ NHỚ CỦA KIỂU DỮ LIỆU GỘP

### 01. Cơn ác mộng "Nhiều `vector` rời rạc chạy song song" (*Parallel Vectors*)

Ở cuối Bài 018, cá thể `Duplio` của anh đã biết mang danh sách độ tinh khiết `std::vector<int>` hoặc danh sách tên vật phẩm `std::vector<std::string>`.
Nhưng trong một chuyến lẩn trốn ban đêm thực sự của *Prototype of Devourer*, mỗi ngăn vật phẩm trong túi sinh khối của `Duplio` không chỉ là một con số trơ trọi. Một mẫu vật hoàn chỉnh luôn gồm **nhiều mảnh thông tin gắn chặt với nhau như hình với bóng**:
1. **Mã định danh nội bộ (`id`):** chuỗi ngắn không dấu cách để code tra cứu chính xác (ví dụ `"theiti_shard"`).
2. **Tên hiển thị trên HUD (`displayName`):** chuỗi đầy đủ cho người chơi đọc (ví dụ `"Mảnh Vỡ Tinh Thể Theiti"`).
3. **Khối lượng đơn vị (`unitWeight`):** cân nặng của **1 viên** tính bằng gam sinh học (ví dụ `10` g).
4. **Số lượng đang giữ (`quantity`):** số viên hiện có trong ngăn túi đó (ví dụ `4` viên).

Nếu chưa có `struct`, người mới học thường cố xoay xở bằng kỹ thuật **"Nhiều mảng chạy song song" (*Parallel Vectors*)** — tạo 4 chiếc `std::vector` rời rạc và tự ngầm hiểu với nhau rằng *"cùng chỉ số `idx` là thuộc cùng một món đồ"*:

```cpp
// ❌ THIẾT KẾ MỎNG MANH (PARALLEL VECTORS): 4 danh sách rời rạc tự hẹn ngầm chỉ số!
std::vector<std::string> itemIds{"theiti_shard", "mycelium_gel"};
std::vector<std::string> itemNames{"Manh Vo Theiti", "Dich Nhay Re"};
std::vector<int> itemUnitWeights{10, 6};
std::vector<int> itemQuantities{4, 5};
```

Thiết kế này nổ tung ngay khi quy mô code vượt quá vài chục dòng vì **3 tử huyệt chí mạng**:
- **Tử huyệt 1 — Lệch pha chỉ số (*Index Desynchronization*):** Khi nhặt thêm món đồ thứ 3, anh nhớ gọi `push_back` vào `itemIds`, `itemNames`, `itemQuantities`, nhưng **quên mất `itemUnitWeights.push_back(...)`**! Thế là `itemIds.size()` bằng `3` còn `itemUnitWeights.size()` vẫn bằng `2`. Lượt duyệt kế tiếp đọc `itemUnitWeights[2]` sẽ bắn thẳng vào vùng nhớ ngoài biên (*Undefined Behavior / Crash*)!
- **Tử huyệt 2 — Chữ ký hàm phình to khủng khiếp:** Muốn viết một hàm `PrintInventory(...)` hay `CalculateTotalWeight(...)`, anh phải truyền lê thê 4–5 cái `std::vector` vào danh sách tham số. Thêm 1 thuộc tính mới cho vật phẩm là phải đi sửa chữ ký của hàng chục hàm!
- **Tử huyệt 3 — Trình biên dịch không hiểu mối liên kết:** Với C++, 4 chiếc `vector` kia là 4 người dưng nước lã. Máy không hề bảo vệ bất biến *"mỗi vật phẩm bắt buộc có đủ 4 thông số"*.

Giải pháp triệt để của C++ là: **Gói tất cả các thông tin cùng mô tả MỘT thực thể vào trong một kiểu dữ liệu gộp duy nhất mang tên `struct` (*Structure*)**, rồi chỉ dùng **MỘT danh sách duy nhất** chứa các gói đó!

```mermaid
flowchart LR
    subgraph Bad["❌ Thiết kế Rời Rạc: 4 Parallel Vectors (Dễ lệch chỉ số!)"]
        V1["itemIds: [0] [1] [2]"]
        V2["itemNames: [0] [1] [2]"]
        V3["itemWeights: [0] [1] (QUÊN push_back!)"]
        V4["itemQuantities: [0] [1] [2]"]
    end

    subgraph Good["✅ Thiết kế Chuẩn: 1 std::vector chứa struct SporeItem"]
        S0["[0] SporeItem (id + name + unitWeight + quantity)"]
        S1["[1] SporeItem (id + name + unitWeight + quantity)"]
        S2["[2] SporeItem (id + name + unitWeight + quantity)"]
        S0 --> S1 --> S2
    end
```

---

### 02. `struct` là gì? Phân biệt "Bản Thiết Kế Khuôn Kiểu" và "Biến Thực Thể Sống"

**`struct`** (viết tắt của *structure* — cấu trúc dữ liệu) là công cụ cho phép anh **tự định nghĩa một kiểu dữ liệu mới** bằng cách gom nhiều biến thành phần có tên và kiểu rõ ràng (gọi là **thành viên dữ liệu** — *data members* hay *fields*) lại dưới một cái tên chung.

Trước khi viết dòng code đầu tiên, anh cần nắm cực chắc sự khác biệt về bộ nhớ giữa **2 khái niệm**:

| Khái niệm | Trong thế giới đời thực | Trong C++ | Có chiếm bộ nhớ RAM khi chạy không? |
| :--- | :--- | :--- | :--- |
| **Định nghĩa `struct`** (*Type Definition*) | Tờ bản vẽ thiết kế khuôn đúc viên nang sinh học | `struct SporeItem { ... };` (tương đương cấp độ với tên kiểu `int`, `double`, `std::string`) | **KHÔNG tốn 1 byte RAM nào!** Đây chỉ là bản quy ước cho trình biên dịch biết khuôn hình kiểu mới. |
| **Biến của `struct`** (*Object / Instance*) | Chiếc viên nang thật được đúc ra từ tờ bản vẽ đó | `SporeItem coreItem{...};` (tương đương với biến `int hp{45};`) | **CÓ!** Lúc khai báo biến, RAM mới thực sự được cấp phát đủ chỗ cho tất cả các thành viên bên trong. |

> **Thuật ngữ chuẩn C++:** Khi anh tạo một biến từ kiểu `struct` (ví dụ `SporeItem coreItem{...};`), tài liệu C++ gọi `coreItem` là một **đối tượng (*object*)** hay **thực thể (*instance*)** mang kiểu `SporeItem`. Từ một bản vẽ `struct SporeItem`, anh có thể đúc ra hàng trăm biến `SporeItem` độc lập nhau trong bộ nhớ!

---

### 03. Giải phẫu Bố cục Bộ nhớ của một Biến `struct`

Khi một biến `struct` được tạo ra trên *Stack* (hoặc nằm trong mảng *Heap* của `std::vector`), các thành viên của nó được bố trí như thế nào trong RAM?

Xét một cấu trúc tọa độ Hạch Rễ đơn giản:
```cpp
struct GridCoord {
    int x{0};
    int y{0};
    int dangerLevel{1};
};
```
Khi ta khai báo `GridCoord nodePos{12, -5, 3};` trong hàm `main()`:
1. C++ cấp phát **một khối bộ nhớ liền mạch duy nhất** trên *Stack* cho biến `nodePos`.
2. Bên trong khối đó, các thành viên **luôn luôn xếp nối tiếp nhau theo ĐÚNG THỨ TỰ anh đã viết trong `struct`**: ô `x` (`4` byte) đứng đầu, ngay sát sau là ô `y` (`4` byte), rồi đến ô `dangerLevel` (`4` byte) → tổng cộng `12` byte liền kề!

```
Khối nhớ của biến nodePos trên Stack (12 byte liền mạch):
┌───────────────┬───────────────┬─────────────────────┐
│   nodePos.x   │   nodePos.y   │ nodePos.dangerLevel │
│      12       │      -5       │          3          │
│   (4 bytes)   │   (4 bytes)   │      (4 bytes)      │
└───────────────┴───────────────┴─────────────────────┘
  Địa chỉ +0      Địa chỉ +4          Địa chỉ +8
```

> [!NOTE]
> **Ghi chú tinh tế về Căn chỉnh Ô nhớ (*Memory Alignment Padding*):**
> Nếu một `struct` trộn lẫn các kiểu có kích thước lệch nhau (ví dụ một `bool` `1` byte đứng trước một `int` `4` byte hoặc `std::string` `24–32` byte), trình biên dịch có thể tự động chèn thêm `1–7` byte đệm trống (*padding bytes*) ở giữa để mỗi thành viên nằm đúng địa chỉ chẵn mà CPU đọc nhanh nhất trong 1 chu kỳ lệnh. Vì vậy, `sizeof(MyStruct)` đôi khi **lớn hơn hoặc bằng** tổng `sizeof` từng thành viên cộng lại — đó là cơ chế tối ưu phần cứng hoàn toàn bình thường của C++, anh không cần tự tính tay số byte đệm ở giai đoạn này, chỉ cần nhớ quy luật bất biến: **thứ tự các thành viên trong bộ nhớ luôn giữ nguyên 100% như thứ tự khai báo trong `struct`!**

---

### 04. Cú pháp Khai báo `struct` Chuẩn C++20, Giá trị Mặc định & Lỗi Quên `;`

Hãy nhìn mẫu khai báo chuẩn mực nhất của một `struct` trong C++20 cho *Prototype of Devourer*:

```cpp
#include <string>

// Tên kiểu struct đặt theo chuẩn PascalCase (ViếtHoaChữĐầuMỗiTừ)
struct SporeItem {
    std::string id{""};          // Mã định danh duy nhất (vd: "theiti_shard")
    std::string displayName{""}; // Tên hiển thị trên HUD
    int unitWeight{0};           // Khối lượng lõi của 1 đơn vị (gam sinh học)
    int quantity{0};             // Số lượng đơn vị đang giữ trong ngăn (>= 0)
}; // <--- DẤU CHẤM PHẨY BẮT BUỘC KẾT THÚC ĐỊNH NGHĨA KIỂU!
```

Ba quy tắc vàng cần khắc cốt ghi tâm ngay tại đây:
1. **Nơi đặt định nghĩa `struct`:** Đặt ở **ngoài và phía trên** các hàm cần dùng đến nó (bao gồm phía trên `main()`), để mọi hàm trong file đều nhận diện được tên kiểu `SporeItem`.
2. **Luôn gắn Giá trị Mặc định ngay tại chỗ khai báo thành viên (*Default Member Initializers* `{}`):**
   - Trong C++, nếu anh viết cộc lốc `int unitWeight; int quantity;` (không có `{0}`), rồi ở đâu đó có người tạo biến `SporeItem temp;` mà quên gán giá trị, hai ô `int` kia sẽ chứa **rác bộ nhớ ngẫu nhiên** (ví dụ `-858993460` gam!), làm nổ tung phép tính tải trọng kho!
   - Khi anh gắn sẵn `int unitWeight{0};` và `int quantity{0};` ngay trong bản vẽ `struct`, anh đã dựng một **lớp đệm an toàn tự động**: bất kỳ thành viên nào không được truyền giá trị lúc tạo biến sẽ tự động nhận giá trị mặc định sạch sẽ, không bao giờ tồn tại rác bộ nhớ!
3. **Bẫy biên dịch kinh điển số 1 — Quên dấu chấm phẩy `;` sau ngoặc nhọn đóng `};`:**
   - Khác với thân hàm `int Foo() { ... }` hay khối `if (...) { ... }` không có dấu `;` ở cuối, định nghĩa `struct Name { ... };` **BẮT BUỘC phải kết thúc bằng dấu chấm phẩy `;`**!
   - Nếu anh quên dấu `;` này, trình biên dịch sẽ tưởng hàm viết ngay phía dưới là một biến của `struct`, rồi báo lỗi cực kỳ kỳ quái ở dòng kế tiếp như: `error: multiple types in one declaration` hoặc `C2628: 'SporeItem' followed by 'int' is illegal (did you forget a ';'?)`. Thấy lỗi này, việc đầu tiên là ngước lên kiểm tra `};` của `struct` vừa viết!

---

### 05. Ba Cách Khởi Tạo Biến `struct` bằng `{}` & Toán tử Dấu Chấm `.`

Sau khi đã có khuôn `struct SporeItem`, ta đúc các biến vật phẩm cụ thể bằng ngoặc nhọn `{}` (*Aggregate Brace Initialization*) theo 3 cách linh hoạt:

#### Cách 1: Khởi tạo rỗng `{}` (Nhận toàn bộ giá trị mặc định)
```cpp
SporeItem emptySlot{};
// emptySlot.id == "", emptySlot.displayName == "", unitWeight == 0, quantity == 0
```

#### Cách 2: Khởi tạo theo thứ tự vị trí (*Positional Initialization*)
Truyền các giá trị vào `{...}` theo **đúng thứ tự từ trên xuống dưới** của các thành viên trong `struct`:
```cpp
SporeItem coreShard{"theiti_shard", "Manh Vo Theiti", 10, 4};
// id = "theiti_shard", displayName = "Manh Vo Theiti", unitWeight = 10, quantity = 4
```
> **Cẩn trọng với hai trường cùng kiểu liền kề:** Ở Cách 2, cả `unitWeight` (`10`) và `quantity` (`4`) đều mang kiểu `int`. Nếu gõ nhầm thứ tự thành `{"theiti_shard", "Manh Vo Theiti", 4, 10}`, trình biên dịch **không báo lỗi** (vì cả hai đều là `int` hợp lệ!), nhưng ngữ nghĩa bị đảo ngược thành *"nặng 4g, có 10 viên"*. Để triệt tiêu rủi ro nhầm cột này khi `struct` có từ 4 trường trở lên, C++20 trang bị cho anh Cách 3 cực kỳ sắc bén!

#### Cách 3: Đặc sản C++20 — Khởi tạo Chỉ danh (*Designated Initializers*)
Anh ghi rõ `.tênThànhViên = giáTrị` ngay bên trong `{...}` — đọc lên tự giải thích 100% ý nghĩa từng con số, không thể nào nhầm lẫn giữa khối lượng và số lượng:
```cpp
const SporeItem rescueGel{
    .id = "mycelium_gel",
    .displayName = "Dich Nhay Hoi Phuc Re",
    .unitWeight = 6,
    .quantity = 5
};
```
> [!WARNING]
> **Hai luật nghiêm ngặt của C++20 với *Designated Initializers*:**
> 1. **Thứ tự các `.trường` phải giữ đúng thứ tự khai báo trong `struct`** (có thể bỏ qua trường ở giữa — trường bị bỏ qua sẽ tự nhận giá trị mặc định `{0}` — nhưng **tuyệt đối không được viết ngược thứ tự** kiểu `.quantity = 5` đứng trước `.unitWeight = 6`, chuẩn C++20 sẽ từ chối biên dịch!).
> 2. **Không trộn lẫn** kiểu có `.tên =` và kiểu không tên trong cùng một cặp `{...}`.

#### Truy cập Đọc và Ghi thành viên qua Toán tử Dấu Chấm `.` (*Member Access Operator*)
Dấu chấm `.` đóng vai trò như cánh cửa mở từ biến `struct` vào đúng ngăn thành viên bên trong:
- **Đọc giá trị:** `std::cout << coreShard.displayName << " x" << coreShard.quantity;`
- **Ghi / Cập nhật giá trị** *(chỉ khi biến `struct` không bị khóa `const`)*:
  ```cpp
  coreShard.quantity += 2; // Tăng số lượng của riêng biến coreShard từ 4 lên 6
  ```
- Nếu biến được khai báo là **`const SporeItem rescueGel{...};`**, từ khóa `const` sẽ **khóa cứng đồng loạt TẤT CẢ mọi thành viên bên trong nó** — mọi lệnh cố sửa `rescueGel.quantity = 9;` đều bị trình biên dịch chặn đứng ngay lập tức!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> Giả sử anh định nghĩa:
> ```cpp
> struct MyceliumNode {
>     std::string code{"NODE-00"};
>     int safeRadius{15};
>     int biomass{0};
> }
> ```
> Đoạn code trên có **1 lỗi cú pháp chắc chắn không biên dịch được**. Đó là lỗi gì? Sau khi sửa xong, nếu anh viết `const MyceliumNode outpost{.code = "NODE-A1", .biomass = 80};` (bỏ qua `.safeRadius`), thì `outpost.safeRadius` mang giá trị bao nhiêu và dòng trên có hợp lệ trong C++20 không?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> 1. **Lỗi cú pháp:** Thiếu dấu chấm phẩy **`;`** sau dấu ngoặc nhọn đóng cuối `struct MyceliumNode { ... };`!
> 2. **Sau khi thêm `;`:** Dòng `const MyceliumNode outpost{.code = "NODE-A1", .biomass = 80};` **hoàn toàn hợp lệ trong C++20** vì `.code` vẫn đứng trước `.biomass` đúng thứ tự khai báo! Trường `.safeRadius` bị bỏ qua sẽ tự động nhận giá trị mặc định an toàn là **`15`**.
> </details>

---

# CHẶNG 2 — PHẦN II. CƠ CHẾ SAO CHÉP TỪNG THÀNH VIÊN (*MEMBER-WISE COPY*), TRUYỀN VÀO HÀM & SO SÁNH `struct`

### 06. Chuyện gì xảy ra khi Gán hai biến `struct`? (*Member-wise Copy*)

Một trong những ưu điểm tuyệt vời nhất của `struct` trong C++ là nó cư xử **thống nhất và trực quan giống hệt như kiểu `int` hay `std::string`** khi sao chép!
Khi anh khởi tạo biến mới từ biến cũ `SporeItem backupSlot{activeSlot};` hoặc gán `backupSlot = activeSlot;`, C++ tự động thực hiện **Sao chép từng thành viên một (*Member-wise Copy*)**:
- `backupSlot.id` nhận một bản sao độc lập từ `activeSlot.id`
- `backupSlot.displayName` nhận một bản sao độc lập từ `activeSlot.displayName`
- `backupSlot.unitWeight` nhận bản sao giá trị số từ `activeSlot.unitWeight`
- `backupSlot.quantity` nhận bản sao giá trị số từ `activeSlot.quantity`

Hãy lần theo bảng truy vết bộ nhớ dưới đây để thấy rõ **tính độc lập tuyệt đối** giữa bản gốc và bản sao:

```cpp
SporeItem slotA{"theiti_core", "Loi Tinh The Theiti", 12, 3};
SporeItem slotB{slotA}; // Sao chép toàn bộ 4 thành viên sang vùng nhớ riêng của slotB!
slotB.quantity = 0;     // Duplio ở nhánh thử nghiệm đánh rơi hết slotB
```

| Bước thực thi | Trạng thái của `slotA` (Bản gốc) | Trạng thái của `slotB` (Bản sao độc lập) | Ghi chú cơ chế bộ nhớ |
| :--- | :--- | :--- | :--- |
| Sau dòng 1 | `{id="theiti_core", unitW=12, qty=3}` | *(chưa tồn tại)* | Cấp phát khối nhớ cho `slotA` trên *Stack*. |
| Sau dòng 2 | `{id="theiti_core", unitW=12, qty=3}` | `{id="theiti_core", unitW=12, qty=3}` | Cấp phát khối nhớ **mới hoàn toàn** cho `slotB`, chép lần lượt từng trường từ `slotA` sang. |
| Sau dòng 3 | `{id="theiti_core", unitW=12, **qty=3**}` *(An toàn!)* | `{id="theiti_core", unitW=12, **qty=0**}` | Chỉ ô `slotB.quantity` bị ghi đè thành `0`; `slotA.quantity` giữ nguyên `3`! |

---

### 07. `struct` đi qua Hàm Tự Do: Gom gọn Tham số & Trả về Nhiều Kết quả Cùng Lúc!

Kết hợp `struct` với kiến thức Hàm tự do ở **Bài 010 & 011**, code của anh lập tức bước lên một đẳng cấp sạch sẽ mới ở cả **chiều đi vào (tham số)** lẫn **chiều đi ra (`return`)**:

#### Chiều 1: Truyền `struct` làm tham số hàm (*Pass-by-Value*)
Thay vì viết hàm rời rạc dễ truyền nhầm thứ tự `int CalculateWeight(int unitW, int wrapW, int qty)`, anh truyền nguyên gói `SporeItem`:
```cpp
int CalculateSlotWeight(SporeItem item) {
    if (item.quantity <= 0) {
        return 0;
    }
    return item.unitWeight * item.quantity;
}
```
> **Nhắc lại kỷ luật Bài 011:** Vì chữ ký `SporeItem item` là truyền theo giá trị (*pass-by-value*), `item` bên trong hàm chỉ là **bản sao cục bộ**. Nếu ai đó viết hàm `void AddBroken(SporeItem item, int add) { item.quantity += add; }`, biến `struct` gốc bên ngoài `main()` sẽ **KHÔNG HỀ THAY ĐỔI**! Nếu muốn cập nhật một `SporeItem` đơn lẻ qua hàm ở phạm vi Bài 019 (chưa dùng tham chiếu `&` của Bài 021), hàm phải **trả về (`return`) đối tượng `SporeItem` mới** và bên ngoài hứng lấy kết quả!

#### Chiều 2: Dùng `struct` để một hàm `return` được NHIỀU giá trị liên quan cùng lúc!
Ở Bài 010, ta từng gặp giới hạn: câu lệnh `return` của C++ chỉ trả về được **1 giá trị duy nhất**. Thế nên ở Bài 013 (nhập số an toàn), muốn biết một lần đọc `std::cin` **vừa có thành công hay không (`bool ok`), vừa có chạm `EOF` hay không (`bool eofReached`), vừa lấy được con số đã nhập (`int value`)** là cực kỳ vất vả nếu chỉ trả về `int`!

Bây giờ đã có `struct`, anh giải bài toán đó đẹp như mơ chỉ bằng 5 dòng:
```cpp
struct IntInputResult {
    bool ok{false};
    bool eofReached{false};
    int value{0};
};

// Hàm đọc số trả về nguyên 1 gói kết quả đầy đủ ngữ nghĩa!
IntInputResult ReadCommandNumber();
```
Khi gọi `const IntInputResult res{ReadCommandNumber()};`, anh kiểm tra `if (res.eofReached)`, `if (!res.ok)`, rồi mới dùng `res.value` — rõ ràng, tự giải thích, không bao giờ phải dùng những "con số ma thuật" kiểu `return -999999` để báo lỗi nhập liệu nữa! *(Anh sẽ thấy mẫu thiết kế thực chiến này chạy mượt mà ngay trong Lab 19.2 ở Chặng 5!).*

---

### 08. Cạm bẫy So sánh Hai Biến `struct`: Vì sao `itemA == itemB` Báo Lỗi Biên Dịch?

Với `int` hay `std::string`, anh viết `if (a == b)` được ngay. Nhưng khi mới tạo `struct SporeItem`, nếu anh viết:
```cpp
SporeItem a{"theiti_shard", "Manh Vo Theiti", 10, 4};
SporeItem b{"theiti_shard", "Manh Vo Theiti", 10, 1};

// ❌ LỖI BIÊN DỊCH: error: no match for 'operator==' (operand types are 'SporeItem' and 'SporeItem')
// if (a == b) { ... }
```
**Vì sao C++ từ chối đoán mò phép `==` trên `struct`?**
Bởi vì "hai vật phẩm bằng nhau" mang **ngữ nghĩa thiết kế game hoàn toàn khác nhau** tùy tình huống:
- Khi kiểm tra xem túi đã có ngăn chứa loại vật phẩm này chưa để gộp số lượng (*stacking*), "cùng loại" chỉ có nghĩa là **trùng mã định danh `a.id == b.id`** (dù tên hiển thị hay số lượng đang khác nhau!).
- Khi kiểm thử tự động (*unit test*) xem hai bản ghi kho có khớp nhau từng chi tiết không, "giống hệt" lại đòi hỏi **cả 4 trường cùng bằng nhau**!

Vì thế, C++ buộc người thiết kế nói rõ ý định của mình:
1. **Cách chuẩn mực và rõ nghĩa nhất trong gameplay:** So sánh trực tiếp đúng trường mang định danh (`if (slot.id == targetId)`) hoặc viết một hàm tự do đặt tên đúng nghiệp vụ:
   ```cpp
   bool IsSameItemType(SporeItem left, SporeItem right) {
       return left.id == right.id;
   }
   ```
2. *(Mở rộng nhẹ để đọc hiểu code C++20 hiện đại)*: Nếu một `struct` thuần dữ liệu (như tọa độ `GridCoord { int x{0}; int y{0}; }`) thực sự muốn định nghĩa `==` là *"bằng nhau ở tất cả mọi thành viên"*, C++20 cho phép thêm 1 dòng `bool operator==(const GridCoord&) const = default;`. Tuy nhiên ở Bài 019 ta **chưa cần và không dùng** cú pháp toán tử thành viên này — việc chỉ thẳng `slot.id == targetId` vừa trong sáng vừa đúng phạm vi nền tảng!

---

### 09. Vì sao ở Bài 019 ta giữ `struct` Thuần Dữ Liệu + Hàm Tự Do?

Nếu anh từng xem code C++ trên mạng hoặc code do AI sinh vội, đôi khi anh sẽ thấy AI nhét cả các hàm hành vi, từ khóa `private:`, Constructor... vào bên trong `struct`.
Trong lộ trình POA96, từ **Bài 019 đến hết Thành tựu 3 (Bài 024)**, chúng ta chủ đích giữ một kỷ luật kiến trúc cực kỳ lành mạnh:
- **`struct` = Túi gom dữ liệu thuần khiết (*Plain Data Aggregate*)**: Mọi thành viên đều mở rõ ràng, có giá trị mặc định an toàn `{}`.
- **Hàm tự do (*Free Functions*) = Nơi chứa quy tắc xử lý & tính toán** nhận `struct` vào và trả kết quả ra.

Cách tách bạch **"Dữ liệu ra dữ liệu — Quy tắc xử lý ra hàm"** này giúp anh rèn đôi mắt nhìn thấu từng byte dữ liệu biến đổi ở đâu trước khi chúng ta bước sang Phần 04 (**Bài 025: `Class và dữ liệu cần được bảo vệ`**), nơi anh sẽ học chính xác *khi nào* cần khóa dữ liệu vào `private` và bọc qua phương thức!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Xem đoạn code sau và đoán kết quả in ra màn hình:
> ```cpp
> struct BioSample {
>     std::string tag{"S-01"};
>     int purity{5};
> };
>
> void BoostPurityWrong(BioSample sample) {
>     sample.purity += 10;
> }
>
> BioSample BoostPurityRight(BioSample sample) {
>     sample.purity += 10;
>     return sample;
> }
>
> // Trong main():
> BioSample s{"THEITI-A", 4};
> BoostPurityWrong(s);
> const int firstCheck{s.purity};
> s = BoostPurityRight(s);
> const int secondCheck{s.purity};
> std::cout << firstCheck << " -> " << secondCheck << "\n";
> ```
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> Kết quả in ra là: **`4 -> 14`**.
> - `BoostPurityWrong(s)` nhận `sample` theo bản sao (*pass-by-value*), cộng `+10` lên bản sao rồi hủy bản sao khi kết thúc hàm → `s.purity` gốc vẫn là **`4`**.
> - `BoostPurityRight(s)` trả về gói `BioSample` mới đã cộng lên `14`, và câu lệnh `s = BoostPurityRight(s);` chép từng thành viên của gói kết quả đó đè trở lại vào `s` → `s.purity` thành **`14`**!
> </details>

---

# CHẶNG 3 — PHẦN III. DANH SÁCH CHỨA `struct` (`std::vector<SporeItem>`) & CẦU NỐI TỚI BÀI 021

### 10. Giải phẫu Bộ nhớ 2 Tầng của `std::vector<SporeItem>`

Bây giờ hãy ghép mảnh ghép của **Bài 017 (`std::vector<T>`)** với mảnh ghép **`struct SporeItem`** của hôm nay!
Khi anh viết:
```cpp
std::vector<SporeItem> pouch{
    SporeItem{"theiti_shard", "Manh Vo Theiti", 10, 4},
    SporeItem{"mycelium_gel", "Dich Nhay Re", 6, 5}
};
```
Thay vì `T` là `int` như Bài 017, giờ đây kiểu phần tử `T` chính là **`SporeItem`**. Hãy nhìn cấu trúc bộ nhớ 2 tầng cực kỳ trật tự của nó:

```mermaid
flowchart TD
    Stack["STACK (trong hàm main): Khung điều khiển biến pouch (24 bytes: data ptr, size = 2, capacity >= 2)"]
    HeapArr["HEAP: Dải mảng liên tiếp chứa 2 khối đối tượng SporeItem liền kề nhau"]
    Elem0["pouch[0] (SporeItem thứ nhất): id='theiti_shard' | displayName='Manh Vo Theiti' | unitWeight=10 | quantity=4"]
    Elem1["pouch[1] (SporeItem thứ hai): id='mycelium_gel' | displayName='Dich Nhay Re' | unitWeight=6 | quantity=5"]

    Stack -->|"Con trỏ data trỏ xuống"| HeapArr
    HeapArr --> Elem0
    HeapArr --> Elem1
```

Không còn cảnh 4 chiếc `vector` rời rạc dễ lệch pha nữa:
- Khi anh gọi `pouch.push_back(SporeItem{"invader_fuse", "Cau Chi Invader", 15, 2});`, cả 4 trường của món đồ thứ 3 được đóng gói nguyên kiện và gắn vào cuối mảng *Heap* trong **một thao tác nguyên tử duy nhất**!
- Khi anh gọi `pouch.pop_back();`, cả 4 trường của món cuối cùng cùng rút lui đồng bộ. **Bất biến kích thước được bảo toàn tuyệt đối 100%!**

---

### 11. Giải mã Biểu thức Truy cập 2 Bước: `pouch[idx].quantity`

Khi mới nhìn thấy dòng code vừa có ngoặc vuông `[]` vừa có dấu chấm `.` nối liền nhau như:
```cpp
pouch[1].quantity += 3;
```
Anh đừng đọc lướt qua theo quán tính — hãy **tách nó thành đúng 2 bước đánh giá từ trái sang phải** theo thứ tự ưu tiên toán tử của C++:

1. **Bước 1 (`pouch[1]`):** Toán tử `[]` của `std::vector<SporeItem>` nhảy xuống vùng mảng trên *Heap*, tìm đến **đúng đối tượng `SporeItem` gốc nằm ở vị trí chỉ số `1`** (`mycelium_gel`). Kết quả của cụm `pouch[1]` chính là bản thân ngăn vật phẩm `SporeItem` thứ hai đó!
2. **Bước 2 (`.quantity`):** Từ đối tượng `SporeItem` gốc vừa chạm tới ở Bước 1, toán tử `.` mở tiếp vào **thành viên `quantity` nằm bên trong nó** (đang có giá trị `5`).
3. **Bước 3 (`+= 3`):** Cộng `3` trực tiếp vào ô nhớ `quantity` trên *Heap*, nâng số lượng thật của `mycelium_gel` trong túi từ `5` lên **`8`**!

> **Kiểm biên trước khi chạm `[]` (Kỷ luật sống còn từ Bài 017):**
> Trước khi viết `pouch[idx].quantity`, anh luôn phải chắc chắn `idx >= 0 && idx < static_cast<int>(pouch.size())`. Nếu `pouch` đang rỗng (`pouch.empty() == true`) mà gọi `pouch[0].id`, chương trình sẽ sập ngay tại Bước 1 trước cả khi kịp chạm tới dấu chấm `.id`!

#### Hai cách viết `push_back` thêm một `struct` vào cuối `std::vector`
Trong C++20, anh có thể thêm phần tử mới vào `pouch` theo 2 cách tương đương (chọn cách nào đọc sáng sủa nhất trong ngữ cảnh đó):
```cpp
// Cách A (Rõ tên kiểu, rất hợp với Designated Initializers khi có nhiều trường):
pouch.push_back(SporeItem{
    .id = "invader_lens",
    .displayName = "Thau Kinh Den Pha",
    .unitWeight = 18,
    .quantity = 1
});

// Cách B (Viết gọn bằng {}, trình biên dịch tự biết phần tử của pouch là SporeItem):
pouch.push_back({"spore_husk", "Vo Bao Tu Kho", 3, 7});
```

---

### 12. Bẫy Sửa Bản Sao Tái Xuất trên `std::vector<SporeItem>`!

Ở Bài 018, anh đã thấy lỗi sửa bản sao trên `std::vector<int>`. Sang Bài 019 với `std::vector<SporeItem>`, cái bẫy này càng dễ đánh lừa thị giác hơn vì nhìn có dấu chấm `.quantity` trông cứ ngỡ là đang chọc vào kho thật:

```cpp
// ❌ BẪY SỬA BẢN SAO: Kho gốc pouch KHÔNG HỀ ĐỔI dù có dấu chấm .quantity!
for (auto item : pouch) {
    if (item.id == "theiti_shard") {
        item.quantity += 5; // Sửa ô quantity trên BẢN SAO item nằm ở Stack!
    }
} // Hết vòng: biến bản sao item bị hủy sạch, pouch[0].quantity trên Heap vẫn nguyên xi là 4!
```

**Cách sửa đúng 100% ở phạm vi Bài 019 (Dùng vòng lặp chỉ số từ Bài 017):**
Khi mục tiêu của vòng lặp là **thay đổi giá trị thành viên của phần tử gốc trong danh sách**, hãy dùng chỉ số `idx` kết hợp `pouch[idx].field`:

```cpp
// ✅ CHUẨN BÀI 019 KHI CẦN SỬA DỮ LIỆU GỐC TRONG VECTOR:
const int slotCount{static_cast<int>(pouch.size())};
for (int idx{0}; idx < slotCount; ++idx) {
    if (pouch[idx].id == "theiti_shard") {
        pouch[idx].quantity += 5; // Chọc thẳng xuống ô nhớ trên Heap!
    }
}
```

---

### 13. Điểm Sáng Thực Chiến C++20: Chi Phí Sao Chép `struct` Chứa `std::string` & Cảnh Báo Thật Từ Trình Biên Dịch!

Đây là một chi tiết kỹ thuật cực kỳ đắt giá mà rất ít sách nhập môn nói thật với anh:

Ở Bài 018, khi duyệt chỉ đọc trên danh sách số nguyên `std::vector<int>`, chúng ta viết `for (const auto x : intList)` rất mượt mà và trình biên dịch không hề phàn nàn một lời nào — bởi sao chép một số `int` `4` byte ra *Stack* rẻ như không khí.

Thế nhưng với `struct SporeItem` (bên trong có chứa **hai thành viên `std::string` là `id` và `displayName`**), mỗi lần tạo bản sao `SporeItem` là máy phải sao chép cả hai chuỗi ký tự đó!
Nếu anh bật chế độ cảnh báo gắt gao nhất (`g++ -Wall -Werror` trên Linux hoặc *C++ Core Check `C26817`* trên Visual Studio) và viết:

```cpp
// Khi bật -Wall -Werror trên GCC (cờ -Wrange-loop-construct):
// for (const auto item : pouch) { ... }
```

Trình biên dịch GCC hiện đại sẽ lập tức giơ biển nhắc nhở cực kỳ thông minh:
> `warning: loop variable 'item' creates a copy from type 'const SporeItem' [-Wrange-loop-construct]`
> `note: use reference type to prevent copying`

**Vì sao trình biên dịch lại nhắc đúng vào chữ `const auto item` trên `SporeItem`?**
1. Trình biên dịch suy luận: *"Anh đã viết `const` trước `item`, chứng tỏ anh **chỉ muốn đọc** chứ hoàn toàn không có ý định sửa biến cục bộ `item`. Vậy mà vì chưa có dấu tham chiếu `&`, máy vẫn phải hì hục sao chép nguyên một `SporeItem` (kèm 2 chuỗi `std::string`) ở mỗi bước lặp!"*
2. Nếu là một `struct` nhỏ gọn chỉ chứa toàn số nguyên/logic cơ bản (ví dụ `GridCoord { int x{0}; int y{0}; }`), `for (const auto pos : coords)` **không hề bị cảnh báo** vì chép `8` byte số nguyên cực nhẹ. Cảnh báo này chỉ kích hoạt khi `struct` chứa thành viên nặng như `std::string` hoặc `std::vector`!
3. **Ứng xử chuẩn xác của chúng ta theo đúng lộ trình:**
   - Ngay tại **Bài 019** (khi chưa học tham chiếu `&` để không nhảy cóc kiến thức): khi duyệt đọc `std::vector<SporeItem>` bằng *range-based for*, ta viết gọn `for (auto item : pouch)` (hoặc duyệt chỉ số `pouch[idx].field`) để code biên dịch sạch `0` cảnh báo dưới `-Wall -Wextra -Wpedantic -Werror`, đồng thời tự nắm rõ trong đầu: *"Mỗi vòng lặp đang tạo 1 bản sao `SporeItem`"*.
   - Chỉ cách đây đúng 2 bài nữa — tại **Bài 021 (`Reference và const reference`)** — khi anh thêm đúng 1 ký tự `&` thành **`for (const auto& item : pouch)`**, anh sẽ vừa khóa cứng không cho sửa (`const`), vừa đọc trực tiếp bản gốc trên *Heap* với **chi phí sao chép bằng `0` byte**! Thấy rõ nỗi đau chi phí sao chép ở Bài 019 hôm nay sẽ giúp anh "ngộ" Bài 021 chỉ trong một cái búng tay!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Cho `std::vector<SporeItem> vault{ SporeItem{"theiti_core", "Loi Theiti", 12, 2} };`.
> Hãy chỉ ra kiểu dữ liệu của từng biểu thức sau đây:
> 1. `vault`
> 2. `vault.size()`
> 3. `vault[0]`
> 4. `vault[0].id`
> 5. `vault[0].id.size()`
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> 1. `vault` → `std::vector<SporeItem>` (cả danh sách các ngăn vật phẩm).
> 2. `vault.size()` → `std::size_t` (số ngăn vật phẩm trong `vault`, đang bằng `1`).
> 3. `vault[0]` → `SporeItem` (ngăn vật phẩm đầu tiên).
> 4. `vault[0].id` → `std::string` (chuỗi `"theiti_core"` bên trong ngăn đầu tiên).
> 5. `vault[0].id.size()` → `std::size_t` (độ dài ký tự của chuỗi `"theiti_core"`, bằng `11`)!
> *(Nhìn chuỗi dấu chấm từ trái sang phải, anh thấy mọi biểu thức phức tạp trong C++ đều chỉ là bóc từng lớp vỏ dữ liệu hết sức logic!)*
> </details>

---

# CHẶNG 4 — PHẦN IV. TƯ DUY MÔ HÌNH HÓA DỮ LIỆU GAME: MÔ TẢ VẬT PHẨM, SỐ LƯỢNG GIỮ & RANH GIỚI "CỦA 1 MÓN" vs "CỦA TOÀN KHO"

Đây là phần tư duy thiết kế cốt lõi giúp anh vượt lên trên việc "chỉ biết gõ cú pháp `struct`". Rất nhiều dự án game đầu tay bị sụp đổ khi làm hệ thống Kho đồ (*Inventory*) chỉ vì đặt nhầm trường dữ liệu vào sai chỗ ngay từ ngày đầu!

### 14. Phân biệt Tầng 1: "Thông số Bản chất Vật phẩm" vs "Trạng thái Số lượng Đang giữ"

Hãy nhìn lại 5 trường của `SporeItem` trong *Prototype of Devourer* (khi ta bổ sung thêm lớp màng nhầy chắn phát quang `shieldWrapPerUnit` để ánh đèn pha của `Invader` không dò ra tia sáng của tinh thể `Theiti`):

```cpp
struct SporeItem {
    // --- NHÓM A: THÔNG SỐ MÔ TẢ BẢN CHẤT CỦA 1 ĐƠN VỊ VẬT PHẨM (Intrinsic Spec) ---
    std::string id{""};
    std::string displayName{""};
    int unitWeight{0};         // Khối lượng lõi của MỘT viên (gam)
    int shieldWrapPerUnit{0};  // Màng nhầy chắn sáng bọc MỘT viên (gam)

    // --- NHÓM B: TRẠNG THÁI SỐ LƯỢNG ĐANG NẮM GIỮ TRONG NGĂN TÚI (Held Stack State) ---
    int quantity{0};           // Hiện đang có bao nhiêu viên trong ngăn này (>= 0)
};
```

Hãy khắc sâu bức tường ngăn cách giữa **Nhóm A** và **Nhóm B**:
- **Nhóm A (Mô tả bản chất 1 đơn vị):** Dù trong túi `Duplio` đang giữ `1` viên, `10` viên hay `0` viên `"theiti_shard"`, bản chất vật lý của **một mảnh vỡ `Theiti`** vẫn luôn nặng `unitWeight = 10` g kèm màng chắn `shieldWrapPerUnit = 2` g. Các trường Nhóm A **KHÔNG BAO GIỜ thay đổi** khi người chơi nhặt thêm hay nộp bớt vật phẩm!
- **Nhóm B (Số lượng đang giữ — `quantity`):** Là con số biến động liên tục trong chuyến đi (`+2` khi nhặt ngoài bóng tối, `-3` khi nộp về `MyceliumNode`).

> [!CAUTION]
> **Bẫy thiết kế kinh điển: Lưu nhầm "Tổng khối lượng đã nhân" vào `weight`!**
> Nhiều người mới chỉ tạo 1 trường `int weight;` mập mờ không rõ là *"nặng 1 viên"* hay *"nặng cả đống"*. Lúc khởi tạo 4 viên `Theiti` (mỗi viên `10g`), họ gán `item.weight = 40;`. Đến lúc nhặt thêm `2` viên, họ lấy `item.weight * newQuantity` (`40 * 6 = 240g` thay vì `60g` — **lỗi nhân kép!**), hoặc khi `quantity` rút về `0` thì `item.weight = 0`, mất sạch thông tin 1 viên nặng bao nhiêu cho lần nhặt sau!
> **Quy tắc bất biến:** Luôn đặt tên rõ ràng là **`unitWeight`** (khối lượng **1 đơn vị**), còn tổng khối lượng của cả ngăn (`(unitWeight + shieldWrapPerUnit) * quantity`) **luôn được tính động qua hàm `CalculateSlotWeight(item)`**!
> *(Ghi chú mở tầm nhìn dài hạn: Ở mức dữ liệu nền tảng từ Bài 019 đến Thành tựu 3 Bài 024, việc để chung Nhóm A và Nhóm B trong một `struct SporeItem` là cực kỳ gọn và vừa sức. Sau này lên Bài 075 trong Unreal Engine 5, anh sẽ tách hẳn Nhóm A ra Bảng tra cứu định nghĩa dùng chung DataTable/Definition và Nhóm B thành `ItemStack { id, quantity }` — nhờ hiểu rõ ranh giới này từ hôm nay, lúc đó anh nâng cấp kiến trúc nhẹ tựa lông hồng!)*

---

### 15. Phân biệt Tầng 2 (Trọng tâm Đề cương!): Trường nào thuộc về MỘT Vật phẩm (`SporeItem`) vs Thuộc về TOÀN KHO (`DuplioCargoPod`) vs Dữ liệu Dẫn xuất?

Khi nhờ AI *"Tạo struct quản lý kho đồ cho Duplio"*, một lỗi thiết kế rất hay xuất hiện trong code AI viết ẩu là **nhét nhầm thuộc tính của TOÀN KHO vào bên trong `struct` của TỪNG VẬT PHẨM**:

```cpp
// ❌ THIẾT KẾ SAI LẦM TRẦM TRỌNG: Nhét thuộc tính Toàn Kho & Giá trị Dẫn xuất vào từng món đồ!
struct BrokenItem {
    std::string id{""};
    int unitWeight{0};
    int quantity{0};
    int totalSlotWeight{0};     // ❌ Sai 1: Giá trị dẫn xuất lưu cứng -> sửa quantity quên sửa biến này là lệch!
    int maxPodCapacity{180};    // ❌ Sai 2: Sức chứa tối đa là của CÁI TÚI DUPLIO, sao mỗi món đồ lại ôm 1 bản?!
    std::string ownerDuplioTag; // ❌ Sai 3: Cả túi thuộc về 1 Duplio, lặp lại ở 20 món đồ vừa tốn RAM vừa dễ mâu thuẫn!
};
```

Để không bao giờ đặt nhầm trường dữ liệu, mỗi khi định thêm một biến mới, anh chỉ cần tự hỏi **Bài Kiểm Tra 3 Câu Hỏi**:
1. *"Nếu trong túi có 5 món đồ khác nhau, mỗi món đồ có mang một giá trị riêng biệt cho thông số này không?"* → Nếu **CÓ**, nó thuộc về **`struct SporeItem`** (cấp 1 vật phẩm).
2. *"Thông số này là một giới hạn chung hoặc danh tính chung áp lên toàn bộ cái túi (dù túi đang có 0 món hay 10 món nó vẫn tồn tại đúng 1 bản duy nhất)?"* → Nếu **CÓ**, nó thuộc về **`struct DuplioCargoPod`** (cấp toàn kho).
3. *"Thông số này có thể tính ra chính xác 100% bằng công thức từ các trường đã có hay không?"* → Nếu **CÓ**, nó là **Dữ liệu Dẫn xuất (*Derived Data*)**: **KHÔNG lưu thành biến thành viên**, mà viết thành **Hàm tính toán** (`CalculateSlotWeight`, `CalculatePodTotalWeight`) để dữ liệu không bao giờ bị lệch đồng bộ (*Out-of-Sync*)!

#### Bảng Phân Loại 10 Thuộc Tính Thực Tế trong *Prototype of Devourer*

| Thuộc tính cần quản lý | Đặt ở đâu là chuẩn thiết kế? | Lý do kỹ thuật cốt lõi |
| :--- | :--- | :--- |
| `id` (`"theiti_shard"`) | **`SporeItem`** (1 món) | Mỗi loại mẫu vật có mã định danh riêng biệt. |
| `displayName` | **`SporeItem`** (1 món) | Tên hiển thị riêng của từng loại mẫu vật. |
| `unitWeight` | **`SporeItem`** (1 món) | Mỗi chất liệu sinh học có khối lượng riêng 1 đơn vị khác nhau. |
| `shieldWrapPerUnit` | **`SporeItem`** (1 món) | Tinh thể phát quang mạnh cần màng chắn dày hơn sinh khối thường. |
| `quantity` | **`SporeItem`** (1 món) | Số lượng đang cầm của riêng loại mẫu vật ở ngăn đó. |
| `duplioTag` (`"DUP-09"`) | **`DuplioCargoPod`** (Toàn kho) | Định danh cá thể `Duplio` đang đeo toàn bộ khoang mang vác này. |
| `linkedNode` (`"NODE-BETA"`) | **`DuplioCargoPod`** (Toàn kho) | Hạch Rễ `MyceliumNode` mà cả khoang này đang kết nối nộp hàng về. |
| `maxWeightGrams` (`180`) | **`DuplioCargoPod`** (Toàn kho) | Trần tải trọng vật lý chung của cả khoang (dù khoang rỗng vẫn là `180g`). |
| Khối lượng 1 ngăn | **Hàm dẫn xuất** `CalculateSlotWeight(item)` | Tính bằng `(unitWeight + shieldWrapPerUnit) * quantity`; lưu biến riêng sẽ bị lệch khi `quantity` đổi! |
| Tổng tải trọng cả khoang & Chỗ trống còn lại | **Hàm dẫn xuất** `CalculatePodTotalWeight(pod)` | Tổng khối lượng mọi phần tử trong `pod.slots`; luôn khớp 100% thực tế ở mọi thời điểm! |

---

### 16. Ghép Cấu Trúc Lồng Nhau (*Container Struct*): `DuplioCargoPod` Ôm `std::vector<SporeItem>`

Từ bảng phân loại ở Mục 15, mô hình dữ liệu chuẩn xác nhất tự hiện ra thành hai `struct` phối hợp ăn ý với nhau:

```cpp
struct SporeItem {
    std::string id{""};
    std::string displayName{""};
    int unitWeight{0};
    int shieldWrapPerUnit{0};
    int quantity{0};
};

// Struct cấp Toàn Kho chứa danh sách các SporeItem bên trong!
struct DuplioCargoPod {
    std::string duplioTag{"DUP-09"};
    std::string linkedNode{"NODE-BETA"};
    int maxWeightGrams{180};
    std::vector<SporeItem> slots{}; // Danh sách các ngăn vật phẩm (mặc định rỗng an toàn)
};
```

*(Lưu ý thứ tự khai báo: `SporeItem` phải được định nghĩa **phía trên** `DuplioCargoPod`, vì `DuplioCargoPod` cần biết kiểu `SporeItem` là gì để tạo thành viên `std::vector<SporeItem> slots{}`;!)*

Khi đó, biểu thức đọc/ghi 3 tầng **`pod.slots[idx].quantity`** vẫn tuân thủ đúng quy tắc bóc vỏ từ trái sang phải cực kỳ mạch lạc:
1. `pod` → đối tượng `DuplioCargoPod` (toàn khoang mang vác).
2. `pod.slots` → thành viên `std::vector<SporeItem>` bên trong khoang đó.
3. `pod.slots[idx]` → đối tượng `SporeItem` gốc thứ `idx` nằm trên *Heap*.
4. `pod.slots[idx].quantity` → con số `int` lưu số lượng của đúng ngăn vật phẩm đó!

---

### 17. Quy tắc Mở rộng Mô hình ("Thêm 1 Trường & Sửa Công thức") Nhờ *Single Source of Truth*

Trong đề cương thực hành của Bài 019 có một bài toán rất thực tế:
> *"Ban đầu Item chỉ có `id`, `displayName`, `unitWeight`, `quantity`. Sau đó nhà thiết kế game yêu cầu thêm 1 trường mới (ví dụ lớp màng nhầy chắn phát quang `shieldWrapPerUnit`) và sửa lại phép tính tổng khối lượng."*

Nếu anh viết phép tính `item.unitWeight * item.quantity` rải rác ở 8 chỗ khác nhau trong `main()` (chỗ in bảng kho, chỗ kiểm tra quá tải khi cộng số lượng, chỗ kiểm tra quá tải khi thêm món mới, chỗ in báo cáo cuối ca...), thì khi thêm `shieldWrapPerUnit`, anh phải đi lùng sửa cả 8 chỗ — chỉ cần **sót 1 chỗ** là HUD hiển thị một đằng nhưng kiểm tra quá tải lại tính một nẻo!

Ngược lại, khi gom công thức về **một nguồn chân lý duy nhất (*Single Source of Truth*)** qua 2 hàm nhỏ:
```cpp
int CalculateEffectiveUnitWeight(SporeItem item) {
    return item.unitWeight + item.shieldWrapPerUnit;
}

int CalculateSlotWeight(SporeItem item) {
    if (item.quantity <= 0) {
        return 0;
    }
    return CalculateEffectiveUnitWeight(item) * item.quantity;
}
```
Khi luật vật lý của game thay đổi, anh chỉ cần cập nhật ở **đúng 3 điểm sạch gọn**:
1. Thêm thành viên kèm mặc định an toàn `int shieldWrapPerUnit{0};` vào `struct SporeItem`.
2. Sửa duy nhất hàm `CalculateEffectiveUnitWeight` (mọi hàm tính tổng kho, in HUD, kiểm tra tải trọng đều gọi qua đây nên **tự động đúng đồng loạt 100%**!).
3. Bổ sung nhập/hiển thị thông số mới ở giao diện nếu cần.

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> Trong *Prototype of Devourer*, mỗi Hạch Rễ `MyceliumNode` có thể chứa một danh sách các bẫy bào tử phòng thủ xung quanh nó. Nếu anh cần lưu hai thông tin:
> - `(1)` **`alertRadiusMeters`**: Bán kính báo động chung của toàn bộ Hạch Rễ `MyceliumNode`.
> - `(2)` **`acidDamage`**: Sát thương axit của riêng từng chiếc bẫy bào tử.
> Anh sẽ đặt `(1)` vào `struct` nào và `(2)` vào `struct` nào? Và *"Tổng sát thương tiềm tàng của tất cả bẫy quanh Node"* có nên tạo thành một biến `int totalTrapDamage` nằm trong `struct` không?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> - `(1)` `alertRadiusMeters` đặt trong **`struct MyceliumNode`** (thuộc tính cấp toàn trạm/Node, có 1 giá trị chung cho cả Hạch Rễ).
> - `(2)` `acidDamage` đặt trong **`struct SporeTrap`** (thuộc tính của từng chiếc bẫy con nằm trong `std::vector<SporeTrap> traps` của Node).
> - *"Tổng sát thương tiềm tàng"* là **dữ liệu dẫn xuất**: **KHÔNG lưu thành biến thành viên**, mà viết hàm `CalculateTotalTrapDamage(node)` duyệt cộng `trap.acidDamage` để không bao giờ bị lệch khi một chiếc bẫy nổ mất hoặc được trồng thêm!
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB — 2 CHƯƠNG TRÌNH C++20 HOÀN CHỈNH & MA TRẬN KIỂM THỬ

Cả 2 chương trình dưới đây đều tuân thủ 100% phạm vi kiến thức từ **Bài 001 → Bài 019** (thuần `struct` + hàm tự do + `std::vector`, chưa dùng `&`, con trỏ hay `class`), và đã được biên dịch kiểm chứng thực tế với bộ cờ nghiêm ngặt nhất `g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror` (`0` lỗi, `0` cảnh báo).

### 18. Lab 19.1: Giải phẫu `struct`, *Designated Initializers* C++20 & Kiểm chứng Bẫy Bản Sao (`lab19_1_struct_anatomy.cpp`)

Chương trình đầu tiên giúp anh quan sát trực tiếp 4 cơ chế nền tảng trên hai thực thể `SporeItem` và `MyceliumNodeRecord`: khởi tạo mặc định `{}` chống rác bộ nhớ, khởi tạo chỉ danh C++20, bẫy sửa bản sao trong `for (auto itemCopy : pouch)` và cách sửa phần tử gốc qua `pouch[idx].quantity`.

```cpp
#include <iostream>
#include <string>
#include <vector>

// 1. Định nghĩa struct mô tả 1 dòng vật phẩm sinh học trong túi Duplio
struct SporeItem {
    std::string id{""};
    std::string displayName{""};
    int unitWeight{0};         // Khối lượng lõi của 1 đơn vị (gam sinh học)
    int shieldWrapPerUnit{0};  // Lớp màng nhầy chắn phát quang trên mỗi đơn vị (gam)
    int quantity{0};           // Số lượng đang giữ trong ngăn này (>= 0)
};

// 2. Định nghĩa struct mô tả thông tin trinh sát của 1 Hạch Rễ MyceliumNode
struct MyceliumNodeRecord {
    std::string nodeCode{"UNASSIGNED"};
    int safeRadiusMeters{10};
    int storedBiomass{0};
    bool underSearchlight{false};
};

// Hàm tự do (Bài 010) nhận bản sao 1 SporeItem và tính khối lượng cả ngăn
int CalculateSlotWeight(SporeItem item) {
    if (item.quantity <= 0) {
        return 0;
    }
    const int effectiveUnitWeight{item.unitWeight + item.shieldWrapPerUnit};
    return effectiveUnitWeight * item.quantity;
}

// Hàm tự do đóng gói và trả về 1 đối tượng SporeItem mới đã kiểm chuẩn số âm
SporeItem MakeSafeSporeItem(
    std::string id,
    std::string displayName,
    int unitWeight,
    int shieldWrapPerUnit,
    int quantity) {
    if (unitWeight < 0) {
        unitWeight = 0;
    }
    if (shieldWrapPerUnit < 0) {
        shieldWrapPerUnit = 0;
    }
    if (quantity < 0) {
        quantity = 0;
    }
    const SporeItem cleanItem{
        id,
        displayName,
        unitWeight,
        shieldWrapPerUnit,
        quantity
    };
    return cleanItem;
}

int main() {
    std::cout << "=== LAB 19.1: GIAI PHAU STRUCT & BAY SUA BAN SAO ===\n\n";

    // Cách 1: Khởi tạo rỗng {} -> nhận toàn bộ giá trị mặc định an toàn, không rác bộ nhớ
    const MyceliumNodeRecord fallbackNode{};
    std::cout << "[Khoi tao mac dinh {}] Node=" << fallbackNode.nodeCode
              << " | Ban kinh=" << fallbackNode.safeRadiusMeters << "m"
              << " | Sinh khoi=" << fallbackNode.storedBiomass << "\n";

    // Cách 2: C++20 Designated Initializers (chỉ mặt đặt tên từng trường theo đúng thứ tự khai báo)
    const MyceliumNodeRecord outpostAlpha{
        .nodeCode = "NODE-ALPHA",
        .safeRadiusMeters = 28,
        .storedBiomass = 140,
        .underSearchlight = false
    };
    std::cout << "[Designated Init C++20] Node=" << outpostAlpha.nodeCode
              << " | Ban kinh=" << outpostAlpha.safeRadiusMeters << "m"
              << " | Sinh khoi=" << outpostAlpha.storedBiomass << "\n\n";

    // Khởi tạo danh sách std::vector<SporeItem> gồm 3 loại vật phẩm ban đầu
    std::vector<SporeItem> pouch{
        SporeItem{"theiti_core", "Loi Tinh The Theiti", 12, 3, 2},
        SporeItem{"dark_biomass", "Sinh Khoi Nam Dem", 5, 1, 6},
        MakeSafeSporeItem("invader_lens", "Thau Kinh Den Pha Invader", 18, 4, 1)
    };

    // --- THÍ NGHIỆM 1: BẪY SỬA BẢN SAO STRUCT TRONG RANGE-BASED FOR ---
    for (auto itemCopy : pouch) {
        // itemCopy chỉ là BẢN SAO cục bộ trên Stack (sao chép cả 5 thành viên)
        itemCopy.quantity += 10;
    }
    std::cout << "[Sau for (auto itemCopy : pouch) cộng +10 vào bản sao]\n";
    std::cout << "  -> So luong theiti_core TRONG KHO GOC van la: "
              << pouch[0].quantity << " (KHONG HE DOI!)\n\n";

    // --- THÍ NGHIỆM 2: SỬA PHẦN TỬ GỐC QUA CHỈ SỐ + TOÁN TỬ DẤU CHẤM ---
    const int itemCount{static_cast<int>(pouch.size())};
    for (int idx{0}; idx < itemCount; ++idx) {
        if (pouch[idx].id == "theiti_core") {
            pouch[idx].quantity += 1; // Ghi trực tiếp vào thành viên quantity trên Heap!
        }
    }
    std::cout << "[Sau pouch[idx].quantity += 1 qua chi so]\n";
    std::cout << "  -> So luong theiti_core TRONG KHO GOC da tang len: "
              << pouch[0].quantity << "\n\n";

    // --- THÍ NGHIỆM 3: DUYỆT ĐỌC ĐỂ TÍNH TỔNG TẢI TRỌNG ---
    int totalWeight{0};
    std::cout << "--- BANG KIEM KE TUI DUPLIO ---\n";
    for (auto item : pouch) {
        const int slotWeight{CalculateSlotWeight(item)};
        totalWeight += slotWeight;
        std::cout << "  * [" << item.id << "] " << item.displayName
                  << " | (" << item.unitWeight << "+" << item.shieldWrapPerUnit
                  << ")g x " << item.quantity
                  << " = " << slotWeight << "g\n";
    }
    std::cout << "=> Tong tai trong mang vac: " << totalWeight << "g\n";

    return 0;
}
```

#### Kết quả chạy thực tế đã kiểm chứng của Lab 19.1
```text
=== LAB 19.1: GIAI PHAU STRUCT & BAY SUA BAN SAO ===

[Khoi tao mac dinh {}] Node=UNASSIGNED | Ban kinh=10m | Sinh khoi=0
[Designated Init C++20] Node=NODE-ALPHA | Ban kinh=28m | Sinh khoi=140

[Sau for (auto itemCopy : pouch) cộng +10 vào bản sao]
  -> So luong theiti_core TRONG KHO GOC van la: 2 (KHONG HE DOI!)

[Sau pouch[idx].quantity += 1 qua chi so]
  -> So luong theiti_core TRONG KHO GOC da tang len: 3

--- BANG KIEM KE TUI DUPLIO ---
  * [theiti_core] Loi Tinh The Theiti | (12+3)g x 3 = 45g
  * [dark_biomass] Sinh Khoi Nam Dem | (5+1)g x 6 = 36g
  * [invader_lens] Thau Kinh Den Pha Invader | (18+4)g x 1 = 22g
=> Tong tai trong mang vac: 103g
```

---

### 19. Lab 19.2: Trạm Kiểm Toán Khoang Mang Vác `Duplio` tại Hạch Rễ `MyceliumNode` (`lab19_2_duplio_cargo_pod.cpp`)

Chương trình thứ hai là một bản mẫu tương tác hoàn chỉnh kết hợp trọn vẹn kỹ năng từ **Bài 012 (`std::getline`)**, **Bài 013 (nhập số chống sập `std::cin`)**, **Bài 014 (vòng `while` menu kết thúc an toàn)**, **Bài 017–018 (`std::vector` + duyệt)** và **Bài 019 (`SporeItem` + `DuplioCargoPod` + `IntInputResult`)** — đồng thời chính là móng nhà trực tiếp cho **Thành tựu 3 (Bài 024: Kho vật phẩm có quy tắc)**!

Hãy chú ý 3 điểm kỹ thuật rất tinh tế trong Lab 19.2:
1. **`IntInputResult ReadIntClean(...)`:** Dùng `struct` để hàm đọc số nguyên trả về cả 3 thông tin (`ok`, `eofReached`, `value`), và tự động gọi `std::cin.ignore(..., '\n')` dọn sạch ký tự xuống dòng thừa để lệnh `std::getline` đọc `ID` / `Tên vật phẩm` ngay sau đó **không bao giờ bị trôi dòng rỗng** (ôn lại đúng bẫy kinh điển Bài 012 & 013!).
2. **Bảo vệ bất biến tải trọng & không trùng ID:** Trước khi cộng số lượng hoặc `push_back` món mới, chương trình luôn tính thử `currentWeight + addedWeight > pod.maxWeightGrams`; nếu quá tải thì **từ chối sạch sẽ trước khi chạm vào dữ liệu gốc**, đảm bảo kho không bao giờ rơi vào trạng thái sửa dở dang!

```cpp
#include <iostream>
#include <limits>
#include <string>
#include <vector>

// Mô tả 1 ngăn vật phẩm sinh học: chỉ chứa các trường thuộc về RIÊNG 1 loại vật phẩm!
struct SporeItem {
    std::string id{""};
    std::string displayName{""};
    int unitWeight{0};         // Khối lượng tịnh 1 đơn vị (g)
    int shieldWrapPerUnit{0};  // Màng nhầy chắn phát quang 1 đơn vị (g)
    int quantity{0};           // Số lượng đơn vị đang giữ (>= 0)
};

// Mô tả toàn bộ Khoang Mang Vác của 1 cá thể Duplio: chứa các trường thuộc về TOÀN KHO!
struct DuplioCargoPod {
    std::string duplioTag{"DUP-09"};
    std::string linkedNode{"NODE-BETA"};
    int maxWeightGrams{180};
    std::vector<SporeItem> slots{};
};

int CalculateEffectiveUnitWeight(SporeItem item) {
    return item.unitWeight + item.shieldWrapPerUnit;
}

int CalculateSlotWeight(SporeItem item) {
    if (item.quantity <= 0) {
        return 0;
    }
    return CalculateEffectiveUnitWeight(item) * item.quantity;
}

int CalculatePodTotalWeight(DuplioCargoPod pod) {
    int total{0};
    for (auto item : pod.slots) {
        total += CalculateSlotWeight(item);
    }
    return total;
}

// Trả về chỉ số [0..N-1] nếu tìm thấy ID, hoặc -1 nếu chưa có trong túi
int FindSlotIndexById(DuplioCargoPod pod, std::string targetId) {
    const int count{static_cast<int>(pod.slots.size())};
    for (int idx{0}; idx < count; ++idx) {
        if (pod.slots[idx].id == targetId) {
            return idx;
        }
    }
    return -1;
}

void PrintCargoManifest(DuplioCargoPod pod) {
    const int currentWeight{CalculatePodTotalWeight(pod)};
    const int remainingWeight{pod.maxWeightGrams - currentWeight};

    std::cout << "\n============================================================\n";
    std::cout << " [KHOANG SINH KHOI] Ca the: " << pod.duplioTag
              << " | Ket noi: " << pod.linkedNode << "\n";
    std::cout << " Tai trong: " << currentWeight << " / " << pod.maxWeightGrams
              << " g (Con trong: " << remainingWeight << " g)"
              << " | So loai mau vat: " << pod.slots.size() << "\n";
    std::cout << "------------------------------------------------------------\n";

    if (pod.slots.empty()) {
        std::cout << "  (Khoang mang vac dang trong rong)\n";
    } else {
        const int count{static_cast<int>(pod.slots.size())};
        for (int idx{0}; idx < count; ++idx) {
            const SporeItem item{pod.slots[idx]};
            std::cout << "  #" << (idx + 1)
                      << " [" << item.id << "] " << item.displayName
                      << " | Don vi: (" << item.unitWeight << "+" << item.shieldWrapPerUnit
                      << ")g | SL: " << item.quantity
                      << " | Nang: " << CalculateSlotWeight(item) << "g\n";
        }
    }
    std::cout << "============================================================\n";
}

// Cấu trúc nhỏ gói kết quả đọc số nguyên (ứng dụng struct trả nhiều giá trị từ hàm mà chưa cần tham chiếu!)
struct IntInputResult {
    bool ok{false};
    bool eofReached{false};
    int value{0};
};

IntInputResult ReadIntClean(std::string prompt) {
    std::cout << prompt;
    int number{0};
    std::cin >> number;

    if (std::cin.eof()) {
        return IntInputResult{.ok = false, .eofReached = true, .value = 0};
    }
    if (std::cin.fail()) {
        std::cin.clear();
        std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
        return IntInputResult{.ok = false, .eofReached = false, .value = 0};
    }

    // Dọn phần ký tự thừa cùng dấu '\n' trên dòng để lệnh std::getline kế tiếp không bị trôi!
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
    return IntInputResult{.ok = true, .eofReached = false, .value = number};
}

int main() {
    DuplioCargoPod pod{
        .duplioTag = "DUP-09",
        .linkedNode = "NODE-BETA",
        .maxWeightGrams = 180,
        .slots = {
            SporeItem{"theiti_shard", "Manh Vo Theiti Tho", 10, 2, 4},
            SporeItem{"mycelium_gel", "Dich Nhay Hoi Phuc Re", 6, 1, 5},
            SporeItem{"invader_fuse", "Cau Chi Nang Luong Invader", 15, 5, 2}
        }
    };

    std::cout << "=== TRAM KIEM TOAN KHOANG MANG VAC DUPLIO (STANDARD C++20) ===\n";

    bool running{true};
    while (running) {
        PrintCargoManifest(pod);
        std::cout << "Lenh: [1] Cong them SL theo ID  [2] Them loai mau vat moi\n"
                  << "      [3] Nap/Rut bot SL ve Node [0] Ket thuc ca kiem ke\n";

        const IntInputResult menuInput{ReadIntClean("Chon lenh [0-3]: ")};
        if (menuInput.eofReached) {
            std::cout << "\n[EOF] Ngat luong tin hieu. Dong tram an toan.\n";
            break;
        }
        if (!menuInput.ok) {
            std::cout << "[Loi] Vui long nhap chu so menu [0-3]!\n";
            continue;
        }

        const int choice{menuInput.value};
        if (choice == 0) {
            std::cout << "[Hoan tat] Khoang " << pod.duplioTag
                      << " chot tai trong " << CalculatePodTotalWeight(pod)
                      << "/" << pod.maxWeightGrams << "g tai " << pod.linkedNode << ".\n";
            running = false;
        } else if (choice == 1) {
            std::cout << "Nhap ID vat pham can cong them: ";
            std::string targetId{""};
            if (!std::getline(std::cin, targetId)) {
                break;
            }

            const int slotIdx{FindSlotIndexById(pod, targetId)};
            if (slotIdx < 0) {
                std::cout << "[Tu choi] Khong tim thay ID '" << targetId << "' trong khoang!\n";
                continue;
            }

            const IntInputResult qtyInput{ReadIntClean("Nhap so luong cong them (> 0): ")};
            if (qtyInput.eofReached) {
                break;
            }
            if (!qtyInput.ok || qtyInput.value <= 0) {
                std::cout << "[Tu choi] So luong cong them phai la so nguyen duong (> 0)!\n";
                continue;
            }

            const int addedWeight{CalculateEffectiveUnitWeight(pod.slots[slotIdx]) * qtyInput.value};
            const int currentWeight{CalculatePodTotalWeight(pod)};
            if (currentWeight + addedWeight > pod.maxWeightGrams) {
                std::cout << "[Qua tai] Can them " << addedWeight << "g nhung khoang chi con trong "
                          << (pod.maxWeightGrams - currentWeight) << "g. Giao dich bi huy!\n";
                continue;
            }

            pod.slots[slotIdx].quantity += qtyInput.value;
            std::cout << "[Thanh cong] Da cong +" << qtyInput.value << " vao ["
                      << pod.slots[slotIdx].id << "]. SL moi: "
                      << pod.slots[slotIdx].quantity << ".\n";
        } else if (choice == 2) {
            std::cout << "Nhap ID loai mau vat moi (khong rong): ";
            std::string newId{""};
            if (!std::getline(std::cin, newId)) {
                break;
            }
            if (newId.empty()) {
                std::cout << "[Tu choi] ID vat pham khong duoc de rong!\n";
                continue;
            }
            if (FindSlotIndexById(pod, newId) >= 0) {
                std::cout << "[Tu choi] ID '" << newId
                          << "' da ton tai! Hay dung lenh [1] de cong them so luong.\n";
                continue;
            }

            std::cout << "Nhap ten hien thi mau vat: ";
            std::string newName{""};
            if (!std::getline(std::cin, newName)) {
                break;
            }
            if (newName.empty()) {
                newName = "Mau Vat Chua Dinh Danh";
            }

            const IntInputResult unitWInput{ReadIntClean("Khoi luong tinh 1 don vi (>= 1 g): ")};
            if (unitWInput.eofReached) {
                break;
            }
            if (!unitWInput.ok || unitWInput.value < 1) {
                std::cout << "[Tu choi] Khoi luong tinh phai >= 1g!\n";
                continue;
            }

            const IntInputResult wrapWInput{ReadIntClean("Khoi luong mang nhay chan sang 1 don vi (>= 0 g): ")};
            if (wrapWInput.eofReached) {
                break;
            }
            if (!wrapWInput.ok || wrapWInput.value < 0) {
                std::cout << "[Tu choi] Khoi luong mang nhay phai >= 0g!\n";
                continue;
            }

            const IntInputResult qtyInput{ReadIntClean("So luong ban dau (>= 0): ")};
            if (qtyInput.eofReached) {
                break;
            }
            if (!qtyInput.ok || qtyInput.value < 0) {
                std::cout << "[Tu choi] So luong ban dau phai >= 0!\n";
                continue;
            }

            const SporeItem candidate{
                .id = newId,
                .displayName = newName,
                .unitWeight = unitWInput.value,
                .shieldWrapPerUnit = wrapWInput.value,
                .quantity = qtyInput.value
            };

            const int candidateWeight{CalculateSlotWeight(candidate)};
            const int currentWeight{CalculatePodTotalWeight(pod)};
            if (currentWeight + candidateWeight > pod.maxWeightGrams) {
                std::cout << "[Qua tai] Mau vat moi nang " << candidateWeight
                          << "g, vuot qua suc chua con lai ("
                          << (pod.maxWeightGrams - currentWeight) << "g)!\n";
                continue;
            }

            pod.slots.push_back(candidate);
            std::cout << "[Thanh cong] Da dong goi mau vat moi [" << candidate.id << "] vao ngan #"
                      << pod.slots.size() << ".\n";
        } else if (choice == 3) {
            std::cout << "Nhap ID vat pham can rut/nop ve Node: ";
            std::string targetId{""};
            if (!std::getline(std::cin, targetId)) {
                break;
            }

            const int slotIdx{FindSlotIndexById(pod, targetId)};
            if (slotIdx < 0) {
                std::cout << "[Tu choi] Khong tim thay ID '" << targetId << "' trong khoang!\n";
                continue;
            }

            const IntInputResult removeInput{ReadIntClean("Nhap so luong can rut (> 0): ")};
            if (removeInput.eofReached) {
                break;
            }
            if (!removeInput.ok || removeInput.value <= 0) {
                std::cout << "[Tu choi] So luong rut phai > 0!\n";
                continue;
            }
            if (removeInput.value > pod.slots[slotIdx].quantity) {
                std::cout << "[Tu choi] Khong du so luong! Hien chi co "
                          << pod.slots[slotIdx].quantity << " don vi.\n";
                continue;
            }

            pod.slots[slotIdx].quantity -= removeInput.value;
            std::cout << "[Thanh cong] Da nop " << removeInput.value << " don vi ["
                      << pod.slots[slotIdx].id << "] ve " << pod.linkedNode
                      << ". Con lai trong tui: " << pod.slots[slotIdx].quantity << ".\n";
        } else {
            std::cout << "[Canh bao] Lenh " << choice << " nam ngoai pham vi [0-3]!\n";
        }
    }

    return 0;
}
```

---

### 20. Bảng Hợp Đồng Hàm (*Function Contracts*), Ma trận 10 Ca Kiểm Thử & Lưu ý Visual Studio

#### Bảng Hợp đồng Hàm của Lab 19.2
| Tên hàm | Đầu vào & Điều kiện tiên quyết (*Preconditions*) | Trạng thái thay đổi | Đầu ra & Hậu điều kiện (*Postconditions / Invariants*) |
| :--- | :--- | :--- | :--- |
| `CalculateEffectiveUnitWeight(item)` | Bản sao `SporeItem` có `unitWeight >= 0`, `shieldWrapPerUnit >= 0` | Không đổi trạng thái ngoài (*pure function*) | Trả về khối lượng thực của `1` đơn vị (`unitWeight + shieldWrapPerUnit`). |
| `CalculateSlotWeight(item)` | Bản sao `SporeItem` bất kỳ | Không đổi trạng thái ngoài | Nếu `quantity <= 0` trả về `0`; ngược lại trả về `effectiveUnitWeight * quantity`. |
| `CalculatePodTotalWeight(pod)` | Bản sao `DuplioCargoPod` (kể cả khi `pod.slots` rỗng) | Không đổi trạng thái ngoài | Trả về tổng khối lượng mọi ngăn (`0` nếu khoang rỗng; luôn `<= maxWeightGrams` nếu các giao dịch tuân thủ luật). |
| `FindSlotIndexById(pod, targetId)` | Bản sao `pod` và chuỗi `targetId` cần tra cứu | Không đổi trạng thái ngoài | Trả về chỉ số `idx` trong `[0 .. size-1]` của ngăn đầu tiên khớp `id == targetId`; trả về `-1` nếu không tồn tại. |
| `ReadIntClean(prompt)` | Chuỗi nhắc lệnh; luồng `std::cin` đang mở | Đọc 1 số nguyên từ `std::cin` và luôn dọn sạch phần còn lại của dòng tới `'\n'` (trừ khi `EOF`) | Trả về `IntInputResult`: đảm bảo `std::cin` không bao giờ kẹt ở trạng thái `fail` và không để sót `'\n'` làm trôi `std::getline` kế tiếp. |

#### Ma trận 10 Ca Kiểm Thử Biên Đã Xác Minh Thực Tế

| Mã ca | Kịch bản đầu vào thử nghiệm | Kết quả kỳ vọng & Bất biến được bảo vệ |
| :--- | :--- | :--- |
| **TC-01** | Khởi động ban đầu (3 mẫu vật: `4x(10+2) + 5x(6+1) + 2x(15+5)`) | Tổng tải trọng hiển thị chính xác `48 + 35 + 40 = 123 / 180 g` (Còn trống `57 g`). |
| **TC-02** | Nhập chữ `"abc"` hoặc số `9` ở menu chính | Không kẹt vòng lặp vô hạn; báo lỗi rõ ràng và hiển thị lại menu. |
| **TC-03** | Lệnh `[1]`, nhập ID lạ `"wrong_id"` | `FindSlotIndexById` trả `-1`; từ chối ngay trước khi hỏi số lượng, dữ liệu kho giữ nguyên. |
| **TC-04** | Lệnh `[1]`, ID `"theiti_shard"`, nhập số lượng `0` hoặc `-2` | Từ chối giao dịch; không cho lợi dụng số âm để "hack giảm cân nặng" trái phép! |
| **TC-05** | Lệnh `[1]`, ID `"theiti_shard"`, nhập `+10` viên (nặng `120g > 57g` trống) | Chặn quá tải (`123 + 120 > 180`); số lượng `"theiti_shard"` giữ nguyên `4`. |
| **TC-06** | Lệnh `[1]`, ID `"theiti_shard"`, nhập `+2` viên (nặng `24g <= 57g` trống) | Thành công! Số lượng tăng lên `6`, tổng tải trọng cập nhật đúng `147 / 180 g`. |
| **TC-07** | Lệnh `[2]`, bỏ trống ID (nhấn Enter ngay) | Chặn ID rỗng `newId.empty()`; không tạo ra vật phẩm "vô danh không thể tra cứu". |
| **TC-08** | Lệnh `[2]`, nhập trùng ID `"theiti_shard"` đã có | Chặn trùng ID! Nhắc người chơi dùng lệnh `[1]`, bảo vệ bất biến *"mỗi ID chỉ nằm ở tối đa 1 ngăn trong khoang"*. |
| **TC-09** | Lệnh `[2]`, thêm `"spora_crust"` (`(8+2)g x 3 = 30g <= 33g` trống) | `push_back` thành công vào ngăn `#4`; tải trọng nhảy lên `177 / 180 g` (trống `3g`). |
| **TC-10** | Lệnh `[3]`, rút `5` viên `"invader_fuse"` (chỉ có `2`), sau đó rút đúng `2` viên rồi bấm `[0]` | Lần rút `5` bị từ chối; lần rút `2` đưa SL về `0` (nặng `0g`), tải trọng giảm còn `137 / 180 g`, kết thúc sạch! |

> [!IMPORTANT]
> **Lưu ý thiết lập C++20 trên Visual Studio 2022 (Windows):**
> Cú pháp *Designated Initializers* (`{.id = ..., .displayName = ...}`) là chuẩn chính thức của **C++20**. Mặc định một số project Console mới tạo trên Visual Studio vẫn để chuẩn cũ *ISO C++14*! Nếu thấy Visual Studio gạch đỏ dấu chấm `.id =` với thông báo `E2893 / C7555: use of designated initializers requires at least '/std:c++20'`, anh chỉ cần bấm chuột phải vào tên Project → **Properties** → **Configuration Properties** → **General** → **C++ Language Standard** → chọn **`ISO C++20 Standard (/std:c++20)`** → **Apply** là chạy mượt ngay lập tức!

---

### 21. Workflow Phối hợp cùng AI ở Bài 019: Khóa Chặt Mô Hình Trước Khi Xin Code

Khi làm việc cùng AI để dựng hệ thống dữ liệu cho *Prototype of Devourer*, nếu anh chỉ gõ ngắn ngủn: *"Viết cho tôi struct Item và kho đồ trong C++"*, AI rất dễ:
1. Vượt rào lôi cả `class`, `private`, `std::unordered_map`, con trỏ thông minh hoặc Iterator nâng cao vào làm loãng mục tiêu học tập;
2. Hoặc trộn lẫn thuộc tính Toàn Kho vào trong từng Item!

Hãy dùng **Mẫu Prompt Khóa Phạm Vi & Mô Hình Dữ Liệu** dưới đây:
> *"Mình đang học tới Bài 019 (Struct gom dữ liệu liên quan) theo chuẩn C++20 thuần túy. Hãy giúp mình dựng khung dữ liệu túi vật phẩm của `Duplio` trong game Prototype of Devourer với các ràng buộc cứng sau:*
> *1. Chỉ dùng `struct` thuần dữ liệu (có giá trị mặc định `{}` cho mọi thành viên), hàm tự do và `std::vector`, TUYỆT ĐỐI chưa dùng `class`/`private`/method, chưa dùng tham chiếu `&` hay con trỏ `*`, chưa dùng `enum class`.*
> *2. Tách rõ 2 struct: `SporeItem` (chỉ chứa thuộc tính của 1 loại mẫu vật) và `DuplioCargoPod` (chứa thông tin toàn khoang + danh sách `slots`). Không lưu tổng khối lượng thành biến thành viên mà tính qua hàm.*
> *3. Hãy liệt kê bảng các trường của từng struct để mình duyệt trước khi viết hàm xử lý."*

Và khi AI trả code về, anh dùng **4 câu hỏi thẩm định trong 20 giây**:
1. Cuối mỗi `struct { ... };` đã có dấu `;` và mọi trường số/bool đã có giá trị mặc định `{0}` / `{false}` chưa?
2. Có trường nào của **Toàn Kho** hay **Giá trị dẫn xuất** bị nhét nhầm vào `struct` của 1 phần tử con không?
3. Có vòng lặp `for (auto x : vec)` nào cố tình sửa `x.field = ...` mà quên rằng `x` chỉ là bản sao không?
4. Thứ tự các `.trường = ...` trong *Designated Initializers* có khớp 100% thứ tự khai báo trong `struct` không?

---

# CHẶNG 6 — PHẦN VI. HỆ THỐNG 8 BÀI TẬP THỰC HÀNH TỰ LUYỆN (CÓ ĐÁP ÁN ĐỐI CHIẾU)

*(Chế độ tự học offline: Anh hãy tự phân tích hoặc mở Visual Studio gõ thử các ý chính ra nháp trước, sau đó bấm mở khung `<details>` ở cuối phần để đối chiếu đáp án chi tiết với em nhé!)*

### Bài A. Thiết kế Mô hình Dữ liệu — Đặt Đúng Chỗ, Không Lưu Thừa!
Anh đang thiết kế hệ thống quản lý **Trạm Hạch Rễ `MyceliumNode`** và danh sách các **Cảm biến Bào tử (`SporeSensor`)** cắm xung quanh trạm để canh chừng đèn pha của `Invader`.
Hãy phân loại **8 thông tin** dưới đây vào đúng 1 trong 3 nhóm: **(1) Thành viên của `struct SporeSensor`**, **(2) Thành viên của `struct MyceliumOutpost`**, hoặc **(3) Dữ liệu dẫn xuất — tính bằng hàm, cấm lưu thành biến**:
1. `sensorId` (mã riêng từng mắt cảm biến, vd `"SEN-01"`)
2. `outpostCode` (mã định danh của toàn trạm Hạch Rễ, vd `"NODE-GAMMA"`)
3. `detectRangeMeters` (tầm dò ánh sáng của riêng mắt cảm biến đó)
4. `energyCostPerTick` (điện sinh học tiêu thụ mỗi nhịp của riêng mắt cảm biến đó)
5. `isBroken` (trạng thái mắt cảm biến đó đang hỏng hay còn sống)
6. `maxOutpostEnergyPerTick` (tổng công suất điện sinh học tối đa mà toàn trạm Hạch Rễ cấp nổi mỗi nhịp)
7. `totalActiveEnergyDrain` (tổng điện sinh học đang tiêu thụ của tất cả các cảm biến **chưa bị hỏng** trong trạm)
8. `activeSensorCount` (số lượng cảm biến đang còn hoạt động tốt trong trạm)

---

### Bài B. Truy Vết Bộ Nhớ & Giá Trị Qua Bản Sao vs Chỉ Số
Không chạy máy, hãy lập bảng truy vết và cho biết dòng `std::cout` cuối cùng in ra những con số nào:
```cpp
#include <iostream>
#include <string>
#include <vector>

struct TheitiCluster {
    std::string sector{"S1"};
    int shardCount{0};
    int purityLevel{1};
};

void TryMutateCopy(TheitiCluster c) {
    c.shardCount += 100;
}

int main() {
    std::vector<TheitiCluster> mapClusters{
        TheitiCluster{"DARK-VALLEY", 3, 2},
        TheitiCluster{"RUINED-LAB", 5, 4}
    };

    TheitiCluster localSnap{mapClusters[0]};
    localSnap.shardCount = 99;

    TryMutateCopy(mapClusters[1]);

    for (auto cl : mapClusters) {
        cl.purityLevel *= 10;
    }

    mapClusters[0].shardCount += 2;
    mapClusters[1].purityLevel += 1;

    int score{0};
    for (auto cl : mapClusters) {
        score += (cl.shardCount * cl.purityLevel);
    }

    std::cout << "c0_shards=" << mapClusters[0].shardCount
              << " | localSnap=" << localSnap.shardCount
              << " | score=" << score << "\n";
    return 0;
}
```

---

### Bài C. Tinh Mắt Bắt 4 Lỗi Biên Dịch Chuẩn C++20
Đoạn code ngắn dưới đây chứa **4 lỗi chắc chắn làm trình biên dịch C++20 báo đỏ**. Hãy chỉ rõ từng dòng bị lỗi, giải thích nguyên nhân và sửa lại cho chuẩn:
```cpp
#include <iostream>
#include <string>

struct DuplioStats {
    std::string codeName{"DUP-01"};
    int currentHp{45};
    int maxHp{45};
    int speed{6};
} // <-- Kiểm tra kỹ quanh đây!

int main() {
    // Khởi tạo cá thể số 1
    const DuplioStats scout{
        .codeName = "DUP-SCOUT",
        .speed = 9,
        .currentHp = 35
    };

    // Khởi tạo cá thể số 2
    DuplioStats guard{"DUP-GUARD", 60, 60, 4};

    // Thử trừ máu cá thể scout
    scout.currentHp -= 10;

    // Kiểm tra xem hai cá thể có trùng nhau không
    if (scout == guard) {
        std::cout << "Trung nhau!\n";
    }
    return 0;
}
```

---

### Bài D. Thiết kế `struct InvaderPatrol` & Bộ Lọc Nguy Hiểm Ngoài Vùng Rễ
1. Hãy định nghĩa một `struct InvaderPatrol` có đầy đủ giá trị mặc định an toàn gồm 4 trường:
   - `unitId` (`std::string`, mặc định `""`)
   - `searchlightRangeMeters` (`int`, mặc định `0` — tầm chiếu xa của đèn pha)
   - `firepowerDamage` (`int`, mặc định `0` — sát thương mỗi loạt bắn)
   - `isAlerted` (`bool`, mặc định `false` — đang báo động hay tuần tra thường)
2. Viết hàm tự do `int CountLethalPatrols(std::vector<InvaderPatrol> patrols, int duplioHp, int nodeSafeRadius)` trả về số lượng đơn vị `Invader` thỏa mãn **đồng thời cả 2 điều kiện nguy hiểm**:
   - Có đèn pha quét vươn xa hơn bán kính an toàn của Hạch Rễ (`searchlightRangeMeters > nodeSafeRadius`), **VÀ**
   - Đủ sức bắn gục `Duplio` chỉ trong một loạt đạn (`firepowerDamage >= duplioHp`).
   *(Đảm bảo hàm chạy an toàn trả về `0` khi danh sách `patrols` rỗng!).*

---

### Bài E. AI Code Review — Bắt 4 Lỗi Thiết Kế & Logic Trong Kho Đồ Do AI Viết Ấu
Một lập trình viên nhờ AI viết nhanh hệ thống cộng vật phẩm vào kho, và AI sinh ra đoạn code dưới đây (vẫn biên dịch trơn tru không báo lỗi cú pháp!). Anh hãy đóng vai **Tech Lead**, chỉ ra **4 lỗi thiết kế & logic nghiêm trọng** và viết lại bản sạch:

```cpp
struct BadItem {
    std::string id;
    int weight;           // AI không ghi rõ là nặng 1 viên hay cả cụm!
    int quantity;
    int maxBagWeight{100}; // Lỗi 1 nằm ngay đây!
};

void AddItemToBagBroken(std::vector<BadItem> bag, std::string id, int unitW, int addQty) { // Lỗi 2 ở chữ ký!
    bool found{false};
    for (auto item : bag) { // Lỗi 3 ở vòng lặp này!
        if (item.id == id) {
            item.quantity += addQty;
            item.weight = item.weight * item.quantity; // Lỗi 4: Thảm họa toán học!
            found = true;
        }
    }
    if (!found) {
        bag.push_back(BadItem{id, unitW, addQty, 100});
    }
}
```

---

### Bài F. Thực Hành Mở Rộng Đúng Chuẩn Đề Cương Trên Visual Studio (`containerShellWeight`)
Mở `lab19_2_duplio_cargo_pod.cpp` trên Visual Studio 2022 và thực hiện bài nâng cấp luật vật lý sau:
- Ngoài `unitWeight` (khối lượng lõi 1 viên) và `shieldWrapPerUnit` (màng nhầy bọc từng viên), một số mẫu vật nguy hiểm phải đựng trong **một chiếc Hộp Nang Vỏ Cứng dùng chung cho cả ngăn** (`int containerShellWeight{0};`).
- **Luật tính khối lượng mới của 1 ngăn (`CalculateSlotWeight`):**
  - Nếu ngăn đang trống (`item.quantity <= 0`): cá thể `Duplio` vứt bỏ vỏ nang rỗng nên khối lượng cả ngăn bằng **`0` g**.
  - Nếu ngăn có hàng (`item.quantity > 0`): khối lượng cả ngăn bằng **`(unitWeight + shieldWrapPerUnit) * quantity + containerShellWeight`** *(chú ý: `containerShellWeight` chỉ cộng **1 lần duy nhất** cho cả ngăn đó, KHÔNG nhân với `quantity`!)*.
- **Yêu cầu tự kiểm tra cực sâu:** Khi ngăn `"theiti_shard"` đang có `quantity == 0` (nặng `0g`) và người chơi dùng lệnh `[1]` cộng thêm `+2` viên vào ngăn đó, phép tính `addedWeight` để kiểm tra quá tải trong lệnh `[1]` phải tính thế nào để **không bỏ sót khối lượng chiếc vỏ nang `containerShellWeight` vừa xuất hiện khi ngăn chuyển từ `0` lên `2` viên**? *(Gợi ý vàng: Tính chênh lệch `newSlotWeight - oldSlotWeight` dùng chính hàm `CalculateSlotWeight`!)*

---

### Bài G. Luân Chuyển Kinh Tế Sinh Khối Giữa `DuplioCargoPod` và `MyceliumNodeRecord`
Dùng lại hai `struct` `DuplioCargoPod` (Lab 19.2) và `MyceliumNodeRecord` (Lab 19.1). Vì ở Bài 019 ta chưa dùng tham chiếu `&` để một hàm sửa hai biến bên ngoài cùng lúc, hãy thiết kế một `struct DepositReceipt` gói kết quả sau giao dịch nộp hàng:
```cpp
struct DepositReceipt {
    bool transferred{false};
    int unitsMoved{0};
    int biomassGained{0};
    DuplioCargoPod updatedPod{};
    MyceliumNodeRecord updatedNode{};
};
```
Hãy viết hàm `DepositReceipt DepositAllItemToNode(DuplioCargoPod pod, MyceliumNodeRecord node, std::string targetId, int biomassPerUnit)`:
- Tìm `targetId` trong `pod.slots`. Nếu không thấy, hoặc `pod.slots[idx].quantity <= 0`, hoặc `biomassPerUnit <= 0`: trả về `DepositReceipt` với `transferred = false` cùng `pod` và `node` nguyên vẹn.
- Nếu hợp lệ: rút toàn bộ số lượng của ngăn đó về `0`, cộng `unitsMoved * biomassPerUnit` vào `node.storedBiomass`, và trả về biên lai `DepositReceipt` hoàn chỉnh!

---

### Bài H. Câu Hỏi Tư Duy Sâu — Mở Cánh Cửa Bước Sang Bài 020 (`Enum và chuyển trạng thái`)
Sau khi hoàn thành Bài 019, anh quyết định tạo một `struct ExpeditionSession` để gom toàn bộ dữ liệu một chuyến đi đêm của `Duplio`. Trong đó anh cần biểu diễn **Trạng thái hiện tại của chuyến đi** (chỉ được phép nằm ở **đúng 1 trong 3 trạng thái loại trừ lẫn nhau**: *Đang chuẩn bị tại Hạch Rễ* → *Đang thám hiểm ngoài bóng tối* → *Đã kết thúc chuyến đi*).

Nếu chưa học Bài 020, người mới thường dùng 1 trong 3 cách thô sơ sau bên trong `struct ExpeditionSession`:
- **Cách 1:** Dùng 3 biến `bool`: `bool isPreparing{true}; bool isExploring{false}; bool isFinished{false};`
- **Cách 2:** Dùng 1 biến `int state{0};` (tự nhớ trong đầu `0` là chuẩn bị, `1` là đi, `2` là xong)
- **Cách 3:** Dùng 1 biến `std::string state{"Exploring"};`

Hãy phân tích xem mỗi cách trên có **lỗ hổng nguy hiểm nào** có thể đẻ ra bug nghiêm trọng khi code dài lên (ví dụ gõ sai chính tả `"Explorng"`, hoặc gán `isExploring = true` mà quên tắt `isPreparing = false` khiến `Duplio` vừa đang ở nhà vừa đang bị quái cắn!). Từ đó anh mong đợi C++ cung cấp một kiểu dữ liệu như thế nào ở **Bài 020**?

---

<details>
<summary>🔑 Mở Gợi ý & Đáp án đối chiếu toàn bộ Bài A → Bài H (Chỉ mở sau khi anh đã tự suy luận!)</summary>

#### Đáp án Bài A (Phân loại Mô hình Dữ liệu)
- **Thuộc `struct SporeSensor` (của riêng từng cảm biến):** `(1) sensorId`, `(3) detectRangeMeters`, `(4) energyCostPerTick`, `(5) isBroken`.
- **Thuộc `struct MyceliumOutpost` (của chung toàn trạm Hạch Rễ):** `(2) outpostCode`, `(6) maxOutpostEnergyPerTick` *(cùng với danh sách `std::vector<SporeSensor> sensors{}`)*.
- **Dữ liệu dẫn xuất — viết thành Hàm tính toán, KHÔNG lưu biến thành viên:** `(7) totalActiveEnergyDrain` (duyệt `sensors`, nếu `!s.isBroken` thì cộng `s.energyCostPerTick`) và `(8) activeSensorCount` (đếm các cảm biến có `!s.isBroken`). Nhờ vậy khi một cảm biến bị `Invader` bắn hỏng (`sensors[idx].isBroken = true`), tổng điện tiêu thụ và số cảm biến sống tự động giảm khớp 100% mà không sợ quên trừ biến phụ!

#### Đáp án Bài B (Truy vết Bộ nhớ)
- Dòng chữ in ra cuối cùng: **`c0_shards=5 | localSnap=99 | score=35`**.
- **Giải thích từng bước:**
  1. `localSnap` là bản sao độc lập của `mapClusters[0]` → gán `localSnap.shardCount = 99` không đụng tới `mapClusters[0].shardCount` (vẫn là `3`).
  2. `TryMutateCopy(mapClusters[1])` nhận tham số theo giá trị (bản sao) → `mapClusters[1].shardCount` vẫn giữ nguyên `5`.
  3. Vòng `for (auto cl : mapClusters) { cl.purityLevel *= 10; }` nhân `10` trên biến bản sao `cl` → `purityLevel` gốc của 2 cụm vẫn là `2` và `4`!
  4. Hai dòng truy cập qua chỉ số sửa trực tiếp dữ liệu gốc trên *Heap*:
     - `mapClusters[0].shardCount` tăng `3 + 2 = 5` (với `purityLevel = 2` → tích = `5 * 2 = 10`).
     - `mapClusters[1].purityLevel` tăng `4 + 1 = 5` (với `shardCount = 5` → tích = `5 * 5 = 25`).
  5. Tổng `score = 10 + 25 = 35`.

#### Đáp án Bài C (4 Lỗi Biên Dịch C++20)
1. **Thiếu dấu chấm phẩy `;` kết thúc `struct DuplioStats`:** Dòng ngoặc đóng `}` phải sửa thành **`};`**.
2. **Viết ngược thứ tự trường trong *Designated Initializers* C++20:** Trong `DuplioStats`, `currentHp` khai báo **trước** `speed`, nhưng biến `scout` lại viết `.speed = 9` trước `.currentHp = 35`! Sửa lại đúng thứ tự: `{.codeName = "DUP-SCOUT", .currentHp = 35, .speed = 9}` (`maxHp` bỏ qua sẽ tự nhận mặc định `45`).
3. **Sửa thành viên của đối tượng `const`:** `scout` được khai báo là `const DuplioStats`, nên mọi thành viên của nó đều bị khóa cứng → `scout.currentHp -= 10;` lỗi biên dịch! (Muốn trừ máu phải bỏ `const` lúc khai báo `scout`).
4. **Dùng toán tử `==` trực tiếp trên `struct` chưa định nghĩa phép so sánh:** `if (scout == guard)` lỗi biên dịch! Sửa rõ nghĩa theo nghiệp vụ, ví dụ `if (scout.codeName == guard.codeName)`.

#### Đáp án Bài D (`InvaderPatrol` & `CountLethalPatrols`)
```cpp
struct InvaderPatrol {
    std::string unitId{""};
    int searchlightRangeMeters{0};
    int firepowerDamage{0};
    bool isAlerted{false};
};

int CountLethalPatrols(std::vector<InvaderPatrol> patrols, int duplioHp, int nodeSafeRadius) {
    int lethalCount{0};
    for (auto unit : patrols) {
        const bool outrangesSafeZone{unit.searchlightRangeMeters > nodeSafeRadius};
        const bool canOneShotDuplio{unit.firepowerDamage >= duplioHp};
        if (outrangesSafeZone && canOneShotDuplio) {
            ++lethalCount;
        }
    }
    return lethalCount;
}
```

#### Đáp án Bài E (AI Code Review — 4 Lỗi Nghiêm Trọng)
1. **Lỗi 1 (Sai mô hình dữ liệu):** Nhét `maxBagWeight{100}` (thuộc tính của toàn túi) vào bên trong từng `BadItem`, và không gắn giá trị mặc định `{0}` cho `weight`, `quantity`.
2. **Lỗi 2 (Sửa bản sao của cả danh sách):** Tham số `std::vector<BadItem> bag` truyền theo *pass-by-value* mà hàm trả về `void`, nên mọi thao tác (kể cả `bag.push_back(...)` ở cuối hàm!) đều chỉ tác động lên bản sao cục bộ `bag` rồi biến mất sạch khi thoát hàm!
3. **Lỗi 3 (Sửa bản sao của phần tử):** Vòng lặp `for (auto item : bag)` tạo bản sao `item`, nên việc cộng `item.quantity += addQty` không hề làm đổi phần tử trong `bag`!
4. **Lỗi 4 (Thảm họa nhân dồn khối lượng):** Gán đè `item.weight = item.weight * item.quantity` biến trường `weight` thành tổng cân nặng rồi lần cộng sau lại lấy tổng cũ nhân tiếp với tổng số lượng mới → khối lượng phình theo cấp số nhân phi vật lý!
- **Bản sửa chuẩn phạm vi Bài 019 (trả về `DuplioCargoPod` mới hoặc sửa qua chỉ số + tách hàm `CalculateSlotWeight`):**
  ```cpp
  struct CleanItem {
      std::string id{""};
      int unitWeight{0};
      int quantity{0};
  };

  std::vector<CleanItem> AddItemClean(
      std::vector<CleanItem> bag,
      std::string id,
      int unitW,
      int addQty) {
      if (id.empty() || unitW <= 0 || addQty <= 0) {
          return bag;
      }
      const int count{static_cast<int>(bag.size())};
      for (int idx{0}; idx < count; ++idx) {
          if (bag[idx].id == id) {
              bag[idx].quantity += addQty; // Chỉ tăng quantity, giữ nguyên unitWeight!
              return bag;
          }
      }
      bag.push_back(CleanItem{.id = id, .unitWeight = unitW, .quantity = addQty});
      return bag;
  }
  ```

#### Đáp án Bài F (Mở rộng `containerShellWeight` không sót ca biên `0 -> N`)
1. Thêm `int containerShellWeight{0};` vào cuối `struct SporeItem` (hoặc trước `quantity` nhưng nhớ cập nhật thứ tự khởi tạo!).
2. Sửa duy nhất hàm `CalculateSlotWeight`:
   ```cpp
   int CalculateSlotWeight(SporeItem item) {
       if (item.quantity <= 0) {
           return 0;
       }
       const int itemsWeight{(item.unitWeight + item.shieldWrapPerUnit) * item.quantity};
       return itemsWeight + item.containerShellWeight;
   }
   ```
3. **Điểm tinh tế ở Lệnh `[1]` (Cộng thêm số lượng):** Thay vì tự nhân tay `effectiveUnitW * addedQty` (sẽ bị **bỏ sót `containerShellWeight`** khi ngăn đang từ `quantity == 0` tăng lên `quantity > 0`!), ta tạo một bản sao dự kiến `SporeItem previewSlot{pod.slots[slotIdx]}; previewSlot.quantity += qtyInput.value;` rồi tính độ tăng tải trọng thật bằng:
   ```cpp
   const int oldSlotW{CalculateSlotWeight(pod.slots[slotIdx])};
   SporeItem previewSlot{pod.slots[slotIdx]};
   previewSlot.quantity += qtyInput.value;
   const int newSlotW{CalculateSlotWeight(previewSlot)};
   const int addedWeight{newSlotW - oldSlotW}; // Đúng 100% cho cả ca 0->2 lẫn ca 4->6!
   ```
   Đó chính là sức mạnh tuyệt đối của *Single Source of Truth* kết hợp với bản sao `struct`!

#### Đáp án Bài G (`DepositAllItemToNode`)
```cpp
DepositReceipt DepositAllItemToNode(
    DuplioCargoPod pod,
    MyceliumNodeRecord node,
    std::string targetId,
    int biomassPerUnit) {
    const int idx{FindSlotIndexById(pod, targetId)};
    if (idx < 0 || biomassPerUnit <= 0 || pod.slots[idx].quantity <= 0) {
        return DepositReceipt{
            .transferred = false,
            .unitsMoved = 0,
            .biomassGained = 0,
            .updatedPod = pod,
            .updatedNode = node
        };
    }

    const int moved{pod.slots[idx].quantity};
    const int gained{moved * biomassPerUnit};
    pod.slots[idx].quantity = 0;
    node.storedBiomass += gained;

    return DepositReceipt{
        .transferred = true,
        .unitsMoved = moved,
        .biomassGained = gained,
        .updatedPod = pod,
        .updatedNode = node
    };
}
```

#### Đáp án Bài H (Cầu nối trực tiếp sang Bài 020: `enum class`)
- **Cách 1 (3 biến `bool`):** Có tới `2 x 2 x 2 = 8` tổ hợp có thể xảy ra trong khi chỉ có `3` tổ hợp hợp lệ! Chỉ cần quên 1 dòng gán là sinh ra "trạng thái quái thai" `isPreparing == true && isFinished == true` hoặc cả 3 đều `false`!
- **Cách 2 (`int state`):** Số nguyên vô nghĩa (`0, 1, 2`), người khác đọc không hiểu `1` là gì, và không gì ngăn ai đó gán nhầm `session.state = 99;` hoặc `session.state = -5;`!
- **Cách 3 (`std::string state`):** Tốn bộ nhớ chuỗi, so sánh chậm, và nguy hiểm nhất là **gõ sai chữ hoa/thường hoặc thiếu 1 ký tự** (`if (session.state == "exploring")` thay vì `"Exploring"`) — trình biên dịch **không hề báo lỗi**, làm nhánh `if` âm thầm chạy sai!
- **Lời giải ở Bài 020 ngay kế tiếp (`enum class`):** Một kiểu liệt kê có tên tự giải thích (`ExpeditionState::Preparing`, `ExpeditionState::Exploring`, `ExpeditionState::Finished`), tại mỗi thời điểm biến chỉ mang được **đúng 1 giá trị duy nhất** (loại trừ mâu thuẫn 100%), nhẹ đúng bằng 1 con số nguyên dưới phần cứng, và gõ sai tên một ký tự là trình biên dịch bắt lỗi ngay tức khắc!
</details>

---

## PHẦN VII. TỔNG KẾT 6 NGUYÊN LÝ CỐT LÕI & CHECKLIST HOÀN THÀNH BÀI 019

### Sáu nguyên lý cốt lõi cần khắc sâu
1. **Định nghĩa `struct` là bản vẽ khuôn kiểu (không tốn RAM), biến `struct` mới là thực thể chiếm RAM:** luôn kết thúc định nghĩa `struct` bằng dấu chấm phẩy **`};`** và luôn gắn **giá trị mặc định `{}`** cho mọi thành viên để triệt tiêu rác bộ nhớ.
2. **Ưu tiên *Designated Initializers* C++20 (`{.id = ..., .unitWeight = ...}`) khi `struct` có nhiều trường cùng kiểu:** vừa tự giải thích ý nghĩa từng con số, vừa chống nhầm thứ tự cột, với điều kiện giữ đúng thứ tự khai báo trong `struct`.
3. **Gán hoặc truyền `struct` theo giá trị thực hiện Sao chép từng thành viên (*Member-wise Copy*):** bản sao hoàn toàn độc lập với bản gốc; đồng thời có thể lợi dụng `struct` (như `IntInputResult`, `DepositReceipt`) để một hàm `return` nhiều kết quả liên quan cùng lúc!
4. **Một `std::vector<SporeItem>` xóa sổ hoàn toàn thảm họa lệch pha của nhiều `vector` song song:** đọc biểu thức nhiều tầng `pod.slots[idx].quantity` tuần tự từ trái sang phải, và luôn dùng chỉ số `idx` khi muốn sửa thành viên gốc ở phạm vi Bài 019.
5. **Tách bạch Mô tả bản chất 1 đơn vị (`unitWeight`) với Số lượng đang giữ (`quantity`):** tuyệt đối không lưu tổng khối lượng đã nhân đè vào trường khối lượng đơn vị.
6. **Phân định rạch ròi 3 cấp dữ liệu:** cái gì của riêng **1 Vật phẩm** đặt vào `SporeItem`; cái gì của chung **Toàn Kho** đặt vào `DuplioCargoPod`; cái gì tính ra được bằng công thức (*tổng tải trọng, chỗ trống còn lại*) phải viết thành **Hàm dẫn xuất** (*Single Source of Truth*) để không bao giờ lệch đồng bộ!

### Checklist tự rà soát trước khi bước sang Bài 020 (`Enum và chuyển trạng thái`)
- [ ] Tự định nghĩa được một `struct` mới có giá trị mặc định `{}` cho mọi thành viên và không bao giờ quên dấu `;` cuối `struct`.
- [ ] Tạo, đọc và sửa được đối tượng `struct` lẻ cũng như phần tử trong `std::vector<Struct>` qua `list[idx].field`.
- [ ] Phân biệt chính xác trường nào thuộc một vật phẩm (`SporeItem`), trường nào thuộc toàn kho (`DuplioCargoPod`), và giá trị nào phải tính qua hàm dẫn xuất.
- [ ] Tự tay thêm được 1 trường mới vào `struct` và cập nhật hàm tính tổng khối lượng ở một đầu mối duy nhất.
- [ ] Hoàn thành tự suy luận và đối chiếu các bài tập ở Phần VI.
