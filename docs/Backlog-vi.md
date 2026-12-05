# Backlog

### [Thấp] Đọc template trong GetSubCommentsAsync không nhận CancellationToken

- **Vấn đề**: phần chờ/kill tiến trình aegisub-cli đã sửa (2026-12-06). Còn lại: `AegisubTemplateConfigureData.GetSubCommentsAsync()`/`LoadFieldAsync()` (virtual, public) không có tham số `CancellationToken`; thêm tham số là đổi API công khai, cần user quyết.
- **Vị trí**: `TqkLibrary.Aegisub/Models/AegisubTemplateConfigureData.cs:21,78`; nơi gọi `TqkLibrary.Aegisub.TemplateHelper/AegisubHelper.cs:116`
- **Vì sao**: đọc file template không huỷ được (ngắn, ảnh hưởng nhỏ).
- **Ngày ghi**: 2026-11-30

### [Thấp] Nhánh `GDI` của `FontMeasurer` không biên dịch được

- **Vấn đề**: khối `#if GDI` dùng `_typeface`, `_skFont`, `_fontMetrics`, `_height` vốn chỉ khai trong `#if SkiaSharp`; csproj hiện chỉ định nghĩa `SkiaSharp`.
- **Vị trí**: `TqkLibrary.Aegisub.TemplateHelper/FontMeasurer.cs:36-59`
- **Vì sao**: code chết/hỏng; bật `GDI` là lỗi build. Nên dọn hoặc sửa.
- **Ngày ghi**: 2026-11-30

### [Thấp] Chưa có project test

- **Vấn đề**: repo không có test cho `SplitWords`, `GetSubCommentsAsync`, định dạng ASS.
- **Vị trí**: gốc repo
- **Vì sao**: các lỗi [Cao] ở trên đều là logic thuần, dễ viết unit test chặn.
- **Ngày ghi**: 2026-11-30

### [Thấp] ToTimeString ra chuỗi sai khi TimeSpan âm

- **Vấn đề**: `ToTimeString` ghép trực tiếp từng thành phần; TimeSpan âm (vd `next.Start - current.End` khi từ chồng nhau, hay Start âm) cho chuỗi kiểu `0:-1:-5.-30`, ASS không đọc được. Nên kẹp về 0 hoặc ném lỗi; cần chọn hành vi.
- **Vị trí**: `TqkLibrary.Aegisub/AegisubExtensions.cs:29`
- **Vì sao**: dữ liệu đầu vào lệch thời gian sinh file ASS hỏng mà không báo.
- **Ngày ghi**: 2026-12-06
