# Kế hoạch Git nhóm g01 — mỗi người 2 commit

Thành đẩy base trước; base được tính là commit 1 của Thành. Tổng cộng 6 commit mới, mỗi tài khoản tự commit và push phần mình.
Toolkit gốc đã nằm trong lịch sử repo: không cần tạo lại một commit toàn bộ mã nguồn chỉ để gọi là base.

| Thứ tự | Thành viên | Commit | Nội dung |
|---|---|---:|---|
| 1 | Đinh Tuấn Thành | 1/2 | Base nhóm, kế hoạch Git, manifest và prompt của Thành |
| 2 | Phí Minh Quân | 1/2 | ZIP c1 before/after và prompt Quân |
| 3 | Phí Minh Quân | 2/2 | Báo cáo chính, báo cáo cá nhân và QC c2 |
| 4 | Nguyễn Văn Hùng | 1/2 | ZIP c3 before/after và prompt Hùng |
| 5 | Nguyễn Văn Hùng | 2/2 | Normalized, QC chung, QC c1 và kết quả kiểm công cụ |
| 6 | Đinh Tuấn Thành | 2/2 | ZIP c2 và overlap, README bài nộp, báo cáo cá nhân và QC c3 |

## Cách phối hợp

- Quân và Hùng cần quyền push vào fork của nhóm. Mỗi người dùng Git/GitHub của chính mình.
- Thực hiện tuần tự theo bảng. Trước lượt mình, dùng bản clone sạch và `git pull --ff-only origin main`.
- Chỉ chép payload commit hiện tại, stage đúng danh sách, kiểm tra staged rồi commit. Đừng chép cả ba gói vào clone cùng lúc.
- Sau khi hoàn thành lượt, `git push origin main`. Tránh làm song song trên main và không force-push.
- Với Thành, sau base phải giữ clone sạch, đợi hai bạn push xong rồi pull trước khi chép payload commit 2.
- Không `git add .`: từng prompt liệt kê chính xác file thuộc phần người đó.
- Không có file nào thuộc hai commit. Prompt bàn giao nằm trong submission/team/<ten>/PROMPT.md.
- Không commit .env, data/, raw export, ảnh/video, model hoặc ZIP gói đề. Payload chỉ chứa các ZIP annotation đã làm sạch.

## Thư mục hiện tại và bản sạch cho Thành

Thư mục làm bài ban đầu có toàn bộ kết quả chưa commit của cả nhóm. Nếu dùng nó để pull các commit của bạn khác,
Git có thể từ chối vì file chưa theo dõi sẽ bị ghi đè. Giữ nguyên thư mục đó làm bản làm việc/bằng chứng.
Đã chuẩn bị bản sạch riêng `D:\TTTTT\day21\day21-thanh-g01` với đúng payload base để Thành dùng cho hai lượt của mình.
Không cần di chuyển hay xoá kết quả trong thư mục làm bài ban đầu.

## Tag cuối

Sau khi đủ 6 commit và đã kiểm bài trên GitHub, Thành gắn tag day21-submission vào commit cuối để nộp LMS.
Tạo/push tag không tạo thêm commit. Chỉ tạo tag sau khi các phần đã đủ.

```powershell
git tag day21-submission
git push origin day21-submission
```

Chi tiết đường dẫn và lệnh stage nằm ở từng PROMPT.md. Các gói là bản bàn giao để từng thành viên thực hiện;
việc chuẩn bị gói không tạo commit hay thay danh tính tác giả.
