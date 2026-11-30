# 05. Bản Mô tả Game Làm Khung Ví dụ Học C++ (*Prototype of Devourer*)

---

## 1. Mục đích Sử dụng Tài liệu (Dành cho Phiên Học C++)

- Tài liệu này đóng vai trò **"bức tường bám rễ" (Domain Anchor)** khi học C++: mọi ví dụ minh họa, bài tập thực hành và thiết kế cấu trúc dữ liệu sẽ bám trực tiếp vào bối cảnh, tên thực thể và bài toán cơ chế của game **Prototype of Devourer**, thay cho các ví dụ sách giáo khoa khô khan (`Cat`/`Dog`, `Student`, `BankAccount`).
- **Ràng buộc quan trọng trong giai đoạn học nền tảng:**
  - Chỉ sử dụng **C++ thuần túy (Standard C++17 / C++20)** và thư viện chuẩn (`STL`).
  - **Không** trộn sớm các Macro hay API đặc thù của Unreal Engine 5 (`UPROPERTY`, `UFUNCTION`, `UObject`, `AActor`) vào bài học, để tập trung nắm chắc bản chất ngôn ngữ và tư duy thiết kế trước khi quay lại UE5.

---

## 2. Tổng quan Game, Cảm xúc & Tầm nhìn Cốt truyện

- **Tên dự án (tạm gọi):** *Prototype of Devourer* (đích đến dài hạn: xây dựng bằng Unreal Engine 5 theo kiến trúc mô-đun mở rộng dần).
- **Cảm xúc Chủ đạo (Core Fantasy):**
  - Xuất phát từ niềm cảm thông với **phe phản diện bi thương** — tương tự nghịch lý *"Mèo và Chuột"* hay cảm giác chơi **chiến dịch ngược (Reverse Campaign)** trong *StarCraft 2*.
  - Phe chính diện được ưu ái ánh sáng, tài nguyên dồi dào và hỏa lực áp đảo; phe người chơi phải chui rúc trong bóng tối với nguồn lực khan hiếm, vật liệu tồi tàn, mỗi sai lầm nhỏ đều phải trả giá bằng sinh mạng.
  - Không tàn ác vì thú vui cá nhân, mà bị dồn đến đường cùng nên buộc phải kích hoạt bản năng sinh tồn và tiến hóa cực đoan để giành quyền sống.

### Hệ Thực thể & Thuật ngữ Cố định (Dùng nhất quán cho tên Class / Struct / Biến)

