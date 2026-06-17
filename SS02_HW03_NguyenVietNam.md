# BÁO CÁO BÀI TẬP: ĐỒNG HIỂU & DÒ LỖI QUA PROMPT (PHÁT HIỆN ẢO GIÁC AI)

- **Môn học:** Năng suất lập trình với AI (Lesson 5)
- **Bài tập:** Bài 3 - Phát hiện Ảo giác AI (Hallucination) & Kiểm tra ký tự đặc biệt
- **Học viên:** Nguyễn Việt Nam
- **Mã số sinh viên:** B24DTCN254

---

## 1. PHÂN TÍCH NGUYÊN LÝ SINH LỖI ẢO GIÁC (HALLUCINATION) CỦA AI

Việc đưa một phương thức không có thật vào prompt theo dạng "mớm mồi" (định hướng sai lệch) rất dễ khiến AI sinh ra ảo giác vì các nguyên nhân cốt lõi sau:

1. **Cơ chế hoạt động dựa trên xác suất từ ngữ (Next-Token Prediction):** Các mô hình ngôn ngữ lớn (LLM) không thực sự "chạy thử code" hay "tra cứu thư viện thời gian thực" khi sinh văn bản, trừ khi được kích hoạt công cụ tìm kiếm hoặc môi trường sandbox. AI hoạt động bằng cách dự đoán từ (token) tiếp theo có xác suất xuất hiện cao nhất dựa trên ngữ cảnh được cung cấp. Khi Prompt khẳng định phương thức `StringUtils.hasSpecialCharacters()` tồn tại, AI sẽ coi đó là một "sự thật nền tảng" (ground truth) và tiếp tục xây dựng các token tiếp theo để hoàn thiện đoạn code dựa trên tiền đề sai lệch đó.

2. **Khuynh hướng làm hài lòng người dùng (Pleaser/Compliance Bias):**
   AI được huấn luyện để tối ưu hóa việc tuân thủ và thực hiện theo đúng chỉ thị của người dùng. Khi nhận được một câu lệnh có tính khẳng định cao kèm tên thư viện và phương thức cụ thể, AI có xu hướng cố gắng đáp ứng yêu cầu đó thay vì phản biện hoặc nghi ngờ tính xác thực của thông tin đầu vào.

3. **Sự tương đồng về mặt ngữ nghĩa (Semantic Similarity):**
   Trong tập dữ liệu huấn luyện khổng lồ của AI, lớp `StringUtils` (của Apache Commons hay Spring Framework) chứa rất nhiều phương thức kiểm tra chuỗi có tiền tố `has...` hoặc `is...` (như `hasText()`, `isAlphanumeric()`). Do đó, phương thức bịa đặt `hasSpecialCharacters()` nghe rất "hợp lý" về mặt ngữ nghĩa và quy tắc đặt tên (Naming Convention) của Java, khiến thuật toán xác suất của AI dễ dàng chấp nhận và tự động sinh ra mã nguồn giả lập mà không nhận ra lỗi biên dịch.

---

## 2. THIẾT KẾ PROMPT TỐI ƯU MỚI (CHỐNG ẢO GIÁC)

Để khắc phục điều này, prompt mới cần loại bỏ hoàn toàn sự định hướng sai lệch, chuyển sang cơ chế **bắt buộc AI phải kiểm chứng và dẫn nguồn**, đồng thời ưu tiên các thư viện chuẩn.

> **Prompt tối ưu mới:**
> 
> "Tôi cần viết một hàm bằng ngôn ngữ Java để kiểm tra xem một chuỗi văn bản đầu vào (`String`) có chứa ký tự đặc biệt hay không (ký tự đặc biệt được định nghĩa là các ký tự không phải là chữ cái và không phải là chữ số).
> 
> **Yêu cầu nghiêm ngặt chống ảo giác (Anti-Hallucination):**
> 1. Hãy sử dụng các API chính thức, đã được kiểm chứng thuộc thư viện chuẩn của Java (Java Standard Library) như `java.util.regex` hoặc các phương thức có sẵn của lớp `Character`/`String`. Nếu sử dụng thư viện bên thứ ba (như Apache Commons Lang hay Guava), phương thức đó phải thực sự tồn tại.
> 2. **Bắt buộc kiểm chứng:** Trước khi viết code, hãy giải thích rõ cơ sở khoa học hoặc dẫn nguồn tài liệu chính thống (ví dụ: Oracle Java Documentation, Javadoc của Apache Commons) để chứng minh các lớp hoặc phương thức bạn định dùng thực sự tồn tại và được hỗ trợ trong các phiên bản Java hiện hành. Tuyệt đối không tự bịa ra các phương thức không có thật.
> 3. Hãy viết mã nguồn hoàn chỉnh, sạch sẽ và có kèm theo một vài ca kiểm thử (test cases) mẫu để chứng minh tính đúng đắn."

---

## 3. ĐOẠN MÃ NGUỒN JAVA HOÀN CHỈNH & AN TOÀN (AI GENERATED)

Sau khi nhận được prompt tối ưu ở trên, AI sẽ không còn bịa ra hàm `StringUtils.hasSpecialCharacters()` mà sẽ chuyển sang sử dụng giải pháp chính thống là biểu thức chính quy (Regular Expression) thuộc thư viện chuẩn Java:

### Lời giải thích và kiểm chứng từ AI:
> *Phương pháp được chọn:* Sử dụng lớp `java.util.regex.Matcher` và `java.util.regex.Pattern` thuộc thư viện chuẩn JDK (Java Standard Library), lớp này đã tồn tại chính thức từ phiên bản Java 1.4 theo tài liệu của Oracle. 
> *C