BookShop class in prBookShop stores some books in one array. It also remembers how many books are stored in the book shop. In addition, the class has a constant value telling the size of the array by default.

* **public BookShop()**
it will create an empty book shop (no books) where the size (capacity) of the array is the value by default .

* **public BookShop(int)**
it will create an empty book shop (no books) where the size (capacity) of the array is given parameter.

* **public void addBook(String a, String t, double p)**
it will create a new book using given parameters. Then it will look for the book in the book shop (searching by author and title). If you find it, it will be replaced by the new one. Else, you will add the new book to the book shop. When the array is full, you have to duplicate the size of the array before adding the new book and you also have to update the number of books in the book shop when needed. It will invoke to addBook(Book)

* **public void deleteBook(String a, String t)**
it will delete the book in the book shop (searching by author and title). If you don´t find it, nothing will be done. You also have to update the number of books in the book shop when deleting a book. It will invoke to seekBook(String, String) and deleteBook(int)

* **public double getBasePrice(String a, String t)**
it will return the base price of book in the book shop (searching by author and title). If you don´t find it, it will return 0.
It will invoke to seekBook(String, String)

* **public double amountDue(String a, String t)**
it will return the amount due to pay for a book in the book shop (searching by author and title). If you don´t find it, it will return 0. It will invoke to seekBook(String, String)

* **private void addBook(Book)**
Private method that will look for a book in the array (searching by author and title). If you find it, it will be replaced by the new one. Else, new book will be added to the array. When the array is full, you have to duplicate the size of the array before adding the new book and you also have to update the number of books in the book shop when needed.

* **private void deleteBook(int)**
it will delete the book which is in the index given by the parameter. In order to do that, book stored in that index will be replaced by the last book, last book index will be null and the number of books will be decremented.

* **private int seekBook(String, String)**
it will return the index where a book is in the array (searching by author and title). If you don´t find it, it will return -1.
Note that searching process is not case sensitive.