| Tên gọi | Vai trò & Đặc điểm trong thế giới game |
| :--- | :--- |
| **`Devouka`** | Chủng loài nấm tán phát quang bản địa hình dạng alien (cảm hứng từ tộc nấm dưới lòng đất trong *Baldur's Gate 3*). |
| **`Theiti`** | Tinh thể lõi linh hồn kết tinh trong cá thể `Devouka` trưởng thành (tương tự *"trứng phượng hoàng"* / lõi tái sinh của Protoss). Khi `Theiti` còn nguyên vẹn, `Devouka` đã chết có thể phục sinh. Khi bị kẻ xâm lược khai thác thô bạo để trẻ hóa/tái tạo cho chúng, linh hồn bị tàn sát kích hoạt cơ chế phòng vệ cực đoan (như tế bào ung thư), quay về hợp nhất với các `Devouka` còn sống để đột biến điên cuồng (tiến hóa vĩnh viễn giữa các lần chơi kiểu Rogue-lite) ví dụ như tiến hóa khả năng bứng rễ để di chuyển chậm (như công trình bị lây nhiễm trong *StarCraft 2*). |
| **`Duplio`** | Cá thể bào tử chiến binh do `Devouka` phát tán đi trinh sát, thu thập tài nguyên, chiến đấu và chiếm đóng căn cứ. Người chơi điều khiển các `Duplio` **không cố định** — mất cá thể này có thể ấp và chuyển quyền điều khiển sang cá thể kế tiếp. |
| **`MyceliumNode`** | Hạch Rễ / Căn cứ Node (lấy cảm hứng từ máy phát sóng tạo Safe Zone trong *Decision: Red Daze*). Bắt đầu từ base nhỏ, nâng cấp mở rộng vùng phủ sóng sinh học để kết nối tới các base lớn hơn, sản xuất và luân chuyển kinh tế vật liệu giữa các node. |
| **`Invader`** | Nền văn minh ngoài hành tinh đi xâm lược — trang bị đèn pha quét, giáp dày và hỏa lực vượt trội, tạo áp lực thiếu hỏa lực rùng rợn kiểu *Alien Shooter 2*. |

### Mạch truyện 4 Chương (Tầm nhìn Dài hạn)
- **Chapter 0 (Tutorial):** Bình yên trên bình nguyên rồi lao dốc thảm khốc — cộng đồng `Devouka` bản địa bị đồ sát (nhịp mở đầu kiểu làng tân thủ *Fable 1*).
- **Chapter 1:** Giai đoạn lẩn trốn yếu ớt sát đáy; kẻ xâm lược phát hiện công dụng tái sinh của tinh thể `Theiti` và tiến hành khai thác tàn bạo.
- **Chapter 2 *(Trọng tâm gameplay & nguồn bài tập C++)*:** Kích hoạt phản vệ đột biến, `Devouka` bứng rễ di động, phát tán `Duplio` đánh chiếm và nối mạng lưới `MyceliumNode` giành lại hành tinh mẹ.
- **Chapter 3+:** Phát tán bào tử bám theo tàu vũ trụ thoát hiểm của `Invader`, lây nhiễm ngược và hủy diệt hành tinh gốc của kẻ xâm lược.

---

## 3. Vòng lặp Gameplay Cốt lõi (*Decision: Red Daze* × *Alien Shooter 2*)

- **Góc nhìn & Không gian:** Top-down / Isometric; màn đêm/bóng tối là nơi ẩn nấp, chiến đấu chống lại `Invader`.
- **Vùng An toàn Sinh học (`MyceliumNode`):**
  - *Trong vùng phủ sóng của Node:* `Duplio` được hồi phục dần, mở rộng tầm nhìn xuyên bóng tối, kết nối vận chuyển sinh khối và mảnh `Theiti` về tổ.
  - *Ngoài vùng rễ:* `Duplio` suy yếu dần, tầm nhìn hẹp và rất dễ bốc hơi trước hỏa lực vượt trội của địch.
- **Nhịp độ Chiến thuật Du kích:** Người chơi điều khiển `Duplio` luồn lách ngoài vùng rễ để trinh sát, nhặt `Theiti` vụn/sinh khối, dụ tách nhóm tuần tra `Invader`, chiếm và nâng cấp các `MyceliumNode` mới; khi `Duplio` tử trận, mạng lưới giữ lại tiến trình tích lũy để ấp cá thể kế tiếp mạnh hơn.

---

## 4. 5 Nhóm Bài toán Kỹ thuật Cốt lõi (Ánh xạ vào Chủ đề Học C++)

Mỗi bài toán dưới đây là một kịch bản thật trong game dùng để thiết kế bài học và bài tập C++ theo đúng lộ trình từ cơ bản đến nâng cao:

1. **Bài toán 1 — Quản lý Chỉ số & Trạng thái Thực thể (`Duplio`, `Devouka`, `Invader`, `Theiti`)**
   - *Bối cảnh game:* Lưu và kiểm soát máu, năng lượng sinh học, tốc độ, trạng thái sống/chết hoặc trong/ngoài vùng rễ, thể hiện sự chênh lệch chỉ số bất đối xứng (máu `Duplio` mỏng vs sát thương `Invader` cao).
   - *Chủ đề C++:* `struct` và `class`, đóng gói dữ liệu (`private`/`public`), hàm thành viên `const` (`const`-correctness), `enum class`, Constructor / Destructor.

2. **Bài toán 2 — Tương tác Sát thương & Nhiều Chủng loại Sinh vật / Công trình**
   - *Bối cảnh game:* Một phát bắn của `Invader` có thể trúng `Duplio` (trừ máu), trúng `MyceliumNode` (làm co bán kính vùng phủ sóng) hoặc làm vỡ tinh thể `Theiti`; nhiều biến thể đột biến `Duplio` (trinh sát nhanh, phun bào tử, cảm tử) dùng chung khung nhận sát thương và điều khiển.
   - *Chủ đề C++:* Kế thừa (`Inheritance`), Đa hình (`virtual` / `override`), Lớp trừu tượng / Interface thuần ảo (`= 0`), **Composition** (ghép thành phần `HealthComponent`, `ResourceCarrier` thay vì kế thừa chồng chéo cứng nhắc).

3. **Bài toán 3 — Điều khiển `Duplio` Không cố định & Chuyển giao Dữ liệu khi Tử trận**
   - *Bối cảnh game:* Bộ điều khiển người chơi đang trỏ tới 1 `Duplio`; khi cá thể này chết và bị hủy khỏi bộ nhớ, bộ điều khiển không được truy cập vùng nhớ rác (*dangling pointer*), phải chuyển mượt sang cá thể mới và bảo toàn số `Theiti` tích lũy cho quần thể.
   - *Chủ đề C++:* Con trỏ vs Tham chiếu (`*` / `&`), `nullptr`, cấp phát động & **RAII**, Smart Pointers (`std::unique_ptr`, `std::shared_ptr`, `std::weak_ptr` cho mục tiêu có thể bị tiêu diệt giữa chừng).

4. **Bài toán 4 — Mạng lưới `MyceliumNode`, Vùng Phủ Sóng & Kinh tế Vật liệu**
   - *Bối cảnh game:* Quản lý danh sách nhiều `MyceliumNode` có tọa độ `(x, y)` và bán kính vùng an toàn; kiểm tra nhanh `Duplio` có đang đứng trong ít nhất 1 vùng rễ không; nối mạng các Node đủ gần để luân chuyển tài nguyên sinh khối và nâng cấp cấp độ Node.
   - *Chủ đề C++:* STL Containers (`std::vector`, `std::unordered_map`, `std::set`), thuật toán tìm kiếm/lọc, hình học 2D cơ bản (so sánh bình phương khoảng cách để tránh phép căn bậc hai `sqrt`), cấu trúc đồ thị liên kết Node.

5. **Bài toán 5 — Tầm nhìn Đèn pha Kẻ địch, Hồi chiêu & Hệ thống Sự kiện Lỏng (Event-driven)**
   - *Bối cảnh game:* Lính `Invader` quét chùm đèn pha theo hướng và góc nón tầm nhìn để phát hiện `Duplio` bước ra khỏi bóng tối; khi một `MyceliumNode` bị tấn công hoặc `Duplio` tử trận, phát tín hiệu tới nhiều hệ thống khác (báo động, ghi log, cộng điểm đột biến `Theiti`) mà không tạo phụ thuộc cứng giữa các class.
   - *Chủ đề C++:* Vector 2D & Tích vô hướng (*Dot Product* kiểm tra góc quét đèn pha), Callback / `std::function` / Lambda (tiền đề trực tiếp cho `Delegates` trong UE5), Templates tổng quát (ví dụ kho chứa `Storage<T>` hoặc bảng tra cứu thông số `DataRegistry<T>`).
