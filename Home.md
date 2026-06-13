# Industrial IoT Platform — Tài Liệu Dự Án

> Hệ thống giám sát và điều khiển nhà máy công nghiệp đa vùng (Multi-Region Industrial IoT Monitoring & Control Platform)

## 📚 Mục Lục Tài Liệu

| Tài liệu | Mô tả |
|----------|-------|
| **[BRD — Business Requirements Document](BRD)** | Phân tích nghiệp vụ, mục tiêu kinh doanh, stakeholder, lộ trình triển khai, phân tích rủi ro & ROI |
| **[URD — User Requirements Document](URD)** | Phân tích người dùng (personas), user stories, use cases, luồng công việc |
| **[SRS — Software Requirements Specification](SRS)** | Đặc tả kỹ thuật chi tiết: kiến trúc, 12 component, API specs, data models, yêu cầu phi chức năng |

## 🏭 Tổng Quan Dự Án

**Industrial IoT Platform** là nền tảng giám sát và điều khiển công nghiệp, cho phép:

- **Thu thập dữ liệu** thời gian thực từ máy móc/PLC qua Modbus, OPC-UA, MQTT, Siemens S7
- **Giám sát real-time** trạng thái máy móc, dây chuyền sản xuất qua Web Portal & Mobile App
- **Điều khiển từ xa** máy móc với RBAC và audit log
- **Cảnh báo thông minh** đa kênh (Email, SMS, Push) với rule engine
- **Phân tích dữ liệu** — OEE, predictive maintenance, anomaly detection
- **Triển khai đa vùng** — Hà Nội, Hồ Chí Minh, Đà Nẵng

## 🛠 Công Nghệ Chính

| Layer | Công Nghệ |
|-------|-----------|
| Edge Gateway | Go, Linux/ARM |
| MQTT Broker | EMQX 5.x |
| Message Bus | Apache Kafka |
| Microservices | Go 1.22+ / Java 21 |
| Time-Series DB | TimescaleDB (PostgreSQL 16) |
| Main DB | PostgreSQL 16 |
| Cache | Redis Cluster |
| Object Storage | MinIO / S3 |
| Auth | Keycloak (OAuth2/OIDC) |
| API Gateway | Kong + BFF |
| Web Portal | React 19 + TypeScript + MUI 6 |
| Mobile App | Flutter 3.x |
| Observability | Prometheus + Grafana + Loki |
| Infrastructure | Kubernetes + Terraform + Ansible |

## 📐 Kiến Trúc Tổng Thể

```
                         ┌─────────────────────────────────┐
                         │         CLOUD (Kubernetes)       │
                         │                                  │
  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌───────────┐  │
  │  API     │  │  Auth    │  │ Command  │  │Telemetry  │  │
  │ Gateway  │  │ Service  │  │ Service  │  │ Service   │  │
  └────┬─────┘  └────┬─────┘  └────┬─────┘  └─────┬─────┘  │
       │              │             │               │        │
  ┌────┴──────────────┴─────────────┴───────────────┴────┐  │
  │                    Message Bus (Kafka)                 │  │
  └────┬──────────────┬──────────────────────────────────┘  │
       │              │                                      │
  ┌────┴────┐  ┌──────┴──────┐  ┌──────────┐ ┌──────────┐  │
  │  Alarm  │  │Notification │  │Analytics │ │ Device   │  │
  │ Service │  │  Service    │  │ Service  │ │ Service  │  │
  └─────────┘  └─────────────┘  └──────────┘ └──────────┘  │
       │              │             │               │        │
  ┌────┴──────────────┴─────────────┴───────────────┴────┐  │
  │                  Data Stores                          │  │
  │  [TimescaleDB] [PostgreSQL] [Redis] [MinIO]          │  │
  └──────────────────────────────────────────────────────┘  │
                          └─────────────────────────────────┘
                               ▲          ▲          ▲
                               │  MQTT    │  MQTT    │  MQTT
                               │          │          │
                    ┌──────────┴──┐ ┌─────┴─────┐ ┌─┴──────────┐
                    │ Edge HN     │ │ Edge HCM  │ │ Edge DN     │
                    └─────────────┘ └───────────┘ └────────────┘
```

## 🔗 Liên Kết

- [Repository](https://github.com/hoanghiep8921/industrial-iot-platform)
- [BRD — Business Requirements Document](BRD)
- [URD — User Requirements Document](URD)
- [SRS — Software Requirements Specification](SRS)
