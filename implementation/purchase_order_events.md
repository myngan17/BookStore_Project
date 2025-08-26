# Purchase Order – Events & Handlers

| # | Event                                  | Handler / System Action                                                                 | Rules / Validation |
|---|----------------------------------------|------------------------------------------------------------------------------------------|--------------------|
| 1 | Click **nhapKhoBtn** (Create PO)       | Validate all rows → check QĐ1 → persist PO → update stock → success message             | QĐ1: qty ≥ 150; only if current stock < 300 |
| 2 | Click **thoatBtn** (Exit)              | Prompt confirm → close screen                                                            | UX confirm |
| 3 | Click **themBtn** with invalid inputs  | Show error and **do not** add row                                                        | Numeric, required fields |
| 4 | Add book not in DB                     | On **themBtn**: show “book not found”; suggest **sachMoiBtn** to add                     | Data existence check |
| 5 | Click **nhapKhoBtn** with empty table  | Show “no items to purchase” → block                                                      | Required at least one line |
