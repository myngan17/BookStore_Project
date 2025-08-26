# Sales Invoice – Events & Handlers

| #  | Event                                      | System Response                                                                 |
|----|--------------------------------------------|----------------------------------------------------------------------------------|
| 1  | Click **Thanh toán** button                | Generate invoice (apply rules QĐ2, QĐ4).                                         |
| 2  | Enter invalid input in fields              | Show error, block adding book to invoice.                                        |
| 3  | Enter customer phone number                | - If exists → auto-fill customer name.  <br> - If new → allow entry and auto-create on payment. |
| 4  | Click **Thanh toán** with empty invoice    | Show error: must select at least one book.                                       |
| 5  | Enter quantity > available stock in dialog | Show error: "Quantity exceeds available stock."                                  |