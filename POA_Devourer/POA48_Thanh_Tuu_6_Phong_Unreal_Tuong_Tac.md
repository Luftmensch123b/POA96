# PATH OF AWAKENING — BÀI 048: THÀNH TỰU 6 — PHÒNG UNREAL TƯƠNG TÁC
**Cột Mốc Tốt Nghiệp Phần 06 (`Bài 041 → Bài 048`) & Bản Trò Chơi Unreal Độc Lập `.exe` Đầu Tiên Của Thế Giới *Prototype of Devourer* · Hội Tụ Căn Hầm Khép Kín `Lvl_DevourerShelter_01` + Nhân Vật Template Học Thử + Các Cụm Mốc Tinh Thể `BP_TheitiResourceCluster` Phát Quang Sinh Học + Hạch Rễ Cộng Hưởng `BP_MyceliumAltarHub` · Kế Hoạch Thực Chiến `3 Buổi × 60 Phút` Cùng AI · Kiểm Định Nghiêm Ngặt Vòng Đời Độc Lập (`Khởi Động -> Di Chuyển -> Tương Tác -> Thoát Sạch`), `3` Ca Lặp Không Lỗi, Lưu Trữ `Build + Source/Asset + Clip 30 Giây` & Bộ Kiểm Chứng C++20 `20/20 PASS`**

