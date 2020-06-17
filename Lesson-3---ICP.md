**__Program 1: __**
**__Create a class Employee and then do the following__**

•	Create a data member to count the number of Employees
•	Create a constructor to initialize name, family, salary, department
•	Create a function to average salary
•	Create a Fulltime Employee class and it should inherit the properties of Employee class
•	Create the instances of Fulltime Employee class and Employee class and call their member functions.

**Program Description:**
1) For the program we will create a class named Employee.
2) After defining the class, we will use init method the default constructor to initialize self.
3) Within init constructor various instances and methods are created.
4) Methods for getName, getSalary, getfamily, getdepartment are created.
5) The Employee class is the parent class and it will have a subclass Full time Employeehaving other attributes, it will inherit the following from parent class name, family.
6) The arguments will be passed after defining init constructor consisting of methods and instances.
7) After defining the data attributes, the arguments passed in as self can be printed.
8) For example when we type the command :
c =Employee("Avni",'Chats',400000,'IT')
d=Employee("Rina",'Mehta',55500000,'HR')
e=Employee("Anthony",'Carvalho',60000, 'HR')
9) A functions created to calculate the average salary of the total number of employees.

The output is :  Ania Jones 500000

**Source Code/ program: **
class Employee:
    _numberOfEmployees=0
    _employeeSalaryList=[]

    def __init__(self, name, family, salary, department):
        self._name=name
        self._family=family
        self._salary=salary
        self._department=department
        Employee._employeeSalaryList.append(salary)
        Employee._numberOfEmployees+=1


    def getName(self):
        return self._name
    def getFamily(self):
        return self._family
    def getSalary(self):
        return self._salary
    def getDepartment(self):
        return self._department

    def average_Salary(self):
        return sum(Employee._employeeSalaryList)/Employee._numberOfEmployees
class FullTimeEmployee(Employee):
    def __init__(self,name, family, salary, department,hours):
        super.__init__(name, family, salary, department)
        self._hoursPerWeek=hours
    def getHoursPerWeek(self):
        return self._hoursPerWeek





c =Employee("Avni",'Chats',400000,'IT')
d=Employee("Rina",'Mehta',55500000,'HR')
e=Employee("Anthony",'Carvalho',60000, 'HR')

print(c.average_Salary(),'is average salary')
print(d.getName(), d.getFamily())
print("get number of employees: ", d._numberOfEmployees)






**Output:**

"C:\Users\Devna Chaturvedi\anaconda3\envs\om\python.exe" "C:/Users/Devna Chaturvedi/PycharmProjects/untitled/Lesson 3 - Program 1.py"
18653333.333333332 is average salary
Rina Mehta
get number of employees:  3

Process finished with exit code 0


Process finished with exit code 0

****Program 2: ****

Web scraping
Write a simple program that parse a Wiki page 
mentioned below and follow the instructions:
https://en.wikipedia.org/wiki/Deep_learning
•	Print out the title of the page
•	Find all the links in the page (‘a’ tag)
•	Iterate over each tag(above) then return the link using attribute "href" using get
•	Save all the links in the file

**Program Description:**

In the above program, we need to parse the given wiki page (https://en.wikipedia.org/wiki/Deep_learning) . Get the title printed and write the links into a file.
1. To parse the website we will use Beautiful soup to parse the website and import requests frombs4 library.
2. The beautifulsoup library will help in parsing the above website for title, links etc.
3. We will create a file to write the result consisting of links obtained after parsing the wiki page
4. The bsObj represents the HTML document 
5. The name  property using bsObj.title.name defines the kind of tag we have for example in this case we need to print the title of the wiki page'
print(bsObj.title.string) is used to print the title i.e. "Deep Learning - Wikipedia"
6. After parsing through the website all the links are to be saved into a text file for which we create a text file and write the output into the text file.

**Source Code/ Program**
import requests
from bs4 import BeautifulSoup

html = requests.get("https://en.wikipedia.org/wiki/Deep_learning") #URL for web scraping

bsObj=BeautifulSoup(html.content,"html.parser") #

print(bsObj.title.string)
file = open('links.txt','w')
for link in bsObj.find_all('a'): # search links in html
    formattedLink=(str(link.get('href')) + '\n\n')
    if '/' in formattedLink:
        if '/wiki/' in formattedLink:
            file.write("https://en.wikipedia.org/" + formattedLink) #write the links into a text file
        else:
            file.write(formattedLink)

file.close()

**Output:**

"C:\Users\Devna Chaturvedi\anaconda3\envs\om\python.exe" "C:/Users/Devna Chaturvedi/PycharmProjects/untitled/LESSON 3 PROGRAM 3.py"
Deep learning - Wikipedia

Process finished with exit code 0

**Output In-text File: **

It has been uploaded in the documentation part.

**Program 3: **

Numpy
Using NumPy create random vector of size 20 having only float in the range 1-20. Then reshape the array to 4by 5Then replace the max in each row by 0(axis=1)(you can NOT implement it via for loop)

**Program Description:**
1. To import a random array from numpy it is done as np i.e import numpy as np.
2) A random array is created with a size of 20 elements as specified having float numbers in the range of 1 - 20. 
3) After importing the array the array is to be reshaped in a 2 dimensional format consisting of 4 rows and 5 columns. The array will be reshaped using reshape function into (4,5) format
4) The np.max function helps in printing the highest value in each from a given random array.
5) The print syntax gives the output of maximum values from each row.
6) In the final step where condition is used to replace the maximum value in each row of the random array with 0 by the given syntax and defining the axis  = 1 for the row.


**Source Code/ program**

import numpy as np

randomarray = np.random.rand(20)*20
print(randomarray)

randomarray = randomarray.reshape(4,5)
print (randomarray)

print("After reshape")
print(randomarray)
print('\n')
print('after replacing max values')
print(np.where(randomarray == np.max(randomarray, axis=1).reshape(-1,1), 0, randomarray))

**Output: **

"C:\Users\Devna Chaturvedi\anaconda3\envs\om\python.exe" "C:/Users/Devna Chaturvedi/PycharmProjects/untitled/Lesson 3 program 2.py"
[ 6.6519689  19.14257873 10.07072905  1.34851953  5.2518484   0.98934762
 14.0328373   4.14129412 10.48592374  8.59187308  2.84926592 16.06846981
 17.5254742   3.15921364 19.13799539  3.83479925  9.22711945 13.32599245
 17.55925028  8.30204118]
[[ 6.6519689  19.14257873 10.07072905  1.34851953  5.2518484 ]
 [ 0.98934762 14.0328373   4.14129412 10.48592374  8.59187308]
 [ 2.84926592 16.06846981 17.5254742   3.15921364 19.13799539]
 [ 3.83479925  9.22711945 13.32599245 17.55925028  8.30204118]]
After reshape
[[ 6.6519689  19.14257873 10.07072905  1.34851953  5.2518484 ]
 [ 0.98934762 14.0328373   4.14129412 10.48592374  8.59187308]
 [ 2.84926592 16.06846981 17.5254742   3.15921364 19.13799539]
 [ 3.83479925  9.22711945 13.32599245 17.55925028  8.30204118]]


after replacing max values
[[ 6.6519689   0.         10.07072905  1.34851953  5.2518484 ]
 [ 0.98934762  0.          4.14129412 10.48592374  8.59187308]
 [ 2.84926592 16.06846981 17.5254742   3.15921364  0.        ]
 [ 3.83479925  9.22711945 13.32599245  0.          8.30204118]]

Process finished with exit code 0




