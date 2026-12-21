# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

Khởi tạo groups = dict.fromkeys(districts, \[\]) tạo 1 đối tượng list chung (gọi là L_shared) cho cả 3 khóa "Ba Đình", "Cầu Giấy", "Hai Bà Trưng". Mỗi lần nhánh else: groups\["Khác"\] = \[code\] chạy, "Khác" được trỏ sang một list mới (L_other_1, L_other_2, ...).

| Chuyến | groups sau chuyến (rút gọn) |
| --- | --- |
| Khởi tạo | Ba Đình, Cầu Giấy, Hai Bà Trưng -> \[\] (cùng L_shared) |
| ("CX101", "Ba Đình") | 3 quận -> \['CX101'\] (L_shared) |
| ("CX102", "Cầu Giấy") | 3 quận -> \['CX101', 'CX102'\] (L_shared); "Khác" chưa có |
| ("CX103", "Ba Đình") | 3 quận -> \['CX101', 'CX102', 'CX103'\] (L_shared) |
| ("CX104", "Long Biên") | 3 quận giữ nguyên; "Khác" -> \['CX104'\] (L_other_1) |
| ("CX105", "Cầu Giấy") | 3 quận -> \['CX101', 'CX102', 'CX103', 'CX105'\] (L_shared) |
| ("CX106", "Ba Đình") | 3 quận -> \['CX101', 'CX102', 'CX103', 'CX105', 'CX106'\] (L_shared) |
| ("CX107", "Gia Lâm") | 3 quận giữ nguyên; "Khác" -> \['CX107'\] (L_other_2, ghi đè L_other_1) |

* Số đối tượng list khác nhau trong groups ở cuối: 2 đối tượng (L_shared dùng chung cho 3 quận theo dõi và L_other_2 cho "Khác").
* Kiểm chứng bằng id(...): Trong Python, chạy len({id(v) for v in groups.values()}) trên kết quả mã cũ sẽ trả về 2 (vì id(groups\["Ba Đình"\]) == id(groups\["Cầu Giấy"\]) == id(groups\["Hai Bà Trưng"\]), khác id(groups\["Khác"\])).

## 2. Vì sao các quận dùng chung list

dict.fromkeys(districts, \[\]) chỉ đánh giá biểu thức \[\] một lần rồi gán cùng tham chiếu đó cho mọi khóa trong districts. Do list là kiểu dữ liệu mutable, gọi .append(code) qua khóa này sẽ làm đổi nội dung ở mọi khóa cùng trỏ tới nó.

Khởi tạo đúng (mỗi khóa một list riêng):

groups = {district: \[\] for district in districts}

## 3. Lỗi của khóa "Khác"

Dòng gây lỗi là:

groups\["Khác"\] = \[code\]

Dòng này ghi đè toàn bộ giá trị cũ của "Khác" bằng list chỉ có một phần tử \[code\], nên "CX104" bị mất và "Khác" chỉ còn "CX107".

Sửa bằng setdefault:

groups.setdefault("Khác", \[\]).append(code)

Hoặc bằng if kiểm tra khóa:

if "Khác" not in groups: groups\["Khác"\] = \[\] groups\["Khác"\].append(code)

* So sánh độ phức tạp: Cả hai đều có độ phức tạp O(1) trung bình cho mỗi chuyến (tra cứu/chèn khóa hash table và append cuối list).

## 4. max(groups, key=len) so sánh gì

Khi duyệt trực tiếp dict, max(groups, key=len) duyệt các khóa (tên quận, kiểu str) và so sánh len(district) (số ký tự của tên quận), không so sánh số chuyến len(groups\[district\]).

Với kịch bản, độ dài tên các khóa là: "Ba Đình" (7), "Cầu Giấy" (9), "Hai Bà Trưng" (12), "Khác" (4) -> lớn nhất là "Hai Bà Trưng".

Viết lại busiest bằng một vòng lặp:

def busiest(groups): if not groups: return None best_district = None best_count = -1 for district, trips in groups.items(): count = len(trips) if count > best_count: best_count = count best_district = district return best_district

## 5. Quy tắc khi bằng nhau

* Nếu đổi > thành >=, khi hai quận có cùng số chuyến lớn nhất, quận đứng sau cùng sẽ ghi đè và được chọn.
* Đặc tả cần quy tắc rõ ràng (lấy quận đứng trước) để kết quả điều phối ổn định, có thể dự đoán và tránh đổi hướng điều xe ngẫu nhiên theo thứ tự duyệt dict.

## 6. Độ phức tạp

* Thời gian group_by_district: O(k + n) với k là số quận trong districts (khởi tạo dict) và n là số chuyến trong trips.
* Không gian: O(k + n) (lưu k khóa và tổng cộng n mã chuyến).
* district in groups: O(1) trung bình nhờ tra cứu bảng băm (hash lookup).
* Vì sao không dùng district in districts: districts là list, nên district in districts tốn O(k) mỗi chuyến, làm tổng thời gian thành O(k \* n) (chậm rõ rệt khi n và k lớn).

## 7. Thứ tự khóa

Từ Python 3.7+, dict bảo toàn thứ tự chèn. Vì ta khởi tạo đủ các quận trong districts theo đúng thứ tự trước vòng lặp, và chỉ chèn "Khác" khi gặp chuyến ngoài danh sách đầu tiên (sau khi mọi quận theo dõi đã có mặt), "Khác" luôn đứng cuối mà không cần sắp xếp.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
| --- | --- | --- |
| Không có chuyến: trips=\[\], districts=\["Ba Đình", "Cầu Giấy"\] | {"Ba Đình": \[\], "Cầu Giấy": \[\]}, đông nhất "Ba Đình" | Khớp |
| Mọi chuyến ngoài danh sách: trips=\[("CX1", "Long Biên")\], districts=\["Ba Đình"\] | {"Ba Đình": \[\], "Khác": \["CX1"\]}, đông nhất "Ba Đình" | Khớp |
| Danh sách quận rỗng: trips=\[\], districts=\[\] | {}, đông nhất None | Khớp |
| Hai quận bằng số chuyến: {"Tây Hồ": \["A"\], "Hoàn Kiếm": \["B"\], "Bắc Từ Liêm": \[\]} | Đông nhất "Tây Hồ" | Khớp |
| Tên dài nhất nhưng ít chuyến nhất: {"Hai Bà Trưng": \[\], "Ba Đình": \["CX1", "CX2"\]} | Đông nhất "Ba Đình" | Khớp |
