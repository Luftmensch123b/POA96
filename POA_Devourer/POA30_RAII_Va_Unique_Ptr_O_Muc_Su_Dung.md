# PATH OF AWAKENING — BÀI 030: RAII VÀ `unique_ptr` Ở MỨC SỬ DỤNG
**Stack vs Heap (*Free Store*) · Giải Phẫu Cơ Chế `new`/`delete` & 3 Tai Họa Quản Lý Tay · Triết Lý Vàng RAII (*Resource Acquisition Is Initialization*) · Chủ Sở Hữu Độc Quyền `std::unique_ptr<T>` & `std::make_unique<T>` · Chuyển Giao Quyền Sở Hữu (`std::move` & Factory) · Cho Mượn Qua `.get()` · `std::vector<std::unique_ptr<T>>` · Vì Sao Không Dùng `std::shared_ptr` Cho Mọi Quan Hệ (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Phần 04 — Đối tượng và tài nguyên an toàn (*Nền dùng được — Bài thứ 6/8*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:**
  - **Bài 026:** Constructor, Destructor `~T()`, vòng đời tự động theo phạm vi `{}` trên Stack và *Rule of Zero*.
  - **Bài 028:** Địa chỉ bộ nhớ, con trỏ thô (`T*`, `const T*`), toán tử `*` / `->` và `nullptr`.
  - **Bài 029:** Phân biệt Chủ sở hữu (*Owner*) với Người mượn (*Borrower*), lỗi con trỏ treo và bộ dò Sanitizer.
- **Ràng buộc phạm vi của Bài 030 (Đúng chuẩn Đề cương):**
  1. **`new` / `delete` chỉ dùng để giải thích cơ chế bên dưới khi cần** — toàn bộ code sản phẩm và Lab C++20 đều dùng kiểu tự quản (`std::vector`, `std::string`, `std::unique_ptr` + `std::make_unique`) với **`0` chữ `new` và `0` chữ `delete`**.
  2. Học `std::unique_ptr` và chuyển giao quyền sở hữu (`std::move`) **ở mức nhận biết và sử dụng chuẩn xác**; **chưa cần tự viết lớp smart pointer riêng** hay đi sâu vào cài đặt *move constructor* thủ công.
- **Đích cần đạt của Bài 030:**
  1. Hiểu trọn vẹn bản chất của **RAII**: gắn sinh mạng tài nguyên động trên Heap vào vòng đời xác định của đối tượng chủ sở hữu trên Stack.
  2. **Chỉ ra chính xác ai giải phóng tài nguyên và vào khoảnh khắc nào** (ra khỏi dấu `}`, hủy lớp chứa, gọi `.reset()`, hay gán đè quyền sở hữu mới).
  3. Dùng chuẩn bộ đôi **Owner (`std::unique_ptr<T>`)** và **Borrower (`T*` / `const T*` qua `.get()` hoặc `T&` qua `*ptr`)**, thay thế được quan hệ quản lý tay `new`/`delete` sang kiểu tự quản.
  4. Giải thích được **vì sao không dùng `std::shared_ptr` cho mọi quan hệ**.

> [!TIP]
> **Nhịp tự học gợi ý (Chia 6 Chặng × 20–25 phút):**
> Nhiều người học C++ theo giáo trình cũ thường bị ám ảnh bởi những cơn ác mộng quên `delete` gây rò rỉ RAM hoặc `delete` nhầm hai lần gây sập game. Bài 030 sẽ cho anh thấy C++20 hiện đại giải quyết bài toán đó thanh lịch đến nhường nào: anh vẫn nắm quyền kiểm soát sát phần cứng với chi phí đúng `8 bytes` hệt như một con trỏ thô, biết chính xác tới từng dòng lệnh thời điểm tài nguyên được thu hồi, mà không phải tự tay viết lấy một lệnh `delete` nào!

---

## Bản đồ 6 Chặng Tự Học — Bài 030

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :---: | :---: |
| **Chặng 1** | **Phần I** | Khi Stack không đủ dùng: đối chiếu Stack vs Heap (*Free Store*); mở nắp ca-pô xem cơ chế `new`/`delete` và 3 tai họa quản lý tay; bản chất triết lý RAII; nhận ra `std::string` & `std::vector` chính là RAII | `01 – 04` | ~25 phút |
| **Chặng 2** | **Phần II** | Giải phẫu `std::unique_ptr<T>` (`8 bytes` zero-overhead) & `std::make_unique`; cơ chế `= delete` khóa sao chép; bảng 6 thao tác cốt lõi; giao thức cho mượn `.get()` / `*ptr`; bản chất chuyển chủ sở hữu qua Factory & `std::move` | `05 – 08` | ~25 phút |
| **Chặng 3** | **Phần III** | Ghép `std::vector<std::unique_ptr<T>>` giữ cố định địa chỉ Heap khi `vector` nở rộng; truy vết 4 thời điểm thu hồi tài nguyên; phản biện vì sao không rải `std::shared_ptr` khắp nơi; *Rule of Zero* với `unique_ptr` | `09 – 12` | ~20 phút |
| **Chặng 4** | **Phần IV** | 4 bẫy thực tế kiểm chứng trên GCC 13.3 + LeakSanitizer/ASan: rò rỉ `new` khi `return` sớm, lỗi biên dịch khi chép `unique_ptr`, bẫy *use-after-move*, và thảm họa bọc `.get()` vào hai `unique_ptr` + mẫu thay `new`/`delete` bằng RAII | `13 – 16` | ~25 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** Lab 01 truy vết `[HEAP-BORN]`/`[HEAP-FREE]` & ổn định địa chỉ Heap + Lab 02 project `5` file (`MyceliumHatchery` → `DevoukaActiveController`) đạt `16/16 PASS` trên Debug, Release và ASan/LeakSanitizer | `17 – 20` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Quy trình cùng AI đối chiếu Owner vs Borrower & thay quản lý tay bằng RAII, 8 bài tập thực chiến (chỉ người giải phóng, bắt 4 lỗi GCC/ASan, cải tổ lớp rò rỉ, AI review, Debugger Watch `unique_ptr`) & Checklist | `21 – 22` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. TỪ STACK SANG HEAP & TRIẾT LÝ VÀNG RAII

### 01. Khi Stack Không Đủ Dùng: Phân Biệt Rạch Ròi Stack Với Heap (*Free Store*)

Từ Bài 001 đến Bài 029, mọi biến cục bộ anh khai báo trong hàm (`int hp{80};`, `BioHealth scout{"DUP-01", 80, 20};`) đều nằm trên **Stack (*Ngăn xếp lời gọi hàm*)**. Stack cực kỳ nhanh và gọn: bước vào `{` là lùi đỉnh ngăn xếp cấp chỗ trong 1 lệnh CPU, bước qua `}` là chạy destructor thu hồi ngay lập tức theo trật tự LIFO (Bài 026).

Tuy nhiên, chính sự gắn chặt vào khung hàm `{}` đó khiến **Stack có 3 giới hạn tự nhiên** không thể gánh hết mọi bài toán của một game lớn:

1. **Không thể sống vượt khỏi hàm đã tạo ra nó (trừ khi chép giá trị ra ngoài):**
   - Trong *Prototype of Devourer*, buồng ấp `MyceliumHatchery` tạo ra một vật chủ `DuplioVessel` phức tạp (không được phép nhân bản vô tính bằng phép sao chép), giữ nó chờ trong khoang dự bị, rồi giữa trận **chuyển giao nguyên con** sang cho `DevoukaActiveController` điều khiển, và có thể thu hồi hoặc hủy ngay khi tử trận — vòng đời của sinh vật này **hoàn toàn độc lập với dấu `}` của bất kỳ hàm đơn lẻ nào**!
2. **Địa chỉ vật lý bị xê dịch nếu đặt trực tiếp trong `std::vector<T>`:**
   - Như anh đã mổ xẻ ở Bài 029, các phần tử nằm trực tiếp trong `std::vector<Duplio>` sẽ bị dời sang địa chỉ mới mỗi khi `vector` cấp phát lại. Đôi khi ta cần bản thân đối tượng nặng **đứng yên cố định tại một địa chỉ duy nhất từ lúc sinh đến lúc chết**!
3. **Dung lượng Stack rất nhỏ:**
   - Mặc định mỗi luồng chương trình chỉ có khoảng **`1 MB` Stack trên Windows (Visual Studio)** và **`8 MB` trên Linux**. Đặt các cấu trúc dữ liệu khổng lồ trực tiếp lên Stack sẽ làm tràn ngăn xếp (*Stack Overflow*). *(Ngoài ra, ngay ở Bài 031 kế tiếp, khi một danh sách cần chứa lẫn lộn nhiều chủng loại sinh vật kế thừa có kích thước khác nhau, chúng bắt buộc phải sống trên Heap!)*

Để vượt qua 3 giới hạn này, C++ sử dụng vùng nhớ thứ hai rộng lớn gấp hàng nghìn lần: **Heap** (trong chuẩn C++ còn gọi là **Free Store — *Vùng nhớ tự do***).

| Tiêu chí đối chiếu | Stack (*Ngăn xếp hàm*) | Heap / Free Store (*Vùng nhớ tự do*) |
| :--- | :--- | :--- |
| **Dung lượng khả dụng** | Nhỏ, cố định (`~1 – 8 MB`). | Rất lớn (hàng **Gigabyte**, tùy RAM hệ thống). |
| **Tốc độ cấp phát** | Nhanh tức thì (`1` phép dịch thanh ghi đỉnh Stack). | Chậm hơn Stack (bộ cấp phát phải tìm khối RAM trống phù hợp). |
| **Ai quyết định lúc sinh & lúc chết?** | **Cứng theo phạm vi `{}`** của hàm/block khai báo biến. | **Linh hoạt hoàn toàn:** sinh ra bất cứ lúc nào, sống xuyên qua nhiều hàm cho tới khi chủ sở hữu giải phóng! |
| **Sự ổn định địa chỉ** | Cố định trong phạm vi hàm đó, chết khi thoát hàm. | **Đứng yên 100% tại địa chỉ được cấp** suốt toàn bộ vòng đời đối tượng! |
| **Rủi ro nếu quản lý sai** | Trả nhầm địa chỉ biến cục bộ (`stack-use-after-scope` — Bài 026/029). | Nếu quản lý tay: **rò rỉ RAM (*memory leak*)**, **xóa hai lần (*double free*)**, hoặc dùng sau khi xóa (`heap-use-after-free`). |

---

### 02. Mở Nắp Ca-pô Xem Cơ Chế `new` / `delete` — Và Ba Tai Họa Của Quản Lý Tay

> [!NOTE]
> **Kỷ luật phạm vi của Đề cương Bài 030:** *"new/delete chỉ dùng để giải thích cơ chế khi cần."* Anh đọc mục này để **hiểu bản chất cơ học bên dưới con trỏ thông minh**, chứ trong code C++20 thực tế của chúng ta sẽ **không tự tay gõ `new` hay `delete`**!

Ở tầng thấp của C++, một đối tượng trên Heap được tạo và hủy qua hai toán tử ngược chiều nhau:
- **Cấp phát tay (`BioHealth* raw{new BioHealth{"DUP-01", 80, 20}};`):**
  1. Xin bộ cấp phát Heap một khối nhớ trống đủ `sizeof(BioHealth)` (`48 bytes`), giả sử tại địa chỉ `0x5060_0100`.
  2. Chạy constructor `BioHealth(...)` để khởi tạo đối tượng ngay trên khối nhớ đó, rồi trả con số địa chỉ `0x5060_0100` về cho biến con trỏ `raw` (`8 bytes` nằm trên Stack).
- **Giải phóng tay (`delete raw;`):**
  1. Đi tới địa chỉ `0x5060_0100`, gọi destructor `~BioHealth()` để dọn dẹp nội bộ đối tượng.
  2. Trả khối `48 bytes` tại `0x5060_0100` về lại cho hệ thống Heap tái sử dụng.

Nghe qua tưởng đơn giản: *"Có `new` thì nhớ viết `delete` ở cuối hàm là xong chứ gì?"* Nhưng trong một dự án game thực tế có hàng trăm nhánh rẽ, việc bắt con người nhớ viết `delete` thủ công dẫn tới **ba tai họa kinh điển**:

```cpp
// ❌ CHỈ DÙNG ĐỂ MINH HỌA CƠ CHẾ LỖI: Quản lý Heap thủ công bằng new / delete
int EvaluateScoutInStorm(int radiationLevel, bool ambushDetected) {
    BioHealth* rawScout{new BioHealth{"DUP-Manual", 80, 15}}; // Xin 48B trên Heap

    if (radiationLevel > 100) {
        return -1; // 💥 TAI HỌA 1a (RÒ RỈ BỘ NHỚ): Thoát hàm sớm -> nhảy qua dòng delete bên dưới!
    }
    if (ambushDetected) {
        rawScout = new BioHealth{"DUP-Decoy", 40, 0}; // 💥 TAI HỌA 1b: Ghi đè địa chỉ mới làm ĐỨT DÂY mất dấu vùng nhớ cũ!
    }

    const int result{rawScout->CurrentHp()};
    delete rawScout; // Chỉ chạy được tới đây nếu không vướng bất kỳ nhánh thoát sớm hay ngoại lệ nào!
    return result;
}
```

Hãy điểm mặt đủ 3 tai họa của cách làm cũ này:
1. **Rò rỉ bộ nhớ (*Memory Leak*):** Khi hàm `return -1;` sớm (hoặc gặp `break`, `continue`, `throw`), biến con trỏ `rawScout` (`8 bytes` trên Stack) biến mất, nhưng khối `48 bytes` trên Heap **không bao giờ tự chết**! Nó biến thành "rác vũ trụ" trôi nổi không còn ai giữ địa chỉ để `delete` được nữa. Nếu hàm này chạy 60 lần mỗi giây trong vòng lặp game, RAM của người chơi sẽ phình lên không phanh cho tới khi hệ điều hành giết cứng tiến trình!
2. **Giải phóng hai lần (*Double Free*):** Nếu hai nơi cùng giữ con trỏ thô `BioHealth*` trỏ vào `0x5060_0100` và cả hai đều tưởng mình là người dọn dẹp nên cùng gọi `delete`, lần `delete` thứ hai sẽ phá nát bảng sổ cái của bộ cấp phát Heap — làm chương trình sập ngay tức khắc hoặc mở ra lỗ hổng bảo mật nghiêm trọng.
3. **Chữ ký hàm mù mờ quyền sở hữu:** Nhìn khai báo `BioHealth* FindOrCreateUnit();`, người đọc không tài nào biết con trỏ trả về là đồ mới `new` (bắt người gọi phải `delete`) hay chỉ là địa chỉ mượn từ một mảng có sẵn (gọi `delete` là sập game ngay!).

---

### 03. Triết Lý Vĩ Đại Nhất Của C++ Hiện Đại: RAII (*Resource Acquisition Is Initialization*)

Để diệt tận gốc cả ba tai họa trên mà không cần tới bộ dọn rác GC nặng nề, cha đẻ C++ Bjarne Stroustrup đã xây dựng nên triết lý nền tảng mang tên **RAII** — viết tắt của cụm từ lịch sử **Resource Acquisition Is Initialization** (*Nắm giữ tài nguyên gắn liền với việc khởi tạo đối tượng*).

Đừng để cái tên tiếng Anh hàn lâm làm anh thấy xa lạ! Bản chất của RAII giản dị và thông minh tuyệt đỉnh chỉ trong **một ý tưởng bắc cầu**:

> - Một vùng nhớ thô trên **Heap** không biết tự dọn mình khi thoát hàm...
> - **NHƯNG** một đối tượng cục bộ trên **Stack** thì **LUÔN LUÔN** được trình biên dịch C++ gọi **Destructor `~T()` tự động 100%** ngay khoảnh khắc rời phạm vi `{}` (Bài 026)!
> - **Vậy hãy nhốt địa chỉ tài nguyên trên Heap vào bên trong `private` của một Đối tượng Chủ Sở Hữu nhỏ gọn nằm trên Stack!**
>   - **Khi đối tượng Stack sinh ra (Constructor):** nó nắm lấy tài nguyên trên Heap.
>   - **Khi đối tượng Stack rời phạm vi `{}` (Destructor):** destructor của nó tự động chạy lệnh giải phóng tài nguyên trên Heap!

```mermaid
flowchart LR
    subgraph Manual["❌ Quan ly tay (new / delete)"]
        M1["new tren Heap"] --> M2{"Nhanh if / return som?"}
        M2 -- "Co: thoat ngay!" --> M3["Quen delete -> RO RI RAM (Memory Leak)!"]
        M2 -- "Khong" --> M4["delete cuoi ham"]
    end

    subgraph RAII_Box["✅ Triet ly RAII (Vat boc tren Stack)"]
        R1["Khoi tao vat boc RAII tren Stack (nam giu Heap)"] --> R2{"Moi nga thoat khoi block { }"}
        R2 -- "Di het ham" --> R3["C++ TU DONG goi ~Destructor() -> Giai phong Heap 100%!"]
        R2 -- "return som / break / throw" --> R3
    end
```

Nhìn sơ đồ bên phải, anh sẽ thấy vì sao RAII là "bảo hiểm tuyệt đối": không cần nhớ viết lệnh dọn dẹp ở 5 nhánh `return` khác nhau, vì **dù thoát khỏi cặp ngoặc `{}` bằng cửa chính hay cửa thoát hiểm nào, CPU cũng bắt buộc phải bước qua trạm thu phí tự động mang tên Destructor**! *(Và tư duy RAII không chỉ dành cho RAM trên Heap: trong C++ thực chiến, đóng tệp tin tự động `std::ifstream`, nhả khóa đa luồng `std::lock_guard`, giải phóng âm thanh/kết cấu GPU đều vận hành bằng đúng cơ chế RAII này!)*

---

### 04. Bất Ngờ Thú Vị: Anh Đã Dùng RAII Suốt Từ Bài 012 Và Bài 017 Mà Chưa Gọi Tên!

Trước khi làm quen với `std::unique_ptr`, hãy nhìn lại hai người bạn cực thân mà anh đã dùng suốt mười mấy bài qua:
- **`std::string` (Bài 012):** Biến `std::string name{"Duplio-Long-Callsign-Over-15-Chars"};` trên Stack chỉ nặng `32 bytes`, nhưng bên dưới nó tự xin một dải nhớ trên Heap để chứa dòng chữ dài. Khi `name` ra khỏi `{}` (hoặc bị gán chữ mới), `~basic_string()` tự động giải phóng hoặc nới rộng vùng Heap đó — anh chưa từng phải gọi một chữ `delete` nào!
- **`std::vector<T>` (Bài 017 & 029):** Biến `std::vector<BioHealth> brood{};` trên Stack chỉ nặng `24 bytes`, tự xin mảng trên Heap khi `push_back`, tự dọn mảng cũ khi cấp phát lại, và khi `brood` ra khỏi `{}` thì `~vector()` tự gọi `~BioHealth()` cho từng phần tử rồi trả sạch mảng Heap về cho hệ điều hành!

`std::string` là vật bọc RAII cho **một chuỗi ký tự**. `std::vector<T>` là vật bọc RAII cho **một mảng động nhiều phần tử**.
Vậy khi ta cần một vật bọc RAII cho **ĐÚNG MỘT ĐỐI TƯỢNG ĐƠN LẺ (`1` cá thể `DuplioVessel`, `1` lõi Hạch Rễ, `1` vũ khí) sống trên Heap với một chủ sở hữu duy nhất** thì dùng gì?
Đó chính là **`std::unique_ptr<T>`** trong thư viện chuẩn `<memory>`!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> 1. Vì sao một đối tượng cục bộ trên Stack không cần ta viết lệnh thu hồi ở từng nhánh `if (...) return;`, trong khi vùng nhớ xin bằng `new` trần trụi lại bị rò rỉ ở nhánh `return` sớm?
> 2. Nêu tên 2 kiểu dữ liệu chuẩn STL mà anh đã dùng từ Phần 02–03 vốn chính là hiện thân của triết lý RAII.
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> 1. Vì chuẩn C++ đảm bảo mọi biến sống trên Stack đều được tự động gọi destructor ngay khi luồng chạy thoát khỏi phạm vi `{}` chứa nó (bất kể thoát ở dòng `return` nào). Còn biến con trỏ thô `T*` không có destructor dọn vùng nhớ đích — khi `T*` biến mất khỏi Stack, khối nhớ trên Heap trở thành mồ côi vĩnh viễn.
> 2. Chính là **`std::string`** và **`std::vector<T>`**!
> </details>

---

# CHẶNG 2 — PHẦN II. `std::unique_ptr` & `std::make_unique` Ở MỨC SỬ DỤNG CHUẨN C++20

### 05. Giải Phẫu `std::unique_ptr<T>` & `std::make_unique<T>` (`<memory>`)

Để sử dụng `std::unique_ptr`, anh chỉ cần `#include <memory>`. Cách khởi tạo chuẩn mực, sạch đẹp và an toàn duy nhất trong C++20 là đi cặp với hàm tạo **`std::make_unique<T>(các_đối_số_constructor...)`**:

```cpp
#include <memory>

// Tạo một cá thể BioHealth trên Heap và giao quyền sở hữu độc quyền cho biến guard trên Stack:
std::unique_ptr<BioHealth> guard{
    std::make_unique<BioHealth>("Duplio-DUP30", 80, 20)
};

// Hoặc dùng auto (Bài 018) để khỏi lặp lại tên kiểu BioHealth hai lần trên cùng một dòng:
auto vanguard{std::make_unique<BioHealth>("Duplio-Vanguard", 95, 30)};
```

Hãy soi kính hiển vi vào **3 đặc tính cơ học đắt giá** của `std::unique_ptr<BioHealth>`:

#### 1. Chi phí bộ nhớ bằng `0` so với con trỏ thô (*Zero-Overhead Abstraction*)

```text
Trên Stack (8 bytes)                           Trên Heap (48 bytes @ 0x5060_0100)
+-----------------------------------+          +---------------------------------------------+
| guard (std::unique_ptr<BioHealth>)| -------> | BioHealth: "Duplio-DUP30", 80/80 HP, 20 Sh  |
| [ rawPtr_ = 0x5060_0100 ] (8B)    |          +---------------------------------------------+
+-----------------------------------+
```

Với bộ hủy mặc định, `std::unique_ptr<T>` chỉ bọc đúng **một con trỏ `8 bytes` duy nhất** bên trong nó:
`sizeof(std::unique_ptr<BioHealth>) == sizeof(BioHealth*) == 8 bytes`!
Không có bảng phụ, không có bộ đếm ẩn, tốc độ truy cập `guard->CurrentHp()` sau khi biên dịch `-O2` tạo ra **mã máy giống hệt 100%** với con trỏ thô!

#### 2. Cưỡng chế "Chủ sở hữu duy nhất" ngay lúc biên dịch bằng `= delete`

Điều gì ngăn hai biến `unique_ptr` cùng chỉ vào `0x5060_0100` rồi lúc ra khỏi `{}` cả hai cùng xóa gây *Double Free*?
Bên trong định nghĩa của `std::unique_ptr` trong thư viện chuẩn, phép sao chép đã bị **cấm tuyệt đối** bằng từ khóa `= delete`:

```cpp
// Bên trong thư viện chuẩn <memory>:
unique_ptr(const unique_ptr&) = delete;            // CẤM sao chép khi khởi tạo!
unique_ptr& operator=(const unique_ptr&) = delete; // CẤM sao chép bằng dấu '='!
```

Nhờ vậy, nếu anh (hoặc AI) lỡ tay viết `auto copyGuard{guard};` hoặc truyền `guard` theo giá trị vào một hàm mà không chủ đích nhượng quyền sở hữu, trình biên dịch **chặn đứng ngay tại bàn phím** — không bao giờ để lọt lỗi *Double Free* xuống lúc chạy game!

#### 3. Vì sao luôn viết `std::make_unique<T>(...)` thay vì `std::unique_ptr<T>{new T{...}}`?

- **Triệt tiêu chữ `new` trần trụi:** Giữ đúng kỷ luật vàng C++20 *"Không `new` trần thì không bao giờ lo thiếu `delete`"*.
- **Ngắn gọn, không lặp tên kiểu** và đảm bảo an toàn tuyệt đối không rò rỉ bộ nhớ ngay cả trong các biểu thức gọi hàm phức tạp có ngoại lệ.

---

### 06. Bảng Cẩm Nang 6 Thao Tác Cốt Lõi Khi Sử Dụng `std::unique_ptr<T>`

Trong 99% công việc lập trình gameplay hằng ngày, anh chỉ cần nắm vững đúng **6 thao tác** dưới đây:

| STT | Mục đích sử dụng | Cú pháp chuẩn C++20 | Điều thực sự xảy ra trong bộ nhớ & Lưu ý sống còn |
| :-: | :--- | :--- | :--- |
| **1** | **Tạo con trỏ thông minh đang rỗng** *(chưa sở hữu ai)* | `std::unique_ptr<BioHealth> slot{};` *(hoặc `{nullptr}`)* | `slot` chiếm `8 bytes` trên Stack mang giá trị `nullptr`. Chưa xin một byte Heap nào! |
| **2** | **Tạo mới đối tượng trên Heap** | `auto slot{std::make_unique<BioHealth>("DUP", 80, 10)};` | Xin Heap, gọi constructor `BioHealth`, gắn địa chỉ vào `slot`. |
| **3** | **Kiểm tra có đang giữ đối tượng không** | `if (slot != nullptr)` *(hoặc `if (slot)`)* | Y hệt con trỏ Bài 028! **Bắt buộc kiểm tra khác `nullptr`** trước khi dùng `*slot` hay `slot->`! |
| **4** | **Truy cập đối tượng đang sở hữu** | `slot->ApplyDamage(15);` hoặc `const BioHealth& ref{*slot};` | Toán tử `->` và `*` hoạt động y hệt con trỏ thường. |
| **5** | **Chủ động giải phóng sớm hoặc thay đối tượng mới** | `slot.reset();` <br>hoặc<br> `slot = std::make_unique<BioHealth>(...);` | • `slot.reset()`: **Hủy ngay đối tượng trên Heap tại dòng này** và đưa `slot` về `nullptr`!<br>• Gán `slot = ...` mới: **Tự động hủy đối tượng cũ trước**, rồi mới nhận đối tượng mới (`0%` rò rỉ!). |
| **6** | **Cho bên ngoài mượn địa chỉ để đọc/tác động tạm** | `const BioHealth* view{slot.get()};` | `.get()` chỉ **đọc con số địa chỉ thô** bên trong `slot` (trả `nullptr` nếu `slot` đang rỗng). **`slot` VẪN LÀ CHỦ SỞ HỮU DUY NHẤT!** |

---

### 07. Giao Thức Phối Hợp Giữa Owner (`std::unique_ptr`) Và Borrower (`T*` / `T&`)

Một dấu hiệu rất hay gặp ở người mới làm quen `unique_ptr` là: thấy đối tượng được quản lý bằng `unique_ptr` liền sửa **mọi hàm trong chương trình** thành nhận tham số `std::unique_ptr<BioHealth>&` hoặc `const std::unique_ptr<BioHealth>&`!

**Đừng làm vậy!** Một hàm chỉ cần vẽ thanh máu lên HUD hay trừ `15` sát thương **không hề quan tâm** con `Duplio` đó đang sống trên Stack, nằm trong `std::vector`, hay nằm trong `std::unique_ptr` trên Heap!

Hãy giữ ranh giới **Owner vs Borrower** (Bài 029) trong sáng tuyệt đối qua chữ ký hàm:

```cpp
// 1. Hàm MƯỢN BẮT BUỘC CÓ MẶT (Borrower không thể rỗng -> nhận Reference Bài 021):
void BoostShieldOnMycelium(BioHealth& target) {
    target.RegenerateOnMycelium(20);
}

// 2. Hàm MƯỢN CÓ THỂ RỖNG (Borrower tùy chọn -> nhận Raw Pointer Bài 028):
void RenderTargetHud(const BioHealth* optionalTarget) {
    if (optionalTarget == nullptr) { return; }
    // ... đọc optionalTarget->CurrentHp()
}

// --- Cách Chủ sở hữu (unique_ptr) cho hai hàm trên mượn tài nguyên: ---
auto activeDup{std::make_unique<BioHealth>("DUP-30", 80, 15)};

if (activeDup != nullptr) {
    BoostShieldOnMycelium(*activeDup);    // Truyền *activeDup vào tham số BioHealth&
}
RenderTargetHud(activeDup.get());         // Truyền activeDup.get() vào tham số const BioHealth*
                                          // (kể cả khi activeDup == nullptr, .get() trả nullptr vẫn an toàn!)
```

> [!CAUTION]
> **Ba điều CẤM KỴ tuyệt đối khi cầm con trỏ mượn từ `owner.get()`:**
> 1. **Cấm gọi `delete` lên con trỏ lấy từ `.get()`!** (Chủ sở hữu `owner` sẽ tự xóa; anh xóa hộ là nổ *Double Free*!)
> 2. **Cấm nhét con trỏ từ `.get()` vào một `std::unique_ptr` thứ hai** (`std::unique_ptr<BioHealth> thief{owner.get()};` — tạo ra hai tờ sổ đỏ giả cho cùng một mảnh đất, chắc chắn nổ *Double Free* ở cuối scope!).
> 3. **Cấm giữ con trỏ từ `.get()` sống lâu hơn `owner` hoặc dùng tiếp sau khi `owner.reset()`!** (Định luật Vàng Bài 029 vẫn giữ nguyên hiệu lực 100%.)

---

### 08. Chuyển Giao Quyền Sở Hữu (*Ownership Transfer*): Hàm Factory & Bản Chất Thật Của `std::move`

`std::unique_ptr` cấm **sao chép** (*copy* — hai người cùng giữ sổ đỏ), nhưng hoàn toàn cho phép **sang tên chuyển nhượng** (*move / transfer ownership* — người A trao hẳn sổ đỏ cho người B, tay người A lập tức trắng trơn!).

Trong C++20, việc sang tên sổ đỏ diễn ra qua **hai con đường chính thống**:

#### Con đường 1 — Nhận quyền sở hữu từ hàm Factory (Tự động, không cần viết `std::move`)

Khi một hàm chế tạo (*Factory function*) tạo đối tượng mới và trả về kiểu `std::unique_ptr<DuplioVessel>`, quyền sở hữu bay thẳng về tay người gọi:

```cpp
std::unique_ptr<DuplioVessel> IncubateDuplioVessel(const std::string& callsign, int maxHp) {
    return std::make_unique<DuplioVessel>(callsign, maxHp, 15, 1);
}

// Người gọi chính thức trở thành Chủ sở hữu duy nhất:
auto myVessel{IncubateDuplioVessel("DUP-BornInHatchery", 90)};
```
Nhìn vào dòng chữ ký `std::unique_ptr<DuplioVessel> IncubateDuplioVessel(...)`, bất kỳ lập trình viên nào đọc header cũng hiểu ngay trong 1 giây: *"Hàm này đẻ ra một đối tượng mới trên Heap và trao toàn quyền sinh sát cho tôi!"* — xóa sạch sự mập mờ của con trỏ thô ở Mục 02.

#### Con đường 2 — Chuyển tay giữa hai biến đang sống bằng `std::move` (`<utility>`)

Khi biến `hatcherySlot` đang nắm một vật chủ và anh muốn bàn giao hẳn quyền sở hữu đó sang cho `activeAgent` (hoặc truyền vào hàm `controller.PossessVessel(...)` nhận `std::unique_ptr` theo giá trị), C++ bắt buộc anh phải đóng dấu xác nhận tường minh bằng **`std::move(...)`** (trong `#include <utility>`):

```cpp
#include <utility>

auto hatcherySlot{IncubateDuplioVessel("DUP-Relay", 85)};
// auto activeAgent{hatcherySlot};            // ❌ LỖI BIÊN DỊCH: Cấm sao chép!
auto activeAgent{std::move(hatcherySlot)};    // ✅ HỢP LỆ: Sang tên sổ đỏ sang activeAgent!
```

#### Sơ đồ bộ nhớ Trước và Sau `std::move` (Đập tan hiểu lầm về chữ "Move"!)

Rất nhiều người nghe chữ `move` (*di chuyển*) liền tưởng tượng CPU phải bê nguyên khối `DuplioVessel` trên Heap từ chỗ này sang chỗ khác. **Không hề!** Hãy nhìn chính xác những gì CPU làm trong vỏn vẹn 2 lệnh gán thanh ghi:

```text
TRƯỚC dòng activeAgent = std::move(hatcherySlot):
  Stack:  hatcherySlot [ 0x5060_0200 ] ─────────┐
          activeAgent  [   nullptr   ]          ▼
  Heap:                                   [ DuplioVessel "DUP-Relay" @ 0x5060_0200 ]

SAU dòng activeAgent = std::move(hatcherySlot):
  Stack:  hatcherySlot [   nullptr   ]   (Đã trao sổ đỏ -> tự động bị xóa về nullptr!)
          activeAgent  [ 0x5060_0200 ] ─────────┐
                                                ▼
  Heap:                                   [ DuplioVessel "DUP-Relay" @ 0x5060_0200 ]
                                          (ĐỨNG YÊN BẤT ĐỘNG TẠI 0x5060_0200 — 0 byte bị chép/dời!)
```

- **Nhanh như chớp:** Chỉ chép `8 bytes` địa chỉ từ `hatcherySlot` sang `activeAgent` rồi ghi `0` (`nullptr`) vào `hatcherySlot`!
- **Cảnh báo sau khi sang tên (*Use-after-move*):** Ngay sau dòng `std::move(hatcherySlot)`, biến `hatcherySlot` đã trở thành **`nullptr`**! Tuyệt đối không gọi `hatcherySlot->...` nữa (trừ khi anh kiểm tra `if (hatcherySlot != nullptr)` hoặc gán cho nó một đối tượng mới).

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Cho đoạn mã:
> ```cpp
> auto podA{std::make_unique<BioHealth>("DUP-A", 80, 10)};
> auto podB{std::make_unique<BioHealth>("DUP-B", 60, 0)};
> podA = std::move(podB); // Dòng X
> ```
> Ngay sau khi **Dòng X** chạy xong:
> 1. Đối tượng `"DUP-A"` trên Heap đang ở đâu (còn sống hay đã bị hủy)?
> 2. Giá trị của `podB` là gì, và `podA->OwnerTag()` trả về chuỗi nào?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> 1. **`"DUP-A"` ĐÃ BỊ HỦY VÀ GIẢI PHÓNG KHỎI HEAP NGAY TẠI DÒNG X!** Trước khi `podA` nhận quyền sở hữu `"DUP-B"`, toán tử gán move của `unique_ptr` tự động gọi destructor hủy tài nguyên cũ (`"DUP-A"`) mà `podA` đang giữ — đảm bảo `0%` rò rỉ bộ nhớ!
> 2. `podB` trở thành **`nullptr`**, còn `podA->OwnerTag()` trả về **`"DUP-B"`**.
> </details>

---

# CHẶNG 3 — PHẦN III. GHÉP `unique_ptr` VÀO KIẾN TRÚC GAME & PHẢN BIỆN `shared_ptr`

### 09. `std::vector<T>` vs `std::vector<std::unique_ptr<T>>`: Giải Mã Sự Ổn Định Địa Chỉ Trên Heap

Hãy đặt kiến thức Bài 029 cạnh Bài 030 để thấy một bức tranh kiến trúc cực kỳ sáng rõ. Khi buồng ấp `MyceliumHatchery` cần quản lý một danh sách nhiều cá thể `DuplioVessel`, ta có hai cách tổ chức bộ nhớ khác nhau:

```text
CÁCH 1 — std::vector<BioHealth> (Bài 017 & 029: Lưu trực tiếp giá trị liền khối)
  Stack: [ vector (24B) ] ──► Mảng Heap: [ BioHealth #0 (48B) | BioHealth #1 (48B) ]
  -> Khi push_back vượt capacity: CẢ MẢNG BioHealth bị dời sang địa chỉ mới -> mọi BioHealth* cũ bị TREO!

CÁCH 2 — std::vector<std::unique_ptr<DuplioVessel>> (Bài 030: Mảng các chủ quyền 8 bytes)
  Stack: [ vector (24B) ] ──► Mảng Heap các unique_ptr: [ unique_ptr #0 (8B) | unique_ptr #1 (8B) ]
                                                               │                    │
                                                               ▼                    ▼
                              Các đối tượng rời trên Heap: [ Vessel #0 @0x900 ]  [ Vessel #1 @0xA40 ]
  -> Khi push_back vượt capacity: Chỉ mảng các ô 8 bytes dời chỗ (move sổ đỏ sang mảng mới),
     còn bản thân Vessel #0 vẫn ĐỨNG YÊN tại @0x900 và Vessel #1 vẫn ĐỨNG YÊN tại @0xA40!
```

Nhìn sơ đồ hai tầng trên, anh nắm được ngay **khi nào chọn cách nào** như một kỹ sư thực thụ:
- **Ưu tiên mặc định `std::vector<T>`** khi dữ liệu gọn nhẹ, số lượng lớn và cần duyệt liên tục mỗi khung hình (các phần tử nằm sát vách nhau giúp bộ nhớ đệm *CPU Cache* đọc nhanh gấp nhiều lần; nếu cần đánh dấu mục tiêu xuyên nhiều nhịp thì dùng `SpawnId` của Bài 029!).
- **Chọn `std::vector<std::unique_ptr<T>>`** khi rơi vào một trong 3 bài toán sau:
  1. Đối tượng lớn, **cấm sao chép (`= delete`)**, và cần **rút hẳn quyền sở hữu một phần tử ra khỏi danh sách để bàn giao cho hệ thống khác** mà không tốn 1 byte sao chép (chính là hàm `MyceliumHatchery::DeployFrontPod()` trong Lab 02!).
  2. Cần **địa chỉ trên Heap của từng phần tử đứng yên tuyệt đối** dù danh sách vẫn `push_back` thêm phần tử mới (kiểm chứng ở Cảnh 4 Lab 01 và `CA-07` Lab 02!). *(Lưu ý trung thực: địa chỉ ổn định khi `push_back`, nhưng nếu anh gọi `erase`/`clear` xóa phần tử thứ `k` khỏi `vector`, thì `unique_ptr` thứ `k` bị hủy sẽ giải phóng luôn `Vessel #k` — con trỏ mượn tới `Vessel #k` tất nhiên vẫn hết hiệu lực vì bản thân sinh vật đó đã bị tiêu hủy!)*
  3. Danh sách chứa nhiều chủng loại lớp con đa hình thông qua con trỏ lớp cơ sở — bài toán trung tâm của **Bài 031** ngay sau đây!

---

### 10. Chỉ Ra Chính Xác "Ai Giải Phóng Tài Nguyên Và Vào Khoảnh Khắc Nào?"

Đề cương chốt tiêu chí đầu tiên để hoàn thành Bài 030: **"Chỉ ra ai giải phóng tài nguyên."**

Với `std::unique_ptr`, câu trả lời **không bao giờ mơ hồ**: người giải phóng tài nguyên **luôn luôn là biến (hoặc thành viên lớp) `std::unique_ptr` hiện đang nắm quyền sở hữu cuối cùng**, và thời điểm giải phóng chỉ rơi vào **đúng 1 trong 4 khoảnh khắc xác định** sau:

| Khoảnh khắc thu hồi | Đoạn code kích hoạt | Ai là người gọi hủy đối tượng trên Heap? |
| :--- | :--- | :--- |
| **1. Rời phạm vi `{}` của biến cục bộ** | Kết thúc block `}`, `return`, `break` | Destructor `~unique_ptr()` của biến cục bộ đó. |
| **2. Hủy đối tượng của lớp chứa** | `DevoukaActiveController` hoặc `MyceliumHatchery` rời phạm vi `{}` | Destructor tự sinh của lớp chứa gọi `~unique_ptr()` (hoặc `~vector()` gọi `~unique_ptr()` cho từng phần tử). |
| **3. Chủ động bấm nút thu hồi sớm** | `activeVessel_.reset();` hoặc `standbyPods_.clear();` / `erase(...)` | Chính câu lệnh `.reset()` / `.clear()` / `.erase()` giải phóng Heap **ngay tại dòng lệnh đó** trước khi chạy sang dòng kế tiếp! |
| **4. Gán đè chủ quyền mới** | `slot = IncubateDuplioVessel(...);` hoặc `slot = std::move(other);` | Toán tử `operator=` của `slot` giải phóng đối tượng cũ mà `slot` đang giữ **ngay tại dòng gán**, rồi mới nhận địa chỉ mới. |

*(Lưu ý đối chiếu: Khi gọi `auto nextOwner{std::move(slot)};`, quyền sở hữu chỉ đổi tay từ `slot` sang `nextOwner` — tại dòng đó nếu `nextOwner` là biến mới tinh thì **chưa có ai bị giải phóng cả**, trách nhiệm giải phóng nay thuộc về `nextOwner`!)*

---

### 11. Vì Sao KHÔNG Dùng `std::shared_ptr` Cho Mọi Quan Hệ?

Trong thư viện `<memory>`, ngoài `std::unique_ptr` còn có một loại con trỏ thông minh thứ hai tên là **`std::shared_ptr<T>`** (*con trỏ đồng sở hữu*). Khác với `unique_ptr`, `shared_ptr` cho phép sao chép thoải mái: bên dưới nó cấp phát thêm một khối đếm (*reference count*): có `3` biến `shared_ptr` cùng trỏ vào một `Duplio` thì bộ đếm bằng `3`; cứ một biến hủy thì bộ đếm giảm `1`, tới khi biến cuối cùng biến mất làm bộ đếm tụt về `0` thì `Duplio` mới được giải phóng.

Nghe qua, người mới (và rất nhiều đoạn code AI viết ẩu!) dễ nảy ra ý nghĩ lười biếng: *"Hay quá, cứ quăng `std::shared_ptr` cho mọi lớp, mọi tháp canh, mọi danh sách đi để khỏi phải suy nghĩ ai là Owner, ai là Borrower!"*

Đề cương Bài 030 cảnh báo đích danh sai lầm đó: **"Không dùng `shared_ptr` cho mọi quan hệ."** Dưới góc nhìn kỹ thuật làm game, lạm dụng `shared_ptr` gây ra **3 hậu quả nặng nề**:

1. **Đánh mất quyền kiểm soát thời điểm chết của thực thể (*Ghost / Zombie Entities*):**
   - Trong game, khi `Duplio` tử trận hoặc rút về Hạch Rễ, anh muốn nó **phải biến mất ngay ở cuối khung hình đó**. Nếu cả bảng HUD, hệ thống âm thanh lẫn 3 tháp canh `Invader` đều giữ `shared_ptr<Duplio>`, chỉ cần một hệ thống quên xóa biến `shared_ptr` của mình, xác con `Duplio` đó sẽ âm thầm sống dai dẳng trên Heap! Lúc đó, **không ai trong nhóm làm game trả lời được câu hỏi: "Ai là người thực sự giải phóng tài nguyên này và khi nào nó mới chết?"**
2. **Bẫy rò rỉ bộ nhớ vĩnh viễn do vòng tham chiếu (*Cyclic Reference Leak*):**
   - Nếu `MyceliumNode A` giữ `shared_ptr` trỏ tới `MyceliumNode B`, đồng thời `Node B` cũng giữ `shared_ptr` trỏ ngược lại `Node A`: ngay cả khi toàn bộ màn chơi kết thúc, bộ đếm của `A` vẫn bằng `1` (do `B` giữ) và bộ đếm của `B` vẫn bằng `1` (do `A` giữ) — không bao giờ về `0` → **rò rỉ RAM vĩnh viễn** dù không dùng một chữ `new` nào!
3. **Chi phí hiệu năng kép:**
   - Mỗi `std::shared_ptr` nặng **`16 bytes`** (gấp đôi `unique_ptr`), phải quản lý thêm một khối điều khiển (*control block*) trên Heap, và mỗi lần chép/hủy đều phải chạy lệnh cộng/trừ nguyên tử đồng bộ đa luồng (*atomic increment/decrement*) tốn chu kỳ CPU hơn hẳn con trỏ thường.

> [!IMPORTANT]
> **Kim chỉ nam Ownership của C++20 hiện đại:**
> Trong `95%+` các hệ thống gameplay, mỗi thực thể luôn có **một Chủ sở hữu rõ ràng duy nhất** (một biến cục bộ, một lớp quản lý, một `std::vector<T>`, hoặc một `std::unique_ptr<T>`), còn tất cả các hệ thống khác chỉ là **Người mượn không sở hữu** (`T*`, `const T*`, `T&`, `const T&`, hoặc mã `SpawnId`). Chỉ dùng `std::shared_ptr` cho `5%` tài nguyên hiếm hoi thật sự chia sẻ ngang quyền không thể xác định chủ đơn lẻ.

---

### 12. Kỷ Luật "Chưa Cần Tự Viết Smart Pointer" & Vẻ Đẹp Của Rule of Zero

Khi một lớp trong game của anh (như `DevoukaActiveController` hay `MyceliumHatchery` ở Lab 02) cần sở hữu tài nguyên động trên Heap, anh chỉ việc khai báo thành viên:

```cpp
class DevoukaActiveController {
    // ...
private:
    std::unique_ptr<DuplioVessel> activeVessel_{nullptr};
    int bankedTheiti_{0};
};
```

Nhờ `std::unique_ptr` đã lo trọn mọi phần việc khó nhằn ở tầng dưới:
- Anh **không cần tự viết class Smart Pointer riêng** (viết đúng một smart pointer hoàn chỉnh đòi hỏi xử lý move semantics, ép kiểu đa hình, custom deleter, ngoại lệ... rất phức tạp và không cần thiết vì `<memory>` đã được kiểm định hàng chục năm).
- Bản thân lớp `DevoukaActiveController` **không cần viết destructor `~DevoukaActiveController()`** — nó tiếp tục hưởng trọn **Rule of Zero** (Bài 026): khi `DevoukaActiveController` rời phạm vi, destructor do trình biên dịch tự sinh sẽ gọi thẳng `~unique_ptr()`, giải phóng `activeVessel_` sạch bóng không rò rỉ một bit nào!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Trong `class DevoukaActiveController` ở trên, nếu biến `DevoukaActiveController ctrl{};` đang điều khiển một `DuplioVessel` trên Heap rồi hàm `main` kết thúc mà người chơi **chưa gọi `ctrl.RecallAndRecycle()`**, vùng nhớ `DuplioVessel` trên Heap có bị rò rỉ không? Ai là người giải phóng nó?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> **Không rò rỉ một byte nào!** Khi `main` kết thúc, biến cục bộ `ctrl` trên Stack rời phạm vi → destructor tự sinh `~DevoukaActiveController()` chạy → tự động gọi destructor của thành viên `activeVessel_` (`~unique_ptr<DuplioVessel>()`) → tự động hủy và giải phóng `DuplioVessel` trên Heap! Đó chính là sức mạnh dây chuyền của RAII + Composition.
> </details>

---

# CHẶNG 4 — PHẦN IV. 4 BẪY THỰC TẾ TRÊN GCC 13.3 + LEAKSANITIZER & CẢI TỔ TỪ QUẢN LÝ TAY SANG RAII

*(Tất cả thông báo dưới đây đều được trích nguyên văn khi biên dịch và chạy thực tế trên GCC 13.3 x86-64 kèm `-fsanitize=address,undefined` và bộ dò rò rỉ `LeakSanitizer`.)*

### 13. Bẫy 1 — Rò Rỉ Bộ Nhớ Khi Quản Lý Tay Gặp `return` Sớm & Phép Cải Tổ RAII

Hãy xem bộ dò **LeakSanitizer** (tích hợp sẵn trong `-fsanitize=address` trên Linux) bắt quả tang một hàm quản lý tay `new`/`delete` bị thoát sớm như thế nào:

```cpp
// ❌ QUẢN LÝ TAY CŨ: Rò rỉ vùng nhớ Heap ngay ở nhánh thoát sớm!
int LeakyManualScout(int incomingHazard) {
    BioHealth* rawScout{new BioHealth{"DUP-Leaked", 80, 10}};
    if (incomingHazard > 100) {
        return -1; // Nhảy qua dòng delete bên dưới!
    }
    const int hp{rawScout->CurrentHp()};
    delete rawScout;
    return hp;
}
```

Khi gọi `LeakyManualScout(250)`, chương trình chạy xong rồi bị **LeakSanitizer** chặn lại ở giây cuối cùng với biên bản:

```text
ERROR: LeakSanitizer: detected memory leaks

Direct leak of 56 byte(s) in 1 object(s) allocated from:
    #0 in operator new(unsigned long)
    #1 in LeakyManualScout(int) verify_poa30_traps.cpp:18
    #2 in main verify_poa30_traps.cpp:27
```

**Phép cải tổ sang RAII chuẩn C++20 (Thực hành trọng tâm của Đề cương Bài 030):**
Thay cặp `new` / `delete` thủ công bằng `std::make_unique`:

```cpp
// ✅ CẢI TỔ RAII: 0 chữ new, 0 chữ delete, miễn nhiễm rò rỉ ở MỌI nhánh return!
int SafeRaiiScout(int incomingHazard) {
    auto scout{std::make_unique<BioHealth>("DUP-Safe", 80, 10)};
    if (incomingHazard > 100) {
        return -1; // ~unique_ptr() tự động giải phóng 56 bytes Heap ngay trước khi thoát hàm!
    }
    return scout->CurrentHp(); // Ở đây thoát hàm cũng tự động giải phóng 100%!
}
```

---

### 14. Bẫy 2 — Vô Tình Sao Chép `std::unique_ptr` (`error: use of deleted function`)

Khi anh (hoặc AI) cố chép một biến `std::unique_ptr` sang biến khác, hoặc truyền `unique_ptr` vào một hàm nhận theo giá trị mà quên `std::move`:

```cpp
auto owner{IncubateDuplioVessel("DUP-01", 80, 10, 1)};
auto illegalCopy{owner}; // ❌ LỖI BIÊN DỊCH!
```

GCC 13.3 lập tức chỉ thẳng vào dòng khai báo `= delete` trong thư viện chuẩn `<memory>`:

```text
error: use of deleted function 'std::unique_ptr<_Tp, _Dp>::unique_ptr(const std::unique_ptr<_Tp, _Dp>&)
       [with _Tp = DuplioVessel; _Dp = std::default_delete<DuplioVessel>]'
   10 |     auto illegalCopy{owner};
      |                           ^
/usr/include/c++/13/bits/unique_ptr.h:522:7: note: declared here
  522 |       unique_ptr(const unique_ptr&) = delete;
      |       ^~~~~~~~~~
```

**Cách xử lý đúng khi gặp thông báo này (Đừng vội vàng gõ bừa `std::move`!):**
Trước khi sửa, hãy dừng 3 giây hỏi đúng **ý đồ thiết kế**:
1. *"Mình chỉ muốn cho nơi kia **xem hoặc sửa tạm** đối tượng, còn `owner` vẫn tiếp tục giữ nó?"* → **KHÔNG dùng `std::move`!** Hãy lấy con trỏ mượn `const DuplioVessel* view{owner.get()};` hoặc tham chiếu `const DuplioVessel& ref{*owner};`!
2. *"Mình thật sự muốn **bàn giao đứt đoạn quyền làm chủ** cho biến mới và chấp nhận `owner` cũ trở thành `nullptr`?"* → Lúc đó mới viết `auto newOwner{std::move(owner)};`!

---

### 15. Bẫy 3 — Chạm Vào Biến Cũ Sau Khi Đã `std::move` (*Use-After-Move*)

Nếu anh đã đóng dấu `std::move(pod)` để trao quyền sở hữu đi nơi khác, mà vài dòng bên dưới lại quen tay gọi `pod->...`:

```cpp
auto pod{IncubateDuplioVessel("DUP-Moved", 80, 10, 1)};
auto active{std::move(pod)}; // pod đã về nullptr!

std::cout << pod->MutationTier() << "\n"; // ❌ Giải tham chiếu nullptr!
```

Báo cáo thực tế từ UBSan + ASan trên GCC 13.3:

```text
runtime error: member call on null pointer of type 'struct DuplioVessel'
hatchery_ownership.cpp:77:12: runtime error: member access within null pointer of type 'const struct DuplioVessel'
ERROR: AddressSanitizer: SEGV on unknown address 0x000000000038
Hint: address points to the zero page.
```

*(Nhìn lại con số quen thuộc từ Bài 028: `0x38` thập lục phân = `56 bytes`, chính là kích thước của thành viên đầu tiên `BioHealth health_` bên trong `DuplioVessel`! Vì `pod` đã thành `nullptr` (`0x0`), lệnh đọc `mutationTier_` đâm vào `0x0 + 0x38 = 0x38` trên trang không và nổ ngay lập tức!)*

**Kỷ luật phòng chống *Use-after-move*:** Hãy đặt dòng `std::move(pod)` ở **cuối cùng** của đoạn dùng `pod`, hoặc coi biến đã bị `std::move` là một chiếc hộp rỗng chỉ được phép kiểm tra `== nullptr` hoặc gán vật chủ mới vào.

---

### 16. Bẫy 4 — Bọc Con Trỏ Thô Từ `.get()` Vào Một `std::unique_ptr` Thứ Hai (*Double Free*)

Đây là tai nạn nặng nhất nếu ai đó phá vỡ giao ước *"Borrower không được tự xưng làm Owner"*:

```cpp
int main() {
    auto firstOwner{std::make_unique<BioHealth>("DUP-DoubleFree", 80, 0)};

    // ❌ THẢM HỌA: Lấy địa chỉ mượn từ .get() đem đúc thành tờ sổ đỏ thứ hai!
    std::unique_ptr<BioHealth> secondOwner{firstOwner.get()};
    return 0;
}
```

Hãy lần theo trật tự hủy **LIFO** (Bài 026) tại dấu `}` cuối `main`:
1. `secondOwner` khai báo sau nên hủy **trước**: `~unique_ptr()` của nó gọi `~BioHealth()` và **giải phóng khối `56 bytes` trên Heap**!
2. Ngay sau đó đến lượt `firstOwner` hủy: `firstOwner` không hề biết `secondOwner` đã xóa nhà của mình rồi, liền gọi `~BioHealth()` **lần thứ hai** lên chính vùng Heap vừa bị giải phóng!

AddressSanitizer tóm gọn ngay khoảnh khắc destructor thứ hai chạm vào chuỗi `ownerTag_` đã chết:

```text
ERROR: AddressSanitizer: heap-use-after-free on address 0x506000000020
READ of size 8 at 0x506000000020 thread T0
    #0 in std::basic_string<char>::_M_data() const
    ...
    #4 in BioHealth::~BioHealth()
    #5 in std::default_delete<BioHealth>::operator()(BioHealth*) const
    #6 in std::unique_ptr<BioHealth>::~unique_ptr()
    #7 in main verify_poa30_traps.cpp:46
```

**Quy tắc vàng chặn đứt Bẫy 4:** Một `std::unique_ptr` chỉ nên được tạo ra từ **`std::make_unique<T>(...)`** (hoặc nhận sang tên từ một `std::unique_ptr` khác qua Factory / `std::move`). **Không bao giờ** truyền một biến con trỏ thô `T*` có sẵn vào constructor của `std::unique_ptr`!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> 1. Vì sao khi viết `slot = IncubateDuplioVessel("DUP-New", 90, 20, 2);` trên một biến `slot` vốn đang giữ `"DUP-Old"`, LeakSanitizer xác nhận **`0 bytes` rò rỉ**, trong khi viết `rawPtr = new BioHealth{"DUP-New", 90, 20};` lại bị LeakSanitizer bắt lỗi rò rỉ?
> 2. Con trỏ trả về từ `slot.get()` được phép truyền vào tham số kiểu gì và **cấm** truyền vào constructor của lớp nào?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> 1. Vì toán tử `operator=` của `std::unique_ptr` tự động gọi bộ xóa giải phóng `"DUP-Old"` trên Heap ngay trong quá trình nhận chủ quyền `"DUP-New"`. Ngược lại, phép gán trên con trỏ thô `rawPtr` chỉ ghi đè `8 bytes` địa chỉ mới lên tờ giấy, bỏ rơi `"DUP-Old"` mồ côi trên Heap.
> 2. `slot.get()` chỉ được truyền vào nơi đóng vai **Borrower không sở hữu** (`T*` hoặc `const T*`), và **cấm tuyệt đối** truyền vào constructor của `std::unique_ptr<T>` (hoặc `std::shared_ptr<T>` / lệnh `delete`).
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB: 2 CHƯƠNG TRÌNH C++20 SẠCH `100%` DƯỚI DEBUG, RELEASE & LEAKSANITIZER

### 17. Lab 01 (1 File Độc Lập): Truy Vết `[HEAP-BORN]` / `[HEAP-FREE]`, `std::move` & Ổn Định Địa Chỉ Heap

Lab 01 gắn bộ đếm tham chiếu `liveCores` cùng log sinh/hủy trên Heap để anh kiểm chứng tận mắt 4 cơ chế cốt lõi của Bài 030:
1. `sizeof(std::unique_ptr<TracedSporeCore>) == sizeof(TracedSporeCore*) == 8 bytes`, và hàm có nhánh `return -1;` sớm vẫn tự giải phóng Heap đưa `liveCores` về `0`.
2. Người mượn `const TracedSporeCore*` lấy qua `.get()` đọc dữ liệu an toàn và khi rời scope **không** làm hủy lõi của Owner.
3. `std::move` đưa nguồn về `nullptr` nhưng giữ **địa chỉ Heap của đối tượng đứng yên 100%**; phép gán đè `fieldAgent = IncubateCore(...)` tạo lõi mới bên vế phải rồi lập tức giải phóng lõi cũ bên vế trái.
4. `std::vector<std::unique_ptr<TracedSporeCore>>` trải qua `8` đợt `push_back` liên tiếp nhưng con trỏ quan sát `pinnedObserver` tới phần tử `#0` **vẫn khớp địa chỉ `pods[0].get()` 100%** (khác hẳn `std::vector<T>` ở Bài 029!).

```cpp
// poa30_lab1_raii_unique_ptr_trace.cpp
// Lab 01 - Bai 030: Quan sat RAII, zero-overhead sizeof, std::make_unique,
// borrowing qua .get(), chuyen quyen so huu std::move, va on dinh dia chi trong vector<unique_ptr>.
#include <cstdint>
#include <iostream>
#include <memory>
#include <string>
#include <utility>
#include <vector>

class TracedSporeCore {
public:
    TracedSporeCore(const std::string& tag, int potency, int& liveCounter)
        : tag_{tag.empty() ? "CORE-00" : tag},
          potency_{(potency < 1) ? 1 : potency},
          liveCounter_{liveCounter} {
        ++liveCounter_;
        std::cout << "    [HEAP-BORN] '" << tag_ << "' (potency=" << potency_
                  << ", dang song=" << liveCounter_ << ")\n";
    }

    // Cam sao chep de moi loi sinh hoc la mot thuc the duy nhat
    TracedSporeCore(const TracedSporeCore&) = delete;
    TracedSporeCore& operator=(const TracedSporeCore&) = delete;

    ~TracedSporeCore() {
        --liveCounter_;
        std::cout << "    [HEAP-FREE] '" << tag_
                  << "' (con song=" << liveCounter_ << ")\n";
    }

    void BoostPotency(int delta) {
        if (delta > 0) {
            potency_ += delta;
        }
    }

    const std::string& Tag() const { return tag_; }
    int Potency() const { return potency_; }

private:
    std::string tag_{"CORE-00"};
    int potency_{10};
    int& liveCounter_;
};

// Ham Factory: tao doi tuong tren Heap va TRA QUYEN SO HUU ra ngoai
std::unique_ptr<TracedSporeCore> IncubateCore(
    const std::string& tag,
    int potency,
    int& liveCounter) {
    return std::make_unique<TracedSporeCore>(tag, potency, liveCounter);
}

// Ham co nhanh thoat som (early return): chung minh RAII tu don dep 100% khong can delete!
int SimulateEarlyAbortMission(bool abortImmediately, int& liveCounter) {
    auto tempCore{std::make_unique<TracedSporeCore>("CORE-EarlyAbort", 25, liveCounter)};
    if (abortImmediately) {
        std::cout << "  -> Nhanh return som kich hoat! Xem tempCore co tu giai phong khong:\n";
        return -1; // ~unique_ptr tu dong chay ngay tai day!
    }
    return tempCore->Potency();
}

// Ham MUON KHONG SO HUU (Borrower): nhan const T*, KHONG anh huong vong doi!
void InspectBorrowedCore(const TracedSporeCore* borrowed) {
    if (borrowed == nullptr) {
        std::cout << "  [BORROWER] Khong co loi nao de quan sat (nullptr)\n";
        return;
    }
    std::cout << "  [BORROWER] Dang quan sat '" << borrowed->Tag()
              << "' (potency=" << borrowed->Potency() << ")\n";
}

int main() {
    int liveCores{0};

    std::cout << "=== CANH 1: Kich thuoc Zero-Overhead & Tu don khi return som (RAII) ===\n";
    std::cout << "  sizeof(TracedSporeCore*)                 = "
              << sizeof(TracedSporeCore*) << " bytes\n";
    std::cout << "  sizeof(std::unique_ptr<TracedSporeCore>) = "
              << sizeof(std::unique_ptr<TracedSporeCore>) << " bytes (bang het con tro tho!)\n";
    static_assert(
        sizeof(std::unique_ptr<TracedSporeCore>) == sizeof(TracedSporeCore*),
        "default unique_ptr has zero size overhead");

    const int abortCode{SimulateEarlyAbortMission(true, liveCores)};
    std::cout << "  Sau khi ham return som (" << abortCode << "): liveCores = " << liveCores << "\n";

    std::cout << "\n=== CANH 2: Owner (unique_ptr) vs Borrower (.get() -> const T*) ===\n";
    {
        auto owner{IncubateCore("CORE-Alpha", 40, liveCores)};
        {
            const TracedSporeCore* radarView{owner.get()}; // Muon dia chi, KHONG chiem quyen!
            InspectBorrowedCore(radarView);
        } // radarView roi scope -> CORE-Alpha VAN SONG!
        std::cout << "  Borrower da roi scope, owner van giu '" << owner->Tag()
                  << "', liveCores = " << liveCores << "\n";
    } // owner roi scope -> CORE-Alpha tu dong HEAP-FREE!

    std::cout << "\n=== CANH 3: Chuyen quyen so huu (std::move) & Ghi de chu moi ===\n";
    {
        auto hatcherySlot{IncubateCore("CORE-MoveMe", 50, liveCores)};
        const std::uintptr_t addrBeforeMove{
            reinterpret_cast<std::uintptr_t>(hatcherySlot.get())};

        // Sang ten quyen so huu tu hatcherySlot sang fieldAgent:
        std::unique_ptr<TracedSporeCore> fieldAgent{std::move(hatcherySlot)};
        const std::uintptr_t addrAfterMove{
            reinterpret_cast<std::uintptr_t>(fieldAgent.get())};

        std::cout << "  Sau std::move: hatcherySlot == nullptr? "
                  << ((hatcherySlot == nullptr) ? "DUNG" : "SAI") << "\n";
        std::cout << "  Doi tuong tren Heap DUNG YEN tai cho cu? "
                  << ((addrBeforeMove == addrAfterMove) ? "DUNG (0 copy, 0 move object!)" : "SAI")
                  << "\n";

        fieldAgent->BoostPotency(15);
        std::cout << "  Ghi de fieldAgent bang loi moi (loi cu tu dong bi huy NGAY LAP TUC):\n";
        fieldAgent = IncubateCore("CORE-Replacement", 90, liveCores);
        std::cout << "  Dang cam trong tay: '" << fieldAgent->Tag()
                  << "', liveCores = " << liveCores << "\n";
    }

    std::cout << "\n=== CANH 4: std::vector<std::unique_ptr<T>> giu ON DINH dia chi Heap ===\n";
    {
        std::vector<std::unique_ptr<TracedSporeCore>> pods{};
        pods.push_back(IncubateCore("CORE-Pinned0", 100, liveCores));

        // Muon dia chi cua CORE-Pinned0 tren Heap TRUOC khi vector no rong:
        const TracedSporeCore* pinnedObserver{pods[0].get()};

        for (int i{1}; i <= 8; ++i) {
            pods.push_back(IncubateCore("CORE-Extra" + std::to_string(i), 10 * i, liveCores));
        }

        // Du vector da reallocation nhieu lan, dia chi Heap cua CORE-Pinned0 KHONG DOI!
        std::cout << "  Sau 8 lan push_back, pinnedObserver == pods[0].get()? "
                  << ((pinnedObserver == pods[0].get()) ? "DUNG" : "SAI")
                  << " -> doc an toan: '" << pinnedObserver->Tag()
                  << "' (" << pinnedObserver->Potency() << ")\n";
        std::cout << "  Sap ra khoi block vector (9 loi se tu dong giai phong theo thu tu):\n";
    }

    std::cout << "\n=== KET THUC MAIN: liveCores = " << liveCores
              << " (0 ro ri bo nho!) ===\n";
    return (liveCores == 0) ? 0 : 1;
}
```

---

### 18. Kết Quả Chạy Thực Tế Lab 01 (Khớp Nhau `100%` Trên Debug, Release & ASan/LeakSanitizer)

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -fsanitize=address,undefined -D_GLIBCXX_ASSERTIONS -g \
    poa30_lab1_raii_unique_ptr_trace.cpp -o lab1_san
./lab1_san
```

Kết quả chạy thật trên GCC 13.3 x86-64:

```text
=== CANH 1: Kich thuoc Zero-Overhead & Tu don khi return som (RAII) ===
  sizeof(TracedSporeCore*)                 = 8 bytes
  sizeof(std::unique_ptr<TracedSporeCore>) = 8 bytes (bang het con tro tho!)
    [HEAP-BORN] 'CORE-EarlyAbort' (potency=25, dang song=1)
  -> Nhanh return som kich hoat! Xem tempCore co tu giai phong khong:
    [HEAP-FREE] 'CORE-EarlyAbort' (con song=0)
  Sau khi ham return som (-1): liveCores = 0

=== CANH 2: Owner (unique_ptr) vs Borrower (.get() -> const T*) ===
    [HEAP-BORN] 'CORE-Alpha' (potency=40, dang song=1)
  [BORROWER] Dang quan sat 'CORE-Alpha' (potency=40)
  Borrower da roi scope, owner van giu 'CORE-Alpha', liveCores = 1
    [HEAP-FREE] 'CORE-Alpha' (con song=0)

=== CANH 3: Chuyen quyen so huu (std::move) & Ghi de chu moi ===
    [HEAP-BORN] 'CORE-MoveMe' (potency=50, dang song=1)
  Sau std::move: hatcherySlot == nullptr? DUNG
  Doi tuong tren Heap DUNG YEN tai cho cu? DUNG (0 copy, 0 move object!)
  Ghi de fieldAgent bang loi moi (loi cu tu dong bi huy NGAY LAP TUC):
    [HEAP-BORN] 'CORE-Replacement' (potency=90, dang song=2)
    [HEAP-FREE] 'CORE-MoveMe' (con song=1)
  Dang cam trong tay: 'CORE-Replacement', liveCores = 1
    [HEAP-FREE] 'CORE-Replacement' (con song=0)

=== CANH 4: std::vector<std::unique_ptr<T>> giu ON DINH dia chi Heap ===
    [HEAP-BORN] 'CORE-Pinned0' (potency=100, dang song=1)
    [HEAP-BORN] 'CORE-Extra1' (potency=10, dang song=2)
    [HEAP-BORN] 'CORE-Extra2' (potency=20, dang song=3)
    [HEAP-BORN] 'CORE-Extra3' (potency=30, dang song=4)
    [HEAP-BORN] 'CORE-Extra4' (potency=40, dang song=5)
    [HEAP-BORN] 'CORE-Extra5' (potency=50, dang song=6)
    [HEAP-BORN] 'CORE-Extra6' (potency=60, dang song=7)
    [HEAP-BORN] 'CORE-Extra7' (potency=70, dang song=8)
    [HEAP-BORN] 'CORE-Extra8' (potency=80, dang song=9)
  Sau 8 lan push_back, pinnedObserver == pods[0].get()? DUNG -> doc an toan: 'CORE-Pinned0' (100)
  Sap ra khoi block vector (9 loi se tu dong giai phong theo thu tu):
    [HEAP-FREE] 'CORE-Pinned0' (con song=8)
    [HEAP-FREE] 'CORE-Extra1' (con song=7)
    [HEAP-FREE] 'CORE-Extra2' (con song=6)
    [HEAP-FREE] 'CORE-Extra3' (con song=5)
    [HEAP-FREE] 'CORE-Extra4' (con song=4)
    [HEAP-FREE] 'CORE-Extra5' (con song=3)
    [HEAP-FREE] 'CORE-Extra6' (con song=2)
    [HEAP-FREE] 'CORE-Extra7' (con song=1)
    [HEAP-FREE] 'CORE-Extra8' (con song=0)

=== KET THUC MAIN: liveCores = 0 (0 ro ri bo nho!) ===
```

*(Chi tiết thú vị đáng soi ở Cảnh 3: Tại dòng `fieldAgent = IncubateCore("CORE-Replacement", ...)`, C++ tính vế phải tạo `'CORE-Replacement'` thành công xong xuôi rồi mới bước vào `operator=` giải phóng `'CORE-MoveMe'`, nên `liveCores` thoáng nhích lên `2` rồi tụt ngay về `1` trong cùng một dòng lệnh — đảm bảo nếu việc tạo đối tượng mới thất bại thì đối tượng cũ không bị mất oan!)*

---

### 19. Lab 02 (Project `5` File): Hệ Sinh Thái Chủ Quyền `MyceliumHatchery` → `DevoukaActiveController` + `16` Ca Kiểm Thử Tự Động

Lab 02 mô hình hóa trọn vẹn dây chuyền ấp và điều khiển vật chủ `Duplio` của *Prototype of Devourer* chỉ bằng `std::unique_ptr` và `std::make_unique` (`0` chữ `new`/`delete`!):
- **`bio_health.h` / `bio_health.cpp`:** Tái sử dụng nguyên văn lần thứ 5 liên tiếp từ Bài 026!
- **`DuplioVessel` (`hatchery_ownership.h`/`.cpp`):** Vật chủ cấm sao chép (`= delete`), ghép `BioHealth`, bậc đột biến `mutationTier_` và túi `carriedTheiti_`.
- **`MyceliumHatchery`:** Buồng ấp sở hữu hàng đợi vật chủ qua `std::vector<std::unique_ptr<DuplioVessel>>` — giữ ổn định địa chỉ Heap khi ấp thêm quân và bàn giao chủ quyền vật chủ đầu hàng qua `DeployFrontPod()`.
- **`DevoukaActiveController`:** Chủ sở hữu độc quyền của vật chủ đang xuất kích (`std::unique_ptr<DuplioVessel> activeVessel_{nullptr}`), tự động `.reset()` thu hồi ngay lập tức khi vật chủ rút về Hạch Rễ (`RecallAndRecycle`) hoặc tử trận giữa bóng tối (`EndureHazard`), đồng thời cho bên ngoài mượn quan sát qua `.get()`.

#### Tệp 1/5: `bio_health.h` *(Tái sử dụng nguyên vẹn từ Bài 026–029)*
```cpp
#pragma once

#include <string>

struct DamageReport {
    bool accepted{false};
    int shieldAbsorbed{0};
    int hpLost{0};
    bool becameFatal{false};
};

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

#### Tệp 2/5: `bio_health.cpp` *(Tái sử dụng nguyên vẹn từ Bài 026–029)*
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

#### Tệp 3/5: `hatchery_ownership.h`
```cpp
#pragma once

#include <memory>
#include <string>
#include <vector>

#include "bio_health.h"

// Ca the vat chu Duplio duoc ap tren Heap:
// - Cam sao chep (= delete) de khong bao gio nhan ban nham sinh vat hoac gay double-count.
// - Ho tro tuy chon dem so ca the dang song (liveCounter != nullptr) de kiem chung RAII chinh xac!
class DuplioVessel {
public:
    DuplioVessel(
        const std::string& callsign,
        int maxHp,
        int maxShield,
        int mutationTier);

    DuplioVessel(
        const std::string& callsign,
        int maxHp,
        int maxShield,
        int mutationTier,
        int* optionalLiveCounter);

    DuplioVessel(const DuplioVessel&) = delete;
    DuplioVessel& operator=(const DuplioVessel&) = delete;

    ~DuplioVessel();

    DamageReport TakeDamage(int rawDamage);
    int Heal(int amount);
    bool GatherTheiti(int shardCount);
    int ExtractAllTheiti();

    const BioHealth& Health() const;
    int MutationTier() const;
    int CarriedTheiti() const;

private:
    void AssertInvariant() const;

    BioHealth health_;
    int mutationTier_{1};
    int carriedTheiti_{0};
    int* liveCounter_{nullptr};
};

// Ham Factory chuan C++20: chu ky ham tu tuyen bo RO RANG "nguoi goi nhan quyen so huu duy nhat"!
std::unique_ptr<DuplioVessel> IncubateDuplioVessel(
    const std::string& callsign,
    int maxHp,
    int maxShield,
    int mutationTier,
    int* optionalLiveCounter = nullptr);

// Buong ap tai Hach Re MyceliumNode:
// So huu danh sach vat chu du bi bang std::vector<std::unique_ptr<DuplioVessel>>
// -> dia chi Heap cua tung DuplioVessel KHONG DOI khi vector no rong,
//    va co the CHUYEN GIAO quyen so huu ca the ra ngoai qua DeployFrontPod()!
class MyceliumHatchery {
public:
    MyceliumHatchery() = default;

    // Ap 1 vat chu moi vao cuoi hang doi; tra con tro chi doc (muon tam) toi vat chu vua ap
    const DuplioVessel* IncubateInPod(
        const std::string& callsign,
        int maxHp,
        int maxShield,
        int mutationTier,
        int* optionalLiveCounter = nullptr);

    // Chuyen giao quyen so huu vat chu dau hang cho ben ngoai (tra nullptr neu buong ap rong)
    std::unique_ptr<DuplioVessel> DeployFrontPod();

    // Huy toan bo vat chu du bi ngay lap tuc
    void FlushAllPods();

    int PodCount() const;
    const DuplioVessel* PeekPodAt(int index) const;

private:
    std::vector<std::unique_ptr<DuplioVessel>> standbyPods_{};
};

// Bo dieu khien y thuc Devouka:
// - So huu DOC QUYEN (std::unique_ptr<DuplioVessel>) dung 1 vat chu dang xuat kich (hoac nullptr).
// - Khi vat chu rut lui (RecallAndRecycle) hoac tu tran (EndureHazard -> 0 HP),
//   tu dong thu hoi/giai phong tai nguyen ngay lap tuc bang .reset()!
class DevoukaActiveController {
public:
    DevoukaActiveController() = default;

    // Nhan chuyen giao quyen so huu vat chu moi (chi nhan khi chua giu vat chu nao,
    // incomingVessel != nullptr va incomingVessel con song!)
    bool PossessVessel(std::unique_ptr<DuplioVessel> incomingVessel);

    // Rut vat chu ve Hach Re: cat toan bo Theiti vao ket va .reset() giai phong vat chu ngay!
    int RecallAndRecycle();

    // Nhat Theiti ngoai bong toi
    bool ScavengeTheiti(int shardCount);

    // Chiu sat thuong: neu vat chu guc (0 HP), danh roi Theiti dang mang va .reset() giai phong xac!
    DamageReport EndureHazard(int rawDamage);

    // --- Cho ben ngoai MUON KHONG SO HUU qua .get() ---
    bool HasActiveVessel() const;
    const DuplioVessel* ObserveActiveVessel() const;
    DuplioVessel* BorrowActiveVessel();
    int BankedTheiti() const;

private:
    std::unique_ptr<DuplioVessel> activeVessel_{nullptr};
    int bankedTheiti_{0};
};
```

#### Tệp 4/5: `hatchery_ownership.cpp`
```cpp
#include "hatchery_ownership.h"

#include <cassert>
#include <utility>

namespace {

int SanitizeTier(int mutationTier) {
    return (mutationTier < 1) ? 1 : mutationTier;
}

}  // namespace

DuplioVessel::DuplioVessel(
    const std::string& callsign,
    int maxHp,
    int maxShield,
    int mutationTier)
    : DuplioVessel{callsign, maxHp, maxShield, mutationTier, nullptr} {
}

DuplioVessel::DuplioVessel(
    const std::string& callsign,
    int maxHp,
    int maxShield,
    int mutationTier,
    int* optionalLiveCounter)
    : health_{callsign.empty() ? std::string{"DUP-Vessel"} : callsign, maxHp, maxShield},
      mutationTier_{SanitizeTier(mutationTier)},
      carriedTheiti_{0},
      liveCounter_{optionalLiveCounter} {
    if (liveCounter_ != nullptr) {
        ++(*liveCounter_);
    }
    AssertInvariant();
}

DuplioVessel::~DuplioVessel() {
    if (liveCounter_ != nullptr) {
        --(*liveCounter_);
    }
}

DamageReport DuplioVessel::TakeDamage(int rawDamage) {
    const DamageReport rep{health_.ApplyDamage(rawDamage)};
    AssertInvariant();
    return rep;
}

int DuplioVessel::Heal(int amount) {
    const int restored{health_.RegenerateOnMycelium(amount)};
    AssertInvariant();
    return restored;
}

bool DuplioVessel::GatherTheiti(int shardCount) {
    if (shardCount <= 0 || !health_.IsAlive()) {
        return false;
    }
    carriedTheiti_ += shardCount;
    AssertInvariant();
    return true;
}

int DuplioVessel::ExtractAllTheiti() {
    const int extracted{carriedTheiti_};
    carriedTheiti_ = 0;
    AssertInvariant();
    return extracted;
}

const BioHealth& DuplioVessel::Health() const {
    return health_;
}

int DuplioVessel::MutationTier() const {
    return mutationTier_;
}

int DuplioVessel::CarriedTheiti() const {
    return carriedTheiti_;
}

void DuplioVessel::AssertInvariant() const {
    assert(mutationTier_ >= 1 && "Invariant broken: mutationTier_ < 1");
    assert(carriedTheiti_ >= 0 && "Invariant broken: negative carriedTheiti_");
}

std::unique_ptr<DuplioVessel> IncubateDuplioVessel(
    const std::string& callsign,
    int maxHp,
    int maxShield,
    int mutationTier,
    int* optionalLiveCounter) {
    return std::make_unique<DuplioVessel>(
        callsign,
        maxHp,
        maxShield,
        mutationTier,
        optionalLiveCounter);
}

const DuplioVessel* MyceliumHatchery::IncubateInPod(
    const std::string& callsign,
    int maxHp,
    int maxShield,
    int mutationTier,
    int* optionalLiveCounter) {
    auto pod{IncubateDuplioVessel(
        callsign,
        maxHp,
        maxShield,
        mutationTier,
        optionalLiveCounter)};
    const DuplioVessel* rawView{pod.get()};
    standbyPods_.push_back(std::move(pod));
    return rawView;
}

std::unique_ptr<DuplioVessel> MyceliumHatchery::DeployFrontPod() {
    if (standbyPods_.empty()) {
        return nullptr;
    }
    // Lay quyen so huu phan tu dau tien ra truoc khi xoa khe vector (khi xoa khe chi xoa nullptr!)
    std::unique_ptr<DuplioVessel> deployed{std::move(standbyPods_.front())};
    standbyPods_.erase(standbyPods_.begin());
    return deployed;
}

void MyceliumHatchery::FlushAllPods() {
    standbyPods_.clear();
}

int MyceliumHatchery::PodCount() const {
    return static_cast<int>(standbyPods_.size());
}

const DuplioVessel* MyceliumHatchery::PeekPodAt(int index) const {
    if (index < 0 || index >= PodCount()) {
        return nullptr;
    }
    return standbyPods_[static_cast<std::size_t>(index)].get();
}

bool DevoukaActiveController::PossessVessel(
    std::unique_ptr<DuplioVessel> incomingVessel) {
    if (activeVessel_ != nullptr) {
        return false; // Dang dieu khien 1 vat chu -> tu choi! (incomingVessel tu huy khi ham ket thuc)
    }
    if (incomingVessel == nullptr || !incomingVessel->Health().IsAlive()) {
        return false;
    }
    activeVessel_ = std::move(incomingVessel);
    return true;
}

int DevoukaActiveController::RecallAndRecycle() {
    if (activeVessel_ == nullptr) {
        return 0;
    }
    const int harvested{activeVessel_->ExtractAllTheiti()};
    bankedTheiti_ += harvested;

    // Giai phong vat chu tren Heap NGAY LAP TUC va dua activeVessel_ ve nullptr!
    activeVessel_.reset();
    return harvested;
}

bool DevoukaActiveController::ScavengeTheiti(int shardCount) {
    if (activeVessel_ == nullptr) {
        return false;
    }
    return activeVessel_->GatherTheiti(shardCount);
}

DamageReport DevoukaActiveController::EndureHazard(int rawDamage) {
    if (activeVessel_ == nullptr) {
        return DamageReport{false, 0, 0, false};
    }

    const DamageReport rep{activeVessel_->TakeDamage(rawDamage)};
    if (!activeVessel_->Health().IsAlive()) {
        // Tu tran ngoai bong toi: mat Theiti mang tren nguoi va giai phong xac vat chu ngay!
        activeVessel_.reset();
    }
    return rep;
}

bool DevoukaActiveController::HasActiveVessel() const {
    return activeVessel_ != nullptr;
}

const DuplioVessel* DevoukaActiveController::ObserveActiveVessel() const {
    return activeVessel_.get();
}

DuplioVessel* DevoukaActiveController::BorrowActiveVessel() {
    return activeVessel_.get();
}

int DevoukaActiveController::BankedTheiti() const {
    return bankedTheiti_;
}
```

#### Tệp 5/5: `raii_test_suite.cpp`
```cpp
#include "bio_health.h"
#include "hatchery_ownership.h"

#include <cstdint>
#include <iostream>
#include <memory>
#include <string>
#include <utility>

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
    std::cout << "=== POA30 LAB 02: BO KIEM THU 16 CA RAII, UNIQUE_PTR & OWNERSHIP ===\n";
    TestSummary summary{};
    int liveVessels{0};

    // CA-01: unique_ptr mac dinh khoi tao {} bang nullptr va sizeof bang con tro tho
    {
        const std::unique_ptr<DuplioVessel> emptySlot{};
        VerifyCase(
            summary,
            "CA-01",
            "unique_ptr{} mac dinh == nullptr, sizeof(unique_ptr) == sizeof(DuplioVessel*)",
            emptySlot == nullptr
                && !static_cast<bool>(emptySlot)
                && sizeof(emptySlot) == sizeof(DuplioVessel*)
                && liveVessels == 0);
    }

    // CA-02: RAII tu dong giai phong ngay tai dau '}' khi unique_ptr roi scope
    {
        int liveInside{0};
        {
            auto guard{IncubateDuplioVessel("DUP-Scoped", 70, 10, 1, &liveVessels)};
            liveInside = liveVessels;
        } // ~unique_ptr tu dong huy DuplioVessel tai day!
        VerifyCase(
            summary,
            "CA-02",
            "make_unique tang liveVessels=1 trong scope va tu giam ve 0 ngay tai '}'",
            liveInside == 1 && liveVessels == 0);
    }

    // CA-03: .reset() chu dong giai phong tai nguyen TRUOC khi het scope va dua ve nullptr
    {
        auto guard{IncubateDuplioVessel("DUP-Reset", 60, 0, 1, &liveVessels)};
        const bool wasAlive{liveVessels == 1 && guard != nullptr};
        guard.reset();
        VerifyCase(
            summary,
            "CA-03",
            "guard.reset() huy doi tuong ngay lap tuc (liveVessels=0) va dua guard==nullptr",
            wasAlive && liveVessels == 0 && guard == nullptr);
    }

    // CA-04: Ghi de unique_ptr bang doi tuong moi tu dong giai phong doi tuong cu (0 leak!)
    {
        auto slot{IncubateDuplioVessel("DUP-Old", 50, 0, 1, &liveVessels)};
        slot = IncubateDuplioVessel("DUP-New", 90, 20, 2, &liveVessels);
        const bool onlyOneLive{
            liveVessels == 1
            && slot != nullptr
            && slot->Health().OwnerTag() == "DUP-New"
            && slot->MutationTier() == 2};
        slot.reset();
        VerifyCase(
            summary,
            "CA-04",
            "Gan slot = make_unique moi tu huy vat chu cu truoc, giu liveVessels == 1",
            onlyOneLive && liveVessels == 0);
    }

    // CA-05: std::move chuyen quyen so huu ma KHONG sao chep hay di chuyen doi tuong tren Heap
    {
        auto podSlot{IncubateDuplioVessel("DUP-Mover", 80, 15, 2, &liveVessels)};
        const std::uintptr_t originalHeapAddr{
            reinterpret_cast<std::uintptr_t>(podSlot.get())};

        std::unique_ptr<DuplioVessel> activeSlot{std::move(podSlot)};
        const std::uintptr_t movedHeapAddr{
            reinterpret_cast<std::uintptr_t>(activeSlot.get())};

        VerifyCase(
            summary,
            "CA-05",
            "std::move dua nguon ve nullptr, giu nguyen dia chi Heap va liveVessels == 1",
            podSlot == nullptr
                && activeSlot != nullptr
                && originalHeapAddr == movedHeapAddr
                && liveVessels == 1);
    }

    // CA-06: Borrower qua .get() doc/sua doi tuong nhung khi Borrower huy KHONG giai phong Heap
    {
        auto owner{IncubateDuplioVessel("DUP-Host", 80, 0, 1, &liveVessels)};
        {
            DuplioVessel* borrower{owner.get()};
            if (borrower != nullptr) {
                borrower->TakeDamage(25); // 80 -> 55 HP
            }
        } // borrower (con tro tho) ket thuc scope!
        VerifyCase(
            summary,
            "CA-06",
            "Borrower (.get()) sua HP 80->55 va khi roi scope KHONG huy vat chu cua Owner",
            liveVessels == 1 && owner != nullptr && owner->Health().CurrentHp() == 55);
    }

    // CA-07: MyceliumHatchery giu ON DINH dia chi Heap cua Pod #0 qua 20 lan push_back!
    {
        MyceliumHatchery hatchery{};
        const DuplioVessel* pinnedFirst{
            hatchery.IncubateInPod("DUP-PinnedFirst", 85, 10, 1, &liveVessels)};

        for (int i{1}; i <= 20; ++i) {
            hatchery.IncubateInPod("DUP-Batch-" + std::to_string(i), 60, 0, 1, &liveVessels);
        }

        VerifyCase(
            summary,
            "CA-07",
            "Sau 20 lan IncubateInPod (vector reallocate), dia chi Heap Pod #0 van KHONG DOI",
            liveVessels == 21
                && hatchery.PodCount() == 21
                && pinnedFirst == hatchery.PeekPodAt(0)
                && pinnedFirst->Health().OwnerTag() == "DUP-PinnedFirst");
    } // Ca 21 vat chu tu dong duoc ~MyceliumHatchery() giai phong ve 0!

    // CA-08: Kiem tra sau khi MyceliumHatchery (21 pods) roi scope: liveVessels == 0!
    {
        VerifyCase(
            summary,
            "CA-08",
            "MyceliumHatchery roi scope tu dong giai phong tron ven 21 vat chu (liveVessels=0)",
            liveVessels == 0);
    }

    // CA-09: Kiem bien PeekPodAt va DeployFrontPod tren MyceliumHatchery rong
    {
        MyceliumHatchery emptyHatchery{};
        auto deployed{emptyHatchery.DeployFrontPod()};
        VerifyCase(
            summary,
            "CA-09",
            "Hatchery rong: PeekPodAt(-1), PeekPodAt(0) va DeployFrontPod() deu tra nullptr",
            emptyHatchery.PeekPodAt(-1) == nullptr
                && emptyHatchery.PeekPodAt(0) == nullptr
                && deployed == nullptr);
    }

    // CA-10: Chuyen giao day chuyen: Hatchery -> DeployFrontPod -> DevoukaActiveController
    {
        MyceliumHatchery hatchery{};
        const DuplioVessel* bornAddr{
            hatchery.IncubateInPod("DUP-Vanguard", 90, 20, 3, &liveVessels)};
        hatchery.IncubateInPod("DUP-Reserve", 70, 0, 1, &liveVessels);

        DevoukaActiveController controller{};
        auto transitPod{hatchery.DeployFrontPod()};
        const bool possessed{controller.PossessVessel(std::move(transitPod))};

        VerifyCase(
            summary,
            "CA-10",
            "Chuyen chu Hatchery -> transitPod -> Controller: 0 copy, cung dia chi Heap",
            possessed
                && transitPod == nullptr
                && hatchery.PodCount() == 1
                && controller.ObserveActiveVessel() == bornAddr
                && liveVessels == 2);
    }

    // CA-11: Controller dang rong (nullptr) xu ly an toan moi hanh dong ma khong crash
    {
        DevoukaActiveController idleController{};
        const bool scavenged{idleController.ScavengeTheiti(3)};
        const DamageReport hit{idleController.EndureHazard(40)};
        const int recalled{idleController.RecallAndRecycle()};
        VerifyCase(
            summary,
            "CA-11",
            "Controller chua co vat chu (nullptr): Scavenge, EndureHazard, Recall an toan",
            !idleController.HasActiveVessel()
                && idleController.ObserveActiveVessel() == nullptr
                && !scavenged
                && !hit.accepted
                && recalled == 0);
    }

    // CA-12: RecallAndRecycle thu hoi Theiti vao ket va .reset() giai phong vat chu ngay lap tuc
    {
        DevoukaActiveController controller{};
        controller.PossessVessel(IncubateDuplioVessel("DUP-Harvester", 75, 0, 1, &liveVessels));
        controller.ScavengeTheiti(4);
        const int liveBeforeRecall{liveVessels};
        const int harvested{controller.RecallAndRecycle()};
        VerifyCase(
            summary,
            "CA-12",
            "RecallAndRecycle cat +4 Theiti vao ket va giai phong vat chu ngay (live 1->0)",
            liveBeforeRecall == 1
                && harvested == 4
                && controller.BankedTheiti() == 4
                && !controller.HasActiveVessel()
                && liveVessels == 0);
    }

    // CA-13: EndureHazard gay tu tran (0 HP) -> danh roi Theiti va .reset() giai phong xac ngay!
    {
        DevoukaActiveController controller{};
        controller.PossessVessel(IncubateDuplioVessel("DUP-Martyr", 40, 10, 1, &liveVessels));
        controller.ScavengeTheiti(5);
        const DamageReport fatalHit{controller.EndureHazard(60)}; // 10 shield + 40 HP -> 0 HP!
        VerifyCase(
            summary,
            "CA-13",
            "Vat chu tu tran ngoai bong toi: BankedTheiti van = 0 va xac duoc giai phong ngay",
            fatalHit.becameFatal
                && !controller.HasActiveVessel()
                && controller.BankedTheiti() == 0
                && liveVessels == 0);
    }

    // CA-14: Tu choi PossessVessel khi dang dieu khien vat chu khac -> vat chu bi tu choi tu huy sach!
    {
        DevoukaActiveController controller{};
        controller.PossessVessel(IncubateDuplioVessel("DUP-Current", 80, 0, 1, &liveVessels));
        const bool secondTry{controller.PossessVessel(
            IncubateDuplioVessel("DUP-Rejected", 80, 0, 1, &liveVessels))};
        VerifyCase(
            summary,
            "CA-14",
            "Tu choi PossessVessel khi dang ban: vat chu bi tu choi tu huy ngay (liveVessels=1)",
            !secondTry
                && liveVessels == 1
                && controller.ObserveActiveVessel()->Health().OwnerTag() == "DUP-Current");
    }

    // CA-15: Vong lap Reverse Campaign: Vat chu #1 tu tran, nhap ngay Vat chu #2 tu Hatchery rut ve!
    {
        MyceliumHatchery hatchery{};
        hatchery.IncubateInPod("DUP-Gen1", 30, 0, 1, &liveVessels);
        hatchery.IncubateInPod("DUP-Gen2", 90, 25, 2, &liveVessels);

        DevoukaActiveController controller{};
        controller.PossessVessel(hatchery.DeployFrontPod()); // Gen1
        controller.ScavengeTheiti(2);
        controller.EndureHazard(50); // Gen1 tu tran -> reset!

        controller.PossessVessel(hatchery.DeployFrontPod()); // tiep tuc nhap Gen2!
        controller.ScavengeTheiti(6);
        controller.EndureHazard(30); // 25 shield + 5 HP -> Gen2 con 85 HP!
        controller.RecallAndRecycle(); // nop +6 Theiti va giai phong Gen2!

        VerifyCase(
            summary,
            "CA-15",
            "Gen1 tu tran -> nhap Gen2 tu Hatchery -> rut ve nop +6 Theiti, liveVessels == 0",
            hatchery.PodCount() == 0
                && controller.BankedTheiti() == 6
                && !controller.HasActiveVessel()
                && liveVessels == 0);
    }

    // CA-16: FlushAllPods don sach buong ap ngay lap tuc truoc khi het scope
    {
        MyceliumHatchery hatchery{};
        hatchery.IncubateInPod("DUP-A", 50, 0, 1, &liveVessels);
        hatchery.IncubateInPod("DUP-B", 50, 0, 1, &liveVessels);
        const int beforeFlush{liveVessels};
        hatchery.FlushAllPods();
        VerifyCase(
            summary,
            "CA-16",
            "FlushAllPods xoa sach vector<unique_ptr>, giai phong ca 2 vat chu ngay (2->0)",
            beforeFlush == 2 && hatchery.PodCount() == 0 && liveVessels == 0);
    }

    std::cout << "----------------------------------------------------------------------\n";
    std::cout << "KET QUA: " << summary.passed << "/"
              << (summary.passed + summary.failed)
              << " PASS (liveVessels cuoi cung = " << liveVessels << ")\n";
    return (summary.failed == 0 && liveVessels == 0) ? 0 : 1;
}
```

---

### 20. Lệnh Build Kiểm Chứng 3 Chế Độ (Debug · Release · ASan/LeakSanitizer) & Kết Quả `16/16 PASS`

```bash
# 1. Debug (-g, assert bật):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g bio_health.cpp hatchery_ownership.cpp raii_test_suite.cpp -o lab2_dbg

# 2. Release (-O2 -DNDEBUG):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 -DNDEBUG bio_health.cpp hatchery_ownership.cpp raii_test_suite.cpp -o lab2_rel

# 3. AddressSanitizer + LeakSanitizer + UBSan (kiểm chứng 0 byte rò rỉ Heap):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -fsanitize=address,undefined -D_GLIBCXX_ASSERTIONS -g \
    bio_health.cpp hatchery_ownership.cpp raii_test_suite.cpp -o lab2_san
ASAN_OPTIONS=detect_leaks=1 ./lab2_san
```

Kết quả chạy thực tế trên GCC 13.3 (cả 3 chế độ đạt **`16/16 PASS`**, `liveVessels cuoi cung = 0`, LeakSanitizer xác nhận `0` byte rò rỉ):

```text
=== POA30 LAB 02: BO KIEM THU 16 CA RAII, UNIQUE_PTR & OWNERSHIP ===
  [PASS] CA-01: unique_ptr{} mac dinh == nullptr, sizeof(unique_ptr) == sizeof(DuplioVessel*)
  [PASS] CA-02: make_unique tang liveVessels=1 trong scope va tu giam ve 0 ngay tai '}'
  [PASS] CA-03: guard.reset() huy doi tuong ngay lap tuc (liveVessels=0) va dua guard==nullptr
  [PASS] CA-04: Gan slot = make_unique moi tu huy vat chu cu truoc, giu liveVessels == 1
  [PASS] CA-05: std::move dua nguon ve nullptr, giu nguyen dia chi Heap va liveVessels == 1
  [PASS] CA-06: Borrower (.get()) sua HP 80->55 va khi roi scope KHONG huy vat chu cua Owner
  [PASS] CA-07: Sau 20 lan IncubateInPod (vector reallocate), dia chi Heap Pod #0 van KHONG DOI
  [PASS] CA-08: MyceliumHatchery roi scope tu dong giai phong tron ven 21 vat chu (liveVessels=0)
  [PASS] CA-09: Hatchery rong: PeekPodAt(-1), PeekPodAt(0) va DeployFrontPod() deu tra nullptr
  [PASS] CA-10: Chuyen chu Hatchery -> transitPod -> Controller: 0 copy, cung dia chi Heap
  [PASS] CA-11: Controller chua co vat chu (nullptr): Scavenge, EndureHazard, Recall an toan
  [PASS] CA-12: RecallAndRecycle cat +4 Theiti vao ket va giai phong vat chu ngay (live 1->0)
  [PASS] CA-13: Vat chu tu tran ngoai bong toi: BankedTheiti van = 0 va xac duoc giai phong ngay
  [PASS] CA-14: Tu choi PossessVessel khi dang ban: vat chu bi tu choi tu huy ngay (liveVessels=1)
  [PASS] CA-15: Gen1 tu tran -> nhap Gen2 tu Hatchery -> rut ve nop +6 Theiti, liveVessels == 0
  [PASS] CA-16: FlushAllPods xoa sach vector<unique_ptr>, giai phong ca 2 vat chu ngay (2->0)
----------------------------------------------------------------------
KET QUA: 16/16 PASS (liveVessels cuoi cung = 0)
```

*(Soi nhanh `CA-14`: Khi `controller.PossessVessel(IncubateDuplioVessel("DUP-Rejected", ...))` bị từ chối bằng lệnh `return false;` vì controller đang bận điều khiển `"DUP-Current"`, ai đã dọn dẹp `"DUP-Rejected"` vừa mới sinh ra? Chính tham số theo giá trị `std::unique_ptr<DuplioVessel> incomingVessel` của hàm `PossessVessel` tự hủy ở dấu `}` cuối hàm! Ngay cả vật chủ bị từ chối bàn giao cũng được RAII dọn sạch 100% không rò rỉ!)*

---

# CHẶNG 6 — PHẦN VI & VII. PHỐI HỢP AI, 8 BÀI TẬP THỰC CHIẾN & CHECKLIST

### 21. Quy Trình Phối Hợp AI Ở Bài 030: Chốt Rõ Owner vs Borrower & Khử Sạch `new`/`delete`

Đúng chuẩn thực hành của đề cương: *"AI dựng một object có chủ sở hữu duy nhất và so sánh với pointer chỉ mượn. Anh thay một quan hệ quản lý tay bằng kiểu tự quản."*

1. **Prompt bắt AI vẽ bản đồ chủ quyền trước khi sinh code:**
   > *"Trong C++20 chuẩn (`<memory>`), hãy thiết kế lớp trạm tiếp năng lượng `MyceliumSporeStation` sở hữu độc quyền 1 lõi `DuplioVessel` (có thể trống hoặc thay lõi mới) và cho phép một cảm biến `InvaderScanner` đứng ngoài mượn địa chỉ để đọc thông số lõi. Yêu cầu: `0` chữ `new`/`delete`, không dùng `std::shared_ptr`, ghi chú rõ ở từng phương thức ai là Owner và ai là Borrower."*
2. **Bài luyện cải tổ code cũ (*Refactoring Legacy `new`/`delete`*):**
   - Nhờ AI tạo một lớp C++98 cũ khoảng 35 dòng dùng `T* core_` cấp phát bằng `new` trong hàm `InstallCore` và `delete` trong destructor (cố tình để hở lỗi rò rỉ khi gọi `InstallCore` hai lần liên tiếp và lỗi *Double Free* khi sao chép đối tượng trạm!).
   - Anh tự tay thay `T* core_` bằng `std::unique_ptr<T> core_{nullptr};`, thay `new` bằng `std::make_unique`, xóa hẳn destructor thủ công về *Rule of Zero*, và chạy LeakSanitizer kiểm chứng! (Chính là **Bài tập E** ngay bên dưới.)

**Checklist 6 điểm nghiệm thu code RAII & Smart Pointer do AI viết:**
- [ ] Toàn bộ mã nguồn có **`0` chữ `new` và `0` chữ `delete`** trần trụi không?
- [ ] AI có lười biếng rải `std::shared_ptr` cho những quan hệ vốn chỉ có 1 chủ sở hữu hoặc chỉ cần mượn quan sát (`const T*` / `T&`) không?
- [ ] Các hàm chỉ đọc/tác động tạm thời có nhận `const T&` / `T&` / `const T*` / `T*` (thay vì bắt truyền `const std::unique_ptr<T>&` rườm rà) không?
- [ ] Sau mọi biểu thức `std::move(x)`, có dòng nào bên dưới vô tình chạm lại vào `x->...` (*use-after-move*) không?
- [ ] Con trỏ thô lấy từ `.get()` có bị ai giữ sống lâu hơn `unique_ptr` chủ sở hữu hoặc bọc nhầm vào smart pointer khác không?
- [ ] Lớp chứa thành viên `std::unique_ptr` đã giữ gọn theo *Rule of Zero* (bỏ destructor thủ công không cần thiết) chưa?

---

### 22. Hệ Thống 8 Bài Tập Thực Chiến

#### Bài A — Truy Vết Ai Giải Phóng Tài Nguyên Và Vào Dòng Nào?

Dự đoán chính xác kết quả in ở các mốc `S1` → `S5`, đồng thời chỉ rõ **vật chủ `"A"` bị giải phóng tại dòng nào** và **vật chủ `"B"` bị giải phóng tại dòng nào**:

```cpp
int live{0};
{
    auto a{IncubateDuplioVessel("A", 60, 0, 1, &live)};
    auto b{IncubateDuplioVessel("B", 70, 0, 2, &live)};
    std::cout << "S1: live=" << live << "\n";

    a = std::move(b);                                         // Dòng (1)
    std::cout << "S2: live=" << live
              << " aTag=" << a->Health().OwnerTag()
              << " bNull=" << (b == nullptr) << "\n";

    const DuplioVessel* view{a.get()};                        // Dòng (2)
    std::cout << "S3: viewTier=" << view->MutationTier() << "\n";

    a.reset();                                                // Dòng (3)
    std::cout << "S4: live=" << live << " aNull=" << (a == nullptr) << "\n";
}                                                             // Dòng (4)
std::cout << "S5: live=" << live << "\n";
```

<details>
<summary>✅ Đáp án Bài A (đã biên dịch và chạy thật dưới ASan/LSan)</summary>

```text
S1: live=2
S2: live=1 aTag=B bNull=1
S3: viewTier=2
S4: live=0 aNull=1
S5: live=0
```

- **Vật chủ `"A"` bị giải phóng ngay tại Dòng `(1)` (`a = std::move(b);`):** Chủ sở hữu `a` tự động hủy `"A"` trước khi nhận quyền sở hữu `"B"` từ tay `b` (`b` về `nullptr`).
- **Dòng `(2)`:** `view` chỉ mượn địa chỉ của `"B"` để đọc bậc đột biến `2`.
- **Vật chủ `"B"` bị giải phóng ngay tại Dòng `(3)` (`a.reset();`):** `a` chủ động hủy `"B"` ngay lập tức và về `nullptr` *(chú ý: kể từ sau Dòng `(3)`, con trỏ mượn `view` đã hết hiệu lực, không được đọc `view` nữa!)*.
- **Dòng `(4)` (dấu `}`):** Cả `a` lẫn `b` lúc này đều đang là `nullptr`, nên destructor `~unique_ptr()` của chúng tại `}` không cần giải phóng thêm gì nữa (`live` giữ nguyên `0`).
</details>

---

#### Bài B — Chẩn Đoán 4 Tai Nạn Biên Dịch & Runtime Với `std::unique_ptr`

Chỉ ra lỗi chính xác (biên dịch hay runtime) và cách sửa cho từng đoạn:

```cpp
// (1)
void PrintVesselHp(std::unique_ptr<DuplioVessel> v) {
    if (v != nullptr) { std::cout << v->Health().CurrentHp() << "\n"; }
}
auto myScout{IncubateDuplioVessel("DUP-01", 80, 10, 1)};
PrintVesselHp(myScout);

// (2)
auto scout{IncubateDuplioVessel("DUP-02", 80, 10, 1)};
DevoukaActiveController ctrl{};
ctrl.PossessVessel(std::move(scout));
std::cout << "Da ban giao: " << scout->Health().OwnerTag() << "\n";

// (3)
auto boss{std::make_unique<BioHealth>("INV-Boss", 300, 100)};
BioHealth* raw{boss.get()};
delete raw;

// (4)
std::vector<std::unique_ptr<DuplioVessel>> roster{};
auto recruit{IncubateDuplioVessel("DUP-03", 70, 0, 1)};
roster.push_back(recruit);
```

<details>
<summary>✅ Đáp án Bài B</summary>

1. **Lỗi biên dịch (`use of deleted function`) + Sai chữ ký hàm:** `PrintVesselHp` chỉ có nhiệm vụ in máu (Borrower) nhưng lại đòi nhận `unique_ptr` theo giá trị (chiếm quyền sở hữu!), và người gọi truyền `myScout` không có `std::move` nên bị cấm sao chép. **Sửa đúng bản chất:** đổi chữ ký thành `void PrintVesselHp(const DuplioVessel* v)` rồi gọi `PrintVesselHp(myScout.get());` (hoặc nhận `const DuplioVessel&` và truyền `*myScout` nếu luôn khác `nullptr`).
2. **Lỗi Runtime (*Use-after-move* — giải tham chiếu `nullptr`):** Sau `std::move(scout)`, `scout` đã bằng `nullptr`! Dòng in gọi `scout->...` nổ SEGV ngay lập tức. **Sửa:** đọc tên trước khi `std::move`, hoặc đọc qua `ctrl.ObserveActiveVessel()->Health().OwnerTag()`.
3. **Lỗi Runtime (*Double Free*):** `raw` chỉ là con trỏ mượn từ `boss.get()`. Gọi `delete raw;` xóa vùng nhớ trên Heap, lát nữa `boss` ra khỏi scope lại `delete` lần thứ hai! **Sửa:** xóa dòng `delete raw;` (nếu muốn hủy sớm thì gọi `boss.reset();` trên chính Owner!).
4. **Lỗi biên dịch (`use of deleted function`):** `push_back(recruit)` cố sao chép `unique_ptr` vào `vector`. **Sửa:** chuyển giao quyền sở hữu vào `vector` bằng `roster.push_back(std::move(recruit));`!
</details>

---

#### Bài C — Phản Biện Kiến Trúc: Lột Bỏ `std::shared_ptr` Lạm Dụng Của AI

AI đề xuất đoạn thiết kế sau cho mối quan hệ giữa Buồng ấp, Tháp canh `Invader` và Bảng HUD:
```cpp
class OverSharedGame {
    std::vector<std::shared_ptr<DuplioVessel>> activeSquad_;
    std::shared_ptr<DuplioVessel> turretLockedTarget_;
    std::shared_ptr<DuplioVessel> hudSelectedUnit_;
};
```
1. Hãy chỉ ra **chuyện phi lý gì xảy ra trong gameplay** khi một `Duplio` bị xóa khỏi `activeSquad_` (do rút lui về Hạch Rễ), nhưng `turretLockedTarget_` hoặc `hudSelectedUnit_` chưa kịp gán lại?
2. Thiết kế lại kiểu dữ liệu của 3 thành viên trên theo đúng chuẩn Ownership một chủ rõ ràng (Bài 029–030).

<details>
<summary>✅ Đáp án Bài C</summary>

1. **Thực thể bóng ma (*Zombie Entity*):** Dù Hạch Rễ đã xóa cá thể đó khỏi `activeSquad_`, bộ đếm tham chiếu của `shared_ptr` vẫn còn `>= 1` do `turretLockedTarget_` và `hudSelectedUnit_` đang nắm giữ! Con `Duplio` đáng lẽ đã biến mất khỏi màn chơi vẫn tiếp tục sống trên Heap và tháp canh vẫn tiếp tục bắn vào bóng ma đó!
2. **Thiết kế chuẩn 1 Owner rõ ràng:**
   - **Cách A (Theo mẫu `SpawnId` Bài 029 — an toàn nhất khi đối tượng có thể bị xóa bất cứ lúc nào):** `DuplioBroodPool` sở hữu độc quyền danh sách (có thể là `std::vector<DuplioEntry>` hoặc `std::vector<std::unique_ptr<...>>`), còn tháp canh và HUD chỉ lưu `int lockedSpawnId_{0};` và `int selectedSpawnId_{0};`!
   - **Cách B (Nếu chủ sở hữu đảm bảo gọi thông báo xóa khóa trước khi hủy đối tượng):** `std::vector<std::unique_ptr<DuplioVessel>> activeSquad_;` là Owner duy nhất, còn tháp canh và HUD chỉ cầm con trỏ mượn `DuplioVessel*` / `const DuplioVessel*` (không bao giờ dùng `shared_ptr` cho HUD hay tháp nhắm!).
</details>

---

#### Bài D — AI Code Review: Ba Lỗ Hổng Trong Lớp Quản Lý Tay Của Legacy C++

Hãy chỉ ra **3 tai nạn bộ nhớ** (khi nào rò rỉ, khi nào sập *Double Free*) trong lớp quản lý tay dưới đây:

```cpp
class LegacyBeaconStation {
public:
    LegacyBeaconStation() = default;
    ~LegacyBeaconStation() { delete core_; }

    void InstallCore(const std::string& tag, int hp) {
        core_ = new DuplioVessel{tag, hp, 10, 1};
    }

    const DuplioVessel* ObserveCore() const { return core_; }

private:
    DuplioVessel* core_{nullptr};
};
```

<details>
<summary>✅ Đáp án Bài D</summary>

1. **Rò rỉ bộ nhớ mỗi khi thay lõi lần thứ 2 trở đi:** Gọi `station.InstallCore("C1", 80);` rồi gọi tiếp `station.InstallCore("C2", 90);` → phép gán `core_ = new ...` ghi đè địa chỉ `"C2"` lên `core_` mà **quên `delete` lõi `"C1"` cũ** → `"C1"` bị rò rỉ vĩnh viễn trên Heap!
2. **Thảm họa *Double Free* nếu đối tượng trạm bị sao chép:** Vì `LegacyBeaconStation` không cấm sao chép, nếu ai đó viết `LegacyBeaconStation copyStation{station};` (hoặc truyền theo giá trị vào hàm), C++ chép nông con số địa chỉ `core_` sang `copyStation.core_`. Khi ra khỏi scope, cả `~copyStation()` lẫn `~station()` cùng gọi `delete` lên đúng 1 địa chỉ `core_` → sập ngay lập tức!
3. **Vi phạm *Rule of Zero* & dùng `new`/`delete` trần trụi không cần thiết** — toàn bộ 3 lỗi biến mất sạch sẽ khi chuyển sang `std::unique_ptr` ở Bài E ngay dưới đây!
</details>

---

#### Bài E — Tự Tay Cải Tổ `LegacyBeaconStation` (Bài D) Sang RAII Chuẩn C++20

Thực hiện đúng yêu cầu thực hành của đề cương (*"Anh thay một quan hệ quản lý tay bằng kiểu tự quản"*): viết lại lớp trên thành **`class SporeBeaconStation`** dùng `std::unique_ptr<DuplioVessel>`:
- `0` chữ `new`, `0` chữ `delete`, không viết destructor thủ công (*Rule of Zero*).
- `InstallCore(...)` gọi 2 lần liên tiếp tự động giải phóng lõi thứ nhất mà không rò rỉ một byte nào.
- Thêm `void RemoveCore()`, `bool HasCore() const`, và `const DuplioVessel* ObserveCore() const`.

<details>
<summary>✅ Đáp án Bài E (đã biên dịch và kiểm chứng `0` leak dưới LeakSanitizer)</summary>

```cpp
#include "hatchery_ownership.h"

#include <memory>
#include <string>

class SporeBeaconStation {
public:
    explicit SporeBeaconStation(const std::string& stationCode)
        : stationCode_{stationCode.empty() ? std::string{"ST-00"} : stationCode} {
    }

    // Gọi bao nhiêu lần cũng an toàn: operator= của unique_ptr tự hủy lõi cũ trước khi nhận lõi mới!
    void InstallCore(
        const std::string& coreTag,
        int maxHp,
        int maxShield,
        int* optionalLiveCounter = nullptr) {
        core_ = std::make_unique<DuplioVessel>(
            coreTag, maxHp, maxShield, 1, optionalLiveCounter);
    }

    void RemoveCore() {
        core_.reset();
    }

    bool HasCore() const {
        return core_ != nullptr;
    }

    const DuplioVessel* ObserveCore() const {
        return core_.get();
    }

    const std::string& StationCode() const {
        return stationCode_;
    }

private:
    std::string stationCode_{"ST-00"};
    std::unique_ptr<DuplioVessel> core_{nullptr};
};
```
Nhờ chứa thành viên `std::unique_ptr`, bản thân `SporeBeaconStation` cũng **tự động được trình biên dịch cấm sao chép nhầm** (xóa luôn lỗi *Double Free* số 2 của Bài D) và **tự động dọn Heap khi trạm rời phạm vi** mà không cần viết một dòng destructor nào!
</details>

---

#### Bài F — Câu Hỏi Phản Biện Tinh Tế: `vector<unique_ptr<T>>` Khi `push_back` vs Khi `erase`!

Cho đoạn code sau:
```cpp
std::vector<std::unique_ptr<BioHealth>> pods{};
pods.push_back(std::make_unique<BioHealth>("DUP-0", 80, 0));
pods.push_back(std::make_unique<BioHealth>("DUP-1", 70, 0));

const BioHealth* p0{pods[0].get()};
const BioHealth* p1{pods[1].get()};

for (int i{0}; i < 20; ++i) {
    pods.push_back(std::make_unique<BioHealth>("DUP-Extra", 50, 0));
}                                        // Mốc X
pods.erase(pods.begin());                // Mốc Y
```
1. Ngay tại **Mốc X** (sau `20` lần `push_back`), `p0` và `p1` còn hợp lệ không?
2. Ngay sau **Mốc Y** (`pods.erase(pods.begin())` xóa phần tử đầu tiên), `p0` còn hợp lệ không? Thế còn **`p1` có còn hợp lệ không**? Vì sao kết quả của `p1` ở đây lại **khác hẳn** với `std::vector<BioHealth>` ở Bài 029?

<details>
<summary>✅ Đáp án Bài F (Câu hỏi phân loại đẳng cấp hiểu bản chất bộ nhớ!)</summary>

1. **Tại Mốc X:** **Cả `p0` lẫn `p1` đều HỢP LỆ 100%!** `20` lần `push_back` chỉ dời mảng các ô `8 bytes` (`unique_ptr`), còn hai đối tượng `"DUP-0"` và `"DUP-1"` trên Heap đứng yên không đổi địa chỉ.
2. **Ngay sau Mốc Y (`pods.erase(pods.begin())`):**
   - **`p0` ĐÃ HẾT HIỆU LỰC (Dangling!):** Xóa `pods[0]` làm `~unique_ptr()` chạy, **hủy và giải phóng `"DUP-0"` trên Heap** ngay tại Mốc Y!
   - **`p1` VẪN HỢP LỆ 100% VÀ VẪN TRỎ ĐÚNG `"DUP-1"`!** Ở Bài 029 (`vector<BioHealth>`), xóa ô `0` làm bản thân đối tượng `"DUP-1"` bị chép trượt lên đè vào ô `0`. Còn ở đây (`vector<unique_ptr<BioHealth>>`), chỉ có **tờ sổ đỏ `8 bytes`** của `"DUP-1"` trượt từ `pods[1]` lên `pods[0]`, trong khi **căn nhà thật `"DUP-1"` trên Heap không hề nhúc nhích một milimet nào**!
</details>

---

#### Bài G — Viết Hàm Chuyển Giao Vật Chủ Có Điều Kiện Giữa Hai Trạm

Dùng `SporeBeaconStation` (hoặc hai biến `std::unique_ptr<DuplioVessel>&`), hãy viết hàm:
`bool TransferHealthyVessel(std::unique_ptr<DuplioVessel>& source, std::unique_ptr<DuplioVessel>& destination, int minRequiredHp)`
- Chỉ chuyển giao quyền sở hữu từ `source` sang `destination` nếu: `source != nullptr`, `destination == nullptr` (đích đang trống), và `source->Health().CurrentHp() >= minRequiredHp`.
- Nếu không thỏa cả 3 điều kiện trên: trả về `false` và **giữ nguyên trạng thái ban đầu của cả `source` lẫn `destination`** (không làm mất vật chủ nào!).

<details>
<summary>✅ Đáp án Bài G</summary>

```cpp
bool TransferHealthyVessel(
    std::unique_ptr<DuplioVessel>& source,
    std::unique_ptr<DuplioVessel>& destination,
    int minRequiredHp) {
    if (source == nullptr || destination != nullptr) {
        return false;
    }
    if (source->Health().CurrentHp() < minRequiredHp) {
        return false; // Không thỏa máu tối thiểu -> source vẫn giữ nguyên quyền sở hữu!
    }

    destination = std::move(source); // Sang tên sạch sẽ: source về nullptr, destination nắm vật chủ!
    return true;
}
```
Đây là một trong số rất ít trường hợp chính đáng để nhận tham chiếu `std::unique_ptr<T>&`: khi hàm được giao nhiệm vụ **thay đổi trực tiếp chính tờ sổ đỏ** của người gọi *có điều kiện* (nếu từ chối thì sổ đỏ vẫn nằm nguyên ở `source`, khác với nhận `std::unique_ptr<T>` theo giá trị là luôn nuốt mất sổ đỏ ngay lúc gọi hàm!).
</details>

---

#### Bài H — Visual Studio 2022 Debugger: Theo Dõi Sổ Đỏ `unique_ptr` Đổi Tay Qua `std::move`

1. Mở Lab 01 trên **Visual Studio 2022**, đặt **Breakpoint (`F9`)** ở dòng đầu Cảnh 3 (`auto hatcherySlot{IncubateCore("CORE-MoveMe", 50, liveCores)};`) và bấm **`F5`**.
2. Mở cửa sổ **Watch 1**, thêm 3 biểu thức:
   - `hatcherySlot`
   - `fieldAgent`
   - `liveCores`
3. Bấm **`F10` (Step Over)** qua dòng khởi tạo `hatcherySlot`: Visual Studio hiển thị rất thân thiện `unique_ptr {tag_="CORE-MoveMe" potency_=50 ...}` kèm địa chỉ Heap bên cạnh (ví dụ `0x000001e4a2b09140`).
4. Bấm **`F10`** qua dòng `std::unique_ptr<TracedSporeCore> fieldAgent{std::move(hatcherySlot)};`:
   - Dòng `hatcherySlot` lập tức đổi sang **`empty`** (`nullptr`)!
   - Dòng `fieldAgent` hiện lên **đúng con số địa chỉ `0x000001e4a2b09140` không lệch một chữ số nào**, và `liveCores` đứng im ở số **`1`**!
5. Bấm **`F10`** tiếp qua dòng `fieldAgent = IncubateCore("CORE-Replacement", ...)` và quan sát cửa sổ Console bật dòng `[HEAP-FREE] 'CORE-MoveMe'` ngay tức thì mà chưa cần đợi hết block `{}`!

<details>
<summary>✅ Thu hoạch từ Bài H</summary>

Visual Studio tích hợp sẵn bộ hiển thị (*Natvis*) cho `std::unique_ptr`: khi giữ đối tượng nó mở sẵn ruột đối tượng cho anh soi như biến thường, khi rỗng hoặc vừa bị `std::move` nó ghi rõ chữ **`empty`**. Nhìn con số địa chỉ nhảy nguyên vẹn từ `hatcherySlot` sang `fieldAgent` trên Watch sẽ giúp anh hoàn toàn tự tin khi đọc mọi luồng chuyển giao Ownership trong C++20!
</details>

---

### 📋 Checklist Tự Kiểm Trước Khi Bước Sang Bài 031 (`Đọc kế thừa, virtual và override`)

Đề cương chốt hoàn thành Bài 030 khi anh **chỉ ra được ai giải phóng tài nguyên, không dùng `shared_ptr` cho mọi quan hệ, và sử dụng vững kiểu tự quản mà chưa cần tự viết smart pointer**. Hãy tự điểm danh:

- [ ] **Stack vs Heap & RAII:** Giải thích được vì sao gắn tài nguyên trên Heap vào destructor của vật bọc trên Stack giúp miễn nhiễm rò rỉ ở mọi nhánh thoát hàm; nhận ra `std::string`, `std::vector` và `std::unique_ptr` đều là RAII.
- [ ] **`std::unique_ptr` & `std::make_unique`:** Viết code cấp phát đối tượng đơn lẻ trên Heap với `0` chữ `new`/`delete`, nắm rõ chi phí `8 bytes` zero-overhead và cơ chế `= delete` cấm sao chép.
- [ ] **Chỉ đúng người giải phóng & thời điểm giải phóng:** Chỉ tay chính xác vào dòng tài nguyên được thu hồi qua 4 kịch bản (ra khỏi `}`, hủy lớp chứa, `.reset()`/`.clear()`, gán đè chủ quyền mới).
- [ ] **Chuyển chủ (`std::move` / Factory) vs Cho mượn (`.get()` / `*ptr`):** Không dùng lại biến sau `std::move`, không bọc con trỏ từ `.get()` vào smart pointer thứ hai, không `delete` con trỏ mượn.
- [ ] **Phản biện `std::shared_ptr`:** Giải thích được 3 tác hại của việc rải `shared_ptr` bừa bãi (thực thể bóng ma không rõ lúc chết, rò rỉ vòng tham chiếu, chi phí hiệu năng) để kiên định mô hình `1` Owner + `N` Borrowers.

> 🚀 **Điểm nối sang Bài 031 (`Đọc kế thừa, virtual và override`):**
> Hãy nhìn lại vũ khí mới tinh anh vừa rèn xong ở Cảnh 4 Lab 01: `std::vector<std::unique_ptr<T>>`. Cho tới giờ, mọi phần tử trong danh sách đó mới chỉ thuộc **cùng một kiểu `T` duy nhất**.
> Nhưng trên chiến trường *Prototype of Devourer*, kẻ địch `Invader` đâu chỉ có một loại! Có drone quét sáng, có ụ pháo hạng nặng, có lính phun lửa; bên phía công cụ sinh học của `Duplio` cũng có túi bào tử mù, gai độc ăn mòn, xung nấm hồi phục — mỗi loại hành xử một kiểu khác nhau khi bấm cùng một nút **`Use()`** hoặc **`ExecuteTurn()`**! Làm sao để một danh sách `std::vector<std::unique_ptr<BaseTool>>` gọi đúng hành vi riêng của từng lớp con, vì sao thiếu `virtual` ở destructor lớp cơ sở sẽ gây rò rỉ một nửa đối tượng, và bẫy *Object Slicing* cắt cụt phần lớp con là gì? Hẹn gặp anh ở **Bài 031**!
