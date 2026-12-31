# Bài 1: Khắc phục lỗi Scrape Metrics

## 1. `localhost` trỏ đi đâu?

Khi Prometheus chạy trong Docker, `localhost` trỏ về **chính container Prometheus**, không phải máy Host. Mỗi container (ở chế độ mạng bridge mặc định) có network namespace và loopback riêng.

Trong container Prometheus không có tiến trình nào lắng nghe cổng 8080, nên kết nối bị từ chối: `State: DOWN`, `connection refused`. Backend trên Host vẫn có thể đang chạy bình thường.

## 2. Cấu hình đã sửa

File [prometheus.yml](prometheus.yml):

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'backend'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['host.docker.internal:8080']
```

| | Trước | Sau |
|---|---|---|
| `targets` | `localhost:8080` | `host.docker.internal:8080` |
| `metrics_path` | không khai báo (mặc định `/metrics`) | `/actuator/prometheus` |

Chọn địa chỉ target theo môi trường:

- **Docker Desktop (Windows/macOS):** `host.docker.internal` có sẵn.
- **Docker Engine trên Linux:** cần thêm `extra_hosts: "host.docker.internal:host-gateway"` (đã có trong [docker-compose.yml](docker-compose.yml)). Backend phải lắng nghe trên `0.0.0.0`, không chỉ `127.0.0.1`.
- **Backend trên VPS khác:** dùng `<IP_VPS>:8080` và mở firewall cho máy chạy Prometheus.

## 3. Bẫy: có cần `metrics_path` không?

**Có.** Prometheus mặc định gọi `/metrics`, còn Spring Boot Actuator cung cấp metrics tại `/actuator/prometheus`. Nếu chỉ sửa `targets`, kết nối sẽ thành công nhưng target vẫn `DOWN`, thường với lỗi `404 Not Found`.

Lưu ý: `/actuator/metrics` cũng tồn tại nhưng trả về JSON, Prometheus không đọc được.

Backend cần bật endpoint này:

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-registry-prometheus</artifactId>
  <scope>runtime</scope>
</dependency>
```

```properties
management.endpoints.web.exposure.include=health,prometheus
```

Nếu dùng Spring Security, cần cho phép Prometheus truy cập đường dẫn này, nếu không sẽ gặp lỗi 401/403.

## 4. Chạy và kiểm tra

1. Chạy Backend trên Host, kiểm tra: `curl http://localhost:8080/actuator/prometheus`
2. Khởi động Prometheus: `docker compose up -d`
3. Mở http://localhost:9090/targets, job `backend` phải có `State: UP`.
