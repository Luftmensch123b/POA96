# PATH OF AWAKENING — BÀI 042: EDITOR, LEVEL VÀ TRANSFORM
**Làm Chủ Bốn Khung Nhìn Cốt Lõi Của Unreal Editor (`Viewport` · `Outliner` · `Details` · `Content Browser`) · Tam Giác Bản Chất `Level` (`.umap`) – `Asset` (`.uasset`) – `Instance` (Phân Biệt Sửa Khuôn Gốc Với Sửa Bản Thể Trong Cảnh) · Hệ Trục Tọa Độ Bàn Tay Trái `Z-Up` (`R-G-B = X-Y-Z`) & Đơn Vị Chuẩn (`1 UU = 1 cm`) · Giải Phẫu `Transform` (`Location`, `Rotation`, `Scale`), Tâm `Pivot`, Bắt Lưới `Snapping` & `Local Space` So Với `World Space` · Dựng Hầm Trú Ẩn Greybox Đặt Mốc Tinh Thể `Theiti` Placeholder**

- **Vị trí trong lộ trình POA96:** Phần 06 — Unreal Editor và bản chạy đầu tiên (*Làm quen công cụ — Bài thứ 2/8 của Phần 06 (`Bài 042/096`), bước trực tiếp vào bên trong giao diện Unreal Editor sau khi đã khóa xong Toolchain & Project C++ đầu tiên ở Bài 041!*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — Dựng căn hầm trú ẩn sinh học đầu tiên **`Lvl_DevourerShelter_01`** bằng các khối hình học đơn giản (*Greybox / Blockout*), đặt hạch rễ trung tâm `MyceliumNode` cùng các mốc tinh thể lõi tái sinh **`Theiti` placeholder** và thử nghiệm đổi bố cục vách chắn đèn pha `Invader` **mà chưa thêm bất kỳ hệ thống code/Blueprint gameplay nào**.
- **Kiến thức tiền đề dùng lại:**
  - **Bài 041:** Project Unreal C++ `DevourerSandbox` đã mở và build lại được; đã biết vị trí của `Content/` và `Config/` trên ổ đĩa.
  - *(Liên hệ trực quan từ nền C++ Bài 019 & 025)*: Khái niệm **Bản định nghĩa khuôn dùng chung** so với **Từng đối tượng cụ thể có trạng thái riêng** — chìa khóa vàng giúp anh hiểu thấu `Asset` vs `Instance` chỉ trong 30 giây!
- **Đích cần đạt của Bài 042 (`Làm quen công cụ`):**
  1. Điều hướng tự tin qua **4 khung cửa sổ trụ cột** của Unreal Editor (`Viewport`, `Outliner`, `Details`, `Content Browser`) mà không bị ngộp trước hàng chục biểu tượng phụ hay sợ bay lạc camera trong không gian 3D.
  2. Phân biệt rạch ròi **`Level`**, **`Asset`** và **`Instance`**: giải thích chính xác vì sao sửa thông số trên bảng `Details` chỉ ảnh hưởng **1 `Instance` đang chọn**, còn mở sửa `Asset` gốc trong `Content Browser` sẽ làm thay đổi **mọi `Instance` dùng chung khuôn đó**.
  3. Đọc và tính toán chuẩn xác bộ ba **`Transform` (`Location`, `Rotation`, `Scale`)** theo đơn vị **`1 UU = 1 cm`**, hiểu rõ vai trò của điểm tâm **`Pivot`**, bậc lưới **`Snapping`** và sự khác biệt cơ học giữa **`World Space`** với **`Local Space`**.
  4. Tự tay dựng được một căn phòng bằng khối đơn giản, đặt các mốc tinh thể `Theiti` placeholder, thử xoay chuyển đổi bố cục và **xác định đúng vị trí cùng tỷ lệ kích thước thực tế của ba vật thể bất kỳ trong cảnh**.

> [!IMPORTANT]
> **Minh bạch môi trường kiểm chứng (`Beo × Trang`):**
> - **Lab 01 (Thao tác thực địa trên Unreal Editor):** Được biên soạn thành kịch bản chi tiết tới từng phím tắt và con số tọa độ `(X, Y, Z)` để anh thực hành trực tiếp trên project `DevourerSandbox` ở máy **Windows + Unreal Engine 5** của anh.
> - **Lab 02 (Công cụ C++20 kiểm toán toán học `Transform` & `Asset vs Instance`):** Để chứng minh toàn bộ con số trên bảng `Details` của Editor hoạt động đúng theo cơ chế cấu trúc dữ liệu và hình học 3D trong C++, em đã viết và **trực tiếp biên dịch, chạy kiểm chứng thực tế `16/16 PASS` (`Debug` / `Release -O2` / `ASan+UBSan+LSan`)** bộ công cụ `ue_level_transform_verifier` ngay trên máy chủ!

---

## Bản đồ 6 Chặng Tự Học — Bài 042

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :---: | :---: |
| **Chặng 1** | **Phần I** | Tước bỏ sự choáng ngợp giao diện: làm chủ **Bốn Khu Vực Cốt Lõi** (`Viewport`, `Outliner`, `Details`, `Content Browser`), lái camera bay 3D, phím cứu mạng **`F`**, bẫy ẩn con mắt `Outliner` & kỷ luật **`Save All (Ctrl+Shift+S)`** | `01 – 04` | ~25 phút |
| **Chặng 2** | **Phần II** | Tam giác bản chất **`Level` (`.umap`) – `Asset` (`.uasset`) – `Instance`**; đối chiếu cơ học **Sửa 1 `Instance` vs Sửa `Asset` gốc**; cách tạo Level riêng không phá hỏng Map mẫu & cạm bẫy sửa cảnh khi chưa tắt chế độ `Play` | `05 – 08` | ~25 phút |
| **Chặng 3** | **Phần III** | Hệ trục bàn tay trái **`Z-Up` (`R-G-B = X-Y-Z`)**, đơn vị **`1 UU = 1 cm`**, công thức đổi `Scale` sang kích thước mét thật, bẫy tâm **`Pivot`** (cách đặt vật khít sàn + phím `End`), bậc lưới **`Snapping`** & **`World Space` vs `Local Space`** | `09 – 12` | ~30 phút |
| **Chặng 4** | **Phần IV** | Triết lý dựng phòng **Greybox / Blockout** (vì sao khóa cứng *"chưa thêm gameplay"* ở Bài 042); bản vẽ kỹ thuật hầm `Lvl_DevourerShelter_01` kèm mốc `MyceliumNode` + `Theiti`; nhân bản `Alt + Kéo` đổi bố cục & 5 lỗi không gian kinh điển | `13 – 16` | ~25 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** **Lab 01** (6 bước dựng hầm & đổi bố cục trên Unreal Editor) + **Lab 02** (Project C++20 `3` file kiểm định `Asset vs Instance`, `Pivot Grounding` và phép dịch chuyển `Local/World Space` đạt `16/16 PASS`) | `17 – 20` | ~30 phút |
| **Chặng 6** | **Phần VI & VII** | Quy trình nhờ AI giải thích thao tác Editor & lên bảng tọa độ Blockout đúng phạm vi, 8 bài tập thực chiến (đọc vị trí/tỷ lệ 3 vật thể, tính `Z` khít sàn, truy vết `Local Space`, bắt lỗi `Z-Fighting` / `BAD size`) & Checklist nghiệm thu | `21 – 22` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. BỐN KHUNG CỬA SỔ CỐT LÕI CỦA UNREAL EDITOR & NGHỆ THUẬT LÁI CAMERA 3D KHÔNG BAO GIỜ LẠC ĐƯỜNG

### 01. Lần Đầu Mở Unreal Editor: Đừng Nhìn `50` Nút Bấm, Hãy Chỉ Nhìn Đúng `"Bốn Khu Vực Cốt Lõi"`!

Khi cửa sổ Unreal Editor của project `DevourerSandbox` mở lên lần đầu tiên, phản ứng tự nhiên của hầu hết người mới là... hơi ngợp! Trên màn hình có hàng chục thanh menu, biểu tượng đèn, máy quay, đám mây, khung lưới 3D.
Nhưng bí mật của mọi kỹ sư làm game lâu năm là: **`90%` thời gian dựng cảnh và kiểm tra vật thể của anh chỉ xoay quanh đúng 4 khu vực duy nhất (*The Big Four Panels*)**! Toàn bộ các nút râu ria khác anh cứ tạm coi như chưa tồn tại ở Bài 042 hôm nay.

Hãy nhìn luồng chảy một chiều cực kỳ mạch lạc giữa **4 khu vực cốt lõi** này:

```mermaid
flowchart LR
    CB["1. CONTENT BROWSER (Đáy màn hình - Ctrl+Space): Kho chứa các khuôn mẫu gốc (Asset)"]
    VP["2. VIEWPORT (Chính giữa màn hình): Sân khấu không gian 3D của màn chơi hiện tại (Level)"]
    OL["3. OUTLINER (Góc trên bên phải): Sổ điểm danh mọi bản thể (Instance) đang có trong sân khấu"]
    DT["4. DETAILS (Góc dưới bên phải): Bảng thông số riêng của ĐÚNG 1 bản thể đang được chọn"]

    CB -- "Kéo thả khuôn ra cảnh" --> VP
    VP -- "Tự động ghi danh vào" --> OL
    OL -- "Bấm chọn 1 tên" --> DT
    VP -- "Click chọn 1 vật thể" --> DT
```

| Khu vực | Nằm ở đâu theo mặc định? | Một câu tóm gọn bản chất | Nếu lỡ tay bấm dấu `X` tắt mất khung này thì mở lại ở đâu? |
| :--- | :--- | :--- | :--- |
| **1. `Viewport`** | Khung cửa sổ 3D lớn nhất ở trung tâm | "Ống kính mắt thần" nhìn thẳng vào không gian 3D của màn chơi hiện tại, nơi anh bay lượn, đặt vật thể và bấm `Play` đi thử. | Menu trên cùng: **`Window -> Viewports -> Viewport 1`** *(hoặc `Window -> Load Layout -> Default Editor Layout` để khôi phục toàn bộ bố cục gốc trong 1 giây!)* |
| **2. `Outliner`** | Khung danh sách ở góc trên bên phải | "Tờ giấy điểm danh" liệt kê tên mọi vật thể (*Instance*) đang tồn tại trong màn chơi hiện mở (kể cả những vật vô hình như Đèn, Điểm hồi sinh `PlayerStart`, Bầu trời). | Menu trên cùng: **`Window -> Outliner -> Outliner 1`** |
| **3. `Details`** | Khung thông số ở góc dưới bên phải (ngay dưới `Outliner`) | "Bảng điều khiển cá nhân": Hễ anh click chọn vật thể nào ở `Viewport` hoặc `Outliner`, bảng `Details` lập tức hiển thị tọa độ `Transform`, hình khối, vật liệu của riêng vật đó! | Menu trên cùng: **`Window -> Details -> Details 1`** |
| **4. `Content Browser`** *(hoặc `Content Drawer`)* | Ngăn kéo nằm sát đáy dưới cùng màn hình | "Nhà kho tổng" hiển thị trực tiếp các thư mục và tệp `.uasset` / `.umap` nằm trong thư mục **`Content/`** trên ổ cứng mà anh đã học ở Bài 041! | Nhấn tổ hợp phím cực nhạy **`Ctrl + Space`** để bật ngăn kéo `Content Drawer` lên (và bấm nút **`Dock in Layout`** ở góc phải ngăn kéo nếu muốn ghim cố định nó luôn trên màn hình!). |

*(Thêm 1 khung nhỏ tiện lợi ở bên trái nếu anh muốn kéo nhanh khối vuông/trụ mẫu: vào **`Window -> Place Actors`** — khung này cho sẵn nhóm **`Shapes`** gồm `Cube`, `Sphere`, `Cylinder`, `Cone`, `Plane` để kéo thẳng ra `Viewport` trong 1 giây!).*

---

### 02. Làm Chủ Điều Hướng Camera Trong `Viewport` & Phím Cứu Mạng `"F"` (*Focus*) Khi Lỡ Bay Lạc Vào Hư Không

Nếu chưa quen tay lái camera trong `Viewport`, người mới rất dễ kéo chuột một cái văng tuốt lên chín tầng mây, nhìn xuống toàn một màu xám xịt hoặc đen thui rồi toát mồ hôi tưởng mình vừa xóa mất cả màn chơi!
Chỉ cần tập đúng **tư thế lái máy bay chuẩn của Unreal** trong 2 phút dưới đây, đôi tay anh sẽ điều khiển không gian 3D mượt như chơi game:

1. **Chế độ Bay Tự Do (*Fly Mode* — dùng `95%` thời gian):**
   - **Tay phải giữ chặt nút `Chuột Phải` (`Right Mouse Button`)** bên trong khung `Viewport` -> di chuột để xoay cổ nhìn quanh 360 độ.
   - **Trong lúc vẫn đang giữ `Chuột Phải`**, tay trái bấm các phím giống hệt game hành động PC:
     - **`W` / `S`**: Bay tiến tới trước / lùi lại sau theo hướng mắt đang nhìn.
     - **`A` / `D`**: Bay ngang sang trái / sang phải.
     - **`E` / `Q`**: Bay thẳng đứng **lên cao (`E`)** / hạ thẳng đứng **xuống thấp (`Q`)**.
   - **Mẹo vàng điều chỉnh tốc độ bay:** Ngay trong lúc đang giữ `Chuột Phải`, anh **lăn con lăn chuột giữa (`Mouse Wheel`)** lên trước để bay vọt nhanh qua cả căn phòng lớn, hoặc lăn lùi xuống để bay chậm rề rề khi cần căn sát mép một mảnh tinh thể `Theiti` nhỏ! (Hoặc bấm biểu tượng hình chiếc Máy quay ở góc phải trên `Viewport` để chỉnh thanh trượt `Camera Speed`).
2. **Phím Cứu Mạng Số 1 — Phím `"F"` (`Focus Selected`):**
   - Bất cứ khi nào anh lỡ bay vọt đi quá xa không còn thấy căn phòng đâu nữa: **Bình tĩnh bỏ tay khỏi chuột -> nhìn sang bảng `Outliner` bên phải -> click chuột trái vào tên mặt sàn (ví dụ `Floor` hoặc `PlayerStart`) -> gõ đúng 1 phím `F` trên bàn phím!**
   - Tức khắc camera sẽ dịch chuyển tức thời bay về đặt vật thể đó nằm gọn gàng ngay chính giữa màn hình của anh! (Khi đang giữ phím **`Alt + Chuột Trái`** kéo quanh vật vừa bấm `F`, camera sẽ xoay tròn quỹ đạo *Orbit* quanh đúng tâm vật đó để anh soi mọi góc cạnh!).
3. **Chuyển đổi giữa Góc nhìn Phối cảnh 3D (`Perspective`) và Bản vẽ Mặt bằng Phẳng (`Top / Front / Left`):**
   - Ở góc trên bên trái của `Viewport` có nút chữ **`Perspective`**. Bấm vào đó anh có thể chuyển sang **`Top`** (nhìn thẳng từ trần nhà xuống như bản đồ chiến thuật 2D — cực chuẩn để xếp tường vuông vức!), **`Front`** hoặc **`Left`** (nhìn ngang để kiểm tra xem chân vật thể đã chạm khít mặt sàn chưa hay đang bị chìm/lơ lửng!), rồi bấm lại **`Perspective`** (`Alt + G`) để quay về không gian 3D có ánh sáng đầy đủ!

---

### 03. Bảng `Outliner` & Bảng `Details` — Kỷ Luật Tổ Chức Cây Cảnh Và Cạm Bẫy `"Nhắm Con Mắt Trong Outliner"`

Khi anh kéo 20 khối hộp vào dựng một căn hầm mà cứ để mặc định tên `Cube`, `Cube2`, `Cube3`... đến `Cube20`, chỉ 10 phút sau chính anh cũng không biết `Cube14` là bức tường phía Bắc hay cái bệ đặt `Theiti`!

Hãy rèn ngay **3 thói quen gọn gàng của Level Designer chuyên nghiệp**:
1. **Đổi tên rõ nghĩa ngay khi đặt vật (`F2`):** Chọn vật thể trong `Outliner` -> bấm **`F2`** đặt tên theo cấu trúc `<VaiTrò>_<TênCụThể>` (ví dụ: `Floor_Main`, `Wall_North`, `MyceliumNode_Hub_01`, `Theiti_Shard_01`). *(Lưu ý nhỏ: Tên hiển thị này gọi là `Actor Label` dùng cho con người đọc dễ dàng trong `Outliner`, nên có dấu gạch dưới `_` thoải mái!).*
2. **Gom nhóm vào Thư mục ảo (`Folders` trong `Outliner`):** Bấm biểu tượng **Hình Thư Mục có dấu `+`** ở góc trên bảng `Outliner` để tạo các ngăn gọn gàng như:
   - `01_Shelter_Structure` *(chứa sàn, trần, tường, cột)*
   - `02_Theiti_Landmarks` *(chứa hạch rễ `MyceliumNode` và các mốc tinh thể `Theiti`)*
   - `03_Lighting_And_Spawn` *(chứa đèn và `PlayerStart`)*
3. **Cảnh giác Cạm Bẫy Kinh Điển #1 — Biểu tượng "Con Mắt" trong `Outliner`:**
   - Cạnh mỗi dòng trong `Outliner` có biểu tượng **Con Mắt** (phím tắt **`H`** để ẩn tạm vật đang chọn, **`Ctrl + H`** để hiện lại tất cả!).
   - Rất nhiều người mới bấm tắt Con Mắt của một bức tường chắn để nhìn vào bên trong phòng cho thoáng, sau đó quên bật lại rồi bấm **`Play (Alt + P)`** chạy thử... và ngơ ngác thấy **trong lúc chơi game bức tường đó VẪN HIỆN LÊN CHẶN ĐƯỜNG NHƯ THƯỜNG**!
   - **Bản chất cần nhớ:** Con Mắt trong `Outliner` **CHỈ ẩn tạm thời cho mắt người thiết kế dễ nhìn trong Editor**, hoàn toàn không xóa và không ẩn vật thể đó trong thế giới game thật! *(Muốn một vật vô hình thật sự khi chạy game như một hộp kích hoạt bẫy tàng hình, người ta dùng thuộc tính `Actor Hidden In Game` nằm trong bảng `Details`, chứ không phải con mắt ở `Outliner`!).*

Ở ngay bên dưới `Outliner` là bảng **`Details`**. Hai vũ khí lợi hại nhất trên bảng `Details` mà người mới thường bỏ sót là:
- **Ô tìm kiếm `Search Details` ở ngay đầu bảng:** Bảng `Details` có hàng trăm thông số; thay vì cuộn chuột mỏi tay, muốn tìm thông số ẩn hiện hay bóng đổ, anh chỉ cần gõ 3 chữ cái (ví dụ `hidden` hoặc `scale`) vào ô `Search` là mọi mục không liên quan biến mất, chỉ còn đúng dòng anh cần!
- **Mũi tên cong màu vàng `Reset to Default`:** Bất cứ thông số nào anh vừa lỡ gõ lệch khỏi giá trị gốc mặc định, bên phải dòng đó sẽ sáng lên một **mũi tên cong nhỏ màu vàng**. Bấm vào mũi tên vàng đó 1 cái, giá trị lập tức quay về mặc định chuẩn xác (`Location -> 0`, `Rotation -> 0`, `Scale -> 1.0`)!

---

### 04. Kho Tài Sản `Content Browser` (`Ctrl + Space`) & Khác Biệt Sống Còn Giữa `Ctrl + S` Và `Ctrl + Shift + S` (*Save All*)

Ở Bài 041, anh đã biết trong thư mục gốc `D:\UEProjects\DevourerSandbox\` có thư mục **`Content/`** thuộc **Tứ Trụ Nguồn Gốc**.
Khi nhìn vào khung **`Content Browser`** ở đáy Editor, thư mục gốc mang tên **`All -> Content`** (trong đường dẫn nội bộ của Engine đôi khi hiển thị dưới bí danh **`/Game/...`**) chính là tấm gương phản chiếu 1-1 của thư mục `D:\UEProjects\DevourerSandbox\Content\` đó!
- Anh tạo thư mục `Devourer` rồi tạo tiếp `Maps` bên trong `Content Browser` -> trên ổ cứng Windows lập tức xuất hiện `D:\UEProjects\DevourerSandbox\Content\Devourer\Maps\`.
-*(Cảnh báo vàng: Khi muốn đổi tên hoặc di chuyển một file tài sản `.uasset` sang thư mục khác, **LUÔN LUÔN kéo và đổi tên BÊN TRONG `Content Browser` của Unreal Editor**, TUYỆT ĐỐI KHÔNG tự ý cắt/dán/đổi tên file `.uasset` bên ngoài Windows File Explorer, vì bên ngoài Windows Explorer sẽ làm đứt toàn bộ dây tham chiếu giữa màn chơi với tài sản đó!).*

Và hãy ghi nhớ **Kỷ luật Lưu Bài** khác hẳn với Microsoft Word:
- Trong Unreal, một màn chơi Level là 1 file `.umap`, mỗi vật liệu hay mô hình riêng lại là 1 file `.uasset` độc lập. Bất kỳ file nào vừa bị chỉnh sửa mà chưa ghi xuống đĩa cứng đều sẽ hiện một **dấu hoa thị nhỏ `*`** ở góc dưới biểu tượng của nó trong `Content Browser` (và trên tab tên Level ở góc trái trên).
- Nếu anh chỉ bấm **`Ctrl + S`**, Editor **chỉ lưu riêng file màn chơi Level hiện tại**, bỏ lại các Asset khác vẫn còn dấu `*` chưa lưu!
- **Phản xạ chuẩn của dân Unreal:** Luôn bấm **`Ctrl + Shift + S` (`File -> Save All`)** (hoặc nút `Save All` trong `Content Browser`) để ghi toàn bộ cả Level lẫn mọi Asset có dấu `*` xuống ổ cứng an toàn!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> Anh đang xoay xem căn hầm trong `Viewport` thì lỡ tay trượt chuột bay vọt đi đâu mất, màn hình chỉ còn một màu xám xịt trống trơn. Trong bảng `Outliner` vẫn thấy đầy đủ tên `Floor_Main` và `Theiti_Shard_01`.
> Thay vì xóa màn chơi làm lại, anh thực hiện đúng **2 thao tác nào** trong vòng 2 giây để đưa camera quay thẳng về trước mặt `Theiti_Shard_01`?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> 1. Click chuột trái chọn dòng **`Theiti_Shard_01`** trong bảng **`Outliner`** ở góc trên bên phải.
> 2. Nhấn phím **`F` (`Focus Selected`)** trên bàn phím -> camera trong `Viewport` lập tức bay thẳng về đặt `Theiti_Shard_01` ngay chính diện khung nhìn!
> </details>

---

# CHẶNG 2 — PHẦN II. TAM GIÁC BẢN CHẤT `LEVEL` · `ASSET` · `INSTANCE` — PHÂN BIỆT SỬA KHUÔN GỐC VỚI SỬA BẢN THỂ TRONG CẢNH

### 05. Ánh Xạ Từ Tư Duy C++ Sang Unreal: `Asset` Là Khuôn Định Nghĩa Dùng Chung, `Instance` Là Vật Thể Cụ Thể Đặt Trong `Level`

Đây là khái niệm nền móng quan trọng bậc nhất của cả Phần 06. Nếu người mới chỉ học vẹt thao tác kéo chuột mà không nắm bản chất này, họ sẽ liên tục tự hỏi: *"Tại sao lúc nãy mình sửa cục đá này thì 10 cục đá kia đứng yên, mà bây giờ mình sửa màu cục đá này thì cả 10 cục đá khắp bản đồ bị đổi màu theo hết trơn?!"*

Nhờ đã học vững C++ nền tảng từ Bài 019 đến Bài 040, anh có một lợi thế cực lớn: hãy ánh xạ thẳng sang mô hình bộ nhớ mà anh đã quen thuộc!

```mermaid
flowchart TD
    Asset["ASSET (Trong Content Browser - file .uasset): Bản khuôn gốc dùng chung (Ví dụ: Khuôn hình nón SM_Cone kích thước chuẩn 100x100x100 cm)"]
    Level["LEVEL (Màn chơi đang mở - file Lvl_DevourerShelter_01.umap): Bản danh sách không gian lưu các bản thể đặt trong phòng"]

    Inst1["INSTANCE 1 (Trong Outliner: Theiti_Shard_01): Trỏ về khuôn SM_Cone + Transform riêng: Pos(200, -150, 60), Scale(0.8, 0.8, 1.2)"]
    Inst2["INSTANCE 2 (Trong Outliner: Theiti_Shard_02): Trỏ về khuôn SM_Cone + Transform riêng: Pos(-250, 300, 110), Scale(1.2, 1.2, 2.2)"]
    Inst3["INSTANCE 3 (Trong Outliner: Theiti_Shard_03): Trỏ về khuôn SM_Cone + Transform riêng: Pos(50, 400, 50), Scale(1.0, 1.0, 1.0)"]

    Asset -- "Kéo thả lần 1" --> Inst1
    Asset -- "Kéo thả lần 2" --> Inst2
    Asset -- "Kéo thả lần 3" --> Inst3
    Level --- Inst1
    Level --- Inst2
    Level --- Inst3
```

Hãy đọc kỹ bảng đối chiếu **Tam Giác `Asset` – `Instance` – `Level`**:

| Khái niệm | Sống ở đâu trong Editor & trên Ổ đĩa? | Hình ảnh ẩn dụ đời thực & Liên hệ C++ | Số lượng tồn tại |
| :--- | :--- | :--- | :--- |
| **`Asset` (*Tài sản gốc*)** | Nằm trong **`Content Browser`** (lưu thành tệp `.uasset` trong thư mục `Content/`). | **Chiếc khuôn đúc tượng** đặt trong xưởng (tương tự một đối tượng định nghĩa gốc trong `Catalog` ở Bài 036/040 mà các thực thể cùng trỏ tới!). | Chỉ có **1 khuôn gốc** duy nhất cho một loại mô hình/vật liệu. |
| **`Instance` (*Bản thể trong cảnh*)** | Hiện diện ngoài **`Viewport`** và có một dòng tên riêng trong bảng **`Outliner`**. | **Bức tượng thạch cao cụ thể** được đúc ra từ chiếc khuôn kia, mang đi đặt ở góc phòng phía Đông hay phía Tây, sơn phóng to hay xoay nghiêng tùy ý! | Có thể kéo 1 `Asset` ra thành **`1`, `10` hay `1.000` `Instance`** khác nhau mà không tốn thêm dung lượng lưu 1.000 file mô hình 3D! |
| **`Level` (*Màn chơi / Map*)** | Cũng là một file đặc biệt mang đuôi **`.umap`** trong `Content Browser`; khi nháy đúp mở lên nó chiếm toàn bộ `Viewport` & `Outliner`. | **Bản sơ đồ căn phòng**: bản thân file `.umap` không chép lại toàn bộ dữ liệu 3D nặng nề của chiếc khuôn, mà chỉ ghi: *"Tại tọa độ A có đặt Instance 1 trỏ tới khuôn X với tỷ lệ S1; tại tọa độ B có đặt Instance 2 trỏ tới khuôn X với tỷ lệ S2..."* | Mỗi khu vực/chương màn chơi thường là một file `.umap` riêng (ví dụ `Lvl_DevourerShelter_01.umap`). |

---

### 06. Ranh Giới Không Được Phép Nhầm: Sửa Một `Instance` Trên Bảng `Details` Khác Hẳn Sửa `Asset` Gốc!

Từ mô hình con trỏ tham chiếu ở Mục 05, anh có thể tự suy ra quy luật bất biến sau đây (đây chính là **Tiêu chí nghiệm thu số 1 của Bài 042**):

| Thao tác của anh | Anh đang mở và chạm vào đâu? | Phạm vi bị thay đổi | Dữ liệu thay đổi được lưu vào file nào? |
| :--- | :--- | :--- | :--- |
| **TRƯỜNG HỢP 1: Sửa riêng lẻ 1 `Instance`** | Click chọn `Theiti_Shard_01` trong **`Viewport` / `Outliner`**, rồi chỉnh `Location`, `Rotation`, `Scale` (hoặc ghi đè thuộc tính) ngay trên bảng **`Details`** ở góc dưới bên phải. | **CHỈ DUY NHẤT `Theiti_Shard_01` thay đổi!** `Theiti_Shard_02`, `Theiti_Shard_03` đứng cạnh vẫn giữ nguyên kích thước và vị trí cũ; khuôn `Asset` gốc trong kho không hề suy suyển! | Lưu vào tệp màn chơi hiện tại (**`Lvl_DevourerShelter_01.umap`**). |
| **TRƯỜNG HỢP 2: Sửa khuôn `Asset` gốc** | Vào **`Content Browser`**, **nháy đúp chuột trái mở thẳng file `Asset` gốc** lên một cửa sổ trình biên tập riêng (ví dụ *Static Mesh Editor* hoặc *Material Editor*), chỉnh sửa hình dáng/tỷ lệ nhập khẩu/màu gốc của khuôn rồi bấm Save. | **ĐỒNG LOẠT MỌI `Instance` đang trỏ tới `Asset` đó** (cả `Shard_01`, `Shard_02`, `Shard_03` trong màn chơi hiện tại LẪN hàng trăm bản thể trong các màn chơi khác của dự án!) **đều tự động biến đổi theo!** | Lưu vào tệp tài sản gốc (**`SM_... .uasset`** hoặc **`M_... .uasset`**). |

> ⚠️ **Quy tắc an toàn tuyệt đối khi dùng tài sản dựng sẵn của Engine / Template:**
> Các khối cơ bản `Cube`, `Cylinder`, `Cone`, `Sphere` của Engine là những khuôn gốc dùng chung cho toàn bộ hệ thống. Khi muốn dựng sàn rộng, tường cao, cột mảnh hay mỏ `Theiti` to nhỏ khác nhau ở Bài 042, anh **kéo khuôn ra cảnh thành các `Instance` rồi chỉnh `Transform` riêng của từng `Instance` trên bảng `Details`** — tuyệt đối không mở sửa đè lên tài sản gốc thuộc thư mục `/Engine/`!

---

### 07. Khởi Tạo Màn Chơi Thực Hành Riêng `Lvl_DevourerShelter_01` (Giữ Nguyên Vẹn Map Mẫu Của Template!)

Khi vừa mở project `DevourerSandbox` tạo từ Template `Top Down`, Editor sẽ mở sẵn màn chơi mẫu tên là `TopDownMap`.
Thay vì xóa tung tóe các bức tường mẫu trong `TopDownMap` (lỡ tay xóa mất điểm thiết lập mẫu lại khó đối chiếu về sau!), kỹ sư chuyên nghiệp luôn **tạo một Level phòng thí nghiệm riêng** theo 3 bước cực sạch:

1. Mở **`Content Browser` (`Ctrl + Space`)**, bấm chuột phải vào thư mục gốc `Content` -> **`New Folder`** đặt tên **`Devourer`** -> vào trong tạo thêm thư mục con **`Maps`**.
2. Trên thanh menu chính của Editor, chọn **`File -> New Level...`**. Một hộp thoại hiện ra với 4 ô lựa chọn (*Open World*, *Empty Open World*, *Basic*, *Empty Level*):
   - **CHỌN Ô `Basic` (Cơ bản)!** Vì sao? Vì mẫu **`Basic`** dựng sẵn cho anh 4 món tối thiểu vừa khít để nhìn thấy đường ngay lập tức: một hệ thống ánh sáng mặt trời + bầu trời (`Lighting` folder gồm `DirectionalLight`, `SkyLight`, `SkyAtmosphere`, `ExponentialHeightFog`), một tấm sàn đứng tạm (`Floor`) và một điểm xuất phát người chơi (`PlayerStart`).
   - *(Cảnh báo né bẫy: Nếu người mới chọn nhầm ô **`Empty Level`**, màn hình `Viewport` sẽ **tối đen như đêm 30 Tết** vì trong thế giới vật lý ánh sáng thực của UE5, không có 1 bóng đèn nào đồng nghĩa với `0` photon ánh sáng — lúc đó anh có kéo 10 khối `Cube` đặt trước mặt thì màn hình vẫn đen kịt!).*
3. Bấm **`Create`**, rồi bấm ngay **`Ctrl + S`** lưu màn chơi mới này vào đúng ngăn **`Content/Devourer/Maps/`** với cái tên chuẩn chỉnh: **`Lvl_DevourerShelter_01`**!

---

### 08. Cạm Bẫy Đau Thương Nhất Của Người Mới Dựng Cảnh: Sửa Màn Chơi Trong Lúc Đang Bấm `Play` (`PIE`)!

Hãy nhớ lại bài học xương máu ở **Bài 038 (`RunState` tạm thời trong một lượt chơi vs `MetaState` lưu bền vững)**! Unreal Editor vận hành đúng y hệt cơ chế đó khi anh bấm nút tam giác xanh **`Play` (`Alt + P` — gọi là chế độ *Play In Editor / PIE*)**:

1. Ngay khoảnh khắc anh bấm **`Play`**, Editor đóng băng màn chơi gốc thiết kế (*Design-time Level*), tạo ra một **bản sao thế giới chạy thử tạm thời trong RAM (*PIE Runtime World*)** và thả nhân vật mẫu xuống cho anh chạy nhảy.
2. Nếu đang chạy thử mà anh bấm `Shift + F1` lấy lại con trỏ chuột (hoặc bấm `Eject` / `Simulate`), rồi thấy bức tường hơi lệch bèn **tiện tay kéo sửa 15 bức tường, đặt thêm 5 mỏ `Theiti` ngay trong lúc nút `Stop` màu đỏ vẫn đang sáng** (tức là vẫn chưa thoát chế độ `Play`!)...
3. Ngay giây phút anh bấm **`Esc` (hoặc nút ô vuông đỏ `Stop`)**, Unreal Editor thực hiện đúng hợp đồng giải phóng bộ nhớ `RunState`: **xóa sạch bản sao thế giới chạy thử trong RAM để trả màn hình về nguyên trạng trước lúc bấm `Play`** — toàn bộ 15 bức tường và 5 mỏ `Theiti` anh vừa hì hục xếp bốc hơi sạch bách không cứu lại được!

> 🔒 **Phản xạ bảo vệ công sức 1 giây:** Trước khi kéo chỉnh bất kỳ vật thể nào để dựng cảnh lâu dài, luôn liếc mắt lên thanh công cụ trên cùng xác nhận **nút tam giác xanh lá `Play` đang hiện sáng (chứ KHÔNG phải nút ô vuông đỏ `Stop` đang chạy)** và viền xung quanh `Viewport` không có khung sáng báo hiệu đang ở trong chế độ `Play / Simulate`!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Trong hầm `Lvl_DevourerShelter_01`, anh đã kéo cùng một khuôn hình trụ `Cylinder` từ `Content Browser` ra đặt thành **4 chiếc cột chống trần** (`Pillar_01`, `Pillar_02`, `Pillar_03`, `Pillar_04`).
> Bây giờ anh chỉ muốn riêng chiếc cột **`Pillar_03` bị gãy cụt chỉ còn cao bằng một nửa** 3 chiếc cột kia để tạo chỗ nấp cho `Duplio`, còn 3 cột kia giữ nguyên chiều cao. Anh phải thao tác ở đâu và tuyệt đối không thao tác ở đâu?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> - **Thao tác ĐÚNG (Sửa 1 `Instance`):** Click chọn riêng **`Pillar_03`** trong `Viewport` hoặc `Outliner`, nhìn xuống bảng **`Details -> Transform`**, giảm `Scale.Z` của riêng `Pillar_03` xuống một nửa (và hạ `Location.Z` tương ứng để đáy cột vẫn chạm sàn). Ba cột `01, 02, 04` hoàn toàn không bị ảnh hưởng!
> - **Thao tác CẤM (Sửa `Asset` gốc):** Tuyệt đối không mở sửa tài sản khuôn gốc `Cylinder` trong `Content Browser`, vì sửa khuôn gốc sẽ làm toàn bộ mọi chiếc cột và mọi hình trụ khắp dự án bị lùn đi một nửa!
> </details>

---

# CHẶNG 3 — PHẦN III. HỆ TRỤC TỌA ĐỘ 3 CHIỀU, ĐƠN VỊ CHUẨN (`1 UU = 1 cm`) & GIẢI PHẪU BỘ BA `TRANSFORM`

### 09. Hệ Trục Tọa Độ Bàn Tay Trái Của Unreal (`Z-Up`, `X-Forward`, `Y-Right`) & Quy Tắc Màu Quốc Tế `R-G-B = X-Y-Z`

Khi anh click chọn bất kỳ vật thể nào trong `Viewport`, ngay tại vật thể đó sẽ mọc ra một chùm **3 mũi tên vuông góc 3 màu** (gọi là **Gizmo điều khiển**) — đồng thời ở góc dưới bên trái của `Viewport` luôn có một biểu tượng trục tọa độ nhỏ xoay theo mắt anh để định hướng phương trời.

Nếu anh chưa từng học đồ họa 3D bao giờ, đừng lo lắng về toán cao cấp! Anh chỉ cần thuộc đúng **quy tắc ghép cặp màu ánh sáng chuẩn quốc tế `R - G - B` tương ứng thứ tự bảng chữ cái `X - Y - Z`**:

| Tên Trục | Màu Mũi Tên (`R-G-B`) | Phương Hướng Chuẩn Trong Unreal Engine | Hình ảnh dễ nhớ khi anh đứng tại gốc `(0, 0, 0)` nhìn về phía trước |
| :---: | :--- | :--- | :--- |
| **Trục `X`** | 🔴 **Đỏ (`Red`)** | **Tiến tới trước (`+X`)** / Lùi ra sau (`-X`) *(Forward / Backward — hay quy ước là hướng Bắc / Nam trên mặt bằng)* | Hướng mũi bàn chân anh bước thẳng về phía trước mặt. |
| **Trục `Y`** | 🟢 **Xanh lá (`Green`)** | **Sang bên phải (`+Y`)** / Sang bên trái (`-Y`) *(Right / Left — hay quy ước là hướng Đông / Tây trên mặt bằng)* | Hướng cánh tay phải của anh dang ngang ra (`+Y` luôn là bên phải theo quy tắc **Bàn tay trái** của Unreal!). |
| **Trục `Z`** | 🔵 **Xanh dương (`Blue`)** | **Bay thẳng lên trời (`+Z`)** / Lún xuống lòng đất (`-Z`) *(Up / Down — Độ cao / Cao độ)* | Hướng đỉnh đầu anh chỉ thẳng lên bầu trời xanh dương (**Bầu trời màu xanh dương = Trục `Z` chỉ lên trời!**). |

*(Mẹo cực kỳ hữu ích khi đọc tài liệu 3D đa nền tảng: Một số phần mềm khác như Unity dùng trục `Y` làm chiều cao, nhưng trong **Unreal Engine 5**, mặt đất ngang luôn là mặt phẳng **`(X, Y)`** và độ cao luôn luôn là trục **`Z` màu xanh dương**!).*

---

### 10. Đơn Vị Đo Lường Chuẩn (`1 Unreal Unit = 1 cm`) & Công Thức Đổi `Scale` Sang Kích Thước Thật Từng Centimet

Trong bảng **`Details -> Transform`**, anh sẽ không thấy chữ `"cm"` hay `"m"` ghi cạnh các ô nhập số `X, Y, Z`, mà chỉ thấy những con số trần trụi như `200.0`, `12.0`, `350.0`. Vậy một đơn vị trong Unreal to bằng chừng nào?

Quy ước vật lý gốc của Unreal Engine 5 cực kỳ trực quan với người Việt Nam dùng hệ mét:
> 📏 **`1 Unreal Unit (1 UU) = 1 Centimet (1 cm)`**
> -> **`100 UU = 1 Mét (`1 m`)`** | **`1.000 UU = 10 Mét (`10 m`)`** | **`100.000 UU = 1 Kilômét (`1 km`)`**!

Và đây là **Hằng số Vàng** của mọi khối hình học cơ bản (`Basic Shapes`) trong Unreal Engine:
- Mọi khối cơ bản anh kéo từ bảng `Place Actors -> Shapes` (`Cube` hình lập phương, `Cylinder` hình trụ, `Sphere` hình cầu, `Cone` hình nón) đều được Epic thiết kế sẵn với **kích thước khuôn gốc đúng chuẩn `100 cm × 100 cm × 100 cm` (`1 mét × 1 mét × 1 mét`)** khi `Scale = (1.0, 1.0, 1.0)`!

Nhờ khuôn gốc chẵn tròn **`100 cm` (`1 mét`)** này, phép tính đổi qua lại giữa kích thước thật anh muốn dựng với hệ số **`Scale`** trở nên nhẩm nhanh trong 1 giây:

```text
Kích thước thực tế ngoài cảnh (cm)  =  Kích thước khuôn Asset gốc (cm)  ×  Scale
=> Với các khối Basic Shapes (gốc 100 cm = 1 mét): Con số Scale CHÍNH LÀ SỐ MÉT!
```

Hãy kiểm chứng độ tiện lợi kỳ diệu của quy tắc này ngay trong bối cảnh **Prototype of Devourer**:

| Vật thể cần dựng trong hầm `Devourer` | Kích thước mong muốn theo đời thực | Khối cơ bản gốc (`100×100×100 cm`) | Hệ số `Scale (X, Y, Z)` cần gõ vào bảng `Details` |
| :--- | :--- | :---: | :--- |
| **Mặt sàn hầm chính (`Floor_Main`)** | Dài **`12 m`** (`1200 cm`), rộng **`10 m`** (`1000 cm`), dày **`20 cm`** (`0.2 m`) | `Cube` | **`(12.0, 10.0, 0.2)`** |
| **Bức tường chắn phía Bắc (`Wall_North`)** | Dày **`30 cm`** (`0.3 m`), chạy ngang hết bề rộng **`10 m`**, cao **`3.5 m`** (`350 cm`) | `Cube` | **`(0.3, 10.0, 3.5)`** |
| **Hạch rễ trung tâm (`MyceliumNode_Hub`)** | Đường kính đáy **`2 m × 2 m`** (`200 cm`), cao **`1.4 m`** (`140 cm` — ngang ngực con người) | `Cylinder` | **`(2.0, 2.0, 1.4)`** |
| **Mốc tinh thể nhỏ (`Theiti_Shard_01`)** | Đáy rộng **`80 cm × 80 cm`**, nhọn cao **`1.2 m`** (`120 cm`) | `Cone` | **`(0.8, 0.8, 1.2)`** |
| **Trụ tinh thể lớn (`Theiti_Shard_02`)** | Đáy rộng **`1.2 m × 1.2 m`**, cao vút **`2.2 m`** (`220 cm` — cao hơn đầu nhân vật mẫu `~1.85 m`) | `Cone` | **`(1.2, 1.2, 2.2)`** |

---

### 11. Giải Phẫu Bộ Ba `Transform` (Phím Tắt `W` · `E` · `R`) Và Bí Mật Điểm Tâm Neo (`Pivot Point`) Giúp Không Bao Giờ Đặt Vật Chìm Xuống Đất!

Trên bảng **`Details`**, khối đầu tiên đập vào mắt anh luôn là **`Transform`** gồm 3 hàng ngang, tương ứng với 3 phím tắt nằm cạnh nhau ngay bên trái bàn phím (**`W` – `E` – `R`**, bấm khi không giữ chuột phải!):

#### 1. `Location` (Vị trí `(X, Y, Z)` theo `cm` — Phím tắt `W`) & Bẫy Điểm Tâm Neo (`Pivot Point`)
- Khi anh gõ `Location = (0.0, 0.0, 0.0)`, thứ được đặt vào đúng điểm `(0, 0, 0)` **KHÔNG PHẢI là mặt đáy dưới chân vật thể**, mà là **Điểm Tâm Neo (`Pivot Point`)** — chính là giao điểm gốc nơi 3 mũi tên Đỏ – Xanh lá – Xanh dương mọc ra!
- **Cú lừa đầu đời với khối `Basic Shapes`:**
  - Các mô hình nhân vật hay đồ nội thất chuyên nghiệp thường được họa sĩ 3D đặt `Pivot` ở **dưới lòng bàn chân (`Bottom-Pivot`)** để gõ `Z = 0` là đứng ngay trên sàn `Z = 0`.
  - **NHƯNG** toàn bộ các khối hình học cơ bản `Cube`, `Cylinder`, `Sphere`, `Cone` trong `/Engine/BasicShapes/` lại có `Pivot` nằm ở **CHÍNH GIỮA TÂM KHỐI (`Center-Pivot`)** — tức là cách mặt đáy đúng **một nửa chiều cao thực tế** của khối đó!

Hãy lần theo phép cộng trừ lớp 3 cực kỳ sáng rõ dưới đây để đặt mọi khối khít mặt sàn tới từng milimet:
- Giả sử mặt trên cùng của tấm sàn `Floor_Main` đang nằm phẳng đúng ở độ cao **`Z = 0 cm`** *(vì tấm sàn dày `20 cm` có tâm `Center-Pivot` đặt ở `Location.Z = -10.0`, nên mặt trên của nó là `-10 + 10 = 0.0 cm`, mặt dưới là `-20.0 cm`!)*.
- Bây giờ anh muốn đặt khối trụ `MyceliumNode_Hub` cao **`140 cm`** (`Scale.Z = 1.4`) đứng vừa khít trên mặt sàn `Z = 0`:
  - Nếu anh ngây thơ gõ `Location.Z = 0.0` -> tâm khối trụ nằm ở `0`, nên nửa dưới dài `70 cm` của nó **chìm ngỉm xuống âm `-70 cm` xuyên qua mặt sàn**, chỉ nhô nửa trên `70 cm` lên thôi!
  - Công thức chuẩn cho khối tâm giữa (`Center-Pivot`):
    **`Location.Z cần đặt  =  Cao độ mặt sàn  +  (Chiều cao thực tế của khối / 2)`**
    -> Với khối cao `140 cm` đặt trên sàn `Z = 0`: `Location.Z = 0 + (140 / 2) = +70.0 cm`!
- **Phím tắt thần kỳ `"End"` (Đáp khít mặt đất trong 0.1 giây):**
  Nếu đang kéo nháp nhanh bằng tay mà lười nhẩm chia đôi: anh chỉ cần kéo mũi tên xanh dương `+Z` nhấc bổng vật thể lơ lửng phía trên mặt sàn một chút, rồi nhấn đúng phím **`End`** trên bàn phím! Unreal sẽ tự bắn tia dò từ đáy hộp va chạm của vật xuống mặt sàn bên dưới và hạ vật đáp chạm khít mặt sàn không hở 1 sợi tóc!

#### 2. `Rotation` (Góc xoay `(X, Y, Z)` theo **Độ `Degrees`** — Phím tắt `E`)
Khi bấm phím **`E`**, 3 mũi tên thẳng biến thành 3 vòng cung tròn xoay quanh 3 trục:
- **`X (Roll — Vòng Đỏ)`**: Nghiêng lật sang sườn trái / sườn phải (như máy bay nghiêng cánh hoặc trụ tinh thể đổ nghiêng sang bên).
- **`Y (Pitch — Vòng Xanh lá)`**: Chúc mũi xuống đất / ngửa mũi lên trời.
- **`Z (Yaw — Vòng Xanh dương)`**: **Xoay hướng mặt quanh trục thẳng đứng `0° -> 360°`** (như con người đứng trên đất quay đầu nhìn Bắc – Đông – Nam – Tây!). Khi xoay hướng tường, cửa, hàng rào hay hướng nhìn của `PlayerStart` trên sàn phẳng, **`95%` thời gian anh chỉ xoay trục `Z (Yaw)`**!

#### 3. `Scale` (Hệ số co giãn tỷ lệ `(X, Y, Z)` — Phím tắt `R`)
- Bên cạnh 3 ô `Scale X, Y, Z` trên bảng `Details` có một biểu tượng **Hình Ổ Khóa nhỏ (`Preserve Scale Ratio`)**:
  - Khi **ổ khóa ĐÓNG**: Gõ `2.0` vào ô `X` thì cả `Y` và `Z` đều tự nhảy lên `2.0` (phóng to đều mọi chiều không làm méo tỷ lệ vật!).
  - Khi **ổ khóa MỞ**: Anh chỉnh riêng từng chiều (ví dụ kéo dẹt `Cube` thành tấm sàn `(12.0, 10.0, 0.2)`).
- **Điều cấm kỵ tuyệt đối:** **KHÔNG BAO GIỜ gõ `Scale = 0.0`** vào bất kỳ trục nào! Một vật 3D có một chiều bằng `0 cm` sẽ suy biến toán học (ma trận biến đổi không khả nghịch), làm vỡ bộ tính toán va chạm vật lý và ánh sáng! Dù muốn làm tấm vách mỏng đến mấy cũng luôn dùng số dương có độ dày thật (ví dụ `0.05` = dày `5 cm` hoặc `0.1` = dày `10 cm`).

---

### 12. Hai Trợ Thủ Trên Góc Phải `Viewport`: Bắt Dính Lưới (`Snapping`) Và Hệ Quy Chiếu `World Space` So Với `Local Space`

Nhìn lên góc trên bên phải của khung `Viewport`, anh sẽ thấy một dãy biểu tượng nhỏ quyết định độ chính xác của đôi tay anh:

#### A. Bộ Ba Bắt Dính Lưới (`Grid Snap`, `Rotation Snap`, `Scale Snap`)
- Nhiều người mới kéo mũi tên dịch chuyển thấy khối hộp không trượt êm mà cứ nhảy *"cạch... cạch... cạch"* từng nấc `10 cm` hoặc xoay từng nấc `10°`, liền tưởng chuột bị rít!
- Thực ra đó là tính năng cứu tinh **Bắt Dính Bậc Lưới (`Snapping`)** (khi biểu tượng Lưới/Góc xoay đang sáng màu xanh dương):
  - Nhờ `Position Grid Snap = 10` (hoặc `50`), khi anh kéo 2 bức tường lại sát nhau, tọa độ của chúng luôn rơi vào bội số chẵn tròn (`580`, `590`, `600 cm`), **khớp khít tuyệt đối không bao giờ bị hở khe sáng `0.37 cm` hay đè lẹm vào nhau**!
  - Ngược lại, khi đặt một mảnh tinh thể `Theiti` mọc tự nhiên trên mỏm đá mà muốn nhích nhẹ `2 cm` hoặc xoay góc lẻ `17°`, anh chỉ cần click tắt tạm biểu tượng bắt lưới (hoặc chọn bậc lưới nhỏ `1` / `5°`)!

#### B. `World Space` (Hệ Tọa Độ Thế Giới 🌐) So Với `Local Space` (Hệ Tọa Độ Nội Tại 📦)
Ngay cạnh các nút `W/E/R` trên thanh góc phải trên `Viewport` có một biểu tượng chuyển đổi giữa **Hình Quả Địa Cầu (`World Space`)** và **Hình Khối Lập Phương (`Local Space`)** (phím tắt chuyển nhanh: **`Ctrl + ~`**):

```mermaid
flowchart LR
    Obj["Tấm vách chắn đèn pha Invader đã xoay chéo góc Yaw = +45 độ"]
    WS["Chế độ WORLD SPACE (Quả địa cầu): Mũi tên Đỏ +X vẫn chỉ thẳng hướng Bắc bản đồ, kéo +X làm tấm vách trượt lệch hàng!"]
    LS["Chế độ LOCAL SPACE (Khối hộp): Mũi tên Đỏ +X xoay nghiêng 45 độ ôm dọc theo chính tấm vách, kéo +X trượt thẳng tắp theo đường chéo!"]

    Obj --> WS
    Obj --> LS
```

Hãy khắc ghi sự khác biệt cơ học này bằng bảng truy vết tọa độ cụ thể (xuất phát từ vị trí **`(X = 100, Y = 200, Z = 50)`**, kéo mũi tên Đỏ `+X` đi **`+100 cm`** — đã kiểm chứng thực nghiệm trong `CA-10..CA-14` của Lab 02!):

| Góc xoay hiện tại của vật (`Yaw Z`) | Mặt trước của vật đang nhìn về hướng nào? | Kéo `+100 cm` trục Đỏ ở **`World Space` (🌐)** | Kéo `+100 cm` trục Đỏ ở **`Local Space` (📦)** | Giải thích trực quan |
| :---: | :--- | :---: | :---: | :--- |
| **`Yaw = 0°`** | Hướng Bắc (`World +X`) | `(200, 200, 50)` | `(200, 200, 50)` | Chưa xoay nên trục nội tại trùng khít trục thế giới! |
| **`Yaw = +90°`** | Quay phải nhìn hướng Đông (`World +Y`) | `(200, 200, 50)` | **`(100, 300, 50)`** | Mũi vật chỉ sang Đông nên tiến tới trước làm **`Y` tăng `+100`**! |
| **`Yaw = +180°`** | Quay ngược nhìn hướng Nam (`World -X`) | `(200, 200, 50)` | **`(0, 200, 50)`** | Mũi vật chỉ về Nam nên tiến tới trước làm **`X` giảm `-100`**! |
| **`Yaw = -90°`** *(hay `270°`)* | Quay trái nhìn hướng Tây (`World -Y`) | `(200, 200, 50)` | **`(100, 100, 50)`** | Mũi vật chỉ sang Tây nên tiến tới trước làm **`Y` giảm `-100`**! |

Và trước khi khép lại Chặng 3, em tổng hợp riêng cho anh **Bảng Bỏ Túi `12` Phím Tắt Sống Còn Của Unreal Editor** để lúc mở máy thực hành anh chỉ cần liếc 1 giây là bấm trúng ngay:

| Tổ hợp phím tắt | Tên thao tác | Tác dụng tức thời trong Editor |
| :--- | :--- | :--- |
| **`Giữ Chuột Phải + W/A/S/D/Q/E`** | *Fly Camera* | Bay lượn camera tự do trong `Viewport` (`E` bay lên, `Q` hạ xuống; kết hợp lăn chuột giữa chỉnh tốc độ bay). |
| **`F`** | *Focus Selected* | Đưa camera bay thẳng về đặt vật đang chọn trong `Outliner` / `Viewport` vào chính giữa màn hình. |
| **`W` / `E` / `R`** *(khi thả chuột phải)* | *Select Tool* | Chuyển công cụ Gizmo sang **Dịch chuyển (`W`)** / **Xoay góc (`E`)** / **Co giãn tỷ lệ (`R`)**. |
| **`Ctrl + ~`** | *Toggle Coord System* | Đổi nhanh hệ trục Gizmo giữa **`World Space` (🌐)** và **`Local Space` (📦)**. |
| **`End`** | *Snap to Floor* | Hạ đáy va chạm của vật thể đang chọn đáp chạm khít mặt sàn ngay bên dưới chân nó. |
| **`Alt + Kéo mũi tên Gizmo`** | *Duplicate Instance* | Nhân bản tức thì ra 1 `Instance` mới và trượt thẳng hàng theo trục đang kéo. |
| **`Ctrl + Space`** | *Content Drawer* | Bật / đóng ngăn kéo kho tài sản `Content Browser`. |
| **`F2`** | *Rename Label* | Đổi tên hiển thị dễ đọc cho `Instance` đang chọn trong bảng `Outliner`. |
| **`H` / `Ctrl + H`** | *Editor Hide / Show All* | Ẩn tạm vật đang chọn / Hiện lại mọi vật đã ẩn tạm trong Editor *(chỉ có tác dụng lúc thiết kế, không ẩn trong game!)*. |
| **`Alt + G` / `Alt + J` / `Alt + H`** | *Viewport Perspective / Top / Front* | Chuyển nhanh giữa góc nhìn 3D (`Alt+G`), mặt bằng từ trên xuống (`Alt+J`) và nhìn ngang (`Alt+H`). |
| **`Alt + P` / `Esc`** | *Play In Editor / Stop* | Bắt đầu chạy thử màn chơi (`PIE`) / Thoát hẳn chế độ chạy thử về lại chế độ thiết kế. |
| **`Ctrl + Shift + S`** | *Save All* | Lưu đồng loạt cả màn chơi `.umap` lẫn mọi tài sản `.uasset` đang có dấu hoa thị `*` xuống ổ cứng! |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Anh kéo một khối `Cube` chuẩn của Engine (`100 × 100 × 100 cm`, tâm `Center-Pivot`) ra màn chơi có mặt sàn phẳng nằm ở **`Z = 0 cm`**. Anh muốn biến nó thành một chiếc cột đá vuông rộng **`50 cm × 50 cm`** và cao **`3 mét` (`300 cm`)** đứng chạm khít trên mặt sàn `Z = 0`.
> Hỏi: Anh cần gõ chính xác **`Scale = (?, ?, ?)`** và **`Location.Z = ?`** vào bảng `Details`?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> - **`Scale = (0.5, 0.5, 3.0)`** *(vì `100 cm × 0.5 = 50 cm`, và `100 cm × 3.0 = 300 cm = 3 mét`)*.
> - **`Location.Z = 150.0`** *(vì tâm `Center-Pivot` nằm ở chính giữa chiều cao `300 cm` của cột, nên để đáy cột chạm đúng `Z = 0 cm` thì tâm cột phải đặt cao hơn mặt sàn một nửa chiều cao: `0 + 300 / 2 = +150.0 cm`!)*.
> </details>

---

# CHẶNG 4 — PHẦN IV. TƯ DUY DỰNG PHÒNG BẰNG KHỐI ĐƠN GIẢN (*GREYBOXING / BLOCKOUT*) TRONG THẾ GIỚI *PROTOTYPE OF DEVOURER*

### 13. Vì Sao Mọi Studio Chuyên Nghiệp Đều Dựng Phòng Bằng Khối Trắng (*Greybox*) Trước Khi Đụng Tới Đồ Họa Đẹp Và Code Gameplay?

Đọc đề cương Bài 042, có thể anh sẽ thoáng thắc mắc: *"Tại sao mình chỉ xếp một căn phòng bằng mấy khối vuông khối nón trắng xám đặt mốc tinh thể `Theiti` rồi thử đổi bố cục, mà **chưa thêm bất kỳ hệ thống gameplay nào**?"*

Đó không phải là sự "chậm chạp", mà chính là quy trình chuẩn vàng số 1 của ngành công nghiệp game toàn cầu mang tên **Greyboxing / Blockout (*Phác thảo không gian bằng khối thô*)**:
1. **Kiểm định tỷ lệ con người & góc máy trước khi tốn công sức:** Trong *Prototype of Devourer*, cảm giác ngột ngạt bất đối xứng đến từ những lối đi tối hẹp quanh vùng rễ `MyceliumNode` đối lập với khoảng sân trống trải bị đèn pha `Invader` quét qua. Nếu không xếp thử khối `Cube` cao `3.5 m` và bấm `Play` đi bộ qua trước, anh sẽ không biết hành lang rộng `120 cm` là vừa lọt hay quá chật làm kẹt camera!
2. **Đổi bố cục trong `30` giây thay vì `3` ngày:** Khi bức tường chỉ là một `Instance` của khối `Cube`, muốn dịch hành lang sang trái `2 mét` hay thêm một tấm vách che góc nhìn chỉ tốn đúng 1 cú kéo chuột. Nếu đã đắp mô hình hang động chi tiết, gắn đèn hạt và code AI tuần tra vào rồi mới thấy bố cục dở, chi phí đập đi làm lại đắt gấp 100 lần!
3. **Tách biệt bài toán để tâm trí anh luôn sáng rõ:** Làm chủ thuần thục đôi tay trong không gian 3D ở Bài 042 sẽ giúp khi bước sang **Bài 043 (Blueprint)**, **Bài 044 (Actor & Component)** và **Bài 045 (Mesh, Material & Collision)**, anh hoàn toàn rảnh tay tập trung 100% vào logic mà không còn luống cuống với trục `X, Y, Z` nữa!

---

### 14. Bản Thiết Kế Kỹ Thuật Căn Hầm Trú Ẩn Đầu Tiên `Lvl_DevourerShelter_01` (Bảng Tọa Độ Chuẩn Từng Centimet)

Hãy cùng thiết kế mặt bằng căn hầm trú ẩn đầu tiên của quần thể nấm `Devouka` — nơi có một hạch rễ **`MyceliumNode_Hub_01`** nằm ở trung tâm phòng rộng **`12 m × 10 m`** (`1200 cm × 1000 cm`), bao quanh bởi tường chắn cao **`3.5 m`**, chừa một cửa ngách phía Đông và đặt **3 vật thể mốc (`MyceliumNode` + 2 cụm tinh thể lõi tái sinh `Theiti` placeholder)** để anh luyện đọc chính xác vị trí và tỷ lệ!

```mermaid
flowchart TD
    North["Tường Bắc Wall_North: X = +585 cm, dài ngang 10m (Trục Y từ -500 tới +500)"]
    Zone["LÒNG HẦM TRÚ ẨN (12m x 10m, mặt sàn phẳng tại Z = 0 cm)"]
    Hub["Mốc 1 - MyceliumNode_Hub_01 (Cylinder): Tâm (0, 0, 70), Rộng 2m x Cao 1.4m"]
    T1["Mốc 2 - Theiti_Shard_01 (Cone nhỏ gần rễ): Tâm (200, -150, 60), Đáy 0.8m x Cao 1.2m"]
    T2["Mốc 3 - Theiti_Shard_02 (Cone cổ đại góc xa): Tâm (-250, 300, 110), Yaw 45 độ, Đáy 1.2m x Cao 2.2m"]
    EastExit["Cửa ngách phía Đông (Y = +500 cm): Lối lẻn ra ngoài vùng rễ đối mặt đèn pha Invader!"]

    North --- Zone
    Zone --- Hub
    Zone --- T1
    Zone --- T2
    Zone --- EastExit
```

Dưới đây là **Bảng Thông Số Kỹ Thuật Hoàn Chỉnh** (tất cả đều dùng các khối `Center-Pivot` gốc `100×100×100 cm` trong `Place Actors -> Shapes`, gõ vào là khớp khít tuyệt đối không hở 1 milimet!):

| Tên `Instance` trong `Outliner` | Thư mục `Outliner` | Khối `Asset` gốc | `Location (X, Y, Z)` (`cm`) | `Rotation (X, Y, Z)` (`độ`) | `Scale (X, Y, Z)` | Kích thước thực tế (`Rộng X × Dài Y × Cao Z`) |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| **`Floor_Main`** | `01_Shelter_Structure` | `Cube` | `(0, 0, -10)` | `(0, 0, 0)` | `(12.0, 10.0, 0.2)` | `12 m × 10 m`, dày `20 cm` *(mặt sàn trên đúng tại `Z = 0`!)* |
| **`Wall_North`** | `01_Shelter_Structure` | `Cube` | `(585, 0, 175)` | `(0, 0, 0)` | `(0.3, 10.0, 3.5)` | Dày `30 cm`, ngang `10 m`, cao `3.5 m` |
| **`Wall_South`** | `01_Shelter_Structure` | `Cube` | `(-585, 0, 175)` | `(0, 0, 0)` | `(0.3, 10.0, 3.5)` | Dày `30 cm`, ngang `10 m`, cao `3.5 m` |
| **`Wall_West`** | `01_Shelter_Structure` | `Cube` | `(0, -485, 175)` | `(0, 0, 0)` | `(11.4, 0.3, 3.5)` | Dài `11.4 m`, dày `30 cm`, cao `3.5 m` *(lọt khít giữa Bắc–Nam!)* |
| **`Wall_East_Left`** | `01_Shelter_Structure` | `Cube` | `(345, 485, 175)` | `(0, 0, 0)` | `(4.5, 0.3, 3.5)` | Nửa tường Đông bên trái (`4.5 m`), chừa cửa giữa rộng `2.4 m`! |
| **`Wall_East_Right`** | `01_Shelter_Structure` | `Cube` | `(-345, 485, 175)` | `(0, 0, 0)` | `(4.5, 0.3, 3.5)` | Nửa tường Đông bên phải (`4.5 m`) |
| **`MyceliumNode_Hub_01`** ⭐ | `02_Theiti_Landmarks` | `Cylinder` | **`(0, 0, 70)`** | `(0, 0, 0)` | **`(2.0, 2.0, 1.4)`** | Đường kính **`2 m` (`200 cm`)**, cao **`1.4 m` (`140 cm`)** |
| **`Theiti_Shard_01`** ⭐ | `02_Theiti_Landmarks` | `Cone` | **`(200, -150, 60)`** | `(0, 0, 0)` | **`(0.8, 0.8, 1.2)`** | Đáy **`80 cm × 80 cm`**, cao **`1.2 m` (`120 cm`)** |
| **`Theiti_Shard_02`** ⭐ | `02_Theiti_Landmarks` | `Cone` | **`(-250, 300, 110)`** | `(0, 0, 45)` | **`(1.2, 1.2, 2.2)`** | Đáy **`1.2 m × 1.2 m`**, cao **`2.2 m` (`220 cm`)** |
| **`PlayerStart`** | `03_Lighting_And_Spawn` | *(Có sẵn)* | **`(0, -300, 100)`** | `(0, 0, 90)` | `(1.0, 1.0, 1.0)` | Nhấc cao `Z = 100 cm` để viên nang nhân vật không lún sàn! |

*(Hãy ngắm vẻ đẹp toán học của dòng `Wall_West`: Vì tổng chiều dài sàn theo trục `X` là `1200 cm` từ `-600` tới `+600`, hai bức tường Bắc và Nam mỗi bức đã chiếm độ dày `30 cm` ở hai đầu, nên khoảng lọt lòng còn lại chính xác là `1200 - 30 - 30 = 1140 cm` -> `Scale.X = 11.4`! Hai mặt tường chạm nhau vừa khít không chồng lấn 1 milimet nào — từ đó triệt tiêu hoàn toàn lỗi nhấp nháy mặt phẳng!).*

---

### 15. Thao Tác Nhân Bản Thần Tốc (`Alt + Kéo Trục`) Và Đổi Bố Cục Chiến Thuật (*Layout Iteration*)

Sau khi dựng xong khung phòng cơ bản ở Mục 14 và bấm `Play (Alt + P)` đi dạo một vòng, anh sẽ nhận ra ngay một vấn đề thiết kế màn chơi:
- Từ cửa ngách phía Đông (`Y = +485`), nếu một tên lính `Invader` rọi đèn pha thẳng vào trong phòng, chùm sáng sẽ chiếu thông thống trúng ngay hạch rễ trung tâm `MyceliumNode_Hub_01` tại `(0, 0)` và cụm tinh thể lớn `Theiti_Shard_02` tại `(-250, 300)`!

Bây giờ ta thực hiện yêu cầu **"Đổi bố cục mà chưa thêm hệ gameplay"** bằng hai thao tác chuyên nghiệp nhất của Editor:
1. **Nhân bản thần tốc bằng `Alt + Kéo Mũi Tên` (`Alt-Drag Duplicate`):**
   - Thay vì quay lại khung `Place Actors` kéo `Cube` mới rồi gõ lại chiều dày từ đầu, anh chỉ cần click chọn một bức tường có sẵn, **giữ phím `Alt` trên bàn phím rồi dùng chuột trái cầm mũi tên Đỏ (`X`) hoặc Xanh lá (`Y`) kéo ra giữa phòng**!
   - Ngay tức khắc một `Instance` bản sao mới tinh tách ra từ vật cũ! Anh bấm `F2` đổi tên thành `CoverWall_01`, hạ `Scale` thành `(2.5, 0.3, 1.4)` và `Location.Z = 70` (một bức vách đá chắn ngang ngực cao `1.4 m`, dài `2.5 m` đặt chắn giữa cửa Đông và `MyceliumNode_Hub_01`).
2. **Xoay nghiêng và trượt chéo bằng `Local Space`:**
   - Bấm phím **`E`** xoay bức vách `CoverWall_01` đi một góc **`Yaw (Z) = 45°`** để tạo hành lang chữ V che khuất mốc `Theiti_Shard_02`.
   - Bấm **`W`**, nhấn **`Ctrl + ~`** chuyển Gizmo sang **`Local Space` (biểu tượng Khối hộp)** rồi kéo nhẹ mũi tên dọc theo thân vách chắn để chỉnh khe hở vừa khít cho nhân vật lách qua!
   - Bấm `Alt + P` chạy kiểm chứng cảm giác khuất tầm nhìn mới -> bấm `Esc` -> bấm **`Ctrl + Shift + S` (`Save All`)** lưu thành quả!

---

### 16. Bảng Chẩn Đoán Nhanh `5` Lỗi Không Gian Kinh Điển Khi Mới Dựng Level

| Triệu chứng lạ anh nhìn thấy trong Editor | Thủ phạm cơ học thật sự | Cách sửa gọn trong `10` giây |
| :--- | :--- | :--- |
| **1. Bấm `Play`, nhân vật không đứng trong hầm mà rơi tuột xuống vực đen vô tận (hoặc đứng kẹt cứng không nhúc nhích được)!** | Biểu tượng **`PlayerStart`** (hình tay cầm chơi game kèm viên nang xanh) bị đặt quá thấp khiến đáy viên nang lún xuyên vào mặt sàn `Floor_Main`, hiện biển báo đỏ **`BAD size`**! | Chọn `PlayerStart` trong `Outliner` -> bấm `F` -> cầm mũi tên xanh dương `+Z` kéo nhấc lên cao hơn mặt sàn một chút (ví dụ `Location.Z = 100.0`) cho tới khi chữ `BAD size` biến mất! |
| **2. Chỗ hai tấm sàn hoặc góc hai bức tường đè lên nhau bị nhấp nháy sọc đen trắng liên tục khi xoay camera!** | Hiện tượng **`Z-Fighting` (*Tranh chấp chiều sâu*)**: Hai mặt phẳng của 2 `Instance` nằm trùng khít trên cùng một tọa độ (ví dụ cùng `Z = 0.000`), làm card đồ họa không biết vẽ mặt nào đè lên mặt nào! | Dịch chuyển hoặc thu gọn `Scale` của một trong hai khối (như cách ta tính `Wall_West` dài `11.4 m` thay vì `12.0 m` ở Mục 14), hoặc nhích chênh độ cao đi `1–2 cm`! |
| **3. Giữa hai bức tường ghép cạnh nhau lộ ra một khe ánh sáng trắng hẹp lọt qua!** | Tắt nhầm **`Position Grid Snap`** khi kéo tay nên tọa độ bị lẻ thập phân (ví dụ `584.63` thay vì `585.0`). | Bật lại biểu tượng Lưới bắt dính `Grid Snap = 10` (hoặc `50`) trên góc phải `Viewport` và gõ chẵn số vào ô `Location` trên bảng `Details`. |
| **4. Kéo một khối hộp ra cảnh, nhìn `Outliner` có tên mà nhìn `Viewport` tối đen không thấy gì cả!** | Đang tạo nhầm mẫu **`Empty Level`** hoàn toàn không có đèn, hoặc vô tình chuyển chế độ vẽ từ `Lit` sang chế độ đặc biệt, hoặc camera đang chui tọt vào... bên trong ruột một bức tường đặc! | Kiểm tra trong `Outliner` đã có `DirectionalLight` / `SkyLight` chưa (hoặc bấm nút `Lit -> Unlit` ở góc trái trên `Viewport` để kiểm tra ánh sáng), rồi chọn `Floor_Main` bấm phím **`F`**! |
| **5. Vừa xếp thêm 6 mảnh `Theiti` rất ưng ý, bấm `Esc` một cái cả 6 mảnh biến mất sạch!** | Xếp nhầm trong lúc chế độ chạy thử **`Play In Editor (PIE)` / `Simulate`** vẫn đang bật (nút ô vuông đỏ `Stop` chưa tắt)! | Luôn kiểm tra đã thoát hẳn `Play` (`Esc`) trước khi chỉnh bố cục, và bấm `Ctrl + Shift + S` sau mỗi cụm thay đổi. |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> Khi dựng góc tường nối giữa `Wall_North` và `Wall_West`, một bạn mới học để cả hai bức tường kéo đè xuyên qua nhau tại góc phòng khiến mặt trên và mặt cạnh của góc tường nhấp nháy sọc loang lổ liên tục mỗi khi lia camera.
> Hiện tượng đó tên kỹ thuật là gì, vì sao xảy ra và sửa bằng cách nào?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> - **Tên kỹ thuật:** **`Z-Fighting`** (*tranh chấp bộ đệm chiều sâu của GPU*).
> - **Nguyên nhân:** Hai bề mặt đa giác của `Wall_North` và `Wall_West` nằm trùng khít trên cùng một mặt phẳng tọa độ trong không gian 3D, khiến GPU ở mỗi khung hình lúc vẽ mặt A trước, lúc vẽ mặt B trước gây sọc nhấp nháy.
> - **Cách sửa:** Thu ngắn chiều dài `Scale` của một trong hai bức tường vừa trừ đi độ dày của bức kia (hoặc dịch nhẹ tọa độ) để hai khối chỉ tiếp giáp khít mặt cạnh chứ không đè trùng mặt phẳng lên nhau!
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB — THỰC HÀNH DỰNG HẦM `Lvl_DevourerShelter_01` TRÊN EDITOR & CÔNG CỤ C++20 KIỂM ĐỊNH `TRANSFORM` (`16/16 PASS`)

### 17. Lab 01 (Thực Hành Từng Bước Trên Máy Windows Unreal Editor): Dựng Phòng Hầm, Đặt Mốc Tinh Thể `Theiti` & Đổi Bố Cục Trong `DevourerSandbox`

Mở project **`DevourerSandbox`** anh đã dựng xong ở Bài 041 lên và thực hiện tuần tự **6 bước thực địa** sau:

1. **Bước 1 — Tạo Level sạch riêng cho Devourer:**
   - Bấm `Ctrl + Space` mở `Content Browser`, tạo cây thư mục **`Content/Devourer/Maps/`**.
   - Vào **`File -> New Level...`** -> chọn mẫu **`Basic`** -> bấm `Create`.
   - Bấm **`Ctrl + S`** lưu vào `Content/Devourer/Maps/Lvl_DevourerShelter_01`.
2. **Bước 2 — Tổ chức `Outliner` & Chuẩn bị mặt sàn `12m × 10m`:**
   - Trong `Outliner`, tạo 3 thư mục: `01_Shelter_Structure`, `02_Theiti_Landmarks`, `03_Lighting_And_Spawn`. Kéo nhóm đèn có sẵn và `PlayerStart` vào `03_Lighting_And_Spawn`.
   - Chọn tấm sàn `Floor` có sẵn của mẫu *Basic* (hoặc xóa nó đi và kéo một khối `Cube` từ `Window -> Place Actors -> Shapes -> Cube` ra cảnh), bấm `F2` đổi tên thành **`Floor_Main`**, bỏ vào `01_Shelter_Structure` và gõ chính xác vào bảng **`Details -> Transform`**:
     - `Location = (0.0, 0.0, -10.0)` | `Rotation = (0.0, 0.0, 0.0)` | `Scale = (12.0, 10.0, 0.2)`.
   - Chọn `Floor_Main` và bấm phím **`F`** để căn khung nhìn về trung tâm!
3. **Bước 3 — Dựng tường bao quanh hầm bằng `Alt + Kéo`:**
   - Kéo 1 khối `Cube` ra làm **`Wall_North`**, nhập thông số theo bảng Mục 14: `Location = (585, 0, 175)`, `Scale = (0.3, 10.0, 3.5)`.
   - Giữ phím **`Alt`** cầm mũi tên Đỏ `X` kéo `Wall_North` sang phía đối diện để đẻ ra **`Wall_South`**, gõ `Location = (-585, 0, 175)`.
   - Tiếp tục dựng **`Wall_West`**, **`Wall_East_Left`** và **`Wall_East_Right`** theo bảng Mục 14 để tạo cửa ngách rộng `2.4 m` ở hướng Đông.
4. **Bước 4 — Đặt Hạch Rễ `MyceliumNode` & Hai Mốc Tinh Thể `Theiti` Placeholder (Kiểm chứng sửa `Instance`!):**
   - Kéo 1 khối `Cylinder` ra đặt làm **`MyceliumNode_Hub_01`** trong thư mục `02_Theiti_Landmarks`: `Location = (0, 0, 70)`, `Scale = (2.0, 2.0, 1.4)`.
   - Kéo 1 khối `Cone` ra đặt làm **`Theiti_Shard_01`**: `Location = (200, -150, 60)`, `Scale = (0.8, 0.8, 1.2)`.
   - Dùng `Alt + Kéo` nhân bản `Theiti_Shard_01` sang góc xa thành **`Theiti_Shard_02`**, chỉnh riêng trên bảng `Details` của `Theiti_Shard_02`: `Location = (-250, 300, 110)`, `Rotation = (0, 0, 45)`, `Scale = (1.2, 1.2, 2.2)`.
   - **Quan sát nghiệm thu tại chỗ:** Khi anh phóng to `Theiti_Shard_02` lên cao `2.2 m`, hãy nhìn lại `Theiti_Shard_01` — nó vẫn đứng yên cao `1.2 m`! Anh vừa tận tay chứng minh sửa bảng `Details` chỉ sửa riêng 1 `Instance`!
5. **Bước 5 — Kiểm tra `PlayerStart`, Chạy thử `Play` và Thực hiện Đổi Bố Cục Chiến Thuật:**
   - Chọn `PlayerStart`, đặt tại `Location = (0, -300, 100)`, `Rotation = (0, 0, 90)` (đảm bảo không có cờ `BAD size`).
   - Bấm **`Play (Alt + P)`**, điều khiển nhân vật mẫu chạy quanh `MyceliumNode_Hub_01`, tiến lại đứng sát cạnh `Theiti_Shard_01` (cao ngang ngực `1.2 m`) và `Theiti_Shard_02` (cao vút quá đầu `2.2 m`) để cảm nhận trực tiếp tỷ lệ `1 UU = 1 cm`!
   - **Bấm `Esc` thoát hẳn chế độ `Play`** (kiểm tra nút tam giác xanh đã hiện lại!).
   - Dùng `Alt + Kéo` dựng thêm 2 bức vách chắn thấp `CoverWall_01`, `CoverWall_02` cao `1.4 m` xoay nghiêng `Yaw = 45°`, bấm **`Ctrl + ~`** đổi sang **`Local Space`** trượt chỉnh hành lang chữ V che chắn cửa Đông, rồi lại bấm `Alt + P` đi thử bố cục mới!
6. **Bước 6 — Lưu toàn bộ công trình:**
   - Thoát `Play` (`Esc`), bấm **`Ctrl + Shift + S` (`Save All`)**, kiểm tra trong `Content Browser` không còn dấu hoa thị `*` nào trên `Lvl_DevourerShelter_01`!

---

### 18. Lab 02 (Mã Nguồn C++20 Kiểm Chứng Thực Tế `16/16 PASS`): Bộ Công Cụ `Devourer Level Transform & Asset-vs-Instance Verifier`

Để anh nắm trọn **bản chất cơ học bên dưới giao diện Editor** (khiến những con số trên bảng `Details` trở nên trong suốt 100% dưới góc nhìn lập trình viên C++), chúng ta cùng mổ xẻ bộ công cụ C++20 gồm **3 file** dưới đây:
- Mô hình hóa rõ ràng quan hệ **1 `StaticMeshAsset` (trong `Content Browser`) được trỏ tới bởi nhiều `LevelActorInstance` (trong `Outliner`)**: sửa `instance.transform` không ảnh hưởng các `Instance` anh em; sửa `asset.baseDimensionsCm` lập tức phản ánh lên mọi `Instance` đang tham chiếu!
- Kiểm toán tự động độ cao đặt vật theo tâm `CenterOfMesh` so với `BottomBaseOfMesh` để bắt sống lỗi vật bị **chìm xuyên sàn (`SunkIntoFloor`)**, **lơ lửng (`FloatingAboveFloor`)**, hay **tỷ lệ suy biến bằng không (`InvalidDegenerateScale`)**.
- Cài đặt chính xác phép tịnh tiến **`World Space`** đối chiếu với **`Local Space`** theo đúng hệ tọa độ bàn tay trái `Z-Up` của Unreal Engine (`+Yaw` quay từ trục `+X` sang trục `+Y`)!

#### File 1/3: `ue_level_transform_verifier.h`

```cpp
#ifndef POA42_UE_LEVEL_TRANSFORM_VERIFIER_H
#define POA42_UE_LEVEL_TRANSFORM_VERIFIER_H

#include <string>
#include <vector>

namespace devourer::ue_transform {

enum class PivotOrigin {
    CenterOfMesh,
    BottomBaseOfMesh
};

enum class PlacementStatus {
    FlushOnFloor,
    SunkIntoFloor,
    FloatingAboveFloor,
    InvalidDegenerateScale
};

struct Vec3Cm {
    double x{0.0};
    double y{0.0};
    double z{0.0};
};

struct RotationDeg {
    double rollX{0.0};
    double pitchY{0.0};
    double yawZ{0.0};
};

struct Transform3D {
    Vec3Cm locationCm{0.0, 0.0, 0.0};
    RotationDeg rotationDeg{0.0, 0.0, 0.0};
    Vec3Cm scale{1.0, 1.0, 1.0};
};

// Represents an Asset stored inside Content Browser (Content/*.uasset)
struct StaticMeshAsset {
    std::string assetPath{};
    Vec3Cm baseDimensionsCm{100.0, 100.0, 100.0}; // UE default Cube = 100x100x100 UU (cm)
    PivotOrigin pivotOrigin{PivotOrigin::CenterOfMesh};
};

// Represents an Actor Instance placed inside a Level (Outliner / *.umap)
struct LevelActorInstance {
    std::string outlinerLabel{};
    std::string folderPath{};
    const StaticMeshAsset* sourceAsset{nullptr};
    Transform3D transform{};
};

bool HasValidNonZeroScale(const Vec3Cm& scale);

Vec3Cm ComputeWorldDimensionsCm(const LevelActorInstance& instance);

double ComputeBottomZCm(const LevelActorInstance& instance);

double ComputeTopZCm(const LevelActorInstance& instance);

double ComputeGroundedLocationZCm(
    const StaticMeshAsset& asset,
    double scaleZ,
    double targetFloorTopZCm);

PlacementStatus AuditFloorPlacement(
    const LevelActorInstance& instance,
    double floorTopZCm,
    double toleranceCm = 0.01);

// World-space translation adds delta directly to (X, Y, Z) regardless of Yaw
Vec3Cm TranslateInWorldSpace(
    const Transform3D& current,
    const Vec3Cm& worldDeltaCm);

// Local-space translation moves along the instance's own rotated Forward (+X)
// and Right (+Y) axes (Unreal Left-Handed Z-Up convention: +Yaw rotates +X toward +Y)
Vec3Cm TranslateInLocalSpaceYawOnly(
    const Transform3D& current,
    const Vec3Cm& localDeltaCm);

} // namespace devourer::ue_transform

#endif // POA42_UE_LEVEL_TRANSFORM_VERIFIER_H
```

#### File 2/3: `ue_level_transform_verifier.cpp`

```cpp
#include "ue_level_transform_verifier.h"

#include <cmath>

namespace devourer::ue_transform {

namespace {

constexpr double kPi{3.14159265358979323846};
constexpr double kMinSafeAbsScale{1e-4};

double DegreesToRadians(double degrees) {
    return degrees * (kPi / 180.0);
}

} // namespace

bool HasValidNonZeroScale(const Vec3Cm& scale) {
    return std::fabs(scale.x) >= kMinSafeAbsScale &&
           std::fabs(scale.y) >= kMinSafeAbsScale &&
           std::fabs(scale.z) >= kMinSafeAbsScale;
}

Vec3Cm ComputeWorldDimensionsCm(const LevelActorInstance& instance) {
    if (instance.sourceAsset == nullptr) {
        return {0.0, 0.0, 0.0};
    }
    const Vec3Cm& base{instance.sourceAsset->baseDimensionsCm};
    const Vec3Cm& s{instance.transform.scale};
    return {
        base.x * std::fabs(s.x),
        base.y * std::fabs(s.y),
        base.z * std::fabs(s.z)};
}

double ComputeBottomZCm(const LevelActorInstance& instance) {
    if (instance.sourceAsset == nullptr) {
        return instance.transform.locationCm.z;
    }
    const Vec3Cm worldSize{ComputeWorldDimensionsCm(instance)};
    if (instance.sourceAsset->pivotOrigin == PivotOrigin::BottomBaseOfMesh) {
        return instance.transform.locationCm.z;
    }
    return instance.transform.locationCm.z - (0.5 * worldSize.z);
}

double ComputeTopZCm(const LevelActorInstance& instance) {
    if (instance.sourceAsset == nullptr) {
        return instance.transform.locationCm.z;
    }
    const Vec3Cm worldSize{ComputeWorldDimensionsCm(instance)};
    if (instance.sourceAsset->pivotOrigin == PivotOrigin::BottomBaseOfMesh) {
        return instance.transform.locationCm.z + worldSize.z;
    }
    return instance.transform.locationCm.z + (0.5 * worldSize.z);
}

double ComputeGroundedLocationZCm(
    const StaticMeshAsset& asset,
    double scaleZ,
    double targetFloorTopZCm) {
    const double worldHeightCm{asset.baseDimensionsCm.z * std::fabs(scaleZ)};
    if (asset.pivotOrigin == PivotOrigin::BottomBaseOfMesh) {
        return targetFloorTopZCm;
    }
    return targetFloorTopZCm + (0.5 * worldHeightCm);
}

PlacementStatus AuditFloorPlacement(
    const LevelActorInstance& instance,
    double floorTopZCm,
    double toleranceCm) {
    if (instance.sourceAsset == nullptr ||
        !HasValidNonZeroScale(instance.transform.scale)) {
        return PlacementStatus::InvalidDegenerateScale;
    }

    const double bottomZ{ComputeBottomZCm(instance)};
    const double delta{bottomZ - floorTopZCm};
    if (std::fabs(delta) <= toleranceCm) {
        return PlacementStatus::FlushOnFloor;
    }
    if (delta < -toleranceCm) {
        return PlacementStatus::SunkIntoFloor;
    }
    return PlacementStatus::FloatingAboveFloor;
}

Vec3Cm TranslateInWorldSpace(
    const Transform3D& current,
    const Vec3Cm& worldDeltaCm) {
    return {
        current.locationCm.x + worldDeltaCm.x,
        current.locationCm.y + worldDeltaCm.y,
        current.locationCm.z + worldDeltaCm.z};
}

Vec3Cm TranslateInLocalSpaceYawOnly(
    const Transform3D& current,
    const Vec3Cm& localDeltaCm) {
    const double yawRad{DegreesToRadians(current.rotationDeg.yawZ)};
    const double cosYaw{std::cos(yawRad)};
    const double sinYaw{std::sin(yawRad)};

    // Unreal Left-Handed Z-Up basis vectors for Yaw around +Z:
    // Local Forward (+X) = (cosYaw,  sinYaw, 0)
    // Local Right   (+Y) = (-sinYaw, cosYaw, 0)
    // Local Up      (+Z) = (0,       0,      1)
    const double worldDx{(localDeltaCm.x * cosYaw) - (localDeltaCm.y * sinYaw)};
    const double worldDy{(localDeltaCm.x * sinYaw) + (localDeltaCm.y * cosYaw)};
    const double worldDz{localDeltaCm.z};

    return {
        current.locationCm.x + worldDx,
        current.locationCm.y + worldDy,
        current.locationCm.z + worldDz};
}

} // namespace devourer::ue_transform
```

#### File 3/3: `ue_level_transform_main.cpp`

```cpp
#include "ue_level_transform_verifier.h"

#include <cmath>
#include <iostream>
#include <string>

namespace {

using devourer::ue_transform::AuditFloorPlacement;
using devourer::ue_transform::ComputeBottomZCm;
using devourer::ue_transform::ComputeGroundedLocationZCm;
using devourer::ue_transform::ComputeTopZCm;
using devourer::ue_transform::ComputeWorldDimensionsCm;
using devourer::ue_transform::HasValidNonZeroScale;
using devourer::ue_transform::LevelActorInstance;
using devourer::ue_transform::PivotOrigin;
using devourer::ue_transform::PlacementStatus;
using devourer::ue_transform::StaticMeshAsset;
using devourer::ue_transform::Transform3D;
using devourer::ue_transform::TranslateInLocalSpaceYawOnly;
using devourer::ue_transform::TranslateInWorldSpace;
using devourer::ue_transform::Vec3Cm;

bool NearEqual(double a, double b, double eps = 1e-3) {
    return std::fabs(a - b) <= eps;
}

bool NearEqualVec(const Vec3Cm& a, const Vec3Cm& b, double eps = 1e-3) {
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
    std::cout << "=== POA42 LAB 02: DEVOURER LEVEL TRANSFORM & ASSET-VS-INSTANCE VERIFIER ===\n";
    TestSuite suite{};

    // Content Browser Assets (shared definitions in Content/*.uasset)
    StaticMeshAsset basicCubeAsset{
        "/Engine/BasicShapes/Cube",
        {100.0, 100.0, 100.0},
        PivotOrigin::CenterOfMesh};

    StaticMeshAsset basicCylinderAsset{
        "/Engine/BasicShapes/Cylinder",
        {100.0, 100.0, 100.0},
        PivotOrigin::CenterOfMesh};

    StaticMeshAsset theitiCrystalPlaceholderAsset{
        "/Game/Devourer/Placeholders/SM_TheitiShard_Proto",
        {60.0, 60.0, 150.0},
        PivotOrigin::BottomBaseOfMesh};

    // 1. Floor blockout: 12m x 10m x 0.2m (1200 x 1000 x 20 cm) whose top surface sits at Z = 0
    const LevelActorInstance shelterFloor{
        "Floor_Main",
        "01_Shelter_Structure",
        &basicCubeAsset,
        {{-0.0, 0.0, -10.0}, {0.0, 0.0, 0.0}, {12.0, 10.0, 0.2}}};
    const Vec3Cm floorDims{ComputeWorldDimensionsCm(shelterFloor)};
    suite.Expect(
        NearEqualVec(floorDims, {1200.0, 1000.0, 20.0}) &&
            NearEqual(ComputeTopZCm(shelterFloor), 0.0) &&
            NearEqual(ComputeBottomZCm(shelterFloor), -20.0),
        "CA-01",
        "Shelter floor Scale(12, 10, 0.2) at Z=-10cm yields 12m x 10m x 20cm with top flush at Z=0");

    // 2. North wall: 12m long, 30cm thick, 3.5m tall resting flush on Z=0 floor
    const double wallZ{ComputeGroundedLocationZCm(basicCubeAsset, 3.5, 0.0)};
    const LevelActorInstance northWall{
        "Wall_North",
        "01_Shelter_Structure",
        &basicCubeAsset,
        {{585.0, 0.0, wallZ}, {0.0, 0.0, 0.0}, {0.3, 10.0, 3.5}}};
    suite.Expect(
        NearEqual(wallZ, 175.0) &&
            NearEqualVec(ComputeWorldDimensionsCm(northWall), {30.0, 1000.0, 350.0}) &&
            AuditFloorPlacement(northWall, 0.0) == PlacementStatus::FlushOnFloor,
        "CA-02",
        "Center-pivot 3.5m wall requires Location.Z=+175cm to sit flush on Z=0 floor");

    // 3. Common beginner pivot trap: leaving center-pivot cylinder at Location.Z=0 sinks half underground!
    const LevelActorInstance sunkMyceliumHub{
        "MyceliumNode_Hub_Sunk",
        "02_Landmarks",
        &basicCylinderAsset,
        {{0.0, 0.0, 0.0}, {0.0, 0.0, 0.0}, {2.0, 2.0, 1.4}}};
    suite.Expect(
        AuditFloorPlacement(sunkMyceliumHub, 0.0) == PlacementStatus::SunkIntoFloor &&
            NearEqual(ComputeBottomZCm(sunkMyceliumHub), -70.0),
        "CA-03",
        "Detects center-pivot MyceliumNode at Z=0 sinking 70cm below floor");

    // 4. Floating object detection
    const LevelActorInstance floatingHub{
        "MyceliumNode_Hub_Float",
        "02_Landmarks",
        &basicCylinderAsset,
        {{0.0, 0.0, 95.0}, {0.0, 0.0, 0.0}, {2.0, 2.0, 1.4}}};
    suite.Expect(
        AuditFloorPlacement(floatingHub, 0.0) == PlacementStatus::FloatingAboveFloor &&
            NearEqual(ComputeBottomZCm(floatingHub), 25.0),
        "CA-04",
        "Detects MyceliumNode floating 25cm above floor when Location.Z=95cm instead of 70cm");

    // 5. Bottom-pivot Theiti crystal placeholder sits flush directly at Location.Z = floorTopZ (0.0)
    LevelActorInstance theitiShardA{
        "Theiti_Shard_01",
        "02_Theiti_Landmarks",
        &theitiCrystalPlaceholderAsset,
        {{200.0, -150.0, 0.0}, {0.0, 0.0, 0.0}, {1.0, 1.0, 1.0}}};
    LevelActorInstance theitiShardB{
        "Theiti_Shard_02",
        "02_Theiti_Landmarks",
        &theitiCrystalPlaceholderAsset,
        {{-250.0, 300.0, 0.0}, {0.0, 0.0, 45.0}, {1.5, 1.5, 2.0}}};
    suite.Expect(
        AuditFloorPlacement(theitiShardA, 0.0) == PlacementStatus::FlushOnFloor &&
            NearEqual(ComputeTopZCm(theitiShardA), 150.0) &&
            AuditFloorPlacement(theitiShardB, 0.0) == PlacementStatus::FlushOnFloor &&
            NearEqual(ComputeTopZCm(theitiShardB), 300.0),
        "CA-05",
        "Bottom-pivot Theiti shards sit flush at Z=0 with independent heights (150cm vs 300cm)");

    // 6. Editing ONE Instance in Details panel ONLY mutates that Instance, NOT sibling Instances or Asset!
    theitiShardA.transform.scale = {0.5, 0.5, 0.8};
    theitiShardA.transform.locationCm = {240.0, -120.0, 0.0};
    suite.Expect(
        NearEqualVec(ComputeWorldDimensionsCm(theitiShardA), {30.0, 30.0, 120.0}) &&
            NearEqualVec(ComputeWorldDimensionsCm(theitiShardB), {90.0, 90.0, 300.0}) &&
            NearEqualVec(theitiCrystalPlaceholderAsset.baseDimensionsCm, {60.0, 60.0, 150.0}),
        "CA-06",
        "Instance edit (Details panel) alters Theiti_Shard_01 without touching Shard_02 or Asset");

    // 7. Editing the shared Asset in Content Browser simultaneously affects ALL Instances referencing it!
    theitiCrystalPlaceholderAsset.baseDimensionsCm = {80.0, 80.0, 200.0};
    suite.Expect(
        NearEqualVec(ComputeWorldDimensionsCm(theitiShardA), {40.0, 40.0, 160.0}) &&
            NearEqualVec(ComputeWorldDimensionsCm(theitiShardB), {120.0, 120.0, 400.0}),
        "CA-07",
        "Asset edit (Static Mesh Editor) propagates immediately to BOTH Shard_01 and Shard_02");

    // 8-9. Zero-scale hazard guard
    const LevelActorInstance zeroScaleTrap{
        "Broken_Barricade",
        "01_Shelter_Structure",
        &basicCubeAsset,
        {{100.0, 100.0, 50.0}, {0.0, 0.0, 0.0}, {1.0, 0.0, 1.0}}};
    suite.Expect(
        !HasValidNonZeroScale(zeroScaleTrap.transform.scale) &&
            AuditFloorPlacement(zeroScaleTrap, 0.0) == PlacementStatus::InvalidDegenerateScale,
        "CA-08",
        "Rejects degenerate Scale.Y = 0.0 trap cleanly");

    LevelActorInstance missingAssetActor{"Orphan_Actor", "03_Misc", nullptr, {}};
    suite.Expect(
        AuditFloorPlacement(missingAssetActor, 0.0) == PlacementStatus::InvalidDegenerateScale &&
            NearEqualVec(ComputeWorldDimensionsCm(missingAssetActor), {0.0, 0.0, 0.0}),
        "CA-09",
        "Handles Actor instance without StaticMeshAsset safely (nullptr guard)");

    // 10-14. World Space vs Local Space translation under Unreal Left-Handed Z-Up rotation!
    const Transform3D unrotatedAtOrigin{{100.0, 200.0, 50.0}, {0.0, 0.0, 0.0}, {1.0, 1.0, 1.0}};
    suite.Expect(
        NearEqualVec(
            TranslateInWorldSpace(unrotatedAtOrigin, {50.0, 0.0, 0.0}),
            TranslateInLocalSpaceYawOnly(unrotatedAtOrigin, {50.0, 0.0, 0.0})),
        "CA-10",
        "When Rotation=(0,0,0), Local Space and World Space +X moves match identically");

    // Rotated Yaw = +90 deg: Local Forward (+X) points along World +Y; Local Right (+Y) points along World -X
    const Transform3D rotatedYaw90{{100.0, 200.0, 50.0}, {0.0, 0.0, 90.0}, {1.0, 1.0, 1.0}};
    const Vec3Cm worldMove90{TranslateInWorldSpace(rotatedYaw90, {100.0, 0.0, 0.0})};
    const Vec3Cm localForward90{TranslateInLocalSpaceYawOnly(rotatedYaw90, {100.0, 0.0, 0.0})};
    const Vec3Cm localRight90{TranslateInLocalSpaceYawOnly(rotatedYaw90, {0.0, 100.0, 0.0})};

    suite.Expect(
        NearEqualVec(worldMove90, {200.0, 200.0, 50.0}),
        "CA-11",
        "World Space +100cm X always moves North (+X) even when Actor is rotated Yaw=90 deg");

    suite.Expect(
        NearEqualVec(localForward90, {100.0, 300.0, 50.0}),
        "CA-12",
        "Local Space +100cm Forward (+X) at Yaw=+90 deg moves East along World +Y (200 -> 300)");

    suite.Expect(
        NearEqualVec(localRight90, {0.0, 200.0, 50.0}),
        "CA-13",
        "Local Space +100cm Right (+Y) at Yaw=+90 deg moves South along World -X (100 -> 0)");

    // Diagonal barricade at Yaw = +45 deg slid 100*sqrt(2) cm along its own Local +X
    const Transform3D angledBarricade{{0.0, 0.0, 60.0}, {0.0, 0.0, 45.0}, {2.5, 0.3, 1.2}};
    const double diagStep{100.0 * std::sqrt(2.0)};
    const Vec3Cm slidBarricadePos{
        TranslateInLocalSpaceYawOnly(angledBarricade, {diagStep, 0.0, 0.0})};
    suite.Expect(
        NearEqualVec(slidBarricadePos, {100.0, 100.0, 60.0}),
        "CA-14",
        "Sliding Yaw=45 deg Invader cover barricade 141.421cm in Local +X lands cleanly at (100, 100, 60)");

    // 15-16. Three-object spatial readout check (verifying exact positions & proportions of 3 landmarks)
    const LevelActorInstance myceliumNodeHub{
        "MyceliumNode_Hub_01",
        "02_Landmarks",
        &basicCylinderAsset,
        {{0.0, 0.0, 70.0}, {0.0, 0.0, 0.0}, {2.0, 2.0, 1.4}}};
    suite.Expect(
        AuditFloorPlacement(myceliumNodeHub, 0.0) == PlacementStatus::FlushOnFloor &&
            NearEqualVec(ComputeWorldDimensionsCm(myceliumNodeHub), {200.0, 200.0, 140.0}),
        "CA-15",
        "MyceliumNode_Hub_01 at (0,0,70) Scale(2,2,1.4) spans 2m diameter x 1.4m height flush on floor");

    const double distHubToShardB_XY{std::hypot(
        theitiShardB.transform.locationCm.x - myceliumNodeHub.transform.locationCm.x,
        theitiShardB.transform.locationCm.y - myceliumNodeHub.transform.locationCm.y)};
    suite.Expect(
        NearEqual(distHubToShardB_XY, std::hypot(-250.0, 300.0)) &&
            distHubToShardB_XY < 400.0,
        "CA-16",
        "Computes exact 2D planar distance (~390.51cm < 4m safe radius) from MyceliumNode to Theiti_Shard_02");

    std::cout << "--------------------------------------------------------------------------\n";
    std::cout << "SUMMARY: " << suite.passed << "/" << suite.total << " CHECKS PASSED\n";
    return (suite.passed == suite.total) ? 0 : 1;
}
```

---

### 19. Biên Dịch, Chạy Kiểm Chứng `16/16 PASS` (Debug / Release `-O2` / ASan+UBSan+LSan) & Log Đầu Ra Thực Tế

- **Lệnh biên dịch trên Windows (Developer Command Prompt for VS 2022):**
  ```text
  cl /std:c++20 /W4 /WX /EHsc ue_level_transform_verifier.cpp ue_level_transform_main.cpp /Fe:poa42_verifier.exe
  poa42_verifier.exe
  ```
- **Lệnh biên dịch & kiểm định 3 chế độ (Debug, Release `-O2`, và ASan+UBSan+LSan) đã chạy thực nghiệm trên máy chủ GCC 13.3:**
  ```text
  g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -O0 -D_GLIBCXX_ASSERTIONS ue_level_transform_verifier.cpp ue_level_transform_main.cpp -o poa42_debug && ./poa42_debug
  g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 ue_level_transform_verifier.cpp ue_level_transform_main.cpp -o poa42_release && ./poa42_release
  g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer ue_level_transform_verifier.cpp ue_level_transform_main.cpp -o poa42_asan && ./poa42_asan
  ```
- **Kết quả xuất ra thực tế (`16/16 PASS`, `0` cảnh báo, `0` lỗi bộ nhớ):**
  ```text
  === POA42 LAB 02: DEVOURER LEVEL TRANSFORM & ASSET-VS-INSTANCE VERIFIER ===
  [PASS] CA-01 - Shelter floor Scale(12, 10, 0.2) at Z=-10cm yields 12m x 10m x 20cm with top flush at Z=0
  [PASS] CA-02 - Center-pivot 3.5m wall requires Location.Z=+175cm to sit flush on Z=0 floor
  [PASS] CA-03 - Detects center-pivot MyceliumNode at Z=0 sinking 70cm below floor
  [PASS] CA-04 - Detects MyceliumNode floating 25cm above floor when Location.Z=95cm instead of 70cm
  [PASS] CA-05 - Bottom-pivot Theiti shards sit flush at Z=0 with independent heights (150cm vs 300cm)
  [PASS] CA-06 - Instance edit (Details panel) alters Theiti_Shard_01 without touching Shard_02 or Asset
  [PASS] CA-07 - Asset edit (Static Mesh Editor) propagates immediately to BOTH Shard_01 and Shard_02
  [PASS] CA-08 - Rejects degenerate Scale.Y = 0.0 trap cleanly
  [PASS] CA-09 - Handles Actor instance without StaticMeshAsset safely (nullptr guard)
  [PASS] CA-10 - When Rotation=(0,0,0), Local Space and World Space +X moves match identically
  [PASS] CA-11 - World Space +100cm X always moves North (+X) even when Actor is rotated Yaw=90 deg
  [PASS] CA-12 - Local Space +100cm Forward (+X) at Yaw=+90 deg moves East along World +Y (200 -> 300)
  [PASS] CA-13 - Local Space +100cm Right (+Y) at Yaw=+90 deg moves South along World -X (100 -> 0)
  [PASS] CA-14 - Sliding Yaw=45 deg Invader cover barricade 141.421cm in Local +X lands cleanly at (100, 100, 60)
  [PASS] CA-15 - MyceliumNode_Hub_01 at (0,0,70) Scale(2,2,1.4) spans 2m diameter x 1.4m height flush on floor
  [PASS] CA-16 - Computes exact 2D planar distance (~390.51cm < 4m safe radius) from MyceliumNode to Theiti_Shard_02
  --------------------------------------------------------------------------
  SUMMARY: 16/16 CHECKS PASSED
  ```

---

### 20. Phép Kiểm Tra Nghiệm Thu Nhanh 3 Vật Thể Ngay Trên Màn Hình Editor Của Anh

Sau khi hoàn thành Lab 01 trên máy Windows, anh hãy tự thực hiện bài kiểm tra 60 giây đúng chuẩn tiêu chí kết thúc của Bài 042 (*"xác định được vị trí và tỷ lệ của ba vật thể"*):
1. Click lần lượt vào **`MyceliumNode_Hub_01`**, **`Theiti_Shard_01`** và **`Theiti_Shard_02`** trong `Outliner`.
2. Đọc to (hoặc ghi ra giấy nháp) từ bảng `Details -> Transform`:
   - Vật này nằm cách tâm hầm `(0, 0)` bao nhiêu mét về hướng Bắc/Nam (`+X / -X`) và bao nhiêu mét về hướng Đông/Tây (`+Y / -Y`)?
   - Chiều rộng và chiều cao thực tế tính bằng **mét** của từng vật là bao nhiêu, và nó thấp hơn hay cao hơn đầu nhân vật mẫu (`~1.85 m`)?
3. Chuyển `Viewport` sang góc nhìn **`Front`** (hoặc **`Left`**) ở chế độ khung dây (*Wireframe*): nhìn thẳng ngang mặt sàn `Z = 0` để tự hào thấy đáy của cả 3 vật thể đều nằm thẳng tắp trên mặt sàn không chìm hay bay lơ lửng 1 milimet nào!

---

# CHẶNG 6 — PHẦN VI & VII. QUY TRÌNH PHỐI HỢP CÙNG AI KHI DỰNG LEVEL GREYBOX, 8 BÀI TẬP THỰC CHIẾN & CHECKLIST NGHIỆM THU

### 21. Quy Trình Phối Hợp Cùng AI Ở Bài 042 (Nhờ AI Giải Thích Thao Tác & Tính Bảng Tọa Độ Blockout Mà Không Cho Phép Vượt Phạm Vi!)

Khi làm việc với giao diện đồ họa của Unreal Editor, anh không cần mất hàng giờ mò tìm một nút bấm bị ẩn, cũng không cần bấm máy tính bỏ túi cộng trừ từng độ dày mép tường — AI làm trợ lý tính bảng tọa độ cực giỏi nếu anh **khóa chặt phạm vi Bài 042**:

#### Mẫu Prompt 1: Nhờ AI tính sẵn Bảng Thông Số `Transform` cho một căn phòng Greybox mới
> *"Anh đang học Bài 042 (Editor, Level và Transform) trên Unreal Engine 5 (`1 UU = 1 cm`). Anh muốn dựng một phòng hành lang chữ L nối tiếp căn hầm `Devourer` bằng duy nhất các khối `Basic Shapes -> Cube / Cylinder / Cone` (kích thước khuôn gốc `100×100×100 cm`, tâm `Center-Pivot`).*
> *Yêu cầu không gian:*
> *- Sàn hành lang dài `8m` theo trục `+X`, rộng `4m` theo trục `Y`, dày `20cm`, mặt trên của sàn nằm đúng tại `Z = 0`.*
> *- Hai bức tường dọc hai bên dày `30cm`, cao `3.5m` đứng khít trên mặt sàn `Z = 0` và không đè trùng gây `Z-Fighting`.*
> *- Đặt 1 mốc tinh thể `Theiti_Outpost` (`Cone`) cao `1.8m`, rộng đáy `1m` ở cuối hành lang.*
> *Giới hạn phạm vi (Scope Lock): CHỈ xuất ra bảng thông số `Location (X, Y, Z)`, `Rotation`, `Scale` và giải thích phép tính tâm `Pivot`; TUYỆT ĐỐI KHÔNG viết code C++ hay Blueprint gameplay ngoài phạm vi Bài 042."*

#### Mẫu Prompt 2: Hỏi nhanh thao tác Editor khi gặp hiện tượng lạ trên màn hình
> *"Anh đang thao tác trong `Viewport` của Unreal Editor (Bài 042, chế độ thiết kế chưa bấm Play). Hiện tượng đang gặp: `[Ví dụ: Kéo mũi tên dịch chuyển mà khối hộp cứ nhảy từng bước 50cm không đặt sát vào bệ được / Hoặc lỡ tắt mất bảng Details bên phải]`. Hãy chỉ cho anh đúng tên nút/menu trên giao diện UE5 và giải thích cơ chế của nút đó trong 3 gạch đầu dòng ngắn gọn."*

---

### 22. Bài Tập Thực Chiến (8 Bài A – H Có Đáp Án Đối Chiếu) & Checklist Nghiệm Thu Bài 042

#### Bài A (Phân biệt rạch ròi Sửa `Asset` so với Sửa `Instance` trong 2 kịch bản đối lập)
Trong màn chơi `Lvl_DevourerShelter_01`, anh đã kéo cùng một tài sản hình nón `SM_TheitiProto` từ `Content Browser` ra đặt thành **5 mốc tinh thể** (`Theiti_01` đến `Theiti_05`) rải rác quanh hầm.
Hãy nêu chính xác nơi cần thao tác và kết quả lưu xuống tệp nào cho 2 yêu cầu khác nhau dưới đây:
1. **Yêu cầu 1:** Riêng mốc `Theiti_04` nằm ở góc khuất cần phóng to cao gấp `3` lần và nghiêng `Yaw = 30°` để làm cột mốc định hướng cho người chơi, còn 4 mốc kia giữ nguyên.
2. **Yêu cầu 2:** Họa sĩ 3D vừa cập nhật lại hình dáng lưới đa giác của chính khuôn `SM_TheitiProto` trong `Content Browser` để cả 5 mốc trong hầm này (và 20 mốc ở màn chơi khác) đồng loạt sắc cạnh hơn mà không phải đi đặt lại từng cái.

<details>
<summary>👉 Bấm để xem lời giải Bài A</summary>

1. **Với Yêu cầu 1 (Sửa riêng 1 `Instance`):**
   - Click chọn riêng **`Theiti_04`** trong `Viewport` hoặc `Outliner` -> chỉnh `Scale` và `Rotation (Yaw = 30°)` ngay trên bảng **`Details`**.
   - Thay đổi chỉ tác động lên `Theiti_04` và được lưu vào tệp màn chơi **`Lvl_DevourerShelter_01.umap`**. Bốn mốc còn lại và khuôn gốc trong `Content Browser` giữ nguyên `100%`.
2. **Với Yêu cầu 2 (Cập nhật `Asset` gốc dùng chung):**
   - Thao tác trực tiếp trên tài sản gốc **`SM_TheitiProto`** trong **`Content Browser`** (*Reimport / Static Mesh Editor*) rồi bấm Save.
   - Dữ liệu lưu vào tệp **`SM_TheitiProto.uasset`**, và ngay lập tức toàn bộ `5` `Instance` trong hầm hiện tại cùng `20` `Instance` ở màn chơi khác đều tự động hiển thị hình dáng mới (trong khi vị trí và tỷ lệ `Scale` riêng của từng mốc vẫn được giữ nguyên!).
</details>

---

#### Bài B (Đọc bảng `Transform` — Xác định vị trí, kích thước thực tế và cao độ đỉnh/đáy của 3 vật thể!)
Cho 3 `Instance` đặt trong Level đều được kéo ra từ các khối `Basic Shapes` gốc **`100 × 100 × 100 cm`** có tâm **`Center-Pivot`**:
- **Vật 1 (`Platform_SafeZone` — `Cube`):** `Location = (0, 0, 20)`, `Rotation = (0, 0, 0)`, `Scale = (6.0, 6.0, 0.4)`.
- **Vật 2 (`MyceliumNode_Core` — `Cylinder`):** `Location = (0, 0, 115)`, `Rotation = (0, 0, 0)`, `Scale = (1.2, 1.2, 1.5)`.
- **Vật 3 (`Theiti_Beacon` — `Cone`):** `Location = (250, -200, 130)`, `Rotation = (0, 0, 60)`, `Scale = (0.6, 0.6, 1.8)`.

Hãy tính chính xác:
1. Kích thước thực tế (`Rộng X × Dài Y × Cao Z` theo **mét** và **cm**) của cả 3 vật thể.
2. Cao độ mặt đáy (`Bottom Z`) và mặt đỉnh (`Top Z`) của **Vật 1 (`Platform_SafeZone`)** là bao nhiêu `cm`?
3. Kiểm tra xem **Vật 2 (`MyceliumNode_Core`)** và **Vật 3 (`Theiti_Beacon`)** đang đứng chạm khít trên mặt đỉnh của `Platform_SafeZone`, bị chìm hay đang bay lơ lửng?

<details>
<summary>👉 Bấm để xem lời giải Bài B</summary>

1. **Kích thước thực tế (`100 cm × Scale`):**
   - **`Platform_SafeZone`**: `600 cm × 600 cm × 40 cm` (**`6 m × 6 m × 0.4 m`**).
   - **`MyceliumNode_Core`**: `120 cm × 120 cm × 150 cm` (đường kính **`1.2 m`**, cao **`1.5 m`**).
   - **`Theiti_Beacon`**: `60 cm × 60 cm × 180 cm` (đáy **`0.6 m`**, cao **`1.8 m`**).
2. **Cao độ của bệ `Platform_SafeZone` (cao `40 cm`, nửa chiều cao `20 cm`, tâm ở `Z = 20`):**
   - Mặt đáy `Bottom Z = 20 - 20 = 0 cm`.
   - Mặt đỉnh `Top Z = 20 + 20 = +40 cm`!
3. **Kiểm tra tiếp xúc với mặt đỉnh bệ (`Z = +40 cm`):**
   - **`MyceliumNode_Core`**: Cao `150 cm` (nửa chiều cao `75 cm`), tâm ở `Z = 115` -> Đáy `Bottom Z = 115 - 75 = +40 cm` -> **Đứng chạm khít hoàn hảo (`FlushOnFloor`) trên mặt bệ `Platform_SafeZone`!**
   - **`Theiti_Beacon`**: Cao `180 cm` (nửa chiều cao `90 cm`), tâm ở `Z = 130` -> Đáy `Bottom Z = 130 - 90 = +40 cm` -> **Cũng đứng chạm khít hoàn hảo trên mặt bệ `Platform_SafeZone`** (tại góc tọa độ `X = +2.5 m` hướng Bắc, `Y = -2.0 m` hướng Tây)!
</details>

---

#### Bài C (Tính nhanh `Location.Z` chuẩn cho vật đặt trên bục cao)
Trên một chiếc bục đá có mặt trên cùng nằm ở cao độ **`Z = +80 cm`**, anh muốn đặt một khối hộp tiếp tế `SupplyCrate_Placeholder` (`Basic Cube` gốc `100 cm`, tâm `Center-Pivot`) có **`Scale = (0.8, 0.6, 0.9)`** nằm chạm khít mặt bục.
1. Hộp tiếp tế này cao thực tế bao nhiêu `cm`?
2. Anh phải nhập **`Location.Z`** bằng bao nhiêu `cm`? (Và nếu trên Editor muốn máy tự đặt đáp xuống mặt bục mà không cần gõ tay thì bấm phím tắt nào?)

<details>
<summary>👉 Bấm để xem lời giải Bài C</summary>

1. **Chiều cao thực tế của hộp:** `100 cm × 0.9 = 90 cm` (nửa chiều cao tính từ tâm `Center-Pivot` tới đáy hộp là `90 / 2 = 45 cm`).
2. **`Location.Z` cần nhập:** `Cao độ mặt bục + Nửa chiều cao hộp = 80 + 45 = +125.0 cm`!
   *(Trên Editor, anh cũng có thể kéo hộp lên cao hơn mặt bục tại đúng vị trí `(X, Y)` của bục rồi bấm phím **`End`** để đáy hộp tự đáp khít xuống `Z = +80 cm`!).*
</details>

---

#### Bài D (Truy vết dịch chuyển `World Space` so với `Local Space` dưới góc xoay `Yaw`)
Một trụ mô phỏng đèn pha **`Invader_Spotlight_Dummy`** đang đặt tại **`Location = (300, 100, 90)`** và đã được xoay **`Rotation = (0, 0, 180)`** (`Yaw = 180°`, tức là quay mặt ngược hẳn về hướng Nam `-X` của bản đồ!).
Hãy xác định tọa độ `Location` mới của trụ đèn pha trong 2 trường hợp:
1. Anh để chế độ **`World Space` (🌐)** và kéo mũi tên Đỏ (`+X`) đi **`+150 cm`**.
2. Từ vị trí gốc `(300, 100, 90)`, anh chuyển sang chế độ **`Local Space` (📦)** và kéo mũi tên Đỏ (`+X` nội tại — tức hướng trước mặt của riêng trụ đèn!) đi **`+150 cm`**.

<details>
<summary>👉 Bấm để xem lời giải Bài D</summary>

1. **Ở chế độ `World Space`:** Trục `+X` luôn cố định theo hướng Bắc của thế giới bất chấp góc xoay của vật -> `X` tăng thêm `150`: tọa độ mới là **`(450, 100, 90)`**.
2. **Ở chế độ `Local Space`:** Vì vật đã xoay `Yaw = 180°` (`cos 180° = -1, sin 180° = 0`), hướng trước mặt nội tại (`Local +X`) của trụ đèn đang chỉ thẳng về hướng Nam (`World -X`)! Kéo `+150 cm` theo mũi tên Đỏ nội tại sẽ làm `X` thế giới giảm đi `150`: `300 - 150 = 150` -> tọa độ mới là **`(150, 100, 90)`**!
</details>

---

#### Bài E (Bắt bệnh khi bấm `Play` — Biển báo `BAD size` và lỗi nhắm Con Mắt `Outliner`)
Một bạn mới học dựng xong phòng hầm gặp liền **2 chuyện lạ** khi bấm `Play (Alt + P)`:
- **Chuyện lạ 1:** Lúc dựng phòng thấy vướng tầm nhìn nên bạn bấm tắt biểu tượng **Con mắt** cạnh bức tường `Wall_South` trong bảng `Outliner` cho tường biến mất, nhưng vừa bấm `Play` chạy nhân vật về phía Nam thì... bức tường lại hiện hình chắn ngang mặt!
- **Chuyện lạ 2:** Bạn kéo `PlayerStart` xuống `Location.Z = 10` cho "sát mặt đất `Z = 0`", thấy trên `PlayerStart` hiện dòng chữ **`BAD size`**, bấm `Play` thì nhân vật rơi thẳng xuyên qua sàn xuống vực đen!

Hãy giải thích nguyên nhân cơ học của cả hai chuyện lạ trên!

<details>
<summary>👉 Bấm để xem lời giải Bài E</summary>

1. **Chuyện lạ 1 (Con mắt trong `Outliner`):** Biểu tượng Con mắt ở `Outliner` chỉ tắt hiển thị tạm thời ở chế độ biên tập (*Editor-only visibility*) để người thiết kế nhìn xuyên vào phòng, hoàn toàn không ẩn hay tắt va chạm của `Instance` đó khi chạy game!
2. **Chuyện lạ 2 (`PlayerStart` ở `Z = 10` báo `BAD size`):** Đối tượng `PlayerStart` có một viên nang va chạm (*Capsule*) đại diện cho thân hình nhân vật cao khoảng `176–192 cm` với tâm ở giữa viên nang! Đặt tâm `PlayerStart` ở `Z = 10` làm toàn bộ nửa chân dưới dài `~90 cm` của viên nang **cắm xuyên xuống dưới mặt sàn `Z = 0`**, gây xung đột va chạm ngay lúc sinh nhân vật (`BAD size`) nên Engine không đặt được nhân vật lên sàn hoặc đẩy tụt nhân vật xuyên xuống dưới đáy sàn! Chỉ cần nâng `PlayerStart` lên `Z = 100` là hết ngay.
</details>

---

#### Bài F (Cứu nguy kỷ luật Lưu Bài — `Ctrl + S` vs `Ctrl + Shift + S` và bẫy `PIE`)
Hãy giải thích ngắn gọn hậu quả khác nhau giữa 2 sai lầm thao tác sau:
1. Đang ở chế độ chạy thử `Play` (hoặc `Simulate`), anh dịch chuyển 4 mốc `Theiti` sang vị trí mới rồi bấm `Esc`.
2. Đã thoát chế độ `Play`, anh chỉnh cả bố cục màn chơi `Lvl_DevourerShelter_01` lẫn sửa một tài sản mẫu trong `Content Browser`, nhưng trước khi tắt máy chỉ bấm `Ctrl + S` ở `Viewport` rồi tắt ngang hoặc bỏ qua bảng nhắc lưu các tệp còn dấu `*`.

<details>
<summary>👉 Bấm để xem lời giải Bài F</summary>

1. **Sai lầm 1 (Sửa trong lúc đang `Play`):** Mọi thay đổi thực hiện trên bản sao thế giới chạy thử trong RAM (*PIE Runtime World*) sẽ bị hủy bỏ hoàn toàn ngay khi bấm `Esc` (`Stop`), làm mất trắng vị trí mới của 4 mốc `Theiti`.
2. **Sai lầm 2 (Chỉ bấm `Ctrl + S` và bỏ qua dấu `*` của Asset khác):** `Ctrl + S` ở `Viewport` chỉ lưu tệp màn chơi `.umap` đang mở; các tệp tài sản `.uasset` khác trong `Content Browser` còn dấu hoa thị `*` nếu không lưu qua **`Ctrl + Shift + S` (`Save All`)** sẽ mất toàn bộ chỉnh sửa chưa ghi xuống đĩa!
</details>

---

#### Bài G (Kết nối C++20 với Không gian Level — Viết hàm kiểm tra Mốc `Theiti` có nằm trong Vùng Phủ Rễ `MyceliumNode` hay không!)
Dùng lại các `struct Vec3Cm` và `LevelActorInstance` ở **Lab 02** (và kỹ thuật **so sánh bình phương khoảng cách để tránh phép căn bậc hai `std::sqrt` tốn kém** trong Bài toán 4 của *Prototype of Devourer*!), anh hãy viết một hàm C++20 sạch gọn:
`bool IsWithinMyceliumSafeRadius2D(const LevelActorInstance& myceliumNode, const LevelActorInstance& targetActor, double safeRadiusCm)`
kiểm tra xem trên mặt phẳng ngang `(X, Y)`, tâm của `targetActor` có nằm trong (hoặc chạm biên) bán kính vùng an toàn `safeRadiusCm` của `myceliumNode` hay không (nếu `safeRadiusCm < 0` thì trả `false`).

<details>
<summary>👉 Bấm để xem lời giải chuẩn C++20 Bài G</summary>

```cpp
bool IsWithinMyceliumSafeRadius2D(
    const devourer::ue_transform::LevelActorInstance& myceliumNode,
    const devourer::ue_transform::LevelActorInstance& targetActor,
    double safeRadiusCm) {
    if (safeRadiusCm < 0.0) {
        return false;
    }
    const double dx{
        targetActor.transform.locationCm.x - myceliumNode.transform.locationCm.x};
    const double dy{
        targetActor.transform.locationCm.y - myceliumNode.transform.locationCm.y};
    const double distSquaredCm2{(dx * dx) + (dy * dy)};
    const double radiusSquaredCm2{safeRadiusCm * safeRadiusCm};
    return distSquaredCm2 <= radiusSquaredCm2;
}
```
*(Thử nhẩm với số liệu hầm `Lvl_DevourerShelter_01`: `MyceliumNode_Hub_01` ở `(0, 0)`, `Theiti_Shard_01` ở `(200, -150)` -> `dx^2 + dy^2 = 40000 + 22500 = 62500 = 250^2`, tức cách đúng **`250 cm` (`2.5 mét`)**! Nếu `safeRadiusCm = 400.0` (`4 mét`), hàm trả `true` ngay lập tức mà không tốn một phép `sqrt` nào!).*
</details>

---

#### Bài H (Giữ vững Kỷ luật Lộ trình khi làm việc cùng AI)
Khi anh gửi ảnh chụp căn hầm Greybox `Lvl_DevourerShelter_01` cho AI để hỏi cách căn thẳng hàng hai bức vách chắn góc `45°`, AI nhiệt tình đề xuất:
> *"Căn phòng trông còn đơn điệu quá! Để mình hướng dẫn bạn mở Level Blueprint nối 40 node hệ thống trừ máu độc ngoài vùng rễ, viết luôn AI cây hành vi Behavior Tree cho Invader bắn đạn và gắn hệ thống Widget thanh máu lên màn hình ngay trong bài này nhé!"*

Dựa vào mục tiêu sư phạm của Bài 042 và kỹ năng khóa phạm vi ở Bài 039, vì sao anh nên **từ chối dứt khoát** lời đề nghị "khuyến mãi" đó?

<details>
<summary>👉 Bấm để xem lời giải Bài H</summary>

- Ở **Bài 042**, mục tiêu cốt lõi là làm chủ không gian 3D, `Asset` vs `Instance`, đơn vị `1 UU = 1 cm` và `Transform` qua một bản phác thảo **Greybox sạch không vướng hệ thống gameplay**.
- Nhồi nhét sớm 40 node Blueprint, Behavior Tree và UI Widget khi chưa học **Bài 043 (Blueprint & luồng thực thi)**, **Bài 044 (Actor & Component)**, **Bài 047 (Overlap)** hay **Bài 074 (HUD)** sẽ biến bài học nền tảng thành việc "chép mù hộp đen theo đuôi AI", phá vỡ hoàn toàn khả năng hiểu bản chất từng tầng kiến trúc! Phản hồi chuẩn của người chỉ huy: *"Cảm ơn, giữ đúng phạm vi Bài 042: chỉ hướng dẫn thao tác chuyển `Local Space` (`Ctrl + ~`) và bậc `Grid Snap` để căn thẳng hàng hai bức vách `45°`, chưa thêm bất kỳ logic gameplay nào."*
</details>

---

### Bảng Checklist Tự Kiểm Nghiệm Thu Bài 042

Trước khi bước sang **Bài 043 (`Unreal Blueprint và luồng thực thi` — lần đầu tiên thổi sức sống logic vào vật thể trong Editor!)**, anh tự tích kiểm 6 tiêu chí hoàn thành sau:

- [ ] **Làm chủ Bốn Khu Vực Cốt Lõi & Điều hướng 3D:** Mở/khôi phục được `Viewport`, `Outliner`, `Details`, `Content Browser` (`Ctrl + Space`); bay camera mượt bằng `Chuột phải + WASD/QE + Lăn chuột` và luôn nhớ phím **`F`** để thu tâm về vật đang chọn.
- [ ] **Phân biệt dứt khoát `Level` – `Asset` – `Instance`:** Giải thích rõ vì sao chỉnh `Transform` trên bảng `Details` chỉ đổi **1 `Instance`** trong `.umap`, còn sửa `Asset` gốc trong `Content Browser` sẽ đổi đồng loạt **mọi `Instance`** dùng chung khuôn `.uasset` đó.
- [ ] **Đọc thông suốt Hệ trục `R-G-B = X-Y-Z` & Đơn vị `1 UU = 1 cm`:** Tính nhẩm ngay được kích thước mét thật từ `Scale` của khối cơ bản `100×100×100 cm`, không bao giờ nhập `Scale = 0`, và biết tính `Location.Z` theo tâm `Pivot` (hoặc dùng phím `End`) để vật đứng khít mặt sàn.
- [ ] **Dùng đúng `Snapping` và `World Space` / `Local Space` (`Ctrl + ~`):** Ghép tường vuông khít không hở sáng, không đè trùng gây `Z-Fighting`, và trượt mượt vật thể đã xoay góc nghiêng theo trục nội tại `Local Space`.
- [ ] **Hoàn thành căn hầm Greybox & Xác định chuẩn 3 vật thể:** Đã dựng phòng đơn giản, đặt mốc `MyceliumNode` + tinh thể `Theiti` placeholder, thử đổi bố cục vách chắn, bấm `Play` kiểm tra không dính `BAD size` và đọc chính xác vị trí + tỷ lệ của 3 vật thể bất kỳ.
- [ ] **Kỷ luật Lưu & Thoát `Play`:** Luôn bấm `Esc` thoát hẳn chế độ `Play` trước khi sửa cảnh và luôn dùng **`Ctrl + Shift + S` (`Save All`)** để không sót dấu `*` nào.

---

> 🚀 **Điểm đến tiếp theo — Bài 043: UNREAL BLUEPRINT VÀ LUỒNG THỰC THI (Nối Dây Tư Duy Điều Kiện & Hàm Từ C++ Sang Đồ Thị Trực Quan!)**
> Căn hầm `Lvl_DevourerShelter_01` cùng các mốc tinh thể `Theiti` đã đứng vững vàng trong không gian 3D, nhưng hiện tại chúng mới chỉ là những bức tượng tĩnh! Ở **Bài 043**, anh em mình sẽ mở cánh cửa **Unreal Blueprint**: thấy tận mắt cách những câu lệnh `if/else` (Bài 007), hàm có tham số (Bài 010), `struct`/biến thành viên (Bài 019, 025) biến hình thành **Node**, **Pin Thực Thi màu trắng (*Execution Pin*)** và **Pin Dữ Liệu màu sắc (*Data Pin*)** khởi chạy từ sự kiện **`Event BeginPlay`** — để anh đọc và điều khiển luồng chạy Blueprint trong vắt như đọc code C++, đồng thời giữ đúng ranh giới kiến trúc **không biến toàn bộ dự án thành đám mạng nhện Blueprint rối rắm**!
