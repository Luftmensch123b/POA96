# PATH OF AWAKENING — BÀI 046: ĐÓNG GÓI SỚM VÀ LƯU PROJECT UNREAL
**Triết Lý `"Đóng Gói Sớm Ngay Từ Tuần Đầu Tiên"` · Giải Phẫu Dây Chuyền Xuất Xưởng `Build` -> `Cook` -> `Stage & Package` · Khóa Chặt `Game Default Map` & Trang Bị Lối Thoát `Quit Game` Cho Bản Chạy Độc Lập `.exe` Ngoài Editor · Kỷ Luật Bảo Toàn `Tứ Trụ Nguồn Gốc` (Không Nhầm Thư Mục `Cache` Hay Bản `.pak` Đã Nướng Với Mã Nguồn) · Cấu Hình `Git LFS` (`.gitattributes`) Cho Tài Sản Nhị Phân & Diễn Tập Phục Hồi Sạch Dự Án Sang Thư Mục Độc Lập**

- **Vị trí trong lộ trình POA96:** Phần 06 — Unreal Editor và bản chạy đầu tiên (*Làm quen công cụ — Bài thứ 6/8 của Phần 06 (`Bài 046/096`), bước kiểm chứng đường ống xuất xưởng thực tế và xây dựng pháo đài sao lưu an toàn trước khi ghép tương tác Overlap ở Bài 047 và chốt sản phẩm Thành tựu 6 ở Bài 048!*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — Xuất căn hầm trú ẩn **`Lvl_DevourerShelter_01`** (cùng các mốc tinh thể `Theiti` phát quang và vùng va chạm đã dựng ở Bài 042–045) thành **bản trò chơi độc lập `DevourerSandbox.exe`** chạy mượt trên Windows khi đã tắt hoàn toàn Unreal Editor, đồng thời diễn tập khôi phục sạch toàn bộ dự án sang thư mục độc lập `D:\UERecoveryTest\DevourerSandbox\`.
- **Kiến thức tiền đề dùng lại:**
  - **Bài 003:** Quản lý phiên bản với Git, `.gitignore` và nguyên tắc quay về mốc chạy tốt.
  - **Bài 041:** Bản đồ cây thư mục Project Unreal C++ (`*.uproject`, `Source/`, `Content/`, `Config/` so với `Binaries/`, `Intermediate/`, `Saved/`, `DerivedDataCache/`, `.sln`) và quy trình *Generate Visual Studio project files* + *Build từ IDE*.
  - **Bài 042 & 045:** Màn chơi `Lvl_DevourerShelter_01.umap`, chất liệu phát quang `MI_Theiti_Active` và bố cục vùng đi được / vùng bị chặn.
- **Đích cần đạt của Bài 046 (`Làm quen công cụ`):**
  1. Hiểu rõ cơ chế 3 bước **`Build` -> `Cook` -> `Package`** ở mức quy trình: biết vì sao chạy tốt trong Editor (`PIE`) chưa chắc đã đóng gói được nếu chưa kiểm định sớm, và hiểu vì sao dữ liệu đã *Cook* (`.pak` / `.ucas`) chỉ có một chiều không thể mở ngược lại để sửa project.
  2. Thiết lập chính xác **`Game Default Map`**, gắn lối thoát văn minh (**`Quit Game`**), xuất thành công bản chạy độc lập ra thư mục ngoài dự án, **chạy được ngoài Editor vào đúng màn chơi hầm `Devourer` và tự thoát ra ngoài màn hình Windows trơn tru**.
  3. Phân biệt tuyệt đối **nguồn gốc duy nhất cần giữ** (`*.uproject`, `Source/`, `Content/`, `Config/`) với các thư mục bộ đệm (`Cache`) và hiểu rõ vai trò của **`Git LFS`** khi quản lý tài sản nhị phân `.uasset` / `.umap` trên Git.
  4. Tự tay **diễn tập phục hồi dự án vào một thư mục riêng biệt** chỉ từ 4 thành phần nguồn gốc, tái sinh `.sln` + build lại `.dll` và mở Editor xác nhận dự án sống khỏe `100%`.

> [!IMPORTANT]
> **Minh bạch môi trường kiểm chứng (`Beo × Trang`):**
> - **Lab 01 (Thực hành Packaging & Phục hồi trên Windows):** Hướng dẫn chi tiết 7 bước thao tác thực tế trên Unreal Engine 5 + Visual Studio 2022 + Windows File Explorer dành cho máy PC/Laptop của anh.
> - **Lab 02 (Công cụ C++20 kiểm toán `DefaultEngine.ini`, Đường dẫn Đóng gói, Gói Backup & `.gitattributes` `16/16 PASS`):** Em đã xây dựng bộ công cụ `ue_package_backup_auditor` bằng Standard C++20 kiểm định trực tiếp văn bản cấu hình `GameDefaultMap`, chặn lỗi xuất bản `.exe` đè vào trong thư mục gốc project, bắt sống thảm họa sao lưu nhầm thư mục `Cache` / bản `.pak` đã nướng và kiểm tra quy tắc `Git LFS`, **đã biên dịch và chạy kiểm chứng thực tế `16/16 PASS` (`Debug` / `Release -O2` / `ASan+UBSan+LSan`)** ngay trên máy chủ!

---

## Bản đồ 6 Chặng Tự Học — Bài 046

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :---: | :---: |
| **Chặng 1** | **Phần I** | Vì sao phải **"Đóng gói sớm"** ngay từ tuần đầu; giải phẫu dây chuyền **`Build -> Cook -> Package`** (ẩn dụ bột mì vs bánh nướng một chiều); phân biệt `Editor Startup Map` với **`Game Default Map`** & gắn phím thoát **`Quit Game`** | `01 – 04` | ~25 phút |
| **Chặng 2** | **Phần II** | Thao tác `Platforms -> Windows -> Package Project`; chọn `Development` vs `Shipping`; quy tắc đặt thư mục xuất **nằm ngoài gốc Project**; giải phẫu ruột thư mục `Windows/` (lỗi chỉ gửi mỗi file `.exe` lẻ!) & đọc log `UAT` | `05 – 08` | ~25 phút |
| **Chặng 3** | **Phần III** | Pháo đài bảo vệ dự án: không bao giờ nhầm **`Cache` (`DDC`, `Intermediate`)** hay bản `.pak` với nguồn gốc; bản chất **`Git LFS`** cho file nhị phân `.uasset / .umap`; mẫu `.gitattributes` chuẩn & chiến lược sao lưu kép `Git + Cold Zip` | `09 – 12` | ~25 phút |
| **Chặng 4** | **Phần IV** | Triết lý *"Chưa thử phục hồi thì chưa có backup!"*; quy trình `5` bước **Diễn tập phục hồi vào thư mục riêng** (`D:\UERecoveryTest\...`); dọn sạch `Redirectors` trước khi đóng gói & bảng cấp cứu 5 sự cố đóng gói / khôi phục | `13 – 16` | ~20 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** **Lab 01** (7 bước xuất bản độc lập `DevourerSandbox.exe` chạy ngoài Editor + diễn tập phục hồi sang thư mục riêng) + **Lab 02** (Project C++20 `3` file kiểm toán cấu hình đóng gói, Git LFS & gói sao lưu đạt `16/16 PASS`) | `17 – 20` | ~30 phút |
| **Chặng 6** | **Phần VI & VII** | Quy trình gửi log `UAT / PackagingResults` đúng phiên bản cho AI chẩn đoán, 8 bài tập thực chiến (bắt lỗi sai Map, phân loại gói backup thảm họa, đọc `.gitattributes`, sửa lỗi kẹt toàn màn hình) & Checklist nghiệm thu | `21 – 22` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. TRIẾT LÝ `"ĐÓNG GÓI SỚM"` & GIẢI PHẪU DÂY CHUYỀN XUẤT XƯỞNG `BUILD` -> `COOK` -> `PACKAGE`

### 01. Vì Sao Kỹ Sư Chuyên Nghiệp Luôn Xuất Bản Chạy Độc Lập (`.exe`) Ngay Từ Tuần Đầu Tiên Thay Vì Đợi Xong Game Mới Bấm `Package`?

Nếu hỏi 10 người tự học làm game từng bỏ cuộc giữa chừng xem khoảnh khắc nào làm họ suy sụp nhất, có tới 7 người sẽ kể cùng một câu chuyện:
- Suốt 4 tháng ròng rã, ngày nào họ cũng chỉ bấm nút tam giác xanh **`Play` (`Alt + P` — *Play In Editor*)** bên trong cửa sổ Unreal Editor và thấy mọi thứ chạy ngon lành.
- Đến đêm trước ngày nộp sản phẩm (hoặc gửi bản chơi thử cho bạn bè), họ mới lần đầu tiên bấm nút **`Package Project`** để xuất ra tệp trò chơi `.exe` độc lập... và màn hình phun ra **300 dòng chữ đỏ `PackagingResults: Error: Unknown Cook Failure`**, hoặc xuất ra file `.exe` mở lên chỉ thấy một màn hình đen thui câm lặng!

Tại sao chạy trong Editor (`PIE`) mượt mà mà xuất ra ngoài lại gãy? Vì hai môi trường đó khác nhau từ tận gốc rễ:
1. **Trong `Play In Editor (PIE)`:** Trò chơi của anh đang sống ký sinh bên trong "bụng mẹ" `UnrealEditor.exe` — nơi có sẵn toàn bộ trình biên dịch Shader, toàn bộ thư mục `Content/` dạng nguyên liệu thô và mọi công cụ chỉ dành riêng cho nhà phát triển (*Editor-only modules*).
2. **Trong Bản Chạy Độc Lập (*Standalone Packaged Game*):** Trò chơi phải tự đứng trên đôi chân của chính mình dưới dạng `DevourerSandbox.exe`, chạy trên máy tính của một người chơi bình thường **không hề cài `60 GB` Unreal Engine và không hề có Visual Studio**!

> 🎯 **Triết lý "Đóng Gói Sớm" (*Package Early, Package Often*) ở ngay Bài 046:**
> Khi dự án `DevourerSandbox` của anh hiện mới chỉ có 1 căn hầm nhỏ và vài mốc tinh thể `Theiti`, lần đóng gói đầu tiên chỉ mất vài phút và nếu có thiếu 1 thiết lập SDK hay chọn nhầm Map mặc định, anh nhìn thấy và sửa xong ngay trong `30` giây! Khai thông đường ống xuất xưởng ngay hôm nay giúp anh tự tin `100%` khi bước vào bài ghép sản phẩm **Thành tựu 6 (Bài 048)** sắp tới!

---

### 02. Giải Phẫu Ba Công Đoạn Xuất Xưởng Của Unreal Engine: `Build` · `Cook` · `Stage & Package`

Khi anh bấm lệnh đóng gói dự án cho Windows trong Unreal Editor, một tổng chỉ huy tự động mang tên **`Unreal Automation Tool` (`UAT`)** sẽ đứng dậy điều phối dây chuyền gồm **3 nhà máy nối tiếp nhau**:

```mermaid
flowchart LR
    Inputs["NGUYÊN LIỆU GỐC TRONG PROJECT: Source/ (.h, .cpp) + Content/ (.uasset, .umap) + Config/ (.ini)"]
    Step1["1. BUILD (UBT + MSVC): Biên dịch code C++ ra tệp thực thi độc lập DevourerSandbox.exe (không còn là .dll của Editor!)"]
    Step2["2. COOK (Unreal Cooker): 'Nướng' tài sản .uasset/.umap thô -> Cắt bỏ dữ liệu Editor, nén Shader & Mesh tối ưu riêng cho Windows DX12"]
    Step3["3. STAGE & PACKAGE (UAT + UnrealPak): Đóng thùng .exe + thư viện runtime + nén tài sản đã nướng vào gói .pak / .ucas / .utoc"]
    OutDir["THÀNH PHẨM NGOÀI EDITOR: D:/UEBuilds/DevourerSandbox_v01/Windows/DevourerSandbox.exe"]

    Inputs --> Step1 --> Step2 --> Step3 --> OutDir
```

Hãy hiểu rõ bản chất của từng công đoạn để không bao giờ bối rối trước các thuật ngữ trong log:

| Công đoạn | Công cụ thực thi | Đầu vào -> Đầu ra | Hình ảnh ẩn dụ dễ nhớ & Lưu ý sống còn |
| :--- | :--- | :--- | :--- |
| **1. `Build`** | `UnrealBuildTool` + `MSVC` | `Source/*.cpp` -> **`DevourerSandbox.exe`** | Đúc động cơ xe chạy độc lập (ở Bài 041 ta build *Editor Target* ra `.dll`; ở đây `UAT` build *Game Target* ra thẳng `.exe`!). |
| **2. `Cook`** *(Nướng tài sản)* | `UnrealEditor-Cmd.exe -run=Cook` | `Content/*.uasset` thô -> Dữ liệu nhị phân đã nướng riêng cho Windows | **Giống nướng bột mì thành bánh mì!** File `.uasset` gốc chứa cả đồ thị Node, lịch sử chỉnh sửa rất nặng; bước *Cook* gọt bỏ sạch dữ liệu thừa của Editor và biên dịch cứng Shader cho GPU Windows chạy nhanh gấp bội! |
| **3. `Package`** *(Đóng thùng)* | `UnrealAutomationTool` (`UAT`) | Gom `.exe` + tài sản đã *Cook* -> Thư mục **`Windows/`** chứa các khối `.pak`, `.ucas`, `.utoc` | Đóng hộp giao hàng hoàn chỉnh: có thể nén `.zip` cả thư mục `Windows/` mang sang bất kỳ máy PC Windows 64-bit nào bấm đúp là chơi ngay! |

> ⚠️ **Định luật Bất Biến "Bánh Đã Nướng Không Thể Biến Lại Thành Bột Mì" (Cảnh báo cứu mạng!):**
> Quy trình **`Cook -> .pak / .ucas` là quy trình MỘT CHIỀU (*One-way Transformation*)** — toàn bộ đồ thị dây nối Blueprint gốc, đồ thị Material gốc và siêu dữ liệu biên tập đã bị cắt bỏ hoàn toàn trong lúc nướng!
> **Nghĩa là:** Nếu anh chỉ copy giữ lại thư mục game đã xuất (`Windows/DevourerSandbox.exe` + `.pak`) rồi xóa mất thư mục Project gốc (`Source/`, `Content/`, `Config/`, `.uproject`), **anh vẫn chơi được bản game đó nhưng VĨNH VIỄN KHÔNG THỂ MỞ NÓ LÊN LẠI TRONG UNREAL EDITOR ĐỂ SỬA TIẾP ĐƯỢC NỮA!**

---

### 03. Khóa Chặt Màn Chơi Mở Đầu Trước Khi Đóng Gói: Phân Biệt `Editor Startup Map` Với `Game Default Map`!

Đây là cú hụt hẫng kinh điển số 1 ở lần đóng gói đầu tiên:
Anh ngồi dựng căn hầm `Lvl_DevourerShelter_01` với tinh thể `Theiti` phát sáng cực kỳ tâm huyết suốt Bài 042–045. Anh bấm *Package Project* thành công mỹ mãn, háo hức tắt Editor rồi nháy đúp mở `DevourerSandbox.exe` lên... và trước mắt anh lại hiện ra cái sân trắng toát `TopDownMap` mẫu mặc định từ thuở mới tạo project ở Bài 041!

Nguyên nhân nằm ở hai dòng cấu hình riêng biệt trong **`Edit -> Project Settings... -> Project -> Maps & Modes -> Default Maps`** (được Engine lưu thẳng thành chữ vào tệp **`Config/DefaultEngine.ini`**):

1. **`Editor Startup Map`:** Quy định màn chơi nào tự động mở ra **khi anh bật phần mềm Unreal Editor** lên làm việc mỗi sáng.
2. **`Game Default Map` ⭐ (Quyết định sống còn cho bản Đóng Gói!):** Quy định màn chơi nào sẽ được nạp lên đầu tiên **khi người chơi khởi chạy tệp game độc lập `DevourerSandbox.exe` ngoài Editor**!

-> **Thao tác bắt buộc trước khi bấm Package ở Bài 046:** Mở `Edit -> Project Settings -> Maps & Modes`, bấm vào cả **hai** ô `Editor Startup Map` và **`Game Default Map`**, chọn chuyển cả hai về đúng **`Lvl_DevourerShelter_01`** (`/Game/Devourer/Maps/Lvl_DevourerShelter_01`)!
*(Mẹo tối ưu tốc độ nướng `Cook` trong `Project Settings -> Packaging -> Advanced -> List of maps to include in a packaged build`: Nếu anh thêm phần tử chỉ định rõ `/Game/Devourer/Maps/Lvl_DevourerShelter_01` vào danh sách này, trình Cooker sẽ chỉ nướng đúng căn hầm `Devourer` và các tài sản liên quan mà bỏ qua không nướng đống map mẫu thừa của Template — vừa nhanh gấp 3 lần vừa giảm hàng trăm MB dung lượng bản xuất!).*

---

### 04. Cánh Cửa Thoát Hiểm Bắt Buộc Cho Bản Độc Lập: Trang Bị Lối Thoát `Quit Game` Để Không Bị "Nhốt" Trong Toàn Màn Hình!

Hãy chú ý một yêu cầu thực hành tưởng nhỏ mà cực kỳ thực tế trong đề cương Bài 046:
> 🎯 ***"Anh chạy ngoài editor, thoát được..."***

Tại sao đề cương lại phải nhắc chữ **"thoát được"**?
- Khi chạy thử bên trong Unreal Editor (`PIE`), phím **`Esc`** được chính cửa sổ Editor bắt lấy để ngắt chế độ chạy thử quay về màn hình thiết kế.
- **NHƯNG** khi anh mở `DevourerSandbox.exe` chạy độc lập ngoài Windows, trò chơi mặc định bung ra **Toàn màn hình (*Fullscreen*)**, và **phím `Esc` trong một game thật thường để dành mở Menu Tạm Dừng chứ KHÔNG tự động đóng chương trình**! Khi chưa làm Menu UI (tới Bài 074 mới học HUD/Menu), người mới mở game độc lập lên xong thấy bấm `Esc` không có phản ứng gì, chuột cũng bị khóa trong game, loay hoay không biết làm sao ra lại màn hình Desktop ngoài việc bấm `Alt + F4` cưỡng bức!

Để bản chạy độc lập của anh chuyên nghiệp, lịch sự và chủ động thoát êm ái đúng chuẩn vòng đời chương trình:
1. **Gắn một phím Thoát Thử Nghiệm (`Quit Game`) sạch gọn trong `30` giây:**
   - Mở lớp điều khiển người chơi có sẵn của Template (ví dụ `BP_TopDownPlayerController` hoặc `BP_ThirdPersonCharacter` — hoặc mở `Level Blueprint` riêng của màn thử nghiệm `Lvl_DevourerShelter_01` cho bài đóng gói thử đầu tiên này), trên `Event Graph`:
   - Chuột phải gõ tìm sự kiện bàn phím **`Keyboard Q`** (hoặc **`Keyboard Escape`**) -> từ chân trắng **`Pressed`** kéo ra gọi đúng 1 Node duy nhất tên là **`Quit Game`**! -> Bấm `Compile (✅) & Save`!
   - Từ giây phút đó, khi đang ở trong bản độc lập `DevourerSandbox.exe`, chỉ cần chạm nhẹ phím **`Q`** (hoặc `Esc`), Engine sẽ dọn dẹp sạch bộ nhớ, giải phóng card đồ họa và khép cửa sổ game êm ru quay về Windows!
2. **Hai phím tắt cứu hộ hệ thống trên Windows anh luôn nên bỏ túi:**
   - **`Alt + Enter`**: Chuyển đổi tức thì cửa sổ game Unreal giữa chế độ *Toàn màn hình (Fullscreen)* và *Cửa sổ có thanh tiêu đề dấu `X` (Windowed)*!
   - *(Ở bản đóng gói cấu hình `Development`)*: Bấm phím dấu ngã **`~`** gõ lệnh **`quit`** rồi `Enter` cũng ra lệnh đóng game chuẩn xác.

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> Một bạn học viên vừa xuất thành công thư mục game độc lập `D:\UEBuilds\Windows\` chứa `MyGame.exe` và file `MyGame-Windows.pak` (chơi ngoài Editor rất mượt). Thấy ổ cứng hơi chật, bạn ấy định **xóa luôn thư mục Project gốc `D:\UEProjects\MyGame\`** đi vì nghĩ rằng: *"Tuần sau muốn sửa thêm màn chơi thứ 2 thì chỉ cần mở Unreal Editor chọn Open cái file `.pak` hoặc `MyGame.exe` kia ra sửa tiếp là được!"*
> Anh hãy cản bạn ấy lại ngay lập tức và giải thích cơ chế vì sao làm vậy là mất trắng dự án!
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> - Quá trình **`Build & Cook -> Package`** biến mã nguồn C++ thành mã máy `.exe` và nướng tài sản `.uasset/.umap` thành gói `.pak/.ucas` là **quy trình MỘT CHIỀU không thể đảo ngược** (toàn bộ mã nguồn `.h/.cpp` và đồ thị gốc của Editor đã bị lược bỏ khi nướng!).
> - Unreal Editor **chỉ mở được dự án từ Tứ Trụ Nguồn Gốc (`*.uproject` + `Source/` + `Content/` + `Config/`)**, hoàn toàn không thể mở ngược file `.exe` hay `.pak` ra để sửa tiếp màn chơi! Xóa thư mục Project gốc đồng nghĩa với việc tự hủy toàn bộ mã nguồn dự án.
> </details>

---

# CHẶNG 2 — PHẦN II. THỰC THI QUY TRÌNH `PACKAGE PROJECT` CHO WINDOWS & GIẢI PHẪU THÀNH PHẨM ĐỘC LẬP

### 05. Mở Menu `Platforms -> Windows -> Package Project` Trong UE5 & Chọn Cấu Hình `Development` So Với `Shipping`

Ngay trên thanh công cụ ngang chính của cửa sổ Unreal Editor (nằm gần nút `Play`), anh sẽ thấy nút **`Platforms`** (có biểu tượng màn hình & tay cầm):
1. Bấm vào **`Platforms -> Windows`**.
2. Nhìn vào mục **`Binary Configuration`**, anh sẽ gặp lại hai người quen từ Bài 041:
   - **`Development` (Khuyến nghị chọn cho Bài 046 & Bài 048!):** Vẫn là một bản `.exe` chạy độc lập hoàn toàn ngoài Editor không cần bật Unreal, **NHƯNG** giữ lại các dòng chữ `Print String` trên màn hình (như thông báo `[AWAKENED] TH-HUB-01` ở Bài 043!), giữ lại thanh lệnh Console `~` và ghi đầy đủ file nhật ký `.log` để anh kiểm chứng luật cực kỳ rõ ràng!
   - **`Shipping`:** Bản phát hành thương mại cuối cùng — tắt sạch mọi dòng `Print String` gỡ lỗi, khóa thanh Console `~` và tối ưu tốc độ tối đa. *(Lưu ý hay: Nếu anh chọn `Shipping` ở Bài 046, khi vào game anh sẽ không thấy dòng chữ `Print String` hiện lên góc trái đâu nhé — đó là tính năng bảo mật của `Shipping`, không phải lỗi!).*
3. Kiểm tra dòng **`SDK Management` -> `Windows`** ở ngay dưới menu đó: nếu đã cài đủ Windows 10/11 SDK từ Bài 041, trạng thái SDK sẽ hiện số phiên bản hợp lệ sẵn sàng đóng gói ngay!

---

### 06. Quy Tắc Vàng Khi Chọn Thư Mục Đích (`Package Output Folder`): TUYỆT ĐỐI Đặt Ngoài Thư Mục Gốc Của Project!

Khi anh bấm **`Platforms -> Windows -> Package Project`**, một hộp thoại chọn thư mục của Windows bật lên hỏi: *"Bạn muốn xuất bản đóng gói ra thư mục nào?"*

Hãy khắc ghi **Quy tắc Cách Ly Thư Mục Xuất**:
- 🚫 **CẤM TUYỆT ĐỐI** chọn một thư mục nằm **bên trong** thư mục gốc của chính dự án (ví dụ: `D:\UEProjects\DevourerSandbox\MyPackagedBuild\`)!
  - Vì sao? Nếu nhét hàng trăm MB tệp nhị phân đóng gói vào trong lòng thư mục dự án: (1) Ở lần đóng gói tiếp theo, trình quét dự án có thể quét nhầm vào thư mục con lạ lẫm đó; (2) Khi anh nén sao lưu dự án hoặc dùng công cụ tìm kiếm, bản đóng gói cũ nằm lẫn lộn với nguồn dự án làm phình dung lượng gấp đôi!
- ✅ **ĐƯỜNG DẪN ĐÍCH CHUẨN KỸ SƯ:** Tạo một thư mục chứa các bản xuất xưởng nằm **tách biệt hoàn toàn bên ngoài** gốc dự án, kèm hậu tố phiên bản cột mốc rõ ràng:
  **`D:\UEBuilds\DevourerSandbox_POA46\`**!

*(Lưu ý nhỏ như Bài 041: Đường dẫn thư mục đích này cũng giữ ngắn gọn, thuần chữ cái ASCII không dấu, không khoảng trắng và nằm ngoài `OneDrive`!).*

---

### 07. Giải Phẫu Ruột Thư Mục Bản Độc Lập `Windows/` — Tránh Cái Bẫy `"Chỉ Copy Lẻ 1 File .exe Gửi Cho Bạn"`!

Sau khoảng `1–3` phút chạy `Build -> Cook -> Package` thành công, khi mở thư mục `D:\UEBuilds\DevourerSandbox_POA46\Windows\`, anh sẽ thấy cấu trúc chuẩn gồm **3 phần gắn kết sống còn với nhau**:

```text
D:\UEBuilds\DevourerSandbox_POA46\Windows\          <-- GÓI THÀNH PHẨM HOÀN CHỈNH (Nén cả thư mục này khi chia sẻ!)
├── DevourerSandbox.exe                             <-- Tệp mồi khởi chạy (~200-400 KB) để người chơi nháy đúp!
├── Manifest_NonUFSFiles_Win64.txt                  <-- Danh mục kiểm toàn vẹn tệp hệ thống
├── Engine\                                         <-- Chứa thư viện Runtime & bộ cài bổ trợ DirectX/VC++ (Extras/Redist)
└── DevourerSandbox\
    ├── Binaries\Win64\DevourerSandbox.exe          <-- Tệp thực thi C++ chính nặng hàng chục/trăm MB nằm ở đây!
    └── Content\Paks\                               <-- Toàn bộ Map, Mesh, Material đã Cook nén trong .pak/.ucas/.utoc!
```

Nhìn cây thư mục trên, anh lập tức hiểu vì sao có một lỗi rất hài hước mà người mới lần đầu xuất game hay gặp:
- Thấy ngoài cùng có file `DevourerSandbox.exe` biểu tượng Unreal đẹp quá (nhưng chỉ nặng `300 KB`), người mới **chỉ copy lẻ đúng 1 file `.exe` `300 KB` đó** gửi qua mạng cho bạn bè!
- Thực chất cái file `.exe` `300 KB` ở ngoài chỉ là *tệp kích hoạt mồi (*Bootstrapper*)* gọi vào `DevourerSandbox\Binaries\Win64\` và đọc tài sản từ `Content\Paks\`! Muốn mang bản chạy độc lập sang máy khác hoặc lưu giữ cột mốc, anh **luôn giữ nguyên vẹn cả thư mục `Windows/`**!

---

### 08. Đọc Cửa Sổ `Output Log` Khi Packaging: Dấu Hiệu Thành Công Và `3` Nhóm Lỗi Đóng Gói Dễ Chẩn Đoán Nhất

Trong lúc đang đóng gói, góc dưới bên phải màn hình Unreal hiện khung thông báo tiến trình — anh hãy bấm vào dòng chữ **`Show Output Log`** ngay trên khung đó để theo dõi trực tiếp như kỹ sư:
- **Dấu hiệu Chiến thắng `100%`:** Cuối cửa sổ `Output Log` hiện hai dòng chữ xanh lá sáng rực:
  `UATHelper: Packaging (Windows): ********** STAGE COMMAND COMPLETED **********`
  `UATHelper: Packaging (Windows): ********** PACKAGE COMMAND COMPLETED **********`
  `UATHelper: Packaging (Windows): BUILD SUCCESSFUL`
- **Nếu gặp dòng chữ đỏ `PackagingResults: Error:`**, đừng nhìn câu kết luận chung chung cuối cùng (`Unknown Error` / `Unknown Cook Failure`), mà dùng ô tìm kiếm của `Output Log` gõ **`Error:`** để nhảy tới **dòng `Error:` đầu tiên phía trên**:
  1. Nếu dòng lỗi đến từ `UBT / cl.exe / link.exe` -> Lỗi biên dịch code C++ ở pha **`Build`** (mở Visual Studio build thử cấu hình `Development` | `Win64` để soi rõ như Bài 041!).
  2. Nếu dòng lỗi ghi `CookResults: Error: Couldn't save package, filename is too long` -> Đường dẫn thư mục dự án quá dài chạm trần `260` ký tự khi Cooker nối thêm `Saved/Cooked/Windows/...` (nhờ đặt ngắn gọn ở `D:\UEProjects\DevourerSandbox` từ Bài 041, anh đã miễn nhiễm sẵn lỗi này!).
  3. Nếu dòng lỗi ghi `Can't find file for asset ...` -> Có một tài sản cũ đã bị xóa cưỡng bức hoặc đổi tên chưa dọn *Redirector* mà một màn chơi vẫn đang cố tìm!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Anh vừa đóng gói xong `DevourerSandbox` ở cấu hình **`Shipping`** ra thư mục `D:\UEBuilds\Test01\Windows\`. Anh tắt hẳn Unreal Editor, mở `DevourerSandbox.exe` lên chạy: game vào đúng căn hầm `Lvl_DevourerShelter_01` với tinh thể `Theiti` phát sáng cực mượt, nhân vật đi lại ngon lành, phím `Q` bấm thoát êm ru — chỉ có điều anh không thấy dòng chữ xanh `[AWAKENED] TH-HUB-01` của nút `Print String` (Bài 043) hiện ở góc trái màn hình như lúc chạy trong Editor!
> Hỏi: Đồ thị Blueprint của anh bị hỏng hay đây là hành vi hoàn toàn đúng thiết kế của cấu hình `Shipping`? Nếu muốn bản `.exe` độc lập vẫn hiện chữ `Print String` để kiểm thử thì chọn cấu hình nào?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> - Đồ thị Blueprint **hoàn toàn KHÔNG hỏng**! Ở cấu hình xuất xưởng thương mại **`Shipping`**, Unreal Engine chủ động biên dịch loại bỏ toàn bộ các lệnh gỡ lỗi dành cho nhà phát triển (bao gồm **`Print String`**, bảng lệnh Console `~` và các công cụ vẽ khung dây debug) để người chơi cuối không thấy chữ kỹ thuật trên màn hình!
> - Khi muốn xuất bản `.exe` độc lập phục vụ kiểm thử cột mốc mà vẫn giữ nguyên `Print String` và log chi tiết, chỉ cần chọn `Platforms -> Windows -> Binary Configuration:` **`Development`**!
> </details>

---

# CHẶNG 3 — PHẦN III. PHÁO ĐÀI BẢO TOÀN DỰ ÁN — `TỨ TRỤ NGUỒN GỐC` · `GIT LFS` CHO TÀI SẢN NHỊ PHÂN & CHIẾN LƯỢC SAO LƯU KÉP

### 09. Kẻ Thù Thầm Lặng Xóa Sổ Công Sức Của Người Tự Học: Nhầm Thư Mục `Cache` Với Nguồn Duy Nhất!

Hãy hình dung tình huống rất thật này: Sau 2 tháng làm dự án, thư mục `D:\UEProjects\DevourerSandbox\` phình lên nặng **`9.5 GB`**. Anh chuẩn bị cài lại Windows nên lấy chiếc USB trống `8 GB` ra sao lưu. Thấy không đủ chỗ cóp cả cục `9.5 GB`, một người chưa nắm chắc cấu trúc sẽ nhìn thấy thư mục `DerivedDataCache` và `Intermediate` nặng tới `7.8 GB` ("Chắc cái nào nặng nhất là cái chứa nhiều công sức nhất!") liền cóp mỗi 2 thư mục đó vào USB rồi format ổ cứng...
-> Khi cài xong Windows mới mở USB ra: **Toàn bộ mã nguồn C++ (`Source/`) và màn chơi (`Content/`) chỉ nặng `120 MB` đã bị bỏ lại và xóa sạch vĩnh viễn, còn `7.8 GB` trong USB chỉ là đống bộ nhớ đệm vô giá trị!**

Hãy khóa chặt bảng phân định sinh tử này một lần cho mãi mãi:

| Nhóm dữ liệu | Gồm chính xác những mục nào? | Dung lượng thực tế thường gặp | Bản chất & Giá trị Sao Lưu |
| :--- | :--- | :---: | :--- |
| **1. NGUỒN SỰ THẬT DUY NHẤT (*Source of Truth*)** 💎 | **`DevourerSandbox.uproject`** + **`Source/`** + **`Content/`** + **`Config/`** *(cùng `Plugins/` nếu có plugin riêng, `.gitignore`, `.gitattributes`, `TOOLCHAIN_MANIFEST.md`)* | Rất gọn! (`10 MB – vài trăm MB` ở giai đoạn học nền tảng) | **BẮT BUỘC GIỮ ĐỦ CẢ 4!** Chỉ cần có đủ 4 mục này, mọi thứ còn lại trên đời đều tái sinh lại được `100%` trên bất kỳ máy nào! |
| **2. BỘ ĐỆM & TỆP PHÁI SINH (*Cache & Derived*)** 🗑️ | **`DerivedDataCache/`**, **`Intermediate/`**, **`Binaries/`**, **`Saved/`**, **`.vs/`**, **`*.sln`** | Rất phình! (`3 GB – 15+ GB`) | **`0%` GIÁ TRỊ SAO LƯU DỰ ÁN!** Tuyệt đối không đưa lên Git, không nén vào file `.zip` backup nguồn *(chỉ chép riêng 1 file `.log` lẻ trong `Saved/Logs/` khi cần lưu bằng chứng chạy/lỗi)*. |
| **3. THÀNH PHẨM ĐÃ ĐÓNG GÓI (*Packaged Build*)** 📦 | Thư mục ngoài **`D:\UEBuilds\...\Windows\`** | `500 MB – vài GB` | **Bản trưng bày cột mốc để chạy chơi** (giữ lại bản build kỷ niệm ở các bài Thành tựu như Bài 048), nhưng **KHÔNG THỂ thay thế Nhóm 1 để mở sửa dự án**! |

---

### 10. Vì Sao Khi Dùng Git Cho Thư Mục `Content/` (`.uasset`, `.umap`) Ta Phải Hiểu Cơ Chế `Git LFS` (`Large File Storage`)?

Ở Bài 003 và Bài 041, anh đã dùng Git cực kỳ hiệu quả cho các tệp văn bản thuần (`.h`, `.cpp`, `.cs`, `.ini`, `.uproject`). Với tệp văn bản `100 KB`, anh sửa 2 dòng code thì Git chỉ lưu đúng `2` dòng chênh lệch (`diff`) nặng vài chục byte!

Nhưng toàn bộ các tệp tài sản trong **`Content/`** của Unreal (`Lvl_DevourerShelter_01.umap`, `BP_TheitiBeacon.uasset`, `M_TheitiCrystal_Master.uasset`, các file ảnh `.png`, âm thanh `.wav`, mô hình `.fbx`) đều là **TỆP NHỊ PHÂN (*Binary Assets*)**:
1. Với một tệp nhị phân `.umap` nặng `15 MB`, mỗi lần anh nhích vị trí viên tinh thể đi `1 cm` và bấm `git commit`, Git truyền thống không đọc được dòng chữ nên buộc phải **lưu thêm một bản sao nhị phân mới nặng gần `15 MB` nữa vào thư mục ẩn `.git/`**! Sau `50` lần lưu màn chơi, riêng thư mục `.git/` sẽ phình to hàng gigabyte làm lệnh `git clone` / `git status` chậm như rùa bò!
2. Nghiêm trọng hơn: GitHub thông thường chặn cứng **không cho phép `git push` bất kỳ tệp đơn lẻ nào vượt quá `100 MB`**. Chỉ cần một mô hình 3D hay màn chơi lớn chạm `101 MB` nằm trong lịch sử Git thường là toàn bộ nhánh bị từ chối đẩy lên!

**Cơ chế cứu tinh của `Git LFS` (`Git Large File Storage`):**

```mermaid
flowchart LR
    WorkTree["Tệp nhị phân trong Content/: Lvl_DevourerShelter_01.umap (Ví dụ 25 MB)"]
    Filter["Bộ lọc Git LFS (.gitattributes: *.umap filter=lfs)"]
    GitRepo["Trong lịch sử .git/ gọn nhẹ: CHỈ lưu 1 tờ phiếu con trỏ văn bản dài 3 dòng (~130 bytes ghi mã băm SHA-256!)"]
    LfsStore["Kho lưu trữ LFS tách riêng: Cất giữ nội dung nhị phân 25 MB thật sự, chỉ tải bản mới nhất khi checkout!"]

    WorkTree --> Filter
    Filter --> GitRepo
    Filter --> LfsStore
```

---

### 11. Tệp `.gitattributes` Chuẩn Mực Cho Project Unreal C++ (Và Cấm Kỵ Đưa Nhầm File `.cpp / .h` Vào LFS!)

Để bật `Git LFS` đúng chuẩn cho một dự án Unreal Engine trên máy Windows (Git for Windows hiện đại đã tích hợp sẵn lệnh `git lfs`), anh chỉ cần chạy `git lfs install` một lần và đặt tệp **`.gitattributes`** ngay tại thư mục gốc `D:\UEProjects\DevourerSandbox\.gitattributes` **cùng lúc với `.gitignore` (trước khi commit tài sản vào `Content/`)**:

```gitattributes
# =========================================================================
# .gitattributes chuan cho Project Unreal Engine 5 C++ (POA46 - Devourer)
# Chi dua cac tep NHI PHAN (Content/ & Raw Art) vao Git LFS!
# =========================================================================

# 1. Tai san nhi phan noi bo cua Unreal Engine trong Content/
*.uasset filter=lfs diff=lfs merge=lfs -text
*.umap filter=lfs diff=lfs merge=lfs -text

# 2. Cac tep nguyen lieu do hoa / am thanh nhi phan (neu luu kem)
*.png filter=lfs diff=lfs merge=lfs -text
*.tga filter=lfs diff=lfs merge=lfs -text
*.exr filter=lfs diff=lfs merge=lfs -text
*.hdr filter=lfs diff=lfs merge=lfs -text
*.wav filter=lfs diff=lfs merge=lfs -text
*.mp3 filter=lfs diff=lfs merge=lfs -text
*.ogg filter=lfs diff=lfs merge=lfs -text
*.fbx filter=lfs diff=lfs merge=lfs -text
*.obj filter=lfs diff=lfs merge=lfs -text
```

> 🚫 **Cấm kỵ tuyệt đối trong `.gitattributes` (Đã được kiểm toán tự động ở `CA-15` của Lab 02!):**
> **KHÔNG BAO GIỜ** viết `*.* filter=lfs` hay đưa các đuôi văn bản mã nguồn/cấu hình (**`*.cpp`, `*.h`, `*.cs`, `*.ini`, `*.uproject`, `*.md`**) vào `Git LFS`!
> Vì sao? Nếu anh ép nhầm `*.cpp` vào LFS, Git sẽ biến các file code C++ của anh thành con trỏ nhị phân — làm **mất hoàn toàn khả năng soi `git diff` xanh đỏ từng dòng trên GitHub và Visual Studio** mà anh đã dày công rèn luyện ở Bài 039! Code văn bản thuộc về Git thường; tài sản nhị phân thuộc về Git LFS!

---

### 12. Chiến Lược Sao Lưu Kép Thực Dụng Dành Cho Người Học Cá Nhân: `Git / Git LFS` + `Cold Backup (.zip)` Sạch Gọn

Với tư cách là người đồng hành thẳng thắn (`Beo × Trang`), em nhắc anh một thực tế tài khoản rất đáng lưu ý để không bị bất ngờ về sau:
- Kho lưu trữ **GitHub miễn phí** hiện chỉ tặng sẵn khoảng **`1 GB` dung lượng lưu trữ và `1 GB/tháng` băng thông cho `Git LFS`** (vượt quá phải mua thêm gói dữ liệu LFS, hoặc dùng kho tự chủ/Azure DevOps).
- Ở giai đoạn học nền tảng của lộ trình POA96 (khi chúng ta chủ yếu dùng khối cơ bản nhẹ vài chục `KB` và code C++ sạch, không nhồi các gói đồ họa chợ `20 GB` vào repo!), `1 GB` là quá dư dả.
- Tuy nhiên, để an toàn tuyệt đối `200%` trước cả rủi ro hỏng ổ cứng lẫn giới hạn băng thông mây, mọi nhà phát triển độc lập khôn ngoan đều kết hợp **Chiến Lược Sao Lưu Kép**:
  1. **Tầng 1 (Hàng ngày):** Dùng **Git** (kèm `.gitignore` chuẩn Bài 041 + `.gitattributes` LFS chuẩn Bài 046) để theo dõi từng thay đổi code C++ và quay lui (`git restore`) tức thì.
  2. **Tầng 2 (Cuối mỗi cột mốc quan trọng / Thành tựu):** Đóng Unreal Editor, chọn đúng **Tứ Trụ Nguồn Gốc (`DevourerSandbox.uproject`, `Source/`, `Content/`, `Config/` + `TOOLCHAIN_MANIFEST.md`)**, chuột phải nén thành 1 tệp gọn nhẹ `DevourerSandbox_POA46_CleanSource.zip` và chép cất sang ổ đĩa cứng thứ hai hoặc kho đám mây lưu trữ tĩnh (*Cold Backup* — lưu ý: chỉ cất file `.zip` đóng kín lên đám mây, tuyệt đối không làm việc trực tiếp trong thư mục đang đồng bộ sống của OneDrive như Bài 041 đã dặn!).

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Thư mục dự án `DevourerSandbox` của anh trên ổ cứng hiện nặng tổng cộng **`6.2 GB`**, trong đó:
> - `DevourerSandbox.uproject` + `Source/` + `Content/` + `Config/` cộng lại chỉ nặng **`45 MB`**.
> - `Intermediate/` + `DerivedDataCache/` + `Binaries/` + `Saved/` + `.vs/` cộng lại nặng **`6.15 GB`**.
> Khi anh nén một bản sao lưu nguồn sạch (`Clean Source Backup .zip`) để cất giữ lâu dài và mang sang máy khác khôi phục, tệp `.zip` của anh nên chứa những gì và nặng khoảng bao nhiêu?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> - Tệp `.zip` sao lưu nguồn sạch **CHỈ cần chọn nén đúng Tứ Trụ Nguồn Gốc**: `DevourerSandbox.uproject`, `Source/`, `Content/`, `Config/` (cùng `.gitignore`, `.gitattributes`, `TOOLCHAIN_MANIFEST.md` nếu có) -> sau khi nén `.zip` nó chỉ nặng khoảng **`15 – 35 MB`** (nhẹ hơn **`200` lần** so với việc nén mù quáng cả đống cache `6.2 GB`!), mà vẫn khôi phục và biên dịch lại được `100%` dự án không thiếu một chi tiết nào!
> </details>

---

# CHẶNG 4 — PHẦN IV. BÀI DIỄN TẬP CỨU HỘ THỰC CHIẾN — PHỤC HỒI PROJECT VÀO THƯ MỤC RIÊNG (*CLEAN-ROOM RECOVERY DRILL*)

### 13. Định Luật Sắt Đá Của Kỹ Nghệ Phần Mềm: `"Một Bản Sao Lưu Chưa Từng Được Thử Phục Hồi Thì Chưa Phải Là Bản Sao Lưu!"`

Trong ngành công nghiệp phần mềm có một câu châm ngôn đắt giá bằng máu và nước mắt: *"Không ai quan tâm bạn đã chạy lệnh Backup bao nhiêu lần — thứ duy nhất cứu mạng bạn là lệnh **Restore (Phục hồi)** có thực sự hoạt động hay không!"*

Tại sao một gói `.zip` hoặc một kho Git nhìn bề ngoài có vẻ đầy đủ mà lúc hữu sự mở ra lại gãy?
1. **Nén lúc Unreal Editor vẫn đang mở:** Khi Editor đang chạy, hệ điều hành Windows giữ khóa đọc/ghi trên một số tệp `.umap` hoặc anh quên chưa bấm **`Ctrl + Shift + S` (`Save All`)** (Bài 042), khiến bản nén chỉ lấy được phiên bản cũ trên đĩa chưa có chỉnh sửa mới nhất trong RAM!
2. **Bỏ quên thư mục `Config/`:** Nhiều người nghĩ chỉ cần giữ `Source/` và `Content/` là đủ, bỏ quên thư mục `Config/` bé nhỏ -> lúc mở lên mất sạch cài đặt `Game Default Map`, mất sạch toàn bộ thiết lập nút bấm điều khiển (*Enhanced Input / Input Mappings*) và cài đặt đồ họa dự án!
3. **Kéo nhầm tệp tài sản từ ngoài thư mục dự án chưa nhập vào `Content/`** hoặc dùng Git LFS trên máy mới chưa chạy `git lfs pull` (khiến các file `.uasset` trên đĩa chỉ là tờ giấy con trỏ `130 bytes` chứ chưa tải ruột nhị phân thật về, mở Editor lên báo *Failed to load asset* hàng loạt!).

Vì thế, đề cương Bài 046 đặt ra một yêu cầu thực chiến cực kỳ bản lĩnh: ***"thử phục hồi project vào thư mục riêng"*** ngay khi chiếc máy hiện tại vẫn đang khỏe mạnh!

---

### 14. Quy Trình `5` Bước Diễn Tập Phục Hồi Sạch Vào Thư Mục Độc Lập (`D:\UERecoveryTest\DevourerSandbox\`)

Hãy xem sơ đồ khép kín biến một thư mục mới tinh chỉ chứa **Tứ Trụ Nguồn Gốc** trở lại thành một dự án biên dịch và chạy hoàn chỉnh `100%`:

```mermaid
flowchart TD
    CloseAll["Bước 1: Lưu Save All (Ctrl+Shift+S), ĐÓNG HẲN cả Unreal Editor lẫn Visual Studio của bản gốc!"]
    CopyFour["Bước 2: Tạo D:/UERecoveryTest/DevourerSandbox/ và CHỈ chép đúng 4 trụ: .uproject + Source/ + Content/ + Config/"]
    GenSln["Bước 3: Tại thư mục mới, Chuột phải vào DevourerSandbox.uproject -> Generate Visual Studio project files"]
    BuildDll["Bước 4: Mở DevourerSandbox.sln mới sinh -> Build [Development Editor | Win64] tạo lại Binaries/Win64/*.dll"]
    VerifyOpen["Bước 5: Mở DevourerSandbox.uproject trong thư mục phục hồi -> Kiểm tra vào đúng hầm Lvl_DevourerShelter_01 & Play mượt!"]

    CloseAll --> CopyFour --> GenSln --> BuildDll --> VerifyOpen
```

> ⚠️ **Lưu ý nhỏ nhưng cực kỳ quan trọng ở Bước 1 & Bước 5:**
> Trước khi mở bản phục hồi ở `D:\UERecoveryTest\DevourerSandbox\`, anh **BẮT BUỘC đóng hẳn bản gốc ở `D:\UEProjects\DevourerSandbox\`**! Nhìn lên thanh tiêu đề cửa sổ Visual Studio (hoặc rê chuột vào tab `.uproject`), xác nhận đường dẫn đang mở thực sự là **`D:\UERecoveryTest\...`** chứ không phải bấm nhầm biểu tượng mở gần đây (*Recent Projects*) nhảy ngược về bản gốc! *(Sau khi đã chứng kiến bản phục hồi ở `D:\UERecoveryTest\` mở và build ngon lành `100%`, anh đóng nó lại và quay về làm việc tiếp trên bản chính `D:\UEProjects\DevourerSandbox\` với sự an tâm tuyệt đối!).*

---

### 15. Vệ Sinh Rác Đường Dẫn Trước Khi Đóng Gói & Sao Lưu: Lệnh `"Update Redirector References"` (*Fix Up Redirectors*)

Khi làm việc qua các Bài 042 -> 045, có lúc anh tạo một Material hay Blueprint rồi sau đó đổi tên hoặc kéo nó sang thư mục con khác trong `Content Browser`.
Để không phải mở lại hàng trăm màn chơi cập nhật đường dẫn ngay lúc anh vừa kéo chuột, Unreal Engine âm thầm để lại ở vị trí cũ một **"biển chỉ đường chuyển tiếp vô hình" (*Redirector*)** nặng khoảng `1 KB` nói rằng: *"Tài sản này đã chuyển nhà sang thư mục `Materials/` rồi nhé!"*.

Nếu để tích tụ hàng chục *Redirector* lâu ngày không dọn, lúc bấm **Cook & Package** đôi khi trình nướng sẽ phàn nàn cảnh báo đường dẫn cũ lắt léo!
**Thao tác vệ sinh chuẩn 3 giây trước mỗi đợt Package / Backup cột mốc:**
- Trong `Content Browser`, bấm **Chuột phải vào thư mục gốc `Content`** (hoặc `Content/Devourer`):
  - Trên `UE 5.4 / 5.5 / 5.6+`, bấm chọn dòng **`Update Redirector References`** *(trên các bản `UE 5.0 – 5.3` dòng này mang tên cũ là **`Fix Up Redirectors in Folder`**)* -> bấm *Resave / Delete Unreferenced Redirectors* nếu được hỏi, rồi nhấn **`Ctrl + Shift + S` (`Save All`)**! Mọi dây tham chiếu được nối thẳng về địa chỉ mới sạch tinh tươm!

---

### 16. Bảng Cấp Cứu Nhanh `5` Sự Cố Đóng Gói & Khôi Phục Thường Gặp Nhất

| Sự cố thực tế gặp phải | Thủ phạm cơ học thật sự | Thao tác sửa chuẩn trong `30` giây |
| :--- | :--- | :--- |
| **1. Mở bản độc lập `DevourerSandbox.exe` lên thấy vào lại `TopDownMap` mẫu (hoặc màn hình đen thui) thay vì hầm `Lvl_DevourerShelter_01`!** | Mới chỉ chỉnh `Editor Startup Map` mà **quên chưa chỉnh `Game Default Map`** trong `Project Settings -> Maps & Modes`! | Mở `Edit -> Project Settings -> Maps & Modes`, đặt **`Game Default Map = Lvl_DevourerShelter_01`**, đóng gói lại! |
| **2. Chạy `DevourerSandbox.exe` toàn màn hình ngoài Windows, bấm phím `Esc` mãi không thoát được khỏi game!** | Phím `Esc` chỉ ngắt chế độ `PIE` trong Editor; bản chạy độc lập chưa được gắn lệnh **`Quit Game`**. | Tạm bấm `Alt + Enter` thu về cửa sổ (hoặc `~` gõ `quit` ở bản `Development`), sau đó vào Blueprint gắn sự kiện phím `Q / Escape -> Quit Game`! |
| **3. Nén gửi game cho bạn thử, bạn bấm mở `DevourerSandbox.exe` (`300 KB`) báo lỗi thiếu `Engine` / thiếu `.pak` thoát ngay!** | Chỉ copy lẻ 1 tệp mồi `DevourerSandbox.exe` ở ngoài mà bỏ lại thư mục `Engine/` và `DevourerSandbox/Content/Paks/`! | Luôn nén và gửi **nguyên vẹn cả thư mục `Windows/`** do trình Package xuất ra! |
| **4. Clone project có `Git LFS` sang máy thứ hai, mở Editor lên thấy toàn bộ Map và Blueprint báo lỗi *"Failed to load / Corrupted asset"* (kiểm tra dung lượng file `.uasset` thấy chỉ nặng `130 bytes`)!** | Máy thứ hai chưa kích hoạt `Git LFS` nên mới chỉ tải về tờ phiếu con trỏ văn bản `130 bytes` chứ chưa tải ruột nhị phân thật! | Đóng Editor, mở Terminal tại thư mục project gõ **`git lfs install`** rồi gõ **`git lfs pull`** để kéo toàn bộ ruột tài sản nhị phân thật về, mở lại Editor mượt ngay! |
| **5. Lúc đang chạy `Package Project` báo lỗi `LNK1104` hoặc `Unable to delete staged file`!** | Đang mở sẵn một cửa sổ `DevourerSandbox.exe` của lần đóng gói trước chưa tắt (khóa cứng tệp `.exe` cũ trong thư mục đích `D:\UEBuilds\...`)! | Đóng cửa sổ game `.exe` đang chạy ngoài Windows rồi bấm `Package Project` lại! |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> Khi kéo kho Git của dự án Unreal sang chiếc Laptop mới, anh mở thư mục `Content/Devourer/Maps/` ra thấy file `Lvl_DevourerShelter_01.umap` có dung lượng kỳ lạ chỉ đúng **`132 bytes`** (mở bằng Notepad thấy 3 dòng chữ `version https://git-lfs.github.com/spec/v1...`).
> Hỏi: Màn chơi của anh có bị mất hỏng trên GitHub không, và anh gõ đúng 2 lệnh nào trong Terminal để lấy lại file `.umap` thật?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> - Màn chơi **hoàn toàn KHÔNG bị hỏng**! Ba dòng chữ `132 bytes` đó chính là **phiếu con trỏ của `Git LFS`** đang trỏ tới tệp nhị phân thật nằm an toàn trên kho LFS của máy chủ.
> - Anh chỉ cần đóng Editor, mở Terminal tại thư mục gốc dự án và gõ **`git lfs install`** tiếp theo là **`git lfs pull`**: Git LFS sẽ lập tức tải tệp nhị phân `.umap` đầy đủ về thay thế tờ phiếu con trỏ đó!
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB — THỰC HÀNH ĐÓNG GÓI ĐỘC LẬP & PHỤC HỒI SẠCH TRÊN WINDOWS + CÔNG CỤ C++20 AUDITOR (`16/16 PASS`)

### 17. Lab 01 (Thực Hành Cầm Tay Chỉ Việc Trên Máy Windows): Xuất Bản Độc Lập `DevourerSandbox.exe` Chạy Ngoài Editor & Diễn Tập Phục Hồi Sang Thư Mục Riêng

Mở project **`DevourerSandbox`** (với màn chơi `Lvl_DevourerShelter_01` đã có mốc `Theiti` phát quang và vùng va chạm từ Bài 045) và thực hiện trọn vẹn **7 bước thực chiến** sau:

1. **Bước 1 — Dọn tham chiếu & Khóa `Game Default Map`:**
   - Trong `Content Browser`, chuột phải vào thư mục `Content/Devourer` -> chọn **`Update Redirector References`** (hoặc *Fix Up Redirectors*).
   - Vào **`Edit -> Project Settings... -> Project -> Maps & Modes -> Default Maps`**:
     - Đổi **`Editor Startup Map`** thành **`Lvl_DevourerShelter_01`**.
     - Đổi **`Game Default Map`** thành **`Lvl_DevourerShelter_01`**!
   - *(Tùy chọn giúp Cook siêu tốc)*: Vào `Project Settings -> Packaging -> Advanced -> List of maps to include in a packaged build` -> bấm dấu `+` thêm `/Game/Devourer/Maps/Lvl_DevourerShelter_01`.
2. **Bước 2 — Trang bị phím Thoát Văn Minh (`Quit Game`) cho bản độc lập:**
   - Mở `BP_TopDownPlayerController` của Template (hoặc mở `Blueprints -> Open Level Blueprint` của màn `Lvl_DevourerShelter_01`), trên `Event Graph`:
     - Chuột phải tìm sự kiện bàn phím **`Keyboard Q`** -> từ chân trắng **`Pressed`** kéo ra gọi Node **`Quit Game`**!
     - *(Có thể nối thêm một nút `Print String` trên `Event BeginPlay` của Level ghi: `"STANDALONE CHECK: Press [Q] to Exit Cleanly"` để vừa vào game là thấy hướng dẫn rõ ràng!)*.
   - Bấm **`Compile (✅)`** và **`Ctrl + Shift + S` (`Save All`)**!
3. **Bước 3 — Chạy dây chuyền `Package Project` ra thư mục ngoài dự án:**
   - Tạo một thư mục trống bên ngoài gốc project: **`D:\UEBuilds\DevourerSandbox_POA46\`**.
   - Trên thanh công cụ chính của Unreal Editor, bấm **`Platforms -> Windows`**:
     - Chọn `Binary Configuration:` **`Development`** (để thấy rõ dòng chữ kiểm thử trên màn hình).
     - Bấm **`Package Project...`** -> trỏ vào thư mục **`D:\UEBuilds\DevourerSandbox_POA46\`** -> bấm *Select Folder*.
   - Bấm `Show Output Log` quan sát 3 pha `Build -> Cook -> Package` chạy tuần tự cho tới khi hiện dòng **`BUILD SUCCESSFUL`**!
4. **Bước 4 — Nghiệm thu chạy Độc Lập Ngoài Editor & Thoát Sạch:**
   - Lưu toàn bộ (`Ctrl + Shift + S`), rồi **ĐÓNG HẲN CỬA SỔ UNREAL EDITOR LẪN VISUAL STUDIO** (chứng minh bản game chạy không cần dựa hơi bất kỳ công cụ phát triển nào!).
   - Mở Windows Explorer vào `D:\UEBuilds\DevourerSandbox_POA46\Windows\`, nháy đúp chạy **`DevourerSandbox.exe`**:
     1. Xác nhận game khởi động thẳng vào đúng **căn hầm tối `Lvl_DevourerShelter_01`** với tinh thể `Theiti` tỏa sáng xanh ngọc (chứ không vào nhầm `TopDownMap`!).
     2. Điều khiển nhân vật đi xuyên qua vùng thảm rêu `NoCollision` và đụng thử trụ chặn `BlockAll`.
     3. Bấm phím **`Q`** trên bàn phím: cửa sổ game lập tức đóng lại êm ái, trả anh về màn hình Windows sạch gọn!
5. **Bước 5 — Chuẩn bị `.gitattributes` cho `Git LFS` & Tạo gói Sao Lưu Nguồn Sạch:**
   - Đặt tệp **`.gitattributes`** chuẩn ở Mục 11 vào `D:\UEProjects\DevourerSandbox\.gitattributes` (nếu dùng Git cho dự án này, chạy `git lfs install` trước khi commit `.gitattributes` và `Content/`).
   - Chọn đúng **Tứ Trụ Nguồn Gốc**: `DevourerSandbox.uproject`, `Source/`, `Content/`, `Config/` (cùng `.gitignore`, `.gitattributes`, `TOOLCHAIN_MANIFEST.md`), chuột phải nén thành `D:\UEBuilds\DevourerSandbox_POA46_CleanSource.zip` (quan sát dung lượng gói `.zip` nhẹ tênh so với cả thư mục gốc!).
6. **Bước 6 — DIỄN TẬP PHỤC HỒI SẠCH VÀO THƯ MỤC RIÊNG (`Clean-Room Recovery`):**
   - Tạo thư mục thử nghiệm mới cứng: **`D:\UERecoveryTest\DevourerSandbox\`**.
   - Giải nén tệp `DevourerSandbox_POA46_CleanSource.zip` vào `D:\UERecoveryTest\DevourerSandbox\` (kiểm tra thấy hoàn toàn chưa có `Binaries/`, `Intermediate/`, `Saved/`, `.sln`).
   - Tại `D:\UERecoveryTest\DevourerSandbox\`, bấm chuột phải vào `DevourerSandbox.uproject` -> **`Generate Visual Studio project files`**.
   - Mở `D:\UERecoveryTest\DevourerSandbox\DevourerSandbox.sln` bằng Visual Studio 2022 -> chọn **`Development Editor` | `Win64`** -> chuột phải `Games -> DevourerSandbox -> Build` -> xác nhận **`Build: 1 succeeded, 0 failed`**!
7. **Bước 7 — Mở Bản Phục Hồi Kiểm Chứng Hoàn Hảo:**
   - Nháy đúp mở `D:\UERecoveryTest\DevourerSandbox\DevourerSandbox.uproject`: Editor tự động mở thẳng vào căn hầm `Lvl_DevourerShelter_01`, bấm `Play` chạy mượt 100% không thiếu 1 tài sản nào! *(Kiểm chứng xong, đóng bản `UERecoveryTest` lại — anh vừa hoàn thành trọn vẹn bài diễn tập cứu hộ dự án chuẩn studio!).*

---

### 18. Lab 02 (Mã Nguồn C++20 Kiểm Chứng Thực Tế `16/16 PASS`): Bộ Công Cụ `Devourer Packaging, Git LFS & Recovery Auditor`

Bộ công cụ C++20 gồm **3 file** dưới đây tự động hóa toàn bộ **4 cổng kiểm toán sống còn của Bài 046**:
1. **`InspectDefaultEngineMapsIni`**: Phân tích cú pháp tệp `Config/DefaultEngine.ini`, bóc tách mục `[/Script/EngineSettings.GameMapsSettings]` để bắt sống lỗi kinh điển quên đồng bộ `GameDefaultMap` với `EditorStartupMap` (`CA-02`, `CA-03`).
2. **`ValidatePackagingOutputDirectory`**: Chuẩn hóa đường dẫn đa hệ gạch chéo `\` / `/` không phân biệt hoa thường để chặn đứng hành vi xuất bản đóng gói chui ngược vào bên trong thư mục gốc của Project (`CA-06`), đồng thời không báo nhầm với thư mục anh em trùng tiền tố tên như `D:\UEProjects\DevourerSandbox_Packaged` (`CA-05`)!
3. **`AuditBackupArchiveManifest`**: Kiểm định danh sách tệp của gói sao lưu, vạch trần cả 3 thảm họa mất trắng dự án: chỉ sao lưu nhầm thư mục `Cache` (`CA-09`), chỉ giữ mỗi bản `.exe / .pak` đã nướng một chiều (`CA-10`), hoặc bỏ quên thư mục `Config/` (`CA-11`), đồng thời nhắc nhở nếu kéo thừa hàng GB rác cache vào gói nén (`CA-12`)!
4. **`InspectGitAttributesForUeLfs`**: Xác minh `.gitattributes` đã theo dõi `*.uasset` và `*.umap` bằng `Git LFS` và chặn lỗi tai hại ép nhầm mã nguồn văn bản `*.cpp / *.h` vào LFS làm hỏng `git diff` (`CA-13..CA-15`)!

#### File 1/3: `ue_package_backup_auditor.h`

```cpp
#ifndef POA46_UE_PACKAGE_BACKUP_AUDITOR_H
#define POA46_UE_PACKAGE_BACKUP_AUDITOR_H

#include <string>
#include <vector>

namespace devourer::ue_pkg {

struct DefaultMapsConfigReport {
    bool foundGameMapsSection{false};
    std::string editorStartupMap{};
    std::string gameDefaultMap{};
    bool standaloneLaunchesExpectedMap{false};
};

enum class OutputDirVerdict {
    CleanExternalDirectory,
    EmptyPath,
    NestedInsideProjectRootHazard
};

struct BackupManifestReport {
    bool hasUProjectFile{false};
    bool hasSourceDir{false};
    bool hasContentDir{false};
    bool hasConfigDir{false};
    bool containsOnlyCookedPakBuild{false};
    std::vector<std::string> bloatedCacheEntries{};

    bool canRecoverAndRebuildFromScratch{false};
    bool isLeanCleanArchive{false};
};

struct GitLfsConfigReport {
    bool tracksUAssetWithLfs{false};
    bool tracksUMapWithLfs{false};
    bool accidentallyForcesCppSourceIntoLfs{false};
    bool isCleanUeGitLfsSetup{false};
};

// 1. Parses Config/DefaultEngine.ini to verify GameDefaultMap vs EditorStartupMap
DefaultMapsConfigReport InspectDefaultEngineMapsIni(
    const std::vector<std::string>& iniLines,
    const std::string& expectedMapAssetPath);

// 2. Ensures standalone packaged output is NOT dumped inside the project root!
OutputDirVerdict ValidatePackagingOutputDirectory(
    const std::string& projectRootPath,
    const std::string& packageOutputPath);

// 3. Audits a backup folder/zip manifest to verify clean-room recoverability
BackupManifestReport AuditBackupArchiveManifest(
    const std::vector<std::string>& topLevelEntries);

// 4. Audits .gitattributes rules for Unreal binary assets vs text C++ source
GitLfsConfigReport InspectGitAttributesForUeLfs(
    const std::vector<std::string>& gitAttributesLines);

} // namespace devourer::ue_pkg

#endif // POA46_UE_PACKAGE_BACKUP_AUDITOR_H
```

#### File 2/3: `ue_package_backup_auditor.cpp`

```cpp
#include "ue_package_backup_auditor.h"

#include <cctype>
#include <cstddef>

namespace devourer::ue_pkg {

namespace {

std::string TrimAsciiWhitespace(const std::string& text) {
    std::size_t first{0};
    while (first < text.size() &&
           std::isspace(static_cast<unsigned char>(text[first])) != 0) {
        ++first;
    }
    std::size_t last{text.size()};
    while (last > first &&
           std::isspace(static_cast<unsigned char>(text[last - 1U])) != 0) {
        --last;
    }
    return text.substr(first, last - first);
}

std::string NormalizePathSlashesLower(const std::string& rawPath) {
    std::string norm{};
    norm.reserve(rawPath.size());
    for (unsigned char ch : rawPath) {
        if (ch == '\\') {
            norm.push_back('/');
        } else if (ch < 128U) {
            norm.push_back(static_cast<char>(std::tolower(ch)));
        } else {
            norm.push_back(static_cast<char>(ch));
        }
    }
    while (norm.size() > 1U && norm.back() == '/') {
        norm.pop_back();
    }
    return norm;
}

std::string StripTrailingSlashes(const std::string& entry) {
    std::string clean{TrimAsciiWhitespace(entry)};
    while (!clean.empty() && (clean.back() == '/' || clean.back() == '\\')) {
        clean.pop_back();
    }
    return clean;
}

bool EndsWithIgnoreCase(const std::string& text, const std::string& suffix) {
    if (text.size() < suffix.size()) {
        return false;
    }
    for (std::size_t i{0}; i < suffix.size(); ++i) {
        const unsigned char a{
            static_cast<unsigned char>(text[text.size() - suffix.size() + i])};
        const unsigned char b{static_cast<unsigned char>(suffix[i])};
        if (std::tolower(a) != std::tolower(b)) {
            return false;
        }
    }
    return true;
}

} // namespace

DefaultMapsConfigReport InspectDefaultEngineMapsIni(
    const std::vector<std::string>& iniLines,
    const std::string& expectedMapAssetPath) {
    DefaultMapsConfigReport report{};
    bool insideGameMapsSection{false};

    for (const std::string& rawLine : iniLines) {
        const std::string line{TrimAsciiWhitespace(rawLine)};
        if (line.empty() || line[0] == ';' || line[0] == '#') {
            continue;
        }
        if (line.front() == '[' && line.back() == ']') {
            insideGameMapsSection =
                (line == "[/Script/EngineSettings.GameMapsSettings]");
            if (insideGameMapsSection) {
                report.foundGameMapsSection = true;
            }
            continue;
        }

        if (!insideGameMapsSection) {
            continue;
        }

        const std::size_t eqPos{line.find('=')};
        if (eqPos == std::string::npos) {
            continue;
        }
        const std::string key{TrimAsciiWhitespace(line.substr(0, eqPos))};
        const std::string val{TrimAsciiWhitespace(line.substr(eqPos + 1U))};

        if (key == "EditorStartupMap") {
            report.editorStartupMap = val;
        } else if (key == "GameDefaultMap") {
            report.gameDefaultMap = val;
        }
    }

    if (!expectedMapAssetPath.empty() && !report.gameDefaultMap.empty()) {
        // In UE5 DefaultEngine.ini, GameDefaultMap may be written either as
        // "/Game/Devourer/Maps/Lvl_DevourerShelter_01" or with ".Lvl_DevourerShelter_01" suffix
        report.standaloneLaunchesExpectedMap =
            (report.gameDefaultMap == expectedMapAssetPath) ||
            (report.gameDefaultMap.find(expectedMapAssetPath + ".") == 0U);
    }

    return report;
}

OutputDirVerdict ValidatePackagingOutputDirectory(
    const std::string& projectRootPath,
    const std::string& packageOutputPath) {
    const std::string cleanProj{
        NormalizePathSlashesLower(TrimAsciiWhitespace(projectRootPath))};
    const std::string cleanOut{
        NormalizePathSlashesLower(TrimAsciiWhitespace(packageOutputPath))};

    if (cleanProj.empty() || cleanOut.empty()) {
        return OutputDirVerdict::EmptyPath;
    }

    if (cleanOut == cleanProj) {
        return OutputDirVerdict::NestedInsideProjectRootHazard;
    }

    const std::string projPrefix{cleanProj + "/"};
    if (cleanOut.find(projPrefix) == 0U) {
        return OutputDirVerdict::NestedInsideProjectRootHazard;
    }

    return OutputDirVerdict::CleanExternalDirectory;
}

BackupManifestReport AuditBackupArchiveManifest(
    const std::vector<std::string>& topLevelEntries) {
    BackupManifestReport report{};
    bool sawExeOrPak{false};

    for (const std::string& rawEntry : topLevelEntries) {
        const std::string entry{StripTrailingSlashes(rawEntry)};
        if (entry.empty()) {
            continue;
        }

        if (EndsWithIgnoreCase(entry, ".uproject")) {
            report.hasUProjectFile = true;
        } else if (entry == "Source") {
            report.hasSourceDir = true;
        } else if (entry == "Content") {
            report.hasContentDir = true;
        } else if (entry == "Config") {
            report.hasConfigDir = true;
        } else if (entry == "Binaries" ||
                   entry == "Intermediate" ||
                   entry == "Saved" ||
                   entry == "DerivedDataCache" ||
                   entry == ".vs" ||
                   EndsWithIgnoreCase(entry, ".sln")) {
            report.bloatedCacheEntries.push_back(entry);
        } else if (EndsWithIgnoreCase(entry, ".exe") ||
                   EndsWithIgnoreCase(entry, ".pak") ||
                   EndsWithIgnoreCase(entry, ".ucas") ||
                   entry == "Windows") {
            sawExeOrPak = true;
        }
    }

    const bool hasAllFourPillars{
        report.hasUProjectFile &&
        report.hasSourceDir &&
        report.hasContentDir &&
        report.hasConfigDir};

    report.containsOnlyCookedPakBuild =
        sawExeOrPak && !report.hasUProjectFile && !report.hasSourceDir;
    report.canRecoverAndRebuildFromScratch = hasAllFourPillars;
    report.isLeanCleanArchive =
        hasAllFourPillars && report.bloatedCacheEntries.empty();
    return report;
}

GitLfsConfigReport InspectGitAttributesForUeLfs(
    const std::vector<std::string>& gitAttributesLines) {
    GitLfsConfigReport report{};

    for (const std::string& rawLine : gitAttributesLines) {
        const std::string line{TrimAsciiWhitespace(rawLine)};
        if (line.empty() || line[0] == '#') {
            continue;
        }
        const bool usesLfs{line.find("filter=lfs") != std::string::npos};
        if (!usesLfs) {
            continue;
        }

        if (line.find("*.uasset") == 0U) {
            report.tracksUAssetWithLfs = true;
        } else if (line.find("*.umap") == 0U) {
            report.tracksUMapWithLfs = true;
        } else if (line.find("*.cpp") == 0U ||
                   line.find("*.h") == 0U ||
                   line.find("*.ini") == 0U ||
                   line.find("*.uproject") == 0U) {
            report.accidentallyForcesCppSourceIntoLfs = true;
        }
    }

    report.isCleanUeGitLfsSetup =
        report.tracksUAssetWithLfs &&
        report.tracksUMapWithLfs &&
        !report.accidentallyForcesCppSourceIntoLfs;
    return report;
}

} // namespace devourer::ue_pkg
```

#### File 3/3: `ue_package_backup_main.cpp`

```cpp
#include "ue_package_backup_auditor.h"

#include <iostream>
#include <string>
#include <vector>

namespace {

using devourer::ue_pkg::AuditBackupArchiveManifest;
using devourer::ue_pkg::BackupManifestReport;
using devourer::ue_pkg::DefaultMapsConfigReport;
using devourer::ue_pkg::GitLfsConfigReport;
using devourer::ue_pkg::InspectDefaultEngineMapsIni;
using devourer::ue_pkg::InspectGitAttributesForUeLfs;
using devourer::ue_pkg::OutputDirVerdict;
using devourer::ue_pkg::ValidatePackagingOutputDirectory;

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
    std::cout << "=== POA46 LAB 02: DEVOURER PACKAGING, GIT LFS & RECOVERY AUDITOR ===\n";
    TestSuite suite{};

    const std::string targetShelterMap{
        "/Game/Devourer/Maps/Lvl_DevourerShelter_01"};

    // 1. Clean DefaultEngine.ini where BOTH EditorStartupMap & GameDefaultMap point to Shelter!
    const std::vector<std::string> cleanEngineIni{
        "; DevourerSandbox DefaultEngine.ini",
        "[/Script/EngineSettings.GameMapsSettings]",
        "EditorStartupMap=/Game/Devourer/Maps/Lvl_DevourerShelter_01.Lvl_DevourerShelter_01",
        "GameDefaultMap=/Game/Devourer/Maps/Lvl_DevourerShelter_01.Lvl_DevourerShelter_01",
        "GlobalDefaultGameMode=/Script/DevourerSandbox.DevourerSandboxGameMode"};
    const DefaultMapsConfigReport cleanMaps{
        InspectDefaultEngineMapsIni(cleanEngineIni, targetShelterMap)};
    suite.Expect(
        cleanMaps.foundGameMapsSection &&
            cleanMaps.standaloneLaunchesExpectedMap,
        "CA-01",
        "Verifies GameDefaultMap in DefaultEngine.ini launches Lvl_DevourerShelter_01 in standalone build");

    // 2. Classic Beginner Trap: Set EditorStartupMap, but forgot GameDefaultMap (still TopDownMap)!
    const std::vector<std::string> mismatchedEngineIni{
        "[/Script/EngineSettings.GameMapsSettings]",
        "EditorStartupMap=/Game/Devourer/Maps/Lvl_DevourerShelter_01.Lvl_DevourerShelter_01",
        "GameDefaultMap=/Game/TopDown/Maps/TopDownMap.TopDownMap"};
    const DefaultMapsConfigReport mismatchMaps{
        InspectDefaultEngineMapsIni(mismatchedEngineIni, targetShelterMap)};
    suite.Expect(
        mismatchMaps.foundGameMapsSection &&
            !mismatchMaps.standaloneLaunchesExpectedMap &&
            mismatchMaps.gameDefaultMap.find("TopDownMap") != std::string::npos,
        "CA-02",
        "Catches classic trap: Editor opens Shelter, but standalone .exe launches old TopDownMap!");

    // 3. Missing GameDefaultMap entry completely
    const std::vector<std::string> emptyMapIni{
        "[/Script/EngineSettings.GameMapsSettings]",
        "EditorStartupMap=/Game/Devourer/Maps/Lvl_DevourerShelter_01"};
    const DefaultMapsConfigReport missingGameMap{
        InspectDefaultEngineMapsIni(emptyMapIni, targetShelterMap)};
    suite.Expect(
        !missingGameMap.standaloneLaunchesExpectedMap &&
            missingGameMap.gameDefaultMap.empty(),
        "CA-03",
        "Detects empty/unset GameDefaultMap before packaging produces black screen");

    // 4-7. Packaging Output Folder validation (External vs Nested inside Project Root!)
    suite.Expect(
        ValidatePackagingOutputDirectory(
            "D:\\UEProjects\\DevourerSandbox",
            "D:\\UEBuilds\\DevourerSandbox_v01") ==
            OutputDirVerdict::CleanExternalDirectory,
        "CA-04",
        "Approves external sibling build directory D:\\UEBuilds\\DevourerSandbox_v01");

    suite.Expect(
        ValidatePackagingOutputDirectory(
            "D:\\UEProjects\\DevourerSandbox",
            "D:\\UEProjects\\DevourerSandbox_Packaged") ==
            OutputDirVerdict::CleanExternalDirectory,
        "CA-05",
        "Approves sibling folder sharing prefix name (DevourerSandbox_Packaged) without false positive");

    suite.Expect(
        ValidatePackagingOutputDirectory(
            "D:\\UEProjects\\DevourerSandbox",
            "D:\\UEProjects\\DevourerSandbox\\PackagedBuilds\\Windows") ==
            OutputDirVerdict::NestedInsideProjectRootHazard,
        "CA-06",
        "Blocks packaging output nested INSIDE project root folder");

    suite.Expect(
        ValidatePackagingOutputDirectory("D:\\UEProjects\\DevourerSandbox", "") ==
            OutputDirVerdict::EmptyPath,
        "CA-07",
        "Rejects empty packaging output path cleanly");

    // 8-12. Backup & Clean-Room Recovery Manifest Auditing
    const BackupManifestReport leanGoldBackup{AuditBackupArchiveManifest({
        "DevourerSandbox.uproject",
        "Source/",
        "Content/",
        "Config/",
        ".gitignore",
        ".gitattributes",
        "TOOLCHAIN_MANIFEST.md"})};
    suite.Expect(
        leanGoldBackup.canRecoverAndRebuildFromScratch &&
            leanGoldBackup.isLeanCleanArchive &&
            leanGoldBackup.bloatedCacheEntries.empty(),
        "CA-08",
        "Approves lean Four-Pillar backup (.uproject + Source + Content + Config) as 100% recoverable");

    // Disaster 1: Mistaking cache folders (Intermediate + DerivedDataCache + Saved) for the project!
    const BackupManifestReport cacheOnlyDisaster{AuditBackupArchiveManifest({
        "Intermediate/",
        "DerivedDataCache/",
        "Saved/",
        "Binaries/",
        "DevourerSandbox.sln"})};
    suite.Expect(
        !cacheOnlyDisaster.canRecoverAndRebuildFromScratch &&
            cacheOnlyDisaster.bloatedCacheEntries.size() == 5U,
        "CA-09",
        "Rejects cache-only backup (Intermediate/DDC/Binaries/.sln without Source/Content/.uproject)!");

    // Disaster 2: Keeping ONLY the packaged Windows/.exe/.pak build thinking it can be edited later!
    const BackupManifestReport cookedOnlyDisaster{AuditBackupArchiveManifest({
        "Windows/",
        "DevourerSandbox.exe",
        "DevourerSandbox-Windows.pak",
        "DevourerSandbox-Windows.ucas"})};
    suite.Expect(
        !cookedOnlyDisaster.canRecoverAndRebuildFromScratch &&
            cookedOnlyDisaster.containsOnlyCookedPakBuild,
        "CA-10",
        "Flags one-way cooked .exe/.pak build: playable standalone, CANNOT recover editable project!");

    // Disaster 3: Missing Config/ pillar (loses Input mappings, Default Maps & Collision settings!)
    const BackupManifestReport missingConfigBackup{AuditBackupArchiveManifest({
        "DevourerSandbox.uproject",
        "Source/",
        "Content/"})};
    suite.Expect(
        !missingConfigBackup.canRecoverAndRebuildFromScratch &&
            !missingConfigBackup.hasConfigDir,
        "CA-11",
        "Flags backup missing Config/ folder (would lose GameDefaultMap & project settings)");

    // Bloated backup: recoverable, but drags 8GB of Intermediate/DerivedDataCache/Saved along!
    const BackupManifestReport bloatedBackup{AuditBackupArchiveManifest({
        "DevourerSandbox.uproject",
        "Source",
        "Content",
        "Config",
        "Intermediate",
        "DerivedDataCache",
        "Saved"})};
    suite.Expect(
        bloatedBackup.canRecoverAndRebuildFromScratch &&
            !bloatedBackup.isLeanCleanArchive &&
            bloatedBackup.bloatedCacheEntries.size() == 3U,
        "CA-12",
        "Distinguishes recoverable-but-bloated archive (dragging Intermediate/DDC/Saved) from lean archive");

    // 13-16. Git LFS (.gitattributes) inspection for Unreal Engine projects
    const std::vector<std::string> cleanGitAttributes{
        "# Unreal Engine binary assets tracked via Git LFS",
        "*.uasset filter=lfs diff=lfs merge=lfs -text",
        "*.umap filter=lfs diff=lfs merge=lfs -text",
        "*.png filter=lfs diff=lfs merge=lfs -text",
        "*.wav filter=lfs diff=lfs merge=lfs -text"};
    const GitLfsConfigReport cleanLfs{
        InspectGitAttributesForUeLfs(cleanGitAttributes)};
    suite.Expect(
        cleanLfs.isCleanUeGitLfsSetup &&
            cleanLfs.tracksUAssetWithLfs &&
            cleanLfs.tracksUMapWithLfs,
        "CA-13",
        "Approves .gitattributes tracking *.uasset & *.umap via Git LFS while keeping C++ as text");

    const std::vector<std::string> missingUMapLfs{
        "*.uasset filter=lfs diff=lfs merge=lfs -text"};
    suite.Expect(
        !InspectGitAttributesForUeLfs(missingUMapLfs).isCleanUeGitLfsSetup,
        "CA-14",
        "Catches .gitattributes forgetting *.umap binary level files");

    const std::vector<std::string> brokenCppInLfs{
        "*.uasset filter=lfs diff=lfs merge=lfs -text",
        "*.umap filter=lfs diff=lfs merge=lfs -text",
        "*.cpp filter=lfs diff=lfs merge=lfs -text"}; // Destroys git diff on C++ code!
    const GitLfsConfigReport badCppLfs{
        InspectGitAttributesForUeLfs(brokenCppInLfs)};
    suite.Expect(
        badCppLfs.accidentallyForcesCppSourceIntoLfs &&
            !badCppLfs.isCleanUeGitLfsSetup,
        "CA-15",
        "Catches mistake forcing *.cpp text source files into binary Git LFS (breaks git diff!)");

    suite.Expect(
        !InspectGitAttributesForUeLfs({}).isCleanUeGitLfsSetup,
        "CA-16",
        "Handles empty .gitattributes cleanly");

    std::cout << "----------------------------------------------------------------------\n";
    std::cout << "SUMMARY: " << suite.passed << "/" << suite.total << " CHECKS PASSED\n";
    return (suite.passed == suite.total) ? 0 : 1;
}
```

---

### 19. Biên Dịch, Chạy Kiểm Chứng `16/16 PASS` (Debug / Release `-O2` / ASan+UBSan+LSan) & Log Đầu Ra Thực Tế

- **Lệnh biên dịch trên Windows (Developer Command Prompt for VS 2022):**
  ```text
  cl /std:c++20 /W4 /WX /EHsc ue_package_backup_auditor.cpp ue_package_backup_main.cpp /Fe:poa46_pkg_auditor.exe
  poa46_pkg_auditor.exe
  ```
- **Lệnh biên dịch & kiểm định 3 chế độ đã chạy thực nghiệm trên máy chủ GCC 13.3:**
  ```text
  g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -O0 -D_GLIBCXX_ASSERTIONS ue_package_backup_auditor.cpp ue_package_backup_main.cpp -o poa46_debug && ./poa46_debug
  g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 ue_package_backup_auditor.cpp ue_package_backup_main.cpp -o poa46_release && ./poa46_release
  g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer ue_package_backup_auditor.cpp ue_package_backup_main.cpp -o poa46_asan && ./poa46_asan
  ```
- **Kết quả xuất ra thực tế (`16/16 PASS`, `0` cảnh báo, `0` lỗi bộ nhớ):**
  ```text
  === POA46 LAB 02: DEVOURER PACKAGING, GIT LFS & RECOVERY AUDITOR ===
  [PASS] CA-01 - Verifies GameDefaultMap in DefaultEngine.ini launches Lvl_DevourerShelter_01 in standalone build
  [PASS] CA-02 - Catches classic trap: Editor opens Shelter, but standalone .exe launches old TopDownMap!
  [PASS] CA-03 - Detects empty/unset GameDefaultMap before packaging produces black screen
  [PASS] CA-04 - Approves external sibling build directory D:\UEBuilds\DevourerSandbox_v01
  [PASS] CA-05 - Approves sibling folder sharing prefix name (DevourerSandbox_Packaged) without false positive
  [PASS] CA-06 - Blocks packaging output nested INSIDE project root folder
  [PASS] CA-07 - Rejects empty packaging output path cleanly
  [PASS] CA-08 - Approves lean Four-Pillar backup (.uproject + Source + Content + Config) as 100% recoverable
  [PASS] CA-09 - Rejects cache-only backup (Intermediate/DDC/Binaries/.sln without Source/Content/.uproject)!
  [PASS] CA-10 - Flags one-way cooked .exe/.pak build: playable standalone, CANNOT recover editable project!
  [PASS] CA-11 - Flags backup missing Config/ folder (would lose GameDefaultMap & project settings)
  [PASS] CA-12 - Distinguishes recoverable-but-bloated archive (dragging Intermediate/DDC/Saved) from lean archive
  [PASS] CA-13 - Approves .gitattributes tracking *.uasset & *.umap via Git LFS while keeping C++ as text
  [PASS] CA-14 - Catches .gitattributes forgetting *.umap binary level files
  [PASS] CA-15 - Catches mistake forcing *.cpp text source files into binary Git LFS (breaks git diff!)
  [PASS] CA-16 - Handles empty .gitattributes cleanly
  ----------------------------------------------------------------------
  SUMMARY: 16/16 CHECKS PASSED
  ```

---

### 20. Cảm Giác Tự Hào Đầu Tiên Của Một Người Làm Game: Nhìn Cửa Sổ `DevourerSandbox.exe` Chạy Độc Lập Trên Thanh Taskbar!

Đừng bỏ qua cảm xúc rất đặc biệt ở Bước 4 của Lab 01 anh nhé! Khi cả Unreal Editor lẫn Visual Studio đều đã tắt hoàn toàn, và anh nháy đúp vào biểu tượng `DevourerSandbox.exe` thấy căn hầm phát quang sinh học `Theiti` của riêng mình bật lên mượt mà trên màn hình Windows — đó chính là khoảnh khắc trò chơi của anh bước ra khỏi "phòng thí nghiệm" để trở thành một **phần mềm độc lập thật sự**!

---

# CHẶNG 6 — PHẦN VI & VII. QUY TRÌNH PHỐI HỢP CÙNG AI ĐỌC LOG `PACKAGING`, 8 BÀI TẬP THỰC CHIẾN & CHECKLIST NGHIỆM THU

### 21. Quy Trình Phối Hợp Cùng AI Ở Bài 046 (Cung Cấp Đúng `TOOLCHAIN_MANIFEST.md` & Dòng `Error:` Đầu Tiên Của `UAT / Cooker`)

Mỗi phiên bản Unreal (`5.4`, `5.5`, `5.6`...) có vị trí menu `Platforms -> Windows` hoặc chi tiết cờ đóng gói hơi khác nhau đôi chút. Khi cần AI dẫn đường hoặc đọc log lỗi đóng gói, hãy luôn đính kèm thông số phiên bản anh đã ghi sổ ở Bài 041 và trích đúng vùng lỗi thật trong `Output Log`:

#### Mẫu Prompt Chuẩn Gửi Log Lỗi `Package Project` Cho AI
> *"Anh đang thực hành Bài 046 (Đóng gói sớm project Unreal C++ cho Windows 64-bit) trên cấu hình máy từ `TOOLCHAIN_MANIFEST.md`: `[UE 5.x.x, VS 2022 17.xx, MSVC 14.xx, Windows SDK 10.0.xxxxx]`.*
> *- Thư mục gốc dự án: `D:\UEProjects\DevourerSandbox`.*
> *- Thư mục đích xuất bản đóng gói: `D:\UEBuilds\DevourerSandbox_POA46` (Cấu hình `Development`).*
> *- Trong `Output Log`, lệnh đóng gói dừng lại với các dòng chứa từ khóa `Error:` phía trên dòng kết luận `Unknown Error` như sau:*
> ```text
> [Dán 15 - 30 dòng quanh dòng Error: ĐẦU TIÊN trong Output Log vào đây!]
> ```
> *Yêu cầu (khóa phạm vi):*
> *1. Cho anh biết lỗi đang xảy ra ở công đoạn nào trong 3 công đoạn (`Build` C++, `Cook` tài sản, hay `Stage/Package` tệp)?*
> *2. Giải thích nguyên nhân gốc và chỉ hướng dẫn thao tác sửa tối thiểu — tuyệt đối không xúi xóa bất kỳ mục nào trong Tứ Trụ Nguồn Gốc (`*.uproject`, `Source/`, `Content/`, `Config/`)."*

---

### 22. Bài Tập Thực Chiến (8 Bài A – H Có Đáp Án Đối Chiếu) & Checklist Nghiệm Thu Bài 046

#### Bài A (Phân tích 3 công đoạn `Build` · `Cook` · `Package` qua 3 dòng thông báo lỗi khác nhau)
Giả sử trong 3 lần bấm `Package Project`, cửa sổ `Output Log` báo 3 dòng lỗi gốc khác nhau dưới đây. Anh hãy chỉ rõ mỗi lỗi thuộc về công đoạn nào (**`1. Build`**, **`2. Cook`**, hay **`3. Stage & Package`**) và nguyên nhân của nó:
- **Dòng lỗi 1:** `DevourerSandboxCharacter.cpp(42): error C2065: 'UndefinedVariable': undeclared identifier`
- **Dòng lỗi 2:** `CookResults: Error: Error loading /Game/Devourer/Materials/M_OldDeletedMat! Referenced by Lvl_DevourerShelter_01`
- **Dòng lỗi 3:** `Error: System.IO.IOException: The process cannot access the file 'D:\UEBuilds\Test\Windows\DevourerSandbox.exe' because it is being used by another process.`

<details>
<summary>👉 Bấm để xem lời giải Bài A</summary>

1. **Dòng lỗi 1 -> Thuộc công đoạn `1. Build` (Biên dịch C++):** File mã nguồn `.cpp` đang gọi một tên biến chưa khai báo nên `MSVC` không dịch ra `DevourerSandbox.exe` được.
2. **Dòng lỗi 2 -> Thuộc công đoạn `2. Cook` (Nướng tài sản):** Màn chơi `Lvl_DevourerShelter_01` vẫn còn tham chiếu tới một Material cũ đã bị xóa cưỡng bức ngoài ổ đĩa nên trình Cooker không nướng màn chơi được (cần gán lại Material hợp lệ và chạy *Update Redirector References*).
3. **Dòng lỗi 3 -> Thuộc công đoạn `3. Stage & Package` (Đóng thùng tệp đích):** Bản game `DevourerSandbox.exe` ở thư mục đích vẫn đang mở chạy ngầm dưới Windows chưa tắt, làm khóa quyền ghi đè tệp mới của `UAT`!
</details>

---

#### Bài B (Bắt bệnh: Vì sao trong Editor mở đúng hầm `Devourer`, mà xuất `.exe` ra lại mở nhầm `TopDownMap`?)
Một học viên kiểm tra tệp `Config/DefaultEngine.ini` của dự án và thấy hai dòng sau:
```ini
[/Script/EngineSettings.GameMapsSettings]
EditorStartupMap=/Game/Devourer/Maps/Lvl_DevourerShelter_01.Lvl_DevourerShelter_01
GameDefaultMap=/Game/TopDown/Maps/TopDownMap.TopDownMap
```
1. Giải thích vì sao suốt 1 tuần làm việc trong Unreal Editor bạn ấy không hề nhận ra lỗi này, mãi tới hôm xuất bản `.exe` độc lập mới phát hiện?
2. Cần sửa ở đâu trong giao diện Editor để cả Editor lẫn bản `.exe` độc lập đều vào thẳng `Lvl_DevourerShelter_01`?

<details>
<summary>👉 Bấm để xem lời giải Bài B</summary>

1. Vì khi khởi động Unreal Editor để làm việc, Engine đọc dòng **`EditorStartupMap`** (đã trỏ đúng vào `Lvl_DevourerShelter_01`) và khi bấm `Play` trong Editor thì nó chạy ngay màn đang mở trên `Viewport`! Chỉ khi chạy bản game độc lập `.exe` ngoài Editor, Engine mới đọc dòng **`GameDefaultMap`** (hiện vẫn đang trỏ về `TopDownMap`!).
2. Vào **`Edit -> Project Settings -> Project -> Maps & Modes -> Default Maps`**, đổi ô **`Game Default Map`** thành **`Lvl_DevourerShelter_01`**, bấm `Save All` rồi đóng gói lại.
</details>

---

#### Bài C (Thẩm định 4 phương án Sao Lưu — Phương án nào sống, phương án nào chết?)
Bốn người bạn cùng chuẩn bị cài lại máy tính nên thực hiện 4 cách sao lưu dự án Unreal C++ khác nhau ra ổ cứng rời:
- **Người 1:** Chỉ sao lưu thư mục `D:\UEBuilds\Windows\` chứa bản game `MyGame.exe` và gói `MyGame-Windows.pak` vừa đóng gói hôm qua.
- **Người 2:** Chỉ sao lưu các thư mục nặng nhất trong project là `DerivedDataCache/`, `Intermediate/`, `Binaries/` và file `MyGame.sln`.
- **Người 3:** Sao lưu `MyGame.uproject`, `Source/` và `Content/`, nhưng bỏ lại thư mục `Config/` vì thấy nó toàn file `.ini` chữ nhỏ nhẹ vài chục `KB`.
- **Người 4:** Đóng Editor sau khi `Save All`, sao lưu đúng `MyGame.uproject`, `Source/`, `Content/`, `Config/` (kèm `.gitignore`, `.gitattributes`, `TOOLCHAIN_MANIFEST.md`).

Hãy phán quyết kết quả của từng người khi mang ổ cứng rời sang máy mới khôi phục để phát triển tiếp dự án!

<details>
<summary>👉 Bấm để xem lời giải Bài C</summary>

- **Người 1 (THẤT BẠI — Mất trắng mã nguồn sửa tiếp):** Bản `.exe + .pak` là thành phẩm đã nướng một chiều, chỉ chơi được chứ không thể mở ngược lại trong Unreal Editor để sửa C++ hay sửa Map!
- **Người 2 (THẤT BẠI HOÀN TOÀN — Mất `100%` dự án):** Toàn bộ những thứ cóp đi chỉ là bộ đệm sinh tạm và danh mục `.sln` rỗng ruột; không có `.uproject`, `Source/`, `Content/`, `Config/` thì không còn một dòng code hay một tài sản nào tồn tại!
- **Người 3 (HỎNG CẤU HÌNH NGHIÊM TRỌNG):** Mở được code và tài sản nhưng mất sạch thư mục `Config/` đồng nghĩa mất toàn bộ phím điều khiển Input, kênh va chạm tùy chỉnh, thiết lập đồ họa và `Game Default Map` của dự án!
- **Người 4 (THÀNH CÔNG `100%` & SIÊU GỌN NHẸ):** Đủ trọn vẹn **Tứ Trụ Nguồn Gốc** — sang máy mới chỉ cần chuột phải `.uproject -> Generate Visual Studio project files` -> `Build` trong VS là khôi phục hoàn hảo không thiếu một bit!
</details>

---

#### Bài D (Hiểu đúng ranh giới `Git` thường và `Git LFS` trong `.gitattributes`)
Khi viết tệp `.gitattributes` cho dự án Unreal C++, một bạn lười gõ từng đuôi `.uasset`, `.umap` nên viết đại một dòng duy nhất bao trùm tất cả:
`* filter=lfs diff=lfs merge=lfs -text`
Hãy giải thích vì sao dòng cấu hình "gom tất cả vào LFS" này sẽ phá hỏng quy trình làm việc C++ và Code Review với AI mà anh đã học ở **Bài 039**!

<details>
<summary>👉 Bấm để xem lời giải Bài D</summary>

- Khi viết `* filter=lfs...`, toàn bộ các tệp văn bản thuần của dự án (**`*.h`, `*.cpp`, `*.Build.cs`, `*.Target.cs`, `*.ini`, `*.uproject`**) cũng bị biến thành các phiếu con trỏ nhị phân LFS!
- Hậu quả: Trên GitHub Pull Request và trong công cụ `git diff`, anh **không còn nhìn thấy các dòng code `+` / `-` thay đổi từng câu lệnh C++ nữa** mà chỉ thấy mã băm SHA-256 vô hồn, không thể merge code tự động và còn lãng phí băng thông LFS vô ích! Quy tắc chuẩn: **Văn bản code/cấu hình giữ ở Git thường; chỉ các tệp tài sản nhị phân (`*.uasset`, `*.umap`, ảnh, âm thanh, mô hình 3D) mới đưa vào `Git LFS`!**
</details>

---

#### Bài E (Lỗi kinh điển khi chia sẻ bản chạy độc lập & Chọn thư mục xuất bản đóng gói)
1. Vì sao khi chọn thư mục đích cho lệnh `Platforms -> Windows -> Package Project`, anh **không được chọn** đường dẫn `D:\UEProjects\DevourerSandbox\OutputBuild\`?
2. Sau khi xuất ra `D:\UEBuilds\DevourerSandbox_POA46\Windows\`, anh muốn gửi bản chạy thử cho một người bạn không cài Unreal Engine. Anh cần nén cái gì gửi đi, và nếu máy tính của người bạn đó mới mua trắng tinh thiếu thư viện DirectX / Visual C++ Redistributable thì bộ cài bổ trợ nằm sẵn ở đâu bên trong thư mục `Windows/` đó?

<details>
<summary>👉 Bấm để xem lời giải Bài E</summary>

1. Đặt `OutputBuild` nằm bên trong thư mục gốc `D:\UEProjects\DevourerSandbox\` làm ô nhiễm cây thư mục dự án, dễ khiến công cụ quét tài sản/sao lưu của dự án nuốt nhầm hàng trăm MB tệp đóng gói nhị phân. Luôn xuất ra thư mục độc lập bên ngoài như `D:\UEBuilds\...`!
2. Phải nén **toàn bộ thư mục `Windows/`** (bao gồm cả `DevourerSandbox.exe` ngoài cùng, thư mục `Engine/` và `DevourerSandbox/Content/Paks/`). Và nếu máy người bạn mới cài Windows thiếu thư viện nền Microsoft DirectX / VC++ Runtime, ngay bên trong gói đã có sẵn bộ cài đặt chính chủ của Epic tại **`Windows\Engine\Extras\Redist\en-us\UEPrereqSetup_x64.exe`**!
</details>

---

#### Bài F (Thiết kế luồng thoát văn minh và kiểm tra cửa sổ cho bản chạy độc lập)
Trong bản chạy độc lập `DevourerSandbox.exe` ở giai đoạn Phần 06 (chưa học làm giao diện Menu chuột ở Bài 074):
1. Hãy nêu 2 Node Blueprint cần nối để người chơi bấm phím **`Q`** (hoặc **`Escape`**) là thoát hẳn chương trình về Windows an toàn.
2. Nếu đang mở game toàn màn hình mà muốn thu nhanh về dạng cửa sổ có thanh tiêu đề để nhìn song song với tờ checklist kiểm thử, anh bấm tổ hợp phím chuẩn nào của Windows/Unreal?

<details>
<summary>👉 Bấm để xem lời giải Bài F</summary>

1. Nối từ chân trắng `Pressed` của sự kiện bàn phím **`Keyboard Q`** (hoặc `Keyboard Escape` trong `PlayerController` / `Character` / `Level Blueprint`) đi thẳng vào Node **`Quit Game`** (`Specific Player = Get Player Controller(0)`, `Quit Preference = Quit`).
2. Bấm tổ hợp phím **`Alt + Enter`** để chuyển tức thì giữa *Fullscreen* (Toàn màn hình) và *Windowed* (Chế độ cửa sổ)!
</details>

---

#### Bài G (Viết hàm C++20 tính tỷ lệ tiết kiệm dung lượng khi loại bỏ thư mục `Cache` khỏi gói Sao Lưu!)
Giả sử mỗi mục trong thư mục gốc dự án được mô tả bởi `struct FolderSizeEntry { std::string name; std::uint64_t sizeMegabytes; };`.
Kết hợp hàm phân loại ở **Lab 02** (chỉ giữ lại các mục thuộc Tứ Trụ Nguồn Gốc: đuôi `.uproject`, `"Source"`, `"Content"`, `"Config"`), hãy viết một hàm C++20:
`std::uint64_t ComputeCleanBackupSizeMb(const std::vector<FolderSizeEntry>& entries)`
tính tổng dung lượng tính bằng `MB` của riêng gói Sao Lưu Nguồn Sạch (bỏ qua toàn bộ `Intermediate`, `DerivedDataCache`, `Binaries`, `Saved`, `.vs`, `.sln`!).

<details>
<summary>👉 Bấm để xem lời giải chuẩn C++20 Bài G</summary>

```cpp
#include <cstdint>
#include <string>
#include <vector>

struct FolderSizeEntry {
    std::string name{};
    std::uint64_t sizeMegabytes{0};
};

std::uint64_t ComputeCleanBackupSizeMb(
    const std::vector<FolderSizeEntry>& entries) {
    std::uint64_t cleanTotalMb{0};
    for (const FolderSizeEntry& item : entries) {
        const bool isUProject{
            item.name.size() >= 9U &&
            item.name.substr(item.name.size() - 9U) == ".uproject"};
        if (isUProject ||
            item.name == "Source" ||
            item.name == "Content" ||
            item.name == "Config") {
            cleanTotalMb += item.sizeMegabytes;
        }
    }
    return cleanTotalMb;
}
```
</details>

---

#### Bài H (Bẫy tâm lý khi Diễn tập Phục hồi dự án sang thư mục riêng)
Khi thực hành Bước 6 & Bước 7 của Lab 01 (phục hồi dự án sang `D:\UERecoveryTest\DevourerSandbox\`), một bạn vẫn để cửa sổ Unreal Editor của bản gốc `D:\UEProjects\DevourerSandbox\` mở dưới thanh Taskbar, rồi mở Epic Games Launcher bấm nhầm vào ô *Recent Project* đầu tiên (vẫn đang trỏ về `D:\UEProjects\...`), thấy hầm mở lên đẹp đẽ liền mừng rỡ kết luận *"Bản phục hồi chạy tốt rồi!"* — trong khi thực tế thư mục `D:\UERecoveryTest\` bạn ấy quên cóp cả thư mục `Source/` và chưa hề chạy `Build` lần nào!
Hãy nêu **3 dấu hiệu kiểm chứng bắt buộc** để khẳng định `100%` bản phục hồi trong thư mục mới thực sự độc lập và sống khỏe!

<details>
<summary>👉 Bấm để xem lời giải Bài H</summary>

1. **Đóng hoàn toàn mọi cửa sổ Unreal Editor và Visual Studio của bản gốc** trước khi bắt đầu chạm vào thư mục `D:\UERecoveryTest\`.
2. **Kiểm chứng sự tái sinh vật lý trên đĩa cứng tại thư mục mới:** Sau khi chạy *Generate Visual Studio project files* và bấm `Build` trên file `D:\UERecoveryTest\DevourerSandbox\DevourerSandbox.sln`, phải tận mắt thấy thư mục **`D:\UERecoveryTest\DevourerSandbox\Binaries\Win64\UnrealEditor-DevourerSandbox.dll`** vừa được sinh mới tinh với dấu thời gian hiện tại!
3. **Mở trực tiếp từ file `.uproject` nằm trong `D:\UERecoveryTest\DevourerSandbox\`** (không mở qua ô lối tắt cũ trên Launcher!) và xác nhận dự án vào đúng `Lvl_DevourerShelter_01`, bấm `Play` chạy đầy đủ logic!
</details>

---

### Bảng Checklist Tự Kiểm Nghiệm Thu Bài 046

Trước khi bước sang mảnh ghép tương tác cuối cùng của Phần 06 (**Bài 047 — `Tương tác bằng sự kiện Overlap`**), anh tự tích kiểm 6 tiêu chí hoàn thành sau:

- [ ] **Hiểu rõ dây chuyền `Build -> Cook -> Package`:** Giải thích được vai trò của từng bước và nhớ rõ dữ liệu đã *Cook* (`.pak` / `.ucas`) chỉ là thành phẩm một chiều không thể thay thế mã nguồn/tài sản gốc.
- [ ] **Khóa chuẩn `Game Default Map` & Lối thoát `Quit Game`:** Bản chạy độc lập `.exe` khởi động ngoài Editor vào thẳng đúng màn chơi `Lvl_DevourerShelter_01` (không nhầm map mẫu) và bấm phím thoát quay về Windows êm ái không kẹt toàn màn hình.
- [ ] **Cách ly sạch thư mục xuất bản đóng gói:** Luôn xuất bản đóng gói ra thư mục riêng bên ngoài gốc Project (như `D:\UEBuilds\...`), và hiểu muốn gửi game đi phải nén trọn thư mục `Windows/`.
- [ ] **Không bao giờ nhầm `Cache` với Nguồn Duy Nhất:** Thuộc lòng **Tứ Trụ Nguồn Gốc** (`*.uproject`, `Source/`, `Content/`, `Config/`) là thứ bắt buộc giữ, còn `DerivedDataCache/`, `Intermediate/`, `Binaries/`, `Saved/`, `.vs/`, `.sln` chỉ là dữ liệu tạm tái sinh được.
- [ ] **Nắm đúng quy tắc `Git LFS` cho Unreal:** Biết dùng `.gitattributes` đưa các tệp nhị phân (`*.uasset`, `*.umap`...) vào LFS trong khi giữ nguyên các tệp văn bản code C++ / `.ini` ở Git thường để bảo toàn `git diff`.
- [ ] **Hoàn thành bài Diễn tập Phục hồi sạch:** Đã thử khôi phục dự án chỉ từ Tứ Trụ Nguồn Gốc sang một thư mục độc lập mới, sinh lại `.sln`, build lại `.dll` và mở Editor chạy thành công `100%`.

---

> 🚀 **Điểm đến tiếp theo — Bài 047: TƯƠNG TÁC BẰNG SỰ KIỆN OVERLAP (Khoảnh Khắc Chiến Binh `Duplio` Bước Vào Vùng Mỏ `Theiti` Kích Hoạt Phản Ứng Sinh Học!)**
> Toàn bộ sân khấu căn hầm, ánh sáng phát quang, kiến trúc `Actor + Component` và cả đường ống đóng gói `.exe` độc lập đều đã nằm gọn trong tay anh! Ở **Bài 047** ngay kế tiếp, anh em mình sẽ nối sợi dây tương tác sống động nhất của Phần 06: bắt sự kiện **`OnComponentBeginOverlap`** và **`OnComponentEndOverlap`** khi nhân vật bước vào / bước ra khỏi vòng cầu cảm biến `HarvestZoneSphere` — kiểm tra nghiêm ngặt **`Other Actor` là ai** (để hòn đá hay bức tường chạm phải không kích hoạt bậy!), đổi màu chất liệu tinh thể từ sáng rực sang đá xám ngủ đông và cộng điểm thu hoạch **đúng quy tắc không cộng lặp tràn lan** khi đi ra đi vào nhiều lần, dọn đường thẳng tắp cho sản phẩm **Bài 048 — Thành tựu 6: Phòng Unreal Tương Tác**!
