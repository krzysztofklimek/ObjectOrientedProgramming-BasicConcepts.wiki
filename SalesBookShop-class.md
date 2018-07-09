SalesBookShop class in prBookShop extends BookShop class allowing to create and store books on sale. So, it has one String array with the name of authors on sale and it also has a double number to keep the discount percentage to be applied for those authors.

* **public SalesBookShop(double, String[])**
It will create an empty book shop (no books) where the size (capacity) of the array is the value by default. First parameter gives us the discount percentage and second one gives us authors on sale list.

* **public SalesBookShop(int, double, String[])**
It will create an empty book shop (no books) where the size (capacity) of the array is given by the first parameter, second one gives us the discount percentage and the third one gives us authors on sale list.

* **public void addBook(String, String, double)**
It will create a new book using given parameters. If the author of the Book is in the sales author list then it will create a SalesBook using the discount percentage in the SalesBookShop. Else, it will create just a Book.
When the book is created, you have to look for the book in the book shop (searching by author and title). If you find it, it will be replaced in the array by the new one. Else, you will add it to the array.
When the array is full, you have to duplicate the size of the array before adding the new book and you also have to update the number of books in the book shop when needed. It will invoke to addBook(Book)

* **private int seekSalesAuthor(String)**
It will look for the author name in the sale authors list and it will return the index of the array when found it or -1 when not found it.