# TEAM — Danh sách thành viên nhóm

- **Tên nhóm:** 2GigaWatts
- **Nhóm trưởng:** Đào Ngọc Hân

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công |
|---:|---|---|---|---|
| 1 | Đào Ngọc Hân | 2A202603779 | Nhóm trưởng · Điều phối, Bằng chứng & QA | Quản lý repo fork & nộp bài LMS; cùng nhóm chốt tình huống, nguyên nhân gốc và quyết định; trực tiếp phụ trách Phạm vi & Chẩn đoán 5 vùng (Mục 1–2), Kiểm soát tin cậy 3 thời điểm (Mục 4.2), Lộ trình 30–60–90 (Mục 5) trong dashboard; viết Mục 4–5 & Ghi chú AI trong memo; chủ trì rà checklist nộp bài. |
| 2 | Trần Trung Kiên | 2A202604014 | Thành viên · Workflow, Đo lường & Thiết kế | Cùng nhóm chốt tình huống, nguyên nhân gốc và quyết định; trực tiếp phụ trách Khối A (Mục 3), So sánh AS-IS/TO-BE & Bàn giao/Đường lui (Mục 4.1), Khối B & Luật quyết định (Mục 6) trong dashboard; viết Mục 1–3 trong memo; cùng rà rubric & phản biện chéo trước khi chốt nộp. |

## Phần việc cả 2 thành viên cùng thực hiện

1. **Khởi động & Khóa bài toán:** Cùng chọn tình huống áp dụng GitHub Copilot cho Feature Developers, thống nhất phạm vi `W1`–`W3` và đơn vị quan sát `1 PR`.
2. **Chẩn đoán & Thống nhất quyết định:** Cùng thảo luận kết quả quét 5 vùng, chốt 2 nguyên nhân gốc (`A1`, `A2`), lựa chọn 2 framework (Mollick & Chuỗi kiểm soát 3 lớp) và thống nhất kết luận đề xuất **`SỬA`** với nguyên tắc ưu tiên *Chất lượng > Tốc độ*.
3. **Phản biện chéo trước khi chốt:**
   - Đào Ngọc Hân (không trực tiếp soạn Khối B) lần ngẫu nhiên từ `A1`/`A2` sang `M1`–`M4` và đối chiếu sang Memo để kiểm tính đo lại được.
   - Trần Trung Kiên (không trực tiếp soạn Mục 1–2 & Kiểm soát 3 lớp) kiểm ngược từ Memo về Bằng chứng tham khảo, trạng thái `Chưa đo` và các điểm kiểm soát/đường lui.
4. **Rà soát trước khi nộp:** Cùng đối chiếu [RUBRIC.md](RUBRIC.md), kiểm tra nguyên tắc bảo mật/ẩn danh theo [RULES.md](RULES.md) và tự kiểm checklist ở [SUBMISSION.md](SUBMISSION.md) trước khi push bản cuối.

## INDIVIDUAL — Đóng góp của từng thành viên

### DaoNgocHan-2A202603779

- **Công việc đã làm:** Khởi tạo và quản lý fork `K5-L3-Track1-DAY26-2GigaWatts-AIAdoptionChangeManagement`; cùng Trần Trung Kiên chọn tình huống, chốt `A1`–`A2` và thống nhất quyết định `SỬA`; trực tiếp hoàn thiện phần Phạm vi (`W1`–`W3`), Triệu chứng, Quét 5 vùng và rà bằng chứng tham khảo công khai kèm trạng thái `Chưa đo` (Mục 1–2), Kiểm soát 3 thời điểm (Mục 4.2) và Lộ trình 30–60–90 ngày (Mục 5) trong `report/dashboard-v2.md`; viết Mục 4, Mục 5 & Ghi chú AI trong `report/decision-memo.md`; thực hiện phản biện chéo Khối B (`A#` → `M#` → Memo), cùng rà rubric/checklist, cập nhật `TEAM.md`, `README.md` và nộp link fork trên LMS.
- **Minh chứng:** Fork repository trên tài khoản `daongochan`; Mục 1, 2, 4.2, 5 trong `report/dashboard-v2.md`; Mục 4, 5 & Ghi chú AI trong `report/decision-memo.md`; `TEAM.md` và `README.md`.
- **Điều đã học:** Phân biệt rõ giữa việc *đã cấp/bật công cụ AI* với *adoption thực sự*; nhận ra rằng nếu thiếu cổng kiểm soát tin cậy 3 lớp và giữ trạng thái trung thực `Chưa đo` cho baseline, nhóm rất dễ ngộ nhận tốc độ gõ code là hiệu quả giao hàng.

### TranTrungKien-2A202604014

- **Công việc đã làm:** Cùng Đào Ngọc Hân chọn tình huống GitHub Copilot, thảo luận quét 5 vùng, chốt `A1`–`A2` và thống nhất quyết định `SỬA`; trực tiếp hoàn thiện Khối A (Mục 3), quy trình AS-IS/TO-BE cùng cơ chế bàn giao `W2→W3`, `W3→W1` và đường lui (Mục 4.1), bảng Khối B (`M1`–`M4` hai cấp với công thức tử/mẫu & hành động khi xấu) và Luật quyết định (Mục 6) trong `report/dashboard-v2.md`; viết Mục 1, 2, 3 trong `report/decision-memo.md`; thực hiện phản biện chéo ngược từ Memo về Bằng chứng & Kiểm soát tin cậy, đồng thời cùng rà rubric/checklist trước khi nộp.
- **Minh chứng:** Mục 3, 4.1, 6 trong `report/dashboard-v2.md`; Mục 1, 2, 3 trong `report/decision-memo.md`; phần phản biện chéo và phân công triển khai baseline trong `TEAM.md`.
- **Điều đã học:** Framework (như Mollick hay Chuỗi kiểm soát 3 lớp) chỉ có ý nghĩa khi chuyển hóa thành thay đổi cụ thể trong workflow, ranh giới bàn giao và đường lui; đồng thời mỗi chỉ số ở Khối B phải gắn với công thức đo lại được và quy tắc ưu tiên chất lượng khi các chỉ số trái chiều.
