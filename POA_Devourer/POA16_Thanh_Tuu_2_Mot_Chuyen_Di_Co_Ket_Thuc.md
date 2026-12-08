# PATH OF AWAKENING — BÀI 016: THÀNH TỰU 2 — MỘT CHUYẾN ĐI CÓ KẾT THÚC
**Cột mốc Ghép Sản Phẩm Phần 02 · Mini-Game Console Hoàn Chỉnh 2–3 Phút · Kiến trúc 3 Pha · Ma trận Nghiệm thu 8 Ca Biên (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Cột mốc khép lại **Phần 02 — Hàm và dòng điều khiển** (*Ghép sản phẩm / Milestone 2*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Tổ hợp kiến thức hội tụ (Bài 001 – 015):**
  - Bài 003 (Lưu mốc phiên bản an toàn bằng Git), Bài 004–008 (biến, `const`, chia nguyên, kẹp biên `if/else`, mô phỏng HP & tài nguyên).
  - Bài 009 (logic `&&`, `||`, `!`, định luật phủ định De Morgan cho vòng lặp đa điều kiện).
  - Bài 010–011 (chia nhỏ hàm theo trách nhiệm đơn, hợp đồng đầu vào/đầu ra, `scope` & *pass-by-value*).
  - Bài 012 (`std::string`, `std::getline`, `std::to_string`, bắt chuỗi rỗng / khoảng trắng, tích lũy Nhật ký bằng `+=`).
  - Bài 013 (`std::cin >>`, phân tách 4 ca nhập: Hợp lệ / Ngoài miền / Sai định dạng / `EOF`, khôi phục luồng `clear()` + `ignore()`).
  - Bài 014 (`while` giữ nhịp phiên chơi, `break` / `continue`, điểm hội tụ kết cục).
  - Bài 015 (`for` đếm chu kỳ xung khai thác, vẽ thanh HUD ASCII, soi lỗi sát ngưỡng bằng Debugger).
- **Tiêu chí đạt Thành tựu 2:**
  1. Có một chương trình Console chạy độc lập, chơi thử trọn vẹn một lượt kéo dài **2–3 phút** với luật khởi hành, **3 lựa chọn menu** (gồm 2 hành động biến đổi dữ liệu có đánh đổi rủi ro và 1 hành động rút lui kết thúc).
  2. Vượt qua trọn vẹn **8 Ca Nghiệm Thu Bắt Buộc** (2 hành động thường, lệnh chữ sai định dạng, số ngoài miền, chuỗi rỗng khi khởi hành, `EOF`, kết thúc rút lui thắng, và kết thúc tự động do cạn máu / hết nhịp đêm).
  3. Anh nắm rõ đường đi của từng biến trạng thái, tự tay thực hiện thành công **ít nhất 1 thay đổi luật của riêng anh**, build sạch và lưu lại bản chạy tốt.

> [!TIP]
> **Cách học Bài Thành Tựu 2 thoải mái & hiệu quả nhất:**
> Đây là bài **Ghép sản phẩm**, không nhồi thêm cú pháp C++ xa lạ nào mới! Anh có thể đọc Chặng 1–2 để nắm bản thiết kế hệ thống, sau đó mở Visual Studio copy mã nguồn ở **Chặng 4** chạy chơi thử ngay 2–3 ván cho có cảm giác game thật, rồi mới thong thả làm một bản Mod đổi luật nhỏ ở **Chặng 5**!

---

## Bản đồ 6 Chặng Tự Học & Thực Hành — Bài 016

| Chặng | Phần | Trọng tâm thiết kế & thực hành | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :--- | :--- |
| **Chặng 1** | **Phần I** | Kiến trúc Ghép sản phẩm 3 Pha, Tam giác cân bằng Rủi ro – Phần thưởng & 5 Bất biến toàn cục | `01 – 05` | ~20 phút |
| **Chặng 2** | **Phần II** | Giải phẫu chi tiết từng mô-đun cơ khí (Khởi hành, Thanh HUD chia nguyên, Xung `for` lồng `while`, Ưu tiên kết cục) | `06 – 10` | ~20 phút |
| **Chặng 3** | **Phần III** | Lộ trình ráp sản phẩm 3 Buổi × 60 phút cùng AI, Mẫu Prompt khóa phạm vi & 3 bẫy tích hợp hay gặp | `11 – 13` | ~15 phút |
| **Chặng 4** | **Phần IV** | **Full Source Code C++20:** `Night Foraging Run v0.2`, Hợp đồng mô-đun & Ma trận Nghiệm thu 8+ Ca Bắt Buộc | `14 – 16` | ~25 phút |
| **Chặng 5** | **Phần V** | Xưởng Mod Gameplay: 3 gói nâng cấp luật gợi ý để anh tự tay tạo phiên bản riêng & lưu mốc Git | `17 – 19` | ~30 phút |
| **Chặng 6** | **Phần VI & VII** | 6 bài tập truy vết cấp hệ thống, AI Code Review bản ghép lỗi (có đáp án ẩn) & Checklist khép lại Phần 02 | `Bài A – F` | ~25 phút |

---

# CHẶNG 1 — PHẦN I. TƯ DUY KIẾN TRÚC "GHÉP SẢN PHẨM" — TỪ 15 MẢNH RỜI THÀNH MỘT CHUYẾN ĐI CÓ HỒN

### 01. Bước chuyển mình của Thành tựu 2: Từ "Người giải bài tập lẻ" sang "Người kiến tạo hệ thống"

Ở Thành tựu 1 (Bài 008), anh đã ghép biến, phép tính và `if/else` để mô phỏng tĩnh vài dòng máu và tài nguyên chảy thẳng từ trên xuống dưới.
Đến **Thành tựu 2 (Bài 016)**, bức tranh đã hoàn toàn đổi khác: lần đầu tiên tất cả các bánh răng cốt lõi của lập trình thủ tục C++ (**Hàm + Chuỗi + Luồng nhập số an toàn + Vòng lặp phiên `while` + Vòng lặp xung `for`**) khớp vào nhau tạo thành một **vòng lặp gameplay tương tác hoàn chỉnh** mang đúng linh hồn sinh tồn bi thương của *Prototype of Devourer*.

Ràng buộc kỷ luật của cột mốc này: **100% chỉ sử dụng vũ khí từ Bài 001 đến Bài 015** — chưa cần `std::vector` (Bài 017), chưa cần `struct` (Bài 019), chưa cần tham chiếu `&` (Bài 021). Việc dựng được một game console cân bằng, cuốn hút và chống đạn 100% trước mọi dữ liệu rác chỉ bằng nền tảng `001–015` sẽ cho anh sự tự tin cực lớn trước khi bước sang Phần 03 (Cấu trúc dữ liệu)!

---

### 02. Bản đồ Hội Tụ Kiến Thức Bài 001–015 Trong Sản Phẩm `Night Foraging Run v0.2`

| Bộ phận trong Game `Night Foraging Run v0.2` | Kỹ thuật C++ đảm nhiệm | Bài gốc |
| :--- | :--- | :--- |
| Lưu bản chạy ổn định trước và sau khi tự mod luật mới | `git status`, `git add`, `git commit` | Bài 003 |
| Các hằng cân bằng game (`kMaxHp`, `kMaxCarry`, `kInitialNightTurns`) & kẹp biên `[min, max]` | `const int`, phép chia nguyên `/`, `if / else` | Bài 004–008 |
| Điều kiện duy trì chuyến đi khi chưa rút về, còn máu **và** trời chưa sáng | `!hasReturnedToNode && duplioHp > 0 && nightTurnsLeft > 0` | Bài 009 & 014 |
| Tách biệt các hàm tính xung, kẹp biên, vẽ thanh HUD, in bảng điều khiển | Hàm truyền bằng giá trị (*Pass-by-Value*), `Scope` sạch | Bài 010–011 |
| Đặt định danh cho cá thể `Duplio`, bắt tên rỗng/khoảng trắng & ghi Nhật ký hành trình | `std::string`, `std::getline`, `+=`, `std::to_string` | Bài 012 |
| Đọc lựa chọn menu `[1..3]` và cường độ xung `[1..3]` bất tử trước chữ rác & `EOF` | `std::cin >>`, `.eof()`, `.clear()`, `.ignore(...)` | Bài 013 |
| Giữ nhịp toàn bộ phiên trinh sát đêm và điều hướng thoát sạch | `while`, `break`, `continue`, điểm hội tụ kết cục | Bài 014 |
| Chạy chuỗi xung khai thác liên tiếp `[1..3]` & vẽ thanh máu/kho `[####......]` | `for (int i{0}; i < N; ++i)`, Debugger `Watch` | Bài 015 |

---

### 03. Kiến trúc 3 Pha Của Một Chuyến Đi Hoàn Chỉnh (*3-Phase Run Architecture*)

Mọi tựa game theo lượt / Roguelike (từ bản console này cho tới vòng lặp một màn chơi trên Unreal Engine sau này) đều tuân theo trục xương sống **3 Pha một chiều** không bao giờ quay ngược:

```mermaid
flowchart TD
    P1["PHA 1: KHỞI HÀNH (Startup Gate)<br/>- Thiết lập trạng thái gốc (HP=45, Theiti=0/15, Đêm=6 nhịp)<br/>- Đọc định danh Duplio bằng std::getline<br/>- Chắn EOF sớm; nếu tên rỗng -> cấp mã 'Duplio-Zero'"] --> P2
    subgraph P2["PHA 2: VÒNG LẶP CHIẾN DỊCH ĐÊM (Main while Loop)"]
        HUD["In HUD Thanh Máu / Túi Theiti / Nhịp đêm"] --> INPUT{"Đọc lệnh Menu 1..3<br/>(Chắn EOF / Sai chữ / Ngoài miền)"}
        INPUT -->|"Chọn 1"| ACT1["Hành động 1: Khai thác 1..3 xung (Vòng for)<br/>+Theiti, -HP, -1 nhịp đêm, ghi Nhật ký"]
        INPUT -->|"Chọn 2"| ACT2["Hành động 2: Tái tạo sinh học<br/>-2 Theiti -> +18 HP, -1 nhịp đêm, ghi Nhật ký"]
        INPUT -->|"Chọn 3"| ACT3["Hành động 3: Rút về MyceliumNode<br/>hasReturnedToNode = true"]
    end
    P2 -->|"Thoát khi: Rút về || HP == 0 || Hết đêm || EOF"| P3["PHA 3: ĐIỂM HỘI TỤ KẾT CỤC (Resolution & Chronicle)<br/>- Phân loại đúng 1 trong 4 kết cục (Đại thắng / Rút an toàn / Tử trận / Bình minh càn quét / EOF)<br/>- Tính số mảnh Theiti thực tế nhập kho Devouka & In trọn Nhật ký chuyến đi"]
```

---

### 04. Thiết Kế Tam Giác Cân Bằng Rủi Ro — Phần Thưởng (*Risk-Reward Triangle*)

Để chuyến đi kéo dài **2–3 phút** thực sự khiến người chơi phải suy tính ở từng lần bấm phím (chứ không phải nhắm mắt bấm `1` liên tục là thắng!), ta khóa 3 thông số giằng co chặt chẽ với nhau:

1. **Máu sinh học mỏng manh (`duplioHp = 45 / 45`):**
   - Mỗi lần khai thác, người chơi được chọn ép **`1`, `2`, hoặc `3` xung liên tiếp**:
     - Xung 1 & Xung 2: an toàn vừa phải (`+2 Theiti`, `-8 HP` mỗi xung → chọn 2 xung được `+4 Theiti`, mất `16 HP`).
     - **Xung thứ 3 (Cộng hưởng Lõi `Theiti`):** thưởng vọt gấp đôi ở xung cuối (`+4 Theiti` → tổng cả đợt 3 xung thu tới **`+8 Theiti`**!), nhưng chấn động âm thanh hút chùm đèn pha `Invader` quét trúng gây **`-14 HP`** (tổng cả đợt 3 xung mất tới **`30 HP`**!).
   - Hệ quả chiến thuật: Nếu người chơi tham lam ép `3` xung hai lần liên tiếp mà không hồi máu (`45 - 30 = 15 HP`, đợt sau mất `8 + 8` ngay ở xung thứ 2 là tụt về `0 HP`!), **`Duplio` chắc chắn tử trận ngay tại xung 2 của đợt thứ hai!**
2. **Chi phí Tái tạo tế bào (`[2] Hấp thụ 2 Theiti -> hồi +18 HP`):**
   - Muốn sống sót để ép đợt cộng hưởng 3 xung lần thứ hai, người chơi buộc phải đốt `2` mảnh `Theiti` đang giữ để đẩy máu từ `15 HP` lên `33 HP` (đủ sức chịu tiếp đợt `-30 HP` thứ hai và còn thoi thóp `3 HP`!).
3. **Đồng hồ đếm ngược Bóng tối (`nightTurnsLeft = 6` nhịp đêm):**
   - Người chơi không thể chỉ rón rén nhặt từng `1` xung rồi hồi máu mãi được, vì hết `6` nhịp đêm mà chưa bấm `[3] Rút về MyceliumNode` thì bình minh ập tới — đội tuần tra `Invader` càn quét làm rơi mất `3` mảnh `Theiti` trên đường tháo chạy!

---

### 05. Năm Bất Biến Toàn Cục (*Global Invariants*) Bảo Vệ Trạng Thái Game

Trong suốt mọi nhịp chạy của chương trình, **5 bất biến** sau luôn được bảo chứng 100%:
1. **Bất biến Máu:** `0 <= duplioHp && duplioHp <= kMaxHp` (`45`).
2. **Bất biến Túi Sinh Khối:** `0 <= carriedTheiti && carriedTheiti <= kMaxCarry` (`15`).
3. **Bất biến Đồng Hồ Đêm:** `0 <= nightTurnsLeft && nightTurnsLeft <= kInitialNightTurns` (`6`).
4. **Bất biến Công Bằng Lượt Chơi:** Mọi thao tác bị từ chối (gõ chữ sai định dạng, chọn số ngoài menu, hủy chọn số xung, bấm hồi máu khi chưa đủ `2 Theiti` hoặc khi máu đã đầy, bấm khai thác khi túi đã kịch trần `15/15`) **đều KHÔNG làm mất `nightTurnsLeft` và KHÔNG làm suy suyển máu hay tài nguyên**!
5. **Bất biến Kho Nhập Cuối (`bankedTheiti`):** Luôn `>= 0` (kể cả khi bị phạt rơi `3` mảnh lúc bình minh mà trong túi chỉ có `2` mảnh thì kho nhận `0`, không bao giờ âm!).

#### ⏸️ Trạm tự kiểm Chặng 1 (30 giây)
1. Với `duplioHp = 45`, tại sao người chơi chọn Khai thác `3` xung ở Bước 1 (`HP` còn `15`, `Theiti = 8`), rồi chọn Tái tạo ở Bước 2 (`-2 Theiti`, `+18 HP`), rồi lại chọn Khai thác `3` xung ở Bước 3, cuối cùng bấm Rút lui ở Bước 4 lại thu về được tới `14` mảnh `Theiti` an toàn?
2. Nếu người chơi bấm `[2] Tái tạo` ngay ở nhịp đầu tiên lúc `carriedTheiti == 0` và `duplioHp == 45`, `nightTurnsLeft` vẫn là `6` hay giảm xuống `5`?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 1</summary>

1. Bước 1 (1 nhịp đêm): `+8 Theiti` (`8`), `-30 HP` (`15 HP`). Bước 2 (1 nhịp đêm): `-2 Theiti` (`6`), `+18 HP` (`33 HP`). Bước 3 (1 nhịp đêm): `+8 Theiti` (`14`), `-30 HP` (`3 HP` — vừa khít còn sống!). Bước 4: Rút về trong khi vẫn còn dư nhịp đêm → bảo toàn 100% **`14` mảnh `Theiti`** đạt mốc Đại thắng Đột biến (`>= 10`)!
2. **`nightTurnsLeft` vẫn giữ nguyên là `6`**! Theo Bất biến #4, hành động không đủ điều kiện thực thi bị từ chối ngay ở cổng kiểm tra (`continue;`) trước dòng `--nightTurnsLeft`.
</details>

---

# CHẶNG 2 — PHẦN II. GIẢI PHẪU CHI TIẾT CÁC MÔ-ĐUN CƠ KHÍ & TINH TẾ THIẾT KẾ GAME

### 06. Pha 1 — Cổng Khởi Hành Với `std::getline`: Bắt Cả Chuỗi Rỗng Lẫn Khoảng Trắng

Ở đầu chuyến đi, ta dùng `std::getline(std::cin, duplioCallsign)` (Bài 012) để người chơi đặt tên có khoảng trắng như `"Duplio Stalker 04"`.
Hãy nhìn cách cổng khởi hành xử lý gọn cả 2 ca biên trong vài dòng:
```cpp
if (!std::getline(std::cin, duplioCallsign)) {
    // Ca biên 1: Chạm EOF ngay khi vừa mở game -> dừng sạch ngay lập tức
    return 0;
}

if (duplioCallsign.find_first_not_of(" \t") == std::string::npos) {
    // Ca biên 2: Chuỗi rỗng "" (bấm thẳng Enter) HOẶC chỉ toàn dấu cách "   "
    duplioCallsign = "Duplio-Zero";
}
```
Sau bước này, `duplioCallsign` luôn đảm bảo 100% có tên hiển thị đẹp đẽ trên khung HUD và trong Nhật ký hành trình! *(Và vì `std::getline` đã tiêu thụ luôn dấu `'\n'`, bộ đệm `std::cin` hoàn toàn sạch sẽ khi bước vào vòng lặp `while` đọc số bằng `std::cin >>` ở Pha 2!).*

---

### 07. Tinh Tế Lập Trình Game HUD: Bẫy Chia Nguyên Ở `3/45 HP` (Nối Bài 006 + 007 + 015)

Trong hàm vẽ thanh trạng thái `BuildMeterBar(current, maximum, barWidth)` (với `barWidth = 10` ô), công thức tỷ lệ số nguyên từ Bài 006 là:
```cpp
int filled{(current * barWidth) / maximum};
```
Hãy thử thay con số thực tế ở kịch bản sống sót nghẹt thở vừa rồi: **`duplioHp = 3` trên `kMaxHp = 45`**!
- `(3 * 10) / 45` = `30 / 45` = **`0`** (vì phép chia hai số `int` cắt bỏ hoàn toàn phần thập phân `0.666...`)!
- Nếu đem vẽ thẳng `filled = 0`, thanh máu trên màn hình của một cá thể `Duplio` **đang còn sống (`3/45 HP`)** sẽ hiện ra trống rỗng **`[..........]`** giống hệt lúc đã chết (`0/45 HP`)!

Trong lập trình UI/HUD game thương mại, đây là một quy tắc kinh điển gọi là **"Bất biến Vạch Máu Cuối Cùng" (*Last Sliver UI Rule*)**:
```cpp
if (current > 0 && filled == 0) {
    filled = 1; // Còn sống (> 0) thì thanh máu LUÔN phải sáng ít nhất 1 vạch [#.........]!
}
```
Chỉ 3 dòng `if` nhỏ bé kết hợp Bài 006 và Bài 007, nhưng thể hiện đúng con mắt tinh tường của một người làm game chăm chút trải nghiệm người chơi!

---

### 08. Hành Động #1 — Nhập Số Cấp 2 & Vòng `for` Xung Lồng Trong `while`

Khi người chơi chọn `[1]` ở menu ngoài, chương trình hỏi tiếp một con số cấp 2: *"Chọn số xung khai thác liên tiếp `[1..3]`"*.
Ba điểm kỹ thuật cực kỳ chặt chẽ ở đây cần chú ý:
1. **Kiểm tra `EOF` ở cả lần nhập cấp 2:** Nếu luồng đầu vào bị ngắt đúng lúc đang hỏi số xung (`1` rồi `EOF`), chương trình bật `wasSignalLost = true;` và `break;` thoát thẳng ra khỏi vòng `while` ngoài một cách êm ái!
2. **Hủy thao tác an toàn khi nhập sai số xung:** Nếu ở bước chọn số xung người chơi gõ chữ `"abc"` hoặc số `5` (ngoài `[1..3]`), chương trình khôi phục luồng, in thông báo hủy thao tác và `continue;` quay về menu chính **trước khi chạy `--nightTurnsLeft`** — người chơi không bị mất oan lượt đêm!
3. **Tính đúng lượng `Theiti` thực nhận khi túi chạm trần trong vòng `for`:**
   Giả sử túi đang có `14/15` mảnh, xung này đáng lẽ cho `+4` mảnh nhưng bị `ClampInt` kẹp trần ở `15/15`. Lượng mảnh **thực sự nhặt thêm được** phải tính bằng `const int actualGain{carriedTheiti - oldTheiti};` (`15 - 14 = 1`), nhờ vậy cả dòng in ra màn hình lẫn cuốn Nhật ký cuối trận đều ghi trung thực `+1 Theiti`, không bao giờ ghi khống `+4 Theiti`!

---

### 09. Hành Động #2 — Tái Tạo Sinh Học Có Kiểm Tiền Điều Kiện Kép

Ở nhánh `menuChoice == 2`, hai cổng kiểm tra tiền điều kiện đứng gác ngay đầu nhánh:
1. `if (carriedTheiti < kHealTheitiCost)` → chưa đủ `2` mảnh `Theiti` để đốt → báo rõ số mảnh đang thiếu và `continue;`.
2. `if (duplioHp >= kMaxHp)` → máu đang đầy `45/45` → chặn người chơi bấm nhầm làm lãng phí `2` mảnh `Theiti` vô ích và `continue;`!

Chỉ khi cả hai cổng đều qua, giao dịch mới thực sự trừ `nightTurnsLeft`, trừ `carriedTheiti` và cộng máu có kẹp trần `ClampInt(duplioHp + kHealHpAmount, 0, kMaxHp)`.

---

### 10. Pha 3 — Thứ Tự Ưu Tiên Tuyệt Đối Khi Phân Loại Kết Cục Sau Vòng Lặp

Hãy đặt câu hỏi phản biện sắc bén của Bài 007 & 009:
> *"Chuyện gì xảy ra nếu ở đúng **nhịp đêm cuối cùng** (`nightTurnsLeft` giảm từ `1` về `0`), người chơi chọn khai thác và bị đèn pha `Invader` bắn tụt **`duplioHp` về `0`** luôn? Khi thoát khỏi vòng `while`, **CẢ HAI điều kiện `duplioHp <= 0` VÀ `nightTurnsLeft == 0` đều đang đúng!** Vậy kết cục phải tính là Tử Trận hay Bình Minh Càn Quét?"*

Về mặt logic thế giới game: `Duplio` đã gục chết ngay trong lúc khai thác rồi thì không còn sống tới lúc bình minh để tháo chạy nữa — do đó **Tử trận (`duplioHp <= 0`) bắt buộc phải được ưu tiên xét TRƯỚC Hết đêm (`nightTurnsLeft == 0`)**!

Thứ tự chuỗi `if / else if / else` tại Điểm Hội Tụ Pha 3 vì vậy được sắp xếp chặt chẽ không một kẽ hở:
1. `if (wasSignalLost)` → Ngắt luồng hệ thống (`EOF`).
2. `else if (hasReturnedToNode)` → Đã chủ động về tới hạch rễ an toàn (xét tiếp `>= 10` mảnh để phong hạng Đại Thắng Đột Biến).
3. `else if (duplioHp <= 0)` → Đã tử trận ngoài vùng tối (thu hồi `50%` mảnh `Theiti`).
4. `else` → Chắc chắn 100% là còn sống (`duplioHp > 0`), chưa rút về (`!hasReturnedToNode`), không mất luồng (`!wasSignalLost`), tức thoát vòng lặp do **`nightTurnsLeft == 0`** (Bình minh càn quét, rơi mất `3` mảnh)!

#### ⏸️ Trạm tự kiểm Chặng 2 (30 giây)
1. Tại sao trong `BuildMeterBar`, ta không sửa công thức thành làm tròn lên cho mọi giá trị, mà chỉ viết `if (current > 0 && filled == 0) { filled = 1; }`?
2. Nếu đảo nhánh `nightTurnsLeft == 0` lên nằm trước nhánh `duplioHp <= 0` ở Pha 3, bug logic nào sẽ xảy ra ở nhịp đêm cuối cùng?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 2</summary>

1. Vì khi `current == 0` (đã chết thật hoặc túi rỗng thật `0/15`), thanh trạng thái **bắt buộc phải hiển thị `0` vạch `[..........]`**; chỉ khi thực thể vẫn còn dương (`current > 0`) mà phép chia nguyên làm hụt về `0` thì mới nâng lên `1` vạch để phân biệt sống với chết!
2. Nếu ở nhịp đêm cuối cùng (`nightTurnsLeft` giảm từ `1` về `0`), `Duplio` bị bắn chết (`duplioHp == 0`), chương trình sẽ báo nhầm là *"Bình minh càn quét (Duplio tháo chạy rơi 3 mảnh)"* cho một cá thể thực chất đã tử trận!
</details>

---

# CHẶNG 3 — PHẦN III. LỘ TRÌNH 3 BUỔI × 60 PHÚT RÁP SẢN PHẨM CÙNG AI

### 11. Kế Hoạch 3 Buổi × 60 Phút Chuẩn Mục Tiêu SMART Của Lộ Trình POA96

Khi anh tự thực hành bài Thành tựu 2 này trên Visual Studio, đừng cố làm tất cả trong một lèo lúc đang mệt. Hãy chia gọn thành **3 buổi 60 phút** cực kỳ nhàn và chắc:

- **Buổi 1 (60 phút) — Dựng Móng & Khởi Hành:**
  - Tạo project Console C++20 mới trên Visual Studio (bật `/std:c++20` và `/utf-8`).
  - Đưa các hằng cân bằng game, các hàm phụ trợ thuần (`ClampInt`, `BuildMeterBar`, `GetSinglePulseTheitiGain`, `GetSinglePulseHpCost`) và **Pha 1 (Đặt tên `Duplio` bằng `std::getline`)** vào chạy thử trước.
  - Kiểm tra nhập tên có dấu cách, nhập tên rỗng `Enter`, rồi tạo mốc `git commit -m "feat(poa16): setup helpers and startup gate"`.
- **Buổi 2 (60 phút) — Ráp Vòng Lặp Chiến Dịch Đêm & Chơi Thử:**
  - Ghép tiếp **Pha 2 (Vòng lặp `while` 3 lựa chọn)** và **Pha 3 (Điểm hội tụ 4 kết cục + Nhật ký)**.
  - Bấm chạy chơi thử tay 3–4 ván (2–3 phút/ván): thử một ván thắng lớn, một ván tham lam chết ở xung 3, một ván cù nhây hết 6 nhịp đêm. Tạo mốc `git commit -m "feat(poa16): complete Night Foraging Run v0.2 loop"`.
- **Buổi 3 (60 phút) — Nghiệm Thu 8 Ca Biên, Soi Debugger & Đóng Dấu Bản Mod Của Riêng Anh:**
  - Chạy rà soát đủ **Bảng Nghiệm Thu 8 Ca** ở Mục 16; đặt thử 1 Breakpoint `F9` trong vòng `for` của Hành động #1 để nhìn `duplioHp` và `carriedTheiti` nhảy từng xung trên bảng `Watch`.
  - Chọn **1 trong 3 Gói Mod** ở Chặng 5 (hoặc tự sáng tác 1 luật mới của anh), code vào, chạy kiểm chứng lại và `git commit -m "feat(poa16): custom gameplay rule mod"`. **Chính thức chinh phục Thành tựu 2!**

---

### 12. Mẫu Prompt Chuẩn Kỹ Sư Khi Nhờ AI Hỗ Trợ Mở Rộng Ở Phạm Vi Bài 016

Nếu anh muốn nhờ AI (kể cả một AI khác khi tạm nghỉ gói) viết thêm tính năng hoặc kiểm tra bản mod của anh cho Bài 016, hãy dán kèm đoạn khóa phạm vi kỹ thuật này để AI không phá vỡ kiến trúc lộ trình của anh:

```text
Ngữ cảnh: Tôi đang làm Bài 016 (Thành tựu 2) lộ trình C++20 Path Of Awakening, bối cảnh game Prototype of Devourer (5 thực thể: Devouka, Theiti, Duplio, MyceliumNode, Invader).
Ràng buộc kỹ thuật BẮT BUỘC:
1. Chỉ dùng C++20 thuần trong phạm vi Bài 001-015: biến, const, if/else, &&/||/!, hàm truyền bằng giá trị (pass-by-value), std::string, std::getline, std::to_string, std::cin >> kèm kiểm tra eof() + clear() + ignore(numeric_limits<streamsize>::max(), '\n'), vòng lặp while và vòng lặp đếm for.
2. TUYỆT ĐỐI CHƯA DÙNG: std::vector, mảng, struct/class tự định nghĩa, enum/switch, con trỏ, tham chiếu (&), exception hay thư viện ngoài.
3. Mọi thao tác nhập lỗi hoặc không đủ điều kiện không được trừ lượt chơi hay làm hỏng trạng thái hiện tại.
```

---

### 13. Ba Bẫy Tích Hợp Hay Gặp Nhất Khi Ghép Nhiều Bài Vào Chung Một File

1. **Bẫy thứ tự `getline` và `cin >>`:**
   - Trong `Night Foraging Run v0.2`, Pha 1 dùng `std::getline` trước rồi Pha 2 mới dùng `std::cin >>` → hoàn toàn êm vì `getline` đã nuốt sạch `'\n'`!
   - Nhưng nếu anh mod thêm tính năng *"Đặt ghi chú chiến thuật bằng `getline`"* ở **bên trong** vòng lặp `while` (sau khi vừa `std::cin >> menuChoice`), hãy yên tâm là nhờ dòng `DiscardRemainingLine();` nằm ngay sau mỗi lệnh `std::cin >>` thành công, bộ đệm luôn sạch bóng `'\n'`!
2. **Bẫy dùng `return 0;` thay vì `break;` khi gặp `EOF` giữa chuyến đi:**
   - Ở Pha 1 (chưa bắt đầu chuyến đi), gặp `EOF` dùng `return 0;` thoát luôn là hợp lý.
   - Ở Pha 2 (người chơi đã đi được 3 bước và nhặt được `8` mảnh `Theiti`), gặp `EOF` nên bật `wasSignalLost = true;` rồi **`break;`** để chương trình vẫn chảy xuống Pha 3 in trọn vẹn cuốn Nhật ký 3 bước đã đi thay vì tắt phụt màn hình mất sạch dấu vết!
3. **Bẫy ghi Nhật ký số liệu "ảo" chưa qua kẹp biên:**
   - Luôn ghi vào `runChronicle` phần chênh lệch thực tế sau khi đã `ClampInt` (`carriedTheiti - oldTheiti` và `duplioHp - oldHp`).

---

# CHẶNG 4 — PHẦN IV. MÃ NGUỒN HOÀN CHỈNH `NIGHT FORAGING RUN v0.2` & MA TRẬN NGHIỆM THU 8 CA

### 14. Full Source Code Chuẩn C++20 — `poa16_night_foraging_run.cpp`

> [!NOTE]
> Toàn bộ mã nguồn 235 dòng dưới đây là một file `.cpp` độc lập hoàn chỉnh, đã được biên dịch kiểm thử thực tế với `g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror` (0 lỗi, 0 cảnh báo) và chạy nghiệm thu qua toàn bộ các kịch bản thắng, tử trận, hết đêm, tên rỗng, sai chữ, ngoài miền và `EOF`.

```cpp
#include <iostream>
#include <limits>
#include <string>

void DiscardRemainingLine() {
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
}

int ClampInt(int value, int minValue, int maxValue) {
    if (value < minValue) {
        return minValue;
    }
    if (value > maxValue) {
        return maxValue;
    }
    return value;
}

// Vẽ thanh trạng thái trực quan bằng vòng lặp for (Bài 006 + 007 + 012 + 015)
std::string BuildMeterBar(int current, int maximum, int barWidth) {
    int filled{(current * barWidth) / maximum};
    if (current > 0 && filled == 0) {
        filled = 1; // Bất biến HUD: còn dương (> 0) luôn hiện ít nhất 1 vạch!
    }
    filled = ClampInt(filled, 0, barWidth);

    std::string bar{"["};
    for (int i{0}; i < barWidth; ++i) {
        if (i < filled) {
            bar += '#';
        } else {
            bar += '.';
        }
    }
    bar += "]";
    return bar;
}

// Tính mảnh Theiti thu được ở từng xung trong chu kỳ khai thác (1-based)
int GetSinglePulseTheitiGain(int humanPulse) {
    if (humanPulse == 3) {
        return 4; // Xung thứ 3 kích hoạt Cộng Hưởng Lõi Theiti!
    }
    return 2;
}

// Tính sát thương hao mòn / đèn pha Invader ở từng xung (1-based)
int GetSinglePulseHpCost(int humanPulse) {
    if (humanPulse == 3) {
        return 14; // Tiếng vang cộng hưởng thu hút hỏa lực đèn pha Invader!
    }
    return 8;
}

void PrintTacticalHud(
    std::string duplioCallsign,
    int duplioHp,
    int maxHp,
    int carriedTheiti,
    int maxCarry,
    int nightTurnsLeft
) {
    std::cout << "\n------------------------------------------------------------\n";
    std::cout << "Ca the: [" << duplioCallsign << "] | Nhip dem con lai: "
              << nightTurnsLeft << "\n";
    std::cout << "HP    : " << BuildMeterBar(duplioHp, maxHp, 10) << ' '
              << duplioHp << "/" << maxHp << " | "
              << "Theiti: " << BuildMeterBar(carriedTheiti, maxCarry, 10) << ' '
              << carriedTheiti << "/" << maxCarry << "\n";
    std::cout << "[1] Khai thac mach Theiti (1-3 xung)  "
              << "[2] Hap thu 2 Theiti hoi +18 HP  "
              << "[3] Rut ve MyceliumNode\n";
    std::cout << "Lenh dieu phoi (1-3): ";
}

int main() {
    const int kMaxHp{45};
    const int kMaxCarry{15};
    const int kInitialNightTurns{6};
    const int kHealTheitiCost{2};
    const int kHealHpAmount{18};

    int duplioHp{kMaxHp};
    int carriedTheiti{0};
    int nightTurnsLeft{kInitialNightTurns};
    int actionCount{0};

    bool hasReturnedToNode{false};
    bool wasSignalLost{false};

    std::cout << "============================================================\n";
    std::cout << "  PROTOTYPE OF DEVOURER - MILESTONE 2: NIGHT FORAGING v0.2  \n";
    std::cout << "============================================================\n";
    std::cout << "Boi canh: Man dem bao phu. Hay dieu phoi Duplio roi khoi vung\n";
    std::cout << "an toan MyceliumNode de thu thap manh Theiti truoc binh minh!\n\n";

    // PHA 1: LUẬT KHỞI HÀNH (Bài 012 - std::getline, bắt EOF và chuỗi rỗng/khoảng trắng)
    std::cout << "Dat dinh danh cho ca the Duplio xuat kich: ";
    std::string duplioCallsign{};
    if (!std::getline(std::cin, duplioCallsign)) {
        std::cout << "-> [EOF] Mat ket noi tu Hach Re ngay luc khoi hanh. Huy chuyen di.\n";
        return 0;
    }

    if (duplioCallsign.find_first_not_of(" \t") == std::string::npos) {
        duplioCallsign = "Duplio-Zero";
        std::cout << "-> [Canh bao ten rong] He thong Devouka cap ma mac dinh: ["
                  << duplioCallsign << "]\n";
    } else {
        std::cout << "-> [Xuat kich] Da ket noi than kinh voi [" << duplioCallsign << "]!\n";
    }

    std::string runChronicle{
        "--- NHAT KY CHUYEN DI CUA [" + duplioCallsign + "] ---\n"
    };

    // PHA 2: VÒNG LẶP CHIẾN DỊCH CHÍNH (Bài 014 - Điều kiện tiếp tục De Morgan)
    while (!hasReturnedToNode && duplioHp > 0 && nightTurnsLeft > 0) {
        PrintTacticalHud(
            duplioCallsign,
            duplioHp,
            kMaxHp,
            carriedTheiti,
            kMaxCarry,
            nightTurnsLeft
        );

        int menuChoice{};
        if (!(std::cin >> menuChoice)) {
            if (std::cin.eof()) {
                std::cout << "\n-> [EOF] Mat tin hieu dieu khien giua dem!\n";
                wasSignalLost = true;
                break;
            }
            std::cin.clear();
            DiscardRemainingLine();
            std::cout << "-> [Loi dinh dang] Vui long nhap phim so 1, 2 hoac 3!\n";
            continue;
        }
        DiscardRemainingLine();

        // HÀNH ĐỘNG 1: ĐỘT KÍCH KHAI THÁC THEO CHU KỲ XUNG (Bài 013 + Bài 015 for)
        if (menuChoice == 1) {
            if (carriedTheiti >= kMaxCarry) {
                std::cout << "-> [Tu choi] Tui sinh khoi da day (" << kMaxCarry
                          << "/" << kMaxCarry << ")! Hay chon [3] rut ve hach re!\n";
                continue;
            }

            std::cout << "   Chon so xung khai thac lien tiep [1..3] (xung 3 cong huong cao, rui ro lon): ";
            int targetPulses{};
            if (!(std::cin >> targetPulses)) {
                if (std::cin.eof()) {
                    std::cout << "\n-> [EOF] Mat tin hieu khi dang chon so xung!\n";
                    wasSignalLost = true;
                    break;
                }
                std::cin.clear();
                DiscardRemainingLine();
                std::cout << "   -> [Loi dinh dang] So xung phai la so nguyen 1..3! Huy thao tac.\n";
                continue;
            }
            DiscardRemainingLine();

            if (targetPulses < 1 || targetPulses > 3) {
                std::cout << "   -> [Ngoai mien] So xung " << targetPulses
                          << " khong hop le (chi chon 1..3)! Huy thao tac.\n";
                continue;
            }

            ++actionCount;
            --nightTurnsLeft;
            int totalGainThisTurn{0};
            int totalDmgThisTurn{0};

            for (int i{0}; i < targetPulses; ++i) {
                const int humanPulse{i + 1};
                const int pulseGain{GetSinglePulseTheitiGain(humanPulse)};
                const int pulseDmg{GetSinglePulseHpCost(humanPulse)};

                const int oldTheiti{carriedTheiti};
                carriedTheiti = ClampInt(carriedTheiti + pulseGain, 0, kMaxCarry);
                duplioHp = ClampInt(duplioHp - pulseDmg, 0, kMaxHp);

                totalGainThisTurn += (carriedTheiti - oldTheiti);
                totalDmgThisTurn += pulseDmg;

                std::cout << "   * [Xung " << humanPulse << "/" << targetPulses
                          << "] +" << (carriedTheiti - oldTheiti) << " Theiti, -"
                          << pulseDmg << " HP -> (HP: " << duplioHp
                          << ", Theiti: " << carriedTheiti << "/" << kMaxCarry << ")\n";

                if (duplioHp == 0) {
                    std::cout << "   ! [Bao dong do] Den pha Invader ban guc Duplio tai xung "
                              << humanPulse << "!\n";
                    break;
                }
            }

            runChronicle += "Buoc #" + std::to_string(actionCount) +
                            " [Khai thac " + std::to_string(targetPulses) + " xung]: +" +
                            std::to_string(totalGainThisTurn) + " Theiti, -" +
                            std::to_string(totalDmgThisTurn) + " HP (Con " +
                            std::to_string(duplioHp) + " HP)\n";
        }
        // HÀNH ĐỘNG 2: HẤP THỤ THEITI TÁI TẠO SINH HỌC
        else if (menuChoice == 2) {
            if (carriedTheiti < kHealTheitiCost) {
                std::cout << "-> [Tu choi] Can it nhat " << kHealTheitiCost
                          << " manh Theiti trong tui de tai tao (hien co "
                          << carriedTheiti << ")!\n";
                continue;
            }
            if (duplioHp >= kMaxHp) {
                std::cout << "-> [Tu choi] Mau Duplio da day (" << duplioHp
                          << "/" << kMaxHp << ")!\n";
                continue;
            }

            ++actionCount;
            --nightTurnsLeft;
            carriedTheiti -= kHealTheitiCost;
            const int oldHp{duplioHp};
            duplioHp = ClampInt(duplioHp + kHealHpAmount, 0, kMaxHp);
            const int actualHealed{duplioHp - oldHp};

            std::cout << "-> [Tai tao] Tieu hao " << kHealTheitiCost
                      << " Theiti -> Hoi phuc +" << actualHealed
                      << " HP (HP: " << duplioHp << "/" << kMaxHp << ")!\n";

            runChronicle += "Buoc #" + std::to_string(actionCount) +
                            " [Tai tao sinh hoc]: -" + std::to_string(kHealTheitiCost) +
                            " Theiti, +" + std::to_string(actualHealed) +
                            " HP (Len " + std::to_string(duplioHp) + " HP)\n";
        }
        // HÀNH ĐỘNG 3: RÚT VỀ VÙNG AN TOÀN MYCELIUMNODE
        else if (menuChoice == 3) {
            ++actionCount;
            hasReturnedToNode = true;
            std::cout << "-> [Rut lui an toan] Duplio luon qua bong toi tro ve MyceliumNode!\n";
            runChronicle += "Buoc #" + std::to_string(actionCount) +
                            " [Rut ve MyceliumNode]: Tro ve an toan voi " +
                            std::to_string(carriedTheiti) + " manh Theiti.\n";
        }
        // LỰA CHỌN NGOÀI MIỀN MENU
        else {
            std::cout << "-> [Ngoai mien] Lenh so " << menuChoice
                      << " khong ton tai (chi chon 1, 2 hoac 3)!\n";
        }
    }

    // PHA 3: ĐIỂM HỘI TỤ KẾT CỤC & TỔNG KẾT CHUYẾN ĐI
    std::string finalOutcome{};
    int bankedTheiti{0};

    if (wasSignalLost) {
        finalOutcome = "NGAT KET NOI LUONG (EOF - Bao luu tam thoi)";
        bankedTheiti = carriedTheiti;
    } else if (hasReturnedToNode) {
        bankedTheiti = carriedTheiti;
        if (bankedTheiti >= 10) {
            finalOutcome = "DAI THANG DOT BIEN (Rut ve an toan >= 10 Theiti!)";
        } else {
            finalOutcome = "RUT LUI AN TOAN (Bao toan 100% manh Theiti)";
        }
    } else if (duplioHp <= 0) {
        finalOutcome = "DUPLIO TU TRAN (Mang re Mycelium thu hoi 50% tin hieu Theiti)";
        bankedTheiti = carriedTheiti / 2;
    } else {
        finalOutcome = "BINH MINH CAN QUET (Rut khan cap duoi hoa luc Invader: roi mat 3 Theiti)";
        bankedTheiti = ClampInt(carriedTheiti - 3, 0, kMaxCarry);
    }

    std::cout << "\n============================================================\n";
    std::cout << runChronicle;
    std::cout << "------------------------------------------------------------\n";
    std::cout << "Ket cuc chuyen di : " << finalOutcome << '\n';
    std::cout << "Theiti mang theo  : " << carriedTheiti << " manh\n";
    std::cout << "Theiti nhap kho   : " << bankedTheiti << " manh (tich luy cho Devouka)\n";
    std::cout << "============================================================\n";
    return 0;
}
```

---

### 15. Bảng Hợp Đồng Các Mô-đun Hàm (`Module Function Contracts`)

| Hàm thành phần | Đầu vào & Tiền điều kiện | Đầu ra & Cam kết bất biến | Tác dụng phụ |
| :--- | :--- | :--- | :--- |
| `ClampInt(val, minV, maxV)` | `minV <= maxV` (`int`). | Trả về số nguyên luôn nằm khít trong đoạn `[minV, maxV]`. | Không (*Pure*). |
| `BuildMeterBar(cur, max, w)` | `max > 0`, `w > 0`. | Chuỗi thanh đo dài `w + 2` byte (`"[###...]"`); nếu `cur > 0` luôn sáng ít nhất `1` ô `'#'`. | Không (*Pure*). |
| `GetSinglePulseTheitiGain(p)` | `1 <= p <= 3` (`1`-based). | Trả về `4` khi `p == 3`, ngược lại trả về `2`. | Không (*Pure*). |
| `GetSinglePulseHpCost(p)` | `1 <= p <= 3` (`1`-based). | Trả về `14` khi `p == 3`, ngược lại trả về `8`. | Không (*Pure*). |
| `PrintTacticalHud(...)` | Bản sao trạng thái hiện tại. | Hiển thị bảng điều khiển chiến thuật lên `std::cout`. | Chỉ xuất `std::cout`. |
| `DiscardRemainingLine()` | Luồng `std::cin` không ở trạng thái `fail`. | Rút bỏ mọi ký tự còn lại trên dòng hiện tại tới hết `'\n'`. | Xả dòng trên `std::cin`. |

---

### 16. Ma Trận Nghiệm Thu 8+ Ca Bắt Buộc Của Thành Tựu 2 (*Acceptance Matrix*)

Theo đúng chuẩn hoàn thành Bài 016 của lộ trình `POA96`, một bản build đạt chuẩn phải vượt qua trọn vẹn các ca nghiệm thu dưới đây:

| Ca Nghiệm Thu | Kịch bản thao tác thực tế | Kết quả hệ thống phản hồi | Trạng thái Đạt |
| :--- | :--- | :--- | :--- |
| **Ca 1 (Hành động thường #1)** | Chọn `1` → nhập `3` xung | Chạy đúng 3 xung (`+2, +2, +4`), `Theiti` tăng `0 -> 8`, `HP` giảm `45 -> 15`, `nightTurnsLeft` giảm `6 -> 5`. | ✅ Đã kiểm chứng |
| **Ca 2 (Hành động thường #2)** | Đang có `8 Theiti, 15 HP` → chọn `2` | Trừ `2 Theiti` (còn `6`), hồi `+18 HP` (lên `33 HP`), `nightTurnsLeft` giảm `5 -> 4`. | ✅ Đã kiểm chứng |
| **Ca 3 (Lệnh chữ sai định dạng)** | Gõ `"hide"` ở Menu chính hoặc `"abc"` ở ô chọn xung | Báo lỗi định dạng, `clear` + `ignore`, quay lại Menu mà **không mất lượt đêm, không mất máu/tài nguyên**. | ✅ Đã kiểm chứng |
| **Ca 4 (Số ngoài miền hợp lệ)** | Gõ `0`, `-3`, `9` ở Menu hoặc `5` ở ô chọn xung `[1..3]` | Báo rõ ngoài miền cho phép, giữ nguyên 100% trạng thái và số nhịp đêm. | ✅ Đã kiểm chứng |
| **Ca 5 (Đầu vào chuỗi rỗng `""`)** | Bấm thẳng `Enter` (hoặc gõ `"   "`) lúc đặt tên `Duplio` | Nhận diện tên trống, tự động cấp mã `"Duplio-Zero"` và vào chuyến đi bình thường. | ✅ Đã kiểm chứng |
| **Ca 6 (`EOF` mất đầu vào)** | Nhấn `Ctrl+Z` + `Enter` lúc đặt tên hoặc giữa vòng lặp đêm | Không treo vòng lặp vô hạn! Thoát sạch và in Nhật ký bảo lưu tiến trình đã đi. | ✅ Đã kiểm chứng |
| **Ca 7 (Kết thúc Thắng / Rút về)** | Khai thác 3 xung → Tái tạo → Khai thác 3 xung → Chọn `3` | Thoát vòng lặp, phong hạng `DAI THANG DOT BIEN`, nhập kho trọn vẹn `14/14` mảnh `Theiti`! | ✅ Đã kiểm chứng |
| **Ca 8A (Kết thúc Tử trận)** | Khai thác `3` xung liên tiếp 2 lần không hồi máu | Đợt 2 gục ngay tại Xung `2/3` (`break` sớm), thoát vòng lặp, mạng rễ thu hồi `50%` (`12 / 2 = 6` mảnh). | ✅ Đã kiểm chứng |
| **Ca 8B (Kết thúc Hết đêm)** | Tiêu hết `6` nhịp đêm (`1` xung × 4 lần + hồi máu × 2 lần) mà không bấm `3` | Vòng lặp tự dừng khi `nightTurnsLeft == 0`, kích hoạt `BINH MINH CAN QUET` phạt rơi `3` mảnh (`4 - 3 = 1` mảnh). | ✅ Đã kiểm chứng |

---

# CHẶNG 5 — PHẦN V. XƯỞNG MOD GAMEPLAY: MỘT THAY ĐỔI LUẬT DO CHÍNH TAY ANH THỰC HIỆN

Yêu cầu chốt Thành tựu 2 của lộ trình là: **"Giữ bản chạy được và một thay đổi do anh thực hiện"**.
Anh không cần viết lại cả bài từ con số 0! Hãy lưu bản gốc ở Mục 14 lại, rồi chọn **1 trong 3 Gói Mod Thiết Kế** cực chất dưới đây để tự tay nâng cấp game của mình trên Visual Studio:

### 17. Gói Mod Gợi Ý #1 — "Cộng Hưởng Quá Tải Bào Tử" (*Full-Sack Overcharge Bonus*)
- **Ý tưởng thiết kế:** Hiện tại túi tối đa chứa `15` mảnh `Theiti`. Nếu người chơi dám mạo hiểm gom **đầy khít `15/15` mảnh** rồi vẫn sống sót bấm `[3] Rút về MyceliumNode` thành công, lõi tinh thể trên lưng `Duplio` kết tinh cộng hưởng với hạch rễ thưởng thêm **`+3` mảnh `Theiti` đột biến** (nhập kho tổng cộng `18` mảnh)!
- **Vị trí cần chạm trong code:** Ở **Pha 3**, bên trong nhánh `else if (hasReturnedToNode)`: kiểm tra nếu `carriedTheiti == kMaxCarry` thì cộng thưởng vào `bankedTheiti` và đổi thông điệp `finalOutcome` thành `"HUYEN THOAI BONG TOI (Tui day 15/15 + Thuong cong huong +3 = 18 Theiti!)"`.
- **Ca kiểm thử nghiệm thu:** Thử tìm chuỗi nước đi trong `6` nhịp đêm để nhặt chạm đúng `15/15` mà vẫn còn máu rút về! *(Gợi ý nước đi: Đợt 1 ép 3 xung [`+8`, `15 HP`] → Hồi máu [`6 Theiti`, `33 HP`] → Đợt 2 ép 3 xung [`14 Theiti`, `3 HP`] → Hồi máu [`12 Theiti`, `21 HP`] → Đợt 3 ép 2 xung [`15/15 Theiti`, `5 HP`] → Bấm `[3]` rút lui ở nhịp đêm cuối cùng `nightTurnsLeft == 1`!! Kịch tính tới giọt máu cuối cùng luôn!).*

---

### 18. Gói Mod Gợi Ý #2 — "Sương Mù Phát Quang Đêm Chẵn" (*Bioluminescent Mist Shield*)
- **Ý tưởng thiết kế:** Ở những nhịp đêm mà `nightTurnsLeft` là **số chẵn** (`6, 4, 2`), quần thể nấm `Devouka` từ xa phát tán lớp sương bào tử làm mờ đèn pha `Invader`, giúp sát thương của **Xung thứ 3 giảm từ `14 HP` xuống chỉ còn `9 HP`**!
- **Vị trí cần chạm trong code:**
  1. Thêm tham số thứ hai `bool isMistActive` vào hàm `GetSinglePulseHpCost(int humanPulse, bool isMistActive)`.
  2. Trước khi trừ `--nightTurnsLeft` ở Hành động #1, tính `const bool isMistTurn{(nightTurnsLeft % 2) == 0};` rồi truyền vào hàm tính sát thương xung và in thêm ký hiệu `"[Suong Mu Bao Ve]"` lên dòng HUD!

---

### 19. Gói Mod Gợi Ý #3 — "Pháo Sáng Bào Tử Cảm Tử" (*Last-Stand Spore Flare — Lựa chọn Menu `[4]`*)
- **Ý tưởng thiết kế:** Mở rộng menu từ `3` lựa chọn thành `4` lựa chọn bằng cách thêm **`[4] Phóng Pháo Sáng Bào Tử Rút Khẩn Cấp`**:
  - Chỉ dùng được khi `nightTurnsLeft == 1` (nhịp đêm cuối cùng) và `duplioHp > 10`.
  - `Duplio` tự đốt `10 HP` tạo màn khói mù làm lóa đèn pha `Invader`, giúp rút thẳng về `MyceliumNode` (`hasReturnedToNode = true`) kèm nhặt vội thêm `+2` mảnh `Theiti` rơi vãi trên đường rút!

---

# CHẶNG 6 — PHẦN VI & VII. BÀI TẬP TRUY VẾT HỆ THỐNG, AI CODE REVIEW & CHECKLIST KHÉP LẠI PHẦN 02

### Bài A. Truy Vết Chiến Thuật Tối Ưu Đến Từng Giọt Máu (Trên Bản Chuẩn Mục 14)
Khởi đầu với `duplioHp = 45`, `carriedTheiti = 0`, `nightTurnsLeft = 6`. Hãy nhẩm tay trạng thái `(duplioHp, carriedTheiti, nightTurnsLeft)` sau từng bước của chuỗi nước đi cao thủ sau:
1. Bước 1: Chọn `1` (Khai thác) → nhập `3` xung.
2. Bước 2: Chọn `2` (Tái tạo).
3. Bước 3: Chọn `1` (Khai thác) → nhập `3` xung.
4. Bước 4: Chọn `2` (Tái tạo).
5. Bước 5: Chọn `1` (Khai thác) → nhập `2` xung.
6. Bước 6: Chọn `3` (Rút về `MyceliumNode`).
- **Câu hỏi:** Cuối Bước 6, `Duplio` còn mấy `HP`, mang về mấy mảnh `Theiti`, còn dư mấy nhịp đêm, và tại Xung thứ 2 của Bước 5 hàm `ClampInt` đã can thiệp kẹp trần như thế nào?

---

### Bài B. Truy Vết Ranh Giới Ưu Tiên Kết Cục Tại Pha 3
Giả sử ở thời điểm `duplioHp = 10`, `carriedTheiti = 6`, và **`nightTurnsLeft = 1`** (chỉ còn đúng 1 nhịp đêm cuối cùng):
1. Nếu người chơi chọn `1` (Khai thác) → nhập `2` xung: điều gì xảy ra ở Xung 1, điều gì xảy ra ở Xung 2, vòng lặp `while` thoát vì những điều kiện nào bị `false`, và ở Pha 3 `bankedTheiti` nhận giá trị bao nhiêu?
2. Nếu thay vì chọn `2` xung, người chơi chỉ nhập **`1` xung**: cuối Bước đó `duplioHp` còn mấy, `nightTurnsLeft` còn mấy, vòng lặp `while` có cho phép người chơi bấm `[3] Rút về` nữa không, và `bankedTheiti` ở Pha 3 bằng bao nhiêu?

---

### Bài C. Bắt Lỗi Ghi Khống Nhật Ký Khi Quên Chênh Lệch Kẹp Biên
Giả sử một lập trình viên lười viết `oldHp` mà viết thẳng dòng ghi Nhật ký ở nhánh Tái tạo (`menuChoice == 2`) như sau:
```cpp
duplioHp = ClampInt(duplioHp + kHealHpAmount, 0, kMaxHp); // kHealHpAmount = 18, kMaxHp = 45
runChronicle += "Hoi phuc +" + std::to_string(kHealHpAmount) + " HP\n";
```
Hãy chỉ ra con số sai lệch trong `runChronicle` khi người chơi kích hoạt Tái tạo lúc `duplioHp` đang là `37/45`!

---

### Bài D. AI Code Review Cấp Hệ Thống — Bắt 3 Lỗ Hổng Phá Vỡ Bất Biến Lượt Chơi
Giả sử anh giao AI viết vòng lặp chính cho chuyến đi, và AI đặt dòng trừ nhịp đêm `--nightTurnsLeft;` ở ngay sau khi đọc `menuChoice` như sau:
```cpp
int menuChoice{};
if (!(std::cin >> menuChoice)) {
    if (std::cin.eof()) { break; }
    std::cin.clear();
    DiscardRemainingLine();
    continue;
}
DiscardRemainingLine();

--nightTurnsLeft; // <-- AI ĐẶT Ở ĐÂY CHO "GỌN"!

if (menuChoice == 1) {
    // Hỏi số xung 1..3, nếu nhập sai thì continue;
} else if (menuChoice == 2) {
    if (carriedTheiti < 2) { continue; }
    // Hồi máu...
} else if (menuChoice == 3) {
    hasReturnedToNode = true;
} else {
    std::cout << "Lenh ngoai mien!\n";
}
```
Hãy liệt kê **3 kịch bản thực tế** mà cách viết "cho gọn" trên của AI làm người chơi bị **mất oan nhịp đêm `nightTurnsLeft`** (thậm chí làm người chơi bị xử thua "Bình minh càn quét" dù đã bấm rút lui?! Kiểm tra kỹ xem bấm `3` khi `nightTurnsLeft == 1` có bị ảnh hưởng ở Pha 3 không!).

---

### Bài E. Thiết Kế Bộ Kịch Bản Kiểm Thử Tự Động 1 Dòng (`Stdin Script`)
Để kiểm thử nhanh trên Terminal / Command Prompt mà không phải gõ tay lặp lại 10 lần, ta có thể chuẩn bị một chuỗi các dòng nhập sẵn cho `std::cin`.
Hãy viết ra giấy chuỗi các dòng nhập để ép chương trình `Night Foraging Run v0.2` đi qua **cùng lúc 5 ca nghiệm thu trong 1 lần chạy duy nhất**:
*(1) Tên rỗng → (2) Gõ chữ sai ở Menu → (3) Gõ số `9` ngoài Menu → (4) Chọn khai thác nhưng gõ số xung `-2` ngoài miền → (5) Khai thác hợp lệ 2 xung rồi Rút về an toàn*.

---

### Bài F. Nhìn Lại Chặng Đường 001–016 & Mở Cánh Cửa Sang Phần 03 (Bài 017 — `std::vector`)
Trong `Night Foraging Run v0.2` hôm nay, toàn bộ túi đồ của `Duplio` mới chỉ lưu được **một con số tổng `int carriedTheiti`**, và lịch sử hành trình chỉ ghép dồn vào **một chuỗi văn bản `std::string runChronicle`**.
Hãy thử suy nghĩ: Nếu sang tuần tới, anh muốn `Duplio` nhặt được **danh sách 8 mảnh vật phẩm rời nhau** (mỗi mảnh có độ tinh khiết riêng: `4, 2, 5, 3...`), muốn xem lại riêng mảnh thứ `3`, muốn vứt bỏ mảnh kém chất lượng nhất khi túi đầy, hoặc muốn quản lý **danh sách tọa độ của 12 `MyceliumNode` trên bản đồ** — tại sao các biến đơn `int shard1, shard2, shard3...` không thể đáp ứng được nữa? *(Câu trả lời chính là cánh cửa bước vào **Phần 03 — Bài 017: Danh sách bằng `std::vector`**!).*

---

<details>
<summary>🔑 Mở Gợi ý & Đáp án đối chiếu toàn bộ Bài A → Bài F (Chỉ mở sau khi anh đã tự suy luận!)</summary>

#### Đáp án Bài A (Chuỗi nước đi huyền thoại 15/15 mảnh!)
1. **Bước 1 (`1` → `3` xung):** `HP = 15`, `Theiti = 8`, `nightTurnsLeft = 5`.
2. **Bước 2 (`2` Tái tạo):** `HP = 33`, `Theiti = 6`, `nightTurnsLeft = 4`.
3. **Bước 3 (`1` → `3` xung):** `HP = 3`, `Theiti = 14`, `nightTurnsLeft = 3`.
4. **Bước 4 (`2` Tái tạo):** `HP = 21`, `Theiti = 12`, `nightTurnsLeft = 2`.
5. **Bước 5 (`1` → `2` xung):**
   - Xung 1/2: `Theiti` tăng `12 -> 14` (`+2`), `HP` giảm `21 -> 13`.
   - Xung 2/2: `14 + 2 = 16` bị `ClampInt(..., 0, 15)` **kẹp trần ở `15`** (`actualGain` chỉ ghi nhận `+1`!), `HP` giảm `13 -> 5`, `nightTurnsLeft = 1`.
6. **Bước 6 (`3` Rút về):** Không tốn nhịp đêm (hoặc rút ngay trước khi trời sáng), thoát vòng lặp với **`HP = 5`, `carriedTheiti = 15/15`, `nightTurnsLeft = 1`** → `DAI THANG DOT BIEN` nhập kho trọn `15` mảnh!

#### Đáp án Bài B
1. **Chọn `2` xung khi `HP = 10, Theiti = 6, nightTurnsLeft = 1`:**
   - Trước vòng `for`, `nightTurnsLeft` giảm về `0`.
   - Xung 1/2: `Theiti = 8`, `HP = 10 - 8 = 2`.
   - Xung 2/2: `Theiti = 10`, `HP = 2 - 8` kẹp đáy về **`0`** → in báo động bắn gục & `break`.
   - Ra đỉnh `while`: cả `duplioHp > 0` lẫn `nightTurnsLeft > 0` đều `false` → thoát vòng lặp.
   - Tại Pha 3: nhờ `else if (duplioHp <= 0)` đứng **trước** `else` (hết đêm), kết cục được phân loại chuẩn xác là **`DUPLIO TU TRAN`**, `bankedTheiti = 10 / 2 =` **`5` mảnh**!
2. **Chỉ chọn `1` xung:**
   - Cuối bước đó: `Theiti = 8`, `duplioHp = 2` (còn sống!), nhưng **`nightTurnsLeft` đã giảm từ `1` về `0`**!
   - Lên đỉnh `while`: điều kiện `nightTurnsLeft > 0` thành **`false`** → vòng lặp kết thúc ngay lập tức, **không còn cơ hội bấm `[3]` rút về nữa**!
   - Tại Pha 3: rơi vào nhánh `else` (`BINH MINH CAN QUET`), bị phạt rơi mất `3` mảnh → `bankedTheiti = 8 - 3 =` **`5` mảnh**! (Bài học chiến thuật: khi `nightTurnsLeft == 1` nghĩa là hành động cuối cùng trước bình minh — phải bấm `[3]` rút về chứ tham khai thác thêm là kẹt ngoài trời sáng!).

#### Đáp án Bài C
Khi `duplioHp = 37`, cộng `18` là `55` bị kẹp trần ở `45`, tức lượng máu thực tế được hồi chỉ là `45 - 37 =` **`+8 HP`**. Nếu ghi thẳng `std::to_string(kHealHpAmount)`, Nhật ký sẽ báo khống là `"Hoi phuc +18 HP"` mâu thuẫn hoàn toàn với con số `45 HP` ngay bên cạnh!

#### Đáp án Bài D (AI Code Review)
Ba kịch bản mất oan nhịp đêm do đặt `--nightTurnsLeft` quá sớm:
1. Người chơi bấm số ngoài menu (như bấm nhầm số `4` hoặc `9`) → bị trừ mất `1` nhịp đêm dù chỉ nhận thông báo lỗi!
2. Người chơi bấm `2` (Tái tạo) khi chưa đủ `2` mảnh `Theiti` (hoặc máu đang đầy) → bị `continue` từ chối hồi máu nhưng đã bị trừ mất `1` nhịp đêm!
3. Người chơi bấm `1` (Khai thác) nhưng ở câu hỏi phụ chọn số xung lại lỡ tay gõ chữ `"abc"` hoặc số `5` → hủy khai thác nhưng vẫn mất oan `1` nhịp đêm!
*(Còn với lựa chọn `3` khi `nightTurnsLeft == 1`: `hasReturnedToNode` vẫn bật `true`, và nhờ ở Pha 3 nhánh `else if (hasReturnedToNode)` nằm trước nhánh hết đêm nên may mắn chưa bị xử thua oan, nhưng nếu sau này hiển thị `"Số nhịp đêm còn dư khi về đích"` thì sẽ bị hụt sai 1 nhịp!).*

#### Đáp án Bài E (Chuỗi dòng Stdin kiểm thử liên hoàn 5 ca)
```text
                  <-- Dòng 1 trống (Enter): kích hoạt Ca 5 (tên rỗng -> Duplio-Zero)
hide              <-- Dòng 2: kích hoạt Ca 3 (sai định dạng chữ ở Menu)
9                 <-- Dòng 3: kích hoạt Ca 4A (ngoài miền Menu)
1                 <-- Dòng 4: vào nhánh Khai thác
-2                <-- Dòng 5: kích hoạt Ca 4B (ngoài miền số xung -> hủy thao tác)
1                 <-- Dòng 6: vào nhánh Khai thác lần nữa
2                 <-- Dòng 7: kích hoạt Ca 1 (chạy 2 xung hợp lệ: +4 Theiti, -16 HP)
3                 <-- Dòng 8: kích hoạt Ca 7 (Rút về MyceliumNode bảo toàn 4 Theiti!)
```

#### Đáp án Bài F
Với các biến rời `shard1, shard2...`, số lượng phần tử bị đóng cứng ngay lúc viết code — không thể co giãn động khi người chơi nhặt thêm mảnh thứ 9, thứ 50 lúc game đang chạy, và cũng không thể dùng vòng lặp `for (int i{0}; i < count; ++i)` để duyệt qua từng biến theo chỉ số `i`! Đó chính là lý do **Bài 017 (`std::vector`)** ra đời để mở khóa sức mạnh quản lý tập hợp dữ liệu động trong C++!
</details>

---

## PHẦN VII. TỔNG KẾT CỘT MỐC THÀNH TỰU 2 & CHECKLIST KHÉP LẠI PHẦN 02

### Năm bài học kiến trúc đọng lại sau Thành tựu 2
1. **Một vòng lặp game bền vững luôn chia 3 pha rõ ràng:** *Khởi hành kiểm duyệt đầu vào* → *Vòng lặp duy trì trạng thái có điều kiện tiếp tục chặt chẽ* → *Điểm hội tụ phân loại kết cục theo thứ tự ưu tiên loại trừ*.
2. **Bất biến công bằng giao dịch:** Luôn kiểm tra xong toàn bộ định dạng luồng, miền hợp lệ và tiền điều kiện tài nguyên **trước** khi trừ lượt chơi hay cập nhật trạng thái.
3. **Ghi nhận lượng thay đổi thực tế sau khi kẹp biên (`newVal - oldVal`)** thay vì ghi hằng số lý thuyết, và chú ý các trường hợp biên chia nguyên trên HUD (như quy tắc vạch máu cuối cùng `current > 0 && filled == 0`).
4. **Kết hợp tự nhiên `std::getline`, `std::cin >>`, `while` và `for`:** chỉ cần giữ kỷ luật dọn dòng `ignore(..., '\n')` sau mỗi lần trích xuất số thành công và thoát `break` khi chạm `EOF`, mọi tổ hợp nhập liệu đều vận hành trơn tru không bao giờ kẹt.
5. **Làm chủ AI bằng ranh giới phạm vi và Ma trận Nghiệm thu:** AI có thể giúp viết nhanh khung code, nhưng chính Bảng Bất Biến và 8 Ca Nghiệm Thu trong tay anh mới là thứ quyết định sản phẩm thực sự chạy đúng!

### 🏆 Checklist Chốt Thành Tựu 2 (Hoàn Tất Trọn Vẹn Phần 01 & Phần 02: Bài 001–016!)
- [ ] Build và chơi thử trọn vẹn `Night Foraging Run v0.2` trên Visual Studio (`C++20`).
- [ ] Kiểm chứng đạt đủ **8 Ca Nghiệm Thu** ở Mục 16 (2 hành động thường, sai chữ, ngoài miền, tên rỗng, `EOF`, rút lui thắng, và tử trận / hết đêm).
- [ ] Giải thích được đường đi dữ liệu qua 3 Pha và lý do thứ tự ưu tiên 4 kết cục ở Pha 3.
- [ ] Tự tay thực hiện thành công **ít nhất 1 thay đổi luật (Mod)** lên mã nguồn, kiểm thử chạy đúng và lưu lại bản commit trên máy của anh!
