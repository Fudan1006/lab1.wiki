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
* a.About the process of refactoring:
It is easy to code, but it is such a difficult thing to code well. The "well" here means that we should not only pay attention to the correctness of the final results, but also to the effectiveness of every part of the project. Have a bit inadvertent, the air of the project will filled with the bad code smells: Application-level smells,Class-level smells,Method-level smells ... and that's a terrible thing. Thus we should learn to deal with these code smells with refactoring ideals and tools. Learning more design patterns will help us to master the refactoring skills well, we think.
* b.About the testing:
We have had a try on JUnit and JMock. When we use JUnit, a test for a class is divided into small units, every test unit is responsible to each small unit. That is very convenient. And each test unit will be well-known to us and other testers. And JMock, decouples the test unit from other units. And it is very comfortable to mock a class by just telling it: "You should act as that..."(will(returnValue(xx))) instead of to really implement a class and worries about whether it will act properly.
* c.About the teamwork: 
We have experienced teamwork with GitHub.Based on GitHub, the process of version control becomes more handy and intuitive.Although the way to master the git skills (pull, merge, commit, push...) was a little tortuous, we tried and tried and tried again until we almost mastered it. And we realized the truth again that cooperation is so important. Every modify was based on our discuss in advance. Each performs its own functions and each works on the same project at the same time. So, in conclusion, this lab taught us to refactor, to test codes, to use GitHub, to cooperate and to think.  When we go through this lab one day, we will appreciate it that we had learn so much things from it.