Polymorphism lab - In this lab we have a super class (Product) with 3
subclasses extending it (Book, Electronics and Software). This is a 
further  lesson on using @Override to both change the price based on 
what discount is offered by the respective class and changing the display 
featured to include added variable titles like author or warranty duration.

Questions:

1. What is the difference between the reference type and object type in Product p = new Book(...)?
2. Why does p.getAuthor() fail to compile when p refers to a Book?
3. Why does product.calculatePrice() return different results for different products in the same loop?
4. What is the purpose of @Override and how does it help detect mistakes?
5. Why did ProductService not need to change when Electronics was introduced?

Answers:
1. The reference p is of type object. The object that it is referencing is of type "Book". So the "reference type"
would be Object and the "object type" would be Book.
2. The compiler knows that p is a product, but it does not know that p in this instance in reference to a Book 
object. It can't use p.getAuthor in that case as that is a method in Book and not Product and since it does 
not know that it is a Book it only knows it is a product of some sort it causes a compiler error.
3. With product.calculatePrice the JVM decides on what overridden method to call depending on what object
the variable is pointing to. Book, Software and Electronics all override calculatePrice in their class to 
factor in their specific discounts.
4. When we use override it helps to catch typos in the method name for the parent class that we inherit in 
our child class, it throws us a compile error. If we don't use override then the code would compile fine but
instead of our overridden method for calculate price instead it will just print the calculatePrice method 
from the parent class, and we get no compile error.
5. The productService class only calls methods that already exist in product. Since Electronics extends 
the product class and overrides any methods that need specific changes for Electronics such as adding
discount in calculatePrice and the printing of the warranty months in the toString.

Image for the main class output: ![img.png](img.png).