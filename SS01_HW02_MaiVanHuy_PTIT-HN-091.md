Prompt sau khi tối ưu: Hãy giải thích ngắn gọn logic nghiệp vụ của hàm Java sau. Mô tả điều kiện rẽ nhánh (if), giá trị đầu vào points, và kết quả trả về tương ứng khi khách hàng đạt hoặc không đạt ngưỡng điểm 1000.

Phản hồi mẫu từ AI:
Hàm checkLevel(int points) dùng để xác định hạng thành viên dựa trên số điểm tích lũy của khách hàng.

Nếu points >= 1000, hàm trả về "VIP", nghĩa là khách hàng đạt hạng VIP.
Nếu points < 1000, hàm trả về "Standard", nghĩa là khách hàng ở hạng tiêu chuẩn.

Ví dụ: checkLevel(1200) trả về "VIP", còn checkLevel(800) trả về "Standard".