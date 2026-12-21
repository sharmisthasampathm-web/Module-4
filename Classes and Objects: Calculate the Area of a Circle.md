# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program

Add code here
import math

class cse:
    def mech(self, r):
        return math.pi * r ** 2

radius = float(input("Enter the radius of the circle: "))

circle = cse()
area = circle.mech(radius)

print("Area of the circle:", area)
## Output
<img width="410" height="90" alt="image" src="https://github.com/user-attachments/assets/dfa85dae-b501-48ca-8c69-b100a35b3a11" />

## Result
Hence from the above program we can calculate the radius of the circle with the help of the class and object.
