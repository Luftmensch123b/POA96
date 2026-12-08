# PATH OF AWAKENING — BÀI 043: UNREAL BLUEPRINT VÀ LUỒNG THỰC THI
**Giải Mã Bản Chất `Blueprint Class` So Với `Blueprint Instance` · Cơ Chế Hai Mạch Dây Song Hành: Chân Thực Thi Trắng (`Execution Pin` `▷`) Quyết Định Thứ Tự Chạy & Chân Dữ Liệu Màu (`Data Pin` `●`) Truyền Tham Số · Phân Biệt `Impure Node` Với `Pure Node` · Từ Điển Ánh Xạ 1-1 Từ C++ (`if/else`, Hàm, `struct`, `class`) Sang `Branch`, `Function`, `Get/Set Variable` & `Event BeginPlay` · Thực Hành Truy Vết Luồng Node, Sửa Nhánh Suy Hao Ngoài Vùng Rễ & Tạo Biến Thể Mốc Tinh Thể `BP_TheitiBeacon`**

- **Vị trí trong lộ trình POA96:** Phần 06 — Unreal Editor và bản chạy đầu tiên (*Nền dùng được — Bài thứ 3/8 của Phần 06 (`Bài 043/096`), lần đầu tiên thổi luồng logic vận hành vào các vật thể tĩnh trong căn hầm `Lvl_DevourerShelter_01`!*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — Xây dựng lớp mốc tinh thể **`BP_TheitiBeacon`** tự động tính toán mức năng lượng sinh học ngay khoảnh khắc bắt đầu màn chơi (`Event BeginPlay`): cộng hưởng thức tỉnh khi đứng gần hạch rễ `MyceliumNode`, hoặc suy hao ngủ đông khi nằm lẻ loi ngoài bóng tối gần cửa ngách `Invader`; giữ vững kỷ luật kiến trúc **chỉ dùng Blueprint đúng vai trò thử nghiệm nhanh và tạo biến thể, KHÔNG chuyển toàn bộ dự án sang Blueprint**.
- **Kiến thức tiền đề dùng lại:**
  - **Bài 007:** Câu lệnh điều kiện rẽ nhánh `if / else` và biểu thức so sánh `bool` (`>=`, `==`, `&&`).
  - **Bài 010:** Hàm (*Function*), tham số đầu vào (*Inputs*), giá trị trả về (*Return Output*) và tái sử dụng logic.
  - **Bài 019 & 025:** Gom dữ liệu liên quan thành `struct`/`class`, bảo vệ trạng thái nội bộ và giữ bất biến miền giá trị (ví dụ kẹp năng lượng trong `[0, 100]`).
  - **Bài 042:** Phân biệt tài sản khuôn gốc **`Asset`** trong `Content Browser` với bản thể **`Instance`** đặt ngoài màn chơi `Viewport` / `Outliner`.
- **Đích cần đạt của Bài 043 (`Nền dùng được`):**
  1. Hiểu đúng bản chất cơ học của **Blueprint** là một `Class` biên dịch ra Bytecode chạy trên máy ảo của Engine; phân biệt rạch ròi **`Blueprint Class`**, **`Blueprint Instance`**, **`Class Defaults`**, biến mở con mắt **`Instance Editable`** và lý do không nhồi nhét bừa bãi vào `Level Blueprint`.
  2. Đọc thông suốt mọi đồ thị `Event Graph`: phân biệt **`Execution Pin` (chân trắng `▷`)** với **`Data Pin` (chân màu `●`)**, hiểu quy luật **"Đẩy dòng thực thi trắng từ Trái sang Phải — Kéo dữ liệu `Pure Node` xanh lá ngay khoảnh khắc chạy"** để chỉ ra chính xác **node nào chạy trước, node nào chạy sau và dữ liệu nào thay đổi ở từng bước**.
  3. Tự tay tạo được `BP_TheitiBeacon` cập nhật giá trị khi `BeginPlay`, dùng `Print String` và bộ lọc gỡ lỗi trực quan để kiểm chứng, tự sửa một nhánh điều kiện và tạo được **biến thể đơn giản** (*Instance override* & *Child Blueprint Class*).

> [!IMPORTANT]
> **Minh bạch môi trường kiểm chứng (`Beo × Trang`):**
> - **Lab 01 (Thực hành nối Node trực quan trên Unreal Editor):** Trình bày chi tiết từng cú click chuột, từng phím tắt kéo dây (`Ctrl+Drag`, `Alt+Drag`, `B+Click`) và cách bật ống ngắm dòng điện sống (*Debug Filter*) dành cho project `DevourerSandbox` trên máy Windows của anh.
> - **Lab 02 (Công cụ C++20 mô phỏng máy ảo thực thi đồ thị Blueprint `16/16 PASS`):** Để anh nhìn xuyên qua giao diện dây nối đồ họa và thấy tận mắt thứ tự chạy từng bước của `Event BeginPlay`, lỗi quên nối dây trắng (*Dead Node*), lỗi quên bấm `Compile` (*Dirty `?`*) cũng như cơ chế kế thừa `Child Blueprint`, em đã xây dựng bộ mô phỏng `bp_execution_simulator` bằng Standard C++20 và **trực tiếp biên dịch, chạy kiểm chứng thực tế `16/16 PASS` (`Debug` / `Release -O2` / `ASan+UBSan+LSan`)** trên máy chủ!

---

## Bản đồ 6 Chặng Tự Học — Bài 043

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :---: | :---: |
| **Chặng 1** | **Phần I** | Bản chất thật sự của Blueprint (Bytecode Class & sự phân vai vàng **C++ kết hợp Blueprint**); `Blueprint Class` vs `Blueprint Instance` vs `Level Blueprint`; 5 khu vực trong `Blueprint Editor`, nút **`Compile`** & con mắt **`Instance Editable`** | `01 – 04` | ~25 phút |
| **Chặng 2** | **Phần II** | Giải phẫu `Node`: **Dây Thực Thi Trắng (`Execution Pin` `▷`)** so với **Dây Dữ Liệu Màu (`Data Pin` `●`)**; phân biệt `Impure Node` vs `Pure Node`; quy luật thứ tự định giá; từ điển ánh xạ 1-1 C++ sang Blueprint & **`Event BeginPlay`** | `05 – 08` | ~30 phút |
| **Chặng 3** | **Phần III** | Thiết kế trọn vẹn đồ thị **`BP_TheitiBeacon`** (đối chiếu song song Sơ đồ Node với hàm C++20 tương đương); bảng truy vết từng bước luồng chạy 2 nhánh `True / False`; hai cách tạo **biến thể đơn giản** (*Instance Override* vs *Child Blueprint*) | `09 – 12` | ~25 phút |
| **Chặng 4** | **Phần IV** | Kỹ thuật gỡ lỗi trực quan trên đồ thị Blueprint (ống ngắm **`Debug Object Filter`**, điểm dừng **`Breakpoint F9`**, `Watch Value`); tự tay sửa nhánh suy hao ngoài vùng rễ & **6 cái bẫy kinh điển** của người mới nối Blueprint | `13 – 16` | ~25 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** **Lab 01** (7 bước dựng, nối dây, sửa nhánh & tạo biến thể `BP_TheitiBeacon` trên Unreal Editor) + **Lab 02** (Project C++20 `3` file mô phỏng máy ảo thực thi đồ thị Blueprint & kiểm chứng `16/16 PASS`) | `17 – 20` | ~30 phút |
| **Chặng 6** | **Phần VI & VII** | Quy trình giao việc cho AI khi dựng Blueprint (chống họa *"Mạng nhện Spaghetti 80 node"*), 8 bài tập thực chiến (truy vết thứ tự chạy, bắt lỗi quên nối dây trắng, sửa nhánh, chọn C++ hay Blueprint) & Checklist nghiệm thu | `21 – 22` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. BẢN CHẤT THẬT SỰ CỦA UNREAL BLUEPRINT — `CLASS` BIÊN DỊCH RA BYTECODE & SỰ PHÂN VAI VÀNG CÙNG C++

### 01. Lột Bỏ Hai Ngộ Nhận Về Blueprint: Bản Chất Cơ Học Của Một Tệp Blueprint (`BP_...`) Là Gì?

Khi bước vào thế giới Unreal Engine 5, người mới thường nghe hai lời đồn trái ngược nhau trên mạng:
- *Lời đồn 1:* *"Blueprint chỉ là trò kéo dây cho người không biết lập trình, dân học C++ không thèm đụng vào!"*
- *Lời đồn 2:* *"Có Blueprint rồi thì vứt hết C++ đi, nhét toàn bộ game hàng vạn logic vào dây nối Blueprint luôn cho lẹ!"*

**Cả hai lời đồn đó đều SAI và đều dẫn tới thất bại trong dự án thực tế!** Hãy nhìn thẳng vào **bản chất cơ học** bên dưới nắp máy của Unreal Engine:

1. **Blueprint thực chất là một Lớp hướng đối tượng (`Class`) được biên dịch thành mã máy ảo (`Bytecode`):**
   - Mỗi tệp Blueprint anh tạo (ví dụ `BP_TheitiBeacon.uasset`) có cấu trúc bên trong giống hệt một **`class` C++** mà anh đã học ở **Bài 025**: nó sở hữu **các biến thành viên (*Member Variables*)**, **các hàm thành viên (*Member Functions*)** và **kế thừa từ một lớp cha** (như `Actor`).
   - Khác biệt duy nhất nằm ở **cách biểu diễn và biên dịch**: Thay vì gõ văn bản `.cpp` dịch bằng `MSVC` ra mã máy CPU gốc (`Native Machine Code`), anh nối các khối đồ thị trên màn hình và bấm nút **`Compile`** trong Editor để trình biên dịch nội bộ của Engine dịch đồ thị đó thành **Blueprint Bytecode** chạy trên máy ảo của Unreal (*Blueprint Virtual Machine*).
2. **Vì sao lộ trình POA96 căn dặn rõ ở Bài 043: *"chưa chuyển toàn project sang Blueprint"*?**
   Trong mọi studio chuyên nghiệp làm game bằng Unreal Engine 5 (và trong chính kiến trúc dài hạn của **Prototype of Devourer**), **C++ và Blueprint là cặp bài trùng chia nhau hai tầng trách nhiệm cực kỳ rạch ròi**:

| Tiêu chí kỹ thuật | Tầng Khung Xương Luật Lõi (**C++** — Sẽ ghép sâu từ Phần 07, Bài 049+) | Tầng Trình Bày, Cấu Hình & Thử Nghiệm Nhanh (**Blueprint** — Học từ Bài 043–048) |
| :--- | :--- | :--- |
| **Tốc độ thực thi CPU** | **Nhanh tối đa (`100%` Native CPU)** — gánh tốt hàng trăm bào tử `Duplio`, lưới `MyceliumNode`, toán quét đèn pha `Invader`. | Chạy qua tầng máy ảo Bytecode nên chậm hơn C++ nếu lặp hàng nghìn phép tính mỗi khung hình. |
| **Đọc bản sửa `git diff` (Bài 039)** | **Văn bản thuần `.h/.cpp`**: Soi từng dòng `-` / `+` trên GitHub trong 5 giây! | **Tệp nhị phân `.uasset`**: Không đọc `git diff` dạng chữ được; nếu đồ thị phình lên 200 sợi dây đan chéo (*Spaghetti Graph*) thì cực kỳ khó bảo trì! |
| **Tốc độ thử nghiệm & gắn tài sản hình ảnh/âm thanh** | Sửa cấu trúc `.h` phải đóng Editor chờ `UBT/MSVC` build `10–20` giây. | Bấm nút `Compile` trong Editor chỉ mất **`0.2` giây**! Kéo thả Mesh 3D, Material phát sáng, hiệu ứng nổ, âm thanh và chỉnh thông số từng biến thể cực kỳ trực quan! |

> 🎯 **Chốt kim chỉ nam kiến trúc của anh em mình:**
> Học Blueprint ở Phần 06 (`Bài 043–048`) giúp anh nắm vững ngôn ngữ trực quan của Editor để làm nguyên mẫu nhanh, gắn kết tài sản và tạo biến thể — sau đó sang Phần 07 (`Bài 049+`), ta sẽ đặt **luật cốt lõi xuống C++** và cho **Blueprint kế thừa làm lớp vỏ cấu hình gọn sạch bên trên**!

---

### 02. `Blueprint Class` (Trong Kho) So Với `Blueprint Instance` (Ngoài Cảnh) & Vì Sao Không Lạm Dụng `Level Blueprint`?

Nhờ đã nắm chắc **Bài 025 (`class` vs `object`)** và **Bài 042 (`Asset` vs `Instance`)**, anh sẽ thông suốt cấu trúc tổ chức Blueprint ngay từ phút đầu tiên:

1. **`Blueprint Class` (`Asset` lưu trong `Content Browser`, đặt tiền tố chuẩn là `BP_`):**
   - Ví dụ: **`BP_TheitiBeacon`** lưu tại `Content/Devourer/Blueprints/BP_TheitiBeacon.uasset`.
   - Đây là **Bản Thiết Kế Khuôn Mẫu** quy định: một cột mốc tinh thể `Theiti` có những biến dữ liệu nào và chạy quy trình kiểm tra năng lượng ra sao khi bắt đầu màn chơi.
2. **`Blueprint Instance` (Bản thể kéo từ `BP_TheitiBeacon` ra đặt trong `Level` / `Outliner`):**
   - Khi anh kéo `BP_TheitiBeacon` thả vào hầm `Lvl_DevourerShelter_01` ở **3 vị trí khác nhau**, Engine cấp phát trong RAM **3 đối tượng độc lập** (`TheitiBeacon_01`, `TheitiBeacon_02`, `TheitiBeacon_03`).
   - Cả 3 đối tượng cùng chạy chung bộ quy tắc nối dây của khuôn `BP_TheitiBeacon`, nhưng **biến năng lượng `CurrentCharge` của cột mốc 1 tăng lên `65` hoàn toàn không làm thay đổi biến `CurrentCharge` đang ở mức `25` của cột mốc 2!**
3. **Cảnh báo phân biệt với `Level Blueprint` (Cái bẫy khiến người mới phải đập đi làm lại khi sang màn chơi thứ 2!):**
   - Trên thanh công cụ của Editor có một biểu tượng sơ đồ nhỏ mở ra thứ gọi là **`Level Blueprint`** (bản đồ dây nối gắn chết cứng vào riêng 1 tệp màn chơi `.umap` đang mở).
   - Nếu anh viết toàn bộ logic của cột mốc `Theiti` vào `Level Blueprint` của màn 1 (`Lvl_DevourerShelter_01`), thì khi sang tạo màn chơi thứ 2 (`Lvl_DevourerOutpost_02`), cột mốc `Theiti` trở thành cục gạch câm lặng vì logic của nó bị kẹt lại ở màn 1!
   - **Quy tắc chuẩn studio:** Logic thuộc về vật thể nào (như mốc tinh thể `Theiti`, cánh cửa hầm, hạch rễ `MyceliumNode`), hãy đóng gói vào **`Blueprint Class` riêng (`BP_...`) trong `Content Browser`** để kéo sang 100 màn chơi khác đều tự chạy ngon lành!

---

### 03. Làm Quen Cửa Sổ `Blueprint Editor` Chỉ Qua `5` Khu Vực Cốt Lõi (Và Ý Nghĩa Sống Còn Của Nút `Compile`!)

Khi anh tạo mới và nháy đúp mở **`BP_TheitiBeacon`** từ `Content Browser`, một cửa sổ chuyên biệt gọi là **Blueprint Editor** bật lên. Giống như ở Bài 042, anh chỉ cần khóa tầm mắt vào đúng **5 khu vực làm việc cốt lõi** sau:

```mermaid
flowchart TD
    Toolbar["1. THANH CÔNG CỤ TRÊN CÙNG: Nút [Compile] (Dịch đồ thị) + Nút [Save] + Nút [Class Defaults]"]
    MyBP["2. BẢNG MY BLUEPRINT (Cột trái): Khai báo Variables (Biến), Functions (Hàm), EventGraphs (Giống file .h!)"]
    CenterTabs["3. KHUNG GIỮA (2 Tab chính): Tab [Viewport] xem hình khối 3D <-> Tab [Event Graph] nối dây logic (Giống file .cpp!)"]
    DetailsBP["4. BẢNG DETAILS (Cột phải): Chỉnh kiểu dữ liệu, giá trị mặc định & quyền hiển thị của Biến/Node đang chọn"]
    CompilerRes["5. KHUNG COMPILER RESULTS (Đáy dưới): Báo chính xác Node nào nối thiếu dây khi bấm Compile bị lỗi!"]

    Toolbar --> MyBP
    Toolbar --> CenterTabs
    Toolbar --> DetailsBP
    CenterTabs --> CompilerRes
```

Đặc biệt, hãy nhìn kỹ **Nút `Compile` ở góc trên cùng bên trái** — đây là nút bấm quan trọng số 1 trong Blueprint Editor với **3 trạng thái biểu tượng**:
- 🟠 **Hình bánh răng có dấu chấm hỏi cam (`?`) — *Dirty / Needs Compile*:** Báo hiệu anh vừa thêm biến, đổi số mặc định hoặc kéo lại dây nối mà **chưa biên dịch lại ra Bytecode**!
- 🟢 **Hình bánh răng có dấu tích xanh lá (`✅`) — *Up-to-date / Good to go*:** Đồ thị đã biên dịch sạch lỗi, sẵn sàng bấm `Play` kiểm thử!
- 🔴 **Hình biển báo dấu nhân đỏ (`❌`) — *Compile Error*:** Có một node bị đứt dây bắt buộc hoặc sai kiểu dữ liệu; nhìn xuống khung **`Compiler Results`** ở đáy và nháy đúp vào dòng báo đỏ, màn hình sẽ phóng thẳng tới đúng cái Node đang lỗi trong 0.5 giây!

---

### 04. Cặp Khái Niệm Quyền Lực: `Class Defaults` (Giá Trị Khởi Tạo Gốc) So Với Con Mắt `Instance Editable` (Chỉnh Riêng Ngoài Cảnh)

Ở **Bài 025 (`Class và dữ liệu cần được bảo vệ`)**, anh đã học nguyên tắc vàng: không phơi bày bừa bãi mọi biến nội bộ của một lớp ra bên ngoài (`private` vs `public`), và mỗi biến thành viên luôn có giá trị khởi tạo mặc định an toàn (`int charge_{40};`).
Trong `Blueprint Editor`, nguyên tắc đó hiện diện trực quan qua hai thao tác:

1. **`Class Defaults` (Giá trị mặc định của Khuôn Class):**
   - Sau khi thêm một biến vào cột `My Blueprint -> Variables` (ví dụ `InitialCharge` kiểu `Integer`) và **bấm nút `Compile` một lần** *(nhớ kỹ mẹo này: phải bấm `Compile` xong thì ô nhập giá trị mặc định của biến mới mở khóa cho anh gõ!)*, anh nhìn sang bảng `Details` bên phải ở mục **`Default Value`** và gõ `40`.
   - Từ giờ, mọi bản thể `BP_TheitiBeacon` mới kéo ra màn chơi đều sinh ra với `InitialCharge = 40`.
2. **Biểu tượng Con Mắt cạnh tên biến trong cột `My Blueprint` (`Instance Editable`):**
   - **Con mắt NHẮM (Mặc định — tương tự biến nội bộ được bảo vệ):** Khi anh chọn cột mốc ngoài màn chơi `Lvl_DevourerShelter_01`, biến này **ẩn khỏi bảng `Details` ngoài màn chơi**! Người dựng màn chơi không thể táy máy gõ bậy vào các biến trạng thái runtime như `CurrentCharge` hay `IsAwakened`.
   - **Con mắt MỞ (Tích chọn `Instance Editable` — tương tự tham số cấu hình cho từng bản thể):** Một con mắt màu vàng/trắng mở to cạnh tên biến! Ngay lập tức, khi ra ngoài màn chơi `Viewport` click vào từng cột mốc, anh sẽ thấy nhóm **`Default`** trên bảng `Details` hiện sẵn các ô `BeaconId`, `InitialCharge`, `IsNearMyceliumRoot` để anh chỉnh riêng cho cột mốc 1 khác cột mốc 2!

*(Lưu ý phân biệt tránh nhầm với Bài 042: Con mắt trong bảng **`Outliner`** ngoài màn chơi là ẩn/hiện tạm hình ảnh 3D trong Editor; còn con mắt cạnh tên biến trong bảng **`My Blueprint`** bên trong Blueprint Editor là bật/tắt quyền chỉnh sửa biến đó trên từng `Instance` ngoài màn chơi!).*

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> Anh vừa tạo thêm biến `InitialCharge` kiểu `Integer` trong bảng `My Blueprint` của `BP_TheitiBeacon`.
> 1. Vì sao vừa tạo biến xong nhìn sang bảng `Details` lại thấy dòng *Default Value* ghi *"Please compile the blueprint"* chưa cho gõ số `40`?
> 2. Muốn biến `InitialCharge` chỉnh riêng được cho từng cột mốc đặt ngoài màn chơi `Lvl_DevourerShelter_01`, còn biến `CurrentCharge` thì khóa kín không cho gõ tay ngoài màn chơi, anh bật/tắt con mắt `Instance Editable` của hai biến này thế nào?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> 1. Vì biến mới tạo chưa được cấp ô nhớ trong cấu trúc Bytecode của Class (nút `Compile` đang hiện dấu `?` màu cam). Chỉ cần bấm nút **`Compile`** 1 cái (lên tích xanh `✅`) là ô *Default Value* mở khóa ngay để gõ `40`!
> 2. Bấm **MỞ con mắt (`Instance Editable = On`)** cho biến cấu hình đầu vào `InitialCharge`, và giữ **NHẮM con mắt (`Instance Editable = Off`)** cho biến trạng thái vận hành nội bộ `CurrentCharge`!
> </details>

---

# CHẶNG 2 — PHẦN II. GIẢI PHẪU ĐỒ THỊ `NODE` — DÂY THỰC THI TRẮNG (`EXECUTION PIN`) · DÂY DỮ LIỆU MÀU (`DATA PIN`) & QUY LUẬT THỨ TỰ CHẠY

### 05. Hai Mạch Máu Song Hành Trên Đồ Thị Blueprint: `Execution Pin` (Trắng `▷`) Và `Data Pin` (Tròn Màu `●`)

Bước sang tab **`Event Graph`**, mọi thao tác lập trình đều xoay quanh việc nối các hộp chữ nhật gọi là **`Node`** qua các đầu cắm gọi là **`Pin`**.
Quy ước chiều đọc trên mọi Node của Unreal luôn thống nhất từ **Trái sang Phải**:
- Cạnh bên **TRÁI** của Node luôn là **Đầu vào (*Input Pins*)**.
- Cạnh bên **PHẢI** của Node luôn là **Đầu ra (*Output Pins*)**.

Nhưng điều sống còn nhất mà người mới **BẮT BUỘC** phải phân biệt ngay từ cái nhìn đầu tiên là trên đồ thị có **2 hệ thống dây dẫn mang bản chất hoàn toàn khác nhau**:

```mermaid
flowchart LR
    Ev["[Event BeginPlay] Chân phải: Trắng (Exec Out)"]
    GetVar["(Pure Node xanh lá: Get InitialCharge) Chân phải: Tròn Xanh ngọc (Int = 40)"]
    AddNode["(Pure Node xanh lá: Cộng + 25) Chân phải: Tròn Xanh ngọc (Int = 65)"]
    SetVar["[Impure Node xanh dương: Set CurrentCharge] Trái có Chân Trắng + Chân Xanh ngọc"]
    PrintN["[Impure Node xanh dương: Print String] Trái có Chân Trắng + Chân Hồng chuỗi"]

    Ev -- "1. DÂY THỰC THI TRẮNG (Quyết định thứ tự chạy!)" --> SetVar
    SetVar -- "2. DÂY THỰC THI TRẮNG (Chạy tiếp sau khi Set xong!)" --> PrintN
    GetVar -. "Dây dữ liệu xanh ngọc (Truyền số 40)" .-> AddNode
    AddNode -. "Dây dữ liệu xanh ngọc (Truyền số 65)" .-> SetVar
```

1. **Chân & Dây Thực Thi Màu Trắng (`Execution Pin / Wire` — Hình mũi tên ngũ giác màu trắng `▷`):**
   - Chính là **"dòng điện kích hoạt lệnh"** (tương đương thứ tự các câu lệnh kết thúc bằng dấu `;` từ trên xuống dưới trong C++!).
   - Một chân thực thi đầu ra `▷` bên phải chỉ nối đi tiếp tới **1 chân đầu vào `▷` kế tiếp** để tạo thành một chuỗi tuần tự không mơ hồ *(trong khi nhiều nhánh trước có thể cùng chập dây trắng đi vào chung 1 chân trắng đầu vào của trạm hội tụ phía sau!)*.
2. **Chân & Dây Dữ Liệu Có Màu (`Data Pin / Wire` — Hình tròn nhỏ có màu `●`):**
   - Chính là **"ống dẫn biến số, tham số hàm và giá trị trả về"**!
   - Giống như tính kiểm kiểu nghiêm ngặt (*Strong Typing*) của C++, mỗi kiểu dữ liệu mang một **màu sắc cố định** — anh không thể cắm bừa dây đối tượng `Actor*` vào lỗ `Boolean` (nếu hai kiểu chuyển đổi hợp lệ được, như nối số nguyên `Integer` vào lỗ chuỗi `String` của `Print String`, Blueprint sẽ tự động đặt một nút chuyển kiểu nhỏ ở giữa tương đương hàm **`std::to_string(x)`** anh đã học ở Bài 012!):

| Màu sắc của `Data Pin` (`●`) | Tên kiểu trong Blueprint | Tương đương trực tiếp trong C++ đã học (Bài 004–040) | Ví dụ trong `BP_TheitiBeacon` |
| :--- | :--- | :--- | :--- |
| 🔴 **Đỏ sẫm (*Red*)** | `Boolean` | `bool` (`true` / `false`) | `IsNearMyceliumRoot`, `IsAwakened` |
| 🟢 **Xanh ngọc (*Cyan / Teal*)** | `Integer` | `int` (`int32`) | `InitialCharge` (`40`), `CurrentCharge` (`65`) |
| 🍏 **Xanh lá tươi (*Bright Green*)** | `Float` *(Double-precision trong UE5)* | `double` / `float` | Tham số thời gian hiển thị chữ `Duration = 5.0` |
| 🩷 **Hồng tím (*Magenta*)** | `String` | `std::string` (`FString` — học sâu ở Bài 052) | `BeaconId = "TH-BEACON-01"` |
| 🟡 **Vàng cam (*Yellow / Gold*)** | `Vector` | `struct Vec3 { double x, y, z; }` (`FVector`) | Tỷ lệ 3 chiều `New Scale 3D = (1.0, 1.0, 1.6)` |
| 🟣 **Tím nhạt (*Lavender*)** | `Rotator` | `struct Rotation { roll, pitch, yaw; }` (`FRotator`) | Góc xoay tinh thể `(0, 0, 45)` |
| 🔵 **Xanh dương (*Blue*)** | `Object / Actor Reference` | Con trỏ đối tượng `Actor*` (Bài 028!) | Tham chiếu tới bản thể `Target = self` |

---

### 06. Phân Biệt `Impure Node` (Node Hành Động Có Chân Trắng) Với `Pure Node` (Node Tính Toán Xanh Lá) & Quy Luật Thứ Tự Chạy!

Nhìn lên sơ đồ ở Mục 05, anh sẽ thấy ngay có hai họ Node khác hẳn nhau:
1. **`Impure Node` (*Node Hành Động / Có Tác Động Phụ* — tiêu đề màu xanh dương hoặc đỏ, CÓ cặp chân trắng `▷`):**
   - Là những Node **làm thay đổi dữ liệu trong bộ nhớ hoặc tác động ra thế giới bên ngoài** (ví dụ: `Set CurrentCharge`, `Set Actor Scale 3D`, `Print String`, hoặc trạm điều phối dòng điện `Branch`).
   - Liên hệ C++ Bài 025: Giống như các phương thức *non-const* làm biến đổi trạng thái đối tượng!
2. **`Pure Node` (*Node Thuần Tính Toán* — tiêu đề màu xanh lá cây hoặc hộp phép toán nhỏ, KHÔNG HỀ CÓ chân trắng `▷`):**
   - Là những Node **chỉ đọc dữ liệu và trả ra kết quả tính toán mà cam kết không làm thay đổi bất kỳ trạng thái nào** (ví dụ: `Get InitialCharge`, phép cộng `+`, phép trừ `-`, hàm kẹp miền `Clamp (Integer)`, phép so sánh `>=`).
   - Liên hệ C++ Bài 025: Giống hệt một phương thức chỉ-đọc gắn từ khóa **`const`**!

Từ đây, ta rút ra **Định Luật Vàng Để Đọc Thứ Tự Chạy Của Mọi Đồ Thị Blueprint** (giúp anh trả lời chính xác 100% câu hỏi nghiệm thu *"Node nào chạy trước và dữ liệu nào thay đổi"*):

> ⚡ **QUY LUẬT "ĐẨY DÂY TRẮNG — KÉO DÂY MÀU":**
> 1. **Bước Đẩy (`Push`):** Khi sự kiện đỏ (như `Event BeginPlay`) phát nổ, dòng điện chạy dọc theo **sợi dây trắng từ Trái sang Phải**, đi qua từng `Impure Node` một theo đúng thứ tự nối dây.
> 2. **Bước Kéo (`Pull`):** Tại mỗi khoảnh khắc dòng điện trắng vừa bước chân vào một `Impure Node` (ví dụ `Set CurrentCharge`), trước khi gán giá trị, Node đó nhìn sang chân dữ liệu màu bên trái của mình và **kéo ngược về phía sau** để yêu cầu các `Pure Node` xanh lá (`Get InitialCharge` -> `+` -> `Clamp`) tính ra con số ngay tức thì!
> 3. **Hệ quả sống còn (Bẫy số 1 của người mới!):** Nếu anh xếp 5 nút `Pure Node` tính toán cực hay rồi nối dây màu vào nút `Set CurrentCharge`, **NHƯNG QUÊN NỐI DÂY TRẮNG `▷` ĐI VÀO NÚT `Set CurrentCharge`**, thì dòng điện không bao giờ ghé qua trạm đó -> **cả nút `Set` lẫn 5 nút phép toán nối vào nó đều bị bỏ qua hoàn toàn (*Dead Code*), biến `CurrentCharge` giữ nguyên giá trị cũ!**

---

### 07. Từ Điển Ánh Xạ 1-1 Từ Code C++ Đã Học (Bài 007, 010, 019, 025) Sang Đồ Thị Blueprint

Anh không hề phải "học lại lập trình từ đầu" khi vào Blueprint — mọi viên gạch tư duy anh xây từ Bài 001 đến Bài 040 đều có hình hài tương ứng 1-1 trên `Event Graph`:

| Khái niệm & Mẫu code C++20 anh đã quen | Node tương ứng trong Blueprint | Thao tác chuột / Phím tắt nhanh trên `Event Graph` |
| :--- | :--- | :--- |
| **Đọc giá trị biến thành viên:** `initialCharge_` | **`Get InitialCharge`** *(Hộp viên thuốc nhỏ màu xanh ngọc, không chân trắng)* | Giữ phím **`Ctrl`** + Kéo tên biến từ cột `My Blueprint` thả ra đồ thị! |
| **Gán giá trị biến thành viên:** `currentCharge_ = newVal;` | **`Set CurrentCharge`** *(Node có chân trắng `▷` + chân dữ liệu vào/ra)* | Giữ phím **`Alt`** + Kéo tên biến từ cột `My Blueprint` thả ra đồ thị! |
| **Câu lệnh điều kiện (Bài 007):** `if (isNearRoot) { A(); } else { B(); }` | **`Branch`** *(Nhận 1 chân trắng + 1 chân đỏ `Condition`; tách ra 2 chân trắng **`True`** và **`False`**)* | Giữ phím **`B`** + Click chuột trái lên vùng trống đồ thị (hoặc chuột phải gõ `Branch`)! |
| **Phép so sánh & Kẹp miền (Bài 007, 025):** `charge >= threshold`, `std::clamp(x, 0, 100)` | Node **`>=` (`Greater Equal`)**, Node **`Clamp (Integer)`** (`Min = 0`, `Max = 100`) | Kéo sợi dây xanh ngọc từ biến ra vùng trống -> thả chuột gõ `>=` hoặc `Clamp` *(Menu gợi ý ngữ cảnh `Context Sensitive` tự lọc đúng hàm cho kiểu `Integer`!)*. |
| **In dòng kiểm thử nhanh (Bài 001, 023):** `std::cout << msg << '\n';` | **`Print String`** *(In chữ màu nổi lên góc trái trên màn hình game VÀ ghi đồng thời vào cửa sổ `Output Log`!)* | Kéo sợi dây trắng ra vùng trống -> thả chuột gõ `Print String`! |
| **Tách hàm con gọn sạch (Bài 010):** `void UpdateAwakenedState() { ... }` | **`Function`** trong mục `My Blueprint -> Functions` *(Bấm dấu `+`, đặt tên hàm, nối từ nút tím `Entry` tới `Return Node`)* | Kéo tên `Function` từ cột `My Blueprint` thả vào `Event Graph` để gọi hàm chỉ bằng **1 Node gọn đẹp duy nhất**! |

---

### 08. Sự Kiện (`Events`) & Phát Súng Khởi Đầu `Event BeginPlay` (Cảnh Báo Sớm: Đừng Nhầm Với `Event Tick`!)

Khi mở sẵn tab `Event Graph` của một `Actor Blueprint` mới tạo, anh luôn thấy Unreal đặt chờ sẵn 3 chiếc Node màu đỏ mờ mờ (`Event BeginPlay`, `Event ActorBeginOverlap`, `Event Tick`).
Tại sao các Node **`Event` màu đỏ** này lại **chỉ có chân trắng đi ra bên phải mà không hề có chân trắng đi vào bên trái**?

- Bởi vì anh không tự nối dây gọi chúng từ phía trước — **chính động cơ Unreal Engine là người đứng trực và tự động bóp cò kích hoạt chúng** khi một thời khắc trong vòng đời thế giới điểm tới:
  1. **`Event BeginPlay` (Trọng tâm của Bài 043):** Được Engine kích hoạt **ĐÚNG 1 LẦN DUY NHẤT** cho mỗi `Instance` ngay giây phút anh bấm nút `Play (Alt + P)` bắt đầu màn chơi (hoặc ngay khoảnh khắc vật thể đó vừa được sinh ra giữa trận). Đây là nơi chuẩn xác để tính toán thiết lập trạng thái khởi đầu của cột mốc tinh thể `Theiti`!
  2. **`Event ActorBeginOverlap` (Sẽ học kỹ ở Bài 047):** Kích hoạt mỗi khi có một thực thể khác (như bào tử `Duplio`) bước chân chạm vào vùng cảm biến của cột mốc.
  3. **`Event Tick` (CẢNH BÁO ĐỎ CHO NGƯỜI MỚI!):** Node này bị Engine gọi lặp đi lặp lại **mỗi khung hình một lần** (`60` lần/giây ở màn `60 FPS`, hoặc `120` lần/giây ở màn `120 FPS`!).
     - **Tuyệt đối KHÔNG nối logic khởi tạo một lần của Bài 043 vào `Event Tick`!** Nếu anh lỡ nối lệnh `CurrentCharge = CurrentCharge + 25` và `Print String` vào `Event Tick` thay vì `Event BeginPlay`, chỉ trong **1 giây đầu tiên** năng lượng sẽ bị cộng dồn `60` lần vọt lên `1.500` và góc trái màn hình bị dội bom `60` dòng chữ trôi tuột mỗi giây! *(Cách xử lý thời gian theo giây và Timer chuẩn xác thay cho `Tick` ta sẽ học bài bản ở Bài 058!).*

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Trên `Event Graph`, một bạn học viên kéo `Event BeginPlay` nối sợi dây trắng đi thẳng sang nút `Print String` (in ra giá trị của `CurrentCharge`). Ở ngay phía dưới, bạn ấy đặt cụm 3 nút: `Get InitialCharge (40)` -> cộng `+ 25` -> nối dây xanh ngọc vào nút `Set CurrentCharge`, **nhưng hai chân trắng `▷` của nút `Set CurrentCharge` đều để trống không nối với ai cả**!
> Hỏi: Khi bấm `Compile` và `Play`, màn hình sẽ in ra con số **`65`** hay con số **`0`** (giá trị mặc định ban đầu của `CurrentCharge`), và vì sao?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> - Màn hình sẽ in ra con số **`0`**!
> - **Giải thích cơ học:** Dòng điện thực thi màu trắng đi thẳng từ `Event BeginPlay` sang `Print String` mà **không hề đi qua chân trắng `▷` đầu vào của nút `Set CurrentCharge`**. Vì `Set CurrentCharge` là một `Impure Node` không nhận được tín hiệu thực thi trắng, nó trở thành **Node Chết (*Dead Node*)** không bao giờ chạy (và cụm phép cộng `40 + 25` nối vào nó cũng không bao giờ được kéo tính!), nên `CurrentCharge` vẫn giữ nguyên giá trị khởi tạo `0` khi `Print String` đọc nó!
> </details>

---

# CHẶNG 3 — PHẦN III. THIẾT KẾ & TRUY VẾT TỪNG BƯỚC ĐỒ THỊ `BP_TheitiBeacon` TRONG THẾ GIỚI *PROTOTYPE OF DEVOURER*

### 09. Đặc Tả Dữ Liệu Của Mốc Tinh Thể `BP_TheitiBeacon`: Cộng Hưởng Vùng Rễ Và Suy Hao Ngoài Bóng Tối

Bây giờ chúng ta ghép kiến thức Chặng 1 & Chặng 2 vào đúng bài toán cốt lõi của **Prototype of Devourer**:
Trong căn hầm `Lvl_DevourerShelter_01`, các cột mốc tinh thể **`BP_TheitiBeacon`** phản ứng trực tiếp với vị trí sinh thái của chúng ngay khi màn chơi khởi động (`Event BeginPlay`):
- Nếu cột mốc được đặt **trong vùng rễ nuôi dưỡng (`IsNearMyceliumRoot == true`)**: Năng lượng thực tế `CurrentCharge` nhận được cú hích cộng hưởng `+ MyceliumBoostBonus` (kẹp an toàn trong `[0, 100]`).
- Nếu cột mốc nằm **lẻ loi ngoài bóng tối gần cửa ngách `Invader` (`IsNearMyceliumRoot == false`)**: Năng lượng bị bòn rút suy hao `- OutsideDecayPenalty` (kẹp an toàn trong `[0, 100]`).
- Sau khi chốt xong `CurrentCharge`, cột mốc tự kiểm tra xem năng lượng có đạt ngưỡng thức tỉnh **`CurrentCharge >= ActivationThreshold`** hay không:
  - Đạt ngưỡng (**Thức tỉnh — `Awakened`**): Bật cờ `IsAwakened = true`, vươn cao khối tinh thể lên tỷ lệ `Scale = (1.0, 1.0, 1.6)` và báo log trạng thái `[AWAKENED]`.
  - Chưa đạt ngưỡng (**Ngủ đông — `Dormant`**): Đặt `IsAwakened = false`, co thấp khối tinh thể xuống `Scale = (0.8, 0.8, 0.7)` và báo log `[DORMANT]`.

Hãy nhìn bảng thiết kế **7 Biến Thành Viên** trong cột `My Blueprint -> Variables` của `BP_TheitiBeacon` (áp dụng chuẩn mực bảo vệ dữ liệu từ Bài 025!):

| Tên Biến (`Variable Name`) | Kiểu Blueprint (Màu Pin) | `Class Default` | Con mắt `Instance Editable` | Vai trò trong kiến trúc |
| :--- | :--- | :---: | :---: | :--- |
| **`BeaconId`** | `String` (🩷 Hồng) | `"TH-BEACON-01"` | 👁️ **MỞ (`On`)** | Mã định danh dễ đọc của từng cột mốc ngoài màn chơi để in lên log kiểm chứng. |
| **`InitialCharge`** | `Integer` (🟢 Xanh ngọc) | `40` | 👁️ **MỞ (`On`)** | Trữ lượng gốc ban đầu của riêng cột mốc đó trước khi tính cộng hưởng/suy hao. |
| **`IsNearMyceliumRoot`** | `Boolean` (🔴 Đỏ) | `true` | 👁️ **MỞ (`On`)** | Công tắc đánh dấu mốc này đang đứng trong hay ngoài vùng phủ sóng của `MyceliumNode`. |
| **`MyceliumBoostBonus`** | `Integer` (🟢 Xanh ngọc) | `25` | 😌 **NHẮM (`Off`)** | Hằng số luật cộng hưởng chung của khuôn Class (sửa ở `Class Defaults`). |
| **`OutsideDecayPenalty`** | `Integer` (🟢 Xanh ngọc) | `15` | 😌 **NHẮM (`Off`)** | Mức suy hao ngoài vùng rễ (chính là tham số nhánh `False` anh sẽ thử sửa ở Chặng 4!). |
| **`ActivationThreshold`** | `Integer` (🟢 Xanh ngọc) | `50` | 😌 **NHẮM (`Off`)** | Ngưỡng năng lượng tối thiểu để tinh thể thức tỉnh. |
| **`CurrentCharge`** & **`IsAwakened`** | `Integer` & `Boolean` | `0` & `false` | 😌 **NHẮM (`Off`)** | **Trạng thái vận hành nội bộ** chỉ được phép tính và ghi bởi luồng `Event BeginPlay`, cấm gõ tay bừa ngoài màn chơi! |

---

### 10. Bản Vẽ Sơ Đồ Luồng Thực Thi Của `BP_TheitiBeacon` Đối Chiếu Song Song Với Code C++20 Tương Đương

Hãy đặt sơ đồ dây nối `Event Graph` của **`BP_TheitiBeacon`** nằm ngay sát đoạn code C++20 tương đương để anh thấy rõ tới từng chân tơ kẽ tóc dòng điện trắng đi đường nào:

```mermaid
flowchart LR
    Start["[1] Event BeginPlay"]
    Br1{"[2] Branch: IsNearMyceliumRoot?"}
    SetTrue["[3A] Nhánh True: Set CurrentCharge = Clamp(InitialCharge + MyceliumBoostBonus, 0, 100)"]
    SetFalse["[3B] Nhánh False: Set CurrentCharge = Clamp(InitialCharge - OutsideDecayPenalty, 0, 100)"]
    FuncEval{"[4] Function UpdateAwakenedState -> Branch: CurrentCharge >= ActivationThreshold?"}
    Awake["[5A] Nhánh True: Set IsAwakened = true -> Set Actor Scale 3D (1.0, 1.0, 1.6)"]
    Dormant["[5B] Nhánh False: Set IsAwakened = false -> Set Actor Scale 3D (0.8, 0.8, 0.7)"]
    PrintLog["[6] Print String: In trạng thái + BeaconId + CurrentCharge lên màn hình!"]

    Start -- "Exec Trắng" --> Br1
    Br1 -- "True" --> SetTrue
    Br1 -- "False" --> SetFalse
    SetTrue -- "Hội tụ Exec Trắng" --> FuncEval
    SetFalse -- "Hội tụ Exec Trắng" --> FuncEval
    FuncEval -- "True" --> Awake --> PrintLog
    FuncEval -- "False" --> Dormant --> PrintLog
```

Và nếu viết chính đồ thị `6` trạm trên bằng C++20 mà anh đã học suốt 40 bài đầu, nó chỉ đơn giản và trong vắt đúng **`18` dòng code** này:

```cpp
// Ban dich 1-1 tu do thi Event Graph cua BP_TheitiBeacon sang C++20:
void BeginPlay() {
    if (IsNearMyceliumRoot) {
        CurrentCharge = std::clamp(InitialCharge + MyceliumBoostBonus, 0, 100);
    } else {
        CurrentCharge = std::clamp(InitialCharge - OutsideDecayPenalty, 0, 100);
    }

    // Goi ham Blueprint Function: UpdateAwakenedState()
    if (CurrentCharge >= ActivationThreshold) {
        IsAwakened = true;
        SetActorScale3D({1.0, 1.0, 1.6});
        PrintString("[AWAKENED] " + BeaconId + " | Charge=" + std::to_string(CurrentCharge));
    } else {
        IsAwakened = false;
        SetActorScale3D({0.8, 0.8, 0.7});
        PrintString("[DORMANT] " + BeaconId + " | Charge=" + std::to_string(CurrentCharge));
    }
}
```

> 💡 **Khoảnh khắc "Giác Ngộ" (*Awakening*) của Bài 043:**
> Anh nhìn kỹ điểm hội tụ từ `[3A]` và `[3B]` đi chung vào `[4]` trên sơ đồ Mermaid xem! Trong C++, khi khối `if { ... } else { ... }` đầu tiên khép dấu ngoặc nhọn `}`, luồng chạy tự động chảy tiếp xuống câu `if (CurrentCharge >= ActivationThreshold)` bên dưới. Trong Blueprint, sự "khép ngoặc nhọn chảy xuống dòng tiếp theo" đó chính là thao tác **kéo cả chân trắng đầu ra của `[3A]` LẪN chân trắng đầu ra của `[3B]` cắm chung vào chân trắng đầu vào của Node `[4]`**!

---

### 11. Bảng Truy Vết Luồng Thực Thi Từng Bước (*Execution & State Mutation Trace*) Trên Hai Bản Thể Trong Cùng Màn Chơi

Giả sử trong hầm `Lvl_DevourerShelter_01`, anh kéo 2 bản thể từ cùng khuôn `BP_TheitiBeacon` ra đặt:
- **Bản thể 1 (`TheitiBeacon_Hub` đặt cạnh `MyceliumNode_Hub_01`):** Giữ mặc định `BeaconId = "TH-HUB-01"`, `InitialCharge = 40`, `IsNearMyceliumRoot = true`.
- **Bản thể 2 (`TheitiBeacon_EastExit` đặt xa rễ ở cửa Đông):** Ghi đè trên bảng `Details`: `BeaconId = "TH-EAST-02"`, `InitialCharge = 40`, **`IsNearMyceliumRoot = false`**.

Hãy lần theo từng bước chạy khi anh bấm **`Play (Alt + P)`**:

| Thứ tự chạy | Trạm `Impure Node` nhận dòng điện trắng | Các `Pure Node` xanh lá được kéo tính ngay lúc đó | Trạng thái biến thay đổi trên **`TheitiBeacon_Hub`** (`NearRoot = true`) | Trạng thái biến thay đổi trên **`TheitiBeacon_EastExit`** (`NearRoot = false`) |
| :---: | :--- | :--- | :--- | :--- |
| **Bước 1** | `Event BeginPlay` | *(Không có)* | Chưa đổi dữ liệu (`CurrentCharge = 0`, `IsAwakened = false`). | Chưa đổi dữ liệu (`CurrentCharge = 0`, `IsAwakened = false`). |
| **Bước 2** | `Branch (NearRoot)` | `Get IsNearMyceliumRoot` | Đọc ra `true` -> Bẻ dòng điện sang chân **`True`**. | Đọc ra `false` -> Bẻ dòng điện sang chân **`False`**. |
| **Bước 3** | `Set CurrentCharge` | `Get InitialCharge`, `+/-`, `Clamp(0, 100)` | Tính `Clamp(40 + 25, 0, 100) = 65` -> **`CurrentCharge: 0 -> 65`**! *(Trạm `[3B]` không bao giờ chạy!)* | Tính `Clamp(40 - 15, 0, 100) = 25` -> **`CurrentCharge: 0 -> 25`**! *(Trạm `[3A]` không bao giờ chạy!)* |
| **Bước 4** | `Branch (>= Threshold)` | `Get CurrentCharge >= Get ActivationThreshold (50)` | Đọc `CurrentCharge` **mới (`65`)** `>= 50` -> `true`! | Đọc `CurrentCharge` **mới (`25`)** `>= 50` -> `false`! |
| **Bước 5** | `Set IsAwakened` & `Set Actor Scale 3D` | Hằng vector tỷ lệ | **`IsAwakened: false -> true`**, cột tinh thể vươn cao lên **`Scale.Z = 1.6`**! | **`IsAwakened` giữ `false`**, cột tinh thể co thấp xuống **`Scale.Z = 0.7`**! |
| **Bước 6** | `Print String` | Nối chuỗi `Append` + đổi `Int -> String` | In lên màn hình: **`[AWAKENED] TH-HUB-01 \| Charge=65`** | In lên màn hình: **`[DORMANT] TH-EAST-02 \| Charge=25`** |

---

### 12. Hai Cách Tạo Biến Thể Đơn Giản (*Simple Variants*) Mà Không Bao Giờ Copy-Paste Trùng Lặp Đồ Thị Logic!

Một yêu cầu thực tế luôn xuất hiện khi làm game là: *"Ngoài loại tinh thể `Theiti` bình thường (`InitialCharge = 40`), tôi muốn có thêm loại **Tinh Thể `Theiti` Cổ Đại (`Ancient Theiti`)** giàu năng lượng bẩm sinh (`InitialCharge = 85`, ngưỡng thức tỉnh cao hơn `ActivationThreshold = 60`), đặt ở 15 vị trí khắp 3 màn chơi mà không cần gõ lại số `85` mười lăm lần, cũng TUYỆT ĐỐI KHÔNG copy-paste lại đồ thị 10 node!"*

Trong Unreal Engine, anh có **2 cấp độ tạo biến thể cực sạch** tùy theo quy mô sử dụng:

| Cấp độ biến thể | Cách thực hiện trong Editor | Khi nào dùng cách này? | Điều gì xảy ra khi mai mốt anh sửa công thức dây nối trong `BP_TheitiBeacon` gốc? |
| :--- | :--- | :--- | :--- |
| **Cách 1: Biến thể trên từng `Instance` (*Instance Property Override*)** | Kéo `BP_TheitiBeacon` ra màn chơi, chỉnh riêng các ô biến mở con mắt (`InitialCharge`, `IsNearMyceliumRoot`) trên bảng `Details` của bản thể đó. | Khi chỉ có `1–2` cột mốc cá biệt trong riêng màn chơi hiện tại cần con số hơi khác thường. | Bản thể đó dùng chung đồ thị của `BP_TheitiBeacon` nên **tự động hưởng lợi từ luật mới ngay lập tức**! |
| **Cách 2: Biến thể Khuôn Con (*Child Blueprint Class* — Kế thừa chuẩn Bài 031!)** ⭐ | Trong `Content Browser`, **bấm chuột phải vào `BP_TheitiBeacon` -> chọn `Create Child Blueprint Class`** -> đặt tên **`BP_TheitiBeacon_Ancient`**. Mở khuôn con này lên, tab `Event Graph` gần như trống trơn (vì đã thừa hưởng `100%` dây nối của cha!), anh **chỉ việc đổi `Class Defaults`: `InitialCharge = 85`, `ActivationThreshold = 60`** rồi `Compile & Save`! | Khi anh muốn đúc ra một **chủng loại vật thể con có tên riêng** để kéo thả hàng chục lần ở nhiều màn chơi khác nhau! *(Mở đường trực tiếp cho Bài 055: Lớp cha C++ + các khuôn con Blueprint!).* | Vì `BP_TheitiBeacon_Ancient` kế thừa từ cha, sửa 1 chỗ trên đồ thị của cha là **cả họ tinh thể thường lẫn tinh thể cổ đại đều tự cập nhật đồng bộ 100%** (không dính họa nhân bản code *Copy-Paste*!). |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Với khuôn con **`BP_TheitiBeacon_Ancient`** vừa tạo bằng *Create Child Blueprint Class* ở trên (`InitialCharge = 85`, `MyceliumBoostBonus = 25`, `OutsideDecayPenalty = 15`, `ActivationThreshold = 60`), nếu anh kéo 1 bản thể của nó đặt ở **ngoài vùng rễ (`IsNearMyceliumRoot = false`)** rồi bấm `Play`:
> Hỏi: Node nhánh nào (`[3A]` hay `[3B]`) chạy trước, giá trị `CurrentCharge` bằng bao nhiêu, và cuối cùng cột tinh thể cổ đại này rơi vào trạng thái **`[AWAKENED]`** hay **`[DORMANT]`**?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> 1. Vì `IsNearMyceliumRoot == false`, Node `Branch` đầu tiên rẽ dòng thực thi trắng sang nhánh `False` -> **Trạm `[3B]` chạy** và tính `CurrentCharge = Clamp(85 - 15, 0, 100) = 70`.
> 2. Tiếp theo dòng thực thi trắng chảy vào trạm kiểm tra ngưỡng `[4]`: so sánh `CurrentCharge (70) >= ActivationThreshold (60)` trả về **`true`**!
> 3. Kết quả: Dù đứng ngoài vùng rễ bị bòn rút `-15` năng lượng, nhờ trữ lượng gốc dồi dào, tinh thể cổ đại vẫn vượt ngưỡng `60` và rẽ vào nhánh **`[5A] [AWAKENED]`** (`IsAwakened = true`, `Scale.Z = 1.6`)!
> </details>

---

# CHẶNG 4 — PHẦN IV. GỠ LỖI TRỰC QUAN TRÊN ĐỒ THỊ BLUEPRINT (*VISUAL DEBUGGING*), SỬA NHÁNH THỰC TẾ & 6 CÁI BẪY KINH ĐIỂN

### 13. Nhìn Tận Mắt `"Dòng Điện Sáng Cam"` & Đặt Điểm Dừng `Breakpoint (F9)` Ngay Trên Đồ Thị Node!

Ở **Bài 015 và Bài 032**, anh đã thấy sức mạnh tuyệt đối của việc đặt **Breakpoint** trong Debugger để bước từng dòng thay vì ngồi đoán mò.
Tin vui lớn cho anh: **Blueprint Editor tích hợp sẵn một bộ Visual Debugger trực quan bậc nhất thế giới game!**

Khi anh muốn tận mắt thấy dòng điện chạy vào nhánh `True` hay nhánh `False` của một cột mốc cụ thể ngoài màn chơi:
1. Thu gọn cửa sổ `Blueprint Editor` đặt nằm cạnh cửa sổ `Viewport` chính (hoặc kéo sang màn hình phụ nếu có 2 màn hình).
2. Trên thanh công cụ phía trên của `Blueprint Editor`, tìm ô chọn **`Debug Object`** (nằm cạnh nút `Play`): khi đang chạy `Play (Alt + P)`, bấm vào ô này để chọn đúng tên bản thể ngoài màn chơi mà anh muốn soi (ví dụ chọn `TheitiBeacon_EastExit`) -> anh sẽ thấy **các sợi dây trắng vừa có dòng điện chạy qua phát sáng màu cam rực rỡ**!
3. **Đặt Điểm Dừng `Breakpoint` (`F9`) và Soi Giá Trị Biến (`Watch This Value`):**
   - Click chọn bất kỳ `Impure Node` nào (ví dụ Node `Branch` kiểm tra ngưỡng `>= ActivationThreshold`) rồi nhấn phím **`F9`** -> một **chấm tròn màu đỏ** xuất hiện ngay góc trái trên của Node đó!
   - Khi anh bấm **`Play`**, ngay khoảnh khắc dòng điện trắng vừa chạm tới Node có chấm đỏ, **toàn bộ trò chơi lập tức tạm dừng đóng băng**, màn hình tự động nhảy vào đúng Node đó với mũi tên đỏ lớn chỉ trên đầu!
   - Lúc đang đóng băng này, anh chỉ cần **rê con trỏ chuột đặt lên bất kỳ chân tròn dữ liệu (`Data Pin`) nào** (hoặc chuột phải vào chân dữ liệu chọn **`Watch this value`**): một khung bong bóng hiện ra ngay lập tức cho anh thấy con số sống trong RAM (`CurrentCharge = 25`, `ActivationThreshold = 50`, kết quả `>=` là `false`)! Bấm `Step (F10)` để nhảy sang Node kế tiếp hoặc `Resume` để chạy tiếp, bấm lại `F9` để gỡ chấm đỏ khi đã kiểm xong!

---

### 14. Thực Hành Tự Tay Sửa Một Nhánh Điều Kiện (*Modifying a Branch*) — Kiểm Chứng Toàn Quyền Điều Khiển Luồng Chạy

Để đáp ứng trọn vẹn mục tiêu thực hành của Bài 043 (*"Anh theo luồng node và sửa một nhánh"*), sau khi đồ thị gốc chạy đúng, chúng ta không bao giờ dừng ở việc nối theo mẫu có sẵn mà sẽ **chủ động mổ sửa nhánh `False` (nhánh ngoài vùng rễ)** để kiểm chứng khả năng làm chủ dữ liệu:

- **Luật cũ ở nhánh `False` (`IsNearMyceliumRoot == false`):**
  Mọi cột mốc ngoài vùng rễ đều bị trừ cố định `OutsideDecayPenalty = 15` (`40 - 15 = 25`).
- **Luật mới anh tự tay nâng cấp ở nhánh `False`:**
  Trong thế giới *Prototype of Devourer*, nếu một cột mốc ngoài vùng rễ bị tổn thương nặng đến mức sau khi trừ suy hao mà **`CurrentCharge == 0`**, ngoài trạng thái ngủ đông thông thường nó phải cảnh báo nguy cơ vỡ vụn tinh thể **`"[SHATTERED-ZERO] "`**!
  1. Anh nâng mức suy hao `OutsideDecayPenalty` từ `15` lên **`30`** (hoặc thử đặt `InitialCharge` của `TheitiBeacon_EastExit` ngoài màn chơi xuống `20` để `20 - 30` bị `Clamp` ép về đúng **`0`**!).
  2. Tại nhánh `False` của trạm kiểm tra ngưỡng `[4]`, anh chèn thêm một Node `Branch` nhỏ kiểm tra `CurrentCharge == 0`: nếu `True` thì in dòng chữ màu đỏ rực `"[SHATTERED-ZERO] ..."` thay vì màu cam `[DORMANT]`!
  3. Bấm **`Compile` (`✅`) -> `Save` -> `Play`**: Nhìn dòng thông báo trên màn hình đổi từ `[DORMANT] ... Charge=25` sang `[SHATTERED-ZERO] ... Charge=0` đúng 100% theo ý anh vừa thiết kế!

---

### 15. Ba Thói Quen Giữ Đồ Thị Sạch Như Code C++ Chuẩn (Chống Họa `"Mạng Nhện Spaghetti"`)

Người mới dùng Blueprint rất hay kéo dây chằng chịt đè ngang qua mặt các Node như ổ dây điện rối. Hãy tập ngay **4 thao tác tay cực nhanh** của lập trình viên chuyên nghiệp ngay từ đồ thị đầu tiên:

| Thao tác tay trên `Event Graph` | Tổ hợp phím / Chuột | Giá trị kỹ thuật |
| :--- | :--- | :--- |
| **1. Ngắt nhanh một sợi dây nối sai** | Giữ **`Alt` + Click chuột trái** vào đầu chân Pin | Cắt đứt sợi dây ngay lập tức trong `0.2` giây (khỏi cần chuột phải mở menu *Break Link*!). |
| **2. Chuyển phích cắm sang lỗ Pin khác** | Giữ **`Ctrl` + Kéo chuột trái** từ đầu Pin cũ sang Pin mới | Rút toàn bộ chùm dây đang cắm ở chân `True` chuyển sang cắm vào chân `False` chỉ bằng 1 cú kéo! |
| **3. Bẻ góc dây gọn gàng (*Reroute Node*)** | **Nháy đúp chuột trái** lên giữa một sợi dây | Tạo một nút neo tròn nhỏ để dẫn đường dây đi vòng bên dưới các Node thay vì cắt ngang mặt chữ! |
| **4. Đóng khung chú thích (*Comment Box*)** | Quét chọn cụm Node -> nhấn phím **`C`** | Tạo khung nền mờ có tiêu đề rõ ràng (ví dụ: `"1. Tinh nang luong khoi dau theo vung re"`), kéo khung đi đâu cả cụm Node đi theo đó! *(Và hễ một cụm vượt quá `8–10` Node làm chung 1 việc, hãy gom thành một **`Function`** ở bảng `My Blueprint`!).* |

---

### 16. Bảng Cấp Cứu Nhanh `6` Cái Bẫy Kinh Điển Khi Mới Học Nối Blueprint

| Triệu chứng gặp phải khi bấm `Play` | Thủ phạm cơ học thật sự | Thao tác sửa chuẩn trong `10` giây |
| :--- | :--- | :--- |
| **1. Đã xếp đủ nút Cộng/Trừ và `Set Variable` rất đẹp, nhưng bấm `Play` biến vẫn bằng `0` như chưa hề chạy!** | **Quên nối sợi dây thực thi màu trắng (`Execution Wire` `▷`)** đi qua nút `Set Variable` -> nút `Set` trở thành *Dead Node*! | Lần theo sợi dây trắng bắt đầu từ `Event BeginPlay`, đảm bảo nó đi xuyên qua chân trắng bên trái VÀ đi ra ở chân trắng bên phải của nút `Set`! |
| **2. Vừa sửa lại số cộng hoặc nhánh `Branch`, bấm `Play` thấy game vẫn chạy... kết quả cũ rích!** | Quên bấm nút **`Compile`** trong `Blueprint Editor` (biểu tượng bánh răng vẫn còn dấu chấm hỏi màu cam `?`) hoặc chưa lưu! | Tập phản xạ tay: sửa bất kỳ cái gì trong Blueprint xong đều bấm **`Compile` (lên tích xanh `✅`) + `Ctrl + Shift + S`**! |
| **3. Màn hình bị spam hàng trăm dòng chữ chạy tuột đi mỗi giây, con số tăng vọt không phanh!** | Nối nhầm dây vào **`Event Tick`** (chạy `60–120` lần/giây) thay vì **`Event BeginPlay`** (chạy 1 lần lúc bắt đầu)! | Giữ `Alt + Click` cắt dây khỏi `Event Tick`, dùng `Ctrl + Kéo` chuyển sang cắm vào chân trắng của **`Event BeginPlay`**! |
| **4. Khi `IsNearMyceliumRoot = false`, cột mốc không in ra bất kỳ dòng `Print String` nào!** | **Nhánh bị cụt đường hội tụ:** Nối dây trắng đầu ra của trạm `[3A]` (nhánh `True`) đi tiếp sang trạm `[4]`, nhưng **bỏ trống chân trắng đầu ra của trạm `[3B]` (nhánh `False`)**! | Kéo chân trắng đầu ra bên phải của `[3B]` cắm chung vào chân trắng đầu vào bên trái của trạm `[4]` để cả hai nhánh đều đi tới bước kiểm tra ngưỡng! |
| **5. Đổi `Class Default` của `InitialCharge` từ `40` lên `75` trong Blueprint Editor, bấm `Compile` rồi mà 1 cột mốc ngoài màn chơi vẫn giữ khư khư số `40`!** | Trước đó anh đã từng gõ tay chạm vào ô `InitialCharge` trên bảng `Details` của `Instance` đó ngoài màn chơi, nên nó đang giữ **cờ ghi đè cá nhân (*Instance Override*)**! | Ra ngoài màn chơi chọn `Instance` đó, nhìn sang bảng `Details`: thấy cạnh dòng `InitialCharge` có **mũi tên cong màu vàng `Reset to Default`** -> bấm vào mũi tên vàng đó để nó nhận lại giá trị mặc định mới `75` từ khuôn Class! |
| **6. Thoát `Play` xong thấy hiện bảng báo đỏ: `"Blueprint Runtime Error: Accessed None trying to read property..."`!** | Trong Blueprint, chữ **`None`** chính là **`nullptr`** của C++ (Bài 028)! Anh tạo một biến kiểu con trỏ đối tượng (`Actor Object Reference` màu xanh dương) nhưng chưa gán nó trỏ tới vật thể nào mà đã gọi hàm trên nó! | Luôn kiểm tra biến tham chiếu đối tượng bằng nút **`Is Valid`** (có biểu tượng dấu `?` — tương đương `if (ptr != nullptr)`!) trước khi truy cập! |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> Anh mở `BP_TheitiBeacon` đổi giá trị mặc định `Class Default` của biến `InitialCharge` từ `40` thành `60`, bấm `Compile (✅)` đầy đủ. Nhưng khi bấm `Play`, cột mốc `TheitiBeacon_01` đặt sẵn từ hôm qua ngoài màn chơi vẫn tính theo số cũ `40`, trong khi kéo một cột mốc mới tinh `TheitiBeacon_02` từ `Content Browser` ra thì nhận đúng số `60`!
> Dựa vào Bẫy số 5 ở bảng trên, vì sao `TheitiBeacon_01` vẫn giữ số `40` và làm thế nào xóa bỏ ghi đè đó trong 1 cú click?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> - **Nguyên nhân:** Trên bản thể cũ `TheitiBeacon_01`, ô `InitialCharge` đã từng bị chỉnh tay ngoài màn chơi nên Unreal đánh dấu thuộc tính đó là **bản ghi đè riêng của `Instance`** (ưu tiên cao hơn `Class Default` để bảo vệ thiết kế riêng của màn chơi!).
> - **Cách khôi phục trong 1 cú click:** Chọn `TheitiBeacon_01` ngoài màn chơi -> nhìn vào dòng `InitialCharge` trên bảng **`Details`** -> bấm vào biểu tượng **mũi tên cong màu vàng (`Reset to Default`)** bên phải ô số, giá trị lập tức đồng bộ về `60` theo khuôn Class!
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB — THỰC HÀNH DỰNG `BP_TheitiBeacon` TRÊN EDITOR & CÔNG CỤ C++20 MÔ PHỎNG MÁY ẢO BLUEPRINT (`16/16 PASS`)

### 17. Lab 01 (Thực Hành Cầm Tay Chỉ Việc Trên Máy Windows Unreal Editor): Tạo `BP_TheitiBeacon`, Nối Luồng `BeginPlay`, Sửa Nhánh & Tạo Biến Thể `Child Blueprint`

Mở màn chơi **`Lvl_DevourerShelter_01`** trong project `DevourerSandbox` (từ Bài 042) và thực hiện tuần tự **7 bước** sau:

1. **Bước 1 — Tạo `Blueprint Class` đầu tiên trong kho tài sản:**
   - Mở `Content Browser` (`Ctrl + Space`), vào thư mục `Content/Devourer/`, chuột phải tạo thư mục mới tên **`Blueprints`**.
   - Bên trong `Content/Devourer/Blueprints/`, bấm **Chuột phải vào vùng trống -> chọn `Blueprint Class`** -> trong hộp thoại *Pick Parent Class*, bấm vào nút lớn đầu tiên **`Actor`** -> đặt tên tệp là **`BP_TheitiBeacon`**.
   - Nháy đúp chuột mở `BP_TheitiBeacon` lên cửa sổ *Blueprint Editor*.
2. **Bước 2 — Gắn hình khối nón đại diện tạm trong tab `Viewport` của Blueprint:**
   - Ở góc trên bên trái bảng *Components*, bấm nút **`+ Add`** -> gõ tìm **`Cone`** (khối hình nón tĩnh) để mốc tinh thể có hình hài nhìn thấy được ngoài màn chơi *(bản chất chi tiết của cây Component ta sẽ mổ xẻ sâu ngay ở Bài 044 kế tiếp!)*.
3. **Bước 3 — Khai báo Biến & Thiết lập `Class Defaults` + Con Mắt `Instance Editable`:**
   - Chuyển sang tab **`Event Graph`**. Ở cột **`My Blueprint -> Variables`** bên trái, bấm dấu **`+`** lần lượt tạo các biến theo đúng bảng Mục 09:
     - `BeaconId` (đổi kiểu sang `String`, **bấm mở con mắt `Instance Editable` 👁️**).
     - `InitialCharge` (`Integer`, **bấm mở con mắt 👁️**).
     - `IsNearMyceliumRoot` (`Boolean`, **bấm mở con mắt 👁️**).
     - `MyceliumBoostBonus` (`Integer`, nhắm con mắt), `OutsideDecayPenalty` (`Integer`, nhắm con mắt), `ActivationThreshold` (`Integer`, nhắm con mắt).
     - `CurrentCharge` (`Integer`, nhắm con mắt), `IsAwakened` (`Boolean`, nhắm con mắt).
   - Bấm nút **`Compile`** 1 lần để mở khóa ô *Default Value*, rồi lần lượt click từng biến gõ giá trị mặc định: `BeaconId = "TH-HUB-01"`, `InitialCharge = 40`, `IsNearMyceliumRoot = [x] (true)`, `MyceliumBoostBonus = 25`, `OutsideDecayPenalty = 15`, `ActivationThreshold = 50`, `CurrentCharge = 0`, `IsAwakened = [ ] (false)`.
4. **Bước 4 — Nối luồng thực thi từ `Event BeginPlay` (Đúng sơ đồ Mục 10):**
   - Từ chân trắng `▷` của **`Event BeginPlay`**, kéo ra vùng trống gõ **`Branch`** (hoặc `B + Click`). Giữ `Ctrl` kéo biến `IsNearMyceliumRoot` thả nối vào chân đỏ `Condition` của `Branch`.
   - **Nhánh `True`:** Giữ `Alt` kéo `CurrentCharge` ra tạo nút `Set CurrentCharge` nối với chân trắng `True`. Kéo `Get InitialCharge` + `Get MyceliumBoostBonus` vào nút cộng **`+`** -> nối qua **`Clamp (Integer)`** (`Min = 0`, `Max = 100`) -> cắm vào chân số xanh ngọc của `Set CurrentCharge`.
   - **Nhánh `False`:** Tạo nút `Set CurrentCharge` thứ hai nối với chân trắng `False`. Lấy `Get InitialCharge` trừ **`-`** `Get OutsideDecayPenalty` -> qua **`Clamp (Integer)`** (`0..100`) -> cắm vào nút `Set CurrentCharge` thứ hai.
   - **Điểm hội tụ kiểm tra ngưỡng:** Kéo **cả hai** chân trắng đầu ra của 2 nút `Set CurrentCharge` cắm chung vào một nút **`Branch`** thứ hai. Nối điều kiện `Get CurrentCharge >= Get ActivationThreshold` vào chân đỏ `Condition` của `Branch` thứ hai này:
     - Nhánh `True`: `Set IsAwakened = [x]` -> `Set Actor Scale 3D (1.0, 1.0, 1.6)` -> `Print String` (dùng nút `Append` ghép `"[AWAKENED] "`, `BeaconId`, `" | Charge="`, `CurrentCharge`, chọn `Text Color` màu xanh ngọc, `Duration = 8.0`).
     - Nhánh `False`: `Set IsAwakened = [ ]` -> `Set Actor Scale 3D (0.8, 0.8, 0.7)` -> `Print String` (ghép `"[DORMANT] "`, `BeaconId`, `" | Charge="`, `CurrentCharge`, chọn `Text Color` màu cam, `Duration = 8.0`).
   - Bấm **`Compile` (`✅`)** và **`Save`**!
5. **Bước 5 — Đặt 2 Bản Thể Đối Lập Vào Hầm `Lvl_DevourerShelter_01` Và Bấm `Play`:**
   - Kéo `BP_TheitiBeacon` từ `Content Browser` đặt cạnh hạch rễ trung tâm `MyceliumNode_Hub_01` (giữ mặc định `BeaconId = "TH-HUB-01"`, `IsNearMyceliumRoot = [x]`).
   - Kéo thêm 1 bản thể thứ hai đặt ra sát cửa Đông xa vùng rễ; trên bảng **`Details`** ngoài màn chơi của bản thể thứ hai này, sửa `BeaconId = "TH-EAST-02"` và **bỏ tích `[ ] IsNearMyceliumRoot`**.
   - Bấm **`Play (Alt + P)`**: Quan sát góc trái trên màn hình hiện ngay 2 dòng log `[AWAKENED] TH-HUB-01 | Charge=65` và `[DORMANT] TH-EAST-02 | Charge=25`, đồng thời nhìn ngoài không gian 3D thấy mốc gần rễ vươn cao `1.6 m` còn mốc cửa Đông co nhỏ xuống `0.7 m`!
6. **Bước 6 — Thử Sửa Nhánh `False` & Soi `Breakpoint (F9)`:**
   - Bấm `Esc` dừng `Play`. Quay vào `BP_TheitiBeacon`, thử nâng `OutsideDecayPenalty` lên `30` (hoặc thêm nhánh báo `[SHATTERED-ZERO]` khi `CurrentCharge == 0` như Mục 14), đặt `Breakpoint (F9)` tại nút `Branch` kiểm tra ngưỡng -> `Compile` -> `Play` để tận mắt rê chuột đọc con số trên từng chân Pin rồi gỡ `F9`!
7. **Bước 7 — Tạo Biến Thể Khuôn Con `BP_TheitiBeacon_Ancient` Trong 30 Giây:**
   - Trong `Content Browser`, chuột phải vào `BP_TheitiBeacon` -> **`Create Child Blueprint Class`** -> đặt tên **`BP_TheitiBeacon_Ancient`**.
   - Mở `BP_TheitiBeacon_Ancient` lên, bấm nút **`Class Defaults`** trên thanh công cụ, sửa `BeaconId = "TH-ANCIENT"`, `InitialCharge = 85`, `ActivationThreshold = 60` -> `Compile & Save`.
   - Kéo `BP_TheitiBeacon_Ancient` đặt ra ngoài vùng rễ ở cửa Đông (bỏ tích `IsNearMyceliumRoot`), bấm `Play` chứng kiến tinh thể cổ đại vẫn tự thức tỉnh vươn cao với mức năng lượng `85 - 30 = 55` (nếu phạt `30` thì `< 60` ngủ đông, còn trả phạt về `15` thì `85 - 15 = 70 >= 60` thức tỉnh rực rỡ!) -> bấm `Esc` và **`Ctrl + Shift + S` (`Save All`)**!

---

### 18. Lab 02 (Mã Nguồn C++20 Kiểm Chứng Thực Tế `16/16 PASS`): Bộ Công Cụ `Devourer Blueprint Execution & Variant Simulator`

Bộ công cụ C++20 gồm **3 file** dưới đây mô hình hóa chính xác toàn bộ cơ chế vận hành của máy ảo Blueprint trên lớp `BP_TheitiBeacon`:
- Tách bạch rõ **`TheitiBeaconClassDefaults`** (khuôn `Blueprint Class` + trạng thái biên dịch `CompiledUpToDate` / `DirtyNeedsCompile` / `CompileErrorUnconnectedPin`), **`CreateChildBlueprintDefaults`** (khuôn con kế thừa đồ thị cha) và **`TheitiBeaconInstance`** (từng bản thể ngoài màn chơi có cờ ghi đè `Instance-Editable` riêng!).
- Xuất bản ghi nhật ký truy vết từng bước (**`ExecutionTraceStep`**) chứng minh thứ tự **Đẩy dây trắng từ Trái sang Phải — Kéo dây màu `Pure Node` ngay tại thời điểm chạy**, đồng thời tái hiện trực tiếp lỗi kinh điển **quên nối dây thực thi trắng làm `Set CurrentCharge` biến thành *Dead Code*** (`CA-11`)!

#### File 1/3: `bp_execution_simulator.h`

```cpp
#ifndef POA43_BP_EXECUTION_SIMULATOR_H
#define POA43_BP_EXECUTION_SIMULATOR_H

#include <string>
#include <vector>

namespace devourer::bp_sim {

enum class CompileState {
    DirtyNeedsCompile,
    CompiledUpToDate,
    CompileErrorUnconnectedPin
};

// Represents the Blueprint Class Asset in Content Browser (e.g. BP_TheitiBeacon)
struct TheitiBeaconClassDefaults {
    std::string className{"BP_TheitiBeacon"};
    std::string defaultBeaconId{"TH-BEACON-DEFAULT"};
    int defaultInitialCharge{40};
    int defaultMyceliumBoost{25};
    int defaultOutsideDecayPenalty{15};
    bool defaultIsNearMyceliumRoot{true};
    int defaultActivationThreshold{50};

    // Simulates common beginner graph wiring mistakes
    bool wireSetChargeExecPin{true};
    bool wireAwakenBranchConditionPin{true};
    CompileState compileState{CompileState::CompiledUpToDate};
};

// Represents one Instance placed inside Level (Outliner), inheriting Class Defaults
// unless specific Instance-Editable properties are overridden on Details panel!
struct TheitiBeaconInstance {
    std::string outlinerLabel{};
    const TheitiBeaconClassDefaults* blueprintClass{nullptr};

    // Instance-editable overrides (eye icon OPEN in Blueprint)
    bool overrideBeaconId{false};
    std::string instanceBeaconId{};

    bool overrideInitialCharge{false};
    int instanceInitialCharge{0};

    bool overrideIsNearMyceliumRoot{false};
    bool instanceIsNearMyceliumRoot{true};

    // Internal runtime state variables (eye icon CLOSED - protected state)
    int currentCharge{0};
    bool isAwakened{false};
    double visualScaleZ{1.0};
    std::string lastPrintedScreenMessage{};
};

struct ExecutionTraceStep {
    int stepOrder{0};
    std::string nodeName{};
    std::string evaluatedPureInputs{};
    std::string mutatedStateSummary{};
};

struct BeginPlayRunReport {
    bool executed{false};
    std::string abortReason{};
    std::vector<ExecutionTraceStep> traceLog{};
};

// Creates a Child Blueprint Class preset inheriting parent's graph & rules
// while customizing specific Class Defaults (e.g. BP_TheitiBeacon_Ancient)
TheitiBeaconClassDefaults CreateChildBlueprintDefaults(
    const TheitiBeaconClassDefaults& parentClass,
    const std::string& childClassName,
    int childDefaultInitialCharge,
    int childDefaultThreshold);

// Compiles the Blueprint Class graph, catching disconnected required pins
CompileState CompileBlueprintClass(TheitiBeaconClassDefaults& bpClass);

// Resolves effective property values before BeginPlay runs (Instance Override vs Class Default)
std::string ResolveEffectiveBeaconId(const TheitiBeaconInstance& instance);
int ResolveEffectiveInitialCharge(const TheitiBeaconInstance& instance);
bool ResolveEffectiveIsNearRoot(const TheitiBeaconInstance& instance);

// Simulates Unreal Engine firing Event BeginPlay on one Level Instance
BeginPlayRunReport TriggerEventBeginPlay(TheitiBeaconInstance& instance);

} // namespace devourer::bp_sim

#endif // POA43_BP_EXECUTION_SIMULATOR_H
```

#### File 2/3: `bp_execution_simulator.cpp`

```cpp
#include "bp_execution_simulator.h"

#include <algorithm>

namespace devourer::bp_sim {

TheitiBeaconClassDefaults CreateChildBlueprintDefaults(
    const TheitiBeaconClassDefaults& parentClass,
    const std::string& childClassName,
    int childDefaultInitialCharge,
    int childDefaultThreshold) {
    TheitiBeaconClassDefaults child{parentClass};
    child.className = childClassName;
    child.defaultInitialCharge = childDefaultInitialCharge;
    child.defaultActivationThreshold = childDefaultThreshold;
    return child;
}

CompileState CompileBlueprintClass(TheitiBeaconClassDefaults& bpClass) {
    if (!bpClass.wireAwakenBranchConditionPin) {
        bpClass.compileState = CompileState::CompileErrorUnconnectedPin;
        return bpClass.compileState;
    }
    bpClass.compileState = CompileState::CompiledUpToDate;
    return bpClass.compileState;
}

std::string ResolveEffectiveBeaconId(const TheitiBeaconInstance& instance) {
    if (instance.overrideBeaconId) {
        return instance.instanceBeaconId;
    }
    if (instance.blueprintClass != nullptr) {
        return instance.blueprintClass->defaultBeaconId;
    }
    return "INVALID";
}

int ResolveEffectiveInitialCharge(const TheitiBeaconInstance& instance) {
    if (instance.overrideInitialCharge) {
        return instance.instanceInitialCharge;
    }
    if (instance.blueprintClass != nullptr) {
        return instance.blueprintClass->defaultInitialCharge;
    }
    return 0;
}

bool ResolveEffectiveIsNearRoot(const TheitiBeaconInstance& instance) {
    if (instance.overrideIsNearMyceliumRoot) {
        return instance.instanceIsNearMyceliumRoot;
    }
    if (instance.blueprintClass != nullptr) {
        return instance.blueprintClass->defaultIsNearMyceliumRoot;
    }
    return false;
}

BeginPlayRunReport TriggerEventBeginPlay(TheitiBeaconInstance& instance) {
    BeginPlayRunReport report{};
    if (instance.blueprintClass == nullptr) {
        report.abortReason = "Missing Blueprint Class reference (nullptr)";
        return report;
    }

    const TheitiBeaconClassDefaults& bp{*instance.blueprintClass};
    if (bp.compileState == CompileState::CompileErrorUnconnectedPin) {
        report.abortReason = "Blueprint has compile error (unconnected required pin)";
        return report;
    }
    if (bp.compileState == CompileState::DirtyNeedsCompile) {
        report.abortReason = "Blueprint is Dirty (?): must click Compile before Play";
        return report;
    }

    int stepCounter{0};
    auto recordStep = [&](const std::string& node,
                          const std::string& pureInputs,
                          const std::string& mutation) {
        ++stepCounter;
        report.traceLog.push_back({stepCounter, node, pureInputs, mutation});
    };

    const std::string beaconId{ResolveEffectiveBeaconId(instance)};
    const int initialCharge{ResolveEffectiveInitialCharge(instance)};
    const bool nearRoot{ResolveEffectiveIsNearRoot(instance)};

    // Step 1: Red Event Node fires execution wire
    recordStep(
        "Event BeginPlay",
        "(Engine Entry Point)",
        "No data changed; fires white Execution Wire -> Branch_NearRoot");

    // Step 2: Branch_NearRoot pulls pure boolean pin IsNearMyceliumRoot
    recordStep(
        "Branch (Check IsNearMyceliumRoot)",
        "Get IsNearMyceliumRoot -> " + std::string{nearRoot ? "true" : "false"},
        nearRoot ? "Routes Execution Wire to [True] output pin"
                 : "Routes Execution Wire to [False] output pin");

    // Step 3: Set CurrentCharge (ONLY executes if white Execution Pin is wired!)
    if (bp.wireSetChargeExecPin) {
        const int oldCharge{instance.currentCharge};
        int rawComputed{0};
        std::string pureExpr{};
        if (nearRoot) {
            rawComputed = initialCharge + bp.defaultMyceliumBoost;
            pureExpr = "Clamp(" + std::to_string(initialCharge) + " + " +
                       std::to_string(bp.defaultMyceliumBoost) + ", 0, 100)";
        } else {
            rawComputed = initialCharge - bp.defaultOutsideDecayPenalty;
            pureExpr = "Clamp(" + std::to_string(initialCharge) + " - " +
                       std::to_string(bp.defaultOutsideDecayPenalty) + ", 0, 100)";
        }
        instance.currentCharge = std::clamp(rawComputed, 0, 100);
        recordStep(
            nearRoot ? "Set CurrentCharge (True Branch)"
                     : "Set CurrentCharge (False Branch)",
            pureExpr + " -> " + std::to_string(instance.currentCharge),
            "CurrentCharge: " + std::to_string(oldCharge) + " -> " +
                std::to_string(instance.currentCharge));
    } else {
        // Classic beginner trap: pure math nodes connected to Set node,
        // but white Execution Wire bypassed Set node!
        recordStep(
            "(SKIPPED Dead Node: Set CurrentCharge)",
            "Pure math NOT pulled because white Execution Pin was left unwired!",
            "CurrentCharge remains unchanged at " +
                std::to_string(instance.currentCharge));
    }

    // Step 4: Blueprint Function EvaluateAwakenedThreshold (Branch >= Threshold)
    const bool meetsThreshold{
        instance.currentCharge >= bp.defaultActivationThreshold};
    recordStep(
        "Function: EvaluateAwakenedState -> Branch (>= Threshold)",
        "Get CurrentCharge(" + std::to_string(instance.currentCharge) +
            ") >= ActivationThreshold(" +
            std::to_string(bp.defaultActivationThreshold) + ") -> " +
            (meetsThreshold ? "true" : "false"),
        meetsThreshold ? "Routes Execution Wire to [True: Awaken]"
                       : "Routes Execution Wire to [False: Dormant]");

    // Step 5: Mutate IsAwakened + Visual Scale Z
    if (meetsThreshold) {
        instance.isAwakened = true;
        instance.visualScaleZ = 1.6;
        recordStep(
            "Set IsAwakened & Set Actor Scale 3D (Awakened)",
            "TargetScaleZ = 1.6",
            "IsAwakened -> true, Scale.Z -> 1.6");
        instance.lastPrintedScreenMessage =
            "[AWAKENED] " + beaconId + " | Charge=" +
            std::to_string(instance.currentCharge);
    } else {
        instance.isAwakened = false;
        instance.visualScaleZ = 0.7;
        recordStep(
            "Set IsAwakened & Set Actor Scale 3D (Dormant)",
            "TargetScaleZ = 0.7",
            "IsAwakened -> false, Scale.Z -> 0.7");
        instance.lastPrintedScreenMessage =
            "[DORMANT] " + beaconId + " | Charge=" +
            std::to_string(instance.currentCharge);
    }

    // Step 6: Print String output
    recordStep(
        "Print String",
        "InString = \"" + instance.lastPrintedScreenMessage + "\"",
        "Viewport HUD prints: " + instance.lastPrintedScreenMessage);

    report.executed = true;
    return report;
}

} // namespace devourer::bp_sim
```

#### File 3/3: `bp_execution_main.cpp`

```cpp
#include "bp_execution_simulator.h"

#include <cmath>
#include <iostream>
#include <string>

namespace {

using devourer::bp_sim::BeginPlayRunReport;
using devourer::bp_sim::CompileBlueprintClass;
using devourer::bp_sim::CompileState;
using devourer::bp_sim::CreateChildBlueprintDefaults;
using devourer::bp_sim::TheitiBeaconClassDefaults;
using devourer::bp_sim::TheitiBeaconInstance;
using devourer::bp_sim::TriggerEventBeginPlay;

bool NearEqual(double a, double b, double eps = 1e-4) {
    return std::fabs(a - b) <= eps;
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
    std::cout << "=== POA43 LAB 02: DEVOURER BLUEPRINT EXECUTION & VARIANT SIMULATOR ===\n";
    TestSuite suite{};

    // Base Blueprint Class: BP_TheitiBeacon
    TheitiBeaconClassDefaults baseBeaconBp{};
    baseBeaconBp.defaultBeaconId = "TH-BASE";
    baseBeaconBp.defaultInitialCharge = 40;
    baseBeaconBp.defaultMyceliumBoost = 25;
    baseBeaconBp.defaultOutsideDecayPenalty = 15;
    baseBeaconBp.defaultIsNearMyceliumRoot = true;
    baseBeaconBp.defaultActivationThreshold = 50;

    // 1. Instance inheriting 100% Class Defaults (Near Root: 40 + 25 = 65 >= 50 -> Awakened!)
    TheitiBeaconInstance hubBeacon{"TheitiBeacon_Hub", &baseBeaconBp};
    const BeginPlayRunReport hubReport{TriggerEventBeginPlay(hubBeacon)};
    suite.Expect(
        hubReport.executed &&
            hubBeacon.currentCharge == 65 &&
            hubBeacon.isAwakened &&
            NearEqual(hubBeacon.visualScaleZ, 1.6) &&
            hubBeacon.lastPrintedScreenMessage == "[AWAKENED] TH-BASE | Charge=65",
        "CA-01",
        "Instance with Class Defaults (NearRoot=true) computes 40+25=65 >= 50 and awakens");

    // 2. Verify exact deterministic execution order of the 6 nodes on Event BeginPlay
    suite.Expect(
        hubReport.traceLog.size() == 6U &&
            hubReport.traceLog[0].nodeName == "Event BeginPlay" &&
            hubReport.traceLog[1].nodeName == "Branch (Check IsNearMyceliumRoot)" &&
            hubReport.traceLog[2].nodeName == "Set CurrentCharge (True Branch)" &&
            hubReport.traceLog[5].nodeName == "Print String",
        "CA-02",
        "Traces exact left-to-right Execution Pin sequence from Event BeginPlay to Print String");

    // 3. Instance variant placed far outside Mycelium root (NearRoot overridden to false: 40 - 15 = 25 < 50)
    TheitiBeaconInstance eastExitBeacon{"TheitiBeacon_EastExit", &baseBeaconBp};
    eastExitBeacon.overrideBeaconId = true;
    eastExitBeacon.instanceBeaconId = "TH-EAST-02";
    eastExitBeacon.overrideIsNearMyceliumRoot = true;
    eastExitBeacon.instanceIsNearMyceliumRoot = false;

    const BeginPlayRunReport eastReport{TriggerEventBeginPlay(eastExitBeacon)};
    suite.Expect(
        eastReport.executed &&
            eastExitBeacon.currentCharge == 25 &&
            !eastExitBeacon.isAwakened &&
            NearEqual(eastExitBeacon.visualScaleZ, 0.7) &&
            eastExitBeacon.lastPrintedScreenMessage == "[DORMANT] TH-EAST-02 | Charge=25",
        "CA-03",
        "Outside-root Instance override routes False branch (40-15=25 < 50) into Dormant state");

    // 4. Modifying Instance B overrides never mutates Instance A or Base Blueprint Class Defaults
    suite.Expect(
        hubBeacon.currentCharge == 65 &&
            baseBeaconBp.defaultIsNearMyceliumRoot &&
            baseBeaconBp.defaultBeaconId == "TH-BASE",
        "CA-04",
        "Instance-Editable overrides on EastExit leave Hub Instance and Class Defaults untouched");

    // 5. Modifying False branch penalty rule (e.g. harsher shadow drain 15 -> 30) & re-running
    TheitiBeaconClassDefaults harshDrainBp{baseBeaconBp};
    harshDrainBp.defaultOutsideDecayPenalty = 30;
    TheitiBeaconInstance harshInstance{"TheitiBeacon_HarshTest", &harshDrainBp};
    harshInstance.overrideIsNearMyceliumRoot = true;
    harshInstance.instanceIsNearMyceliumRoot = false;
    const BeginPlayRunReport harshReport{TriggerEventBeginPlay(harshInstance)};
    suite.Expect(
        harshReport.executed && harshInstance.currentCharge == 10 && !harshInstance.isAwakened,
        "CA-05",
        "Editing False-branch penalty (15 -> 30) updates outside charge to 40-30=10 deterministically");

    // 6-7. Clamping boundaries [0, 100] on both overflow and underflow
    TheitiBeaconInstance overchargedInstance{"TheitiBeacon_Overcharge", &baseBeaconBp};
    overchargedInstance.overrideInitialCharge = true;
    overchargedInstance.instanceInitialCharge = 90; // 90 + 25 = 115 -> clamped to 100
    TriggerEventBeginPlay(overchargedInstance);
    suite.Expect(
        overchargedInstance.currentCharge == 100 && overchargedInstance.isAwakened,
        "CA-06",
        "Clamps upper energy bound (90 + 25 -> 100) safely");

    TheitiBeaconInstance depletedInstance{"TheitiBeacon_Depleted", &harshDrainBp};
    depletedInstance.overrideInitialCharge = true;
    depletedInstance.instanceInitialCharge = 10;
    depletedInstance.overrideIsNearMyceliumRoot = true;
    depletedInstance.instanceIsNearMyceliumRoot = false; // 10 - 30 = -20 -> clamped to 0
    TriggerEventBeginPlay(depletedInstance);
    suite.Expect(
        depletedInstance.currentCharge == 0 && !depletedInstance.isAwakened,
        "CA-07",
        "Clamps lower energy bound (10 - 30 -> 0) preventing negative Theiti charge");

    // 8. Exact boundary threshold check: CurrentCharge == ActivationThreshold (50 == 50 -> Awakened!)
    TheitiBeaconInstance exactThresholdInstance{"TheitiBeacon_Exact50", &baseBeaconBp};
    exactThresholdInstance.overrideInitialCharge = true;
    exactThresholdInstance.instanceInitialCharge = 25; // 25 + 25 = 50 == 50
    TriggerEventBeginPlay(exactThresholdInstance);
    suite.Expect(
        exactThresholdInstance.currentCharge == 50 && exactThresholdInstance.isAwakened,
        "CA-08",
        "Boundary CurrentCharge == 50 (>= 50) triggers Awakened branch accurately");

    // 9-10. Child Blueprint Class variant (BP_TheitiBeacon_Ancient: InitialCharge=85, Threshold=60)
    const TheitiBeaconClassDefaults ancientChildBp{
        CreateChildBlueprintDefaults(
            baseBeaconBp, "BP_TheitiBeacon_Ancient", 85, 60)};
    TheitiBeaconInstance ancientOutside{"AncientBeacon_01", &ancientChildBp};
    ancientOutside.overrideBeaconId = true;
    ancientOutside.instanceBeaconId = "TH-ANCIENT-01";
    ancientOutside.overrideIsNearMyceliumRoot = true;
    ancientOutside.instanceIsNearMyceliumRoot = false; // 85 - 15 = 70 >= 60 -> still Awakens!
    const BeginPlayRunReport ancientReport{TriggerEventBeginPlay(ancientOutside)};
    suite.Expect(
        ancientReport.executed &&
            ancientOutside.currentCharge == 70 &&
            ancientOutside.isAwakened &&
            NearEqual(ancientOutside.visualScaleZ, 1.6),
        "CA-09",
        "Child Blueprint BP_TheitiBeacon_Ancient (85-15=70 >= 60) awakens even outside root zone");

    suite.Expect(
        baseBeaconBp.defaultInitialCharge == 40 &&
            baseBeaconBp.defaultActivationThreshold == 50,
        "CA-10",
        "Creating Child Blueprint variant preserves Parent BP_TheitiBeacon Class Defaults intact");

    // 11. Classic beginner trap #1: Data wire connected, but white Execution Pin forgotten!
    TheitiBeaconClassDefaults unwiredExecBp{baseBeaconBp};
    unwiredExecBp.wireSetChargeExecPin = false;
    TheitiBeaconInstance unwiredInstance{"TheitiBeacon_DeadSetNode", &unwiredExecBp};
    const BeginPlayRunReport unwiredReport{TriggerEventBeginPlay(unwiredInstance)};
    suite.Expect(
        unwiredReport.executed &&
            unwiredInstance.currentCharge == 0 &&
            !unwiredInstance.isAwakened,
        "CA-11",
        "Demonstrates unwired white Execution Pin trap: Set CurrentCharge becomes Dead Code (stays 0)!");

    // 12-14. Classic beginner trap #2 & #3: Dirty Blueprint (?) vs Compile Error vs Recompile fix
    TheitiBeaconClassDefaults dirtyBp{baseBeaconBp};
    dirtyBp.compileState = CompileState::DirtyNeedsCompile;
    TheitiBeaconInstance dirtyInstance{"TheitiBeacon_Uncompiled", &dirtyBp};
    const BeginPlayRunReport dirtyReport{TriggerEventBeginPlay(dirtyInstance)};
    suite.Expect(
        !dirtyReport.executed &&
            dirtyReport.abortReason.find("Dirty") != std::string::npos,
        "CA-12",
        "Blocks execution when Blueprint is left Dirty (?) without clicking Compile");

    dirtyBp.wireAwakenBranchConditionPin = false;
    const CompileState brokenCompile{CompileBlueprintClass(dirtyBp)};
    const BeginPlayRunReport brokenReport{TriggerEventBeginPlay(dirtyInstance)};
    suite.Expect(
        brokenCompile == CompileState::CompileErrorUnconnectedPin &&
            !brokenReport.executed,
        "CA-13",
        "Blueprint Compiler catches broken required pin and blocks Play");

    dirtyBp.wireAwakenBranchConditionPin = true;
    const CompileState fixedCompile{CompileBlueprintClass(dirtyBp)};
    const BeginPlayRunReport fixedReport{TriggerEventBeginPlay(dirtyInstance)};
    suite.Expect(
        fixedCompile == CompileState::CompiledUpToDate &&
            fixedReport.executed &&
            dirtyInstance.currentCharge == 65,
        "CA-14",
        "Re-wiring pin and clicking Compile restores green checkmark and clean execution");

    // 15-16. Nullptr safety & trace inspection
    TheitiBeaconInstance orphanInstance{"OrphanBeacon", nullptr};
    const BeginPlayRunReport orphanReport{TriggerEventBeginPlay(orphanInstance)};
    suite.Expect(
        !orphanReport.executed && !orphanReport.abortReason.empty(),
        "CA-15",
        "Rejects Instance with missing Blueprint Class pointer safely without crashing");

    std::cout << "\n--- Sample BeginPlay Execution Trace (EastExit Outside Root) ---\n";
    for (const auto& step : eastReport.traceLog) {
        std::cout << "  Step " << step.stepOrder << " [" << step.nodeName << "] "
                  << "| Inputs: " << step.evaluatedPureInputs
                  << " => " << step.mutatedStateSummary << '\n';
    }
    suite.Expect(
        eastReport.traceLog[2].nodeName == "Set CurrentCharge (False Branch)" &&
            eastReport.traceLog[3].evaluatedPureInputs.find("25") != std::string::npos,
        "CA-16",
        "Trace log proves Set CurrentCharge completes BEFORE downstream threshold Branch reads it");

    std::cout << "-----------------------------------------------------------------------\n";
    std::cout << "SUMMARY: " << suite.passed << "/" << suite.total << " CHECKS PASSED\n";
    return (suite.passed == suite.total) ? 0 : 1;
}
```

---

### 19. Biên Dịch, Chạy Kiểm Chứng `16/16 PASS` (Debug / Release `-O2` / ASan+UBSan+LSan) & Log Đầu Ra Thực Tế

- **Lệnh biên dịch trên Windows (Developer Command Prompt for VS 2022):**
  ```text
  cl /std:c++20 /W4 /WX /EHsc bp_execution_simulator.cpp bp_execution_main.cpp /Fe:poa43_bp_sim.exe
  poa43_bp_sim.exe
  ```
- **Lệnh biên dịch & kiểm định 3 chế độ đã chạy thực nghiệm trên máy chủ GCC 13.3:**
  ```text
  g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -O0 -D_GLIBCXX_ASSERTIONS bp_execution_simulator.cpp bp_execution_main.cpp -o poa43_debug && ./poa43_debug
  g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 bp_execution_simulator.cpp bp_execution_main.cpp -o poa43_release && ./poa43_release
  g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer bp_execution_simulator.cpp bp_execution_main.cpp -o poa43_asan && ./poa43_asan
  ```
- **Kết quả xuất ra thực tế (`16/16 PASS`, kèm nhật ký truy vết 6 bước luồng chạy `BeginPlay`):**
  ```text
  === POA43 LAB 02: DEVOURER BLUEPRINT EXECUTION & VARIANT SIMULATOR ===
  [PASS] CA-01 - Instance with Class Defaults (NearRoot=true) computes 40+25=65 >= 50 and awakens
  [PASS] CA-02 - Traces exact left-to-right Execution Pin sequence from Event BeginPlay to Print String
  [PASS] CA-03 - Outside-root Instance override routes False branch (40-15=25 < 50) into Dormant state
  [PASS] CA-04 - Instance-Editable overrides on EastExit leave Hub Instance and Class Defaults untouched
  [PASS] CA-05 - Editing False-branch penalty (15 -> 30) updates outside charge to 40-30=10 deterministically
  [PASS] CA-06 - Clamps upper energy bound (90 + 25 -> 100) safely
  [PASS] CA-07 - Clamps lower energy bound (10 - 30 -> 0) preventing negative Theiti charge
  [PASS] CA-08 - Boundary CurrentCharge == 50 (>= 50) triggers Awakened branch accurately
  [PASS] CA-09 - Child Blueprint BP_TheitiBeacon_Ancient (85-15=70 >= 60) awakens even outside root zone
  [PASS] CA-10 - Creating Child Blueprint variant preserves Parent BP_TheitiBeacon Class Defaults intact
  [PASS] CA-11 - Demonstrates unwired white Execution Pin trap: Set CurrentCharge becomes Dead Code (stays 0)!
  [PASS] CA-12 - Blocks execution when Blueprint is left Dirty (?) without clicking Compile
  [PASS] CA-13 - Blueprint Compiler catches broken required pin and blocks Play
  [PASS] CA-14 - Re-wiring pin and clicking Compile restores green checkmark and clean execution
  [PASS] CA-15 - Rejects Instance with missing Blueprint Class pointer safely without crashing

  --- Sample BeginPlay Execution Trace (EastExit Outside Root) ---
    Step 1 [Event BeginPlay] | Inputs: (Engine Entry Point) => No data changed; fires white Execution Wire -> Branch_NearRoot
    Step 2 [Branch (Check IsNearMyceliumRoot)] | Inputs: Get IsNearMyceliumRoot -> false => Routes Execution Wire to [False] output pin
    Step 3 [Set CurrentCharge (False Branch)] | Inputs: Clamp(40 - 15, 0, 100) -> 25 => CurrentCharge: 0 -> 25
    Step 4 [Function: EvaluateAwakenedState -> Branch (>= Threshold)] | Inputs: Get CurrentCharge(25) >= ActivationThreshold(50) -> false => Routes Execution Wire to [False: Dormant]
    Step 5 [Set IsAwakened & Set Actor Scale 3D (Dormant)] | Inputs: TargetScaleZ = 0.7 => IsAwakened -> false, Scale.Z -> 0.7
    Step 6 [Print String] | Inputs: InString = "[DORMANT] TH-EAST-02 | Charge=25" => Viewport HUD prints: [DORMANT] TH-EAST-02 | Charge=25
  [PASS] CA-16 - Trace log proves Set CurrentCharge completes BEFORE downstream threshold Branch reads it
  -----------------------------------------------------------------------
  SUMMARY: 16/16 CHECKS PASSED
  ```

---

### 20. Bài Tự Kiểm 60 Giây Trước Khi Khép Lại Cửa Sổ `Blueprint Editor`

Khi thực hành xong Lab 01 trên máy Windows, anh tự chỉ tay lên màn hình trả lời nhanh 3 câu hỏi sau (trả lời trôi chảy là anh đã nắm chắc `100%` nội lực của Bài 043!):
1. Nhìn vào đồ thị `BP_TheitiBeacon`, chỉ theo sợi dây trắng từ `Event BeginPlay` tới `Print String`: trong một lần `Play`, có bao giờ **cả hai** nút `Set CurrentCharge` ở nhánh `True` và nhánh `False` cùng chạy trên một cột mốc không? *(Không bao giờ — `Branch` chỉ dẫn điện vào 1 trong 2 nhánh tùy giá trị `IsNearMyceliumRoot`!)*.
2. Nếu anh cắt đứt sợi dây trắng đi vào nút `Print String` ở cuối, biến `CurrentCharge` và `Scale.Z` của cột mốc có còn thay đổi đúng không? *(Vẫn thay đổi đúng 100%, vì các trạm `Set` nằm phía trước vẫn nhận đủ dòng điện trắng; chỉ riêng hành động in chữ ở cuối không chạy thôi!)*.
3. Giữa `BP_TheitiBeacon` và khuôn con `BP_TheitiBeacon_Ancient`, đồ thị nối dây thật sự nằm ở đâu? *(Nằm duy nhất ở khuôn cha `BP_TheitiBeacon`!).*

---

# CHẶNG 6 — PHẦN VI & VII. QUY TRÌNH PHỐI HỢP CÙNG AI KHI DỰNG BLUEPRINT, 8 BÀI TẬP THỰC CHIẾN & CHECKLIST NGHIỆM THU

### 21. Quy Trình Phối Hợp Cùng AI Ở Bài 043 (Cách Yêu Cầu AI Viết Bản Chỉ Dẫn Nối Node Trong Sáng & Khóa Chặt Số Lượng Node!)

Vì Blueprint là đồ thị nhị phân trên giao diện Editor, nếu anh hỏi AI chung chung *"Làm Blueprint cột năng lượng cho anh"*, AI rất dễ tuôn ra một bài văn dài lê thê hoặc chỉ dẫn một đám rừng `40–50` node rối mù khó kiểm soát.
Áp dụng kỷ luật **4 Trụ Cột của Bài 039**, hãy luôn yêu cầu AI xuất thiết kế Blueprint theo định dạng **Bảng Biến + Luồng Dây Thực Thi Từng Trạm + Mã Giả C++ Đối Chiếu**:

#### Mẫu Prompt Chuẩn Giao Việc Thiết Kế Đồ Thị Blueprint Nhỏ Cho AI
> *"Anh đang học Bài 043 (Unreal Blueprint và luồng thực thi) trên UE5, project C++ `DevourerSandbox`. Anh cần dựng một `Actor Blueprint` nhỏ tên `BP_MyceliumPulseNode` để thử nghiệm trên `Event BeginPlay`.*
> *- Hành vi & Dữ liệu: Có biến `BaseRadiusCm` (`Float`, mặc định `300.0`, mở `Instance Editable`), `IsOverloaded` (`Boolean`, mặc định `false`, mở `Instance Editable`), và biến nội bộ `EffectiveRadiusCm` (`Float`, nhắm con mắt). Khi `BeginPlay`, nếu `IsOverloaded == true` thì `EffectiveRadiusCm = BaseRadiusCm * 1.5`, ngược lại giữ bằng `BaseRadiusCm`, rồi `Print String` in tên + bán kính thực tế.*
> *- Giới hạn phạm vi (Scope Lock): Tổng số Node trên `Event Graph` tối đa không quá `10` Node; TUYỆT ĐỐI KHÔNG dùng `Event Tick`, không đụng `Level Blueprint`, không chuyển hệ thống lõi C++ của dự án sang Blueprint.*
> *- Định dạng trả lời bắt buộc:*
> *  1. Bảng khai báo biến (Tên, Kiểu/Màu Pin, Default, Instance Editable).*
> *  2. Từng bước nối dây ghi rõ `[Dây Trắng Exec]` đi từ đâu tới đâu và `(Dây Màu Data)` nối chân nào.*
> *  3. Đoạn code C++ tương đương 8 dòng để anh đối chiếu luồng dữ liệu."*

---

### 22. Bài Tập Thực Chiến (8 Bài A – H Có Đáp Án Đối Chiếu) & Checklist Nghiệm Thu Bài 043

#### Bài A (Truy vết thứ tự chạy và thời điểm định giá `Pure Node`)
Quan sát chuỗi 4 trạm nối dây thực thi trắng tuần tự từ trái sang phải trên `EventBeginPlay` của một thực thể có biến `Energy` khởi tạo mặc định bằng **`20`**:
`[1: Event BeginPlay]` `▷──▷` `[2: Print String A (đọc Get Energy)]` `▷──▷` `[3: Set Energy (nhận Pure Node: Get Energy + 35)]` `▷──▷` `[4: Print String B (đọc Get Energy)]`.

Hãy trả lời chính xác:
1. Trạm nào chạy trước, trạm nào chạy sau?
2. Dòng chữ in ra ở `Print String A` và `Print String B` lần lượt là con số nào, và phép cộng `Pure Node (Get Energy + 35)` thực sự được máy tính kéo tính ở bước số mấy?

<details>
<summary>👉 Bấm để xem lời giải Bài A</summary>

1. **Thứ tự thực thi theo dây trắng từ trái sang phải:** `[1: Event BeginPlay]` -> `[2: Print String A]` -> `[3: Set Energy]` -> `[4: Print String B]`.
2. **Giá trị dữ liệu tại từng thời điểm:**
   - Ở **Bước 2 (`Print String A`)**: Trạm `[3: Set Energy]` chưa chạy tới, nên `Get Energy` trả về giá trị khởi tạo **`20`** -> Màn hình in **`20`**.
   - Ở **Bước 3 (`Set Energy`)**: Ngay khoảnh khắc dòng điện trắng chạm vào `Set Energy`, nó mới **kéo (`pull`)** cụm `Pure Node (Get Energy + 35)` tính `20 + 35 = 55` và ghi đè biến `Energy` từ `20` thành **`55`**.
   - Ở **Bước 4 (`Print String B`)**: Nó kéo đọc `Get Energy` sau khi đã cập nhật -> Màn hình in **`55`**!
</details>

---

#### Bài B (Bắt bệnh đồ thị: Đủ dây màu nhưng thiếu dây trắng & Nhánh cụt đường hội tụ!)
Một bạn học viên dựng đồ thị kiểm tra máu khởi đầu của bào tử `BP_DuplioScout` (`BaseHP = 30`, `BonusHP = 20`, biến nội bộ `CurrentHP = 0`):
- Từ `Event BeginPlay`, dây trắng nối vào `Branch (HasArmorMutation)`.
- Ở nhánh **`True`**: dây trắng nối vào `Set CurrentHP` (nhận `BaseHP + BonusHP = 50`), nhưng **chân trắng đầu ra bên phải của nút `Set CurrentHP` này bỏ trống không nối đi đâu cả**!
- Ở nhánh **`False`**: bạn ấy nối phép gán `BaseHP (30)` bằng dây màu xanh ngọc vào nút `Set CurrentHP` thứ hai, nhưng **dây trắng từ chân `False` của `Branch` lại kéo vòng qua đầu nút `Set` đó để cắm thẳng vào nút `Print String (in CurrentHP)` ở cuối**!

Hãy truy vết xem chuyện gì xảy ra trên màn hình trong cả 2 trường hợp: (1) Khi `HasArmorMutation = true` và (2) Khi `HasArmorMutation = false`!

<details>
<summary>👉 Bấm để xem lời giải Bài B</summary>

1. **Khi `HasArmorMutation = true` (Dính lỗi cụt đường hội tụ sau nhánh `True`):**
   - Nút `Set CurrentHP` nhánh `True` có chạy nên biến `CurrentHP` trong RAM tăng đúng từ `0` lên **`50`**.
   - **NHƯNG** vì chân trắng đầu ra bên phải của nó bị bỏ trống không nối tiếp vào `Print String`, dòng điện chấm dứt ngay tại đó -> **Màn hình không in ra bất kỳ dòng chữ nào!**
2. **Khi `HasArmorMutation = false` (Dính lỗi bỏ quên chân trắng biến nút `Set` thành *Dead Node*):**
   - Dây trắng từ chân `False` nhảy cóc thẳng tới `Print String`, bỏ qua nút `Set CurrentHP` thứ hai -> nút `Set` thứ hai không bao giờ chạy, biến `CurrentHP` vẫn nằm im ở giá trị mặc định **`0`** -> **Màn hình in ra số sai là `0` (thay vì `30`)!**
</details>

---

#### Bài C (Node `Sequence` chạy tuần tự khác gì chạy song song?)
Trong Blueprint có một Node điều phối rất tiện tên là **`Sequence`** (giữ phím `S + Click chuột trái`): bên trái có 1 chân trắng đầu vào, bên phải có các chân trắng đầu ra xếp từ trên xuống dưới: `Then 0`, `Then 1`, `Then 2`.
Giả sử:
- Nhánh **`Then 0`** nối vào `Set CurrentCharge = 80`.
- Nhánh **`Then 1`** nối vào `Branch (CurrentCharge >= 50) -> Print String`.

Một người mới thắc mắc: *"Liệu `Then 0` và `Then 1` chạy đồng thời cùng lúc trên 2 luồng CPU làm `Then 1` đọc nhầm `CurrentCharge` lúc chưa kịp gán `80` không?"*
Hãy giải thích cơ chế thật sự của `Sequence` bằng cách dịch nó ra 2 dòng code C++!

<details>
<summary>👉 Bấm để xem lời giải Bài C</summary>

- **Không hề chạy đồng thời loạn xạ!** Trong một luồng thực thi tiêu chuẩn của Blueprint, Node **`Sequence` chạy TUẦN TỰ nghiêm ngặt trên cùng 1 luồng từ trên xuống dưới**: nó chạy **trọn vẹn từ đầu đến cuối nhánh `Then 0`** (gán xong `CurrentCharge = 80`), rồi mới quay lại bắt đầu kích hoạt nhánh **`Then 1`**!
- Dịch sang C++ nó đơn giản chỉ là viết hai khối lệnh nối tiếp nhau cho gọn mắt thay vì phải kéo sợi dây trắng quá dài sang ngang màn hình:
  ```cpp
  // Then 0:
  CurrentCharge = 80;
  // Then 1 (luon doc thay CurrentCharge == 80!):
  if (CurrentCharge >= 50) { PrintString("Awakened!"); }
  ```
  *(Lưu ý duy nhất về sau: Nếu bên trong `Then 0` có nút hẹn giờ trễ `Delay 2.0s`, thì `Sequence` sẽ khởi động bộ hẹn giờ rồi chạy ngay sang `Then 1` chứ không đợi 2 giây — nhưng với mọi lệnh tính toán/gán biến tức thời, `Then 0` luôn hoàn tất 100% trước `Then 1`!).*
</details>

---

#### Bài D (Thiết kế sửa một nhánh theo luật mới của *Prototype of Devourer*)
Trên đồ thị `BP_TheitiBeacon` ở Mục 10, hiện tại nhánh `True` (`IsNearMyceliumRoot == true`) luôn cộng cố định `+ MyceliumBoostBonus (25)`.
Anh muốn sửa riêng nhánh `True` này để thêm quy tắc **"Quá Tải Cộng Hưởng (*Resonance Overdrive*)"**:
- Thêm một biến cấu hình mở con mắt `IsMotherDevoukaNearby` (`Boolean`, mặc định `false`).
- Khi đã nằm trong vùng rễ (`IsNearMyceliumRoot == true`), nếu có thêm cá thể mẹ `Devouka` đứng gần (`IsMotherDevoukaNearby == true`) thì lượng cộng hưởng được **nhân đôi (`MyceliumBoostBonus * 2 = 50`)**, ngược lại chỉ cộng `MyceliumBoostBonus (25)` như cũ (vẫn kẹp `Clamp` trong `[0, 100]`).

Hãy mô tả các Node cần chèn thêm vào nhánh `True` và tính giá trị `CurrentCharge` cuối cùng cho 2 ca kiểm thử với `InitialCharge = 40`:
- Ca 1: `NearRoot = true`, `MotherNearby = false`.
- Ca 2: `NearRoot = true`, `MotherNearby = true`.

<details>
<summary>👉 Bấm để xem lời giải Bài D</summary>

- **Cách sửa nhánh `True` (chọn 1 trong 2 cách chuẩn Blueprint):**
  - *Cách dùng `Branch` tường minh:* Từ chân `True` của `Branch (IsNearMyceliumRoot)`, nối vào một nút `Branch (IsMotherDevoukaNearby)`: nhánh `True` gán `Clamp(InitialCharge + MyceliumBoostBonus * 2, 0, 100)`, nhánh `False` gán `Clamp(InitialCharge + MyceliumBoostBonus, 0, 100)`, rồi cả hai cùng hội tụ về trạm kiểm tra ngưỡng `[4]`.
  - *Cách cực gọn của dân chuyên dùng Pure Node **`Select`**:* Dùng 1 nút `Select (Integer)` có chân chọn `Index = IsMotherDevoukaNearby` (`False -> MyceliumBoostBonus`, `True -> MyceliumBoostBonus * 2`), lấy đầu ra đem cộng với `InitialCharge` rồi đưa qua `Clamp(0, 100)` vào đúng 1 nút `Set CurrentCharge` duy nhất!
- **Kết quả 2 ca kiểm thử (`InitialCharge = 40`, `Boost = 25`):**
  - Ca 1 (`NearRoot = true, MotherNearby = false`): `Clamp(40 + 25, 0, 100) = 65` (`[AWAKENED]`).
  - Ca 2 (`NearRoot = true, MotherNearby = true`): `Clamp(40 + 50, 0, 100) = 90` (`[AWAKENED]`).
</details>

---

#### Bài E (Lựa chọn kiến trúc biến thể: `Instance Override` vs `Child Blueprint Class` vs `Level Blueprint`)
Với 3 nhu cầu thực tế dưới đây trong dự án *Prototype of Devourer*, anh hãy chọn đúng công cụ chuẩn nhất trong 3 lựa chọn (**`A: Ghi đè biến trên Instance`**, **`B: Tạo Child Blueprint Class`**, hay **`C: Level Blueprint`**) và giải thích ngắn gọn:
1. Anh cần tạo một chủng loại mốc mới tên **"Tinh Thể `Theiti` Bị Ô Nhiễm (`Corrupted Theiti`)"** luôn có mức khởi đầu thấp `InitialCharge = 20` và ngưỡng thức tỉnh cực khó `ActivationThreshold = 75`, dự định đem rải hơn `30` cụm khắp `4` màn chơi khác nhau.
2. Trong riêng góc khuất phía Tây của màn 1 (`Lvl_DevourerShelter_01`), có đúng `1` cột mốc tinh thể thường anh muốn đặt mã riêng `"TH-SECRET-WEST"` với `InitialCharge = 55`.
3. Một người bạn định mở `Level Blueprint` của màn 1 để viết toàn bộ công thức cộng trừ năng lượng cho từng cột mốc trong màn 1 bằng cách kéo từng cột mốc vào `Level Blueprint` nối dây thủ công.

<details>
<summary>👉 Bấm để xem lời giải Bài E</summary>

1. **Nhu cầu 1 -> Chọn `B: Tạo Child Blueprint Class` (`BP_TheitiBeacon_Corrupted` kế thừa `BP_TheitiBeacon`):** Kéo thả `30` lần ở `4` màn chơi đều mang sẵn bộ thông số `(20, 75)` chuẩn xác mà vẫn dùng chung `100%` đồ thị logic của lớp cha!
2. **Nhu cầu 2 -> Chọn `A: Ghi đè biến trên Instance` (`Instance Editable` trên bảng `Details`):** Vì đây chỉ là thông số riêng lẻ của `1` bản thể đặt tại góc phòng cụ thể trong màn 1, không cần đẻ thêm file Class mới trong kho `Content Browser`.
3. **Nhu cầu 3 -> TỪ CHỐI dùng `C: Level Blueprint` cho logic của vật thể tái sử dụng!** Nhét công thức cột mốc vào `Level Blueprint` của màn 1 khiến mỗi lần thêm cột mốc thứ 6, thứ 7 lại phải mở `Level Blueprint` nối dây lặp lại bằng tay, và sang màn 2 toàn bộ logic đó hoàn toàn biến mất không tái sử dụng được!
</details>

---

#### Bài F (Phân xử biên giới Kiến trúc: Giữ ở C++ hay Làm trên Blueprint?)
Đúng tinh thần *"chưa chuyển toàn project sang Blueprint"* của lộ trình POA96, giả sử về sau dự án *Prototype of Devourer* có **4 tác vụ** sau, anh hãy phân loại tác vụ nào thuộc về **Tầng Luật Lõi C++**, tác vụ nào thuộc về **Tầng Trình Bày / Cấu Hình Blueprint**:
1. Thuật toán tìm đường và quét khoảng cách bình phương trên đồ thị `200` hạch rễ `MyceliumNode` cùng hệ thống lưu/đọc file Save có kiểm tra `VERSION` và chống nhân đôi phần thưởng (như Bài 037–040).
2. Khi một mốc `Theiti` vừa chuyển sang trạng thái `Awakened`, phát ra một tiếng ngân âm thanh pha lê, bật hạt sáng lấp lánh và nhích cao cột tinh thể lên `1.6x`.
3. Tạo 3 biến thể chỉ số cấu hình (`Nhỏ`, `Thường`, `Cổ Đại`) từ cùng một lớp quy tắc gốc.
4. Hệ thống kho mẫu vật `ColonySupplyDepot` cần đọc `git diff` nghiêm ngặt từng dòng mỗi khi AI sửa lỗi trừ khối lượng.

<details>
<summary>👉 Bấm để xem lời giải Bài F</summary>

- **Thuộc Tầng Khung Xương Luật Lõi `C++`:** **Tác vụ (1)** và **Tác vụ (4)** — vì đây là dữ liệu cốt lõi, thuật toán lặp nhiều phần tử, bất biến giao dịch và lưu trữ cần hiệu năng cao, an toàn kiểu dữ liệu và bắt buộc đọc được **`git diff` văn bản thuần** rõ từng dòng!
- **Thuộc Tầng Trình Bày & Biến Thể Cấu Hình `Blueprint`:** **Tác vụ (2)** và **Tác vụ (3)** — gắn âm thanh, hạt sáng, hiệu ứng chuyển động nhẹ và tạo các khuôn con cấu hình thông số là sở trường trực quan tuyệt vời nhất của Blueprint!
</details>

---

#### Bài G (Đọc & Viết hàm C++20 kiểm toán đồ thị Blueprint — Bắt sống lỗi `Event Tick` và lỗi *Dead Node*!)
Mở rộng cấu trúc kiểm định ở **Lab 02**, giả sử ta có một bản tóm tắt đồ thị `struct GraphWiringCheck`:
```cpp
struct GraphWiringCheck {
    bool usesEventBeginPlay{false};
    bool usesEventTickForOneTimeInit{false};
    bool allSetNodesHaveIncomingExecWire{false};
    bool bothBranchOutputsConvergeToPrint{false};
};
```
Hãy viết một hàm C++20 `std::string ValidateBeaconGraphWiring(const GraphWiringCheck& check)` kiểm tra lần lượt các điều kiện theo thứ tự ưu tiên:
1. Nếu `usesEventTickForOneTimeInit == true` -> trả về `"REJECT: One-time initialization wired to Event Tick (per-frame spam bug)!"`.
2. Nếu `!usesEventBeginPlay` -> trả về `"REJECT: Missing Event BeginPlay entry point!"`.
3. Nếu `!allSetNodesHaveIncomingExecWire` -> trả về `"REJECT: Unwired white Execution Pin detected (Dead Set Node)!"`.
4. Nếu `!bothBranchOutputsConvergeToPrint` -> trả về `"WARNING: One Branch path stops early before Print String!"`.
5. Nếu vượt qua cả 4 cổng -> trả về `"OK: Clean BeginPlay execution flow"`.

<details>
<summary>👉 Bấm để xem lời giải chuẩn C++20 Bài G</summary>

```cpp
std::string ValidateBeaconGraphWiring(const GraphWiringCheck& check) {
    if (check.usesEventTickForOneTimeInit) {
        return "REJECT: One-time initialization wired to Event Tick (per-frame spam bug)!";
    }
    if (!check.usesEventBeginPlay) {
        return "REJECT: Missing Event BeginPlay entry point!";
    }
    if (!check.allSetNodesHaveIncomingExecWire) {
        return "REJECT: Unwired white Execution Pin detected (Dead Set Node)!";
    }
    if (!check.bothBranchOutputsConvergeToPrint) {
        return "WARNING: One Branch path stops early before Print String!";
    }
    return "OK: Clean BeginPlay execution flow";
}
```
</details>

---

#### Bài H (Giải thích lỗi Runtime kinh điển `"Accessed None"` bằng kiến thức Con Trỏ `nullptr` Bài 028!)
Trong `BP_TheitiBeacon`, một bạn tạo thêm biến `LinkedHubActor` kiểu `Actor Object Reference` (chân màu xanh dương — mở con mắt `Instance Editable`) với ý định trỏ tới hạch rễ `MyceliumNode_Hub_01` ngoài màn chơi để lấy tọa độ `Get Actor Location` của hạch rễ.
Tuy nhiên, sau khi kéo `BP_TheitiBeacon` ra màn chơi, bạn ấy **quên chưa chọn mục tiêu cho ô `LinkedHubActor` trên bảng `Details`** (ô đó vẫn đang ghi chữ `None`), rồi bấm `Play` -> khi thoát `Play`, cửa sổ *Message Log* báo đỏ:
`Blueprint Runtime Error: "Accessed None trying to read property LinkedHubActor". Node: Print String Graph: EventGraphBlueprint: BP_TheitiBeacon`

Hãy dùng kiến thức **Con trỏ & `nullptr` ở Bài 028** để giải thích bản chất lỗi trên và nêu tên cái Node bảo vệ cần đặt chặn trước khi đọc `LinkedHubActor`!

<details>
<summary>👉 Bấm để xem lời giải Bài H</summary>

- **Bản chất cơ học (Nối thẳng về Bài 028):** Biến `LinkedHubActor` kiểu `Actor Object Reference` bên dưới nắp máy C++ của Engine chính là một biến con trỏ `AActor* LinkedHubActor{nullptr};`! Giá trị **`None`** trong Blueprint chính xác là **`nullptr`**. Khi chưa gán nó trỏ tới bản thể `MyceliumNode_Hub_01` ngoài cảnh mà đã gọi `Get Actor Location` trên nó, tức là đang cố giải tham chiếu con trỏ rỗng (`nullptr->GetActorLocation()`). Thay vì để sập cứng cả cửa sổ Editor, máy ảo Blueprint bắt lỗi đó lại, trả về vector `(0,0,0)` tạm và bắn cảnh báo đỏ **`Accessed None`**!
- **Node bảo vệ chuẩn mực:** Trước khi dùng bất kỳ biến tham chiếu đối tượng màu xanh dương nào, luôn kéo biến đó vào Node **`Is Valid`** (phiên bản có biểu tượng dấu `?` và 2 chân trắng đầu ra **`Is Valid`** / **`Is Not Valid`** — tương đương `if (LinkedHubActor != nullptr)`!): chỉ đi tiếp vào `Get Actor Location` ở nhánh `Is Valid`, còn nhánh `Is Not Valid` in log nhắc nhở an toàn!
</details>

---

### Bảng Checklist Tự Kiểm Nghiệm Thu Bài 043

Trước khi tiến sang **Bài 044 (`Actor và các Component` — ghép kiến trúc *Composition* của Bài 027 thẳng vào cây thành phần của Unreal Engine!)**, anh tự tích kiểm 6 tiêu chí hoàn thành sau:

- [ ] **Nắm vững bản chất & vị trí kiến trúc của Blueprint:** Hiểu Blueprint là một `Class` dịch ra Bytecode; phân biệt rõ `Blueprint Class`, `Blueprint Instance`, `Class Defaults`, con mắt `Instance Editable`, tránh lạm dụng `Level Blueprint` và **không chuyển toàn bộ dự án C++ sang Blueprint**.
- [ ] **Đọc làu làu hai mạch dây trên `Event Graph`:** Chỉ ra ngay sự khác biệt giữa **Chân thực thi trắng (`Execution Pin` `▷`)** và **Chân dữ liệu màu (`Data Pin` `●`)**, cũng như giữa **`Impure Node`** với **`Pure Node`**.
- [ ] **Giải thích chính xác thứ tự chạy & biến đổi dữ liệu:** Lần theo quy luật *"Đẩy dây trắng Trái sang Phải — Kéo `Pure Node` ngay khoảnh khắc chạm trạm"*, chỉ rõ node nào chạy trước, biến nào đổi giá trị ở bước nào, không bao giờ để sót *Dead Node* thiếu dây trắng hay nhánh `Branch` cụt đầu ra.
- [ ] **Dùng đúng `Event BeginPlay` & Kỷ luật `Compile (✅)`:** Phân biệt dứt khoát `Event BeginPlay` (1 lần lúc khởi đầu) với `Event Tick` (mỗi khung hình); luôn bấm `Compile` lên tích xanh `✅` trước khi `Play` và biết dùng `Breakpoint (F9)` / `Print String` để kiểm chứng.
- [ ] **Tự tay sửa được một nhánh điều kiện:** Đã chỉnh luật ở một nhánh của `Branch` và xác nhận kết quả đầu ra đổi khớp tính toán tay.
- [ ] **Tạo được biến thể đơn giản không lặp code:** Tạo thành công biến thể qua cả 2 cách: ghi đè thuộc tính `Instance Editable` ngoài màn chơi và tạo khuôn con **`Child Blueprint Class`**.

---

> 🚀 **Điểm đến tiếp theo — Bài 044: ACTOR VÀ CÁC COMPONENT (Đưa Tư Duy *Composition* Bài 027 Vào Trái Tim Của Unreal Engine!)**
> Ở Bài 043, khi tạo `BP_TheitiBeacon`, anh đã thoáng chạm vào nút `+ Add -> Cone` để cột mốc có hình hài ngoài không gian 3D. Nhưng tại sao một vật thể trong Unreal lại không ôm hết cả hình dáng, hộp va chạm lẫn bộ não logic vào chung 1 cục đặc quánh, mà lại tách thành **`Actor`** chứa một cái cây gồm các **`Scene Component`** (tạo phân cấp tọa độ `Transform`) và **`Actor Component`** (chứa chức năng thuần logic)? Ở **Bài 044**, anh sẽ vỡ òa thích thú khi gặp lại người quen cũ **`Composition` (Bài 027)** ngay giữa lòng Unreal Engine — để anh có thể thay áo hình khối 3D của tinh thể `Theiti` hay bào tử `Duplio` trong 5 giây mà toàn bộ vùng va chạm và luật vận hành vẫn giữ nguyên không sứt mẻ một dòng!
