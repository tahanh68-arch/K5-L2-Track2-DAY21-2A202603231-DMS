# Prompt bàn giao — Phí Minh Quân

Prompt bàn giao theo thành viên. Kế hoạch commit dưới đây đã hoàn thành; giữ lại để tham khảo, không chạy lại để tạo thêm commit.

> Tôi là Phí Minh Quân, mã 2A202603081, GitHub minhquanphi04-AIVinUni. Tôi tham gia repo nhóm g01 Day 21 DMS. Hãy giúp tôi kiểm tra và đưa đúng phần của tôi lên Git thành **2 commit có nội dung thực tế**.
>
> Đọc AGENTS.md, STUDENT_LAB.md và SUBMISSION.md. Phần của tôi: Gán/rà soát c1 và 4 ảnh; QC c2 của Thành; phụ trách báo cáo chính. Nhãn cuối và QC đã được nhóm xác nhận; chỉ đọc các sản phẩm đã bàn giao, không ghi hay reset CVAT. Không sửa file của thành viên khác và không thay nhãn để làm đẹp số liệu. Giữ các hạn chế trong báo cáo; không coi agreement là accuracy.
>
> Chờ Thành đẩy base. Pull main, thực hiện hai commit của Quân rồi push main. Chép payload của từng commit vào một bản clone sạch, đúng lượt rồi mới stage. Chỉ stage các đường dẫn liệt kê bên dưới. Dùng cấu hình Git và tài khoản thật của tôi; không dùng --author, không đổi tên/email thành người khác, không amend/force-push hoặc tạo commit rỗng. Kiểm tra danh sách staged trước mỗi commit. Nếu có thay đổi không thuộc phần của tôi, giữ nguyên và không đưa vào commit.
>
> Sau khi kiểm tra đủ hai commit thuộc phần tôi, push nhánh main theo thứ tự Thành base → Quân → Hùng → Thành tổng hợp. Thành cần push base ngay sau commit 1, rồi chờ hai bạn xong trước commit 2. Không tự tạo thêm commit thứ ba để xử lý việc ngoài phạm vi. Prompt này cần được chủ tài khoản đọc lại trước khi chạy.

### Commit 1: Add Quan c1 before and after annotations

- `submission/exports/before/day21-g01-state-g01-c1.zip`
- `submission/exports/before/day21-g01-landmark-g01-c1.zip`
- `submission/exports/after/day21-g01-state-g01-c1.zip`
- `submission/exports/after/day21-g01-landmark-g01-c1.zip`
- `submission/team/quan/PROMPT.md`

```powershell
git add -- "submission/exports/before/day21-g01-state-g01-c1.zip" "submission/exports/before/day21-g01-landmark-g01-c1.zip" "submission/exports/after/day21-g01-state-g01-c1.zip" "submission/exports/after/day21-g01-landmark-g01-c1.zip" "submission/team/quan/PROMPT.md"
git diff --cached --name-only
git commit -m "Add Quan c1 before and after annotations"
```
### Commit 2: Add Quan lab report and QC of Thanh c2

- `submission/report.md`

```powershell
git add -- "submission/report.md"
git diff --cached --name-only
git commit -m "Add Quan lab report and QC of Thanh c2"
```
