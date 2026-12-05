# Backlog

### [Vừa] Cancellation không tới tiến trình aegisub-cli

- **Vấn đề**: `GetSubCommentsAsync()` gọi không truyền token; `process.WaitForExitAsync()` không nhận `cancellationToken`, huỷ cũng không kill tiến trình.
- **Vị trí**: `TqkLibrary.Aegisub.TemplateHelper/AegisubHelper.cs:116,145`
- **Vì sao**: không huỷ được job render dài, tiến trình mồ côi.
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
