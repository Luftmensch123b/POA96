# PATH OF AWAKENING — BÀI 044: ACTOR VÀ CÁC COMPONENT
**Đưa Tư Duy `Composition` (Bài 027) Vào Trái Tim Kiến Trúc Unreal Engine 5 · Bản Chất `Actor` Là Thực Thể Hiện Diện Trong `World` · Phân Biệt Rạch Ròi Cây Tọa Độ `Scene Component` (Có `Transform` Phân Cấp Cha–Con) Với Mô-Đun Chức Năng `Actor Component` (Thuần Luật & Trạng Thái Không Tọa Độ) · Tránh Cạm Bẫy Kéo Dẹt `Root Scale` Làm Méo Hộp Va Chạm Con · Tách Bạch Phần Hình Ảnh Khỏi Phần Va Chạm & Luật Để Thay Đổi Khối 3D Mà Logic Vẫn Nguyên Vẹn `100%`**

- **Vị trí trong lộ trình POA96:** Phần 06 — Unreal Editor và bản chạy đầu tiên (*Nền dùng được — Bài thứ 4/8 của Phần 06 (`Bài 044/096`), chốt nửa đầu kiến trúc đối tượng của Unreal Editor trước khi đi sâu vào Mesh/Material/Collision ở Bài 045 và tương tác Overlap ở Bài 047!*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — Lắp ráp thực thể mỏ tài nguyên **`BP_TheitiResourceCluster`** gồm gốc tọa độ trung tính `SceneRoot`, khối hình ảnh đại diện `CrystalVisualMesh`, vùng cảm biến tương tác `HarvestZoneSphere` và mô-đun luật trữ lượng **`BP_Comp_TheitiYield`** (có thể tháo lắp tái sử dụng sang cả xác nấm cổ đại `BP_FallenDevoukaRemnant`!).
- **Kiến thức tiền đề dùng lại:**
  - **Bài 027:** **Composition và chia trách nhiệm** — ghép một thực thể lớn từ các thành phần nhỏ chuyên trách (`has-a`) thay vì nhồi nhét mọi thứ vào một lớp khổng lồ hay kế thừa chồng chéo cứng nhắc.
  - **Bài 042:** Không gian `Level` (`World`), bảng `Outliner`, bộ ba `Transform` (`Location`, `Rotation`, `Scale`) và hệ tọa độ `Local` vs `World`.
  - **Bài 043:** `Blueprint Class` so với `Blueprint Instance`, biến `Instance Editable`, hàm Blueprint và luồng thực thi `Event BeginPlay`.
- **Đích cần đạt của Bài 044 (`Nền dùng được`):**
  1. Phân biệt dứt khoát **`Actor`** (đơn vị có mặt độc lập trong `World / Outliner`) với **`Component`** (mảnh ghép bộ phận bắt buộc sống bên trong một `Actor` chủ quản), đồng thời phân biệt hai nhánh lớn: **`Scene Component`** (có `Transform`, xếp thành cây cha–con) và **`Actor Component`** (không có `Transform`, chỉ chứa dữ liệu & luật chức năng).
  2. Hiểu rõ cơ chế **Cây tọa độ phân cấp (`Transform Hierarchy`)** bắt đầu từ `RootComponent` và né trọn cạm bẫy lấy khối hình ảnh bị kéo dẹt `Scale` làm `RootComponent` gây bóp méo hộp va chạm con.
  3. Nhìn vào một thực thể tài nguyên trong Engine, **chỉ tay tách bạch chính xác đâu là phần Hình ảnh trình bày, đâu là phần Không gian va chạm và đâu là phần Luật trạng thái**.
  4. Tự tay **thay đổi hình khối hiển thị** (ví dụ từ hình Nón `Cone` sang hình Cầu `Sphere` với tỷ lệ và góc xoay mới) và giải thích rõ cơ chế vì sao vùng tương tác lẫn logic trữ lượng vẫn giữ nguyên không phải sửa một sợi dây nào!

> [!IMPORTANT]
> **Minh bạch môi trường kiểm chứng (`Beo × Trang`):**
> - **Lab 01 (Thực hành lắp ráp `Actor` & `Component` trên Unreal Editor):** Hướng dẫn từng bước tạo `BP_Comp_TheitiYield` (`Actor Component`) và `BP_TheitiResourceCluster` (`Actor`), kiểm thử đổi hình khối trực tiếp trong hầm `Lvl_DevourerShelter_01` trên máy Windows của anh.
> - **Lab 02 (Công cụ C++20 kiểm chứng cây phân cấp `SceneComponent` & `ActorComponent` `16/16 PASS`):** Em đã xây dựng mô hình kiến trúc `WorldActor` + cây `SceneComponentNode` + `TheitiYieldActorComponent` bằng Standard C++20 (dùng đúng `std::unique_ptr` sở hữu thành phần như Bài 030!) và **trực tiếp biên dịch, chạy kiểm chứng thực tế `16/16 PASS` (`Debug` / `Release -O2` / `ASan+UBSan+LSan`)** ngay trên máy chủ!

---

## Bản đồ 6 Chặng Tự Học — Bài 044

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :---: | :---: |
| **Chặng 1** | **Phần I** | Gặp lại **`Composition` (Bài 027)** giữa lòng Unreal Engine; phân biệt dứt khoát **`Actor` vs `Component`**; bí mật `RootComponent` quyết định vị trí của `Actor`; sơ đồ phân nhánh **`Scene Component` vs `Actor Component`** | `01 – 04` | ~25 phút |
| **Chặng 2** | **Phần II** | Giải phẫu **Cây tọa độ cha–con (`Relative` -> `World Transform`)**; phơi bày cạm bẫy **kéo dẹt `Scale` ở `Root` làm bóp méo hộp va chạm con**; mẫu kiến trúc chuẩn `SceneRoot (1,1,1)` & cơ chế đổi hình khối mà logic giữ nguyên `100%` | `05 – 08` | ~30 phút |
| **Chặng 3** | **Phần III** | Thiết kế cụm tài nguyên **`BP_TheitiResourceCluster`**: bảng phân vai 3 tầng (Hình ảnh · Va chạm · Luật); đóng gói **`BP_Comp_TheitiYield` (`Actor Component`)**; cách `Actor` gọi hàm của `Component` & tái sử dụng chéo sang thực thể khác | `09 – 12` | ~25 phút |
| **Chặng 4** | **Phần IV** | Thao tác thực tế với cây `Components` trong Blueprint Editor (kéo thả đổi cha–con, tránh vô tình đè mất `DefaultSceneRoot`, chỉnh `Component` riêng trên `Instance` ngoài cảnh) & **5 sai lầm kiến trúc Component** của người mới | `13 – 16` | ~20 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** **Lab 01** (7 bước lắp ráp `BP_Comp_TheitiYield` + `BP_TheitiResourceCluster` & thay áo hình khối trên Unreal Editor) + **Lab 02** (Project C++20 `3` file kiểm chứng cây `SceneComponent` & `ActorComponent` đạt `16/16 PASS`) | `17 – 20` | ~30 phút |
| **Chặng 6** | **Phần VI & VII** | Quy trình giao việc cho AI thiết kế sơ đồ `Composition` trước khi tạo Blueprint/C++, 8 bài tập thực chiến (phân loại Actor/SceneComp/ActorComp, tính tọa độ cây 3 tầng, bắt lỗi méo Scale, đổi Mesh giữ luật) & Checklist nghiệm thu | `21 – 22` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. GẶP LẠI NGƯỜI QUEN `COMPOSITION` (BÀI 027) GIỮA LÒNG UNREAL ENGINE — PHÂN BIỆT `ACTOR` VỚI `COMPONENT`

### 01. Vì Sao Unreal Engine Không Đúc Mọi Thực Thể Thành `"Một Cục Đặc Quánh"`, Mà Luôn Ghép Từ `Actor` Và Các `Component`?

Anh còn nhớ cảm giác thông suốt ở **Bài 027 (`Composition và chia trách nhiệm`)** không?
Hôm đó ở C++ thuần, anh em mình đã chứng minh một chân lý thiết kế phần mềm:
- Nếu ta cố nhét cả hình ảnh 3D, hộp va chạm vật lý, bình máu, kho tài nguyên, đèn phát sáng và bộ não AI vào chung **1 lớp độc nhất khổng lồ (*Monolithic God Class*)**, hoặc dùng cây kế thừa cứng nhắc (` SinhVật -> SinhVậtCóMáu -> SinhVậtCóMáuVàRớtTheiti -> CôngTrìnhCũngCóMáuVàRớtTheiti...`), dự án sẽ sụp đổ ngay khi xuất hiện một hạch rễ `MyceliumNode` vừa đứng yên như công trình nhưng lại vừa có máu sinh học và rơi mảnh `Theiti` như sinh vật!
- Giải pháp chuẩn mực chính là **Composition (*Hợp thành — Quan hệ "Có chứa / Has-a"*)**: Tạo ra các bộ phận nhỏ chuyên làm đúng 1 việc (`HealthComponent`, `TheitiYieldComponent`, `SpotlightSensor`), rồi vật thể nào cần khả năng gì thì lắp đúng bộ phận đó vào!

Khi bước sang **Unreal Engine 5**, toàn bộ kiến trúc thế giới game của Epic Games được xây dựng **100% trên chính triết lý Composition mà anh đã học ở Bài 027**, thông qua hai khái niệm song hành: **`Actor`** và **`Component`**!

```mermaid
flowchart TD
    ActorBox["ACTOR (Ví dụ: BP_TheitiResourceCluster): Chiếc khung thực thể đứng tên độc lập ngoài màn chơi (Outliner)"]
    RootC["SceneRoot (Scene Component): Cọc tiêu gốc định vị tọa độ (X, Y, Z) trên mặt sàn"]
    MeshC["CrystalVisualMesh (Static Mesh Component - PHẦN HÌNH ẢNH): Chỉ lo vẽ khối tinh thể lên màn hình"]
    ColC["HarvestZoneSphere (Sphere Collision Component - PHẦN KHÔNG GIAN TƯƠNG TÁC): Chỉ lo đo vùng chạm 180cm"]
    LogicC["BP_Comp_TheitiYield (Actor Component - PHẦN LUẬT TRỮ LƯỢNG): Chỉ lo đếm & trừ số mảnh Theiti an toàn"]

    ActorBox --> RootC
    RootC --> MeshC
    RootC --> ColC
    ActorBox -. "Đính kèm mô-đun thuần logic (không tọa độ)" .-> LogicC
```

---

### 02. Bảng Phân Biệt Dứt Khoát `Actor` So Với `Component` (Xóa Sạch Mọi Bối Rối Khi Thiết Kế Thực Thể!)

Người mới học Unreal thường phân vân: *"Mình sắp làm một mỏ tinh thể `Theiti` và một bộ đếm trữ lượng khai thác — cái nào nên tạo là `Actor`, cái nào nên tạo là `Component`?"*
Hãy dùng bảng đối chiếu **6 Tiêu Chí Cốt Tủy** dưới đây — chỉ cần hỏi câu đầu tiên là phân định được ngay trong 3 giây:

| Tiêu chí đối chiếu | **`Actor` (`AActor`)** | **`Component` (`UActorComponent` & các nhánh con)** |
| :--- | :--- | :--- |
| **1. Có tự đứng độc lập một mình ngoài màn chơi (`Level / Outliner`) được không?** | **CÓ!** Kéo từ `Content Browser` thả thẳng vào `Viewport`, đứng thành 1 dòng tên riêng trong bảng `Outliner`. | **KHÔNG BAO GIỜ!** Anh không thể kéo lẻ một `Component` thả lơ lửng ngoài màn chơi nếu không có một `Actor` đứng ra chứa nó (*Owner Actor*). |
| **2. Câu hỏi nhận diện bản chất** | Trả lời câu hỏi: **"Đó LÀ VẬT THỂ GÌ trong thế giới game?"** | Trả lời câu hỏi: **"Vật thể kia CÓ BỘ PHẬN hay KHẢ NĂNG GÌ?"** |
| **3. Ví dụ trong *Prototype of Devourer*** | Chiến binh bào tử `Duplio`, hạch rễ `MyceliumNode`, cụm mỏ `BP_TheitiResourceCluster`, lính tuần tra `Invader`. | Khối lưới 3D vỏ nấm (`StaticMeshComponent`), chùm đèn pha quét (`SpotLightComponent`), vùng cảm biến rễ (`SphereCollision`), bình máu sinh học (`HealthComponent`), bộ trữ lượng mỏ (`BP_Comp_TheitiYield`). |
| **4. Quan hệ sở hữu & Vòng đời (Bài 026, 029)** | Là **Chủ sở hữu (*Owner*)**: Khi `Actor` được sinh ra (`Spawn`) hoặc bị hủy (`Destroy`), nó kéo theo toàn bộ các `Component` con bên trong cùng sinh và cùng hủy theo! | Là **Bộ phận phụ thuộc**: Luôn biết ông chủ của mình là ai thông qua hàm `GetOwner()` (trả về con trỏ `AActor*`). |
| **5. Khả năng tái sử dụng chéo chủng loại** | Tái sử dụng bằng cách đặt nhiều `Instance` hoặc tạo `Child Blueprint` của cùng họ vật thể đó. | **Tái sử dụng xuyên qua mọi họ vật thể không liên quan!** Cùng một `HealthComponent` lắp được cho cả con bọ `Duplio`, cái cây `MyceliumNode` lẫn cánh cửa sắt của `Invader`! |
| **6. Vai trò của `Event Graph` trên `Actor`** | Đóng vai trò **"Nhạc trưởng điều phối"**: Lắng nghe sự kiện và nối thông tin giữa các `Component` bên trong nó với nhau. | Mỗi `Component` tự đóng gói gọn sạch dữ liệu và hàm nghiệp vụ chuyên môn của riêng bộ phận đó. |

---

### 03. Bí Mật Cơ Học Ít Người Mới Biết: Bản Thân `Actor` Rỗng Chưa Hề Có Tọa Độ `(X, Y, Z)` — Tọa Độ Của `Actor` Chính Là Tọa Độ Của `Root Component`!

Khi anh tạo mới một `Actor Blueprint` bất kỳ (như ở Bài 043) và mở nó lên, nhìn vào góc trên bên trái bảng **`Components`**, anh luôn thấy Unreal tạo sẵn một dòng có biểu tượng viên bi trắng nối 3 trục mang tên **`DefaultSceneRoot`**.
Rất nhiều người mới thấy nó vô hình ngoài màn chơi liền tự hỏi: *"Cái cục `DefaultSceneRoot` vô hình này để làm cảnh à?"*

Câu trả lời sẽ khiến anh gật gù tâm đắc vì độ tinh tế của kiến trúc Engine:
- Trong mã nguồn C++ của Unreal Engine, bản thân lớp **`AActor` KHÔNG HỀ tự khai báo 3 biến `double X, Y, Z` để lưu vị trí của mình**!
- Tại sao vậy? Vì trong một game có những `Actor` chỉ đóng vai trò "trọng tài luật lệ vô hình" (như `GameMode` quản lý luật thắng/thua, `GameState` giữ bảng điểm trận đấu) — chúng cần hiện diện trong `World` để chạy sự kiện, nhưng chúng đâu có đứng ở góc tường phía Bắc hay phía Nam nào đâu mà tốn bộ nhớ lưu ma trận tọa độ 3D!
- Thay vào đó, lớp `AActor` chỉ giữ **một con trỏ đặc biệt mang tên `RootComponent`** trỏ tới thành phần không gian đứng đầu cây bên trong nó:
  - Nếu một `Actor` chưa có `RootComponent` (`RootComponent == nullptr`), nó không có vị trí không gian cụ thể.
  - Ngay khi `Actor` có một `Scene Component` đứng ở đỉnh cây làm **`RootComponent`** (như `DefaultSceneRoot`), thì **vị trí `GetActorLocation()`, góc xoay `GetActorRotation()` và tỷ lệ `GetActorScale3D()` của cả `Actor` ngoài màn chơi chính là `Transform` của cái `RootComponent` đó**!

---

### 04. Hai Nhánh Họ Hàng Lớn Trong Bảng `Components`: Nhóm Có Không Gian (`Scene Component`) Và Nhóm Thuần Logic (`Actor Component`)

Khi anh bấm nút **`+ Add`** trong bảng `Components` của Blueprint Editor, hàng trăm thành phần hiện ra, nhưng toàn bộ chúng đều quy về **2 tầng phân loại duy nhất** có ranh giới sắc như dao cắt:

```mermaid
flowchart TD
    Base["TỔ TIÊN GỐC: Actor Component (UActorComponent) — KHÔNG CÓ TRANSFORM (Thuần dữ liệu & luật chức năng!)"]
    PureExamples["Các Actor Component thuần túy: BP_Comp_TheitiYield (Trữ lượng mỏ) · HealthComponent (Máu) · InventoryComponent (Kho đồ)"]
    Scene["NHÁNH KHÔNG GIAN: Scene Component (USceneComponent) — Kế thừa Actor Component VÀ BỔ SUNG TRANSFORM + CÂY CHA-CON!"]
    Anchor["Điểm neo vô hình: Scene (DefaultSceneRoot) · ArrowComponent (Mũi tên chỉ hướng trong Editor)"]
    Prim["Nhánh Hình học & Vật lý (Primitive Component): StaticMesh (Khối 3D) · Sphere/Box/Capsule Collision (Hộp va chạm)"]
    Media["Nhánh Đèn, Máy quay & Âm thanh định vị: PointLight · SpotLight (Đèn pha Invader!) · Camera · Audio"]

    Base --> PureExamples
    Base --> Scene
    Scene --> Anchor
    Scene --> Prim
    Scene --> Media
```

Hãy nắm chắc dấu hiệu nhận biết trực quan ngay trên màn hình Editor của anh:
1. **`Scene Component` (`USceneComponent` và toàn bộ nhánh dưới nó):**
   - **CÓ `Transform` (`Location`, `Rotation`, `Scale`)**.
   - Trong bảng `Components`, chúng xếp thành **cây thư mục thụt lề Cha – Con – Cháu** bên dưới `RootComponent`.
2. **`Actor Component` thuần túy (`UActorComponent` không kế thừa `Scene Component`):**
   - **KHÔNG CÓ `Transform`** (khi click chọn nó, nhìn sang bảng `Details` bên phải anh sẽ thấy **hoàn toàn không có mục `Transform`**!).
   - Trong bảng `Components`, nó nằm tách biệt ở khu vực phía dưới đường kẻ ngăn cách (không thể kéo nó gắn làm cha hay làm con hình học của `StaticMesh` vì nó không có vị trí không gian!).

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> Anh đang thiết kế thực thể lính tuần tra **`BP_InvaderPatrol`** trong *Prototype of Devourer* cần có 3 bộ phận:
> `(1)` Một đèn pha quét hình nón chiếu ra từ trước ngực lính (`SpotLight`),
> `(2)` Một bộ quản lý điểm máu & giáp chống đạn (`ArmorHealthLogic`),
> `(3)` Một khung hình khối cơ thể lính (`BodyMesh`).
> Hỏi: Bản thân `BP_InvaderPatrol` là gì, và trong 3 bộ phận `(1), (2), (3)` đâu là **`Scene Component`**, đâu là **`Actor Component` thuần túy**?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> - **`BP_InvaderPatrol`** là **`Actor`** (thực thể độc lập đứng tên ngoài màn chơi `World / Outliner`).
> - **`(1) SpotLight`** và **`(3) BodyMesh`** là **`Scene Component`** vì cả hai đều cần có vị trí/hướng xoay cụ thể trong không gian 3D (đèn pha phải gắn ở vị trí trước ngực và xoay theo hướng mặt của cơ thể lính!).
> - **`(2) ArmorHealthLogic`** là **`Actor Component` thuần túy** vì lượng máu và công thức trừ giáp là dữ liệu & luật tính toán thuần logic, hoàn toàn không cần tọa độ `(X, Y, Z)` riêng!
> </details>

---

# CHẶNG 2 — PHẦN II. GIẢI PHẪU CÂY TỌA ĐỘ CHA–CON (`TRANSFORM HIERARCHY`) & PHƠI BÀY CẠM BẪY KÉO DẸT GỐC `ROOT`

### 05. Cơ Chế Cây Cha–Con Của `Scene Component`: `Relative Transform` Kết Hợp Với Cha Thành `World Transform` Ra Sao?

Ở Bài 042, khi đặt 2 khối rời rạc ngoài màn chơi, mỗi khối tự giữ một tọa độ thế giới `World Location` riêng — kéo khối dưới đi chỗ khác thì khối trên nằm lơ lửng lại chỗ cũ.
Nhưng bên trong một `Actor`, khi anh kéo **`Scene Component Con`** thả đính vào **`Scene Component Cha`**, hai phép màu cơ học lập tức kích hoạt:

1. **Bảng `Details` của Component Con chuyển sang lưu `Relative Transform` (*Biến đổi tương đối so với Cha*):**
   - Ví dụ: Gốc `SceneRoot` của mỏ tinh thể đang đặt ngoài hầm ở **`World Location = (500, 100, 20)`**.
   - Khối hình nón `CrystalVisualMesh` gắn làm con của `SceneRoot` với **`Relative Location = (0, 0, 60)`** (nghĩa là *"cao hơn gốc chân của cha đúng `60 cm`"*).
   - Khi vẽ lên màn hình, Engine tự động cộng nối chuỗi từ gốc xuống ngọn: `CrystalVisualMesh` xuất hiện đúng tại **`World Location = (500, 100, 80)`**!
2. **Cha đi đâu, cả đoàn tàu Con – Cháu đi theo và xoay theo đồng bộ:**
   - Nếu anh gắn thêm một đốm sáng `CrystalTipGlow` làm con của `CrystalVisualMesh` ở `Relative Location = (0, 0, 50)` (tạo thành cây 3 tầng: `SceneRoot -> CrystalVisualMesh -> CrystalTipGlow`):
     - Khi ngoài màn chơi anh cầm `Actor` kéo dịch sang góc phòng `(-250, 300, 0)`, cả gốc, thân tinh thể lẫn đốm sáng trên đỉnh tự động dời sang góc phòng mới giữ nguyên đội hình!
     - Khi anh xoay gốc `SceneRoot` một góc `Yaw = +90°`, mọi bộ phận gắn lệch tâm (như nhánh mầm bào tử mọc bên sườn ở `Relative X = +100 cm`) sẽ tự động xoay quét vòng cung `+90°` sang `World +Y` quanh tâm của Cha (đã kiểm chứng chính xác ở `CA-05` trong Lab 02!).

---

### 06. Cạm Bẫy Sống Còn Số 1 Của Bài 044: Lấy Khối Hình Ảnh Bị Kéo Dẹt `Scale` Làm `RootComponent` Sẽ Bóp Méo Toàn Bộ Hộp Va Chạm Con!

Hãy đọc thật chậm mục này, vì đây là cái bẫy làm **80% người mới tự học Unreal bị lỗi vùng va chạm lệch lạc không hiểu tại sao**!

Trong cây `Scene Component`, không chỉ `Location` và `Rotation` truyền từ Cha xuống Con, mà **hệ số co giãn `Scale` CŨNG NHÂN LAN TRUYỀN TỪ CHA XUỐNG CON** theo công thức từng trục:
```text
Child_World_Scale.X  =  Parent_World_Scale.X  ×  Child_Relative_Scale.X
Child_World_Scale.Y  =  Parent_World_Scale.Y  ×  Child_Relative_Scale.Y
Child_World_Scale.Z  =  Parent_World_Scale.Z  ×  Child_Relative_Scale.Z
```

Hãy xem thảm họa xảy ra khi người mới lỡ tay **kéo khối hình ảnh `StaticMesh` đè lên thay thế `DefaultSceneRoot` làm `RootComponent`**:
1. Bạn tạo Actor mỏ tài nguyên, kéo một khối `Cube` đè thẳng vào gốc làm `RootComponent` để làm cái bệ đá mỏng dưới chân mỏ, rồi gõ bóp dẹt chiều cao của cái bệ đá đó thành **`Scale = (2.0, 2.0, 0.2)`** (rộng `2m`, cao mỏng `20 cm`).
2. Tiếp theo, bạn bấm `+ Add -> Sphere Collision` (quả cầu cảm biến bán kính gốc `180 cm`, `Relative Scale = (1.0, 1.0, 1.0)`) làm **Con** của cái bệ đá `Root` kia với mong muốn tạo vùng thu hoạch tròn đều bán kính `1.8 mét` quanh mỏ.
3. **Chuyện kinh hoàng xảy ra dưới nắp máy Engine:**
   - Vì quả cầu `Sphere Collision` là con của cái bệ đá có `Scale = (2.0, 2.0, 0.2)`, nên `World Scale` truyền xuống quả cầu bị biến thành **`(2.0, 2.0, 0.2)`** (tỷ lệ không đồng đều — *Non-uniform Scale*)!
   - Trong vật lý hình học của Unreal Engine, một hình cầu thuần túy (`USphereComponent`) không thể biến thành quả bóng bầu dục dẹt được — để bảo toàn toán học va chạm cầu, Engine buộc phải **lấy hệ số `Scale` NHỎ NHẤT trong 3 trục (`min(2.0, 2.0, 0.2) = 0.2`) nhân với bán kính gốc**:
     `Bán kính thật sự còn lại = 180 cm × 0.2 = 36 cm`!
   - Bạn đứng cách mỏ `1 mét` (`100 cm`) bấm thu hoạch hoài không ăn vì quả cầu cảm biến `180 cm` của bạn đã bị cha nó ép teo tóp lại chỉ còn bé bằng quả bưởi **`36 cm`**! (Đã chứng minh thực nghiệm ở ca kiểm thử **`CA-12`** của Lab 02!).

---

### 07. Mẫu Kiến Trúc Chuẩn Kỹ Sư Cho Mọi Thực Thể Tương Tác: `"Gốc Scene Trung Tính Scale (1, 1, 1) + Các Nhánh Con Ngang Hàng Độc Lập"`

Để triệt tiêu vĩnh viễn cái bẫy truyền `Scale` méo mó ở Mục 06 và đạt tới độ linh hoạt tối đa, các kỹ sư Unreal chuyên nghiệp luôn tuân thủ **Mẫu Kiến Trúc Cây Ngang Hàng Dưới Gốc Trung Tính**:

```mermaid
flowchart TD
    Root["GỐC CÂY (RootComponent): SceneRoot (Scene Component vô hình) — LUÔN GIỮ SCALE = (1.0, 1.0, 1.0) đặt sát mặt sàn!"]
    BranchCol["NHÁNH CON 1 (Không gian Tương tác): HarvestZoneSphere (Sphere Collision, Radius = 180 cm, Scale = 1, 1, 1)"]
    BranchVis["NHÁNH CON 2 (Hình ảnh Trình bày): CrystalVisualMesh (Static Mesh, tự do kéo Scale 0.8, 0.8, 1.4 hoặc xoay nghiêng!)"]
    SubGlow["(Nhánh cháu tùy chọn của Hình ảnh): TipGlowLight (Point Light đính theo đỉnh Mesh)"]
    PureComp["MÔ-ĐUN ĐỘC LẬP (Không nằm trong cây tọa độ): BP_Comp_TheitiYield (Actor Component giữ trữ lượng & hàm rút mảnh)"]

    Root --> BranchCol
    Root --> BranchVis
    BranchVis --> SubGlow
    Root -. "Cùng thuộc sở hữu của Actor" .- PureComp
```

Hãy nhìn vào sơ đồ chuẩn mực trên để thấy **3 lợi ích vàng**:
1. **`SceneRoot` luôn giữ `Scale = (1.0, 1.0, 1.0)` và nằm đúng cao độ mặt đất chân vật thể:** Khi đặt Actor ngoài màn chơi tại `Z = 0`, chân thực thể tự động đứng chuẩn trên mặt sàn `Z = 0` mà không còn sợ tâm `Center-Pivot` của khối hình ảnh chìm nửa người xuống đất (vì riêng nhánh con `CrystalVisualMesh` đã được nâng `Relative Location.Z = +70 cm` bên trong Blueprint một lần cho mãi mãi!).
2. **`HarvestZoneSphere` và `CrystalVisualMesh` là hai anh em ngang hàng (*Siblings*) cùng gắn vào `SceneRoot`:** Anh có bóp dẹt, kéo dài hay xoay nghiêng `CrystalVisualMesh` trăm kiểu cho đẹp mắt thì cũng **tuyệt đối không một giọt `Scale` méo nào truyền sang `HarvestZoneSphere`**!
3. **Phần luật `BP_Comp_TheitiYield` tách hẳn thành `Actor Component` không tọa độ:** Hoàn toàn miễn nhiễm với mọi chỉnh sửa không gian 3D!

---

### 08. Giải Mã Câu Hỏi Cốt Tủy Của Bài 044: Vì Sao Khi Đổi Hình Khối Từ Nón (`Cone`) Sang Cầu (`Sphere`), Toàn Bộ Logic Vẫn Giữ Nguyên `100%`?

Bây giờ anh đã có đầy đủ cơ sở cơ học để trả lời rành mạch tiêu chí nghiệm thu của Bài 044 (*"Đổi hình khối mà hiểu vì sao logic vẫn có thể giữ nguyên"*):

Trong thiết kế sai lầm (trộn chung hình ảnh với va chạm và luật), người ta dùng trực tiếp bề mặt lưới đa giác của khối hình nón `Cone` để bắt va chạm và viết cứng công thức vào khối đó — hễ đổi sang mô hình tinh thể mới to hơn hay lồi lõm khác đi là tầm đứng khai thác bị lệch, dây sự kiện gắn trên component cũ bị đứt!

Ngược lại, với kiến trúc **Composition tách 3 tầng trách nhiệm** mà anh vừa dựng:
1. **Tầng Hình Ảnh (`CrystalVisualMesh`):** Chỉ đảm nhận duy nhất việc **vẽ hình cho mắt người chơi nhìn** (thậm chí ta chủ động đặt `Collision Presets = NoCollision` cho nhánh hình ảnh trang trí hoặc dùng hộp va chạm riêng — sẽ đào sâu ở Bài 045!).
2. **Tầng Không Gian Tương Tác (`HarvestZoneSphere`):** Là người duy nhất chịu trách nhiệm đo xem chiến binh `Duplio` đã bước vào bán kính `180 cm` hay chưa.
3. **Tầng Luật & Dữ Liệu (`BP_Comp_TheitiYield`):** Là người duy nhất chịu trách nhiệm giữ biến `RemainingShards` và thực thi hàm `TryExtractShards`.

=> Khi anh click vào `CrystalVisualMesh`, đổi tài sản `Static Mesh` từ `/Engine/BasicShapes/Cone` sang `/Engine/BasicShapes/Sphere` (hoặc mai mốt thay bằng mô hình pha lê thật `SM_TheitiCluster_HD`), **chỉ có dữ liệu vẽ hình ở Tầng 1 thay đổi**, trong khi con trỏ, bán kính `180 cm` ở Tầng 2 và toàn bộ biến/hàm Bytecode ở Tầng 3 **không hề bị đụng chạm dù chỉ 1 bit trong RAM**!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Trong một Actor mỏ khoáng, lập trình viên đặt `SceneRoot` ở `World Location = (100, 200, 0)` với `Scale = (1, 1, 1)`. Dưới `SceneRoot` có 2 nhánh con ngang hàng:
> - `HarvestZoneSphere` (`Sphere Collision`, bán kính `150 cm`, `Relative Location = (0, 0, 50)`).
> - `RockVisualMesh` (`Static Mesh`, `Relative Location = (0, 0, 40)`, `Relative Scale = (0.5, 0.5, 2.0)`).
> Hỏi:
> 1. Vị trí thật ngoài thế giới (`World Location`) của `HarvestZoneSphere` là bao nhiêu?
> 2. Nếu ta đổi `Relative Scale` của `RockVisualMesh` thành `(3.0, 0.2, 0.2)`, bán kính ngoài thế giới của `HarvestZoneSphere` có bị co nhỏ theo `0.2` không? Vì sao?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> 1. **`World Location` của `HarvestZoneSphere`:** `(100 + 0, 200 + 0, 0 + 50) = (100, 200, 50)`.
> 2. **Bán kính của `HarvestZoneSphere` KHÔNG HỀ ĐỔI (vẫn tròn trịa đúng `150 cm`)!** Vì `HarvestZoneSphere` là con trực tiếp của `SceneRoot` (`Scale = 1, 1, 1`) chứ **không phải là con** của `RockVisualMesh`; hai anh em ngang hàng (*siblings*) trong cây `Scene Component` hoàn toàn độc lập về `Transform` với nhau!
> </details>

---

# CHẶNG 3 — PHẦN III. THIẾT KẾ CHI TIẾT CỤM MỎ `BP_TheitiResourceCluster` & MÔ-ĐUN LUẬT `BP_Comp_TheitiYield`

### 09. Bảng Phân Vai Minh Bạch 4 Mảnh Ghép Bên Trong `BP_TheitiResourceCluster`

Để anh có thể tự tin chỉ tay giải thích từng bộ phận của Actor tài nguyên như một kiến trúc sư thực thụ, hãy xem bảng phân công trách nhiệm 4 thành phần của **`BP_TheitiResourceCluster`**:

| Tên Thành Phần trong bảng `Components` | Loại Component trong Unreal | Cha trực tiếp trên cây | Trách nhiệm duy nhất (*Single Responsibility* — Bài 027) | Thuộc nhóm Hình Ảnh hay Phần Luật? |
| :--- | :--- | :---: | :--- | :---: |
| **`SceneRoot`** | `Scene` (`USceneComponent`) | *(Đứng đầu làm `RootComponent`)* | Mốc neo chân tọa độ `(X, Y, Z)` trên mặt sàn với `Scale` chuẩn `(1, 1, 1)`. | *Khung neo không gian* |
| **`CrystalVisualMesh`** | `Static Mesh` (`UStaticMeshComponent`) | `SceneRoot` | Hiển thị hình khối 3D của cụm tinh thể `Theiti` (hôm nay dùng `Cone` / `Sphere` nháp, mai mốt thay Mesh thật). | 🎨 **PHẦN HÌNH ẢNH** |
| **`HarvestZoneSphere`** | `Sphere Collision` (`USphereComponent`) | `SceneRoot` | Xác định biên giới không gian hình cầu bán kính `180 cm` nơi người chơi được phép tương tác khai thác. | ⚖️ **PHẦN KHÔNG GIAN LUẬT / VA CHẠM** |
| **`BP_Comp_TheitiYield`** | `Actor Component` riêng (`UActorComponent`) | *(Không có cha không gian — đính trực tiếp vào Actor)* | Nắm giữ dữ liệu `InitialShards`, `RemainingShards`, `MaxShardsPerExtract` và hàm rút tài nguyên an toàn `TryExtractShards`. | 🧠 **PHẦN LUẬT & TRẠNG THÁI THUẦN TÚY** |

---

### 10. Đóng Gói Một `Actor Component` Đầu Tiên (`BP_Comp_TheitiYield`): Chuyển Tư Duy Lớp Bảo Vệ Dữ Liệu (Bài 025) Vào Engine

Khi tạo mới một Blueprint trong `Content Browser`, thay vì bấm chọn `Actor` như ở Bài 043, nếu anh bấm chọn nút **`Actor Component`** ở ngay bên dưới và đặt tên là **`BP_Comp_TheitiYield`**, anh sẽ thấy một điều cực kỳ thú vị khi mở nó lên:
- Cửa sổ của `BP_Comp_TheitiYield` **KHÔNG HỀ CÓ tab `Viewport` 3D và cũng KHÔNG HỀ CÓ bảng cây `Components`**!
- Nó chỉ có thuần túy **`My Blueprint` (Biến & Hàm)** và **`Event Graph`** — giống hệt một lớp C++ thuần túy như `BioHealth` hay `SupplyVault` mà anh đã viết ở Bài 025–040!

Hãy xem hợp đồng biến và hàm cực gọn sạch bên trong **`BP_Comp_TheitiYield`**:
1. **Các biến thành viên:**
   - `InitialShards` (`Integer`, mặc định `5`, **MỞ con mắt `Instance Editable`**): Tổng số mảnh `Theiti` có trong mỏ lúc khởi đầu.
   - `MaxShardsPerExtract` (`Integer`, mặc định `2`, **MỞ con mắt `Instance Editable`**): Số mảnh tối đa rút được trong mỗi nhát khai thác.
   - `RemainingShards` (`Integer`, mặc định `0`, **NHẮM con mắt**): Trữ lượng thực tế còn lại trong trận — bảo vệ không cho sửa tay bừa bãi.
2. **Khởi tạo trên `Event BeginPlay` của Component:**
   - Gán `Set RemainingShards = Max(0, InitialShards)` (chặn ngay trường hợp ai đó gõ nhầm số âm `-3` vào `InitialShards`!).
3. **Hàm Blueprint `TryExtractShards` (Tương đương phương thức `public` có kiểm tra bất biến ở Bài 025):**
   - *Input:* `RequestedShards` (`Integer`).
   - *Logic:* Nếu `RequestedShards <= 0` hoặc `RemainingShards <= 0` -> trả ngay `Harvested = false`, `Extracted = 0`! Ngược lại, tính lượng thực rút `Actual = Min(Min(RequestedShards, MaxShardsPerExtract), RemainingShards)`, cập nhật `RemainingShards = RemainingShards - Actual`, và trả về:
     - `Harvested = (Actual > 0)`
     - `ExtractedShards = Actual`
     - `RemainingAfter = RemainingShards`
     - `IsDepleted = (RemainingShards <= 0)`!

---

### 11. Cách `Actor` Chủ Quản Điều Phối Các `Component` Con Trên `Event Graph` ("Nhạc Trưởng Gọi Dàn Nhạc")

Sau khi lưu `BP_Comp_TheitiYield`, anh mở `BP_TheitiResourceCluster` lên, bấm **`+ Add`** gõ `BP_Comp_TheitiYield` để lắp mô-đun trữ lượng này vào Actor!
Lúc này nhìn sang cột `My Blueprint` của `BP_TheitiResourceCluster`, anh sẽ thấy cả `CrystalVisualMesh`, `HarvestZoneSphere` và `BP_Comp_TheitiYield` đều nằm sẵn như các biến con trỏ thành viên:

```mermaid
flowchart LR
    Ev["Event BeginPlay (của Actor BP_TheitiResourceCluster)"]
    CompRef["(Get BP_Comp_TheitiYield)"]
    CallExtract["[Gọi hàm: TryExtractShards (Requested = 2)]"]
    PrintRes["[Print String: In ExtractedShards & RemainingAfter]"]
    BrDep{"[Branch: IsDepleted == true?]"}
    HideMesh["[Set Visibility (Target = CrystalVisualMesh, NewVisibility = false)]"]

    Ev -- "Exec Trắng" --> CallExtract --> PrintRes --> BrDep
    BrDep -- "True (Mỏ đã cạn sạch!)" --> HideMesh
    CompRef -. "Target (Xanh dương)" .-> CallExtract
```

Hãy nhìn sự phân vai đẹp như mơ trên sơ đồ trên:
- **Mô-đun luật `BP_Comp_TheitiYield`** hoàn toàn không cần biết chủ của nó đang vẽ hình nón `Cone`, hình cầu `Sphere` hay đám mây bào tử — nó chỉ tính toán con số sạch sẽ và báo kết quả `IsDepleted` ra ngoài!
- **`Actor` chủ quản `BP_TheitiResourceCluster`** đứng ở giữa nhận cờ `IsDepleted == true` từ mô-đun luật, rồi quay sang bảo mô-đun hình ảnh `CrystalVisualMesh`: *"Này phần hình ảnh, mỏ cạn sạch `0` mảnh rồi, hãy ẩn khối tinh thể đi (`Set Visibility = false`) hoặc thu nhỏ lại nhé!"*

---

### 12. Sức Mạnh Tái Sử Dụng Xuyên Chủng Loại Của `Composition`: Lắp Cùng Một `BP_Comp_TheitiYield` Sang `BP_FallenDevoukaRemnant` Trong `10` Giây!

Giả sử đến chiều nay, anh muốn tạo thêm một loại vật thể hoàn toàn khác trong hầm *Prototype of Devourer*: **Xác Nấm Cổ Đại Đã Ngã Xuống (`BP_FallenDevoukaRemnant`)** (hình trụ nằm ngang trên mặt đất, chứa tới `12` mảnh linh hồn `Theiti` kết tinh bên trong, mỗi lần thu hồi được tối đa `4` mảnh).

- Nếu hôm qua anh viết cứng biến `RemainingShards` và chuỗi node trừ mảnh vào bên trong `BP_TheitiResourceCluster`, thì hôm nay tạo `BP_FallenDevoukaRemnant` anh hoặc phải copy-paste đám node đó sang (nhân đôi lỗi bảo trì!), hoặc phải ép xác nấm kế thừa từ cục đá khoáng sản (vô lý về mặt ngữ nghĩa!).
- Nhưng nhờ đã đóng gói **`BP_Comp_TheitiYield`** thành một `Actor Component` độc lập:
  1. Anh tạo Actor mới `BP_FallenDevoukaRemnant` với hình trụ nằm ngang bất kỳ.
  2. Bấm **`+ Add -> BP_Comp_TheitiYield`**.
  3. Click vào `BP_Comp_TheitiYield` trong cây `Components`, gõ trên bảng `Details`: `InitialShards = 12`, `MaxShardsPerExtract = 4`!
  -> **Chỉ tốn đúng `10` giây, `0` dòng logic bị nhân bản**, cả hai chủng loại thực thể hoàn toàn khác hình thù cùng vận hành trên một bộ luật trữ lượng duy nhất! *(Và tới Bài 056 — Thành tựu 7, chính mô-đun Component này sẽ được anh nâng cấp thẳng xuống C++ tốc độ cao dùng lại cho toàn dự án!).*

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Khi anh click chọn thành phần `BP_Comp_TheitiYield` trong bảng `Components` của `BP_TheitiResourceCluster` rồi nhìn sang bảng `Details` bên phải:
> 1. Anh có tìm thấy ô nhập tọa độ `Location / Rotation / Scale` của `BP_Comp_TheitiYield` không? Vì sao?
> 2. Nếu trong cùng màn chơi có 1 mỏ `BP_TheitiResourceCluster` (`InitialShards = 5`) và 1 xác nấm `BP_FallenDevoukaRemnant` (`InitialShards = 12`) cùng gắn `BP_Comp_TheitiYield`, khi mỏ tinh thể bị rút cạn về `0` thì số mảnh trong xác nấm có bị tụt theo không?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> 1. **KHÔNG có mục `Transform`!** Vì `BP_Comp_TheitiYield` kế thừa từ **`Actor Component` thuần túy (`UActorComponent`)** chứ không phải `Scene Component` — nó chỉ lưu dữ liệu và hàm luật, không chiếm vị trí hình học 3D.
> 2. **Hoàn toàn KHÔNG tụt theo (vẫn nguyên `12` mảnh)!** Mỗi `Actor Instance` ngoài màn chơi tự sở hữu một bản thể (`instance`) `BP_Comp_TheitiYield` riêng biệt trong vùng nhớ của mình (giống như hai đối tượng C++ mỗi bên tự chứa biến thành viên `BioHealth` riêng ở Bài 027!).
> </details>

---

# CHẶNG 4 — PHẦN IV. THAO TÁC CÂY `COMPONENTS` THỰC CHIẾN TRÊN EDITOR & 5 SAI LẦM KIẾN TRÚC CỦA NGƯỜI MỚI

### 13. Thao Tác Cây `Components` Trong Blueprint Editor: Cẩn Thận Giữa `"Attach"` (Làm Con) Và `"Make New Root"` (Đè Thay Thế Gốc)!

Khi thực hành trong bảng **`Components`** ở góc trên bên trái của `Blueprint Editor`, có **2 chi tiết thao tác chuột** nhỏ xíu nhưng quyết định cây phân cấp của anh thẳng hàng hay bị lồng nhầm:

1. **Quy tắc "Click chọn Cha trước khi bấm `+ Add`":**
   - Trong Unreal, khi anh bấm nút **`+ Add`**, thành phần `Scene Component` mới sinh ra sẽ **tự động biến thành CON của dòng đang được bôi xanh tại thời điểm bấm**!
   - Ví dụ: Anh vừa thêm xong `CrystalVisualMesh` (dòng `CrystalVisualMesh` vẫn đang bôi xanh), nếu anh bấm ngay `+ Add -> Sphere Collision` thì quả cầu va chạm sẽ chui tọt vào làm **con của `CrystalVisualMesh`** (dính ngay bẫy kế thừa `Scale` méo mó ở Mục 06!).
   - **Thao tác chuẩn:** Trước khi thêm một nhánh con ngang hàng mới, luôn **click chuột trái chọn dòng gốc `DefaultSceneRoot` (`SceneRoot`)** rồi mới bấm **`+ Add`**!
2. **Cách sửa lại cây Cha–Con bằng Kéo Thả (*Drag & Drop*):**
   - Nếu lỡ tạo nhầm làm con của `CrystalVisualMesh`, anh chỉ việc cầm dòng `HarvestZoneSphere` kéo thả lên chữ `SceneRoot` -> khi menu nhỏ hiện ra (hoặc chú thích chuột hiện ra), chọn gắn nối làm con (**`Attach to SceneRoot`**)!
   - **Cảnh báo:** Nếu anh kéo một khối `StaticMesh` thả đè thẳng lên dòng đầu tiên `DefaultSceneRoot`, Unreal mặc định sẽ **xóa bỏ viên bi `DefaultSceneRoot` và đưa khối `StaticMesh` đó lên làm `RootComponent` mới (*Make New Root*)**! Nếu lỡ tay bị mất gốc trung tính như vậy, đừng lo: chỉ cần bấm `+ Add -> Scene` (tạo một điểm neo `Scene` rỗng mới đặt tên `SceneRoot`), rồi kéo `SceneRoot` thả đè lên đỉnh đầu cây để giành lại ngôi vị `RootComponent` có `Scale = (1, 1, 1)` sạch sẽ!

---

### 14. Cây `Components` Thu Nhỏ Ngay Trên Đầu Bảng `Details` Ngoài Màn Chơi — Quyền Năng Tinh Chỉnh Mà Ít Người Để Ý!

Khi anh quay ra màn chơi chính `Lvl_DevourerShelter_01` và click chọn một bản thể `BP_TheitiResourceCluster` ngoài `Viewport`:
- Hãy nhìn lên **phần đỉnh trên cùng của bảng `Details`** (ngay phía trên mục `Transform`): anh sẽ thấy một khung danh sách nhỏ liệt kê đầy đủ cây `SceneRoot`, `CrystalVisualMesh`, `HarvestZoneSphere` và `BP_Comp_TheitiYield` của bản thể đó!
  - Mặc định dòng đầu tiên (**`BP_TheitiResourceCluster (Self)`**) được chọn: lúc này gõ vào `Transform` là di chuyển/xoay toàn bộ `Actor`.
  - Nếu anh click chọn dòng **`BP_Comp_TheitiYield`** ngay trong khung nhỏ đó: bảng `Details` bên dưới lập tức chuyển sang hiện hai ô biến `InitialShards` và `MaxShardsPerExtract` để anh chỉnh riêng trữ lượng cho đúng mỏ khoáng ở góc phòng này (ví dụ mỏ góc Đông giàu có `InitialShards = 10`, mỏ gần cửa nghèo có `InitialShards = 3`)!

---

### 15. Mẹo Nhìn Xuyên Vùng Va Chạm Vô Hình Khi Chạy Thử `Play` (`Hidden in Game` & Lệnh Console `show collision`)

Mặc định trong Unreal Engine, các thành phần cảm biến như `Sphere Collision` hay `Box Collision` hiện khung dây mảnh màu cam khi anh đang ở chế độ thiết kế Editor, nhưng **vừa bấm `Play (Alt + P)` một cái là chúng tự động tàng hình 100%** (vì người chơi thật không ai muốn thấy khung dây kỹ thuật!).
Tuy nhiên, trong giai đoạn đang học và kiểm tra tầm tương tác `180 cm` của mỏ `Theiti`, làm sao để mắt anh nhìn thấy rõ vòng cầu cảm biến ngay trong lúc điều khiển nhân vật đi lại?

Anh có **2 công cụ bật tắt cực gọn**:
1. **Cách 1 (Bật riêng cho 1 Component đang học):** Chọn `HarvestZoneSphere` trong `Blueprint Editor` -> nhìn sang bảng `Details`, gõ chữ `hidden` vào ô *Search* -> **BỎ TÍCH (`[ ]`) ô `Hidden in Game`** (có thể tăng nhẹ `Line Thickness = 2.0` ở mục *Shape* ngay phía trên). Bấm `Compile` và `Play`: anh sẽ thấy quả cầu khung dây vẽ nổi rõ ràng trên mặt đất để đo từng bước chân nhân vật!
2. **Cách 2 (Lệnh thần chú của kỹ sư Gameplay ngay khi đang `Play`):** Trong lúc đang chạy `Play`, nhấn phím dấu huyền / ngã **`~`** (ngay dưới phím `Esc`) để mở thanh dòng lệnh Console của Unreal -> gõ **`show collision`** rồi `Enter`! Toàn bộ mọi hộp/cầu/viên nang va chạm của cả nhân vật lẫn căn hầm lập tức hiện nguyên hình để anh kiểm định; gõ lại `show collision` lần nữa để tắt!

---

### 16. Bảng Chẩn Đoán `5` Sai Lầm Kiến Trúc `Actor & Component` Phổ Biến Nhất

| Sai lầm thiết kế thường gặp | Hậu quả thực tế gây đau đầu về sau | Thiết kế chuẩn Composition (Bài 044) |
| :--- | :--- | :--- |
| **1. Lấy khối hình ảnh `StaticMesh` bị kéo `Scale` lệch trục `(2.0, 2.0, 0.2)` làm `RootComponent`, rồi gắn hộp/cầu va chạm làm con của nó.** | Vùng va chạm con nhân thừa `Scale` dẹt `0.2` của cha, bị bóp méo hoặc co rút bán kính thê thảm (`180 cm -> 36 cm`!). | Luôn giữ **`SceneRoot` trung tính `Scale = (1, 1, 1)`** ở đỉnh cây; cho `VisualMesh` và `CollisionVolume` làm hai nhánh con ngang hàng! |
| **2. Trộn lẫn trách nhiệm: bắt chính lưới đa giác phức tạp của `VisualMesh` kiêm luôn vùng nhận tương tác thu hoạch, không tạo `Collision Component` riêng.** | Mỗi lần họa sĩ đổi mô hình 3D khác kích thước (từ nón thấp sang trụ mảnh) là tầm đứng thu hoạch của người chơi bị nhảy loạn xạ! | Tách riêng `HarvestZoneSphere` (`180 cm`) giữ ổn định tầm tương tác luật chơi, còn `CrystalVisualMesh` đổi hình dáng thoải mái! |
| **3. Viết cứng biến `RemainingShards` và chuỗi node trừ tài nguyên trực tiếp vào từng `Actor` (`BP_TheitiCluster`, `BP_DevoukaHusk`, `BP_SupplyPod`).** | Muốn sửa 1 luật nhỏ (ví dụ giới hạn tối đa mỗi lần rút) phải mở `3` file Actor đi sửa tay `3` chỗ, dễ sót lỗi bất đồng bộ! | Đóng gói dữ liệu & hàm rút tài nguyên vào **`Actor Component` (`BP_Comp_TheitiYield`)** rồi đính vào cả 3 Actor! |
| **4. Tạo nhầm `Scene Component` cho những bộ luật thuần số liệu không cần vị trí 3D (như Máu, Kho đồ, Điểm kinh nghiệm).** | Làm cây không gian `Transform` bị phình to vô ích với hàng đống nút tọa độ thừa tốn chi phí cập nhật vị trí mỗi khi Actor di chuyển! | Những gì không có vị trí riêng trong không gian 3D thì luôn chọn **`Actor Component` thuần túy (`UActorComponent`)**! |
| **5. Quên rằng xóa một `Scene Component` cha trong cây có thể làm các nhánh con dưới nó bị mất cha nhảy bậc lung tung.** | Vị trí tương đối `Relative Location` của nhánh con bị hiểu sang cha mới làm vật thể nhảy lệch vị trí. | Kéo nhánh con ra gắn vào `SceneRoot` trước rồi mới xóa nhánh cha trung gian không còn dùng tới! |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> Trong `BP_TheitiResourceCluster`, bạn của anh đang click chọn dòng `CrystalVisualMesh` (đang có `Relative Scale = (0.5, 0.5, 2.0)`), rồi bạn ấy bấm thẳng nút `+ Add -> Sphere Collision` mà không click về `SceneRoot` trước.
> Chuyện gì vừa xảy ra trên cây `Components` và cách kéo chuột sửa lại trong 2 giây là gì?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> - **Chuyện vừa xảy ra:** Vì `CrystalVisualMesh` đang được chọn lúc bấm `+ Add`, thành phần `Sphere Collision` mới tạo ra bị gắn làm **CON của `CrystalVisualMesh`**, lập tức bị thừa hưởng tỷ lệ không đồng đều `(0.5, 0.5, 2.0)` làm bán kính hiệu dụng của quả cầu bị ép co lại còn `0.5x`!
> - **Cách sửa trong 2 giây:** Trong bảng `Components`, dùng chuột trái kéo dòng `Sphere Collision` thả lên dòng gốc **`SceneRoot`** (chọn *Attach*) để đưa nó về làm nhánh con ngang hàng trực tiếp dưới `SceneRoot (1, 1, 1)`, rồi đặt lại `Relative Scale = (1.0, 1.0, 1.0)` cho quả cầu!
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB — THỰC HÀNH LẮP RÁP `Actor & Component` TRÊN EDITOR & CÔNG CỤ C++20 KIỂM CHỨNG `COMPOSITION` (`16/16 PASS`)

### 17. Lab 01 (Thực Hành Cầm Tay Chỉ Việc Trên Máy Windows Unreal Editor): Lắp Ráp `BP_Comp_TheitiYield` + `BP_TheitiResourceCluster` Và Kiểm Chứng Thay Áo Hình Khối Giữ Nguyên Luật!

Mở project **`DevourerSandbox`** (màn chơi `Lvl_DevourerShelter_01`) và đi qua **7 bước thực hành** sau để làm chủ trọn vẹn kiến trúc Component:

1. **Bước 1 — Chế tạo mô-đun luật `BP_Comp_TheitiYield` (`Actor Component` thuần túy):**
   - Trong `Content/Devourer/Blueprints/`, bấm chuột phải -> **`Blueprint Class`** -> chọn **`Actor Component`** (nút bên dưới `Actor`!) -> đặt tên **`BP_Comp_TheitiYield`**.
   - Mở `BP_Comp_TheitiYield` lên (quan sát thấy không hề có tab `Viewport` 3D!). Tạo 3 biến `Integer`:
     - `InitialShards` (Mặc định `5`, **MỞ con mắt `Instance Editable`**).
     - `MaxShardsPerExtract` (Mặc định `2`, **MỞ con mắt `Instance Editable`**).
     - `RemainingShards` (Mặc định `0`, **NHẮM con mắt**).
   - Trên `Event BeginPlay` của Component: nối `Set RemainingShards = Max(0, InitialShards)`.
   - Tại mục `My Blueprint -> Functions`, bấm `+` tạo hàm **`TryExtractShards`**:
     - Thêm 1 *Input*: `RequestedShards` (`Integer`).
     - Thêm 4 *Outputs* trên `Return Node`: `Harvested` (`Boolean`), `ExtractedShards` (`Integer`), `RemainingAfter` (`Integer`), `IsDepleted` (`Boolean`).
     - Nối nhánh `Branch (RequestedShards > 0 AND RemainingShards > 0)`:
       - Nhánh `False`: nối về `Return Node` (`Harvested = false`, `Extracted = 0`, `RemainingAfter = RemainingShards`, `IsDepleted = (RemainingShards <= 0)`).
       - Nhánh `True`: tính `Actual = Min(Min(RequestedShards, MaxShardsPerExtract), RemainingShards)` -> `Set RemainingShards = RemainingShards - Actual` -> nối về `Return Node` (`Harvested = true`, `ExtractedShards = Actual`, `RemainingAfter = RemainingShards`, `IsDepleted = (RemainingShards <= 0)`).
   - Bấm **`Compile (✅)`** và **`Save`**!
2. **Bước 2 — Tạo thực thể tài nguyên `BP_TheitiResourceCluster` với Gốc `SceneRoot` sạch `(1, 1, 1)`:**
   - Trong `Content/Devourer/Blueprints/`, chuột phải -> **`Blueprint Class` -> `Actor`** -> đặt tên **`BP_TheitiResourceCluster`**.
   - Mở lên, đổi tên `DefaultSceneRoot` (`F2`) thành **`SceneRoot`** và xác nhận `Scale = (1.0, 1.0, 1.0)`.
3. **Bước 3 — Lắp hai nhánh `Scene Component` ngang hàng (Tách bạch Hình ảnh và Vùng va chạm!):**
   - Click chọn **`SceneRoot`** -> bấm `+ Add` -> chọn **`Sphere Collision`** -> đặt tên **`HarvestZoneSphere`**. Trên bảng `Details`: đặt `Relative Location = (0, 0, 90)`, `Sphere Radius = 180.0`, bỏ tích `[ ] Hidden in Game` và đặt `Line Thickness = 2.0` để nhìn rõ vòng cầu!
   - **Click chọn lại `SceneRoot`** *(nhớ quy tắc Mục 13!)* -> bấm `+ Add` -> chọn **`Cone`** (hoặc `Static Mesh` gán `Cone`) -> đặt tên **`CrystalVisualMesh`**. Trên bảng `Details`: đặt `Relative Location = (0, 0, 60)`, `Relative Scale = (0.8, 0.8, 1.2)`.
4. **Bước 4 — Đính mô-đun luật `BP_Comp_TheitiYield` vào Actor & Nối kiểm chứng `BeginPlay`:**
   - Bấm `+ Add` gõ tìm **`BP_Comp_TheitiYield`** để lắp vào Actor (quan sát nó nằm riêng ở ngăn dưới của bảng `Components`, không có `Transform`!).
   - Sang tab `Event Graph` của `BP_TheitiResourceCluster`: Từ `Event BeginPlay`, kéo `BP_Comp_TheitiYield` ra gọi hàm `TryExtractShards(RequestedShards = 2)` -> nối `Print String` in ra `"Extracted=" + ExtractedShards + " | Remaining=" + RemainingAfter`! Bấm `Compile (✅) & Save`.
5. **Bước 5 — Đặt ra hầm `Lvl_DevourerShelter_01` và chạy thử lần 1 (Hình Nón `Cone`):**
   - Kéo `BP_TheitiResourceCluster` đặt vào hầm tại `(200, 150, 0)`, bấm **`Play (Alt + P)`**:
     - Nhìn thấy khối hình Nón nằm gọn bên trong vòng cầu khung dây bán kính `180 cm` tròn đều, góc trái màn hình in chuẩn xác: **`Extracted=2 | Remaining=3`**! Bấm `Esc`.
6. **Bước 6 — THÍ NGHIỆM TRỌNG TÂM: Thay Áo Hình Khối Mà Không Chạm Một Sợi Dây Logic!**
   - Mở lại `BP_TheitiResourceCluster` ở tab `Viewport`, click chọn riêng nhánh **`CrystalVisualMesh`**:
     - Trên bảng `Details -> Static Mesh`, đổi từ **`Cone`** sang **`Sphere`** (hoặc **`Cylinder`**), đồng thời thử xoay `Relative Rotation Yaw = 35°` và kéo cao `Relative Scale = (0.6, 0.6, 1.8)`, `Relative Location.Z = 90`!
     - **Tuyệt đối KHÔNG chạm vào `HarvestZoneSphere`, KHÔNG mở `Event Graph`, KHÔNG chạm vào `BP_Comp_TheitiYield`!**
   - Bấm `Compile` rồi ra bấm `Play (Alt + P)`: Hình dáng ngoài cảnh đã biến hoàn toàn sang khối mới cao vút, trong khi vòng cầu tương tác `180 cm` không méo 1 milimet và dòng kết quả rút tài nguyên `Extracted=2 | Remaining=3` vẫn chạy đúng `100%`!
7. **Bước 7 — Tái sử dụng `BP_Comp_TheitiYield` sang thực thể thứ hai trong 15 giây:**
   - Tạo nhanh `Actor` thứ hai tên `BP_FallenDevoukaRemnant` (gắn 1 hình trụ `Cylinder` xoay nằm ngang `Roll = 90°`), bấm `+ Add -> BP_Comp_TheitiYield` với `InitialShards = 12, MaxShardsPerExtract = 4`, đặt cạnh nhau trong hầm và bấm **`Ctrl + Shift + S` (`Save All`)**!

---

### 18. Lab 02 (Mã Nguồn C++20 Kiểm Chứng Thực Tế `16/16 PASS`): Bộ Công Cụ `Devourer Actor & Component Composition Verifier`

Bộ công cụ C++20 gồm **3 file** dưới đây phơi bày toàn bộ cơ chế xương sống bên dưới lớp `AActor`, `USceneComponent` và `UActorComponent` của Unreal Engine:
- Dùng đúng **`std::unique_ptr`** (Bài 030 — *RAII & Exclusive Ownership*) để `WorldActor` làm chủ vòng đời của cây `SceneComponentNode` và mô-đun chức năng `TheitiYieldActorComponent`!
- Tính toán đệ quy chuỗi **`ComputeWorldTransform()`** từ nút con ngược lên `RootComponent`, chứng minh thực nghiệm cả **tính độc lập giữa nhánh Hình ảnh và nhánh Va chạm ngang hàng** (`CA-06`, `CA-07`), **tái sử dụng Component chéo Actor** (`CA-11`), lẫn **cái bẫy kéo dẹt `Root Scale (2.0, 2.0, 0.2)` ép bán kính cầu va chạm con từ `180 cm` teo xuống `36 cm`** (`CA-12`)!

#### File 1/3: `actor_component_verifier.h`

```cpp
#ifndef POA44_ACTOR_COMPONENT_VERIFIER_H
#define POA44_ACTOR_COMPONENT_VERIFIER_H

#include <cstddef>
#include <memory>
#include <string>
#include <vector>

namespace devourer::ue_comp {

struct Vec3 {
    double x{0.0};
    double y{0.0};
    double z{0.0};
};

struct Transform {
    Vec3 locationCm{0.0, 0.0, 0.0};
    double yawDeg{0.0};
    Vec3 scale{1.0, 1.0, 1.0};
};

enum class SceneNodeRole {
    NeutralRoot,
    VisualStaticMesh,
    CollisionSphere
};

// Represents USceneComponent (HAS Transform & Parent-Child hierarchy!)
class SceneComponentNode {
public:
    SceneComponentNode(
        std::string name,
        SceneNodeRole role,
        Transform relativeTransform);

    const std::string& Name() const { return name_; }
    SceneNodeRole Role() const { return role_; }

    const Transform& RelativeTransform() const { return relativeTransform_; }
    void SetRelativeLocation(const Vec3& loc) { relativeTransform_.locationCm = loc; }
    void SetRelativeYaw(double yawDeg) { relativeTransform_.yawDeg = yawDeg; }
    void SetRelativeScale(const Vec3& scale) { relativeTransform_.scale = scale; }

    // Visual-only asset property (for VisualStaticMesh role)
    const std::string& MeshAssetPath() const { return meshAssetPath_; }
    void SetMeshAssetPath(std::string newMeshPath) {
        meshAssetPath_ = std::move(newMeshPath);
    }

    // Collision-only base radius property (for CollisionSphere role)
    double BaseSphereRadiusCm() const { return baseSphereRadiusCm_; }
    void SetBaseSphereRadiusCm(double radiusCm) { baseSphereRadiusCm_ = radiusCm; }

    bool AttachToParent(SceneComponentNode* newParent);
    const SceneComponentNode* Parent() const { return parent_; }

    // Walks up the SceneComponent attachment tree to compute World Transform!
    Transform ComputeWorldTransform() const;

    // Detects if non-uniform parent scale distorts a collision sphere!
    bool HasUniformWorldScale(double eps = 1e-4) const;
    double EffectiveWorldSphereRadiusCm() const;

private:
    std::string name_{};
    SceneNodeRole role_{SceneNodeRole::NeutralRoot};
    Transform relativeTransform_{};
    std::string meshAssetPath_{};
    double baseSphereRadiusCm_{0.0};
    SceneComponentNode* parent_{nullptr};
};

struct HarvestResult {
    bool harvested{false};
    int extractedShards{0};
    int remainingShardsAfter{0};
    bool isNowDepleted{false};
};

// Represents UActorComponent (PURE logic & state - NO Transform, NO attachment tree!)
class TheitiYieldActorComponent {
public:
    TheitiYieldActorComponent(
        std::string componentName,
        int initialShards,
        int maxShardsPerExtract);

    const std::string& Name() const { return name_; }
    int RemainingShards() const { return remainingShards_; }
    int MaxShardsPerExtract() const { return maxShardsPerExtract_; }
    bool IsDepleted() const { return remainingShards_ <= 0; }

    HarvestResult TryExtractShards(int requestedShards);

private:
    std::string name_{};
    int remainingShards_{0};
    int maxShardsPerExtract_{1};
};

// Represents AActor (World entity container owning 1 Root SceneComponent tree
// + any number of non-spatial ActorComponents via Composition!)
class WorldActor {
public:
    explicit WorldActor(std::string actorLabel);

    const std::string& ActorLabel() const { return actorLabel_; }

    SceneComponentNode* CreateRootSceneComponent(
        const std::string& name,
        SceneNodeRole role,
        const Transform& worldTransform);

    SceneComponentNode* AddChildSceneComponent(
        const std::string& name,
        SceneNodeRole role,
        SceneComponentNode* attachParent,
        const Transform& relativeTransform);

    TheitiYieldActorComponent* AddYieldLogicComponent(
        const std::string& name,
        int initialShards,
        int maxShardsPerExtract);

    SceneComponentNode* RootComponent() { return rootComponent_; }
    const SceneComponentNode* RootComponent() const { return rootComponent_; }

    // Actor's World Location is defined by its RootComponent!
    bool HasWorldPresenceTransform() const { return rootComponent_ != nullptr; }
    Vec3 GetActorWorldLocation() const;
    bool MoveActorInWorld(const Vec3& newWorldLocation);

    std::size_t SceneComponentCount() const { return sceneComponents_.size(); }
    TheitiYieldActorComponent* YieldLogic() { return yieldComponent_.get(); }
    const TheitiYieldActorComponent* YieldLogic() const { return yieldComponent_.get(); }

private:
    bool OwnsSceneNode(const SceneComponentNode* node) const;

    std::string actorLabel_{};
    std::vector<std::unique_ptr<SceneComponentNode>> sceneComponents_{};
    SceneComponentNode* rootComponent_{nullptr};
    std::unique_ptr<TheitiYieldActorComponent> yieldComponent_{};
};

} // namespace devourer::ue_comp

#endif // POA44_ACTOR_COMPONENT_VERIFIER_H
```

#### File 2/3: `actor_component_verifier.cpp`

```cpp
#include "actor_component_verifier.h"

#include <algorithm>
#include <cmath>
#include <utility>

namespace devourer::ue_comp {

namespace {

constexpr double kPi{3.14159265358979323846};

double DegToRad(double deg) {
    return deg * (kPi / 180.0);
}

Transform CombineParentAndChildTransform(
    const Transform& parentWorld,
    const Transform& childRelative) {
    // 1. Scale multiplies component-wise down the SceneComponent tree
    const Vec3 scaledOffset{
        childRelative.locationCm.x * parentWorld.scale.x,
        childRelative.locationCm.y * parentWorld.scale.y,
        childRelative.locationCm.z * parentWorld.scale.z};

    // 2. Parent's Yaw rotates child's scaled XY offset (Unreal Left-Handed Z-Up)
    const double rad{DegToRad(parentWorld.yawDeg)};
    const double c{std::cos(rad)};
    const double s{std::sin(rad)};
    const double rotatedX{(scaledOffset.x * c) - (scaledOffset.y * s)};
    const double rotatedY{(scaledOffset.x * s) + (scaledOffset.y * c)};

    Transform world{};
    world.locationCm = {
        parentWorld.locationCm.x + rotatedX,
        parentWorld.locationCm.y + rotatedY,
        parentWorld.locationCm.z + scaledOffset.z};
    world.yawDeg = parentWorld.yawDeg + childRelative.yawDeg;
    world.scale = {
        parentWorld.scale.x * childRelative.scale.x,
        parentWorld.scale.y * childRelative.scale.y,
        parentWorld.scale.z * childRelative.scale.z};
    return world;
}

} // namespace

SceneComponentNode::SceneComponentNode(
    std::string name,
    SceneNodeRole role,
    Transform relativeTransform)
    : name_{std::move(name)},
      role_{role},
      relativeTransform_{relativeTransform} {}

bool SceneComponentNode::AttachToParent(SceneComponentNode* newParent) {
    if (newParent == this) {
        return false; // Prevent direct self-cycle
    }
    for (const SceneComponentNode* cursor{newParent};
         cursor != nullptr;
         cursor = cursor->parent_) {
        if (cursor == this) {
            return false; // Prevent ancestor cycle in SceneComponent tree!
        }
    }
    parent_ = newParent;
    return true;
}

Transform SceneComponentNode::ComputeWorldTransform() const {
    if (parent_ == nullptr) {
        return relativeTransform_;
    }
    const Transform parentWorld{parent_->ComputeWorldTransform()};
    return CombineParentAndChildTransform(parentWorld, relativeTransform_);
}

bool SceneComponentNode::HasUniformWorldScale(double eps) const {
    const Vec3 ws{ComputeWorldTransform().scale};
    const double ax{std::fabs(ws.x)};
    const double ay{std::fabs(ws.y)};
    const double az{std::fabs(ws.z)};
    return std::fabs(ax - ay) <= eps && std::fabs(ay - az) <= eps;
}

double SceneComponentNode::EffectiveWorldSphereRadiusCm() const {
    const Vec3 ws{ComputeWorldTransform().scale};
    // In UE, USphereComponent scales its radius by the minimum absolute axis scale!
    const double minAxisScale{std::min(
        {std::fabs(ws.x), std::fabs(ws.y), std::fabs(ws.z)})};
    return baseSphereRadiusCm_ * minAxisScale;
}

TheitiYieldActorComponent::TheitiYieldActorComponent(
    std::string componentName,
    int initialShards,
    int maxShardsPerExtract)
    : name_{std::move(componentName)},
      remainingShards_{std::max(0, initialShards)},
      maxShardsPerExtract_{std::max(1, maxShardsPerExtract)} {}

HarvestResult TheitiYieldActorComponent::TryExtractShards(int requestedShards) {
    if (requestedShards <= 0 || remainingShards_ <= 0) {
        return {false, 0, remainingShards_, remainingShards_ <= 0};
    }
    const int cappedRequest{std::min(requestedShards, maxShardsPerExtract_)};
    const int actualExtracted{std::min(cappedRequest, remainingShards_)};
    remainingShards_ -= actualExtracted;
    return {
        actualExtracted > 0,
        actualExtracted,
        remainingShards_,
        remainingShards_ <= 0};
}

WorldActor::WorldActor(std::string actorLabel)
    : actorLabel_{std::move(actorLabel)} {}

SceneComponentNode* WorldActor::CreateRootSceneComponent(
    const std::string& name,
    SceneNodeRole role,
    const Transform& worldTransform) {
    auto rootNode{
        std::make_unique<SceneComponentNode>(name, role, worldTransform)};
    SceneComponentNode* rawPtr{rootNode.get()};
    if (rootComponent_ != nullptr) {
        rootComponent_->AttachToParent(rawPtr);
    }
    rootComponent_ = rawPtr;
    sceneComponents_.push_back(std::move(rootNode));
    return rawPtr;
}

SceneComponentNode* WorldActor::AddChildSceneComponent(
    const std::string& name,
    SceneNodeRole role,
    SceneComponentNode* attachParent,
    const Transform& relativeTransform) {
    SceneComponentNode* targetParent{
        (attachParent != nullptr) ? attachParent : rootComponent_};
    if (targetParent == nullptr || !OwnsSceneNode(targetParent)) {
        return nullptr;
    }
    auto childNode{
        std::make_unique<SceneComponentNode>(name, role, relativeTransform)};
    SceneComponentNode* rawPtr{childNode.get()};
    if (!rawPtr->AttachToParent(targetParent)) {
        return nullptr;
    }
    sceneComponents_.push_back(std::move(childNode));
    return rawPtr;
}

TheitiYieldActorComponent* WorldActor::AddYieldLogicComponent(
    const std::string& name,
    int initialShards,
    int maxShardsPerExtract) {
    yieldComponent_ = std::make_unique<TheitiYieldActorComponent>(
        name, initialShards, maxShardsPerExtract);
    return yieldComponent_.get();
}

Vec3 WorldActor::GetActorWorldLocation() const {
    if (rootComponent_ == nullptr) {
        return {0.0, 0.0, 0.0};
    }
    return rootComponent_->ComputeWorldTransform().locationCm;
}

bool WorldActor::MoveActorInWorld(const Vec3& newWorldLocation) {
    if (rootComponent_ == nullptr) {
        return false;
    }
    rootComponent_->SetRelativeLocation(newWorldLocation);
    return true;
}

bool WorldActor::OwnsSceneNode(const SceneComponentNode* node) const {
    for (const auto& owned : sceneComponents_) {
        if (owned.get() == node) {
            return true;
        }
    }
    return false;
}

} // namespace devourer::ue_comp
```

#### File 3/3: `actor_component_main.cpp`

```cpp
#include "actor_component_verifier.h"

#include <cmath>
#include <iostream>
#include <string>

namespace {

using devourer::ue_comp::HarvestResult;
using devourer::ue_comp::SceneComponentNode;
using devourer::ue_comp::SceneNodeRole;
using devourer::ue_comp::TheitiYieldActorComponent;
using devourer::ue_comp::Transform;
using devourer::ue_comp::Vec3;
using devourer::ue_comp::WorldActor;

bool NearEqual(double a, double b, double eps = 1e-3) {
    return std::fabs(a - b) <= eps;
}

bool NearEqualVec(const Vec3& a, const Vec3& b, double eps = 1e-3) {
    return NearEqual(a.x, b.x, eps) &&
           NearEqual(a.y, b.y, eps) &&
           NearEqual(a.z, b.z, eps);
}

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
    std::cout << "=== POA44 LAB 02: DEVOURER ACTOR & COMPONENT COMPOSITION VERIFIER ===\n";
    TestSuite suite{};

    // 1. Bare Actor without RootComponent has no spatial transform yet
    WorldActor bareLogicalActor{"Manager_NoRootYet"};
    suite.Expect(
        !bareLogicalActor.HasWorldPresenceTransform() &&
            !bareLogicalActor.MoveActorInWorld({100.0, 200.0, 0.0}),
        "CA-01",
        "Bare Actor without Root SceneComponent has no spatial world transform");

    // 2. Build clean BP_TheitiResourceCluster using Composition:
    //    Root: SceneRoot (Scale 1,1,1 at World 300, -200, 0)
    //      |-- HarvestZoneSphere (SphereCollision radius 180cm, Relative Z=+90)
    //      |-- CrystalVisualMesh (StaticMesh Cone, Relative Z=+60, Scale 0.8, 0.8, 1.2)
    //    Logic: BP_Comp_TheitiYield (ActorComponent, 5 shards, max 2 per extract)
    WorldActor theitiCluster{"BP_TheitiResourceCluster_01"};
    SceneComponentNode* sceneRoot{theitiCluster.CreateRootSceneComponent(
        "SceneRoot",
        SceneNodeRole::NeutralRoot,
        {{300.0, -200.0, 0.0}, 0.0, {1.0, 1.0, 1.0}})};

    SceneComponentNode* harvestSphere{theitiCluster.AddChildSceneComponent(
        "HarvestZoneSphere",
        SceneNodeRole::CollisionSphere,
        sceneRoot,
        {{0.0, 0.0, 90.0}, 0.0, {1.0, 1.0, 1.0}})};
    harvestSphere->SetBaseSphereRadiusCm(180.0);

    SceneComponentNode* crystalMesh{theitiCluster.AddChildSceneComponent(
        "CrystalVisualMesh",
        SceneNodeRole::VisualStaticMesh,
        sceneRoot,
        {{0.0, 0.0, 60.0}, 0.0, {0.8, 0.8, 1.2}})};
    crystalMesh->SetMeshAssetPath("/Engine/BasicShapes/Cone");

    TheitiYieldActorComponent* yieldComp{theitiCluster.AddYieldLogicComponent(
        "BP_Comp_TheitiYield", 5, 2)};

    suite.Expect(
        theitiCluster.HasWorldPresenceTransform() &&
            theitiCluster.SceneComponentCount() == 3U &&
            NearEqualVec(theitiCluster.GetActorWorldLocation(), {300.0, -200.0, 0.0}),
        "CA-02",
        "Actor world location (300, -200, 0) is defined directly by its Root SceneComponent");

    // 3. Verify Child SceneComponents inherit Parent World Location + Relative Offset
    suite.Expect(
        NearEqualVec(
            harvestSphere->ComputeWorldTransform().locationCm,
            {300.0, -200.0, 90.0}) &&
            NearEqualVec(
                crystalMesh->ComputeWorldTransform().locationCm,
                {300.0, -200.0, 60.0}),
        "CA-03",
        "Child SceneComponents combine Root World Location with their own Relative Z offsets");

    // 4. Moving the Actor moves the entire SceneComponent tree together!
    theitiCluster.MoveActorInWorld({500.0, 100.0, 20.0});
    suite.Expect(
        NearEqualVec(
            harvestSphere->ComputeWorldTransform().locationCm,
            {500.0, 100.0, 110.0}) &&
            NearEqualVec(
                crystalMesh->ComputeWorldTransform().locationCm,
                {500.0, 100.0, 80.0}) &&
            yieldComp->RemainingShards() == 5,
        "CA-04",
        "Moving Actor in World moves both Collision & Visual children in lockstep while Yield stays 5");

    // 5. Rotating Root Yaw rotates off-center child SceneComponent around Root!
    SceneComponentNode* sideSporeBud{theitiCluster.AddChildSceneComponent(
        "SideSporeBudMesh",
        SceneNodeRole::VisualStaticMesh,
        sceneRoot,
        {{100.0, 0.0, 40.0}, 0.0, {0.3, 0.3, 0.3}})};
    sceneRoot->SetRelativeYaw(90.0); // Rotate +90 deg: Local +X(100,0) swings to World +Y(0,100)!
    suite.Expect(
        NearEqualVec(
            sideSporeBud->ComputeWorldTransform().locationCm,
            {500.0, 200.0, 60.0}),
        "CA-05",
        "Rotating Root Yaw=+90 deg swings child at Relative(+100,0,40) to World(500, 200, 60)");

    // 6-7. CORE LESSON INVARIANT: Swapping Visual Mesh shape, scale & rotation
    //      leaves Collision Sphere radius AND Yield ActorComponent logic 100% INTACT!
    const HarvestResult firstExtract{yieldComp->TryExtractShards(2)};
    crystalMesh->SetMeshAssetPath("/Engine/BasicShapes/Sphere");
    crystalMesh->SetRelativeScale({1.5, 1.5, 2.4});
    crystalMesh->SetRelativeYaw(35.0);
    crystalMesh->SetRelativeLocation({0.0, 0.0, 120.0});

    suite.Expect(
        firstExtract.harvested &&
            firstExtract.extractedShards == 2 &&
            crystalMesh->MeshAssetPath() == "/Engine/BasicShapes/Sphere" &&
            harvestSphere->HasUniformWorldScale() &&
            NearEqual(harvestSphere->EffectiveWorldSphereRadiusCm(), 180.0),
        "CA-06",
        "Swapping VisualMesh (Cone -> Sphere) & resizing it leaves HarvestZoneSphere radius=180cm untouched");

    const HarvestResult secondExtract{yieldComp->TryExtractShards(2)};
    suite.Expect(
        secondExtract.harvested &&
            secondExtract.extractedShards == 2 &&
            yieldComp->RemainingShards() == 1 &&
            !yieldComp->IsDepleted(),
        "CA-07",
        "Swapping VisualMesh does not disrupt ongoing TheitiYieldActorComponent state (5 -> 3 -> 1)");

    // 8-10. Yield ActorComponent boundary rules (clamped extraction, depletion, invalid <=0 request)
    const HarvestResult badZeroReq{yieldComp->TryExtractShards(0)};
    const HarvestResult badNegReq{yieldComp->TryExtractShards(-4)};
    suite.Expect(
        !badZeroReq.harvested &&
            !badNegReq.harvested &&
            yieldComp->RemainingShards() == 1,
        "CA-08",
        "Yield ActorComponent rejects <= 0 extraction requests without mutating remaining shards");

    const HarvestResult finalExtract{yieldComp->TryExtractShards(2)}; // asks 2, only 1 left!
    suite.Expect(
        finalExtract.harvested &&
            finalExtract.extractedShards == 1 &&
            finalExtract.remainingShardsAfter == 0 &&
            finalExtract.isNowDepleted &&
            yieldComp->IsDepleted(),
        "CA-09",
        "Final extraction clamps cleanly to last 1 remaining shard and flags IsDepleted=true");

    const HarvestResult postDepleteExtract{yieldComp->TryExtractShards(1)};
    suite.Expect(
        !postDepleteExtract.harvested &&
            postDepleteExtract.extractedShards == 0 &&
            yieldComp->RemainingShards() == 0,
        "CA-10",
        "Depleted Yield ActorComponent safely refuses further harvest attempts (never goes negative)");

    // 11-12. Reusing the EXACT SAME TheitiYieldActorComponent on a completely different Actor!
    WorldActor fallenDevoukaHusk{"BP_FallenDevoukaRemnant_01"};
    fallenDevoukaHusk.CreateRootSceneComponent(
        "SceneRoot", SceneNodeRole::NeutralRoot, {{-400.0, 250.0, 0.0}, 0.0, {1.0, 1.0, 1.0}});
    TheitiYieldActorComponent* huskYield{
        fallenDevoukaHusk.AddYieldLogicComponent("BP_Comp_TheitiYield", 12, 4)};
    const HarvestResult huskHarvest{huskYield->TryExtractShards(10)}; // capped at max 4 per extract!
    suite.Expect(
        huskHarvest.harvested &&
            huskHarvest.extractedShards == 4 &&
            huskYield->RemainingShards() == 8 &&
            yieldComp->RemainingShards() == 0,
        "CA-11",
        "Reuses TheitiYieldActorComponent on FallenDevouka Actor with independent state (12 -> 8)");

    // 13. Classic Beginner Trap: Making a squashed Visual Mesh the RootComponent!
    //     Parent Scale(2.0, 2.0, 0.2) squashes child CollisionSphere radius from 180cm down to 36cm!
    WorldActor badHierarchyActor{"BP_BadSquashedRootTrap"};
    SceneComponentNode* squashedMeshRoot{badHierarchyActor.CreateRootSceneComponent(
        "SquashedPedestalMeshRoot",
        SceneNodeRole::VisualStaticMesh,
        {{0.0, 0.0, 10.0}, 0.0, {2.0, 2.0, 0.2}})};
    SceneComponentNode* childSphereUnderSquashed{badHierarchyActor.AddChildSceneComponent(
        "DistortedHarvestSphere",
        SceneNodeRole::CollisionSphere,
        squashedMeshRoot,
        {{0.0, 0.0, 50.0}, 0.0, {1.0, 1.0, 1.0}})};
    childSphereUnderSquashed->SetBaseSphereRadiusCm(180.0);

    suite.Expect(
        !childSphereUnderSquashed->HasUniformWorldScale() &&
            NearEqual(childSphereUnderSquashed->EffectiveWorldSphereRadiusCm(), 36.0),
        "CA-12",
        "Exposes Non-Uniform Root Scale trap: parent Scale.Z=0.2 shrinks child 180cm sphere down to 36cm!");

    // 14-16. Structural safety checks: Cycle prevention & cross-Actor attachment rejection
    suite.Expect(
        !sceneRoot->AttachToParent(sceneRoot) &&
            !sceneRoot->AttachToParent(crystalMesh),
        "CA-13",
        "Prevents self-attachment and ancestor cycle (Root attaching to its own Child)");

    suite.Expect(
        theitiCluster.AddChildSceneComponent(
            "ForeignAttachmentAttempt",
            SceneNodeRole::VisualStaticMesh,
            squashedMeshRoot, // belongs to badHierarchyActor, NOT theitiCluster!
            {}) == nullptr,
        "CA-14",
        "Rejects attaching a child SceneComponent directly to a foreign Actor's component");

    // Grandchild light attached to VisualMesh moves when VisualMesh moves relative to Root!
    SceneComponentNode* tipGlowPoint{theitiCluster.AddChildSceneComponent(
        "CrystalTipGlowOrigin",
        SceneNodeRole::NeutralRoot,
        crystalMesh,
        {{0.0, 0.0, 50.0}, 0.0, {1.0, 1.0, 1.0}})};
    suite.Expect(
        tipGlowPoint != nullptr &&
            NearEqual(
                tipGlowPoint->ComputeWorldTransform().locationCm.z,
                20.0 + 120.0 + (50.0 * 2.4)),
        "CA-15",
        "3-level tree (Root Z=20 -> Mesh RelZ=120, ScaleZ=2.4 -> Tip RelZ=50) lands at World Z=260cm");

    crystalMesh->SetRelativeLocation({0.0, 0.0, 70.0});
    suite.Expect(
        NearEqual(
            tipGlowPoint->ComputeWorldTransform().locationCm.z,
            20.0 + 70.0 + (50.0 * 2.4)) &&
            NearEqual(harvestSphere->ComputeWorldTransform().locationCm.z, 110.0),
        "CA-16",
        "Lowering Mesh RelZ (120 -> 70) carries TipGlow down with it while sibling HarvestSphere stays at Z=110");

    std::cout << "---------------------------------------------------------------------\n";
    std::cout << "SUMMARY: " << suite.passed << "/" << suite.total << " CHECKS PASSED\n";
    return (suite.passed == suite.total) ? 0 : 1;
}
```

---

### 19. Biên Dịch, Chạy Kiểm Chứng `16/16 PASS` (Debug / Release `-O2` / ASan+UBSan+LSan) & Log Đầu Ra Thực Tế

- **Lệnh biên dịch trên Windows (Developer Command Prompt for VS 2022):**
  ```text
  cl /std:c++20 /W4 /WX /EHsc actor_component_verifier.cpp actor_component_main.cpp /Fe:poa44_comp_verifier.exe
  poa44_comp_verifier.exe
  ```
- **Lệnh biên dịch & kiểm định 3 chế độ đã chạy thực nghiệm trên máy chủ GCC 13.3:**
  ```text
  g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -O0 -D_GLIBCXX_ASSERTIONS actor_component_verifier.cpp actor_component_main.cpp -o poa44_debug && ./poa44_debug
  g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 actor_component_verifier.cpp actor_component_main.cpp -o poa44_release && ./poa44_release
  g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer actor_component_verifier.cpp actor_component_main.cpp -o poa44_asan && ./poa44_asan
  ```
- **Kết quả xuất ra thực tế (`16/16 PASS`, `0` cảnh báo, `0` rò rỉ bộ nhớ):**
  ```text
  === POA44 LAB 02: DEVOURER ACTOR & COMPONENT COMPOSITION VERIFIER ===
  [PASS] CA-01 - Bare Actor without Root SceneComponent has no spatial world transform
  [PASS] CA-02 - Actor world location (300, -200, 0) is defined directly by its Root SceneComponent
  [PASS] CA-03 - Child SceneComponents combine Root World Location with their own Relative Z offsets
  [PASS] CA-04 - Moving Actor in World moves both Collision & Visual children in lockstep while Yield stays 5
  [PASS] CA-05 - Rotating Root Yaw=+90 deg swings child at Relative(+100,0,40) to World(500, 200, 60)
  [PASS] CA-06 - Swapping VisualMesh (Cone -> Sphere) & resizing it leaves HarvestZoneSphere radius=180cm untouched
  [PASS] CA-07 - Swapping VisualMesh does not disrupt ongoing TheitiYieldActorComponent state (5 -> 3 -> 1)
  [PASS] CA-08 - Yield ActorComponent rejects <= 0 extraction requests without mutating remaining shards
  [PASS] CA-09 - Final extraction clamps cleanly to last 1 remaining shard and flags IsDepleted=true
  [PASS] CA-10 - Depleted Yield ActorComponent safely refuses further harvest attempts (never goes negative)
  [PASS] CA-11 - Reuses TheitiYieldActorComponent on FallenDevouka Actor with independent state (12 -> 8)
  [PASS] CA-12 - Exposes Non-Uniform Root Scale trap: parent Scale.Z=0.2 shrinks child 180cm sphere down to 36cm!
  [PASS] CA-13 - Prevents self-attachment and ancestor cycle (Root attaching to its own Child)
  [PASS] CA-14 - Rejects attaching a child SceneComponent directly to a foreign Actor's component
  [PASS] CA-15 - 3-level tree (Root Z=20 -> Mesh RelZ=120, ScaleZ=2.4 -> Tip RelZ=50) lands at World Z=260cm
  [PASS] CA-16 - Lowering Mesh RelZ (120 -> 70) carries TipGlow down with it while sibling HarvestSphere stays at Z=110
  ---------------------------------------------------------------------
  SUMMARY: 16/16 CHECKS PASSED
  ```

---

### 20. Bài Tự Kiểm Tách Bạch "Hình Ảnh" Và "Phần Luật" Ngay Trên Một Thực Thể Bất Kỳ Trong Editor

Để chắc chắn anh đã ngấm sâu tư duy Composition trong Engine, khi đang mở project `DevourerSandbox` trên máy Windows, anh hãy thử mở nhân vật mẫu có sẵn của Template (ví dụ `BP_TopDownCharacter` hoặc `BP_ThirdPersonCharacter`) chỉ để **quan sát bảng `Components` của Epic Games thiết kế**:
- Anh sẽ mỉm cười nhận ra ngay cấu trúc kinh điển của chính các kỹ sư Epic:
  1. Đứng đầu cây là **`CapsuleComponent`** (Viên nang va chạm vật lý — **Phần Không gian / Va chạm**).
  2. Gắn làm con bên trong là **`Mesh`** (Bộ khung xương 3D con người — **Phần Hình ảnh trình bày**: anh có thay mô hình con người bằng mô hình bào tử `Duplio` bốn chân thì viên nang va chạm vẫn lăn mượt trên sàn!).
  3. Và nằm tách riêng ở đáy danh sách không có `Transform` là **`CharacterMovement`** (`Actor Component` thuần chức năng — **Phần Luật di chuyển / trọng lực**!).
-> Từ một mỏ tinh thể nhỏ bé của anh cho tới nhân vật chính của cả Engine đều tuân theo **đúng 1 quy luật Composition duy nhất**!

---

# CHẶNG 6 — PHẦN VI & VII. QUY TRÌNH PHỐI HỢP CÙNG AI THIẾT KẾ CÂY `COMPOSITION`, 8 BÀI TẬP THỰC CHIẾN & CHECKLIST NGHIỆM THU

### 21. Quy Trình Phối Hợp Cùng AI Ở Bài 044 (Yêu Cầu AI Vẽ Cây `Component Hierarchy` & Phân Vai Rõ Trước Khi Bắt Tay Tạo File!)

Trước khi tạo bất kỳ thực thể mới nào trong *Prototype of Devourer* (dù bằng Blueprint ở Phần 06 hay bằng C++ ở Phần 07), anh hãy tập thói quen bắt AI trình bày **Bản Thiết Kế Cây Thành Phần (*Component Composition Blueprint*)** ngắn gọn để anh duyệt kiến trúc trước:

#### Mẫu Prompt Chuẩn Giao AI Thiết Kế Cấu Trúc `Actor & Components`
> *"Anh đang học Bài 044 (Actor và các Component — Composition trong UE5) cho dự án `Prototype of Devourer`. Anh muốn dựng thực thể nháp `BP_MyceliumSafeNode` (Hạch rễ tạo vùng an toàn sinh học).*
> *Yêu cầu:*
> *1. Đề xuất sơ đồ cây `Components` chuẩn kỹ sư (giữ gốc `SceneRoot` có `Scale = (1, 1, 1)` để không làm méo vùng va chạm).*
> *2. Tách bạch rõ thành bảng 3 cột: Tên Component | Loại (`Scene Component` hay `Actor Component` thuần túy) | Thuộc Phần Hình Ảnh, Phần Không Gian Tương Tác hay Phần Luật Trạng Thái.*
> *3. Giải thích nếu tuần sau anh thay khối hình trụ placeholder của Hạch rễ bằng mô hình 3D gốc nấm xoắn thì những Component nào hoàn toàn không cần sửa.*
> *Giới hạn phạm vi: Chỉ thiết kế cấu trúc Component vừa đủ cho Bài 044, chưa viết hệ thống Overlap nâng cao hay C++ Macro."*

---

### 22. Bài Tập Thực Chiến (8 Bài A – H Có Đáp Án Đối Chiếu) & Checklist Nghiệm Thu Bài 044

#### Bài A (Phân loại chính xác `Actor` · `Scene Component` · `Actor Component` cho 6 thực thể/bộ phận của *Prototype of Devourer*)
Hãy xếp 6 mục dưới đây vào đúng 1 trong 3 nhóm (**`1. Actor`**, **`2. Scene Component`**, hoặc **`3. Actor Component` thuần túy**) và giải thích ngắn gọn lý do:
- `(a)` Tháp canh tuần tra của kẻ địch đặt ở cửa hầm (`InvaderWatchtower`).
- `(b)` Chùm đèn pha hình nón gắn trên đỉnh tháp canh quét xoay qua lại (`SpotlightCone`).
- `(c)` Bộ đếm thời gian hồi chiêu báo động và mức nhiệt quá tải của tháp canh (`OverheatCooldownLogic`).
- `(d)` Cá thể chiến binh bào tử người chơi đang điều khiển ngoài bản đồ (`DuplioWarrior`).
- `(e)` Bình máu & giáp sinh học dùng chung cho cả `Duplio`, `MyceliumNode` lẫn `InvaderWatchtower` (`BioHealthModule`).
- `(f)` Hộp cảm biến vùng nhặt vật phẩm quanh người `Duplio` (`PickupRangeSphere`).

<details>
<summary>👉 Bấm để xem lời giải Bài A</summary>

- **Nhóm `1. Actor` (Thực thể độc lập đứng tên ngoài `World / Outliner`):** **`(a) InvaderWatchtower`** và **`(d) DuplioWarrior`**.
- **Nhóm `2. Scene Component` (Bộ phận con CÓ vị trí/hướng xoay/kích thước 3D trên cây `Transform`):** **`(b) SpotlightCone`** (phải đặt ở tọa độ đỉnh tháp và có góc chiếu 3D) và **`(f) PickupRangeSphere`** (phải có tâm và bán kính không gian bám theo vị trí của `Duplio`).
- **Nhóm `3. Actor Component` thuần túy (Mô-đun dữ liệu & luật chức năng KHÔNG cần tọa độ 3D riêng):** **`(c) OverheatCooldownLogic`** và **`(e) BioHealthModule`** (tái sử dụng lắp xuyên qua cả sinh vật lẫn công trình!).
</details>

---

#### Bài B (Tính toán tọa độ `World Transform` trên cây phân cấp `Scene Component` 3 tầng!)
Cho một thực thể `BP_InvaderTurret` có cây `Scene Component` 3 tầng Cha -> Con -> Cháu như sau:
1. **Tầng 1 — `SceneRoot` (`RootComponent`):** Đặt ngoài màn chơi tại `World Location = (1000, 500, 0)`, `Rotation Yaw = 0°`, `Scale = (1.0, 1.0, 1.0)`.
2. **Tầng 2 — `TurretPillarMesh` (gắn vào `SceneRoot`):** `Relative Location = (0, 0, 200)`, `Relative Yaw = +90°`, `Relative Scale = (1.0, 1.0, 1.0)`.
3. **Tầng 3 — `SearchlightEmitter` (gắn làm con của `TurretPillarMesh`):** `Relative Location = (150, 0, 40)` *(nhô ra phía trước mặt trụ `150 cm` và cao thêm `40 cm`)*, `Relative Yaw = 0°`, `Relative Scale = (1.0, 1.0, 1.0)`.

Hãy tính chính xác:
1. Tọa độ thế giới `World Location (X, Y, Z)` của `TurretPillarMesh` và của `SearchlightEmitter`! *(Lưu ý: `TurretPillarMesh` đang xoay `Yaw = +90°` trong hệ bàn tay trái Unreal!)*
2. Nếu anh dịch cả Actor `BP_InvaderTurret` ngoài màn chơi thêm `+200 cm` theo trục `World X`, tọa độ mới của `SearchlightEmitter` là bao nhiêu?

<details>
<summary>👉 Bấm để xem lời giải Bài B</summary>

1. **Tính từ gốc xuống ngọn:**
   - **`TurretPillarMesh`:** `SceneRoot` chưa xoay (`Yaw = 0°`, `Scale = 1`) -> `World Location = (1000 + 0, 500 + 0, 0 + 200) = (1000, 500, 200)`, và hướng mặt thế giới của trụ hiện là **`World Yaw = +90°`** (nhìn sang hướng Đông `+Y`!).
   - **`SearchlightEmitter`:** Là con của `TurretPillarMesh` đang nhìn về hướng Đông (`Yaw = +90°`), nên khoảng nhô về phía trước nội tại `Relative X = +150 cm` của nó quay `+90°` sang trục **`World +Y`**!
     -> Độ lệch thế giới = `(0, +150, +40)`.
     -> `World Location` của `SearchlightEmitter` = `(1000 + 0, 500 + 150, 200 + 40)` = **`(1000, 650, 240)`**!
2. **Khi kéo cả Actor đi `+200 cm` theo `World X` (`SceneRoot` lên `1200, 500, 0`):**
   - Toàn bộ cây con cháu trượt theo đồng bộ -> `SearchlightEmitter` dời tới **`(1200, 650, 240)`**!
</details>

---

#### Bài C (Bắt bệnh thực tế: Vì sao quả cầu cảm biến `200 cm` lại co quắp còn `40 cm`?)
Một học viên tạo Actor bẫy mìn sinh học `BP_SporeMine`:
- Bạn ấy lấy luôn khối hình trụ `MineDiskMesh` làm `RootComponent` và chỉnh `Scale = (0.8, 0.8, 0.2)` để quả mìn trông dẹt như chiếc đĩa trên mặt đất.
- Sau đó bạn ấy bấm `+ Add -> Sphere Collision` (`Sphere Radius = 200.0 cm`, `Relative Scale = (1.0, 1.0, 1.0)`) làm con bên dưới `MineDiskMesh`.
Khi chạy thử, kẻ địch phải giẫm sát tận tâm mìn (cách chưa tới `40 cm`!) quả mìn mới nhận diện, thay vì bán kính `2 mét` (`200 cm`) như mong đợi!

1. Giải thích phép nhân toán học nào đã bóp nghẹt bán kính `200 cm` xuống `40 cm`?
2. Sửa lại cây `Components` thế nào để đĩa mìn vẫn dẹt `(0.8, 0.8, 0.2)` mà quả cầu cảm biến vẫn giữ trọn bán kính `200 cm`?

<details>
<summary>👉 Bấm để xem lời giải Bài C</summary>

1. **Nguyên nhân toán học:** Quả cầu `Sphere Collision` làm con của `MineDiskMesh` nên bị nhân thừa `Parent Scale = (0.8, 0.8, 0.2)` -> `World Scale` của quả cầu bị ép thành `(0.8, 0.8, 0.2)`. Vì `USphereComponent` tính bán kính thế giới theo trục có hệ số co nhỏ nhất (`min(0.8, 0.8, 0.2) = 0.2`), bán kính thực tế tụt xuống chỉ còn **`200 cm × 0.2 = 40 cm`**!
2. **Cách sửa chuẩn:** Đưa một thành phần **`Scene` rỗng (`SceneRoot`)** có **`Scale = (1.0, 1.0, 1.0)`** lên đứng đầu làm `RootComponent`; sau đó gắn `MineDiskMesh (Scale 0.8, 0.8, 0.2)` và `TriggerSphere (Radius 200, Scale 1, 1, 1)` làm **hai nhánh con ngang hàng** trực tiếp dưới `SceneRoot`!
</details>

---

#### Bài D (Chỉ ra Phần Hình Ảnh và Phần Luật + Chứng minh tính độc lập khi Thay Áo 3D!)
Trong thực thể **`BP_TheitiResourceCluster`** gồm 4 thành phần (`SceneRoot`, `CrystalVisualMesh`, `HarvestZoneSphere`, `BP_Comp_TheitiYield`):
Giả sử hôm nay họa sĩ 3D bàn giao mô hình cụm tinh thể thật `SM_Theiti_FinalArt` (nhưng lúc xuất file từ phần mềm 3D họa sĩ vẽ hơi nhỏ và quay ngược mặt `180°`, nên cần chỉnh lại `Scale = (2.5, 2.5, 2.5)` và `Yaw = 180°`).
1. Anh mở `BP_TheitiResourceCluster` lên và **chỉ chỉnh duy nhất Component nào**?
2. Giải thích vì sao sau khi chỉnh `Scale = 2.5` và `Yaw = 180°` ở bước 1, bán kính thu hoạch `180 cm` và hàm `TryExtractShards` không cần sửa lại một con số nào!

<details>
<summary>👉 Bấm để xem lời giải Bài D</summary>

1. **Chỉ chỉnh duy nhất nhánh Phần Hình Ảnh `CrystalVisualMesh`:** Đổi thuộc tính `Static Mesh` sang `SM_Theiti_FinalArt`, gõ `Relative Scale = (2.5, 2.5, 2.5)` và `Relative Rotation Yaw = 180°` trên riêng `CrystalVisualMesh`.
2. **Vì sao Phần Luật không hề suy suyển:**
   - `HarvestZoneSphere` là nhánh anh em ngang hàng dưới `SceneRoot (1, 1, 1)`, không phải con của `CrystalVisualMesh`, nên `Scale = 2.5` của hình ảnh không làm phình vùng thu hoạch `180 cm`.
   - `BP_Comp_TheitiYield` là `Actor Component` thuần logic độc lập hoàn toàn với tài sản hiển thị `Static Mesh`, nên mọi biến trữ lượng và hàm `TryExtractShards` giữ nguyên `100%` hành vi!
</details>

---

#### Bài E (So sánh hai phương án tái sử dụng: Kế thừa `Child Blueprint` vs Ghép thành phần `Actor Component`)
Hãy kết hợp kiến thức **Bài 043 (`Child Blueprint`)** và **Bài 044 (`Actor Component`)** để chọn phương án thiết kế đúng nhất cho 2 bài toán sau:
1. **Bài toán 1:** Anh đã có `BP_TheitiResourceCluster` (đủ hình khối tinh thể, vòng cầu thu hoạch, bộ đếm trữ lượng `5` mảnh). Anh muốn tạo nhanh một biến thể cùng họ là **"Mỏ Tinh Thể Khổng Lồ (`BP_TheitiResourceCluster_Giant`)"** có cấu trúc y hệt nhưng hình tinh thể to gấp đôi và trữ lượng `15` mảnh.
2. **Bài toán 2:** Anh có 3 loại thực thể khác hẳn bản chất nhau: **Chiến binh `BP_Duplio`** (nhân vật di động), **Hạch rễ `BP_MyceliumNode`** (công trình sinh học đứng yên), và **Thùng nhiên liệu `BP_InvaderFuelBarrel`** (đạo cụ phát nổ) — cả 3 đều cần khả năng **"Nhận sát thương, trừ máu an toàn trong `[0, MaxHP]` và báo hiệu khi máu chạm `0`"**.

<details>
<summary>👉 Bấm để xem lời giải Bài E</summary>

1. **Bài toán 1 -> Dùng `Child Blueprint Class` (Bài 043):** Vì *Mỏ Tinh Thể Khổng Lồ* thực sự **LÀ một loại (`is-a`)** `BP_TheitiResourceCluster` chỉ khác bộ thông số kích thước và trữ lượng mặc định.
2. **Bài toán 2 -> Dùng `Composition` với `Actor Component` (`BP_Comp_BioHealth` — Bài 027 & 044):** Vì nhân vật, căn cứ và thùng xăng **KHÔNG cùng một họ kế thừa**, nhưng cả ba đều **CÓ CHỨA (`has-a`)** quy tắc quản lý điểm máu! Đóng gói `BP_Comp_BioHealth` thành một `Actor Component` giúp gắn vào cả 3 họ Actor mà không ép chúng chung một cây phả hệ méo mó!
</details>

---

#### Bài F (Xử lý lỗi vô hình khi kiểm thử: Vòng cầu va chạm biến mất khi bấm `Play`!)
Anh vừa gắn `HarvestZoneSphere` (`Sphere Radius = 220 cm`) vào `BP_MyceliumNode`. Trong cửa sổ thiết kế thấy rõ đường tròn màu cam rất đẹp, nhưng vừa bấm `Play (Alt + P)` điều khiển nhân vật chạy lại gần để căn khoảng cách bằng mắt thì đường tròn cam biến mất tăm!
Nêu **2 cách chính quy** trong Unreal để làm hiện rõ vòng cầu va chạm đó ngay trong lúc đang chạy `Play`!

<details>
<summary>👉 Bấm để xem lời giải Bài F</summary>

1. **Cách 1 (Thiết lập thuộc tính trên Component):** Chọn `HarvestZoneSphere` trong `Blueprint Editor` -> trên bảng `Details` tìm mục *Rendering* -> **BỎ TÍCH `[ ] Hidden in Game`** -> `Compile & Play`.
2. **Cách 2 (Lệnh Console gỡ lỗi trực tiếp khi đang `Play`):** Nhấn phím **`~`** mở thanh lệnh Console và gõ **`show collision`** (`Enter`) để bật hiển thị toàn bộ khung hình học va chạm trong màn chơi!
</details>

---

#### Bài G (Viết hàm C++20 kiểm toán kiến trúc `WorldActor` — Bắt sống lỗi `Root` méo `Scale`!)
Dựa trên lớp `WorldActor` và `SceneComponentNode` ở **Lab 02**, hãy viết một hàm kiểm định kiến trúc tự động:
`bool IsActorHierarchyCleanForGameplay(const devourer::ue_comp::WorldActor& actor)`
trả về `true` khi và chỉ khi thỏa mãn đồng thời **3 điều kiện bất biến**:
1. `actor.RootComponent() != nullptr` (Actor đã có gốc không gian).
2. `actor.RootComponent()->HasUniformWorldScale()` là `true` (Gốc không bị kéo `Scale` lệch trục gây méo các nhánh va chạm con!).
3. `actor.YieldLogic() != nullptr` (Actor tài nguyên đã được gắn đầy đủ mô-đun luật trữ lượng).

<details>
<summary>👉 Bấm để xem lời giải chuẩn C++20 Bài G</summary>

```cpp
bool IsActorHierarchyCleanForGameplay(
    const devourer::ue_comp::WorldActor& actor) {
    const auto* root{actor.RootComponent()};
    if (root == nullptr) {
        return false;
    }
    if (!root->HasUniformWorldScale()) {
        return false; // Chan ngay loi Root Scale lech truc bop meo Collision con!
    }
    if (actor.YieldLogic() == nullptr) {
        return false;
    }
    return true;
}
```
</details>

---

#### Bài H (Phản biện thiết kế khi review gợi ý của AI)
Anh nhờ AI thiết kế thực thể `BP_TheitiResourceCluster`. AI trả lời:
> *"Cách nhanh nhất là bạn đừng tạo `SceneRoot` và cũng đừng tạo `Actor Component` làm gì cho tốn thêm file. Hãy lấy luôn khối `Cone` làm `RootComponent`, bóp dẹt `Cone` thành `(0.4, 1.5, 2.0)`, gắn `SphereCollision` làm con bên dưới `Cone`, rồi viết thẳng 15 node trừ số mảnh vào trong `Level Blueprint` nhé!"*

Bằng nội lực của Bài 043 và Bài 044, anh hãy chỉ ra **3 lỗi kiến trúc nghiêm trọng** trong lời khuyên "nhanh nhất" kia!

<details>
<summary>👉 Bấm để xem lời giải Bài H</summary>

1. **Lỗi 1 (Phá hỏng hình học vùng va chạm):** Lấy khối `Cone` có tỷ lệ méo `(0.4, 1.5, 2.0)` làm `RootComponent` rồi gắn `SphereCollision` làm con sẽ làm quả cầu va chạm bị co bán kính theo trục nhỏ nhất `0.4x`, đồng thời mỗi lần thay đổi tỷ lệ hình ảnh lại làm nhảy lung tung vùng va chạm!
2. **Lỗi 2 (Vi phạm tách trách nhiệm & tái sử dụng Component):** Không tách mô-đun trữ lượng thành `Actor Component` khiến luật trừ tài nguyên không thể gắn sang các thực thể khác như `BP_FallenDevoukaRemnant`.
3. **Lỗi 3 (Nhốt chết logic vào `Level Blueprint` — Bài 043):** Viết luật trừ mảnh của mỏ vào `Level Blueprint` làm mỏ tài nguyên mất hoàn toàn tính đóng gói tự chủ, không thể đặt thêm bản thể mới tự chạy hay mang sang màn chơi thứ 2!
</details>

---

### Bảng Checklist Tự Kiểm Nghiệm Thu Bài 044

Trước khi bước sang nửa sau của Phần 06 (**Bài 045 — `Mesh, Material và Collision cơ bản`**), anh tự tích kiểm 6 tiêu chí hoàn thành sau:

- [ ] **Phân biệt dứt khoát `Actor` và `Component`:** Hiểu `Actor` là thực thể độc lập hiện diện trong `World / Outliner`, còn `Component` là mô-đun bộ phận sống bên trong `Actor` theo đúng nguyên lý **Composition (Bài 027)**.
- [ ] **Tách rõ `Scene Component` với `Actor Component` thuần túy:** Biết `Scene Component` có `Transform` tạo cây phân cấp Cha–Con (bắt đầu từ `RootComponent` định vị cho cả `Actor`), còn `Actor Component` không có `Transform` chỉ gói dữ liệu & luật chức năng.
- [ ] **Giữ kỷ luật Gốc `SceneRoot` trung tính `Scale (1, 1, 1)`:** Luôn đặt nhánh Hình ảnh và nhánh Va chạm làm anh em ngang hàng dưới `SceneRoot` để không bao giờ dính bẫy truyền `Scale` méo mó xuống hộp va chạm con.
- [ ] **Chỉ tay rành mạch Phần Hình Ảnh và Phần Luật:** Nhìn vào `BP_TheitiResourceCluster` (hoặc bất kỳ Actor nào của Engine), tách bạch chính xác đâu là thành phần vẽ hình, đâu là thành phần vùng va chạm và đâu là thành phần luật trạng thái.
- [ ] **Kiểm chứng đổi hình khối mà logic giữ nguyên `100%`:** Đã tự tay thay đổi `Static Mesh` và tỷ lệ/góc xoay của nhánh hình ảnh mà vùng tương tác cùng luật rút tài nguyên không phải sửa một chi tiết nào.
- [ ] **Làm chủ thao tác cây `Components` & hiển thị va chạm:** Biết click chọn đúng cha trước khi bấm `+ Add` và biết bật hiển thị vùng va chạm (`Hidden in Game` / `show collision`) để kiểm chứng bằng mắt thực tế.

---

> 🚀 **Điểm đến tiếp theo — Bài 045: MESH, MATERIAL VÀ COLLISION CƠ BẢN (Thổi Hồn Phát Quang Sinh Học Cho Tinh Thể `Theiti` & Hiểu Thấu Sự Thật: *"Hình Ảnh Đẹp Không Đồng Nghĩa Với Va Chạm Đúng"*!)**
> Anh đã đi qua trọn vẹn 4 bài đầu tiên của Phần 06 (`041 -> 044`), nắm gọn từ Toolchain, Không gian 3D, Luồng thực thi Blueprint cho tới Kiến trúc lắp ghép `Actor & Component`! Ở **Bài 045**, chúng ta sẽ đi sâu vào 3 lớp áo vật lý của một vật thể 3D: **`Mesh`** (lưới hình dáng), **`Material`** (bề mặt phát sáng xanh lục huyền ảo của `Theiti` và `Devouka` giữa hầm tối!) và **`Collision`** (lớp vỏ tương tác vật lý chặn đường hoặc cho đi xuyên qua) — để không bao giờ mắc ảo giác nhìn thấy bức tường đẹp trước mặt mà nhân vật lại... đi xuyên qua như bóng ma!
