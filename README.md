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
1. 