# App05: Product Stock Application (with console based UI)
*Students need to take a copy of this wiki page for their documentation, See [Wiki Documentation](https://github.com/BNU-CO452/BlueJ-Apps/wiki/CO452-Wiki-Documentation) which has a link to a video demonstration*
## Description
This is the first BlueJ application that will offer a user interface so that the application can be run by a user without using the BlueJ Object Bench.  It is based on the Stock Manager which contained a list of products that were being stocked and sold.

This application uses the **StockManager** and **Product** classes from App04 and adds a user interface class **StockApp** and a **Program** class which can be used to run the application without having to create any objects first.

The **InputReader** class is there to assist simple user input in the terminal window sometimes referred to as the console or command window.

![Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/appo5-classes.jpg)

## Requirements
### Feature Stage 1 - User Output   
The application should be a standard Java Application with a **Program** class and a main() method which can be used without creating a Program object.
The main() method in the Program class should create a **StockApp** which can print out a simple heading with the name of the application and the author name (you).  It should look something like what is shown below   

![Program Heading](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/ProgramHeading.jpg)   
Most methods accesses by the user should include good, clear messages to the user (System.out.println), and any method should print out messages to the user that cover most of the simple mistakes a user could make.  Marks will be deducted for unclear or incomplete messages to the user.
### Features Stage 2 - User Menu
The first feature that is required by the user is to be offered a menu of choices.  The user will enter their choice as a word, and in the first instance the menu can just offer the following choices:-
1. **Add** a new Product to stock list
2. **Print** all the products in stock
3. **Quit** the application
### Features Stage 3 - Additional Features
Once the basic menu is working then extend the menu to offer the following additional features.  You may want to use the **StockDemo** class to add more products to the stock to make testing easier.
1. **Remove** a product from stock list
2. **Deliver** a quantity of product (between 1 and 100)
3. **Sell** a quantity of product (between 1 and 100)
4. **Print** all the products in stock
5. **Search** and print a list of products based on part of the product name
6. **Low Stock** print a list of products whose stock levels are low (between 1 and 5)
7. **Re-Stock** Re-stock all the low stock items up to a set minimum level (between 1 and 10)
8. **Quit** the application     

## Program Design
### UML: Use Case Diagram
![UML: Use Case Diagram](https://github.com/JamieChopra/BlueJ-PartA/blob/master/app05-stock/UML%20Case%20Diagram.png)

### UML: Class Diagram (10 marks)

![UML: Class Diagram](https://github.com/JamieChopra/BlueJ-PartA/blob/master/app05-stock/UML%20Diagram.png)   
## Testing

### Black Box Testing (10 marks)
*The student must complete the following black box tests.  The actual product name and id can be changed*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Add Product | id = 111,<br/> Name = "Samsung Galaxy S10" | Product added | Product Added | |
| 02 | Add Product | id = 112,<br/> Name = "Samsung Galaxy S20" | Product added | Product added | |
| 03 | Add Product | id = 113,<br/> Name = "Apple iPhone 11" | Product added | Product added | |
| 04 | Add Product | id = 114,<br/> Name = "Apple iPhone 12" | Product added | Product added | |
| 05 | Add Product | id = 115,<br/> Name = "Motorola G9 Plus" | Product added | Product added | |
| 06 | Add Product<br/>(duplicate ID) | id = 103,<br/> name = "New Product" | Error Message | Error Message |  |
| 07 | Add Product<br/>(blank name) | id = 116,<br/> name = "" | Error Message | Error Message | |
| 08 | Remove Product | id = 113| Product removed | Product removed | |
| 09 | Remove Product<br/>(invalid ID) | id = 203| Error Message | Error Message | |
| 10 | Print All Products | Print Chosen | 4 products listed | All products listed | |
| 11 | Deliver Product | id = 112,<br/> amount = 8 | quantity = 8 | quantity = 8 | |
| 12 | Deliver Product<br/>(-ve amount) | id = 112,<br/>amount = -4 | Error Message | Error Message | |
| 13 | Sell Product | id = 112,<br/> amount = 2 | quantity = 6 | quantity = 6 | |   
| 14 | Sell Product<br/>(> stock) | id = 112,<br/> amount = 10 | quantity = 0 | quantity = 0 | |   
| 15 | Sell Product<br/>(-ve quantity) | id = 112,<br/> quantity = -2 | Error Message | Error Message | |   
| 16 | Search Product | name = "Samsung" | 2 Products Listed | 2 Products Listed | |
| 17 | Low Stock | amount = 2 | 3 Products Listed | All products with low stock listed | |

## Testing
https://github.com/JamieChopra/BlueJ-PartA/blob/master/app05-stock/Testing%201%20to%207.txt

## Evaluation (10  Marks)
*Imagine that Amazon were considering switching to use your java application, name the 5 most important features that you would need to add in order for it to be useable to Amazon*
* Feature 1:
Creating a price variable that is set to a product / added to a product when created, this is required when buying a product as a user must be presented
with the value of each product.
* Feature 2:
Methods for creating and storing a user accounts (could implement using a list), also creating a balance variable in which they can deposit money into their balance in order to buy products.
* Feature 3:
Method for checking whether a user has a valid amount of money to purchase the products they wish to purchase, this could be implemented by an if statement checking if their balance > product and if so balance = balance - product and the purchase is successful, and else it would produce a message to the user stating they do not have sufficient funds.
* Feature 4:
A basket which is an ArrayList that stores the items a user wishes to purchase and calculates the total value of the price of the products they are wishing to buy.
* Feature 5:
A method for storing a users shipping address to their account, this would give the ability for Amazon to gain the information needed to deliver the products purchased in their baskets to their address.