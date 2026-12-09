# PATH OF AWAKENING — BÀI 038: DỮ LIỆU MỘT LƯỢT VÀ TIẾN TRIỂN LÂU DÀI
**Phân Tách Kiến Trúc `RunState` (*Dữ Liệu Tạm Của Một Chuyến Xuất Kích*) Và `MetaState` (*Tiến Triển Vĩnh Viễn Của Quần Thể*) · Cơ Chế Reset Sạch Bằng Tái Tạo Đối Tượng Mới · Máy Trạng Thái Kết Thúc Lượt & Giao Dịch Phần Thưởng Chỉ Thực Hiện Đúng Một Lần (*Idempotent Settlement / Chống Cộng Lặp*) · Phân Biệt Rạch Ròi Trạng Thái Đang Sống Trong RAM Với File Đã Lưu Trên Ổ Đĩa (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Phần 05 — Đọc code hiện đại và hoàn tất lập trình nền (*Nền dùng được — Bài thứ 6/8 của chặng hoàn thiện C++ nền tảng trước khi sang Unreal Engine 5 ở Bài 041*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:**
  - **Bài 020:** `enum class` và máy chuyển trạng thái (*State Machine*) có kiểm soát.
  - **Bài 024 & 027:** Quản lý kho có quy tắc và *Composition* chia tách trách nhiệm giữa các lớp/cấu trúc.
  - **Bài 036:** Định danh ổn định (*Stable ID*) cho nâng cấp đột biến và Hạch Rễ.
  - **Bài 037:** Đọc/ghi hồ sơ có `VERSION` và kiểm định miền dữ liệu bằng `<fstream>`.
- **Mức độ mục tiêu của Bài 038 (`Nền dùng được`):** Đây là bài học định hình **kiến trúc dữ liệu cốt lõi của cả một vòng lặp game (*Core Game Loop Architecture*)**! Mục tiêu là giúp anh tách rời triệt để dữ liệu chỉ sống trong 1 chuyến đi khỏi dữ liệu tiến triển giữ lại qua nhiều lượt, đặt đúng một cửa duy nhất để Reset lượt mới, khóa chặt cửa kết toán cuối lượt để **không bao giờ bị cộng lặp phần thưởng dù hàm kết thúc bị gọi 2–3 lần**, và phân biệt tỉnh táo giữa thay đổi đang nằm trên RAM với dữ liệu thực sự đã lưu xuống File.
- **Đích cần đạt của Bài 038:**
  1. Chia đúng từng biến của game về đúng nhà: đâu là **`RunState`** (HP tạm, khiên tạm, túi `Theiti` đang vác trên lưng, stack hiệu ứng tạm), đâu là **`MetaState`** (kho tổng Hạch Rễ, cấp nâng cấp giáp/khiên vĩnh viễn, danh sách ID đột biến đã mở khóa).
  2. Thực hiện chuẩn xác chu trình **Reset mở lượt mới**: nâng cấp trong `MetaState` được giữ nguyên và bơm sức mạnh khởi điểm cho lượt mới, trong khi toàn bộ vết thương và túi tạm của lượt cũ được xóa sạch 100%.
  3. Thiết kế **giao dịch kết toán phần thưởng đúng một lần (*One-Time Settlement*)**: gọi kết thúc lượt hai lần liên tiếp tuyệt đối không nhân đôi phần thưởng hay tăng khống số lượt hoàn thành.
  4. Chỉ ra chính xác vị trí cho **Reset** (trong RAM đầu mỗi lượt) và vị trí cho **Lưu File** (đồng bộ `MetaState` từ RAM xuống đĩa tại các mốc Checkpoint rõ ràng).

> [!TIP]
> **Tư duy kiến trúc này đi thẳng từ Bài 040 (Thành tựu 5) vào tận `AGameMode` & `UGameInstance` của Unreal Engine 5!**
> Trong Unreal Engine 5 sau này, khi người chơi chuyển màn hoặc chơi lại một màn (`RestartLevel`), toàn bộ Actor, Pawn và `GameMode` của màn đó **bị hủy sạch khỏi RAM** (chính là `RunState`!), trong khi `UGameInstance` sống xuyên suốt phiên chạy và `USaveGame` nằm trên ổ đĩa (chính là `MetaState` trong RAM và `SaveFile` trên đĩa!). Lập trình viên UE5 nào chưa học bài học tách `RunState` / `MetaState` của Bài 038 hôm nay đều sẽ vấp ngay cảnh: *"Ơ sao qua màn mới máu với nâng cấp của nhân vật mình biến mất sạch, hoặc bấm nút End Level hai lần tiền nhảy gấp đôi?!"*

---

## Bản đồ 6 Chặng Tự Học — Bài 038

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :---: | :---: |
| **Chặng 1** | **Phần I** | Thảm họa "nồi lẩu thập cẩm `GameData`"; tiêu chí phân tách rạch ròi **`RunState`** vs **`MetaState`**; kỹ thuật Reset sạch 100% bằng tái tạo đối tượng mới; luồng dữ liệu một chiều từ `MetaState` sang `RunState` | `01 – 04` | ~25 phút |
| **Chặng 2** | **Phần II** | Bug kinh điển **Double-Reward Exploit** (cộng lặp phần thưởng); khóa giao dịch một chiều bằng `ExpeditionPhase` + `rewardSettled`; hai kết cục *Rút an toàn (100%)* vs *Tử trận (50%)*; luật chỉ mua nâng cấp khi ở Tổ | `05 – 08` | ~25 phút |
| **Chặng 3** | **Phần III** | Mô hình **3 Tầng Bộ Nhớ** (`RunState` RAM · `MetaState` RAM + cờ `hasUnsavedChanges_` · `SaveFile` trên Đĩa); chuyện gì xảy ra khi tắt ngang chưa Lưu; bản đồ 4 vị trí vàng cho Load, Reset, Settle và Save | `09 – 12` | ~20 phút |
| **Chặng 4** | **Phần IV** | 4 bẫy thiết kế vòng lặp game thực tế: cộng thẳng chiến lợi phẩm vào `MetaState` giữa lượt đi, hàm `Reset()` gán tay bỏ sót biến cũ, gọi `EndRun()` đúp nhân đôi thưởng, và lưu nhầm `currentHp = 0` gây *Death Loop Save* | `13 – 16` | ~20 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** Lab 01 mô phỏng 2 lượt xuất kích + chặn kết thúc lượt đúp + nâng cấp giữ qua lượt 2 + Lab 02 project `5` file (`DevoukaSessionController` đồng bộ RAM/File) đạt `16/16 PASS` trên Debug, Release & ASan | `17 – 20` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Quy trình cùng AI phân loại dữ liệu & kiểm thử kết thúc lượt 2 lần, 8 bài tập thực chiến (phân loại 10 biến, truy vết kinh tế 2 lượt, bắt bug Double-Reward, kiểm tra cờ Dirty RAM vs Disk, Debugger) & Checklist | `21 – 22` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. PHẪU THUẬT DỮ LIỆU VÒNG LẶP GAME — TÁCH RẠCH RÒI `RunState` VÀ `MetaState`

### 01. Nỗi Đau Của "Nồi Lẩu Thập Cẩm `PlayerData`" Và Vòng Lặp Bi Tráng Của *Prototype of Devourer*

Hãy nhìn vào vòng lặp gameplay cốt lõi của *Prototype of Devourer*:
1. Tại tổ Hạch Rễ an toàn (`MyceliumNode`), chủng loài mẹ `Devouka` ấp ra một cá thể chiến binh tạm thời `Duplio-01` để lẻn vào vùng tối thu gom tinh thể `Theiti`.
2. Ngoài vùng tối, `Duplio-01` bị đèn pha `Invader` quét trúng mất máu, nhặt được một túi `Theiti` trên lưng, dính vài tầng hiệu ứng bào tử tạm thời.
3. Cuối chuyến đi:
   - Nếu `Duplio-01` chạy kịp về vùng rễ: toàn bộ `100%` lượng `Theiti` trên lưng được nạp vào kho tổng của `Devouka`.
   - Nếu `Duplio-01` hy sinh dưới hỏa lực `Invader`: thể xác `Duplio-01` tan biến, nhưng mạng sợi nấm ngầm dưới đất vẫn kịp thu hồi `50%` lượng `Theiti` mang về cho `Devouka` dùng để **mở khóa đột biến vỏ giáp vĩnh viễn**, giúp cá thể `Duplio-02` ấp ra ở lượt kế tiếp khỏe hơn!

Khi người mới bắt tay vào code vòng lặp trên, `90%` sẽ gộp tất cả mọi thứ vào chung **một `struct` hoặc `class` duy nhất** tên là `PlayerState`:

```cpp
// PHẢN MẪU "NỒI LẨU THẬP CẨM": Nhét chung dữ liệu 1 lượt với tiến triển vĩnh viễn!
struct MessyGameData {
    int currentHp{100};         // Tạm thời của 1 lượt!
    int maxHpUpgradeTier{0};    // Vĩnh viễn qua nhiều lượt!
    int bagTheitiGrams{0};      // Tạm thời trên lưng Duplio!
    int vaultTheitiGrams{0};    // Vĩnh viễn trong kho Hạch Rễ!
    int poisonStacks{0};        // Tạm thời của 1 lượt!
};
```

Chỉ sau vài ngày phát triển, "nồi lẩu" trên chắc chắn đẻ ra **2 tai nạn trái ngược nhau**:
- **Tai nạn 1 (Quên xóa dữ liệu tạm):** Sang Lượt 2, người lập trình nhớ đặt lại `currentHp = 100` và `bagTheitiGrams = 0`, nhưng **quên đặt lại `poisonStacks = 0`** -> cá thể `Duplio-02` vừa ấp ra đã mang sẵn độc tố từ xác chết của `Duplio-01` ở Lượt 1!
- **Tai nạn 2 (Xóa nhầm dữ liệu vĩnh viễn hoặc Lưu nhầm dữ liệu tạm):** Ai đó muốn làm sạch Lượt 2 bằng `gameData = MessyGameData{};` -> **xóa bay luôn cả `maxHpUpgradeTier` và `vaultTheitiGrams` mà người chơi cày cuốc suốt 3 tiếng!**

---

### 02. Nguyên Lý Hai Ngôi Nhà Độc Lập: `RunState` (*Một Lượt*) So Với `MetaState` (*Lâu Dài*)

Cách chữa tận gốc không phải là cố nhớ gán tay cẩn thận hơn, mà là dùng **Composition (Bài 027)** chia đôi dữ liệu thành **2 cấu trúc có tuổi thọ hoàn toàn tách biệt ngay từ thiết kế**:

| Tiêu chí phân định | `ExpeditionRunState` (*Dữ liệu Một Lượt — `RunState`*) | `ColonyMetaState` (*Tiến Triển Lâu Dài — `MetaState`*) |
| :--- | :--- | :--- |
| **Gắn với thực thể nào?** | Một cá thể `Duplio` ngắn ngủi trong **1 chuyến xuất kích đơn lẻ** | Quần thể mẹ `Devouka` & mạng lưới Hạch Rễ xuyên suốt **toàn bộ hồ sơ người chơi** |
| **Tuổi thọ (*Lifetime*)** | Sinh ra khi bấm **Bắt đầu lượt**, kết thúc và bị thay mới hoàn toàn ở lượt kế tiếp | Sống xuyên qua Lượt 1, Lượt 2, ..., Lượt 100 và qua nhiều lần tắt/mở game |
| **Các biến tiêu biểu** | `runIndex`, `phase`, `BioHealth duplioHealth` (HP/Shield hiện tại), `carriedTheitiGrams`, `temporarySporeStacks`, `rewardSettled` | `colonyId`, `vaultTheitiGrams` (kho tổng), `carapaceTier`, `bioShieldTier`, `completedRuns`, `unlockedMutationIds` (Stable ID!) |
| **Khi bắt đầu Lượt mới?** | **BỊ XÓA SẠCH & TÁI TẠO MỚI 100%!** | **GIỮ NGUYÊN 100%** (và dùng để tính chỉ số khởi điểm cho `RunState` mới!) |
| **Có ghi xuống File Save chính không?** | **KHÔNG!** (Chỉ sống trong RAM khi chuyến đi đang diễn ra) | **CÓ!** (Là nguồn dữ liệu duy nhất đồng bộ với File Save có `VERSION` ở Bài 037) |

**Câu hỏi thử nhanh 3 giây để không bao giờ xếp nhầm nhà cho một biến mới:**
> *"Khi cá thể `Duplio` hiện tại tử trận và người chơi bấm Mở Lượt Xuất Kích Mới, con số này phải quay về mốc gốc ban đầu hay được cộng dồn giữ lại?"*
> - Quay về mốc ban đầu -> nhét vào **`RunState`**!
> - Được giữ lại cho các đời `Duplio` sau hưởng -> nhét vào **`MetaState`**!

---

### 03. Kỹ Thuật Reset Sạch Tuyệt Đối Bằng Phép Tái Tạo Nguyên Khối (*Clean Re-Construction Reset*)

Một khi anh đã gom riêng toàn bộ biến tạm thời vào `struct ExpeditionRunState`, hãy xem việc **Reset mở lượt mới** trở nên an toàn và thanh lịch đến mức nào!

Thay vì viết một hàm `Reset()` nguy hiểm đi gán lẻ tẻ từng dòng:
```cpp
// CÁCH CŨ DỄ SÓT BIẾN: Tháng sau thêm biến mới vào ExpeditionRunState mà quên thêm dòng ở đây là BUG!
void FragileManualReset(ExpeditionRunState& run) {
    run.carriedTheitiGrams = 0;
    run.rewardSettled = false;
    // Ôi thôi! Quên gán run.temporarySporeStacks = 0 rồi!
}
```

Anh chỉ việc **khởi tạo nguyên một đối tượng `ExpeditionRunState{...}` mới tinh trên Stack rồi gán đè (`Move Assignment` tự động theo Rule of Zero — Bài 033!)** vào `run_`:

```cpp
// CHUẨN C++20 HIỆN ĐẠI: Mọi trường không truyền riêng đều tự động về giá trị khởi tạo sạch trong struct!
run_ = ExpeditionRunState{
    runNo,
    ExpeditionPhase::ActiveInDarkness,
    BioHealth{unitTag, spawnMaxHp, spawnMaxShield},
    0,      // carriedTheitiGrams = 0
    0,      // temporarySporeStacks = 0
    false,  // rewardSettled = false
    0       // lastGrantedRewardGrams = 0
};
```

Với phép gán nguyên khối này:
1. Toàn bộ đối tượng `BioHealth` cũ đầy thương tích của lượt trước bị hủy sạch và thay bằng một `BioHealth` mới đầy `100%` máu & khiên.
2. Không một "bóng ma" nào từ lượt cũ có cơ hội sống sót lọt sang lượt mới, trong khi biến `meta_` đứng ở ngăn bên cạnh **không hề bị sứt mẻ dù chỉ 1 bit**!

---

### 04. Luồng Dữ Liệu Một Chiều Trong Suốt Chuyến Đi (*Strict Isolation During Active Run*)

Để vòng lặp game không bao giờ rơi vào trạng thái rối loạn nửa vời, mối quan hệ giữa `MetaState` và `RunState` phải tuân theo **kỷ luật cô lập nghiêm ngặt theo thời điểm**:

```mermaid
flowchart LR
    Meta["ColonyMetaState (Kho vĩnh viễn + Cấp đột biến)"]
    Run["ExpeditionRunState (Duplio hiện tại ngoài bóng tối)"]
    Meta -- "1. Đầu lượt (StartNewExpedition): Đúc MaxHP và MaxShield khởi điểm" --> Run
    Run -- "2. Giữa lượt: Nhặt Theiti, mất máu -> CHỈ sửa RunState (0 chạm Meta!)" --> Run
    Run -- "3. Cuối lượt (ConcludeRun ĐÚNG 1 LẦN): Bàn giao phần thưởng đã chốt" --> Meta
```

- **Tại sao giữa lượt đi khi `Duplio` nhặt được `20g Theiti` ngoài bóng tối, ta TUYỆT ĐỐI KHÔNG cộng thẳng `20g` đó vào `meta_.vaultTheitiGrams`?**
  - Bởi vì `20g` đó vẫn đang nằm **trên lưng `Duplio` giữa vòng vây `Invader`** (`run_.carriedTheitiGrams += 20`), chưa hề về tới kho Hạch Rễ!
  - Nếu giữa chừng `Duplio` tử trận (chỉ thu hồi được `50%` tức `10g`), hoặc người chơi bấm **Hủy bỏ chuyến đi (*Abort Run*)** (thu hồi `0g`), việc giữ riêng trong `run_.carriedTheitiGrams` giúp `meta_.vaultTheitiGrams` luôn phản ánh **100% tài sản thật đã nằm an toàn trong két sắt Hạch Rễ**!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> Trong *Prototype of Devourer*, hãy xếp 4 thông tin sau vào `RunState` hay `MetaState`:
> (a) Số bình acid tạm thời `Duplio` chế được ngoài chiến trường; (b) Bản thiết kế công thức chế bình acid đã nghiên cứu tại Hạch Rễ; (c) Lượng khiên `bioShield` đang còn lại sau khi ăn đạn `Invader`; (d) Cấp nâng cấp `bioShieldTier` giúp tăng khiên tối đa mỗi lần ấp `Duplio`.
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> - Thuộc **`RunState` (*Một lượt tạm thời*)**: **(a)** Số bình acid mang trên người trong chuyến đi và **(c)** Lượng khiên `bioShield` hiện tại đang bị bào mòn ngoài chiến trường.
> - Thuộc **`MetaState` (*Tiến triển lâu dài*)**: **(b)** Công thức chế tạo đã mở khóa vĩnh viễn (lưu bằng Stable ID!) và **(d)** Cấp nâng cấp `bioShieldTier` vĩnh viễn.
> </details>

---

# CHẶNG 2 — PHẦN II. MÁY TRẠNG THÁI KẾT THÚC LƯỢT & GIAO DỊCH PHẦN THƯỞNG CHỈ THỰC HIỆN ĐÚNG MỘT LẦN

### 05. Lỗ Hổng Kinh Tế Khét Tiếng Nhất Trong Game: *Double-Reward Exploit* (*Nhân Đôi Phần Thưởng*)!

Tại sao đề cương Bài 038 nhấn mạnh đích danh yêu cầu: *"giao dịch phần thưởng chỉ thực hiện một lần; thử kết thúc lượt hai lần; kết thúc khi phần thưởng không cộng lặp"*?

Vì trong một game thật (cả Console lẫn Unreal Engine 5), hàm kết thúc lượt **rất thường xuyên vô tình bị kích hoạt 2 lần liên tiếp trong cùng một tích tắc**:
- **Tình huống 1 (Sát thương dồn trong cùng 1 frame):** `Duplio` còn `10 HP` bước vào ổ phục kích bị **2 viên đạn của `Invader` trúng cùng lúc**: viên thứ nhất kéo máu về `0` gọi `OnDuplioDied() -> EndRun()`; viên thứ hai bay tới trước khi màn hình kịp chuyển cảnh lại thấy nhân vật chết nên gọi `EndRun()` thêm phát nữa!
- **Tình huống 2 (Người chơi spam phím / click đúp nút Rút Lui):** Người chơi đứng trên vùng rễ bấm liên thanh phím `Extract` 3 lần trước khi hộp thoại tổng kết hiện lên!

Nếu hàm kết thúc lượt được viết ngây thơ kiểu:
```cpp
// BUG KINH TẾ NGHIÊM TRỌNG: Gọi 2 lần là cộng thưởng 2 lần và tăng khống completedRuns lên 2!
void NaiveEndRunBug(DuplioRunState& run, DevoukaMetaState& meta) {
    meta.vaultTheitiGrams += run.carriedTheitiGrams;
    ++meta.completedRuns;
}
```
thì cứ mỗi lần bấm đúp phím là kho `Theiti` của người chơi nhân đôi `60g -> 120g -> 180g`! Trong thuật ngữ kỹ nghệ phần mềm, một giao dịch dù bị gọi lặp bao nhiêu lần cũng chỉ phát sinh hiệu lực **đúng 1 lần duy nhất ở lần hợp lệ đầu tiên** được gọi là **Idempotent Transaction (*Giao dịch bất biến với phép gọi lặp*)**.

---

### 06. Khóa Giao Dịch Một Chiều Bằng Máy Trạng Thái `ExpeditionPhase` + Chốt `rewardSettled`

Áp dụng kiến thức `enum class` chuyển trạng thái từ **Bài 020**, ta định nghĩa vòng đời một chuyến xuất kích bằng 4 pha rõ ràng:

```mermaid
stateDiagram-v2
    [*] --> IdleAtNest
    IdleAtNest --> ActiveInDarkness : "StartNewExpedition() (Reset sạch RunState)"
    ActiveInDarkness --> ExtractedSafe : "ConcludeRunByExtraction() (+100% Theiti, rewardSettled = true)"
    ActiveInDarkness --> FallenInDarkness : "ConcludeRunByFallen() hoặc HP == 0 (+50% Theiti, rewardSettled = true)"
    ActiveInDarkness --> IdleAtNest : "AbortActiveExpedition() (0 thưởng, hủy lượt)"
    ExtractedSafe --> ActiveInDarkness : "StartNewExpedition() (Mở lượt tiếp theo)"
    FallenInDarkness --> ActiveInDarkness : "StartNewExpedition() (Ấp Duplio đời mới)"
```

Nhìn vào biểu đồ trạng thái trên, anh thấy ngay **3 lớp khóa thép** bảo vệ kho `MetaState`:
1. **Khóa cửa vào:** Chỉ khi đang ở đúng trạng thái **`ActiveInDarkness`** VÀ **`!run_.rewardSettled`** thì hàm kết toán `SettleActiveRunInternal` mới được phép bước qua cổng!
   - Nếu đang ở `IdleAtNest` (chưa bắt đầu lượt nào) mà ai đó gọi kết thúc lượt -> trả về `SettlementStatus::NotInActiveRun` (`CA-02`).
   - Nếu đã ở `ExtractedSafe` hoặc `FallenInDarkness` (hoặc `run_.rewardSettled == true`) mà ai đó gọi kết thúc lượt lần thứ 2, thứ 3 -> trả về ngay **`SettlementStatus::AlreadySettled`**, thoát hàm ở dòng đầu tiên!
2. **Khóa đổi trạng thái tức thì:** Ngay trong lần kết toán hợp lệ đầu tiên, hàm lập tức chuyển `run_.phase` sang `ExtractedSafe` / `FallenInDarkness`, bật chốt **`run_.rewardSettled = true`**, lưu lại con số vừa thưởng vào `run_.lastGrantedRewardGrams` để UI hiển thị bảng tổng kết, và **rút sạch `run_.carriedTheitiGrams = 0`**!
3. **Kết quả:** Kể cả khi `ApplyFieldDamage` kéo máu về `0` đã tự động chốt `FallenInDarkness` một lần, rồi dòng code bên ngoài không để ý lại gọi bồi thêm `ConcludeRunByFallen()` lần nữa (`CA-06` trong Lab 02!), kho tổng `MetaState` vẫn chỉ nhận **đúng 1 lần thưởng duy nhất**, không sai lệch dù chỉ `1` gram!

---

### 07. Luật Nghiệp Vụ Khi Nâng Cấp Tiến Triển Lâu Dài Tại Hạch Rễ (`PurchaseUpgrade` & `UnlockMutation`)

Khi phần thưởng đã nằm an toàn trong `meta_.vaultTheitiGrams`, người chơi dùng lượng `Theiti` đó để nâng cấp vĩnh viễn cho quần thể `Devouka`:
- `PurchaseCarapaceTier()`: Tốn `50g`, tăng `carapaceTier` lên `+1` (tối đa cấp `5`), giúp mọi `Duplio` ở các lượt sau sinh ra có thêm `+25 MaxHP`.
- `PurchaseBioShieldTier()`: Tốn `50g`, tăng `bioShieldTier` lên `+1` (tối đa cấp `5`), giúp mọi `Duplio` ở các lượt sau sinh ra có thêm `+15 MaxShield`.
- `UnlockMutationById(mutationId, cost)`: Dùng **Stable ID** (Bài 036, ví dụ `"MUT-ACID-SPORE"`) mở khóa kỹ năng đột biến vĩnh viễn, chặn sạch trường hợp mua trùng một mã ID hai lần!

**Bất biến pha cực kỳ quan trọng khi mua nâng cấp (`CA-07` trong Lab 02):**
> **CẤM mua nâng cấp `MetaState` khi `run_.phase == ExpeditionPhase::ActiveInDarkness`!**
> Tại sao? Vì `Duplio` đang ở ngoài chiến trường bóng tối cách xa tổ Hạch Rễ; hơn nữa nếu cho sửa `MetaState` giữa chừng sẽ làm lệch thông số giữa `MetaState` với cá thể `Duplio` đang chạy dở! Mọi giao dịch nâng cấp `MetaState` chỉ mở cửa khi đang nghỉ tại tổ (`IdleAtNest`, `ExtractedSafe`, hoặc `FallenInDarkness` trước khi ấp cá thể mới).

---

### 08. Bảng Truy Vết Từng Bước Qua 2 Lượt Xuất Kích (Kiểm Chứng Không Cộng Lặp & Giữ Nâng Cấp)

Hãy lần theo con số cụ thể trong Lab 01 để thấy dòng chảy dữ liệu mượt như đồng hồ Thụy Sĩ:

| Bước hành động | `run.phase` | `run.Hp/Max` | `run.carried` | `meta.vault` | `meta.carapaceTier` | Ghi chú kiểm chứng |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **0. Khởi động game** | `IdleAtNest` | `100/100` | `0g` | `0g` | `Tier 0` | Mới tinh trong RAM |
| **1. Mở Lượt 1 (`StartFreshRun`)** | `ActiveInDarkness` | `100/100` | `0g` | `0g` | `Tier 0` | `Duplio-01` xuất kích |
| **2. Nhặt `60g`, trúng đạn `-55 HP`** | `ActiveInDarkness` | `45/100` | `60g` | **`0g`** | `Tier 0` | `Meta` chưa hề đổi! |
| **3. Rút về an toàn (Lần 1)** | `ExtractedSafe` | `45/100` | `0g` | **`60g`** | `Tier 0` | Chốt `+60g`, `settled=true` |
| **4. Gọi lặp Kết thúc Lượt 1 (Lần 2!)** | `ExtractedSafe` | `45/100` | `0g` | **`60g`** | `Tier 0` | **BỊ CHẶN! `0g` cộng lặp!** |
| **5. Mua `Carapace Tier 1` (`-50g`)** | `ExtractedSafe` | `45/100` | `0g` | **`10g`** | **`Tier 1`** | Mở khóa `+25 MaxHP` vĩnh viễn |
| **6. Mở Lượt 2 (`StartFreshRun`)** | `ActiveInDarkness` | **`125/125`** | **`0g`** | `10g` | **`Tier 1`** | **Reset máu đầy + Hưởng Tier 1!** |
| **7. Nhặt `40g`, Tử trận (`Fallen`)** | `FallenInDarkness` | `0/125` | `0g` | **`30g`** | **`Tier 1`** | Thu hồi `50%` (`+20g`), `10+20=30g` |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Tại sao bên trong hàm kết toán `SettleRunOnce`, ngoài việc đặt `run.rewardSettled = true` và đổi `run.phase`, ta còn chủ động đặt luôn `run.carriedTheitiGrams = 0`?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> - Đó là kỹ thuật **Phòng thủ chiều sâu (*Defense in Depth*)**: lượng `Theiti` tạm trên lưng đã được chuyển giao vào kho tổng `meta.vaultTheitiGrams` rồi, nên túi trên lưng phải về `0` đúng thực tế vật lý (không để cùng một số lượng tinh thể tồn tại đồng thời ở cả 2 nơi, và nếu UI vẽ túi của `Duplio` sau khi bàn giao cũng hiển thị đúng `0g`, còn con số vừa thưởng đã được ghi riêng vào `lastGrantedRewardGrams`!).
> </details>

---

# CHẶNG 3 — PHẦN III. PHÂN BIỆT TRẠNG THÁI TRONG RAM VỚI FILE ĐÃ LƯU & ĐẶT ĐÚNG VỊ TRÍ CHO RESET / LƯU

### 09. Bức Tranh 3 Tầng Bộ Nhớ: `RunState` (RAM) · `MetaState` (RAM) · `SaveFile` (Ổ Đĩa)

Một điểm mù rất phổ biến ở người mới học lập trình game là **nhập nhằng giữa `MetaState` đang nằm trong RAM với File Save nằm trên ổ đĩa**:
- Khi anh gọi `ConcludeRunByExtraction()` hoặc `PurchaseCarapaceTier()`, các biến `meta_.vaultTheitiGrams` và `meta_.carapaceTier` **mới chỉ thay đổi ở trong RAM**! File `devouka_meta.sav` nằm trên ổ cứng SSD **chưa hề tự động thay đổi theo** cho tới khi anh thực sự gọi `SaveMetaToFile(savePath)`!

Hãy nhìn rõ **3 tầng tồn tại** của dữ liệu trong lớp điều phối phiên chơi `DevoukaSessionController`:

```text
┌───────────────────────────────────────────────────────────────────────────────┐
│ TẦNG 1 — ExpeditionRunState run_ (CHỈ TRONG RAM - Ngắn hạn theo từng lượt)    │
│   HP hiện tại, Khiên hiện tại, Túi nhặt tạm carriedTheitiGrams, SporeStacks   │
│   -> Bị xóa & tái tạo tại StartNewExpedition(). KHÔNG BAO GIỜ ghi xuống đĩa!  │
└───────────────────────────────────────┬───────────────────────────────────────┘
                                        │ ConcludeRun() (Chốt đúng 1 lần!)
                                        ▼
┌───────────────────────────────────────────────────────────────────────────────┐
│ TẦNG 2 — ColonyMetaState meta_ (TRONG RAM - Xuyên các lượt của phiên mở game) │
│   vaultTheitiGrams, carapaceTier, bioShieldTier, unlockedMutationIds          │
│   + Cờ theo dõi đồng bộ: bool hasUnsavedMetaChanges_ (Dirty Flag!)            │
└───────────────────────────────────────┬───────────────────────────────────────┘
                                        │ SaveMetaToFile() / LoadMetaFromFile()
                                        ▼
┌───────────────────────────────────────────────────────────────────────────────┐
│ TẦNG 3 — File "devouka_meta.sav" (TRÊN Ổ ĐĨA SSD/HDD - Bền vững qua tắt máy)  │
│   Định dạng phẳng có VERSION 1 (Bài 037), tồn tại vĩnh viễn khi tắt cửa sổ!   │
└───────────────────────────────────────────────────────────────────────────────┘
```

Để luôn biết chắc trạng thái `MetaState` trong RAM đã được lưu xuống đĩa hay chưa, ta đặt một biến cờ kinh điển trong kỹ nghệ phần mềm gọi là **Dirty Flag (`bool hasUnsavedMetaChanges_{false}` — Cờ báo dữ liệu RAM chưa lưu)**:
1. Ngay khi `meta_` trong RAM thay đổi (do **Kết toán cuối lượt** hoặc **Mua nâng cấp / Mở khóa đột biến**), cờ bật lên `hasUnsavedMetaChanges_ = true;`.
2. Ngay khi `SaveMetaToFile(path)` ghi và `flush()` xuống đĩa thành công (`out.good() == true`), cờ hạ xuống `hasUnsavedMetaChanges_ = false;` (RAM và Đĩa đã đồng bộ 100%!).
3. Khi `LoadMetaFromFile(path)` tải dữ liệu từ đĩa lên RAM thành công, dữ liệu RAM vừa khớp y hệt đĩa nên cờ cũng bằng `false`!

---

### 10. Kịch Bản Thực Tế Kiểm Chứng Ranh Giới RAM vs File Đĩa (`CA-12` & `CA-13` Trong Lab 02)

Hãy theo dõi kịch bản thực tế sau để thấy vì sao tách bạch RAM và File đĩa giúp anh kiểm soát hoàn toàn hành vi Save/Load của game:
1. Người chơi xong Lượt 1, mua `Carapace Tier 1`, còn dư `20g` trong kho -> Hệ thống gọi **Checkpoint Save (`SaveMetaToFile`)** -> Dưới ổ đĩa lưu mốc **`{20g, Tier 1}`**, cờ `HasUnsavedMetaChanges() == false`.
2. Người chơi chơi tiếp Lượt 2 kiếm thêm `+90g` -> Trong RAM lúc này `meta_.vaultTheitiGrams` là **`110g`** và `HasUnsavedMetaChanges() == true`.
3. Giả sử ở chế độ *Manual Save* (hoặc trước khi kịp chạm trạm lưu), cửa sổ console bị tắt ngang (mất điện / Alt+F4)!
4. Lần mở chương trình kế tiếp (`sessionB` mới tinh trên RAM) gọi `LoadMetaFromFile`: nó khôi phục chính xác mốc bền vững trên đĩa **`{20g, Tier 1}`** (không bị dính dữ liệu lửng lơ và cũng không bị hỏng file)! Còn nếu thiết kế game muốn **Auto-Save**, anh chỉ cần gọi ngay `SaveMetaToFile` ở cuối bước Kết toán và cuối bước Mua nâng cấp!

---

### 11. Bản Đồ 4 Vị Trí Vàng (*Golden Lifecycle Hooks*): Đặt Reset Ở Đâu, Đặt Lưu Ở Đâu?

Một tiêu chí nghiệm thu trực tiếp của Bài 038 là **"có vị trí rõ cho reset và lưu"**. Tuyệt đối không rải lệnh reset hay lệnh ghi file tùy hứng khắp mặt code! Trong kiến trúc chuẩn của chúng ta (và sẽ bê nguyên sang **Bài 040 — Thành tựu 5**), có đúng **4 vị trí duy nhất**:

1. **Vị trí 1 — Lúc Khởi Động Chương Trình (`Boot / Init`):**
   - Kiểm tra xem đã có file save chưa bằng `LoadMetaFromFile(savePath)`. Nếu có và hợp lệ -> nạp `MetaState` lên RAM; nếu chưa có file lần đầu -> khởi tạo `MetaState` mặc định mới tinh. `RunState` đứng ở `IdleAtNest`.
2. **Vị trí 2 — Lúc Bắt Đầu Một Lượt Xuất Kích Mới (`StartNewExpedition`):**
   - **ĐÂY LÀ VỊ TRÍ DUY NHẤT ĐỂ RESET `RunState`!** Tái tạo nguyên khối `ExpeditionRunState` mới từ chỉ số nâng cấp hiện tại của `MetaState`. Không chạm vào ổ đĩa.
3. **Vị trí 3 — Lúc Chốt Kết Thúc Một Lượt (`ConcludeRunByExtraction` / `ConcludeRunByFallen`):**
   - Kiểm khóa trạng thái 1 lần -> chuyển thưởng từ `RunState` sang `MetaState` trong RAM -> nếu bật chế độ Auto-Save thì **gọi `SaveMetaToFile` ngay sau dòng kết toán thành công này**!
4. **Vị trí 4 — Lúc Hoàn Tất Giao Dịch Nâng Cấp Tại Tổ (`Purchase...` / `UnlockMutation...`) Hoặc Thoát Game Có Lưu:**
   - Trừ `Theiti`, tăng cấp đột biến trong `MetaState` -> gọi **`SaveMetaToFile`** để đóng đinh nâng cấp mới xuống đĩa ngay lập tức! *(Tuyệt đối KHÔNG bao giờ gọi `SaveMetaToFile` ở mỗi bước nhặt đồ hay mỗi lần mất máu giữa lượt đi!).*

---

### 12. Bảng Tổng Hợp Trách Nhiệm Kiến Trúc Của `DevoukaSessionController`

| Thao tác của người chơi / Hệ thống | Cho phép ở pha `ExpeditionPhase` nào? | Sửa `RunState`? | Sửa `MetaState`? | Tác động tới `hasUnsavedMetaChanges_` & Đĩa |
| :--- | :--- | :---: | :---: | :--- |
| **`StartNewExpedition()`** | `IdleAtNest`, `ExtractedSafe`, `FallenInDarkness` *(Cấm khi đang `Active`!)* | **Tái tạo sạch 100%** | Không đổi | Không đổi |
| **`CollectTheitiInField()` / `ApplyFieldDamage()`** | Chỉ khi đang `ActiveInDarkness` | Có *(nếu `HP -> 0` tự kích hoạt kết toán `Fallen` 1 lần)* | Không đổi *(trừ lúc kích hoạt kết toán `Fallen`)* | Chỉ bật `true` nếu xảy ra cái chết chốt lượt |
| **`ConcludeRunByExtraction()` / `Fallen()`** | Chỉ lần đầu từ `ActiveInDarkness` *(Gọi lần 2 trả `AlreadySettled`!)* | Chuyển pha cuối, xóa túi tạm về `0`, `settled = true` | **Cộng thưởng đúng 1 lần**, `++completedRuns` | Bật `hasUnsaved = true` *(Điểm chuẩn để Auto-Save!)* |
| **`PurchaseCarapaceTier()` / `UnlockMutation()`** | Khi ở Tổ *(Cấm khi đang `ActiveInDarkness`!)* | Không đổi | Trừ `vault`, tăng cấp / thêm ID đột biến | Bật `hasUnsaved = true` *(Điểm chuẩn để Auto-Save!)* |
| **`SaveMetaToFile(path)`** | Mọi thời điểm hợp lệ (chỉ ghi `MetaState`) | Không đổi | Không đổi | Ghi đĩa thành công -> hạ `hasUnsaved = false` |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Vì sao file save của hệ thống rogue-lite theo lượt này **CHỈ lưu `ColonyMetaState`** mà tuyệt đối không lưu `CurrentHp = 0` của `ExpeditionRunState` lúc `Duplio` vừa tử trận xuống file?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> - Bởi vì cái chết của cá thể `Duplio` đó chỉ là kết thúc của **một lượt tạm thời (`RunState`)**, phần thưởng thu hồi `50%` đã được kết toán xong xuôi vào `MetaState` rồi! Nếu ngây thơ lưu cả `currentHp = 0` xuống file save và lần mở game sau nạp thẳng `currentHp = 0` lên làm nhân vật hiện tại, người chơi vừa mở game lên sẽ bị phán "0 HP -> Tử trận ngay lập tức!" lặp đi lặp lại không chơi nổi (*Death Loop Save Bug*)! Chỉ lưu `MetaState` và đặt `RunState` về `IdleAtNest` lúc tải file đảm bảo lần mở game sau người chơi luôn đứng khỏe mạnh tại Tổ sẵn sàng ấp `Duplio` mới!
> </details>

---

# CHẶNG 4 — PHẦN IV. TRƯỜNG HỢP BIÊN & 4 BẪY THIẾT KẾ `RunState` / `MetaState` THỰC TẾ TRONG LÀM GAME

Khi ghép các hệ thống Máu, Kho và Lưu File lại thành vòng lặp nhiều lượt chơi, những bug khó chịu nhất không còn là lỗi cú pháp biên dịch nữa mà là **lỗi rò rỉ trạng thái giữa các lượt (*State Bleed*)** và **lỗi giao dịch kinh tế (*Transaction Bugs*)**. Dưới đây là 4 cái bẫy kinh điển nhất mà bộ kiểm thử `16/16 PASS` của chúng ta đã khóa chặt.

---

### 13. Bẫy 1 — Cộng Thẳng Chiến Lợi Phẩm Vào `MetaState` Ngay Giữa Lượt Đi (*Premature Meta Mutation*)

Một số đoạn code do AI sinh vội không tạo biến `carriedTheitiGrams` trong `RunState`, mà mỗi lần `Duplio` nhặt một mảnh tinh thể ngoài bản đồ liền viết thẳng:

```cpp
// BẪY KIẾN TRÚC: Sửa thẳng vào MetaState khi chuyến đi chưa kết thúc!
void BadOnPickupShard(ColonyMetaState& meta, int grams) {
    meta.vaultTheitiGrams += grams;
}
```

**Ba hậu quả dây chuyền không thể cứu vãn:**
1. Nếu `Duplio` nhặt được `100g` rồi dùng `60g` tiêu xài/mua đồ ngay giữa chừng hoặc bị `Invader` bắn hạ (luật yêu cầu mất `50%` số nhặt được trong chuyến này): hệ thống không còn biết trong `vaultTheitiGrams` có bao nhiêu gram là của cũ từ các lượt trước, bao nhiêu gram là mới nhặt ở lượt này để trừ `50%`!
2. Nếu người chơi bấm **Chơi lại lượt / Hủy chuyến đi (`Abort`)**: `100g` nhặt thử đã dính chặt vào kho vĩnh viễn — người chơi chỉ việc vào màn nhặt 1 cục gần cửa rồi bấm Hủy lặp đi lặp lại để "cày tiền vô hạn"!
- **Kỷ luật sắt:** Trong suốt pha `ActiveInDarkness`, **`MetaState` là vùng Bất Khả Xâm Phạm (chỉ-đọc)**! Mọi thu hoạch tạm nằm hoàn toàn trong `RunState` cho tới giây phút chốt giao dịch cuối lượt.

---

### 14. Bẫy 2 — Giao Chiến Chí Mạng Vừa Tự Kết Toán, Màn Hình Game Over Lại Gọi Kết Toán Lần Nữa!

Hãy nhìn ca kiểm thử **`CA-06`** cực kỳ thực tế trong Lab 02 của chúng ta:
1. Bên trong hàm `ApplyFieldDamage(150)`, khi phát hiện `rep.becameFatal == true` (`HP` vừa chạm `0`), hệ thống chủ động gọi `SettleActiveRunInternal(FallenInDarkness, 50)` để chốt ngay `+45g` thu hồi cho Hạch Rễ.
2. Vài dòng sau, tầng giao diện bên ngoài kiểm tra thấy `!duplioHealth.IsAlive()` nên... cẩn thận gọi thêm `session.ConcludeRunByFallen()` một lần nữa!

Nếu anh chỉ chặn bấm đúp trên nút UI mà **không đặt chốt khóa `rewardSettled` + kiểm tra `phase == ActiveInDarkness` ngay bên trong lõi C++ của `SettleActiveRunInternal`**, hai đường gọi hợp lệ kia sẽ cộng `+45g + 45g = +90g` (tử trận mà lại được thưởng bằng rút lui an toàn 100%!) và tăng `completedRuns` lên `2` chỉ sau 1 cái chết!
- **Bài học thiết kế:** Chốt chống cộng lặp **bắt buộc phải nằm ở tầng lõi dữ liệu (`Model / Controller`)**, không bao giờ giao phó cho nút bấm giao diện UI tự canh!

---

### 15. Bẫy 3 — Mở Lượt Mới Đè Lên Lượt Đang Chạy Hoặc Nạp File Save Đè Giữa Lượt Đi!

Hai trường hợp biên rất hay bị bỏ quên nếu không vẽ sơ đồ `ExpeditionPhase` (Mục 06):
1. Đang đi giữa lượt `ActiveInDarkness` (trên lưng đang có `75g`), một lỗi sự kiện vô tình gọi `StartNewExpedition()` lần nữa! Nếu `StartNewExpedition()` không chặn `if (run_.phase == ActiveInDarkness) return false;`, nó sẽ xóa trắng mất chuyến đi đang chơi dở của người chơi mà không có lời cảnh báo nào (`CA-03`)!
2. Đang đi giữa lượt `ActiveInDarkness`, code cho phép gọi `LoadMetaFromFile()` nạp đè `MetaState` khác lên trong khi `RunState` hiện tại lại được đúc từ `MetaState` cũ -> sinh ra trạng thái lai ghép bất hợp lệ! Bởi vậy `LoadMetaFromFile()` cũng phải yêu cầu không có lượt `ActiveInDarkness` nào đang chạy dở (`CA-15`, hoặc bắt buộc người gọi `AbortActiveExpedition()` rõ ràng trước khi tải hồ sơ khác!).

---

### 16. Bẫy 4 — Lưu Cả `RunState` Lúc Vừa Tử Trận (`HP = 0`) Xuống File Save Gây *Soft-Lock Death Loop*!

Nhiều bạn mới làm Save/Load gom cả `RunState` lẫn `MetaState` ghi tuốt xuống một file `save.txt` ngay tại thời điểm nhân vật vừa chết (`currentHp = 0`, `phase = FallenInDarkness`).
Lần sau mở game lên, hàm `Load` đọc y nguyên `currentHp = 0` đắp vào nhân vật, vòng lặp game kiểm tra `if (currentHp <= 0) ShowGameOverAndSave();` -> **vừa mở game lên 0.1 giây đã hiện màn hình Chết, chưa kịp bấm gì đã lưu đè rồi kẹt vĩnh viễn ở màn hình Game Over**, buộc người chơi phải xóa file save chơi lại từ con số 0!
- **Cách khóa chặt trong Lab 02:** File Save bền vững chỉ lưu **`ColonyMetaState`**, và ngay cuối hàm `LoadMetaFromFile`, ta luôn tái tạo `run_ = ExpeditionRunState{};` đưa phiên chơi về trạng thái sạch sẽ tại tổ **`IdleAtNest`**!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> Nếu người chơi đang ở giữa chuyến đi (`ActiveInDarkness`, đã nhặt `50g` trên lưng) mà quyết định bấm nút **"Bỏ cuộc quay về Menu (`AbortActiveExpedition`)"**, hỏi:
> 1. `meta_.vaultTheitiGrams` và `meta_.completedRuns` thay đổi thế nào?
> 2. Cờ `HasUnsavedMetaChanges()` có bị bật lên `true` không?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> 1. **Cả hai đều KHÔNG ĐỔI (`+0g`, `+0` lượt hoàn thành)!** Vì hủy bỏ giữa chừng không phải là kết toán hoàn thành lượt; chỉ có `run_` được đưa sạch về `IdleAtNest`.
> 2. **`HasUnsavedMetaChanges()` KHÔNG bật lên `true`** (giữ nguyên trạng thái trước đó) vì `MetaState` không hề có bất kỳ thay đổi nào cần ghi xuống ổ đĩa!
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB: MÔ PHỎNG 2 LƯỢT XUẤT KÍCH & BỘ ĐIỀU PHỐI PHIÊN CHƠI `DevoukaSessionController` (16/16 PASS)

Toàn bộ mã nguồn của cả 2 bài Lab dưới đây là **100% Standard C++20 thuần túy**, đầy đủ từng dòng không lược bỏ, biên dịch sạch tuyệt đối với `-std=c++20 -Wall -Wextra -Wpedantic -Werror` và chạy kiểm chứng đầu ra đồng nhất trên cả **3 chế độ**: **Debug (`-g`)**, **Release (`-O2 -DNDEBUG`)**, và **ASan + UBSan + LSan (`-fsanitize=address,undefined -D_GLIBCXX_ASSERTIONS`)**!

---

### 17. Lab 01 (1 File Độc Lập): Hai Lượt Xuất Kích Liên Tiếp — Chặn Cộng Lặp Thưởng Khi Gọi Đúp & Giữ Nâng Cấp Qua Lượt Mới

#### Mã nguồn hoàn chỉnh: `poa38_lab1_run_vs_meta_and_double_end_guard.cpp`

```cpp
// poa38_lab1_run_vs_meta_and_double_end_guard.cpp
// Lab 01 - Bai 038: Phan tach RunState (1 luot tam) vs MetaState (tien trien vinh vien),
// chot khoa giao dich ket thuc luot DUNG 1 LAN (chong cong lap thuong), va giu nang cap qua luot moi!
#include <algorithm>
#include <iostream>
#include <string>

enum class RunPhase {
    IdleAtNest = 0,
    ActiveInDarkness,
    ExtractedSafe,
    FallenInDarkness
};

// 1. TIEN TRIEN LAU DAI (MetaState): Song xuyen qua cac luot va duoc luu xuong File Save!
struct DevoukaMetaState {
    int vaultTheitiGrams{0};
    int carapaceUpgradeTier{0}; // Moi tier +25 MaxHP vinh vien cho cac Duplio doi sau
    int completedRuns{0};
};

// 2. DU LIEU MOT LUOT (RunState): Chi song trong RAM cua 1 chuyen di, Reset sach o dau moi luot!
struct DuplioRunState {
    int runNumber{0};
    RunPhase phase{RunPhase::IdleAtNest};
    int maxHp{100};
    int currentHp{100};
    int carriedTheitiGrams{0};
    bool rewardSettled{false};
};

// Tao moi nguyen 1 RunState sach tinh tu thong so nang cap cua MetaState (khong so sot bien cu!):
DuplioRunState StartFreshRun(int nextRunNumber, const DevoukaMetaState& meta) {
    const int calculatedMaxHp{100 + (meta.carapaceUpgradeTier * 25)};
    return DuplioRunState{
        nextRunNumber,
        RunPhase::ActiveInDarkness,
        calculatedMaxHp,
        calculatedMaxHp,
        0,
        false};
}

// Giao dich ket toan phan thuong CUOI LUOT: Dam bao CHI CHAY DUNG 1 LAN DUY NHAT!
bool SettleRunOnce(DuplioRunState& run, DevoukaMetaState& meta, bool extractedSafely) {
    // CHOT KHOA BAT BIEN: Neu luot khong o pha Active hoac da ket toan roi -> TU CHOI NGAY!
    if (run.phase != RunPhase::ActiveInDarkness || run.rewardSettled) {
        return false;
    }

    const int rewardGrams{
        extractedSafely ? run.carriedTheitiGrams : (run.carriedTheitiGrams / 2)};

    meta.vaultTheitiGrams += rewardGrams;
    ++meta.completedRuns;

    run.phase = extractedSafely ? RunPhase::ExtractedSafe : RunPhase::FallenInDarkness;
    run.rewardSettled = true;
    run.carriedTheitiGrams = 0; // Da ban giao xong ve kho tong!
    return true;
}

bool BuyCarapaceUpgradeAtNest(const DuplioRunState& run, DevoukaMetaState& meta, int costGrams) {
    // Chi duoc nang cap tai to khi KHONG dang di giua luot ActiveInDarkness!
    if (run.phase == RunPhase::ActiveInDarkness || costGrams <= 0) {
        return false;
    }
    if (meta.vaultTheitiGrams < costGrams || meta.carapaceUpgradeTier >= 5) {
        return false;
    }
    meta.vaultTheitiGrams -= costGrams;
    ++meta.carapaceUpgradeTier;
    return true;
}

int main() {
    DevoukaMetaState meta{};
    DuplioRunState currentRun{};

    std::cout << "=== LUOT 1: Duplio-01 xuat kich, rut ve an toan & thu ket thuc luot 2 LAN ===\n";
    currentRun = StartFreshRun(1, meta);
    currentRun.carriedTheitiGrams += 60;
    currentRun.currentHp = std::max(0, currentRun.currentHp - 55); // Con 45/100 HP
    std::cout << "  Giua Luot 1: HP=" << currentRun.currentHp << "/" << currentRun.maxHp
              << ", Tui tam=" << currentRun.carriedTheitiGrams
              << "g | Kho vinh vien Meta=" << meta.vaultTheitiGrams << "g\n";

    const bool firstSettle{SettleRunOnce(currentRun, meta, true)};
    // Co tinh goi ket thuc luot LAN THU 2 (mo phong bam dup phim / goi lap su kien!):
    const bool duplicateSettle{SettleRunOnce(currentRun, meta, true)};
    std::cout << "  Ket toan lan 1: " << (firstSettle ? "THANH CONG (+60g)" : "THAT BAI")
              << " | Ket toan lap lan 2: "
              << (duplicateSettle ? "BI LOI CONG LAP!" : "BI CHAN AN TOAN (0g cong lap!)") << "\n";
    std::cout << "  Sau Luot 1: Meta.vault=" << meta.vaultTheitiGrams
              << "g, Meta.completedRuns=" << meta.completedRuns << "\n";

    // Mua nang cap Carapace Tier 1 ton 50g tai Hach Re:
    const bool upgraded{BuyCarapaceUpgradeAtNest(currentRun, meta, 50)};
    std::cout << "  Mua Carapace Tier 1 (-50g): " << (upgraded ? "THANH CONG" : "THAT BAI")
              << " -> Meta.tier=" << meta.carapaceUpgradeTier
              << ", Meta.vault con=" << meta.vaultTheitiGrams << "g\n";

    std::cout << "\n=== LUOT 2: Reset RunState sach tinh & kiem tra Nang cap duoc giu lai! ===\n";
    currentRun = StartFreshRun(2, meta);
    std::cout << "  Dau Luot 2: HP duoc khoi tao day = " << currentRun.currentHp << "/"
              << currentRun.maxHp << " (+25 MaxHP tu Tier 1!), Tui tam = "
              << currentRun.carriedTheitiGrams << "g\n";

    // Luot 2 nhat 40g nhung tu tran ngoai bong toi -> mang re thu hoi 50% (+20g):
    currentRun.carriedTheitiGrams += 40;
    currentRun.currentHp = 0;
    SettleRunOnce(currentRun, meta, false);
    std::cout << "  Luot 2 tu tran (thu hoi 50% cua 40g = +20g) -> Meta.vault tong = "
              << meta.vaultTheitiGrams << "g, completedRuns = " << meta.completedRuns << "\n";
    return 0;
}
```

---

### 18. Lệnh Biên Dịch & Kết Quả Thực Thi Đã Kiểm Chứng Của Lab 01

#### Lệnh biên dịch & chạy

```bash
# Trên Linux / macOS (GCC hoặc Clang):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 \
    poa38_lab1_run_vs_meta_and_double_end_guard.cpp -o poa38_lab1
./poa38_lab1

# Trên Windows (Visual Studio 2022 Developer Command Prompt):
cl /EHsc /std:c++20 /W4 /WX poa38_lab1_run_vs_meta_and_double_end_guard.cpp
poa38_lab1.exe
```

#### Kết quả chạy thực tế (đồng nhất 100% trên Debug, Release & ASan+LSan)

```text
=== LUOT 1: Duplio-01 xuat kich, rut ve an toan & thu ket thuc luot 2 LAN ===
  Giua Luot 1: HP=45/100, Tui tam=60g | Kho vinh vien Meta=0g
  Ket toan lan 1: THANH CONG (+60g) | Ket toan lap lan 2: BI CHAN AN TOAN (0g cong lap!)
  Sau Luot 1: Meta.vault=60g, Meta.completedRuns=1
  Mua Carapace Tier 1 (-50g): THANH CONG -> Meta.tier=1, Meta.vault con=10g

=== LUOT 2: Reset RunState sach tinh & kiem tra Nang cap duoc giu lai! ===
  Dau Luot 2: HP duoc khoi tao day = 125/125 (+25 MaxHP tu Tier 1!), Tui tam = 0g
  Luot 2 tu tran (thu hoi 50% cua 40g = +20g) -> Meta.vault tong = 30g, completedRuns = 2
```

---

### 19. Lab 02 (Project 5 File Chuẩn Công Nghiệp): Bộ Điều Phối Phiên Chơi `DevoukaSessionController` Tích Hợp `BioHealth`, Stable ID & File Save

Ở Lab 02, ta lắp ghép toàn bộ kiến thức từ Bài 020, 026, 027, 036, 037 và 038 thành bộ điều phối phiên chơi `DevoukaSessionController` hoàn chỉnh (chính là lõi Engine nhỏ cho **Bài 040 — Thành tựu 5** sắp tới!):

```mermaid
classDiagram
    class ColonyMetaState {
        +string colonyId
        +int vaultTheitiGrams
        +int carapaceTier
        +int bioShieldTier
        +int completedRuns
        +vector~string~ unlockedMutationIds
    }
    class ExpeditionRunState {
        +int runIndex
        +ExpeditionPhase phase
        +BioHealth duplioHealth
        +int carriedTheitiGrams
        +int temporarySporeStacks
        +bool rewardSettled
        +int lastGrantedRewardGrams
    }
    class DevoukaSessionController {
        -ColonyMetaState meta_
        -ExpeditionRunState run_
        -int nextRunCounter_
        -bool hasUnsavedMetaChanges_
        +StartNewExpedition() bool
        +CollectTheitiInField(grams) bool
        +ApplyFieldDamage(rawDamage) DamageReport
        +ConcludeRunByExtraction() SettlementStatus
        +ConcludeRunByFallen() SettlementStatus
        +AbortActiveExpedition() bool
        +PurchaseCarapaceTier() bool
        +PurchaseBioShieldTier() bool
        +UnlockMutationById(id, cost) bool
        +HasUnsavedMetaChanges() bool
        +SaveMetaToFile(filePath) bool
        +LoadMetaFromFile(filePath) bool
    }
    DevoukaSessionController *-- ColonyMetaState : "meta_ (Persistent Progression)"
    DevoukaSessionController *-- ExpeditionRunState : "run_ (Single-Run Ephemeral)"
    ExpeditionRunState *-- BioHealth : "duplioHealth (Reset per Run)"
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

#### File 3/5: `expedition_session.h`

```cpp
#pragma once

#include <string>
#include <vector>

#include "bio_health.h"

enum class ExpeditionPhase {
    IdleAtNest = 0,
    ActiveInDarkness,
    ExtractedSafe,
    FallenInDarkness
};

enum class SettlementStatus {
    SettledOk = 0,
    NotInActiveRun,
    AlreadySettled
};

// ============================================================================
// 1. META STATE (Tien trien vinh vien cua Quan the Devouka - Duoc luu xuong File!)
// ============================================================================
struct ColonyMetaState {
    std::string colonyId{"COLONY-ROOT-01"};
    int vaultTheitiGrams{0};
    int carapaceTier{0};        // Moi tier: +25 MaxHP khoi diem (toi da tier 5)
    int bioShieldTier{0};       // Moi tier: +15 MaxShield khoi diem (toi da tier 5)
    int completedRuns{0};
    std::vector<std::string> unlockedMutationIds{};
};

// ============================================================================
// 2. RUN STATE (Trang thai tam cua 1 chuyen xuat kich - CHI song trong RAM!)
// ============================================================================
struct ExpeditionRunState {
    int runIndex{0};
    ExpeditionPhase phase{ExpeditionPhase::IdleAtNest};
    BioHealth duplioHealth{"DUP-Idle", 100, 0};
    int carriedTheitiGrams{0};
    int temporarySporeStacks{0};
    bool rewardSettled{false};
    int lastGrantedRewardGrams{0};
};

// ============================================================================
// 3. BO DIEU PHOI PHIEN CHOI (DevoukaSessionController)
//    Tach ro:
//    - RunState trong RAM (StartNewRun -> Reset sach)
//    - MetaState trong RAM (co co hasUnsavedMetaChanges_ phan biet voi File!)
//    - Luu / Tai MetaState xuong File co VERSION 1 (khong bao gio luu RunState do dang!)
// ============================================================================
class DevoukaSessionController {
public:
    static constexpr int kSaveFormatVersion{1};
    static constexpr int kBaseDuplioHp{100};
    static constexpr int kHpPerCarapaceTier{25};
    static constexpr int kBaseDuplioShield{10};
    static constexpr int kShieldPerUpgradeTier{15};
    static constexpr int kMaxUpgradeTier{5};
    static constexpr int kUpgradeCostPerTierGrams{50};

    explicit DevoukaSessionController(const std::string& colonyId);

    // Vi tri 1 - RESET & MO LUOT MOI: Chi cho phep khi khong co luot Active dang do dang!
    bool StartNewExpedition();

    // Cac hanh dong TAM THOI trong 1 luot (chi sua RunState, 0 anh huong MetaState!):
    bool CollectTheitiInField(int grams);
    bool GainTemporarySporeStack(int stacks);
    // Neu Duplio trung sat thuong chi mang (HP == 0), tu dong ket toan Fallen DUNG 1 LAN!
    DamageReport ApplyFieldDamage(int rawDamage);

    // Vi tri 2 - KET THUC LUOT & GIAO DICH PHAN THUONG DUNG 1 LAN:
    // - ExtractedSafe: +100% carriedTheitiGrams vao MetaState
    // - FallenInDarkness: +50% carriedTheitiGrams (mang re bao toan 1 nua!)
    SettlementStatus ConcludeRunByExtraction();
    SettlementStatus ConcludeRunByFallen();

    // Huy ngang chuyen di (Abort): Reset ve IdleAtNest, 0 thuong, 0 tang completedRuns!
    bool AbortActiveExpedition();

    // Nang cap tien trien lau dai tai Hach Re (chi cho phep khi KHONG o pha ActiveInDarkness!):
    bool PurchaseCarapaceTier();
    bool PurchaseBioShieldTier();
    bool UnlockMutationById(const std::string& mutationId, int costGrams);
    bool HasUnlockedMutation(const std::string& mutationId) const;

    // Vi tri 3 - RANH GIOI RAM VS FILE SAVE TREN O DIA:
    // HasUnsavedMetaChanges() == true khi MetaState trong RAM da doi nhung chua SaveMetaToFile()!
    bool HasUnsavedMetaChanges() const;
    bool SaveMetaToFile(const std::string& filePath);
    bool LoadMetaFromFile(const std::string& filePath);

    const ExpeditionRunState& CurrentRun() const;
    const ColonyMetaState& Meta() const;

private:
    SettlementStatus SettleActiveRunInternal(ExpeditionPhase terminalPhase, int retentionPercent);

    ColonyMetaState meta_{};
    ExpeditionRunState run_{};
    int nextRunCounter_{1};
    bool hasUnsavedMetaChanges_{false};
};
```

#### File 4/5: `expedition_session.cpp`

```cpp
#include "expedition_session.h"

#include <algorithm>
#include <cctype>
#include <fstream>
#include <sstream>
#include <utility>

namespace {

void TrimLine(std::string& s) {
    while (!s.empty() && (s.back() == '\r' || s.back() == ' ' || s.back() == '\t')) {
        s.pop_back();
    }
    std::size_t start{0};
    while (start < s.size() && (s[start] == ' ' || s[start] == '\t')) {
        ++start;
    }
    if (start > 0) {
        s.erase(0, start);
    }
}

bool HasWhitespace(const std::string& s) {
    for (unsigned char c : s) {
        if (std::isspace(c) != 0) {
            return true;
        }
    }
    return false;
}

bool ParseStrictInt(const std::string& token, int& outVal) {
    if (token.empty()) {
        return false;
    }
    std::istringstream iss{token};
    int v{0};
    char extra{'\0'};
    if (!(iss >> v) || (iss >> extra)) {
        return false;
    }
    outVal = v;
    return true;
}

bool ReadExactSingleValue(std::istringstream& ls, std::string& outToken) {
    std::string tok{};
    std::string extra{};
    if (!(ls >> tok) || (ls >> extra)) {
        return false;
    }
    outToken = std::move(tok);
    return true;
}

}  // namespace

DevoukaSessionController::DevoukaSessionController(const std::string& colonyId) {
    meta_.colonyId = (colonyId.empty() || HasWhitespace(colonyId))
        ? std::string{"COLONY-ROOT-01"}
        : colonyId;
}

bool DevoukaSessionController::StartNewExpedition() {
    if (run_.phase == ExpeditionPhase::ActiveInDarkness) {
        return false; // Phai ket thuc hoac huy luot hien tai truoc khi mo luot moi!
    }

    const int runNo{nextRunCounter_++};
    const int spawnMaxHp{kBaseDuplioHp + (meta_.carapaceTier * kHpPerCarapaceTier)};
    const int spawnMaxShield{kBaseDuplioShield + (meta_.bioShieldTier * kShieldPerUpgradeTier)};
    const std::string unitTag{"DUP-Run-" + std::to_string(runNo)};

    // TAI TAO NGUYEN DOI TUONG RunState MOI -> Reset sach 100% moi bien tam cua luot cu!
    run_ = ExpeditionRunState{
        runNo,
        ExpeditionPhase::ActiveInDarkness,
        BioHealth{unitTag, spawnMaxHp, spawnMaxShield},
        0,
        0,
        false,
        0};
    return true;
}

bool DevoukaSessionController::CollectTheitiInField(int grams) {
    if (run_.phase != ExpeditionPhase::ActiveInDarkness || grams <= 0) {
        return false;
    }
    run_.carriedTheitiGrams += grams;
    return true;
}

bool DevoukaSessionController::GainTemporarySporeStack(int stacks) {
    if (run_.phase != ExpeditionPhase::ActiveInDarkness || stacks <= 0) {
        return false;
    }
    run_.temporarySporeStacks += stacks;
    return true;
}

DamageReport DevoukaSessionController::ApplyFieldDamage(int rawDamage) {
    if (run_.phase != ExpeditionPhase::ActiveInDarkness || rawDamage <= 0) {
        return DamageReport{false, 0, 0, false};
    }
    const DamageReport rep{run_.duplioHealth.ApplyDamage(rawDamage)};
    if (rep.becameFatal) {
        // Duplio tu tran -> Tu dong ket toan Fallen 1 lan duy nhat!
        SettleActiveRunInternal(ExpeditionPhase::FallenInDarkness, 50);
    }
    return rep;
}

SettlementStatus DevoukaSessionController::ConcludeRunByExtraction() {
    return SettleActiveRunInternal(ExpeditionPhase::ExtractedSafe, 100);
}

SettlementStatus DevoukaSessionController::ConcludeRunByFallen() {
    return SettleActiveRunInternal(ExpeditionPhase::FallenInDarkness, 50);
}

SettlementStatus DevoukaSessionController::SettleActiveRunInternal(
    ExpeditionPhase terminalPhase,
    int retentionPercent) {
    if (run_.rewardSettled
        || run_.phase == ExpeditionPhase::ExtractedSafe
        || run_.phase == ExpeditionPhase::FallenInDarkness) {
        return SettlementStatus::AlreadySettled;
    }
    if (run_.phase != ExpeditionPhase::ActiveInDarkness) {
        return SettlementStatus::NotInActiveRun;
    }

    const int granted{(run_.carriedTheitiGrams * retentionPercent) / 100};
    meta_.vaultTheitiGrams += granted;
    ++meta_.completedRuns;
    hasUnsavedMetaChanges_ = true;

    run_.phase = terminalPhase;
    run_.rewardSettled = true;
    run_.lastGrantedRewardGrams = granted;
    run_.carriedTheitiGrams = 0;
    run_.temporarySporeStacks = 0;
    return SettlementStatus::SettledOk;
}

bool DevoukaSessionController::AbortActiveExpedition() {
    if (run_.phase != ExpeditionPhase::ActiveInDarkness) {
        return false;
    }
    // Huy ngang: Khong cong thuong, khong tang completedRuns, dua ve IdleAtNest sach se!
    run_ = ExpeditionRunState{};
    return true;
}

bool DevoukaSessionController::PurchaseCarapaceTier() {
    if (run_.phase == ExpeditionPhase::ActiveInDarkness) {
        return false;
    }
    if (meta_.carapaceTier >= kMaxUpgradeTier
        || meta_.vaultTheitiGrams < kUpgradeCostPerTierGrams) {
        return false;
    }
    meta_.vaultTheitiGrams -= kUpgradeCostPerTierGrams;
    ++meta_.carapaceTier;
    hasUnsavedMetaChanges_ = true;
    return true;
}

bool DevoukaSessionController::PurchaseBioShieldTier() {
    if (run_.phase == ExpeditionPhase::ActiveInDarkness) {
        return false;
    }
    if (meta_.bioShieldTier >= kMaxUpgradeTier
        || meta_.vaultTheitiGrams < kUpgradeCostPerTierGrams) {
        return false;
    }
    meta_.vaultTheitiGrams -= kUpgradeCostPerTierGrams;
    ++meta_.bioShieldTier;
    hasUnsavedMetaChanges_ = true;
    return true;
}

bool DevoukaSessionController::UnlockMutationById(const std::string& mutationId, int costGrams) {
    if (run_.phase == ExpeditionPhase::ActiveInDarkness) {
        return false;
    }
    if (mutationId.empty() || HasWhitespace(mutationId) || costGrams < 0) {
        return false;
    }
    if (HasUnlockedMutation(mutationId) || meta_.vaultTheitiGrams < costGrams) {
        return false;
    }
    meta_.vaultTheitiGrams -= costGrams;
    meta_.unlockedMutationIds.push_back(mutationId);
    hasUnsavedMetaChanges_ = true;
    return true;
}

bool DevoukaSessionController::HasUnlockedMutation(const std::string& mutationId) const {
    return std::find(
               meta_.unlockedMutationIds.begin(),
               meta_.unlockedMutationIds.end(),
               mutationId)
        != meta_.unlockedMutationIds.end();
}

bool DevoukaSessionController::HasUnsavedMetaChanges() const {
    return hasUnsavedMetaChanges_;
}

bool DevoukaSessionController::SaveMetaToFile(const std::string& filePath) {
    // CHI luu MetaState (tien trien lau dai), TUYET DOI khong luu RunState tam thoi!
    std::ofstream out{filePath, std::ios::trunc};
    if (!out.is_open()) {
        return false;
    }

    out << "# Devouka Persistent MetaState\n";
    out << "VERSION " << kSaveFormatVersion << "\n";
    out << "COLONY_ID " << meta_.colonyId << "\n";
    out << "VAULT_THEITI_GRAMS " << meta_.vaultTheitiGrams << "\n";
    out << "CARAPACE_TIER " << meta_.carapaceTier << "\n";
    out << "BIOSHIELD_TIER " << meta_.bioShieldTier << "\n";
    out << "COMPLETED_RUNS " << meta_.completedRuns << "\n";
    for (const auto& mutId : meta_.unlockedMutationIds) {
        out << "UNLOCKED_MUTATION " << mutId << "\n";
    }

    out.flush();
    if (!out.good()) {
        return false;
    }
    hasUnsavedMetaChanges_ = false; // RAM va File tren dia da DONG BO!
    return true;
}

bool DevoukaSessionController::LoadMetaFromFile(const std::string& filePath) {
    // Khong cho phep nap de MetaState khi dang di giua 1 luot Active!
    if (run_.phase == ExpeditionPhase::ActiveInDarkness) {
        return false;
    }

    std::ifstream in{filePath};
    if (!in.is_open()) {
        return false;
    }

    ColonyMetaState staging{};
    bool seenVersion{false};
    bool seenColony{false};
    bool seenVault{false};
    bool seenCarapace{false};
    bool seenShield{false};
    bool seenRuns{false};

    std::string line{};
    while (std::getline(in, line)) {
        TrimLine(line);
        if (line.empty() || line[0] == '#') {
            continue;
        }
        std::istringstream ls{line};
        std::string key{};
        if (!(ls >> key)) {
            continue;
        }

        if (!seenVersion) {
            std::string verTok{};
            int ver{0};
            if (key != "VERSION"
                || !ReadExactSingleValue(ls, verTok)
                || !ParseStrictInt(verTok, ver)
                || ver != kSaveFormatVersion) {
                return false;
            }
            seenVersion = true;
            continue;
        }

        std::string valTok{};
        if (!ReadExactSingleValue(ls, valTok)) {
            return false;
        }

        if (key == "COLONY_ID" && !seenColony && !valTok.empty()) {
            staging.colonyId = valTok;
            seenColony = true;
        } else if (key == "VAULT_THEITI_GRAMS" && !seenVault) {
            if (!ParseStrictInt(valTok, staging.vaultTheitiGrams)
                || staging.vaultTheitiGrams < 0 || staging.vaultTheitiGrams > 100000) {
                return false;
            }
            seenVault = true;
        } else if (key == "CARAPACE_TIER" && !seenCarapace) {
            if (!ParseStrictInt(valTok, staging.carapaceTier)
                || staging.carapaceTier < 0 || staging.carapaceTier > kMaxUpgradeTier) {
                return false;
            }
            seenCarapace = true;
        } else if (key == "BIOSHIELD_TIER" && !seenShield) {
            if (!ParseStrictInt(valTok, staging.bioShieldTier)
                || staging.bioShieldTier < 0 || staging.bioShieldTier > kMaxUpgradeTier) {
                return false;
            }
            seenShield = true;
        } else if (key == "COMPLETED_RUNS" && !seenRuns) {
            if (!ParseStrictInt(valTok, staging.completedRuns)
                || staging.completedRuns < 0 || staging.completedRuns > 100000) {
                return false;
            }
            seenRuns = true;
        } else if (key == "UNLOCKED_MUTATION") {
            if (std::find(staging.unlockedMutationIds.begin(), staging.unlockedMutationIds.end(), valTok)
                == staging.unlockedMutationIds.end()) {
                staging.unlockedMutationIds.push_back(valTok);
            }
        } else {
            return false;
        }
    }

    if (in.bad() || !seenVersion || !seenColony || !seenVault
        || !seenCarapace || !seenShield || !seenRuns) {
        return false;
    }

    meta_ = std::move(staging);
    run_ = ExpeditionRunState{}; // Reset RunState ve IdleAtNest sach se sau khi nap ho so!
    nextRunCounter_ = meta_.completedRuns + 1;
    hasUnsavedMetaChanges_ = false;
    return true;
}

const ExpeditionRunState& DevoukaSessionController::CurrentRun() const {
    return run_;
}

const ColonyMetaState& DevoukaSessionController::Meta() const {
    return meta_;
}
```

#### File 5/5: `run_meta_test_suite.cpp`

```cpp
#include "bio_health.h"
#include "expedition_session.h"

#include <cstdio>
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
    std::cout << "=== POA38 LAB 02: BO KIEM THU 16 CA RUNSTATE, METASTATE & ONE-TIME SETTLEMENT ===\n";
    TestSummary summary{};
    const std::string savePath{"poa38_meta_session.sav"};

    // CA-01: Khoi tao phien moi sach se o pha IdleAtNest, chua co thay doi RAM chua luu
    {
        DevoukaSessionController session{"COLONY-ALPHA"};
        VerifyCase(
            summary,
            "CA-01",
            "Khoi tao DevoukaSessionController o IdleAtNest, vault=0g, HasUnsavedMetaChanges=false",
            session.CurrentRun().phase == ExpeditionPhase::IdleAtNest
                && session.Meta().vaultTheitiGrams == 0
                && !session.HasUnsavedMetaChanges());
    }

    // CA-02: Khi chua StartNewExpedition, goi ConcludeRun tra NotInActiveRun va khong tang completedRuns
    {
        DevoukaSessionController session{"COLONY-IDLE"};
        const SettlementStatus st{session.ConcludeRunByExtraction()};
        VerifyCase(
            summary,
            "CA-02",
            "Ket thuc luot khi chua StartNewExpedition tra NotInActiveRun, completedRuns van = 0",
            st == SettlementStatus::NotInActiveRun && session.Meta().completedRuns == 0);
    }

    // CA-03: Trong khi dang di giua luot (ActiveInDarkness), nhat Theiti CHI tang RunState, MetaState = 0!
    {
        DevoukaSessionController session{"COLONY-ISOLATION"};
        const bool started{session.StartNewExpedition()};
        const bool preventDoubleStart{session.StartNewExpedition()}; // Dang Active cam Start de!
        session.CollectTheitiInField(75);
        session.GainTemporarySporeStack(3);

        VerifyCase(
            summary,
            "CA-03",
            "Giua luot Active: Run.carried=75g & stacks=3 nhung Meta.vault van = 0g; chan Start de!",
            started && !preventDoubleStart
                && session.CurrentRun().carriedTheitiGrams == 75
                && session.CurrentRun().temporarySporeStacks == 3
                && session.Meta().vaultTheitiGrams == 0);
    }

    // CA-04: ConcludeRunByExtraction chuyen 100% Theiti sang MetaState va bat co HasUnsavedMetaChanges
    {
        DevoukaSessionController session{"COLONY-EXTRACT"};
        session.StartNewExpedition();
        session.CollectTheitiInField(80);
        const SettlementStatus st{session.ConcludeRunByExtraction()};

        VerifyCase(
            summary,
            "CA-04",
            "ConcludeRunByExtraction cong +80g vao Meta.vault, completedRuns=1, HasUnsavedMetaChanges=true",
            st == SettlementStatus::SettledOk
                && session.Meta().vaultTheitiGrams == 80
                && session.Meta().completedRuns == 1
                && session.CurrentRun().carriedTheitiGrams == 0
                && session.HasUnsavedMetaChanges());
    }

    // CA-05: GOI KET THUC LUOT HAI LAN LIEN TIEP -> Lan 2 tra AlreadySettled, 0g cong lap!
    {
        DevoukaSessionController session{"COLONY-IDEMPOTENT"};
        session.StartNewExpedition();
        session.CollectTheitiInField(60);

        const SettlementStatus first{session.ConcludeRunByExtraction()};
        const SettlementStatus secondExtract{session.ConcludeRunByExtraction()};
        const SettlementStatus thirdFallen{session.ConcludeRunByFallen()};

        VerifyCase(
            summary,
            "CA-05",
            "Goi ket thuc luot 3 lan lien tiep: chi lan 1 cong +60g, lan 2 & 3 tra AlreadySettled (0g lap!)",
            first == SettlementStatus::SettledOk
                && secondExtract == SettlementStatus::AlreadySettled
                && thirdFallen == SettlementStatus::AlreadySettled
                && session.Meta().vaultTheitiGrams == 60
                && session.Meta().completedRuns == 1);
    }

    // CA-06: Duplio trung don chi mang (0 HP) tu dong ket toan Fallen 50%; goi Conclude them lan nua khong cong lap!
    {
        DevoukaSessionController session{"COLONY-FATAL"};
        session.StartNewExpedition(); // 100 HP + 10 Shield = 110 tong suc chiu dung
        session.CollectTheitiInField(90);

        const DamageReport fatalRep{session.ApplyFieldDamage(150)}; // Chet ngay!
        const SettlementStatus afterDeathCall{session.ConcludeRunByFallen()}; // Goi thua lan 2!

        VerifyCase(
            summary,
            "CA-06",
            "Sat thuong chi mang tu dong ket toan Fallen 50% (+45g); goi ConcludeRunByFallen sau do bi chan",
            fatalRep.becameFatal
                && session.CurrentRun().phase == ExpeditionPhase::FallenInDarkness
                && afterDeathCall == SettlementStatus::AlreadySettled
                && session.Meta().vaultTheitiGrams == 45
                && session.Meta().completedRuns == 1);
    }

    // CA-07: Cam mua nang cap MetaState khi dang di giua luot ActiveInDarkness!
    {
        DevoukaSessionController session{"COLONY-NO-MIDRUN-SHOP"};
        session.StartNewExpedition();
        session.CollectTheitiInField(100);
        session.ConcludeRunByExtraction(); // Co 100g trong Meta.vault

        session.StartNewExpedition(); // Mo luot 2 -> dang ActiveInDarkness!
        const bool illegalBuyMidRun{session.PurchaseCarapaceTier()};
        VerifyCase(
            summary,
            "CA-07",
            "Cam mua nang cap Carapace khi Duplio dang o ngoai bong toi (ActiveInDarkness)",
            !illegalBuyMidRun
                && session.Meta().carapaceTier == 0
                && session.Meta().vaultTheitiGrams == 100);
    }

    // CA-08 & CA-09: Nang cap MetaState DUOC GIU QUA LUOT MOI, trong khi HP tam & stacks tam RESET SACH!
    {
        DevoukaSessionController session{"COLONY-PROGRESSION"};
        // Luot 1: Kiem 120g, bi mat mau con 30 HP va dinh 4 sporeStacks tam:
        session.StartNewExpedition();
        session.CollectTheitiInField(120);
        session.GainTemporarySporeStack(4);
        session.ApplyFieldDamage(80); // 10 shield + 70 HP -> con 30/100 HP
        session.ConcludeRunByExtraction();

        // Tai Hach Re: Mua 1 cap Carapace (-50g -> +25 MaxHP) va 1 cap BioShield (-50g -> +15 MaxShield)
        const bool boughtCarapace{session.PurchaseCarapaceTier()};
        const bool boughtShield{session.PurchaseBioShieldTier()};

        // Mo Luot 2:
        const bool startedRun2{session.StartNewExpedition()};

        VerifyCase(
            summary,
            "CA-08",
            "Mua Carapace Tier 1 & BioShield Tier 1 tru dung 100g (con 20g) va giu qua Luot 2 (125 HP, 25 Shield)",
            boughtCarapace && boughtShield && startedRun2
                && session.Meta().vaultTheitiGrams == 20
                && session.CurrentRun().duplioHealth.MaxHp() == 125
                && session.CurrentRun().duplioHealth.CurrentHp() == 125
                && session.CurrentRun().duplioHealth.BioShield() == 25);

        VerifyCase(
            summary,
            "CA-09",
            "Dau Luot 2 reset sach 100% du lieu tam cua Luot 1 (carried=0g, stacks=0, rewardSettled=false)",
            session.CurrentRun().runIndex == 2
                && session.CurrentRun().carriedTheitiGrams == 0
                && session.CurrentRun().temporarySporeStacks == 0
                && !session.CurrentRun().rewardSettled);
    }

    // CA-10: AbortActiveExpedition xoa sach RunState ma khong cong thuong va khong lam ban MetaState
    {
        DevoukaSessionController session{"COLONY-ABORT"};
        session.StartNewExpedition();
        session.CollectTheitiInField(999);
        const bool aborted{session.AbortActiveExpedition()};
        VerifyCase(
            summary,
            "CA-10",
            "AbortActiveExpedition huy luot do dang: Meta.vault van = 0g, completedRuns = 0, ve IdleAtNest",
            aborted
                && session.CurrentRun().phase == ExpeditionPhase::IdleAtNest
                && session.Meta().vaultTheitiGrams == 0
                && session.Meta().completedRuns == 0
                && !session.HasUnsavedMetaChanges());
    }

    // CA-11: UnlockMutationById theo Stable ID (Bai 036) chan trung ID va chan khong du Theiti
    {
        DevoukaSessionController session{"COLONY-MUTATION"};
        session.StartNewExpedition();
        session.CollectTheitiInField(70);
        session.ConcludeRunByExtraction();

        const bool okUnlock{session.UnlockMutationById("MUT-ACID-SPORE", 40)}; // Con 30g
        const bool dupUnlock{session.UnlockMutationById("MUT-ACID-SPORE", 10)}; // Da mo khoa roi!
        const bool poorUnlock{session.UnlockMutationById("MUT-SHADOW-STEP", 50)}; // Thieu Theiti!
        VerifyCase(
            summary,
            "CA-11",
            "UnlockMutationById mo khoa MUT-ACID-SPORE (-40g), chan mua trung ID va chan khi thieu Theiti",
            okUnlock && !dupUnlock && !poorUnlock
                && session.HasUnlockedMutation("MUT-ACID-SPORE")
                && !session.HasUnlockedMutation("MUT-SHADOW-STEP")
                && session.Meta().vaultTheitiGrams == 30);
    }

    // CA-12 & CA-13: Phan biet ro TRANG THAI TRONG RAM voi FILE DA LUU tren dia!
    {
        std::remove(savePath.c_str());
        DevoukaSessionController sessionA{"COLONY-DISK-SYNC"};
        sessionA.StartNewExpedition();
        sessionA.CollectTheitiInField(100);
        sessionA.ConcludeRunByExtraction();
        sessionA.PurchaseCarapaceTier(); // Con 50g, Carapace Tier 1
        sessionA.UnlockMutationById("MUT-THERMAL-VISION", 30); // Con 20g

        // Vi tri Luu Checkpoint 1: Dong bo RAM -> File tren dia!
        const bool savedOk{sessionA.SaveMetaToFile(savePath)};
        const bool cleanAfterSave{!sessionA.HasUnsavedMetaChanges()};

        // Sau khi luu, nguoi choi choi them 1 luot kiem +90g TRONG RAM nhung CHUA BAM LUU (mo phong tat ngang!):
        sessionA.StartNewExpedition();
        sessionA.CollectTheitiInField(90);
        sessionA.ConcludeRunByExtraction(); // Trong RAM sessionA nay la 110g, hasUnsaved = true!
        const bool dirtyInRam{sessionA.HasUnsavedMetaChanges() && sessionA.Meta().vaultTheitiGrams == 110};

        // Mo 1 phien chuong trinh moi tinh (sessionB) doc tu File tren dia len:
        DevoukaSessionController sessionB{"COLONY-NEW-BOOT"};
        const bool loadedOk{sessionB.LoadMetaFromFile(savePath)};

        VerifyCase(
            summary,
            "CA-12",
            "SaveMetaToFile xoa co HasUnsavedMetaChanges=false; thay doi moi sau do bat lai HasUnsaved=true",
            savedOk && cleanAfterSave && dirtyInRam);

        VerifyCase(
            summary,
            "CA-13",
            "Phien moi LoadMetaFromFile khoi phuc dung moc File da luu (20g, Tier 1, MUT-THERMAL-VISION), khong dinh 90g chua luu!",
            loadedOk
                && sessionB.Meta().colonyId == "COLONY-DISK-SYNC"
                && sessionB.Meta().vaultTheitiGrams == 20
                && sessionB.Meta().carapaceTier == 1
                && sessionB.HasUnlockedMutation("MUT-THERMAL-VISION")
                && !sessionB.HasUnsavedMetaChanges());
    }

    // CA-14: Sau khi LoadMetaFromFile o phien moi, StartNewExpedition tiep tuc dung runIndex va huong nang cap da luu!
    {
        DevoukaSessionController sessionB{"COLONY-BOOT-2"};
        sessionB.LoadMetaFromFile(savePath); // completedRuns da luu = 1, carapaceTier = 1
        sessionB.StartNewExpedition();
        VerifyCase(
            summary,
            "CA-14",
            "Sau khi tai File Save, luot moi bat dau o runIndex=2 voi 125 MaxHP tu Carapace Tier 1 da luu",
            sessionB.CurrentRun().runIndex == 2
                && sessionB.CurrentRun().duplioHealth.MaxHp() == 125);
    }

    // CA-15: Cam LoadMetaFromFile de len khi dang co luot ActiveInDarkness!
    {
        DevoukaSessionController session{"COLONY-ACTIVE-GUARD"};
        session.StartNewExpedition();
        const bool loadMidRun{session.LoadMetaFromFile(savePath)};
        VerifyCase(
            summary,
            "CA-15",
            "LoadMetaFromFile tu choi nap de khi dang di giua luot ActiveInDarkness",
            !loadMidRun && session.CurrentRun().phase == ExpeditionPhase::ActiveInDarkness);
    }

    // CA-16: Gioi han tran nang cap kMaxUpgradeTier = 5 (khong cho mua vuot tran Tier 5)
    {
        DevoukaSessionController session{"COLONY-CAP"};
        session.StartNewExpedition();
        session.CollectTheitiInField(500);
        session.ConcludeRunByExtraction();

        int boughtCount{0};
        for (int i{0}; i < 8; ++i) {
            if (session.PurchaseCarapaceTier()) {
                ++boughtCount;
            }
        }
        VerifyCase(
            summary,
            "CA-16",
            "PurchaseCarapaceTier chan dung o tran Tier 5 (chi mua duoc 5 lan, con du 250g)",
            boughtCount == 5
                && session.Meta().carapaceTier == 5
                && session.Meta().vaultTheitiGrams == 250);
    }

    std::remove(savePath.c_str());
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
    bio_health.cpp expedition_session.cpp run_meta_test_suite.cpp -o poa38_lab2_rel
./poa38_lab2_rel

# 2. Chế độ AddressSanitizer + UBSan + LeakSanitizer:
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -O1 \
    -fsanitize=address,undefined -fno-omit-frame-pointer -D_GLIBCXX_ASSERTIONS \
    bio_health.cpp expedition_session.cpp run_meta_test_suite.cpp -o poa38_lab2_san
ASAN_OPTIONS=detect_leaks=1 ./poa38_lab2_san

# 3. Trên Windows (Visual Studio 2022 Developer Command Prompt):
cl /EHsc /std:c++20 /W4 /WX bio_health.cpp expedition_session.cpp run_meta_test_suite.cpp /Fe:poa38_lab2.exe
poa38_lab2.exe
```

#### Kết quả chạy thực tế (đồng nhất 100% trên Debug, Release & ASan+LSan)

```text
=== POA38 LAB 02: BO KIEM THU 16 CA RUNSTATE, METASTATE & ONE-TIME SETTLEMENT ===
  [PASS] CA-01: Khoi tao DevoukaSessionController o IdleAtNest, vault=0g, HasUnsavedMetaChanges=false
  [PASS] CA-02: Ket thuc luot khi chua StartNewExpedition tra NotInActiveRun, completedRuns van = 0
  [PASS] CA-03: Giua luot Active: Run.carried=75g & stacks=3 nhung Meta.vault van = 0g; chan Start de!
  [PASS] CA-04: ConcludeRunByExtraction cong +80g vao Meta.vault, completedRuns=1, HasUnsavedMetaChanges=true
  [PASS] CA-05: Goi ket thuc luot 3 lan lien tiep: chi lan 1 cong +60g, lan 2 & 3 tra AlreadySettled (0g lap!)
  [PASS] CA-06: Sat thuong chi mang tu dong ket toan Fallen 50% (+45g); goi ConcludeRunByFallen sau do bi chan
  [PASS] CA-07: Cam mua nang cap Carapace khi Duplio dang o ngoai bong toi (ActiveInDarkness)
  [PASS] CA-08: Mua Carapace Tier 1 & BioShield Tier 1 tru dung 100g (con 20g) va giu qua Luot 2 (125 HP, 25 Shield)
  [PASS] CA-09: Dau Luot 2 reset sach 100% du lieu tam cua Luot 1 (carried=0g, stacks=0, rewardSettled=false)
  [PASS] CA-10: AbortActiveExpedition huy luot do dang: Meta.vault van = 0g, completedRuns = 0, ve IdleAtNest
  [PASS] CA-11: UnlockMutationById mo khoa MUT-ACID-SPORE (-40g), chan mua trung ID va chan khi thieu Theiti
  [PASS] CA-12: SaveMetaToFile xoa co HasUnsavedMetaChanges=false; thay doi moi sau do bat lai HasUnsaved=true
  [PASS] CA-13: Phien moi LoadMetaFromFile khoi phuc dung moc File da luu (20g, Tier 1, MUT-THERMAL-VISION), khong dinh 90g chua luu!
  [PASS] CA-14: Sau khi tai File Save, luot moi bat dau o runIndex=2 voi 125 MaxHP tu Carapace Tier 1 da luu
  [PASS] CA-15: LoadMetaFromFile tu choi nap de khi dang di giua luot ActiveInDarkness
  [PASS] CA-16: PurchaseCarapaceTier chan dung o tran Tier 5 (chi mua duoc 5 lan, con du 250g)
----------------------------------------------------------------------
KET QUA: 16/16 PASS
```

---

# CHẶNG 6 — PHẦN VI & VII. QUY TRÌNH LÀM VIỆC VỚI AI, 8 BÀI TẬP THỰC CHIẾN & CHECKLIST NGHIỆM THU BÀI 038

### 21. Quy Trình Phối Hợp Cùng AI Ở Bài 038: Anh Chốt Phân Vai `RunState` / `MetaState` & Test Gọi Đúp

Đúng với yêu cầu thực hành của Bài 038 (*"AI đề xuất cách chia dữ liệu. Anh chốt HP/tài nguyên tạm và một nâng cấp giữ lại; thử kết thúc lượt hai lần"*), khi thiết kế vòng lặp chơi nhiều lượt cho bất kỳ dự án game nào cùng AI, anh giao task theo khung 4 mục sau:

```text
Hãy thiết kế bộ điều phối vòng lặp lượt chơi chuẩn C++20 (Bài 038 POA96) theo đúng bảng phân vai anh chốt:
1. Tách hoàn toàn 2 struct độc lập:
   - `RunState` (chỉ sống trong 1 lượt RAM): [liệt kê HP tạm, túi nhặt tạm, hiệu ứng tạm, phase, rewardSettled].
   - `MetaState` (giữ qua nhiều lượt & lưu xuống File có VERSION): [liệt kê kho tổng, cấp nâng cấp giữ lại, Stable ID mở khóa].
2. Vị trí Reset duy nhất tại `StartNewRun()`: tái tạo nguyên đối tượng `RunState` mới từ thông số nâng cấp của `MetaState` (CẤM gán tay lắt nhắt từng biến cũ).
3. Giao dịch kết thúc lượt (`ConcludeRun`): bắt buộc kiểm khóa `phase == Active && !rewardSettled` để gọi kết thúc lượt 2–3 lần liên tiếp tuyệt đối KHÔNG cộng lặp thưởng.
4. Tách rõ trạng thái RAM (`hasUnsavedMetaChanges_`) với lệnh `SaveMetaToFile()`, và viết ca thử tự động kiểm chứng đủ: (a) giữ nâng cấp sang lượt 2; (b) gọi kết thúc lượt 2 lần; (c) tắt mở phiên mới tải lại từ file.
```

---

### 22. Tám Bài Tập Tự Luyện Thực Chiến (`Bài A – Bài H`)

---

#### Bài A (Truy vết chính xác số dư kho `MetaState` và chỉ số `RunState` qua chuỗi lệnh gọi đúp)
Cho chuỗi lệnh sử dụng `DevoukaSessionController` đã kiểm chứng thực tế sau (biết `kBaseDuplioShield = 10`, mỗi cấp `BioShieldTier` tốn `50g` và cộng `+15 MaxShield`, tử trận thu hồi `50%`):

```cpp
DevoukaSessionController ctrl{"COLONY-EX"};
ctrl.StartNewExpedition();
ctrl.CollectTheitiInField(80);
ctrl.ConcludeRunByExtraction();
ctrl.ConcludeRunByExtraction(); // Gọi đúp lần 2!
ctrl.PurchaseBioShieldTier();
ctrl.StartNewExpedition();
ctrl.CollectTheitiInField(30);
ctrl.ConcludeRunByFallen();
```

Hãy tính chính xác 3 giá trị sau khi chạy hết dòng cuối:
1. `ctrl.Meta().vaultTheitiGrams`
2. `ctrl.Meta().completedRuns`
3. `ctrl.CurrentRun().duplioHealth.MaxShield()`

<details>
<summary>👉 Bấm để xem lời giải kiểm chứng Bài A</summary>

Kết quả kiểm chứng thực tế: **`vault=45 runs=2 run2MaxShield=25`**!
- **Lượt 1:** Nhặt `80g`, `ConcludeRunByExtraction()` lần 1 cộng `+80g` vào `vault` (`80g`), `completedRuns = 1`. Lần gọi đúp thứ 2 trả về `AlreadySettled` (`+0g`, `completedRuns` giữ nguyên `1`).
- **Tại Tổ:** `PurchaseBioShieldTier()` trừ `50g` (`vault` còn `30g`), tăng `bioShieldTier` lên `1`.
- **Lượt 2:** `StartNewExpedition()` tạo `Duplio` mới với `MaxShield = 10 + (1 * 15) = 25`! Nhặt `30g`, `ConcludeRunByFallen()` thu hồi `50%` của `30g` = `+15g` -> `vault = 30 + 15 = 45g`, `completedRuns = 2`.
</details>

---

#### Bài B (Phân loại 8 biến mới của *Prototype of Devourer* vào đúng `RunState` hoặc `MetaState`)
Anh định mở rộng thêm 8 dữ liệu sau cho game. Hãy xếp từng mục vào **`RunState`** hay **`MetaState`** và giải thích ngắn gọn:
1. `int spotlightHeatPercent`: Mức độ bị đèn pha `Invader` phát hiện tăng dần khi đứng ngoài sáng trong chuyến đi.
2. `int totalInvadersEliminatedLifetime`: Tổng số kẻ địch đã tiêu diệt trong toàn bộ lịch sử hồ sơ người chơi.
3. `std::vector<std::string> unlockedRegionIds`: Các khu vực bản đồ Hạch Rễ đã khai thông vĩnh viễn.
4. `int remainingDecoySpores`: Số mồi nhử đánh lạc hướng còn lại trong túi của `Duplio` ở chuyến hiện tại.
5. `int decoyCapacityUpgradeTier`: Cấp nâng cấp tại Tổ giúp tăng số mồi nhử tối đa được mang theo mỗi đầu lượt.
6. `bool emergencyShieldUsedThisRun`: Cờ đánh dấu lá chắn sinh tử chỉ kích hoạt 1 lần mỗi chuyến đã nổ hay chưa.
7. `bool hasUnlockedEmergencyShield`: Cờ đánh dấu công nghệ lá chắn sinh tử đã được nghiên cứu tại Tổ hay chưa.
8. `int secondsElapsedInCurrentRun`: Thời gian sinh tồn của chuyến xuất kích đang chạy.

<details>
<summary>👉 Bấm để xem lời giải Bài B</summary>

- **Thuộc `RunState` (*Reset sạch đầu mỗi lượt, không lưu vào File Meta*):** **`1` (`spotlightHeatPercent`)**, **`4` (`remainingDecoySpores`)**, **`6` (`emergencyShieldUsedThisRun`)**, và **`8` (`secondsElapsedInCurrentRun`)**.
- **Thuộc `MetaState` (*Giữ xuyên các lượt, lưu xuống File Save, dùng để cấu hình đầu lượt mới*):** **`2` (`totalInvadersEliminatedLifetime`)**, **`3` (`unlockedRegionIds`)**, **`5` (`decoyCapacityUpgradeTier` — đầu mỗi lượt mới `remainingDecoySpores` của `RunState` sẽ được nạp bằng `base + decoyCapacityUpgradeTier`!)**, và **`7` (`hasUnlockedEmergencyShield`)**.
</details>

---

#### Bài C (AI Code Review — Bắt lỗi chia nguyên và lỗi cộng lặp trong hàm kết toán của AI)
AI viết hàm kết toán cuối lượt dưới đây:

```cpp
int SettleExpeditionBuggy(ExpeditionRunState& run, ColonyMetaState& meta, bool died) {
    int reward{run.carriedTheitiGrams};
    if (died) {
        reward = static_cast<int>(run.carriedTheitiGrams * 0.5);
    }
    meta.vaultTheitiGrams += reward;
    run.phase = died ? ExpeditionPhase::FallenInDarkness : ExpeditionPhase::ExtractedSafe;
    return reward;
}
```

1. Chuyện gì xảy ra nếu hàm `SettleExpeditionBuggy` bị gọi **2 lần liên tiếp**? Vì sao dù dòng cuối AI đã gán `run.phase = ...` mà gọi lần 2 vẫn cộng lặp `100%`?
2. Chuyện gì xảy ra nếu người chơi chưa hề gọi `StartNewExpedition()` (đang ở `IdleAtNest`) mà hàm này bị gọi? Hãy sửa lại hàm cho kín kẽ 100%!

<details>
<summary>👉 Bấm để xem lời giải Bài C</summary>

1. AI có gán `run.phase` ở dòng cuối nhưng **lại quên hoàn toàn câu `if` kiểm tra `run.phase == ActiveInDarkness && !run.rewardSettled` ở đầu hàm**, đồng thời cũng **không đặt `run.carriedTheitiGrams = 0` sau khi bàn giao**! Do đó gọi lần 2, lần 3 nó vẫn lấy nguyên `run.carriedTheitiGrams` cũ cộng nhồi vào `meta.vaultTheitiGrams`!
2. Nếu gọi lúc `IdleAtNest`, hàm vẫn chạy và tự ý đẩy `run.phase` sang `ExtractedSafe` dù chưa hề đi chuyến nào!
3. **Bản sửa chuẩn:** Kiểm tra `if (run.phase != ExpeditionPhase::ActiveInDarkness || run.rewardSettled) return 0;` ngay dòng đầu, dùng số học nguyên thuần túy `died ? (run.carriedTheitiGrams / 2) : run.carriedTheitiGrams`, bật `run.rewardSettled = true;`, tăng `++meta.completedRuns;` và xóa `run.carriedTheitiGrams = 0;`.
</details>

---

#### Bài D (Truy vết sự khác biệt giữa RAM và File trên Đĩa qua cờ `HasUnsavedMetaChanges`)
Một phiên chơi thực hiện lần lượt 5 bước sau:
1. Khởi tạo `DevoukaSessionController s{"COLONY-1"};`
2. `s.StartNewExpedition(); s.CollectTheitiInField(60);`
3. `s.ConcludeRunByExtraction();`
4. `s.SaveMetaToFile("meta.sav");`
5. `s.PurchaseCarapaceTier();` *(chưa gọi `SaveMetaToFile` lần 2!)*

Ở từng thời điểm sau bước `(1)`, `(2)`, `(3)`, `(4)`, `(5)`:
- Giá trị `s.HasUnsavedMetaChanges()` bằng `true` hay `false`?
- Nếu ngay sau bước `(5)` máy tính mất điện đột ngột, mở lại game gọi `LoadMetaFromFile("meta.sav")` thì `vaultTheitiGrams` và `carapaceTier` bằng bao nhiêu?

<details>
<summary>👉 Bấm để xem lời giải Bài D</summary>

- Sau `(1)`: `HasUnsavedMetaChanges() == false` (`vault = 0`).
- Sau `(2)`: **Vẫn là `false`!** Vì nhặt `60g` ngoài chiến trường chỉ mới đổi `RunState`, chưa hề chạm tới `MetaState`!
- Sau `(3)`: **`true`!** Vì kết toán đã cộng `+60g` vào `MetaState` trong RAM nhưng chưa ghi xuống đĩa.
- Sau `(4)`: **`false`!** Đã ghi mốc `{vault = 60g, carapaceTier = 0}` xuống `"meta.sav"` thành công.
- Sau `(5)`: **`true`!** Trong RAM lúc này là `{vault = 10g, carapaceTier = 1}`, nhưng trên đĩa vẫn là mốc ở bước `(4)`.
- Nếu mất điện ngay sau bước `(5)`, mở lại đọc `"meta.sav"` sẽ khôi phục đúng mốc bền vững ở bước `(4)`: **`vaultTheitiGrams = 60` và `carapaceTier = 0`**! (Chính vì vậy trong game thực tế, ngay cuối hàm UI xử lý bấm nút "Mua nâng cấp thành công", ta thường tự động gọi luôn `SaveMetaToFile` để người chơi không mất nâng cấp vừa mua!).
</details>

---

#### Bài E (Tại sao `StartNewExpedition()` không nên tự động gọi `SaveMetaToFile`?)
Một học viên đề xuất: *"Hay là cứ mỗi lần người chơi bấm `StartNewExpedition()` và mỗi lần `CollectTheitiInField()`, mình gọi luôn `SaveMetaToFile()` ở bên trong cho chắc ăn!"*
Hãy dùng kiến thức của Bài 037 và Bài 038 để phản biện nhẹ nhàng vì sao cả hai chỗ đó gọi `SaveMetaToFile()` đều vừa **thừa thãi vô ích** vừa **hại hiệu năng / ổ cứng**!

<details>
<summary>👉 Bấm để xem lời giải Bài E</summary>

1. **Về mặt dữ liệu:** Cả `StartNewExpedition()` lẫn `CollectTheitiInField()` **chỉ thay đổi `RunState`, hoàn toàn không làm thay đổi một byte nào của `MetaState`**! Gọi `SaveMetaToFile()` ở đó chỉ ghi đi ghi lại đúng nội dung `MetaState` cũ y hệt lên đĩa một cách vô nghĩa.
2. **Về mặt hiệu năng khung hình:** Mở File Handle và `flush()` xuống ổ đĩa SSD/HDD chậm hơn thao tác RAM hàng chục nghìn lần — nếu đặt lệnh ghi đĩa vào hành động nhặt vật phẩm diễn ra liên tục giữa trận chiến sẽ gây khựng khung hình (*frame stutter / freeze*) cực kỳ khó chịu! Chỉ lưu đĩa tại **các điểm chốt `MetaState`** (Kết thúc lượt & Mua nâng cấp) là vừa đủ 100% vừa mượt tuyệt đối.
</details>

---

#### Bài F (Thiết kế thêm tính năng "Hồi sinh khẩn cấp 1 lần mỗi lượt" kết hợp `MetaState` + `RunState`)
Giả sử trong `ColonyMetaState` có nâng cấp đột biến `"MUT-SECOND-WIND"` (đã học qua `UnlockMutationById`). Luật gameplay:
- Nếu quần thể đã mở khóa `"MUT-SECOND-WIND"`, thì trong **mỗi chuyến xuất kích**, lần **đầu tiên** `Duplio` nhận sát thương chí mạng (`HP` chạm `0`), thay vì chết ngay, cá thể đó tự động bùng nổ bào tử hồi lại **`25 HP`** và **tiếp tục chiến đấu**!
- Đến lần thứ **hai** chạm `0 HP` trong cùng chuyến đó thì `Duplio` mới thực sự tử trận (`FallenInDarkness`).
- Sang chuyến xuất kích mới (Lượt sau), quyền hồi sinh 1 lần này lại được nạp mới!

Hãy cho biết:
1. Cần thêm biến cờ `bool secondWindConsumed{false};` vào `ColonyMetaState` hay vào `ExpeditionRunState`? Vì sao?
2. Viết đoạn logic ngắn bên trong `ApplyFieldDamage(int rawDamage)` để hiện thực hóa đúng luật trên!

<details>
<summary>👉 Bấm để xem lời giải Bài F</summary>

1. **Bắt buộc đặt `bool secondWindConsumed{false};` trong `ExpeditionRunState`!** Vì công nghệ `"MUT-SECOND-WIND"` mở khóa một lần dùng mãi mãi (nằm trong `MetaState`), nhưng trạng thái *"chuyến này đã xài quyền hồi sinh hay chưa"* thì phải tự động Reset về `false` ở đầu mỗi chuyến xuất kích mới!
2. **Đoạn xử lý gọn sạch trong `ApplyFieldDamage`:**
   ```cpp
   DamageReport rep{run_.duplioHealth.ApplyDamage(rawDamage)};
   if (rep.becameFatal) {
       if (HasUnlockedMutation("MUT-SECOND-WIND") && !run_.secondWindConsumed) {
           run_.secondWindConsumed = true;
           // Khoi tao lai hoac hoi sinh Duplio voi 25 HP tren cung MaxHp/MaxShield:
           run_.duplioHealth = BioHealth{
               run_.duplioHealth.OwnerTag(),
               run_.duplioHealth.MaxHp(),
               25,
               run_.duplioHealth.MaxShield(),
               0};
           rep.becameFatal = false; // Chua tu tran, chuyen di van ActiveInDarkness!
       } else {
           SettleActiveRunInternal(ExpeditionPhase::FallenInDarkness, 50);
       }
   }
   return rep;
   ```
</details>

---

#### Bài G (Kiểm tra điều kiện biên khi chia phần thưởng thu hồi lẻ gram!)
Trong `SettleActiveRunInternal`, công thức tính phần thưởng thu hồi khi tử trận (`retentionPercent = 50`) là:
`const int granted{(run_.carriedTheitiGrams * retentionPercent) / 100};`
1. Nếu `Duplio` nhặt được số lẻ `carriedTheitiGrams = 15` gram rồi tử trận, `granted` bằng bao nhiêu? Có nguy cơ tràn số hay ra số âm không?
2. Nếu quần thể mở khóa thêm đột biến `"MUT-DEEP-ROOT-RECOVERY"` nâng tỷ lệ thu hồi khi tử trận từ `50%` lên `75%`, với `15` gram thì `granted` bằng bao nhiêu?

<details>
<summary>👉 Bấm để xem lời giải Bài G</summary>

1. Với `carriedTheitiGrams = 15` (`>= 0` nhờ chốt chặn ở `CollectTheitiInField`) và `retentionPercent = 50`: `(15 * 50) / 100 = 750 / 100 = 7` gram (phép chia nguyên làm tròn xuống rõ ràng, tiền định 100% trên mọi máy tính, không sai số dấu phẩy động và không bao giờ âm!).
2. Khi nâng `retentionPercent` lên `75`: `(15 * 75) / 100 = 1125 / 100 = 11` gram!
</details>

---

#### Bài H (Thực hành Visual Studio 2022 Debugger — Quan Sát Khoảnh Khắc `run_` Thay Xác Đổi Hồn Ở `StartNewExpedition()`)
Khi anh mở Lab 02 trên **Visual Studio 2022**:
1. Đặt Breakpoint (`F9`) tại dòng `const bool startedRun2{session.StartNewExpedition()};` trong `CA-08` của `run_meta_test_suite.cpp`.
2. Bấm `F5` và mở cửa sổ **Watch 1**, thêm 2 dòng quan sát đặt cạnh nhau: `session.meta_` và `session.run_`.
3. Trước khi bấm `F10`, hãy nhìn bên trong `session.run_` (đang mang thương tích của Lượt 1: `phase = ExtractedSafe`, `currentHp = 30`, `rewardSettled = true`).
4. Bấm **`F10`** bước qua `StartNewExpedition()`: quan sát những trường nào bên trong `session.run_` đồng loạt sáng đỏ đổi mới, trong khi `session.meta_` đứng yên giữ nguyên toàn bộ nâng cấp!

<details>
<summary>👉 Bấm để đối chiếu kết quả quan sát trên Visual Studio Debugger</summary>

- Ngay sau cú bấm `F10`:
  - Toàn bộ `session.meta_` (`carapaceTier = 1`, `bioShieldTier = 1`, `vaultTheitiGrams = 20`, `completedRuns = 1`) **đứng yên không đổi 1 bit**.
  - Toàn bộ `session.run_` đồng loạt sáng màu đỏ chuyển sang thế hệ mới: `runIndex` nhảy lên `2`, `phase` sang `ActiveInDarkness`, `duplioHealth` mang mã `"DUP-Run-2"` với `maxHp_ = 125`, `currentHp_ = 125`, `bioShield_ = 25`, `temporarySporeStacks = 0` và `rewardSettled = false`!
</details>

---

### Bảng Checklist Tự Kiểm Nghiệm Thu Bài 038

Trước khi bước sang Bài 039, anh tự tích kiểm 6 tiêu chí cốt lõi sau:

- [ ] **Tách bạch rạch ròi `RunState` và `MetaState`:** Không bao giờ gộp chung máu/túi tạm của 1 chuyến đi với kho tổng và nâng cấp vĩnh viễn vào một `struct` lẩu thập cẩm.
- [ ] **Cô lập `MetaState` trong suốt lượt đang chạy:** Khi đang ở pha `ActiveInDarkness`, mọi thu thập/sát thương chỉ tác động lên `RunState`, đồng thời khóa không cho mua nâng cấp hay nạp đè hồ sơ giữa lượt.
- [ ] **Reset sạch bằng phép tái tạo nguyên khối:** Đặt đúng 1 vị trí Reset tại `StartNewExpedition()`, khởi tạo đối tượng `RunState` mới tinh từ thông số nâng cấp của `MetaState` để không bao giờ sót biến cũ sang lượt mới.
- [ ] **Giao dịch kết toán phần thưởng đúng một lần (*Idempotent Settlement*):** Khóa chặt bằng `phase == ActiveInDarkness && !rewardSettled` ở tầng lõi dữ liệu để dù gọi kết thúc lượt 2–3 lần liên tiếp cũng không bao giờ cộng lặp thưởng.
- [ ] **Phân biệt rõ RAM và File Save trên đĩa:** Hiểu thay đổi trên `MetaState` mới chỉ nằm trong RAM (`hasUnsavedMetaChanges_ == true`) cho tới khi gọi `SaveMetaToFile()` ghi và `flush()` thành công xuống đĩa.
- [ ] **Đặt đúng vị trí cho Lưu File:** Chỉ ghi `MetaState` (có `VERSION`) xuống đĩa tại các mốc chốt giao dịch rõ ràng (sau khi Kết toán lượt hoặc sau khi Mua nâng cấp), không lưu `RunState` đang chết (`0 HP`) gây *Death Loop Save*.

---

> 🚀 **Điểm đến tiếp theo — Bài 039: Giao task code cho AI và đọc bản sửa (Viết Đề Bài Có Phạm Vi & Ca Nghiệm Thu, Đọc `git diff`, Bắt Thay Đổi Vượt Phạm Vi & Kiểm Hồi Quy)**
> Anh đã có trong tay toàn bộ kho vũ khí kỹ thuật nền tảng C++20 từ Bài 001 đến Bài 038! Trước khi bước vào trận đánh lớn **Bài 040 (Thành tựu 5: Ghép trọn 2 lượt console có Save/Load — cánh cổng bước sang Unreal Engine 5)**, **Bài 039** sẽ hệ thống hóa lại thành một **quy trình công nghiệp sắc bén nhất** cho kỹ năng làm việc cùng AI Coding Agent: cách ra đề bài khóa chặt hành vi + đầu vào/đầu ra + giới hạn phạm vi + ca nghiệm thu, cách đọc từng dòng `+` / `-` của bản **`diff`** như một Tech Lead thực thụ, cách phát hiện và từ chối ngay khi AI tự ý sửa lan ngoài phạm vi (*Scope Creep*), và cách chạy kiểm thử hồi quy (*Regression Test*) để luôn giữ code trong trạng thái chạy tốt!
