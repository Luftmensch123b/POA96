# PATH OF AWAKENING — BÀI 024: THÀNH TỰU 3 — KHO VẬT PHẨM CÓ QUY TẮC
**Cột mốc Ghép Sản Phẩm Khép Lại Phần 03 · Project Đa File C++20 (`7` File `.h`/`.cpp`) · Kho 3 Loại Vật Phẩm Ghép Chuyến Trinh Sát FSM · Bộ Tự Kiểm Thử 12 Ca Nghiệm Thu Chống Nhân Đôi Đồ**

- **Vị trí trong lộ trình POA96:** Cột mốc khép lại **Phần 03 — Danh sách và mô hình dữ liệu** (*Ghép sản phẩm / Milestone 3*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Tổ hợp kiến thức hội tụ (Bài 016 – 023):**
  - **Bài 016 (Thành tựu 2):** Vòng lặp một chuyến trinh sát đêm có kết thúc, thanh HUD chia nguyên, đọc lệnh an toàn chống rác & `EOF`.
  - **Bài 017 & 018:** Danh sách động `std::vector<SporeItem>`, tìm ID bằng duyệt chỉ số và đọc `0`-copy qua `for (const auto& ...)`.
  - **Bài 019:** Tổ chức dữ liệu bằng `struct` (`SporeItem`, `DuplioCargoPod`, `MyceliumNodeVault`, `DuplioRunSession`), tách bạch trường của 1 vật phẩm với trường toàn kho.
  - **Bài 020:** Kiểm soát pha chuyến đi (`Preparing` → `Exploring` → `Finished`) và mã kết quả kho (`PodOpStatus`) bằng `enum class` + `switch`.
  - **Bài 021:** Giao dịch nguyên tử trực tiếp trên dữ liệu gốc qua `T&` và truy vấn an toàn không sao chép qua `const T&`.
  - **Bài 022:** Chia chương trình thành nhiều cặp file `.h` / `.cpp` độc lập có `#pragma once`, phụ thuộc 1 chiều sạch sẽ.
  - **Bài 023:** Chốt bất biến nội bộ bằng `assert` (`[[maybe_unused]]` sạch cả Debug lẫn Release) và Bảng Ca Thử Tự Động.
- **Tiêu chí đạt Thành tựu 3 (Đúng chuẩn Đề cương POA96):**
  1. Xây dựng hoàn chỉnh **Project nhiều file (`.h` / `.cpp`)** sử dụng `struct` và hàm tự do (**chưa cần `class`**), ghép hệ thống **Kho 3 loại vật phẩm có giới hạn sức chứa** vào vòng lặp chuyến đi của `Duplio`.
  2. Vượt qua tự động **10+ Ca Nghiệm Thu Bắt Buộc** (bản chuẩn của bài tích hợp sẵn **12 Ca**): gồm kho rỗng, đủ chỗ, sát biên sức chứa, thiếu chỗ (`OverCapacity`), thiếu số lượng (`InsufficientStock`), rút về `0`, ID lạ (`IdNotFound`), trùng ID (`DuplicateId`), đầu vào âm/sai giữ nguyên dữ liệu hợp lệ, và **khóa cứng chống nhân đôi đồ**.
  3. Lưu giữ trọn bộ mã nguồn nhiều file đi kèm **Bảng Ca Thử Nghiệm Thu**.

> [!TIP]
> **Cách tận hưởng Bài Thành Tựu 3 hiệu quả nhất:**
> Chúc mừng anh đã đi tới đỉnh núi lớn thứ ba của lộ trình 96 bài! Đây là bài **Ghép sản phẩm**, không nhồi thêm từ khóa C++ mới nào cả. Anh hãy đọc Chặng 1–2 để ngắm bản vẽ kiến trúc 7 file, sau đó mở Visual Studio 2022 dựng Project từ Chặng 4 bấm chạy chơi thử ngay **Night Foraging Run v0.3** (xem 12 ca tự kiểm thử chạy xanh `100%` ngay lúc mở game!), rồi thong thả vọc Xưởng Mod ở Chặng 5!

---

## Bản đồ 6 Chặng Tự Học & Ghép Sản Phẩm — Bài 024

| Chặng | Phần | Trọng tâm thiết kế & tích hợp hệ thống | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :--- | :--- |
| **Chặng 1** | **Phần I** | Tiến hóa từ `v0.2` lên `v0.3`, Luật kinh tế 3 vật phẩm bất đối xứng, Kiến trúc 4 mô-đun & 3 tầng chống nhân đôi đồ | `01 – 05` | ~20 phút |
| **Chặng 2** | **Phần II** | Cơ khí ghép `DuplioCargoPod` vào `DuplioRunSession`, quy tắc không mất lượt khi kho từ chối & Tự kiểm thử lúc khởi động | `06 – 09` | ~20 phút |
| **Chặng 3** | **Phần III** | Lộ trình 3 Buổi × 60 phút ráp sản phẩm cùng AI, Mẫu Prompt khóa kiến trúc 7 file & 3 bẫy tích hợp đa file | `10 – 12` | ~15 phút |
| **Chặng 4** | **Phần IV** | **Full Source Code C++20 (7 File Hoàn Chỉnh):** `Night Foraging Run v0.3` + Bảng Hồ Sơ 12 Ca Nghiệm Thu Chính Thức | `13 – 15` | ~30 phút |
| **Chặng 5** | **Phần V** | Xưởng Mod Gameplay: 3 gói nâng cấp (Tiến hóa sức chứa Rogue-lite giữa các cá thể `Duplio`, Bào tử mù sáng, Vật phẩm thứ 4) | `16 – 18` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | 6 bài tập truy vết xuyên file, bắt bug nhân đôi đồ, thiết kế ca biên mới (có đáp án ẩn) & Checklist khép lại Phần 03 | `Bài A – F` | ~25 phút |

---

# CHẶNG 1 — PHẦN I. TƯ DUY KIẾN TRÚC THÀNH TỰU 3: GHÉP ĐỘNG CƠ KHO ĐA FILE VÀO VÒNG LẶP CHUYẾN ĐI

### 01. Bước Tiến Hóa Từ *Night Foraging Run v0.2* (Bài 016) Lên *v0.3* (Bài 024)

Nếu đặt hai cột mốc cạnh nhau, anh sẽ thấy rõ nội lực C++ của mình đã tiến xa đến mức nào chỉ sau 8 bài học của Phần 03:

| Khía cạnh kỹ thuật | Thành tựu 2 — *v0.2* (Bài 016) | Thành tựu 3 — *v0.3* (Bài 024) |
| :--- | :--- | :--- |
| **Tổ chức mã nguồn** | `1` file `main.cpp` đơn lẻ chứa mọi thứ. | **Project `7` file (`.h` / `.cpp`)** chia 4 mô-đun độc lập, biên dịch gia tăng sạch gọn. |
| **Biểu diễn hành lý** | Chỉ là `1` biến đếm `int collectedShards` phẳng lì, không có trọng lượng từng món. | **`struct DuplioCargoPod`** quản lý `std::vector<SporeItem>` với 3 chủng loại vật phẩm có khối lượng riêng & giới hạn `120g`. |
| **Kiểm soát luồng chuyến đi** | Vài biến `bool` / `int` rời rạc trong vòng `while`. | **Máy trạng thái `enum class ExpeditionState`** (`Preparing` → `Exploring` → `Finished`) khóa chặt lệnh theo từng pha. |
| **Truyền dữ liệu qua hàm** | Toàn bộ sao chép theo giá trị (*pass-by-value*). | Chuẩn hóa **`const T&`** (`0`-copy khi đọc) và **`T&`** (giao dịch nguyên tử trực tiếp). |
| **Bảo chứng chất lượng** | Gõ phím chơi thử bằng tay để dò lỗi. | Chốt **`assert` bất biến 2 tầng** + **Bộ `12` Ca Nghiệm Thu Tự Động** chạy kiểm tra ngay giây đầu tiên khởi động game! |

---

### 02. Chốt Đơn Vị Sức Chứa & Tam Giác Kinh Tế 3 Loại Vật Phẩm Bất Đối Xứng

Trước khi viết bất kỳ dòng code tích hợp nào, người thiết kế game phải chốt **Đơn vị sức chứa** và **Vai trò chiến thuật** của từng vật phẩm để cái kho không chỉ là "chỗ cất số liệu" mà thực sự tạo ra những quyết định cân não dưới ánh đèn pha của `Invader`:

- **Đơn vị sức chứa khoang `Duplio`:** Tính bằng **gam sinh học (`maxWeightGrams = 120g`)**.
- **Ngưỡng Phạt Quá Nặng (*Encumbrance Threshold — `>= 90g`*):** Khi `Duplio` tham lam nhồi túi từ `90g` trở lên (`>= 75%` sức chứa), thân bào tử nặng nề trườn chậm hẳn lại ngoài bóng tối, phải chịu thêm **`-4 HP` hao tổn sinh lực mỗi nhịp đêm**!
- **Ba loại vật phẩm chuẩn trong danh mục khoang:**

| Mã `ID` chuẩn | Tên hiển thị trên HUD | Khối lượng thực `1` đơn vị (`unit + wrap`) | Vai trò & Đánh đổi chiến thuật trong chuyến đi |
| :--- | :--- | :---: | :--- |
| **`theiti_shard`** | `Manh Tinh The Theiti` | **`15g`** (`12g + 3g`) | **Mục tiêu cốt lõi:** Nguồn xúc tác đột biến quý giá nhất cần nộp về `MyceliumNodeVault` (`+1 Theiti / mảnh`). |
| **`mycelium_gel`** | `Dich Nhay Hoi Phuc Re` | **`10g`** (`8g + 2g`) | **Vật phẩm sinh tồn tiêu hao:** Có thể nạp thêm/cất bớt lúc ở `Preparing`, và dùng ở `Exploring` (`-1 gói` → hồi `+18 HP`, xóa báo động đèn pha `Heat=0`, nhẹ túi đi `10g`!). Đem nhiều Gel thì sống dai nhưng tốn mất chỗ nhặt chiến lợi phẩm! |
| **`invader_cell`** | `Pin Quang Hoc Invader` | **`25g`** (`22g + 3g`) | **Mồi nhử tham lam:** Rất nặng (`25g` — chỉ nhặt 3 quả đã ngốn `75g`!), nhưng nếu cõng trót lọt về Hạch Rễ sẽ đổi được tới **`+45` Điểm Sinh Khối / quả**. Khi bị đèn pha dồn ép, người chơi có thể phải bấm lệnh **Vứt bỏ (`Jettison`)** bớt `invader_cell` để thoát ngưỡng phạt `90g` giữ mạng! |

---

### 03. Kiến Trúc Phụ Thuộc 4 Mô-đun (`7` File) Một Chiều Sạch Tuyệt Đối

Toàn bộ dự án được chia làm **4 tầng trách nhiệm một chiều từ đáy lên đỉnh** (không bao giờ có chuyện file tầng dưới `#include` ngược lên file tầng trên!):

```mermaid
flowchart TD
    subgraph Layer1["Tầng 1: Động cơ Kho Vật Phẩm Độc Lập"]
        CP["cargo_pod.h / cargo_pod.cpp (SporeItem, PodOpStatus, DuplioCargoPod, Thêm/Rút/Tìm ID, AssertPodInvariants)"]
    end

    subgraph Layer2["Tầng 2: Máy Trạng Thái Chuyến Trinh Sát Ghép Kho"]
        ER["expedition_run.h / expedition_run.cpp (ExpeditionState, MyceliumNodeVault, DuplioRunSession, Luật 3 Pha)"]
    end

    subgraph Layer3["Tầng 3: Trạm Kiểm Định Nghiệm Thu Tự Động"]
        CT["cargo_tests.h / cargo_tests.cpp (RunMilestone3AcceptanceSuite - 12 Ca Thường & Ca Biên)"]
    end

    subgraph Layer4["Tầng 4: Giao Diện Console & Điều Phối Tương Tác"]
        MN["main.cpp (Chạy Self-Check 12 Ca -> Vòng lặp Menu Theo Pha & Ấp Duplio Kế Tiếp)"]
    end

    CP --> ER
    CP --> CT
    ER --> CT
    CP --> MN
    ER --> MN
    CT --> MN
```

---

### 04. Ba Chốt Chặn Chống Nhân Đôi Đồ (*Anti-Duplication Architecture*)

Một trong những yêu cầu nghiệm thu sắc bén nhất của Thành tựu 3 là: **"Giữ dữ liệu hợp lệ; KHÔNG NHÂN ĐÔI ĐỒ"**. Trong thực tế làm game có hệ thống kho và bàn giao thưởng, lỗi nhân đôi đồ (*Item Duplication Exploit*) thường lẻn vào qua 3 khe hở mà chúng ta đã bịt kín 100%:

1. **Khe hở 1 — Lợi dụng số âm ở lệnh Rút/Vứt đồ:**
   - Nếu người chơi nhập số lượng vứt bỏ là `-5` mà hàm rút thực hiện `quantity -= (-5)` thì biến thành cộng lậu `+5` món đồ! → **Chốt chặn:** Mọi hàm `AddItemQuantity` và `RemoveItemQuantity` đều chặn cứng `if (qty <= 0) return PodOpStatus::InvalidInput;` ngay dòng đầu tiên!
2. **Khe hở 2 — Tạo hai ngăn trùng cùng một `ID` trong danh sách `slots`:**
   - Nếu có hai ngăn cùng mang `id == "theiti_shard"`, việc tra cứu và rút đồ sẽ lệch lạc hoặc cộng thưởng hai lần. → **Chốt chặn:** `RegisterNewItemSlot` từ chối `DuplicateId`, và `AssertPodInvariants` quét đôi kiểm tra không tồn tại 2 ngăn trùng ID sau mọi giao dịch!
3. **Khe hở 3 — Gọi lặp hàm Bàn giao Rút lui (`TryExtractToMyceliumNode`) nhiều lần:**
   - Nếu khi rút về Hạch Rễ, hàm chỉ cộng số `Theiti` vào `vault` mà **quên rút số lượng trong `run.cargo` về `0`**, hoặc **không khóa cờ `rewardCommitted = true`** khi chuyển sang `ExpeditionState::Finished`, việc gọi lại lệnh rút lui sẽ cộng nhân đôi toàn bộ kho đồ vào Hạch Rễ! → **Chốt chặn kép:** `TryExtractToMyceliumNode` kiểm tra đồng thời `(run.state == ExpeditionState::Exploring && !run.rewardCommitted)`, thực hiện `RemoveItemQuantity` rút sạch từng ngăn về `0g`, bật `run.rewardCommitted = true` rồi khóa sang `Finished`! (Được kiểm chứng trực tiếp bởi **Ca nghiệm thu `CA-12`**!).

---

### 05. Kỷ Luật Phạm Vi: Vì Sao Thành Tựu 3 Chưa Dùng `class`?

Đề cương Bài 024 ghi rất rõ: *"Dùng `struct` và hàm, chưa cần `class`."*
Việc hoàn thành trọn vẹn một hệ thống Kho đa file + Máy trạng thái + 12 ca kiểm thử chỉ bằng **`struct` thuần dữ liệu + `enum class` + hàm tự do (`T&` / `const T&`)** giúp anh thấy tận mắt luồng dữ liệu đi vào hàm nào, biến đổi ra sao, không có bất kỳ "phép thuật ngầm" nào che khuất. Khi đã làm chủ hoàn toàn kiến trúc rõ ràng này ở Bài 024, ngay bài sau (**Bài 025 — Mở đầu Phần 04: `Class và dữ liệu cần được bảo vệ`**), anh sẽ hiểu sâu sắc *tại sao* và *khi nào* cần gom dữ liệu cùng các hàm bảo vệ vào chung một `class` có khóa `private`!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> Cá thể `Duplio` khởi hành với `2` gói `mycelium_gel` (`2 x 10g = 20g`). Ngoài bóng tối nó nhặt được `2` quả `invader_cell` (`2 x 25g = 50g`) và `2` mảnh `theiti_shard` (`2 x 15g = 30g`).
> 1. Tổng tải trọng túi lúc này là bao nhiêu trên `120g`, và `Duplio` có bị dính hiệu ứng **Phạt Quá Nặng (`>= 90g`)** không?
> 2. Nếu nhịp kế tiếp `Duplio` bấm dùng `1` gói `mycelium_gel` để hồi máu, tải trọng mới còn bao nhiêu và đã thoát ngưỡng phạt `90g` chưa?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> 1. Tổng tải trọng = `20 + 50 + 30 =` **`100 / 120 g`** → Vì `100g >= 90g`, `Duplio` **BỊ dính phạt nặng nề `-4 HP/nhịp`**!
> 2. Khi tiêu thụ `1` gói `mycelium_gel` (`-10g`), tải trọng giảm xuống còn **`90 / 120 g`** — vừa chạm đúng mốc `>= 90g` nên vẫn còn nặng! Muốn nhẹ hẳn xuống dưới `90g` (ví dụ `75g` hoặc `65g`), người chơi phải hoặc dùng nốt gói Gel thứ 2 hoặc vứt bớt 1 món đồ — tạo nên bài toán tính toán tải trọng cực kỳ thú vị!
> </details>

---

# CHẶNG 2 — PHẦN II. GIẢI PHẪU CƠ KHÍ TÍCH HỢP GIỮA KHO ĐỒ & MÁY TRẠNG THÁI CHUYẾN ĐI

### 06. Ghép Thực Thể Lồng Nhau & Lưới Bất Biến Hai Tầng (`AssertRunInvariants`)

Trong `expedition_run.h`, cấu trúc phiên chơi `DuplioRunSession` chứa trực tiếp một đối tượng `DuplioCargoPod cargo{}` làm thành viên bên trong nó:

```cpp
struct DuplioRunSession {
    std::string duplioName{"DUP-24"};
    ExpeditionState state{ExpeditionState::Preparing};
    EndReason endReason{EndReason::None};
    int hp{45};
    int maxHp{50};
    int turn{0};
    int maxNightTurns{8};
    int searchlightHeat{0};
    bool rewardCommitted{false};
    DuplioCargoPod cargo{}; // <--- ĐỘNG CƠ KHO NẰM GỌN TRONG PHIÊN CHUYẾN ĐI!
};
```
Và hãy nhìn cách `AssertRunInvariants(run)` tái sử dụng `AssertPodInvariants(run.cargo)` ở dòng đầu tiên:
- Tầng 1 kiểm tra mọi bất biến bên trong khoang đồ (không âm số lượng, không trùng ID, tổng cân nặng `<= 120g`).
- Tầng 2 kiểm tra sự ăn khớp giữa trạng thái chuyến đi với máu và chốt thưởng (`state != Finished` thì `rewardCommitted == false` và `hp > 0`).
Mỗi hàm giao dịch gameplay đều kẹp `AssertRunInvariants(run)` ở đầu và cuối hàm — bất kỳ sai sót tích hợp nào giữa Chuyến đi và Kho đồ đều bị bắt sống tức khắc ở chế độ Debug!

---

### 07. Quy Tắc Công Bằng Trong `TryScavengeById`: "Kho Từ Chối Thì Không Mất Lượt Đêm, Tử Trận Giữa Đường Thì Không Bỏ Túi Đồ Mới!"

Khi ghép hệ thống Kho vào hành động Nhặt đồ (`TryScavengeById`) của chuyến đi, có **2 tình huống biên** quyết định chất lượng tinh tế của gameplay:

1. **Tình huống 1 — Gõ nhầm ID lạ, nhập số âm, hoặc nhặt lố sức chứa `120g`:**
   - Nếu anh tăng `run.turn += 1` và trừ máu môi trường *trước* khi gọi `AddItemQuantity(run.cargo, ...)`, người chơi gõ nhầm `"theiti_shrad"` hoặc nhẩm nhầm cân nặng bị kho từ chối `OverCapacity` sẽ **vừa không nhặt được gì vừa bị trừ máu oan và mất 1 nhịp đêm**!
   - *Thiết kế chuẩn:* Gọi `AddItemQuantity` trước tiên. Nếu kết quả khác `PodOpStatus::Success`, hàm trả về `false` ngay lập tức — **không tăng `turn`, không tăng `Heat`, không trừ `HP`, kho giữ nguyên 100%**!

2. **Tình huống 2 — Nhặt vừa túi, nhưng sát thương đèn pha trong nhịp đó hạ gục `Duplio` (`hp == 0`):**
   - Khi `AddItemQuantity` thành công, `Duplio` bước vào vùng nguy hiểm tính sát thương nhịp đêm (`AdvanceNightTurnAndApplyHazard`). Nếu cú bắn của `Invader` kéo `run.hp` về `0` (`KilledInDarkness`), hàm lập tức gọi `RemoveItemQuantity(run.cargo, targetId, scavengeQty)` để **thu hồi lại mẫu vật vừa chạm tay chưa kịp cất gọn**, giữ đúng kỷ luật công bằng từ Bài 020!

---

### 08. Vòng Lặp Rogue-lite Bất Tử Của Quần Thể: Bàn Giao Về `MyceliumNodeVault` & Ấp Cá Thể `Duplio` Mới!

Đúng với tinh thần cốt truyện *Prototype of Devourer* (*"Người chơi điều khiển các `Duplio` không cố định — kết thúc cá thể này có thể ấp và chuyển sang cá thể kế tiếp, mạng lưới Hạch Rễ giữ lại tiến trình tích lũy"*):
- Trong `main.cpp`, biến **`MyceliumNodeVault homeVault`** sống xuyên suốt bên ngoài từng lượt đi đơn lẻ, trong khi biến **`DuplioRunSession session`** đại diện cho cá thể `Duplio` hiện tại.
- Khi `DUP-24A` rút lui thành công (`ExtractedToNode`), toàn bộ `theiti_shard` và sinh khối quy đổi từ `mycelium_gel` / `invader_cell` chảy vào `homeVault`.
- Ngay tại màn hình `FINISHED`, người chơi có thể chọn phím **`[1] Ấp cá thể Duplio mới cho lượt đi tiếp theo`**: `session` được tái tạo mới tinh (`DUP-25B` ở pha `Preparing`, túi mới sạch sẽ), trong khi `homeVault` vẫn bảo toàn nguyên vẹn toàn bộ kho báu các thế hệ `Duplio` trước đã đổi mạng mang về!

---

### 09. Kỹ Thuật Nhúng `RunMilestone3AcceptanceSuite` Vào Cùng Một Project Visual Studio

Trong một Project Visual Studio tiêu chuẩn chỉ được có **1 hàm `int main()`**. Thay vì bắt anh phải tạo 2 Project riêng rẽ mới giữ được cả game lẫn bảng ca thử, mô-đun `cargo_tests.h` / `cargo_tests.cpp` cung cấp hàm `bool RunMilestone3AcceptanceSuite(bool printEachCase)`:
- **Ngay dòng đầu tiên khi `main()` vừa chạy:** Game gọi `RunMilestone3AcceptanceSuite(false)` chạy ngầm trọn bộ **12 ca kiểm thử** trong chưa tới `1` mili-giây! Nếu cả 12 ca đều đúng, màn hình in dòng chứng nhận `[SELF-CHECK] 12/12 ca nghiem thu kho & chong nhan doi do: PASSED 100%!` rồi mở game; nếu sau này anh sửa code làm hỏng dù chỉ 1 luật nhỏ, chốt tự kiểm này lập tức bật bảng báo động chỉ thẳng đúng ca bị vỡ!
- **Bất kỳ lúc nào đang chơi**, anh bấm phím **`[9]`** là game in ra đầy đủ bảng báo cáo chi tiết từng dòng `[PASS] CA-01 ... CA-12` ngay trên màn hình Console! **Source code và Bảng ca thử sống chung một nhà trọn đời!**

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Vì sao trong `TryExtractToMyceliumNode(run, vault, outLog)`, ngoài việc cộng chiến lợi phẩm vào `vault` và chuyển `run.state = ExpeditionState::Finished`, chúng ta còn cẩn thận gọi `RemoveItemQuantity` đưa số lượng các ngăn trong `run.cargo` về `0` và bật `run.rewardCommitted = true`?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> Để thực hiện **bảo toàn vật chất thực sự** (hàng đã bàn giao từ túi `Duplio` sang kho `MyceliumNode` thì trong túi `Duplio` phải trống `0g`, không được tồn tại cùng lúc ở cả hai nơi!) và dựng **hàng rào kép chống nhân đôi thưởng**: dù bất kỳ ai gọi lại `TryExtractToMyceliumNode` lần thứ 2 thì cả điều kiện `run.state != Exploring`, cờ `run.rewardCommitted == true`, lẫn số lượng `0` trong túi đều chặn đứng 100% khả năng cộng thưởng lặp!
> </details>

---

# CHẶNG 3 — PHẦN III. LỘ TRÌNH 3 BUỔI × 60 PHÚT RÁP SẢN PHẨM CÙNG AI & 3 BẪY TÍCH HỢP

### 10. Kế Hoạch Thực Hành 3 Buổi × 60 Phút Đúng Chuẩn Đề Cương POA96

Khi anh tự tay dựng lại hoặc nâng cấp Thành tựu 3 trên máy tính cá nhân cùng AI, hãy chia thành **3 buổi 60 phút tách biệt** thay vì ôm đồm làm một lèo:
- **Buổi 1 (60 phút) — Khóa cứng Động cơ Kho & 9 Ca Thử Kho Độc Lập:** Chỉ làm việc với `cargo_pod.h`, `cargo_pod.cpp` và 9 ca đầu trong `cargo_tests.cpp` (`CA-01` → `CA-09`). Chốt đơn vị gam (`120g`), thông số 3 vật phẩm và build chạy đạt `9/9 PASS` khi chưa hề có giao diện chuyến đi.
- **Buổi 2 (60 phút) — Ghép Máy Trạng Thái Chuyến Đi & 3 Ca Tích Hợp Chống Nhân Đôi:** Viết `expedition_run.h` và `expedition_run.cpp`, bổ sung `CA-10`, `CA-11`, `CA-12` vào `cargo_tests.cpp`, build kiểm tra ở cả cấu hình *Debug* và *Release* đạt `12/12 PASS`.
- **Buổi 3 (60 phút) — Lắp Giao Diện HUD `main.cpp`, Chơi Cân Bằng & Lưu Mốc Git:** Ghép `main.cpp`, chơi thử 2 lượt liên tiếp (1 lượt rút lui thắng → ấp cá thể thứ 2 đi tiếp), thực hiện 1 gói Mod nhỏ ở Chặng 5 và `git commit` lưu lại toàn bộ 7 file nguồn cùng bảng ca thử!

---

### 11. Mẫu Prompt Khóa Kiến Trúc Khi Làm Việc Cùng AI Cho Thành Tựu 3

> *"Mình đang làm Bài 024 (Thành tựu 3: Kho vật phẩm có quy tắc) bằng Standard C++20 thuần túy theo bối cảnh Prototype of Devourer. Hãy tuân thủ tuyệt đối các giới hạn kỹ thuật của Bài 001–024:*
> *1. Kiến trúc nhiều file `.h` / `.cpp` có `#pragma once`, KHÔNG dùng `using namespace std;` trong `.h`.*
> *2. Chỉ dùng `struct`, `enum class`, `std::vector`, hàm tự do với `T&` / `const T&`, `assert` cho bất biến nội bộ và `if` cho kiểm lỗi đầu vào. CHƯA dùng `class`, `private`, method hay con trỏ.*
> *3. Kho của `Duplio` quản lý 3 loại vật phẩm (`theiti_shard`, `mycelium_gel`, `invader_cell`) theo giới hạn khối lượng `maxWeightGrams`, kèm bộ kiểm thử tự động kiểm tra đủ 10+ ca (kho rỗng, đủ/thiếu chỗ, sát ngưỡng, thiếu SL, ID lạ, số âm, không nhân đôi đồ)."*

---

### 12. Ba Bẫy Tích Hợp Đa File Hay Gặp Nhất Khi Ráp Thành Tựu 3

1. **Tạo file `.cpp` mới nhưng quên Add vào Project Visual Studio:** Dẫn tới lỗi `LNK2019` dù code không sai một chữ → Luôn tạo file qua `Solution Explorer -> Add -> New Item`.
2. **Đọc phím menu bằng `std::cin >> cmd` mà quên `std::cin.ignore(..., '\n')`:** Làm lệnh `std::getline` nhập `ID` vật phẩm ngay bên dưới đọc trúng ký tự Enter rỗng `""` → Hàm `TryReadIntSafe` của chúng ta đã dọn sạch dòng tự động để triệt tiêu hoàn toàn lỗi này!
3. **Sửa quy tắc cân nặng 1 vật phẩm nhưng quên cập nhật con số kỳ vọng trong `cargo_tests.cpp`:** Nhớ rằng khi anh chủ động Mod đổi cân nặng `theiti_shard` từ `15g` sang `20g` ở Chặng 5, `[SELF-CHECK]` báo đỏ ở `CA-02` chính là bằng chứng bộ test đang làm đúng chức năng canh gác — lúc đó anh tính tay lại con số kỳ vọng mới cho khớp luật Mod của anh!

---

# CHẶNG 4 — PHẦN IV. FULL SOURCE CODE C++20 (`7` FILE HOÀN CHỈNH) & BẢNG 12 CA NGHIỆM THU

Toàn bộ 7 file dưới đây đã được biên dịch cùng nhau và kiểm chứng thực tế ở **cả hai chế độ Debug (`-g`) và Release (`-O2 -DNDEBUG`)** với cờ `g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror` (`0` lỗi, `0` cảnh báo, `12/12` ca nghiệm thu PASS `100%`).

### 13. Trọn Bộ Mã Nguồn 7 File Của *Night Foraging Run v0.3*

#### File 1/7: `cargo_pod.h` *(Hợp đồng Mô-đun Kho Vật Phẩm Có Quy Tắc)*
```cpp
#pragma once

#include <string>
#include <vector>

// Một ngăn vật phẩm sinh học trong khoang mang vác của Duplio (Bài 019)
struct SporeItem {
    std::string id{""};
    std::string displayName{""};
    int unitWeight{0};         // Khối lượng lõi 1 đơn vị (g, phải >= 1)
    int shieldWrapPerUnit{0};  // Màng nhầy chắn sáng 1 đơn vị (g, >= 0)
    int quantity{0};           // Số lượng đang giữ (>= 0)
};

// Kết quả giao dịch kho loại trừ lẫn nhau (Bài 020)
enum class PodOpStatus {
    Success,
    InvalidInput,
    IdNotFound,
    DuplicateId,
    OverCapacity,
    InsufficientStock
};

// Toàn bộ khoang mang vác của cá thể Duplio (Bài 019)
struct DuplioCargoPod {
    std::string carrierCode{"DUP-24"};
    int maxWeightGrams{120};
    bool enableTraceLog{false};
    std::vector<SporeItem> slots{};
};

// Nhóm hàm chỉ đọc (Read-only - Bài 021 const T&)
int CalculateEffectiveUnitWeight(const SporeItem& item);
int CalculateSlotWeight(const SporeItem& item);
int CalculatePodTotalWeight(const DuplioCargoPod& pod);
int CalculatePodRemainingWeight(const DuplioCargoPod& pod);
int FindSlotIndexById(const DuplioCargoPod& pod, const std::string& targetId);
int GetItemQuantityById(const DuplioCargoPod& pod, const std::string& targetId);
std::string PodOpStatusToText(PodOpStatus status);
std::string BuildAsciiMeter(int current, int maximum, int barWidth);

// Kiểm tra bất biến lập trình nội bộ bằng assert (Bài 023)
void AssertPodInvariants(const DuplioCargoPod& pod);

// Khởi tạo danh mục 3 loại vật phẩm chuẩn của chuyến đi với số lượng Gel ban đầu
void InitStandardThreeItemCatalog(DuplioCargoPod& pod, int initialGelCount);

// Ba giao dịch kho cốt lõi có quy tắc bảo vệ chặt (Bài 021 T&)
PodOpStatus RegisterNewItemSlot(DuplioCargoPod& pod, const SporeItem& newSlot);
PodOpStatus AddItemQuantity(DuplioCargoPod& pod, const std::string& targetId, int addQty);
PodOpStatus RemoveItemQuantity(DuplioCargoPod& pod, const std::string& targetId, int removeQty);
```

#### File 2/7: `cargo_pod.cpp` *(Cài đặt Mô-đun Kho Vật Phẩm Có Quy Tắc)*
```cpp
#include "cargo_pod.h"

#include <cassert>
#include <iostream>

void WriteCargoLog(const DuplioCargoPod& pod, const std::string& op, const std::string& msg) {
    if (pod.enableTraceLog) {
        std::cout << "  [CARGO-LOG][" << pod.carrierCode << "::" << op << "] " << msg << "\n";
    }
}

int CalculateEffectiveUnitWeight(const SporeItem& item) {
    assert(item.unitWeight > 0 && "Precondition: unitWeight phai > 0");
    assert(item.shieldWrapPerUnit >= 0 && "Precondition: shieldWrapPerUnit >= 0");
    return item.unitWeight + item.shieldWrapPerUnit;
}

int CalculateSlotWeight(const SporeItem& item) {
    assert(item.quantity >= 0 && "Precondition: quantity >= 0");
    if (item.quantity == 0) {
        return 0;
    }
    return CalculateEffectiveUnitWeight(item) * item.quantity;
}

int CalculatePodTotalWeight(const DuplioCargoPod& pod) {
    int total{0};
    for (const auto& slot : pod.slots) {
        total += CalculateSlotWeight(slot);
    }
    return total;
}

int CalculatePodRemainingWeight(const DuplioCargoPod& pod) {
    const int used{CalculatePodTotalWeight(pod)};
    return pod.maxWeightGrams - used;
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

int GetItemQuantityById(const DuplioCargoPod& pod, const std::string& targetId) {
    const int idx{FindSlotIndexById(pod, targetId)};
    if (idx < 0) {
        return 0;
    }
    return pod.slots[idx].quantity;
}

std::string PodOpStatusToText(PodOpStatus status) {
    switch (status) {
        case PodOpStatus::Success:
            return "Success (Hop le)";
        case PodOpStatus::InvalidInput:
            return "InvalidInput (Tham so sai mien)";
        case PodOpStatus::IdNotFound:
            return "IdNotFound (ID vat pham la)";
        case PodOpStatus::DuplicateId:
            return "DuplicateId (Trung ID da co)";
        case PodOpStatus::OverCapacity:
            return "OverCapacity (Vuot suc chua khoang)";
        case PodOpStatus::InsufficientStock:
            return "InsufficientStock (Thieu so luong trong khoang)";
    }
    return "Unknown";
}

std::string BuildAsciiMeter(int current, int maximum, int barWidth) {
    if (barWidth <= 0 || maximum <= 0) {
        return "[]";
    }
    int clamped{current};
    if (clamped < 0) {
        clamped = 0;
    }
    if (clamped > maximum) {
        clamped = maximum;
    }

    int filled{(clamped * barWidth) / maximum};
    // Bất biến hiển thị HUD từ Bài 016: còn > 0 thì luôn hiện ít nhất 1 vạch '#'
    if (clamped > 0 && filled == 0) {
        filled = 1;
    }

    std::string bar{"["};
    for (int i{0}; i < barWidth; ++i) {
        bar += (i < filled) ? '#' : '.';
    }
    bar += "]";
    return bar;
}

void AssertPodInvariants([[maybe_unused]] const DuplioCargoPod& pod) {
    assert(pod.maxWeightGrams >= 0 && "Invariant: maxWeightGrams >= 0");
    [[maybe_unused]] int totalW{0};
    const int count{static_cast<int>(pod.slots.size())};
    for (int i{0}; i < count; ++i) {
        assert(!pod.slots[i].id.empty() && "Invariant: ID khong rong");
        assert(pod.slots[i].unitWeight > 0 && "Invariant: unitWeight > 0");
        assert(pod.slots[i].shieldWrapPerUnit >= 0 && "Invariant: shieldWrap >= 0");
        assert(pod.slots[i].quantity >= 0 && "Invariant: quantity >= 0");
        totalW += CalculateSlotWeight(pod.slots[i]);

        for (int j{i + 1}; j < count; ++j) {
            assert(pod.slots[i].id != pod.slots[j].id && "Invariant: Khong trung ID");
        }
    }
    assert(totalW <= pod.maxWeightGrams && "Invariant: Tong tai trong <= maxWeightGrams");
}

void InitStandardThreeItemCatalog(DuplioCargoPod& pod, int initialGelCount) {
    if (initialGelCount < 0) {
        initialGelCount = 0;
    }
    pod.slots.clear();
    // Ba loại vật phẩm cốt lõi của Thành tựu 3:
    // 1. theiti_shard : (12 + 3) = 15g / mảnh -> Tinh thể linh hồn đột biến
    // 2. mycelium_gel : (8 + 2)  = 10g / gói  -> Dịch nhầy hồi máu & xóa vết đèn pha
    // 3. invader_cell : (22 + 3) = 25g / pin  -> Pin năng lượng Invader nặng nhưng giá trị sinh khối cao
    RegisterNewItemSlot(pod, SporeItem{"theiti_shard", "Manh Tinh The Theiti", 12, 3, 0});
    RegisterNewItemSlot(pod, SporeItem{"mycelium_gel", "Dich Nhay Hoi Phuc Re", 8, 2, initialGelCount});
    RegisterNewItemSlot(pod, SporeItem{"invader_cell", "Pin Quang Hoc Invader", 22, 3, 0});
    AssertPodInvariants(pod);
}

PodOpStatus RegisterNewItemSlot(DuplioCargoPod& pod, const SporeItem& newSlot) {
    AssertPodInvariants(pod);

    if (newSlot.id.empty() || newSlot.unitWeight <= 0 ||
        newSlot.shieldWrapPerUnit < 0 || newSlot.quantity < 0) {
        WriteCargoLog(pod, "RegisterSlot", "Tu choi InvalidInput id='" + newSlot.id + "'");
        return PodOpStatus::InvalidInput;
    }
    if (FindSlotIndexById(pod, newSlot.id) >= 0) {
        WriteCargoLog(pod, "RegisterSlot", "Tu choi DuplicateId id='" + newSlot.id + "'");
        return PodOpStatus::DuplicateId;
    }

    const int addedW{CalculateSlotWeight(newSlot)};
    const int currentW{CalculatePodTotalWeight(pod)};
    if (currentW + addedW > pod.maxWeightGrams) {
        WriteCargoLog(pod, "RegisterSlot", "Tu choi OverCapacity");
        return PodOpStatus::OverCapacity;
    }

    pod.slots.push_back(newSlot);
    AssertPodInvariants(pod);
    return PodOpStatus::Success;
}

PodOpStatus AddItemQuantity(DuplioCargoPod& pod, const std::string& targetId, int addQty) {
    AssertPodInvariants(pod);

    if (targetId.empty() || addQty <= 0) {
        WriteCargoLog(pod, "AddQty", "Tu choi InvalidInput");
        return PodOpStatus::InvalidInput;
    }
    const int idx{FindSlotIndexById(pod, targetId)};
    if (idx < 0) {
        WriteCargoLog(pod, "AddQty", "Tu choi IdNotFound id='" + targetId + "'");
        return PodOpStatus::IdNotFound;
    }

    const int currentW{CalculatePodTotalWeight(pod)};
    const int addedW{CalculateEffectiveUnitWeight(pod.slots[idx]) * addQty};
    if (currentW + addedW > pod.maxWeightGrams) {
        WriteCargoLog(pod, "AddQty",
                      "Tu choi OverCapacity: " + std::to_string(currentW + addedW) +
                      "g > " + std::to_string(pod.maxWeightGrams) + "g");
        return PodOpStatus::OverCapacity;
    }

    pod.slots[idx].quantity += addQty;
    WriteCargoLog(pod, "AddQty",
                  "Cong +" + std::to_string(addQty) + " [" + targetId +
                  "] -> SL=" + std::to_string(pod.slots[idx].quantity));

    AssertPodInvariants(pod);
    return PodOpStatus::Success;
}

PodOpStatus RemoveItemQuantity(DuplioCargoPod& pod, const std::string& targetId, int removeQty) {
    AssertPodInvariants(pod);

    if (targetId.empty() || removeQty <= 0) {
        WriteCargoLog(pod, "RemoveQty", "Tu choi InvalidInput");
        return PodOpStatus::InvalidInput;
    }
    const int idx{FindSlotIndexById(pod, targetId)};
    if (idx < 0) {
        WriteCargoLog(pod, "RemoveQty", "Tu choi IdNotFound id='" + targetId + "'");
        return PodOpStatus::IdNotFound;
    }
    if (removeQty > pod.slots[idx].quantity) {
        WriteCargoLog(pod, "RemoveQty",
                      "Tu choi InsufficientStock: doi rut " + std::to_string(removeQty) +
                      " nhung chi co " + std::to_string(pod.slots[idx].quantity));
        return PodOpStatus::InsufficientStock;
    }

    pod.slots[idx].quantity -= removeQty;
    WriteCargoLog(pod, "RemoveQty",
                  "Rut -" + std::to_string(removeQty) + " [" + targetId +
                  "] -> SL=" + std::to_string(pod.slots[idx].quantity));

    AssertPodInvariants(pod);
    return PodOpStatus::Success;
}
```

#### File 3/7: `expedition_run.h` *(Hợp đồng Mô-đun Chuyến Trinh Sát Đêm Ghép Kho)*
```cpp
#pragma once

#include <string>

#include "cargo_pod.h"

enum class ExpeditionState {
    Preparing,
    Exploring,
    Finished
};

enum class EndReason {
    None,
    ExtractedToNode,
    KilledInDarkness,
    DawnOverexposed
};

// Kho tích lũy của Hạch Rễ MyceliumNode nhận chiến lợi phẩm khi Duplio rút lui an toàn
struct MyceliumNodeVault {
    std::string nodeCode{"NODE-ALPHA"};
    int bankedTheiti{0};
    int bankedBiomassScore{0};
};

// Toàn bộ phiên chuyến đi ghép liền Khoang Vật Phẩm Có Quy Tắc (Bài 016 + 019 + 020)
struct DuplioRunSession {
    std::string duplioName{"DUP-24"};
    ExpeditionState state{ExpeditionState::Preparing};
    EndReason endReason{EndReason::None};
    int hp{45};
    int maxHp{50};
    int turn{0};
    int maxNightTurns{8};
    int searchlightHeat{0};      // 0..3: chạm 3 bị đèn pha Invader bắn rát!
    bool rewardCommitted{false}; // Chốt khóa CHỐNG NHÂN ĐÔI ĐỒ khi kết thúc chuyến đi!
    DuplioCargoPod cargo{};
};

std::string StateToText(ExpeditionState state);
std::string EndReasonToText(EndReason reason);
void AssertRunInvariants(const DuplioRunSession& run);
DuplioRunSession CreateDefaultRunSession(const std::string& customDuplioName);
void PrintRunHud(const DuplioRunSession& run, const MyceliumNodeVault& vault);

// Các hành động ở pha PREPARING (Tại Hạch Rễ MyceliumNode)
bool TryAdjustStartingGel(DuplioRunSession& run, int deltaGel, std::string& outLog);
bool TryLaunchIntoDarkness(DuplioRunSession& run, std::string& outLog);

// Các hành động ở pha EXPLORING (Ngoài bóng tối)
bool TryScavengeById(
    DuplioRunSession& run,
    const std::string& targetId,
    int scavengeQty,
    std::string& outLog);
bool TryConsumeGelPack(DuplioRunSession& run, std::string& outLog);
bool TryJettisonCargoById(
    DuplioRunSession& run,
    const std::string& targetId,
    int dropQty,
    std::string& outLog);
bool TryExtractToMyceliumNode(
    DuplioRunSession& run,
    MyceliumNodeVault& vault,
    std::string& outLog);
```

#### File 4/7: `expedition_run.cpp` *(Cài đặt Mô-đun Chuyến Trinh Sát Đêm Ghép Kho)*
```cpp
#include "expedition_run.h"

#include <cassert>
#include <iostream>

std::string StateToText(ExpeditionState state) {
    switch (state) {
        case ExpeditionState::Preparing:
            return "PREPARING (Chuan bi tai Hach Re)";
        case ExpeditionState::Exploring:
            return "EXPLORING (Luon lach ngoai vung re)";
        case ExpeditionState::Finished:
            return "FINISHED  (Chuyen di da khep lai)";
    }
    return "UNKNOWN";
}

std::string EndReasonToText(EndReason reason) {
    switch (reason) {
        case EndReason::None:
            return "Chua ket thuc";
        case EndReason::ExtractedToNode:
            return "THANG LOI - Rut ve Hach Re & nop toan bo khoang!";
        case EndReason::KilledInDarkness:
            return "BI THUONG NANG / TU TRAN - Duplio guc nga duoi hoa luc Invader!";
        case EndReason::DawnOverexposed:
            return "HET DEM - Binh minh lo dang truoc khi kip quay ve Hach Re!";
    }
    return "Khong ro";
}

void AssertRunInvariants([[maybe_unused]] const DuplioRunSession& run) {
    AssertPodInvariants(run.cargo);
    assert(run.maxHp > 0 && "Invariant: maxHp > 0");
    assert(run.hp >= 0 && run.hp <= run.maxHp && "Invariant: 0 <= hp <= maxHp");
    assert(run.turn >= 0 && run.turn <= run.maxNightTurns && "Invariant: turn trong mien");

    if (run.state != ExpeditionState::Finished) {
        assert(run.endReason == EndReason::None && "Invariant: chua Finished thi endReason == None");
        assert(!run.rewardCommitted && "Invariant: chua Finished thi chua commit thuong!");
        assert(run.hp > 0 && "Invariant: con Exploring/Preparing thi hp > 0");
    } else {
        assert(run.endReason != EndReason::None && "Invariant: da Finished phai co EndReason");
    }
}

DuplioRunSession CreateDefaultRunSession(const std::string& customDuplioName) {
    DuplioRunSession session{};
    session.duplioName = customDuplioName.empty() ? "DUP-24" : customDuplioName;
    session.cargo.carrierCode = session.duplioName;
    session.cargo.maxWeightGrams = 120;
    // Khởi tạo sẵn 3 loại vật phẩm chuẩn với 2 gói Gel ban đầu (2 x 10g = 20/120g)
    InitStandardThreeItemCatalog(session.cargo, 2);
    AssertRunInvariants(session);
    return session;
}

void PrintRunHud(const DuplioRunSession& run, const MyceliumNodeVault& vault) {
    const int usedW{CalculatePodTotalWeight(run.cargo)};
    const int freeW{CalculatePodRemainingWeight(run.cargo)};

    std::cout << "\n====================================================================\n";
    std::cout << " [NIGHT FORAGING RUN v0.3] Ca the: " << run.duplioName
              << " | Nhip dem: " << run.turn << "/" << run.maxNightTurns << "\n";
    std::cout << " PHA HIEN TAI : " << StateToText(run.state) << "\n";
    if (run.state == ExpeditionState::Finished) {
        std::cout << " KET CUC      : " << EndReasonToText(run.endReason) << "\n";
    }
    std::cout << " Sinh luc HP  : " << BuildAsciiMeter(run.hp, run.maxHp, 10)
              << " " << run.hp << "/" << run.maxHp
              << " | Den pha Invader: " << run.searchlightHeat << "/3\n";
    std::cout << " Tai trong tui: " << BuildAsciiMeter(usedW, run.cargo.maxWeightGrams, 10)
              << " " << usedW << "/" << run.cargo.maxWeightGrams
              << "g (Con trong: " << freeW << "g)\n";
    std::cout << " Kho Hach Re  : [" << vault.nodeCode << "] Theiti=" << vault.bankedTheiti
              << " | Diem Sinh Khoi=" << vault.bankedBiomassScore << "\n";
    std::cout << "--------------------------------------------------------------------\n";
    for (const auto& item : run.cargo.slots) {
        std::cout << "   * [" << item.id << "] " << item.displayName
                  << " | Nang: " << CalculateEffectiveUnitWeight(item) << "g/dv"
                  << " | SL: " << item.quantity
                  << " (" << CalculateSlotWeight(item) << "g)\n";
    }
    std::cout << "====================================================================\n";
}

bool TryAdjustStartingGel(DuplioRunSession& run, int deltaGel, std::string& outLog) {
    AssertRunInvariants(run);
    if (run.state != ExpeditionState::Preparing) {
        outLog = "[Tu choi] Chi duoc chinh goi Gel xuat phat khi dang o PREPARING tai Hach Re!";
        return false;
    }
    if (deltaGel == 0) {
        outLog = "[Tu choi] So luong thay doi phai khac 0!";
        return false;
    }

    PodOpStatus st{PodOpStatus::InvalidInput};
    if (deltaGel > 0) {
        st = AddItemQuantity(run.cargo, "mycelium_gel", deltaGel);
    } else {
        st = RemoveItemQuantity(run.cargo, "mycelium_gel", -deltaGel);
    }

    if (st != PodOpStatus::Success) {
        outLog = "[Tu choi kho] " + PodOpStatusToText(st) + " -> Kho giu nguyen!";
        return false;
    }

    outLog = "[Chuan bi] Da cap nhat so goi mycelium_gel trong tui: " +
             std::to_string(GetItemQuantityById(run.cargo, "mycelium_gel")) + " goi.";
    AssertRunInvariants(run);
    return true;
}

bool TryLaunchIntoDarkness(DuplioRunSession& run, std::string& outLog) {
    AssertRunInvariants(run);
    if (run.state != ExpeditionState::Preparing) {
        outLog = "[Tu choi] Khong o pha PREPARING, khong the xuat phat!";
        return false;
    }
    if (run.hp < 15) {
        outLog = "[Chan Guard] HP qua yeu (< 15), Hach Re giu Duplio o lai!";
        return false;
    }
    run.state = ExpeditionState::Exploring;
    outLog = "[XUAT PHAT] PREPARING -> EXPLORING! Roi vung an toan MyceliumNode.";
    AssertRunInvariants(run);
    return true;
}

void AdvanceNightTurnAndApplyHazard(
    DuplioRunSession& run,
    int baseDrain,
    int heatGain,
    std::string& ioDetail) {
    run.turn += 1;
    run.searchlightHeat += heatGain;
    if (run.searchlightHeat < 0) {
        run.searchlightHeat = 0;
    }

    int totalDmg{baseDrain};
    // Tải trọng nặng >= 90g làm Duplio bò chậm, tốn thêm +4 HP mỗi nhịp!
    if (CalculatePodTotalWeight(run.cargo) >= 90) {
        totalDmg += 4;
        ioDetail += " [Nang >=90g: -4 HP]";
    }
    if (run.searchlightHeat >= 3) {
        totalDmg += 16;
        ioDetail += " [BI DEN PHA INVADER KHOA BAN: -16 HP!]";
    }

    run.hp -= totalDmg;
    if (run.hp <= 0) {
        run.hp = 0;
        run.state = ExpeditionState::Finished;
        run.endReason = EndReason::KilledInDarkness;
        return;
    }
    if (run.turn >= run.maxNightTurns) {
        run.state = ExpeditionState::Finished;
        run.endReason = EndReason::DawnOverexposed;
    }
}

bool TryScavengeById(
    DuplioRunSession& run,
    const std::string& targetId,
    int scavengeQty,
    std::string& outLog) {
    AssertRunInvariants(run);
    if (run.state != ExpeditionState::Exploring) {
        outLog = "[Tu choi] Chi thu thap duoc vat pham khi dang o EXPLORING ngoai vung re!";
        return false;
    }
    if (targetId != "theiti_shard" && targetId != "invader_cell" && targetId != "mycelium_gel") {
        const PodOpStatus probe{AddItemQuantity(run.cargo, targetId, scavengeQty)};
        outLog = "[Tu choi nhat] " + PodOpStatusToText(probe) + " (Khong mat nhip dem, kho an toan).";
        return false;
    }

    // Kiểm tra & cộng thử vào kho TRƯỚC: nếu sai SL hoặc quá tải 120g thì từ chối sạch, không mất lượt!
    const PodOpStatus addSt{AddItemQuantity(run.cargo, targetId, scavengeQty)};
    if (addSt != PodOpStatus::Success) {
        outLog = "[Tu choi nhat] " + PodOpStatusToText(addSt) +
                 " -> Hay vut bot do nang hoac nhap so luong nho hon!";
        return false;
    }

    std::string detail{"Nhat +" + std::to_string(scavengeQty) + " [" + targetId + "] (-7 HP suy yeu)"};
    AdvanceNightTurnAndApplyHazard(run, 7, 1, detail);

    if (run.state == ExpeditionState::Finished && run.endReason == EndReason::KilledInDarkness) {
        RemoveItemQuantity(run.cargo, targetId, scavengeQty);
        outLog = "[TU TRAN] " + detail + " -> Khong kip thu hoi mau vat vua nhat!";
    } else if (run.state == ExpeditionState::Finished && run.endReason == EndReason::DawnOverexposed) {
        outLog = "[HET DEM] " + detail + " -> Binh minh len truoc khi kip rut ve Hach Re!";
    } else {
        outLog = "[Thu thap] " + detail;
    }

    AssertRunInvariants(run);
    return true;
}

bool TryConsumeGelPack(DuplioRunSession& run, std::string& outLog) {
    AssertRunInvariants(run);
    if (run.state != ExpeditionState::Exploring) {
        outLog = "[Tu choi] Chi dung goi Gel hoi suc khi dang o EXPLORING!";
        return false;
    }

    const PodOpStatus remSt{RemoveItemQuantity(run.cargo, "mycelium_gel", 1)};
    if (remSt != PodOpStatus::Success) {
        outLog = "[Het Gel] " + PodOpStatusToText(remSt) + " -> Khong con goi mycelium_gel nao!";
        return false;
    }

    run.hp += 18;
    if (run.hp > run.maxHp) {
        run.hp = run.maxHp;
    }
    run.searchlightHeat = 0;
    run.turn += 1;

    if (run.turn >= run.maxNightTurns) {
        run.state = ExpeditionState::Finished;
        run.endReason = EndReason::DawnOverexposed;
        outLog = "[Dung Gel] Hoi +18 HP & xoa vet den pha, nhung vua het nhip dem -> FINISHED!";
    } else {
        outLog = "[Dung Gel] -1 mycelium_gel -> Hoi +18 HP & xoa sach dau vet den pha (Heat=0)!";
    }

    AssertRunInvariants(run);
    return true;
}

bool TryJettisonCargoById(
    DuplioRunSession& run,
    const std::string& targetId,
    int dropQty,
    std::string& outLog) {
    AssertRunInvariants(run);
    if (run.state != ExpeditionState::Exploring) {
        outLog = "[Tu choi] Chi vut bot hanh ly khi dang o EXPLORING!";
        return false;
    }

    const PodOpStatus remSt{RemoveItemQuantity(run.cargo, targetId, dropQty)};
    if (remSt != PodOpStatus::Success) {
        outLog = "[Tu choi vut] " + PodOpStatusToText(remSt) + " -> Khoang giu nguyen!";
        return false;
    }

    outLog = "[Giam tai] Da bo lai " + std::to_string(dropQty) + " [" + targetId +
             "]. Tai trong con " + std::to_string(CalculatePodTotalWeight(run.cargo)) + "g.";
    AssertRunInvariants(run);
    return true;
}

bool TryExtractToMyceliumNode(
    DuplioRunSession& run,
    MyceliumNodeVault& vault,
    std::string& outLog) {
    AssertRunInvariants(run);
    // CHỐT CHẶN CHỐNG NHÂN ĐÔI ĐỒ: Chỉ cho phép rút lui khi đang EXPLORING và chưa từng commit thưởng!
    if (run.state != ExpeditionState::Exploring || run.rewardCommitted) {
        outLog = "[KHOA GIAO DICH] Khong o EXPLORING hoac phan thuong da duoc nop! Chong nhan doi do!";
        return false;
    }

    const int theitiQty{GetItemQuantityById(run.cargo, "theiti_shard")};
    const int gelQty{GetItemQuantityById(run.cargo, "mycelium_gel")};
    const int cellQty{GetItemQuantityById(run.cargo, "invader_cell")};

    if (theitiQty > 0) {
        RemoveItemQuantity(run.cargo, "theiti_shard", theitiQty);
    }
    if (gelQty > 0) {
        RemoveItemQuantity(run.cargo, "mycelium_gel", gelQty);
    }
    if (cellQty > 0) {
        RemoveItemQuantity(run.cargo, "invader_cell", cellQty);
    }

    const int gainedBiomass{(gelQty * 10) + (cellQty * 45)};
    vault.bankedTheiti += theitiQty;
    vault.bankedBiomassScore += gainedBiomass;

    run.rewardCommitted = true;
    run.state = ExpeditionState::Finished;
    run.endReason = EndReason::ExtractedToNode;

    outLog = "[RUT LUI THANH CONG] Da nop ve " + vault.nodeCode + ": +" +
             std::to_string(theitiQty) + " Theiti & +" +
             std::to_string(gainedBiomass) + " Diem Sinh Khoi! Tui Duplio da ban giao (0g).";
    AssertRunInvariants(run);
    return true;
}
```

#### File 5/7: `cargo_tests.h` *(Hợp đồng Mô-đun Kiểm Thử Nghiệm Thu Tự Động)*
```cpp
#pragma once

// Chạy trọn bộ 12 ca kiểm thử nghiệm thu của Thành tựu 3 (phủ kín 10+ ca yêu cầu:
// kho rỗng, 3 loại vật phẩm, đủ/thiếu chỗ, sát biên, thiếu số lượng, ID lạ, đầu vào sai, chống nhân đôi đồ).
// Trả về true nếu 100% ca thử đều đạt!
bool RunMilestone3AcceptanceSuite(bool printEachCase);
```

#### File 6/7: `cargo_tests.cpp` *(Cài đặt 12 Ca Nghiệm Thu Bắt Buộc — Chạy Ở Cả Debug Lẫn Release)*
```cpp
#include "cargo_tests.h"

#include <iostream>
#include <string>

#include "cargo_pod.h"
#include "expedition_run.h"

struct AcceptanceTally {
    int total{0};
    int passed{0};
    int failed{0};
    bool verbose{true};
};

void VerifyCheck(
    AcceptanceTally& tally,
    const std::string& id,
    const std::string& title,
    bool condition,
    const std::string& diagnosticOnFail) {
    tally.total += 1;
    if (condition) {
        tally.passed += 1;
        if (tally.verbose) {
            std::cout << "  [PASS] " << id << " - " << title << "\n";
        }
    } else {
        tally.failed += 1;
        std::cout << "  [FAIL] " << id << " - " << title
                  << " | Chi tiet: " << diagnosticOnFail << "\n";
    }
}

bool RunMilestone3AcceptanceSuite(bool printEachCase) {
    AcceptanceTally tally{.total = 0, .passed = 0, .failed = 0, .verbose = printEachCase};
    if (printEachCase) {
        std::cout << "\n--- BANG 12 CA KIEM THU NGHIEM THU THANH TUU 3 (POA24) ---\n";
    }

    DuplioCargoPod pod{.carrierCode = "DUP-TEST", .maxWeightGrams = 120, .enableTraceLog = false, .slots = {}};

    // Ca 01: Kho hoàn toàn rỗng (0 ngăn) - rút hoặc cộng đều trả IdNotFound, nặng 0g
    {
        const PodOpStatus s1{RemoveItemQuantity(pod, "theiti_shard", 1)};
        const PodOpStatus s2{AddItemQuantity(pod, "theiti_shard", 1)};
        VerifyCheck(tally, "CA-01", "Kho rong (0 ngan): cong/rut giu nguyen 0g & tra IdNotFound",
                    s1 == PodOpStatus::IdNotFound && s2 == PodOpStatus::IdNotFound &&
                    CalculatePodTotalWeight(pod) == 0,
                    "Kho rong xu ly sai");
    }

    // Khởi tạo danh mục 3 loại vật phẩm chuẩn với 2 gói Gel (2 x 10g = 20g / 120g)
    InitStandardThreeItemCatalog(pod, 2);

    // Ca 02: Đủ chỗ - cộng 4 mảnh theiti_shard (4 x 15g = 60g -> tổng 80/120g)
    {
        const PodOpStatus st{AddItemQuantity(pod, "theiti_shard", 4)};
        VerifyCheck(tally, "CA-02", "Du cho: cong +4 theiti_shard (20g -> 80/120g)",
                    st == PodOpStatus::Success && CalculatePodTotalWeight(pod) == 80 &&
                    GetItemQuantityById(pod, "theiti_shard") == 4,
                    "Cong du cho that bai");
    }

    // Ca 03: Sát ngưỡng vừa khít 120/120g (+1 invader_cell = 25g, +1 theiti_shard = 15g -> +40g = 120/120g)
    {
        const PodOpStatus sA{AddItemQuantity(pod, "invader_cell", 1)};
        const PodOpStatus sB{AddItemQuantity(pod, "theiti_shard", 1)};
        VerifyCheck(tally, "CA-03", "Sat bien vua khit tran: 80g + 25g + 15g = 120/120g",
                    sA == PodOpStatus::Success && sB == PodOpStatus::Success &&
                    CalculatePodTotalWeight(pod) == 120,
                    "Chan oan tai bien 120/120g");
    }

    // Ca 04: Thiếu chỗ (OverCapacity) - đang 120/120g đòi nhặt thêm 1 gói Gel (10g)
    {
        const PodOpStatus st{AddItemQuantity(pod, "mycelium_gel", 1)};
        VerifyCheck(tally, "CA-04", "Thieu cho (OverCapacity): chan +1 Gel khi da 120/120g, giu nguyen SL",
                    st == PodOpStatus::OverCapacity && CalculatePodTotalWeight(pod) == 120 &&
                    GetItemQuantityById(pod, "mycelium_gel") == 2,
                    "Khong chan dung OverCapacity");
    }

    // Ca 05: Thiếu số lượng (InsufficientStock) - chỉ có 1 invader_cell mà đòi rút 2
    {
        const PodOpStatus st{RemoveItemQuantity(pod, "invader_cell", 2)};
        VerifyCheck(tally, "CA-05", "Thieu so luong (InsufficientStock): doi rut 2 khi chi co 1",
                    st == PodOpStatus::InsufficientStock &&
                    GetItemQuantityById(pod, "invader_cell") == 1 &&
                    CalculatePodTotalWeight(pod) == 120,
                    "Rut qua ton kho khong bi chan");
    }

    // Ca 06: Rút hợp lệ sát biên về 0 đơn vị (rút đúng 1 invader_cell -> còn 95/120g, SL=0)
    {
        const PodOpStatus st{RemoveItemQuantity(pod, "invader_cell", 1)};
        const PodOpStatus stAfterZero{RemoveItemQuantity(pod, "invader_cell", 1)};
        VerifyCheck(tally, "CA-06", "Rut ve 0 don vi & chan rut tiep khi SL da bang 0",
                    st == PodOpStatus::Success &&
                    stAfterZero == PodOpStatus::InsufficientStock &&
                    GetItemQuantityById(pod, "invader_cell") == 0 &&
                    CalculatePodTotalWeight(pod) == 95,
                    "Loi tai bien SL = 0");
    }

    // Ca 07: ID lạ không tồn tại (IdNotFound) cho cả cộng lẫn rút
    {
        const PodOpStatus sAdd{AddItemQuantity(pod, "alien_rifle", 1)};
        const PodOpStatus sRem{RemoveItemQuantity(pod, "alien_rifle", 1)};
        VerifyCheck(tally, "CA-07", "ID la ('alien_rifle'): tu choi IdNotFound, tai trong giu 95g",
                    sAdd == PodOpStatus::IdNotFound && sRem == PodOpStatus::IdNotFound &&
                    CalculatePodTotalWeight(pod) == 95,
                    "ID la khong tra IdNotFound");
    }

    // Ca 08: Đầu vào số lượng âm hoặc bằng 0 (Chống exploit trừ số âm biến thành cộng đồ!)
    {
        const PodOpStatus sNegAdd{AddItemQuantity(pod, "theiti_shard", -3)};
        const PodOpStatus sZeroAdd{AddItemQuantity(pod, "theiti_shard", 0)};
        const PodOpStatus sNegRem{RemoveItemQuantity(pod, "theiti_shard", -5)};
        VerifyCheck(tally, "CA-08", "Dau vao so am / bang 0: chan InvalidInput, chong hack nhan ban do",
                    sNegAdd == PodOpStatus::InvalidInput &&
                    sZeroAdd == PodOpStatus::InvalidInput &&
                    sNegRem == PodOpStatus::InvalidInput &&
                    GetItemQuantityById(pod, "theiti_shard") == 5,
                    "Lo hong so luong <= 0");
    }

    // Ca 09: Chặn đăng ký trùng ID đã có trong danh mục (DuplicateId)
    {
        const PodOpStatus st{RegisterNewItemSlot(pod, SporeItem{"theiti_shard", "Trung", 12, 3, 2})};
        VerifyCheck(tally, "CA-09", "Chan dang ky ngan moi trung ID 'theiti_shard' (DuplicateId)",
                    st == PodOpStatus::DuplicateId && pod.slots.size() == 3 &&
                    GetItemQuantityById(pod, "theiti_shard") == 5,
                    "Cho phep tao 2 ngan trung ID");
    }

    // Ca 10: Luật FSM chuyến đi - chặn nhặt Theiti khi chưa xuất phát (còn ở PREPARING)
    {
        DuplioRunSession run{CreateDefaultRunSession("DUP-FSM")};
        std::string log{""};
        const bool ok{TryScavengeById(run, "theiti_shard", 1, log)};
        VerifyCheck(tally, "CA-10", "FSM Guard: chan nhat Theiti khi con o PREPARING, giu state & kho",
                    !ok && run.state == ExpeditionState::Preparing &&
                    GetItemQuantityById(run.cargo, "theiti_shard") == 0,
                    "Nhat duoc do khi chua xuat phat");
    }

    // Ca 11: Tích hợp Gameplay - Xuất phát -> Nhặt đồ -> Dùng Gel trừ thẳng kho -> Rút lui nộp kho
    {
        DuplioRunSession run{CreateDefaultRunSession("DUP-RUN")};
        MyceliumNodeVault vault{};
        std::string log{""};

        const bool launched{TryLaunchIntoDarkness(run, log)};
        const bool looted{TryScavengeById(run, "theiti_shard", 2, log)};
        const bool healed{TryConsumeGelPack(run, log)}; // Gel giảm từ 2 xuống 1
        const bool extracted{TryExtractToMyceliumNode(run, vault, log)};

        VerifyCheck(tally, "CA-11", "Chu trinh day du: Xuat phat -> Nhat 2 Theiti -> Dung 1 Gel -> Rut lui",
                    launched && looted && healed && extracted &&
                    run.state == ExpeditionState::Finished &&
                    vault.bankedTheiti == 2 && vault.bankedBiomassScore == 10 &&
                    CalculatePodTotalWeight(run.cargo) == 0,
                    "Sai lech so lieu chu trinh chinh");

        // Ca 12: CHỐNG NHÂN ĐÔI ĐỒ - Cố gọi rút lui nộp thưởng lần thứ 2 sau khi đã Finished!
        const bool doubleExtract{TryExtractToMyceliumNode(run, vault, log)};
        VerifyCheck(tally, "CA-12", "Chong nhan doi do: goi rut lui lan 2 o FINISHED bi khoa cung",
                    !doubleExtract && vault.bankedTheiti == 2 && vault.bankedBiomassScore == 10,
                    "Bi nhan doi phan thuong khi goi rut lui lan 2!");
    }

    if (printEachCase) {
        std::cout << "=> KET QUA NGHIEM THU: " << tally.passed << "/" << tally.total
                  << " CA DAT CHUAN (Failed: " << tally.failed << ")\n";
    }
    return tally.failed == 0;
}
```

#### File 7/7: `main.cpp` *(Điểm Vào Trò Chơi Tương Tác & Điều Phối Đa Lượt `Duplio`)*
```cpp
#include <iostream>
#include <limits>
#include <string>

#include "cargo_pod.h"
#include "cargo_tests.h"
#include "expedition_run.h"

bool TryReadIntSafe(const std::string& prompt, int& outVal, bool& outEof) {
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

std::string ChooseCatalogIdByMenu(int slotChoice) {
    switch (slotChoice) {
        case 1:
            return "theiti_shard";
        case 2:
            return "mycelium_gel";
        case 3:
            return "invader_cell";
        default:
            return "";
    }
}

int main() {
    std::cout << "====================================================================\n";
    std::cout << "  PROTOTYPE OF DEVOURER - THANH TUU 3: KHO VAT PHAM CO QUY TAC\n";
    std::cout << "  (Project Da File C++20: Struct + Enum FSM + Ref + Self-Tests)\n";
    std::cout << "====================================================================\n";

    // Tự động chạy ngầm 12 ca kiểm thử nghiệm thu ngay khi khởi động!
    if (!RunMilestone3AcceptanceSuite(false)) {
        std::cout << "[CANH BAO] Phat hien ca thu nghiem thu that bai! Dang in chi tiet...\n";
        RunMilestone3AcceptanceSuite(true);
        return 1;
    }
    std::cout << "[SELF-CHECK] 12/12 ca nghiem thu kho & chong nhan doi do: PASSED 100%!\n\n";

    std::cout << "Nhap ma dinh danh ca the Duplio (Enter de dung mac dinh 'DUP-24'): ";
    std::string inputName{""};
    if (!std::getline(std::cin, inputName)) {
        std::cout << "\n[EOF] Ngat tin hieu som. Ket thuc an toan.\n";
        return 0;
    }

    MyceliumNodeVault homeVault{.nodeCode = "NODE-ALPHA", .bankedTheiti = 0, .bankedBiomassScore = 0};
    DuplioRunSession session{CreateDefaultRunSession(inputName)};

    bool appRunning{true};
    while (appRunning) {
        PrintRunHud(session, homeVault);

        if (session.state == ExpeditionState::Preparing) {
            std::cout << " [LENH PHA CHUAN BI TAI HACH RE]\n"
                      << "  [1] Nap them +1 goi mycelium_gel vao tui (+10g)\n"
                      << "  [2] Cat bot -1 goi mycelium_gel lai Hach Re (-10g)\n"
                      << "  [3] Buoc ra ngoai vung re -> Bat dau EXPLORING!\n"
                      << "  [9] In bang chi tiet 12 ca kiem thu nghiem thu\n"
                      << "  [0] Thoat chuong trinh\n";
        } else if (session.state == ExpeditionState::Exploring) {
            std::cout << " [LENH PHA THAM HIEM NGOAI BONG TOI]\n"
                      << "  [1] Mo mam thu thap vat pham theo ID (theiti_shard / mycelium_gel / invader_cell)\n"
                      << "  [2] Tieu thu 1 goi mycelium_gel trong tui (+18 HP, xoa vet den pha Heat=0)\n"
                      << "  [3] Vut bot vat pham nang khoi tui theo ID (Giam tai trong)\n"
                      << "  [4] Rut lui ve Hach Re MyceliumNode & nop toan bo khoang!\n"
                      << "  [9] In bang chi tiet 12 ca kiem thu nghiem thu\n"
                      << "  [0] Thoat chuong trinh\n";
        } else {
            std::cout << " [CHUYEN DI DA KHEP LAI - KHOA MOI GIAO DICH CU]\n"
                      << "  [1] Ap ca the Duplio moi cho luot di tiep theo (Giu kho Hach Re!)\n"
                      << "  [2] Thu goi lai lenh Rut lui (Kiem chung khoa chong nhan doi thuong!)\n"
                      << "  [9] In bang chi tiet 12 ca kiem thu nghiem thu\n"
                      << "  [0] Thoat chuong trinh\n";
        }

        int cmd{0};
        bool eof{false};
        if (!TryReadIntSafe("Chon lenh: ", cmd, eof)) {
            if (eof) {
                std::cout << "\n[EOF] Dong phien trinh sat an toan.\n";
                break;
            }
            std::cout << "[Loi nhap] Vui long nhap chu so hop le! Du lieu kho giu nguyen.\n";
            continue;
        }

        if (cmd == 0) {
            std::cout << "[Tam biet] Tong tich luy tai " << homeVault.nodeCode
                      << ": Theiti=" << homeVault.bankedTheiti
                      << " | Diem Sinh Khoi=" << homeVault.bankedBiomassScore << ".\n";
            appRunning = false;
            continue;
        }
        if (cmd == 9) {
            RunMilestone3AcceptanceSuite(true);
            continue;
        }

        std::string feedback{""};
        if (session.state == ExpeditionState::Preparing) {
            if (cmd == 1) {
                TryAdjustStartingGel(session, 1, feedback);
            } else if (cmd == 2) {
                TryAdjustStartingGel(session, -1, feedback);
            } else if (cmd == 3) {
                TryLaunchIntoDarkness(session, feedback);
            } else {
                feedback = "[Canh bao] Lenh khong ton tai o pha PREPARING!";
            }
        } else if (session.state == ExpeditionState::Exploring) {
            if (cmd == 1) {
                std::cout << "  Nhap ID vat pham ([1]=theiti_shard 15g, [2]=mycelium_gel 10g, [3]=invader_cell 25g, hoac go tay ID): ";
                std::string rawTarget{""};
                if (!std::getline(std::cin, rawTarget)) {
                    break;
                }
                if (rawTarget == "1") {
                    rawTarget = ChooseCatalogIdByMenu(1);
                } else if (rawTarget == "2") {
                    rawTarget = ChooseCatalogIdByMenu(2);
                } else if (rawTarget == "3") {
                    rawTarget = ChooseCatalogIdByMenu(3);
                }

                int qty{0};
                if (!TryReadIntSafe("  Nhap so luong thu thap (> 0): ", qty, eof)) {
                    if (eof) {
                        break;
                    }
                    std::cout << "[Loi nhap] So luong phai la so nguyen! Kho giu nguyen.\n";
                    continue;
                }
                TryScavengeById(session, rawTarget, qty, feedback);
            } else if (cmd == 2) {
                TryConsumeGelPack(session, feedback);
            } else if (cmd == 3) {
                std::cout << "  Nhap ID vat pham can vut bot (vd: invader_cell): ";
                std::string dropId{""};
                if (!std::getline(std::cin, dropId)) {
                    break;
                }
                int dropQty{0};
                if (!TryReadIntSafe("  Nhap so luong vut (> 0): ", dropQty, eof)) {
                    if (eof) {
                        break;
                    }
                    std::cout << "[Loi nhap] So luong khong hop le!\n";
                    continue;
                }
                TryJettisonCargoById(session, dropId, dropQty, feedback);
            } else if (cmd == 4) {
                TryExtractToMyceliumNode(session, homeVault, feedback);
            } else {
                feedback = "[Canh bao] Lenh khong ton tai o pha EXPLORING!";
            }
        } else {
            // Đang ở FINISHED
            if (cmd == 1) {
                std::cout << "Nhap ma ca the Duplio ke tiep (Enter -> 'DUP-NEXT'): ";
                std::string nextName{""};
                if (!std::getline(std::cin, nextName)) {
                    break;
                }
                session = CreateDefaultRunSession(nextName.empty() ? "DUP-NEXT" : nextName);
                feedback = "[AP BAO TU MOI] Da khoi tao ca the moi tai Hach Re, bao toan kho tich luy!";
            } else if (cmd == 2) {
                TryExtractToMyceliumNode(session, homeVault, feedback);
            } else {
                feedback = "[Khoa] Chuyen di da FINISHED. Hay chon [1] ap ca the moi hoac [0] thoat!";
            }
        }

        std::cout << ">>> " << feedback << "\n";
    }

    return 0;
}
```

---

### 14. Bảng Hồ Sơ 12 Ca Nghiệm Thu Chính Thức (*Official Milestone 3 Acceptance Matrix*)

*(Đây là bảng ca thử chuẩn đi kèm source code theo yêu cầu nghiệm thu của Bài 024)*

| Mã Ca | Nhóm Rủi Ro | Trạng thái đầu | Thao tác thử nghiệm | Kết quả kỳ vọng & Bất biến bảo vệ | Trạng thái Thực tế |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **CA-01** | **Kho rỗng** | `0` ngăn (`0/120g`) | Cộng & rút `"theiti_shard"` trên kho rỗng | Trả `IdNotFound`, tải trọng giữ `0g` | **`[PASS]`** |
| **CA-02** | **Đủ chỗ** | 3 ngăn (`20/120g`) | Cộng `+4` `"theiti_shard"` (`+60g`) | Trả `Success`, SL=`4`, tải trọng `80/120g` | **`[PASS]`** |
| **CA-03** | **Sát biên trần** | `80/120g` | Cộng `+1` `"invader_cell"` (`25g`) + `1` `"theiti_shard"` (`15g`) | Vừa khít `120/120g`, trả `Success`! | **`[PASS]`** |
| **CA-04** | **Thiếu chỗ** | `120/120g` (Đầy) | Đòi cộng thêm `+1` `"mycelium_gel"` (`+10g`) | Trả `OverCapacity`, kho giữ nguyên `120g` | **`[PASS]`** |
| **CA-05** | **Thiếu số lượng** | `invader_cell` SL=`1` | Đòi rút `2` quả `"invader_cell"` | Trả `InsufficientStock`, SL giữ nguyên `1` | **`[PASS]`** |
| **CA-06** | **Sát biên `0`** | `invader_cell` SL=`1` | Rút `1` quả về `0`, rồi đòi rút tiếp `1` quả nữa | Lần 1 `Success` (`95g`); lần 2 `InsufficientStock` | **`[PASS]`** |
| **CA-07** | **ID lạ** | `95/120g` | Cộng & rút ID không tồn tại `"alien_rifle"` | Trả `IdNotFound`, kho giữ nguyên `95g` | **`[PASS]`** |
| **CA-08** | **Đầu vào âm/`0`** | `theiti_shard` SL=`5` | Cộng `-3`, cộng `0`, và **rút `-5`** (thử exploit!) | Cả 3 trả `InvalidInput`, SL giữ cứng `5`! | **`[PASS]`** |
| **CA-09** | **Chống trùng ID** | 3 ngăn chuẩn | Đăng ký thêm ngăn mới trùng ID `"theiti_shard"` | Trả `DuplicateId`, số ngăn giữ cứng `3` | **`[PASS]`** |
| **CA-10** | **FSM Sai Pha** | Pha `Preparing` | Gọi `TryScavengeById` khi chưa rời Hạch Rễ | Từ chối `false`, giữ pha `Preparing` & `0 Theiti` | **`[PASS]`** |
| **CA-11** | **Tích hợp Run** | Pha `Preparing` | Xuất phát → Nhặt `2 Theiti` → Dùng `1 Gel` → Rút lui | Chuyển `Finished`, Vault nhận `2 Theiti` + `10 pts`, túi về `0g` | **`[PASS]`** |
| **CA-12** | **Chống nhân đôi** | Pha `Finished` | Cố gọi `TryExtractToMyceliumNode` lần thứ 2 | Bị khóa cứng `false`! Vault giữ nguyên `2 Theiti`, không nhân đôi! | **`[PASS]`** |

---

### 15. Lệnh Build Kiểm Chứng Đa File (Debug & Release)

```bash
# Build bản Debug (Bật toàn bộ lưới AssertPodInvariants & AssertRunInvariants):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g \
    cargo_pod.cpp expedition_run.cpp cargo_tests.cpp main.cpp -o night_run_v03_dbg

# Build bản Release (-O2 -DNDEBUG tối ưu tốc độ xuất xưởng):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 -DNDEBUG \
    cargo_pod.cpp expedition_run.cpp cargo_tests.cpp main.cpp -o night_run_v03_rel
```
*(Trên Visual Studio 2022: Tạo 1 Empty Project C++20, Add đủ 3 file `.h` vào Header Files và 4 file `.cpp` vào Source Files, bấm `Ctrl + F5` là chơi ngay!).*

---

# CHẶNG 5 — PHẦN V. XƯỞNG MOD GAMEPLAY — TỰ TAY ĐÓNG DẤU ẤN THIẾT KẾ CỦA RIÊNG ANH!

Sau khi chạy chơi mượt bản gốc `v0.3`, anh hãy chọn **ít nhất 1 trong 3 gói Mod** dưới đây để tự tay chỉnh sửa trên Visual Studio, cập nhật ca thử và trải nghiệm quyền năng của kiến trúc đa file sạch sẽ:

### 16. Gói Mod 1 (Đề xuất số 1!): Đột Biến Sức Chứa Rogue-lite Giữa Các Thế Hệ `Duplio`
- **Ý tưởng gameplay:** Hiện tại khi bấm `[1] Ấp cá thể Duplio mới` ở màn hình `FINISHED`, cá thể mới vẫn khởi đầu với sức chứa cố định `120g`. Hãy cho phép Hạch Rễ dùng chính số `bankedTheiti` đã tích lũy trong `homeVault` để **đột biến cơ bắp cho cá thể `Duplio` mới**: cứ mỗi `1` viên `Theiti` đang có trong `homeVault`, cá thể mới được cộng thêm **`+10g` sức chứa tối đa** (kẹp trần tối đa `200g`)!
- **Vị trí sửa cực gọn:** Thêm tham số `int bonusCapacityGrams` vào `CreateDefaultRunSession(name, bonusCapacityGrams)` trong `expedition_run.h` / `.cpp` — anh sẽ thấy mô-đun `cargo_pod.cpp` **không phải sửa dù chỉ 1 dòng**!

### 17. Gói Mod 2: Nâng Cấp Hạch Rễ Đổi Sinh Khối Lấy Gói Gel Ở Lượt Sau
- Ở pha `Preparing`, khi bấm `[1] Nạp thêm +1 gói mycelium_gel`, thay vì cho nạp miễn phí vô tận tới `120g`, hãy yêu cầu tiêu tốn `15` Điểm Sinh Khối từ `homeVault.bankedBiomassScore` (khởi đầu cho `homeVault` sẵn `30` điểm vốn liếng)!

### 18. Gói Mod 3: Bổ Sung Mẫu Vật Thứ 4 `"devouka_spore_bomb"` (*Túi Bào Tử Mù Sáng*)
- Thêm loại vật phẩm thứ 4 vào `InitStandardThreeItemCatalog` nặng `18g`, và thêm lệnh ở pha `Exploring` cho phép kích nổ `1` `"devouka_spore_bomb"` để giảm `searchlightHeat` về `0` mà **không tốn nhịp đêm `turn`**! Đừng quên viết thêm `CA-13` vào `cargo_tests.cpp` để kiểm chứng nó!

---

# CHẶNG 6 — PHẦN VI. 6 BÀI TẬP TỔNG HỢP CẤP HỆ THỐNG (CÓ ĐÁP ÁN ĐỐI CHIẾU)

### Bài A. Truy Vết Xuyên 3 Mô-đun (`main` → `expedition_run` → `cargo_pod`)
Khởi tạo phiên mặc định `session = CreateDefaultRunSession("DUP-A")` (`HP=45/50`, `maxW=120g`, đang có `2` gói `mycelium_gel` = `20g`, `Turn=0/8`, `Heat=0`) và `homeVault` (`0 Theiti`, `0 Score`).
Không chạy máy, hãy truy vết trạng thái `(state, hp, turn, heat, totalWeight, vaultedTheiti, vaultedScore)` sau chuỗi 6 thao tác hợp lệ/bất hợp lệ sau:
1. Gọi `TryAdjustStartingGel(session, 1, log)`
2. Gọi `TryLaunchIntoDarkness(session, log)`
3. Gọi `TryScavengeById(session, "invader_cell", 4, log)` *(Chú ý kỹ phép tính tải trọng!)*
4. Gọi `TryScavengeById(session, "invader_cell", 2, log)`
5. Gọi `TryScavengeById(session, "theiti_shard", 2, log)` *(Chú ý ngưỡng nặng `>= 90g`!)*
6. Gọi `TryExtractToMyceliumNode(session, homeVault, log)`

---

### Bài B. AI Code Review — Bắt Sống Lỗ Hổng "Nhân Đôi Vật Phẩm" Trong Hàm Bàn Giao Do AI Viết
Một bạn nhờ AI viết hàm rút lui nộp đồ về Hạch Rễ, và AI viết như sau:
```cpp
bool ExtractBroken(DuplioRunSession& run, MyceliumNodeVault& vault) {
    for (const auto& item : run.cargo.slots) {
        if (item.id == "theiti_shard") {
            vault.bankedTheiti += item.quantity;
        } else {
            vault.bankedBiomassScore += (item.quantity * 10);
        }
    }
    run.endReason = EndReason::ExtractedToNode;
    return true;
}
```
Hãy chỉ ra **3 lỗ hổng chí mạng** trong 10 dòng ngắn ngủi trên khiến người chơi có thể **nhân bản vô hạn `Theiti`** chỉ trong 5 giây!

---

### Bài C. Bắt Lỗi Kiến Trúc Đa File Khi Mở Rộng Dự Án
Giả sử anh muốn hàm `AddItemQuantity` bên trong `cargo_pod.cpp` có thể tự động trừ máu của `DuplioRunSession`, nên anh mở đầu file **`cargo_pod.h`** ra và gõ thêm dòng:
`#include "expedition_run.h"`
Chuyện gì sẽ xảy ra ngay khi anh bấm Build, và vì sao thiết kế đó vi phạm kiến trúc phân tầng ở Mục 03?

---

### Bài D. Thiết Kế Cặp Ca Thử Biên `CA-13` & `CA-14` Kiểm Chứng Ngưỡng Phạt Quá Nặng `>= 90g`
Trong `AdvanceNightTurnAndApplyHazard` (`expedition_run.cpp`), luật quy định: tổng tải trọng túi **`>= 90g`** bị phạt thêm `-4 HP` (tức tổng mất `-7 - 4 = -11 HP` thay vì `-7 HP` khi `Heat < 3`).
Hãy viết 2 khối ca thử `{ ... }` theo chuẩn `VerifyCheck` trong `cargo_tests.cpp` để kiểm chứng ranh giới chính xác giữa:
- **`CA-13` (Dưới ngưỡng `85g < 90g`):** Sau khi nhặt xong tổng túi nặng `85g` → Chỉ mất đúng `7 HP` (`45 -> 38 HP`)!
- **`CA-14` (Chạm đúng ngưỡng `90g == 90g`):** Sau khi nhặt xong tổng túi nặng đúng `90g` → Bị kích hoạt phạt nặng, mất `11 HP` (`45 -> 34 HP`)!

---

### Bài E. Thực Hành Viết Hàm Cho Gói Mod 1 (`CreateMutatedRunFromVault`)
Hãy viết hoàn chỉnh hàm tự do:
`DuplioRunSession CreateMutatedRunFromVault(const std::string& duplioName, const MyceliumNodeVault& vault)`
theo quy tắc: sức chứa cơ bản là `120g`, mỗi viên `bankedTheiti` đang có trong `vault` cộng thêm `+10g` sức chứa đột biến cho khoang của cá thể mới, nhưng tổng `maxWeightGrams` không vượt quá trần sinh học `200g` (và xử lý an toàn nếu `vault.bankedTheiti < 0`).

---

### Bài F. Câu Hỏi Tư Duy Lớn — Khép Lại Phần 03 & Mở Cánh Cửa Bước Vào PHẦN 04 (`Bài 025: Class và dữ liệu cần được bảo vệ`)!
Anh hãy ngắm nhìn lại thành quả `DuplioCargoPod` và `DuplioRunSession` ở Thành tựu 3 hôm nay:
Mọi giao dịch đi qua các hàm `AddItemQuantity`, `RemoveItemQuantity`, `TryExtractToMyceliumNode` đều được bảo vệ kín kẽ như pháo đài.
**THẾ NHƯNG**, vì mọi trường dữ liệu bên trong `struct DuplioCargoPod` và `struct DuplioRunSession` đều đang **mở toang công khai (*public by default*)**, nên nếu ngày mai có một thành viên mới trong nhóm (hoặc một đoạn code UI viết vội trong `main.cpp`) **không thèm gọi hàm giao dịch của anh**, mà chọc thẳng tay vào dữ liệu như sau:
```cpp
// Viết thẳng trong main.cpp:
session.hp = -999;                        // Phá vỡ bất biến 0 <= hp <= maxHp!
session.cargo.slots[0].quantity = 50000;  // Hack 50.000 viên Theiti vượt nát trần 120g!
session.state = ExpeditionState::Exploring; // Tự nhảy sang Exploring dù HP đang âm!
```
Trình biên dịch C++ hiện tại có báo lỗi ngăn cản 3 dòng phá luật đó không? **KHÔNG HỀ!** Vì `struct` cho phép bất kỳ file nào chạm trực tiếp vào nội tạng bên trong nó!

Làm cách nào để trình biên dịch **CẤM TUYỆT ĐỐI** bên ngoài tự ý gán `session.hp = -999;`, buộc mọi thao tác thay đổi máu hay thay đổi kho **BẮT BUỘC phải đi qua các hàm kiểm tra hợp lệ chính thống**?
Đó chính là sứ mệnh lịch sử của **`class`**, **`private` / `public`** và **Phương thức thành viên (*Member Functions / Methods*)** đang chờ đón anh ngay tại **Bài 025 — Mở đầu Phần 04: Đối tượng và tài nguyên an toàn**!

---

<details>
<summary>🔑 Mở Gợi ý & Đáp án đối chiếu toàn bộ Bài A → Bài F (Chỉ mở sau khi anh đã tự suy luận!)</summary>

#### Đáp án Bài A (Truy vết xuyên 3 mô-đun)
- Khởi đầu: `(Preparing, HP=45, Turn=0, Heat=0, Weight=20g [2 Gel], VaultTheiti=0, VaultScore=0)`
1. `TryAdjustStartingGel(+1)`: Hợp lệ ở `Preparing` → `3 Gel`, **`Weight=30g`** `(Preparing, HP=45, Turn=0, Heat=0, 30g)`.
2. `TryLaunchIntoDarkness`: `HP=45 >= 15` → **`state = Exploring`** `(Exploring, HP=45, Turn=0, Heat=0, 30g)`.
3. `TryScavengeById("invader_cell", 4)`: `4 x 25g = 100g` → `30 + 100 = 130g > 120g` (**`OverCapacity`!**). Bị kho từ chối ngay đầu hàm → **Không mất lượt, không mất máu, không tăng Heat!** Vẫn là `(Exploring, HP=45, Turn=0, Heat=0, 30g)`.
4. `TryScavengeById("invader_cell", 2)`: `2 x 25g = 50g` → `30 + 50 = 80g <= 120g` (chưa chạm `90g`!). `Turn=1`, `Heat=1`, mất `-7 HP` (`45 -> 38`) → `(Exploring, HP=38, Turn=1, Heat=1, 80g)`.
5. `TryScavengeById("theiti_shard", 2)`: `2 x 15g = 30g` → `80 + 30 = 110g <= 120g`. Vì `110g >= 90g` (dính phạt nặng `-4 HP`!), tổng mất `7 + 4 = 11 HP` (`38 -> 27`), `Turn=2`, `Heat=2` → `(Exploring, HP=27, Turn=2, Heat=2, 110g)`.
6. `TryExtractToMyceliumNode`: Nộp `2 Theiti`, `3 Gel` (`30 pts`) + `2 Cell` (`90 pts`) = `120 Score`; túi rút sạch về `0g`, khóa sang `Finished`!
   → Chốt cuối: **`(Finished, HP=27, Turn=2, Heat=2, Weight=0g, VaultTheiti=2, VaultScore=120)`**.

#### Đáp án Bài B (3 Lỗ hổng Nhân Đôi Đồ trong `ExtractBroken`)
1. **Không kiểm tra trạng thái nguồn `run.state == ExpeditionState::Exploring` và cờ `rewardCommitted`:** Đang ở `Preparing` hay đã `Finished` vẫn gọi nộp thưởng được!
2. **Không chuyển `run.state = ExpeditionState::Finished;`!** (Chỉ gán mỗi `endReason` mà quên đổi `state`, nên người chơi vẫn đứng ở `Exploring` bấm nút Rút lui liên tục hàng trăm lần!).
3. **Chỉ đọc `item.quantity` cộng sang `vault` mà KHÔNG rút trừ `item.quantity` trong `run.cargo` về `0`!** Đồ vừa nằm ở `vault` vừa còn nguyên trong túi `Duplio`!

#### Đáp án Bài C (Lỗi Vòng Lặp `#include` Chéo & Phá Vỡ Phân Tầng)
- Bản thân `expedition_run.h` đã viết `#include "cargo_pod.h"`. Nếu `cargo_pod.h` lại viết ngược `#include "expedition_run.h"`, anh tạo ra **Circular Include** (Bài 022) làm vỡ biên dịch ngay lập tức vì `DuplioRunSession` cần biết kiểu `DuplioCargoPod` trước!
- Về kiến trúc: `cargo_pod` là mô-đun tầng đáy chỉ chuyên trách luật vật lý của cái túi, hoàn toàn không được biết "máu hay lượt đêm" là gì; chính tầng trên (`expedition_run`) mới là người gọi `cargo_pod` rồi quyết định trừ máu!

#### Đáp án Bài D (`CA-13` & `CA-14` kiểm chứng ranh giới `85g` vs `90g`)
```cpp
    // CA-13: Tải trọng sau nhặt = 85g (< 90g) -> Chỉ mất 7 HP cơ bản (45 -> 38 HP)
    {
        DuplioRunSession r85{CreateDefaultRunSession("DUP-85")}; // Đang 20g (2 Gel), HP=45
        std::string log{""};
        TryLaunchIntoDarkness(r85, log);
        AddItemQuantity(r85.cargo, "mycelium_gel", 4); // Tăng sẵn lên 60g (6 Gel)
        const bool ok{TryScavengeById(r85, "invader_cell", 1, log)}; // +25g -> Tổng 85g (< 90g!)
        VerifyCheck(tally, "CA-13", "Tai trong 85g (< 90g): khong bi phat nang, HP giam 45 -> 38",
                    ok && CalculatePodTotalWeight(r85.cargo) == 85 && r85.hp == 38,
                    "Tinh sai nguong < 90g");
    }

    // CA-14: Tải trọng sau nhặt chạm đúng 90g (== 90g) -> Bị phạt -4 HP (45 - 11 = 34 HP)
    {
        DuplioRunSession r90{CreateDefaultRunSession("DUP-90")}; // Đang 20g, HP=45
        std::string log{""};
        TryLaunchIntoDarkness(r90, log);
        AddItemQuantity(r90.cargo, "mycelium_gel", 4); // Tăng sẵn lên 60g
        const bool ok{TryScavengeById(r90, "theiti_shard", 2, log)}; // +30g -> Chạm đúng 90g!
        VerifyCheck(tally, "CA-14", "Tai trong cham dung 90g: kich hoat phat -4 HP, HP giam 45 -> 34",
                    ok && CalculatePodTotalWeight(r90.cargo) == 90 && r90.hp == 34,
                    "Tinh sai bien == 90g");
    }
```

#### Đáp án Bài E (`CreateMutatedRunFromVault`)
```cpp
DuplioRunSession CreateMutatedRunFromVault(
    const std::string& duplioName,
    const MyceliumNodeVault& vault) {
    DuplioRunSession session{CreateDefaultRunSession(duplioName)};
    const int safeTheiti{(vault.bankedTheiti > 0) ? vault.bankedTheiti : 0};
    int mutatedMaxWeight{120 + (safeTheiti * 10)};
    if (mutatedMaxWeight > 200) {
        mutatedMaxWeight = 200;
    }
    session.cargo.maxWeightGrams = mutatedMaxWeight;
    AssertRunInvariants(session);
    return session;
}
```

#### Đáp án Bài F (Mở cửa sang Phần 04 — Bài 025: `class` & `private`)
Chính xác 100%! Khi dữ liệu nhạy cảm có bất biến chặt chẽ (như `hp` luôn phải nằm trong `[0..maxHp]`, hay `slots` luôn phải có tổng cân nặng `<= maxWeightGrams`), để mặc chúng mở công khai trong `struct` sẽ luôn tiềm ẩn rủi ro bị code bên ngoài ghi đè trực tiếp phá vỡ luật. Bước sang **Phần 04 (Bài 025)**, từ khóa **`private:`** bên trong **`class`** sẽ đóng cánh cửa thép lại: chỉ những phương thức được cấp phép của chính lớp đó mới được sửa dữ liệu, biến trình biên dịch thành người gác đền bảo vệ bất biến `100%` ngay từ lúc gõ code!
</details>

---

## PHẦN VII. TỔNG KẾT THÀNH TỰU 3 & CHECKLIST KHÉP LẠI TRỌN VẸN PHẦN 03 (`BÀI 017 – 024`)

### Những gì anh đã chinh phục được sau khi hoàn thành Phần 03
1. **Quản lý tập dữ liệu động co giãn linh hoạt** bằng `std::vector<T>`, làm chủ cả duyệt chỉ số lẫn `for (const auto&)` / `for (auto&)` không lỗi lệch biên, không tốn bản sao thừa.
2. **Mô hình hóa thế giới game rõ ràng, có kỷ luật** bằng `struct` (gom đúng dữ liệu của từng thực thể) và `enum class` + `switch` (máy trạng thái hữu hạn loại trừ mọi cờ `bool` mâu thuẫn).
3. **Thiết kế hợp đồng hàm chuẩn C++ hiện đại** với `T&` và `const T&`, tách dự án thành nhiều cặp mô-đun `.h` / `.cpp` độc lập như một dự án công nghiệp thực thụ.
4. **Kiểm chứng chất lượng bằng bằng chứng tự động:** phân định chuẩn xác `assert` (bất biến nội bộ) với `if` (kiểm lỗi đầu vào) và duy trì bộ 12 Ca Nghiệm Thu bảo vệ hệ thống khỏi mọi lỗi vượt sức chứa, âm số lượng hay nhân đôi vật phẩm!

### Checklist nghiệm thu Thành tựu 3 trước khi tiến vào PHẦN 04 (`Đối tượng và tài nguyên an toàn`)
- [ ] Build sạch (`0` lỗi, `0` cảnh báo ở cả *Debug* và *Release*) toàn bộ Project 7 file từ ổ đĩa.
- [ ] Bộ 12 Ca Nghiệm Thu Tự Động (`CA-01` → `CA-12`) chạy đạt `12/12 PASSED 100%`.
- [ ] Chơi thử trọn vẹn ít nhất 2 lượt liên tiếp trên Console (thử cố tình nhập chữ sai, ID lạ, nhặt quá `120g`, dùng Gel, rút lui nộp Hạch Rễ, thử bấm rút lui lần 2 để kiểm tra khóa chống nhân đôi, và ấp cá thể mới).
- [ ] Tự tay thực hiện thành công ít nhất 1 Gói Mod ở Chặng 5 và lưu giữ toàn bộ source code kèm Bảng Ca Thử Nghiệm Thu.
