# BÀI 2: Tối ưu Prompt - Tóm tắt & Hệ thống hóa Tài liệu học tập

## 1. Nội dung Prompt sau khi tối ưu

```
Hãy đóng vai một Giảng viên Java giàu kinh nghiệm, có khả năng giảng dạy các khái niệm kỹ thuật một cách trực quan và dễ hiểu cho sinh viên mới học.

Nhiệm vụ của bạn là đọc nội dung tài liệu về cơ chế Garbage Collection (GC) trong Java và tóm tắt lại kiến thức một cách có hệ thống.

Yêu cầu đầu ra:
1. Trình bày dưới dạng bảng so sánh giữa Young Generation và Old Generation theo các tiêu chí:
   - Các vùng con bên trong.
   - Loại đối tượng lưu trữ.
   - Điều kiện kích hoạt Garbage Collection (GC).
   - Tốc độ thực thi của GC.

2. Sau bảng so sánh, hãy tạo một sơ đồ ASCII đơn giản mô tả đường đi của một đối tượng trong Heap:
   - Đối tượng được tạo bằng từ khóa new.
   - Được cấp phát vào Eden Space.
   - Khi Minor GC xảy ra, đối tượng còn sống được chuyển qua Survivor Space.
   - Sau nhiều lần sống sót qua Minor GC, đối tượng được promoted sang Old Generation.

3. Chỉ sử dụng thông tin xuất hiện trong tài liệu được cung cấp, không thêm các kiến thức ngoài phạm vi tài liệu.

Hãy trình bày ngắn gọn, rõ ràng và dễ ghi nhớ cho mục đích học tập.
```

---

# 2. Phản hồi từ AI sau khi chạy thử Prompt tối ưu

## Bảng so sánh Young Generation và Old Generation

| Tiêu chí                   | Young Generation                                                      | Old Generation                                                                               |
| -------------------------- | --------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| **Các vùng con bên trong** | Bao gồm Eden Space và hai vùng Survivor (S0, S1)                      | Không được chia thành các vùng con trong tài liệu                                            |
| **Loại đối tượng lưu trữ** | Các đối tượng mới được tạo ra và các đối tượng có thời gian sống ngắn | Các đối tượng có thời gian sống dài sau khi được promoted                                    |
| **Điều kiện kích hoạt GC** | Khi Eden Space đầy sẽ kích hoạt Minor GC                              | Khi Old Generation đầy sẽ kích hoạt Major GC hoặc Full GC                                    |
| **Tốc độ thực thi của GC** | Nhanh hơn do chỉ xử lý vùng Young Generation                          | Chậm hơn, Full GC tốn nhiều thời gian vì phải quét toàn bộ Heap và có thể gây Stop-the-world |

---

## Sơ đồ ASCII mô tả vòng đời của đối tượng trong Heap

```text
              Tạo đối tượng
                   |
                new Object()
                   |
                   v
             +-------------+
             | Eden Space  |
             +-------------+
                   |
           Eden đầy → Minor GC
                   |
                   v
             +-------------+
             | Survivor S0 |
             | hoặc S1     |
             +-------------+
                   |
      Sống sót qua nhiều lần Minor GC
                   |
                   v
             +----------------+
             | Old Generation |
             +----------------+
                   |
          Old đầy → Major/Full GC
                   |
                   v
          Dọn dẹp các đối tượng
          không còn được sử dụng
```

---

## Kết luận

Prompt sau khi tối ưu đã áp dụng đầy đủ các kỹ thuật đặt Prompt cho học tập:

* **Role (Vai trò):** Đóng vai Giảng viên Java giàu kinh nghiệm.
* **Goal (Mục tiêu):** Tóm tắt và hệ thống hóa kiến thức về Garbage Collection.
* **Constraint (Ràng buộc):** Chỉ sử dụng thông tin trong tài liệu, tập trung vào các tiêu chí được yêu cầu.
* **Format (Định dạng):** Trả về bảng so sánh và sơ đồ ASCII trực quan.

Nhờ đó, kết quả đầu ra không chỉ là một đoạn tóm tắt thông thường mà trở thành tài liệu học tập có cấu trúc, dễ ghi nhớ và dễ hình dung quá trình hoạt động của Garbage Collection trong Java.

```
```
