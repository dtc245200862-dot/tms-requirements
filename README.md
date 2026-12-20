# TMS — Hệ thống Quản lý Đào tạo (ICTU) — Requirements Management

> **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)  
> **Mô tả:** Quản lý yêu cầu cho dự án Hệ thống Quản lý Đào tạo (TMS) — ICTU bằng **GitHub Issues & Projects**  
> **Quy mô nhóm:** 12 thành viên (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead) | **Thời gian:** 12 tháng | **Mô hình:** Hybrid (Upfront Planning + Agile/Scrum)

---

## 1. Phân cấp Yêu cầu (Requirement Hierarchy)

| Cấp độ | Ký hiệu | Cách quản lý trên GitHub |
| :--- | :--- | :--- |
| **Business Need** | `NEED` | Issue (gắn label `NEED-01`..`NEED-03`) + **Milestone** theo Phase |
| **Feature** | `FEAT` | Epic Issue gắn label **`feature`** + Task List trỏ tới các UC con |
| **Use Case / User Story** | `UC` | Issue dùng template User Story, gắn label **`use-case`** |
| **Non-Functional (FURPS+)** | `SUPL` | Issue gắn label **`non-functional`** + nhóm **`FURPS-*`** |
| **Change Request** | `CR` | Issue dùng template Change Request, gắn label **`change-request`** |

---

## 2. Quy trình Trạng thái trên Kanban Board (`TMS — Requirement Tracker`)

| Cột Kanban | Ý nghĩa | Label tương ứng |
| :--- | :--- | :--- |
| **Backlog** | Yêu cầu mới ghi nhận, chưa phân tích | `needs-analysis` |
| **In Analysis** | BA đang phân tích, làm rõ nghiệp vụ & tiêu chí chấp nhận | `needs-analysis` |
| **Specified** | Đã đặc tả xong, sẵn sàng cho lập trình viên | `ready-for-dev` |
| **In Development** | Đang phát triển & viết mã nguồn | `in-progress` |
| **In Review** | Đang kiểm thử (QA) / review PR | `in-progress` |
| **Done** | Đã hoàn thành và đóng Issue | *(Closed)* |

---

## 3. Liên kết nhanh
- [Traceability Matrix](./docs/TRACEABILITY_MATRIX.md)
- **GitHub Project:** `TMS — Requirement Tracker` (tab **Projects** trên repository)
