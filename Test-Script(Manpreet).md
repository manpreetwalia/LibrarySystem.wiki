**Test Name**	BOOK
**Use Case Tested:**	Add  New Book
**Test Description:**	Add a new book in the library record.
**Pre-conditions**	Book must be available
**Post-conditions	**Detail of book is shown in the catalog.
**Notes:**	To enter a new book in record detail of book like name of book, author name, title, Edition, Publisher etc is required.
**Result** (Pass/Fail/Warning/Incomplete)	
	TEST STEP	EXPECTED TEST RESULTS	P	F
1.		Click on add new book	Ask for enter detail	P	
2.		Enter Author name 	Display author name	P	
3.		Enter Title 	Display Title	P	
4.		Enter ID	Display ID	P	
**Test Data Table**
	1	2	3	4	5
Author Name	Y.Liang				
Title	Introduction to java	Introduction to database	Introduction to .net	Introduction to Networking	Introduction to Data mining
ID	1234	4567	7891	1472	2583








**Test Name**	BOOK
**Use Case Tested:**	Get Book by ID
**Test Description:**	Search book by entering book id.   .

**Pre-conditions**	Book detail must be available in the catalogue, with proper unique id value
**Post-condition**s	 Display the all detail of book like author name, title, publisher and edition etc.

**Notes**:	Search a book by id, unique book ID is required.
**Result** (Pass/Fail/Warning/Incomplete)	
	TEST STEP	EXPECTED TEST RESULTS	P	F
1	Click on search book	Ask for enter ID	P	
2	Enter ID	Display Detail of book	P	
**Test Data Table**
	1	2	3	4	5
Author Name	Y.Liang				
Title	Introduction to java	Introduction to database	Introduction to .net	Introduction to Networking	Introduction to Data mining
ID	1234	4567	7891	1472	2583











**Test Name**	BOOK
**Use Case Tested:**	List Books
**Test Description:**	Display all books that are present in library record or catalogue 
**Pre-conditions**	Detail of all the books must be available in record

**Post-conditions**	Display information about all the books that are present in the catalog.

**Notes:**	To check all books their should be proper record of books is available I database.

**Result** (Pass/Fail/Warning/Incomplete)	
	**TEST STEP	EXPECTED TEST RESULTS**	P	F
1	List Books	Display options	P	
2	Available	Display list of all available books	P	
3	Issued	Display list of all issued books	P	
				
**Test Data Table**
	1	2	3	4	5
Author Name	Y.Liang				
Title	Introduction to java	Introduction to database	Introduction to .net	Introduction to Networking	Introduction to Data mining
ID	1234	4567	7891	1472	2583

