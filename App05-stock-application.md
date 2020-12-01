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
Most methods accesses by the user should include good, clear messages to the user (System.out.println), and any method should print out messages to the use that cover most of the simple mistakes a user could make.  Marks will be deducted for unclear or incomplete messages to the user.
### Features Stage 2 - User Menu
The first feature that is required by the user is to be offered a menu of choices.  The user will enter their choice as a word, and in the first instance the menu can just offer the following choices:-
1. **Add** a new Product to stock list
2. **Print** all the products in stock
3. **Quit** the application
### Features Stage 3 - Additional Features
Once the basic menu is working then extend the menu to offer the following additional features.  You may want to use the **StockDemo** class to add more products to the stock to make testing easier.
1. **Remove** a product from stock list
2. **Deliver** a quantity of product
3. **Sell** a quantity of product
4. **Print** all the products in stock
5. **Search** and print a list of products based on part of the product name
6. **Low Stock** print a list of products whose stock levels are low
7. **Re-Stock** Re-stock all the low stock items up to a set minimum level
8. **Quit** the application
## Program Design
### UML: Use Case Diagram
![UML: Use Case Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/UCD-App05.jpg)

### UML: Class Diagram (10 marks)




Please watch this video [How to Create Class and Use Case Diagrams using Visual Paradigm](https://www.youtube.com/watch?v=_eiKjYQ99ZM&feature=youtu.be&ab_channel=DerekPeacock)

*The student must replace this UML diagram with their own class diagram!*

![UML: Class Diagram](https://github.com/hnisar01/rep01/blob/master/images/app05classes2.jpg)   
## Testing

### Black Box Testing (10 marks)
*The student must complete the following black box tests.  The actual product and id can be changed*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Add Product | id = 111,<br/> Name = "Renault Clio" | Product added | Added new product 111:
renault clio stock level: 0******
 | |
| 02 | Add Product | id = 112,<br/> Name = "Vauxhall Astra" | Product added | Added new product 112:
Vauxhall astra stock level: 0******
 | |
| 03 | Add Product | id = 113,<br/> Name = "Mercedes C63" | Product added | Added new product 113:
Mercedes C63 stock level: 0******
 | |
| 04 | Add Product | id = 114,<br/> Name = "Audi RS3" | Product added |Added new product 114:
Audi RS3 stock level: 0******
 | |
| 05 | Add Product | id = 115,<br/> Name = "BMW M4" | Product added |Added new product 115:
BMW M4 stock level: 0******
 | |
| 06 | Add Product<br/>(duplicate ID) | id = 115,<br/> name = "BMW M4" | Error Message |Added new product 115:
BMW M4 stock level: 0******
 | Error message should be available to show duplicate is being added |
| 07 | Add Product<br/>(blank name) | id = 116,<br/> name = "" | Error Message | Added new product 116:
stock level: 0******
 |Error message should be available to show blank name is being added |
| 08 | Remove Product | id = 113| Product removed |Remove Product103   |Product has been removed from list but add better wording |
| 09 | Remove Product<br/>(invalid ID) | id = 203| Error Message | Product 203 not found | |
| 10 | Print All Products | Print Chosen | 4 products listed |Method does not print products  |Correct the method |
| 11 | Deliver Product | id = 101,<br/> amount = 8 | quantity = 8 |Product Delivered : 101: Nissan GTR 01 stock level 16 amount = 8  | |
| 12 | Deliver Product<br/>(-ve amount) | id = 108,<br/>amount = -4 | Error Message |Attempt to restock Toyota Supra 08 with a non-positive amount; -4
Product Delivered : 108: Toyota Supra 08 stock level 0 amount = -4
|Error message should show deliver amount cannot be negative |
| 13 | Sell Product | id = 108,<br/> amount = 2 | quantity = 18 | 108: Toyota Supra 08 stock level: 20
108: Toyota Supra 08 stock level: 18|Shows that Toyota supra stock level has decreased by 2 |   
| 14 | Sell Product<br/>(> stock) | id = 108,<br/> amount = 10 | quantity = 0 | 108: Toyota Supra 08 stock level: 18
108: Toyota Supra 08 stock level: 0|Sold more than the stock amount and stock went down to 0 |   
| 15 | Sell Product<br/>(-ve quantity) | id = 109,<br/> quantity = -5 | Error Message |109: Ferrari 452 09 stock level: 20
109: Ferrari 452 09 stock level: 20 |No error message has been shown but the product had not been sold either |   
| 16 | Search Product | name = "Samsung" | 1 Product Listed | Nothing shows |Correct method for search for product with part of the name |
| 17 | Low Stock | amount = 2 | 3 Products Listed | Nothing shows |Correct method for lowstock |

*The student must provide a link to a text file recording (or recordings) of this testing from a terminal window*   

[Tests 1 to 7.txt]()   
[Tests 8 to 17.txt]()   

## Evaluation (10  Marks)
Error message for duplicate product
In my App05 if the user adds a product with an ID that has already been used, the app allows the user to add that product into the stock list, however there should be an method that allows an error message to pop up that indicates to the user that this new product being added cannot be added onto the stock list as the ID is already used as the same product is already on the list.

Error message for blank name
When a user adds a product but does not apply a name with the ID it shows up on the list that the ID has been added but there is no name for the product this should not be allowed as without the name there is no product. There should be a method that allows an error message to indicate to the user that the product cannot be added because the product you are trying to add has no name with the ID.

Product removed better wording
In my App05 when the product is removed the method has worked correctly but in my opinion the wording could be better as it just says remove the product, it should clearly indicate to the user that product has been removed from the stock list.

Error message for negative amount cannot be delivered
In my when a negative amount is inputted there is no error message to say that the amount should be positive number and not a negative number,

Correct the methods
Some methods such as lowstock and search for a product have been correctly inputted as  code within the app but for some reason they do not work, so take some time to figure why the code does not execute.

