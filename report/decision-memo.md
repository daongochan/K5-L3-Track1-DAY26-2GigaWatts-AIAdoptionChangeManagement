# Decision Memo · Áp dụng GitHub Copilot trong Quy trình Phát triển Tính năng & PR

**Quyết định đề xuất: `SỬA` (Đề xuất có điều kiện — Chỉnh quy trình & chạy pilot có kiểm soát 30 ngày để thu baseline trước khi xét mở rộng).**

> *Lưu ý trạng thái dữ liệu:* Kết luận này được đưa ra ở **giai đoạn thiết kế can thiệp**, dựa trên **bằng chứng tham khảo công khai** (Uplevel 2024, GitClear 2024–2025, Stack Overflow 2024) và rà soát quy trình. Các chỉ số baseline nội bộ (`M1`–`M4`) hiện có trạng thái **`Chưa đo`**, nên nhóm **không khẳng định pilot đã thành công hay thất bại** mà đề xuất sửa quy trình, đặt cổng kiểm soát và đo baseline trước khi mở rộng.

---

## 1. Triệu chứng và Nguyên nhân gốc

- **Phạm vi:** Nhóm **Feature Developers (Junior/Mid)** sử dụng **GitHub Copilot** (Inline Suggestions & Chat) trên 3 workflow: `W1` (viết code tính năng), `W2` (tạo unit test & mở PR) và `W3` (code review & merge PR). Đơn vị quan sát là **1 PR hợp lệ** (loại trừ bot PR, sửa tài liệu ≤ 5 dòng; tách riêng `hotfix`).
- **Triệu chứng:** Dù công cụ AI được bật và chấp nhận gợi ý nhiều ở `W1`, mã nguồn sinh ra có xu hướng tăng **code churn**, trùng lặp logic và lỗi lọt sang `W3`, làm tăng số vòng review lại và khiến **thời gian vòng đời PR (`PR Cycle Time`) không giảm như kỳ vọng**.
- **2 nguyên nhân gốc được chọn:**
  1. **`A1` (Workflow & Tin cậy):** Thiếu cổng kiểm soát ngữ cảnh kiến trúc và chất lượng tự động (CI Gate) trước khi mở PR ở `W2`, khiến đầu ra nháp cục bộ của Copilot đi thẳng sang hàng đợi review của Tech Lead ở `W3`.
  2. **`A2` (Con người & Đo lường):** Thói quen chấp nhận gợi ý thiếu kiểm chứng ở các tác vụ phức tạp (*automation bias*), kết hợp với việc đánh giá theo "lượt dùng / tỷ lệ chấp nhận gợi ý" thay vì chất lượng PR và tỷ lệ làm lại.

## 2. Bằng chứng và Framework sử dụng

- **Bằng chứng tham khảo ngành (đã kiểm chứng, ghi nhận giới hạn là số liệu ngành chứ chưa phải log nội bộ):**
  - *Uplevel Data Labs (09/2024, n = 785 dev):* Nhóm dùng GitHub Copilot không cải thiện đáng kể `PR Cycle Time` (chỉ giảm **1,7 phút**) nhưng ghi nhận **tỷ lệ bug trên PR tăng 41%**.
  - *GitClear (2024–2025, >153M → >211M dòng code thay đổi, 2020–2024):* Dòng copy/paste tăng từ **8,3% → 12,3%**, dòng refactor (*moved*) giảm từ **24,1% → 9,5%**, còn **code churn** (sửa/xóa trong 2 tuần) tăng từ **3,3% (2020)** lên **5,5% (2023)** và hướng tới **~7,1%**.
  - *Stack Overflow Developer Survey (2024):* **76%** dev dùng/dự định dùng AI, nhưng chỉ **43%** tin độ chính xác và **45%** dev chuyên nghiệp đánh giá AI xử lý kém tác vụ phức tạp.
- **Framework giúp thay đổi thiết kế:**
  - **Mollick (`Just Me` / `Delegated` / `Automated`):** Tái phân công ranh giới để giải quyết `A1` — giữ thiết kế module, logic phức tạp và phê duyệt PR ở `Just Me`; giao boilerplate/unit test nháp cho `Delegated`; giao kiểm tra lint/trùng lặp/coverage cho `Automated` (CI).
  - **Chuỗi kiểm soát tin cậy 3 lớp:** Tạo lớp chặn trước khi AI xử lý (`.copilotignore`, mở sẵn context chuẩn), khi có đầu ra (CI Gate + Self-Review Checklist), và sau review (gắn nhãn `ai-rework` ở `W3`).

## 3. Can thiệp chính

1. **Thiết lập Pre-PR Quality Gate (`A1`, tại `W2`):** Chặn chuyển PR sang `Ready for Review` nếu chưa vượt qua linter, unit test bắt buộc và kiểm tra trùng lặp code tự động.
2. **Áp dụng PR Self-Review Checklist 3 điểm & Tách vai trò bàn giao (`A2`, tại `W2`→`W3`):** Developer tự xác nhận đã rà hàm dùng lại, đã test ca biên/ngoại lệ và giải thích được diff trước khi bàn giao; quy định SLA review vòng đầu **24h làm việc** và **đường lui** dừng dùng gợi ý AI nếu sai quá 2 lần ở tác vụ phức tạp.
3. **Chuyển hệ đo sang Khối B (`A2`, toàn tuyến):** Bỏ tiêu chí đếm lượt bật Copilot; theo dõi 4 chỉ số thuộc cả cấp sản phẩm (`M1`, `M2`) và cấp workflow (`M3`, `M4`).

