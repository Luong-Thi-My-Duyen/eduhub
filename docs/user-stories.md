\# User Stories – EduHub



\## Sinh viên

\### US01 – Đăng ký tham gia CLB

As a Sinh viên, I want đăng ký tham gia câu lạc bộ, so that tôi có thể tham gia sinh hoạt và sự kiện.

\- Given đang ở trang CLB, When bấm Đăng ký tham gia, Then tạo yêu cầu chờ duyệt.

\- Given đã là thành viên CLB, When mở trang CLB, Then không hiển thị nút đăng ký lại.



\### US02 – Đăng ký sự kiện

As a Sinh viên, I want đăng ký tham dự sự kiện của CLB, so that tôi được giữ chỗ trước ngày tổ chức.

\- Given sự kiện còn chỗ, When đăng ký, Then tạo phiếu ở trạng thái Pending.

\- Given sự kiện đã hết chỗ, When đăng ký, Then hệ thống từ chối và báo hết chỗ.



\### US03 – Check-in sự kiện

As a Sinh viên, I want check-in khi đến sự kiện, so that sự tham gia của tôi được ghi nhận.

\- Given phiếu đăng ký đã Confirmed, When quét QR check-in, Then tạo bản ghi CheckIn.

\- Given phiếu đăng ký đã Cancelled, When thử check-in, Then hệ thống báo lỗi.



\## Ban CLB

\### US04 – Tạo sự kiện

As a Ban CLB, I want tạo sự kiện mới cho CLB, so that sinh viên có thể xem lịch và đăng ký.

\- Given nhập đủ tiêu đề, ngày và sức chứa > 0, When lưu, Then sự kiện được tạo.

\- Given sức chứa <= 0, When lưu, Then hệ thống báo lỗi dữ liệu.



\### US05 – Xem danh sách thành viên \& xuất báo cáo

As a Ban CLB, I want xem danh sách thành viên và báo cáo tham dự, so that tôi thống kê được số lượng đăng ký và check-in.

\- Given sự kiện đã có đăng ký/check-in, When mở báo cáo, Then hiển thị tổng số và danh sách tên.

\- Given chưa có lượt check-in, When mở báo cáo, Then số check-in hiển thị là 0.



\## Admin

\### US06 – Quản lý CLB \& phê duyệt thành viên

As a Admin, I want quản lý CLB và phê duyệt thành viên, so that hệ thống kiểm soát đúng nhân sự.

\- Given có yêu cầu tham gia hợp lệ, When phê duyệt, Then thành viên được thêm vào CLB.

\- Given hồ sơ không hợp lệ, When từ chối, Then yêu cầu bị hủy.

