# PATH OF AWAKENING — BÀI 045: MESH, MATERIAL VÀ COLLISION CƠ BẢN
**Giải Phẫu Ba Lớp Độc Lập Của Vật Thể 3D (`Static Mesh` Hình Dạng · `Material` Bề Mặt GPU · `Collision` Vỏ Vật Lý CPU) · Chân Lý Sống Còn `"Hình Ảnh Đẹp Không Đồng Nghĩa Với Va Chạm Đúng"` · Quy Trình 10 Giây Kiểm Định Tỷ Lệ (`Approx Size`), Tâm `Pivot` & Khung Xanh `Simple Collision` Của Placeholder · Chế Tác Chất Liệu Tinh Thể `Theiti` Phát Quang Sinh Học (`Emissive`) & `Material Instance` Đổi Màu Tức Thì Không Chờ Dịch Shader · Kiểm Chứng Vùng Đi Được (`NoCollision`) Với Vùng Bị Chặn (`BlockAll`) Qua Kính X-Quang `Player Collision`**

- **Vị trí trong lộ trình POA96:** Phần 06 — Unreal Editor và bản chạy đầu tiên (*Nền dùng được — Bài thứ 5/8 của Phần 06 (`Bài 045/096`), khoác diện mạo phát quang sinh học và lớp vỏ vật lý chuẩn xác lên căn hầm `Lvl_DevourerShelter_01` cùng cụm tài nguyên `BP_TheitiResourceCluster`!*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — Tạo bộ chất liệu tinh thể lõi linh hồn **`M_TheitiCrystal_Master`** cùng các biến thể tức thì (`MI_Theiti_Active` phát sáng xanh lục lam giữa hầm tối, `MI_Theiti_Dormant` đá xám ngủ đông, `MI_Mycelium_Moss` thảm sợi nấm trải sàn); thiết lập và kiểm chứng thực địa một vùng đi bộ xuyên qua được (thảm rêu nấm `NoCollision`) đối lập với một vùng chặn cứng bước chân (trụ tinh thể chắn lối `BlockAll`).
- **Kiến thức tiền đề dùng lại:**
  - **Bài 042:** Không gian `Level`, đơn vị chuẩn `1 UU = 1 cm`, điểm tâm neo `Pivot`, tỷ lệ `Scale` và sự khác biệt giữa sửa `Asset` gốc với sửa `Instance` ngoài cảnh.
  - **Bài 044:** Kiến trúc `Actor` chứa cây `Scene Component` (tách riêng nhánh `StaticMeshComponent` hiển thị với nhánh `Collision Component` tương tác).
- **Đích cần đạt của Bài 045 (`Nền dùng được`):**
  1. Giải thích rành mạch vai trò tách biệt hoàn toàn của **3 lớp**: **`Mesh`** (biểu diễn hình dạng lưới đa giác), **`Material`** (biểu diễn chất liệu/ánh sáng bề mặt trên GPU) và **`Collision`** (vỏ toán học dùng cho tương tác vật lý trên CPU).
  2. Biết mở *Static Mesh Editor* để kiểm tra **tỷ lệ kích thước gốc (`Approx Size`)**, **vị trí tâm `Pivot`** và **vỏ va chạm đơn giản (`Simple Collision`)** của mọi khối placeholder trước khi đưa vào màn chơi.
  3. Tự tạo được một **Material pha lê phát sáng đơn giản** và tạo **`Material Instance`** chỉnh màu/độ nhám/độ phát sáng tức thì trên mesh có sẵn; kiểm chứng rõ ràng một vùng nhân vật đi qua được và một vùng nhân vật bị chặn lại.
  4. **Thay đổi độc lập bề mặt (`Material`) hoặc va chạm (`Collision`)** mà lớp kia không hề bị ảnh hưởng; khắc cốt ghi tâm nguyên tắc kỹ sư: **không bao giờ nhìn hình ảnh 3D đẹp mà suy ra vùng va chạm vật lý bên dưới đã đúng**.

> [!IMPORTANT]
> **Minh bạch môi trường kiểm chứng (`Beo × Trang`):**
> - **Lab 01 (Thực hành trên Unreal Editor):** Hướng dẫn 7 bước cầm tay chỉ việc tạo `M_TheitiCrystal_Master` + 3 `Material Instance`, kiểm tra `Simple Collision` trong Static Mesh Editor, bật kính X-quang `Player Collision` và chạy nhân vật kiểm thử vùng đi được vs vùng bị chặn trên máy Windows của anh.
> - **Lab 02 (Công cụ C++20 kiểm định độc lập `Mesh – Material – Collision` `16/16 PASS`):** Em đã viết bộ công cụ `mesh_material_collision_auditor` bằng Standard C++20 mô phỏng chính xác 3 lớp dữ liệu, phép giao cắt hộp va chạm 3D (`AABB`), lỗi *Tường Ma* thiếu vỏ va chạm, lỗi *Vòm Cửa Bít Kín* và lỗi lệch tâm `Pivot`, **đã biên dịch và chạy kiểm chứng thực tế `16/16 PASS` (`Debug` / `Release -O2` / `ASan+UBSan+LSan`)** ngay trên máy chủ!

---

## Bản đồ 6 Chặng Tự Học — Bài 045

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :---: | :---: |
| **Chặng 1** | **Phần I** | Giải phẫu **3 lớp độc lập (`Mesh` · `Material` · `Collision`)** trên GPU và CPU; 2 minh chứng kinh điển vì sao *"Hình ảnh đẹp ≠ Va chạm đúng"*; quy trình 10 giây kiểm tra `Approx Size`, `Pivot`, `Simple Collision` & vá nhanh Mesh thiếu vỏ va chạm | `01 – 04` | ~25 phút |
| **Chặng 2** | **Phần II** | Bốn thông số PBR cốt lõi (`Base Color`, `Metallic`, `Roughness`, `Emissive`); dựng đồ thị `M_TheitiCrystal_Master` 5 node; bí quyết **`Master Material` vs `Material Instance`** đổi ánh sáng phát quang trong `0.001` giây không chờ dịch Shader | `05 – 08` | ~25 phút |
| **Chặng 3** | **Phần III** | Ba thái độ vật lý cơ bản (`BlockAll`, `NoCollision`, `OverlapAllDynamic`); kính X-quang **`Player Collision` Viewmode**; thí nghiệm 2×2 chứng minh đổi `Material` và đổi `Collision` hoàn toàn độc lập & cấu hình chuẩn trên `BP_TheitiResourceCluster` | `09 – 12` | ~25 phút |
| **Chặng 4** | **Phần IV** | Cạm bẫy kinh điển của `Scale` âm / lệch trục lên lưới va chạm, lỗi mặt tam giác một chiều (*Backface Culling*), lạm dụng `Use Complex Collision As Simple` trên mesh nặng & bảng chẩn đoán 5 sự cố thị giác – vật lý | `13 – 16` | ~20 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** **Lab 01** (7 bước chế tác Material pha lê `Theiti` & kiểm thử vùng đi được / bị chặn trên Unreal Editor) + **Lab 02** (Project C++20 `3` file kiểm định 3 lớp độc lập & bắt 4 lỗi Placeholder đạt `16/16 PASS`) | `17 – 20` | ~30 phút |
| **Chặng 6** | **Phần VI & VII** | Quy trình nhờ AI gợi ý công thức thông số PBR cho các chất liệu trong *Prototype of Devourer*, 8 bài tập thực chiến (bắt lỗi tường ma, sửa vòm cửa bịt kín, tính màu `Emissive`, chọn `Simple` vs `Complex`) & Checklist nghiệm thu | `21 – 22` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. BA LỚP ĐỘC LẬP CỦA MỘT VẬT THỂ 3D (`MESH` · `MATERIAL` · `COLLISION`) & VÌ SAO `"HÌNH ẢNH ĐẸP ≠ VA CHẠM ĐÚNG"`

### 01. Giải Phẫu Ba Lớp Vật Lý Dưới Nắp Máy Unreal Engine: Ai Chạy Trên GPU Vẽ Hình, Ai Chạy Trên CPU Chặn Bước Chân?

Trong đời thực, khi tay anh chạm vào một tảng thạch anh xanh: hình thù sắc cạnh, ánh sáng xanh lấp lánh và độ cứng rắn không cho tay xuyên qua đều nằm chung trong các nguyên tử silic của cùng một viên đá.
Vì quen với trực giác đời thực đó, `95%` người mới bước vào làm game 3D đều mặc định trong đầu một giả định sai lầm: *"Hễ trên màn hình mình nhìn thấy một tảng đá đặc đẹp mắt thì tất nhiên nhân vật chạy tới sẽ đụng phải tảng đá đó!"*

Trong động cơ game 3D như Unreal Engine 5, **vật thể anh thấy trên màn hình thực chất là màn ảo thuật phối hợp của BA LỚP DỮ LIỆU HOÀN TOÀN ĐỘC LẬP chạy trên hai bộ vi xử lý khác hẳn nhau**:

```mermaid
flowchart TD
    Comp["StaticMeshComponent đặt trong màn chơi (Ví dụ: Trụ tinh thể Theiti)"]
    L1["LỚP 1 — MESH (Hình dạng khung lưới - GPU): Tập hợp các đỉnh 3D nối thành mặt tam giác rỗng ruột, hoàn toàn vô sắc và không tự có độ cứng!"]
    L2["LỚP 2 — MATERIAL (Chất liệu bề mặt - GPU Shader): Lớp sơn ánh sáng quy định màu sắc, độ nhẵn bóng pha lê & độ phát quang Emissive!"]
    L3["LỚP 3 — COLLISION (Vỏ va chạm vật lý - CPU Chaos Physics): Khối hộp/viên nang toán học VÔ HÌNH quyết định chặn bước chân hay cho đi xuyên qua!"]

    Comp --> L1
    Comp --> L2
    Comp --> L3
```

Hãy đọc kỹ bảng tách bạch **Ba Lớp Trực Giao (*Three Orthogonal Layers*)** này:

| Lớp cấu thành | Tên tài sản / Thiết lập trong UE5 | Bộ phận phần cứng xử lý | Câu hỏi duy nhất mà lớp này trả lời | Có biết sự tồn tại của 2 lớp kia không? |
| :--- | :--- | :---: | :--- | :--- |
| **1. `Mesh`** *(Hình dạng)* | `Static Mesh` (`SM_... .uasset`) | **GPU** *(Đỉnh & Tam giác)* | *"Vật thể này có đường nét hình khối (vuông, nón, trụ, gai góc) ra sao?"* | **Không!** Một `Mesh` chưa gán `Material` chỉ hiện màu caro xám trắng mặc định (*WorldGridMaterial*). |
| **2. `Material`** *(Bề mặt)* | `Material` / `Material Instance` (`M_` / `MI_ .uasset`) | **GPU** *(Pixel Shader)* | *"Bề mặt các tam giác kia phản chiếu ánh sáng màu gì, bóng loáng hay nhám xỉn, có tự phát sáng trong đêm không?"* | **Không!** Anh sơn `Material` thành kim cương cứng hay làn khói mờ thì bộ máy vật lý CPU **hoàn toàn mù không nhìn thấy**! |
| **3. `Collision`** *(Va chạm)* | Vỏ `Simple Collision` + `Collision Presets` | **CPU** *(Chaos Physics Engine)* | *"Khi viên nang của nhân vật tiến vào vùng không gian này: **Chặn cứng (`Block`)**, **Đi xuyên có báo hiệu (`Overlap`)** hay **Bỏ qua (`NoCollision`)**?"* | **Không!** CPU chỉ giải phương trình giao cắt giữa các khối toán học vô hình, chẳng cần biết GPU đang vẽ màu gì hay thậm chí có đang ẩn hình đi hay không! |

---

### 02. Hai Minh Chứng Kinh Điển Khắc Sâu Chân Lý: `"Không Suy Ra Hình Ảnh Đẹp Đồng Nghĩa Với Va Chạm Đúng"`!

Khi đã hiểu GPU vẽ `Mesh + Material` còn CPU tính `Collision` riêng biệt, anh sẽ giải thích được ngay lập tức **2 tai nạn kinh điển nhất** mà mọi người làm game 3D đều gặp khi nhập mô hình hoặc xếp màn chơi:

1. **Tai nạn 1 — "Tảng Đá Ma" (*The Ghost Rock Trap*):**
   - Anh tải một tảng đá hang động 3D cực kỳ chi tiết (`4.500` mặt tam giác, sơn `Material` rêu ẩm đẹp như phim điện ảnh) về đặt chắn ngang hành lang để ngăn người chơi đi tắt.
   - Bấm `Play`: Nhân vật chạy thẳng... **xuyên tọt qua bụng tảng đá** như đi qua không khí!
   - **Thủ phạm:** Họa sĩ 3D khi xuất file mô hình chỉ xuất phần lưới hình ảnh (`Mesh`), **quên tạo lớp vỏ `Simple Collision` bên trong tài sản `Static Mesh`**! Dù trên bảng `Details` ngoài màn chơi anh có để `Collision Presets = BlockAll` đi chăng nữa, vì bản thân cái `Mesh` không hề có bất kỳ khối vỏ va chạm nào (`0 Collision Primitives`), CPU vật lý coi chỗ đó là khoảng không trống rỗng!
2. **Tai nạn 2 — "Bức Tường Tàng Hình Giữa Cửa Vòm" (*The Sealed Archway Trap*):**
   - Anh đặt một khung cổng vòm hang đá hình chữ U ngược (`Archway`) cao `3 mét`, rộng `4 mét`. Nhìn bằng mắt thường trên `Viewport`, ở giữa hai chân cổng là lối đi trống hoác rộng thênh thang!
   - Bấm `Play`: Nhân vật bước tới giữa cửa trống không thì... **cộc đầu đứng khựng lại không bước qua nổi**, cứ như có tấm kính vô hình bịt kín cửa!
   - **Thủ phạm:** Khi nhập cổng vòm vào Engine, người nhập để chế độ sinh tự động **1 khối hộp va chạm bao ngoài duy nhất (*Single Bounding Box Collision*)** bọc phủ từ mép trái sang mép phải cổng, vô tình **bít kín luôn khoảng rỗng hình chữ U ở giữa**! Với mắt người chơi (nhìn GPU), cửa đang mở toang; nhưng với hệ vật lý (nhìn CPU), đó là một bức tường hộp đặc kín mít! *(Muốn đi qua lọt, vỏ va chạm của cổng vòm phải được ghép từ **3 khối hộp rời**: cột trái, cột phải và thanh đà ngang trên đỉnh!).*

---

### 03. Quy Trình `10` Giây Kiểm Định Mọi `Static Mesh` Placeholder Trước Khi Đưa Vào Màn Chơi (`Approx Size` · `Pivot` · `Simple Collision`)

Để không bao giờ trở thành nạn nhân của *Tảng Đá Ma* hay *Cổng Vòm Bịt Kín*, trước khi rải bất kỳ khối `Static Mesh` nào (dù là khối có sẵn hay tài sản tải về) ra hầm `Lvl_DevourerShelter_01`, anh chỉ cần **nháy đúp chuột trái vào biểu tượng `Static Mesh` đó trong `Content Browser`** để mở cửa sổ **Static Mesh Editor** và liếc đúng **3 chốt kiểm định trong 10 giây**:

| Chốt kiểm định trong *Static Mesh Editor* | Bật xem ở đâu? | Dấu hiệu Chuẩn Sạch (Đạt) | Dấu hiệu Lỗi Cần Chỉnh Ngay (Báo động!) |
| :--- | :--- | :--- | :--- |
| **1. Tỷ lệ kích thước gốc (`Approx Size`)** | Đọc dòng chữ nhỏ ở **góc trên bên trái** khung nhìn 3D: `Approx Size: X x Y x Z` | Kích thước hợp lý theo đơn vị **`cm`** (`1 UU = 1 cm`), ví dụ trụ tinh thể `60x60x150` hay khối chuẩn `100x100x100`. | Ghi `1x1x2` (xuất nhầm đơn vị mét sang cm làm vật bé bằng con kiến!) hoặc `10000x10000x20000` (xuất thừa `100` lần to bằng quả núi!). |
| **2. Vị trí Tâm Neo (`Pivot Point`)** | Thanh công cụ trên khung nhìn: bấm **`Show -> Pivot`** | Chùm trục Đỏ-Lục-Lam nằm ngay **chính giữa đáy chân đế** (hoặc chính giữa tâm khối) sát gắn liền với vật thể. | Chùm trục tọa độ nằm tít ngoài khoảng không cách khối đá **`300 – 500 cm`**! *(Nếu để nguyên kéo ra cảnh, bấm phím `E` xoay tại chỗ một cái là cục đá bay văng theo vòng cung lớn xuyên sang phòng bên cạnh!).* |
| **3. Vỏ Va Chạm Đơn Giản (`Simple Collision`)** | Thanh công cụ trên khung nhìn: bấm **`Show -> Simple Collision`** | Xuất hiện **đường khung dây màu xanh lá cây (hoặc xanh dương)** ôm vừa vặn theo hình dáng vật thể (và ở góc trái trên ghi `Num Collision Primitives: 1` trở lên!). | Tích `Simple Collision` rồi mà **không thấy bất kỳ khung dây xanh nào** (`Num Collision Primitives: 0` -> Tảng đá ma!), hoặc khung dây hộp phủ lấp mất khe cửa cần chừa trống! |

---

### 04. Phân Biệt `Simple Collision` Với `Complex Collision` & Cách Vá Nhanh Mesh Thiếu Va Chạm Chỉ Bằng `2` Cú Click!

Trong cửa sổ *Static Mesh Editor*, anh sẽ thấy hai nút cạnh nhau là **`Simple Collision`** và **`Complex Collision`**:
- **`Simple Collision` (*Va chạm Đơn giản — Mặc định chuẩn cho Gameplay!*):** Là các khối toán học nguyên thủy cực nhẹ (`Box` hình hộp, `Sphere` hình cầu, `Capsule / Sphyl` viên nang, hoặc `Convex Hull` khối đa diện lồi khoảng `8–24` đỉnh). CPU kiểm tra giao cắt với chúng nhanh như chớp!
- **`Complex Collision` (*Va chạm Phức tạp theo từng mặt tam giác*):** Lấy trực tiếp hàng nghìn tam giác vẽ hình của `Mesh` làm mặt cản.
  - **Cảnh báo kỹ sư:** Nhiều hướng dẫn nghiệp dư trên mạng xúi người mới: *"Gặp cổng vòm bị bít cửa thì cứ mở bảng Details chuyển `Collision Complexity` sang `Use Complex Collision As Simple` cho lẹ!"*
  - Làm thế với 1 cái cổng vòm ít tam giác lúc thử nghiệm thì chạy được, nhưng nếu anh quen tay bật `Use Complex Collision As Simple` tràn lan lên hàng trăm tảng đá/bức tượng nặng `20.000` tam giác, **CPU vật lý sẽ tụt FPS thê thảm** và các vật thể đó cũng không thể mô phỏng lăn/rơi vật lý động được!
- **Cách vá chuẩn chỉnh trong `2` giây khi gặp Mesh thiếu `Simple Collision`:**
  Ngay trên thanh menu trên cùng của cửa sổ **Static Mesh Editor**, bấm menu **`Collision`**:
  - Chọn **`Add Box Simplified Collision`** (nếu vật dạng hộp/tường/sàn), hoặc **`Add Capsule / Sphere Simplified Collision`** (nếu vật dạng cột trụ/cầu), hoặc **`Auto Convex Collision... -> Apply`** (nếu vật dạng mỏm tinh thể vát cạnh) -> đường khung xanh lá lập tức hiện ra ôm gọn khối -> bấm **`Save`** (`Ctrl + S`) là xong vĩnh viễn cho mọi bản thể!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> Anh nháy đúp mở một mô hình trụ rào chắn `SM_InvaderBarrier` vừa nhập từ bên ngoài vào *Static Mesh Editor*. Anh bấm bật **`Show -> Simple Collision`** nhưng không thấy bất kỳ khung dây màu xanh nào hiện quanh trụ, đồng thời dòng thông tin góc trái ghi `Num Collision Primitives: 0`.
> Hỏi: Nếu anh cứ thế kéo `SM_InvaderBarrier` ra chắn cửa hầm (dù ngoài cảnh để `BlockAll`), chuyện gì sẽ xảy ra khi nhân vật chạy vào nó, và anh bấm menu nào ngay trong *Static Mesh Editor* để vá dứt điểm trong 5 giây?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> - **Hiện tượng nếu để nguyên:** Nhân vật sẽ **đi xuyên thẳng qua rào chắn** (*Ghost Wall Trap*) vì tài sản `Static Mesh` hoàn toàn chưa có hình khối va chạm nào cho CPU vật lý tính toán (`Num Collision Primitives: 0`).
> - **Cách vá chuẩn trong 5 giây:** Ngay trên thanh menu của *Static Mesh Editor*, bấm **`Collision -> Add Box Simplified Collision`** (hoặc `Add Capsule Simplified Collision` nếu trụ tròn) để sinh khung vỏ xanh lá `Simple Collision`, rồi bấm **`Save`**!
> </details>

---

# CHẶNG 2 — PHẦN II. CHẾ TÁC `MATERIAL` TINH THỂ `THEITI` PHÁT QUANG SINH HỌC & SỨC MẠNH ĐỔI MÀU TỨC THÌ CỦA `MATERIAL INSTANCE`

### 05. Bản Chất Của `Material` PBR Trong Unreal Engine 5: Chỉ Cần Nắm `4` Đầu Cắm Cốt Lõi!

Các khối `Cube`, `Cone`, `Cylinder` anh dựng trong căn hầm `Lvl_DevourerShelter_01` từ Bài 042 đến giờ vẫn đang mặc chiếc áo kẻ ô xám trắng buồn tẻ. Bây giờ ta sẽ tự tay chế tác lớp chất liệu **Tinh Thể Lõi Linh Hồn `Theiti` phát quang xanh lục lam** giữa bóng đêm!

Unreal Engine 5 sử dụng hệ thống đổ bóng dựa trên vật lý thực (**PBR — *Physically Based Rendering***). Nghe chữ PBR có vẻ hàn lâm, nhưng ở mức nền tảng dùng được ngay, anh chỉ cần điều khiển đúng **4 chân cắm quen thuộc như 4 núm vặn ngoài đời thực** trên khối nút gốc của Material:

| Tên Chân Cắm trên Nút Gốc Material | Kiểu dữ liệu & Miền giá trị chuẩn | Ý nghĩa vật lý trực quan | Thiết lập mẫu cho Tinh thể **`Theiti` Thức Tỉnh** | Thiết lập mẫu cho **Đá Xám / Rêu Nấm Ngủ Đông** |
| :--- | :--- | :--- | :--- | :--- |
| **1. `Base Color`** *(Màu nền)* | Màu `(R, G, B)` mỗi kênh từ `0.0 -> 1.0` | Màu sắc bản chất của bề mặt khi có đèn rọi vào. | Xanh ngọc lục bảo đậm: **`(0.05, 0.45, 0.55)`** | Xám đá tối: **`(0.18, 0.18, 0.20)`** (hoặc rêu rễ tím thẫm `(0.15, 0.08, 0.22)`) |
| **2. `Metallic`** *(Độ kim loại)* | Số thực `Scalar` từ **`0.0 -> 1.0`** | `0.0` = Phi kim (đá, pha lê, thịt nấm, gỗ); `1.0` = Kim loại nguyên chất (vỏ giáp `Invader`!). | **`0.15`** *(Tinh thể khoáng sinh học phi kim)* | **`0.0`** *(Đá thô / sợi nấm hữu cơ hoàn toàn phi kim)* |
| **3. `Roughness`** *(Độ nhám bề mặt)* | Số thực `Scalar` từ **`0.0 -> 1.0`** | **`0.0` = Nhẵn bóng loáng như mặt gương/pha lê ướt**; **`1.0` = Nhám xỉn không bóng như phấn/đất khô**! | **`0.15`** *(Mặt cắt tinh thể nhẵn bóng, bắt ánh đèn lấp lánh!)* | **`0.85`** *(Đá xỉn thô ráp, tán xạ ánh sáng mờ đục)* |
| **4. `Emissive Color`** *(Màu tự phát quang)* ⭐ | Màu `(R, G, B)` **được phép lớn hơn `1.0`!** (`BaseColor × CườngĐộ`) | **Tự phát ra ánh sáng rực rỡ giữa bóng tối** mà không cần đèn chiếu vào (khi `> 1.0` sẽ kích hoạt quầng hào quang *Bloom* tuyệt đẹp!). | `BaseColor ×` **`5.0`** -> Hào quang sinh học xanh ngọc rực sáng giữa hầm tối! | `BaseColor ×` **`0.0 = (0, 0, 0)`** -> Tắt hoàn toàn phát quang! |

---

### 06. Thiết Kế Đồ Thị `M_TheitiCrystal_Master` Siêu Gọn Sạch Chỉ Với `5` Node (Biến Hằng Số Thành `Parameter`)

Thay vì nối những con số chết cứng vào nút gốc của Material, chúng ta sẽ nối bằng các nút **Tham Số (`Parameter`)** — tốn đúng **2 phút** tạo một lần nhưng mở khóa quyền năng tạo hàng chục biến thể chất liệu ở Mục 07!

```mermaid
flowchart LR
    ColParam["[VectorParameter: BaseTint] Mặc định: (0.05, 0.45, 0.55)"]
    EmisStr["[ScalarParameter: EmissiveStrength] Mặc định: 4.0"]
    Mult["[Multiply (A * B)] Nhân màu nền với cường độ phát sáng!"]
    MetParam["[ScalarParameter: MetallicAmount] Mặc định: 0.15"]
    RoughParam["[ScalarParameter: SurfaceRoughness] Mặc định: 0.15"]
    RootMat["[NÚT GỐC: M_TheitiCrystal_Master] Chân: Base Color | Metallic | Roughness | Emissive Color"]

    ColParam -- "RGB" --> RootMat
    ColParam -- "A" --> Mult
    EmisStr -- "B" --> Mult
    Mult -- "BaseTint * Strength" --> RootMat
    MetParam -- "0.15" --> RootMat
    RoughParam -- "0.15" --> RootMat
```

**Bốn phím tắt thần tốc trong cửa sổ *Material Editor* giúp anh dựng xong sơ đồ trên trong `45` giây:**
1. Giữ phím **`3` + Click chuột trái** ra vùng trống -> đẻ ra nút màu RGB -> bấm chuột phải vào nó chọn **`Convert to Parameter`** -> đặt tên **`BaseTint`**!
2. Giữ phím **`1` + Click chuột trái** (làm 3 lần) -> đẻ ra 3 nút số thực đơn (`Scalar`) -> chuột phải chọn **`Convert to Parameter`** lần lượt đặt tên **`MetallicAmount`** (`0.15`), **`SurfaceRoughness`** (`0.15`), và **`EmissiveStrength`** (`4.0`)!
3. Giữ phím **`M` + Click chuột trái** -> đẻ ra nút phép nhân **`Multiply`**: lấy `BaseTint` nối vào chân `A`, lấy `EmissiveStrength` nối vào chân `B`, đầu ra nối vào chân **`Emissive Color`** của nút gốc!
4. Nối `BaseTint -> Base Color`, `MetallicAmount -> Metallic`, `SurfaceRoughness -> Roughness`, rồi bấm nút **`Apply` (✅)** và **`Save`** ở góc trái trên!

---

### 07. Bí Quyết Vàng Của Mọi Studio: `Master Material (M_)` So Với `Material Instance (MI_)` — Đổi Màu Trong `0.001` Giây!

Vì sao ở Mục 06 em lại dặn anh biến cả 4 nút thành **`Parameter`** thay vì để hằng số thường?
Hãy nhìn sự khác biệt cơ học một trời một vực về hiệu năng làm việc:
- Mỗi lần anh sửa một con số bên trong **`Master Material` (`M_TheitiCrystal_Master`)** rồi bấm `Apply`, Unreal phải gọi trình biên dịch đồ họa dịch lại toàn bộ cây công thức ra mã máy GPU (*Compiling Shaders* — tốn từ `5` đến `30` giây chờ đợi!).
- Nhưng khi đã có các `Parameter`, anh ra ngoài `Content Browser`, **bấm chuột phải vào `M_TheitiCrystal_Master` -> chọn `Create Material Instance`**!
  - Anh có thể đẻ ra tức thì 3 bản con nhẹ tênh:
    1. **`MI_Theiti_Active`**: Tinh thể thức tỉnh rực sáng (`BaseTint` xanh ngọc, `Roughness = 0.12`, `EmissiveStrength = 5.0`).
    2. **`MI_Theiti_Dormant`**: Tinh thể ngủ đông cạn năng lượng (`BaseTint` xám đá, `Roughness = 0.85`, `EmissiveStrength = 0.0`).
    3. **`MI_Mycelium_Moss`**: Thảm rêu sợi nấm sinh học trải dưới đất (`BaseTint` tím sẫm phát quang nhẹ, `Roughness = 0.90`, `EmissiveStrength = 0.8`).
  - Khi mở cửa sổ của một `Material Instance` (`MI_...`), anh không còn thấy đám dây nối nữa mà thấy một **bảng thanh trượt gọn đẹp**! Anh kéo thanh trượt `EmissiveStrength` tới đâu, ánh sáng của viên tinh thể ngoài màn chơi hầm tối **tăng giảm mượt mà theo thời gian thực (`0.001` giây, `0` lần dịch lại Shader!)**! *(Liên hệ tư duy C++: `Master Material` giống như hàm đã biên dịch sẵn `RenderCrystal(color, roughness, glow)`, còn `Material Instance` chỉ là việc truyền bộ đối số mới vào hàm đó lúc chạy!).*

---

### 08. Hai Tầng Gán `Material`: Sơn Cho Khuôn Mặc Định Hay Sơn Riêng Cho `1 Instance` Ngoài Cảnh?

Giống hệt quy luật `Asset vs Instance` anh đã làm chủ ở Bài 042 & 043:
- **Gán cho riêng 1 vật thể ngoài màn chơi:** Click chọn `Theiti_Shard_01` trong hầm `Lvl_DevourerShelter_01`, nhìn sang bảng `Details -> Materials -> Element 0`, kéo `MI_Theiti_Active` thả vào! Click chọn `Theiti_Shard_02` bên cạnh, kéo `MI_Theiti_Dormant` thả vào! Cùng một khuôn hình nón `Cone`, nhưng cột 1 tỏa hào quang xanh ngọc còn cột 2 xám lạnh tắt ngúm!
- **Gán mặc định cho cả khuôn `Blueprint Class`:** Mở `BP_TheitiResourceCluster` (Bài 044), chọn nhánh `CrystalVisualMesh`, gán `MI_Theiti_Active` vào ô `Materials -> Element 0` rồi `Compile & Save` -> mọi mỏ tài nguyên mới kéo ra màn chơi đều tự khoác sẵn lớp áo tinh thể phát sáng!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Anh muốn tạo thêm một biến thể màu **"Tinh Thể `Theiti` Nhiễm Độc Đỏ Rực"** (`EmissiveStrength = 7.0`, `Roughness = 0.2`) từ bộ chất liệu `M_TheitiCrystal_Master` đã có sẵn các tham số `BaseTint`, `SurfaceRoughness`, `EmissiveStrength`.
> Hỏi: Anh nên **Copy-Paste file `M_TheitiCrystal_Master` ra một Master Material thứ hai để sửa**, hay nên chuột phải bấm **`Create Material Instance`**? Nêu 2 lợi ích cơ học của lựa chọn đúng!
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> - **Lựa chọn chuẩn:** Chuột phải vào `M_TheitiCrystal_Master` chọn **`Create Material Instance`** (đặt tên `MI_Theiti_CorruptedRed`) rồi tích ghi đè màu đỏ và `EmissiveStrength = 7.0`!
> - **2 lợi ích cơ học:**
>   1. **Không phải biên dịch lại Shader (`0` giây chờ đợi):** Kéo thanh trượt xem độ rực ánh sáng đỏ ngay tức thì trong `Viewport`, đồng thời GPU dùng chung 1 chương trình Shader gốc nhẹ VRAM hơn!
>   2. **Không nhân bản đồ thị:** Mai mốt nếu muốn nâng cấp hiệu ứng gợn sóng ánh sáng trên `M_TheitiCrystal_Master`, cả tinh thể xanh, tinh thể xám lẫn tinh thể đỏ đều tự động được nâng cấp đồng bộ!
> </details>

---

# CHẶNG 3 — PHẦN III. ĐIỀU KHIỂN `COLLISION` CƠ BẢN Ở MỨC DỰNG CẢNH — VÙNG ĐI ĐƯỢC, VÙNG BỊ CHẶN & KÍNH X-QUANG `PLAYER COLLISION`

### 09. Ba Thái Độ Phản Ứng Vật Lý Nền Tảng Trong Unreal: `Block` · `Overlap` · `NoCollision`

Khi một vật thể đã có vỏ khung xanh `Simple Collision` hợp lệ ở Chặng 1, bước tiếp theo anh quyết định **thái độ ứng xử** của vỏ va chạm đó với thế giới xung quanh thông qua mục **`Collision -> Collision Presets`** trên bảng `Details`.

Ở Bài 045 (trước khi đi sâu vào ma trận kênh va chạm chuyên biệt ở Bài 061), anh chỉ cần làm chủ **3 chế độ nền tảng rõ như đèn giao thông Đỏ – Vàng – Xanh**:

| Tên `Collision Preset` | Màu đèn ẩn dụ | Điều gì xảy ra khi nhân vật `Duplio` bước vào? | Ứng dụng thực tế trong hầm *Prototype of Devourer* |
| :--- | :---: | :--- | :--- |
| **1. `BlockAll`** *(hoặc `BlockAllDynamic`)* | 🔴 **Đèn Đỏ (Chặn cứng)** | Viên nang nhân vật đụng trúng mặt vỏ va chạm và **bị cản đứng lại**, không thể đi xuyên qua (nếu nhảy lên đỉnh sẽ đứng được trên mặt vật thể!). | Mặt sàn hầm `Floor_Main`, tường bao, vách đá che đạn `CoverWall`, thân trụ tinh thể lớn đặc `Theiti_BlockingMonolith`. |
| **2. `OverlapAllDynamic`** | 🟡 **Đèn Vàng (Cho qua + Phát tín hiệu)** | Nhân vật **đi bộ xuyên qua tự do không bị vấp**, NHƯNG hệ vật lý CPU âm thầm bắn tín hiệu *"Có người vừa bước vào / bước ra khỏi vùng!"*. | Vòng cầu cảm biến thu hoạch `HarvestZoneSphere` (`180 cm`), vùng phủ sóng an toàn của `MyceliumNode` *(sẽ nối dây sự kiện ở Bài 047!)*. |
| **3. `NoCollision`** | 🟢 **Đèn Xanh (Tắt hẳn va chạm)** | Nhân vật **đi bộ xuyên qua êm ru** và CPU vật lý **bỏ qua hoàn toàn vật thể này** (`0` chi phí tính toán va chạm!). | Thảm rêu sợi nấm `Mycelium_FloorMoss` trải mỏng trên đường đi, mạng tơ bào tử trang trí trên trần, hoặc nhánh `VisualMesh` khi đã có hộp va chạm riêng đảm nhận vật lý! |

---

### 10. Tuyệt Chiêu `"Kính X-Quang Thẩm Định Màn Chơi"`: Chế Độ Nhìn `Player Collision` Trên `Viewport`!

Làm sao để kiểm tra toàn bộ căn hầm `Lvl_DevourerShelter_01` có chỗ nào bị *Tảng Đá Ma* hay *Cửa Vòm Bít Kín* không mà chẳng cần mất công điều khiển nhân vật chạy húc thử vào từng ngóc ngách một?

Hãy dùng ngay **chiếc kính X-quang của Level Designer** nằm ngay góc trên bên trái khung `Viewport`:
1. Nhìn góc trên bên trái `Viewport`, cạnh nút `Perspective`, anh sẽ thấy nút đang ghi chữ **`Lit`** (chế độ vẽ ánh sáng và `Material` đầy đủ).
2. Bấm vào nút **`Lit` -> chọn `Player Collision`**!
3. **Quan sát phép màu lột trần sự thật ngay trên màn hình:**
   - Toàn bộ màu sắc `Material` xanh đỏ phát sáng biến mất sạch!
   - Mọi bức tường, mặt sàn và trụ tinh thể đang chặn người chơi (`BlockAll` + có vỏ va chạm) hiện lên thành **những khối hình học đặc phẳng lì rõ từng mép cạnh** — nếu có một cái cổng vòm bị hộp va chạm bịt kín giữa cửa, anh sẽ thấy ngay một bức tường đặc chắn ngang cửa!
   - Ngược lại, mọi tấm thảm rêu đặt **`NoCollision`** (hoặc bất kỳ tảng đá nào bị quên tạo `Simple Collision`!) sẽ **BIẾN MẤT TÀNG HÌNH HOÀN TOÀN** trên màn hình `Player Collision` — nhìn xuyên thấu xuống mặt sàn bên dưới!
4. Kiểm tra xong trong 5 giây, bấm lại nút **`Player Collision -> Lit`** (phím tắt **`Alt + 4`** về lại `Lit`) để tiếp tục làm việc!

---

### 11. Thí Nghiệm `2 × 2` Chứng Minh Tính Độc Lập Tuyệt Đối Giữa `Material` Và `Collision`

Đây là thí nghiệm cốt lõi giúp anh tự tay xác minh tiêu chí kết thúc của Bài 045 (*"Đổi bề mặt hoặc collision độc lập; không suy ra hình ảnh đẹp đồng nghĩa va chạm đúng"*):

Hãy tưởng tượng (và lát nữa thực hành trực tiếp ở Lab 01!) ta đặt **2 vật thể cạnh nhau** chắn ngang lối đi trong hầm:

| Thử nghiệm thực địa | Vật thể A (**Trụ Tinh Thể Chắn Lối**) | Vật thể B (**Ảo Ảnh Bào Tử / Thảm Rêu Nấm**) | Bài học cơ học rút ra tận mắt |
| :--- | :--- | :--- | :--- |
| **Lượt 1 — Cùng `Material`, Khác `Collision`** | Mesh: `Cylinder` \| Material: **`MI_Theiti_Active` (Sáng xanh)** \| Collision: **`BlockAll`** | Mesh: `Cylinder` \| Material: **`MI_Theiti_Active` (Sáng xanh y hệt!)** \| Collision: **`NoCollision`** | Ở chế độ `Lit`, mắt thường nhìn hai cây cột **giống hệt nhau `100%`**! Nhưng bấm `Play` đi tới: cây cột A chặn cứng nhân vật, còn cây cột B cho nhân vật đi xuyên thẳng qua ruột! |
| **Lượt 2 — Đổi `Material` của Vật A, Giữ nguyên `Collision`** | Đổi Material của cột A từ `MI_Theiti_Active` sang **`MI_Theiti_Dormant` (Đá xám tắt đèn)** \| Giữ `BlockAll` | Giữ nguyên | Diện mạo cột A biến đổi hoàn toàn từ pha lê phát sáng sang đá xám tối, nhưng bấm `Play` chạy vào vẫn **bị chặn cứng ở đúng vị trí từng milimet như cũ**! |

---

### 12. Ghép Hoàn Hảo Vào Cụm Tài Nguyên `BP_TheitiResourceCluster` (Bài 044)

Quay lại thực thể **`BP_TheitiResourceCluster`** mà anh đã lắp ráp bằng *Composition* ở Bài 044 (`SceneRoot` -> hai nhánh con ngang hàng `CrystalVisualMesh` và `HarvestZoneSphere`), bây giờ anh có thể cấu hình chuẩn chỉ từng nhánh một cách đầy tự chủ:
1. **Trên nhánh hình ảnh `CrystalVisualMesh`:**
   - Gán chất liệu **`MI_Theiti_Active`** để mỏ tinh thể tỏa sáng xanh lục lam dẫn đường cho người chơi giữa hầm tối.
   - Đặt `Collision Presets`:
     - Chọn **`BlockAll`** nếu đây là mỏ tinh thể đá lớn cao ngang người mà chiến binh `Duplio` phải đi vòng qua chứ không được dẫm xuyên qua lõi đá!
     - Hoặc chọn **`NoCollision`** nếu đây chỉ là cụm mầm tinh thể mảnh nhỏ mọc sát đất cho phép `Duplio` chạy lướt qua trên mặt!
2. **Trên nhánh không gian tương tác `HarvestZoneSphere` (Bán kính `180 cm` rộng hơn khối đá ở tâm):**
   - Đặt `Collision Presets =` **`OverlapAllDynamic`**! Nhờ vậy, nhân vật `Duplio` bước lọt tự do vào bên trong vòng bán kính `180 cm` để thu hoạch mảnh `Theiti` (và nếu lõi đá ở tâm là `BlockAll` rộng `40 cm`, nhân vật chỉ bị chặn khi cố bước đè vào đúng `40 cm` tâm lõi đá mà thôi — vừa chân thật vật lý, vừa chuẩn xác vùng luật!).

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Khi anh chuyển góc nhìn `Viewport` từ `Lit` sang **`Player Collision`**, anh thấy tấm thảm rêu `Mycelium_Carpet` dưới sàn biến mất hoàn toàn (nhìn xuyên xuống sàn chính), nhưng ở ngay giữa khung cửa ngách phía Đông vốn đang trống không ở chế độ `Lit` lại hiện sừng sững một khối hộp đặc kín bưng!
> Hỏi: Hai hiện tượng đó cho anh biết điều gì trước cả khi cần bấm `Play`?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> 1. **Thảm rêu `Mycelium_Carpet` biến mất trong `Player Collision`:** Chứng tỏ nó đang ở trạng thái **`NoCollision`** (hoặc không có vỏ chặn người chơi) -> hoàn toàn là **vùng đi bộ qua được êm ái** không làm vấp chân nhân vật!
> 2. **Khối hộp đặc hiện giữa khung cửa ngách trống:** Chứng tỏ đang có một vỏ va chạm `Block` vô hình bịt kín lối đi (ví dụ hộp `Simple Collision` của khung cửa vòm chưa tách lỗ cửa, hoặc một khối hộp tàng hình đặt quên ở cửa) -> nếu bấm `Play` chắc chắn nhân vật sẽ **bị chặn cứng giữa cửa** và cần chỉnh lại vỏ va chạm ngay!
> </details>

---

# CHẶNG 4 — PHẦN IV. NHỮNG CÁI BẪY THỰC CHIẾN CỦA `MESH` · `MATERIAL` · `COLLISION` TRONG MÀN CHƠI 3D

### 13. Cái Bẫy Gõ `Scale` Âm (`Scale.X = -1.0`) Để Lật Đối Xứng Vật Thể — Cẩn Thận Lộn Trái Lưới Đa Giác & Lỗi Vật Lý!

Khi muốn đặt hai mỏm đá tinh thể đối xứng hai bên cánh cửa hầm, nhiều người quen dùng phần mềm vẽ tranh 2D thường nhanh tay gõ dấu trừ âm vào ô tỷ lệ: **`Scale = (-1.0, 1.0, 1.0)`**.
Trong đồ họa 3D thời gian thực và vật lý game, **`Scale` âm là một cái bẫy ngầm rất khó chịu**:
1. **Về mặt Hình ảnh (`Backface Culling` & Pháp tuyến `Normals`):** Mỗi mặt tam giác của `Static Mesh` chỉ có **1 mặt phải hướng ra ngoài** (nơi GPU tính phản xạ ánh sáng), còn mặt trong bụng khối được GPU bỏ qua không vẽ để tăng tốc độ gấp đôi. Khi bị nhân với hệ số `Scale` âm ở một trục lẻ, trật tự đỉnh tam giác bị lật ngược như chiếc áo bị lộn trái mặt trong ra ngoài — rất dễ gây lỗi đổ bóng đen kịt kỳ dị hoặc nhìn xuyên thủng một mặt vật thể!
2. **Về mặt Va chạm (`Chaos Physics`):** Một số bộ vỏ va chạm lồi phức tạp khi gặp ma trận biến đổi có định thức âm (`Scale` âm) có thể tính sai hướng đẩy vật lý!
-> **Thói quen sạch của kỹ sư 3D:** Luôn giữ cả 3 trục **`Scale > 0`**; khi muốn quay mỏm đá sang phía đối diện hành lang, hãy dùng **`Rotation` (`Yaw = 180°` hoặc `Yaw = -90°`)**!

---

### 14. Chi Tiết Vật Lý Cực Hay: Vì Sao Gờ Đá Cao `30 cm` Nhân Vật Tự Bước Lên Được, Còn Cao `50 cm` Lại Bị Chặn Đứng? (`Max Step Height = 45 cm`)

Khi kiểm thử *"một vùng đi được và một vùng bị chặn"* trên mặt sàn hầm `Lvl_DevourerShelter_01`, đôi khi anh đặt một tấm bệ đá `BlockAll` cao `30 cm` dưới đất và thấy nhân vật... tự động bước chân leo lên mặt tấm bệ đó cái rụp chứ không bị chặn đứng!
Đừng tưởng `BlockAll` bị hỏng! Hãy hiểu thông số cơ học chuẩn của nhân vật mẫu Unreal (`CharacterMovementComponent`):
- Để người chơi không bị vấp khựng vô duyên vào từng viên gạch lát sàn hay bậc cầu thang thấp, nhân vật có sẵn thông số **Độ cao bước chân tối đa (`Max Step Height`) mặc định bằng `45.0 cm` (`45 UU`)** (và góc dốc leo được `Walkable Floor Angle` khoảng `44°`).
- Nghĩa là với một khối đặt **`BlockAll`**:
  - Nếu khối đó nhô cao khỏi mặt sàn **`<= 45 cm`** và đỉnh phẳng: `BlockAll` đỡ dưới lòng bàn chân cho nhân vật **leo bước lên đứng trên mặt bệ**!
  - Nếu khối đó cao **trên `45 cm`** (ví dụ rào chắn thấp cao **`60 cm` – `100 cm`** hoặc trụ tinh thể cao **`150 cm`**): Nhân vật không thể tự bước qua mà **bị chặn cứng hoàn toàn trước mặt khối**!
  - Còn nếu vật đó là thảm rêu sợi nấm hoặc cụm tơ bào tử cao `60 cm` đặt **`NoCollision`**: Nhân vật **đi bộ xuyên thẳng qua lòng khối ở cao độ mặt sàn `Z = 0`** mà không hề bị nhấc chân cao lên `60 cm`!

*(Nắm rõ sự khác biệt giữa **"Đi xuyên phẳng trên sàn (`NoCollision`)"**, **"Bước leo lên mặt bệ thấp (`BlockAll <= 45 cm`)"** và **"Bị chặn đứng trước chướng ngại (`BlockAll > 45 cm`)"** giúp anh kiểm định màn chơi tinh tế hơn người học vẹt gấp 10 lần!).*

---

### 15. Nghệ Thuật Cân Bằng Ánh Sáng Tự Phát Quang `Emissive` Trong *Prototype of Devourer* (Tránh Bẫy `"Đèn Neon Lóa Trắng Mất Khối"`)

Trong không gian tối tăm u uất của *Prototype of Devourer*, ánh sáng phát quang sinh học (*Bioluminescence*) từ tinh thể `Theiti` và tán nấm `Devouka` là điểm nhấn thị giác cực đẹp. Tuy nhiên, người mới lần đầu khám phá chân `Emissive Color` thường phấn khích kéo `EmissiveStrength` lên **`50.0` hoặc `200.0`**!

Hậu quả xảy ra ngay trên màn hình:
- Khi giá trị RGB đưa vào `Emissive` vượt quá cao, bộ xử lý hậu kỳ (*Post-Process Bloom & Tone Mapper*) của UE5 sẽ bị bão hòa, biến toàn bộ các cạnh vát sắc sảo của viên tinh thể thành **một cục bóng đèn trắng lóa phẳng lì không còn thấy chiều sâu 3D**, đồng thời làm chói mắt người chơi!
- **Khoảng vàng chuẩn mỹ thuật cho `MI_Theiti_Active`:**
  - Chọn `BaseTint` có sắc độ màu đậm rõ (ví dụ xanh lục lam `(R=0.04, G=0.48, B=0.58)` — không để màu trắng `(1, 1, 1)`).
  - Giữ `EmissiveStrength` trong khoảng **`2.5` đến `6.0`**: vừa đủ tỏa quầng hào quang xanh dịu huyền bí trong bóng tối, vừa giữ rõ từng mặt vát bóng loáng (`Roughness = 0.15`) của khối tinh thể!

---

### 16. Bảng Cấp Cứu Nhanh `5` Sự Cố `Mesh – Material – Collision` Thường Gặp Nhất

| Triệu chứng gặp phải trong Editor | Thủ phạm cơ học thật sự | Thao tác sửa chuẩn xác |
| :--- | :--- | :--- |
| **1. Đã đặt `Collision Presets = BlockAll` ngoài màn chơi, nhưng nhân vật vẫn chạy xuyên qua tảng đá như bóng ma!** | Tài sản `Static Mesh` gốc trong kho **chưa có vỏ `Simple Collision`** (`Num Collision Primitives: 0`). | Nháy đúp mở `Static Mesh` đó -> vào menu **`Collision -> Add Box / Auto Convex Simplified Collision`** -> `Save`! |
| **2. Cổng cửa hang nhìn rộng trống không, nhưng nhân vật không bước qua được vì vướng tường vô hình giữa cửa!** | Vỏ `Simple Collision` của cổng đang là **1 hộp đặc bao trùm cả khe cửa** (*Sealed Archway Trap*). | Bật `View Mode -> Player Collision` để xác nhận; trong *Static Mesh Editor* xóa vỏ hộp bít cửa và ghép bằng 3 hộp rời (2 cột + 1 xà ngang)! |
| **3. Chọn vật thể bấm phím `E` xoay nhẹ `45°`, tự dưng vật thể văng tuốt sang góc phòng bên kia cách `4 mét`!** | Điểm tâm **`Pivot`** của mô hình lúc xuất từ phần mềm 3D bị đặt lệch xa khỏi thân khối hình học. | Mở *Static Mesh Editor* bật `Show -> Pivot` kiểm tra; tạm thời bọc nó làm con của một `SceneRoot` đặt bù độ lệch hoặc dùng `Modeling Mode -> Pivot` đưa tâm về chân đế! |
| **4. Mỗi lần chỉnh nhẹ độ sáng của tinh thể để thử mắt lại phải ngồi đợi `Compiling Shaders` `20` giây!** | Đang sửa hằng số trực tiếp trong **`Master Material` (`M_`)** thay vì dùng **`Material Instance` (`MI_`)**. | Chuột phải các nút hằng số chọn `Convert to Parameter` trong `M_`, lưu 1 lần rồi tạo `Create Material Instance` (`MI_`) để kéo thanh trượt tức thì `0` giây chờ! |
| **5. Gán `Material` phát sáng cho 1 cột `Cone` ngoài cảnh, muốn 4 cột `Cone` khác cũng tự nhận màu đó mà lười kéo thả 4 lần!** | Đang gán ghi đè trên riêng `1 Level Instance` thay vì gán trên khuôn `Blueprint Class` (`BP_TheitiResourceCluster`). | Mở `BP_TheitiResourceCluster`, gán `MI_Theiti_Active` vào nhánh `CrystalVisualMesh` -> `Compile & Save`, cả 5 mỏ ngoài cảnh đồng loạt phát sáng! |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> Trên sàn hầm phẳng `Z = 0`, anh đặt hai khối hộp phẳng đều để `Collision Presets = BlockAll` và gán cùng chất liệu đá xám `MI_Theiti_Dormant`:
> - Khối 1 (`FloorStep_Low`) nhô cao **`20 cm`** khỏi mặt sàn.
> - Khối 2 (`Barricade_High`) nhô cao **`110 cm`** khỏi mặt sàn.
> Khi điều khiển nhân vật đi thẳng tới (không bấm phím nhảy), phản ứng di chuyển ở Khối 1 và Khối 2 khác nhau thế nào, và nếu muốn nhân vật đi xuyên phẳng qua Khối 2 ở đúng độ cao `Z = 0` như một màn ảo ảnh bào tử thì anh chỉ cần đổi đúng 1 thông số nào của Khối 2?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> - **Khi cả hai cùng để `BlockAll`:** Ở Khối 1 (cao `20 cm <= Max Step Height 45 cm`), nhân vật tự bước leo lên đứng trên mặt khối đá cao `+20 cm`; còn ở Khối 2 (cao `110 cm > 45 cm`), nhân vật **bị chặn cứng đứng khựng lại** trước mặt rào chắn!
> - **Muốn biến Khối 2 thành ảo ảnh đi xuyên phẳng tại `Z = 0` mà giữ nguyên 100% bề mặt Material:** Chỉ cần đổi duy nhất **`Collision Presets`** của Khối 2 từ `BlockAll` sang **`NoCollision`**!
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB — THỰC HÀNH CHẾ TÁC MATERIAL `THEITI` & KIỂM ĐỊNH VA CHẠM TRÊN EDITOR + CÔNG CỤ C++20 AUDITOR (`16/16 PASS`)

### 17. Lab 01 (Thực Hành Cầm Tay Chỉ Việc Trên Máy Windows Unreal Editor): Tạo Chất Liệu Pha Lê `Theiti` Phát Quang, Soi `Static Mesh` & Kiểm Thử Vùng Đi Được / Vùng Bị Chặn

Mở màn chơi **`Lvl_DevourerShelter_01`** trong project `DevourerSandbox` và thực hiện tuần tự **7 bước thực địa** sau:

1. **Bước 1 — Kiểm định 10 giây một `Static Mesh` có sẵn trong *Static Mesh Editor*:**
   - Trong `Content Browser`, bấm biểu tượng **Bánh răng `Settings`** góc phải -> tích bật `Show Engine Content` tạm thời (hoặc tìm `Shape_Cone` / `Cone`), nháy đúp mở một khối `Static Mesh` lên.
   - Đọc góc trái trên xác nhận **`Approx Size: 100x100x100`** và `Num Collision Primitives: 1`.
   - Bấm **`Show -> Pivot`** và **`Show -> Simple Collision`** để tận mắt thấy chùm trục tâm và đường khung xanh lá vỏ va chạm ôm sát khối, sau đó đóng cửa sổ xem (nhớ tắt lại `Show Engine Content` để kho dự án gọn sạch!).
2. **Bước 2 — Chế tác `Master Material` đầu tiên (`M_TheitiCrystal_Master`):**
   - Tạo thư mục **`Content/Devourer/Materials/`**.
   - Bên trong thư mục này, bấm **Chuột phải -> `Material`** -> đặt tên **`M_TheitiCrystal_Master`** rồi nháy đúp mở lên.
   - Dùng 4 phím tắt ở Mục 06 dựng đúng 5 Node:
     - `3 + Click` -> chuột phải `Convert to Parameter` đặt tên **`BaseTint`** (chọn màu xanh ngọc `R=0.05, G=0.45, B=0.55`).
     - `1 + Click` (3 lần) -> `Convert to Parameter` lần lượt đặt tên **`MetallicAmount`** (`Default = 0.15`), **`SurfaceRoughness`** (`Default = 0.15`), và **`EmissiveStrength`** (`Default = 4.0`).
     - `M + Click` tạo nút **`Multiply`**: nối `BaseTint` vào `A`, `EmissiveStrength` vào `B`, đầu ra nối vào **`Emissive Color`**.
     - Nối `BaseTint -> Base Color`, `MetallicAmount -> Metallic`, `SurfaceRoughness -> Roughness`.
   - Bấm **`Apply` (`✅`)** và **`Save`**!
3. **Bước 3 — Sinh 3 Biến Thể Chất Liệu Tức Thì (`Material Instances`):**
   - Quay ra `Content/Devourer/Materials/`, bấm chuột phải vào `M_TheitiCrystal_Master` -> chọn **`Create Material Instance`** 3 lần:
     1. **`MI_Theiti_Active`**: Mở lên, tích ghi đè `EmissiveStrength = 5.0`, `SurfaceRoughness = 0.12` -> `Save`.
     2. **`MI_Theiti_Dormant`**: Mở lên, tích ghi đè `BaseTint = (0.18, 0.18, 0.20)`, `SurfaceRoughness = 0.85`, `EmissiveStrength = 0.0` -> `Save`.
     3. **`MI_Mycelium_Moss`**: Mở lên, tích ghi đè `BaseTint = (0.16, 0.06, 0.24)` (tím rễ nấm), `SurfaceRoughness = 0.92`, `EmissiveStrength = 0.8` -> `Save`.
4. **Bước 4 — Khoác áo phát quang cho hầm `Lvl_DevourerShelter_01` & `BP_TheitiResourceCluster`:**
   - Mở `BP_TheitiResourceCluster` (Bài 044), chọn nhánh `CrystalVisualMesh`, kéo **`MI_Theiti_Active`** thả vào ô `Materials -> Element 0` -> `Compile & Save`.
   - Ngoài hầm `Lvl_DevourerShelter_01`, gán `MI_Theiti_Active` cho `Theiti_Shard_01` và gán `MI_Theiti_Dormant` cho `Theiti_Shard_02` để đối chiếu độ tương phản giữa tinh thể sống và tinh thể ngủ đông!
5. **Bước 5 — Dựng cặp bài thử nghiệm thu `"Một Vùng Đi Được"` và `"Một Vùng Bị Chặn"`:**
   - **Vùng Đi Được (`Mycelium_WalkableMoss`):** Kéo 1 khối `Cylinder` đặt ngay trước mặt `PlayerStart`, chỉnh `Scale = (2.5, 2.5, 0.7)` (cao `70 cm` như đám tơ nấm bồng bềnh), gán chất liệu **`MI_Mycelium_Moss`**, cuộn bảng `Details` xuống mục **`Collision -> Collision Presets`** chuyển thành **`NoCollision`**!
   - **Vùng Bị Chặn (`Theiti_BlockedPillar`):** Kéo 1 khối `Cylinder` thứ hai đặt cách đó `2 mét`, chỉnh `Scale = (1.2, 1.2, 1.8)` (cao `180 cm`), gán chất liệu **`MI_Theiti_Active`**, kiểm tra **`Collision Presets = BlockAll`**!
6. **Bước 6 — Soi bằng Kính X-Quang `Player Collision` & Chạy Nhân Vật Kiểm Chứng:**
   - Chuyển góc trái trên `Viewport` từ **`Lit` -> `Player Collision`**: Tận mắt thấy đám tơ nấm `Mycelium_WalkableMoss` **biến mất tàng hình** (cho đi qua!), còn `Theiti_BlockedPillar` **hiện khối trụ đặc sừng sững** (chặn cứng!). Chuyển lại về **`Lit`**.
   - Bấm **`Play (Alt + P)`**: Điều khiển nhân vật bước xuyên thẳng qua giữa đám tơ nấm `Mycelium_WalkableMoss` êm ái không vấp, rồi lao thẳng vào trụ `Theiti_BlockedPillar` thấy nhân vật bị cản cứng không nhích qua nổi!
7. **Bước 7 — Kiểm chứng Đổi Độc Lập Hai Chiều:**
   - Thoát `Play` (`Esc`). Đổi `Material` của trụ `Theiti_BlockedPillar` sang `MI_Theiti_Dormant` (xám tối) mà không đụng tới `Collision` -> bấm `Play` thấy trụ xám vẫn chặn cứng y hệt!
   - Sau đó đổi `Collision Presets` của chính trụ đó từ `BlockAll` sang `NoCollision` (và trả lại áo sáng `MI_Theiti_Active`) -> bấm `Play` thấy cây trụ pha lê sáng rực rỡ nhưng nhân vật bước xuyên qua như ảo ảnh! Trả trụ về lại `BlockAll` và bấm **`Ctrl + Shift + S` (`Save All`)**!

---

### 18. Lab 02 (Mã Nguồn C++20 Kiểm Chứng Thực Tế `16/16 PASS`): Bộ Công Cụ `Devourer Mesh, Material & Collision Decoupling Auditor`

Bộ công cụ C++20 gồm **3 file** dưới đây chứng minh bằng mã nguồn thực thi sự phân tách cơ học tuyệt đối giữa 3 lớp của Unreal Engine:
- Hàm vật lý **`SimulatePlayerMovementAgainstObject`** hoàn toàn **không đọc và không biết tới bất kỳ trường màu sắc/ánh sáng nào của `MasterMaterialSpec` hay `MaterialInstanceSpec`** — nó chỉ xét `CollisionPreset`, cờ `hasSimpleCollisionHull` và phép giao cắt hộp 3D `DoBoxesIntersect(worldHull, playerTargetBoxCm)`!
- Hàm kiểm toán **`AuditPlaceholderSetup`** tự động bắt sống cả **4 lỗi Placeholder nguy hiểm nhất**: (1) Tảng đá `BlockAll` nhưng thiếu `Simple Collision` (*Ghost Wall Trap* — `CA-07`), (2) Tâm `Pivot` bị xuất lệch xa quá `50 cm` (`CA-10`), (3) Bật `UseComplexAsSimple` trên mô hình nặng `25.000` tam giác (`CA-11`), và (4) Thông số `Roughness / Metallic` vượt miền vật lý `[0, 1]` (`CA-13`)!

#### File 1/3: `mesh_material_collision_auditor.h`

```cpp
#ifndef POA45_MESH_MATERIAL_COLLISION_AUDITOR_H
#define POA45_MESH_MATERIAL_COLLISION_AUDITOR_H

#include <string>
#include <vector>

namespace devourer::ue_mmc {

struct Vec3 {
    double x{0.0};
    double y{0.0};
    double z{0.0};
};

struct LinearColorRgb {
    double r{0.0};
    double g{0.0};
    double b{0.0};
};

struct Aabb3D {
    Vec3 minCm{0.0, 0.0, 0.0};
    Vec3 maxCm{0.0, 0.0, 0.0};
};

enum class CollisionPreset {
    NoCollision,
    OverlapAllDynamic,
    BlockAll
};

enum class PlaceholderAuditIssue {
    None,
    InvalidMeshDimensions,
    ExcessivePivotOffset,
    MissingSimpleCollisionForBlocker,
    HeavyComplexCollisionAsSimple,
    OutOfRangePbrScalar
};

enum class WalkAttemptOutcome {
    PassThroughFreely,
    PassThroughWithOverlapSignal,
    BlockedBySolidCollision
};

// Layer 1: Static Mesh Geometry & Simple Collision Hull Asset
struct StaticMeshAssetSpec {
    std::string assetName{};
    Vec3 approxSizeCm{100.0, 100.0, 100.0};
    Vec3 pivotOffsetFromCenterCm{0.0, 0.0, 0.0};
    int triangleCount{12};
    bool hasSimpleCollisionHull{true};
    bool useComplexAsSimple{false};
    // Relative AABB of the Simple Collision Hull (centered around mesh origin)
    Aabb3D localSimpleHullCm{{-50.0, -50.0, -50.0}, {50.0, 50.0, 50.0}};
};

// Layer 2A: Master Material (compiled GPU shader template)
struct MasterMaterialSpec {
    std::string materialName{};
    LinearColorRgb defaultBaseColor{0.5, 0.5, 0.5};
    double defaultMetallic{0.0};
    double defaultRoughness{0.5};
    double defaultEmissiveStrength{0.0};
    int shaderCompileCount{1};
};

// Layer 2B: Material Instance (instant parameter overrides, 0 shader recompiles!)
struct MaterialInstanceSpec {
    std::string instanceName{};
    const MasterMaterialSpec* parentMaster{nullptr};

    bool overrideBaseColor{false};
    LinearColorRgb baseColorOverride{};

    bool overrideRoughness{false};
    double roughnessOverride{0.5};

    bool overrideEmissiveStrength{false};
    double emissiveStrengthOverride{0.0};
};

struct ResolvedSurfacePbr {
    LinearColorRgb baseColor{};
    double metallic{0.0};
    double roughness{0.5};
    double emissiveStrength{0.0};
    LinearColorRgb effectiveEmissiveRgb{};
};

// Layer 3 + Combined Component placed in Level: Mesh + Surface + CollisionPreset
struct PlacedMeshInstance {
    std::string label{};
    const StaticMeshAssetSpec* meshAsset{nullptr};
    const MasterMaterialSpec* directMasterMaterial{nullptr};
    const MaterialInstanceSpec* materialInstance{nullptr};
    Vec3 worldCenterCm{0.0, 0.0, 50.0};
    Vec3 worldScale{1.0, 1.0, 1.0};
    CollisionPreset collisionPreset{CollisionPreset::BlockAll};
};

ResolvedSurfacePbr ResolveSurfaceAppearance(const PlacedMeshInstance& placed);

std::vector<PlaceholderAuditIssue> AuditPlaceholderSetup(
    const PlacedMeshInstance& placed);

Aabb3D ComputeWorldSimpleCollisionBox(const PlacedMeshInstance& placed);

bool DoBoxesIntersect(const Aabb3D& a, const Aabb3D& b);

// Simulates a player capsule AABB trying to walk through the placed mesh's space!
// Notice: Material/Emissive/Color is NEVER consulted by physics collision!
WalkAttemptOutcome SimulatePlayerMovementAgainstObject(
    const PlacedMeshInstance& placed,
    const Aabb3D& playerTargetBoxCm);

// Represents what Unreal's "Player Collision" viewmode displays (true = visible solid hull)
bool IsVisibleInPlayerCollisionViewmode(const PlacedMeshInstance& placed);

} // namespace devourer::ue_mmc

#endif // POA45_MESH_MATERIAL_COLLISION_AUDITOR_H
```

#### File 2/3: `mesh_material_collision_auditor.cpp`

```cpp
#include "mesh_material_collision_auditor.h"

#include <cmath>

namespace devourer::ue_mmc {

namespace {

constexpr double kMaxSafePivotOffsetCm{50.0};
constexpr int kHeavyMeshTriangleThreshold{2000};

double VectorMagnitude(const Vec3& v) {
    return std::sqrt((v.x * v.x) + (v.y * v.y) + (v.z * v.z));
}

bool IsUnitInterval(double value) {
    return value >= 0.0 && value <= 1.0;
}

} // namespace

ResolvedSurfacePbr ResolveSurfaceAppearance(const PlacedMeshInstance& placed) {
    ResolvedSurfacePbr out{};
    const MasterMaterialSpec* master{placed.directMasterMaterial};
    if (placed.materialInstance != nullptr &&
        placed.materialInstance->parentMaster != nullptr) {
        master = placed.materialInstance->parentMaster;
    }

    if (master != nullptr) {
        out.baseColor = master->defaultBaseColor;
        out.metallic = master->defaultMetallic;
        out.roughness = master->defaultRoughness;
        out.emissiveStrength = master->defaultEmissiveStrength;
    }

    if (placed.materialInstance != nullptr) {
        const MaterialInstanceSpec& mi{*placed.materialInstance};
        if (mi.overrideBaseColor) {
            out.baseColor = mi.baseColorOverride;
        }
        if (mi.overrideRoughness) {
            out.roughness = mi.roughnessOverride;
        }
        if (mi.overrideEmissiveStrength) {
            out.emissiveStrength = mi.emissiveStrengthOverride;
        }
    }

    out.effectiveEmissiveRgb = {
        out.baseColor.r * out.emissiveStrength,
        out.baseColor.g * out.emissiveStrength,
        out.baseColor.b * out.emissiveStrength};
    return out;
}

std::vector<PlaceholderAuditIssue> AuditPlaceholderSetup(
    const PlacedMeshInstance& placed) {
    std::vector<PlaceholderAuditIssue> issues{};
    if (placed.meshAsset == nullptr) {
        issues.push_back(PlaceholderAuditIssue::InvalidMeshDimensions);
        return issues;
    }

    const StaticMeshAssetSpec& mesh{*placed.meshAsset};
    if (mesh.approxSizeCm.x <= 0.0 ||
        mesh.approxSizeCm.y <= 0.0 ||
        mesh.approxSizeCm.z <= 0.0 ||
        std::fabs(placed.worldScale.x) < 1e-4 ||
        std::fabs(placed.worldScale.y) < 1e-4 ||
        std::fabs(placed.worldScale.z) < 1e-4) {
        issues.push_back(PlaceholderAuditIssue::InvalidMeshDimensions);
    }

    if (VectorMagnitude(mesh.pivotOffsetFromCenterCm) > kMaxSafePivotOffsetCm) {
        issues.push_back(PlaceholderAuditIssue::ExcessivePivotOffset);
    }

    // Blocking object without any collision geometry = Ghost Wall Trap!
    if (placed.collisionPreset == CollisionPreset::BlockAll &&
        !mesh.hasSimpleCollisionHull &&
        !mesh.useComplexAsSimple) {
        issues.push_back(PlaceholderAuditIssue::MissingSimpleCollisionForBlocker);
    }

    if (mesh.useComplexAsSimple &&
        mesh.triangleCount > kHeavyMeshTriangleThreshold) {
        issues.push_back(PlaceholderAuditIssue::HeavyComplexCollisionAsSimple);
    }

    const ResolvedSurfacePbr pbr{ResolveSurfaceAppearance(placed)};
    if (!IsUnitInterval(pbr.metallic) ||
        !IsUnitInterval(pbr.roughness) ||
        pbr.emissiveStrength < 0.0) {
        issues.push_back(PlaceholderAuditIssue::OutOfRangePbrScalar);
    }

    return issues;
}

Aabb3D ComputeWorldSimpleCollisionBox(const PlacedMeshInstance& placed) {
    if (placed.meshAsset == nullptr) {
        return {};
    }
    const Aabb3D& local{placed.meshAsset->localSimpleHullCm};
    const double sx{std::fabs(placed.worldScale.x)};
    const double sy{std::fabs(placed.worldScale.y)};
    const double sz{std::fabs(placed.worldScale.z)};

    return {
        {placed.worldCenterCm.x + (local.minCm.x * sx),
         placed.worldCenterCm.y + (local.minCm.y * sy),
         placed.worldCenterCm.z + (local.minCm.z * sz)},
        {placed.worldCenterCm.x + (local.maxCm.x * sx),
         placed.worldCenterCm.y + (local.maxCm.y * sy),
         placed.worldCenterCm.z + (local.maxCm.z * sz)}};
}

bool DoBoxesIntersect(const Aabb3D& a, const Aabb3D& b) {
    const bool overlapX{a.minCm.x <= b.maxCm.x && a.maxCm.x >= b.minCm.x};
    const bool overlapY{a.minCm.y <= b.maxCm.y && a.maxCm.y >= b.minCm.y};
    const bool overlapZ{a.minCm.z <= b.maxCm.z && a.maxCm.z >= b.minCm.z};
    return overlapX && overlapY && overlapZ;
}

WalkAttemptOutcome SimulatePlayerMovementAgainstObject(
    const PlacedMeshInstance& placed,
    const Aabb3D& playerTargetBoxCm) {
    if (placed.meshAsset == nullptr ||
        placed.collisionPreset == CollisionPreset::NoCollision) {
        return WalkAttemptOutcome::PassThroughFreely;
    }

    const bool hasAnyCollisionHull{
        placed.meshAsset->hasSimpleCollisionHull ||
        placed.meshAsset->useComplexAsSimple};
    if (!hasAnyCollisionHull) {
        // Ghost wall: visually rendered, preset says BlockAll,
        // but mesh lacks any collision hull so player walks right through!
        return WalkAttemptOutcome::PassThroughFreely;
    }

    const Aabb3D worldHull{ComputeWorldSimpleCollisionBox(placed)};
    if (!DoBoxesIntersect(worldHull, playerTargetBoxCm)) {
        return WalkAttemptOutcome::PassThroughFreely;
    }

    if (placed.collisionPreset == CollisionPreset::OverlapAllDynamic) {
        return WalkAttemptOutcome::PassThroughWithOverlapSignal;
    }
    return WalkAttemptOutcome::BlockedBySolidCollision;
}

bool IsVisibleInPlayerCollisionViewmode(const PlacedMeshInstance& placed) {
    if (placed.meshAsset == nullptr ||
        placed.collisionPreset != CollisionPreset::BlockAll) {
        return false;
    }
    return placed.meshAsset->hasSimpleCollisionHull ||
           placed.meshAsset->useComplexAsSimple;
}

} // namespace devourer::ue_mmc
```

#### File 3/3: `mesh_material_collision_main.cpp`

```cpp
#include "mesh_material_collision_auditor.h"

#include <algorithm>
#include <cmath>
#include <iostream>
#include <string>
#include <vector>

namespace {

using devourer::ue_mmc::Aabb3D;
using devourer::ue_mmc::AuditPlaceholderSetup;
using devourer::ue_mmc::CollisionPreset;
using devourer::ue_mmc::IsVisibleInPlayerCollisionViewmode;
using devourer::ue_mmc::MasterMaterialSpec;
using devourer::ue_mmc::MaterialInstanceSpec;
using devourer::ue_mmc::PlacedMeshInstance;
using devourer::ue_mmc::PlaceholderAuditIssue;
using devourer::ue_mmc::ResolvedSurfacePbr;
using devourer::ue_mmc::ResolveSurfaceAppearance;
using devourer::ue_mmc::SimulatePlayerMovementAgainstObject;
using devourer::ue_mmc::StaticMeshAssetSpec;
using devourer::ue_mmc::WalkAttemptOutcome;

bool NearEqual(double a, double b, double eps = 1e-4) {
    return std::fabs(a - b) <= eps;
}

bool HasIssue(
    const std::vector<PlaceholderAuditIssue>& list,
    PlaceholderAuditIssue target) {
    return std::find(list.begin(), list.end(), target) != list.end();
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
    std::cout << "=== POA45 LAB 02: DEVOURER MESH, MATERIAL & COLLISION DECOUPLING AUDITOR ===\n";
    TestSuite suite{};

    // Shared Static Mesh Asset: Engine Basic Cube (100x100x100 cm, clean Simple Box Hull)
    StaticMeshAssetSpec basicCubeMesh{
        "SM_BasicCube",
        {100.0, 100.0, 100.0},
        {0.0, 0.0, 0.0},
        12,
        true,
        false,
        {{-50.0, -50.0, -50.0}, {50.0, 50.0, 50.0}}};

    // Master Material: M_TheitiCrystal_Master (compiled once!)
    MasterMaterialSpec masterCrystalMat{
        "M_TheitiCrystal_Master",
        {0.10, 0.50, 0.60}, // Cyan-teal crystal base color
        0.15,               // Mostly dielectric crystal
        0.15,               // Glossy low roughness
        4.0,                // Bioluminescent glow x4
        1};

    // Material Instances: 0 shader recompiles when tweaking parameters!
    MaterialInstanceSpec miActiveCrystal{
        "MI_Theiti_Active", &masterCrystalMat, false, {}, false, 0.0, true, 5.0};
    MaterialInstanceSpec miDormantStone{
        "MI_Theiti_Dormant",
        &masterCrystalMat,
        true,
        {0.20, 0.20, 0.22},
        true,
        0.85,
        true,
        0.0};

    // Player capsule bounding box walking through X=[180..240], Y=[-30..30], Z=[0..180]
    const Aabb3D playerStepBox{{180.0, -30.0, 0.0}, {240.0, 30.0, 180.0}};

    // 1. Blocked Zone: Solid Theiti crystal monolith at (200, 0, 100) with BlockAll
    PlacedMeshInstance solidCrystalPillar{
        "Theiti_BlockingMonolith",
        &basicCubeMesh,
        nullptr,
        &miActiveCrystal,
        {200.0, 0.0, 100.0},
        {1.0, 1.0, 2.0},
        CollisionPreset::BlockAll};

    suite.Expect(
        AuditPlaceholderSetup(solidCrystalPillar).empty() &&
            SimulatePlayerMovementAgainstObject(solidCrystalPillar, playerStepBox) ==
                WalkAttemptOutcome::BlockedBySolidCollision &&
            IsVisibleInPlayerCollisionViewmode(solidCrystalPillar),
        "CA-01",
        "Solid BlockAll Theiti monolith blocks player movement and appears in Player Collision view");

    // 2. Walkable Zone: Mycelium moss carpet placed on floor along player's path with NoCollision
    PlacedMeshInstance walkableMyceliumMoss{
        "Mycelium_FloorMossPatch",
        &basicCubeMesh,
        nullptr,
        &miActiveCrystal,
        {200.0, 0.0, 5.0},
        {3.0, 3.0, 0.1},
        CollisionPreset::NoCollision};

    suite.Expect(
        AuditPlaceholderSetup(walkableMyceliumMoss).empty() &&
            SimulatePlayerMovementAgainstObject(walkableMyceliumMoss, playerStepBox) ==
                WalkAttemptOutcome::PassThroughFreely &&
            !IsVisibleInPlayerCollisionViewmode(walkableMyceliumMoss),
        "CA-02",
        "Walkable NoCollision Mycelium moss lets player pass freely and hides in Player Collision view");

    // 3. ORTHOGONALITY PROOF A: Swapping Material (glowing crystal -> dull dormant rock)
    //    NEVER changes physical collision blocking!
    solidCrystalPillar.materialInstance = &miDormantStone;
    const ResolvedSurfacePbr dullPbr{ResolveSurfaceAppearance(solidCrystalPillar)};
    suite.Expect(
        NearEqual(dullPbr.emissiveStrength, 0.0) &&
            NearEqual(dullPbr.roughness, 0.85) &&
            SimulatePlayerMovementAgainstObject(solidCrystalPillar, playerStepBox) ==
                WalkAttemptOutcome::BlockedBySolidCollision,
        "CA-03",
        "Changing Material (glowing -> dull stone) leaves BlockAll physical collision 100% unchanged");

    // 4. ORTHOGONALITY PROOF B: Swapping CollisionPreset (BlockAll -> NoCollision)
    //    NEVER changes surface Material appearance!
    solidCrystalPillar.materialInstance = &miActiveCrystal;
    const ResolvedSurfacePbr beforeCollisionChange{
        ResolveSurfaceAppearance(solidCrystalPillar)};
    solidCrystalPillar.collisionPreset = CollisionPreset::NoCollision;
    const ResolvedSurfacePbr afterCollisionChange{
        ResolveSurfaceAppearance(solidCrystalPillar)};

    suite.Expect(
        SimulatePlayerMovementAgainstObject(solidCrystalPillar, playerStepBox) ==
            WalkAttemptOutcome::PassThroughFreely &&
            NearEqual(
                beforeCollisionChange.effectiveEmissiveRgb.g,
                afterCollisionChange.effectiveEmissiveRgb.g) &&
            NearEqual(afterCollisionChange.effectiveEmissiveRgb.g, 0.50 * 5.0),
        "CA-04",
        "Toggling Collision (BlockAll -> NoCollision) makes pillar walkable while Material glow stays identical");

    // 5. Material Instance efficiency: tweaking MI parameters triggers 0 Master shader recompiles!
    miActiveCrystal.emissiveStrengthOverride = 8.0;
    const ResolvedSurfacePbr boostedGlow{ResolveSurfaceAppearance(solidCrystalPillar)};
    suite.Expect(
        NearEqual(boostedGlow.effectiveEmissiveRgb.b, 0.60 * 8.0) &&
            masterCrystalMat.shaderCompileCount == 1 &&
            NearEqual(masterCrystalMat.defaultEmissiveStrength, 4.0),
        "CA-05",
        "Tweaking Material Instance glow (5.0 -> 8.0) requires 0 Master shader recompiles");

    // 6. OverlapAllDynamic zone: walkable pass-through that emits overlap signal (bridge to POA47!)
    PlacedMeshInstance sporeMistTrigger{
        "SporeMist_OverlapZone",
        &basicCubeMesh,
        &masterCrystalMat,
        nullptr,
        {200.0, 0.0, 90.0},
        {2.0, 2.0, 1.8},
        CollisionPreset::OverlapAllDynamic};
    suite.Expect(
        SimulatePlayerMovementAgainstObject(sporeMistTrigger, playerStepBox) ==
            WalkAttemptOutcome::PassThroughWithOverlapSignal,
        "CA-06",
        "OverlapAllDynamic lets player walk through while signalling overlap entry");

    // 7-8. TRAP 1 ("Pretty Visual != Valid Collision"): Ghost Rock missing Simple Collision Hull!
    StaticMeshAssetSpec importedRockMissingHull{
        "SM_ImportedCaveRock_NoHull",
        {200.0, 200.0, 200.0},
        {0.0, 0.0, 0.0},
        4500,
        false, // Artist forgot to generate Simple Collision!
        false,
        {}};
    PlacedMeshInstance ghostRockBarrier{
        "CaveBarrier_GhostTrap",
        &importedRockMissingHull,
        nullptr,
        &miDormantStone,
        {200.0, 0.0, 100.0},
        {1.0, 1.0, 1.0},
        CollisionPreset::BlockAll};

    const auto ghostIssues{AuditPlaceholderSetup(ghostRockBarrier)};
    suite.Expect(
        HasIssue(ghostIssues, PlaceholderAuditIssue::MissingSimpleCollisionForBlocker) &&
            SimulatePlayerMovementAgainstObject(ghostRockBarrier, playerStepBox) ==
                WalkAttemptOutcome::PassThroughFreely &&
            !IsVisibleInPlayerCollisionViewmode(ghostRockBarrier),
        "CA-07",
        "Catches Ghost Wall Trap: pretty rock with BlockAll preset but missing Simple Collision lets player walk right through!");

    // Fixing Ghost Rock by adding Simplified Box Collision in Static Mesh Editor restores blocking!
    importedRockMissingHull.hasSimpleCollisionHull = true;
    importedRockMissingHull.localSimpleHullCm = {{-100.0, -100.0, -100.0}, {100.0, 100.0, 100.0}};
    suite.Expect(
        AuditPlaceholderSetup(ghostRockBarrier).empty() &&
            SimulatePlayerMovementAgainstObject(ghostRockBarrier, playerStepBox) ==
                WalkAttemptOutcome::BlockedBySolidCollision &&
            IsVisibleInPlayerCollisionViewmode(ghostRockBarrier),
        "CA-08",
        "Adding Simple Box Collision hull to imported rock immediately restores solid blocking");

    // 9. TRAP 2 ("Pretty Archway != Walkable Doorway"): Oversized Simple Box covering doorway hole!
    StaticMeshAssetSpec archwayWithSolidBoxHull{
        "SM_CaveArchway_SealedBoxHull",
        {50.0, 400.0, 300.0},
        {0.0, 0.0, 0.0},
        800,
        true,
        false,
        {{-25.0, -200.0, -150.0}, {25.0, 200.0, 150.0}}}; // Single box seals the central opening!
    PlacedMeshInstance sealedArchway{
        "ShelterDoorArchway",
        &archwayWithSolidBoxHull,
        nullptr,
        &miDormantStone,
        {200.0, 0.0, 150.0},
        {1.0, 1.0, 1.0},
        CollisionPreset::BlockAll};
    suite.Expect(
        SimulatePlayerMovementAgainstObject(sealedArchway, playerStepBox) ==
            WalkAttemptOutcome::BlockedBySolidCollision,
        "CA-09",
        "Demonstrates Sealed Archway Trap: single bounding Box Collision blocks player inside visually open doorway!");

    // 10. TRAP 3: Bad FBX Pivot exported 350cm away from mesh geometry!
    StaticMeshAssetSpec badPivotCrystal{
        "SM_BadPivotCrystal",
        {80.0, 80.0, 160.0},
        {350.0, -200.0, 0.0}, // Pivot way outside the crystal!
        240,
        true,
        false,
        {{-40.0, -40.0, -80.0}, {40.0, 40.0, 80.0}}};
    PlacedMeshInstance offCenterCrystal{
        "Theiti_BadPivot",
        &badPivotCrystal,
        &masterCrystalMat,
        nullptr,
        {0.0, 0.0, 80.0},
        {1.0, 1.0, 1.0},
        CollisionPreset::BlockAll};
    suite.Expect(
        HasIssue(
            AuditPlaceholderSetup(offCenterCrystal),
            PlaceholderAuditIssue::ExcessivePivotOffset),
        "CA-10",
        "Flags imported mesh whose Pivot Point is displaced > 50cm away from geometry");

    // 11. TRAP 4: Heavy 25,000-triangle mesh abusing UseComplexCollisionAsSimple!
    StaticMeshAssetSpec heavyComplexMesh{
        "SM_HighPolyDevoukaStatue",
        {300.0, 300.0, 400.0},
        {0.0, 0.0, 0.0},
        25000,
        false,
        true, // Complex-as-Simple enabled on 25k triangles!
        {{-150.0, -150.0, -200.0}, {150.0, 150.0, 200.0}}};
    PlacedMeshInstance heavyStatue{
        "DevoukaStatue_Heavy",
        &heavyComplexMesh,
        &masterCrystalMat,
        nullptr,
        {600.0, 600.0, 200.0},
        {1.0, 1.0, 1.0},
        CollisionPreset::BlockAll};
    suite.Expect(
        HasIssue(
            AuditPlaceholderSetup(heavyStatue),
            PlaceholderAuditIssue::HeavyComplexCollisionAsSimple),
        "CA-11",
        "Flags performance hazard when UseComplexAsSimple is enabled on 25,000-triangle mesh");

    // 12. Player walking far away from solid blocker passes freely without false collision
    const Aabb3D distantPlayerBox{{-500.0, -500.0, 0.0}, {-440.0, -440.0, 180.0}};
    solidCrystalPillar.collisionPreset = CollisionPreset::BlockAll;
    suite.Expect(
        SimulatePlayerMovementAgainstObject(solidCrystalPillar, distantPlayerBox) ==
            WalkAttemptOutcome::PassThroughFreely,
        "CA-12",
        "Player walking outside solid monolith's World Collision Box moves freely");

    // 13-16. Edge cases & PBR range validation
    MaterialInstanceSpec badRoughnessMi{
        "MI_InvalidRoughness", &masterCrystalMat, false, {}, true, 1.75, false, 0.0};
    PlacedMeshInstance invalidPbrObj{
        "BadPbrTest",
        &basicCubeMesh,
        nullptr,
        &badRoughnessMi,
        {0.0, 0.0, 50.0},
        {1.0, 1.0, 1.0},
        CollisionPreset::NoCollision};
    suite.Expect(
        HasIssue(
            AuditPlaceholderSetup(invalidPbrObj),
            PlaceholderAuditIssue::OutOfRangePbrScalar),
        "CA-13",
        "Flags out-of-range PBR Roughness (1.75 > 1.0)");

    PlacedMeshInstance zeroScaleObj{
        "ZeroScaleTest",
        &basicCubeMesh,
        &masterCrystalMat,
        nullptr,
        {0.0, 0.0, 50.0},
        {1.0, 1.0, 0.0},
        CollisionPreset::BlockAll};
    suite.Expect(
        HasIssue(
            AuditPlaceholderSetup(zeroScaleObj),
            PlaceholderAuditIssue::InvalidMeshDimensions),
        "CA-14",
        "Flags degenerate zero World Scale on placed mesh");

    PlacedMeshInstance nullMeshObj{"NullMeshActor", nullptr, nullptr, nullptr};
    suite.Expect(
        HasIssue(
            AuditPlaceholderSetup(nullMeshObj),
            PlaceholderAuditIssue::InvalidMeshDimensions) &&
            SimulatePlayerMovementAgainstObject(nullMeshObj, playerStepBox) ==
                WalkAttemptOutcome::PassThroughFreely,
        "CA-15",
        "Handles missing StaticMeshAsset pointer safely without crashing");

    // Scaling up a solid blocker's World Scale expands its World Simple Collision Hull proportionally!
    PlacedMeshInstance wideWall{
        "ExpandedBarrier",
        &basicCubeMesh,
        nullptr,
        &miDormantStone,
        {0.0, 0.0, 100.0},
        {5.0, 1.0, 2.0}, // X spans [-250 .. +250], reaching playerStepBox [180..240]!
        CollisionPreset::BlockAll};
    suite.Expect(
        SimulatePlayerMovementAgainstObject(wideWall, playerStepBox) ==
            WalkAttemptOutcome::BlockedBySolidCollision,
        "CA-16",
        "Scaling blocker Scale.X=5.0 expands World Simple Collision hull [-250..+250] to block X=180..240");

    std::cout << "-------------------------------------------------------------------------------\n";
    std::cout << "SUMMARY: " << suite.passed << "/" << suite.total << " CHECKS PASSED\n";
    return (suite.passed == suite.total) ? 0 : 1;
}
```

---

### 19. Biên Dịch, Chạy Kiểm Chứng `16/16 PASS` (Debug / Release `-O2` / ASan+UBSan+LSan) & Log Đầu Ra Thực Tế

- **Lệnh biên dịch trên Windows (Developer Command Prompt for VS 2022):**
  ```text
  cl /std:c++20 /W4 /WX /EHsc mesh_material_collision_auditor.cpp mesh_material_collision_main.cpp /Fe:poa45_auditor.exe
  poa45_auditor.exe
  ```
- **Lệnh biên dịch & kiểm định 3 chế độ đã chạy thực nghiệm trên máy chủ GCC 13.3:**
  ```text
  g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -O0 -D_GLIBCXX_ASSERTIONS mesh_material_collision_auditor.cpp mesh_material_collision_main.cpp -o poa45_debug && ./poa45_debug
  g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 mesh_material_collision_auditor.cpp mesh_material_collision_main.cpp -o poa45_release && ./poa45_release
  g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer mesh_material_collision_auditor.cpp mesh_material_collision_main.cpp -o poa45_asan && ./poa45_asan
  ```
- **Kết quả xuất ra thực tế (`16/16 PASS`, `0` cảnh báo, `0` lỗi bộ nhớ):**
  ```text
  === POA45 LAB 02: DEVOURER MESH, MATERIAL & COLLISION DECOUPLING AUDITOR ===
  [PASS] CA-01 - Solid BlockAll Theiti monolith blocks player movement and appears in Player Collision view
  [PASS] CA-02 - Walkable NoCollision Mycelium moss lets player pass freely and hides in Player Collision view
  [PASS] CA-03 - Changing Material (glowing -> dull stone) leaves BlockAll physical collision 100% unchanged
  [PASS] CA-04 - Toggling Collision (BlockAll -> NoCollision) makes pillar walkable while Material glow stays identical
  [PASS] CA-05 - Tweaking Material Instance glow (5.0 -> 8.0) requires 0 Master shader recompiles
  [PASS] CA-06 - OverlapAllDynamic lets player walk through while signalling overlap entry
  [PASS] CA-07 - Catches Ghost Wall Trap: pretty rock with BlockAll preset but missing Simple Collision lets player walk right through!
  [PASS] CA-08 - Adding Simple Box Collision hull to imported rock immediately restores solid blocking
  [PASS] CA-09 - Demonstrates Sealed Archway Trap: single bounding Box Collision blocks player inside visually open doorway!
  [PASS] CA-10 - Flags imported mesh whose Pivot Point is displaced > 50cm away from geometry
  [PASS] CA-11 - Flags performance hazard when UseComplexAsSimple is enabled on 25,000-triangle mesh
  [PASS] CA-12 - Player walking outside solid monolith's World Collision Box moves freely
  [PASS] CA-13 - Flags out-of-range PBR Roughness (1.75 > 1.0)
  [PASS] CA-14 - Flags degenerate zero World Scale on placed mesh
  [PASS] CA-15 - Handles missing StaticMeshAsset pointer safely without crashing
  [PASS] CA-16 - Scaling blocker Scale.X=5.0 expands World Simple Collision hull [-250..+250] to block X=180..240
  -------------------------------------------------------------------------------
  SUMMARY: 16/16 CHECKS PASSED
  ```

---

### 20. Bài Kiểm Chứng Thị Giác 30 Giây Trong Hầm Tối (Cảm Nhận Không Khí Đích Thực Của *Prototype of Devourer*!)

Khi anh đã phủ `MI_Theiti_Active` lên các mốc tinh thể trong hầm `Lvl_DevourerShelter_01`, anh hãy thử bấm chọn bóng đèn mặt trời `DirectionalLight` trong `Outliner` và hạ nhẹ cường độ sáng môi trường xuống thấp một chút:
- Giữa lòng hầm tối mịt mùng, các cột mốc tinh thể `Theiti` và cụm mỏ `BP_TheitiResourceCluster` lập tức bừng lên quầng hào quang sinh học xanh lục lam tuyệt đẹp phản chiếu lấp lánh trên mặt sàn! Chỉ với 5 Node Material đơn giản, anh đã chạm tay vào đúng bầu không khí *Reverse Campaign* u tối huyền bí của **Prototype of Devourer**!

---

# CHẶNG 6 — PHẦN VI & VII. QUY TRÌNH PHỐI HỢP CÙNG AI TẠO CHẤT LIỆU PLACEHOLDER, 8 BÀI TẬP THỰC CHIẾN & CHECKLIST NGHIỆM THU

### 21. Quy Trình Phối Hợp Cùng AI Ở Bài 045 (Nhờ AI Lên Bảng Phối Màu PBR Cho Các Thực Thể Placeholder Mà Không Sa Đà Vào Shader Phức Tạp!)

Ở giai đoạn dựng nguyên mẫu (*Prototyping*), anh không cần bỏ tiền mua gói Texture `4K` nặng hàng chục `GB` — một bộ `Master Material` 5 Node đi kèm bảng thông số PBR chuẩn do AI gợi ý đã đủ giúp phân biệt rạch ròi mọi phe phái trong game bằng màu sắc và chất liệu ánh sáng:

#### Mẫu Prompt Chuẩn Nhờ AI Phối Bảng `Material Instance` Cho *Prototype of Devourer*
> *"Anh đang học Bài 045 (Mesh, Material và Collision cơ bản) trên UE5. Anh đã dựng xong `M_TheitiCrystal_Master` có 4 tham số: `BaseTint (RGB 0..1)`, `MetallicAmount (0..1)`, `SurfaceRoughness (0..1)` và `EmissiveStrength (>= 0)`.*
> *Hãy lập bảng thông số gợi ý cho `4` `Material Instance` phân biệt rõ thị giác gameplay trong hầm tối:*
> *1. `MI_Devouka_BioCap`: Mũ nấm bản địa phát quang ấm dịu.*
> *2. `MI_Theiti_PureCore`: Tinh thể lõi linh hồn nhẵn bóng lấp lánh.*
> *3. `MI_Invader_HeavyArmor`: Vỏ giáp kim loại lạnh lùng xước nhẹ của kẻ xâm lược (không phát sáng).*
> *4. `MI_Invader_DangerBeacon`: Đèn cảnh báo đỏ gắt trên tháp canh.*
> *Giới hạn phạm vi: CHỈ dùng đúng 4 tham số PBR trên (không thêm Texture ngoài hay Node toán học phức tạp), và ghi chú luôn `Collision Preset` gợi ý cho từng vật khi đặt làm placeholder trong màn chơi."*

---

### 22. Bài Tập Thực Chiến (8 Bài A – H Có Đáp Án Đối Chiếu) & Checklist Nghiệm Thu Bài 045

#### Bài A (Bóc tách 3 lớp `Mesh` · `Material` · `Collision` qua tình huống sửa lỗi độc lập)
Trong hầm `Lvl_DevourerShelter_01`, có một bức vách chắn đạn `Invader_ShieldWall` đang chặn người chơi rất tốt (`BlockAll`), nhưng hiện tại nó đang bị gán nhầm chất liệu `MI_Mycelium_Moss` (màu tím rêu nấm nhám xỉn) và trông hơi vuông vức thô kệch.
1. Anh đổi chất liệu của bức vách từ `MI_Mycelium_Moss` sang chất liệu giáp kim loại `MI_Invader_Armor` (`Metallic = 0.9`, `Roughness = 0.25`, `Emissive = 0.0`). Hỏi: Khả năng chặn bước chân của bức vách có bị thay đổi chút nào không? Vì sao?
2. Ngược lại, trên một mảng bào tử trang trí `SporeDeco_01`, anh đổi `Collision Presets` từ `BlockAll` sang `NoCollision`. Hỏi: Màu sắc và độ phát sáng trên màn hình ở chế độ `Lit` có thay đổi chút nào không?

<details>
<summary>👉 Bấm để xem lời giải Bài A</summary>

1. **Khả năng chặn bước chân KHÔNG HỀ THAY ĐỔI (`100%` giữ nguyên)!** Vì `Material` chỉ là chương trình Pixel Shader chạy trên GPU để tô màu điểm ảnh; bộ máy vật lý `Chaos` trên CPU hoàn toàn không đọc thông số `Metallic` hay `BaseColor` khi tính va chạm `BlockAll`.
2. **Màu sắc và độ phát sáng ở chế độ `Lit` KHÔNG HỀ THAY ĐỔI!** Vì `Collision Presets` chỉ bật/tắt khối vỏ toán học vô hình trên CPU, không can thiệp vào lưới tam giác hay `Material` đang vẽ trên GPU.
</details>

---

#### Bài B (Chẩn đoán 2 ca kinh điển *"Hình ảnh đẹp ≠ Va chạm đúng"*)
Khi tải một gói tài sản hang động miễn phí về lắp vào màn chơi, anh gặp 2 hiện tượng trái ngược nhau:
- **Ca 1:** Khối măng đá lớn `SM_Stalagmite_Large` nhìn cực kỳ sắc nét hầm hố, bảng `Details` ngoài màn chơi ghi rõ `Collision Presets: BlockAll`, nhưng nhân vật cứ đi xuyên tọt qua giữa khối măng đá! Khi bật chế độ nhìn `Player Collision`, khối măng đá biến mất tăm!
- **Ca 2:** Khung xương sườn quái vật cổ đại hình mái vòm `SM_GiantRibcage_Arch` cao `4 mét` nhìn ở giữa rỗng toang hoác cho cả xe tăng đi lọt, nhưng nhân vật bước vào khoảng rỗng giữa vòm xương lại bị húc đầu đứng khựng lại! Khi bật `Player Collision`, cả vòm xương hiện thành một cục hình hộp chữ nhật đặc kín!

Hãy nêu nguyên nhân gốc rễ bên trong tài sản `Static Mesh` của từng ca và cách sửa chuẩn!

<details>
<summary>👉 Bấm để xem lời giải Bài B</summary>

- **Ca 1 (*Tảng Đá Ma — Thiếu `Simple Collision` trong Asset*):** Tài sản `SM_Stalagmite_Large` chưa được tạo bất kỳ khối vỏ va chạm nào (`Num Collision Primitives: 0`), nên đặt `BlockAll` ngoài cảnh cũng vô tác dụng! **Cách sửa:** Mở `SM_Stalagmite_Large` trong *Static Mesh Editor* -> bấm **`Collision -> Add Capsule / Auto Convex Simplified Collision`** -> `Save`!
- **Ca 2 (*Vòm Cửa Bít Kín — Hộp `Simple Collision` quá thô lấp mất lỗ rỗng*):** Tài sản `SM_GiantRibcage_Arch` đang dùng 1 khối `Box Simplified Collision` bao ngoài phủ kín luôn khoảng không chữ U ở giữa! **Cách sửa:** Mở trong *Static Mesh Editor*, xóa hộp đặc đơn lẻ đó đi (`Collision -> Remove Collision`), rồi tạo các hộp/viên nang `Simple Collision` rời ôm theo hai dãy xương sườn hai bên để chừa trống lối đi ở giữa (hoặc chia độ lồi *Convex Decomposition* phù hợp)!
</details>

---

#### Bài C (Kiểm định 3 thông số Placeholder: `Approx Size`, `Pivot` và `Scale`)
Anh mở một mô hình trụ tinh thể `SM_ExternalCrystal` vừa tải trên mạng vào *Static Mesh Editor* và đọc thấy:
- Góc trái trên ghi: **`Approx Size: 2 x 2 x 5`**.
- Bật `Show -> Pivot`: Chùm trục tọa độ nằm lệch cách thân viên tinh thể **`400` đơn vị** về bên phải!

1. Với quy ước `1 UU = 1 cm`, viên tinh thể gốc này ngoài màn chơi cao thực tế bao nhiêu centimet? Vì sao nó lại bé tí như vậy?
2. Chuyện dở khóc dở cười gì sẽ xảy ra nếu anh kéo nguyên viên tinh thể lệch tâm `400 cm` này ra cảnh, phóng `Scale = 30.0` rồi bấm phím `E` xoay `Yaw` đi `90°`?

<details>
<summary>👉 Bấm để xem lời giải Bài C</summary>

1. **`Approx Size: 2 x 2 x 5`** nghĩa là viên tinh thể chỉ rộng `2 cm` và **cao vỏn vẹn `5 cm`** (bằng ngón tay út!) — do người dựng mô hình làm việc ở hệ đơn vị **Mét (`2m × 2m × 5m`)** nhưng xuất sang Unreal (`cm`) mà quên nhân quy đổi hệ số `100`!
2. **Hậu quả của tâm `Pivot` lệch `400 cm` khi nhân `Scale = 30.0`:** Khoảng cách từ tâm xoay tới thân tinh thể bị nhân vọt lên thành `400 cm × 30 = 12.000 cm` (**`120 mét`**!!). Chỉ cần xoay `Yaw` đi `90°` quanh điểm `Pivot`, viên tinh thể sẽ văng theo một vòng cung bán kính `120 mét` bay thẳng ra khỏi bản đồ! Đó là lý do bắt buộc phải kiểm tra `Approx Size` và `Show -> Pivot` trong 10 giây trước khi dùng bất kỳ mesh lạ nào.
</details>

---

#### Bài D (Tính toán màu phát quang hiệu dụng `Emissive` và Chọn thông số PBR)
Trong đồ thị `M_TheitiCrystal_Master` (`Emissive Color = BaseTint × EmissiveStrength`):
1. Một `Material Instance` tên `MI_Theiti_Cyan` đặt `BaseTint = (0.10, 0.60, 0.80)` và `EmissiveStrength = 4.0`. Giá trị vector `(R, G, B)` thực tế đi vào chân `Emissive Color` là bao nhiêu? Vì sao các thành phần lớn hơn `1.0` lại tạo được hiệu ứng tỏa hào quang (*Bloom*) trong đêm?
2. Để phân biệt bề mặt **Mặt cắt pha lê ướt bóng loáng** với **Lớp vỏ rêu bào tử khô nhám lì** (cả hai đều phi kim), anh đặt cặp `(Metallic, Roughness)` cho mỗi loại khoảng bao nhiêu?

<details>
<summary>👉 Bấm để xem lời giải Bài D</summary>

1. **Giá trị `Emissive Color`:** `(0.10 × 4.0, 0.60 × 4.0, 0.80 × 4.0) =` **`(0.40, 2.40, 3.20)`**. Trong pipeline đồ họa dải động cao (*HDR — High Dynamic Range*) của UE5, độ sáng vượt ngưỡng `1.0` ở kênh Lục (`2.40`) và Lam (`3.20`) báo cho bộ hậu kỳ *Post-Process Bloom* lan tỏa quầng sáng xanh lam mềm mại ra các điểm ảnh tối xung quanh!
2. **Cặp `(Metallic, Roughness)` chuẩn vật lý:**
   - **Pha lê ướt bóng loáng:** `Metallic = 0.0` (hoặc `0.1`), **`Roughness = 0.10 – 0.18`** (càng gần `0` càng nhẵn bóng phản chiếu sắc nét!).
   - **Vỏ rêu bào tử khô nhám lì:** `Metallic = 0.0`, **`Roughness = 0.85 – 0.95`** (càng gần `1` bề mặt càng tán xạ mờ nhám, không bóng loáng!).
</details>

---

#### Bài E (Phân biệt `Simple Collision` với `Use Complex Collision As Simple` về mặt hiệu năng CPU)
Một đồng đội mới vào nhóm bảo: *"Tạo hộp `Simple Collision` làm gì cho mất vài giây, cứ mở toàn bộ 300 mô hình nấm, đá, tường, đống đổ nát trong màn chơi (mỗi mô hình `15.000` tam giác) rồi bật hết `Use Complex Collision As Simple` cho va chạm khớp từng khe nứt nhỏ luôn!"*
Anh hãy đưa ra **2 lý lẽ kỹ thuật xác đáng** để ngăn đồng đội làm điều đó!

<details>
<summary>👉 Bấm để xem lời giải Bài E</summary>

1. **Lãng phí tài nguyên CPU & bộ nhớ vật lý khổng lồ:** `300` mô hình × `15.000` tam giác = **`4,5 triệu` mặt tam giác va chạm**! Trong khi kiểm tra viên nang nhân vật với 1 hộp/viên nang `Simple Collision` chỉ tốn vài phép toán cơ bản, bắt CPU vật lý dò va chạm trên hàng vạn tam giác li ti mỗi khung hình gây sụt giảm hiệu năng nghiêm trọng mà người chơi đi bộ chẳng bao giờ cảm nhận được khe nứt `2 mm`!
2. **Hạn chế mô phỏng vật lý & độ mượt di chuyển:** Lưới tam giác `Complex Collision` không thể dùng để mô phỏng vật thể rơi/lăn vật lý động (*Simulate Physics*), và các cạnh tam giác gồ ghề sắc nhọn còn rất dễ làm viên nang nhân vật bị kẹt khựng chân (*snagging*) khi chạy lướt sát vách đá — trong khi một mặt hộp/viên nang `Simple Collision` phẳng mượt giúp nhân vật trượt dọc vách tường cực kỳ êm ái!
</details>

---

#### Bài F (Thiết kế cấu hình `Collision` cho 3 bộ phận trong cùng một Actor `BP_MyceliumSafeNode`)
Thực thể Hạch rễ **`BP_MyceliumSafeNode`** (dựng theo mẫu *Composition* của Bài 044) có `SceneRoot (1, 1, 1)` và 3 nhánh `Scene Component` con:
1. `CoreTrunkMesh`: Thân gốc nấm đặc đường kính `120 cm`, cao `160 cm` ở chính giữa — không muốn nhân vật đi xuyên vào ruột gốc nấm.
2. `SporeTendrilsMesh`: Các sợi tơ nấm mảnh trang trí bò lan trên mặt đất xung quanh bán kính `300 cm` — muốn nhân vật đi bộ đè qua tự nhiên không bị vấp.
3. `SafeZoneSphere`: Quả cầu vùng phủ sóng an toàn sinh học bán kính `450 cm` — muốn nhân vật bước ra/vào tự do nhưng Engine ghi nhận được sự kiện vào vùng an toàn (cho Bài 047).

Hãy chọn chính xác `Collision Presets` (`BlockAll`, `NoCollision`, hay `OverlapAllDynamic`) cho từng nhánh `(1)`, `(2)`, `(3)`!

<details>
<summary>👉 Bấm để xem lời giải Bài F</summary>

1. **`CoreTrunkMesh` -> `BlockAll`** (chặn cứng thân gốc nấm đặc ở trung tâm).
2. **`SporeTendrilsMesh` -> `NoCollision`** (chỉ hiển thị trang trí trên GPU, tắt hoàn toàn va chạm để nhân vật đi lướt qua không vấp và tiết kiệm CPU).
3. **`SafeZoneSphere` -> `OverlapAllDynamic`** (cho phép nhân vật đi xuyên tự do vào bán kính `450 cm` đồng thời phát tín hiệu chạm vùng!).
</details>

---

#### Bài G (Viết hàm C++20 kiểm tra xem một vật cản `BlockAll` là `"Chướng Ngại Chặn Đường"` hay chỉ là `"Bậc Thềm Bước Lên Được"`!)
Kết hợp kiến thức Mục 14 (`kMaxStepHeightCm = 45.0`) với các cấu trúc `PlacedMeshInstance` và `Aabb3D` ở **Lab 02**, hãy viết một hàm C++20:
`bool CanPlayerStepUpOrPassThrough(const devourer::ue_mmc::PlacedMeshInstance& placed, double floorTopZCm, double maxStepHeightCm = 45.0)`
trả về `true` nếu nhân vật có thể vượt qua vị trí vật thể đó mà không cần nhảy (tức là: vật đặt `NoCollision` / `OverlapAllDynamic`, HOẶC thiếu vỏ va chạm, HOẶC dù là `BlockAll` nhưng mặt đỉnh cao nhất `worldHull.maxCm.z` của vỏ va chạm chỉ nhô cao hơn `floorTopZCm` một khoảng **`<= maxStepHeightCm`**!); ngược lại trả về `false` (bị chặn đứng!).

<details>
<summary>👉 Bấm để xem lời giải chuẩn C++20 Bài G</summary>

```cpp
bool CanPlayerStepUpOrPassThrough(
    const devourer::ue_mmc::PlacedMeshInstance& placed,
    double floorTopZCm,
    double maxStepHeightCm) {
    using devourer::ue_mmc::Aabb3D;
    using devourer::ue_mmc::CollisionPreset;
    using devourer::ue_mmc::ComputeWorldSimpleCollisionBox;

    if (placed.meshAsset == nullptr ||
        placed.collisionPreset != CollisionPreset::BlockAll) {
        return true; // NoCollision hoac OverlapAllDynamic deu cho di qua!
    }
    if (!placed.meshAsset->hasSimpleCollisionHull &&
        !placed.meshAsset->useComplexAsSimple) {
        return true; // Ghost mesh khong co vo va cham!
    }

    const Aabb3D worldHull{ComputeWorldSimpleCollisionBox(placed)};
    const double obstacleHeightAboveFloorCm{worldHull.maxCm.z - floorTopZCm};
    return obstacleHeightAboveFloorCm <= maxStepHeightCm;
}
```
</details>

---

#### Bài H (Phản biện thói quen làm việc sai khi nhận tài sản 3D mới)
Một người bạn vừa tải 10 mô hình tinh thể và vách đá trên mạng về project Unreal, kéo thả hết cả 100 bản thể vào màn chơi xếp suốt 2 tiếng đồng hồ rất đẹp mắt ở chế độ `Lit`, chưa một lần mở *Static Mesh Editor* hay bật `Player Collision`, cũng chưa bấm `Play` đi bộ thử. Bạn ấy tự tin tuyên bố: *"Màn chơi xếp đẹp khít rịt thế này là xong phần dựng cảnh rồi, đóng gói nộp thôi!"*
Dựa vào Bài 045, anh hãy chỉ ra **3 rủi ro chí mạng** có thể đang ẩn nấp trong màn chơi "nhìn rất đẹp" kia và quy trình `30` giây thẩm định đúng chuẩn!

<details>
<summary>👉 Bấm để xem lời giải Bài H</summary>

- **3 rủi ro chí mạng:**
  1. **Tường ma đi xuyên qua được:** Một số mô hình đá tải ngoài không có `Simple Collision`, người chơi đi xuyên ra ngoài bản đồ rơi xuống vực!
  2. **Tường tàng hình chặn lối đi:** Các vòm cửa hoặc mỏm đá lõm có hộp `Simple Collision` bao ngoài quá thô bít chặt hành lang dù nhìn bằng mắt rất rộng!
  3. **Lệch tâm `Pivot` hoặc lạm dụng lưới nặng:** Xoay chỉnh bố cục về sau bị văng lệch vị trí hoặc giật lag vật lý.
- **Quy trình 30 giây thẩm định chuẩn:** (1) Luôn soi `Approx Size`, `Pivot`, `Simple Collision` trong *Static Mesh Editor* ngay trên tài sản gốc **trước** khi rải 100 bản thể; (2) Bật kính X-quang **`View Mode -> Player Collision`** quét một vòng khắp căn hầm; (3) Bấm **`Play (Alt + P)`** trực tiếp điều khiển nhân vật đi thử qua mọi lối mở và húc thử vào các vách chắn biên giới!
</details>

---

### Bảng Checklist Tự Kiểm Nghiệm Thu Bài 045

Trước khi tiến sang **Bài 046 (`Đóng gói sớm và lưu project Unreal` — xuất bản chạy độc lập `.exe` ngoài Editor đầu tiên và diễn tập sao lưu phục hồi dự án!)**, anh tự tích kiểm 6 tiêu chí hoàn thành sau:

- [ ] **Hiểu thấu 3 lớp độc lập `Mesh` · `Material` · `Collision`:** Giải thích được `Mesh` quyết định hình dạng đa giác, `Material` quyết định chất liệu ánh sáng trên GPU, còn `Collision` quyết định vỏ tương tác vật lý trên CPU.
- [ ] **Kiểm định Placeholder trong 10 giây:** Biết mở *Static Mesh Editor* đọc `Approx Size (cm)`, bật `Show -> Pivot` và `Show -> Simple Collision` (cùng cách thêm nhanh `Add Box / Capsule Simplified Collision` khi thiếu).
- [ ] **Tạo được `Master Material` & `Material Instance` tinh thể phát quang:** Nắm rõ 4 chân `Base Color`, `Metallic`, `Roughness`, `Emissive Color`, biết chuyển thành `Parameter` để chỉnh `Material Instance` tức thì không chờ biên dịch lại Shader.
- [ ] **Kiểm chứng thực tế vùng đi được và vùng bị chặn:** Đã dùng cả kính X-quang `Player Collision` lẫn chạy nhân vật thật xác nhận rõ vùng đi bộ qua tự do (`NoCollision`) và vùng chặn cứng (`BlockAll`).
- [ ] **Đổi độc lập bề mặt và va chạm:** Tự tay đổi `Material` mà va chạm giữ nguyên, đổi `Collision Presets` mà diện mạo giữ nguyên.
- [ ] **Khắc cốt ghi tâm kỷ luật kỹ sư:** Tuyệt đối không bao giờ nhìn hình ảnh 3D đẹp ở chế độ `Lit` mà suy diễn vùng va chạm bên dưới đã đúng!

---

> 🚀 **Điểm đến tiếp theo — Bài 046: ĐÓNG GÓI SỚM VÀ LƯU PROJECT UNREAL (Biến Màn Chơi Trong Editor Thành Tệp Game Độc Lập `.exe` & Diễn Tập Cứu Hộ Sao Lưu Dự Án!)**
> Rất nhiều người tự học làm game suốt 6 tháng trời chỉ dám bấm nút `Play` bên trong cửa sổ Unreal Editor, đến ngày cuối cùng mới lần đầu bấm **Package Project** xuất ra bản game `.exe` độc lập thì... nổ hàng chục lỗi thiếu Map mặc định, lỗi Cook tài sản, hoặc đau đớn hơn là ổ cứng hỏng mà copy nhầm mỗi thư mục cache! Ở **Bài 046** ngay kế tiếp, anh em mình sẽ thực hành triết lý **"Đóng gói sớm ngay từ tuần đầu tiên"**: thiết lập đúng `Game Default Map` (`Lvl_DevourerShelter_01`), nắm rõ dây chuyền `Build -> Cook -> Package`, chạy bản game `DevourerSandbox.exe` ngoài Editor không cần bật Unreal, và tự tay diễn tập **phục hồi sạch dự án sang một thư mục độc lập**!
