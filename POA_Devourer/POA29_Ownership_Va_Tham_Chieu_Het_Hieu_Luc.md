# PATH OF AWAKENING — BÀI 029: OWNERSHIP VÀ THAM CHIẾU HẾT HIỆU LỰC
**Chủ Sở Hữu (*Owner*) vs Người Mượn (*Borrower*) · Sơ Đồ Dòng Thời Gian `T1 → T2 → T3` Của Lỗi Lifetime · Dangling Pointer & Dangling Reference · `std::vector` Cấp Phát Lại Làm Hỏng Địa Chỉ · Vượt Biên & Bản Chất Quả Bom Nổ Chậm Của Undefined Behavior · Bắt Tận Tay Bằng AddressSanitizer & Chiến Lược Mã Định Danh `SpawnId` (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Phần 04 — Đối tượng và tài nguyên an toàn (*Nền dùng được — Bài thứ 5/8*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:**
  - **Bài 017:** Danh sách động `std::vector<T>`, `push_back`, `size()` và truy cập theo chỉ số.
  - **Bài 021 & 028:** Tham chiếu (`T&`, `const T&`), con trỏ (`T*`, `const T*`) và `nullptr`.
  - **Bài 023 & 026:** `assert` kiểm bất biến, vòng đời đối tượng (*lifetime*) và thứ tự hủy trên Stack.
- **Ràng buộc phạm vi của Bài 029:** Làm chủ tư duy **Ownership vs Borrowing** trên các đối tượng cục bộ, thành phần lớp và `std::vector<T>`. **Chưa dùng `new`/`delete` hay `std::unique_ptr`** (được dạy chính thức ngay ở Bài 030).
- **Đích cần đạt của Bài 029 (Đúng chuẩn Đề cương):**
  1. Phân định rõ trong mọi thiết kế: **ai là chủ sở hữu quản lý vòng đời đối tượng (*Owner*), ai chỉ mượn địa chỉ để dùng tạm (*Borrower*)**.
  2. **Giải thích được nguyên nhân gốc của một lỗi lifetime bằng sơ đồ 3 mốc thời gian** (kể cả ca `std::vector` nở rộng hoặc xóa phần tử làm mất hiệu lực con trỏ/tham chiếu đã giữ).
  3. **Tuyệt đối không xem việc "chạy thử một lần chưa crash" là bằng chứng an toàn** — biết bật **Sanitizer (`ASan`/`UBSan`)** và chế độ kiểm biên STL để bắt tận tay lỗi bộ nhớ.

> [!TIP]
> **Nhịp tự học gợi ý (Chia 6 Chặng × 20–25 phút):**
> Đây là bài học tách biệt một người "biết gõ cú pháp C++" với một **kỹ sư C++ thực thụ**. Ở Bài 028, anh đã biết đặt chốt `if (ptr != nullptr)` trước khi bắn. Nhưng trên chiến trường thật, những con bug hiểm độc nhất lại xảy ra khi **`ptr != nullptr` hoàn toàn ĐÚNG, song sinh vật ở địa chỉ đó đã dọn sang nhà mới hoặc đã tan xác từ nhịp trước**! Học xong Bài 029, anh sẽ có đôi mắt X-quang nhìn xuyên qua lớp sương mù *Undefined Behavior* và nắm trong tay mẫu thiết kế `SpawnId` bền vững mà các game engine thương mại đều sử dụng.

---

## Bản đồ 6 Chặng Tự Học — Bài 029

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :---: | :---: |
| **Chặng 1** | **Phần I** | Ranh giới *Owner* vs *Borrower*, Định luật Vàng về vòng đời, phương pháp vẽ sơ đồ `T1 → T2 → T3` cho mọi lỗi *dangling*, vì sao "chạy 1 lần không crash" là ảo giác nguy hiểm nhất của UB | `01 – 04` | ~20 phút |
| **Chặng 2** | **Phần II** | Giải phẫu `std::vector` (`size` vs `capacity` vs `data`), cơ chế di cư & đốt nhà cũ khi `push_back`, bảng mất hiệu lực địa chỉ (`erase`/`pop_back`/`clear`), bẫy vượt biên (*out-of-bounds*) | `05 – 08` | ~25 phút |
| **Chặng 3** | **Phần III** | 3 chiến lược phòng vệ chuẩn C++20: lưu mã định danh `SpawnId` chống cả reallocation lẫn lỗi ABA, lấy lại tham chiếu sau khi sửa `vector`, kỷ luật mượn ngắn hạn & bật Sanitizer (GCC/MSVC) | `09 – 12` | ~20 phút |
| **Chặng 4** | **Phần IV** | 4 hiện trường vụ án thật chụp X-quang bằng AddressSanitizer & `-D_GLIBCXX_ASSERTIONS`: `vector` reallocation (so sánh tắt vs bật ASan!), `stack-use-after-scope`, vượt biên `<= size()`, `push_back` giữa `range-for` | `13 – 16` | ~25 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** Lab 01 quan sát `0%` UB sự dời địa chỉ của `std::vector` + Lab 02 project `5` file (`DuplioBroodPool` & `SafeSpotlightTracker`) chạy xanh `16/16 PASS` trên cả Debug, Release và ASan/UBSan | `17 – 20` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Quy trình cùng AI tìm thời điểm địa chỉ hết hiệu lực, 8 bài tập thực chiến (vẽ sơ đồ `T1-T2-T3`, bắt lỗi `range-for`, sửa phân bào 2 pha, AI review, Visual Studio `/fsanitize=address`) & Checklist | `21 – 22` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. QUYỀN SỞ HỮU (*OWNERSHIP*) VS MƯỢN DÙNG (*BORROWING*) & BẢN CHẤT UB

### 01. Câu Hỏi Mở Đầu Mọi Thiết Kế C++: "Ai Là Chủ, Ai Chỉ Là Khách Mượn?"

Trong các ngôn ngữ dùng bộ thu gom rác tự động (*Garbage Collector — GC* như C#, Java, Python), mọi biến tham chiếu đều âm thầm giữ sống đối tượng: chừng nào một tháp canh còn giữ tham chiếu tới `Duplio`, vùng nhớ của `Duplio` chưa bị thu hồi (đổi lại bằng chi phí quét bộ nhớ gây khựng khung hình và nguy cơ giữ nhầm các "xác sống" tốn RAM).

C++ đi một con đường khác hẳn để đạt hiệu năng thời gian thực tối đa cho game engine: **mỗi đối tượng có thời điểm sinh và thời điểm hủy xác định tức thì**, được quyết định bởi **Chủ sở hữu (*Owner*)** của nó:

| Vai trò trong bộ nhớ | Đại diện trong C++20 (Bài 001 – 029) | Quyền hạn & Nghĩa vụ với vòng đời đối tượng |
| :--- | :--- | :--- |
| **Chủ sở hữu (*Owner*)** | 1. Biến cục bộ trên Stack (`BioHealth scout{...};`) · 2. Lớp chứa theo giá trị (`Duplio` chứa `BioHealth health_;`) · 3. Container chuẩn (`std::vector<BioHealth> brood_` sở hữu mọi phần tử bên trong). | **Toàn quyền sinh sát:** Khi Owner khởi tạo (hoặc thêm phần tử), đối tượng ra đời. Khi Owner rời phạm vi `{}` (hoặc xóa phần tử / cấp phát lại mảng), đối tượng **bị hủy ngay lập tức mà không hỏi ý kiến ai**! |
| **Người mượn (*Borrower*)** | Con trỏ thô (`T*`, `const T*`) và Tham chiếu (`T&`, `const T&`). | **Không sở hữu (*Non-owning*):** Chỉ cầm địa chỉ để đọc hoặc tác động tạm thời. Không bao giờ tự hủy đối tượng gốc, và **cũng không thể cản Owner hủy đối tượng gốc**! |

Từ sự phân vai dứt khoát này, toàn bộ sự an toàn bộ nhớ của C++ xoay quanh một quy luật duy nhất — **Định luật Vàng về Vòng đời (*The Golden Lifetime Rule*)**:

> **Thời gian sử dụng của mọi Borrower (`T*` / `T&`) BẮT BUỘC phải nằm lọt hoàn toàn bên trong thời gian sống hợp lệ của đối tượng thuộc Owner.**
> Ngay khoảnh khắc Owner hủy hoặc di dời đối tượng đi nơi khác, mọi tờ giấy `T*` và mọi bí danh `T&` đang trỏ vào chỗ cũ lập tức **hết hiệu lực (*invalidated / dangling*)**!

---

### 02. Sơ Đồ 3 Mốc Thời Gian (`T1 → T2 → T3`) Để Giải Phẫu Mọi Lỗi Lifetime

Đề cương Bài 029 yêu cầu anh **giải thích được nguyên nhân một lỗi lifetime bằng sơ đồ**. Dù code dài 10 dòng hay 10.000 dòng, mọi lỗi **con trỏ treo (*dangling pointer*)** và **tham chiếu treo (*dangling reference*)** đều diễn ra theo đúng **kịch bản 3 mốc thời gian `T1 → T2 → T3`**:

- **Mốc `T1` (*Mượn địa chỉ hợp lệ*):** Đối tượng của Owner đang sống tại địa chỉ `Addr`. Borrower (`ptr` hoặc `ref`) ghi nhận địa chỉ `Addr`. Ở thời điểm này mọi thứ hợp lệ `100%`.
- **Mốc `T2` (*Sự kiện làm mất hiệu lực — Invalidation Event*):** Owner kết thúc vòng đời của đối tượng tại `Addr` (do ra khỏi dấu `}`, đối tượng tạm hết câu lệnh `;`, hoặc `std::vector` dời mảng / xóa phần tử). **Chú ý cốt tử:** Tại `T2`, destructor của đối tượng đã chạy, nhưng tờ giấy `8 bytes` của `ptr` nằm ở nơi khác nên **không ai sửa nó về `nullptr`** — nó vẫn ngoan cố ghi con số `Addr` cũ!
- **Mốc `T3` (*Truy cập trái phép — Undefined Behavior*):** Code kiểm tra `if (ptr != nullptr)` thấy **vẫn `true`**, liền tự tin gọi `ptr->CurrentHp()` (hoặc đọc `ref.CurrentHp()`) đâm thẳng vào phế tích tại `Addr`!

Hãy nhìn sơ đồ dòng thời gian của một tai nạn thực tế giữa Tháp đèn pha (Borrower sống lâu) và một `Duplio` trinh sát (Owner sống ngắn trong block con):

```mermaid
sequenceDiagram
    participant Outer as "turret.lockedTarget_ (Borrower)"
    participant Stack as "Vung Stack @ 0x7ffd5000 (Owner: shortScout)"

    Note over Outer: Khoi tao: lockedTarget_ = nullptr
    rect rgb(230, 245, 230)
        Note over Stack: Vao block con { : BioHealth shortScout("DUP-01", 65, 10) SINH RA
        Outer->>Stack: [T1] turret.AcquireTarget(&shortScout) -> lockedTarget_ = 0x7ffd5000 (HOP LE!)
        Note over Stack: [T2] Gap dau '}' dong block -> ~BioHealth() HUY shortScout!
    end
    Note over Outer,Stack: SAU T2: shortScout DA CHET, nhung lockedTarget_ VAN GHI 0x7ffd5000 (!= nullptr)!
    Outer-xStack: [T3] turret.FireSpotlightPulse() doc/ghi vao 0x7ffd5000 -> UNDEFINED BEHAVIOR!
```

Chỉ cần chỉ ra đúng 3 dòng tương ứng **`T1` ở đâu — `T2` xảy ra do ai — `T3` chạm vào cái gì**, anh đã chẩn đoán trúng 100% căn nguyên của bất kỳ bug lifetime nào!

---

### 03. Ba Nguồn Gốc Dangling Trên Stack Mà `if (ptr != nullptr)` Hoàn Toàn Bất Lực

Trước khi bước sang nguồn gốc dữ dội nhất ở Chặng 2 (`std::vector`), hãy điểm danh nhanh **3 nguồn sinh ra con trỏ/tham chiếu treo trên Stack** để anh nhận diện ngay trong 3 giây khi đọc code:

1. **Borrower ở scope ngoài giữ địa chỉ của Owner ở scope trong** *(chính là sơ đồ Mục 02)*:
   - Biến cục bộ trong nhánh `if (...) { BioHealth temp{...}; ptr = &temp; }` hoặc trong thân vòng lặp `for (...) { BioHealth waveUnit{...}; lastSeen = &waveUnit; }` đều chết ngay ở dấu `}` cuối nhánh/cuối lượt lặp!
2. **Giữ địa chỉ của thành phần con (*subobject*) khi đối tượng chứa chết** *(nối Bài 027 + 028)*:
   - Trong `Duplio`, `health_` nằm ngay trong bụng `Duplio`. Nếu ai đó giữ `const BioHealth* hpView{&scout.Health()};`, thì khi `scout` rời phạm vi, `~Duplio()` kéo `~BioHealth()` hủy luôn `health_` → `hpView` hóa con trỏ treo ngay lập tức!
3. **Nhận con trỏ/tham chiếu trả về từ biến cục bộ của hàm hoặc từ đối tượng tạm** *(nối Bài 026 + 028)*:
   - `return &localObj;` (`T2` xảy ra ngay lúc hàm `return`) hoặc `const BioHealth* p{&MakeTemp().Health()};` (`T2` xảy ra ngay tại dấu `;`).

Điểm chung lạnh gáy của cả ba trường hợp: **Không một con trỏ nào trong ba trường hợp này bằng `nullptr`!** Vì vậy, câu thần chú `if (ptr != nullptr)` của Bài 028 là **điều kiện cần**, nhưng **chưa bao giờ là điều kiện đủ** nếu anh chưa kiểm soát được Ownership.

---

### 04. Vì Sao "Chạy Một Lần Thấy Đúng, Chưa Crash" KHÔNG BAO GIỜ Là Bằng Chứng An Toàn?

Đây là ngộ nhận nguy hiểm bậc nhất của người tự học C++: viết một đoạn code có con trỏ treo hoặc đọc vượt biên mảng, bấm `F5` thấy màn hình vẫn in ra `HP = 65` ngon lành, liền kết luận: *"Chạy ổn mà, không sao đâu!"*

Hãy nhìn xuống **cơ học phần cứng của RAM và CPU** để hiểu vì sao *Undefined Behavior (UB)* lại hành xử xảo quyệt như một quả mìn nổ chậm:

1. **Hủy đối tượng KHÔNG CÓ NGHĨA LÀ lau trắng các bit RAM về `0`:**
   - Khi `shortScout` (`48 bytes` tại `0x7ffd5000`) rời phạm vi ở mốc `T2`, C++ chạy `~BioHealth()` (giải phóng chuỗi dài nếu có) rồi đơn giản **lùi con trỏ đỉnh Stack (`RSP`)** để đánh dấu vùng `48 bytes` đó *"từ giờ bỏ trống, hàm sau muốn ghi đè thì ghi"*.
   - CPU **cố tình không tốn hàng chục chu kỳ xung nhịp để ghi số `0` đè lên 48 bytes cũ**, vì làm thế sau mọi hàm sẽ kéo tụt tốc độ toàn chương trình!
   - Do đó, các tụ điện RAM tại ô `currentHp_` (`0x7ffd5024`) **vẫn còn lưu nguyên dãy bit của con số `65`** như vết phấn cũ chưa xóa trên bảng đen!
2. **Khi nào quả mìn phát nổ?**
   - Nếu mốc `T3` đọc ngay ở dòng kế tiếp khi chưa gọi thêm hàm nào khác (nhất là ở chế độ Debug `-O0`), nó đọc trúng vết phấn cũ `65` → tạo ra **ảo giác "code chạy đúng"**!
   - Nhưng chỉ cần anh thêm một dòng `std::cout` trước đó, gọi thêm một hàm tính điểm, bật cờ tối ưu hóa Release **`-O2`** (nơi trình biên dịch lập tức xếp biến mới đè lên `48 bytes` vừa trống!), hoặc chạy trên máy người chơi có bố cục bộ cấp phát Heap hơi khác đi 1 chút → vết phấn cũ bị ghi đè thành rác, máu nhảy sang `-858993460`, hoặc chương trình sập thẳng không lời trăn trối!

> [!CAUTION]
> **Nguyên tắc kỷ luật thép của kỹ sư C++:**
> Một đoạn code dính *Undefined Behavior* chạy không sập **tệ hơn** đoạn code sập ngay lập tức — vì nó lọt qua mắt anh lúc làm game để rồi phát nổ ngẫu nhiên trên máy người chơi! Muốn biết code có sạch lỗi lifetime hay không, ta dựa vào **sơ đồ Ownership** và **bộ dò Sanitizer** (Mục 12–16), không bao giờ dựa vào việc *"bấm chạy thử một lần thấy yên"*.

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> Đoạn mã sau đây có lỗi lifetime ở đâu? Hãy chỉ rõ 3 mốc **`T1`**, **`T2`**, **`T3`** theo đúng tên biến và dòng xảy ra:
> ```cpp
> const BioHealth* bestCandidate{nullptr};
> for (int i{0}; i < 3; ++i) {
>     BioHealth waveScout{"DUP-" + std::to_string(i), 50 + i * 10, 0};
>     bestCandidate = &waveScout;              // Dòng A
> }                                            // Dòng B
> std::cout << bestCandidate->CurrentHp();     // Dòng C
> ```
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> - **`T1` (Dòng A):** Ở lượt lặp cuối (`i = 2`), Borrower `bestCandidate` lưu địa chỉ của biến cục bộ `waveScout`.
> - **`T2` (Dòng B — dấu `}` đóng thân vòng lặp `for`):** Như đã học ở Bài 026, thân vòng lặp là một phạm vi riêng; kết thúc lượt `i = 2`, Owner của `waveScout` kết thúc → `~BioHealth()` hủy `waveScout`, làm `bestCandidate` hết hiệu lực ngay tại dấu `}` này!
> - **`T3` (Dòng C):** Gọi `bestCandidate->CurrentHp()` trên con trỏ treo (dù `bestCandidate != nullptr` vẫn đúng) → *Undefined Behavior*!
> </details>

---

# CHẶNG 2 — PHẦN II. `std::vector` THAY ĐỔI LÀM MẤT HIỆU LỰC ĐỊA CHỈ & BẪY VƯỢT BIÊN

### 05. Giải Phẫu Bên Trong `std::vector<T>`: `size()` vs `capacity()` Và Cuộc Di Cư Đốt Nhà Cũ

Nếu trên Stack các lỗi dangling thường lộ ra khá rõ qua cặp dấu ngoặc nhọn `{ ... }`, thì trên chiến trường thực tế, **80% lỗi con trỏ/tham chiếu treo tinh vi nhất lại đến từ `std::vector`**!

Hãy nhìn vào bên trong một đối tượng `std::vector<BioHealth> brood{};` (Bài 017):
- Bản thân biến `brood` nằm trên Stack chỉ nặng **`24 bytes`** (gồm 3 con trỏ nội bộ quản lý một **dải nhớ động liên tiếp** nằm trên vùng nhớ tự do *Heap*).
- Dải nhớ liên tiếp đó có ba thông số mà anh có thể hỏi bất cứ lúc nào:
  1. **`brood.size()`**: số đối tượng `BioHealth` hiện đang sống thật trong mảng.
  2. **`brood.capacity()`**: tổng số ô `BioHealth` mà dải nhớ hiện tại đã chừa sẵn trước khi chật kín (`capacity() >= size()` luôn đúng).
  3. **`brood.data()`**: địa chỉ của phần tử đầu tiên `&brood[0]` (hoặc `nullptr` khi chưa cấp phát).

#### Điều gì xảy ra ở khoảnh khắc `brood.push_back(...)` khi `size() == capacity()`?

Giả sử bể ấp `brood` đang chứa `1` chiến binh `DUP-01` với `size() == 1` và `capacity() == 1`, nằm ở dải nhớ cũ `0x5040_0010`:
1. **Mốc `T1`:** Tháp đèn pha khóa mục tiêu vào `DUP-01`:
   ```cpp
   BioHealth* lockedTarget{&brood[0]}; // lockedTarget = 0x5040_0010 (Hoàn toàn hợp lệ!)
   ```
   *(Hoặc một biến tham chiếu `BioHealth& leaderRef{brood[0]};` — bản chất bên dưới y hệt!)*
2. **Mốc `T2`:** Hạch Rễ ấp thêm chiến binh thứ hai nối vào danh sách:
   ```cpp
   brood.push_back(BioHealth{"DUP-02", 70, 0});
   ```
   Vì chuẩn C++ bắt buộc mọi phần tử của `std::vector` phải **nằm liền kề sát vách nhau trong RAM**, mà ngay sau lưng dải cũ `0x5040_0010` (`capacity == 1`) đã có dữ liệu khác chắn đường không thể nới rộng tại chỗ, `std::vector` buộc phải thực hiện **Cuộc Di Cư Cấp Phát Lại (*Reallocation*)** gồm 4 bước ngầm:

```mermaid
flowchart TD
    B1["1. Xin mot dai nho MOI rong hon (vi du capacity = 2 tai dia chi moi 0x5060_0900)"]
    B2["2. Di chuyen / sao chep DUP-01 tu 0x5040_0010 sang 0x5060_0900, va dat DUP-02 vao 0x5060_0930"]
    B3["3. Goi ~BioHealth() HUY ban cu tai 0x5040_0010 va GIAI PHONG toan bo dai nho cu 0x5040_0010!"]
    B4["4. Cap nhat con tro noi bo cua brood tro sang nha moi 0x5060_0900"]
    W["HAU QUA TAI T2: lockedTarget (va leaderRef) ben ngoai VAN TRO VAO NHA CU 0x5040_0010 DA BI DOT!"]

    B1 --> B2 --> B3 --> B4 --> W
```

3. **Mốc `T3`:** Ở nhịp kế tiếp, `DUP-01` thật vẫn đang sống khỏe mạnh ở nhà mới `brood[0]` (`0x5060_0900`). Nhưng tháp đèn pha cầm tờ giấy cũ `lockedTarget` (`0x5040_0010 != nullptr`) bóp cò `lockedTarget->ApplyDamage(20)` → **bắn thẳng vào đống tro tàn `heap-use-after-free`**!

---

### 06. Không Chỉ `push_back`: Bảng Quy Tắc Mất Hiệu Lực Địa Chỉ Của `std::vector`

Nhiều người sau khi biết cơ chế *reallocation* liền nghĩ: *"Vậy chỉ có `push_back` mới làm hỏng con trỏ thôi, còn xóa bớt phần tử thì đâu có cấp phát mảng mới?"* — **Cẩn thận, xóa phần tử cũng làm hỏng địa chỉ theo một cách cực kỳ hiểm hóc!**

Dưới đây là bảng luật chuẩn C++20 cho mọi thao tác làm thay đổi cấu trúc của `std::vector<T>`:

| Thao tác trên `std::vector<T>` | Có cấp phát dải nhớ mới không? | Những `T*` / `T&` (và iterator) nào đã lấy trước đó bị HẾT HIỆU LỰC? | Hậu quả thực tế nếu cố dùng lại địa chỉ cũ |
| :--- | :---: | :--- | :--- |
| **`push_back` / `emplace_back`** khi `size() == capacity()` | **Có** | **TẤT CẢ** phần tử từ `[0]` đến `[size - 1]`. | Đọc/ghi vào vùng nhớ Heap cũ đã giải phóng (`heap-use-after-free` — UB!). |
| **`push_back` / `emplace_back`** khi `size() < capacity()` | Không | Không phần tử cũ nào hỏng *(nhưng rất mong manh nếu code dựa vào may rủi còn chỗ!)*. | An toàn tạm thời cho tới phát `push_back` chạm trần `capacity()` kế tiếp. |
| **`reserve(n)` / `resize(n)`** khi `n > capacity()` | **Có** | **TẤT CẢ** phần tử trong vector. | `heap-use-after-free` y hệt trên. |
| **`pop_back()`** | Không | Phần tử **cuối cùng** vừa bị xóa. | Con trỏ tới phần tử cuối trỏ vào đối tượng đã chạy destructor (`~T()`) → UB! |
| **`erase(brood.begin() + k)`** *(xóa phần tử ở vị trí `k`)* | Không | **Tất cả phần tử từ vị trí `k` đến hết mảng** (`[k .. size - 1]`)! | Các phần tử sau `k` bị gán đè trượt lên 1 ô (con trỏ `&brood[k]` giờ **trỏ nhầm sang sinh vật `k + 1`**!), còn ô cuối cùng đã bị hủy destructor → UB! |
| **`clear()`** | Không | **TẤT CẢ** phần tử trong vector (`size` về `0`). | Mọi phần tử đã chạy destructor `~T()` → mọi con trỏ cũ đều treo! |

> [!WARNING]
> **Nhìn kỹ dòng `erase` ở vị trí `k`:**
> Giả sử `brood` có `[0: DUP-01, 1: DUP-02]`. Tháp canh giữ `BioHealth* ptr{&brood[0]};` để bắn `DUP-01`. Khi `DUP-01` chết và anh gọi `brood.erase(brood.begin())` để dọn xác, C++ kéo `DUP-02` đè lên đúng địa chỉ ô `[0]` và hủy ô `[1]`. Lần sau tháp canh bóp cò qua `ptr`, nó **bắn oan thẳng vào đầu `DUP-02`** dù chưa hề gọi `AcquireTarget(&dup02)`! (Ta sẽ thấy tận mắt hiện tượng trượt ghế này trong Cảnh 2 của Lab 01.)

---

### 07. Bẫy Vượt Biên (*Out-of-Bounds*) Trên `std::vector` Và Ba Lớp Hàng Rào Phòng Thủ

Cùng họ hàng sát vách với lỗi dùng địa chỉ hết hiệu lực là lỗi **truy cập vượt biên (*out-of-bounds access*)**: đọc hoặc lấy địa chỉ của `brood[i]` khi chỉ số `i` không nằm trong đoạn hợp lệ **`[0, brood.size() - 1]`**.

Ba biến thể vượt biên hay lọt lưới nhất trong code gameplay (và code AI sinh vội):
1. **Lỗi lệch 1 ở cận trên (*Off-by-one*):** Viết điều kiện lặp `for (int i{0}; i <= static_cast<int>(brood.size()); ++i)` (dùng `<=` thay vì `<`). Ở lượt cuối `i == brood.size()`, `brood[i]` đập thẳng vào vùng nhớ rác nằm ngay sau phần tử cuối cùng!
2. **Truy cập phần tử `[0]` trên danh sách rỗng:** Viết `BioHealth* leader{&brood[0]};` hoặc `brood.front()` mà quên hỏi `if (brood.empty())` trước! Khi `size() == 0`, ngay biểu thức `brood[0]` đã là **Undefined Behavior** (dù `capacity()` có lớn hơn `0` hay bằng `0` đi nữa!).
3. **Chỉ số âm bị ép ngầm sang số không dấu khổng lồ:** Hàm tìm kiếm trả về `-1` ("không tìm thấy" — Bài 017), người gọi quên kiểm tra `if (idx < 0)` mà ném thẳng vào `brood[idx]` → `-1` biến thành `18446744073709551615` (`size_t`) văng xa hàng tỷ gigabyte khỏi mảng!

Vì sao `brood[i]` mặc định không tự chặn giùm ta? Vì triết lý C++ *"không bắt trả chi phí cho thứ không dùng"* (*zero-overhead principle*): trong vòng lặp vật lý/đồ họa chạy hàng triệu lần mỗi khung hình mà chỉ số `i` đã được chứng minh nằm trong `[0, size)`, `brood[i]` nhảy thẳng tới ô nhớ trong 1 lệnh máy duy nhất mà không chèn thêm lệnh `if`.

Đổi lại, **trách nhiệm bảo vệ biên giới** được ta khóa kín bằng **3 lớp hàng rào**:
- **Hàng rào 1 (Trong giao diện lớp Owner):** Không phơi trần `std::vector` ra `public`! Mọi hàm truy cập theo chỉ số của lớp chủ sở hữu đều tự kiểm biên và trả về `nullptr` khi ngoài miền:
  ```cpp
  const DuplioEntry* DuplioBroodPool::EntryAt(int index) const {
      if (index < 0 || index >= Count()) {
          return nullptr; // Chặn sạch cả số âm, bể rỗng (0 >= 0) lẫn vượt cận trên!
      }
      return &entries_[static_cast<std::size_t>(index)];
  }
  ```
- **Hàng rào 2 (`assert` hoặc `.at()`):** Dùng `assert(idx >= 0 && idx < Count())` cho các hàm nội bộ `private`, hoặc dùng `brood.at(i)` nếu muốn thư viện chuẩn luôn kiểm biên (ném ngoại lệ `std::out_of_range` khi sai).
- **Hàng rào 3 (Bật kiểm biên STL & Sanitizer lúc phát triển):** Chặn tự động ngay cả khi có chỗ lỡ tay viết sót (Mục 12).

---

### 08. Truy Vết Toàn Cảnh Một Ca Mất Hiệu Lực Địa Chỉ Của `std::vector`

Hãy ghép `size()`, `capacity()`, `data()` và con trỏ bên ngoài vào chung một bảng truy vết thực tế để mắt anh nhìn rõ từng bước trước và sau mốc `T2`:

| Bước thực thi | `brood.size()` | `brood.capacity()` | Địa chỉ mảng `brood.data()` | Giá trị `turretPtr` đang cầm | Tình trạng của `turretPtr` |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `std::vector<BioHealth> brood{};` | `0` | `0` | `nullptr` | `nullptr` | Rỗng an toàn (`nullptr`). |
| `brood.push_back({"DUP-01", 80, 0});` | `1` | `1` | `0x5040_0010` | `nullptr` | Chưa khóa. |
| **`[T1]`** `turretPtr = &brood[0];` | `1` | `1` | `0x5040_0010` | `0x5040_0010` | **Hợp lệ!** Trỏ đúng `DUP-01`. |
| **`[T2]`** `brood.push_back({"DUP-02", 70, 0});` | `2` | `2` *(đổi nhà!)* | **`0x5060_0900`** *(mới!)* | **`0x5040_0010`** *(cũ!)* | **DANGLING!** Nhà `0x5040_0010` đã bị giải phóng! |
| **`[T3]`** `turretPtr->ApplyDamage(20);` | `2` | `2` | `0x5060_0900` | `0x5040_0010` | **UNDEFINED BEHAVIOR** (`heap-use-after-free`)! |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Một `std::vector<BioHealth> squad` đã được gọi trước `squad.reserve(4);`, sau đó nạp `3` cá thể `DUP-01`, `DUP-02`, `DUP-03` (`size() == 3, capacity() == 4`). Ta lấy hai con trỏ: `BioHealth* p0{&squad[0]};` và `BioHealth* p2{&squad[2]};`.
> 1. Nếu gọi `squad.push_back(BioHealth{"DUP-04", 60, 0});`, `p0` và `p2` còn hợp lệ không?
> 2. Ngay sau đó (khi `size() == 4, capacity() == 4`), nếu gọi `squad.erase(squad.begin() + 1)` (xóa `DUP-02`), chuyện gì xảy ra với `p0` và chuyện gì xảy ra với `p2`?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> 1. **Còn hợp lệ!** Vì trước `push_back` thứ tư, `size() (3) < capacity() (4)` nên không xảy ra cấp phát lại dải nhớ mới.
> 2. Khi `erase` ở vị trí `1` (`DUP-02`):
>    - **`p0` (vị trí `0 < 1`) vẫn hợp lệ** và vẫn trỏ đúng `DUP-01`.
>    - **`p2` (vị trí `2 >= 1`) ĐÃ HỎNG!** Vì `DUP-03` trượt lên vị trí `1`, `DUP-04` trượt lên vị trí `2`! Tờ giấy `p2` giờ **trỏ nhầm sang `DUP-04`** thay vì `DUP-03` như ý định ban đầu!
> </details>

---

# CHẶNG 3 — PHẦN III. BA CHIẾN LƯỢC SỬA LỖI LIFETIME & VŨ KHÍ SANITIZER

### 09. Chiến Lược 1 (Chuẩn Game Engine): Lưu Mã Định Danh `SpawnId` Dài Hạn, Mượn Con Trỏ `T*` Ngắn Hạn!

Khi danh sách sinh vật trên bản đồ liên tục sinh thêm (`push_back` gây dời địa chỉ) và liên tục dọn xác chết (`erase` / `Purge` gây trượt chỉ số `index`), vậy một tháp canh `Invader` muốn theo dõi đúng một con `Duplio` qua nhiều nhịp đêm thì phải giữ cái gì trong biến thành viên?

- Giữ **`BioHealth*`** dài hạn? Chết ngay khi `vector` cấp phát lại!
- Giữ **chỉ số `int index`** dài hạn? Bắn nhầm đồng đội ngay khi một con ở đầu mảng bị xóa làm các con phía sau trượt chỉ số!

Lời giải thanh lịch và bền vững nhất trong kiến trúc game là **tách danh tính (*Identity*) khỏi vị trí vật lý (*Memory Address*)**:

1. **Tại lớp Chủ sở hữu (`DuplioBroodPool`):**
   - Mỗi mục trong `std::vector<DuplioEntry>` gồm cặp `{ int spawnId; BioHealth health; }`.
   - `DuplioBroodPool` giữ bộ đếm `int nextSpawnId_{1};` **chỉ tăng chứ không bao giờ giảm hay cấp lại ID cũ** (`1, 2, 3, 4...`).
2. **Tại lớp Người mượn (`SafeSpotlightTracker`):**
   - Không giữ bất kỳ `BioHealth*` nào làm biến thành viên! Chỉ giữ **`int lockedSpawnId_{0};`** (`0` đóng vai trò "không có mục tiêu", y hệt `nullptr`!).
   - Một con số nguyên `lockedSpawnId_ = 1` **hoàn toàn miễn nhiễm** với mọi cuộc di cư RAM của `std::vector`!
3. **Tại khoảnh khắc hành động (`FireAtLockedTarget(DuplioBroodPool& pool)`):**
   - Ngay giây bóp cò, tháp hỏi bể ấp: `BioHealth* target{pool.FindAliveById(lockedSpawnId_)};`.
   - Con trỏ `target` này là **con trỏ mượn cực ngắn hạn (*short-lived borrow*)**: chỉ sống vỏn vẹn `5` dòng code bên trong hàm bắn (khi `pool` chắc chắn không `push_back` hay `erase` gì cả!), bắn xong là hủy biến cục bộ `target` ngay!
   - Nếu `DUP #1` đã tử trận hoặc đã bị dọn khỏi bể, `FindAliveById(1)` trả về **`nullptr`** → tháp tự biết mục tiêu đã biến mất, đặt `lockedSpawnId_ = 0` và kết thúc an toàn!

> [!TIP]
> **Chặn đứng luôn cả "Lỗi ABA" khét tiếng trong lập trình game!**
> *Lỗi ABA* xảy ra khi: Tháp canh nhắm kẻ địch ở ghế số `0` (`A`) → `A` chết và bị xóa (`B`) → Một sinh vật mới tinh vừa đẻ ra ngồi đúng vào lại ghế số `0` (trông lại giống `A`!) → Tháp canh nã đạn bắn oan lính mới sinh!
> Nhờ `nextSpawnId_` tăng đơn điệu không bao giờ tái sử dụng (`DUP-Old` mang `ID = 1`, `DUP-Newborn` ngồi lại ghế `0` nhưng mang `ID = 2`), tháp canh đang tìm `ID = 1` nhận được `nullptr` ngay lập tức — miễn nhiễm 100% với lỗi ABA! (Được kiểm chứng ở **`CA-07`** của Lab 02.)

---

### 10. Chiến Lược 2: Lấy Lại Tham Chiếu Sau Khi Sửa `vector` & Dùng `reserve()` Đúng Chỗ

Trong những hàm xử lý cục bộ ngắn (không cần tạo cả hệ thống `SpawnId`), nếu anh buộc phải vừa giữ con trỏ/tham chiếu tới phần tử cũ vừa thêm phần tử mới vào `std::vector`, hãy áp dụng **hai kỹ thuật sửa tại chỗ**:

#### Kỹ thuật A — Lấy lại địa chỉ (*Re-acquire*) ngay dòng dưới thao tác làm đổi `vector`

```cpp
// ❌ SAI: Giữ tham chiếu/con trỏ băng qua dòng push_back!
BioHealth& leader{brood[0]};
brood.push_back(BioHealth{"DUP-Reinforce", 60, 0}); // [T2] leader có thể đã TREO!
leader.RegenerateOnMycelium(10);                    // [T3] UB!

// ✅ SỬA ĐÚNG: Chỉ giữ chỉ số qua dòng push_back, hoặc lấy lại tham chiếu SAU khi push_back xong!
const std::size_t leaderIdx{0};
brood.push_back(BioHealth{"DUP-Reinforce", 60, 0}); // Cấp phát lại (nếu có) đã hoàn tất ở đây!
BioHealth& leaderAfter{brood[leaderIdx]};           // [T1 mới] Lấy địa chỉ ở ngôi nhà mới!
leaderAfter.RegenerateOnMycelium(10);               // Hợp lệ 100%!
```

#### Kỹ thuật B — Khóa cứng `vector` sau khi nạp xong (hoặc `reserve` với trần cố định có `assert`)

Nếu một danh sách có số lượng cố định trong suốt màn chơi — ví dụ bản đồ đêm có đúng `3` Hạch Rễ `MyceliumNode` được tạo một lần lúc tải màn và **không bao giờ thêm/xóa trong suốt trận**:
1. Hãy nạp đủ cả `3` phần tử vào `std::vector` **trước**.
2. Chỉ **sau khi** danh sách đã chốt sổ (không còn lệnh `push_back`/`erase`/`clear` nào nữa), các hệ thống khác mới được phép mượn `const BioHealth*` trỏ vào các Hạch Rễ đó.
3. Nếu biết trước trần tối đa tuyệt đối `kMaxNodes = 3`, gọi `nodes.reserve(kMaxNodes)` và đặt `assert(nodes.size() < nodes.capacity())` trước khi thêm để khóa cứng cam kết không cấp phát lại. *(Tuyệt đối không dùng `reserve(100)` kiểu cầu may cho danh sách đạn hay bào tử có thể vượt quá `100`!)*

---

### 11. Chiến Lược 3: Ưu Tiên Mượn Ngắn Hạn Qua Tham Số Hàm & Bẫy Sửa `vector` Ngược Từ Trong Vòng Lặp

Nhìn tổng thể kiến trúc, anh sẽ thấy một quy luật rất đẹp về độ an toàn của Borrower:
- **Mượn qua tham số hàm (`void HealUnit(BioHealth& unit)`)** gần như luôn an toàn tự nhiên, vì theo quy tắc ngăn xếp lời gọi hàm, đối tượng của người gọi bên ngoài luôn sống lâu hơn thời gian chạy của `HealUnit`.
- **Ngoại lệ duy nhất cần cảnh giác:** khi bên trong một vòng lặp duyệt `brood`, anh lại gọi một hàm (hoặc viết lệnh trực tiếp) **thêm/xóa phần tử vào chính `brood` đang được duyệt**!

```cpp
// ❌ BẪY NỔ VÒNG LẶP: Vừa duyệt range-for trên brood, vừa push_back vào chính brood!
for (auto& unit : brood) {
    if (unit.CurrentHp() >= 80) {
        brood.push_back(BioHealth{"DUP-Clone", 40, 0}); // Làm hỏng ngay iterator ẩn của vòng for!
    }
}
```
Vòng lặp `for (auto& unit : brood)` thực chất được trình biên dịch dịch thành cặp iterator giữ địa chỉ đầu và cuối của dải nhớ cũ. Ngay phát `push_back` đầu tiên làm `brood` dời nhà, chính vòng lặp `for` ở bước nhảy tiếp theo sẽ bước đi trên dải nhớ cũ đã chết!

**Mẫu sửa chuẩn "Cập nhật 2 Pha" (*Two-Phase Update*):**
- **Pha 1 (Đọc/Sửa phần tử hiện có, gom yêu cầu sinh mới ra danh sách tạm):** Duyệt `brood`, đẩy mọi cá thể con mới vào `std::vector<BioHealth> newbornClones{};` riêng biệt (`brood` hoàn toàn không đổi kích thước trong suốt vòng lặp!).
- **Pha 2 (Áp dụng thay đổi cấu trúc):** Sau khi vòng lặp duyệt kết thúc, mới nối toàn bộ `newbornClones` vào `brood`! (Anh sẽ thực hành mẫu này trong **Bài tập E**.)

---

### 12. Vũ Khí Tối Thượng Chống UB: Bật AddressSanitizer, UBSan & Kiểm Biên STL

Thay vì đoán mò xem code có vướng UB ẩn hay không, các trình biên dịch C++20 hiện đại đều tích hợp sẵn **Sanitizer** — lớp cảm biến cài trực tiếp vào mã máy để **biến mọi lỗi đọc vùng nhớ chết / vượt biên thành một bản báo cáo pháp y chính xác từng số dòng ngay lần chạy đầu tiên**!

| Môi trường phát triển | Cách bật chuẩn xác khi học & kiểm thử | Những lỗi bị bắt sống ngay tức khắc |
| :--- | :--- | :--- |
| **GCC / Clang** *(Linux, WSL, macOS, MinGW hỗ trợ ASan)* | Thêm vào lệnh biên dịch:<br>`-fsanitize=address,undefined -D_GLIBCXX_ASSERTIONS -fno-omit-frame-pointer -g` | • **`heap-use-after-free`**: dùng `T*`/`T&` sau khi `vector` cấp phát lại!<br>• **`stack-use-after-scope` / `return`**: dùng `T*`/`T&` ngoài scope `{}`!<br>• **`heap/stack-buffer-overflow`** + **`_GLIBCXX_ASSERTIONS`**: mọi pha vượt biên `vec[i]`!<br>• **`UBSan`**: gọi hàm trên `nullptr`, tràn số nguyên có dấu... |
| **Visual Studio 2022** *(Windows MSVC)* | 1. Để cấu hình **Debug** mặc định (đã bật sẵn *MSVC STL Debug Bounds Check* cho `std::vector`).<br>2. Bật thêm ASan: `Project Properties → C/C++ → General → Enable Address Sanitizer → Yes (/fsanitize=address)` rồi chạy `Ctrl + F5` / `F5`. | • Hộp thoại `Expression: vector subscript out of range` ngay dòng `vec[i]` vượt biên!<br>• Báo cáo `AddressSanitizer: heap-use-after-free` và `stack-use-after-scope` chỉ tận dòng `push_back` / dòng thoát scope gây lỗi! |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Trong `DuplioBroodPool` của Chiến lược 1 (Mục 09), vì sao khi một `Duplio` có `spawnId = 1` tử trận và bị xóa khỏi `vector`, cá thể mới ấp tiếp theo phải nhận `spawnId = 2` (từ bộ đếm `nextSpawnId_++`) chứ **không được** lấy `entries_.size() + 1` làm ID?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> Nếu dùng `entries_.size() + 1` làm ID: ban đầu có `1` con (`ID = 1`), khi nó bị xóa thì `size()` về `0`, con mới ấp lại nhận `0 + 1 = 1` (**trùng lại `ID = 1` của con đã chết**)! Một tháp canh cũ đang giữ `lockedSpawnId_ = 1` sẽ tưởng con mới sinh chính là mục tiêu cũ và bắn nhầm (*lỗi ABA*). Bộ đếm `nextSpawnId_++` chỉ tiến lên phía trước đảm bảo mỗi sinh mạng từng xuất hiện trong trận có một mã số duy nhất không bao giờ trùng lặp.
> </details>

---

# CHẶNG 4 — PHẦN IV. 4 HIỆN TRƯỜNG VỤ ÁN LIFETIME & VƯỢT BIÊN CHỤP X-QUANG BẰNG SANITIZER

*(Tất cả kết quả dưới đây đều được biên dịch và chạy thật trên GCC 13.3 x86-64 để anh thấy tận mắt sự khác biệt một trời một vực giữa "chạy chay tưởng êm" và "bật Sanitizer bắt tận tay"!)*

### 13. Hiện Trường 1 — `std::vector::push_back` Làm Hỏng Con Trỏ: Tắt ASan "Êm Ru", Bật ASan "Bắt Sống"!

Hãy xét chương trình 12 dòng ngắn gọn mô phỏng đúng sơ đồ Mục 05:

```cpp
int main() {
    std::vector<BioHealth> brood{};
    brood.push_back(BioHealth{"DUP-01", 80, 0});

    // [T1] Mượn địa chỉ phần tử 0 khi size == 1, capacity == 1
    BioHealth* danglingTarget{&brood[0]};

    // [T2] Ấp thêm cá thể thứ 2 -> vượt capacity -> dời nhà & GIẢI PHÓNG mảng cũ!
    brood.push_back(BioHealth{"DUP-02", 70, 0});

    // [T3] Đọc qua con trỏ cũ đã hết hiệu lực!
    std::cout << "HP doc qua con tro treo = " << danglingTarget->CurrentHp() << "\n";
    return 0;
}
```

#### Lần chạy A — Biên dịch bình thường KHÔNG bật Sanitizer (`g++ -std=c++20 ...`)
```text
HP doc qua con tro treo = 80
```
Chương trình kết thúc với mã thoát `0`, **không một lời cảnh báo, không hề sập**, thậm chí còn in ra đúng con số `80` còn sót lại trên vùng Heap vừa giải phóng! Đây chính là bằng chứng đanh thép nhất cho quy tắc của Bài 029: **"Chạy thử một lần thấy ra kết quả đúng KHÔNG BAO GIỜ là bằng chứng code an toàn!"**

#### Lần chạy B — Cùng file đó, thêm `-fsanitize=address,undefined -g`
```text
ERROR: AddressSanitizer: heap-use-after-free on address 0x506000000044
READ of size 4 at 0x506000000044 thread T0
    #0 in BioHealth::CurrentHp() const bio_health.cpp:78
    #1 in main verify_poa29_traps.cpp:18
0x506000000044 is located 36 bytes inside of 56-byte region [0x506000000020, 0x506000000058)
```
Ngay tức khắc, AddressSanitizer hú còi báo động **`heap-use-after-free`**: chỉ chính xác lệnh đọc `4 bytes` (`currentHp_` ở độ lệch `36 bytes`) nằm trong vùng nhớ `56 bytes` đã bị `brood.push_back` giải phóng ở dòng trên!

---

### 14. Hiện Trường 2 — Con Trỏ Sống Dai Hơn Scope Của Đối Tượng (`stack-use-after-scope`)

Khi một con trỏ bên ngoài giữ địa chỉ của một đối tượng cục bộ nằm trong cặp ngoặc `{ ... }` ngắn ngủi:

```cpp
const BioHealth* outerObserver{nullptr};
{
    BioHealth shortLivedScout{"DUP-ShortLived", 65, 10};
    outerObserver = &shortLivedScout; // [T1] Hợp lệ trong block này
} // [T2] ~BioHealth() hủy shortLivedScout!

if (outerObserver != nullptr) {       // Chốt nullptr bị qua mặt hoàn toàn!
    std::cout << outerObserver->CurrentHp() << "\n"; // [T3] UB!
}
```

Báo cáo pháp y thực tế của AddressSanitizer:
```text
ERROR: AddressSanitizer: stack-use-after-scope on address 0x7f79c43001a4
READ of size 4 at 0x7f79c43001a4 thread T0
    #0 in BioHealth::CurrentHp() const bio_health.cpp:78
    #1 in main verify_poa29_traps.cpp:31
Address 0x7f79c43001a4 is located in stack of thread T0 at offset 164 in frame
```
Chú ý tên lỗi khác hẳn Hiện trường 1: ở Hiện trường 1 là **`heap-use-after-free`** (vì các phần tử của `std::vector` nằm trên vùng nhớ động Heap), còn ở đây là **`stack-use-after-scope`** (vì `shortLivedScout` là biến cục bộ trên Stack vừa rời khỏi phạm vi `{}`)!

---

### 15. Hiện Trường 3 — Lỗi Lệch `1` Vượt Biên Vector (`i <= brood.size()`)

Chỉ một dấu `=` thừa trong vòng lặp chỉ số cổ điển:

```cpp
std::vector<BioHealth> brood{};
brood.push_back(BioHealth{"DUP-01", 80, 0});
brood.push_back(BioHealth{"DUP-02", 70, 0});

int totalHp{0};
for (int i{0}; i <= static_cast<int>(brood.size()); ++i) { // ❌ Lỗi off-by-one ở i == 2!
    totalHp += brood[static_cast<std::size_t>(i)].CurrentHp();
}
```

Cả hai lớp khiên của chúng ta đều bắt gọn lỗi này ngay lập tức:
1. **Khi bật kiểm biên thư viện chuẩn `-D_GLIBCXX_ASSERTIONS` (hoặc chế độ Debug trên Visual Studio):**
   ```text
   /usr/include/c++/13/bits/stl_vector.h:1128: ... operator[](size_type):
   Assertion '__n < this->size()' failed.
   ```
2. **Khi bật AddressSanitizer `-fsanitize=address`:**
   ```text
   ERROR: AddressSanitizer: heap-buffer-overflow on address 0x50b0000000d4
   READ of size 4 at 0x50b0000000d4 thread T0
   0x50b0000000d4 is located 36 bytes after 112-byte region [0x50b000000040, 0x50b0000000b0)
   ```
   ASan tính toán chính xác tới từng byte: `2` phần tử `BioHealth` chiếm vùng `112 bytes` hợp lệ; ở `i = 2`, lệnh đọc `CurrentHp()` nhảy vọt ra ngoài biên **`36 bytes` sau vùng hợp lệ** (`heap-buffer-overflow`)!

---

### 16. Hiện Trường 4 — Vừa Duyệt `for (auto& unit : brood)` Vừa `push_back` Vào Chính `brood`!

Đây là con bug tinh quái bậc nhất vì **nếu anh chỉ test qua loa với `1` con quái trong danh sách, đôi khi cả Sanitizer cũng chưa thấy đụng độ**, nhưng hễ vào trận thật có từ **`2` con quái trở lên** là nổ tan tành!

```cpp
std::vector<BioHealth> brood{};
brood.push_back(BioHealth{"DUP-Mother1", 90, 0});
brood.push_back(BioHealth{"DUP-Mother2", 85, 0});

// ❌ CẤM KỴ: Thay đổi kích thước của chính vector đang chạy range-for!
for (auto& unit : brood) {
    if (unit.CurrentHp() > 50) {
        brood.push_back(BioHealth{"DUP-Clone", 45, 0});
    }
}
```

**Vì sao test `1` phần tử có thể lọt, còn `2` phần tử nổ ngay?**
- Vòng lặp `for (auto& unit : brood)` giữ ngầm hai con trỏ `beginPtr` và `endPtr` trỏ vào dải nhớ ban đầu.
- Nếu ban đầu chỉ có `1` phần tử (`endPtr == beginPtr + 1`): lượt đầu `push_back` giải phóng dải cũ, rồi `++beginPtr` chạm luôn `endPtr` và thoát vòng lặp trước khi kịp đọc phần tử kế tiếp!
- Nhưng khi có `2` phần tử (`endPtr == beginPtr + 2`): lượt đầu (`Mother1`) gọi `push_back` làm giải phóng dải cũ; sang lượt thứ hai, `++beginPtr` chưa bằng `endPtr` nên vòng lặp giải tham chiếu `*beginPtr` để đọc `Mother2` trên **dải nhớ cũ đã bị đốt**!

Báo cáo của AddressSanitizer ở lượt thứ hai:
```text
ERROR: AddressSanitizer: heap-use-after-free on address 0x50b00000009c
READ of size 4 at 0x50b00000009c thread T0
    #0 in BioHealth::CurrentHp() const bio_health.cpp:78
    #1 in main c4_two.cpp:10
0x50b00000009c is located 92 bytes inside of 112-byte region [0x50b000000040, 0x50b0000000b0)
```

**Quy tắc bất khả xâm phạm khi duyệt container:** Trong suốt thân vòng lặp `for (auto& x : vec)` hoặc `for (const auto& x : vec)`, **tuyệt đối không gọi `push_back`, `emplace_back`, `insert`, `erase`, `pop_back`, `clear`, `resize` lên chính `vec` đó**! Luôn tách sang danh sách chờ rồi ghép ở Pha 2 sau vòng lặp (Mục 11).

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> Đọc 3 tên lỗi của AddressSanitizer: **(a) `heap-use-after-free`**, **(b) `stack-use-after-scope`**, **(c) `heap-buffer-overflow`**. Hãy ghép mỗi tên lỗi với đúng thủ phạm phổ biến nhất gây ra nó trong C++20 mà anh vừa học!
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> - **`(a) heap-use-after-free`:** Giữ `T*`/`T&`/iterator trỏ vào phần tử của `std::vector`, sau đó `vector` cấp phát lại (`push_back`/`reserve`/`resize`) làm giải phóng dải nhớ Heap cũ.
> - **`(b) stack-use-after-scope`:** Giữ `T*`/`T&` bên ngoài trỏ vào một biến cục bộ trên Stack đã đi qua dấu `}` kết thúc phạm vi của nó.
> - **`(c) heap-buffer-overflow`:** Truy cập `vec[i]` vượt ra ngoài biên `[0, vec.size() - 1]` trên vùng nhớ của `std::vector`.
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB: 2 CHƯƠNG TRÌNH C++20 SẠCH `100%` TRÊN CẢ DEBUG, RELEASE & SANITIZER

### 17. Lab 01 (1 File Độc Lập, `0%` UB): Quan Sát `std::vector` Đổi Địa Chỉ, Trượt Ghế Khi `erase` & Tra Cứu `SpawnId`

Làm thế nào để viết một chương trình thực nghiệm **chứng minh tận mắt `brood.data()` đã đổi sang địa chỉ RAM khác** sau `push_back` mà bản thân chương trình thực nghiệm **không phạm dù chỉ 1% Undefined Behavior** (chạy sạch bong dưới cả ASan lẫn UBSan)?

Mẹo chuẩn kỹ thuật hệ thống là dùng kiểu số nguyên không dấu **`std::uintptr_t`** (trong `<cstdint>`) để **chụp lại con số địa chỉ lúc mảng cũ còn sống hợp lệ**, rồi sau `push_back` chụp lại con số địa chỉ của mảng mới và so sánh hai con số nguyên đó — hoàn toàn không giữ hay giải tham chiếu bất kỳ con trỏ treo nào!

```cpp
// poa29_lab1_vector_invalidation_safe_demo.cpp
// Lab 01 - Bai 029: Quan sat an toan (0% UB) su dich chuyen dia chi cua std::vector
// khi push_back vuot capacity, bay don cho khi erase, va giai phap giu SpawnId ben vung.
#include <cstdint>
#include <iostream>
#include <string>
#include <vector>

struct TrackedDuplio {
    int spawnId{0};
    std::string callsign{};
    int hp{50};
};

const TrackedDuplio* FindBySpawnId(
    const std::vector<TrackedDuplio>& brood,
    int targetSpawnId) {
    for (const auto& entry : brood) {
        if (entry.spawnId == targetSpawnId) {
            return &entry;
        }
    }
    return nullptr;
}

int main() {
    std::cout << "=== CANH 1: Theo doi size, capacity va su doi nha cua std::vector ===\n";
    std::vector<TrackedDuplio> brood{};
    int relocationCount{0};

    brood.push_back(TrackedDuplio{1, "DUP-01", 80});
    std::uintptr_t prevBufferAddr{
        reinterpret_cast<std::uintptr_t>(brood.data())};
    std::cout << "  Sau sinh #1: size=" << brood.size() << "\n";

    for (int id{2}; id <= 6; ++id) {
        brood.push_back(TrackedDuplio{id, "DUP-0" + std::to_string(id), 80});
        const std::uintptr_t currentBufferAddr{
            reinterpret_cast<std::uintptr_t>(brood.data())};
        const bool moved{currentBufferAddr != prevBufferAddr};
        if (moved) {
            ++relocationCount;
        }
        std::cout << "  Sau sinh #" << id
                  << ": size=" << brood.size()
                  << " | Dia chi mang da doi? " << (moved ? "CO (Mang cu da bi HUY!)" : "KHONG")
                  << "\n";
        prevBufferAddr = currentBufferAddr;
    }
    std::cout << "  -> Tong so lan vector doi nha (lam hong moi T*/T& cu) >= 1: "
              << ((relocationCount >= 1) ? "DUNG" : "SAI") << "\n";

    std::cout << "\n=== CANH 2: Bay giu chi so index khi xoa phan tu o giua vector ===\n";
    // Truoc khi xoa: index 0 = DUP-01, index 1 = DUP-02, index 2 = DUP-03
    std::cout << "  Truoc erase(0): brood[1] la " << brood[1].callsign
              << " (spawnId=" << brood[1].spawnId << ")\n";
    brood.erase(brood.begin()); // Xoa DUP-01 -> moi phan tu phia sau truot len 1 o!
    std::cout << "  Sau   erase(0): brood[1] GIO LA " << brood[1].callsign
              << " (spawnId=" << brood[1].spawnId << " -> index=1 da tro NHAM ca the!)\n";

    std::cout << "\n=== CANH 3: Giu SpawnId va tra cuu con tro ngan han ngay luc can ===\n";
    const int lockedIdLost{1};   // DUP-01 da bi erase o Canh 2
    const int lockedIdAlive{2};  // DUP-02 da truot tu index 1 ve index 0 va doi nha nhieu lan

    const TrackedDuplio* pLost{FindBySpawnId(brood, lockedIdLost)};
    const TrackedDuplio* pAlive{FindBySpawnId(brood, lockedIdAlive)};

    std::cout << "  Tra cuu spawnId=1 (da xoa) : "
              << ((pLost == nullptr) ? "nullptr (An toan - phat hien muc tieu da mat!)" : pLost->callsign)
              << "\n";
    std::cout << "  Tra cuu spawnId=2 (con song): "
              << ((pAlive != nullptr) ? (pAlive->callsign + ", HP=" + std::to_string(pAlive->hp)) : "nullptr")
              << "\n";
    return 0;
}
```

---

### 18. Kết Quả Chạy Thực Tế Lab 01 (Khớp Nhau `100%` Trên Cả Debug, Release & ASan/UBSan)

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -fsanitize=address,undefined -D_GLIBCXX_ASSERTIONS -g \
    poa29_lab1_vector_invalidation_safe_demo.cpp -o lab1_san
./lab1_san
```

Kết quả xuất ra trên GCC 13.3 (chú ý quy luật nhân đôi sức chứa `1 → 2 → 4 → 8` của `libstdc++` khiến mảng dời nhà đúng ở các mốc sinh thứ `#2`, `#3` và `#5`!):

```text
=== CANH 1: Theo doi size, capacity va su doi nha cua std::vector ===
  Sau sinh #1: size=1
  Sau sinh #2: size=2 | Dia chi mang da doi? CO (Mang cu da bi HUY!)
  Sau sinh #3: size=3 | Dia chi mang da doi? CO (Mang cu da bi HUY!)
  Sau sinh #4: size=4 | Dia chi mang da doi? KHONG
  Sau sinh #5: size=5 | Dia chi mang da doi? CO (Mang cu da bi HUY!)
  Sau sinh #6: size=6 | Dia chi mang da doi? KHONG
  -> Tong so lan vector doi nha (lam hong moi T*/T& cu) >= 1: DUNG

=== CANH 2: Bay giu chi so index khi xoa phan tu o giua vector ===
  Truoc erase(0): brood[1] la DUP-02 (spawnId=2)
  Sau   erase(0): brood[1] GIO LA DUP-03 (spawnId=3 -> index=1 da tro NHAM ca the!)

=== CANH 3: Giu SpawnId va tra cuu con tro ngan han ngay luc can ===
  Tra cuu spawnId=1 (da xoa) : nullptr (An toan - phat hien muc tieu da mat!)
  Tra cuu spawnId=2 (con song): DUP-02, HP=80
```

---

### 19. Lab 02 (Project `5` File): Bể Ấp `DuplioBroodPool` (Owner) & Tháp Theo Dõi `SafeSpotlightTracker` (Borrower Qua `SpawnId`) + `16` Ca Kiểm Thử

Lab 02 giải quyết triệt để bài toán chiến trường động mà tháp canh dùng con trỏ thô của Bài 028 sẽ bị gãy nếu danh sách `Duplio` liên tục co giãn:
- **`bio_health.h` / `bio_health.cpp`:** Tái sử dụng nguyên vẹn lần thứ 4 liên tiếp từ Bài 026!
- **`DuplioBroodPool` (`brood_pool.h`/`.cpp`):** Đóng vai **Owner độc quyền** quản lý `std::vector<DuplioEntry>`, khóa kín biên giới bằng `EntryAt(index)` trả `nullptr` khi ngoài biên, cấp `spawnId` đơn điệu tăng không tái sử dụng, hỗ trợ dọn xác chết `PurgeFallenDuplios()` và cho mượn con trỏ ngắn hạn qua `FindAliveById(spawnId)`.
- **`SafeSpotlightTracker` (`brood_pool.h`/`.cpp`):** Đóng vai **Borrower an toàn** — giữ `int lockedSpawnId_{0}`, chịu được `25+` lần `vector` cấp phát lại liên tiếp, chịu được xóa phần tử trượt ghế, và miễn nhiễm hoàn toàn với lỗi ABA!

#### Tệp 1/5: `bio_health.h` *(Tái sử dụng nguyên vẹn từ Bài 026–028)*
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

#### Tệp 2/5: `bio_health.cpp` *(Tái sử dụng nguyên vẹn từ Bài 026–028)*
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

#### Tệp 3/5: `brood_pool.h`
```cpp
#pragma once

#include <string>
#include <vector>

#include "bio_health.h"

struct DuplioEntry {
    int spawnId{0};
    BioHealth health{};
};

// OWNER DUY NHAT cua toan bo cac ca the Duplio trong be ap:
// Quan ly std::vector<DuplioEntry>, cap ma spawnId tang dan khong tai su dung,
// va kiem bien chat che truoc moi truy xuat!
class DuplioBroodPool {
public:
    DuplioBroodPool() = default;

    // Ap ca the Duplio moi, tra ve ma dinh danh spawnId (>= 1) ben vung qua moi lan reallocation
    int SpawnDuplio(const std::string& callsign, int maxHp, int maxShield);

    // Don sach cac xac Duplio da 0 HP khoi vector, tra ve so luong da don
    int PurgeFallenDuplios();

    // Truy xuat theo chi so CO KIEM BIEN: tra nullptr neu index < 0 hoac index >= Count()
    const DuplioEntry* EntryAt(int index) const;

    // Muon con tro NGAN HAN theo spawnId:
    // FindAliveById chi tra con tro khac nullptr khi tim thay VA ca the con song (> 0 HP)
    BioHealth* FindAliveById(int spawnId);
    const BioHealth* FindById(int spawnId) const;

    int Count() const;
    int AliveCount() const;

private:
    void AssertInvariant() const;

    std::vector<DuplioEntry> entries_{};
    int nextSpawnId_{1};
};

// BORROWER AN TOAN: Thap den pha KHONG giu BioHealth* dai han xuyen qua cac pha thay doi vector,
// ma giu ma dinh danh lockedSpawnId_ va chi muon BioHealth* ngan han ngay khoanh khac bop co!
class SafeSpotlightTracker {
public:
    SafeSpotlightTracker(
        const std::string& turretId,
        int turretMaxHp,
        int turretMaxShield,
        int pulseDamage);

    bool LockTargetById(const DuplioBroodPool& pool, int candidateSpawnId);
    void ClearLock();

    // Tra cuu lai dia chi hien tai tu pool ngay luc ban; tu nha khoa neu muc tieu da chet/xoa!
    int FireAtLockedTarget(DuplioBroodPool& pool);

    DamageReport ReceiveCounterAttack(int rawDamage);

    const BioHealth& TurretHealth() const;
    bool HasLock() const;
    int LockedSpawnId() const;
    int PulseDamage() const;

private:
    void AssertInvariant() const;

    BioHealth turretHealth_;
    int lockedSpawnId_{0};
    int pulseDamage_{15};
};
```

#### Tệp 4/5: `brood_pool.cpp`
```cpp
#include "brood_pool.h"

#include <cassert>

namespace {

int SanitizePulseDamage(int pulseDamage) {
    return (pulseDamage < 1) ? 1 : pulseDamage;
}

}  // namespace

int DuplioBroodPool::SpawnDuplio(const std::string& callsign, int maxHp, int maxShield) {
    AssertInvariant();

    const int assignedId{nextSpawnId_};
    ++nextSpawnId_;

    const std::string resolvedTag{
        callsign.empty() ? ("DUP-#" + std::to_string(assignedId)) : callsign};
    entries_.push_back(DuplioEntry{assignedId, BioHealth{resolvedTag, maxHp, maxShield}});

    AssertInvariant();
    return assignedId;
}

int DuplioBroodPool::PurgeFallenDuplios() {
    AssertInvariant();

    std::vector<DuplioEntry> survivors{};
    survivors.reserve(entries_.size());
    int purged{0};

    for (const auto& entry : entries_) {
        if (entry.health.IsAlive()) {
            survivors.push_back(entry);
        } else {
            ++purged;
        }
    }

    entries_ = survivors;
    AssertInvariant();
    return purged;
}

const DuplioEntry* DuplioBroodPool::EntryAt(int index) const {
    if (index < 0 || index >= Count()) {
        return nullptr;
    }
    return &entries_[static_cast<std::size_t>(index)];
}

BioHealth* DuplioBroodPool::FindAliveById(int spawnId) {
    if (spawnId <= 0) {
        return nullptr;
    }
    for (auto& entry : entries_) {
        if (entry.spawnId == spawnId) {
            return entry.health.IsAlive() ? &entry.health : nullptr;
        }
    }
    return nullptr;
}

const BioHealth* DuplioBroodPool::FindById(int spawnId) const {
    if (spawnId <= 0) {
        return nullptr;
    }
    for (const auto& entry : entries_) {
        if (entry.spawnId == spawnId) {
            return &entry.health;
        }
    }
    return nullptr;
}

int DuplioBroodPool::Count() const {
    return static_cast<int>(entries_.size());
}

int DuplioBroodPool::AliveCount() const {
    int alive{0};
    for (const auto& entry : entries_) {
        if (entry.health.IsAlive()) {
            ++alive;
        }
    }
    return alive;
}

void DuplioBroodPool::AssertInvariant() const {
    assert(nextSpawnId_ >= 1 && "Invariant broken: nextSpawnId_ < 1");
    int prevId{0};
    for (const auto& entry : entries_) {
        assert(entry.spawnId > prevId && "Invariant broken: spawnIds must strictly increase");
        assert(entry.spawnId < nextSpawnId_ && "Invariant broken: spawnId >= nextSpawnId_");
        prevId = entry.spawnId;
    }
    (void)prevId;
}

SafeSpotlightTracker::SafeSpotlightTracker(
    const std::string& turretId,
    int turretMaxHp,
    int turretMaxShield,
    int pulseDamage)
    : turretHealth_{turretId.empty() ? std::string{"INV-Tracker"} : turretId,
                    turretMaxHp,
                    turretMaxShield},
      lockedSpawnId_{0},
      pulseDamage_{SanitizePulseDamage(pulseDamage)} {
    AssertInvariant();
}

bool SafeSpotlightTracker::LockTargetById(
    const DuplioBroodPool& pool,
    int candidateSpawnId) {
    AssertInvariant();
    if (!turretHealth_.IsAlive() || candidateSpawnId <= 0) {
        return false;
    }

    const BioHealth* candidate{pool.FindById(candidateSpawnId)};
    if (candidate == nullptr || !candidate->IsAlive()) {
        return false;
    }

    lockedSpawnId_ = candidateSpawnId;
    AssertInvariant();
    return true;
}

void SafeSpotlightTracker::ClearLock() {
    lockedSpawnId_ = 0;
    AssertInvariant();
}

int SafeSpotlightTracker::FireAtLockedTarget(DuplioBroodPool& pool) {
    AssertInvariant();
    if (!turretHealth_.IsAlive() || lockedSpawnId_ == 0) {
        return 0;
    }

    // Muon con tro NGAN HAN ngay tai thoi diem ban (pool khong thay doi cau truc trong ham nay!)
    BioHealth* target{pool.FindAliveById(lockedSpawnId_)};
    if (target == nullptr) {
        // Muc tieu da chet hoac da bi PurgeFallenDuplios xoa khoi vector -> nha khoa an toan!
        lockedSpawnId_ = 0;
        AssertInvariant();
        return 0;
    }

    const DamageReport dmg{target->ApplyDamage(pulseDamage_)};
    if (dmg.becameFatal || !target->IsAlive()) {
        lockedSpawnId_ = 0;
    }

    AssertInvariant();
    return dmg.shieldAbsorbed + dmg.hpLost;
}

DamageReport SafeSpotlightTracker::ReceiveCounterAttack(int rawDamage) {
    AssertInvariant();
    const DamageReport rep{turretHealth_.ApplyDamage(rawDamage)};
    if (!turretHealth_.IsAlive()) {
        lockedSpawnId_ = 0;
    }
    AssertInvariant();
    return rep;
}

const BioHealth& SafeSpotlightTracker::TurretHealth() const {
    return turretHealth_;
}

bool SafeSpotlightTracker::HasLock() const {
    return lockedSpawnId_ > 0;
}

int SafeSpotlightTracker::LockedSpawnId() const {
    return lockedSpawnId_;
}

int SafeSpotlightTracker::PulseDamage() const {
    return pulseDamage_;
}

void SafeSpotlightTracker::AssertInvariant() const {
    assert(lockedSpawnId_ >= 0 && "Invariant broken: negative lockedSpawnId_");
    assert(pulseDamage_ >= 1 && "Invariant broken: pulseDamage_ < 1");
    if (!turretHealth_.IsAlive()) {
        assert(lockedSpawnId_ == 0 && "Cross-invariant broken: dead turret keeps lock");
    }
}
```

#### Tệp 5/5: `ownership_test_suite.cpp`
```cpp
#include "bio_health.h"
#include "brood_pool.h"

#include <iostream>
#include <string>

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
    std::cout << "=== POA29 LAB 02: BO KIEM THU 16 CA OWNERSHIP, BOUNDS & DANGLING DEFENSE ===\n";
    TestSummary summary{};

    // CA-01: Kiem bien tren be rong (Count() == 0): EntryAt(0) va EntryAt(-1) tra nullptr an toan
    {
        const DuplioBroodPool emptyPool{};
        VerifyCase(
            summary,
            "CA-01",
            "Be rong: EntryAt(0), EntryAt(-1), FindById(1) deu tra nullptr (0% UB vuot bien)",
            emptyPool.Count() == 0
                && emptyPool.EntryAt(0) == nullptr
                && emptyPool.EntryAt(-1) == nullptr
                && emptyPool.FindById(1) == nullptr);
    }

    // CA-02: Kiem bien sat mep tren be 2 phan tu: index -1 va index 2 (== Count) tra nullptr
    {
        DuplioBroodPool pool{};
        const int id1{pool.SpawnDuplio("DUP-01", 80, 10)};
        const int id2{pool.SpawnDuplio("DUP-02", 70, 0)};
        VerifyCase(
            summary,
            "CA-02",
            "Be 2 phan tu: EntryAt(0..1) hop le, EntryAt(-1) va EntryAt(2) tra nullptr",
            id1 == 1
                && id2 == 2
                && pool.EntryAt(0) != nullptr
                && pool.EntryAt(1) != nullptr
                && pool.EntryAt(-1) == nullptr
                && pool.EntryAt(2) == nullptr);
    }

    // CA-03: FindAliveById tu choi spawnId <= 0, ID la, va ID cua ca the da 0 HP
    {
        DuplioBroodPool pool{};
        const int id1{pool.SpawnDuplio("DUP-01", 30, 0)};
        BioHealth* p1{pool.FindAliveById(id1)};
        if (p1 != nullptr) {
            p1->ApplyDamage(30); // dua ve 0 HP
        }
        VerifyCase(
            summary,
            "CA-03",
            "Ca the 0 HP: FindAliveById tra nullptr, nhung FindById van doc duoc xac 0 HP",
            pool.FindAliveById(0) == nullptr
                && pool.FindAliveById(99) == nullptr
                && pool.FindAliveById(id1) == nullptr
                && pool.FindById(id1) != nullptr
                && !pool.FindById(id1)->IsAlive());
    }

    // CA-04: SafeSpotlightTracker tu choi khoa ID khong ton tai hoac ID da tu tran
    {
        DuplioBroodPool pool{};
        const int idDead{pool.SpawnDuplio("DUP-Dead", 20, 0)};
        pool.FindAliveById(idDead)->ApplyDamage(20);

        SafeSpotlightTracker tracker{"INV-T01", 100, 20, 15};
        const bool lockZero{tracker.LockTargetById(pool, 0)};
        const bool lockGhost{tracker.LockTargetById(pool, 42)};
        const bool lockDead{tracker.LockTargetById(pool, idDead)};
        VerifyCase(
            summary,
            "CA-04",
            "Tracker tu choi khoa ID=0, ID=42 khong ton tai, va ID ca the 0 HP",
            !lockZero && !lockGhost && !lockDead && !tracker.HasLock());
    }

    // CA-05: CHUNG MINH CHONG REALLOCATION: Khoa DUP #1 roi ap them 25 Duplio buoc vector doi nha nhieu lan!
    {
        DuplioBroodPool pool{};
        const int firstId{pool.SpawnDuplio("DUP-First-Long-Name-Over-SSO-Buffer", 90, 10)};

        SafeSpotlightTracker tracker{"INV-Heavy", 120, 0, 25};
        const bool locked{tracker.LockTargetById(pool, firstId)};

        // Ap lien tiep 25 ca the moi -> std::vector chac chan reallocation nhieu dot!
        for (int i{0}; i < 25; ++i) {
            pool.SpawnDuplio("DUP-Wave-" + std::to_string(i), 60, 0);
        }

        // Ban sau 25 lan push_back: phai ban TRUNG DUP #1 o vung nho moi, ASan sach 100%!
        const int dealt{tracker.FireAtLockedTarget(pool)}; // -10 shield, -15 HP -> con 75 HP
        const BioHealth* checkFirst{pool.FindById(firstId)};
        VerifyCase(
            summary,
            "CA-05",
            "Sau 25 lan SpawnDuplio gay reallocation, Tracker van ban trung DUP #1 (90->75 HP)",
            locked
                && dealt == 25
                && checkFirst != nullptr
                && checkFirst->CurrentHp() == 75
                && tracker.LockedSpawnId() == firstId);
    }

    // CA-06: CHUNG MINH CHONG TRUOT CHI SO KHI XOA: Xoa DUP #1 & #2, Tracker khoa DUP #3 van ban dung #3!
    {
        DuplioBroodPool pool{};
        const int id1{pool.SpawnDuplio("DUP-01", 20, 0)};
        const int id2{pool.SpawnDuplio("DUP-02", 20, 0)};
        const int id3{pool.SpawnDuplio("DUP-03", 80, 0)};

        SafeSpotlightTracker tracker{"INV-Sniper", 100, 0, 30};
        tracker.LockTargetById(pool, id3);

        // DUP-01 va DUP-02 tu tran va bi Purge khoi vector -> DUP-03 truot tu index 2 ve index 0!
        pool.FindAliveById(id1)->ApplyDamage(20);
        pool.FindAliveById(id2)->ApplyDamage(20);
        const int purged{pool.PurgeFallenDuplios()};

        const int dealt{tracker.FireAtLockedTarget(pool)}; // DUP-03: 80 -> 50 HP
        VerifyCase(
            summary,
            "CA-06",
            "Purge 2 xac dau mang lam DUP-03 truot ve index 0, Tracker van ban dung DUP-03 (50 HP)",
            purged == 2
                && pool.Count() == 1
                && pool.EntryAt(0)->spawnId == id3
                && dealt == 30
                && pool.FindById(id3)->CurrentHp() == 50);
    }

    // CA-07: CHUNG MINH CHONG LOI ABA: DUP #1 bi xoa, DUP #2 moi sinh ngoi dung ghe index 0 cu!
    {
        DuplioBroodPool pool{};
        const int idOld{pool.SpawnDuplio("DUP-Old", 25, 0)};

        SafeSpotlightTracker tracker{"INV-ABA", 100, 0, 20};
        tracker.LockTargetById(pool, idOld);

        // DUP-Old chet va bi don sach khoi vector
        pool.FindAliveById(idOld)->ApplyDamage(25);
        pool.PurgeFallenDuplios();

        // Ap ca the moi: ngoi vao index 0 (va dung lai vung nho vector), nhung mang spawnId = 2!
        const int idNew{pool.SpawnDuplio("DUP-Newborn", 70, 0)};

        // Tracker cu (dang giu lockedSpawnId_ = 1) bop co: PHAI nhan ra #1 da mat, KHONG ban nham #2!
        const int dealt{tracker.FireAtLockedTarget(pool)};
        VerifyCase(
            summary,
            "CA-07",
            "Chong loi ABA: DUP-Old(#1) bi xoa, DUP-Newborn(#2) ngoi index 0 KHONG bi ban nham",
            idNew == 2
                && dealt == 0
                && !tracker.HasLock()
                && pool.FindById(idNew)->CurrentHp() == 70);
    }

    // CA-08: Phat ban ket lieu muc tieu -> Tracker tu dong nha khoa lockedSpawnId_ = 0
    {
        DuplioBroodPool pool{};
        const int id1{pool.SpawnDuplio("DUP-Fragile", 20, 0)};
        SafeSpotlightTracker tracker{"INV-T08", 100, 0, 35};
        tracker.LockTargetById(pool, id1);

        const int dealt{tracker.FireAtLockedTarget(pool)};
        VerifyCase(
            summary,
            "CA-08",
            "Ket lieu muc tieu ve 0 HP tu dong reset LockedSpawnId() ve 0",
            dealt == 20 && !tracker.HasLock() && pool.AliveCount() == 0);
    }

    // CA-09: Hai Tracker cung khoa 1 spawnId -> tracker 1 ha guc, tracker 2 phat hien va tu nha khoa!
    {
        DuplioBroodPool pool{};
        const int targetId{pool.SpawnDuplio("DUP-Shared", 40, 0)};
        SafeSpotlightTracker t1{"INV-A", 100, 0, 25};
        SafeSpotlightTracker t2{"INV-B", 100, 0, 25};
        t1.LockTargetById(pool, targetId);
        t2.LockTargetById(pool, targetId);

        const int d1{t1.FireAtLockedTarget(pool)}; // con 15 HP
        const int d2{t2.FireAtLockedTarget(pool)}; // mat not 15 HP -> 0 HP, t2 nha khoa
        const int d1Again{t1.FireAtLockedTarget(pool)}; // t1 thay 0 HP -> tra 0 va tu nha khoa!
        VerifyCase(
            summary,
            "CA-09",
            "2 Tracker cung khoa #1: t2 ket lieu, t1 ban nhip sau tra 0 va tu nha khoa",
            d1 == 25 && d2 == 15 && d1Again == 0 && !t1.HasLock() && !t2.HasLock());
    }

    // CA-10: ClearLock chu dong ngat theo doi ma khong anh huong Duplio trong pool
    {
        DuplioBroodPool pool{};
        const int id1{pool.SpawnDuplio("DUP-Safe", 60, 0)};
        SafeSpotlightTracker tracker{"INV-T10", 100, 0, 20};
        tracker.LockTargetById(pool, id1);
        tracker.ClearLock();
        const int dealt{tracker.FireAtLockedTarget(pool)};
        VerifyCase(
            summary,
            "CA-10",
            "ClearLock dua LockedSpawnId() ve 0, FireAtLockedTarget tra 0, Duplio nguyen 60 HP",
            !tracker.HasLock() && dealt == 0 && pool.FindById(id1)->CurrentHp() == 60);
    }

    // CA-11: Thap canh bi pha huy (0 HP) tu dong xoa lockedSpawnId_ va cam khoa lai
    {
        DuplioBroodPool pool{};
        const int id1{pool.SpawnDuplio("DUP-01", 80, 0)};
        SafeSpotlightTracker tracker{"INV-Doomed", 40, 10, 20};
        tracker.LockTargetById(pool, id1);

        tracker.ReceiveCounterAttack(60); // 0 HP
        const bool relock{tracker.LockTargetById(pool, id1)};
        const int dealt{tracker.FireAtLockedTarget(pool)};
        VerifyCase(
            summary,
            "CA-11",
            "Tracker 0 HP tu dong xoa khoa, cam LockTargetById va cam FireAtLockedTarget",
            !tracker.TurretHealth().IsAlive() && !tracker.HasLock() && !relock && dealt == 0);
    }

    // CA-12: PurgeFallenDuplios tren be khong co ai chet giu nguyen thu tu va so luong
    {
        DuplioBroodPool pool{};
        pool.SpawnDuplio("DUP-01", 50, 0);
        pool.SpawnDuplio("DUP-02", 60, 0);
        const int purged{pool.PurgeFallenDuplios()};
        VerifyCase(
            summary,
            "CA-12",
            "PurgeFallenDuplios khi tat ca con song tra 0 va giu nguyen Count() == 2",
            purged == 0 && pool.Count() == 2 && pool.AliveCount() == 2);
    }

    // CA-13: PurgeFallenDuplios khi tat ca deu tu tran dua Count() ve 0, nextSpawnId van tang tiep
    {
        DuplioBroodPool pool{};
        const int id1{pool.SpawnDuplio("DUP-01", 10, 0)};
        const int id2{pool.SpawnDuplio("DUP-02", 10, 0)};
        pool.FindAliveById(id1)->ApplyDamage(10);
        pool.FindAliveById(id2)->ApplyDamage(10);
        const int purged{pool.PurgeFallenDuplios()};
        const int id3{pool.SpawnDuplio("DUP-03", 50, 0)};
        VerifyCase(
            summary,
            "CA-13",
            "Don sach ca be ve 0 phan tu, ca the ap moi tiep theo nhan spawnId = 3 (khong trung 1, 2)",
            purged == 2 && pool.Count() == 1 && id3 == 3);
    }

    // CA-14: Doi muc tieu tu #1 sang #2 giua cac dot sinh quan
    {
        DuplioBroodPool pool{};
        const int id1{pool.SpawnDuplio("DUP-01", 80, 0)};
        const int id2{pool.SpawnDuplio("DUP-02", 80, 0)};
        SafeSpotlightTracker tracker{"INV-Switch", 100, 0, 15};

        tracker.LockTargetById(pool, id1);
        tracker.FireAtLockedTarget(pool); // #1 -> 65
        pool.SpawnDuplio("DUP-03", 80, 0);
        tracker.LockTargetById(pool, id2);
        tracker.FireAtLockedTarget(pool); // #2 -> 65
        VerifyCase(
            summary,
            "CA-14",
            "Chuyen khoa tu #1 sang #2 xuyen qua dot Spawn #3: ca #1 va #2 deu con dung 65 HP",
            pool.FindById(id1)->CurrentHp() == 65 && pool.FindById(id2)->CurrentHp() == 65);
    }

    // CA-15: Vong doi doc lap: Pool (Owner) bi huy trong scope con, Tracker ben ngoai van an toan
    {
        SafeSpotlightTracker outerTracker{"INV-Outer", 100, 0, 20};
        {
            DuplioBroodPool localPool{};
            const int id1{localPool.SpawnDuplio("DUP-TempPool", 70, 0)};
            outerTracker.LockTargetById(localPool, id1);
        }
        DuplioBroodPool freshPool{};
        const int dealtOnFresh{outerTracker.FireAtLockedTarget(freshPool)};
        VerifyCase(
            summary,
            "CA-15",
            "Tracker chi giu int spawnId nen khi localPool huy khong gay dangling pointer",
            dealtOnFresh == 0 && !outerTracker.HasLock());
    }

    // CA-16: Ap Duplio voi chuoi rong tu dong sinh ten mac dinh DUP-#id hop le
    {
        DuplioBroodPool pool{};
        const int id1{pool.SpawnDuplio("", 55, 5)};
        const BioHealth* unit{pool.FindById(id1)};
        VerifyCase(
            summary,
            "CA-16",
            "SpawnDuplio voi ten rong tu gan callsign 'DUP-#1' thoa bat bien BioHealth",
            unit != nullptr && unit->OwnerTag() == "DUP-#1" && unit->CurrentHp() == 55);
    }

    std::cout << "----------------------------------------------------------------------\n";
    std::cout << "KET QUA: " << summary.passed << "/"
              << (summary.passed + summary.failed) << " PASS\n";
    return (summary.failed == 0) ? 0 : 1;
}
```

---

### 20. Lệnh Build Kiểm Chứng 3 Chế Độ (Debug · Release · Sanitizer) & Kết Quả `16/16 PASS`

```bash
# 1. Debug (-g, assert bật):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g bio_health.cpp brood_pool.cpp ownership_test_suite.cpp -o lab2_dbg

# 2. Release (-O2 -DNDEBUG, tối ưu hóa tối đa):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 -DNDEBUG bio_health.cpp brood_pool.cpp ownership_test_suite.cpp -o lab2_rel

# 3. Sanitizer + STL Bounds Check (pháp y bộ nhớ trực tiếp lúc chạy):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -fsanitize=address,undefined -D_GLIBCXX_ASSERTIONS -g \
    bio_health.cpp brood_pool.cpp ownership_test_suite.cpp -o lab2_san
./lab2_san
```

Kết quả chạy thực tế trên GCC 13.3 (cả 3 bản Debug, Release và Sanitizer đều đạt **`16/16 PASS`**, `0` cảnh báo ASan/UBSan, `diff` khớp nhau `100%`):

```text
=== POA29 LAB 02: BO KIEM THU 16 CA OWNERSHIP, BOUNDS & DANGLING DEFENSE ===
  [PASS] CA-01: Be rong: EntryAt(0), EntryAt(-1), FindById(1) deu tra nullptr (0% UB vuot bien)
  [PASS] CA-02: Be 2 phan tu: EntryAt(0..1) hop le, EntryAt(-1) va EntryAt(2) tra nullptr
  [PASS] CA-03: Ca the 0 HP: FindAliveById tra nullptr, nhung FindById van doc duoc xac 0 HP
  [PASS] CA-04: Tracker tu choi khoa ID=0, ID=42 khong ton tai, va ID ca the 0 HP
  [PASS] CA-05: Sau 25 lan SpawnDuplio gay reallocation, Tracker van ban trung DUP #1 (90->75 HP)
  [PASS] CA-06: Purge 2 xac dau mang lam DUP-03 truot ve index 0, Tracker van ban dung DUP-03 (50 HP)
  [PASS] CA-07: Chong loi ABA: DUP-Old(#1) bi xoa, DUP-Newborn(#2) ngoi index 0 KHONG bi ban nham
  [PASS] CA-08: Ket lieu muc tieu ve 0 HP tu dong reset LockedSpawnId() ve 0
  [PASS] CA-09: 2 Tracker cung khoa #1: t2 ket lieu, t1 ban nhip sau tra 0 va tu nha khoa
  [PASS] CA-10: ClearLock dua LockedSpawnId() ve 0, FireAtLockedTarget tra 0, Duplio nguyen 60 HP
  [PASS] CA-11: Tracker 0 HP tu dong xoa khoa, cam LockTargetById va cam FireAtLockedTarget
  [PASS] CA-12: PurgeFallenDuplios khi tat ca con song tra 0 va giu nguyen Count() == 2
  [PASS] CA-13: Don sach ca be ve 0 phan tu, ca the ap moi tiep theo nhan spawnId = 3 (khong trung 1, 2)
  [PASS] CA-14: Chuyen khoa tu #1 sang #2 xuyen qua dot Spawn #3: ca #1 va #2 deu con dung 65 HP
  [PASS] CA-15: Tracker chi giu int spawnId nen khi localPool huy khong gay dangling pointer
  [PASS] CA-16: SpawnDuplio voi ten rong tu gan callsign 'DUP-#1' thoa bat bien BioHealth
----------------------------------------------------------------------
KET QUA: 16/16 PASS
```

---

# CHẶNG 6 — PHẦN VI & VII. PHỐI HỢP AI, 8 BÀI TẬP THỰC CHIẾN & CHECKLIST

### 21. Quy Trình Phối Hợp AI Ở Bài 029: Tìm Đúng Mốc `T2` Và Sửa Bằng Sanitizer

Theo đúng đề cương: *"AI đưa ví dụ nhỏ có địa chỉ hết hiệu lực; anh xác định thời điểm sai và sửa cách giữ hoặc lấy lại tham chiếu. Dùng sanitizer nếu toolchain hỗ trợ."*

1. **Prompt yêu cầu bài tập chẩn đoán từ AI:**
   > *"Hãy viết cho tôi 2 đoạn code C++20 ngắn (~20 dòng/đoạn) dùng `std::vector<BioHealth>` và con trỏ/tham chiếu trong bối cảnh Prototype of Devourer, mỗi đoạn cài sẵn 1 lỗi địa chỉ hết hiệu lực tinh vi (biên dịch không báo lỗi, chạy thường có thể không crash). Đừng giải thích lỗi ở đâu để tôi tự chỉ ra 3 mốc `T1`, `T2`, `T3`, chạy AddressSanitizer kiểm chứng và tự sửa."*
2. **Quy trình 4 bước giải án của anh:**
   - **Bước 1:** Chỉ tay vào đúng dòng **`T1`** (lấy địa chỉ), dòng **`T2`** (sự kiện hủy / cấp phát lại / trượt ghế), và dòng **`T3`** (truy cập UB).
   - **Bước 2:** Chạy với `-fsanitize=address,undefined` (hoặc `/fsanitize=address` trên Visual Studio) xem Sanitizer có chỉ đúng hai dòng `T2` (`freed here`) và `T3` (`READ/WRITE here`) như anh dự đoán không!
   - **Bước 3:** Chọn đúng thuốc chữa: nếu cùng hàm ngắn → lấy lại tham chiếu sau khi sửa `vector` (Mục 10); nếu xuyên nhiều nhịp/nhiều đối tượng → đổi sang lưu `SpawnId` (Mục 09); nếu đang trong vòng lặp → tách cập nhật 2 pha (Mục 11).
   - **Bước 4:** Chạy lại với Sanitizer tới khi `0` lỗi!

**Checklist 6 câu hỏi kiểm định Ownership khi review code:**
- [ ] Với mỗi đối tượng, ai là **Owner** duy nhất chịu trách nhiệm hủy nó?
- [ ] Có biến con trỏ/tham chiếu nào giữ địa chỉ phần tử của `std::vector` băng qua một lời gọi `push_back`, `emplace_back`, `erase`, `pop_back`, `clear` hay `resize` không?
- [ ] Có vòng lặp `for (auto& x : vec)` nào tự gọi hàm thêm/xóa phần tử vào chính `vec` không?
- [ ] Mọi phép truy cập chỉ số `vec[i]` đã được chứng minh `0 <= i < vec.size()` chưa (nhất là ca `vec.empty()` và chỉ số `-1`)?
- [ ] Có con trỏ thành viên nào trỏ tới biến cục bộ ở phạm vi ngắn hơn đối tượng chứa con trỏ không?
- [ ] Bộ ca thử đã được chạy qua ít nhất một lần với **AddressSanitizer** bật chưa?

---

### 22. Hệ Thống 8 Bài Tập Thực Chiến

#### Bài A — Vẽ Sơ Đồ `T1 → T2 → T3` Cho Hai Hiện Trường Ngắn

Với mỗi đoạn code dưới đây, hãy ghi rõ **dòng nào là `T1`, dòng nào là `T2` (cơ chế gì xảy ra), dòng nào là `T3`**, và nêu tên lỗi mà AddressSanitizer sẽ báo:

```cpp
// Đoạn 1:
std::vector<BioHealth> nodes{};
nodes.push_back(BioHealth{"NODE-A", 300, 0});
const BioHealth& anchor{nodes[0]};                    // (1a)
nodes.push_back(BioHealth{"NODE-B", 300, 0});         // (1b)
std::cout << anchor.CurrentHp() << "\n";              // (1c)

// Đoạn 2:
const std::string* tagPtr{nullptr};
{
    Duplio tempScout{"DUP-Long-Name-Over-15-Chars", 70, 10, 120, 1};
    tagPtr = &tempScout.Health().OwnerTag();          // (2a)
}                                                     // (2b)
std::cout << *tagPtr << "\n";                         // (2c)
```

<details>
<summary>✅ Đáp án Bài A</summary>

- **Đoạn 1:**
  - **`T1` = `(1a)`:** Tham chiếu `anchor` gắn vào địa chỉ phần tử `nodes[0]` khi `size == 1, capacity == 1`.
  - **`T2` = `(1b)`:** `push_back` vượt `capacity`, `std::vector` cấp phát mảng Heap mới, chép `NODE-A` sang chỗ mới và **giải phóng mảng Heap cũ** → `anchor` hóa *dangling reference*!
  - **`T3` = `(1c)`:** Đọc `anchor.CurrentHp()` trên vùng Heap đã giải phóng → ASan báo **`heap-use-after-free`**.
- **Đoạn 2:**
  - **`T1` = `(2a)`:** `tagPtr` lưu địa chỉ của thành viên `ownerTag_` nằm bên trong subobject `health_` của `tempScout`.
  - **`T2` = `(2b)`:** Ra khỏi dấu `}`, `~Duplio()` kéo `~BioHealth()` và `~basic_string()` hủy toàn bộ `tempScout` trên Stack!
  - **`T3` = `(2c)`:** Giải tham chiếu `*tagPtr` đọc đối tượng `std::string` trên Stack đã rời scope → ASan báo **`stack-use-after-scope`**.
</details>

---

#### Bài B — Bẫy "Xóa Đuôi Tưởng Vô Hại" (`pop_back` & `clear`)

Đoạn code dưới đây **không hề gây cấp phát lại (*no reallocation*)** vì đã `reserve(4)` từ đầu và chỉ gọi `pop_back()`. Nó có an toàn không? Giải thích tại sao!

```cpp
std::vector<BioHealth> squad{};
squad.reserve(4);
squad.push_back(BioHealth{"DUP-01", 80, 0});
squad.push_back(BioHealth{"DUP-02", 60, 0});

BioHealth* firstPtr{&squad[0]};
BioHealth* lastPtr{&squad[1]};

squad.pop_back();

std::cout << firstPtr->CurrentHp() << "\n"; // Dòng X
std::cout << lastPtr->CurrentHp() << "\n";  // Dòng Y
```

<details>
<summary>✅ Đáp án Bài B</summary>

- **Dòng X (`firstPtr`) AN TOÀN:** `pop_back()` không cấp phát lại mảng và không xê dịch các phần tử đứng trước phần tử cuối, nên `squad[0]` vẫn sống nguyên tại địa chỉ cũ.
- **Dòng Y (`lastPtr`) LÀ UNDEFINED BEHAVIOR!** Dù vùng đệm `capacity = 4` của `squad` chưa bị trả về cho hệ điều hành, `squad.pop_back()` **đã gọi trực tiếp destructor `~BioHealth()` lên phần tử `squad[1]`**! Theo chuẩn C++ (Bài 026, Mục 02), ngay khoảnh khắc destructor bắt đầu chạy, **vòng đời của đối tượng tại `lastPtr` đã chấm dứt** — mọi truy cập vào `lastPtr` sau đó là UB!
</details>

---

#### Bài C — Săn 3 Lỗi Vượt Biên Tinh Vi

Mỗi đoạn dưới đây chứa đúng **một lỗi vượt biên (*out-of-bounds*)**. Hãy chỉ ra đầu vào nào kích nổ lỗi và sửa lại cho kín kẽ:

```cpp
// (1)
const BioHealth* GetLeader(const std::vector<BioHealth>& squad) {
    return &squad[0];
}

// (2)
int SumSquadHp(const std::vector<BioHealth>& squad) {
    int sum{0};
    for (std::size_t i{squad.size()}; i >= 0; --i) { // Muốn duyệt ngược từ cuối về đầu!
        if (i < squad.size()) {
            sum += squad[i].CurrentHp();
        }
    }
    return sum;
}

// (3)
int FindByTag(const std::vector<BioHealth>& squad, const std::string& tag); // Không thấy trả -1
void BoostUnit(std::vector<BioHealth>& squad, const std::string& tag) {
    const int idx{FindByTag(squad, tag)};
    squad[static_cast<std::size_t>(idx)].RegenerateOnMycelium(20);
}
```

<details>
<summary>✅ Đáp án Bài C</summary>

1. **Bể rỗng (`squad.empty()`):** Khi `squad` có `0` phần tử, `&squad[0]` đã vượt biên gây UB! **Sửa:** `return squad.empty() ? nullptr : &squad[0];`.
2. **Tràn ngược số không dấu `std::size_t` + vòng lặp vô tận:** `std::size_t` không bao giờ âm nên `i >= 0` **luôn đúng vĩnh viễn**! Khi `i = 0` chạy `--i`, `i` quấn vòng lên `18446744073709551615`! **Sửa:** dùng kiểu có dấu cho chỉ số lùi: `for (int i{static_cast<int>(squad.size()) - 1}; i >= 0; --i) { sum += squad[static_cast<std::size_t>(i)].CurrentHp(); }`.
3. **Quên kiểm tra `idx < 0` khi không tìm thấy `tag`:** `-1` ép sang `std::size_t` thành số khổng lồ đánh văng khỏi mảng! **Sửa:** `if (idx < 0) { return; }` trước khi truy cập `squad[...]`.
</details>

---

#### Bài D — AI Code Review: Hàm "Hồi Máu Rồi Ấp Viện Binh" Bị Treo Tham Chiếu

AI viết hàm hỗ trợ tại Hạch Rễ như sau. Hãy chỉ ra lỗi lifetime và viết lại bản sửa gọn nhất:

```cpp
void HealLeaderAndSpawnBackup(std::vector<BioHealth>& squad) {
    if (squad.empty()) {
        return;
    }
    BioHealth& leader{squad[0]};
    if (leader.CurrentHp() < 40) {
        // Khi đội trưởng nguy kịch, Hạch Rễ lập tức ấp 1 lính hộ vệ rồi hồi máu cho đội trưởng:
        squad.push_back(BioHealth{"DUP-Guard", 70, 20});
        leader.RegenerateOnMycelium(25);
    }
}
```

<details>
<summary>✅ Đáp án Bài D</summary>

- **Lỗi:** `squad.push_back(...)` nằm **giữa** thời điểm lấy tham chiếu `leader{squad[0]}` (`T1`) và thời điểm gọi `leader.RegenerateOnMycelium(25)` (`T3`). Nếu trước đó `squad.size() == squad.capacity()`, `push_back` làm `leader` hóa tham chiếu treo ngay tại dòng `push_back`!
- **Hai cách sửa chuẩn và cực gọn:**
  - **Cách 1 (Đổi thứ tự thao tác):** Gọi `leader.RegenerateOnMycelium(25);` **trước**, rồi mới gọi `squad.push_back(...)` ở dòng cuối cùng khi không còn dùng `leader` nữa!
  - **Cách 2 (Truy cập lại qua `squad[0]` sau `push_back`):** Sau dòng `squad.push_back(...)`, gọi trực tiếp `squad[0].RegenerateOnMycelium(25);` trên dải nhớ mới.
</details>

---

#### Bài E — Sửa Cơ Chế "Phân Bào Bào Tử" Bằng Mẫu Cập Nhật 2 Pha (*Two-Phase Update*)

Trong *Prototype of Devourer*, mỗi cá thể `Duplio` đang khỏe mạnh (`CurrentHp() >= 80`) khi đi qua suối sinh khối sẽ thực hiện **phân bào**: tự hi sinh `20 HP` (`ApplyDamage(20)`) để tách ra một cá thể con mới có tên `<OwnerTag>-Clone`, `40/40 HP`, `0 Shield` nối vào cuối đàn `squad`.

Hãy viết hàm `void SplitMatureDupliosTwoPhase(std::vector<BioHealth>& squad)` hoàn toàn sạch dưới AddressSanitizer (không sửa kích thước `squad` trong lúc đang duyệt `range-for`), và dự đoán danh sách đầu ra khi đầu vào gồm `{"DUP-Alpha", 90, 0}`, `{"DUP-Weak", 50, 0}`, `{"DUP-Beta", 80, 0}`.

<details>
<summary>✅ Đáp án Bài E (đã kiểm chứng sạch 100% dưới ASan/UBSan)</summary>

```cpp
void SplitMatureDupliosTwoPhase(std::vector<BioHealth>& squad) {
    // Pha 1: Duyệt đàn hiện tại (squad KHÔNG đổi kích thước!) và gom con non vào danh sách chờ
    std::vector<BioHealth> newbornClones{};
    for (auto& unit : squad) {
        if (unit.CurrentHp() >= 80) {
            unit.ApplyDamage(20);
            newbornClones.push_back(
                BioHealth{unit.OwnerTag() + "-Clone", 40, 0});
        }
    }

    // Pha 2: Vòng duyệt trên squad đã kết thúc -> nối con non vào squad an toàn tuyệt đối!
    for (const auto& clone : newbornClones) {
        squad.push_back(clone);
    }
}
```

Kết quả chạy thật:
```text
DUP-Alpha:70 DUP-Weak:50 DUP-Beta:60 DUP-Alpha-Clone:40 DUP-Beta-Clone:40
```
*(Điểm cộng gameplay của cập nhật 2 pha: các cá thể con vừa sinh ra ở lượt này không bị xét phân bào dây chuyền vô tận ngay trong cùng một nhịp!)*
</details>

---

#### Bài F — Truy Vết `DuplioBroodPool` & `SafeSpotlightTracker` Của Lab 02

Dự đoán 4 giá trị in ra cuối đoạn code sau:

```cpp
DuplioBroodPool pool{};
const int idA{pool.SpawnDuplio("A", 60, 0)};
const int idB{pool.SpawnDuplio("B", 40, 0)};

SafeSpotlightTracker t{"T", 100, 0, 20};
t.LockTargetById(pool, idB);
t.FireAtLockedTarget(pool);
pool.SpawnDuplio("C", 90, 0);
t.FireAtLockedTarget(pool);
const int afterKill{t.FireAtLockedTarget(pool)};

std::cout << "A=" << pool.FindById(idA)->CurrentHp()
          << " B=" << pool.FindById(idB)->CurrentHp()
          << " afterKill=" << afterKill
          << " hasLock=" << t.HasLock() << "\n";
```

<details>
<summary>✅ Đáp án Bài F (đã chạy thật)</summary>

```text
A=60 B=0 afterKill=0 hasLock=0
```
- Phát bắn 1: `B` từ `40 → 20 HP`.
- `SpawnDuplio("C", 90, 0)` làm `vector` cấp phát lại mảng mới, nhưng `t` giữ `lockedSpawnId_ = 2` nên không bị ảnh hưởng.
- Phát bắn 2: tra cứu địa chỉ mới của `B`, trừ nốt `20 → 0 HP` (`becameFatal == true`) → `t` **tự nhả khóa** `lockedSpawnId_ = 0`!
- Phát bắn 3 (`afterKill`): thấy `lockedSpawnId_ == 0` nên trả `0` ngay, `hasLock` bằng `0` (`false`), và `A` vẫn nguyên `60 HP`.
</details>

---

#### Bài G — Thiết Kế `DevoukaSafeLink` Theo Mẫu `SpawnId`

Ở Lab 02 Bài 028, `DevoukaNeuralLink` giữ con trỏ thô `BioHealth* activeHost_{nullptr};`. Hãy nâng cấp nó lên **`class DevoukaSafeLink`** phối hợp với `DuplioBroodPool` của Bài 029:
- Không giữ `BioHealth*`, chỉ giữ `int activeSpawnId_{0};`.
- `bool ConnectTo(const DuplioBroodPool& pool, int spawnId)`: chỉ nhận nếu tìm thấy cá thể còn sống.
- `void Disconnect()`: đưa `activeSpawnId_` về `0`.
- `int PulseHeal(DuplioBroodPool& pool, int healAmount)`: tra cứu `FindAliveById(activeSpawnId_)`; nếu không còn sống thì tự `Disconnect()` và trả `0`; ngược lại hồi máu và trả số máu thực hồi.

<details>
<summary>✅ Đáp án Bài G</summary>

```cpp
class DevoukaSafeLink {
public:
    bool ConnectTo(const DuplioBroodPool& pool, int spawnId) {
        if (spawnId <= 0) {
            return false;
        }
        const BioHealth* host{pool.FindById(spawnId)};
        if (host == nullptr || !host->IsAlive()) {
            return false;
        }
        activeSpawnId_ = spawnId;
        return true;
    }

    void Disconnect() {
        activeSpawnId_ = 0;
    }

    int PulseHeal(DuplioBroodPool& pool, int healAmount) {
        if (activeSpawnId_ == 0 || healAmount <= 0) {
            return 0;
        }
        BioHealth* host{pool.FindAliveById(activeSpawnId_)};
        if (host == nullptr) {
            activeSpawnId_ = 0;
            return 0;
        }
        return host->RegenerateOnMycelium(healAmount);
    }

    int ActiveSpawnId() const { return activeSpawnId_; }
    bool HasActiveLink() const { return activeSpawnId_ > 0; }

private:
    int activeSpawnId_{0};
};
```
</details>

---

#### Bài H — Thực Hành Bật AddressSanitizer Trên Visual Studio 2022

1. Tạo một project Console C++20 nhỏ trên **Visual Studio 2022**, dán đoạn code **Hiện trường 1** (Mục 13 — `vector::push_back` làm hỏng `danglingTarget`) vào `main.cpp`.
2. Để cấu hình mặc định (chưa bật ASan), bấm `Ctrl + F5`: quan sát xem chương trình có chạy qua trót lọt hoặc in số rác mà không báo lỗi cụ thể không.
3. Mở **`Project → Properties → Configuration Properties → C/C++ → General → Enable Address Sanitizer`**, chuyển thành **`Yes (/fsanitize=address)`** → bấm `OK` → Rebuild và bấm `F5` (hoặc `Ctrl + F5`).
4. Đọc khung báo cáo màu đỏ của AddressSanitizer: tìm đúng **2 ngăn xếp (stack trace)** mà ASan in ra — ngăn xếp thứ nhất là dòng `CurrentHp()` bị đọc trái phép (`T3`), và ngăn xếp thứ hai (`freed by thread T0 here`) chỉ thẳng vào dòng `brood.push_back` đã đốt nhà cũ (`T2`)!

<details>
<summary>✅ Ý nghĩa cốt lõi của Bài H</summary>

Khi làm chủ `/fsanitize=address` trên Visual Studio (hoặc `-fsanitize=address,undefined` trên GCC/Clang), anh không bao giờ còn phải thức trắng đêm mò kim đáy bể với những lỗi crash ngẫu nhiên lúc bị lúc không nữa — bộ dò chỉ tận tay cho anh cả **nơi gây án `T3`** lẫn **nơi làm mất hiệu lực `T2`** trong vòng 1 giây!
</details>

---

### 📋 Checklist Tự Kiểm Trước Khi Bước Sang Bài 030 (`RAII và unique_ptr ở mức sử dụng`)

Đề cương chốt hoàn thành Bài 029 khi anh **giải thích được nguyên nhân một lỗi lifetime bằng sơ đồ, và không xem việc chạy một lần chưa crash là bằng chứng an toàn**. Hãy tự điểm danh:

- [ ] **Owner vs Borrower:** Chỉ ra được ai sở hữu đối tượng, ai chỉ cầm `T*`/`T&` mượn tạm, và thuộc lòng Định luật Vàng về vòng đời.
- [ ] **Sơ đồ 3 mốc `T1 → T2 → T3`:** Vẽ và giải thích rõ thời điểm mượn `T1`, thời điểm hủy/dời chỗ `T2` (khiến con trỏ treo dù vẫn `!= nullptr`), và thời điểm đụng độ `T3`.
- [ ] **Luật mất hiệu lực của `std::vector`:** Nắm chắc khi nào `push_back` dời toàn bộ mảng, khi nào `erase` làm trượt ghế bắn nhầm mục tiêu, và cấm tuyệt đối sửa kích thước `vector` ngay bên trong `range-for`.
- [ ] **Chống vượt biên & chống ảo giác UB:** Hiểu vì sao vùng RAM vừa hủy vẫn lưu bit cũ tạo ảo giác "chưa crash"; luôn khóa kiểm biên và biết bật Sanitizer (`ASan`/`UBSan`) để kiểm chứng.
- [ ] **Mẫu thiết kế bền vững:** Biết lưu mã định danh `SpawnId` dài hạn (chống cả reallocation lẫn lỗi ABA) và chỉ mượn `T*` ngắn hạn ngay lúc hành động, hoặc lấy lại tham chiếu sau khi sửa `vector`.

> 🚀 **Điểm nối sang Bài 030 (`RAII và unique_ptr ở mức sử dụng`):**
> Tới hết Bài 029, các Chủ sở hữu (*Owner*) của chúng ta mới chỉ sống trên Stack hoặc nằm liền khối trong `std::vector<T>`. Thế nếu chúng ta cần một đối tượng nặng được tạo ra linh hoạt lúc đang chạy, **không bao giờ đổi địa chỉ RAM** dù danh sách quản lý nó có co giãn thế nào đi nữa, có thể **chuyển giao quyền sở hữu (*transfer ownership*)** từ bể ấp sang đội hình xuất kích mà không chép một byte dữ liệu nào, và khi chủ sở hữu cuối cùng rời phạm vi thì tài nguyên **tự động được dọn sạch 100% không bao giờ rò rỉ**?
> Đó chính là triết lý vĩ đại nhất của C++ hiện đại — **RAII (*Resource Acquisition Is Initialization*)** cùng con trỏ thông minh sở hữu độc quyền **`std::unique_ptr`** và **`std::make_unique`** ở **Bài 030**!
