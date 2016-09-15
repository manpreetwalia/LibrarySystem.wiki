## **1 Brief Description **

A borrower swipes their library card. If there are no borrowing restrictions they then scan the barcode of each book they wish to borrow. When they have scanning all the books they wish to borrow, a loan slip is printed. 

**2 Actor Brief Descriptions **

2.1 Borrower:  A member of the library who wishes to borrow a book.
 
**3 Preconditions** 

3.1 The borrower must be a member of the library with a valid membership card. 
3.2 All books selected must be shelved in the public area, and have valid book barcodes identifying them to the library system. 

**4 Normal Flow of Events**

Step 	Actor 	System 
1 	1.1 The use case begins when the borrower initiates a loan at the self-service station. 	
1.2 The system prompts the user to swipe their library card 
1.3 The system enables the car reader.

2 	2.1 The borrower swipes their library card through the library card reader. 	
2.2 The system retrieves the borrower’s details. 
2.3 The system displays the borrower’s details. 
2.4 The system enables the scanner

3 	3.1 The borrower scans the book barcode using the book barcode scanner 
	3.2 The system retrieves the book’s details. 
3.3 The system displays the book’s details. 
3.4 The system creates a new pending loan for the book 
3.5 The system adds the new pending loan to the pending loan list. 
3.6 The system displays the current pending loan list. 

4	
4.1 The borrower indicates they have finished scanning books.	
4.2 The system disables the scanner.
4.3 The system displays the finalized pending loan list.

5	5.1 The borrower confirms the finalized pending loan list. 	
5.2 The system records the confirmed loans. 
5.3 The system prints a borrowing slip. 
5.4 The use case terminates.
 
**5 Alternate Flows **
1.1	Borrowing Restrictions Apply
If at step 2.2 of the basic flow the system finds that the borrower has borrowing restrictions due to overdue loans, having borrowed the maximum number of books permitted, or exceeding the maximum amount of fines owing, then:
Step 	Actor 	System 

2.2 		2.2.1 The system displays a borrowing restriction message. 
2.2.2 The system disables the book scanner 
	2.2.3 The user cancels the book borrowing process.	
The use case terminates.

1.2	Borrowing Multiple Books 
If at step 4.1 the borrower indicates that they want to scan more books:
Step 	Actor 	System 
4.1	4.1.1 The borrower indicates they wish to scan more books. 	
4.1.2 The system leaves the scanner enabled
The use case repeats from the beginning of step 3.
1.3	Loan Limit Reached
If at step 4.1.1 the borrower indicates that they want to scan more books, but borrowing an additional book would cause them to exceed the loan limit:
Step 	Actor 	System 
4.1.1		4.1.2.1 The system displays a message telling the user they have reached the loan limit. 
The normal flow is resumed at step 4.2.
_1.4	Finalized Loan List Rejected_
If at step 5.1 the borrower changes their mind about what books to borrow:
Step 	Actor 	System 

_5.1 	5.1.1 The borrower rejects the finalized loan list._ 	
_5.1.2 The system clears the current pending loan list._ 
The normal flow is resumed at step 3.
_1.5	Borrowing Cancelled_
If at any step, up until step 5.1, the user decides not to borrow any books:

_Step 	Actor 	System_ 
X 	X.1 The user cancels the book borrowing process. 	
X.2 The system clears the pending loan list
_The use case terminates_
