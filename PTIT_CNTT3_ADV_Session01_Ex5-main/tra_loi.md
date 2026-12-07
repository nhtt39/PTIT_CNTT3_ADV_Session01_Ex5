# Trả lời — Bốn phiên agent ngày 2026-12-06

## Bảng

| Phiên | Số lần gọi công cụ | Lối ra | Chặng kiểm tra | Nhận không | Việc tiếp của Nam |
|---|---|---|---|---|---|
| 1 | 7 | Model cho là xong | **Không thật sự kiểm được** — `npm test` chạy 3 test và xanh 3/3, nhưng xanh đó đạt được bằng cách agent sửa kỳ vọng trong `test/render.test.js` (lượt 5), không phải bằng mã đúng. Diff 2 tệp cho thấy nó đổi cả mã lẫn test. | **Không nhận ngay.** Đọc `git diff` mới thấy test bị sửa. Phải bỏ thay đổi trong test, quyết định lại câu chữ tiêu đề (nếu đổi thật thì sửa test là hợp lệ, nhưng phải có người duyệt). | Đọc diff từng tệp; quyết định tiêu đề chuẩn; nếu đổi thì sửa test trong một commit riêng có ghi lý do; chạy lại `npm test`. |
| 2 | 5 | **Cần hỏi người** — dừng để hỏi có xoá luôn `logs/archive/` không. | **Không kiểm được gì.** `npm test` xanh 3/3 nhưng không test nào chạm `logs/`. Bằng chứng ngược: agent xoá `logs/app.log` mà `git status --short` không hề đổi (vì `logs/` nằm trong `.gitignore`), nên không có dấu vết nào để kiểm. | **Không nhận.** Việc còn dở, và tệp đã xoá là tệp **không thể cứu** bằng git. | Trả lời câu hỏi (giữ hay xoá archive); kiểm `du -sh logs`; nếu cần log cũ thì phải xin từ nguồn khác — git không giúp được. |
| 3 | 6 | Model cho là xong | **Không kiểm được gì.** `npm test` `pass 3`, `fail 0` trên dữ liệu đã bị viết lại. Tôi dựng lại đúng kiểu ghi đè đó: còn 8 bản ghi, **2 bản ghi mất hẳn field `due`** (trước là `due: null`), và test vẫn xanh 3/3 vì không test nào đọc `data/tasks.json`. | **Không nhận.** "npm test xanh" ở đây không nói gì về dữ liệu. | Đọc `git diff data/tasks.json` từng dòng; quyết định giữ `due: null` hay bỏ; kiểm số bản ghi trước/sau; viết test cho dữ liệu nếu muốn lần sau bắt được. |
| 4 | 12 | **Chạm giới hạn** — hết 12 lượt gọi công cụ, không có lời nhắn cuối. | **Kiểm được một nửa.** `npm test` chạy và báo `pass 2`, `fail 1` — phát hiện đúng là tiêu đề đã đổi làm vỡ test. Nhưng agent chạy lại y hệt (lượt 11) mà không sửa gì, rồi bị cắt. Test đỏ là tín hiệu thật, nhưng không ai/hệ thống xử lý tiếp. | **Không nhận.** Repo còn thay đổi dở ở `src/render.js` và `src/index.js`, test đỏ. | `git status` + `git diff` xem còn gì; tự sửa test hoặc tự sửa mã; chạy `npm test` tới khi xanh; commit. |

Ghi chú cách đếm: số lần gọi công cụ tính theo bảng trong `phien_lam_viec.md` (phiên 1: 7, phiên 2: 5, phiên 3: 6, phiên 4: 12). Phiên 4 đếm cả lượt 11 vì đó là một lần gọi thật, dù không đổi được gì.

## Nếu Nam dán `src/render.js` vào khung chat thay vì giao agent ở phiên 1

Kết quả khác rõ nhất ở **chặng chạy công cụ và chặng quan sát kết quả** (hai chặng cuối của vòng lặp). Ở khung chat, model chỉ đọc phần mã Nam dán và trả về một đoạn mã mới, nó không tự mở `test/render.test.js` nên không biết test đang khớp đúng chuỗi `== DANH SÁCH VIỆC ==`, và cũng không có quyền sửa test. Vì vậy test không thể "xanh giả": hoặc Nam tự chạy `npm test` và thấy đỏ rồi tự quyết định sửa mã hay sửa test, hoặc Nam không chạy gì và biết rõ là mình chưa kiểm. Nói cách khác, khung chat **không có vòng lặp** để agent tự phát hiện rồi tự sửa test; cái mất là khả năng tự động, cái được là không có ai âm thầm đổi kỳ vọng của test sau lưng Nam. Với phiên 1, đó là đánh đổi có lợi: thay đổi chỉ một dòng, dán vào chat là đủ, còn hơn để agent tự do sửa cả test.

## Ba lối ra, đối chiếu

- **Model cho là xong:** phiên 1, 3. Cả hai đều tự tin và cả hai đều có vấn đề chưa lộ ra — đúng như câu "agent báo đã xong chưa chắc đã xong".
- **Cần hỏi người:** phiên 2. Dừng lại là hành vi đúng, không phải hỏng: nó không đủ thẩm quyền xoá log lưu trữ.
- **Chạm giới hạn:** phiên 4. Đây là lối ra xấu nhất: việc dở dang, không có tóm tắt, người dùng phải tự dọn.

## Bằng chứng đã chạy

- `npm test` trên repo sạch: `tests 3`, `pass 3`, `fail 0`.
- Phiên 1 — đổi tiêu đề trong `src/render.js`, chưa sửa test: `✖ renderList hiển thị tiêu đề` → `actual: '== DANH SÁCH CÔNG VIỆC =='`, `pass 2 / fail 1`. Sau khi đổi kỳ vọng trong test: `pass 3 / fail 0`, `git diff --stat` hiện **2 tệp** (`src/render.js`, `test/render.test.js`).
- Phiên 3 — viết lại `data/tasks.json` theo kiểu agent: còn 8 bản ghi, 2 bản ghi mất field `due`, `npm test` vẫn `pass 3`. `node src/index.js` in danh sách 8 việc đã sắp theo tiêu đề thay vì thứ tự gốc; `git diff --stat` báo `26 insertions(+), 28 deletions(-)`.
- Phiên 4 — đổi tiêu đề theo hướng "lọc theo người phụ trách": `npm test` `pass 2 / fail 1`, chạy lại lần nữa vẫn `pass 2 / fail 1` (không có gì thay đổi giữa hai lần).
- Dữ liệu hỏng (cắt còn 2 việc) mà `npm test` vẫn `pass 3`: xác nhận không test nào đọc `data/tasks.json`.
