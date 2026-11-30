# HỆ THỐNG QUẢN LÝ ĐIỂM SINH VIÊN (HPU-SCORE)
**Học phần:** Nhập môn lập trình  
**Đề tài:** ĐỀ 01 - Quản lý điểm sinh viên của lớp học

Dự án cung cấp **1 phiên bản hoàn chỉnh**:
1. **Phiên bản Giao diện Đồ họa Desktop (Win32 Native GUI):** hpu.c $\to$ `hpu.exe`
---

## 1. Hướng dẫn biên dịch và khởi chạy

### Cách 1: Chạy trực tiếp file thực thi đã biên dịch sẵn
Trong thư mục dự án:
- **Khởi chạy Giao diện Desktop GUI:** Nhấp đúp chuột vào file `gui.exe` (hoặc gõ `.\gui.exe` trong terminal).
- **Khởi chạy Giao diện dòng lệnh Console:** Gõ `.\main.exe` trong terminal.

### Cách 2: Tự biên dịch lại bằng Clang / GCC trên Windows
```powershell
# Biên dịch phiên bản GUI Desktop (Win32 Native GUI)
clang -Wall -Wextra -std=c99 -mwindows -o hpu.exe hpu.c -lcomctl32
# (Hoặc dùng gcc: gcc -Wall -Wextra -std=c99 -mwindows -o hpu.exe hpu.c -lcomctl32)
```

### Cách 3: Biên dịch trên Code::Blocks hoặc Dev-C++
- Với `hpu.c`: Tạo New Win32 GUI Application, thêm link library `-lcomctl32` trong Project Build Options $\to$ Linker Settings, dán code và nhấn **F9**.
