# Demo bảng tin G5

## Cách chạy

1. Bấm đúp `run_demo.bat`. Trình duyệt tự mở http://127.0.0.1:8050.
2. Lần đầu máy có thể cần mạng để cài numpy. Hãy chạy thử một lần trước hôm trình bày. Những lần sau không cần mạng.
3. Muốn tắt thì đóng cửa sổ đen.

Máy cần Python 3.11 trở lên, không cần card đồ họa.

## Gợi ý trình bày, khoảng 3 phút

1. **Trang đầu:** 18 chủ đề có trong dữ liệu. Bấm một chủ đề để xem ai từng đọc.
2. **Vào một người đọc:** bấm "Mê Thể thao". Lịch sử ở bên phải, 10 tin G5 gợi ý ở giữa. Bấm người khác ở hàng trên để so sánh.
3. **Tài khoản của bạn:** bấm chủ đề "Ô tô", đọc 5 tin, rồi tải lại trang. Bảng tin chuyển sang Ô tô. Khung "Trước / Bây giờ" cho thấy thay đổi.
4. Bấm **"Xóa hết lịch sử"** để làm lại.

Ô tô, Ẩm thực và Sức khỏe đổi rõ nhất. Phim ảnh, Truyền hình và Video đổi ít.

## Nếu thầy hỏi

- **Model có chạy thật không?** Có. Mỗi lần tải trang, G5 chấm lại 5.369 tin của ngày 15/11/2019 cho người đang xem.
- **Bấm đọc thì model có học thêm không?** Không. Chỉ lịch sử của người đọc đổi, model đã huấn luyện giữ nguyên.
- **Người đọc có thật không?** 17 người là người đọc ẩn danh trong MIND, rút ngẫu nhiên theo nhóm, không chọn theo kết quả đẹp. Tài khoản trống thì không có trong dữ liệu.
- **Sao có người mê một chủ đề mà gợi ý lại khác?** Đó là kết quả thật của model. Ví dụ "Mê Truyền hình" và "Mê Thời tiết" không có tin nào đúng chủ đề đó trong 10 tin đầu.
- **Ảnh lấy ở đâu?** MIND không có ảnh, hình được vẽ theo chủ đề.

Thư mục `bundle` chứa dữ liệu MIND, đừng đưa lên GitHub hay web công khai.
