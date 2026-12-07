# Phân công nhóm g01 — Day 21 DMS

| Thành viên | Mã học viên | GitHub | Phần phụ trách |
|---|---|---|---|
| Phí Minh Quân | 2A202603081 | minhquanphi04-AIVinUni | Gán c1 và 4 ảnh c1/c1r; QC c2 của Thành; viết báo cáo ca khó, kết quả trước/sau và hạn chế. |
| Đinh Tuấn Thành | 2A202603231 | tahanh68-arch | Gán c2 và 4 ảnh c2/c2r; phụ trách bản c1-r2 độc lập và 3 ảnh tổng hợp; QC c3 của Hùng; gom bài và quản lý tag nộp. |
| Nguyễn Văn Hùng | 2A202603097 | hunghocweb | Gán c3 và 4 ảnh c3/c3r; QC c1 của Quân; gom export, chạy normalize/check/compare/qc và lập phiếu QC. |

Ngày 07/12/2026, người dùng xác nhận các thành viên đã rà soát/chỉnh nhãn độc lập, hoàn thành QC chéo và chọn bản chính hiện trên CVAT làm nhãn cuối sau phân xử.

Đã tạo đủ 8 task trên CVAT local, tải media và kiểm tra khớp gói g01. Subset của mỗi task ghi tên người phụ trách.
Link task/job được lưu cục bộ tại [data/TASK_LINKS.md](data/TASK_LINKS.md), không đưa task ID vào Git.
Đã lưu nhãn lên cả 8 task CVAT và xuất đủ 14 ZIP. QC chéo: Quân kiểm Thành, Thành kiểm Hùng, Hùng kiểm Quân.
Checker: 0 blocker, 0 error, 7 review đã được nhóm chấp nhận có căn cứ. QC hiện Release trên mẫu đã kiểm; xem submission/report.md.
c1-r2 cuối được nhóm xác nhận do Thành gán độc lập. Bản độc lập được giữ nguyên để đo đồng thuận; bất đồng được phân xử bằng bản chính cuối.

## Task và quy ước nhãn

| Người phụ trách | Task state | Task landmark | Ảnh tổng hợp (source frame) |
|---|---|---|---|
| Phí Minh Quân | day21-g01-state-g01-c1 | day21-g01-landmark-g01-c1 | 24, 143, 292 và ảnh thật c1r |
| Đinh Tuấn Thành | day21-g01-state-g01-c2 | day21-g01-landmark-g01-c2 | 57, 179, 274 và ảnh thật c2r |
| Nguyễn Văn Hùng | day21-g01-state-g01-c3 | day21-g01-landmark-g01-c3 | 95, 170, 217 và ảnh thật c3r |
| Đinh Tuấn Thành (độc lập) | day21-g01-state-g01-c1-r2 | day21-g01-landmark-g01-c1-r2 | 24, 143, 292; không gồm ảnh thật |

- Track video: `role=driver`, `driver_id=drv-g01`.
- Face box ảnh: `role=driver`, `face_uid=<clip_id>-drv`; ảnh thật dùng `g01-c1r-drv`, `g01-c2r-drv`, `g01-c3r-drv`.
- Face box và 7 skeleton phải cùng group khác 0, đủ ID 0–49. Trái/phải theo ảnh.
- Thành hoàn thành bản c1-r2 trước khi xem nhãn c1 của Quân. Không sao chép nhãn để tạo bản độc lập.
- Mỗi người sửa lỗi trên phần mình phụ trách, Save và xuất vào thư mục after mới.

## Thứ tự hoàn thành

1. Chuẩn bị môi trường, chạy prepare và preflight; tạo task đúng gói g01.
2. Hoàn thành nhãn chính và bản độc lập; giữ bản xuất before.
3. Hùng gom 6 ZIP chính, chạy normalize/check. Cả nhóm review ít nhất 3 flag khác nhau với quyết định và bằng chứng.
4. Quân, Thành, Hùng sửa phần mình phụ trách, xuất lại 6 ZIP after.
5. Hùng gom 2 ZIP overlap, chạy compare --intersect; cả nhóm phân xử bất đồng và chốt QC theo từng tầng.
6. Quân hoàn thiện report.md; Thành gom submission, kiểm đủ tệp và gắn tag day21-submission khi bài đã hoàn thành.

Ảnh/video và thông tin đăng nhập chỉ lưu cục bộ. Các file task/job ID được giữ trong data/ bị Git bỏ qua.
