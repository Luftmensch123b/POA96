# PATH OF AWAKENING — BÀI 037: ĐỌC GHI FILE VÀ VERSION DỮ LIỆU
**Bản Chất File I/O Giữa RAM Và Ổ Đĩa · `std::ofstream` & `std::ifstream` Là Ví Dụ Kinh Điển Của RAII · Mở, Đọc, Ghi Có Kiểm Lỗi (`is_open`, `flush`, `good`) · Đọc Từng Dòng Kết Hợp `std::istringstream` Bắt Đuôi Rác · Thiết Kế Định Dạng Nhỏ Có `VERSION`, Trường Bắt Buộc & Miền Hợp Lệ · Kỷ Luật Nạp Nguyên Tử *All-or-Nothing* Không Bao Giờ Coi File Hỏng Là Đúng (Standard C++20)**

- **Vị trí trong lộ trình POA96:** Phần 05 — Đọc code hiện đại và hoàn tất lập trình nền (*Nền dùng được — Bài thứ 5/8 của chặng hoàn thiện C++ nền tảng trước khi sang Unreal Engine 5 ở Bài 041*)
- **Bối cảnh thế giới (Domain Anchor):** *Prototype of Devourer* (`Devouka` · `Theiti` · `Duplio` · `MyceliumNode` · `Invader`) — 100% Standard C++20 & STL thuần túy.
- **Kiến thức tiền đề dùng lại:**
  - **Bài 012 & 013:** `std::getline`, đọc số và phát hiện nhập sai trên luồng dữ liệu (*stream*).
  - **Bài 019 & 020:** `struct` gom hồ sơ dữ liệu và `enum class` phân loại trạng thái/mã lỗi.
  - **Bài 023:** Kiểm tra luật nghiệp vụ bằng bộ ca thử (*Test Suite*) bao phủ cả ca hợp lệ lẫn ca biên/lỗi.
  - **Bài 030 & 033:** RAII tự giải phóng tài nguyên khi hết phạm vi và `std::move` chuyển giao dữ liệu.
  - **Bài 036:** Định danh ổn định (*Stable ID*) và đối chiếu ID với danh mục hợp lệ.
- **Mức độ mục tiêu của Bài 037 (`Nền dùng được`):** **Chưa tự xây thư viện serialization tổng quát hay bộ phân tích JSON/XML đồ sộ.** Mục tiêu của bài là nắm chắc cách đọc/ghi một hồ sơ game nhỏ xuống ổ đĩa bằng `<fstream>` của C++20 có kiểm lỗi chặt chẽ ở mọi bước, thiết kế định dạng văn bản phẳng có dòng **`VERSION`**, kiểm tra đủ **trường bắt buộc** + **miền hợp lệ**, và đảm bảo một file thiếu/hỏng/version lạ **không bao giờ âm thầm được coi là trạng thái đúng**!
- **Đích cần đạt của Bài 037:**
  1. Giải thích được vì sao `std::ifstream` và `std::ofstream` tự động đóng file theo nguyên lý **RAII**, và vì sao khi ghi file cần kiểm tra `out.flush()` / `out.good()` trước khi báo lưu thành công.
  2. Thiết kế được một định dạng hồ sơ nhỏ (`Schema`) có dòng `VERSION`, danh sách trường bắt buộc, miền giá trị hợp lệ và lưu liên kết bằng **Stable ID** (không bao giờ ghi địa chỉ con trỏ RAM xuống file!).
  3. Xử lý rành mạch mọi tình huống thực tế: **save thường, thiếu file, file rỗng, thiếu trường bắt buộc, sai cú pháp số, ngoài miền hợp lệ, ID lạ và version lạ**.
  4. Áp dụng nguyên tắc **All-or-Nothing (*Đọc vào biến nháp trước*)**: nếu file bị lỗi ở dòng cuối cùng, dữ liệu đang sống trong RAM của người chơi không bị ghi đè dở dang!

> [!TIP]
> **Mảnh ghép trực tiếp tạo nên Thành Tựu 5 (Bài 040) và tư duy SaveGame trong Unreal Engine 5!**
> Ở **Bài 038** kế tiếp và **Bài 040 (Thành tựu 5: Hai lượt console có save)**, chính bộ `SaveProfileStore` anh học hôm nay sẽ là trái tim giữ lại nâng cấp đột biến của `Devouka` qua nhiều lần tắt mở chương trình! Và ngay cả sau này khi anh dùng `USaveGame` trong Unreal Engine 5, tư duy **"luôn đánh số `SaveVersion` để xử lý file save cũ hoặc từ chối version lạ, luôn kiểm miền dữ liệu sau khi tải lên RAM"** vẫn là kỷ luật sống còn của mọi game thương mại!

---

## Bản đồ 6 Chặng Tự Học — Bài 037

| Chặng | Phần | Trọng tâm kiến thức & kỹ thuật | Mục | Thời lượng gợi ý |
| :--- | :--- | :--- | :---: | :---: |
| **Chặng 1** | **Phần I** | Ranh giới vật lý giữa RAM và Ổ đĩa (vì sao cấm ghi con trỏ xuống file!); `ofstream`/`ifstream` dưới góc nhìn **RAII** & bộ đệm luồng; ghi có kiểm lỗi (`is_open`, `flush`, `good`); đọc từng dòng với `getline` + `istringstream` | `01 – 04` | ~25 phút |
| **Chặng 2** | **Phần II** | Thiết kế Schema phẳng `KEY VALUE` không cần thư viện phức tạp; vai trò của **`VERSION`** & tương thích ngược `v1 -> v2`; dây chuyền kiểm định 4 chốt (Version · Cú pháp · Trường bắt buộc · Miền & ID); nạp nguyên tử *All-or-Nothing* | `05 – 08` | ~25 phút |
| **Chặng 3** | **Phần III** | Thiết kế báo cáo chẩn đoán `ProfileIoReport` (`enum class` + số dòng lỗi `errorLine`); phân biệt *Thiếu file lần đầu mở game* với *File bị hỏng*; xử lý khác biệt xuống dòng Windows `\r\n` vs Linux `\n` | `09 – 12` | ~20 phút |
| **Chặng 4** | **Phần IV** | 4 bẫy File I/O kinh điển đã kiểm chứng thực tế: vòng lặp phản mẫu `while (!in.eof())` chạy thừa 1 vòng, `iss >> x` nuốt trôi `"125hacked"`, coi file rỗng `0 byte` là hồ sơ `0g` hợp lệ, và thảm họa ghi thô byte RAM của `struct` có `string`/`vector` | `13 – 16` | ~20 phút |
| **Chặng 5** | **Phần V** | **Devourer Lab:** Lab 01 chứng minh RAII đóng file, đối đầu `while (!eof)` vs `while (getline)` & bắt đuôi rác + Lab 02 project `5` file (`SaveProfileStore` hỗ trợ `VERSION 1 & 2`) đạt `16/16 PASS` trên Debug, Release & ASan | `17 – 20` | ~25 phút |
| **Chặng 6** | **Phần VI & VII** | Quy trình cùng AI chốt Schema & ma trận kiểm thử file hỏng, 8 bài tập thực chiến (truy vết bug `eof()` cộng lặp số cuối, tự thiết kế Schema, nâng cấp Version, bắt lỗi cắt cụt file, kiểm chứng file `.sav` thật) & Checklist | `21 – 22` (`Bài A – H`) | ~30 phút |

---

# CHẶNG 1 — PHẦN I. BẢN CHẤT FILE I/O GIỮA RAM VÀ Ổ ĐĨA, RAII TỰ ĐÓNG STREAM & GHI ĐỌC CÓ KIỂM LỖI

### 01. Ranh Giới Vật Lý Giữa RAM Và Ổ Đĩa: Thứ Gì Được Ghi Xuống File, Thứ Gì Tuyệt Đối Cấm Ghi?

Từ Bài 001 đến Bài 036, mọi biến `int`, `std::string`, `std::vector`, `BioHealth` hay `MyceliumItemCatalog` của chúng ta đều sống trong **RAM (*Bộ nhớ khả biến — Volatile Memory*)**:
- RAM cực nhanh (tính bằng nano-giây), nhưng **ngay khoảnh khắc cửa sổ game đóng lại, toàn bộ các ô nhớ Stack và Heap đều bị hệ điều hành thu hồi sạch trơn**.
- Để giữ lại lượng tinh thể `Theiti` đã tích lũy, cấp độ đột biến của `Devouka` và danh sách Hạch Rễ đã mở khóa cho ngày mai chơi tiếp, ta phải **chuyển dữ liệu từ cấu trúc trong RAM thành một chuỗi các ký tự/byte ghi xuống Ổ đĩa (SSD/HDD)**, và lần mở game sau lại **đọc chuỗi ký tự đó dựng ngược lại thành đối tượng trong RAM**.

Trước khi viết dòng code đầu tiên với file, anh hãy nắm thật chắc **Quy luật Vật lý Số 1 của Lưu File**:

> **TUYỆT ĐỐI KHÔNG BAO GIỜ ghi địa chỉ bộ nhớ (con trỏ `0x5060_0100`) hay chỉ số dòng tạm (`vector index`) xuống file!**
> Vì mỗi lần anh mở lại game vào ngày hôm sau, hệ điều hành sẽ cấp phát các đối tượng ở những địa chỉ RAM hoàn toàn khác! Thứ duy nhất có ý nghĩa bền vững trên ổ đĩa là **các giá trị dữ liệu thuần túy** (`int`, `bool`, chuỗi văn bản) và **các mã Định danh ổn định (*Stable ID* — Bài 036)** như `"TH-205"`, `"NODE-HEART-01"`!

---

### 02. Mở Nắp `<fstream>`: `std::ofstream` & `std::ifstream` Chính Là Ví Dụ Kinh Điển Của RAII!

Trong Bài 012 & 013, anh đã dùng cặp luồng màn hình/bàn phím `std::cout` và `std::cin` (trong `<iostream>`). Thư viện chuẩn C++ thiết kế việc đọc ghi file trong `<fstream>` dùng **y hệt các toán tử `<<`, `>>` và `std::getline` quen thuộc đó**, chỉ thay bằng hai lớp đối tượng:
- **`std::ofstream` (*Output File Stream*):** Luồng **xuất dữ liệu từ RAM ra File** trên đĩa (ghi file).
- **`std::ifstream` (*Input File Stream*):** Luồng **nhập dữ liệu từ File trên đĩa vào RAM** (đọc file).

Hãy nhìn vào cơ chế hệ điều hành bên dưới một biến `std::ifstream` hoặc `std::ofstream` để thấy **RAII (Bài 030)** tỏa sáng đẹp như thế nào:

```text
Chương trình C++ (Stack)               Bộ đệm luồng (RAM Buffer)          Hệ điều hành & Ổ đĩa SSD
┌────────────────────────┐             ┌────────────────────────┐        ┌──────────────────────────┐
│ std::ofstream out{...} │ ──ghi <<──► │ Gom đủ khối 4KB - 8KB  │ ──►    │ OS File Handle (#fd = 5) │
│ (~ofstream() tự đóng!) │             │ rồi mới xả xuống đĩa   │ flush  │  └──► devouka_save.sav   │
└────────────────────────┘             └────────────────────────┘        └──────────────────────────┘
```

1. **Khi khởi tạo (`Constructor`):** `std::ifstream in{filePath};` xin hệ điều hành mở một **File Handle** (kênh kết nối độc quyền hoặc chia sẻ tới file trên ổ đĩa).
2. **Khi kết thúc phạm vi `{ ... }` (`Destructor`):** Dù hàm đọc file chạy trơn tru tới dòng cuối hay **thoát sớm (`return`) ngay từ dòng thứ 3 vì phát hiện dữ liệu lỗi**, ngay khoảnh khắc biến `in` đi qua dấu `}`, **Destructor `~ifstream()` tự động trả lại File Handle cho hệ điều hành (tự động đóng file 100%)**!
   - Anh **không cần** (và không nên!) rải hàng chục dòng `in.close();` thủ công trước mỗi câu `return` báo lỗi — quên 1 chỗ cũng không bao giờ sợ bị kẹt khóa file (*file handle leak*) nhờ RAII!

---

### 03. Quy Trình Ghi File Có Kiểm Lỗi Chuẩn Công Nghiệp: Vì Sao Phải `out.flush()` Và Kiểm `out.good()`?

Mặc dù RAII tự đóng file giúp ta không rò rỉ tài nguyên, nhưng riêng với thao tác **Ghi file (`std::ofstream`)**, người mới rất hay mắc một lỗ hổng chết người: **Mở file không kiểm tra, ghi xong không kiểm tra xả bộ đệm mà đã vội báo cho người chơi "Đã lưu game thành công!"**

Hãy lần theo đường đi của dữ liệu trong sơ đồ ở Mục 02:
- Ghi từng chữ một xuống ổ cứng vật lý rất chậm, nên `std::ofstream` gom các dòng `out << ...` vào một **Bộ đệm RAM (*Stream Buffer*)** trước.
- Nếu thư mục lưu chưa tồn tại hoặc file đang bị khóa chỉ-đọc (*Read-Only*), lệnh mở file thất bại ngay từ đầu (`!out.is_open()`).
- Ngay cả khi mở file thành công, nếu ổ đĩa bị đầy hoặc USB bị rút ra đúng lúc ghi, lỗi chỉ lộ diện khi bộ đệm RAM thực sự **xả xuống đĩa (`out.flush()`)**! Nếu anh bỏ mặc cho Destructor `~ofstream()` tự xả lúc thoát hàm, Destructor không có kiểu trả về nên sẽ **nuốt chửng lỗi ghi thất bại trong im lặng**!

Do đó, **mẫu ghi file chuẩn 3 bước có kiểm lỗi** luôn luôn là:

