# App04: Product Stock Control
## Description
The applications is used to keep track of the quantity of a set of products that are bought and sold.  
Each product must contain a name, and id and the quantity currently in stock.
## Requirements
The application must simulate the following features
1. **Add** any number of new products to a stock list
2. Accept **delivery** various quantities of existing products
3. **Sell** quantities of products from stock
4. **Rename** a product from the stock list based on ID
5. **Remove** a product from the stock list based on ID
6. **Print** a list of all products and their stock levels   
7. **Print** a list of products based on part of the product name
8. **Print** a list of products whose stock levels are low

The program must use an **ArrayList<Product>** so that there is no limit to how many products can be added to stock.
There must also be a class (StockDemo) whose sole purpose is to demonstrate that the application can meet these requirements.  
For testing purposes at add 10 products, deliver 10 products and sell least 10 products in the stock list.  Make sure that errors messages will be displayed if a user tries to sell more of a product than is in stock or if they try to find a product that does not exists.
## Testing
You must create a StockManager object that can be called stock, or manager.  Then create a StockDemo object called demo and pass it the stock object as shown below
### Passing stock to the demo object
![Passing stock to the demo](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/StockDemo.jpg)
### Printing all the stock
![Printing All Projects](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/StockDemoTests.jpg)
## Design
![Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/App04-classes.jpg)
## UML Design

## Testing
https://github.com/JamieChopra/BlueJ-PartA/blob/master/app04-products/Testing%20App04
## Evaluation
During this task I was successful in adding any amount a new product to a stock list (Requirement 1), I was also successful in Accepting a delivery of various quantities of existing products (Requirement 2), I done this by creating a random number generator in which allowed for a random number between 1-7 to be generated for each item to be ordered and delivered. I also utilised the same concept of a number generator to represent random sales of the products (Requirement 3), both of these methods used a for loop which was a new concept to me in which I learnt. 

I attempted Requirement 4:Rename a product from the stock list based on ID and Requirement 5: Remove a product from the stock list based on ID, however as I have very little previous coding knowledge I wasn't able to complete this task, I have commented out my attempts, therefore in the future when revising / revisiting BlueJ I am able to understand where I went wrong.

I completed Requirement 6: Print a list of all products and their stock levels, and the stock levels were printed along with headers to help the print methods stand out. I was unsuccessful in completing Requirement 7: Print a list of products based on part of the product name, I felt that I had the idea on how to complete this requirement by using a for loop and if statement, however my execution of the idea didn't completely work. Instead of just products containing the letter "P" being printed out, all products were repeatedly printed out and therefore I commented out the attempt for future reference. Finally I was successful in Requirement 8:Print a list of products whose stock levels are low, as presented in the terminal window all stocks with a low amount are printed.

Overall I was successful in this App as I was able to implement new ideas, such as working with ArrayLists and for loops, however as I have had only a little experience of coding and dealing with problems within the code is low I couldn't finish certain requirements.