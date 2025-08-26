Data Flows (Inputs/Outputs)



D1: Book title, category, author, quantity purchased, unit purchase price, purchase date

D2: None

D3:

* Existing book list (title, category, author, current stock) (if available)
* Information about minimum purchase quantity (Rule R1)
* Information about maximum allowed stock for purchase (Rule R1)

D4: Data from D1 (validated purchase order info)

D5: Data from D4 (purchase order output to document/print)

D6: None



📌 Algorithm (Process Steps)



Receive input data (D1) from the user.

Connect to the Database.

Read reference data D3 from persistent storage (book list, rules).

Check if the entered purchase quantity (from D1) is ≥ minimum purchase quantity (from D3).

Check if the combination of “Book Title, Author, Category” exists in the book list (D3). If not, insert a new book record into the Books table.

Check if the current stock of the book is less than the allowed maximum stock threshold (from D3).

If conditions in Step 4 or Step 6 are not satisfied, go to Step 11.

Save validated purchase order data (D4) into persistent storage (database).

Output purchase order (D5) to the printer.

Close the database connection.

End process.