```cpp
// Bước 1: Mở file (std::ios::trunc xóa sạch nội dung cũ để ghi bản mới trọn vẹn) & kiểm tra mở:
std::ofstream out{filePath, std::ios::trunc};
if (!out.is_open()) {
    return false; // Báo lỗi ngay: đường dẫn sai, thiếu quyền ghi, hoặc thư mục chưa tồn tại!
}

// Bước 2: Ghi từng dòng dữ liệu rõ ràng:
out << "VERSION 2\n";
out << "STORED_THEITI_GRAMS " << profile.storedTheitiGrams << "\n";

// Bước 3: Chủ động xả bộ đệm xuống ổ đĩa và kiểm tra cờ sức khỏe luồng TRƯỚC khi báo thành công!
out.flush();
if (!out.good()) {
    return false; // Đĩa đầy hoặc lỗi phần cứng I/O khi xả dữ liệu!
}
return true; // Tới đây mới chắc chắn 100% dữ liệu đã nằm an toàn dưới đĩa; '}' tự đóng file!
```

---

### 04. Vì Sao Đọc File Chuẩn Phải Dùng `while (std::getline(in, line))` Kết Hợp `std::istringstream`?

Khi đọc một file văn bản nhiều dòng, người mới học từ Bài 013 thường thử viết `in >> key >> value;` trực tiếp trên luồng file `in`. Cách đó chạy được với file hoàn hảo, nhưng **vỡ vụn ngay trong thực tế làm game** vì 3 lý do:
1. Toán tử `>>` nuốt luôn dấu xuống dòng `\n`, nên nó **không biết mình đang đứng ở dòng số mấy** (khi file lỗi không thể báo *"Lỗi tại dòng 4"* cho dễ sửa), và cũng không xử lý dễ dàng các dòng ghi chú `# comment` hay dòng trống!
2. Nếu một dòng viết thiếu giá trị (ví dụ dòng 3 chỉ gõ `COLONY_ID` rồi bỏ trống xuống dòng, dòng 4 là `MUTATION_TIER 2`), lệnh `in >> colonyValue` sẽ... **ăn cắp luôn chữ `"MUTATION_TIER"` ở dòng 4 lên làm tên Colony**, làm lệch dây chuyền toàn bộ phần còn lại của file!
3. Nếu một ô số bị người chơi gõ bậy thành `"125hacked"`, toán tử `>>` thông thường đọc số `125` xong bỏ lại chữ `"hacked"` cho lần đọc sau thay vì bắt lỗi ngay tại ô số đó!

**Giải pháp chuẩn mực giải quyết sạch cả 3 vấn đề trên:**
- **Tầng ngoài:** Đọc **từng dòng độc lập** bằng **`while (std::getline(in, rawLine))`** — mỗi vòng lặp tương ứng chính xác **1 dòng** (dễ dàng đếm `++lineNumber`, bỏ qua dòng trống và dòng bắt đầu bằng `#`).
- **Tầng trong:** Bọc riêng chuỗi `rawLine` đó vào một luồng chuỗi trong RAM **`std::istringstream lineStream{rawLine};`** (từ `<sstream>`), tách từ khóa và giá trị ngay trong phạm vi dòng đó, rồi dùng hàm **`TryParseStrictIntToken`** kiểm tra không còn sót một ký tự rác nào phía sau con số!

```cpp
// Hàm đọc số nguyên nghiêm ngặt: TỪ CHỐI cả "abc" lẫn số dính đuôi rác "125hacked"!
bool TryParseStrictIntToken(const std::string& token, int& outValue) {
    if (token.empty()) {
        return false;
    }
    std::istringstream iss{token};
    int parsed{0};
    char extra{'\0'};
    // 1. Phải đọc ra được một số nguyên hợp lệ, VÀ
    // 2. Thử đọc tiếp 1 ký tự nữa PHẢI THẤT BẠI (nghĩa là hết sạch chuỗi, không có đuôi rác!)
    if (!(iss >> parsed) || (iss >> extra)) {
        return false;
    }
    outValue = parsed;
    return true;
}
```

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 1:**
> 1. Nếu hàm `LoadFromFile` mở `std::ifstream in{path};` rồi ở dòng thứ 10 phát hiện `VERSION` sai nên `return` thoát hàm ngay mà không gọi `in.close()`, file đó có bị mở kẹt trên hệ điều hành không? Vì sao?
> 2. Với hàm `TryParseStrictIntToken` ở trên, truyền vào `"80"` và `"80g"` lần lượt trả về `true` hay `false`?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 1</summary>
>
> 1. **Hoàn toàn KHÔNG bị kẹt!** Vì `std::ifstream` là đối tượng tự quản **RAII**: ngay khoảnh khắc thoát hàm qua câu `return`, Destructor `~ifstream()` tự động chạy và đóng File Handle sạch sẽ với hệ điều hành!
> 2. Truyền `"80"` trả về **`true`** (`outValue = 80`); còn truyền `"80g"` trả về **`false`** vì `iss >> extra` bắt sống ký tự thừa `'g'` dính phía sau số `80`!
> </details>

---

# CHẶNG 2 — PHẦN II. ĐỊNH DẠNG NHỎ CÓ `VERSION`, TRƯỜNG BẮT BUỘC, MIỀN HỢP LỆ & NẠP NGUYÊN TỬ *ALL-OR-NOTHING*

### 05. Thiết Kế Schema Văn Bản Phẳng `KEY VALUE` (Không Cần Tự Xây Thư Viện Serialization)

Đúng với giới hạn phạm vi rất thực tế của Bài 037 (*"Anh định nghĩa schema và kết quả khi file thiếu, lỗi hoặc version lạ; chưa tự xây thư viện serialization"*), để lưu một hồ sơ tiến trình của `Devouka` chỉ có vài đến chục trường dữ liệu, anh **không cần** phải hì hục tự viết bộ đọc JSON/XML phức tạp!

Một **Schema văn bản phẳng theo từng dòng `TÊN_TRƯỜNG GIÁ_TRỊ`** vừa mất chưa tới 100 dòng C++ để kiểm định chặt như thép, vừa cho phép anh mở thẳng file `.sav` bằng Notepad hoặc VS Code trong 1 giây để nhìn tận mắt game đã lưu cái gì:

```text
# Prototype of Devourer - Devouka Save Profile
VERSION 2
COLONY_ID COLONY-DEEP-ROOT
STORED_THEITI_GRAMS 340
MUTATION_TIER 3
BIO_SHIELD_BONUS 45
PINNED_SPORE_ID TH-205
UNLOCKED_NODE NODE-HEART-01
UNLOCKED_NODE NODE-NORTH-02
```

Hãy để ý 3 quy ước thiết kế thông minh trong Schema nhỏ này:
1. **Dòng bắt đầu bằng `#` hoặc dòng trống:** Được bỏ qua như ghi chú cho con người đọc.
2. **Các trường đơn (*Single-value fields*):** `COLONY_ID`, `STORED_THEITI_GRAMS`, `MUTATION_TIER`, `BIO_SHIELD_BONUS`, `PINNED_SPORE_ID` (khi chưa ghim vật phẩm nào thì ghi rõ mã đặc biệt `"NONE"` thay vì bỏ trống!). Mỗi trường đơn chỉ được phép xuất hiện **đúng 1 lần**.
3. **Trường danh sách (*Repeated field*):** Mỗi Hạch Rễ đã mở khóa ghi trên một dòng `UNLOCKED_NODE <NodeId>` (có `0` Hạch Rễ thì không có dòng `UNLOCKED_NODE` nào; có `N` Hạch Rễ thì có `N` dòng — cực dễ đọc và không sợ rối dấu phẩy!).

---

### 06. Vì Sao Mọi Định Dạng Dữ Liệu Bền Vững Đều BẮT BUỘC Có Dòng `VERSION` Ngay Đầu Tiên?

Người mới tự làm chức năng Save lần đầu thường ghi thẳng `340`, `3`, `TH-205` xuống file mà không có dòng `VERSION`. Hai tuần sau, khi thêm tính năng mới **"Khiên sinh học cộng thêm (`bioShieldBonus`)"** vào game, toàn bộ file save cũ của người chơi trên máy... **hóa thành phế liệu hoặc đọc lệch trường làm sập game ngay lúc khởi động**!

Chỉ cần đặt quy luật cứng: **"Bản ghi dữ liệu đầu tiên của file BẮT BUỘC phải là `VERSION <SốNguyên>`"**, anh giải quyết êm đẹp cả quá khứ lẫn tương lai:

- **Tình huống 1 — Gặp file `VERSION 1` cũ trên bản game mới (`kCurrentSaveVersion = 2`):**
  Bộ đọc nhìn thấy `parsedVersion == 1` -> biết rằng ở thời điểm lưu file này chưa tồn tại trường `BIO_SHIELD_BONUS`, nên **không bắt lỗi thiếu trường đó mà giữ nguyên giá trị mặc định an toàn `bioShieldBonus = 0`**, nâng cấp mượt mà hồ sơ cũ của người chơi lên bản mới (`CA-02` trong Lab 02)!
- **Tình huống 2 — Gặp file `VERSION 2` hiện tại:**
  Bộ đọc đòi hỏi **bắt buộc phải có mặt** cả `BIO_SHIELD_BONUS`! Nếu file ghi `VERSION 2` mà lại thiếu `BIO_SHIELD_BONUS`, chắc chắn file đã bị cắt cụt giữa chừng -> chặn lại báo `MissingRequiredField` (`CA-07`)!
- **Tình huống 3 — Gặp `VERSION` lạ (`VERSION 0`, `VERSION -1`, hoặc `VERSION 99` mang từ bản game tương lai về bản game cũ):**
  Bộ đọc kiểm tra `parsedVersion < 1 || parsedVersion > 2` ngay ở dòng đầu tiên -> **dừng đọc ngay lập tức**, trả về `UnsupportedVersion` rõ ràng thay vì cố ép đọc những trường mà code hiện tại chưa hề biết mặt (`CA-06`)!

---

### 07. Dây Chuyền Kiểm Định 4 Chốt (*4-Gate Validation*): Xem Mọi File Trên Đĩa Là *Untrusted Input*!

Một nguyên tắc an toàn cốt lõi của kỹ nghệ phần mềm: **Dữ liệu nằm trên ổ đĩa người dùng KHÔNG BAO GIỜ được mặc định là đáng tin cậy!** File save có thể bị cắt đứt một nửa vì mất điện đúng lúc lưu, bị lỗi đồng bộ đám mây, hoặc bị chính người chơi tò mò mở Notepad gõ `STORED_THEITI_GRAMS -999999` hay `PINNED_SPORE_ID ID-BẬY-BẠ`.

Để đạt chuẩn nghiệm thu *"file không hợp lệ không âm thầm được coi là trạng thái đúng"*, bộ đọc `LoadFromFile` cho dữ liệu đi qua đúng **4 Chốt Kiểm Định** tuần tự:

```mermaid
flowchart TD
    F["File trên ổ đĩa (.sav)"] --> G1["Chốt 1: Mở được file VÀ dòng dữ liệu đầu tiên là VERSION hợp lệ (1..2)"]
    G1 --> G2["Chốt 2: Cú pháp từng dòng đúng KEY VALUE, số nguyên sạch 100%, không lặp trường đơn, không có KEY lạ"]
    G2 --> G3["Chốt 3: Sau khi đọc hết file, kiểm đủ 100% các TRƯỜNG BẮT BUỘC của Version đó (chặn file rỗng / cắt cụt)"]
    G3 --> G4["Chốt 4: Kiểm MIỀN HỢP LỆ (0..50000g, Tier 1..5) & đối chiếu PINNED_SPORE_ID có trong Danh mục (Bài 036)"]
    G4 --> Commit["Đậu cả 4 chốt -> std::move(staging) vào outProfile!"]
```

Hãy chú ý vì sao **Chốt 3 (Kiểm đủ Trường Bắt Buộc bằng các cờ `bool seen...`)** cực kỳ quan trọng:
- Nếu một bộ đọc ẩu chỉ khởi tạo `DevoukaSaveProfile temp{};` (mặc định `0g, tier 1`) rồi chạy vòng lặp `while (getline)` mà không kiểm các cờ `seenVersion`, `seenColonyId`, `seenTheitiGrams`... thì khi gặp **một file trắng tinh `0 byte`** hoặc **một file bị cắt đứt mất nửa dưới**, vòng lặp chạy `0` vòng và... báo `return true`! Người chơi đang có `5.000g` bỗng nhiên bị game tưởng file trắng là một hồ sơ hợp lệ `0g` rồi lưu đè mất sạch tiến trình!
- Nhờ bộ cờ `seenVersion`, `seenColonyId`, `seenTheitiGrams`, `seenMutationTier`, `seenPinnedSpore` (và `seenBioShieldBonus` khi `version >= 2`), bất kỳ file trắng hay file thiếu dù chỉ 1 trường bắt buộc nào cũng bị chặn đứng 100%!

---

### 08. Kỷ Luật Vàng *All-or-Nothing* (*Nạp Nguyên Tử Bằng Biến Nháp + `std::move`*): Bảo Vệ Dữ Liệu Đang Sống Trong RAM!

