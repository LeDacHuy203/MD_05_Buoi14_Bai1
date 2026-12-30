# Bài 1 — Vận dụng cơ bản: "Khắc phục lỗi Scrape Metrics"

## 1. Phân tích nguyên nhân: `localhost` trong Docker Container trỏ đi đâu?

Trong cấu hình cũ (*legacy*):
```yaml
scrape_configs:
  - job_name: 'backend'
    static_configs:
      - targets: ['localhost:8080']
```

- Mỗi Docker container chạy trong một **network namespace riêng biệt**, có giao diện loopback (`127.0.0.1` / `localhost`) tách biệt hoàn toàn với máy chủ thật (Host).
- Khi Prometheus chạy trong Docker còn Backend chạy trực tiếp trên Host, chữ **`localhost:8080`** trong `prometheus.yml` sẽ trỏ vào **chính container Prometheus**, không phải máy Host.
- Bên trong container Prometheus chỉ có tiến trình Prometheus lắng nghe port `9090`, hoàn toàn không có tiến trình nào lắng nghe port `8080` → hệ điều hành từ chối kết nối ngay lập tức → trang `http://localhost:9090/targets` báo **`State: DOWN`** kèm lỗi **`dial tcp 127.0.0.1:8080: connect: connection refused`**.

---

## 2. Giải đáp câu bẫy: `metrics_path` cho Spring Boot

- **Endpoint mặc định của Prometheus:** `/metrics`.
- **Endpoint chuẩn của Spring Boot** (khi tích hợp `spring-boot-starter-actuator` + `micrometer-registry-prometheus`): **`/actuator/prometheus`**.
- **Có cần thêm chỉ thị `metrics_path` không?** → **BẮT BUỘC CÓ.**
  - Nếu chỉ sửa `localhost:8080` thành `host.docker.internal:8080` mà **quên** thêm `metrics_path: '/actuator/prometheus'`, Prometheus sẽ gọi vào `http://host.docker.internal:8080/metrics` và nhận lỗi **`404 Not Found`** → target vẫn tiếp tục báo **`State: DOWN`**.

---

## 3. File `prometheus.yml` đã sửa chuẩn xác

Xem file: [prometheus.yml](./prometheus.yml)

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "backend"
    metrics_path: "/actuator/prometheus"          # Bắt buộc cho Spring Boot Actuator
    static_configs:
      - targets: ["host.docker.internal:8080"]    # Trỏ ra máy Host (hoặc thay bằng IP thật của VPS, VD: 10.0.0.5:8080)
        labels:
          application: "ecommerce-backend"
```

### So sánh Trước & Sau khi sửa

| Hạng mục | Cấu hình cũ (Lỗi) | Cấu hình mới (Chuẩn) |
|---|---|---|
| Target | `localhost:8080` *(trỏ vào chính container Prometheus → `connection refused`)* | `host.docker.internal:8080` *(hoặc IP VPS thật)* |
| `metrics_path` | Không khai báo *(mặc định `/metrics` → `404 Not Found` với Spring Boot)* | `metrics_path: "/actuator/prometheus"` |
| Kết quả tại `/targets` | `State: DOWN` | `State: UP` |

---

## 4. Lưu ý quan trọng để chạy được trên Linux / VPS thật

1. **Khai báo `extra_hosts` trong `docker-compose.yml`:**
   - Trên Docker Desktop (Windows/macOS), `host.docker.internal` có sẵn.
   - Trên **Linux / VPS**, bắt buộc thêm `extra_hosts` trong [docker-compose.yml](./docker-compose.yml) để container phân giải được `host.docker.internal` sang IP cầu nối của máy Host:
     ```yaml
     extra_hosts:
       - "host.docker.internal:host-gateway"
     ```
   - Ngoài ra, kiểm tra firewall trên VPS (UFW/iptables) cho phép traffic từ subnet Docker (`172.17.0.0/16`) vào port `8080`, và đảm bảo Spring Boot listen trên `0.0.0.0:8080` (không khóa chặt ở `127.0.0.1` nếu scrape qua IP bridge).

2. **Đảm bảo Spring Boot đã mở endpoint `/actuator/prometheus`** trong `application.yml`:
   ```yaml
   management:
     endpoints:
       web:
         exposure:
           include: health,info,prometheus
   ```
