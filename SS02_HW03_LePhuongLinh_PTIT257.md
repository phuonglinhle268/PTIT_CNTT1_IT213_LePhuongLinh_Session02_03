# Bài 3: Phân tích Tài chính — Tính toán chi phí AI

## 1. Tính toán chi phí API

### Dữ liệu đầu vào

* Số hóa đơn: **10.000 hóa đơn/ngày**
* Input trung bình: **1.500 tokens/hóa đơn**
* Output trung bình: **500 tokens/hóa đơn**
* Thời gian tính chi phí tháng: **30 ngày**

Tổng token mỗi ngày:

**Input:**

```text
10.000 × 1.500 = 15.000.000 tokens = 15M tokens
```

**Output:**

```text
10.000 × 500 = 5.000.000 tokens = 5M tokens
```

---

## 2. Mô hình A — Direct API (DeepSeek Chat)

Giá:

* Input: **$0.14 / 1M tokens**
* Output: **$0.28 / 1M tokens**

### Chi phí Input mỗi ngày

```text
15M × $0.14 = $2.10
```

### Chi phí Output mỗi ngày

```text
5M × $0.28 = $1.40
```

### Tổng chi phí mỗi ngày

```text
$2.10 + $1.40 = $3.50/ngày
```

### Tổng chi phí mỗi tháng

```text
$3.50 × 30 = $105.00/tháng
```

**Kết quả Mô hình A:**

* **$3.50/ngày**
* **$105.00/30 ngày**

---

## 3. Mô hình B — OpenRouter gọi Gemini 2.5 Flash

Giá:

* Input: **$0.075 / 1M tokens**
* Output: **$0.30 / 1M tokens**

### Chi phí Input mỗi ngày

```text
15M × $0.075 = $1.125
```

### Chi phí Output mỗi ngày

```text
5M × $0.30 = $1.50
```

### Tổng chi phí mỗi ngày

```text
$1.125 + $1.50 = $2.625/ngày
```

### Tổng chi phí mỗi tháng

```text
$2.625 × 30 = $78.75/tháng
```

**Kết quả Mô hình B trước retry:**

* **$2.625/ngày**
* **$78.75/30 ngày**

Mô hình B rẻ hơn Mô hình A:

```text
$105.00 - $78.75 = $26.25/tháng
```

---

## 4. Tính chi phí thực tế của Mô hình B khi có lỗi và retry

Đề bài cho biết:

* Tỉ lệ lỗi/mất kết nối: **0.5%**
* Retry làm phát sinh thêm khoảng **5% tổng số token Input mỗi ngày**

Ta tính phần Input phát sinh thêm:

```text
15M × 5% = 0.75M tokens
```

### Chi phí retry mỗi ngày

Retry chỉ làm tăng chi phí Input:

```text
0.75M × $0.075 = $0.05625
```

### Tổng chi phí thực tế mỗi ngày

```text
$2.625 + $0.05625 = $2.68125/ngày
```

### Tổng chi phí thực tế mỗi tháng

```text
$2.68125 × 30 = $80.4375/tháng
```

Làm tròn:

**≈ $80.44/tháng**

### So sánh

| Phương án                       | Chi phí/ngày | Chi phí/30 ngày |
| ------------------------------- | -----------: | --------------: |
| Mô hình A – DeepSeek Direct API |    **$3.50** |     **$105.00** |
| Mô hình B – OpenRouter + Gemini |   **$2.625** |      **$78.75** |
| Mô hình B + Retry               | **$2.68125** |      **$80.44** |

Sau khi tính retry, Mô hình B vẫn rẻ hơn Mô hình A:

```text
$105.00 - $80.4375 = $24.5625/tháng
```

---

## 5. Phân tích các yếu tố phi tài chính

### 5.1. Vendor Lock-in

**Mô hình A – Direct API:**

* Phụ thuộc trực tiếp vào DeepSeek.
* Việc chuyển sang nhà cung cấp khác có thể yêu cầu thay đổi API integration và cấu hình.
* Mức độ phụ thuộc vào một vendor cao hơn.

**Mô hình B – API Aggregator:**

* Có thể tiếp cận nhiều model/provider thông qua một lớp API trung gian.
* Dễ chuyển đổi model hơn nếu aggregator hỗ trợ nhiều nhà cung cấp.
* Giảm sự phụ thuộc trực tiếp vào một model duy nhất.

**Ưu thế: Mô hình B.**

---

### 5.2. Latency

**Mô hình A:**

```text
Application → DeepSeek API
```

Có ít một lớp trung gian hơn nên về kiến trúc có khả năng giảm latency.

**Mô hình B:**

```text
Application → OpenRouter → Gemini
```

Có thêm một lớp mạng/API aggregator nên có thể phát sinh thêm latency.

**Ưu thế về kiến trúc: Mô hình A.**

---

### 5.3. SLA và độ ổn định

**Mô hình A:**

* Có ít thành phần trung gian hơn.
* Dễ xác định nguồn gây lỗi.
* Tuy nhiên, ứng dụng phụ thuộc trực tiếp vào khả năng sẵn sàng của DeepSeek.

**Mô hình B:**

* Có thêm OpenRouter nên có thêm một dependency.
* Có nguy cơ phát sinh lỗi ở cả aggregator hoặc model provider.
* Tuy nhiên, aggregator có thể giúp chuyển đổi giữa các model/provider nếu có cơ chế fallback phù hợp.

Do đó, cần đánh giá **SLA thực tế, uptime, rate limit, cơ chế retry và fallback** trước khi quyết định.

---

## 6. Quyết định kiến trúc

Nếu ưu tiên **chi phí và khả năng linh hoạt giữa nhiều model**, nên chọn:

**Mô hình B – OpenRouter + Gemini 2.5 Flash**

Vì:

* Chi phí thấp hơn.
* Có khả năng tiếp cận nhiều model/provider.
* Giảm mức độ phụ thuộc trực tiếp vào một nhà cung cấp model.
* Sau khi tính retry, chi phí vẫn thấp hơn đáng kể so với Direct API.

Nếu ưu tiên **độ đơn giản của kiến trúc, latency thấp và giảm số lượng dependency trung gian**, có thể chọn:

**Mô hình A – Direct API**

### Kết luận

Với bài toán R-Logistics, **Mô hình B là lựa chọn phù hợp hơn về tổng thể** nếu hệ thống có cơ chế retry, 
monitoring và fallback tốt. 
Mô hình B có chi phí thực tế khoảng **$80.44/tháng**, vẫn thấp hơn **$105/tháng** của Mô hình A, 
đồng thời mang lại tính linh hoạt cao hơn.

Tuy nhiên, trước khi triển khai lâu dài cần kiểm tra kỹ **SLA, latency, rate limit và độ ổn định của OpenRouter** 
để đảm bảo lợi thế về chi phí không đánh đổi quá nhiều về độ tin cậy của hệ thống.
