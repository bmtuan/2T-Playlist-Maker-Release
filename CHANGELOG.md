# Changelog

## v0.8.0 — 2026-12-17

- Tên playlist xuất ra giờ kèm **ID video của track đầu**: nếu tên file track kết thúc bằng ID (VD `Song [dQw4w9WgXcQ].mp3`, `Song-dQw4w9WgXcQ.mp3`), ID đó được gắn vào cuối tên file, VD `… - Vol 01 [dQw4w9WgXcQ].mp3`
- Tên ở màn **Xem trước** cũng hiện sẵn ID

## v0.7.0 — 2026-12-17

- Tùy chỉnh **prompt của AI đặt tiêu đề**: ô **Prompt** mới trong mục AI đặt tiêu đề cho sửa trực tiếp cách AI viết tiêu đề, mô tả, tags và hashtag
- Prompt được lưu trên máy, dùng cho cả khi xuất lẫn nút **Thử tiêu đề AI**; nút **Khôi phục mặc định** để quay về prompt gốc

## v0.6.0 — 2026-12-08

- Tính năng mới **Cắt đoạn**: nhập các đoạn cần cắt (VD `33:20 - 33:23 | 33:30 - 33:33`, ngăn cách bằng khoảng trắng, `|`, `;` hoặc `,`), chọn cắt bỏ hoặc chỉ giữ các đoạn đó. Hợp để bỏ đoạn bị YouTube báo bản quyền
- File cắt lưu cạnh file gốc (`- cut`), chỗ nối có fade nhẹ không bị tiếng bụp; tracklist trong file `- YouTube.txt` đi kèm tự dời mốc thời gian
- Nút **Cắt đoạn** ngay trong tab Kết quả của mỗi playlist
- Giao diện mới có sidebar: Tạo playlist / Cắt đoạn / Cài đặt, đánh dấu tác vụ đang chạy

## v0.5.0 — 2026-12-01

- Kéo thả đổi thứ tự file ngay trong bảng Danh sách file: thứ tự này là thứ tự lấy bài khi ghép playlist (tự tắt Xáo trộn khi kéo)
- Quét lại cùng thư mục (VD khi đổi "Track ≤") vẫn giữ thứ tự đã sắp

## v0.4.0 — 2026-11-26

- Đổi thứ tự bài trong playlist ngay ở màn Xem trước: kéo thả bằng tay nắm ⠿ ở đầu mỗi dòng
- Nút "Xáo lại thứ tự" để xáo ngẫu nhiên các bài của từng playlist
- Playlist có lặp: chỉ cần sắp các bài gốc, phần lặp tự đi theo thứ tự mới

## v0.3.0 — 2026-11-25

- Số lần lặp tùy chỉnh: phát các bài của mỗi playlist đúng N lần (A B C A B C…)
- Kết hợp với "Track / playlist" để lặp từng file thành video dài, VD mỗi file × 10 (khi đó bỏ qua Tối thiểu / Tối đa)
- Để "Track / playlist" = 0 thì app tự chọn số bài sao cho sau khi lặp vẫn nằm trong khoảng thời lượng

## v0.2.0 — 2026-11-21

- Loop cho đủ thời lượng: ít bài vẫn tạo được video dài, các bài trong playlist được lặp lại tới khi đạt thời lượng mong muốn (không vượt Tối đa)
- Chọn số track mỗi playlist (Track / playlist): mỗi playlist đúng N bài khác nhau, kết hợp với Loop để lặp N bài đó lên thời lượng mong muốn
- Tiêu đề, số bài và AI đặt tên tính theo số bài khác nhau, không đếm lần lặp

## v0.1.0 — 2026-11-20

Bản phát hành đầu tiên của 2T Playlist Maker.

- Ghép file âm thanh ngắn thành playlist dài (mặc định 1–2 giờ), đặt tên chuẩn SEO YouTube, kèm file mô tả có tracklist + timestamp
- Kích hoạt bằng license key (Licensify)
- AI đặt tiêu đề, mô tả, tags đi kèm license, không cần OpenAI API key
- Tự kiểm tra và cài bản cập nhật trong Cài đặt
- Giao diện gọn, không cần cuộn; danh sách file / xem trước / kết quả chia tab
