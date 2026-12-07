# Báo cáo Day 21 DMS — Nhóm g01

Ngày chốt: 07/12/2026. Người phụ trách báo cáo: Phí Minh Quân.
Kết quả QC: **Hold → Release trên mẫu đã kiểm**, theo nhãn cuối và các xác nhận phân xử của nhóm.

## Dữ liệu và quy trình

Gói g01 có 3 clip tổng hợp, mỗi clip 16 giây, 480 frame, CFR30, 640 x 480; 9 ảnh tổng hợp và 3 ảnh thật LaPa.
c2 là simulated_gray, không phải NIR. Giữ schema 7 cụm, 50 điểm, trái/phải theo ảnh; driver_id=drv-g01,
guideline dms-lab-v1.1. CVAT Community 2.81.0, dms_lab 1.1.0, Python 3.13.17.

Bản before là nhãn có hỗ trợ ban đầu, ghi và xuất từ CVAT thật. Sau đó nhóm rà soát và chỉnh trên CVAT,
Save trước khi xuất bản after vào thư mục mới. Người dùng xác nhận cả ba thành viên đã hoàn thành phần được giao,
Thành đã gán c1-r2 độc lập và bản chính hiện trên CVAT là nhãn cuối sau phân xử. Không tra gold hay nhãn gốc LaPa.

Quân gán c1 và QC c2 của Thành; Thành gán c2, c1-r2 độc lập và QC c3 của Hùng; Hùng gán c3 và QC c1 của Quân.
Xác nhận và bằng chứng được ghi trong qc/review_log.csv; phiếu QC gồm 54 mục theo clip và tầng dữ liệu.
Metadata source=auto có thể còn được CVAT kế thừa sau chỉnh sửa; thông tin nhóm xác nhận được ghi riêng trong annotation_origin.json.

## Các ca khó

- c1, frame 140–147: mắt trái nhắm, mắt phải mở; eye=unknown, review_reason=asymmetric.
- c1, frame 331–359: ngáp 29 frame nên yawn_event=false; chưa đạt ngưỡng 30 frame.
- c1, frame 468–479: mắt nhắm 12 frame tới hết clip; giữ pending, không tính là event positive đủ ngưỡng.
- c2: hai đoạn nhìn điện thoại 25 và 29 frame chưa đủ ngưỡng; track outside ở frame 118–125.
  Đoạn nhìn sang phải thiếu bằng chứng phân biệt mirror/side được giữ unknown, ambiguous_target.
- c3, ảnh frame 95: môi dưới khẩu trang outside/mask. Frame 170: mắt trái bị tay che được ước lượng occluded/hand.
  Frame 217 và ảnh thật c2r: mắt sau kính râm outside/sunglasses.
- Các cụm lông mày ảnh thật ít visible: nhóm xác nhận còn căn cứ ước lượng, giữ occluded và lý do che khuất.

## Kết quả trước/sau

| Chỉ tiêu | Before | After |
|---|---:|---:|
| Frame state đã xuất / track hiển thị | 1.440 / 1.432 | 1.440 / 1.432 |
| Ảnh / landmark | 12 / 600 | 12 / 600 |
| Event confirmed / pending | 3 / 1 | 3 / 1 |
| Blocker / error / review | 0 / 0 / 7 | 0 / 0 / 7 |
| Quyết định QC | Hold | Release trên mẫu |

Có 86 điểm landmark chính thay đổi: c1r 24 điểm, c3 27 điểm, c3r 35 điểm. Số flag vẫn 7 → 7 (resolved 0, new 0,
remaining 7), gồm 6 VISIBILITY_MIN và 1 EVENT_DURATION mức review. Nhóm đã phân xử: sáu ca che khuất được chấp nhận;
event cuối clip được accepted_pending. Không có lỗi nhãn cuối được nhóm xác nhận. Số flag không đo accuracy.

Mẫu số QC giữ riêng: 1.432 frame hiển thị, 600 điểm landmark và 3 event confirmed; 1 event pending được báo riêng.
Before chưa có reference đã phân xử nên Hold. After sử dụng nhãn cuối của nhóm làm reference sau phân xử,
review_complete=true, không còn ca unresolved hoặc lỗi nghiêm trọng, nên công cụ quyết định Release trên mẫu đã kiểm.

## Đồng thuận độc lập và phân xử

Trên phần c1 chung: 4/480 frame khác trạng thái (0,833%); 17/150 điểm khác quá dung sai; NME=0,01117 theo đường chéo
face box. Hai event đủ điều kiện khớp nhau: TP=2, FP=0, FN=0, F1=1,0; event pending không tính vào matching.

Bốn frame 78/86/94/102 khác mouth=talk và closed; 17 điểm chủ yếu thuộc sống mũi, mắt phải và môi trên ba ảnh
frame 24, 143, 292. Theo xác nhận bản cuối của nhóm, giữ bản c1 chính sau phân xử. Bản c1-r2 được giữ nguyên,
không sửa cho trùng bản chính. Chi tiết bất đồng và quyết định ở qc/state_disagreements.csv và qc/landmark_disagreements.csv.

## Giới hạn và tái lập

Đồng thuận không phải accuracy; F1 dựa trên chỉ hai event. Reference là nhãn nhóm đã phân xử, không phải gold của
giảng viên. Tỉ lệ lỗi đã xác nhận bằng 0 không chứng minh dữ liệu hoàn hảo. Nhãn thật LaPa vẫn chịu ảnh hưởng của pose,
kính và các vị trí phải ước lượng. Chỉ dùng ảnh trong bài lab, không phát lại.

Bài kèm 14 ZIP annotations-only, manifest, normalized, báo cáo before/after, review log, agreement và phiếu QC.
ZIP đã bỏ metadata tài khoản, URL server và task/job ID thật; phần tử annotation giữ nguyên. Lệnh tái lập ở README.md.
78 test đạt, 7 bỏ qua ở lượt mới nhất; demo offline PASS chỉ kiểm pipeline fixture, không thay thế kết quả nhãn nhóm.
