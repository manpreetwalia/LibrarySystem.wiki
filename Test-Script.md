### Test Name: Make Loan
Use Case Tested: Create loan
Test Description: Borrower swipes their library card. If no any restrictions, scan book and loan created. Testing for making loan for existing library member. Returning the borrower details, book detail, borrow date and due date.
Pre-conditions: Borrower must be library member and having library card. Book must have valid barcode. No borrow restrictions.
Post-conditions: Loan created and print slip.
Notes:	Borrower must be a member of library.
Result (Pass/Fail/Warning/Incomplete)	
	TEST STEP	EXPECTED TEST RESULTS	P/ F
1.		Scan card/Fill borrower id	Borrowing allowed	P	
2.		Scan books	Book scanned	P	
3.		Create loan	Loan created	P	

Test Data Table
	1	2	3	4	5
[Data field 1]	Gagan
	Saini	044768778	gagansaini@gmail.com	11578978
[Data field 2]	Liang
	Java	0448795577	111
	N/A
[Data field 3]	Borrow date
	Due date	N/A	N/A	N/A



