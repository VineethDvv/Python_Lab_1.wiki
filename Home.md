# Python Lab 1 Report

## Team 12 
## Vineeth Dudipalli 11
## Abhilash Pandit  25
## Venkata Sai Teja Yerranagula  45

1.   Write a program that computes the net amount of a bank account based a transaction log from console input. The transaction log format is shown as following:

### **Objective** : The objective of the first question is to give end user different options like deposit, withdraw and calculate the total balance present by calculating the deposits and withdraw transactions.

**Approach** : This is done by using the loop with if else ladder in python, using the loop the user can select the withdraw and deposit the money multiple times. The user can select any one of the given options(deposit, withdraw, show balance) by pressing the required key using the if else ladder conditions. 

**Parameters** :  One single parameter is passed to the user which will select the required option(deposit, withdraw, show balance) for the end user.

**Conclusions** : Therefore we can complete above tasks by using the concepts like loops and if else conditions efficiently.


Code-

![](https://github.com/VineethDvv/Python_Lab_1/blob/master/Lab%201/Screen%20Shots/task_1%20Code.PNG)

output sample 1-

![](https://github.com/VineethDvv/Python_Lab_1/blob/master/Lab%201/Screen%20Shots/task_1%20output_1.PNG)

output sample 2-

![](https://github.com/VineethDvv/Python_Lab_1/blob/master/Lab%201/Screen%20Shots/task_1%20output_2.PNG)

2. Suppose you have a list of tuples as follows:

**Objective**: We are given a list of tuples which have to converted to the dictionary which have a key value pairs.

**Approach**: We can solve this by taking the name in the tuple as a key, subject and marks as a parameter. Dictionary type have a predefined function called ‘setdefault()’ which  will set to dictionary to default value if the key is not present, which this we will send the first parameter as name(key) and second parameter as a empty list and append the subject and marks to it.

**Parameters** : we have different types of parameters in this problem, mainly we focus on the key value parameters where key is the name and value is the tuple of subject and marks.

**Conclusion** : Therefore we complete this task by selecting the tuple values as key and value pairs and assigning them to the dictionary.


[( ‘John’, (‘Physics’, 80)) , (‘ Daniel’, (‘Science’, 90)), (‘John’, (‘Science’, 95)), (‘Mark’,(‘Maths’, 100)), (‘Daniel’, (’History’, 75)), (‘Mark’, (‘Social’, 95))]

Create a dictionary with keys as names and values as list of (subjects, marks) in sorted order.

{John : [(‘Physics’, 80), (‘Science’, 95)]Daniel : [ (’History’, 75), (‘Science’, 90)]Mark : [ (‘Maths’, 100), (‘Social’, 95)]}

Code-

![](https://github.com/VineethDvv/Python_Lab_1/blob/master/Lab%201/Screen%20Shots/task_2%20Code.PNG)

output 

![](https://github.com/VineethDvv/Python_Lab_1/blob/master/Lab%201/Screen%20Shots/task_2%20Output.PNG)

3. Consider the following scenario. You have a list of students who are attending class "Python" and another list of students who are attending class "Web Application".Find the list of students who are attending both the classes.Also find the list of students who are not common in both the classes. Print the both lists. Consider accepting the input from the console for list of students that belong to class “Python” and class “Web Application”.

**Objective**: In this scenario we are asked to find the common elements in the two lists and the elements which are not in common with the two  lists.

**Approach**: Common and not common automatically strike the words union and intersection which are basically functions of the sets, so we have to first convert list into set using set(list) function which returns set and call the functions with one set and pass the other set as parameter we get required output.

**Parameters**:  We pass the list as a parameter to set() which returns the set and then we pass the set to the function union() and intersection() to get the required output.

**Conclusion**:  Therefore we get the required output with simple shown approach.  


code 

![](https://github.com/VineethDvv/Python_Lab_1/blob/master/Lab%201/Screen%20Shots/task_3%20code_1.PNG)

![](https://github.com/VineethDvv/Python_Lab_1/blob/master/Lab%201/Screen%20Shots/task_3%20code_2.PNG)

output sample-1

![](https://github.com/VineethDvv/Python_Lab_1/blob/master/Lab%201/Screen%20Shots/task_3%20output_1.PNG)

output sample-2

![](https://github.com/VineethDvv/Python_Lab_1/blob/master/Lab%201/Screen%20Shots/task_3%20output_2.PNG)

4. Given a string, find the longest substring without repeating characters along with the length.

**Objective**: We have to find the largest substring without repeating characters  and the length of the substring found.

**Approach**: We keep an array indicating the position at which a certain character occurred last. For our convenience we take it as all characters  occurred at position -1. We iterate on the string keeping a window, if a character is repeated in that window and cut off the prefix that ends with the first occurrence of this character. 

**Parameters**: We used different parameters which include longest_length that gives the length of the substring, longest_length which is starting point of the string and we also use some intermediate parameters like starting_position and current_length

**Conclusion**: Therefore we the above approach we find the largest substring with the best time and space complexity


code

![](https://github.com/VineethDvv/Python_Lab_1/blob/master/Lab%201/Screen%20Shots/task_4%20code_1.PNG)

![](https://github.com/VineethDvv/Python_Lab_1/blob/master/Lab%201/Screen%20Shots/task_4%20code_2.PNG)

output sample-1

![](https://github.com/VineethDvv/Python_Lab_1/blob/master/Lab%201/Screen%20Shots/task_4%20output_1.PNG)

output sample-2

![](https://github.com/VineethDvv/Python_Lab_1/blob/master/Lab%201/Screen%20Shots/task_4%20ouput_2.PNG)

5. Write a python program to create any one of the following management systems. 

**Objective**: We have a objective to create a airline reservation system by creating the different classes like flight, person, employee, passenger. We are told to have init constructor for all classes, code should have inheritance at least once, one super call, use of self, use of multiple inheritance and private variable 

**Approach**: We create a class called Person as base class or parent class which we will use further for inheritance, in this class we create a semi private or protected which is accessed by two ways as shown in the code. We create flight class, for which we define constructor. We create Employee class in which we implement inheritance by passing person as a base class so now all the properties are inherited to child class. We also implement multi Inheritance in passenger class in which we also define a private variable.

**Parameters**: We used different variables to explain which are class variables, private variables and protected variables.

**Conclusion**: Therefore we explain clearly about all objectives using the airline reservation system, in order to be more clear go through the comments in the below code.



 * 1. Airline Booking Reservation System (e.g. classes Flight, Person, Employee, Passenger etc.)

*  2. Library Management System(eg: Student, Book, Faculty, Department etc.)Prerequisites: 

a. Your code should have at least
five classes

b. Your code should have _init_ constructor in all the classes

c. Your code should show inheritance at least once

d. Your code should have one super calle. Use of self is required

f. Use at least one private data member in your code

g. Use multiple Inheritance at least once

h. Create instances of all classes and show the relationship between them


code-

![](https://github.com/VineethDvv/Python_Lab_1/blob/master/Lab%201/Screen%20Shots/task_5%20code_1.PNG)

![](https://github.com/VineethDvv/Python_Lab_1/blob/master/Lab%201/Screen%20Shots/task_5%20code_2.PNG)

![](https://github.com/VineethDvv/Python_Lab_1/blob/master/Lab%201/Screen%20Shots/task_5%20code_3.PNG)

![](https://github.com/VineethDvv/Python_Lab_1/blob/master/Lab%201/Screen%20Shots/task_5%20code_4.PNG)

output-

![](https://github.com/VineethDvv/Python_Lab_1/blob/master/Lab%201/Screen%20Shots/task_5%20output.PNG)

6. Program a code which download a webpage contains a table using Request library, then parse the page using Beautiful soup library. You should save the information about the states and their capitals in a file. 

**Objective**: Write a code which download a webpage contains a table using Request library, then parse the page using Beautiful soup library. should save the information about the states and their capitals in a file. 
 
**Approach**: Download the page using the request library get function and parsing the page using soup library we get the instance returned, now we open the file in which we have to write the states and capitals. If we have a look the webpage which contains the table we can see name of the class of the table, but there may be multiple tables with same class name, but we can see it is the first table in the page by taking the first table of table array we get the table.

**Parameters**: We use the table instance and beautifulsoup instance.

**Conclusion**: Therefore we retrieve the state and capital by observing the columns in table and tags.


Sample input:https://en.wikipedia.org/wiki/List_of_states_and_territories_of_the_United_StatesSample 

output:Save the table in this link into a file

code-

![](https://github.com/VineethDvv/Python_Lab_1/blob/master/Lab%201/Screen%20Shots/task_6%20code.PNG)

input page-

![](https://github.com/VineethDvv/Python_Lab_1/blob/master/Lab%201/Screen%20Shots/task_6%20input%20page.PNG)

output-

![](https://github.com/VineethDvv/Python_Lab_1/blob/master/Lab%201/Screen%20Shots/task_6%20output%20file_1.PNG)

![](https://github.com/VineethDvv/Python_Lab_1/blob/master/Lab%201/Screen%20Shots/task_6%20output%20file_2.PNG)