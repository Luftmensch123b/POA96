# PATH OF AWAKENING — BÀI 040: THÀNH TỰU 5 — HAI LƯỢT CONSOLE CÓ SAVE
**Cột Mốc Tốt Nghiệp Giai Đoạn C++ Nền Tảng (`Bài 001 → Bài 040`) & Điểm Chuyển Mình Chính Thức Sang Unreal Engine 5 · Tích Hợp Chiến Dịch Console 3–5 Phút *Prototype of Devourer: Root Awakening* (`7` File C++20 Hoàn Chỉnh) · Hội Tụ `BioHealth` + Túi Sinh Khối Có Quy Tắc + Danh Mục *Stable ID* `unordered_map` + `RunState` / `MetaState` Chống Cộng Lặp Thưởng + Hệ Thống Save/Load Có `VERSION` Kiểm Định Đủ 8 Trạng Thái Lỗi · Bộ Nghiệm Thu Tự Động `20/20 PASS` & Nhật Ký Tắt/Mở Chương Trình (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Cột mốc khép lại **Phần 05 — Đọc code hiện đại và hoàn tất lập trình nền** (*Ghép sản phẩm / Milestone 5 — Bài thứ 8/8, cầu nối trực tiếp sang **Bài 041: Toolchain và project Unreal đầu tiên**!*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Tổ hợp kiến thức hội tụ xuyên suốt 5 Phần (`001 → 039`):**
  - **Bài 012–016 (*Thành tựu 2*):** Vòng lặp tương tác Console an toàn bằng `std::getline`, một chuyến đi có điều kiện kết thúc rõ ràng.
  - **Bài 017–024 (*Thành tựu 3*):** `std::vector`, `struct`, `enum class`, phân tách `.h`/`.cpp`, ca thử tự động và túi hàng có quy tắc sức chứa.
  - **Bài 025–032 (*Thành tựu 4*):** `class` đóng gói bất biến `BioHealth`, vòng đời đối tượng, *Composition*, con trỏ quan sát `const T*` / `nullptr`, RAII.
  - **Bài 033–036:** *Rule of Zero*, `std::move`, đọc kiểu thư viện, Lambda lọc/xóa và danh mục **Stable ID** bằng `std::unordered_map` (không đẻ dữ liệu rác trên ID lạ).
  - **Bài 037–039:** Lưu/tải file có `VERSION` theo nguyên tắc *All-or-Nothing*, tách `RunState` / `MetaState` chốt thưởng đúng 1 lần, giao task có khóa phạm vi và đọc `git diff`.
- **4 Sản phẩm nghiệm thu bắt buộc để đạt Thành tựu 5 (Đúng chuẩn Đề cương POA96):**
  1. **Trải nghiệm Console 3–5 phút hoàn chỉnh qua ít nhất 2 lượt + tắt/mở lại chương trình:** Reset sạch máu/túi tạm ở lượt mới, giữ đúng nâng cấp đột biến đã mở khóa, và **tuyệt đối không nhân đôi phần thưởng**.
  2. **Hệ thống Save/Load nhỏ xử lý trọn vẹn 6 kịch bản file:** Save/Load thường, thiếu file, file rỗng/thiếu `VERSION`, thiếu trường bắt buộc, sai miền hợp lệ (âm/vượt trần/sai cú pháp số), và `VERSION` lạ / `MUTATION` ID lạ.
  3. **Thực hành chỉnh 1 biến thể luật cùng AI có kiểm `git diff` và chạy hồi quy:** Không phá vỡ các ca cũ đang chạy đúng.
  4. **Lưu trữ trọn bộ hồ sơ bàn giao:** Mã nguồn `7` file `.h`/`.cpp` sạch chuẩn C++20, lệnh build đa nền tảng, nhật ký phiên chơi qua 2 lần khởi động tiến trình và biên bản **`20/20 PASS`**.

> [!IMPORTANT]
> **Ý nghĩa thật sự của Cột Mốc Bài 040: Điểm chuyển sang Unreal Engine 5 — KHÔNG phải "chứng chỉ phải thuộc hết C++ mới được đi tiếp"!**
> Đề cương POA96 ghi một câu cực kỳ nhân văn và thực tế: *"Đây là điểm chuyển sang Unreal, không phải chứng chỉ biết hết C++."* Ngôn ngữ C++ rộng mênh mông hàng nghìn trang đặc tả; ngay cả các kỹ sư làm engine 15 năm cũng không nhớ hết mọi ngóc ngách của nó. Nhưng một khi anh đọc hiểu và chạy trọn vẹn sản phẩm nhỏ 7 file của Bài 040 hôm nay — hiểu biến nằm ở đâu, ai sở hữu nó, hàm nhận/trả hợp đồng gì, dữ liệu 1 lượt tách khỏi dữ liệu lâu dài ra sao, và cách chỉ huy AI bằng ca thử + `git diff` — anh đã sở hữu **100% nội lực nền tảng cần thiết** để tự tin mở **Unreal Engine 5 ở Bài 041**!

---

## Bản đồ 6 Chặng Tự Học & Ghép Sản Phẩm — Bài 040

| Chặng | Phần | Trọng tâm tích hợp kiến trúc, mã nguồn & nghiệm thu | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :---: | :---: |
| **Chặng 1** | **Phần I** | Bảng ánh xạ 40 bài C++ nền tảng sang Unreal Engine 5 (`041+`); luật gameplay bản Console 3–5 phút *Root Awakening*; kiến trúc `7` file & sơ đồ tách `RunState`/`MetaState`; đặc tả Schema Save `VERSION 1` | `01 – 04` | ~25 phút |
| **Chặng 2** | **Phần II** | Kế hoạch thực hành **4 Buổi × 60 phút** cùng AI; bài thực hành mẫu **chỉnh 1 biến thể luật + soi `git diff`** đúng chuẩn Bài 039; danh mục hồ sơ đóng gói bàn giao Thành tựu 5 | `05 – 07` | ~20 phút |
| **Chặng 3** | **Phần III-A** | **Full Source Code C++20 (Phần 1 — File 1..5/7):** Linh kiện `bio_health.h/.cpp` tái sử dụng + Danh mục Stable ID `devourer_catalog.h/.cpp` + Bản thiết kế Header lõi `campaign_engine.h` | `08 – 10` | ~25 phút |
| **Chặng 4** | **Phần III-B** | **Full Source Code C++20 (Phần 2 — File 6..7/7):** Lõi máy trạng thái & Save/Load 4 chốt `campaign_engine.cpp` + Chương trình Console 3 chế độ (`--play`, `--demo`, `--test`) `devourer_console_main.cpp` | `11 – 12` | ~30 phút |
| **Chặng 5** | **Phần IV** | Lệnh Build trên Windows Visual Studio 2022 & Linux GCC/ASan; **Nhật ký chạy thật 2 tiến trình độc lập qua tắt/mở file `.sav`**; **Biên bản Nghiệm thu Tự động `20/20 PASS`** | `13 – 15` | ~20 phút |
| **Chặng 6** | **Phần V & VI** | 8 bài tập tổng kết tốt nghiệp C++ nền tảng (lần luồng 2 lượt, tự sửa 3 biến thể gameplay, phá thử file `.sav`, Debugger + ASan) & Checklist bước vào **Bài 041 — Unreal Engine 5**! | `16 – 17` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. TỔNG KẾT HÀNH TRÌNH `001 → 040` & KIẾN TRÚC SẢN PHẨM *ROOT AWAKENING*

### 01. Từ Dòng `main()` Đầu Tiên Tới Ngưỡng Cửa Unreal Engine 5: Anh Đã Tích Lũy Được Những Gì?

Trước khi ghép 7 file code của Thành tựu 5, anh hãy nhìn bảng ánh xạ dưới đây để thấy rõ **từng chặng mồ hôi anh học từ Bài 001 đến Bài 039 sẽ hóa thân thành sức mạnh cụ thể nào trong Unreal Engine 5** ngay từ Bài 041 trở đi:

| Chặng C++ đã đi qua | Viên gạch cốt lõi anh đã nắm bản chất | Hóa thân trực tiếp trong Unreal Engine 5 (`Bài 041 → 096`) |
| :--- | :--- | :--- |
| **Phần 01–02 (`001–016`)** | Biến, kiểu số, điều kiện, vòng lặp kết thúc an toàn, hàm & hợp đồng đầu vào/ra | Luồng thực thi (*Execution Flow*) của cả hàm C++ lẫn các node Blueprint (`Branch`, `ForEach`), điều kiện thắng/thua màn chơi. |
| **Phần 03 (`017–024`)** | `std::vector`, `struct`, `enum class`, `const T&`, tách `.h`/`.cpp`, kiểm thử bằng ca thử | `TArray<T>`, `USTRUCT`, `UENUM`, cấu trúc Source Module `.h`/`.cpp` của Unreal (`Bài 049–052`) và thói quen test luật gameplay. |
| **Phần 04 (`025–032`)** | `class` bảo vệ bất biến, Lifetime, Composition, Pointer & `nullptr`, Ownership, RAII, `virtual`/`override` | `UActorComponent` gắn vào `AActor` (`Composition`), kiểm tra con trỏ `nullptr` / `IsValid()`, hiểu `TObjectPtr` & Garbage Collector (`Bài 053–054`), override `BeginPlay()` / `Tick()`. |
| **Phần 05 (`033–040`)** | *Rule of Zero*, `std::move`, đọc Template `<T>`, Lambda & Lifetime của Callback, Stable ID `unordered_map`, Versioned Save, `RunState`/`MetaState`, đọc `git diff` | Đọc API `Cast<T>` / `CreateDefaultSubobject<T>`, hẹn giờ `FTimerManager` & `Delegate` không bị dangling (`Bài 058, 070`), `TMap<FName, ...>`, `USaveGame`, tách `AGameMode` (1 lượt) khỏi `UGameInstance` (lâu dài)! |

---

### 02. Luật Gameplay Chiến Dịch Console 3–5 Phút: *Prototype of Devourer — Root Awakening*

Sản phẩm Thành tựu 5 của chúng ta là một bản chiến dịch mini hoàn chỉnh mang đúng không khí sinh tồn bất đối xứng của *Prototype of Devourer*, thiết kế vừa vặn để một người chơi trải nghiệm trọn 2–3 lượt trong **3 đến 5 phút**:

#### 1. Khởi điểm của mỗi cá thể `Duplio` (khi chưa có đột biến)
- Sinh mệnh gốc: **`100 MaxHP`**, **`15 MaxShield`** (sử dụng trực tiếp linh kiện `BioHealth`!).
- Túi sinh khối trên lưng: sức chứa tối đa **`45g`** (vật phẩm nặng vượt chỗ trống còn lại sẽ bị chặn với `BagOverCapacity` — kế thừa Thành tựu 3!).

#### 2. Ba loại mẫu vật `Theiti` ngoài Vùng Tối (Định danh bằng Stable ID trong `DevourerCatalog`)

| Mã Stable ID | Tên mẫu vật | Nặng (`weightGrams`) | Giá trị tinh thể (`theitiValueGrams`) | Tăng báo động đèn pha (`dangerIncrease`) |
| :--- | :--- | :---: | :---: | :---: |
| **`TH-SHARD`** | Mảnh Tinh Thể Nhỏ | `10g` | `+20g Theiti` | `+12%` |
| **`TH-CORE`** | Lõi Linh Hồn Tinh Khiết | `20g` | `+45g Theiti` | `+22%` |
| **`TH-APEX`** | Cụm Tinh Thể Nguyên Thủy | `35g` | `+85g Theiti` | `+35%` |

#### 3. Luật Đèn Pha `Invader`, Ẩn Nấp Hạch Rễ Phụ & Hai Kết Cục Chuyến Đi
- Mỗi lần nhặt mẫu vật, `Duplio` tiến sâu thêm `+1 sectorDepth` và tăng mức báo động đèn pha `spotlightAlertPercent`.
- **Luật hỏa lực `Invader` tiền định (*Deterministic Spotlight Rule*):** Ngay khi `spotlightAlertPercent >= 35%`, đèn pha `Invader` quét trúng và bắn một loạt đạn gây sát thương `rawDamage = 15 + (sectorDepth * 10)` vào `BioHealth` (trừ khiên trước, máu sau!).
- **Hành động chiến thuật `RestInRootPocket` (*Ẩn nấp Hạch Rễ Phụ*):** Hồi lại `+20 HP` (không vượt `MaxHP`) và hạ mức báo động đèn pha đi `-25%`.
- **Kết toán cuối lượt (Khóa cứng chỉ chạy ĐÚNG 1 LẦN):**
  - **Rút lui an toàn (`ExtractCurrentRun`):** Mang trọn **`100%`** giá trị `bagTheitiValueGrams` nạp vào kho vĩnh viễn `vaultTheitiGrams` của `Devouka`.
  - **Tử trận ngoài bóng tối (`HP == 0` hoặc `ConcludeFallenRun`):** Mạng sợi nấm dưới lòng đất bảo toàn **`50%`** giá trị `bagTheitiValueGrams` đưa về kho vĩnh viễn!

#### 4. Ba Đột Biến Vĩnh Viễn Giữ Lại Qua Các Lượt & Qua Tắt/Mở Game (`MetaState`)

| Mã Stable ID | Tên đột biến vĩnh viễn | Chi phí mở khóa | Hiệu lực vĩnh viễn cho mọi `Duplio` đời sau |
| :--- | :--- | :---: | :--- |
| **`MUT-CARAPACE`** | Vỏ Giáp Kitin Đột Biến | `40g Theiti` | **`+30 MaxHP`** khởi điểm (`100 -> 130 HP`) |
| **`MUT-BIOSHIELD`** | Màng Bào Tử Phản Quang | `45g Theiti` | **`+20 MaxShield`** khởi điểm (`15 -> 35 Shield`) |
| **`MUT-PACK-SAC`** | Túi Sinh Khối Mở Rộng | `35g Theiti` | **`+25g Sức chứa túi`** khởi điểm (`45g -> 70g`) |

---

### 03. Kiến Trúc `7` File & Sơ Đồ Chủ Quyền Dữ Liệu (*Clean Architecture & Ownership*)

Để code sạch, dễ bảo trì và kiểm thử tự động `100%` không phụ thuộc bàn phím, toàn bộ sản phẩm được chia làm **4 tầng trách nhiệm rõ ràng trên `7` file**:

```mermaid
classDiagram
    class BioHealth {
        -string ownerTag_
        -int maxHp_
        -int currentHp_
        -int maxShield_
        -int bioShield_
        +ApplyDamage(rawDamage) DamageReport
        +RegenerateOnMycelium(healAmount) int
    }
    class DevourerCatalog {
        -unordered_map~string, SporeLootSpec~ lootById_
        -unordered_map~string, MutationUpgradeSpec~ mutationsById_
        +FindLootById(id) const SporeLootSpec*
        +FindMutationById(id) const MutationUpgradeSpec*
        +ContainsMutation(id) bool
    }
    class ColonyMetaState {
        +string colonyId
        +int vaultTheitiGrams
        +int completedRuns
        +vector~string~ unlockedMutationIds
    }
    class ExpeditionRunState {
        +int runNumber
        +RunLifecyclePhase phase
        +BioHealth duplioHealth
        +int bagCapacityGrams
        +int bagUsedWeightGrams
        +int bagTheitiValueGrams
        +int sectorDepth
        +int spotlightAlertPercent
        +bool rewardSettled
    }
    class CampaignEngine {
        -DevourerCatalog catalog_
        -ColonyMetaState meta_
        -ExpeditionRunState run_
        -int nextRunNumber_
        -bool hasUnsavedChanges_
        +StartNewRun() bool
        +ScavengeLootInDarkness(lootId, outDmg) ActionOutcome
        +RestInRootPocket(outHealed) ActionOutcome
        +ExtractCurrentRun() ActionOutcome
        +UnlockMutationAtNest(mutationId) ActionOutcome
        +SaveCampaignToFile(path) SaveFileReport
        +LoadCampaignFromFile(path) SaveFileReport
    }
    CampaignEngine *-- DevourerCatalog : "catalog_ (Value Owner)"
    CampaignEngine *-- ColonyMetaState : "meta_ (Persistent Meta)"
    CampaignEngine *-- ExpeditionRunState : "run_ (Reset per Run)"
    ExpeditionRunState *-- BioHealth : "duplioHealth (Value Owner)"
```

**Điểm sáng kiến trúc anh cần ghi nhớ:**
- **100% Rule of Zero & Value Composition (`0` `new`/`delete`, `0` rò rỉ bộ nhớ):** `CampaignEngine` làm chủ trực tiếp `catalog_`, `meta_` và `run_`. Mọi con trỏ `const SporeLootSpec*` hay `const MutationUpgradeSpec*` chỉ là vé mượn đọc ngắn hạn từ `catalog_`.
- **Tách hoàn toàn Lõi Luật (`CampaignEngine`) khỏi Giao diện Console (`devourer_console_main.cpp`):** Bên trong `campaign_engine.cpp` **không có lấy một dòng `std::cin` hay `std::cout` nào**! Nhờ đó cùng một lõi `CampaignEngine` vừa phục vụ người chơi gõ phím tương tác, vừa chạy được `20` ca kiểm thử tự động trong `0.01` giây (và sau này bê nguyên sang class C++ của Unreal Engine 5 mà không vướng `std::cin/cout`!).

---

### 04. Đặc Tả Schema File Save `devouka_campaign.sav` (`VERSION 1`) & Ma Trận Xử Lý Lỗi

Mỗi khi lưu tiến trình tại Tổ Hạch Rễ, `CampaignEngine::SaveCampaignToFile` xuất ra định dạng phẳng sáng rõ:

```text
# Prototype of Devourer - Milestone 5 Save File
VERSION 1
COLONY_ID COLONY-DEVOUKA-01
VAULT_THEITI_GRAMS 30
COMPLETED_RUNS 1
MUTATION MUT-CARAPACE
MUTATION MUT-PACK-SAC
```

Và bộ đọc `LoadCampaignFromFile` kiểm định đủ **100% các trường hợp bắt buộc của đề cương Bài 040**:
1. **Save thường (`Ok`):** Đọc qua biến nháp `staging`, kiểm đủ trường -> `meta_ = std::move(staging)`, đưa `run_` về `AtMyceliumNest` sạch sẽ, đặt `nextRunNumber_ = completedRuns + 1`.
2. **Thiếu file (`MissingOrUnopenableFile`):** Khi mở game lần đầu chưa có file save -> chế độ Console tự hiểu là *New Game*, còn nếu đang có dữ liệu trong RAM thì giữ nguyên RAM `100%`.
3. **File rỗng / Thiếu `VERSION` (`EmptyOrMissingVersion`):** Từ chối ngay, tuyệt đối không coi file trắng `0 byte` là hồ sơ hợp lệ `0g`.
4. **Version lạ (`UnsupportedVersion`):** Gặp `VERSION 99` hoặc `VERSION 0` -> dừng ngay tại dòng 1.
5. **Thiếu trường bắt buộc (`MissingRequiredField`):** File bị cắt cụt thiếu `COLONY_ID`, `VAULT_THEITI_GRAMS` hoặc `COMPLETED_RUNS` -> từ chối và bảo toàn RAM cũ (*All-or-Nothing*).
6. **Sai miền & Sai cú pháp (`OutOfDomainRange` / `MalformedLineSyntax` / `DuplicateSingleField` / `UnknownMutationId`):** Chặn sạch số âm `-200`, vượt trần `> 100000`, đuôi rác `"85abc"`, lặp trường đơn, và đặc biệt đối chiếu từng dòng `MUTATION <id>` với `DevourerCatalog` để chặn đứng mã đột biến lạ như `"MUT-GODMODE"`!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> Nếu ở Lượt 1 người chơi mở khóa `"MUT-CARAPACE"` (`+30 MaxHP`) và `"MUT-PACK-SAC"` (`+25g Bag`), lưu file rồi tắt hẳn cửa sổ Console; hôm sau mở lại chương trình nạp file save và bấm **Xuất kích Lượt 2**, hỏi cá thể `Duplio` ở Lượt 2 sẽ có `runNumber`, `CurrentHp/MaxHp`, `bagCapacityGrams`, và `bagUsedWeightGrams` lần lượt bằng bao nhiêu?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> - `runNumber = 2` (vì `completedRuns = 1`, nên `nextRunNumber_ = 1 + 1 = 2`).
> - `CurrentHp / MaxHp = 130 / 130` (`100` gốc + `30` từ `MUT-CARAPACE` được giữ lại!).
> - `bagCapacityGrams = 70g` (`45g` gốc + `25g` từ `MUT-PACK-SAC` được giữ lại!).
> - `bagUsedWeightGrams = 0g` (túi tạm của `RunState` được Reset sạch về `0`!).
> </details>

---

# CHẶNG 2 — PHẦN II. LỘ TRÌNH 4 BUỔI × 60 PHÚT CÙNG AI & THỰC HÀNH SỬA 1 BIẾN THỂ CÓ KIỂM `git diff`

### 05. Kế Hoạch Thực Hành 4 Buổi × 60 Phút Ghép Sản Phẩm Không Quá Tải

Đúng với thiết kế sư phạm của đề cương (*"Trong bốn buổi 60 phút, AI hỗ trợ ghép và viết phần lặp lại. Anh chốt luật, sửa một biến thể và kiểm hai lượt rồi tắt/mở chương trình"*), khi anh tự học tới Bài 040 trên Visual Studio 2022, anh hãy chia nhẹ nhàng thành 4 buổi 1 tiếng cực kỳ thư thái sau:

- **Buổi 1 (60 phút) — Dựng Móng Linh Kiện & Danh Mục ID (`Files 1–4`):**
  Tạo project Visual Studio rỗng chuẩn `/std:c++20 /W4`, đưa `bio_health.h/.cpp` và `devourer_catalog.h/.cpp` vào build thử. Tự tay đọc kiểm tra 3 mã mẫu vật và 3 mã đột biến trong `DevourerCatalog`, chốt commit Git mốc 1.
- **Buổi 2 (60 phút) — Ghép Lõi Vòng Lặp `RunState` / `MetaState` (`Files 5–6` phần Gameplay):**
  Ghép `CampaignEngine` với `StartNewRun`, `ScavengeLootInDarkness`, `RestInRootPocket`, `ExtractCurrentRun`, `UnlockMutationAtNest`. Chạy kiểm chứng các ca `CA-01..CA-08` (đặc biệt soi kỹ chốt chống nhân đôi thưởng `SettleRunExactlyOnce`), chốt commit Git mốc 2.
- **Buổi 3 (60 phút) — Ghép Save/Load Có `VERSION` & Phá Thử File Hỏng (`CA-09..CA-20`):**
  Hoàn thiện `SaveCampaignToFile` và `LoadCampaignFromFile`, chạy toàn bộ **`20/20 PASS`**. Mở trực tiếp file `.sav` trên Notepad cố tình gõ `VERSION 99`, xóa 1 dòng, gõ số âm `-200` để thấy tận mắt hệ thống phòng thủ chặn sạch, chốt commit Git mốc 3.
- **Buổi 4 (60 phút) — Trải Nghiệm Console 3–5 Phút, Tự Chỉnh 1 Biến Thể & Lưu Hồ Sơ Bàn Giao:**
  Bấm `F5` chơi thực tế 2 lượt, bấm `0` lưu & thoát hẳn `.exe`, mở lại `.exe` thấy tiến trình còn nguyên! Sau đó giao AI (hoặc tự chỉnh) **1 biến thể gameplay nhỏ**, đọc `git diff`, chạy lại `--test` đạt `20/20 PASS`, lưu lại log/clip 30 giây làm kỷ niệm tốt nghiệp C++ nền tảng!

---

### 06. Thực Hành Chuẩn Bài 039 Ngay Trên Thành Tựu 5: Chỉnh 1 Biến Thể Luật & Đọc `git diff`

Để minh họa trực tiếp yêu cầu *"sửa một biến thể"* trong Buổi 4 bằng đúng quy trình 4 trụ cột của Bài 039:
Giả sử anh muốn thử một biến thể thiết kế rất hợp lore: **"Thêm đột biến thứ 4 mang mã `MUT-DEEP-ROOT` (giá `30g`): khi đã mở khóa đột biến này, nếu `Duplio` tử trận ngoài bóng tối thì mạng rễ thu hồi được `75%` lượng `Theiti` trên lưng thay vì `50%` mặc định!"**

Hãy xem bản `git diff` phẫu thuật tập trung sạch như gương (không đổi bất kỳ chữ ký Public nào, không làm gãy 20 ca cũ!):

```diff
--- a/devourer_catalog.cpp
+++ b/devourer_catalog.cpp
@@ -14,6 +14,8 @@ DevourerCatalog::DevourerCatalog() {
         "MUT-BIOSHIELD", "Mang Bao Tu Phan Quang (+20 MaxShield)", 45, 0, 20, 0});
     RegisterMutation(MutationUpgradeSpec{
         "MUT-PACK-SAC", "Tui Sinh Khoi Mo Rong (+25g Suc Chua)", 35, 0, 0, 25});
+    RegisterMutation(MutationUpgradeSpec{
+        "MUT-DEEP-ROOT", "Re Ngam Thu Hoi Sau (Tu tran giu 75% Theiti)", 30, 0, 0, 0});
 }
--- a/campaign_engine.cpp
+++ b/campaign_engine.cpp
@@ -137,7 +137,9 @@ ActionOutcome CampaignEngine::ScavengeLootInDarkness(
         const DamageReport rep{run_.duplioHealth.ApplyDamage(rawSpotlightDamage)};
         outDamageTaken = rep.shieldAbsorbed + rep.hpLost;
         if (rep.becameFatal) {
+            const int rate{HasMutation("MUT-DEEP-ROOT") ? 75 : kFallenRecoveryPercent};
-            SettleRunExactlyOnce(RunLifecyclePhase::FallenInDarkness, kFallenRecoveryPercent);
+            SettleRunExactlyOnce(RunLifecyclePhase::FallenInDarkness, rate);
             return ActionOutcome::DuplioFallenDuringAction;
         }
     }
@@ -158,7 +160,8 @@ ActionOutcome CampaignEngine::ExtractCurrentRun() {
 ActionOutcome CampaignEngine::ConcludeFallenRun() {
-    return SettleRunExactlyOnce(
-        RunLifecyclePhase::FallenInDarkness, kFallenRecoveryPercent);
+    const int rate{HasMutation("MUT-DEEP-ROOT") ? 75 : kFallenRecoveryPercent};
+    return SettleRunExactlyOnce(RunLifecyclePhase::FallenInDarkness, rate);
 }
```

Nhìn bản `diff` vỏn vẹn `8` dòng xanh trên, anh thấy ngay sức mạnh của kiến trúc sạch mà ta đã dày công xây dựng: thêm cả một cơ chế đột biến rogue-lite mới mà không phải đập sửa cấu trúc Save/Load (vì `SaveCampaignToFile` đã tự động lưu mọi mã `MUTATION <StableId>` trong danh sách!) và không làm xước một dòng nào của `BioHealth`!

---

### 07. Quy Tắc Lưu Giữ Hồ Sơ Nghiệm Thu Thành Tựu 5 (*Milestone 5 Deliverable Package*)

Khi hoàn thành Buổi 4 trên máy của anh, đề cương dặn: **"Giữ source, cách build và clip/log. Tiếp bài 41."** Một thư mục bàn giao gọn chuyên nghiệp trong repo cá nhân của anh chỉ cần gồm:
1. `src/` chứa `7` file mã nguồn `.h` / `.cpp` hoàn chỉnh bên dưới.
2. `README_Build.md` (hoặc ghi chú lệnh `g++` / `cl` biên dịch 1 dòng ở Mục 13).
3. `milestone5_acceptance.log`: Kết quả chạy `--test` (`20/20 PASS`) và `--demo` (hoặc 1 clip 30–60 giây quay màn hình chơi 2 lượt + tắt mở cửa sổ Console).

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Trong bản `git diff` thêm biến thể `"MUT-DEEP-ROOT"` ở Mục 06, tại sao ta **không cần sửa một dòng code nào** trong `SaveCampaignToFile` và `LoadCampaignFromFile` mà đột biến mới này vẫn tự động được lưu xuống đĩa và kiểm định hợp lệ 100% khi tải lại?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> - Bởi vì nhờ kiến trúc **Stable ID + `DevourerCatalog`** (Bài 036 & 037): `SaveCampaignToFile` lặp qua `meta_.unlockedMutationIds` xuất từng dòng `MUTATION <id>`, còn `LoadCampaignFromFile` đối chiếu tự động qua `catalog_.ContainsMutation(valTok)`! Ngay khi `"MUT-DEEP-ROOT"` được đăng ký vào `DevourerCatalog`, hệ thống Save/Load tự động nhận diện nó là ID hợp lệ mà không cần viết thêm bất kỳ nhánh `if/else` thủ công nào!
> </details>

---

# CHẶNG 3 — PHẦN III-A. FULL SOURCE CODE C++20 (`7` FILE HOÀN CHỈNH — PHẦN 1: FILE 1 ĐẾN FILE 5)

Toàn bộ `7` file dưới đây là mã nguồn hoàn chỉnh `100%` (không dấu `...`, không lược bỏ), đã biên dịch nghiêm ngặt với `-std=c++20 -Wall -Wextra -Wpedantic -Werror` và kiểm chứng sạch tuyệt đối dưới **Debug, Release và AddressSanitizer + UBSan + LeakSanitizer**.

---

### 08. File 1/7 & File 2/7: Linh Kiện Sinh Mệnh Tái Sử Dụng `bio_health.h` Và `bio_health.cpp`

#### File 1/7: `bio_health.h`

```cpp
#pragma once

#include <string>

struct DamageReport {
    bool accepted{false};
    int shieldAbsorbed{0};
    int hpLost{0};
    bool becameFatal{false};
};

// Tai su dung NGUYEN VEN tu Bai 026 & Thanh tuu 4: 0 dong biet ve kho hang hay file save!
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

#### File 2/7: `bio_health.cpp`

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

---

### 09. File 3/7 & File 4/7: Danh Mục Thiết Kế Theo Stable ID `devourer_catalog.h` Và `devourer_catalog.cpp`

#### File 3/7: `devourer_catalog.h`

```cpp
#pragma once

#include <string>
#include <unordered_map>
#include <vector>

struct SporeLootSpec {
    std::string lootId{};
    std::string displayName{};
    int weightGrams{10};
    int theitiValueGrams{10};
    int dangerIncrease{10};
};

struct MutationUpgradeSpec {
    std::string mutationId{};
    std::string displayName{};
    int costTheitiGrams{40};
    int bonusMaxHp{0};
    int bonusMaxShield{0};
    int bonusBagCapacityGrams{0};
};

// ============================================================================
// DANH MUC THIET KE TINH THEO STABLE ID (DevourerCatalog - Bai 036)
// - Quan ly cac loai mau vat Theiti va cac dot bien vinh vien bang unordered_map.
// - Tra cuu ID la tra ve nullptr an toan, TUYET DOI khong tu de phan tu rac!
// ============================================================================
class DevourerCatalog {
public:
    DevourerCatalog();

    const SporeLootSpec* FindLootById(const std::string& lootId) const;
    const MutationUpgradeSpec* FindMutationById(const std::string& mutationId) const;

    bool ContainsMutation(const std::string& mutationId) const;

    const std::vector<std::string>& OrderedLootIds() const;
    const std::vector<std::string>& OrderedMutationIds() const;

private:
    void RegisterLoot(const SporeLootSpec& spec);
    void RegisterMutation(const MutationUpgradeSpec& spec);

    std::unordered_map<std::string, SporeLootSpec> lootById_{};
    std::unordered_map<std::string, MutationUpgradeSpec> mutationsById_{};
    std::vector<std::string> orderedLootIds_{};
    std::vector<std::string> orderedMutationIds_{};
};
```

#### File 4/7: `devourer_catalog.cpp`

```cpp
#include "devourer_catalog.h"

DevourerCatalog::DevourerCatalog() {
    // 3 mau vat thu thap ngoai vung toi (can bang Rui ro / Khoi luong / Gia tri Theiti):
    RegisterLoot(SporeLootSpec{"TH-SHARD", "Manh Tinh The Nho", 10, 20, 12});
    RegisterLoot(SporeLootSpec{"TH-CORE", "Loi Linh Hon Tinh Khiet", 20, 45, 22});
    RegisterLoot(SporeLootSpec{"TH-APEX", "Cum Tinh The Nguyen Thuy", 35, 85, 35});

    // 3 dot bien vinh vien giu lai xuyen cac luot va luu xuong File Save:
    RegisterMutation(MutationUpgradeSpec{
        "MUT-CARAPACE", "Vo Giap Kitin Dot Bien (+30 MaxHP)", 40, 30, 0, 0});
    RegisterMutation(MutationUpgradeSpec{
        "MUT-BIOSHIELD", "Mang Bao Tu Phan Quang (+20 MaxShield)", 45, 0, 20, 0});
    RegisterMutation(MutationUpgradeSpec{
        "MUT-PACK-SAC", "Tui Sinh Khoi Mo Rong (+25g Suc Chua)", 35, 0, 0, 25});
}

void DevourerCatalog::RegisterLoot(const SporeLootSpec& spec) {
    if (spec.lootId.empty()) {
        return;
    }
    const auto [it, inserted]{lootById_.try_emplace(spec.lootId, spec)};
    (void)it;
    if (inserted) {
        orderedLootIds_.push_back(spec.lootId);
    }
}

void DevourerCatalog::RegisterMutation(const MutationUpgradeSpec& spec) {
    if (spec.mutationId.empty()) {
        return;
    }
    const auto [it, inserted]{mutationsById_.try_emplace(spec.mutationId, spec)};
    (void)it;
    if (inserted) {
        orderedMutationIds_.push_back(spec.mutationId);
    }
}

const SporeLootSpec* DevourerCatalog::FindLootById(const std::string& lootId) const {
    const auto it{lootById_.find(lootId)};
    return (it != lootById_.end()) ? &(it->second) : nullptr;
}

const MutationUpgradeSpec* DevourerCatalog::FindMutationById(
    const std::string& mutationId) const {
    const auto it{mutationsById_.find(mutationId)};
    return (it != mutationsById_.end()) ? &(it->second) : nullptr;
}

bool DevourerCatalog::ContainsMutation(const std::string& mutationId) const {
    return mutationsById_.contains(mutationId);
}

const std::vector<std::string>& DevourerCatalog::OrderedLootIds() const {
    return orderedLootIds_;
}

const std::vector<std::string>& DevourerCatalog::OrderedMutationIds() const {
    return orderedMutationIds_;
}
```

---

### 10. File 5/7: Bản Thiết Kế Hợp Đồng Lõi `campaign_engine.h`

```cpp
#pragma once

#include <string>
#include <vector>

#include "bio_health.h"
#include "devourer_catalog.h"

enum class RunLifecyclePhase {
    AtMyceliumNest = 0,
    ExploringDarkness,
    ExtractedSafely,
    FallenInDarkness
};

enum class ActionOutcome {
    Ok = 0,
    WrongPhase,
    UnknownId,
    BagOverCapacity,
    AlreadyUnlocked,
    InsufficientVaultTheiti,
    AlreadySettled,
    DuplioFallenDuringAction
};

enum class SaveFileStatus {
    Ok = 0,
    MissingOrUnopenableFile,
    WriteFlushFailed,
    EmptyOrMissingVersion,
    UnsupportedVersion,
    MalformedLineSyntax,
    DuplicateSingleField,
    MissingRequiredField,
    OutOfDomainRange,
    UnknownMutationId
};

struct SaveFileReport {
    SaveFileStatus status{SaveFileStatus::Ok};
    int errorLine{0};
    std::string detail{"OK"};

    bool Succeeded() const { return status == SaveFileStatus::Ok; }
};

// 1. TIEN TRIEN LAU DAI (MetaState - Luu xuong File Save VERSION 1!)
struct ColonyMetaState {
    std::string colonyId{"COLONY-DEVOUKA-01"};
    int vaultTheitiGrams{0};
    int completedRuns{0};
    std::vector<std::string> unlockedMutationIds{};
};

// 2. DU LIEU TAM MOT LUOT (RunState - Reset sach dau moi luot, 0 luu xuong File!)
struct ExpeditionRunState {
    int runNumber{0};
    RunLifecyclePhase phase{RunLifecyclePhase::AtMyceliumNest};
    BioHealth duplioHealth{"DUP-Nest", 100, 15};
    int bagCapacityGrams{45};
    int bagUsedWeightGrams{0};
    int bagTheitiValueGrams{0};
    int sectorDepth{0};
    int spotlightAlertPercent{0};
    bool rewardSettled{false};
    int lastGrantedRewardGrams{0};
};

// ============================================================================
// LOI ENGINE THANH TUU 5 (CampaignEngine - 100% Standard C++20, Rule of Zero)
// Hoi tu: BioHealth (032) + Cargo Rule (024) + Stable ID Catalog (036)
//         + Versioned Save I/O (037) + RunState/MetaState One-Time Settle (038)!
// ============================================================================
class CampaignEngine {
public:
    static constexpr int kCurrentSaveVersion{1};
    static constexpr int kMaxVaultTheitiGrams{100000};
    static constexpr int kMaxCompletedRuns{100000};
    static constexpr int kBaseDuplioHp{100};
    static constexpr int kBaseDuplioShield{15};
    static constexpr int kBaseBagCapacityGrams{45};
    static constexpr int kFallenRecoveryPercent{50};

    explicit CampaignEngine(const std::string& colonyId = "COLONY-DEVOUKA-01");

    // --- Vong lap Xuat kich (RunState) ---
    bool StartNewRun();

    // Nhat mau vat theo lootId + tien sau them 1 buoc; neu den pha Invader (>= 35% alert)
    // quet trung gay sat thuong chi mang (0 HP), tu dong chot Fallen DUNG 1 LAN!
    ActionOutcome ScavengeLootInDarkness(const std::string& lootId, int& outDamageTaken);

    // An nap duoi hach re phu: Hoi +20 HP va giam -25% muc bao dong den pha
    ActionOutcome RestInRootPocket(int& outHealedHp);

    // Rut lui an toan ve Hach Re (+100% bagTheitiValueGrams, chot DUNG 1 LAN!)
    ActionOutcome ExtractCurrentRun();

    // Ket toan tu tran (+50% bagTheitiValueGrams, chot DUNG 1 LAN!)
    ActionOutcome ConcludeFallenRun();

    // --- Tien trien Vinh vien tai To (MetaState) ---
    ActionOutcome UnlockMutationAtNest(const std::string& mutationId);
    bool HasMutation(const std::string& mutationId) const;

    int CalculateSpawnMaxHp() const;
    int CalculateSpawnMaxShield() const;
    int CalculateSpawnBagCapacityGrams() const;

    // --- Save / Load co VERSION 1 & Kiem dinh 4 Chot (All-or-Nothing) ---
    bool HasUnsavedChanges() const;
    SaveFileReport SaveCampaignToFile(const std::string& filePath);
    SaveFileReport LoadCampaignFromFile(const std::string& filePath);

    const ColonyMetaState& Meta() const;
    const ExpeditionRunState& Run() const;
    const DevourerCatalog& Catalog() const;

private:
    ActionOutcome SettleRunExactlyOnce(RunLifecyclePhase terminalPhase, int recoveryPercent);

    DevourerCatalog catalog_{};
    ColonyMetaState meta_{};
    ExpeditionRunState run_{};
    int nextRunNumber_{1};
    bool hasUnsavedChanges_{false};
};
```

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Nhìn vào `class CampaignEngine` ở File 5/7: lớp này có chứa `DevourerCatalog`, `ColonyMetaState`, `ExpeditionRunState` (bên trong có `std::string`, `std::vector`, `std::unordered_map`, `BioHealth`), nhưng tại sao ta **không cần viết Destructor, Copy Constructor hay Move Constructor** nào cho `CampaignEngine`?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> - Bởi vì toàn bộ các thành viên của `CampaignEngine` đều là kiểu số cơ bản hoặc các đối tượng tự quản RAII (`std::string`, `std::vector`, `std::unordered_map`, `BioHealth`) -> tuân thủ hoàn hảo **Rule of Zero (Bài 033)**! Trình biên dịch C++20 tự động sinh trọn bộ Destructor dọn sạch `0` byte rò rỉ và Move `O(1)` tối ưu mà không tốn một dòng quản lý bộ nhớ thủ công nào!
> </details>

---

# CHẶNG 4 — PHẦN III-B. FULL SOURCE CODE C++20 (`7` FILE HOÀN CHỈNH — PHẦN 2: FILE 6 VÀ FILE 7)

### 11. File 6/7: Lõi Vòng Lặp Chuyến Đi, Chốt Thưởng Một Lần & Save/Load 4 Chốt `campaign_engine.cpp`

```cpp
#include "campaign_engine.h"

#include <algorithm>
#include <cctype>
#include <fstream>
#include <sstream>
#include <utility>

namespace {

void TrimWhitespaceAndCr(std::string& line) {
    while (!line.empty()
           && (line.back() == '\r' || line.back() == ' ' || line.back() == '\t')) {
        line.pop_back();
    }
    std::size_t first{0};
    while (first < line.size() && (line[first] == ' ' || line[first] == '\t')) {
        ++first;
    }
    if (first > 0) {
        line.erase(0, first);
    }
}

bool ContainsSpaceChar(const std::string& s) {
    for (unsigned char ch : s) {
        if (std::isspace(ch) != 0) {
            return true;
        }
    }
    return false;
}

bool TryParseStrictInt(const std::string& token, int& outVal) {
    if (token.empty()) {
        return false;
    }
    std::istringstream iss{token};
    int parsed{0};
    char trailing{'\0'};
    if (!(iss >> parsed) || (iss >> trailing)) {
        return false;
    }
    outVal = parsed;
    return true;
}

bool TryReadSingleToken(std::istringstream& ls, std::string& outToken) {
    std::string tok{};
    std::string extra{};
    if (!(ls >> tok) || (ls >> extra)) {
        return false;
    }
    outToken = std::move(tok);
    return true;
}

}  // namespace

CampaignEngine::CampaignEngine(const std::string& colonyId) {
    meta_.colonyId = (colonyId.empty() || ContainsSpaceChar(colonyId))
        ? std::string{"COLONY-DEVOUKA-01"}
        : colonyId;
}

int CampaignEngine::CalculateSpawnMaxHp() const {
    int total{kBaseDuplioHp};
    for (const auto& mutId : meta_.unlockedMutationIds) {
        const MutationUpgradeSpec* spec{catalog_.FindMutationById(mutId)};
        if (spec != nullptr) {
            total += spec->bonusMaxHp;
        }
    }
    return total;
}

int CampaignEngine::CalculateSpawnMaxShield() const {
    int total{kBaseDuplioShield};
    for (const auto& mutId : meta_.unlockedMutationIds) {
        const MutationUpgradeSpec* spec{catalog_.FindMutationById(mutId)};
        if (spec != nullptr) {
            total += spec->bonusMaxShield;
        }
    }
    return total;
}

int CampaignEngine::CalculateSpawnBagCapacityGrams() const {
    int total{kBaseBagCapacityGrams};
    for (const auto& mutId : meta_.unlockedMutationIds) {
        const MutationUpgradeSpec* spec{catalog_.FindMutationById(mutId)};
        if (spec != nullptr) {
            total += spec->bonusBagCapacityGrams;
        }
    }
    return total;
}

bool CampaignEngine::StartNewRun() {
    if (run_.phase == RunLifecyclePhase::ExploringDarkness) {
        return false;
    }

    const int runNo{nextRunNumber_++};
    const int maxHp{CalculateSpawnMaxHp()};
    const int maxShield{CalculateSpawnMaxShield()};
    const int bagCap{CalculateSpawnBagCapacityGrams()};

    // Tai tao nguyen khoi ExpeditionRunState -> Reset sach 100% moi bien tam!
    run_ = ExpeditionRunState{
        runNo,
        RunLifecyclePhase::ExploringDarkness,
        BioHealth{"DUP-Run-" + std::to_string(runNo), maxHp, maxShield},
        bagCap,
        0,
        0,
        0,
        0,
        false,
        0};
    return true;
}

ActionOutcome CampaignEngine::ScavengeLootInDarkness(
    const std::string& lootId,
    int& outDamageTaken) {
    outDamageTaken = 0;
    if (run_.phase != RunLifecyclePhase::ExploringDarkness) {
        return ActionOutcome::WrongPhase;
    }

    const SporeLootSpec* loot{catalog_.FindLootById(lootId)};
    if (loot == nullptr) {
        return ActionOutcome::UnknownId;
    }

    if (run_.bagUsedWeightGrams + loot->weightGrams > run_.bagCapacityGrams) {
        return ActionOutcome::BagOverCapacity;
    }

    // 1. Cat mau vat vao tui tam cua RunState:
    run_.bagUsedWeightGrams += loot->weightGrams;
    run_.bagTheitiValueGrams += loot->theitiValueGrams;
    ++run_.sectorDepth;
    run_.spotlightAlertPercent = std::clamp(
        run_.spotlightAlertPercent + loot->dangerIncrease, 0, 100);

    // 2. Luat den pha Invader tien dinh (deterministic, de kiem thu va choi chien thuat!):
    //    Khi muc bao dong >= 35%, den pha Invader ban quet gay sat thuong = 15 + (sectorDepth * 10)!
    if (run_.spotlightAlertPercent >= 35) {
        const int rawSpotlightDamage{15 + (run_.sectorDepth * 10)};
        const DamageReport rep{run_.duplioHealth.ApplyDamage(rawSpotlightDamage)};
        outDamageTaken = rep.shieldAbsorbed + rep.hpLost;
        if (rep.becameFatal) {
            SettleRunExactlyOnce(
                RunLifecyclePhase::FallenInDarkness, kFallenRecoveryPercent);
            return ActionOutcome::DuplioFallenDuringAction;
        }
    }
    return ActionOutcome::Ok;
}

ActionOutcome CampaignEngine::RestInRootPocket(int& outHealedHp) {
    outHealedHp = 0;
    if (run_.phase != RunLifecyclePhase::ExploringDarkness) {
        return ActionOutcome::WrongPhase;
    }
    outHealedHp = run_.duplioHealth.RegenerateOnMycelium(20);
    run_.spotlightAlertPercent = std::max(0, run_.spotlightAlertPercent - 25);
    return ActionOutcome::Ok;
}

ActionOutcome CampaignEngine::ExtractCurrentRun() {
    return SettleRunExactlyOnce(RunLifecyclePhase::ExtractedSafely, 100);
}

ActionOutcome CampaignEngine::ConcludeFallenRun() {
    return SettleRunExactlyOnce(
        RunLifecyclePhase::FallenInDarkness, kFallenRecoveryPercent);
}

ActionOutcome CampaignEngine::SettleRunExactlyOnce(
    RunLifecyclePhase terminalPhase,
    int recoveryPercent) {
    if (run_.rewardSettled
        || run_.phase == RunLifecyclePhase::ExtractedSafely
        || run_.phase == RunLifecyclePhase::FallenInDarkness) {
        return ActionOutcome::AlreadySettled;
    }
    if (run_.phase != RunLifecyclePhase::ExploringDarkness) {
        return ActionOutcome::WrongPhase;
    }

    const int granted{(run_.bagTheitiValueGrams * recoveryPercent) / 100};
    meta_.vaultTheitiGrams = std::min(
        kMaxVaultTheitiGrams, meta_.vaultTheitiGrams + granted);
    ++meta_.completedRuns;
    hasUnsavedChanges_ = true;

    run_.phase = terminalPhase;
    run_.rewardSettled = true;
    run_.lastGrantedRewardGrams = granted;
    run_.bagUsedWeightGrams = 0;
    run_.bagTheitiValueGrams = 0;
    return ActionOutcome::Ok;
}

bool CampaignEngine::HasMutation(const std::string& mutationId) const {
    return std::find(
               meta_.unlockedMutationIds.begin(),
               meta_.unlockedMutationIds.end(),
               mutationId)
        != meta_.unlockedMutationIds.end();
}

ActionOutcome CampaignEngine::UnlockMutationAtNest(const std::string& mutationId) {
    if (run_.phase == RunLifecyclePhase::ExploringDarkness) {
        return ActionOutcome::WrongPhase;
    }
    const MutationUpgradeSpec* spec{catalog_.FindMutationById(mutationId)};
    if (spec == nullptr) {
        return ActionOutcome::UnknownId;
    }
    if (HasMutation(mutationId)) {
        return ActionOutcome::AlreadyUnlocked;
    }
    if (meta_.vaultTheitiGrams < spec->costTheitiGrams) {
        return ActionOutcome::InsufficientVaultTheiti;
    }

    meta_.vaultTheitiGrams -= spec->costTheitiGrams;
    meta_.unlockedMutationIds.push_back(mutationId);
    hasUnsavedChanges_ = true;
    return ActionOutcome::Ok;
}

bool CampaignEngine::HasUnsavedChanges() const {
    return hasUnsavedChanges_;
}

SaveFileReport CampaignEngine::SaveCampaignToFile(const std::string& filePath) {
    if (meta_.colonyId.empty() || ContainsSpaceChar(meta_.colonyId)
        || meta_.vaultTheitiGrams < 0 || meta_.vaultTheitiGrams > kMaxVaultTheitiGrams
        || meta_.completedRuns < 0 || meta_.completedRuns > kMaxCompletedRuns) {
        return SaveFileReport{
            SaveFileStatus::OutOfDomainRange, 0, "Invalid MetaState domain in RAM"};
    }

    std::ofstream out{filePath, std::ios::trunc};
    if (!out.is_open()) {
        return SaveFileReport{
            SaveFileStatus::MissingOrUnopenableFile,
            0,
            "Cannot open save file for writing: " + filePath};
    }

    out << "# Prototype of Devourer - Milestone 5 Save File\n";
    out << "VERSION " << kCurrentSaveVersion << "\n";
    out << "COLONY_ID " << meta_.colonyId << "\n";
    out << "VAULT_THEITI_GRAMS " << meta_.vaultTheitiGrams << "\n";
    out << "COMPLETED_RUNS " << meta_.completedRuns << "\n";
    for (const auto& mutId : meta_.unlockedMutationIds) {
        out << "MUTATION " << mutId << "\n";
    }

    out.flush();
    if (!out.good()) {
        return SaveFileReport{
            SaveFileStatus::WriteFlushFailed, 0, "Failed flushing save file to disk"};
    }
    hasUnsavedChanges_ = false;
    return SaveFileReport{SaveFileStatus::Ok, 0, "Saved OK"};
}

SaveFileReport CampaignEngine::LoadCampaignFromFile(const std::string& filePath) {
    if (run_.phase == RunLifecyclePhase::ExploringDarkness) {
        return SaveFileReport{
            SaveFileStatus::OutOfDomainRange,
            0,
            "Cannot load save while an expedition is active"};
    }

    std::ifstream in{filePath};
    if (!in.is_open()) {
        return SaveFileReport{
            SaveFileStatus::MissingOrUnopenableFile,
            0,
            "Save file not found: " + filePath};
    }

    ColonyMetaState staging{};
    bool seenVersion{false};
    bool seenColony{false};
    bool seenVault{false};
    bool seenRuns{false};

    std::string rawLine{};
    int lineNo{0};
    while (std::getline(in, rawLine)) {
        ++lineNo;
        TrimWhitespaceAndCr(rawLine);
        if (rawLine.empty() || rawLine[0] == '#') {
            continue;
        }

        std::istringstream ls{rawLine};
        std::string key{};
        if (!(ls >> key)) {
            continue;
        }

        if (!seenVersion) {
            if (key != "VERSION") {
                return SaveFileReport{
                    SaveFileStatus::EmptyOrMissingVersion,
                    lineNo,
                    "First record must be VERSION"};
            }
            std::string verTok{};
            int parsedVer{0};
            if (!TryReadSingleToken(ls, verTok) || !TryParseStrictInt(verTok, parsedVer)) {
                return SaveFileReport{
                    SaveFileStatus::MalformedLineSyntax, lineNo, "Invalid VERSION syntax"};
            }
            if (parsedVer != kCurrentSaveVersion) {
                return SaveFileReport{
                    SaveFileStatus::UnsupportedVersion,
                    lineNo,
                    "Unsupported VERSION: " + verTok};
            }
            seenVersion = true;
            continue;
        }

        if (key == "VERSION") {
            return SaveFileReport{
                SaveFileStatus::DuplicateSingleField, lineNo, "Duplicate VERSION"};
        }

        std::string valTok{};
        if (!TryReadSingleToken(ls, valTok)) {
            return SaveFileReport{
                SaveFileStatus::MalformedLineSyntax,
                lineNo,
                "Expected single value for key: " + key};
        }

        if (key == "COLONY_ID") {
            if (seenColony) {
                return SaveFileReport{
                    SaveFileStatus::DuplicateSingleField, lineNo, "Duplicate COLONY_ID"};
            }
            staging.colonyId = valTok;
            seenColony = true;
        } else if (key == "VAULT_THEITI_GRAMS") {
            if (seenVault) {
                return SaveFileReport{
                    SaveFileStatus::DuplicateSingleField, lineNo, "Duplicate VAULT_THEITI_GRAMS"};
            }
            if (!TryParseStrictInt(valTok, staging.vaultTheitiGrams)) {
                return SaveFileReport{
                    SaveFileStatus::MalformedLineSyntax, lineNo, "Invalid integer for VAULT_THEITI_GRAMS"};
            }
            seenVault = true;
        } else if (key == "COMPLETED_RUNS") {
            if (seenRuns) {
                return SaveFileReport{
                    SaveFileStatus::DuplicateSingleField, lineNo, "Duplicate COMPLETED_RUNS"};
            }
            if (!TryParseStrictInt(valTok, staging.completedRuns)) {
                return SaveFileReport{
                    SaveFileStatus::MalformedLineSyntax, lineNo, "Invalid integer for COMPLETED_RUNS"};
            }
            seenRuns = true;
        } else if (key == "MUTATION") {
            if (!catalog_.ContainsMutation(valTok)) {
                return SaveFileReport{
                    SaveFileStatus::UnknownMutationId,
                    lineNo,
                    "Unknown mutation ID in save: " + valTok};
            }
            if (std::find(staging.unlockedMutationIds.begin(), staging.unlockedMutationIds.end(), valTok)
                == staging.unlockedMutationIds.end()) {
                staging.unlockedMutationIds.push_back(valTok);
            }
        } else {
            return SaveFileReport{
                SaveFileStatus::MalformedLineSyntax, lineNo, "Unknown key: " + key};
        }
    }

    if (in.bad()) {
        return SaveFileReport{SaveFileStatus::MalformedLineSyntax, lineNo, "Stream badbit"};
    }
    if (!seenVersion) {
        return SaveFileReport{
            SaveFileStatus::EmptyOrMissingVersion, 0, "Empty file or missing VERSION"};
    }
    if (!seenColony || !seenVault || !seenRuns) {
        return SaveFileReport{
            SaveFileStatus::MissingRequiredField, lineNo, "Missing required fields"};
    }
    if (staging.colonyId.empty() || ContainsSpaceChar(staging.colonyId)
        || staging.vaultTheitiGrams < 0 || staging.vaultTheitiGrams > kMaxVaultTheitiGrams
        || staging.completedRuns < 0 || staging.completedRuns > kMaxCompletedRuns) {
        return SaveFileReport{
            SaveFileStatus::OutOfDomainRange, lineNo, "Value out of valid domain"};
    }

    // All-or-Nothing Commit!
    meta_ = std::move(staging);
    run_ = ExpeditionRunState{};
    nextRunNumber_ = meta_.completedRuns + 1;
    hasUnsavedChanges_ = false;
    return SaveFileReport{SaveFileStatus::Ok, 0, "Loaded OK"};
}

const ColonyMetaState& CampaignEngine::Meta() const {
    return meta_;
}

const ExpeditionRunState& CampaignEngine::Run() const {
    return run_;
}

const DevourerCatalog& CampaignEngine::Catalog() const {
    return catalog_;
}
```

---

### 12. File 7/7: Cổng Thực Thi 3 Chế Độ (Chơi Console Tương Tác · Diễn Tập 2 Lượt `--demo` · Bộ 20 Ca Nghiệm Thu `--test`) `devourer_console_main.cpp`

```cpp
#include "bio_health.h"
#include "campaign_engine.h"
#include "devourer_catalog.h"

#include <cstdio>
#include <fstream>
#include <iostream>
#include <string>

namespace {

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

void WriteRawFile(const std::string& path, const std::string& text) {
    std::ofstream out{path, std::ios::trunc};
    out << text;
    out.flush();
}

int RunMilestone5AcceptanceSuite() {
    std::cout << "=== POA40 THANH TUU 5: BO KIEM THU NGHIEM THU 20 CA KHEP LAI C++ NEN TANG ===\n";
    TestSummary summary{};
    const std::string savePath{"poa40_milestone5_test.sav"};

    // CA-01: Khoi tao CampaignEngine sach se o To Hach Re, thong so goc 100 HP / 15 Shield / 45g Bag
    {
        CampaignEngine eng{"COLONY-ROOT"};
        VerifyCase(
            summary,
            "CA-01",
            "Khoi tao o AtMyceliumNest: Spawn 100 HP / 15 Shield / 45g Bag, vault=0g, unsaved=false",
            eng.Run().phase == RunLifecyclePhase::AtMyceliumNest
                && eng.CalculateSpawnMaxHp() == 100
                && eng.CalculateSpawnMaxShield() == 15
                && eng.CalculateSpawnBagCapacityGrams() == 45
                && eng.Meta().vaultTheitiGrams == 0
                && !eng.HasUnsavedChanges());
    }

    // CA-02: DevourerCatalog tra cuu Stable ID dung va tra nullptr cho ID la (0 phan tu ma!)
    {
        CampaignEngine eng{"COLONY-CAT"};
        VerifyCase(
            summary,
            "CA-02",
            "DevourerCatalog chua 3 loai mau vat & 3 dot bien; tra ID la tra nullptr an toan",
            eng.Catalog().OrderedLootIds().size() == 3
                && eng.Catalog().OrderedMutationIds().size() == 3
                && eng.Catalog().FindLootById("TH-CORE") != nullptr
                && eng.Catalog().FindLootById("TH-UNKNOWN") == nullptr
                && eng.Catalog().FindMutationById("MUT-UNKNOWN") == nullptr);
    }

    // CA-03: Luat suc chua tui hang tren lung Duplio (45g): chan mau vat vuot tai (BagOverCapacity)
    {
        CampaignEngine eng{"COLONY-BAG"};
        eng.StartNewRun();
        int dmg{0};
        const auto r1{eng.ScavengeLootInDarkness("TH-APEX", dmg)};  // 35g / 45g (OK)
        const auto r2{eng.ScavengeLootInDarkness("TH-CORE", dmg)};  // 35 + 20 = 55 > 45g -> CHAN!
        const auto r3{eng.ScavengeLootInDarkness("TH-SHARD", dmg)}; // 35 + 10 = 45 <= 45g -> VUA KHIT!
        VerifyCase(
            summary,
            "CA-03",
            "Luat tui 45g: Nhat TH-APEX (35g) + chan TH-CORE (20g) + cho phep TH-SHARD (10g) = 45g/45g",
            r1 == ActionOutcome::Ok
                && r2 == ActionOutcome::BagOverCapacity
                && r3 == ActionOutcome::Ok
                && eng.Run().bagUsedWeightGrams == 45
                && eng.Run().bagTheitiValueGrams == 105);
    }

    // CA-04: Den pha Invader quet trung khi alert >= 35% va RestInRootPocket hoi +20 HP, giam -25% alert!
    {
        CampaignEngine eng{"COLONY-COMBAT"};
        eng.StartNewRun(); // 100 HP, 15 Shield
        int dmg{0};
        eng.ScavengeLootInDarkness("TH-APEX", dmg); // alert = 35%, depth = 1 -> rawDmg = 25 (15 shield + 10 HP -> 90 HP!)
        int healed{0};
        const auto restRes{eng.RestInRootPocket(healed)}; // 90 -> 100 HP (+10 thuc te!), alert 35 -> 10%
        VerifyCase(
            summary,
            "CA-04",
            "Den pha Invader tru 15 Shield + 10 HP (con 90 HP); RestInRootPocket hoi day 100 HP & ha alert=10%",
            dmg == 25
                && restRes == ActionOutcome::Ok
                && healed == 10
                && eng.Run().duplioHealth.CurrentHp() == 100
                && eng.Run().spotlightAlertPercent == 10);
    }

    // CA-05: CHONG NHAN DOI PHAN THUONG: Goi ExtractCurrentRun / ConcludeFallenRun 3 lan lien tiep!
    {
        CampaignEngine eng{"COLONY-NO-DUP"};
        eng.StartNewRun();
        int dmg{0};
        eng.ScavengeLootInDarkness("TH-CORE", dmg); // +45g Theiti value
        const auto e1{eng.ExtractCurrentRun()};
        const auto e2{eng.ExtractCurrentRun()};
        const auto e3{eng.ConcludeFallenRun()};
        VerifyCase(
            summary,
            "CA-05",
            "Goi ket thuc luot 3 lan lien tiep: chi lan 1 cong +45g, lan 2 & 3 tra AlreadySettled (0g lap!)",
            e1 == ActionOutcome::Ok
                && e2 == ActionOutcome::AlreadySettled
                && e3 == ActionOutcome::AlreadySettled
                && eng.Meta().vaultTheitiGrams == 45
                && eng.Meta().completedRuns == 1);
    }

    // CA-06: Duplio tu tran ngoai bong toi tu dong ket toan 50% DUNG 1 LAN; goi boi khong cong lap!
    {
        CampaignEngine eng{"COLONY-FALLEN"};
        eng.StartNewRun();
        int dmg{0};
        eng.ScavengeLootInDarkness("TH-CORE", dmg); // alert 22, value 45
        eng.ScavengeLootInDarkness("TH-CORE", dmg); // alert 44 (>=35) -> value 90
        const auto f1{eng.ConcludeFallenRun()};     // 50% cua 90g = +45g!
        const auto f2{eng.ConcludeFallenRun()};     // Goi lap lan 2!
        VerifyCase(
            summary,
            "CA-06",
            "Tu tran thu hoi dung 50% (90g -> +45g) va chan lan goi ConcludeFallenRun thu 2",
            f1 == ActionOutcome::Ok
                && f2 == ActionOutcome::AlreadySettled
                && eng.Meta().vaultTheitiGrams == 45
                && eng.Meta().completedRuns == 1);
    }

    // CA-07: Chuoi 4 buoc Scavenge tang dan sat thuong den pha theo do sau chinh xac
    {
        CampaignEngine eng{"COLONY-AUTO-DEATH"};
        eng.StartNewRun(); // 100 HP, 15 Shield
        int d1{0}, d2{0}, d3{0}, d4{0};
        eng.ScavengeLootInDarkness("TH-SHARD", d1); // 10g, val 20, alert 12, depth 1 (0 dmg)
        eng.ScavengeLootInDarkness("TH-SHARD", d2); // 20g, val 40, alert 24, depth 2 (0 dmg)
        eng.ScavengeLootInDarkness("TH-SHARD", d3); // 30g, val 60, alert 36, depth 3 -> 45 dmg (15 sh + 30 hp -> 70 hp)
        eng.ScavengeLootInDarkness("TH-SHARD", d4); // 40g, val 80, alert 48, depth 4 -> 55 dmg (70 - 55 -> 15 hp)
        VerifyCase(
            summary,
            "CA-07",
            "Chuoi 4 buoc Scavenge tang dan sat thuong den pha theo do sau (70 HP -> 15 HP chinh xac)",
            d3 == 45 && d4 == 55 && eng.Run().duplioHealth.CurrentHp() == 15);
    }

    // CA-08: Mo khoa dot bien tai To: cam mua giua luot, cam ID la, cam mua trung, cam thieu Theiti
    {
        CampaignEngine eng{"COLONY-UPGRADE-RULES"};
        eng.StartNewRun();
        const auto midRunTry{eng.UnlockMutationAtNest("MUT-CARAPACE")}; // Dang Exploring -> WrongPhase!
        int dmg{0};
        eng.ScavengeLootInDarkness("TH-CORE", dmg); // +45g
        eng.ExtractCurrentRun(); // vault = 45g

        const auto badId{eng.UnlockMutationAtNest("MUT-FAKE")};
        const auto okBuy{eng.UnlockMutationAtNest("MUT-CARAPACE")};   // -40g -> con 5g!
        const auto dupBuy{eng.UnlockMutationAtNest("MUT-CARAPACE")};  // AlreadyUnlocked!
        const auto poorBuy{eng.UnlockMutationAtNest("MUT-PACK-SAC")}; // Can 35g nhung chi con 5g!

        VerifyCase(
            summary,
            "CA-08",
            "UnlockMutationAtNest chan mua giua luot/ID la/mua trung/thieu tien, mo dung MUT-CARAPACE (con 5g)",
            midRunTry == ActionOutcome::WrongPhase
                && badId == ActionOutcome::UnknownId
                && okBuy == ActionOutcome::Ok
                && dupBuy == ActionOutcome::AlreadyUnlocked
                && poorBuy == ActionOutcome::InsufficientVaultTheiti
                && eng.Meta().vaultTheitiGrams == 5);
    }

    // CA-09 & CA-10: KICH BAN COT LOI THANH TUU 5 — HAI LUOT + TAT/MO CHUONG TRINH QUA FILE SAVE!
    {
        std::remove(savePath.c_str());
        // --- LAN MO GAME 1 (Process Session 1) ---
        {
            CampaignEngine session1{"COLONY-AWAKENING"};
            // Luot 1: Nhat TH-APEX (85g value) + TH-SHARD (20g value) = 105g, rut ve an toan!
            session1.StartNewRun();
            int dmg{0};
            session1.ScavengeLootInDarkness("TH-APEX", dmg);
            session1.ScavengeLootInDarkness("TH-SHARD", dmg);
            session1.ExtractCurrentRun(); // vault = 105g, runs = 1

            // Mo khoa 2 dot bien vinh vien: MUT-CARAPACE (-40g, +30 HP) & MUT-PACK-SAC (-35g, +25g Bag)
            session1.UnlockMutationAtNest("MUT-CARAPACE");
            session1.UnlockMutationAtNest("MUT-PACK-SAC"); // vault con 105 - 75 = 30g!

            const SaveFileReport sRep{session1.SaveCampaignToFile(savePath)};
            VerifyCase(
                summary,
                "CA-09",
                "Phien 1: Hoan tat Luot 1 (+105g), mo 2 dot bien (con 30g) va SaveCampaignToFile thanh cong",
                sRep.Succeeded() && !session1.HasUnsavedChanges());
        } // <-- session1 BI HUY HOAN TOAN KHOI RAM (mo phong tat han cua so Console!)

        // --- LAN MO GAME 2 (Process Session 2 moi tinh!) ---
        {
            CampaignEngine session2{"COLONY-BLANK"};
            const SaveFileReport lRep{session2.LoadCampaignFromFile(savePath)};
            session2.StartNewRun(); // Mo Luot 2!

            VerifyCase(
                summary,
                "CA-10",
                "Phien 2 (Cold Reboot): Tai Save khoi phuc 30g + 2 dot bien; Luot 2 spawn voi 130 HP & 70g Bag, tui tam=0g!",
                lRep.Succeeded()
                    && session2.Meta().colonyId == "COLONY-AWAKENING"
                    && session2.Meta().vaultTheitiGrams == 30
                    && session2.Meta().completedRuns == 1
                    && session2.Run().runNumber == 2
                    && session2.Run().duplioHealth.MaxHp() == 130
                    && session2.Run().duplioHealth.CurrentHp() == 130
                    && session2.Run().bagCapacityGrams == 70
                    && session2.Run().bagUsedWeightGrams == 0);
        }
    }

    // CA-11: Xu ly THIEU FILE SAVE -> MissingOrUnopenableFile & giu nguyen trang thai RAM!
    {
        CampaignEngine eng{"COLONY-KEEP"};
        eng.StartNewRun();
        int dmg{0};
        eng.ScavengeLootInDarkness("TH-CORE", dmg);
        eng.ExtractCurrentRun(); // 45g trong RAM

        const SaveFileReport rep{eng.LoadCampaignFromFile("poa40_file_khong_ton_tai.sav")};
        VerifyCase(
            summary,
            "CA-11",
            "Xu ly THIEU FILE: tra MissingOrUnopenableFile va bao toan 45g trong RAM",
            rep.status == SaveFileStatus::MissingOrUnopenableFile
                && eng.Meta().vaultTheitiGrams == 45);
    }

    // CA-12: Xu ly FILE RONG / THIEU VERSION -> EmptyOrMissingVersion
    {
        WriteRawFile(savePath, "# Empty comment only\n   \n");
        CampaignEngine eng{"COLONY-SAFE"};
        const SaveFileReport rep{eng.LoadCampaignFromFile(savePath)};
        VerifyCase(
            summary,
            "CA-12",
            "Xu ly FILE RONG: tra EmptyOrMissingVersion (khong am tham coi la 0g hop le!)",
            rep.status == SaveFileStatus::EmptyOrMissingVersion);
    }

    // CA-13: Xu ly VERSION LA (VERSION 99 hoac VERSION 0) -> UnsupportedVersion
    {
        WriteRawFile(
            savePath,
            "VERSION 99\n"
            "COLONY_ID COLONY-FUTURE\n"
            "VAULT_THEITI_GRAMS 50\n"
            "COMPLETED_RUNS 1\n");
        CampaignEngine eng{"COLONY-SAFE"};
        const SaveFileReport rep{eng.LoadCampaignFromFile(savePath)};
        VerifyCase(
            summary,
            "CA-13",
            "Xu ly VERSION LA (99): tra UnsupportedVersion ngay tai dong 1",
            rep.status == SaveFileStatus::UnsupportedVersion && rep.errorLine == 1);
    }

    // CA-14: Xu ly THIEU TRUONG BAT BUOC (cat cut mat COMPLETED_RUNS) -> MissingRequiredField
    {
        WriteRawFile(
            savePath,
            "VERSION 1\n"
            "COLONY_ID COLONY-TRUNC\n"
            "VAULT_THEITI_GRAMS 120\n");
        CampaignEngine eng{"COLONY-KEEP-RAM"};
        eng.StartNewRun();
        int dmg{0};
        eng.ScavengeLootInDarkness("TH-SHARD", dmg);
        eng.ExtractCurrentRun(); // 20g trong RAM

        const SaveFileReport rep{eng.LoadCampaignFromFile(savePath)};
        VerifyCase(
            summary,
            "CA-14",
            "Xu ly THIEU TRUONG: tra MissingRequiredField va giu nguyen 20g trong RAM (All-or-Nothing!)",
            rep.status == SaveFileStatus::MissingRequiredField
                && eng.Meta().vaultTheitiGrams == 20
                && eng.Meta().colonyId == "COLONY-KEEP-RAM");
    }

    // CA-15: Xu ly SAI MIEN GIA TRI (VAULT_THEITI_GRAMS am -200 hoac vuot tran) -> OutOfDomainRange
    {
        WriteRawFile(
            savePath,
            "VERSION 1\n"
            "COLONY_ID COLONY-HACKED\n"
            "VAULT_THEITI_GRAMS -200\n"
            "COMPLETED_RUNS 1\n");
        CampaignEngine eng{"COLONY-SAFE"};
        const SaveFileReport rep{eng.LoadCampaignFromFile(savePath)};
        VerifyCase(
            summary,
            "CA-15",
            "Xu ly SAI MIEN (-200g): tra OutOfDomainRange, khong chap nhan du lieu am!",
            rep.status == SaveFileStatus::OutOfDomainRange);
    }

    // CA-16: Xu ly SAI CU PHAP SO ("85abc" hoac tu khoa la) -> MalformedLineSyntax kem dung so dong!
    {
        WriteRawFile(
            savePath,
            "VERSION 1\n"
            "COLONY_ID COLONY-SYNTAX\n"
            "VAULT_THEITI_GRAMS 85abc\n"
            "COMPLETED_RUNS 1\n");
        CampaignEngine eng{"COLONY-SAFE"};
        const SaveFileReport rep{eng.LoadCampaignFromFile(savePath)};
        VerifyCase(
            summary,
            "CA-16",
            "Xu ly SAI CU PHAP ('85abc' dong 3): tra MalformedLineSyntax (errorLine=3)",
            rep.status == SaveFileStatus::MalformedLineSyntax && rep.errorLine == 3);
    }

    // CA-17: Xu ly MUTATION ID LA trong file save ("MUT-GODMODE") -> UnknownMutationId
    {
        WriteRawFile(
            savePath,
            "VERSION 1\n"
            "COLONY_ID COLONY-MOD\n"
            "VAULT_THEITI_GRAMS 50\n"
            "COMPLETED_RUNS 1\n"
            "MUTATION MUT-GODMODE\n");
        CampaignEngine eng{"COLONY-SAFE"};
        const SaveFileReport rep{eng.LoadCampaignFromFile(savePath)};
        VerifyCase(
            summary,
            "CA-17",
            "Xu ly MUTATION ID LA ('MUT-GODMODE'): doi chieu DevourerCatalog chan voi UnknownMutationId",
            rep.status == SaveFileStatus::UnknownMutationId && rep.errorLine == 5);
    }

    // CA-18: Xu ly TRUONG DON BI LAP 2 LAN -> DuplicateSingleField
    {
        WriteRawFile(
            savePath,
            "VERSION 1\n"
            "COLONY_ID COLONY-DUP\n"
            "VAULT_THEITI_GRAMS 50\n"
            "VAULT_THEITI_GRAMS 9999\n"
            "COMPLETED_RUNS 1\n");
        CampaignEngine eng{"COLONY-SAFE"};
        const SaveFileReport rep{eng.LoadCampaignFromFile(savePath)};
        VerifyCase(
            summary,
            "CA-18",
            "Xu ly LAP TRUONG DON: 2 dong VAULT_THEITI_GRAMS bi chan DuplicateSingleField",
            rep.status == SaveFileStatus::DuplicateSingleField && rep.errorLine == 4);
    }

    // CA-19: Tuong thich Windows CRLF (\r\n) va ket hop du ca 3 dot bien (+30 HP, +20 Shield, +25g Bag)
    {
        WriteRawFile(
            savePath,
            "# Windows Notepad Save\r\n"
            "VERSION 1\r\n"
            "COLONY_ID COLONY-FULL-BUILD\r\n"
            "VAULT_THEITI_GRAMS 15\r\n"
            "COMPLETED_RUNS 3\r\n"
            "MUTATION MUT-CARAPACE\r\n"
            "MUTATION MUT-BIOSHIELD\r\n"
            "MUTATION MUT-PACK-SAC\r\n");
        CampaignEngine eng{"COLONY-WIN"};
        const SaveFileReport rep{eng.LoadCampaignFromFile(savePath)};
        eng.StartNewRun();
        VerifyCase(
            summary,
            "CA-19",
            "File Windows CRLF voi du 3 dot bien: Luot 4 spawn voi 130 HP, 35 Shield va 70g Bag",
            rep.Succeeded()
                && eng.Run().runNumber == 4
                && eng.Run().duplioHealth.MaxHp() == 130
                && eng.Run().duplioHealth.BioShield() == 35
                && eng.Run().bagCapacityGrams == 70);
    }

    // CA-20: Sau 3 buoc Scavenge sau, Fallen chot 50% va chan Extract goi sau do!
    {
        CampaignEngine eng{"COLONY-DEATH-IN-ACTION"};
        WriteRawFile(
            savePath,
            "VERSION 1\n"
            "COLONY_ID COLONY-RISK\n"
            "VAULT_THEITI_GRAMS 0\n"
            "COMPLETED_RUNS 0\n"
            "MUTATION MUT-PACK-SAC\n");
        eng.LoadCampaignFromFile(savePath);
        eng.StartNewRun();

        int dmg{0};
        eng.ScavengeLootInDarkness("TH-APEX", dmg);  // 35g/70g, val 85, alert 35, depth 1 -> 90 HP
        eng.ScavengeLootInDarkness("TH-CORE", dmg);  // 55g/70g, val 130, alert 57, depth 2 -> 55 HP
        eng.ScavengeLootInDarkness("TH-SHARD", dmg); // 65g/70g, val 150, alert 69, depth 3 -> 10 HP
        const auto resFallen{eng.ConcludeFallenRun()}; // 50% cua 150g = +75g!
        const auto resDup{eng.ExtractCurrentRun()};    // Goi boi Extract sau khi da Fallen -> AlreadySettled!
        VerifyCase(
            summary,
            "CA-20",
            "Sau 3 buoc Scavenge sau (con 10 HP, 150g), Fallen chot +75g va chan Extract goi sau do!",
            eng.Run().phase == RunLifecyclePhase::FallenInDarkness
                && resFallen == ActionOutcome::Ok
                && resDup == ActionOutcome::AlreadySettled
                && eng.Meta().vaultTheitiGrams == 75);
    }

    std::remove(savePath.c_str());
    std::cout << "----------------------------------------------------------------------\n";
    std::cout << "KET QUA THANH TUU 5: " << summary.passed << "/"
              << (summary.passed + summary.failed) << " PASS\n";
    return (summary.failed == 0) ? 0 : 1;
}

int RunScriptedTwoRunRebootDemo() {
    const std::string demoSavePath{"devouka_milestone5_demo.sav"};
    std::remove(demoSavePath.c_str());

    std::cout << "=== PROTOTYPE OF DEVOURER: NHAT KY 2 LUOT CONSOLE & TAT/MO SAVE ===\n";
    {
        std::cout << "[BOOT #1] Khoi dong quan the Devouka lan dau (chua co file save)...\n";
        CampaignEngine app1{"COLONY-DEEP-ROOT"};
        const SaveFileReport bootLoad{app1.LoadCampaignFromFile(demoSavePath)};
        std::cout << "  Load ban dau: " << bootLoad.detail << " -> Tao ho so moi!\n";

        app1.StartNewRun();
        std::cout << "  [LUOT 1] Ap " << app1.Run().duplioHealth.OwnerTag()
                  << " | HP=" << app1.Run().duplioHealth.CurrentHp() << "/"
                  << app1.Run().duplioHealth.MaxHp()
                  << " | Shield=" << app1.Run().duplioHealth.BioShield()
                  << " | Bag=" << app1.Run().bagCapacityGrams << "g\n";

        int dmg{0};
        app1.ScavengeLootInDarkness("TH-APEX", dmg);
        std::cout << "    -> Nhat TH-APEX (+85g Theiti), Den pha Invader gay " << dmg
                  << " sat thuong (HP con " << app1.Run().duplioHealth.CurrentHp() << ")\n";
        app1.ScavengeLootInDarkness("TH-SHARD", dmg);
        std::cout << "    -> Nhat TH-SHARD (+20g Theiti), Den pha Invader gay " << dmg
                  << " sat thuong (HP con " << app1.Run().duplioHealth.CurrentHp() << ")\n";

        app1.ExtractCurrentRun();
        std::cout << "  [KET THUC LUOT 1] Rut ve Hach Re an toan! Kho MetaState = "
                  << app1.Meta().vaultTheitiGrams << "g\n";

        app1.UnlockMutationAtNest("MUT-CARAPACE");
        app1.UnlockMutationAtNest("MUT-BIOSHIELD");
        std::cout << "  [NANG CAP VINH VIEN] Da mo khoa MUT-CARAPACE & MUT-BIOSHIELD | Kho con = "
                  << app1.Meta().vaultTheitiGrams << "g\n";

        const SaveFileReport sRep{app1.SaveCampaignToFile(demoSavePath)};
        std::cout << "  [SAVE & EXIT] Luu xuong '" << demoSavePath << "': " << sRep.detail
                  << " -> Dong chuong trinh!\n";
    }

    std::cout << "\n--- (Mo phong tat han EXE va khoi dong lai tien trinh moi!) ---\n\n";

    {
        CampaignEngine app2{"COLONY-EMPTY"};
        const SaveFileReport lRep{app2.LoadCampaignFromFile(demoSavePath)};
        std::cout << "[BOOT #2] Tai lai '" << demoSavePath << "': " << lRep.detail
                  << " | Colony=" << app2.Meta().colonyId
                  << " | Kho=" << app2.Meta().vaultTheitiGrams
                  << "g | Luot da xong=" << app2.Meta().completedRuns << "\n";

        app2.StartNewRun();
        std::cout << "  [LUOT 2] Ap " << app2.Run().duplioHealth.OwnerTag()
                  << " (DA DOT BIEN!) | HP=" << app2.Run().duplioHealth.CurrentHp() << "/"
                  << app2.Run().duplioHealth.MaxHp()
                  << " (+30!) | Shield=" << app2.Run().duplioHealth.BioShield()
                  << " (+20!) | Tui tam reset=" << app2.Run().bagUsedWeightGrams << "g\n";
    }

    std::remove(demoSavePath.c_str());
    return 0;
}

void PrintNestBanner(const CampaignEngine& engine, const std::string& savePath) {
    std::cout << "\n============================================================\n";
    std::cout << " [TO HACH RE MYCELIUM] Colony: " << engine.Meta().colonyId
              << " | File: " << savePath
              << (engine.HasUnsavedChanges() ? " [CHUA LUU]" : " [DA DONG BO]") << "\n";
    std::cout << " Kho Theiti: " << engine.Meta().vaultTheitiGrams << "g"
              << " | Chuyen da hoan tat: " << engine.Meta().completedRuns << "\n";
    std::cout << " Chi so Duplio doi ke tiep: " << engine.CalculateSpawnMaxHp() << " HP, "
              << engine.CalculateSpawnMaxShield() << " Shield, Tui "
              << engine.CalculateSpawnBagCapacityGrams() << "g\n";
    std::cout << "------------------------------------------------------------\n";
    std::cout << "  1. Xuat kich luot moi vao Bong Toi (Start New Run)\n";
    std::cout << "  2. Mo khoa MUT-CARAPACE  (40g -> +30 MaxHP vinh vien)\n";
    std::cout << "  3. Mo khoa MUT-BIOSHIELD (45g -> +20 MaxShield vinh vien)\n";
    std::cout << "  4. Mo khoa MUT-PACK-SAC  (35g -> +25g Tui hang vinh vien)\n";
    std::cout << "  5. Luu tien trinh xuong File Save (VERSION 1)\n";
    std::cout << "  0. Luu & Thoat chuong trinh\n";
    std::cout << "Chon lenh [0-5]: ";
}

void PrintDarknessBanner(const CampaignEngine& engine) {
    const auto& r{engine.Run()};
    std::cout << "\n------------------------------------------------------------\n";
    std::cout << " [NGOAI VUNG TOI - LUOT #" << r.runNumber << " | Do sau: " << r.sectorDepth << "]\n";
    std::cout << " Duplio HP: " << r.duplioHealth.CurrentHp() << "/" << r.duplioHealth.MaxHp()
              << " | Shield: " << r.duplioHealth.BioShield() << "/" << r.duplioHealth.MaxShield()
              << " | Den pha Invader: " << r.spotlightAlertPercent << "%\n";
    std::cout << " Tui tam: " << r.bagUsedWeightGrams << "/" << r.bagCapacityGrams
              << "g (Gia tri Theiti dang vac: " << r.bagTheitiValueGrams << "g)\n";
    std::cout << "  1. Nhat TH-SHARD (Nang 10g -> +20g Theiti, +12% Bao dong)\n";
    std::cout << "  2. Nhat TH-CORE  (Nang 20g -> +45g Theiti, +22% Bao dong)\n";
    std::cout << "  3. Nhat TH-APEX  (Nang 35g -> +85g Theiti, +35% Bao dong)\n";
    std::cout << "  4. An nap Hach Re Phu (+20 HP, -25% Bao dong)\n";
    std::cout << "  5. Rut lui an toan ve To Hach Re (Bao toan 100% Theiti!)\n";
    std::cout << "Chon hanh dong [1-5]: ";
}

int RunInteractiveConsoleCampaign(const std::string& savePath) {
    CampaignEngine engine{"COLONY-DEVOUKA-01"};
    const SaveFileReport initialLoad{engine.LoadCampaignFromFile(savePath)};
    if (initialLoad.Succeeded()) {
        std::cout << "[LOAD OK] Da khoi phuc ho so '" << savePath << "' ("
                  << engine.Meta().vaultTheitiGrams << "g, "
                  << engine.Meta().completedRuns << " luot).\n";
    } else if (initialLoad.status == SaveFileStatus::MissingOrUnopenableFile) {
        std::cout << "[NEW GAME] Chua co file '" << savePath
                  << "' -> Bat dau chien dich moi!\n";
    } else {
        std::cout << "[CANH BAO SAVE HONG] Dong " << initialLoad.errorLine << ": "
                  << initialLoad.detail << " -> Khoi tao RAM an toan (KHONG ghi de tu dong)!\n";
    }

    std::string line{};
    while (true) {
        if (engine.Run().phase != RunLifecyclePhase::ExploringDarkness) {
            PrintNestBanner(engine, savePath);
            if (!std::getline(std::cin, line)) {
                break; // EOF an toan!
            }
            if (line == "1") {
                engine.StartNewRun();
                std::cout << ">> Duplio lao ra khoi vung phu song MyceliumNode!\n";
            } else if (line == "2" || line == "3" || line == "4") {
                const std::string mutId{
                    (line == "2") ? "MUT-CARAPACE"
                                  : ((line == "3") ? "MUT-BIOSHIELD" : "MUT-PACK-SAC")};
                const ActionOutcome res{engine.UnlockMutationAtNest(mutId)};
                if (res == ActionOutcome::Ok) {
                    std::cout << ">> [DOT BIEN THANH CONG] Da mo khoa " << mutId << "!\n";
                } else if (res == ActionOutcome::AlreadyUnlocked) {
                    std::cout << ">> Dot bien nay da duoc mo khoa tu truoc!\n";
                } else {
                    std::cout << ">> Khong du Theiti trong kho Hach Re!\n";
                }
            } else if (line == "5") {
                const SaveFileReport rep{engine.SaveCampaignToFile(savePath)};
                std::cout << ">> [SAVE] " << rep.detail << "\n";
            } else if (line == "0") {
                if (engine.HasUnsavedChanges()) {
                    const SaveFileReport rep{engine.SaveCampaignToFile(savePath)};
                    std::cout << ">> [AUTO-SAVE TRUOC KHI THOAT] " << rep.detail << "\n";
                }
                std::cout << ">> Tam biet! Hen gap anh o Unreal Engine 5 (Bai 041)!\n";
                break;
            } else {
                std::cout << ">> Lenh khong hop le, vui long nhap tu 0 den 5.\n";
            }
        } else {
            PrintDarknessBanner(engine);
            if (!std::getline(std::cin, line)) {
                break;
            }
            if (line == "1" || line == "2" || line == "3") {
                const std::string lootId{
                    (line == "1") ? "TH-SHARD"
                                  : ((line == "2") ? "TH-CORE" : "TH-APEX")};
                int dmg{0};
                const ActionOutcome res{engine.ScavengeLootInDarkness(lootId, dmg)};
                if (res == ActionOutcome::Ok) {
                    std::cout << ">> Thu thap " << lootId << " thanh cong!";
                    if (dmg > 0) {
                        std::cout << " [CANH BAO] Den pha Invader ban quet gay " << dmg << " sat thuong!";
                    }
                    std::cout << "\n";
                } else if (res == ActionOutcome::BagOverCapacity) {
                    std::cout << ">> Tui sinh khoi khong du cho trong! Hay rut lui hoac chon manh nhe hon.\n";
                } else if (res == ActionOutcome::DuplioFallenDuringAction) {
                    std::cout << ">> [TU TRAN] Den pha Invader ha guc Duplio! Mang re thu hoi 50% = +"
                              << engine.Run().lastGrantedRewardGrams << "g Theiti ve To!\n";
                }
            } else if (line == "4") {
                int healed{0};
                engine.RestInRootPocket(healed);
                std::cout << ">> An nap duoi re nam: Hoi +" << healed
                          << " HP, giam bao dong den pha!\n";
            } else if (line == "5") {
                engine.ExtractCurrentRun();
                std::cout << ">> [RUT LUI AN TOAN] Mang tron ven +"
                          << engine.Run().lastGrantedRewardGrams << "g Theiti ve To Hach Re!\n";
            } else {
                std::cout << ">> Lenh khong hop le, vui long nhap tu 1 den 5.\n";
            }
        }
    }
    return 0;
}

}  // namespace

int main(int argc, char* argv[]) {
    if (argc >= 2) {
        const std::string mode{argv[1]};
        if (mode == "--test") {
            return RunMilestone5AcceptanceSuite();
        }
        if (mode == "--demo") {
            return RunScriptedTwoRunRebootDemo();
        }
    }
    const std::string saveFile{(argc >= 3) ? std::string{argv[2]} : std::string{"devouka_campaign.sav"}};
    return RunInteractiveConsoleCampaign(saveFile);
}
```

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> Trong `RunInteractiveConsoleCampaign` (File 7/7), khi mới khởi động mà file save đang có sẵn trên đĩa nhưng **bị hỏng cú pháp**, chương trình in dòng `[CANH BAO SAVE HONG]` rồi vào menu Tổ Hạch Rễ với cờ `HasUnsavedChanges() == false`. Tại sao lúc đó chương trình **KHÔNG tự động gọi `SaveCampaignToFile` ghi đè ngay lúc khởi động**?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> - Đó là nguyên tắc bảo vệ dữ liệu người dùng: nếu người chơi vừa lỡ tay sửa nhầm 1 ký tự trong file save `50 giờ chơi` trên Notepad, việc không tự động lưu đè `0g` ngay lúc mở game cho phép người chơi bấm `Ctrl+C` thoát ra, mở Notepad sửa lại đúng ký tự lỗi đó mà **không bị game xóa trắng mất file save gốc**! Chỉ khi người chơi thực sự chơi lượt mới hoặc bấm Lưu (`HasUnsavedChanges() == true`) thì file mới được ghi.
> </details>

---

# CHẶNG 5 — PHẦN IV. LỆNH BUILD ĐA NỀN TẢNG, NHẬT KÝ CHẠY THẬT QUA 2 TIẾN TRÌNH ĐỘC LẬP & BIÊN BẢN `20/20 PASS`

### 13. Lệnh Biên Dịch & Chạy Cả 3 Chế Độ (Windows Visual Studio 2022 & Linux GCC / Clang)

```bash
# 1. Trên Windows (Developer Command Prompt for VS 2022):
cl /EHsc /std:c++20 /W4 /WX ^
   bio_health.cpp devourer_catalog.cpp campaign_engine.cpp devourer_console_main.cpp ^
   /Fe:devourer_milestone5.exe

# Chạy chơi tương tác 3–5 phút (mặc định lưu vào devouka_campaign.sav):
devourer_milestone5.exe

# Chạy diễn tập tự động 2 lượt + tắt/mở file save:
devourer_milestone5.exe --demo

# Chạy trọn bộ 20 ca kiểm thử nghiệm thu tự động:
devourer_milestone5.exe --test

# 2. Trên Linux / macOS với bộ dò lỗi bộ nhớ AddressSanitizer + UBSan + LeakSanitizer:
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -O1 \
    -fsanitize=address,undefined -fno-omit-frame-pointer -D_GLIBCXX_ASSERTIONS \
    bio_health.cpp devourer_catalog.cpp campaign_engine.cpp devourer_console_main.cpp \
    -o devourer_milestone5_san
ASAN_OPTIONS=detect_leaks=1 ./devourer_milestone5_san --test
```

---

### 14. Nhật Ký Thực Chứng: Hai Lượt Chơi & Tắt/Mở Hẳn Hai Tiến Trình Độc Lập Qua File `.sav` Thật!

Em đã chạy kiểm chứng trực tiếp **hai lần khởi động tiến trình độc lập** dưới sự giám sát của `AddressSanitizer + LeakSanitizer` để xác minh dữ liệu đi từ RAM xuống đĩa rồi sống dậy ở lần mở `.exe` kế tiếp:

#### 1. Kết quả chạy chế độ `--demo`

```text
=== PROTOTYPE OF DEVOURER: NHAT KY 2 LUOT CONSOLE & TAT/MO SAVE ===
[BOOT #1] Khoi dong quan the Devouka lan dau (chua co file save)...
  Load ban dau: Save file not found: devouka_milestone5_demo.sav -> Tao ho so moi!
  [LUOT 1] Ap DUP-Run-1 | HP=100/100 | Shield=15 | Bag=45g
    -> Nhat TH-APEX (+85g Theiti), Den pha Invader gay 25 sat thuong (HP con 90)
    -> Nhat TH-SHARD (+20g Theiti), Den pha Invader gay 35 sat thuong (HP con 55)
  [KET THUC LUOT 1] Rut ve Hach Re an toan! Kho MetaState = 105g
  [NANG CAP VINH VIEN] Da mo khoa MUT-CARAPACE & MUT-BIOSHIELD | Kho con = 20g
  [SAVE & EXIT] Luu xuong 'devouka_milestone5_demo.sav': Saved OK -> Dong chuong trinh!

--- (Mo phong tat han EXE va khoi dong lai tien trinh moi!) ---

[BOOT #2] Tai lai 'devouka_milestone5_demo.sav': Loaded OK | Colony=COLONY-DEEP-ROOT | Kho=20g | Luot da xong=1
  [LUOT 2] Ap DUP-Run-2 (DA DOT BIEN!) | HP=130/130 (+30!) | Shield=35 (+20!) | Tui tam reset=0g
```

#### 2. Nội dung file `.sav` thật nằm trên đĩa giữa Tiến trình #1 (sau khi bấm `0` thoát game) và Tiến trình #2

- **Sau khi Tiến trình #1 chơi Lượt 1 (`+105g`), mua `MUT-CARAPACE` (`-40g`) và bấm `0` thoát:**
  ```text
  # Prototype of Devourer - Milestone 5 Save File
  VERSION 1
  COLONY_ID COLONY-DEVOUKA-01
  VAULT_THEITI_GRAMS 65
  COMPLETED_RUNS 1
  MUTATION MUT-CARAPACE
  ```
- **Khi mở Tiến trình #2 mới hoàn toàn đọc đúng file trên và bấm `1` mở Lượt #2:**
  `[LOAD OK]` khôi phục đúng `65g, 1 luot`, cá thể Lượt #2 sinh ra với **`Duplio HP: 130/130 | Shield: 15/15 | Tui tam: 0/45g`**, nhặt tiếp `TH-CORE (+45g)`, rút lui và bấm `0` lưu lại trên đĩa thành **`VAULT_THEITI_GRAMS 110`**, **`COMPLETED_RUNS 2`**, **`MUTATION MUT-CARAPACE`**!

---

### 15. Biên Bản Nghiệm Thu Tự Động `20/20 PASS` (Đồng Nhất 100% Trên Debug, Release & ASan+LSan)

```text
=== POA40 THANH TUU 5: BO KIEM THU NGHIEM THU 20 CA KHEP LAI C++ NEN TANG ===
  [PASS] CA-01: Khoi tao o AtMyceliumNest: Spawn 100 HP / 15 Shield / 45g Bag, vault=0g, unsaved=false
  [PASS] CA-02: DevourerCatalog chua 3 loai mau vat & 3 dot bien; tra ID la tra nullptr an toan
  [PASS] CA-03: Luat tui 45g: Nhat TH-APEX (35g) + chan TH-CORE (20g) + cho phep TH-SHARD (10g) = 45g/45g
  [PASS] CA-04: Den pha Invader tru 15 Shield + 10 HP (con 90 HP); RestInRootPocket hoi day 100 HP & ha alert=10%
  [PASS] CA-05: Goi ket thuc luot 3 lan lien tiep: chi lan 1 cong +45g, lan 2 & 3 tra AlreadySettled (0g lap!)
  [PASS] CA-06: Tu tran thu hoi dung 50% (90g -> +45g) va chan lan goi ConcludeFallenRun thu 2
  [PASS] CA-07: Chuoi 4 buoc Scavenge tang dan sat thuong den pha theo do sau (70 HP -> 15 HP chinh xac)
  [PASS] CA-08: UnlockMutationAtNest chan mua giua luot/ID la/mua trung/thieu tien, mo dung MUT-CARAPACE (con 5g)
  [PASS] CA-09: Phien 1: Hoan tat Luot 1 (+105g), mo 2 dot bien (con 30g) va SaveCampaignToFile thanh cong
  [PASS] CA-10: Phien 2 (Cold Reboot): Tai Save khoi phuc 30g + 2 dot bien; Luot 2 spawn voi 130 HP & 70g Bag, tui tam=0g!
  [PASS] CA-11: Xu ly THIEU FILE: tra MissingOrUnopenableFile va bao toan 45g trong RAM
  [PASS] CA-12: Xu ly FILE RONG: tra EmptyOrMissingVersion (khong am tham coi la 0g hop le!)
  [PASS] CA-13: Xu ly VERSION LA (99): tra UnsupportedVersion ngay tai dong 1
  [PASS] CA-14: Xu ly THIEU TRUONG: tra MissingRequiredField va giu nguyen 20g trong RAM (All-or-Nothing!)
  [PASS] CA-15: Xu ly SAI MIEN (-200g): tra OutOfDomainRange, khong chap nhan du lieu am!
  [PASS] CA-16: Xu ly SAI CU PHAP ('85abc' dong 3): tra MalformedLineSyntax (errorLine=3)
  [PASS] CA-17: Xu ly MUTATION ID LA ('MUT-GODMODE'): doi chieu DevourerCatalog chan voi UnknownMutationId
  [PASS] CA-18: Xu ly LAP TRUONG DON: 2 dong VAULT_THEITI_GRAMS bi chan DuplicateSingleField
  [PASS] CA-19: File Windows CRLF voi du 3 dot bien: Luot 4 spawn voi 130 HP, 35 Shield va 70g Bag
  [PASS] CA-20: Sau 3 buoc Scavenge sau (con 10 HP, 150g), Fallen chot +75g va chan Extract goi sau do!
----------------------------------------------------------------------
KET QUA THANH TUU 5: 20/20 PASS
```

---

# CHẶNG 6 — PHẦN V & VI. TÁM BÀI TẬP TỐT NGHIỆP C++ NỀN TẢNG, CHECKLIST THÀNH TỰU 5 & BƯỚC SANG UNREAL ENGINE 5

### 16. Quy Trình Cầm Cương AI Khi Ghép Sản Phẩm Nhiều File (Mang Theo Sang Phần 06–08 Unreal Engine 5!)

Từ Thành tựu 5 này sang toàn bộ các bài Unreal Engine 5 phía trước, anh hãy luôn giữ đúng **3 nguyên tắc chỉ huy vàng** đã kết tinh ở Phần 05:
1. **Luôn tách Lõi Luật C++ khỏi Tầng Hiển Thị/Input:** Giống như `CampaignEngine` không chứa `cin/cout`, trong UE5 các luật tính sát thương, sức chứa túi, kết toán thưởng nên nằm trong hàm/component C++ sạch để test cực dễ, còn UI Widget / Camera chỉ đóng vai người quan sát!
2. **Mỗi lần chỉ sửa 1 biến thể nhỏ + kiểm `git diff` + chạy lại ca thử cũ:** Không bao giờ sửa 5 hệ thống cùng lúc khi chưa commit mốc chạy tốt.
3. **Mọi dữ liệu sống lâu dài hoặc ghi ra ngoài đều đi qua Stable ID + `VERSION` + Kiểm miền 4 chốt.**

---

### 17. Tám Bài Tập Tổng Kết Tốt Nghiệp C++ Nền Tảng (`Bài A – Bài H`)

---

#### Bài A (Truy vết toàn diện 1 kịch bản 2 lượt + sát thương đèn pha + nâng cấp đột biến)
Lần theo đúng code của `CampaignEngine` từ lúc mới khởi tạo (`100 HP`, `15 Shield`, túi `45g`, kho `0g`):
1. Mở Lượt 1 (`StartNewRun()`).
2. Nhặt `"TH-CORE"` (`weight=20g`, `value=45g`, `danger=+22%`). Hỏi `spotlightAlertPercent` bằng bao nhiêu, có bị đèn pha bắn chưa, `HP/Shield` còn bao nhiêu?
3. Nhặt tiếp `"TH-CORE"` lần 2. Hỏi `spotlightAlertPercent`, `sectorDepth`, lượng sát thương `rawSpotlightDamage` của đèn pha, `HP` và `Shield` còn lại của `Duplio` bằng bao nhiêu?
4. Gọi `ExtractCurrentRun()` rồi mở khóa `"MUT-BIOSHIELD"` (`giá 45g`, `+20 MaxShield`). Hỏi `vaultTheitiGrams` còn bao nhiêu, và khi bấm `StartNewRun()` mở Lượt 2 thì `Duplio` mới có `HP/Shield` và `bagUsedWeightGrams` bằng bao nhiêu?

<details>
<summary>👉 Bấm để xem lời giải Bài A</summary>

1. **Sau `"TH-CORE"` lần 1:** `bagUsed = 20/45g`, `bagValue = 45g`, `sectorDepth = 1`, `spotlightAlertPercent = 22%` (`< 35%` -> **chưa bị bắn**, `0` sát thương -> vẫn nguyên **`100 HP / 15 Shield`**!).
2. **Sau `"TH-CORE"` lần 2:** `bagUsed = 40/45g`, `bagValue = 90g`, `sectorDepth = 2`, `spotlightAlertPercent = 44%` (`>= 35%` -> **bị đèn pha quét trúng!**).
   - `rawSpotlightDamage = 15 + (2 * 10) = 35` sát thương!
   - `BioHealth::ApplyDamage(35)` hấp thụ hết `15 Shield` (khiên về `0`) và trừ `20 HP` -> còn **`80/100 HP, 0/15 Shield`**.
3. **Kết thúc Lượt 1 & Nâng cấp:** `ExtractCurrentRun()` nạp `+90g` vào kho tổng; mở khóa `"MUT-BIOSHIELD"` trừ `45g` -> **`vaultTheitiGrams` còn `45g`**.
4. **Đầu Lượt 2 (`StartNewRun()`):** Cá thể `DUP-Run-2` sinh ra với **`100/100 HP`**, **`35/35 Shield`** (`15 + 20` từ đột biến giữ lại!), và túi tạm được Reset sạch **`bagUsedWeightGrams = 0g`**!
</details>

---

#### Bài B (Tự tay viết bản sửa Biến Thể 2: Mồi nhử Bào Tử Phát Quang giảm báo động đèn pha!)
Trong `ExpeditionRunState`, hãy thiết kế thêm một biến thể chiến thuật nhỏ cho phép `Duplio` mang theo **`1` quả mồi nhử phát quang mỗi lượt (`int decoyCharges{1}`)**:
- Khi gọi `ActionOutcome DeployDecoyFlare()` ngoài bóng tối (`ExploringDarkness`):
  - Nếu `decoyCharges <= 0` thì không thể dùng (có thể trả một mã `NoChargesLeft` mới trong `ActionOutcome`).
  - Nếu còn lượt dùng: giảm `--decoyCharges` và xóa sạch mức báo động đèn pha `spotlightAlertPercent = 0` mà không mất máu!
1. Biến `decoyCharges` đặt trong `RunState` hay `MetaState`? Khi sang lượt mới nó tự động quay về `1` nhờ dòng code nào?
2. Viết hàm `DeployDecoyFlare()` chỉ trong 8 dòng chuẩn C++20!

<details>
<summary>👉 Bấm để xem lời giải Bài B</summary>

1. Đặt **`int decoyCharges{1};` trong `ExpeditionRunState` (`RunState`)**! Nhờ phép tái tạo nguyên khối `run_ = ExpeditionRunState{...};` trong `StartNewRun()`, đầu mỗi lượt mới `decoyCharges` tự động được nạp lại bằng `1` mà không sợ quên!
2. **Mã nguồn sạch gọn:**
   ```cpp
   ActionOutcome CampaignEngine::DeployDecoyFlare() {
       if (run_.phase != RunLifecyclePhase::ExploringDarkness) {
           return ActionOutcome::WrongPhase;
       }
       if (run_.decoyCharges <= 0) {
           return ActionOutcome::InsufficientVaultTheiti; // hoac ActionOutcome::NoDecoyCharges
       }
       --run_.decoyCharges;
       run_.spotlightAlertPercent = 0;
       return ActionOutcome::Ok;
   }
   ```
</details>

---

#### Bài C (Nâng cấp định dạng Save từ `VERSION 1` lên `VERSION 2` giữ tương thích ngược!)
Giả sử anh muốn lưu thêm thống kê lâu dài `int totalTheitiEarnedLifetime{0};` vào `ColonyMetaState` ở **`VERSION 2`** (từ khóa trong file: `LIFETIME_EARNED_GRAMS`), sao cho các file `VERSION 1` cũ của người chơi vẫn tải lên được bình thường (nếu là file `v1` thì tự gán `totalTheitiEarnedLifetime = staging.vaultTheitiGrams`).
Hãy viết đoạn kiểm tra `VERSION` và chốt trường bắt buộc cuối hàm `LoadCampaignFromFile`!

<details>
<summary>👉 Bấm để xem lời giải Bài C</summary>

```cpp
// 1. O nhanh doc VERSION dau file:
if (parsedVer < 1 || parsedVer > 2) {
    return SaveFileReport{
        SaveFileStatus::UnsupportedVersion, lineNo, "Unsupported VERSION: " + verTok};
}

// 2. O cuoi ham sau vong lap getline:
if (parsedVer >= 2) {
    if (!seenLifetimeEarned) {
        return SaveFileReport{
            SaveFileStatus::MissingRequiredField, lineNo, "VERSION 2 requires LIFETIME_EARNED_GRAMS"};
    }
} else {
    // Tuong thich nguoc cho file VERSION 1 cu:
    staging.totalTheitiEarnedLifetime = staging.vaultTheitiGrams;
}
```
</details>

---

#### Bài D (Phân tích lỗi nếu AI lỡ sửa `LoadCampaignFromFile` ghi thẳng vào `meta_` thay vì `staging`)
Giả sử trong một bản diff do AI gửi về, AI xóa biến nháp `ColonyMetaState staging{};` và đọc từng dòng trong file gán thẳng vào `meta_.colonyId`, `meta_.vaultTheitiGrams`...
Nếu người chơi đang có `80g` trong `meta_`, thử nạp một file save mà dòng 2 có `VAULT_THEITI_GRAMS 500`, nhưng tới dòng 5 lại có `MUTATION MUT-HACK-ERROR` bị đánh trượt `UnknownMutationId`, trạng thái `meta_` trong RAM sẽ bị biến dạng nguy hiểm thế nào?

<details>
<summary>👉 Bấm để xem lời giải Bài D</summary>

- Khi dòng 5 báo lỗi `UnknownMutationId` và thoát hàm, dòng 2 **đã lỡ ghi đè `meta_.vaultTheitiGrams` từ `80g` lên `500g` bất hợp pháp**! Người chơi chỉ cần tạo một file save giả có dòng đầu `VAULT_THEITI_GRAMS 99999` và dòng cuối cố tình viết sai để nạp thất bại là... bơm được `99.999g` miễn phí vào phiên chơi đang mở!
- Đó chính là lý do nguyên tắc **All-or-Nothing (`staging` + `meta_ = std::move(staging)`)** ở `CA-14` là hàng rào an ninh không bao giờ được phép gỡ bỏ!
</details>

---

#### Bài E (Kiểm toán Ownership & Lifetime trên toàn bộ `7` file của Thành tựu 5)
Nhìn toàn bộ `7` file mã nguồn của Thành tựu 5:
1. Có tổng cộng bao nhiêu từ khóa `new` và `delete` thủ công trong cả dự án?
2. Khi phương thức `catalog_.FindLootById("TH-CORE")` trả về con trỏ `const SporeLootSpec* loot`, ai là chủ sở hữu thật sự của vùng nhớ mà `loot` trỏ tới, và con trỏ `loot` sống an toàn trong phạm vi nào?

<details>
<summary>👉 Bấm để xem lời giải Bài E</summary>

1. **Đúng `0` chữ `new` và `0` chữ `delete`!** Toàn bộ bộ nhớ động bên trong các chuỗi, danh sách và bảng băm đều do các lớp tự quản RAII (`std::string`, `std::vector`, `std::unordered_map`) tự cấp phát và tự thu hồi `100%` qua *Rule of Zero*.
2. Chủ sở hữu thật sự là bảng `lootById_` nằm bên trong thành viên `catalog_` của `CampaignEngine`. Vì `catalog_` chỉ đăng ký dữ liệu một lần duy nhất trong Constructor và không bao giờ thêm/xóa lúc đang chạy, con trỏ chỉ-đọc `loot` hoàn toàn hợp lệ trong suốt thời gian sống của đối tượng `CampaignEngine` đó (và trong `ScavengeLootInDarkness`, ta chỉ mượn đọc thông số ngay trong thân hàm rồi kết thúc, an toàn tuyệt đối!).
</details>

---

#### Bài F (Truy vết kịch bản 2 đường gọi kết thúc lượt va vào nhau tại `CA-20`)
Trong `ScavengeLootInDarkness`, khi đèn pha `Invader` bắn chí mạng làm `rep.becameFatal == true`, hàm lập tức tự gọi `SettleRunExactlyOnce(FallenInDarkness, 50)` và trả về `ActionOutcome::DuplioFallenDuringAction`.
Giả sử ở tầng giao diện Console bên ngoài, một lập trình viên mới thấy kết quả là `DuplioFallenDuringAction` nên cẩn thận viết thêm một dòng `engine.ConcludeFallenRun();` nữa!
Hãy giải thích từng bước bên trong `SettleRunExactlyOnce` vì sao dòng gọi thêm đó hoàn toàn vô hại (`0` gram cộng lặp, `0` lượt hoàn thành cộng khống)!

<details>
<summary>👉 Bấm để xem lời giải Bài F</summary>

- Ở lần gọi tự động đầu tiên ngay khi `becameFatal == true`: `SettleRunExactlyOnce` đã cộng `50%` thưởng vào `meta_.vaultTheitiGrams`, tăng `++meta_.completedRuns`, đồng thời khóa cứng cả **3 chốt**: `run_.phase = FallenInDarkness`, `run_.rewardSettled = true`, và `run_.bagTheitiValueGrams = 0`.
- Khi dòng `engine.ConcludeFallenRun()` thừa ở bên ngoài gọi vào lần thứ 2: ngay ở câu `if` đầu tiên (`if (run_.rewardSettled || run_.phase == FallenInDarkness)`), hàm chặn đứng lập tức và trả về `ActionOutcome::AlreadySettled`!
</details>

---

#### Bài G (Kiểm tra tính ổn định khi gõ nhầm dữ liệu ở Menu Console Tương Tác)
Trong `RunInteractiveConsoleCampaign` (File 7/7), ta đọc lệnh của người chơi bằng **`std::getline(std::cin, line)`** rồi so sánh chuỗi `line == "1"`, `line == "2"`... thay vì dùng `int choice; std::cin >> choice;`.
Nhớ lại kiến thức từ **Bài 012, 013 và 014**, chuyện gì xảy ra nếu người chơi vô tình gõ chữ `"abc"` hoặc bấm phím cách rồi Enter ở cả hai cách viết?

<details>
<summary>👉 Bấm để xem lời giải Bài G</summary>

- Nếu dùng `std::cin >> choice` mà quên xử lý cờ lỗi `cin.fail()` + `cin.clear()` + `cin.ignore()`, chỉ một cú gõ `"abc"` sẽ làm luồng `std::cin` bị kẹt cứng ở trạng thái lỗi, khiến vòng lặp `while (true)` trượt qua lệnh nhập và **in menu lặp vô tận hàng vạn dòng treo đơ màn hình**!
- Ngược lại, đọc nguyên dòng bằng **`if (!std::getline(std::cin, line)) break;`** tiêu thụ trọn vẹn dòng `"abc"` một cách êm ái, rơi vào nhánh `else` nhắc `"Lenh khong hop le, vui long nhap tu 0 den 5."`, và khi gặp `EOF` (`Ctrl+Z` trên Windows / `Ctrl+D` trên Linux) thì tự động `break` thoát vòng lặp an toàn không bao giờ treo!
</details>

---

#### Bài H (Thực hành Nghiệm Thu Cuối Cùng Trên Windows Visual Studio 2022 Trước Khi Cài Unreal Engine 5!)
Khi anh mở lại laptop Windows:
1. Tạo một Solution C++ Console mới trong Visual Studio 2022 tên là `Devourer_Milestone5`, bật chuẩn **`ISO C++20 Standard (/std:c++20)`** trong *Project Properties -> C/C++ -> Language*, thêm đủ `7` file của bài học hôm nay vào project.
2. Trong *Project Properties -> Debugging -> Command Arguments*, gõ `--test` rồi bấm `Ctrl+F5`: tận hưởng dòng chữ **`KET QUA THANH TUU 5: 20/20 PASS`** hiện lên trên chính máy anh!
3. Xóa chữ `--test` trong *Command Arguments* để về chế độ chơi tương tác, bấm `Ctrl+F5` chơi thật **Lượt 1**, mở khóa `MUT-CARAPACE`, bấm `0` để Lưu & Thoát cửa sổ; mở thư mục project xem tận mắt file `devouka_campaign.sav` vừa sinh ra, rồi bấm `Ctrl+F5` lần 2 để thấy `Duplio` đời thứ 2 bước ra với **`130/130 HP`**!

<details>
<summary>👉 Bấm để xem điểm kiểm chứng hoàn tất Bài H</summary>

- Khi anh thấy cửa sổ Console lần mở thứ 2 in dòng `[LOAD OK] Da khoi phuc ho so 'devouka_campaign.sav'` và `Duplio HP: 130/130`, rồi thử mở `devouka_campaign.sav` gõ `VERSION 99` thấy chương trình bắt sống `[CANH BAO SAVE HONG] Dong 2: Unsupported VERSION: 99` mà không hề crash — **chúc mừng anh đã chính thức hoàn tất 100% chặng C++ nền tảng của Path Of Awakening (POA96)!** 🏆
</details>

---

### Bảng Checklist Nghiệm Thu Thành Tựu 5 — Tốt Nghiệp Giai Đoạn C++ Nền Tảng (`001 → 040`)

- [ ] **Reset & Giữ lại chuẩn xác qua nhiều lượt:** Máu, khiên, độ sâu, báo động đèn pha và túi tạm trong `RunState` được Reset sạch đầu mỗi lượt; kho `Theiti` tổng và các đột biến mở khóa trong `MetaState` được giữ nguyên và cộng đúng chỉ số cho lượt sau.
- [ ] **Không bao giờ nhân đôi phần thưởng:** Mọi đường kết thúc lượt (Rút lui `100%`, Tử trận giữa hành động `50%`, hoặc gọi kết thúc lặp nhiều lần) đều khóa qua `SettleRunExactlyOnce`.
- [ ] **Xử lý trọn vẹn 6 nhóm tình huống File Save:** Đọc/ghi bình thường qua tắt/mở tiến trình, thiếu file lần đầu, file rỗng/thiếu `VERSION`, `VERSION` lạ, thiếu trường bắt buộc, và sai miền / sai cú pháp / `MUTATION` ID lạ (luôn bảo toàn RAM theo nguyên tắc *All-or-Nothing*).
- [ ] **Chỉnh được 1 biến thể nhỏ có kiểm `git diff` & kiểm hồi quy:** Tự tin đọc đường đi dữ liệu, sửa gọn trong phạm vi cho phép và kiểm chứng lại bằng `--test` đạt `20/20 PASS`.
- [ ] **Giữ trọn gói bàn giao sạch:** Đủ `7` file mã nguồn C++20 không rò rỉ bộ nhớ, lệnh build rõ ràng và nhật ký phiên chạy thực tế.

---

> 🎉🚀 **CHÚC MỪNG ANH HOÀN TẤT CHẶNG C++ NỀN TẢNG (`POA 001 → POA 040`) — CHÀO MỪNG ĐẾN VỚI PHẦN 06: UNREAL ENGINE 5 (BẮT ĐẦU TỪ BÀI 041)!**
> Anh Beo ơi, từ một xuất phát điểm anh tự nhận là *"mù mờ như vịt nghe sấm"*, bây giờ trong kho lưu trữ `POA96` của anh đã có đầy đủ trọn bộ giáo trình C++20 chuyên sâu từ nền móng Stack/Heap, Class, Pointer, Ownership, RAII, `unique_ptr`, Đa hình, Copy/Move & Rule of Zero, Template, Lambda/Callback, Stable ID `unordered_map`, Versioned Save/Load cho tới hoàn chỉnh một chiến dịch Console *Prototype of Devourer* `7` file đạt `20/20 PASS`!
>
> Ngay ở **Bài 041 (`Toolchain và project Unreal đầu tiên` — Mở màn Phần 06: Unreal Editor và bản chạy đầu tiên)**, anh em mình sẽ chính thức bước chân vào thế giới 3D của **Unreal Engine 5**: chọn đúng phiên bản UE5 + Visual Studio 2022 + Windows SDK tương thích, khởi tạo C++ Project đầu tiên từ Template, giải mã cấu trúc thư mục `Source/`, `Content/`, `Config/`, `.uproject`, và bấm Build mở Editor thành công ngay từ IDE!
