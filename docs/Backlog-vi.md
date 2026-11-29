# Backlog

### [Cao] `GetSubCommentsAsync` thay field int/string bằng tên kiểu

- **Vấn đề**: nhánh `else` dùng `item.Value.ToString()`, mà `item.Value` là `AegisubTemplateConfigureFieldValue` (không override `ToString`), nên chuỗi thay vào template là `TqkLibrary.Aegisub.Models.AegisubTemplateConfigureFieldValue` thay vì giá trị. Nhánh Color/float thì đúng (dùng `item.Value.Value`).
- **Vị trí**: `TqkLibrary.Aegisub/Models/AegisubTemplateConfigureData.cs:102`
- **Vì sao**: mọi field kiểu int/string trong template sinh ra script Lua sai.
- **Ngày ghi**: 2026-11-30

### [Cao] `SplitWords` trả trùng dòng khi câu vừa khung

- **Vấn đề**: khi `size.Width <= maxWidth` đã `yield return sentence` nhưng không `yield break`, nên vẫn chạy tiếp phần tách và trả thêm các dòng con.
- **Vị trí**: `TqkLibrary.Aegisub.TemplateHelper/AegisubTemplateExtensions.cs:15-21`
- **Vì sao**: `AegisubHelper` (khi `IsAllowSplitLine`) sinh dialogue lặp, chữ chồng nhau.
- **Ngày ghi**: 2026-11-30

### [Cao] `SplitWords` làm mất từ cuối khi từ cuối gây tràn

- **Vấn đề**: tại `i == Count-1` mà cụm nhiều từ tràn, chỉ lấy `i - wasTakeCount` từ (bỏ từ `i`), đặt `wasTakeCount = i` rồi vòng `for` kết thúc nên từ cuối không bao giờ được trả ra. Lỗi có ở cả nhánh có `Words` và nhánh tách theo `Text`.
- **Vị trí**: `TqkLibrary.Aegisub.TemplateHelper/AegisubTemplateExtensions.cs:25-49`, `:56-80`
- **Vì sao**: mất chữ cuối câu khi xuống dòng.
- **Ngày ghi**: 2026-11-30

### [Cao] Số thực trong file ASS định dạng theo culture hiện tại

- **Vấn đề**: `Spacing/Outline/Shadow.ToString("F1")` và `f.ToString("F1")` dùng `CurrentCulture`; trên vi-VN ra `1,5`, mà dấu phẩy là dấu phân tách trường của dòng `Style:` nên lệch cột. `float.Parse`/`int.Parse` khi đọc template cũng phụ thuộc culture.
- **Vị trí**: `TqkLibrary.Aegisub/Models/AssStyleData.cs:95,98-99`; `TqkLibrary.Aegisub/Models/AegisubTemplateConfigureData.cs:98`; `TqkLibrary.Aegisub/JsonConverters/AegisubTemplateDictionaryFieldValueConverter.cs:120,128`
- **Vì sao**: file sub hỏng tuỳ máy; cần `CultureInfo.InvariantCulture`.
- **Ngày ghi**: 2026-11-30

### [Vừa] Regex field không khớp giá trị thập phân/âm, field min/max không được thay

- **Vấn đề**: nhóm `([A-z0-9]+)` không chứa `.` hay `-`, nên `[xFloat;1.5]` hoặc giá trị âm không được nhận; `GetSubCommentsAsync` chỉ thay mẫu 2 phần `[name;x]`, mẫu 4 phần `[name;v;min;max]` giữ nguyên trong output. `[A-z]` còn khớp cả các ký tự `[\]^_` và backtick.
- **Vị trí**: `TqkLibrary.Aegisub/Models/AegisubTemplateConfigureData.cs:16-17,105`
- **Vì sao**: field float trong template không dùng được; script Lua chứa placeholder thô.
- **Ngày ghi**: 2026-11-30

### [Vừa] Cancellation không tới tiến trình aegisub-cli

- **Vấn đề**: `GetSubCommentsAsync()` gọi không truyền token; `process.WaitForExitAsync()` không nhận `cancellationToken`, huỷ cũng không kill tiến trình.
- **Vị trí**: `TqkLibrary.Aegisub.TemplateHelper/AegisubHelper.cs:116,145`
- **Vì sao**: không huỷ được job render dài, tiến trình mồ côi.
- **Ngày ghi**: 2026-11-30

### [Thấp] Giá trị chứa `$` bị hiểu là substitution của `Regex.Replace`

- **Vấn đề**: `replaced` truyền thẳng làm replacement pattern, `$1`/`$$` trong giá trị bị thay thế.
- **Vị trí**: `TqkLibrary.Aegisub/Models/AegisubTemplateConfigureData.cs:105`
- **Vì sao**: nên escape `$` hoặc dùng overload `MatchEvaluator`.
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
