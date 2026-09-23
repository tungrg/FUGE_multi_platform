# FuGrade for Linux

A local, browser-based gradebook editor for FuGrade `.fg` files. Open `index.html` in Firefox, Chrome, or another modern browser on Linux. No installation, server, or network connection is required.

Choose **Open .fg file** to load a gradebook. If it has a password hash, the app asks for the password before showing the data. Edit student names, roll numbers, comments, and grades in the table. Use **Export CSV** or **Export Excel** to download the current class table. Use **Import CSV / Excel** to replace the current class table from a CSV file or the first worksheet of an `.xlsx` workbook, then choose **Save .fg**. The import file needs `Roll`, `Student` (or `Name`), and grade component columns; `Comment` is optional. In the save dialog, keep **Protect with password** selected and enter a password to require one when opening the saved file, or clear the checkbox to save without a password. Saving downloads a new file and does not overwrite the original.

The app reads and writes the FuGrade `.fg` format: UTF-8 XML encoded as space-separated hexadecimal bytes. Password-protected samples store an MD5 password hash in the XML; the grade data itself is not encrypted. Password protection therefore prompts at open time but does not conceal the file contents. Files remain on your computer and are processed in the browser.

Ordinary grades accept values from 0 to 10; the special `Status` component accepts 0 or 1.

### Vì sao có phiên bản Linux?

FuGrade ban đầu chỉ có phiên bản chạy trên Windows. Vì vậy, mình đã tự vibe code một ứng dụng để có thể mở và sử dụng bảng điểm trên Linux và các nền tảng khác có trình duyệt web hiện đại. Ứng dụng bổ sung chức năng xuất bảng điểm thành file Excel (`.xlsx`) hoặc CSV, và nhập file Excel để lấy toàn bộ danh sách sinh viên cùng điểm vào file FuGrade (`.fg`). Với workbook Excel có nhiều sheet, ứng dụng chỉ lấy sheet đầu tiên làm dữ liệu nguồn.


