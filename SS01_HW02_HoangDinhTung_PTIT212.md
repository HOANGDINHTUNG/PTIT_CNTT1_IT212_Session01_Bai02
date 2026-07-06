### BÀI 2: Tối ưu Prompt (Giải nghĩa logic code Java)

**1. Nội dung Prompt sau khi tối ưu:**

> "Hãy giải thích ngắn gọn nguyên lý rẽ nhánh của các điều kiện (if/else) và ý nghĩa của các giá trị đầu ra tương ứng (như VIP, Standard) trong hàm `checkLevel` dưới đây dựa trên tham số truyền vào là điểm số (`points`)."

**2. Đoạn phản hồi dự kiến từ AI:**

> Hàm `checkLevel` dùng để phân loại hạng của thành viên dựa vào thông số điểm được cung cấp (`points`). Logic luồng xử lý bao gồm các rẽ nhánh sau:
>
> - **Nếu `points >= 1000` (đạt từ 1000 điểm trở lên):** Mã đi vào khối lệnh `if` và trả về `"VIP"`. Ý nghĩa: Khách hàng đạt đủ tối thiểu 1000 điểm sẽ được hệ thống xếp vào hạng khách VIP.
> - **Trường hợp còn lại (dưới 1000 điểm):** Mã tự động bỏ qua điều kiện `if` và thực thi câu lệnh trả về mặc định là `"Standard"`. Ý nghĩa: Những người chưa đủ 1000 điểm sẽ nằm ở nhóm khách hàng hạng Tiêu chuẩn (Standard).