Giả sử người chơi đang chơi dở trong RAM với hồ sơ `activeProfile` có `500g Theiti`, bấm nút "Tải lại file Save" nhưng file Save đó bị hỏng ở **dòng thứ 6**.
- **Code sai lầm phổ biến:** Sửa trực tiếp từng dòng đọc được vào tham chiếu `outProfile` (`outProfile.colonyId = ...; outProfile.storedTheitiGrams = ...;`). Khi tới dòng 6 phát hiện lỗi và `return Error`, biến `activeProfile` trong RAM đã bị **ghi đè nát bét một nửa cũ, một nửa mới (*Half-Mutated Corrupted State*)**!
- **Code chuẩn công nghiệp (kết hợp Bài 033):**
  1. Tạo một biến nháp cục bộ `DevoukaSaveProfile staging{};` trên Stack.
  2. Mọi bước đọc và kiểm tra ở cả 4 Chốt đều chỉ thao tác trên `staging`. Nếu thất bại ở bất kỳ dòng nào, thoát hàm ngay -> `staging` tự hủy, còn **`outProfile` bên ngoài chưa hề bị chạm vào dù chỉ 1 bit**!
  3. Chỉ ở dòng cuối cùng khi đã vượt qua cả 4 Chốt kiểm định, ta mới chốt giao dịch bằng một phép sang tên **`outProfile = std::move(staging);`** (`O(1)`, nhanh tức thì và an toàn tuyệt đối!).

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 2:**
> File save có nội dung:
> ```text
> VERSION 2
> COLONY_ID COLONY-ALPHA
> STORED_THEITI_GRAMS 200
> ```
> (rồi hết file do cúp điện lúc đang lưu).
> 1. File này bị chặn ở **Chốt kiểm định số mấy** trong 4 Chốt trên?
> 2. Nhờ kỹ thuật đọc vào biến nháp `staging`, giá trị của `outProfile` mà người gọi truyền vào sẽ thay đổi thế nào sau lời gọi thất bại này?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 2</summary>
>
> 1. Bị chặn ngay tại **Chốt 3 (`MissingRequiredField` — Thiếu trường bắt buộc)** vì mới có `COLONY_ID` và `STORED_THEITI_GRAMS`, còn thiếu `MUTATION_TIER`, `BIO_SHIELD_BONUS` và `PINNED_SPORE_ID`!
> 2. **`outProfile` giữ nguyên vẹn 100% trạng thái cũ trước khi gọi hàm**, không bị dính `COLONY-ALPHA` hay `200g` dở dang!
> </details>

---

# CHẶNG 3 — PHẦN III. CHẨN ĐOÁN LỖI BẰNG `enum class` + SỐ DÒNG & XỬ LÝ KHÁC BIỆT NỀN TẢNG WINDOWS / LINUX

### 09. Trả Về `ProfileIoReport` Giàu Ngữ Nghĩa Thay Vì Một Chữ `bool` Câm Lặng

Nếu hàm `LoadFromFile` chỉ trả về `bool` (`true` / `false`), đến lúc hàm trả về `false`, code bên ngoài hoàn toàn mù tịt không biết nên phản ứng thế nào:
- Nếu `false` là vì **File chưa tồn tại (`FileOpenFailed`)** khi người chơi vừa cài game mở lên lần đầu tiên: đây **KHÔNG phải lỗi hỏng dữ liệu**, game chỉ cần êm ái tạo hồ sơ mới tinh cho người chơi bắt đầu!
- Ngược lại, nếu `false` là vì **`UnsupportedVersion`** (file save từ bản game mới hơn) hoặc **`MalformedLineSyntax` / `OutOfDomainRange`** (file save đã có nhưng bị hỏng): game **PHẢI hiện cảnh báo rõ ràng** và **KHÔNG tự động ghi đè file mới xóa mất file cũ của người chơi**!

Chính vì thế, kết hợp kiến thức `struct` (Bài 019) và `enum class` (Bài 020), ta thiết kế gói báo cáo kết quả đọc/ghi chuẩn mực:

```cpp
enum class ProfileIoStatus {
    Ok = 0,
    FileOpenFailed,         // Thiếu file hoặc không có quyền mở
    WriteFlushFailed,       // Lỗi ổ đĩa khi xả dữ liệu lúc ghi
    EmptyOrMissingVersion,  // File rỗng 0 byte hoặc dòng dữ liệu đầu không phải VERSION
    UnsupportedVersion,     // VERSION ngoài khoảng hỗ trợ [1, 2]
    MalformedLineSyntax,    // Cú pháp dòng sai, KEY lạ, hoặc số dính chữ rác
    DuplicateSingleField,   // Trường đơn bị khai báo lặp 2 lần
    MissingRequiredField,   // File bị cắt cụt thiếu trường bắt buộc
    OutOfDomainRange,       // Số âm, vượt trần cho phép, hoặc ID rỗng/chứa khoảng trắng
    UnknownCatalogId        // Mã Stable ID không tồn tại trong danh mục vật phẩm
};

struct ProfileIoReport {
    ProfileIoStatus status{ProfileIoStatus::Ok};
    int errorLine{0};              // Chính xác dòng số mấy trong file bị lỗi!
    std::string message{"OK"};     // Mô tả chi tiết phục vụ Log (Bài 023)

    bool Succeeded() const { return status == ProfileIoStatus::Ok; }
};
```

Kèm theo `int errorLine`, khi test hoặc khi sửa tay file cấu hình mà lỡ gõ nhầm ở dòng 14, log in ra ngay `Line 14: Invalid int for STORED_THEITI_GRAMS` — tiết kiệm hàng giờ mò kim đáy bể!

---

### 10. Kiểm Tra Miền Hợp Lệ Ở Cả Hai Chiều: Đọc Vào Phải Kiểm, Ghi Ra Cũng Phải Kiểm!

Một điểm tinh tế rất ít người mới để ý: hàm kiểm miền `ValidateProfileDomain(profile, ...)` nên được gọi ở **cả chiều Đọc (`LoadFromFile`) lẫn chiều Ghi (`SaveToFile`)**!
- **Ở chiều Đọc:** Bảo vệ RAM không nhận dữ liệu bẩn từ ổ đĩa.
- **Ở chiều Ghi (`CA-15` trong Lab 02):** Giả sử trong RAM đang có một file save tốt trên ổ đĩa, nhưng một bug logic tạm thời làm `storedTheitiGrams` bị âm `-10`. Nếu `SaveToFile` kiểm miền ngay trước khi mở `std::ofstream(filePath, std::ios::trunc)` và từ chối mở file khi dữ liệu RAM đang vỡ bất biến, anh **cứu sống được file save tốt đang nằm trên ổ đĩa** không bị lệnh `std::ios::trunc` xóa trắng oan uổng! *(Trong các hệ thống lớn hơn hoặc Bài 040, người ta còn hay ghi ra `save.sav.tmp` kiểm `good()` xong mới đổi tên đè sang `save.sav` để chống cúp điện giữa chừng!).*

---

### 11. Xử Lý Êm Thắm Khác Biệt Ký Tự Xuống Dòng Giữa Windows (`\r\n`) Và Linux/macOS (`\n`)

Anh làm việc chính trên **Windows & Visual Studio**, đồng thời đưa code lên **GitHub / Cloud Linux**. Có một khác biệt nhỏ giữa hai hệ điều hành rất hay làm gãy bộ đọc file C++ của người mới:
- Trên Linux / macOS, cuối mỗi dòng chỉ có 1 ký tự **`\n`** (*LF — Line Feed*).
- Trên Windows (ví dụ khi người chơi mở file `.sav` bằng Notepad sửa rồi bấm Save), cuối mỗi dòng có **2 ký tự `\r\n`** (*CRLF — Carriage Return + Line Feed*).
- Khi `std::getline(in, rawLine)` đọc một file kiểu Windows trên môi trường mở nhị phân hoặc trên Linux, nó cắt bỏ `\n` nhưng **để sót lại ký tự ẩn `\r` dính ở cuối chuỗi `rawLine`**! Nếu không cắt bỏ `\r` và khoảng trắng thừa ở hai đầu dòng, mã `"TH-205\r"` sẽ không bao giờ khớp với `"TH-205"` trong `unordered_map` (`"TH-205\r" != "TH-205"`)!

Chỉ cần một hàm `TrimLineInPlace(rawLine)` nhỏ gọn gọt sạch cả `' '`, `'\t'` và `'\r'` ở đầu/cuối dòng ngay sau `std::getline`, file save của anh mang từ Windows sang Linux hay từ Linux về Windows đều đọc chuẩn xác 100% (`CA-14` trong Lab 02 kiểm chứng trực tiếp file `\r\n` này!).

---

### 12. Bảng Tổng Hợp Ma Trận Xử Lý Các Tình Huống File Save Thực Tế

| Tình huống file thực tế | Mã `ProfileIoStatus` trả về | Biến `outProfile` trong RAM | Hành động đúng của tầng Gameplay |
| :--- | :--- | :--- | :--- |
| File chuẩn `VERSION 2` đủ trường, đúng miền | `Ok` | Nhận hồ sơ mới qua `std::move` | Vào game với dữ liệu đã tải. |
| File cũ `VERSION 1` thiếu trường mới của `v2` | `Ok` | Nhận hồ sơ `v1` + trường mới mang mặc định an toàn | Tải mượt, lần lưu kế tiếp tự nâng lên `VERSION 2`. |
| Chưa có file save (lần đầu mở game) | `FileOpenFailed` | Giữ nguyên trạng thái cũ/mặc định | Khởi tạo hồ sơ người chơi mới (New Game). |
| File trắng `0 byte` hoặc thiếu dòng `VERSION` | `EmptyOrMissingVersion` | **Giữ nguyên 100%, không sửa!** | Báo lỗi file hỏng, không âm thầm coi là `0g`! |
| File từ bản game mới hơn (`VERSION 99`) | `UnsupportedVersion` | **Giữ nguyên 100%, không sửa!** | Báo cần cập nhật game, cấm lưu đè làm mất file `v99`! |
| Thiếu trường, chữ ở ô số, âm/vượt trần, ID lạ | `MissingRequiredField` / `Malformed...` / `OutOfDomain...` / `UnknownCatalogId` | **Giữ nguyên 100%, không sửa!** | Ghi log kèm `errorLine`, từ chối nạp dữ liệu bẩn. |

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 3:**
> Vì sao một file save có dòng `PINNED_SPORE_ID TH-205\r` (tạo trên Windows Notepad) nếu không gọt bỏ ký tự `\r` sẽ bị bộ kiểm tra Danh mục vật phẩm đánh trượt dù `"TH-205"` có thật trong danh mục?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 3</summary>
>
> - Bởi vì chuỗi `"TH-205\r"` dài **7 ký tự** (có ký tự điều khiển mã ASCII `13` ẩn ở cuối), trong khi khóa trong danh mục `"TH-205"` dài **6 ký tự** -> hàm băm `std::hash<std::string>` ra hai con số hoàn toàn khác nhau khiến `validSporeCatalog.contains(...)` trả về `false`! Gọt sạch `\r` và khoảng trắng ngay sau `std::getline` giúp miễn nhiễm hoàn toàn lỗi đa nền tảng này.
> </details>

---

# CHẶNG 4 — PHẦN IV. TRƯỜNG HỢP BIÊN & 4 BẪY ĐỌC GHI FILE KINH ĐIỂN ĐÃ KIỂM CHỨNG THỰC TẾ

Khi làm việc với File I/O trong C++, những lỗi nguy hiểm nhất thường **không báo lỗi lúc biên dịch**, mà âm thầm cộng sai số liệu hoặc nuốt trôi file hỏng lúc chạy! Dưới đây là **4 cái bẫy kinh điển nhất** đã được em chạy thực nghiệm kiểm chứng để anh nhận diện ngay từ xa.

---

### 13. Bẫy 1 — Vòng Lặp Phản Mẫu `while (!in.eof())` Làm Nhân Đôi Dòng Cuối Cùng!

Đây là lỗi phổ biến số 1 trong các giáo trình C++ cũ kỹ trên mạng (và cả code do AI học từ nguồn cũ sinh ra!). Hãy nhìn đoạn code đọc file có đúng 2 dòng (`"TH-101 25\n"` và `"TH-205 40\n"`):

```cpp
// PHẢN MẪU SAI LẦM KINH ĐIỂN:
int buggySum{0};
std::string id{};
int grams{0};
while (!in.eof()) {
    in >> id >> grams; // Lần lặp thứ 3 đọc thất bại, nhưng 'grams' VẪN GIỮ SỐ 40 CŨ!
    buggySum += grams; // Cộng bồi thêm 40 lần nữa -> 25 + 40 + 40 = 105g (SAI!)
}
```

**Vì sao `while (!in.eof())` luôn chạy thừa 1 vòng ma ở cuối file?**
- Cờ `eofbit` (*End-Of-File*) của C++ **KHÔNG tự bật lên** khi con trỏ đọc vừa đọc xong số `40` ở dòng thứ 2 (vì phía sau số `40` vẫn còn ký tự xuống dòng `\n`, luồng chưa hề va đầu vào vách kết thúc file!).
- Bởi vậy ở cuối vòng lặp thứ 2, `!in.eof()` vẫn là **`true`** -> vòng lặp lao vào **lần lặp thứ 3**!
- Ở lần lặp thứ 3, lệnh `in >> id >> grams;` cố đọc qua khỏi `\n`, va vào cuối file và **thất bại** (lúc này `eofbit` và `failbit` mới bật lên!). Nhưng vì không ai kiểm tra xem lệnh đọc vừa rồi có thành công hay không, chương trình thản nhiên chạy tiếp dòng `buggySum += grams;` với giá trị `grams = 40` còn sót lại từ vòng 2, biến tổng `65g` thành **`105g`**!

**Quy tắc vàng suốt đời trong C++:** **KHÔNG BAO GIỜ viết `while (!in.eof())`!** Hãy đặt chính phép đọc vào trong điều kiện `while`:
- Đọc theo dòng: **`while (std::getline(in, line))`**
- Đọc theo cặp token đơn giản: **`while (in >> id >> grams)`**
*(Khi phép đọc chạm cuối file hoặc gặp dữ liệu hỏng, biểu thức luồng tự động chuyển về `false` và dừng vòng lặp ngay lập tức trước khi chạy thân vòng lặp!)*

---

### 14. Bẫy 2 — Tin Tưởng `iss >> parsed` Mà Quên Kiểm Đuôi Rác Khiến `"120hacked"` Lọt Qua Cửa!

