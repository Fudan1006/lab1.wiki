# **Lab1 Document**

## 1. Refactoring
**(1)Duplicated code**
* a. In main:    
After adding the new input format, the code for calculating total price and print description became duplicated. So we extracted this part out of the main method to make it a new method. At the same time, we solved the problem of long main method.

**(2)Cyclomatic complexity**
* a. In main:   
There were too many branches when the code tried to get description of the beverage. So we added 'description' property and 'getDescription' function in the 'Beverage' class.

**(3)Pattern smell**
a. Missing abstract    
The base class 'Beverage' is supposed to be abstract to enable clearer implement of 'cost' method in subclass.

## 2. Review