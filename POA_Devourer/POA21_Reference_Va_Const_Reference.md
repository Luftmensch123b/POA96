# PATH OF AWAKENING — BÀI 021: `REFERENCE` VÀ `CONST REFERENCE`
**Bí danh Ô nhớ `T&` · Tham chiếu Chỉ đọc Không Sao chép `const T&` · Ba Chế độ Duyệt `std::vector` (`auto` · `auto&` · `const auto&`) · Luật Chọn Chữ ký Hàm (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Phần 03 — Danh sách và mô hình dữ liệu (*Nền dùng được*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:** Bài 005 (`const`), Bài 010 & 011 (hàm, phạm vi sống `scope`/`lifetime`, truyền bản sao *pass-by-value*), Bài 017 (`std::vector<T>`, cấp phát lại *Heap* khi `push_back`), Bài 018 (`auto` và `range-based for`), Bài 019 (`struct` gom dữ liệu & `std::vector<Struct>`), Bài 020 (`enum class` & bất biến *Validate Before Mutate*).
- **Đích cần đạt của Bài 021:**
  1. Hiểu thấu bản chất của **Tham chiếu (`T&`)**: một **bí danh (*alias*)** gắn chặt suốt đời vào chính ô nhớ của biến gốc (không tạo bản sao dữ liệu, không thể để trống, không thể đổi sang gắn biến khác).
  2. Phân biệt rạch ròi 3 cách truyền dữ liệu vào hàm: **Truyền bản sao (`T`)**, **Tham chiếu thường (`T&`)** để sửa trực tiếp biến gốc của nơi gọi, và **Tham chiếu hằng (`const T&`)** để chỉ đọc trực tiếp biến gốc với chi phí sao chép bằng `0`.
  3. Khép trọn vòng cung duyệt danh sách từ Bài 018–019: làm chủ bộ ba **`for (auto x : vec)`**, **`for (auto& x : vec)`**, và **`for (const auto& x : vec)`**.
  4. Nhìn vào chữ ký một hàm bất kỳ là giải thích chính xác biến nào ở bên ngoài có thể bị thay đổi sau lời gọi, sửa dứt điểm lỗi vô tình thao tác trên bản sao, và tránh được 2 bẫy sống còn về thời gian sống của tham chiếu.

> [!TIP]
> **Nhịp tự học gợi ý (Chia 6 Chặng × 15–25 phút):**
> Ở Bài 018, 019 và 020, em đã chủ đích để anh tự trải nghiệm tận tay cảm giác vướng víu khi chưa có dấu `&` (sửa bản sao trong vòng lặp không ăn vào kho gốc, cảnh báo `-Wrange-loop-construct` của trình biên dịch, phải bọc `struct` lớn chép đi chép về). Hôm nay, chỉ một ký tự **`&`** duy nhất sẽ gỡ toàn bộ những nút thắt đó một cách ngoạn mục!

---

## Bản đồ 6 Chặng Tự Học — Bài 021

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :--- | :--- |
| **Chặng 1** | **Phần I** | Giải phẫu Bí danh `T&` trên ô nhớ *Stack*, 3 định luật sắt của tham chiếu, bẫy gán đè giá trị & cơ chế 8 byte dưới phần cứng | `01 – 05` | ~20 phút |
| **Chặng 2** | **Phần II** | Truyền `T&` để sửa dữ liệu gốc, truyền `const T&` chỉ đọc `0`-copy (nhận được cả hằng tạm `"..."`) & Bảng luật chọn chữ ký hàm | `06 – 09` | ~20 phút |
| **Chặng 3** | **Phần III** | Bộ ba duyệt `std::vector` (`auto` · `auto&` · `const auto&`) & 2 bẫy thời gian sống (*trả tham chiếu cục bộ* & *`push_back` làm hỏng tham chiếu*) | `10 – 13` | ~20 phút |
| **Chặng 4** | **Phần IV** | 4 mẫu thiết kế thực chiến trong *Prototype of Devourer* (Hàm `Try...`, Đồng bộ 2 kho nguyên tử, Tham số `out` vs `struct`, Nâng cấp hàng loạt) | `14 – 17` | ~20 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** 2 chương trình C++20 hoàn chỉnh (Giải phẫu `T&`/`const T&` & Trạm Đồng Bộ `Duplio` ↔ `MyceliumNode`), Contract & 10 ca biên | `18 – 21` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Hệ thống 8 bài tập chọn chữ ký, truy vết bí danh, bắt lỗi `const`, AI Code Review (có đáp án ẩn) & Checklist hoàn thành | `Bài A – H` | ~25 phút |

---

# CHẶNG 1 — PHẦN I. BẢN CHẤT CỦA THAM CHIẾU (`T&`): BÍ DANH GẮN CHẶT VÀO Ô NHỚ GỐC

### 01. Hai Món Nợ Từ "Thế Giới Chỉ Có Bản Sao" (Bài 018 – Bài 020)

Từ Bài 010 đến Bài 020, mọi tham số hàm của chúng ta đều đi theo con đường **Truyền theo giá trị (*Pass-by-Value*)** — tức là tạo ra một **bản sao độc lập**. Cách truyền bản sao rất an toàn cho các con số nhỏ (`int`, `double`, `bool`, `enum class`), nhưng khi dữ liệu lớn lên thành `std::string`, `struct SporeItem` và `std::vector<SporeItem>`, chúng ta đụng phải **2 giới hạn lớn**:

1. **Giới hạn về Tác động (Muốn sửa gốc nhưng lại sửa nhầm bản sao):**
   - Muốn viết một hàm đơn giản `AddQuantity(item, 3)` để cộng `+3` viên vào ngăn vật phẩm của `Duplio`, hoặc một vòng lặp nâng cấp đồng loạt mọi món đồ trong túi, việc làm việc trên bản sao khiến mọi chỉnh sửa tan biến ngay khi hàm/vòng lặp khép lại. Muốn giữ kết quả, ta phải hì hục `return` cả gói dữ liệu mới rồi gán đè ngược ra ngoài (và nếu cần sửa **2 biến độc lập cùng lúc** như rút đồ từ túi `Duplio` cộng sang kho `MyceliumNode`, ta lại phải chế thêm một `struct` trung gian ôm cả hai!).
2. **Giới hạn về Chi phí Bộ nhớ (Chỉ muốn đọc nhưng vẫn phải chép cả gia tài):**
   - Hàm `CalculatePodTotalWeight(pod)` hay `PrintCargoManifest(pod)` chỉ có nhu cầu **nhìn qua** danh sách vật phẩm để cộng vài con số rồi in lên màn hình. Thế nhưng truyền bản sao buộc CPU phải cấp phát vùng nhớ *Heap* mới, sao chép toàn bộ mảng `slots` và sao chép hàng chục chuỗi `std::string` ở mỗi lời gọi hàm rồi lập tức hủy đi!

C++ giải quyết trọn vẹn cả hai bài toán trên bằng khái niệm **Tham chiếu (*Reference*)**, ký hiệu bằng dấu **`&`** đi kèm tên kiểu dữ liệu.

---

### 02. Tham Chiếu (`T&`) Là Gì? Tư Duy "Hai Cái Tên Cùng Dán Lên Một Ô Nhớ"

Trong C++, một **tham chiếu** (chính xác hơn là *lvalue reference*, viết dưới dạng **`Kiểu&`** như `int&`, `std::string&`, `SporeItem&`) là một **bí danh (*alias*) — tức một tên gọi thứ hai gắn trực tiếp vào chính ô nhớ của một biến đã tồn tại**.

Hãy đặt hai dòng lệnh này cạnh nhau để nhìn thẳng vào sự khác biệt tận gốc trên bộ nhớ *Stack*:

```cpp
int duplioHp{40};

int hpCopy{duplioHp}; // (A) Biến thường: Xin 1 ô nhớ MỚI 4 byte, chép số 40 sang
int& hpRef{duplioHp}; // (B) Tham chiếu : KHÔNG tạo ô dữ liệu mới! Dán thêm tên 'hpRef' vào chính ô 'duplioHp'!
```

```
(A) Biến bản sao int hpCopy{duplioHp}: Hai ô nhớ độc lập hoàn toàn
┌──────────────────────┐       ┌──────────────────────┐
│ Ô nhớ #1: duplioHp   │       │ Ô nhớ #2: hpCopy     │
│        [ 40 ]        │       │        [ 40 ]        │
└──────────────────────┘       └──────────────────────┘
  Sửa hpCopy = 10  ===>  duplioHp vẫn nguyên xi là 40!

(B) Biến tham chiếu int& hpRef{duplioHp}: Hai nhãn tên cùng chỉ đúng MỘT ô nhớ!
┌─────────────────────────────────────┐
│ Ô nhớ #1 (2 tên: duplioHp / hpRef)  │
│               [ 40 ]                │
└─────────────────────────────────────┘
  Sửa hpRef -= 12  ===>  chính ô nhớ #1 giảm còn 28! Đọc duplioHp ra ngay 28!
```

Khi `hpRef` đã gắn vào `duplioHp`:
- Mọi thao tác đọc `hpRef` chính là đọc `duplioHp`.
- Mọi thao tác sửa `hpRef -= 12;` chính là sửa trực tiếp lên `duplioHp`! Thậm chí nếu anh kiểm tra địa chỉ ô nhớ của hai tên này, C++ coi `hpRef` và `duplioHp` là **cùng một thực thể duy nhất**.

---

### 03. Ba Định Luật Sắt Của Tham Chiếu (Và Bẫy Nhận Thức "Gán Đè Giá Trị")

Khác với con trỏ (mà anh sẽ học ở Bài 028), tham chiếu trong C++ được thiết kế cực kỳ kỷ luật qua **3 định luật bất di bất dịch**:

#### Định luật 1: Bắt buộc phải gắn vào một biến gốc ngay lúc khai báo!
Không bao giờ tồn tại một "tham chiếu bỏ trống chờ gắn sau":
```cpp
// ❌ LỖI BIÊN DỊCH: 'ref' declared as reference but not initialized
// int& ref;
```
Định luật này đem lại sự an tâm rất lớn: nếu một tham chiếu được khởi tạo hợp lệ từ biến đang sống, anh không cần lo lắng chuyện nó "chưa được gắn vào đâu".

#### Định luật 2: Chung thủy suốt đời — Không bao giờ đổi sang gắn với biến khác (*Non-reseatable*)!
Một khi `hpRef` đã kết hôn với `duplioHp` ở dòng khai báo, **suốt phần đời còn lại của `hpRef`, nó vĩnh viễn là bí danh của `duplioHp`**, không có bất kỳ cú pháp nào bắt `hpRef` bỏ `duplioHp` để chuyển sang làm bí danh cho biến khác!

> [!WARNING]
> **Bẫy nhận thức rất dễ nhầm khi đọc phép gán `hpRef = reserveHp;`:**
> Nhiều bạn mới học tưởng viết `hpRef = reserveHp;` là *"đổi `hpRef` sang tham chiếu vào `reserveHp`"*. **SAI HOÀN TOÀN!**
> Vì `hpRef` chính là `duplioHp`, câu lệnh `hpRef = reserveHp;` đơn giản là **lấy giá trị số nguyên đang nằm trong `reserveHp` chép đè thẳng vào ô nhớ của `duplioHp`**, còn `hpRef` vẫn gắn chặt với `duplioHp` như cũ!

Hãy kiểm chứng bằng bảng truy vết 4 dòng lệnh dưới đây:
```cpp
int duplioHp{28};
int reserveHp{50};
int& hpRef{duplioHp}; // Gắn chặt hpRef vào duplioHp
hpRef = reserveHp;    // Chép GIÁ TRỊ 50 từ reserveHp đè vào duplioHp!
hpRef -= 5;           // Trừ 5 trên chính duplioHp (50 -> 45), reserveHp không hề nhúc nhích!
```

| Sau dòng lệnh | Giá trị `duplioHp` | Giá trị `reserveHp` | `hpRef` đang là bí danh của ai? |
| :--- | :--- | :--- | :--- |
| Khởi tạo ban đầu | `28` | `50` | `duplioHp` |
| `hpRef = reserveHp;` | **`50`** *(bị ghi đè giá trị!)* | `50` | **Vẫn là `duplioHp`!** |
| `hpRef -= 5;` | **`45`** | **`50`** *(nguyên vẹn!)* | **Vẫn là `duplioHp`!** |

#### Định luật 3: Tham chiếu thường (`T&`) KHÔNG gắn được vào biến `const` hay giá trị tạm (*Temporary / Literal*)!
Vì `T&` cấp quyền **chỉnh sửa** ô nhớ gốc, trình biên dịch sẽ chặn đứng mọi âm mưu dùng `T&` để mở khóa trái phép một hằng số `const` hoặc một con số/chuỗi tạm không có biến lưu trữ lâu dài:
```cpp
const int maxHp{50};
// ❌ LỖI BIÊN DỊCH: Không thể gắn int& (cho phép sửa) vào biến const int (cấm sửa)!
// int& hackRef{maxHp};

// ❌ LỖI BIÊN DỊCH: Con số tạm 100 không phải là một biến có chỗ đứng cố định để sửa!
// int& literalRef{100};
```

---

### 04. Nhìn Xuống Tầng Phần Cứng 64-bit: Vì Sao Truyền Tham Chiếu Lại Rẻ Đến Thế?

Anh luôn thích hiểu tận gốc cơ chế máy chạy, nên em giải thích thật ngắn gọn điều trình biên dịch làm bên dưới lớp áo "bí danh":
- Khi anh khai báo bí danh cục bộ ngay trong cùng 1 hàm, trình biên dịch thường tối ưu hóa triệt để đến mức dùng trực tiếp biến gốc, tốn `0` byte phụ.
- Khi anh **truyền một `struct` khổng lồ (ví dụ `DuplioCargoPod` chứa `vector` hàng trăm vật phẩm) vào một hàm khác qua tham chiếu**: dưới tầng mã máy CPU 64-bit, thay vì bê toàn bộ hàng nghìn byte của kho đồ chép sang khung *Stack* của hàm con, CPU chỉ âm thầm gửi đi **đúng 1 địa chỉ bộ nhớ kích thước cố định `8` byte** (nằm gọn trong 1 thanh ghi CPU duy nhất!) chỉ thẳng về nơi biến gốc đang đứng!
- Dù kho đồ của `Duplio` có chứa `3` món đồ hay `30.000` món đồ trên *Heap*, chi phí truyền tham chiếu qua cửa hàm vẫn luôn cố định là **`8` byte trong 1 nhịp đồng hồ CPU**! *(Tới **Bài 028: Địa chỉ, pointer và nullptr**, anh sẽ tự tay làm việc trực tiếp với địa chỉ bộ nhớ; còn từ Bài 021 này, tham chiếu `&` cho anh hưởng trọn tốc độ của địa chỉ mà không bao giờ phải lo giải tham chiếu thủ công hay kiểm tra rỗng `nullptr`!).*

---

### 05. Thói Quen Trình Bày Ký Hiệu `&`: Đặt Sát Tên Kiểu (`SporeItem& item`)

Trong C++, trình biên dịch chấp nhận cả `SporeItem& item`, `SporeItem & item` lẫn `SporeItem &item`.
Tuy nhiên, trong chuẩn C++ hiện đại (và xuyên suốt lộ trình POA96 cũng như coding convention của Unreal Engine sau này), chúng ta viết thống nhất dấu `&` **sát ngay sau tên kiểu dữ liệu**:
- Viết **`SporeItem& item`** → đọc liền một mạch tư duy kiểu: *"Tham số `item` mang kiểu `SporeItem&` (tham chiếu sửa đổi tới `SporeItem`)"*.
- Viết **`const SporeItem& item`** → đọc liền một mạch: *"Tham số `item` mang kiểu `const SporeItem&` (tham chiếu chỉ đọc tới `SporeItem`)"*.
*(Mẹo nhỏ tránh bẫy: Mỗi dòng chỉ khai báo đúng **1 biến duy nhất**, không bao giờ viết gộp kiểu `int& a = x, b = y;` vì C++ sẽ chỉ gắn `&` cho `a` còn `b` lại là `int` thường!).*

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> Đoán nhanh giá trị in ra của `x` và `y` sau 5 dòng lệnh dưới đây:
> ```cpp
> int x{10};
> int y{30};
> int& r{x};
> r = y;
> y = 99;
> std::cout << "x=" << x << ", y=" << y << "\n";
> ```
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> Kết quả in ra là: **`x=30, y=99`**.
> - `int& r{x};` gắn chặt `r` làm bí danh suốt đời cho `x`.
> - `r = y;` chép giá trị `30` của `y` vào ô nhớ của `x` (`x` thành `30`), `r` vẫn gắn với `x` chứ không chuyển sang `y`!
> - Vì vậy dòng `y = 99;` chỉ đổi riêng `y` thành `99`, còn `x` giữ nguyên `30`!
> </details>

---

# CHẶNG 2 — PHẦN II. TRUYỀN THAM CHIẾU THƯỜNG `T&` VÀ THAM CHIẾU HẰNG `const T&` QUA HÀM

Mục đích sử dụng chính yếu nhất (chiếm 95% số lần anh gõ dấu `&` trong đời lập trình C++) không phải là tạo bí danh loanh quanh trong cùng một hàm, mà là đặt ở **chữ ký tham số hàm** và **vòng lặp duyệt danh sách**!

### 06. Truyền Tham Chiếu Thường (`T&`): Trao Quyền Sửa Trực Tiếp Biến Gốc Của Nơi Gọi

Hãy đối chiếu hai hàm cùng muốn cộng thêm số lượng vào một ngăn vật phẩm `SporeItem`:

```cpp
// ❌ CÁCH CŨ BỊ LỖI (Truyền bản sao T): Sửa xong vứt đi, biến gốc ngoài main() đứng im!
void AddQuantityBroken(SporeItem item, int delta) {
    item.quantity += delta;
}

// ✅ CHUẨN BÀI 021 (Truyền tham chiếu T&): Chạm thẳng vào biến gốc ngoài main()!
bool TryChangeItemQuantity(SporeItem& item, int delta) {
    if (item.quantity + delta < 0) {
        return false; // Vi phạm bất biến không âm -> từ chối, biến gốc an toàn 100%!
    }
    item.quantity += delta; // Ghi trực tiếp vào ô quantity của biến gốc!
    return true;
}
```

Khi trong `main()` anh gọi:
```cpp
SporeItem shard{"theiti_shard", "Manh Theiti", 10, 2, 4};
const bool ok{TryChangeItemQuantity(shard, 3)};
```
Hãy theo dõi luồng kết nối xuyên qua hai khung *Stack* (`main` và `TryChangeItemQuantity`):

```mermaid
flowchart LR
    subgraph MainFrame["Khung Stack của main()"]
        Orig["Biến gốc shard: id='theiti_shard' | unitWeight=10 | quantity: 4 ---> 7"]
    end

    subgraph FuncFrame["Khung Stack của TryChangeItemQuantity()"]
        Alias["Tham số SporeItem& item (Bí danh nối thẳng về shard, 0 byte chép chuỗi!)"]
        Delta["Tham số int delta = 3 (Bản sao 4 byte)"]
    end

    Alias ==>|"Đọc & Ghi trực tiếp lên ô nhớ gốc"| Orig
```

Nhìn sơ đồ trên, anh thấy ngay **2 cái lợi kép**:
1. **Không tốn một xu sao chép `std::string` nào** khi bước vào hàm lẫn khi bước ra khỏi hàm!
2. Giá trị trả về `return` của hàm được **giải phóng hoàn toàn** để trả về cờ `bool` báo cáo kết quả giao dịch (`true` = thành công, `false` = bị từ chối vì thiếu số lượng), trong khi dữ liệu gốc `shard.quantity` đã được cập nhật gọn gàng từ `4` lên `7`!

---

### 07. Truyền Tham Chiếu Hằng (`const T&`): "Tấm Kính Cường Lực Một Chiều" — `0` Sao Chép & An Toàn Tuyệt Đối!

Bây giờ hãy đặt câu hỏi ngược lại:
> *"Với hàm tính toán chỉ đọc như `CalculateSlotWeight` hay `PrintCargoManifest`, em cũng muốn hưởng tốc độ `0` sao chép của dấu `&`, nhưng em **SỢ** lỡ tay viết nhầm một phép gán bên trong hàm làm hỏng mất dữ liệu kho gốc của `main()` thì sao?"*

Đó chính là lúc anh ghép từ khóa khóa cứng **`const` (Bài 005)** với dấu **`&`** thành cặp đôi quyền lực nhất ngôn ngữ C++: **`const T&` (*Const Reference* — Tham chiếu hằng / Tham chiếu chỉ đọc)**!

```cpp
// const SporeItem&: Nối thẳng vào biến gốc (0 sao chép), nhưng đặt dưới tấm kính khóa cứng cấm sửa!
int CalculateSlotWeight(const SporeItem& item) {
    // Giả sử anh gõ nhầm dấu == thành dấu gán = :
    // if (item.quantity = 0) { ... }
    // ---> TRÌNH BIÊN DỊCH BÁO ĐỎ NGAY LẬP TỨC: assignment of member in read-only object!

    if (item.quantity <= 0) {
        return 0;
    }
    return (item.unitWeight + item.shieldWrapPerUnit) * item.quantity;
}
```

Khi nhìn thấy chữ ký **`int CalculatePodTotalWeight(const DuplioCargoPod& pod)`**, bất kỳ lập trình viên nào đọc code của anh (và cả trình biên dịch) đều nhận được **một bản cam kết hợp đồng sắt đá ngay từ vỏ ngoài mà chưa cần đọc thân hàm**:
1. **Cam kết Hiệu năng:** Hàm này **không sao chép** khoang hành lý `pod` (`0` lần chép `vector`, `0` lần chép `string`).
2. **Cam kết Bất biến:** Hàm này **tuyệt đối không thể làm thay đổi dù chỉ 1 bit** bên trong biến `pod` của nơi gọi!

---

### 08. Đặc Quyền Thứ Hai Cực Đắt Giá Của `const T&`: Nhận Được Cả Hằng Số & Giá Trị Tạm (`"..."`)!

Nhớ lại Định luật 3 ở Chặng 1: tham chiếu thường `std::string&` **bị cấm** gắn vào hằng chuỗi tạm `"..."` hay biểu thức ghép chuỗi `a + b`. Nếu anh lỡ viết `void PrintTitle(std::string& title)` (quên `const`), thì:
```cpp
// void PrintTitleWrong(std::string& title);
// PrintTitleWrong("Kiem ke Hach Re"); // ❌ LỖI BIÊN DỊCH! Hằng tạm không truyền vào T& được!
```
Thế nhưng với **`const T&`**, vì anh đã thề danh dự với trình biên dịch là *"Tôi chỉ đọc chứ không bao giờ sửa!"*, C++ mở cửa cho phép **`const T&` gắn hợp lệ vào TẤT CẢ mọi loại đối số**:

```cpp
void PrintBanner(const std::string& title) {
    std::cout << "--- " << title << " ---\n";
}

// Trong main(): CẢ 4 CÁCH GỌI DƯỚI ĐÂY ĐỀU CHẠY MƯỢT MÀ 100%!
std::string dynamicName{"NODE-OMEGA"};
const std::string fixedName{"NODE-ALPHA"};

PrintBanner(dynamicName);                 // 1. Biến std::string thường -> OK (0 copy)!
PrintBanner(fixedName);                   // 2. Biến const std::string  -> OK (0 copy)!
PrintBanner("Tram Trinh Sat Bong Toi");   // 3. Hằng chuỗi "..." tạo đối tượng tạm -> OK!
PrintBanner("Khu vuc: " + dynamicName);   // 4. Kết quả tạm của phép nối chuỗi +   -> OK!
```
*(Ở trường hợp 3 và 4, C++ tự động giữ cho đối tượng `std::string` tạm thời sống khỏe mạnh suốt thời gian hàm `PrintBanner` thực thi, rồi mới dọn dẹp khi hàm `PrintBanner` chạy xong!).* Đó là lý do từ hôm nay trở đi, **99% các tham số chuỗi chỉ đọc trong hàm C++ của anh sẽ mang chữ ký `const std::string&`**!

---

### 09. Bảng Luật Vàng Chọn Chữ Ký Tham Số Chuẩn Kỹ Sư C++ (*C++ Core Guidelines F.15 & F.16*)

Một câu hỏi rất thông minh mà người học sâu hay thắc mắc:
> *"Nếu `const T&` tốt như vậy, có nên viết `const int& hp`, `const bool& flag`, `const ExpeditionState& state` cho cả mấy kiểu nhỏ xíu không em?"*

Câu trả lời chuẩn xác theo *C++ Core Guidelines (F.16)* là: **KHÔNG! Với các kiểu nhỏ gọn nguyên thủy khi chỉ đọc, hãy cứ truyền thẳng theo giá trị `T` (`int hp`, `bool flag`, `ExpeditionState state`)!**
**Vì sao?** Hãy nhìn thẳng vào con số byte phần cứng ở Mục 04:
- Một biến `int` hay `enum class` chỉ nặng `4` byte (một biến `bool` hay `char` chỉ `1` byte; một `double` chỉ `8` byte). Chép thẳng con số `4` byte vào thanh ghi CPU là nhanh nhất có thể!
- Nếu anh bọc nó thành `const int&`, máy lại phải truyền `8` byte địa chỉ trên máy 64-bit, rồi vào trong hàm CPU phải nhảy thêm 1 bước lần theo địa chỉ đó ra RAM để đọc con số `4` byte (*pointer indirection*) — vừa dài chữ ký vô ích vừa chậm hơn chép thẳng giá trị!

Hãy lưu ngay **Bảng Quyết Định Chữ Ký Tham Số Hàm** này làm kim chỉ nam cho toàn bộ các bài sau:

| Mục đích của hàm với tham số | Nhóm kiểu Nhỏ & Rẻ (`int`, `double`, `bool`, `char`, `enum class`) | Nhóm kiểu Phức tạp / Có thể lớn (`std::string`, `std::vector<...>`, `struct` nhiều trường) |
| :--- | :--- | :--- |
| **1. Chỉ Đọc** *(Không sửa biến của nơi gọi — 80% các trường hợp)* | Truyền giá trị **`T`**<br>*(vd: `int addQty`, `ExpeditionState state`)* | Truyền tham chiếu hằng **`const T&`**<br>*(vd: `const std::string& id`, `const DuplioCargoPod& pod`)* |
| **2. Cần Sửa Trực Tiếp Biến Của Nơi Gọi** *(In/Out hoặc Out)* | Truyền tham chiếu thường **`T&`**<br>*(vd: `int& outChoice`, `bool& outEof`)* | Truyền tham chiếu thường **`T&`**<br>*(vd: `SporeItem& item`, `DuplioCargoPod& pod`)* |
| **3. Cố tình cần 1 bản sao riêng để nhào nặn cục bộ** *(Hiếm gặp)* | Truyền giá trị **`T`** | Truyền giá trị **`T`** *(hoặc nhận `const T&` rồi chủ động tạo bản sao có tên rõ ràng trong thân hàm)* |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Dựa vào Bảng Quyết Định ở Mục 09, hãy chọn kiểu tham số chuẩn nhất cho 3 tham số của hàm kiểm tra xem cá thể `Duplio` có nhặt thêm nổi `addedCount` mảnh của vật phẩm có mã `itemId` vào khoang `pod` hay không (hàm **chỉ kiểm tra thử**, không sửa khoang!):
> `bool CanFitMoreItem( ___ pod, ___ itemId, ___ addedCount );`
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> Chữ ký chuẩn mực 100% là:
> ```cpp
> bool CanFitMoreItem(
>     const DuplioCargoPod& pod,
>     const std::string& itemId,
>     int addedCount);
> ```
> - `pod` (`struct` chứa `vector`) và `itemId` (`std::string`) chỉ đọc → dùng **`const T&`** (`0` sao chép, khóa cấm sửa, `itemId` nhận được cả `"theiti_shard"` trực tiếp!).
> - `addedCount` (`int` `4` byte nhỏ gọn) chỉ đọc → truyền giá trị **`int`** gọn nhẹ nhất!
> </details>

---

# CHẶNG 3 — PHẦN III. MẢNH GHÉP HOÀN HẢO CHO DUYỆT DANH SÁCH: `auto` vs `auto&` vs `const auto&` & HAI BẪY THỜI GIAN SỐNG

### 10. Khép Vòng Cung Bài 018 – 019 – 021: Ba Chế Độ Duyệt `Range-based for`

Anh còn nhớ ở Bài 018 ta phát hiện `for (auto item : pouch)` tạo bản sao nên sửa không ăn vào kho gốc, và ở Bài 019 trình biên dịch GCC bật cờ `-Wrange-loop-construct` nhắc nhở khi ta viết `for (const auto item : pouch)` trên `SporeItem` chứa `std::string` chứ?

Bây giờ đặt cả **3 biến thể** lên bàn cân bộ nhớ, bức tranh toàn cảnh khớp lại không lệch một li:

```cpp
// 1. BẢN SAO (Copy): Tạo 1 biến SporeItem mới trên Stack ở mỗi bước lặp (Tốn công chép string!)
for (auto itemCopy : pod.slots) { ... }

// 2. THAM CHIẾU SỬA ĐỔI (Mutable Reference): itemRef là bí danh nối thẳng vào từng SporeItem trên Heap!
for (auto& itemRef : pod.slots) {
    itemRef.shieldWrapPerUnit += 1; // SỬA TRỰC TIẾP DỮ LIỆU GỐC TRONG VECTOR! 0 byte sao chép!
}

// 3. THAM CHIẾU CHỈ ĐỌC (Const Reference - CHUẨN VÀNG KHI ĐỌC VECTOR!):
for (const auto& item : pod.slots) {
    // 0 byte sao chép chuỗi + Cấm sửa nhầm + Sạch 0 cảnh báo dưới -Wall -Wextra -Werror!
    totalWeight += CalculateSlotWeight(item);
}
```

| Cú pháp vòng lặp | Tạo bản sao phần tử? | Sửa được phần tử gốc trong `vector`? | Khi nào sử dụng? |
| :--- | :---: | :---: | :--- |
| **`for (const auto& x : vec)`** | **KHÔNG (`0` copy)** | **KHÔNG (Khóa `const`)** | **Mặc định số 1** cho mọi vòng lặp chỉ đọc, in ấn, tính tổng, lọc, tìm kiếm trên `vector` chứa `struct` / `std::string`! *(Với `vector<int>`, dùng `const auto x` hay `const auto& x` đều sạch và tốt như nhau).* |
| **`for (auto& x : vec)`** | **KHÔNG (`0` copy)** | **CÓ (Sửa trực tiếp!)** | Khi muốn **cập nhật giá trị** của từng phần tử (hoặc các phần tử thỏa điều kiện) ngay tại chỗ trong `vector` mà không cần biết chỉ số vị trí `idx`! |
| **`for (auto x : vec)`** | **CÓ (Chép mỗi bước)** | **KHÔNG (Bẫy bản sao!)** | Hầu như **không dùng** trên `vector<Struct>` / `vector<string>`, trừ trường hợp cực hiếm khi cố tình cần một bản nháp tạm để biến đổi cục bộ mà giữ nguyên bản gốc. |

---

### 11. Khi Đã Có `auto&` và `const auto&`, Khi Nào Vẫn Cần Vòng Lặp Chỉ Số `idx` (Bài 017)?

Có `auto&` rồi, chúng ta không còn phải dùng vòng lặp chỉ số `for (int idx{0}; ...)` chỉ vì lý do *"muốn sửa phần tử gốc"* như ở Bài 018–019 nữa! Tuy nhiên, vòng lặp chỉ số `idx` vẫn giữ **4 lãnh địa độc quyền** không thể thay thế:
1. **Cần trả về vị trí chỉ số `idx`** (như hàm `FindSlotIndexById` trả về `0..N-1` hoặc `-1`).
2. **Cần đối chiếu 2 phần tử ở vị trí liên tiếp nhau** (`vec[idx]` và `vec[idx + 1]`).
3. **Cần duyệt ngược từ cuối về đầu** hoặc duyệt cách quãng / chỉ duyệt một nửa danh sách.
4. *(Lưu ý an toàn từ Bài 018 vẫn giữ nguyên hiệu lực 100%)*: Dù dùng `for (auto& x : vec)` hay `for (const auto& x : vec)`, anh vẫn **TUYỆT ĐỐI KHÔNG ĐƯỢC gọi `vec.push_back(...)`, `vec.pop_back()` hay `vec.clear()` làm thay đổi kích thước của chính `vec` đang được duyệt**!

---

### 12. Cạm Bẫy Thời Gian Sống Số 1 (*Lifetime Trap*): CẤM Tuyệt Đối Trả Về Tham Chiếu Tới Biến Cục Bộ!

Khi mới thấy `const T&` tiết kiệm chi phí sao chép, nhiều người hưng phấn quá đà đến mức đem `const T&` gắn luôn lên... **kiểu trả về (`return type`)** của hàm tạo dữ liệu mới! Hãy nhìn thẳng vào thảm họa bộ nhớ dưới đây để **không bao giờ** đặt chân vào:

```cpp
// ☠️ THẢM HỌA UNDEFINED BEHAVIOR: Trả về tham chiếu tới biến cục bộ sắp chết!
const SporeItem& MakeBrokenItem() {
    SporeItem temp{"theiti_core", "Loi Theiti", 12, 3, 1}; // temp nằm trên khung Stack của MakeBrokenItem
    return temp; // ❌ NGUY HIỂM CHẾT NGƯỜI!
} // <--- Ngay tại dấu '}' này, khung Stack của MakeBrokenItem bị THU HỒI, biến temp BỊ HỦY SẠCH!
```

**Chuyện gì xảy ra trên bộ nhớ *Stack* (ôn lại Bài 011)?**
1. Biến `temp` (cùng 2 chuỗi `std::string` của nó) được sinh ra trên khung *Stack* riêng của hàm `MakeBrokenItem`.
2. Ngay khoảnh khắc lệnh `return` hoàn tất và hàm `MakeBrokenItem` kết thúc tại dấu `}`, hàm hủy của `temp` chạy ngay lập tức — giải phóng sạch bộ nhớ chuỗi và trả vùng *Stack* đó về cho hệ thống!
3. Thứ mà nơi gọi ngoài `main()` nhận được là một **Tham chiếu treo lơ lửng (*Dangling Reference*)** — một cái nhãn dán vào... ngôi mộ trống của một biến đã chết! Đọc vào đó sẽ lấy ra rác bộ nhớ hoặc đánh sập chương trình ngay tức khắc! *(May mắn thay, khi bật `-Wall -Werror` trên GCC hoặc `/W4` trên Visual Studio, trình biên dịch sẽ hét lên cứu anh với lỗi `-Wreturn-local-addr` / `C4172: returning address of local variable or temporary`!).*

> **Quy tắc bất di bất dịch cho Kiểu Trả Về của hàm:**
> Khi một hàm **tạo ra một giá trị mới hoặc một kết quả tính toán mới bên trong thân hàm** (như `MakeSafeSporeItem(...)`, `StateToBadge(...)`, `a + b`), kiểu trả về của hàm **LUÔN LUÔN là trả theo giá trị (`SporeItem`, `std::string`, `int`)**! *(Trình biên dịch C++17/C++20 có cơ chế tối ưu hóa cực mạnh tên là RVO / Copy Elision giúp xây thẳng kết quả trả về vào biến hứng ở `main()` mà gần như không tốn chi phí sao chép thừa!).*

---

### 13. Cạm Bẫy Thời Gian Sống Số 2: Giữ Tham Chiếu Tới Phần Tử `vector` Rồi Gọi `push_back`!

Hãy nhớ lại cơ chế *Heap Reallocation* của `std::vector` mà anh đã học rất kỹ ở **Bài 017**: khi số phần tử chạm trần `capacity`, một lệnh `push_back` tiếp theo sẽ khiến `vector` xin một dải đất *Heap* mới rộng hơn, dọn toàn bộ phần tử sang nhà mới rồi **đập bỏ dải đất *Heap* cũ**!

Vì vậy, hãy nhìn đoạn code ẩn chứa bom nổ chậm này:
```cpp
// ☠️ BOM NỔ CHẬM: Giữ bí danh tới phần tử vector qua một lệnh push_back!
SporeItem& firstSlot{pod.slots[0]};      // firstSlot gắn chặt vào địa chỉ nhà cũ trên Heap!
pod.slots.push_back(SporeItem{"x", "Mau Moi", 5, 1, 1}); // Nếu vượt capacity -> dải Heap cũ BỊ HỦY!
// firstSlot.quantity += 1;              // ❌ NỔ TUNG! firstSlot vẫn chỉ vào ngôi nhà cũ đã bị giải phóng!
```

**Kỷ luật phòng vệ đơn giản tuyệt đối:**
- Không giữ biến tham chiếu lẻ (`SporeItem& ref = vec[0];`) vắt ngang qua bất kỳ câu lệnh nào có thể thêm/xóa phần tử của `vec` (`push_back`, `clear`...).
- Nếu vừa gọi `pod.slots.push_back(...)` xong và muốn truy cập phần tử đầu tiên, hãy gọi lại trực tiếp `pod.slots[0].quantity += 1;` (lúc này toán tử `[]` sẽ đi theo con trỏ `data` mới nhất của `pod.slots` xuống đúng ngôi nhà *Heap* mới, an toàn 100%!). *(Chúng ta sẽ đào sâu trọn vẹn chủ đề Quyền sở hữu & Tham chiếu hết hiệu lực này tại **Bài 029**!).*

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Anh muốn viết một vòng lặp quét qua `std::vector<SporeItem> slots` để **giảm `quantity` đi `1` đơn vị** cho tất cả những ngăn nào đang có `quantity > 0`.
> Trong 3 dòng dưới đây, dòng nào **đúng và gọn nhất** theo chuẩn C++20 Bài 021?
> - `(A)` `for (auto item : slots) { if (item.quantity > 0) { --item.quantity; } }`
> - `(B)` `for (const auto& item : slots) { if (item.quantity > 0) { --item.quantity; } }`
> - `(C)` `for (auto& item : slots) { if (item.quantity > 0) { --item.quantity; } }`
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> Đáp án chính xác là **`(C)` `for (auto& item : slots)`**!
> - `(A)` biên dịch chạy được nhưng **sai logic** vì chỉ trừ trên bản sao `item`, mảng `slots` gốc không hề giảm!
> - `(B)` bị **lỗi biên dịch** vì `const auto&` khóa chỉ đọc, không cho phép `--item.quantity`.
> - `(C)` dùng tham chiếu thường `auto&` nên sửa trực tiếp từng phần tử gốc trên *Heap* với `0` byte sao chép!
> </details>

---

# CHẶNG 4 — PHẦN IV. BỐN MẪU THIẾT KẾ THỰC CHIẾN VỚI `T&` & `const T&` TRONG *PROTOTYPE OF DEVOURER*

### 14. Mẫu 1: Hàm Giao Dịch `bool Try...(Target&, ...)` — Kết Hợp Hoàn Hảo Với *Validate Before Mutate*

Ở Bài 019 và 020, để biết một thao tác lên kho hay lên chuyến đi có thành công hay không mà vẫn cập nhật được dữ liệu, ta phải tạo `struct` bọc cả cờ `bool ok` lẫn bản sao mới của cả đối tượng lớn.
Từ Bài 021, mẫu thiết kế kinh điển nhất trong các codebase C++ thực tế và Unreal Engine hiện ra cực kỳ thanh lịch:
- **Tên hàm bắt đầu bằng động từ `Try...`** (báo hiệu thao tác có thể bị từ chối nếu vi phạm quy tắc game).
- **Kiểu trả về là `bool`** (`true` = đã kiểm tra hợp lệ và cập nhật xong; `false` = vi phạm quy tắc, từ chối giao dịch).
- **Đối tượng cần cập nhật truyền qua `T&`**, các thông tin tra cứu truyền qua `const T&` (chuỗi/struct) hoặc `T` (số nguyên):

```cpp
bool TryAddStockToPod(DuplioCargoPod& pod, const std::string& targetId, int addQty) {
    // 1. VALIDATE TRƯỚC (Chưa đụng một ngón tay nào vào biến gốc pod!)
    if (addQty <= 0) {
        return false;
    }
    const int idx{FindSlotIndexById(pod, targetId)};
    if (idx < 0) {
        return false;
    }
    const int addedWeight{CalculateEffectiveUnitWeight(pod.slots[idx]) * addQty};
    if (CalculatePodTotalWeight(pod) + addedWeight > pod.maxWeightGrams) {
        return false; // Quá tải -> Thoát ngay, pod gốc bên ngoài giữ nguyên 100%!
    }

    // 2. MUTATE SAU (Mọi chốt bảo vệ đã qua -> Cập nhật thẳng lên bản gốc!)
    pod.slots[idx].quantity += addQty;
    return true;
}
```

---

### 15. Mẫu 2: Giao Dịch Nguyên Tử Giữa Hai Thực Thể Độc Lập (`pod&` ↔ `vault&`)

Hãy nhớ lại Bài tập G của Bài 019: khi cá thể `Duplio` mang vật phẩm về nộp cho kho Hạch Rễ `MyceliumNode`, ta cần **vừa trừ số lượng trong `pod` của `Duplio`, vừa cộng điểm sinh khối/tinh thể vào `vault` của `MyceliumNode`**.
Với hai tham số tham chiếu `DuplioCargoPod& pod` và `MyceliumNodeVault& vault`, một hàm duy nhất có thể điều phối giao dịch giữa hai thực thể sống trong `main()` mà **không tốn một lần sao chép mảng nào**:

```cpp
bool TryTransferItemToVault(
    DuplioCargoPod& pod,
    MyceliumNodeVault& vault,
    const std::string& targetId,
    int transferQty) {
    if (transferQty <= 0) {
        return false;
    }
    const int idx{FindSlotIndexById(pod, targetId)};
    if (idx < 0) {
        return false;
    }

    // Bước 1: Thử rút hàng từ ngăn vật phẩm gốc (pod.slots[idx] truyền vào SporeItem&!)
    if (!TryChangeItemQuantity(pod.slots[idx], -transferQty)) {
        return false; // Không đủ số lượng -> cả pod lẫn vault đều nguyên vẹn!
    }

    // Bước 2: Rút thành công -> cộng thẳng vào kho Hạch Rễ gốc!
    if (targetId == "theiti_shard") {
        vault.purifiedTheitiShards += transferQty;
    } else {
        vault.storedBiomassPoints += (transferQty * pod.slots[idx].unitWeight);
    }
    return true;
}
```
> **Điểm nhấn cơ chế đáng chú ý:** Nhìn dòng `TryChangeItemQuantity(pod.slots[idx], -transferQty)`! Biểu thức `pod.slots[idx]` chỉ thẳng tới đối tượng `SporeItem` thứ `idx` nằm trên *Heap*, và truyền nó vào tham số `SporeItem& item` của `TryChangeItemQuantity` tạo ra một bí danh nối thẳng xuống đúng ô nhớ *Heap* đó! Các hàm nhỏ dùng `T&` có thể ghép tầng lên nhau mượt mà như lắp hình Lego!

---

### 16. Mẫu 3: Bàn Cân Giữa "Tham Số Đầu Ra (`int& outValue`)" và "Trả Về `struct` Nhỏ"

Khi một hàm nhỏ (như hàm đọc số nguyên an toàn từ bàn phím) cần trả về kết quả kèm trạng thái thành công/thất bại, giờ đây anh có **2 vũ khí đều chuẩn C++20**:

1. **Cách 1 — Trả về `struct` nhỏ (như `IntInputResult ReadIntClean(...)` ở Bài 019–020):**
   - Rất hợp khi nhóm dữ liệu trả về là những con số nhỏ gắn thành một khái niệm tự nhiên (`{ok, eofReached, value}` chỉ nặng ~`8` byte), cho phép nơi gọi dùng `const IntInputResult res{ReadIntClean(...)};` bất biến rất đẹp (*C++ Core Guidelines F.20 khuyến khích trả về struct nhỏ khi hợp nghĩa!*).
2. **Cách 2 — Hàm `bool TryReadInt(const std::string& prompt, int& outValue, bool& outEof)` dùng tham số đầu ra (*Output Parameter*):**
   - Rất quen thuộc trong API của Unreal Engine 5 (ví dụ `LineTraceSingleByChannel(FHitResult& OutHit, ...)` trả `bool` cho phép đặt gọn ngay trong điều kiện `if (TryReadInt(..., choice, eof))`!).
   - **Kỷ luật bắt buộc khi viết tham số đầu ra `outValue`:** Đặt tiền tố tên tham số là **`out...`** cho dễ nhận diện, và đọc dữ liệu vào một biến nháp `int temp{0};` trước — **chỉ ghi đè `outValue = temp;` khi lần đọc đã thành công 100%**, tránh làm bẩn biến bên ngoài khi đọc lỗi!

Anh thành thạo cả 2 cách thì đọc bất kỳ thư viện C++ hiện đại hay source code Unreal Engine 5 nào cũng hiểu ngay lập tức ý đồ của tác giả!

---

### 17. Mẫu 4: Quét & Biến Đổi Đồng Loạt Cả Danh Sách Bằng `for (auto& item : pod.slots)`

Trong *Prototype of Devourer*, khi `Duplio` bò trườn qua bùn lầy ngoài vùng tối, lớp màng nhầy chắn phát quang trên mỗi mẫu vật bị bùn tro bám dày nặng trịch (`shieldWrapPerUnit` phình lên `3–4g` mỗi đơn vị). Ngay khi `Duplio` lết về tới vùng phủ sóng sinh học của `MyceliumNode`, hệ sợi nấm cộng sinh tự động gột sạch lớp bùn thừa trên **tất cả các mẫu vật trong túi**, đưa `shieldWrapPerUnit` về mức tối ưu `1g` để giải phóng tải trọng!

Với `for (auto& item : pod.slots)`, toàn bộ cơ chế gameplay đó chỉ gói gọn trong vài dòng trong vắt:
```cpp
int ShedExcessWrapInSafeZone(DuplioCargoPod& pod) {
    int gramsSaved{0};
    for (auto& item : pod.slots) {
        if (item.shieldWrapPerUnit > 1) {
            const int reducedPerUnit{item.shieldWrapPerUnit - 1};
            gramsSaved += (reducedPerUnit * item.quantity);
            item.shieldWrapPerUnit = 1; // Sửa trực tiếp từng phần tử gốc trên Heap!
        }
    }
    return gramsSaved;
}
```

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> Trong hàm `ShedExcessWrapInSafeZone` ở ngay trên, nếu ai đó lỡ tay đổi chữ ký hàm thành `int ShedExcessWrapInSafeZone(const DuplioCargoPod& pod)` (thêm `const` vào `pod`), thì biến `item` bên trong `for (auto& item : pod.slots)` sẽ tự động được `auto&` suy ra thành kiểu gì, và dòng `item.shieldWrapPerUnit = 1;` sẽ xảy ra chuyện gì?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> - Vì `pod` bị khóa `const`, thành viên `pod.slots` cũng tự động bị khóa `const`! Do đó `auto& item` sẽ tự động suy ra `item` có kiểu là **`const SporeItem&`** (chứ không bao giờ cho phép phá khóa `const`!).
> - Dòng `item.shieldWrapPerUnit = 1;` sẽ **báo lỗi biên dịch ngay lập tức**! Tính bảo toàn `const` (*const-correctness*) của C++ lan truyền chặt chẽ từ vỏ `struct` cha xuống tận từng phần tử bên trong `std::vector` con!
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB — 2 CHƯƠNG TRÌNH C++20 HOÀN CHỈNH & MA TRẬN KIỂM THỬ

Cả 2 chương trình dưới đây đều biên dịch và chạy thực tế đạt **`0` lỗi, `0` cảnh báo** dưới bộ cờ nghiêm ngặt nhất `g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror` (kể cả mọi vòng lặp `for (const auto& ...)` trên `struct` chứa `std::string`!).

### 18. Lab 21.1: Giải Phẫu Bí Danh `T&`, `const T&` & Ba Chế Độ Duyệt `std::vector` (`lab21_1_reference_anatomy.cpp`)

```cpp
#include <iostream>
#include <string>
#include <vector>

struct SporeItem {
    std::string id{""};
    std::string displayName{""};
    int unitWeight{0};
    int shieldWrapPerUnit{0};
    int quantity{0};
};

// 1. Truyền BẢN SAO (Pass-by-Value): Mọi chỉnh sửa chỉ nằm trên bản sao rồi biến mất!
void AddQuantityByValueBroken(SporeItem itemCopy, int delta) {
    itemCopy.quantity += delta;
}

// 2. Truyền THAM CHIẾU THƯỜNG (T&): Sửa trực tiếp đối tượng gốc của nơi gọi!
bool TryAddQuantityByRef(SporeItem& itemRef, int delta) {
    if (itemRef.quantity + delta < 0) {
        return false; // Chặn âm số lượng, giữ nguyên biến gốc
    }
    itemRef.quantity += delta;
    return true;
}

// 3. Truyền THAM CHIẾU HẰNG (const T&): Chỉ đọc trực tiếp biến gốc, 0 byte sao chép chuỗi!
int CalculateSlotWeight(const SporeItem& item) {
    // Nếu cố tình viết: item.quantity = 0; -> Trình biên dịch BÁO LỖI ĐỎ ngay lập tức!
    if (item.quantity <= 0) {
        return 0;
    }
    return (item.unitWeight + item.shieldWrapPerUnit) * item.quantity;
}

// const std::string& nhận được CẢ biến std::string lẫn hằng chuỗi tạm "..."!
void PrintBanner(const std::string& title) {
    std::cout << "--- " << title << " ---\n";
}

int main() {
    std::cout << "=== LAB 21.1: GIAI PHAU BI DANH T&, CONST T& & DUYET VECTOR ===\n\n";

    // --- THÍ NGHIỆM 1: BÍ DANH (ALIAS) GẮN CHẶT VĨNH VIỄN VÀO BIẾN GỐC ---
    PrintBanner("Thi nghiem 1: Bi danh int& va tinh khong the doi chu (Non-reseatable)");
    int duplioHp{40};
    int reserveHp{50};
    int& activeHpRef{duplioHp}; // activeHpRef là tên gọi thứ hai của chính ô nhớ duplioHp!

    activeHpRef -= 12; // Trừ thẳng vào ô nhớ của duplioHp
    std::cout << "Sau activeHpRef -= 12 -> duplioHp = " << duplioHp << " (doi truc tiep!)\n";

    // Bẫy nhận thức: Phép gán dưới đây KHÔNG đổi activeHpRef sang trỏ vào reserveHp,
    // mà CHÉP GIÁ TRỊ 50 của reserveHp đè thẳng vào ô nhớ duplioHp!
    activeHpRef = reserveHp;
    activeHpRef -= 5;
    std::cout << "Sau activeHpRef = reserveHp va -= 5 -> duplioHp = " << duplioHp
              << " | reserveHp van = " << reserveHp << "\n\n";

    // --- THÍ NGHIỆM 2: BẢN SAO vs THAM CHIẾU TRÊN HÀM XỬ LÝ STRUCT ---
    PrintBanner("Thi nghiem 2: Goi ham truyen T vs T& vs const T&");
    SporeItem core{"theiti_core", "Loi Tinh The Theiti", 12, 3, 2};

    AddQuantityByValueBroken(core, 10);
    std::cout << "Sau AddQuantityByValueBroken(+10) : core.quantity = "
              << core.quantity << " (KHONG DOI!)\n";

    TryAddQuantityByRef(core, 3);
    std::cout << "Sau TryAddQuantityByRef(+3)       : core.quantity = "
              << core.quantity << " | Nang = " << CalculateSlotWeight(core) << "g\n\n";

    // --- THÍ NGHIỆM 3: BA CHẾ ĐỘ DUYỆT RANGE-BASED FOR TRÊN VECTOR<STRUCT> ---
    PrintBanner("Thi nghiem 3: for (auto) vs for (auto&) vs for (const auto&)");
    std::vector<SporeItem> pouch{
        core,
        SporeItem{"mycelium_gel", "Dich Nhay Hoi Phuc", 6, 2, 4},
        SporeItem{"invader_cell", "Pin Nang Luong Invader", 16, 4, 1}
    };

    // Chế độ A: auto (Bản sao - sửa vô tác dụng)
    for (auto slotCopy : pouch) {
        slotCopy.shieldWrapPerUnit += 99;
    }

    // Chế độ B: auto& (Tham chiếu thường - nâng cấp màng chắn +1g trực tiếp lên mọi phần tử gốc!)
    for (auto& slotRef : pouch) {
        slotRef.shieldWrapPerUnit += 1;
    }

    // Chế độ C: const auto& (Tham chiếu hằng - chuẩn vàng chỉ đọc 0-copy, sạch 0 warning với -Wall -Werror!)
    int totalWeight{0};
    for (const auto& slot : pouch) {
        const int w{CalculateSlotWeight(slot)};
        totalWeight += w;
        std::cout << "  * [" << slot.id << "] " << slot.displayName
                  << " | Don vi: (" << slot.unitWeight << "+" << slot.shieldWrapPerUnit
                  << ")g x " << slot.quantity << " = " << w << "g\n";
    }
    std::cout << "=> Tong tai trong khoang (0-copy read): " << totalWeight << "g\n";

    return 0;
}
```

#### Kết quả chạy thực tế đã kiểm chứng của Lab 21.1
```text
=== LAB 21.1: GIAI PHAU BI DANH T&, CONST T& & DUYET VECTOR ===

--- Thi nghiem 1: Bi danh int& va tinh khong the doi chu (Non-reseatable) ---
Sau activeHpRef -= 12 -> duplioHp = 28 (doi truc tiep!)
Sau activeHpRef = reserveHp va -= 5 -> duplioHp = 45 | reserveHp van = 50

--- Thi nghiem 2: Goi ham truyen T vs T& vs const T& ---
Sau AddQuantityByValueBroken(+10) : core.quantity = 2 (KHONG DOI!)
Sau TryAddQuantityByRef(+3)       : core.quantity = 5 | Nang = 75g

--- Thi nghiem 3: for (auto) vs for (auto&) vs for (const auto&) ---
  * [theiti_core] Loi Tinh The Theiti | Don vi: (12+4)g x 5 = 80g
  * [mycelium_gel] Dich Nhay Hoi Phuc | Don vi: (6+3)g x 4 = 36g
  * [invader_cell] Pin Nang Luong Invader | Don vi: (16+5)g x 1 = 21g
=> Tong tai trong khoang (0-copy read): 137g
```

---

### 19. Lab 21.2: Trạm Đồng Bộ Khoang `Duplio` & Kho Hạch Rễ `MyceliumNode` (`lab21_2_cargo_vault_sync.cpp`)

Hãy đặt chương trình này cạnh `Lab 19.2` để cảm nhận bước nhảy vọt về chất lượng kỹ thuật C++: mọi phép đọc trên `SporeItem`, `DuplioCargoPod`, `MyceliumNodeVault` và `std::string` đều đạt chuẩn **`const T&` (`0`-copy)**; mọi phép cập nhật kho và đồng bộ 2 chiều đều thực thi trực tiếp qua **`T&`** sạch gọn, chặt chẽ!

```cpp
#include <iostream>
#include <limits>
#include <string>
#include <vector>

struct SporeItem {
    std::string id{""};
    std::string displayName{""};
    int unitWeight{0};
    int shieldWrapPerUnit{0};
    int quantity{0};
};

struct DuplioCargoPod {
    std::string duplioTag{"DUP-14"};
    int maxWeightGrams{180};
    std::vector<SporeItem> slots{};
};

struct MyceliumNodeVault {
    std::string nodeCode{"NODE-OMEGA"};
    int storedBiomassPoints{50};
    int purifiedTheitiShards{0};
};

// =========================================================================
// NHÓM HÀM CHỈ ĐỌC (READ-ONLY): Dùng const T& cho struct/string/vector,
// và truyền giá trị trực tiếp cho kiểu nguyên thủy nhỏ (int, bool)!
// =========================================================================

int CalculateEffectiveUnitWeight(const SporeItem& item) {
    return item.unitWeight + item.shieldWrapPerUnit;
}

int CalculateSlotWeight(const SporeItem& item) {
    if (item.quantity <= 0) {
        return 0;
    }
    return CalculateEffectiveUnitWeight(item) * item.quantity;
}

int CalculatePodTotalWeight(const DuplioCargoPod& pod) {
    int total{0};
    // const auto& đọc thẳng phần tử gốc trên Heap: 0 byte chép chuỗi, 0 cảnh báo compiler!
    for (const auto& item : pod.slots) {
        total += CalculateSlotWeight(item);
    }
    return total;
}

int FindSlotIndexById(const DuplioCargoPod& pod, const std::string& targetId) {
    const int count{static_cast<int>(pod.slots.size())};
    for (int idx{0}; idx < count; ++idx) {
        if (pod.slots[idx].id == targetId) {
            return idx;
        }
    }
    return -1;
}

void PrintSyncDashboard(const DuplioCargoPod& pod, const MyceliumNodeVault& vault) {
    const int usedWeight{CalculatePodTotalWeight(pod)};
    std::cout << "\n==================================================================\n";
    std::cout << " [HACH RE " << vault.nodeCode << "] Sinh khoi tich luy: "
              << vault.storedBiomassPoints << " pts | Tinh the Theiti: "
              << vault.purifiedTheitiShards << " vien\n";
    std::cout << " [TUI " << pod.duplioTag << "] Tai trong: " << usedWeight << " / "
              << pod.maxWeightGrams << " g (Trong: "
              << (pod.maxWeightGrams - usedWeight) << " g)\n";
    std::cout << "------------------------------------------------------------------\n";

    if (pod.slots.empty()) {
        std::cout << "  (Khoang mang vac dang rong)\n";
    } else {
        int displayOrder{1};
        for (const auto& item : pod.slots) {
            std::cout << "  #" << displayOrder << " [" << item.id << "] "
                      << item.displayName << " | (" << item.unitWeight << "+"
                      << item.shieldWrapPerUnit << ")g x " << item.quantity
                      << " = " << CalculateSlotWeight(item) << "g\n";
            ++displayOrder;
        }
    }
    std::cout << "==================================================================\n";
}

// =========================================================================
// NHÓM HÀM SỬA ĐỔI DỮ LIỆU GỐC (MUTATING): Dùng T& để cập nhật trực tiếp!
// =========================================================================

// Đọc số nguyên an toàn, ghi kết quả trực tiếp vào biến gốc qua int& và bool&
bool TryReadInt(const std::string& prompt, int& outValue, bool& outEof) {
    std::cout << prompt;
    int temp{0};
    std::cin >> temp;

    if (std::cin.eof()) {
        outEof = true;
        return false;
    }
    outEof = false;

    if (std::cin.fail()) {
        std::cin.clear();
        std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
        return false;
    }

    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
    outValue = temp; // Chỉ ghi đè vào biến của nơi gọi KHI đọc thành công 100%!
    return true;
}

// Sửa trực tiếp số lượng của 1 SporeItem gốc qua SporeItem& (đúng trọng tâm thực hành Bài 021!)
bool TryChangeItemQuantity(SporeItem& item, int deltaQty) {
    if (deltaQty == 0) {
        return false;
    }
    if (item.quantity + deltaQty < 0) {
        return false; // Chặn âm số lượng, không chạm vào item.quantity!
    }
    item.quantity += deltaQty;
    return true;
}

// Cộng thêm số lượng vào khoang theo ID có kiểm tra trần tải trọng (sửa trực tiếp pod gốc!)
bool TryAddStockToPod(DuplioCargoPod& pod, const std::string& targetId, int addQty) {
    if (addQty <= 0) {
        return false;
    }
    const int idx{FindSlotIndexById(pod, targetId)};
    if (idx < 0) {
        return false;
    }

    const int addedWeight{CalculateEffectiveUnitWeight(pod.slots[idx]) * addQty};
    if (CalculatePodTotalWeight(pod) + addedWeight > pod.maxWeightGrams) {
        return false;
    }

    return TryChangeItemQuantity(pod.slots[idx], addQty);
}

// Chuyển vật phẩm từ Túi Duplio về Kho Hạch Rễ: Sửa ĐỒNG THỜI cả 2 biến gốc pod & vault (0 lần chép vector!)
bool TryTransferItemToVault(
    DuplioCargoPod& pod,
    MyceliumNodeVault& vault,
    const std::string& targetId,
    int transferQty) {
    if (transferQty <= 0) {
        return false;
    }
    const int idx{FindSlotIndexById(pod, targetId)};
    if (idx < 0) {
        return false;
    }

    // Thử trừ số lượng trên ngăn vật phẩm gốc trước (nếu không đủ số lượng sẽ tự trả false!)
    if (!TryChangeItemQuantity(pod.slots[idx], -transferQty)) {
        return false;
    }

    // Khi trừ túi thành công, cập nhật thẳng vào kho Hạch Rễ gốc!
    if (targetId == "theiti_shard") {
        vault.purifiedTheitiShards += transferQty;
    } else {
        vault.storedBiomassPoints += (transferQty * pod.slots[idx].unitWeight);
    }
    return true;
}

// Dùng for (auto& item : pod.slots) để gột rửa bùn nặng bám trên màng chắn khi về vùng rễ an toàn
int ShedExcessWrapInSafeZone(DuplioCargoPod& pod) {
    int gramsSaved{0};
    for (auto& item : pod.slots) {
        if (item.shieldWrapPerUnit > 1) {
            const int reducedPerUnit{item.shieldWrapPerUnit - 1};
            gramsSaved += (reducedPerUnit * item.quantity);
            item.shieldWrapPerUnit = 1; // Sửa trực tiếp từng phần tử gốc trên Heap!
        }
    }
    return gramsSaved;
}

int main() {
    DuplioCargoPod pod{
        .duplioTag = "DUP-14",
        .maxWeightGrams = 180,
        .slots = {
            SporeItem{"theiti_shard", "Manh Tinh The Theiti", 10, 4, 4},
            SporeItem{"dark_tissue", "Mo Sinh Khoi Nam Dem", 7, 3, 5},
            SporeItem{"invader_coil", "Cuon Cam Ung Invader", 14, 4, 2}
        }
    };
    MyceliumNodeVault vault{};

    std::cout << "=== LAB 21.2: TRAM DONG BO KHOANG DUPLIO & HACH RE (T& / CONST T&) ===\n";

    bool running{true};
    while (running) {
        PrintSyncDashboard(pod, vault);
        std::cout << "  [1] Nhat them so luong theo ID (Sua pod qua DuplioCargoPod&)\n"
                  << "  [2] Nop mau vat ve Hach Re (Sua dong thoi pod& va vault&)\n"
                  << "  [3] Got rua bun nang tren mang chan (for auto& tren pod.slots)\n"
                  << "  [0] Ket thuc phien dong bo\n";

        int choice{0};
        bool eof{false};
        if (!TryReadInt("Chon lenh [0-3]: ", choice, eof)) {
            if (eof) {
                std::cout << "\n[EOF] Dong ket noi an toan.\n";
                break;
            }
            std::cout << "[Loi nhap] Vui long nhap so nguyen [0-3]!\n";
            continue;
        }

        if (choice == 0) {
            std::cout << "[Hoan tat] Chot kho " << vault.nodeCode
                      << ": Theiti=" << vault.purifiedTheitiShards
                      << " | Sinh khoi=" << vault.storedBiomassPoints << " pts.\n";
            running = false;
        } else if (choice == 1) {
            std::cout << "Nhap ID vat pham can nhat them: ";
            std::string targetId{""};
            if (!std::getline(std::cin, targetId)) {
                break;
            }

            int addQty{0};
            if (!TryReadInt("Nhap so luong nhat them (> 0): ", addQty, eof)) {
                if (eof) {
                    break;
                }
                std::cout << "[Tu choi] So luong khong hop le!\n";
                continue;
            }

            if (TryAddStockToPod(pod, targetId, addQty)) {
                std::cout << "[Thanh cong] Da cong +" << addQty << " vao [" << targetId << "].\n";
            } else {
                std::cout << "[Tu choi] Sai ID, so luong <= 0, hoac vuot tai trong 180g! Du lieu goc giu nguyen.\n";
            }
        } else if (choice == 2) {
            std::cout << "Nhap ID vat pham nop ve Hach Re: ";
            std::string targetId{""};
            if (!std::getline(std::cin, targetId)) {
                break;
            }

            int transferQty{0};
            if (!TryReadInt("Nhap so luong nop (> 0): ", transferQty, eof)) {
                if (eof) {
                    break;
                }
                std::cout << "[Tu choi] So luong khong hop le!\n";
                continue;
            }

            if (TryTransferItemToVault(pod, vault, targetId, transferQty)) {
                std::cout << "[Dong bo] Da chuyen " << transferQty << " [" << targetId
                          << "] tu " << pod.duplioTag << " sang " << vault.nodeCode << "!\n";
            } else {
                std::cout << "[Tu choi] Khong tim thay ID hoac khong du so luong trong tui!\n";
            }
        } else if (choice == 3) {
            const int saved{ShedExcessWrapInSafeZone(pod)};
            std::cout << "[Got rua] Vung re an toan da lam nhe mang chan, giam duoc "
                      << saved << "g tai trong!\n";
        } else {
            std::cout << "[Canh bao] Lenh " << choice << " nam ngoai [0-3]!\n";
        }
    }

    return 0;
}
```

---

### 20. Bảng Hợp Đồng Hàm (*Function Contracts*), Ma Trận 10 Ca Kiểm Thử & Cách Đọc Chữ Ký Trong Visual Studio

#### Bảng Hợp đồng Hàm của Lab 21.2 (Chú ý cột Vai trò Tham số!)
| Tên hàm | Vai trò từng tham số (`[in]` chỉ đọc · `[in/out]` đọc & sửa gốc · `[out]` ghi kết quả) | Biến bên ngoài nào có thể đổi? | Đầu ra & Bất biến bảo vệ |
| :--- | :--- | :--- | :--- |
| `CalculatePodTotalWeight(pod)` | `[in] const DuplioCargoPod& pod` | **Không một biến nào!** (`const`) | Tổng khối lượng khoang (`0`-copy). |
| `FindSlotIndexById(pod, id)` | `[in] const DuplioCargoPod& pod`, `[in] const std::string& id` | **Không một biến nào!** | Chỉ số `[0..size-1]` hoặc `-1`. |
| `TryReadInt(prompt, outVal, outEof)` | `[in] const std::string& prompt`, `[out] int& outVal`, `[out] bool& outEof` | `outEof` luôn được cập nhật; `outVal` **chỉ đổi khi trả về `true`**! | `true` khi đọc số hợp lệ và đã dọn sạch `'\n'`. |
| `TryChangeItemQuantity(item, delta)` | `[in/out] SporeItem& item`, `[in] int delta` | `item.quantity` gốc đổi khi trả về `true` | Chặn tuyệt đối `delta == 0` và `quantity + delta < 0`. |
| `TryAddStockToPod(pod, id, addQty)` | `[in/out] DuplioCargoPod& pod`, `[in] const std::string& id`, `[in] int addQty` | `pod.slots[idx].quantity` gốc đổi khi trả về `true` | Tổng tải trọng sau giao dịch luôn `<= maxWeightGrams`. |
| `TryTransferItemToVault(pod, vault, id, qty)` | `[in/out] DuplioCargoPod& pod`, `[in/out] MyceliumNodeVault& vault`, `[in] const std::string& id`, `[in] int qty` | **Cả `pod` lẫn `vault` cùng đổi đồng bộ** khi trả về `true` | Giao dịch nguyên tử: nếu túi thiếu hàng thì cả 2 bên đều giữ nguyên 100%. |
| `ShedExcessWrapInSafeZone(pod)` | `[in/out] DuplioCargoPod& pod` | Mọi `slot.shieldWrapPerUnit > 1` trong `pod` hạ về `1` | Trả về số gam tải trọng đã giải phóng (`>= 0`). |

#### Ma Trận 10 Ca Kiểm Thử Đã Xác Minh Thực Tế Trên Lab 21.2

| Mã ca | Kịch bản thao tác | Kết quả thực tế & Bất biến kiểm chứng |
| :--- | :--- | :--- |
| **TC-01** | Khởi động (`4x14g + 5x10g + 2x18g`) | Tải trọng ban đầu `142 / 180 g` (Trống `38 g`); Kho `NODE-OMEGA` có `50 pts`, `0 Theiti`. |
| **TC-02** | Nhập `"abc"` hoặc `9` ở menu | `choice` không bị ghi rác; luồng `std::cin` tự phục hồi sạch sẽ. |
| **TC-03** | Lệnh `[1]`, cộng `+10` `"theiti_shard"` (`140g > 38g` trống) | Bị từ chối; biến gốc `pod.slots[0].quantity` giữ nguyên `4`. |
| **TC-04** | Lệnh `[1]`, cộng `+2` `"theiti_shard"` (`28g <= 38g` trống) | Thành công! Biến gốc tăng lên `6` viên, tải trọng `170 / 180 g` (Trống `10 g`). |
| **TC-05** | Lệnh `[3]` lần 1 (Gột rửa bùn màng chắn) | `for (auto&)` hạ màng chắn cả 3 ngăn về `1g`: tiết kiệm `(3x6) + (2x5) + (3x2) = 34g`! Tải trọng tụt xuống `136 / 180 g`. |
| **TC-06** | Lệnh `[3]` lần 2 ngay sau đó (Tính lũy đẳng *Idempotency*) | Mọi màng chắn đã ở mức `1g` → tiết kiệm `0g`, không làm tụt màng chắn xuống `0` hay âm! |
| **TC-07** | Lệnh `[1]`, cộng tiếp `+3` `"theiti_shard"` (nay mỗi viên chỉ `11g`!) | Nhờ gột bùn trước đó nên nhặt vừa (`33g <= 44g` trống)! SL `"theiti_shard"` lên `9` viên (`169 / 180 g`). |
| **TC-08** | Lệnh `[2]`, thử nộp `20` `"theiti_shard"` (chỉ có `9`) | Bị từ chối! Cả `pod` (`9` viên) lẫn `vault` (`0` viên) không suy suyển! |
| **TC-09** | Lệnh `[2]`, nộp `5` `"theiti_shard"` về Hạch Rễ | Đồng bộ cả 2 biến gốc: túi còn `4` viên (`114 / 180 g`), kho `NODE-OMEGA` tăng lên **`5` viên `Theiti`**! |
| **TC-10** | Lệnh `[2]`, nộp `3` `"dark_tissue"` (`unitWeight=7`) rồi bấm `[0]` | Túi còn `2` mô nấm (`90 / 180 g`), sinh khối Hạch Rễ tăng `50 + 21 = 71 pts`, thoát sạch! |

> [!TIP]
> **Mẹo đọc nhanh chữ ký hàm trên Visual Studio 2022:**
> Khi anh gõ lệnh gọi hàm `TryTransferItemToVault(pod, vault, ...)` trong `main()`, ở vị trí gọi hàm C++ **không bắt gõ thêm dấu `&` nào cả** (trông giống hệt lời gọi truyền bản sao!). Vì vậy trên Visual Studio, chỉ cần rê chuột lên tên hàm (hoặc nhấn `Ctrl + Shift + Space` mở *Parameter Info*), nhìn xem tham số nào có **`&` không `const`** — đó chính xác là những biến của anh có thể bị hàm sửa đổi sau dòng lệnh đó!

---

### 21. Workflow Phối Hợp Cùng AI Ở Bài 021: Kiểm Toán Chữ Ký (*Signature Audit*)

Bắt đầu từ Bài 021, mỗi khi AI sinh cho anh một nhóm hàm xử lý gameplay, anh **đừng đọc phần thân hàm `{ ... }` vội**, mà hãy lướt mắt kiểm tra **dòng chữ ký đầu tiên của từng hàm** bằng 3 quy tắc lọc lỗi trong 10 giây:
1. Hàm mang tên chỉ đọc (`Calculate...`, `Find...`, `Can...`, `Is...`, `Print...`) mà lại nhận `std::vector` / `std::string` / `struct` **không có `const` hoặc không có `&`** → yêu cầu AI đổi ngay sang **`const T&`**!
2. Hàm mang tên hành động sửa đổi (`Add...`, `Apply...`, `Update...`, `Reset...`) trả về `void` hoặc `bool` mà tham số đối tượng lại **quên dấu `&`** → **BUG SỬA BẢN SAO 100%!**
3. Hàm có kiểu trả về là `T&` hoặc `const T&` → lập tức soi dòng `return` bên trong xem nó có trót trả về một biến cục bộ sinh ra trong thân hàm không!

---

# CHẶNG 6 — PHẦN VI. HỆ THỐNG 8 BÀI TẬP THỰC HÀNH TỰ LUYỆN (CÓ ĐÁP ÁN ĐỐI CHIẾU)

### Bài A. Luyện Phản Xạ Chọn Chữ Ký Tham Số Chuẩn C++20
Hãy điền kiểu tham số chuẩn xác nhất (`T`, `T&`, hoặc `const T&`) cho từng vị trí đánh số `(1)..(8)` trong các khai báo hàm dưới đây của *Prototype of Devourer*:
1. Hàm chỉ kiểm tra xem cá thể `Duplio` còn sống không dựa trên máu hiện tại (`int`):
   `bool IsDuplioAlive( (1)___ currentHp );`
2. Hàm đếm số lượng Hạch Rễ đang bị đèn pha chiếu trong toàn mạng lưới (`std::vector<MyceliumNodeRecord>`):
   `int CountExposedNodes( (2)___ network );`
3. Hàm nâng cấp bán kính vùng an toàn trực tiếp lên một bản ghi Hạch Rễ (`MyceliumNodeRecord`) thêm `extraMeters` (`int`):
   `bool TryExpandNodeRadius( (3)___ node, (4)___ extraMeters );`
4. Hàm định dạng một dòng nhật ký cảnh báo nhận vào tên khu vực (`std::string`, có thể truyền trực tiếp `"SECTOR-7"`) và mức báo động (`InvaderLightMode` — một `enum class`):
   `std::string BuildAlertLine( (5)___ sectorName, (6)___ lightMode );`
5. Hàm hoán đổi toàn bộ khoang đồ giữa hai cá thể `Duplio` (`DuplioCargoPod`) trước khi một cá thể đi cảm tử dụ địch:
   `void SwapDuplioPods( (7)___ firstPod, (8)___ secondPod );`

---

### Bài B. Truy Vết Bộ Nhớ Từng Bước: Biến Nào Bị Đổi Sau Các Lời Gọi?
Không chạy máy, hãy truy vết cẩn thận và viết chính xác dòng `std::cout` cuối cùng in ra màn hình:
```cpp
#include <iostream>
#include <string>
#include <vector>

struct NodeBattery {
    std::string code{"BAT"};
    int charge{20};
};

void DrainByValue(NodeBattery b, int amount) {
    b.charge -= amount;
}

void RechargeByRef(NodeBattery& b, int amount) {
    b.charge += amount;
}

int SumCharges(const std::vector<NodeBattery>& list) {
    int sum{0};
    for (const auto& b : list) {
        sum += b.charge;
    }
    return sum;
}

int main() {
    std::vector<NodeBattery> grid{
        NodeBattery{"B1", 10},
        NodeBattery{"B2", 25}
    };

    NodeBattery& aliasZero{grid[0]};
    aliasZero.charge += 5;

    DrainByValue(grid[0], 12);
    RechargeByRef(grid[1], 10);

    for (auto b : grid) {
        b.charge = 0;
    }

    for (auto& b : grid) {
        b.charge += 2;
    }

    std::cout << "B1=" << grid[0].charge
              << " | B2=" << grid[1].charge
              << " | Total=" << SumCharges(grid) << "\n";
    return 0;
}
```

---

### Bài C. Tinh Mắt Bắt 4 Lỗi Biên Dịch & Vùng Nhớ Liên Quan Tới `const` và `&`
Đoạn code dưới đây chứa **4 lỗi cực kỳ điển hình** (3 lỗi bị trình biên dịch khóa `const`/tham chiếu chặn đỏ ngay lập tức, và 1 lỗi trả tham chiếu cục bộ). Hãy giải thích bản chất từng lỗi và cách sửa:

```cpp
#include <string>

struct SporeItem {
    std::string id{""};
    int quantity{0};
};

// Hàm 1
void ClearItemStack(SporeItem& item) {
    item.quantity = 0;
}

// Hàm 2
void ResetIfCorrupted(const SporeItem& item, bool isCorrupted) {
    if (isCorrupted) {
        ClearItemStack(item); // <-- Lỗi 1: Vì sao gọi hàm này ở đây lại báo đỏ?
    }
}

// Hàm 3
void RenameSector(std::string& sector) {
    sector = "[LOCKED] " + sector;
}

// Hàm 4
const std::string& MakeNodeHeader(const std::string& code) {
    std::string header{"=== HACH RE: " + code + " ==="};
    return header; // <-- Lỗi 2: Thảm họa gì nằm ở đây?
}

int main() {
    const SporeItem relic{"ancient_theiti", 1};
    relic.quantity = 5; // <-- Lỗi 3 (ôn nhẹ) & nếu truyền ClearItemStack(relic) thì sao?

    RenameSector("DARK-SWAMP"); // <-- Lỗi 4: Vì sao truyền chuỗi này lại báo đỏ?
    return 0;
}
```

---

### Bài D. Nâng Cấp Máy Trạng Thái Chuyến Đi (Bài 020) Sang Chữ Ký `T&` (`0`-Copy Transition!)
Ở Lab 20.2 (Bài 020), hàm `ActionOutcome ApplyExpeditionAction(DuplioExpedition run, RunAction action)` phải sao chép cả `DuplioExpedition` đi vào và đi ra.
Bây giờ giả sử `DuplioExpedition` rất lớn (chứa cả khoang hành lý `DuplioCargoPod` bên trong). Hãy viết lại hàm chuyển trạng thái 3 pha (`Preparing` → `Exploring` → `Finished` với 3 lệnh rút gọn: `StepIntoDarkness` cần `hp >= 20`, `ForageTheiti` trừ `10 HP` nếu sống cộng `+2 Theiti` còn nếu `hp <= 0` chuyển `Finished`, và `RetreatToNode` chuyển `Finished`) theo chữ ký không sao chép chuẩn Bài 021:
```cpp
bool TryApplyActionInPlace(
    DuplioExpedition& run,
    RunAction action,
    std::string& outLogMessage);
```
- Trả về `true` nếu lệnh hợp lệ và được thực thi (cập nhật trực tiếp lên `run` và ghi thông báo vào `outLogMessage`).
- Trả về `false` nếu lệnh không hợp lệ hoặc trượt Guard (`run` giữ nguyên 100%, `outLogMessage` ghi rõ lý do từ chối!).

---

### Bài E. AI Code Review — Bắt 4 Lỗi Nghiêm Trọng Về Tham Chiếu Trong Code Do AI Sinh
Một lập trình viên nhờ AI viết bộ hàm quản lý tiểu đội `Duplio` ngoài tiền tuyến, và AI sinh ra đoạn code dưới đây. Anh hãy chỉ ra **4 lỗi nghiêm trọng** (gồm lỗi hiệu năng, lỗi sửa bản sao, lỗi *dangling reference* khi `push_back`, và lỗi trả tham chiếu biến tạm) rồi viết bản sửa chuẩn:

```cpp
struct DuplioUnit {
    std::string tag{"DUP"};
    int hp{30};
};

// Lỗi 1 nằm ở chữ ký hàm chỉ đọc này:
int CountHealthyUnits(std::vector<DuplioUnit> squad, int minHp) {
    int count{0};
    for (auto u : squad) {
        if (u.hp >= minHp) {
            ++count;
        }
    }
    return count;
}

// Lỗi 2 nằm ở hàm hồi máu toàn đội này:
void HealEntireSquadBroken(std::vector<DuplioUnit>& squad, int healAmount) {
    for (auto u : squad) {
        u.hp += healAmount;
    }
}

// Lỗi 3 nằm trong hàm ấp thêm cá thể mới dựa trên chỉ huy đội:
void SpawnCloneFromLeaderBroken(std::vector<DuplioUnit>& squad) {
    if (squad.empty()) {
        return;
    }
    DuplioUnit& leaderRef{squad[0]}; // Giữ tham chiếu tới phần tử đầu...
    squad.push_back(DuplioUnit{"DUP-CLONE", 25}); // ...rồi gọi push_back!
    leaderRef.hp -= 5; // Trừ 5 HP chi phí phân bào của leaderRef!
}

// Lỗi 4 nằm ở hàm lấy tên đội trưởng:
const std::string& GetLeaderTagBroken(const std::vector<DuplioUnit>& squad) {
    if (squad.empty()) {
        return "NO-LEADER"; // Hằng chuỗi "..." ép thành std::string tạm thời!
    }
    return squad[0].tag;
}
```

---

### Bài F. Thực Hành Trên Visual Studio: Viết Hàm Tiêu Thụ Vật Phẩm Theo ID (`TryConsumeItem`)
Mở `lab21_2_cargo_vault_sync.cpp` trên Visual Studio 2022 và tự tay bổ sung lệnh menu **`[4] Tiêu thụ mẫu vật tại chỗ để hồi sức`** sử dụng hàm mới:
`bool TryConsumeItemFromPod(DuplioCargoPod& pod, const std::string& targetId, int consumeQty, int& outDuplioHp, int maxDuplioHp)`
- **Quy tắc:** Chỉ cho phép tiêu thụ mẫu vật có `targetId == "dark_tissue"` (các mẫu vật vô cơ như `"invader_coil"` hay tinh thể thô `"theiti_shard"` không ăn trực tiếp được → từ chối trả `false`, không trừ số lượng!).
- Nếu đúng là `"dark_tissue"`, `consumeQty > 0` và trong túi có đủ số lượng: trừ `consumeQty` trực tiếp trong `pod`, cộng `consumeQty * 6` vào `outDuplioHp` (kẹp trần không vượt `maxDuplioHp`), và trả về `true`!

---

### Bài G. Viết Hàm Hoán Đổi Khoang Hành Lý Giữa Hai Cá Thể `Duplio` (`SwapCargoPods`)
Khi cá thể trinh sát `scoutPod` (`DUP-14`, đang đeo đầy mảnh `Theiti` quý giá) sắp phải lao ra làm mồi nhử thu hút đèn pha `Invader`, nó gặp một cá thể hộ tống rỗng túi `carrierPod` (`DUP-15`) ở rìa bóng tối và **tráo đổi toàn bộ danh sách vật phẩm `slots`** cho nhau (giữ nguyên mã định danh `duplioTag` và sức chứa riêng `maxWeightGrams` của từng cá thể, với điều kiện tổng khối lượng đồ sau khi tráo không vượt quá `maxWeightGrams` của người nhận!).
Hãy viết hàm:
`bool TrySwapPodContents(DuplioCargoPod& podA, DuplioCargoPod& podB)`
thực hiện kiểm tra tải trọng chéo trước, nếu cả hai đều gánh nổi hành lý của nhau thì tráo đổi `podA.slots` và `podB.slots` rồi trả về `true`!

---

### Bài H. Câu Hỏi Tư Duy Sâu — Mở Đường Sang Bài 022 (`Chia chương trình thành header và source`)
Tính đến hết Bài 021 hôm nay, anh đã nắm trong tay bộ tứ trụ cực mạnh của lập trình dữ liệu C++: **`std::vector` (017–018)** + **`struct` (019)** + **`enum class` & FSM (020)** + **`T&` & `const T&` (021)**!
Nhưng hãy nhìn kích thước file code của chúng ta: một chương trình vừa có khoang vật phẩm `SporeItem` / `DuplioCargoPod`, vừa có kho Hạch Rễ `MyceliumNodeVault`, vừa có Máy trạng thái chuyến đi `DuplioExpedition`, vừa có hàm đọc số an toàn và menu `main()` sẽ nhanh chóng vượt ngưỡng **400 – 600 dòng code** nếu nhồi chung vào một file `main.cpp` duy nhất!
- Chuyện gì xảy ra khi anh muốn tái sử dụng các hàm kho đồ `SporeItem` ở một chương trình kiểm thử thứ hai mà không muốn *copy-paste* 200 dòng code sang file kia?
- Ở **Bài 022 (`Chia chương trình thành header và source`)** ngay kế tiếp, C++ sẽ chỉ anh cách tách **"Bản hợp đồng chữ ký hàm & định nghĩa `struct` (`.h`)"** ra khỏi **"Phần thân cài đặt chi tiết (`.cpp`)"** như thế nào?

---

<details>
<summary>🔑 Mở Gợi ý & Đáp án đối chiếu toàn bộ Bài A → Bài H (Chỉ mở sau khi anh đã tự suy luận!)</summary>

#### Đáp án Bài A (Chọn chữ ký tham số chuẩn)
1. `(1)` `int` *(kiểu nguyên thủy 4 byte chỉ đọc → truyền giá trị)*
2. `(2)` `const std::vector<MyceliumNodeRecord>&` *(danh sách `struct` chỉ đọc → `const T&` `0`-copy)*
3. `(3)` `MyceliumNodeRecord&` *(cần sửa trực tiếp bản ghi gốc)*, `(4)` `int` *(số nguyên nhỏ chỉ đọc)*
4. `(5)` `const std::string&` *(chỉ đọc chuỗi, nhận mượt cả `"SECTOR-7"`)*, `(6)` `InvaderLightMode` *(`enum class` 4 byte chỉ đọc → truyền giá trị)*
5. `(7)` `DuplioCargoPod&`, `(8)` `DuplioCargoPod&` *(cần sửa đổi trực tiếp cả hai khoang gốc!)*

#### Đáp án Bài B (Truy vết bộ nhớ từng bước)
- Dòng chữ in ra cuối cùng: **`B1=17 | B2=37 | Total=54`**.
- **Giải thích từng bước:**
  1. Ban đầu: `grid[0].charge = 10`, `grid[1].charge = 25`.
  2. `aliasZero` là tham chiếu gắn vào `grid[0]` (và không có lệnh `push_back` nào làm mất hiệu lực) → `aliasZero.charge += 5` nâng `grid[0].charge` lên **`15`**.
  3. `DrainByValue(grid[0], 12)` nhận **bản sao** → `grid[0].charge` vẫn giữ nguyên **`15`**!
  4. `RechargeByRef(grid[1], 10)` nhận **tham chiếu `NodeBattery&`** → `grid[1].charge` tăng `25 + 10 =` **`35`**.
  5. `for (auto b : grid) { b.charge = 0; }` gán `0` trên **bản sao `b`** → `grid` gốc không đổi (`15` và `35`)!
  6. `for (auto& b : grid) { b.charge += 2; }` cộng `+2` qua **tham chiếu `auto&`** → `grid[0].charge` thành **`17`**, `grid[1].charge` thành **`37`**!
  7. `SumCharges(grid)` đọc qua `const auto&` trả về `17 + 37 =` **`54`**.

#### Đáp án Bài C (4 Lỗi Biên Dịch & Vùng Nhớ)
1. **Lỗi 1 (Phá khóa `const` gián tiếp):** Trong `ResetIfCorrupted`, `item` có kiểu chỉ đọc `const SporeItem&`, nhưng lại đem truyền vào `ClearItemStack(SporeItem&)` đòi quyền sửa! Trình biên dịch chặn đứng vì không cho phép hạ bỏ `const` (*binding reference of type `SporeItem&` to `const SporeItem` discards qualifiers*).
2. **Lỗi 2 (Dangling Reference — Trả tham chiếu tới biến cục bộ):** `header` là biến cục bộ trên khung *Stack* của `MakeNodeHeader`, bị hủy ngay khi hàm kết thúc! Phải đổi kiểu trả về của hàm thành **`std::string` (trả theo giá trị)**: `std::string MakeNodeHeader(const std::string& code)`.
3. **Lỗi 3:** `relic` là `const SporeItem`, mọi thành viên đều bị khóa cứng nên `relic.quantity = 5;` (và cả `ClearItemStack(relic)`) đều bị chặn lúc biên dịch.
4. **Lỗi 4 (Truyền hằng tạm vào tham chiếu thường `T&`):** `"DARK-SWAMP"` tạo ra một đối tượng `std::string` tạm thời (*rvalue*), không thể gắn vào tham số sửa đổi `std::string& sector`! Phải khai báo một biến thật trước: `std::string s{"DARK-SWAMP"}; RenameSector(s);` (hoặc đổi thiết kế hàm thành `std::string MakeLockedSectorName(const std::string& sector)` trả về chuỗi mới!).

#### Đáp án Bài D (`TryApplyActionInPlace` — 0-Copy FSM)
```cpp
bool TryApplyActionInPlace(
    DuplioExpedition& run,
    RunAction action,
    std::string& outLogMessage) {
    if (run.state == ExpeditionState::Finished) {
        outLogMessage = "[Khoa] Chuyen di da FINISHED, khong the thao tac!";
        return false;
    }

    if (run.state == ExpeditionState::Preparing) {
        if (action == RunAction::StepIntoDarkness && run.hp >= 20) {
            run.state = ExpeditionState::Exploring;
            outLogMessage = "[Chuyen state] PREPARING -> EXPLORING!";
            return true;
        }
        outLogMessage = "[Tu choi] Lenh khong hop le o PREPARING hoac HP < 20!";
        return false;
    }

    // Lúc này chắc chắn đang ở Exploring:
    if (action == RunAction::ForageTheiti) {
        run.hp -= 10;
        if (run.hp <= 0) {
            run.hp = 0;
            run.state = ExpeditionState::Finished;
            run.endReason = EndReason::LostInDarkness;
            outLogMessage = "[Ha guc] HP=0! EXPLORING -> FINISHED.";
        } else {
            run.gatheredTheiti += 2;
            outLogMessage = "[Thu thap] +2 Theiti (-10 HP).";
        }
        return true;
    }
    if (action == RunAction::RetreatToNode) {
        run.state = ExpeditionState::Finished;
        run.endReason = EndReason::ExtractedAtNode;
        outLogMessage = "[Rut lui] EXPLORING -> FINISHED an toan!";
        return true;
    }

    outLogMessage = "[Tu choi] Lenh khong duoc phep khi dang EXPLORING!";
    return false;
}
```

#### Đáp án Bài E (AI Code Review — 4 Lỗi Nghiêm Trọng)
1. **Lỗi 1 (Sao chép thừa cả `vector` lẫn từng phần tử ở hàm chỉ đọc):** `CountHealthyUnits` truyền `std::vector<DuplioUnit> squad` theo giá trị và duyệt `for (auto u : squad)` chép từng `DuplioUnit`! Sửa thành `const std::vector<DuplioUnit>& squad` và `for (const auto& u : squad)`.
2. **Lỗi 2 (Sửa bản sao vô tác dụng trong `HealEntireSquadBroken`):** Hàm đã nhận `squad&` đúng ở chữ ký, nhưng bên trong lại viết `for (auto u : squad)` quên dấu `&`, làm cả tiểu đội không ai được cộng giọt máu nào! Sửa thành `for (auto& u : squad)`.
3. **Lỗi 3 (Dangling Reference do `push_back` làm cấp phát lại *Heap*):** Giữ `DuplioUnit& leaderRef{squad[0]};` rồi gọi `squad.push_back(...)` — nếu `squad` cấp phát lại vùng *Heap* mới, `leaderRef` trỏ vào vùng nhớ đã chết, dòng `leaderRef.hp -= 5;` gây *Undefined Behavior*! Sửa cực gọn: bỏ biến `leaderRef`, gọi `squad.push_back(...)` xong thì ghi trực tiếp `squad[0].hp -= 5;`!
4. **Lỗi 4 (Trả `const std::string&` tới đối tượng `std::string` tạm sinh ra từ `"NO-LEADER"`):** Khi `squad.empty()`, chuỗi hằng `"NO-LEADER"` tạo ra một biến `std::string` tạm thời bị hủy ngay khi thoát hàm → *Dangling Reference*! Cách sửa an toàn nhất ở giai đoạn này là đổi kiểu trả về thành **`std::string` (trả theo giá trị)**: `std::string GetLeaderTagClean(const std::vector<DuplioUnit>& squad)`.

#### Đáp án Bài F (`TryConsumeItemFromPod`)
```cpp
bool TryConsumeItemFromPod(
    DuplioCargoPod& pod,
    const std::string& targetId,
    int consumeQty,
    int& outDuplioHp,
    int maxDuplioHp) {
    if (targetId != "dark_tissue" || consumeQty <= 0) {
        return false;
    }
    const int idx{FindSlotIndexById(pod, targetId)};
    if (idx < 0) {
        return false;
    }
    if (!TryChangeItemQuantity(pod.slots[idx], -consumeQty)) {
        return false; // Không đủ số lượng -> không cộng máu lậu!
    }

    outDuplioHp += (consumeQty * 6);
    if (outDuplioHp > maxDuplioHp) {
        outDuplioHp = maxDuplioHp;
    }
    return true;
}
```

#### Đáp án Bài G (`TrySwapPodContents`)
```cpp
bool TrySwapPodContents(DuplioCargoPod& podA, DuplioCargoPod& podB) {
    const int weightA{CalculatePodTotalWeight(podA)};
    const int weightB{CalculatePodTotalWeight(podB)};

    // Kiểm tra chéo trần tải trọng của cả hai cá thể TRƯỚC khi tráo!
    if (weightA > podB.maxWeightGrams || weightB > podA.maxWeightGrams) {
        return false;
    }

    // Hoán đổi danh sách vật phẩm (hoặc dùng podA.slots.swap(podB.slots) cực nhanh 0-copy trên Heap!)
    const std::vector<SporeItem> tempSlots{podA.slots};
    podA.slots = podB.slots;
    podB.slots = tempSlots;
    return true;
}
```

#### Đáp án Bài H (Cầu nối sang Bài 022: Header `.h` & Source `.cpp`)
Khi tách chương trình thành cặp file **Header (`cargo_pod.h` — chứa định nghĩa `struct SporeItem`, `DuplioCargoPod` và các dòng khai báo chữ ký hàm có `const T&` / `T&`)** và **Source (`cargo_pod.cpp` — chứa phần thân xử lý chi tiết)**, file `main.cpp` chỉ cần một dòng `#include "cargo_pod.h"` là gọi được toàn bộ hệ thống kho sạch gọn, biên dịch độc lập từng phần và sẵn sàng lắp ghép vào **Thành tựu 3 (Bài 024)**!
</details>

---

## PHẦN VII. TỔNG KẾT 6 NGUYÊN LÝ CỐT LÕI & CHECKLIST HOÀN THÀNH BÀI 021

### Sáu nguyên lý cốt lõi cần khắc sâu
1. **Tham chiếu (`T&`) là một bí danh gắn chặt suốt đời vào chính ô nhớ của biến gốc:** bắt buộc khởi tạo ngay lúc khai báo, không thể bỏ trống, và không bao giờ đổi sang gắn với biến khác (`ref = otherVar` là ghi đè giá trị vào biến gốc chứ không phải đổi chủ!).
2. **Truyền `T&` khi hàm có nhiệm vụ sửa trực tiếp biến của nơi gọi:** giúp tránh lỗi sửa nhầm bản sao và cho phép một hàm cập nhật nhiều đối tượng cùng lúc trong khi vẫn trả về cờ `bool` báo kết quả giao dịch.
3. **Truyền `const T&` là chuẩn vàng khi chỉ đọc các kiểu phức tạp (`std::string`, `std::vector`, `struct`):** đạt tốc độ `0` sao chép dữ liệu, được trình biên dịch khóa cứng cấm sửa nhầm, và nhận mượt cả biến thường, biến `const` lẫn hằng tạm `"..."`.
4. **Kiểu nhỏ nguyên thủy (`int`, `double`, `bool`, `char`, `enum class`) khi chỉ đọc cứ truyền thẳng theo giá trị `T`:** vừa ngắn gọn vừa nhanh hơn truyền địa chỉ gián tiếp.
5. **Chuẩn hóa vòng lặp duyệt `std::vector`:** dùng **`for (const auto& x : vec)`** khi chỉ đọc, dùng **`for (auto& x : vec)`** khi cần sửa phần tử tại chỗ, và dùng vòng lặp chỉ số `idx` khi cần vị trí hoặc đối chiếu phần tử kề nhau.
6. **Hai điều cấm kỵ về thời gian sống (*Lifetime*):** tuyệt đối không `return` tham chiếu tới biến cục bộ sinh ra trong thân hàm, và không giữ tham chiếu phần tử `vector` vắt qua câu lệnh `push_back`!

### Checklist tự rà soát trước khi bước sang Bài 022 (`Chia chương trình thành header và source`)
- [ ] Nhìn vào chữ ký một hàm bất kỳ (`T`, `T&`, `const T&`), chỉ ra ngay lập tức biến đối số nào ở nơi gọi có thể bị thay đổi sau lời gọi.
- [ ] Phát hiện và sửa được ngay lỗi vô tình thao tác trên bản sao (cả ở tham số hàm lẫn vòng lặp `for (auto x : vec)`).
- [ ] Viết thành thạo hàm cập nhật số lượng vật phẩm qua `SporeItem&` và hàm tính tổng khối lượng chỉ đọc qua `const DuplioCargoPod&`.
- [ ] Giải thích được vì sao hàm tạo đối tượng mới phải trả về theo giá trị `T` thay vì `const T&`.
- [ ] Hoàn thành tự suy luận và đối chiếu các bài tập ở Phần VI.
