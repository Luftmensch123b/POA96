# PATH OF AWAKENING — BÀI 027: COMPOSITION VÀ CHIA TRÁCH NHIỆM
**Quan hệ "Có Một" (*Has-A / Value Composition*) · Nâng Cấp Kho Hàng Bài 024 Lên `class CargoPod` · Tách Bạch HP (`BioHealth`), Kho (`CargoPod`) & Luật Chuyến Đi (`ForagingSession`) · Chống "God Class" · Bất Biến Liên Thành Phần & Getter `const T&` · Đồ Thị Phụ Thuộc Tối Thiểu (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Phần 04 — Đối tượng và tài nguyên an toàn (*Nền dùng được — Bài thứ 3/8*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:**
  - **Bài 024:** Hệ thống kho 3 loại vật phẩm có sức chứa (`DuplioCargoPod`), máy trạng thái chuyến trinh sát đêm (`ExpeditionState`) và project đa file `.h`/`.cpp`.
  - **Bài 025:** `class`, ranh giới `private`/`public`, bất biến lớp (*class invariant*) và `method const`.
  - **Bài 026:** Constructor, Member Initializer List, thứ tự khởi tạo/hủy thành viên trên Stack và *Rule of Zero*.
- **Ràng buộc phạm vi của Bài 027:** Ghép đối tượng trực tiếp theo giá trị (*value composition*) và giao tiếp qua tham chiếu `T&` / `const T&`. **Chưa dùng con trỏ `T*`/`nullptr` (Bài 028), chưa dùng `new`/`delete`/`unique_ptr` (Bài 030), chưa dùng kế thừa `virtual` (Bài 031).**
- **Đích cần đạt của Bài 027:**
  1. Hiểu bản chất bộ nhớ và vòng đời của **Composition (quan hệ "có một" — *has-a*)**: đối tượng chứa các đối tượng thành phần ngay bên trong nó.
  2. Tách rành mạch **sinh mệnh (`BioHealth`)**, **khoang vật phẩm (`CargoPod`)**, **sinh vật trinh sát (`Duplio`)** và **luật chuyến đi (`ForagingSession`)** — tránh căn bệnh một lớp ôm đồm mọi việc (*God Class*).
  3. Giữ **đồ thị phụ thuộc tối thiểu một chiều** để **đổi luật sức chứa không buộc sửa (và không buộc biên dịch lại) luật sát thương**.
  4. Biết so sánh hai phương án chia lớp của AI để chọn **cách ít lớp đủ dùng**, và tự vẽ được **luồng dữ liệu đi xuyên các thành phần** trong một hành động hoàn chỉnh.

> [!TIP]
> **Nhịp tự học gợi ý (Chia 6 Chặng × 20–25 phút):**
> Ở Bài 025–026, anh đã rèn xong viên gạch đầu tiên có vỏ bọc `private` và khởi tạo một bước an toàn: `BioHealth`. Câu hỏi lớn của Bài 027 là: khi một chiến binh `Duplio` vừa có máu/giáp, vừa cõng khoang vật phẩm `120g`, lại vừa chịu luật nhịp đêm và đèn pha `Invader`, ta nên gom tất cả vào một siêu lớp khổng lồ hay lắp ghép từ những thành phần độc lập? Bài này sẽ cho anh cây thước kiến trúc để chia trách nhiệm vừa khít — không ôm đồm rối rắm, cũng không chẻ nhỏ vụn vặt.

---

## Bản đồ 6 Chặng Tự Học — Bài 027

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :---: | :---: |
| **Chặng 1** | **Phần I** | Căn bệnh "God Class", bản chất bộ nhớ & vòng đời của Value Composition (*Has-A*), phân biệt *Has-A* với *Uses-A*, nâng `DuplioCargoPod` (Bài 024) lên `class CargoPod` | `01 – 04` | ~20 phút |
| **Chặng 2** | **Phần II** | Ma trận 4 trách nhiệm & "vùng mù có chủ đích", đồ thị `#include` tối thiểu một chiều, so sánh 2 cách chia lớp của AI ("Dao cạo Composition"), truy vết dữ liệu xuyên thành phần | `05 – 08` | ~25 phút |
| **Chặng 3** | **Phần III** | Khởi tạo thành phần không có default constructor, bẫy lộ `Component&` vs chuẩn `const Component&`, bất biến liên thành phần, vòng đời tham chiếu tới subobject | `09 – 12` | ~20 phút |
| **Chặng 4** | **Phần IV** | 4 bẫy thiết kế & biên dịch thực tế: `#include` vòng tròn, cửa hậu phá bất biến liên thành phần, `-Wreorder` giữa hai thành phần, nhét kho dùng chung làm thành viên bản sao | `13 – 16` | ~25 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** Lab 01 truy vết bộ nhớ/vòng đời/luồng Gel→HP & Lab 02 project `9` file tái sử dụng nguyên vẹn `BioHealth` Bài 026 + `16` ca thử tự động + kiểm chứng `bio_health.o` | `17 – 20` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Quy trình cùng AI chọn thiết kế ít lớp đủ dùng, 8 bài tập thực chiến (phân ranh giới sửa đổi, truy vết 5 bước, bắt lỗi GCC 13, AI review, tự ghép `InvaderSentry`, Debugger) & Checklist | `21 – 22` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. CĂN BỆNH "GOD CLASS" & BẢN CHẤT BỘ NHỚ CỦA COMPOSITION

### 01. Khi Một Lớp Ôm Đồm Mọi Việc: Căn Bệnh "God Class"

Hãy nhớ lại `struct DuplioRunSession` ở Bài 024: lúc chưa học `class`, ta gom tên `Duplio`, `hp`, `maxHp`, `turn`, `maxNightTurns`, `searchlightHeat`, `state`, `endReason`, `rewardCommitted` và `cargo` vào chung một cấu trúc. Khi mới học xong `class` ở Bài 025–026, phản xạ rất tự nhiên của nhiều người (và cả AI khi viết vội) là nhét tất cả đống đó vào **một lớp độc tôn**:

```cpp
// ❌ PHẢN MẪU: "God Class" — một lớp tự ôm cả Sinh mệnh, Kho hàng, Luật Đêm và Kho Hạch Rễ
class AllInOneDuplioGame {
public:
    void TakeDamage(int rawDamage);
    void HealOnMycelium(int amount);
    bool AddItem(const std::string& id, int qty);
    bool RemoveItem(const std::string& id, int qty);
    bool ResizeBackpack(int newMaxGrams);
    void AdvanceNightTurn();
    void SweepInvaderSpotlight(int gain);
    bool ExtractLootToVault();
    // ... 25 phương thức nữa trộn chung một tệp!

private:
    std::string callsign_{"DUP-01"};
    int currentHp_{80};
    int maxHp_{80};
    int bioShield_{20};
    int maxShield_{20};

    int maxWeightGrams_{120};
    std::vector<SporeItem> slots_{};

    ExpeditionState state_{ExpeditionState::Preparing};
    int turn_{0};
    int maxNightTurns_{8};
    int searchlightHeat_{0};
    int bankedTheiti_{0};
};
```

Trong kỹ thuật phần mềm, một lớp như `AllInOneDuplioGame` được gọi là **God Class** (*lớp toàn năng / lớp ôm đồm*): nó biết quá nhiều dữ liệu không cùng bản chất và gánh quá nhiều luật chơi khác nhau. Ngay khi dự án *Prototype of Devourer* lớn thêm nửa bước, God Class trả giá bằng **4 vết nứt nghiêm trọng**:

1. **Sửa kho, nguy cơ vỡ máu (*Fragile Coupling*):** Mọi phương thức trong `AllInOneDuplioGame` đều có quyền ghi trực tiếp vào `currentHp_` lẫn `slots_`. Một hàm `ResizeBackpack` viết ẩu hoặc một lần AI chỉnh sửa luật tải trọng hoàn toàn có thể vô tình chạm nhầm vào biến `bioShield_` hay `turn_` nằm sát bên dưới.
2. **Không thể tái sử dụng từng mảnh (*Zero Reusability*):** Trong game của anh, `MyceliumNode` (Hạch Rễ) và `Invader` (Kẻ xâm lược) **đều cần máu và giáp sinh học**, nhưng `MyceliumNode` đứng yên dưới lòng đất — nó không cõng ba-lô `120g` và không chạy trốn đèn pha `8` nhịp đêm! Khi máu bị hàn chết vào `AllInOneDuplioGame`, muốn làm `Invader` anh lại phải copy-paste toàn bộ công thức trừ giáp/trừ máu sang lớp mới.
3. **Biên dịch dây chuyền (*Recompile Cascade*):** Chỉ đổi một dòng quy tắc sức chứa kho, anh buộc phải mở và biên dịch lại tệp chứa luật sát thương, luật đèn pha và luật bàn giao Hạch Rễ.
4. **Không thể kiểm thử cô lập:** Muốn viết ca thử cho câu hỏi đơn giản *"Kho `60g` đang chứa `30g` có từ chối nhét thêm `45g` không?"*, anh phải khởi tạo cả nhịp đêm, đèn pha, máu, giáp và Hạch Rễ.

Nguyên lý đối lập với God Class là **chia trách nhiệm (*Separation of Responsibilities* / *Single Responsibility Principle — SRP*)**, hiểu theo nghĩa thực dụng nhất cho lập trình viên C++ làm game:

> **Mỗi `class` chỉ nên bảo vệ MỘT cụm bất biến gắn kết chặt với nhau, và chỉ có MỘT lý do chính khiến ta phải mở tệp của nó ra sửa.**
> - Đổi công thức hấp thụ giáp / hồi máu → chỉ mở `BioHealth`.
> - Đổi luật sức chứa / ngăn chứa vật phẩm → chỉ mở `CargoPod`.
> - Đổi luật phối hợp trên cơ thể `Duplio` (ngưỡng quá tải, tiêu thụ Gel hồi máu) → chỉ mở `Duplio`.
> - Đổi luật vòng lặp chuyến đi đêm (số nhịp đêm, độ gắt đèn pha, điều kiện rút lui) → chỉ mở `ForagingSession`.

---

### 02. Bản Chất Bộ Nhớ Của Composition: Quan Hệ "Có Một" (*Has-A*)

Làm thế nào để tách `BioHealth` và `CargoPod` ra thành hai lớp riêng mà một cá thể `Duplio` vẫn sở hữu trọn vẹn cả hai? Câu trả lời của C++ là **Composition** (*hợp thành / ghép thành phần*), cụ thể ở đây là **Value Composition** — đặt đối tượng của lớp thành phần làm **biến thành viên theo giá trị** bên trong lớp chứa:

```cpp
class Duplio {
    // ...
private:
    std::string callsign_{"DUP-Unnamed"};
    BioHealth health_;                   // Duplio CÓ MỘT (has-a) BioHealth
    CargoPod cargo_;                     // Duplio CÓ MỘT (has-a) CargoPod
    int encumbranceThresholdGrams_{90};
};
```

Thuật ngữ **quan hệ "có một" (*has-a relationship*)** dùng để kiểm tra ngữ nghĩa tự nhiên:
- *"Một `Duplio` **có một** bộ sinh mệnh `BioHealth`"* → hợp lý tự nhiên → **Composition**.
- *"Một `Duplio` **có một** khoang hành lý `CargoPod`"* → hợp lý tự nhiên → **Composition**.
- Ngược lại: *"Một `Duplio` **là một** khoang hành lý"* → vô nghĩa! (Quan hệ *"là một" / is-a* thuộc về kế thừa ở Bài 031, và ngay cả khi học kế thừa anh cũng sẽ thấy: nếu chỉ cần ghép tính năng từ các mảnh có sẵn, **luôn ưu tiên Composition**.)

#### Giải phẫu bộ nhớ thực tế trên Stack

Điểm cực kỳ đáng quý của Value Composition trong C++ (khác hẳn nhiều ngôn ngữ buộc mọi đối tượng thành viên phải cấp phát rời qua tham chiếu ngầm) là **tính liền khối trong bộ nhớ**:

```text
Khung Stack của đối tượng Duplio (sizeof(Duplio) = 120 bytes trên GCC 13 x86-64):
+-------------------------------------------------------------------------------+
| callsign_ (std::string - 32B)                                                 |
+-------------------------------------------------------------------------------+
| health_   (BioHealth   - 48B: ownerTag_[32B], maxHp_, currentHp_,             |
|                               maxShield_, bioShield_, sanitized_ + padding)   |
+-------------------------------------------------------------------------------+
| cargo_    (CargoPod    - 32B: maxWeightGrams_[4B+pad], slots_[vector - 24B])  |
+-------------------------------------------------------------------------------+
| encumbranceThresholdGrams_ (int - 4B + 4B padding căn chỉnh 8-byte)           |
+-------------------------------------------------------------------------------+
```

Ba sự thật cơ học rút ra trực tiếp từ sơ đồ bộ nhớ này:
1. **Không có bước nhảy trung gian để tìm thành phần:** Subobject (*đối tượng con*) `health_` và `cargo_` nằm **ngay bên trong** dải byte của `Duplio` tại độ lệch (*offset*) cố định biết sẵn lúc biên dịch. Truy cập `health_.CurrentHp()` nhanh hệt như đọc một biến `int` nằm trực tiếp trong `Duplio`! (Riêng vùng nhớ động chứa chuỗi ký tự dài của `std::string` hay mảng phần tử `SporeItem` bên trong `std::vector` thì vẫn do bản thân `std::string` và `std::vector` tự quản lý ở tầng dưới như Bài 017.)
2. **Luôn thỏa bất đẳng thức kích thước:** `sizeof(Duplio) >= sizeof(std::string) + sizeof(BioHealth) + sizeof(CargoPod) + sizeof(int)` (phần chênh vài byte nếu có là *padding* căn chỉnh địa chỉ của CPU mà anh đã gặp ở Bài 019).
3. **Vòng đời gắn kết tuyệt đối (nhắc lại và nối dài Bài 026):**
   - **Khi `Duplio` chào đời:** Trước khi dòng đầu tiên trong thân `{ ... }` của constructor `Duplio` kịp chạy, C++ khởi tạo tuần tự `callsign_` → `health_` → `cargo_` → `encumbranceThresholdGrams_` **theo đúng thứ tự khai báo trong `class Duplio`**. Tới lúc thân constructor `Duplio` bắt đầu, cả `health_` lẫn `cargo_` đều đã sống và **đã thỏa bất biến riêng của từng thành phần**.
   - **Khi `Duplio` rời phạm vi:** Thân destructor `~Duplio()` chạy trước (nếu có), sau đó C++ tự động hủy các thành viên theo **thứ tự ngược lại**: `encumbranceThresholdGrams_` → `~CargoPod()` → `~BioHealth()` → `~basic_string()`. Vì mọi thành viên đều tự biết dọn mình, `Duplio` **không cần viết destructor thủ công** (*Rule of Zero* — Bài 026, Mục 16).

---

### 03. Phân Biệt Rạch Ròi: "Có Một" (*Has-A*) vs "Mượn Dùng Qua Tham Số" (*Uses-A*)

Khi mới dùng Composition, bẫy thiết kế phổ biến nhất là **thấy lớp A cần nói chuyện với lớp B liền nhét luôn một biến `B b_;` vào trong `private` của `A`**.

Hãy xét thực thể `MyceliumNodeVault` — kho tích lũy tinh thể `Theiti` và điểm sinh khối của Hạch Rễ trung tâm trong chiến dịch *Reverse Campaign*:
- Cá thể `Duplio-DUP01` xuất kích trong chuyến đi 1, không may gục ngã dưới đèn pha `Invader` → chuyến đi 1 kết thúc, `DUP01` bị hủy.
- Mạng nấm `MyceliumNode` ấp tiếp cá thể `Duplio-DUP02` cho chuyến đi 2. `DUP02` nhặt được `3` mảnh `Theiti`, rút lui an toàn về nộp vào **chính cái `MyceliumNodeVault` đó**.
- Chuyến đi 3 với `DUP03` lại tiếp tục cộng dồn vào `MyceliumNodeVault` ấy.

Chuyện gì xảy ra nếu anh đặt `MyceliumNodeVault vault_;` làm thành viên giá trị bên trong `Duplio` hoặc `ForagingSession`?
- Mỗi chuyến đi tự đẻ ra **một kho Hạch Rễ riêng biệt**!
- Khi `ForagingSession` kết thúc ở dấu `}`, destructor của `ForagingSession` **hủy luôn `vault_`** — toàn bộ chiến lợi phẩm vừa nộp bốc hơi theo chuyến đi!

Đó không phải quan hệ **Has-A** (*sở hữu làm bộ phận cơ thể*), mà là quan hệ **Uses-A** (*tương tác / mượn dùng tạm thời trong một hành động*):

| Tiêu chí đặt câu hỏi | Ghép làm thành viên giá trị (**Has-A**: `T part_;`) | Truyền qua tham số hàm (**Uses-A**: `Method(T& target)`) |
| :--- | :--- | :--- |
| **Vòng đời (*Lifetime*)** | Sinh ra **cùng lúc** và chết **cùng lúc** với đối tượng chứa. | Sống **độc lập** bên ngoài (thường sống lâu hơn, xuyên nhiều đối tượng). |
| **Quyền sở hữu độc quyền** | Thuộc riêng về **một** đối tượng chứa (máu của `DUP01` không thể dùng chung với `DUP02`). | Nhiều đối tượng hoặc nhiều phiên khác nhau lần lượt tương tác lên **cùng một bản gốc**. |
| **Ví dụ chuẩn trong *Devourer*** | `Duplio` chứa `BioHealth health_;` và `CargoPod cargo_;` · `ForagingSession` chứa `Duplio scout_;`. | `ForagingSession::ExtractToNode(MyceliumNodeVault& targetVault)` mượn `targetVault` đúng lúc bàn giao đồ. |

> [!IMPORTANT]
> **Câu hỏi kiểm tra 5 giây trước khi khai báo biến thành viên `B b_;` trong lớp `A`:**
> *"Khi một đối tượng `A` chết đi, đối tượng `B` này có đương nhiên phải chết theo `A` không, và có ai khác ngoài `A` đang giữ bản gốc của `B` không?"*
> Nếu `B` phải sống tiếp sau khi `A` chết (như `MyceliumNodeVault`), **tuyệt đối không** nhét `B` làm thành viên theo giá trị trong `A`!

---

### 04. Nâng Cấp Kho Hàng Bài 024 Lên `class CargoPod` Bảo Vệ Bất Biến

Trước khi lắp ghép `Duplio`, ta cần nâng mảnh ghép thứ hai — `struct DuplioCargoPod` của Bài 024 — lên cùng đẳng cấp đóng gói với `BioHealth` (Bài 026).

Ở Bài 024, vì chưa học `class`, các trường `pod.maxWeightGrams` và `pod.slots` đều nằm phơi ngoài `public`. Bất kỳ hàm nào cũng có thể lỡ tay viết:

```cpp
pod.maxWeightGrams = -50;         // Phá vỡ sức chứa dương!
pod.slots[0].quantity = -999;     // Phá vỡ số lượng không âm!
```

Khi chuyển thành **`class CargoPod`**, ta khóa `maxWeightGrams_` và `slots_` vào `private`, giữ lại `enum class PodOpStatus` và `struct SporeItem` làm kiểu dữ liệu giao tiếp gọn nhẹ, đồng thời bổ sung khả năng **đổi sức chứa an toàn (`ResizeCapacity`)** để phục vụ đột biến túi sinh học của `Duplio`:

```cpp
class CargoPod {
public:
    // explicit chặn chuyển đổi ngầm từ int -> CargoPod (Bài 026, Mục 08)
    explicit CargoPod(int maxWeightGrams);

    PodOpStatus RegisterSlot(
        const std::string& id,
        const std::string& displayName,
        int unitWeightGrams,
        int initialQty);

    PodOpStatus AddQuantity(const std::string& id, int qty);
    PodOpStatus RemoveQuantity(const std::string& id, int qty);

    // Đổi sức chứa có kiểm tra bất biến: từ chối nếu < 1g hoặc nhỏ hơn lượng đồ đang cõng!
    bool ResizeCapacity(int newMaxWeightGrams);

    // Các phương thức truy vấn chỉ đọc (const)
    int MaxWeightGrams() const;
    int TotalWeightGrams() const;
    int RemainingWeightGrams() const;
    int SlotCount() const;
    int QuantityOf(const std::string& id) const;
    bool ContainsId(const std::string& id) const;

private:
    int FindSlotIndex(const std::string& id) const;
    void AssertInvariant() const;

    int maxWeightGrams_{120};
    std::vector<SporeItem> slots_{};
};
```

Hãy soi kỹ **5 bất biến nội bộ** mà `CargoPod` tự cam kết giữ đúng từ sau constructor cho tới lúc hủy:
1. `maxWeightGrams_ >= 1` (constructor tự kẹp các số `<= 0` lên `1`).
2. Mọi phần tử trong `slots_` có `id` khác rỗng, `unitWeightGrams >= 1` và `quantity >= 0`.
3. Không bao giờ có hai ngăn trùng `id` (`DuplicateId`).
4. `TotalWeightGrams() <= maxWeightGrams_` ở mọi thời điểm — kể cả khi gọi `ResizeCapacity(newMaxWeightGrams)`: nếu túi đang chứa `75g` mà bên ngoài yêu cầu thu nhỏ xuống `70g`, `ResizeCapacity` lập tức trả về `false` và giữ nguyên `maxWeightGrams_` cũ!
5. **Độc lập tuyệt đối:** Toàn bộ `cargo_pod.h` và `cargo_pod.cpp` chỉ `#include <string>`, `<vector>`, `<cassert>`. Không có lấy một chữ `Hp`, `Shield`, `Duplio` hay `Searchlight` nào bên trong!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> 1. Một đối tượng `Duplio` khai báo các thành viên theo thứ tự: `std::string callsign_;`, `BioHealth health_;`, `CargoPod cargo_;`. Hãy nêu chính xác **thứ tự chạy constructor** khi `Duplio` sinh ra và **thứ tự chạy destructor** khi `Duplio` rời phạm vi `{}`.
> 2. Vì sao `CargoPod::ResizeCapacity(70)` phải trả về `false` khi trong khoang đang có `3` viên `invader_cell` (`3 × 25g = 75g`)?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> 1. **Khi sinh ra:** `callsign_` → `BioHealth` → `CargoPod` → thân constructor `Duplio`. **Khi rời phạm vi:** thân destructor `~Duplio()` → `~CargoPod()` → `~BioHealth()` → `~basic_string()` của `callsign_` (ngược hoàn toàn thứ tự khai báo).
> 2. Nếu chấp nhận đổi `maxWeightGrams_ = 70` trong khi `TotalWeightGrams() == 75`, đối tượng sẽ rơi ngay vào trạng thái vi phạm bất biến (`75g > 70g`, tải còn lại âm `-5g`). Từ chối thao tác giúp mọi bất biến của `CargoPod` luôn bất khả xâm phạm.
> </details>

---

# CHẶNG 2 — PHẦN II. BA TRÁCH NHIỆM ĐỘC LẬP, ĐỒ THỊ PHỤ THUỘC TỐI THIỂU & LUỒNG DỮ LIỆU

### 05. Ma Trận Trách Nhiệm & "Vùng Mù Có Chủ Đích" (*Intentional Blindness*)

Đề cương Bài 027 đặt mục tiêu cốt lõi: **"Tách HP, kho và luật chuyến đi. Dùng phụ thuộc cần thiết, tránh một lớp làm mọi việc."**

Một kiến trúc tốt không chỉ được định nghĩa bởi **mỗi lớp biết làm gì**, mà quan trọng hơn là **mỗi lớp ĐƯỢC PHÉP MÙ (không biết) những gì**. Khi lớp A hoàn toàn không biết lớp B tồn tại, mọi thay đổi bên trong lớp B không bao giờ làm hỏng lớp A.

Trong kiến trúc chuẩn của chúng ta cho *Prototype of Devourer*, bài toán chuyến trinh sát đêm được chia thành **4 lớp cốt lõi** (cộng thêm `MyceliumNodeVault` độc lập ở cấp chiến dịch):

| Lớp (`class`) | Tầng | Cụm bất biến tự bảo vệ | Trách nhiệm chính (*Được biết*) | Vùng mù có chủ đích (*CẤM biết!*) |
| :--- | :---: | :--- | :--- | :--- |
| **`BioHealth`** | Thành phần lá | `maxHp_ >= 1`, `0 <= currentHp_ <= maxHp_`, `0 <= bioShield_ <= maxShield_` | Trừ giáp trước rồi trừ máu khi nhận sát thương; hồi máu không vượt trần khi còn sống. | **Cấm biết:** kho hàng, gram, vật phẩm Gel, ngưỡng quá tải, nhịp đêm, đèn pha. |
| **`CargoPod`** | Thành phần lá | `maxWeightGrams_ >= 1`, không trùng `id`, `quantity >= 0`, `totalWeight <= maxWeightGrams_` | Đăng ký ngăn, thêm/rút số lượng nguyên tử, tính tổng gram, đổi sức chứa an toàn. | **Cấm biết:** HP, giáp, dùng Gel hồi bao nhiêu máu, ai đang đeo túi, đang ở pha nào. |
| **`Duplio`** | Thực thể ghép (*Composed Entity*) | `health_` hợp lệ, `cargo_` hợp lệ, `encumbranceThreshold_ == max(1, 75% maxWeight)`, chết (`0 HP`) thì không nhặt/rút/đổi túi | Ghép (*has-a*) `BioHealth` + `CargoPod`; phối hợp các hành vi trên cơ thể sinh vật (rút `1` Gel ở `cargo_` để hồi máu ở `health_`; đổi sức chứa túi đồng thời cập nhật ngưỡng quá tải). | **Cấm biết:** đang ở nhịp đêm thứ mấy, pha `Preparing`/`Exploring`, độ nóng đèn pha `Invader`, kho tổng `MyceliumNodeVault`. |
| **`ForagingSession`** | Luật chuyến đi (*Session Rules*) | `0 <= turn_ <= maxNightTurns_`, `0 <= heat_ <= 3`, `scout_` chết → `Finished`, `rewardCommitted_` → kho sạch chiến lợi phẩm | Ghép (*has-a*) `Duplio scout_`; khóa hành động theo 3 pha; tính nhịp đêm, phạt `-4 HP` nếu `scout_.IsEncumbered()`, nổ đèn pha `+12 dmg` ở `Heat == 3`, bàn giao nguyên tử sang `MyceliumNodeVault&`. | **Cấm chọc trực tiếp** vào biến `private` của `BioHealth` hay `CargoPod`; mọi thao tác phải đi qua giao diện `public` của `Duplio`. |

Nhìn vào bảng này, anh sẽ thấy ngay vẻ đẹp của việc tách `Duplio` khỏi `ForagingSession`:
- Ngày mai anh muốn đưa `Duplio` vào một **phòng tập huấn tại Hạch Rễ** (không có giới hạn `8` nhịp đêm, không có đèn pha `Invader`) → anh bê nguyên `Duplio` sang dùng ngay!
- Anh muốn tạo kẻ địch `Invader` có máu/giáp nhưng không có túi hàng → anh bê nguyên `BioHealth` sang ghép với cảm biến đèn pha `SearchlightSensor` (chính là **Bài tập E** cuối bài)!
- Anh muốn tạo hòm tiếp tế rơi giữa bản đồ chứa vật phẩm nhưng không có máu → anh bê nguyên `CargoPod` ra dùng!

---

### 06. Đồ Thị Phụ Thuộc Tối Thiểu (*Minimal Dependency Graph*) & Phép Thử "Đổi Kho Không Động Máu"

Để vùng mù có chủ đích ở Mục 05 được **trình biên dịch cưỡng chế 100%**, ta khóa chặt chiều `#include` giữa các tệp `.h`:

```mermaid
flowchart BT
    BH["bio_health.h / .cpp (Chi #include <string>)"]
    CP["cargo_pod.h / .cpp (Chi #include <string>, <vector>)"]
    DP["duplio.h / .cpp (#include bio_health.h, cargo_pod.h)"]
    FS["foraging_session.h / .cpp (#include duplio.h)"]
    TS["composition_test_suite.cpp / main.cpp"]

    BH --> DP
    CP --> DP
    DP --> FS
    FS --> TS
```

Hãy đọc mũi tên theo nghĩa **"được dùng bởi"** (tức tệp phía trên `#include` tệp phía dưới):
1. **Hai thành phần lá `bio_health` và `cargo_pod` KHÔNG HỀ NỐI VỚI NHAU.** Không tệp nào `#include` tệp nào.
2. **Mọi mũi tên đều đi một chiều từ lá lên ngọn** (*Directed Acyclic Graph — DAG*, đồ thị có hướng không chu trình). Không bao giờ có mũi tên vòng ngược từ `cargo_pod.h` lên `duplio.h` hay từ `duplio.h` lên `foraging_session.h`.
3. **Phép thử nghiệm thu của Đề cương Bài 027:** *"Đổi sức chứa không buộc sửa luật sát thương."*
   - Khi anh biên dịch từng tệp nguồn thành tệp mã máy `.o` (hoặc `.obj` trên Visual Studio):
     - `bio_health.cpp` → `bio_health.o`
     - `cargo_pod.cpp` → `cargo_pod.o`
     - `duplio.cpp` → `duplio.o`
     - `foraging_session.cpp` → `foraging_session.o`
   - Nếu anh mở `cargo_pod.h`/`.cpp` sửa luật sức chứa (ví dụ nâng sức chứa chuẩn, thêm giới hạn số ngăn tối đa, hay đổi công thức tính tải), tệp `bio_health.h` và `bio_health.cpp` **không thay đổi một byte nào** — trình build thậm chí giữ nguyên `bio_health.o` cũ để liên kết thẳng ra file chạy mới!

---

### 07. Khi AI Đề Xuất Hai Cách Chia Lớp: Cây Thước Chọn "Ít Lớp Đủ Dùng"

Phần *Thực hành cùng AI* của đề cương nêu một tình huống cực kỳ thực tế:
> *"AI đề xuất hai cách chia `Player`, `Health` và `Inventory`. Anh chọn cách ít lớp đủ dùng và vẽ dữ liệu đi qua một hành động."*

Khi anh yêu cầu một AI coding agent thiết kế kiến trúc hướng đối tượng, AI rất hay rơi vào bệnh **"kiến trúc tháp ngà" (*over-engineering*)** — đẻ ra hàng chục lớp vỏ rỗng bắt chước các mẫu thiết kế doanh nghiệp đồ sộ. Hãy đặt hai phương án tiêu biểu lên bàn cân:

| Tiêu chí đối chiếu | Phương án A — **Ít lớp đủ dùng (Khuyên dùng)** | Phương án B — **Chẻ vụn quá tay (*Over-engineered*)** |
| :--- | :--- | :--- |
| **Danh sách lớp** | `BioHealth`, `CargoPod`, `Duplio`, `ForagingSession` (+ `MyceliumNodeVault` khi cần bàn giao). | `HpPool`, `ShieldLayer`, `DamageMitigationService`, `HealValidator`, `WeightRule`, `ItemSlotRepository`, `CargoPod`, `GelConsumptionCoordinator`, `EncumbrancePolicy`, `DuplioEntity`, `TurnClock`, `SpotlightTracker`, `SessionController` (`13` lớp!). |
| **Mỗi lớp có bất biến dữ liệu thật không?** | **Có 100%.** Lớp nào cũng giữ cụm biến `private` riêng và có `AssertInvariant()` rõ ràng. | **Không.** Các lớp kiểu `DamageMitigationService`, `HealValidator`, `GelConsumptionCoordinator` không giữ dữ liệu nào — chúng chỉ là một cái hàm bị bọc giả dạng thành `class`! |
| **Độ sâu đường gọi cho 1 hành động** | `2 – 3` bước thẳng tắp (`Session → Duplio → CargoPod / BioHealth`). | `6 – 8` bước nhảy qua lại giữa các file chỉ để trừ `1` gói Gel và cộng `18` HP. |
| **Đổi sức chứa có đụng luật sát thương không?** | **Không.** Đã đạt 100% mục tiêu độc lập giữa `CargoPod` và `BioHealth`. | Cũng không, nhưng phải sửa dây chuyền qua `3–4` lớp trung gian (`WeightRule`, `ItemSlotRepository`, `CargoPod`, `EncumbrancePolicy`). |

#### Ba câu hỏi "Dao cạo Composition" để anh duyệt thiết kế của AI

Mỗi khi AI đề xuất tách thêm một `class X` mới, anh chỉ cần hỏi đúng **3 câu**:
1. **`X` bảo vệ bất biến dữ liệu `private` nào?** Nếu `X` không có biến thành viên nào cần khóa bảo vệ (chỉ có 1 hàm tính toán thuần túy), nó **nên là một phương thức hoặc một hàm phụ trong `namespace {}`**, không phải một `class` riêng!
2. **Hai mảnh dữ liệu này có bao giờ sống rời nhau hoặc đổi luật độc lập không?**
   - `currentHp_` và `bioShield_` luôn khóa chặt trong cùng một đòn sát thương (`ApplyDamage`) và thực thể nào có giáp sinh học cũng có máu → **giữ chung trong `BioHealth`** (tách riêng `HpPool` và `ShieldLayer` chỉ làm đòn sát thương phải điều phối phức tạp vô ích).
   - Ngược lại, `BioHealth` và `CargoPod` có thể sống rời nhau (`Invader` có máu không có kho; hòm đồ có kho không có máu) và đổi luật độc lập → **bắt buộc tách thành 2 lớp**.
3. **Người đọc mới mất bao lâu để lần hết một hành động?** Ở quy mô nền tảng, nếu một hành động như "uống bình máu / dùng gói Gel" buộc phải mở quá `3–4` lớp mới thấy chỗ `currentHp_ += ...`, thiết kế đó đang thừa lớp trung gian!

---

### 08. Vẽ Và Truy Vết Dữ Liệu Đi Xuyên Thành Phần Trong Một Hành Động

Bây giờ ta thực hiện đúng bài thực hành trung tâm của Bài 027: **lần theo từng giọt dữ liệu đi qua các thành phần** khi người chơi ra lệnh `session.ConsumeGelInDarkness()` (dùng `1` gói `mycelium_gel` giữa đêm tối để hồi `+18 HP`, xóa dấu vết đèn pha `Heat = 0` và giảm nhẹ túi `-10g`).

```mermaid
sequenceDiagram
    participant Caller as "Main / Test"
    participant FS as "ForagingSession"
    participant DP as "Duplio (scout_)"
    participant CP as "CargoPod (cargo_)"
    participant BH as "BioHealth (health_)"

    Caller->>FS: ConsumeGelInDarkness()
    FS->>FS: Kiem tra state_ == Exploring
    FS->>DP: TryConsumeMyceliumGel(18)
    DP->>BH: IsAlive() const
    BH-->>DP: true
    DP->>CP: RemoveQuantity("mycelium_gel", 1)
    alt Con >= 1 goi Gel trong khoang
        CP-->>DP: PodOpStatus::Success (-10g)
        DP->>BH: RegenerateOnMycelium(18)
        BH-->>DP: actualHealed (+18 HP, kep <= maxHp_)
        DP-->>FS: GelUseReport{true, Success, actualHealed}
        FS->>FS: searchlightHeat_ = 0, AdvanceNightTick()
        FS-->>Caller: true
    else Het Gel (quantity == 0)
        CP-->>DP: PodOpStatus::InsufficientStock (kho nguyen ven)
        Note over DP,BH: KHONG goi RegenerateOnMycelium!
        DP-->>FS: GelUseReport{false, InsufficientStock, 0}
        Note over FS: KHONG xoa Heat, KHONG tang turn_!
        FS-->>Caller: false
    end
```

Hãy đối chiếu sơ đồ trên bằng **Bảng Truy Vết Số Liệu Cụ Thể** với trạng thái xuất phát của `session`:
- `state_ = Exploring`, `turn_ = 2 / 8`, `searchlightHeat_ = 2`
- `scout_.Health()`: `35 / 60 HP`, `0 / 15 Shield`
- `scout_.Cargo()`: sức chứa `120g` (ngưỡng phạt quá tải `75%` = `90g`), đang chứa `3` `invader_cell` (`75g`) + `1` `theiti_shard` (`15g`) + `1` `mycelium_gel` (`10g`) → Tổng `100 / 120g` (**đang quá tải `>= 90g`**).

| Bước | Nơi xử lý | Đầu vào nhận | Thay đổi trạng thái thực tế | Kết quả trả về |
| :---: | :--- | :--- | :--- | :--- |
| **1** | `ForagingSession::ConsumeGelInDarkness` | *(không tham số)* | Kiểm tra `state_ == Exploring` (đúng) → ủy quyền xuống `scout_`. | Gọi bước 2 |
| **2** | `Duplio::TryConsumeMyceliumGel` | `healPerPack = 18` | Kiểm tra `health_.IsAlive()` (`35 > 0`, đúng) và `18 > 0`. | Gọi bước 3 |
| **3** | `CargoPod::RemoveQuantity` | `id = "mycelium_gel"`, `qty = 1` | Giảm ngăn `mycelium_gel` từ `1 → 0`. Tổng tải giảm từ **`100g → 90g`**. Kiểm `AssertInvariant()`. | `PodOpStatus::Success` |
| **4** | `BioHealth::RegenerateOnMycelium` | `healAmount = 18` | `missing = 60 - 35 = 25` → hồi đủ `+18 HP`: `currentHp_` tăng từ **`35 → 53`**. | `18` |
| **5** | `Duplio::TryConsumeMyceliumGel` | Nhận `18` từ `health_` | Kiểm `AssertInvariant()` của `Duplio`. | `GelUseReport{true, Success, 18}` |
| **6** | `ForagingSession::ConsumeGelInDarkness` | `report.consumed == true` | Xóa `searchlightHeat_` từ **`2 → 0`**. Gọi `AdvanceNightTick()`: tăng `turn_` lên **`3`**. Kiểm tra `scout_.IsEncumbered()`: tải `90g >= 90g` (vẫn chạm ngưỡng!) → phạt `-4 HP` qua `scout_.TakeHazardDamage(4)` → HP còn **`49 / 60`**. | `true` |

> [!NOTE]
> **Nhìn kỹ bước 3 và bước 6:**
> Nhờ bảng truy vết xuyên thành phần, anh phát hiện ngay một chi tiết gameplay sống động mà đọc lướt rất dễ sót: từ `100g` dùng `1` gói Gel (`-10g`) xuống `90g` vẫn **vừa chạm ngưỡng quá tải `>= 90g`** nên cuối nhịp `Duplio` vẫn mất `-4 HP` (từ `53` xuống `49 HP`). Và nếu ở lần bấm kế tiếp người chơi lại gọi `ConsumeGelInDarkness()` khi Gel đã bằng `0`, luồng dừng ngay ở **Bước 3** (`InsufficientStock`): **không hồi máu lậu, không xóa `Heat`, không mất lượt `turn_`** — tính nguyên tử (*atomicity*) được giữ trọn qua cả 3 tầng lớp!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Trong trạng thái ngay trước khi bấm dùng Gel ở bảng trên (`100 / 120g`, `35 / 60 HP`), nếu người chơi nhanh trí bấm `JettisonCargoInDarkness("theiti_shard", 1)` (`-15g`, thao tác vứt bỏ phản xạ không tốn nhịp) **trước**, rồi mới bấm `ConsumeGelInDarkness()`, thì kết thúc nhịp `3` máu của `Duplio` là bao nhiêu?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> 1. Vứt `1` `theiti_shard` (`-15g`) đưa tải từ `100g` xuống **`85g`** (vẫn ở nhịp `2`, máu `35 HP`).
> 2. Bấm `ConsumeGelInDarkness()`: rút `1` Gel (`-10g`) đưa tải xuống **`75 / 120g`** (`< 90g` → **đã thoát ngưỡng quá tải!**); máu hồi `+18` lên **`53 / 60 HP`**; `AdvanceNightTick()` tăng nhịp lên `3` và **không bị trừ `-4 HP` quá tải** nữa! Kết quả cuối nhịp `3`: **`53 / 60 HP`** (lời được `4 HP` sinh tử nhờ quyết định vứt bớt đồ trước khi hồi phục).
> </details>

---

# CHẶNG 3 — PHẦN III. KỸ THUẬT GIAO TIẾP GIỮA LỚP CHỨA VÀ LỚP THÀNH PHẦN

### 09. Khởi Tạo Thành Phần Không Có Default Constructor Trong Member Initializer List

Hãy nhìn lại khai báo constructor của `CargoPod` ở Mục 04:

```cpp
class CargoPod {
public:
    explicit CargoPod(int maxWeightGrams); // CHỈ có constructor 1 tham số — KHÔNG có CargoPod()!
    // ...
};
```

Ta cố ý **không** cung cấp `CargoPod() = default;` vì một khoang chứa phải được chỉ định rõ sức chứa ngay lúc tạo. Theo luật của Bài 026 (Mục 04), ngay khi `CargoPod` có constructor 1 tham số, default constructor tự sinh biến mất.

Điều này tạo ra một **chốt chặn an toàn tuyệt vời** cho lớp chứa `Duplio`:
- Nếu người viết constructor `Duplio` quên liệt kê `cargo_{cargoCapacityGrams}` trong **Member Initializer List**, trình biên dịch sẽ cố tìm `CargoPod::CargoPod()` ở Bước 3 trước khi vào thân hàm, và **báo lỗi biên dịch ngay lập tức**! Không bao giờ có chuyện một `Duplio` ra đời với cái khoang quên cấu hình.
- Cách viết chuẩn C++20 trong `duplio.cpp`:

```cpp
Duplio::Duplio(
    const std::string& callsign,
    int maxHp,
    int maxShield,
    int cargoCapacityGrams,
    int startingGelCount)
    : callsign_{callsign.empty() ? kFallbackCallsign : callsign},
      health_{callsign_, maxHp, maxShield},                                  // 1. Truyền xuống BioHealth
      cargo_{cargoCapacityGrams},                                            // 2. Truyền xuống CargoPod
      encumbranceThresholdGrams_{ComputeEncumbranceThreshold(cargo_.MaxWeightGrams())} { // 3. Đọc từ cargo_ ĐÃ SỐNG!
    // Khi vào tới đây, cả health_ lẫn cargo_ đã sống và hợp lệ 100%!
    RegisterStandardDevourerCatalog(cargo_);
    // ... nạp số gói Gel ban đầu (kẹp không vượt chỗ trống) rồi gọi AssertInvariant()
}
```

Chú ý trình tự tinh tế trên 4 dòng của initializer list:
1. `callsign_` được chuẩn hóa trước (nếu chuỗi rỗng thì thay bằng `"DUP-Unnamed"`).
2. `health_` nhận chính `callsign_` (đã khai báo và khởi tạo ngay dòng trên!) làm `ownerTag` — không bao giờ bị lệch tên giữa `Duplio` và `BioHealth`.
3. `cargo_` nhận `cargoCapacityGrams` (nếu âm hoặc `0`, constructor của `CargoPod` đã tự kẹp lên `1g`).
4. `encumbranceThresholdGrams_` khai báo **sau** `cargo_`, nên nó đọc `cargo_.MaxWeightGrams()` (giá trị **đã được kẹp biên sạch sẽ**) để tính mốc `75%`!

---

### 10. Cho Bên Ngoài Đọc Thành Phần Mà Không Mở Cửa Hậu: `const Component&` vs `Component&`

Khi HUD, hệ thống log hoặc bộ ca thử cần biết máu, giáp, trọng lượng hiện tại của `Duplio`, người thiết kế đứng trước **ba lựa chọn**:

#### Lựa chọn 1 (Cấm kỵ): Trả về tham chiếu KHÔNG `const` (`BioHealth& Health()`)

```cpp
// ❌ CỬA HẬU NGUY HIỂM: trao quyền sửa trực tiếp ruột thành phần cho bên ngoài!
class BadDuplio {
public:
    BioHealth& Health() { return health_; }
    CargoPod& Cargo() { return cargo_; }
private:
    BioHealth health_;
    CargoPod cargo_;
    int encumbranceThresholdGrams_{90};
};
```

Chỉ một dòng `CargoPod& Cargo()` tưởng như "tiện tay", toàn bộ lớp vỏ bảo vệ của `BadDuplio` sụp đổ:
- Bên ngoài gọi thẳng `scout.Cargo().ResizeCapacity(200);` → `cargo_` đổi lên `200g`, nhưng `scout.encumbranceThresholdGrams_` vẫn kẹt ở **`90g`** cũ (lẽ ra phải là `150g`)!
- Tệ hơn nữa, trên `ForagingSession`, nếu lộ `Duplio& Scout()`, bên ngoài gọi `session.Scout().TakeHazardDamage(999);` giết chết `Duplio` xuống `0 HP` trong khi `session.State()` vẫn đang là **`ExpeditionState::Exploring`** — tạo ra một xác sống `0 HP` vẫn tiếp tục đi dạo trong đêm!

#### Lựa chọn 2 (Rườm rà không cần thiết): Nhân bản hàng chục getter mỏng (*Pass-through Boilerplate*)

Một số người sợ lộ thành phần nên đóng kín `health_` và `cargo_`, rồi chép lại toàn bộ `12` hàm đọc của hai thành phần lên `Duplio`: `CurrentHp()`, `MaxHp()`, `BioShield()`, `MaxShield()`, `IsAlive()`, `TotalWeightGrams()`, `MaxWeightGrams()`, `RemainingWeightGrams()`, `SlotCount()`, `QuantityOf(...)`... Rồi lên `ForagingSession` lại chép tiếp `12` hàm đó một lần nữa! Hễ `BioHealth` thêm một hàm đọc mới `WasSanitized() const`, anh phải đi mở 3 lớp bên trên viết thêm 3 hàm chuyển tiếp vô nghĩa.

#### Lựa chọn 3 (Chuẩn C++20 Thực Chiến): Getter đọc `const Component&` + Hành vi sửa đi qua lớp chủ quản

```cpp
class Duplio {
public:
    // ✅ MỌI THAO TÁC SỬA phải đi qua hành vi có kiểm soát của Duplio:
    DamageReport TakeHazardDamage(int rawDamage);
    GelUseReport TryConsumeMyceliumGel(int healPerPack);
    bool ResizeCargoPod(int newMaxWeightGrams); // Sửa cargo_ VÀ đồng bộ luôn encumbranceThresholdGrams_!

    // ✅ CHO ĐỌC 0-COPY toàn bộ thành phần qua const reference:
    const BioHealth& Health() const { return health_; }
    const CargoPod& Cargo() const { return cargo_; }
    // ...
};
```

Giải pháp này đạt cả hai vế cùng lúc:
- **Đọc cực gọn, `0` byte sao chép:** Bên ngoài viết `scout.Health().CurrentHp()`, `scout.Cargo().QuantityOf("theiti_shard")`, thậm chí trên `ForagingSession` viết `session.Scout().Cargo().TotalWeightGrams()` mà không cần nhân bản 12 hàm mỏng, cũng không chép một byte nào của `std::vector` hay `std::string`.
- **Khóa cứng mọi cửa hậu lúc biên dịch:** Vì `Health()` trả về **`const BioHealth&`**, chỉ các `method const` của `BioHealth` mới gọi được. Bất kỳ ai viết `scout.Health().ApplyDamage(10);` hay `scout.Cargo().ResizeCapacity(200);` đều bị trình biên dịch chặn đứng ngay tại chỗ!

---

### 11. Bất Biến Nội Bộ Thành Phần vs Bất Biến Liên Thành Phần (*Cross-Component Invariants*)

Khi ghép nhiều đối tượng vào nhau, có **hai tầng bất biến** cùng tồn tại song song:

1. **Tầng 1 — Bất biến nội bộ từng thành phần (*Intra-component invariant*):**
   - Do chính `BioHealth::AssertInvariant()` và `CargoPod::AssertInvariant()` tự kiểm.
   - Lớp chứa `Duplio` **không cần viết lại** `assert(health_.CurrentHp() <= health_.MaxHp())` — việc của `BioHealth` đã có `BioHealth` lo!
2. **Tầng 2 — Bất biến liên thành phần (*Cross-component invariant*):**
   - Là mối ràng buộc **giữa thành phần này với thành phần kia** (hoặc giữa thành phần với trạng thái của lớp chứa) — thứ mà từng thành phần lẻ không thể tự biết.
   - Trong `Duplio`: `encumbranceThresholdGrams_ == max(1, (cargo_.MaxWeightGrams() * 3) / 4)`.
   - Trong `ForagingSession`:
     - Nếu `!scout_.Health().IsAlive()` thì **bắt buộc** `state_ == ExpeditionState::Finished` và `endReason_ == EndReason::KilledInDarkness`.
     - Nếu `rewardCommitted_ == true` thì **bắt buộc** `state_ == ExpeditionState::Finished`, `endReason_ == EndReason::ExtractedToNode`, và khoang của `scout_` đã rút sạch `theiti_shard` cùng `invader_cell` về `0`.

Để giữ vững bất biến liên thành phần, mọi phương thức điều phối trên lớp chứa cần được thiết kế theo một **Function Contract (Hợp đồng hàm)** rõ ràng. Hãy xem hợp đồng của phương thức nhạy cảm nhất — bàn giao chiến lợi phẩm về Hạch Rễ:

| Mục hợp đồng | Nội dung của `bool ForagingSession::ExtractToNode(MyceliumNodeVault& targetVault)` |
| :--- | :--- |
| **Tiền điều kiện (*Preconditions*)** | `state_ == ExpeditionState::Exploring`, `!rewardCommitted_`, và `scout_.Health().IsAlive()`. Nếu vi phạm bất kỳ điều nào → trả về `false`, không sửa gì cả. |
| **Chuỗi biến đổi trạng thái** | 1. Đọc số `theiti_shard` và `invader_cell` đang có trong `scout_.Cargo()`. 2. Gọi `scout_.DropLoot(...)` rút sạch hai món đó trong khoang về `0`. 3. Cộng đúng số lượng vừa rút vào `targetVault.DepositHarvest(...)`. 4. Gắn `rewardCommitted_ = true`, `state_ = Finished`, `endReason_ = ExtractedToNode`. |
| **Hậu điều kiện (*Postconditions*)** | Chiến lợi phẩm chỉ chuyển chỗ từ `scout_` sang `targetVault` **đúng 1 lần** (tổng bảo toàn, không nhân đôi đồ); mọi lời gọi `ExtractToNode` lần thứ 2 trở đi đều bị từ chối ở tiền điều kiện và trả `false`. |

---

### 12. Vòng Đời Của Tham Chiếu Trỏ Vào Thành Phần (`const BioHealth&`)

Vì `scout.Health()` trả về một **tham chiếu** (`const BioHealth&`), quy tắc sống còn về vòng đời từ Bài 026 (Mục 14) áp dụng nguyên vẹn cho chuỗi gọi lồng nhau:

> Subobject `health_` sống bên trong `scout_`, còn `scout_` sống bên trong `session`. Do đó, một tham chiếu `const BioHealth&` lấy ra từ `session.Scout().Health()` **chỉ hợp lệ chừng nào đối tượng gốc ngoài cùng (`session`) còn sống**!

Hãy phân biệt rõ hai trường hợp chỉ cách nhau đúng một biến có tên hay không tên:

```cpp
// ✅ AN TOÀN: session là biến cục bộ có tên, sống hết block hiện tại
ForagingSession session{"DUP-Safe", 70, 15, 120, 1, 6};
const BioHealth& hpView{session.Scout().Health()};
std::cout << hpView.CurrentHp() << "/" << hpView.MaxHp() << "\n"; // Hợp lệ 100%!

// ❌ THAM CHIẾU TREO (Undefined Behavior): gọi chuỗi trên đối tượng tạm!
const BioHealth& deadView{
    ForagingSession{"DUP-Temp", 70, 15, 120, 1, 6}.Scout().Health()
}; // Cuối dấu ';' này, ForagingSession tạm BỊ HỦY -> kéo theo scout_ và health_ chết sạch!
std::cout << deadView.CurrentHp() << "\n"; // ❌ Đọc vùng nhớ của đối tượng đã chết!
```

Ở trường hợp thứ hai, như anh đã học ở Bài 026, luật kéo dài vòng đời (*lifetime extension*) của C++ **không áp dụng** khi đi qua lời gọi phương thức `.Scout().Health()`. Muốn giữ một cái nhìn `const BioHealth&` để đọc nhiều dòng HUD, hãy luôn chắc chắn đối tượng chủ sở hữu ngoài cùng đang là một biến có tên còn nằm trong phạm vi sống!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Đồng đội đề xuất thêm phương thức `CargoPod& Duplio::MutableCargo() { return cargo_; }` để *"lúc viết test muốn nhét nhanh vật phẩm đỡ phải gọi qua `Duplio`"*. Anh hãy chỉ ra **hai bất biến** có thể bị phá vỡ ngay lập tức bởi phương thức `1` dòng này.
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> 1. **Bất biến ngưỡng quá tải của `Duplio`:** Ai đó gọi `scout.MutableCargo().ResizeCapacity(200)` sẽ đổi `maxWeightGrams_` của `cargo_` lên `200g` mà bỏ qua bước cập nhật `encumbranceThresholdGrams_` của `Duplio` (vẫn kẹt ở `90g` thay vì `150g`).
> 2. **Bất biến trạng thái sinh tử của `Duplio`:** Một `Duplio` đã tử trận (`0 HP`) vốn cấm mọi thao tác nhặt/vứt đồ trong `CollectLoot`/`DropLoot`, nhưng qua `MutableCargo().AddQuantity(...)` xác chết lại nhặt thêm được đồ vào túi!
> </details>

---

# CHẶNG 4 — PHẦN IV. 4 BẪY THIẾT KẾ & BIÊN DỊCH KHI LÀM COMPOSITION

*(Mọi thông báo lỗi/cảnh báo dưới đây đều được trích nguyên văn từ trình biên dịch GCC 13.3 và AddressSanitizer với chuẩn `-std=c++20 -Wall -Wextra`.)*

### 13. Bẫy 1 — Phụ Thuộc `#include` Vòng Tròn (*Circular Include*) Dù Đã Có `#pragma once`

Khi chưa dứt khoát nguyên tắc *"thành phần không được biết về vật chứa nó"*, người mới (hoặc AI) rất dễ viết hai tệp `.h` trỏ qua trỏ lại vào nhau. Ví dụ: muốn `BadCargoPod` tự trừ máu `BadDuplio` ngay lúc nhét đồ quá nặng:

```cpp
// tệp: bad_duplio.h
#pragma once
#include "bad_cargo_pod.h"

class BadDuplio {
public:
    void ApplyStrain(int dmg);
private:
    BadCargoPod pod_;
};
```

```cpp
// tệp: bad_cargo_pod.h
#pragma once
#include "bad_duplio.h"

class BadCargoPod {
public:
    void CheckOverload(BadDuplio& owner); // ❌ LỖI BIÊN DỊCH!
private:
    int weight_{0};
};
```

Nhiều người ngạc nhiên khi thấy GCC 13.3 báo lỗi dù cả hai tệp đều có `#pragma once`:

```text
bad_cargo_pod.h:6:24: error: 'BadDuplio' has not been declared
    6 |     void CheckOverload(BadDuplio& owner);
      |                        ^~~~~~~~~
```

**Lần theo bộ tiền xử lý (*Preprocessor*) từng bước để thấy rõ vì sao `#pragma once` không cứu được phụ thuộc vòng:**
1. `main.cpp` gọi `#include "bad_duplio.h"`. Trình biên dịch đánh dấu: *"Đã mở `bad_duplio.h` rồi, không mở lần 2!"*
2. Ngay dòng 2 của `bad_duplio.h` (khi **chưa kịp đọc tới dòng `class BadDuplio`**!), nó nhảy sang `#include "bad_cargo_pod.h"`.
3. Dòng 2 của `bad_cargo_pod.h` gọi ngược `#include "bad_duplio.h"`. Vì `bad_duplio.h` đã bị đánh dấu ở bước 1, `#pragma once` **bỏ qua luôn** để chống lặp vô tận!
4. Trình biên dịch đi xuống dòng 6 của `bad_cargo_pod.h`, gặp chữ `BadDuplio&` trong khi `class BadDuplio` vẫn nằm chờ ở dưới dòng 2 của tệp kia chưa được đọc tới → **nổ lỗi `'BadDuplio' has not been declared`**!

**Cách sửa tận gốc bằng tư duy chia trách nhiệm:** `CargoPod` chỉ phụ trách tính gram và báo trạng thái; việc "quá tải thì trừ máu ai" là trách nhiệm của lớp bên trên (`Duplio` / `ForagingSession`). Xóa `#include "bad_duplio.h"` khỏi tệp khoang chứa là đồ thị trở lại một chiều sạch sẽ ngay lập tức.

---

### 14. Bẫy 2 — Gọi Hàm Sửa Thành Phần Qua Getter `const T&` (Và Vì Sao Lỗi Này Là Tin Mừng!)

Khi anh áp dụng chuẩn getter `const BioHealth& Health() const` ở Mục 10, nếu một đoạn code bên ngoài (hoặc AI) cố tình đi đường tắt trừ máu trực tiếp lên thành phần:

```cpp
Duplio scout{"DUP-09", 80, 20, 120, 1};
scout.Health().ApplyDamage(999); // ❌ Bị chặn ngay lúc biên dịch!
```

GCC 13.3 lập tức từ chối biên dịch với thông báo quen thuộc từ Bài 025:

```text
error: passing 'const BioHealth' as 'this' argument discards qualifiers [-fpermissive]
    8 |     scout.Health().ApplyDamage(999);
      |     ~~~~~~~~~~~~~~~~~~~~~~~~~~^~~~~
note: in call to 'DamageReport BioHealth::ApplyDamage(int)'
```

Đừng sửa lỗi này bằng cách xóa chữ `const` ở `Health()`! Thông báo lỗi đang **bảo vệ kiến trúc cho anh**: nó nhắc người gọi rằng muốn gây sát thương lên `scout`, phải đi qua cửa chính `scout.TakeHazardDamage(999)` (hoặc ở cấp phiên chuyến đi là `session.ScavengeInDarkness(...)`), nơi mọi bất biến liên thành phần được cập nhật đồng bộ.

---

### 15. Bẫy 3 — Đọc Phương Thức Của Thành Phần Chưa Sinh Ra (`-Wreorder` + `-Wuninitialized`)

Ở Bài 026 (Mục 06), anh đã biết các biến `int` khởi tạo theo **thứ tự khai báo**. Khi lên Composition, bẫy này còn tinh vi hơn vì ta thường gọi một `method const` của thành phần A để tính giá trị khởi tạo cho biến B:

```cpp
class MisorderedDuplio {
public:
    explicit MisorderedDuplio(int cap)
        : cargo_{cap},
          threshold_{(cargo_.MaxWeightGrams() * 3) / 4} { // Đọc cargo_ trong khi cargo_ CHƯA SINH!
    }
private:
    int threshold_{0}; // ❌ Khai báo TRƯỚC cargo_ -> khởi tạo TRƯỚC!
    CargoPod cargo_;   // Khai báo SAU -> khởi tạo SAU!
};
```

Trên GCC 13.3 với `-Wall -Wextra`, trình biên dịch bắn liên tiếp **hai cảnh báo kép** (và thành lỗi cứng khi bật `-Werror`):

```text
warning: 'MisorderedDuplio::cargo_' will be initialized after [-Wreorder]
warning:   'int MisorderedDuplio::threshold_' [-Wreorder]
warning: member 'MisorderedDuplio::cargo_' is used uninitialized [-Wuninitialized]
   29 |           threshold_{(cargo_.MaxWeightGrams() * 3) / 4} {
      |                       ^~~~~~
```

**Bản chất:** Ở thời điểm CPU tính `threshold_`, vùng nhớ của `cargo_` trên Stack mới chỉ là những byte rác chưa chạy `CargoPod::CargoPod(cap)`. Gọi `cargo_.MaxWeightGrams()` trên một đối tượng chưa bắt đầu vòng đời là *undefined behavior*!
**Cách sửa chuẩn:** Trong phần `private`, luôn đặt các thành phần nền (`health_`, `cargo_`) **lên trên**, và đặt các biến dẫn xuất phụ thuộc vào chúng (`encumbranceThresholdGrams_`) **xuống dưới**, đồng thời viết initializer list khớp đúng thứ tự đó.

---

### 16. Bẫy 4 — Nhét Đối Tượng Dùng Chung (`MyceliumNodeVault`) Làm Thành Viên Theo Giá Trị

Đây là lỗi logic nguy hiểm nhất vì **code biên dịch xanh 100%, không có một cảnh báo nào**, nhưng dữ liệu gameplay mất sạch một cách bí ẩn:

```cpp
// ❌ BUG LOGIC: Lưu bản sao của kho Hạch Rễ làm thành viên bên trong phiên chạy!
class BuggyRunner {
public:
    explicit BuggyRunner(MyceliumNodeVault vault)
        : vault_{vault} { // Chép thành một kho RIÊNG nằm trong BuggyRunner!
    }
    void BankThreeShards() {
        vault_.DepositHarvest(3, 0); // Cộng +3 Theiti vào bản sao nội bộ vault_!
    }
private:
    MyceliumNodeVault vault_; // Chết ngay khi BuggyRunner ra khỏi scope!
};

int main() {
    MyceliumNodeVault campaignVault{"NODE-MAIN"};
    {
        BuggyRunner runner{campaignVault};
        runner.BankThreeShards(); // Bên trong runner có 3 Theiti...
    } // ~BuggyRunner() hủy luôn bản sao vault_!
    // Ở đây campaignVault.BankedTheiti() VẪN BẰNG 0!
}
```

**Bản chất bộ nhớ:** `campaignVault` nằm ở Stack frame của `main`. `runner.vault_` là một vùng nhớ **hoàn toàn khác** nằm bên trong `runner`. Mọi lệnh `DepositHarvest` chỉ đổ tinh thể `Theiti` vào cái hòm bản sao sắp bị đốt bỏ ở dấu `}`!

**Cách sửa chuẩn trong phạm vi Bài 021–027:** Không khai báo `vault_` làm thành viên của phiên chạy. Hãy để `campaignVault` sống ở tầng chiến dịch (`main`), và truyền tham chiếu **`MyceliumNodeVault& targetVault`** trực tiếp vào đúng phương thức bàn giao `session.ExtractToNode(campaignVault)`! *(Sang Bài 028–029, khi một đối tượng thực sự cần giữ liên kết lâu dài tới một đối tượng sống bên ngoài qua nhiều nhịp, anh sẽ học công cụ chuyên dụng cho việc đó là con trỏ `T*` kèm quy tắc Ownership rõ ràng.)*

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> 1. Vì sao hai tệp `a.h` và `b.h` đều có `#pragma once` ở dòng đầu tiên nhưng `#include` chéo nhau vẫn gây lỗi biên dịch `'A' has not been declared`?
> 2. Dòng `const BioHealth& hp{SpawnTemporaryScout().Health()};` bị GCC 13 cảnh báo cờ gì lúc biên dịch, và AddressSanitizer bắt lỗi gì lúc chạy nếu `ownerTag_` là một chuỗi dài hơn bộ đệm SSO?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> 1. Vì `#pragma once` chỉ ngăn việc dán lặp một tệp lần thứ hai. Khi `a.h` nhảy sang `b.h` trước khi dòng `class A` kịp xuất hiện, `b.h` gọi ngược `a.h` thì bị `#pragma once` chặn lại → `b.h` đọc tiếp xuống thân mình trong khi tên `A` chưa hề được khai báo.
> 2. Lúc biên dịch GCC 13 phát cảnh báo **`-Wdangling-reference`** (`possibly dangling reference to a temporary`). Lúc chạy, đối tượng `Duplio` tạm bị hủy ở dấu `;` khiến `~BioHealth()` giải phóng vùng nhớ chuỗi của `ownerTag_`; khi đọc lại `hp.OwnerTag()`, AddressSanitizer báo lỗi **`heap-use-after-free`** ngay tại dòng đọc!
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB: 2 CHƯƠNG TRÌNH C++20 ĐÃ KIỂM CHỨNG THỰC TẾ

### 17. Lab 01 (1 File Độc Lập): Quan Sát Bộ Nhớ, Thứ Tự Sống/Chết & Luồng Dữ Liệu Xuyên Thành Phần

Lab 01 gói gọn trong 1 tệp `poa27_lab1_composition_flow.cpp` có gắn log tạo/hủy để anh quan sát trực tiếp bằng mắt thường 4 sự thật cơ học:
1. `sizeof(ComposedDuplio)` chứa trọn kích thước của cả `TraceBioHealth` lẫn `TraceCargoPod` (kiểm chứng ngay lúc biên dịch bằng `static_assert`).
2. Thứ tự constructor: `TraceBioHealth` → `TraceCargoPod` → thân `ComposedDuplio`; thứ tự destructor ngược lại hoàn toàn.
3. Hành động `TryConsumeGelPack` đi xuyên từ `CargoPod` sang `BioHealth` khi còn Gel, và chặn đứng nguyên tử ngay tại `CargoPod` khi hết Gel.
4. Đổi sức chứa `ResizePod` từ chối mức thu nhỏ làm vỡ bất biến (`80g < 90g` đang mang) và cho phép mở rộng (`160g`, cập nhật ngưỡng quá tải lên `120g`) mà không hề đụng chạm tới `TraceBioHealth`.

```cpp
// poa27_lab1_composition_flow.cpp
// Lab 01 - Bai 027: Quan sat bo nho, thu tu khoi tao/huy va luong du lieu xuyen thanh phan
#include <algorithm>
#include <cassert>
#include <iostream>
#include <string>
#include <vector>

enum class PodOpStatus {
    Success,
    InvalidInput,
    IdNotFound,
    OverCapacity,
    InsufficientStock
};

struct SporeItem {
    std::string id{};
    int unitWeightGrams{1};
    int quantity{0};
};

// Thanh phan 1: Sinh menh & mang nhay (KHONG biet gi ve kho hang)
class TraceBioHealth {
public:
    TraceBioHealth(const std::string& ownerTag, int maxHp, int maxShield)
        : ownerTag_{ownerTag.empty() ? "Unassigned" : ownerTag},
          maxHp_{(maxHp < 1) ? 1 : maxHp},
          currentHp_{maxHp_},
          maxShield_{(maxShield < 0) ? 0 : maxShield},
          bioShield_{maxShield_} {
        std::cout << "    [1.CTOR] TraceBioHealth '" << ownerTag_
                  << "' (" << currentHp_ << "/" << maxHp_
                  << " HP, Shield " << bioShield_ << ")\n";
    }

    ~TraceBioHealth() {
        std::cout << "    [3.DTOR] TraceBioHealth '" << ownerTag_
                  << "' (con " << currentHp_ << "/" << maxHp_ << " HP)\n";
    }

    int ApplyDamage(int rawDamage) {
        if (rawDamage <= 0 || currentHp_ <= 0) {
            return 0;
        }
        const int absorbed{(rawDamage < bioShield_) ? rawDamage : bioShield_};
        bioShield_ -= absorbed;
        const int rem{rawDamage - absorbed};
        const int lost{(rem < currentHp_) ? rem : currentHp_};
        currentHp_ -= lost;
        return lost;
    }

    int Regenerate(int healAmount) {
        if (healAmount <= 0 || currentHp_ <= 0) {
            return 0;
        }
        const int missing{maxHp_ - currentHp_};
        const int healed{(healAmount < missing) ? healAmount : missing};
        currentHp_ += healed;
        return healed;
    }

    int CurrentHp() const { return currentHp_; }
    int MaxHp() const { return maxHp_; }
    int BioShield() const { return bioShield_; }
    bool IsAlive() const { return currentHp_ > 0; }

private:
    std::string ownerTag_{"Unassigned"};
    int maxHp_{100};
    int currentHp_{100};
    int maxShield_{0};
    int bioShield_{0};
};

// Thanh phan 2: Khoang vat pham (KHONG biet gi ve HP hay giap)
class TraceCargoPod {
public:
    explicit TraceCargoPod(int maxWeightGrams)
        : maxWeightGrams_{(maxWeightGrams < 1) ? 1 : maxWeightGrams} {
        slots_.push_back(SporeItem{"theiti_shard", 15, 0});
        slots_.push_back(SporeItem{"mycelium_gel", 10, 0});
        slots_.push_back(SporeItem{"invader_cell", 25, 0});
        std::cout << "    [2.CTOR] TraceCargoPod (0/" << maxWeightGrams_ << "g)\n";
    }

    ~TraceCargoPod() {
        std::cout << "    [2.DTOR] TraceCargoPod (dang chua "
                  << TotalWeightGrams() << "/" << maxWeightGrams_ << "g)\n";
    }

    PodOpStatus AddQuantity(const std::string& id, int qty) {
        if (id.empty() || qty <= 0) {
            return PodOpStatus::InvalidInput;
        }
        for (auto& slot : slots_) {
            if (slot.id == id) {
                const int addedW{slot.unitWeightGrams * qty};
                if (TotalWeightGrams() + addedW > maxWeightGrams_) {
                    return PodOpStatus::OverCapacity;
                }
                slot.quantity += qty;
                return PodOpStatus::Success;
            }
        }
        return PodOpStatus::IdNotFound;
    }

    PodOpStatus RemoveQuantity(const std::string& id, int qty) {
        if (id.empty() || qty <= 0) {
            return PodOpStatus::InvalidInput;
        }
        for (auto& slot : slots_) {
            if (slot.id == id) {
                if (qty > slot.quantity) {
                    return PodOpStatus::InsufficientStock;
                }
                slot.quantity -= qty;
                return PodOpStatus::Success;
            }
        }
        return PodOpStatus::IdNotFound;
    }

    bool ResizeCapacity(int newMaxGrams) {
        if (newMaxGrams < 1 || newMaxGrams < TotalWeightGrams()) {
            return false;
        }
        maxWeightGrams_ = newMaxGrams;
        return true;
    }

    int TotalWeightGrams() const {
        int total{0};
        for (const auto& slot : slots_) {
            total += slot.unitWeightGrams * slot.quantity;
        }
        return total;
    }

    int MaxWeightGrams() const { return maxWeightGrams_; }

    int QuantityOf(const std::string& id) const {
        for (const auto& slot : slots_) {
            if (slot.id == id) {
                return slot.quantity;
            }
        }
        return 0;
    }

private:
    int maxWeightGrams_{120};
    std::vector<SporeItem> slots_{};
};

// Thuc the ghep thanh phan: Duplio CO MOT TraceBioHealth va CO MOT TraceCargoPod
class ComposedDuplio {
public:
    ComposedDuplio(
        const std::string& callsign,
        int maxHp,
        int maxShield,
        int podCapacityGrams,
        int startingGel)
        : callsign_{callsign.empty() ? "DUP-00" : callsign},
          health_{callsign_, maxHp, maxShield},
          cargo_{podCapacityGrams},
          encumbranceLimitGrams_{std::max(1, (cargo_.MaxWeightGrams() * 3) / 4)} {
        if (startingGel > 0) {
            cargo_.AddQuantity("mycelium_gel", startingGel);
        }
        std::cout << "    [3.CTOR] ComposedDuplio '" << callsign_
                  << "' san sang (nguong nang >= "
                  << encumbranceLimitGrams_ << "g)\n";
    }

    ~ComposedDuplio() {
        std::cout << "    [1.DTOR] ComposedDuplio '" << callsign_
                  << "' ket thuc than destructor TRUOC khi huy thanh phan\n";
    }

    int TakeDamage(int rawDamage) {
        return health_.ApplyDamage(rawDamage);
    }

    PodOpStatus PickUpLoot(const std::string& id, int qty) {
        if (!health_.IsAlive()) {
            return PodOpStatus::InvalidInput;
        }
        return cargo_.AddQuantity(id, qty);
    }

    // Hanh dong di xuyen 2 thanh phan: rut Gel o CargoPod -> hoi HP o BioHealth
    bool TryConsumeGelPack(int healAmount) {
        std::cout << "  -> [ACTION] TryConsumeGelPack(+" << healAmount << " HP):\n";
        if (!health_.IsAlive()) {
            std::cout << "     [STOP] Duplio da guc, tu choi dung Gel.\n";
            return false;
        }
        const PodOpStatus status{cargo_.RemoveQuantity("mycelium_gel", 1)};
        if (status != PodOpStatus::Success) {
            std::cout << "     [STOP] CargoPod tu choi (khong con Gel) -> BioHealth GIU NGUYEN "
                      << health_.CurrentHp() << "/" << health_.MaxHp() << " HP.\n";
            return false;
        }
        const int healed{health_.Regenerate(healAmount)};
        std::cout << "     [OK  ] CargoPod -1 Gel (con " << cargo_.TotalWeightGrams()
                  << "/" << cargo_.MaxWeightGrams() << "g) -> BioHealth +"
                  << healed << " HP (len " << health_.CurrentHp()
                  << "/" << health_.MaxHp() << " HP).\n";
        return true;
    }

    bool ResizePod(int newMaxGrams) {
        if (!cargo_.ResizeCapacity(newMaxGrams)) {
            return false;
        }
        encumbranceLimitGrams_ = std::max(1, (cargo_.MaxWeightGrams() * 3) / 4);
        return true;
    }

    // Chi tra const reference: ben ngoai DOC duoc nhung KHONG SUA truc tiep duoc!
    const TraceBioHealth& Health() const { return health_; }
    const TraceCargoPod& Cargo() const { return cargo_; }
    int EncumbranceLimitGrams() const { return encumbranceLimitGrams_; }
    bool IsEncumbered() const {
        return cargo_.TotalWeightGrams() >= encumbranceLimitGrams_;
    }

private:
    std::string callsign_{"DUP-00"};
    TraceBioHealth health_;
    TraceCargoPod cargo_;
    int encumbranceLimitGrams_{90};
};

int main() {
    std::cout << "=== CANH 1: Bo cuc kich thuoc & thu tu khoi tao Composition ===\n";
    std::cout << "  sizeof(TraceBioHealth) >= " << sizeof(TraceBioHealth) << " bytes\n";
    std::cout << "  sizeof(TraceCargoPod)  >= " << sizeof(TraceCargoPod) << " bytes\n";
    std::cout << "  sizeof(ComposedDuplio) >= " << sizeof(ComposedDuplio)
              << " bytes (chua ca 2 thanh phan ngay ben trong)\n";
    static_assert(
        sizeof(ComposedDuplio) >= sizeof(TraceBioHealth) + sizeof(TraceCargoPod),
        "Composed object chua toan bo cac subobject thanh phan");

    {
        ComposedDuplio scout{"Duplio-DUP27", 60, 15, 120, 1};

        std::cout << "\n=== CANH 2: Luong du lieu xuyen 2 thanh phan (Gel -> HP) ===\n";
        scout.TakeDamage(40); // 15 vao Shield, 25 vao HP -> con 35/60 HP
        scout.PickUpLoot("invader_cell", 3); // +75g
        scout.PickUpLoot("theiti_shard", 1); // +15g -> tong 10 + 75 + 15 = 100g (>= 90g: NANG!)
        std::cout << "  Truoc khi dung Gel: HP=" << scout.Health().CurrentHp()
                  << "/" << scout.Health().MaxHp()
                  << ", Tai=" << scout.Cargo().TotalWeightGrams()
                  << "/" << scout.Cargo().MaxWeightGrams()
                  << "g, QuaTai=" << (scout.IsEncumbered() ? "CO" : "KHONG") << "\n";

        // Lan 1: Con 1 goi Gel -> rut thanh cong (-10g xuong 90g... van >= 90g) va hoi +18 HP
        scout.TryConsumeGelPack(18);
        std::cout << "  Sau Gel lan 1: HP=" << scout.Health().CurrentHp()
                  << "/" << scout.Health().MaxHp()
                  << ", Gel con=" << scout.Cargo().QuantityOf("mycelium_gel") << "\n";

        // Lan 2: Het sach Gel -> CargoPod tu choi ngay, BioHealth khong bi cham toi!
        scout.TryConsumeGelPack(18);

        std::cout << "\n=== CANH 3: Doi suc chua CargoPod KHONG anh huong luat BioHealth ===\n";
        const bool shrinkTooSmall{scout.ResizePod(80)}; // Dang chua 90g -> phai tu choi!
        const bool expandOk{scout.ResizePod(160)};      // Nang len 160g -> nguong nang len 120g!
        std::cout << "  Thu thu nho xuong 80g (dang mang 90g): "
                  << (shrinkTooSmall ? "CHO PHEP" : "TU CHOI AN TOAN") << "\n";
        std::cout << "  Mo rong tui len 160g: "
                  << (expandOk ? "THANH CONG" : "THAT BAI")
                  << " -> Tai=" << scout.Cargo().TotalWeightGrams()
                  << "/" << scout.Cargo().MaxWeightGrams()
                  << "g, NguongNang=" << scout.EncumbranceLimitGrams()
                  << "g, QuaTai=" << (scout.IsEncumbered() ? "CO" : "KHONG")
                  << ", HP van nguyen=" << scout.Health().CurrentHp() << "\n";

        std::cout << "\n=== CANH 4: Ra khoi scope -> huy nguoc thu tu khai bao ===\n";
    }
    return 0;
}
```

---

### 18. Kết Quả Chạy Thực Tế Lab 01 (Debug & Release Khớp Nhau 100%)

```bash
# Biên dịch và chạy trên Linux / WSL / MinGW (GCC 13+, C++20):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g poa27_lab1_composition_flow.cpp -o lab1_dbg
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 -DNDEBUG poa27_lab1_composition_flow.cpp -o lab1_rel
./lab1_dbg
```

Kết quả xuất ra trên GCC 13.3 x86-64 (đã đối chiếu `diff` giống hệt nhau giữa bản Debug và Release):

```text
=== CANH 1: Bo cuc kich thuoc & thu tu khoi tao Composition ===
  sizeof(TraceBioHealth) >= 48 bytes
  sizeof(TraceCargoPod)  >= 32 bytes
  sizeof(ComposedDuplio) >= 120 bytes (chua ca 2 thanh phan ngay ben trong)
    [1.CTOR] TraceBioHealth 'Duplio-DUP27' (60/60 HP, Shield 15)
    [2.CTOR] TraceCargoPod (0/120g)
    [3.CTOR] ComposedDuplio 'Duplio-DUP27' san sang (nguong nang >= 90g)

=== CANH 2: Luong du lieu xuyen 2 thanh phan (Gel -> HP) ===
  Truoc khi dung Gel: HP=35/60, Tai=100/120g, QuaTai=CO
  -> [ACTION] TryConsumeGelPack(+18 HP):
     [OK  ] CargoPod -1 Gel (con 90/120g) -> BioHealth +18 HP (len 53/60 HP).
  Sau Gel lan 1: HP=53/60, Gel con=0
  -> [ACTION] TryConsumeGelPack(+18 HP):
     [STOP] CargoPod tu choi (khong con Gel) -> BioHealth GIU NGUYEN 53/60 HP.

=== CANH 3: Doi suc chua CargoPod KHONG anh huong luat BioHealth ===
  Thu thu nho xuong 80g (dang mang 90g): TU CHOI AN TOAN
  Mo rong tui len 160g: THANH CONG -> Tai=90/160g, NguongNang=120g, QuaTai=KHONG, HP van nguyen=53

=== CANH 4: Ra khoi scope -> huy nguoc thu tu khai bao ===
    [1.DTOR] ComposedDuplio 'Duplio-DUP27' ket thuc than destructor TRUOC khi huy thanh phan
    [2.DTOR] TraceCargoPod (dang chua 90/160g)
    [3.DTOR] TraceBioHealth 'Duplio-DUP27' (con 53/60 HP)
```

---

### 19. Lab 02 (Project `9` File Chuẩn Công Nghiệp): Tái Sử Dụng Nguyên Vẹn `BioHealth` Bài 026 + `CargoPod` + `Duplio` + `ForagingSession`

Lab 02 chính là minh chứng sống cho sức mạnh của Composition:
- **Tệp `1/9` và `2/9` (`bio_health.h` / `bio_health.cpp`)** được bê **nguyên văn không sửa một ký tự nào** từ Lab 02 của Bài 026!
- **Tệp `3/9` và `4/9` (`cargo_pod.h` / `cargo_pod.cpp`)** nâng cấp kho 3 vật phẩm Bài 024 lên `class CargoPod`, hoàn toàn không biết `BioHealth` là gì.
- **Tệp `5/9` và `6/9` (`duplio.h` / `duplio.cpp`)** ghép hai thành phần lại thành thực thể `Duplio`.
- **Tệp `7/9` và `8/9` (`foraging_session.h` / `foraging_session.cpp`)** cài đặt luật chuyến đi đêm 3 pha và kho chiến dịch `MyceliumNodeVault`.
- **Tệp `9/9` (`composition_test_suite.cpp`)** chạy tự động **16 ca thử nghiệm thu** kiểm tra từng tầng độc lập lẫn luồng tích hợp xuyên suốt nhiều đời `Duplio`.

*(Tất cả các lớp trong Lab 02 đều tuân thủ **Rule of Zero** — không viết destructor rỗng thừa thãi!)*

#### Tệp 1/9: `bio_health.h` *(Tái sử dụng nguyên vẹn từ Bài 026)*
```cpp
#pragma once

#include <string>

struct DamageReport {
    bool accepted{false};
    int shieldAbsorbed{0};
    int hpLost{0};
    bool becameFatal{false};
};

// Tai su dung NGUYEN VEN tu Bai 026: 0 dong biet ve kho hang hay chuyen di!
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

#### Tệp 2/9: `bio_health.cpp` *(Tái sử dụng nguyên vẹn từ Bài 026)*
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

#### Tệp 3/9: `cargo_pod.h`
```cpp
#pragma once

#include <string>
#include <vector>

enum class PodOpStatus {
    Success,
    InvalidInput,
    IdNotFound,
    DuplicateId,
    OverCapacity,
    InsufficientStock
};

struct SporeItem {
    std::string id{};
    std::string displayName{};
    int unitWeightGrams{1};
    int quantity{0};
};

// Nang cap tu struct DuplioCargoPod (Bai 024) len class bao ve bat bien tai trong.
// Doc lap 100% voi BioHealth: 0 dong biet ve HP, giap hay nhip dem!
class CargoPod {
public:
    explicit CargoPod(int maxWeightGrams);

    PodOpStatus RegisterSlot(
        const std::string& id,
        const std::string& displayName,
        int unitWeightGrams,
        int initialQty);

    PodOpStatus AddQuantity(const std::string& id, int qty);
    PodOpStatus RemoveQuantity(const std::string& id, int qty);

    // Doi suc chua an toan: tu choi neu < 1g hoac nho hon luong do dang mang
    bool ResizeCapacity(int newMaxWeightGrams);

    int MaxWeightGrams() const;
    int TotalWeightGrams() const;
    int RemainingWeightGrams() const;
    int SlotCount() const;
    int QuantityOf(const std::string& id) const;
    bool ContainsId(const std::string& id) const;

private:
    int FindSlotIndex(const std::string& id) const;
    void AssertInvariant() const;

    int maxWeightGrams_{120};
    std::vector<SporeItem> slots_{};
};

// Nap danh muc 3 vat pham chuan cua Prototype of Devourer (so luong ban dau = 0)
void RegisterStandardDevourerCatalog(CargoPod& pod);
```

#### Tệp 4/9: `cargo_pod.cpp`
```cpp
#include "cargo_pod.h"

#include <cassert>

namespace {

int SanitizeCapacity(int maxWeightGrams) {
    return (maxWeightGrams < 1) ? 1 : maxWeightGrams;
}

}  // namespace

CargoPod::CargoPod(int maxWeightGrams)
    : maxWeightGrams_{SanitizeCapacity(maxWeightGrams)} {
    AssertInvariant();
}

PodOpStatus CargoPod::RegisterSlot(
    const std::string& id,
    const std::string& displayName,
    int unitWeightGrams,
    int initialQty) {
    AssertInvariant();

    if (id.empty() || unitWeightGrams <= 0 || initialQty < 0) {
        return PodOpStatus::InvalidInput;
    }
    if (FindSlotIndex(id) >= 0) {
        return PodOpStatus::DuplicateId;
    }

    const int addedWeight{unitWeightGrams * initialQty};
    if (TotalWeightGrams() + addedWeight > maxWeightGrams_) {
        return PodOpStatus::OverCapacity;
    }

    const std::string resolvedName{displayName.empty() ? id : displayName};
    slots_.push_back(SporeItem{id, resolvedName, unitWeightGrams, initialQty});
    AssertInvariant();
    return PodOpStatus::Success;
}

PodOpStatus CargoPod::AddQuantity(const std::string& id, int qty) {
    AssertInvariant();

    if (id.empty() || qty <= 0) {
        return PodOpStatus::InvalidInput;
    }
    const int idx{FindSlotIndex(id)};
    if (idx < 0) {
        return PodOpStatus::IdNotFound;
    }

    const int addedWeight{slots_[idx].unitWeightGrams * qty};
    if (TotalWeightGrams() + addedWeight > maxWeightGrams_) {
        return PodOpStatus::OverCapacity;
    }

    slots_[idx].quantity += qty;
    AssertInvariant();
    return PodOpStatus::Success;
}

PodOpStatus CargoPod::RemoveQuantity(const std::string& id, int qty) {
    AssertInvariant();

    if (id.empty() || qty <= 0) {
        return PodOpStatus::InvalidInput;
    }
    const int idx{FindSlotIndex(id)};
    if (idx < 0) {
        return PodOpStatus::IdNotFound;
    }
    if (qty > slots_[idx].quantity) {
        return PodOpStatus::InsufficientStock;
    }

    slots_[idx].quantity -= qty;
    AssertInvariant();
    return PodOpStatus::Success;
}

bool CargoPod::ResizeCapacity(int newMaxWeightGrams) {
    AssertInvariant();

    if (newMaxWeightGrams < 1 || newMaxWeightGrams < TotalWeightGrams()) {
        return false;
    }

    maxWeightGrams_ = newMaxWeightGrams;
    AssertInvariant();
    return true;
}

int CargoPod::MaxWeightGrams() const {
    return maxWeightGrams_;
}

int CargoPod::TotalWeightGrams() const {
    int total{0};
    for (const auto& slot : slots_) {
        total += slot.unitWeightGrams * slot.quantity;
    }
    return total;
}

int CargoPod::RemainingWeightGrams() const {
    return maxWeightGrams_ - TotalWeightGrams();
}

int CargoPod::SlotCount() const {
    return static_cast<int>(slots_.size());
}

int CargoPod::QuantityOf(const std::string& id) const {
    const int idx{FindSlotIndex(id)};
    if (idx < 0) {
        return 0;
    }
    return slots_[idx].quantity;
}

bool CargoPod::ContainsId(const std::string& id) const {
    return FindSlotIndex(id) >= 0;
}

int CargoPod::FindSlotIndex(const std::string& id) const {
    const int count{static_cast<int>(slots_.size())};
    for (int i{0}; i < count; ++i) {
        if (slots_[i].id == id) {
            return i;
        }
    }
    return -1;
}

void CargoPod::AssertInvariant() const {
    assert(maxWeightGrams_ >= 1 && "Invariant broken: maxWeightGrams_ < 1");
    [[maybe_unused]] int totalW{0};
    const int count{static_cast<int>(slots_.size())};
    for (int i{0}; i < count; ++i) {
        assert(!slots_[i].id.empty() && "Invariant broken: empty item id");
        assert(slots_[i].unitWeightGrams >= 1 && "Invariant broken: unitWeightGrams < 1");
        assert(slots_[i].quantity >= 0 && "Invariant broken: negative quantity");
        totalW += slots_[i].unitWeightGrams * slots_[i].quantity;
        for (int j{i + 1}; j < count; ++j) {
            assert(slots_[i].id != slots_[j].id && "Invariant broken: duplicate slot id");
        }
    }
    assert(totalW <= maxWeightGrams_ && "Invariant broken: totalW > maxWeightGrams_");
}

void RegisterStandardDevourerCatalog(CargoPod& pod) {
    pod.RegisterSlot("theiti_shard", "Manh Tinh The Theiti", 15, 0);
    pod.RegisterSlot("mycelium_gel", "Dich Nhay Hoi Phuc Re", 10, 0);
    pod.RegisterSlot("invader_cell", "Pin Quang Hoc Invader", 25, 0);
}
```

#### Tệp 5/9: `duplio.h`
```cpp
#pragma once

#include <string>

#include "bio_health.h"
#include "cargo_pod.h"

struct GelUseReport {
    bool consumed{false};
    PodOpStatus podStatus{PodOpStatus::InvalidInput};
    int hpRestored{0};
};

// Thuc the Duplio ghep thanh phan (Value Composition):
// Duplio CO MOT BioHealth va CO MOT CargoPod.
// KHONG giu luat nhip dem, pha chuyen di hay kho tong MyceliumNodeVault!
class Duplio {
public:
    Duplio(
        const std::string& callsign,
        int maxHp,
        int maxShield,
        int cargoCapacityGrams,
        int startingGelCount);

    // --- Hanh vi cap sinh vat (dieu phoi cac thanh phan) ---
    DamageReport TakeHazardDamage(int rawDamage);
    int HealAtMycelium(int healAmount);

    PodOpStatus CollectLoot(const std::string& itemId, int qty);
    PodOpStatus DropLoot(const std::string& itemId, int qty);

    GelUseReport TryConsumeMyceliumGel(int healPerPack);
    bool ResizeCargoPod(int newMaxWeightGrams);

    // --- Truy van chi doc (const Component& -> 0-copy, cam sua cua hau!) ---
    const std::string& Callsign() const;
    const BioHealth& Health() const;
    const CargoPod& Cargo() const;
    int EncumbranceThresholdGrams() const;
    bool IsEncumbered() const;

private:
    static int ComputeEncumbranceThreshold(int maxWeightGrams);
    void AssertInvariant() const;

    // THU TU KHAI BAO QUYET DINH THU TU KHOI TAO:
    // cargo_ phai dung TRUOC encumbranceThresholdGrams_!
    std::string callsign_{"DUP-Unnamed"};
    BioHealth health_;
    CargoPod cargo_;
    int encumbranceThresholdGrams_{90};
};
```

#### Tệp 6/9: `duplio.cpp`
```cpp
#include "duplio.h"

#include <algorithm>
#include <cassert>

namespace {

constexpr int kGelUnitWeightGrams{10};
const std::string kFallbackCallsign{"DUP-Unnamed"};

}  // namespace

Duplio::Duplio(
    const std::string& callsign,
    int maxHp,
    int maxShield,
    int cargoCapacityGrams,
    int startingGelCount)
    : callsign_{callsign.empty() ? kFallbackCallsign : callsign},
      health_{callsign_, maxHp, maxShield},
      cargo_{cargoCapacityGrams},
      encumbranceThresholdGrams_{ComputeEncumbranceThreshold(cargo_.MaxWeightGrams())} {
    RegisterStandardDevourerCatalog(cargo_);

    const int maxFitGel{cargo_.RemainingWeightGrams() / kGelUnitWeightGrams};
    const int clampedGel{std::clamp(startingGelCount, 0, maxFitGel)};
    if (clampedGel > 0) {
        [[maybe_unused]] const PodOpStatus status{
            cargo_.AddQuantity("mycelium_gel", clampedGel)};
        assert(status == PodOpStatus::Success);
    }

    AssertInvariant();
}

DamageReport Duplio::TakeHazardDamage(int rawDamage) {
    const DamageReport report{health_.ApplyDamage(rawDamage)};
    AssertInvariant();
    return report;
}

int Duplio::HealAtMycelium(int healAmount) {
    const int healed{health_.RegenerateOnMycelium(healAmount)};
    AssertInvariant();
    return healed;
}

PodOpStatus Duplio::CollectLoot(const std::string& itemId, int qty) {
    if (!health_.IsAlive()) {
        return PodOpStatus::InvalidInput;
    }
    const PodOpStatus status{cargo_.AddQuantity(itemId, qty)};
    AssertInvariant();
    return status;
}

PodOpStatus Duplio::DropLoot(const std::string& itemId, int qty) {
    if (!health_.IsAlive()) {
        return PodOpStatus::InvalidInput;
    }
    const PodOpStatus status{cargo_.RemoveQuantity(itemId, qty)};
    AssertInvariant();
    return status;
}

GelUseReport Duplio::TryConsumeMyceliumGel(int healPerPack) {
    if (!health_.IsAlive() || healPerPack <= 0) {
        return GelUseReport{false, PodOpStatus::InvalidInput, 0};
    }

    // Giao dich xuyen thanh phan: chi hoi mau KHI CargoPod rut duoc 1 goi Gel
    const PodOpStatus podStatus{cargo_.RemoveQuantity("mycelium_gel", 1)};
    if (podStatus != PodOpStatus::Success) {
        AssertInvariant();
        return GelUseReport{false, podStatus, 0};
    }

    const int restored{health_.RegenerateOnMycelium(healPerPack)};
    AssertInvariant();
    return GelUseReport{true, PodOpStatus::Success, restored};
}

bool Duplio::ResizeCargoPod(int newMaxWeightGrams) {
    if (!health_.IsAlive()) {
        return false;
    }
    if (!cargo_.ResizeCapacity(newMaxWeightGrams)) {
        return false;
    }
    encumbranceThresholdGrams_ = ComputeEncumbranceThreshold(cargo_.MaxWeightGrams());
    AssertInvariant();
    return true;
}

const std::string& Duplio::Callsign() const {
    return callsign_;
}

const BioHealth& Duplio::Health() const {
    return health_;
}

const CargoPod& Duplio::Cargo() const {
    return cargo_;
}

int Duplio::EncumbranceThresholdGrams() const {
    return encumbranceThresholdGrams_;
}

bool Duplio::IsEncumbered() const {
    return cargo_.TotalWeightGrams() >= encumbranceThresholdGrams_;
}

int Duplio::ComputeEncumbranceThreshold(int maxWeightGrams) {
    const int threshold{(maxWeightGrams * 3) / 4};
    return (threshold < 1) ? 1 : threshold;
}

void Duplio::AssertInvariant() const {
    assert(!callsign_.empty() && "Invariant broken: callsign_ empty");
    assert(encumbranceThresholdGrams_ >= 1 && "Invariant broken: threshold < 1");
    assert(
        encumbranceThresholdGrams_ == ComputeEncumbranceThreshold(cargo_.MaxWeightGrams())
        && "Cross-component invariant broken: threshold out of sync with cargo capacity");
}
```

#### Tệp 7/9: `foraging_session.h`
```cpp
#pragma once

#include <string>

#include "duplio.h"

enum class ExpeditionState {
    Preparing,
    Exploring,
    Finished
};

enum class EndReason {
    None,
    ExtractedToNode,
    KilledInDarkness,
    DawnOverexposed
};

// Kho tich luy cua Hach Re MyceliumNode: song xuyen suot NHIEU chuyen di va NHIEU doi Duplio.
// ForagingSession KHONG chua ban sao cua lop nay, ma chi muon qua tham so MyceliumNodeVault&!
class MyceliumNodeVault {
public:
    explicit MyceliumNodeVault(const std::string& nodeCode);

    bool DepositHarvest(int theitiShardCount, int invaderCellCount);

    const std::string& NodeCode() const;
    int BankedTheiti() const;
    int BankedBiomass() const;
    int CompletedExtractions() const;

private:
    std::string nodeCode_{"NODE-ALPHA"};
    int bankedTheiti_{0};
    int bankedBiomass_{0};
    int completedExtractions_{0};
};

// Luat chuyen trinh sat dem: dieu phoi 3 pha, nhip dem, den pha Invader va ban giao Hach Re
class ForagingSession {
public:
    ForagingSession(
        const std::string& duplioCallsign,
        int maxHp,
        int maxShield,
        int cargoCapacityGrams,
        int startingGelCount,
        int maxNightTurns);

    // --- Pha Preparing (tai Hach Re) ---
    bool AdjustStartingGel(int deltaGel);
    bool UpgradePodBeforeLaunch(int newCapacityGrams);
    bool LaunchIntoDarkness();

    // --- Pha Exploring (ngoai bong toi) ---
    bool ScavengeInDarkness(
        const std::string& itemId,
        int qty,
        int spotlightGain,
        int patrolDamage);
    bool ConsumeGelInDarkness();
    bool JettisonCargoInDarkness(const std::string& itemId, int qty);
    bool ExtractToNode(MyceliumNodeVault& targetVault);

    // --- Truy van chi doc ---
    const Duplio& Scout() const;
    ExpeditionState State() const;
    EndReason Reason() const;
    int Turn() const;
    int MaxNightTurns() const;
    int SearchlightHeat() const;
    bool IsRewardCommitted() const;

private:
    void AdvanceNightTick();
    void AssertInvariant() const;

    Duplio scout_;
    ExpeditionState state_{ExpeditionState::Preparing};
    EndReason endReason_{EndReason::None};
    int turn_{0};
    int maxNightTurns_{8};
    int searchlightHeat_{0};
    bool rewardCommitted_{false};
};
```

#### Tệp 8/9: `foraging_session.cpp`
```cpp
#include "foraging_session.h"

#include <algorithm>
#include <cassert>

namespace {

constexpr int kGelHealAmount{18};
constexpr int kEncumbranceStrainDamage{4};
constexpr int kSearchlightLockThreshold{3};
constexpr int kSearchlightBurstDamage{12};
constexpr int kBiomassPerTheitiShard{10};
constexpr int kBiomassPerInvaderCell{45};

int SanitizeNightTurns(int maxNightTurns) {
    return (maxNightTurns < 1) ? 1 : maxNightTurns;
}

}  // namespace

MyceliumNodeVault::MyceliumNodeVault(const std::string& nodeCode)
    : nodeCode_{nodeCode.empty() ? std::string{"NODE-ALPHA"} : nodeCode} {
}

bool MyceliumNodeVault::DepositHarvest(int theitiShardCount, int invaderCellCount) {
    if (theitiShardCount < 0 || invaderCellCount < 0) {
        return false;
    }
    bankedTheiti_ += theitiShardCount;
    bankedBiomass_ += (theitiShardCount * kBiomassPerTheitiShard)
                      + (invaderCellCount * kBiomassPerInvaderCell);
    ++completedExtractions_;
    return true;
}

const std::string& MyceliumNodeVault::NodeCode() const {
    return nodeCode_;
}

int MyceliumNodeVault::BankedTheiti() const {
    return bankedTheiti_;
}

int MyceliumNodeVault::BankedBiomass() const {
    return bankedBiomass_;
}

int MyceliumNodeVault::CompletedExtractions() const {
    return completedExtractions_;
}

ForagingSession::ForagingSession(
    const std::string& duplioCallsign,
    int maxHp,
    int maxShield,
    int cargoCapacityGrams,
    int startingGelCount,
    int maxNightTurns)
    : scout_{duplioCallsign, maxHp, maxShield, cargoCapacityGrams, startingGelCount},
      maxNightTurns_{SanitizeNightTurns(maxNightTurns)} {
    AssertInvariant();
}

bool ForagingSession::AdjustStartingGel(int deltaGel) {
    AssertInvariant();
    if (state_ != ExpeditionState::Preparing || deltaGel == 0) {
        return false;
    }

    const PodOpStatus status{
        (deltaGel > 0)
            ? scout_.CollectLoot("mycelium_gel", deltaGel)
            : scout_.DropLoot("mycelium_gel", -deltaGel)};

    AssertInvariant();
    return status == PodOpStatus::Success;
}

bool ForagingSession::UpgradePodBeforeLaunch(int newCapacityGrams) {
    AssertInvariant();
    if (state_ != ExpeditionState::Preparing) {
        return false;
    }
    const bool resized{scout_.ResizeCargoPod(newCapacityGrams)};
    AssertInvariant();
    return resized;
}

bool ForagingSession::LaunchIntoDarkness() {
    AssertInvariant();
    if (state_ != ExpeditionState::Preparing) {
        return false;
    }
    state_ = ExpeditionState::Exploring;
    AssertInvariant();
    return true;
}

bool ForagingSession::ScavengeInDarkness(
    const std::string& itemId,
    int qty,
    int spotlightGain,
    int patrolDamage) {
    AssertInvariant();
    if (state_ != ExpeditionState::Exploring || spotlightGain < 0 || patrolDamage < 0) {
        return false;
    }

    // Luat nguyen tu: kho tu choi -> khong mat luot, khong tang Heat, khong mat mau!
    if (scout_.CollectLoot(itemId, qty) != PodOpStatus::Success) {
        AssertInvariant();
        return false;
    }

    searchlightHeat_ = std::clamp(searchlightHeat_ + spotlightGain, 0, kSearchlightLockThreshold);
    const int totalHazard{
        patrolDamage
        + ((searchlightHeat_ >= kSearchlightLockThreshold) ? kSearchlightBurstDamage : 0)};
    if (totalHazard > 0) {
        scout_.TakeHazardDamage(totalHazard);
    }

    AdvanceNightTick();
    AssertInvariant();
    return true;
}

bool ForagingSession::ConsumeGelInDarkness() {
    AssertInvariant();
    if (state_ != ExpeditionState::Exploring) {
        return false;
    }

    const GelUseReport report{scout_.TryConsumeMyceliumGel(kGelHealAmount)};
    if (!report.consumed) {
        AssertInvariant();
        return false;
    }

    searchlightHeat_ = 0;
    AdvanceNightTick();
    AssertInvariant();
    return true;
}

bool ForagingSession::JettisonCargoInDarkness(const std::string& itemId, int qty) {
    AssertInvariant();
    if (state_ != ExpeditionState::Exploring) {
        return false;
    }
    const PodOpStatus status{scout_.DropLoot(itemId, qty)};
    AssertInvariant();
    return status == PodOpStatus::Success;
}

bool ForagingSession::ExtractToNode(MyceliumNodeVault& targetVault) {
    AssertInvariant();
    if (state_ != ExpeditionState::Exploring || rewardCommitted_ || !scout_.Health().IsAlive()) {
        return false;
    }

    const int shards{scout_.Cargo().QuantityOf("theiti_shard")};
    const int cells{scout_.Cargo().QuantityOf("invader_cell")};

    if (shards > 0) {
        [[maybe_unused]] const PodOpStatus s1{scout_.DropLoot("theiti_shard", shards)};
        assert(s1 == PodOpStatus::Success);
    }
    if (cells > 0) {
        [[maybe_unused]] const PodOpStatus s2{scout_.DropLoot("invader_cell", cells)};
        assert(s2 == PodOpStatus::Success);
    }

    [[maybe_unused]] const bool ok{targetVault.DepositHarvest(shards, cells)};
    assert(ok);

    rewardCommitted_ = true;
    state_ = ExpeditionState::Finished;
    endReason_ = EndReason::ExtractedToNode;
    AssertInvariant();
    return true;
}

const Duplio& ForagingSession::Scout() const {
    return scout_;
}

ExpeditionState ForagingSession::State() const {
    return state_;
}

EndReason ForagingSession::Reason() const {
    return endReason_;
}

int ForagingSession::Turn() const {
    return turn_;
}

int ForagingSession::MaxNightTurns() const {
    return maxNightTurns_;
}

int ForagingSession::SearchlightHeat() const {
    return searchlightHeat_;
}

bool ForagingSession::IsRewardCommitted() const {
    return rewardCommitted_;
}

void ForagingSession::AdvanceNightTick() {
    ++turn_;

    if (scout_.Health().IsAlive() && scout_.IsEncumbered()) {
        scout_.TakeHazardDamage(kEncumbranceStrainDamage);
    }

    if (!scout_.Health().IsAlive()) {
        state_ = ExpeditionState::Finished;
        endReason_ = EndReason::KilledInDarkness;
        return;
    }

    if (turn_ >= maxNightTurns_) {
        state_ = ExpeditionState::Finished;
        endReason_ = EndReason::DawnOverexposed;
    }
}

void ForagingSession::AssertInvariant() const {
    assert(maxNightTurns_ >= 1 && "Invariant broken: maxNightTurns_ < 1");
    assert(turn_ >= 0 && turn_ <= maxNightTurns_ && "Invariant broken: turn_ out of range");
    assert(
        searchlightHeat_ >= 0 && searchlightHeat_ <= kSearchlightLockThreshold
        && "Invariant broken: searchlightHeat_ out of range");

    if (!scout_.Health().IsAlive()) {
        assert(
            state_ == ExpeditionState::Finished
            && endReason_ == EndReason::KilledInDarkness
            && "Cross-component invariant broken: dead scout must finish session");
    }

    if (rewardCommitted_) {
        assert(
            state_ == ExpeditionState::Finished
            && endReason_ == EndReason::ExtractedToNode
            && scout_.Cargo().QuantityOf("theiti_shard") == 0
            && scout_.Cargo().QuantityOf("invader_cell") == 0
            && "Cross-component invariant broken: committed reward must empty loot");
    }

    if (state_ != ExpeditionState::Finished) {
        assert(
            endReason_ == EndReason::None
            && !rewardCommitted_
            && scout_.Health().IsAlive()
            && "Cross-component invariant broken: active session state mismatch");
    }
}
```

#### Tệp 9/9: `composition_test_suite.cpp`
```cpp
#include "bio_health.h"
#include "cargo_pod.h"
#include "duplio.h"
#include "foraging_session.h"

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
    std::cout << "=== POA27 LAB 02: BO KIEM THU 16 CA COMPOSITION & CHIA TRACH NHIEM ===\n";
    TestSummary summary{};

    // CA-01: BioHealth tai su dung doc lap cho MyceliumNode va Invader (khong can CargoPod!)
    {
        BioHealth nodeCore{"MyceliumNode-Core", 400, 50};
        BioHealth invaderDrone{"Invader-Drone04", 90, 30};
        const DamageReport hit{invaderDrone.ApplyDamage(45)};
        VerifyCase(
            summary,
            "CA-01",
            "BioHealth dung doc lap cho MyceliumNode & Invader khong can CargoPod",
            nodeCore.CurrentHp() == 400
                && hit.shieldAbsorbed == 30
                && hit.hpLost == 15
                && invaderDrone.CurrentHp() == 75);
    }

    // CA-02: CargoPod doc lap bao ve bat bien suc chua va tu choi ID la / trung ID
    {
        CargoPod crate{60};
        const PodOpStatus reg1{crate.RegisterSlot("theiti_shard", "Theiti", 15, 2)}; // 30g
        const PodOpStatus dup{crate.RegisterSlot("theiti_shard", "Dup", 15, 1)};
        const PodOpStatus over{crate.AddQuantity("theiti_shard", 3)}; // +45g -> 75g > 60g
        VerifyCase(
            summary,
            "CA-02",
            "CargoPod doc lap chan DuplicateId va OverCapacity, giu nguyen 30/60g",
            reg1 == PodOpStatus::Success
                && dup == PodOpStatus::DuplicateId
                && over == PodOpStatus::OverCapacity
                && crate.TotalWeightGrams() == 30
                && crate.RemainingWeightGrams() == 30);
    }

    // CA-03: CargoPod::ResizeCapacity tu choi thu nho duoi luong do dang mang, cho phep mo rong
    {
        CargoPod crate{100};
        crate.RegisterSlot("invader_cell", "Pin", 25, 3); // 75g
        const bool rejectShrink{crate.ResizeCapacity(70)};
        const bool allowExact{crate.ResizeCapacity(75)};
        const bool allowExpand{crate.ResizeCapacity(150)};
        VerifyCase(
            summary,
            "CA-03",
            "ResizeCapacity tu choi 70g (<75g dang chua), cho phep 75g va 150g",
            !rejectShrink && allowExact && allowExpand && crate.MaxWeightGrams() == 150);
    }

    // CA-04: Duplio khoi tao 2 thanh phan va dong bo nguong qua tai 75%
    {
        const Duplio scout{"DUP-Alpha", 80, 20, 120, 2};
        VerifyCase(
            summary,
            "CA-04",
            "Duplio khoi tao Health(80/20), Cargo(20/120g, 2 Gel), NguongNang=90g",
            scout.Health().CurrentHp() == 80
                && scout.Health().BioShield() == 20
                && scout.Cargo().TotalWeightGrams() == 20
                && scout.Cargo().QuantityOf("mycelium_gel") == 2
                && scout.EncumbranceThresholdGrams() == 90
                && !scout.IsEncumbered());
    }

    // CA-05: Doi suc chua CargoPod tren Duplio cap nhat nguong nang ma KHONG anh huong BioHealth
    {
        Duplio scout{"DUP-Mutant", 75, 10, 120, 2}; // 20g
        scout.TakeHazardDamage(25);                 // -10 shield, -15 HP -> 60/75 HP
        scout.CollectLoot("invader_cell", 3);       // +75g -> 95/120g (encumbered >= 90g)
        const bool wasEncumbered{scout.IsEncumbered()};
        const bool upgraded{scout.ResizeCargoPod(160)}; // nguong moi = 120g -> het encumbered!
        VerifyCase(
            summary,
            "CA-05",
            "Nang tui 120g->160g doi nguong nang 90g->120g, HP/Shield giu nguyen 60/0",
            wasEncumbered
                && upgraded
                && !scout.IsEncumbered()
                && scout.EncumbranceThresholdGrams() == 120
                && scout.Health().CurrentHp() == 60
                && scout.Health().BioShield() == 0);
    }

    // CA-06: Hanh dong xuyen thanh phan TryConsumeMyceliumGel thanh cong (-1 Gel, +18 HP)
    {
        Duplio scout{"DUP-Healer", 80, 0, 120, 1};
        scout.TakeHazardDamage(30); // con 50/80 HP
        const GelUseReport rep{scout.TryConsumeMyceliumGel(18)};
        VerifyCase(
            summary,
            "CA-06",
            "TryConsumeMyceliumGel rut 1 Gel (-10g) va hoi +18 HP (50->68)",
            rep.consumed
                && rep.hpRestored == 18
                && scout.Cargo().QuantityOf("mycelium_gel") == 0
                && scout.Cargo().TotalWeightGrams() == 0
                && scout.Health().CurrentHp() == 68);
    }

    // CA-07: TryConsumeMyceliumGel that bai nguyen tu khi het Gel -> BioHealth khong doi
    {
        Duplio scout{"DUP-EmptyGel", 80, 0, 120, 0};
        scout.TakeHazardDamage(30); // con 50/80 HP
        const GelUseReport rep{scout.TryConsumeMyceliumGel(18)};
        VerifyCase(
            summary,
            "CA-07",
            "Het Gel -> CargoPod tu choi InsufficientStock, HP giu nguyen 50",
            !rep.consumed
                && rep.podStatus == PodOpStatus::InsufficientStock
                && rep.hpRestored == 0
                && scout.Health().CurrentHp() == 50);
    }

    // CA-08: Duplio da tu tran (0 HP) tu choi moi thao tac nhat do, dung Gel, doi tui
    {
        Duplio fallen{"DUP-Fallen", 30, 0, 120, 1};
        fallen.TakeHazardDamage(50); // 0 HP
        const PodOpStatus pick{fallen.CollectLoot("theiti_shard", 1)};
        const GelUseReport gel{fallen.TryConsumeMyceliumGel(18)};
        const bool resize{fallen.ResizeCargoPod(200)};
        VerifyCase(
            summary,
            "CA-08",
            "Duplio 0 HP tu choi CollectLoot, TryConsumeMyceliumGel va ResizeCargoPod",
            !fallen.Health().IsAlive()
                && pick == PodOpStatus::InvalidInput
                && !gel.consumed
                && !resize);
    }

    // CA-09: ForagingSession khoa chat hanh dong sai pha (Preparing vs Exploring)
    {
        ForagingSession session{"DUP-Phase", 60, 10, 120, 1, 6};
        const bool scavengeEarly{session.ScavengeInDarkness("theiti_shard", 1, 1, 5)};
        const bool prepAddGel{session.AdjustStartingGel(1)}; // len 2 Gel
        const bool launched{session.LaunchIntoDarkness()};
        const bool prepAfterLaunch{session.AdjustStartingGel(1)};
        VerifyCase(
            summary,
            "CA-09",
            "Session chan Scavenge o Preparing va chan AdjustStartingGel sau Launch",
            !scavengeEarly
                && prepAddGel
                && launched
                && !prepAfterLaunch
                && session.Scout().Cargo().QuantityOf("mycelium_gel") == 2);
    }

    // CA-10: Scavenge bi kho tu choi (OverCapacity) -> KHONG mat luot, KHONG tang Heat, KHONG mat mau
    {
        ForagingSession session{"DUP-AtomicTurn", 60, 0, 50, 0, 6}; // nguong nang = 37g
        session.LaunchIntoDarkness();
        const bool ok1{session.ScavengeInDarkness("theiti_shard", 2, 1, 5)};        // 30/50g (<37g), turn=1, HP=55, Heat=1
        const bool failOver{session.ScavengeInDarkness("invader_cell", 1, 2, 20)};  // +25g = 55 > 50 -> TU CHOI!
        VerifyCase(
            summary,
            "CA-10",
            "OverCapacity khi Scavenge giu nguyen Turn=1, Heat=1, HP=55, Tai=30/50g",
            ok1
                && !failOver
                && session.Turn() == 1
                && session.SearchlightHeat() == 1
                && session.Scout().Health().CurrentHp() == 55
                && session.Scout().Cargo().TotalWeightGrams() == 30);
    }

    // CA-11: Phat qua tai dem (-4 HP/nhip khi >= 75%) va vut do (Jettison) de thoat nguong phat
    {
        ForagingSession session{"DUP-Heavy", 50, 0, 100, 0, 6}; // nguong nang = 75g
        session.LaunchIntoDarkness();
        session.ScavengeInDarkness("invader_cell", 3, 0, 0); // 75/100g -> qua tai -> -4 HP (46), turn=1
        const int hpAfterHeavy{session.Scout().Health().CurrentHp()};
        const bool dropped{session.JettisonCargoInDarkness("invader_cell", 1)}; // con 50/100g, turn van = 1
        session.ScavengeInDarkness("theiti_shard", 1, 0, 0); // 65/100g (<75g) -> khong phat -4 HP, turn=2
        VerifyCase(
            summary,
            "CA-11",
            "Qua tai 75/100g bi -4 HP (46); Jettison 1 pin con 50g giup nhip sau khong mat mau",
            hpAfterHeavy == 46
                && dropped
                && session.Turn() == 2
                && session.Scout().Health().CurrentHp() == 46);
    }

    // CA-12: Den pha Invader cham Heat=3 gay no +12 sat thuong; dung Gel xoa Heat=0 va hoi +18 HP
    {
        ForagingSession session{"DUP-Spotlight", 60, 0, 120, 1, 6};
        session.LaunchIntoDarkness();
        session.ScavengeInDarkness("theiti_shard", 1, 3, 5); // Heat=3 -> 5+12=17 dmg -> 43 HP
        const int hpAfterLock{session.Scout().Health().CurrentHp()};
        const bool usedGel{session.ConsumeGelInDarkness()}; // +18 HP -> 60 HP (tran 60), Heat=0
        VerifyCase(
            summary,
            "CA-12",
            "Heat=3 cong them 12 sat thuong (43 HP); ConsumeGel xoa Heat=0 va hoi day 60 HP",
            hpAfterLock == 43
                && usedGel
                && session.SearchlightHeat() == 0
                && session.Scout().Health().CurrentHp() == 60);
    }

    // CA-13: Het nhip dem (DawnOverexposed) khoa phien sang Finished, cam Extract sau binh minh
    {
        MyceliumNodeVault vault{"NODE-DAWN"};
        ForagingSession session{"DUP-Late", 60, 0, 120, 0, 2};
        session.LaunchIntoDarkness();
        session.ScavengeInDarkness("theiti_shard", 1, 0, 0); // turn 1
        session.ScavengeInDarkness("theiti_shard", 1, 0, 0); // turn 2 == max -> Finished / DawnOverexposed
        const bool lateExtract{session.ExtractToNode(vault)};
        VerifyCase(
            summary,
            "CA-13",
            "Cham maxNightTurns chuyen sang Finished/DawnOverexposed va chan Extract muon",
            session.State() == ExpeditionState::Finished
                && session.Reason() == EndReason::DawnOverexposed
                && !lateExtract
                && vault.BankedTheiti() == 0);
    }

    // CA-14: Chong nhan doi do: ExtractToNode rut sach khoang va chan goi Extract lan 2
    {
        MyceliumNodeVault vault{"NODE-SAFE"};
        ForagingSession session{"DUP-Extract", 60, 10, 120, 1, 6};
        session.LaunchIntoDarkness();
        session.ScavengeInDarkness("theiti_shard", 2, 1, 0); // 30g
        session.ScavengeInDarkness("invader_cell", 1, 1, 0); // +25g
        const bool firstExtract{session.ExtractToNode(vault)};
        const bool secondExtract{session.ExtractToNode(vault)}; // thu nhan doi do!
        VerifyCase(
            summary,
            "CA-14",
            "ExtractToNode nop dung 2 Theiti + 1 Cell (65 Biomass), khoang sach 0, chan goi lan 2",
            firstExtract
                && !secondExtract
                && vault.BankedTheiti() == 2
                && vault.BankedBiomass() == 65
                && session.Scout().Cargo().QuantityOf("theiti_shard") == 0
                && session.Scout().Cargo().QuantityOf("invader_cell") == 0);
    }

    // CA-15: Vong lap Rogue-lite Reverse Campaign: DUP-01 tu tran, DUP-02 ke tuc nop ve CUNG Hach Re
    {
        MyceliumNodeVault sharedNode{"NODE-CORE-01"};

        // Chuyen 1: DUP-01 tham nhat nang va guc nga duoi den pha -> Hach Re van 0
        {
            ForagingSession run1{"DUP-01", 25, 0, 120, 0, 6};
            run1.LaunchIntoDarkness();
            run1.ScavengeInDarkness("theiti_shard", 2, 3, 20); // 20+12=32 dmg -> 0 HP!
            const bool deadExtract{run1.ExtractToNode(sharedNode)};
            VerifyCase(
                summary,
                "CA-15a",
                "DUP-01 tu tran chuyen sang KilledInDarkness, khong the Extract",
                run1.State() == ExpeditionState::Finished
                    && run1.Reason() == EndReason::KilledInDarkness
                    && !deadExtract
                    && sharedNode.BankedTheiti() == 0);
        }

        // Chuyen 2: DUP-02 duoc nang cap tui 160g truoc khi xuat kich va rut lui an toan
        {
            ForagingSession run2{"DUP-02", 70, 20, 120, 1, 6};
            run2.UpgradePodBeforeLaunch(160);
            run2.LaunchIntoDarkness();
            run2.ScavengeInDarkness("theiti_shard", 3, 1, 10);
            run2.ScavengeInDarkness("invader_cell", 2, 1, 10);
            const bool okExtract{run2.ExtractToNode(sharedNode)};
            VerifyCase(
                summary,
                "CA-15b",
                "DUP-02 rut lui nop +3 Theiti va +120 Biomass vao sharedNode song xuyen phien",
                okExtract
                    && sharedNode.BankedTheiti() == 3
                    && sharedNode.BankedBiomass() == 120
                    && sharedNode.CompletedExtractions() == 1);
        }
    }

    std::cout << "----------------------------------------------------------------------\n";
    std::cout << "KET QUA: " << summary.passed << "/"
              << (summary.passed + summary.failed) << " PASS\n";
    return (summary.failed == 0) ? 0 : 1;
}
```

---

### 20. Biên Dịch Độc Lập Từng Mô-đun (`.o`) & Bảng Nghiệm Thu `16/16 PASS`

Thay vì chỉ gộp mọi tệp `.cpp` vào một câu lệnh duy nhất, hãy biên dịch **từng tệp `.cpp` thành tệp đối tượng `.o` riêng rẽ** để thấy tận mắt tính độc lập giữa `bio_health` và `cargo_pod`:

```bash
# 1. Biên dịch độc lập từng mô-đun (cả Debug -g lẫn Release -O2 -DNDEBUG đều sạch 0 cảnh báo):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -c bio_health.cpp -o bio_health.o
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -c cargo_pod.cpp -o cargo_pod.o
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -c duplio.cpp -o duplio.o
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -c foraging_session.cpp -o foraging_session.o
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -c composition_test_suite.cpp -o main.o

# 2. Liên kết 5 tệp .o thành chương trình thực thi:
g++ bio_health.o cargo_pod.o duplio.o foraging_session.o main.o -o poa27_suite
./poa27_suite
```

> [!TIP]
> **Ý nghĩa thực chứng:** Khi anh sửa bất kỳ quy tắc nào bên trong `cargo_pod.cpp`, anh chỉ cần chạy lại `g++ -c cargo_pod.cpp -o cargo_pod.o` rồi liên kết lại với `bio_health.o` cũ! `bio_health.cpp` không bị sửa, không bị biên dịch lại, và mã máy của luật sát thương được bảo toàn nguyên vẹn 100%.

Kết quả chạy thực tế trên GCC 13.3 (cả bản Debug `-g` lẫn Release `-O2 -DNDEBUG` đều đạt **`16/16 PASS`**, `diff` giống hệt nhau):

```text
=== POA27 LAB 02: BO KIEM THU 16 CA COMPOSITION & CHIA TRACH NHIEM ===
  [PASS] CA-01: BioHealth dung doc lap cho MyceliumNode & Invader khong can CargoPod
  [PASS] CA-02: CargoPod doc lap chan DuplicateId va OverCapacity, giu nguyen 30/60g
  [PASS] CA-03: ResizeCapacity tu choi 70g (<75g dang chua), cho phep 75g va 150g
  [PASS] CA-04: Duplio khoi tao Health(80/20), Cargo(20/120g, 2 Gel), NguongNang=90g
  [PASS] CA-05: Nang tui 120g->160g doi nguong nang 90g->120g, HP/Shield giu nguyen 60/0
  [PASS] CA-06: TryConsumeMyceliumGel rut 1 Gel (-10g) va hoi +18 HP (50->68)
  [PASS] CA-07: Het Gel -> CargoPod tu choi InsufficientStock, HP giu nguyen 50
  [PASS] CA-08: Duplio 0 HP tu choi CollectLoot, TryConsumeMyceliumGel va ResizeCargoPod
  [PASS] CA-09: Session chan Scavenge o Preparing va chan AdjustStartingGel sau Launch
  [PASS] CA-10: OverCapacity khi Scavenge giu nguyen Turn=1, Heat=1, HP=55, Tai=30/50g
  [PASS] CA-11: Qua tai 75/100g bi -4 HP (46); Jettison 1 pin con 50g giup nhip sau khong mat mau
  [PASS] CA-12: Heat=3 cong them 12 sat thuong (43 HP); ConsumeGel xoa Heat=0 va hoi day 60 HP
  [PASS] CA-13: Cham maxNightTurns chuyen sang Finished/DawnOverexposed va chan Extract muon
  [PASS] CA-14: ExtractToNode nop dung 2 Theiti + 1 Cell (65 Biomass), khoang sach 0, chan goi lan 2
  [PASS] CA-15a: DUP-01 tu tran chuyen sang KilledInDarkness, khong the Extract
  [PASS] CA-15b: DUP-02 rut lui nop +3 Theiti va +120 Biomass vao sharedNode song xuyen phien
----------------------------------------------------------------------
KET QUA: 16/16 PASS
```

| Nhóm nghiệm thu | Mã ca thử | Ranh giới thiết kế được chứng minh |
| :--- | :---: | :--- |
| **Thành phần lá độc lập** | `CA-01` → `CA-03` | `BioHealth` dùng riêng được cho `MyceliumNode`/`Invader`; `CargoPod` dùng riêng được cho hòm đồ và tự khóa bất biến `ResizeCapacity`. |
| **Phối hợp nội bộ `Duplio`** | `CA-04` → `CA-08` | Đổi sức chứa cập nhật ngưỡng quá tải mà không đụng máu; dùng Gel nguyên tử giữa `CargoPod` và `BioHealth`; tử trận (`0 HP`) khóa mọi thao tác. |
| **Luật chuyến đi & đa phiên** | `CA-09` → `CA-15b` | Khóa lệnh sai pha; kho từ chối không mất lượt; phạt quá tải & vứt đồ thoát phạt; chống nhân đôi đồ; `MyceliumNodeVault` tích lũy xuyên 2 đời `Duplio`. |

---

# CHẶNG 6 — PHẦN VI & VII. PHỐI HỢP AI, 8 BÀI TẬP THỰC CHIẾN & CHECKLIST

### 21. Quy Trình Phối Hợp AI Ở Bài 027: Bắt AI Đề Xuất 2 Phương Án Trước Khi Viết Code

Đừng bao giờ ra lệnh một câu cụt lủn *"Viết cho tôi game Duplio có máu và kho hàng bằng class"* — AI sẽ hoặc gộp một cục God Class, hoặc đẻ ra 12 lớp trừu tượng rối mù. Hãy điều phối AI theo đúng **quy trình 4 bước của Bài 027**:

1. **Bước 1 — Yêu cầu 2 bản vẽ kiến trúc (chưa viết `.cpp`):**
   > *"Trong C++20 chuẩn (không dùng con trỏ, `new`/`delete` hay kế thừa), hãy đề xuất **2 phương án chia `class`** cho hệ thống gồm thực thể `Duplio`, máu/giáp `BioHealth`, kho vật phẩm `CargoPod` và luật chuyến đi đêm. Với mỗi phương án, chỉ liệt kê: tên các lớp, biến `private` của từng lớp, bất biến lớp đó bảo vệ, và chiều `#include` giữa các tệp `.h`. Chưa viết code cài đặt."*
2. **Bước 2 — Dùng "Dao cạo Composition" (Mục 07) chốt phương án ít lớp đủ dùng:**
   - Loại bỏ mọi lớp không giữ dữ liệu `private` nào (như `DamageCalculator`, `InventoryHelper`).
   - Kiểm tra xem `bio_health.h` và `cargo_pod.h` đã **tách rời hoàn toàn** chưa.
   - Kiểm tra xem kho dùng chung (`MyceliumNodeVault`) có bị nhét nhầm làm biến thành viên theo giá trị không.
3. **Bước 3 — Anh tự vẽ đường đi dữ liệu của 1 hành động trên giấy:**
   - Chọn 1 hành động xuyên thành phần (ví dụ `ConsumeGel` hoặc `ExtractToNode`), ghi rõ 4–6 bước: lớp nào kiểm tra gì trước → gọi thành phần nào trước → nếu thành phần từ chối thì dừng ở đâu.
4. **Bước 4 — Giao AI viết từng cặp `.h`/`.cpp` từ lá lên ngọn và khóa bằng ca thử:**
   - Bảo AI viết và test xong `CargoPod` trước → sau đó mới viết `Duplio` → cuối cùng mới viết `ForagingSession`.

**Checklist 6 điểm soi code Composition do AI sinh ra:**
- [ ] Có tệp thành phần lá nào `#include` ngược lên tệp lớp chứa không?
- [ ] Có lớp nào không giữ bất biến dữ liệu mà chỉ bọc 1 hàm tính toán không?
- [ ] Các getter đọc thành phần đã trả về **`const Component&`** (và bản thân hàm có `const` ở đuôi) thay vì `Component&` chưa?
- [ ] Thứ tự khai báo các thành phần trong `private` có đặt thành phần cơ sở lên trước thành viên dẫn xuất phụ thuộc nó không?
- [ ] Đối tượng sống xuyên nhiều phiên (như `MyceliumNodeVault`) đã được truyền qua tham số `T&` thay vì chép làm thành viên giá trị chưa?
- [ ] Các lớp ghép từ `std::string`, `std::vector` và thành phần tự quản đã giữ đúng **Rule of Zero** (không viết destructor rỗng vô ích) chưa?

---

### 22. Hệ Thống 8 Bài Tập Thực Chiến

#### Bài A — Phân Định Ranh Giới Sửa Đổi ("Sửa Việc Nào, Mở Đúng Tệp Đó")

Giả sử dự án đang dùng kiến trúc `9` tệp của Lab 02 (`bio_health`, `cargo_pod`, `duplio`, `foraging_session`). Với mỗi thay đổi thiết kế dưới đây, hãy chỉ ra **tệp nào cần sửa** và **các tệp nào đứng yên 100%**:
1. Giáp sinh học `BioShield` bị axit ăn mòn nên chỉ hấp thụ tối đa `15` sát thương cho mỗi đòn đánh (phần vượt quá `15` lọt thẳng vào `currentHp_`).
2. Thêm quy tắc khoang chứa chỉ cho phép đăng ký tối đa `5` chủng loại vật phẩm khác nhau (`maxDistinctSlots = 5`).
3. Đột biến giống loài mới giúp `Duplio` chỉ bị tính là quá tải ở mức **`80%`** sức chứa túi thay vì `75%`.
4. Vào đêm bão từ, đèn pha `Invader` khóa mục tiêu ngay ở `SearchlightHeat == 2` (thay vì `3`) và gây nổ `+16` sát thương.

<details>
<summary>✅ Đáp án Bài A</summary>

1. **Chỉ sửa `bio_health.cpp`** (trong `BioHealth::ApplyDamage`, kẹp thêm `shieldAbsorbed <= 15`). Toàn bộ `cargo_pod`, `duplio`, `foraging_session` **không sửa một dòng nào** (thậm chí không sửa cả `bio_health.h`!).
2. **Chỉ sửa `cargo_pod.h` / `cargo_pod.cpp`** (kiểm tra `slots_.size() >= 5` trong `RegisterSlot`). `bio_health` đứng yên tuyệt đối; `duplio` và `foraging_session` cũng không phải sửa code nếu vẫn dùng 3 vật phẩm chuẩn.
3. **Chỉ sửa `duplio.cpp`** (hàm `Duplio::ComputeEncumbranceThreshold` đổi `(maxWeightGrams * 3) / 4` thành `(maxWeightGrams * 4) / 5`). Cả `bio_health`, `cargo_pod` lẫn `foraging_session` đều không đổi!
4. **Chỉ sửa `foraging_session.cpp`** (đổi hằng nội bộ `kSearchlightLockThreshold` từ `3` xuống `2` và `kSearchlightBurstDamage` từ `12` lên `16`). Ba mô-đun bên dưới (`bio_health`, `cargo_pod`, `duplio`) đứng yên 100%!
</details>

---

#### Bài B — Truy Vết 5 Bước Xuyên Thành Phần (Dự Đoán Trước Khi Chạy)

Dùng đúng code Lab 02, hãy truy vết bằng tay giá trị `HP`, `Shield`, `Weight` (`TotalWeightGrams`), `Heat`, `Turn` sau **từng bước** trong kịch bản dưới đây (chú ý cẩn thận ngưỡng quá tải `75%` của túi `100g` là **`75g`**, và trần máu tối đa là **`50 HP`**!):

```cpp
MyceliumNodeVault vault{"NODE-B"};
ForagingSession s{"DUP-B", 50, 10, 100, 1, 5}; // maxHp=50, Shield=10, Cap=100g, 1 Gel (10g), 5 nhip
s.LaunchIntoDarkness();

// Buoc 1:
s.ScavengeInDarkness("invader_cell", 3, 2, 15);
// Buoc 2:
s.ScavengeInDarkness("theiti_shard", 2, 1, 10);
// Buoc 3:
s.ConsumeGelInDarkness();
// Buoc 4:
s.JettisonCargoInDarkness("invader_cell", 1);
s.ScavengeInDarkness("theiti_shard", 1, 1, 6);
// Buoc 5:
s.ExtractToNode(vault);
```

<details>
<summary>✅ Đáp án Bài B (đã biên dịch và chạy thật đối chiếu)</summary>

```text
Step1: HP=41 Sh=0 W=85 Heat=2 Turn=1
Step2: HP=41 W=85 Heat=2 Turn=1
Step3: HP=46 W=75 Heat=0 Turn=2
Step4: HP=40 W=65 Heat=1 Turn=3
Step5: VaultTheiti=1 VaultBiomass=100 W=0
```

**Giải thích từng điểm bẫy thú vị:**
- **Xuất phát:** `HP = 50/50`, `Shield = 10/10`, `W = 10/100g` (`1` Gel), ngưỡng quá tải `= 75g`, `Heat = 0`, `Turn = 0`.
- **Bước 1:** Nhặt `3` pin (`+75g` → `W = 85g >= 75g`). `Heat = 2` (chưa nổ `+12`). Sát thương tuần tra `15` bị `Shield` chặn `10` (`Shield = 0`), lọt `5` vào máu (`50 → 45`). Cuối nhịp `Turn = 1`, vì `85g >= 75g` nên chịu thêm **`-4 HP` quá tải** → **`HP = 41`**.
- **Bước 2:** Đòi nhặt `2` mảnh `Theiti` (`+30g` → `85 + 30 = 115g > 100g`) → `CargoPod` trả `OverCapacity`! Nhờ luật nguyên tử, **không mất lượt, không tăng `Heat`, không mất máu**: mọi chỉ số giữ nguyên (`HP = 41`, `W = 85`, `Heat = 2`, `Turn = 1`).
- **Bước 3:** Dùng `1` Gel (`-10g` → `W = 75g`). Máu hồi `+18` từ `41` nhưng **bị trần `maxHp_ = 50` kẹp lại ở `50`** (`+9` thực hồi). `Heat` xóa về `0`. Cuối nhịp `Turn = 2`, tải `75g` **vẫn chạm đúng ngưỡng `>= 75g`** nên bị phạt `-4 HP` → **`HP = 46`**.
- **Bước 4:** Vứt `1` pin (`-25g` → `W = 50g`, không tốn nhịp). Sau đó nhặt `1` `Theiti` (`+15g` → `W = 65g < 75g`, thoát quá tải!), `Heat = 1`, chịu `6` sát thương (`46 → 40`), cuối nhịp `Turn = 3` không bị phạt quá tải → **`HP = 40`**.
- **Bước 5:** Rút lui nộp `1` `theiti_shard` và `2` `invader_cell` còn lại → `VaultTheiti = 1`, `VaultBiomass = 1*10 + 2*45 = 100`, khoang rút sạch về **`W = 0g`**.
</details>

---

#### Bài C — Chẩn Đoán 4 Lỗi Biên Dịch Khi Lắp Ghép Lớp

Chỉ ra nguyên nhân gốc và cách sửa cho 4 đoạn mã lỗi dưới đây:

```cpp
// (1) CargoPod chỉ có explicit CargoPod(int maxWeightGrams);
class SupplyDrone {
public:
    explicit SupplyDrone(const std::string& code) : code_{code} {}
private:
    std::string code_;
    CargoPod pod_;
};

// (2) Duplio có const CargoPod& Cargo() const;
void CheatAddShard(Duplio& scout) {
    scout.Cargo().AddQuantity("theiti_shard", 5);
}

// (3)
class HeavyCarrier {
public:
    explicit HeavyCarrier(int cap)
        : pod_{cap}, slowLimit_{(pod_.MaxWeightGrams() * 4) / 5} {}
private:
    int slowLimit_{0};
    CargoPod pod_;
};

// (4)
// spotlight.h có #pragma once, #include "sentry.h", khai báo void Alert(Sentry& s);
// sentry.h    có #pragma once, #include "spotlight.h", chứa biến thành viên Spotlight light_;
```

<details>
<summary>✅ Đáp án Bài C (thông báo GCC 13.3 đã kiểm chứng)</summary>

1. **`CargoPod` không có default constructor:** `Broken/SupplyDrone` không khởi tạo `pod_` trong initializer list → GCC báo `error: no matching function for call to 'CargoPod::CargoPod()'`. **Sửa:** truyền sức chứa rõ ràng `: code_{code}, pod_{120} {}` (hoặc nhận tham số `int capacityGrams` ở constructor `SupplyDrone`).
2. **Gọi mutator qua tham chiếu `const`:** `Cargo()` trả `const CargoPod&`, còn `AddQuantity` không phải `method const` → `error: passing 'const CargoPod' as 'this' argument discards qualifiers`. **Sửa:** đi qua hành vi được phép của lớp chủ quản: `scout.CollectLoot("theiti_shard", 5);`.
3. **Sai thứ tự khai báo thành viên:** `slowLimit_` khai báo trước `pod_` nên chạy trước khi `pod_` ra đời → `-Wreorder` kèm `-Wuninitialized` (`member 'pod_' is used uninitialized`). **Sửa:** đổi `CargoPod pod_;` lên trước `int slowLimit_{0};` trong `private`.
4. **Phụ thuộc `#include` vòng tròn:** `Spotlight` là thành phần lá nằm bên trong `Sentry` nên **không được biết về `Sentry`**. **Sửa:** bỏ `#include "sentry.h"` khỏi `spotlight.h`; để `Spotlight` chỉ trả trạng thái phát hiện (`bool`), còn `Sentry` là người đọc kết quả đó và tự chuyển sang báo động.
</details>

---

#### Bài D — AI Code Review: Bắt 4 Lỗi Kiến Trúc Trong Lớp `InvaderPatrol` Do AI Sinh

Anh nhờ AI viết lớp đơn vị tuần tra `InvaderPatrol` ghép máu và đèn pha. AI trả về đoạn header sau — hãy bắt đủ **4 lỗi thiết kế/đóng gói**:

```cpp
class InvaderPatrol {
public:
    InvaderPatrol(const std::string& id, int hp, MyceliumNodeVault targetNode)
        : id_{id}, health_{id, hp, 30}, targetNode_{targetNode} {}
    ~InvaderPatrol() {}

    BioHealth& GetHealth() { return health_; }
    void RaidNode() { targetNode_.DepositHarvest(-2, 0); }

private:
    std::string id_;
    BioHealth health_;
    MyceliumNodeVault targetNode_;
    int globalNightWaveNumber_{1};
};
```

<details>
<summary>✅ Đáp án Bài D</summary>

1. **Lộ `BioHealth& GetHealth()` không `const`:** Mở cửa hậu cho bên ngoài sửa máu/giáp trực tiếp mà `InvaderPatrol` không hề hay biết (ví dụ máu về `0` nhưng trạng thái đèn pha/tuần tra không tắt). **Sửa:** `const BioHealth& Health() const { return health_; }` + phương thức hành vi `ReceiveAttack(int dmg)`.
2. **Nhét `MyceliumNodeVault targetNode_` theo giá trị (nhầm *Uses-A* thành *Has-A*):** Mỗi tên lính `InvaderPatrol` lại tự chép một Hạch Rễ riêng vào bụng mình; mọi tương tác lên `targetNode_` không hề ảnh hưởng tới Hạch Rễ thật của chiến dịch! **Sửa:** xóa thành viên `targetNode_`, truyền `MyceliumNodeVault&` vào đúng hàm hành động khi thật sự tương tác.
3. **Ôm dữ liệu toàn cục của phiên chơi (`globalNightWaveNumber_`):** Số đợt sóng đêm thuộc về lớp điều phối trận đánh/phiên đêm, không phải thuộc tính cơ thể của một tên lính lẻ.
4. **Viết destructor rỗng `~InvaderPatrol() {}` vô ích:** Vi phạm *Rule of Zero* (Bài 026). Ngoài ra `DepositHarvest(-2, 0)` còn truyền số âm nên bị chính `MyceliumNodeVault` từ chối!
</details>

---

#### Bài E — Tự Chế Tạo Thành Phần Mới `SearchlightSensor` & Ghép Vào `InvaderSentry`

Chứng minh tính tái sử dụng của `BioHealth` bằng cách lắp một thực thể kẻ địch hoàn toàn mới mà **không sửa một dòng nào của `bio_health.h`/`.cpp`**:
1. Viết `class SearchlightSensor`:
   - `explicit SearchlightSensor(int lockThreshold)` (kẹp `lockThreshold_ >= 1`, `currentHeat_ = 0`).
   - `int AddSignal(int amount)` (chỉ cộng khi `amount > 0`, kẹp trong `[0, lockThreshold_]`), `void Reset()` (đưa về `0`), cùng các hàm `const`: `CurrentHeat()`, `LockThreshold()`, `IsLockedOn()` (`currentHeat_ >= lockThreshold_`).
2. Viết `class InvaderSentry` ghép (*has-a*) `BioHealth health_` và `SearchlightSensor sensor_`:
   - `bool ScanShadowSector(int detectedSignal)`: nếu còn sống thì cộng tín hiệu vào `sensor_` và trả về `sensor_.IsLockedOn()`; nếu đã bị tiêu diệt (`!health_.IsAlive()`) thì luôn trả `false`.
   - `DamageReport ReceiveSporeAttack(int rawDamage)`: chuyển sát thương vào `health_`; **bất biến liên thành phần**: ngay khi `health_` vừa gục (`!health_.IsAlive()`), tự động gọi `sensor_.Reset()` để tắt đèn pha!

<details>
<summary>✅ Đáp án Bài E (đã biên dịch và chạy thật)</summary>

```cpp
#include "bio_health.h"

#include <algorithm>
#include <string>

class SearchlightSensor {
public:
    explicit SearchlightSensor(int lockThreshold)
        : lockThreshold_{(lockThreshold < 1) ? 1 : lockThreshold} {
    }

    int AddSignal(int amount) {
        if (amount > 0) {
            currentHeat_ = std::clamp(currentHeat_ + amount, 0, lockThreshold_);
        }
        return currentHeat_;
    }

    void Reset() { currentHeat_ = 0; }

    int CurrentHeat() const { return currentHeat_; }
    int LockThreshold() const { return lockThreshold_; }
    bool IsLockedOn() const { return currentHeat_ >= lockThreshold_; }

private:
    int lockThreshold_{3};
    int currentHeat_{0};
};

class InvaderSentry {
public:
    InvaderSentry(const std::string& unitId, int maxHp, int maxShield, int lockThreshold)
        : unitId_{unitId.empty() ? std::string{"INV-00"} : unitId},
          health_{unitId_, maxHp, maxShield},
          sensor_{lockThreshold} {
    }

    bool ScanShadowSector(int detectedSignal) {
        if (!health_.IsAlive()) {
            return false;
        }
        sensor_.AddSignal(detectedSignal);
        return sensor_.IsLockedOn();
    }

    DamageReport ReceiveSporeAttack(int rawDamage) {
        const DamageReport rep{health_.ApplyDamage(rawDamage)};
        if (!health_.IsAlive()) {
            sensor_.Reset(); // Bất biến liên thành phần: trụ gục thì đèn pha phải tắt!
        }
        return rep;
    }

    const BioHealth& Health() const { return health_; }
    const SearchlightSensor& Sensor() const { return sensor_; }

private:
    std::string unitId_{"INV-00"};
    BioHealth health_;
    SearchlightSensor sensor_;
};
```

Kiểm thử nhanh với `InvaderSentry sentry{"INV-Gate01", 60, 20, 3};`:
- `ScanShadowSector(2)` → `false` (`Heat = 2`); gọi tiếp `ScanShadowSector(2)` → `true` (`Heat = 3`, đã khóa mục tiêu!).
- `ReceiveSporeAttack(90)` (`20` giáp + `60` máu → `0 HP`) → `Health().IsAlive() == false` và `Sensor().CurrentHeat() == 0`!
</details>

---

#### Bài F — Săn Bug "Chiến Lợi Phẩm Bốc Hơi"

Dự đoán chính xác hai con số in ra màn hình của đoạn mã dưới đây, giải thích bằng sơ đồ vùng nhớ Stack, rồi sửa lại cho đúng:

```cpp
class ExpeditionRunner {
public:
    explicit ExpeditionRunner(MyceliumNodeVault vault) : vault_{vault} {}
    void CompleteRun() { vault_.DepositHarvest(3, 1); }
    int RunnerTheiti() const { return vault_.BankedTheiti(); }
private:
    MyceliumNodeVault vault_;
};

int main() {
    MyceliumNodeVault mainVault{"NODE-ALPHA"};
    {
        ExpeditionRunner run{mainVault};
        run.CompleteRun();
        std::cout << "Inside = " << run.RunnerTheiti() << "\n";
    }
    std::cout << "Outside = " << mainVault.BankedTheiti() << "\n";
}
```

<details>
<summary>✅ Đáp án Bài F (đã chạy thật)</summary>

Kết quả in ra:
```text
Inside = 3
Outside = 0
```
- **Nguyên nhân:** `ExpeditionRunner` nhận tham số `vault` theo giá trị rồi lại lưu tiếp vào biến thành viên theo giá trị `vault_`. Mọi tinh thể `Theiti` cộng trong `CompleteRun()` đều nằm trong bản sao `run.vault_`, và bị hủy sạch tại dấu `}` đóng block. `mainVault` ở `main` chưa từng được chạm tới!
- **Cách sửa chuẩn:** Xóa biến thành viên `vault_` khỏi `ExpeditionRunner`; sửa hành động thành `void CompleteRun(MyceliumNodeVault& targetVault) { targetVault.DepositHarvest(3, 1); }` và gọi `run.CompleteRun(mainVault);` — khi đó kết quả ngoài block sẽ đúng là `Outside = 3`.
</details>

---

#### Bài G — Thí Nghiệm Thực Chứng: Đổi Luật Kho Mà Không Biên Dịch Lại `bio_health.cpp`

Thực hiện thí nghiệm 3 phút trên máy của anh với Lab 02:
1. Biên dịch 5 tệp `.o` riêng rẽ như Mục 20. Ghi lại mốc thời gian sửa đổi (*timestamp*) của tệp `bio_health.o` (hoặc `bio_health.obj`).
2. Mở `cargo_pod.h` và `cargo_pod.cpp`, thêm phương thức mới `bool IsEmpty() const { return TotalWeightGrams() == 0; }` (hoặc thêm giới hạn tối đa `4` ngăn vật phẩm trong `RegisterSlot`).
3. **Không biên dịch lại `bio_health.cpp`** — chỉ biên dịch lại `cargo_pod.cpp`, `duplio.cpp`, `foraging_session.cpp`, `composition_test_suite.cpp` rồi liên kết với **chính tệp `bio_health.o` cũ** và chạy bộ test.
4. Giải thích vì sao liên kết thành công 100% và `CA-01` → `CA-15b` vẫn chạy đúng.

<details>
<summary>✅ Giải thích kết quả Bài G</summary>

Liên kết thành công 100% vì `bio_health.h` và `bio_health.cpp` không hề `#include "cargo_pod.h"`, không gọi bất kỳ ký hiệu (*symbol*) nào của `CargoPod`, và bố cục bộ nhớ `sizeof(BioHealth)` hoàn toàn không đổi. Trình liên kết (*Linker*) ghép mã máy cũ của `bio_health.o` với mã máy mới của `cargo_pod.o` mượt mà — chứng minh bằng thực nghiệm tiêu chí hoàn thành của Bài 027: **đổi luật kho không buộc sửa (và không buộc dịch lại) luật sát thương**!
</details>

---

#### Bài H — Visual Studio 2022 Debugger: Mở Cây Đối Tượng Lồng Nhau & Step Into Xuyên 3 Tầng

1. Mở project Lab 02 trên **Visual Studio 2022**, đặt **Breakpoint (`F9`)** tại dòng `const bool usedGel{session.ConsumeGelInDarkness()};` trong **`CA-12`** của `composition_test_suite.cpp`.
2. Bấm **`F5`**. Trong cửa sổ **Locals** (hoặc **Autos**), bấm mở các mũi tên tam giác lồng nhau của biến `session`:
   - `▸ session` → thấy `scout_`, `state_`, `turn_`, `searchlightHeat_ = 3`...
   - Bấm mở tiếp `▸ scout_` bên trong `session` → thấy `callsign_`, `▸ health_`, `▸ cargo_`, `encumbranceThresholdGrams_ = 90` nằm gọn ngay bên trong `session`!
   - Bấm mở tiếp `▸ health_` (`currentHp_ = 43`) và `▸ cargo_` (`▸ slots_` có `[1]` là `mycelium_gel` với `quantity = 1`).
3. Bấm **`F11` (Step Into)** từng nhịp để đi dọc theo đúng sơ đồ Sequence Diagram ở Mục 08:
   - `ForagingSession::ConsumeGelInDarkness` → `Duplio::TryConsumeMyceliumGel` → `CargoPod::RemoveQuantity` (xem `quantity` nhảy từ `1 → 0`) → quay về `Duplio` → nhảy sang `BioHealth::RegenerateOnMycelium` (xem `currentHp_` nhảy từ `43 → 60`) → quay về `ForagingSession` (xem `searchlightHeat_` xóa từ `3 → 0`).
4. Ở mỗi điểm dừng sâu nhất (bên trong `BioHealth::RegenerateOnMycelium`), liếc sang cửa sổ **Call Stack**: anh sẽ thấy 4 tầng khung hàm xếp chồng rõ ràng từ `main` → `ForagingSession` → `Duplio` → `BioHealth`!

<details>
<summary>✅ Điểm cốt lõi rút ra từ Bài H</summary>

Cửa sổ **Locals** cho anh thấy trực quan **bố cục lồng nhau về dữ liệu** (`session` chứa `scout_`, `scout_` chứa `health_` và `cargo_`), trong khi cửa sổ **Call Stack** cho anh thấy **luồng ủy quyền về hành vi** (`Session` nhờ `Duplio`, `Duplio` nhờ `CargoPod` rồi `BioHealth`). Khi cả cây dữ liệu lẫn đường gọi đều đi một chiều thẳng tắp không vòng vèo, việc khoanh vùng lỗi trong game thực tế chỉ mất vài chục giây!
</details>

---

### 📋 Checklist Tự Kiểm Trước Khi Bước Sang Bài 028 (`Địa chỉ, pointer và nullptr`)

Đề cương chốt hoàn thành Bài 027 khi anh **đổi sức chứa không buộc sửa luật sát thương, và chỉ ra được mỗi lớp phụ trách việc gì**. Hãy tự điểm danh:

- [ ] **Bản chất Composition (*Has-A*):** Giải thích được các subobject thành phần (`health_`, `cargo_`) nằm liền khối ngay bên trong đối tượng chứa (`Duplio`), sinh theo thứ tự khai báo và hủy theo thứ tự ngược lại.
- [ ] **Phân biệt *Has-A* và *Uses-A*:** Không nhét đối tượng sống xuyên nhiều phiên (`MyceliumNodeVault`) làm biến thành viên bản sao; biết truyền qua tham số `T&` ở đúng hành động cần tương tác.
- [ ] **Ranh giới trách nhiệm & vùng mù:** Nói rõ được `BioHealth`, `CargoPod`, `Duplio`, `ForagingSession` mỗi lớp giữ bất biến gì và cấm biết những gì.
- [ ] **Đồ thị `#include` tối thiểu một chiều:** Giữ hai thành phần lá độc lập 100%, tránh bẫy `#include` vòng tròn mà `#pragma once` không cứu được.
- [ ] **Đọc an toàn qua `const Component&`:** Cho bên ngoài đọc `0`-copy thành phần qua `const T&`, khóa mọi thao tác sửa đi qua hành vi điều phối của lớp chủ quản để bảo vệ bất biến liên thành phần.
- [ ] **Duyệt thiết kế AI & truy vết dữ liệu:** Dùng được 3 câu hỏi "Dao cạo Composition" để chọn phương án ít lớp đủ dùng và tự vẽ được bảng/sơ đồ luồng dữ liệu qua một hành động xuyên thành phần.

> 🚀 **Điểm nối sang Bài 028 (`Địa chỉ, pointer và nullptr`):**
> Với Value Composition ở Bài 027 và tham chiếu `T&` ở Bài 021, mọi mối nối của chúng ta đều mang tính **"bắt buộc luôn có mặt và gắn chặt suốt đời"**: một `Duplio` sinh ra là luôn có sẵn một `BioHealth`, và một tham chiếu `T&` không bao giờ được phép để trống hay đổi sang trỏ vào đối tượng khác.
> Nhưng trên chiến trường *Prototype of Devourer*, chùm đèn pha của tháp canh `Invader` quét qua bóng đêm thì sao? Giây trước **chưa có mục tiêu nào** trong tầm bắn (*trạng thái rỗng*), giây sau khóa trúng `Duplio-DUP01`, và khi `DUP01` lặn vào vùng rễ nấm thì nó phải **bỏ mục tiêu về rỗng** hoặc **chuyển sang khóa `DUP02`**! Tham chiếu `Duplio&` hoàn toàn bó tay trước bài toán *"mục tiêu có thể tồn tại hoặc không tồn tại"* đó — và đấy chính là lúc **Con trỏ (`Pointer`) cùng `nullptr`** bước ra sân khấu ở **Bài 028**!
