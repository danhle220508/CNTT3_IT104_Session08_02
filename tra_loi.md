| Kiểm | Kết quả mong đợi |
|---|---|
| Lớp phủ, ở đầu trang và khi cuộn 300 px | Phủ từ (0, 0) tới (390, 844); che cả phần đầu trang |
| Hộp `.dialog` | Rộng 351 px tính đến viền, cách mép trái và mép phải 19.5 px, cách mép trên 64 px |
| Nút "Đóng" | Cách viền trên, viền phải của hộp 12 px |
| Cùng trang, đổi Cỡ chữ của Chrome sang Lớn rồi tải lại (vẫn 390 x 844 px) | Nút "Đóng" vẫn nhìn thấy trọn trong khung nhìn; chuột phải vào nút, chọn Kiểm tra: phần tử là liên kết "Đóng". Nhớ trả Cỡ chữ về Trung bình |
| `index.html` | Không có hộp, phần đầu trang vẫn dính khi cuộn |




1. **Phần tử nào được chọn khi lớp phủ chưa có thứ tự lớp (`z-index`), và vì sao?**
   Khi lớp phủ chưa được đặt `z-index` (hoặc đặt cùng mức `z-index` với phần đầu trang), phần tử **đầu trang (`header`)** sẽ nằm đè lên trên lớp phủ và là phần tử được chọn khi người dùng bấm/kiểm tra ở vùng đầu trang.
   *Lý do:* Khi cả hai đều là phần tử có định vị (`position: fixed` / `sticky`) và cùng nằm trong một ngữ cảnh xếp chồng (stacking context) mà không khai báo `z-index` riêng (hoặc có `z-index` bằng nhau), trình duyệt sẽ xếp chồng theo **thứ tự xuất hiện trong mã HTML**: phần tử nào nằm sau trong DOM sẽ nằm đè lên trên (hoặc trong trường hợp header có sẵn `z-index` cao hơn `auto` của lớp phủ). Vì lớp phủ cần che toàn bộ màn hình kể cả phần đầu trang, ta phải gán `z-index` cho lớp phủ lớn hơn `z-index` của phần đầu trang.

2. **Điểm tựa (containing block) của nút "Đóng" khi bỏ `position` của `.dialog` là gì?**
   Khi bỏ thuộc tính `position` khỏi `.dialog` (đưa nó về mặc định `position: static`), `.dialog` không còn là phần tử định vị nữa. Khi đó, nút "Đóng" (dùng `position: absolute`) sẽ đi ngược lên cây DOM tìm phần tử tổ tiên gần nhất có `position` khác `static` làm điểm tựa. Nếu không có tổ tiên nào khác ở giữa, điểm tựa của nút "Đóng" sẽ là **lớp phủ (overlay)** đang mang `position: fixed` (hoặc nếu không có lớp phủ có định vị thì sẽ là **khung nhìn — viewport / `initial containing block`**). Lúc này `top: 12px; right: 12px` sẽ định vị nút "Đóng" cách mép trên và mép phải của **lớp phủ/màn hình** chứ không còn nằm bám vào góc trên phải của hộp `.dialog`.