## UI Components

| #  | Name                 | Type        | Constraint | Function                                                                 |
|----|----------------------|-------------|------------|--------------------------------------------------------------------------|
| 1  | tieuDeLabel          | JLabel      | —          | Display title; indicates Sales Invoice screen.                           |
| 2  | timKiemTxt           | JTextField  | —          | Input field to search for books.                                         |
| 3  | xoaSachBtn           | JButton     | —          | Remove a book from invoice (trash icon, top right).                      |
| 4  | tenSachTbl           | JTable      | —          | Show book list (title, year, price, stock).                              |
| 5  | hoaDonLabel          | JLabel      | —          | Label: "Invoice" section.                                                |
| 6  | sdtTxt               | JTextField  | Numeric    | Enter customer phone number.                                             |
| 7  | ngayLapDateChooser   | JDateChooser| —          | Select invoice date.                                                     |
| 8  | khachHangTxt         | JTextField  | —          | Enter customer name.                                                     |
| 9  | maNhanVienTxt        | JTextField  | —          | Enter staff ID.                                                          |
| 10 | hoaDonTbl            | JTable      | —          | Display invoice details (books, qty, subtotal).                          |
| 11 | huyBtn               | JButton     | —          | Cancel invoice.                                                          |
| 12 | thanhToanBtn         | JButton     | —          | Confirm payment & finalize invoice.                                      |
| 13 | tongTienLabel        | JLabel      | —          | Display total invoice amount.                                            |
| 14 | daTraLabel           | JLabel      | —          | Display amount paid.                                                     |
| 15 | conLaiLabel          | JLabel      | —          | Display outstanding balance.                                             |
| 16 | nhapSLDialog         | JDialog     | —          | Popup to enter book quantity.                                            |
| 17 | soLuongTxt           | JTextField  | Numeric    | Input quantity for selected book.                                        |
| 18 | huyNhapSLBtn         | JButton     | —          | Cancel quantity input.                                                   |
| 19 | luuSLBtn             | JButton     | —          | Save entered quantity.                                                   |
| 20 | thuTienDialog        | JDialog     | —          | Popup to enter payment amount.                                           |
| 21 | tienKhachTraTxt      | JTextField  | Numeric    | Input payment amount.                                                    |
| 22 | huyThuTienBtn        | JButton     | —          | Exit payment dialog.                                                     |
| 23 | xacNhanThuTienBtn    | JButton     | —          | Confirm payment.                                                         |