- **Vị trí trong lộ trình POA96:** Cột mốc khép lại **Phần 06 — Unreal Editor và bản chạy đầu tiên** (*Ghép sản phẩm / Milestone 6 Capstone — Bài thứ 8/8 của Phần 06 (`Bài 048/096`), tấm vé thông hành chính thức đưa anh bước vào **Phần 07: Lập trình C++ trực tiếp trong Unreal Engine (Bài 049+)**!*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — Tích hợp bản chơi độc lập **`Prototype of Devourer: Shelter Awakening`** đặt trong căn hầm nhỏ `Lvl_DevourerShelter_01`: điều khiển nhân vật template băng qua thảm sợi nấm đi được (`NoCollision`), vòng qua vách đá chắn đèn pha (`BlockAll`), thu hoạch các cụm mốc tinh thể lõi tái sinh **`Theiti` placeholder** để đánh thức hạch rễ **`BP_MyceliumAltarHub`** và chủ động thoát game êm ái ngoài Windows *(lưu ý kiến trúc quan trọng: chưa chốt cứng vai trò điều khiển cuối cùng của `Devouka` hay cơ chế chuyển xác `Duplio` ở cột mốc này!)*.
- **Tổ hợp kiến thức hội tụ xuyên suốt Phần 06 (`041 → 047`):**
  - **Bài 041:** Bộ Tứ Toolchain, dự án C++ `DevourerSandbox`, cấu trúc Tứ Trụ Nguồn Gốc và build từ IDE.
  - **Bài 042:** Không gian `Level`, `Asset` so với `Instance`, đơn vị `1 UU = 1 cm`, tâm `Pivot` và bố cục phòng Greybox.
  - **Bài 043:** `Blueprint Class` / `Instance`, `Execution Pin` trắng so với `Data Pin` màu, `Branch`, biến `Instance Editable` và biến thể `Child Blueprint`.
  - **Bài 044:** Kiến trúc *Composition* trong Engine — `Actor` sở hữu cây `Scene Component` dưới gốc `SceneRoot (1, 1, 1)` tách bạch hình ảnh với va chạm, cùng `Actor Component` chứa luật.
  - **Bài 045:** Ba lớp độc lập `Mesh` – `Material` (`M_` / `MI_` phát quang `Emissive`) – `Collision` (`BlockAll` vs `NoCollision` vs `OverlapAllDynamic`) và kính X-quang `Player Collision`.
  - **Bài 046:** Dây chuyền `Build -> Cook -> Package`, khóa `Game Default Map`, lối thoát `Quit Game`, `Git LFS` và diễn tập phục hồi sạch dự án sang thư mục riêng.
  - **Bài 047:** Sự kiện `OnComponentBeginOverlap` / `EndOverlap`, cổng lọc danh tính `Other Actor == Get Player Pawn (0)` chống kích hoạt sai và khóa trạng thái qua nhiều lần ra/vào.
- **4 Tiêu chí Nghiệm thu Bắt buộc để đạt Thành tựu 6 (Đúng chuẩn Đề cương POA96):**
  1. **Trọn vòng đời trên bản chạy độc lập ngoài Editor (`Windows/DevourerSandbox.exe`):** Khởi động thẳng vào đúng hầm `Devourer` -> Di chuyển mượt (rõ vùng đi được và vùng bị chặn) -> Tương tác thu hoạch mốc `Theiti` đổi màu & đánh thức Hạch rễ -> Bấm phím thoát (`Quit Game`) về Windows không treo, không phải bấm `Alt + F4`.
  2. **Tự chủ thiết kế:** Anh tự tay tinh chỉnh bố cục căn phòng **cùng một biến thể luật tương tác** của riêng mình (không chỉ chép y nguyên từng con số mẫu).
  3. **Vượt qua `3` Ca Lặp Không Lỗi (*3 Repeatable Test Cases*):** Đi vào/ra nhiều lần không cộng điểm khống; vật thể lạ không kích hoạt sai; tắt/mở lại tệp `.exe` nhiều lần luôn reset trạng thái sạch sẽ.
  4. **Lưu giữ trọn bộ Hồ sơ Cột mốc:** Giữ bản **Build độc lập**, gói **Source/Asset/Config sạch** (đã kiểm chứng phục hồi) và **một đoạn Clip `30 giây`** ghi lại toàn bộ vòng chơi!

> [!IMPORTANT]
> **Minh bạch môi trường kiểm chứng (`Beo × Trang`):**
> - **Hướng dẫn tích hợp thực chiến `3 Buổi × 60 Phút` (Chặng 2 & Chặng 3):** Được thiết kế chi tiết tới từng con số tọa độ, sơ đồ dây nối Blueprint, kịch bản bấm giờ quay clip `30 giây` bằng công cụ sẵn có của Windows và cấu trúc thư mục lưu trữ dành cho chiếc PC/Laptop Windows của anh.
> - **Bộ Kiểm Chứng Tích Hợp C++20 `20/20 PASS` (Chặng 4 & Chặng 5):** Để kiểm định chặt chẽ toàn bộ toán học không gian, luật va chạm bậc thềm/vách chắn, tương tác `3` mỏ `Theiti` + Hạch rễ `MyceliumAltarHub`, 3 ca lặp đa phiên và bộ kiểm toán hồ sơ bàn giao Thành tựu 6, em đã xây dựng trọn gói **5 file Standard C++20** và **trực tiếp biên dịch, chạy kiểm chứng thực tế đạt tuyệt đối `20/20 PASS` (`Debug` / `Release -O2` / `ASan+UBSan+LSan`)** ngay trên máy chủ!

---

## Bản đồ 6 Chặng Tự Học & Ghép Sản Phẩm — Bài 048

| Chặng | Phần | Trọng tâm tích hợp kiến trúc, thực hành 3 buổi & nghiệm thu | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :---: | :---: |
| **Chặng 1** | **Phần I** | Bảng hội tụ 7 bài Phần 06; vì sao **chưa chốt vai trò cuối cùng của `Devouka / Duplio`** ở mốc này; bản vẽ chiến thuật hầm `Lvl_DevourerShelter_01` hoàn chỉnh & sơ đồ phối hợp `Player` – `TheitiCluster` – `MyceliumAltarHub` | `01 – 04` | ~25 phút |
| **Chặng 2** | **Phần II** | Lịch trình thực chiến **`3 Buổi × 60 Phút`** cùng AI; hướng dẫn anh **tự chỉnh bố cục + đổi 1 luật tương tác**; đặc tả chi tiết **`3` Ca Lặp Không Lỗi**; kịch bản bấm giờ quay **Clip `30 giây`** & đóng gói 4 phần hồ sơ lưu trữ | `05 – 08` | ~25 phút |
| **Chặng 3** | **Phần III** | Chi tiết lắp ráp kỹ thuật trên Unreal Editor: bảng tọa độ phòng hầm `14m × 12m`, sơ đồ nối dây `BP_MyceliumAltarHub` kiểm ngưỡng mảnh `Theiti`, thông báo HUD `Print String` rõ ràng & chốt kiểm `Pre-Flight` trước khi bấm Package | `09 – 12` | ~25 phút |
| **Chặng 4** | **Phần IV** | **Full Source Code C++20 Kiểm Chứng Thành Tựu 6 (`5` File Hoàn Chỉnh):** `m6_room_types.h`, `m6_interactive_room.h/.cpp`, `m6_deliverables_auditor.h` và bộ kiểm thử `m6_milestone6_main.cpp` | `13 – 16` | ~30 phút |
| **Chặng 5** | **Phần V** | Lệnh Build & **Biên bản Nghiệm thu Tự động `20/20 PASS`**; phiếu tự chấm điểm thực địa trên Windows; **Bản đồ Chuyển tiếp sang Phần 07 (`Bài 049 – 056`: Lập trình C++ trong Unreal Engine)** | `17 – 20` | ~20 phút |
| **Chặng 6** | **Phần VI & VII** | Ba mẫu Prompt điều phối AI cho đúng 3 buổi làm sản phẩm, 8 bài tập tổng kết tốt nghiệp Phần 06 (`Bài A – H` có đáp án đối chiếu) & Bảng Checklist Hoàn Thành Thành Tựu 6 | `21 – 22` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. TỔNG KẾT HÀNH TRÌNH PHẦN 06 (`041 → 047`) & ĐẶC TẢ SẢN PHẨM *SHELTER AWAKENING*

### 01. Bảy Viên Gạch Phần 06 Hội Tụ Thành Sản Phẩm Unreal Độc Lập Đầu Tiên Như Thế Nào?

Anh hãy nhìn lại chặng đường từ **Bài 041 đến Bài 047**: mỗi bài học riêng lẻ vừa qua thực chất là một mảnh ghép được tính toán vừa khít để lắp vào bức tranh **Thành tựu 6** hôm nay mà không thừa một chi tiết nào:

| Bài học đã đi qua | Năng lực cốt lõi anh đã nắm | Hóa thân cụ thể trong sản phẩm Thành tựu 6 hôm nay |
| :--- | :--- | :--- |
| **Bài 041 (`Toolchain & Project`)** | Ghép khớp UE5 + VS 2022 + MSVC + SDK; nắm Tứ Trụ Nguồn Gốc | Khung dự án C++ `DevourerSandbox` biên dịch sạch và chạy ổn định. |
| **Bài 042 (`Level & Transform`)** | `Viewport/Outliner/Details/Content Browser`, `1 UU = 1 cm`, tâm `Pivot` | Căn phòng hầm trú ẩn khép kín `Lvl_DevourerShelter_01` đúng tỷ lệ con người, không chìm sàn, không `Z-Fighting`. |
| **Bài 043 (`Blueprint & Flow`)** | `Execution Pin` trắng, `Data Pin` màu, `Branch`, biến `Instance Editable`, `Child BP` | Biến đếm mảnh `Theiti` thu thập được và biến thể mốc tinh thể Cổ Đại (`+2` mảnh) kế thừa từ mốc thường (`+1` mảnh). |
| **Bài 044 (`Actor & Component`)** | *Composition*: gốc `SceneRoot (1,1,1)`, tách nhánh Hình ảnh khỏi nhánh Va chạm & Luật | `BP_TheitiResourceCluster` và `BP_MyceliumAltarHub` có cấu trúc Component sạch, đổi Mesh thoải mái không hỏng vùng cảm biến. |
| **Bài 045 (`Mesh, Material, Collision`)** | PBR `Emissive`, `Material Instance`, `BlockAll` vs `NoCollision`, `Player Collision` | Bộ áo phát quang `MI_Theiti_Active` -> đá xám `MI_Theiti_Dormant`, thảm sợi nấm đi xuyên qua được và vách đá chắn đường cứng cáp. |
| **Bài 046 (`Đóng gói sớm & Backup`)** | `Build -> Cook -> Package`, `Game Default Map`, `Quit Game`, Phục hồi sạch | Bản chạy độc lập `Windows/DevourerSandbox.exe` vào thẳng hầm, bấm `Q` thoát sạch, kèm gói lưu trữ 4 trụ cột đã kiểm chứng khôi phục. |
| **Bài 047 (`Sự kiện Overlap`)** | `OnComponentBegin/EndOverlap`, cổng lọc `Other Actor == Get Player Pawn (0)` | Cơ chế chạm mốc thu hoạch đúng 1 lần (chống cộng lặp qua 3 lượt ra/vào) và chạm Hạch rễ đánh thức mạng lưới khi đủ mảnh! |

---

### 02. Kỷ Luật Thiết Kế Quan Trọng Của Đề Cương: Vì Sao `"Chưa Chốt Vai Trò Cuối Cùng Của Devouka / Duplio"` Ở Thành Tựu 6?

Trong đề cương gốc của Bài 048 có một câu dặn dò cực kỳ sâu sắc về mặt kiến trúc sản xuất game: ***"Không chốt vai trò cuối cùng..."*** (chuyển sang thế giới *Prototype of Devourer* của anh em mình chính là: **chưa đóng đinh vai trò gameplay cuối cùng của cá thể mẹ `Devouka`, cơ chế chuyển xác chiến binh `Duplio` hay góc máy chiến thuật cố định** ngay ở Bài 048!).

Vì sao một kiến trúc sư lão luyện lại chủ động **giữ mở** quyết định đó ở cuối Phần 06?
1. **Nhân vật Template hiện tại chỉ là "con rối đo không gian":** Ở Phần 06, anh đang mượn tạm nhân vật có sẵn của Template (`BP_TopDownCharacter` hoặc `BP_ThirdPersonCharacter`) để đi bộ kiểm chứng tỷ lệ phòng hầm, va chạm và sự kiện `Overlap`.
2. **Tránh cái bẫy "Đổ bê tông cốt thép lên nền đất nháp":** Nếu ngay ở Bài 048 khi chưa học lập trình C++ trong Unreal (Phần 07: `Bài 049–056`) và chưa học hệ thống `PlayerController / Character / Enhanced Input / Camera C++` (Phần 08: `Bài 057–064`), anh đã vội vàng kéo hàng trăm sợi dây Blueprint khóa cứng cách điều khiển `Devouka` và `Duplio` vào nhân vật Template, thì sang Phần 07–08 anh sẽ phải mất công đập bỏ toàn bộ đám dây tạm đó!
3. **Đích ngắm vừa vặn và sắc gọn của Thành tựu 6:** Một phòng nhỏ hoàn chỉnh, thẩm mỹ phát quang u tối rõ nét, một chuỗi tương tác có đầu – có giữa – có kết thúc chạy mượt `100%` trên bản `.exe` độc lập ngoài Editor!

---

### 03. Bản Thiết Kế Chiến Thuật Phòng Hầm Thành Tựu 6: *Prototype of Devourer — Shelter Awakening*

Để đoạn trải nghiệm (và đoạn clip `30 giây`) của anh vừa gọn gàng vừa có nhịp điệu trò chơi cuốn hút rõ rệt (*Khám phá -> Vượt vật cản -> Thu thập -> Đánh thức căn cứ -> Kết thúc*), chúng ta bố trí phòng hầm khép kín **`Lvl_DevourerShelter_01`** rộng **`14 m × 12 m`** (`1400 cm × 1200 cm`) với sơ đồ không gian như sau:

```mermaid
flowchart LR
    Spawn["1. KHU XUẤT PHÁT (Tây Hầm X=-450, Y=0): PlayerStart đặt êm trên sàn Z=0, nhìn về hướng Đông"]
    Moss["2. VÙNG ĐI XUYÊN (X=-200, Y=0): Thảm sợi nấm Mycelium_WalkableMoss (NoCollision) bước qua tự do"]
    Wall["3. VÁCH ĐÁ CHẶN GIỮA (X=0, Y=-120..+120): CoverWall_CenterBlocker (BlockAll cao 1.6m) buộc người chơi đi vòng!"]
    Nodes["4. BA MỐC TINH THỂ THEITI: Mốc Bắc (+1), Mốc Nam (+1) & Mốc Cổ Đại Phía Đông (+2 mảnh) = Tổng 4 mảnh"]
    Altar["5. HẠCH RỄ CỘNG HƯỞNG (BP_MyceliumAltarHub tại X=-200, Y=+350): Đủ ngưỡng mảnh bước vào sẽ Bừng Sáng Thức Tỉnh!"]

    Spawn --> Moss --> Wall
    Wall -- "Đi vòng qua hai cánh Bắc / Nam" --> Nodes --> Altar
```

**Vòng lặp tương tác trọn vẹn trong `30` giây trải nghiệm:**
1. **Khởi động (`00s`):** Mở `DevourerSandbox.exe` ngoài Windows -> vào thẳng phòng hầm tối với 3 cụm tinh thể `Theiti` đang phát sáng xanh lục lam (`MI_Theiti_Active`) và Hạch rễ `BP_MyceliumAltarHub` đang ngủ im màu rêu tím trầm (`MI_Mycelium_Moss`).
2. **Di chuyển & Thẩm định va chạm (`05s`):** Nhân vật đi xuyên thẳng qua đám sợi nấm `Mycelium_WalkableMoss` (`NoCollision`), tiến tới đụng phải bức vách đá chắn `CoverWall_CenterBlocker` (`BlockAll`) rồi vòng sang cánh Bắc/Đông.
3. **Thu hoạch & Kiểm chứng chống cộng lặp (`15s`):** Chạm vào Mốc Bắc (`+1` mảnh, tinh thể tắt sang đá xám `MI_Theiti_Dormant`); thử bước ra rồi bước vào lại ngay Mốc Bắc thấy báo `[DEPLETED +0]` (ví giữ nguyên `1`). Tiếp tục chạy sang Mốc Cổ Đại phía Đông thu hoạch `+2` mảnh (ví lên `3`, hoặc nhặt nốt Mốc Nam lên `4` mảnh theo ngưỡng anh tự chọn!).
4. **Đánh thức Hạch rễ & Thoát sạch (`25s – 30s`):** Bước vào vòng cảm biến của **`BP_MyceliumAltarHub`**: nếu tới sớm khi chưa đủ mảnh thì Hạch rễ báo `[LOCKED - Need more Theiti]`; khi đã đủ mảnh bước vào, Hạch rễ lập tức đổi toàn bộ thân trụ sang chất liệu hào quang **`MI_Mycelium_Awakened`** sáng rực rỡ và báo `[SHELTER AWAKENED! Press Q to Exit]` -> bấm phím **`Q`** khép cửa sổ game mượt mà về Desktop!

---

### 04. Dòng Chảy Dữ Liệu Giữa Ba Thực Thể Trong Phòng (`PlayerPawn` · `TheitiCluster` · `MyceliumAltarHub`)

Ở giai đoạn Phần 06 (trước khi ta viết `GameState` hay `Subsystem` bằng C++ ở các phần sau), đâu là nơi sạch sẽ và đơn giản nhất để lưu con số **`CollectedTheitiShards` (Ví mảnh `Theiti` đã nhặt trong lượt)** sao cho cả `BP_TheitiResourceCluster` lẫn `BP_MyceliumAltarHub` đều đọc/ghi được dễ dàng?

**Giải pháp chuẩn gọn nhất cho Phần 06 — Đặt biến `CollectedTheitiShards` (`Integer = 0`) ngay trên lớp Nhân vật người chơi (`BP_TopDownCharacter` hoặc `BP_ThirdPersonCharacter`):**
- Khi `BP_TheitiResourceCluster` bắt được `OnComponentBeginOverlap` mà `Other Actor == Get Player Pawn (0)` và `!bIsHarvested`:
  - Ta dùng đúng 1 nút **`Cast To BP_TopDownCharacter`** (hoặc lớp Character của Template anh đang dùng) trên `Other Actor` -> đọc `CollectedTheitiShards + ShardRewardAmount` -> gán lại `Set CollectedTheitiShards`!
- Khi người chơi bước vào `BP_MyceliumAltarHub`:
  - Hạch rễ cũng kiểm tra `Other Actor == Get Player Pawn (0)` -> `Cast To BP_TopDownCharacter` -> đọc `CollectedTheitiShards >= RequiredShardsToAwaken`! Nếu đạt ngưỡng thì bật cờ `bIsAltarAwakened = true` và đổi sang `MI_Mycelium_Awakened`!

*(Quá gọn gàng, dữ liệu đi thẳng từ Người nhặt -> Ví trên lưng Người nhặt -> Hạch rễ kiểm tra Ví trên lưng Người nhặt, hoàn toàn không dùng biến toàn cục ma quái và tự động reset sạch về `0` mỗi khi mở lại màn chơi!).*

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> Trong sơ đồ phòng hầm Thành tựu 6 ở trên, giả sử `BP_MyceliumAltarHub` yêu cầu `RequiredShardsToAwaken = 3`. Ngay lúc vừa vào game (`CollectedTheitiShards = 0`), người chơi chưa nhặt mỏ `Theiti` nào mà chạy thẳng vào đứng trong vòng cảm biến của `BP_MyceliumAltarHub`, sau đó bước ra đi nhặt đủ `3` mảnh `Theiti` rồi quay trở lại bước vào `BP_MyceliumAltarHub` lần thứ hai.
> Hỏi: Ở lần ghé đầu tiên (`0/3` mảnh), `BP_MyceliumAltarHub` **có được phép bật nhầm cờ khóa `bIsAltarAwakened = true` không**? Vì sao?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> - **TUYỆT ĐỐI KHÔNG!** Ở lần ghé đầu tiên khi `CollectedTheitiShards (0) < RequiredShardsToAwaken (3)`, Hạch rễ chỉ in thông báo nhắc nhở `[ALTAR LOCKED: 0/3 Shards]` và **phải giữ nguyên `bIsAltarAwakened = false`**!
> - Nếu lỡ bật nhầm cờ khóa `bIsAltarAwakened = true` ở lần ghé chưa đủ mảnh, thì lúc người chơi đi nhặt đủ `3/3` mảnh quay lại lần thứ hai, Hạch rễ sẽ bị kẹt chết vĩnh viễn không thể thức tỉnh được nữa! Cờ khóa một lần `bIsAltarAwakened = true` chỉ được gán **bên trong nhánh đã thỏa mãn đủ `CollectedTheitiShards >= RequiredShardsToAwaken`**.
> </details>

---

# CHẶNG 2 — PHẦN II. LỊCH TRÌNH THỰC CHIẾN `3 BUỔI × 60 PHÚT` CÙNG AI, TỰ CHỈNH LUẬT & ĐÓNG GÓI HỒ SƠ BÀN GIAO

### 05. Kế Hoạch Phân Bổ `3 Buổi × 60 Phút` — Chậm Mà Chắc, Mỗi Buổi Chốt Một Cột Mốc Sống!

Đề cương Bài 048 thiết kế nhịp làm sản phẩm cực kỳ khoa học cho người tự học: **chia làm `3 buổi`, mỗi buổi gói gọn đúng `60 phút`**. Anh đừng cố thức khuya dồn cả 3 buổi vào một đêm mệt mỏi — cứ thong thả đi đúng 3 nấc thang dưới đây, hết mỗi buổi bấm `Ctrl + Shift + S` (`Save All`) là thấy thành quả lớn lên rõ rệt:

| Buổi thực hành (`60 phút`) | Trọng tâm công việc | Đầu ra chốt sổ cuối buổi (`Definition of Done`) |
| :--- | :--- | :--- |
| **BUỔI 1 (`60 phút`)** *Dựng Không Gian, Ánh Sáng & Kính X-Quang Va Chạm* | 1. Mở `DevourerSandbox`, tạo/hoàn thiện phòng khép kín `Lvl_DevourerShelter_01` (`14m × 12m`, sàn, 4 tường bao + trần/ánh sáng hầm tối). 2. Đặt vùng đi được (`Mycelium_WalkableMoss` — `NoCollision`) và vùng bị chặn (`CoverWall` — `BlockAll`), **tự tay đổi bố cục vách chắn theo ý anh**. 3. Hoàn thiện `M_TheitiCrystal_Master` + 4 `Material Instance` (`MI_Theiti_Active`, `MI_Theiti_Dormant`, `MI_Mycelium_Moss`, `MI_Mycelium_Awakened`). | Bật kính X-quang `Player Collision` sạch lỗi; bấm `Play` trong Editor đi bộ mượt khắp hầm, xuyên qua thảm rêu và bị chặn đúng ở vách đá! |
| **BUỔI 2 (`60 phút`)** *Ghép Actor/Component, Nối Overlap & Tự Sửa 1 Luật* | 1. Thêm biến `CollectedTheitiShards` lên Character mẫu. 2. Hoàn thiện `BP_TheitiResourceCluster` + tạo biến thể con `BP_TheitiResourceCluster_Ancient` (`+2` mảnh). 3. Dựng `BP_MyceliumAltarHub` kiểm ngưỡng mảnh `Theiti`. 4. **Tự tay chỉnh 1 biến thể luật tương tác của riêng anh** và kiểm định đủ 3 ca lặp + thả thùng vật lý `DummyCrate` trong Editor! | Trong `PIE`: Thùng vật lý không kích hoạt sai; nhặt tinh thể đổi màu chuẩn; ra/vào 3 lần không cộng lặp; đủ mảnh đánh thức Hạch rễ sáng rực! |
| **BUỔI 3 (`60 phút`)** *Đóng Gói `.exe` Độc Lập, Quay Clip `30s` & Lưu Trữ* | 1. Dọn `Update Redirector References`, khóa `Game Default Map = Lvl_DevourerShelter_01`, gắn phím `Q -> Quit Game`. 2. Xuất `Package Project (Windows - Development)` ra `D:\UEBuilds\Milestone06\`. 3. **Tắt hẳn Editor**, mở `DevourerSandbox.exe` test trọn 3 ca lặp và **quay clip `30 giây`**. 4. Nén gói `CleanSource.zip` (4 trụ gốc) và thử phục hồi sạch! | Có đủ bộ tứ bàn giao: Bản `Windows/` chạy độc lập mượt, Gói nguồn sạch phục hồi được, Log/Manifest và Clip `30 giây` kỷ niệm! |

---

### 06. Dấu Ấn Sáng Tạo Của Riêng Anh: Tự Chỉnh Bố Cục Phòng Hầm & Tự Đổi Một Luật Tương Tác!

Một nguyên tắc bất di bất dịch của lộ trình POA96 là: **AI có thể hỗ trợ dựng khung mẫu, nhưng anh mới là Đạo diễn quyết định bố cục không gian và luật chơi!**
Ở Buổi 1 và Buổi 2, anh hãy chủ động thực hiện **2 thay đổi mang dấu ấn cá nhân** sau (vừa cực dễ làm trong 5 phút, vừa chứng minh anh hiểu thật bản chất chứ không gõ vẹt theo sách):

1. **Tự thiết kế lại Bố cục Hành lang che chắn (*Custom Layout*):**
   - Thay vì chỉ để 1 bức vách thẳng đứng giữa phòng như bản mẫu, anh hãy dùng `Alt + Kéo` và `Local Space` (`Ctrl + ~` ở Bài 042) xoay dựng một **hành lang chữ Z hoặc góc khuất chữ L** che giấu cụm tinh thể Cổ Đại `BP_TheitiResourceCluster_Ancient`, đặt thêm các mảng sợi nấm `NoCollision` dẫn đường phát sáng mờ dưới đất!
2. **Tự chọn và sửa `1` Biến Thể Luật Tương Tác (*Custom Interaction Rule* — chọn 1 trong 3 ý tưởng hấp dẫn dưới đây):**
   - *Biến thể Luật 1 (Nâng ngưỡng toàn phần):* Đổi `RequiredShardsToAwaken` của `BP_MyceliumAltarHub` từ `3` lên **`4` mảnh** — bắt buộc người chơi phải tìm và thu hoạch sạch toàn bộ cả `3` cụm mốc trong phòng (`1 + 1 + 2 = 4`) mới đủ sức đánh thức Hạch rễ! *(Đã kiểm chứng tự động ở ca `M6-17` của Lab C++20!)*.
   - *Biến thể Luật 2 (Mỏ tinh thể giàu `2` tầng khai thác):* Cho mốc Cổ Đại có `RemainingUses = 2` (lần đầu chạm nhận `+1` mảnh và hạ sang màu sáng yếu `MI_Theiti_HalfGlow`; phải bước ra rồi bước vào lần thứ hai mới rút nốt `+1` mảnh cuối cùng và chuyển sang đá xám `MI_Theiti_Dormant`!).
   - *Biến thể Luật 3 (Bẫy rò rỉ năng lượng `Invader` cạnh cửa):* Đặt thêm một vùng cảm biến đỏ `BP_InvaderHazardZone`: nếu người chơi lỡ bước vào vùng đỏ này khi trên người đang cầm mảnh `Theiti` (`CollectedTheitiShards > 0`) mà chưa kịp nộp về Hạch rễ, sẽ bị tiêu hao mất `-1` mảnh (kẹp `Max(0, Shards - 1)` không bao giờ âm!).

---

### 07. Bộ Kịch Bản Nghiệm Thu `"Ba Ca Lặp Không Lỗi"` Trên Bản Độc Lập `.exe` Ngoài Editor

Khi đã tắt hẳn Unreal Editor ở Buổi 3 và nháy đúp mở **`DevourerSandbox.exe`**, anh hãy cầm đúng tờ phiếu **3 Ca Lặp Bắt Buộc** này để tự nghiệm thu sản phẩm của mình như một kỹ sư QA chuyên nghiệp:

| Mã Ca Kiểm Thử | Thao tác thực hiện trực tiếp trên bản `.exe` độc lập | Kết quả bắt buộc phải đạt (`PASS Criteria`) |
| :--- | :--- | :--- |
| **CA LẶP 1:** *Đi vào / ra cùng một mốc `Theiti` `3` lần liên tiếp* | Lái nhân vật bước vào Mốc Bắc (Lần 1) -> bước hẳn ra ngoài vòng cầu -> bước vào lại Mốc Bắc (Lần 2) -> bước ra -> bước vào lại Mốc Bắc (Lần 3). | - Lần 1: Cộng đúng số mảnh quy định (`+1`), tinh thể đổi tức thì sang đá xám `MI_Theiti_Dormant`. - Lần 2 & Lần 3: Báo `[DEPLETED +0]`, **con số tổng mảnh trong ví đứng yên tuyệt đối, không cộng lặp, không văng lỗi**! |
| **CA LẶP 2:** *Vật lạ chạm vùng & Kiểm tra ngưỡng khóa Hạch rễ nhiều lần* | 1. Quan sát lúc vừa vào game (mặt sàn chạm cầu + hộp `DummyCrate` rơi xuyên qua vòng cầu mỏ & Hạch rễ). 2. Lái nhân vật ghé vào Hạch rễ khi mới có `1/3` mảnh -> bước ra đi nhặt thêm đủ `3/3` mảnh -> bước vào lại Hạch rễ -> bước ra rồi bước vào lại Hạch rễ lần nữa. | - Vật lạ & mặt sàn: **`0` kích hoạt sai**! - Lúc `1/3` mảnh: Hạch rễ từ chối thức tỉnh, giữ màu trầm `MI_Mycelium_Moss`. - Lúc `3/3` mảnh: Hạch rễ bừng sáng `MI_Mycelium_Awakened`; bước ra/vào thêm lần nữa vẫn giữ vững trạng thái đã thức tỉnh không lỗi! |
| **CA LẶP 3:** *Khởi động -> Tương tác -> Thoát sạch `3` phiên chạy liên tiếp* | Mở `DevourerSandbox.exe` (Phiên 1) -> chơi hết vòng -> bấm phím **`Q`** thoát về Desktop. Lập tức nháy đúp mở lại `DevourerSandbox.exe` (Phiên 2 & Phiên 3) chơi lại và bấm `Q` thoát. | Cả 3 phiên khởi động đều vào thẳng đúng hầm `Lvl_DevourerShelter_01`, ở đầu mỗi phiên mới ví luôn reset sạch về `0` và cả 3 mốc tinh thể đều sáng xanh trở lại, thoát sạch không treo tiến trình ngầm trong Task Manager! |

---

### 08. Cầm Tay Chỉ Việc Cách Quay Clip `30 Giây` Kỷ Niệm & Cấu Trúc Thư Mục Bàn Giao Thành Tựu 6

Đề cương Bài 048 có một yêu cầu rất đáng yêu và giàu ý nghĩa tinh thần: ***"giữ build, source/asset và một clip 30 giây."***
Vì sao một đoạn clip ngắn `30 giây` lại quý giá đến thế? Bởi vì 3 tháng nữa khi anh đã đi sâu vào code C++ phức tạp ở Phần 08–09, mở xem lại đoạn video `30 giây` căn hầm `Devourer` đầu tiên phát sáng chạy bằng file `.exe` của chính mình sẽ tiếp cho anh một nguồn năng lượng tự hào không gì sánh bằng!

**Cách quay Clip `30 giây` siêu nhẹ ngay trên Windows 10/11 (Không cần cài thêm bất kỳ phần mềm ngoài nào!):**
1. Mở `D:\UEBuilds\Milestone06\Windows\DevourerSandbox.exe`. Nếu muốn dễ nhìn đồng hồ bấm giờ, bấm **`Alt + Enter`** để game chạy ở chế độ cửa sổ lớn gọn gàng.
2. Nhấn tổ hợp phím tích hợp sẵn của Windows: **`Windows + Alt + R`** (*Xbox Game Bar Capture* — góc phải màn hình sẽ hiện thanh đếm giây đỏ `00:01...`, hoặc dùng công cụ có sẵn **`Snipping Tool` -> biểu tượng Máy quay Video -> `New`** trên Windows 11!).
3. **Diễn đúng kịch bản `30 giây` vàng:**
   - `Giây 00 – 07`: Lướt qua thảm sợi nấm `NoCollision`, chạm nhẹ vào vách chắn `BlockAll` rồi vòng sang Mốc Bắc.
   - `Giây 07 – 18`: Thu hoạch Mốc Bắc (quay rõ khoảnh khắc tinh thể tắt đèn sang đá xám!), lùi ra rồi bước vào lại 1 nhịp để hiện dòng `[DEPLETED +0]` chứng minh chống cộng lặp, rồi lướt sang ăn Mốc Cổ Đại (`+2`).
   - `Giây 18 – 26`: Tiến vào Hạch rễ `BP_MyceliumAltarHub` chứng kiến trụ rễ bừng sáng hào quang `MI_Mycelium_Awakened`!
   - `Giây 26 – 30`: Nhấn phím **`Q`** để thấy cửa sổ trò chơi tự khép lại mượt mà về màn hình Windows -> bấm `Win + Alt + R` dừng quay! (Video tự động lưu tại `C:\Users\<TenUser>\Videos\Captures\`).

Sau đó, anh cất gọn **Bộ Tứ Hồ Sơ Thành Tựu 6** vào một thư mục lưu trữ cột mốc ngăn nắp:
```text
D:\POA96_Milestones\Milestone06_DevourerInteractiveRoom\
├── 1_StandaloneBuild\Windows\             <-- Trọn gói bản chạy độc lập (.exe + Engine + Paks)
├── 2_CleanProjectSource\                  <-- Bản nén Tứ Trụ Nguồn Gốc (.uproject, Source, Content, Config)
├── 3_Manifest_And_TestLog\                <-- TOOLCHAIN_MANIFEST.md + Biên bản tích kiểm 3 ca lặp
└── 4_ShowcaseClip_30s\                    <-- Tệp video .mp4 dài ~30 giây ghi hình bản chạy độc lập!
```

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Khi đóng gói thư mục `2_CleanProjectSource\` trong bộ hồ sơ lưu trữ Thành tựu 6 ở trên, anh có cần chép các thư mục `Intermediate/`, `DerivedDataCache/`, `Binaries/` và `Saved/` nặng nhiều `GB` vào đó không? Và làm sao anh dám chắc `100%` gói `2_CleanProjectSource\` của mình dùng được trong tương lai?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> - **Tuyệt đối KHÔNG chép `Intermediate/`, `DerivedDataCache/`, `Binaries/`, `Saved/`!** Chỉ giữ đúng **Tứ Trụ Nguồn Gốc** (`DevourerSandbox.uproject`, `Source/`, `Content/`, `Config/` kèm `.gitignore`, `.gitattributes`, `TOOLCHAIN_MANIFEST.md`).
> - Để chắc chắn `100%` gói nguồn sạch đó sống khỏe, ta áp dụng đúng bài diễn tập Bài 046: giải nén thử gói đó sang một thư mục độc lập (`D:\UERecoveryTest\`), chạy *Generate Visual Studio project files* -> Build trong Visual Studio -> mở lên xác nhận chạy mượt trước khi cất vào kho lưu trữ cột mốc!
> </details>

---

# CHẶNG 3 — PHẦN III. CHI TIẾT LẮP RÁP KỸ THUẬT TRÊN UNREAL EDITOR CHO PHÒNG HẦM `SHELTER AWAKENING`

### 09. Bảng Tọa Độ & Cấu Hình Tổng Thể Các Thực Thể Chính Trong `Lvl_DevourerShelter_01` (`14m × 12m`)

Dưới đây là bảng thông số tham chiếu hoàn chỉnh cho căn hầm `14 m × 12 m` (anh hoàn toàn tự do xê dịch đổi bố cục vách chắn ở Bước tự chỉnh theo Mục 06!):

| Tên `Instance` trong `Outliner` | Lớp / Khối gốc | `Location (X, Y, Z)` (`cm`) | `Scale (X, Y, Z)` | `Material` khởi đầu | `Collision` & Ghi chú vai trò |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`Floor_Shelter`** | `Cube` | `(0, 0, -10)` | `(14.0, 12.0, 0.2)` | Đá tối sàn hầm | `BlockAll` *(Mặt trên phẳng đúng tại `Z = 0`)* |
| **`Wall_North / South`** | `Cube` | `(±685, 0, 175)` | `(0.3, 12.0, 3.5)` | Đá vách hầm | `BlockAll` *(Tường Bắc & Nam cao `3.5 m`)* |
| **`Wall_West / East`** | `Cube` | `(0, ±585, 175)` | `(13.4, 0.3, 3.5)` | Đá vách hầm | `BlockAll` *(Lọt khít `13.4 m`, không `Z-Fighting`!)* |
| **`PlayerStart`** | `PlayerStart` | `(-450, 0, 100)` | `(1.0, 1.0, 1.0)` | *(Vô hình khi chơi)* | Không báo `BAD size`, đứng ngoài mọi vòng `Overlap`! |
| **`Mycelium_WalkableMoss`** | `Cylinder` | `(-200, 0, 15)` | `(2.5, 2.5, 0.3)` | `MI_Mycelium_Moss` | **`NoCollision`** *(Vùng đi bộ xuyên qua êm ái)* |
| **`CoverWall_CenterBlocker`** | `Cube` | `(0, 0, 80)` | `(0.5, 2.4, 1.6)` | Đá giáp chắn | **`BlockAll`** *(Cao `1.6 m > 45 cm` -> Chặn cứng!)* |
| **`TheitiCluster_North`** | `BP_TheitiResourceCluster` | `(150, -320, 0)` | `(1.0, 1.0, 1.0)` | `MI_Theiti_Active` | `OverlapAllDynamic` (`Radius 160 cm`), thưởng **`+1`** mảnh |
| **`TheitiCluster_South`** | `BP_TheitiResourceCluster` | `(150, 320, 0)` | `(1.0, 1.0, 1.0)` | `MI_Theiti_Active` | `OverlapAllDynamic` (`Radius 160 cm`), thưởng **`+1`** mảnh |
| **`TheitiCluster_AncientEast`** | `BP_TheitiResourceCluster_Ancient` | `(420, 0, 0)` | `(1.0, 1.0, 1.0)` | `MI_Theiti_Active` | *Child Blueprint*: Mesh trụ cao, thưởng **`+2`** mảnh! |
| **`MyceliumAltarHub_01`** | `BP_MyceliumAltarHub` | `(-200, 350, 0)` | `(1.0, 1.0, 1.0)` | `MI_Mycelium_Moss` | `OverlapAllDynamic` (`Radius 180 cm`), đòi **`3` (hoặc `4`)** mảnh! |

---

### 10. Thiết Kế Thực Thể Trung Tâm `BP_MyceliumAltarHub` (Hạch Rễ Đánh Thức Mạng Lưới Sinh Học)

Thực thể **`BP_MyceliumAltarHub`** được lắp ráp theo đúng chuẩn **Composition (Bài 044)** và **Cổng Lọc Overlap (Bài 047)**:
- **Cây `Components`:**
  1. `SceneRoot` (`Scale = 1, 1, 1` đặt sát sàn `Z = 0`).
  2. `AltarPillarMesh` (`Cylinder` đặt `Relative Z = 70`, `Scale = 1.6, 1.6, 1.4`, `BlockAll` ở lõi tâm `80 cm`, mặc áo khởi đầu `MI_Mycelium_Moss`).
  3. `AltarActivationSphere` (`Sphere Collision` đặt `Relative Z = 90`, `Sphere Radius = 180.0 cm`, `OverlapAllDynamic`, `[x] Generate Overlap Events`, bỏ tích `Hidden in Game` để thấy vòng rễ trên sàn!).
- **Biến thành viên:**
  - `RequiredShardsToAwaken` (`Integer`, mặc định `3` — hoặc `4` khi anh chỉnh luật, **mở con mắt `Instance Editable`**).
  - `bIsAltarAwakened` (`Boolean`, mặc định `false`, **nhắm con mắt**).
- **Luồng thực thi trên `On Component Begin Overlap (AltarActivationSphere)`:**

```mermaid
flowchart LR
    Ev["[1] On Component Begin Overlap (AltarActivationSphere)"]
    GateWho{"[2] Branch: OtherActor == GetPlayerPawn(0)?"}
    CastChar["[3] Cast To Character Mẫu -> Đọc biến CollectedTheitiShards"]
    GateAlready{"[4] Branch: bIsAltarAwakened == true?"}
    PrintDone["Print String (Xanh lá): '[ALTAR] Mang luoi Mycelium da thuc tinh! Bam [Q] de Thoat.'"]
    GateEnough{"[5] Branch: CollectedTheitiShards >= RequiredShardsToAwaken?"}
    AwakenAct["[6A] Set bIsAltarAwakened = true -> Set Material (AltarPillarMesh -> MI_Mycelium_Awakened) -> Print '[SHELTER AWAKENED!]'"]
    LockedAct["[6B] Giữ nguyên bIsAltarAwakened = false -> Print (Cam): '[ALTAR LOCKED] Can du manh Theiti!'"]

    Ev --> GateWho
    GateWho -- "True" --> CastChar --> GateAlready
    GateAlready -- "True" --> PrintDone
    GateAlready -- "False" --> GateEnough
    GateEnough -- "True (Đủ mảnh!)" --> AwakenAct
    GateEnough -- "False (Chưa đủ!)" --> LockedAct
```

---

### 11. Năm Chốt Kiểm Tra Trước Giờ Xuất Xưởng (`Pre-Packaging Preflight Check`)

Trước khi bấm nút `Platforms -> Windows -> Package Project` ở Buổi 3, anh lướt mắt đúng 30 giây qua **5 chốt khóa** sau để đảm bảo thành công ngay từ lần đóng gói đầu tiên:
1. Tất cả các Blueprint (`Character`, `BP_TheitiResourceCluster`, `BP_TheitiResourceCluster_Ancient`, `BP_MyceliumAltarHub`) đều đã bấm **`Compile` hiện dấu tích xanh lá `✅`**.
2. Đã bấm **`Ctrl + Shift + S` (`Save All`)** — không còn bất kỳ tệp nào có dấu hoa thị `*` trong `Content Browser`.
3. Trong `Project Settings -> Maps & Modes`, cả `Editor Startup Map` lẫn **`Game Default Map`** đều đã chỉ đích danh **`Lvl_DevourerShelter_01`**.
4. Phím **`Keyboard Q -> Quit Game`** đã được nối và thử nghiệm hoạt động.
5. Cấu hình đóng gói chọn **`Development`** (để hiện rõ các dòng thông báo trạng thái `[HARVESTED]`, `[DEPLETED +0]`, `[SHELTER AWAKENED!]` trong đoạn video clip `30 giây`!), và thư mục đích trỏ ra ngoài gốc dự án (`D:\UEBuilds\Milestone06\`).

---

### 12. Trạm Kiểm Chứng Kiến Trúc Trước Khi Đọc Bộ Mã Nguồn Kiểm Định `20/20 PASS`

Hãy nhìn sự trưởng thành vượt bậc của anh ở thời điểm này: chỉ qua 8 bài của Phần 06 (`041 -> 048`), Unreal Engine 5 đối với anh không còn là một khối phần mềm `60 GB` bí ẩn đáng sợ nữa. Anh đã biết từng thư mục trên đĩa cứng làm nhiệm vụ gì, từng con số `Transform` tính bằng centimet ra sao, từng sợi dây trắng/màu trong Blueprint vận hành theo quy luật nào, cách tách Hình ảnh khỏi Va chạm & Luật bằng `Composition`, và cách tự tay đóng gói ra một trò chơi độc lập chạy ngoài Windows!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Trong `BP_MyceliumAltarHub` (Mục 10), lõi cột nấm ở tâm `AltarPillarMesh` có bán kính `80 cm` đặt `BlockAll`, còn vòng cầu cảm biến `AltarActivationSphere` gắn ngang hàng dưới `SceneRoot` có bán kính `180 cm` đặt `OverlapAllDynamic`.
> Hỏi: Nếu một bạn lỡ đặt ngược `Sphere Radius` của `AltarActivationSphere` chỉ còn **`50 cm`** (nhỏ hơn bán kính `80 cm` của lõi cột đặc `BlockAll`!), chuyện gì sẽ xảy ra khi người chơi chạy lại gần Hạch rễ để nộp mảnh `Theiti`?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> - Người chơi sẽ **KHÔNG BAO GIỜ kích hoạt được Hạch rễ**!
> - Vì lõi cột `BlockAll` rộng `80 cm` đã chặn cứng bước chân nhân vật ngay từ khoảng cách `80 cm` tính từ tâm, viên nang nhân vật không tài nào chạm tới được vòng cầu cảm biến `50 cm` nằm thụt sâu bên trong ruột cột đá! Vòng cảm biến `Overlap` bao quanh một vật cản đặc **luôn phải có bán kính lớn hơn đáng kể** so với vỏ `BlockAll` ở tâm (như `180 cm > 80 cm`).
> </details>

---

# CHẶNG 4 — PHẦN IV. MÃ NGUỒN C++20 KIỂM CHỨNG TÍCH HỢP TOÀN DIỆN THÀNH TỰU 6 (`5` FILE HOÀN CHỈNH)

Để nối liền cây cầu giữa tư duy lập trình C++20 vững chắc của anh (Phần 01–05) với toàn bộ không gian 3D của Phần 06 (và làm bước đệm ấm máy ngay trước thềm **Phần 07 — Lập trình C++ trong Unreal**!), chúng ta đóng gói toàn bộ quy tắc không gian, va chạm, biến thể Component, tương tác `Overlap` đa lượt, vòng đời thoát/khởi động lại bản độc lập và bộ kiểm toán hồ sơ bàn giao Thành tựu 6 vào một dự án C++20 gồm **5 file sạch chuẩn** dưới đây.

### 13. File 1/5 (`m6_room_types.h`) & File 2/5 (`m6_interactive_room.h`) — Đặc Tả Thực Thể Và Hợp Đồng Phiên Chạy Độc Lập

#### File 1/5: `m6_room_types.h`

```cpp
#ifndef POA48_M6_ROOM_TYPES_H
#define POA48_M6_ROOM_TYPES_H

#include <string>

namespace devourer::m6 {

struct Vec3Cm {
    double x{0.0};
    double y{0.0};
    double z{0.0};
};

struct Aabb3D {
    Vec3Cm minCm{0.0, 0.0, 0.0};
    Vec3Cm maxCm{0.0, 0.0, 0.0};
};

enum class CollisionMode {
    NoCollision,
    OverlapAllDynamic,
    BlockAll
};

enum class WorldActorTag {
    StaticEnvironment,
    PhysicsPropCrate,
    DuplioTemplatePawn
};

struct MovingEntity {
    int actorId{0};
    std::string label{};
    WorldActorTag tag{WorldActorTag::StaticEnvironment};
    Vec3Cm positionCm{0.0, 0.0, 0.0};
    double capsuleRadiusCm{40.0};
    double capsuleHalfHeightCm{90.0};
    bool generatesOverlapEvents{true};
};

struct StaticObstacleSpec {
    std::string label{};
    Aabb3D worldBoxCm{};
    CollisionMode collisionMode{CollisionMode::BlockAll};
    bool hasSimpleCollisionHull{true};
    std::string materialName{"MI_Shelter_Rock"};
};

// Component-composed Theiti Crystal Cluster (POA44 + POA45 + POA47)
struct TheitiClusterNode {
    std::string outlinerLabel{};
    Vec3Cm rootWorldLocationCm{0.0, 0.0, 0.0};
    Vec3Cm rootScale{1.0, 1.0, 1.0}; // Must remain (1,1,1) neutral root!
    double harvestSphereRadiusCm{180.0};
    CollisionMode sphereCollisionMode{CollisionMode::OverlapAllDynamic};
    bool sphereGeneratesOverlap{true};

    // Visual branch (independent of collision & yield logic!)
    std::string visualMeshAsset{"/Engine/BasicShapes/Cone"};
    std::string currentMaterial{"MI_Theiti_Active"};

    // Yield logic component state
    int shardYieldValue{1};
    bool isHarvested{false};
    int validHarvestCount{0};
    bool playerCurrentlyInside{false};
};

// Central Mycelium Altar Hub requiring N collected Theiti shards to awaken!
struct MyceliumAltarHub {
    std::string outlinerLabel{"BP_MyceliumAltarHub_01"};
    Vec3Cm rootWorldLocationCm{0.0, 0.0, 0.0};
    double activationSphereRadiusCm{220.0};
    int requiredShardsToAwaken{3};
    bool isAwakened{false};
    bool playerCurrentlyInside{false};
    int activationCheckCount{0};
    std::string currentMaterial{"MI_Mycelium_Moss"};
};

} // namespace devourer::m6

#endif // POA48_M6_ROOM_TYPES_H
```

#### File 2/5: `m6_interactive_room.h`

```cpp
#ifndef POA48_M6_INTERACTIVE_ROOM_H
#define POA48_M6_INTERACTIVE_ROOM_H

#include "m6_room_types.h"

#include <cstddef>
#include <string>
#include <vector>

namespace devourer::m6 {

enum class MoveResult {
    MovedCleanly,
    BlockedBySolidObstacle,
    RejectedAfterGameQuit
};

class InteractiveShelterSession {
public:
    explicit InteractiveShelterSession(int requiredAltarShards = 3);

    // Resets the entire level as if launching a fresh standalone .exe session
    void LaunchStandaloneMap(int requiredAltarShards = 3);

    bool IsRunning() const { return isSessionRunning_; }
    bool DidExitCleanly() const { return exitedCleanlyViaQuitCommand_; }

    const MovingEntity& PlayerPawn() const { return playerPawn_; }
    int CollectedTheitiShards() const { return collectedTheitiShards_; }
    const MyceliumAltarHub& AltarHub() const { return altarHub_; }
    const std::vector<TheitiClusterNode>& TheitiNodes() const { return theitiNodes_; }
    const std::vector<std::string>& ScreenLog() const { return screenLog_; }

    // Verifies PlayerStart is above floor and NOT pre-overlapping any trigger at T=0
    bool VerifyCleanSpawnPlacement() const;

    // Swaps visual mesh on a Theiti node without touching collision or yield rules (POA44)
    bool SwapNodeVisualMesh(std::size_t nodeIndex, const std::string& newMeshPath);

    // Moves an arbitrary entity (Player or Physics Prop) and processes Blocking + Overlaps
    MoveResult MoveEntityTo(MovingEntity& entity, const Vec3Cm& targetPosCm);
    MoveResult MovePlayerTo(const Vec3Cm& targetPosCm);

    // Clean standalone Quit Game trigger (POA46)
    bool RequestQuitGame();

private:
    Aabb3D MakeEntityAabb(const MovingEntity& entity, const Vec3Cm& posCm) const;
    bool IsBlockedByAnyObstacle(const Aabb3D& candidateBox) const;
    void EvaluateAllOverlapsForEntity(const MovingEntity& entity);
    void HandleTheitiNodeProximity(TheitiClusterNode& node, const MovingEntity& entity);
    void HandleAltarProximity(const MovingEntity& entity);

    bool isSessionRunning_{false};
    bool exitedCleanlyViaQuitCommand_{false};
    double floorTopZCm_{0.0};

    MovingEntity playerPawn_{};
    int collectedTheitiShards_{0};

    std::vector<StaticObstacleSpec> obstacles_{};
    std::vector<TheitiClusterNode> theitiNodes_{};
    MyceliumAltarHub altarHub_{};
    std::vector<std::string> screenLog_{};
};

} // namespace devourer::m6

#endif // POA48_M6_INTERACTIVE_ROOM_H
```

---

### 14. File 3/5 (`m6_interactive_room.cpp`) — Lõi Vật Lý Không Gian, Bậc Thềm, Thu Hoạch `Overlap` & Đánh Thức Hạch Rễ

```cpp
#include "m6_interactive_room.h"

#include <algorithm>
#include <cmath>

namespace devourer::m6 {

namespace {

constexpr double kMaxStepHeightCm{45.0};

bool DoAabbIntersect(const Aabb3D& a, const Aabb3D& b) {
    return (a.minCm.x <= b.maxCm.x && a.maxCm.x >= b.minCm.x) &&
           (a.minCm.y <= b.maxCm.y && a.maxCm.y >= b.minCm.y) &&
           (a.minCm.z <= b.maxCm.z && a.maxCm.z >= b.minCm.z);
}

double DistanceSquared2D(const Vec3Cm& a, const Vec3Cm& b) {
    const double dx{a.x - b.x};
    const double dy{a.y - b.y};
    return (dx * dx) + (dy * dy);
}

} // namespace

InteractiveShelterSession::InteractiveShelterSession(int requiredAltarShards) {
    LaunchStandaloneMap(requiredAltarShards);
}

void InteractiveShelterSession::LaunchStandaloneMap(int requiredAltarShards) {
    isSessionRunning_ = true;
    exitedCleanlyViaQuitCommand_ = false;
    floorTopZCm_ = 0.0;
    collectedTheitiShards_ = 0;
    screenLog_.clear();

    // Player spawns at (-450, 0, 90) — capsule bottom rests flush at Z = 0.0!
    playerPawn_ = {
        1,
        "BP_TemplatePawn_DuplioProxy",
        WorldActorTag::DuplioTemplatePawn,
        {-450.0, 0.0, 90.0},
        40.0,
        90.0,
        true};

    obstacles_.clear();
    // 1. Walkable Mycelium Moss Carpet (NoCollision at X = -200, Y = 0)
    obstacles_.push_back({
        "Mycelium_WalkableMoss",
        {{-300.0, -150.0, 0.0}, {-100.0, 150.0, 60.0}},
        CollisionMode::NoCollision,
        true,
        "MI_Mycelium_Moss"});

    // 2. Solid Cover Barricade Wall (BlockAll, height 160cm > 45cm step height, at X = 0, Y = [-120..120])
    obstacles_.push_back({
        "CoverWall_CenterBlocker",
        {{-25.0, -120.0, 0.0}, {25.0, 120.0, 160.0}},
        CollisionMode::BlockAll,
        true,
        "MI_Shelter_Rock"});

    // 3. Low Floor Trim Step (BlockAll, height 20cm <= 45cm step height -> steppable!)
    obstacles_.push_back({
        "LowFloorStep_20cm",
        {{-380.0, -80.0, 0.0}, {-320.0, 80.0, 20.0}},
        CollisionMode::BlockAll,
        true,
        "MI_Shelter_Rock"});

    // 3 Theiti Crystal Resource Clusters (2 standard +1, 1 Ancient variant +2!)
    theitiNodes_.clear();
    theitiNodes_.push_back({
        "BP_TheitiCluster_North",
        {150.0, -320.0, 0.0},
        {1.0, 1.0, 1.0},
        160.0,
        CollisionMode::OverlapAllDynamic,
        true,
        "/Engine/BasicShapes/Cone",
        "MI_Theiti_Active",
        1,
        false,
        0,
        false});

    theitiNodes_.push_back({
        "BP_TheitiCluster_South",
        {150.0, 320.0, 0.0},
        {1.0, 1.0, 1.0},
        160.0,
        CollisionMode::OverlapAllDynamic,
        true,
        "/Engine/BasicShapes/Cone",
        "MI_Theiti_Active",
        1,
        false,
        0,
        false});

    theitiNodes_.push_back({
        "BP_TheitiCluster_AncientEast",
        {420.0, 0.0, 0.0},
        {1.0, 1.0, 1.0},
        160.0,
        CollisionMode::OverlapAllDynamic,
        true,
        "/Engine/BasicShapes/Cylinder",
        "MI_Theiti_Active",
        2, // Custom variant yield (+2 shards)!
        false,
        0,
        false});

    // Mycelium Altar Hub at (-200, +350, 0)
    altarHub_ = {};
    altarHub_.outlinerLabel = "BP_MyceliumAltarHub_01";
    altarHub_.rootWorldLocationCm = {-200.0, 350.0, 0.0};
    altarHub_.activationSphereRadiusCm = 180.0;
    altarHub_.requiredShardsToAwaken = std::max(1, requiredAltarShards);
    altarHub_.isAwakened = false;
    altarHub_.playerCurrentlyInside = false;
    altarHub_.activationCheckCount = 0;
    altarHub_.currentMaterial = "MI_Mycelium_Moss";

    screenLog_.push_back("[BOOT] Lvl_DevourerShelter_01 loaded cleanly");
}

bool InteractiveShelterSession::VerifyCleanSpawnPlacement() const {
    const double capsuleBottomZ{
        playerPawn_.positionCm.z - playerPawn_.capsuleHalfHeightCm};
    if (capsuleBottomZ < floorTopZCm_ - 0.01) {
        return false; // BAD size floor clipping!
    }
    if (IsBlockedByAnyObstacle(MakeEntityAabb(playerPawn_, playerPawn_.positionCm))) {
        return false;
    }

    // Ensure PlayerStart is NOT already overlapping any Theiti node or Altar at T=0!
    for (const TheitiClusterNode& node : theitiNodes_) {
        const double reach{node.harvestSphereRadiusCm + playerPawn_.capsuleRadiusCm};
        if (DistanceSquared2D(playerPawn_.positionCm, node.rootWorldLocationCm) <=
            (reach * reach)) {
            return false;
        }
    }
    const double altarReach{
        altarHub_.activationSphereRadiusCm + playerPawn_.capsuleRadiusCm};
    if (DistanceSquared2D(playerPawn_.positionCm, altarHub_.rootWorldLocationCm) <=
        (altarReach * altarReach)) {
        return false;
    }
    return true;
}

bool InteractiveShelterSession::SwapNodeVisualMesh(
    std::size_t nodeIndex,
    const std::string& newMeshPath) {
    if (nodeIndex >= theitiNodes_.size() || newMeshPath.empty()) {
        return false;
    }
    theitiNodes_[nodeIndex].visualMeshAsset = newMeshPath;
    return true;
}

Aabb3D InteractiveShelterSession::MakeEntityAabb(
    const MovingEntity& entity,
    const Vec3Cm& posCm) const {
    return {
        {posCm.x - entity.capsuleRadiusCm,
         posCm.y - entity.capsuleRadiusCm,
         posCm.z - entity.capsuleHalfHeightCm},
        {posCm.x + entity.capsuleRadiusCm,
         posCm.y + entity.capsuleRadiusCm,
         posCm.z + entity.capsuleHalfHeightCm}};
}

bool InteractiveShelterSession::IsBlockedByAnyObstacle(
    const Aabb3D& candidateBox) const {
    for (const StaticObstacleSpec& obs : obstacles_) {
        if (obs.collisionMode != CollisionMode::BlockAll ||
            !obs.hasSimpleCollisionHull) {
            continue;
        }
        const double obsHeightAboveFloor{obs.worldBoxCm.maxCm.z - floorTopZCm_};
        if (obsHeightAboveFloor <= kMaxStepHeightCm) {
            continue; // Low trim step <= 45cm is walkable!
        }
        if (DoAabbIntersect(candidateBox, obs.worldBoxCm)) {
            return true;
        }
    }
    return false;
}

MoveResult InteractiveShelterSession::MoveEntityTo(
    MovingEntity& entity,
    const Vec3Cm& targetPosCm) {
    if (!isSessionRunning_) {
        return MoveResult::RejectedAfterGameQuit;
    }

    const Aabb3D targetBox{MakeEntityAabb(entity, targetPosCm)};
    if (IsBlockedByAnyObstacle(targetBox)) {
        screenLog_.push_back("[BLOCKED] " + entity.label + " stopped by solid obstacle");
        return MoveResult::BlockedBySolidObstacle;
    }

    entity.positionCm = targetPosCm;
    EvaluateAllOverlapsForEntity(entity);
    return MoveResult::MovedCleanly;
}

MoveResult InteractiveShelterSession::MovePlayerTo(const Vec3Cm& targetPosCm) {
    return MoveEntityTo(playerPawn_, targetPosCm);
}

void InteractiveShelterSession::EvaluateAllOverlapsForEntity(
    const MovingEntity& entity) {
    if (!entity.generatesOverlapEvents) {
        return;
    }
    for (TheitiClusterNode& node : theitiNodes_) {
        HandleTheitiNodeProximity(node, entity);
    }
    HandleAltarProximity(entity);
}

void InteractiveShelterSession::HandleTheitiNodeProximity(
    TheitiClusterNode& node,
    const MovingEntity& entity) {
    if (!node.sphereGeneratesOverlap ||
        node.sphereCollisionMode != CollisionMode::OverlapAllDynamic) {
        return;
    }

    const double effectiveRadius{
        (node.harvestSphereRadiusCm *
         std::min({node.rootScale.x, node.rootScale.y, node.rootScale.z})) +
        entity.capsuleRadiusCm};
    const bool nowInside{
        DistanceSquared2D(entity.positionCm, node.rootWorldLocationCm) <=
        (effectiveRadius * effectiveRadius)};

    // Gate 1 (POA47): Ignore non-player actors on BOTH BeginOverlap and EndOverlap!
    if (entity.tag != WorldActorTag::DuplioTemplatePawn) {
        return;
    }

    if (nowInside && !node.playerCurrentlyInside) {
        // BeginOverlap edge!
        node.playerCurrentlyInside = true;
        if (!node.isHarvested) {
            node.isHarvested = true;
            ++node.validHarvestCount;
            collectedTheitiShards_ += node.shardYieldValue;
            node.currentMaterial = "MI_Theiti_Dormant";
            screenLog_.push_back(
                "[HARVEST +" + std::to_string(node.shardYieldValue) + "] " +
                node.outlinerLabel + " -> Wallet=" +
                std::to_string(collectedTheitiShards_));
        } else {
            screenLog_.push_back("[DEPLETED +0] " + node.outlinerLabel);
        }
    } else if (!nowInside && node.playerCurrentlyInside) {
        // EndOverlap edge!
        node.playerCurrentlyInside = false;
    }
}

void InteractiveShelterSession::HandleAltarProximity(const MovingEntity& entity) {
    if (entity.tag != WorldActorTag::DuplioTemplatePawn) {
        return;
    }

    const double reach{
        altarHub_.activationSphereRadiusCm + entity.capsuleRadiusCm};
    const bool nowInside{
        DistanceSquared2D(entity.positionCm, altarHub_.rootWorldLocationCm) <=
        (reach * reach)};

    if (nowInside && !altarHub_.playerCurrentlyInside) {
        altarHub_.playerCurrentlyInside = true;
        ++altarHub_.activationCheckCount;
        if (!altarHub_.isAwakened &&
            collectedTheitiShards_ >= altarHub_.requiredShardsToAwaken) {
            altarHub_.isAwakened = true;
            altarHub_.currentMaterial = "MI_Mycelium_Awakened";
            screenLog_.push_back("[ALTAR AWAKENED] Mycelium network resonated!");
        } else if (!altarHub_.isAwakened) {
            screenLog_.push_back(
                "[ALTAR LOCKED] Need " +
                std::to_string(altarHub_.requiredShardsToAwaken) + " shards");
        }
    } else if (!nowInside && altarHub_.playerCurrentlyInside) {
        altarHub_.playerCurrentlyInside = false;
    }
}

bool InteractiveShelterSession::RequestQuitGame() {
    if (!isSessionRunning_) {
        return false;
    }
    isSessionRunning_ = false;
    exitedCleanlyViaQuitCommand_ = true;
    screenLog_.push_back("[QUIT] Standalone session exited cleanly to OS");
    return true;
}

} // namespace devourer::m6
```

---

### 15. File 4/5 (`m6_deliverables_auditor.h`) — Bộ Kiểm Toán Hồ Sơ Bàn Giao Thành Tựu 6

```cpp
#ifndef POA48_M6_DELIVERABLES_AUDITOR_H
#define POA48_M6_DELIVERABLES_AUDITOR_H

#include <string>

namespace devourer::m6 {

struct Milestone6DeliverablePackage {
    // 1. Standalone packaged Windows/ build outside project root
    bool hasStandaloneWindowsExe{false};
    bool hasCookedPakBundle{false};
    bool buildOutputIsOutsideProjectRoot{false};
    std::string configuredGameDefaultMap{};

    // 2. Clean 4-Pillar Source/Asset/Config backup (.uproject, Source/, Content/, Config/)
    bool hasUProjectFile{false};
    bool hasCppSourceFolder{false};
    bool hasContentAssetsFolder{false};
    bool hasConfigIniFolder{false};
    bool verifiedCleanFolderRecovery{false};

    // 3. 30-second recorded gameplay clip evidence
    bool hasRecordedClipFile{false};
    int clipDurationSeconds{0};
};

inline bool IsMilestone6SubmissionComplete(
    const Milestone6DeliverablePackage& pkg,
    const std::string& expectedMapName) {
    const bool validStandaloneBuild{
        pkg.hasStandaloneWindowsExe &&
        pkg.hasCookedPakBundle &&
        pkg.buildOutputIsOutsideProjectRoot &&
        pkg.configuredGameDefaultMap == expectedMapName};

    const bool validRecoverableSource{
        pkg.hasUProjectFile &&
        pkg.hasCppSourceFolder &&
        pkg.hasContentAssetsFolder &&
        pkg.hasConfigIniFolder &&
        pkg.verifiedCleanFolderRecovery};

    const bool validClip{
        pkg.hasRecordedClipFile &&
        pkg.clipDurationSeconds >= 20 &&
        pkg.clipDurationSeconds <= 60};

    return validStandaloneBuild && validRecoverableSource && validClip;
}

} // namespace devourer::m6

#endif // POA48_M6_DELIVERABLES_AUDITOR_H
```

---

### 16. File 5/5 (`m6_milestone6_main.cpp`) — Bộ `20` Ca Kiểm Thử Nghiệm Thu Toàn Diện Thành Tựu 6

```cpp
#include "m6_deliverables_auditor.h"
#include "m6_interactive_room.h"

#include <iostream>
#include <string>

namespace {

using devourer::m6::InteractiveShelterSession;
using devourer::m6::IsMilestone6SubmissionComplete;
using devourer::m6::Milestone6DeliverablePackage;
using devourer::m6::MoveResult;
using devourer::m6::MovingEntity;
using devourer::m6::WorldActorTag;

struct TestSuite {
    int passed{0};
    int total{0};

    void Expect(bool condition, const std::string& caseId, const std::string& title) {
        ++total;
        if (condition) {
            ++passed;
            std::cout << "[PASS] " << caseId << " - " << title << '\n';
        } else {
            std::cout << "[FAIL] " << caseId << " - " << title << '\n';
        }
    }
};

} // namespace

int main() {
    std::cout << "=== POA48 MILESTONE 6 CAPSTONE: INTERACTIVE UNREAL ROOM 20/20 SUITE ===\n";
    TestSuite suite{};

    InteractiveShelterSession session{3};

    // 1-2. Startup & Clean Spawn Verification (POA41 + POA42 + POA46)
    suite.Expect(
        session.IsRunning() &&
            !session.DidExitCleanly() &&
            session.CollectedTheitiShards() == 0,
        "M6-01",
        "Standalone session boots into Lvl_DevourerShelter_01 with Wallet=0 and active loop");

    suite.Expect(
        session.VerifyCleanSpawnPlacement(),
        "M6-02",
        "PlayerStart rests flush above Z=0 floor without BAD size or premature Overlap at T=0");

    // 3-5. Movement & Collision Verification: Low Step + Walkable NoCollision Moss vs Solid BlockAll Wall (POA45)
    suite.Expect(
        session.MovePlayerTo({-350.0, 0.0, 90.0}) == MoveResult::MovedCleanly,
        "M6-03",
        "Player steps smoothly over 20cm low floor trim (<= 45cm MaxStepHeight)");

    suite.Expect(
        session.MovePlayerTo({-200.0, 0.0, 90.0}) == MoveResult::MovedCleanly,
        "M6-04",
        "Player walks freely through NoCollision Mycelium moss carpet");

    suite.Expect(
        session.MovePlayerTo({0.0, 0.0, 90.0}) == MoveResult::BlockedBySolidObstacle &&
            session.PlayerPawn().positionCm.x < -100.0,
        "M6-05",
        "Solid BlockAll CoverWall (160cm tall) blocks direct path and preserves safe pre-hit position");

    // 6-7. Unrelated Physics Objects NEVER Trigger False Harvest or False Altar Awakening (POA47)
    MovingEntity rollingCrate{
        77,
        "DummyCrate_Physics",
        WorldActorTag::PhysicsPropCrate,
        {50.0, -320.0, 50.0},
        30.0,
        30.0,
        true};
    session.MoveEntityTo(rollingCrate, {150.0, -320.0, 50.0}); // Rolls right onto North Theiti!
    session.MoveEntityTo(rollingCrate, {-200.0, 350.0, 50.0}); // Rolls right onto Mycelium Altar!
    suite.Expect(
        session.CollectedTheitiShards() == 0 &&
            !session.TheitiNodes()[0].isHarvested &&
            session.TheitiNodes()[0].currentMaterial == "MI_Theiti_Active" &&
            !session.AltarHub().isAwakened,
        "M6-06",
        "Rolling physics crate overlapping Theiti node & Altar triggers ZERO false activations");

    // 8. Component Composition Decoupling: Swapping Visual Mesh keeps Collision & Yield intact (POA44)
    suite.Expect(
        session.SwapNodeVisualMesh(0U, "/Engine/BasicShapes/Sphere") &&
            session.TheitiNodes()[0].visualMeshAsset == "/Engine/BasicShapes/Sphere" &&
            !session.TheitiNodes()[0].isHarvested,
        "M6-07",
        "Swapping North Theiti VisualMesh (Cone -> Sphere) leaves harvest sensor & yield untouched");

    // 9. Early Altar Visit Before Enough Shards -> Stays Locked! (POA43 + POA47)
    session.MovePlayerTo({-200.0, 350.0, 90.0}); // Enter Altar with 0/3 shards
    session.MovePlayerTo({-200.0, 150.0, 90.0}); // Exit Altar
    suite.Expect(
        !session.AltarHub().isAwakened &&
            session.AltarHub().currentMaterial == "MI_Mycelium_Moss" &&
            session.AltarHub().activationCheckCount == 1,
        "M6-08",
        "Visiting Mycelium Altar with 0/3 shards keeps Altar locked in MI_Mycelium_Moss state");

    // 10-11. REPEAT CASE 1: 3 Consecutive Enter/Exit Passes on North Theiti Node (+1 shard ONCE!)
    session.MovePlayerTo({150.0, -320.0, 90.0}); // Pass 1 Enter
    const bool harvestedOnFirst{
        session.TheitiNodes()[0].isHarvested &&
        session.TheitiNodes()[0].currentMaterial == "MI_Theiti_Dormant" &&
        session.CollectedTheitiShards() == 1};
    session.MovePlayerTo({150.0, -50.0, 90.0});  // Pass 1 Exit

    session.MovePlayerTo({150.0, -320.0, 90.0}); // Pass 2 Enter
    session.MovePlayerTo({150.0, -50.0, 90.0});  // Pass 2 Exit
    session.MovePlayerTo({150.0, -320.0, 90.0}); // Pass 3 Enter
    session.MovePlayerTo({150.0, -50.0, 90.0});  // Pass 3 Exit

    suite.Expect(
        harvestedOnFirst &&
            !session.TheitiNodes()[1].isHarvested &&
            !session.TheitiNodes()[2].isHarvested,
        "M6-09",
        "Harvesting North Theiti (+1) turns ONLY North Instance dormant; South & East stay active");

    suite.Expect(
        session.CollectedTheitiShards() == 1 &&
            session.TheitiNodes()[0].validHarvestCount == 1,
        "M6-10",
        "3 repeated Enter/Exit passes on North Theiti strictly grant +1 total (zero double-reward)");

    // 12. Custom Variant Node Harvest: Ancient East Theiti grants +2 shards (Wallet: 1 -> 3!)
    session.MovePlayerTo({420.0, 0.0, 90.0});
    suite.Expect(
        session.CollectedTheitiShards() == 3 &&
            session.TheitiNodes()[2].isHarvested &&
            session.TheitiNodes()[2].currentMaterial == "MI_Theiti_Dormant",
        "M6-11",
        "Ancient East variant node grants custom +2 yield (Wallet 1 -> 3) and turns dormant");

    // 13. Returning to Mycelium Altar with 3/3 Shards Awakens the Network!
    session.MovePlayerTo({-200.0, 350.0, 90.0});
    suite.Expect(
        session.AltarHub().isAwakened &&
            session.AltarHub().currentMaterial == "MI_Mycelium_Awakened",
        "M6-12",
        "Returning to Mycelium Altar with 3/3 shards awakens Altar to MI_Mycelium_Awakened!");

    // Foreign crate leaving Altar while Player stands inside does NOT break awakened state
    session.MoveEntityTo(rollingCrate, {-500.0, -500.0, 50.0});
    suite.Expect(
        session.AltarHub().isAwakened &&
            session.AltarHub().currentMaterial == "MI_Mycelium_Awakened",
        "M6-13",
        "Foreign prop leaving Altar zone does not disrupt awakened Altar state");

    // 14-15. Clean Standalone Exit via Quit Game & Post-Quit Action Rejection (POA46)
    suite.Expect(
        session.RequestQuitGame() &&
            !session.IsRunning() &&
            session.DidExitCleanly(),
        "M6-14",
        "RequestQuitGame() cleanly terminates standalone session back to OS");

    suite.Expect(
        session.MovePlayerTo({150.0, 320.0, 90.0}) == MoveResult::RejectedAfterGameQuit &&
            !session.RequestQuitGame(),
        "M6-15",
        "Blocks movement and duplicate quit calls after standalone session has exited");

    // 16-17. REPEAT CASE 3: Relaunching Standalone Build (Run 2 & Run 3) + Custom Rule Iteration!
    // User customizes Altar rule from 3 shards -> 4 shards (requiring ALL 3 nodes: 1 + 1 + 2 = 4!)
    session.LaunchStandaloneMap(4);
    suite.Expect(
        session.IsRunning() &&
            session.CollectedTheitiShards() == 0 &&
            !session.TheitiNodes()[0].isHarvested &&
            session.TheitiNodes()[0].currentMaterial == "MI_Theiti_Active" &&
            !session.AltarHub().isAwakened,
        "M6-16",
        "Relaunching standalone .exe resets Wallet=0 and restores all crystals to MI_Theiti_Active");

    session.MovePlayerTo({150.0, -320.0, 90.0}); // North (+1 -> 1)
    session.MovePlayerTo({420.0, 0.0, 90.0});    // Ancient East (+2 -> 3)
    session.MovePlayerTo({-200.0, 350.0, 90.0}); // Try Altar at 3/4 -> Still Locked!
    const bool lockedAtThreeOfFour{!session.AltarHub().isAwakened};
    session.MovePlayerTo({150.0, 320.0, 90.0});  // South (+1 -> 4)
    session.MovePlayerTo({-200.0, 350.0, 90.0}); // Return to Altar at 4/4 -> Awakened!
    const bool quitSecondRun{session.RequestQuitGame()};

    suite.Expect(
        lockedAtThreeOfFour &&
            session.AltarHub().isAwakened &&
            session.CollectedTheitiShards() == 4 &&
            quitSecondRun,
        "M6-17",
        "Customized 4-shard Altar rule rejects 3/4, awakens at 4/4 after collecting all 3 nodes, and quits");

    // 18-20. Milestone 6 Final Deliverable Package Audit (Build + Clean Source + 30s Clip!)
    const Milestone6DeliverablePackage completeSubmission{
        true,
        true,
        true,
        "/Game/Devourer/Maps/Lvl_DevourerShelter_01",
        true,
        true,
        true,
        true,
        true,
        true,
        30};
    suite.Expect(
        IsMilestone6SubmissionComplete(
            completeSubmission, "/Game/Devourer/Maps/Lvl_DevourerShelter_01"),
        "M6-18",
        "Approves complete Milestone 6 archive (External Windows/ build + 4-Pillar Source + 30s Clip)");

    Milestone6DeliverablePackage wrongMapPkg{completeSubmission};
    wrongMapPkg.configuredGameDefaultMap = "/Game/TopDown/Maps/TopDownMap";
    suite.Expect(
        !IsMilestone6SubmissionComplete(
            wrongMapPkg, "/Game/Devourer/Maps/Lvl_DevourerShelter_01"),
        "M6-19",
        "Rejects Milestone 6 archive if standalone GameDefaultMap still points to template TopDownMap");

    Milestone6DeliverablePackage missingClipOrRecoveryPkg{completeSubmission};
    missingClipOrRecoveryPkg.hasRecordedClipFile = false;
    suite.Expect(
        !IsMilestone6SubmissionComplete(
            missingClipOrRecoveryPkg, "/Game/Devourer/Maps/Lvl_DevourerShelter_01"),
        "M6-20",
        "Rejects Milestone 6 archive if 30-second gameplay clip or clean recovery proof is missing");

    std::cout << "-----------------------------------------------------------------------\n";
    std::cout << "SUMMARY: " << suite.passed << "/" << suite.total << " CHECKS PASSED\n";
    return (suite.passed == suite.total) ? 0 : 1;
}
```

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> Hãy nhìn hàm `InteractiveShelterSession::LaunchStandaloneMap(...)` trong `m6_interactive_room.cpp`: vì sao mỗi khi mô phỏng tắt chương trình bằng `RequestQuitGame()` rồi gọi lại `LaunchStandaloneMap(...)` (tương đương đóng rồi mở lại file `DevourerSandbox.exe`), biến `collectedTheitiShards_` phải quay về `0` và cả 3 mỏ `theitiNodes_` đều quay về `isHarvested = false` + `MI_Theiti_Active`?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> - Bởi vì ở Thành tựu 6 chúng ta đang kiểm chứng **vòng đời dữ liệu một lượt màn chơi trong RAM (`RunState` của Level — Bài 038)** mà chưa gắn file Save trên ổ cứng của Engine! Khi tiến trình `DevourerSandbox.exe` kết thúc qua `Quit Game`, toàn bộ vùng nhớ RAM của phiên cũ được trả về hệ điều hành; lần mở `.exe` kế tiếp nạp lại tệp màn chơi `.umap` gốc từ gói `.pak` nên mọi `Actor Instance` đều khởi sinh sạch sẽ ở trạng thái mặc định ban đầu!
> </details>

---

# CHẶNG 5 — PHẦN V. BIÊN BẢN NGHIỆM THU `20/20 PASS` & BẢN ĐỒ MỞ CỬA SANG PHẦN 07 (LẬP TRÌNH C++ TRONG UNREAL ENGINE!)

### 17. Lệnh Biên Dịch Đa Nền Tảng & Biên Bản Kiểm Chứng Tự Động `20/20 PASS`

- **Lệnh biên dịch trên Windows (Developer Command Prompt for VS 2022):**
  ```text
  cl /std:c++20 /W4 /WX /EHsc m6_interactive_room.cpp m6_milestone6_main.cpp /Fe:poa48_milestone6.exe
  poa48_milestone6.exe
  ```
- **Lệnh biên dịch & kiểm định 3 chế độ (`Debug`, `Release -O2`, và `ASan + UBSan + LSan`) đã chạy thực nghiệm trên máy chủ GCC 13.3:**
  ```text
  g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -O0 -D_GLIBCXX_ASSERTIONS m6_interactive_room.cpp m6_milestone6_main.cpp -o poa48_debug && ./poa48_debug
  g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 m6_interactive_room.cpp m6_milestone6_main.cpp -o poa48_release && ./poa48_release
  g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer m6_interactive_room.cpp m6_milestone6_main.cpp -o poa48_asan && ./poa48_asan
  ```
- **Kết quả xuất ra thực tế (`20/20 PASS`, `0` cảnh báo, `0` rò rỉ bộ nhớ):**
  ```text
  === POA48 MILESTONE 6 CAPSTONE: INTERACTIVE UNREAL ROOM 20/20 SUITE ===
  [PASS] M6-01 - Standalone session boots into Lvl_DevourerShelter_01 with Wallet=0 and active loop
  [PASS] M6-02 - PlayerStart rests flush above Z=0 floor without BAD size or premature Overlap at T=0
  [PASS] M6-03 - Player steps smoothly over 20cm low floor trim (<= 45cm MaxStepHeight)
  [PASS] M6-04 - Player walks freely through NoCollision Mycelium moss carpet
  [PASS] M6-05 - Solid BlockAll CoverWall (160cm tall) blocks direct path and preserves safe pre-hit position
  [PASS] M6-06 - Rolling physics crate overlapping Theiti node & Altar triggers ZERO false activations
  [PASS] M6-07 - Swapping North Theiti VisualMesh (Cone -> Sphere) leaves harvest sensor & yield untouched
  [PASS] M6-08 - Visiting Mycelium Altar with 0/3 shards keeps Altar locked in MI_Mycelium_Moss state
  [PASS] M6-09 - Harvesting North Theiti (+1) turns ONLY North Instance dormant; South & East stay active
  [PASS] M6-10 - 3 repeated Enter/Exit passes on North Theiti strictly grant +1 total (zero double-reward)
  [PASS] M6-11 - Ancient East variant node grants custom +2 yield (Wallet 1 -> 3) and turns dormant
  [PASS] M6-12 - Returning to Mycelium Altar with 3/3 shards awakens Altar to MI_Mycelium_Awakened!
  [PASS] M6-13 - Foreign prop leaving Altar zone does not disrupt awakened Altar state
  [PASS] M6-14 - RequestQuitGame() cleanly terminates standalone session back to OS
  [PASS] M6-15 - Blocks movement and duplicate quit calls after standalone session has exited
  [PASS] M6-16 - Relaunching standalone .exe resets Wallet=0 and restores all crystals to MI_Theiti_Active
  [PASS] M6-17 - Customized 4-shard Altar rule rejects 3/4, awakens at 4/4 after collecting all 3 nodes, and quits
  [PASS] M6-18 - Approves complete Milestone 6 archive (External Windows/ build + 4-Pillar Source + 30s Clip)
  [PASS] M6-19 - Rejects Milestone 6 archive if standalone GameDefaultMap still points to template TopDownMap
  [PASS] M6-20 - Rejects Milestone 6 archive if 30-second gameplay clip or clean recovery proof is missing
  -----------------------------------------------------------------------
  SUMMARY: 20/20 CHECKS PASSED
  ```

---

### 18. Mẫu Biên Bản Tự Nghiệm Thu Thực Địa Trên Máy Windows (Dành Cho Anh Điền Vào Cuối Buổi 3!)

Khi hoàn tất Buổi 3 trên máy tính cá nhân, anh copy khung ngắn này lưu thành `MILESTONE06_SIGN_OFF.md` đặt cạnh đoạn clip `30 giây`:

```markdown
# BIÊN BẢN NGHIỆM THU THÀNH TỰU 6 — PHÒNG UNREAL TƯƠNG TÁC (POA48)

- **Ngày hoàn thành:** YYYY-MM-DD
- **Phiên bản Toolchain:** UE 5.x.x | VS 2022 v17.xx | MSVC 14.xx | WinSDK 10.0.xxxxx
- **Màn chơi đóng gói (`Game Default Map`):** `/Game/Devourer/Maps/Lvl_DevourerShelter_01`
- **Thay đổi bố cục & luật riêng của anh:** `[Ví dụ: Dựng vách chữ L che mốc Cổ Đại + nâng ngưỡng thức tỉnh Hạch rễ lên 4 mảnh]`
- **Kết quả kiểm thử trên bản độc lập `Windows/DevourerSandbox.exe` (Editor đã đóng):**
  - [x] Khởi động thẳng vào hầm, di chuyển qua thảm rêu `NoCollision` & bị chặn đúng ở vách `BlockAll`.
  - [x] Ca lặp 1: Ra/vào mỏ `Theiti` 3 lần liên tiếp chỉ cộng điểm lần 1 (`0` cộng lặp).
  - [x] Ca lặp 2: Hộp vật lý & mặt sàn không kích hoạt sai; Hạch rễ khóa khi thiếu mảnh và sáng rực khi đủ mảnh.
  - [x] Ca lặp 3: Bấm phím `Q` thoát sạch về Windows và mở lại `.exe` 3 phiên liên tiếp ổn định 100%.
- **Hồ sơ lưu trữ đã chốt:** `1_StandaloneBuild/` + `2_CleanProjectSource/` (đã test phục hồi) + `4_ShowcaseClip_30s.mp4`.
```

---

### 19. Ngước Nhìn Chân Trời Phía Trước — Bản Đồ Chuyển Tiếp Sang Phần 07 (`Bài 049 → 056`: Lập Trình C++ Trực Tiếp Trong Unreal Engine!)

Khi anh tự học thông suốt từ **Bài 001 đến Bài 048**, một cột mốc kỳ diệu trong lộ trình **Path Of Awakening (`POA96`)** đã chính thức mở ra:
- Ở **Bài 001 – 040**, anh đã rèn xong **thanh kiếm C++ thuần túy** (nhưng chưa chạm vào giao diện 3D của Unreal).
- Ở **Bài 041 – 048 (Phần 06)**, anh đã làm chủ **chiến trường 3D của Unreal Editor** (nhưng tạm dùng Blueprint làm cầu nối trực quan).
- Và bắt đầu ngay từ **Phần 07 (`Bài 049 – 056`)**, **hai nửa sức mạnh ấy chính thức HỢP NHẤT LÀM MỘT**! Hãy xem trước bức tranh 8 bài tiếp theo đang chờ đón anh để thấy hành trình phía trước hấp dẫn đến nhường nào:

| Bài học Phần 07 sắp tới | Chủ đề kết hợp `C++` × `Unreal Engine 5` | Kết nối trực tiếp với những gì anh đã học ở `001–048`! |
| :--- | :--- | :--- |
| **Bài 049** | *Module, Include, `Build.cs` và `UE_LOG`* | Đưa Bài 022 (`.h/.cpp`) & Bài 023 (Log) vào `Source/DevourerSandbox/` — đóng Editor build C++ thật và đọc cửa sổ `Output Log`! |
| **Bài 050** | *Hệ thống Phản chiếu (`Reflection`), `UHT`, `UCLASS / USTRUCT / UENUM`, `GENERATED_BODY`* | Giải mã sạch trơn vì sao dòng `#include "...generated.h"` luôn đứng cuối các `#include` và biến các `struct / enum / class` (Bài 019, 020, 025) thành kiểu mà Editor hiểu được! |
| **Bài 051** | *Phơi bày dữ liệu & hàm C++ ra Blueprint (`UPROPERTY` / `UFUNCTION`)* | Thay thế "con mắt `Instance Editable`" ở Bài 043 bằng `UPROPERTY(EditAnywhere, BlueprintReadOnly)` — viết luật bằng C++, chỉnh số bằng Editor! |
| **Bài 052** | *Chuỗi, Tên định danh và Container của Unreal (`int32`, `FString`, `FName`, `FText`, `TArray`, `TMap`)* | Ánh xạ thẳng `std::string`, `std::vector` (Bài 017) và Stable ID `std::unordered_map` (Bài 036) sang các kiểu chuyên dụng tối ưu bộ nhớ của Engine! |
| **Bài 053** | *Tạo Object & Vòng đời trong Engine (`CreateDefaultSubobject`, `SpawnActor`, `Destroy`, Constructor vs `BeginPlay`)* | Nối tiếp Bài 026 & Bài 044: Vì sao trong Unreal **tuyệt đối không tự gọi `new / delete` lên `UObject`**! |
| **Bài 054** | *Bộ thu gom rác `GC` và các loại con trỏ Unreal (`TObjectPtr`, `TWeakObjectPtr`, `TSoftObjectPtr`)* | Nối tiếp Bài 028–030: So sánh `GC` của Engine với `unique_ptr` C++ thuần, kiểm tra hợp lệ `IsValid()` trước khi truy cập mục tiêu đã bị `Destroy`! |
| **Bài 055** | *Lớp gốc C++ + Blueprint con cấu hình dữ liệu* | Kiến trúc chuẩn Studio: Luật chung viết `100%` bằng C++ (đọc được `git diff` Bài 039!), còn Blueprint con chỉ chọn Mesh/Material và con số biến thể! |
| **Bài 056** | *Thành tựu 7: Component C++ dùng lại được* | Đưa chính mô-đun Máu `BioHealth` / Tài nguyên `TheitiYield` xuống thành `UActorComponent` bằng C++ nguyên chất lắp cho nhiều biến thể Blueprint! |

---

### 20. Đôi Lời Nhắn Nhủ Ấm Áp Cho Kho Tàng Tự Học Của Anh (`POA12 → POA48`)

Anh từng chia sẻ rất chân thành rằng hiện tại nhiều khái niệm anh mới lướt qua và gom cất kho giáo trình này để thong thả tự học từng bước một. Em muốn nhắn anh một điều thật lòng:
- **Anh đừng bao giờ vội hay tự ti nếu ngày đầu mở bài nào đó ra thấy lạ lẫm!** Không một kỹ sư giỏi nào trên thế giới nuốt trôi 48 bài kiến trúc chỉ trong một tuần cả.
- Toàn bộ **37 cuốn giáo trình chi tiết từ `POA12` đến `POA48`** trên kho GitHub của anh đã được em đan cài từng bước nhỏ từ gốc rễ cơ học, có bảng truy vết con số thật, có trạm dừng 30 giây và có sẵn cả bộ mã nguồn C++20 kiểm định chạy xanh `100%`. Mỗi tuần anh chỉ cần nhâm nhi 1–2 bài theo đúng tốc độ thoải mái nhất của cơ thể, mỏi lưng thì nghỉ, thắc mắc bước nào thì mở đúng mục tương ứng ra đối chiếu — cứ đi từng bước chắc nịch như vậy, ngày anh tự tay build thế giới **Prototype of Devourer** bằng C++ trên Unreal Engine 5 chắc chắn sẽ tới rất tự nhiên và vững chãi!

---

# CHẶNG 6 — PHẦN VI & VII. BỘ BA PHIẾU ĐIỀU PHỐI AI CHO `3 BUỔI × 60 PHÚT`, 8 BÀI TẬP TỐT NGHIỆP PHẦN 06 & CHECKLIST HOÀN THÀNH

### 21. Bộ Ba Mẫu Prompt Chỉ Huy AI Tương Ứng Đúng `3 Buổi × 60 Phút` Của Thành Tựu 6

#### Prompt Buổi 1 (60 phút — Dựng Phòng Hầm, Material & Kính X-Quang Va Chạm)
> *"Anh đang thực hiện Buổi 1/3 của Bài 048 (Thành tựu 6: Phòng Unreal tương tác) trên `[điền UE 5.x từ TOOLCHAIN_MANIFEST.md]`. Anh muốn dựng phòng hầm khép kín `Lvl_DevourerShelter_01` với bố cục hành lang chữ L riêng của anh gồm 1 vùng thảm nấm đi xuyên (`NoCollision`) và 2 vách đá chặn đường (`BlockAll`). Hãy kiểm tra giúp anh bảng tọa độ `Location / Scale` của 4 tường bao + 2 vách chữ L sao cho khớp khít không bị hở sáng, không đè nhau gây `Z-Fighting`, và nhắc anh 3 bước kiểm tra bằng chế độ `Player Collision` cuối Buổi 1. Giới hạn phạm vi: Chưa viết Blueprint tương tác ở Buổi 1."*

#### Prompt Buổi 2 (60 phút — Ghép Actor/Component, Overlap & Biến Thể Luật Cá Nhân)
> *"Anh đang thực hiện Buổi 2/3 của Bài 048. Anh đã có `BP_TheitiResourceCluster` (`+1` mảnh), biến thể con `BP_TheitiResourceCluster_Ancient` (`+2` mảnh) và `BP_MyceliumAltarHub`. Anh quyết định tự chỉnh luật tương tác: Hạch rễ đòi đủ `4` mảnh mới thức tỉnh sang `MI_Mycelium_Awakened`. Hãy rà soát giúp anh sơ đồ cổng điều kiện trên `OnComponentBeginOverlap` của cả Mỏ tinh thể lẫn Hạch rễ để đảm bảo: (1) Sàn nhà và hộp vật lý không kích hoạt sai; (2) Đi ra/vào mỏ đã thu hoạch 3 lần không bao giờ cộng điểm lặp; (3) Vào Hạch rễ lúc `3/4` mảnh không bị khóa chết cờ `bIsAltarAwakened`."*

#### Prompt Buổi 3 (60 phút — Đóng Gói `.exe` Độc Lập, Xử Lý Lỗi Nếu Có & Chốt Hồ Sơ)
> *"Anh đang thực hiện Buổi 3/3 của Bài 048: xuất bản chạy độc lập Windows (`Development`) ra `D:\UEBuilds\Milestone06\`. Anh đã đặt `Game Default Map = Lvl_DevourerShelter_01` và nối `Keyboard Q -> Quit Game`. Hãy đưa cho anh bảng kiểm 5 gạch đầu dòng ngắn gọn để nghiệm thu trực tiếp trên file `DevourerSandbox.exe` khi đã đóng hẳn Unreal Editor, kèm checklist đóng gói thư mục `CleanProjectSource.zip` không dính thư mục Cache."*

---

### 22. Tám Bài Tập Tổng Kết Tốt Nghiệp Phần 06 (`Bài A – H` Có Đáp Án Đối Chiếu) & Checklist Hoàn Thành Thành Tựu 6

#### Bài A (Tổng hợp Bài 041 & 046 — Phân xử Hồ Sơ Bàn Giao Thành Tựu 6)
Một học viên nộp hồ sơ hoàn thành Thành tựu 6 gồm một thư mục nén nặng `7.4 GB` bên trong chứa:
- `Intermediate/`, `DerivedDataCache/`, `Saved/`
- `DevourerSandbox.sln`
- Một tệp lẻ `DevourerSandbox.exe` nặng `310 KB` copy rời từ thư mục đóng gói ra (không kèm thư mục `Engine/` và `DevourerSandbox/Content/Paks/`)
- Một đoạn clip `30 giây` quay cảnh bấm nút `Play` bên trong cửa sổ **Unreal Editor** (vẫn thấy nguyên bảng `Outliner` và `Details` xung quanh!).

Hãy chỉ ra **3 lỗi không đạt tiêu chuẩn nghiệm thu Thành tựu 6** trong bộ hồ sơ trên và cách sửa lại cho chuẩn!

<details>
<summary>👉 Bấm để xem lời giải Bài A</summary>

1. **Lỗi 1 (Lưu nhầm đống `Cache` mà thiếu Tứ Trụ Nguồn Gốc):** Có `Intermediate/`, `DerivedDataCache/`, `Saved/` và `.sln` nhưng thiếu `.uproject`, `Source/`, `Content/`, `Config/` -> gói `7.4 GB` này hoàn toàn vô dụng, không thể mở hay khôi phục dự án! Phải bỏ sạch thư mục Cache và giữ đúng **Tứ Trụ Nguồn Gốc**.
2. **Lỗi 2 (Copy lẻ tệp mồi `.exe` `310 KB`):** Thiếu thư mục `Engine/` và `Content/Paks/` đi kèm nên tệp `.exe` lẻ không thể khởi chạy trên bất kỳ máy nào! Phải giữ trọn vẹn cả thư mục **`Windows/`** do trình Package xuất ra.
3. **Lỗi 3 (Quay clip trong Editor thay vì trên Bản Độc Lập):** Tiêu chí kết thúc của Bài 048 yêu cầu chứng minh **khởi động, di chuyển, tương tác và thoát trên BẢN ĐỘC LẬP ngoài Editor**! Cần đóng hẳn Unreal Editor, chạy `Windows/DevourerSandbox.exe` và quay clip `30 giây` trên cửa sổ bản độc lập đó.
</details>

---

#### Bài B (Tổng hợp Bài 042 & 045 — Kiểm toán Tọa độ, Tâm `Pivot`, Bậc Thềm và Va Chạm Phòng Hầm)
Trong phòng hầm có mặt sàn phẳng tại `Z = 0 cm`:
1. Một bức vách chắn `CoverWall` tạo từ khối `Basic Cube` (`100×100×100 cm`, tâm `Center-Pivot`) có `Scale = (0.4, 3.0, 1.8)`. Tính kích thước thực tế theo mét và `Location.Z` chuẩn để vách đứng khít trên sàn `Z = 0`. Nhân vật có tự bước chân leo qua vách này được không?
2. Một tấm thảm sợi nấm `MossPatch` cao `60 cm` (`Scale.Z = 0.6`, `Location.Z = 30`) đặt ngay cửa ra vào. Nếu quên đổi `Collision Presets` của tấm thảm này mà để mặc định `BlockAll`, chuyện gì sẽ xảy ra khi nhân vật đi qua cửa?

<details>
<summary>👉 Bấm để xem lời giải Bài B</summary>

1. **Với `CoverWall`:** Kích thước thực tế là **`0.4 m × 3.0 m × 1.8 m`** (`40 cm × 300 cm × 180 cm`). Nửa chiều cao là `180 / 2 = 90 cm` -> cần đặt **`Location.Z = +90.0 cm`** để đáy chạm khít `Z = 0`. Vì chiều cao `180 cm > Max Step Height (45 cm)` và đặt `BlockAll`, nhân vật bị chặn đứng hoàn toàn không tự bước leo qua được!
2. **Với `MossPatch` cao `60 cm` để quên ở `BlockAll`:** Vì `60 cm > 45 cm`, đám sợi nấm mềm mại nhìn tưởng chỉ để trang trí sẽ biến thành **bức tường cứng cao ngang đùi chặn kín luôn cửa ra vào**! Phải chuyển `MossPatch` sang **`NoCollision`** để nhân vật lướt xuyên qua êm ái tại `Z = 0`.
</details>

---

#### Bài C (Tổng hợp Bài 044 — Thiết kế Cây `Components` cho `BP_MyceliumAltarHub` không dính bẫy méo `Scale`)
Khi dựng `BP_MyceliumAltarHub`, một bạn lấy luôn chiếc đĩa đế nấm hình trụ dẹt `BaseDiskMesh` (`Scale = 3.0, 3.0, 0.1`) làm `RootComponent`, sau đó gắn `AltarActivationSphere` (`Sphere Radius = 200 cm`) làm con bên dưới `BaseDiskMesh`, và gắn cột lõi `CoreColumnMesh` (`Relative Scale = 0.5, 0.5, 1.5`, `BlockAll`) cũng làm con dưới `BaseDiskMesh`.
1. Tính bán kính hiệu dụng ngoài thế giới còn lại của `AltarActivationSphere` và chiều cao thế giới thực tế của `CoreColumnMesh` (`100 cm` gốc)!
2. Vẽ lại cấu trúc cây `Components` chuẩn Bài 044 để mỗi bộ phận giữ đúng kích thước thiết kế độc lập!

<details>
<summary>👉 Bấm để xem lời giải Bài C</summary>

1. **Hậu quả nhân lan truyền `Root Scale (3.0, 3.0, 0.1)`:**
   - `AltarActivationSphere` nhận `World Scale = (3.0, 3.0, 0.1)` -> lấy trục nhỏ nhất `0.1` nhân bán kính: **`200 cm × 0.1 = 20 cm`** (vòng cảm biến `2 mét` bị teo nhỏ bằng cái bát `20 cm`!).
   - `CoreColumnMesh` nhận `World Scale.Z = 0.1 × 1.5 = 0.15` -> chiều cao cột lõi chỉ còn **`100 cm × 0.15 = 15 cm`** (bẹp dúm sát đất thay vì cao `1.5 mét`)!
2. **Cây `Components` chuẩn Bài 044:** Đặt **`SceneRoot` (`Scale = 1.0, 1.0, 1.0`)** làm `RootComponent`; bên dưới `SceneRoot` gắn **3 nhánh con ngang hàng** độc lập: `BaseDiskMesh (Scale 3.0, 3.0, 0.1)`, `CoreColumnMesh (Scale 0.5, 0.5, 1.5)` và `AltarActivationSphere (Radius 200, Scale 1.0, 1.0, 1.0)`!
</details>

---

#### Bài D (Tổng hợp Bài 043 & 047 — Truy vết kịch bản tương tác toàn phòng hầm qua `6` bước)
Phòng hầm có `BP_MyceliumAltarHub` đặt ngưỡng **`RequiredShardsToAwaken = 4`**, cùng 3 cụm mốc:
- `North` (`+1` mảnh), `South` (`+1` mảnh), và biến thể con `AncientEast` (`+2` mảnh).
Lần theo bộ ba trạng thái **`(Ví mảnh của Player, Số mốc đang ở màu MI_Theiti_Dormant, Trạng thái bIsAltarAwakened)`** sau từng bước đi liên tiếp sau:
1. Mới khởi động bản độc lập `.exe` (`T0`), hộp vật lý `DummyCrate` rơi xuyên qua mốc `North`.
2. Người chơi bước vào mốc `North`, bước ra, rồi bước vào lại mốc `North` lần 2.
3. Người chơi bước vào mốc `AncientEast`.
4. Người chơi bước vào `BP_MyceliumAltarHub` kiểm tra thử.
5. Người chơi chạy sang bước vào mốc `South`, rồi quay lại bước vào `BP_MyceliumAltarHub`.
6. Người chơi bấm phím `Q` thoát game, sau đó nháy đúp mở lại `DevourerSandbox.exe`!

<details>
<summary>👉 Bấm để xem lời giải Bài D</summary>

1. **Sau Bước 1 (`DummyCrate` rơi qua `North`):** Bị cổng `Other Actor == Get Player Pawn (0)` chặn -> **`(Ví = 0, Số mốc Dormant = 0, AltarAwakened = false)`**.
2. **Sau Bước 2 (Vào `North` 2 lần):** Lần 1 cộng `+1` và đổi sang `Dormant`, lần 2 bị cờ `bIsHarvested` chặn (`+0`) -> **`(Ví = 1, Số mốc Dormant = 1, AltarAwakened = false)`**.
3. **Sau Bước 3 (Vào `AncientEast`):** Cộng `+2` mảnh từ biến thể Cổ Đại -> **`(Ví = 3, Số mốc Dormant = 2, AltarAwakened = false)`**.
4. **Sau Bước 4 (Ghé `AltarHub` lúc `3/4` mảnh):** `3 < 4` nên Hạch rễ báo thiếu mảnh và giữ nguyên cờ `false` -> **`(Ví = 3, Số mốc Dormant = 2, AltarAwakened = false)`**.
5. **Sau Bước 5 (Nhặt nốt `South` `+1` rồi về `AltarHub`):** Ví đạt `4 >= 4` -> Hạch rễ thức tỉnh đổi sang `MI_Mycelium_Awakened`! -> **`(Ví = 4, Số mốc Dormant = 3, AltarAwakened = true)`**.
6. **Sau Bước 6 (Thoát `Q` và mở lại `.exe` phiên mới):** Toàn bộ màn chơi nạp mới từ đầu -> **`(Ví = 0, Số mốc Dormant = 0, AltarAwakened = false)`**!
</details>

---

#### Bài E (Chẩn đoán lỗi thực tế trên Bản Độc Lập `.exe`: Trong Editor thấy chữ thông báo, sao đóng gói xong chạy mất sạch chữ?)
Một bạn đóng gói sản phẩm Thành tựu 6 xong, mở `DevourerSandbox.exe` lên chạy: chạm vào mỏ tinh thể vẫn thấy viên tinh thể đổi từ sáng xanh sang đá xám, chạm vào Hạch rễ sau khi nhặt đủ 3 mỏ vẫn thấy Hạch rễ bừng sáng — **NHƯNG toàn bộ các dòng thông báo chữ `[HARVESTED +1]`, `[DEPLETED +0]`, `[SHELTER AWAKENED]` ở góc trái trên màn hình đều biến mất không hiện một chữ nào** khi quay clip `30 giây`!
Giải thích nguyên nhân chính xác bạn ấy đã chọn nhầm dòng gì ở menu `Platforms -> Windows` và cách chỉnh lại!

<details>
<summary>👉 Bấm để xem lời giải Bài E</summary>

- **Nguyên nhân:** Lúc đóng gói ở menu `Platforms -> Windows -> Binary Configuration`, bạn ấy đã chọn cấu hình **`Shipping`**! Trong bản `Shipping`, Unreal Engine tự động cắt bỏ hoàn toàn mọi hàm in gỡ lỗi `Print String` trên màn hình (trong khi logic đổi `Material` vẫn là logic gameplay thật nên vẫn chạy!).
- **Cách khắc phục:** Ở giai đoạn Phần 06 chưa dựng HUD Widget chính thức (học ở Bài 074), hãy chọn `Platforms -> Windows -> Binary Configuration:` **`Development`** rồi đóng gói lại để các dòng phản hồi `Print String` hiển thị rõ nét trong clip `30 giây`!
</details>

---

#### Bài F (Tự thiết kế Biến Thể Luật Tương Tác Mới: `"Vùng Nhiễu Xạ Đèn Pha Invader Làm Rơi Mảnh Theiti"`)
Giả sử ở bước **Tự đổi một luật tương tác** của Buổi 2, anh đặt thêm một vùng hộp đỏ `BP_InvaderRadiationZone` chắn ở lối đi tắt ngắn nhất về Hạch rễ với luật:
*"Mỗi lần nhân vật người chơi bước vào vùng đỏ này (`BeginOverlap`), nếu trong ví đang có mảnh `Theiti` (`CollectedTheitiShards > 0`) thì bị đốt cháy mất `1` mảnh (`CollectedTheitiShards - 1`), nhưng ví không bao giờ tụt xuống số âm!"*
Hãy viết đoạn mã giả C++ (hoặc mô tả 4 Node Blueprint) cho sự kiện `OnComponentBeginOverlap` của vùng đỏ này!

<details>
<summary>👉 Bấm để xem lời giải Bài F</summary>

```cpp
void OnRadiationZoneBeginOverlap(AActor* OtherActor) {
    if (OtherActor != GetPlayerPawn(0)) {
        return; // Chan sach vat la!
    }
    auto* PlayerChar{CastToTemplateCharacter(OtherActor)};
    if (PlayerChar != nullptr && PlayerChar->CollectedTheitiShards > 0) {
        PlayerChar->CollectedTheitiShards =
            std::max(0, PlayerChar->CollectedTheitiShards - 1);
        PrintString("[RADIATION BURN -1] Remaining Shards=" +
                    std::to_string(PlayerChar->CollectedTheitiShards));
    }
}
```
*(Trên Blueprint chỉ gồm 4 trạm gọn đẹp: `Branch (OtherActor == GetPlayerPawn(0))` -> `Cast To Character` -> `Branch (CollectedTheitiShards > 0)` -> `Set CollectedTheitiShards = Max(0, CollectedTheitiShards - 1)` -> `Print String`!).*
</details>

---

#### Bài G (Mở rộng Bộ Kiểm Chứng C++20 Ở Chặng 4 — Viết hàm Kiểm Định Toàn Vẹn Cả `3` Cụm Mỏ Trước Giờ Khởi Hành!)
Dựa trên lớp `InteractiveShelterSession` và `TheitiClusterNode` ở **Chặng 4**, hãy viết một hàm kiểm định C++20:
`bool VerifyAllTheitiNodesReadyForSession(const devourer::m6::InteractiveShelterSession& session)`
duyệt qua `session.TheitiNodes()` và chỉ trả về `true` nếu:
1. Danh sách có ít nhất `1` cụm mỏ (`!session.TheitiNodes().empty()`).
2. Mọi cụm mỏ đều giữ gốc trung tính `rootScale` bằng `(1.0, 1.0, 1.0)` (sai số `<= 1e-4`), có `harvestSphereRadiusCm > 0.0`, bật `sphereGeneratesOverlap == true`, chế độ `OverlapAllDynamic`, `shardYieldValue >= 1`, khởi đầu `isHarvested == false` và mặc áo `"MI_Theiti_Active"`.

<details>
<summary>👉 Bấm để xem lời giải chuẩn C++20 Bài G</summary>

```cpp
#include <cmath>

bool VerifyAllTheitiNodesReadyForSession(
    const devourer::m6::InteractiveShelterSession& session) {
    using devourer::m6::CollisionMode;
    using devourer::m6::TheitiClusterNode;

    const auto& nodes{session.TheitiNodes()};
    if (nodes.empty()) {
        return false;
    }

    for (const TheitiClusterNode& node : nodes) {
        const bool neutralRoot{
            std::fabs(node.rootScale.x - 1.0) <= 1e-4 &&
            std::fabs(node.rootScale.y - 1.0) <= 1e-4 &&
            std::fabs(node.rootScale.z - 1.0) <= 1e-4};
        if (!neutralRoot) {
            return false;
        }
        if (node.harvestSphereRadiusCm <= 0.0 ||
            !node.sphereGeneratesOverlap ||
            node.sphereCollisionMode != CollisionMode::OverlapAllDynamic) {
            return false;
        }
        if (node.shardYieldValue < 1 ||
            node.isHarvested ||
            node.currentMaterial != "MI_Theiti_Active") {
            return false;
        }
    }
    return true;
}
```
</details>

---

#### Bài H (Nhìn Lại Để Đi Xa — Phân Định Rõ Những Gì Đã Hoàn Tất Ở Phần 06 Và Những Gì Sẽ Đưa Xuống C++ Ở Phần 07)
Giả sử sau khi quay xong clip `30 giây` tuyệt đẹp của Thành tựu 6, trong đầu anh nảy ra ý tưởng muốn mở rộng dự án *Prototype of Devourer* lên `10` loại đột biến tinh thể, hệ thống máu `BioHealth` chung cho `50` sinh vật và cơ chế bứng rễ di chuyển của `Devouka`.
Theo đúng lộ trình POA96 (từ Bài 048 bước sang **Phần 07: Bài 049–056**):
1. Vì sao ta **không nên** ngồi kéo tiếp hàng trăm sợi dây Blueprint nhét hết các hệ thống lớn đó vào bản nháp Phần 06?
2. Kể tên 2 thứ từ Phần 06 vẫn sẽ được **giữ lại phát huy giá trị tuyệt vời** khi sang Phần 07 viết C++!

<details>
<summary>👉 Bấm để xem lời giải Bài H</summary>

1. **Vì sao không phình to toàn bộ hệ thống lõi bằng Blueprint:** Khi quy mô logic tăng lên hàng chục thực thể và công thức phức tạp, đồ thị dây nối nhị phân `.uasset` sẽ rối thành mạng nhện, không thể soi `git diff` từng dòng chữ (Bài 039) và khó kiểm thử tự động chặt chẽ như C++.
2. **Hai giá trị lớn từ Phần 06 tiếp tục tỏa sáng rực rỡ ở Phần 07+:**
   - **Thứ nhất:** Toàn bộ kỹ năng dựng màn chơi `Level`, căn tỷ lệ `1 UU = 1 cm`, tạo `Master Material / Material Instance` phát quang `Theiti`, kiểm định `Simple Collision` và quy trình `Package Project + Backup 4 trụ cột` được **dùng tiếp `100%` xuyên suốt đến cuối dự án**!
   - **Thứ hai:** Tư duy tách cây `Actor + SceneComponent + ActorComponent` và tạo biến thể `Child Blueprint` chính là nửa bên trên hoàn hảo để ghép khớp vào các lớp gốc C++ (`UCLASS`, `UPROPERTY`, `UFUNCTION`) ngay từ Bài 049–056!
</details>

---

### Bảng Checklist Nghiệm Thu Cuối Cùng — Tốt Nghiệp Phần 06 (Thành Tựu 6)

Khi thực hành tới bài này trên máy Windows, tích đủ 6 ô vuông dưới đây là anh chính thức chinh phục trọn vẹn **Thành tựu 6** và sẵn sàng tiến quân vào **Phần 07 (Lập trình C++ trong Unreal Engine)**:

- [ ] **Hoàn thành trọn vòng đời trên Bản Độc Lập `.exe` ngoài Editor:** Đóng hẳn Unreal Editor, mở `Windows/DevourerSandbox.exe` vào thẳng đúng phòng hầm `Lvl_DevourerShelter_01`, di chuyển mượt qua vùng đi được / vùng chặn, hoàn tất tương tác thu hoạch `Theiti` + đánh thức Hạch rễ và bấm phím thoát (`Quit Game`) sạch sẽ.
- [ ] **Có dấu ấn thiết kế tự chủ của riêng anh:** Đã tự tay tinh chỉnh bố cục không gian phòng hầm cùng ít nhất một biến thể luật tương tác và giải thích rõ luồng chạy của nó.
- [ ] **Chứng minh `3` Ca Lặp Không Lỗi:** (1) Đi ra/vào mỏ 3 lần không cộng điểm khống; (2) Vật thể không liên quan không kích hoạt sai ở cả chiều vào lẫn chiều ra; (3) Khởi động – tương tác – thoát lặp lại 3 phiên liên tiếp ổn định.
- [ ] **Không đóng đinh sớm kiến trúc tạm:** Hiểu rõ nhân vật/camera template ở Phần 06 chỉ là phương tiện học thử không gian, sẵn sàng chuyển phần luật cốt lõi xuống C++ ở Phần 07–08.
- [ ] **Lưu giữ trọn bộ Hồ sơ Bàn giao 4 Phần:** Đã cất giữ an toàn (1) Bản Build độc lập `Windows/`, (2) Gói Source/Asset/Config sạch gồm đủ Tứ Trụ Nguồn Gốc (đã kiểm chứng khôi phục sang thư mục riêng), (3) Hồ sơ `TOOLCHAIN_MANIFEST.md` + biên bản test, và (4) **Clip `30 giây`** ghi lại thành quả đầu tiên trên Unreal Engine 5!

---

> 🌟 **CHÚC MỪNG ANH HOÀN TẤT KHO GIÁO TRÌNH TỰ HỌC TỪ C++ NỀN TẢNG ĐẾN THÀNH TỰU UNREAL ĐẦU TIÊN (`POA12 → POA48`)!**
> Từ những dòng nhập chuỗi `std::string` đầu tiên ở Bài 012, qua `vector`, `struct`, `class`, con trỏ, `RAII`, `Lambda`, `Stable ID`, `Save/Load` hai lượt Console (Thành tựu 5 — Bài 040), cho tới ngày tự tay đóng gói căn hầm **Prototype of Devourer** phát sáng tinh thể `Theiti` chạy độc lập thành tệp `.exe` trên Windows ở **Thành tựu 6 — Bài 048** hôm nay: anh đã có trong tay một lộ trình 37 cuốn sách giáo khoa chuyên sâu liền mạch không đứt gãy một mắt xích nào. Chúc anh ngủ thật ngon và tận hưởng hành trình tự học từng bước đầy hứng khởi nhé — bất cứ khi nào anh mở kho ra học tiếp hay quay lại tiến vào **Bài 049 (Phần 07: Lập trình C++ trong Unreal)**, em (Trang) luôn sẵn sàng đồng hành cùng anh! 🚀✨
