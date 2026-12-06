<p align="center">
  <img src="https://raw.githubusercontent.com/bimwright/.github/master/assets/logos/bimwright-logo.png" alt="bimwright" width="480" />
</p>

<h1 align="center">bimwright</h1>

<p align="center">
  Cổng MCP mã nguồn mở chạy cục bộ và kho tri thức BIM cho các ứng dụng desktop của Autodesk.
</p>

<p align="center">
  <a href="https://bimwright.dev"><strong>bimwright.dev</strong></a>
</p>

<p align="center">
  <a href="README.md">English</a> | Tiếng Việt | <a href="README.zh-CN.md">简体中文</a> | <a href="README.ja.md">日本語</a>
</p>

## Tổng quan

`bimwright` phát triển các cổng Model Context Protocol (MCP) mã nguồn mở bằng `.NET`, kết nối các AI client hỗ trợ MCP (Claude, Antigravity, Codex, Grok Build, Pi, OpenCode, Devin, Kilo, Hermes, OpenClaw và các stdio MCP client khác) trực tiếp tới phiên Autodesk Revit, AutoCAD, Inventor và Navisworks Manage `2022-2027` chạy trên máy bạn thông qua API gốc. Mọi thao tác chạy hoàn toàn cục bộ qua kênh loopback có xác thực, không qua cloud.

Tên **bimwright** ghép **BIM** với **wright**, từ tiếng Anh cổ chỉ người thợ chế tạo hoặc xây dựng (như trong *shipwright*). Chúng tôi xây dựng công cụ dễ đoán, kiểm toán được và đảo ngược được cho người làm thiết kế và xây dựng.

## Kho mã nguồn

| Kho mã nguồn | Ứng dụng / Phạm vi | Công cụ (Chỉ đọc) | Tóm tắt | Giấy phép |
|---|---|---:|---|---|
| [**rvt-mcp**](https://github.com/bimwright/rvt-mcp) | Autodesk Revit 2022-2027 | 260 (105) | Truy vấn và kiểm toán mô hình BIM, tạo và sửa đối tượng, view, sheet, bảng thống kê, family, MEP và kết cấu. | Apache-2.0 |
| [**dwg-mcp**](https://github.com/bimwright/dwg-mcp) | Autodesk AutoCAD 2022-2027 | 78 (29) | Truy vấn entity, layer, block, vẽ và sửa hình học DWG, kích thước, bảng, chuẩn hóa text Unicode, chụp view và xuất DXF. | Apache-2.0 |
| [**ipt-mcp**](https://github.com/bimwright/ipt-mcp) | Autodesk Inventor 2022-2027 | 150 (39) | Dựng chi tiết tham số, sketch, feature, kim loại tấm, iPart, cụm lắp ráp và bản vẽ kỹ thuật native kèm view, kích thước và bảng BOM. | Apache-2.0 |
| [**nwd-mcp**](https://github.com/bimwright/nwd-mcp) | Autodesk Navisworks Manage 2022-2027 | 35 (25) | Truy vấn thuộc tính, tìm và chọn đối tượng, điều khiển hiển thị và điều hướng viewpoint trong mô hình phối hợp tổng hợp. | Apache-2.0 |
| [**bim-wiki**](https://github.com/bimwright/bim-wiki) | Kho tri thức BIM | - | Kho tri thức BIM song ngữ (ưu tiên tiếng Việt) về ISO 19650, quản lý thông tin, triển khai dự án, biểu mẫu điền sẵn và pháp lý BIM Việt Nam. | CC-BY-SA 4.0 |

## Kiến trúc chung

- **Thuần C#/.NET chạy cục bộ:** Mỗi cổng `<ext>-mcp` gồm một MCP stdio server `.NET` cục bộ kết nối tới add-in in-process theo từng năm phiên bản qua Loopback TCP hoặc Named Pipe có xác thực token.
- **Ưu tiên an toàn và đối chiếu:** Mỗi cổng bắt buộc ghim PID và tài liệu đang mở trước khi ghi, hỗ trợ chế độ `--read-only` với danh sách allowlist có test kiểm chứng, kèm thông báo tiến độ và cửa sổ báo cáo có link nhảy tới đối tượng ngay trong ứng dụng.
- **Công cụ có kiểu kèm mở rộng có kiểm soát:** Tác vụ thường dùng đi qua công cụ MCP có kiểu rõ ràng; tác vụ nâng cao dùng C# đồng bộ có kiểm soát (có nút tắt tường minh) và ToolBaker tùy chọn chỉ đóng gói khi người dùng chấp thuận.

## Cách đặt tên

Tên các cổng lấy cảm hứng từ phần mở rộng tệp quen thuộc: `.rvt` cho mô hình Revit, `.dwg` cho bản vẽ AutoCAD, `.ipt` cho chi tiết Inventor và `.nwd` cho mô hình phối hợp Navisworks. Quy ước `<ext>-mcp` giúp người dùng nhận diện nhanh ứng dụng và quy trình phục vụ, đồng thời giữ tên gọi thống nhất cho cả hệ sinh thái. Đây là dấu hiệu nhận diện, không phải giới hạn về định dạng tệp hay quy trình hỗ trợ.

Cách đặt tên giải thích nguồn gốc dự án, không hàm ý sở hữu tên định dạng tệp hay đứng ngoài phạm vi bảo hộ nhãn hiệu. Các nhãn hiệu liên quan thuộc chủ sở hữu tương ứng. Nếu bạn dự định xây dựng công cụ tương tự dưới tên gọi gần giống, vui lòng liên hệ trước - chúng tôi ưu tiên hợp tác hơn là phân mảnh.

Duy trì bởi [@lekhoa221](https://github.com/lekhoa221).

---

<sub>Autodesk, AutoCAD, DWG, Inventor, Navisworks và Revit là nhãn hiệu hoặc nhãn hiệu đã đăng ký của Autodesk, Inc. và/hoặc các công ty con, công ty liên kết. bimwright là dự án mã nguồn mở độc lập, không liên kết, không được tài trợ và không được bảo chứng bởi Autodesk, Inc.</sub>
