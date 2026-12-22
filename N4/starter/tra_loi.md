phần tử được chọn là `<div class="overlay">`
Vì .overlay (position: fixed) và phủ kín khung nhìn, đứng sau `<header>` (position: sticky; top: 0; z-index: 10), Khi chưa đặt z-index lớn hơn 10 cho .overlay, lớp phủ nằm trên vùng tên phòng khám nên thao tác chuột phải chọn phần tử là `<div class="overlay">`.

Điểm tựa của nút "Đóng" là gì nếu bỏ position của .dialog:
Điểm tựa là .overlay
  .close-link có position: absolute, nên neo theo tổ tiên gần nhất có position khác static. Nếu bỏ position của .dialog, tổ tiên gần nhất có position khác static là `<div class="overlay">` (position: fixed), nên nút "Đóng" lấy .overlay làm điểm tựa thay vì .dialog.