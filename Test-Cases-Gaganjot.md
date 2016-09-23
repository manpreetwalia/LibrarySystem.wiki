#####  <L1> - <CreateLoan>:

## Description: Borrower swipes their library card. If no any restrictions, scan book and loan created.
## Pre-conditions: Borrower must be library member and having library card. Book must have valid barcode. No borrow ## restrictions. (No FineLimitReached and/or No more than three books can be issued).
## Post-conditions: Loan created and print slip.
## Data required: Member details, Book details.

## <L2> - <IsOverDue>:

## Description: Checking for overdue items/loan.
## Pre-conditions: Book must be issued and Current date must be greater than due Date.
## Post-conditions: Returned within time limit or not. If IsOverDue, add fine and display overdue and fine amount.
## Data required: Member detail, Book details, Borrow date, Due date.

## <L3> - <HasReachedLoanLimit>:

## Description: Checking the loan limits for borrower.
## Pre-conditions: Verify member ID and pending loan list exist.
## Post-conditions: Number of current loans equal to loan limit or not displayed on screen.
## Data required: Borrower/Member ID,

### <L4> - <GetLoanByID>:

Description: Getting loan details by borrower Id.
Pre-conditions: Borrower must exist.
Post-conditions: Display all pending loan.
Data required: Borrower id.

### <L5> - <GetLoanByBook>:

Description: Getting loan details by filling book details.
Pre-conditions: Must fill book details.
Post-conditions: Display loan.
Data required: Book details .

### <L6> - <ListLoan>:

Description: Give all pending loans.
Pre-conditions: Borrower must have pending loan.
Post-conditions: Display pending loans.
Data required Borrower id and last name.

### <L7> - <findLoanByBorrower>:

Description: Getting loan details by filling borrower details.
Pre-conditions: Borrower must exist and have pending loans.
Post-conditions: Display pending loans.
Data required: Borrower details.

### <L8> - < findLoanByBookTitle>:

Description: Getting loan details by filling book details.
Pre-conditions: Book must exist and have a valid barcode.
Post-conditions: Display pending loans.
Data required: Book details.