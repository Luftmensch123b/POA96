# PATH OF AWAKENING — BÀI 031: ĐỌC KẾ THỪA, `virtual` VÀ `override`
**Lớp Cơ Sở (*Base*) & Lớp Con (*Derived*) · Quan Hệ "Là Một" (*Is-A*) · Liên Kết Tĩnh vs Liên Kết Động (*Dynamic Dispatch*) · Giải Phẫu Bảng Hàm Ảo (`vptr` / `vtable`) · Từ Khóa Bảo Vệ `override` · Giao Diện Thuần Ảo (`= 0`) · `virtual Destructor` Khi Hủy Đa Hình · Bẫy Cắt Cụt Đối Tượng (*Object Slicing*) · Chọn Composition Hay Kế Thừa? (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Phần 04 — Đối tượng và tài nguyên an toàn (*Đọc và kiểm — Bài thứ 7/8*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:**
  - **Bài 025 & 026:** `class`, `private`/`public`, `method const`, thứ tự chạy Constructor/Destructor.
  - **Bài 027:** Value Composition (quan hệ *"có một" — Has-A*).
  - **Bài 028 & 030:** Con trỏ (`T*`, `const T*`), tham chiếu (`T&`, `const T&`) và chủ sở hữu độc quyền `std::unique_ptr<T>`.
- **Mức độ mục tiêu của Bài 031 (`Đọc và kiểm`):** Không bắt anh phải tự thiết kế những cây phả hệ 4–5 tầng phức tạp (thứ mà C++ hiện đại cũng khuyên tránh!). Mục tiêu là **hiểu thấu cơ chế bộ nhớ từ số 0** để đọc vanh vách mọi đoạn code đa hình của C++20, AI hay game engine (sau này là Unreal Engine `AActor` / `UActorComponent`), biết chắc chắn hàm nào thực sự chạy, tự thêm/sửa được một `override` sạch sẽ, và bắt sống hai cái bẫy lớn nhất của kế thừa.
- **Đích cần đạt của Bài 031:**
  1. **Giải thích chính xác hàm nào chạy** khi gọi phương thức thông qua con trỏ hoặc tham chiếu lớp cơ sở (`Base*` / `Base&` / `std::unique_ptr<Base>`).
  2. Hiểu vai trò sống còn của **`virtual`**, **`override`** và **`virtual destructor`** khi hủy đối tượng đa hình.
  3. **Nhận ra lỗi cắt cụt đối tượng (*Object Slicing*)**: thấy ngay vì sao một phép sao chép theo giá trị sang lớp cơ sở lại làm bay màu toàn bộ phần lớp con.
  4. Biết **chọn Composition (Bài 027) thay vì Kế thừa** khi chỉ cần lắp ghép các thành phần chức năng.

> [!TIP]
> **Dành riêng cho lần đầu tiên anh chạm vào Kế thừa & Đa hình:**
> Vì đây là vùng đất hoàn toàn mới, chúng ta sẽ không dùng bất kỳ định nghĩa trừu tượng mơ hồ nào cả. Mọi từ khóa mới (`: public`, `protected`, `virtual`, `override`, `= 0`) đều sẽ được mở nắp RAM chỉ rõ **nó xếp các byte như thế nào** và **CPU nhảy qua địa chỉ nào**. Khi anh nhìn thấy con trỏ ẩn `vptr` `8 bytes` nằm ở đầu đối tượng, toàn bộ "phép thuật đa hình" của hướng đối tượng sẽ hiện ra giản dị như một bảng tra danh bạ!

---

## Bản đồ 6 Chặng Tự Học — Bài 031

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :---: | :---: |
| **Chặng 1** | **Phần I** | Bài toán *"một nút `Use()`, nhiều công cụ hành xử khác nhau"*; khái niệm *Base class*, *Derived class*, quan hệ *Is-A* & `protected`; sơ đồ dải byte liền mạch của lớp con; vì sao thiếu `virtual` thì gọi nhầm hàm của cha | `01 – 04` | ~25 phút |
| **Chặng 2** | **Phần II** | Giải phẫu cơ chế `virtual` qua `vptr` (`8 bytes`) & bảng `vtable`; tấm khiên `override` chống gõ lệch chữ ký; hàm thuần ảo `= 0` & lớp giao diện trừu tượng; truy vết đường gọi thực tế qua danh sách đa hình | `05 – 08` | ~25 phút |
| **Chặng 3** | **Phần III** | Luật sinh tử `virtual ~Base() = default;`; giải phẫu nhát dao *Object Slicing* khi truyền/lưu theo giá trị; cây quyết định chọn Composition (Bài 027) hay Kế thừa (Bài 031); quy trình 4 bước đọc nhanh đường gọi | `09 – 12` | ~25 phút |
| **Chặng 4** | **Phần IV** | 4 bẫy thực tế kiểm chứng trên GCC 13.3 + ASan/LSan: xóa đa hình thiếu `virtual destructor`, gõ thừa `const` bị `override` chặn đứng, cố khởi tạo lớp trừu tượng `= 0`, và chống Slicing bằng `= delete` | `13 – 16` | ~20 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** Lab 01 quan sát Ctor/Dtor Cha–Con & tận mắt thấy Object Slicing + Lab 02 project `5` file (`SporeBioTool` với 3 công cụ `Use() override` ghép trong `DuplioToolBelt`) đạt `16/16 PASS` trên 3 chế độ | `17 – 20` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Quy trình cùng AI đọc đường gọi & viết thêm `override` mới, 8 bài tập thực chiến (đoán đường gọi, bắt lỗi Slicing, AI review, tự chế công cụ hút máu `LeechTendrilTool`, Debugger mở `__vfptr`) & Checklist | `21 – 22` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. KẾ THỪA LÀ GÌ? BỐ CỤC BỘ NHỚ CỦA LỚP CƠ SỞ & LỚP CON

### 01. Bài Toán Mở Đầu: "Một Nút Bấm `Use()`, Ba Công Cụ Sinh Học Hành Xử Khác Hẳn Nhau"

Hãy hình dung trên lưng chiến binh `Duplio` có một **đai công cụ sinh học (`DuplioToolBelt`)** gồm `3` khe gắn đồ. Trước mỗi chuyến đi đêm, người chơi có thể lắp vào từng khe bất kỳ món nào trong kho khí tài đột biến của Hạch Rễ:

1. **Túi Sương Bào Tử Đen (`ShadowMistPod`):** Khi bấm nút kích hoạt, nó phun màn sương đen xóa dấu vết nhiệt, làm **giảm độ nóng đèn pha `spotlightHeat`** của kẻ địch — không cần nhắm vào mục tiêu nào cả.
2. **Gai Bào Tử Axit (`AcidicSporeSpine`):** Khi bấm nút kích hoạt, nó đòi hỏi phải có mục tiêu `Invader` đang sống, phóng gai gây sát thương cơ bản và **ăn mòn cộng thêm sát thương nếu kẻ địch đang bật giáp `BioShield`**.
3. **Tuyến Xung Nấm Cộng Sinh (`MyceliumPulseGland`):** Khi bấm nút kích hoạt, nó chẳng đụng gì tới kẻ địch hay đèn pha mà **bơm sinh lực hồi máu trực tiếp cho chính `Duplio`**!

Nếu chỉ dùng kiến thức từ Bài 001–030, để nhét cả 3 món khác hẳn nhau này vào chung một danh sách `slots_` trên đai lưng, anh buộc phải gộp tất cả dữ liệu của cả 3 món (`heatCooling`, `baseDamage`, `corrodeBonus`, `healPerPulse`) vào một `struct`/`class` cồng kềnh kèm một biến `enum class ToolType`, rồi trong hàm `Use()` viết một khối `switch (type_)` dài dằng dặc. Ngày mai thiết kế thêm `10` công cụ sinh học mới, cái hàm `switch` ấy phình thành một "God Function" hàng trăm dòng — sửa công cụ số 10 rất dễ làm hỏng công cụ số 1!

Hướng đối tượng giải bài toán này bằng một ý tưởng cực kỳ tự nhiên ngoài đời thực:
- Đai lưng **không cần biết chi tiết bên trong** từng món đồ là túi sương hay gai axit.
- Đai lưng chỉ cần mọi món đồ lắp vào khe đều tuân thủ chung một **giao diện hợp đồng** tên là **`SporeBioTool`** có đúng một nút bấm **`Use(ctx)`**.
- Khi người chơi bấm phím khe số `i`, đai lưng chỉ gọi đúng một dòng đồng nhất: **`slots_[i]->Use(ctx)`** — còn chuyện phun sương, bắn gai hay hồi máu thì **tự bản thân món đồ đang gắn ở khe `i` quyết định**!

Khả năng *"cùng một lời gọi giao diện chung `tool->Use(ctx)`, nhưng lúc chạy tự động biến hóa thành hành vi riêng tùy theo chủng loại thật của đối tượng"* được gọi là **Đa hình lúc chạy (*Runtime Polymorphism*)**, và nền móng để dựng nên nó chính là **Kế thừa (*Inheritance*)**.

---

### 02. Giải Nghĩa Từ Số 0: Lớp Cơ Sở (*Base*), Lớp Con (*Derived*), Quan Hệ "Là Một" (*Is-A*) & `protected`

Hãy làm quen từng viên gạch thuật ngữ trước khi ghép chúng lại:

```cpp
// 1. LỚP CƠ SỞ (Base Class / Lớp cha): Định nghĩa phần gốc chung cho mọi công cụ
class SporeBioTool {
public:
    SporeBioTool(const std::string& toolId, int initialCharges);
    // ...
    const std::string& ToolId() const;
    int RemainingCharges() const;

protected:
    bool TryConsumeOneCharge(); // Lớp con gọi được, nhưng bên ngoài KHÔNG gọi được!

private:
    std::string toolId_{"TOOL-Unnamed"};
    int charges_{0};            // Khóa kín private: ngay cả lớp con cũng không tự ý gán bừa!
};

// 2. LỚP DẪN XUẤT / LỚP CON (Derived Class): Kế thừa công khai từ SporeBioTool
class ShadowMistPod : public SporeBioTool {
public:
    ShadowMistPod(const std::string& toolId, int initialCharges, int heatCooling);
    // ...
private:
    int heatCooling_{2};        // Dữ liệu RIÊNG chỉ Túi Sương mới có!
};
```

Bốn khái niệm mới xuất hiện trong đoạn code trên có ý nghĩa chính xác như sau:

1. **Lớp cơ sở (*Base class*, còn gọi là *Parent / Superclass*):** Là lớp nền tổng quát (`SporeBioTool`), nắm giữ những thuộc tính và hợp đồng mà *mọi* loại công cụ sinh học đều có chung (mã định danh `toolId_` và số liều dùng còn lại `charges_`).
2. **Lớp dẫn xuất / Lớp con (*Derived class*, còn gọi là *Child / Subclass*):** Là lớp chuyên biệt (`ShadowMistPod`, `AcidicSporeSpine`...), được khai báo bằng dấu hai chấm **`: public SporeBioTool`** ngay sau tên lớp con. Nó tự động mang trong mình toàn bộ phần gốc của lớp cha, cộng thêm dữ liệu và hành vi đặc thù của riêng nó (`heatCooling_`).
3. **Kế thừa công khai (`: public Base`) và Quan hệ "Là Một" (*Is-A Relationship*):**
   - Khác với Composition ở Bài 027 là quan hệ **"Có một" (*Has-A*: `Duplio` *có một* `BioHealth`)**, `: public SporeBioTool` thiết lập quan hệ **"Là một" (*Is-A*)**:
     - *"Một `ShadowMistPod` **LÀ MỘT** `SporeBioTool`."*
     - *"Một `AcidicSporeSpine` **LÀ MỘT** `SporeBioTool`."*
   - Vì lớp con *là một* `SporeBioTool`, C++ cho phép mọi con trỏ hoặc tham chiếu kiểu lớp cơ sở (**`SporeBioTool*`**, **`const SporeBioTool*`**, **`SporeBioTool&`**, **`const SporeBioTool&`**, **`std::unique_ptr<SporeBioTool>`**) **trỏ trực tiếp tới một đối tượng lớp con mà không cần ép kiểu gì cả**! Phép nhìn đối tượng lớp con thông qua con trỏ/tham chiếu lớp cơ sở này gọi là **Upcasting**.
4. **Mức truy cập thứ ba — `protected` (đặt cạnh `public` và `private` của Bài 025):**
   - **`public`:** Ai cũng gọi được (cả bên ngoài lẫn lớp con).
   - **`protected`:** Bên ngoài (`main`, `DuplioToolBelt`) **bị chặn hoàn toàn** y như `private`, nhưng **các lớp con kế thừa từ nó được phép gọi**! Trong ví dụ trên, hàm `TryConsumeOneCharge()` đặt ở `protected` để các lớp con chủ động trừ `1` liều dùng khi kích hoạt thành công, trong khi người ngoài không thể tự ý rút liều của công cụ.
   - **`private`:** Chỉ nội bộ chính lớp đó chạm được — **ngay cả lớp con cũng không được sửa trực tiếp biến `private` của lớp cha**! *(Kinh nghiệm vàng C++20: Hãy giữ toàn bộ biến dữ liệu thành viên ở **`private`**, kể cả trong lớp cha! Nếu lớp con cần tác động có kiểm soát, hãy cung cấp hàm `protected` như `TryConsumeOneCharge()` để bất biến `charges_ >= 0` của lớp cha không bao giờ bị một lớp con viết ẩu phá hỏng!)*

---

### 03. Giải Phẫu Từng Byte Trong RAM Của Một Đối Tượng Lớp Con

Câu hỏi đầu tiên mà người mới học luôn tò mò: *"Khi tạo một đối tượng lớp con `ShadowMistPod mist{"MIST-01", 2, 3};`, phần của lớp cha và phần của lớp con nằm ở đâu trong RAM?"*

Câu trả lời đẹp tuyệt vời: **Chúng nằm liền mạch trong CÙNG MỘT KHỐI NHỚ DUY NHẤT**, trong đó **phần lõi của lớp cơ sở (`Base subobject`) luôn nằm ngay ở ĐẦU đối tượng, và các biến riêng của lớp con nối tiếp ở PHẦN ĐUÔI**:

```text
Khối nhớ của đối tượng lớp con ShadowMistPod trong RAM:
Địa chỉ đầu (&mist)
▼
+-----------------------------------------------------------------------------+
| PHẦN ĐẦU: Lõi lớp cơ sở SporeBioTool (Base subobject)                       |
|   • [vptr ẩn - 8 bytes] (chỉ xuất hiện khi lớp có hàm virtual — xem Mục 05) |
|   • toolId_  (std::string - 32 bytes)                                       |
|   • charges_ (int - 4 bytes)                                                |
+-----------------------------------------------------------------------------+
| PHẦN ĐUÔI: Thành viên riêng của lớp con ShadowMistPod                       |
|   • heatCooling_ (int - 4 bytes)                                            |
+-----------------------------------------------------------------------------+
```

Nhìn sơ đồ dải byte này, **ba quy luật cơ học** trở nên hiển nhiên không cần học thuộc lòng:

1. **Vì sao `SporeBioTool* basePtr{&mist};` trỏ thẳng được vào `mist`?**
   - Bởi vì ngay tại byte đầu tiên của `mist` **chính là** một khối `SporeBioTool` hoàn chỉnh! Khi nhìn qua lăng kính `SporeBioTool*`, trình biên dịch chỉ nhìn thấy `PHẦN ĐẦU` mà tạm thời không biết `PHẦN ĐUÔI` dài thêm bao nhiêu byte.
2. **Thứ tự chạy Constructor (Xây móng Cha trước, dựng tầng Con sau):**
   - Trong Member Initializer List của lớp con, anh truyền tham số lên constructor của lớp cha ở vị trí đầu tiên:
     ```cpp
     ShadowMistPod::ShadowMistPod(const std::string& toolId, int initialCharges, int heatCooling)
         : SporeBioTool{toolId, initialCharges},            // 1. Xây phần ĐẦU (Cha) trước!
           heatCooling_{(heatCooling < 1) ? 1 : heatCooling} // 2. Xây phần ĐUÔI (Con) sau!
     {
         // 3. Thân constructor của lớp con chạy cuối cùng khi cả Cha lẫn Con đều đã sống!
     }
     ```
3. **Thứ tự chạy Destructor (Tháo tầng Con trước, dỡ móng Cha sau — LIFO):**
   - Ngược lại hoàn toàn lúc sinh (giống quy tắc thành viên Bài 026): khi `mist` bị hủy, **`~ShadowMistPod()` chạy trước** để thu dọn phần đuôi riêng của con, sau đó C++ **tự động gọi `~SporeBioTool()`** để dọn nốt phần đầu của cha!

---

### 04. Thí Nghiệm Tư Duy Sáng Mắt: Vì Sao Thiếu `virtual` Thì Gọi Qua Lớp Cơ Sở Lại Chạy Nhầm Hàm Của Cha?

Giả sử lớp cha `InvaderUnit` và lớp con `SpotlightDrone : public InvaderUnit` cùng viết một hàm tên là `RoleLabel()` **nhưng KHÔNG có từ khóa `virtual`**:

```cpp
class InvaderUnit {
public:
    std::string RoleLabel() const { return "Base-GenericInvader"; } // KHÔNG có virtual!
};

class SpotlightDrone : public InvaderUnit {
public:
    std::string RoleLabel() const { return "Derived-SpotlightDrone"; }
};

SpotlightDrone drone{};
const InvaderUnit& baseRef{drone};        // Tham chiếu lớp cơ sở trỏ vào đối tượng thật là SpotlightDrone!
std::cout << baseRef.RoleLabel() << "\n"; // ❓ Đố anh in ra dòng chữ nào?
```

Nếu đoán theo cảm tính đời thường (*"Đối tượng thật đang là `SpotlightDrone` thì phải in ra `Derived-SpotlightDrone` chứ!"*), anh sẽ bất ngờ khi thấy C++ in ra:
```text
Base-GenericInvader
```

**Tại sao lại như vậy?**
- Theo triết lý *"không bắt trả chi phí cho thứ không yêu cầu"*, **mặc định mọi hàm thành viên trong C++ đều dùng Liên kết tĩnh (*Static Dispatch / Early Binding*)**.
- Với liên kết tĩnh, ngay từ **lúc biên dịch** (trước khi chương trình chạy!), trình biên dịch chỉ nhìn **kiểu khai báo trên giấy** của biến `baseRef` là `const InvaderUnit&`, rồi hàn chết lệnh máy nhảy thẳng tới địa chỉ hàm `InvaderUnit::RoleLabel`! Hàm trùng tên ở lớp con chỉ đang *che khuất tên* khi gọi trực tiếp trên biến `drone`, chứ hoàn toàn không có khả năng thay thế hành vi khi nhìn qua `InvaderUnit&` hay `InvaderUnit*`.

Muốn ra lệnh cho C++: *"Với hành vi này, đừng quyết định vội lúc biên dịch theo cái nhãn `InvaderUnit&` bên ngoài — hãy đợi tới **lúc chạy**, kiểm tra xem đối tượng thật sự nằm ở địa chỉ đó thuộc lớp con nào để gọi đúng hàm của lớp con đó!"*, ta gắn từ khóa **`virtual`** trước khai báo hàm ở lớp cơ sở!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> 1. Khi khởi tạo một đối tượng lớp con `SpotlightDrone` trên Stack rồi cho nó đi qua dấu `}` kết thúc phạm vi, hãy nêu đúng thứ tự `4` mốc chạy của Constructor và Destructor giữa `InvaderUnit` (cha) và `SpotlightDrone` (con).
> 2. Trong lớp cha `SporeBioTool`, biến `int charges_` để ở `private`, còn hàm `bool TryConsumeOneCharge()` để ở `protected`. Lớp con `ShadowMistPod` có tự gán `charges_ = -50;` được không? Còn hàm `main()` bên ngoài có gọi `mist.TryConsumeOneCharge();` được không?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> 1. **Lúc sinh:** `[1] Constructor InvaderUnit (Cha)` → `[2] Constructor SpotlightDrone (Con)`. **Lúc hủy (ngược lại):** `[3] Destructor ~SpotlightDrone (Con)` → `[4] Destructor ~InvaderUnit (Cha)`.
> 2. **Cả hai đều KHÔNG ĐƯỢC (bị trình biên dịch chặn đứng)!** Lớp con không chạm được vào `private` của lớp cha (bảo vệ bất biến `charges_ >= 0`), còn hàm `main()` bên ngoài không chạm được vào `protected` của lớp!
> </details>

---

# CHẶNG 2 — PHẦN II. CƠ CHẾ `virtual`, `override`, GIAO DIỆN `= 0` & ĐỌC ĐƯỜNG GỌI THỰC TẾ

### 05. Mở Nắp Máy Xem `virtual` Chạy Thế Nào: Con Trỏ Ẩn `vptr` (`8 Bytes`) & Bảng Hàm Ảo `vtable`

Tại sao chỉ thêm đúng một chữ **`virtual`** ở lớp cơ sở, một con trỏ `InvaderUnit* ptr` chỉ nhìn thấy phần đầu của đối tượng mà lúc chạy lại biết chính xác đối tượng đó là `SpotlightDrone` hay `ThermalFlamer` để nhảy vào đúng hàm?

Bên dưới nắp ca-pô, trình biên dịch C++ thực hiện cơ chế **Liên kết động (*Dynamic Dispatch / Late Binding*)** bằng hai mảnh ghép cơ học cực kỳ gọn gàng:

1. **Bảng hàm ảo `vtable` (*Virtual Method Table* — mỗi `class` chỉ có `1` bảng tĩnh duy nhất trong toàn chương trình):**
   - Ngay khi một lớp có ít nhất một hàm `virtual`, trình biên dịch lập sẵn cho lớp đó (và cho từng lớp con kế thừa nó) một bảng danh bạ nhỏ chỉ đọc chứa địa chỉ các hàm `virtual` thực tế của lớp ấy.
2. **Con trỏ bảng hàm ảo `vptr` (*Virtual Table Pointer* — `8 bytes` ẩn nằm ở byte số `0` của mỗi đối tượng):**
   - Mỗi đối tượng sinh ra được gắn thêm `8 bytes` `vptr` ở ngay đầu mình.
   - Khi tạo một `SpotlightDrone`, constructor của `SpotlightDrone` gán `vptr` của đối tượng đó trỏ vào **`vtable` của `SpotlightDrone`**.
   - Khi tạo một `ThermalFlamer`, constructor của `ThermalFlamer` gán `vptr` của đối tượng đó trỏ vào **`vtable` của `ThermalFlamer`**.

Hãy nhìn đường đi 3 bước của CPU khi thực thi câu lệnh `unitPtr->ExecuteTurnAction()`:

```mermaid
flowchart LR
    P["Bien con tro: InvaderUnit* unitPtr"]
    Obj["Doi tuong that tren Heap (ThermalFlamer): Byte 0 chua [ vptr (8B) ]"]
    VT["Bang vtable cua ThermalFlamer: Slot 0 -> ~ThermalFlamer | Slot 1 -> ThermalFlamer::ExecuteTurnAction"]
    Fn["Chay dung than ham ThermalFlamer::ExecuteTurnAction()!"]

    P -- "1. Di toi doi tuong" --> Obj
    Obj -- "2. Doc vptr o dau doi tuong" --> VT
    VT -- "3. Tra Slot 1 & nhay vao ham" --> Fn
```

Bây giờ anh đã thấy rõ tận chân tơ kẽ tóc:
- Chi phí của `virtual` hoàn toàn minh bạch: mỗi đối tượng có hàm ảo nặng thêm đúng **`8 bytes` cho `vptr`** (ví dụ `InvaderUnit` từ `40 bytes` lên `48 bytes`), và mỗi lời gọi hàm ảo qua con trỏ/tham chiếu chỉ tốn thêm một bước tra bảng `vtable` siêu nhanh (vài nano-giây)!
- Dù biến bên ngoài mang nhãn `InvaderUnit*`, `const InvaderUnit&`, hay `std::unique_ptr<InvaderUnit>`, chỉ cần đi tới đối tượng thật và đọc `vptr` ở byte `0`, CPU **luôn luôn tìm trúng bảng `vtable` của lớp con thật sự**!

---

### 06. Từ Khóa Bảo Vệ `override`: Tấm Khiên Chống Lỗi Lệch Chữ Ký Hàm

Để một hàm ở lớp con ghi đè thành công vào khe `Slot` trong bảng `vtable` của lớp cha, **chữ ký hàm ở lớp con phải khớp từng chi tiết với hàm `virtual` ở lớp cha**: cùng tên hàm, cùng danh sách kiểu tham số, cùng có hoặc cùng không có `const` ở cuối hàm!

Trước thời C++11, đây từng là ổ bug ác mộng:

```cpp
class BaseTool {
public:
    virtual ~BaseTool() = default;
    virtual int Use(BioHealth& target); // KHÔNG có const ở đuôi!
};

class BuggySpine : public BaseTool {
public:
    // ❌ Người viết lỡ tay gõ thừa chữ 'const' (hoặc viết BioHealth target thiếu dấu '&')
    // mà KHÔNG gắn từ khóa override:
    int Use(BioHealth& target) const { return 25; }
};
```

Nếu không viết `override`, trình biên dịch **im lặng biên dịch xanh**! Nó nghĩ *"À, `Use(...) const` khác chữ ký với `Use(...)`, chắc anh muốn tạo thêm một hàm mới không liên quan!"* — thế là khe `Slot` trong `vtable` của `BuggySpine` vẫn giữ nguyên hàm cũ của `BaseTool`! Đến lúc chạy game bấm `toolPtr->Use(enemy)`, hàm của lớp con không bao giờ được gọi!

C++11/C++20 giải quyết dứt điểm tai nạn này bằng từ khóa **`override`** đặt ở cuối phần đầu hàm của lớp con:

```cpp
class SafeSpine : public BaseTool {
public:
    int Use(BioHealth& target) override; // ✅ Bắt trình biên dịch kiểm chứng khớp 100% với hàm virtual của cha!
};
```

Khi có chữ **`override`**, hễ chữ ký hàm ở lớp con lệch với lớp cha dù chỉ một dấu `&`, một chữ `const`, hay khi ai đó sửa chữ ký ở lớp cha mà quên cập nhật lớp con, trình biên dịch **báo lỗi biên dịch ngay lập tức**!

> [!IMPORTANT]
> **Quy tắc viết cặp `virtual` / `override` chuẩn C++20:**
> - Tại **lớp cơ sở** (nơi khai sinh hàm đa hình lần đầu): viết **`virtual`** ở đầu (`virtual ToolUseReport Use(ToolBattleContext& ctx);`).
> - Tại **lớp con** (nơi ghi đè hành vi): **không lặp lại chữ `virtual` ở đầu**, chỉ viết **`override`** ở cuối trước dấu `;` hoặc `{` (`ToolUseReport Use(ToolBattleContext& ctx) override;`). Vừa gọn mắt, vừa được trình biên dịch bảo vệ 100%!

---

### 07. Hàm Thuần Ảo (`= 0`) & Lớp Cơ Sở Giao Diện Trừu Tượng (*Abstract Base Class*)

Quay lại lớp `SporeBioTool` của chúng ta: một món `"công cụ sinh học vô danh chung chung"` (không phải túi sương, không phải gai axit, cũng chẳng phải tuyến xung nấm) thì làm gì có hành vi `Use()` mặc định nào hợp lý? Và trong game cũng không bao giờ được phép tồn tại một vật thể lơ lửng mang kiểu `SporeBioTool` trần trụi chưa xác định chủng loại!

C++ cho phép anh diễn đạt chính xác yêu cầu thiết kế đó bằng cách đặt **`= 0`** ở cuối khai báo hàm `virtual` trong lớp cơ sở — gọi là **hàm thuần ảo (*pure virtual function*)**:

```cpp
class SporeBioTool {
public:
    SporeBioTool(const std::string& toolId, int initialCharges);
    virtual ~SporeBioTool() = default;

    // '= 0' tuyên bố: Lớp cơ sở chỉ đặt ra HỢP ĐỒNG GIAO DIỆN,
    // BẮT BUỘC mọi lớp con cụ thể phải tự viết phần cài đặt override!
    virtual ToolUseReport Use(ToolBattleContext& ctx) = 0;
    virtual std::string DescribeSpec() const = 0;
    // ...
};
```

Ngay khi một lớp có ít nhất một hàm `= 0`, nó trở thành **Lớp trừu tượng (*Abstract Class*)** với hai cam kết cứng từ trình biên dịch:
1. **Cấm đúc đối tượng trực tiếp từ lớp trừu tượng:** Mọi câu lệnh kiểu `SporeBioTool raw{"T", 1};` hay `std::make_unique<SporeBioTool>(...)` đều bị chặn lỗi biên dịch ngay tại chỗ!
2. **Cho phép dùng làm kiểu giao diện cho Con trỏ & Tham chiếu:** Anh hoàn toàn khai báo được `SporeBioTool*`, `const SporeBioTool&`, và `std::unique_ptr<SporeBioTool>` để trỏ tới bất kỳ lớp con cụ thể nào (`ShadowMistPod`, `AcidicSporeSpine`, `MyceliumPulseGland`) đã `override` đầy đủ các hàm `= 0`! *(Nếu một lớp con quên `override` dù chỉ 1 hàm `= 0`, bản thân lớp con đó vẫn bị coi là trừu tượng và cũng không tạo được đối tượng!)*

---

### 08. Đọc Đường Gọi Thực Tế (*Call-Path Trace*) Qua Hai Công Cụ Cùng Hàm `Use()`

Bây giờ ta thực hiện đúng bài tập trọng tâm của đề cương: **lần theo đường gọi thực tế** khi `DuplioToolBelt` kích hoạt lần lượt hai khe công cụ khác nhau qua cùng một dòng code `slots_[slotIndex]->Use(ctx)`:
- Khe `0` đang giữ `std::make_unique<ShadowMistPod>("MIST-A", 2, 2)`.
- Khe `1` đang giữ `std::make_unique<AcidicSporeSpine>("SPINE-B", 2, 18, 12)`.
- Trạng thái trận đánh trong `ctx`: `scout` (`45/80 HP`), `sentry` (`60/60 HP`, `10/10 Shield`), `spotlightHeat = 3`.

```mermaid
sequenceDiagram
    participant Main as "Nguoi goi"
    participant Belt as "DuplioToolBelt"
    participant Base as "Giao dien SporeBioTool* (vptr -> vtable)"
    participant Mist as "ShadowMistPod (Khe 0)"
    participant Spine as "AcidicSporeSpine (Khe 1)"

    Main->>Belt: 1. ActivateSlot(0, ctx)
    Belt->>Base: slots_[0]->Use(ctx)
    Base->>Mist: Tra vtable ShadowMistPod -> ShadowMistPod::Use(ctx)
    Mist->>Mist: Kiem user song, con charge, Heat(3) > 0 -> TryConsumeOneCharge()
    Mist-->>Main: ToolUseReport{activated=true, heatReduced=2} (Heat: 3 -> 1)

    Main->>Belt: 2. ActivateSlot(1, ctx)
    Belt->>Base: slots_[1]->Use(ctx)
    Base->>Spine: Tra vtable AcidicSporeSpine -> AcidicSporeSpine::Use(ctx)
    Spine->>Spine: Kiem enemy != nullptr & song, co Shield(10 > 0) -> rawHit = 18 + 12 = 30
    Spine-->>Main: ToolUseReport{activated=true, enemyDamageDealt=30} (Sentry: Sh 0, HP 40)
```

Nhìn vào `DuplioToolBelt::ActivateSlot` trong sơ đồ trên: bản thân lớp `DuplioToolBelt` **không có một câu lệnh `if` hay `switch` nào kiểm tra loại công cụ**! Hôm nay có 3 loại công cụ, ngày mai anh viết thêm công cụ thứ 4 (`LeechTendrilTool` hút máu ở Bài tập E), anh lắp thẳng vào `DuplioToolBelt` chạy ngay mà **không phải sửa một ký tự nào của `DuplioToolBelt`**!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Lớp cơ sở `BaseSensor` có hai phương thức:
> - `std::string Kind() const { return "BaseKind"; }` *(không có `virtual`)*
> - `virtual std::string Ping() const { return "BasePing"; }` *(có `virtual`)*
>
> Lớp con `EchoSensor : public BaseSensor` viết lại cả hai: `Kind()` trả `"EchoKind"` và `Ping() const override` trả `"EchoPing"`.
> Nếu có `EchoSensor echo{}; const BaseSensor& ref{echo};`, thì `ref.Kind()` và `ref.Ping()` lần lượt trả về chuỗi nào?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> - **`ref.Kind()` trả về `"BaseKind"`:** Vì `Kind()` ở lớp cơ sở **không có `virtual`** → liên kết tĩnh chọn hàm theo kiểu khai báo trên giấy `const BaseSensor&`!
> - **`ref.Ping()` trả về `"EchoPing"`:** Vì `Ping()` **có `virtual`** → liên kết động tra `vptr` của đối tượng thật `echo` và gọi đúng `EchoSensor::Ping()`!
> </details>

---

# CHẶNG 3 — PHẦN III. VIRTUAL DESTRUCTOR, BẪY OBJECT SLICING & KHI NÀO CHỌN COMPOSITION

### 09. Luật Sinh Tử Khi Hủy Đa Hình: `virtual ~Base() = default;`

Hãy ghép kiến thức Bài 030 (`std::unique_ptr`) với Bài 031 để thấy tại sao **Virtual Destructor** là quy tắc bắt buộc số 1 của mọi lớp cơ sở đa hình.

Xét trường hợp một công cụ lớp con `CustomToxinTool : public BaseTool` có chứa thêm một chuỗi công thức độc tố dài trên Heap (`std::string formula_{"Long-Heap-Allocated-Formula..."};`):

```cpp
{
    std::unique_ptr<BaseTool> slot{std::make_unique<CustomToxinTool>()};
} // <--- Chuyện gì xảy ra ở dấu '}' này khi ~unique_ptr<BaseTool>() xóa đối tượng?
```

Tại dấu `}`, `slot` chỉ biết mình đang cầm một con trỏ kiểu lớp cơ sở **`BaseTool*`**, nên nó phát lệnh hủy đối tượng thông qua `BaseTool*`! Lúc này có hai kịch bản trái ngược nhau một trời một vực:

| Thiết kế ở lớp cơ sở `BaseTool` | Điều thực sự xảy ra tại dấu `}` | Hậu quả bộ nhớ |
| :--- | :--- | :--- |
| **❌ THIẾU `virtual`:**<br>`~BaseTool() = default;` *(hoặc không khai báo)* | **Liên kết tĩnh!** C++ chỉ nhìn nhãn `BaseTool*` nên **CHỈ gọi `~BaseTool()`**, **bỏ qua hoàn toàn `~CustomToxinTool()`**! | Phần đuôi của lớp con (`formula_`, `vector`...) **không bao giờ được chạy destructor → Rò rỉ bộ nhớ + Undefined Behavior** khi trả sai kích thước khối nhớ về Heap! |
| **✅ CÓ `virtual`:**<br>`virtual ~BaseTool() = default;` | **Liên kết động qua `vtable` (`Slot 0`)!** CPU nhảy vào **`~CustomToxinTool()` trước** (dọn sạch `formula_` ở phần đuôi), rồi tự động chạy tiếp **`~BaseTool()`** (dọn phần đầu) và trả đúng kích thước toàn khối về Heap! | **An toàn và sạch 100% (`0` byte rò rỉ)!** |

> [!CAUTION]
> **Khẩu quyết đóng đinh suốt sự nghiệp C++:**
> Hễ một `class` có **dù chỉ MỘT hàm `virtual`** (tức là được thiết kế để làm lớp cơ sở đa hình), anh **BẮT BUỘC** phải viết dòng **`virtual ~TenLopCoSo() = default;`** (hoặc `virtual ~TenLopCoSo() { ... }`) trong phần `public` của lớp cơ sở đó!

---

### 10. Bẫy Cắt Cụt Đối Tượng (*Object Slicing*): Khi Bản Sao Theo Giá Trị Chặt Đứt Phần Lớp Con

Nếu thiếu `virtual destructor` là lỗi của người thiết kế lớp cơ sở, thì **Object Slicing (*cắt cụt đối tượng*)** là cái bẫy phổ biến nhất của người gọi hàm khi quên mất quy tắc tham chiếu/con trỏ!

Hãy quay lại `InvaderUnit` (`48 bytes`) và lớp con `SpotlightDrone : public InvaderUnit` (`56 bytes`, có thêm `beamRadiusMeters_ = 30` ở phần đuôi và hàm `ExecuteTurnAction() override`). Chuyện gì xảy ra khi ai đó viết hàm nhận tham số lớp cơ sở **THEO GIÁ TRỊ** (quên dấu `&` hoặc `*`)?

```cpp
// ❌ BẪY OBJECT SLICING: Tham số 'slicedCopy' nhận InvaderUnit THEO GIÁ TRỊ (không có '&' hay '*')!
std::string TriggerByValueSliced(InvaderUnit slicedCopy) {
    return slicedCopy.ExecuteTurnAction();
}

SpotlightDrone drone{"INV-Drone01", 12, 30};
std::cout << TriggerByValueSliced(drone) << "\n";
```

Hãy nhìn nhát dao cơ học diễn ra trên Stack ngay lúc truyền `drone` (`56 bytes`) vào ô tham số `slicedCopy` (`48 bytes`):

```text
Đối tượng gốc drone (SpotlightDrone - 56 bytes):
+----------------------------------------------------+------------------------+
| Phần InvaderUnit (48B) [vptr -> SpotlightDrone]    | beamRadiusMeters_ = 30 |
+----------------------------------------------------+------------------------+
                         │                             ▲
      Chép 48B phần đầu  │                             │ ✂️ BỊ CHẶT ĐỨT VỨT BỎ!
      & GHI ĐÈ lại vptr! ▼
+----------------------------------------------------+
| Bản sao slicedCopy (InvaderUnit - CHỈ CÓ 48B!)     |
| [vptr -> InvaderUnit!] (Đổi hẳn về lớp cơ sở gốc!) |
+----------------------------------------------------+
```

Ba hậu quả xảy ra tức khắc:
1. **Mất dữ liệu lớp con:** `8 bytes` phần đuôi chứa `beamRadiusMeters_ = 30` không vừa khít ô `48 bytes` nên bị **gọt phăng mất sạch**!
2. **Mất luôn bản sắc đa hình:** Bản sao `slicedCopy` được tạo bởi copy constructor của `InvaderUnit`, nên `vptr` của `slicedCopy` bị đặt thành **`vtable` của `InvaderUnit`**! Khi gọi `slicedCopy.ExecuteTurnAction()`, dù hàm đó có `virtual` đi nữa, nó vẫn chạy phiên bản `"dung yen canh gac"` của lớp cha `InvaderUnit`!
3. **Tai họa tương tự với `std::vector<InvaderUnit>`:** Nếu anh khai báo `std::vector<InvaderUnit> wave;` (lưu giá trị trực tiếp) rồi `wave.push_back(SpotlightDrone{...});`, mọi con drone nhét vào mảng đều bị gọt cụt cánh thành `InvaderUnit` thường ngay tại cửa mảng!

#### Ba tầng phòng thủ xóa sổ vĩnh viễn Object Slicing

1. **Khi truyền tham số đa hình vào hàm:** Luôn truyền qua **`const Base&` / `Base&`** hoặc **`const Base*` / `Base*`** (`0` sao chép → `0` cắt cụt!).
2. **Khi lưu danh sách sở hữu các đối tượng đa hình:** Luôn dùng **`std::vector<std::unique_ptr<Base>>`** (như Bài 030!), tuyệt đối không dùng `std::vector<Base>`!
3. **Khóa cứng ngay trên lớp cơ sở (Chuẩn C++20 trong Lab 02):** Đánh dấu **`Base(const Base&) = delete; Base& operator=(const Base&) = delete;`** trên lớp cơ sở đa hình! Khi đó, bất kỳ ai trong dự án vô tình viết hàm nhận `Base` theo giá trị hoặc `std::vector<Base>` sẽ bị trình biên dịch chặn đứng ngay từ giây đầu tiên!

---

### 11. Chọn Composition (Bài 027) Hay Kế Thừa (Bài 031)?

Sau khi biết cả Composition lẫn Kế thừa, người mới rất hay bị cám dỗ dùng Kế thừa bừa bãi: *"Lớp `Duplio` cần máu `BioHealth` à? Thế viết luôn `class Duplio : public BioHealth` cho đỡ phải gọi `scout.Health().CurrentHp()`!"*

Đề cương Bài 031 nhắc rất rõ nguyên tắc thiết kế hiện đại: **"Chọn composition nếu chỉ cần ghép thành phần."**

Hãy xem chuyện gì xảy ra nếu anh lạm dụng Kế thừa để ghép thành phần:
- Nếu `Duplio` vừa cần máu `BioHealth`, vừa cần kho hàng `CargoPod`, vừa cần đai công cụ `DuplioToolBelt`, chẳng lẽ anh cho `Duplio` đa kế thừa từ cả 3 lớp đó — biến một sinh vật thành *"vừa là một cục máu, vừa là một cái ba-lô, vừa là một cái thắt lưng"*? Mọi hàm `public` của cả 3 lớp sẽ trộn lẫn vào một mặt phẳng khổng lồ không sao kiểm soát nổi bất biến liên thành phần (Bài 027)!
- Hơn nữa, `BioHealth` không hề có `virtual ~BioHealth()` (vì nó không được thiết kế làm lớp cơ sở đa hình!). Kế thừa từ một lớp giá trị không có virtual destructor sẽ mở toang cánh cửa cho lỗi rò rỉ hủy đa hình ở Mục 09!

| Câu hỏi kiểm tra thiết kế | Dùng **Composition** (`A` chứa `B b_;` — Bài 027) | Dùng **Kế thừa đa hình** (`D : public Base` — Bài 031) |
| :--- | :--- | :--- |
| **1. Ngữ nghĩa đời thực** | **"Có một" (*Has-A*):** `Duplio` *có một* `BioHealth`, `DuplioToolBelt` *có một* danh sách công cụ. | **"Là một biến thể của" (*Is-A*):** `ShadowMistPod` *là một* `SporeBioTool`, `AcidicSporeSpine` *là một* `SporeBioTool`. |
| **2. Mục đích kỹ thuật** | Lắp ghép nhiều mảnh dữ liệu/trách nhiệm độc lập lại thành một thực thể lớn hơn. | Cho phép bên ngoài gọi **cùng một giao diện hàm `virtual` (`Use()`)** lên nhiều chủng loại khác nhau thông qua `Base*` / `Base&` / `unique_ptr<Base>`. |
| **3. Mức độ gắn chặt (*Coupling*)** | **Lỏng, an toàn cao:** `b_` là `private`, lớp chứa hoàn toàn kiểm soát cửa ra vào. | **Chặt nhất trong C++:** Lớp con phụ thuộc trực tiếp vào giao diện `public`/`protected` của lớp cha. |

> **Công thức vàng kết hợp cả hai trong kiến trúc Game (chính là Lab 02 của chúng ta!):**
> Dùng **Kế thừa giao diện mỏng** cho các họ biến thể cùng chung một nút bấm (`ShadowMistPod`, `AcidicSporeSpine`, `MyceliumPulseGland` cùng kế thừa `SporeBioTool`), rồi dùng **Composition** để lắp danh sách `std::vector<std::unique_ptr<SporeBioTool>>` đó vào bên trong `DuplioToolBelt` / `Duplio`!

---

### 12. Quy Trình 4 Bước Đọc Bằng Mắt Mọi Lời Gọi Hàm Khi Có Kế Thừa

Mỗi khi đọc code của AI hoặc bài kiểm tra có lớp cha `Base` và lớp con `Derived`, gặp một lời gọi `x.Func()` hay `p->Func()`, anh chỉ cần dò đúng **4 bước tuần tự** này là biết chính xác 100% hàm nào sẽ chạy:

1. **Bước 1 — Soi xem có bị *Object Slicing* từ trước không:**
   - Nếu `x` là một **biến/tham số theo giá trị kiểu `Base`** (được chép từ `Derived` sang `Base x{derivedObj};`), đối tượng đã bị cắt cụt thành `Base` thật sự rồi → **chắc chắn 100% chạy `Base::Func`**, không cần xét gì thêm!
2. **Bước 2 — Nếu gọi qua Con trỏ hoặc Tham chiếu (`Base*`, `Base&`, `unique_ptr<Base>`), mở lớp `Base` kiểm tra chữ `virtual`:**
   - Nếu `Func` ở `Base` **KHÔNG có `virtual`** → Liên kết tĩnh! **Chạy `Base::Func`** theo đúng kiểu trên giấy của con trỏ/tham chiếu.
   - Nếu `Func` ở `Base` **CÓ `virtual`** → Liên kết động! Chuyển sang Bước 3.
3. **Bước 3 — Xác định chủng loại thật sự của đối tượng ở đích đến:**
   - Xem con trỏ/tham chiếu đang trỏ vào đối tượng được tạo ra bằng kiểu cụ thể nào (ví dụ `std::make_unique<EchoSensor>()` → kiểu động thật sự là `EchoSensor`).
4. **Bước 4 — Xem lớp con thật sự có `override` hàm đó không:**
   - Nếu `EchoSensor` có định nghĩa `Func(...) override` → **Chạy `EchoSensor::Func`**!
   - Nếu lớp con (ví dụ `SilentSensor`) không viết lại `Func` → nó kế thừa bản của cha, **chạy `Base::Func`**!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Áp dụng ngay Quy trình 4 bước ở Mục 12 cho `BaseSensor` (`Kind()` không `virtual`, `Ping()` có `virtual`), `EchoSensor : public BaseSensor` (viết lại cả `Kind` và `Ping override`), và `SilentSensor : public BaseSensor` (viết lại `Kind`, **không** viết lại `Ping`):
> 1. `SilentSensor s{}; const BaseSensor& r{s};` → `r.Kind()` và `r.Ping()` chạy hàm của ai?
> 2. `EchoSensor e{}; BaseSensor copyVal{e};` → `copyVal.Ping()` chạy hàm của ai? Vì sao?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> 1. `r.Kind()` chạy **`BaseSensor::Kind`** (`"BaseKind"` — Bước 2: không `virtual`). `r.Ping()` chạy **`BaseSensor::Ping`** (`"BasePing"` — Bước 3 & 4: kiểu thật là `SilentSensor`, nhưng `SilentSensor` không override `Ping()` nên dùng bản kế thừa từ `BaseSensor`!).
> 2. `copyVal.Ping()` chạy **`BaseSensor::Ping`** (`"BasePing"`)! Vì `BaseSensor copyVal{e};` là sao chép theo giá trị (Bước 1: **Object Slicing**), `copyVal` chỉ còn là một đối tượng `BaseSensor` thuần túy với `vptr` của `BaseSensor`!
> </details>

---

# CHẶNG 4 — PHẦN IV. 4 BẪY KẾ THỪA & ĐA HÌNH THỰC TẾ TRÊN GCC 13.3 + ADDRESSSANITIZER

*(Mọi thông báo cảnh báo, lỗi biên dịch và biên bản AddressSanitizer dưới đây đều được trích nguyên văn khi chạy thực tế trên GCC 13.3 x86-64.)*

### 13. Bẫy 1 — Hủy Đa Hình Khi Thiếu `virtual` Ở Destructor (`allocated 40 bytes` vs `deallocated 8 bytes`!)

Hãy xem tận mắt thảm họa xảy ra trong RAM khi lớp cơ sở có hàm `virtual` nhưng người viết **quên chữ `virtual` trước destructor**:

```cpp
class BrokenBaseNoVirtualDtor {
public:
    ~BrokenBaseNoVirtualDtor() { // ❌ THIẾU chữ virtual! (Chỉ có 8 bytes vptr)
        std::cout << "  [CHAY] ~BrokenBaseNoVirtualDtor\n";
    }
    virtual int Power() const { return 1; }
};

class HeavyDerivedWithHeapString : public BrokenBaseNoVirtualDtor {
public:
    HeavyDerivedWithHeapString()
        : secretHeapBuffer_{"Long-String-Over-15-Chars-Allocated-On-Heap-Will-Leak!"} {}
    ~HeavyDerivedWithHeapString() {
        std::cout << "  [CHAY] ~HeavyDerivedWithHeapString\n";
    }
    int Power() const override { return static_cast<int>(secretHeapBuffer_.size()); }
private:
    std::string secretHeapBuffer_; // Nặng 32 bytes -> Tổng lớp con = 8 + 32 = 40 bytes!
};
```

Khi một đối tượng `HeavyDerivedWithHeapString` (`40 bytes`) bị xóa thông qua con trỏ lớp cơ sở `BrokenBaseNoVirtualDtor*` (dù qua `delete` hay qua `std::unique_ptr<BrokenBaseNoVirtualDtor>`):

1. **Ngay lúc biên dịch** (với `-Wall -Wnon-virtual-dtor`), GCC 13.3 đã gióng hồi chuông cảnh báo:
   ```text
   warning: deleting object of polymorphic class type 'BrokenBaseNoVirtualDtor'
            which has non-virtual destructor might cause undefined behavior [-Wdelete-non-virtual-dtor]
   ```
2. **Ngay lúc chạy với AddressSanitizer (`-fsanitize=address`):** Dòng `[CHAY] ~HeavyDerivedWithHeapString` **KHÔNG BAO GIỜ XUẤT HIỆN** (bộ đệm chuỗi của lớp con bị bỏ mặc rò rỉ!), và ASan lập tức chặn chương trình với bằng chứng không thể chối cãi:
   ```text
   ERROR: AddressSanitizer: new-delete-type-mismatch on 0x504000000010 in thread T0:
     object passed to delete has wrong type:
     size of the allocated type:   40 bytes;
     size of the deallocated type: 8 bytes.
   ```
   Nhìn hai dòng chữ vàng ngọc kia: **Lúc tạo xin `40 bytes` (cả Cha lẫn Con), lúc xóa chỉ trả lại `8 bytes` (mỗi phần Cha)!**
   Và toàn bộ thảm họa này biến mất hoàn toàn chỉ bằng **1 từ khóa duy nhất**: `virtual ~BrokenBaseNoVirtualDtor() = default;`!

---

### 14. Bẫy 2 — Gõ Lệch Chữ Ký Hàm Ở Lớp Con Được `override` Cứu Mạng Kịp Thời

Giả sử hàm ở lớp cơ sở `SporeBioTool` là `virtual ToolUseReport Use(ToolBattleContext& ctx) = 0;` (không `const`), nhưng ở lớp con người viết lỡ tay thêm chữ `const` ở cuối:

```cpp
class BrokenMistTool : public SporeBioTool {
public:
    BrokenMistTool() : SporeBioTool{"BROKEN", 1} {}
    ToolUseReport Use(ToolBattleContext& ctx) const override; // ❌ Lệch chữ 'const'!
    std::string DescribeSpec() const override { return "Broken"; }
};
```

Nhờ có từ khóa **`override`**, thay vì âm thầm tạo hàm mới gây lỗi logic, GCC 13.3 chặn đứng ngay lúc biên dịch:

```text
error: 'ToolUseReport BrokenMistTool::Use(ToolBattleContext&) const'
       marked 'override', but does not override
   12 |     ToolUseReport Use(ToolBattleContext& ctx) const override {
      |                   ^~~
```

Chỉ cần đọc câu `marked 'override', but does not override`, anh biết ngay 100%: *"Tên hàm hoặc tham số hoặc chữ `const` ở lớp con đang không khớp với hàm `virtual` của lớp cha!"* — mở hai file `.h` đặt cạnh nhau là sửa xong trong 10 giây.

---

### 15. Bẫy 3 — Cố Khởi Tạo Lớp Trừu Tượng (`= 0`) Hoặc Lớp Con Quên Cài Đủ Hàm `= 0`

Khi gặp một lớp giao diện có hàm thuần ảo `= 0`, có hai lỗi biên dịch anh cần đọc hiểu ngay:

1. **Khai báo biến giá trị trực tiếp từ lớp cơ sở trừu tượng (`SporeBioTool rawTool{"RAW", 1};`):**
   ```text
   error: cannot declare variable 'rawTool' to be of abstract type 'SporeBioTool'
   note:   because the following virtual functions are pure within 'SporeBioTool':
   note:     'virtual ToolUseReport SporeBioTool::Use(ToolBattleContext&)'
   note:     'virtual std::string SporeBioTool::DescribeSpec() const'
   ```
2. **Tạo lớp con mới `IncompleteTool : public SporeBioTool` đã viết `Use(...) override` nhưng QUÊN chưa viết `DescribeSpec() const override`:**
   ```text
   error: cannot declare variable 't' to be of abstract type 'IncompleteTool'
   note:   because the following virtual functions are pure within 'IncompleteTool':
   note:     'virtual std::string SporeBioTool::DescribeSpec() const'
   ```
   Trình biên dịch liệt kê đích danh từng hàm `= 0` nào còn thiếu ở dòng `note:` — anh chỉ việc cài đặt đủ các hàm `override` đó là lớp con trở thành lớp cụ thể (*concrete class*) dùng với `std::make_unique` mượt mà!

---

### 16. Bẫy 4 — Khóa Chặt Mọi Cửa Ngõ Object Slicing Bằng `= delete` Trên Lớp Cơ Sở

Ở Mục 10, anh đã thấy truyền đối tượng đa hình theo giá trị `void Trigger(BaseTool copy)` nguy hiểm thế nào. Trong `class SporeBioTool` của Lab 02, chúng ta cài sẵn hai dòng chốt chặn ngay trên lớp cơ sở:

```cpp
SporeBioTool(const SporeBioTool&) = delete;
SporeBioTool& operator=(const SporeBioTool&) = delete;
```

Nhờ hai dòng này, kể cả khi lớp cơ sở không có hàm `= 0` (như `InvaderUnit` nếu anh cũng gắn `= delete`), **bất kỳ ai viết nhầm `void Trigger(InvaderUnit copy)` hoặc `std::vector<InvaderUnit>` đều bị trình biên dịch từ chối ngay lập tức** — ép toàn bộ dự án phải đi đúng đường cao tốc đa hình là `const Base&`, `Base*` hoặc `std::unique_ptr<Base>`!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> 1. Khi thấy GCC báo `error: '...' marked 'override', but does not override`, anh cần kiểm tra 3 chi tiết nào giữa khai báo hàm ở lớp con và lớp cha?
> 2. Khi thấy GCC báo `cannot declare variable 'x' to be of abstract type 'MyTool'`, nguyên nhân là gì?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> 1. Kiểm tra: **(a)** Hàm bên lớp cha đã có từ khóa **`virtual`** và đúng chính tả tên hàm chưa; **(b)** Danh sách **kiểu tham số** (có/không `const`, có/không `&` hay `*`) có khớp y hệt chưa; **(c)** Hậu tố **`const` ở cuối hàm** của con và cha có giống hệt nhau chưa!
> 2. Hoặc `MyTool` chính là lớp giao diện trừu tượng, hoặc `MyTool` là lớp con nhưng **vẫn còn sót ít nhất một hàm thuần ảo `= 0` của lớp cha chưa được `override`** (nhìn dòng `note:` ngay bên dưới lỗi là thấy tên hàm còn thiếu!).
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB: 2 CHƯƠNG TRÌNH C++20 KIỂM CHỨNG ĐA HÌNH & CHỐNG SLICING

### 17. Lab 01 (1 File Độc Lập): Quan Sát Ctor/Dtor Cha–Con, Hàm Thường vs `virtual` & Hiện Trường Object Slicing

Lab 01 được thiết kế riêng cho người lần đầu học Kế thừa: anh sẽ nhìn thấy từng dòng log `[1.BASE-CTOR] → [2.DERIVED-CTOR]` lúc sinh, sự trái ngược giữa hàm không `virtual` và hàm `virtual` trên cùng một tham chiếu `baseRef`, nhát dao **Object Slicing** ở Cảnh 3, và trật tự hủy ngược `[1.DERIVED-DTOR] → [2.BASE-DTOR]` ở Cảnh 4!

*(Lưu ý: Trong Lab 01 ta cố ý CHƯA khóa `= delete` trên `InvaderUnit` để anh được chứng kiến tận mắt nhát dao Object Slicing diễn ra lúc chạy ở Cảnh 3; sang Lab 02 chuẩn công nghiệp ta sẽ khóa `= delete` lại!)*

```cpp
// poa31_lab1_polymorphism_and_slicing.cpp
// Lab 01 - Bai 031: Quan sat thu tu Ctor/Dtor Cha-Con, khac biet giua ham thuong va virtual,
// tan mat thay Object Slicing cat cut phan lop con, va huy da hinh an toan qua virtual destructor.
#include <iostream>
#include <memory>
#include <string>
#include <vector>

// Lop co so (Base class): don vi tuan tra Invader
class InvaderUnit {
public:
    InvaderUnit(const std::string& code, int basePower)
        : code_{code.empty() ? "INV-00" : code},
          basePower_{(basePower < 1) ? 1 : basePower} {
        std::cout << "    [1.BASE-CTOR   ] InvaderUnit '" << code_ << "'\n";
    }

    // LUAT SONG CON: Lop co so da hinh BAT BUOC co virtual destructor!
    virtual ~InvaderUnit() {
        std::cout << "    [2.BASE-DTOR   ] ~InvaderUnit '" << code_ << "'\n";
    }

    // (A) Ham KHONG co virtual -> Lien ket tinh (Static Dispatch theo kieu tren giay!)
    std::string NonVirtualRoleLabel() const {
        return "Base-GenericInvader";
    }

    // (B) Ham CO virtual -> Lien ket dong (Dynamic Dispatch qua vptr/vtable!)
    virtual std::string ExecuteTurnAction() const {
        return code_ + " dung yen canh gac (power=" + std::to_string(basePower_) + ")";
    }

    const std::string& Code() const { return code_; }
    int BasePower() const { return basePower_; }

private:
    std::string code_{"INV-00"};
    int basePower_{10};
};

// Lop con 1: Drone quet den pha
class SpotlightDrone : public InvaderUnit {
public:
    SpotlightDrone(const std::string& code, int basePower, int beamRadiusMeters)
        : InvaderUnit{code, basePower},
          beamRadiusMeters_{(beamRadiusMeters < 1) ? 1 : beamRadiusMeters} {
        std::cout << "    [2.DERIVED-CTOR] SpotlightDrone '" << Code()
                  << "' (ban kinh den=" << beamRadiusMeters_ << "m)\n";
    }

    ~SpotlightDrone() override {
        std::cout << "    [1.DERIVED-DTOR] ~SpotlightDrone '" << Code() << "'\n";
    }

    // Che ten ham khong virtual cua cha (KHONG phai da hinh!)
    std::string NonVirtualRoleLabel() const {
        return "Derived-SpotlightDrone";
    }

    // Ghi de da hinh that su co tu khoa bao ve override
    std::string ExecuteTurnAction() const override {
        return Code() + " quet chum den pha " + std::to_string(beamRadiusMeters_)
               + "m (power=" + std::to_string(BasePower()) + ")";
    }

private:
    int beamRadiusMeters_{25};
};

// Lop con 2: Linh phun lua nhiet hach
class ThermalFlamer : public InvaderUnit {
public:
    ThermalFlamer(const std::string& code, int basePower, int burnBonus)
        : InvaderUnit{code, basePower},
          burnBonus_{(burnBonus < 0) ? 0 : burnBonus} {
        std::cout << "    [2.DERIVED-CTOR] ThermalFlamer '" << Code()
                  << "' (dot them=+" << burnBonus_ << ")\n";
    }

    ~ThermalFlamer() override {
        std::cout << "    [1.DERIVED-DTOR] ~ThermalFlamer '" << Code() << "'\n";
    }

    std::string ExecuteTurnAction() const override {
        return Code() + " phun lua tong sat thuong="
               + std::to_string(BasePower() + burnBonus_);
    }

private:
    int burnBonus_{15};
};

// BAY OBJECT SLICING: Nhan tham so lop co so THEO GIA TRI -> chat cut phan lop con!
std::string TriggerByValueSliced(InvaderUnit slicedCopy) {
    return slicedCopy.ExecuteTurnAction();
}

// CHUAN DA HINH: Nhan tham so lop co so QUA THAM CHIEU (hoac con tro) -> giu nguyen lop con!
std::string TriggerByConstRefPolymorphic(const InvaderUnit& unitRef) {
    return unitRef.ExecuteTurnAction();
}

int main() {
    std::cout << "=== CANH 1: Bo cuc kich thuoc (co vptr 8B) & Thu tu Ctor/Dtor Cha-Con ===\n";
    std::cout << "  sizeof(InvaderUnit)    = " << sizeof(InvaderUnit) << " bytes\n";
    std::cout << "  sizeof(SpotlightDrone) = " << sizeof(SpotlightDrone)
              << " bytes (chua phan Base + beamRadiusMeters_)\n";
    static_assert(
        sizeof(SpotlightDrone) >= sizeof(InvaderUnit),
        "Derived object always contains full Base subobject");

    {
        SpotlightDrone localDrone{"INV-Drone01", 12, 30};
        std::cout << "\n=== CANH 2: Goi qua const InvaderUnit& - Ham thuong vs Ham virtual ===\n";
        const InvaderUnit& baseRef{localDrone};
        std::cout << "  baseRef.NonVirtualRoleLabel() = " << baseRef.NonVirtualRoleLabel()
                  << "  <-- Goi theo nhan tinh Base!\n";
        std::cout << "  baseRef.ExecuteTurnAction()   = " << baseRef.ExecuteTurnAction()
                  << "  <-- Nhay dung vao SpotlightDrone::ExecuteTurnAction!\n";

        std::cout << "\n=== CANH 3: Nhat dao Object Slicing (By-Value vs By-Reference) ===\n";
        std::cout << "  Truyen THEO GIA TRI (bi cat cut!): "
                  << TriggerByValueSliced(localDrone) << "\n";
        std::cout << "  Truyen QUA THAM CHIEU (da hinh!) : "
                  << TriggerByConstRefPolymorphic(localDrone) << "\n";
        std::cout << "  -> Sap ket thuc block cua localDrone:\n";
    }

    std::cout << "\n=== CANH 4: Danh sach da hinh vector<unique_ptr<InvaderUnit>> & Virtual Dtor ===\n";
    {
        std::vector<std::unique_ptr<InvaderUnit>> patrolWave{};
        patrolWave.push_back(std::make_unique<SpotlightDrone>("INV-SkyEye", 10, 40));
        patrolWave.push_back(std::make_unique<ThermalFlamer>("INV-Scorcher", 20, 18));

        std::cout << "  -- Duyet danh sach goi cung 1 giao dien unit->ExecuteTurnAction() --\n";
        for (const auto& unit : patrolWave) {
            std::cout << "    * " << unit->ExecuteTurnAction() << "\n";
        }
        std::cout << "  -- Ra khoi block: ~unique_ptr<InvaderUnit> huy da hinh tu Con ve Cha --\n";
    }
    return 0;
}
```

---

### 18. Kết Quả Chạy Thực Tế Lab 01 & Hai Chi Tiết Bộ Nhớ Cực Đắt Giá

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -fsanitize=address,undefined -g \
    poa31_lab1_polymorphism_and_slicing.cpp -o lab1_san
./lab1_san
```

Kết quả xuất ra trên GCC 13.3 x86-64 (khớp 100% giữa Debug, Release và Sanitizer):

```text
=== CANH 1: Bo cuc kich thuoc (co vptr 8B) & Thu tu Ctor/Dtor Cha-Con ===
  sizeof(InvaderUnit)    = 48 bytes
  sizeof(SpotlightDrone) = 48 bytes (chua phan Base + beamRadiusMeters_)
    [1.BASE-CTOR   ] InvaderUnit 'INV-Drone01'
    [2.DERIVED-CTOR] SpotlightDrone 'INV-Drone01' (ban kinh den=30m)

=== CANH 2: Goi qua const InvaderUnit& - Ham thuong vs Ham virtual ===
  baseRef.NonVirtualRoleLabel() = Base-GenericInvader  <-- Goi theo nhan tinh Base!
  baseRef.ExecuteTurnAction()   = INV-Drone01 quet chum den pha 30m (power=12)  <-- Nhay dung vao SpotlightDrone::ExecuteTurnAction!

=== CANH 3: Nhat dao Object Slicing (By-Value vs By-Reference) ===
  Truyen THEO GIA TRI (bi cat cut!): INV-Drone01 dung yen canh gac (power=12)
    [2.BASE-DTOR   ] ~InvaderUnit 'INV-Drone01'
  Truyen QUA THAM CHIEU (da hinh!) : INV-Drone01 quet chum den pha 30m (power=12)
  -> Sap ket thuc block cua localDrone:
    [1.DERIVED-DTOR] ~SpotlightDrone 'INV-Drone01'
    [2.BASE-DTOR   ] ~InvaderUnit 'INV-Drone01'

=== CANH 4: Danh sach da hinh vector<unique_ptr<InvaderUnit>> & Virtual Dtor ===
    [1.BASE-CTOR   ] InvaderUnit 'INV-SkyEye'
    [2.DERIVED-CTOR] SpotlightDrone 'INV-SkyEye' (ban kinh den=40m)
    [1.BASE-CTOR   ] InvaderUnit 'INV-Scorcher'
    [2.DERIVED-CTOR] ThermalFlamer 'INV-Scorcher' (dot them=+18)
  -- Duyet danh sach goi cung 1 giao dien unit->ExecuteTurnAction() --
    * INV-SkyEye quet chum den pha 40m (power=10)
    * INV-Scorcher phun lua tong sat thuong=38
  -- Ra khoi block: ~unique_ptr<InvaderUnit> huy da hinh tu Con ve Cha --
    [1.DERIVED-DTOR] ~SpotlightDrone 'INV-SkyEye'
    [2.BASE-DTOR   ] ~InvaderUnit 'INV-SkyEye'
    [1.DERIVED-DTOR] ~ThermalFlamer 'INV-Scorcher'
    [2.BASE-DTOR   ] ~InvaderUnit 'INV-Scorcher'
```

Hãy soi **hai chi tiết thực chứng tuyệt hay** trong bảng kết quả vừa chạy:
1. **Ở Cảnh 1 (`sizeof` đều bằng `48 bytes` trên GCC Linux):** Trong `InvaderUnit`, `vptr` (`8B`) + `code_` (`32B`) + `basePower_` (`4B`) tổng cộng `44 bytes`, còn dư `4 bytes` đệm đuôi (*tail padding*) để tròn bội số `8` là `48 bytes`. Trình biên dịch GCC thông minh nhét luôn biến `beamRadiusMeters_` (`4B`) của lớp con `SpotlightDrone` vào đúng `4 bytes` đệm trống đó nên chưa tốn thêm byte thứ `49`!
2. **Ở Cảnh 3 (dòng `[2.BASE-DTOR] ~InvaderUnit 'INV-Drone01'` lòi ra ngay giữa Cảnh 3!):** Ngay sau khi `TriggerByValueSliced(localDrone)` chạy xong, bóng ma bản sao `slicedCopy` bị hủy — và anh thấy đấy, **CHỈ CÓ `~InvaderUnit` chạy mà KHÔNG HỀ CÓ `~SpotlightDrone`**! Bằng chứng sống động rằng bản sao đó đã bị chặt đứt hoàn toàn khỏi giống loài `SpotlightDrone`!

---

### 19. Lab 02 (Project `5` File): Giao Diện `SporeBioTool` (`Use()`) + 3 Công Cụ `override` + Đai Lưng `DuplioToolBelt` + `16` Ca Kiểm Thử

Lab 02 hội tụ trọn vẹn toàn bộ tinh hoa của Phần 04 cho tới Bài 031:
- **`bio_health.h` / `bio_health.cpp`:** Tái sử dụng nguyên văn lần thứ 6 liên tiếp từ Bài 026!
- **`SporeBioTool` (`spore_tools.h`/`.cpp`):** Lớp cơ sở giao diện thuần ảo (`Use(...) = 0`, `DescribeSpec() const = 0`), có `virtual ~SporeBioTool() = default;` và khóa `= delete` chống Object Slicing.
- **Ba lớp con `override`:** `ShadowMistPod` (xóa đèn pha), `AcidicSporeSpine` (đâm gai ăn mòn giáp mục tiêu `BioHealth*`), và `MyceliumPulseGland` (hồi phục sinh lực cho `BioHealth&`).
- **`DuplioToolBelt`:** Ghép bằng **Composition** (`std::vector<std::unique_ptr<SporeBioTool>> slots_`) để kích hoạt đa hình bất kỳ công cụ nào qua 1 dòng `slots_[idx]->Use(ctx)`.

#### Tệp 1/5: `bio_health.h` *(Tái sử dụng nguyên vẹn từ Bài 026–030)*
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

#### Tệp 2/5: `bio_health.cpp` *(Tái sử dụng nguyên vẹn từ Bài 026–030)*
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

#### Tệp 3/5: `spore_tools.h`
```cpp
#pragma once

#include <memory>
#include <string>
#include <vector>

#include "bio_health.h"

// Goi ngu canh chien dau truyen vao khi Duplio bam kich hoat 1 cong cu sinh hoc:
// - userHealth : luon ton tai (BioHealth&)
// - enemyTarget: co the khong co muc tieu (BioHealth* == nullptr)
// - spotlightHeat: do nong den pha hien tai [0..3] (int&)
struct ToolBattleContext {
    BioHealth& userHealth;
    BioHealth* enemyTarget{nullptr};
    int& spotlightHeat;
};

struct ToolUseReport {
    bool activated{false};
    std::string toolId{};
    int userHpRestored{0};
    int enemyDamageDealt{0};
    int heatReduced{0};
};

// LOP CO SO GIAO DIEN TRUU TUONG (Abstract Base Class):
// - Cam sao chep (= delete) de CHAN DUNG 100% moi tai nan Object Slicing ngay luc bien dich!
// - Co virtual destructor de huy da hinh qua std::unique_ptr<SporeBioTool> an toan tuyet doi!
// - Ham thuan ao Use(...) = 0 buoc moi cong cu lop con phai dinh nghia hanh vi override rieng!
class SporeBioTool {
public:
    SporeBioTool(const std::string& toolId, int initialCharges);

    SporeBioTool(const SporeBioTool&) = delete;
    SporeBioTool& operator=(const SporeBioTool&) = delete;

    virtual ~SporeBioTool() = default;

    // Giao dien da hinh chung cho moi cong cu sinh hoc
    virtual ToolUseReport Use(ToolBattleContext& ctx) = 0;

    // Mo ta thong so dac thu cua tung cong cu
    virtual std::string DescribeSpec() const = 0;

    const std::string& ToolId() const;
    int RemainingCharges() const;
    bool HasCharges() const;

protected:
    // Chi cho phep cac lop con goi de tieu thu 1 lieu khi kich hoat thanh cong
    bool TryConsumeOneCharge();

private:
    std::string toolId_{"TOOL-Unnamed"};
    int charges_{0};
};

// CONG CU CON 1: Tui Suong Bao Tu Den (xoa dau vet den pha Invader, khong can muc tieu!)
class ShadowMistPod : public SporeBioTool {
public:
    ShadowMistPod(const std::string& toolId, int initialCharges, int heatCooling);

    ToolUseReport Use(ToolBattleContext& ctx) override;
    std::string DescribeSpec() const override;

    int HeatCooling() const;

private:
    int heatCooling_{2};
};

// CONG CU CON 2: Gai Bao Tu Axit (tan cong enemyTarget; cong them sat thuong an mon neu dich co Shield!)
class AcidicSporeSpine : public SporeBioTool {
public:
    AcidicSporeSpine(
        const std::string& toolId,
        int initialCharges,
        int baseDamage,
        int shieldCorrodeBonus);

    ToolUseReport Use(ToolBattleContext& ctx) override;
    std::string DescribeSpec() const override;

    int BaseDamage() const;
    int ShieldCorrodeBonus() const;

private:
    int baseDamage_{15};
    int shieldCorrodeBonus_{10};
};

// CONG CU CON 3: Tuyen Xung Nam Hoi Phuc (bom mau cho userHealth khi dang bi thuong!)
class MyceliumPulseGland : public SporeBioTool {
public:
    MyceliumPulseGland(const std::string& toolId, int initialCharges, int healPerPulse);

    ToolUseReport Use(ToolBattleContext& ctx) override;
    std::string DescribeSpec() const override;

    int HealPerPulse() const;

private:
    int healPerPulse_{20};
};

// COMPOSITION KET HOP POLYMORPHISM:
// DuplioToolBelt KHONG ke thua SporeBioTool, ma SO HUU (Has-A) danh sach da hinh
// std::vector<std::unique_ptr<SporeBioTool>>!
class DuplioToolBelt {
public:
    explicit DuplioToolBelt(int maxSlots);

    bool EquipTool(std::unique_ptr<SporeBioTool> newTool);
    ToolUseReport ActivateSlot(int slotIndex, ToolBattleContext& ctx);

    int MaxSlots() const;
    int EquippedCount() const;
    const SporeBioTool* InspectSlot(int slotIndex) const;

private:
    int maxSlots_{3};
    std::vector<std::unique_ptr<SporeBioTool>> slots_{};
};
```

#### Tệp 4/5: `spore_tools.cpp`
```cpp
#include "spore_tools.h"

#include <algorithm>
#include <utility>

SporeBioTool::SporeBioTool(const std::string& toolId, int initialCharges)
    : toolId_{toolId.empty() ? std::string{"TOOL-Unnamed"} : toolId},
      charges_{(initialCharges < 0) ? 0 : initialCharges} {
}

const std::string& SporeBioTool::ToolId() const {
    return toolId_;
}

int SporeBioTool::RemainingCharges() const {
    return charges_;
}

bool SporeBioTool::HasCharges() const {
    return charges_ > 0;
}

bool SporeBioTool::TryConsumeOneCharge() {
    if (charges_ <= 0) {
        return false;
    }
    --charges_;
    return true;
}

ShadowMistPod::ShadowMistPod(
    const std::string& toolId,
    int initialCharges,
    int heatCooling)
    : SporeBioTool{toolId, initialCharges},
      heatCooling_{(heatCooling < 1) ? 1 : heatCooling} {
}

ToolUseReport ShadowMistPod::Use(ToolBattleContext& ctx) {
    if (!ctx.userHealth.IsAlive() || !HasCharges()) {
        return ToolUseReport{false, ToolId(), 0, 0, 0};
    }

    // Neu den pha dang = 0 san thi khong lang phi lieu suong!
    if (ctx.spotlightHeat <= 0) {
        return ToolUseReport{false, ToolId(), 0, 0, 0};
    }

    TryConsumeOneCharge();
    const int oldHeat{ctx.spotlightHeat};
    ctx.spotlightHeat = std::max(0, ctx.spotlightHeat - heatCooling_);
    const int reduced{oldHeat - ctx.spotlightHeat};
    return ToolUseReport{true, ToolId(), 0, 0, reduced};
}

std::string ShadowMistPod::DescribeSpec() const {
    return "MistPod[" + ToolId() + " | Cool=-" + std::to_string(heatCooling_)
           + " | Charges=" + std::to_string(RemainingCharges()) + "]";
}

int ShadowMistPod::HeatCooling() const {
    return heatCooling_;
}

AcidicSporeSpine::AcidicSporeSpine(
    const std::string& toolId,
    int initialCharges,
    int baseDamage,
    int shieldCorrodeBonus)
    : SporeBioTool{toolId, initialCharges},
      baseDamage_{(baseDamage < 1) ? 1 : baseDamage},
      shieldCorrodeBonus_{(shieldCorrodeBonus < 0) ? 0 : shieldCorrodeBonus} {
}

ToolUseReport AcidicSporeSpine::Use(ToolBattleContext& ctx) {
    if (!ctx.userHealth.IsAlive() || !HasCharges()) {
        return ToolUseReport{false, ToolId(), 0, 0, 0};
    }
    // Kiem tra nhanh khong co muc tieu (nullptr) hoac muc tieu da chet -> KHONG ton charge!
    if (ctx.enemyTarget == nullptr || !ctx.enemyTarget->IsAlive()) {
        return ToolUseReport{false, ToolId(), 0, 0, 0};
    }

    TryConsumeOneCharge();
    const bool enemyHasShield{ctx.enemyTarget->BioShield() > 0};
    const int rawHit{baseDamage_ + (enemyHasShield ? shieldCorrodeBonus_ : 0)};
    const DamageReport dmg{ctx.enemyTarget->ApplyDamage(rawHit)};
    return ToolUseReport{
        true,
        ToolId(),
        0,
        dmg.shieldAbsorbed + dmg.hpLost,
        0};
}

std::string AcidicSporeSpine::DescribeSpec() const {
    return "AcidSpine[" + ToolId() + " | Dmg=" + std::to_string(baseDamage_)
           + "(+" + std::to_string(shieldCorrodeBonus_) + " vs Shield)"
           + " | Charges=" + std::to_string(RemainingCharges()) + "]";
}

int AcidicSporeSpine::BaseDamage() const {
    return baseDamage_;
}

int AcidicSporeSpine::ShieldCorrodeBonus() const {
    return shieldCorrodeBonus_;
}

MyceliumPulseGland::MyceliumPulseGland(
    const std::string& toolId,
    int initialCharges,
    int healPerPulse)
    : SporeBioTool{toolId, initialCharges},
      healPerPulse_{(healPerPulse < 1) ? 1 : healPerPulse} {
}

ToolUseReport MyceliumPulseGland::Use(ToolBattleContext& ctx) {
    if (!ctx.userHealth.IsAlive() || !HasCharges()) {
        return ToolUseReport{false, ToolId(), 0, 0, 0};
    }
    // Neu Duplio dang day mau thi khong bam phi lieu xung nam!
    if (ctx.userHealth.CurrentHp() >= ctx.userHealth.MaxHp()) {
        return ToolUseReport{false, ToolId(), 0, 0, 0};
    }

    TryConsumeOneCharge();
    const int healed{ctx.userHealth.RegenerateOnMycelium(healPerPulse_)};
    return ToolUseReport{true, ToolId(), healed, 0, 0};
}

std::string MyceliumPulseGland::DescribeSpec() const {
    return "PulseGland[" + ToolId() + " | Heal=+" + std::to_string(healPerPulse_)
           + " | Charges=" + std::to_string(RemainingCharges()) + "]";
}

int MyceliumPulseGland::HealPerPulse() const {
    return healPerPulse_;
}

DuplioToolBelt::DuplioToolBelt(int maxSlots)
    : maxSlots_{(maxSlots < 1) ? 1 : maxSlots} {
}

bool DuplioToolBelt::EquipTool(std::unique_ptr<SporeBioTool> newTool) {
    if (newTool == nullptr || EquippedCount() >= maxSlots_) {
        return false;
    }
    slots_.push_back(std::move(newTool));
    return true;
}

ToolUseReport DuplioToolBelt::ActivateSlot(int slotIndex, ToolBattleContext& ctx) {
    if (slotIndex < 0 || slotIndex >= EquippedCount()) {
        return ToolUseReport{false, "INVALID-SLOT", 0, 0, 0};
    }
    // GOI DA HINH DONG NHAT QUA CON TRO LOP CO SO:
    // Tu dong nhay vao ShadowMistPod::Use, AcidicSporeSpine::Use hoac MyceliumPulseGland::Use!
    return slots_[static_cast<std::size_t>(slotIndex)]->Use(ctx);
}

int DuplioToolBelt::MaxSlots() const {
    return maxSlots_;
}

int DuplioToolBelt::EquippedCount() const {
    return static_cast<int>(slots_.size());
}

const SporeBioTool* DuplioToolBelt::InspectSlot(int slotIndex) const {
    if (slotIndex < 0 || slotIndex >= EquippedCount()) {
        return nullptr;
    }
    return slots_[static_cast<std::size_t>(slotIndex)].get();
}
```

#### Tệp 5/5: `polymorphism_test_suite.cpp`
```cpp
#include "bio_health.h"
#include "spore_tools.h"

#include <iostream>
#include <memory>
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
    std::cout << "=== POA31 LAB 02: BO KIEM THU 16 CA KE THUA, VIRTUAL, OVERRIDE & TOOL BELT ===\n";
    TestSummary summary{};

    // CA-01: ShadowMistPod goi qua SporeBioTool& giam spotlightHeat va tru 1 charge (enemy == nullptr van chay!)
    {
        BioHealth user{"DUP-01", 80, 10};
        int heat{3};
        ToolBattleContext ctx{user, nullptr, heat};

        ShadowMistPod mist{"MIST-01", 2, 2};
        SporeBioTool& baseRef{mist};
        const ToolUseReport rep{baseRef.Use(ctx)};
        VerifyCase(
            summary,
            "CA-01",
            "ShadowMistPod::Use qua SporeBioTool& giam Heat 3->1, con 1 charge (enemy==nullptr)",
            rep.activated
                && rep.heatReduced == 2
                && heat == 1
                && baseRef.RemainingCharges() == 1);
    }

    // CA-02: ShadowMistPod khong lang phi charge khi Heat da bang 0
    {
        BioHealth user{"DUP-01", 80, 10};
        int heat{0};
        ToolBattleContext ctx{user, nullptr, heat};

        ShadowMistPod mist{"MIST-01", 2, 2};
        const ToolUseReport rep{mist.Use(ctx)};
        VerifyCase(
            summary,
            "CA-02",
            "ShadowMistPod tu choi kich hoat khi Heat==0, bao toan nguyen 2 charges",
            !rep.activated && mist.RemainingCharges() == 2);
    }

    // CA-03: AcidicSporeSpine cong them sat thuong an mon (+10) khi ke dich dang co BioShield > 0
    {
        BioHealth user{"DUP-01", 80, 0};
        BioHealth armoredEnemy{"INV-Guard", 60, 15};
        int heat{1};
        ToolBattleContext ctx{user, &armoredEnemy, heat};

        std::unique_ptr<SporeBioTool> tool{
            std::make_unique<AcidicSporeSpine>("SPINE-01", 2, 15, 10)};
        const ToolUseReport rep{tool->Use(ctx)}; // 15 + 10 = 25 -> -15 shield, -10 HP (con 50 HP)
        VerifyCase(
            summary,
            "CA-03",
            "AcidicSporeSpine gay 15+10=25 dmg len dich co Shield (Shield->0, HP 60->50)",
            rep.activated
                && rep.enemyDamageDealt == 25
                && armoredEnemy.BioShield() == 0
                && armoredEnemy.CurrentHp() == 50
                && tool->RemainingCharges() == 1);
    }

    // CA-04: AcidicSporeSpine chi gay sat thuong co ban (15) khi dich KHONG con BioShield
    {
        BioHealth user{"DUP-01", 80, 0};
        BioHealth unshieldedEnemy{"INV-Drone", 60, 0};
        int heat{1};
        ToolBattleContext ctx{user, &unshieldedEnemy, heat};

        AcidicSporeSpine spine{"SPINE-01", 2, 15, 10};
        SporeBioTool* basePtr{&spine};
        const ToolUseReport rep{basePtr->Use(ctx)};
        VerifyCase(
            summary,
            "CA-04",
            "AcidicSporeSpine gay dung 15 dmg co ban khi dich khong co Shield (HP 60->45)",
            rep.activated
                && rep.enemyDamageDealt == 15
                && unshieldedEnemy.CurrentHp() == 45);
    }

    // CA-05: AcidicSporeSpine tu choi khi enemyTarget == nullptr hoac da 0 HP -> KHONG mat charge!
    {
        BioHealth user{"DUP-01", 80, 0};
        BioHealth deadEnemy{"INV-Dead", 30, 0};
        deadEnemy.ApplyDamage(30);
        int heat{0};

        AcidicSporeSpine spine{"SPINE-01", 2, 15, 10};
        ToolBattleContext ctxNull{user, nullptr, heat};
        ToolBattleContext ctxDead{user, &deadEnemy, heat};

        const ToolUseReport r1{spine.Use(ctxNull)};
        const ToolUseReport r2{spine.Use(ctxDead)};
        VerifyCase(
            summary,
            "CA-05",
            "AcidicSporeSpine an toan voi nullptr va xac chet, giu nguyen 2 charges",
            !r1.activated && !r2.activated && spine.RemainingCharges() == 2);
    }

    // CA-06: MyceliumPulseGland hoi mau cho userHealth khi bi thuong va tu choi khi da day mau
    {
        BioHealth user{"DUP-01", 80, 0};
        user.ApplyDamage(30); // con 50/80 HP
        int heat{0};
        ToolBattleContext ctx{user, nullptr, heat};

        MyceliumPulseGland gland{"GLAND-01", 2, 20};
        const ToolUseReport r1{gland.Use(ctx)}; // 50 -> 70 HP, con 1 charge
        user.RegenerateOnMycelium(10);          // 70 -> 80/80 HP (day mau)
        const ToolUseReport r2{gland.Use(ctx)}; // day mau -> tu choi, giu nguyen 1 charge!
        VerifyCase(
            summary,
            "CA-06",
            "MyceliumPulseGland hoi +20 HP (50->70) va khong lang phi charge khi da day 80/80",
            r1.activated
                && r1.userHpRestored == 20
                && !r2.activated
                && gland.RemainingCharges() == 1);
    }

    // CA-07: Moi cong cu deu tu choi kich hoat khi het sach charges (0 charges)
    {
        BioHealth user{"DUP-01", 80, 0};
        user.ApplyDamage(40);
        int heat{2};
        ToolBattleContext ctx{user, nullptr, heat};

        MyceliumPulseGland gland{"GLAND-Empty", 1, 15};
        const ToolUseReport firstUse{gland.Use(ctx)};
        const ToolUseReport emptyUse{gland.Use(ctx)};
        VerifyCase(
            summary,
            "CA-07",
            "Khi charges ve 0, lan bam tiep theo tu choi va khong hoi mau lau",
            firstUse.activated
                && !emptyUse.activated
                && gland.RemainingCharges() == 0
                && user.CurrentHp() == 55);
    }

    // CA-08: Moi cong cu deu tu choi kich hoat neu ban than Duplio da tu tran (0 HP)
    {
        BioHealth deadUser{"DUP-Fallen", 40, 0};
        deadUser.ApplyDamage(40);
        BioHealth enemy{"INV-01", 50, 0};
        int heat{3};
        ToolBattleContext ctx{deadUser, &enemy, heat};

        ShadowMistPod mist{"MIST", 2, 2};
        AcidicSporeSpine spine{"SPINE", 2, 15, 5};
        VerifyCase(
            summary,
            "CA-08",
            "Duplio 0 HP khong the kich hoat bat ky cong cu nao",
            !mist.Use(ctx).activated
                && !spine.Use(ctx).activated
                && heat == 3
                && enemy.CurrentHp() == 50);
    }

    // CA-09 -> CA-12: DuplioToolBelt ghep Composition (vector<unique_ptr<Base>>) + Da hinh 3 cong cu!
    {
        DuplioToolBelt belt{3};
        const bool eq0{belt.EquipTool(std::make_unique<ShadowMistPod>("MIST-A", 2, 2))};
        const bool eq1{belt.EquipTool(std::make_unique<AcidicSporeSpine>("SPINE-B", 2, 18, 12))};
        const bool eq2{belt.EquipTool(std::make_unique<MyceliumPulseGland>("GLAND-C", 2, 22))};
        const bool eqNull{belt.EquipTool(nullptr)};
        const bool eqOver{belt.EquipTool(std::make_unique<ShadowMistPod>("MIST-Extra", 1, 1))};

        VerifyCase(
            summary,
            "CA-09",
            "DuplioToolBelt nhan dung 3 cong cu khac loai, chan nullptr va chan vuot maxSlots=3",
            eq0 && eq1 && eq2 && !eqNull && !eqOver && belt.EquippedCount() == 3);

        // Kiem tra DescribeSpec() da hinh qua con tro const SporeBioTool*
        const std::string s0{belt.InspectSlot(0)->DescribeSpec()};
        const std::string s1{belt.InspectSlot(1)->DescribeSpec()};
        const std::string s2{belt.InspectSlot(2)->DescribeSpec()};
        VerifyCase(
            summary,
            "CA-10",
            "InspectSlot(0..2)->DescribeSpec() goi dung 3 ham override khac nhau",
            s0.find("MistPod") == 0
                && s1.find("AcidSpine") == 0
                && s2.find("PulseGland") == 0);

        // Chay 1 luot chien dau lien hoan qua cung 1 ham belt.ActivateSlot(i, ctx)!
        BioHealth scout{"DUP-Hero", 80, 0};
        scout.ApplyDamage(35); // 45/80 HP
        BioHealth sentry{"INV-Sentry", 60, 10};
        int heat{3};
        ToolBattleContext ctx{scout, &sentry, heat};

        const ToolUseReport u0{belt.ActivateSlot(0, ctx)}; // Mist: Heat 3 -> 1
        const ToolUseReport u1{belt.ActivateSlot(1, ctx)}; // Spine: 18+12=30 -> Sentry -10 Sh, -20 HP (40 HP)
        const ToolUseReport u2{belt.ActivateSlot(2, ctx)}; // Gland: Scout 45+22 = 67 HP

        VerifyCase(
            summary,
            "CA-11",
            "ActivateSlot(0, 1, 2) thuc thi dung 3 hieu ung: Heat=1, Sentry=40 HP, Scout=67 HP",
            u0.activated && u1.activated && u2.activated
                && heat == 1
                && sentry.CurrentHp() == 40
                && sentry.BioShield() == 0
                && scout.CurrentHp() == 67);

        // Kiem bien ActivateSlot va InspectSlot ngoai mien [-1, 3]
        const ToolUseReport badNeg{belt.ActivateSlot(-1, ctx)};
        const ToolUseReport badHigh{belt.ActivateSlot(3, ctx)};
        VerifyCase(
            summary,
            "CA-12",
            "Kiem bien khe cong cu: ActivateSlot(-1), ActivateSlot(3) va InspectSlot(9) an toan",
            !badNeg.activated
                && !badHigh.activated
                && belt.InspectSlot(-1) == nullptr
                && belt.InspectSlot(9) == nullptr);
    }

    // CA-13 -> CA-16: Kiem chung Virtual Destructor giai phong tron ven tai nguyen lop con tren Heap!
    {
        class TrackedCustomTool : public SporeBioTool {
        public:
            TrackedCustomTool(const std::string& id, int& destroyCounter)
                : SporeBioTool{id, 1},
                  longFormulaPayload_{"BioFormula-Long-String-Allocated-On-Heap-12345"},
                  destroyCounter_{destroyCounter} {
            }

            ~TrackedCustomTool() override {
                ++destroyCounter_;
            }

            ToolUseReport Use(ToolBattleContext& ctx) override {
                if (!ctx.userHealth.IsAlive() || !TryConsumeOneCharge()) {
                    return ToolUseReport{false, ToolId(), 0, 0, 0};
                }
                return ToolUseReport{true, ToolId(), 0, 0, 0};
            }

            std::string DescribeSpec() const override {
                return longFormulaPayload_;
            }

        private:
            std::string longFormulaPayload_{};
            int& destroyCounter_;
        };

        int derivedDestroyedCount{0};
        {
            std::unique_ptr<SporeBioTool> polyPtr{
                std::make_unique<TrackedCustomTool>("CUSTOM-1", derivedDestroyedCount)};
            VerifyCase(
                summary,
                "CA-13",
                "Truoc khi unique_ptr<SporeBioTool> roi scope: derivedDestroyedCount == 0",
                derivedDestroyedCount == 0 && !polyPtr->DescribeSpec().empty());
        } // ~unique_ptr<SporeBioTool> goi delete qua SporeBioTool* -> virtual dtor goi ~TrackedCustomTool!

        VerifyCase(
            summary,
            "CA-14",
            "Huy qua unique_ptr<SporeBioTool> goi dung ~TrackedCustomTool (count == 1, 0 leak)",
            derivedDestroyedCount == 1);

        {
            DuplioToolBelt belt{4};
            belt.EquipTool(std::make_unique<TrackedCustomTool>("CUSTOM-2", derivedDestroyedCount));
            belt.EquipTool(std::make_unique<TrackedCustomTool>("CUSTOM-3", derivedDestroyedCount));
            BioHealth user{"DUP", 50, 0};
            int heat{0};
            ToolBattleContext ctx{user, nullptr, heat};
            const ToolUseReport rFirst{belt.ActivateSlot(0, ctx)};
            const ToolUseReport rSecondEmpty{belt.ActivateSlot(0, ctx)};
            VerifyCase(
                summary,
                "CA-15",
                "Cong cu tuy chinh moi (TrackedCustomTool) tich hop muot vao DuplioToolBelt ma khong sua Belt",
                rFirst.activated && !rSecondEmpty.activated);
        } // ~DuplioToolBelt() huy vector<unique_ptr<SporeBioTool>> -> huy them 2 TrackedCustomTool!

        VerifyCase(
            summary,
            "CA-16",
            "DuplioToolBelt roi scope goi du destructor cua ca 2 cong cu con (count == 3)",
            derivedDestroyedCount == 3);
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
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g bio_health.cpp spore_tools.cpp polymorphism_test_suite.cpp -o lab2_dbg

# 2. Release (-O2 -DNDEBUG):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 -DNDEBUG bio_health.cpp spore_tools.cpp polymorphism_test_suite.cpp -o lab2_rel

# 3. AddressSanitizer + LeakSanitizer + UBSan:
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -fsanitize=address,undefined -D_GLIBCXX_ASSERTIONS -g \
    bio_health.cpp spore_tools.cpp polymorphism_test_suite.cpp -o lab2_san
ASAN_OPTIONS=detect_leaks=1 ./lab2_san
```

Kết quả chạy thực tế trên GCC 13.3 (cả 3 bản Debug, Release và Sanitizer đều đạt **`16/16 PASS`**, `0` byte rò rỉ):

```text
=== POA31 LAB 02: BO KIEM THU 16 CA KE THUA, VIRTUAL, OVERRIDE & TOOL BELT ===
  [PASS] CA-01: ShadowMistPod::Use qua SporeBioTool& giam Heat 3->1, con 1 charge (enemy==nullptr)
  [PASS] CA-02: ShadowMistPod tu choi kich hoat khi Heat==0, bao toan nguyen 2 charges
  [PASS] CA-03: AcidicSporeSpine gay 15+10=25 dmg len dich co Shield (Shield->0, HP 60->50)
  [PASS] CA-04: AcidicSporeSpine gay dung 15 dmg co ban khi dich khong co Shield (HP 60->45)
  [PASS] CA-05: AcidicSporeSpine an toan voi nullptr va xac chet, giu nguyen 2 charges
  [PASS] CA-06: MyceliumPulseGland hoi +20 HP (50->70) va khong lang phi charge khi da day 80/80
  [PASS] CA-07: Khi charges ve 0, lan bam tiep theo tu choi va khong hoi mau lau
  [PASS] CA-08: Duplio 0 HP khong the kich hoat bat ky cong cu nao
  [PASS] CA-09: DuplioToolBelt nhan dung 3 cong cu khac loai, chan nullptr va chan vuot maxSlots=3
  [PASS] CA-10: InspectSlot(0..2)->DescribeSpec() goi dung 3 ham override khac nhau
  [PASS] CA-11: ActivateSlot(0, 1, 2) thuc thi dung 3 hieu ung: Heat=1, Sentry=40 HP, Scout=67 HP
  [PASS] CA-12: Kiem bien khe cong cu: ActivateSlot(-1), ActivateSlot(3) va InspectSlot(9) an toan
  [PASS] CA-13: Truoc khi unique_ptr<SporeBioTool> roi scope: derivedDestroyedCount == 0
  [PASS] CA-14: Huy qua unique_ptr<SporeBioTool> goi dung ~TrackedCustomTool (count == 1, 0 leak)
  [PASS] CA-15: Cong cu tuy chinh moi (TrackedCustomTool) tich hop muot vao DuplioToolBelt ma khong sua Belt
  [PASS] CA-16: DuplioToolBelt roi scope goi du destructor cua ca 2 cong cu con (count == 3)
----------------------------------------------------------------------
KET QUA: 16/16 PASS
```

---

# CHẶNG 6 — PHẦN VI & VII. PHỐI HỢP AI, 8 BÀI TẬP THỰC CHIẾN & CHECKLIST

### 21. Quy Trình Phối Hợp AI Ở Bài 031: Đọc Đường Gọi Thực Tế & Tự Tay Thêm Một `override` Nhỏ

Theo đúng yêu cầu thực hành của đề cương: *"AI cung cấp hai công cụ cùng hàm `Use`. Anh đọc đường gọi thực tế và thêm hoặc sửa một `override` nhỏ."*

1. **Bước 1 — Giao AI dựng khung giao diện tối giản (2 tầng phẳng, không lồng nhiều tầng!):**
   > *"Trong C++20 chuẩn, hãy viết 1 lớp cơ sở trừu tượng `InvaderHazardTrap` có `virtual ~InvaderHazardTrap() = default;`, khóa sao chép `= delete`, và hàm thuần ảo `virtual int TriggerOnScout(BioHealth& scout) = 0;`, kèm 2 lớp con cụ thể cài đặt `override`. Không dùng quá 2 tầng kế thừa."*
2. **Bước 2 — Anh tự đọc đường gọi bằng Quy trình 4 bước (Mục 12):**
   - Với mỗi lời gọi `trap->TriggerOnScout(scout)`, xác định rõ kiểu con trỏ trên giấy là gì, đối tượng thật trên Heap tạo bởi `make_unique` nào, và hàm `override` nào thực sự chạy.
3. **Bước 3 — Tự tay viết thêm lớp con thứ 3 (hoặc sửa một luật `override` nhỏ):**
   - Không sửa một chữ nào của lớp cơ sở hay vòng lặp chạy danh sách bẫy! Chỉ tự viết thêm `class SporeSlowTrap : public InvaderHazardTrap` có từ khóa `override` rồi đẩy vào `std::vector<std::unique_ptr<InvaderHazardTrap>>` để cảm nhận tận tay sự mở rộng mượt mà của đa hình.

**Checklist 6 điểm soi code Kế thừa & Đa hình do AI viết:**
- [ ] Lớp cơ sở có hàm `virtual` đã khai báo **`virtual ~Base() = default;`** ở `public` chưa?
- [ ] Mọi hàm ghi đè ở lớp con đã gắn từ khóa **`override`** đầy đủ chưa?
- [ ] Có hàm nào vô tình nhận đối tượng lớp cơ sở **theo giá trị** (`void Fn(Base b)`) hoặc lưu `std::vector<Base>` gây **Object Slicing** không? (Tốt nhất đã khóa `Base(const Base&) = delete;` chưa?)
- [ ] Các biến dữ liệu thành viên của lớp cơ sở có giữ ở **`private`** (thay vì thả nổi toàn bộ ở `protected`) không?
- [ ] Cây kế thừa có bị AI vẽ sâu quá `2–3` tầng không cần thiết không?
- [ ] Quan hệ đó có thực sự là *"Là một biến thể cùng giao diện"* (*Is-A*), hay chỉ là ghép tính năng lẽ ra phải dùng **Composition** (Bài 027)?

---

### 22. Hệ Thống 8 Bài Tập Thực Chiến

#### Bài A — Đọc Đường Gọi Thực Tế & Bắt Lỗi Slicing Bằng Mắt

Áp dụng Quy trình 4 bước (Mục 12), dự đoán chính xác 3 dòng in ra của chương trình sau:

```cpp
class BaseSensor {
public:
    virtual ~BaseSensor() = default;
    std::string Kind() const { return "BaseKind"; }           // KHÔNG virtual
    virtual std::string Ping() const { return "BasePing"; }   // CÓ virtual
};

class EchoSensor : public BaseSensor {
public:
    std::string Kind() const { return "EchoKind"; }
    std::string Ping() const override { return "EchoPing"; }
};

class SilentSensor : public BaseSensor {
public:
    std::string Kind() const { return "SilentKind"; }
    // Không viết lại Ping()!
};

std::string CheckByValue(BaseSensor s)       { return s.Kind() + "/" + s.Ping(); }
std::string CheckByRef(const BaseSensor& s)  { return s.Kind() + "/" + s.Ping(); }

int main() {
    EchoSensor echo{};
    SilentSensor silent{};
    std::cout << "1: " << CheckByRef(echo) << "\n";
    std::cout << "2: " << CheckByRef(silent) << "\n";
    std::cout << "3: " << CheckByValue(echo) << "\n";
}
```

<details>
<summary>✅ Đáp án Bài A (đã chạy thật đối chiếu)</summary>

```text
1: BaseKind/EchoPing
2: BaseKind/BasePing
3: BaseKind/BasePing
```

- **Dòng 1 (`CheckByRef(echo)`):** Truyền qua `const BaseSensor&` (không cắt cụt!). `Kind()` không `virtual` → `"BaseKind"`; `Ping()` có `virtual` và `EchoSensor` có `override` → `"EchoPing"`.
- **Dòng 2 (`CheckByRef(silent)`):** Truyền qua `const BaseSensor&`. `Kind()` không `virtual` → `"BaseKind"`; `Ping()` có `virtual` nhưng `SilentSensor` không ghi đè nên rơi về bản kế thừa của cha → `"BasePing"`.
- **Dòng 3 (`CheckByValue(echo)`):** Tham số `BaseSensor s` nhận **theo giá trị** → **Object Slicing** gọt mất phần `EchoSensor`, biến `s` thành một `BaseSensor` thuần túy → cả hai đều chạy hàm của cha: `"BaseKind/BasePing"`!
</details>

---

#### Bài B — Chẩn Đoán 4 Lỗi Biên Dịch Khi Viết `virtual` / `override`

Mỗi đoạn code dưới đây không biên dịch được trên GCC 13.3. Hãy giải thích vì sao và nêu cách sửa:

```cpp
// (1) Dùng SporeBioTool của Lab 02:
SporeBioTool genericTool{"GENERIC", 3};

// (2)
class FlarePod : public SporeBioTool {
public:
    FlarePod() : SporeBioTool{"FLARE", 2} {}
    ToolUseReport Use(ToolBattleContext ctx) override; // Chú ý kiểu tham số ctx!
    std::string DescribeSpec() const override;
};

// (3)
class DecoyPod : public SporeBioTool {
public:
    DecoyPod() : SporeBioTool{"DECOY", 1} {}
    ToolUseReport Use(ToolBattleContext& ctx) override {
        (void)ctx;
        return ToolUseReport{};
    }
    // Chưa viết hàm nào khác!
};
auto pod{std::make_unique<DecoyPod>()};

// (4)
class BadTool : public SporeBioTool {
public:
    BadTool() : SporeBioTool{"BAD", 1} {
        charges_ = 99; // Muốn sửa biến charges_ của SporeBioTool!
    }
    // ...
};
```

<details>
<summary>✅ Đáp án Bài B</summary>

1. **Khởi tạo trực tiếp lớp trừu tượng:** `SporeBioTool` có hàm thuần ảo `= 0` → `cannot declare variable 'genericTool' to be of abstract type`. **Sửa:** khởi tạo một lớp con cụ thể (như `ShadowMistPod`) trực tiếp hoặc qua `std::unique_ptr<SporeBioTool>`.
2. **Lệch chữ ký bị `override` chặn:** Ở `SporeBioTool`, tham số là tham chiếu `ToolBattleContext& ctx`, còn ở `FlarePod` viết thiếu dấu `&` (`ToolBattleContext ctx`) → `marked 'override', but does not override`. **Sửa:** thêm dấu `&` thành `ToolBattleContext& ctx`.
3. **Lớp con chưa cài đủ mọi hàm `= 0`:** `DecoyPod` quên chưa cài `std::string DescribeSpec() const override;` nên bản thân `DecoyPod` vẫn là lớp trừu tượng! **Sửa:** bổ sung `DescribeSpec() const override`.
4. **Chạm vào biến `private` của lớp cha:** `charges_` là `private` của `SporeBioTool` nên lớp con không sửa trực tiếp được. **Sửa:** truyền số liều `99` đàng hoàng qua danh sách khởi tạo `: SporeBioTool{"BAD", 99}`!
</details>

---

#### Bài C — Chọn Đúng Kiến Trúc: Composition Hay Kế Thừa?

Với 4 yêu cầu thiết kế sau trong *Prototype of Devourer*, hãy quyết định chọn **Composition (Bài 027)** hay **Kế thừa đa hình (Bài 031)** và giải thích ngắn gọn:
1. Tháp canh `InvaderTurret` cần có một bộ máu `BioHealth` để có thể bị phá hủy.
2. Hệ thống nhiệm vụ đêm có 3 loại mục tiêu hoàn thành khác nhau (`CollectShardsObjective`, `SurviveTurnsObjective`, `DestroyTurretObjective`), màn chơi cần duyệt danh sách kiểm tra chung `objective->IsCompleted(state)`.
3. Chiến binh `Duplio` cần mang theo cả một kho hàng `CargoPod` lẫn một đai công cụ `DuplioToolBelt`.
4. Môi trường bản đồ có nhiều loại ô địa hình nguy hiểm (`AcidPoolTile`, `SearchlightZoneTile`, `MyceliumSafeTile`) cùng phản ứng qua giao diện `tile->OnDuplioStep(duplio)`.

<details>
<summary>✅ Đáp án Bài C</summary>

1. **Composition (`BioHealth health_;`):** Tháp canh *có một* bộ máu (Has-A), không ai gọi tháp canh *"là một bộ máu"* cả.
2. **Kế thừa đa hình (`: public MissionObjective`):** Ba biến thể cùng thực thi một hợp đồng giao diện `virtual bool IsCompleted(...) const = 0;` được duyệt đồng nhất qua `std::vector<std::unique_ptr<MissionObjective>>`.
3. **Composition (`CargoPod cargo_; DuplioToolBelt belt_;`):** Ghép hai thành phần chức năng độc lập vào cơ thể `Duplio`.
4. **Kế thừa đa hình (`: public MapHazardTile`):** Nhiều chủng loại ô địa hình cùng chung giao diện hành vi `virtual void OnDuplioStep(...) = 0;`.
</details>

---

#### Bài D — AI Code Review: Bắt 3 Lỗi Chí Mạng Trong Cây Kế Thừa Kẻ Địch Do AI Sinh

AI viết đoạn code quản lý đợt tấn công của `Invader` như sau. Hãy bắt đủ **3 lỗi nghiêm trọng**:

```cpp
class EnemyBase {
public:
    ~EnemyBase() = default;
    virtual int AttackDamage() const { return 5; }
};

class BossInvader : public EnemyBase {
public:
    BossInvader() : bossTitle_{"Devourer-Hunter-Prime-Long-Heap-Title"} {}
    int AttackDamage() { return 40; } // Chú ý kỹ dòng này!
private:
    std::string bossTitle_;
};

int ComputeWaveDamage(std::vector<EnemyBase> wave) {
    int total{0};
    for (const auto& e : wave) { total += e.AttackDamage(); }
    return total;
}
```

<details>
<summary>✅ Đáp án Bài D</summary>

1. **Thiếu `virtual` ở destructor `~EnemyBase()`:** Nếu sau này lưu qua `unique_ptr<EnemyBase>`, khi hủy sẽ bỏ qua `~BossInvader()` làm rò rỉ chuỗi dài `bossTitle_` trên Heap và nổ `new-delete-type-mismatch`! **Sửa:** `virtual ~EnemyBase() = default;`.
2. **Quên chữ `const` và không có `override` ở `BossInvader::AttackDamage()`:** Ở `EnemyBase` là `AttackDamage() const`, còn ở `BossInvader` thiếu `const`! Vì không gắn `override`, trình biên dịch không báo lỗi mà tạo hàm mới → gọi qua `const EnemyBase&` luôn trả về **`5`** thay vì **`40`**! **Sửa:** `int AttackDamage() const override { return 40; }`.
3. **Object Slicing kép ở `std::vector<EnemyBase> wave` (lại còn truyền vector theo giá trị!):** Nhét `BossInvader` vào `std::vector<EnemyBase>` gọt cụt sạch phần `BossInvader` ngay từ lúc `push_back`! **Sửa:** dùng `const std::vector<std::unique_ptr<EnemyBase>>& wave` và gọi `e->AttackDamage()`.
</details>

---

#### Bài E — Tự Tay Viết Thêm Một `override` Mới: Xúc Tu Hút Sinh Lực `LeechTendrilTool`

Thực hành trực tiếp trên project Lab 02 mà **không sửa một dòng nào của `spore_tools.h`/`.cpp`**: hãy viết công cụ sinh học thứ tư **`class LeechTendrilTool : public SporeBioTool`**:
- Constructor nhận `(const std::string& id, int charges, int drainDamage)` (kẹp `drainDamage_ >= 1`).
- `ToolUseReport Use(ToolBattleContext& ctx) override`:
  - Kiểm tra `ctx.userHealth.IsAlive()`, `HasCharges()`, và `ctx.enemyTarget != nullptr && ctx.enemyTarget->IsAlive()` (nếu thiếu điều nào thì trả báo cáo `activated = false`, không tốn charge!).
  - Tiêu `1` charge (`TryConsumeOneCharge()`), gây `drainDamage_` sát thương lên `*ctx.enemyTarget`.
  - **Đặc trưng hút máu:** Chỉ phần máu thực sự rút được từ thịt kẻ địch (**`dmg.hpLost`**, không tính phần bị giáp `shieldAbsorbed` chặn!) được chuyển hóa thành máu hồi phục cho `ctx.userHealth.RegenerateOnMycelium(dmg.hpLost)`!
- Cài `DescribeSpec() const override`. Dự đoán kết quả khi `user` (`50/80 HP`) dùng `LeechTendrilTool{"LEECH-01", 2, 18}` lên `enemy` (`60/60 HP`, `5/5 Shield`).

<details>
<summary>✅ Đáp án Bài E (đã biên dịch và chạy thật sạch dưới ASan)</summary>

```cpp
class LeechTendrilTool : public SporeBioTool {
public:
    LeechTendrilTool(const std::string& id, int charges, int drainDamage)
        : SporeBioTool{id, charges},
          drainDamage_{(drainDamage < 1) ? 1 : drainDamage} {
    }

    ToolUseReport Use(ToolBattleContext& ctx) override {
        if (!ctx.userHealth.IsAlive() || !HasCharges()) {
            return ToolUseReport{false, ToolId(), 0, 0, 0};
        }
        if (ctx.enemyTarget == nullptr || !ctx.enemyTarget->IsAlive()) {
            return ToolUseReport{false, ToolId(), 0, 0, 0};
        }

        TryConsumeOneCharge();
        const DamageReport dmg{ctx.enemyTarget->ApplyDamage(drainDamage_)};
        const int healed{
            (dmg.hpLost > 0) ? ctx.userHealth.RegenerateOnMycelium(dmg.hpLost) : 0};
        return ToolUseReport{
            true,
            ToolId(),
            healed,
            dmg.shieldAbsorbed + dmg.hpLost,
            0};
    }

    std::string DescribeSpec() const override {
        return "LeechTendril[" + ToolId() + " | Drain=" + std::to_string(drainDamage_)
               + " | Charges=" + std::to_string(RemainingCharges()) + "]";
    }

private:
    int drainDamage_{16};
};
```

Kết quả chạy thật:
```text
dealt=18 healed=13 userHp=63 enemyHp=47
```
(`18` sát thương bị `5` Shield của kẻ địch chặn mất `5`, còn `13` trừ thẳng vào máu kẻ địch `60 → 47 HP`; `13` điểm máu thịt đó hồi cho `Duplio` từ `50 → 63 HP`!)
</details>

---

#### Bài F — Sửa Một `override` Có Sẵn: Nâng Cấp `ShadowMistPod` Hồi Nhẹ Màng Bào Tử Khi Phun Sương

Trong `ShadowMistPod::Use` của Lab 02, giả sử thiết kế game điều chỉnh nhẹ: mỗi lần phun sương thành công (tức là giảm được `spotlightHeat`), màn sương ẩm còn giúp `ctx.userHealth` hồi nhẹ thêm **`+5 HP`** (`RegenerateOnMycelium(5)`), và ghi nhận con số thực hồi đó vào trường `userHpRestored` của `ToolUseReport`.
1. Anh cần sửa **những tệp nào** và **mấy dòng code**?
2. `DuplioToolBelt` hay `AcidicSporeSpine` có phải sửa dòng nào không?

<details>
<summary>✅ Đáp án Bài F</summary>

1. Chỉ mở duy nhất **`spore_tools.cpp`**, ngay cuối hàm `ShadowMistPod::Use(ToolBattleContext& ctx)`, sửa 2 dòng:
   ```cpp
   const int healed{ctx.userHealth.RegenerateOnMycelium(5)};
   return ToolUseReport{true, ToolId(), healed, 0, reduced};
   ```
2. `DuplioToolBelt`, `AcidicSporeSpine`, `MyceliumPulseGland`, và thậm chí cả tệp header `spore_tools.h` **không phải sửa một ký tự nào**! Đó chính là tính cô lập tuyệt đẹp khi mỗi biến thể hành vi nằm gọn trong `override` riêng của nó.
</details>

---

#### Bài G — Truy Vết Thứ Tự Sinh & Hủy Của Lớp Con Có Thành Viên Đối Tượng

Kết hợp Bài 026 + 027 + 031: Giả sử `class BossTurret : public InvaderUnit` có thêm một biến thành viên `BioHealth shieldCore_;` ở phần `private` của `BossTurret`.
1. Khi một đối tượng `BossTurret` ra đời, nêu đúng thứ tự chạy constructor của 3 phần: `InvaderUnit` (lớp cha), `shieldCore_` (thành viên của lớp con), và thân constructor `BossTurret`.
2. Khi `BossTurret` bị hủy qua `std::unique_ptr<InvaderUnit>`, nêu đúng thứ tự chạy destructor của 3 phần đó!

<details>
<summary>✅ Đáp án Bài G</summary>

1. **Lúc sinh (Móng Cha → Thành viên của Con → Thân Con):**
   `[1] Constructor InvaderUnit` → `[2] Constructor BioHealth (shieldCore_)` → `[3] Thân constructor BossTurret`.
2. **Lúc hủy qua `unique_ptr<InvaderUnit>` (nhờ `virtual ~InvaderUnit()`, chạy ngược hoàn toàn):**
   `[1] Thân destructor ~BossTurret` → `[2] Destructor ~BioHealth (shieldCore_)` → `[3] Destructor ~InvaderUnit`!
</details>

---

#### Bài H — Visual Studio 2022 Debugger: Tận Mắt Nhìn Thấy Con Trỏ Ẩn `__vfptr` Và Bảng `vtable`!

Đây là trải nghiệm "mở mắt" tuyệt vời nhất khi học Bài 031 trên **Visual Studio 2022**:
1. Mở Lab 01 trên Visual Studio 2022, đặt **Breakpoint (`F9`)** tại dòng `for (const auto& unit : patrolWave)` ở Cảnh 4 rồi bấm **`F5`**.
2. Trong cửa sổ **Locals**, mở mảng `▸ patrolWave`:
   - Mở phần tử `[0]` (`SpotlightDrone`) và phần tử `[1]` (`ThermalFlamer`).
   - Mở tiếp mục lớp cơ sở `▸ InvaderUnit` nằm ở ngay đầu mỗi phần tử: anh sẽ thấy Visual Studio hiện ra một dòng đặc biệt mang tên **`▸ __vfptr`**!
3. Bấm mở mũi tên `▸ __vfptr` của phần tử `[0]` và phần tử `[1]`:
   - Ở phần tử `[0]`, bảng hàm ảo ghi rõ: `[0]: SpotlightDrone::'scalar deleting destructor'`, **`[1]: SpotlightDrone::ExecuteTurnAction`**!
   - Ở phần tử `[1]`, bảng hàm ảo ghi rõ: `[0]: ThermalFlamer::'scalar deleting destructor'`, **`[1]: ThermalFlamer::ExecuteTurnAction`**!
4. Bấm **`F11` (Step Into)** ngay tại dòng `unit->ExecuteTurnAction()`: xem Debugger nhảy thẳng một phát từ con trỏ `InvaderUnit*` vào tận thân hàm `SpotlightDrone::ExecuteTurnAction` ở lượt 1, và nhảy thẳng vào `ThermalFlamer::ExecuteTurnAction` ở lượt 2!

<details>
<summary>✅ Thu hoạch từ Bài H</summary>

Khi tận mắt nhìn thấy mục `__vfptr` với `[0]` là destructor và `[1]` là hàm `ExecuteTurnAction` nằm ngay trong cửa sổ Locals của Visual Studio, khái niệm `vptr` / `vtable` không còn là lý thuyết trên sách nữa — anh đã thực sự nhìn thấy bánh răng kim loại bên trong cỗ máy đa hình của C++!
</details>

---

### 📋 Checklist Tự Kiểm Trước Khi Bước Sang Bài 032 (`Thành tựu 4: Component và lần theo lỗi`)

Đề cương chốt hoàn thành Bài 031 khi anh **giải thích được hàm nào chạy khi gọi qua lớp cơ sở, và nhận ra một bản sao làm mất phần lớp con**. Hãy tự điểm danh:

- [ ] **Bố cục Cha–Con & Thứ tự Ctor/Dtor:** Hiểu phần lõi lớp cơ sở nằm ngay đầu đối tượng lớp con; lúc sinh chạy Cha → Con, lúc hủy chạy Con → Cha.
- [ ] **Giải thích đường gọi (`virtual` vs không `virtual`):** Nhìn một lời gọi qua `Base*` / `Base&` / `unique_ptr<Base>`, dùng Quy trình 4 bước chỉ đúng ngay hàm nào chạy nhờ cơ chế `vptr` → `vtable`.
- [ ] **Bộ ba an toàn `virtual` · `override` · `virtual ~Base() = default;`:** Không bao giờ quên `virtual destructor` trên lớp cơ sở đa hình, và luôn gắn `override` ở mọi hàm ghi đè của lớp con.
- [ ] **Nhận diện & chặn đứng Object Slicing:** Nhận ra ngay mọi chỗ truyền/lưu lớp cơ sở theo giá trị (`void Fn(Base b)`, `std::vector<Base>`) sẽ chặt đứt phần lớp con; biết dùng `const Base&`, `Base*`, `std::unique_ptr<Base>` và khóa `= delete` trên lớp cơ sở.
- [ ] **Chọn Composition thay vì lạm dụng Kế thừa:** Chỉ dùng kế thừa khi có nhiều biến thể *Is-A* cùng chung giao diện hàm `virtual`; nếu chỉ cần ghép máu, kho, đai công cụ thì dùng **Composition**!

> 🚀 **Điểm nối sang Bài 032 (`Thành tựu 4: Component và lần theo lỗi` — Đỉnh núi khép lại Phần 04!):**
> Xin chúc mừng anh đã chinh phục trọn vẹn toàn bộ nền tảng lý thuyết gai góc nhất của **Phần 04 — Đối tượng và tài nguyên an toàn** (`class` bảo vệ bất biến · Constructor/Destructor/Lifetime · Composition · Pointer/`nullptr` · Ownership/Dangling/Sanitizer · RAII/`unique_ptr` · Đa hình `virtual`/`override`)!
> Ngay bài kế tiếp — **Bài 032 (Thành tựu 4)** — chúng ta sẽ hội tụ tất cả sức mạnh đó để đóng gói một hệ thống **Component sinh mệnh & khiên bảo vệ hoàn chỉnh có thể tái sử dụng**, đi kèm sơ đồ Ownership chuẩn mực và một phòng thí nghiệm pháp y đặc biệt: **giải phẫu, truy vết và chữa trị tận gốc 3 mẫu lỗi kinh điển của dự án C++ thực tế (lỗi Compile/Link đa file, lỗi Logic bất biến, và lỗi Lifetime vùng nhớ)**!
