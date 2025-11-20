# Demo-K-Means
Minh họa cách thuật toán phân cụm K-Means 
1.	Mục tiêu Cài đặt
Minh họa cách thuật toán phân cụm K-Means hoạt động để phân biệt giữa các điểm dữ liệu smart contract được coi là "có hại" (vulnerable/harmful) và "không có hại" (clean/non-harmful)
2.	Phương pháp áp dụng: dùng Thuật toán phân cụm K-Means
Thuật toán K-Means được chọn để phân cụm dữ liệu thành K nhóm dựa trên sự tương đồng về đặc trưng. Mục tiêu là xác định tâm cụm (centroids) và đo khoảng cách đường thẳng ngắn nhất giữa hai điểm trong không gian (Euclidean) để gán mỗi đối tượng vào cụm gần nhất
3.	Công cụ - Môi trường
Ngôn ngữ: Python
Thư viện: NumPy để xử lý số học, Pandas để xử lý dữ liệu, Scikit-learn để thực hiện phân cụm K-Means, Matplotlib để vẽ biểu đồ minh họa trực quan).
4.	Kịch bản giả đỉnh dữ liệu Minh họa
Vì dữ liệu thực tế (Smartbugs, SolidiFi) quá lớn và không được cung cấp, chúng ta sẽ tạo một tập dữ liệu giả định nhưng có cấu trúc mô phỏng đặc trưng của các hợp đồng có hại/không có hại, dựa trên hai đặc trưng quan trọng:
-	Đặc trưng 1: Độ phức tạp của bytecode (Bytecode Complexity)
Hợp đồng có hại thường có độ phức tạp giao dịch cao.
-	Đặc trưng 2: Tỷ lệ gọi hàm ra ngoài (External Calls Ratio)
Hợp đồng có lỗ hổng tái nhập (Reentrancy) thường có tỷ lệ lời gọi bên ngoài cao.
Loại Hợp đồng	Độ phức tạp bytecode (Complexity)	Tỷ lệ gọi hàm ra ngoài (External Calls)
Bình thường (Non-harmful)	Độ phức tạp thấp, phân tán rộng nghĩa là mã byte không quá rối, không có nhiều thao tác giao dịch nguy hiểm	Tỷ lệ gọi hàm ra ngoài thấp nghĩa là hiếm khi gọi sang contract khác, nên ít nguy cơ bị tấn công kiểu tái nhập.
Có hại (Harmful)	Độ phức tạp rất cao và tập trung thành cụm => mã byte phức tạp, có nhiều thao tác nhạy cảm liên quan đến tài chính.	Tỷ lệ gọi hàm ra ngoài cao và tập trung nghĩa là thường xuyên gọi sang contract khác, dễ phát sinh lỗ hổng Reentrancy.
Thuật toán K-Means sẽ phân cụm thành K=5 và chúng ta sẽ tìm xem cụm nào (Centroid) đại diện cho hành vi "Có hại" (giá trị Độ phức tạp bytecode và Tỷ lệ gọi hàm ra ngoài cao).	
5.	Giải thích từng bước là kết luận
5.1 Giải thích mã nguồn
Bước	Mô tả hành động	Ý nghĩa / Mục đích trong nghiên cứu
1. Tạo Dữ liệu	Tạo 5 nhóm (cụm) dữ liệu giả định: trong đó có 3 cụm “bình thường” (Non-harmful) với giá trị thấp và trung bình, và 2 cụm “có hại” (Harmful) với giá trị rất cao.	Mô phỏng đúng bản chất dữ liệu thực tế của bài báo: phần lớn hợp đồng là bình thường, chỉ khoảng 3% là hợp đồng có hại và thường nằm thành cụm riêng biệt.
2. Tiền xử lý dữ liệu	Chuẩn hóa dữ liệu bằng StandardScaler, đưa các đặc trưng về cùng thang đo (mean = 0, std = 1).	Giúp mô hình tính khoảng cách Euclidean chính xác hơn. Không feature nào chi phối quá mạnh, đảm bảo quá trình phân cụm công bằng.
3. Chạy thuật toán K-Means (K=5)	Thực thi thuật toán phân cụm K-Means với K = 5 cụm, giống như trong nghiên cứu.	Tái tạo đúng kết quả của bài báo: nghiên cứu xác định rằng K=5 là số cụm tối ưu để tách dữ liệu thành nhóm có hại và không có hại.
4. Phân tích tâm cụm (Centroids)	Tính lại tâm cụm trên dữ liệu gốc (không chuẩn hóa), sau đó sắp xếp theo độ phức tạp trung bình.	Giúp nhận diện các cụm có hành vi bất thường: những cụm có độ phức tạp opcode cao hoặc tỷ lệ gọi hàm ngoài cao. Đây chính là các cụm tương ứng Cluster 2 và 4 trong bài báo – nơi tập trung phần lớn hợp đồng có hại.
5.2	Kết quả minh họa
Phân tách trực quan (Visual Separation) khi vẽ biểu đồ phân tán (scatter plot) dựa trên 2 đặc trưng: Độ phức tạp Opcode (Complexity) và Tỷ lệ gọi hàm ra ngoài (External Calls Ratio). Ta quan sát được:
•	Một hoặc hai cụm nhỏ nằm tách biệt → chính là các hợp đồng có hại (harmful)
•	Các cụm lớn và phân bố rộng → đại diện cho các hợp đồng bình thường (non-harmful)
Điều này cho thấy dữ liệu có hại thật sự tạo ra các nhóm riêng biệt dễ nhận diện:
•	Cụm nào có giá trị trung bình Độ phức tạp Opcode (Avg_Complexity) cao nhất
•	Và đồng thời có Tỷ lệ gọi hàm ra ngoài (Avg_External_Ratio) cao
	chính là cụm được K-Means xếp vào nhóm hành vi bất thường / có hại. Đây là những điểm dữ liệu mang đặc trưng giống với các hợp đồng dễ bị khai thác (ví dụ: lỗi Reentrancy, lỗi số học).
Kết luận của minh họa:
•	Những điểm dữ liệu "có hại" được gom lại vào các cụm riêng biệt
•	Không cần nhãn dữ liệu ban đầu nhưng mô hình vẫn tự phát hiện bất thường
•	Điều này chứng minh thuật toán K-Means thực sự có khả năng phân biệt hành vi bất thường trong smart contract
	Mô phỏng thành công cách nghiên cứu trong bài báo phát hiện lỗ hổng Smart Contract bằng học máy không giám sát.
