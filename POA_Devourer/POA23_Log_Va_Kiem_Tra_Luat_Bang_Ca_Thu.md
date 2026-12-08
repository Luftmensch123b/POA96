# PATH OF AWAKENING — BÀI 023: LOG VÀ KIỂM TRA LUẬT BẰNG CA THỬ
**Nhật ký Chẩn đoán Có Cấu trúc · `assert` (`<cassert>`) vs Kiểm Lỗi Đầu Vào Người Dùng · Thiết kế Bảng Ca Thử (*Test Matrix*) · Săn Bug Bằng Giả Thuyết & Debugger (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Phần 03 — Danh sách và mô hình dữ liệu (*Nền dùng được — Bước đệm sát nút trước Thành tựu 3*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:** Bài 002 (build thành công chưa chứng minh luật đúng), Bài 007 & 009 (kiểm ngưỡng sát biên `<`, `<=`, `>`, `>=`), Bài 015 (Visual Studio Debugger, Breakpoint `F9`, `F10`/`F11`), Bài 019 (`struct`), Bài 020 (`enum class`), Bài 021 (`T&` và `const T&`), Bài 022 (project nhiều file `.h` / `.cpp`).
- **Đích cần đạt của Bài 023:**
  1. Thiết kế được **Log chẩn đoán có cấu trúc** (ghi rõ đầu vào, trạng thái trước, quyết định rẽ nhánh và trạng thái sau) có công tắc bật/tắt sạch gọn thay cho kiểu in mù quáng `"here 1"`.
  2. Hiểu thấu cơ chế của **`assert(...)`** dưới hai chế độ **Debug** và **Release (`NDEBUG`)**; phân biệt rạch ròi giữa **`assert` cho bất biến lập trình nội bộ** với **`if` kiểm lỗi đầu vào người dùng**, và tránh tuyệt đối bẫy đặt lệnh sửa dữ liệu bên trong `assert`.
  3. Lập được **Bảng Ca Thử (*Test Case Matrix*)** phủ kín cả **ca thường** lẫn **4 nhóm ca biên** (kho rỗng, sát ngưỡng sức chứa, vượt ngưỡng 1 đơn vị, đầu vào âm/rỗng/trùng ID) với kết quả mong đợi dự đoán trước khi chạy.
  4. Áp dụng quy trình **Săn bug theo giả thuyết (*Hypothesis-Driven Debugging*)**: kết hợp Cảnh báo trình biên dịch (`/W4` / `-Wall -Wextra`), Log và Breakpoint để chỉ rõ nguyên nhân gốc **trước và sau một bản sửa**.

> [!TIP]
> **Nhịp tự học gợi ý (Chia 6 Chặng × 15–25 phút):**
> Ở Bài 022, anh đã biết tách bộ máy kho `cargo_pod` ra khỏi `main.cpp`. Bài 023 hôm nay trao cho anh bộ công cụ kiểm định chất lượng của một kỹ sư phần mềm chuyên nghiệp: biến cảm giác *"Hình như code chạy đúng rồi..."* thành bằng chứng thép **`"12/12 ca thường và ca biên tự động PASS 100% ở cả bản Debug lẫn bản Release!"`** trước khi bước vào **Thành tựu 3 (Bài 024)**!

---

## Bản đồ 6 Chặng Tự Học — Bài 023

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :--- | :--- |
| **Chặng 1** | **Phần I** | Log chẩn đoán có cấu trúc vs in rác, `std::cout` vs `std::cerr`, công tắc bật/tắt Log & bật tối đa Compiler Warnings | `01 – 05` | ~20 phút |
| **Chặng 2** | **Phần II** | Giải phẫu `assert` (`Debug` vs `Release NDEBUG`), ranh giới sống còn giữa `assert` và kiểm lỗi người dùng & `[[maybe_unused]]` | `06 – 09` | ~20 phút |
| **Chặng 3** | **Phần III** | 5 nhóm Ca Thử bắt buộc, mô hình *Arrange–Act–Assert* (cùng bẫy thứ tự đánh giá đối số C++) & Quy trình 4 bước săn bug | `10 – 13` | ~20 phút |
| **Chặng 4** | **Phần IV** | Hồ sơ điều tra thực tế: Dự đoán, bật Log & Debugger vạch mặt 2 con bug sát biên **trước và sau bản sửa** | `14 – 17` | ~15 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** 2 chương trình C++20 hoàn chỉnh (Soi Log Trước/Sau & Bộ Test Đa File 12 Ca Thử chạy sạch cả Debug/Release) | `18 – 21` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Hệ thống 8 bài tập phân định `assert`, bắt bug rút số âm, AI Test Review, diễn tập Visual Studio (có đáp án ẩn) & Checklist | `Bài A – H` | ~25 phút |

---

# CHẶNG 1 — PHẦN I. LOG CHẨN ĐOÁN CÓ CẤU TRÚC & BẬT CẢNH BÁO TRÌNH BIÊN DỊCH

### 01. Vì Sao "Build Xanh `0` Lỗi" Và Những Dòng In `"here 1"` Không Đủ Cứu Dự Án Game?

Ngay từ **Bài 002**, chúng ta đã chốt một chân lý nền tảng: *Trình biên dịch báo `Build succeeded` chỉ chứng minh code của anh đúng ngữ pháp C++, hoàn toàn chưa chứng minh quy tắc gameplay của anh đúng!*
- Nếu anh viết nhầm dấu `>` thành `>=` khiến khoang `100g` của `Duplio` chỉ chứa được tối đa `99g`, trình biên dịch vẫn vỗ tay biên dịch xanh mượt.
- Nếu anh viết phép trừ rút đồ `quantity -= withdrawQty` mà quên chặn `withdrawQty < 0`, người chơi nhập `-50` sẽ biến phép trừ `- (-50)` thành **hack cộng thêm `+50` viên `Theiti` từ hư không**, trình biên dịch cũng chẳng hề báo lỗi cú pháp!

Khi gặp những lỗi hành vi (*logic bugs*) như vậy, phản xạ bản năng của người mới là rải khắp code những dòng in vô nghĩa kiểu:
```cpp
// ❌ KIỂU LOG MÙ QUÁNG: Rác màn hình nhưng không trả lời được TẠI SAO sai!
std::cout << "vao ham add\n";
std::cout << w << "\n";
std::cout << "here 2\n";
```
Nhìn màn hình hiện ra `vao ham add`, `80`, `here 2`, anh vẫn không biết hàm đang xử lý vật phẩm ID nào, người gọi truyền số lượng bao nhiêu, giới hạn trần là bao nhiêu và vì sao nhánh `if` lại rẽ sang đường đó!

---

### 02. Bốn Mảnh Ghép Của Một Dòng Log Chẩn Đoán Có Cấu Trúc (*Structured Trace Log*)

Một dòng Log kỹ thuật đáng giá phải đọc lên như **hộp đen máy bay**: chỉ nhìn 1–2 dòng là tái hiện được toàn bộ trạng thái quyết định tại khoảnh khắc đó mà chưa cần mở lại code đoán mò!

Mỗi bản ghi Log ở đầu và các ngã rẽ quan trọng của hàm nên hội tụ **4 mảnh thông tin**:
1. **Nhãn định danh nguồn phát (`[TRACE][TênMôĐun::TênHàm]`):** Cho biết dòng log này phát ra từ thực thể nào, hàm nào.
2. **Đầu vào nhận được (*Inputs*):** Các tham số vừa truyền vào (`id='theiti_shard', addQty=2`).
3. **Trạng thái đối chiếu trước khi quyết định (*State Snapshot*):** Các biến tham gia vào biểu thức điều kiện (`currentW=80, addedW=20, maxW=100`).
4. **Kết luận / Trạng thái sau (*Outcome*):** Hàm quyết định chấp nhận hay từ chối vì mã lý do nào (`-> Success, newTotalW=100g` hoặc `-> Reject OverCapacity`).

Hãy so sánh trực tiếp độ sáng rõ:
```text
❌ Log mù quáng : here 2 | 80
✅ Log cấu trúc : [LOG][DUP-23::AddQuantity] id='theiti_shard', addQty=2 | currentW=80, addedW=30, max=100 -> Tu choi OverCapacity (110g > 100g)
```
Chỉ nhìn dòng thứ hai trong `2` giây, anh thấy ngay lập tức vì sao giao dịch bị từ chối (`80 + 30 = 110g > 100g`)!

---

### 03. Phân Biệt Hai Luồng Xuất Chuẩn: `std::cout` vs `std::cerr`

Trong thư viện `<iostream>`, bên cạnh `std::cout` quen thuộc, C++ còn cung cấp **`std::cerr`** (*standard character error stream* — luồng xuất lỗi/chẩn đoán chuẩn):

| Đặc điểm cơ chế | `std::cout` (Luồng xuất tiêu chuẩn) | `std::cerr` (Luồng báo lỗi / chẩn đoán) |
| :--- | :--- | :--- |
| **Mục đích thiết kế** | Hiển thị giao diện HUD, bảng kho, lời thoại và kết quả chính thức cho người dùng. | Xuất cảnh báo lỗi hệ thống, nhật ký debug khẩn cấp. |
| **Cơ chế Bộ đệm (*Buffering*)** | **Có gom bộ đệm (*Buffered*)**: Đôi khi gom chữ trong RAM chờ đủ khối hoặc gặp flush mới đẩy ra màn hình để tối ưu tốc độ. | **Xuất tức thì (*Unbuffered*)**: Gõ ký tự nào là bắn thẳng ra màn hình ngay lập tức ở thời điểm đó! |
| **Ưu thế khi chương trình sắp Crash / nổ `assert`** | Nếu chương trình sập đột ngột ngay dòng dưới mà bộ đệm `std::cout` chưa kịp xả (*flush*), dòng log cuối cùng có thể bị mất tích! | Vì không giữ bộ đệm, dòng `std::cerr` ngay trước điểm nổ **luôn luôn kịp hiện lên màn hình**! |

> **Lưu ý thực tế nhỏ khi trộn hai luồng:** Vì `std::cerr` bắn ra tức thì còn `std::cout` có bộ đệm, khi anh chuyển hướng (*pipe*) đầu ra vào file log tự động, chữ của `std::cerr` đôi khi hiện ra sớm hơn dòng `std::cout` viết trước nó! Do đó, trong một bộ chạy ca thử tuần tự (`test_runner`), dùng thống nhất một luồng (hoặc gọi `std::cout` thống nhất cho bảng kết quả + trace tuần tự) sẽ giúp thứ tự dòng từ trên xuống dưới khớp 100% thời gian chạy!

---

### 04. Công Tắc Bật/Tắt Log Chẩn Đoán (`enableTraceLog`)

Nếu lúc nào hàm kho cũng in hàng chục dòng `[LOG]` ra màn hình, giao diện game của người chơi sẽ ngập trong chữ kỹ thuật rối mắt; còn nếu xóa hẳn code ghi Log đi thì mỗi lần có bug mới lại phải gõ lại từ đầu!

Giải pháp gọn đẹp ở giai đoạn hiện tại là đặt một **cờ công tắc `bool enableTraceLog{false};`** ngay trong `struct DuplioCargoPod` (mặc định tắt `false` khi chơi bình thường và khi chạy hàng loạt ca thử đã xanh), đi kèm một hàm phụ nội bộ gọn gàng bên trong `cargo_pod.cpp`:

```cpp
// Đặt bên trong cargo_pod.cpp (không cần lộ ra cargo_pod.h):
void WritePodTrace(
    const DuplioCargoPod& pod,
    const std::string& action,
    const std::string& message) {
    if (pod.enableTraceLog) {
        std::cout << "  [LOG][" << pod.duplioTag << "::" << action << "] "
                  << message << "\n";
    }
}
```
Khi chạy 12 ca thử mà thấy riêng ca `TC-07` báo `[FAIL]`, anh chỉ cần bật `pod.enableTraceLog = true;` ngay trước `TC-07` rồi tắt `false` ngay sau `TC-07` — màn hình chỉ hiện đúng từng nhịp thở bên trong của riêng ca `TC-07`, gọn sắc như tia laser!

---

### 05. Tuyến Phòng Thủ Số 0: Bật Tối Đa Cảnh Báo Trình Biên Dịch (*Compiler Warnings*)

Trước cả khi viết Log hay chạy Debugger, người bạn soi lỗi chăm chỉ nhất đang ngồi sẵn trên máy anh chính là **Trình biên dịch ở mức Cảnh báo cao**!
Mặc định nhiều IDE để mức cảnh báo thấp để "đỡ làm phiền người mới", vô tình bỏ lọt hàng loạt lỗi nguy hiểm. Kỷ luật xuyên suốt của chúng ta là luôn bật:
- **Trên Visual Studio 2022:** `Project Properties → C/C++ → General → Warning Level` chọn **`Level4 (/W4)`** (và khuyến khích bật `Treat Warnings As Errors (/WX)` khi luyện tập).
- **Trên GCC / Clang:** **`-std=c++20 -Wall -Wextra -Wpedantic -Werror`**.

Chỉ riêng bộ cờ này đã tự động bắt sống giúp anh trước khi chạy:
1. Quên xử lý 1 trạng thái mới của `enum class` trong `switch` (Bài 020);
2. Trôi xuyên tầng `switch` do quên `break;` (`-Wimplicit-fallthrough`);
3. So sánh lệch dấu giữa `int` âm với `std::size_t` không dấu của `.size()` (Bài 017);
4. Trả tham chiếu `&` tới biến cục bộ sắp hủy trên *Stack* (Bài 021);
5. Một nhánh của hàm có kiểu trả về nhưng quên viết lệnh `return`!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> Giả sử hàm `WithdrawQuantityById(pod, "theiti_shard", 5)` trả về kết quả bất ngờ. Nếu phải chèn **1 dòng Log duy nhất** ngay trước câu lệnh kiểm tra điều kiện rút hàng, anh sẽ in những biến nào trong dòng Log đó để nhìn phát biết ngay nguyên nhân?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> Dòng Log cần in đủ 4 yếu tố: **Tên hàm (`Withdraw`)**, **Đầu vào (`targetId`, `withdrawQty`)**, và **Trạng thái thực tế của ngăn tìm thấy (`slotIdx`, `pod.slots[slotIdx].quantity`)**! Ví dụ:
> `[LOG][DUP-23::Withdraw] id='theiti_shard', askQty=5 | foundIdx=0, currentStock=4` — nhìn vào thấy ngay đòi rút `5` trong khi tồn kho chỉ có `4`!
> </details>

---

# CHẶNG 2 — PHẦN II. GIẢI PHẪU `assert` (`<cassert>`) & RANH GIỚI SỐNG CÒN VỚI KIỂM LỖI ĐẦU VÀO NGƯỜI DÙNG

### 06. Cơ Chế Hoạt Động Của `assert(...)` Dưới Hai Chế Độ Build: `Debug` vs `Release`

Thư viện chuẩn `<cassert>` cung cấp cho anh một công cụ kiểm tra điều kiện lập trình nội bộ mang tên **`assert(biểu_thức_đúng_sai)`**.
Để dùng `assert` đúng như một chuyên gia mà không tự gài bẫy chính mình, anh phải hiểu rõ **hai bộ mặt trái ngược** của nó ở hai cấu hình Build:

1. **Khi Build ở cấu hình `Debug` (chế độ mặc định lúc anh đang code và test trên Visual Studio):**
   - Mỗi khi luồng chạy đi qua dòng `assert(expr);`, máy sẽ tính giá trị của `expr`.
   - Nếu `expr == true`: mọi thứ êm đẹp, chương trình đi tiếp sang dòng sau.
   - Nếu **`expr == false`**: `assert` lập tức **giật phanh khẩn cấp dừng toàn bộ chương trình ngay tại chỗ**, in chính xác **Tên file `.cpp`, Số dòng, và Nội dung biểu thức bị sai** ra màn hình! Trên Visual Studio (Windows), một hộp thoại cảnh báo bật lên có nút **`Retry`** — anh bấm `Retry` là Visual Studio mở thẳng Debugger chỉ mũi tên vàng ngay tại dòng `assert` vừa nổ kèm toàn bộ biến trong cửa sổ *Autos / Call Stack* để anh khám nghiệm hiện trường tức thì!
   - *Mẹo viết `assert` kèm lời nhắn tự giải thích:* Vì một chuỗi hằng `"..."` khác địa chỉ rỗng nên luôn có giá trị logic là `true`, các kỹ sư C++ thường nối thêm `&& "Thông điệp giải thích"` vào trong `assert`:
     ```cpp
     #include <cassert>
     assert(item.quantity >= 0 && "Bug noi bo: so luong trong kho bi am!");
     ```
     Khi nổ, cả biểu thức lẫn câu giải thích tiếng Việt kia đều hiện nguyên văn lên màn hình báo lỗi!

2. **Khi Build ở cấu hình `Release` (bản tối ưu hóa tốc độ xuất xưởng gửi tới tay người chơi — trình biên dịch tự động định nghĩa nhãn `NDEBUG` = *No Debug*):**
   - Ngay từ Giai đoạn 1 (*Preprocessor* — Bài 022), khi thấy nhãn `NDEBUG` tồn tại, Bộ tiền xử lý **BIẾN MỌI CÂU LỆNH `assert(...)` THÀNH KHOẢNG TRỐNG VÔ HÌNH** (tựa như dòng `assert` chưa từng được viết trong file code)!
   - *Lợi ích:* Anh có thể cài hàng trăm chốt kiểm tra bất biến nặng (như quét kiểm tra toàn bộ kho không trùng ID sau mỗi bước) trong lúc phát triển ở bản *Debug* mà khi xuất bản *Release* cho người chơi thì tốn **`0.00` giây CPU**!

---

### 07. Trọng Tâm Cốt Tử Của Bài 023: Phân Biệt Rạch Ròi `assert` Với Kiểm Lỗi Đầu Vào Người Dùng!

Chính vì **`assert` biến mất hoàn toàn ở bản Release**, việc dùng nhầm `assert` vào chỗ đáng lẽ phải dùng `if` kiểm lỗi sẽ gây ra tai nạn thảm khốc khi game phát hành!

Hãy khắc sâu **Ranh Giới Vàng** chia đôi hai thế giới này:

| Tiêu chí phân định | Kiểm Lỗi Đầu Vào / Dữ Liệu Ngoại Lai (**Dùng `if` + Trả Mã Lỗi**) | Kiểm Tra Điều Kiện Lập Trình / Bất Biến Nội Bộ (**Dùng `assert`**) |
| :--- | :--- | :--- |
| **Nguồn gốc gây sai** | Đến từ **thế giới bên ngoài code**: người chơi gõ phím sai, đòi rút quá số đồ đang có, nhặt lố sức chứa kho, file Save bị sửa bậy, rớt mạng. | Đến từ **BUG LOGIC do chính lập trình viên viết sai code** ở đâu đó trong dự án! |
| **Có thể xảy ra ở bản Release không?** | **CHẮC CHẮN CÓ!** Người chơi ngoài đời thực sẽ bấm nhầm hàng ngày! | **KHÔNG ĐƯỢC PHÉP XẢY RA** nếu code đã đúng hợp đồng! |
| **Cách ứng xử chuẩn** | Bắt bằng **`if (...)`**, giữ nguyên trạng thái dữ liệu cũ, trả về `false` hoặc `PodOpStatus::OverCapacity` / `InvalidInput` để HUD báo nhẹ nhàng cho người chơi. | Chặn bằng **`assert(...)`** để nó nổ vang ngay trên mặt lập trình viên lúc đang test bản Debug, buộc phải sửa code ngay! |
| **Hậu quả nếu dùng nhầm công cụ kia?** | Nếu dùng `assert` để chặn người chơi nhập sai: ở bản Debug game tự sập thoát ra Desktop; sang bản Release `assert` bốc hơi làm dữ liệu âm/tràn bộ nhớ! | Nếu cái gì nội bộ vốn không thể xảy ra cũng viết `if` im lặng nuốt lỗi thì bug ngầm bị che giấu, âm thầm làm sai lệch kết quả ở tầng xa hơn rất khó tìm! |

#### Bảng Thực Chiến 6 Tình Huống Trong *Prototype of Devourer*: Chọn `if` Hay Chọn `assert`?

1. Người chơi gõ số lượng muốn rút từ bàn phím là `-5` hoặc `999` (vượt tồn kho) → **`if` + trả `InvalidInput` / `InsufficientStock`** *(Đầu vào người dùng!)*.
2. Người chơi nhặt thêm mảnh `Theiti` khiến tổng cân vượt trần `180g` của túi `Duplio` → **`if` + trả `OverCapacity`** *(Tình huống gameplay bình thường!)*.
3. Người chơi gõ tên mã vật phẩm `"sword_of_light"` không tồn tại trong kho → **`if` + trả `IdNotFound`** *(Đầu vào người dùng!)*.
4. Ngay ở dòng cuối cùng của hàm `AddQuantityById` (sau khi hàm vừa tự tay kiểm tra đủ chỗ và cộng số lượng xong), ta khẳng định tổng tải trọng kho lúc này chắc chắn `<= pod.maxWeightGrams` và mọi ngăn trong kho đều có `quantity >= 0` → **`assert(totalW <= pod.maxWeightGrams)`** *(Hậu điều kiện lập trình — nếu dòng này nổ, chắc chắn công thức tính `addedWeight` bên trên của lập trình viên bị viết sai!)*.
5. Một hàm phụ nội bộ `FormatSlotAtValidIndex(const DuplioCargoPod& pod, int validIdx)` có hợp đồng ghi rõ *"Chỉ gọi hàm này sau khi `FindSlotIndexById` đã trả về `validIdx >= 0`"* → **`assert(validIdx >= 0 && validIdx < static_cast<int>(pod.slots.size()))`** *(Tiền điều kiện hợp đồng nội bộ!)*.
6. Đọc một file `savegame.txt` trên ổ cứng người chơi mà thấy dòng ghi HP bằng `-900` → **`if` + từ chối file hỏng** *(File trên máy người chơi là dữ liệu ngoại lai có thể bị chỉnh sửa, không dùng `assert`!)*.

---

### 08. Cạm Bẫy Chết Người Số 1 Của `assert`: CẤM Đặt Lệnh Thay Đổi Trạng Thái Bên Trong Ngoặc `assert(...)`!

Hãy nhìn đoạn code đã từng làm biết bao lập trình viên C++ mất ngủ cả tuần lễ khi chuyển từ bản Debug sang bản Release:

```cpp
// ☠️ BUG HUYỀN THOẠI "CHẠY DEBUG ĐÚNG, XUẤT BẢN RELEASE MẤT SẠCH ĐỒ!":
assert(AddNewSlotToPod(pod, coreItem) == PodOpStatus::Success);
```

**Chuyện gì xảy ra?**
- Suốt 3 tháng làm game ở chế độ **Debug**, dòng `assert` kia chạy bình thường → hàm `AddNewSlotToPod(pod, coreItem)` được gọi → vật phẩm `coreItem` nằm gọn trong túi `pod`!
- Ngày phát hành game, anh chuyển Visual Studio sang chế độ **Release (`NDEBUG`)** để đóng gói `.exe`: Bộ tiền xử lý **xóa trắng cả dòng `assert(...)`**! Thế là toàn bộ lời gọi hàm `AddNewSlotToPod(pod, coreItem)` nằm bên trong ngoặc `assert` **BỐC HƠI THEO LUÔN** — vào bản Release túi của `Duplio` trống trơn không có một món đồ khởi đầu nào!

> **Quy tắc sắt đá không bao giờ vi phạm:**
> Biểu thức bên trong `assert(...)` phải là **biểu thức chỉ đọc thuần túy `100%` (*Zero Side-Effects*)**! Nếu cần gọi hàm hành động rồi kiểm tra kết quả bằng `assert`, luôn tách thành **2 câu lệnh riêng biệt**:
> ```cpp
> // ✅ CHUẨN MỰC: Lệnh hành động chạy ở cả Debug lẫn Release!
> [[maybe_unused]] const PodOpStatus st{AddNewSlotToPod(pod, coreItem)};
> assert(st == PodOpStatus::Success && "Khoi tao vat pham mac dinh phai thanh cong!");
> ```

---

### 09. Đặc Sản Chuẩn C++17/C++20 Thực Chiến: Thuộc Tính `[[maybe_unused]]` Cho Biến Phục Vụ `assert`

Anh vừa thấy cụm ký hiệu **`[[maybe_unused]]`** ở ngay đoạn code chuẩn phía trên! Vì sao một kỹ sư C++20 bật cờ cảnh báo cao (`/W4 /WX` hoặc `-Wall -Werror`) lại cần nó?
- Hãy theo dõi biến `st` (hoặc một biến `const int totalW{CalculatePodTotalWeight(pod)};` bên trong hàm kiểm tra `AssertPodInvariants`):
  - Ở bản **Debug**: biến `totalW` được tạo ra ở dòng 1 và được đọc bên trong `assert(totalW <= pod.maxWeightGrams);` ở dòng 2 → biến có người sử dụng, trình biên dịch hài lòng!
  - Sang bản **Release (`-DNDEBUG`)**: dòng 2 (`assert(...)`) bị xóa sạch! Lúc này trong mắt trình biên dịch, biến `totalW` ở dòng 1 được tạo ra rồi... bỏ không chẳng ai đụng tới! Trình biên dịch bật ngay cảnh báo **`unused variable 'totalW'` (`C4189` / `-Wunused-variable`)**!
- Gắn nhãn chuẩn C++17/C++20 **`[[maybe_unused]]`** ngay trước khai báo biến (hoặc tham số chỉ dùng cho `assert`) là lời nhắn chính thức gửi tới trình biên dịch: *"Biến này tôi chủ đích tạo ra để phục vụ kiểm tra `assert` ở bản Debug; sang bản Release nếu `assert` tắt đi thì đừng báo lỗi biến thừa nhé!"*. Code của anh sẽ biên dịch sạch `0` cảnh báo ở **cả hai chế độ Debug và Release**!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Xét hàm `int ReadPlayerMenuChoice()` đọc con số lựa chọn từ bàn phím `std::cin` của người chơi. Một bạn viết:
> ```cpp
> int choice{0};
> std::cin >> choice;
> assert(choice >= 0 && choice <= 3);
> ```
> Đoạn code trên phạm **mấy sai lầm** theo nguyên lý Bài 023?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> Phạm **2 sai lầm nghiêm trọng**:
> 1. Dùng `assert` để kiểm tra **đầu vào trực tiếp của người dùng**! Ở bản Debug, người chơi lỡ gõ phím `9` là cả game sập văng ra ngoài; còn ở bản Release (`NDEBUG`), dòng `assert` biến mất hoàn toàn khiến con số rác `9` đi thẳng vào hệ thống mà không ai cản!
> 2. Không kiểm tra `std::cin.fail()` / `eof()` bằng `if` để dọn bộ đệm khi người chơi gõ chữ `"abc"` (Bài 013).
> </details>

---

# CHẶNG 3 — PHẦN III. THIẾT KẾ BẢNG CA THỬ (*TEST MATRIX*) & QUY TRÌNH KHOA HỌC SĂN BUG

### 10. Năm Nhóm Ca Thử Bắt Buộc Để Không Lọt Lưới Bất Kỳ Con Bug Nào

Khi viết xong một hàm kho đồ, nếu anh chỉ mở chương trình lên, thử thêm 1 món đồ bình thường thấy hiện lên đúng rồi kết luận *"Hàm ngon rồi!"*, anh mới chỉ kiểm tra được **1/5 bề mặt rủi ro** (gọi là *Happy Path Bias* — thiên kiến chỉ thử đường màu hồng).

Trong kỹ thuật kiểm thử phần mềm (*Boundary Value Analysis*), 90% bug ẩn nấp ở **các rìa biên giới**. Với mọi hàm quản lý tài nguyên/kho đồ của *Prototype of Devourer*, bảng ca thử của anh luôn phải trải đủ **5 nhóm ca** sau:

```mermaid
flowchart LR
    G1["1. Ca Rỗng (Empty): Kho 0 ngăn mà đòi cộng/rút"]
    G2["2. Ca Thường (Normal): Thêm/cộng/rút giữa miền an toàn"]
    G3["3. Ca Sát Biên (Exact Boundary): Vừa khít 100/100g, rút vừa chạm 0 viên"]
    G4["4. Ca Vượt Biên +1 (Over Boundary): 101/100g, rút 5 khi chỉ có 4, rút từ ngăn SL=0"]
    G5["5. Ca Đầu Vào Sai (Invalid/Dup): ID rỗng, trùng ID, số lượng <= 0, unitWeight <= 0"]

    G1 --> G2 --> G3 --> G4 --> G5
```

> **Quy tắc Kiểm tra Kép (*Dual Verification*) trên mọi ca từ chối:**
> Với các ca kỳ vọng thất bại (như `OverCapacity`, `InsufficientStock`, `InvalidInput`, `DuplicateId`), anh **không chỉ** kiểm tra hàm trả về đúng mã lỗi, mà **BẮT BUỘC phải kiểm tra thêm rằng tải trọng và dữ liệu trong kho sau lời gọi thất bại đó VẪN GIỮ NGUYÊN 100% như trước khi gọi** (chứng minh không bị rò rỉ sửa dữ liệu dở dang!).

---

### 11. Khuôn Mẫu *Arrange → Act → Assert (AAA)* & Bẫy Thứ Tự Đánh Giá Đối Số Hàm Trong C++!

Khi viết một bộ chạy kiểm thử tự động (`pod_test_suite.cpp`), chúng ta **không dùng `assert(...)` của `<cassert>` để chấm điểm ca thử** (vì hai lý do: `assert` sẽ biến mất khi chạy kiểm thử trên bản Release `-DNDEBUG`, và khi ca số 1 sai thì `assert` làm sập chương trình luôn không chạy tiếp được ca số 2..12!). Thay vào đó, ta viết một hàm chấm điểm nhỏ gọn `CheckCase(...)` luôn hoạt động ở cả Debug lẫn Release, đếm tổng số ca `[PASS]` / `[FAIL]` rõ ràng.

Và mỗi ca thử luôn được trình bày theo đúng **3 nhịp *Arrange → Act → Assert*** tách dòng rạch ròi:
1. **Arrange (Bày hiện trường):** Chuẩn bị trạng thái `pod` đầu vào đã biết trước.
2. **Act (Thực thi thao tác):** Gọi hàm cần thử nghiệm và lưu kết quả trả về vào một biến `const PodOpStatus st{...};`.
3. **Assert / Check (Đối chiếu kết quả):** Gọi `CheckCase(...)` so sánh `st` và tổng khối lượng mới của `pod` với giá trị kỳ vọng đã tính tay trước!

> [!CAUTION]
> **Bẫy C++ Cực Tinh Vi Đã Bắt Sống Thực Tế: CẤM gộp lệnh Sửa `pod` và lệnh Đọc `pod` làm 2 đối số trong CÙNG MỘT lời gọi hàm `CheckCase(...)`!**
> Hãy nhìn dòng viết gộp tưởng như tiết kiệm được 1 dòng code này:
> ```cpp
> // ❌ NGUY HIỂM CHẾT NGƯỜI (Unspecified Order of Argument Evaluation):
> CheckCase(board, "TC-05", "Them theiti 60g",
>           AddNewSlotToPod(pod, item60g),        // Đối số A: SỬA biến pod!
>           PodOpStatus::Success,
>           CalculatePodTotalWeight(pod), 60);    // Đối số B: ĐỌC biến pod!
> ```
> **Vì sao dòng trên lại báo `[FAIL] Thuc te: Weight=0g` trên trình biên dịch GCC?!**
> Bởi theo chuẩn ngôn ngữ C++ (kể cả C++20!), khi gọi một hàm `F(Đối_Số_A, Đối_Số_B)`, **trình biên dịch được toàn quyền tự chọn tính `Đối_Số_B` TRƯỚC hay tính `Đối_Số_A` TRƯỚC** để tối ưu thanh ghi! Trên GCC x86-64, máy tính `CalculatePodTotalWeight(pod)` trước (ra `0g` lúc kho chưa thêm!), sau đó mới chạy `AddNewSlotToPod(pod, item60g)`, rồi ném cả hai kết quả vào `CheckCase`!
> **Cách viết đúng chuẩn C++20 tuyệt đối 100% trên mọi trình biên dịch:** Luôn tách bước **Act** ra câu lệnh riêng kết thúc bằng dấu `;` trước khi gọi **CheckCase**:
> ```cpp
> // ✅ CHUẨN AAA: Dấu ';' ép buộc AddNewSlotToPod hoàn tất 100% trước khi đọc tải trọng!
> const PodOpStatus st{AddNewSlotToPod(pod, item60g)};
> CheckCase(board, "TC-05", "Them theiti 60g",
>           st, PodOpStatus::Success, CalculatePodTotalWeight(pod), 60);
> ```

---

### 12. Quy Trình 4 Bước Săn Bug Theo Giả Thuyết (*Hypothesis-Driven Debugging*)

Khi bảng ca thử hiện lên 1 dòng `[FAIL]` đỏ chói, sự khác biệt giữa người lập trình loay hoay hàng giờ và kỹ sư giải quyết gọn trong 3 phút nằm ở việc **KHÔNG SỬA MÒ (*No Shotgun Debugging*)** — tức không cuộn code đổi bừa dấu `<` thành `<=`, cộng bừa `+ 1` rồi bấm chạy cầu may!

Hãy tuân thủ **Vòng lặp Khoa học 4 Bước**:

```mermaid
flowchart TD
    S1["Bước 1 - QUAN SÁT ĐỘ LỆCH: Đọc dòng [FAIL] xem Kỳ vọng vs Thực tế chênh nhau con số nào?"]
    S2["Bước 2 - ĐẶT GIẢ THUYẾT: Đoán cụ thể 1 nguyên nhân trong code có thể gây ra đúng độ lệch đó"]
    S3["Bước 3 - XÁC MINH HIỆN TRƯỜNG: Bật enableTraceLog=true hoặc đặt Breakpoint (F9) chạy lại đúng ca lỗi"]
    S4["Bước 4 - SỬA GỐC & CHẠY HỒI QUY: Sửa đúng dòng nguyên nhân, chạy lại TOÀN BỘ 12 ca thử!"]

    S1 --> S2 --> S3
    S3 -->|"Giả thuyết sai -> Thu hẹp phạm vi"| S2
    S3 -->|"Giả thuyết được chứng minh!"| S4
```

*(Bước 4 gọi là **Kiểm thử hồi quy — Regression Testing**: rất nhiều bản sửa vá được ca số 7 nhưng lại vô tình làm hỏng ca số 5! Có bộ chạy 12 ca tự động trong `0.01` giây, anh bấm chạy lại một phát là biết chắc chắn mình không đẻ ra bug mới!).*

---

### 13. Khi Nào Bật Log vs Khi Nào Đặt Breakpoint Trên Visual Studio Debugger?

Anh đã có cả **Debugger (Bài 015)** lẫn **Log có cấu trúc (Bài 023)** — hai thanh kiếm này bổ trợ cho nhau cực kỳ ăn ý:

| Tình huống điều tra | Vũ khí ưu tiên | Lý do thực tế |
| :--- | :--- | :--- |
| Cần xem bức tranh toàn cảnh qua **một chuỗi 10–20 giao dịch nối tiếp nhau** xem bắt đầu trật đường ray từ bước thứ mấy | **Bật Log (`enableTraceLog = true`)** | Nhìn liếc dọc 15 dòng log trên màn hình nhanh hơn nhiều so với bấm phím `F10` lặp đi lặp lại 200 lần! |
| Đã biết chính xác ca thử nào bị sai (vd `TC-07`) và muốn **soi từng biến cục bộ, từng phần tử trong `pod.slots` ở một dòng lệnh cụ thể** | **Đặt Breakpoint (`F9`) + `F10`/`F11`** | Không cần viết thêm câu lệnh in nào vào code; rê chuột là thấy toàn bộ cây dữ liệu `struct` và `enum class` sống động! |
| Một chốt **`assert(...)` bất ngờ nổ tung** | **Hộp thoại Visual Studio → Bấm `Retry` mở Debugger (`Call Stack`)** | Cửa sổ *Call Stack* chỉ ngược từ dòng `assert` nổ về chính xác hàm cha nào vừa truyền dữ liệu vi phạm hợp đồng! |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Khoang của `Duplio` có sức chứa tối đa `maxWeightGrams = 100`. Hiện kho đang nặng `60g`. Anh muốn thiết kế **2 ca thử biên sát nhau nhất** cho một mẫu vật có khối lượng thực 1 viên là `10g` để kiểm tra xem lập trình viên có viết nhầm giữa `>` và `>=` hay không. Hai ca thử đó sẽ thử cộng số lượng mấy viên và kỳ vọng kết quả gì?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> Kho còn trống đúng `100 - 60 = 40g` (tương ứng tối đa `4` viên `10g`):
> 1. **Ca sát biên vừa khít:** Cộng **`+4` viên** (`60 + 40 = 100g == 100g`) → Kỳ vọng **`PodOpStatus::Success`** và tải trọng mới bằng `100g`! (Nếu ai viết nhầm `>=`, ca này sẽ bị lộ mặt ngay!).
> 2. **Ca vượt biên ngay sát trên:** Cộng **`+5` viên** (`60 + 50 = 110g > 100g`) *(hoặc sau khi đã lên `100g` thì cộng tiếp `+1` viên)* → Kỳ vọng **`PodOpStatus::OverCapacity`** và tải trọng giữ nguyên không đổi!
> </details>

---

# CHẶNG 4 — PHẦN IV. HỒ SƠ ĐIỀU TRA MẪU: BẮT SỐNG 2 CON BUG NGẦM TRƯỚC & SAU BẢN SỬA

### 14. Hiện Trường Vụ Án: Hàm `AddQuantityBuggyDemo` Trông Qua Tưởng Đúng!

Giả sử AI sinh cho anh hàm cộng số lượng vào kho dưới đây — đọc lướt qua 5 giây trông rất sạch sẽ và biên dịch `0` lỗi:

```cpp
// ❌ CODE CÓ 2 BUG LOGIC NGẦM:
PodOpStatus AddQuantityBuggyDemo(
    DuplioCargoPod& pod,
    const std::string& targetId,
    int addQty) {
    if (addQty <= 0) {
        return PodOpStatus::InvalidInput;
    }
    const int count{static_cast<int>(pod.slots.size())};
    for (int idx{0}; idx < count; ++idx) {
        if (pod.slots[idx].id == targetId) {
            const int currentW{CalculatePodTotalWeight(pod)};
            const int addedW{pod.slots[idx].unitWeight * addQty};
            if (currentW + addedW >= pod.maxWeightGrams) {
                return PodOpStatus::OverCapacity;
            }
            pod.slots[idx].quantity += addQty;
            return PodOpStatus::Success;
        }
    }
    return PodOpStatus::IdNotFound;
}
```

Nếu anh chỉ test một ca thường (`currentW = 30g`, cộng `+2` viên `10g` không có màng chắn lên `50/100g`), hàm trả về `Success` ngọt xớt! Nhưng ngay khi đưa vào **Bảng Ca Biên** và gắn chốt **`AssertPodInvariants(pod)`** ở cuối hàm, hai con bug hiện nguyên hình:

---

### 15. Phân Tích Nguyên Nhân Trước Bản Sửa (*Root Cause Analysis — Before Fix*)

1. **Triệu chứng 1 (Rớt ở Ca Sát Biên `100 / 100 g`):**
   - *Hiện trường:* Kho đang `80 / 100 g`, cộng `+1` viên nặng `20g` (`shieldWrap = 0`). Dự đoán kỳ vọng: `Success` (`100 / 100 g`). Thực tế trả về: **`OverCapacity`**!
   - *Bật Log xác minh:* `[TRACE] currentW=80, buggyAddedW=20, max=100 -> Tu choi OverCapacity!`
   - *Nguyên nhân gốc #1:* Điều kiện `if (currentW + addedW >= pod.maxWeightGrams)` dùng sai toán tử **`>=`** thay vì **`>`**, khiến trường hợp tổng tải trọng bằng đúng trần cho phép (`100 == 100`) bị từ chối oan!

2. **Triệu chứng 2 (Nổ tung chốt `AssertPodInvariants` khi vật phẩm có màng chắn `shieldWrapPerUnit > 0`!):**
   - *Hiện trường:* Kho đang có `4` viên `"theiti_shard"` với `unitWeight = 10`, `shieldWrapPerUnit = 5` (tức mỗi viên thực nặng `15g`, tổng đang `60 / 100 g`, chỉ còn trống `40g`). Ta gọi cộng thêm `+3` viên (thực nặng `3 x 15 = 45g`, đáng lẽ phải bị chặn `OverCapacity` vì `60 + 45 = 105g > 100g`!).
   - *Bật Log / Breakpoint xác minh:* Biến `addedW` trong hàm buggy chỉ tính `unitWeight * addQty` = `10 * 3 = 30g`! Máy tưởng `60 + 30 = 90g < 100g` nên cho lọt qua và cộng `quantity` lên `7` viên! Ngay dòng cuối hàm, `AssertPodInvariants(pod)` tính lại tổng thật `7 x 15 = 105g > 100g` → **NỔ `assert` BẮT SỐNG VI PHẠM BẤT BIẾN NGAY TẠI CHỖ!**
   - *Nguyên nhân gốc #2:* Không dùng hàm nguồn chân lý duy nhất `CalculateEffectiveUnitWeight(pod.slots[idx])` mà tự nhân tay thiếu mất `shieldWrapPerUnit`!

---

### 16. Bản Sửa Tập Trung & Bằng Chứng Sau Bản Sửa (*After Fix*)

Thay đúng 2 dòng nguyên nhân gốc trong hàm:
```cpp
const int addedW{CalculateEffectiveUnitWeight(pod.slots[idx]) * addQty}; // Đủ cả lõi + màng chắn!
if (currentW + addedW > pod.maxWeightGrams) {                            // Chỉ chặn khi VƯỢT quá '>'!
    return PodOpStatus::OverCapacity;
}
```
- **Kiểm chứng sau bản sửa:**
  - Ca sát biên `80g + 20g = 100/100g` → Chuyển từ `OverCapacity` sang **`Success` (`100g`)**!
  - Ca có màng chắn `60g + 3x(10+5)g = 105g > 100g` → Bị chặn chính xác **`OverCapacity`**, kho giữ nguyên `60g`, không còn nổ `AssertPodInvariants`!
  - Toàn bộ 10 ca thử còn lại trong bảng đều giữ xanh `[PASS]`.

---

### 17. Cấu Trúc Đích Tiến Tới Thành Tựu 3 (Bài 024)

Hãy nhìn cách kiến trúc dự án của anh vừa trưởng thành vượt bậc qua chuỗi Bài 019 → 023:
- **`cargo_pod.h` & `cargo_pod.cpp`:** Chứa mô hình dữ liệu `struct`, mã kết quả `enum class PodOpStatus`, chữ ký chuẩn `T&` / `const T&`, công tắc Log `enableTraceLog` và hàng rào bất biến `AssertPodInvariants` bảo vệ cả đầu vào lẫn đầu ra của mọi giao dịch!
- **`pod_test_suite.cpp`:** Giữ trọn bảng 12 ca thử tự động kiểm chứng mọi quy tắc (kho rỗng, đủ/thiếu chỗ, thiếu số lượng, ID lạ, trùng ID, số âm) trong chưa đầy 1 giây!
- Sang **Bài 024 (Thành tựu 3 — Kho vật phẩm có quy tắc)** ngay sau bài này, anh chỉ cần ghép chính khối động cơ kho đã được đóng dấu kiểm định `12/12 PASS` này vào vòng lặp chuyến trinh sát đêm của `Duplio` (Bài 016 + Bài 020)!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> Khi viết báo cáo ngắn gọn *"Nguyên nhân Trước / Sau một bản sửa"* (tiêu chí hoàn thành của Bài 023), anh cần nêu đủ **3 ý cốt lõi nào** để đồng đội (hoặc chính anh đọc lại sau 1 tháng) hiểu ngay bản chất bản vá?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> Một ghi chú sửa lỗi chuẩn kỹ sư chỉ cần 3 gạch đầu dòng ngắn gọn nhưng sắc lẹm:
> 1. **Ca tái hiện & Triệu chứng trước khi sửa:** (Ví dụ: *Ở `TC-07` kho `60/100g` thêm `+40g` vừa khít trần, hàm trả sai `OverCapacity` thay vì `Success`*).
> 2. **Nguyên nhân gốc trong code:** (*Điều kiện kiểm tra tải trọng dùng nhầm `>=` thay vì `>`*).
> 3. **Thay đổi đã áp dụng & Bằng chứng sau sửa:** (*Đổi thành `currentW + addedW > pod.maxWeightGrams`; `TC-07` đã `PASS` và toàn bộ `12/12` ca hồi quy đều `PASS`*).
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB — 2 BỘ CHƯƠNG TRÌNH C++20 HOÀN CHỈNH (ĐÃ KIỂM CHỨNG CẢ DEBUG & RELEASE `-DNDEBUG`)

Tất cả các file code dưới đây đã được biên dịch và chạy kiểm thử thực tế ở **cả 2 chế độ**:
- **Debug Build:** `g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g ...` (bật toàn bộ `assert`)
- **Release Build:** `g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 -DNDEBUG ...` (tắt toàn bộ `assert`)
Đạt **`0` lỗi, `0` cảnh báo** và **`12/12` ca thử PASS đồng nhất** ở cả hai chế độ!

### 18. Lab 23.1: Trình Diễn Nhật Ký `[TRACE]` Vạch Mặt Bug Sát Biên Trước & Sau Bản Sửa (`lab23_1_before_after_trace.cpp`)

```cpp
#include <cassert>
#include <iostream>
#include <string>
#include <vector>

struct SporeItem {
    std::string id{""};
    int unitWeight{0};
    int shieldWrapPerUnit{0};
    int quantity{0};
};

struct DuplioCargoPod {
    std::string duplioTag{"DUP-23"};
    int maxWeightGrams{100};
    std::vector<SporeItem> slots{};
};

enum class PodOpStatus {
    Success,
    InvalidInput,
    IdNotFound,
    OverCapacity
};

std::string StatusToText(PodOpStatus s) {
    switch (s) {
        case PodOpStatus::Success:
            return "Success";
        case PodOpStatus::InvalidInput:
            return "InvalidInput";
        case PodOpStatus::IdNotFound:
            return "IdNotFound";
        case PodOpStatus::OverCapacity:
            return "OverCapacity";
    }
    return "Unknown";
}

int CalculateSlotWeight(const SporeItem& item) {
    // Tiền điều kiện lập trình (Precondition): Dữ liệu nội bộ đã lưu trong kho không bao giờ được âm!
    assert(item.unitWeight >= 0 && "Bug noi bo: unitWeight bi am!");
    assert(item.shieldWrapPerUnit >= 0 && "Bug noi bo: shieldWrapPerUnit bi am!");
    assert(item.quantity >= 0 && "Bug noi bo: quantity trong kho bi am!");

    if (item.quantity == 0) {
        return 0;
    }
    return (item.unitWeight + item.shieldWrapPerUnit) * item.quantity;
}

int CalculatePodTotalWeight(const DuplioCargoPod& pod) {
    int total{0};
    for (const auto& slot : pod.slots) {
        total += CalculateSlotWeight(slot);
    }
    return total;
}

// Hàm kiểm tra bất biến lập trình (Programming Invariant) bằng assert
void AssertPodValid([[maybe_unused]] const DuplioCargoPod& pod) {
    assert(pod.maxWeightGrams >= 0 && "Bug noi bo: maxWeightGrams am!");
    [[maybe_unused]] const int totalW{CalculatePodTotalWeight(pod)};
    assert(totalW >= 0 && totalW <= pod.maxWeightGrams &&
           "VO BAT BIEN: Tong tai trong kho vuot tran cho phep!");
}

// Hàm ghi Log chẩn đoán có cấu trúc (bật/tắt qua cờ enableLog)
void LogTrace(
    bool enableLog,
    const std::string& funcName,
    const std::string& detail) {
    if (enableLog) {
        std::cout << "  [TRACE][" << funcName << "] " << detail << "\n";
    }
}

// ❌ PHIÊN BẢN CÓ 2 BUG NGẦM (Trông qua tưởng đúng, nhưng rớt ở ca sát biên!)
PodOpStatus AddQuantityBuggyDemo(
    DuplioCargoPod& pod,
    const std::string& targetId,
    int addQty,
    bool enableLog) {
    LogTrace(enableLog, "AddQuantityBuggy",
             "Input: id='" + targetId + "', addQty=" + std::to_string(addQty));

    if (addQty <= 0) {
        return PodOpStatus::InvalidInput;
    }

    const int count{static_cast<int>(pod.slots.size())};
    for (int idx{0}; idx < count; ++idx) {
        if (pod.slots[idx].id == targetId) {
            const int currentW{CalculatePodTotalWeight(pod)};
            // BUG A: Quên cộng shieldWrapPerUnit!
            const int buggyAddedW{pod.slots[idx].unitWeight * addQty};
            LogTrace(enableLog, "AddQuantityBuggy",
                     "currentW=" + std::to_string(currentW) +
                     ", buggyAddedW=" + std::to_string(buggyAddedW) +
                     ", max=" + std::to_string(pod.maxWeightGrams));

            // BUG B: Dùng >= làm chặn oan ca sát ngưỡng vừa khít maxWeightGrams!
            if (currentW + buggyAddedW >= pod.maxWeightGrams) {
                LogTrace(enableLog, "AddQuantityBuggy", "-> Tu choi OverCapacity!");
                return PodOpStatus::OverCapacity;
            }
            pod.slots[idx].quantity += addQty;
            return PodOpStatus::Success;
        }
    }
    return PodOpStatus::IdNotFound;
}

// ✅ PHIÊN BẢN ĐÃ SỬA CHUẨN: Vượt qua toàn bộ ca biên & bảo toàn bất biến AssertPodValid!
PodOpStatus AddQuantityClean(
    DuplioCargoPod& pod,
    const std::string& targetId,
    int addQty,
    bool enableLog) {
    AssertPodValid(pod); // Đảm bảo kho hợp lệ trước khi giao dịch

    if (addQty <= 0) {
        LogTrace(enableLog, "AddQuantityClean",
                 "Tu choi InvalidInput: addQty=" + std::to_string(addQty));
        return PodOpStatus::InvalidInput;
    }

    const int count{static_cast<int>(pod.slots.size())};
    for (int idx{0}; idx < count; ++idx) {
        if (pod.slots[idx].id == targetId) {
            const int currentW{CalculatePodTotalWeight(pod)};
            const int effectiveUnitW{
                pod.slots[idx].unitWeight + pod.slots[idx].shieldWrapPerUnit
            };
            const int addedW{effectiveUnitW * addQty};

            LogTrace(enableLog, "AddQuantityClean",
                     "currentW=" + std::to_string(currentW) +
                     ", realAddedW=" + std::to_string(addedW) +
                     ", projected=" + std::to_string(currentW + addedW) +
                     "/" + std::to_string(pod.maxWeightGrams));

            // Sửa '>=' thành '>': Cho phép đầy vừa khít 100/100g!
            if (currentW + addedW > pod.maxWeightGrams) {
                return PodOpStatus::OverCapacity;
            }

            pod.slots[idx].quantity += addQty;
            AssertPodValid(pod); // Hậu điều kiện (Postcondition): Kho sau sửa bắt buộc hợp lệ!
            return PodOpStatus::Success;
        }
    }
    return PodOpStatus::IdNotFound;
}

int main() {
    std::cout << "=== LAB 23.1: DUNG LOG & CA BIEN VACH MAT BUG TRUOC/SAU BAN SUA ===\n\n";

    // Khoang tối đa 100g, đang có 4 mảnh Theiti: mỗi mảnh (20 + 0)g = 80g (còn trống đúng 20g!)
    DuplioCargoPod exactPod{
        .duplioTag = "DUP-23",
        .maxWeightGrams = 100,
        .slots = {SporeItem{"theiti_pure", 20, 0, 4}}
    };

    std::cout << "[Ca sat bien: Kho dang 80/100g, cong +1 vien nang 20g -> Ky vong: Success (100/100g)]\n";
    const PodOpStatus buggyRes{AddQuantityBuggyDemo(exactPod, "theiti_pure", 1, true)};
    std::cout << "  * Ket qua ban BUGGY : " << StatusToText(buggyRes)
              << " (SAI! Bi chan oan tai nguong 100 == 100)\n";

    const PodOpStatus cleanRes{AddQuantityClean(exactPod, "theiti_pure", 1, true)};
    std::cout << "  * Ket qua ban CLEAN : " << StatusToText(cleanRes)
              << " | Tai trong chot = " << CalculatePodTotalWeight(exactPod) << "/100g (CHUAN!)\n";

    return 0;
}
```

#### Kết quả chạy thực tế đã kiểm chứng của Lab 23.1
```text
=== LAB 23.1: DUNG LOG & CA BIEN VACH MAT BUG TRUOC/SAU BAN SUA ===

[Ca sat bien: Kho dang 80/100g, cong +1 vien nang 20g -> Ky vong: Success (100/100g)]
  [TRACE][AddQuantityBuggy] Input: id='theiti_pure', addQty=1
  [TRACE][AddQuantityBuggy] currentW=80, buggyAddedW=20, max=100
  [TRACE][AddQuantityBuggy] -> Tu choi OverCapacity!
  * Ket qua ban BUGGY : OverCapacity (SAI! Bi chan oan tai nguong 100 == 100)
  [TRACE][AddQuantityClean] currentW=80, realAddedW=20, projected=100/100
  * Ket qua ban CLEAN : Success | Tai trong chot = 100/100g (CHUAN!)
```

---

### 19. Lab 23.2: Dự Án Đa File Tích Hợp `AssertPodInvariants` & Trạm Kiểm Thử Tự Động 12 Ca Thường/Biên

#### File 1/3: `cargo_pod.h`
```cpp
#pragma once

#include <string>
#include <vector>

struct SporeItem {
    std::string id{""};
    std::string displayName{""};
    int unitWeight{0};
    int shieldWrapPerUnit{0};
    int quantity{0};
};

enum class PodOpStatus {
    Success,
    InvalidInput,
    IdNotFound,
    DuplicateId,
    OverCapacity,
    InsufficientStock
};

struct DuplioCargoPod {
    std::string duplioTag{"DUP-23"};
    int maxWeightGrams{180};
    bool enableTraceLog{false};
    std::vector<SporeItem> slots{};
};

int CalculateEffectiveUnitWeight(const SporeItem& item);
int CalculateSlotWeight(const SporeItem& item);
int CalculatePodTotalWeight(const DuplioCargoPod& pod);
int FindSlotIndexById(const DuplioCargoPod& pod, const std::string& targetId);
std::string PodOpStatusToText(PodOpStatus status);

// Kiểm tra bất biến lập trình nội bộ bằng assert (chạy ở bản Debug)
void AssertPodInvariants(const DuplioCargoPod& pod);

// Ba thao tác giao dịch kho có bảo vệ đầu vào & ghi log tùy chọn
PodOpStatus AddNewSlotToPod(DuplioCargoPod& pod, const SporeItem& newItem);
PodOpStatus AddQuantityById(DuplioCargoPod& pod, const std::string& targetId, int addQty);
PodOpStatus WithdrawQuantityById(DuplioCargoPod& pod, const std::string& targetId, int withdrawQty);
```

#### File 2/3: `cargo_pod.cpp`
```cpp
#include "cargo_pod.h"

#include <cassert>
#include <iostream>

// Hàm phụ nội bộ (không khai báo trong cargo_pod.h nên bên ngoài không gọi trực tiếp được)
void WritePodTrace(const DuplioCargoPod& pod, const std::string& action, const std::string& msg) {
    if (pod.enableTraceLog) {
        std::cerr << "  [LOG][" << pod.duplioTag << "::" << action << "] " << msg << "\n";
    }
}

int CalculateEffectiveUnitWeight(const SporeItem& item) {
    assert(item.unitWeight > 0 && "Precondition violated: unitWeight phai > 0!");
    assert(item.shieldWrapPerUnit >= 0 && "Precondition violated: shieldWrapPerUnit am!");
    return item.unitWeight + item.shieldWrapPerUnit;
}

int CalculateSlotWeight(const SporeItem& item) {
    assert(item.quantity >= 0 && "Precondition violated: quantity am!");
    if (item.quantity == 0) {
        return 0;
    }
    return CalculateEffectiveUnitWeight(item) * item.quantity;
}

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
            return "Success";
        case PodOpStatus::InvalidInput:
            return "InvalidInput";
        case PodOpStatus::IdNotFound:
            return "IdNotFound";
        case PodOpStatus::DuplicateId:
            return "DuplicateId";
        case PodOpStatus::OverCapacity:
            return "OverCapacity";
        case PodOpStatus::InsufficientStock:
            return "InsufficientStock";
    }
    return "Unknown";
}

void AssertPodInvariants([[maybe_unused]] const DuplioCargoPod& pod) {
    assert(pod.maxWeightGrams >= 0 && "Invariant: maxWeightGrams khong duoc am!");
    [[maybe_unused]] int accumulatedWeight{0};
    const int count{static_cast<int>(pod.slots.size())};
    for (int i{0}; i < count; ++i) {
        assert(!pod.slots[i].id.empty() && "Invariant: slot trong kho khong duoc co ID rong!");
        assert(pod.slots[i].unitWeight > 0 && "Invariant: unitWeight phai > 0!");
        assert(pod.slots[i].shieldWrapPerUnit >= 0 && "Invariant: shieldWrapPerUnit >= 0!");
        assert(pod.slots[i].quantity >= 0 && "Invariant: quantity >= 0!");
        accumulatedWeight += CalculateSlotWeight(pod.slots[i]);

        for (int j{i + 1}; j < count; ++j) {
            assert(pod.slots[i].id != pod.slots[j].id && "Invariant: trung lap ID trong kho!");
        }
    }
    assert(accumulatedWeight <= pod.maxWeightGrams && "Invariant: tong tai trong vuot suc chua!");
}

PodOpStatus AddNewSlotToPod(DuplioCargoPod& pod, const SporeItem& newItem) {
    AssertPodInvariants(pod);

    // Kiểm lỗi đầu vào runtime bằng 'if' (KHÔNG dùng assert vì đầu vào có thể sai ở bản Release!)
    if (newItem.id.empty() || newItem.unitWeight <= 0 ||
        newItem.shieldWrapPerUnit < 0 || newItem.quantity < 0) {
        WritePodTrace(pod, "AddNewSlot", "Tu choi InvalidInput cho id='" + newItem.id + "'");
        return PodOpStatus::InvalidInput;
    }
    if (FindSlotIndexById(pod, newItem.id) >= 0) {
        WritePodTrace(pod, "AddNewSlot", "Tu choi DuplicateId cho id='" + newItem.id + "'");
        return PodOpStatus::DuplicateId;
    }

    const int currentW{CalculatePodTotalWeight(pod)};
    const int addedW{CalculateSlotWeight(newItem)};
    if (currentW + addedW > pod.maxWeightGrams) {
        WritePodTrace(pod, "AddNewSlot",
                      "Tu choi OverCapacity: " + std::to_string(currentW + addedW) +
                      "g > " + std::to_string(pod.maxWeightGrams) + "g");
        return PodOpStatus::OverCapacity;
    }

    pod.slots.push_back(newItem);
    WritePodTrace(pod, "AddNewSlot",
                  "Thanh cong id='" + newItem.id + "', newTotalW=" +
                  std::to_string(CalculatePodTotalWeight(pod)) + "g");

    AssertPodInvariants(pod);
    return PodOpStatus::Success;
}

PodOpStatus AddQuantityById(DuplioCargoPod& pod, const std::string& targetId, int addQty) {
    AssertPodInvariants(pod);

    if (targetId.empty() || addQty <= 0) {
        WritePodTrace(pod, "AddQuantity",
                      "Tu choi InvalidInput: id='" + targetId +
                      "', addQty=" + std::to_string(addQty));
        return PodOpStatus::InvalidInput;
    }
    const int idx{FindSlotIndexById(pod, targetId)};
    if (idx < 0) {
        WritePodTrace(pod, "AddQuantity", "Tu choi IdNotFound: id='" + targetId + "'");
        return PodOpStatus::IdNotFound;
    }

    const int currentW{CalculatePodTotalWeight(pod)};
    const int addedW{CalculateEffectiveUnitWeight(pod.slots[idx]) * addQty};
    if (currentW + addedW > pod.maxWeightGrams) {
        WritePodTrace(pod, "AddQuantity",
                      "Tu choi OverCapacity: " + std::to_string(currentW + addedW) +
                      "g > " + std::to_string(pod.maxWeightGrams) + "g");
        return PodOpStatus::OverCapacity;
    }

    pod.slots[idx].quantity += addQty;
    WritePodTrace(pod, "AddQuantity",
                  "Thanh cong +" + std::to_string(addQty) + " vao '" + targetId +
                  "', SL moi=" + std::to_string(pod.slots[idx].quantity));

    AssertPodInvariants(pod);
    return PodOpStatus::Success;
}

PodOpStatus WithdrawQuantityById(DuplioCargoPod& pod, const std::string& targetId, int withdrawQty) {
    AssertPodInvariants(pod);

    if (targetId.empty() || withdrawQty <= 0) {
        WritePodTrace(pod, "Withdraw",
                      "Tu choi InvalidInput: id='" + targetId +
                      "', qty=" + std::to_string(withdrawQty));
        return PodOpStatus::InvalidInput;
    }
    const int idx{FindSlotIndexById(pod, targetId)};
    if (idx < 0) {
        WritePodTrace(pod, "Withdraw", "Tu choi IdNotFound: id='" + targetId + "'");
        return PodOpStatus::IdNotFound;
    }
    if (withdrawQty > pod.slots[idx].quantity) {
        WritePodTrace(pod, "Withdraw",
                      "Tu choi InsufficientStock: doi rut " + std::to_string(withdrawQty) +
                      " nhung chi co " + std::to_string(pod.slots[idx].quantity));
        return PodOpStatus::InsufficientStock;
    }

    pod.slots[idx].quantity -= withdrawQty;
    WritePodTrace(pod, "Withdraw",
                  "Thanh cong -" + std::to_string(withdrawQty) + " khoi '" + targetId +
                  "', SL con=" + std::to_string(pod.slots[idx].quantity));

    AssertPodInvariants(pod);
    return PodOpStatus::Success;
}
```

#### File 3/3: `pod_test_suite.cpp` *(Trạm Kiểm Thử Tự Động 12 Ca Thường & Ca Biên)*
```cpp
#include <iostream>
#include <string>

#include "cargo_pod.h"

struct TestScoreboard {
    int totalCases{0};
    int passedCases{0};
    int failedCases{0};
};

// Hàm kiểm chứng ca thử độc lập (CHẠY Ở CẢ DEBUG LẪN RELEASE, không bị NDEBUG xóa!)
void CheckCase(
    TestScoreboard& board,
    const std::string& caseId,
    const std::string& description,
    PodOpStatus actualStatus,
    PodOpStatus expectedStatus,
    int actualWeight,
    int expectedWeight) {
    board.totalCases += 1;
    const bool statusMatch{actualStatus == expectedStatus};
    const bool weightMatch{actualWeight == expectedWeight};

    if (statusMatch && weightMatch) {
        board.passedCases += 1;
        std::cout << "[PASS] " << caseId << " - " << description
                  << " | Status=" << PodOpStatusToText(actualStatus)
                  << ", Weight=" << actualWeight << "g\n";
    } else {
        board.failedCases += 1;
        std::cout << "[FAIL] " << caseId << " - " << description << "\n"
                  << "       Ky vong : Status=" << PodOpStatusToText(expectedStatus)
                  << ", Weight=" << expectedWeight << "g\n"
                  << "       Thuc te : Status=" << PodOpStatusToText(actualStatus)
                  << ", Weight=" << actualWeight << "g\n";
    }
}

int main() {
    std::cout << "=== LAB 23.2: TRAM KIEM THU TU DONG 12 CA THUONG & CA BIEN ===\n\n";

    TestScoreboard board{};
    DuplioCargoPod pod{
        .duplioTag = "DUP-QA",
        .maxWeightGrams = 100,
        .enableTraceLog = false, // Đổi thành true khi cần soi log chi tiết!
        .slots = {}
    };

    // Kỷ luật Arrange -> Act -> Assert: Luôn tách dòng thực thi (Act) TRƯỚC dòng kiểm tra (CheckCase)!

    // --- NHÓM 1: CA KHO RỖNG (EMPTY POD EDGE CASES) ---
    {
        const PodOpStatus st{WithdrawQuantityById(pod, "theiti_shard", 1)};
        CheckCase(board, "TC-01", "Kho rong: rut vat pham khong ton tai",
                  st, PodOpStatus::IdNotFound, CalculatePodTotalWeight(pod), 0);
    }
    {
        const PodOpStatus st{AddQuantityById(pod, "theiti_shard", 2)};
        CheckCase(board, "TC-02", "Kho rong: cong so luong vao ID chua co",
                  st, PodOpStatus::IdNotFound, CalculatePodTotalWeight(pod), 0);
    }

    // --- NHÓM 2: CA ĐẦU VÀO KHÔNG HỢP LỆ (INVALID INPUTS) ---
    {
        const PodOpStatus st{AddNewSlotToPod(pod, SporeItem{"", "Vo Danh", 10, 2, 1})};
        CheckCase(board, "TC-03", "Them mau vat moi co ID rong",
                  st, PodOpStatus::InvalidInput, CalculatePodTotalWeight(pod), 0);
    }
    {
        const PodOpStatus st{AddNewSlotToPod(pod, SporeItem{"bad_item", "Loi", 0, 2, 1})};
        CheckCase(board, "TC-04", "Them mau vat moi co unitWeight <= 0",
                  st, PodOpStatus::InvalidInput, CalculatePodTotalWeight(pod), 0);
    }

    // --- NHÓM 3: CA THƯỜNG & CHỐNG TRÙNG ID (NORMAL & DUPLICATE) ---
    {
        // Thêm theiti_shard: (10 + 5)g x 4 = 60g (kho còn trống 40g)
        const PodOpStatus st{AddNewSlotToPod(pod, SporeItem{"theiti_shard", "Manh Theiti", 10, 5, 4})};
        CheckCase(board, "TC-05", "Ca thuong: them theiti_shard (15g x 4 = 60g)",
                  st, PodOpStatus::Success, CalculatePodTotalWeight(pod), 60);
    }
    {
        const PodOpStatus st{AddNewSlotToPod(pod, SporeItem{"theiti_shard", "Ban Sao", 10, 5, 1})};
        CheckCase(board, "TC-06", "Chan them trung ID theiti_shard da co",
                  st, PodOpStatus::DuplicateId, CalculatePodTotalWeight(pod), 60);
    }

    // --- NHÓM 4: CA SÁT NGƯỠNG & VƯỢT NGƯỠNG SỨC CHỨA (CAPACITY BOUNDARIES) ---
    {
        // Thêm mycelium_gel: (8 + 2)g x 4 = 40g -> 60 + 40 = VỪA KHÍT 100/100g!
        const PodOpStatus st{AddNewSlotToPod(pod, SporeItem{"mycelium_gel", "Dich Nhay", 8, 2, 4})};
        CheckCase(board, "TC-07", "Ca sat bien: them mycelium_gel vua khit 100/100g",
                  st, PodOpStatus::Success, CalculatePodTotalWeight(pod), 100);
    }
    {
        const PodOpStatus st{AddQuantityById(pod, "mycelium_gel", 1)};
        CheckCase(board, "TC-08", "Ca vuot bien: cong +1 vien khi kho da day 100/100g",
                  st, PodOpStatus::OverCapacity, CalculatePodTotalWeight(pod), 100);
    }
    {
        const PodOpStatus st{AddQuantityById(pod, "mycelium_gel", -2)};
        CheckCase(board, "TC-09", "Chan cong so luong am (-2) hoac 0",
                  st, PodOpStatus::InvalidInput, CalculatePodTotalWeight(pod), 100);
    }

    // --- NHÓM 5: CA RÚT SỐ LƯỢNG SÁT BIÊN & VƯỢT BIÊN (WITHDRAW BOUNDARIES) ---
    {
        const PodOpStatus st{WithdrawQuantityById(pod, "theiti_shard", 5)};
        CheckCase(board, "TC-10", "Chan rut qua so luong dang giu (doi rut 5, chi co 4)",
                  st, PodOpStatus::InsufficientStock, CalculatePodTotalWeight(pod), 100);
    }
    {
        const PodOpStatus st{WithdrawQuantityById(pod, "theiti_shard", 4)};
        CheckCase(board, "TC-11", "Ca sat bien: rut vua het sach 4 vien theiti_shard (SL -> 0)",
                  st, PodOpStatus::Success, CalculatePodTotalWeight(pod), 40);
    }
    {
        const PodOpStatus st{WithdrawQuantityById(pod, "theiti_shard", 1)};
        CheckCase(board, "TC-12", "Ca bien 0: rut tiep 1 vien tu ngan dang co SL = 0",
                  st, PodOpStatus::InsufficientStock, CalculatePodTotalWeight(pod), 40);
    }

    std::cout << "\n--------------------------------------------------------------\n";
    std::cout << " TONG KET: " << board.passedCases << "/" << board.totalCases
              << " CA THU DAT YEU CAU (Failed: " << board.failedCases << ")\n";
    std::cout << "--------------------------------------------------------------\n";

    return (board.failedCases == 0) ? 0 : 1;
}
```

---

### 20. Kết Quả Chạy Thực Tế Của Bảng 12 Ca Thử & Lệnh Kiểm Chứng Kép Debug / Release

```bash
# 1. Biên dịch & chạy bản Debug (Bật toàn bộ chốt AssertPodInvariants):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g cargo_pod.cpp pod_test_suite.cpp -o poa23_dbg
./poa23_dbg

# 2. Biên dịch & chạy bản Release (-O2 -DNDEBUG xóa trắng assert, kiểm chứng 0 side-effect & 0 unused warning):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 -DNDEBUG cargo_pod.cpp pod_test_suite.cpp -o poa23_rel
./poa23_rel
```

```text
=== LAB 23.2: TRAM KIEM THU TU DONG 12 CA THUONG & CA BIEN ===

[PASS] TC-01 - Kho rong: rut vat pham khong ton tai | Status=IdNotFound, Weight=0g
[PASS] TC-02 - Kho rong: cong so luong vao ID chua co | Status=IdNotFound, Weight=0g
[PASS] TC-03 - Them mau vat moi co ID rong | Status=InvalidInput, Weight=0g
[PASS] TC-04 - Them mau vat moi co unitWeight <= 0 | Status=InvalidInput, Weight=0g
[PASS] TC-05 - Ca thuong: them theiti_shard (15g x 4 = 60g) | Status=Success, Weight=60g
[PASS] TC-06 - Chan them trung ID theiti_shard da co | Status=DuplicateId, Weight=60g
[PASS] TC-07 - Ca sat bien: them mycelium_gel vua khit 100/100g | Status=Success, Weight=100g
[PASS] TC-08 - Ca vuot bien: cong +1 vien khi kho da day 100/100g | Status=OverCapacity, Weight=100g
[PASS] TC-09 - Chan cong so luong am (-2) hoac 0 | Status=InvalidInput, Weight=100g
[PASS] TC-10 - Chan rut qua so luong dang giu (doi rut 5, chi co 4) | Status=InsufficientStock, Weight=100g
[PASS] TC-11 - Ca sat bien: rut vua het sach 4 vien theiti_shard (SL -> 0) | Status=Success, Weight=40g
[PASS] TC-12 - Ca bien 0: rut tiep 1 vien tu ngan dang co SL = 0 | Status=InsufficientStock, Weight=40g

--------------------------------------------------------------
 TONG KET: 12/12 CA THU DAT YEU CAU (Failed: 0)
--------------------------------------------------------------
```

---

### 21. Workflow Phối Hợp Cùng AI Ở Bài 023: Dùng AI Sinh "Ca Đối Kháng", Tự Mình Giữ Quyền Dự Đoán!

AI cực kỳ giỏi trong việc đóng vai **"Kẻ Phá Hoại Thiện Chí" (*Adversarial Tester*)** nghĩ ra các góc biên quái chiêu để thử thách hàm của anh. Nhưng có một cạm bẫy sư phạm rất lớn: nếu anh bảo AI *"Viết cả hàm kho lẫn bộ test cho tôi"*, mà AI hiểu nhầm luật của anh (ví dụ AI nghĩ đầy `100/100g` là quá tải), thì **AI sẽ viết cả hàm sai lẫn ca test kỳ vọng kết quả sai đó là đúng** — chạy lên vẫn hiện `PASS` xanh mướt nhưng luật game thì sai bét!

**Quy trình 3 bước bất khả chiến bại khi test cùng AI:**
1. Anh yêu cầu AI **chỉ liệt kê danh sách kịch bản đầu vào** (gồm ca rỗng, sát ngưỡng, vượt ngưỡng, số âm, ID lạ) thành bảng trống cột *"Kết quả mong đợi"*.
2. **Đích thân anh tự điền cột *"Kết quả mong đợi"*** dựa trên thiết kế game của anh trước khi chạy code!
3. Nhờ AI chuyển bảng ca thử đã chốt đó thành code `CheckCase` theo khuôn *Arrange → Act → Assert*, bật `/W4` (hoặc `-Wall -Wextra`) và kiểm tra ở cả cấu hình *Debug* lẫn *Release* trên thanh công cụ Visual Studio!

---

# CHẶNG 6 — PHẦN VI. HỆ THỐNG 8 BÀI TẬP THỰC HÀNH TỰ LUYỆN (CÓ ĐÁP ÁN ĐỐI CHIẾU)

### Bài A. Phân Định Sắc Bén: Khi Nào Dùng `assert(...)`, Khi Nào Dùng `if (...)` Kiểm Lỗi Runtime?
Với mỗi tình huống trong **6 tình huống** dưới đây của *Prototype of Devourer*, hãy quyết định dùng **`assert`** hay dùng **`if` trả mã lỗi/bool**, và giải thích ngắn gọn 1 câu lý do:
1. Người chơi nhập tên cá thể `Duplio` mới rỗng `""` ở màn hình đặt tên.
2. Sau khi hàm `ShedExcessWrapInSafeZone(pod)` (Bài 021) chạy xong, lập trình viên muốn khẳng định không có bất kỳ mẫu vật nào trong `pod` bị tụt `shieldWrapPerUnit` xuống âm (`< 0`).
3. Người chơi bấm lệnh dùng gói Gel hồi máu khi `sporeGelCount` đang bằng `0`.
4. Hàm nội bộ `CalculateDamageAfterArmor(int rawDamage, int armorPercent)` có hợp đồng thiết kế quy định chỉ số giáp cấu hình của quái vật luôn nằm trong `[0..90]`.
5. Người chơi tải một file cấu hình mod từ bên ngoài vào game và thông số giáp trong file đó bị người dùng gõ thành `250`.
6. Ở cuối hàm `TransferPodItemToVault(pod, vault, id, qty)` trả về `Success`, tổng số lượng vật phẩm giảm đi ở `pod` phải bằng đúng số lượng vừa tăng lên ở `vault` (bảo toàn vật chất, không đẻ thêm hay bốc hơi đồ!).

---

### Bài B. Dự Đoán Trước Khi Chạy & Săn 2 Con Bug Trong Hàm `WithdrawBuggy`
Một lập trình viên viết hàm rút vật phẩm dưới đây:
```cpp
PodOpStatus WithdrawBuggy(DuplioCargoPod& pod, const std::string& id, int qty) {
    const int idx{FindSlotIndexById(pod, id)};
    if (idx < 0) {
        return PodOpStatus::IdNotFound;
    }
    if (qty >= pod.slots[idx].quantity) { // <-- Chú ý dòng này!
        return PodOpStatus::InsufficientStock;
    }
    pod.slots[idx].quantity -= qty;
    return PodOpStatus::Success;
}
```
Giả sử ngăn `"theiti_shard"` trong `pod` hiện đang có `quantity = 4` (mỗi viên `15g`, tổng `60/100g`).
1. **Dự đoán trước khi chạy** kết quả trả về và số lượng `"theiti_shard"` sau lệnh gọi ở 3 ca thử sau:
   - **Ca 1 (Ca thường):** `WithdrawBuggy(pod, "theiti_shard", 2)`
   - **Ca 2 (Ca sát biên rút hết):** `WithdrawBuggy(pod, "theiti_shard", 4)`
   - **Ca 3 (Ca đầu vào âm — Kịch bản Exploit!):** `WithdrawBuggy(pod, "theiti_shard", -10)`
2. Nêu rõ **2 nguyên nhân gốc** trong `WithdrawBuggy` và viết lại bản sửa chuẩn!

---

### Bài C. Tinh Mắt Bắt 3 Cạm Bẫy Nguy Hiểm Khi Viết `assert` & Hàm Test
Đoạn code kiểm thử dưới đây chứa **3 cạm bẫy kinh điển** của Bài 023. Hãy chỉ mặt từng lỗi và giải thích hậu quả khi biên dịch ở bản Release (`-DNDEBUG`) hoặc trên các trình biên dịch khác nhau:

```cpp
void RunDangerousTests() {
    DuplioCargoPod pod{.duplioTag = "DUP-X", .maxWeightGrams = 100, .slots = {}};

    // Cạm bẫy 1:
    assert(AddNewSlotToPod(pod, SporeItem{"gel", "Gel", 10, 0, 3}) == PodOpStatus::Success);

    // Cạm bẫy 2 (trong một hàm đọc bàn phím):
    int userQty{0};
    std::cin >> userQty;
    assert(userQty > 0);

    // Cạm bẫy 3:
    TestScoreboard board{};
    CheckCase(board, "TC-X", "Cong them 2 Gel (30g -> 50g)",
              AddQuantityById(pod, "gel", 2),
              PodOpStatus::Success,
              CalculatePodTotalWeight(pod), 50);
}
```

---

### Bài D. Viết Hàm Kiểm Tra Bất Biến `AssertExpeditionInvariants` Cho Máy Trạng Thái Bài 020
Quay lại `struct DuplioExpedition` của **Bài 020** (gồm `state` kiểu `ExpeditionState { Preparing, Exploring, Finished }`, `endReason` kiểu `EndReason { None, ExtractedAtNode, LostInDarkness }`, `hp`, `maxHp`, `sporeGelCount`, `maxGelCapacity`, `gatheredTheiti`).
Hãy viết hàm `void AssertExpeditionInvariants([[maybe_unused]] const DuplioExpedition& run)` dùng `<cassert>` khóa chặt **5 bất biến nội bộ** sau:
1. `maxHp > 0` và `0 <= hp <= maxHp`.
2. `0 <= sporeGelCount <= maxGelCapacity`.
3. `gatheredTheiti >= 0`.
4. Nếu `state != ExpeditionState::Finished` thì `endReason` bắt buộc phải là `EndReason::None` (và `hp` phải `> 0`!).
5. Nếu `state == ExpeditionState::Finished` thì `endReason` bắt buộc **khác** `EndReason::None` (và nếu `endReason == EndReason::LostInDarkness` thì `hp` bắt buộc bằng `0`!).

---

### Bài E. AI Code Review — Thẩm Định Bộ Test "Xanh Giả Tạo" Do AI Sinh Ấu
Một bạn học nhờ AI viết bộ kiểm thử cho hàm `WithdrawQuantityById`, và AI đưa ra hàm test dưới đây rồi khoe *"100% test passed!"*:
```cpp
void AiShallowTest() {
    DuplioCargoPod pod{"DUP-AI", 100, false, {SporeItem{"shard", "Manh", 10, 0, 5}}};

    // Test 1
    assert(WithdrawQuantityById(pod, "shard", 2) == PodOpStatus::Success);

    // Test 2
    assert(WithdrawQuantityById(pod, "shard", 1) == PodOpStatus::Success);

    std::cout << "ALL TESTS PASSED!\n";
}
```
Đóng vai **QA Lead**, anh hãy chỉ ra **4 điểm yếu chí mạng** khiến bộ test trên gần như vô dụng trong việc bảo vệ kho đồ!

---

### Bài F. Thực Hành Trực Tiếp Trên Visual Studio 2022: Kích Hoạt Hộp Thoại `assert` & Nhảy Vào Debugger!
1. Dựng project 3 file của **Lab 23.2** (`cargo_pod.h`, `cargo_pod.cpp`, `pod_test_suite.cpp`) trên Visual Studio 2022 ở cấu hình **`Debug`**. Chạy xác nhận `12/12 CA THU DAT YEU CAU`.
2. Mở `cargo_pod.cpp`, tạm thời cài con bug nhân thiếu màng chắn vào `AddQuantityById`: sửa dòng `const int addedW{CalculateEffectiveUnitWeight(pod.slots[idx]) * addQty};` thành `const int addedW{pod.slots[idx].unitWeight * addQty};`.
3. Trong `pod_test_suite.cpp`, sửa nhẹ `TC-08` thành cộng vào `"theiti_shard"` `3` viên (`unitWeight = 10`, `shieldWrap = 5`, kho đang `90/100g` nếu chỉnh `mycelium_gel` ở `TC-07` thành `3` viên `30g`), đồng thời bật `pod.enableTraceLog = true;`.
4. Bấm **`F5` (*Start Debugging*)**: tận mắt nhìn dòng `[LOG]` in ra phép tính thiếu và hộp thoại **`Debug Assertion Failed!`** bật lên tại `AssertPodInvariants` → bấm nút **`Retry`** để xem Visual Studio nhảy thẳng vào dòng `assert(accumulatedWeight <= pod.maxWeightGrams)` và mở cửa sổ *Call Stack* chỉ ngược lên `AddQuantityById`! Sau đó khôi phục lại dòng code đúng và chuyển thanh công cụ sang **`Release`** bấm chạy lại kiểm chứng cả 2 chế độ đều sạch!

---

### Bài G. Mở Rộng Bộ Kiểm Thử Lên 15 Ca (`TC-13`, `TC-14`, `TC-15`)
Từ file `pod_test_suite.cpp` của Lab 23.2, hãy tự tay viết thêm 3 khối `{ ... }` kiểm thử theo đúng chuẩn *Arrange → Act → Assert*:
- **`TC-13` (Ngăn khởi tạo với `quantity == 0`):** Thêm một loại vật phẩm hợp lệ mới `"empty_husk"` có `unitWeight = 25`, `shieldWrap = 5`, nhưng `quantity = 0` vào kho đang nặng `40/100g` → Kỳ vọng `PodOpStatus::Success` và tổng tải trọng kho vẫn giữ nguyên `40g`!
- **`TC-14` (Bảo toàn dữ liệu qua chuỗi từ chối liên hoàn):** Gọi liên tiếp 3 lệnh sai (`AddQuantityById` với ID lạ, `WithdrawQuantityById` quá số lượng, `AddQuantityById` vượt trần tải trọng), sau đó kiểm tra tổng tải trọng vẫn bằng đúng `40g` và số lượng từng ngăn không lệch 1 đơn vị nào!
- **`TC-15` (Khoang mất sức mang vác `maxWeightGrams == 0`):** Tạo một khoang riêng `injuredPod` có `maxWeightGrams = 0`, thử thêm 1 vật phẩm nặng `5g x 1` → Kỳ vọng `PodOpStatus::OverCapacity` và tải trọng `0g`.

---

### Bài H. Tổng Duyệt Hành Trang Trước Giờ G — Mở Cửa Vào Bài 024 (`Thành tựu 3: Kho vật phẩm có quy tắc`)
Hãy nhìn lại trọn bộ vũ khí anh đã rèn xong từ đầu Phần 03 tới hết Bài 023 hôm nay:
- **Bài 017 & 018:** Quản lý và duyệt danh sách động `std::vector<T>`.
- **Bài 019:** Gom mô hình dữ liệu chuẩn bằng `struct` (`SporeItem`, `DuplioCargoPod`), không nhầm trường của 1 món với trường toàn kho.
- **Bài 020:** Kiểm soát trạng thái loại trừ nhau bằng `enum class` + `switch` (`ExpeditionState`, `PodOpStatus`).
- **Bài 021:** Truyền `T&` để sửa dữ liệu gốc nguyên tử và `const T&` để chỉ đọc `0`-copy.
- **Bài 022:** Tách kiến trúc dự án nhiều file `.h` / `.cpp` sạch gọn với `#pragma once`.
- **Bài 023:** Khóa bất biến bằng `assert`, soi luồng chạy bằng Log có cấu trúc và đóng dấu chất lượng bằng Bảng Ca Thử Tự Động!

Ở **Bài 024 (`Thành tựu 3 — Kho vật phẩm có quy tắc`)** ngay kế tiếp, chúng ta sẽ ghép toàn bộ khối động cơ kho đa file này vào vòng lặp chuyến trinh sát đêm có kết thúc của `Duplio` (Bài 016) thành một **Sản phẩm Console C++20 Đa File Hoàn Chỉnh**!

---

<details>
<summary>🔑 Mở Gợi ý & Đáp án đối chiếu toàn bộ Bài A → Bài H (Chỉ mở sau khi anh đã tự suy luận!)</summary>

#### Đáp án Bài A (`assert` vs `if`)
1. **Dùng `if`** — đầu vào từ bàn phím người chơi, báo lỗi nhẹ nhàng và cho nhập lại.
2. **Dùng `assert`** — hậu điều kiện nội bộ của thuật toán `ShedExcessWrapInSafeZone`; nếu âm tức là thuật toán của dev viết sai!
3. **Dùng `if`** — thao tác bình thường của người chơi trong lúc chiến đấu, từ chối và giữ nguyên trạng thái.
4. **Dùng `assert`** — tiền điều kiện hợp đồng nội bộ giữa các hàm trong code.
5. **Dùng `if` (kẹp trần hoặc báo file mod lỗi)** — file ngoài ổ cứng là dữ liệu ngoại lai người dùng có thể sửa tay ở bản Release!
6. **Dùng `assert`** — bất biến bảo toàn vật chất nội bộ sau giao dịch thành công (chống bug nhân đôi hoặc bốc hơi đồ!).

#### Đáp án Bài B (Truy vết & Vá 2 Bug trong `WithdrawBuggy`)
1. **Dự đoán 3 ca thử (tồn kho ban đầu = `4` viên, `60g`):**
   - *Ca 1 (`qty = 2`):* `2 >= 4` là `false` → Trả về `Success`, tồn kho còn `2` viên *(Ca thường che giấu hoàn toàn cả 2 bug!)*.
   - *Ca 2 (`qty = 4` — rút hết sạch):* `4 >= 4` là **`true`** → Trả về sai **`InsufficientStock`**, tồn kho kẹt ở `4` viên (người chơi không bao giờ nộp được viên cuối cùng trong túi!).
   - *Ca 3 (`qty = -10` — Exploit số âm!):* `-10 >= 4` là `false` → Lọt qua! Thực hiện `quantity -= (-10)` tức **`4 + 10 = 14` viên** (`210g > 100g`!) → **Bug nhân bản đồ và phá vỡ trần tải trọng kho!**
2. **Hai nguyên nhân gốc & Bản sửa chuẩn:**
   - Thiếu chốt chặn `if (qty <= 0) { return PodOpStatus::InvalidInput; }` ở đầu hàm.
   - Viết sai toán tử `qty >= pod.slots[idx].quantity` → sửa thành **`qty > pod.slots[idx].quantity`**.

#### Đáp án Bài C (3 Cạm bẫy trong `RunDangerousTests`)
1. **Cạm bẫy 1:** Đặt lời gọi làm thay đổi trạng thái `AddNewSlotToPod(...)` bên trong `assert(...)` → Khi biên dịch bản Release (`-DNDEBUG`), cả lời gọi thêm `"gel"` bị xóa sạch!
2. **Cạm bẫy 2:** Dùng `assert(userQty > 0)` lên biến vừa đọc trực tiếp từ `std::cin` của người dùng (và không kiểm tra `std::cin.fail()`).
3. **Cạm bẫy 3:** Đặt cả lệnh sửa kho `AddQuantityById(pod, ...)` lẫn lệnh đọc kho `CalculatePodTotalWeight(pod)` làm hai đối số của cùng một lời gọi `CheckCase(...)` → Thứ tự tính đối số không xác định trong C++ có thể khiến `CalculatePodTotalWeight` đọc tải trọng cũ `30g` trước khi `AddQuantityById` kịp cộng lên `50g`!

#### Đáp án Bài D (`AssertExpeditionInvariants`)
```cpp
void AssertExpeditionInvariants([[maybe_unused]] const DuplioExpedition& run) {
    assert(run.maxHp > 0 && "Invariant: maxHp phai > 0");
    assert(run.hp >= 0 && run.hp <= run.maxHp && "Invariant: hp ngoai mien [0..maxHp]");
    assert(run.maxGelCapacity >= 0 && "Invariant: maxGelCapacity am");
    assert(run.sporeGelCount >= 0 && run.sporeGelCount <= run.maxGelCapacity &&
           "Invariant: sporeGelCount ngoai mien");
    assert(run.gatheredTheiti >= 0 && "Invariant: gatheredTheiti am");

    if (run.state != ExpeditionState::Finished) {
        assert(run.endReason == EndReason::None &&
               "Invariant: chua Finished thi endReason phai la None");
        assert(run.hp > 0 && "Invariant: hp == 0 ma chua chuyen sang Finished!");
    } else {
        assert(run.endReason != EndReason::None &&
               "Invariant: da Finished phai co ly do ket thuc ro rang");
        if (run.endReason == EndReason::LostInDarkness) {
            assert(run.hp == 0 && "Invariant: LostInDarkness thi hp phai bang 0");
        }
    }
}
```

#### Đáp án Bài E (4 Điểm yếu chí mạng của `AiShallowTest`)
1. **Dùng `assert` bọc thẳng lời gọi hàm cần test:** Sang bản Release toàn bộ bài test biến thành hàm rỗng, luôn in `"ALL TESTS PASSED!"` dù chẳng chạy một dòng kiểm tra nào!
2. **Chỉ test 2 ca thường (*Happy Path*):** Hoàn toàn không có ca kho rỗng, ca rút sát biên về `0`, ca rút vượt tồn kho, ca ID lạ, hay ca số lượng âm/bằng `0`!
3. **Chỉ kiểm tra mã trả về `PodOpStatus`, không hề kiểm tra trạng thái dữ liệu sau thao tác:** Giả sử hàm `WithdrawQuantityById` bị bug chỉ `return PodOpStatus::Success;` mà quên trừ `quantity`, cả 2 dòng test của AI vẫn xanh mượt!
4. **Dừng sập ở lỗi đầu tiên thay vì thống kê bảng điểm:** Không báo cáo được bức tranh tổng thể bao nhiêu ca đạt / bao nhiêu ca trượt.

#### Đáp án Bài G (`TC-13`, `TC-14`, `TC-15`)
```cpp
    // TC-13: Thêm ngăn mới hợp lệ nhưng có quantity = 0 (nặng 0g)
    {
        const PodOpStatus st{AddNewSlotToPod(pod, SporeItem{"empty_husk", "Vo Rong", 25, 5, 0})};
        CheckCase(board, "TC-13", "Them ngan rong quantity=0 khong tang tai trong",
                  st, PodOpStatus::Success, CalculatePodTotalWeight(pod), 40);
    }
    // TC-14: Chuỗi 3 giao dịch bị từ chối liên tiếp không làm suy suyển 40g hiện có
    {
        AddQuantityById(pod, "ghost_id", 2);
        WithdrawQuantityById(pod, "mycelium_gel", 99);
        const PodOpStatus lastSt{AddQuantityById(pod, "empty_husk", 3)}; // 3 x 30 = 90g -> 130g > 100g
        CheckCase(board, "TC-14", "Chuoi 3 giao dich that bai giu nguyen kho 40g",
                  lastSt, PodOpStatus::OverCapacity, CalculatePodTotalWeight(pod), 40);
    }
    // TC-15: Khoang sức chứa bằng 0
    {
        DuplioCargoPod injuredPod{.duplioTag = "DUP-INJ", .maxWeightGrams = 0, .slots = {}};
        const PodOpStatus st{AddNewSlotToPod(injuredPod, SporeItem{"shard", "Manh", 5, 0, 1})};
        CheckCase(board, "TC-15", "Khoang maxWeight=0 tu choi moi vat pham co khoi luong > 0",
                  st, PodOpStatus::OverCapacity, CalculatePodTotalWeight(injuredPod), 0);
    }
```
</details>

---

## PHẦN VII. TỔNG KẾT 6 NGUYÊN LÝ CỐT LÕI & CHECKLIST HOÀN THÀNH BÀI 023

### Sáu nguyên lý cốt lõi cần khắc sâu
1. **Log chẩn đoán phải có cấu trúc (`[Nguồn] Đầu vào | Trạng thái trước -> Kết quả`) và có công tắc bật/tắt:** luôn bật tối đa cảnh báo trình biên dịch (`/W4` hoặc `-Wall -Wextra -Wpedantic`) làm tuyến phòng thủ đầu tiên.
2. **Phân định sinh tử giữa `assert` và `if`:** dùng **`if` + trả mã lỗi** cho mọi đầu vào người dùng, dữ liệu file ngoài và giới hạn luật chơi; chỉ dùng **`assert`** cho các tiền điều kiện / bất biến lập trình nội bộ để bắt bug của chính dev ở bản Debug.
3. **`assert(...)` bị xóa trắng hoàn toàn ở bản Release (`NDEBUG`):** tuyệt đối **CẤM** đặt bất kỳ lời gọi hàm làm thay đổi dữ liệu nào bên trong ngoặc `assert(...)`, và nhớ dùng `[[maybe_unused]]` cho các biến chỉ phục vụ `assert`.
4. **Bảng Ca Thử phải phủ đủ 5 mặt trận:** Ca rỗng, Ca thường, Ca sát biên (vừa khít trần / vừa chạm `0`), Ca vượt biên `+1`, và Ca đầu vào sai/trùng ID — luôn kiểm tra kép cả mã trả về lẫn tính nguyên vẹn của dữ liệu kho.
5. **Tuân thủ nghiêm ngặt nhịp *Arrange → Act → Assert* tách dòng:** không bao giờ truyền chung một lệnh sửa đối tượng và một lệnh đọc đối tượng đó làm hai đối số trong cùng một lời gọi hàm!
6. **Săn bug theo giả thuyết (*Hypothesis-Driven Debugging*):** dự đoán trước → xác minh bằng Log hoặc Breakpoint → sửa nguyên nhân gốc → chạy hồi quy lại toàn bộ bảng ca thử!

### Checklist tự rà soát trước khi bước vào Bài 024 (`Thành tựu 3 — Kho vật phẩm có quy tắc`)
- [ ] Giải thích rõ ràng vì sao không được dùng `assert` để kiểm tra số người chơi nhập từ `std::cin`.
- [ ] Có sẵn bộ ca thử gồm cả ca thường và các ca biên (kho rỗng, sát sức chứa, thiếu chỗ, thiếu số lượng, số âm, ID lạ) với kết quả mong đợi rõ ràng.
- [ ] Biết dùng công tắc Log hoặc Breakpoint trên Visual Studio để lần theo một kết quả sai và diễn đạt rành mạch nguyên nhân trước / sau bản sửa.
- [ ] Kiểm chứng code biên dịch sạch cảnh báo ở cả hai cấu hình *Debug* và *Release*.
- [ ] Hoàn thành tự suy luận và đối chiếu các bài tập ở Phần VI.
