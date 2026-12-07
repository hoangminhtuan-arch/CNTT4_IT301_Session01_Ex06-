# **Phân tích lỗi: chia lô đơn hàng cho kho**

## **1\. Kiểu dữ liệu của batch / 2; biểu thức chia đôi làm tròn lên**

**Phép chia/ trong Python trả về kiểu dữ liệu float.**

**Vì vậy, khi chia lô đơn hàng có thể xuất hiện số thập phân như 312.5 đơn**

**Biểu thức chia đôi làm tròn lên, chỉ sử dụng số nguyên:**

**batch \= (batch \+ 1\) // 2**  
**Kiểm tra với 625 đơn:**

**(625 \+ 1\) // 2 \= 626 // 2 \= 313**

**Kết quả: Hai lô có 313 và 312 đơn**

## **2\. Chạy tay 1.000 đơn, sức chứa 500**

| Lượt | batch trước | Điều kiện batch \>= capacity | batch sau |
| ----- | ----- | ----- | ----- |
| **1** | **1000** | **1000 \>= 500 (True)** | **500** |
| **2** | **500** | **500 \>= 500 (True)** | **250** |
| **3** | **250** | **250 \>= 500 (False)** | **Dừng** |

**Nguyên nhân: Điều kiện batch \>= capacity khiến chương trình tiếp tục chia đơn đã bằng sức chứa tối đanên lô 1.000 đơn bị chia thừa một lần.**

**Cách sửa điều kiện:**

```
while batch > capacity:
```

**Khi số đơn bằng sức chứa thì vòng lặp dừng, không chia thêm.**

## **3\. Vì sao capacity \= 0 làm vòng lặp không dừng**

**Khi capacity \= 0, điều kiện batch \>= capacity luôn đúng với batch không âm.**

**Ví dụ với batch \= 100:**

| Lượt | batch |
| ----- | ----- |
| **1** | **100** |
| **2** | **50** |
| **3** | **25** |
| **4** | **13** |
| **5** | **7** |
| **6** | **4** |
| **7** | **2** |
| **8** | **1** |
| **9** | **1** |

**Khi batch bằng 1, phép chia đôi làm tròn lên vẫn cho kết quả 1\. Vì vậy, vòng lặp không thể kết thúc.**

**Kiểm tra cần thêm trước vòng lặp:**

```
if capacity <= 0:
    return None
```

**Việc kiểm tra này giúp phát hiện sức chứa không hợp lệ và tránh vòng lặp vô hạn.**

## **4\. Số lần chia đôi theo n**

**Với sức chứa capacity \= 500:**

| n | Số lần chia |
| ----- | ----- |
| **1.000** | **1** |
| **10.000** | **5** |
| **100.000** | **8** |
| **1.000.000** | **11** |

## **5\. Vì sao là O(log n)**

**Mỗi lần lặp, số đơn hàng được chia đôi.**

**Vòng lặp tiếp tục cho đến khi số đơn không vượt quá sức chứa.**

**Vì mỗi lần lặp làm giảm số lượng đơn hàng xuống khoảng một nửa nên số lần lặp tăng theo hàm logarit.**

**Do đó, độ phức tạp thời gian của thuật toán là O(log n) chứ không phải O(n).**

## **6\. Ước lượng với 8.000.000 đơn**

**Với 1.000.000 đơn cần 11 lần chia đôi.**

**8.000.000 đơn gấp 8 lần 1.000.000 đơn.**

**Vì:**

```
log2(8) = 3
```

**Nên số lần chia đôi ước lượng là:**

```
11 + 3 = 14 lần
```

**Kết luận: Với 8.000.000 đơn và sức chứa 500, dự kiến cần 14 lần chia đôi.**

**Kiểm chứng bằng chương trình:**

```
print("8.000.000 đơn, lô tối đa 500:", split_batches(8000000, 500))
```

**Kết quả:**

```
8.000.000 đơn, lô tối đa 500: (14, 489)
```

