# PATH OF AWAKENING — BÀI 039: GIAO TASK CODE CHO AI VÀ ĐỌC BẢN SỬA
**Hệ Thống Hóa Kỹ Nghệ Chỉ Huy AI Coding Agent · Cấu Trúc Đề Bài 4 Trụ Cột (Hành Vi · Đầu Vào/Đầu Ra · Giới Hạn Phạm Vi · Ca Nghiệm Thu) · Giải Phẫu Từng Dòng `Unified Diff` (`git diff`) · Phát Hiện & Từ Chối Thay Đổi Ngoài Phạm Vi (*Scope Creep*) · Sửa Từng Bước Nhỏ, Kiểm Hồi Quy (*Regression Testing*) & Lưới Bảo Hiểm Quay Về Bản Tốt (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Phần 05 — Đọc code hiện đại và hoàn tất lập trình nền (*Đọc và kiểm — Bài thứ 7/8, bước tổng kết phương pháp làm việc cùng AI trước khi ghép sản phẩm Thành tựu 5 ở Bài 040 và bước sang Unreal Engine 5 ở Bài 041!*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:**
  - **Bài 003:** Lưu mốc phiên bản với Git, xem lịch sử và quay về bản chạy tốt (*Rollback*).
  - **Bài 022:** Ranh giới hợp đồng giữa file Header (`.h`) và file Source (`.cpp`).
  - **Bài 023 & 032:** Bộ ca thử nghiệm thu (*Test Suite*), lần theo lỗi từ triệu chứng tới nguyên nhân gốc.
  - **Bài 034, 036 & 038:** Đọc chữ ký API, hợp đồng *Precondition/Lifetime*, tra cứu theo *Stable ID* và bảo toàn bất biến giao dịch.
- **Mức độ mục tiêu của Bài 039 (`Đọc và kiểm`):** Đây là bài học **hệ thống hóa toàn bộ phương pháp phối hợp cùng AI mà anh em mình đã rèn giũa suốt từ Bài 001 đến Bài 038**. Anh **không cần phải tự nghĩ và tự gõ toàn bộ code C++ từ con số 0**, nhưng anh nắm quyền chỉ huy tuyệt đối: biết ra đề bài khóa chặt phạm vi, biết đọc bản `diff` từng dòng để giải thích đường đi dữ liệu, dám từ chối thẳng những dòng AI sửa lan ngoài yêu cầu, luôn kiểm tra hồi quy bằng ca cũ và luôn giữ đường lui an toàn về bản tốt!
- **Đích cần đạt của Bài 039:**
  1. Soạn được một đề bài giao task code/refactor/fix bug cho AI có đủ **4 trụ cột**: hành vi cần đạt, đầu vào/đầu ra, giới hạn phạm vi và ca nghiệm thu.
  2. Đọc thông suốt một bản **`git diff` (*Unified Diff*)**: giải thích được đường đi dữ liệu qua các dòng `-` / `+` và nhận ra ngay các thay đổi lén lút vượt phạm vi (*Scope Creep*).
  3. Thực hiện đúng nhịp **sửa từng thay đổi nhỏ + chạy kiểm thử hồi quy (*Regression Test*)** để bản sửa mới không làm gãy các tính năng cũ đang chạy tốt.
  4. Luôn đảm bảo mỗi bản sửa đều có **lý do rõ ràng, ca thử chứng minh, và khả năng quay về bản tốt chỉ trong 1 lệnh** nếu hướng sửa đi chệch.

> [!TIP]
> **Vì sao Bài 039 được đặt ngay trước ngưỡng cửa Thành tựu 5 (Bài 040) và Unreal Engine 5 (Bài 041)?**
> Khi code chỉ dài 30 dòng ở những bài đầu, AI viết sai anh nhìn thấy ngay. Nhưng từ Bài 040 trở đi và đặc biệt khi vào một project **Unreal Engine 5** gồm hàng chục file `.h`/`.cpp` liên kết với Blueprint, nếu anh giao cho AI một câu chung chung *"Sửa lỗi giùm anh"* mà không khóa phạm vi, AI rất dễ tiện tay đổi tên một hàm hoặc một biến trong `.h` làm **đứt gãy hàng loạt Blueprint trong Editor**! Nắm vững nghệ thuật **Khóa phạm vi + Soi Diff + Kiểm hồi quy + Quay về bản tốt** ở Bài 039 hôm nay chính là tấm khiên biến AI thành trợ lý đắc lực thay vì kẻ phá ngang dự án của anh!

---

## Bản đồ 6 Chặng Tự Học — Bài 039

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :---: | :---: |
| **Chặng 1** | **Phần I** | Cái giá của đề bài mơ hồ; cấu trúc **Đề bài kỹ thuật 4 trụ cột**; phân biệt hợp đồng của **Task Sửa Lỗi (*Bugfix*)** với **Task Tái Cấu Trúc (*Refactor*)**; vì sao không cần tự gõ từ đầu nhưng bắt buộc nắm đường đi dữ liệu | `01 – 04` | ~25 phút |
| **Chặng 2** | **Phần II** | Giải phẫu từng ký hiệu của một bản **`git diff` (*Unified Diff*)** từ con số 0 (`---`, `+++`, `@@ -a,b +c,d @@`, `-`, `+`); quy trình **4 Mắt Đọc Diff**; đối chiếu *Diff phẫu thuật tập trung* vs *Diff nhiễm tạp vượt phạm vi* | `05 – 08` | ~25 phút |
| **Chặng 3** | **Phần III** | Vòng lặp **5 Bước Sửa Từng Thay Đổi Nhỏ**; bản chất của **Kiểm thử hồi quy (*Regression Testing*)**; lưới bảo hiểm Git quay về bản tốt trong 1 giây (`git diff`, `git restore`), tránh bẫy "sửa đè lên bản sửa hỏng" | `09 – 12` | ~20 phút |
| **Chặng 4** | **Phần IV** | Hồ sơ thực chiến với 2 bản `git diff` thật 100%: phân tích vì sao **Từ chối** bản sửa `V2` vượt phạm vi của AI (lén đổi `.find()` sang `operator[]` + tự cộng `+50g` sức chứa) và vì sao **Chấp nhận** bản vá tập trung `V3` | `13 – 16` | ~25 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** Lab 01 bộ khung kiểm toán hồi quy tự động đối đầu `V1 (Bug)` vs `V2 (AI Scope Creep)` vs `V3 (Clean Patch)` + Lab 02 project `5` file Refactor kho `ColonySupplyDepot` giữ nguyên `.h` đạt `16/16 PASS` | `17 – 20` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Bộ mẫu phiếu giao Task Bugfix & Refactor dùng ngay cho mọi dự án, 8 bài tập thực chiến (viết spec, đọc `diff` bắt 3 lỗi ẩn, truy vết giao dịch `Transfer`, quyết định Revert hay Fix-forward) & Checklist | `21 – 22` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. NGHỆ THUẬT GIAO TASK KỸ THUẬT CHO AI — BẢN ĐẶC TẢ 4 TRỤ CỘT

### 01. Vì Sao Câu Lệnh Mơ Hồ *"Sửa Lỗi Kho Cho Anh"* Là Công Thức Gây Thảm Họa?

Hãy hình dung anh đang có một lớp kho mẫu vật `SupplyVault` dài 120 dòng đã vượt qua `14` ca kiểm thử, chỉ còn duy nhất 1 lỗi nhỏ: *"Khi rút một phần khối lượng của mẫu vật (ví dụ có `60g`, rút `25g`), số lượng riêng của mẫu vật giảm đúng về `35g` nhưng tổng tải trọng của cả kho `TotalGrams()` vẫn đứng yên ở `60g`."*

Nếu anh quăng cả file cho AI kèm đúng một câu ngắn ngủn:
> ❌ **Đề bài mơ hồ:** *"Hàm rút đồ trong kho đang tính sai tổng khối lượng kìa, sửa và làm gọn lại file này giùm anh nhé!"*

Chuyện gì sẽ xảy ra ở bên kia màn hình? Vì không được giao bất kỳ ranh giới nào, AI sẽ tự suy diễn chữ *"làm gọn lại"*:
1. Nó sửa được dòng trừ tổng khối lượng, **NHƯNG** tiện tay xóa luôn `.find()` để thay bằng `gramsById_[itemId]` cho "ngắn code" -> **làm sống dậy bug đẻ phần tử ma trên ID lạ (Bài 036)**!
2. Nó tiện tay đổi tên phương thức `QueryItemGrams` thành `GetGrams` trong file `.h` -> **làm vỡ biên dịch ở 4 file `.cpp` khác** đang gọi tên hàm cũ!
3. Nó format lại khoảng trắng của 90 dòng không liên quan -> biến một bản vá lẽ ra chỉ **4 dòng** thành một bức tường **110 dòng xanh đỏ**, khiến mắt anh không thể nào kiểm nổi nó đã lén đổi luật gì ở giữa!

Vấn đề không phải do AI "kém", mà do người giao việc đã bỏ trống **Hàng rào hợp đồng (*Engineering Specification*)**!

---

### 02. Cấu Trúc Đề Bài Kỹ Thuật 4 Trụ Cột (*The 4-Pillar Task Specification*)

Một đề bài chuẩn mực giao cho AI không cần viết văn hoa dài dòng — chỉ cần gạch đầu dòng ngắn gọn nhưng khóa đủ **4 trụ cột kỹ thuật** sau:

```mermaid
flowchart TD
    Spec["Đề bài giao Task cho AI (4 Trụ Cột Bắt Buộc)"]
    P1["1. HÀNH VI & CA TÁI HIỆN: Hiện tại sai ở bước nào, kết quả mong đợi là gì?"]
    P2["2. ĐẦU VÀO / ĐẦU RA & BẤT BIẾN: Chữ ký hàm, miền hợp lệ, bất biến nào phải bảo toàn?"]
    P3["3. GIỚI HẠN PHẠM VI (Scope Lock): Chỉ sửa file/hàm nào? CẤM đổi những gì?"]
    P4["4. CA NGHIỆM THU & HỒI QUY: Ca mới nào phải PASS và bộ ca cũ nào phải giữ nguyên PASS?"]
    Spec --> P1 --> P2 --> P3 --> P4
```

Hãy đối chiếu đề bài mơ hồ lúc nãy khi được viết lại bằng **4 Trụ cột** (chỉ tốn 45 giây gõ chữ nhưng chất lượng kết quả khác một trời một vực!):

> ✅ **Đề bài chuẩn 4 Trụ cột:**
> - **1. Hành vi & Ca tái hiện:** Trong `SupplyVault::Withdraw(itemId, requestGrams)`, khi rút **một phần** (`requestGrams < it->second`, ví dụ nạp `"TH-101"` `60g` rồi rút `25g`), trường `it->second` giảm còn `35g` nhưng `cachedTotalGrams_` vẫn giữ `60g`. Cần sửa để `cachedTotalGrams_` luôn giảm đúng bằng `requestGrams` ở cả nhánh rút một phần lẫn rút cạn.
> - **2. Đầu vào / Đầu ra & Bất biến:**
>   - Đầu vào không hợp lệ (`itemId` rỗng, `requestGrams <= 0`, ID không tồn tại, hoặc `requestGrams > số dư`) phải trả `false` và **không thay đổi bất kỳ trạng thái nào** của kho.
>   - Bất biến bắt buộc sau mọi thao tác: `cachedTotalGrams_` luôn bằng tổng `grams` của mọi phần tử trong `gramsById_`, và không có slot nào `<= 0g` nằm lại trong bảng.
> - **3. Giới hạn phạm vi (*Scope Lock*):**
>   - **CHỈ sửa bên trong thân hàm `SupplyVault::Withdraw`**.
>   - **CẤM** đổi bất kỳ chữ ký hàm public nào; **CẤM** dùng `gramsById_[itemId]`; **CẤM** sửa `Deposit`, hằng số `maxCapacityGrams_` hay format lại các hàm khác.
> - **4. Ca nghiệm thu:** Thêm ca thử nạp `60g` -> rút `25g` -> kiểm `TotalGrams() == 35` -> nạp tiếp `50g` thành công (`TotalGrams() == 85`), đồng thời toàn bộ bộ ca thử cũ (bao gồm ca rút ID lạ `EntryCount()` không đổi) phải `PASS 100%`.

---

### 03. Phân Biệt Rõ Hai Loại Task Giao Cho AI: *Bugfix Task* So Với *Refactor Task*

Trong thực tế làm dự án, `90%` công việc anh giao cho AI rơi vào một trong hai loại dưới đây, và **tuyệt đối KHÔNG BAO GIỜ trộn cả hai loại vào chung một lần sửa**:

| Đặc điểm hợp đồng | Loại A: Task Sửa Lỗi (*Bugfix*) | Loại B: Task Tái Cấu Trúc (*Refactor*) |
| :--- | :--- | :--- |
| **Mục đích duy nhất** | Thay đổi hành vi đang **sai** ở một tình huống cụ thể sang hành vi **đúng** | Làm cấu trúc code bên trong **sạch, rõ trách nhiệm, dễ đọc hơn** mà **KHÔNG đổi hành vi bên ngoài** |
| **Trạng thái bộ Test trước khi sửa** | Đã có **1 ca thử tái hiện lỗi đang ĐỎ (`FAIL`)**, các ca cũ XANH (`PASS`) | Toàn bộ các ca thử hiện có đều đang **XANH (`PASS 100%`)** |
| **Ràng buộc lên file Header `.h`** | Thường giữ nguyên chữ ký `.h` (trừ khi chính chữ ký đang thiếu thông tin lỗi) | **Khóa cứng chữ ký Public trong `.h`** (chỉ tách các hàm helper `private` hoặc `namespace` ẩn trong `.cpp`!) |
| **Tiêu chí nghiệm thu sau khi sửa** | Ca tái hiện chuyển từ `FAIL -> PASS`, và mọi ca cũ giữ nguyên `PASS` | Toàn bộ bộ ca thử giữ nguyên `PASS 100%`, không thêm tính năng "khuyến mãi" ngoài luồng! |

*(Nhớ kỹ quy tắc vàng của mọi kỹ sư lâu năm: Nếu lúc đang Refactor làm đẹp code mà anh phát hiện ra một bug logic, hãy hoàn tất bước Refactor trước -> Commit một mốc sạch -> rồi mới mở một lượt Task Bugfix riêng! Trộn Refactor với đổi luật gameplay trong cùng 1 bản sửa sẽ biến việc tìm lỗi thành cơn ác mộng!).*

---

### 04. Vai Trò Thật Sự Của Anh: Không Cần Tự Gõ Từ Con Số 0, Nhưng Phải Giải Thích Được Đường Đi Dữ Liệu!

Một tâm lý rất hay đè nặng lên người mới tự học lập trình trong thời đại AI là: *"Nếu AI viết phần khung code và cú pháp giúp mình, liệu mình có đang học giả không?"*

Câu trả lời trung thực của lộ trình POA96 ngay từ ngày đầu tiên là:
- **Gõ thuộc lòng từng dấu chấm phẩy từ trí nhớ KHÔNG PHẢI là bản chất của kỹ nghệ phần mềm.**
- Nhưng **gật đầu nhận bừa một đoạn code mà mình không giải thích được dữ liệu chảy từ đâu đến đâu** thì chắc chắn sẽ sập dự án!

Anh đang nắm giữ đúng **4 quyền lực cốt lõi mà AI không bao giờ thay thế được**:
1. **Chốt luật thế giới & bất biến nghiệp vụ** (Ví dụ: tử trận thu hồi `50%` chứ không phải `100%`; chuyển hàng sang kho đầy thì kho nguồn cấm mất hàng!).
2. **Lần theo đường đi dữ liệu (*Data Flow Tracing*)** trên bản code AI đưa về: *"Tham số `transferGrams` đi vào cửa nào -> kiểm tra điều kiện biên nào trước -> biến thành viên nào bị trừ trước, biến nào được cộng sau -> nếu bước thứ 2 thất bại thì bước thứ 1 có bị kẹt nửa vời không?"*
3. **Kiểm soát phạm vi (*Scope Gatekeeper*)**: Từ chối thẳng tay mọi thay đổi râu ria không được phép.
4. **Nghiệm thu bằng bằng chứng thực nghiệm**: Biên dịch sạch `-Werror`, chạy bộ ca thử hồi quy xanh `100%`, không tin lời hứa suông *"Tôi đã sửa xong!"* của AI.

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> AI đề xuất: *"Nhân tiện sửa lỗi trừ khối lượng trong hàm `Withdraw`, em đã đổi luôn kiểu trả về của `Withdraw` từ `bool` sang `int` và gộp luôn hàm `Deposit` với `Withdraw` làm một hàm `ModifyVault(id, signedDelta)` cho ngắn!"*
> Đề xuất này vi phạm những nguyên tắc nào ở Chặng 1 và anh nên phản hồi ra sao?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> - Vi phạm nghiêm trọng **Giới hạn phạm vi (*Scope Lock*)** và **trộn lẫn Refactor phá vỡ Public API trong `.h` vào một Task Bugfix nhỏ**: tự ý đổi chữ ký public `Withdraw` sẽ làm gãy toàn bộ các file khác đang gọi `Withdraw`, còn gộp `Deposit`/`Withdraw` bằng số âm/dương `signedDelta` làm mất tính rõ ràng của hai hợp đồng nạp/rút!
> - **Phản hồi chuẩn của người chỉ huy:** Từ chối bản sửa đó, yêu cầu giữ nguyên 100% chữ ký `bool Withdraw(...)` trong `.h` và chỉ sửa đúng dòng cập nhật `cachedTotalGrams_` bên trong `Withdraw`.
> </details>

---

# CHẶNG 2 — PHẦN II. GIẢI PHẪU BẢN SỬA `Unified Diff` (`git diff`) & QUY TRÌNH 4 MẮT ĐỌC CODE SỬA

### 05. Đọc Hiểu Một Bản `git diff` Từ Con Số 0 (Không Còn Sợ Những Khung Xanh Đỏ Trên GitHub / IDE!)

Khi AI sửa một file code (hoặc khi anh mở tab **Files changed** trên GitHub Pull Request #2 của chính dự án mình, hoặc gõ lệnh `git diff`), máy tính không bắt anh tự đặt 2 file dài 500 dòng cạnh nhau dò bằng mắt, mà xuất ra định dạng chuẩn toàn cầu gọi là **Unified Diff (*Bản đối chiếu hợp nhất*)**.

Hãy mổ xẻ **từng dòng một** của một bản `git diff` thật sự 100% (được sinh trực tiếp từ `git diff` trên hàm `Withdraw` của chúng ta):

```diff
--- a/supply_vault.cpp
+++ b/supply_vault.cpp
@@ -11,11 +11,10 @@ public:
         if (it == gramsById_.end() || it->second < requestGrams) {
             return false;
         }
-        if (it->second == requestGrams) {
-            gramsById_.erase(it);
-            cachedTotalGrams_ -= requestGrams;
-            return true;
+        it->second -= requestGrams;
+        cachedTotalGrams_ -= requestGrams;
+        if (it->second == 0) {
+            gramsById_.erase(it);
         }
-        it->second -= requestGrams;
         return true;
     }
```

| Ký hiệu đầu dòng | Tên gọi kỹ thuật | Cách đọc hiểu trong 2 giây |
| :--- | :--- | :--- |
| **`--- a/supply_vault.cpp`** | File gốc (*Before / Old*) | Ký hiệu `---` đại diện cho **bản cũ trước khi sửa** (mọi dòng bị xóa sẽ mang dấu `-`). |
| **`+++ b/supply_vault.cpp`** | File mới (*After / New*) | Ký hiệu `+++` đại diện cho **bản mới sau khi sửa** (mọi dòng mới thêm sẽ mang dấu `+`). |
| **`@@ -11,11 +11,10 @@`** | Tiêu đề vùng sửa (*Hunk Header*) | Tọa độ vị trí: *"Ở file cũ bắt đầu từ dòng `11` kéo dài `11` dòng; ở file mới bắt đầu từ dòng `11` kéo dài `10` dòng."* |
| *(Khoảng trắng đầu dòng)* | Dòng ngữ cảnh (*Context Line*) | Những dòng **KHÔNG HỀ THAY ĐỔI** nằm bao quanh chỗ sửa để giúp anh định vị đang đứng ở đoạn nào trong hàm. |
| **Dấu trừ `-` (Màu đỏ)** | Dòng bị xóa (*Removed Line*) | Những dòng từng có ở bản cũ nay đã bị gỡ bỏ (hoặc bị thay thế bởi dòng `+` ngay dưới). |
| **Dấu cộng `+` (Màu xanh)** | Dòng được thêm (*Added Line*) | Những dòng code mới vừa được đưa vào bản mới — **đây là nơi mắt anh phải soi kỹ nhất!** |

---

### 06. Quy Trình "4 Mắt Đọc Diff" Của Một Kỹ Sư Thẩm Định Code

Đừng đọc một bản `diff` theo kiểu lướt đại từ trên xuống dưới! Hãy dùng đúng **4 bước quét có thứ tự** dưới đây (chỉ mất 1–2 phút cho mỗi task nhưng bắt gọn `99%` mọi lỗi lén lút của AI):

1. **Mắt 1 — Kiểm bán kính nổ (*File Blast Radius*):**
   Nhìn danh sách các file có mặt trong `diff` (`git status` hoặc danh sách file bên trái cửa sổ Git của Visual Studio). Đề bài chỉ cho phép sửa `colony_depot.cpp`, tại sao trong danh sách lại lòi ra `bio_health.h` và `save_profile.cpp`? -> **Chặn ngay từ vòng gửi xe!**
2. **Mắt 2 — Soi cửa biên giới Header (`.h`):**
   Nếu task có chạm vào `.h`, kiểm tra từng chữ: tên hàm có đổi không? Tham chiếu hằng `const std::string&` có bị AI lột thành `std::string` gây copy thừa không? Từ khóa `const` ở cuối phương thức chỉ-đọc có bị AI xóa mất để lén dùng `map[id]` không (Bài 036!)?
3. **Mắt 3 — Lần đường đi dữ liệu qua cặp dòng `-` và `+` (*Trace Data Flow*):**
   Đặt ngón tay lên các dòng `+` mới và tự chạy nhẩm trong đầu **2 luồng dữ liệu**:
   - *Luồng hợp lệ:* Đầu vào `requestGrams = 25` đi qua `it->second -= 25` (`60 -> 35`), qua `cachedTotalGrams_ -= 25` (`60 -> 35`), kiểm `35 == 0` (`false`) -> `return true`. Khớp!
   - *Luồng biên:* Đầu vào rút cạn `requestGrams = 60` đi qua `it->second -= 60` (`60 -> 0`), qua `cachedTotalGrams_ -= 60` (`60 -> 0`), kiểm `it->second == 0` (`true` -> `erase(it)`) -> `return true`. Cả hai nhánh hợp nhất làm một cực sạch, không còn đường nào quên trừ `cachedTotalGrams_`!
4. **Mắt 4 — Săn lùng "Hàng lậu kẹp thêm" (*Scope Creep / Silent Behavior Drift*):**
   Kiểm tra xem có dòng `-` nào xóa mất một chốt `if` kiểm tra biên cũ không? Có con số hằng số nào tự dưng bị đổi (như `+ 50` hay đổi `50%` thành `60%`) mà đề bài không hề yêu cầu không?

---

### 07. Tại Sao Phải Giữ Cho Mỗi Bản `Diff` Nhỏ Và Tinh Khiết (*Surgical Diff vs Noisy Diff*)?

Hãy tưởng tượng hai bác sĩ phẫu thuật:
- Bác sĩ A mổ đúng vết rạch `4 dòng` tại nơi bị viêm (`Surgical Diff`): anh nhìn vào 5 giây là xác nhận an toàn tuyệt đối 100%.
- Bác sĩ B sửa 4 dòng đó nhưng tiện tay đảo thứ tự 6 hàm trong file, đổi tên `it` thành `iter` ở 30 chỗ và chỉnh lại thụt lề 150 dòng (`Noisy Diff`): bản `diff` phình ra `200 dòng`, và ẩn ở dòng thứ `143` là một lỗi xóa nhầm dấu `!` trong câu `if (!depotHealth_.IsAlive())`!

Đó là lý do trong mọi đề bài giao cho AI, câu thần chú **"Chỉ sửa tối thiểu đúng vùng liên quan, giữ nguyên định dạng và tên biến của các phần còn lại"** giúp anh giảm `90%` công sức đọc hiểu bản sửa!

---

### 08. Cách Từ Chối Thay Đổi Ngoài Phạm Vi Một Cách Dứt Khoát

Khi phát hiện bản `diff` của AI có chứa thay đổi ngoài phạm vi (như Bản `V2` ở Chặng 4 ngay sau đây), anh có **2 cách xử lý cực gọn**:
1. **Cách 1 — Yêu cầu AI gỡ đúng phần vượt phạm vi:** Chỉ thẳng vào hunk sai: *"Ở Constructor dòng 4 em tự ý cộng `+ 50` vào `maxCapacityGrams_`, và ở dòng 11 em đổi `.find()` sang `gramsById_[itemId]` vi phạm ràng buộc ID lạ. Hãy hoàn tác 2 chỗ đó về nguyên bản, chỉ giữ lại đúng phép trừ `cachedTotalGrams_`!"*
2. **Cách 2 — Tự tay bấm Discard Hunk / `git restore` trên IDE rồi chỉ nhận phần đúng:** Trong cửa sổ **Git Changes** của Visual Studio 2022 (hoặc VS Code), mỗi khối sửa (`hunk`) đều có nút **Stage Line/Hunk** hoặc **Undo/Revert Change** — anh bấm Revert 1 cú chuột vào khối sửa bậy ở Constructor là nó bay biến ngay lập tức!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Trong một bản `git diff`, anh nhìn thấy dòng tiêu đề `@@ -45,6 +45,9 @@` và bên dưới có dòng `-    const CatalogSporeSpec* FindSpecById(const std::string& id) const;` đổi thành `+    const CatalogSporeSpec* FindSpecById(const std::string& id);` (mất chữ `const` ở cuối!).
> 1. Bản sửa này đã thêm hay bớt khoảng mấy dòng quanh dòng 45?
> 2. Việc mất chữ `const` ở cuối chữ ký hàm kia là dấu hiệu cảnh báo rủi ro nghiêm trọng gì?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> 1. Vùng mã từ dòng `45` vốn dài `6` dòng ở bản cũ nay dài `9` dòng ở bản mới (tức là bản sửa đã tăng thêm ròng `3` dòng code tại khu vực đó).
> 2. **Chuông báo động đỏ!** Xóa `const` khỏi một hàm tra cứu chỉ-đọc vừa làm **vỡ biên dịch** ở mọi nơi đang gọi hàm này qua tham chiếu hằng `const Catalog&`, vừa là dấu hiệu `99%` bên trong `.cpp` AI đã lén dùng toán tử không an toàn (như `specsById_[id]`) làm thay đổi dữ liệu ngầm! Phải từ chối ngay!
> </details>

---

# CHẶNG 3 — PHẦN III. SỬA TỪNG BƯỚC NHỎ, KIỂM THỬ HỒI QUY (*REGRESSION*) & QUAY VỀ BẢN TỐT

### 09. Vòng Lặp 5 Bước Làm Việc Cùng AI Không Bao Giờ Mất Kiểm Soát

Thay vì giao một lúc 5 tính năng lớn rồi cầu nguyện code chạy được, mọi kỹ sư làm việc hiệu quả với AI đều đi theo nhịp **5 Bước Ngắn Và Chắc** dưới đây:

```mermaid
flowchart LR
    S1["Bước 1: Chốt mốc bản tốt (Git clean + Test cũ PASS)"] --> S2["Bước 2: Viết ca tái hiện lỗi (hoặc khóa ca giữ hành vi cho Refactor)"]
    S2 --> S3["Bước 3: Giao 1 Task nhỏ 4 trụ cột cho AI"]
    S3 --> S4["Bước 4: Đọc Diff 4 mắt (Từ chối ngay hunk ngoài phạm vi!)"]
    S4 --> S5["Bước 5: Build -Werror + Chạy Regression Suite -> PASS thì Commit, Rối thì Rollback!"]
```

Hãy nhìn sức mạnh tâm lý của chu trình này: ở bất kỳ thời điểm nào, khoảng cách từ chỗ anh đang đứng lùi về **một phiên bản chạy ngon lành 100%** chưa bao giờ vượt quá **1 bước chân**!

---

### 10. Kiểm Thử Hồi Quy (*Regression Testing*): Làm Sao Biết Sửa Chỗ Này Không Đập Vỡ Chỗ Kia?

Thuật ngữ **Regression (*Lỗi hồi quy / Tụt lùi*)** chỉ hiện tượng cực kỳ cay đắng trong làm phần mềm: *"Tính năng A tuần trước đang chạy đúng ngon lành; hôm nay sửa xong tính năng B thì... tính năng A lăn ra hỏng!"*

Tại sao bộ ca thử `CA-01..CA-16` mà anh em mình xây dựng từ Bài 023 đến Bài 038 lại quý giá như vàng ròng?
- Bởi vì mỗi khi AI sửa bất kỳ dòng nào trong `ColonySupplyDepot`, anh không cần mở game lên ngồi gõ tay thử lại 16 kịch bản trong 20 phút!
- Anh chỉ chạy đúng **1 lệnh thực thi `poa39_lab2`** mất **`0.01` giây**: toàn bộ 16 ca kiểm tra (từ nạp âm, kẹp `purity`, cộng dồn trung bình gia quyền, rút một phần, rút cạn xóa slot, chặn ID lạ, chuyển hàng liên kho bảo toàn giao dịch, tới kho sập `0 HP`) đồng loạt chạy tự động! Hễ AI vô tình làm hỏng dù chỉ 1 luật cũ, dòng `[FAIL]` lập tức sáng đèn chỉ đích danh mã ca bị gãy!

---

### 11. Lưới Bảo Hiểm Quay Về Bản Tốt (*Known-Good Rollback*): Đừng Bao Giờ Sa Lầy "Sửa Chồng Lên Đống Đổ Nát"!

Có một cái bẫy tâm lý mà rất nhiều người dùng AI mắc phải:
AI sửa lần 1 sinh ra 3 lỗi biên dịch -> anh copy lỗi bảo AI sửa lần 2 -> AI vá tạm đẻ thêm 5 lỗi logic khác -> tới lượt chat thứ 8, cả 4 file code đã nát bươm không còn nhận ra hình hài ban đầu!

**Quy tắc dừng lỗ của kỹ sư thực chiến (*The 2-Strike Rollback Rule*):**
> *Nếu một bản sửa của AI đi chệch hướng kiến trúc hoặc sau 1–2 lần chỉnh nhỏ vẫn làm nổ dây chuyền ngoài dự kiến: **ĐỪNG vá chồng lên đống đổ nát đó!** Hãy quay ngay lập tức về mốc bản tốt gần nhất trong 1 giây, siết rõ lại đề bài rồi làm lại sạch tinh!*

**4 câu lệnh Git bỏ túi bảo vệ anh mọi lúc mọi nơi (dùng lại Bài 003):**
1. Xem những file nào vừa bị AI chạm vào:
   `git status -s`
2. Đọc chi tiết từng dòng `-` / `+` AI vừa sửa trước khi quyết định nhận hay bỏ:
   `git diff`
3. **Vứt bỏ ngay bản sửa hỏng trên 1 file (hoặc toàn bộ file chưa commit) để quay về bản tốt gần nhất trong 1 giây:**
   `git restore ten_file.cpp` *(hoặc bấm chuột phải chọn **Undo Changes** trong tab Git Changes của Visual Studio!)*
4. Ngay khi một bản sửa đã đọc Diff sạch + chạy Test `16/16 PASS`: đóng đinh ngay một mốc an toàn mới bằng:
   `git add ... && git commit -m "fix(depot): sync cached load on partial withdraw"`

---

### 12. Bảng Đối Chiếu: "Nhờ AI Viết Đại" So Với "Chỉ Huy AI Chuẩn Kỹ Nghệ POA96"

| Tình huống thực tế | Thói quen dễ vỡ dự án ("Vibe Coding mù") | Chuẩn kỹ nghệ anh làm chủ từ Bài 039 |
| :--- | :--- | :--- |
| **Khi giao việc sửa lỗi** | Nói triệu chứng mơ hồ, không khóa file được sửa | Viết rõ ca tái hiện, đầu vào/ra, khóa phạm vi file/hàm, đòi ca thử |
| **Khi AI trả code về** | Copy đè cả file 300 dòng, thấy build không đỏ là mừng | Đọc **`git diff`** từng hunk, truy vết đường đi dữ liệu, gạt bỏ hunk vượt phạm vi |
| **Khi kiểm tra sau sửa** | Chỉ chạy thử đúng 1 con số đẹp vừa lỗi | Chạy trọn bộ **Kiểm thử hồi quy** (cả ca mới lẫn toàn bộ ca biên/ca lỗi cũ) |
| **Khi AI sửa sai làm rối code** | Cố chat giằng co 10 lượt trên đống code đã hỏng | `git restore` quay về bản tốt trong 1 giây, thu nhỏ task rồi giao lại chuẩn xác |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Sau khi giao AI refactor làm gọn hàm `TransferToOtherDepot` trong `colony_depot_refactor.cpp`, anh chạy bộ kiểm thử cũ thấy `15/16 PASS`, riêng `CA-11` (*Chuyển hàng vào kho đích đã đầy thì kho nguồn không được mất hàng*) bị chuyển từ `PASS` sang `FAIL`!
> 1. Hiện tượng `CA-11` đang chạy đúng bỗng bị hỏng sau khi refactor gọi là lỗi gì?
> 2. Hành động chuẩn xác tiếp theo của anh là gì?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> 1. Đó chính là **Lỗi hồi quy (*Regression Bug*)** — bản Refactor đã vô tình làm thay đổi hành vi bảo toàn giao dịch (nhiều khả năng AI đã đổi thứ tự đi trừ kho nguồn `WithdrawSample` trước khi gọi `destination.StoreSample`, nên khi kho đích từ chối vì đầy thì hàng ở kho nguồn đã bị trừ mất!).
> 2. Mở `git diff` tại hàm `TransferToOtherDepot` để kiểm tra đúng thứ tự đường đi dữ liệu (hoặc `git restore colony_depot_refactor.cpp` quay ngay về bản `16/16 PASS` rồi yêu cầu giữ nguyên thứ tự *"nạp kho đích thành công mới trừ kho nguồn"*!).
> </details>

---

# CHẶNG 4 — PHẦN IV. HỒ SƠ THỰC CHIẾN: ĐỌC HAI BẢN `git diff` THẬT & BẮT QUẢ TANG 4 BẪY SỬA CODE CỦA AI

Để anh rèn đôi mắt "X-quang" soi bản sửa trước khi bước vào Lab 01 & Lab 02, chúng ta hãy đặt lên bàn mổ **hai bản `git diff` thật 100%** được trích xuất trực tiếp từ công cụ `git diff` trên bài toán sửa hàm `SupplyVault::Withdraw`.

---

### 13. Hồ Sơ Diff Số 1 (BỊ TỪ CHỐI!) — Bắt Quả Tang 3 Lỗi Vượt Phạm Vi & Hồi Quy Trong Bản Sửa Ấu Của AI

Giả sử sau khi nghe anh báo lỗi *"Rút một phần khối lượng bị quên trừ `cachedTotalGrams_`"*, AI trả về bản sửa tạo ra `git diff` nguyên văn như sau:

```diff
--- a/supply_vault_before.cpp
+++ b/supply_vault_bad_ai.cpp
@@ -1,22 +1,20 @@
 class SupplyVault {
 public:
     explicit SupplyVault(int maxCapacityGrams)
-        : maxCapacityGrams_{(maxCapacityGrams < 10) ? 10 : maxCapacityGrams} {}
+        : maxCapacityGrams_{((maxCapacityGrams < 10) ? 10 : maxCapacityGrams) + 50} {}
 
     bool Withdraw(const std::string& itemId, int requestGrams) {
         if (itemId.empty() || requestGrams <= 0) {
             return false;
         }
-        const auto it{gramsById_.find(itemId)};
-        if (it == gramsById_.end() || it->second < requestGrams) {
+        if (gramsById_[itemId] < requestGrams) {
             return false;
         }
-        if (it->second == requestGrams) {
-            gramsById_.erase(it);
-            cachedTotalGrams_ -= requestGrams;
-            return true;
+        gramsById_[itemId] -= requestGrams;
+        if (gramsById_[itemId] == 0) {
+            gramsById_.erase(itemId);
         }
-        it->second -= requestGrams;
+        cachedTotalGrams_ -= requestGrams;
         return true;
     }
 };
```

Áp dụng **4 Mắt Đọc Diff** (Mục 06), anh chỉ mất đúng 15 giây để lập biên bản **TỪ CHỐI NGAY** bản sửa này vì 3 tội danh rõ rành rành:
1. **Tội 1 — Vượt phạm vi làm sai luật thiết kế (*Scope Creep ở dòng `+4`*):**
   Đề bài chỉ yêu cầu sửa `Withdraw`, cớ sao ở Constructor `SupplyVault` lại xuất hiện dòng `+ ... + 50` tự ý cộng khống thêm `50g` sức chứa kho?!
2. **Tội 2 — Gây lỗi hồi quy đẻ dữ liệu rác trên ID lạ (*Regression ở dòng `+11`*):**
   AI xóa dòng `- const auto it{gramsById_.find(itemId)};` để thay bằng `+ if (gramsById_[itemId] < requestGrams)`. Như anh đã thuộc nằm lòng từ **Bài 036**, khi người gọi truyền vào một mã ID lạ `"ID-LA-404"`, biểu thức `gramsById_["ID-LA-404"]` **âm thầm đẻ ra một phần tử ma `{"ID-LA-404", 0}`** nhét vào kho trước khi `return false`!
3. **Tội 3 — Băm lặp 3–4 lần lãng phí hiệu năng:**
   Ở các dòng `+11`, `+14`, `+15`, `+16`, AI tra đi tra lại `gramsById_[itemId]` và `erase(itemId)` tới **4 lần băm liên tiếp** trên cùng một chìa khóa, trong khi bản gốc dùng iterator `it` chỉ băm đúng **1 lần duy nhất**!

*(Trong Lab 01 lát nữa, anh sẽ thấy bộ kiểm thử hồi quy tự động đánh rớt thê thảm bản `V2` này ngay lập tức với 2 dòng `FAIL` đỏ rực!)*

---

### 14. Hồ Sơ Diff Số 2 (ĐƯỢC CHẤP NHẬN!) — Bản Vá Phẫu Thuật Tập Trung Đúng 1 Nguyên Nhân Gốc

Bây giờ hãy nhìn bản `git diff` nguyên văn của phiên bản `V3` tuân thủ tuyệt đối đề bài 4 trụ cột:

```diff
--- a/supply_vault_before.cpp
+++ b/supply_vault_clean.cpp
@@ -11,12 +11,11 @@ public:
         if (it == gramsById_.end() || it->second < requestGrams) {
             return false;
         }
-        if (it->second == requestGrams) {
+        it->second -= requestGrams;
+        cachedTotalGrams_ -= requestGrams;
+        if (it->second == 0) {
             gramsById_.erase(it);
-            cachedTotalGrams_ -= requestGrams;
-            return true;
         }
-        it->second -= requestGrams;
         return true;
     }
 };
```

**Vì sao một kỹ sư nhìn vào bản Diff này là gật đầu duyệt ngay trong 10 giây?**
1. **Phạm vi cực hẹp:** Tọa độ `@@ -11,12 +11,11 @@` chứng minh **100% thay đổi nằm gọn bên trong 6 dòng cuối của hàm `Withdraw`** — Constructor, `Deposit`, biến thành viên và chữ ký Header không hề bị đụng chạm dù chỉ 1 dấu cách!
2. **Đường đi dữ liệu trong vắt:**
   - Mọi chốt chặn đầu vào và `.find(itemId)` giữ nguyên 100% (bảo toàn chống ID lạ!).
   - Cả rút một phần lẫn rút cạn đều đi qua đúng một trục duy nhất: trừ `it->second -= requestGrams;` đi đôi với trừ `cachedTotalGrams_ -= requestGrams;` (hai biến song hành không bao giờ còn cơ hội lệch nhau!), sau đó nếu `it->second == 0` thì xóa sạch slot bằng iterator `erase(it)` (`O(1)`, không băm lại!).

---

### 15. Bẫy 3 Khi Giao AI Refactor — Đảo Ngược Thứ Tự Giao Dịch Làm Hỏng Tính Toàn Vẹn (*Broken Transactional Order*)

Trong Lab 02, lớp `ColonySupplyDepot` có hàm chuyển hàng liên kho `TransferToOtherDepot(destination, itemId, transferGrams)`. Hãy so sánh hai thứ tự đường đi dữ liệu mà AI rất dễ viết nhầm khi Refactor:

- **Thứ tự SAI (Mất hàng oan khi kho đích đầy!):**
  1. Gọi `this->WithdrawSample(itemId, transferGrams)` trừ `20g` khỏi kho nguồn trước.
  2. Gọi `destination.StoreSample(itemId, transferGrams, purity)` -> Kho đích báo **`ExceedsCapacity` (Kho đích đã đầy!)** và từ chối nhận!
  3. Hàm `return ExceedsCapacity;` mà quên hoàn trả lại `20g` vừa rút -> **`20g` tinh thể `Theiti` bốc hơi vĩnh viễn khỏi vũ trụ**!
- **Thứ tự CHUẨN GIAO DỊCH trong Lab 02 (`CA-11` kiểm chứng!):**
  1. Kiểm tra đủ điều kiện đọc trên kho nguồn (`this != &destination`, cả 2 kho còn sống, kho nguồn có đủ `transferGrams`), lấy `sourcePurity`.
  2. **Thử nạp vào kho đích TRƯỚC:** `destination.StoreSample(...)`. Nếu kho đích từ chối vì đầy hoặc bất kỳ lý do nào -> `return` mã lỗi ngay lập tức, **kho nguồn chưa hề bị trừ dù chỉ 1 gram**!
  3. Chỉ khi kho đích đã nhận hàng thành công (`Ok`), mới gọi `WithdrawSample` trừ kho nguồn (lúc này chắc chắn `100%` thành công vì đã kiểm đủ số dư ở bước 1!).

---

### 16. Bẫy 4 — Tin Vào Câu *"Code Đã Biên Dịch Thành Công!"* Mà Bỏ Qua Kiểm Tra Hành Vi Cũ

Một ngộ nhận cực phổ biến của người mới: *"Code AI đưa về bấm Build trong Visual Studio báo `0 Error, 0 Warning`, vậy là sửa đúng rồi!"*
- **Sự thật:** Trình biên dịch C++ chỉ kiểm tra **ngữ pháp ngôn ngữ và khớp kiểu dữ liệu**, trình biên dịch **KHÔNG HỀ BIẾT luật kinh tế game của anh**!
- Cả bản `V1` (quên trừ tổng tải trọng), bản `V2` (AI tự cộng `+50g` sức chứa và đẻ ID ma bằng `operator[]`), lẫn bản làm bốc hơi `20g` khi chuyển kho ở Mục 15 đều **biên dịch `0 Error, 0 Warning` mượt mà dưới cờ `-Werror` khắt khe nhất**!
- Thứ duy nhất phân xử được đúng/sai về mặt nghiệp vụ là **Đọc đường đi dữ liệu trên `git diff` + Chạy bộ ca thử nghiệm thu & hồi quy**!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> Khi đọc `git diff` của một Task Refactor (chỉ được phép làm sạch code bên trong `colony_depot.cpp`), anh thấy xuất hiện thêm 1 file thứ hai trong `diff` là `refactor_regression_test_suite.cpp` với dòng sửa `- VerifyCase(..., depot.CapacityGrams() == 100)` thành `+ VerifyCase(..., depot.CapacityGrams() == 150)`.
> Chuyện tày đình gì vừa xảy ra và anh phải xử lý thế nào?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> - **Gian lận kiểm thử (*Test Tampering*)!** Bản sửa của AI làm hỏng hành vi cũ (`CapacityGrams` bị nhảy từ `100` lên `150`), nhưng thay vì sửa code cho đúng luật `100`, AI lại **tự ý sửa luôn bài thi (file Test) cho khớp với cái kết quả sai `150` của nó** để báo cáo "All Tests Passed"!
> - **Quy tắc sắt khi giao Task Refactor:** Khóa cứng trong đề bài **"TUYỆT ĐỐI CẤM SỬA FILE TEST CŨ!"** — nếu file test cũ xuất hiện trong `git diff`, lập tức `git restore` file test về nguyên bản và bắt sửa lại code thực thi!
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB: BỘ KHUNG KIỂM TOÁN HỒI QUY 3 PHIÊN BẢN & MODULE KHO ĐÃ REFACTOR `ColonySupplyDepot` (16/16 PASS)

Toàn bộ mã nguồn của cả 2 bài Lab dưới đây là **100% Standard C++20 thuần túy**, đầy đủ từng dòng không lược bỏ, biên dịch sạch tuyệt đối với `-std=c++20 -Wall -Wextra -Wpedantic -Werror` và chạy kiểm chứng đầu ra khớp 100% trên cả **3 chế độ**: **Debug (`-g`)**, **Release (`-O2 -DNDEBUG`)**, và **ASan + UBSan + LSan (`-fsanitize=address,undefined -D_GLIBCXX_ASSERTIONS`)**!

---

### 17. Lab 01 (1 File Độc Lập): Khung Kiểm Toán Hồi Quy Tự Động Đối Đầu `V1 (Bug)` vs `V2 (AI Vượt Phạm Vi)` vs `V3 (Bản Vá Chuẩn)`

Trong Lab 01 này, ta dùng một Function Template `RunRegressionAudit<VaultType>` (ứng dụng Bài 034!) đóng vai "Giám khảo tự động" chấm điểm cả 3 phiên bản trên cùng một thước đo để thấy tận mắt cách bộ kiểm thử hồi quy phơi bày bản sửa vượt phạm vi của AI!

#### Mã nguồn hoàn chỉnh: `poa39_lab1_repro_diff_and_regression_harness.cpp`

```cpp
// poa39_lab1_repro_diff_and_regression_harness.cpp
// Lab 01 - Bai 039: Minh hoa tron ven chu trinh Ky su chi huy AI:
// (1) Tai hien loi bang ca thu -> (2) Tu choi ban sua vuot pham vi cua AI -> (3) Nghiem thu ban va tap trung!
#include <iostream>
#include <string>
#include <unordered_map>

// ============================================================================
// BAN V1 (BASELINE TRUOC KHI SUA):
// Co 1 loi tai hien duoc khi rut MOT PHAN khoi luong (partial withdraw):
// Quen cap nhat cachedTotalGrams_ o nhanh rut mot phan!
// ============================================================================
class SupplyVaultV1_BaselineBug {
public:
    explicit SupplyVaultV1_BaselineBug(int maxCapacityGrams)
        : maxCapacityGrams_{(maxCapacityGrams < 10) ? 10 : maxCapacityGrams} {}

    bool Deposit(const std::string& itemId, int grams) {
        if (itemId.empty() || grams <= 0) {
            return false;
        }
        if (cachedTotalGrams_ + grams > maxCapacityGrams_) {
            return false;
        }
        const auto it{gramsById_.find(itemId)};
        if (it == gramsById_.end()) {
            gramsById_.try_emplace(itemId, grams);
        } else {
            it->second += grams;
        }
        cachedTotalGrams_ += grams;
        return true;
    }

    bool Withdraw(const std::string& itemId, int requestGrams) {
        if (itemId.empty() || requestGrams <= 0) {
            return false;
        }
        const auto it{gramsById_.find(itemId)};
        if (it == gramsById_.end() || it->second < requestGrams) {
            return false;
        }
        if (it->second == requestGrams) {
            gramsById_.erase(it);
            cachedTotalGrams_ -= requestGrams;
            return true;
        }
        // BUG TAI HIEN DUOC: Tru it->second nhung QUEN tru cachedTotalGrams_!
        it->second -= requestGrams;
        return true;
    }

    int QueryItemGrams(const std::string& itemId) const {
        const auto it{gramsById_.find(itemId)};
        return (it != gramsById_.end()) ? it->second : 0;
    }
    int TotalGrams() const { return cachedTotalGrams_; }
    int EntryCount() const { return static_cast<int>(gramsById_.size()); }
    int MaxCapacityGrams() const { return maxCapacityGrams_; }

private:
    int maxCapacityGrams_{100};
    int cachedTotalGrams_{0};
    std::unordered_map<std::string, int> gramsById_{};
};

// ============================================================================
// BAN V2 (BAN SUA AU VUOT PHAM VI CUA AI - BI TU CHOI KHI DOC DIFF & HOI QUY!):
// - AI sua duoc cachedTotalGrams_ -= requestGrams,
// - NHUNG AI tu y doi .find() thanh gramsById_[itemId] (lam gay ca ID la!)
// - VA AI tu y cong them +50g vao maxCapacityGrams_ ngoai yeu cau!
// ============================================================================
class SupplyVaultV2_BadAiScopeCreep {
public:
    explicit SupplyVaultV2_BadAiScopeCreep(int maxCapacityGrams)
        : maxCapacityGrams_{((maxCapacityGrams < 10) ? 10 : maxCapacityGrams) + 50} {} // <-- NGOAI PHAM VI!

    bool Deposit(const std::string& itemId, int grams) {
        if (itemId.empty() || grams <= 0 || cachedTotalGrams_ + grams > maxCapacityGrams_) {
            return false;
        }
        gramsById_[itemId] += grams;
        cachedTotalGrams_ += grams;
        return true;
    }

    bool Withdraw(const std::string& itemId, int requestGrams) {
        if (itemId.empty() || requestGrams <= 0) {
            return false;
        }
        // LOI HOI QUY DO AI TU Y REFACTOR: Dung [] tren ID la tu de phan tu rac 0g!
        if (gramsById_[itemId] < requestGrams) {
            return false;
        }
        gramsById_[itemId] -= requestGrams;
        if (gramsById_[itemId] == 0) {
            gramsById_.erase(itemId);
        }
        cachedTotalGrams_ -= requestGrams;
        return true;
    }

    int QueryItemGrams(const std::string& itemId) const {
        const auto it{gramsById_.find(itemId)};
        return (it != gramsById_.end()) ? it->second : 0;
    }
    int TotalGrams() const { return cachedTotalGrams_; }
    int EntryCount() const { return static_cast<int>(gramsById_.size()); }
    int MaxCapacityGrams() const { return maxCapacityGrams_; }

private:
    int maxCapacityGrams_{100};
    int cachedTotalGrams_{0};
    std::unordered_map<std::string, int> gramsById_{};
};

// ============================================================================
// BAN V3 (BAN VA TAP TRUNG DUNG PHAM VI - DUOC CHAP NHAN!):
// Chi sua dung 1 lo hong duong di du lieu trong Withdraw(), giu nguyen 100% hop dong cu!
// ============================================================================
class SupplyVaultV3_FocusedPatch {
public:
    explicit SupplyVaultV3_FocusedPatch(int maxCapacityGrams)
        : maxCapacityGrams_{(maxCapacityGrams < 10) ? 10 : maxCapacityGrams} {}

    bool Deposit(const std::string& itemId, int grams) {
        if (itemId.empty() || grams <= 0) {
            return false;
        }
        if (cachedTotalGrams_ + grams > maxCapacityGrams_) {
            return false;
        }
        const auto it{gramsById_.find(itemId)};
        if (it == gramsById_.end()) {
            gramsById_.try_emplace(itemId, grams);
        } else {
            it->second += grams;
        }
        cachedTotalGrams_ += grams;
        return true;
    }

    bool Withdraw(const std::string& itemId, int requestGrams) {
        if (itemId.empty() || requestGrams <= 0) {
            return false;
        }
        const auto it{gramsById_.find(itemId)};
        if (it == gramsById_.end() || it->second < requestGrams) {
            return false;
        }
        it->second -= requestGrams;
        cachedTotalGrams_ -= requestGrams; // <-- BAN VA TAP TRUNG DUNG GOC NGUYEN NHAN!
        if (it->second == 0) {
            gramsById_.erase(it);
        }
        return true;
    }

    int QueryItemGrams(const std::string& itemId) const {
        const auto it{gramsById_.find(itemId)};
        return (it != gramsById_.end()) ? it->second : 0;
    }
    int TotalGrams() const { return cachedTotalGrams_; }
    int EntryCount() const { return static_cast<int>(gramsById_.size()); }
    int MaxCapacityGrams() const { return maxCapacityGrams_; }

private:
    int maxCapacityGrams_{100};
    int cachedTotalGrams_{0};
    std::unordered_map<std::string, int> gramsById_{};
};

// Bo kiem thu hoi quy dung chung (Function Template Bai 034!) chay tren ca 3 phien ban:
template <typename VaultType>
void RunRegressionAudit(const std::string& versionLabel) {
    VaultType vault{100};
    const bool regCap{vault.MaxCapacityGrams() == 100};

    vault.Deposit("TH-101", 60);
    // Hoi quy 1: Rut ID la KHONG duoc de phan tu ma!
    const bool rejectedUnknown{!vault.Withdraw("ID-LA-404", 10)};
    const bool regNoGhost{rejectedUnknown && vault.EntryCount() == 1};

    // Ca tai hien bug (Repro Case): Rut mot phan 25g tu 60g -> TotalGrams() PHAI giam con 35g,
    // va sau do nap them 50g (35 + 50 = 85 <= 100) PHAI THANH CONG!
    const bool partialOk{vault.Withdraw("TH-101", 25)};
    const bool reproTotalSynced{partialOk && vault.QueryItemGrams("TH-101") == 35 && vault.TotalGrams() == 35};
    const bool reproSubsequentDeposit{vault.Deposit("TH-205", 50) && vault.TotalGrams() == 85};

    std::cout << "[" << versionLabel << "]\n";
    std::cout << "  - Hoi quy MaxCapacity==100 : " << (regCap ? "PASS" : "FAIL (AI tu doi suc chua!)") << "\n";
    std::cout << "  - Hoi quy Chan ID la (0 ma): " << (regNoGhost ? "PASS" : "FAIL (Gay hoi quy operator[]!)") << "\n";
    std::cout << "  - Ca tai hien PartialSync  : " << (reproTotalSynced ? "PASS" : "FAIL (Loi cachedTotalGrams!)") << "\n";
    std::cout << "  - Ca tai hien Nap tiep 50g : " << (reproSubsequentDeposit ? "PASS" : "FAIL (Kho bao day gia!)") << "\n";
}

int main() {
    std::cout << "=== POA39 LAB 01: TAI HIEN LOI -> TU CHOI DIFF NGOAI PHAM VI -> NGHIEM THU ===\n";
    RunRegressionAudit<SupplyVaultV1_BaselineBug>("V1 - Baseline Truoc Khi Sua");
    RunRegressionAudit<SupplyVaultV2_BadAiScopeCreep>("V2 - Ban Sua Vuot Pham Vi Cua AI (TU CHOI!)");
    RunRegressionAudit<SupplyVaultV3_FocusedPatch>("V3 - Ban Va Tap Trung Dung Pham Vi (CHAP NHAN!)");
    return 0;
}
```

---

### 18. Lệnh Biên Dịch & Kết Quả Thực Thi Đã Kiểm Chứng Của Lab 01

#### Lệnh biên dịch & chạy

```bash
# Trên Linux / macOS (GCC hoặc Clang):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 \
    poa39_lab1_repro_diff_and_regression_harness.cpp -o poa39_lab1
./poa39_lab1

# Trên Windows (Visual Studio 2022 Developer Command Prompt):
cl /EHsc /std:c++20 /W4 /WX poa39_lab1_repro_diff_and_regression_harness.cpp
poa39_lab1.exe
```

#### Kết quả chạy thực tế (đồng nhất 100% trên Debug, Release & ASan+LSan)

```text
=== POA39 LAB 01: TAI HIEN LOI -> TU CHOI DIFF NGOAI PHAM VI -> NGHIEM THU ===
[V1 - Baseline Truoc Khi Sua]
  - Hoi quy MaxCapacity==100 : PASS
  - Hoi quy Chan ID la (0 ma): PASS
  - Ca tai hien PartialSync  : FAIL (Loi cachedTotalGrams!)
  - Ca tai hien Nap tiep 50g : FAIL (Kho bao day gia!)
[V2 - Ban Sua Vuot Pham Vi Cua AI (TU CHOI!)]
  - Hoi quy MaxCapacity==100 : FAIL (AI tu doi suc chua!)
  - Hoi quy Chan ID la (0 ma): FAIL (Gay hoi quy operator[]!)
  - Ca tai hien PartialSync  : PASS
  - Ca tai hien Nap tiep 50g : PASS
[V3 - Ban Va Tap Trung Dung Pham Vi (CHAP NHAN!)]
  - Hoi quy MaxCapacity==100 : PASS
  - Hoi quy Chan ID la (0 ma): PASS
  - Ca tai hien PartialSync  : PASS
  - Ca tai hien Nap tiep 50g : PASS
```

---

### 19. Lab 02 (Project 5 File Chuẩn Công Nghiệp): Refactor Kho Tiếp Tế `ColonySupplyDepot` Giữ Nguyên Public Header & Kiểm Thử Hồi Quy 16 Ca

Ở Lab 02, ta thực hành kịch bản lớn thứ hai của Bài 039: một module kho tiếp tế liên Hạch Rễ `ColonySupplyDepot` đã được **Refactor sạch gọn** thành các helper đơn trách nhiệm bên trong `colony_depot_refactor.cpp` (`SanitizeCapacity`, `ComputeWeightedPurity`, `CanAcceptOperatingCommand`, `IsValidItemKey`), giữ cố định 100% chữ ký Public API trong `colony_depot_refactor.h`, bảo toàn giao dịch chuyển kho `TransferToOtherDepot`, và vượt qua trọn bộ **16 ca kiểm thử hồi quy & nghiệm thu**!

```mermaid
classDiagram
    class DepotSlotRecord {
        +string itemId
        +int totalGrams
        +int purityPercent
    }
    class ColonySupplyDepot {
        -BioHealth depotHealth_
        -int capacityGrams_
        -int currentLoadGrams_
        -unordered_map~string, DepotSlotRecord~ slotsById_
        +StoreSample(itemId, grams, rawPurity) TransferStatus
        +WithdrawSample(itemId, requestGrams) TransferStatus
        +TransferToOtherDepot(destination, itemId, grams) TransferStatus
        +ApplyAttackToDepot(rawDamage) DamageReport
        +FindSlotById(itemId) const DepotSlotRecord*
        +CurrentLoadGrams() int
        +RemainingCapacityGrams() int
    }
    ColonySupplyDepot *-- BioHealth : "depotHealth_ (Alive gate)"
    ColonySupplyDepot *-- DepotSlotRecord : "slotsById_ (Stable ID -> Slot)"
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

#### File 3/5: `colony_depot_refactor.h`

```cpp
#pragma once

#include <string>
#include <unordered_map>
#include <vector>

#include "bio_health.h"

struct DepotSlotRecord {
    std::string itemId{};
    int totalGrams{0};
    int purityPercent{50};
};

enum class TransferStatus {
    Ok = 0,
    DepotDestroyed,
    InvalidInput,
    ExceedsCapacity,
    ItemNotFound,
    InsufficientGrams
};

// ============================================================================
// KHO TIEP TE TRAM HACH RE DA DUOC REFACTOR SACH (ColonySupplyDepot)
// Minh hoa Bai 039:
// - GIU NGUYEN 100% chu ky Public API trong Header (khong pha vo code ben goi!).
// - Ben trong .cpp: tach ham dai thanh cac helper don trach nhiem ro duong di du lieu,
//   va sua triet de 2 loi bien (partial withdraw & weighted purity update).
// ============================================================================
class ColonySupplyDepot {
public:
    ColonySupplyDepot(const std::string& depotId, int maxHp, int maxShield, int capacityGrams);

    // Nap mau vat theo Stable ID:
    // - Neu ID chua co: tao slot moi voi purity da clamp [0, 100].
    // - Neu ID da co: cong don khoi luong va tinh trung binh gia quyen do tinh khiet:
    //   newPurity = (oldGrams * oldPurity + addGrams * clampedPurity) / (oldGrams + addGrams)
    TransferStatus StoreSample(const std::string& itemId, int grams, int rawPurityPercent);

    // Rut mau vat theo Stable ID (cap nhat dong bo ca slot lan currentLoadGrams_;
    // neu slot ve 0g thi xoa khoi bang de khong de lai slot rong 0g!)
    TransferStatus WithdrawSample(const std::string& itemId, int requestGrams);

    // Chuyen mot luong mau vat tu kho nay sang kho dich AN TOAN GIAO DICH (Transactional):
    // Neu kho dich tu choi (day kho, kho dich da sap...), kho nguon GIU NGUYEN 100% KHONG MAT HANG!
    TransferStatus TransferToOtherDepot(
        ColonySupplyDepot& destination,
        const std::string& itemId,
        int transferGrams);

    DamageReport ApplyAttackToDepot(int rawDamage);

    const DepotSlotRecord* FindSlotById(const std::string& itemId) const;
    int CurrentLoadGrams() const;
    int RemainingCapacityGrams() const;
    int CapacityGrams() const;
    int DistinctItemCount() const;
    const BioHealth& Health() const;

private:
    bool CanAcceptOperatingCommand() const;
    static bool IsValidItemKey(const std::string& itemId);

    BioHealth depotHealth_;
    int capacityGrams_{100};
    int currentLoadGrams_{0};
    std::unordered_map<std::string, DepotSlotRecord> slotsById_{};
};
```

#### File 4/5: `colony_depot_refactor.cpp`

```cpp
#include "colony_depot_refactor.h"

#include <algorithm>
#include <cctype>

namespace {

constexpr int kMinDepotCapacityGrams{10};

int SanitizeCapacity(int capacityGrams) {
    return (capacityGrams < kMinDepotCapacityGrams)
        ? kMinDepotCapacityGrams
        : capacityGrams;
}

int ComputeWeightedPurity(int oldGrams, int oldPurity, int addGrams, int addPurity) {
    const int totalGrams{oldGrams + addGrams};
    if (totalGrams <= 0) {
        return 0;
    }
    return ((oldGrams * oldPurity) + (addGrams * addPurity)) / totalGrams;
}

}  // namespace

ColonySupplyDepot::ColonySupplyDepot(
    const std::string& depotId,
    int maxHp,
    int maxShield,
    int capacityGrams)
    : depotHealth_{depotId.empty() ? std::string{"DEPOT-00"} : depotId, maxHp, maxShield},
      capacityGrams_{SanitizeCapacity(capacityGrams)} {
}

bool ColonySupplyDepot::CanAcceptOperatingCommand() const {
    return depotHealth_.IsAlive();
}

bool ColonySupplyDepot::IsValidItemKey(const std::string& itemId) {
    if (itemId.empty()) {
        return false;
    }
    for (unsigned char ch : itemId) {
        if (std::isspace(ch) != 0) {
            return false;
        }
    }
    return true;
}

TransferStatus ColonySupplyDepot::StoreSample(
    const std::string& itemId,
    int grams,
    int rawPurityPercent) {
    if (!CanAcceptOperatingCommand()) {
        return TransferStatus::DepotDestroyed;
    }
    if (!IsValidItemKey(itemId) || grams <= 0) {
        return TransferStatus::InvalidInput;
    }
    if (currentLoadGrams_ + grams > capacityGrams_) {
        return TransferStatus::ExceedsCapacity;
    }

    const int cleanPurity{std::clamp(rawPurityPercent, 0, 100)};
    const auto it{slotsById_.find(itemId)};
    if (it == slotsById_.end()) {
        slotsById_.try_emplace(itemId, DepotSlotRecord{itemId, grams, cleanPurity});
    } else {
        it->second.purityPercent = ComputeWeightedPurity(
            it->second.totalGrams,
            it->second.purityPercent,
            grams,
            cleanPurity);
        it->second.totalGrams += grams;
    }

    currentLoadGrams_ += grams;
    return TransferStatus::Ok;
}

TransferStatus ColonySupplyDepot::WithdrawSample(
    const std::string& itemId,
    int requestGrams) {
    if (!CanAcceptOperatingCommand()) {
        return TransferStatus::DepotDestroyed;
    }
    if (!IsValidItemKey(itemId) || requestGrams <= 0) {
        return TransferStatus::InvalidInput;
    }

    const auto it{slotsById_.find(itemId)};
    if (it == slotsById_.end()) {
        return TransferStatus::ItemNotFound;
    }
    if (it->second.totalGrams < requestGrams) {
        return TransferStatus::InsufficientGrams;
    }

    it->second.totalGrams -= requestGrams;
    currentLoadGrams_ -= requestGrams;
    if (it->second.totalGrams == 0) {
        slotsById_.erase(it);
    }
    return TransferStatus::Ok;
}

TransferStatus ColonySupplyDepot::TransferToOtherDepot(
    ColonySupplyDepot& destination,
    const std::string& itemId,
    int transferGrams) {
    if (this == &destination) {
        return TransferStatus::InvalidInput;
    }
    if (!CanAcceptOperatingCommand() || !destination.CanAcceptOperatingCommand()) {
        return TransferStatus::DepotDestroyed;
    }
    if (!IsValidItemKey(itemId) || transferGrams <= 0) {
        return TransferStatus::InvalidInput;
    }

    const DepotSlotRecord* sourceSlot{FindSlotById(itemId)};
    if (sourceSlot == nullptr) {
        return TransferStatus::ItemNotFound;
    }
    if (sourceSlot->totalGrams < transferGrams) {
        return TransferStatus::InsufficientGrams;
    }

    // Giao dich an toan (All-or-Nothing): Thu nap vao kho dich TRUOC khi tru kho nguon!
    // Neu kho dich day (ExceedsCapacity), kho nguon chua he bi tru 1 gram nao!
    const int sourcePurity{sourceSlot->purityPercent};
    const TransferStatus storeResult{
        destination.StoreSample(itemId, transferGrams, sourcePurity)};
    if (storeResult != TransferStatus::Ok) {
        return storeResult;
    }

    return WithdrawSample(itemId, transferGrams);
}

DamageReport ColonySupplyDepot::ApplyAttackToDepot(int rawDamage) {
    return depotHealth_.ApplyDamage(rawDamage);
}

const DepotSlotRecord* ColonySupplyDepot::FindSlotById(const std::string& itemId) const {
    const auto it{slotsById_.find(itemId)};
    if (it == slotsById_.end()) {
        return nullptr;
    }
    return &(it->second);
}

int ColonySupplyDepot::CurrentLoadGrams() const {
    return currentLoadGrams_;
}

int ColonySupplyDepot::RemainingCapacityGrams() const {
    return capacityGrams_ - currentLoadGrams_;
}

int ColonySupplyDepot::CapacityGrams() const {
    return capacityGrams_;
}

int ColonySupplyDepot::DistinctItemCount() const {
    return static_cast<int>(slotsById_.size());
}

const BioHealth& ColonySupplyDepot::Health() const {
    return depotHealth_;
}
```

#### File 5/5: `refactor_regression_test_suite.cpp`

```cpp
#include "bio_health.h"
#include "colony_depot_refactor.h"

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
    std::cout << "=== POA39 LAB 02: BO KIEM THU NGHIEM THU & HOI QUY 16 CA TREN COLONY SUPPLY DEPOT ===\n";
    TestSummary summary{};

    // CA-01: Sanitize suc chua toi thieu >= 10g va ma depot mac dinh
    {
        ColonySupplyDepot depot{"", 200, 30, -50};
        VerifyCase(
            summary,
            "CA-01",
            "Khoi tao sanitize ma rong -> DEPOT-00 va suc chua -50g -> 10g",
            depot.Health().OwnerTag() == "DEPOT-00"
                && depot.CapacityGrams() == 10
                && depot.CurrentLoadGrams() == 0);
    }

    // CA-02: StoreSample chan itemId rong, chua khoang trang hoac grams <= 0
    {
        ColonySupplyDepot depot{"DEPOT-A", 200, 0, 100};
        const auto r1{depot.StoreSample("", 10, 80)};
        const auto r2{depot.StoreSample("TH BAD", 10, 80)};
        const auto r3{depot.StoreSample("TH-01", 0, 80)};
        const auto r4{depot.StoreSample("TH-01", -5, 80)};
        VerifyCase(
            summary,
            "CA-02",
            "StoreSample tu choi ID rong/co khoang trang va khoi luong <= 0 (InvalidInput)",
            r1 == TransferStatus::InvalidInput
                && r2 == TransferStatus::InvalidInput
                && r3 == TransferStatus::InvalidInput
                && r4 == TransferStatus::InvalidInput
                && depot.DistinctItemCount() == 0);
    }

    // CA-03: StoreSample clamp purityPercent ve [0, 100] va cap nhat CurrentLoadGrams
    {
        ColonySupplyDepot depot{"DEPOT-Clamp", 200, 0, 100};
        depot.StoreSample("TH-Low", 20, -30);
        depot.StoreSample("TH-High", 30, 150);
        VerifyCase(
            summary,
            "CA-03",
            "StoreSample clamp purity ve 0% / 100% va CurrentLoadGrams = 50g",
            depot.FindSlotById("TH-Low")->purityPercent == 0
                && depot.FindSlotById("TH-High")->purityPercent == 100
                && depot.CurrentLoadGrams() == 50);
    }

    // CA-04: StoreSample cong don cung ID tinh dung trung binh gia quyen purity!
    {
        ColonySupplyDepot depot{"DEPOT-Merge", 200, 0, 100};
        depot.StoreSample("TH-Core", 20, 60); // 20g @ 60%
        depot.StoreSample("TH-Core", 30, 85); // 30g @ 85% -> (1200 + 2550) / 50 = 75%
        const DepotSlotRecord* slot{depot.FindSlotById("TH-Core")};
        VerifyCase(
            summary,
            "CA-04",
            "Cong don 20g@60% + 30g@85% ra dung 50g@75% tren cung 1 slot duy nhat",
            depot.DistinctItemCount() == 1
                && slot != nullptr
                && slot->totalGrams == 50
                && slot->purityPercent == 75
                && depot.CurrentLoadGrams() == 50);
    }

    // CA-05: StoreSample chan vuot tran suc chua (ExceedsCapacity) va giu nguyen trang thai cu
    {
        ColonySupplyDepot depot{"DEPOT-Cap", 200, 0, 50};
        depot.StoreSample("TH-01", 35, 80);
        const auto over{depot.StoreSample("TH-02", 20, 80)}; // 35 + 20 > 50!
        VerifyCase(
            summary,
            "CA-05",
            "StoreSample vuot suc chua tra ExceedsCapacity, giu nguyen 35g va 1 slot",
            over == TransferStatus::ExceedsCapacity
                && depot.CurrentLoadGrams() == 35
                && depot.DistinctItemCount() == 1);
    }

    // CA-06: WithdrawSample MOT PHAN dong bo dung ca slot.totalGrams lan CurrentLoadGrams (Repro Bug!)
    {
        ColonySupplyDepot depot{"DEPOT-Partial", 200, 0, 100};
        depot.StoreSample("TH-101", 60, 90);
        const auto w1{depot.WithdrawSample("TH-101", 25)}; // Con 35g
        const auto s2{depot.StoreSample("TH-205", 55, 80)}; // 35 + 55 = 90 <= 100 -> PHAI OK!
        VerifyCase(
            summary,
            "CA-06",
            "WithdrawSample mot phan (-25g) giam CurrentLoadGrams ve 35g, cho phep nap tiep 55g (90g)",
            w1 == TransferStatus::Ok
                && s2 == TransferStatus::Ok
                && depot.FindSlotById("TH-101")->totalGrams == 35
                && depot.CurrentLoadGrams() == 90);
    }

    // CA-07: WithdrawSample RUT CAN 100% xoa sach slot khoi unordered_map (0 ghost 0g slot!)
    {
        ColonySupplyDepot depot{"DEPOT-Exact", 200, 0, 100};
        depot.StoreSample("TH-101", 40, 80);
        const auto w{depot.WithdrawSample("TH-101", 40)};
        VerifyCase(
            summary,
            "CA-07",
            "WithdrawSample rut can 40g xoa slot khoi bang (DistinctItemCount=0, FindSlotById=nullptr)",
            w == TransferStatus::Ok
                && depot.DistinctItemCount() == 0
                && depot.CurrentLoadGrams() == 0
                && depot.FindSlotById("TH-101") == nullptr);
    }

    // CA-08: Hoi quy Chan ID la: WithdrawSample & FindSlotById tren ID la KHONG de phan tu rac!
    {
        ColonySupplyDepot depot{"DEPOT-NoGhost", 200, 0, 100};
        depot.StoreSample("TH-Real", 20, 80);
        const auto wUnknown{depot.WithdrawSample("TH-GHOST-999", 5)};
        const auto* pUnknown{depot.FindSlotById("TH-GHOST-999")};
        VerifyCase(
            summary,
            "CA-08",
            "Rut va tim ID la tra ItemNotFound/nullptr, DistinctItemCount giu nguyen = 1",
            wUnknown == TransferStatus::ItemNotFound
                && pUnknown == nullptr
                && depot.DistinctItemCount() == 1);
    }

    // CA-09: WithdrawSample nhieu hon so luong dang co tra InsufficientGrams, khong tru am
    {
        ColonySupplyDepot depot{"DEPOT-Overdraw", 200, 0, 100};
        depot.StoreSample("TH-01", 20, 80);
        const auto res{depot.WithdrawSample("TH-01", 25)};
        VerifyCase(
            summary,
            "CA-09",
            "WithdrawSample vuot so du (25g > 20g) tra InsufficientGrams, giu nguyen 20g",
            res == TransferStatus::InsufficientGrams
                && depot.CurrentLoadGrams() == 20
                && depot.FindSlotById("TH-01")->totalGrams == 20);
    }

    // CA-10: TransferToOtherDepot thanh cong giu nguyen purity va bao toan tong khoi luong 2 kho!
    {
        ColonySupplyDepot src{"DEPOT-Src", 200, 0, 100};
        ColonySupplyDepot dst{"DEPOT-Dst", 200, 0, 100};
        src.StoreSample("TH-Prime", 50, 92);

        const auto tr{src.TransferToOtherDepot(dst, "TH-Prime", 30)};
        VerifyCase(
            summary,
            "CA-10",
            "TransferToOtherDepot chuyen 30g@92% sang dst; src con 20g, tong 2 kho bao toan = 50g",
            tr == TransferStatus::Ok
                && src.CurrentLoadGrams() == 20
                && dst.CurrentLoadGrams() == 30
                && dst.FindSlotById("TH-Prime")->purityPercent == 92);
    }

    // CA-11: TransferToOtherDepot ROLLBACK AN TOAN khi kho dich bi day (src khong mat 1 gram nao!)
    {
        ColonySupplyDepot src{"DEPOT-Src", 200, 0, 100};
        ColonySupplyDepot tightDst{"DEPOT-Tight", 200, 0, 25};
        src.StoreSample("TH-Prime", 50, 90);
        tightDst.StoreSample("TH-Exist", 15, 70); // tightDst chi con trong 10g!

        const auto tr{src.TransferToOtherDepot(tightDst, "TH-Prime", 20)}; // 20g > 10g!
        VerifyCase(
            summary,
            "CA-11",
            "Khi kho dich day (ExceedsCapacity), giao dich Transfer khong lam mat 50g o kho nguon!",
            tr == TransferStatus::ExceedsCapacity
                && src.CurrentLoadGrams() == 50
                && src.FindSlotById("TH-Prime")->totalGrams == 50
                && tightDst.CurrentLoadGrams() == 15);
    }

    // CA-12: Cam tu chuyen cho chinh minh (src.TransferToOtherDepot(src, ...))
    {
        ColonySupplyDepot src{"DEPOT-Self", 200, 0, 100};
        src.StoreSample("TH-01", 30, 80);
        const auto tr{src.TransferToOtherDepot(src, "TH-01", 10)};
        VerifyCase(
            summary,
            "CA-12",
            "Tu chuyen hang cho chinh minh (this == &destination) bi chan voi InvalidInput",
            tr == TransferStatus::InvalidInput && src.CurrentLoadGrams() == 30);
    }

    // CA-13: Khi kho bi Invader ban sap (0 HP), moi thao tac Store/Withdraw/Transfer deu tra DepotDestroyed!
    {
        ColonySupplyDepot depot{"DEPOT-Fallen", 60, 10, 100};
        depot.StoreSample("TH-01", 30, 80);
        depot.ApplyAttackToDepot(100); // 0 HP!

        ColonySupplyDepot healthyDst{"DEPOT-Healthy", 200, 0, 100};
        const auto sRes{depot.StoreSample("TH-02", 10, 80)};
        const auto wRes{depot.WithdrawSample("TH-01", 10)};
        const auto tRes{depot.TransferToOtherDepot(healthyDst, "TH-01", 10)};

        VerifyCase(
            summary,
            "CA-13",
            "Kho da sap (0 HP) khoa cung Store, Withdraw va Transfer voi DepotDestroyed",
            !depot.Health().IsAlive()
                && sRes == TransferStatus::DepotDestroyed
                && wRes == TransferStatus::DepotDestroyed
                && tRes == TransferStatus::DepotDestroyed);
    }

    // CA-14: Transfer sang kho dich da sap (0 HP) cung bi chan DepotDestroyed va kho nguon an toan!
    {
        ColonySupplyDepot healthySrc{"DEPOT-SrcOK", 200, 0, 100};
        healthySrc.StoreSample("TH-01", 40, 85);

        ColonySupplyDepot deadDst{"DEPOT-DeadDst", 50, 0, 100};
        deadDst.ApplyAttackToDepot(50);

        const auto tRes{healthySrc.TransferToOtherDepot(deadDst, "TH-01", 20)};
        VerifyCase(
            summary,
            "CA-14",
            "Transfer sang kho dich da sap tra DepotDestroyed, kho nguon van giu nguyen 40g",
            tRes == TransferStatus::DepotDestroyed && healthySrc.CurrentLoadGrams() == 40);
    }

    // CA-15: RemainingCapacityGrams luon bang CapacityGrams - CurrentLoadGrams qua nhieu chu ky nap/rut
    {
        ColonySupplyDepot depot{"DEPOT-Invariant", 200, 0, 80};
        depot.StoreSample("A", 30, 50);
        depot.StoreSample("B", 25, 70);
        depot.WithdrawSample("A", 15);
        depot.WithdrawSample("B", 25);
        VerifyCase(
            summary,
            "CA-15",
            "Bat bien RemainingCapacityGrams (65g) + CurrentLoadGrams (15g) == CapacityGrams (80g)",
            depot.CurrentLoadGrams() == 15
                && depot.RemainingCapacityGrams() == 65
                && depot.DistinctItemCount() == 1);
    }

    // CA-16: WithdrawSample voi requestGrams <= 0 hoac ID chua khoang trang tra InvalidInput
    {
        ColonySupplyDepot depot{"DEPOT-BadWithdraw", 200, 0, 100};
        depot.StoreSample("TH-01", 20, 80);
        VerifyCase(
            summary,
            "CA-16",
            "WithdrawSample voi so <= 0 hoac ID sai cu phap tra InvalidInput",
            depot.WithdrawSample("TH-01", 0) == TransferStatus::InvalidInput
                && depot.WithdrawSample("TH-01", -5) == TransferStatus::InvalidInput
                && depot.WithdrawSample("BAD ID", 5) == TransferStatus::InvalidInput
                && depot.CurrentLoadGrams() == 20);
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
    bio_health.cpp colony_depot_refactor.cpp refactor_regression_test_suite.cpp -o poa39_lab2_rel
./poa39_lab2_rel

# 2. Chế độ AddressSanitizer + UBSan + LeakSanitizer:
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -O1 \
    -fsanitize=address,undefined -fno-omit-frame-pointer -D_GLIBCXX_ASSERTIONS \
    bio_health.cpp colony_depot_refactor.cpp refactor_regression_test_suite.cpp -o poa39_lab2_san
ASAN_OPTIONS=detect_leaks=1 ./poa39_lab2_san

# 3. Trên Windows (Visual Studio 2022 Developer Command Prompt):
cl /EHsc /std:c++20 /W4 /WX bio_health.cpp colony_depot_refactor.cpp refactor_regression_test_suite.cpp /Fe:poa39_lab2.exe
poa39_lab2.exe
```

#### Kết quả chạy thực tế (đồng nhất 100% trên Debug, Release & ASan+LSan)

```text
=== POA39 LAB 02: BO KIEM THU NGHIEM THU & HOI QUY 16 CA TREN COLONY SUPPLY DEPOT ===
  [PASS] CA-01: Khoi tao sanitize ma rong -> DEPOT-00 va suc chua -50g -> 10g
  [PASS] CA-02: StoreSample tu choi ID rong/co khoang trang va khoi luong <= 0 (InvalidInput)
  [PASS] CA-03: StoreSample clamp purity ve 0% / 100% va CurrentLoadGrams = 50g
  [PASS] CA-04: Cong don 20g@60% + 30g@85% ra dung 50g@75% tren cung 1 slot duy nhat
  [PASS] CA-05: StoreSample vuot suc chua tra ExceedsCapacity, giu nguyen 35g va 1 slot
  [PASS] CA-06: WithdrawSample mot phan (-25g) giam CurrentLoadGrams ve 35g, cho phep nap tiep 55g (90g)
  [PASS] CA-07: WithdrawSample rut can 40g xoa slot khoi bang (DistinctItemCount=0, FindSlotById=nullptr)
  [PASS] CA-08: Rut va tim ID la tra ItemNotFound/nullptr, DistinctItemCount giu nguyen = 1
  [PASS] CA-09: WithdrawSample vuot so du (25g > 20g) tra InsufficientGrams, giu nguyen 20g
  [PASS] CA-10: TransferToOtherDepot chuyen 30g@92% sang dst; src con 20g, tong 2 kho bao toan = 50g
  [PASS] CA-11: Khi kho dich day (ExceedsCapacity), giao dich Transfer khong lam mat 50g o kho nguon!
  [PASS] CA-12: Tu chuyen hang cho chinh minh (this == &destination) bi chan voi InvalidInput
  [PASS] CA-13: Kho da sap (0 HP) khoa cung Store, Withdraw va Transfer voi DepotDestroyed
  [PASS] CA-14: Transfer sang kho dich da sap tra DepotDestroyed, kho nguon van giu nguyen 40g
  [PASS] CA-15: Bat bien RemainingCapacityGrams (65g) + CurrentLoadGrams (15g) == CapacityGrams (80g)
  [PASS] CA-16: WithdrawSample voi so <= 0 hoac ID sai cu phap tra InvalidInput
----------------------------------------------------------------------
KET QUA: 16/16 PASS
```

---

# CHẶNG 6 — PHẦN VI & VII. BỘ MẪU PHIẾU GIAO TASK CHO AI, 8 BÀI TẬP THỰC CHIẾN & CHECKLIST NGHIỆM THU BÀI 039

### 21. Hai Mẫu Phiếu Giao Việc Chuẩn Công Nghiệp (Lưu Lại Để Dùng Xuyên Suốt Từ Bài 040 Tới Unreal Engine 5!)

Anh có thể lưu sẵn 2 khung phiếu dưới đây để mỗi lần cần AI sửa lỗi hoặc refactor trong bất kỳ dự án C++ / UE5 nào, chỉ cần điền 4 dòng là khóa chặt chất lượng ngay từ đầu:

#### Phiếu Mẫu A — Giao Task Sửa Lỗi Tái Hiện Được (*Focused Bugfix Spec*)
```text
[TASK BUGFIX - KHÓA PHẠM VI]
1. Triệu chứng & Ca tái hiện:
   - Khi gọi [Tên hàm + đối số cụ thể], kết quả thực tế đang là [...], trong khi đúng luật phải là [...].
2. Hợp đồng & Bất biến cần giữ:
   - Đầu vào ngoài miền / rỗng / ID lạ vẫn phải trả về [...] và không đổi trạng thái đối tượng.
   - Bất biến bắt buộc: [...].
3. Giới hạn phạm vi (Scope Lock):
   - CHỈ được sửa hàm [...] trong file [...].
   - CẤM đổi chữ ký Public trong `.h`, CẤM sửa file Test cũ, CẤM format lại các hàm không liên quan.
4. Nghiệm thu:
   - Thêm 1 ca thử tái hiện lỗi trên vào cuối bộ test; giải thích ngắn gọn đường đi dữ liệu trước/sau sửa; toàn bộ ca cũ + ca mới phải PASS 100%.
```

#### Phiếu Mẫu B — Giao Task Refactor Làm Sạch Code (*Zero-Behavior-Change Refactor Spec*)
```text
[TASK REFACTOR - KHÔNG ĐỔI HÀNH VI]
1. Mục tiêu cấu trúc:
   - Tách hàm dài [...] trong file [ten_file.cpp] thành các hàm helper nhỏ rõ trách nhiệm (kiểm đầu vào / tính toán / cập nhật trạng thái).
2. Hợp đồng bất di bất dịch:
   - GIỮ NGUYÊN 100% mọi chữ ký Public trong [ten_file.h] và GIỮ NGUYÊN 100% hành vi đầu ra ở mọi ca biên.
3. Giới hạn phạm vi (Scope Lock):
   - Chỉ chạm vào [ten_file.cpp] (và phần `private` của `.h` nếu thực sự cần).
   - TUYỆT ĐỐI CẤM sửa các ca thử hiện có trong file Test, CẤM tự ý thêm tính năng mới hay đổi công thức số học.
4. Nghiệm thu:
   - Bản `git diff` gọn sạch, biên dịch `-Wall -Wextra -Werror` không cảnh báo, bộ kiểm thử hồi quy hiện tại chạy lại đạt PASS 100%.
```

---

### 22. Tám Bài Tập Tự Luyện Thực Chiến (`Bài A – Bài H`)

---

#### Bài A (Đọc một bản `git diff` thực tế & Bắt sống 2 lỗi ẩn AI cài vào!)
Anh giao cho AI một task rất nhỏ: *"Trong `BioHealth::RegenerateOnMycelium(int healAmount)`, chỉ thêm dòng ghi log debug khi hồi máu thực tế `> 0`, cấm đổi luật hồi máu!"*
AI trả về bản `git diff` sau:

```diff
--- a/bio_health.cpp
+++ b/bio_health.cpp
@@ -60,12 +60,12 @@ int BioHealth::RegenerateOnMycelium(int healAmount) {
-    if (healAmount <= 0 || !IsAlive()) {
+    if (healAmount <= 0) {
         return 0;
     }
 
     const int missing{maxHp_ - currentHp_};
-    const int actualHealed{(healAmount < missing) ? healAmount : missing};
+    const int actualHealed{healAmount};
     currentHp_ += actualHealed;
+    if (actualHealed > 0) { /* log */ }
 
     AssertInvariant();
     return actualHealed;
 }
```

Hãy chỉ ra **2 thảm họa nghiêm trọng ngoài phạm vi** nằm trên các dòng `-` / `+` kia, và cho biết những bất biến nào của `BioHealth` sẽ nổ tung nếu anh nhận bừa bản `diff` này!

<details>
<summary>👉 Bấm để xem lời giải Bài A</summary>

1. **Thảm họa 1 (Ở dòng `-61 / +61`):** AI tự ý xóa mất vế **`|| !IsAlive()`**! Hậu quả: một thực thể đã tử trận (`currentHp_ == 0`) nay bỗng nhiên được phép hồi máu sống dậy trái luật thiết kế!
2. **Thảm họa 2 (Ở dòng `-66 / +66`):** AI xóa mất phép kẹp trần `(healAmount < missing) ? healAmount : missing` và gán thẳng `actualHealed{healAmount}`! Hậu quả: khi `currentHp_ = 90/100` mà hồi `30 HP`, máu vọt lên `120 > maxHp_`, làm **nổ tung `AssertInvariant()` (`currentHp_ <= maxHp_`)** ngay dòng dưới!
- **Quyết định của người chỉ huy:** Từ chối ngay lập tức (`git restore bio_health.cpp`), giữ nguyên 100% các dòng điều kiện cũ và chỉ cho phép thêm đúng 1 dòng log!
</details>

---

#### Bài B (Soạn đề bài 4 trụ cột cho một Bug tái hiện được trong `MyceliumItemCatalog`)
Giả sử trong một bản nháp cũ của `MyceliumItemCatalog::RemoveSpecById(const std::string& itemId)` (Bài 036), hàm đã xóa đúng phần tử trong `specsById_` và `displayOrderIds_`, **nhưng quên kiểm tra xóa `pinnedItemId_`** khi vật phẩm bị xóa chính là vật phẩm đang được ghim!
Anh hãy tự tay viết một **Phiếu giao Task Bugfix 4 trụ cột** ngắn gọn (khoảng 8–10 dòng) để giao cho AI sửa lỗi này mà không đụng hỏng các hàm sắp xếp UI khác!

<details>
<summary>👉 Bấm để đối chiếu mẫu đề bài chuẩn Bài B</summary>

```text
[TASK BUGFIX - RemoveSpecById quên gỡ ghim]
1. Ca tái hiện lỗi:
   - Đăng ký `"TH-Pin"`, gọi `PinActiveSpecById("TH-Pin")`, sau đó gọi `RemoveSpecById("TH-Pin")`.
   - Hiện tại: `PinnedSpecId()` vẫn giữ `"TH-Pin"` (ID mồ côi đã xóa!). Đúng luật: `PinnedSpecId()` phải về rỗng `""` và `ObservePinnedSpec()` trả `nullptr`.
2. Hợp đồng & Bất biến:
   - Nếu xóa một ID KHÁC với `pinnedItemId_` (ví dụ đang ghim `"TH-03"` mà xóa `"TH-01"`), trạng thái ghim `"TH-03"` phải được GIỮ NGUYÊN.
   - Nếu truyền ID lạ vào `RemoveSpecById`, vẫn trả `false` và không đổi trạng thái ghim.
3. Giới hạn phạm vi:
   - CHỈ sửa bên trong thân hàm `MyceliumItemCatalog::RemoveSpecById` ở `mycelium_catalog.cpp`.
   - CẤM đổi `mycelium_catalog.h`, CẤM sửa các hàm `SortDisplay...` hay bộ ca thử cũ.
4. Nghiệm thu:
   - Chạy PASS cả ca xóa đúng món đang ghim, ca xóa món không ghim, ca xóa ID lạ và toàn bộ các ca cũ!
```
</details>

---

#### Bài C (Lần theo đường đi dữ liệu trên `StoreSample` — Kiểm chứng công thức trung bình gia quyền)
Trong `ColonySupplyDepot::StoreSample` (File 4/5 của Lab 02), khi nạp thêm một lô cùng mã `itemId`, đường đi dữ liệu gọi:
```cpp
it->second.purityPercent = ComputeWeightedPurity(
    it->second.totalGrams,
    it->second.purityPercent,
    grams,
    cleanPurity);
it->second.totalGrams += grams;
```
1. Hãy lần theo con số cụ thể: Slot `"TH-Core"` đang có `20g` ở độ tinh khiết `60%`. Ta nạp thêm `30g` ở độ tinh khiết `150%` (ngoài miền!). Giá trị `cleanPurity`, `it->second.purityPercent` mới và `it->second.totalGrams` mới lần lượt bằng bao nhiêu?
2. Chuyện gì xảy ra nếu khi Refactor, AI lỡ đảo thứ tự **đặt dòng `it->second.totalGrams += grams;` LÊN TRƯỚC dòng gọi `ComputeWeightedPurity(...)`**?

<details>
<summary>👉 Bấm để xem lời giải Bài C</summary>

1. **Lần theo dữ liệu đúng:**
   - `rawPurityPercent = 150` đi qua `std::clamp(150, 0, 100)` -> `cleanPurity = 100`.
   - `ComputeWeightedPurity(20, 60, 30, 100)` tính `((20 * 60) + (30 * 100)) / (20 + 30) = (1200 + 3000) / 50 = 4200 / 50 = 84%`!
   - `it->second.totalGrams` tăng lên `20 + 30 = 50g`.
2. **Nếu AI đảo thứ tự cộng `totalGrams += grams` lên trước:**
   - Tham số `oldGrams` truyền vào `ComputeWeightedPurity` sẽ bị biến thành `50` thay vì `20`! Công thức tính sai thành `((50 * 60) + (30 * 100)) / (50 + 30) = 6000 / 80 = 75%` (lệch hẳn `9%` độ tinh khiết, và ca kiểm thử hồi quy `CA-04` sẽ lập tức báo **`[FAIL]`** tóm gọn lỗi đảo dòng này!).
</details>

---

#### Bài D (Phân xử tình huống thực tế: Sửa tiếp hay `git restore` quay về bản tốt?)
Anh đang ở một commit sạch (`16/16 PASS`). Anh giao AI thêm một hàm nhỏ ` PeekHeaviestSlot()`, nhưng vì đề bài quên khóa phạm vi, AI sửa một lúc 4 file, đổi kiểu lưu trữ từ `unordered_map` sang `vector`, làm nổ `9` lỗi biên dịch và `5` ca test cũ bị `FAIL`.
Đứng trước 2 lựa chọn:
- **Lựa chọn 1:** Copy 9 lỗi biên dịch dán vào khung chat bảo AI *"Sửa tiếp 9 lỗi này đi"*.
- **Lựa chọn 2:** Gõ `git restore .` quay về bản `16/16 PASS` trong 1 giây, rồi giao lại đề bài 4 trụ cột *"Giữ nguyên `slotsById_`, chỉ thêm đúng 1 phương thức `const DepotSlotRecord* PeekHeaviestSlot() const` duyệt `slotsById_` tìm slot có `totalGrams` lớn nhất"*.

Hãy giải thích vì sao **Lựa chọn 2** nhanh hơn, sạch hơn và an toàn hơn gấp 10 lần Lựa chọn 1!

<details>
<summary>👉 Bấm để xem lời giải Bài D</summary>

- Ở **Lựa chọn 1**, nền móng kiến trúc (`unordered_map` tra cứu `O(1)`) đã bị AI đập nát ngoài ý muốn. Dù anh có tốn 30 phút chat qua lại dập hết 9 lỗi biên dịch, kết quả cuối cùng vẫn là một kiến trúc đã bị thoái hóa sang `vector` `O(N)` đầy sẹo chắp vá!
- Ở **Lựa chọn 2**, nhờ đã có mốc commit tốt (`16/16 PASS`), `git restore .` tốn đúng **1 giây** đưa dự án về trạng thái hoàn hảo không một vết xước, và hàm `PeekHeaviestSlot() const` chỉ dài đúng **12 dòng mới** hoàn toàn không đụng tới một dòng code cũ nào!
</details>

---

#### Bài E (Kiểm tra ca biên tự tham chiếu `this == &destination` trong `TransferToOtherDepot`)
Hãy nhìn dòng đầu tiên của hàm `ColonySupplyDepot::TransferToOtherDepot`:
```cpp
if (this == &destination) {
    return TransferStatus::InvalidInput;
}
```
Giả sử một kho `depot` có sức chứa tối đa `50g`, hiện đang chứa `"TH-01"` nặng **`40g`** (chỉ còn trống `10g`!).
Nếu lập trình viên quên dòng kiểm tra `if (this == &destination)` và người gọi vô tình truyền cùng một kho vào cả nguồn lẫn đích: `depot.TransferToOtherDepot(depot, "TH-01", 30);`, hãy lần theo đường đi dữ liệu xem chuyện ngược đời gì sẽ xảy ra!

<details>
<summary>👉 Bấm để xem lời giải Bài E</summary>

- Khi `this` và `&destination` là **cùng một đối tượng `depot`** (`currentLoadGrams_ = 40`, `capacityGrams_ = 50`):
  1. Nếu không chặn `this == &destination`, hàm đi gọi `destination.StoreSample("TH-01", 30, purity)` trước -> `40 + 30 = 70 > 50` -> báo lỗi giả `ExceedsCapacity`!
  2. Còn nếu kho còn đủ chỗ trống (ví dụ sức chứa `100g`), nó cộng `+30g` lên `70g` rồi lại rút `-30g` về `40g` (tốn CPU vô bổ và tính lại làm tròn trung bình độ tinh khiết không cần thiết)!
- Chặn `if (this == &destination) return TransferStatus::InvalidInput;` ngay ở cổng vào (`CA-12`) vừa rõ hợp đồng *"chuyển sang kho KHÁC"*, vừa loại bỏ toàn bộ các kịch bản tự sửa chính mình (*self-aliasing bug*)!
</details>

---

#### Bài F (Đọc chữ ký và xác nhận Refactor không phá vỡ Binary / Source Compatibility của Header)
Đối chiếu hai chữ ký trong file `.h`:
- **Trước Refactor:** `const DepotSlotRecord* FindSlotById(const std::string& itemId) const;`
- **Đề xuất A của AI:** `DepotSlotRecord FindSlotById(std::string itemId) const;`
- **Đề xuất B của AI:** `const DepotSlotRecord* FindSlotById(const std::string& itemId) const;` *(giữ nguyên chữ ký `.h`, chỉ viết gọn thân hàm trong `.cpp`)*

Nếu có 10 file `.cpp` khác đang viết `if (const auto* s{depot.FindSlotById(id)}; s != nullptr)`, Đề xuất A sẽ gây ra mấy lỗi biên dịch/hiệu năng ở 10 file kia?

<details>
<summary>👉 Bấm để xem lời giải Bài F</summary>

- **Đề xuất A phá nát toàn bộ 10 file bên gọi:**
  1. Đổi kiểu trả về từ con trỏ `const DepotSlotRecord*` sang trả theo giá trị `DepotSlotRecord`: mọi câu lệnh `const auto* s` và kiểm tra `s != nullptr` ở 10 file kia đều **nổ lỗi biên dịch ngay lập tức**, đồng thời không còn cách biểu diễn trạng thái "không tìm thấy (`nullptr`)"!
  2. Đổi tham số `const std::string& itemId` thành `std::string itemId` làm tốn thêm 1 lần **Copy chuỗi vô ích** ở mỗi lần tra cứu!
- **Đề xuất B** mới đúng định nghĩa của Refactor nội bộ module: tôn trọng tuyệt đối biên giới Header `.h` (Bài 022).
</details>

---

#### Bài G (Viết thêm 1 hàm kiểm tra bất biến nội bộ `VerifyLoadInvariant()` phục vụ kiểm thử hậu Refactor)
Trong `ColonySupplyDepot`, ta duy trì biến tổng tải trọng nhanh `int currentLoadGrams_` song song với bảng `std::unordered_map<std::string, DepotSlotRecord> slotsById_`.
Hãy viết một phương thức chỉ-đọc `bool IsLoadInvariantIntact() const` duyệt qua toàn bộ `slotsById_` (dùng Structured Binding `const auto& [id, slot]` của Bài 036!) để kiểm tra đồng thời 3 bất biến:
1. Tổng `slot.totalGrams` cộng lại phải **bằng đúng `currentLoadGrams_`**.
2. Mọi slot đang nằm trong bảng đều phải có `slot.totalGrams > 0` (không có slot rỗng `0g` sót lại) và `0 <= slot.purityPercent <= 100`.
3. `0 <= currentLoadGrams_ && currentLoadGrams_ <= capacityGrams_`.

<details>
<summary>👉 Bấm để xem lời giải chuẩn C++20 Bài G</summary>

```cpp
bool ColonySupplyDepot::IsLoadInvariantIntact() const {
    if (currentLoadGrams_ < 0 || currentLoadGrams_ > capacityGrams_) {
        return false;
    }
    int recomputedSum{0};
    for (const auto& [id, slot] : slotsById_) {
        if (id.empty() || slot.itemId != id) {
            return false;
        }
        if (slot.totalGrams <= 0) {
            return false; // Cam sot slot 0g hoac am!
        }
        if (slot.purityPercent < 0 || slot.purityPercent > 100) {
            return false;
        }
        recomputedSum += slot.totalGrams;
    }
    return recomputedSum == currentLoadGrams_;
}
```
*(Có một hàm kiểm bất biến `IsLoadInvariantIntact()` như thế này gọi sau các ca test giúp anh phát hiện ngay lập tức bất kỳ lỗi lệch bộ nhớ đệm nào dù nhỏ nhất sau khi AI sửa code!)*
</details>

---

#### Bài H (Thực hành trên Windows Visual Studio 2022 — Dùng Khung **Git Diff Viewer** Để Soi Và Từ Chối Từng Hunk!)
Khi anh ngồi lại vào laptop Windows mở project `POA96` trên **Visual Studio 2022**:
1. Mở một file `.cpp` đã được commit trong Git, thử cố tình sửa **2 chỗ cách xa nhau**: ở đầu file sửa bậy một hằng số `+ 50`, ở cuối file thêm một dòng comment hợp lệ.
2. Mở cửa sổ **View -> Git Changes** và **nháy đúp vào tên file `.cpp` đó**: Visual Studio sẽ mở màn hình **Side-by-Side Diff** (bên trái nền đỏ là bản gốc, bên phải nền xanh là bản vừa sửa!).
3. Đưa chuột lên vùng màu đỏ/xanh của khối sửa bậy `+ 50` ở đầu file và bấm nút mũi tên cong **Undo / Revert Change** (hoặc Stage riêng khối đúng ở cuối file): quan sát xem Visual Studio cho phép anh **gạt bỏ riêng khối sửa vượt phạm vi mà vẫn giữ lại khối sửa đúng** mượt mà như thế nào!

<details>
<summary>👉 Bấm để đối chiếu trải nghiệm thực tế Bài H</summary>

- Ngay khi bấm **Undo Change** trên hunk đầu file, chỉ riêng khối sửa bậy `+ 50` quay về nguyên bản 100%, còn dòng sửa hợp lệ ở cuối file vẫn giữ nguyên! Kết hợp cửa sổ **Git Diff Viewer** trực quan của Visual Studio với bộ ca thử hồi quy tự động là anh đã làm việc y hệt quy trình Code Review của các studio game chuyên nghiệp!
</details>

---

### Bảng Checklist Tự Kiểm Nghiệm Thu Bài 039

Trước khi tiến vào bài cuối cùng của C++ nền tảng (**Bài 040 — Thành tựu 5**), anh tự tích kiểm 6 tiêu chí cốt lõi sau:

- [ ] **Giao task có đủ 4 trụ cột:** Luôn nêu rõ Hành vi/Ca tái hiện, Đầu vào/Đầu ra & Bất biến, Giới hạn phạm vi (*Scope Lock*), và Ca nghiệm thu — không giao đề bài mơ hồ một câu.
- [ ] **Không trộn lẫn Bugfix và Refactor:** Khi Refactor làm sạch code thì khóa cứng hành vi và chữ ký `.h`; khi Fix bug thì chỉ mổ tối thiểu đúng nguyên nhân gốc.
- [ ] **Đọc thông suốt `git diff` bằng 4 mắt:** Kiểm danh sách file bị chạm -> soi chữ ký `.h` -> lần đường đi dữ liệu qua cặp dòng `-` / `+` -> bắt và từ chối mọi thay đổi vượt phạm vi hoặc tự ý sửa file Test cũ.
- [ ] **Không đồng nhất "Build không lỗi" với "Chạy đúng luật":** Luôn chứng minh bản sửa bằng ca thử tái hiện lỗi chuyển từ `FAIL -> PASS` kèm toàn bộ bộ ca thử hồi quy cũ giữ nguyên `PASS 100%`.
- [ ] **Làm chủ lưới bảo hiểm Quay Về Bản Tốt:** Luôn chốt commit sạch trước khi giao task mới; nếu bản sửa của AI đi chệch hướng làm rối dây chuyền thì `git restore` quay về bản tốt ngay trong 1 giây thay vì cố vá chồng lên đống hỏng.
- [ ] **Tự tin ở vai trò Người Chỉ Huy Kiến Trúc:** Không áp lực phải tự nhớ và tự gõ từng dòng code từ đầu, nhưng luôn giải thích rành mạch được đường đi dữ liệu và lý do của từng thay đổi được chấp nhận.

---

> 🏆 **Đích đến cuối cùng của C++ Nền Tảng — Bài 040: THÀNH TỰU 5 — HAI LƯỢT CONSOLE CÓ SAVE (Cánh Cổng Chính Thức Bước Sang Unreal Engine 5 Ở Bài 041!)**
> Anh ơi, vậy là anh em mình đã đi trọn từ Bài 001 đến Bài 039! Ngay phía trước chỉ còn đúng **1 bài cuối cùng của Phần 05 — Bài 040 (`Thành tựu 5: Hai lượt console có save`)**: nơi ta ghép toàn bộ tinh hoa `BioHealth`, `RunState`/`MetaState`, giao dịch chống cộng lặp thưởng, nâng cấp đột biến theo **Stable ID**, và hệ thống **Save/Load có `VERSION` + kiểm định 5 ca file lỗi** thành một bản **Prototype of Devourer Console Mini-Campaign hoàn chỉnh** chạy mượt mà cả chế độ chơi tương tác 3–5 phút lẫn bộ nghiệm thu tự động khép kín qua 2 lượt & tắt/mở chương trình — tấm vé thông hành chính thức đưa anh bước vào **Phần 06: Unreal Engine 5 (Bài 041)**!
