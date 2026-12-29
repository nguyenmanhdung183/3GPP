# 3GPP · Rel-16, Rel-17, Rel-18

Bộ TS và TR gồm 5.149 tệp theo danh mục [3GPP](https://www.3gpp.org/ftp/Specs/latest/). Các tài liệu thuộc quyền của chủ sở hữu tương ứng.

## Tải ba ZIP gốc
 
**Dùng Chrome hoặc Edge trên máy tính** — [Tải Tai_ZIP.html](https://github.com/nguyenmanhdung183/3GPP/raw/refs/heads/main/Tai_ZIP.html), mở tệp đã lưu rồi chọn Lưu ZIP. Giữ tab mở đến khi hoàn tất.

**Dùng Python để tải tiếp khi mạng gián đoạn**

1. [Tải công cụ Tai_ZIP.py](https://github.com/nguyenmanhdung183/3GPP/raw/refs/heads/main/Tai_ZIP.py) vào thư mục còn trống ít nhất 7 GB. Nếu trình duyệt hiển thị mã, nhấn Ctrl+S và lưu tên Tai_ZIP.py.
2. Mở terminal tại thư mục đó. Dùng Python 3.9 trở lên. Trên Windows chạy `py Tai_ZIP.py`, trên macOS hoặc Linux chạy `python3 Tai_ZIP.py`.
3. Đợi dòng SHA-256 OK cho từng ZIP. Nếu mạng gián đoạn, chạy lại cùng lệnh để tải tiếp. Giải nén mỗi ZIP vào một thư mục riêng.

| Release | Tệp | Dung lượng | Chỉ tải một ZIP trên Windows |
|---|---:|---:|---|
| [Rel-16](https://github.com/nguyenmanhdung183/3GPP/tree/rel16) | 1.607 | 1,91 GB | `py Tai_ZIP.py 16` |
| [Rel-17](https://github.com/nguyenmanhdung183/3GPP/tree/rel17) | 1.714 | 2,11 GB | `py Tai_ZIP.py 17` |
| [Rel-18](https://github.com/nguyenmanhdung183/3GPP/tree/rel18) | 1.828 | 2,70 GB | `py Tai_ZIP.py 18` |

Các nhánh rel16, rel17 và rel18 lưu các phần nhị phân của ZIP. Công cụ tự ghép và kiểm tra SHA-256. Nút Download ZIP ở nhánh main chỉ tải công cụ và danh mục.

## Đối chiếu

[Danh mục](index.csv) · [Kết quả đối chiếu với 3GPP](loi.txt) · [SHA-256 của ba ZIP](zip-sha256.txt) · [SHA-256 từng tệp](sha256.txt)

Cách dự phòng: chạy `python Tai_3GPP.py` để tải từng tài liệu trực tiếp từ 3GPP. ZIP được tạo lại có thể có thời gian đóng gói và mã kiểm tra khác.
