##### Data Flows



D1: Customer name, invoice date, list of books to purchase, purchase quantity per book, and payment amount

D2: None

D3:

* Book information: title, category, purchase price, current stock (from BOOK table)
* Customer debt information (from CUSTOMER table)
* Maximum debt allowed for a customer to make purchases
* Minimum stock allowed after a sale (R2)
* Sales price coefficient (R2)

D4:

D1 + total amount (stored in INVOICE)

Updated book stock (in BOOK)

D5: D1 + total amount (displayed to user)

D6: None

D7: Amount paid by customer

D8: Customer debt balance and remaining balance after payment

D9: None



##### Algorithm (Process Steps)



1. Receive input data (D1) from user.
2. Connect to the Database.
3. Read reference data (D3) from storage (BOOK, CUSTOMER, PARAMETERS).
4. Check if customer in D1 exists in customer list (D3).
   	If not → add new customer.
5. Validate customer debt: ensure current debt ≤ maximum allowed (D3).
6. Calculate new stock levels after sale.
7. Check if new stock levels are ≥ minimum stock threshold (D3).
8. If Step 5 or Step 7 fail → go to Step 19 (end).
9. Calculate sales price for each book:
   	Sales Price = Purchase Price × Sales Coefficient (from D3).
10. Calculate total amount:
    	For each book: Quantity × Sales Price
    	Sum = Total Amount.
11. Save D4 (invoice + updated stock) into database.
12. Display D5 (invoice + total) on screen.
13. Receive payment input (D7) from user.
14. Calculate remaining balance = Payment – Total Amount.
15. Calculate updated customer debt (if any).
16. Save results:
    	Payment + remaining balance into INVOICE.
    	Updated debt into CUSTOMER.
17. Print D5 + payment amount (D7) + remaining balance.
18. Close database connection.
19. End process.
