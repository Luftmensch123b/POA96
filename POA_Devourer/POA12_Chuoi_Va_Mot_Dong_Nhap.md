# PATH OF AWAKENING — BÀI 012: CHUỖI VÀ MỘT DÒNG NHẬP
**`std::string` · `std::getline` · `std::to_string` · Xử lý văn bản & Kiến trúc Bộ Nhận Lệnh Gameplay (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Phần 02 — Hàm và dòng điều khiển (*Nền dùng được*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:** Bài 004 (`{}` khởi tạo & phép gán `=`), Bài 005 (`char`, `const`), Bài 006 (toán tử số học, `static_cast`), Bài 007 (`==`, `!=`, `<`, `if / else if / else`), Bài 009 (`&&`, `||`, `!`, tư duy phủ định), Bài 010–011 (hàm, `scope`, `lifetime`, *shadowing*, truyền bằng giá trị *pass-by-value*).
- **Đích cần đạt của Bài 012:**
  1. Hiểu tận gốc bản chất đối tượng `std::string` trong bộ nhớ (khác biệt cốt lõi với `char` và hằng chuỗi kiểu C `"..."`, cơ chế SSO).
  2. Làm chủ thao tác nội dung chuỗi (`.size()`, `.empty()`, `+`, `+=`, `=`, `.clear()`, `std::to_string()`, so sánh `==` vs `<`) và phòng tránh 4 bẫy ngầm kinh điển (UTF-8 đa byte, tràn ngược kiểu không dấu `size() - 1`, dịch con trỏ `"..." + int`, số mặc áo chuỗi `"Node10" < "Node2"`).
  3. Nắm chắc cơ chế đường ống luồng nhập (`stream`) của `std::getline`, phân biệt **dòng rỗng** với **kết thúc luồng (EOF)**, và hiểu vì sao trộn `std::cin >>` trước `std::getline` gây trôi dòng.
  4. Thiết kế được bộ nhận & phân loại lệnh văn bản kiến trúc **3 tầng** an toàn cho trạm trung chuyển `MyceliumNode` điều phối `Duplio`.

> [!TIP]
> **Hướng dẫn tự học không bị ngợp (Chia 7 Chặng × 15–20 phút):**
> Thay vì cố đọc hết cả bài trong một buổi, anh hãy học theo từng **Chặng (Phần I → Phần VII)**. Cuối mỗi chặng lý thuyết đều có một **Trạm tự kiểm 30 giây** (kèm đáp án ẩn mở ra đối chiếu ngay) để anh chốt chắc rồi mới nghỉ hoặc sang chặng tiếp theo.

---

## Bản đồ 7 Chặng Tự Học — Bài 012

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :--- | :--- |
| **Chặng 1** | **Phần I** | Bản chất đối tượng `std::string`, vùng nhớ (SSO), chuỗi rỗng, `Scope`/`Shadowing`, `Pass-by-Value` & `const` | `01 – 07` | ~20 phút |
| **Chặng 2** | **Phần II-A** | `.size()`, `.empty()`, giải mã UTF-8 / Unicode và thảm họa kiểu không dấu `size() - 1` | `08 – 11` | ~15 phút |
| **Chặng 3** | **Phần II-B** | Ghép chuỗi `+`, `std::to_string`, quy tắc 2 điều kiện, `+=`/`=`/`.clear()`, so sánh `==` vs `<` & `s[i]` | `12 – 17` | ~20 phút |
| **Chặng 4** | **Phần III** | Giải phẫu `std::getline`, bộ đệm luồng nhập (`stream`), phím `Enter`, EOF & bẫy trộn `std::cin >>` | `18 – 24` | ~20 phút |
| **Chặng 5** | **Phần IV** | Kiến trúc bộ xử lý lệnh 3 tầng, Exact Matching vs Normalization, bẫy `else` & 4 mẫu Gameplay thực chiến | `25 – 30` | ~20 phút |
| **Chặng 6** | **Phần V** | **Devourer Lab:** `Mycelium Relay Console v0.1` (2 cấp độ code C++20), Function Contract, 9 ca biên & Workflow AI | `31 – 34` | ~25 phút |
| **Chặng 7** | **Phần VI & VII** | Hệ thống 8 bài tập truy vết, AI Code Review, Đổi luật sản phẩm (có đáp án ẩn tự đối chiếu) & Checklist | `Bài A – H` | ~30 phút |

---

# CHẶNG 1 — PHẦN I. BẢN CHẤT CỦA `std::string` & CƠ CHẾ QUẢN LÝ BỘ NHỚ

### 01. Bước ngoặt của Bài 012: Mở cánh cổng giao tiếp với thế giới *Prototype of Devourer*

Từ Bài 001 đến Bài 011, mọi chương trình anh viết đều vận hành như một **"hộp kín"**: máu của `Duplio`, số mảnh tinh thể `Theiti` mang theo, hay sát thương từ hỏa lực `Invader` đều được gán cứng trong mã nguồn, bấm chạy là máy tính một mạch đến dòng cuối rồi tắt.

Từ Bài 012, chương trình lần đầu tiên **dừng lại lắng nghe tín hiệu văn bản từ người chơi**: đặt định danh cho một hạch rễ `MyceliumNode` vừa bén rễ trong bóng tối (`"Root Sector 04"`), hoặc phát lệnh điều phối cho cá thể bào tử chiến binh `Duplio` đang ẩn nấp sát rìa vùng sáng (`"harvest theiti"`, `"hide"`).

Ở Bài 005, anh đã làm quen với kiểu `char`:
```cpp
char threatRank{'S'}; // Chỉ chứa được đúng 1 đơn vị ký tự (1 byte)
```
Nhưng thế giới game không giao tiếp bằng từng chữ cái rời rạc. Tên một hạch rễ (`"Deep Mycelium Relay 02"`), mã một đột biến sinh học từ `Theiti` (`"mut_carapace_spores"`), hay câu lệnh gõ vào bảng điều khiển (`"return node"`) đều là **dãy nhiều ký tự có độ dài co giãn tùy lúc chạy**. Để quản lý dữ liệu dạng đó, thư viện chuẩn C++ cung cấp kiểu đối tượng `std::string`:

```cpp
#include <string>

std::string activeNodeName{"Root Sector 04"};
```

- `#include <string>`: nạp định nghĩa chính thức của `std::string` và `std::getline` (tuyệt đối không ỷ lại vào việc `<iostream>` đôi khi kéo ké `<string>` trên một vài trình biên dịch — luôn `#include <string>` tường minh!).
- `std::string`: kiểu đối tượng chuỗi văn bản thuộc không gian tên chuẩn `std::`.
- `{}` (*brace initialization*): giữ vững kỷ luật khởi tạo đồng nhất bằng ngoặc nhọn từ Bài 004.

---

### 02. Giải phẫu 3 thực thể cực hay bị đánh đồng: `'D'` vs `"D"` vs `std::string{"D"}`

Trước khi đi sâu, ta làm rõ 2 thuật ngữ nền tảng của C/C++:
- **Ký tự kết thúc chuỗi `'\0'` (*null terminator*):** Một byte có giá trị số bằng `0` được C/C++ tự động gắn ngầm ở cuối mảng chuỗi nguyên thủy để đánh dấu *"đến đây là hết văn bản, dừng đọc để không tràn sang vùng nhớ kế bên"*.
- **Hằng chuỗi kiểu C (*C-style string literal*):** Văn bản đặt trong cặp nháy kép `"..."` viết trực tiếp trong code. Trong C++, nó **không phải là `std::string`**, mà là một **mảng ký tự cố định chỉ đọc** (`const char[N]`). Khi đưa vào nhiều phép tính, mảng này tự *thoái hóa* (*decay*) thành con trỏ địa chỉ `const char*` trỏ vào ký tự đầu tiên.

Hãy đặt 3 biểu thức nhìn qua đều là chữ `D` lên bàn mổ bộ nhớ:

| Biểu thức | Kiểu dữ liệu thật | Bố cục trong bộ nhớ | Co giãn / sửa được? | So sánh `==` & Hành vi |
| :--- | :--- | :--- | :--- | :--- |
| `'D'` | `char` *(character literal)* | Đúng **1 byte** lưu mã số ASCII `68` của ký tự `D`: `['D']`. | Chỉ đổi thành 1 ký tự đơn khác. | So giá trị mã số ASCII. Không có `.size()`. |
| `"D"` | `const char[2]` *(C-style string literal)* | Mảng tĩnh **2 byte** nằm ở vùng nhớ chỉ đọc: `['D', '\0']`. | **Không!** Đóng băng lúc biên dịch, kích thước cố định. | ⚠️ Không có `.size()`, không cộng hai `"..."` bằng `+` được; đem hai `const char*` so `==` là **so địa chỉ vùng nhớ**, không phải so nội dung chữ! |
| `std::string{"D"}` | `std::string` | **Đối tượng C++ tự quản**, nắm giữ dữ liệu `'D'`, `'\0'` kèm thông tin độ dài hiện tại (`size = 1`) và sức chứa (`capacity`). | **Có!** Tự co giãn khi nối thêm, xóa bớt hoặc ghi đè lúc chạy. | ✅ Có `.size()`, `.empty()`, nối `+`/`+=`, và `==` **so sánh chính xác từng ký tự bên trong**. |

**Ba quy tắc tránh lỗi ngay từ vạch xuất phát:**
1. **Không dùng nháy đơn `'...'` cho nhiều ký tự:** Viết `std::string unit{'Duplio'};` là lỗi nghiêm trọng (`'Duplio'` là *multi-character literal* kiểu số nguyên `int` có giá trị phụ thuộc trình biên dịch, không phải chuỗi!).
2. **Không đem `std::string` đi so `==` trực tiếp với `char`:**
   ```cpp
   std::string order{"h"};
   // if (order == 'h') // ❌ LỖI BIÊN DỊCH: không thể so sánh trực tiếp std::string với char!
   if (order == "h") {} // ✅ HỢP LỆ: so std::string với chuỗi 1 ký tự
   ```
3. Đừng hình dung `std::string` chỉ là "vài biến `char` xếp cạnh nhau". Nó là một **đối tượng quản lý trọn gói** cả vùng đệm ký tự, kích thước hiện thời và vòng đời bộ nhớ.

---

### 03. Bên dưới nắp máy: `std::string` quản lý bộ nhớ & tối ưu SSO ra sao?

Để hiểu cơ chế bên dưới mà không cần học sớm con trỏ, anh chỉ cần phân biệt 2 khu vực bộ nhớ cốt lõi khi chương trình chạy:
- **Stack (Ngăn xếp):** Vùng nhớ gắn liền với từng phạm vi hàm/khối `{}`. Cấp phát và thu hồi nhanh tức khắc, nhưng kích thước mỗi biến trên *stack* phải cố định ngay lúc biên dịch.
- **Heap (Vùng nhớ động):** Kho bộ nhớ rộng lớn để xin thêm lúc chương trình đang chạy (*runtime*) khi dữ liệu dài hoặc co giãn chưa biết trước kích thước; đổi lại, thao tác xin/trả trên *heap* tốn chi phí hơn *stack*.

Về mặt mô hình khái niệm, một đối tượng `std::string` sống trên *stack* luôn quản lý 3 thông tin: **vùng chứa dãy ký tự**, **độ dài đang dùng (`size`)**, và **sức chứa tối đa hiện có (`capacity`)**:

```mermaid
flowchart LR
    subgraph Stack["Vùng nhớ Stack (Đối tượng std::string)"]
        S["order (size, capacity, buffer/pointer)"]
    end
    subgraph ShortCase["Trường hợp 1: Chuỗi ngắn (SSO - vd: 'hide')"]
        B["Nằm gọn ngay trong ngăn đệm nội bộ trên Stack (0 lần xin Heap!)"]
    end
    subgraph LongCase["Trường hợp 2: Chuỗi dài (vd: Nhật ký chiến đấu 200 byte)"]
        H["Xin mảng động trên Heap: ['[','L','O','G',']', ... , '\\0']"]
    end
    S -->|"<= ~15..22 byte"| ShortCase
    S -->|"> ngưỡng SSO"| LongCase
```

Ba cơ chế vận hành cốt lõi bên dưới nắp máy:
1. **Tối ưu hóa chuỗi ngắn — *Small String Optimization (SSO)*:**
   Trong game, đa số tên định danh và lệnh ngắn chỉ vài đến hơn chục ký tự (`"hide"`, `"Duplio_03"`, `"Theiti"`). Các thư viện C++ hiện đại (MSVC trên Visual Studio, GCC, Clang) đều thiết kế sẵn một **ngăn đệm nhỏ tích hợp ngay bên trong đối tượng `std::string` trên *stack*** (thường chứa vừa khoảng 15 đến 22 byte tùy trình biên dịch 64-bit). Nhờ SSO, chuỗi ngắn **không tốn bất kỳ lần cấp phát *heap* nào** — tốc độ cực nhanh! *(Lưu ý chuẩn xác: chuẩn C++ không ép cứng con số bao nhiêu byte cho SSO, đây là tối ưu thực tế của mọi trình biên dịch lớn).*
2. **Tự động mở rộng khi vượt sức chứa:**
   Khi anh nối thêm nhiều chữ vượt quá `capacity` hiện tại, `std::string` tự xin một vùng *heap* mới rộng hơn, chép toàn bộ ký tự cũ sang, nối chữ mới vào, rồi trả lại vùng *heap* cũ.
3. **Tự động thu hồi khi hết thời gian sống (*Lifetime* — nối Bài 011):**
   Ngay khoảnh khắc biến `std::string` đi ra khỏi dấu `}` kết thúc khối của nó, hàm hủy (*destructor*) của nó tự động trả sạch vùng nhớ *heap* (nếu có) về cho hệ thống. Anh không lo rò rỉ bộ nhớ (*memory leak*). Đây chính là hình mẫu đầu tiên của triết lý **RAII** (*Resource Acquisition Is Initialization*) mà anh sẽ gặp xuyên suốt lộ trình làm game C++!

---

### 04. Chuỗi rỗng `""`: Tách bạch "Hợp lệ về kiểu C++" với "Hợp lệ theo luật Gameplay"

```cpp
std::string orderA{};     // Khởi tạo mặc định -> chuỗi rỗng "", size == 0
std::string orderB{""};   // Khởi tạo tường minh -> chuỗi rỗng "", size == 0
```

- **Điểm an toàn hơn `int` (Bài 004):** Một biến `int duplioHp;` quên `{}` sẽ mang giá trị rác (*uninitialized*) gây hành vi không xác định (*Undefined Behavior*). Ngược lại, `std::string` là kiểu lớp có hàm khởi tạo mặc định: viết `std::string s{};` (hay thậm chí `std::string s;`) đều tạo ra chuỗi rỗng `""` an toàn tuyệt đối (`size == 0`). Ta vẫn luôn viết `std::string s{};` để giữ kỷ luật đồng nhất.
- **Tư duy thiết kế cốt lõi (nối Bài 009):**
  Chuỗi rỗng `""` luôn **hợp lệ 100% đối với kiểu dữ liệu C++**. Nhưng nó được chấp nhận hay bị từ chối trong *Prototype of Devourer* hoàn toàn do **luật gameplay** của từng trường dữ liệu quyết định:

| Trường dữ liệu trong *Prototype of Devourer* | Chuỗi rỗng `""` có hợp lệ theo luật game? | Lý do thiết kế Gameplay |
| :--- | :--- | :--- |
| Định danh hạch rễ chính (`primaryNodeId`) | **Không** | Bảng mạng lưới `MyceliumNode` và file lưu tiến trình sẽ bị trống tên không thể tra cứu. |
| Lệnh điều phối `Duplio` (`duplioOrder`) | **Không thực thi hành động** | Người chơi chỉ vừa chạm nhầm `Enter`; `Duplio` phải giữ nguyên chỗ nấp, tuyệt đối không tự chạy ra dưới đèn pha `Invader`! |
| Ghi chú trinh sát trên bản đồ tối (`scoutNote`) | **Hợp lệ** | Người chơi có quyền cắm mốc cảnh báo vùng tuần tra `Invader` nhanh mà không cần gõ chữ. |
| Nhãn đột biến `Theiti` (`mutationPrefix`) | **Hợp lệ** | Cá thể `Duplio` đời đầu mới ấp chưa hấp thụ mảnh `Theiti` nào thì tiền tố đột biến là `""`. |

---

### 05. Bản sao độc lập (`Deep Copy`), Biến đổi (`Mutation`), Phạm vi (`Scope`) và `Shadowing`

Khi anh khởi tạo hoặc gán một `std::string` từ một `std::string` khác, C++ tạo ra **hai đối tượng độc lập hoàn toàn** — sửa biến này không bao giờ làm biến kia bị đổi lây:

```cpp
#include <iostream>
#include <string>

int main() {
    std::string activeZone{"Mycelium_SafeZone"};
    std::string lastSafeZone{activeZone}; // Tạo bản sao độc lập

    // Mutation: Thay đổi nội dung của chính đối tượng activeZone
    activeZone = "Invader_Searchlight_Cone";

    std::cout << "Vung hien tai : " << activeZone << '\n';   // Invader_Searchlight_Cone
    std::cout << "Moc an toan cu: " << lastSafeZone << '\n'; // VAN LA Mycelium_SafeZone
}
```

**Đối chiếu với cạm bẫy *Shadowing* (Che khuất tên biến — nối Bài 011):**
```cpp
std::string duplioState{"Hidden_In_Darkness"};
const bool steppedOutOfMycelium{true};

if (steppedOutOfMycelium) {
    // ❌ BẪY SHADOWING: Vô tình gõ lại kiểu 'std::string' ở đầu dòng!
    std::string duplioState{"Exposed_To_Invader"};
    // Trong cặp { } này, tên duplioState chỉ trỏ tới ĐỐI TƯỢNG MỚI vừa tạo.
} // <-- Đối tượng mới bị hủy ngay tại dấu } này!

// Ra ngoài khối if: duplioState gốc VẪN LÀ "Hidden_In_Darkness"!
// Hệ thống tưởng Duplio vẫn đang tàng hình -> Bug logic chết người!
```
- **Cách viết đúng khi muốn cập nhật biến đã có:** Bỏ kiểu ở đầu dòng, dùng phép gán `duplioState = "Exposed_To_Invader";`.

---

### 06. Truyền `std::string` bằng giá trị (`Pass-by-Value` — nối Bài 010 & 011)

Khi tham số hàm có kiểu `std::string`, C++ truyền đối số theo cơ chế **sao chép giá trị**:

```cpp
// Hàm 1: Chỉ sửa bản sao cục bộ rồi bỏ -> biến bên ngoài KHÔNG ĐỔI
void TryMarkInfectedByValue(std::string nodeName) {
    nodeName = "[CORRUPTED] " + nodeName;
}

// Hàm 2: Biến đổi trên bản sao rồi RETURN kết quả mới ra ngoài
std::string BuildMutatedTag(std::string duplioCode) {
    duplioCode = "[THEITI-MUTATED] " + duplioCode;
    return duplioCode;
}
```

Truy vết dữ liệu khi gọi từ `main()`:

| Bước | Lệnh trong `main()` | `scoutId` ngoài `main` | Tham số bản sao trong hàm | Giải thích cơ chế |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `std::string scoutId{"Duplio_07"};` | `"Duplio_07"` | *(chưa gọi hàm)* | Khởi tạo biến gốc. |
| 2 | `TryMarkInfectedByValue(scoutId);` | **`"Duplio_07"`** | `nodeName` đổi thành `"[CORRUPTED] Duplio_07"` rồi bị hủy khi hết hàm | Bản gốc `scoutId` không hề bị đụng tới. |
| 3 | `scoutId = BuildMutatedTag(scoutId);` | **`"[THEITI-MUTATED] Duplio_07"`** | `duplioCode` tạo chuỗi mới và `return` ra ngoài | Nhờ phép gán `=` hứng giá trị trả về, `scoutId` mới thực sự cập nhật! |

> [!NOTE]
> **Góc nhìn hiệu năng thực tế:** Sao chép một `int` chỉ tốn 4 byte, nhưng sao chép một `std::string` dài (ví dụ bản lưu log 10.000 ký tự) sẽ phải cấp phát *heap* và chép toàn bộ 10.000 byte. Ở Bài 012, ta dùng *pass-by-value* vì các chuỗi tên/lệnh đều ngắn (nằm gọn trong ngưỡng SSO ở Mục 03) và giữ đúng phạm vi kiến thức Bài 011. Đến **Bài 021 (`const std::string&`)**, anh sẽ học cách cho hàm đọc thẳng chuỗi gốc với chi phí sao chép bằng `0`!

---

### 07. Hằng chuỗi `const std::string` — Lá chắn chống lỗi ngầm "Magic Strings"

**Magic String** là những chuỗi văn bản gõ trần lặp đi lặp lại rải rác trong code (`"harvest theiti"`, `"hide"`).
- Nếu không dùng hằng mà gõ trần `"harvest theiti"` ở 5 nơi, chỉ cần 1 nhánh `if` anh gõ trượt thành `"harvest theti"`, **trình biên dịch vẫn báo Build Succeeded 100%** (vì `"harvest theti"` là cú pháp C++ hợp lệ!). Bug nằm im cho tới khi người chơi điều khiển `Duplio` áp sát mỏ `Theiti` giữa vòng vây `Invader`, gõ đúng lệnh mà không nhặt được gì!
- Ngược lại, khi khóa cứng bằng `const std::string` (kết hợp Bài 005):
  ```cpp
  const std::string kOrderHarvest{"harvest theiti"};
  const std::string kOrderHide{"hide"};
  ```
  Nếu anh gõ nhầm tên biến thành `kOrderHarvst`, **trình biên dịch báo lỗi đỏ ngay lập tức lúc build**; đồng thời `const` chặn mọi phép gán nhầm `kOrderHide = "run";`. Biến lỗi logic ngầm lúc chạy thành lỗi biên dịch bắt tại chỗ là nguyên tắc sống còn khi làm dự án game lớn.

#### ⏸️ Trạm tự kiểm Chặng 1 (30 giây)
1. Vì sao `"D"` chiếm 2 byte còn `'D'` chỉ chiếm 1 byte?
2. Nếu gọi hàm `void RenameNode(std::string name) { name = "Alpha"; }` với đối số `myNode` đang mang giá trị `"Beta"`, sau lời gọi hàm thì `myNode` bằng bao nhiêu?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 1</summary>

1. `'D'` là hằng ký tự đơn `char` (1 byte). `"D"` là mảng hằng chuỗi kiểu C `const char[2]` gồm 1 byte `'D'` và 1 byte kết thúc ngầm `'\0'` (*null terminator*).
2. `myNode` **vẫn là `"Beta"`** vì tham số `std::string name` nhận bản sao theo cơ chế *pass-by-value*; phép gán bên trong hàm chỉ sửa bản sao cục bộ trước khi bản sao đó bị hủy lúc hàm kết thúc.
</details>

---

# CHẶNG 2 — PHẦN II-A. ĐỘ DÀI, CHUỖI RỖNG, UTF-8 & CẠM BẪY KIỂU KHÔNG DẤU

### 08. Độ dài chuỗi với `.size()` và `.length()` — Lời gọi hàm thành viên qua dấu chấm `.`

```cpp
#include <iostream>
#include <string>

std::string entityTag{"Devouka"};
std::cout << entityTag.size() << '\n';   // In ra: 7
std::cout << entityTag.length() << '\n'; // In ra: 7
```

1. **Cú pháp dấu chấm `.` (*member function call*):** Ở Bài 010, anh gọi hàm tự do kiểu `CalculateDamage(45, 10)`. Còn `entityTag.size()` là **gọi hàm thành viên** — yêu cầu chính đối tượng `entityTag` trích xuất trạng thái nội bộ của nó.
2. **`.size()` và `.length()` khác gì nhau?** Trên `std::string`, hai hàm này **giống hệt nhau 100%**, đều trả về số phần tử `char` (byte) hiện có trong chuỗi (không tính byte `'\0'` kết thúc ngầm bên dưới). Trong C++ hiện đại, ta ưu tiên `.size()` để đồng bộ tên gọi với mọi cấu trúc dữ liệu STL sau này như `std::vector` (Bài 017).
3. **Độ phức tạp thời gian hằng số `O(1)`:** Vì đối tượng `std::string` luôn lưu sẵn con số `size` bên trong (Mục 03), gọi `.size()` trả kết quả tức thì mà không phải chạy đếm từng ký tự từ đầu đến `'\0'` như hàm `strlen()` của ngôn ngữ C cũ.

---

### 09. Kiểm tra chuỗi rỗng bằng `.empty()` và bẫy "Chuỗi chỉ toàn khoảng trắng"

`order.empty()` trả về `bool`: `true` nếu chuỗi có `0` phần tử (`size() == 0`), `false` nếu có từ `1` phần tử trở lên. Luôn viết `if (order.empty())` thay vì `if (order.size() == 0)` vì nó bộc lộ trực diện ý định thiết kế.

Hãy soi kỹ bảng trường hợp biên dưới đây — nơi rất nhiều bug nhập liệu phát sinh:

| Nội dung chuỗi `order` | `order.size()` | `order.empty()` | Bản chất bộ nhớ |
| :--- | :--- | :--- | :--- |
| `""` | `0` | **`true`** | Chuỗi thực sự trống rỗng, 0 byte nội dung. |
| `"h"` | `1` | `false` | Có 1 byte ký tự `'h'`. |
| `" "` *(1 dấu cách)* | `1` | **`false`** | Dấu cách `' '` là một ký tự thật (mã ASCII `32`), **không phải rỗng**! |
| `"   "` *(3 dấu cách)* | `3` | **`false`** | Chứa 3 byte `' '` liên tiếp! |
| `"\t"` *(1 phím Tab)* | `1` | **`false`** | Ký tự Tab (mã ASCII `9`) cũng là 1 byte dữ liệu thật! |

> [!WARNING]
> **Bẫy thực tế:** Nếu người chơi đè phím Space 2 lần rồi nhấn `Enter`, `order.empty()` trả về **`false`**! Vì vậy hãy luôn khắc cốt ghi tâm: **"`!order.empty()`" chỉ có nghĩa là "có ít nhất 1 byte trong chuỗi", chưa đồng nghĩa với "có câu lệnh hợp lệ"!**

---

### 10. Vì sao `.size()` không đếm "số chữ mắt người nhìn thấy"? (Giải mã UTF-8 & Unicode)

Với chữ tiếng Anh không dấu thuộc bảng ASCII (`"MyceliumNode"`), mỗi ký tự chiếm đúng **1 byte** → `.size()` trả về `12`, khớp hoàn toàn với 12 chữ cái trên màn hình.

Nhưng với tiếng Việt hoặc văn bản đa ngôn ngữ mã hóa theo chuẩn **UTF-8** (mỗi ký hiệu Unicode có độ dài biến thiên từ **1 đến 4 byte**), `.size()` thực chất **đếm số byte `char` lưu trong bộ nhớ**, hoàn toàn không đếm "con chữ thị giác"!

| Cấp độ khái niệm | Ý nghĩa kỹ thuật | Ví dụ minh họa thực tế |
| :--- | :--- | :--- |
| **1. Byte (`char`)** | Đơn vị 8-bit mà `std::string` lưu trữ và `.size()` đếm. | Chuỗi UTF-8 `"Rễ"` gồm `'R'` (1 byte) + `'ễ'` dựng sẵn (3 byte) → `.size()` trả về **`4`** (dù mắt nhìn chỉ có 2 chữ)! Chuỗi `"Đêm"` chiếm `2 + 2 + 1 =` **`5` byte**! |
| **2. Code point** | Mã số định danh một ký hiệu trong bảng chuẩn Unicode. | `'R'` là `U+0052`; `'ễ'` dựng sẵn là `U+1EC5`. |
| **3. Grapheme cluster** | Một "con chữ hoàn chỉnh" theo cảm nhận mắt người đọc. | Mắt người đọc `"Rễ"` là **2 chữ**, `"Đêm"` là **3 chữ**. |
| **4. Chuẩn dựng sẵn (NFC) vs Tổ hợp rời (NFD)** | Cùng chữ `"ễ"`, chuẩn **NFC** lưu bằng 1 code point dựng sẵn (`U+1EC5`), còn chuẩn **NFD** lưu thành 3 code point rời ghép lại (`e` + dấu mũ `◌̂` + dấu ngã `◌̃`)! | Hai chuỗi in ra màn hình giống hệt nhau từng pixel là `"Hạch Rễ"`, nhưng một bên `.size()` nhỏ hơn bên kia, và đem so `nameA == nameB` trả về **`false`**! |

**Định vị rõ phạm vi cho Bài 012:**
- Anh **chưa cần** viết bộ chuẩn hóa Unicode ở giai đoạn C++ nền tảng.
- Điều cốt tử cần nắm là bản chất: khi làm việc trên Windows + Visual Studio, nếu thấy `.size()` của chuỗi tiếng Việt lớn hơn số chữ cái, hoặc console in tiếng Việt bị vỡ ký tự, anh biết ngay nguyên nhân nằm ở **bảng mã (encoding UTF-8 vs code page của console)** và việc **`std::string` quản lý chuỗi ở mức byte thô**.

---

### 11. Cạm bẫy kiểu không dấu: Thảm họa `order.size() - 1` khi chuỗi rỗng!

Hàm `.size()` **không trả về kiểu `int`**, mà trả về `std::string::size_type` (tương đương `std::size_t` — **kiểu số nguyên KHÔNG DẤU**, chỉ biểu diễn được các số `>= 0`, tuyệt đối không có số âm!).

Hãy lần theo từng bước tai họa khi biểu thức `order.size() - 1` chạy lúc `order` đang rỗng `""`:
1. `order.size()` trả về giá trị `0` kiểu không dấu (`std::size_t`).
2. Số `1` được nâng lên cùng kiểu không dấu để thực hiện phép trừ `0 - 1`.
3. Vì kiểu không dấu không thể chứa `-1`, kết quả bị **cuộn vòng ngược (*unsigned underflow / wrap-around*)** lên số dương cực đại! Trên kiến trúc 64-bit, `0 - 1` biến thành **`18,446,744,073,709,551,615`**!
4. Nếu dùng con số khổng lồ này để kiểm tra độ dài hay truy cập bộ nhớ, chương trình sẽ chạy loạn hoặc crash ngay tức khắc!

**Hai quy tắc phòng vệ chuẩn C++20:**
- **Quy tắc 1 (Chắn rỗng trước khi trừ):** Chỉ thực hiện phép trừ `order.size() - 1` sau khi đã kiểm tra `if (!order.empty())`.
- **Quy tắc 2 (Ép kiểu tường minh từ Bài 006 khi so với giới hạn `int` nhỏ):** Khi kiểm tra giới hạn ngắn như `const int kMaxNodeNameBytes{24};`, hãy viết tường minh:
  ```cpp
  if (static_cast<int>(nodeName.size()) > kMaxNodeNameBytes) {
      // Quá giới hạn độ dài cho phép
  }
  ```
  Cách này giúp tránh cảnh báo trộn số có dấu / không dấu (`signed/unsigned mismatch` dưới cờ `/W4` của MSVC hoặc `-Wall -Wextra` của GCC/Clang).

#### ⏸️ Trạm tự kiểm Chặng 2 (30 giây)
1. Với `std::string s{"   "};` (3 dấu cách), `s.empty()` và `s.size()` trả về giá trị gì?
2. Với `std::string s{};`, biểu thức `(s.size() - 1 > 100)` cho kết quả `true` hay `false`? Vì sao?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 2</summary>

1. `s.empty()` trả về **`false`**, còn `s.size()` trả về **`3`** (vì mỗi dấu cách `' '` là 1 byte ký tự thật có mã ASCII `32`).
2. Cho kết quả **`true`**! Vì `s.size()` có kiểu không dấu `std::size_t`, phép `0 - 1` bị cuộn ngược (*wrap-around*) thành số dương khổng lồ (`18,446,744,073,709,551,615` trên hệ 64-bit), chắc chắn lớn hơn `100`.
</details>

---

# CHẶNG 3 — PHẦN II-B. BIẾN ĐỔI CHUỖI, `std::to_string`, QUY TẮC NỐI `+` & SO SÁNH

### 12. Ghép chuỗi, `std::to_string(x)` và Bẫy dịch con trỏ `"HP: " + duplioHp`

Trước hết, hãy nhìn cách toán tử `+` hoạt động theo kiểu dữ liệu (*Operator Overloading* — Nạp chồng toán tử):
```cpp
int totalTheiti{10 + 5};                         // Cộng số học -> int 15
std::string sectorCode{std::string{"10"} + "5"}; // Nối văn bản -> std::string "105"
```

Thế nhưng, khi anh muốn ghép **văn bản** với **một biến số** (ví dụ `int duplioHp{35};` để lưu vào biến nhật ký `logLine`), C++ đặt ra ranh giới kiểu cực kỳ nghiêm ngặt:

#### A. Bẫy chết người 1: `"HP: " + duplioHp` (Dịch con trỏ — KHÔNG PHẢI nối chuỗi!)
```cpp
int duplioHp{35};
// ❌ THẢM HỌA NGẦM:
// "HP: " có kiểu const char[5] -> thoái hóa thành con trỏ địa chỉ const char*.
// Phép (const char* + 35) KHÔNG nối số 35 vào chuỗi, mà ra lệnh:
// "Hãy nhảy địa chỉ bộ nhớ đi 35 byte tính từ chữ 'H' rồi đọc rác ở đó!"
```
Nếu `duplioHp` bằng `2`, `"HP: " + 2` cho ra chuỗi cụt `": "`. Nếu `duplioHp` bằng `35`, con trỏ nhảy thẳng ra ngoài mảng `"HP: "` sang vùng nhớ bất hợp pháp (*Undefined Behavior*) — in ra ký tự ma quái hoặc làm sập game!

#### B. Bẫy 2: `std::string{"HP: "} + duplioHp` (Lỗi biên dịch!)
Thư viện chuẩn C++ cố ý **không** định nghĩa phép `std::string + int` (để tránh nhập nhằng giữa việc người lập trình muốn nối mã ASCII hay muốn chuyển con số thành chữ số thập phân). Viết dòng này trình biên dịch sẽ báo lỗi đỏ ngay.

#### C. Giải pháp chuẩn: `std::to_string(x)` (Thuộc `<string>`)
```cpp
int duplioHp{35};
std::string hudBadge{"Duplio HP: " + std::to_string(duplioHp)};
// -> hudBadge = "Duplio HP: 35", còn biến gốc duplioHp VẪN LÀ số int 35!
```
**Ba bản chất cốt lõi của `std::to_string(x)`:**
1. Nhận giá trị số (`int`, `long`, `double`...), tạo và trả về **một đối tượng `std::string` tạm mới** biểu diễn các chữ số của giá trị đó (`35` → `"35"`).
2. **Không hề làm thay đổi kiểu hay giá trị** của biến số gốc `duplioHp`.
3. **Khi nào KHÔNG cần gọi `std::to_string`?** Khi anh chỉ muốn **in trực tiếp ra màn hình** qua `std::cout` mà không cần cất vào biến `std::string`:
   ```cpp
   // ✅ Nhanh, gọn, không tốn bộ nhớ tạo chuỗi tạm:
   std::cout << "Duplio HP: " << duplioHp << '\n';
   ```
   Chỉ dùng `std::to_string()` khi anh thực sự cần **tạo/lưu/trả về một chuỗi `std::string`** (như gom Combat Log, trả chuỗi từ hàm, ghép thông điệp UI).

---

### 13. Phân biệt rạch ròi 4 phép biến đổi chuỗi: `+`, `+=`, `=`, và `.clear()`

```cpp
std::string unit{"Duplio"};
std::string scoutLabel{unit + "-Scout"}; // 1. Tạo chuỗi mới "Duplio-Scout"; unit gốc VẪN LÀ "Duplio"!

unit += "_Alpha";                        // 2. Nối bồi vào đuôi chính đối tượng unit -> "Duplio_Alpha"
unit = "Devouka_Elder";                  // 3. Xóa sạch chữ cũ của unit, ghi đè thành "Devouka_Elder"
unit.clear();                            // 4. Đưa unit về chuỗi rỗng "" (unit.empty() == true)
```

| Thao tác | Tác động lên biến `a` | Ứng dụng điển hình trong *Prototype of Devourer* |
| :--- | :--- | :--- |
| `a + b` | **Không đổi `a`** (sinh chuỗi kết quả mới) | Tạo dòng thông báo tạm (`"Node: " + nodeName`) mà không làm bẩn tên gốc `nodeName`. |
| `a += b` | **Bồi thêm `b` vào đuôi `a`** | Tích lũy từng sự kiện chạm trán đèn pha `Invader` vào Nhật ký đêm (*Night Patrol Log*). |
| `a = b` | **Ghi đè toàn bộ nội dung `a`** | Chuyển trạng thái của `Duplio` từ `"Hidden"` sang `"Exposed"`. |
| `a.clear()` | **Xóa rỗng `a` về `""`** | Xóa sạch bộ đệm lệnh hoặc làm trống bảng log khi ấp cá thể `Duplio` mới. |

---

### 14. Quy tắc 2 Điều kiện Vàng khi nối chuỗi bằng `+` & Thứ tự kết hợp Trái sang Phải

Từ Mục 02 và Mục 12, anh có thể gói gọn toàn bộ luật nối chuỗi bằng dấu `+` trong C++ vào **đúng 2 điều kiện bắt buộc**:

> [!IMPORTANT]
> **Quy tắc 2 Điều kiện Vàng khi dùng dấu `+` để ghép văn bản:**
> 1. **Điều kiện về kiểu văn bản:** Mọi biến số (`int`, `double`...) tham gia phép ghép đều phải bọc qua `std::to_string(...)` trước (vì `std::string + int` lỗi biên dịch, còn `"..." + int` dính bẫy dịch con trỏ).
> 2. **Điều kiện ở phép `+` đầu tiên (tính từ TRÁI sang PHẢI):** Ở cặp toán hạng của dấu `+` đầu tiên bên trái, **bắt buộc ít nhất 1 trong 2 vế phải đã mang kiểu `std::string`** (không được để cả 2 vế đầu tiên cùng là hằng `"..."` kiểu `const char[]`).

Hãy truy vết từng dòng code dưới đây để thấy sức mạnh của quy tắc 2 điều kiện này:

```cpp
const std::string nodeCode{"N04"};
const int theitiCount{6};

// ❌ LỖI BIÊN DỊCH 1: Vi phạm Điều kiện 2 ("Root " và "Sector" đều là const char[])
// std::string bad1{"Root " + "Sector"};

// ❌ LỖI BIÊN DỊCH 2 (Cực dễ sập bẫy!): Dù phía sau có biến std::string 'nodeCode', VẪN LỖI!
// Lý do: Toán tử + kết hợp từ TRÁI SANG PHẢI -> máy tính ("Root " + "Sector ") trước tiên,
// mà ở phép + đầu tiên này cả hai vế đều là const char[]!
// std::string bad2{"Root " + "Sector " + nodeCode};

// ✅ HỢP LỆ 1: Vế trái đầu tiên là biến std::string 'nodeCode' -> kết quả phép + thứ nhất là
// một std::string tạm -> cộng tiếp với " | Theiti: " -> cộng tiếp với std::to_string(theitiCount)!
std::string good1{nodeCode + " | Theiti: " + std::to_string(theitiCount)};

// ✅ HỢP LỆ 2: Nếu mở đầu bằng chữ cố định, bọc vế đầu bằng std::string{...}
std::string good2{std::string{"[Node] "} + "Sector " + nodeCode};

// ✅ HỢP LỆ 3 (Mẹo C/C++): Hai string literal đặt cạnh nhau KHÔNG CÓ DẤU +
// Trình biên dịch tự dán chúng thành một literal duy nhất "[Node] Sector " ngay lúc dịch mã!
std::string good3{"[Node] " "Sector " + nodeCode};
```

---

### 15. So sánh bằng `==` và khác `!=` — Khớp nghiêm ngặt từng byte

`a == b` trả về `true` khi và chỉ khi hai chuỗi **có cùng `.size()` và khớp từng byte một ở mọi vị trí**:
```cpp
std::string order{"hide"};

order == "Hide";  // false ('h' mã 104 != 'H' mã 72)
order == "hide "; // false (4 byte != 5 byte do dư dấu cách ở cuối)
order == "hide";  // true
```
Ở Bài 012, ta chủ đích áp dụng **khớp chính xác (*Exact Matching*)**: hành vi minh bạch 100%, không đoán mò ý người chơi, cực dễ kiểm thử đúng/sai.

---

### 16. So sánh thứ tự `<`, `>`, `<=`, `>=` và Cạm bẫy "Con số mặc áo chuỗi"

`std::string` so sánh thứ tự theo **quy tắc từ điển dựa trên mã số byte từ trái sang phải (*Lexicographical comparison*)**:
- So `"devouka"` với `"duplio"`: vị trí `0` cùng là `'d'`; sang vị trí `1`, `'e'` (mã `101`) < `'u'` (mã `117`) → kết luận ngay `"devouka" < "duplio"` là **`true`**.
- **Cạm bẫy kinh điển khi cất con số dưới dạng chuỗi rồi đem so lớn/bé:**
  ```cpp
  std::string nodeA{"Node10"};
  std::string nodeB{"Node2"};
  bool isSmaller{nodeA < nodeB}; // KẾT QUẢ RA TRUE ("Node10" NHỎ HƠN "Node2")!!
  ```
  **Giải phẫu tại sao:** 4 byte đầu `"Node"` giống hệt nhau. Đến vị trí chỉ số `4`, máy đem ký tự `'1'` (mã ASCII `49`) so với ký tự `'2'` (mã ASCII `50`). Vì `49 < 50`, máy chốt ngay `"Node10" < "Node2"` mà không cần nhìn tới ký tự `'0'` đứng sau! Tương tự, `"9" > "100"` cho kết quả **`true`**!
- Ngoài ra, so sánh `<` trên `std::string` chỉ so giá trị mã byte chứ **không hiểu thứ tự bảng chữ cái tiếng Việt** (các chữ có dấu mang mã Unicode lớn hơn chữ không dấu nên `"Ánh Sáng"` lại bị xếp sau `"Zebra"`).

> [!CAUTION]
> **Nguyên tắc thiết kế dữ liệu:** Mọi đại lượng dùng để đo đếm, tính sát thương `Invader`, kiểm tra bán kính `MyceliumNode` hay so cấp độ đột biến `Theiti` **bắt buộc lưu bằng kiểu số (`int` / `double`)**. `std::string` chỉ dùng để định danh, hiển thị và khớp mẫu văn bản!

---

### 17. Mở rộng nhận biết: Truy cập ký tự đơn theo chỉ số `order[i]`

Một chuỗi có độ dài `N` (`order.size() == N`) đánh chỉ số các byte từ **`0` đến `N - 1`**:
```cpp
std::string order{"hide"};
// order[0] -> 'h' | order[1] -> 'i' | order[2] -> 'd' | order[3] -> 'e'
```
- **Luật sắt về an toàn bộ nhớ:** Khi `order` là chuỗi rỗng `""` (`size() == 0`), **không tồn tại cả phần tử `order[0]`**! Đọc `order[0]` lúc chuỗi rỗng gây *Undefined Behavior*. Luôn chắn `!order.empty()` trước khi chạm vào chỉ số `0`:
  ```cpp
  if (!order.empty()) {
      char firstChar{order[0]};
      std::cout << firstChar << '\n';
  }
  ```
  *(Hàm `order.at(0)` có tự kiểm biên và ném ngoại lệ `std::out_of_range`, nhưng cơ chế exception chưa thuộc phạm vi bài này; kỹ năng làm chủ chỉ số và biên mảng sẽ được rèn chuyên sâu ở **Bài 017 — `std::vector`**).*

#### ⏸️ Trạm tự kiểm Chặng 3 (30 giây)
1. Cho `int shards{4}; std::string tag{"Theiti"};`. Dòng nào dưới đây hợp lệ, dòng nào lỗi/nguy hiểm?
   - Dòng A: `std::string s1{"Shards: " + shards};`
   - Dòng B: `std::string s2{"[" + tag + "] Shards: " + std::to_string(shards)};`
   - Dòng C: `std::string s3{"[" + "Node] " + tag};`
2. Biểu thức `(std::string{"Wave9"} > std::string{"Wave25"})` trả về `true` hay `false`?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 3</summary>

1. - **Dòng A:** ⚠️ **Cực kỳ nguy hiểm** — dính bẫy dịch con trỏ `const char* + int` (nhảy đi 4 byte trong mảng `"Shards: "` ra kết quả `"ds: "`, nếu `shards` lớn sẽ đọc tràn bộ nhớ rác!).
   - **Dòng B:** ✅ **Hợp lệ chuẩn xác!** Ở phép `+` đầu tiên từ trái sang phải (`"[" + tag`), vế phải `tag` đã là `std::string`, và biến số `shards` đã bọc qua `std::to_string(shards)`.
   - **Dòng C:** ❌ **Lỗi biên dịch!** Phép `+` đầu tiên bên trái là `"[" + "Node] "` — cả hai vế đều là `const char[]`.
2. Trả về **`true`**! Vì 4 ký tự đầu `"Wave"` bằng nhau, đến ký tự thứ 5 thì `'9'` (mã `57`) > `'2'` (mã `50`).
</details>

---

# CHẶNG 4 — PHẦN III. GIẢI PHẪU `std::getline` & CƠ CHẾ LUỒNG NHẬP (`STREAM`)

### 18. Vì sao đọc văn bản trong game không thể chỉ đọc "tới khoảng trắng"?

Giả sử người chơi đặt tên hạch rễ là `"Root Sector 04"` hoặc gõ câu lệnh điều khiển `Duplio` gồm 2 từ là `"harvest theiti"`. Nếu dùng toán tử đọc tách từ `>>` (`std::cin >> order`), nó gặp dấu cách đầu tiên là dừng lại ngay: chỉ nhặt được chữ `"harvest"`, cắt rơi mất chữ `"theiti"`, và tệ hơn cả là **chữ `"theiti"` bị bỏ lại trong bộ đệm bàn phím sẽ tự động tràn sang lượt nhập kế tiếp** làm loạn toàn bộ luồng điều khiển!

Để thu nhận trọn vẹn một dòng văn bản (bao gồm mọi khoảng trắng bên trong), công cụ chuẩn mực của C++ là `std::getline`.

---

### 19. Mô hình Luồng (`Stream`) và cú pháp `std::getline`

```cpp
#include <iostream>
#include <string>

int main() {
    std::string nodeName{};
    std::cout << "Enter MyceliumNode name: ";
    std::getline(std::cin, nodeName);
    std::cout << "Connected: [" << nodeName << "]\n";
}
```

- **Stream (Luồng ký tự):** Hãy hình dung `std::cin` là **một đường ống dẫn từng byte ký tự xếp hàng nối đuôi nhau** chảy từ nguồn nhập vào chương trình. Khi chạy trực tiếp trên cửa sổ terminal, đầu ống nối với bàn phím; khi chạy kiểm thử tự động (*automated test*), đầu ống có thể nối với một file kịch bản `.txt` mà code C++ của anh không cần sửa một dòng nào!
- `std::getline(std::cin, nodeName)`: rút tuần tự các ký tự từ đường ống `std::cin` nạp vào đối tượng `nodeName` cho tới khi chạm ký tự ngắt dòng mặc định là **`'\n'` (*newline* — sinh ra khi nhấn phím `Enter`)**.

---

### 20. Truy vết từng byte khoảnh khắc người chơi nhấn phím `Enter` (`'\n'`)

Người chơi gõ `Root 04` rồi nhấn `Enter`. Bên trong bộ đệm đường ống `std::cin` lúc này có dãy 8 byte:

```text
Bộ đệm std::cin trước khi đọc:  [ 'R' ][ 'o' ][ 'o' ][ 't' ][ ' ' ][ '0' ][ '4' ][ '\n' ]
                                                                                   ▲
                                                                     Ký tự ngắt dòng (Delimiter)
```

Khi `std::getline(std::cin, nodeName)` chạy, nó thực hiện chính xác **3 thao tác liên hoàn**:
1. **Chép nội dung:** Rút toàn bộ 7 ký tự đứng trước `'\n'` nạp vào `nodeName` (`"Root 04"`).
2. **Tiêu thụ luôn `'\n'`:** Rút bỏ ký tự `'\n'` ra khỏi đường ống `std::cin` để đường ống sạch sẽ cho câu lệnh đọc kế tiếp.
3. **Không nhét `'\n'` vào chuỗi đích:** `nodeName` chỉ chứa `"Root 04"` (`nodeName.size() == 7`), tuyệt đối không bị dính đuôi xuống dòng ngầm ở cuối.

---

### 21. `std::getline` giữ nguyên mọi khoảng trắng & Kỹ thuật soi bằng ngoặc vuông `[...]`

`std::getline` vận chuyển trung thực tuyệt đối từng phím người chơi đã gõ — **không tự cắt dấu cách thừa ở đầu, ở giữa hay ở cuối dòng**:
- Gõ `"  Root 04  "` → `nodeName` chứa đúng `"  Root 04  "` (`size() == 11`).
- Gõ `"hide "` (vô tình chạm phím Space trước khi bấm `Enter`) → `order` chứa `"hide "` (`size() == 5`) → đem so `order == "hide"` chắc chắn ra **`false`**!

> [!TIP]
> **Mẹo debug thực chiến:** Mỗi khi in chuỗi nhập từ người chơi ra log kiểm tra, hãy luôn kẹp nó trong cặp ngoặc vuông `[...]`:
> `std::cout << "Order: [" << order << "]\n";`
> Nếu in trơn `Order: hide `, mắt thường không thể nhìn thấy dấu cách thừa ở đuôi; nhưng in `Order: [hide ]` thì thủ phạm lộ diện ngay trong 1 giây!

---

### 22. `std::getline` GHI ĐÈ hoàn toàn chứ không nối đuôi vào nội dung cũ

```cpp
std::string activeNode{"Fallback_Mycelium_01"};
std::getline(std::cin, activeNode); // Người chơi gõ: Deep Cavern Node [Enter]
```
Ngay khi bắt đầu đọc dòng mới, `std::getline` **xóa sạch nội dung cũ `"Fallback_Mycelium_01"`** của biến đích rồi mới điền ký tự mới vào. Thậm chí nếu người chơi **chỉ bấm thẳng phím `Enter` trống**, `"Fallback_Mycelium_01"` cũng bị xóa sạch để trở thành chuỗi rỗng `""`!

---

### 23. Phân biệt sống còn: "Dòng rỗng" khác hẳn "Đọc luồng thất bại (EOF)"

Rất nhiều lập trình viên mới nhầm tưởng người chơi bấm `Enter` trống là "đọc thất bại". Không phải! Đây là **hai tầng sự kiện hoàn toàn tách biệt**:

| Kịch bản xảy ra trên luồng `std::cin` | Biểu thức `bool(std::getline(std::cin, order))` | Giá trị `order` sau lệnh | Bản chất kỹ thuật |
| :--- | :--- | :--- | :--- |
| 1. Người chơi bấm thẳng `Enter` | **`true` (Đọc thành công!)** | `""` (`order.empty() == true`) | Đường ống đang mở khỏe mạnh; máy đọc thành công một dòng dài 0 byte và đã tiêu thụ `'\n'`. |
| 2. Người chơi gõ `hide` + `Enter` | **`true` (Đọc thành công!)** | `"hide"` | Đọc dòng bình thường. |
| 3. File kịch bản test kết thúc ngay sau chữ `hide` (không có `\n` cuối file) | **`true` (Đọc thành công dòng cuối!)** | `"hide"` | Gom nốt các ký tự cuối cùng trước khi chạm đáy file. |
| 4. Đường ống đã đóng / cạn sạch ngay từ đầu lượt đọc (nhấn `Ctrl+Z` + `Enter` trên Windows, `Ctrl+D` trên Linux, hoặc file test đã hết sạch từ dòng trước) | **`false` (Đọc THẤT BẠI — EOF!)** | Không có dòng mới hợp lệ | **EOF (*End Of File*) / Input Unavailable** — không còn bất kỳ tín hiệu nào để đọc! |

Vì vậy, mẫu code đọc dòng chuẩn công nghiệp luôn tách **2 cổng bảo vệ theo thứ tự**:
```cpp
// Cổng 1 (Tầng đường ống hệ thống): Liệu có đọc được một dòng từ luồng không?
if (!std::getline(std::cin, order)) {
    std::cout << "Signal lost: input unavailable (EOF)\n";
    return 0;
}

// Cổng 2 (Tầng nội dung gameplay): Dòng đọc thành công đó có bị bỏ trống không?
if (order.empty()) {
    std::cout << "Empty order: Duplio holds current position\n";
}
```
*(Cơ chế các cờ trạng thái bên trong stream như `eofbit`, `failbit` và cách khôi phục luồng khi nhập sai sẽ được mổ xẻ toàn diện ngay ở **Bài 013**).*

---

### 24. Giải phẫu cạm bẫy kinh điển nhất C++: Trộn `std::cin >>` ngay trước `std::getline`

Hãy xem đoạn code gây hoang mang cho hàng triệu người học C++ khi kết hợp nhập một con số rồi nhập một dòng chữ:

```cpp
int sectorDepth{};
std::string nodeName{};

std::cin >> sectorDepth;          // Người chơi gõ: 4 [Enter]
std::getline(std::cin, nodeName); // BỊ TRÔI QUA NGAY LẬP TỨC, không dừng chờ gõ tên Node!
```

**Truy vết bên trong đường ống `std::cin` để thấy rõ thủ phạm:**
1. Người chơi gõ `4` rồi nhấn `Enter` → đường ống `std::cin` chứa `[ '4' ][ '\n' ]`.
2. Toán tử `std::cin >> sectorDepth` chỉ rút đúng chữ số `'4'` ra chuyển thành số `4`, rồi **bỏ mặc ký tự `'\n'` nằm chình ình ngay đầu đường ống**!
3. Ngay dòng sau, `std::getline(std::cin, nodeName)` nhìn vào đầu ống thấy ngay `'\n'`! Theo đúng hợp đồng 3 bước ở Mục 20, nó hiểu ngay *"À, trước dấu `'\n'` này không có ký tự nào cả!"* → nó rút bỏ `'\n'`, gán `nodeName = ""` và đi tiếp luôn!
4. **Kết luận quan trọng:** `std::getline` không hề bị lỗi — nó làm đúng 100% thiết kế của nó. Trong phạm vi Bài 012, ta dùng đồng nhất `std::getline` cho mọi lượt nhập nên đường ống luôn sạch `'\n'`. Ngay ở **Bài 013**, anh sẽ học cách dọn sạch bộ đệm khi phải làm việc với nhập số!

#### ⏸️ Trạm tự kiểm Chặng 4 (30 giây)
1. Biến `std::string cmd{"hide"};`. Lượt tiếp theo gọi `std::getline(std::cin, cmd);` và người chơi chỉ nhấn thẳng phím `Enter`. Sau lệnh đó `cmd` chứa gì và biểu thức `std::getline` vừa rồi trả về `true` hay `false`?
2. Tại sao sau `std::cin >> hp;`, lệnh `std::getline(std::cin, name);` kế tiếp lại không dừng chờ người chơi gõ chữ?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 4</summary>

1. `cmd` bị ghi đè thành chuỗi rỗng **`""`** (mất chữ `"hide"` cũ), và `std::getline` trả về **`true`** (đọc thành công một dòng rỗng, không phải EOF).
2. Vì khi người chơi gõ số rồi bấm `Enter`, `std::cin >> hp` chỉ rút con số ra khỏi luồng và **để sót lại ký tự `'\n'` ngay đầu bộ đệm**. `std::getline` chạy ngay sau đó gặp luôn `'\n'` đầu ống nên tiêu thụ nó và kết thúc ngay với chuỗi rỗng `""`.
</details>

---

# CHẶNG 5 — PHẦN IV. KIẾN TRÚC BỘ XỬ LÝ LỆNH 3 TẦNG & 4 MẪU GAMEPLAY THỰC CHIẾN

### 25. Đọc được chữ chưa phải là hiểu lệnh: Kiến trúc tách 3 tầng trách nhiệm

Nếu nhồi chung việc đọc `std::cin`, so sánh chuỗi lệnh, kiểm tra máu `Duplio` và cộng mảnh `Theiti` vào một khối `main()` khổng lồ, chỉ cần thêm 2–3 lệnh mới là code biến thành "mì ống" không thể bảo trì.

Hãy rèn tư duy kiến trúc phần mềm game bằng cách tách rõ **3 tầng độc lập**:

```mermaid
flowchart LR
    T1["Tầng 1: Input (Thu nhận)<br/>Đọc std::getline, chắn EOF"] -->|"std::string order"| T2["Tầng 2: Interpretation (Diễn giải)<br/>Phân loại: Empty / Lệnh hợp lệ / Unknown"]
    T2 -->|"Hành động đã xác thực"| T3["Tầng 3: Action (Thực thi Gameplay)<br/>Kiểm điều kiện HP, sức chứa -> Cập nhật Theiti"]
```

| Tầng | Tên trách nhiệm | Nhiệm vụ duy nhất | Ví dụ trong *Prototype of Devourer* |
| :--- | :--- | :--- | :--- |
| **Tầng 1** | **Input (Thu nhận)** | Làm việc với đường ống `std::cin`, nhận nguyên dòng, bắt lỗi mất luồng `EOF`. | `if (!std::getline(std::cin, rawOrder))` |
| **Tầng 2** | **Interpretation (Diễn giải)** | Nhận `std::string`, đối chiếu quy tắc khớp để phân loại: *Rỗng*, *Lệnh nào*, hay *Lệnh lạ*. | Hàm thuần `DescribeDuplioOrder(rawOrder)` |
| **Tầng 3** | **Action (Thực thi Gameplay)** | Kiểm tra bất biến trạng thái (`duplioHp > 0 && carriedTheiti < maxCap`) rồi mới biến đổi dữ liệu. | Hàm `ExecuteDuplioOrder(...)` |

---

### 26. Exact Matching vs Normalization: Tư duy phản biện chọn chính sách dữ liệu

- **Exact Matching (Khớp tuyệt đối):** Chỉ `"hide"` mới khớp `"hide"`; `"HIDE"` hay `"hide "` đều bị từ chối.
- **Normalization (Chuẩn hóa trước khi xử lý):** Ví dụ cắt khoảng trắng thừa ở hai đầu (*trim*) hoặc hạ chữ HOA tiếng Anh xuống chữ thường (*lowercase*) để người chơi lỡ bật Caps Lock gõ `"HIDE"` vẫn hiểu.

> [!NOTE]
> **Tư duy phản biện của người thiết kế game:** Không bao giờ áp một hàm "làm sạch chuỗi" một cách mù quáng lên mọi dữ liệu trong game! Mỗi trường văn bản trong *Prototype of Devourer* đòi hỏi chính sách riêng:
> - **Lệnh điều khiển chiến thuật (`duplioOrder`):** Về sau khi làm UI hoàn chỉnh, cắt dấu cách hai đầu + hạ chữ thường ASCII là hợp lý để người chơi đỡ ức chế. *(Ở Bài 012 ta giữ Exact Matching để nắm vững quy tắc nền và kiểm thử chính xác từng byte).*
> - **Định danh Hạch Rễ do người chơi đặt (`nodeCustomName`):** Có thể cắt dấu cách thừa ở hai đầu, nhưng **tuyệt đối không tự ý hạ hết xuống chữ thường** — người chơi đặt `"Devouka Sanctum IV"` mà game tự sửa thành `"devouka sanctum iv"` là phá hỏng cảm xúc của họ!
> - **Hạt giống bản đồ Đột biến (`theitiWorldSeed`):** Trong cơ chế Rogue-lite, `"Theiti_09"` và `"theiti_09 "` sinh ra hai bản đồ hang động hoàn toàn khác nhau — giữ nguyên từng byte chính xác lại là tính năng!

---

### 27. Phễu phân loại 4 nhánh chuẩn mực (`Empty` → `Action 1` → `Action 2` → `Unknown`)

```cpp
if (order.empty()) {
    // Nhánh 1: Chưa phát lệnh (chỉ chạm Enter) -> Giữ nguyên vị trí ẩn nấp
} else if (order == kOrderHarvest) {
    // Nhánh 2: Lệnh hợp lệ 1 ("harvest theiti")
} else if (order == kOrderHide) {
    // Nhánh 3: Lệnh hợp lệ 2 ("hide")
} else {
    // Nhánh 4: Có gõ chữ nhưng không thuộc tập lệnh hỗ trợ (Unknown)
}
```

**Vì sao bắt buộc tách riêng `Empty` (Nhánh 1) khỏi `Unknown` (Nhánh 4)?**
- **Empty (`""`):** Người chơi chưa ra quyết định (hoặc nhấn nhầm `Enter`). Phản hồi đúng là nhắc nhẹ *"Chưa nhập lệnh, `Duplio` tiếp tục ẩn nấp"*.
- **Unknown (vd `"harvst theiti"` hoặc `"attack"`):** Người chơi **có chủ đích ra lệnh** nhưng gõ trượt phím hoặc gọi hành động chưa mở khóa. In rõ `"Unknown spore order: [" + order + "]"` giúp người chơi nhìn thấy ngay chữ mình vừa gõ sai để gõ lại!

---

### 28. Bẫy tư duy phủ định trong nhánh `else` (Nối trực tiếp Bài 009)

Đây là lỗi thiết kế cực kỳ nguy hiểm (và rất hay xuất hiện trong code do AI sinh vội nếu anh không review kỹ):

```cpp
// ❌ LỖI THIẾT KẾ CHẾT NGƯỜI TRONG GAME STEALTH SURVIVAL:
if (order == "hide") {
    std::cout << "Duplio an minh vao bong toi.\n";
} else {
    std::cout << "Duplio lao ra ngoai vung re thu thap Theiti!\n"; // THẢM HỌA!
}
```

- Theo luật phủ định (Bài 009), nhánh `else` chạy khi `order != "hide"`.
- Tập hợp `order != "hide"` chứa `"harvest theiti"`, nhưng chứa luôn cả **`""` (bấm nhầm Enter)**, **`"hlde"` (gõ trượt phím khi đang cuống trước đèn pha `Invader`!)**, **`"hide "` (dư dấu cách)**, **`"status"`**!
- Hậu quả: Người chơi đang hoảng loạn gõ `"hlde"` để trốn chùm đèn pha quét của `Invader`, game lại kích hoạt nhánh `else` đẩy `Duplio` lao thẳng ra vùng sáng chịu chết!
- **Bất biến thiết kế (*Design Invariant*):** Mọi hành động làm thay đổi trạng thái gameplay đều phải nằm dưới `if / else if (order == ...)` tường minh. Nhánh `else` cuối cùng **chỉ được phép từ chối lệnh lạ và bảo toàn nguyên vẹn trạng thái hiện tại**.

---

### 29. Bốn mẫu cấu trúc chuỗi thực chiến trong *Prototype of Devourer*

#### Mẫu 1 — Tra cứu Chi phí Đột biến từ Mã Gen Bào tử (`Theiti` Mutation Registry)
```cpp
int GetMutationTheitiCost(std::string mutationId) {
    if (mutationId.empty()) {
        return -1; // Mã lỗi: chưa chọn nhánh đột biến nào
    } else if (mutationId == "mut_root_mobility") {
        return 25; // Tiến hóa khả năng bứng rễ di chuyển chậm cho Devouka
    } else if (mutationId == "mut_spore_carapace") {
        return 15; // Vỏ bào tử giảm sát thương đạn Invader cho Duplio
    } else {
        return 0;  // Mã đột biến không tồn tại trong hệ gen
    }
}
```

#### Mẫu 2 — Cổng điều kiện kép kết hợp Chuỗi & Chỉ số (`MyceliumNode` Network Gate)
Kết hợp so sánh chuỗi `==` (Bài 012) với toán tử logic `&&`, `||` và so sánh ngưỡng `>=` (Bài 007, 009):
```cpp
bool CanEstablishMyceliumLink(std::string nodeState, std::string overrideCode, int storedBiomass) {
    const bool readyByBiomass{nodeState == "stabilized" && storedBiomass >= 30};
    const bool emergencyRootSurge{overrideCode == "theiti resonance"};
    return readyByBiomass || emergencyRootSurge;
}
```

#### Mẫu 3 — Tích lũy Nhật ký Trinh sát Đêm bằng `+=` và `std::to_string` (Night Patrol Log)
Gom nhiều biến cố xảy ra trong một nhịp trinh sát của `Duplio` thành một chuỗi báo cáo hoàn chỉnh:
```cpp
std::string BuildDuplioEncounterLog(std::string invaderUnit, int damageTaken, int remainingHp) {
    std::string log{
        "[Cham tran] Phat hien " + invaderUnit +
        " | Sat thuong nhan: " + std::to_string(damageTaken) + "\n"
    };
    if (damageTaken > 0) {
        log += " -> Mang bao tu cua Duplio bi chay xem boi hoa luc Invader!\n";
    }
    if (remainingHp <= 10) {
        log += " -> [BAO DONG SINH HOC] HP con " + std::to_string(remainingHp) +
               " - Rut ve vung phu song MyceliumNode ngay!\n";
    }
    return log;
}
```

#### Mẫu 4 — Bộ lọc kiểm duyệt Đặt tên Hạch Rễ Lưu Trữ (Save Node Validator)
```cpp
std::string ValidateMyceliumArchiveName(std::string archiveName) {
    const int kMaxBytes{24};
    if (archiveName.empty()) {
        return "Loi: Dinh danh MyceliumNode khong duoc de trong.";
    } else if (static_cast<int>(archiveName.size()) > kMaxBytes) {
        return "Loi: Dinh danh vuot qua khung hien thi HUD (toi da 24 byte).";
    } else if (archiveName == "core_hive" || archiveName == "autosave") {
        return "Loi: Dinh danh nay danh rieng cho he thong re trung tam.";
    } else {
        return "OK";
    }
}
```

---

### 30. Hai mở rộng kỹ thuật đáng giá để nhìn xa hơn

1. **Cách bắt luôn chuỗi "chỉ toàn dấu cách hoặc Tab" mà chưa cần vòng lặp (Bài 014):**
   Ở Mục 09, ta biết `"   ".empty()` trả về `false`. Nếu muốn chặn luôn tên hạch rễ chỉ toàn khoảng trắng ngay từ Bài 012, `std::string` cung cấp sẵn hàm tìm kiếm:
   ```cpp
   const bool isBlankOrWhitespace{
       nodeName.find_first_not_of(" \t") == std::string::npos
   };
   ```
   - `find_first_not_of(" \t")` quét tìm vị trí đầu tiên chứa ký tự **khác** dấu cách `' '` và **khác** phím Tab `'\t'`.
   - Nếu không tìm thấy chữ nào (chuỗi là `""`, `" "`, `"   "`, `"\t\t"`), hàm trả về hằng số đặc biệt `std::string::npos` (*no position*), làm `isBlankOrWhitespace` bằng `true`!

2. **Vì sao Bài 012 chưa tự chẻ lệnh đa tham số kiểu `"harvest 15 sector_04"`?**
   Một lệnh ghép nhiều mảnh như `"harvest 15"` đòi hỏi 3 lớp kỹ thuật nối tiếp: tách chuỗi thành từng token theo khoảng trắng, chuyển `"15"` sang số `int` kèm bắt lỗi khi người chơi gõ `"harvest abc"`, và kiểm tra miền giá trị âm/vượt trần. Lộ trình `POA96` chia rất chắc từng bậc: Bài 012 làm chủ **đọc dòng & phân loại lệnh nguyên khối**, Bài 013 làm chủ **nhập số & bắt lỗi trạng thái stream**, Bài 014–016 ghép vào **vòng lặp chiến dịch có kết thúc**.

#### ⏸️ Trạm tự kiểm Chặng 5 (30 giây)
1. Vì sao trong game có 2 lệnh `"hide"` và `"harvest theiti"`, ta không được viết `if (order == "hide") { ... } else { /* chạy harvest theiti */ }`?
2. Với `std::string s{" \t  "};`, biểu thức `s.find_first_not_of(" \t") == std::string::npos` trả về `true` hay `false`?

<details>
<summary>👉 Mở đối chiếu đáp án Chặng 5</summary>

1. Vì nhánh `else` gom **mọi chuỗi khác `"hide"`** — bao gồm cả dòng rỗng `""` (bấm nhầm `Enter`) và mọi lỗi gõ trượt phím như `"hlde"`, biến lỗi thao tác của người chơi thành hành động lao ra ngoài thu hoạch `Theiti` đầy rủi ro.
2. Trả về **`true`**, vì trong chuỗi `s` chỉ có dấu cách `' '` và Tab `'\t'`, không có bất kỳ ký tự nào khác hai ký tự đó nên hàm trả về `std::string::npos`.
</details>

---

# CHẶNG 6 — PHẦN V. DEVOURER LAB: TỪ DIỄN GIẢI THUẦN ĐẾN TÁC ĐỘNG GAMEPLAY

> [!NOTE]
> Cả 2 chương trình Lab dưới đây đều viết bằng **100% Standard C++20**, đã được biên dịch kiểm chứng thực tế với cờ nghiêm ngặt nhất `g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror` (0 lỗi, 0 cảnh báo) và chạy kiểm thử qua các ca biên.

### 31A. Bản Lab 1 (Chuẩn kiến trúc Tầng 1 + Tầng 2) — `Mycelium Order Interpreter v0.1`

**Đặc tả yêu cầu:**
1. Thu nhận định danh `MyceliumNode` bằng `std::getline` (bảo toàn khoảng trắng bên trong); chắn lỗi cạn luồng `EOF`.
2. Từ chối ngay nếu tên `MyceliumNode` để trống.
3. Thu nhận một dòng lệnh điều phối `Duplio` bằng `std::getline` (hỗ trợ cả lệnh có khoảng trắng như `"harvest theiti"`); chắn lỗi `EOF`.
4. Tách hàm thuần `DescribeDuplioOrder(std::string order)` phân biệt rạch ròi 4 nhánh: lệnh rỗng, `"harvest theiti"`, `"hide"`, và lệnh lạ không tồn tại.

```cpp
#include <iostream>
#include <string>

// Khai báo hàm (Function Declaration)
std::string DescribeDuplioOrder(std::string order);

int main() {
    std::string nodeName{};
    std::string order{};

    // Bước 1 (Tầng Input): Thu nhận tên MyceliumNode + chắn lỗi mất luồng (EOF)
    std::cout << "MyceliumNode name: ";
    if (!std::getline(std::cin, nodeName)) {
        std::cout << "Signal lost: input stream unavailable (EOF)\n";
        return 0;
    }

    // Bước 2 (Luật Gameplay cho định danh Node): Từ chối tên rỗng
    if (nodeName.empty()) {
        std::cout << "Rejected: empty MyceliumNode name\n";
        return 0;
    }

    std::cout << "Node linked: [" << nodeName << "] (" << nodeName.size() << " bytes)\n";

    // Bước 3 (Tầng Input): Thu nhận một dòng lệnh điều phối Duplio
    std::cout << "Duplio order (harvest theiti / hide): ";
    if (!std::getline(std::cin, order)) {
        std::cout << "Signal lost: input stream unavailable (EOF)\n";
        return 0;
    }

    // Bước 4 (Tầng Interpretation): Diễn giải lệnh qua hàm thuần và xuất kết quả
    std::cout << "Relay response: " << DescribeDuplioOrder(order) << '\n';
    return 0;
}

// Định nghĩa hàm (Function Definition)
std::string DescribeDuplioOrder(std::string order) {
    const std::string kOrderHarvest{"harvest theiti"};
    const std::string kOrderHide{"hide"};

    if (order.empty()) {
        return "Rejected: empty order (Duplio holds current cover)";
    }
    if (order == kOrderHarvest) {
        return "Duplio creeps out to harvest Theiti shards";
    }
    if (order == kOrderHide) {
        return "Duplio burrows into darkness away from Invader searchlights";
    }
    return "Unknown spore order: [" + order + "]";
}
```

---

### 31B. Bản Lab 2 (Nối trọn vẹn sang Tầng 3 Gameplay) — `Mycelium Relay Console v0.1`

Ở bản này, lệnh văn bản của người chơi tác động trực tiếp vào chỉ số sinh tồn của `Duplio` (`duplioHp = 35`, `carriedTheiti = 8/10`), kết hợp toàn bộ kiến thức Bài 004–012 (kể cả chặn trần sức chứa túi sinh khối và ghép chuỗi tổng kết bằng `std::to_string`):

```cpp
#include <iostream>
#include <string>

// Hàm thực thi 1 lệnh điều phối Duplio và trả về số mảnh Theiti MỚI mang theo
int ExecuteDuplioOrder(
    std::string order,
    int duplioHp,
    int carriedTheiti,
    int maxCarryCapacity
) {
    const std::string kOrderHarvest{"harvest theiti"};
    const std::string kOrderRetreat{"return node"};

    // 1. Chặn riêng lệnh rỗng trước tiên
    if (order.empty()) {
        std::cout << "-> [Canh bao] Chua phat tin hieu lenh! Duplio giu nguyen vi tri an nap.\n";
        return carriedTheiti;
    }

    // 2. Hành động thu thập mảnh Theiti ngoài vùng tối
    if (order == kOrderHarvest) {
        if (duplioHp > 0 && carriedTheiti < maxCarryCapacity) {
            const int kHarvestBatch{3};
            int updatedTheiti{carriedTheiti + kHarvestBatch};
            if (updatedTheiti > maxCarryCapacity) {
                updatedTheiti = maxCarryCapacity; // Kẹp trần sức chứa (Clamping - Bài 007)
            }
            std::cout << "-> [Thu thap] Duplio nhat manh Theiti trong bong toi: "
                      << carriedTheiti << " -> " << updatedTheiti
                      << "/" << maxCarryCapacity << '\n';
            return updatedTheiti;
        }
        std::cout << "-> [Tu choi] Khong the thu thap (HP = " << duplioHp
                  << ", Tui sinh khoi = " << carriedTheiti
                  << "/" << maxCarryCapacity << ").\n";
        return carriedTheiti;
    }

    // 3. Hành động rút về vùng phủ sóng an toàn của MyceliumNode
    if (order == kOrderRetreat) {
        std::cout << "-> [Rut ve re] Duplio luon khoi den pha Invader, mang "
                  << carriedTheiti << " manh Theiti ve MyceliumNode an toan!\n";
        return carriedTheiti;
    }

    // 4. Mọi lệnh lạ bị chặn lại, bảo toàn trạng thái cũ
    std::cout << "-> [Nhieu tin hieu] Lenh [" << order
              << "] khong ton tai! Trang thai Duplio giu nguyen.\n";
    return carriedTheiti;
}

int main() {
    const int kMaxCarryCapacity{10};
    int duplioHp{35};
    int carriedTheiti{8};

    std::cout << "=== MYCELIUM RELAY CONSOLE v0.1 (POA12) ===\n";
    std::cout << "Duplio HP: " << duplioHp
              << " | Theiti mang theo: " << carriedTheiti
              << "/" << kMaxCarryCapacity << "\n\n";

    std::cout << "Nhap dinh danh MyceliumNode (vd: Root Sector 04): ";
    std::string nodeName{};
    if (!std::getline(std::cin, nodeName)) {
        std::cout << "Mat ket noi luong tin hieu (EOF).\n";
        return 0;
    }
    if (nodeName.empty()) {
        nodeName = "Unnamed_Root_Node";
    }

    std::cout << "[Ket noi Hach Re] Node: [" << nodeName
              << "] (" << nodeName.size() << " bytes)\n";

    std::cout << "Nhap lenh dieu phoi Duplio (harvest theiti / return node): ";
    std::string playerOrder{};
    if (!std::getline(std::cin, playerOrder)) {
        std::cout << "Mat ket noi luong tin hieu (EOF).\n";
        return 0;
    }

    // Hứng giá trị trả về để cập nhật trạng thái (Bài 010 & 011)
    carriedTheiti = ExecuteDuplioOrder(
        playerOrder,
        duplioHp,
        carriedTheiti,
        kMaxCarryCapacity
    );

    // Áp dụng quy tắc 2 điều kiện vàng khi ghép chuỗi báo cáo với std::to_string
    const std::string summaryLog{
        "[Tong ket] Node: " + nodeName +
        " | Duplio HP: " + std::to_string(duplioHp) +
        " | Theiti: " + std::to_string(carriedTheiti) +
        "/" + std::to_string(kMaxCarryCapacity)
    };
    std::cout << '\n' << summaryLog << '\n';
    return 0;
}
```

---

### 32. Giải phẫu Hợp đồng Hàm (`Function Contract`)

| Thành phần Hợp đồng | `DescribeDuplioOrder` (Lab 1) | `ExecuteDuplioOrder` (Lab 2) |
| :--- | :--- | :--- |
| **Đầu vào (`Inputs`)** | `order` (`std::string`, bản sao độc lập). | `order` (`std::string`), `duplioHp` (`int`), `carriedTheiti` (`int`), `maxCarryCapacity` (`int`). |
| **Tiền điều kiện (`Preconditions`)** | Chuỗi `order` đã được đọc thành công từ luồng hợp lệ. | `0 <= carriedTheiti <= maxCarryCapacity`, `maxCarryCapacity > 0`. |
| **Chính sách khớp (`Policy`)** | *Exact Matching*: chỉ khớp `"harvest theiti"` hoặc `"hide"`. | *Exact Matching*: chỉ khớp `"harvest theiti"` hoặc `"return node"`. |
| **Đầu ra (`Output`)** | Chuỗi `std::string` mô tả chính xác nhóm phân loại. | Số nguyên `int` biểu diễn số mảnh `Theiti` mới sau bước lệnh. |
| **Bất biến bảo toàn (`Invariants`)** | Không bao giờ phân loại nhầm lệnh rỗng hoặc lệnh sai thành hành động hợp lệ. | Kết quả trả về luôn nằm trong đoạn `[0, maxCarryCapacity]`; nếu `order` rỗng/sai hoặc `duplioHp <= 0`, giá trị trả về **bằng đúng `carriedTheiti` ban đầu**. |
| **Tác dụng phụ (`Side Effects`)** | **Không có** (*Pure Function* — không đọc `cin`, không in `cout`). | Chỉ in dòng phản hồi diễn biến lên `std::cout`; không đụng tới `std::cin`. |

---

### 33. Ma trận Kiểm thử 9 Ca Biên (`Test Matrix` trên Lab 1)

| Mã ca | Nhập `nodeName` | Nhập `order` | Kết quả đầu ra | Bất biến (Invariant) được kiểm chứng |
| :--- | :--- | :--- | :--- | :--- |
| **T1** | `Root Sector 04` | `harvest theiti` | `Duplio creeps out to harvest Theiti shards` | Giữ nguyên khoảng trắng cả ở tên Node lẫn lệnh 2 từ! |
| **T2** | `Dark Hollow 02` | `hide` | `Duplio burrows into darkness away from Invader searchlights` | Phân biệt chính xác lệnh hợp lệ thứ hai. |
| **T3** | `Dark Hollow 02` | *(chỉ nhấn Enter)* | `Rejected: empty order (Duplio holds current cover)` | Lệnh rỗng bị chặn riêng, `Duplio` không tự lộ diện. |
| **T4** | `Dark Hollow 02` | `charge invader` | `Unknown spore order: [charge invader]` | Lệnh không tồn tại bị từ chối rõ ràng, không rơi bừa vào `hide`. |
| **T5** | `Dark Hollow 02` | `HIDE` | `Unknown spore order: [HIDE]` | Chứng minh `==` phân biệt chữ HOA / chữ thường. |
| **T6** | `Dark Hollow 02` | `harvest theiti ` *(dư 1 dấu cách cuối)* | `Unknown spore order: [harvest theiti ]` | `getline` không tự cắt dấu cách; cặp `[...]` vạch mặt dấu cách thừa. |
| **T7** | *(chỉ nhấn Enter)* | *(chương trình dừng trước khi hỏi)* | `Rejected: empty MyceliumNode name` | Cổng kiểm duyệt dừng sớm an toàn ngay từ bước 1. |
| **T8** | `   ` *(3 dấu cách)* | `hide` | Chấp nhận Node `[   ]` (`3 bytes`), chạy `hide` | Chứng minh `.empty()` chỉ bắt chuỗi `0` byte, không bắt khoảng trắng! |
| **T9** | `Ctrl+Z` + `Enter` (Windows) / `Ctrl+D` (Linux) | *(không hỏi tới)* | `Signal lost: input stream unavailable (EOF)` | Mất luồng nhập được bắt riêng, không xử lý nhầm thành chuỗi rỗng. |

---

### 34. Ghi chú Môi trường Windows + Visual Studio & Workflow Cộng tác cùng AI

1. **Chạy thử trên Visual Studio (Windows của anh):**
   - Bật chuẩn ngôn ngữ **ISO C++20 Standard (`/std:c++20`)** trong *Project Properties → C/C++ → Language*.
   - Thêm cờ **`/utf-8`** vào *C/C++ → Command Line → Additional Options* để MSVC đọc file nguồn UTF-8 đồng nhất.
   - Khi muốn giả lập ca **T9 (`EOF`)** trên cửa sổ Console của Windows: đứng ở đầu dòng trống, bấm tổ hợp **`Ctrl + Z`** rồi nhấn **`Enter`**.
2. **Workflow chuẩn khi giao việc / review code cùng AI ở phạm vi Bài 012:**
   - **Khi giao prompt cho AI dựng khung:** Luôn khóa rõ 4 ràng buộc: *(1) Dùng `std::getline` kiểm tra EOF; (2) Khớp lệnh tường minh, không đặt hành động gameplay vào nhánh `else` mặc định; (3) Tách riêng ca `empty()` và `unknown`; (4) Chưa dùng vòng lặp/vector/regex ngoài phạm vi Bài 012*.
   - **3 câu hỏi anh luôn tự kiểm khi đọc code AI sinh ra:**
     1. *Đầu vào rỗng `""` hoặc `EOF` đi vào nhánh nào?*
     2. *Có chỗ nào dính `"..." + int`, `"..." + "..."`, hoặc `size() - 1` không?*
     3. *Khi lệnh bị từ chối, biến trạng thái (`carriedTheiti`, `duplioHp`) có được bảo toàn nguyên vẹn không?*

---

# CHẶNG 7 — PHẦN VI & VII. BÀI TẬP TRUY VẾT, AI CODE REVIEW, ĐỔI LUẬT & CHECKLIST

> [!IMPORTANT]
> **Cách luyện hiệu quả nhất khi anh tự học:** Hãy lấy giấy hoặc mở file note nhẩm trước đáp án của từng bài từ **Bài A → Bài H**, sau đó mới bấm mở mục **🔑 Đáp án & Giải thích đối chiếu** ở cuối Phần VI để kiểm tra độ sắc bén của mình nhé!

### Bài A. Truy vết Đối tượng độc lập, `+`, `+=`, `=` và `Shadowing`
```cpp
#include <iostream>
#include <string>

int main() {
    std::string host{"Devouka"};
    std::string coreTag{host + "_Theiti"};
    host += " Elder";

    std::cout << "1: " << host << '\n';
    std::cout << "2: " << coreTag << '\n';

    {
        std::string host{"Corrupted_Devouka"};
        std::cout << "3: " << host << '\n';
    }

    host = "Uprooted_Devouka";
    std::cout << "4: " << host << '\n';
    std::cout << "5: " << coreTag << '\n';
}
```
- **Yêu cầu:** Dự đoán chính xác 5 dòng in ra (`1` → `5`). Giải thích vì sao khi `host` bị sửa bằng `+=` và `=`, biến `coreTag` vẫn giữ nguyên không đổi, và vì sao `"Corrupted_Devouka"` biến mất ngay sau dấu `}`?

---

### Bài B. Bẫy khớp lệnh chính xác (Exact Matching Trap)
Dùng hàm `DescribeDuplioOrder` ở Mục 31A. Hãy dự đoán chuỗi kết quả trả về cho 6 đầu vào `order` sau:
1. `"hide"`
2. `"Hide"`
3. `"hide "`
4. `" harvest theiti"`
5. `""`
6. `"   "` *(3 dấu cách)*
- **Câu hỏi bản chất:** Vì sao điều kiện `!order.empty()` bằng `true` vẫn **chưa đủ** để kết luận người chơi đã gõ một lệnh có nghĩa?

---

### Bài C. Truy vết `std::getline`: Ghi đè và dòng rỗng
```cpp
#include <iostream>
#include <string>

int main() {
    std::string activeNode{"Starter_Mycelium_00"};

    std::getline(std::cin, activeNode);
    std::cout << "Lan 1: [" << activeNode << "]\n";

    std::getline(std::cin, activeNode);
    std::cout << "Lan 2: [" << activeNode << "]\n";
}
```
Giả sử ở lần chờ thứ nhất, người chơi gõ `Sunken Ruin Node` rồi nhấn `Enter`; ở lần chờ thứ hai, người chơi **chỉ nhấn thẳng phím `Enter`**.
1. Hai dòng in ra màn hình chính xác là gì?
2. Vì sao `"Starter_Mycelium_00"` biến mất sau lần 1, và `"Sunken Ruin Node"` cũng biến mất sau lần 2?
3. Lần gọi `std::getline` thứ hai trả về trạng thái **thành công (`true`)** hay **thất bại (`false`)**?

---

### Bài D. `Pass-by-Value` với `std::string`
```cpp
#include <iostream>
#include <string>

std::string EvolveSpore(std::string unitCode) {
    unitCode += "_Mk2";
    return unitCode;
}

int main() {
    std::string activeDuplio{"Duplio_03"};

    EvolveSpore(activeDuplio);
    std::cout << "A: " << activeDuplio << '\n';

    std::string nextSpawn{EvolveSpore(activeDuplio)};
    std::cout << "B: " << activeDuplio << '\n';
    std::cout << "C: " << nextSpawn << '\n';

    activeDuplio = nextSpawn;
    std::cout << "D: " << activeDuplio << '\n';
}
```
- **Yêu cầu:** Dự đoán 4 dòng `A, B, C, D`. Chỉ ra **dòng lệnh duy nhất** trong `main()` thực sự làm đổi giá trị của `activeDuplio`.

---

### Bài E. AI Code Review — Bắt lỗi bộ phân loại lệnh sinh ẩu + lỗi nối chuỗi
Giả sử anh nhờ AI viết hàm xử lý lệnh cho `Duplio` kèm hiển thị máu hiện tại, và AI đưa đoạn code sau:
```cpp
std::string ProcessSporeSignal(std::string order, int hp) {
    if (order == "hide") {
        return "Duplio hidden | HP: " + hp;
    }
    return "Duplio attacks Invader patrol!";
}
```
1. Đoạn code trên có biên dịch thành công không? Nếu biên dịch được, chuyện kinh khủng gì xảy ra ở dòng `"Duplio hidden | HP: " + hp` khi `hp = 40`?
2. Về mặt thiết kế luật gameplay, chuyện gì xảy ra khi người chơi bấm nhầm `Enter` (`""`) hoặc gõ `"status"`?
3. Hãy viết lại hàm `ProcessSporeSignal` chuẩn C++20 khắc phục triệt để cả **lỗi bộ nhớ/kiểu dữ liệu** lẫn **2 lỗi thiết kế luật** (hỗ trợ 2 lệnh rõ ràng `"hide"` và `"attack"`, tách riêng lệnh rỗng và lệnh lạ).

---

### Bài F. Hai chiếc bẫy ngầm: So sánh thứ tự từ điển & Kiểu trả về của `.size()`
1. Cho `std::string waveA{"InvaderWave8"};` và `std::string waveB{"InvaderWave15"};`. Biểu thức `(waveA > waveB)` trả về `true` hay `false`? Máy dừng lại kết luận ngay tại chỉ số ký tự thứ mấy (tính từ `0`)?
2. Cho `std::string scoutNote{};`. Giải thích vì sao `scoutNote.size() - 1` không bằng `-1`, và viết đoạn `if` an toàn để in ký tự cuối cùng của một chuỗi `text` bất kỳ (nếu `text` không rỗng).

---

### Bài G. Nhiệm vụ Thực hành Đổi luật Sản phẩm (Hands-on trên Visual Studio)
Lấy mã nguồn **Bản Lab 2 (`Mycelium Relay Console v0.1` ở Mục 31B)** dán vào Visual Studio trên máy anh và thực hiện bản nâng cấp nhỏ sau:
1. Đổi tên lệnh thu thập từ `"harvest theiti"` sang **`"absorb theiti"`** (lệnh cũ `"harvest theiti"` phải tự động bị coi là lệnh không tồn tại).
2. Bổ sung thêm lệnh hợp lệ thứ ba là **`"pulse scan"`**: khi gõ đúng `"pulse scan"`, nếu `duplioHp > 5` thì tiêu hao `5` máu sinh học để phát xung dò vị trí đèn pha `Invader` (in thông báo), nhưng vì hàm hiện tại chỉ trả về `carriedTheiti`, anh hãy giữ nguyên số `Theiti` trả về — đồng thời suy nghĩ xem: *nếu muốn cập nhật được cả `duplioHp` lẫn `carriedTheiti` sau 1 lệnh, với kiến thức đến Bài 012 ta gặp giới hạn gì?* *(Gợi ý mở đường cho Bài 019 `struct` và Bài 021 `reference`!)*.
3. Rà soát cập nhật đồng bộ cả hằng `const std::string` lẫn dòng hướng dẫn `std::cout` nhắc người chơi trong `main()`.

---

### Bài H. Câu hỏi Tư duy sâu về Unicode & UTF-8
Trong bảng xếp hạng cộng đồng của *Prototype of Devourer*, người chơi A đặt tên quần thể nấm là `"Đầm Lầy Đêm"` bằng bộ gõ tiếng Việt chuẩn dựng sẵn (**NFC**), người chơi B copy tên `"Đầm Lầy Đêm"` từ một trình soạn thảo xuất mã tổ hợp dấu rời (**NFD**). Trên màn hình cả hai tên hiển thị giống hệt nhau.
1. Phép so sánh `clanA == clanB` trên `std::string` có đảm bảo ra `true` không?
2. `clanA.size()` và `clanB.size()` có bằng số chữ cái mắt người đếm được (`11` ký tự tính cả dấu cách) không, và hai `.size()` đó có bằng nhau không?
3. Nếu sau này muốn hệ thống chống đặt tên trùng theo thị giác con người, hệ thống cần thêm bước xử lý gì trước khi đem hai chuỗi đi so `==`?

---

<details>
<summary>🔑 Mở Gợi ý & Đáp án đối chiếu toàn bộ Bài A → Bài H (Chỉ mở sau khi anh đã tự suy luận!)</summary>

#### Đáp án Bài A
- **5 dòng in ra:**
  - `1: Devouka Elder`
  - `2: Devouka_Theiti`
  - `3: Corrupted_Devouka`
  - `4: Uprooted_Devouka`
  - `5: Devouka_Theiti`
- **Giải thích bản chất:** `coreTag` là một đối tượng `std::string` độc lập được khởi tạo từ kết quả của `host + "_Theiti"` tại thời điểm `host` đang là `"Devouka"`. Mọi phép biến đổi `host` về sau (`+=`, `=`) chỉ sửa vùng nhớ của riêng `host`, không liên quan tới `coreTag`. Ở dòng `3`, `std::string host{"Corrupted_Devouka"};` bên trong khối `{}` tạo ra một biến cục bộ mới che khuất (*shadow*) `host` bên ngoài và bị hủy ngay khi chạm dấu `}`.

#### Đáp án Bài B
1. `"hide"` → `"Duplio burrows into darkness away from Invader searchlights"`
2. `"Hide"` → `"Unknown spore order: [Hide]"` (khác mã ASCII `'H'` vs `'h'`)
3. `"hide "` → `"Unknown spore order: [hide ]"` (dư 1 byte dấu cách ở cuối)
4. `" harvest theiti"` → `"Unknown spore order: [ harvest theiti]"` (dư 1 byte dấu cách ở đầu)
5. `""` → `"Rejected: empty order (Duplio holds current cover)"`
6. `"   "` → `"Unknown spore order: [   ]"`
- **Bản chất:** `!order.empty()` chỉ chứng minh `order.size() > 0` (có ít nhất 1 byte), nhưng các byte đó có thể toàn là dấu cách `' '` hoặc Tab `'\t'`, hoàn toàn không phải tên lệnh hợp lệ.

#### Đáp án Bài C
1. Hai dòng in ra:
   - `Lan 1: [Sunken Ruin Node]`
   - `Lan 2: []`
2. Vì `std::getline` luôn **xóa sạch nội dung cũ và ghi đè** biến đích trước khi nạp dòng mới (kể cả khi dòng mới có 0 ký tự trước dấu `'\n'`).
3. Lần gọi thứ hai **thành công (`true`)**: luồng `std::cin` vẫn mở và đọc được dấu kết thúc dòng `'\n'`, khác hẳn với `EOF` (`false`).

#### Đáp án Bài D
- `A: Duplio_03` (lời gọi `EvolveSpore(activeDuplio);` sửa bản sao rồi vứt bỏ giá trị trả về!)
- `B: Duplio_03` (`activeDuplio` vẫn chỉ truyền bản sao cho hàm)
- `C: Duplio_03_Mk2` (`nextSpawn` hứng giá trị trả về từ hàm)
- `D: Duplio_03_Mk2`
- **Dòng duy nhất đổi `activeDuplio`:** `activeDuplio = nextSpawn;`.

#### Đáp án Bài E (AI Code Review)
1. **Đáng sợ nhất là đoạn code đó VẪN BIÊN DỊCH THÀNH CÔNG** (nếu không bật cờ cảnh báo chặn lỗi con trỏ)! Vì `"Duplio hidden | HP: "` là mảng `const char[21]` (chỉ có 21 byte tính cả `'\0'`), phép `+ hp` khi `hp = 40` thực hiện **dịch con trỏ `const char*` nhảy vọt đi 40 byte** ra ngoài mảng hằng chuỗi, rồi hàm khởi tạo `std::string` đọc bừa bộ nhớ rác tại đó (*Undefined Behavior* / crash)!
2. **Hai lỗi thiết kế luật:** (a) Không bắt riêng trường hợp lệnh rỗng `order.empty()`; (b) Nhét hành động nguy hiểm `"Duplio attacks Invader patrol!"` vào nhánh mặc định cuối hàm, khiến người chơi bấm nhầm `Enter` hay gõ `"status"` cũng biến thành lao ra tấn công `Invader`!
3. **Bản sửa chuẩn C++20:**
   ```cpp
   std::string ProcessSporeSignal(std::string order, int hp) {
       const std::string kOrderHide{"hide"};
       const std::string kOrderAttack{"attack"};

       if (order.empty()) {
           return "Rejected: empty signal (Duplio holds cover)";
       }
       if (order == kOrderHide) {
           return "Duplio hidden | HP: " + std::to_string(hp);
       }
       if (order == kOrderAttack) {
           return "Duplio attacks Invader patrol! | HP: " + std::to_string(hp);
       }
       return "Unknown signal: [" + order + "]";
   }
   ```

#### Đáp án Bài F
1. `(waveA > waveB)` trả về **`true`**! 11 ký tự đầu `"InvaderWave"` (chỉ số `0..10`) khớp nhau; tại **chỉ số `11`**, máy so `'8'` (mã `56`) với `'1'` (mã `49`) → vì `56 > 49` nên kết luận ngay lập tức.
2. `scoutNote.size()` trả về kiểu không dấu `std::size_t` có giá trị `0`, nên `0 - 1` bị cuộn vòng (*wrap-around*) lên số dương cực đại thay vì `-1`. Cách in ký tự cuối an toàn:
   ```cpp
   if (!text.empty()) {
       std::cout << text[text.size() - 1] << '\n';
   }
   ```

#### Đáp án Bài G (Điểm mở đường kiến thức)
- Các vị trí cần sửa đồng bộ: hằng `kOrderHarvest` → `kOrderAbsorb{"absorb theiti"}`, thêm `const std::string kOrderScan{"pulse scan"};` + nhánh `if (order == kOrderScan)`, và cập nhật chuỗi hướng dẫn ở `std::cout` trong `main()`.
- **Giới hạn phát hiện được:** Một hàm C++ truyền tham số bằng giá trị (*pass-by-value*) chỉ `return` được **một giá trị đơn lẻ** (`int`). Muốn một lệnh cập nhật đồng thời cả `duplioHp` lẫn `carriedTheiti`, sau này anh sẽ có 2 vũ khí cực mạnh: gom chúng vào một `struct DuplioState` (**Bài 019**) hoặc truyền tham chiếu `int&` (**Bài 021**)!

#### Đáp án Bài H
1. **Không!** `clanA == clanB` sẽ trả về **`false`** vì dãy byte UTF-8 của chuẩn dựng sẵn NFC khác với dãy byte của chuẩn tổ hợp rời NFD.
2. Cả hai `.size()` đều **lớn hơn `11`** (vì các chữ tiếng Việt có dấu như `Đ`, `ầ`, `ẫ`, `ê` chiếm từ 2 đến 3 byte UTF-8 mỗi chữ), và `clanA.size() != clanB.size()` (bản NFD tốn nhiều byte hơn do tách dấu thành các code point riêng).
3. Cần bước **Chuẩn hóa Unicode (*Unicode Normalization*, thường đưa thống nhất về chuẩn NFC)** trước khi đem hai chuỗi so sánh `==` hoặc lưu vào cơ sở dữ liệu.
</details>

---

## PHẦN VII. TỔNG KẾT 6 NGUYÊN LÝ CỐT LÕI & CHECKLIST HOÀN THÀNH BÀI 012

### Sáu nguyên lý cốt lõi cần khắc sâu
1. **`std::string` là đối tượng quản lý dãy byte văn bản tự động (có SSO cho chuỗi ngắn và tự dọn bộ nhớ khi hết *lifetime*)**, khác hẳn bản chất với ký tự đơn `char` (`'D'`) và mảng hằng ký tự kiểu C `"D"` (`const char[2]` có `'\0'`).
2. **Hợp lệ về kiểu C++ khác với hợp lệ theo luật Gameplay:** chuỗi rỗng `""` luôn là một `std::string` hợp lệ, còn cho phép hay từ chối là quyết định thiết kế ở từng trường dữ liệu.
3. **`.size()` đếm số byte (`char`) dưới dạng số nguyên KHÔNG DẤU (`std::size_t`):** luôn nhớ chữ tiếng Việt UTF-8 tốn nhiều byte và tuyệt đối không tính `size() - 1` hay đọc `s[0]` khi chưa chắn `!s.empty()`.
4. **Quy tắc 2 điều kiện vàng khi ghép chuỗi bằng `+`:** mọi con số phải bọc qua `std::to_string()` trước (tránh lỗi compile `std::string + int` và bẫy dịch con trỏ `"..." + int`), đồng thời ở phép `+` đầu tiên từ trái sang phải phải có ít nhất 1 vế là `std::string`.
5. **`std::getline(std::cin, s)` đọc trọn dòng tới `'\n'`, tiêu thụ luôn `'\n'` và ghi đè biến đích:** luôn tách rõ tầng kiểm tra mất luồng (`!std::getline(...)` — EOF) khỏi tầng kiểm tra dòng trống (`s.empty()`), và nhớ nguyên nhân `std::cin >>` để sót `'\n'` làm trôi `std::getline`.
6. **Không bao giờ nhét hành động gameplay hợp lệ vào nhánh `else` mặc định:** mọi đầu vào rỗng hoặc không khớp lệnh tường minh phải bị chặn lại và bảo toàn nguyên vẹn trạng thái game.

### Checklist tự rà soát trước khi bước sang Bài 013
- [ ] Phân biệt rạch ròi `'D'`, `"D"` và `std::string{"D"}` về kiểu, bộ nhớ và hành vi.
- [ ] Giải thích được sự khác nhau giữa `a + b`, `a += b`, `a = b`, `a.clear()`, và áp dụng đúng quy tắc 2 điều kiện với `std::to_string()`.
- [ ] Giải thích được bẫy chuỗi toàn khoảng trắng `"   "`, bẫy tràn ngược `0 - 1` của `size_t`, bẫy `"Node10" < "Node2"`, và lý do `.size()` trên UTF-8 khác số chữ mắt nhìn.
- [ ] Truy vết được bộ đệm `std::cin` khi `std::getline` gặp `'\n'`, phân biệt được dòng rỗng với `EOF`, và giải thích được lỗi trộn `std::cin >>` trước `std::getline`.
- [ ] Tự tay giải và đối chiếu xong các bài tập truy vết & AI Code Review ở Phần VI.
