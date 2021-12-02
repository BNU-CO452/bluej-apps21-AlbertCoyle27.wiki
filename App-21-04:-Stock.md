# App21-04: Stock Application (with console based UI)
## Java IDEs
This is the first app that has a user interface, and therefore does not need to use the BlueJ Object-Bench which is a unique feature of BlueJ.
Some students might like to switch to a professional Java IDE at this point.  The recommended IDE is IntelliJ, please read the [Java IDE wiki page](https://github.com/BNU-CO452/BlueJ-Apps/wiki/Java-IDEs) and use this [IntelliJ Template Repository](https://github.com/BNU-CO452/IJ-App214-stock/tree/master)

![IJ Image](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/IntelliJ_IDEA2.jpg)

## Description
This is the first BlueJ application that will offer a user interface so that the application can be run by a user without using the BlueJ Object Bench.  It is based on the ProductList which contained a list of products that were being delivered and sold.

This application uses the **StockDemo**, **ProductList** and **Product** classes from App03 and adds a user interface class **StockApp** and a **Program** class which can be used to run the application without having to create any objects first.  The StockDemo is used to provide test data in the form of a list of 10 products.  Please use "Add class from file" in BlueJ to copy those classes from App21-03-products into the App21-04-stock folder and then restart BlueJ if you are using it.

The **InputReader** class is there to assist simple user input in the terminal window sometimes referred to as the console or command window.

![Class Diagram](https://github.com/BNU-CO452/bluej-apps21-AlbertCoyle27/blob/master/app214-stock/App21%2004%20Class%20Layout.PNG)

## Requirements
### "Running" a Java Program 
The application should be a standard Java Application with a **Program** class and a main() method which can be used without creating a Program object.
The main() method in the Program class should create a **StockApp** which can print out a simple heading with the name of the application and the author name (you) and a menu of choices for the user.  It should look something like what is shown below   
~~~java
public class Program
{
    private static StockApp app;
    
    public static void main(String[] args)
    {
        app = new StockApp();
        app.run();
    }
}
~~~
![Program Heading](https://github.com/BNU-CO452-Derek/BlueJ-Apps21/blob/main/app215-stock/menu.jpg) 
  
Most methods accessed by the user should include good, clear messages to the user (System.out.println), and any method should print out messages to the user that cover most of the simple mistakes a user could make.  Marks will be deducted for unclear or incomplete messages to the user.

### Basic Requirements - User Menu

The first feature that is required by the user is to be offered a menu of choices.  The user will enter their choice as a word, and in the first instance the menu can just offer the following choices:-
1. **Add** Product to Product List
2. **Remove** Product by ID
2. **Print** all the products 
3. **Quit** the application

### Main Requirements

Once the basic menu is working then extend the menu to offer the following additional features.  
You may want to use the **StockDemo** class to add more products to the stock to make testing easier.

1. **Remove** find a product by id and remove it from stock list.
2. **Buy** a quantity of product (between 1 and 10)
3. **Sell** a quantity of product (between 1 and 10)
4. **Print** all the products in stock
5. **Search** and print a list of products based on part of the product name
6. **Low Stock** print a list of products whose stock levels are low (between 1 and 5)
8. **Quit** the application     

### Advanced Requirements
1. **Re-Stock** Re-stock all the low stock items up to a set minimum level

## Program Design
### UML: Use Case Diagram
![UML: Use Case Diagram](https://github.com/BNU-CO452/bluej-apps21-AlbertCoyle27/blob/master/app214-stock/Use%20Case%20Diagram%20Wiki%20Image.PNG)

### UML: Class Diagram (10 marks)

#### Visual Paradigm
Visual Paradigm is a full CASE (Computer Aided Software Engineering) tool that can generate code from diagrams and diagrams from code.  Only the Standard Edition and above can create a class diagram from java code.  So you can use that by downloading and installing the 1 month free trial edition or use the Enterprise Edition from BucksAnywhere.   

Please watch this video [How to Create Class and Use Case Diagrams using Visual Paradigm](https://www.youtube.com/watch?v=_eiKjYQ99ZM&feature=youtu.be&ab_channel=DerekPeacock)

*The student must replace this UML diagram with their own class diagram!*

![UML: Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Class%20Diagram1.jpg)   
## Testing

### Black Box Testing (10 marks)

*The student must complete the following black box tests.  The actual product name and id can be changed*

| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Print products | "print" | 10 Products printed | 10 Product entries are printed |Method called from StockDemo Class|
| 02 | Quit App | "quit" | Application ends |Application terminated, confirmation message displayed   |User still required to manually close terminal window. Perhaps this could be rendered part of the "quit" method execution |
| 03 | Add Product | "add", new ID and name | Product added | Product is added from ID integer and name string values  |Method only serves to add one product at a time |
| 04 | Add Product | "add", existing ID | Error Message |  | |
| 05 | Remove Product | "remove", existing ID | Product Removed |Product is removed via user entry of integer ID and string name values |Enacts a single function, will not remove more than one product per execution |
| 06 | Remove Product | "remove", non-existing ID | Error Message |  | |
| 07 | Buy Product | "buy", id = 100, amount = 4 | Stock increased by 4 |  | |
| 08 | Sell Product | "sell", id = 100, amount = 4 | Stock decreased by 4 |  | |
| 09 | Search Products | "search", name = "xxx" | Products that match "xxx" |  | |
| 10 | Low stock Products | "low stock", quantity = 1 | List of low stock products |  | |
| 11 | Re-stock Products | "re-stock", quantity = 1 | List of products re-stocked |  | |

*The student must provide a link to a text file recording (or recordings) of this testing from a terminal window*   

[Tests 1 to 6.txt](https://github.com/BNU-CO452/bluej-apps21-AlbertCoyle27/tree/master/app214-stock/Testing%201%20to%206)   
[Tests 7 to 11.txt]()   

## Evaluation (10  Marks)
*Imagine that Amazon were considering switching to use your java application, name the 5 most important features that you would need to add in order for it to be useable to Amazon*
1. Amazon would desire a more refined and visually accessible user interface, given as their front-facing systems are utilised by thousands of workers with varying levels of understanding of the inner workings of the software employed. The purpose of each function must be clearly communicated and reinforced by sensible visual design.
2. The app would need to be tested for its ability to manage high-volume product sales and purchases, accommodating product movements numbering in the hundreds of thousands, as this is more realistic a scenario for Amazon at any given time than sales under 1000 units. 
3. A database search engine styled function, as is utilised in services such as Google or Amazon itself, would be a necessary addition for this app to be of much use to Amazon. The aforementioned volume of  products routinely handled by Amazon necessitates an expeditious process to be undertaken in their tabulation and stocktaking. Something so "simple" as a broad-netted search engine throwing a number of results based on a string value user input would serve to further expedite this process.
4. Amazon may require a certain level of automation to be implemented into their software. As a company they are afforded a unique fiscal status that prevents their being mired in deliberation over restocks. Products that reliably sell on their end, likely to be perishable and electronic goods, may be routinely automatically restocked at either time intervals or in accordance to the stock of the item falling beneath a set unit value. These rules, as well as the manual-input devoid automated functions would need to be defined within the app by its developer.
5. For this purpose, I would expand the functionality of the app to immediately suspend to sale of any given product, a circumstance which may arise if a product stocked by Amazon is found to be defective, of inefficient quality, or potentially harmful to consumers.