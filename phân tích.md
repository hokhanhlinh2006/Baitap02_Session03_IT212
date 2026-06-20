BÀI 2: TỐI ƯU PROMPT (THIẾT KẾ PROMPT TÓM TẮT & HỆ THỐNG HÓA TÀI LIỆU HỌC TẬP)
1. Nội dung Prompt sau khi tối ưu

Hãy đóng vai một Giảng viên Java giàu kinh nghiệm, có khả năng giảng dạy trực quan và dễ hiểu cho sinh viên mới học.

Dựa trên đoạn tài liệu về Java Garbage Collection được cung cấp, hãy thực hiện các yêu cầu sau:

Tóm tắt kiến thức dưới dạng bảng so sánh giữa Young Generation và Old Generation.
Bảng phải gồm các tiêu chí:
Các vùng con bên trong
Loại đối tượng lưu trữ
Điều kiện kích hoạt Garbage Collection
Tốc độ thực thi của Garbage Collection
Sau bảng so sánh, hãy tạo một sơ đồ ASCII đơn giản mô tả đường đi của một đối tượng từ khi được tạo bằng từ khóa new cho tới khi được thăng cấp (Promote) sang Old Generation.
Giải thích ngắn gọn ý nghĩa của Minor GC và Full GC.
Trình bày kết quả rõ ràng, dễ học thuộc và dễ ôn tập.

Xuất kết quả bằng Markdown.

2. Phản hồi từ AI sau khi chạy thử Prompt tối ưu
# Tóm tắt Java Garbage Collection (GC)

## Bảng so sánh Young Generation và Old Generation

| Tiêu chí | Young Generation | Old Generation |
|-----------|-----------------|----------------|
| Các vùng con bên trong | Eden Space, Survivor S0, Survivor S1 | Không chia thành Eden/Survivor |
| Loại đối tượng lưu trữ | Đối tượng mới tạo, vòng đời ngắn | Đối tượng tồn tại lâu dài |
| Điều kiện kích hoạt GC | Khi Eden Space đầy → Minor GC | Khi Old Generation đầy → Major GC / Full GC |
| Tốc độ thực thi GC | Nhanh hơn | Chậm hơn |
| Ảnh hưởng hệ thống | Ít ảnh hưởng | Có thể gây Stop-The-World |

---

## Sơ đồ đường đi của đối tượng trong Heap

new Object()
|
v
+-------------+
| Eden Space  |
+-------------+
|
| Minor GC
v
+-------------+
| Survivor S0 |
+-------------+
|
| Minor GC
v
+-------------+
| Survivor S1 |
+-------------+
|
| Sống sót nhiều lần
v
+----------------+
| Old Generation |
+----------------+
|
| Full GC
v
Đối tượng không còn tham chiếu
=> Giải phóng bộ nhớ

---

## Ghi nhớ nhanh

Minor GC:
- Xảy ra ở Young Generation.
- Nhanh.
- Thường xuyên.

Full GC:
- Xảy ra ở Old Generation hoặc toàn bộ Heap.
- Chậm hơn nhiều.
- Có thể gây Stop-The-World.
  Kết luận

Prompt tối ưu đã bổ sung đầy đủ:

Role: Giảng viên Java.
Goal: Tóm tắt cơ chế GC.
Context: Dựa trên tài liệu được cung cấp.
Constraint: Phải tạo bảng so sánh và sơ đồ ASCII.
Format: Markdown trực quan, dễ học và dễ ghi nhớ.

Nhờ đó kết quả học tập có cấu trúc rõ ràng hơn nhiều so với prompt ban đầu chỉ yêu cầu "tóm tắt".