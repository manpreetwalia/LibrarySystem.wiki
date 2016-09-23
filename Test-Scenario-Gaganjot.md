# Scenario #: Make Loan (Borrow Book)
# Scenario Description
•This scenario is for borrowing book (Make loan).
•This is the scenario for making loan (borrowing book). The borrower, who is the member of the library, press borrow book button and scans the card for borrowing book. By scanning the card, borrower details will be checked. If there are no any restrictions for borrowing such as loan limit reached and/or fine limit reached, book can be borrowed. Now system will prompt for  scanning books. After scanning book, system asks for printing receipt or not. If press 'yes', system will print the receipt, scan complete and if press 'no', system prints no receipt and scan complete.
Version Control
Version #	Date	Author	Description
0.1	01/09/2016	Manpreet	Initial Draft
1.0	20/09/2016	Gaganjot	Initial Version
# Test Scripts
The following scripts will cover this scenario:
• 1.1 Create loan
• 1.2 IsOverDue
• 1.3 HasReachedLoanLimit
• 1.4 FindLoanByBorrower
Use Case
• Create loan
• IsOverDue
• HasReachedLoanLimit
• FindLoanByBorrower
# Test Components/Requirements
This test scenario covers the following high-level test requirements (see scripts below for specific requirements covered by each test script):
• Library System Software
• Kiosk
• Issue books on loans by members
# User Groups
•Library member
• Library staff
• Technical engineer
 
Script #: Create loan
Script Description
•	Test scripts (aka test procedures) list the specific steps a tester will take, along with the expected results
Step #	Test Action	Expected Results
1 Click on borrow book button	Open scan card window
2 Scan card(get borrower details)	Allow for borrowing()
3 Scan Complete	Ask for receipt
4 Press 'yes' button	Print receipt
5 Press 'no' button	Scan completed (No printing)
6 Click on borrow book button	Open scan card window
7 Scan card(get borrower details)	Borrowing not allowed (condition: borrowing restricted)

# Testing Requirements
This test script covers the following specific testing requirements:
• Library System (Software).
• Required Library system kiosk (Hardware).
# Setup
• A valid library member (Valid library card).
• No loan limit exceeded.
• No fine limit reached.
• Library System (Software).
• Required Library system kiosk (Hardware).
# Teardown
•Borrower successfully created loan.

# Script Steps
Step #	Test Action	Expected Results	Pass/ Fail
1 Click on borrow book button	Open scan card window	Pass
2 Scan card(get borrower details)	Allow for borrowing()	Pass
3 Scan Complete	Ask for receipt	Pass
4 Press 'yes' button	Print receipt	Pass
5 Press 'no' button	Scan completed (No printing)	Pass
6 Click on borrow book button	Open scan card window	Pass
7 Scan card(get borrower details) Borrowing not allowed (condition: borrowing restricted)	Pass
# Test Execution
Date/Time	Tester	Test ID	Test Phase	Status
22/09/16 11:35 am	Gaganjot	L1	System Cycle 1	Failed
22/09/16 3:50 pm	Gaganjot	L8	System Cycle 2	Passed