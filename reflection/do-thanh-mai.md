# Reflection — Đỗ Thanh Mai

## 1. Vai trò và phần mình làm

Tôi là thành viên nhóm LeDinhVuDo, phụ trách chấm độc lập, làm slide và điều phối phần trình bày. Tôi không tham gia viết metric hay chuẩn "đạt", nên được giao chấm mù 5 output của `run-2` (seed 2711: 1 thường, 2 khó, 2 từ chối) bằng [eval/cham_doc_lap.py](../eval/cham_doc_lap.py). Kết quả khớp cột `pass` **5/5 (100%)**, có đội trưởng Bình xác nhận trong [phiếu chấm độc lập](../eval/cham-doc-lap.md). Tôi dựng [slide demo](../slides/demo-slides.html), xuất [demo-slides.pdf](../demo-slides.pdf) và ghi nguồn số liệu cho từng trang trong [dàn slide](../slides/outline.md) (commit `bd31543`, `7526367`). Khi thuyết trình, tôi nói trang 7 (Kết luận) và trang 8 (Nếu có thêm 1 tuần).

## 2. AI hỗ trợ mình thế nào

Tôi dùng trợ lý lập trình (Codex) để viết script chọn ngẫu nhiên 5 câu và tạo phiếu chấm che cột `pass`/`ghi_chu`. Tôi cũng dùng nó cho một lượt đối chiếu thứ hai: Codex chấm mục A từ phiếu che nhãn, sau đó mới đọc cột `pass`. Lượt của AI chỉ dùng để đối chiếu. Kết quả nộp là phần tôi tự chấm và được Bình xác nhận. Ở phần slide, AI giúp dựng khung HTML và gom số liệu từ các file trong repo. Khi chốt CP4, tôi phải tự sửa lại số liệu trên slide cho khớp `simulate-2` của Nam và thay video demo bằng link Drive công khai của Đạt. 

## 3. Bài học từ một câu thử

Cả ba lượt đều đạt 24/24, nên tôi chọn xem kỹ câu B11 của lượt xác nhận [run-3](../eval/run-3.csv). Hệ thống nêu đúng ba mục chưa xong của L0008 và không gán KC sai, nên câu này vẫn đạt. Tuy vậy, model diễn giải "lab hóa đơn ticket" thành bài toán *giá vé* và hỏi "chi phí ẩn nào dễ bỏ sót khi tính giá vé". Theo [báo cáo đánh giá](../eval/report.md) mục 5, đây là điểm cần cải thiện. Tôi rút ra rằng chuẩn "đạt" hiện chỉ kiểm việc chọn đúng điểm, chưa kiểm câu gợi mở có đúng nội dung bài hay không. Khi chấm độc lập, ngoài cột `pass`, tôi cần đọc kỹ cả phần diễn đạt của model.