Nếu anh chỉ viết:
```cpp
std::istringstream iss{"120hacked"};
int grams{0};
if (iss >> grams) { /* VẪN TRẢ VỀ TRUE VỚI grams = 120! */ }
```
Toán tử `>>` của C++ đọc từ trái sang phải gặp `'1'`, `'2'`, `'0'` liền dừng lại ngay trước chữ `'h'`, nạp `120` vào `grams` và báo thành công! Một file bị hỏng nhị phân dính chữ rác vào sau con số sẽ âm thầm lọt qua mà không ai hay biết.
- **Cách khóa chặt:** Luôn đi qua hàm `TryParseStrictIntToken` (`!(iss >> parsed) || (iss >> extra)`): hễ phía sau con số còn dính bất kỳ ký tự nào chưa đọc hết là đánh trượt `MalformedLineSyntax` ngay tại dòng đó (`CA-08` trong Lab 02)!

---

### 15. Bẫy 3 — Mở `std::ofstream` Với `std::ios::trunc` Trước Khi Kiểm Dữ Liệu Hoặc Coi File Rỗng Là Đúng!

Có hai tai nạn mất dữ liệu rất đau xót ở chiều mở file:
1. **Ở chiều Đọc:** File save bị lỗi đồng bộ biến thành file trắng `0 byte`. Nếu bộ đọc không có cờ `seenVersion` và các cờ `seen...` cho từng trường bắt buộc, vòng lặp `while (std::getline(in, line))` không chạy vòng nào rồi rơi thẳng xuống cuối hàm trả về `Ok` với một `struct` rỗng `0g`!
2. **Ở chiều Ghi:** Ngay khoảnh khắc dòng `std::ofstream out{filePath, std::ios::trunc};` thực thi, hệ điều hành **cắt cụt file cũ trên đĩa về `0 byte` ngay lập tức**! Bởi vậy, nếu hồ sơ trong RAM cần kiểm tra tính hợp lệ (`ValidateProfileDomain`), anh **phải kiểm tra xong xuôi TRƯỚC dòng mở `std::ofstream`** (`CA-15` trong Lab 02)!

---

### 16. Bẫy 4 — Thảm Họa Ghi Thô Cục RAM `out.write(reinterpret_cast<const char*>(&profile), sizeof(profile))`!

Một số đoạn code C cũ trên mạng dạy cách "lưu nhanh cả `struct` xuống file nhị phân chỉ bằng 1 dòng `out.write((char*)&profile, sizeof(profile))`".

Cách làm thô bạo đó **CHỈ không nổ** với các `struct` C thuần túy toàn `int`/`float`, và sẽ gây **thảm họa sập bộ nhớ 100%** ngay khi `struct` của anh chứa `std::string`, `std::vector`, hoặc `std::unique_ptr` (như `DevoukaSaveProfile` của chúng ta)!
- **Giải thích từ gốc bộ nhớ (Bài 033):** Bên trong biến `profile` trên Stack, thành viên `std::vector<std::string> unlockedNodeIds` chỉ là **`24 bytes` chứa 3 con trỏ địa chỉ Heap** (ví dụ `0x5060_0100`). Bản thân các chuỗi `"NODE-HEART-01"` nằm tít trên Heap chứ không nằm trong `sizeof(profile)`!
- Nếu anh dùng `out.write` chụp thô `sizeof(profile)` byte xuống đĩa, thứ nằm trong file chỉ là con số địa chỉ vô nghĩa `0x5060_0100`. Lần sau mở game đọc ngược con số `0x5060_0100` đó đắp đè vào biến `std::vector` mới, ngay khi chạy hoặc khi Destructor `~vector()` gọi `delete[] 0x5060_0100`, chương trình **nổ tung Heap Corruption / Segmentation Fault ngay lập tức**!
- **Chân lý:** Luôn tuần tự hóa (*serialize*) rõ ràng **từng trường giá trị và từng phần tử danh sách** ra định dạng có cấu trúc và có `VERSION`!

> 🧩 **Trạm tự kiểm 30 giây — Chốt Chặng 4:**
> Vì sao không bao giờ được dùng `out.write(reinterpret_cast<const char*>(&vec), sizeof(vec))` để lưu một `std::vector<std::string>` xuống ổ đĩa?
>
> <details>
> <summary>👉 Bấm để đối chiếu đáp án Chặng 4</summary>
>
> - Bởi vì `sizeof(vec)` chỉ là `24 bytes` vỏ trên Stack chứa **3 địa chỉ con trỏ trỏ tới Heap**, hoàn toàn không chứa nội dung các phần tử thật nằm trên Heap! Ghi địa chỉ RAM xuống đĩa rồi lần chạy sau nạp lại sẽ tạo ra các con trỏ hoang (*wild/dangling pointers*) gây crash và hỏng Heap ngay lập tức.
> </details>

---

# CHẶNG 5 — PHẦN V. DEVOURER LAB: THỰC NGHIỆM RAII STREAM, BẪY `eof()` & HỆ THỐNG HỒ SƠ CÓ VERSION `SaveProfileStore` (16/16 PASS)

Toàn bộ mã nguồn của cả 2 bài Lab dưới đây là **100% Standard C++20 thuần túy**, đầy đủ từng dòng không lược bỏ, đã biên dịch sạch với `-std=c++20 -Wall -Wextra -Wpedantic -Werror` và chạy kiểm chứng đầu ra khớp 100% trên cả **3 chế độ**: **Debug (`-g`)**, **Release (`-O2 -DNDEBUG`)**, và **ASan + UBSan + LSan (`-fsanitize=address,undefined -D_GLIBCXX_ASSERTIONS`)** (`0` lỗi bộ nhớ, `0` rò rỉ file hay Heap)!

---

### 17. Lab 01 (1 File Độc Lập): Ghi Đọc Có Kiểm Lỗi Với RAII, Chứng Minh Bẫy `while (!in.eof())` & Bắt Đuôi Rác `"150xyz"`

#### Mã nguồn hoàn chỉnh: `poa37_lab1_raii_fstream_and_eof_trap_demo.cpp`

```cpp
// poa37_lab1_raii_fstream_and_eof_trap_demo.cpp
// Lab 01 - Bai 037: Ghi/doc file co kiem loi voi std::ofstream & std::ifstream (RAII tu dong file),
// chung minh bay kinh dien while (!in.eof()), va ham doc so nghiem ngat bat duoi rac "125xyz"!
#include <cstdio>
#include <fstream>
#include <iostream>
#include <sstream>
#include <string>

// Cat bo ky tu '\r' cuoi dong (phong truong hop file save tao tren Windows CRLF doc tren Linux):
void StripTrailingCarriageReturn(std::string& line) {
    if (!line.empty() && line.back() == '\r') {
        line.pop_back();
    }
}

// Doc so nguyen nghiem ngat: TU CHOI ca chuoi "abc" lan chuoi co duoi rac nhu "125xyz"!
bool TryParseStrictInt(const std::string& token, int& outValue) {
    if (token.empty()) {
        return false;
    }
    std::istringstream iss{token};
    int parsed{0};
    char leftover{'\0'};
    if (!(iss >> parsed)) {
        return false; // Khong doc duoc so
    }
    if (iss >> leftover) {
        return false; // Con ky tu rac dinh phia sau con so!
    }
    outValue = parsed;
    return true;
}

int main() {
    const std::string tempFilePath{"poa37_lab1_temp_node.sav"};

    std::cout << "=== CANH 1: Ghi file co kiem loi & RAII tu dong dong ofstream khi het scope ===\n";
    {
        std::ofstream out{tempFilePath};
        if (!out.is_open()) {
            std::cout << "  [LOI] Khong mo duoc file de ghi!\n";
            return 1;
        }
        out << "NODE-HEART-01 150\n";
        out << "NODE-NORTH-02 95\n";
        out.flush(); // Xa bo dem xuong dia de kiem loi ghi that su truoc khi bao thanh cong!
        std::cout << "  Ghi 2 dong & flush thanh cong? "
                  << (out.good() ? "DUNG" : "SAI") << "\n";
    } // <-- Destructor ~ofstream() TU DONG dong file handle ngay tai dau '}' nay (RAII)!

    std::cout << "\n=== CANH 2: Doi dau truc tiep while (!in.eof()) vs while (std::getline) ===\n";
    {
        // (2a) PHAN MAU SAI: while (!badIn.eof()) bi chay THUA 1 vong o cuoi file!
        std::ifstream badIn{tempFilePath};
        int badLoopIterations{0};
        while (!badIn.eof()) {
            std::string line{};
            std::getline(badIn, line);
            ++badLoopIterations; // Dem ca lan getline that bai o cuoi file!
        }

        // (2b) CHUAN VANG C++: dat std::getline ngay trong dieu kien while!
        std::ifstream goodIn{tempFilePath};
        int goodLoopIterations{0};
        std::string line{};
        while (std::getline(goodIn, line)) {
            StripTrailingCarriageReturn(line);
            ++goodLoopIterations;
        }

        std::cout << "  File co DUNG 2 dong, nhung:\n";
        std::cout << "    [SAI]  while (!in.eof())           chay " << badLoopIterations << " vong (du 1 vong rac!)\n";
        std::cout << "    [DUNG] while (std::getline(in, l)) chay " << goodLoopIterations << " vong chuan xac!\n";
    }

    std::cout << "\n=== CANH 3: Kiem tra TryParseStrictInt bat duoi rac va ky tu la ===\n";
    int valA{-1};
    int valB{-1};
    int valC{-1};
    const bool okClean{TryParseStrictInt("150", valA)};
    const bool okTrailingGarbage{TryParseStrictInt("150xyz", valB)};
    const bool okLetters{TryParseStrictInt("NaN", valC)};

    std::cout << "  Parse \"150\"    -> ok=" << (okClean ? "true" : "false")
              << ", val=" << valA << "\n";
    std::cout << "  Parse \"150xyz\" -> ok=" << (okTrailingGarbage ? "true" : "false")
              << " (Bat song duoi rac!)\n";
    std::cout << "  Parse \"NaN\"    -> ok=" << (okLetters ? "true" : "false")
              << " (Bat song chuoi khong phai so!)\n";

    std::remove(tempFilePath.c_str());
    return 0;
}
```

---

### 18. Lệnh Biên Dịch & Kết Quả Thực Thi Đã Kiểm Chứng Của Lab 01

#### Lệnh biên dịch & chạy

```bash
# Trên Linux / macOS (GCC hoặc Clang):
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -O2 \
    poa37_lab1_raii_fstream_and_eof_trap_demo.cpp -o poa37_lab1
./poa37_lab1

# Trên Windows (Visual Studio 2022 Developer Command Prompt):
cl /EHsc /std:c++20 /W4 /WX poa37_lab1_raii_fstream_and_eof_trap_demo.cpp
poa37_lab1.exe
```

#### Kết quả chạy thực tế (đồng nhất 100% trên Debug, Release & ASan+LSan)

```text
=== CANH 1: Ghi file co kiem loi & RAII tu dong dong ofstream khi het scope ===
  Ghi 2 dong & flush thanh cong? DUNG

=== CANH 2: Doi dau truc tiep while (!in.eof()) vs while (std::getline) ===
  File co DUNG 2 dong, nhung:
    [SAI]  while (!in.eof())           chay 3 vong (du 1 vong rac!)
    [DUNG] while (std::getline(in, l)) chay 2 vong chuan xac!

=== CANH 3: Kiem tra TryParseStrictInt bat duoi rac va ky tu la ===
  Parse "150"    -> ok=true, val=150
  Parse "150xyz" -> ok=false (Bat song duoi rac!)
  Parse "NaN"    -> ok=false (Bat song chuoi khong phai so!)
```

---

### 19. Lab 02 (Project 5 File Chuẩn Công Nghiệp): Hồ Sơ Lưu Trữ Hạch Rễ Có Version & Kiểm Định 4 Chốt `SaveProfileStore`

Trong Lab 02, ta xây dựng trọn vẹn module đọc/ghi hồ sơ `DevoukaSaveProfile` phục vụ trực tiếp cho cột mốc Thành tựu 5 sắp tới:
- Hỗ trợ ghi chuẩn ở **`VERSION 2`**, đọc tương thích ngược cả **`VERSION 1`** cũ lẫn **`VERSION 2`** mới, và từ chối sạch mọi **`VERSION` lạ** (`0`, `99`...).
- Kiểm định chặt chẽ **100% trường bắt buộc**, cấm lặp trường đơn, bắt đuôi rác số nguyên, kiểm miền giá trị (`storedTheitiGrams` trong `[0, 50000]`, `mutationTier` trong `[1, 5]`, `bioShieldBonus` trong `[0, 200]`), đối chiếu `pinnedSporeId` với tập danh mục hợp lệ (`std::unordered_set<std::string>`), xử lý trơn tru file Windows `\r\n`, và bảo vệ tuyệt đối biến `outProfile` trong RAM theo kỷ luật **All-or-Nothing**!

```mermaid
classDiagram
    class DevoukaSaveProfile {
        +string colonyId
        +int storedTheitiGrams
        +int mutationTier
        +int bioShieldBonus
        +string pinnedSporeId
        +vector~string~ unlockedNodeIds
    }
    class ProfileIoReport {
        +ProfileIoStatus status
        +int errorLine
        +string message
        +Succeeded() bool
    }
    class SaveProfileStore {
        +SaveToFile(filePath, profile) ProfileIoReport
        +LoadFromFile(filePath, outProfile, validCatalog) ProfileIoReport
        +ValidateProfileDomain(profile, validCatalog, outStatus, outDetail) bool
    }
    SaveProfileStore ..> DevoukaSaveProfile : "Reads / Writes (VERSION 1 and 2)"
    SaveProfileStore ..> ProfileIoReport : "Returns detailed line diagnostic"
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

#### File 3/5: `save_profile.h`

```cpp
#pragma once

#include <string>
#include <unordered_set>
#include <vector>

// Ho so tien trinh Hach Re luu xuong o dia (chi chua gia tri va Stable ID, 0 con tro RAM!):
struct DevoukaSaveProfile {
    std::string colonyId{"COLONY-DEFAULT"};
    int storedTheitiGrams{0};
    int mutationTier{1};
    int bioShieldBonus{0};          // Truong moi them tu VERSION 2 (VERSION 1 mac dinh = 0!)
    std::string pinnedSporeId{"NONE"};
    std::vector<std::string> unlockedNodeIds{};
};

