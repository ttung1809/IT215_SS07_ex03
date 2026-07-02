
---

# PHẦN 1. Phân tích bài toán (I/O)

## 1. Input (Request)

**Endpoint**

```http
POST /orders
```

**Request Body**

```json
{
    "product_id": 101,
    "quantity": 2
}
```

### Input Schema

| Trường     | Kiểu dữ liệu | Ý nghĩa             |
| ---------- | ------------ | ------------------- |
| product_id | int          | ID sản phẩm cần mua |
| quantity   | int          | Số lượng muốn mua   |

---

## 2. Output khi thành công

HTTP

```http
201 Created
```

Body

```json
{
    "message": "Tạo đơn hàng thành công",
    "order": {
        "order_id": 1,
        "product_id": 101,
        "quantity": 2,
        "total": 2400000.0
    }
}
```

---

## 3. Output khi thất bại

### Không tìm thấy sản phẩm

```http
404 Not Found
```

```json
{
    "detail": "Không tìm thấy sản phẩm"
}
```

---

### Quantity <= 0

```http
400 Bad Request
```

```json
{
    "detail": "Số lượng mua phải lớn hơn 0"
}
```

---

### Không đủ hàng

```http
400 Bad Request
```

```json
{
    "detail": "Sản phẩm không đủ số lượng trong kho"
}
```

---

# PHẦN 2. Thiết kế thuật toán

## Luồng xử lý

```text
Client gửi request
        │
        ▼
Tìm product theo product_id
        │
        ├────────────── Không tìm thấy
        │
        ▼
Raise 404
        │
        ▼
Kiểm tra quantity > 0 ?
        │
        ├──────── Không
        ▼
Raise 400
        │
        ▼
Kiểm tra stock đủ không?
        │
        ├──────── Không
        ▼
Raise 400
        │
        ▼
Trừ kho
        │
        ▼
Tạo order
        │
        ▼
append vào orders_db
        │
        ▼
Return 201 Created
```

---

## Các bước xử lý

1. Nhận dữ liệu từ client.
2. Tìm sản phẩm trong `products_db`.
3. Nếu không tồn tại → `raise HTTPException(404)`.
4. Kiểm tra `quantity > 0`.
5. Nếu sai → `raise HTTPException(400)`.
6. Kiểm tra tồn kho.
7. Nếu không đủ → `raise HTTPException(400)`.
8. Trừ số lượng trong kho.
9. Tạo đơn hàng.
10. Thêm vào `orders_db`.
11. Trả về `201 Created`.

---

# PHẦN 3. Mã nguồn hoàn chỉnh

```python
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel

app = FastAPI()

products_db = [
    {
        "id": 101,
        "name": "Bàn phím cơ",
        "stock": 5,
        "price": 1200000.0
    },
    {
        "id": 102,
        "name": "Chuột Gaming",
        "stock": 2,
        "price": 600000.0
    }
]

orders_db = []


class OrderCreate(BaseModel):
    product_id: int
    quantity: int


@app.post("/orders", status_code=status.HTTP_201_CREATED)
def create_order(data: OrderCreate):

    # Bước 1: Tìm sản phẩm
    product = next(
        (p for p in products_db if p["id"] == data.product_id),
        None
    )

    if product is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Không tìm thấy sản phẩm"
        )

    # Bước 2: Kiểm tra số lượng
    if data.quantity <= 0:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Số lượng mua phải lớn hơn 0"
        )

    # Bước 3: Kiểm tra tồn kho
    if data.quantity > product["stock"]:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Sản phẩm không đủ số lượng trong kho"
        )

    # Bước 4: Trừ kho
    product["stock"] -= data.quantity

    # Bước 5: Tạo đơn hàng
    order = {
        "order_id": len(orders_db) + 1,
        "product_id": product["id"],
        "quantity": data.quantity,
        "total": product["price"] * data.quantity
    }

    # Bước 6: Lưu đơn hàng
    orders_db.append(order)

    # Bước 7: Trả kết quả
    return {
        "message": "Tạo đơn hàng thành công",
        "order": order
    }
```

---

# Test Case 1 (Thành công)

Request

```http
POST /orders
```

```json
{
    "product_id":101,
    "quantity":2
}
```

Response

```http
201 Created
```

```json
{
    "message":"Tạo đơn hàng thành công",
    "order":{
        "order_id":1,
        "product_id":101,
        "quantity":2,
        "total":2400000
    }
}
```

Kho sau khi tạo

```text
Bàn phím cơ

stock

5

↓

3
```

---

# Test Case 2 (Không đủ kho)

Request

```json
{
    "product_id":102,
    "quantity":3
}
```

Hiện có

```text
stock = 2
```

Response

```http
400 Bad Request
```

```json
{
    "detail":"Sản phẩm không đủ số lượng trong kho"
}
```

---

# Test Case 3 (Quantity âm)

Request

```json
{
    "product_id":101,
    "quantity":-1
}
```

Response

```http
400 Bad Request
```

```json
{
    "detail":"Số lượng mua phải lớn hơn 0"
}
```

---

# Test Case 4 (Quantity = 0)

Request

```json
{
    "product_id":101,
    "quantity":0
}
```

Response

```http
400 Bad Request
```

```json
{
    "detail":"Số lượng mua phải lớn hơn 0"
}
```

---

# Test Case 5 (Không tìm thấy sản phẩm)

Request

```json
{
    "product_id":999,
    "quantity":1
}
```

Response

```http
404 Not Found
```

```json
{
    "detail":"Không tìm thấy sản phẩm"
}
```

---

# Tư duy giải bài

Khi gặp các bài CRUD FastAPI có nhiều điều kiện, hãy luôn theo thứ tự:

1. **Tìm dữ liệu** (ID có tồn tại không?).
2. **Kiểm tra dữ liệu đầu vào** (quantity, price, age...).
3. **Kiểm tra nghiệp vụ** (đủ tồn kho, đủ số dư, quyền truy cập...).
4. **Nếu sai → `raise HTTPException` ngay** để dừng xử lý.
5. **Nếu đúng → cập nhật dữ liệu → lưu → trả kết quả**.

Đây là tư duy **"Guard Clauses" (đúng thì xử lý tiếp, sai thì dừng ngay)**, giúp code rõ ràng và tránh lọt các luồng xử lý lỗi.
