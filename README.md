# SPEAKING-ON-TAP

Repo chứa file HTML ôn Speaking của học sinh (mỗi em 1 file `<Tên>_SPEAKING.html`, tự chứa audio nhúng base64). Học sinh mở link GitHub Pages, bấm tên mình trong `index.html` để ôn bất cứ lúc nào.

- Repo: https://github.com/msphuong1234-gif/SPEAKING-ON-TAP
- Trang danh sách (GitHub Pages): https://msphuong1234-gif.github.io/SPEAKING-ON-TAP/
- Link từng em: `https://msphuong1234-gif.github.io/SPEAKING-ON-TAP/<Tên>_SPEAKING.html`

## Cách cập nhật (thêm học sinh mới / sửa file cũ)

Thư mục repo local (đầy đủ, KHÔNG để ở /tmp):
`~/workspace/github-repos/SPEAKING-ON-TAP/`
File gốc của học sinh nằm ở:
`~/workspace/goals/school-wide-speaking-test/files/*_SPEAKING.html`

1. Copy file HTML mới vào thư mục repo local (giữ nguyên tên file), thêm 1 dòng link vào `index.html` đúng nhóm khối 11/12.
2. Chạy script push (tự chia lô nhỏ vì giới hạn 413, tự bỏ qua file đã push theo sync record, dừng ngay khi lỗi):

   ```
   python3 ~/workspace/github-repos/push_speaking.py
   ```

   Mỗi lô push cần cô bấm duyệt 1 thẻ phê duyệt (GitHub connector không có preapproval gom thẻ). Giới hạn thực tế của kênh push: file đơn > ~5 MB/lô bị HTTP 413 — 2 file `YenNhi_SPEAKING.html` (12,0 MB) và `ThuyHien_SPEAKING.html` (11,3 MB) đã thử push riêng từng file vẫn 413 (11/12/2026), cần upload qua giao diện web GitHub (Add file → Upload files). Khi chạy script mà muốn bỏ qua file quá lớn, dùng biến môi trường: `SPEAKING_EXCLUDE=YenNhi_SPEAKING.html,ThuyHien_SPEAKING.html python3 ~/workspace/github-repos/push_speaking.py`. Script ghi sync record ở file kề bên thư mục:
   `~/workspace/github-repos/SPEAKING-ON-TAP.muse-github-snapshot-sync.json`
   Lưu ý: nếu sửa nội dung 1 file đã push rồi, script sẽ bỏ qua vì file đã có trong sync record — khi đó xóa entry chứa file đó khỏi sync record (hoặc sửa script) rồi chạy lại. KHÔNG push từ thư mục staging chỉ chứa 1 phần file; luôn push từ thư mục repo đầy đủ này.
3. Sau khi push, kiểm tra TẤT CẢ file trên Pages đều trả 200 (không chỉ file mới):

   ```
   cd ~/workspace/github-repos/SPEAKING-ON-TAP
   for f in index.html *_SPEAKING.html; do echo "$f $(curl -s -o /dev/null -w '%{http_code}' https://msphuong1234-gif.github.io/SPEAKING-ON-TAP/$f)"; done
   ```

   Pages có thể cần vài phút để triển khai bản mới; 404 ngay sau push chưa chắc là sai đường dẫn — đối chiếu cây file trên repo (GitHub web/API) trước khi kết luận.
