# **Lab1 Document**

## 1. Refactoring
![UML](https://github.com/Fudan1006/lab1/blob/master/StarBuzzUML.jpg?raw=true)
**(1)Duplicated code**
* a. In Main:    
After adding the new input format, the code for calculating total price and print description became duplicated. So we extracted this part out of the main method to make it a new method. At the same time, we solved the problem of long main method.
* b. In all subclass of 'Beverage':     
All the subclass of 'Beverage' need the same method 'getDecription', even the function body is identical. So we added 'getDescription' in base class 'Beverage'.

**(2)Cyclomatic complexity**
* a. In main:   
There were too many branches when the code tried to get description of the beverage. So we added 'description' property and 'getDescription' function in the 'Beverage' class.

**(3)Pattern smell**
* a. Missing abstract    
The base class 'Beverage' is supposed to be abstract to enable clearer implement of 'cost' method in subclass.
* b. Error in printing description
The origin code didn't return correct description for beverage because calling to 'super(drink)' in class 'BeverageWithIngredient' executed the initialization of 'description' again. Decorator pattern is defined as "attaches additional responsibilities to an object dynamically and provide a flexible alternative to subclassing for extending functionality". So we changed the class 'BeverageWithIngredient' to abstract class 'Ingredient' and implemented 'cost' and 'getDescription' in every subclass of 'Ingredient'.

**(4)Close for modification**
* a. Change in beverage variety     
The code for analyzing order was in the 'Main' class, mixed with the code for printing and calculating. If new beverage are to be added, it will be inconvenient to find out the part for analysis. So we created a new class 'BeverageStore' to encapsulate the part of beverage creating.

## 2. Review
We have experienced teamwork with GitHub and had a try on JUnit and JMock. 