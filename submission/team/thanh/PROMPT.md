# Prompt bàn giao — Đinh Tuấn Thành

Đây là prompt để dùng cho bước Git tiếp theo, không phải bản ghi hội thoại cũ.

> Tôi là Đinh Tuấn Thành, mã 2A202603231, GitHub tahanh68-arch. Tôi tham gia repo nhóm g01 Day 21 DMS. Hãy giúp tôi kiểm tra và đưa đúng phần của tôi lên Git thành **2 commit có nội dung thực tế**.
>
> Đọc AGENTS.md và TEAM_GIT_PLAN.md. Phần của tôi: Gán/rà soát c2 và 4 ảnh; gán độc lập c1-r2 và 3 ảnh; QC c3 của Hùng; tổng hợp và nộp bài. Nhãn cuối và QC đã được nhóm xác nhận; chỉ đọc các sản phẩm đã bàn giao, không ghi hay reset CVAT. Không sửa file của thành viên khác và không thay nhãn để làm đẹp số liệu. Giữ các hạn chế trong báo cáo; không coi agreement là accuracy.
>
> Đẩy commit 1 base trước. Chờ Quân và Hùng đẩy đủ phần của họ, pull main, rồi mới làm commit 2. Chép payload của từng commit vào một bản clone sạch, đúng lượt rồi mới stage. Chỉ stage các đường dẫn liệt kê bên dưới. Dùng cấu hình Git và tài khoản thật của tôi; không dùng --author, không đổi tên/email thành người khác, không amend/force-push hoặc tạo commit rỗng. Kiểm tra danh sách staged trước mỗi commit. Nếu có thay đổi không thuộc phần của tôi, giữ nguyên và không đưa vào commit.
>
> Sau khi kiểm tra đủ hai commit thuộc phần tôi, push nhánh main theo thứ tự trong kế hoạch. Thành cần push base ngay sau commit 1, rồi chờ hai bạn xong trước commit 2. Không tự tạo thêm commit thứ ba để xử lý việc ngoài phạm vi. Prompt và báo cáo này cần được chủ tài khoản đọc lại trước khi chạy.

### Commit 1: Add g01 group base and submission manifests

- `GROUP_WORK.md`
- `TEAM_GIT_PLAN.md`
- `submission/manifest/clips.csv`
- `submission/manifest/frame_map.csv`
- `submission/team/thanh/PROMPT.md`

```powershell
git add -- "GROUP_WORK.md" "TEAM_GIT_PLAN.md" "submission/manifest" "submission/team/thanh/PROMPT.md"
git diff --cached --name-only
git commit -m "Add g01 group base and submission manifests"
```
### Commit 2: Add Thanh c2 overlap annotations and final submission README

- `submission/exports/before/day21-g01-state-g01-c2.zip`
- `submission/exports/before/day21-g01-landmark-g01-c2.zip`
- `submission/exports/after/day21-g01-state-g01-c2.zip`
- `submission/exports/after/day21-g01-landmark-g01-c2.zip`
- `submission/exports/overlap/day21-g01-state-g01-c1-r2.zip`
- `submission/exports/overlap/day21-g01-landmark-g01-c1-r2.zip`
- `submission/README.md`
- `submission/team/thanh/REPORT.md`
- `submission/team/thanh/QC_C3.csv`

```powershell
git add -- "submission/exports/before/day21-g01-state-g01-c2.zip" "submission/exports/before/day21-g01-landmark-g01-c2.zip" "submission/exports/after/day21-g01-state-g01-c2.zip" "submission/exports/after/day21-g01-landmark-g01-c2.zip" "submission/exports/overlap/day21-g01-state-g01-c1-r2.zip" "submission/exports/overlap/day21-g01-landmark-g01-c1-r2.zip" "submission/README.md" "submission/team/thanh/REPORT.md" "submission/team/thanh/QC_C3.csv"
git diff --cached --name-only
git commit -m "Add Thanh c2 overlap annotations and final submission README"
```
