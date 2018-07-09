FlexibleSalesBookShop class in prBookShop extends BookShop class allowing to create and store books on sale. In order to do that it has a FlexibleSales interface attribute.

* **public FlexibleSalesBookShop(FlexibleSales)**
It will create an empty book shop (no books) where the size (capacity) of the array is given by default, and the parameter gives us the reference for book sale calculating.

* * public FlexibleSalesBookShop(int, FlexibleSales)
It will create an empty book shop (no books) where the size (capacity) of the array is given by the first parameter and the second one gives us the reference for book sale calculating.

* * public void addBook(String, String, double)
It will create a new book using given parameters. If the discount percentage calculated for the Book is greater than 0 it will be created again as a SalesBook. Else, it will remain as a Book.
When the book is created, you have to look for the book in the book shop (searching by author and title). If you find it, it will be replaced in the array by the new one. Else, you will add it to the array.
When the array is full, you have to duplicate the size of the array before adding the new book and you also have to update the number of books in the book shop when needed. It will invoke to getDiscountPercentage and addBook(Book)

