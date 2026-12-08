# PATH OF AWAKENING — BÀI 022: CHIA CHƯƠNG TRÌNH THÀNH HEADER VÀ SOURCE
**Đơn vị Dịch (*Translation Unit*) · Khai báo vs Định nghĩa & Quy tắc *ODR* · `#include` & `#pragma once` · Chẩn đoán Lỗi Compile vs Link (`LNK2019` / `LNK2005`) (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Phần 03 — Danh sách và mô hình dữ liệu (*Nền dùng được*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:** Bài 001 & 002 (vai trò Compiler vs Linker, phân biệt lỗi compile, lỗi link và lỗi hành vi), Bài 010 (chữ ký hàm & tách hàm), Bài 019 (`struct` gom dữ liệu), Bài 020 (`enum class`), Bài 021 (chữ ký chuẩn `T&` và `const T&`).
- **Đích cần đạt của Bài 022:**
  1. Nhìn thấu cơ chế 3 chặng thật sự dưới nút **Build** của C++ trên dự án nhiều file: **Bộ tiền xử lý (*Preprocessor*) → Trình biên dịch (*Compiler* dịch từng `.cpp` độc lập ra `.obj`/`.o`) → Trình liên kết (*Linker* ghép thành `.exe`)**.
  2. Phân biệt sắc bén **Khai báo (*Declaration*)** với **Định nghĩa (*Definition*)**, nắm vững **Quy tắc Một Định Nghĩa (*One Definition Rule — ODR*)**, và biết chính xác cái gì phải đặt vào file **`.h`**, cái gì phải đặt vào file **`.cpp`**.
  3. Hiểu đúng vai trò (và giới hạn!) của **`#pragma once`** / *Header Guard* trong việc chống dán lặp định nghĩa kiểu khi `#include` bắc cầu.
  4. Tự tay dựng và build thành công dự án nhiều file từ ổ đĩa, theo dấu được nơi khai báo và nơi định nghĩa của từng hàm, đồng thời tự chẩn đoán và sửa được các lỗi `#include`, lỗi thiếu định nghĩa (`LNK2019` / `undefined reference`) và lỗi trùng định nghĩa (`LNK2005` / `multiple definition`).

> [!TIP]
> **Nhịp tự học gợi ý (Chia 6 Chặng × 15–25 phút):**
> Từ Bài 001 đến Bài 021, toàn bộ chương trình của anh nằm gói gọn trong 1 file `.cpp` duy nhất. Hôm nay là cột mốc đưa anh bước vào **cấu trúc dự án công nghiệp thật sự** (giống hệt cách Unreal Engine 5 tách mọi Actor/Component thành cặp `MyActor.h` và `MyActor.cpp`, và cũng là yêu cầu bắt buộc của **Thành tựu 3 ở Bài 024**)!

---

## Bản đồ 6 Chặng Tự Học — Bài 022

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :--- | :--- |
| **Chặng 1** | **Phần I** | Vì sao phải tách file? Đơn vị dịch (*Translation Unit*) & dây chuyền 3 bước `Preprocessor → Compiler → Linker` | `01 – 05` | ~20 phút |
| **Chặng 2** | **Phần II** | Khai báo (*Declaration*) vs Định nghĩa (*Definition*), Quy tắc *ODR* & Bảng phân vai chuẩn giữa `.h` và `.cpp` | `06 – 09` | ~20 phút |
| **Chặng 3** | **Phần III** | Bẫy `#include` bắc cầu, `#pragma once` vs *Include Guard*, phá bỏ ngộ nhận về `#pragma once` & 3 kỷ luật vệ sinh Header | `10 – 13` | ~20 phút |
| **Chặng 4** | **Phần IV** | Cẩm nang cấp cứu 4 lỗi đa file kinh điển (`C1083`, `C2011`, `LNK2019`, `LNK2005`) & Thao tác thực tế trên Visual Studio 2022 | `14 – 17` | ~20 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** Dự án đa file 6 file hoàn chỉnh (`spore_item`, `cargo_pod`, `main` & `test_runner` tái sử dụng `.o`) | `18 – 21` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Hệ thống 8 bài tập phân vai file, đọc log Linker, bắt lệch chữ ký, gỡ vòng lặp include, AI Code Review & Checklist | `Bài A – H` | ~25 phút |

---

# CHẶNG 1 — PHẦN I. GIẢI PHẪU DÂY CHUYỀN BUILD ĐA FILE: PREPROCESSOR → COMPILER → LINKER

### 01. Vì Sao Không Thể Nhồi Cả Thế Giới Game Vào Một File `main.cpp` Duy Nhất?

Khi kết thúc Bài 021, chỉ riêng trạm đồng bộ túi `Duplio` với Hạch Rễ `MyceliumNode` đã dài gần 300 dòng code. Trong một dự án game thực tế (như *Prototype of Devourer*), anh sẽ có hàng chục mô-đun khác nhau: vật phẩm `SporeItem`, khoang chứa `DuplioCargoPod`, máy trạng thái chuyến đi `DuplioExpedition`, mạng lưới `MyceliumNode`, radar đèn pha `Invader`... Nếu nhồi chung tất cả vào 1 file `main.cpp` dài 10.000 dòng, anh sẽ vấp ngay **3 bức tường chắn đường**:

1. **Quá tải nhận thức:** Muốn sửa công thức cân nặng của 1 viên `Theiti`, anh phải cuộn chuột lạc giữa hàng nghìn dòng giao diện menu và máy trạng thái không liên quan.
2. **Không thể tái sử dụng cho chương trình Kiểm thử riêng:** Giả sử anh muốn viết một chương trình nhỏ thứ hai (`test_runner.cpp`) chuyên chạy tự động 20 ca kiểm thử lên kho đồ mà không bật menu `main()` của game (chuẩn bị cho Bài 023!). Nếu code kho đồ dính cứng trong `main.cpp` (nơi đã có hàm `int main()`), anh không tài nào gọi lại các hàm kho đồ từ một chương trình khác trừ khi *copy-paste* thủ công — mà *copy-paste* xong sửa bản này quên sửa bản kia là thảm họa!
3. **Tốc độ Build chậm lê thê:** Với 1 file khổng lồ, chỉ cần anh sửa một chữ chính tả trong câu thông báo menu, trình biên dịch phải dịch lại từ dòng số 1 đến dòng số 10.000!

Giải pháp nền tảng của C++ là chia chương trình thành nhiều **Mô-đun (*Modules / Components*)**, mỗi mô-đun gồm một cặp file song hành:
- **File Header (`.h` — hoặc `.hpp`):** Đóng vai trò **"Mặt tiền / Bản hợp đồng giao tiếp công khai"** — chỉ nói cho phần còn lại của dự án biết mô-đun này có những kiểu dữ liệu nào và cung cấp những chữ ký hàm nào.
- **File Source (`.cpp`):** Đóng vai trò **"Hậu trường / Xưởng chế tạo kín"** — chứa toàn bộ phần thân cài đặt chi tiết `{ ... }` thực hiện các hàm đã hứa trong bản hợp đồng `.h`.

---

### 02. Khái Niệm Then Chốt Số 1: "Đơn Vị Dịch" (*Translation Unit — TU*)

Để không bao giờ hoang mang trước các lỗi `#include` hay lỗi *Linker*, anh cần nắm một sự thật bất ngờ về cách trình biên dịch C++ làm việc:

> **Trình biên dịch C++ KHÔNG BAO GIỜ biên dịch trực tiếp một file `.h` đứng lẻ loi!**
> Nó chỉ nhận vào từng file **`.cpp`**, và mỗi lần dịch một file `.cpp`, nó coi file `.cpp` đó (sau khi đã gộp văn bản các file `.h` được `#include` vào) là một **Ốc Đảo Độc Lập Hoàn Toàn** — gọi tên chính thức là một **Đơn vị dịch (*Translation Unit*)**!

Điều đó có nghĩa là:
- Khi trình biên dịch đang cặm cụi dịch `main.cpp`, nó **mù hoàn toàn 100%** về sự tồn tại của file `cargo_pod.cpp` nằm ngay cạnh trong cùng thư mục!
- Nếu trong `main.cpp` anh gọi hàm `CalculatePodTotalWeight(pod)`, trình biên dịch sẽ hỏi: *"Hàm `CalculatePodTotalWeight` là ai? Trông chữ ký tham số và kiểu trả về của nó thế nào?"*.
- Vì không được nhìn sang `cargo_pod.cpp`, thứ duy nhất giúp trình biên dịch yên tâm dịch tiếp `main.cpp` chính là tờ giấy giới thiệu **`cargo_pod.h`** được dán vào đầu `main.cpp`!

---

### 03. Giải Phẫu 3 Giai Đoạn Thật Dưới Nắp Ca-Pô Khi Bấm Nút "Build"

Ở Bài 001 & 002, anh đã làm quen sơ bộ với *Compiler* và *Linker*. Hôm nay chúng ta mở nắp ca-pô xem trọn vẹn **3 giai đoạn nối tiếp nhau** diễn ra trong vài phần mười giây mỗi khi anh bấm `Build` (`Ctrl + Shift + B` trên Visual Studio hoặc chạy `g++`):

#### Giai đoạn 1: Bộ Tiền Xử Lý (*Preprocessor*) — "Thợ Cắt Dán Văn Bản Thuần Túy"
Trước khi trình biên dịch C++ kịp phân tích dù chỉ một từ khóa `int` hay `struct`, **Bộ tiền xử lý** quét qua từng file `.cpp` để xử lý tất cả các chỉ thị bắt đầu bằng dấu thăng **`#`** (`#include`, `#pragma once`, `#ifndef`...):
- Khi gặp dòng `#include "cargo_pod.h"`, Preprocessor thực hiện một thao tác cơ học giản dị đến kinh ngạc: **Mở file `cargo_pod.h`, copy toàn bộ nội dung chữ bên trong nó, và dán đè ngay tại vị trí dòng `#include "cargo_pod.h"` đó!** (Nếu bên trong `cargo_pod.h` lại có `#include <vector>`, nó tiếp tục mở `<vector>` dán lồng vào cho tới khi không còn dòng `#include` nào nữa!).
- **Phân biệt dấu ngoặc nhọn `<...>` và dấu ngoặc kép `"..."`:**
  - **`#include <string>`, `#include <vector>`, `#include <iostream>`:** Báo cho Preprocessor tìm file trong **thư mục Thư viện Chuẩn của hệ thống / trình biên dịch**.
  - **`#include "spore_item.h"`, `#include "cargo_pod.h"`:** Báo cho Preprocessor tìm file ngay trong **thư mục mã nguồn của chính dự án anh đang viết** trước tiên!

#### Giai đoạn 2: Trình Biên Dịch (*Compiler*) — "Dịch Độc Lập Từng `.cpp` Ra File `.obj` / `.o`"
Sau khi Preprocessor dán xong văn bản, mỗi file `.cpp` trở thành một *Đơn vị dịch* hoàn chỉnh. Trình biên dịch dịch **riêng rẽ từng Đơn vị dịch một** sang mã máy nhị phân, xuất ra một **File Đối Tượng (*Object File*)** có đuôi `.obj` (trên Windows Visual Studio) hoặc `.o` (trên Linux/macOS):
- `spore_item.cpp` → dịch ra **`spore_item.obj`** (chứa mã máy thật của hàm `CalculateSlotWeight`, `TryChangeItemQuantity`...).
- `cargo_pod.cpp` → dịch ra **`cargo_pod.obj`** (chứa mã máy thật của `CalculatePodTotalWeight`...; ở chỗ nó gọi `CalculateSlotWeight`, vì thân hàm này không nằm trong `cargo_pod.cpp`, Compiler kiểm tra khớp chữ ký từ `spore_item.h` rồi đánh dấu một **"Ô Chờ Điền Địa Chỉ — Unresolved External Reference"**).
- `main.cpp` → dịch ra **`main.obj`** (chứa mã máy thật của `main()`; đánh dấu các ô chờ điền địa chỉ cho các hàm bên `cargo_pod`).

*(Nếu sai cú pháp, thiếu dấu `;`, sai kiểu tham số `const T&`... quá trình sẽ dừng ngay tại Giai đoạn 2 này với **Lỗi Biên Dịch — Compile Error**!).*

#### Giai đoạn 3: Trình Liên Kết (*Linker*) — "Người Ghép Hình & Chốt Địa Chỉ Cuối Cùng"
Cuối cùng, **Linker** bước ra gom tất cả các mảnh ghép `spore_item.obj` + `cargo_pod.obj` + `main.obj` (cùng thư viện chuẩn C++) lại trên một bàn lớn:
- Nó đi tìm từng "Ô Chờ Điền Địa Chỉ" trong `main.obj` và `cargo_pod.obj`, nối dây chính xác sang đoạn mã máy thật đang nằm trong `spore_item.obj` và `cargo_pod.obj`!
- Nếu có một ô chờ mà lục tung mọi file `.obj` vẫn **không tìm thấy mã máy thật** → Nổ lỗi **`Unresolved External Symbol` (`LNK2019`)**!
- Nếu lục trong các file `.obj` lại thấy **có tới 2 đoạn mã máy cùng trùng tên một hàm** → Linker không biết nối vào bản nào → Nổ lỗi **`Multiple Definition` (`LNK2005`)**!
- Khi mọi mối nối khớp 1-đối-1 hoàn hảo, Linker xuất xưởng file chạy độc lập **`Devourer.exe`**!

---

### 04. Bản Đồ Trực Quan Dây Chuyền Build Đa File

```mermaid
flowchart TD
    H1["spore_item.h (struct SporeItem + Khai báo hàm)"]
    H2["cargo_pod.h (struct DuplioCargoPod + Khai báo hàm)"]

    CPP1["spore_item.cpp (Định nghĩa thân hàm SporeItem)"]
    CPP2["cargo_pod.cpp (Định nghĩa thân hàm CargoPod)"]
    CPP3["main.cpp (Hàm main điều phối giao diện)"]

    H1 -.->|"#include dán văn bản"| CPP1
    H1 -.->|"#include bắc cầu"| H2
    H2 -.->|"#include dán văn bản"| CPP2
    H2 -.->|"#include dán văn bản"| CPP3

    CPP1 ==>|"Compiler dịch độc lập"| OBJ1["spore_item.obj (Mã máy SporeItem)"]
    CPP2 ==>|"Compiler dịch độc lập"| OBJ2["cargo_pod.obj (Mã máy CargoPod + Ô chờ)"]
    CPP3 ==>|"Compiler dịch độc lập"| OBJ3["main.obj (Mã máy main + Ô chờ)"]

    OBJ1 ==> LINK["LINKER (Nối khớp mọi địa chỉ hàm)"]
    OBJ2 ==> LINK
    OBJ3 ==> LINK
    LINK ==> EXE["Chương trình thực thi (.exe)"]
```

---

### 05. Sức Mạnh Của Biên Dịch Gia Tăng (*Incremental Build*)

Nhìn vào sơ đồ 3 cột `.obj` tách rời ở Mục 04, anh sẽ hiểu ngay vì sao một dự án Unreal Engine 5 nặng hàng triệu dòng code vẫn có thể sửa nhỏ và chạy thử trong vài giây:
- Giả sử anh chỉ sửa câu chữ in ra màn hình bên trong **`main.cpp`** (không hề sửa `spore_item.h` hay `cargo_pod.h`).
- Hệ thống Build kiểm tra mốc thời gian lưu file (*timestamp*): nó thấy `spore_item.cpp` và `cargo_pod.cpp` không hề thay đổi kể từ lần build trước, nên **tái sử dụng nguyên xi hai file `spore_item.obj` và `cargo_pod.obj` đã dịch sẵn trên ổ cứng**!
- Nó chỉ biên dịch lại **đúng 1 file `main.cpp` → `main.obj`** rồi gọi Linker nối lại trong nháy mắt!
*(Ngược lại, nếu anh sửa một file **`.h`** được 20 file `.cpp` cùng `#include`, hệ thống Build sẽ tự động biết phải biên dịch lại cả 20 file `.cpp` đó để đảm bảo khuôn hình bộ nhớ mới đồng bộ 100% — đó là lý do giữ file `.h` gọn gàng, ít nhồi nhét thứ thừa sẽ giúp tốc độ Build của cả dự án nhanh gấp bội!).*

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> Trong một dự án gồm `spore_item.h`, `spore_item.cpp`, `cargo_pod.h`, `cargo_pod.cpp` và `main.cpp`:
> 1. Có tổng cộng bao nhiêu **Đơn vị dịch (*Translation Units*)** được Trình biên dịch dịch ra file `.obj`?
> 2. Nếu anh gọi một hàm `TryAddStockToPod(...)` trong `main.cpp` đúng y hệt chữ ký trong `cargo_pod.h`, nhưng bên trong `cargo_pod.cpp` anh **quên chưa viết phần thân hàm đó**, thì quá trình Build sẽ thất bại ở giai đoạn **Compiler** hay giai đoạn **Linker**?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> 1. Có đúng **3 Đơn vị dịch** (tương ứng với **3 file `.cpp`**: `spore_item.cpp`, `cargo_pod.cpp`, `main.cpp` → sinh ra 3 file `.obj`). Hai file `.h` không tự tạo ra `.obj` riêng mà được dán vào các file `.cpp` qua `#include`!
> 2. Thất bại ở giai đoạn **Linker**! Vì lúc dịch `main.cpp`, *Compiler* nhìn thấy lời hứa chữ ký trong `cargo_pod.h` là hoàn toàn hài lòng cho qua để tạo `main.obj`; chỉ đến khi *Linker* gom 3 file `.obj` lại mới phát hiện lời hứa đó không có thân hàm thật ở đâu cả!
> </details>

---

# CHẶNG 2 — PHẦN II. KHAI BÁO (*DECLARATION*) vs ĐỊNH NGHĨA (*DEFINITION*) & QUY TẮC MỘT ĐỊNH NGHĨA (*ODR*)

### 06. Phân Biệt Sắc Như Dao Cạo: "Khai Báo" vs "Định Nghĩa" Của Một Hàm

Trong giao tiếp thường ngày ta hay gọi chung là "viết hàm", nhưng khi tách file C++, anh bắt buộc phải phân biệt chính xác 2 thuật ngữ pháp lý của ngôn ngữ:

1. **Khai báo hàm (*Function Declaration* — còn gọi là *Function Prototype*):**
   - Chỉ giới thiệu **tên hàm, danh sách kiểu tham số và kiểu trả về**, kết thúc dứt khoát bằng **dấu chấm phẩy `;`** (không có cặp ngoặc nhọn thân hàm `{ ... }`!).
   - Ví dụ đặt trong `spore_item.h`:
     ```cpp
     int CalculateSlotWeight(const SporeItem& item);
     bool TryChangeItemQuantity(SporeItem& item, int deltaQty);
     ```
   - *Ý nghĩa với Compiler:* *"Này Compiler, tôi hứa danh dự là ở đâu đó trong dự án có tồn tại một hàm tên `CalculateSlotWeight` nhận `const SporeItem&` và trả về `int`. Cứ cho các lời gọi khớp chữ ký này đi qua nhé!"*
   - *Mẹo đọc code thực tế:* Trong bản khai báo ở `.h`, trình biên dịch chỉ bắt buộc có kiểu tham số, nhưng **anh LUÔN NÊN viết kèm tên tham số rõ nghĩa** (`item`, `deltaQty`) giống hệt ở `.cpp` để bất kỳ ai mở file `.h` lên đều hiểu ngay từng tham số dùng làm gì!

2. **Định nghĩa hàm (*Function Definition*):**
   - Lặp lại chính xác từng chữ của dòng chữ ký khai báo, nhưng thay dấu `;` bằng **khối thân hàm `{ ... }`** chứa các câu lệnh thực thi thật sự.
   - Ví dụ đặt trong `spore_item.cpp`:
     ```cpp
     int CalculateSlotWeight(const SporeItem& item) {
         if (item.quantity <= 0) {
             return 0;
         }
         return (item.unitWeight + item.shieldWrapPerUnit) * item.quantity;
     }
     ```
   - *Ý nghĩa với Compiler & Linker:* Đây là nơi **thực sự đúc ra mã máy nhị phân** ghi vào file `spore_item.obj` để Linker nối dây tới!

---

### 07. Quy Tắc Một Định Nghĩa (*One Definition Rule — ODR*)

Toàn bộ kiến trúc đa file của C++ vận hành xoay quanh một hiến pháp tối cao mang tên **Quy tắc Một Định Nghĩa (*One Definition Rule — viết tắt là ODR*)**:

1. **Với Khai báo hàm (*Declaration*):** Một hàm được phép khai báo **bao nhiêu lần cũng được** trên khắp các Đơn vị dịch `.cpp` khác nhau (miễn là mọi lời khai báo khớp chữ ký 100% với nhau — việc đặt khai báo trong `.h` rồi `#include` đi muôn nơi chính là cách đảm bảo chúng luôn giống hệt nhau!).
2. **Với Định nghĩa hàm thường hoặc Biến toàn cục thường (*Non-inline Definition*):** Trong toàn bộ chương trình sau khi Linker ghép tất cả các file `.obj` lại, mỗi hàm thường / biến toàn cục thường **CHỈ ĐƯỢC PHÉP CÓ ĐÚNG MỘT ĐỊNH NGHĨA DUY NHẤT** (nằm trong đúng 1 file `.cpp`)!
   - Có `0` định nghĩa (mà lại có nơi gọi tới nó) → **Lỗi Linker Thiếu định nghĩa!**
   - Có từ `2` định nghĩa trở lên (nằm ở 2 file `.obj` khác nhau) → **Lỗi Linker Trùng định nghĩa (Vi phạm ODR)!**

---

### 08. Câu Hỏi Sâu Sắc Nhất Bài 022: "Tại Sao `struct` và `enum class` Viết Nguyên Khối Trong File `.h` Lại KHÔNG Bị Lỗi Trùng Định Nghĩa ODR?"

Người học vẹt chỉ thuộc lòng *"struct để vào `.h`, hàm để vào `.cpp`"*. Nhưng người học bản chất như anh chắc chắn sẽ thắc mắc:
> *"Khoan đã Trang ơi! `struct SporeItem { ... };` và `enum class PodOpStatus { ... };` đặt trong `.h`, rồi cả `cargo_pod.cpp` lẫn `main.cpp` đều `#include` nó — thế là bản định nghĩa `struct SporeItem` xuất hiện ở cả 2 Đơn vị dịch `.cpp` rồi! Sao Linker không báo lỗi trùng định nghĩa `LNK2005`?!"*

Câu trả lời nằm ngay ở **bản chất bộ nhớ** mà anh đã học ở Bài 019 và Bài 020:
- Định nghĩa một hàm `int Foo() { ... }` hay một biến `int gScore{0};` **sinh ra mã lệnh máy thực tế hoặc cấp phát ô nhớ dữ liệu tĩnh cố định** chiếm địa chỉ thật bên trong file `.obj`. Nếu 2 file `.obj` cùng đẻ ra 2 cục mã máy trùng tên `Foo`, Linker không biết chọn cục nào!
- Ngược lại, `struct SporeItem { ... };` và `enum class PodOpStatus { ... };` là **Định nghĩa Kiểu Dữ Liệu (*Type Definitions*)** — chúng chỉ là **tờ bản vẽ quy ước kích thước và bố cục thành viên**, hoàn toàn **KHÔNG cấp phát biến nào và KHÔNG đẻ ra cục mã máy nào trong file `.obj`**!
- Hơn nữa, khi `main.cpp` khai báo biến cục bộ `SporeItem x{};` hoặc truy cập `x.quantity`, *Compiler* bắt buộc phải nhìn thấy trọn vẹn tờ bản vẽ `struct SporeItem` ngay lúc dịch `main.cpp` mới biết cần chừa bao nhiêu byte trên *Stack* và ô `.quantity` nằm lệch bao nhiêu byte!
- Vì vậy, Hiến pháp *ODR* của C++ quy định rõ: **Các Định nghĩa Kiểu (`struct`, `enum class`) ĐƯỢC PHÉP xuất hiện ở nhiều Đơn vị dịch `.cpp` khác nhau** (với điều kiện nội dung từng token giống hệt nhau — tức cùng `#include` từ 1 file `.h` chung), **NHƯNG trong nội bộ CÙNG MỘT Đơn vị dịch `.cpp` thì cấm tuyệt đối xuất hiện 2 lần!** *(Chính vế cuối này dẫn ta thẳng tới `#pragma once` ở Chặng 3!).*

---

### 09. Bảng Phân Vai Chuẩn Mực: Cái Gì Đặt Ở `.h`, Cái Gì Đặt Ở `.cpp`?

Ở giai đoạn nền tảng C++20 hiện tại (Bài 001 → Bài 024), anh cứ chiếu theo bảng phân vai rõ như ban ngày này là chuẩn xác 100%:

| Thành phần mã nguồn | Đặt ở File Header (`.h`) | Đặt ở File Source (`.cpp`) | Lý do cơ chế |
| :--- | :---: | :---: | :--- |
| **`#pragma once`** | ✅ **Bắt buộc dòng 1** | ❌ Không dùng | Bảo vệ file `.h` khỏi bị dán lặp 2 lần trong cùng 1 `.cpp`. |
| **Định nghĩa `struct { ... };`** | ✅ **Đặt ở đây** | *(Chỉ khi struct nội bộ riêng 1 file)* | Mọi `.cpp` dùng kiểu này cần biết kích thước & tên trường. |
| **Định nghĩa `enum class { ... };`** | ✅ **Đặt ở đây** | *(Chỉ khi enum nội bộ riêng 1 file)* | Mọi `.cpp` dùng trạng thái/mã lỗi cần biết danh sách hằng. |
| **Khai báo chữ ký hàm (`...;`)** | ✅ **Đặt ở đây** | ❌ *(Chỉ cho hàm phụ nội bộ)* | Đóng vai trò hợp đồng giao tiếp cho các `.cpp` khác gọi tới. |
| **Định nghĩa thân hàm (`... { ... }`)** | ❌ **CẤM ĐẶT!** *(Sẽ nổ lỗi Linker trùng ODR)* | ✅ **Bắt buộc đặt ở đúng 1 file `.cpp`** | Sinh mã máy đúng 1 lần duy nhất vào 1 file `.obj`! |
| **`#include` thư viện cần cho chữ ký** (vd `<string>`, `<vector>`) | ✅ **Đặt ở đây** | *(Đã hưởng ké qua `#include "ten_minh.h"`)* | Giúp file `.h` tự lập (*self-contained*), đứng đâu cũng hiểu kiểu. |
| **`#include` chỉ dùng trong thân hàm** (vd `<iostream>`, `<limits>`) | ❌ Không nhồi vào `.h` | ✅ **Chỉ đặt ở `.cpp` nào thực sự dùng** | Giữ file `.h` nhẹ, tăng tốc độ Build của toàn dự án! |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Anh vừa viết xong một hàm mới tính lượng sinh khối thưởng khi rút lui an toàn:
> `int CalculateExtractionBonus(int theitiCount, int remainingHp)`
> để cả `cargo_pod.cpp` lẫn `main.cpp` đều gọi được.
> Anh sẽ viết chính xác những gì vào `expedition_rules.h` và viết những gì vào `expedition_rules.cpp`?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> - Trong **`expedition_rules.h`** (chỉ có `#pragma once` và dòng **khai báo** kết thúc bằng `;`):
>   ```cpp
>   #pragma once
>   int CalculateExtractionBonus(int theitiCount, int remainingHp);
>   ```
> - Trong **`expedition_rules.cpp`** (`#include` lại chính header của nó và viết **định nghĩa** thân hàm `{ ... }`):
>   ```cpp
>   #include "expedition_rules.h"
>   int CalculateExtractionBonus(int theitiCount, int remainingHp) {
>       return (theitiCount * 15) + remainingHp;
>   }
>   ```
> </details>

---

# CHẶNG 3 — PHẦN III. TẤM KHIÊN CHỐNG DÁN LẶP: `#pragma once` vs HEADER GUARD & NGỘ NHẬN KINH ĐIỂN

### 10. Tai Nạn `#include` Bắc Cầu (*Transitive / Diamond Include*) Trong Cùng Một `.cpp`

Ở Mục 08 ta vừa biết luật: *trong cùng 1 Đơn vị dịch `.cpp`, định nghĩa `struct SporeItem` không được phép xuất hiện 2 lần*.
Nhiều người nghĩ: *"Có ai ngốc đến mức gõ hai dòng `#include "spore_item.h"` liền nhau trong `main.cpp` đâu mà lo trùng!"*

Nhưng trong dự án thực tế, sự dán lặp gần như luôn xảy ra **gián tiếp qua đường bắc cầu**:
1. File **`spore_item.h`** định nghĩa `struct SporeItem { ... };`.
2. File **`cargo_pod.h`** định nghĩa `struct DuplioCargoPod` bên trong có `std::vector<SporeItem> slots{};`, nên đầu file `cargo_pod.h` bắt buộc phải viết `#include "spore_item.h"`.
3. File **`vault_sync.h`** khai báo hàm nhận `const SporeItem&`, nên đầu file `vault_sync.h` cũng viết `#include "spore_item.h"`.
4. Sang **`main.cpp`**, anh cần dùng cả khoang đồ lẫn trạm đồng bộ nên viết tự nhiên:
   ```cpp
   #include "cargo_pod.h"
   #include "vault_sync.h"
   ```

Nếu `spore_item.h` **không có khiên bảo vệ**, hãy nhìn thợ cắt dán *Preprocessor* làm gì lên `main.cpp`:
- Bung dòng `#include "cargo_pod.h"` → dán nội dung `spore_item.h` (lần **1**).
- Bung dòng `#include "vault_sync.h"` → lại mở `spore_item.h` dán tiếp nội dung y hệt xuống dưới (lần **2**)!
- Kết quả là bên trong Đơn vị dịch `main.cpp` xuất hiện **hai khối `struct SporeItem { ... };`** nằm nối đuôi nhau → Trình biên dịch báo đỏ ngay lập tức:
  > `error: redefinition of 'struct SporeItem'` *(Visual Studio: `error C2011: 'SporeItem': 'struct' type redefinition`)*!

---

### 11. Hai Cách Dựng Tấm Khiên Bảo Vệ Ở Đỉnh Mọi File `.h`

Để dặn Preprocessor: *"Trong quá trình gom văn bản cho 1 file `.cpp` hiện tại, nếu file `.h` này đã từng được dán vào 1 lần rồi thì những lần chạm mặt sau hãy bỏ qua hoàn toàn!"*, C++ có 2 cú pháp thông dụng:

#### Cách 1: `#pragma once` (Chuẩn thực chiến gọn sạch số 1 hiện nay — Khuyên dùng!)
Chỉ cần đặt **đúng 1 dòng duy nhất `#pragma once`** ở đỉnh đầu mọi file `.h` anh tạo ra:
```cpp
#pragma once

#include <string>

struct SporeItem {
    std::string id{""};
    int quantity{0};
};
```
- **Ưu điểm vượt trội:** Ngắn gọn tuyệt đối (`1` dòng), không bao giờ sợ gõ sai tên Macro hay đụng tên Macro khi *copy-paste* file mới, được hỗ trợ tối ưu 100% trên tất cả các trình biên dịch hiện đại (Visual Studio MSVC, GCC, Clang) và là **chuẩn mặc định bắt buộc trong mọi file `.h` của Unreal Engine 5**!

#### Cách 2: *Traditional Include Guard* (`#ifndef` / `#define` / `#endif`)
Anh vẫn cần đọc hiểu cách truyền thống này vì sẽ gặp nó trong thư viện chuẩn hoặc các thư viện mã nguồn mở lâu đời:
```cpp
#ifndef POA_DEVOURER_SPORE_ITEM_H
#define POA_DEVOURER_SPORE_ITEM_H

#include <string>

struct SporeItem {
    std::string id{""};
    int quantity{0};
};

#endif // POA_DEVOURER_SPORE_ITEM_H
```
- *Cơ chế:* Lần đầu Preprocessor chạm vào file trong 1 đơn vị dịch, nhãn `POA_DEVOURER_SPORE_ITEM_H` chưa được định nghĩa (`#ifndef` = *if not defined* là Đúng) → nó định nghĩa nhãn đó bằng `#define` rồi dán toàn bộ nội dung tới `#endif`. Lần thứ hai chạm lại trong cùng đơn vị dịch đó, nhãn đã tồn tại nên `#ifndef` là Sai → nó nhảy tọt tới `#endif`, bỏ qua sạch!
- *Bẫy chí mạng của cách truyền thống:* Khi anh nhân bản file `spore_item.h` sang làm `cargo_pod.h` mà **quên đổi tên nhãn `POA_DEVOURER_SPORE_ITEM_H`**, file thứ hai sẽ bị vô hiệu hóa oan uổng ngay khi đi chung với file thứ nhất! Dùng `#pragma once` triệt tiêu hoàn toàn rủi ro con người này.

---

### 12. PHÁ BỎ NGỘ NHẬN SỐ 1 VỀ `#pragma once`: Nó KHÔNG Cứu Được Lỗi Viết Thân Hàm Trong `.h`!

Đây là điểm mà 80% người mới học C++ đa file đều hiểu lầm ít nhất một lần:
> *"Ủa, em đã ghi `#pragma once` ở dòng 1 của `spore_item.h` rồi mà! Sao em viết luôn thân hàm `int CalculateSlotWeight(...) { ... }` vào trong `spore_item.h` cho lẹ, lúc Build hai file `cargo_pod.cpp` và `main.cpp` vẫn bị Linker chửi lỗi trùng định nghĩa `LNK2005` / `multiple definition` vậy?!"*

Hãy nhìn sơ đồ cơ chế dưới đây — chỉ nhìn 1 lần là nhớ suốt đời:

```mermaid
flowchart LR
    H["spore_item.h (#pragma once + LỠ VIẾT THÂN HÀM Foo() { ... })"]

    subgraph TU1["Lần dịch #1: Đơn vị dịch cargo_pod.cpp"]
        P1["#pragma once thấy Foo() xuất hiện lần đầu trong TU1 -> CHO QUA!"]
        O1["cargo_pod.obj (Chứa mã máy thật của Foo)"]
        P1 --> O1
    end

    subgraph TU2["Lần dịch #2 (Độc lập!): Đơn vị dịch main.cpp"]
        P2["#pragma once reset trí nhớ cho TU2, thấy Foo() lần đầu trong TU2 -> LẠI CHO QUA!"]
        O2["main.obj (CŨNG chứa mã máy thật của Foo!)"]
        P2 --> O2
    end

    H --> P1
    H --> P2
    O1 ==> ERR["💥 LINKER NỔ TUNG (LNK2005 / multiple definition): Có 2 bản mã máy Foo!"]
    O2 ==> ERR
```

**Chân lý cốt lõi:** `#pragma once` là công cụ của **Preprocessor** — phạm vi trí nhớ của nó **chỉ sống trong nội bộ MỘT Đơn vị dịch (`.cpp`) đang được cắt dán**, sang file `.cpp` tiếp theo Preprocessor làm việc trên một tờ giấy trắng mới tinh! Vì vậy:
- `#pragma once` bảo vệ **Định nghĩa Kiểu (`struct`, `enum class`)** không bị dán 2 lần trong cùng 1 `.cpp`.
- Còn để bảo vệ **Định nghĩa Thân Hàm `{ ... }`** không bị nhân bản ra nhiều file `.obj`, cách chuẩn mực là **ĐẶT THÂN HÀM VÀO FILE `.cpp`**, không đặt trong `.h`!

---

### 13. Ba Kỷ Luật Vệ Sinh File Header (*Header Hygiene*) Của Kỹ Sư C++ Thực Thụ

1. **Kỷ luật 1 — Trong `ten_module.cpp`, dòng `#include` đầu tiên trên cùng LUÔN LÀ `#include "ten_module.h"` của chính nó!**
   - Giả sử trong `cargo_pod.h` anh dùng `std::vector<SporeItem>` nhưng quên viết `#include <vector>`. Nếu trong `cargo_pod.cpp` anh vô tình viết `#include <vector>` ở dòng 1 rồi mới `#include "cargo_pod.h"` ở dòng 2, `cargo_pod.cpp` tình cờ ăn ké được `<vector>` nên không báo lỗi — nhưng ngày mai đồng đội `#include "cargo_pod.h"` vào file khác là báo lỗi đỏ lòm!
   - Khi đặt `#include "cargo_pod.h"` ở **dòng số 1 của `cargo_pod.cpp`**, trình biên dịch tự động kiểm chứng ngay lập tức rằng `cargo_pod.h` hoàn toàn **tự lập (*self-contained*)**, không sống ký sinh vào ai cả!
2. **Kỷ luật 2 — CẤM TUYỆT ĐỐI viết `using namespace std;` trong bất kỳ file `.h` nào!**
   - Vì file `.h` sẽ bị dán nguyên văn vào mọi file `.cpp` nào `#include` nó, một dòng `using namespace std;` trong `.h` sẽ cưỡng bức xả hàng nghìn cái tên của thư viện chuẩn (`count`, `distance`, `data`, `max`...) tràn ngập toàn bộ dự án, gây xung đột tên cực kỳ khó gỡ! Luôn viết rõ `std::string`, `std::vector` đầy đủ trong `.h`.
3. **Kỷ luật 3 — Chỉ `#include` file `.h`, CẤM TUYỆT ĐỐI viết `#include "spore_item.cpp"`!**
   - Nếu trong `main.cpp` anh viết `#include "spore_item.cpp"`, Preprocessor sẽ bê toàn bộ thân hàm của `spore_item.cpp` nhét vào `main.obj`, trong khi trình biên dịch cũng dịch riêng `spore_item.cpp` ra `spore_item.obj` → Linker nổ tung `LNK2005` ngay tức khắc!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Trong file `cargo_pod.cpp`, anh cần dùng cả `"cargo_pod.h"`, `<iostream>`, và `<limits>`.
> Theo Kỷ luật Vệ sinh Header vừa học, thứ tự `#include` chuẩn nhất ở đầu `cargo_pod.cpp` là dòng nào đứng đầu tiên và vì sao?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> Dòng **`#include "cargo_pod.h"`** phải đứng đầu tiên trên cùng, sau đó cách 1 dòng trống rồi mới tới `#include <iostream>` và `#include <limits>`!
> Lý do: Để bắt trình biên dịch kiểm tra `cargo_pod.h` ở trạng thái "tay không" trước bất kỳ thư viện nào khác — đảm bảo `cargo_pod.h` đã tự `#include` đầy đủ `<string>`, `<vector>` và `"spore_item.h"` mà nó cần!
> </details>

---

# CHẶNG 4 — PHẦN IV. CẨM NANG CHẨN ĐOÁN & CẤP CỨU 4 LỖI BUILD ĐA FILE TRÊN VISUAL STUDIO & GCC

### 14. Nhìn Mã Lỗi Trong 3 Giây Biết Ngay Thủ Phạm Ở Đâu! (Nâng Cấp Từ Bài 002)

Trên Visual Studio 2022 (Windows), cửa sổ *Error List* gắn mã định danh rất quy củ cho từng giai đoạn:
- Mã bắt đầu bằng chữ **`C` + 4 chữ số** (ví dụ `C1083`, `C2011`, `C2065`, `C3861`): Lỗi xảy ra ở **Preprocessor / Compiler** khi đang dịch một file `.cpp` cụ thể (Visual Studio chỉ rõ đúng tên file và dòng số!).
- Mã bắt đầu bằng chữ **`LNK` + 4 chữ số** (ví dụ `LNK2019`, `LNK2005`, `LNK1120`, `LNK1169`): Tất cả các file `.cpp` đều đã dịch cú pháp thành công ra `.obj`, lỗi xảy ra ở bước cuối cùng khi **Linker** ghép các file `.obj` lại với nhau!

---

### 15. Cấp Cứu Lỗi Linker Số 1: Thiếu Định Nghĩa (`LNK2019` / `undefined reference to ...`)

Khi màn hình Build hiện thông báo:
- **Visual Studio MSVC:** `error LNK2019: unresolved external symbol "int __cdecl CalculateSlotWeight(struct SporeItem const &)" referenced in function main` (đi kèm dòng chốt `fatal error LNK1120: 1 unresolved externals`).
- **GCC / Clang:** `undefined reference to 'CalculateSlotWeight(SporeItem const&)'`

Đừng hoảng sợ trước chuỗi ký tự loằng ngoằng của Linker — hãy đọc thẳng **tên hàm nằm trong ngoặc kép** (`CalculateSlotWeight`) và rà theo đúng **Danh sách 3 Thủ phạm** này (trúng 99.9% mọi trường hợp!):

| Thứ tự kiểm tra | Thủ phạm thực tế | Cách sửa dứt điểm trong 15 giây |
| :---: | :--- | :--- |
| **1** | **Quên viết thân hàm:** Đã khai báo chữ ký trong `.h` nhưng trong `.cpp` chưa viết (hoặc đang comment tạm) phần thân `{ ... }`. | Mở file `.cpp` tương ứng, bổ sung định nghĩa thân hàm hoàn chỉnh. |
| **2** | **Lệch chữ ký tinh vi giữa `.h` và `.cpp`!** Ví dụ `.h` khai báo `int Foo(const SporeItem& item);` nhưng sang `.cpp` gõ thiếu chữ `const` thành `int Foo(SporeItem& item) { ... }` (hoặc sai kiểu tham số `int` thành `double`, gõ lệch 1 chữ hoa/thường `CalculateSlotWieght`). | C++ cho phép *nạp chồng hàm (overloading)* nên Compiler tưởng bạn viết một hàm thứ hai mới tinh (không báo lỗi compile!), còn hàm gốc trong `.h` vẫn bỏ trống! Hãy **copy nguyên dòng chữ ký từ `.h` dán sang `.cpp`** để khớp 100% từng ký tự! |
| **3** | **File `.cpp` chưa được đưa vào danh sách Build!** Tạo `spore_item.cpp` ngoài thư mục nhưng chưa Add vào Visual Studio Project (hoặc gõ lệnh `g++ main.cpp` mà quên liệt kê `spore_item.cpp`). | Trong Visual Studio *Solution Explorer*, kiểm tra xem `spore_item.cpp` đã nằm trong mục *Source Files* của Project chưa; với `g++`, truyền đủ mọi file `.cpp` vào lệnh build! |

---

### 16. Cấp Cứu Lỗi Linker Số 2: Trùng Định Nghĩa (`LNK2005` / `multiple definition of ...`)

Khi màn hình Build hiện thông báo:
- **Visual Studio MSVC:** `error LNK2005: "int __cdecl CalculateSlotWeight(...)" already defined in cargo_pod.obj` (kèm `fatal error LNK1169: one or more multiply defined symbols found`).
- **GCC / Clang:** `multiple definition of 'CalculateSlotWeight(SporeItem const&)'; first defined here`

Thông báo này nói cực rõ: *"Hàm này đã có mã máy trong `cargo_pod.obj` rồi, sao trong `main.obj` lại lòi ra thêm một bản nữa?!"*. Chỉ có **2 thủ phạm**:
1. Anh lỡ viết phần thân hàm `{ ... }` (hoặc khai báo biến toàn cục không `const` kiểu `int gMaxWeight{180};`) **ngay bên trong một file `.h`** được từ 2 file `.cpp` trở lên `#include`! → Chuyển ngay phần thân hàm sang đúng 1 file `.cpp`, ở `.h` chỉ để lại dòng khai báo kết thúc bằng `;`!
2. Ở đâu đó có một file viết nhầm **`#include "ten_file.cpp"`** thay vì `#include "ten_file.h"`! → Đổi lại thành `.h` ngay lập tức.

---

### 17. Hướng Dẫn Thao Tác Thực Tế Tạo Project Đa File Trên Visual Studio 2022 (Windows)

Khi anh mở máy tính Windows thực hành tạo dự án nhiều file trên **Visual Studio 2022**, hãy làm theo đúng 4 bước gọn chuẩn sau để tránh mọi lỗi đường dẫn:

1. **Tạo Empty C++ Project chuẩn C++20:**
   - Chọn **Create a new project** → **Empty Project (C++)** → Đặt tên (ví dụ `POA22_DuplioCargo`).
   - Bấm chuột phải vào tên Project trong *Solution Explorer* → **Properties** → **Configuration Properties** → **General** → chỉnh **C++ Language Standard** thành **`ISO C++20 Standard (/std:c++20)`** → sang mục **C/C++ → General** chỉnh **Warning Level** lên **`Level4 (/W4)`** → **Apply**.
2. **Tạo File Header (`.h`):**
   - Chuột phải vào mục **Header Files** trong *Solution Explorer* → **Add** → **New Item...** (`Ctrl + Shift + A`) → chọn **Header File (.h)** → gõ tên `spore_item.h` → **Add**. *(Visual Studio tự động điền sẵn dòng `#pragma once` ở dòng số 1 cho anh luôn!)*.
3. **Tạo File Source (`.cpp`):**
   - Chuột phải vào mục **Source Files** → **Add** → **New Item...** → chọn **C++ File (.cpp)** → gõ tên `spore_item.cpp` → **Add**. Dòng đầu tiên gõ ngay `#include "spore_item.h"`.
   - Làm tương tự cho `cargo_pod.h`, `cargo_pod.cpp`, và `main.cpp`.
4. **Hai Phím Tắt "Thần Thánh" Khi Code Nhiều File Trên Visual Studio:**
   - **`Ctrl + K`, sau đó nhấn `Ctrl + O` (*Toggle Header / Code File*):** Đang đứng ở `cargo_pod.h` bấm tổ hợp này sẽ nhảy ngay sang `cargo_pod.cpp`, bấm lần nữa nhảy ngược về `cargo_pod.h` trong `0.1` giây!
   - **`F12` (*Go To Definition*) & `Ctrl + F12` (*Go To Declaration*):** Đặt con trỏ chuột vào bất kỳ lời gọi hàm nào trong `main.cpp` và bấm `F12` để bay thẳng tới phần thân cài đặt trong `.cpp`, hoặc bấm `Ctrl + F12` để bay tới bản hợp đồng trong `.h`!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> Trong `node_radar.h`, anh khai báo:
> `bool IsUnderSearchlight(const MyceliumNodeRecord& node, int sweepRange);`
> Trong `node_radar.cpp`, anh viết:
> `bool IsUnderSearchlight(MyceliumNodeRecord& node, int sweepRange) { ... }`
> Và trong `main.cpp` (đã `#include "node_radar.h"`), anh gọi `IsUnderSearchlight(alphaNode, 30);`.
> Khi bấm Build cả project (`main.cpp` + `node_radar.cpp`), chuyện gì xảy ra ở bước **Compile** và chuyện gì xảy ra ở bước **Link**?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> - **Bước Compile:** Cả `main.cpp` lẫn `node_radar.cpp` đều **biên dịch thành công `0` lỗi** ra `main.obj` và `node_radar.obj`! (Vì trình biên dịch nghĩ bản không có `const` trong `node_radar.cpp` chỉ là một hàm nạp chồng mới khác chữ ký).
> - **Bước Link:** **Nổ lỗi `LNK2019` (`undefined reference`)!** Vì `main.obj` đang tìm thân hàm có chữ ký **`const MyceliumNodeRecord&`**, nhưng trong `node_radar.obj` chỉ chứa mã máy của chữ ký **`MyceliumNodeRecord&` (thiếu `const`)**!
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB — DỰ ÁN ĐA FILE C++20 HOÀN CHỈNH (6 FILE ĐÃ KIỂM CHỨNG)

Toàn bộ dự án đa file dưới đây đã được biên dịch tách rời từng Đơn vị dịch (`.o`) với cờ nghiêm ngặt `g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror` và liên kết thành **2 chương trình thực thi độc lập** cùng dùng chung các file đối tượng của kho đồ!

### 18. Kiến Trúc Phụ Thuộc Module Của Dự Án Lab 22

Hãy nhìn cách chúng ta chia trách nhiệm rõ ràng thành **2 mô-đun nghiệp vụ** và **2 điểm vào (`main`) sử dụng lại cùng bộ mô-đun đó**:

```mermaid
flowchart TD
    SI_H["1. spore_item.h (struct SporeItem + 4 hàm xử lý 1 ngăn)"]
    SI_CPP["2. spore_item.cpp (Thân cài đặt của spore_item.h)"]

    CP_H["3. cargo_pod.h (enum class PodOpStatus + struct DuplioCargoPod + 7 hàm khoang)"]
    CP_CPP["4. cargo_pod.cpp (Thân cài đặt của cargo_pod.h)"]

    MAIN_GAME["5. main.cpp (Chương trình A: Trạm Console Tương tác cho Người chơi)"]
    MAIN_TEST["6. test_runner.cpp (Chương trình B: Bộ Chạy Kiểm thử Tự động không cần nhập phím!)"]

    SI_H --> SI_CPP
    SI_H --> CP_H
    CP_H --> CP_CPP
    CP_H --> MAIN_GAME
    SI_H --> MAIN_GAME
    CP_H --> MAIN_TEST
```

*(Chú ý trong sơ đồ: `main.cpp` chủ đích `#include` cả `"cargo_pod.h"` lẫn `"spore_item.h"`, trong khi bản thân `"cargo_pod.h"` đã `#include "spore_item.h"` — nhờ `#pragma once` ở đầu `spore_item.h`, dự án biên dịch sạch bóng không một lỗi định nghĩa lặp!).*

---

### 19. Mã Nguồn Hoàn Chỉnh Của Trọn Bộ 6 File Dự Án

#### File 1/6: `spore_item.h` *(Hợp đồng Mô-đun Vật phẩm Sinh học)*
```cpp
#pragma once

#include <string>

struct SporeItem {
    std::string id{""};
    std::string displayName{""};
    int unitWeight{0};
    int shieldWrapPerUnit{0};
    int quantity{0};
};

// Khai báo hàm (Declarations): Chỉ có chữ ký hợp đồng kết thúc bằng dấu ';'
int CalculateEffectiveUnitWeight(const SporeItem& item);
int CalculateSlotWeight(const SporeItem& item);
bool TryChangeItemQuantity(SporeItem& item, int deltaQty);
std::string FormatSporeItemLine(const SporeItem& item);
```

#### File 2/6: `spore_item.cpp` *(Cài đặt Mô-đun Vật phẩm Sinh học)*
```cpp
#include "spore_item.h"

int CalculateEffectiveUnitWeight(const SporeItem& item) {
    return item.unitWeight + item.shieldWrapPerUnit;
}

int CalculateSlotWeight(const SporeItem& item) {
    if (item.quantity <= 0) {
        return 0;
    }
    return CalculateEffectiveUnitWeight(item) * item.quantity;
}

bool TryChangeItemQuantity(SporeItem& item, int deltaQty) {
    if (deltaQty == 0) {
        return false;
    }
    if (item.quantity + deltaQty < 0) {
        return false;
    }
    item.quantity += deltaQty;
    return true;
}

std::string FormatSporeItemLine(const SporeItem& item) {
    return "[" + item.id + "] " + item.displayName +
           " | (" + std::to_string(item.unitWeight) + "+" +
           std::to_string(item.shieldWrapPerUnit) + ")g x " +
           std::to_string(item.quantity) + " = " +
           std::to_string(CalculateSlotWeight(item)) + "g";
}
```

#### File 3/6: `cargo_pod.h` *(Hợp đồng Mô-đun Khoang Mang Vác `Duplio` — Kết hợp Bài 019 + 020 + 021)*
```cpp
#pragma once

#include <string>
#include <vector>

#include "spore_item.h"

enum class PodOpStatus {
    Success,
    InvalidInput,
    IdNotFound,
    DuplicateId,
    OverCapacity,
    InsufficientStock
};

struct DuplioCargoPod {
    std::string duplioTag{"DUP-22"};
    std::string linkedNode{"NODE-SIGMA"};
    int maxWeightGrams{180};
    std::vector<SporeItem> slots{};
};

// Nhóm hàm chỉ đọc (Read-only Declarations)
int CalculatePodTotalWeight(const DuplioCargoPod& pod);
int FindSlotIndexById(const DuplioCargoPod& pod, const std::string& targetId);
std::string PodOpStatusToText(PodOpStatus status);
void PrintCargoPodReport(const DuplioCargoPod& pod);

// Nhóm hàm giao dịch sửa dữ liệu gốc (Mutating Declarations)
PodOpStatus AddNewSlotToPod(DuplioCargoPod& pod, const SporeItem& newItem);
PodOpStatus AddQuantityById(DuplioCargoPod& pod, const std::string& targetId, int addQty);
PodOpStatus WithdrawQuantityById(DuplioCargoPod& pod, const std::string& targetId, int withdrawQty);
```

#### File 4/6: `cargo_pod.cpp` *(Cài đặt Mô-đun Khoang Mang Vác `Duplio`)*
```cpp
#include "cargo_pod.h"

#include <iostream>

int CalculatePodTotalWeight(const DuplioCargoPod& pod) {
    int total{0};
    for (const auto& item : pod.slots) {
        total += CalculateSlotWeight(item);
    }
    return total;
}

int FindSlotIndexById(const DuplioCargoPod& pod, const std::string& targetId) {
    const int count{static_cast<int>(pod.slots.size())};
    for (int idx{0}; idx < count; ++idx) {
        if (pod.slots[idx].id == targetId) {
            return idx;
        }
    }
    return -1;
}

std::string PodOpStatusToText(PodOpStatus status) {
    switch (status) {
        case PodOpStatus::Success:
            return "Success (Giao dich thanh cong)";
        case PodOpStatus::InvalidInput:
            return "InvalidInput (Tham so dau vao khong hop le)";
        case PodOpStatus::IdNotFound:
            return "IdNotFound (Khong tim thay ID trong khoang)";
        case PodOpStatus::DuplicateId:
            return "DuplicateId (ID da ton tai trong khoang)";
        case PodOpStatus::OverCapacity:
            return "OverCapacity (Vuot qua tai trong toi da)";
        case PodOpStatus::InsufficientStock:
            return "InsufficientStock (Khong du so luong de rut)";
    }
    return "Unknown";
}

void PrintCargoPodReport(const DuplioCargoPod& pod) {
    const int currentW{CalculatePodTotalWeight(pod)};
    std::cout << "\n============================================================\n";
    std::cout << " [KHOANG DA FILE] Ca the: " << pod.duplioTag
              << " | Node: " << pod.linkedNode << "\n";
    std::cout << " Tai trong: " << currentW << " / " << pod.maxWeightGrams
              << " g (Trong: " << (pod.maxWeightGrams - currentW) << " g)\n";
    std::cout << "------------------------------------------------------------\n";

    if (pod.slots.empty()) {
        std::cout << "  (Khoang dang trong rong)\n";
    } else {
        int order{1};
        for (const auto& item : pod.slots) {
            std::cout << "  #" << order << " " << FormatSporeItemLine(item) << "\n";
            ++order;
        }
    }
    std::cout << "============================================================\n";
}

PodOpStatus AddNewSlotToPod(DuplioCargoPod& pod, const SporeItem& newItem) {
    if (newItem.id.empty() || newItem.unitWeight <= 0 ||
        newItem.shieldWrapPerUnit < 0 || newItem.quantity < 0) {
        return PodOpStatus::InvalidInput;
    }
    if (FindSlotIndexById(pod, newItem.id) >= 0) {
        return PodOpStatus::DuplicateId;
    }

    const int addedWeight{CalculateSlotWeight(newItem)};
    if (CalculatePodTotalWeight(pod) + addedWeight > pod.maxWeightGrams) {
        return PodOpStatus::OverCapacity;
    }

    pod.slots.push_back(newItem);
    return PodOpStatus::Success;
}

PodOpStatus AddQuantityById(DuplioCargoPod& pod, const std::string& targetId, int addQty) {
    if (addQty <= 0) {
        return PodOpStatus::InvalidInput;
    }
    const int idx{FindSlotIndexById(pod, targetId)};
    if (idx < 0) {
        return PodOpStatus::IdNotFound;
    }

    const int addedWeight{CalculateEffectiveUnitWeight(pod.slots[idx]) * addQty};
    if (CalculatePodTotalWeight(pod) + addedWeight > pod.maxWeightGrams) {
        return PodOpStatus::OverCapacity;
    }

    TryChangeItemQuantity(pod.slots[idx], addQty);
    return PodOpStatus::Success;
}

PodOpStatus WithdrawQuantityById(DuplioCargoPod& pod, const std::string& targetId, int withdrawQty) {
    if (withdrawQty <= 0) {
        return PodOpStatus::InvalidInput;
    }
    const int idx{FindSlotIndexById(pod, targetId)};
    if (idx < 0) {
        return PodOpStatus::IdNotFound;
    }
    if (!TryChangeItemQuantity(pod.slots[idx], -withdrawQty)) {
        return PodOpStatus::InsufficientStock;
    }
    return PodOpStatus::Success;
}
```

#### File 5/6: `main.cpp` *(Điểm vào Chương trình Tương tác Chính — Hãy nhìn `main.cpp` nay gọn và sạch đến nhường nào!)*
*(Lưu ý: Trong 1 Project Visual Studio tại một thời điểm chỉ để **một** file chứa hàm `int main()`. Anh chạy `main.cpp` làm chương trình chính; còn File 6 `test_runner.cpp` bên dưới là minh họa điểm vào kiểm thử thay thế khi anh muốn chạy test tự động!)*

```cpp
#include <iostream>
#include <limits>
#include <string>

// Chủ đích include CẢ HAI header để kiểm chứng #pragma once chống dán lặp spore_item.h!
#include "cargo_pod.h"
#include "spore_item.h"

bool TryReadIntClean(const std::string& prompt, int& outVal, bool& outEof) {
    std::cout << prompt;
    int temp{0};
    std::cin >> temp;
    if (std::cin.eof()) {
        outEof = true;
        return false;
    }
    outEof = false;
    if (std::cin.fail()) {
        std::cin.clear();
        std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
        return false;
    }
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
    outVal = temp;
    return true;
}

int main() {
    DuplioCargoPod pod{
        .duplioTag = "DUP-22",
        .linkedNode = "NODE-SIGMA",
        .maxWeightGrams = 180,
        .slots = {}
    };

    // Khởi tạo 3 mẫu vật qua hàm giao dịch của module cargo_pod
    AddNewSlotToPod(pod, SporeItem{"theiti_shard", "Manh Vo Theiti", 10, 2, 4});
    AddNewSlotToPod(pod, SporeItem{"mycelium_gel", "Dich Nhay Re", 6, 1, 5});
    AddNewSlotToPod(pod, SporeItem{"invader_lens", "Thau Kinh Den Pha", 18, 2, 2});

    std::cout << "=== LAB 22: PROJECT DA FILE (.H / .CPP) KHOANG DUPLIO ===\n";

    bool running{true};
    while (running) {
        PrintCargoPodReport(pod);
        std::cout << "  [1] Cong them so luong theo ID\n"
                  << "  [2] Dong goi loai mau vat moi\n"
                  << "  [3] Rut/Nop so luong ve Hach Re\n"
                  << "  [0] Dong tram kiem ke\n";

        int choice{0};
        bool eof{false};
        if (!TryReadIntClean("Chon lenh [0-3]: ", choice, eof)) {
            if (eof) {
                std::cout << "\n[EOF] Dong chuong trinh an toan.\n";
                break;
            }
            std::cout << "[Loi nhap] Hay nhap so nguyen [0-3]!\n";
            continue;
        }

        if (choice == 0) {
            std::cout << "[Hoan tat] Chot tai trong " << CalculatePodTotalWeight(pod)
                      << "/" << pod.maxWeightGrams << "g tai " << pod.linkedNode << ".\n";
            running = false;
        } else if (choice == 1) {
            std::cout << "Nhap ID vat pham: ";
            std::string id{""};
            if (!std::getline(std::cin, id)) {
                break;
            }
            int qty{0};
            if (!TryReadIntClean("So luong cong them (> 0): ", qty, eof)) {
                if (eof) {
                    break;
                }
                std::cout << "[Loi] So luong phai la so nguyen!\n";
                continue;
            }
            const PodOpStatus st{AddQuantityById(pod, id, qty)};
            std::cout << ">>> Ket qua: " << PodOpStatusToText(st) << "\n";
        } else if (choice == 2) {
            std::cout << "Nhap ID mau vat moi: ";
            std::string id{""};
            if (!std::getline(std::cin, id)) {
                break;
            }
            std::cout << "Nhap ten hien thi: ";
            std::string name{""};
            if (!std::getline(std::cin, name)) {
                break;
            }
            int unitW{0};
            if (!TryReadIntClean("Khoi luong tinh (>= 1g): ", unitW, eof)) {
                if (eof) {
                    break;
                }
                std::cout << "[Loi] Gia tri khong hop le!\n";
                continue;
            }
            int wrapW{0};
            if (!TryReadIntClean("Mang nhay chan sang (>= 0g): ", wrapW, eof)) {
                if (eof) {
                    break;
                }
                std::cout << "[Loi] Gia tri khong hop le!\n";
                continue;
            }
            int qty{0};
            if (!TryReadIntClean("So luong ban dau (>= 0): ", qty, eof)) {
                if (eof) {
                    break;
                }
                std::cout << "[Loi] Gia tri khong hop le!\n";
                continue;
            }

            const SporeItem candidate{
                .id = id,
                .displayName = (name.empty() ? "Mau Vat Moi" : name),
                .unitWeight = unitW,
                .shieldWrapPerUnit = wrapW,
                .quantity = qty
            };
            const PodOpStatus st{AddNewSlotToPod(pod, candidate)};
            std::cout << ">>> Ket qua: " << PodOpStatusToText(st) << "\n";
        } else if (choice == 3) {
            std::cout << "Nhap ID vat pham can rut: ";
            std::string id{""};
            if (!std::getline(std::cin, id)) {
                break;
            }
            int qty{0};
            if (!TryReadIntClean("So luong can rut (> 0): ", qty, eof)) {
                if (eof) {
                    break;
                }
                std::cout << "[Loi] So luong phai la so nguyen!\n";
                continue;
            }
            const PodOpStatus st{WithdrawQuantityById(pod, id, qty)};
            std::cout << ">>> Ket qua: " << PodOpStatusToText(st) << "\n";
        } else {
            std::cout << "[Canh bao] Ma lenh " << choice << " khong hop le!\n";
        }
    }

    return 0;
}
```

#### File 6/6: `test_runner.cpp` *(Điểm vào thay thế thứ 2: Tái sử dụng nguyên xi `spore_item.o` + `cargo_pod.o` mà không cần sửa 1 chữ của code kho!)*
```cpp
#include <iostream>

#include "cargo_pod.h"

int main() {
    std::cout << "=== LAB 22.1: KIEM CHUNG TAI SU DUNG MODULE KHO TREN FILE MAIN THU 2 ===\n\n";

    DuplioCargoPod testPod{
        .duplioTag = "DUP-TEST",
        .linkedNode = "NODE-LAB",
        .maxWeightGrams = 50,
        .slots = {}
    };

    const PodOpStatus s1{AddNewSlotToPod(testPod, SporeItem{"theiti_core", "Loi Theiti", 12, 3, 2})};
    std::cout << "1. Them theiti_core (30g/50g) : " << PodOpStatusToText(s1) << "\n";

    const PodOpStatus s2{AddNewSlotToPod(testPod, SporeItem{"theiti_core", "Ban Trung", 12, 3, 1})};
    std::cout << "2. Them trung ID theiti_core  : " << PodOpStatusToText(s2) << "\n";

    const PodOpStatus s3{AddQuantityById(testPod, "theiti_core", 2)};
    std::cout << "3. Cong +2 vien (+30g > 20g)  : " << PodOpStatusToText(s3) << "\n";

    const PodOpStatus s4{WithdrawQuantityById(testPod, "theiti_core", 1)};
    std::cout << "4. Rut 1 vien ve Hach Re      : " << PodOpStatusToText(s4)
              << " | Tai trong con: " << CalculatePodTotalWeight(testPod) << "g\n";

    return 0;
}
```

---

### 20. Lệnh Build Kiểm Chứng Tách Rời Từng Đơn Vị Dịch & Kết Quả Thực Tế

Trên dòng lệnh (hoặc bên dưới hậu trường của Visual Studio), chúng ta kiểm chứng trọn vẹn quy trình **Biên dịch từng `.cpp` sang `.o` (`-c` = *compile only, do not link*) rồi mới Link** như sau:

```bash
# Bước 1: Biên dịch độc lập từng Đơn vị dịch ra file đối tượng .o (0 lỗi, 0 cảnh báo!)
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -c spore_item.cpp -o spore_item.o
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -c cargo_pod.cpp  -o cargo_pod.o
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -c main.cpp       -o main.o
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -c test_runner.cpp -o test_runner.o

# Bước 2A: Link bộ máy kho (.o) với giao diện tương tác main.o -> Chương trình Game
g++ spore_item.o cargo_pod.o main.o -o poa22_main

# Bước 2B: TÁI SỬ DỤNG chính 2 file spore_item.o & cargo_pod.o link với test_runner.o -> Chương trình Test!
g++ spore_item.o cargo_pod.o test_runner.o -o poa22_test_runner
```

*(Chú ý cực quan trọng: Nếu anh nhét cả `main.o` VÀ `test_runner.o` vào chung một lệnh Link duy nhất, điều gì sẽ xảy ra? Linker sẽ báo ngay **`multiple definition of 'main'` (`LNK2005`)** vì cả hai file đều định nghĩa hàm `int main()`! Một chương trình thực thi `.exe` chỉ có đúng 1 hàm `main()` duy nhất!).*

#### Kết quả chạy thực tế của `poa22_test_runner`
```text
=== LAB 22.1: KIEM CHUNG TAI SU DUNG MODULE KHO TREN FILE MAIN THU 2 ===

1. Them theiti_core (30g/50g) : Success (Giao dich thanh cong)
2. Them trung ID theiti_core  : DuplicateId (ID da ton tai trong khoang)
3. Cong +2 vien (+30g > 20g)  : OverCapacity (Vuot qua tai trong toi da)
4. Rut 1 vien ve Hach Re      : Success (Giao dich thanh cong) | Tai trong con: 15g
```

---

### 21. Workflow Phối Hợp Cùng AI Ở Bài 022: Dựng Khung Đa File Không Loạn Phụ Thuộc

Khi dự án bắt đầu tách nhiều file, nếu để AI tự ý tách file mà không chốt sơ đồ phụ thuộc trước, AI rất hay tạo ra **Vòng lặp `#include` chéo** (`a.h` include `b.h` rồi `b.h` lại include `a.h`!) hoặc quên `#pragma once`.

**Quy trình 3 bước làm chủ AI khi tách `.h` / `.cpp`:**
1. **Chốt chiều mũi tên phụ thuộc 1 chiều từ thấp lên cao:** Cấp dữ liệu cơ bản (`spore_item.h`) đứng dưới đáy, không `#include` ai trong dự án; cấp chứa (`cargo_pod.h`) `#include "spore_item.h"`; cấp điều phối (`main.cpp`) đứng trên đỉnh `#include "cargo_pod.h"`. **Mũi tên không bao giờ chỉ ngược từ đáy lên đỉnh!**
2. **Yêu cầu AI xuất từng file kèm nhãn đường dẫn rõ ràng** và tuân thủ 3 luật: dòng 1 mọi `.h` là `#pragma once`, không `using namespace std;`, dòng 1 mọi `.cpp` là `#include` lại chính `.h` của nó.
3. **Kiểm tra khớp chữ ký:** Sau khi lưu các file xuống ổ đĩa và bấm Build, nếu gặp `LNK2019` thì đối chiếu từng chữ `const` và `&` giữa dòng khai báo ở `.h` với dòng định nghĩa ở `.cpp`.

---

# CHẶNG 6 — PHẦN VI. HỆ THỐNG 8 BÀI TẬP THỰC HÀNH TỰ LUYỆN (CÓ ĐÁP ÁN ĐỐI CHIẾU)

### Bài A. Phân Vai Chuẩn Xác Giữa `.h` và `.cpp`
Anh đang tách mô-đun Đèn pha Tuần tra của `Invader` thành cặp file `searchlight.h` và `searchlight.cpp`.
Hãy chỉ định từng mục trong **8 mục** dưới đây phải đặt vào **`searchlight.h`**, đặt vào **`searchlight.cpp`**, hay **TUYỆT ĐỐI CẤM VIẾT**:
1. `#pragma once`
2. `using namespace std;` (đặt ở ngoài cùng file `searchlight.h`)
3. `enum class LightAlert { Off, Sweeping, LockedOn };`
4. `struct InvaderSearchlight { std::string towerId{""}; LightAlert alert{LightAlert::Off}; int rangeMeters{30}; };`
5. `bool TryLockOnDuplio(InvaderSearchlight& light, int distanceMeters);` *(chỉ có dấu `;`)*
6. Phần thân cài đặt `bool TryLockOnDuplio(InvaderSearchlight& light, int distanceMeters) { ... }`
7. `#include "searchlight.cpp"` (viết ở đầu `main.cpp`)
8. `#include <iostream>` *(biết rằng không có hàm nào trong `searchlight.h` nhận tham số stream, chỉ có 1 hàm trong `searchlight.cpp` dùng `std::cout`)*

---

### Bài B. Bác Sĩ Chẩn Đoán Build — Đọc 4 Thông Báo Lỗi Thật Chỉ Đúng Nguyên Nhân!
Không cần chạy máy, hãy đọc 4 dòng báo lỗi dưới đây, phân loại xem nó là **Lỗi Tiền xử lý**, **Lỗi Biên dịch**, hay **Lỗi Liên kết (Linker)**, và nêu chính xác nguyên nhân gốc + cách sửa:

1. `cargo_pod.h(4): fatal error C1083: Cannot open include file: 'spore_itme.h': No such file or directory`
2. `spore_item.h(5): error C2011: 'SporeItem': 'struct' type redefinition` *(xuất hiện khi đang biên dịch `main.cpp`)*
3. `main.obj : error LNK2019: unresolved external symbol "enum PodOpStatus __cdecl WithdrawQuantityById(struct DuplioCargoPod &,class std::basic_string<char> const &,int)" referenced in function main`
4. `cargo_pod.obj : error LNK2005: "int __cdecl CalculateSlotWeight(struct SporeItem const &)" already defined in spore_item.obj`

---

### Bài C. Tinh Mắt Bắt "Lỗi Lệch Chữ Ký Ngầm" Giữa `.h` và `.cpp`
Một bạn học tách Máy trạng thái Bài 020 thành 3 file dưới đây. Khi bấm Build, cả `expedition.cpp` lẫn `main.cpp` đều biên dịch qua giai đoạn Compiler ngon lành, nhưng đến bước Linker lại nổ lỗi **`LNK2019 / undefined reference`** ở cả 2 hàm! Hãy soi từng ký tự để chỉ ra **2 điểm lệch chữ ký** giữa `expedition.h` và `expedition.cpp`:

```cpp
// --- File: expedition.h ---
#pragma once
#include <string>

enum class RunPhase { Preparing, Exploring, Finished };

struct RunSession {
    std::string duplioId{"DUP-01"};
    RunPhase phase{RunPhase::Preparing};
    int hp{40};
};

std::string PhaseToText(RunPhase phase);
bool TryStartExploring(RunSession& session, const std::string& nodeName);
```

```cpp
// --- File: expedition.cpp ---
#include "expedition.h"

std::string PhaseToText(int phase) { // <-- Soi kỹ hàm 1!
    if (phase == 0) { return "Preparing"; }
    return "Other";
}

bool TryStartExploring(RunSession& session, std::string& nodeName) { // <-- Soi kỹ hàm 2!
    if (session.phase != RunPhase::Preparing || session.hp < 20 || nodeName.empty()) {
        return false;
    }
    session.phase = RunPhase::Exploring;
    return true;
}
```

---

### Bài D. Tư Duy Kiến Trúc: Vì Sao "Vòng Lặp `#include` Chéo (*Circular Include*)" Lại Làm Nổ Tung Cả `#pragma once`?
Giả sử anh tạo 2 file header ôm chéo nhau:
- Trong **`duplio.h`**: dòng 1 có `#pragma once`, dòng 2 viết **`#include "mycelium_node.h"`**, dòng 4 định nghĩa `struct Duplio { MyceliumNode homeNode; };`.
- Trong **`mycelium_node.h`**: dòng 1 cũng có `#pragma once`, dòng 2 lại viết ngược **`#include "duplio.h"`**, dòng 4 định nghĩa `struct MyceliumNode { Duplio guard; };`.

Hãy lần theo từng bước chân của **Bộ tiền xử lý (*Preprocessor*)** khi `main.cpp` viết `#include "duplio.h"` để giải thích:
1. Vì sao `#pragma once` chặn được vòng lặp treo vô hạn của Preprocessor, **nhưng trình biên dịch vẫn báo lỗi kiểu dữ liệu chưa được khai báo** (hoặc kích thước đệ quy vô tận)?
2. Theo tư duy mô hình hóa dữ liệu ở Bài 019, thay vì nhét nguyên cả biến `struct MyceliumNode` vào trong `Duplio` và ngược lại, ở giai đoạn hiện tại ta nên lưu thông tin liên kết giữa chúng bằng gì (ví dụ mã định danh `std::string homeNodeCode{"NODE-ALPHA"};`) để cắt đứt hoàn toàn phụ thuộc vòng tròn?

---

### Bài E. AI Code Review — Bắt 5 Lỗi Tổ Chức Đa File Trong Code Do AI Viết Ấu
Hãy đóng vai **Tech Lead**, chỉ ra trọn bộ **5 lỗi kiến trúc & biên dịch/liên kết** trong 2 file dưới đây và mô tả cách tách lại thành 3 file (`mycelium_node.h`, `mycelium_node.cpp`, `main.cpp`) sạch chuẩn C++20:

```cpp
// --- File: mycelium_node.h ---
// (AI quên dòng đầu tiên ở đây! -> Lỗi 1)
#include <iostream>
#include <string>
using namespace std; // <-- Lỗi 2!

int gTotalNodesCreated{0}; // <-- Lỗi 3: Biến toàn cục định nghĩa ngay trong .h!

struct MyceliumNode {
    string code{"NODE-01"};
    int radius{15};
};

// <-- Lỗi 4: Định nghĩa luôn thân hàm thường ngay trong .h!
void BoostNodeRadius(MyceliumNode& node, int add) {
    if (add > 0) {
        node.radius += add;
    }
}
```

```cpp
// --- File: main.cpp ---
#include "mycelium_node.h"
#include "extra_helper.cpp" // <-- Lỗi 5: Include thẳng một file .cpp!

int main() {
    MyceliumNode alpha{};
    BoostNodeRadius(alpha, 10);
    return 0;
}
```

---

### Bài F. Thực Hành Trực Tiếp Trên Visual Studio 2022: Diễn Tập Bắt Sống Lỗi `LNK2019` & `LNK2005`
1. Tạo một Solution mới trên Visual Studio 2022 với 5 file của **Lab 22** (`spore_item.h`, `spore_item.cpp`, `cargo_pod.h`, `cargo_pod.cpp`, `main.cpp`) và bấm `Build` xác nhận `1 succeeded, 0 failed`.
2. Tập bấm phím tắt **`Ctrl + K, Ctrl + O`** nhảy từ `cargo_pod.h` sang `cargo_pod.cpp`, đặt con trỏ vào lời gọi `FormatSporeItemLine(item)` rồi bấm **`F12`** để thấy Visual Studio bay xuyên sang `spore_item.cpp`!
3. **Diễn tập lỗi 1:** Tạm thời bôi đen comment (`/* ... */`) phần thân hàm `WithdrawQuantityById` trong `cargo_pod.cpp`, bấm Build để nhìn tận mắt mã **`LNK2019`** trên máy anh, rồi bỏ comment build xanh trở lại.
4. **Diễn tập lỗi 2:** Thử copy nguyên thân hàm `CalculateSlotWeight` từ `spore_item.cpp` dán thêm vào cuối `spore_item.h` (vẫn giữ `#pragma once`!), bấm Build để chứng kiến tận mắt mã **`LNK2005`** chứng minh `#pragma once` không ngăn được lỗi định nghĩa thân hàm trong `.h`, sau đó hoàn tác sạch sẽ!

---

### Bài G. Mở Rộng Dự Án Lên 3 Mô-đun: Tách Thêm `mycelium_vault.h` & `mycelium_vault.cpp`
Từ nền dự án 5 file của Lab 22, hãy tự tay thiết kế thêm cặp file thứ ba:
- **`mycelium_vault.h`:** Có `#pragma once`, `#include <string>`, `#include "cargo_pod.h"`; định nghĩa `struct MyceliumNodeVault { std::string nodeCode{"NODE-SIGMA"}; int storedBiomass{0}; int storedTheiti{0}; };` và khai báo chữ ký hàm:
  `PodOpStatus TransferPodItemToVault(DuplioCargoPod& pod, MyceliumNodeVault& vault, const std::string& targetId, int qty);`
- **`mycelium_vault.cpp`:** `#include "mycelium_vault.h"` ở dòng đầu tiên, cài đặt thân hàm gọi `WithdrawQuantityById(pod, targetId, qty)`: nếu kết quả khác `PodOpStatus::Success` thì trả nguyên mã lỗi đó về (kho `vault` không đổi!); nếu bằng `PodOpStatus::Success` thì cộng `qty` vào `vault.storedTheiti` (nếu `targetId == "theiti_shard"`) hoặc cộng sinh khối vào `vault.storedBiomass` rồi trả `PodOpStatus::Success`!

---

### Bài H. Câu Hỏi Tư Duy Sâu — Mở Đường Trực Tiếp Sang Bài 023 (`Log và kiểm tra luật bằng ca thử`)
Nhìn lại File 6/6 (`test_runner.cpp`) ở Chặng 5:
Nhờ tách `spore_item` và `cargo_pod` ra khỏi `main.cpp`, lần đầu tiên anh có thể viết một file `test_runner.cpp` nạp thẳng các tình huống hóc búa (thêm trùng ID, cộng lố sức chứa 50g, rút hàng về Hạch Rễ) chạy vèo trong `0.01` giây mà không cần gõ phím menu thủ công!
Thế nhưng trong `test_runner.cpp` ở Chặng 5, chúng ta vẫn phải **đọc dòng chữ in trên màn hình bằng mắt người** xem nó in `"OverCapacity"` hay `"Success"`.
- Chuyện gì xảy ra nếu sau này có `30` ca kiểm thử mà mắt người đọc lướt qua bị sót 1 dòng sai?
- Nếu C++ cung cấp công cụ để máy **tự động đối chiếu kết quả thực tế với kết quả mong đợi**, ghi **Log đầu vào/trạng thái** rõ ràng, và dùng **`assert`** bắt đứng các điều kiện lập trình bất biến bị vi phạm ngay tại dòng gây lỗi, thì việc bảo vệ chất lượng cho **Thành tựu 3 (Bài 024)** sẽ nhàn và chắc chắn đến mức nào? *(Hẹn gặp anh ngay tại **Bài 023** tiếp theo!).*

---

<details>
<summary>🔑 Mở Gợi ý & Đáp án đối chiếu toàn bộ Bài A → Bài H (Chỉ mở sau khi anh đã tự suy luận!)</summary>

#### Đáp án Bài A (Phân vai `.h` vs `.cpp`)
1. `#pragma once` → Đặt ở **dòng 1 của `searchlight.h`**.
2. `using namespace std;` trong `.h` → **TUYỆT ĐỐI CẤM VIẾT!** (Viết đầy đủ `std::string`).
3. `enum class LightAlert { ... };` → Đặt trong **`searchlight.h`**.
4. `struct InvaderSearchlight { ... };` → Đặt trong **`searchlight.h`** (nhớ `#include <string>` ở trên).
5. Dòng khai báo `bool TryLockOnDuplio(...);` → Đặt trong **`searchlight.h`**.
6. Phần thân `{ ... }` của `TryLockOnDuplio` → Đặt trong **`searchlight.cpp`**.
7. `#include "searchlight.cpp"` → **TUYỆT ĐỐI CẤM VIẾT!** (`main.cpp` chỉ `#include "searchlight.h"`).
8. `#include <iostream>` chỉ phục vụ thân hàm in log → Chỉ đặt trong **`searchlight.cpp`**, không nhồi vào `searchlight.h`!

#### Đáp án Bài B (Chẩn đoán 4 thông báo lỗi thật)
1. **`C1083` (Lỗi Tiền xử lý — Preprocessor):** Gõ sai chính tả tên file `'spore_itme.h'` thay vì `'spore_item.h'` ở dòng 4 của `cargo_pod.h`! Sửa lại đúng tên file.
2. **`C2011` (Lỗi Biên dịch — Compiler):** `struct SporeItem` bị dán lặp 2 lần vào đơn vị dịch `main.cpp` do thiếu dòng **`#pragma once`** ở đầu file `spore_item.h`! Thêm `#pragma once` lên dòng 1 của `spore_item.h`.
3. **`LNK2019` (Lỗi Liên kết — Linker Thiếu định nghĩa):** `main()` gọi `WithdrawQuantityById` nhưng Linker không tìm thấy thân hàm khớp chữ ký! Kiểm tra 3 chỗ: đã viết thân hàm trong `cargo_pod.cpp` chưa, chữ ký trong `cargo_pod.cpp` có khớp y hệt `const std::string&` không, và `cargo_pod.cpp` đã được thêm vào danh sách build chưa.
4. **`LNK2005` (Lỗi Liên kết — Linker Trùng định nghĩa / Vi phạm ODR):** Thân hàm `CalculateSlotWeight` xuất hiện ở cả `spore_item.obj` lẫn `cargo_pod.obj` (do viết thân hàm ngay trong `spore_item.h` hoặc `cargo_pod.cpp` lỡ `#include "spore_item.cpp"`). Đảm bảo thân hàm chỉ nằm duy nhất trong `spore_item.cpp`!

#### Đáp án Bài C (2 Điểm Lệch Chữ Ký Ngầm Gây `LNK2019`)
1. **Hàm 1 (`PhaseToText`):** Trong `expedition.h` tham số là kiểu liệt kê **`RunPhase phase`**, nhưng trong `expedition.cpp` lại viết thành **`int phase`**!
2. **Hàm 2 (`TryStartExploring`):** Trong `expedition.h` tham số thứ hai là **`const std::string& nodeName`** (có `const`), nhưng trong `expedition.cpp` lại bỏ mất chữ `const` thành **`std::string& nodeName`**!
*(Chỉ cần sửa chữ ký ở `expedition.cpp` khớp từng chữ với `expedition.h` là Linker nối thành công ngay!).*

#### Đáp án Bài D (Giải mã Vòng lặp `#include` Chéo)
1. **Bước chân của Preprocessor:** `main.cpp` mở `duplio.h` (đánh dấu `duplio.h` đã qua `#pragma once`). Ngay dòng 2 của `duplio.h` (trước khi kịp định nghĩa `struct Duplio`!), nó nhảy sang mở `mycelium_node.h` (đánh dấu `mycelium_node.h` đã qua `#pragma once`). Dòng 2 của `mycelium_node.h` đòi `#include "duplio.h"` — vì `duplio.h` đã được đánh dấu `#pragma once` rồi nên bị bỏ qua! Thế là Preprocessor đi tiếp xuống dòng 4 của `mycelium_node.h` thấy `struct MyceliumNode { Duplio guard; };` trong khi `struct Duplio` **vẫn nằm tít ở phía dưới chưa hề được định nghĩa** → Lỗi biên dịch `unknown type name 'Duplio'`! (Hơn nữa về mặt vật lý bộ nhớ, A chứa nguyên B bên trong mà B lại chứa nguyên A bên trong sẽ tạo kích thước vô hạn!).
2. **Cách tháo gỡ chuẩn mô hình dữ liệu giai đoạn hiện tại:** Tách thứ bậc phụ thuộc 1 chiều và liên kết qua **mã định danh (`std::string homeNodeCode{"NODE-ALPHA"};`)**! `Duplio` chỉ lưu mã `homeNodeCode` của Hạch Rễ mà không cần `#include "mycelium_node.h"`, cắt đứt hoàn toàn vòng tròn phụ thuộc! *(Sau này học tới Con trỏ ở Bài 028, anh sẽ biết thêm kỹ thuật Khai báo trước — Forward Declaration `struct MyceliumNode;` cho con trỏ).*

#### Đáp án Bài E (AI Code Review — 5 Lỗi & Bản Tách Sạch)
- **5 lỗi:** `(1)` Thiếu `#pragma once` đầu `mycelium_node.h`; `(2)` Viết `using namespace std;` trong file `.h` gây ô nhiễm không gian tên toàn cục; `(3)` Định nghĩa biến toàn cục `int gTotalNodesCreated{0};` trong `.h` (sẽ nổ `LNK2005` ngay khi có file `.cpp` thứ hai `#include` nó!); `(4)` Viết luôn thân hàm thường `BoostNodeRadius` trong `.h` (cũng nổ `LNK2005` khi có từ 2 file `.cpp`!); `(5)` `main.cpp` viết `#include "extra_helper.cpp"` (include file `.cpp` thay vì `.h`).
- **Cách tách chuẩn:**
  - `mycelium_node.h`: `#pragma once`, `#include <string>`, định nghĩa `struct MyceliumNode` dùng `std::string`, và dòng khai báo `void BoostNodeRadius(MyceliumNode& node, int add);` (bỏ biến toàn cục thừa).
  - `mycelium_node.cpp`: `#include "mycelium_node.h"`, viết thân hàm `BoostNodeRadius`.
  - `main.cpp`: `#include "mycelium_node.h"` và `#include "extra_helper.h"` (biên dịch `main.cpp`, `mycelium_node.cpp`, `extra_helper.cpp` cùng nhau).

#### Đáp án Bài G (`mycelium_vault.h` & `mycelium_vault.cpp`)
```cpp
// --- File: mycelium_vault.h ---
#pragma once

#include <string>

#include "cargo_pod.h"

struct MyceliumNodeVault {
    std::string nodeCode{"NODE-SIGMA"};
    int storedBiomass{0};
    int storedTheiti{0};
};

PodOpStatus TransferPodItemToVault(
    DuplioCargoPod& pod,
    MyceliumNodeVault& vault,
    const std::string& targetId,
    int qty);
```
```cpp
// --- File: mycelium_vault.cpp ---
#include "mycelium_vault.h"

PodOpStatus TransferPodItemToVault(
    DuplioCargoPod& pod,
    MyceliumNodeVault& vault,
    const std::string& targetId,
    int qty) {
    const int idx{FindSlotIndexById(pod, targetId)};
    if (idx < 0) {
        return PodOpStatus::IdNotFound;
    }
    const int itemUnitW{pod.slots[idx].unitWeight};

    const PodOpStatus withdrawStatus{WithdrawQuantityById(pod, targetId, qty)};
    if (withdrawStatus != PodOpStatus::Success) {
        return withdrawStatus; // Giao dịch bị từ chối -> vault giữ nguyên 100%!
    }

    if (targetId == "theiti_shard") {
        vault.storedTheiti += qty;
    } else {
        vault.storedBiomass += (qty * itemUnitW);
    }
    return PodOpStatus::Success;
}
```

#### Đáp án Bài H (Cầu nối sang Bài 023: `Log và kiểm tra luật bằng ca thử`)
Tách được `test_runner.cpp` độc lập ở Bài 022 chính là bệ phóng hoàn hảo: sang **Bài 023**, ta sẽ trang bị cho `test_runner.cpp` bảng ca thử có **Đầu vào — Kết quả mong đợi — Kết quả thực tế — Kết luận `[PASS]/[FAIL]`**, kết hợp với `assert` để bảo vệ các tiền điều kiện lập trình nội bộ và kỹ thuật ghi Log truy vết nhanh mọi sai lệch trước khi đóng gói **Thành tựu 3 (Bài 024)**!
</details>

---

## PHẦN VII. TỔNG KẾT 6 NGUYÊN LÝ CỐT LÕI & CHECKLIST HOÀN THÀNH BÀI 022

### Sáu nguyên lý cốt lõi cần khắc sâu
1. **Trình biên dịch dịch độc lập từng Đơn vị dịch (`.cpp` → `.obj`), sau đó Linker mới ghép các `.obj` thành `.exe`:** `#include` chỉ là thao tác cắt dán văn bản của Bộ tiền xử lý trước khi dịch.
2. **Phân vai rạch ròi theo Quy tắc Một Định Nghĩa (*ODR*):** File `.h` chứa `#pragma once`, định nghĩa kiểu (`struct`, `enum class`) và **khai báo chữ ký hàm (`;`)**; file `.cpp` chứa **định nghĩa thân hàm (`{ ... }`)** đúng 1 lần duy nhất.
3. **`#pragma once` chống dán lặp kiểu trong CÙNG 1 file `.cpp`, nhưng KHÔNG ngăn được lỗi Linker `LNK2005` nếu viết thân hàm thường trong `.h`:** đừng bao giờ ỷ có `#pragma once` mà nhét thân hàm thường hay biến toàn cục thường vào `.h`!
4. **Ba kỷ luật vệ sinh Header:** dòng 1 của `x.cpp` luôn là `#include "x.h"` để kiểm chứng tính tự lập; cấm tuyệt đối `using namespace std;` trong `.h`; và cấm tuyệt đối `#include` một file `.cpp`.
5. **Đọc mã lỗi biết ngay vị trí sửa:** lỗi `Cxxxx` (hoặc `error:` lúc `-c`) là lỗi cú pháp/kiểu trong 1 file `.cpp`; lỗi `LNK2019` (`undefined reference`) là thiếu thân hàm, lệch chữ ký `.h`/`.cpp` hoặc quên đưa `.cpp` vào danh sách build; lỗi `LNK2005` (`multiple definition`) là bị trùng thân hàm/biến ở từ 2 file `.obj` trở lên.
6. **Thiết kế phụ thuộc 1 chiều từ đáy lên đỉnh** (`spore_item` ← `cargo_pod` ← `main`) để không bao giờ rơi vào bẫy vòng lặp `#include` chéo.

### Checklist tự rà soát trước khi bước sang Bài 023 (`Log và kiểm tra luật bằng ca thử`)
- [ ] Tự tách được `struct` vật phẩm và các hàm kho đồ ra cặp file `.h` / `.cpp` riêng khỏi `main.cpp` và build chạy thành công từ các file đã lưu trên đĩa.
- [ ] Chỉ ra được chính xác nơi **khai báo** và nơi **định nghĩa** của bất kỳ hàm nào trong project nhiều file.
- [ ] Tự tay chẩn đoán và sửa được ít nhất một lỗi `#include` (như thiếu `#pragma once` / sai tên file) và một lỗi liên kết (`LNK2019` hoặc `LNK2005`).
- [ ] Nắm vững quy tắc không đặt `using namespace std;` và không đặt thân hàm thường vào file `.h`.
- [ ] Hoàn thành tự suy luận và đối chiếu các bài tập ở Phần VI.
