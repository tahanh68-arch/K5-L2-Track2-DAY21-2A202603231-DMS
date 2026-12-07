# Prompt bàn giao — Nguyễn Văn Hùng

Đây là prompt để dùng cho bước Git tiếp theo, không phải bản ghi hội thoại cũ.

> Tôi là Nguyễn Văn Hùng, mã 2A202603097, GitHub hunghocweb. Tôi tham gia repo nhóm g01 Day 21 DMS. Hãy giúp tôi kiểm tra và đưa đúng phần của tôi lên Git thành **2 commit có nội dung thực tế**.
>
> Đọc AGENTS.md và TEAM_GIT_PLAN.md. Phần của tôi: Gán/rà soát c3 và 4 ảnh; QC c1 của Quân; phụ trách normalized và báo cáo QC chung. Nhãn cuối và QC đã được nhóm xác nhận; chỉ đọc các sản phẩm đã bàn giao, không ghi hay reset CVAT. Không sửa file của thành viên khác và không thay nhãn để làm đẹp số liệu. Giữ các hạn chế trong báo cáo; không coi agreement là accuracy.
>
> Chờ Thành đẩy base và Quân đẩy hai commit. Pull main, thực hiện hai commit của Hùng rồi push main. Chép payload của từng commit vào một bản clone sạch, đúng lượt rồi mới stage. Chỉ stage các đường dẫn liệt kê bên dưới. Dùng cấu hình Git và tài khoản thật của tôi; không dùng --author, không đổi tên/email thành người khác, không amend/force-push hoặc tạo commit rỗng. Kiểm tra danh sách staged trước mỗi commit. Nếu có thay đổi không thuộc phần của tôi, giữ nguyên và không đưa vào commit.
>
> Sau khi kiểm tra đủ hai commit thuộc phần tôi, push nhánh main theo thứ tự trong kế hoạch. Thành cần push base ngay sau commit 1, rồi chờ hai bạn xong trước commit 2. Không tự tạo thêm commit thứ ba để xử lý việc ngoài phạm vi. Prompt và báo cáo này cần được chủ tài khoản đọc lại trước khi chạy.

### Commit 1: Add Hung c3 before and after annotations

- `submission/exports/before/day21-g01-state-g01-c3.zip`
- `submission/exports/before/day21-g01-landmark-g01-c3.zip`
- `submission/exports/after/day21-g01-state-g01-c3.zip`
- `submission/exports/after/day21-g01-landmark-g01-c3.zip`
- `submission/team/hung/PROMPT.md`

```powershell
git add -- "submission/exports/before/day21-g01-state-g01-c3.zip" "submission/exports/before/day21-g01-landmark-g01-c3.zip" "submission/exports/after/day21-g01-state-g01-c3.zip" "submission/exports/after/day21-g01-landmark-g01-c3.zip" "submission/team/hung/PROMPT.md"
git diff --cached --name-only
git commit -m "Add Hung c3 before and after annotations"
```
### Commit 2: Add normalized annotations and cross-review QC results

- `submission/normalized/events.csv`
- `submission/normalized/faces.csv`
- `submission/normalized/landmarks.csv`
- `submission/normalized/normalization_report.json`
- `submission/normalized/states.csv`
- `submission/normalized/unknown.csv`
- `submission/qc/after/issues.csv`
- `submission/qc/after/report.html`
- `submission/qc/after/summary.json`
- `submission/qc/agreement.json`
- `submission/qc/annotation_origin.json`
- `submission/qc/before/issues.csv`
- `submission/qc/before/report.html`
- `submission/qc/before/summary.json`
- `submission/qc/comparison.json`
- `submission/qc/export_sanitization.json`
- `submission/qc/landmark_disagreements.csv`
- `submission/qc/qc_form.csv`
- `submission/qc/qc_input_after.yaml`
- `submission/qc/qc_input_before.yaml`
- `submission/qc/qc_summary.json`
- `submission/qc/review_assignments.json`
- `submission/qc/review_log.csv`
- `submission/qc/state_disagreements.csv`
- `submission/team/hung/REPORT.md`
- `submission/team/hung/QC_C1.csv`
- `TEST_RESULTS.md`
- `demo/REHEARSAL_LOG.md`

```powershell
git add -- "submission/normalized" "submission/qc" "submission/team/hung/REPORT.md" "submission/team/hung/QC_C1.csv" "TEST_RESULTS.md" "demo/REHEARSAL_LOG.md"
git diff --cached --name-only
git commit -m "Add normalized annotations and cross-review QC results"
```
