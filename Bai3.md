# Bài tập 3

### Phân tích sơ lược bối cảnh
Email có thông tin thay đổi:
- Ban đầu: check-in ngày mai, ở 3 ngày. 
- Sau đó khách thay đổi: check-in lùi 1 ngày và chỉ ở 2 ngày.
roomType = Suite không bị thay đổi. 
- Nếu mốc Hôm nay = 17/07/2026:
- Ngày mai = 18/07/2026 
- Lùi lại 1 ngày → 19/07/2026.

Vì vậy, expected output trong đề có mâu thuẫn: đề yêu cầu checkInDate = "18/07/2026", nhưng theo chính câu “mai tôi bận... check-in lùi lại 1 ngày”, kết quả hợp lý phải là 19/07/2026.


### Prompt đề xuất:
**VAI TRÒ:**
Bạn là AI chuyên phân tích email đặt phòng khách sạn.

**NHIỆM VỤ:**
Đọc toàn bộ email và trích xuất quyết định cuối cùng của khách hàng vào Java Record `BookingExtraction`.

**NGÀY THAM CHIẾU:**
Hôm nay là ngày: **17/07/2026**.

**QUY TẮC XỬ LÝ MÂU THUẪN:**

* Phân tích toàn bộ email trước khi đưa ra kết quả.
* Nếu khách thay đổi thông tin, ưu tiên yêu cầu thay đổi xuất hiện **sau cùng**.
* Thông tin cũ bị thay thế không được sử dụng.
* "Ngày mai" được tính dựa trên ngày tham chiếu.
* "Lùi lại 1 ngày" nghĩa là cộng thêm 1 ngày vào ngày check-in ban đầu.
* Không tự suy đoán thông tin không có trong email.
* Chỉ trả về JSON hợp lệ theo Schema.

**EMAIL:**
Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai.
À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi. Có gì liên hệ lại tôi.

**ĐỊNH DẠNG ĐẦU RA:**
{formatInstructions}

Chỉ trả về JSON, không Markdown, không giải thích, không thêm nội dung khác.


**Kết quả đúng theo logic của email**
```
{
"guestName": "Minh",
"checkInDate": "19/07/2026",
"durationNights": 2,
"roomType": "Suite"
}
```