enum class ProfileIoStatus {
    Ok = 0,
    FileOpenFailed,
    WriteFlushFailed,
    EmptyOrMissingVersion,
    UnsupportedVersion,
    MalformedLineSyntax,
    DuplicateSingleField,
    MissingRequiredField,
    OutOfDomainRange,
    UnknownCatalogId
};

struct ProfileIoReport {
    ProfileIoStatus status{ProfileIoStatus::Ok};
    int errorLine{0};
    std::string message{"OK"};

    bool Succeeded() const { return status == ProfileIoStatus::Ok; }
};

// ============================================================================
// BO DOC / GHI HO SO CO VERSION & KIEM DINH 4 CHOT (SaveProfileStore)
// - Khong dung thu vien serialization phuc tap; dung schema text KEY VALUE ro rang.
// - Ho tro GHI o VERSION 2 (hien tai) va DOC tuong thich ca VERSION 1 lan VERSION 2.
// - Dam bao All-or-Nothing: neu file loi o bat ky dong nao, bien 'outProfile'
//   dang song trong RAM cua nguoi goi duoc giu NGUYEN VEN 100%!
// ============================================================================
class SaveProfileStore {
public:
    static constexpr int kMinSupportedVersion{1};
    static constexpr int kCurrentSaveVersion{2};
    static constexpr int kMaxTheitiGrams{50000};
    static constexpr int kMinMutationTier{1};
    static constexpr int kMaxMutationTier{5};
    static constexpr int kMaxBioShieldBonus{200};

    // Ghi ho so xuong file o dinh dang VERSION 2 (kiem mien du lieu truoc khi ghi + kiem flush!)
    static ProfileIoReport SaveToFile(
        const std::string& filePath,
        const DevoukaSaveProfile& profile);

    // Doc ho so tu file voi kiem tra Version, Truong bat buoc, Mien hop le va Danh muc Stable ID
    // (Neu truyen validSporeCatalog rong thi chi kiem cu phap/mien; neu co phan tu thi bat buoc
    //  pinnedSporeId == "NONE" hoac nam trong validSporeCatalog!)
    static ProfileIoReport LoadFromFile(
        const std::string& filePath,
        DevoukaSaveProfile& outProfile,
        const std::unordered_set<std::string>& validSporeCatalog = {});

    static bool ValidateProfileDomain(
        const DevoukaSaveProfile& profile,
        const std::unordered_set<std::string>& validSporeCatalog,
        ProfileIoStatus& outErrorStatus,
        std::string& outErrorDetail);
};
```

#### File 4/5: `save_profile.cpp`

```cpp
#include "save_profile.h"

#include <algorithm>
#include <cctype>
#include <fstream>
#include <sstream>
#include <utility>

namespace {

void TrimLineInPlace(std::string& s) {
    while (!s.empty() && (s.back() == '\r' || s.back() == ' ' || s.back() == '\t')) {
        s.pop_back();
    }
    std::size_t start{0};
    while (start < s.size() && (s[start] == ' ' || s[start] == '\t')) {
        ++start;
    }
    if (start > 0) {
        s.erase(0, start);
    }
}

bool ContainsWhitespace(const std::string& token) {
    for (unsigned char ch : token) {
        if (std::isspace(ch) != 0) {
            return true;
        }
    }
    return false;
}

bool TryParseStrictIntToken(const std::string& token, int& outValue) {
    if (token.empty()) {
        return false;
    }
    std::istringstream iss{token};
    int parsed{0};
    char extra{'\0'};
    if (!(iss >> parsed) || (iss >> extra)) {
        return false;
    }
    outValue = parsed;
    return true;
}

bool TryReadSingleTokenValue(std::istringstream& lineStream, std::string& outToken) {
    std::string token{};
    std::string trailing{};
    if (!(lineStream >> token)) {
        return false;
    }
    if (lineStream >> trailing) {
        return false; // Co nhieu hon 1 gia tri tren dong don -> sai cu phap schema!
    }
    outToken = std::move(token);
    return true;
}

}  // namespace

bool SaveProfileStore::ValidateProfileDomain(
    const DevoukaSaveProfile& profile,
    const std::unordered_set<std::string>& validSporeCatalog,
    ProfileIoStatus& outErrorStatus,
    std::string& outErrorDetail) {
    if (profile.colonyId.empty() || ContainsWhitespace(profile.colonyId)) {
        outErrorStatus = ProfileIoStatus::OutOfDomainRange;
        outErrorDetail = "colonyId empty or contains whitespace";
        return false;
    }
    if (profile.storedTheitiGrams < 0 || profile.storedTheitiGrams > kMaxTheitiGrams) {
        outErrorStatus = ProfileIoStatus::OutOfDomainRange;
        outErrorDetail = "storedTheitiGrams out of [0, 50000]";
        return false;
    }
    if (profile.mutationTier < kMinMutationTier || profile.mutationTier > kMaxMutationTier) {
        outErrorStatus = ProfileIoStatus::OutOfDomainRange;
        outErrorDetail = "mutationTier out of [1, 5]";
        return false;
    }
    if (profile.bioShieldBonus < 0 || profile.bioShieldBonus > kMaxBioShieldBonus) {
        outErrorStatus = ProfileIoStatus::OutOfDomainRange;
        outErrorDetail = "bioShieldBonus out of [0, 200]";
        return false;
    }
    if (profile.pinnedSporeId.empty() || ContainsWhitespace(profile.pinnedSporeId)) {
        outErrorStatus = ProfileIoStatus::OutOfDomainRange;
        outErrorDetail = "pinnedSporeId empty or contains whitespace";
        return false;
    }
    if (!validSporeCatalog.empty()
        && profile.pinnedSporeId != "NONE"
        && !validSporeCatalog.contains(profile.pinnedSporeId)) {
        outErrorStatus = ProfileIoStatus::UnknownCatalogId;
        outErrorDetail = "pinnedSporeId not found in spore catalog: " + profile.pinnedSporeId;
        return false;
    }
    for (const auto& nodeId : profile.unlockedNodeIds) {
        if (nodeId.empty() || ContainsWhitespace(nodeId)) {
            outErrorStatus = ProfileIoStatus::OutOfDomainRange;
            outErrorDetail = "unlockedNodeId empty or contains whitespace";
            return false;
        }
    }
    return true;
}

ProfileIoReport SaveProfileStore::SaveToFile(
    const std::string& filePath,
    const DevoukaSaveProfile& profile) {
    ProfileIoStatus domainStatus{ProfileIoStatus::Ok};
    std::string domainDetail{};
    if (!ValidateProfileDomain(profile, {}, domainStatus, domainDetail)) {
        return ProfileIoReport{domainStatus, 0, domainDetail};
    }

    std::ofstream out{filePath, std::ios::trunc};
    if (!out.is_open()) {
        return ProfileIoReport{
            ProfileIoStatus::FileOpenFailed,
            0,
            "Cannot open file for writing: " + filePath};
    }

    out << "# Prototype of Devourer - Devouka Save Profile\n";
    out << "VERSION " << kCurrentSaveVersion << "\n";
    out << "COLONY_ID " << profile.colonyId << "\n";
    out << "STORED_THEITI_GRAMS " << profile.storedTheitiGrams << "\n";
    out << "MUTATION_TIER " << profile.mutationTier << "\n";
    out << "BIO_SHIELD_BONUS " << profile.bioShieldBonus << "\n";
    out << "PINNED_SPORE_ID " << profile.pinnedSporeId << "\n";
    for (const auto& nodeId : profile.unlockedNodeIds) {
        out << "UNLOCKED_NODE " << nodeId << "\n";
    }

    // Kiem loi xa bo dem xuong o dia truoc khi Destructor RAII dong file:
    out.flush();
    if (!out.good()) {
        return ProfileIoReport{
            ProfileIoStatus::WriteFlushFailed,
            0,
            "Failed while flushing data to disk"};
    }
    return ProfileIoReport{ProfileIoStatus::Ok, 0, "Saved successfully"};
}

ProfileIoReport SaveProfileStore::LoadFromFile(
    const std::string& filePath,
    DevoukaSaveProfile& outProfile,
    const std::unordered_set<std::string>& validSporeCatalog) {
    std::ifstream in{filePath};
    if (!in.is_open()) {
        return ProfileIoReport{
            ProfileIoStatus::FileOpenFailed,
            0,
            "Cannot open file for reading: " + filePath};
    }

    // All-or-Nothing: Doc toan bo vao bien nhap 'staging', KHONG dung vao 'outProfile' som!
    DevoukaSaveProfile staging{};
    int parsedVersion{0};
    bool seenVersion{false};
    bool seenColonyId{false};
    bool seenTheitiGrams{false};
    bool seenMutationTier{false};
    bool seenBioShieldBonus{false};
    bool seenPinnedSpore{false};

    std::string rawLine{};
    int lineNumber{0};
    while (std::getline(in, rawLine)) {
        ++lineNumber;
        TrimLineInPlace(rawLine);
        if (rawLine.empty() || rawLine[0] == '#') {
            continue; // Bo qua dong trong va dong ghi chu '#'
        }

        std::istringstream lineStream{rawLine};
        std::string key{};
        if (!(lineStream >> key)) {
            continue;
        }

        // Luat 1: Dong du lieu DAU TIEN bat buoc phai la VERSION!
        if (!seenVersion) {
            if (key != "VERSION") {
                return ProfileIoReport{
                    ProfileIoStatus::EmptyOrMissingVersion,
                    lineNumber,
                    "First data record must be VERSION"};
            }
            std::string verToken{};
            if (!TryReadSingleTokenValue(lineStream, verToken)
                || !TryParseStrictIntToken(verToken, parsedVersion)) {
                return ProfileIoReport{
                    ProfileIoStatus::MalformedLineSyntax,
                    lineNumber,
                    "Invalid VERSION number syntax"};
            }
            if (parsedVersion < kMinSupportedVersion || parsedVersion > kCurrentSaveVersion) {
                return ProfileIoReport{
                    ProfileIoStatus::UnsupportedVersion,
                    lineNumber,
                    "Unsupported save version: " + verToken};
            }
            seenVersion = true;
            continue;
        }

        if (key == "VERSION") {
            return ProfileIoReport{
                ProfileIoStatus::DuplicateSingleField,
                lineNumber,
                "Duplicate VERSION line"};
        }

        std::string valueToken{};
        if (!TryReadSingleTokenValue(lineStream, valueToken)) {
            return ProfileIoReport{
                ProfileIoStatus::MalformedLineSyntax,
                lineNumber,
                "Expected exactly 1 value token for key: " + key};
        }

        if (key == "COLONY_ID") {
            if (seenColonyId) {
                return ProfileIoReport{ProfileIoStatus::DuplicateSingleField, lineNumber, "Duplicate COLONY_ID"};
            }
            staging.colonyId = valueToken;
            seenColonyId = true;
        } else if (key == "STORED_THEITI_GRAMS") {
            if (seenTheitiGrams) {
                return ProfileIoReport{ProfileIoStatus::DuplicateSingleField, lineNumber, "Duplicate STORED_THEITI_GRAMS"};
            }
            if (!TryParseStrictIntToken(valueToken, staging.storedTheitiGrams)) {
                return ProfileIoReport{ProfileIoStatus::MalformedLineSyntax, lineNumber, "Invalid int for STORED_THEITI_GRAMS"};
            }
            seenTheitiGrams = true;
        } else if (key == "MUTATION_TIER") {
            if (seenMutationTier) {
                return ProfileIoReport{ProfileIoStatus::DuplicateSingleField, lineNumber, "Duplicate MUTATION_TIER"};
            }
            if (!TryParseStrictIntToken(valueToken, staging.mutationTier)) {
                return ProfileIoReport{ProfileIoStatus::MalformedLineSyntax, lineNumber, "Invalid int for MUTATION_TIER"};
            }
            seenMutationTier = true;
        } else if (key == "BIO_SHIELD_BONUS") {
            if (seenBioShieldBonus) {
                return ProfileIoReport{ProfileIoStatus::DuplicateSingleField, lineNumber, "Duplicate BIO_SHIELD_BONUS"};
            }
            if (!TryParseStrictIntToken(valueToken, staging.bioShieldBonus)) {
                return ProfileIoReport{ProfileIoStatus::MalformedLineSyntax, lineNumber, "Invalid int for BIO_SHIELD_BONUS"};
            }
            seenBioShieldBonus = true;
        } else if (key == "PINNED_SPORE_ID") {
            if (seenPinnedSpore) {
                return ProfileIoReport{ProfileIoStatus::DuplicateSingleField, lineNumber, "Duplicate PINNED_SPORE_ID"};
            }
            staging.pinnedSporeId = valueToken;
            seenPinnedSpore = true;
        } else if (key == "UNLOCKED_NODE") {
            // Khong them trung Node ID neu file co 2 dong UNLOCKED_NODE giong nhau:
            if (std::find(staging.unlockedNodeIds.begin(), staging.unlockedNodeIds.end(), valueToken)
                == staging.unlockedNodeIds.end()) {
                staging.unlockedNodeIds.push_back(valueToken);
            }
        } else {
            return ProfileIoReport{
                ProfileIoStatus::MalformedLineSyntax,
                lineNumber,
                "Unknown field key: " + key};
        }
    }

    if (in.bad()) {
        return ProfileIoReport{ProfileIoStatus::MalformedLineSyntax, lineNumber, "Hardware/stream badbit during read"};
    }

    if (!seenVersion) {
        return ProfileIoReport{ProfileIoStatus::EmptyOrMissingVersion, 0, "Empty file or missing VERSION"};
    }

    // Kiem tra du cac TRUONG BAT BUOC theo tung Version:
    // - Ca v1 va v2 deu bat buoc: COLONY_ID, STORED_THEITI_GRAMS, MUTATION_TIER, PINNED_SPORE_ID
    // - Rieng v2 bat buoc co them: BIO_SHIELD_BONUS (con v1 chua co thi giu mac dinh = 0!)
    if (!seenColonyId || !seenTheitiGrams || !seenMutationTier || !seenPinnedSpore) {
        return ProfileIoReport{
            ProfileIoStatus::MissingRequiredField,
            lineNumber,
            "Missing one or more required base fields"};
    }
    if (parsedVersion >= 2 && !seenBioShieldBonus) {
        return ProfileIoReport{
            ProfileIoStatus::MissingRequiredField,
            lineNumber,
            "VERSION 2 requires BIO_SHIELD_BONUS field"};
    }

    ProfileIoStatus domainStatus{ProfileIoStatus::Ok};
    std::string domainDetail{};
    if (!ValidateProfileDomain(staging, validSporeCatalog, domainStatus, domainDetail)) {
        return ProfileIoReport{domainStatus, lineNumber, domainDetail};
    }

    // VUOT QUA 100% CAC CHOT KIEM DINH -> Sang ten (Move) vao outProfile!
    outProfile = std::move(staging);
    return ProfileIoReport{ProfileIoStatus::Ok, 0, "Loaded successfully"};
}
```

#### File 5/5: `file_version_test_suite.cpp`

```cpp
#include "bio_health.h"
#include "save_profile.h"

