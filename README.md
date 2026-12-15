# Session 14 - Bài 3: Đứng trên vai người khổng lồ (Import Template)

## 1. Template Grafana Dashboards sử dụng
* **Template:** JVM (Micrometer)
* **Dashboard ID:** `4701` (trên Grafana Labs Dashboards: `https://grafana.com/grafana/dashboards/4701-jvm-micrometer/`)

---

## 2. Các bước Import Dashboard bằng ID `4701`
1. Truy cập giao diện Grafana (`http://localhost:3000`).
2. Trên thanh menu bên trái, chọn **Dashboards** -> **New** -> **Import**.
3. Tại ô **Find and import dashboard** (hoặc **Grafana.com URL or ID**), nhập ID `4701` và nhấn **Load**.
4. Ở mục **Prometheus** (bên dưới phần cấu hình), chọn đúng **Data source** Prometheus của bạn.
5. Nhấn **Import** để hoàn tất và mở Dashboard.

---

## 3. 3 biểu đồ quan trọng nhất cho ứng dụng Java & ý nghĩa
1. **Heap Memory (Bộ nhớ Heap):**
   * **Ý nghĩa:** Hiển thị dung lượng vùng nhớ Heap đang sử dụng so với giới hạn tối đa (`used` / `committed` / `max`), nơi lưu trữ các object của ứng dụng Java. Nếu Heap luôn tiệm cận mức `max` và không giảm sau GC, ứng dụng dễ gặp **Memory Leak** hoặc lỗi `OutOfMemoryError: Java heap space`.
2. **Garbage Collection (GC Time / Pause Duration):**
   * **Ý nghĩa:** Phản ánh thời gian và tần suất bộ thu gom rác (GC) dọn dẹp bộ nhớ. Khi GC chạy quá lâu hoặc liên tục (*Stop-The-World*), các luồng xử lý bị tạm dừng, làm tăng độ trễ (latency) và giảm thông lượng (throughput) của ứng dụng.
3. **JVM Threads / Live Threads (Số lượng luồng hoạt động):**
   * **Ý nghĩa:** Theo dõi số lượng thread đang sống trong JVM (`live`, `daemon`, `peak`). Số thread tăng đột biến bất thường có thể báo hiệu rò rỉ thread, tắc nghẽn đồng bộ hóa (`BLOCKED`) hoặc quá tải xử lý request đồng thời.

---

## 4. Giải thích câu hỏi bẫy: Khắc phục lỗi "No data" do biến `application` trống
* **Nguyên nhân:** Dashboard ID `4701` lọc dữ liệu theo biến template `application` (ánh xạ tới tag/label `application` trên metrics Micrometer/Prometheus). Nếu file `application.yml` (hoặc `application.properties`) của Spring Boot thiếu tag `application`, biến `application` trên Grafana sẽ rỗng và các biểu đồ không có dữ liệu khớp điều kiện.
* **Cách khắc phục trong `application.yml`:** Bổ sung `application: <ten-ung-dung>` dưới `management.metrics.tags`:
  ```yaml
  spring:
    application:
      name: my-spring-boot-app

  management:
    metrics:
      tags:
        application: ${spring.application.name}