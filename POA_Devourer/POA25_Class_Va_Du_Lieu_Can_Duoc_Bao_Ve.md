# PATH OF AWAKENING — BÀI 025: CLASS VÀ DỮ LIỆU CẦN ĐƯỢC BẢO VỆ
**`class` và `object` · Đóng gói (`public` / `private`) & Bất biến Lớp (*Class Invariant*) · Giải phẫu Bộ nhớ & Địa chỉ Ẩn `this` · `method` vs `method const` · Tách `class` Ra `.h` / `.cpp` · So sánh `struct` vs `class` Theo Mục Đích Thiết Kế (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Mở màn **Phần 04 — Đối tượng và tài nguyên an toàn** (*Nền dùng được — Chuyển từ dữ liệu trần trụi sang thực thể tự bảo vệ bất biến*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy (chưa trộn Macro/API Unreal Engine 5).
- **Kiến thức tiền đề dùng lại:** Bài 019 (`struct` gom dữ liệu & khởi tạo `{}`), Bài 021 (tham chiếu `T&` và tham chiếu hằng `const T&`), Bài 022 (chia chương trình thành `.h` và `.cpp`), Bài 023 (`assert` kiểm bất biến nội bộ & bộ ca thử tự động).
- **Đích cần đạt của Bài 025:**
  1. Hiểu rõ **bản chất bộ nhớ của `class` và `object`**: vì sao tạo 100 `object` sẽ có 100 vùng dữ liệu độc lập trong RAM nhưng chỉ dùng chung **1 bản mã máy duy nhất** của các `method` thông qua cơ chế truyền địa chỉ ngầm (`this`).
  2. Thiết lập rào chắn **`private` / `public`** để bảo vệ **Bất biến lớp (*Class Invariant*)**; hiểu vì sao bộ `Get`/`Set` mù quáng làm phá sản tính đóng gói và phải thay bằng các **Phương thức Hành vi Miền bài toán (*Domain Behavior Methods*)**.
  3. Nắm vững bản chất của **`method const`** (chữ `const` đặt sau ngoặc tròn `()`) và mối liên kết sống còn với tham số **`const T&`** từ Bài 021.
  4. Phân biệt chuẩn xác khi nào chọn **`struct`**, khi nào chọn **`class`** dựa trên mục đích thiết kế, và tách trọn vẹn một `class` ra hai tệp `.h` / `.cpp` kèm bộ kiểm thử tự động `14/14` ca biên.

> [!TIP]
> **Nhịp tự học gợi ý (Chia 6 Chặng × 20–25 phút):**
> Suốt Phần 03 (Bài 017–024), chúng ta đã gom dữ liệu vào `struct` và viết các hàm tự do bên ngoài để kiểm tra luật. Nhưng `struct` có một tử huyệt: mọi biến thành viên đều phơi bày trần trụi ra ngoài — bất kỳ dòng code nào ở `main.cpp` cũng có thể lén gán `duplio.currentHp = -500;` hoặc `duplio.currentHp = 99999;` đi đường vòng qua mặt toàn bộ các hàm kiểm tra! Bước sang **Phần 04**, `class` chính là bước tiến hóa biến một gói dữ liệu thụ động thành **một tế bào sống có màng bọc bảo vệ**: dữ liệu nội tạng khóa kín bên trong, chỉ mở đúng những cổng giao tiếp hợp pháp ra bên ngoài!

---

## Bản đồ 6 Chặng Tự Học — Bài 025

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :--- | :--- |
| **Chặng 1** | **Phần I** | Tử huyệt của dữ liệu trần trụi, Bất biến lớp (*Class Invariant*) & Giải phẫu bộ nhớ thực sự của `class` / `object` (bí mật `sizeof` và địa chỉ ngầm) | `01 – 04` | ~20 phút |
| **Chặng 2** | **Phần II** | Rào chắn `private` / `public`, bẫy "Setter giả cầy" vs Phương thức hành vi miền bài toán (*Domain Methods*) & Thuộc tính suy dẫn | `05 – 08` | ~25 phút |
| **Chặng 3** | **Phần III** | Giải phẫu `method const` (tại sao `const` nằm cuối hàm?), cú bắt tay sinh tử với `const T&` (Bài 021) & bẫy trả tham chiếu làm thủng vỏ `private` | `09 – 12` | ~20 phút |
| **Chặng 4** | **Phần IV** | So sánh `struct` vs `class` theo mục đích kiến trúc (*C++ Core Guidelines C.2*), tách `class` ra `.h`/`.cpp` & khóa bất biến bằng `AssertInvariant()` | `13 – 16` | ~20 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** 2 chương trình C++20 hoàn chỉnh (Mô phỏng giao tranh đêm kiểm chứng `sizeof` & Project 3 file kèm 14 ca thử Debug/Release) | `17 – 20` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Quy trình phối hợp AI chuyển luật HP sang `class`, 8 Bài tập thực chiến (truy vết, bắt lỗi compile, review AI, soi `this` bằng Debugger) + Đáp án & Checklist | `21 – 22` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. TỪ GÓI DỮ LIỆU TRẦN TRỤI ĐẾN THỰC THỂ TỰ BẢO VỆ (`class` & `object`)

### 01. Cơn Ác Mộng Khi Dữ Liệu Sinh Tử Nằm Phơi Bày Trong `struct`

Hãy hình dung trong bản dựng đầu tiên của *Prototype of Devourer*, anh dùng một `struct` quen thuộc từ **Bài 019** để lưu sinh mệnh của chiến binh bào tử `Duplio`, tháp canh `Invader` và hạch rễ `MyceliumNode`:

```cpp
// Mô hình cũ kiểu Bài 019: Toàn bộ dữ liệu mở toang (public mặc định)
struct RawHealth {
    std::string ownerTag{"DUP-01"};
    int maxHp{80};
    int currentHp{80};
    int maxShield{20};
    int bioShield{20};
    bool isAlive{true};
};
```

Dù anh đã rất cẩn thận viết riêng một hàm `ApplySafeDamage(RawHealth& target, int dmg)` ở file khác, nhưng vì mọi trường của `RawHealth` đều **mở toang không rào chắn**, khi dự án phình lên 20–30 file `.cpp` (hoặc khi anh nhờ AI viết thêm tính năng bẫy độc, hào quang hồi máu, UI thanh máu), bốn tai nạn kinh điển sau đây sớm muộn cũng nổ ra:

1. **Máu âm xuyên đáy (`currentHp < 0`):** Một đoạn code xử lý nổ mìn viết tắt `duplioHp.currentHp -= 250;` thay vì gọi hàm chuẩn. Thế là thanh máu tụt xuống `-170/80`, kéo theo thanh tiến trình UI vẽ tràn ngược sang mép trái màn hình!
2. **Hồi máu tràn trần (`currentHp > maxHp`):** Một nhánh hiệu ứng đứng trên rễ nấm `MyceliumNode` viết `duplioHp.currentHp += 30;` mỗi giây mà quên kẹp trần `maxHp`, biến `Duplio` `80 HP` thành quái vật `4500/80 HP`!
3. **Sát thương âm biến thành... phép hồi máu bất tử:** Ai đó tính công thức `int dmg{rawAtk - armor};` khi giáp `Invader` dày hơn đòn đánh (`10 - 35 = -25`), rồi trừ thẳng `currentHp -= (-25)` — vô tình **bơm thêm `+25 HP` cho kẻ địch mỗi lần bắn trúng**!
4. **Lỗi "Xác sống bất tử" (*Zombie State Bug*):** Một hàm trừ `duplioHp.currentHp = 0;` nhưng quên gạt `duplioHp.isAlive = false;`. Kết quả là trên màn hình máu đã `0/80`, nhưng AI của `Invader` kiểm tra `if (duplioHp.isAlive)` vẫn thấy `true` nên cứ đứng nã đạn điên cuồng vào một cái xác rỗng!

> **Gốc rễ của thảm họa:** Khi dữ liệu mở tự do (`public`), trách nhiệm giữ đúng luật bị **phân tán ra hàng trăm nơi sử dụng** trong toàn dự án. Chỉ cần **1 nơi** trong 100 nơi đó quên kiểm tra điều kiện biên, dữ liệu sẽ rơi vào trạng thái phi lý mà bạn phải mò kim đáy bể mới tìm ra kẻ thủ phạm!

---

### 02. Hai Khái Niệm Trụ Cột: Bất Biến Lớp (*Class Invariant*) & Đóng Gói (*Encapsulation*)

Trước khi học cú pháp `class`, chúng ta cần nắm thật chắc hai thuật ngữ nền tảng đứng sau toàn bộ triết lý thiết kế đối tượng hiện đại:

- **Bất biến lớp (*Class Invariant*):** Là **tập hợp các điều kiện hợp lệ bắt buộc phải luôn đúng** đối với dữ liệu bên trong một đối tượng ngay sau khi đối tượng khởi tạo xong và trước/sau mọi thao tác gọi từ bên ngoài.
  - Ví dụ với thực thể sinh mệnh `BioHealth` trong *Prototype of Devourer*, **5 bất biến sinh học bất khả xâm phạm** là:
    1. Định danh chủ sở hữu không được rỗng: `!ownerTag_.empty()`.
    2. Máu tối đa phải từ `1` trở lên: `maxHp_ >= 1` (không tồn tại sinh vật có trần máu `0` hay âm — tránh luôn lỗi chia cho `0` khi tính phần trăm thanh máu!).
    3. Máu hiện tại luôn nằm gọn trong đoạn `[0, maxHp_]`: `0 <= currentHp_ && currentHp_ <= maxHp_`.
    4. Trần màng nhầy sinh học không âm: `maxShield_ >= 0`.
    5. Màng nhầy hiện tại luôn nằm gọn trong đoạn `[0, maxShield_]`: `0 <= bioShield_ && bioShield_ <= maxShield_`.
- **Đóng gói (*Encapsulation*):** Là cơ chế kỹ thuật **gom chung dữ liệu nội bộ và các hàm thao tác lên chính dữ liệu đó vào trong một đơn vị (`class`)**, đồng thời **khóa kín dữ liệu thô (`private`)** để ép mọi tác động từ bên ngoài bắt buộc phải đi qua các cổng hàm kiểm soát (`public methods`).

```mermaid
flowchart LR
    subgraph Outside["Thế giới bên ngoài (main.cpp, Combat, HUD)"]
        Caller1["Đòn bắn Invader: ApplyDamage(90)"]
        Caller2["Rễ MyceliumNode: RegenerateOnMycelium(200)"]
        Caller3["Thanh HUD: CurrentHp(), IsAlive()"]
        Hacker["Gán bừa: currentHp_ = -500"]
    end

    subgraph BioHealthClass["class BioHealth (Tế bào tự bảo vệ Bất biến)"]
        subgraph PublicGate["Cổng public (Lính gác kiểm biên)"]
            M1["ApplyDamage(int)"]
            M2["RegenerateOnMycelium(int)"]
            M3["CurrentHp() const / IsAlive() const"]
        end

        subgraph PrivateCore["Lõi private (Bất biến: 0 <= currentHp_ <= maxHp_)"]
            D1["ownerTag_"]
            D2["currentHp_ / maxHp_"]
            D3["bioShield_ / maxShield_"]
        end
    end

    Caller1 --> M1 --> D2
    Caller2 --> M2 --> D2
    Caller3 --> M3 --> D2
    Hacker -. "LỖI BIÊN DỊCH! (Chặn ngay lúc Build)" .-> D2
```

Nhờ kiến trúc này, nếu ngày mai thanh máu bị sai luật, anh **không cần lục tung 50 file `.cpp` của dự án** nữa — anh chỉ cần mở đúng **1 file duy nhất (`bio_health.cpp`)** vì không một dòng code nào ngoài file đó có quyền chạm tay vào `currentHp_`!

---

### 03. Giải Phẫu Bộ Nhớ Phần Cứng: `class` vs `object`, Bí Mật `sizeof` Và Địa Chỉ Ngầm `this`

Nhiều người mới học thường có một hiểu lầm rất lớn về bộ nhớ khi thấy hàm được viết bên trong `class`:
> *"Nếu em nhét 13 hàm (`ApplyDamage`, `RegenerateOnMycelium`, `CurrentHp`, ...) vào bên trong `class BioHealth`, thế lúc game thả 1.000 con `Duplio` và `Invader` ra bản đồ thì C++ phải nhân bản 1.000 bộ hàm đó trong RAM, làm phình bộ nhớ gấp chục lần so với `struct` sao?!"*

Câu trả lời của kiến trúc C++ là: **KHÔNG HỀ TỐN THÊM DÙ CHỈ `1 BYTE` RAM NÀO!** Hãy bóc tách tận lớp thanh ghi CPU và RAM để thấy sự biến hóa tuyệt đẹp giữa **dữ liệu**, **hàm** và **con trỏ địa chỉ ngầm**:

#### A. Phân biệt `class` (Bản thiết kế) và `object` (Thực thể sống trong RAM)
- **`class BioHealth`** chỉ là **bản thiết kế kiểu dữ liệu (*type blueprint*)** dùng ở thời điểm biên dịch. Bản thân định nghĩa `class BioHealth` **chiếm `0 byte` RAM dữ liệu** khi chưa có biến nào được tạo ra.
- **`object` (*instance* — đối tượng/thực thể)** là vùng nhớ thực sự được cấp phát trên *Stack* (hoặc trong `std::vector`) khi anh khai báo biến từ bản thiết kế đó:
  ```cpp
  BioHealth duplioScout{};   // Object thứ 1: vùng nhớ riêng tại địa chỉ (ví dụ) 0x7ffd1000
  BioHealth invaderSentry{}; // Object thứ 2: vùng nhớ riêng tại địa chỉ (ví dụ) 0x7ffd1030
  ```

#### B. Dữ liệu nhân bản độc lập, còn Mã máy của `method` dùng chung duy nhất 1 bản!
Khi chương trình chạy, hệ điều hành chia bộ nhớ thành các phân vùng tách biệt:

```mermaid
flowchart TD
    subgraph StackRAM["Vùng nhớ Dữ liệu (Stack RAM) — Mỗi Object sở hữu vùng byte riêng"]
        ObjA["Object duplioScout (48 bytes tại 0x7ffd1000): ownerTag_='DUP-09', maxHp_=80, currentHp_=80, maxShield_=25, bioShield_=25"]
        ObjB["Object invaderSentry (48 bytes tại 0x7ffd1030): ownerTag_='INV-04', maxHp_=160, currentHp_=160, maxShield_=40, bioShield_=40"]
    end

    subgraph CodeSeg["Vùng Mã máy (.text Code Segment) — Chỉ tồn tại DUY NHẤT 1 bản cho toàn chương trình"]
        Fn1["Mã máy BioHealth::ApplyDamage(BioHealth* ngầm this, int rawDamage)"]
        Fn2["Mã máy BioHealth::CurrentHp(const BioHealth* ngầm this)"]
    end

    ObjA -- "1. duplioScout.ApplyDamage(90) truyền ngầm địa chỉ 0x7ffd1000" --> Fn1
    ObjB -- "2. invaderSentry.ApplyDamage(45) truyền ngầm địa chỉ 0x7ffd1030" --> Fn1
```

- **Thực nghiệm đo `sizeof` trên GCC x86-64 (sẽ chạy thực tế ở Lab 01):**
  - `sizeof(RawHealthDataOnly)` (1 `std::string` `32` bytes + 4 biến `int` `16` bytes, **`0` hàm**) = **`48 bytes`**.
  - `sizeof(BioHealth)` (cùng đúng 1 `std::string` + 4 biến `int`, cộng thêm **`13` phương thức `method`**) = **vẫn đúng `48 bytes`!**
- **Vậy làm sao 1 bản mã máy duy nhất của `ApplyDamage` biết lúc nào phải trừ máu của `duplioScout`, lúc nào phải trừ máu của `invaderSentry`?**
  - Đây chính là sự kết hợp kỳ diệu giữa **hàm** và **địa chỉ bộ nhớ** trong C++:
  - Khi anh viết cú pháp hướng đối tượng gọn đẹp:
    ```cpp
    duplioScout.ApplyDamage(90);
    ```
  - Ở hậu trường, trình biên dịch C++ âm thầm dịch lời gọi đó thành lời gọi hàm cấp thấp có **một tham số ẩn số 0** chứa **địa chỉ vùng nhớ của `duplioScout`**:
    ```cpp
    // Minh họa cơ chế ngầm của trình biên dịch (mã khái niệm):
    BioHealth__ApplyDamage(&duplioScout, 90);
    ```
  - Bên trong thân hàm `ApplyDamage`, địa chỉ ẩn đó được C++ đặt tên từ khóa là **`this`** (*con trỏ trỏ tới chính `object` đang gọi hàm*). Khi anh viết `currentHp_ -= hpLost;` bên trong `ApplyDamage`, trình biên dịch tự động hiểu là: *"Hãy tìm đến vùng RAM tại địa chỉ `this` (tức `0x7ffd1000` của `duplioScout`) rồi trừ ô `currentHp_` ở đó!"* Nhờ vậy, ô `currentHp_` tại địa chỉ `0x7ffd1030` của `invaderSentry` không hề bị suy suyển dù chỉ 1 bit!
  - *(Ghi chú lộ trình: Cú pháp con trỏ tường minh `T*`, `nullptr` và toán tử mũi tên `->` trong gameplay sẽ được chúng ta mổ xẻ chuyên sâu ở **Bài 028**. Ngay tại Bài 025 này, nắm được bản chất "tham số địa chỉ ẩn `this`" sẽ giúp anh hiểu thấu 100% cơ chế của `method` và `method const` ở Chặng 3 mà không bao giờ phải học vẹt!)*

---

### 04. Quy Ước Đặt Tên Biến Thành Viên `private` Có Hậu Tố Gạch Dưới (`memberName_`)

Trong một `class`, bên trong thân `method` sẽ xuất hiện cùng lúc **hai loại biến**:
1. **Tham số truyền vào / biến cục bộ** (chỉ sống tạm vài nano-giây trong một lần gọi hàm, ví dụ `maxHp`, `rawDamage`).
2. **Biến thành viên của `object` (*data members*)** (sống bền bỉ suốt vòng đời của `object`, ví dụ `maxHp_`, `currentHp_`).

Nếu đặt trùng tên hoặc không có dấu hiệu nhận diện, người đọc (và cả chính anh sau 2 tuần quay lại) sẽ rất dễ vấp lỗi tự gán vô nghĩa `maxHp = maxHp;` (gán tham số cho chính tham số, còn biến của `object` vẫn giữ nguyên giá trị cũ!).

Theo chuẩn công nghiệp **Google C++ Style Guide** và **C++ Core Guidelines**, chúng ta thống nhất quy ước sạch sẽ sau xuyên suốt Phần 04:
- **Biến thành viên `private` của `class`:** dùng `camelCase` kèm **dấu gạch dưới ở cuối (`_`)** — ví dụ: `ownerTag_`, `maxHp_`, `currentHp_`, `bioShield_`.
- **Biến của `struct` dữ liệu thuần (`public`):** giữ nguyên `camelCase` không gạch dưới — ví dụ: `report.hpLost`, `report.shieldAbsorbed`.
- **Tên `method` của `class`:** dùng `PascalCase` bắt đầu bằng động từ hoặc danh từ rõ nghĩa — ví dụ: `ApplyDamage(...)`, `CurrentHp()`, `IsAlive()`.

Chỉ cần liếc mắt vào bất kỳ dòng code nào: hễ thấy dấu `_` ở đuôi (`currentHp_ -= hpLost;`), não anh nhận diện ngay lập tức trong `0.1 giây`: **"À! Dòng này đang biến đổi trạng thái nội tạng của `object`!"**

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> Nếu `class BioHealth` hiện có kích thước `sizeof(BioHealth) == 48` bytes, và anh viết thêm 20 `method` kiểm tra/tính toán mới vào trong `class BioHealth` (không thêm biến thành viên và không dùng hàm ảo `virtual`), thì `sizeof(BioHealth)` sẽ tăng lên thành bao nhiêu bytes? Và khi tạo `BioHealth a{}; BioHealth b{};`, hai đối tượng này dùng chung cái gì, tách riêng cái gì?
>
> <details>
> <summary>💡 Bấm để đối chiếu đáp án</summary>
>
> - `sizeof(BioHealth)` **vẫn giữ nguyên đúng `48 bytes`** (tăng `0` byte)!
> - Hai đối tượng `a` và `b` **tách riêng hoàn toàn 2 vùng dữ liệu `48 bytes`** ở hai địa chỉ khác nhau trên RAM (nên máu của `a` tụt không ảnh hưởng tới `b`), nhưng **dùng chung duy nhất 1 bản mã máy** của tất cả các `method` trong phân vùng mã lệnh (`.text`), phân biệt nhau nhờ địa chỉ ngầm `this` truyền vào mỗi lần gọi `a.Method()` hay `b.Method()`.
> </details>

---

# CHẶNG 2 — PHẦN II. RÀO CHẮN `private` / `public` VÀ THIẾT KẾ CỔNG HÀNH VI (`method`)

### 05. Hai Nhãn Quyền Truy Cập `public:` Và `private:` (Lá Chắn `0` Chi Phí Runtime)

Bên trong thân `class`, C++ dùng các **nhãn chỉ định quyền truy cập (*access specifiers*)** để chia vùng lãnh thổ:

```cpp
class BioHealth {
public:
    // Mọi thành phần khai báo dưới nhãn public:
    // -> Code bên ngoài class (main.cpp, hệ thống Combat, UI) ĐƯỢC PHÉP gọi.
    DamageReport ApplyDamage(int rawDamage);
    int CurrentHp() const;
    bool IsAlive() const;

private:
    // Mọi thành phần khai báo dưới nhãn private:
    // -> CHỈ các method thuộc chính class BioHealth mới được chạm tới!
    // -> Mọi truy cập trực tiếp từ bên ngoài đều nổ LỖI BIÊN DỊCH.
    std::string ownerTag_{"Unassigned-Entity"};
    int maxHp_{100};
    int currentHp_{100};
    int maxShield_{0};
    int bioShield_{0};
}; // <--- Đừng bao giờ quên dấu chấm phẩy kết thúc định nghĩa class!
```

Ba đặc tính cơ chế cực kỳ quan trọng anh cần ghi nhớ:
1. **Mặc định của `class` là `private`:** Nếu ở đầu `class BioHealth {` anh viết biến hay hàm mà chưa ghi nhãn nào, C++ tự động khóa chúng vào `private`. Tuy nhiên, thói quen tốt nhất là **luôn viết tường minh cả hai nhãn**: đặt khối **`public:` lên trước** (vì người đọc header `.h` quan tâm giao diện sử dụng trước tiên), và đặt khối **`private:` xuống dưới**.
2. **Khóa luôn cả cửa hậu khởi tạo gộp `{...}`:** Ở Bài 019, với `struct RawHealth`, ai cũng có thể lách luật viết `RawHealth hack{"DUP", -10, 9999, -5, 500};`. Nhưng ngay khi các biến thành viên nằm trong **`private:`**, C++20 lập tức tước tư cách *Aggregate* của lớp đó:
   - Khai báo mặc định rỗng `BioHealth scout{};` **HỢP LỆ** — trình biên dịch tự động khởi tạo mọi biến `private` bằng giá trị mặc định an toàn trong ngoặc nhọn (`"Unassigned-Entity"`, `100`, `100`, `0`, `0`), đảm bảo `object` vừa chào đời đã thỏa mãn 100% bất biến! *(Sang **Bài 026**, chúng ta sẽ học **Constructor** để truyền tham số cấu hình trực tiếp ngay lúc khai báo `BioHealth scout{"DUP-09", 80, 25}` một cách có kiểm định).*
   - Còn nếu ai đó cố tình truyền bừa `BioHealth hack{"DUP", -10, 9999, -5, 500};` → **LỖI BIÊN DỊCH NGAY LẬP TỨC!**
3. **Bảo vệ ở thời điểm Biên dịch (*Zero Runtime Overhead*):** Việc kiểm tra `private` / `public` diễn ra **100% lúc Build**. Khi đã biên dịch thành mã máy `.exe`, CPU đọc biến `private` bên trong `method` nhanh y hệt đọc biến `struct` thường, không tốn thêm dù chỉ `1` lệnh kiểm tra quyền lúc chạy game!

---

### 06. Bẫy "Encapsulation Giả Cầy" (`Get`/`Set` Mù Quáng) vs Phương Thức Hành Vi Miền Bài Toán

Đây là sai lầm phổ biến nhất của người mới học lập trình hướng đối tượng (và cũng là thói xấu rất hay gặp khi nhờ AI sinh code theo kiểu văn mẫu trường lớp):

```cpp
// ❌ PHẢN MẪU (ANTI-PATTERN): Đóng gói "giả cầy" bằng Setter không não!
class BadHealth {
public:
    int GetCurrentHp() const { return currentHp_; }
    void SetCurrentHp(int hp) { currentHp_ = hp; } // <--- CỬA HẬU PHÁ NÁT PRIVATE!

    int GetMaxHp() const { return maxHp_; }
    void SetMaxHp(int m) { maxHp_ = m; }           // <--- Cho phép gán maxHp_ = -50!

private:
    int maxHp_{100};
    int currentHp_{100};
};
```

Hãy nhìn kỹ `BadHealth` ở trên: tác giả cất công giấu `currentHp_` vào `private`, rồi ngay dòng trên lại mở toang hàm `SetCurrentHp(int hp)` gán thẳng `currentHp_ = hp;` không một dòng kiểm luật! Người bên ngoài gọi `duplio.SetCurrentHp(-9999);` hay `duplio.SetMaxHp(0);` vẫn phá nát toàn bộ bất biến y hệt như để biến `public`! Việc bọc `Get`/`Set` vô tội vạ như vậy chỉ làm code dài dòng thêm mà **giá trị bảo vệ bằng `0`**.

> [!IMPORTANT]
> **Nguyên tắc Thiết kế Cổng `public` Chuẩn Kỹ Sư Game:**
> Đừng hỏi *"Làm sao cho bên ngoài sửa từng biến `private`?"*. Hãy hỏi: **"Trong thế giới *Prototype of Devourer*, những SỰ KIỆN SINH HỌC HỢP PHÁP nào có thể làm thay đổi sinh mệnh của một thực thể, và luật biên của từng sự kiện đó là gì?"**

Thay vì `SetCurrentHp` mù quáng, `class BioHealth` chỉ mở **4 cổng biến đổi trạng thái (*Mutator / Command Methods*)** mang đúng ngôn ngữ gameplay và canh gác bất biến chặt chẽ:

| Phương thức `public` | Ý nghĩa trong *Prototype of Devourer* | Luật canh gác Bất biến ở ngay đầu cổng |
| :--- | :--- | :--- |
| **`ConfigurePool(tag, maxHp, initHp, maxShield, initShield)`** | Thiết lập hồ sơ chỉ số gốc cho cá thể `Duplio`, `MyceliumNode` hay `Invader`. | Kiểm tra nguyên tử (*Atomic*): `tag` không rỗng, `maxHp >= 1`, `1 <= initHp <= maxHp`, `maxShield >= 0`, `0 <= initShield <= maxShield`. Sai **bất kỳ** vế nào → trả `false` và **giữ nguyên trạng thái cũ**, tuyệt đối không sửa dở dang! |
| **`ApplyDamage(rawDamage)`** | Nhận một đòn tấn công (đạn `Invader`, axit bào tử, bẫy). | Nếu `rawDamage <= 0` hoặc cá thể đã tử trận (`!IsAlive()`) → từ chối (`accepted = false`). Ngược lại: màng nhầy `bioShield_` hấp thụ trước, sát thương dư mới trừ vào `currentHp_`, chạm đáy **kẹp cứng tại `0`** (không bao giờ âm!). Đúng khoảnh khắc tụt từ sống xuống `0` mới bật `becameFatal = true`. |
| **`RegenerateOnMycelium(healAmount)`** | Hồi phục mô tế bào khi `Duplio` nép vào vùng an toàn của `MyceliumNode`. | Nếu `healAmount <= 0` hoặc **đã tử trận (`!IsAlive()`)** → trả về `0` (**cấm hồi sinh xác chết** — `Duplio` chết là vĩnh viễn mất xác, mạng lưới phải ấp cá thể mới!). Nếu còn sống: cộng máu nhưng **kẹp cứng tại trần `maxHp_`**, trả về lượng máu thực tế đã hồi. |
| **`RechargeBioShield(shieldAmount)`** | Nạp lại lớp màng nhầy bảo vệ sinh học. | Nếu `shieldAmount <= 0`, đã tử trận (`!IsAlive()`), hoặc chủng loài không có giáp (`maxShield_ == 0`) → trả về `0`. Ngược lại: nạp và **kẹp cứng tại trần `maxShield_`**. |

Anh thấy sự khác biệt đẳng cấp chưa? Với 4 cánh cổng này, **không một thế lực nào bên ngoài `BioHealth`** — dù là code của đồng đội, code của AI viết nhầm, hay dữ liệu người chơi nhập bậy — có thể đẩy `BioHealth` vào trạng thái máu âm, máu vượt trần, hay hồi sinh xác chết!

---

### 07. Bẫy "Lưu Trạng Thái Thừa Dễ Lệch Pha" vs "Phương Thức Truy Vấn Suy Dẫn" (*Derived Query*)

Quay lại lỗi *"Xác sống bất tử"* ở Mục 01: tại sao trong `RawHealth` lại xảy ra chuyện `currentHp == 0` mà `isAlive == true`?
Bởi vì `isAlive` thực chất **không phải dữ liệu độc lập** — nó chỉ là hệ quả suy ra từ `currentHp > 0`! Khi anh lưu cả `int currentHp_` lẫn `bool isAlive_` thành 2 biến trong RAM, anh đã vi phạm nguyên tắc **Một Nguồn Sự Thật Duy Nhất (*Single Source of Truth*)**: hễ có 5 hàm sửa `currentHp_` thì cả 5 hàm đều phải nhớ cập nhật lại `isAlive_`, quên 1 chỗ là lệch pha ngay!

Trong `class BioHealth`, chúng ta **xóa sổ hoàn toàn** các biến lưu thừa `isAlive_` hay `missingHp_` khỏi vùng `private`, và biến chúng thành các **Phương thức Truy vấn Suy dẫn (*Derived Query Methods*)**:

```cpp
// Không tốn thêm 1 byte lưu trữ nào trong object, và KHÔNG BAO GIỜ LỆCH PHA!
bool IsAlive() const {
    return currentHp_ > 0;
}

int MissingHp() const {
    return maxHp_ - currentHp_;
}

bool IsCritical() const {
    // Ngưỡng nguy kịch <= 25% máu (nhân chéo số nguyên currentHp_ * 4 <= maxHp_
    // để chính xác tuyệt đối, tránh sai số làm tròn của phép chia hoặc số thực float!)
    return IsAlive() && (currentHp_ * 4 <= maxHp_);
}
```

Mẹo nhỏ đáng giá ngàn vàng ở hàm `IsCritical()`: thay vì viết `(currentHp_ / maxHp_) <= 0.25` (sẽ dính lỗi chia nguyên `int / int` ra `0` mà anh đã học ở Bài 005!) hay ép kiểu sang `double`, phép nhân nguyên **`currentHp_ * 4 <= maxHp_`** vừa nhanh trong 1 nhịp ALU của CPU, vừa chính xác tuyệt đối với mọi con số (ví dụ `maxHp_ = 80`: `20 * 4 <= 80` là `true`, còn `21 * 4 <= 80` là `false`)!

---

### 08. Bảng Truy Vết Trạng Thái 2 `Object` Độc Lập & Bảo Toàn Bất Biến

Hãy lần theo từng bước chạy trên RAM khi tạo hai `object` hoàn toàn độc lập: chiến binh trinh sát `dupAlpha` (`DUP-09`, máu `80/80`, màng nhầy `25/25`) và ụ súng canh gác `invTurret` (`INV-04`, máu `160/160`, giáp `40/40`):

| Bước | Lệnh gọi trong chương trình | Trạng thái `dupAlpha` (`HP` \| `Shield`) | Trạng thái `invTurret` (`HP` \| `Shield`) | Giá trị trả về & Kiểm định Bất biến |
| :---: | :--- | :---: | :---: | :--- |
| **0** | Sau `ConfigurePool(...)` cho cả hai | `80/80` \| `25/25` | `160/160` \| `40/40` | Cả 2 object độc lập thỏa mãn `0 <= hp <= max`. |
| **1** | `dupAlpha.ApplyDamage(90)` | **`15/80`** \| **`0/25`** | `160/160` \| `40/40` | Shield hút `25`, dư `65` trừ vào HP (`80 - 65 = 15`). `IsCritical() == true` (`15*4 <= 80`). `invTurret` đứng im không đổi! |
| **2** | `dupAlpha.ApplyDamage(-50)` | `15/80` \| `0/25` | `160/160` \| `40/40` | Bị chặn ngay cửa (`rawDamage <= 0`) → `accepted = false`, không bị cộng máu ngược! |
| **3** | `dupAlpha.RegenerateOnMycelium(200)` | **`80/80`** \| `0/25` | `160/160` \| `40/40` | Chỉ thiếu `65 HP` → kẹp trần tại `80/80`, trả về `actualHealed = 65`. |
| **4** | `invTurret.ApplyDamage(30)` | `80/80` \| `0/25` | `160/160` \| **`10/40`** | Giáp của `invTurret` hút trọn `30` (`40 -> 10`), HP của `invTurret` còn nguyên `160`. |
| **5** | `dupAlpha.ApplyDamage(250)` | **`0/80`** \| `0/25` | `160/160` \| `10/40` | Đòn pháo hạng nặng: kẹp cứng đáy tại `0` (không âm `-170`), `becameFatal = true`, `IsAlive() == false`. |
| **6** | `dupAlpha.RegenerateOnMycelium(50)` | `0/80` \| `0/25` | `160/160` \| `10/40` | Đã tử trận (`!IsAlive()`) → từ chối hồi sinh xác chết, trả về `0`! |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Vì sao khi `dupAlpha` đang ở `0/80 HP` (đã tử trận ở Bước 5), nếu có một viên đạn lạc bắn bồi thêm `dupAlpha.ApplyDamage(40)` nữa, hàm `ApplyDamage` bắt buộc phải trả về `becameFatal = false` thay vì `true`?
>
> <details>
> <summary>💡 Bấm để đối chiếu đáp án</summary>
>
> Trong kiến trúc game thực tế, cờ `becameFatal == true` là tín hiệu kích hoạt **chuỗi sự kiện tử trận duy nhất một lần**: phát âm thanh nổ bào tử, rơi mảnh `Theiti` xuống đất, cộng `+1` vào bộ đếm thiệt hại chiến dịch và chuyển quyền điều khiển sang `Duplio` mới. Nếu đạn lạc bắn trúng cái xác `0 HP` mà vẫn trả về `becameFatal = true`, xác chết sẽ nổ lặp lại nhiều lần và nhân đôi vật phẩm rơi ra (*duplicate loot exploit*)! Nhờ điều kiện gác cổng `if (rawDamage <= 0 || !IsAlive())` ngay đầu hàm, chỉ duy nhất đòn đánh làm cá thể chuyển từ **đang sống (`> 0`) xuống `0`** mới nhận `becameFatal = true`.
> </details>

---

# CHẶNG 3 — PHẦN III. GIẢI PHẪU `method const` & CÚ BẮT TAY SINH TỬ VỚI `const T&` (BÀI 021)

### 09. Tại Sao Từ Khóa `const` Lại Nằm Ở Cuối Dòng Khai Báo Hàm (`int CurrentHp() const`)?

Khi mới đọc code C++, hầu hết mọi người đều khựng lại trước vị trí kỳ lạ của chữ `const` này:
```cpp
int CurrentHp() const {
    return currentHp_;
}
```
*"Ủa, bình thường `const` đứng trước kiểu dữ liệu (`const int x{10};`) hoặc trước tham số (`const std::string& tag`). Sao tự nhiên ở đây chữ `const` lại nhảy ra nằm trơ trọi ở **tận đuôi hàm, sau dấu đóng ngoặc `()`** vậy?"*

Hãy nhớ lại **bí mật tham số địa chỉ ẩn số 0 (`this`)** mà anh em mình vừa mổ xẻ ở Mục 03 — mọi câu hỏi sẽ sáng tỏ trong tích tắc!
- Một hàm tự do ngoài `class` muốn cam kết *"Tôi chỉ đọc chứ không sửa đối tượng"* thì viết `const` trực tiếp lên tham số:
  ```cpp
  int ReadHpFreeFunction(const BioHealth& self) { return ...; }
  ```
- Nhưng với một **`method` bên trong `class BioHealth`**, tham số đại diện cho bản thân đối tượng đang gọi hàm (`this`) **bị ẩn đi, không nằm trong cặp ngoặc `()`**! Vậy nếu anh muốn gắn nhãn `const` lên tham số ẩn đó để thề với trình biên dịch rằng *"Phương thức này chỉ đọc dữ liệu của `object`, tuyệt đối không sửa bất kỳ biến thành viên nào!"*, anh viết chữ `const` vào đâu?
  - Nếu viết ở đầu dòng: `const int CurrentHp()` → trình biên dịch hiểu là khóa giá trị `int` trả về, **không hề khóa đối tượng `this`**!
  - Vì vậy, cha đẻ C++ (Bjarne Stroustrup) quy định: **Đặt `const` ngay sau dấu đóng ngoặc tròn `()` của danh sách tham số** chính là gắn `const` vào tham số đối tượng ẩn `this`!

```cpp
// 1. Method KHÔNG có const ở đuôi (Mutator):
//    Trình biên dịch hiểu tham số ẩn là: BioHealth* this (ĐƯỢC PHÉP sửa dữ liệu object)
DamageReport ApplyDamage(int rawDamage);

// 2. Method CÓ const ở đuôi (Query / Inspector):
//    Trình biên dịch hiểu tham số ẩn là: const BioHealth* this (CHỈ ĐỌC, CẤM sửa object!)
int CurrentHp() const;
```

Bên trong thân một `method const`, trình biên dịch bật chế độ cảnh giới tối đa:
1. **Cấm gán / sửa** bất kỳ biến thành viên nào của lớp (`currentHp_ -= 10;` → **Lỗi biên dịch!**).
2. **Cấm gọi sang bất kỳ `method` không-`const` nào khác** trên cùng đối tượng (vì gọi hàm không-`const` nghĩa là có nguy cơ làm thay đổi dữ liệu!).

---

### 10. Cú Bắt Tay Sinh Tử Giữa `const T&` (Bài 021) Và `method const` (Bài 025)

Ở **Bài 021**, anh đã thuộc nằm lòng quy tắc truyền tham số hiệu năng cao: mọi hàm chỉ đọc đối tượng lớn đều nhận tham số qua **tham chiếu hằng `const BioHealth&`**:

```cpp
void PrintVitalHud(const BioHealth& entity) {
    std::cout << entity.CurrentHp() << "/" << entity.MaxHp() << "\n";
}
```

Và đây chính là **cái bẫy lỗi biên dịch số 1** mà 99% người học C++ đều đụng phải ít nhất một lần khi tự viết `class` đầu tay:
Giả sử lúc viết `class BioHealth`, anh viết hàm `int CurrentHp() { return currentHp_; }` rất ngắn gọn, hoàn toàn không sửa biến nào bên trong, nhưng **anh quên gõ chữ `const` ở đuôi hàm**.
Ngay khi biên dịch hàm `PrintVitalHud(const BioHealth& entity)`, trình biên dịch sẽ quăng ra thông báo lỗi đỏ rực:

```text
error: passing 'const BioHealth' as 'this' argument discards qualifiers [-fpermissive]
```
*(Trên Visual Studio MSVC: `error C2662: 'int BioHealth::CurrentHp(void)': cannot convert 'this' pointer from 'const BioHealth' to 'BioHealth &'`).*

**Tại sao trình biên dịch biết rõ thân hàm `return currentHp_;` không hề sửa gì mà vẫn cấm?**
Bởi vì trong kiến trúc nhiều file `.h` / `.cpp` (**Bài 022**), khi biên dịch tệp `hud.cpp` (nơi gọi `entity.CurrentHp()`), trình biên dịch **chỉ nhìn thấy dòng khai báo nguyên mẫu trong `bio_health.h`**, hoàn toàn không nhìn thấy phần thân hàm nằm bên `bio_health.cpp`!
- Trình biên dịch chỉ tin vào **Hợp đồng chữ ký hàm**: không có chữ `const` ở đuôi nghĩa là hàm này **không cam kết giữ nguyên dữ liệu**.
- Mà `entity` lại là `const BioHealth&` (đã thề không cho ai sửa). Trao một đối tượng `const` vào tay một hàm không cam kết `const` là vi phạm hợp đồng an toàn kiểu (*type safety*) → Trình biên dịch chặn đứng ngay lập tức!

> [!WARNING]
> **Kỷ luật `const-correctness` bắt buộc ngay từ dòng khai báo đầu tiên:**
> Mọi `method` chỉ đọc/truy vấn thông tin của `class` (`CurrentHp`, `MaxHp`, `MissingHp`, `IsAlive`, `IsCritical`, `OwnerTag`, ...) **BẮT BUỘC phải gắn hậu tố `const` ngay từ lúc thiết kế `.h`**. Đừng đợi đến lúc truyền vào `const T&` bị báo lỗi mới quay lại vá từng hàm!

| Tình huống đối tượng gọi hàm | Gọi `method const` (`CurrentHp() const`) | Gọi `method` thường (`ApplyDamage(20)`) |
| :--- | :---: | :---: |
| Đối tượng thường `BioHealth dup{};` hoặc `BioHealth& ref` | ✅ **Được phép** (có quyền sửa thì đương nhiên có quyền đọc) | ✅ **Được phép** |
| Đối tượng hằng `const BioHealth dup{};` hoặc **`const BioHealth& view`** | ✅ **Được phép** | ❌ **LỖI BIÊN DỊCH!** (Bảo vệ tuyệt đối dữ liệu chỉ đọc) |

---

### 11. Hợp Đồng Hàm (*Function Contracts*) Chuẩn Mực Của `class BioHealth`

Kết hợp tư duy Hợp đồng hàm từ Phần 02–03 với phân loại **Mutator (Biến đổi)** vs **Query (Truy vấn `const`)**, toàn bộ giao diện `public` của `BioHealth` được quy hoạch rạch ròi như sau:

| Nhóm | Chữ ký Phương thức (`public`) | Tiền điều kiện & Xử lý biên (*Preconditions*) | Hậu điều kiện & Cam kết Bất biến (*Postconditions*) |
| :--- | :--- | :--- | :--- |
| **Mutator** | `bool ConfigurePool(const std::string& tag, int maxHp, int initHp, int maxShield, int initShield)` | Kiểm tra nguyên tử: `!tag.empty()`, `maxHp >= 1`, `1 <= initHp <= maxHp`, `maxShield >= 0`, `0 <= initShield <= maxShield`. | Nếu hợp lệ: cập nhật đủ 5 trường, trả `true`. Nếu sai bất kỳ điều kiện nào: trả `false` và **không chạm vào dữ liệu cũ**. |
| **Mutator** | `DamageReport ApplyDamage(int rawDamage)` | Nếu `rawDamage <= 0` hoặc `!IsAlive()`: từ chối ngay (`accepted = false`). | Trừ `bioShield_` trước, phần dư trừ `currentHp_` kẹp đáy `0`. `becameFatal = true` duy nhất ở đòn làm máu chạm `0`. |
| **Mutator** | `int RegenerateOnMycelium(int healAmount)` | Nếu `healAmount <= 0` hoặc `!IsAlive()`: trả `0` ngay. | Cộng máu kẹp trần `maxHp_`. Trả về số HP thực tế đã tăng (`0 .. maxHp_ - oldHp`). |
| **Mutator** | `int RechargeBioShield(int shieldAmount)` | Nếu `shieldAmount <= 0`, `!IsAlive()` hoặc `maxShield_ == 0`: trả `0` ngay. | Cộng màng nhầy kẹp trần `maxShield_`. Trả về lượng Shield thực tế đã nạp. |
| **Query (`const`)** | `const std::string& OwnerTag() const` | Không yêu cầu (luôn hợp lệ trên mọi `BioHealth`). | Trả tham chiếu chỉ đọc tới `ownerTag_` (`0` byte copy chuỗi), không đổi trạng thái. |
| **Query (`const`)** | `int CurrentHp() const` / `MaxHp() const` / `MissingHp() const` / `BioShield() const` / `MaxShield() const` | Không yêu cầu. | Trả bản sao `int` tức thời (`4` bytes), đảm bảo `0 <= CurrentHp() <= MaxHp()`. |
| **Query (`const`)** | `bool IsAlive() const` / `bool IsCritical() const` | Không yêu cầu. | `IsAlive()` đúng khi `currentHp_ > 0`; `IsCritical()` đúng khi còn sống và `currentHp_ * 4 <= maxHp_`. |

---

### 12. Cảnh Giác Bẫy Trả Về Tham Chiếu Làm "Thủng Vỏ `private`" & Giải Mã Dòng Hai Chữ `const`

Hãy quan sát hai đoạn code dưới đây — một đoạn là **lỗ hổng chí mạng phá vỡ `private`**, còn một đoạn là **kỹ thuật chuẩn C++ hiệu năng cao**:

#### A. Bẫy trả về tham chiếu thường (`T&`) tới biến `private` — Mở đường hầm xuyên tường!
```cpp
class LeakyHealth {
public:
    // ❌ THẢM HỌA BẢO MẬT LỚP: Trả về tham chiếu KHÔNG const tới biến private!
    int& CurrentHp() {
        return currentHp_;
    }

private:
    int currentHp_{80};
};

// Hệ quả bên ngoài main.cpp:
LeakyHealth dup{};
dup.CurrentHp() = -99999; // HỢP LỆ CÚ PHÁP! Đâm xuyên thủng tường private gán thẳng vào currentHp_!
```
Vì `CurrentHp()` trả về bí danh `int&` nối thẳng vào ô nhớ `currentHp_` bên trong `object` (**Bài 021**), kẻ gọi bên ngoài có thể đặt hàm đó ở vế trái dấu `=` và ghi đè bất kỳ con số rác rưởi nào mà không đi qua bất kỳ hàm kiểm tra nào!
- **Quy tắc thép:** Với các kiểu nhỏ rẻ tiền (`int`, `double`, `bool`, `enum class`), các hàm đọc (`Query`) **luôn trả về theo giá trị (*return by value*: `int CurrentHp() const`)**.

#### B. Giải mã dòng lệnh có 2 chữ `const`: `const std::string& OwnerTag() const`
Thế còn với biến thành viên nặng như chuỗi `std::string ownerTag_` (hoặc một `std::vector` lớn)? Nếu mỗi lần vẽ khung hình HUD (`60` lần/giây) gọi `OwnerTag()` đều copy nguyên chuỗi `std::string` mới thì rất phí bộ nhớ. Lúc này ta muốn trả về tham chiếu để **không phải copy**, nhưng vẫn **cấm tuyệt đối người ngoài sửa chuỗi `ownerTag_`**. Ta viết:

```cpp
const std::string& OwnerTag() const {
    return ownerTag_;
}
```

Hai chữ `const` ở đầu và cuối dòng này đảm nhiệm **hai sứ mệnh bảo vệ hoàn toàn khác nhau**:
1. **Chữ `const` thứ nhất (`const std::string&` ở đầu):** Khóa **cánh cửa đầu ra** — người nhận kết quả bên ngoài chỉ được nhìn chuỗi `ownerTag_` qua tấm kính chống đạn chỉ đọc, nếu cố viết `dup.OwnerTag() = "Hacked";` hay `dup.OwnerTag().clear();` sẽ bị nổ lỗi biên dịch ngay!
2. **Chữ `const` thứ hai (`... const` ở cuối):** Khóa **bản thân thân hàm bên trong** — cam kết bản thân hàm `OwnerTag()` không sửa đổi `object`, nhờ đó hàm `OwnerTag()` có thể được gọi thoải mái từ một tham số `const BioHealth& entity`!

*(Ghi chú an toàn từ Bài 021: Trả về `const std::string&` tới biến thành viên `ownerTag_` là an toàn chừng nào đối tượng `BioHealth` đó còn đang sống. Sang **Bài 026** và **Bài 029**, chúng ta sẽ học thêm quy tắc vòng đời để không bao giờ giữ tham chiếu này lâu hơn tuổi thọ của chính `object`!)*

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Giả sử trong `class BioHealth` anh viết một phương thức `int PeekHpAndCountCall() const` có hậu tố `const`, nhưng bên trong thân hàm anh lại tăng một biến thành viên đếm số lần gọi `++readCount_;`. Trình biên dịch C++20 sẽ phản ứng thế nào? Và nếu anh bỏ chữ `const` ở đuôi đi để code biên dịch được, hậu quả gì sẽ xảy ra ở hàm `PrintVitalHud(const BioHealth& entity)`?
>
> <details>
> <summary>💡 Bấm để đối chiếu đáp án</summary>
>
> 1. Khi giữ chữ `const` ở đuôi mà viết `++readCount_;` bên trong: **Trình biên dịch báo lỗi ngay lập tức** (`increment of member 'BioHealth::readCount_' in read-only object`), vì trong `method const`, toàn bộ các biến thành viên thông thường của `object` đều bị khóa chỉ đọc.
> 2. Nếu anh xóa chữ `const` ở đuôi hàm đi: bản thân lớp `BioHealth` biên dịch được, nhưng **mọi hàm bên ngoài nhận `const BioHealth&` (như `PrintVitalHud`) sẽ đồng loạt gãy biên dịch** không gọi được hàm đọc máu nữa! Giải pháp chuẩn là giữ hàm truy vấn `CurrentHp() const` hoàn toàn thuần khiết (`pure query`), không nhét tác dụng phụ sửa trạng thái vào hàm đọc!
> </details>

---

# CHẶNG 4 — PHẦN IV. SO SÁNH `struct` VS `class` THEO MỤC ĐÍCH THIẾT KẾ & TÁCH RA `.h` / `.cpp`

### 13. Sự Thật Kỹ Thuật Của C++ vs Chuẩn Kiến Trúc *C++ Core Guidelines C.2*

Nếu ai đó hỏi trong buổi phỏng vấn C++: *"Về mặt kỹ thuật ngôn ngữ C++, từ khóa `struct` và từ khóa `class` khác nhau ở điểm nào?"*, câu trả lời chính xác khiến nhiều người giật mình là:

> **Về mặt trình biên dịch C++ thuần túy, `struct` và `class` CHỈ KHÁC NHAU DUY NHẤT Ở QUYỀN TRUY CẬP MẶC ĐỊNH!**
> - Trong **`struct`**, nếu anh chưa viết nhãn nào, các thành viên mặc định là **`public`** (và kế thừa mặc định là `public` — sẽ học ở Bài 031).
> - Trong **`class`**, nếu anh chưa viết nhãn nào, các thành viên mặc định là **`private`** (và kế thừa mặc định là `private`).
> *(Ngoài điểm đó ra, C++ cho phép viết `method` vào `struct` hay viết `public:` vào `class` với sức mạnh kỹ thuật giống hệt nhau 100%!)*

**Thế thì tại sao C++ lại giữ cả hai từ khóa, và trong dự án *Prototype of Devourer* chúng ta quyết định khi nào dùng `struct`, khi nào dùng `class`?**
Theo quy tắc kinh điển **`C.2` của C++ Core Guidelines** (*do Bjarne Stroustrup & Herb Sutter biên soạn*), chúng ta dùng hai từ khóa này như **tín hiệu truyền đạt ý đồ thiết kế ngay từ chữ đầu tiên** cho mọi lập trình viên (và AI) đọc code:

- **Dùng `struct` khi các thành viên dữ liệu CÓ THỂ THAY ĐỔI ĐỘC LẬP với nhau mà không làm vỡ bất biến nào (*Passive Data Bundle / Report / Coordinate*):**
  - Ví dụ 1 — Tọa độ 2D trên bản đồ: `struct GridPos { int x{0}; int y{0}; };`. Anh đổi `pos.x = 15;` hay `pos.y = -4;` độc lập hoàn toàn, không có luật nào bắt `x` phải nhỏ hơn `y` cả — bọc `GetX()`/`SetX()` ở đây chỉ tổ rườm rà vô ích!
  - Ví dụ 2 — Gói biên bản kết quả trả về từ một hành động: `struct DamageReport { bool accepted{false}; int shieldAbsorbed{0}; int hpLost{0}; bool becameFatal{false}; };`. Đây chỉ là tờ phiếu thông báo kết quả gửi trả cho người gọi đọc (`const DamageReport hit{...}`), không phải thực thể sống cần canh gác lâu dài.
- **Dùng `class` ngay khi tồn tại ÍT NHẤT MỘT BẤT BIẾN (*Invariant*) ràng buộc các biến thành viên với nhau:**
  - Ví dụ 1 — Sinh mệnh `class BioHealth`: `currentHp_` bị kẹp giữa `[0, maxHp_]`, `maxHp_ >= 1`, `bioShield_` bị kẹp giữa `[0, maxShield_]`. Nếu để lộ `public`, ai sửa `maxHp_` xuống thấp hơn `currentHp_` là vỡ bất biến ngay!
  - Ví dụ 2 — Túi khoang vận chuyển `DuplioCargoPod` (khi nâng cấp lên hướng đối tượng ở **Bài 027**): tổng khối lượng các món trong `std::vector` không bao giờ được vượt `maxCapacityGrams_`, và không được có 2 ô trùng `itemId`!

| Tiêu chí đối chiếu | Khi chọn `struct` (Gói dữ liệu thụ động) | Khi chọn `class` (Thực thể bảo vệ bất biến) |
| :--- | :--- | :--- |
| **Quyền mặc định trong C++** | `public` | `private` |
| **Có Bất biến (*Invariant*) ràng buộc giữa các trường không?** | **Không** — mỗi trường tự do nhận giá trị của riêng nó. | **Có** — sửa bừa 1 trường sẽ làm sai luật của cả đối tượng. |
| **Cách truy cập dữ liệu từ bên ngoài** | Đọc/ghi trực tiếp qua dấu chấm (`pos.x`, `report.hpLost`). | Dữ liệu khóa kín trong `private:`; bên ngoài giao tiếp 100% qua `public methods`. |
| **Cách khởi tạo gộp `{a, b, c}`** | Cho phép khởi tạo gộp trực tiếp `DamageReport{true, 25, 65, false}`. | Cấm khởi tạo gộp vượt rào vào `private`; phải qua hàm kiểm định (hoặc Constructor ở Bài 026). |
| **Quy ước tên biến thành viên** | Không có gạch dưới đuôi (`hpLost`, `shieldAbsorbed`). | Có gạch dưới đuôi (`currentHp_`, `maxHp_`, `bioShield_`). |
| **Ví dụ điển hình trong *Prototype of Devourer*** | `Vector2D`, `DamageReport`, `LootDropEntry`, `TestSummary`. | `BioHealth`, `MyceliumNodeCore`, `CargoInventory`, `HeadlightScanner`. |

---

### 14. Chia Một `class` Ra Hai Tệp `bio_health.h` Và `bio_health.cpp` (Nối Mạch Bài 022)

Trong dự án nhiều file (**Bài 022**), chúng ta không nhét toàn bộ thân các `method` dài dòng vào file header `.h` (vì sẽ làm lộ chi tiết cài đặt và kéo dài thời gian biên dịch lại toàn dự án mỗi khi sửa 1 dòng logic). Thay vào đó, một `class` chuẩn mực được tách làm đôi rất gọn gàng:

#### 1. Tệp Header (`bio_health.h`) — Bản hợp đồng giao diện
Chứa định nghĩa khung `class BioHealth`: khai báo chữ ký các phương thức ở vùng `public:` và khai báo danh sách các biến thành viên (kèm giá trị khởi tạo mặc định `{}`) ở vùng `private:`:

```cpp
// bio_health.h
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
    DamageReport ApplyDamage(int rawDamage);
    int CurrentHp() const;
    bool IsAlive() const;
    // ... các khai báo method khác ...

private:
    void AssertInvariant() const;

    std::string ownerTag_{"Unassigned-Entity"};
    int maxHp_{100};
    int currentHp_{100};
    int maxShield_{0};
    int bioShield_{0};
}; // <--- Bắt buộc có dấu ';' khép class!
```

*(Câu hỏi tinh tế nhiều anh em hay thắc mắc: **"Ủa Trang ơi, biến `private` người ngoài không được dùng, sao vẫn phải khai báo danh sách biến `private` nằm lộ mặt trong file `bio_health.h` mà không giấu nốt sang `.cpp`?"** — Lý do nằm ở kiến trúc bộ nhớ Stack của C++: khi `main.cpp` viết `BioHealth duplioScout{};`, trình biên dịch đang dịch `main.cpp` bắt buộc phải biết chính xác `sizeof(BioHealth)` nặng bao nhiêu byte (`48 bytes`) để chừa sẵn đúng ngần ấy chỗ trên Stack! Nhìn danh sách biến `private` trong `.h`, trình biên dịch tính được `48 bytes`, đồng thời vẫn cấm tiệt `main.cpp` chạm tay vào các biến đó!)*

#### 2. Tệp Source (`bio_health.cpp`) — Xưởng cài đặt chi tiết với toán tử phạm vi `BioHealth::`
Sang tệp `bio_health.cpp`, khi viết phần thân cho từng phương thức, chúng ta phải gắn tiền tố **`BioHealth::`** (*scope resolution operator* — toán tử phân giải phạm vi lớp) ngay trước tên hàm để báo cho trình biên dịch biết: *"Đây là `method` thuộc về `class BioHealth`, được cấp thẻ bài truy cập hợp pháp vào vùng `private` của `BioHealth`, chứ không phải một hàm tự do trôi nổi bên ngoài!"*

```cpp
// bio_health.cpp
#include "bio_health.h"

// Lưu ý vị trí của BioHealth:: nằm SAU kiểu trả về và TRƯỚC tên method:
DamageReport BioHealth::ApplyDamage(int rawDamage) {
    // Vì có BioHealth:: nên hàm này nhìn thấy trực tiếp bioShield_, currentHp_, IsAlive()!
    if (rawDamage <= 0 || !IsAlive()) {
        return DamageReport{false, 0, 0, false};
    }
    // ...
}

// Với method const: chữ const ở đuôi PHẢI KHỚP Y HỆT giữa .h và .cpp!
int BioHealth::CurrentHp() const {
    return currentHp_;
}
```

---

### 15. Đóng Chốt Bất Biến Kép Với Phương Thức Nội Bộ `private: void AssertInvariant() const`

Ở **Bài 023**, chúng ta đã học cách dùng `assert(...)` trong `<cassert>` để gác cổng các bất biến lập trình nội bộ (bật ở bản **Debug** để bắt sống lỗi logic ngay tại hiện trường, và tự động biến mất `0` chi phí ở bản **Release `-DNDEBUG`**).

Khi bước sang `class`, kỹ thuật này đạt tới độ hoàn mỹ: ta đặt hàm `void AssertInvariant() const` ngay trong vùng **`private:`** của `BioHealth` và gọi nó ở điểm kết thúc của **mọi phương thức biến đổi trạng thái** (`ConfigurePool`, `ApplyDamage`, `RegenerateOnMycelium`, `RechargeBioShield`):

```cpp
void BioHealth::AssertInvariant() const {
    assert(!ownerTag_.empty() && "Invariant broken: ownerTag_ empty");
    assert(maxHp_ >= 1 && "Invariant broken: maxHp_ < 1");
    assert(currentHp_ >= 0 && currentHp_ <= maxHp_ && "Invariant broken: currentHp_ out of range");
    assert(maxShield_ >= 0 && "Invariant broken: maxShield_ < 0");
    assert(bioShield_ >= 0 && bioShield_ <= maxShield_ && "Invariant broken: bioShield_ out of range");
}
```

Nhờ cấu trúc **Phòng thủ hai lớp** này:
1. **Lớp cổng ngoài (`if` ở đầu hàm `public`):** Nhẹ nhàng từ chối hoặc kẹp biên mọi đầu vào xấu từ thế giới bên ngoài mà không bao giờ làm sập game.
2. **Lớp kiểm toán trong (`AssertInvariant()` ở cuối hàm):** Canh chừng chính lỗi viết công thức của lập trình viên bên trong `bio_health.cpp`! Nếu sau này ai đó sửa công thức giáp mà lỡ tay tính sai làm `bioShield_` tụt xuống `-1`, bản Debug sẽ nổ còi báo động chỉ thẳng vào đúng hàm vừa phá vỡ bất biến!
3. Hơn nữa, vì `AssertInvariant()` chỉ đọc thẳng các biến thành viên (`ownerTag_`, `maxHp_`, ...) chứ không tạo thêm biến cục bộ phụ nào, khi biên dịch bản **Release (`-O2 -DNDEBUG`)** toàn bộ thân hàm hóa thành hàm rỗng được trình biên dịch tối ưu triệt tiêu (`inline` thành `0` lệnh máy) mà không hề gây cảnh báo `-Wunused-variable`!

---

### 16. Bốn Bẫy Lỗi Biên Dịch Kinh Điển Khi Mới Viết `class` Đa File

Khi tự tay gõ hoặc kiểm tra code `class` trên Visual Studio / GCC, anh hãy để ý 4 bẫy cú pháp rất hay gặp sau đây:

| STT | Hiện tượng lỗi biên dịch | Thủ phạm thực sự | Cách khắc phục triệt để |
| :---: | :--- | :--- | :--- |
| **1** | Báo lỗi kỳ quặc ở ngay dòng đầu tiên của file `.cpp` (hoặc hàm ngay bên dưới `class`) kiểu như `expected ';' after class definition` hoặc `multiple types in one declaration`. | Quên dấu chấm phẩy **`;`** sau dấu ngoặc nhọn đóng `};` của `class BioHealth` trong file `.h`! | Luôn gõ cặp khung `class TenLop { ... };` có sẵn dấu `;` ngay từ giây đầu tiên (giống hệt `struct` và `enum class`). |
| **2** | Trong `bio_health.cpp`, trình biên dịch báo `'currentHp_' was not declared in this scope` dù đã `#include "bio_health.h"`. | Quên viết tiền tố **`BioHealth::`** trước tên hàm trong `.cpp` (`int CurrentHp() const` thay vì `int BioHealth::CurrentHp() const`), khiến C++ tưởng đó là hàm tự do ngoài lớp! | Mọi định nghĩa phương thức trong `.cpp` đều phải mang họ lớp `TenLop::TenPhuongThuc(...)`. |
| **3** | Báo lỗi `no declaration matches 'int BioHealth::CurrentHp()'` trong `.cpp`. | **Lệch chữ `const` ở đuôi** giữa `.h` và `.cpp` (trong `.h` viết `int CurrentHp() const;` nhưng sang `.cpp` quên gõ `const` hoặc ngược lại). Với C++, có `const` và không `const` là 2 chữ ký hàm hoàn toàn khác nhau! | Copy chính xác dòng chữ ký từ `.h` sang `.cpp`, thêm `BioHealth::` và giữ nguyên chữ `const` ở đuôi. |
| **4** | Gọi `ConfigurePool(...)` truyền `maxHp = 80` thành công, không báo lỗi gì, nhưng in ra `MaxHp()` vẫn thấy `100` như cũ! | Đặt tên biến thành viên không có dấu `_` trùng với tên tham số rồi viết nhầm `maxHp = maxHp;` (tự gán tham số cho chính nó!). | Giữ nghiêm quy ước đặt hậu tố `_` cho mọi biến `private` (`maxHp_ = maxHp;`) và bật cờ cảnh báo `-Wall -Wextra` / `/W4`. |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> Trong dự án *Prototype of Devourer*, anh cần tạo hai kiểu dữ liệu mới:
> 1. `HeadlightScanHit`: chỉ dùng để hàm quét đèn pha của `Invader` gói 3 thông số kết quả trả về một lượt (`bool detected`, `int distanceSquared`, `int lightIntensity`).
> 2. `TheitiCatalystTank`: bình chứa tinh thể đột biến ở hạch rễ chính, có luật `0 <= storedShards <= tankLimit`, mỗi lần ấp `Duplio` đột biến phải tiêu hao đúng `cost` mảnh (nếu thiếu mảnh thì không được trừ âm).
> Anh sẽ chọn `struct` hay `class` cho từng kiểu và vì sao?
>
> <details>
> <summary>💡 Bấm để đối chiếu đáp án</summary>
>
> 1. **`HeadlightScanHit` → Chọn `struct`:** Đây là gói kết quả báo cáo thụ động (*return bundle*), 3 trường không cần canh giữ vòng đời phức tạp, người gọi nhận về chỉ đọc trực tiếp `hit.detected`, `hit.distanceSquared` rất gọn sáng.
> 2. **`TheitiCatalystTank` → Chọn `class`:** Tồn tại **bất biến sống còn** (`0 <= storedShards_ <= tankLimit_` và giao dịch trừ mảnh nguyên tử khi ấp đột biến). Phải khóa `storedShards_` và `tankLimit_` vào `private:` và chỉ cho phép nạp/tiêu hao qua các `method` kiểm biên!
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB: 2 CHƯƠNG TRÌNH CHUẨN C++20 ĐÃ KIỂM CHỨNG THỰC TẾ

> Toàn bộ mã nguồn dưới đây đã được biên dịch kiểm chứng thực tế bằng `g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror` ở **cả hai chế độ Debug (`-g`) và Release (`-O2 -DNDEBUG`)** đạt **`0` lỗi, `0` cảnh báo**.

---

### 17. Lab 01 (File Đơn Tự Chạy): Kiểm Chứng `sizeof` & Mô Phỏng Giao Tranh Đêm *Duplio vs Invader*

Chương trình đầu tiên gom gọn trong 1 tệp `poa25_lab1_duel.cpp` để anh có thể dán chạy ngay lập tức trên Visual Studio hoặc terminal, tận mắt chứng kiến:
1. Phép đo `sizeof(RawHealthDataOnly)` (`0` hàm) đối đầu với `sizeof(BioHealth)` (`13` hàm) trả về cùng con số **`48 bytes`**.
2. Ba `object` độc lập (`duplioScout`, `invaderSentry`, `myceliumRoot`) hoạt động tách biệt hoàn toàn trên RAM, chặn đứng mọi đòn sát thương âm, kẹp trần hồi máu, kẹp đáy tử trận `0 HP` và từ chối hồi sinh xác chết!

```cpp
// File: poa25_lab1_duel.cpp
#include <cassert>
#include <iostream>
#include <string>

// Gói dữ liệu thụ động (0 phương thức) -> dùng để đối chứng sizeof với class
struct RawHealthDataOnly {
    std::string ownerTag{"Raw"};
    int maxHp{100};
    int currentHp{100};
    int maxShield{0};
    int bioShield{0};
};

// Biên bản kết quả một đòn sát thương -> dùng struct vì là gói báo cáo thụ động
struct DamageReport {
    bool accepted{false};
    int shieldAbsorbed{0};
    int hpLost{0};
    bool becameFatal{false};
};

// Thực thể có Bất biến sinh học cần bảo vệ nghiêm ngặt -> dùng class
class BioHealth {
public:
    bool ConfigurePool(
        const std::string& ownerTag,
        int maxHp,
        int initialHp,
        int maxShield,
        int initialShield) {
        if (ownerTag.empty() || maxHp < 1) {
            return false;
        }
        if (initialHp < 1 || initialHp > maxHp) {
            return false;
        }
        if (maxShield < 0 || initialShield < 0 || initialShield > maxShield) {
            return false;
        }

        ownerTag_ = ownerTag;
        maxHp_ = maxHp;
        currentHp_ = initialHp;
        maxShield_ = maxShield;
        bioShield_ = initialShield;

        AssertInvariant();
        return true;
    }

    DamageReport ApplyDamage(int rawDamage) {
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

    int RegenerateOnMycelium(int healAmount) {
        if (healAmount <= 0 || !IsAlive()) {
            return 0;
        }

        const int missing{maxHp_ - currentHp_};
        const int actualHealed{(healAmount < missing) ? healAmount : missing};
        currentHp_ += actualHealed;

        AssertInvariant();
        return actualHealed;
    }

    int RechargeBioShield(int shieldAmount) {
        if (shieldAmount <= 0 || !IsAlive() || maxShield_ == 0) {
            return 0;
        }

        const int missingShield{maxShield_ - bioShield_};
        const int actualRecharged{
            (shieldAmount < missingShield) ? shieldAmount : missingShield};
        bioShield_ += actualRecharged;

        AssertInvariant();
        return actualRecharged;
    }

    const std::string& OwnerTag() const { return ownerTag_; }
    int CurrentHp() const { return currentHp_; }
    int MaxHp() const { return maxHp_; }
    int MissingHp() const { return maxHp_ - currentHp_; }
    int BioShield() const { return bioShield_; }
    int MaxShield() const { return maxShield_; }
    bool IsAlive() const { return currentHp_ > 0; }
    bool IsCritical() const { return IsAlive() && (currentHp_ * 4 <= maxHp_); }

private:
    void AssertInvariant() const {
        assert(!ownerTag_.empty() && "OwnerTag must not be empty");
        assert(maxHp_ >= 1 && "MaxHp must be >= 1");
        assert(currentHp_ >= 0 && currentHp_ <= maxHp_ && "CurrentHp out of [0, MaxHp]");
        assert(maxShield_ >= 0 && "MaxShield must be >= 0");
        assert(bioShield_ >= 0 && bioShield_ <= maxShield_ && "BioShield out of [0, MaxShield]");
    }

    std::string ownerTag_{"Unassigned-Entity"};
    int maxHp_{100};
    int currentHp_{100};
    int maxShield_{0};
    int bioShield_{0};
};

// Hàm HUD nhận qua const BioHealth& -> CHỈ gọi được các method có hậu tố const!
void PrintVitalHud(const BioHealth& entity) {
    std::cout << "  [" << entity.OwnerTag() << "] "
              << "HP: " << entity.CurrentHp() << "/" << entity.MaxHp()
              << " | Shield: " << entity.BioShield() << "/" << entity.MaxShield()
              << " | State: ";
    if (!entity.IsAlive()) {
        std::cout << "FALLEN (Tu tran)\n";
    } else if (entity.IsCritical()) {
        std::cout << "CRITICAL (Nguy kich <= 25%)\n";
    } else {
        std::cout << "ACTIVE (On dinh)\n";
    }
}

int main() {
    std::cout << "=== 1. KIEM CHUNG DUNG LUONG BO NHO (SIZEOF) ===\n";
    std::cout << "  sizeof(RawHealthDataOnly) [0 method]   = "
              << sizeof(RawHealthDataOnly) << " bytes\n";
    std::cout << "  sizeof(BioHealth)         [13 methods] = "
              << sizeof(BioHealth) << " bytes\n\n";

    // Tạo 3 object độc lập hoàn toàn từ cùng 1 bản thiết kế class BioHealth
    BioHealth duplioScout{};
    BioHealth invaderSentry{};
    BioHealth myceliumRoot{};

    duplioScout.ConfigurePool("Duplio-DUP09", 80, 80, 25, 25);
    invaderSentry.ConfigurePool("Invader-Turret04", 160, 160, 40, 40);
    myceliumRoot.ConfigurePool("MyceliumNode-Alpha", 300, 270, 50, 50);

    std::cout << "=== 2. TRANG THAI KHOI DAU CUA 3 OBJECT DOC LAP ===\n";
    PrintVitalHud(duplioScout);
    PrintVitalHud(invaderSentry);
    PrintVitalHud(myceliumRoot);

    std::cout << "\n=== 3. DIEN BIEN GIAO TRANH DEM & KIEM BIEN ===\n";

    // Nhịp 1: Đèn pha Invader khóa mục tiêu, bắn chùm đạn 90 sát thương vào Duplio
    const DamageReport hit1{duplioScout.ApplyDamage(90)};
    std::cout << "-> Nhip 1: Invader ban 90 dmg vao DUP09 | Shield hut="
              << hit1.shieldAbsorbed << ", HP mat=" << hit1.hpLost
              << ", Fatal=" << (hit1.becameFatal ? "YES" : "NO") << "\n";
    PrintVitalHud(duplioScout);
    PrintVitalHud(invaderSentry); // Kiểm chứng Invader không hề bị đổi 1 bit nào!

    // Nhịp 2: Thử truyền sát thương lỗi âm (-50) xem có bị hack hồi máu ngược không
    const DamageReport badHit{duplioScout.ApplyDamage(-50)};
    std::cout << "-> Nhip 2: Thu truyen sat thuong am (-50) | Accepted="
              << (badHit.accepted ? "YES" : "NO (Bi chan an toan)") << "\n";

    // Nhịp 3: Duplio lùi vào vùng phủ MyceliumNode hồi 200 HP (kiểm chứng kẹp trần 80)
    const int healed{duplioScout.RegenerateOnMycelium(200)};
    const int recharged{duplioScout.RechargeBioShield(15)};
    std::cout << "-> Nhip 3: DUP09 bam re Mycelium hoi 200 HP & nap 15 Shield | "
              << "Thuc hoi=" << healed << " HP, Thuc nap=" << recharged << " Shield\n";
    PrintVitalHud(duplioScout);

    // Nhịp 4: Pháo hạng nặng Invader bắn 250 dmg hạ gục Duplio (kiểm chứng kẹp đáy 0)
    const DamageReport fatalHit{duplioScout.ApplyDamage(250)};
    std::cout << "-> Nhip 4: Phao Invader ban 250 dmg | Shield hut="
              << fatalHit.shieldAbsorbed << ", HP mat=" << fatalHit.hpLost
              << ", Fatal=" << (fatalHit.becameFatal ? "YES" : "NO") << "\n";
    PrintVitalHud(duplioScout);

    // Nhịp 5: Xung MyceliumNode quét qua xác DUP09 (kiểm chứng cấm hồi sinh xác chết)
    const int corpseHeal{duplioScout.RegenerateOnMycelium(50)};
    std::cout << "-> Nhip 5: Thu hoi 50 HP len xac DUP09 da tu tran | Thuc hoi="
              << corpseHeal << " HP (Bao toan luat sinh tu)\n";
    PrintVitalHud(duplioScout);

    return 0;
}
```

---

### 18. Kết Quả Chạy Thực Tế Của Lab 01

```text
=== 1. KIEM CHUNG DUNG LUONG BO NHO (SIZEOF) ===
  sizeof(RawHealthDataOnly) [0 method]   = 48 bytes
  sizeof(BioHealth)         [13 methods] = 48 bytes

=== 2. TRANG THAI KHOI DAU CUA 3 OBJECT DOC LAP ===
  [Duplio-DUP09] HP: 80/80 | Shield: 25/25 | State: ACTIVE (On dinh)
  [Invader-Turret04] HP: 160/160 | Shield: 40/40 | State: ACTIVE (On dinh)
  [MyceliumNode-Alpha] HP: 270/300 | Shield: 50/50 | State: ACTIVE (On dinh)

=== 3. DIEN BIEN GIAO TRANH DEM & KIEM BIEN ===
-> Nhip 1: Invader ban 90 dmg vao DUP09 | Shield hut=25, HP mat=65, Fatal=NO
  [Duplio-DUP09] HP: 15/80 | Shield: 0/25 | State: CRITICAL (Nguy kich <= 25%)
  [Invader-Turret04] HP: 160/160 | Shield: 40/40 | State: ACTIVE (On dinh)
-> Nhip 2: Thu truyen sat thuong am (-50) | Accepted=NO (Bi chan an toan)
-> Nhip 3: DUP09 bam re Mycelium hoi 200 HP & nap 15 Shield | Thuc hoi=65 HP, Thuc nap=15 Shield
  [Duplio-DUP09] HP: 80/80 | Shield: 15/25 | State: ACTIVE (On dinh)
-> Nhip 4: Phao Invader ban 250 dmg | Shield hut=15, HP mat=80, Fatal=YES
  [Duplio-DUP09] HP: 0/80 | Shield: 0/25 | State: FALLEN (Tu tran)
-> Nhip 5: Thu hoi 50 HP len xac DUP09 da tu tran | Thuc hoi=0 HP (Bao toan luat sinh tu)
  [Duplio-DUP09] HP: 0/80 | Shield: 0/25 | State: FALLEN (Tu tran)
```

*(Lưu ý nhỏ theo từng trình biên dịch: Trên GCC Linux 64-bit, `sizeof(std::string)` là `32` bytes nên tổng `sizeof` cả hai đều là `48` bytes; trên Visual Studio Windows 64-bit chế độ Release, `sizeof(std::string)` cũng là `32` bytes (`48` bytes tổng), còn chế độ Debug MSVC có thêm iterator debug nên `std::string` là `40` bytes (`56` bytes tổng) — nhưng ở bất kỳ nền tảng nào, con số `sizeof` của `RawHealthDataOnly` và `BioHealth` **luôn bằng nhau tuyệt đối tới từng byte**!)*

---

### 19. Lab 02 (Kiến Trúc Đa File `.h` / `.cpp`): Bộ Kiểm Thử Bất Biến 14 Ca Thử Tự Động

Bây giờ chúng ta nâng cấp `BioHealth` lên cấu trúc dự án đa file thực thụ kết hợp toàn bộ kỹ năng của **Bài 021 + Bài 022 + Bài 023 + Bài 025**: tách riêng `bio_health.h`, `bio_health.cpp` và viết bộ chạy nghiệm thu tự động `health_test_suite.cpp` kiểm tra **14 ca thường & ca biên**!

#### Tệp 1/3: `bio_health.h`
```cpp
#pragma once

#include <string>

// Gói kết quả đòn đánh (Dữ liệu báo cáo thụ động -> dùng struct)
struct DamageReport {
    bool accepted{false};
    int shieldAbsorbed{0};
    int hpLost{0};
    bool becameFatal{false};
};

// Thực thể quản lý sinh mệnh & màng nhầy sinh học (Có bất biến ràng buộc -> dùng class)
class BioHealth {
public:
    // --- Các phương thức biến đổi trạng thái (Mutator / Command Methods) ---
    bool ConfigurePool(
        const std::string& ownerTag,
        int maxHp,
        int initialHp,
        int maxShield,
        int initialShield);

    DamageReport ApplyDamage(int rawDamage);
    int RegenerateOnMycelium(int healAmount);
    int RechargeBioShield(int shieldAmount);

    // --- Các phương thức truy vấn chỉ đọc (Query / const Methods) ---
    const std::string& OwnerTag() const;
    int CurrentHp() const;
    int MaxHp() const;
    int MissingHp() const;
    int BioShield() const;
    int MaxShield() const;
    bool IsAlive() const;
    bool IsCritical() const;

private:
    void AssertInvariant() const;

    std::string ownerTag_{"Unassigned-Entity"};
    int maxHp_{100};
    int currentHp_{100};
    int maxShield_{0};
    int bioShield_{0};
};
```

#### Tệp 2/3: `bio_health.cpp`
```cpp
#include "bio_health.h"

#include <cassert>

bool BioHealth::ConfigurePool(
    const std::string& ownerTag,
    int maxHp,
    int initialHp,
    int maxShield,
    int initialShield) {
    if (ownerTag.empty() || maxHp < 1) {
        return false;
    }
    if (initialHp < 1 || initialHp > maxHp) {
        return false;
    }
    if (maxShield < 0 || initialShield < 0 || initialShield > maxShield) {
        return false;
    }

    ownerTag_ = ownerTag;
    maxHp_ = maxHp;
    currentHp_ = initialHp;
    maxShield_ = maxShield;
    bioShield_ = initialShield;

    AssertInvariant();
    return true;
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

int BioHealth::RechargeBioShield(int shieldAmount) {
    if (shieldAmount <= 0 || !IsAlive() || maxShield_ == 0) {
        return 0;
    }

    const int missingShield{maxShield_ - bioShield_};
    const int actualRecharged{
        (shieldAmount < missingShield) ? shieldAmount : missingShield};
    bioShield_ += actualRecharged;

    AssertInvariant();
    return actualRecharged;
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

int BioHealth::MissingHp() const {
    return maxHp_ - currentHp_;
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

bool BioHealth::IsCritical() const {
    return IsAlive() && (currentHp_ * 4 <= maxHp_);
}

void BioHealth::AssertInvariant() const {
    assert(!ownerTag_.empty() && "Invariant broken: ownerTag_ empty");
    assert(maxHp_ >= 1 && "Invariant broken: maxHp_ < 1");
    assert(currentHp_ >= 0 && currentHp_ <= maxHp_ && "Invariant broken: currentHp_ out of range");
    assert(maxShield_ >= 0 && "Invariant broken: maxShield_ < 0");
    assert(bioShield_ >= 0 && bioShield_ <= maxShield_ && "Invariant broken: bioShield_ out of range");
}
```

#### Tệp 3/3: `health_test_suite.cpp`
```cpp
#include "bio_health.h"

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

// Hàm đọc qua const BioHealth& để kiểm chứng mọi Query Method đều chuẩn const-correctness
bool CheckReadOnlySnapshot(
    const BioHealth& view,
    int expectedHp,
    int expectedMaxHp,
    int expectedShield,
    bool expectedAlive) {
    return (view.CurrentHp() == expectedHp)
        && (view.MaxHp() == expectedMaxHp)
        && (view.MissingHp() == (expectedMaxHp - expectedHp))
        && (view.BioShield() == expectedShield)
        && (view.IsAlive() == expectedAlive);
}

int main() {
    std::cout << "=== BO KIEM THU BAT BIEN CLASS BIOHEALTH (14 CA THU) ===\n";
    TestSummary summary{};

    // TC-01: Object mặc định sinh ra đã hợp lệ 100/100
    BioHealth dupA{};
    VerifyCase(
        summary,
        "TC-01",
        "Khoi tao mac dinh hop le (100/100 HP, 0/0 Shield, Alive=true)",
        CheckReadOnlySnapshot(dupA, 100, 100, 0, true));

    // TC-02: Cấu hình hợp lệ cho Duplio A
    const bool cfgOk{dupA.ConfigurePool("DUP-Alpha", 80, 80, 20, 20)};
    VerifyCase(
        summary,
        "TC-02",
        "ConfigurePool hop le cho DUP-Alpha (80/80 HP, 20/20 Shield)",
        cfgOk && (dupA.OwnerTag() == "DUP-Alpha")
              && CheckReadOnlySnapshot(dupA, 80, 80, 20, true));

    // TC-03: Từ chối nguyên tử khi ConfigurePool nhận dữ liệu ngoài miền
    const bool badCfg1{dupA.ConfigurePool("DUP-Broken", 0, 50, 10, 10)};
    const bool badCfg2{dupA.ConfigurePool("DUP-Broken", 80, 120, 10, 10)};
    const bool badCfg3{dupA.ConfigurePool("DUP-Broken", 80, 80, 10, -5)};
    VerifyCase(
        summary,
        "TC-03",
        "Tu choi nguyen tu ConfigurePool sai mien, giu nguyen DUP-Alpha",
        (!badCfg1) && (!badCfg2) && (!badCfg3)
            && (dupA.OwnerTag() == "DUP-Alpha")
            && CheckReadOnlySnapshot(dupA, 80, 80, 20, true));

    // TC-04: Hai object độc lập không làm nhiễm dữ liệu của nhau
    BioHealth dupB{};
    dupB.ConfigurePool("DUP-Beta", 120, 120, 30, 30);
    dupA.ApplyDamage(15); // Chỉ trừ vào Shield của dupA (20 -> 5)
    VerifyCase(
        summary,
        "TC-04",
        "Hai object doc lap: DUP-Alpha mat 15 Shield, DUP-Beta giu nguyen 120/30",
        CheckReadOnlySnapshot(dupA, 80, 80, 5, true)
            && CheckReadOnlySnapshot(dupB, 120, 120, 30, true));

    // TC-05: Chặn sát thương âm và bằng 0 (ngăn lỗi trừ số âm thành hồi máu ngược)
    const DamageReport negHit{dupA.ApplyDamage(-40)};
    const DamageReport zeroHit{dupA.ApplyDamage(0)};
    VerifyCase(
        summary,
        "TC-05",
        "Chan sat thuong <= 0, khong cho phep bien phep tru thanh hoi mau",
        (!negHit.accepted) && (!zeroHit.accepted)
            && CheckReadOnlySnapshot(dupA, 80, 80, 5, true));

    // TC-06: Sát thương xuyên thủng phần Shield còn lại và lẹm vào HP
    const DamageReport pierceHit{dupA.ApplyDamage(65)}; // Hút nốt 5 Shield, trừ 60 HP (80 -> 20)
    VerifyCase(
        summary,
        "TC-06",
        "Sat thuong 65 hut not 5 Shield va tru 60 HP (con 20/80 -> Critical 25%)",
        pierceHit.accepted && (pierceHit.shieldAbsorbed == 5)
            && (pierceHit.hpLost == 60) && (!pierceHit.becameFatal)
            && dupA.IsCritical()
            && CheckReadOnlySnapshot(dupA, 20, 80, 0, true));

    // TC-07: Chặn hồi máu âm hoặc bằng 0
    const int badHeal1{dupA.RegenerateOnMycelium(-25)};
    const int badHeal2{dupA.RegenerateOnMycelium(0)};
    VerifyCase(
        summary,
        "TC-07",
        "Chan hoi mau <= 0, giu nguyen 20/80 HP",
        (badHeal1 == 0) && (badHeal2 == 0)
            && CheckReadOnlySnapshot(dupA, 20, 80, 0, true));

    // TC-08: Hồi máu vừa phải thoát ngưỡng nguy kịch (> 25%)
    const int midHeal{dupA.RegenerateOnMycelium(15)}; // 20 -> 35/80
    VerifyCase(
        summary,
        "TC-08",
        "Hoi 15 HP tren re Mycelium (20 -> 35/80, thoat trang thai Critical)",
        (midHeal == 15) && (!dupA.IsCritical())
            && CheckReadOnlySnapshot(dupA, 35, 80, 0, true));

    // TC-09: Hồi máu vượt trần phải kẹp cứng tại maxHp_ (không tràn > 80)
    const int capHeal{dupA.RegenerateOnMycelium(500)}; // Chỉ được thực hồi 45 (35 -> 80/80)
    VerifyCase(
        summary,
        "TC-09",
        "Hoi 500 HP kep cung tai tran maxHp=80 (actualHealed = 45)",
        (capHeal == 45) && CheckReadOnlySnapshot(dupA, 80, 80, 0, true));

    // TC-10: Nạp màng nhầy sinh học kẹp cứng tại maxShield_ (không tràn > 20)
    const int badRecharge{dupA.RechargeBioShield(-10)};
    const int capRecharge{dupA.RechargeBioShield(99)};
    VerifyCase(
        summary,
        "TC-10",
        "Nap Shield chan so am va kep cung tai maxShield=20",
        (badRecharge == 0) && (capRecharge == 20)
            && CheckReadOnlySnapshot(dupA, 80, 80, 20, true));

    // TC-11: Thực thể không có trần giáp (maxShield == 0) không thể nạp Shield
    BioHealth unshieldedSpore{};
    unshieldedSpore.ConfigurePool("DUP-Bare", 40, 40, 0, 0);
    const int zeroMaxShieldRecharge{unshieldedSpore.RechargeBioShield(15)};
    VerifyCase(
        summary,
        "TC-11",
        "Ca the maxShield=0 tu choi nap Shield (actualRecharged = 0)",
        (zeroMaxShieldRecharge == 0)
            && CheckReadOnlySnapshot(unshieldedSpore, 40, 40, 0, true));

    // TC-12: Đòn sát thương vượt ngưỡng tử vong kẹp cứng đáy tại 0 HP và bật cờ becameFatal=true
    const DamageReport fatalHit{dupA.ApplyDamage(300)}; // Hút 20 Shield, mất 80 HP -> 0/80
    VerifyCase(
        summary,
        "TC-12",
        "Don chi mang 300 dmg kep cung currentHp=0 (khong am) va becameFatal=true",
        fatalHit.accepted && (fatalHit.shieldAbsorbed == 20)
            && (fatalHit.hpLost == 80) && fatalHit.becameFatal
            && (!dupA.IsCritical())
            && CheckReadOnlySnapshot(dupA, 0, 80, 0, false));

    // TC-13: Đánh bồi thêm vào xác chết không kích hoạt becameFatal lần thứ hai
    const DamageReport overkillHit{dupA.ApplyDamage(50)};
    VerifyCase(
        summary,
        "TC-13",
        "Ban boi vao xac chet (0 HP) bi tu choi va becameFatal=false",
        (!overkillHit.accepted) && (!overkillHit.becameFatal)
            && CheckReadOnlySnapshot(dupA, 0, 80, 0, false));

    // TC-14: Cấm hồi sinh xác chết bằng hàm hồi máu / nạp giáp thông thường
    const int deadHeal{dupA.RegenerateOnMycelium(40)};
    const int deadShield{dupA.RechargeBioShield(10)};
    VerifyCase(
        summary,
        "TC-14",
        "Cam hoi mau va nap Shield tren ca the da tu tran (0 HP)",
        (deadHeal == 0) && (deadShield == 0)
            && CheckReadOnlySnapshot(dupA, 0, 80, 0, false));

    std::cout << "--------------------------------------------------------\n";
    std::cout << "TONG KET: " << summary.passed << "/14 PASS | "
              << summary.failed << " FAIL\n";

    return (summary.failed == 0) ? 0 : 1;
}
```

---

### 20. Lệnh Biên Dịch Đa File (Debug & Release) Và Kết Quả Nghiệm Thu `14/14 PASS`

```bash
# 1. Biên dịch tách rời từng đơn vị dịch (.o) ở chế độ Debug (-g, bật assert):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -c bio_health.cpp -o bio_health_dbg.o
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -c health_test_suite.cpp -o test_dbg.o
g++ bio_health_dbg.o test_dbg.o -o lab2_dbg && ./lab2_dbg

# 2. Biên dịch kiểm chứng ở chế độ Release (-O2 -DNDEBUG, tắt assert):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 -DNDEBUG -c bio_health.cpp -o bio_health_rel.o
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 -DNDEBUG -c health_test_suite.cpp -o test_rel.o
g++ bio_health_rel.o test_rel.o -o lab2_rel && ./lab2_rel
```

Kết quả đầu ra đồng nhất `100%` trên cả hai bản dựng Debug và Release:

```text
=== BO KIEM THU BAT BIEN CLASS BIOHEALTH (14 CA THU) ===
  [PASS] TC-01: Khoi tao mac dinh hop le (100/100 HP, 0/0 Shield, Alive=true)
  [PASS] TC-02: ConfigurePool hop le cho DUP-Alpha (80/80 HP, 20/20 Shield)
  [PASS] TC-03: Tu choi nguyen tu ConfigurePool sai mien, giu nguyen DUP-Alpha
  [PASS] TC-04: Hai object doc lap: DUP-Alpha mat 15 Shield, DUP-Beta giu nguyen 120/30
  [PASS] TC-05: Chan sat thuong <= 0, khong cho phep bien phep tru thanh hoi mau
  [PASS] TC-06: Sat thuong 65 hut not 5 Shield va tru 60 HP (con 20/80 -> Critical 25%)
  [PASS] TC-07: Chan hoi mau <= 0, giu nguyen 20/80 HP
  [PASS] TC-08: Hoi 15 HP tren re Mycelium (20 -> 35/80, thoat trang thai Critical)
  [PASS] TC-09: Hoi 500 HP kep cung tai tran maxHp=80 (actualHealed = 45)
  [PASS] TC-10: Nap Shield chan so am va kep cung tai maxShield=20
  [PASS] TC-11: Ca the maxShield=0 tu choi nap Shield (actualRecharged = 0)
  [PASS] TC-12: Don chi mang 300 dmg kep cung currentHp=0 (khong am) va becameFatal=true
  [PASS] TC-13: Ban boi vao xac chet (0 HP) bi tu choi va becameFatal=false
  [PASS] TC-14: Cam hoi mau va nap Shield tren ca the da tu tran (0 HP)
--------------------------------------------------------
TONG KET: 14/14 PASS | 0 FAIL
```

---

# CHẶNG 6 — PHẦN VI & VII. PHỐI HỢP AI, BÀI TẬP THỰC CHIẾN & CHECKLIST TỰ KIỂM

### 21. Quy Trình Phối Hợp Cùng AI Ở Bài 025: Giao AI Chuyển Luật Rời Rạc Thành `class` Chuẩn

Khi anh nhờ AI (ChatGPT, Claude, Gemini, Copilot...) chuyển một cụm biến/hàm thủ tục sang `class`, nếu anh chỉ ra lệnh chung chung kiểu *"Hãy viết class Health quản lý máu cho tôi"*, AI rất hay lấy thói quen cũ sinh ra hàng loạt hàm `SetHp(int)`, `SetMaxHp(int)`, `SetIsAlive(bool)` làm rỗng ruột tính đóng gói!

Để làm chủ AI như một kỹ sư trưởng (*Tech Lead*), anh hãy áp dụng **Khung Prompt 4 Ràng Buộc Bất Biến** sau đây:

1. **Khai báo rõ Bất biến lớp (*Class Invariants*):** Liệt kê rõ miền hợp lệ của mọi biến `private` (ví dụ: `maxHp_ >= 1`, `0 <= currentHp_ <= maxHp_`, không lưu biến thừa `isAlive_`).
2. **Cấm Raw Setters — Chỉ định rõ các Phương thức Hành vi (*Domain Mutators*):** Nêu đích danh các sự kiện hợp pháp được phép đổi dữ liệu và cách xử lý khi gặp đầu vào ngoài biên (từ chối nguyên tử `return false` hay kẹp biên *clamp* tại `0` và `maxHp_`).
3. **Bắt buộc `const-correctness` toàn diện:** Yêu cầu mọi hàm truy vấn chỉ đọc phải có hậu tố `const`, không trả về tham chiếu không-`const` tới biến `private`, và kiểm chứng bằng một hàm đọc qua `const TenLop&`.
4. **Giới hạn phạm vi công cụ C++20:** Yêu cầu tách `.h` / `.cpp`, khởi tạo mặc định bằng `{}`, gắn `AssertInvariant() const` trong `private`, chưa trộn `new`/`delete` hay Macro Unreal Engine.

**Checklist 4 câu hỏi anh tự nghiệm thu code `class` do AI trả về trong 30 giây:**
- [ ] Có hàm `Set...` nào gán thẳng tham số vào biến `private` mà không kiểm tra điều kiện biên không?
- [ ] Có hàm nào trả về `T&` (không có `const`) trỏ thẳng vào biến `private` không?
- [ ] Mọi hàm chỉ đọc đã có chữ `const` ở sau dấu `()` chưa?
- [ ] Có biến thành viên nào bị lưu trùng lặp dễ lệch pha (như `isAlive_` đi kèm `currentHp_`) không?

---

### 22. Hệ Thống 8 Bài Tập Thực Chiến (Từ Truy Vết Đến Soi Con Trỏ Ẩn `this` Bằng Debugger)

#### Bài A — Truy Vết Trạng Thái Hai `Object` Độc Lập Trên RAM
Cho hai đối tượng `BioHealth` được khởi tạo từ Lab 02 như sau:
```cpp
BioHealth vanguard{};
BioHealth nodeCore{};
vanguard.ConfigurePool("DUP-Vanguard", 100, 90, 30, 20);
nodeCore.ConfigurePool("NODE-Beta", 200, 200, 0, 0);

const bool r1{vanguard.ConfigurePool("", -10, 50, 10, 10)};
const DamageReport d1{vanguard.ApplyDamage(45)};
const int s1{nodeCore.RechargeBioShield(25)};
const int h1{vanguard.RegenerateOnMycelium(60)};
const DamageReport d2{vanguard.ApplyDamage(150)};
const DamageReport d3{vanguard.ApplyDamage(10)};
```
Hãy không chạy máy, tự lập bảng xác định chính xác sau khi chạy hết đoạn code trên:
1. Giá trị của `r1`, `s1`, `h1` là bao nhiêu?
2. Các trường `{accepted, shieldAbsorbed, hpLost, becameFatal}` của `d1`, `d2`, `d3` lần lượt bằng gì?
3. Trạng thái cuối cùng (`OwnerTag`, `CurrentHp/MaxHp`, `BioShield/MaxShield`, `IsAlive`) của `vanguard` và `nodeCore` là bao nhiêu?

<details>
<summary>✅ Đáp án & Giải thích truy vết chi tiết Bài A</summary>

1. **Các giá trị trả về đơn:**
   - **`r1 = false`:** `ownerTag` rỗng và `maxHp = -10 < 1` nên `ConfigurePool` từ chối nguyên tử, giữ nguyên toàn bộ trạng thái `("DUP-Vanguard", 90/100 HP, 20/30 Shield)` của `vanguard`!
   - **`s1 = 0`:** `nodeCore` có `maxShield_ == 0` nên `RechargeBioShield(25)` từ chối ngay, trả về `0`.
   - **`h1 = 35`:** Trước khi gọi `RegenerateOnMycelium(60)`, ở đòn `d1` bên trên `vanguard` đã mất hết `20` Shield và mất thêm `25` HP (tụt từ `90` xuống `65/100 HP`). Lúc này `missing = 100 - 65 = 35`. Truyền hồi `60 HP` bị kẹp cứng ở trần `100`, nên chỉ thực hồi **`35 HP`** (`currentHp_` lên `100/100`).
2. **Chi tiết 3 biên bản sát thương:**
   - **`d1` (`ApplyDamage(45)` khi đang `90 HP, 20 Shield`):** `{accepted = true, shieldAbsorbed = 20, hpLost = 25, becameFatal = false}` (còn `65 HP, 0 Shield`).
   - **`d2` (`ApplyDamage(150)` khi đang `100 HP, 0 Shield`):** `{accepted = true, shieldAbsorbed = 0, hpLost = 100, becameFatal = true}` (chạm đáy kẹp cứng tại `0 HP`, đây chính là đòn kết liễu nên `becameFatal = true`).
   - **`d3` (`ApplyDamage(10)` bồi vào xác `0 HP`):** `{accepted = false, shieldAbsorbed = 0, hpLost = 0, becameFatal = false}` (đã `!IsAlive()` nên từ chối ngay ở cổng).
3. **Trạng thái cuối cùng:**
   - `vanguard`: Tag `"DUP-Vanguard"`, HP `0/100`, Shield `0/30`, `IsAlive() == false`.
   - `nodeCore`: Tag `"NODE-Beta"`, HP `200/200`, Shield `0/0`, `IsAlive() == true` (độc lập 100% với `vanguard`!).
</details>

---

#### Bài B — Chẩn Đoán 4 Lỗi Biên Dịch C++20 Trên `class` Và `const`
Đoạn code dưới đây chứa **đúng 4 dòng gây lỗi biên dịch (Compile Error)**. Anh hãy chỉ đích danh từng dòng lỗi và giải thích rõ cơ chế trình biên dịch vì sao nó bị cấm:

```cpp
class SporeEnergy {
public:
    bool Spend(int amount) {
        if (amount <= 0 || amount > current_) {
            return false;
        }
        current_ -= amount;
        return true;
    }

    int Current() {          // Chú ý kỹ dòng này!
        return current_;
    }

    int PreviewAfterGain(int bonus) const {
        current_ += bonus;   // (Dòng lỗi số 1?)
        return current_;
    }

private:
    int max_{50};
    int current_{50};
};

void RenderEnergyBar(const SporeEnergy& bar) {
    std::cout << bar.Current() << "\n"; // (Dòng lỗi số 2?)
}

int main() {
    SporeEnergy e1{100, 100};           // (Dòng lỗi số 3?)
    SporeEnergy e2{};
    e2.current_ = 999;                  // (Dòng lỗi số 4?)
    RenderEnergyBar(e2);
    return 0;
}
```

<details>
<summary>✅ Đáp án & Giải thích cơ chế Bài B</summary>

Cả 4 vị trí đánh dấu đều nổ lỗi biên dịch vì các nguyên nhân gốc sau:
1. **Trong `PreviewAfterGain(int bonus) const` — dòng `current_ += bonus;`:** Hàm được đánh dấu `const` ở đuôi (tham số ẩn `this` là chỉ đọc `const SporeEnergy*`), nên mọi phép gán/cộng dồn làm sửa đổi biến thành viên `current_` đều bị cấm. *(Cách sửa: chỉ tính và trả về giá trị nháp `(current_ + bonus > max_) ? max_ : (current_ + bonus)` mà không sửa `current_`).*
2. **Trong `RenderEnergyBar(const SporeEnergy& bar)` — dòng `bar.Current()`:** Tham số `bar` là tham chiếu hằng `const SporeEnergy&`, nhưng phương thức `int Current()` ở trên lại **thiếu chữ `const` ở đuôi**! Trình biên dịch từ chối gọi một hàm không cam kết `const` trên đối tượng `const`. *(Cách sửa: đổi thành `int Current() const`).*
3. **Trong `main()` — dòng `SporeEnergy e1{100, 100};`:** Vì `max_` và `current_` nằm trong vùng `private:`, `SporeEnergy` không phải là *Aggregate* và chưa có Constructor nhận 2 tham số `int`, nên C++20 khóa chặt không cho khởi tạo gộp vượt rào vào biến `private`!
4. **Trong `main()` — dòng `e2.current_ = 999;`:** Truy cập trực tiếp vào biến thành viên `private` từ bên ngoài phạm vi `class SporeEnergy`.
</details>

---

#### Bài C — Phân Tích Thiết Kế Kiến Trúc: Chọn `struct` Hay `class`?
Trong *Prototype of Devourer*, anh cần mô hình hóa 6 khái niệm dưới đây. Hãy quyết định chọn **`struct`** hay **`class`** cho từng mục, và nếu chọn `class` hãy nêu rõ **ít nhất 1 bất biến (*Invariant*)** mà nó phải bảo vệ:
1. `Vector2i`: Tọa độ ô lưới `(col, row)` trên bản đồ hầm mỏ.
2. `InvaderSpotlightCone`: Cấu hình nón đèn pha của kẻ địch gồm `rangeMeters` (phải `> 0`), `halfAngleCosine` (bắt buộc nằm trong đoạn `[-1.0, 1.0]`).
3. `HarvestSummary`: Kết quả tổng kết cuối chuyến đi gồm `theitiCollected`, `biomassCollected`, `stepsTaken` để in bảng điểm.
4. `MyceliumNetworkLink`: Trạng thái đường rễ nối giữa 2 Node có `maxThroughput`, `currentLoad` (luôn `0 <= currentLoad <= maxThroughput`) và phương thức `RouteBiomass(int amount)`.
5. `ColorRgba8`: Màu phát quang của bào tử gồm 4 kênh `uint8_t r, g, b, a` (mỗi kênh kiểu `uint8_t` tự nhiên nhận mọi giá trị `0..255` độc lập).
6. `DuplioMutationSlots`: Khay gắn lõi đột biến `Theiti` của một cá thể `Duplio`, tối đa `3` khe, cấm gắn 2 lõi trùng `mutationId`.

<details>
<summary>✅ Đáp án & Phân tích thiết kế Bài C</summary>

- **Nhóm chọn `struct` (Dữ liệu độc lập / Gói báo cáo thụ động — không có bất biến chéo):**
  - **1. `Vector2i` (`struct`):** `col` và `row` biến thiên tự do độc lập hoàn toàn trên mặt phẳng tọa độ.
  - **3. `HarvestSummary` (`struct`):** Bản báo cáo thống kê thụ động dùng để chuyển dữ liệu sang hàm hiển thị màn hình kết thúc.
  - **5. `ColorRgba8` (`struct`):** Bốn kênh `r, g, b, a` kiểu `std::uint8_t` hoàn toàn độc lập với nhau, mọi tổ hợp `0..255` đều là một màu RGBA hợp lệ.
- **Nhóm bắt buộc chọn `class` (Có Bất biến sống còn cần khóa `private`):**
  - **2. `InvaderSpotlightCone` (`class`):** Bất biến toán học `rangeMeters_ > 0.0f` và `-1.0f <= halfAngleCosine_ <= 1.0f` (nếu cosine lọt ra ngoài `[-1, 1]`, công thức tích vô hướng quét tầm nhìn ở các bài sau sẽ sai hoàn toàn!).
  - **4. `MyceliumNetworkLink` (`class`):** Bất biến tải trọng rễ nấm `maxThroughput_ >= 1` và `0 <= currentLoad_ <= maxThroughput_` (tránh nghẽn âm hoặc tràn tải mạng lưới).
  - **6. `DuplioMutationSlots` (`class`):** Bất biến số lượng `slots_.size() <= 3` và tính duy nhất không trùng lặp `mutationId` trong danh sách!
</details>

---

#### Bài D — AI Code Review: Phẫu Thuật Lớp "Đóng Gói Giả Cầy" Do AI Viết
Anh nhờ AI viết một lớp quản lý **Thể lực lướt né đèn pha (`DuplioStamina`)** của `Duplio`. AI trả về đoạn code chạy không báo lỗi biên dịch sau:

```cpp
// ❌ CODE DO AI SINH RA — Hãy tìm đủ 4 lỗi thiết kế phá vỡ tính đóng gói & const!
class DuplioStamina {
public:
    void SetStamina(int value) { stamina_ = value; }
    int& GetStamina() { return stamina_; }

    bool TryDash(int dashCost) {
        stamina_ -= dashCost;
        if (stamina_ == 0) {
            isExhausted_ = true;
        }
        return true;
    }

    bool CanDash(int dashCost) {
        return !isExhausted_ && (stamina_ >= dashCost);
    }

private:
    int maxStamina_{100};
    int stamina_{100};
    bool isExhausted_{false};
};
```
Hãy chỉ ra **4 lỗ hổng thiết kế nghiêm trọng** trong đoạn code trên và viết lại bản `class DuplioStamina` chuẩn C++20 sạch bóng lỗ hổng!

<details>
<summary>✅ Đáp án & Bản viết lại chuẩn mực Bài D</summary>

**4 lỗ hổng chí mạng trong code AI:**
1. **Cửa hậu `SetStamina(int value)` không kiểm biên:** Cho phép bên ngoài gán `SetStamina(-500)` hoặc `SetStamina(99999)` vượt `maxStamina_`.
2. **Trả về tham chiếu không-`const` `int& GetStamina()`:** Người gọi viết `dup.GetStamina() = -100;` đâm xuyên thủng tường `private`!
3. **Hàm `TryDash(int dashCost)` thiếu kiểm biên đầu vào và lưu biến thừa `isExhausted_` gây lệch pha:**
   - Nếu `dashCost <= 0`, phép trừ biến thành bơm thể lực lậu.
   - Nếu `stamina_ = 10` mà gọi `TryDash(25)`, `stamina_` tụt xuống `-15` (âm!) và vì `-15 != 0` nên `isExhausted_` vẫn là `false` (vừa âm thể lực vừa không báo kiệt sức!), lại luôn trả về `true`!
4. **Thiếu `const` ở hàm truy vấn `CanDash(int dashCost)`:** Khiến mọi hàm nhận `const DuplioStamina&` không thể kiểm tra `CanDash`, đồng thời `CanDash` cũng quên chặn `dashCost <= 0`.

**Bản viết lại chuẩn kỹ thuật C++20:**
```cpp
class DuplioStamina {
public:
    bool Configure(int maxStamina, int initialStamina) {
        if (maxStamina < 1 || initialStamina < 0 || initialStamina > maxStamina) {
            return false;
        }
        maxStamina_ = maxStamina;
        stamina_ = initialStamina;
        return true;
    }

    bool TryDash(int dashCost) {
        if (!CanDash(dashCost)) {
            return false;
        }
        stamina_ -= dashCost;
        return true;
    }

    int Recover(int amount) {
        if (amount <= 0) {
            return 0;
        }
        const int missing{maxStamina_ - stamina_};
        const int gained{(amount < missing) ? amount : missing};
        stamina_ += gained;
        return gained;
    }

    int CurrentStamina() const { return stamina_; }
    int MaxStamina() const { return maxStamina_; }
    bool IsExhausted() const { return stamina_ == 0; }
    bool CanDash(int dashCost) const {
        return (dashCost > 0) && (stamina_ >= dashCost);
    }

private:
    int maxStamina_{100};
    int stamina_{100};
};
```
</details>

---

#### Bài E — Viết Phương Thức Mới Giữ Bất Biến: Hiến Máu Nổ Bào Tử (`SacrificeHpForSporeBurst`)
Mở rộng `class BioHealth` ở Lab 02 bằng cách thêm một phương thức chiến thuật tuyệt đẹp của `Duplio`:
```cpp
bool SacrificeHpForSporeBurst(int hpCost);
```
**Luật gameplay bắt buộc:**
- Chiến binh `Duplio` có thể tự đốt một lượng máu thịt `hpCost` của chính mình (bỏ qua màng nhầy `bioShield_`, trừ thẳng vào `currentHp_`) để phát nổ đám mây bào tử mù làm lóa đèn pha `Invader`.
- Thao tác **chỉ được chấp nhận (`return true`)** khi hội đủ cả 3 điều kiện:
  1. `hpCost > 0`.
  2. `Duplio` đang còn sống (`IsAlive()`).
  3. **Không được tự sát bằng kỹ năng này:** Sau khi trừ `hpCost`, lượng máu còn lại phải **tối thiểu là `1 HP`** (`currentHp_ - hpCost >= 1`, tức `currentHp_ > hpCost`)!
- Nếu vi phạm bất kỳ điều kiện nào → từ chối nguyên tử (`return false`), giữ nguyên `currentHp_` không sứt mẻ 1 giọt, và nhớ gọi `AssertInvariant()` khi thành công!

<details>
<summary>✅ Đáp án cài đặt chuẩn Bài E</summary>

Trong `bio_health.h` (khối `public:`):
```cpp
bool SacrificeHpForSporeBurst(int hpCost);
```

Trong `bio_health.cpp`:
```cpp
bool BioHealth::SacrificeHpForSporeBurst(int hpCost) {
    // Kiểm tra đầy đủ 3 điều kiện (lưu ý: nếu hpCost > 0 và currentHp_ > hpCost
    // thì tự động suy ra currentHp_ >= 2 > 0 nên chắc chắn đang sống,
    // nhưng viết rõ !IsAlive() giúp ý đồ gameplay trong sáng tuyệt đối!)
    if (hpCost <= 0 || !IsAlive() || currentHp_ <= hpCost) {
        return false;
    }

    currentHp_ -= hpCost;
    AssertInvariant();
    return true;
}
```
*Kiểm tra ca biên:*
- Đang `20 HP`, gọi `SacrificeHpForSporeBurst(20)` → `currentHp_ <= hpCost` (`20 <= 20`) → trả `false`, giữ nguyên `20 HP` (chặn tự sát về `0`!).
- Đang `20 HP`, gọi `SacrificeHpForSporeBurst(19)` → trả `true`, máu còn đúng `1 HP`, `AssertInvariant()` xanh mượt!
</details>

---

#### Bài F — Tự Thiết Kế Hoàn Chỉnh `class MyceliumBiomassVault`
Hãy tự tay thiết kế một `class MyceliumBiomassVault` quản lý bể dự trữ sinh khối ở hạch rễ `MyceliumNode` với các yêu cầu:
- **Dữ liệu `private`:** `nodeId_` (mặc định `"NODE-00"`), `capacityGrams_` (mặc định `500`, bất biến `>= 1`), `storedGrams_` (mặc định `0`, bất biến `0 <= storedGrams_ <= capacityGrams_`), `isSealed_` (mặc định `false` — khi `Invader` phun lửa áp sát, Node tự niêm phong vỏ cứng: đang `isSealed_ == true` thì cấm cả nạp thêm lẫn rút ra!).
- **Phương thức `public`:**
  - `bool ConfigureVault(const std::string& nodeId, int capacityGrams, int initialGrams)`
  - `void SetSealed(bool sealed)`
  - `int DepositBiomass(int grams)` (trả về số gram thực nạp được — nếu bị niêm phong hoặc `grams <= 0` trả `0`, nếu đầy một phần thì nạp kẹp trần `capacityGrams_`).
  - `bool WithdrawExactBiomass(int grams)` (giao dịch nguyên tử dùng để đúc `Duplio` mới: chỉ rút và trả `true` nếu không bị niêm phong, `grams > 0`, và trong bể có **đủ** `storedGrams_ >= grams`; nếu thiếu dù 1 gram thì từ chối không rút!).
  - Đầy đủ các phương thức `const` truy vấn: `NodeId()`, `StoredGrams()`, `CapacityGrams()`, `FreeSpaceGrams()`, `IsSealed()`.

<details>
<summary>✅ Đáp án tham khảo hoàn chỉnh Bài F</summary>

```cpp
#include <cassert>
#include <string>

class MyceliumBiomassVault {
public:
    bool ConfigureVault(const std::string& nodeId, int capacityGrams, int initialGrams) {
        if (nodeId.empty() || capacityGrams < 1) {
            return false;
        }
        if (initialGrams < 0 || initialGrams > capacityGrams) {
            return false;
        }

        nodeId_ = nodeId;
        capacityGrams_ = capacityGrams;
        storedGrams_ = initialGrams;
        isSealed_ = false;

        AssertInvariant();
        return true;
    }

    void SetSealed(bool sealed) {
        isSealed_ = sealed;
        AssertInvariant();
    }

    int DepositBiomass(int grams) {
        if (isSealed_ || grams <= 0) {
            return 0;
        }

        const int freeSpace{capacityGrams_ - storedGrams_};
        const int accepted{(grams < freeSpace) ? grams : freeSpace};
        storedGrams_ += accepted;

        AssertInvariant();
        return accepted;
    }

    bool WithdrawExactBiomass(int grams) {
        if (isSealed_ || grams <= 0 || grams > storedGrams_) {
            return false;
        }

        storedGrams_ -= grams;
        AssertInvariant();
        return true;
    }

    const std::string& NodeId() const { return nodeId_; }
    int StoredGrams() const { return storedGrams_; }
    int CapacityGrams() const { return capacityGrams_; }
    int FreeSpaceGrams() const { return capacityGrams_ - storedGrams_; }
    bool IsSealed() const { return isSealed_; }

private:
    void AssertInvariant() const {
        assert(!nodeId_.empty());
        assert(capacityGrams_ >= 1);
        assert(storedGrams_ >= 0 && storedGrams_ <= capacityGrams_);
    }

    std::string nodeId_{"NODE-00"};
    int capacityGrams_{500};
    int storedGrams_{0};
    bool isSealed_{false};
};
```
</details>

---

#### Bài G — Phẫu Thuật Lỗi Tách Tệp `.h` / `.cpp`
Một bạn đồng đội tách `class TheitiShardCounter` ra 2 tệp dưới đây nhưng bấm Build nổ liên hoàn 3 lỗi. Anh hãy tìm đúng 3 lỗi đó:

```cpp
// --- theiti_counter.h ---
#pragma once

class TheitiShardCounter {
public:
    bool AddShards(int count);
    int TotalShards() const;

private:
    int total_{0};
} // (Xem kỹ chỗ này!)
```

```cpp
// --- theiti_counter.cpp ---
#include "theiti_counter.h"

bool AddShards(int count) {
    if (count <= 0) {
        return false;
    }
    total_ += count;
    return true;
}

int TheitiShardCounter::TotalShards() {
    return total_;
}
```

<details>
<summary>✅ Đáp án 3 lỗi tách file Bài G</summary>

1. **Lỗi 1 ở cuối `theiti_counter.h`:** Thiếu dấu chấm phẩy **`;`** sau dấu đóng ngoặc nhọn `}` của `class TheitiShardCounter` (`};`).
2. **Lỗi 2 ở `theiti_counter.cpp` — hàm `bool AddShards(int count)`:** Quên tiền tố phạm vi lớp **`TheitiShardCounter::`** (`bool TheitiShardCounter::AddShards(int count)`), khiến trình biên dịch coi đây là hàm tự do bên ngoài nên báo lỗi không tìm thấy biến `total_`.
3. **Lỗi 3 ở `theiti_counter.cpp` — hàm `int TheitiShardCounter::TotalShards()`:** Thiếu từ khóa **`const`** ở cuối chữ ký hàm (trong `.h` khai báo `int TotalShards() const;` nhưng trong `.cpp` lại bỏ mất `const`). Phải viết đúng `int TheitiShardCounter::TotalShards() const`.
</details>

---

#### Bài H — Thực Hành Visual Studio Debugger: Tận Mắt Nhìn Thấy Con Trỏ Ẩn `this`!
Đây là bài thực hành cực thú vị nối thẳng vào bản chất phần cứng mà anh em mình đã bàn ở Mục 03:
1. Mở Lab 01 (`poa25_lab1_duel.cpp`) trên **Visual Studio 2022** (hoặc VS Code / GDB).
2. Đặt một **Breakpoint (`F9`)** ngay tại dòng đầu tiên bên trong thân hàm `BioHealth::ApplyDamage(int rawDamage)`.
3. Trong `main()`, thêm tạm 1 dòng gọi `invaderSentry.ApplyDamage(30);` ngay bên dưới dòng `duplioScout.ApplyDamage(90);`, rồi bấm **`F5` (Start Debugging)**.
4. Khi chương trình dừng ở Breakpoint lần thứ nhất (lúc `duplioScout` gọi `ApplyDamage`), hãy mở cửa sổ **`Locals`** (hoặc `Autos` / `Watch`):
   - Quan sát dòng biến đặc biệt xuất hiện tự động ở ngay đầu danh sách mang tên **`this`**! Ghi lại **địa chỉ vùng nhớ thập lục phân** của `this` (ví dụ `0x00000084f2eff7a8`) và bấm mũi tên mở rộng `this` ra xem giá trị `ownerTag_`, `currentHp_`.
5. Bấm **`F5` (Continue)** để chương trình chạy tiếp tới lần dừng Breakpoint thứ hai (lúc `invaderSentry` gọi vào **cùng đúng dòng code `ApplyDamage` đó**):
   - Nhìn lại biến **`this`** trong cửa sổ `Locals`: địa chỉ vùng nhớ của `this` lúc này đã đổi sang con số nào, và các biến bên trong `this` đổi thành gì?

<details>
<summary>✅ Hiện tượng quan sát được trên Debugger & Ý nghĩa bản chất Bài H</summary>

- **Ở lần dừng Breakpoint thứ 1 (`duplioScout.ApplyDamage(90)`):** Cửa sổ `Locals` tự động hiển thị biến ẩn `this` có kiểu `BioHealth* const` mang địa chỉ Stack của `duplioScout` (ví dụ `0x...7a8`), mở ra thấy `ownerTag_ = "Duplio-DUP09"`, `currentHp_ = 80`, `bioShield_ = 25`.
- **Ở lần dừng Breakpoint thứ 2 (`invaderSentry.ApplyDamage(30)`):** Con trỏ lệnh CPU (`RIP`) dừng ở **cùng một địa chỉ hàm máy `ApplyDamage` duy nhất**, nhưng biến ẩn **`this`** trong `Locals` đã tự động trỏ sang địa chỉ Stack mới của `invaderSentry` (ví dụ `0x...7e0`, cách địa chỉ trước khoảng `48–56 bytes`), mở ra thấy `ownerTag_ = "Invader-Turret04"`, `currentHp_ = 160`, `bioShield_ = 40`!
- **Chứng nghiệm hoàn hảo:** Anh vừa tận mắt nhìn thấy cách C++ kết hợp **1 hàm mã máy duy nhất** với **con trỏ ẩn `this`** để điều khiển hàng ngàn đối tượng sống độc lập trên chiến trường mà không tốn 1 byte nhân bản hàm nào!
</details>

---

### 📋 Checklist Tự Kiểm Trước Khi Bước Sang Bài 026 (`Constructor, Destructor và Lifetime`)

Anh hãy tự tích qua 6 tiêu chí dưới đây — khi cả 6 đều sáng rõ trong đầu là nền móng đầu tiên của **Phần 04** đã vững như bàn thạch:

- [ ] **Phân biệt `class` và `object` trên RAM:** Tạo được 2–3 `object` độc lập từ cùng 1 `class`, giải thích được vì sao `sizeof(class)` không tăng khi thêm `method` thường và vai trò của tham số địa chỉ ẩn `this`.
- [ ] **Bảo vệ Bất biến bằng `private` / `public`:** Giải thích được vì sao mở `SetCurrentHp(int)` không kiểm biên làm vô hiệu hóa `private`, và biết cách thiết kế các phương thức hành vi (`ApplyDamage`, `RegenerateOnMycelium`) kẹp biên/từ chối nguyên tử.
- [ ] **Loại bỏ trạng thái thừa dễ lệch pha:** Biết thay biến lưu thừa (`bool isAlive_`) bằng phương thức truy vấn suy dẫn (`bool IsAlive() const { return currentHp_ > 0; }`).
- [ ] **Làm chủ `method const` & `const T&`:** Hiểu rõ vì sao chữ `const` đặt ở cuối chữ ký hàm, và vì sao mọi hàm đọc phải là `const` để truyền được đối tượng qua `const ClassName&`.
- [ ] **Chọn đúng `struct` vs `class`:** Nhìn vào một mô hình dữ liệu mới là phân định được ngay đó là gói dữ liệu thụ động (`struct`) hay thực thể có bất biến ràng buộc (`class`).
- [ ] **Tách sạch `.h` / `.cpp` kèm kiểm thử:** Thuộc quy tắc dấu `;` cuối `class`, tiền tố `ClassName::` trong `.cpp`, khớp chữ `const` hai đầu và khóa chốt `AssertInvariant() const`.

> 🚀 **Điểm nối sang Bài 026 (`Constructor, Destructor và Lifetime`):**
> Ở Bài 025 hôm nay, để tạo một chiến binh `Duplio` có `80 HP` và `25 Shield`, chúng ta vẫn phải viết **2 bước rời nhau**: khai báo `BioHealth duplioScout{};` trước rồi mới nhớ gọi `duplioScout.ConfigurePool("Duplio-DUP09", 80, 80, 25, 25);` ở dòng dưới (nếu ai đó quên gọi dòng thứ 2, đối tượng sẽ mang tên tạm `"Unassigned-Entity"`!). Sang **Bài 026**, chúng ta sẽ mở khóa **Constructor (Hàm khởi tạo)**, **Destructor (Hàm hủy)** và **Vòng đời đối tượng (*Object Lifetime*)** — ép mọi `object` phải hợp lệ ngay từ khoảnh khắc chào đời trên một dòng duy nhất và tự động dọn dẹp sạch sẽ ngay khi rời khỏi phạm vi `{}`!
