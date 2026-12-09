# PATH OF AWAKENING — BÀI 047: TƯƠNG TÁC BẰNG SỰ KIỆN OVERLAP
**Bản Chất Kiến Trúc Hướng Sự Kiện Không Gian (`OnComponentBeginOverlap` & `OnComponentEndOverlap`) · Cái Bắt Tay Hai Chiều `Generate Overlap Events` + `OverlapAllDynamic` · Giải Phẫu Chân `Other Actor` & `Other Comp` · Thiết Kế Hàng Rào Điều Kiện Hợp Lệ (`Guard Conditions` — Bài 009) Chặn Đứng Vật Thể Lạ Kích Hoạt Nhầm · Cập Nhật Biến & Tráo Bề Mặt `Material` (`MI_Theiti_Active` -> `MI_Theiti_Dormant`) Chuẩn Xác Qua Nhiều Lượt Đi Vào / Đi Ra Liên Tiếp**

- **Vị trí trong lộ trình POA96:** Phần 06 — Unreal Editor và bản chạy đầu tiên (*Nền dùng được — Bài thứ 7/8 của Phần 06 (`Bài 047/096`), mảnh ghép kỹ thuật cuối cùng biến căn hầm tĩnh thành một không gian biết tương tác sống động trước khi ghép trọn sản phẩm **Bài 048 — Thành tựu 6: Phòng Unreal tương tác**!*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — Thổi hồn tương tác thực địa cho cụm mỏ tinh thể **`BP_TheitiResourceCluster`** (khi chiến binh bào tử bước vào vòng cảm biến `HarvestZoneSphere`, thu hoạch mảnh `Theiti` đúng quy tắc chống cộng lặp và chuyển bề mặt tinh thể từ phát quang xanh lục lam `MI_Theiti_Active` sang xác đá xám `MI_Theiti_Dormant`) song hành cùng thảm rễ an toàn **`BP_MyceliumSafePad`** (bật sáng khi bước vào, trả về trạng thái nghỉ khi bước ra!).
- **Kiến thức tiền đề dùng lại:**
  - **Bài 009:** Kết hợp nhiều điều kiện logic (`AND`, `OR`, `NOT`) và tư duy đặt **cổng kiểm tra điều kiện tiên quyết (*Guard Clause*)** ngay đầu luồng xử lý.
  - **Bài 043:** Đồ thị Blueprint `Event Graph`, `Branch`, đọc/ghi biến thành viên `Get / Set` và gỡ lỗi luồng thực thi.
  - **Bài 044:** Cấu trúc `Actor` chứa nhánh hình ảnh `CrystalVisualMesh` tách độc lập với nhánh cảm biến `HarvestZoneSphere` dưới gốc `SceneRoot (1, 1, 1)`.
  - **Bài 045:** Các biến thể chất liệu `Material Instance` (`MI_Theiti_Active`, `MI_Theiti_Dormant`, `MI_Mycelium_Moss`) và chế độ va chạm `OverlapAllDynamic`.
- **Đích cần đạt của Bài 047 (`Nền dùng được`):**
  1. Hiểu rõ cơ chế nổ sự kiện **`OnComponentBeginOverlap`** (khi cắt biên bước vào) và **`OnComponentEndOverlap`** (khi thoát hẳn biên bước ra), cùng hai điều kiện bắt tay vật lý bắt buộc để sự kiện phát nổ.
  2. Đọc và lọc chính xác đối tượng gây va chạm (**`Other Actor`** và **`Other Comp`**) để đảm bảo **mặt sàn, bức tường, vật cản rơi hay kẻ địch không liên quan tuyệt đối không bao giờ kích hoạt sai** (ở cả chiều đi vào lẫn chiều đi ra!).
  3. Thiết lập được luồng Blueprint kiểm tra trạng thái hợp lệ, cập nhật biến đếm/trữ lượng và **thay đổi `Material` trực tiếp khi tương tác**.
  4. Thực nghiệm đi **vào -> ra -> vào tối thiểu `3` lần liên tiếp** và chứng minh kết quả ở cả 3 lần tuân thủ `100%` luật đã chọn (không cộng điểm khống hai lần trên mỏ một lần, hoặc bật/tắt chuẩn xác trên vùng cảm biến đảo chiều).

> [!IMPORTANT]
> **Minh bạch môi trường kiểm chứng (`Beo × Trang`):**
> - **Lab 01 (Thực hành nối sự kiện `Overlap` trên Unreal Editor):** Hướng dẫn 7 bước chi tiết cấu hình cờ va chạm, nối cổng lọc `Other Actor == Get Player Pawn`, đổi Material động và chạy kiểm định 3 lượt ra/vào + thử vật thể lạ ngay trong hầm `Lvl_DevourerShelter_01` trên máy Windows của anh.
> - **Lab 02 (Công cụ C++20 kiểm chứng máy trạng thái `Overlap` qua nhiều lượt `16/16 PASS`):** Em đã xây dựng bộ kiểm chứng `ue_overlap_interaction_verifier` bằng Standard C++20 mô hình hóa đầy đủ cả hai mẫu luật (*One-Time / N-Charge Harvest* và *Reversible Safe-Zone Pad*), bắt sống lỗi sàn nhà chạm mỏ lúc khởi động, lỗi 1 nhân vật có 2 component con kích hoạt kép và lỗi vật lạ bước ra tắt nhầm `EndOverlap`, **đã biên dịch và chạy kiểm chứng thực tế `16/16 PASS` (`Debug` / `Release -O2` / `ASan+UBSan+LSan`)** trên máy chủ!

---

## Bản đồ 6 Chặng Tự Học — Bài 047

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :---: | :---: |
| **Chặng 1** | **Phần I** | Bản chất sự kiện **`BeginOverlap` / `EndOverlap`** (vì sao ăn đứt kiểm tra mỗi frame trên `Tick`); **2 điều kiện bắt tay vật lý** bắt buộc; vì sao chọn sự kiện trên **riêng Component cảm biến** thay vì cả Actor; giải phẫu `Other Actor` & `Other Comp` | `01 – 04` | ~25 phút |
| **Chặng 2** | **Phần II** | Vụ án *"Sàn nhà ăn trộm tinh thể lúc vừa bấm Play"*; dựng **Cổng lọc Danh tính (`Other Actor == Get Player Pawn`)** nối tiếp Bài 009; cái bẫy **quên lọc `Other Actor` ở `EndOverlap`** & cái bẫy **1 nhân vật có 2 Component con kích hoạt đúp** | `05 – 08` | ~25 phút |
| **Chặng 3** | **Phần III** | Thiết kế trọn vẹn **Mẫu Luật A** (Thu hoạch 1 lần + khóa `bIsHarvested` + đổi `MI_Theiti_Dormant`) và **Mẫu Luật B** (Thảm rễ an toàn bật/tắt khi vào/ra); **Bảng truy vết 8 mốc thời gian** qua 3 lượt ra/vào & `Set Material` vs `Dynamic Material` | `09 – 12` | ~30 phút |
| **Chặng 4** | **Phần IV** | Trường hợp biên khi `PlayerStart` đặt đè sẵn bên trong vòng cầu từ đầu; vì sao giữ lại xác đá xám `MI_Theiti_Dormant` (+ tắt cảm biến) tốt hơn gọi `Destroy Actor` vội vàng; bảng cấp cứu **5 sự cố Overlap** phổ biến nhất | `13 – 16` | ~20 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** **Lab 01** (7 bước nối sự kiện Overlap, thử vật lạ & chạy 3 lượt ra/vào trên Unreal Editor) + **Lab 02** (Project C++20 `3` file kiểm chứng máy trạng thái Overlap đa lượt đạt `16/16 PASS`) | `17 – 20` | ~30 phút |
| **Chặng 6** | **Phần VI & VII** | Quy trình giao AI lập bảng trạng thái `Begin/EndOverlap` trước khi nối dây, 8 bài tập thực chiến (truy vết 3 lượt vào/ra, bắt lỗi tắt oan vùng an toàn, sửa lỗi quên bật `Generate Overlap Events`, viết bộ lọc C++20) & Checklist nghiệm thu | `21 – 22` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. BẢN CHẤT SỰ KIỆN KHÔNG GIAN `OVERLAP` & CÁI BẮT TAY HAI CHIỀU CỦA ĐỘNG CƠ VẬT LÝ

### 01. Từ Bức Tượng Tĩnh Sang Thế Giới Biết Phản Hồi: Sự Kiện Vào Vùng (`BeginOverlap`) Và Ra Vùng (`EndOverlap`) Vận Hành Ra Sao?

Tính tới hết Bài 046, căn hầm `Lvl_DevourerShelter_01` của anh đã có ánh sáng phát quang tuyệt đẹp, có tường chặn cứng (`BlockAll`), có thảm rêu đi xuyên qua được (`NoCollision`) và đã đóng gói chạy độc lập ngoài Windows ngon lành — nhưng nhân vật chạy lại gần mỏ tinh thể `Theiti` thì viên tinh thể vẫn chỉ đứng nhìn trơ trơ, chưa có phản ứng gameplay nào xảy ra!

Làm thế nào để Engine biết chính xác khoảnh khắc nhân vật vừa bước chân vào bán kính `180 cm` quanh mỏ tinh thể `Theiti`?
- **Cách làm ngây thơ (Tốn kém CPU vô ích):** Cứ mỗi khung hình (`Event Tick` — `60` đến `120` lần mỗi giây), mọi mỏ tinh thể trên toàn bản đồ đều chạy công thức đo khoảng cách tới người chơi. Nếu bản đồ có `400` mỏ tinh thể và vùng rễ, máy tính phải giải `48.000` phép đo mỗi giây ngay cả khi người chơi đang đứng im một chỗ!
- **Cách làm chuẩn Kiến trúc Hướng sự kiện (*Event-Driven* — Vũ khí của Bài 047):**
  Ở Bài 044 và Bài 045, chúng ta đã gắn sẵn quanh mỏ một quả cầu cảm biến `HarvestZoneSphere` đặt ở chế độ **`OverlapAllDynamic`**. Hệ vật lý `Chaos` của Unreal Engine dùng cấu trúc phân vùng không gian tốc độ cao để theo dõi biên giới quả cầu đó và **CHỈ bắn tín hiệu ở đúng 2 thời khắc giao cắt biên giới**:

```mermaid
flowchart LR
    Outside1["1. Nhân vật đi bên ngoài vòng cầu 180cm: 0 sự kiện nổ (Im lặng tuyệt đối)"]
    CrossIn["2. KHOẢNH KHẮC CẮT BIÊN BƯỚC VÀO: Engine bắn [OnComponentBeginOverlap] ĐÚNG 1 LẦN!"]
    Inside["3. Nhân vật đứng yên hoặc đi dạo BÊN TRONG vòng cầu: 0 sự kiện nổ lặp lại!"]
    CrossOut["4. KHOẢNH KHẮC THOÁT HẲN KHỎI BIÊN: Engine bắn [OnComponentEndOverlap] ĐÚNG 1 LẦN!"]

    Outside1 --> CrossIn --> Inside --> CrossOut
```

Hãy ghi nhớ đặc tính cơ học quý giá nhất ở bước số `3` trên sơ đồ: **Khi đã ở bên trong vùng cảm biến, dù nhân vật có đứng đó `10` phút thì `BeginOverlap` cũng KHÔNG nổ lại lần thứ hai** — nó chỉ nổ lại nếu nhân vật đã bước hẳn ra ngoài (`EndOverlap`) rồi mới bước vào lại lần nữa!

---

### 02. Cái Bắt Tay Hai Chiều Bắt Buộc Để Sự Kiện `Overlap` Phát Nổ (`Generate Overlap Events` & `OverlapAllDynamic`)

Đây là nguyên nhân khiến hàng nghìn người mới học ngồi nhìn màn hình thở dài: *"Em nối dây từ `OnComponentBeginOverlap` ra `Print String` y hệt sách dạy, bấm `Compile` tích xanh luôn rồi, mà sao lái nhân vật chạy xuyên qua xuyên lại quả cầu `10` vòng vẫn không hiện một chữ nào?!"*

Bởi vì trong động cơ vật lý của Unreal Engine, một sự kiện `Overlap` không phải chuyện một phía tự quyết, mà là **Cái Bắt Tay Đồng Thuận Từ CẢ HAI PHÍA** (Vòng cầu cảm biến `A` và Viên nang nhân vật `B` bước vào) thỏa mãn đủ **2 điều kiện vật lý** sau:

| Điều kiện bắt tay | Trên Vòng Cầu Cảm Biến (`HarvestZoneSphere`) | Trên Thực Thể Bước Vào (`Player CapsuleComponent`) | Nếu **1 trong 2 bên** thiếu điều kiện này thì sao? |
| :--- | :--- | :--- | :--- |
| **1. Công tắc cho phép phát sự kiện (`Generate Overlap Events`)** | Phải **TÍCH BẬT `[x] Generate Overlap Events`** trong bảng `Details -> Collision`! | Phải **TÍCH BẬT `[x] Generate Overlap Events`** *(Mặc định nhân vật mẫu của Unreal đã bật sẵn `[x]`, nhưng hòn đá/khối hộp mới kéo ra thường đang tắt `[ ]`!)* | **Câm lặng `100%`!** Vì để tiết kiệm CPU cho hàng vạn viên gạch tĩnh không cần bắt sự kiện, hễ 1 bên tắt công tắc này là Engine bỏ qua không bắn Event! |
| **2. Thái độ phản ứng va chạm (`Collision Presets`)** | Đặt **`OverlapAllDynamic`** (hoặc `Trigger` — cho phép đối tượng động bước lọt vào trong). | Đặt **`Pawn`** (mặc định của nhân vật — chấp nhận bắt tay `Overlap` với vùng cảm biến). | Nếu để `NoCollision` -> đi xuyên qua nhưng mù hoàn toàn không bắn Event! Nếu để `BlockAll` -> bị đẩy bật ngay ngoài vỏ cầu, không bao giờ lọt vào trong để `Overlap`! |

---

### 03. Chọn Đúng Nguồn Bắt Sự Kiện: Vì Sao Luôn Ưu Tiên `OnComponentBeginOverlap (HarvestZoneSphere)` Thay Vì `Event ActorBeginOverlap` Chung Chung?

Khi mở tab `Event Graph` của `BP_TheitiResourceCluster`, anh thấy Unreal để sẵn một nút đỏ mờ tên là `Event ActorBeginOverlap`. **Đừng vội nối dây vào cái nút chung chung đó!**

Hãy nhớ lại cấu trúc **Composition** sạch đẹp anh đã dựng ở Bài 044:
- Một thực thể `BP_TheitiResourceCluster` có thể sở hữu nhiều nhánh không gian khác nhau (ví dụ: vòng cầu thu hoạch gần `HarvestZoneSphere` bán kính `180 cm`, và mai mốt có thêm vòng cầu phát sáng cảnh báo từ xa `AuraPreviewSphere` bán kính `500 cm`).
- Nếu anh nối dây vào `Event ActorBeginOverlap` (cấp độ gộp cả Actor), hễ ai mới chạm nhẹ vào cái vòng ngoài `500 cm` là nó đã nổ chung một sự kiện làm... thu hoạch luôn viên tinh thể từ cách xa `5 mét`!
- **Thao tác chuẩn kỹ sư `100%` chỉ định đích danh Component:**
  1. Trong bảng **`Components`** góc trái trên của `Blueprint Editor`, click chọn đích danh dòng **`HarvestZoneSphere`**.
  2. Nhìn sang bảng **`Details`** bên phải, cuộn kịch xuống dưới cùng tới mục **`Events`**.
  3. Bấm vào nút dấu cộng lớn màu xanh lá **`[ + ]`** bên cạnh dòng **`On Component Begin Overlap`** (và bấm tiếp dấu **`[ + ]`** cạnh **`On Component End Overlap`** nếu cần bắt lúc bước ra)!
  -> Hai Node màu đỏ hiện ra trên `Event Graph` với cái tên đóng mở ngoặc rõ ràng không thể nhầm lẫn:
  **`On Component Begin Overlap (HarvestZoneSphere)`**!

---

### 04. Giải Phẫu Hai Chân Dữ Liệu Quan Trọng Nhất Trên Node Đỏ `OnComponentBeginOverlap`: `Other Actor` Và `Other Comp`!

Nhìn vào cạnh phải của Node đỏ `On Component Begin Overlap (HarvestZoneSphere)`, anh thấy một chân thực thi trắng `▷` và 5–6 chân dữ liệu tròn màu sắc. Đừng để các chân phụ (`Other Body Index`, `From Sweep`, `Sweep Result`) làm phân tâm — ở toàn bộ Phần 06, anh chỉ cần nắm gọn **2 chân màu xanh dương** quyết định danh tính kẻ xâm nhập:

1. **`Other Actor` (`Actor Object Reference` — xanh dương ⭐):**
   - Trả lời câu hỏi: **"Thực thể `Actor` nào ngoài bảng `Outliner` vừa bước chân chạm vào vòng cầu của tôi?"**
   - Nếu nhân vật người chơi bước vào -> `Other Actor` trỏ tới bản thể `BP_TopDownCharacter` (hoặc `BP_Duplio`).
   - Nếu vòng cầu đặt sát đất chạm mặt sàn -> `Other Actor` trỏ tới `Floor_Main`!
   - Nếu một tên lính `Invader` đi tuần ngang qua -> `Other Actor` trỏ tới `BP_InvaderPatrol`!
2. **`Other Comp` (`Primitive Component Object Reference` — xanh dương):**
   - Trả lời câu hỏi chi tiết hơn một bậc: **"Cụ thể là BỘ PHẬN (`Component`) nào trên cơ thể của `Other Actor` kia vừa chạm vào vòng cầu của tôi?"** (Là viên nang thân người `CapsuleComponent` của nó, hay là cái vòng cầu tầm đánh phụ gắn trước tay nó?).

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> Anh gắn `HarvestZoneSphere` (`Radius = 200 cm`) vào mỏ tinh thể, đã nối sự kiện `On Component Begin Overlap (HarvestZoneSphere)` ra `Print String ("CHAM VUNG!")`, đã bấm `Compile (✅)`. Nhưng trên bảng `Details` của `HarvestZoneSphere`, anh đang để `Collision Presets = NoCollision` (theo thói quen làm thảm rêu ở Bài 045!).
> Hỏi: Khi bấm `Play` lái nhân vật chạy xuyên qua quả cầu, chữ `"CHAM VUNG!"` có hiện lên không? Cần chỉnh lại `Collision Presets` và kiểm tra ô tích nào để nó nổ sự kiện?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> - Chữ `"CHAM VUNG!"` **hoàn toàn KHÔNG hiện lên**! Vì `NoCollision` tắt hẳn vật lý của quả cầu nên không bao giờ phát tín hiệu giao cắt biên.
> - Cần đổi `Collision Presets` của `HarvestZoneSphere` sang **`OverlapAllDynamic`** (hoặc `Trigger`) VÀ đảm bảo ô **`[x] Generate Overlap Events`** đang được tích bật!
> </details>

---

# CHẶNG 2 — PHẦN II. XÂY DỰNG HÀNG RÀO ĐIỀU KIỆN HỢP LỆ (`GUARD CONDITIONS` — BÀI 009) ĐỂ `"OBJECT KHÔNG LIÊN QUAN KHÔNG KÍCH HOẠT SAI"`

### 05. Vụ Án Hài Hước Nhất Của Người Mới: Vừa Bấm `Play` Chưa Chạm Bàn Phím, Mỏ Tinh Thể `Theiti` Đã Tự Tắt Đèn Báo `"Thu Hoạch Xong"`!

Hãy xem chuyện gì xảy ra nếu anh nối thẳng sợi dây trắng từ `On Component Begin Overlap (HarvestZoneSphere)` vào lệnh `Cộng +1 điểm -> Đổi sang đá xám MI_Theiti_Dormant` mà **không đặt bất kỳ cổng kiểm tra điều kiện nào ở giữa**:
- Anh đặt mỏ tinh thể ở góc xa cách nhân vật `8 mét`.
- Anh vừa bấm nút `Play (Alt + P)` được `0.01` giây — nhân vật còn đang đứng ngáp ở cửa hầm chưa nhích một bước chân nào — thì ở đằng xa viên tinh thể `Theiti` đã **tự động tắt phụt ánh sáng biến thành cục đá xám và màn hình báo `"Đã thu hoạch +1!"`**!

Ai đã "ăn cắp" viên tinh thể ở khoảng cách `8 mét` đó?!
Nếu anh nối thử chân **`Other Actor` -> `Get Display Name` -> `Print String`**, thủ phạm sẽ hiện nguyên hình ngay trên màn hình: **`Floor_Main`** (hoặc **`Wall_West`**)!
- Vì quả cầu `HarvestZoneSphere` có bán kính `180 cm` đặt tâm ở độ cao `Z = 90 cm`, nên đáy dưới cùng của quả cầu (`90 - 180 = -90 cm`) **đâm xuyên qua mặt sàn `Floor_Main` (`Z = 0 cm`) ngay từ giây đầu tiên màn chơi khởi tạo**!
- Vì không có câu lệnh `if` (Bài 007, 009) gác cổng hỏi *"Anh là ai?"*, mỏ tinh thể ngây thơ tưởng tấm sàn bê tông `Floor_Main` là người chơi và trao luôn phần thưởng cho cái sàn nhà!

---

### 06. Thiết Kế Cổng Lọc Danh Tính (`Identity Gate`): `Other Actor == Get Player Pawn (0)` Kết Hợp Tư Duy Bài 009!

Để khóa chặt tiêu chí nghiệm thu ***"object không liên quan không kích hoạt sai"*** (bất kể đó là mặt sàn `Floor_Main`, bức tường `CoverWall`, thùng hàng vật lý lăn qua hay kẻ địch `Invader` đi tuần ngang!), ngay sau chân trắng của `OnComponentBeginOverlap`, trạm đầu tiên **LUÔN LUÔN** là một cổng `Branch` kiểm định danh tính `Other Actor`:

```mermaid
flowchart LR
    Ev["[On Component Begin Overlap (HarvestZoneSphere)] Chân xanh: Other Actor"]
    GetPawn["(Pure Node xanh lá: Get Player Pawn - Player Index 0)"]
    EqNode["(Pure Node: Equal == Object) So sánh con trỏ Other Actor có đúng là nhân vật người chơi đang lái không?"]
    Gate1{"[CỔNG 1 - Branch: Đúng là Người Chơi?]"}
    IgnorePath["Nhánh False: DỪNG NGAY! (Sàn nhà, Tường, Thùng hàng, Invader đều bị chặn sạch tại đây!)"]
    NextGate["Nhánh True: Đi tiếp vào Cổng 2 (Kiểm tra trạng thái luật thu hoạch!)"]

    Ev -- "Exec Trắng" --> Gate1
    Ev -. "Other Actor" .-> EqNode
    GetPawn -. "Return Value" .-> EqNode
    EqNode -. "Boolean (Đỏ)" .-> Gate1
    Gate1 -- "False" --> IgnorePath
    Gate1 -- "True" --> NextGate
```

**Vì sao công thức `Other Actor == Get Player Pawn (Player Index = 0)` là lựa chọn hoàn hảo cho Phần 06?**
1. **Nhanh tuyệt đối (`O(1)`):** Dưới nắp máy C++, đây chỉ là một phép so sánh hai địa chỉ bộ nhớ con trỏ (`if (OtherActor == UGameplayStatics::GetPlayerPawn(this, 0))` — Bài 028!): mất chưa tới 1 nano-giây và tự động trả về `false` an toàn kể cả khi một vế là `None` (`nullptr`) hay là chính `Self`!
2. **Độc lập hoàn toàn với loại Camera Template anh chọn ở Bài 041:** Dù anh đang dùng `BP_TopDownCharacter` hay `BP_ThirdPersonCharacter`, hay mai mốt ở Phần 08 chuyển quyền điều khiển sang cá thể bào tử `Duplio` mới, `Get Player Pawn (0)` luôn trả về **đúng cá thể mà người chơi hiện đang cầm lái**!

---

### 07. Cái Bẫy Quên Gác Cổng Ở Chiều Đi Ra `OnComponentEndOverlap`: Người Chơi Đang Đứng Yên Trong Vùng An Toàn Mà Bị Tắt Đèn Đuổi Oan!

Rất nhiều học viên nhớ gác cổng `Other Actor == Get Player Pawn (0)` cực kỹ ở cửa vào `BeginOverlap`, nhưng khi nối sự kiện cửa ra **`OnComponentEndOverlap`** cho vùng an toàn `BP_MyceliumSafePad` (hoặc cửa tự động), họ lại chủ quan kéo thẳng sợi dây trắng vào lệnh *"Tắt đèn vùng an toàn"* mà **quên đặt cổng `Branch (Other Actor == Get Player Pawn)` ở cửa ra**!

Hãy lần theo kịch bản tai hại xảy ra ngay trên chiến trường *Prototype of Devourer* (đã được tái hiện và bắt sống tại ca kiểm thử **`CA-13`** của Lab 02!):
1. Giây thứ `1`: Chiến binh `Duplio` của anh bước vào vùng rễ `BP_MyceliumSafePad` -> qua cổng `BeginOverlap` hợp lệ -> vùng rễ bật sáng xanh hồi phục (`bIsSafeZoneActive = true`). `Duplio` đứng yên ở chính giữa tâm vùng rễ nghỉ ngơi.
2. Giây thứ `3`: Một chiếc thùng sắt vật lý bị nổ văng bay sượt qua mép ngoài của quả cầu vùng rễ:
   - Lúc thùng sắt bay vào mép cầu: Cổng lọc ở `BeginOverlap` chặn thùng sắt lại (tốt!).
   - `0.2` giây sau, chiếc thùng sắt văng thoát ra khỏi mép cầu -> Engine bắn sự kiện **`OnComponentEndOverlap` với `Other Actor = Thùng Sắt`**!
3. Nếu ở `OnComponentEndOverlap` không có cổng kiểm tra `Other Actor == Get Player Pawn (0)` -> vùng rễ lập tức **tắt phụt ánh sáng an toàn (`bIsSafeZoneActive = false`) ngay trong khi chiến binh `Duplio` của anh vẫn đang đứng sờ sờ ở chính giữa tâm rễ**!

> 🔒 **Quy tắc Đối Xứng Sắt Đá:** Đã lọc danh tính `Other Actor` ở **`BeginOverlap`** bằng điều kiện nào, thì ở **`EndOverlap`** **BẮT BUỘC phải lọc danh tính `Other Actor` bằng đúng điều kiện đối xứng đó**!

---

### 08. Cái Bẫy `"Một Người Hai Bộ Phận"` (*Multi-Component Double-Trigger*) Khi Nhân Vật Đi Lượn Ở Rìa Vòng Cầu

Còn một trường hợp biên cực kỳ tinh vi nữa mà người học vẹt không bao giờ lường trước được:
- Giả sử trên người nhân vật người chơi có **2 `Scene Component`** cùng bật `Generate Overlap Events` (ví dụ: `CapsuleComponent` bọc thân người VÀ một vòng cầu `MeleeReachSphere` gắn ở cánh tay).
- Khi người chơi bước vào mỏ tinh thể, `Other Actor` của cả hai lần chạm đều là `Get Player Pawn (0)` (nên cả hai đều vượt qua Cổng 1 ở Mục 06!):
  - Cánh tay chạm mép cầu trước -> Nổ `BeginOverlap` lần 1!
  - `0.1` giây sau thân người bước tiếp chạm cầu -> Nổ `BeginOverlap` **LẦN 2**!
- Nếu không có **Cổng 2 — Khóa Biến Trạng Thái (`State Lock`)**, chỉ một bước chân đi vào sẽ bị cộng điểm **gấp đôi**, hoặc lắc nhẹ cánh tay ra/vào mép cầu là đèn vùng an toàn chớp tắt loạn xạ!

Cách hóa giải triệt để chỉ bằng đúng tư duy **Biến trạng thái bảo vệ bất biến (Bài 025 & Bài 038)**:
- Với **Mỏ thu hoạch hữu hạn lần**: Dùng cờ `bIsHarvested` (hoặc biến đếm `RemainingUses > 0`) khóa ngay ở mili-giây đầu tiên!
- Với **Vùng an toàn vào/ra đảo chiều**: Dùng cờ `bIsPlayerInside` (kết hợp chỉ nhận bộ phận gốc `Other Comp == Get Root Component` của `Player Pawn` nếu nhân vật có nhiều vòng cảm biến phụ trên tay!).

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Trên vùng rễ `BP_MyceliumSafePad`, ở `OnComponentBeginOverlap` anh đã nối `Branch (Other Actor == Get Player Pawn)` -> bật sáng `MI_Theiti_Active`. Ở `OnComponentEndOverlap`, anh quên đặt `Branch` mà nối thẳng vào `Set Material (MI_Mycelium_Moss)`.
> Khi nhân vật đang đứng yên giữa vùng rễ đang sáng đèn, một tên lính `Invader` đi tuần sượt qua rìa vòng cầu rồi bước ra ngoài. Hỏi màu của vùng rễ sẽ bị biến thành màu gì và lỗi nằm ở đâu?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> - Ngay khoảnh khắc tên lính `Invader` bước ra khỏi rìa vòng cầu, `OnComponentEndOverlap` phát nổ với `Other Actor = Invader`. Vì cửa ra thiếu cổng lọc `Branch (Other Actor == Get Player Pawn)`, luồng chạy đi thẳng vào lệnh đổi màu làm vùng rễ **bị tắt nhầm về màu trầm `MI_Mycelium_Moss` dù người chơi vẫn chưa hề bước ra**!
> - **Cách sửa:** Đặt `Branch (Other Actor == Get Player Pawn (0))` ngay đầu `OnComponentEndOverlap` y hệt như ở `OnComponentBeginOverlap`!
> </details>

---

# CHẶNG 3 — PHẦN III. THIẾT KẾ & TRUY VẾT HAI MẪU LUẬT TƯƠNG TÁC QUA `3` LƯỢT VÀO / RA LIÊN TIẾP

### 09. Mẫu Luật A (Thu Hoạch Tinh Thể Một Lần Trên `BP_TheitiResourceCluster`): Khóa Chốt Trạng Thái, Cộng Điểm & Tráo Sang `MI_Theiti_Dormant`

Hãy ghép nối toàn bộ kiến thức Bài 009, 043, 044 và 045 thành đồ thị tương tác chuẩn mực nhất cho mỏ tinh thể **`BP_TheitiResourceCluster`** (nơi có nhánh hình ảnh `CrystalVisualMesh` đang mặc áo sáng xanh `MI_Theiti_Active` và nhánh cảm biến `HarvestZoneSphere`):

- **Biến trạng thái trên Actor:**
  - `bIsHarvested` (`Boolean`, mặc định `false`, nhắm con mắt `Instance Editable` — trạng thái khóa nội bộ!).
  - `ShardRewardAmount` (`Integer`, mặc định `5`, mở con mắt `Instance Editable` — số mảnh `Theiti` nhận được khi thu hoạch mỏ này!).
  - *(Để tiện quan sát tổng điểm cộng dồn ngay trong Phần 06, có thể giữ biến đếm hoặc cộng vào biến `CollectedTheitiShards` trên `Player Pawn` / `GameMode` — hoặc đếm `TotalHarvestAttempts` kèm `GrantedShards` ngay trên màn hình!)*.

```mermaid
flowchart LR
    Ev["[1] On Component Begin Overlap (HarvestZoneSphere)"]
    CheckCond["(Pure Logic Bài 009: OtherActor == GetPlayerPawn(0) AND NOT bIsHarvested)"]
    Gate{"[2] Branch: Hợp lệ & Chưa thu hoạch?"}
    LockFlag["[3] Set bIsHarvested = true (KHÓA CHỐT NGAY LẬP TỨC!)"]
    AddScore["[4] Cộng điểm thu hoạch (+ ShardRewardAmount)"]
    SwapMat["[5] Set Material (Target: CrystalVisualMesh, Element 0: MI_Theiti_Dormant)"]
    PrintOK["[6A] Print String (Xanh): '[HARVESTED +5] Mo Theiti da thu hoach!'"]
    CheckWho{"[2B] Nhánh False -> Branch: Có phải Player quay lại mỏ đã cạn?"}
    PrintEmpty["[6B] Print String (Xám): '[DEPLETED] Mo nay da can kiet (+0)!'"]

    Ev -- "Exec Trắng" --> Gate
    CheckCond -. "Condition (Đỏ)" .-> Gate
    Gate -- "True" --> LockFlag --> AddScore --> SwapMat --> PrintOK
    Gate -- "False" --> CheckWho
    CheckWho -- "True (Player vào lần 2, 3)" --> PrintEmpty
```

Và hãy đối chiếu **1-1 sang đoạn mã C++20 tương đương** để thấy tư duy tổ hợp điều kiện `&&` và `!` của **Bài 009** tỏa sáng rực rỡ thế nào:

```cpp
// Ban dich 1-1 sang C++20 cua Mau Luat A (Thu hoach 1 lan chong cong lap):
void OnHarvestZoneBeginOverlap(AActor* OtherActor) {
    // Cong gop Bai 009: Phai dung la Player Pawn VA mo chua bi thu hoach!
    if (OtherActor == GetPlayerPawn(0) && !bIsHarvested) {
        bIsHarvested = true; // Khoa chot truoc tien (Idempotent State Lock)!
        PlayerWallet += ShardRewardAmount;
        CrystalVisualMesh->SetMaterial(0, MI_Theiti_Dormant);
        PrintString("[HARVESTED +" + std::to_string(ShardRewardAmount) +
                    "] Wallet=" + std::to_string(PlayerWallet));
    } else if (OtherActor == GetPlayerPawn(0) && bIsHarvested) {
        // Player di ra roi quay lai lan 2, lan 3 -> Bao mo da can, KHONG cong diem!
        PrintString("[DEPLETED] Mo nay da can kiet! Wallet giu nguyen=" +
                    std::to_string(PlayerWallet));
    }
    // Neu OtherActor la Floor_Main, Wall, hoac Invader -> Im lang bo qua 100%!
}
```

---

### 10. Mẫu Luật B (Thảm Rễ Cảm Biến Đảo Chiều Trên `BP_MyceliumSafePad`): Sáng Lên Khi Bước Vào — Trầm Xuống Khi Bước Ra

Bên cạnh mỏ tài nguyên ăn một lần rồi cạn, trong *Prototype of Devourer* còn một mẫu tương tác không gian quan trọng không kém là **Vùng Phủ Sóng An Toàn Sinh Học Của `MyceliumNode`** (`BP_MyceliumSafePad`): hễ chiến binh `Duplio` bước chân vào vùng rễ thì thảm rễ bừng sáng xanh hồi phục (`MI_Theiti_Active`), bước chân ra khỏi vùng rễ để đi trinh sát bóng tối thì thảm rễ dịu xuống màu rêu tím chờ đợi (`MI_Mycelium_Moss`), lặp lại bao nhiêu lần cũng chuẩn xác bấy nhiêu lần!

```mermaid
flowchart TD
    InEv["[CỬA VÀO] On Component Begin Overlap (SafeZoneSphere)"]
    InGate{"Branch: OtherActor == GetPlayerPawn(0) AND NOT bIsPlayerInside?"}
    InAct["Set bIsPlayerInside = true -> Set VisitCount = VisitCount + 1 -> Set Material (MI_Theiti_Active) -> Print '[SAFE ZONE: ON]'"]

    OutEv["[CỬA RA] On Component End Overlap (SafeZoneSphere)"]
    OutGate{"Branch: OtherActor == GetPlayerPawn(0) AND bIsPlayerInside?"}
    OutAct["Set bIsPlayerInside = false -> Set Material (MI_Mycelium_Moss) -> Print '[SAFE ZONE: OFF]'"]

    InEv --> InGate -- "True" --> InAct
    OutEv --> OutGate -- "True" --> OutAct
```

---

### 11. Bảng Truy Vết `8` Mốc Thời Gian Thực Chiến Qua `3` Lượt Vào/Ra & Vật Lạ Xen Ngang (*Multi-Pass Trace Table*)

Hãy cùng lần theo bảng truy vết dưới đây — đây chính là kịch bản kiểm thử nghiệm thu chuẩn mực để anh đối chiếu từng bước khi bấm `Play` trên máy tính:

| Mốc thời gian & Hành động ngoài màn chơi | Chân `Other Actor` truyền vào | Trên **`BP_TheitiResourceCluster`** *(Mẫu A: Thu hoạch 1 lần `+5`)* | Trên **`BP_MyceliumSafePad`** *(Mẫu B: Đảo chiều Vào/Ra)* |
| :--- | :--- | :--- | :--- |
| **`T0`:** Vừa bấm `Play`, đáy cầu chạm mặt sàn | `Floor_Main` | ❌ Chặn ở Cổng danh tính! (`bIsHarvested = false`, Ví = `0`, Áo **`MI_Theiti_Active`**) | ❌ Chặn ở Cổng danh tính! (`bIsPlayerInside = false`, Áo **`MI_Mycelium_Moss`**) |
| **`T1`:** Thùng hàng vật lý lăn xuyên qua vùng | `SupplyCrate_01` | ❌ Chặn ở Cổng danh tính! (Ví giữ `0`, Áo giữ **`MI_Theiti_Active`**) | ❌ Chặn ở cả vào lẫn ra! (Áo giữ **`MI_Mycelium_Moss`**) |
| **`T2` (Lượt 1 — VÀO):** Người chơi bước vào vùng | `PlayerPawn` | ✅ **THU HOẠCH!** `bIsHarvested: false -> true`, **Ví: `0 -> 5`**, Áo đổi sang **`MI_Theiti_Dormant` (Xám)**! | ✅ **BẬT VÙNG AN TOÀN!** `bIsPlayerInside -> true`, `Visits = 1`, Áo đổi sang **`MI_Theiti_Active` (Sáng)**! |
| **`T3` (Lượt 1 — RA):** Người chơi bước hẳn ra ngoài | `PlayerPawn` | Không cộng điểm, giữ nguyên `bIsHarvested = true`, Áo giữ **`MI_Theiti_Dormant`**. | ✅ **TẮT VÙNG AN TOÀN!** `bIsPlayerInside -> false`, Áo trả về **`MI_Mycelium_Moss` (Trầm)**! |
| **`T4` (Lượt 2 — VÀO LẠI):** Người chơi quay lại bước vào lần 2 | `PlayerPawn` | 🔒 `NOT bIsHarvested` là `false` -> Báo `[DEPLETED]`, **Ví giữ nguyên `5` (`+0`)**, Áo giữ **`MI_Theiti_Dormant`**! | ✅ **BẬT LẠI LẦN 2!** `bIsPlayerInside -> true`, `Visits = 2`, Áo sáng lại **`MI_Theiti_Active`**! |
| **`T5` (Nhiễu giữa chừng):** Khi người chơi đang đứng trong vùng, lính `Invader` sượt qua rồi bước ra | `BP_Invader` | ❌ Chặn ở Cổng danh tính! (Ví giữ `5`). | 🛡️ Cổng lọc `EndOverlap` chặn `Invader` -> **KHÔNG tắt nhầm!** Vùng vẫn giữ **`MI_Theiti_Active`** cho người chơi! |
| **`T6` (Lượt 2 — RA):** Người chơi bước ra lần 2 | `PlayerPawn` | Ví giữ `5`, Áo giữ **`MI_Theiti_Dormant`**. | ✅ **TẮT LẦN 2!** `bIsPlayerInside -> false`, Áo về **`MI_Mycelium_Moss`**! |
| **`T7` (Lượt 3 — VÀO LẠI):** Người chơi bước vào lần 3 | `PlayerPawn` | 🔒 Báo `[DEPLETED]`, **Ví vẫn chốt cứng ở `5` (`+0`)**! | ✅ **BẬT LẠI LẦN 3!** `bIsPlayerInside -> true`, `Visits = 3`, Áo sáng **`MI_Theiti_Active`**! |

---

### 12. Hai Cách Đổi Bề Mặt `Material` Bằng Blueprint Khi Tương Tác: `Set Material` So Với `Dynamic Material Instance` (`MID`)

Khi cần làm viên tinh thể đổi diện mạo ngay khoảnh khắc chạm vùng, Unreal cung cấp cho anh **2 công cụ** phù hợp với hai mức độ nhu cầu:

1. **Cách 1 (Đơn giản, Siêu sạch cho các trạng thái rời rạc — Dùng chính ở Bài 047 & Bài 048):** Node **`Set Material`**!
   - Kéo nhánh hình ảnh `CrystalVisualMesh` vào `Event Graph` -> kéo dây gọi **`Set Material`** (`Element Index = 0`, chọn ô `Material` là tài sản **`MI_Theiti_Dormant`** đã tạo sẵn ở Bài 045!).
   - *Ưu điểm:* Chỉ tốn đúng **1 Node duy nhất**, cực dễ kiểm tra và không cấp phát thêm đối tượng vật liệu động trong RAM!
2. **Cách 2 (Mở rộng khi muốn biến thiên một con số liên tục lúc chạy — `Dynamic Material Instance / MID`):**
   - Ví dụ mỏ tinh thể có `3` lần khai thác: Lần 1 chạm vào độ sáng `EmissiveStrength` giảm từ `6.0` xuống `4.0`, Lần 2 giảm xuống `2.0`, Lần 3 tắt hẳn về `0.0`!
   - Lúc này trên `Event BeginPlay`, anh gọi `Create Dynamic Material Instance` trên `CrystalVisualMesh` rồi cất vào biến `CrystalMID`; mỗi lần `Overlap` hợp lệ chỉ cần gọi `Set Scalar Parameter Value (Parameter Name = "EmissiveStrength", Value = RemainingUses * 2.0)`! *(Lưu ý: tên chuỗi `"EmissiveStrength"` phải gõ khớp từng chữ hoa/thường với tên Parameter trong `M_TheitiCrystal_Master` ở Bài 045!).*

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Trong đồ thị Mẫu Luật A (Mục 09), giả sử một bạn học viên nối đủ cổng `Branch (OtherActor == GetPlayerPawn(0) && !bIsHarvested)`, nối lệnh cộng `+5` mảnh `Theiti` và nối lệnh đổi Material sang đá xám `MI_Theiti_Dormant` ở nhánh `True`, **NHƯNG lại quên mất nút `Set bIsHarvested = true`**!
> Hỏi: Khi người chơi đi vào Lần 1, đi ra, rồi đi vào Lần 2 và Lần 3, chuyện sai luật gì sẽ xảy ra với ví tài nguyên của người chơi?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> - Ở Lần 1, viên tinh thể đã đổi màu sang đá xám `MI_Theiti_Dormant` trông như đã cạn kiệt, **NHƯNG** vì biến `bIsHarvested` trong RAM chưa bao giờ được bật lên `true` (vẫn nằm ở `false`), nên mỗi khi người chơi bước ra rồi bước vào lại ở Lần 2 và Lần 3, điều kiện `!bIsHarvested` vẫn luôn đúng -> người chơi sẽ **bị cộng điểm gian lận vô hạn (`+5`, `+10`, `+15`...)** từ một cục đá xám đã cạn! Đó là lý do nút khóa trạng thái `Set bIsHarvested = true` là chốt chặn sống còn không thể thiếu.
> </details>

---

# CHẶNG 4 — PHẦN IV. TRƯỜNG HỢP BIÊN KHI SINH SẴN TRONG VÙNG, GIỮ XÁC ĐÁ XÁM SO VỚI `DESTROY ACTOR` & 5 LỖI KINH ĐIỂN

### 13. Trường Hợp Biên Đặc Biệt: Nếu Đặt `PlayerStart` Đè Sẵn Ngay Bên Trong Vòng Cầu `HarvestZoneSphere` Thì Lúc Bấm `Play` Chuyện Gì Xảy Ra?

Khi xếp màn chơi `Lvl_DevourerShelter_01`, có đôi lúc người mới đặt luôn chiếc ghế hồi sinh `PlayerStart` nằm lọt thỏm ngay bên trong bán kính `180 cm` của mỏ tinh thể `BP_TheitiResourceCluster` (hoặc đặt ngay giữa thảm rễ `BP_MyceliumSafePad`).
Hãy hiểu rõ hành vi cơ học của Engine tại thời điểm `0.00s` đó:
- Nếu cờ `Generate Overlap Events During Level Streaming / Spawn` đang bật, nhân vật vừa sinh ra tại `PlayerStart` đã cắt sẵn vào lòng quả cầu nên **`BeginOverlap` sẽ nổ ngay lập tức ở khung hình đầu tiên trước cả khi người chơi kịp nhìn thấy viên tinh thể sáng màu xanh!**
- Ngược lại, trong một số trường hợp bật công tắc cảm biến trễ sau `BeginPlay`, nhân vật đứng sẵn bên trong chưa hề "cắt qua biên" nên phải bước ra rồi bước vào mới nổ!
-> **Quy tắc Thiết kế Màn chơi (*Level Design Rule*) sạch nhất cho Bài 047 & Bài 048:** Luôn đặt `PlayerStart` cách mép ngoài của các vùng cảm biến `Overlap` tối thiểu **`200 – 300 cm` (`2 – 3 mét`)**! Nhờ vậy, khi mở màn chơi lên, mắt người chơi được ngắm trọn vẹn viên tinh thể `Theiti` đang tỏa sáng xanh ngọc, rồi chính tay họ điều khiển nhân vật bước vào vùng để chứng kiến khoảnh khắc chuyển trạng thái rõ ràng!

---

### 14. Quyết Định Kiến Trúc Tinh Tế: Giữ Lại Xác Đá Xám `MI_Theiti_Dormant` Hay Gọi `Destroy Actor` Xóa Biến Mất Ngay Lập Tức?

Nhiều bài hướng dẫn ăn xổi trên mạng hay xúi người mới: *"Nhặt vật phẩm bằng Overlap xong thì nối luôn nút `Destroy Actor` cho cục đó biến mất khỏi màn hình!"*
Trong thế giới **Prototype of Devourer** (và trong kiến trúc kỹ thuật an toàn), phương án **Đổi sang chất liệu đá xám `MI_Theiti_Dormant` + Khóa cờ `bIsHarvested = true`** ưu việt hơn hẳn việc gọi `Destroy Actor` vội vàng vì **3 lý do sâu sắc**:

1. **Kể chuyện qua môi trường (*Environmental Storytelling*):** Một mỏ `Theiti` bị rút cạn linh hồn để lại cái vỏ đá xám lạnh lẽo trơ trọi giữa hầm tối giúp người chơi nhìn từ xa biết ngay *"Khu vực này mình đã quét sạch tài nguyên rồi!"*, thay vì một khoảng đất trống trơn không để lại dấu tích gì.
2. **Tránh phản ứng dây chuyền `EndOverlap` bất ngờ:** Ngay khoảnh khắc anh gọi `Destroy Actor` bên trong luồng `BeginOverlap`, vật thể bị xé khỏi không gian vật lý làm Engine **bắn ngược ngay một sự kiện `EndOverlap` tức thời** ngay giữa lúc hàm chưa chạy xong — nếu ở `EndOverlap` có nối logic phụ không cẩn thận sẽ rất dễ gây lỗi đệ quy hoặc truy cập đối tượng đang hủy (`PendingKill / Garbage`)!
3. **Dễ dàng kiểm chứng quy tắc nhiều lượt ra/vào ở Bài 047:** Vì khối đá xám và vòng cầu vẫn còn đó (hoặc anh có thể chủ động tắt riêng vòng cảm biến bằng `Set Collision Enabled -> No Collision` sau khi đã kiểm xong), anh dễ dàng lái nhân vật chạy ra rồi chạy vào lại lần 2, lần 3 để tận mắt xác minh hệ thống từ chối cộng điểm lặp chuẩn xác `100%`!

---

### 15. Thiết Kế Thông Báo Kiểm Thử Màn Hình (`Print String`) Rõ Như Nhật Ký Hộp Đen

Khi thử đi vào/ra 3–4 lần liên tiếp, nếu dòng `Print String` chỉ in cụt lủn một chữ `"Overlap!"` màu xanh giống hệt nhau, mắt anh sẽ không phân biệt được dòng nào là của lần vào mới, dòng nào là chữ cũ chưa kịp tắt trên màn hình!
Hãy áp dụng thói quen ghi Log chuẩn mực từ **Bài 023**:
- **Khi thu hoạch thành công (Lần 1):** In màu **Xanh Ngọc**, kèm tên mỏ + số điểm vừa cộng + tổng ví hiện tại:
  `"[HARVESTED] " + GetDisplayName(Self) + " | +5 Shards | Wallet=" + Wallet`
- **Khi bước vào mỏ đã cạn (Lần 2, Lần 3):** In màu **Vàng Cam**, ghi rõ `+0`:
  `"[DEPLETED] " + GetDisplayName(Self) + " | +0 (Already Harvested) | Wallet=" + Wallet`
- **Khi rời khỏi vùng (`EndOverlap` của Player):** In màu **Trắng Xám**:
  `"[EXIT ZONE] Player left " + GetDisplayName(Self)`

---

### 16. Bảng Cấp Cứu Nhanh `5` Sự Cố Sự Kiện `Overlap` Thường Gặp Nhất

| Triệu chứng gặp phải khi chạy `Play` | Thủ phạm cơ học thật sự | Thao tác sửa chuẩn trong `15` giây |
| :--- | :--- | :--- |
| **1. Đã nối `OnComponentBeginOverlap` đầy đủ, nhưng nhân vật chạy xuyên qua vòng cầu không có bất kỳ phản ứng nào!** | Quên tích **`[x] Generate Overlap Events`** trên vòng cầu (hoặc trên nhân vật), hoặc để nhầm `Collision Presets = NoCollision`! | Chọn `HarvestZoneSphere` -> bảng `Details -> Collision`: tích bật `[x] Generate Overlap Events` và chọn `OverlapAllDynamic`! |
| **2. Nhân vật chạy tới mép vòng cầu `180 cm` thì bị... bật ngược ra như đụng tường kính, không bước vào lấy tinh thể được!** | Đặt nhầm `Collision Presets` của vòng cầu `HarvestZoneSphere` thành **`BlockAll`** thay vì `OverlapAllDynamic`! | Chỉ nhánh lõi đá nhỏ ở tâm mới để `BlockAll` (hoặc `NoCollision`); vòng cầu cảm biến rộng bên ngoài **bắt buộc để `OverlapAllDynamic`**! |
| **3. Vừa bấm `Play` được `0.1` giây ở đầu phòng, tất cả các mỏ tinh thể cuối phòng đã tự tắt đèn sang đá xám!** | Không lọc `Other Actor == Get Player Pawn (0)`, làm đáy vòng cầu chạm **mặt sàn `Floor_Main`** tự kích hoạt luôn lúc tải map! | Chèn ngay cổng **`Branch (Other Actor == Get Player Pawn (0))`** đứng chắn đầu tiên sau chân trắng của sự kiện Overlap! |
| **4. Đi ra rồi đi vào lại mỏ đá xám đã tắt đèn, thấy điểm số vẫn tiếp tục cộng thêm `+5, +10, +15` không ngừng!** | Đã đổi `Material` sang đá xám nhưng **quên biến cờ trạng thái `bIsHarvested`** (hoặc quên nối nút `Set bIsHarvested = true`)! | Thêm biến `bIsHarvested` (`Boolean = false`), kiểm tra `NOT bIsHarvested` ở cổng vào và gán `Set bIsHarvested = true` ngay đầu nhánh `True`! |
| **5. Đang đứng yên trong thảm rễ an toàn `BP_MyceliumSafePad`, một vật lạ bay ngang ra khỏi vòng cầu làm thảm rễ tắt phụt đèn!** | Ở sự kiện cửa ra **`OnComponentEndOverlap`** quên đặt cổng kiểm tra `Other Actor == Get Player Pawn (0)`! | Bổ sung cổng `Branch (Other Actor == Get Player Pawn (0))` đối xứng cho cả `EndOverlap`! |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> Anh đặt một hòm sắt vật lý `Cube_Crate` (bật *Simulate Physics* và bật *Generate Overlap Events*) rơi tự do từ trên trần hầm xuyên thẳng qua vòng cầu `HarvestZoneSphere` của mỏ tinh thể `BP_TheitiResourceCluster` đã được trang bị cổng lọc `Branch (Other Actor == Get Player Pawn (0))`.
> Hỏi: Khi chiếc hòm sắt rơi xuyên vào và thoát ra khỏi vòng cầu, sự kiện `OnComponentBeginOverlap` của vòng cầu **có được Engine gọi không**, và **màu sắc/trữ lượng của mỏ tinh thể có bị thay đổi không**? Giải thích rõ hai tầng này!
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> 1. **Ở tầng Vật lý Engine:** Vì cả hòm sắt lẫn vòng cầu đều bật `Generate Overlap Events` và cho phép `Overlap`, nên Node đỏ **`OnComponentBeginOverlap` CÓ ĐƯỢC KÍCH HOẠT** với `Other Actor = Cube_Crate`!
> 2. **Ở tầng Cổng Luật Blueprint:** Ngay ở trạm đầu tiên `Branch (Other Actor == Get Player Pawn (0))`, phép so sánh `Cube_Crate == PlayerPawn` trả về **`false`**, chặn đứng dòng điện trắng tại cửa ngõ -> **Màu sắc phát quang `MI_Theiti_Active` và trữ lượng của mỏ giữ nguyên vẹn `100%` không kích hoạt sai!**
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB — THỰC HÀNH SỰ KIỆN `OVERLAP` TRÊN UNREAL EDITOR & CÔNG CỤ C++20 KIỂM CHỨNG ĐA LƯỢT (`16/16 PASS`)

### 17. Lab 01 (Thực Hành Cầm Tay Chỉ Việc Trên Máy Windows Unreal Editor): Nối Sự Kiện `Overlap` Đổi Màu & Cộng Điểm Một Lần, Thử Vật Thể Lạ Và Kiểm Định `3` Lượt Vào/Ra Liên Tiếp

Mở project **`DevourerSandbox`** (màn chơi `Lvl_DevourerShelter_01`) và thực hiện tuần tự **7 bước thực chiến** sau:

1. **Bước 1 — Kiểm tra Cấu hình Bắt tay Vật lý trên `BP_TheitiResourceCluster`:**
   - Mở `BP_TheitiResourceCluster` (đã tạo từ Bài 044–045 gồm `SceneRoot`, `CrystalVisualMesh` mặc áo `MI_Theiti_Active`, và `HarvestZoneSphere` bán kính `180.0`).
   - Click chọn **`HarvestZoneSphere`**, nhìn bảng `Details -> Collision`:
     - Xác nhận **`[x] Generate Overlap Events`** đang tích bật!
     - Xác nhận `Collision Presets` là **`OverlapAllDynamic`**.
     - Bỏ tích `[ ] Hidden in Game` để nhìn rõ vòng ranh giới `180 cm` ngoài sàn hầm.
2. **Bước 2 — Tạo Biến Khóa Trạng Thái & Biến Đếm Thử Nghiệm:**
   - Trong bảng `My Blueprint -> Variables`, tạo:
     - `bIsHarvested` (`Boolean`, mặc định `[ ] false`, nhắm con mắt).
     - `ShardRewardAmount` (`Integer`, mặc định `5`, mở con mắt 👁️).
   - *(Để theo dõi tổng ví mảnh `Theiti` cộng dồn ngay trên nhân vật hoặc trong mỏ)*: Nếu thử trên 1 mỏ, có thể tạo biến `DemoWallet` (`Integer = 0`); hoặc hay hơn nữa là mở `BP_TopDownCharacter` (nhân vật mẫu) thêm 1 biến `CollectedTheitiWallet` (`Integer = 0`) để khi đặt `3` mỏ khác nhau trong hầm, nhặt cả 3 mỏ thấy ví tăng `0 -> 5 -> 10 -> 15` cực đã!
3. **Bước 3 — Bắt Đích Danh Sự Kiện Trên `HarvestZoneSphere`:**
   - Chọn **`HarvestZoneSphere`** trong cây `Components` -> cuộn xuống cuối bảng `Details -> Events` -> bấm nút xanh lá **`[ + ]`** cạnh **`On Component Begin Overlap`** và **`[ + ]`** cạnh **`On Component End Overlap`**.
4. **Bước 4 — Nối Hàng Rào Cổng Lọc & Đổi `Material` (Đúng sơ đồ Mục 09):**
   - Trên **`On Component Begin Overlap (HarvestZoneSphere)`**:
     - Kéo chân xanh `Other Actor` so sánh **`Equal (==)`** với **`Get Player Pawn (Player Index = 0)`** -> nối vào **`Branch` số 1** (Cổng Danh Tính!).
     - Từ chân `True` của `Branch` số 1, nối vào **`Branch` số 2** kiểm tra điều kiện **`NOT bIsHarvested`**:
       - **Nhánh `True` (Lần đầu thu hoạch hợp lệ):**
         1. **`Set bIsHarvested = [x] true`** (Khóa chốt ngay lập tức!).
         2. Cộng `+ ShardRewardAmount` vào ví điểm.
         3. Kéo `CrystalVisualMesh` ra gọi **`Set Material`** (`Element Index = 0`, `Material =` **`MI_Theiti_Dormant`**).
         4. Gọi `Print String` (màu xanh ngọc): `"[HARVESTED +5] Mo Theiti da thu hoach! Tong vi = ..."`
       - **Nhánh `False` (Người chơi quay lại mỏ đã cạn ở lần 2, lần 3):**
         - Gọi `Print String` (màu cam): `"[DEPLETED +0] Mo nay da can kiet! Tong vi giu nguyen!"`
   - Trên **`On Component End Overlap (HarvestZoneSphere)`**:
     - Nối **`Branch (Other Actor == Get Player Pawn (0))`** -> ở nhánh `True` nối `Print String` (màu xám): `"[EXIT] Player da roi vung mo."`
   - Bấm **`Compile (✅)`** và **`Save`**!
5. **Bước 5 — Dựng Thêm Một Thảm Rễ Đảo Chiều `BP_MyceliumSafePad` (Tùy chọn củng cố Mẫu Luật B — tốn 2 phút!):**
   - Tạo `BP_MyceliumSafePad` gồm một đĩa trụ mỏng `Cylinder` (`Scale = 3.0, 3.0, 0.05`, `NoCollision`, mặc áo `MI_Mycelium_Moss`) và một `SafeZoneSphere` (`Radius = 160`, `OverlapAllDynamic`) dưới `SceneRoot`.
   - Nối `BeginOverlap` (khi `Other Actor == Get Player Pawn (0)` -> đổi sang `MI_Theiti_Active` sáng rực) và `EndOverlap` (khi `Other Actor == Get Player Pawn (0)` -> trả về `MI_Mycelium_Moss` tím trầm)!
6. **Bước 6 — KIỂM THỬ CHỐNG KÍCH HOẠT NHẦM BỞI VẬT THỂ LẠ:**
   - Ngoài hầm `Lvl_DevourerShelter_01`, đảm bảo `PlayerStart` đứng cách mỏ `BP_TheitiResourceCluster` ít nhất `3 mét`.
   - Kéo một khối `Cube` thường đặt tên `DummyCrate_Test` thả treo lơ lửng ngay phía trên vòng cầu `HarvestZoneSphere` của mỏ tinh thể, tích bật `[x] Simulate Physics` và `[x] Generate Overlap Events` trên `DummyCrate_Test`!
   - Bấm **`Play (Alt + P)`**: Nhìn chiếc hòm `DummyCrate_Test` rơi cái rầm xuyên thẳng vào lòng vòng cầu `HarvestZoneSphere` và chạm mặt sàn `Floor_Main` — **viên tinh thể `Theiti` VẪN SÁNG XANH RỰC RỠ, ví vẫn bằng `0`, KHÔNG HỀ KÍCH HOẠT SAI!**
7. **Bước 7 — KIỂM THỬ NGHIỆM THU `3` LẦN ĐI VÀO / ĐI RA LIÊN TIẾP:**
   - Ngay trong lượt `Play` đó, lái nhân vật của anh thực hiện đủ 3 chu kỳ:
     - **Lần 1 đi vào rồi bước ra:** Vừa chạm vòng `180 cm`, viên tinh thể tắt phụt sang đá xám `MI_Theiti_Dormant`, màn hình báo `[HARVESTED +5]`, bước ra báo `[EXIT]`.
     - **Lần 2 đi vào lại rồi bước ra:** Màn hình báo cam `[DEPLETED +0]`, điểm số giữ nguyên `5`, đá vẫn xám!
     - **Lần 3 đi vào lại rồi bước ra:** Màn hình tiếp tục báo `[DEPLETED +0]`, điểm số vẫn chốt cứng ở `5`! *(Và nếu đi qua thảm rễ `BP_MyceliumSafePad` 3 lần thì thảm rễ Sáng -> Trầm -> Sáng -> Trầm -> Sáng -> Trầm chuẩn 100%!)*. Thoát `Play` (`Esc`) và bấm **`Ctrl + Shift + S` (`Save All`)**!

---

### 18. Lab 02 (Mã Nguồn C++20 Kiểm Chứng Thực Tế `16/16 PASS`): Bộ Công Cụ `Devourer Overlap Event & Multi-Pass Rule Verifier`

Bộ công cụ C++20 gồm **3 file** dưới đây mô hình hóa chặt chẽ cả hai máy trạng thái tương tác không gian mà anh vừa thiết kế:
- **`TheitiHarvestOverlapNode`** (hỗ trợ cả mỏ thu hoạch `1` lần lẫn biến thể mỏ nhiều trữ lượng `N` lần như `CA-09`): Kiểm tra bắt tay hai chiều (`CA-04`, `CA-05`, `CA-16`), chặn `nullptr`/tự chạm/`Floor_Main`/`Invader`/thùng vật lý (`CA-01..CA-03`), chặn lỗi bộ phận phụ trên cùng người chơi kích hoạt kép khi đang đứng trong vùng (`CA-07`), và bảo toàn bất biến qua 3 lượt vào/ra liên tiếp (`CA-06`, `CA-08`).
- **`MyceliumSafeZoneOverlapPad`**: Chứng minh quy tắc lọc đối xứng ở `OnEndOverlap` để khi kẻ địch `Invader` hay thùng hàng rời khỏi vùng cảm biến tuyệt đối không làm tắt nhầm ánh sáng an toàn của người chơi đang đứng bên trong (`CA-10..CA-15`)!

#### File 1/3: `ue_overlap_interaction_verifier.h`

```cpp
#ifndef POA47_UE_OVERLAP_INTERACTION_VERIFIER_H
#define POA47_UE_OVERLAP_INTERACTION_VERIFIER_H

#include <string>

namespace devourer::ue_overlap {

enum class ActorKind {
    StaticWorldGeometry, // Floor_Main, Wall_North
    DuplioPlayerPawn,    // Valid controllable spore warrior!
    InvaderEnemy,        // Hostile patrol unit (must NOT harvest player's Theiti!)
    FloatingDebrisProp   // Physics crate/rock rolling by
};

enum class SensorCollisionMode {
    NoCollision,
    BlockAll,
    OverlapAllDynamic
};

struct OverlappingActorContext {
    int uniqueActorId{0};
    std::string actorName{};
    ActorKind kind{ActorKind::StaticWorldGeometry};
    std::string touchingComponentName{"RootComp"};
    bool componentGeneratesOverlapEvents{true};
};

enum class OverlapEventOutcome {
    IgnoredHandshakeDisabled,
    RejectedNullOrSelf,
    RejectedIrrelevantActor,
    RejectedAlreadyDepleted,
    RejectedDuplicateSubcomponentWhileInside,
    IgnoredEndOverlapForNonOccupant,
    AcceptedOneTimeHarvest,
    AcceptedSafeZoneEntered,
    AcceptedSafeZoneExited
};

// Pattern A: One-Time (or N-Charge) Harvestable Theiti Node
// Changes Material from MI_Theiti_Active -> MI_Theiti_Dormant once depleted!
class TheitiHarvestOverlapNode {
public:
    TheitiHarvestOverlapNode(
        int selfActorId,
        int maxHarvestUses,
        int shardsPerHarvest);

    void SetSensorHandshake(bool generateOverlaps, SensorCollisionMode mode) {
        sensorGeneratesOverlapEvents_ = generateOverlaps;
        sensorMode_ = mode;
    }

    OverlapEventOutcome OnBeginOverlap(
        const OverlappingActorContext* other,
        int& playerShardWalletInOut);

    OverlapEventOutcome OnEndOverlap(const OverlappingActorContext* other);

    int RemainingUses() const { return remainingUses_; }
    bool IsDepleted() const { return remainingUses_ <= 0; }
    const std::string& CurrentMaterialName() const { return currentMaterial_; }
    int ValidHarvestTriggerCount() const { return validHarvestTriggerCount_; }

private:
    bool CanFireOverlapHandshake(const OverlappingActorContext& other) const;

    int selfActorId_{0};
    int remainingUses_{1};
    int shardsPerHarvest_{1};
    bool sensorGeneratesOverlapEvents_{true};
    SensorCollisionMode sensorMode_{SensorCollisionMode::OverlapAllDynamic};

    bool playerCurrentlyOverlapping_{false};
    int activeOccupantActorId_{-1};
    std::string activeOccupantComponent_{};

    int validHarvestTriggerCount_{0};
    std::string currentMaterial_{"MI_Theiti_Active"};
};

// Pattern B: Reversible Mycelium Safe Zone Pad
// Lights up MI_Mycelium_ActiveGlow on valid Player entry, reverts to MI_Mycelium_IdleMoss on valid exit!
class MyceliumSafeZoneOverlapPad {
public:
    explicit MyceliumSafeZoneOverlapPad(int selfActorId);

    OverlapEventOutcome OnBeginOverlap(const OverlappingActorContext* other);
    OverlapEventOutcome OnEndOverlap(const OverlappingActorContext* other);

    bool IsSafeZoneActive() const { return isPlayerInside_; }
    int SuccessfulEntryCount() const { return entryCount_; }
    int SuccessfulExitCount() const { return exitCount_; }
    const std::string& CurrentMaterialName() const { return currentMaterial_; }

private:
    int selfActorId_{0};
    bool isPlayerInside_{false};
    int occupantActorId_{-1};
    std::string occupantPrimaryComponent_{};
    int entryCount_{0};
    int exitCount_{0};
    std::string currentMaterial_{"MI_Mycelium_IdleMoss"};
};

} // namespace devourer::ue_overlap

#endif // POA47_UE_OVERLAP_INTERACTION_VERIFIER_H
```

#### File 2/3: `ue_overlap_interaction_verifier.cpp`

```cpp
#include "ue_overlap_interaction_verifier.h"

#include <algorithm>

namespace devourer::ue_overlap {

TheitiHarvestOverlapNode::TheitiHarvestOverlapNode(
    int selfActorId,
    int maxHarvestUses,
    int shardsPerHarvest)
    : selfActorId_{selfActorId},
      remainingUses_{std::max(1, maxHarvestUses)},
      shardsPerHarvest_{std::max(1, shardsPerHarvest)} {}

bool TheitiHarvestOverlapNode::CanFireOverlapHandshake(
    const OverlappingActorContext& other) const {
    if (!sensorGeneratesOverlapEvents_ ||
        !other.componentGeneratesOverlapEvents) {
        return false;
    }
    return sensorMode_ == SensorCollisionMode::OverlapAllDynamic;
}

OverlapEventOutcome TheitiHarvestOverlapNode::OnBeginOverlap(
    const OverlappingActorContext* other,
    int& playerShardWalletInOut) {
    if (other == nullptr || other->uniqueActorId == selfActorId_) {
        return OverlapEventOutcome::RejectedNullOrSelf;
    }

    if (!CanFireOverlapHandshake(*other)) {
        return OverlapEventOutcome::IgnoredHandshakeDisabled;
    }

    // Gate 1: Identity check — ONLY DuplioPlayerPawn is eligible!
    if (other->kind != ActorKind::DuplioPlayerPawn) {
        return OverlapEventOutcome::RejectedIrrelevantActor;
    }

    // Guard against multi-component double-trigger while same player is already inside!
    if (playerCurrentlyOverlapping_ &&
        other->uniqueActorId == activeOccupantActorId_) {
        return OverlapEventOutcome::RejectedDuplicateSubcomponentWhileInside;
    }

    playerCurrentlyOverlapping_ = true;
    activeOccupantActorId_ = other->uniqueActorId;
    activeOccupantComponent_ = other->touchingComponentName;

    // Gate 2: State availability check — prevent double reward after depletion!
    if (remainingUses_ <= 0) {
        return OverlapEventOutcome::RejectedAlreadyDepleted;
    }

    --remainingUses_;
    ++validHarvestTriggerCount_;
    playerShardWalletInOut += shardsPerHarvest_;

    if (remainingUses_ <= 0) {
        currentMaterial_ = "MI_Theiti_Dormant";
    }
    return OverlapEventOutcome::AcceptedOneTimeHarvest;
}

OverlapEventOutcome TheitiHarvestOverlapNode::OnEndOverlap(
    const OverlappingActorContext* other) {
    if (other == nullptr || other->uniqueActorId == selfActorId_) {
        return OverlapEventOutcome::RejectedNullOrSelf;
    }
    if (!playerCurrentlyOverlapping_ ||
        other->uniqueActorId != activeOccupantActorId_ ||
        other->touchingComponentName != activeOccupantComponent_) {
        return OverlapEventOutcome::IgnoredEndOverlapForNonOccupant;
    }

    playerCurrentlyOverlapping_ = false;
    activeOccupantActorId_ = -1;
    activeOccupantComponent_.clear();
    return OverlapEventOutcome::AcceptedSafeZoneExited;
}

MyceliumSafeZoneOverlapPad::MyceliumSafeZoneOverlapPad(int selfActorId)
    : selfActorId_{selfActorId} {}

OverlapEventOutcome MyceliumSafeZoneOverlapPad::OnBeginOverlap(
    const OverlappingActorContext* other) {
    if (other == nullptr || other->uniqueActorId == selfActorId_) {
        return OverlapEventOutcome::RejectedNullOrSelf;
    }
    if (!other->componentGeneratesOverlapEvents) {
        return OverlapEventOutcome::IgnoredHandshakeDisabled;
    }
    if (other->kind != ActorKind::DuplioPlayerPawn) {
        return OverlapEventOutcome::RejectedIrrelevantActor;
    }
    if (isPlayerInside_ && other->uniqueActorId == occupantActorId_) {
        return OverlapEventOutcome::RejectedDuplicateSubcomponentWhileInside;
    }

    isPlayerInside_ = true;
    occupantActorId_ = other->uniqueActorId;
    occupantPrimaryComponent_ = other->touchingComponentName;
    ++entryCount_;
    currentMaterial_ = "MI_Mycelium_ActiveGlow";
    return OverlapEventOutcome::AcceptedSafeZoneEntered;
}

OverlapEventOutcome MyceliumSafeZoneOverlapPad::OnEndOverlap(
    const OverlappingActorContext* other) {
    if (other == nullptr || other->uniqueActorId == selfActorId_) {
        return OverlapEventOutcome::RejectedNullOrSelf;
    }
    // Critical EndOverlap Guard: An Invader or crate leaving the zone MUST NOT
    // turn off the Safe Zone while the Duplio player is still standing inside!
    if (!isPlayerInside_ ||
        other->kind != ActorKind::DuplioPlayerPawn ||
        other->uniqueActorId != occupantActorId_ ||
        other->touchingComponentName != occupantPrimaryComponent_) {
        return OverlapEventOutcome::IgnoredEndOverlapForNonOccupant;
    }

    isPlayerInside_ = false;
    occupantActorId_ = -1;
    occupantPrimaryComponent_.clear();
    ++exitCount_;
    currentMaterial_ = "MI_Mycelium_IdleMoss";
    return OverlapEventOutcome::AcceptedSafeZoneExited;
}

} // namespace devourer::ue_overlap
```

#### File 3/3: `ue_overlap_interaction_main.cpp`

```cpp
#include "ue_overlap_interaction_verifier.h"

#include <iostream>
#include <string>

namespace {

using devourer::ue_overlap::ActorKind;
using devourer::ue_overlap::MyceliumSafeZoneOverlapPad;
using devourer::ue_overlap::OverlapEventOutcome;
using devourer::ue_overlap::OverlappingActorContext;
using devourer::ue_overlap::SensorCollisionMode;
using devourer::ue_overlap::TheitiHarvestOverlapNode;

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
    std::cout << "=== POA47 LAB 02: DEVOURER OVERLAP EVENT & MULTI-PASS RULE VERIFIER ===\n";
    TestSuite suite{};

    const OverlappingActorContext floorGeometry{
        10, "Floor_Main", ActorKind::StaticWorldGeometry, "StaticMeshComp0", true};
    const OverlappingActorContext invaderPatrol{
        20, "BP_Invader_Scout_01", ActorKind::InvaderEnemy, "CapsuleComp", true};
    const OverlappingActorContext rollingCrate{
        30, "SupplyCrate_Physics", ActorKind::FloatingDebrisProp, "BoxComp", true};
    const OverlappingActorContext duplioPlayerCapsule{
        99, "BP_Duplio_Player", ActorKind::DuplioPlayerPawn, "CapsuleComponent", true};
    const OverlappingActorContext duplioPlayerClawSensor{
        99, "BP_Duplio_Player", ActorKind::DuplioPlayerPawn, "SporeClawSphere", true};

    // 1-3. Unrelated objects (Floor at startup, Invader enemy, Physics crate) MUST NOT trigger harvest!
    TheitiHarvestOverlapNode oneShotTheitiNode{500, 1, 5}; // 1 use, +5 Theiti shards
    int playerWallet{0};

    suite.Expect(
        oneShotTheitiNode.OnBeginOverlap(&floorGeometry, playerWallet) ==
                OverlapEventOutcome::RejectedIrrelevantActor &&
            playerWallet == 0 &&
            !oneShotTheitiNode.IsDepleted() &&
            oneShotTheitiNode.CurrentMaterialName() == "MI_Theiti_Active",
        "CA-01",
        "Startup overlap with Floor_Main is rejected; node stays MI_Theiti_Active and wallet=0");

    suite.Expect(
        oneShotTheitiNode.OnBeginOverlap(&invaderPatrol, playerWallet) ==
                OverlapEventOutcome::RejectedIrrelevantActor &&
            oneShotTheitiNode.OnBeginOverlap(&rollingCrate, playerWallet) ==
                OverlapEventOutcome::RejectedIrrelevantActor &&
            playerWallet == 0 &&
            !oneShotTheitiNode.IsDepleted(),
        "CA-02",
        "Invader patrol and rolling physics crate never trigger false Theiti harvest");

    // 4. Nullptr and Self-overlap guard
    const OverlappingActorContext selfContext{
        500, "BP_TheitiNode_Self", ActorKind::DuplioPlayerPawn, "VisualMesh", true};
    suite.Expect(
        oneShotTheitiNode.OnBeginOverlap(nullptr, playerWallet) ==
                OverlapEventOutcome::RejectedNullOrSelf &&
            oneShotTheitiNode.OnBeginOverlap(&selfContext, playerWallet) ==
                OverlapEventOutcome::RejectedNullOrSelf &&
            playerWallet == 0,
        "CA-03",
        "Blocks nullptr and accidental self-component overlap safely");

    // 5-6. Two-way Overlap Handshake requirement (Generate Overlap Events & OverlapAllDynamic)
    oneShotTheitiNode.SetSensorHandshake(false, SensorCollisionMode::OverlapAllDynamic);
    suite.Expect(
        oneShotTheitiNode.OnBeginOverlap(&duplioPlayerCapsule, playerWallet) ==
                OverlapEventOutcome::IgnoredHandshakeDisabled &&
            playerWallet == 0,
        "CA-04",
        "Demonstrates silent failure when Generate Overlap Events is unchecked on sensor!");

    oneShotTheitiNode.SetSensorHandshake(true, SensorCollisionMode::NoCollision);
    suite.Expect(
        oneShotTheitiNode.OnBeginOverlap(&duplioPlayerCapsule, playerWallet) ==
                OverlapEventOutcome::IgnoredHandshakeDisabled &&
            playerWallet == 0,
        "CA-05",
        "Demonstrates silent failure when Collision Preset is NoCollision instead of Overlap!");

    // Restore valid handshake
    oneShotTheitiNode.SetSensorHandshake(true, SensorCollisionMode::OverlapAllDynamic);

    // 7-10. CORE REQUIREMENT: 3 Enter/Exit Passes on One-Time Harvest Node!
    // Pass 1 Enter: Harvests +5 shards once, switches Material to MI_Theiti_Dormant!
    const OverlapEventOutcome pass1Enter{
        oneShotTheitiNode.OnBeginOverlap(&duplioPlayerCapsule, playerWallet)};
    suite.Expect(
        pass1Enter == OverlapEventOutcome::AcceptedOneTimeHarvest &&
            playerWallet == 5 &&
            oneShotTheitiNode.IsDepleted() &&
            oneShotTheitiNode.CurrentMaterialName() == "MI_Theiti_Dormant" &&
            oneShotTheitiNode.ValidHarvestTriggerCount() == 1,
        "CA-06",
        "Pass 1 Enter: Player harvests +5 Theiti shards and Material switches to MI_Theiti_Dormant");

    // Sub-component trap while still inside on Pass 1 (player's claw sphere also touches!)
    const OverlapEventOutcome duplicateSubcomp{
        oneShotTheitiNode.OnBeginOverlap(&duplioPlayerClawSensor, playerWallet)};
    suite.Expect(
        duplicateSubcomp == OverlapEventOutcome::RejectedDuplicateSubcomponentWhileInside &&
            playerWallet == 5,
        "CA-07",
        "Blocks secondary component on same Player from double-firing while already inside zone");

    // Pass 1 Exit -> Pass 2 Enter -> Pass 2 Exit -> Pass 3 Enter -> Pass 3 Exit
    oneShotTheitiNode.OnEndOverlap(&duplioPlayerCapsule);
    const OverlapEventOutcome pass2Enter{
        oneShotTheitiNode.OnBeginOverlap(&duplioPlayerCapsule, playerWallet)};
    oneShotTheitiNode.OnEndOverlap(&duplioPlayerCapsule);
    const OverlapEventOutcome pass3Enter{
        oneShotTheitiNode.OnBeginOverlap(&duplioPlayerCapsule, playerWallet)};
    oneShotTheitiNode.OnEndOverlap(&duplioPlayerCapsule);

    suite.Expect(
        pass2Enter == OverlapEventOutcome::RejectedAlreadyDepleted &&
            pass3Enter == OverlapEventOutcome::RejectedAlreadyDepleted &&
            playerWallet == 5 &&
            oneShotTheitiNode.ValidHarvestTriggerCount() == 1 &&
            oneShotTheitiNode.CurrentMaterialName() == "MI_Theiti_Dormant",
        "CA-08",
        "Passes 2 & 3 Enter/Exit: Depleted lock holds firm; wallet stays 5 (zero double-reward!)");

    // 11. Multi-charge variant (2-charge node): Pass 1 (+3), Pass 2 (+3 & Dormant), Pass 3 (0)!
    TheitiHarvestOverlapNode twoChargeNode{501, 2, 3};
    int twoChargeWallet{0};
    twoChargeNode.OnBeginOverlap(&duplioPlayerCapsule, twoChargeWallet);
    twoChargeNode.OnEndOverlap(&duplioPlayerCapsule);
    const bool stillActiveAfterFirst{
        !twoChargeNode.IsDepleted() &&
        twoChargeNode.CurrentMaterialName() == "MI_Theiti_Active"};

    twoChargeNode.OnBeginOverlap(&duplioPlayerCapsule, twoChargeWallet);
    twoChargeNode.OnEndOverlap(&duplioPlayerCapsule);
    const bool dormantAfterSecond{
        twoChargeNode.IsDepleted() &&
        twoChargeNode.CurrentMaterialName() == "MI_Theiti_Dormant"};

    const OverlapEventOutcome thirdTryOnTwoCharge{
        twoChargeNode.OnBeginOverlap(&duplioPlayerCapsule, twoChargeWallet)};
    suite.Expect(
        stillActiveAfterFirst &&
            dormantAfterSecond &&
            thirdTryOnTwoCharge == OverlapEventOutcome::RejectedAlreadyDepleted &&
            twoChargeWallet == 6,
        "CA-09",
        "2-Charge variant grants +3 on Pass 1, +3 & turns Dormant on Pass 2, and rejects Pass 3");

    // 12-16. Pattern B: Reversible Mycelium Safe Zone across 3 Enter/Exit cycles + Foreign Exit Trap!
    MyceliumSafeZoneOverlapPad safePad{700};
    suite.Expect(
        !safePad.IsSafeZoneActive() &&
            safePad.CurrentMaterialName() == "MI_Mycelium_IdleMoss",
        "CA-10",
        "Mycelium Safe Pad starts inactive with MI_Mycelium_IdleMoss material");

    // Foreign actor entering idle pad does nothing
    suite.Expect(
        safePad.OnBeginOverlap(&invaderPatrol) ==
                OverlapEventOutcome::RejectedIrrelevantActor &&
            !safePad.IsSafeZoneActive(),
        "CA-11",
        "Invader stepping onto Mycelium Safe Pad never activates player's bio-safe glow");

    // Cycle 1: Player enters -> ActiveGlow!
    suite.Expect(
        safePad.OnBeginOverlap(&duplioPlayerCapsule) ==
                OverlapEventOutcome::AcceptedSafeZoneEntered &&
            safePad.IsSafeZoneActive() &&
            safePad.CurrentMaterialName() == "MI_Mycelium_ActiveGlow",
        "CA-12",
        "Cycle 1 Enter: Player activates Safe Pad and switches Material to MI_Mycelium_ActiveGlow");

    // CRITICAL TRAP TEST: While Player is standing inside, an Invader or Crate exits the sphere!
    // Must NOT turn off the Safe Pad while Player is still inside!
    suite.Expect(
        safePad.OnEndOverlap(&invaderPatrol) ==
                OverlapEventOutcome::IgnoredEndOverlapForNonOccupant &&
            safePad.OnEndOverlap(&rollingCrate) ==
                OverlapEventOutcome::IgnoredEndOverlapForNonOccupant &&
            safePad.OnEndOverlap(&duplioPlayerClawSensor) ==
                OverlapEventOutcome::IgnoredEndOverlapForNonOccupant &&
            safePad.IsSafeZoneActive() &&
            safePad.CurrentMaterialName() == "MI_Mycelium_ActiveGlow",
        "CA-13",
        "EndOverlap guard: Invader/Crate/Subcomponent leaving does NOT shut off active Safe Pad!");

    // Cycle 1 Exit -> IdleMoss!
    suite.Expect(
        safePad.OnEndOverlap(&duplioPlayerCapsule) ==
                OverlapEventOutcome::AcceptedSafeZoneExited &&
            !safePad.IsSafeZoneActive() &&
            safePad.CurrentMaterialName() == "MI_Mycelium_IdleMoss",
        "CA-14",
        "Cycle 1 Exit: Player's primary Capsule exiting cleanly reverts Safe Pad to MI_Mycelium_IdleMoss");

    // Cycles 2 and 3 Enter & Exit cleanly
    safePad.OnBeginOverlap(&duplioPlayerCapsule);
    safePad.OnEndOverlap(&duplioPlayerCapsule);
    safePad.OnBeginOverlap(&duplioPlayerCapsule);
    const bool activeDuringCycle3{safePad.IsSafeZoneActive()};
    safePad.OnEndOverlap(&duplioPlayerCapsule);

    suite.Expect(
        activeDuringCycle3 &&
            !safePad.IsSafeZoneActive() &&
            safePad.SuccessfulEntryCount() == 3 &&
            safePad.SuccessfulExitCount() == 3,
        "CA-15",
        "Three complete Enter/Exit cycles on Reversible Safe Pad record 3 entries and 3 exits cleanly");

    // Player component with GenerateOverlapEvents=false cannot trigger Safe Pad
    OverlappingActorContext disabledOverlapPlayer{duplioPlayerCapsule};
    disabledOverlapPlayer.componentGeneratesOverlapEvents = false;
    suite.Expect(
        safePad.OnBeginOverlap(&disabledOverlapPlayer) ==
                OverlapEventOutcome::IgnoredHandshakeDisabled &&
            !safePad.IsSafeZoneActive(),
        "CA-16",
        "Rejects overlap if Player Capsule itself has GenerateOverlapEvents unchecked");

    std::cout << "-----------------------------------------------------------------------\n";
    std::cout << "SUMMARY: " << suite.passed << "/" << suite.total << " CHECKS PASSED\n";
    return (suite.passed == suite.total) ? 0 : 1;
}
```

---

### 19. Biên Dịch, Chạy Kiểm Chứng `16/16 PASS` (Debug / Release `-O2` / ASan+UBSan+LSan) & Log Đầu Ra Thực Tế

- **Lệnh biên dịch trên Windows (Developer Command Prompt for VS 2022):**
  ```text
  cl /std:c++20 /W4 /WX /EHsc ue_overlap_interaction_verifier.cpp ue_overlap_interaction_main.cpp /Fe:poa47_overlap.exe
  poa47_overlap.exe
  ```
- **Lệnh biên dịch & kiểm định 3 chế độ đã chạy thực nghiệm trên máy chủ GCC 13.3:**
  ```text
  g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -O0 -D_GLIBCXX_ASSERTIONS ue_overlap_interaction_verifier.cpp ue_overlap_interaction_main.cpp -o poa47_debug && ./poa47_debug
  g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 ue_overlap_interaction_verifier.cpp ue_overlap_interaction_main.cpp -o poa47_release && ./poa47_release
  g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer ue_overlap_interaction_verifier.cpp ue_overlap_interaction_main.cpp -o poa47_asan && ./poa47_asan
  ```
- **Kết quả xuất ra thực tế (`16/16 PASS`, `0` cảnh báo, `0` lỗi bộ nhớ):**
  ```text
  === POA47 LAB 02: DEVOURER OVERLAP EVENT & MULTI-PASS RULE VERIFIER ===
  [PASS] CA-01 - Startup overlap with Floor_Main is rejected; node stays MI_Theiti_Active and wallet=0
  [PASS] CA-02 - Invader patrol and rolling physics crate never trigger false Theiti harvest
  [PASS] CA-03 - Blocks nullptr and accidental self-component overlap safely
  [PASS] CA-04 - Demonstrates silent failure when Generate Overlap Events is unchecked on sensor!
  [PASS] CA-05 - Demonstrates silent failure when Collision Preset is NoCollision instead of Overlap!
  [PASS] CA-06 - Pass 1 Enter: Player harvests +5 Theiti shards and Material switches to MI_Theiti_Dormant
  [PASS] CA-07 - Blocks secondary component on same Player from double-firing while already inside zone
  [PASS] CA-08 - Passes 2 & 3 Enter/Exit: Depleted lock holds firm; wallet stays 5 (zero double-reward!)
  [PASS] CA-09 - 2-Charge variant grants +3 on Pass 1, +3 & turns Dormant on Pass 2, and rejects Pass 3
  [PASS] CA-10 - Mycelium Safe Pad starts inactive with MI_Mycelium_IdleMoss material
  [PASS] CA-11 - Invader stepping onto Mycelium Safe Pad never activates player's bio-safe glow
  [PASS] CA-12 - Cycle 1 Enter: Player activates Safe Pad and switches Material to MI_Mycelium_ActiveGlow
  [PASS] CA-13 - EndOverlap guard: Invader/Crate/Subcomponent leaving does NOT shut off active Safe Pad!
  [PASS] CA-14 - Cycle 1 Exit: Player's primary Capsule exiting cleanly reverts Safe Pad to MI_Mycelium_IdleMoss
  [PASS] CA-15 - Three complete Enter/Exit cycles on Reversible Safe Pad record 3 entries and 3 exits cleanly
  [PASS] CA-16 - Rejects overlap if Player Capsule itself has GenerateOverlapEvents unchecked
  -----------------------------------------------------------------------
  SUMMARY: 16/16 CHECKS PASSED
  ```

---

### 20. Bài Tự Kiểm 60 Giây Trước Khi Ghép Sản Phẩm Thành Tựu 6

Sau khi hoàn tất Lab 01 trên máy Windows, anh tự kiểm nhanh 3 điểm mấu chốt sau:
1. Nhìn vào đồ thị `BP_TheitiResourceCluster`, nếu anh đặt thêm **3 mỏ tinh thể** giống nhau ra 3 góc hầm `Lvl_DevourerShelter_01`: khi anh bước vào mỏ số 1, có phải **chỉ riêng mỏ số 1** tắt sang đá xám `MI_Theiti_Dormant` còn mỏ số 2 và số 3 vẫn sáng xanh chờ anh tới nhặt không? *(Đúng 100%, nhờ mỗi `Blueprint Instance` giữ biến `bIsHarvested` độc lập trong RAM — Bài 042 & 043!)*.
2. Nếu chiếc hộp `DummyCrate_Test` rơi đè lên mỏ số 2 trước khi anh chạy tới, mỏ số 2 có bị mất điểm không? *(Không hề, nhờ Cổng 1 `Other Actor == Get Player Pawn (0)`!)*.
3. Khi anh đi ra đi vào mỏ số 1 đủ `3` lần, con số tổng mảnh `Theiti` của mỏ số 1 chỉ cộng đúng `1` lần duy nhất chứ? *(Chuẩn xác `100%`!)*.

---

# CHẶNG 6 — PHẦN VI & VII. QUY TRÌNH PHỐI HỢP CÙNG AI THIẾT KẾ LUẬT `OVERLAP`, 8 BÀI TẬP THỰC CHIẾN & CHECKLIST NGHIỆM THU

### 21. Quy Trình Phối Hợp Cùng AI Ở Bài 047 (Bắt AI Khai Báo Rõ `"Ai Được Kích Hoạt"` & `"Điều Gì Xảy Ra Ở Lần Vào Thứ 2, Thứ 3"` Trước Khi Vẽ Node!)

Hầu hết lỗi cộng điểm lặp hay lỗi tắt nhầm đèn vùng an toàn khi làm cùng AI đều do người giao việc chỉ nói mỗi trường hợp màu hồng *"Chạm vào thì cộng điểm"*, bỏ quên các ca biên! Hãy khóa chặt đề bài cho AI bằng **Phiếu Đặc Tả Sự Kiện Không Gian 4 Câu Hỏi**:

#### Mẫu Prompt Chuẩn Giao AI Thiết Kế Đồ Thị `Overlap` Không Kẽ Hở
> *"Anh đang học Bài 047 (Tương tác bằng sự kiện Overlap) trên UE5 cho dự án `Prototype of Devourer`. Anh cần hướng dẫn nối Node trên thành phần `AlertConeBox` (`Box Collision`, `OverlapAllDynamic`) của tháp đèn pha thử nghiệm `BP_InvaderSpotlightZone`.*
> *Luật hợp lệ anh chốt (4 câu hỏi bắt buộc):*
> *1. Ai được kích hoạt? CHỈ `Other Actor == Get Player Pawn (0)` (sàn nhà, tường, các tháp khác chạm vào phải bỏ qua 100%).*
> *2. Khi bước VÀO (`OnComponentBeginOverlap`): Bật cờ `bIsAlarmActive = true`, tăng bộ đếm `DetectionCount + 1` (tối đa mỗi lần bước vào chỉ tính `+1`), đổi Material cây đèn sang `MI_Invader_AlertRed`.*
> *3. Khi bước RA (`OnComponentEndOverlap`): CHỈ tắt `bIsAlarmActive = false` và đổi về `MI_Invader_IdleYellow` nếu kẻ bước ra đúng là `Get Player Pawn (0)`!*
> *4. Khi đi vào/ra 3 lần liên tiếp: Đèn phải Đỏ -> Vàng -> Đỏ -> Vàng -> Đỏ -> Vàng và `DetectionCount` tăng đúng `1 -> 2 -> 3`.*
> *Giới hạn phạm vi: Liệt kê bảng biến + luồng nối dây gọn dưới `12` Node cho `Begin/EndOverlap` kèm mã C++ tương đương để anh tự kiểm đường đi dữ liệu."*

---

### 22. Bài Tập Thực Chiến (8 Bài A – H Có Đáp Án Đối Chiếu) & Checklist Nghiệm Thu Bài 047

#### Bài A (Chẩn đoán 3 ca "Vùng cảm biến bị điếc" không nổ sự kiện `Overlap`)
Ba bạn học viên cùng dựng vòng cầu `HarvestZoneSphere` quanh mỏ `Theiti`, nối `OnComponentBeginOverlap -> Print String` và bấm `Compile` tích xanh đầy đủ, nhưng khi lái nhân vật chạy vào thì cả 3 máy đều không in ra chữ nào:
- **Máy bạn 1:** `HarvestZoneSphere` đang để `Collision Presets = OverlapAllDynamic`, nhưng ô `Generate Overlap Events` trên `HarvestZoneSphere` đang **bỏ trống `[ ]`**.
- **Máy bạn 2:** Ô `Generate Overlap Events` đã tích `[x]`, nhưng `Collision Presets` của `HarvestZoneSphere` đang để **`BlockAll`** (nhân vật đụng vỏ cầu bị chặn đứng ở mép ngoài).
- **Máy bạn 3:** `HarvestZoneSphere` cấu hình đúng hết, nhưng bạn ấy lại nối dây vào sự kiện `On Component Begin Overlap (CrystalVisualMesh)` của nhánh hình ảnh ở tâm vốn đang đặt **`NoCollision`**!

Giải thích ngắn gọn nguyên nhân cơ học và cách sửa cho từng máy!

<details>
<summary>👉 Bấm để xem lời giải Bài A</summary>

1. **Máy bạn 1:** Thiếu công tắc phát sự kiện (`Generate Overlap Events = false`) trên cảm biến -> Engine không bắn Event dù vật lý đi xuyên qua nhau. **Sửa:** Tích bật **`[x] Generate Overlap Events`** trên `HarvestZoneSphere`.
2. **Máy bạn 2:** Đặt `BlockAll` biến vòng cầu cảm biến thành bức tường đặc cản cứng viên nang nhân vật ngay từ mặt ngoài, hai thể tích không bao giờ chồng lấp (*overlap*) vào nhau được! **Sửa:** Đổi `Collision Presets` của `HarvestZoneSphere` sang **`OverlapAllDynamic`**.
3. **Máy bạn 3:** Nối nhầm sự kiện lên nhánh hình ảnh `CrystalVisualMesh` đang tắt va chạm (`NoCollision`), còn sự kiện của `HarvestZoneSphere` thì bỏ không! **Sửa:** Xóa Node sự kiện nhầm, click chọn đúng **`HarvestZoneSphere`** -> bấm dấu `[+]` tạo **`On Component Begin Overlap (HarvestZoneSphere)`**!
</details>

---

#### Bài B (Truy vết `3` lượt đi vào / đi ra trên Mỏ Tinh Thể `2` Lần Khai Thác!)
Giả sử anh chỉnh biến thể mỏ tinh thể giàu có **`BP_TheitiRichCluster`** có `RemainingUses = 2` (khai thác được tối đa `2` lần, mỗi lần bước vào nhận `+4` mảnh `Theiti`; **chỉ khi `RemainingUses` chạm `0`** thì mới đổi `Material` từ `MI_Theiti_Active` sang `MI_Theiti_Dormant`!). Ví ban đầu của người chơi `Wallet = 10`.
Hãy truy vết chính xác bộ ba `(RemainingUses, Wallet, Material hiện tại)` sau từng mốc dưới đây:
1. Lúc mới vào màn chơi, hòm gỗ `WoodenCrate` rơi chạm vào vòng cầu.
2. **Lượt 1:** Người chơi bước VÀO vùng, rồi bước RA khỏi vùng.
3. **Lượt 2:** Người chơi bước VÀO vùng lần 2, rồi bước RA khỏi vùng.
4. **Lượt 3:** Người chơi bước VÀO vùng lần 3, rồi bước RA khỏi vùng.

<details>
<summary>👉 Bấm để xem lời giải Bài B</summary>

1. **Hòm gỗ `WoodenCrate` chạm vùng:** Bị chặn ngay ở cổng `Other Actor == Get Player Pawn (0)` -> **`(RemainingUses = 2, Wallet = 10, MI_Theiti_Active)`**.
2. **Sau Lượt 1 (Vào & Ra):** Rút 1 lượt hợp lệ (`2 -> 1`), cộng `+4` vào ví (`10 -> 14`), vì `RemainingUses == 1 > 0` nên mỏ vẫn còn sáng! -> **`(RemainingUses = 1, Wallet = 14, MI_Theiti_Active)`**.
3. **Sau Lượt 2 (Vào & Ra):** Rút lượt cuối cùng (`1 -> 0`), cộng `+4` vào ví (`14 -> 18`), lúc này `RemainingUses == 0` nên mỏ lập tức đổi áo sang đá xám! -> **`(RemainingUses = 0, Wallet = 18, MI_Theiti_Dormant)`**.
4. **Sau Lượt 3 (Vào & Ra):** Cổng kiểm tra `RemainingUses > 0` trả về `false`, từ chối khai thác (`+0`) -> **`(RemainingUses = 0, Wallet = 18, MI_Theiti_Dormant)`**!
</details>

---

#### Bài C (Bắt lỗi thiếu cổng lọc ở `OnComponentEndOverlap` trên Cửa Hầm Sinh Học Tự Động)
Một bạn dựng cánh cửa hầm sinh học `BP_BioGate`:
- Ở `OnComponentBeginOverlap`: Kiểm tra `if (OtherActor == GetPlayerPawn(0))` -> Mở cửa (`bIsGateOpen = true`).
- Ở `OnComponentEndOverlap`: **Không có `Branch` kiểm tra gì cả**, nối thẳng dây trắng vào `Đóng sập cửa (bIsGateOpen = false)`!

Hãy mô tả tai nạn xảy ra khi người chơi đang đứng ngay giữa khung cửa đang mở mà có một con bọ nhỏ hoặc mảnh vỡ bay ra khỏi vùng cảm biến cửa, và viết lại điều kiện đúng cho `OnComponentEndOverlap`!

<details>
<summary>👉 Bấm để xem lời giải Bài C</summary>

- **Tai nạn xảy ra:** Ngay khoảnh khắc con bọ hoặc mảnh vỡ bay thoát ra khỏi biên vùng cảm biến, `OnComponentEndOverlap` phát nổ với `Other Actor = Mảnh Vỡ`. Vì thiếu cổng lọc danh tính ở cửa ra, cánh cửa hầm sẽ **đóng sập thẳng xuống kẹp cứng ngay trên đầu người chơi** đang đứng giữa cửa!
- **Điều kiện đúng ở `OnComponentEndOverlap`:** Bắt buộc chèn cổng đối xứng **`Branch (Other Actor == Get Player Pawn (0))`** trước khi cho phép đóng cửa!
</details>

---

#### Bài D (Phân tích lỗi `"Ăn điểm gấp đôi trong 1 bước chân"` do Nhân vật có nhiều Component con)
Trên nhân vật `BP_DuplioCharacter`, ngoài `CapsuleComponent` gốc bọc thân người, bạn lập trình viên vừa gắn thêm một khối cầu `LanternAuraSphere` bán kính `300 cm` quanh bụng nhân vật (và để mặc định `[x] Generate Overlap Events` trên cả hai!).
Khi nhân vật bước chân tới mỏ tinh thể (trên mỏ chỉ kiểm tra `Other Actor == Get Player Pawn (0)` và `RemainingUses > 0` của mỏ `2` lượt ở Bài B, nhưng **chưa có cờ theo dõi `bPlayerCurrentlyInside`**):
1. Vì sao người chơi mới đi tới mỏ **1 lần duy nhất** mà cả `2` lượt khai thác của mỏ bị rút sạch bách trong nửa giây?
2. Nêu **2 cách sửa** (1 cách chỉnh trên `LanternAuraSphere` của nhân vật, 1 cách chặn trong code/Blueprint của mỏ)!

<details>
<summary>👉 Bấm để xem lời giải Bài D</summary>

1. **Nguyên nhân cơ học:** Khi nhân vật tiến lại gần mỏ, vòng `LanternAuraSphere` rộng `300 cm` chạm vào mỏ trước -> nổ `BeginOverlap` lần 1 (`Other Actor = Player` -> trừ lượt 1!). Nửa giây sau thân `CapsuleComponent` bước tới chạm tiếp vào mỏ -> nổ `BeginOverlap` **lần 2** (`Other Actor` vẫn là `Player` -> trừ nốt lượt 2!) ngay trong cùng một lần tiếp cận!
2. **2 cách sửa triệt để:**
   - *Trên nhân vật:* Những Component trang trí/ánh sáng không có nhu cầu đi kích hoạt bẫy/mỏ như `LanternAuraSphere` thì tắt **`[ ] Generate Overlap Events`** (và đặt `NoCollision`)!
   - *Trên mỏ tài nguyên:* Chỉ chấp nhận khi **`Other Comp == Get Root Component (Target = Get Player Pawn(0))`** (chỉ tính viên nang thân chính của người chơi!), và bật cờ `bPlayerCurrentlyInside = true` cho tới khi viên nang đó thực sự `EndOverlap` bước ra ngoài!
</details>

---

#### Bài E (Lựa chọn giữa `Set Material` và `Dynamic Material Instance` cho 2 tình huống)
Anh hãy chọn công cụ phù hợp hơn (**`1. Node Set Material với file MI_ có sẵn`** hay **`2. Dynamic Material Instance - MID`**) cho hai yêu cầu dưới đây:
1. Ở Bài 047 & Thành tựu 6 (Bài 048), mỏ tinh thể chỉ có đúng **2 trạng thái rõ rệt**: Chưa thu hoạch (`MI_Theiti_Active` sáng xanh) và Đã cạn kiệt (`MI_Theiti_Dormant` đá xám).
2. Ở một bài nâng cao về sau, thảm rễ `MyceliumNode` có độ sáng `EmissiveStrength` tỷ lệ thuận liên tục theo phần trăm máu hiện tại của hạch rễ (máu `83%` -> sáng `4.15`, máu `47%` -> sáng `2.35`...).

<details>
<summary>👉 Bấm để xem lời giải Bài E</summary>

1. **Tình huống 1 (2 trạng thái rời rạc cố định) -> Chọn `1. Set Material` tráo sang `MI_Theiti_Dormant`:** Gọn nhẹ nhất (đúng 1 Node), rõ ràng, không phải tạo thêm đối tượng Material động trong RAM.
2. **Tình huống 2 (Giá trị số thực biến thiên liên tục bất kỳ) -> Chọn `2. Dynamic Material Instance (MID)`:** Vì không ai tạo sẵn 100 file `MI_` trên đĩa cho từng con số lẻ `83%`, `47%`; tạo 1 `MID` lúc `BeginPlay` rồi gọi `Set Scalar Parameter Value ("EmissiveStrength", ...)` là giải pháp chuẩn xác!
</details>

---

#### Bài F (Tư duy Tổ hợp Logic Bài 009 — Viết biểu thức điều kiện cho Cổng Hồi Phục Có Khóa Năng Lượng!)
Một trạm hồi sức sinh học `BP_BioHealStation` chỉ cho phép kích hoạt khi bước vào (`BeginOverlap`) nếu thỏa mãn **ĐỒNG THỜI tất cả 3 điều kiện** sau:
1. Kẻ bước vào đúng là nhân vật người chơi (`OtherActor == PlayerPawn`).
2. Trạm hồi sức hiện chưa bị khóa quá tải (`!bIsStationOverheated`).
3. Hoặc là người chơi đang bị thương (`PlayerHP < PlayerMaxHP`), **HOẶC** người chơi đang mang ấn ký khẩn cấp (`bHasEmergencySporeMark`).

Hãy viết biểu thức điều kiện `bool` chuẩn C++ (dùng `&&`, `||`, `!` và ngoặc tròn rõ ràng không nhập nhằng độ ưu tiên toán tử như đã học ở **Bài 009**!) tương ứng với cụm chân đỏ `Condition` đưa vào `Branch`!

<details>
<summary>👉 Bấm để xem lời giải Bài F</summary>

```cpp
const bool canActivateStation{
    (otherActor == playerPawn) &&
    (!bIsStationOverheated) &&
    ((playerHp < playerMaxHp) || bHasEmergencySporeMark)};
```
*(Đặt ngoặc tròn bao quanh cụm `((playerHp < playerMaxHp) || bHasEmergencySporeMark)` là cực kỳ quan trọng: nếu bỏ ngoặc tròn, phép `&&` có độ ưu tiên cao hơn `||` sẽ làm bất kỳ vật thể lạ nào có `bHasEmergencySporeMark` lọt qua cổng ngay!).*
</details>

---

#### Bài G (Viết hàm C++20 kiểm chứng nhật ký `3` lượt tương tác liên tiếp — Nghiệm thu tự động!)
Dựa trên lớp `TheitiHarvestOverlapNode` ở **Lab 02**, hãy viết một hàm kiểm thử tự động tự chứa bằng C++20:
`bool VerifyThreePassOneShotContract()`
tạo một mỏ `TheitiHarvestOverlapNode{100, 1, 10}` (`1` lần thu hoạch, thưởng `+10` mảnh), cho một `Floor_Main` chạm trước, sau đó cho `DuplioPlayerPawn` thực hiện **đúng `3` chu kỳ `OnBeginOverlap -> OnEndOverlap` liên tiếp**, và trả về `true` khi và chỉ khi:
- Sau chạm sàn: ví vẫn bằng `0` và mỏ chưa cạn.
- Sau Lượt 1: ví lên đúng `10`, mỏ báo `IsDepleted() == true` và Material là `"MI_Theiti_Dormant"`.
- Sau Lượt 2 và Lượt 3: ví vẫn giữ cứng ở `10` và `ValidHarvestTriggerCount() == 1`!

<details>
<summary>👉 Bấm để xem lời giải chuẩn C++20 Bài G</summary>

```cpp
bool VerifyThreePassOneShotContract() {
    using namespace devourer::ue_overlap;

    TheitiHarvestOverlapNode node{100, 1, 10};
    int wallet{0};

    const OverlappingActorContext floorCtx{
        1, "Floor_Main", ActorKind::StaticWorldGeometry, "Mesh", true};
    const OverlappingActorContext playerCtx{
        2, "BP_Duplio", ActorKind::DuplioPlayerPawn, "Capsule", true};

    // 0. Vat la cham truoc
    node.OnBeginOverlap(&floorCtx, wallet);
    if (wallet != 0 || node.IsDepleted()) {
        return false;
    }

    // Luot 1: Vao + Ra
    node.OnBeginOverlap(&playerCtx, wallet);
    node.OnEndOverlap(&playerCtx);
    if (wallet != 10 ||
        !node.IsDepleted() ||
        node.CurrentMaterialName() != "MI_Theiti_Dormant") {
        return false;
    }

    // Luot 2 & Luot 3: Vao + Ra lap lai
    node.OnBeginOverlap(&playerCtx, wallet);
    node.OnEndOverlap(&playerCtx);
    node.OnBeginOverlap(&playerCtx, wallet);
    node.OnEndOverlap(&playerCtx);

    return wallet == 10 && node.ValidHarvestTriggerCount() == 1;
}
```
</details>

---

#### Bài H (Bắt lỗi bản hướng dẫn ẩu của AI khi làm vùng Overlap)
Anh nhờ AI hướng dẫn làm mỏ tinh thể cộng điểm 1 lần khi chạm. AI gửi về 3 dòng chỉ dẫn:
> *"1. Mở `BP_TheitiResourceCluster`, kéo dây từ `Event ActorBeginOverlap` trực tiếp vào nút `Wallet = Wallet + 5` rồi nối vào `Set Material (MI_Theiti_Dormant)`. Không cần thêm biến `Boolean` hay `Branch` nào cho rườm rà!*
> *2. Đặt `PlayerStart` nằm chồng khít lên tọa độ `(0, 0, 0)` của mỏ tinh thể luôn để vào game thấy cộng điểm ngay.*
> *3. Cứ bấm `Play` thấy chữ `+5` hiện lên 1 lần rồi tắt `Play` ngay là xong bài, khỏi cần đi ra đi vào thử lại!"*

Dựa vào toàn bộ kiến thức Bài 047, anh hãy vạch rõ **4 lỗ hổng kỹ thuật & kiểm thử** trong chỉ dẫn ẩu trên!

<details>
<summary>👉 Bấm để xem lời giải Bài H</summary>

1. **Lỗ hổng 1 (Thiếu hoàn toàn Cổng Lọc Danh Tính `Other Actor`):** Không có `Branch (Other Actor == Get Player Pawn (0))` khiến mặt sàn `Floor_Main` hoặc bất kỳ vật cản nào chạm vòng cầu cũng kích hoạt mất mỏ tinh thể ngay lúc tải map!
2. **Lỗ hổng 2 (Thiếu Cờ Khóa Trạng Thái `bIsHarvested` + Dùng `Event ActorBeginOverlap` bừa bãi):** Không có khóa trạng thái khiến người chơi cứ đi ra đi vào là ăn gian điểm `+5, +10, +15` vô hạn từ cục đá xám đã cạn!
3. **Lỗ hổng 3 (Đặt `PlayerStart` đè lên mỏ):** Làm mất hoàn toàn khả năng quan sát trạng thái ban đầu trước khi chạm và quy trình chủ động bước cắt qua biên cảm biến.
4. **Lỗ hổng 4 (Bỏ qua kiểm thử đa lượt):** Chỉ thử 1 lần rồi tắt `Play` không bao giờ phát hiện được lỗi cộng điểm lặp ở lần vào thứ 2, thứ 3 — vi phạm trực tiếp tiêu chí nghiệm thu *"Ba lần tương tác tuân theo luật đã chọn"* của Bài 047!
</details>

---

### Bảng Checklist Tự Kiểm Nghiệm Thu Bài 047

Trước khi tiến vào bài tổng kết lớn đầu tiên trên Unreal Engine (**Bài 048 — `Thành tựu 6: Phòng Unreal tương tác`**), anh tự tích kiểm 6 tiêu chí hoàn thành sau:

- [ ] **Hiểu rõ cơ chế bắt tay hai chiều của `Overlap`:** Luôn kiểm tra cả vòng cảm biến (`OverlapAllDynamic`) lẫn thực thể bước vào đều bật `[x] Generate Overlap Events`, và luôn bắt sự kiện đích danh trên Component cảm biến (`OnComponentBeginOverlap (HarvestZoneSphere)`).
- [ ] **Chặn sạch `100%` vật thể không liên quan:** Luôn gác cổng `Branch (Other Actor == Get Player Pawn (0))` ở ngay đầu luồng — đảm bảo mặt sàn `Floor_Main`, tường hầm, thùng hàng vật lý hay kẻ địch không bao giờ kích hoạt nhầm.
- [ ] **Gác cổng đối xứng ở chiều đi ra (`EndOverlap`):** Không bao giờ để một vật lạ rời khỏi vùng làm tắt oan trạng thái vùng an toàn khi người chơi vẫn đang đứng bên trong.
- [ ] **Khóa chặt bất biến trạng thái & Đổi `Material` rõ ràng:** Cập nhật cờ khóa (`bIsHarvested` / `RemainingUses`) trước khi cộng thưởng và tráo `Material` (`MI_Theiti_Active -> MI_Theiti_Dormant`) phản hồi thị giác tức thì.
- [ ] **Nghiệm thu thực tế qua tối thiểu `3` lần đi vào / đi ra liên tiếp:** Cả 3 lần ra/vào đều cho kết quả đúng luật đã chọn (không cộng lặp điểm khống, không kẹt trạng thái).
- [ ] **Giữ đồ thị gọn sạch dưới `10–12` Node:** Rõ đường đi dữ liệu, dễ giải thích từng nhánh `True / False` tương đương một hàm C++ ngắn gọn.

---

> 🏆 **Đích đến lớn khép lại Phần 06 — Bài 048: THÀNH TỰU 6 — PHÒNG UNREAL TƯƠNG TÁC (Sản Phẩm Độc Lập `.exe` Đầu Tiên Của Thế Giới *Prototype of Devourer*!)**
> Anh ơi, mọi mảnh ghép từ **Bài 041 đến Bài 047** đã hội tụ đủ đầy: Toolchain chuẩn chỉnh (041), Căn hầm Greybox đúng tỷ lệ centimet (042), Luồng thực thi Blueprint sáng rõ (043), Kiến trúc `Actor + Component` tách bạch hình ảnh với phần luật (044), Tinh thể `Theiti` phát quang sinh học giữa bóng tối & Kính X-quang va chạm (045), Dây chuyền đóng gói `.exe` độc lập kèm diễn tập sao lưu phục hồi (046), và Tương tác `Overlap` chặt chẽ qua nhiều lượt (047)!
> Ngay phía trước là **Bài 048 — Thành tựu 6 (`Phòng Unreal tương tác`)**: nơi anh ghép tất cả thành một bản chơi độc lập hoàn chỉnh ngoài Editor (khởi động -> di chuyển qua vùng đi được / tránh vùng chặn -> tương tác thu hoạch mốc `Theiti` đổi màu & kích hoạt vùng rễ `MyceliumNode` -> kiểm định 3 ca lặp không lỗi -> bấm phím thoát êm ái + đóng gói lưu giữ source, bản build & kịch bản quay clip `30` giây kỷ niệm), chính thức mở toang cánh cửa tiến sang **Phần 07: Lập trình C++ trực tiếp trong Unreal Engine (Bài 049+)**!
