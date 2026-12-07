# Day 21 DMS — Nhóm g01

Repo: K5-L2-Track2-DAY21-2A202603231-DMS.

Đã cập nhật nhãn cuối từ CVAT sau khi các thành viên chỉnh sửa. Theo xác nhận của nhóm ngày 07/12/2026,
c1-r2 được gán độc lập, QC chéo đã hoàn thành và bản chính hiện trên CVAT được chọn làm nhãn cuối sau phân xử.
Kết quả QC: **Hold → Release trên mẫu đã kiểm**. Checker còn 7 flag review được nhóm chấp nhận có căn cứ;
0 blocker, 0 error. Flag không đồng nghĩa lỗi nhãn, và Release không phải tuyên bố accuracy tuyệt đối.

## Thành viên và đóng góp

| Thành viên | Mã học viên | GitHub | Đóng góp / phần phụ trách |
|---|---|---|---|
| Phí Minh Quân | 2A202603081 | minhquanphi04-AIVinUni | Gán và rà soát c1 cùng 4 ảnh c1/c1r; QC phần c2 của Thành; phụ trách báo cáo. |
| Đinh Tuấn Thành | 2A202603231 | tahanh68-arch | Gán và rà soát c2 cùng 4 ảnh; gán độc lập c1-r2 và 3 ảnh tổng hợp; QC phần c3 của Hùng; phụ trách gom và nộp bài. |
| Nguyễn Văn Hùng | 2A202603097 | hunghocweb | Gán và rà soát c3 cùng 4 ảnh; QC phần c1 của Quân; phụ trách gom export, kiểm tra và phiếu QC. |

Phân công và xác nhận QC ghi trong qc/review_assignments.json và qc/review_log.csv, theo thông tin nhóm xác nhận.
Bản before giữ nhãn hỗ trợ ban đầu; bản after là bản đã chỉnh và chốt trên CVAT. Metadata source=auto có thể được CVAT
kế thừa sau khi sửa; nguồn gốc và xác nhận chỉnh tay được ghi riêng trong qc/annotation_origin.json.

## Prompt theo thành viên

- Quân: [prompt](team/quan/PROMPT.md).
- Thành: [prompt](team/thanh/PROMPT.md).
- Hùng: [prompt](team/hung/PROMPT.md).

Báo cáo chung nằm ở report.md; phân công trong bảng thành viên phía trên. Quyết định QC tập trung tại
qc/review_log.csv và qc/review_assignments.json.

## Phiên bản và dữ liệu của bài

- Python 3.13.17; dms_lab 1.1.0; guideline dms-lab-v1.1; CVAT Community 2.81.0.
- Gói day21-g01-package.zip; driver_id=drv-g01. Mỗi clip 480 frame, CFR30; tổng 3 clip và 12 ảnh landmark.
- c2 là simulated_gray, không phải NIR. Ảnh thật LaPa chỉ giữ trên máy, không đưa vào bài nộp.
- ZIP là annotations-only xuất từ CVAT thật. Bản nộp đã bỏ thông tin tài khoản, URL server và đưa task/job ID trong meta về 0;
  toàn bộ phần tử annotation được kiểm tra giữ nguyên. Các ZIP raw được giữ cục bộ, không sửa.

## Tái lập từ các ZIP trong bài

Chạy từ gốc repo. Các thư mục reproduce dưới đây phải mới; đổi tên nếu đã chạy lần trước.

```powershell
$env:PATH = "$((Resolve-Path '.venv\Scripts').Path);$env:PATH"
$env:PYTHONUTF8 = '1'
python -m dms_lab normalize --input submission/exports/before --manifest submission/manifest --out work/reproduce_before
python -m dms_lab check --input work/reproduce_before --out reports/reproduce_before
python -m dms_lab normalize --input submission/exports/after --manifest submission/manifest --out work/reproduce_after
python -m dms_lab check --input work/reproduce_after --out reports/reproduce_after
python -m dms_lab normalize --input submission/exports/overlap --manifest submission/manifest --out work/reproduce_overlap
python -m dms_lab compare --ref work/reproduce_after --pred work/reproduce_overlap --intersect --out qc/reproduce_agreement.json
python -m dms_lab qc --input submission/qc/qc_input_after.yaml --before submission/qc/qc_input_before.yaml --out qc/reproduce_summary.json
```

## Kết quả

- 1.440 frame, 1.432 frame track hiển thị; 12 ảnh, 600 landmark; 3 event confirmed và 1 pending.
- 86 điểm landmark chính đã thay đổi so với bản trước; 7 flag vẫn còn nhưng đều được QC chấp nhận.
- Đồng thuận c1: 4/480 frame khác trạng thái; 17/150 điểm khác quá dung sai; event TP=2, FP=0, FN=0, F1=1.
- Nhóm chọn bản c1 chính làm reference sau phân xử; giữ nguyên bản độc lập để bảo toàn số liệu agreement.
- Xem report.md, qc/comparison.json, qc/state_disagreements.csv và qc/landmark_disagreements.csv.
- Tỉ lệ lỗi đã xác nhận trên nhãn cuối là 0 theo quyết định nhóm; không phải accuracy đo với gold của giảng viên.

## Kiểm tra công cụ

Lượt mới nhất: pytest 78 passed, 7 skipped (6 test media cần FFmpeg, 1 test demo live); demo offline PASS.
Một lượt trước đã đạt 84 passed, 1 skipped khi FFmpeg hoạt động. Sau đó Windows Application Control chặn chạy FFmpeg
và thư viện MediaPipe; chi tiết được ghi trong ../TEST_RESULTS.md. normalize/check/compare/qc từ XML/ZIP hiện chạy được.
