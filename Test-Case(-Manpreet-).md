**1. <B1> < Add Book>**

Description:        Add a new book in the library record.
Pre-conditions:   Book must be available.
Post-conditions: Detail of book is show in the catalog.
Data required:     Detail of book like name of book, author name, title, Edition, Publisher etc.


**2. <B2> < Get Book by ID>**

Description:       Search book by entering book id.   .
Pre-conditions:   Book detail must be available in the catalogue, with proper unique id value.
Post-conditions: Display the all detail of book like author name, title, publisher and edition etc.
Data required:   Unique book ID


**3.<B3><List Books>**

Description:        Display all books that are present in library record or catalogue.
Pre-conditions:   Detail of all the books must be available in record
Post-conditions:  Display information about all the books that are present in the catalog.
Data required:     Record of books.


**4.<B4> < Find Book by Author>**

Description:        Search a book from the library catalogue by entering the author name.
Pre-conditions:   Name of author must be entered when record the book in catalogue.
Post-conditions: Display all the detail of book.
Data required:     Author name


**5. **<B5> <Find Book by Title >****

Description:        Search a book from the library catalogue by entering the title of book.
Pre-conditions:   Title of book must be entered when record the book in catalogue.
Post-conditions: Display all the detail of book.
Data required:     Title of book.


6. **<B6> <Find Books by AuthorTitle>**

Description:        Search a book from the library catalogue by entering the author name and title of book. 
Pre-conditions:   Author name and title of book must be entered when record the book in catalogue.
Post-conditions:  Display all the detail of book.
Data required:     Author name and title.


**7.<B7> <Book State>**

Description:        Check the status of book, is available or not. 
Pre-conditions:   Book author name, title or id is known.
Post-conditions:  If book is available show detail of book and if not then display message book is not available.
Data required:     Author name and title.