## 4. Quyết định và Căn cứ đối chiếu Dashboard

- **Quyết định hiện tại:** **`SỬA`** — không mở rộng ngay, chuyển sang triển khai quy trình TO-BE trên nhóm pilot nhỏ (1–2 repo) theo lộ trình **30–60–90 ngày**.
- **Căn cứ:** Toàn bộ baseline nội bộ (`M1` First-Pass PR Quality Rate, `M2` 14-Day Code Churn, `M3` Median PR Cycle Time, `M4` PR Rework Rate) đang **`Chưa đo`**, trong khi bằng chứng tham khảo cảnh báo nguy cơ tăng **41% bug** và **~7,1% churn** nếu thiếu cổng kiểm soát.
- **Nguyên tắc khi chỉ số trái chiều:** Ưu tiên **Chất lượng & An toàn (`M1`, `M2`, sự cố bảo mật) > Tốc độ (`M3`) > Tỷ lệ sử dụng**. Dù `M3` nhanh hơn nhưng nếu `M1 < 65%` hoặc `M4 > 35%` hoặc `M2` tăng `> +1,5 điểm %` so với baseline → tiếp tục **`SỬA`** hoặc thu hẹp phạm vi về chỉ sinh test/boilerplate. Nếu xảy ra lọt dữ liệu nhạy cảm hoặc tại ngày 60/90 có `M1 < 50%` và `M2 > 8,5%` → **`DỪNG`** ngay và quay về luồng thủ công chuẩn. Chỉ **`TIẾP TỤC` mở rộng** khi đạt ổn định trong 4 tuần liên tiếp (`M1 >= 80%`, `M2 <= 5,0%`, `M4 <= 25%`, `M3` giảm `>= 15%` hoặc không chậm hơn baseline).

## 5. Việc tiếp theo (Action Plan)

| Việc cụ thể cần làm | Người chịu trách nhiệm | Thời hạn | Cách kiểm tra lại & Điều kiện đổi quyết định |
|---|---|---|---|
| **1. Thiết lập CI Gate (lint, coverage, check trùng lặp), `.copilotignore` và PR Checklist 3 điểm trên repo pilot** | **Đào Ngọc Hân** *(Điều phối / Phối hợp vai trò QA–CI)* | **Ngày 7** (tuần 1) | Mở thử 2 PR test (1 PR đạt, 1 PR cố tình vi phạm trùng code/thiếu checklist) để xác minh CI Gate chặn đúng. |
| **2. Trích xuất baseline 2–4 tuần gần nhất cho `M1`–`M4` (tối thiểu 20–30 PR hợp lệ, loại trừ bot & tách `hotfix`)** | **Trần Trung Kiên** *(Đo lường & Workflow)* | **Ngày 14 – Ngày 30** | Đối chiếu công thức tử/mẫu trong Khối B trên GitHub API/Git log; cập nhật số thực thay cho trạng thái `Chưa đo`. |
| **3. Chạy pilot luồng TO-BE, gắn nhãn `ai-rework` ở `W3` và rà lỗi lặp 2 tuần/lần** | **Cả nhóm** *(phối hợp Tech Lead & Feature Developers)* | **Ngày 31 – Ngày 60** | Kiểm tra bảng số liệu `M1`–`M4` tại mốc **Ngày 60**: nếu `M1 >= 75%` và `M4` giảm `>= 20%` so với baseline mới cho giữ hướng tiếp tục tới **Ngày 90**; ngược lại chuyển sang thu hẹp phạm vi (`Sửa`) hoặc `Dừng`. |

---

## Ghi chú sử dụng AI (Theo quy định bài lab)

- **Phần việc cả 2 thành viên thực hiện (Đào Ngọc Hân & Trần Trung Kiên):** Cùng lựa chọn tình huống áp dụng GitHub Copilot và khóa phạm vi (`W1`–`W3`), thảo luận quét 5 vùng để chốt 2 nguyên nhân gốc (`A1`, `A2`), lựa chọn 2 framework (Mollick & Chuỗi kiểm soát 3 lớp), thống nhất kết luận đề xuất **`SỬA`**, thực hiện phản biện chéo (`A#` → `M#` → Memo và ngược lại) và cùng rà soát rubric/checklist trước khi nộp.
- **Phần việc AI hỗ trợ:** Tìm kiếm và tổng hợp số liệu tham khảo từ các nguồn công khai (Uplevel Data Labs 2024, GitClear 2024–2025, Stack Overflow Developer Survey 2024), biên tập và chuẩn hóa câu trả lời của nhóm sang định dạng Markdown, đối chiếu chéo với rubric 100 điểm và điền hoàn thiện vào các tệp `report/dashboard-v2.md`, `report/decision-memo.md`, `TEAM.md` và `README.md`.
- **Cách kiểm tra lại:** Cả 2 thành viên rà lại tên nguồn, phạm vi mẫu và hạn chế của 3 nghiên cứu tham khảo; kiểm tra từng công thức tử số/mẫu số trong Khối B (bảo đảm mẫu số bằng `0` ghi `N/A` và baseline nội bộ giữ nguyên trạng thái `Chưa đo`); và đối chiếu khớp toàn bộ mã `W1`–`W3`, `A1`–`A2`, `M1`–`M4` giữa dashboard với memo trước khi push nộp.
