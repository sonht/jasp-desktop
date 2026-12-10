# CLAUDE.md — luật riêng của bản fork sonht/jasp-desktop

Tệp này chỉ có ở bản fork (upstream `jasp-stats/jasp-desktop` không có), để «Sync fork» không bao giờ xung đột.
Hướng dẫn dựng, kiểm thử, kiến trúc JASP: đọc [AGENTS.md](AGENTS.md) của upstream (không sửa tệp đó ở bản fork).

@AGENTS.md

## Không làm trùng: một yêu cầu, một PR

Trước mọi yêu cầu, tra mã nguồn, lịch sử commit (`git log origin/development -i --grep`), Issue và PR đang mở lẫn đã
gộp (`gh api "repos/sonht/jasp-desktop/pulls?state=all&per_page=100"`); tra lại PR đang mở ngay trước khi mở PR. Việc đã
làm thì xác minh và báo cáo, không mở PR mới. Có PR mở cùng nội dung thì đẩy tiếp vào nhánh đó.

## Gộp PR — điều kiện và cách gộp (chủ dự án chốt 10/12/2026)

PR vào `development` của bản fork. Đây là mục DUY NHẤT về gộp PR của bản fork.

1. **Đủ điều kiện gộp** = status `sentinel/local-quality-gate` = `success` trên **đúng head SHA** của PR + không có
   nhận xét blocking chưa xử lý (P0/P1 đã xác minh, vi phạm luật tệp này) + không xung đột. Status do KCB Code Sentinel
   chạy Full trên Mac mini (profile `profiles/repositories/jasp-desktop.json` trong `sonht/kcb-code-sentinel`), bằng chứng
   ký HMAC. `error`/`failure`/`pending`/chưa có status = CHƯA đủ điều kiện. Tra:
   `gh api repos/sonht/jasp-desktop/commits/<head>/statuses`, lấy bản MỚI NHẤT của context đó.
2. **PR đụng lõi C++/QML/CMake** (`Common/`, `CommonData/`, `QMLComponents/`, `Desktop/`, `Engine/`, `SyntaxInterface/`,
   `Tests/`, `Modules/`, `Resources/`, `R-Interface/`, `CMakeLists.txt`, `conanfile.py`, `Tools/CMake/`, tệp
   `.cpp/.h/.qml/.js/.cmake`) cần bài dựng và 8 bộ kiểm C++. Mac mini **chưa có bộ dựng** (đo 10/12/2026) nên status
   của các PR này là `error`: **không gộp**, kể cả khi đọc diff thấy đúng. Không tự xin ngoại lệ để qua cổng.
3. **Cách gộp:** đủ điều kiện thì gộp squash NGAY, không hỏi, bằng lệnh có kiểm cổng của Sentinel (chạy trong bản sao
   `sonht/kcb-code-sentinel`): `bin/sentinel merge --repo-name sonht/jasp-desktop --pr <n>` (thêm `--thu` để chỉ kiểm).
   Lệnh từ chối nếu status mới nhất trên đúng head không phải `success`, rồi gộp kèm `sha`. **Không** bật auto-merge,
   **không** gọi thẳng `.../merge`: bản fork không có check bắt buộc nào nên GitHub sẽ gộp ngay không chờ gì. Đẩy
   commit sửa thì chờ Sentinel kiểm lại commit MỚI.
4. **Cấm vượt rào:** không `--admin`/bypass, không tắt/nới check hay profile, không force-push, không đẩy commit rỗng hay
   đóng/mở lại PR để «đá» kiểm, không bỏ qua hay làm yếu bài kiểm để lấy màu xanh.
5. **Vẫn hỏi chủ dự án trước:** bật/tắt GitHub Actions hay đổi workflow của bản fork, đổi giấy phép, phát hành bản dựng.

## Giấy phép và đồng bộ upstream

- JASP là **AGPL-3.0**: giữ nguyên `COPYING.txt`, giữ `NOTICE.txt` (Sentinel chặn xoá/sửa giấy phép). Mã thêm vào bản fork
  cũng theo AGPL-3.0.
- Không sửa `AGENTS.md`, `.github/` hay tệp upstream chỉ để thêm luật của chủ dự án: thêm vào tệp này. Thay đổi mã muốn
  đưa về upstream thì giữ nhỏ, đúng phong cách upstream.
- «Sync fork» (lấy bản mới của JASP) đẩy thẳng lên `development`, không qua PR; đó là commit của upstream, không thuộc
  luật gộp ở trên.
