# Các bước cho việc lớn của chị Linh

| Bước | Thay đổi | Lệnh kiểm tra | Kết quả mong đợi |
|---|---|---|---|
| 1 | Đổi tên trường owner thành assignee trong mã nguồn, giữ nguyên kết quả hai báo cáo. | `node src/app.js 2026-12-11 \| diff ban_luu.txt -`, `node src/app.js 2026-12-11 "Nam"`, `npm test` | Diff không in gì, báo cáo Nam không đổi, 4/4 test đạt. |
| 2 | Thêm Ánh vào danh sách thành viên. | `node src/app.js 2026-12-11`, `node src/app.js 2026-12-11 "Nam"`, `npm test` | Báo cáo chung có dòng Ánh: 0 sau An: 1, báo cáo Nam không đổi, 4/4 test đạt. |
| 3 | Thêm phần Việc chưa giao ở cuối báo cáo chung, chỉ liệt kê việc chưa hoàn thành và chưa có người phụ trách. | `node src/app.js 2026-12-11`, `node src/app.js 2026-12-11 "Nam"`, `npm test` | Báo cáo chung có phần Việc chưa giao đúng mẫu đề, báo cáo Nam không đổi, 4/4 test đạt. |