# PATH OF AWAKENING — BÀI 032: THÀNH TỰU 4 — COMPONENT VÀ LẦN THEO LỖI
**Cột Mốc Ghép Sản Phẩm Khép Lại Phần 04 · Đóng Gói `BioHealthComponent` Tái Sử Dụng Đa Thực Thể (Tích Hợp Khe Giáp Đa Hình `std::unique_ptr<DamageMitigator>`) · Sơ Đồ Ownership Chuẩn Mực · Phòng Pháp Y Giải Phẫu & Sửa Tận Gốc 3 Mẫu Lỗi Thực Tế (`Compile/Link` · `Logic` · `Lifetime`) · Full Project `7` File C++20 & `16` Ca Nghiệm Thu (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Cột mốc khép lại **Phần 04 — Đối tượng và tài nguyên an toàn** (*Ghép sản phẩm / Milestone 4 — Bài thứ 8/8*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Tổ hợp kiến thức hội tụ (Bài 022 – 031):**
  - **Bài 022 & 023:** Tổ chức nhiều cặp tệp `.h`/`.cpp` độc lập, chốt bất biến bằng `assert` và bảng ca thử tự động.
  - **Bài 025 & 026:** `class` khóa dữ liệu `private`, `method const`, Constructor một bước có kẹp biên, vòng đời trên Stack và *Rule of Zero*.
  - **Bài 027:** Value Composition (*Has-A*) — tách `BioHealthComponent` thành linh kiện độc lập để lắp vào bất kỳ thực thể nào.
  - **Bài 028 & 029:** Con trỏ mượn không sở hữu (`T*`, `const T*`), nhánh không có mục tiêu (`nullptr`), sơ đồ lỗi vòng đời `T1 → T2 → T3` và bộ dò **AddressSanitizer**.
  - **Bài 030 & 031:** Chủ sở hữu độc quyền **`std::unique_ptr`** + **`std::make_unique`** (`0` chữ `new`/`delete`) kết hợp giao diện đa hình **`virtual` / `override` / `virtual destructor`**.
- **4 Sản phẩm nghiệm thu bắt buộc để đạt Thành tựu 4 (Đúng chuẩn Đề cương POA96):**
  1. **Hai (hoặc nhiều) đối tượng hoạt động độc lập tuyệt đối:** Ghép cùng lớp `BioHealthComponent` cho cả `Duplio`, `MyceliumNode` và `Invader` — bên này nhận đòn, hồi máu hay thay giáp không ảnh hưởng một bit nào sang bên kia.
  2. **Hồ sơ chẩn đoán 3 lỗi mẫu (`Compile/Link` · `Logic` · `Lifetime`):** Có giải thích rõ nguyên nhân gốc cơ học và đối chiếu kết quả thực tế trước/sau khi sửa.
  3. **Sơ đồ Ownership ngắn gọn, minh bạch:** Nhìn vào chỉ ra ngay trong 5 giây ai là *Owner* giải phóng tài nguyên, ai chỉ là *Borrower* mượn địa chỉ tạm thời.
  4. **Bản mã nguồn đa file (`7` tệp `.h`/`.cpp`) chạy đúng 100%** qua bộ `16` ca thử tự động trên cả Debug, Release và Sanitizer.

> [!TIP]
> **Lời nhắn dành cho lúc anh thong thả tự học tới đỉnh núi thứ 4 này:**
> Khi học tuần tự từ Bài 025 tới Bài 031 rồi đặt chân lên Bài 032, anh sẽ thấy một cảm giác cực kỳ đã: **không có thêm bất kỳ cú pháp C++ lạ lẫm nào bị nhồi thêm ở bài này cả!** Mọi viên gạch từ `private`, constructor, `const T&`, `nullptr`, `unique_ptr` tới `virtual`/`override` bỗng khớp vào nhau thành một linh kiện `BioHealthComponent` gọn gàng như đồng hồ Thụy Sĩ. Đặc biệt, Chặng 2 và Chặng 5 sẽ trao cho anh **"Tấm bản đồ pháp y 3 ngăn"** — để từ nay về sau, mỗi khi trình biên dịch báo đỏ hay chương trình chạy sai, anh biết chính xác mình đang đối mặt với loại bệnh gì và rút đúng ống nghe nào ra bắt mạch!

---

## Bản đồ 6 Chặng Tự Học & Ghép Sản Phẩm — Bài 032

| Chặng | Phần | Trọng tâm thiết kế, tích hợp & pháp y gỡ lỗi | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :---: | :---: |
| **Chặng 1** | **Phần I** | Bức tranh tiến hóa từ Bài 025 → 032; kiến trúc `BioHealthComponent` gắn khe giảm chấn đa hình `DamageMitigator`; **Sơ đồ Ownership ngắn chính thức**; chứng minh 2 đối tượng độc lập | `01 – 04` | ~20 phút |
| **Chặng 2** | **Phần II** | Bản đồ phân loại **3 họ lỗi của mọi dự án C++** (`Compile/Link` · `Logic` · `Lifetime`) và giải phẫu lý thuyết căn nguyên của từng lỗi mẫu | `05 – 08` | ~25 phút |
| **Chặng 3** | **Phần III** | Lộ trình **3 Buổi × 60 phút** hoàn thiện sản phẩm & tự tay thực nghiệm săn 3 lỗi mẫu trên Visual Studio 2022 / GCC cùng AI | `09 – 11` | ~15 phút |
| **Chặng 4** | **Phần IV** | **Full Source Code C++20 (`7` File Hoàn Chỉnh):** `DamageMitigator` + `BioHealthComponent` + `CombatActor` + Bộ `16` Ca Nghiệm Thu chạy xanh trên Debug, Release & ASan/LeakSanitizer | `12 – 14` | ~30 phút |
| **Chặng 5** | **Phần V** | **Hồ Sơ Thực Chứng 3 Lỗi Mẫu (Đã Chạy Thật Trước & Sau Sửa):** Biên bản Linker `undefined reference`, biên bản vỡ bất biến giáp tăng lậu, và biên bản ASan `heap-use-after-free` | `15 – 17` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | 8 bài tập tổng hợp khép lại Phần 04 (phân loại lỗi, bắt lỗi `multiple definition`, xưởng mod `ThresholdCapWard`, Debugger + ASan) & Checklist bước sang Phần 05 | `18 – 19` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. ĐÓNG GÓI `BioHealthComponent` TÁI SỬ DỤNG & SƠ ĐỒ OWNERSHIP CHUẨN MỰC

### 01. Nhìn Lại Hành Trình Tiến Hóa Qua 8 Bài Học Của Phần 04 (`025 → 032`)

Để thấy rõ mình đã đi được một quãng đường nền tảng vững chắc thế nào, anh hãy nhìn viên gạch sinh mệnh `BioHealth` đã lớn lên từng bước ra sao từ đầu Phần 04 tới hôm nay:

| Bài học | Mảnh ghép kỹ thuật đã rèn | Vết nứt cũ được khóa kín trên `BioHealthComponent` |
| :---: | :--- | :--- |
| **025** | `class`, `private`/`public`, `method const` | Cấm bên ngoài gán bừa `hp = -999` hay `hp = 99999`; đối tượng `const` vẫn đọc chỉ số mượt mà. |
| **026** | Constructor, Member Initializer List, Lifetime, *Rule of Zero* | Khởi tạo **1 bước** hợp lệ ngay từ giây chào đời (xóa bỏ kiểu nhớ gọi hàm `Configure` bước 2). |
| **027** | Value Composition (*Has-A*) & Chia trách nhiệm | Không dính một dòng code kho hàng hay nhịp đêm → tái sử dụng nguyên xi cho cả `Duplio`, `MyceliumNode` lẫn `Invader`! |
| **028** | Địa chỉ, Pointer `T*`/`const T*` và `nullptr` | Biểu diễn an toàn mục tiêu *"có thể không tồn tại"* và cho phép quan sát mà không chép dữ liệu. |
| **029** | Ownership vs Borrowing, sơ đồ `T1 → T2 → T3`, Sanitizer | Không giữ con trỏ treo qua các đợt cấp phát lại/thu hồi; dùng ASan kiểm chứng thay vì đoán mò. |
| **030** | RAII, `std::unique_ptr` & `std::make_unique` | Sở hữu tài nguyên mở rộng trên Heap với `0` chữ `new`/`delete`, tự dọn `100%` không rò rỉ. |
| **031** | Kế thừa giao diện `virtual` / `override` & `virtual destructor` | Mở rộng vô hạn các biến thể lá chắn giảm sát thương mà không phải sửa lại lớp `BioHealthComponent`! |

---

### 02. Kiến Trúc `BioHealthComponent` Của Thành Tựu 4: Tận Dụng Code Đã Có + Khe Lá Chắn Đa Hình

Đề cương Bài 032 dặn rất thực tế: **"Tận dụng code đã có."** Trong công nghiệp phần mềm, một kỹ sư giỏi không đập đi viết lại từ đầu thứ đã chạy đúng 16 ca thử, mà **giữ nguyên phần lõi ổn định** và ghép thêm điểm mở rộng sạch sẽ:

1. **Phần lõi giữ nguyên 100% từ Bài 026–031:**
   - Cụm dữ liệu sinh mệnh `private`: `ownerTag_`, `maxHp_`, `currentHp_`, `maxShield_`, `bioShield_`, `sanitized_`.
   - Luật cốt lõi: Constructor tự kẹp biên đầu vào; sát thương trừ vào `bioShield_` trước, phần dư mới trừ vào `currentHp_`; hồi máu `RegenerateOnMycelium` không vượt trần `maxHp_` và không hồi sinh xác chết `0 HP`.
2. **Phần nâng cấp hội tụ Bài 030 + 031 — Khe cắm Bộ Giảm Chấn Đa Hình (`DamageMitigator`):**
   - Mỗi `BioHealthComponent` sở hữu độc quyền (`0` hoặc `1`) một bộ giảm chấn thông qua thành viên:
     `std::unique_ptr<DamageMitigator> mitigator_{nullptr};`
   - Khi `mitigator_ == nullptr` (mặc định): sát thương đi thẳng vào giáp và máu như cũ.
   - Khi được trang bị qua `EquipMitigator(...)`:
     - Có thể lắp **`HardenedCarapace`** (*Vỏ Kitin Cứng*: giảm phẳng `-N` điểm mỗi đòn đánh, nhưng giữ sàn tối thiểu `minRemaining_` như `1` hoặc `0`).
     - Hoặc lắp **`SporeDampenerField`** (*Màng Bào Tử Khuếch Tán*: hấp thụ theo tỷ lệ phần trăm, ví dụ cắt giảm `-40%` hay `-50%` sức công phá của pháo hạng nặng `Invader`!).
     - Trước khi trừ vào `bioShield_`, `ApplyDamage` cho đòn đánh chảy qua giao diện ảo `mitigator_->FilterIncomingDamage(rawDamage)` kèm chốt **phòng vệ chiều sâu** `std::clamp(filtered, 0, rawDamage)`!
3. **Phần hỗ trợ quan sát & gỡ lỗi (*Observability* — nối Bài 023):**
   - Tích hợp 3 bộ đếm nhẹ `hitCount_`, `totalDamageTaken_`, `totalHpHealed_` và phương thức `BuildDiagnosticSnapshot() const` xuất ra một dòng chụp X-quang đầy đủ trạng thái hiện tại của component để kiểm tra nhanh trên Console hoặc cửa sổ Watch của Debugger.

---

### 03. Sơ Đồ Ownership Ngắn & Bảng Chủ Quyền Chính Thức (Sản Phẩm Nghiệm Thu #3)

Trong bất kỳ dự án C++ nào dùng kết hợp Value Composition, `std::unique_ptr` và Raw Pointer, một **sơ đồ Ownership ngắn trên 10 dòng** là tấm bản đồ quý giá nhất giúp cả nhóm (và cả AI) không bao giờ phạm lỗi giải phóng nhầm hay giữ con trỏ treo.

Quy ước đọc sơ đồ chuẩn:
- **Mũi tên nét liền đậm (`==>`)**: **SỞ HỮU (*OWNS*)** — chịu trách nhiệm hủy đối tượng đích khi chủ sở hữu kết thúc vòng đời.
- **Mũi tên nét đứt (`-.->`)**: **MƯỢN TẠM (*BORROWS*)** — chỉ đọc hoặc tương tác ngắn hạn, **không bao giờ hủy** đối tượng đích và không được sống dai hơn chủ sở hữu!

```mermaid
flowchart TD
    Arena["Scope Chien Truong (main / std::vector<std::unique_ptr<CombatActor>>)"]
    Actor["CombatActor (Duplio / MyceliumNode / Invader)"]
    Health["BioHealthComponent health_ (Thanh vien theo gia tri)"]
    Mit["DamageMitigator tren Heap (HardenedCarapace / SporeDampenerField)"]
    Attacker["StrikeTarget(CombatActor* optionalTarget) / HUD Snapshot"]

    Arena == "1. OWNS (Stack hoac vector<unique_ptr>)" ==> Actor
    Actor == "2. OWNS (Value Composition - Bai 027)" ==> Health
    Health == "3. OWNS DOC QUYEN 0..1 (std::unique_ptr - Bai 030)" ==> Mit
    Attacker -. "4. BORROWS NGAN HAN (T* / const T& - Bai 028/029)" .-> Actor
    Attacker -. "ActiveMitigator() -> const DamageMitigator* (.get())" .-> Mit
```

**Bảng Hợp Đồng Giải Phóng Tài Nguyên (Ai dọn cái gì, vào lúc nào?):**

| Tài nguyên / Đối tượng | Ai là Chủ sở hữu (*Owner*)? | Cơ chế sở hữu | Ai giải phóng và chính xác vào thời điểm nào? |
| :--- | :--- | :--- | :--- |
| **`CombatActor`** | Phạm vi tạo ra nó (`main` hoặc `std::vector<std::unique_ptr<CombatActor>>`) | Stack local hoặc `unique_ptr` | Tự động hủy tại dấu `}` cuối phạm vi (hoặc khi `vector` `clear`/`erase`). |
| **`BioHealthComponent`** | Đối tượng `CombatActor` chứa nó (hoặc biến cục bộ khi dùng độc lập) | **Value Composition** (`BioHealthComponent health_;`) | Hủy liền khối ngay khi `~CombatActor()` chạy (*Rule of Zero*). |
| **`DamageMitigator`** *(lớp con trên Heap)* | Thành viên `mitigator_` bên trong `BioHealthComponent` | **`std::unique_ptr<DamageMitigator>`** (có `virtual ~DamageMitigator()`) | Giải phóng Heap qua `virtual destructor` ở 1 trong 3 mốc: **(a)** gọi `UnequipMitigator()` (`.reset()`), **(b)** gọi `EquipMitigator(...)` thay giáp mới, hoặc **(c)** khi `~BioHealthComponent()` hủy! |
| **`CombatActor*` / `const DamageMitigator*`** | **Không sở hữu** (*Borrower*) | Con trỏ thô truyền qua tham số hoặc trả về từ `.get()` | **Không giải phóng gì cả!** Chỉ dùng ngay trong phạm vi câu lệnh/hàm hiện tại trước khi Owner thay đổi. |

---

### 04. Cơ Chế Bộ Nhớ Đảm Bảo Hai Đối Tượng Hoạt Động Độc Lập Tuyệt Đối (Sản Phẩm Nghiệm Thu #1)

Khi ta khai báo hai đối tượng độc lập:
```cpp
BioHealthComponent scoutA{"Duplio-A", 80, 20};
BioHealthComponent scoutB{"Duplio-B", 90, 15};
scoutA.EquipMitigator(std::make_unique<HardenedCarapace>(6, 1));
```

Vì `BioHealthComponent` **không sử dụng bất kỳ biến toàn cục (*global variable*) hay biến tĩnh dùng chung (*mutable static*) nào**, toàn bộ trạng thái của mỗi đối tượng nằm cô lập 100% trong vùng nhớ riêng của nó:
- `scoutA` giữ vùng Stack riêng (`currentHp_ = 80`, `bioShield_ = 20`) và con trỏ `scoutA.mitigator_` trỏ tới khối `HardenedCarapace` riêng trên Heap.
- `scoutB` giữ vùng Stack riêng (`currentHp_ = 90`, `bioShield_ = 15`) và `scoutB.mitigator_ == nullptr`.
- Khi gọi `scoutA.ApplyDamage(36)`, tham số ẩn `this` bên trong `ApplyDamage` mang địa chỉ `&scoutA` — mọi phép trừ giáp, trừ máu, cộng `hitCount_` chỉ chạm vào các byte tính từ `&scoutA`. `scoutB` đứng bên cạnh hoàn toàn miễn nhiễm!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> Nhìn vào Sơ đồ Ownership ở Mục 03:
> 1. Nếu `CombatActor duplio` đang lắp một `HardenedCarapace` trên Heap, rồi `duplio` đi qua dấu `}` cuối hàm mà lập trình viên **không gọi `duplio.StripArmor()`**, bộ giáp `HardenedCarapace` trên Heap có bị rò rỉ không? Hãy đọc chuỗi hủy từ ngoài vào trong!
> 2. Vì sao lớp giao diện `DamageMitigator` bắt buộc phải có `virtual ~DamageMitigator() = default;`?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> 1. **Không rò rỉ!** Chuỗi hủy tự động chạy từ ngoài vào trong: `~CombatActor()` → gọi destructor của thành viên `health_` (`~BioHealthComponent()`) → gọi destructor của thành viên `mitigator_` (`~unique_ptr<DamageMitigator>()`) → gọi `virtual` destructor `~HardenedCarapace()` rồi `~DamageMitigator()` và trả sạch vùng nhớ về Heap!
> 2. Vì `mitigator_` giữ con trỏ kiểu lớp cơ sở `DamageMitigator*`; có `virtual` ở destructor lớp cơ sở mới đảm bảo khi giải phóng sẽ gọi đúng destructor của lớp con (`~HardenedCarapace` hoặc `~SporeDampenerField`), tránh lỗi `new-delete-type-mismatch` của Bài 031.
> </details>

---

# CHẶNG 2 — PHẦN II. BẢN ĐỒ PHÁP Y "LẦN THEO LỖI" CHO 3 HỌ LỖI C++ THỰC TẾ

### 05. Ngăn Kéo Phân Loại 3 Họ Lỗi C++: Nhìn Triệu Chứng, Rút Đúng Dụng Cụ!

Khi tự học C++ một mình, cảm giác choáng ngợp nhất là thấy lỗi mà không biết phải bắt đầu gỡ từ đâu. Thực ra, **100% lỗi trong mọi dự án C++ đều chỉ nằm trong đúng 3 ngăn kéo** theo thứ tự thời gian từ lúc bấm nút Build tới lúc chạy game:

```mermaid
flowchart LR
    Code["Ma nguon (.h / .cpp)"] --> Step1{"1. Compiler + Linker tao duoc file .exe khong?"}
    Step1 -- "KHONG (Bao do luc Build)" --> Cat1["HO LOI 1: COMPILE / LINK -> Doc dong error DAU TIEN hoac ky hieu undefined/multiple definition"]
    Step1 -- "CO (.exe da tao xong)" --> Step2{"2. Bat AddressSanitizer + UBSan chay co bao loi vung nho khong?"}
    Step2 -- "CO (ASan/UBSan hu coi do!)" --> Cat3["HO LOI 3: LIFETIME / MEMORY UB -> Ve so do T1 -> T2 -> T3 tim cho huy/doi nha!"]
    Step2 -- "KHONG (0 loi vung nho)" --> Step3{"3. Ket qua ca thu / con so gameplay co sai luat khong?"}
    Step3 -- "CO ([FAIL] hoac no assert)" --> Cat2["HO LOI 2: LOGIC BAT BIEN -> Dat Breakpoint F9, di F10/F11 soi bien trong Locals!"]
    Step3 -- "KHONG (16/16 PASS!)" --> Clean["BAN BUILD DAT CHUAN NGHIEM THU!"]
```

Hãy ghi nhớ bảng chẩn đoán nhanh này như cẩm nang bỏ túi:

| Họ lỗi | Thời điểm phát nổ | Triệu chứng nhận diện đặc trưng | Công cụ chuyên trị nhanh nhất |
| :--- | :--- | :--- | :--- |
| **1. Compile / Link** | Lúc bấm **Build** (chưa chạy được chương trình) | • **Compile:** có tên tệp + số dòng cụ thể (`file.cpp:42: error:...`)<br>• **Link:** dịch từng file `.cpp` đã qua, nổ ở bước cuối `ld` / `LINK` (`undefined reference to...`, `multiple definition of...`, `LNK2019`, `LNK2005`). | • Với Compile: chỉ sửa **lỗi đầu tiên từ trên xuống** (các lỗi dưới thường là hệ quả dây chuyền).<br>• Với Link: đối chiếu chữ ký giữa `.h` và `.cpp` (nhất là tiền tố `TenLop::` và chữ `const`), kiểm tra danh sách file `.cpp` trong lệnh build. |
| **2. Logic** | Lúc **Chạy** (không sập bộ nhớ, nhưng sai số liệu) | Một ca thử in `[FAIL]` hoặc nổ `Assertion failed` ở `AssertInvariant()` (ví dụ bị đánh mà giáp lại tăng, chết rồi vẫn hồi máu). | Thu nhỏ về **1 ca thử tối thiểu** tái hiện lỗi → Đặt **Breakpoint (`F9`)** đầu hàm nghi vấn → Bấm **`F10`/`F11`** nhìn từng biến đổi số trong cửa sổ **Locals**. |
| **3. Lifetime** | Lúc **Chạy** (hoặc tiềm ẩn nổ ngẫu nhiên giữa Debug/Release) | Con trỏ khác `nullptr` nhưng đọc ra rác, hoặc chạy thường "tưởng êm" mà đổi dữ liệu là sập Access Violation / SEGV. | Bật ngay **AddressSanitizer (`-fsanitize=address` / `/fsanitize=address`)** → Đọc 2 ngăn xếp `READ/WRITE here` (`T3`) và `freed here` (`T2`) → Vẽ sơ đồ `T1 → T2 → T3`! |

---

### 06. Giải Phẫu Lý Thuyết Lỗi Mẫu #1 (Compile / Link): Bí Ẩn "Hàm Viết Lù Lù Trong `.cpp` Mà Linker Báo `undefined reference`!"

Ở Bài 022, anh đã biết quá trình biến mã nguồn thành chương trình `.exe` gồm **2 chặng tách biệt**:
1. **Compiler (Biên dịch):** Dịch riêng từng tệp `.cpp` thành tệp mã máy `.o` (hoặc `.obj` trên Windows). Khi dịch `main.cpp`, trình biên dịch chỉ nhìn thấy lời hứa trong `mini_health.h`: *"Yên tâm, có phương thức `int MiniHealth::EffectiveHp() const;` ở đâu đó, cứ gọi đi, lát nữa Linker nối dây cho!"*
2. **Linker (Liên kết):** Gom tất cả các tệp `.o`/`.obj` lại để nối từng lời gọi vào đúng thân hàm thật.

Bây giờ hãy xem một lỗi mà **hầu như người mới học nào tách file `.h`/`.cpp` cũng vấp ít nhất một lần**:
- Trong `mini_health.h`, bên trong `class MiniHealth` khai báo:
  `int EffectiveHp() const;` → Tên đầy đủ mà Linker đi tìm là **`MiniHealth::EffectiveHp() const`**.
- Sang `mini_health.cpp`, người viết (hoặc AI cắt dán ẩu) gõ thiếu tiền tố **`MiniHealth::`** (và thiếu `const`):
  ```cpp
  // ❌ QUÊN 'MiniHealth::' ở đầu tên hàm (và quên 'const' ở cuối)!
  int EffectiveHp() {
      return 80;
  }
  ```
- Chuyện trớ trêu gì xảy ra?
  - Tệp `mini_health.cpp` **biên dịch xanh 100% không một cảnh báo**, vì C++ tưởng anh đang viết một **hàm tự do rời rạc** tên là `EffectiveHp()` chẳng liên quan gì tới `class MiniHealth`!
  - Tới bước cuối cùng, **Linker** lục tung mọi tệp `.o` để tìm `MiniHealth::EffectiveHp() const` cho `main.o` mà không thấy đâu → nổ lỗi `undefined reference to 'MiniHealth::EffectiveHp() const'` (trên Visual Studio là `error LNK2019: unresolved external symbol`)!

Khi hiểu cơ chế 2 bước Compiler → Linker này, mỗi lần gặp `undefined reference` / `LNK2019`, anh không bao giờ còn hoang mang nữa mà kiểm tra ngay đúng 3 chỗ: **(1) Trong `.cpp` đã ghi đủ `TenLop::TenHam` và khớp từng chữ `const`/tham số với `.h` chưa? (2) Hàm đó đã được viết thân trong `.cpp` chưa? (3) Đã đưa tệp `.cpp` đó vào danh sách biên dịch chưa?**

---

### 07. Giải Phẫu Lý Thuyết Lỗi Mẫu #2 (Logic Bất Biến): Khi Đòn Đánh Nhẹ Biến Thành "Bơm Giáp Lậu"!

Hãy xét một lỗi logic cực kỳ thực tế khi ghép hai thành phần (`BioHealthComponent` + `DamageMitigator`) với nhau:
- `BioHealthComponent` kiểm tra ở cửa vào: `if (rawDamage <= 0) return ...;` — với `rawDamage = 5` (con bọ nhỏ cắn `5` sát thương), `5 > 0` nên đòn đánh hợp lệ đi qua cửa!
- Giả sử một bộ giáp phẳng viết ngây thơ: `int FilterIncomingDamage(int rawDamage) const { return rawDamage - flatReduction_; }` với `flatReduction_ = 12`.
- Với `rawDamage = 5`, bộ giáp trả về `5 - 12 =` **`-7`**!
- Nếu `BioHealthComponent::ApplyDamage` tin tưởng mù quáng kết quả trả về từ bộ giáp mà không tự kẹp biên:
  ```cpp
  // ❌ LỖI LOGIC: postMitigation = -7 (< bioShield_ = 10)
  const int shieldAbsorbed{(postMitigation < bioShield_) ? postMitigation : bioShield_}; // = -7!
  bioShield_ -= shieldAbsorbed; // 10 - (-7) = 17 !! (Trong khi maxShield_ chỉ có 15!)
  ```
- **Hậu quả kép:** Chiến binh bị kẻ địch đánh mà giáp lại **tăng ngược từ `10` lên `17`**, đục thủng luôn bất biến lớp `bioShield_ <= maxShield_`!

**Bài học kỹ thuật phòng vệ chiều sâu (*Defense-in-Depth*):**
1. Bản thân lớp con `HardenedCarapace` phải có hợp đồng toán học chặt chẽ (giảm sát thương nhưng không bao giờ xuống dưới sàn `minRemaining_ >= 0`).
2. Quan trọng hơn: **Chủ sở hữu bất biến (`BioHealthComponent`) không bao giờ giao phó sự toàn vẹn nội tạng của mình cho một lớp bên ngoài!** Ngay sau khi gọi hàm ảo `mitigator_->FilterIncomingDamage(rawDamage)`, `BioHealthComponent` tự kẹp cứng `std::clamp(filtered, 0, rawDamage)` và chốt `AssertInvariant()` ở cuối hàm (`CA-03` và `CA-10` trong bộ nghiệm thu).

---

### 08. Giải Phẫu Lý Thuyết Lỗi Mẫu #3 (Lifetime / Ownership): Con Trỏ Mượn Bộ Giáp Bị Treo Sau Lệnh Thay Giáp Mới

Lỗi mẫu thứ ba kiểm tra trực tiếp khả năng vận dụng sơ đồ `T1 → T2 → T3` (Bài 029) trên `std::unique_ptr` (Bài 030):

```cpp
BioHealthComponent scout{"DUP-32", 80, 15};
scout.EquipMitigator(std::make_unique<HardenedCarapace>(6, 1));

// [T1] Mượn con trỏ chỉ đọc tới bộ giáp đang mặc (thông qua mitigator_.get())
const DamageMitigator* oldArmorView{scout.ActiveMitigator()};

// [T2] Trang bị giáp mới -> bên trong EquipMitigator chạy: mitigator_ = std::move(newMitigator);
//      Toán tử '=' của unique_ptr HỦY VÀ GIẢI PHÓNG HardenedCarapace cũ ngay tại dòng này!
scout.EquipMitigator(std::make_unique<SporeDampenerField>(50));

// [T3] Muốn in log "Đã thay giáp cũ <tên cũ>..." nên đọc lại oldArmorView!
std::cout << "Da thay giap cu: " << oldArmorView->MitigatorName() << "\n"; // 💥 UB: heap-use-after-free!
```

```mermaid
sequenceDiagram
    participant View as "oldArmorView (Borrower: const DamageMitigator*)"
    participant Owner as "scout.mitigator_ (Owner: unique_ptr)"
    participant Heap1 as "HardenedCarapace @ Heap #1"
    participant Heap2 as "SporeDampenerField @ Heap #2"

    Owner->>Heap1: So huu ban dau
    View->>Heap1: [T1] oldArmorView = scout.ActiveMitigator() (tro vao Heap #1)
    Owner->>Heap2: [T2] EquipMitigator(SporeDampenerField) -> nhan Heap #2...
    Owner-xHeap1: ...va GIAI PHONG Heap #1 ngay lap tuc!
    View-xHeap1: [T3] oldArmorView->MitigatorName() -> DOC VUNG HEAP #1 DA CHET!
```

**Cách sửa chuẩn Ownership:** Con trỏ mượn từ `ActiveMitigator()` chỉ hợp lệ cho tới trước thao tác thay/gỡ giáp kế tiếp. Nếu cần giữ lại thông tin *lịch sử* (như tên bộ giáp cũ để in thông báo so sánh), hãy **trích xuất thành dữ liệu giá trị độc lập (`const std::string oldName{...};`) TRƯỚC mốc `T2`**, rồi sau mốc `T2` gọi lại `scout.ActiveMitigator()` để lấy địa chỉ của bộ giáp mới!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Ghép nhanh 3 hiện tượng sau vào đúng họ lỗi (`Compile/Link`, `Logic`, hay `Lifetime`):
> 1. Bật `/fsanitize=address` thấy báo `heap-use-after-free` tại dòng gọi hàm ảo `MitigatorName()`.
> 2. Từng file `.cpp` bấm Compile lẻ đều báo `0 errors`, nhưng lúc bấm Build toàn Solution lại báo `unresolved external symbol` / `undefined reference`.
> 3. Bấm chạy sạch sẽ không báo lỗi bộ nhớ nào, nhưng ca thử `CA-09` báo `[FAIL]` vì sinh vật `0 HP` sau khi đi qua nấm lại sống dậy với `20 HP`.
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> 1. **`Lifetime`** (dùng con trỏ/tham chiếu sau khi Owner đã giải phóng vùng nhớ Heap).
> 2. **`Compile/Link` (cụ thể là lỗi `Linker`)** (thiếu thân hàm khớp chữ ký/phạm vi lớp khi nối các tệp `.obj`/`.o`).
> 3. **`Logic`** (thiếu điều kiện bảo vệ `!IsAlive()` trong luật hồi máu `RegenerateOnMycelium`).
> </details>

---

# CHẶNG 3 — PHẦN III. LỘ TRÌNH 3 BUỔI × 60 PHÚT HOÀN THÀNH THÀNH TỰU 4

Khi anh ngồi vào máy tự học bài cột mốc này, thay vì cố nuốt trọn một hơi, hãy chia nhẹ nhàng thành **3 buổi × 60 phút** đúng như thiết kế của lộ trình POA96:

### 09. Buổi 1 (60 Phút): Dựng Project `7` File Chuẩn & Kiểm Chứng Độc Lập Giữa Các Thực Thể

1. **Tạo Solution/Project C++20 trống trên Visual Studio 2022** (hoặc thư mục trên WSL/Linux): tạo đúng `3` tệp `.h` (`damage_mitigator.h`, `bio_health_component.h`, `combat_encounter.h`) và `4` tệp `.cpp` tương ứng từ Chặng 4 ngay bên dưới.
2. **Tự tay vẽ lại trên giấy Sơ đồ Ownership 4 nút** (Mục 03) rồi đối chiếu với các biến thành viên trong `bio_health_component.h` và `combat_encounter.h` để thấy từng nét vẽ khớp với từng dòng code.
3. **Bấm chạy kiểm tra `16/16 PASS`** ngay trong Buổi 1 để nắm trong tay một **"bản nền xanh chuẩn (*known-good baseline*)"** ( tốt nhất là `git commit` lại một mốc sạch trước khi sang Buổi 2 vọc phá lỗi!).

---

### 10. Buổi 2 (60 Phút): Diễn Tập Phòng Pháp Y — Tự Tay Cấy, Quan Sát & Vá 3 Lỗi Mẫu

Chỉ khi tự tay làm chương trình hỏng rồi tự tay nhìn công cụ bắt sống nó, anh mới hết hẳn tâm lý sợ lỗi C++:
- **20 phút đầu (Lỗi Mẫu #1 — Linker):** Mở `bio_health_component.cpp`, tạm xóa chữ `BioHealthComponent::` trước một phương thức (ví dụ `PreviewDamageAfterMitigation`), bấm Build để nhìn tận mắt thông báo `LNK2019` / `undefined reference`, rồi khôi phục lại.
- **20 phút giữa (Lỗi Mẫu #2 — Logic):** Tạm bỏ dòng `std::clamp` trong `PreviewDamageAfterMitigation` và sửa `HardenedCarapace` trả thẳng `rawDamage - flatReduction_`. Chạy ở chế độ **Debug** để xem `assert` chặn đứng bất biến `bioShield_ <= maxShield_`, đặt Breakpoint `F9` bước qua từng dòng bằng `F10` nhìn `shieldAbsorbed` mang số âm `-7` trong cửa sổ Locals, rồi khôi phục lại chốt `std::clamp`.
- **20 phút cuối (Lỗi Mẫu #3 — Lifetime):** Bật AddressSanitizer (`/fsanitize=address` trên Visual Studio hoặc `-fsanitize=address` trên GCC), chạy đoạn code giữ `oldArmorView` qua lệnh `EquipMitigator` ở Chặng 5 để đọc biên bản `heap-use-after-free`, rồi sửa sang lưu `std::string` trước khi thay giáp và chạy lại thấy ASan im phăng phắc `0` lỗi!

*(Nếu muốn luyện thêm với AI sau này, anh dùng đúng Prompt sau:)*
> *"Dựa trên project `BioHealthComponent` 7 file hiện tại của tôi, hãy lần lượt tạo 1 lỗi Linker, 1 lỗi Logic làm sai bất biến máu/giáp, và 1 lỗi Lifetime con trỏ treo (mỗi lần chỉ đưa 1 lỗi dưới dạng bản diff ngắn, không giải thích trước) để tôi tự dùng Linker Output, Debugger/Test Suite và AddressSanitizer chẩn đoán nguyên nhân và tự sửa."*

---

### 11. Buổi 3 (60 Phút): Viết Thêm Một Mod Giáp Đa Hình Mới & Đóng Gói Hồ Sơ Thành Tựu 4

1. Không sửa bất kỳ dòng nào của `bio_health_component.h`/`.cpp`, tự viết thêm lớp con thứ ba kế thừa `DamageMitigator` (ví dụ `ThresholdCapWard` ở **Bài tập F** Chặng 6) và viết thêm 2 ca thử mới nâng bộ test lên `18/18 PASS`!
2. Chạy kiểm tra lần cuối ở cả hai cấu hình **Debug** và **Release**, lưu giữ bộ source code cùng ghi chú 3 lỗi mẫu — chính thức hoàn tất trọn vẹn **Phần 04**!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Vì sao ở cuối Buổi 1, trước khi cố tình cấy 3 lỗi mẫu để tập gỡ lỗi ở Buổi 2, chúng ta luôn nên tạo và chạy xanh một **"bản nền chuẩn (*known-good baseline*)"** (và `git commit` nếu có Git)?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> Vì khi đã có một mốc chạy xanh `16/16 PASS`, mỗi lần anh thay đổi vài dòng (hoặc AI sửa code), anh dùng `git diff` biết chắc chắn `100%` lỗi mới phát sinh chỉ nằm gói gọn trong đúng vài dòng vừa chạm vào, và bất cứ lúc nào cũng có thể đối chiếu hoặc quay về trạng thái chạy tốt chỉ trong 1 giây!
> </details>

---

# CHẶNG 4 — PHẦN IV. FULL SOURCE CODE C++20 (`7` FILE HOÀN CHỈNH) & BẢNG NGHIỆM THU `16/16 PASS`

### 12. Kiến Trúc Phụ Thuộc Một Chiều Của Project `7` Tệp Thành Tựu 4

Toàn bộ project được chia thành **4 tầng phụ thuộc một chiều từ đáy lên đỉnh** (không tệp tầng dưới nào `#include` ngược lên tầng trên, đảm bảo anh có thể bốc nguyên cặp `damage_mitigator` + `bio_health_component` thả sang bất kỳ game C++20 nào sau này!):

```text
Tầng 1: damage_mitigator.h / .cpp      (Giao diện ảo DamageMitigator + 2 lớp con giáp)
              ▲
Tầng 2: bio_health_component.h / .cpp  (Linh kiện BioHealthComponent tái sử dụng độc lập)
              ▲
Tầng 3: combat_encounter.h / .cpp      (CombatActor ghép Component cho Duplio / Node / Invader)
              ▲
Tầng 4: milestone4_suite_main.cpp      (Bộ 16 ca kiểm định tự động nghiệm thu Thành tựu 4)
```

---

### 13. Trọn Bộ Mã Nguồn `7` Tệp C++20 (Không Lược Bớt — Sẵn Sàng Chạy Offline)

#### Tệp 1/7: `damage_mitigator.h`
```cpp
#pragma once

#include <string>

// Giao dien da hinh cho cac Bo Giam Chan Sinh Hoc gan vao BioHealthComponent (Bai 031):
// - Cam sao chep (= delete) de chan dung Object Slicing ngay luc bien dich.
// - Co virtual destructor de huy da hinh qua std::unique_ptr<DamageMitigator> an toan 100%.
class DamageMitigator {
public:
    DamageMitigator() = default;

    DamageMitigator(const DamageMitigator&) = delete;
    DamageMitigator& operator=(const DamageMitigator&) = delete;

    virtual ~DamageMitigator() = default;

    // Nhan sat thuong tho (> 0) va tra ve sat thuong sau khi giam chan (>= 0)
    virtual int FilterIncomingDamage(int rawDamage) const = 0;

    virtual std::string MitigatorName() const = 0;
};

// Bien the 1: Vo Kitin Cung (giam phang -flatReduction_ moi don, toi thieu con minRemaining_)
class HardenedCarapace : public DamageMitigator {
public:
    HardenedCarapace(int flatReduction, int minRemaining);

    int FilterIncomingDamage(int rawDamage) const override;
    std::string MitigatorName() const override;

    int FlatReduction() const;
    int MinRemaining() const;

private:
    int flatReduction_{5};
    int minRemaining_{1};
};

// Bien the 2: Mang Bao Tu Khuech Tan (cat giam absorbPercent_% sat thuong, tu 0% den 90%)
class SporeDampenerField : public DamageMitigator {
public:
    explicit SporeDampenerField(int absorbPercent);

    int FilterIncomingDamage(int rawDamage) const override;
    std::string MitigatorName() const override;

    int AbsorbPercent() const;

private:
    int absorbPercent_{25};
};
```

#### Tệp 2/7: `damage_mitigator.cpp`
```cpp
#include "damage_mitigator.h"

#include <algorithm>

HardenedCarapace::HardenedCarapace(int flatReduction, int minRemaining)
    : flatReduction_{(flatReduction < 0) ? 0 : flatReduction},
      minRemaining_{(minRemaining < 0) ? 0 : minRemaining} {
}

int HardenedCarapace::FilterIncomingDamage(int rawDamage) const {
    if (rawDamage <= 0) {
        return 0;
    }
    const int reduced{rawDamage - flatReduction_};
    const int floorValue{std::min(rawDamage, minRemaining_)};
    return std::max(floorValue, reduced);
}

std::string HardenedCarapace::MitigatorName() const {
    return "HardenedCarapace(-" + std::to_string(flatReduction_)
           + ", floor=" + std::to_string(minRemaining_) + ")";
}

int HardenedCarapace::FlatReduction() const {
    return flatReduction_;
}

int HardenedCarapace::MinRemaining() const {
    return minRemaining_;
}

SporeDampenerField::SporeDampenerField(int absorbPercent)
    : absorbPercent_{std::clamp(absorbPercent, 0, 90)} {
}

int SporeDampenerField::FilterIncomingDamage(int rawDamage) const {
    if (rawDamage <= 0) {
        return 0;
    }
    const int keptPercent{100 - absorbPercent_};
    return (rawDamage * keptPercent) / 100;
}

std::string SporeDampenerField::MitigatorName() const {
    return "SporeDampenerField(-" + std::to_string(absorbPercent_) + "%)";
}

int SporeDampenerField::AbsorbPercent() const {
    return absorbPercent_;
}
```

#### Tệp 3/7: `bio_health_component.h`
```cpp
#pragma once

#include <memory>
#include <string>

#include "damage_mitigator.h"

struct DamageReport {
    bool accepted{false};
    int mitigatedBlocked{0};
    int shieldAbsorbed{0};
    int hpLost{0};
    bool becameFatal{false};
};

// THANH TUU 4 - COMPONENT SINH MENH TAI SU DUNG (Bai 025 -> 031):
// - Bao ve bat bien HP & BioShield trong private (Bai 025).
// - Khoi tao 1 buoc hop le ngay tu giay chao doi, Rule of Zero (Bai 026).
// - Doc lap 100% de ghep (Composition) vao Duplio, MyceliumNode, Invader (Bai 027).
// - So huu doc quyen (RAII unique_ptr) 0..1 DamageMitigator da hinh va cho muon qua .get() (Bai 028-031).
class BioHealthComponent {
public:
    BioHealthComponent() = default;

    BioHealthComponent(const std::string& ownerTag, int maxHp, int maxShield);

    BioHealthComponent(
        const std::string& ownerTag,
        int maxHp,
        int initialHp,
        int maxShield,
        int initialShield);

    // --- Gan / Go bo giam chan da hinh (chuyen giao quyen so huu unique_ptr) ---
    void EquipMitigator(std::unique_ptr<DamageMitigator> newMitigator);
    void UnequipMitigator();

    // --- Hanh vi thay doi trang thai (Mutators) ---
    DamageReport ApplyDamage(int rawDamage);
    int RegenerateOnMycelium(int healAmount);

    // --- Truy van chi doc & Quan sat debug (Queries - const) ---
    int PreviewDamageAfterMitigation(int rawDamage) const;
    const DamageMitigator* ActiveMitigator() const;

    const std::string& OwnerTag() const;
    int CurrentHp() const;
    int MaxHp() const;
    int BioShield() const;
    int MaxShield() const;
    bool IsAlive() const;
    bool WasSanitized() const;

    int HitCount() const;
    int TotalDamageTaken() const;
    int TotalHpHealed() const;
    std::string BuildDiagnosticSnapshot() const;

private:
    void AssertInvariant() const;

    std::string ownerTag_{"Unassigned-Entity"};
    int maxHp_{100};
    int currentHp_{100};
    int maxShield_{0};
    int bioShield_{0};
    bool sanitized_{false};

    std::unique_ptr<DamageMitigator> mitigator_{nullptr};

    int hitCount_{0};
    int totalDamageTaken_{0};
    int totalHpHealed_{0};
};
```

#### Tệp 4/7: `bio_health_component.cpp`
```cpp
#include "bio_health_component.h"

#include <algorithm>
#include <cassert>
#include <utility>

namespace {

const std::string kFallbackTag{"Unassigned-Entity"};

int SanitizeMaxHp(int maxHp) {
    return (maxHp < 1) ? 1 : maxHp;
}

int SanitizeMaxShield(int maxShield) {
    return (maxShield < 0) ? 0 : maxShield;
}

}  // namespace

BioHealthComponent::BioHealthComponent(
    const std::string& ownerTag,
    int maxHp,
    int maxShield)
    : BioHealthComponent{ownerTag, maxHp, maxHp, maxShield, maxShield} {
}

BioHealthComponent::BioHealthComponent(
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

void BioHealthComponent::EquipMitigator(
    std::unique_ptr<DamageMitigator> newMitigator) {
    AssertInvariant();
    // operator= cua unique_ptr tu dong giai phong mitigator_ cu (neu co) truoc khi nhan cai moi!
    mitigator_ = std::move(newMitigator);
    AssertInvariant();
}

void BioHealthComponent::UnequipMitigator() {
    AssertInvariant();
    mitigator_.reset();
    AssertInvariant();
}

int BioHealthComponent::PreviewDamageAfterMitigation(int rawDamage) const {
    if (rawDamage <= 0) {
        return 0;
    }
    if (mitigator_ == nullptr) {
        return rawDamage;
    }
    // Phong ve chieu sau: du lop con DamageMitigator tra ve gi cung kep trong [0, rawDamage]!
    const int filtered{mitigator_->FilterIncomingDamage(rawDamage)};
    return std::clamp(filtered, 0, rawDamage);
}

DamageReport BioHealthComponent::ApplyDamage(int rawDamage) {
    AssertInvariant();

    if (rawDamage <= 0 || !IsAlive()) {
        return DamageReport{false, 0, 0, 0, false};
    }

    const int postMitigation{PreviewDamageAfterMitigation(rawDamage)};
    const int mitigatedBlocked{rawDamage - postMitigation};

    const int shieldAbsorbed{
        (postMitigation < bioShield_) ? postMitigation : bioShield_};
    bioShield_ -= shieldAbsorbed;

    const int remainingDamage{postMitigation - shieldAbsorbed};
    const int hpLost{
        (remainingDamage < currentHp_) ? remainingDamage : currentHp_};
    currentHp_ -= hpLost;

    ++hitCount_;
    totalDamageTaken_ += (shieldAbsorbed + hpLost);

    const bool becameFatal{currentHp_ == 0};
    AssertInvariant();
    return DamageReport{
        true,
        mitigatedBlocked,
        shieldAbsorbed,
        hpLost,
        becameFatal};
}

int BioHealthComponent::RegenerateOnMycelium(int healAmount) {
    AssertInvariant();

    if (healAmount <= 0 || !IsAlive()) {
        return 0;
    }

    const int missing{maxHp_ - currentHp_};
    const int actualHealed{(healAmount < missing) ? healAmount : missing};
    currentHp_ += actualHealed;
    totalHpHealed_ += actualHealed;

    AssertInvariant();
    return actualHealed;
}

const DamageMitigator* BioHealthComponent::ActiveMitigator() const {
    return mitigator_.get();
}

const std::string& BioHealthComponent::OwnerTag() const {
    return ownerTag_;
}

int BioHealthComponent::CurrentHp() const {
    return currentHp_;
}

int BioHealthComponent::MaxHp() const {
    return maxHp_;
}

int BioHealthComponent::BioShield() const {
    return bioShield_;
}

int BioHealthComponent::MaxShield() const {
    return maxShield_;
}

bool BioHealthComponent::IsAlive() const {
    return currentHp_ > 0;
}

bool BioHealthComponent::WasSanitized() const {
    return sanitized_;
}

int BioHealthComponent::HitCount() const {
    return hitCount_;
}

int BioHealthComponent::TotalDamageTaken() const {
    return totalDamageTaken_;
}

int BioHealthComponent::TotalHpHealed() const {
    return totalHpHealed_;
}

std::string BioHealthComponent::BuildDiagnosticSnapshot() const {
    const std::string armorText{
        (mitigator_ != nullptr) ? mitigator_->MitigatorName() : "None"};
    return "[" + ownerTag_
           + " | HP=" + std::to_string(currentHp_) + "/" + std::to_string(maxHp_)
           + " | Sh=" + std::to_string(bioShield_) + "/" + std::to_string(maxShield_)
           + " | Armor=" + armorText
           + " | Hits=" + std::to_string(hitCount_)
           + " | Taken=" + std::to_string(totalDamageTaken_)
           + " | Healed=" + std::to_string(totalHpHealed_) + "]";
}

void BioHealthComponent::AssertInvariant() const {
    assert(!ownerTag_.empty() && "Invariant broken: ownerTag_ empty");
    assert(maxHp_ >= 1 && "Invariant broken: maxHp_ < 1");
    assert(
        currentHp_ >= 0 && currentHp_ <= maxHp_
        && "Invariant broken: currentHp_ out of [0, maxHp_]");
    assert(maxShield_ >= 0 && "Invariant broken: maxShield_ < 0");
    assert(
        bioShield_ >= 0 && bioShield_ <= maxShield_
        && "Invariant broken: bioShield_ out of [0, maxShield_]");
    assert(hitCount_ >= 0 && "Invariant broken: hitCount_ < 0");
    assert(totalDamageTaken_ >= 0 && "Invariant broken: totalDamageTaken_ < 0");
    assert(totalHpHealed_ >= 0 && "Invariant broken: totalHpHealed_ < 0");
}
```

#### Tệp 5/7: `combat_encounter.h`
```cpp
#pragma once

#include <memory>
#include <string>

#include "bio_health_component.h"

enum class FactionRole {
    DuplioScout,
    MyceliumNodeCore,
    InvaderEnforcer
};

std::string FactionRoleToText(FactionRole role);

// Thuc the chien truong tai su dung CUNG MOT BioHealthComponent bang Value Composition (Bai 027):
// Chung minh Duplio, MyceliumNode va Invader deu ghep duoc BioHealthComponent va hoat dong DOC LAP!
class CombatActor {
public:
    CombatActor(
        const std::string& callsign,
        FactionRole role,
        int maxHp,
        int maxShield,
        int attackPower);

    void InstallArmor(std::unique_ptr<DamageMitigator> armor);
    void StripArmor();

    // Tan cong mot muc tieu tuy chon (co nhanh khong co muc tieu target == nullptr - Bai 028!)
    DamageReport StrikeTarget(CombatActor* optionalTarget) const;

    DamageReport ReceiveHit(int rawDamage);
    int PulseMyceliumHeal(int healAmount);

    const std::string& Callsign() const;
    FactionRole Role() const;
    int AttackPower() const;

    // Chi tra const reference: cam ben ngoai sua cua hau!
    const BioHealthComponent& Health() const;

private:
    std::string callsign_{"ACTOR-00"};
    FactionRole role_{FactionRole::DuplioScout};
    BioHealthComponent health_;
    int attackPower_{10};
};
```

#### Tệp 6/7: `combat_encounter.cpp`
```cpp
#include "combat_encounter.h"

#include <utility>

std::string FactionRoleToText(FactionRole role) {
    switch (role) {
        case FactionRole::DuplioScout:
            return "DuplioScout";
        case FactionRole::MyceliumNodeCore:
            return "MyceliumNodeCore";
        case FactionRole::InvaderEnforcer:
            return "InvaderEnforcer";
    }
    return "Unknown";
}

CombatActor::CombatActor(
    const std::string& callsign,
    FactionRole role,
    int maxHp,
    int maxShield,
    int attackPower)
    : callsign_{callsign.empty() ? std::string{"ACTOR-00"} : callsign},
      role_{role},
      health_{callsign_, maxHp, maxShield},
      attackPower_{(attackPower < 0) ? 0 : attackPower} {
}

void CombatActor::InstallArmor(std::unique_ptr<DamageMitigator> armor) {
    if (!health_.IsAlive()) {
        return;
    }
    health_.EquipMitigator(std::move(armor));
}

void CombatActor::StripArmor() {
    health_.UnequipMitigator();
}

DamageReport CombatActor::StrikeTarget(CombatActor* optionalTarget) const {
    if (!health_.IsAlive() || attackPower_ <= 0) {
        return DamageReport{false, 0, 0, 0, false};
    }
    if (optionalTarget == nullptr || optionalTarget == this) {
        return DamageReport{false, 0, 0, 0, false};
    }
    return optionalTarget->ReceiveHit(attackPower_);
}

DamageReport CombatActor::ReceiveHit(int rawDamage) {
    return health_.ApplyDamage(rawDamage);
}

int CombatActor::PulseMyceliumHeal(int healAmount) {
    return health_.RegenerateOnMycelium(healAmount);
}

const std::string& CombatActor::Callsign() const {
    return callsign_;
}

FactionRole CombatActor::Role() const {
    return role_;
}

int CombatActor::AttackPower() const {
    return attackPower_;
}

const BioHealthComponent& CombatActor::Health() const {
    return health_;
}
```

#### Tệp 7/7: `milestone4_suite_main.cpp`
```cpp
#include "bio_health_component.h"
#include "combat_encounter.h"
#include "damage_mitigator.h"

#include <iostream>
#include <memory>
#include <string>
#include <vector>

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
    std::cout << "=== POA32 THANH TUU 4: BO KIEM DINH 16 CA BIOHEALTHCOMPONENT & OWNERSHIP ===\n";
    TestSummary summary{};

    // CA-01: Khoi tao mac dinh va khoi tao kep bien (Sanitizing Constructor - Bai 026)
    {
        const BioHealthComponent defComp{};
        const BioHealthComponent clamped{"", -20, 999, -5, 40};
        VerifyCase(
            summary,
            "CA-01",
            "Constructor mac dinh (100/100) va kep bien dau vao sai mien (1/1 HP, 0/0 Sh)",
            defComp.CurrentHp() == 100
                && !defComp.WasSanitized()
                && clamped.WasSanitized()
                && clamped.OwnerTag() == "Unassigned-Entity"
                && clamped.MaxHp() == 1
                && clamped.CurrentHp() == 1
                && clamped.MaxShield() == 0
                && clamped.BioShield() == 0);
    }

    // CA-02: HAI DOI TUONG HOAT DONG DOC LAP TUYET DOI (Tieu chi bat buoc Thanh tuu 4!)
    {
        BioHealthComponent scoutA{"Duplio-A", 80, 20};
        BioHealthComponent scoutB{"Duplio-B", 90, 15};

        scoutA.EquipMitigator(std::make_unique<HardenedCarapace>(6, 1));
        scoutA.ApplyDamage(36); // sau giam chan -6 con 30 -> -20 Sh, -10 HP (70/80 HP, 0 Sh)

        VerifyCase(
            summary,
            "CA-02",
            "Hai BioHealthComponent doc lap: scoutA trung don & gan giap, scoutB nguyen 90/15",
            scoutA.CurrentHp() == 70
                && scoutA.BioShield() == 0
                && scoutA.HitCount() == 1
                && scoutB.CurrentHp() == 90
                && scoutB.BioShield() == 15
                && scoutB.HitCount() == 0
                && scoutB.ActiveMitigator() == nullptr);
    }

    // CA-03: HardenedCarapace giu san sat thuong toi thieu (floor) va KHONG BAO GIO tra so am (Va Loi Mau #2!)
    {
        BioHealthComponent armored{"DUP-Tank", 80, 10};
        armored.EquipMitigator(std::make_unique<HardenedCarapace>(15, 0)); // floor = 0
        const DamageReport lightHit{armored.ApplyDamage(5)}; // 5 - 15 -> kep ve 0, KHONG tang giap lau!
        VerifyCase(
            summary,
            "CA-03",
            "Don nhe (5) < giam chan (15) voi floor=0: mitigated=5, Shield giu nguyen 10 (khong tang lau!)",
            lightHit.accepted
                && lightHit.mitigatedBlocked == 5
                && lightHit.shieldAbsorbed == 0
                && armored.BioShield() == 10
                && armored.CurrentHp() == 80);
    }

    // CA-04: HardenedCarapace voi floor=1 luon de lot toi thieu 1 sat thuong khi rawDamage >= 1
    {
        BioHealthComponent armored{"DUP-Chip", 80, 0};
        armored.EquipMitigator(std::make_unique<HardenedCarapace>(20, 1));
        const DamageReport chipHit{armored.ApplyDamage(6)}; // 6 - 20 = -14 -> kep floor = 1!
        VerifyCase(
            summary,
            "CA-04",
            "HardenedCarapace(20, floor=1) truoc don 6 dmg de lot dung 1 dmg (HP 80->79)",
            chipHit.mitigatedBlocked == 5
                && chipHit.hpLost == 1
                && armored.CurrentHp() == 79);
    }

    // CA-05: SporeDampenerField cat % sat thuong da hinh qua unique_ptr<DamageMitigator>
    {
        BioHealthComponent dampened{"NODE-Shielded", 200, 20};
        dampened.EquipMitigator(std::make_unique<SporeDampenerField>(40)); // giam 40%, giu 60%
        const DamageReport heavyHit{dampened.ApplyDamage(50)}; // con 30 -> -20 Sh, -10 HP
        VerifyCase(
            summary,
            "CA-05",
            "SporeDampenerField(-40%) giam don 50 xuong 30 (-20 Shield, -10 HP -> 190 HP)",
            heavyHit.mitigatedBlocked == 20
                && heavyHit.shieldAbsorbed == 20
                && heavyHit.hpLost == 10
                && dampened.CurrentHp() == 190);
    }

    // CA-06: Thay giap moi (EquipMitigator) giai phong giap cu va doc lai con tro moi an toan (Va Loi Mau #3!)
    {
        BioHealthComponent unit{"DUP-Swap", 80, 0};
        unit.EquipMitigator(std::make_unique<HardenedCarapace>(5, 1));
        // Luu TEN bang ban sao std::string TRUOC khi thay giap (khong giu con tro cu!)
        const std::string previousArmorName{
            (unit.ActiveMitigator() != nullptr) ? unit.ActiveMitigator()->MitigatorName() : "None"};

        unit.EquipMitigator(std::make_unique<SporeDampenerField>(50));
        const DamageMitigator* freshView{unit.ActiveMitigator()};
        VerifyCase(
            summary,
            "CA-06",
            "Thay Mitigator moi: ban sao ten cu an toan, con tro moi doc dung SporeDampenerField",
            previousArmorName.find("HardenedCarapace") == 0
                && freshView != nullptr
                && freshView->MitigatorName().find("SporeDampenerField") == 0);
    }

    // CA-07: UnequipMitigator dua khe giam chan ve nullptr, sat thuong tro lai nguyen goc
    {
        BioHealthComponent unit{"DUP-Strip", 80, 0};
        unit.EquipMitigator(std::make_unique<SporeDampenerField>(50));
        unit.UnequipMitigator();
        const DamageReport rawHit{unit.ApplyDamage(20)};
        VerifyCase(
            summary,
            "CA-07",
            "UnequipMitigator dua ActiveMitigator()==nullptr va don 20 tru du 20 HP",
            unit.ActiveMitigator() == nullptr
                && rawHit.mitigatedBlocked == 0
                && unit.CurrentHp() == 60);
    }

    // CA-08: Tu choi sat thuong <= 0 va tu choi hoi mau <= 0, khong tang HitCount
    {
        BioHealthComponent unit{"DUP-Filter", 80, 10};
        const DamageReport zeroHit{unit.ApplyDamage(0)};
        const DamageReport negHit{unit.ApplyDamage(-15)};
        const int badHeal{unit.RegenerateOnMycelium(-10)};
        VerifyCase(
            summary,
            "CA-08",
            "Tu choi ApplyDamage(0/-15) va Regenerate(-10), giu HitCount == 0",
            !zeroHit.accepted && !negHit.accepted && badHeal == 0 && unit.HitCount() == 0);
    }

    // CA-09: RegenerateOnMycelium kep tran maxHp_ va CAM hoi sinh xac chet 0 HP
    {
        BioHealthComponent unit{"DUP-Heal", 60, 0};
        unit.ApplyDamage(20); // 40/60
        const int healed{unit.RegenerateOnMycelium(50)}; // chi hoi +20 len 60
        unit.ApplyDamage(100); // 0/60 (chet)
        const int deadHeal{unit.RegenerateOnMycelium(30)};
        VerifyCase(
            summary,
            "CA-09",
            "Hoi mau kep tran (+20 len 60/60) va khi da 0 HP thi tu choi hoi sinh (0)",
            healed == 20
                && unit.TotalHpHealed() == 20
                && !unit.IsAlive()
                && deadHeal == 0
                && unit.CurrentHp() == 0);
    }

    // CA-10: Phong ve chieu sau truoc Custom Mitigator loi (tra so am hoac lon hon rawDamage)
    {
        class MalfunctioningMitigator : public DamageMitigator {
        public:
            int FilterIncomingDamage(int rawDamage) const override {
                return (rawDamage < 10) ? -999 : (rawDamage + 500);
            }
            std::string MitigatorName() const override { return "Malfunctioning"; }
        };

        BioHealthComponent guarded{"DUP-Guarded", 80, 15};
        guarded.EquipMitigator(std::make_unique<MalfunctioningMitigator>());
        const DamageReport negCase{guarded.ApplyDamage(5)};  // -999 -> kep ve 0!
        const DamageReport bigCase{guarded.ApplyDamage(20)}; // 520  -> kep ve 20! (-15 Sh, -5 HP)
        VerifyCase(
            summary,
            "CA-10",
            "PreviewDamageAfterMitigation kep ket qua [0, rawDamage] chong Mitigator viet sai",
            negCase.shieldAbsorbed == 0
                && guarded.BioShield() == 0
                && bigCase.hpLost == 5
                && guarded.CurrentHp() == 75);
    }

    // CA-11 -> CA-14: CombatActor tai su dung BioHealthComponent cho ca 3 phe (Duplio, Node, Invader)
    {
        CombatActor duplio{"Duplio-DUP32", FactionRole::DuplioScout, 75, 15, 22};
        CombatActor node{"MyceliumNode-Alpha", FactionRole::MyceliumNodeCore, 300, 40, 0};
        CombatActor invader{"Invader-Enforcer01", FactionRole::InvaderEnforcer, 110, 20, 30};

        duplio.InstallArmor(std::make_unique<HardenedCarapace>(8, 1));
        node.InstallArmor(std::make_unique<SporeDampenerField>(50));

        // Nhanh nullptr va tu ban chinh minh (anti-self-strike)
        const DamageReport strikeNull{invader.StrikeTarget(nullptr)};
        const DamageReport strikeSelf{invader.StrikeTarget(&invader)};
        VerifyCase(
            summary,
            "CA-11",
            "CombatActor::StrikeTarget chan nullptr va chan tu tan cong chinh minh",
            !strikeNull.accepted && !strikeSelf.accepted && invader.Health().CurrentHp() == 110);

        // Invader (30 dmg) ban Duplio (Carapace -8 -> 22 dmg -> -15 Sh, -7 HP -> 68/75 HP)
        const DamageReport hitOnDuplio{invader.StrikeTarget(&duplio)};
        // Invader (30 dmg) ban MyceliumNode (Dampener -50% -> 15 dmg -> Shield 40->25, HP 300)
        const DamageReport hitOnNode{invader.StrikeTarget(&node)};
        // Duplio (22 dmg) phan cong Invader (khong giap phu -> -20 Sh, -2 HP -> 108/110 HP)
        const DamageReport counterOnInvader{duplio.StrikeTarget(&invader)};

        VerifyCase(
            summary,
            "CA-12",
            "3 thuc the (Duplio, MyceliumNode, Invader) giao tranh doc lap voi 3 cau hinh giap rieng",
            hitOnDuplio.hpLost == 7 && duplio.Health().CurrentHp() == 68
                && hitOnNode.shieldAbsorbed == 15 && node.Health().BioShield() == 25
                && node.Health().CurrentHp() == 300
                && counterOnInvader.hpLost == 2 && invader.Health().CurrentHp() == 108);

        // MyceliumNode (attackPower = 0) khong the tan cong; Duplio hoi phuc tai vung re
        const DamageReport nodeStrike{node.StrikeTarget(&invader)};
        const int restored{duplio.PulseMyceliumHeal(20)}; // 68 -> 75 (+7)
        VerifyCase(
            summary,
            "CA-13",
            "MyceliumNode attackPower=0 tu choi StrikeTarget; Duplio hoi day 75/75 HP",
            !nodeStrike.accepted && restored == 7 && duplio.Health().CurrentHp() == 75);

        VerifyCase(
            summary,
            "CA-14",
            "BuildDiagnosticSnapshot xuat day du thong tin quan sat de kiem chung",
            !duplio.Health().BuildDiagnosticSnapshot().empty()
                && duplio.Health().TotalDamageTaken() == 22
                && duplio.Health().TotalHpHealed() == 7);
    }

    // CA-15 & CA-16: Danh sach vector<unique_ptr<CombatActor>> giu on dinh dia chi & 0 leak khi huy!
    {
        std::vector<std::unique_ptr<CombatActor>> squad{};
        squad.push_back(std::make_unique<CombatActor>(
            "DUP-Pinned", FactionRole::DuplioScout, 80, 10, 18));
        squad[0]->InstallArmor(std::make_unique<HardenedCarapace>(5, 1));

        const BioHealthComponent* pinnedHealthPtr{&squad[0]->Health()};
        for (int i{1}; i <= 15; ++i) {
            squad.push_back(std::make_unique<CombatActor>(
                "DUP-Clone-" + std::to_string(i), FactionRole::DuplioScout, 60, 0, 12));
        }

        VerifyCase(
            summary,
            "CA-15",
            "vector<unique_ptr<CombatActor>> no rong 15 lan van giu nguyen dia chi Health() cua #0",
            pinnedHealthPtr == &squad[0]->Health()
                && pinnedHealthPtr->OwnerTag() == "DUP-Pinned");

        // Ha guc Invader roi kiem tra Invader 0 HP khong the tiep tuc StrikeTarget
        CombatActor doomedInvader{"INV-Last", FactionRole::InvaderEnforcer, 15, 0, 25};
        squad[0]->StrikeTarget(&doomedInvader); // 18 dmg -> doomedInvader 0 HP
        const DamageReport deadAttack{doomedInvader.StrikeTarget(squad[0].get())};
        VerifyCase(
            summary,
            "CA-16",
            "Thuc the da guc (0 HP) bi khoa cung khong the StrikeTarget hay InstallArmor",
            !doomedInvader.Health().IsAlive()
                && !deadAttack.accepted
                && squad[0]->Health().CurrentHp() == 80);
    }

    std::cout << "----------------------------------------------------------------------\n";
    std::cout << "KET QUA NGHIEM THU THANH TUU 4: " << summary.passed << "/"
              << (summary.passed + summary.failed) << " PASS\n";
    return (summary.failed == 0) ? 0 : 1;
}
```

---

### 14. Lệnh Build Kiểm Chứng 3 Chế Độ & Kết Quả Nghiệm Thu `16/16 PASS` (Sản Phẩm Nghiệm Thu #4)

```bash
# 1. Debug (-g, assert bật):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g \
    damage_mitigator.cpp bio_health_component.cpp combat_encounter.cpp milestone4_suite_main.cpp -o m4_dbg

# 2. Release (-O2 -DNDEBUG):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 -DNDEBUG \
    damage_mitigator.cpp bio_health_component.cpp combat_encounter.cpp milestone4_suite_main.cpp -o m4_rel

# 3. AddressSanitizer + LeakSanitizer + UBSan + STL Bounds Check:
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -fsanitize=address,undefined -D_GLIBCXX_ASSERTIONS -g \
    damage_mitigator.cpp bio_health_component.cpp combat_encounter.cpp milestone4_suite_main.cpp -o m4_san
ASAN_OPTIONS=detect_leaks=1 ./m4_san
```

Kết quả chạy thật trên GCC 13.3 (cả 3 bản Debug, Release và Sanitizer xuất kết quả khớp nhau `100%`, `0` byte rò rỉ):

```text
=== POA32 THANH TUU 4: BO KIEM DINH 16 CA BIOHEALTHCOMPONENT & OWNERSHIP ===
  [PASS] CA-01: Constructor mac dinh (100/100) va kep bien dau vao sai mien (1/1 HP, 0/0 Sh)
  [PASS] CA-02: Hai BioHealthComponent doc lap: scoutA trung don & gan giap, scoutB nguyen 90/15
  [PASS] CA-03: Don nhe (5) < giam chan (15) voi floor=0: mitigated=5, Shield giu nguyen 10 (khong tang lau!)
  [PASS] CA-04: HardenedCarapace(20, floor=1) truoc don 6 dmg de lot dung 1 dmg (HP 80->79)
  [PASS] CA-05: SporeDampenerField(-40%) giam don 50 xuong 30 (-20 Shield, -10 HP -> 190 HP)
  [PASS] CA-06: Thay Mitigator moi: ban sao ten cu an toan, con tro moi doc dung SporeDampenerField
  [PASS] CA-07: UnequipMitigator dua ActiveMitigator()==nullptr va don 20 tru du 20 HP
  [PASS] CA-08: Tu choi ApplyDamage(0/-15) va Regenerate(-10), giu HitCount == 0
  [PASS] CA-09: Hoi mau kep tran (+20 len 60/60) va khi da 0 HP thi tu choi hoi sinh (0)
  [PASS] CA-10: PreviewDamageAfterMitigation kep ket qua [0, rawDamage] chong Mitigator viet sai
  [PASS] CA-11: CombatActor::StrikeTarget chan nullptr va chan tu tan cong chinh minh
  [PASS] CA-12: 3 thuc the (Duplio, MyceliumNode, Invader) giao tranh doc lap voi 3 cau hinh giap rieng
  [PASS] CA-13: MyceliumNode attackPower=0 tu choi StrikeTarget; Duplio hoi day 75/75 HP
  [PASS] CA-14: BuildDiagnosticSnapshot xuat day du thong tin quan sat de kiem chung
  [PASS] CA-15: vector<unique_ptr<CombatActor>> no rong 15 lan van giu nguyen dia chi Health() cua #0
  [PASS] CA-16: Thuc the da guc (0 HP) bi khoa cung khong the StrikeTarget hay InstallArmor
----------------------------------------------------------------------
KET QUA NGHIEM THU THANH TUU 4: 16/16 PASS
```

---

# CHẶNG 5 — PHẦN V. HỒ SƠ THỰC CHỨNG 3 LỖI MẪU (TRƯỚC & SAU KHI SỬA — SẢN PHẨM NGHIỆM THU #2)

*(Dưới đây là trọn bộ 3 biên bản thực nghiệm đã biên dịch và chạy thật trên GCC 13.3 + AddressSanitizer để anh đối chiếu trực tiếp khi thực hành Buổi 2!)*

### 15. Hồ Sơ Lỗi Mẫu #1 — Họ Lỗi `Compile / Link` (`undefined reference` Do Thiếu Phạm Vi Lớp `ClassName::`)

- **Đoạn mã trước khi sửa:**
  ```cpp
  // Trong tệp header mini_health.h:
  class MiniHealth {
  public:
      explicit MiniHealth(int hp) : hp_{hp} {}
      int EffectiveHp() const;
  private:
      int hp_{100};
  };

  // Trong tệp cài đặt mini_health.cpp (❌ LỖI: quên 'MiniHealth::' và 'const'):
  int EffectiveHp() {
      return 80;
  }
  ```
- **Kết quả quan sát trước khi sửa:** Biên dịch riêng `mini_health.cpp` thành `b1_impl.o` hoàn toàn không báo lỗi, nhưng bước liên kết cuối cùng nổ đỏ:
  ```text
  /usr/bin/ld: b1_main.o: in function `main':
  undefined reference to `MiniHealth::EffectiveHp() const'
  collect2: error: ld returned 1 exit status
  ```
- **Giải thích nguyên nhân gốc:** Thiếu tiền tố phạm vi `MiniHealth::` khiến trình biên dịch tạo ra ký hiệu hàm tự do `EffectiveHp()` thay vì phương thức thành viên `MiniHealth::EffectiveHp() const` mà `main.o` đang gọi.
- **Bản sửa chuẩn & Kết quả sau sửa:**
  ```cpp
  int MiniHealth::EffectiveHp() const {
      return hp_;
  }
  ```
  → Liên kết thành công `0` lỗi, xuất đúng giá trị `80`.

---

### 16. Hồ Sơ Lỗi Mẫu #2 — Họ Lỗi `Logic` (Sát Thương Âm Sau Giảm Chấn Làm Vỡ Bất Biến Giáp!)

- **Đoạn mã trước khi sửa:**
  ```cpp
  int maxShield{15};
  int bioShield{10};
  const int rawDamage{5};       // Đòn đánh nhẹ hợp lệ (> 0)
  const int flatReduction{12};  // Giáp giảm phẳng -12

  // ❌ LỖI LOGIC: Không kẹp dưới 0 sau khi giảm chấn!
  const int postMitigation{rawDamage - flatReduction};                          // = -7
  const int shieldAbsorbed{(postMitigation < bioShield) ? postMitigation : bioShield}; // = -7
  bioShield -= shieldAbsorbed;                                                  // 10 - (-7) = 17!
  ```
- **Kết quả quan sát trước khi sửa:**
  ```text
  TRUOC SUA: rawDamage=5 -> bioShield nhay len 17/15 (VO BAT BIEN!)
  ```
  *(Và nếu chạy bên trong `BioHealthComponent` ở chế độ Debug, chốt `AssertInvariant()` lập tức chặn đứng với `Assertion 'bioShield_ >= 0 && bioShield_ <= maxShield_' failed`!)*
- **Giải thích nguyên nhân gốc:** Phép trừ giảm chấn làm đại lượng sát thương đổi dấu sang âm (`-7`); khi đem trừ tiếp vào `bioShield_` (`-= -7`), phép trừ sát thương đảo chiều thành phép cộng giáp lậu vượt trần `maxShield_`.
- **Bản sửa chuẩn & Kết quả sau sửa:** Kẹp biên ở cả `HardenedCarapace::FilterIncomingDamage` lẫn chốt phòng vệ chiều sâu `std::clamp(filtered, 0, rawDamage)` trong `BioHealthComponent::PreviewDamageAfterMitigation` → Kiểm chứng bởi **`CA-03`** và **`CA-10`** đạt **`[PASS]`** (`bioShield_` giữ nguyên `10/15`, không tăng lậu một điểm nào!).

---

### 17. Hồ Sơ Lỗi Mẫu #3 — Họ Lỗi `Lifetime` (`heap-use-after-free` Khi Giữ Con Trỏ Mượn Qua Lệnh Thay Giáp)

- **Đoạn mã trước khi sửa:**
  ```cpp
  BioHealthComponent scout{"DUP-32", 80, 15};
  scout.EquipMitigator(std::make_unique<HardenedCarapace>(6, 1));

  const DamageMitigator* oldArmorView{scout.ActiveMitigator()};       // [T1] Mượn con trỏ
  scout.EquipMitigator(std::make_unique<SporeDampenerField>(50));     // [T2] Giải phóng giáp cũ!
  std::cout << "Giap cu la: " << oldArmorView->MitigatorName() << "\n"; // [T3] UB!
  ```
- **Kết quả quan sát trước khi sửa (với `-fsanitize=address`):**
  ```text
  ERROR: AddressSanitizer: heap-use-after-free on address 0x502000000010
  READ of size 8 at 0x502000000010 thread T0
      #0 in main verify_poa32_bugs_and_ex.cpp:55

  0x502000000010 is located 0 bytes inside of 16-byte region [0x502000000010, 0x502000000020)
  freed by thread T0 here:
      #0 in operator delete(void*, unsigned long)
      #1 in HardenedCarapace::~HardenedCarapace()
  ```
  *(Đọc kỹ biên bản pháp y tuyệt đẹp này: `READ of size 8 ... located 0 bytes inside of 16-byte region`! Vì `MitigatorName()` là hàm `virtual`, việc đầu tiên CPU làm tại `T3` là đọc **`8 bytes` con trỏ ẩn `vptr` nằm ở byte `0`** của khối `16 bytes` `HardenedCarapace` — khối nhớ vừa bị `virtual destructor` `~HardenedCarapace()` giải phóng tại `T2`! Toàn bộ kiến thức Bài 028–031 hiện lên rõ mồn một trên 8 dòng log!)*
- **Giải thích nguyên nhân gốc:** `oldArmorView` là con trỏ mượn không sở hữu (`.get()`). Khi `scout.mitigator_` (`std::unique_ptr` chủ sở hữu) nhận bộ giáp mới ở `T2`, nó giải phóng bộ giáp cũ ngay lập tức, làm `oldArmorView` hết hiệu lực.
- **Bản sửa chuẩn & Kết quả sau sửa:** Chép tên giáp cũ ra biến giá trị `const std::string previousArmorName{...};` **trước** khi gọi `EquipMitigator`, và lấy lại con trỏ mới `freshView` **sau** khi gọi `EquipMitigator` → Kiểm chứng bởi **`CA-06`** đạt **`[PASS]`**, sạch `100%` dưới AddressSanitizer!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 5:**
> Trong biên bản AddressSanitizer của Lỗi Mẫu #3 ở Mục 17, vì sao kích thước đối tượng `HardenedCarapace` trên Heap lại đúng bằng **`16 bytes`**, và vì sao lệnh lỗi đầu tiên lại là **`READ of size 8` ở độ lệch `0 bytes`**?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 5</summary>
>
> - `HardenedCarapace` có con trỏ bảng hàm ảo ẩn **`vptr` (`8 bytes`)** ở đầu đối tượng + hai biến `int flatReduction_` (`4 bytes`) và `int minRemaining_` (`4 bytes`) = đúng **`16 bytes`**!
> - Khi gọi hàm ảo `oldArmorView->MitigatorName()`, CPU phải đọc **`vptr` (`8 bytes`) nằm ngay tại độ lệch `0 bytes`** của đối tượng để tìm bảng `vtable` — nên ASan bắt gọn hành vi đọc 8 bytes tại byte `0`!
> </details>

---

# CHẶNG 6 — PHẦN VI & VII. 8 BÀI TẬP TỔNG HỢP KHÉP LẠI PHẦN 04 & CHECKLIST LÊN PHẦN 05

### 18. Hệ Thống 8 Bài Tập Tổng Duyệt Phần 04

#### Bài A — Phân Loại Nhanh 6 Triệu Chứng Lỗi Thực Chiến

Hãy xếp 6 tình huống dưới đây vào đúng họ lỗi (**`Compile`**, **`Link`**, **`Logic`**, hay **`Lifetime`**) và nêu **hành động đầu tiên** anh sẽ làm để bắt nó:
1. Gọi `actor.Health().ApplyDamage(10);` bị báo `passing 'const BioHealthComponent' as 'this' argument discards qualifiers`.
2. Chương trình build thành công, ASan báo `0` lỗi, nhưng `TotalHpHealed()` lại cộng cả phần máu thừa vượt quá `maxHp_` (ví dụ đang `55/60 HP` bơm `+20` mà `TotalHpHealed()` lại cộng `+20` thay vì `+5`).
3. Thêm tệp `damage_mitigator.h` mới nhưng quên gõ `damage_mitigator.cpp` vào dòng lệnh `g++`, báo `undefined reference to 'HardenedCarapace::HardenedCarapace(int, int)'`.
4. Giữ `const BioHealthComponent* p{&actorsVec[0].Health()};` với `std::vector<CombatActor> actorsVec` (lưu trực tiếp theo giá trị, không phải `unique_ptr`!), sau đó `actorsVec.push_back(...)` thêm `10` phần tử rồi đọc `p->CurrentHp()`.
5. Quên gắn `override` và gõ nhầm tên hàm ở lớp con thành `FilterIncommingDamage` (thừa chữ `m`), trình biên dịch báo `cannot declare variable ... to be of abstract type`.
6. Chạy bản Debug thấy in đúng tên `"Duplio-A"`, chuyển sang bản Release `-O2` lại in ra ký tự lạ ở hàm trả về `const std::string&` của một biến cục bộ.

<details>
<summary>✅ Đáp án Bài A</summary>

1. **`Compile`** (cố gọi hàm sửa dữ liệu qua getter `const T&` — sửa bằng cách gọi hành vi `actor.ReceiveHit(10)`).
2. **`Logic`** (cộng nhầm tham số đầu vào `healAmount` thay vì lượng máu thực hồi `actualHealed` — viết ca thử sát trần `55/60 + 20` và soi biến trong hàm `RegenerateOnMycelium`).
3. **`Link`** (thiếu tệp mã máy của `damage_mitigator.cpp` khi liên kết — bổ sung `damage_mitigator.cpp` vào lệnh build / Project).
4. **`Lifetime`** (`std::vector<CombatActor>` lưu giá trị trực tiếp nên `push_back` dời cả `CombatActor` lẫn subobject `health_` bên trong sang mảng mới — bật ASan bắt `heap-use-after-free`, đổi sang lưu `SpawnId` hoặc `vector<unique_ptr<CombatActor>>`).
5. **`Compile`** (nhầm tên hàm nên hàm thuần ảo `= 0` của lớp cha chưa được cài đặt — luôn gắn `override` và đối chiếu dòng `note:` của trình biên dịch).
6. **`Lifetime`** (trả tham chiếu tới biến cục bộ đã hủy `stack-use-after-return` — bật `-Werror=return-local-addr` và ASan, đổi kiểu trả về thành `std::string` theo giá trị).
</details>

---

#### Bài B — Truy Vết Song Song Hai Đối Tượng Độc Lập Có Gắn Giáp Đa Hình

Dự đoán chính xác hai chuỗi kết quả `BuildDiagnosticSnapshot()` của `d` và `inv` ở cuối đoạn code sau:

```cpp
BioHealthComponent d{"DUP", 70, 10};
BioHealthComponent inv{"INV", 90, 20};
d.EquipMitigator(std::make_unique<HardenedCarapace>(5, 1));
inv.EquipMitigator(std::make_unique<SporeDampenerField>(50));

d.ApplyDamage(25);
inv.ApplyDamage(60);
d.ApplyDamage(3);
d.RegenerateOnMycelium(15);

std::cout << "DUP: " << d.BuildDiagnosticSnapshot() << "\n";
std::cout << "INV: " << inv.BuildDiagnosticSnapshot() << "\n";
```

<details>
<summary>✅ Đáp án Bài B (đã chạy thật đối chiếu)</summary>

```text
DUP: [DUP | HP=70/70 | Sh=0/10 | Armor=HardenedCarapace(-5, floor=1) | Hits=2 | Taken=21 | Healed=11]
INV: [INV | HP=80/90 | Sh=0/20 | Armor=SporeDampenerField(-50%) | Hits=1 | Taken=30 | Healed=0]
```

- **Trên `d` (`DUP`):**
  - Đòn `25`: giảm phẳng `-5` còn `20` → trừ hết `10` Shield (`0/10`) và trừ `10` HP (`60/70`). `Taken = 20`, `Hits = 1`.
  - Đòn `3`: `3 - 5 = -2`, bị sàn `floor = 1` giữ lại **`1`** sát thương → trừ `1` HP (`59/70`). `Taken = 21`, `Hits = 2`.
  - Hồi máu `15`: đang thiếu `70 - 59 = 11` → chỉ thực hồi **`+11`** lên đầy `70/70` (`Healed = 11`).
- **Trên `inv` (`INV`):** Hoàn toàn độc lập với `d`! Đòn `60` bị màng bào tử `-50%` cắt còn `30` → trừ hết `20` Shield (`0/20`) và trừ `10` HP (`80/90`), `Hits = 1`, `Taken = 30`, `Healed = 0`.
</details>

---

#### Bài C — Giải Án Lỗi Linker Kinh Điển Thứ Hai: `multiple definition of ...`

Một bạn học viên tạo tệp `bonus_rules.h` (đã có `#pragma once` đàng hoàng ở dòng 1!) và viết luôn thân một hàm phụ vào trong tệp `.h` đó:
```cpp
// tệp: bonus_rules.h
#pragma once
int ComputeBonus() { return 5; }
```
Khi cả `combat_encounter.cpp` lẫn `milestone4_suite_main.cpp` cùng `#include "bonus_rules.h"`, lúc bấm Build thì Linker nổ lỗi:
```text
/usr/bin/ld: multiple definition of `ComputeBonus()'; first defined here
collect2: error: ld returned 1 exit status
```
1. Giải thích vì sao đã có `#pragma once` mà vẫn bị lỗi **`multiple definition`** (định nghĩa trùng lặp)?
2. Nêu cách sửa chuẩn theo đúng kiến thức Bài 022!

<details>
<summary>✅ Đáp án Bài C (thông báo `ld` đã kiểm chứng thực tế)</summary>

1. `#pragma once` chỉ chống việc dán lặp `bonus_rules.h` hai lần **bên trong cùng một tệp `.cpp`**! Ở đây có **hai tệp `.cpp` độc lập** (`combat_encounter.cpp` và `milestone4_suite_main.cpp`) được dịch riêng rẽ: tệp `.o` thứ nhất tạo ra một bản mã máy `ComputeBonus()`, tệp `.o` thứ hai cũng tạo ra một bản mã máy `ComputeBonus()`. Khi Linker ghép hai tệp `.o` lại, nó thấy hai hàm trùng hệt tên nhau (vi phạm quy tắc *One Definition Rule — ODR*) nên từ chối liên kết!
2. **Cách sửa chuẩn Bài 022:** Trong `bonus_rules.h` chỉ để **khai báo** `int ComputeBonus();`, còn phần thân `{ return 5; }` chuyển sang đặt duy nhất ở **một tệp `bonus_rules.cpp`**! *(Hoặc nếu hàm chỉ dùng nội bộ trong 1 tệp `.cpp`, đặt nó vào `namespace { ... }` không tên bên trong tệp `.cpp` đó như `SanitizeMaxHp` của chúng ta!)*
</details>

---

#### Bài D — Săn Bug Logic: "Hồi Sinh Xác Chết & Âm Thầm Cộng Lố Thống Kê"

AI sửa lại hàm `RegenerateOnMycelium` như dưới đây cho *"ngắn gọn"*. Hãy chỉ ra **2 lỗi logic** làm sai luật của `BioHealthComponent` và nêu đúng 2 ca thử sẽ bắt quả tang chúng:

```cpp
int BioHealthComponent::RegenerateOnMycelium(int healAmount) {
    if (healAmount <= 0) {
        return 0;
    }
    currentHp_ = std::min(maxHp_, currentHp_ + healAmount);
    totalHpHealed_ += healAmount;
    return healAmount;
}
```

<details>
<summary>✅ Đáp án Bài D</summary>

1. **Lỗi 1 — Hồi sinh xác chết (`0 HP`):** Bỏ mất kiểm tra `|| !IsAlive()` ở đầu hàm! Một thực thể đã tử trận (`currentHp_ == 0`) gọi `RegenerateOnMycelium(30)` sẽ đội mồ sống dậy với `30 HP` → Bị bắt sống ngay bởi **`CA-09`**!
2. **Lỗi 2 — Báo cáo lố lượng máu hồi khi chạm trần `maxHp_`:** Khi đang `50/60 HP` mà truyền `healAmount = 40`, máu chỉ tăng thực tế `+10` (lên `60`), nhưng hàm lại cộng `totalHpHealed_ += 40` và `return 40`! → Bị bắt sống ngay bởi ca kiểm tra sát trần của **`CA-09`** (`healed == 20 && unit.TotalHpHealed() == 20`)!
</details>

---

#### Bài E — Vẽ Sơ Đồ `T1 → T2 → T3` Và Vá Lỗi Lifetime Cho Trạm Quân Y

Chỉ rõ 3 mốc **`T1`, `T2`, `T3`** gây lỗi bộ nhớ trong đoạn code dưới đây và nêu **hai cách sửa** khác nhau (một cách dùng kiến thức Bài 029, một cách dùng kiến thức Bài 030):

```cpp
std::vector<CombatActor> garrison{};
garrison.push_back(CombatActor{"DUP-01", FactionRole::DuplioScout, 80, 10, 15});

const BioHealthComponent* medicMonitor{&garrison[0].Health()};          // Dòng A
garrison.push_back(CombatActor{"DUP-02", FactionRole::DuplioScout, 70, 0, 12}); // Dòng B
std::cout << medicMonitor->BuildDiagnosticSnapshot() << "\n";           // Dòng C
```

<details>
<summary>✅ Đáp án Bài E</summary>

- **Sơ đồ 3 mốc:**
  - **`T1` (Dòng A):** `medicMonitor` mượn địa chỉ subobject `health_` nằm bên trong phần tử `garrison[0]` khi `size == 1, capacity == 1`.
  - **`T2` (Dòng B):** `garrison.push_back(...)` vượt `capacity` khiến `std::vector<CombatActor>` cấp phát mảng Heap mới, dời `DUP-01` đi nơi khác và giải phóng mảng Heap cũ → `medicMonitor` hóa con trỏ treo!
  - **`T3` (Dòng C):** Gọi `BuildDiagnosticSnapshot()` trên vùng Heap đã chết (`heap-use-after-free`).
- **Cách sửa 1 (Bài 029 — Lấy lại địa chỉ sau khi sửa `vector`):** Không lấy `medicMonitor` trước `push_back`, hoặc sau Dòng B gán lại `medicMonitor = &garrison[0].Health();` (hoặc quản lý qua `SpawnId`).
- **Cách sửa 2 (Bài 030 — Dùng `std::vector<std::unique_ptr<CombatActor>>`):** Khi lưu các vật chủ trên Heap qua `unique_ptr` (như **`CA-15`** của Chặng 4), `push_back` chỉ dời mảng các ô `8 bytes` `unique_ptr`, còn bản thân đối tượng `CombatActor` và `health_` của nó trên Heap đứng yên cố định tại địa chỉ cũ!
</details>

---

#### Bài F — Xưởng Mod Đa Hình: Chế Tạo Lá Chắn Chống Đòn Chí Mạng `ThresholdCapWard`

Không sửa bất kỳ tệp nào của `BioHealthComponent`, hãy viết lớp con thứ ba kế thừa từ `DamageMitigator` mang tên **`class ThresholdCapWard : public DamageMitigator`**:
- Constructor `explicit ThresholdCapWard(int maxDamagePerHit)` (kẹp `maxDamagePerHit_ >= 1`).
- Luật giảm chấn `FilterIncomingDamage(int rawDamage) const override`: mọi đòn đánh nặng vượt quá `maxDamagePerHit_` đều bị cắt gọt tối đa chỉ còn đúng `maxDamagePerHit_` điểm sát thương (ví dụ `maxDamagePerHit_ = 25`: đòn nhẹ `12` vẫn giữ `12`, nhưng phát pháo hạng nặng `90` của trùm `Invader` bị kẹp trần chỉ còn `25` — cứu `Duplio` thoát chết bất ngờ trong 1 phát bắn!).
- Viết `MitigatorName() const override` và dự đoán `mitigatedBlocked`, `CurrentHp()`, `BioShield()` khi `BioHealthComponent{"DUP-Ward", 80, 10}` lắp `ThresholdCapWard{25}` rồi nhận pháo `90` sát thương.

<details>
<summary>✅ Đáp án Bài F (đã biên dịch và chạy thật dưới ASan)</summary>

```cpp
class ThresholdCapWard : public DamageMitigator {
public:
    explicit ThresholdCapWard(int maxDamagePerHit)
        : maxDamagePerHit_{(maxDamagePerHit < 1) ? 1 : maxDamagePerHit} {
    }

    int FilterIncomingDamage(int rawDamage) const override {
        if (rawDamage <= 0) {
            return 0;
        }
        return std::min(rawDamage, maxDamagePerHit_);
    }

    std::string MitigatorName() const override {
        return "ThresholdCapWard(cap=" + std::to_string(maxDamagePerHit_) + ")";
    }

private:
    int maxDamagePerHit_{25};
};
```

Kết quả chạy thật với đòn pháo `90` sát thương trên `80 HP, 10 Shield`:
```text
blocked=65 hp=65 sh=0
```
(`90` sát thương bị `ThresholdCapWard{25}` chặn mất `65`, còn `25` đi xuống trừ hết `10` Shield và `15` HP → chiến binh vẫn sống khỏe với `65/80 HP`!)
</details>

---

#### Bài G — Thiết Kế Sơ Đồ Ownership Ngắn Cho Hệ Thống Mới

Giả sử anh chuẩn bị thiết kế một **`MyceliumHealingTower`** (Tháp Nấm Hồi Phục):
- Tháp có một bộ sinh mệnh `BioHealthComponent` của riêng tháp.
- Tháp có một khe gắn lõi xúc tác đa hình `CatalystCore` (có thể trống hoặc thay lõi mới lúc chạy).
- Tháp có thể hướng tia hồi phục vào một đồng đội `CombatActor` đứng gần (lúc có đồng đội trong tầm, lúc không có ai).

Hãy chỉ định **kiểu khai báo C++20 chính xác** cho 3 biến thành viên trên của `MyceliumHealingTower` (kèm ghi chú *Owner* hay *Borrower* cho từng dòng, không dùng `std::shared_ptr`).

<details>
<summary>✅ Đáp án Bài G</summary>

```cpp
class MyceliumHealingTower {
    // ...
private:
    // 1. OWNER (Value Composition - Bài 027): Máu ruột thịt sinh-tử cùng tháp
    BioHealthComponent towerHealth_;

    // 2. OWNER ĐỘC QUYỀN 0..1 (RAII unique_ptr - Bài 030 & 031): Lõi đa hình có thể trống/thay mới
    std::unique_ptr<CatalystCore> catalyst_{nullptr};

    // 3. BORROWER KHÔNG SỞ HỮU (Non-owning Pointer - Bài 028 & 029): Đồng đội tùy chọn ngoài chiến trường
    //    (Hoặc lưu int targetSpawnId_{0} nếu danh sách CombatActor nằm trong vector giá trị co giãn!)
    CombatActor* linkedAlly_{nullptr};
};
```
</details>

---

#### Bài H — Tổng Duyệt Nghiệm Thu Trên Visual Studio 2022 (Debugger + AddressSanitizer)

Khi anh học tới bài này trên máy Windows của mình, hãy làm bài lễ tốt nghiệp Phần 04 trong 10 phút sau:
1. Đưa `7` tệp của Chặng 4 vào project **Visual Studio 2022**, bật **`C++ Language Standard: ISO C++20 (/std:c++20)`** và **`Enable Address Sanitizer: Yes (/fsanitize=address)`**.
2. Đặt **Breakpoint (`F9`)** tại dòng `const DamageReport hitOnDuplio{invader.StrikeTarget(&duplio)};` trong **`CA-12`** của `milestone4_suite_main.cpp`, bấm **`F5`**.
3. Dùng **`F11` (Step Into)** đi xuyên suốt một hành trình trọn vẹn của Phần 04:
   - Từ `CombatActor::StrikeTarget` (kiểm tra con trỏ `optionalTarget != nullptr` — Bài 028)
   - Đi vào `CombatActor::ReceiveHit` → ủy quyền sang thành phần `BioHealthComponent::ApplyDamage` (Composition — Bài 027)
   - Nhảy qua con trỏ thông minh `mitigator_->FilterIncomingDamage` (RAII `unique_ptr` + bảng hàm ảo `__vfptr` nhảy thẳng vào `HardenedCarapace::FilterIncomingDamage` — Bài 030 & 031!)
   - Quay về trừ `bioShield_`, trừ `currentHp_` và kiểm tra `AssertInvariant()` (Bảo vệ bất biến lớp — Bài 023 & 025)!
4. Thả **`F5`** cho chương trình chạy tới cuối màn hình: ngắm dòng chữ **`KET QUA NGHIEM THU THANH TUU 4: 16/16 PASS`** hiện lên xanh mướt với `0` cảnh báo từ AddressSanitizer!

<details>
<summary>✅ Ý nghĩa cột mốc Bài H</summary>

Khoảnh khắc anh bấm `F11` đi xuyên từ con trỏ mục tiêu → thực thể ghép Component → `unique_ptr` → hàm ảo `override` → chốt `assert` bất biến mà hiểu rõ từng bước CPU đang làm gì trong RAM, anh đã nắm trọn trong tay **nền tảng cốt lõi nhất của lập trình C++ hướng đối tượng an toàn** — chính là bộ khung xương sống mà Unreal Engine (`AActor` + `UActorComponent`) xây dựng bên trên!
</details>

---

### 19. 📋 Checklist Tổng Nghiệm Thu Khép Lại Phần 04 — Sẵn Sàng Tiến Vào Phần 05!

Đề cương chính thức xác nhận hoàn thành **Thành tựu 4 (và toàn bộ Phần 04: Bài 025 – 032)** khi anh tích đủ 4 tiêu chí sản phẩm dưới đây:

- [ ] **1. Hai (và ba) đối tượng hoạt động độc lập:** `BioHealthComponent` hoạt động độc lập hoàn toàn trên nhiều thực thể (`scoutA` vs `scoutB`; `Duplio`, `MyceliumNode`, `Invader`) với cấu hình máu, giáp và bộ giảm chấn riêng biệt (`CA-02`, `CA-12`).
- [ ] **2. Hồ sơ giải thích & kết quả sửa 3 lỗi mẫu:** Hiểu rõ nguyên nhân gốc, công cụ bắt lỗi và bản sửa đã kiểm chứng cho cả 3 họ lỗi: **Compile/Link** (`undefined reference` / `multiple definition`), **Logic** (âm sát thương phá bất biến giáp), và **Lifetime** (`heap-use-after-free` khi giữ con trỏ mượn qua lệnh thay `unique_ptr`).
- [ ] **3. Sơ đồ Ownership ngắn, rõ chủ quyền:** Phân biệt dứt khoát trên sơ đồ nét liền **OWNS** (Value Composition / `std::unique_ptr` / `std::vector`) với nét đứt **BORROWS** (`T*` / `const T*` / `T&` / `const T&`), chỉ ra chính xác ai giải phóng từng tài nguyên mà không lạm dụng `shared_ptr`.
- [ ] **4. Bản source đa file chạy đúng chuẩn C++20:** Lưu giữ trọn bộ `7` tệp `.h`/`.cpp` biên dịch sạch `-Werror`, vượt qua `16/16` ca thử tự động trên cả Debug, Release và Sanitizer.

> 🏆 **CHÚC MỪNG ANH KHÉP LẠI PHẦN 04 & MỞ CÁNH CỬA SANG PHẦN 05 (`Bài 033 – 040`)!**
> Chặng kế tiếp — **Phần 05: Đọc code hiện đại và hoàn tất lập trình nền (`Bài 033 → Bài 040`)** — chính là **chặng nước rút 8 bài cuối cùng của C++ thuần túy trước khi chúng ta chính thức bay vào Unreal Engine ở Bài 041**!
> Trong Phần 05, anh sẽ hoàn thiện nốt bộ kỹ năng đọc & làm chủ C++20 hiện đại cực kỳ thực dụng cho làm game:
> - **Bài 033:** `Copy, move và Rule of Zero` (hiểu sâu khi nào C++ chép, khi nào chuyển tài nguyên `std::move`, và trạng thái đối tượng sau khi move);
> - **Bài 034 – 036:** Đọc `template` & API thư viện chuẩn, `lambda` & callback an toàn vòng đời, định danh ổn định & tra cứu nhanh bằng `std::unordered_map`;
> - **Bài 037 – 040:** Lưu/tải file save có kiểm tra `version` (`ifstream`/`ofstream` theo RAII), tách dữ liệu một lượt (`RunState`) với tiến triển lâu dài (`MetaState`), quy trình giao việc & đọc diff code AI chuyên nghiệp, và kết lại bằng **Thành tựu 5 (Bài 040): Game Console Hai Lượt Có Save/Load Hoàn Chỉnh**!
