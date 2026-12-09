# PATH OF AWAKENING — BÀI 036: ĐỊNH DANH VÀ TRA CỨU DỮ LIỆU
**Định Danh Ổn Định (*Stable ID*) So Với Vị Trí Tạm Trong `std::vector` (*Transient Index*) · Đọc Hiểu `std::find` & `std::find_if` Với Vạch Đích `.end()` · Bản Chất Bảng Băm `std::unordered_map<Key, Value>` (`O(1)`) · Bốn Thao Tác Chuẩn C++20 (`try_emplace`, `contains`, `find`, `erase`) · Vạch Trần Cái Bẫy `map[unknownId]` Tự Động Đẻ Dữ Liệu Rác · Kiến Trúc Tách Bảng Lưu Trữ Gốc Khỏi Thứ Tự Hiển Thị UI (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Phần 05 — Đọc code hiện đại và hoàn tất lập trình nền (*Nền dùng được — Bài thứ 4/8 của chặng hoàn thiện C++ nền tảng trước khi sang Unreal Engine 5 ở Bài 041*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:**
  - **Bài 017 & 029:** `std::vector<T>`, chỉ số phần tử và hiện tượng dời chỗ/mất hiệu lực địa chỉ.
  - **Bài 019 & 020:** `struct` gom dữ liệu thực thể và `enum class` phân loại trạng thái/cấp hiếm.
  - **Bài 034 & 035:** Đọc khuôn kiểu `<K, V>`, `iterator`, `auto`, và Lambda truyền vào thuật toán STL.
- **Mức độ mục tiêu của Bài 036 (`Nền dùng được`):** Xây dựng thói quen thiết kế dữ liệu bền vững ngay từ gốc: không bao giờ dùng số thứ tự dòng hiển thị tạm thời làm định danh lâu dài; làm chủ **`std::unordered_map`** ở mức thêm, tìm, xóa và kiểm tra không tồn tại an toàn 100%; đọc hiểu `std::find` / `std::find_if` khi tra cứu trên danh sách tuyến tính; và xử lý triệt để mọi trường hợp gặp **ID lạ**.
- **Đích cần đạt của Bài 036:**
  1. Giải thích được vì sao lưu vị trí tạm `index` của phần tử trong `std::vector` làm ID lâu dài sẽ gây lỗi trỏ nhầm ngay khi danh sách sắp xếp lại hoặc xóa phần tử đứng trước.
  2. Nắm vững cơ chế bảng băm `std::unordered_map<Key, Value>`, thực hiện chuẩn xác các thao tác thêm không đè (`try_emplace`), kiểm tra tồn tại (`contains`), tra cứu 1 lần băm trả con trỏ (`find`), và xóa (`erase`).
  3. **Tuyệt đối không để thao tác với ID lạ vô tình tạo ra dữ liệu sai** (nắm thấu tội ác tự chèn phần tử rỗng của toán tử `map[unknownId]` và lỗi nổ ngoại lệ của `map.at(unknownId)`).
  4. Thiết kế được danh mục vật phẩm tách rời **lưu trữ theo ID ổn định** khỏi **thứ tự hiển thị UI**, để người chơi đảo/sắp xếp danh sách tùy thích mà mọi liên kết ID vẫn chính xác tuyệt đối.

> [!TIP]
> **Viên gạch nền cho cả Save/Load (Bài 037–040) lẫn `TMap` & `FName` trong Unreal Engine 5 (Bài 052)!**
> Ngay ở **Bài 037 (Đọc ghi file)** sắp tới, anh không thể lưu một địa chỉ RAM `0x7fff...` hay một chỉ số dòng tạm xuống ổ cứng — thứ duy nhất giữ cho file save khớp đúng mẫu vật, đúng kỹ năng đột biến, đúng Hạch Rễ qua nhiều lần tắt mở game chính là **ID ổn định** của Bài 036 hôm nay! Và khi sang Unreal Engine 5 ở Bài 052, cấu trúc `TMap<FName, FItemData>` hoạt động theo đúng tư duy bảng băm Khóa–Giá trị mà anh học ở đây!

---

## Bản đồ 6 Chặng Tự Học — Bài 036

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :---: | :---: |
| **Chặng 1** | **Phần I** | Tai nạn kinh điển khi dùng `vector index` làm ID; đối chiếu cơ học **Vị trí tạm (*Transient Index*)** vs **ID ổn định (*Stable ID*)**; đọc hiểu `std::find` / `std::find_if` và ý nghĩa vạch đích `.end()` | `01 – 04` | ~25 phút |
| **Chặng 2** | **Phần II** | Mở nắp RAM bảng băm `std::unordered_map<Key, Value>` (Hàm băm, Ngăn tủ *Buckets*, `O(1)`, không thứ tự); cặp `std::pair<const Key, Value>` & cú pháp `[id, val]`; 4 thao tác chuẩn C++20; vạch trần tội ác `map[unknownId]` | `05 – 08` | ~25 phút |
| **Chặng 3** | **Phần III** | Kiến trúc tách **Bảng dữ liệu gốc theo ID (`unordered_map`)** khỏi **Danh sách thứ tự hiển thị (`vector<Id>`)**; hợp đồng *Lifetime* khi `rehash` / `erase`; chiến lược phòng thủ 3 lớp với ID lạ; bảng đối chiếu `vector` vs `unordered_map` | `09 – 12` | ~25 phút |
| **Chặng 4** | **Phần IV** | 4 bẫy thực tế kiểm chứng trên GCC 13.3: dùng `map[id]` trong hàm `const`, gọi `map.at("ID-LA")` nổ `std::out_of_range`, giải tham chiếu `it == end()` bắt bởi `-D_GLIBCXX_DEBUG`, và cố sửa `it->first` chỉ-đọc | `13 – 16` | ~20 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** Lab 01 chứng minh lệch `index` sau `sort` & bẫy `badMap["ID-LA"]` đẻ phần tử ma + Lab 02 project `5` file (`MyceliumItemCatalog` đổi thứ tự UI 3 kiểu mà ghim ID vẫn chuẩn) đạt `16/16 PASS` trên 3 chế độ | `17 – 20` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Quy trình cùng AI thiết kế danh mục theo ID & kiểm thử ID lạ, 8 bài tập thực chiến (truy vết `operator[]`, viết `FindById`, đổi thứ tự UI, sửa bug nổ `.at()`, Debugger soi ngăn băm) & Checklist | `21 – 22` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. THẢM HỌA DÙNG VỊ TRÍ `vector` LÀM ID & TƯ DUY ĐỊNH DANH ỔN ĐỊNH (*STABLE ID*)

### 01. Vụ Tai Nạn Kinh Điển Trong Làm Game: Bấm Nút "Sắp Xếp Túi Đồ" Xong... Dùng Nhầm Luôn Vật Phẩm Khác!

Hãy hình dung một lỗi có thật 100% mà hầu như lập trình viên game tự học nào cũng từng vấp ít nhất một lần:

Trên màn hình kho bào tử của `Duplio`, danh sách `std::vector<SporeEntry> uiList` đang hiển thị 3 món theo thứ tự nhặt được:
- Ô `0`: `"Bào Tử Rừng Tối"` (`45g`)
- Ô `1`: `"Tinh Thể Linh Hồn"` (`15g` — vật phẩm cực quý dùng để hồi sinh `Devouka`!)
- Ô `2`: `"Vỏ Giáp Đột Biến"` (`30g`)

Người chơi bấm chuột vào `"Tinh Thể Linh Hồn"` để **Ghim làm lõi bảo hộ chủ lực**. Lập trình viên mới học nghĩ rất hồn nhiên: *"Món này đang nằm ở `uiList[1]`, vậy mình lưu `int pinnedIndex = 1;` là xong, lát nữa cần dùng cứ lấy `uiList[pinnedIndex]` nhanh gọn!"*

Vài giây sau, người chơi bấm nút **"Sắp xếp túi đồ tăng dần theo khối lượng"** (`std::sort` vừa học ở Bài 035!). Ngay lập tức các phần tử bên trong `uiList` đổi chỗ cho nhau trên mảng Heap:
- Ô `0`: `"Tinh Thể Linh Hồn"` (`15g`)
- Ô `1`: `"Vỏ Giáp Đột Biến"` (`30g`)
- Ô `2`: `"Bào Tử Rừng Tối"` (`45g`)

Trong khi đó, biến `pinnedIndex` vẫn ngây thơ giữ con số **`1`**! Đến lúc `Duplio` lâm nguy cần kích hoạt lõi hồi sinh tại `uiList[pinnedIndex]`, game lại lôi cái `"Vỏ Giáp Đột Biến"` ở ô `1` mới ra kích hoạt — hoặc tệ hơn nữa, nếu người chơi vừa vứt bớt 2 món khỏi túi khiến `uiList.size()` chỉ còn `1`, lệnh `uiList[1]` **đâm xuyên biên mảng gây Crash game ngay lập tức**!

---

### 02. Đối Chiếu Cơ Học: Vị Trí Tạm Thời (*Transient Index*) So Với Định Danh Ổn Định (*Stable ID*)

Sai lầm ở câu chuyện trên là đã đánh đồng **"Chỗ ngồi hiện tại trên ghế"** với **"Số căn cước gắn liền với con người"**:

```text
TRƯỚC KHI SẮP XẾP / XÓA:
  Ghế số [0]: { stableId = "TH-101", "Bao Tu Rung Toi",   45g }
  Ghế số [1]: { stableId = "TH-205", "Tinh The Linh Hon", 15g }  <-- Người chơi chọn món này!
  Ghế số [2]: { stableId = "TH-309", "Vo Giap Dot Bien",  30g }

SAU KHI SẮP XẾP TĂNG DẦN THEO KHỐI LƯỢNG:
  Ghế số [0]: { stableId = "TH-205", "Tinh The Linh Hon", 15g }  <-- Mã "TH-205" đi theo đúng vật chủ!
  Ghế số [1]: { stableId = "TH-309", "Vo Giap Dot Bien",  30g }  <-- Ghế số [1] đã đổi chủ!
  Ghế số [2]: { stableId = "TH-101", "Bao Tu Rung Toi",   45g }
```

| Đặc tính | Vị trí phần tử trong `vector` (`index = 0, 1, 2...`) | Định danh ổn định (*Stable ID*: `"TH-205"` hoặc `uint64_t 10024`) |
| :--- | :--- | :--- |
| **Bản chất** | Chỉ là **tọa độ chỗ ngồi tạm thời** tại khoảnh khắc hiện tại | Là **căn cước duy nhất, bất biến** gắn chặt vào thực thể suốt vòng đời |
| **Khi `std::sort` / đảo thứ tự UI** | **BỊ ĐỔI CHỦ NGAY LẬP TỨC** (trỏ nhầm sang vật phẩm khác!) | **Giữ nguyên 100%** (đi theo vật phẩm tới bất kỳ vị trí mới nào) |
| **Khi `erase` phần tử đứng trước** | Toàn bộ các phần tử phía sau bị trượt giảm `index` đi `1` | **Giữ nguyên 100%**, không bao giờ cấp trùng lại cho vật khác |
| **Khi ghi xuống File Save (Bài 037)** | Vô nghĩa và cực dễ gãy khi phiên bản mới thêm/bớt vật phẩm | **Chuẩn mực bắt buộc** để khôi phục đúng dữ liệu giữa các phiên chơi |
| **Phạm vi được phép dùng** | Chỉ dùng **tạm thời trong 1 vòng lặp ngắn** hoặc bước vẽ 1 khung hình UI | Dùng cho **mọi liên kết lâu dài**: trang bị đang ghim, mục tiêu, Hạch Rễ, Save/Load |

*(Ghi chú thực tế về 2 dạng Stable ID phổ biến trong làm game:*
- *Với **Danh mục thiết kế / Loại vật phẩm tĩnh** (loại bào tử, loại vũ khí, mã vùng Hạch Rễ): thường dùng **chuỗi mã định danh viết hoa không dấu** như `"TH-205"`, `"NODE-NORTH-01"` — cực dễ đọc trong file cấu hình và log debug.*
- *Với **Các cá thể sinh ra hàng loạt lúc đang chơi** (100 con quái `Invader` cùng loại xuất hiện trên bản đồ): thường dùng một bộ đếm số nguyên `int nextEntityId_{1};` chỉ tăng chứ không bao giờ lùi, cấp cho mỗi con một số riêng `1, 2, 3...` không bao giờ tái sử dụng số của con đã chết!)*

---

### 03. Đọc Hiểu `std::find` & `std::find_if` Khi Tra Cứu Trên `std::vector<T>`: Ý Nghĩa Của Vạch Đích `.end()`

Khi dữ liệu đang nằm trong một `std::vector` nhỏ (ví dụ danh sách 10–20 món trên lưng `Duplio`), làm sao để từ một `targetId = "TH-205"` ta tìm ra đúng phần tử mang mã đó mà không cần tự gõ vòng lặp `for` mỗi lần?

Thư viện `<algorithm>` cung cấp hai hàm khuôn cực kỳ quen thuộc (kết hợp kiến thức Bài 034 & 035):
1. **`std::find(vec.begin(), vec.end(), giaTriCanTim)`**: dùng khi vector chứa trực tiếp các giá trị đơn giản so sánh được bằng `==` (ví dụ tìm chuỗi `"TH-205"` trong `std::vector<std::string> displayOrderIds`).
2. **`std::find_if(vec.begin(), vec.end(), lambdaDieuKien)`**: dùng khi vector chứa các `struct` (như `SporeEntry`) và ta muốn khớp trường `.stableId == targetId`!

Để đọc vanh vách kết quả trả về của `find` / `find_if`, anh cần nhìn rõ bức tranh của cặp mốc **`.begin()`** và **`.end()`** trên mảng RAM:

```text
Mảng 3 phần tử:   [  Ô 0 ("TH-101")  |  Ô 1 ("TH-205")  |  Ô 2 ("TH-309")  ]   [ Ô TƯỞNG TƯỢNG SAU ĐÍCH ]
                   ▲                                                            ▲
              vec.begin()                                                   vec.end()
                                                                       (CẤM ĐỌC *vec.end()!)
```

- **`.begin()`** chỉ vào **phần tử đầu tiên** (Ô `0`).
- **`.end()` KHÔNG PHẢI là phần tử cuối cùng!** `.end()` là **vạch đích tưởng tượng nằm ngay SAU phần tử cuối cùng** (*past-the-end sentinel*).
- Vì sao STL lại thiết kế `.end()` nằm ngoài mảng như vậy? Để có một tín hiệu báo **"TÌM KHÔNG THẤY"** thống nhất tuyệt đối:
  - Nếu tìm thấy `"TH-205"` tại Ô `1`: `find_if` trả về ngón tay chỉ (`iterator`) dừng ngay tại **Ô `1`** (`it != vec.end()`). Ta lấy địa chỉ phần tử thật bằng `&(*it)` (hoặc truy cập trường bằng `it->displayName`).
  - Nếu tìm một ID lạ `"ID-KHONG-CO"`: ngón tay chỉ đi trượt qua hết Ô `0`, Ô `1`, Ô `2` và chạm đúng vào vạch **`.end()`** (`it == vec.end()`)!

Nhờ đó, mẫu hàm tra cứu theo ID trên `vector` luôn có hình dáng chuẩn mực bất di bất dịch như sau:

```cpp
const SporeEntry* FindInVectorById(
    const std::vector<SporeEntry>& list,
    const std::string& targetId) {
    const auto it{std::find_if(
        list.begin(),
        list.end(),
        [&targetId](const SporeEntry& entry) {
            return entry.stableId == targetId;
        })};

    // CHỐT CHẶN SỐNG CÒN: Luôn kiểm tra chạm vạch .end() trước khi đọc *it!
    if (it == list.end()) {
        return nullptr; // Không tìm thấy -> trả nullptr êm ái!
    }
    return &(*it);
}
```

---

### 04. Giới Hạn Của Tìm Kiếm Tuyến Tính Trên `vector` (`O(N)`) Và Nhu Cầu Tra Cứu Tức Thì (`O(1)`)

`FindInVectorById` ở trên rất gọn và hoạt động hoàn hảo nếu danh sách chỉ có `10` hay `30` món. Nhưng hãy tính bài toán mở rộng:
- Giả sử danh mục toàn bộ thế giới *Prototype of Devourer* có `5.000` mã mẫu vật, công thức đột biến và Hạch Rễ.
- Nếu mỗi lần tra cứu `std::find_if` phải lật kiểm tra từng ô một từ đầu đến cuối (**độ phức tạp tuyến tính `O(N)`**), và trong 1 khung hình cần tra cứu `200` lần -> CPU phải thực hiện tới cả triệu phép so sánh chuỗi vô ích!
- Hơn nữa, `std::vector` tự bản thân nó **không tự cấm trùng ID**: nếu ai đó gọi `push_back` hai lần cùng mã `"TH-205"`, vector vẫn nuốt cả hai mà không báo một tiếng nào!

Để vừa **đảm bảo mỗi ID là duy nhất 100%**, vừa **nhảy thẳng tới đúng bản ghi của ID chỉ trong 1 bước trung bình `O(1)`**, C++ cung cấp cấu trúc dữ liệu chuyên dụng số 1 cho tra cứu định danh: **`std::unordered_map<Key, Value>`**!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> 1. Nếu `vec` có `3` phần tử, `std::find_if` tìm một mã **không tồn tại** sẽ trả về iterator chỉ vào phần tử cuối `vec[2]` hay trả về `vec.end()`?
> 2. Chuyện gì xảy ra nếu ta quên câu `if (it == vec.end())` mà viết thẳng `return it->theitiGrams;` khi không tìm thấy?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> 1. Trả về **`vec.end()`** (vạch tưởng tượng nằm **ngay sau** phần tử cuối `vec[2]`).
> 2. Giải tham chiếu `it->theitiGrams` khi `it == vec.end()` là đọc ra **ngoài rìa vùng nhớ mảng trên Heap** — gây **Undefined Behavior / Crash** ngay lập tức!
> </details>

---

# CHẶNG 2 — PHẦN II. MỞ NẮP BẢNG BĂM `std::unordered_map<Key, Value>` & 4 THAO TÁC CHUẨN C++20

### 05. Mở Nắp RAM Xem Bảng Băm (*Hash Table*) Hoạt Động: Vì Sao `std::unordered_map` Tìm Nhanh `O(1)`?

Cái tên `std::unordered_map<Key, Value>` (nằm trong thư viện `<unordered_map>`) nói thẳng toàn bộ bản chất của nó trong 2 từ tiếng Anh:
- **`map` (*Ánh xạ / Từ điển Khóa -> Giá trị*):** Mỗi phần tử là một cặp gồm **Chìa khóa duy nhất (`Key`)** đi liền với **Hồ sơ dữ liệu (`Value`)** — ví dụ `Key = std::string` (`"TH-205"`), `Value = CatalogSporeSpec`.
- **`unordered` (*Không xếp theo thứ tự*):** Khác với `std::vector` giữ thứ tự đẩy vào hay từ điển giấy xếp theo bảng chữ cái A-B-C, các phần tử trong `unordered_map` được cất vào một **Bảng Băm (*Hash Table*)** để đổi lấy tốc độ tra cứu thần tốc!

Hãy nhìn cơ chế cơ học cực kỳ thông minh của Bảng Băm trên Heap (không còn một chút bí ẩn nào!):

```mermaid
flowchart LR
    Key["Mã ID đầu vào: TH-205"] --> HashFn["Hàm băm std::hash: Biến chuỗi TH-205 thành con số 8391042"]
    HashFn --> Mod["Chia lấy dư cho số ngăn tủ: 8391042 % 8 = Ngăn số 2"]
    Mod --> Bucket2["Nhảy THẲNG tới Ngăn tủ (Bucket) số 2 trên Heap -> Khớp TH-205 ngay!"]
```

1. Trên Heap, `unordered_map` chia sẵn một dãy các **Ngăn tủ (*Buckets*)** đánh số `0, 1, 2, ..., M-1`.
2. Khi anh cất hoặc tìm chìa khóa `"TH-205"`, `unordered_map` đưa chuỗi `"TH-205"` qua một công thức toán học gọi là **Hàm Băm (`std::hash<std::string>`)** để tính ra ngay một mã số nguyên, rồi chia lấy dư cho số ngăn tủ -> ra ngay **Ngăn số 2**!
3. Thay vì phải gõ cửa hỏi từng ngăn từ `0` đến `5.000`, CPU **nhảy một phát thẳng tới Ngăn số 2** lấy đúng hồ sơ `"TH-205"` ra!
   - Đó là lý do thời gian thêm, tìm, xóa của `unordered_map` trung bình là **hằng số `O(1)`** (bất kể bảng có `10` mục hay `100.000` mục!).
   - Và cũng chính vì vị trí ngăn tủ phụ thuộc vào con số dư của phép băm, nên khi anh duyệt vòng lặp qua `unordered_map`, các phần tử sẽ hiện ra theo thứ tự ngăn băm ngẫu nhiên chứ **không theo thứ tự anh đã thêm vào**!

---

### 06. Cấu Tạo Mỗi Phần Tử `std::pair<const Key, Value>` & Cú Pháp Duyệt Sáng Rõ `[id, spec]`

Áp dụng kỹ thuật đọc kiểu thư viện của Bài 034: mỗi phần tử nằm bên trong `std::unordered_map<std::string, SporeEntry>` có kiểu `value_type` là một cặp **`std::pair<const std::string, SporeEntry>`**:
- Thành viên thứ nhất **`.first`** chính là **Chìa khóa (`const std::string`)** — chú ý chữ **`const`**: một khi đã cất vào ngăn tủ số 2, C++ **khóa cứng không cho phép anh sửa trực tiếp `it->first`**, bởi nếu anh lén đổi chữ `"TH-205"` thành `"TH-999"` ngay tại chỗ thì nó đang nằm sai ngăn băm và sẽ thất lạc vĩnh viễn!
- Thành viên thứ hai **`.second`** chính là **Dữ liệu (`SporeEntry`)** — anh đọc hoặc cập nhật `it->second.theitiGrams = 35;` thoải mái (nếu map không bị khóa `const`)!

Và khi cần duyệt qua toàn bộ bảng trong C++17/C++20, thay vì viết `item.first`, `item.second` khó nhớ, anh được dùng cú pháp **Structured Binding (*Tách cặp có tên*)** đọc êm như văn xuôi:

```cpp
// Nhớ dùng 'const auto&' (Bài 034!) để mượn chỉ-đọc với 0 byte sao chép:
for (const auto& [id, spec] : catalog) {
    std::cout << id << " -> " << spec.displayName
              << " (" << spec.theitiGrams << "g)\n";
}
```

---

### 07. Bốn Thao Tác Chuẩn Mực An Toàn Nhất Trên `std::unordered_map` (Chuẩn C++20)

Anh chỉ cần bỏ túi đúng **4 mẫu thao tác vàng** dưới đây là xử lý sạch gọn 99% mọi bài toán danh mục dữ liệu trong game mà không bao giờ vướng bug ngầm:

#### 1. Thêm mới an toàn (CHẶN trùng ID, không vô tình ghi đè): `try_emplace`
```cpp
const auto [it, inserted]{specsById_.try_emplace(
    "TH-101",
    CatalogSporeSpec{"TH-101", "Bao Tu Rung", SporeRarity::Common, 25})};
// Biến bool 'inserted' == true nếu thêm mới thành công;
// 'inserted' == false nếu mã "TH-101" ĐÃ TỒN TẠI (dữ liệu cũ được giữ nguyên an toàn!).
```
*(Nếu nghiệp vụ cố ý muốn "chưa có thì thêm mới, có rồi thì ghi đè luôn bản mới", anh dùng hàm song sinh rõ tên **`specsById_.insert_or_assign(id, newSpec)`**!)*

#### 2. Kiểm tra một ID có tồn tại hay không (Chuẩn C++20 cực gọn!): `contains`
```cpp
if (specsById_.contains("TH-101")) {
    // Có tồn tại! (Dùng được cả trên map const, tuyệt đối không tạo phần tử rác!)
}
```

#### 3. Tìm và mượn dữ liệu của một ID chỉ trong 1 lần băm duy nhất: `find`
Khi anh vừa muốn kiểm tra tồn tại vừa muốn đọc dữ liệu của ID đó, **đừng** gọi `contains(id)` rồi lại tìm lần thứ hai — hãy gọi `.find(id)` một lần duy nhất và trả về con trỏ quan sát `const Value*` (hoặc `nullptr` nếu ID lạ):

```cpp
const CatalogSporeSpec* FindSpecById(const std::string& itemId) const {
    const auto it{specsById_.find(itemId)};
    if (it == specsById_.end()) {
        return nullptr; // ID lạ -> trả nullptr êm ái, map KHÔNG HỀ BỊ SỬA ĐỔI!
    }
    return &(it->second);
}
```

#### 4. Xóa một bản ghi theo ID (An toàn ngay cả khi truyền ID lạ): `erase`
```cpp
const std::size_t removedCount{specsById_.erase(itemId)};
// removedCount == 1 nếu tìm thấy và đã xóa; == 0 nếu itemId không tồn tại (0 lỗi, 0 crash!).
```

---

### 08. Tội Ác Thầm Lặng Của Toán Tử `map[unknownId]` (*Silent Default-Insertion Bug*)!

Tại sao suốt Mục 07 em không hề dạy anh dùng dấu ngoặc vuông `specsById_[itemId]` để tra cứu, dù trong nhiều bài hướng dẫn sơ sài trên mạng người ta viết `map[key]` tràn lan?

Bởi vì `operator[]` của `std::unordered_map` (và `std::map`) mang một hành vi cực kỳ nguy hiểm đối với người tra cứu dữ liệu:

> **Hợp đồng thật của `map[key]`:** *"Tìm `key` trong bảng. Nếu thấy thì trả về tham chiếu tới dữ liệu của nó. **NHƯNG NẾU KHÔNG THẤY `key`, HÃY TỰ ĐỘNG TẠO MỚI MỘT PHẦN TỬ RỖNG MẶC ĐỊNH (`Value{}`) GẮN VỚI `key` ĐÓ NHÉT VÀO BẢNG RỒI TRẢ VỀ!**"*

Hãy nhìn hậu quả thảm khốc diễn ra hoàn toàn **trong im lặng** (không một dòng báo lỗi, không một cảnh báo!):

```cpp
// Ban đầu kho chỉ có đúng 2 mẫu vật thật:
std::unordered_map<std::string, SporeEntry> stock{};
stock.try_emplace("TH-101", SporeEntry{"TH-101", "Bao Tu Rung", 45});
stock.try_emplace("TH-205", SporeEntry{"TH-205", "Tinh The Linh Hon", 15});
// stock.size() == 2

// Người chơi gõ nhầm mã "TH-250" không tồn tại; code dùng [] chỉ để... KIỂM TRA:
if (stock["TH-250"].theitiGrams > 0) {
    // Không chạy vào đây vì theitiGrams mặc định == 0...
}
// NHƯNG THẢM HỌA ĐÃ XẢY RA: stock.size() NAY ĐÃ PHÌNH LÊN THÀNH 3!
// Trong kho vừa mọc ra một "vật phẩm bóng ma" {"TH-250", {"", "", 0}}!
```

Chỉ sau vài chục lần kiểm tra các ID lạ bằng `stock[id]`, danh mục của anh ngập tràn hàng trăm bản ghi rác tên rỗng, khối lượng `0g`, làm sai lệch toàn bộ bộ đếm vật phẩm, làm hỏng vòng lặp hiển thị UI và ghi cả đống rác xuống file Save!
- Chưa hết: Chính vì `map[key]` luôn có khả năng chèn thêm phần tử mới làm thay đổi map, chuẩn C++ **KHÔNG đánh dấu `operator[]` là hàm `const`**. Hễ anh truyền `const std::unordered_map<...>&` vào một hàm chỉ-đọc rồi viết `map[id]`, trình biên dịch sẽ **báo lỗi biên dịch ngay tại chỗ**!
- **Quy tắc kỷ luật sắt của Bài 036:** **KHÔNG BAO GIỜ dùng `map[id]` để tra cứu hoặc kiểm tra!** Tra cứu luôn dùng `.find(id)`, kiểm tra tồn tại luôn dùng `.contains(id)`, thêm mới luôn dùng `.try_emplace(id, ...)` hoặc `.insert_or_assign(id, ...)`!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> Cho `std::unordered_map<std::string, int> nodeEnergy{{"N-1", 50}};`.
> Một hàm chạy câu lệnh `bool ok = (nodeEnergy["N-99"] >= 10);`.
> 1. Sau câu lệnh đó, `ok` bằng `true` hay `false`?
> 2. `nodeEnergy.size()` bằng `1` hay `2`, và `nodeEnergy.contains("N-99")` trả về gì? Viết lại câu kiểm tra trên đúng chuẩn để không đẻ dữ liệu rác!
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> 1. `ok` bằng **`false`** (vì `"N-99"` chưa có nên `nodeEnergy["N-99"]` tự chèn giá trị mặc định `int{0}`, và `0 >= 10` là `false`).
> 2. **`nodeEnergy.size()` đã bị phình lên thành `2`**, và `nodeEnergy.contains("N-99")` nay trả về **`true`** (dữ liệu đã bị ô nhiễm bởi một Hạch Rễ ma `0` năng lượng)!
> 3. **Viết lại chuẩn xác bằng `.find()` (`0` rác, chạy được cả trên `const` map):**
>    ```cpp
>    const auto it{nodeEnergy.find("N-99")};
>    const bool ok{(it != nodeEnergy.end()) && (it->second >= 10)};
>    ```
> </details>

---

# CHẶNG 3 — PHẦN III. TÁCH LƯU TRỮ GỐC THEO ID KHỎI THỨ TỰ HIỂN THỊ UI & HỢP ĐỒNG LIFETIME CỦA `unordered_map`

### 09. Kiến Trúc Thực Chiến Trong Game: Bảng Dữ Liệu Gốc Theo ID (`unordered_map`) + Danh Sách Thứ Tự Hiển Thị (`vector<Id>`)

Ở Mục 05, anh thấy `std::unordered_map` tra cứu theo ID siêu nhanh `O(1)` nhưng lại **không có thứ tự hiển thị cố định**; còn ở Mục 01, `std::vector` xếp thứ tự hiển thị rất giỏi để vẽ dòng `0, 1, 2...` lên màn hình UI nhưng lại không tra cứu `O(1)` và đổi chỗ liên tục khi sắp xếp!

Vậy trong một game thực thụ (và đúng bài toán thực hành của Bài 036: *"tạo danh mục item theo ID; đổi thứ tự hiển thị mà ID vẫn đúng và xử lý ID lạ"*), ta kết hợp sức mạnh của cả hai như thế nào mà **không phải nhân đôi dữ liệu nặng nề**?

Câu trả lời là mô hình **Kho Gốc Một Nguồn Sự Thật (*Single Source of Truth*) + Mảng Chỉ Mục ID Nhẹ**:

```mermaid
flowchart TD
    Pin["Ô Vũ Khí Đang Ghim: pinnedItemId_ = TH-B"]
    Order["Thứ tự hiển thị UI: displayOrderIds_ (vector chứa các chuỗi ID nhẹ)"]
    Store["Kho dữ liệu gốc duy nhất: specsById_ (unordered_map từ ID sang CatalogSporeSpec)"]
    Pin -- "Tra thẳng FindSpecById(TH-B) O(1)" --> Store
    Order -- "Dòng UI 0, 1, 2 lấy ID tra sang Kho gốc O(1)" --> Store
```

1. **Kho gốc `std::unordered_map<std::string, CatalogSporeSpec> specsById_`**: Là nơi **duy nhất** nắm giữ toàn bộ thông tin chi tiết của vật phẩm theo khóa `itemId`.
2. **Danh sách trình bày `std::vector<std::string> displayOrderIds_`**: Chỉ giữ danh sách các mã chuỗi ID theo thứ tự đang hiển thị trên màn hình (ví dụ `["TH-C", "TH-B", "TH-A"]`).
   - Khi người chơi bấm **"Sắp xếp theo Độ hiếm giảm dần"** hay **"Sắp xếp theo Khối lượng tăng dần"** hay **"Đảo ngược danh sách"**: ta chỉ việc `std::sort` / `std::reverse` trên mảng `displayOrderIds_`!
   - Khi giao diện cần vẽ dòng thứ `row`: gọi `PeekDisplayRow(row)` -> lấy `id = displayOrderIds_[row]` -> tra `FindSpecById(id)` trong tích tắc `O(1)`.
3. **Mọi hệ thống gameplay khác (ô đang ghim `pinnedItemId_`, nhiệm vụ, công thức chế tạo)**: Chỉ lưu đúng cái mã **Stable ID `"TH-B"`**! Dù người chơi có bấm đảo thứ tự hiển thị ngoài UI `1.000` lần hay xóa bất kỳ vật phẩm nào khác, `ObservePinnedSpec()` tra `"TH-B"` vào `specsById_` vẫn trả về đúng `"Tinh Thể Linh Hồn"` 100%!
4. Và khi thực sự xóa hẳn `"TH-B"` qua `RemoveSpecById("TH-B")`: lớp danh mục xóa trong `specsById_`, xóa mã đó khỏi `displayOrderIds_` bằng `std::erase_if`, và nếu `pinnedItemId_ == "TH-B"` thì tự động gỡ ghim `pinnedItemId_.clear()` sạch sẽ — không bao giờ để sót ID mồ côi!

---

### 10. Hợp Đồng Thời Gian Sống (*Lifetime & Rehash*) Khi Mượn Con Trỏ / Iterator Từ `std::unordered_map`

Áp dụng thói quen kiểm tra Lifetime từ Bài 029 & Bài 034 cho phương thức `const CatalogSporeSpec* FindSpecById(const std::string& id) const`:
Con trỏ `const CatalogSporeSpec*` trả về đang trỏ trực tiếp vào nút dữ liệu bên trong `specsById_`. **Khi nào con trỏ hoặc iterator mượn từ `std::unordered_map` bị mất hiệu lực?**

1. **Đối với `iterator` (kết quả của `.find()`, `.begin()`):**
   Khi anh thêm nhiều phần tử mới vượt ngưỡng tải (*load factor*), `unordered_map` sẽ cấp phát một dãy ngăn tủ (*buckets*) mới lớn hơn và băm lại vị trí các khóa — quá trình này gọi là **Rehash**. Một cú **Rehash làm mất hiệu lực toàn bộ các `iterator` cũ** đang giữ!
2. **Đối với con trỏ / tham chiếu tới phần tử (`const Value*` / `const Value&`):**
   Một đặc tính rất thú vị của `std::unordered_map` chuẩn C++ là các nút cặp `{Key, Value}` nằm rời trên Heap, nên kể cả khi Rehash chia lại ngăn tủ thì địa chỉ của các phần tử chưa bị xóa vẫn đứng yên; **TUYỆT NHIÊN ngay khi phần tử đó bị `erase(id)`, `clear()`, hoặc cả đối tượng `MyceliumItemCatalog` bị hủy / bị `std::move` đi nơi khác**, con trỏ đó lập tức thành *Dangling Pointer*!

> **Quy tắc vàng thực chiến (nhất quán cho cả `vector`, `unordered_map` và `TMap` của UE5 sau này):**
> - **Lưu trữ lâu dài qua nhiều hàm / nhiều lượt:** Chỉ lưu **Stable ID (`std::string id`)**!
> - **Mượn con trỏ `const Spec* p{catalog.FindSpecById(id)};`:** Chỉ dùng để **đọc/xử lý ngắn hạn ngay tại chỗ** sau khi kiểm tra `if (p != nullptr)`, tuyệt đối không cất giữ con trỏ `p` sống vắt qua các đợt thêm/xóa danh mục!

---

### 11. Chiến Lược Phòng Thủ 3 Lớp Khi Xử Lý ID Lạ, ID Rỗng Và ID Trùng

Một module tra cứu đạt chuẩn *"Nền dùng được"* phải vượt qua trọn vẹn các bài test dữ liệu xấu mà không bao giờ crash, không ném ngoại lệ sập game và không tự đẻ phần tử ma:

1. **Lớp 1 — Lúc Đăng ký thêm mới (`RegisterNewSpec`):**
   - Chặn ngay từ cửa nếu `itemId.empty()` (không bao giờ cho phép một thực thể mang mã ID rỗng `""` lọt vào bảng!).
   - Dùng `try_emplace` để phát hiện **ID trùng lặp**: nếu `inserted == false` thì từ chối rõ ràng `return false;`, giữ nguyên bản ghi gốc và không đẩy mã trùng lần 2 vào `displayOrderIds_`.
2. **Lớp 2 — Lúc Tra cứu chỉ-đọc (`FindSpecById`, `ContainsSpec`):**
   - Dùng `.find()` và `.contains()` trên phương thức có khóa `const` ở cuối.
   - Gặp ID lạ (`"ID-LA-999"` hoặc `""`): trả về `nullptr` / `false`, đảm bảo `SpecCount()` trước và sau khi hỏi ID lạ **bằng nhau tuyệt đối**.
3. **Lớp 3 — Lúc Cập nhật / Ghim / Xóa (`UpdateExistingMass`, `PinActiveSpecById`, `RemoveSpecById`):**
   - Trước khi sửa hay ghim một ID, luôn kiểm tra qua `.find(id)` hoặc `.contains(id)`. Nếu ID lạ -> trả về `false` ngay, không dùng `specsById_[id] = ...` làm mọc ra vật phẩm mới ngoài ý muốn, và cũng **không dùng `specsById_.at(id)`** (vì `.at()` trên ID lạ sẽ ném ngoại lệ `std::out_of_range` làm nổ chương trình!).

---

### 12. Bảng Đối Chiếu Chọn Công Cụ: Khi Nào Dùng `std::vector<T>`, Khi Nào Dùng `std::unordered_map<K, V>`?

| Nhu cầu trong *Prototype of Devourer* | Công cụ STL chuẩn xác nhất | Đối chiếu tương ứng khi sang UE5 (Bài 052) |
| :--- | :--- | :--- |
| Duyệt tuần tự toàn bộ phần tử mỗi frame, giữ thứ tự hiển thị UI, hoặc danh sách nhỏ vài chục phần tử | **`std::vector<T>`** *(+ `std::find_if` khi thỉnh thoảng cần dò theo trường)* | `TArray<T>` |
| Tra cứu thẳng hồ sơ theo **ID ổn định** (`O(1)`), kiểm tra trùng ID tức thì, cập nhật/xóa đích danh theo ID | **`std::unordered_map<IdType, RecordType>`** | `TMap<FName, FRecordType>` |
| Vừa cần tra cứu/cập nhật nhanh theo **ID ổn định**, vừa cần cho phép người chơi **đổi thứ tự hiển thị UI** linh hoạt | **Kết hợp cả hai:** `unordered_map<Id, Record>` giữ dữ liệu gốc + `vector<Id>` giữ thứ tự dòng UI (Lab 02!) | `TMap<FName, FRecord>` + `TArray<FName>` |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Trong kiến trúc `MyceliumItemCatalog` (gồm `specsById_` và `displayOrderIds_`), nếu người chơi đang ghim `pinnedItemId_ = "TH-03"` rồi ta xóa vật phẩm `"TH-01"` bằng `RemoveSpecById("TH-01")`:
> 1. Phải xóa `"TH-01"` ở mấy nơi bên trong `MyceliumItemCatalog` để dữ liệu đồng bộ 100%?
> 2. Trạng thái ghim `pinnedItemId_` (`"TH-03"`) có bị lệch hay mất không? Còn nếu lần sau ta gọi `RemoveSpecById("TH-03")` thì `pinnedItemId_` phải được xử lý thế nào?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> 1. Phải xóa đồng bộ ở **cả 2 nơi**: `specsById_.erase("TH-01")` trong bảng băm gốc **và** `std::erase_if(displayOrderIds_, ...)` trên danh sách dòng hiển thị UI!
> 2. Khi xóa `"TH-01"`, `pinnedItemId_` vẫn giữ mã `"TH-03"` nên **không hề bị lệch hay mất** (`ObservePinnedSpec()` vẫn trỏ đúng `"TH-03"`!). Còn khi xóa chính `"TH-03"`, hàm `RemoveSpecById` kiểm tra thấy `pinnedItemId_ == itemId` nên **tự động `pinnedItemId_.clear()`** để không bao giờ giữ lại một mã ID mồ côi đã chết!
> </details>

---

# CHẶNG 4 — PHẦN IV. TRƯỜNG HỢP BIÊN & 4 BẪY `unordered_map` / TRA CỨU KIỂM CHỨNG TRÊN GCC 13.3

Dưới đây là **4 bẫy biên dịch & runtime có thật 100%** khi thao tác với `std::unordered_map` và `iterator` mà em đã chạy trực tiếp trên **GCC 13.3** để anh nhận diện ngay tức khắc khi gặp trong dự án.

---

### 13. Bẫy 1 — Viết `prices[id]` Bên Trong Hàm Chỉ-Đọc `const` Bị Chặn Đứng (`discards qualifiers`)

Một người mới rất hay viết hàm tra cứu giá vật phẩm nhận tham chiếu hằng `const std::unordered_map<std::string, int>& prices` (đúng chuẩn Bài 021!), nhưng bên trong lại gõ `return prices[id];`:

```cpp
int BadLookupOnConstMap(
    const std::unordered_map<std::string, int>& prices,
    const std::string& id) {
    return prices[id]; // Cố dùng [] trên một unordered_map mang khóa CONST!
}
```

Trình biên dịch GCC 13.3 từ chối ngay với thông báo lỗi kinh điển:

```text
error: passing 'const std::unordered_map<std::__cxx11::basic_string<char>, int>' as 'this' argument discards qualifiers [-fpermissive]
   10 |     return prices[id];
      |                     ^
note:   in call to '...::mapped_type& std::unordered_map<...>::operator[](const key_type&)'
```

**Giải mã bản chất:** Như anh đã nắm ở Mục 08, `operator[]` **luôn chừa quyền tự chèn phần tử mới** nếu không tìm thấy `id`, nên nó **không phải là phương thức `const`**. Khi trình biên dịch thấy `prices` là `const` mà anh lại gọi hàm có khả năng làm biến dạng `prices`, nó tuýt còi `discards qualifiers` (*"Anh đang cố vứt bỏ tấm khiên bảo vệ `const`!"*).
- **Tuyệt đối ĐỪNG sửa sai bằng cách xóa chữ `const` ở tham số hàm!** Xóa `const` chỉ là mở cửa cho bug đẻ phần tử rác lọt vào!
- **Cách sửa chuẩn:** Giữ nguyên `const` trên tham số và đổi sang `.find(id)`!

---

### 14. Bẫy 2 — Đổi Sang `table.at("ID-LA")` Tưởng Là Êm, Ai Ngờ Nổ Tung `std::out_of_range`!

Khi bị lỗi biên dịch ở Bẫy 1, nhiều người (và cả AI khi sửa vội!) thấy `unordered_map` có hàm `.at(id)` dùng được trên `const` map liền đổi thẳng thành `return prices.at(id);` mà quên kiểm tra xem `id` có tồn tại hay không!

Khi chạy thực tế với một mã ID lạ `"ID-LA"`, `.at()` không tự đẻ phần tử rác nhưng nó **ném thẳng ngoại lệ `std::out_of_range`** (kết quả chạy thực chứng: `Caught std::out_of_range: unordered_map::at` — và nếu bên ngoài không bọc `try/catch` thì game sập ngay tại chỗ!).
- **Quy tắc sử dụng đúng:** Chỉ gọi `.at(id)` khi anh đã biết chắc 100% `id` vừa được kiểm tra tồn tại; còn ở mọi cổng tra cứu nhận ID từ bên ngoài (người chơi nhập, đọc file save, UI gửi xuống), **luôn dùng `.find(id)` kiểm tra `it != end()`** để xử lý nhánh không tồn tại một cách êm ái!

---

### 15. Bẫy 3 — Đọc Thẳng `it->second` Sau `.find()` Mà Quên Kiểm Tra `it != map.end()`

Hãy xem chuyện gì xảy ra khi ai đó đinh ninh *"ID này chắc chắn có trong bảng rồi"* nên bỏ qua bước kiểm tra `.end()`:

```cpp
std::unordered_map<std::string, int> m{{"TH-01", 10}};
auto it{m.find("ID-LA")};
return it->second; // QUÊN KIỂM TRA it != m.end()!
```

Ở chế độ chạy thường, dòng `it->second` chọc thẳng vào vùng nhớ không hợp lệ (`nullptr` hoặc sentinel node) gây **Segmentation Fault / Undefined Behavior**. Khi bật chế độ kiểm tra iterator nghiêm ngặt của thư viện chuẩn GCC (`-D_GLIBCXX_DEBUG`), bộ chẩn đoán chỉ thẳng mặt tội danh:

```text
/usr/include/c++/13/debug/safe_iterator.h:312:
Error: attempt to dereference a past-the-end iterator.

Objects involved in the operation:
    iterator "this" @ 0x7ffccd4bade0 {
      state = past-the-end;
    }
```

`state = past-the-end` chính là trạng thái chạm vạch đích `.end()` ở Mục 03! Hễ tay anh gõ `.find(...)` hay `std::find_if(...)`, dòng kế tiếp phải thành phản xạ tự nhiên: **`if (it == container.end()) { ... }`**.

---

### 16. Bẫy 4 — Cố Gán Đổi Mã Khóa Trực Tiếp `it->first = "TH-99"` Bên Trong `unordered_map`

Giả sử anh tìm thấy bản ghi `"TH-01"` qua `auto it{prices.find("TH-01")};`:
- Viết `it->second = 50;` (đổi dữ liệu giá trị) -> **Hợp lệ 100%!**
- Nhưng nếu viết `it->first = "TH-99";` (cố sửa trực tiếp mã khóa ID ngay tại chỗ), GCC 13.3 chặn lại ngay:

```text
error: no match for 'operator=' (operand types are 'const std::__cxx11::basic_string<char>' and 'const char [6]')
   18 |         it->first = "TH-99";
      |                     ^~~~~~~
note:   passing 'const std::__cxx11::basic_string<char>*' as 'this' argument discards qualifiers
```

**Vì sao C++ khóa cứng `it->first` là `const Key`?** Vì bản ghi `"TH-01"` đang nằm ở ngăn tủ băm của chữ `"TH-01"`. Nếu cho phép sửa chữ đó thành `"TH-99"` ngay tại ngăn tủ cũ, lần sau tìm `"TH-99"` hàm băm sẽ nhảy sang ngăn tủ khác và không bao giờ tìm thấy nó nữa!
- *(Ghi chú: Theo triết lý **Stable ID**, một định danh chuẩn gần như không bao giờ đổi trong suốt vòng đời đối tượng. Trong trường hợp cực hiếm cần đổi mã khóa trong bảng, anh lấy dữ liệu ra, gọi `erase(oldId)` rồi `try_emplace(newId, ...)` — hoặc dùng `auto node = map.extract(oldId); node.key() = newId; map.insert(std::move(node));` của C++17/20 để băm lại ngăn tủ chuẩn xác!)*

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> So sánh 3 câu lệnh khi `"ID-LA"` **chưa có** trong `std::unordered_map<std::string, int> m`:
> 1. `m["ID-LA"]`
> 2. `m.at("ID-LA")`
> 3. `m.find("ID-LA")`
> Câu nào tự đẻ dữ liệu rác, câu nào làm nổ ngoại lệ, và câu nào an toàn để tra cứu?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> 1. **`m["ID-LA"]`:** **Tự đẻ dữ liệu rác** `{"ID-LA", 0}` nhét vào `m` (và không biên dịch được nếu `m` là `const`)!
> 2. **`m.at("ID-LA")`:** **Làm nổ ngoại lệ `std::out_of_range`** gây sập chương trình nếu không bắt!
> 3. **`m.find("ID-LA")`:** **An toàn tuyệt đối!** Trả về `m.end()` mà không sửa `m`, không ném ngoại lệ, chạy mượt trên cả `const` map!
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB: ĐỐI CHIẾU STABLE ID VS INDEX & HỆ THỐNG DANH MỤC `MyceliumItemCatalog` (16/16 PASS)

Cả 2 bài Lab dưới đây đều viết bằng **100% Standard C++20 thuần túy**, không lược bỏ bất kỳ dòng nào, biên dịch sạch tuyệt đối với `-std=c++20 -Wall -Wextra -Wpedantic -Werror` và chạy kiểm chứng đầu ra khớp 100% trên cả **3 chế độ**: **Debug (`-g`)**, **Release (`-O2 -DNDEBUG`)**, và **ASan + UBSan + LSan (`-fsanitize=address,undefined -D_GLIBCXX_ASSERTIONS`)**!

---

### 17. Lab 01 (1 File Độc Lập): Tái Hiện Tai Nạn Lệch `index` Sau `sort`, Vạch Trần `badMap["ID-LA"]` & Tra Cứu Chuẩn C++20

#### Mã nguồn hoàn chỉnh: `poa36_lab1_stable_id_vs_index_and_unordered_map.cpp`

```cpp
// poa36_lab1_stable_id_vs_index_and_unordered_map.cpp
// Lab 01 - Bai 036: Chung minh tham hoa luu vi tri tam (vector index) so voi ID on dinh,
// vach tran bay map[unknownId] tu de phan tu rac, va 4 thao tac unordered_map chuan C++20!
#include <algorithm>
#include <iostream>
#include <string>
#include <unordered_map>
#include <vector>

struct SporeEntry {
    std::string stableId{};
    std::string displayName{};
    int theitiGrams{0};
};

const SporeEntry* FindInVectorById(
    const std::vector<SporeEntry>& list,
    const std::string& targetId) {
    const auto it{std::find_if(
        list.begin(),
        list.end(),
        [&targetId](const SporeEntry& entry) {
            return entry.stableId == targetId;
        })};
    if (it == list.end()) {
        return nullptr;
    }
    return &(*it);
}

const SporeEntry* FindInMapById(
    const std::unordered_map<std::string, SporeEntry>& catalog,
    const std::string& targetId) {
    const auto it{catalog.find(targetId)};
    if (it == catalog.end()) {
        return nullptr;
    }
    return &(it->second);
}

int main() {
    std::cout << "=== CANH 1: Tham hoa luu vi tri vector (index) vs Luu ID on dinh ===\n";
    std::vector<SporeEntry> uiList{
        SporeEntry{"TH-101", "Bao Tu Rung Toi", 45},
        SporeEntry{"TH-205", "Tinh The Linh Hon", 15},
        SporeEntry{"TH-309", "Vo Giap Dot Bien", 30}};

    // Nguoi choi chon "Tinh The Linh Hon" dang nam o vi tri index = 1:
    const std::size_t savedFragileIndex{1};
    const std::string savedStableId{"TH-205"};
    std::cout << "  Truoc khi sap xep: uiList[1] = " << uiList[savedFragileIndex].displayName << "\n";

    // Nguoi choi bam nut "Sap xep tang dan theo khoi luong":
    std::sort(
        uiList.begin(),
        uiList.end(),
        [](const SporeEntry& a, const SporeEntry& b) {
            return a.theitiGrams < b.theitiGrams;
        });

    std::cout << "  SAU KHI SAP XEP UI:\n";
    std::cout << "    [SAI - Dung index cu 1] -> Tro nham sang: "
              << uiList[savedFragileIndex].displayName << " ("
              << uiList[savedFragileIndex].stableId << ")\n";

    const SporeEntry* byId{FindInVectorById(uiList, savedStableId)};
    if (byId != nullptr) {
        std::cout << "    [DUNG - Dung Stable ID] -> Van trung phoc: "
                  << byId->displayName << " (" << byId->stableId << ")\n";
    }

    std::cout << "\n=== CANH 2: Vach tran toi ac map[unknownId] tu dong de phan tu rac! ===\n";
    std::unordered_map<std::string, SporeEntry> badMap{};
    badMap.try_emplace("TH-101", SporeEntry{"TH-101", "Bao Tu Rung Toi", 45});
    badMap.try_emplace("TH-205", SporeEntry{"TH-205", "Tinh The Linh Hon", 15});
    std::cout << "  Ban dau badMap.size() = " << badMap.size() << "\n";

    // SAI LAM KINH DIEN: Dung toan tu [] chi de "hoi thu" mot ID la!
    const int ghostGrams{badMap["ID-LA-CHUA-CO"].theitiGrams};
    std::cout << "  Sau khi hoi badMap[\"ID-LA-CHUA-CO\"], ghostGrams=" << ghostGrams
              << " NHUNG badMap.size() da phinh thanh = " << badMap.size()
              << " (Bi chen 1 phan tu ma!)\n";

    std::cout << "\n=== CANH 3: Tra cuu & them/xoa chuan C++20 tren std::unordered_map ===\n";
    std::unordered_map<std::string, SporeEntry> cleanCatalog{};
    const auto [it1, inserted1]{cleanCatalog.try_emplace(
        "TH-101", SporeEntry{"TH-101", "Bao Tu Rung Toi", 45})};
    const auto [it2, insertedDuplicate]{cleanCatalog.try_emplace(
        "TH-101", SporeEntry{"TH-101", "Ban Ghi De Sai", 999})};
    (void)it1;
    (void)it2;

    std::cout << "  Them TH-101 lan 1: " << (inserted1 ? "THANH CONG" : "THAT BAI")
              << " | Them trung TH-101 lan 2: "
              << (insertedDuplicate ? "GHI DE" : "BI CHAN AN TOAN") << "\n";

    const SporeEntry* unknownCheck{FindInMapById(cleanCatalog, "ID-KHONG-TON-TAI")};
    std::cout << "  Tra ID la qua FindInMapById -> "
              << ((unknownCheck == nullptr) ? "nullptr" : "CO")
              << " | cleanCatalog.size() giu nguyen = " << cleanCatalog.size() << "\n";
    std::cout << "  cleanCatalog.contains(\"TH-101\") = "
              << (cleanCatalog.contains("TH-101") ? "true" : "false") << "\n";
    return 0;
}
```

---

### 18. Lệnh Biên Dịch & Kết Quả Thực Thi Đã Kiểm Chứng Của Lab 01

#### Lệnh biên dịch & chạy

```bash
# Trên Linux / macOS (GCC hoặc Clang):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 \
    poa36_lab1_stable_id_vs_index_and_unordered_map.cpp -o poa36_lab1
./poa36_lab1

# Trên Windows (Visual Studio 2022 Developer Command Prompt):
cl /EHsc /std:c++20 /W4 /WX poa36_lab1_stable_id_vs_index_and_unordered_map.cpp
poa36_lab1.exe
```

#### Kết quả chạy thực tế (đồng nhất 100% trên Debug, Release & ASan+LSan)

```text
=== CANH 1: Tham hoa luu vi tri vector (index) vs Luu ID on dinh ===
  Truoc khi sap xep: uiList[1] = Tinh The Linh Hon
  SAU KHI SAP XEP UI:
    [SAI - Dung index cu 1] -> Tro nham sang: Vo Giap Dot Bien (TH-309)
    [DUNG - Dung Stable ID] -> Van trung phoc: Tinh The Linh Hon (TH-205)

=== CANH 2: Vach tran toi ac map[unknownId] tu dong de phan tu rac! ===
  Ban dau badMap.size() = 2
  Sau khi hoi badMap["ID-LA-CHUA-CO"], ghostGrams=0 NHUNG badMap.size() da phinh thanh = 3 (Bi chen 1 phan tu ma!)

=== CANH 3: Tra cuu & them/xoa chuan C++20 tren std::unordered_map ===
  Them TH-101 lan 1: THANH CONG | Them trung TH-101 lan 2: BI CHAN AN TOAN
  Tra ID la qua FindInMapById -> nullptr | cleanCatalog.size() giu nguyen = 1
  cleanCatalog.contains("TH-101") = true
```

---

### 19. Lab 02 (Project 5 File Chuẩn Công Nghiệp): Danh Mục Vật Phẩm & Mạng Hạch Rễ Theo ID `MyceliumItemCatalog`

Ở Lab 02, ta hiện thực hóa trọn vẹn kiến trúc chuẩn của Bài 036:
- Bảng băm gốc `specsById_` (`std::unordered_map<std::string, CatalogSporeSpec>`) giữ một nguồn sự thật duy nhất theo mã `itemId`.
- Danh sách trình bày `displayOrderIds_` (`std::vector<std::string>`) hỗ trợ **3 chế độ đổi thứ tự hiển thị UI** (`SortDisplayByRarityDescThenIdAsc`, `SortDisplayByMassAscThenIdAsc`, `ReverseDisplayOrder`) trong khi vật phẩm được ghim `pinnedItemId_` vẫn luôn trỏ đúng 100% thực thể gốc!
- Bảng băm thứ hai `nodesById_` (`std::unordered_map<std::string, BioHealth>`) quản lý trạng thái máu/khiên của các Hạch Rễ `MyceliumNode` theo mã trạm ổn định, từ chối an toàn mọi đòn sát thương hay truy vấn gửi nhầm vào mã trạm lạ!

```mermaid
classDiagram
    class CatalogSporeSpec {
        +string itemId
        +string displayName
        +SporeRarity rarity
        +int theitiGrams
    }
    class MyceliumItemCatalog {
        -unordered_map~string, CatalogSporeSpec~ specsById_
        -vector~string~ displayOrderIds_
        -string pinnedItemId_
        -unordered_map~string, BioHealth~ nodesById_
        +RegisterNewSpec(id, name, rarity, grams) bool
        +UpdateExistingMass(id, newGrams) bool
        +RemoveSpecById(id) bool
        +ContainsSpec(id) bool
        +FindSpecById(id) const CatalogSporeSpec*
        +PinActiveSpecById(id) bool
        +ObservePinnedSpec() const CatalogSporeSpec*
        +SortDisplayByRarityDescThenIdAsc() void
        +SortDisplayByMassAscThenIdAsc() void
        +ReverseDisplayOrder() void
        +PeekDisplayRow(row) const CatalogSporeSpec*
    }
    MyceliumItemCatalog *-- CatalogSporeSpec : "specsById_ (Stable ID -> Spec)"
    MyceliumItemCatalog *-- BioHealth : "nodesById_ (Node ID -> BioHealth)"
```

#### File 1/5: `bio_health.h`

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

#### File 2/5: `bio_health.cpp`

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

#### File 3/5: `mycelium_catalog.h`

```cpp
#pragma once

#include <string>
#include <unordered_map>
#include <vector>

#include "bio_health.h"

enum class SporeRarity {
    Common = 1,
    Mutated = 2,
    ApexTheiti = 3
};

struct CatalogSporeSpec {
    std::string itemId{};
    std::string displayName{};
    SporeRarity rarity{SporeRarity::Common};
    int theitiGrams{10};
};

// ============================================================================
// DANH MUC VAT PHAM & TRAM HACH RE THEO ID ON DINH (MyceliumItemCatalog)
// Thiet ke chuan kien truc Game Inventory / Database:
// 1. Du lieu goc luu trong std::unordered_map<std::string, CatalogSporeSpec> specsById_
//    -> Tra cuu O(1), khong bao gio trung ID, ID la tra nullptr KHONG DE DU LIEU RAC!
// 2. Thu tu hien thi UI luu tach rieng trong std::vector<std::string> displayOrderIds_
//    -> Sap xep / dao chieu hien thi tuy y ma ID da ghim (pinnedItemId_) van DUNG 100%!
// 3. Quan ly cac Hach Re song theo ID trong std::unordered_map<std::string, BioHealth>.
// ============================================================================
class MyceliumItemCatalog {
public:
    MyceliumItemCatalog() = default;

    // Them vat pham moi (tu choi neu itemId/displayName rong, theitiGrams <= 0, hoac TRUNG itemId!)
    bool RegisterNewSpec(
        const std::string& itemId,
        const std::string& displayName,
        SporeRarity rarity,
        int theitiGrams);

    // Cap nhat khoi luong cua ID da ton tai (ID la -> tra false, TUYET DOI khong tao phan tu moi!)
    bool UpdateExistingMass(const std::string& itemId, int newTheitiGrams);

    // Xoa vat pham theo ID (cap nhat luon displayOrderIds_ va go pinnedItemId_ neu trung)
    bool RemoveSpecById(const std::string& itemId);

    // Kiem tra & tra cuu an toan theo ID (const-correct 100%, 0 default-insertion!)
    bool ContainsSpec(const std::string& itemId) const;
    const CatalogSporeSpec* FindSpecById(const std::string& itemId) const;

    // Ghim 1 vat pham chu luc theo Stable ID (tu choi neu ID khong ton tai!)
    bool PinActiveSpecById(const std::string& itemId);
    void ClearPinnedSpec();
    const std::string& PinnedSpecId() const;
    const CatalogSporeSpec* ObservePinnedSpec() const;

    // Cac che do doi thu tu hien thi ngoai UI (KHONG anh huong toi ID on dinh!)
    void SortDisplayByRarityDescThenIdAsc();
    void SortDisplayByMassAscThenIdAsc();
    void ReverseDisplayOrder();

    // Lay vat pham o dong hien thi thu 'displayRow' tren UI
    const CatalogSporeSpec* PeekDisplayRow(int displayRow) const;
    const std::vector<std::string>& DisplayOrderIds() const;
    int SpecCount() const;

    // Quan ly cac Hach Re MyceliumNode theo Node ID on dinh:
    bool RegisterMyceliumNode(const std::string& nodeId, int maxHp, int maxShield);
    bool ApplyDamageToNodeById(const std::string& nodeId, int rawDamage);
    const BioHealth* FindNodeHealthById(const std::string& nodeId) const;
    int NodeCount() const;

private:
    std::unordered_map<std::string, CatalogSporeSpec> specsById_{};
    std::vector<std::string> displayOrderIds_{};
    std::string pinnedItemId_{};
    std::unordered_map<std::string, BioHealth> nodesById_{};
};
```

#### File 4/5: `mycelium_catalog.cpp`

```cpp
#include "mycelium_catalog.h"

#include <algorithm>
#include <cstddef>
#include <utility>

namespace {

int RarityRank(SporeRarity rarity) {
    return static_cast<int>(rarity);
}

}  // namespace

bool MyceliumItemCatalog::RegisterNewSpec(
    const std::string& itemId,
    const std::string& displayName,
    SporeRarity rarity,
    int theitiGrams) {
    if (itemId.empty() || displayName.empty() || theitiGrams <= 0) {
        return false;
    }

    const auto [it, inserted]{specsById_.try_emplace(
        itemId,
        CatalogSporeSpec{itemId, displayName, rarity, theitiGrams})};
    (void)it;
    if (!inserted) {
        return false; // Da ton tai ID nay -> khong ghi de, khong them trung vao displayOrderIds_!
    }

    displayOrderIds_.push_back(itemId);
    return true;
}

bool MyceliumItemCatalog::UpdateExistingMass(const std::string& itemId, int newTheitiGrams) {
    if (newTheitiGrams <= 0) {
        return false;
    }
    // Dung find() thay vi specsById_[itemId] de KHONG BAO GIO tu de ra ID la!
    const auto it{specsById_.find(itemId)};
    if (it == specsById_.end()) {
        return false;
    }
    it->second.theitiGrams = newTheitiGrams;
    return true;
}

bool MyceliumItemCatalog::RemoveSpecById(const std::string& itemId) {
    const auto erasedCount{specsById_.erase(itemId)};
    if (erasedCount == 0) {
        return false;
    }

    std::erase_if(
        displayOrderIds_,
        [&itemId](const std::string& id) { return id == itemId; });

    if (pinnedItemId_ == itemId) {
        pinnedItemId_.clear();
    }
    return true;
}

bool MyceliumItemCatalog::ContainsSpec(const std::string& itemId) const {
    return specsById_.contains(itemId);
}

const CatalogSporeSpec* MyceliumItemCatalog::FindSpecById(const std::string& itemId) const {
    const auto it{specsById_.find(itemId)};
    if (it == specsById_.end()) {
        return nullptr;
    }
    return &(it->second);
}

bool MyceliumItemCatalog::PinActiveSpecById(const std::string& itemId) {
    if (!specsById_.contains(itemId)) {
        return false; // Tu choi ghim ID la!
    }
    pinnedItemId_ = itemId;
    return true;
}

void MyceliumItemCatalog::ClearPinnedSpec() {
    pinnedItemId_.clear();
}

const std::string& MyceliumItemCatalog::PinnedSpecId() const {
    return pinnedItemId_;
}

const CatalogSporeSpec* MyceliumItemCatalog::ObservePinnedSpec() const {
    if (pinnedItemId_.empty()) {
        return nullptr;
    }
    return FindSpecById(pinnedItemId_);
}

void MyceliumItemCatalog::SortDisplayByRarityDescThenIdAsc() {
    std::sort(
        displayOrderIds_.begin(),
        displayOrderIds_.end(),
        [this](const std::string& lhsId, const std::string& rhsId) {
            const CatalogSporeSpec* lhs{FindSpecById(lhsId)};
            const CatalogSporeSpec* rhs{FindSpecById(rhsId)};
            if (lhs == nullptr || rhs == nullptr) {
                return lhsId < rhsId;
            }
            const int lhsRank{RarityRank(lhs->rarity)};
            const int rhsRank{RarityRank(rhs->rarity)};
            if (lhsRank != rhsRank) {
                return lhsRank > rhsRank;
            }
            return lhsId < rhsId;
        });
}

void MyceliumItemCatalog::SortDisplayByMassAscThenIdAsc() {
    std::sort(
        displayOrderIds_.begin(),
        displayOrderIds_.end(),
        [this](const std::string& lhsId, const std::string& rhsId) {
            const CatalogSporeSpec* lhs{FindSpecById(lhsId)};
            const CatalogSporeSpec* rhs{FindSpecById(rhsId)};
            if (lhs == nullptr || rhs == nullptr) {
                return lhsId < rhsId;
            }
            if (lhs->theitiGrams != rhs->theitiGrams) {
                return lhs->theitiGrams < rhs->theitiGrams;
            }
            return lhsId < rhsId;
        });
}

void MyceliumItemCatalog::ReverseDisplayOrder() {
    std::reverse(displayOrderIds_.begin(), displayOrderIds_.end());
}

const CatalogSporeSpec* MyceliumItemCatalog::PeekDisplayRow(int displayRow) const {
    if (displayRow < 0 || displayRow >= static_cast<int>(displayOrderIds_.size())) {
        return nullptr;
    }
    const std::string& targetId{displayOrderIds_[static_cast<std::size_t>(displayRow)]};
    return FindSpecById(targetId);
}

const std::vector<std::string>& MyceliumItemCatalog::DisplayOrderIds() const {
    return displayOrderIds_;
}

int MyceliumItemCatalog::SpecCount() const {
    return static_cast<int>(specsById_.size());
}

bool MyceliumItemCatalog::RegisterMyceliumNode(
    const std::string& nodeId,
    int maxHp,
    int maxShield) {
    if (nodeId.empty()) {
        return false;
    }
    const auto [it, inserted]{nodesById_.try_emplace(
        nodeId,
        BioHealth{nodeId, maxHp, maxShield})};
    (void)it;
    return inserted;
}

bool MyceliumItemCatalog::ApplyDamageToNodeById(const std::string& nodeId, int rawDamage) {
    const auto it{nodesById_.find(nodeId)};
    if (it == nodesById_.end()) {
        return false; // Node ID la -> khong tu tao Hach Re ma!
    }
    const DamageReport rep{it->second.ApplyDamage(rawDamage)};
    return rep.accepted;
}

const BioHealth* MyceliumItemCatalog::FindNodeHealthById(const std::string& nodeId) const {
    const auto it{nodesById_.find(nodeId)};
    if (it == nodesById_.end()) {
        return nullptr;
    }
    return &(it->second);
}

int MyceliumItemCatalog::NodeCount() const {
    return static_cast<int>(nodesById_.size());
}
```

#### File 5/5: `id_lookup_test_suite.cpp`

```cpp
#include "bio_health.h"
#include "mycelium_catalog.h"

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
    std::cout << "=== POA36 LAB 02: BO KIEM THU 16 CA STABLE ID & STD::UNORDERED_MAP ===\n";
    TestSummary summary{};

    // CA-01: RegisterNewSpec chan du lieu rong/am va dang ky mau hop le
    {
        MyceliumItemCatalog cat{};
        const bool b1{cat.RegisterNewSpec("", "Ten", SporeRarity::Common, 10)};
        const bool b2{cat.RegisterNewSpec("ID-1", "", SporeRarity::Common, 10)};
        const bool b3{cat.RegisterNewSpec("ID-1", "Ten", SporeRarity::Common, 0)};
        const bool ok{cat.RegisterNewSpec("ID-1", "Bao Tu Rung", SporeRarity::Common, 25)};
        VerifyCase(
            summary,
            "CA-01",
            "RegisterNewSpec chan ma rong/ten rong/khoi luong <= 0 va luu dung ID-1 (25g)",
            !b1 && !b2 && !b3 && ok && cat.SpecCount() == 1
                && cat.FindSpecById("ID-1") != nullptr
                && cat.FindSpecById("ID-1")->theitiGrams == 25);
    }

    // CA-02: RegisterNewSpec chan ID trung lap (try_emplace khong ghi de va khong nhan doi dong UI!)
    {
        MyceliumItemCatalog cat{};
        const bool first{cat.RegisterNewSpec("ID-Core", "Loi Goc", SporeRarity::ApexTheiti, 50)};
        const bool dup{cat.RegisterNewSpec("ID-Core", "Loi Gia Mao", SporeRarity::Common, 999)};
        VerifyCase(
            summary,
            "CA-02",
            "RegisterNewSpec tu choi ID trung 'ID-Core', giu nguyen du lieu goc 50g va 1 dong UI",
            first && !dup
                && cat.SpecCount() == 1
                && cat.DisplayOrderIds().size() == 1
                && cat.FindSpecById("ID-Core")->theitiGrams == 50);
    }

    // CA-03: Tra cuu ID la bang ContainsSpec va FindSpecById TUYET DOI khong tao phan tu rac!
    {
        MyceliumItemCatalog cat{};
        cat.RegisterNewSpec("ID-01", "Mau A", SporeRarity::Common, 10);
        const bool hasGhost{cat.ContainsSpec("ID-LA-999")};
        const CatalogSporeSpec* ptrGhost{cat.FindSpecById("ID-LA-999")};
        VerifyCase(
            summary,
            "CA-03",
            "Tra cuu ID la 'ID-LA-999' tra false/nullptr va SpecCount() giu nguyen = 1 (0 phan tu ma!)",
            !hasGhost && ptrGhost == nullptr && cat.SpecCount() == 1);
    }

    // CA-04: UpdateExistingMass cap nhat dung ID co that va tu choi ID la ma khong de du lieu sai
    {
        MyceliumItemCatalog cat{};
        cat.RegisterNewSpec("ID-01", "Mau A", SporeRarity::Mutated, 20);
        const bool badUnknown{cat.UpdateExistingMass("ID-KHONG-CO", 40)};
        const bool badMass{cat.UpdateExistingMass("ID-01", -5)};
        const bool goodUpdate{cat.UpdateExistingMass("ID-01", 35)};
        VerifyCase(
            summary,
            "CA-04",
            "UpdateExistingMass tu choi ID la & so am (SpecCount=1), cap nhat ID-01 -> 35g",
            !badUnknown && !badMass && goodUpdate
                && cat.SpecCount() == 1
                && cat.FindSpecById("ID-01")->theitiGrams == 35);
    }

    // CA-05 & CA-06: Doi thu tu hien thi UI du kieu nhung ID da ghim (PinnedSpec) VAN DUNG 100%!
    {
        MyceliumItemCatalog cat{};
        cat.RegisterNewSpec("TH-C", "Bao Tu Thuong", SporeRarity::Common, 40);
        cat.RegisterNewSpec("TH-B", "Tinh The Linh Hon", SporeRarity::ApexTheiti, 25);
        cat.RegisterNewSpec("TH-A", "Giap Gai Dot Bien", SporeRarity::Mutated, 10);

        // Nguoi choi ghim TH-B (luc dau dang o dong UI index = 1):
        const bool pinned{cat.PinActiveSpecById("TH-B")};

        // Doi thu tu 1: Sap xep theo khoi luong tang dan -> TH-A (10g), TH-B (25g), TH-C (40g)
        cat.SortDisplayByMassAscThenIdAsc();
        const std::string row0Mass{cat.PeekDisplayRow(0)->itemId};

        // Doi thu tu 2: Sap xep theo do hiem giam dan -> TH-B (Apex), TH-A (Mutated), TH-C (Common)
        cat.SortDisplayByRarityDescThenIdAsc();
        const std::string row0Rarity{cat.PeekDisplayRow(0)->itemId};

        // Doi thu tu 3: Dao nguoc danh sach hien thi -> TH-C, TH-A, TH-B (nay TH-B troi xuong dong 2!)
        cat.ReverseDisplayOrder();
        const std::string row0Reversed{cat.PeekDisplayRow(0)->itemId};

        VerifyCase(
            summary,
            "CA-05",
            "Ba che do doi thu tu hien thi UI (MassAsc, RarityDesc, Reverse) doi dong 0 chinh xac",
            row0Mass == "TH-A" && row0Rarity == "TH-B" && row0Reversed == "TH-C");

        VerifyCase(
            summary,
            "CA-06",
            "Bat chap UI dao thu tu 3 lan, ObservePinnedSpec() theo Stable ID van giu dung TH-B!",
            pinned
                && cat.ObservePinnedSpec() != nullptr
                && cat.ObservePinnedSpec()->itemId == "TH-B"
                && cat.ObservePinnedSpec()->displayName == "Tinh The Linh Hon");
    }

    // CA-07: Xoa phan tu dung truoc tren UI KHONG lam hong lien ket Stable ID cua phan tu sau!
    {
        MyceliumItemCatalog cat{};
        cat.RegisterNewSpec("TH-01", "Mau Dau", SporeRarity::Common, 10);
        cat.RegisterNewSpec("TH-02", "Mau Giua", SporeRarity::Mutated, 20);
        cat.RegisterNewSpec("TH-03", "Mau Cuoi", SporeRarity::ApexTheiti, 30);
        cat.PinActiveSpecById("TH-03");

        const bool removedFirst{cat.RemoveSpecById("TH-01")};
        VerifyCase(
            summary,
            "CA-07",
            "Xoa TH-01 o dau danh sach khong lam lech ObservePinnedSpec() dang tro TH-03",
            removedFirst
                && cat.SpecCount() == 2
                && cat.PeekDisplayRow(0)->itemId == "TH-02"
                && cat.ObservePinnedSpec() != nullptr
                && cat.ObservePinnedSpec()->itemId == "TH-03");
    }

    // CA-08: Xoa chinh vat pham dang duoc ghim -> tu dong go ghim sach se (khong tro vao ID da xoa!)
    {
        MyceliumItemCatalog cat{};
        cat.RegisterNewSpec("TH-Pin", "Mau Dang Ghim", SporeRarity::Mutated, 20);
        cat.PinActiveSpecById("TH-Pin");
        const bool removed{cat.RemoveSpecById("TH-Pin")};
        VerifyCase(
            summary,
            "CA-08",
            "RemoveSpecById tren vat pham dang ghim tu dong xoa PinnedSpecId va tra ObservePinnedSpec==nullptr",
            removed
                && cat.PinnedSpecId().empty()
                && cat.ObservePinnedSpec() == nullptr
                && cat.SpecCount() == 0);
    }

    // CA-09: PinActiveSpecById va RemoveSpecById voi ID LA deu tra false va giu nguyen trang thai cu
    {
        MyceliumItemCatalog cat{};
        cat.RegisterNewSpec("TH-Real", "Mau That", SporeRarity::Common, 15);
        cat.PinActiveSpecById("TH-Real");

        const bool pinBogus{cat.PinActiveSpecById("TH-BOGUS")};
        const bool remBogus{cat.RemoveSpecById("TH-BOGUS")};
        VerifyCase(
            summary,
            "CA-09",
            "Ghim hoac Xoa ID la 'TH-BOGUS' tra false an toan, giu nguyen ghim TH-Real va SpecCount=1",
            !pinBogus && !remBogus
                && cat.PinnedSpecId() == "TH-Real"
                && cat.SpecCount() == 1);
    }

    // CA-10: PeekDisplayRow kiem bien am va vuot kich thuoc an toan
    {
        MyceliumItemCatalog cat{};
        cat.RegisterNewSpec("TH-01", "Mau 1", SporeRarity::Common, 10);
        VerifyCase(
            summary,
            "CA-10",
            "PeekDisplayRow(-1) va PeekDisplayRow(1) tra nullptr an toan",
            cat.PeekDisplayRow(-1) == nullptr
                && cat.PeekDisplayRow(1) == nullptr
                && cat.PeekDisplayRow(0) != nullptr);
    }

    // CA-11: SortDisplay tie-breaker khi cung Rarity hoac cung Mass xep tang dan theo ma ID on dinh
    {
        MyceliumItemCatalog cat{};
        cat.RegisterNewSpec("TH-Zeta", "Mau Z", SporeRarity::Mutated, 20);
        cat.RegisterNewSpec("TH-Alpha", "Mau A", SporeRarity::Mutated, 20);
        cat.SortDisplayByRarityDescThenIdAsc();
        VerifyCase(
            summary,
            "CA-11",
            "Khi cung cap hiem Mutated, SortDisplay xep on dinh theo ma ID: TH-Alpha truoc TH-Zeta",
            cat.PeekDisplayRow(0)->itemId == "TH-Alpha"
                && cat.PeekDisplayRow(1)->itemId == "TH-Zeta");
    }

    // CA-12: RegisterMyceliumNode luu BioHealth theo Node ID va chan Node ID rong/trung
    {
        MyceliumItemCatalog cat{};
        const bool badEmpty{cat.RegisterMyceliumNode("", 200, 50)};
        const bool okNode{cat.RegisterMyceliumNode("NODE-Heart-01", 200, 50)};
        const bool dupNode{cat.RegisterMyceliumNode("NODE-Heart-01", 999, 999)};
        VerifyCase(
            summary,
            "CA-12",
            "RegisterMyceliumNode chan ID rong/trung va luu NODE-Heart-01 (200 HP, 50 Shield)",
            !badEmpty && okNode && !dupNode
                && cat.NodeCount() == 1
                && cat.FindNodeHealthById("NODE-Heart-01")->CurrentHp() == 200);
    }

    // CA-13: ApplyDamageToNodeById cap nhat dung Node co that va TU CHOI Node ID la (0 ghost node!)
    {
        MyceliumItemCatalog cat{};
        cat.RegisterMyceliumNode("NODE-North", 150, 30);

        const bool hitGhost{cat.ApplyDamageToNodeById("NODE-GHOST-404", 50)};
        const bool hitReal{cat.ApplyDamageToNodeById("NODE-North", 45)}; // 30 shield + 15 HP -> con 135 HP!
        VerifyCase(
            summary,
            "CA-13",
            "ApplyDamageToNodeById tu choi NODE-GHOST-404 (NodeCount=1) va tru dung NODE-North con 135 HP",
            !hitGhost && hitReal
                && cat.NodeCount() == 1
                && cat.FindNodeHealthById("NODE-North")->CurrentHp() == 135
                && cat.FindNodeHealthById("NODE-North")->BioShield() == 0);
    }

    // CA-14: Nap 64 vat pham kich hoat unordered_map rehash nhieu lan -> tra cuu theo ID van 100% chinh xac!
    {
        MyceliumItemCatalog cat{};
        for (int i{1}; i <= 64; ++i) {
            cat.RegisterNewSpec(
                "SPEC-" + std::to_string(i),
                "Mau So " + std::to_string(i),
                SporeRarity::Common,
                i * 2);
        }
        // Luon tra cuu lai qua ID on dinh sau khi nap xong (khong giu pointer cu qua rehash!):
        const CatalogSporeSpec* s1{cat.FindSpecById("SPEC-1")};
        const CatalogSporeSpec* s64{cat.FindSpecById("SPEC-64")};
        VerifyCase(
            summary,
            "CA-14",
            "Sau khi nap 64 phan tu gay rehash tren Heap, tra cuu SPEC-1 (2g) va SPEC-64 (128g) chinh xac",
            cat.SpecCount() == 64
                && s1 != nullptr && s1->theitiGrams == 2
                && s64 != nullptr && s64->theitiGrams == 128);
    }

    // CA-15: ClearPinnedSpec go bo trang thai ghim ma khong xoa vat pham khoi danh muc
    {
        MyceliumItemCatalog cat{};
        cat.RegisterNewSpec("TH-Keep", "Mau Giu", SporeRarity::ApexTheiti, 50);
        cat.PinActiveSpecById("TH-Keep");
        cat.ClearPinnedSpec();
        VerifyCase(
            summary,
            "CA-15",
            "ClearPinnedSpec go ghim sach se nhung TH-Keep van nam nguyen trong danh muc",
            cat.ObservePinnedSpec() == nullptr && cat.ContainsSpec("TH-Keep"));
    }

    // CA-16: Rule of Zero tren MyceliumItemCatalog: std::move di tan ca 2 unordered_map + vector O(1)!
    {
        MyceliumItemCatalog sectorA{};
        sectorA.RegisterNewSpec("TH-Prime", "Loi Nguyen Thuy", SporeRarity::ApexTheiti, 90);
        sectorA.PinActiveSpecById("TH-Prime");
        sectorA.RegisterMyceliumNode("NODE-Alpha", 300, 80);

        MyceliumItemCatalog sectorB{std::move(sectorA)};
        VerifyCase(
            summary,
            "CA-16",
            "std::move(MyceliumItemCatalog) sang ten toan bo unordered_map & ghim TH-Prime sang sectorB",
            sectorB.SpecCount() == 1
                && sectorB.NodeCount() == 1
                && sectorB.ObservePinnedSpec() != nullptr
                && sectorB.ObservePinnedSpec()->theitiGrams == 90
                && sectorB.FindNodeHealthById("NODE-Alpha")->CurrentHp() == 300);
    }

    std::cout << "----------------------------------------------------------------------\n";
    std::cout << "KET QUA: " << summary.passed << "/"
              << (summary.passed + summary.failed) << " PASS\n";
    return (summary.failed == 0) ? 0 : 1;
}
```

---

### 20. Lệnh Biên Dịch & Kết Quả Thực Thi 16/16 PASS Của Lab 02

#### Lệnh biên dịch & chạy 3 chế độ

```bash
# 1. Chế độ Release chuẩn C++20 nghiêm ngặt:
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 -DNDEBUG \
    bio_health.cpp mycelium_catalog.cpp id_lookup_test_suite.cpp -o poa36_lab2_rel
./poa36_lab2_rel

# 2. Chế độ AddressSanitizer + UBSan + LeakSanitizer + Kiểm tra STL:
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -O1 \
    -fsanitize=address,undefined -fno-omit-frame-pointer -D_GLIBCXX_ASSERTIONS \
    bio_health.cpp mycelium_catalog.cpp id_lookup_test_suite.cpp -o poa36_lab2_san
ASAN_OPTIONS=detect_leaks=1 ./poa36_lab2_san

# 3. Trên Windows (Visual Studio 2022 Developer Command Prompt):
cl /EHsc /std:c++20 /W4 /WX bio_health.cpp mycelium_catalog.cpp id_lookup_test_suite.cpp /Fe:poa36_lab2.exe
poa36_lab2.exe
```

#### Kết quả chạy thực tế (đồng nhất 100% trên Debug, Release & ASan+LSan)

```text
=== POA36 LAB 02: BO KIEM THU 16 CA STABLE ID & STD::UNORDERED_MAP ===
  [PASS] CA-01: RegisterNewSpec chan ma rong/ten rong/khoi luong <= 0 va luu dung ID-1 (25g)
  [PASS] CA-02: RegisterNewSpec tu choi ID trung 'ID-Core', giu nguyen du lieu goc 50g va 1 dong UI
  [PASS] CA-03: Tra cuu ID la 'ID-LA-999' tra false/nullptr va SpecCount() giu nguyen = 1 (0 phan tu ma!)
  [PASS] CA-04: UpdateExistingMass tu choi ID la & so am (SpecCount=1), cap nhat ID-01 -> 35g
  [PASS] CA-05: Ba che do doi thu tu hien thi UI (MassAsc, RarityDesc, Reverse) doi dong 0 chinh xac
  [PASS] CA-06: Bat chap UI dao thu tu 3 lan, ObservePinnedSpec() theo Stable ID van giu dung TH-B!
  [PASS] CA-07: Xoa TH-01 o dau danh sach khong lam lech ObservePinnedSpec() dang tro TH-03
  [PASS] CA-08: RemoveSpecById tren vat pham dang ghim tu dong xoa PinnedSpecId va tra ObservePinnedSpec==nullptr
  [PASS] CA-09: Ghim hoac Xoa ID la 'TH-BOGUS' tra false an toan, giu nguyen ghim TH-Real va SpecCount=1
  [PASS] CA-10: PeekDisplayRow(-1) va PeekDisplayRow(1) tra nullptr an toan
  [PASS] CA-11: Khi cung cap hiem Mutated, SortDisplay xep on dinh theo ma ID: TH-Alpha truoc TH-Zeta
  [PASS] CA-12: RegisterMyceliumNode chan ID rong/trung va luu NODE-Heart-01 (200 HP, 50 Shield)
  [PASS] CA-13: ApplyDamageToNodeById tu choi NODE-GHOST-404 (NodeCount=1) va tru dung NODE-North con 135 HP
  [PASS] CA-14: Sau khi nap 64 phan tu gay rehash tren Heap, tra cuu SPEC-1 (2g) va SPEC-64 (128g) chinh xac
  [PASS] CA-15: ClearPinnedSpec go ghim sach se nhung TH-Keep van nam nguyen trong danh muc
  [PASS] CA-16: std::move(MyceliumItemCatalog) sang ten toan bo unordered_map & ghim TH-Prime sang sectorB
----------------------------------------------------------------------
KET QUA: 16/16 PASS
```

---

# CHẶNG 6 — PHẦN VI & VII. QUY TRÌNH LÀM VIỆC VỚI AI, 8 BÀI TẬP THỰC CHIẾN & CHECKLIST NGHIỆM THU BÀI 036

### 21. Quy Trình Phối Hợp Cùng AI Ở Bài 036: Rà Soát Danh Mục Theo ID & Săn Lùng Bẫy `operator[]`

Đúng với yêu cầu thực hành của Bài 036 (*"AI tạo danh mục item theo ID. Anh đổi thứ tự hiển thị mà ID vẫn đúng và xử lý ID lạ"*), mỗi khi anh nhờ AI tạo một bảng danh mục vật phẩm, kỹ năng đột biến hay bảng ánh xạ thực thể, hãy gắn kèm 4 ràng buộc nghiệm thu cứng dưới đây:

```text
Hãy thiết kế lớp danh mục dữ liệu theo Stable ID chuẩn C++20 (Bài 036 POA96) thỏa đúng 4 ràng buộc:
1. Tách lưu trữ gốc trong `std::unordered_map<std::string, T>` khỏi danh sách thứ tự hiển thị `std::vector<std::string>`; mọi liên kết trang bị / mục tiêu chỉ lưu Stable ID, tuyệt đối không lưu chỉ số dòng tạm của vector.
2. CẤM dùng `map[id]` hoặc `map.at(id)` cho bất kỳ thao tác tra cứu / kiểm tra / cập nhật ID từ bên ngoài; bắt buộc dùng `.find(id)`, `.contains(id)` và `.try_emplace(id, ...)`.
3. Mọi hàm chỉ-đọc phải mang khóa `const` và trả về `const T*` (`nullptr` khi gặp ID lạ).
4. Viết kèm ít nhất 3 ca kiểm thử bắt buộc: (a) Đảo/sắp xếp thứ tự hiển thị UI mà ID đã chọn vẫn trỏ đúng vật gốc; (b) Hỏi, sửa và xóa một ID lạ mà `Count()` không tăng thêm phần tử rác nào; (c) Xóa đúng ID đang được chọn thì trạng thái chọn tự động được gỡ sạch.
```

---

### 22. Tám Bài Tập Tự Luyện Thực Chiến (`Bài A – Bài H`)

---

#### Bài A (Truy vết tác dụng phụ ngầm của `operator[]` trên `std::unordered_map`)
Cho đoạn code đã kiểm chứng thực tế sau:

```cpp
std::unordered_map<std::string, int> stock{{"TH-A", 10}, {"TH-B", 20}};
int total{0};
if (stock["TH-C"] > 0) {
    total += 100;
}
total += stock["TH-A"];
std::cout << "total=" << total << " size=" << stock.size()
          << " hasTHC=" << stock.contains("TH-C")
          << " valTHC=" << stock.at("TH-C") << "\n";
```

Hãy dự đoán chính xác dòng chữ được in ra màn hình và giải thích vì sao!

<details>
<summary>👉 Bấm để xem lời giải kiểm chứng Bài A</summary>

- Lúc đầu `stock` có `2` cặp (`"TH-A": 10`, `"TH-B": 20`).
- Tại dòng `if (stock["TH-C"] > 0)`: khóa `"TH-C"` chưa có, nên `stock["TH-C"]` **tự động chèn cặp mới `{"TH-C", 0}` vào `stock`** rồi trả về `0`! Vì `0 > 0` là sai nên `total` không cộng `100`.
- Dòng `total += stock["TH-A"];` cộng `10` -> `total = 10`.
- Lúc cuối `stock.size()` đã phình lên thành **`3`**, `stock.contains("TH-C")` là **`1` (`true`)**, và `stock.at("TH-C")` bằng **`0`**!
- Kết quả kiểm chứng in ra: **`total=10 size=3 hasTHC=1 valTHC=0`**.
</details>

---

#### Bài B (AI Code Review — Phẫu thuật hàm trừ kho vật liệu bị dính 3 lỗi tra cứu cùng lúc!)
AI sinh hàm tiêu hao vật liệu chế tạo theo mã `materialId` như sau:

```cpp
bool ConsumeMaterialBuggy(
    std::unordered_map<std::string, int>& inventory,
    const std::string& materialId,
    int requiredGrams) {
    if (inventory[materialId] < requiredGrams) {
        return false;
    }
    inventory.at(materialId) -= requiredGrams;
    return true;
}
```

1. Tìm **3 lỗi logic / hiệu năng** trong hàm ngắn vỏn vẹn 6 dòng trên (xét trường hợp `materialId` là mã lạ chưa có trong kho, và trường hợp `requiredGrams <= 0`!).
2. Viết lại hàm `ConsumeMaterialClean` chỉ băm **đúng 1 lần duy nhất**, không đẻ phần tử rác và chặn sạch đầu vào âm!

<details>
<summary>👉 Bấm để xem lời giải Bài B</summary>

1. **Ba lỗi trong code của AI:**
   - **Lỗi 1 (Đẻ vật liệu ma):** Khi truyền một `materialId` lạ chưa từng có trong `inventory`, dòng `inventory[materialId]` tự động chèn `{"ID-LA", 0}` làm ô nhiễm túi đồ!
   - **Lỗi 2 (Thiếu chặn miền đầu vào):** Nếu `requiredGrams <= 0` (ví dụ `-20`), điều kiện `0 < -20` là `false` -> nó chạy thẳng xuống trừ `-(-20)` tức **cộng khống `20g` cho một vật liệu lạ vừa tự đẻ ra**!
   - **Lỗi 3 (Băm 2 lần lãng phí):** Băm lần 1 ở `inventory[materialId]`, rồi lại băm lại từ đầu lần 2 ở `inventory.at(materialId)`.
2. **Bản sửa chuẩn C++20 (1 lần `.find()` duy nhất, `0` rác):**
   ```cpp
   bool ConsumeMaterialClean(
       std::unordered_map<std::string, int>& inventory,
       const std::string& materialId,
       int requiredGrams) {
       if (materialId.empty() || requiredGrams <= 0) {
           return false;
       }
       const auto it{inventory.find(materialId)};
       if (it == inventory.end() || it->second < requiredGrams) {
           return false;
       }
       it->second -= requiredGrams;
       return true;
   }
   ```
</details>

---

#### Bài C (Lý giải lỗi thiết kế dùng `vector index` lưu liên kết giữa các Hạch Rễ)
Một bạn thiết kế mạng lưới đường ống sinh khối giữa các `MyceliumNode` bằng một danh sách `std::vector<MyceliumNode> nodes`. Trong mỗi `struct MyceliumNode`, để ghi nhớ *"Node này đang nối dây tiếp tế về Node mẹ nào"*, bạn ấy khai báo trường `int parentNodeIndex{-1};`.
Hãy chỉ ra **2 tình huống cụ thể trong lúc chơi** sẽ làm toàn bộ mạng đường ống nối nhầm sang Hạch Rễ khác hoặc làm crash game ngay lập tức, và nêu cách sửa cấu trúc dữ liệu chuẩn Bài 036!

<details>
<summary>👉 Bấm để xem lời giải Bài C</summary>

1. **Hai thảm họa chắc chắn xảy ra:**
   - **Tình huống 1 (`Invader` bắn sập Hạch Rễ ở `nodes[0]` và game gọi `nodes.erase(nodes.begin())`):** Mọi Hạch Rễ từ vị trí `1` trở đi bị trượt giảm chỉ số đi `1`. Một Node con vốn đang nối về Node mẹ ở `parentNodeIndex = 2` (nay đã tụt xuống `1`) sẽ... cắm nhầm ống sang Node số `3` cũ, còn Node con nào trỏ vào Node cuối mảng sẽ đọc vượt biên `nodes.size()` gây **Out-of-Bounds Crash**!
   - **Tình huống 2 (Sắp xếp danh sách `nodes` theo khoảng cách tới người chơi để ưu tiên vẽ/cập nhật):** Thứ tự trong `nodes` đảo lộn hoàn toàn làm mọi `parentNodeIndex` chỉ loạn xạ!
2. **Cách sửa chuẩn kiến trúc:** Cấp cho mỗi `MyceliumNode` một **`std::string nodeId`** (hoặc `int stableNodeId` tự tăng không tái sử dụng), đổi trường liên kết thành **`std::string parentNodeId{}`**, và lưu/tra cứu qua `std::unordered_map<std::string, MyceliumNode>`!
</details>

---

#### Bài D (Đọc và viết hàm tra cứu trên `std::vector` bằng `std::find_if`)
Giả sử trên lưng `Duplio` có một túi nhỏ `std::vector<CatalogSporeSpec> pocket` (tối đa 6 ô nên dùng `vector` rất gọn). Hãy viết hai hàm:
1. `const CatalogSporeSpec* FindInPocketById(const std::vector<CatalogSporeSpec>& pocket, const std::string& targetId)` trả về con trỏ chỉ-đọc tới món hàng có `itemId == targetId` (hoặc `nullptr` nếu không có).
2. `bool ReplaceInPocketById(std::vector<CatalogSporeSpec>& pocket, const CatalogSporeSpec& updatedSpec)` tìm phần tử có cùng `updatedSpec.itemId` bằng `std::find_if`: nếu tìm thấy (và `updatedSpec.theitiGrams > 0`) thì ghi đè phần tử đó và trả `true`; nếu không tìm thấy thì giữ nguyên túi và trả `false`!

<details>
<summary>👉 Bấm để xem lời giải chuẩn C++20 Bài D</summary>

```cpp
const CatalogSporeSpec* FindInPocketById(
    const std::vector<CatalogSporeSpec>& pocket,
    const std::string& targetId) {
    const auto it{std::find_if(
        pocket.begin(),
        pocket.end(),
        [&targetId](const CatalogSporeSpec& s) {
            return s.itemId == targetId;
        })};
    return (it != pocket.end()) ? &(*it) : nullptr;
}

bool ReplaceInPocketById(
    std::vector<CatalogSporeSpec>& pocket,
    const CatalogSporeSpec& updatedSpec) {
    if (updatedSpec.itemId.empty() || updatedSpec.theitiGrams <= 0) {
        return false;
    }
    const auto it{std::find_if(
        pocket.begin(),
        pocket.end(),
        [&updatedSpec](const CatalogSporeSpec& s) {
            return s.itemId == updatedSpec.itemId;
        })};
    if (it == pocket.end()) {
        return false;
    }
    *it = updatedSpec;
    return true;
}
```
</details>

---

#### Bài E (Phân biệt `try_emplace` và `insert_or_assign` theo đúng luật nghiệp vụ)
Trong hệ thống *Prototype of Devourer* có hai bảng `unordered_map`:
- **Bảng 1 (`registeredBlueprints_`):** Lưu thông số thiết kế gốc của từng mã đột biến. Luật: *Một mã đột biến đã đăng ký rồi thì các file nạp sau trùng mã tuyệt đối KHÔNG được phép ghi đè làm sai thiết kế gốc.*
- **Bảng 2 (`latestRadarPingMeters_`):** Lưu khoảng cách phát hiện mới nhất của từng tốp `Invader` theo mã `squadId`. Luật: *Nếu tốp đó chưa từng thấy thì thêm mới; nếu đã có trên radar rồi thì CẬP NHẬT ngay sang khoảng cách mới nhất.*

Hãy viết câu lệnh chuẩn C++20 cho Bảng 1 và Bảng 2!

<details>
<summary>👉 Bấm để xem lời giải Bài E</summary>

- **Bảng 1 (Chặn trùng, cấm ghi đè -> dùng `try_emplace`):**
  ```cpp
  const auto [it, inserted]{registeredBlueprints_.try_emplace(blueprintId, spec)};
  // inserted == false báo ngay có mã trùng bị từ chối!
  ```
- **Bảng 2 (Chưa có thì thêm, có rồi thì cập nhật đè -> dùng `insert_or_assign`):**
  ```cpp
  latestRadarPingMeters_.insert_or_assign(squadId, newDistanceMeters);
  // Vừa rõ ý đồ cập nhật 100%, vừa không dùng thói quen xấu operator[]!
  ```
</details>

---

#### Bài F (Bẫy Lifetime — Giữ con trỏ mượn từ `FindSpecById` vắt qua lệnh `RemoveSpecById`!)
Đọc đoạn code sau và chỉ ra chính xác dòng nào gây lỗi **Heap-Use-After-Free (Undefined Behavior)**:

```cpp
const CatalogSporeSpec* activePtr{catalog.FindSpecById("TH-Core")};
if (activePtr != nullptr) {
    catalog.RemoveSpecById("TH-Core");
    std::cout << "Da xoa mau: " << activePtr->displayName << "\n";
}
```

Sửa lại 4 dòng trên như thế nào để in được tên mẫu vật vừa xóa mà an toàn 100% dưới AddressSanitizer?

<details>
<summary>👉 Bấm để xem lời giải Bài F</summary>

- **Dòng gây lỗi:** `std::cout << "Da xoa mau: " << activePtr->displayName << "\n";`!
  - `activePtr` chỉ là con trỏ mượn trỏ thẳng vào nút `CatalogSporeSpec` nằm trên Heap của `specsById_`.
  - Ngay khi `catalog.RemoveSpecById("TH-Core")` thực thi `.erase("TH-Core")`, nút Heap đó đã bị hủy và giải phóng! Đọc `activePtr->displayName` ở dòng kế tiếp là đọc vào xác chết trên Heap!
- **Cách sửa chuẩn:** Sao chép chuỗi tên cần in ra một biến cục bộ `std::string` **TRƯỚC KHI** gọi lệnh xóa:
  ```cpp
  const CatalogSporeSpec* activePtr{catalog.FindSpecById("TH-Core")};
  if (activePtr != nullptr) {
      const std::string deletedName{activePtr->displayName};
      activePtr = nullptr; // Ngat luon con tro muon truoc khi xoa!
      catalog.RemoveSpecById("TH-Core");
      std::cout << "Da xoa mau: " << deletedName << "\n";
  }
  ```
</details>

---

#### Bài G (Mở rộng `MyceliumItemCatalog`: Thêm chế độ lọc danh sách ID theo cấp độ hiếm mà không đụng tới thứ tự UI hiện tại)
Hãy viết thêm cho lớp `MyceliumItemCatalog` (Lab 02) một phương thức chỉ-đọc:
`std::vector<std::string> CollectDisplayIdsByRarity(SporeRarity targetRarity) const;`
Yêu cầu: Duyệt theo đúng thứ tự hiện tại của `displayOrderIds_`, trả về danh sách các mã `itemId` có `rarity == targetRarity` (không làm thay đổi `displayOrderIds_` hay `specsById_`).

<details>
<summary>👉 Bấm để xem lời giải chuẩn C++20 Bài G</summary>

```cpp
std::vector<std::string> MyceliumItemCatalog::CollectDisplayIdsByRarity(
    SporeRarity targetRarity) const {
    std::vector<std::string> matchedIds{};
    for (const auto& id : displayOrderIds_) {
        const CatalogSporeSpec* spec{FindSpecById(id)};
        if (spec != nullptr && spec->rarity == targetRarity) {
            matchedIds.push_back(id);
        }
    }
    return matchedIds;
}
```
*(Vì duyệt trên `displayOrderIds_` và tra `O(1)` qua `FindSpecById(id)`, kết quả trả về vừa đúng cấp hiếm `targetRarity`, vừa giữ trọn thứ tự sắp xếp mà người chơi đang chọn trên màn hình UI!)*
</details>

---

#### Bài H (Thực hành Visual Studio 2022 Debugger — Tận Mắt Nhìn `badMap["ID-LA"]` Đẻ Phần Tử Ma Trong Cửa Sổ Watch!)
Khi anh mở `poa36_lab1_stable_id_vs_index_and_unordered_map.cpp` trên **Visual Studio 2022**:
1. Đặt Breakpoint (`F9`) tại dòng `const int ghostGrams{badMap["ID-LA-CHUA-CO"].theitiGrams};` (Cảnh 2 của Lab 01).
2. Bấm `F5`, mở cửa sổ **Locals / Watch 1** và bấm mở rộng `▶` biến `badMap`: anh sẽ thấy Visual Studio hiển thị `[size] = 2` cùng 2 cặp `["TH-101"]` và `["TH-205"]`.
3. Bấm **`F10` (Step Over)** đúng 1 nhịp qua dòng đó: hãy quan sát ngay lập tức sự thay đổi bên trong `badMap` ở cửa sổ Watch!

<details>
<summary>👉 Bấm để đối chiếu kết quả quan sát trên Visual Studio Debugger</summary>

- Ngay sau cú bấm `F10`, dòng `[size]` của `badMap` trong cửa sổ Watch **đổi sang màu đỏ nhảy từ `2` lên `3`**!
- Mở rộng danh sách phần tử bên trong `badMap`, anh sẽ thấy xuất hiện lù lù phần tử thứ 3: **`["ID-LA-CHUA-CO"] = {stableId="", displayName="", theitiGrams=0}`**!
- Nhìn tận mắt con vật phẩm "rỗng không tên `0g`" tự mọc ra trong RAM chỉ từ một phép đọc `badMap[...]` sẽ khiến anh nhớ suốt đời không bao giờ dùng `operator[]` để tra cứu nữa!
</details>

---

### Bảng Checklist Tự Kiểm Nghiệm Thu Bài 036

Trước khi bước sang Bài 037, anh tự tích kiểm 6 tiêu chí cốt lõi sau:

- [ ] **Không bao giờ dùng vị trí tạm làm ID lâu dài:** Hiểu rõ chỉ số `index` của `std::vector` sẽ bị đổi chủ ngay khi sắp xếp (`sort`) hoặc xóa phần tử đứng trước (`erase`); mọi liên kết bền vững đều phải đi qua **Stable ID**.
- [ ] **Đọc thông suốt `std::find` / `std::find_if` và `.end()`:** Hiểu `.end()` là vạch đích nằm ngay sau phần tử cuối cùng, và luôn kiểm tra `it != container.end()` trước khi giải tham chiếu `*it`.
- [ ] **Nắm bản chất `std::unordered_map<Key, Value>`:** Giải thích được cơ chế hàm băm nhảy thẳng tới ngăn tủ (*bucket*) giúp tra cứu trung bình `O(1)`, hiểu vì sao các phần tử không có thứ tự cố định và vì sao khóa `it->first` bị khóa `const`.
- [ ] **Thuộc lòng 4 thao tác chuẩn C++20:** Dùng `try_emplace` để thêm không ghi đè, `insert_or_assign` khi cố ý cập nhật, `contains` để kiểm tra tồn tại, `find` để tra cứu 1 lần băm trả `const Value*`, và `erase` để xóa theo ID.
- [ ] **Dập tắt vĩnh viễn bẫy ID lạ:** Tuyệt đối không dùng `map[unknownId]` để tra cứu (tránh tự đẻ phần tử rỗng rác) và không gọi bừa `map.at(unknownId)` (tránh nổ ngoại lệ `std::out_of_range`).
- [ ] **Tách lưu trữ gốc khỏi thứ tự hiển thị:** Biết kết hợp `unordered_map<Id, T>` (kho dữ liệu chuẩn) với `vector<Id>` (thứ tự dòng UI) để đổi thứ tự hiển thị tự do mà mọi liên kết ID vẫn đúng 100%.

---

> 🚀 **Điểm đến tiếp theo — Bài 037: Đọc ghi file và version dữ liệu (`std::ifstream` / `std::ofstream`, Kiểm lỗi đọc/ghi, Định dạng có Version & RAII Tự Đóng File)**
> Bây giờ anh đã có các thực thể tuân thủ *Rule of Zero* (Bài 033) và được định danh bằng **Stable ID** vững chắc (Bài 036), nhưng hễ tắt cửa sổ console là toàn bộ kho `Theiti` và tiến trình Hạch Rễ trong RAM bay sạch! Ở **Bài 037**, anh em mình sẽ học cách **ghi dữ liệu từ RAM xuống file trên ổ đĩa và đọc ngược trở lại an toàn**: làm chủ `std::ofstream` / `std::ifstream` (một ví dụ RAII tự đóng file tuyệt đẹp!), thiết kế định dạng file nhỏ có **dòng `VERSION`**, kiểm tra đủ trường bắt buộc, chặn sạch miền dữ liệu bẩn hoặc file bị người chơi sửa bậy mà không bao giờ crash game!