#include <cstdio>
#include <fstream>
#include <iostream>
#include <string>
#include <unordered_set>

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

void WriteRawTextFile(const std::string& path, const std::string& content) {
    std::ofstream out{path, std::ios::trunc};
    out << content;
    out.flush();
}

int main() {
    std::cout << "=== POA37 LAB 02: BO KIEM THU 16 CA DOC GHI FILE, VERSION & KIEM DINH SCHEMA ===\n";
    TestSummary summary{};
    const std::string tmpPath{"poa37_test_profile.sav"};
    const std::unordered_set<std::string> catalog{"TH-101", "TH-205", "TH-309"};

    // CA-01: Round-trip SaveToFile -> LoadFromFile khop 100% moi truong va danh sach Node ID
    {
        DevoukaSaveProfile original{
            "COLONY-DEEP-ROOT",
            340,
            3,
            45,
            "TH-205",
            {"NODE-HEART-01", "NODE-NORTH-02"}};

        const ProfileIoReport saveRep{SaveProfileStore::SaveToFile(tmpPath, original)};
        DevoukaSaveProfile loaded{};
        const ProfileIoReport loadRep{SaveProfileStore::LoadFromFile(tmpPath, loaded, catalog)};

        // Ung dung du lieu da nap de khoi tao BioHealth cua Hach Re (tich hop voi BioHealth!):
        const BioHealth restoredHeart{
            loaded.colonyId,
            200,
            20 + loaded.bioShieldBonus};

        VerifyCase(
            summary,
            "CA-01",
            "Round-trip Save->Load VERSION 2 khop 100% (340g, tier 3, shieldBonus 45, 2 nodes)",
            saveRep.Succeeded() && loadRep.Succeeded()
                && loaded.colonyId == "COLONY-DEEP-ROOT"
                && loaded.storedTheitiGrams == 340
                && loaded.mutationTier == 3
                && loaded.bioShieldBonus == 45
                && loaded.pinnedSporeId == "TH-205"
                && loaded.unlockedNodeIds.size() == 2
                && restoredHeart.BioShield() == 65);
    }

    // CA-02: Tuong thich nguoc VERSION 1 (chua co BIO_SHIELD_BONUS -> tu gan mac dinh 0 an toan!)
    {
        WriteRawTextFile(
            tmpPath,
            "# Legacy v1 save file\n"
            "VERSION 1\n"
            "COLONY_ID COLONY-V1\n"
            "STORED_THEITI_GRAMS 80\n"
            "MUTATION_TIER 2\n"
            "PINNED_SPORE_ID NONE\n");

        DevoukaSaveProfile loaded{};
        const ProfileIoReport rep{SaveProfileStore::LoadFromFile(tmpPath, loaded, catalog)};
        VerifyCase(
            summary,
            "CA-02",
            "Doc file VERSION 1 cu thanh cong, tu dong gan bioShieldBonus = 0 va chap nhan PINNED=NONE",
            rep.Succeeded()
                && loaded.colonyId == "COLONY-V1"
                && loaded.storedTheitiGrams == 80
                && loaded.bioShieldBonus == 0
                && loaded.pinnedSporeId == "NONE");
    }

    // CA-03: File KHONG TON TAI -> tra FileOpenFailed va BAO TOAN 100% outProfile dang co trong RAM!
    {
        std::remove(tmpPath.c_str());
        DevoukaSaveProfile activeInRam{"COLONY-KEEP", 500, 4, 30, "TH-101", {"NODE-1"}};
        const ProfileIoReport rep{
            SaveProfileStore::LoadFromFile("non_existent_poa37_file.sav", activeInRam, catalog)};
        VerifyCase(
            summary,
            "CA-03",
            "Thieu file tra FileOpenFailed va giu nguyen activeInRam (500g, COLONY-KEEP)",
            rep.status == ProfileIoStatus::FileOpenFailed
                && activeInRam.colonyId == "COLONY-KEEP"
                && activeInRam.storedTheitiGrams == 500);
    }

    // CA-04: File RONG 0 byte (hoac chi toan comment '#') -> EmptyOrMissingVersion, KHONG coi la dung!
    {
        WriteRawTextFile(tmpPath, "# File chi co comment khong co du lieu\n   \n");
        DevoukaSaveProfile activeInRam{"COLONY-KEEP", 250, 2, 10, "TH-101", {}};
        const ProfileIoReport rep{SaveProfileStore::LoadFromFile(tmpPath, activeInRam, catalog)};
        VerifyCase(
            summary,
            "CA-04",
            "File rong / chi co comment bi chan voi EmptyOrMissingVersion (khong coi la ho so 0g!)",
            rep.status == ProfileIoStatus::EmptyOrMissingVersion
                && activeInRam.storedTheitiGrams == 250);
    }

    // CA-05: Dong du lieu dau tien khong phai VERSION -> EmptyOrMissingVersion ngay tai dong 1
    {
        WriteRawTextFile(
            tmpPath,
            "COLONY_ID COLONY-NO-VER\n"
            "STORED_THEITI_GRAMS 100\n");
        DevoukaSaveProfile loaded{};
        const ProfileIoReport rep{SaveProfileStore::LoadFromFile(tmpPath, loaded, catalog)};
        VerifyCase(
            summary,
            "CA-05",
            "Thieu dong VERSION o dau file bi chan ngay voi EmptyOrMissingVersion (errorLine=1)",
            rep.status == ProfileIoStatus::EmptyOrMissingVersion && rep.errorLine == 1);
    }

    // CA-06: VERSION la (VERSION 99 tu tuong lai hoac VERSION 0) -> UnsupportedVersion
    {
        WriteRawTextFile(
            tmpPath,
            "VERSION 99\n"
            "COLONY_ID COLONY-FUTURE\n"
            "STORED_THEITI_GRAMS 100\n"
            "MUTATION_TIER 1\n"
            "BIO_SHIELD_BONUS 0\n"
            "PINNED_SPORE_ID NONE\n");
        DevoukaSaveProfile loaded{};
        const ProfileIoReport rep{SaveProfileStore::LoadFromFile(tmpPath, loaded, catalog)};
        VerifyCase(
            summary,
            "CA-06",
            "VERSION 99 la bi tu choi ro rang voi UnsupportedVersion",
            rep.status == ProfileIoStatus::UnsupportedVersion && rep.errorLine == 1);
    }

    // CA-07: Thieu truong bat buoc (VERSION 2 nhung cat cut mat BIO_SHIELD_BONUS) -> MissingRequiredField
    {
        WriteRawTextFile(
            tmpPath,
            "VERSION 2\n"
            "COLONY_ID COLONY-TRUNCATED\n"
            "STORED_THEITI_GRAMS 120\n"
            "MUTATION_TIER 2\n"
            "PINNED_SPORE_ID TH-101\n");
        DevoukaSaveProfile activeInRam{"COLONY-SAFE", 777, 3, 25, "TH-205", {}};
        const ProfileIoReport rep{SaveProfileStore::LoadFromFile(tmpPath, activeInRam, catalog)};
        VerifyCase(
            summary,
            "CA-07",
            "VERSION 2 thieu BIO_SHIELD_BONUS bi chan MissingRequiredField, activeInRam van = 777g",
            rep.status == ProfileIoStatus::MissingRequiredField
                && activeInRam.storedTheitiGrams == 777);
    }

    // CA-08: Sai kieu so va duoi rac ("120hacked") -> MalformedLineSyntax kem dung so dong loi!
    {
        WriteRawTextFile(
            tmpPath,
            "VERSION 2\n"
            "COLONY_ID COLONY-HACK\n"
            "STORED_THEITI_GRAMS 120hacked\n"
            "MUTATION_TIER 2\n"
            "BIO_SHIELD_BONUS 10\n"
            "PINNED_SPORE_ID TH-101\n");
        DevoukaSaveProfile loaded{};
        const ProfileIoReport rep{SaveProfileStore::LoadFromFile(tmpPath, loaded, catalog)};
        VerifyCase(
            summary,
            "CA-08",
            "So co duoi rac '120hacked' tai dong 3 bi bat song MalformedLineSyntax (errorLine=3)",
            rep.status == ProfileIoStatus::MalformedLineSyntax && rep.errorLine == 3);
    }

    // CA-09: Gia tri nam ngoai mien hop le (STORED_THEITI_GRAMS -50 hoac > 50000) -> OutOfDomainRange
    {
        WriteRawTextFile(
            tmpPath,
            "VERSION 2\n"
            "COLONY_ID COLONY-NEG\n"
            "STORED_THEITI_GRAMS -50\n"
            "MUTATION_TIER 2\n"
            "BIO_SHIELD_BONUS 10\n"
            "PINNED_SPORE_ID TH-101\n");
        DevoukaSaveProfile loaded{};
        const ProfileIoReport rep{SaveProfileStore::LoadFromFile(tmpPath, loaded, catalog)};
        VerifyCase(
            summary,
            "CA-09",
            "STORED_THEITI_GRAMS = -50 vi pham mien [0, 50000] -> OutOfDomainRange",
            rep.status == ProfileIoStatus::OutOfDomainRange);
    }

    // CA-10: MUTATION_TIER vuot tran (tier = 9 > 5) -> OutOfDomainRange
    {
        WriteRawTextFile(
            tmpPath,
            "VERSION 2\n"
            "COLONY_ID COLONY-OVER\n"
            "STORED_THEITI_GRAMS 100\n"
            "MUTATION_TIER 9\n"
            "BIO_SHIELD_BONUS 10\n"
            "PINNED_SPORE_ID TH-101\n");
        DevoukaSaveProfile loaded{};
        const ProfileIoReport rep{SaveProfileStore::LoadFromFile(tmpPath, loaded, catalog)};
        VerifyCase(
            summary,
            "CA-10",
            "MUTATION_TIER = 9 vuot mien [1, 5] -> OutOfDomainRange",
            rep.status == ProfileIoStatus::OutOfDomainRange);
    }

    // CA-11: PINNED_SPORE_ID la khong nam trong danh muc vat pham hop le (noi tu Bai 036!) -> UnknownCatalogId
    {
        WriteRawTextFile(
            tmpPath,
            "VERSION 2\n"
            "COLONY_ID COLONY-BAD-ID\n"
            "STORED_THEITI_GRAMS 100\n"
            "MUTATION_TIER 2\n"
            "BIO_SHIELD_BONUS 10\n"
            "PINNED_SPORE_ID TH-999-GHOST\n");
        DevoukaSaveProfile loaded{};
        const ProfileIoReport rep{SaveProfileStore::LoadFromFile(tmpPath, loaded, catalog)};
        VerifyCase(
            summary,
            "CA-11",
            "PINNED_SPORE_ID 'TH-999-GHOST' khong co trong catalog bi chan UnknownCatalogId",
            rep.status == ProfileIoStatus::UnknownCatalogId);
    }

    // CA-12: Truong don bi lap 2 lan mau thuan (2 dong STORED_THEITI_GRAMS) -> DuplicateSingleField
    {
        WriteRawTextFile(
            tmpPath,
            "VERSION 2\n"
            "COLONY_ID COLONY-DUP\n"
            "STORED_THEITI_GRAMS 100\n"
            "STORED_THEITI_GRAMS 9999\n"
            "MUTATION_TIER 2\n"
            "BIO_SHIELD_BONUS 10\n"
            "PINNED_SPORE_ID TH-101\n");
        DevoukaSaveProfile loaded{};
        const ProfileIoReport rep{SaveProfileStore::LoadFromFile(tmpPath, loaded, catalog)};
        VerifyCase(
            summary,
            "CA-12",
            "Lap 2 dong STORED_THEITI_GRAMS tai dong 4 bi chan DuplicateSingleField (errorLine=4)",
            rep.status == ProfileIoStatus::DuplicateSingleField && rep.errorLine == 4);
    }

    // CA-13: Tu khoa la khong thuoc Schema ("GOD_MODE 1") -> MalformedLineSyntax
    {
        WriteRawTextFile(
            tmpPath,
            "VERSION 2\n"
            "COLONY_ID COLONY-CHEAT\n"
            "GOD_MODE 1\n"
            "STORED_THEITI_GRAMS 100\n"
            "MUTATION_TIER 2\n"
            "BIO_SHIELD_BONUS 10\n"
            "PINNED_SPORE_ID TH-101\n");
        DevoukaSaveProfile loaded{};
        const ProfileIoReport rep{SaveProfileStore::LoadFromFile(tmpPath, loaded, catalog)};
        VerifyCase(
            summary,
            "CA-13",
            "Tu khoa la 'GOD_MODE' tai dong 3 bi chan MalformedLineSyntax",
            rep.status == ProfileIoStatus::MalformedLineSyntax && rep.errorLine == 3);
    }

    // CA-14: Xu ly muot file Windows CRLF (\r\n), khoang trang dau/cuoi va loai trung UNLOCKED_NODE
    {
        WriteRawTextFile(
            tmpPath,
            "  # Windows CRLF formatted save\r\n"
            "VERSION 2\r\n"
            "  COLONY_ID COLONY-WIN  \r\n"
            "STORED_THEITI_GRAMS 210\r\n"
            "MUTATION_TIER 3\r\n"
            "BIO_SHIELD_BONUS 20\r\n"
            "PINNED_SPORE_ID TH-309\r\n"
            "UNLOCKED_NODE NODE-A\r\n"
            "UNLOCKED_NODE NODE-A\r\n"
            "UNLOCKED_NODE NODE-B\r\n");
        DevoukaSaveProfile loaded{};
        const ProfileIoReport rep{SaveProfileStore::LoadFromFile(tmpPath, loaded, catalog)};
        VerifyCase(
            summary,
            "CA-14",
            "Doc muot file Windows CRLF, trim khoang trang va khong nhan doi UNLOCKED_NODE trung",
            rep.Succeeded()
                && loaded.colonyId == "COLONY-WIN"
                && loaded.pinnedSporeId == "TH-309"
                && loaded.unlockedNodeIds.size() == 2);
    }

    // CA-15: SaveToFile tu choi ghi ho so RAM dang bi sai mien (vi du storedTheitiGrams = -10)
    {
        const DevoukaSaveProfile invalidRam{"COLONY-BAD", -10, 2, 0, "NONE", {}};
        const ProfileIoReport rep{SaveProfileStore::SaveToFile(tmpPath, invalidRam)};
        VerifyCase(
            summary,
            "CA-15",
            "SaveToFile kiem mien truoc khi mo file, chan ghi ho so co storedTheitiGrams = -10",
            rep.status == ProfileIoStatus::OutOfDomainRange);
    }

    // CA-16: SaveToFile tren duong dan thu muc khong ton tai tra FileOpenFailed an toan (0 crash)
    {
        const DevoukaSaveProfile validRam{"COLONY-OK", 100, 1, 0, "NONE", {}};
        const ProfileIoReport rep{
            SaveProfileStore::SaveToFile("/nonexistent_dir_poa37/sub/save.sav", validRam)};
        VerifyCase(
            summary,
            "CA-16",
            "SaveToFile tren thu muc khong ton tai tra FileOpenFailed ro rang, khong crash",
            rep.status == ProfileIoStatus::FileOpenFailed);
    }

    std::remove(tmpPath.c_str());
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
    bio_health.cpp save_profile.cpp file_version_test_suite.cpp -o poa37_lab2_rel
./poa37_lab2_rel

# 2. Chế độ AddressSanitizer + UBSan + LeakSanitizer:
g++ -std=c++20 -Wall -Wextra -Wpedantic -Werror -g -O1 \
    -fsanitize=address,undefined -fno-omit-frame-pointer -D_GLIBCXX_ASSERTIONS \
    bio_health.cpp save_profile.cpp file_version_test_suite.cpp -o poa37_lab2_san
ASAN_OPTIONS=detect_leaks=1 ./poa37_lab2_san

# 3. Trên Windows (Visual Studio 2022 Developer Command Prompt):
cl /EHsc /std:c++20 /W4 /WX bio_health.cpp save_profile.cpp file_version_test_suite.cpp /Fe:poa37_lab2.exe
poa37_lab2.exe
```

#### Kết quả chạy thực tế (đồng nhất 100% trên Debug, Release & ASan+LSan)

```text
=== POA37 LAB 02: BO KIEM THU 16 CA DOC GHI FILE, VERSION & KIEM DINH SCHEMA ===
  [PASS] CA-01: Round-trip Save->Load VERSION 2 khop 100% (340g, tier 3, shieldBonus 45, 2 nodes)
  [PASS] CA-02: Doc file VERSION 1 cu thanh cong, tu dong gan bioShieldBonus = 0 va chap nhan PINNED=NONE
  [PASS] CA-03: Thieu file tra FileOpenFailed va giu nguyen activeInRam (500g, COLONY-KEEP)
  [PASS] CA-04: File rong / chi co comment bi chan voi EmptyOrMissingVersion (khong coi la ho so 0g!)
  [PASS] CA-05: Thieu dong VERSION o dau file bi chan ngay voi EmptyOrMissingVersion (errorLine=1)
  [PASS] CA-06: VERSION 99 la bi tu choi ro rang voi UnsupportedVersion
  [PASS] CA-07: VERSION 2 thieu BIO_SHIELD_BONUS bi chan MissingRequiredField, activeInRam van = 777g
  [PASS] CA-08: So co duoi rac '120hacked' tai dong 3 bi bat song MalformedLineSyntax (errorLine=3)
  [PASS] CA-09: STORED_THEITI_GRAMS = -50 vi pham mien [0, 50000] -> OutOfDomainRange
  [PASS] CA-10: MUTATION_TIER = 9 vuot mien [1, 5] -> OutOfDomainRange
  [PASS] CA-11: PINNED_SPORE_ID 'TH-999-GHOST' khong co trong catalog bi chan UnknownCatalogId
  [PASS] CA-12: Lap 2 dong STORED_THEITI_GRAMS tai dong 4 bi chan DuplicateSingleField (errorLine=4)
  [PASS] CA-13: Tu khoa la 'GOD_MODE' tai dong 3 bi chan MalformedLineSyntax
  [PASS] CA-14: Doc muot file Windows CRLF, trim khoang trang va khong nhan doi UNLOCKED_NODE trung
  [PASS] CA-15: SaveToFile kiem mien truoc khi mo file, chan ghi ho so co storedTheitiGrams = -10
  [PASS] CA-16: SaveToFile tren thu muc khong ton tai tra FileOpenFailed ro rang, khong crash
----------------------------------------------------------------------
KET QUA: 16/16 PASS
```

---

# CHẶNG 6 — PHẦN VI & VII. QUY TRÌNH LÀM VIỆC VỚI AI, 8 BÀI TẬP THỰC CHIẾN & CHECKLIST NGHIỆM THU BÀI 037

### 21. Quy Trình Phối Hợp Cùng AI Ở Bài 037: Anh Chốt Schema & Bảng Ca Lỗi, AI Viết Code Đọc/Ghi Phẳng

Đúng với nguyên tắc phân vai của Bài 037 (*"AI viết phần đọc ghi cho vài giá trị. Anh định nghĩa schema và kết quả khi file thiếu, lỗi hoặc version lạ; chưa tự xây thư viện serialization"*), anh **không để AI tự tiện bịa ra định dạng file hay kéo thêm thư viện ngoài**, mà anh là người cầm trịch viết bản đặc tả Schema ngắn gọn giao cho AI:

```text
Anh chốt Schema lưu file văn bản phẳng chuẩn C++20 (Bài 037 POA96 — KHÔNG tự xây thư viện serialization, KHÔNG dùng thư viện bên thứ ba):
- Dòng dữ liệu đầu tiên bắt buộc: `VERSION 1`
- Các trường bắt buộc (mỗi trường đúng 1 lần):
  + `COLONY_ID <ChuỗiKhôngKhoảngTrắng>`
  + `STORED_THEITI_GRAMS <int trong [0, 50000]>`
  + `MUTATION_TIER <int trong [1, 5]>`
- Hãy viết `SaveToFile` và `LoadFromFile` thỏa đúng 5 điều kiện nghiệm thu:
  1. Dựa vào RAII của `ifstream`/`ofstream`, nhưng ở `SaveToFile` bắt buộc `flush()` và kiểm `out.good()` trước khi báo `Ok`.
  2. Đọc từng dòng bằng `while (std::getline(in, line))` (CẤM `while (!in.eof())`), cắt bỏ `\r` của Windows, bắt số dính đuôi rác `"100abc"`.
  3. Đọc vào biến nháp `staging`, đậu 100% mới `outProfile = std::move(staging)` (All-or-Nothing).
  4. Trả về `enum class` phân biệt rõ: Thiếu file, File rỗng/Thiếu VERSION, Version lạ, Sai cú pháp dòng, Thiếu trường bắt buộc, và Ngoài miền hợp lệ.
  5. Viết kèm bộ ca thử tự động kiểm chứng toàn bộ các trạng thái lỗi trên.
```

---

### 22. Tám Bài Tập Tự Luyện Thực Chiến (`Bài A – Bài H`)

---

#### Bài A (Truy vết chính xác con số bị cộng sai bởi `while (!in.eof())`)
Cho một file `loot.txt` trên đĩa chứa đúng 2 dòng văn bản sau:
```text
TH-101 25
TH-205 40
```
(cuối dòng thứ hai có ký tự xuống dòng `\n`).
Hãy tính chính xác giá trị của `buggySum` và `cleanSum` trong đoạn code đã chạy kiểm chứng sau:

```cpp
int buggySum{0};
{
    std::ifstream in{"loot.txt"};
    std::string id{};
    int grams{0};
    while (!in.eof()) {
        in >> id >> grams;
        buggySum += grams;
    }
}

int cleanSum{0};
{
    std::ifstream in{"loot.txt"};
    std::string id{};
    int grams{0};
    while (in >> id >> grams) {
        cleanSum += grams;
    }
}
```

<details>
<summary>👉 Bấm để xem lời giải kiểm chứng Bài A</summary>

Kết quả kiểm chứng thực tế: **`buggySum=105 cleanSum=65`**!
- **Ở vòng lặp đúng (`cleanSum`):** Lần 1 đọc `("TH-101", 25)` -> `cleanSum = 25`; Lần 2 đọc `("TH-205", 40)` -> `cleanSum = 65`; Lần 3 biểu thức `(in >> id >> grams)` chạm cuối file thất bại trả về `false` -> thoát vòng lặp ngay, kết quả chuẩn **`65`**.
- **Ở vòng lặp sai (`buggySum`):** Sau khi đọc số `40`, phía sau vẫn còn `\n` nên `in.eof()` vẫn là `false`. Vòng lặp chạy tiếp lần thứ 3: `in >> id >> grams` đọc thất bại, biến `grams` **giữ nguyên giá trị cũ là `40`**, và dòng `buggySum += grams;` cộng bồi `65 + 40 = 105`!
</details>

---

#### Bài B (AI Code Review — Tìm 4 lỗ hổng trong hàm `LoadSettings` do AI viết ẩu)
AI sinh cho anh hàm đọc cấu hình âm lượng và độ khó dưới đây:

```cpp
bool LoadSettingsBuggy(const std::string& path, int& outVolume, int& outDifficulty) {
    std::ifstream in{path};
    std::string key{};
    int val{0};
    while (in >> key >> val) {
        if (key == "VOLUME") {
            outVolume = val;
        } else if (key == "DIFFICULTY") {
            outDifficulty = val;
        }
    }
    return true;
}
```

Giả sử trước khi gọi hàm, trong RAM đang có `volume = 80`, `difficulty = 2`. Hãy chỉ ra **4 tình huống file hỏng hoặc thiếu** mà hàm trên vẫn thản nhiên **`return true;`** (âm thầm coi trạng thái sai là đúng hoặc làm hỏng dở dang biến trong RAM)!

<details>
<summary>👉 Bấm để xem lời giải Bài B</summary>

1. **File không tồn tại (`!in.is_open()`):** Hàm quên kiểm tra `in.is_open()`, vòng lặp chạy `0` vòng rồi rơi thẳng xuống **`return true;`** (báo giả rằng đã tải file thành công!).
2. **File trắng `0 byte` hoặc thiếu trường bắt buộc (chỉ có `VOLUME 50`, mất dòng `DIFFICULTY`) và không có `VERSION`:** Hàm không có các cờ `seenVersion`, `seenVolume`, `seenDifficulty` nên vẫn trả về `true`!
3. **Không kiểm miền hợp lệ (*Domain Validation*):** Người chơi mở file gõ `VOLUME -9999` hoặc `DIFFICULTY 888`, hàm nuốt thẳng vào game làm vỡ logic âm thanh/độ khó!
4. **Vi phạm *All-or-Nothing* (Ghi đè dở dang):** Nếu dòng 1 là `VOLUME 10` (đã ghi đè mất `outVolume = 80` cũ!), sang dòng 2 là `DIFFICULTY chữ_lỗi` làm vòng lặp `while (in >> key >> val)` gãy ngang rồi... vẫn `return true;`, để lại `outVolume` mới nửa vời trộn lẫn với `outDifficulty` cũ!
</details>

---

#### Bài C (Bài tập nâng cấp Schema lên `VERSION 3` có tương thích ngược `v1` và `v2`)
Giả sử sang tuần tới, anh nâng cấp `SaveProfileStore` (Lab 02) từ `VERSION 2` lên **`VERSION 3`** bằng cách thêm một trường mới vào `DevoukaSaveProfile`:
- `int completedExpeditions{0};` (miền hợp lệ: `[0, 10000]`, từ khóa trong file: `COMPLETED_EXPEDITIONS`).
Hãy nêu chính xác **4 chỗ nhỏ cần cập nhật** trong `SaveProfileStore` để:
- Mọi file lưu mới đều ghi `VERSION 3` kèm `COMPLETED_EXPEDITIONS`.
- File save cũ của người chơi ở `VERSION 1` hoặc `VERSION 2` vẫn đọc lên bình thường với `completedExpeditions = 0`.
- Nhưng một file ghi đầu đề `VERSION 3` mà thiếu dòng `COMPLETED_EXPEDITIONS` thì phải bị bắt lỗi `MissingRequiredField`!

<details>
<summary>👉 Bấm để xem lời giải Bài C</summary>

Chỉ cần cập nhật gọn 4 điểm rõ ràng:
1. **Hằng số phiên bản & Kiểm miền (`ValidateProfileDomain`):** Đổi `kCurrentSaveVersion` từ `2` lên `3`; thêm kiểm tra `if (profile.completedExpeditions < 0 || profile.completedExpeditions > 10000)` -> `OutOfDomainRange`.
2. **Chiều Ghi (`SaveToFile`):** Thêm dòng `out << "COMPLETED_EXPEDITIONS " << profile.completedExpeditions << "\n";` (vì `kCurrentSaveVersion` là `3` nên dòng đầu tự xuất `VERSION 3`).
3. **Vòng lặp Đọc (`LoadFromFile`):** Thêm cờ `bool seenCompletedExpeditions{false};` và nhánh `else if (key == "COMPLETED_EXPEDITIONS")` kiểm lặp + `TryParseStrictIntToken`.
4. **Chốt kiểm trường bắt buộc theo Version:** Thêm điều kiện:
   ```cpp
   if (parsedVersion >= 3 && !seenCompletedExpeditions) {
       return ProfileIoReport{
           ProfileIoStatus::MissingRequiredField,
           lineNumber,
           "VERSION 3 requires COMPLETED_EXPEDITIONS field"};
   }
   ```
   Nhờ đó file `v1` và `v2` (`parsedVersion < 3`) đi qua êm ru với giá trị mặc định `0`, còn file `v3` bị cắt cụt sẽ bị tóm gọn!
</details>

---

#### Bài D (Giải thích cơ chế RAII khi hàm `LoadFromFile` có 12 chỗ `return` sớm!)
Trong hàm `SaveProfileStore::LoadFromFile` ở File 4/5 của Lab 02, có tới hơn **10 câu lệnh `return ProfileIoReport{...};`** thoát hàm ngay lập tức khi phát hiện lỗi ở giữa file, và **không có bất kỳ một dòng `in.close();` nào** trong suốt cả hàm!
1. Hãy giải thích từng bước trên Stack điều gì xảy ra với biến `std::ifstream in` khi chương trình chạm vào câu `return` báo lỗi ở dòng 195.
2. Tại sao cách dựa vào RAII này an toàn hơn hẳn việc bắt lập trình viên tự gõ `in.close();` trước từng câu `return`?

<details>
<summary>👉 Bấm để xem lời giải Bài D</summary>

1. Khi thực thi bất kỳ câu `return` nào để thoát khỏi hàm `LoadFromFile`, C++ thực hiện **Stack Unwinding** (thu dọn khung Stack của hàm theo thứ tự ngược với lúc tạo): Destructor của các biến cục bộ (`rawLine`, `staging`, và cuối cùng là **`in.~ifstream()`**) **bắt buộc được gọi tự động 100%**. Bên trong `~ifstream()`, thư viện chuẩn tự động giải phóng bộ đệm và đóng File Handle với hệ điều hành!
2. Nếu quản lý đóng file thủ công bằng tay ở một hàm có hơn 10 nhánh thoát lỗi, chỉ cần sau này thêm nhánh lỗi thứ 11 mà quên gõ `in.close();` (hoặc một hàm con ném ngoại lệ bay qua mặt dòng `in.close()`), file sẽ bị khóa cứng trên Windows không cho lưu lại cho tới khi tắt hẳn game! RAII biến tỷ lệ quên đóng file về **con số `0` tuyệt đối**.
</details>

---

#### Bài E (Viết hàm đọc/ghi danh sách điểm cao / lịch sử chuyến đi có kiểm số lượng `COUNT`)
Đôi khi một file dữ liệu muốn ghi rõ tổng số lượng phần tử của danh sách để kiểm tra đối chiếu chống cắt cụt cuối file! Ví dụ:
```text
VERSION 1
ENTRY_COUNT 2
ITEM TH-101 15
ITEM TH-205 30
```
Giả sử file bị mất điện cắt cụt mất dòng cuối (chỉ còn `ENTRY_COUNT 2` và `1` dòng `ITEM TH-101 15`). Làm thế nào nhờ trường `ENTRY_COUNT` mà bộ đọc phát hiện được file đã mất bớt phần tử trong danh sách (điều mà nếu chỉ đọc `UNLOCKED_NODE` tự do sẽ không biết là có `1` node hay bị mất dòng node thứ `2`)?

<details>
<summary>👉 Bấm để xem lời giải Bài E</summary>

- Khi có trường bắt buộc `ENTRY_COUNT <expectedCount>` (`expectedCount >= 0`):
  - Sau khi vòng lặp đọc hết toàn bộ các dòng `ITEM` vào `stagingItems`, ta thêm chốt đối chiếu số lượng thực tế ở cuối hàm:
    ```cpp
    if (!seenEntryCount || static_cast<int>(stagingItems.size()) != expectedCount) {
        return ProfileIoReport{
            ProfileIoStatus::MissingRequiredField,
            lineNumber,
            "Actual ITEM count does not match declared ENTRY_COUNT"};
    }
    ```
  - Đây là mẹo cực kỳ hữu hiệu để chống lỗi **cắt cụt đuôi danh sách (*Truncated Trailing List*)** cho túi đồ của người chơi! (Nếu `ENTRY_COUNT` khai là `2` mà file chỉ có `1` dòng `ITEM`, hoặc thừa thành `3` dòng `ITEM`, bộ đọc phát hiện file hỏng ngay lập tức!).
</details>

---

#### Bài F (Vì sao phải lưu `PINNED_SPORE_ID NONE` thay vì viết `PINNED_SPORE_ID ` bỏ trống?)
Khi thiết kế Schema ở Lab 02, lúc người chơi chưa ghim bào tử nào, ta quy ước ghi rõ chữ **`PINNED_SPORE_ID NONE`** xuống file thay vì ghi `PINNED_SPORE_ID ` (để trống giá trị phía sau dấu cách).
Hãy giải thích 2 lợi ích lớn của quy ước `"NONE"` tường minh này khi đọc file bằng `std::istringstream`!

<details>
<summary>👉 Bấm để xem lời giải Bài F</summary>

1. **Không nhầm lẫn giữa "chưa ghim" và "dòng file bị gãy/cắt cụt":** Nếu cho phép bỏ trống sau `PINNED_SPORE_ID`, bộ đọc không thể phân biệt được đâu là người chơi chủ động không ghim, đâu là file bị mất điện cắt đứt ngay giữa chữ `PINNED_SPORE_ID `! Khi bắt buộc có đúng 1 token (`"NONE"` hoặc mã ID thật), mọi dòng thiếu token giá trị đều bị bắt lỗi cú pháp nhất quán 100%.
2. **Đọc bằng mắt thường và `lineStream >> valueToken` thống nhất tuyệt đối:** Mọi dòng `KEY VALUE` đều có đúng `2` từ cách nhau bởi khoảng trắng, không cần ngoại lệ rẽ nhánh đặc biệt khi tách token!
</details>

---

#### Bài G (Viết hàm lưu an toàn chống cúp điện qua file tạm `.tmp` rồi `std::rename`)
Giả sử trên ổ đĩa đang có file `devouka.sav` chứa `40 giờ chơi` của người chơi. Hãy viết một hàm bọc `SaveAtomicallyViaTempFile(const std::string& targetPath, const DevoukaSaveProfile& profile)` sử dụng `SaveProfileStore::SaveToFile` có sẵn và `<cstdio>` (`std::remove`, `std::rename`) sao cho:
- Bước 1: Ghi toàn bộ hồ sơ ra file tạm `targetPath + ".tmp"`.
- Bước 2: Nếu `SaveToFile` trên file `.tmp` thất bại (ổ đĩa đầy!), xóa file `.tmp` dở dang và trả lỗi ngay — **file `devouka.sav` gốc `40 giờ chơi` vẫn còn nguyên vẹn 100%!**
- Bước 3: Chỉ khi file `.tmp` đã ghi & `flush` thành công 100%, mới thay thế sang `targetPath`!

<details>
<summary>👉 Bấm để xem lời giải chuẩn C++20 Bài G</summary>

```cpp
ProfileIoReport SaveAtomicallyViaTempFile(
    const std::string& targetPath,
    const DevoukaSaveProfile& profile) {
    const std::string tempPath{targetPath + ".tmp"};

    // 1. Ghi va flush toan bo ra file tam truoc (khong dung vao file goc!):
    const ProfileIoReport writeRep{SaveProfileStore::SaveToFile(tempPath, profile)};
    if (!writeRep.Succeeded()) {
        std::remove(tempPath.c_str());
        return writeRep;
    }

    // 2. Tren Windows, std::rename yeu cau xoa file dich cu truoc khi doi ten:
    std::remove(targetPath.c_str());
    if (std::rename(tempPath.c_str(), targetPath.c_str()) != 0) {
        return ProfileIoReport{
            ProfileIoStatus::WriteFlushFailed,
            0,
            "Failed to rename temp save file to target path"};
    }
    return writeRep;
}
```
</details>

---

#### Bài H (Thực hành trên Windows Visual Studio & Notepad — Tự tay mở và "phá thử" file `.sav` thật!)
Khi anh chạy Lab 02 trên máy Windows của mình:
1. Tạm comment dòng cuối `std::remove(tmpPath.c_str());` (hoặc viết một `main` nhỏ gọi `SaveProfileStore::SaveToFile("my_colony.sav", profile)`), chạy chương trình rồi mở thư mục project bằng File Explorer để mở file `my_colony.sav` bằng **Notepad**.
2. Thử sửa tay bằng Notepad 3 lần rồi cho chương trình gọi `LoadFromFile` in ra `rep.errorLine` và `rep.message`:
   - **Thử 1:** Đổi `VERSION 2` thành `VERSION 9`.
   - **Thử 2:** Gõ chữ `abc` vào sau số `340` ở dòng `STORED_THEITI_GRAMS`.
   - **Thử 3:** Xóa hẳn dòng `MUTATION_TIER`.
3. Kiểm tra xem ở cả 3 lần phá thử đó, chương trình có chỉ trúng phóc lỗi và giữ nguyên biến `profile` mặc định trong RAM mà không crash lần nào không!

<details>
<summary>👉 Bấm để đối chiếu kết quả thực nghiệm Bài H</summary>

- **Thử 1 (`VERSION 9`):** Báo ngay `UnsupportedVersion` tại `errorLine = 2` (dòng dữ liệu ngay dưới dòng comment `#`) — không đọc lấn xuống dưới!
- **Thử 2 (`340abc`):** Báo ngay `MalformedLineSyntax` kèm đúng số dòng `STORED_THEITI_GRAMS` và thông điệp `"Invalid int for STORED_THEITI_GRAMS"`.
- **Thử 3 (Xóa `MUTATION_TIER`):** Báo ngay `MissingRequiredField` ở cuối file và biến `outProfile` trong RAM không bị dính bất kỳ trường dở dang nào!
</details>

---

### Bảng Checklist Tự Kiểm Nghiệm Thu Bài 037

Trước khi bước sang Bài 038, anh tự tích kiểm 6 tiêu chí cốt lõi sau:

- [ ] **Phân biệt dữ liệu RAM và dữ liệu đĩa:** Không bao giờ ghi địa chỉ con trỏ hay chỉ số tạm của `vector` xuống file; chỉ lưu giá trị thuần túy và các mã **Stable ID**.
- [ ] **Hiểu RAII trên File Stream & kiểm lỗi Ghi:** Biết `std::ifstream` / `std::ofstream` tự động đóng file khi thoát phạm vi `{ ... }`, và ở chiều ghi luôn kiểm tra `is_open()`, gọi `flush()` + kiểm `out.good()` trước khi xác nhận lưu thành công.
- [ ] **Không bao giờ viết `while (!in.eof())`:** Luôn đọc file bằng `while (std::getline(in, line))` kết hợp `std::istringstream`, gọt bỏ `\r` của Windows và kiểm tra không còn ký tự rác phía sau con số.
- [ ] **Thiết kế Schema nhỏ có `VERSION` ngay đầu tiên:** Giải thích được cách dùng `VERSION` để nâng cấp tương thích ngược file save cũ (`v1 -> v2`) và từ chối rõ ràng các `VERSION` lạ.
- [ ] **Không bao giờ âm thầm coi file hỏng là trạng thái đúng:** Kiểm tra đủ 100% trường bắt buộc, cấm lặp trường đơn, kiểm miền hợp lệ và đối chiếu mã ID với danh mục trước khi chấp nhận dữ liệu.
- [ ] **Áp dụng nạp nguyên tử *All-or-Nothing*:** Luôn đọc và kiểm định trên biến nháp `staging`, chỉ `outProfile = std::move(staging);` khi đã vượt qua toàn bộ các chốt kiểm tra.

---

> 🚀 **Điểm đến tiếp theo — Bài 038: Dữ liệu một lượt và tiến triển lâu dài (`RunState` vs `MetaState`, Reset lượt chơi, Chốt phần thưởng đúng 1 lần & Ranh giới RAM vs File Save)**
> Anh đã có trong tay bộ đọc/ghi hồ sơ `SaveProfileStore` bền vững trên đĩa! Bây giờ hãy nhìn thẳng vào trái tim vòng lặp rogue-lite bi tráng của *Prototype of Devourer*: mỗi cá thể chiến binh `Duplio` lao ra bóng tối thu thập `Theiti` là **dữ liệu tạm của một lượt (`RunState`)** — khi `Duplio` tử trận hoặc rút về Hạch Rễ an toàn, máu tạm và túi tạm trên lưng nó phải được **Reset**, còn phần thưởng tinh thể kết tinh về cho `Devouka` mẹ mở khóa đột biến vĩnh viễn là **tiến triển lâu dài (`MetaState`)**! Sang **Bài 038**, anh em mình sẽ thiết kế rạch ròi `RunState` vs `MetaState`, khóa chặt giao dịch kết toán cuối lượt để **dù bấm gọi kết thúc lượt 2 lần liên tiếp cũng tuyệt đối KHÔNG bao giờ bị nhân đôi phần thưởng (Double-Reward Exploit!)**, và chỉ rõ thời điểm nào Reset trong RAM, thời điểm nào mới Ghi xuống file!
