```python
#Write a Python program to perform addition, subtraction, multiplication and division of two numbers.
a = int(input("enter your first number:"))
b = int(input("enter your second number:"))

addition = a+b
subtraction = a-b
multiplication = a*b
division = a/b

print("Addition:",addition)
print("Subtraction:",subtraction)
print("Multiplication:",multiplication)
print("Division:",division)
```

    enter your first number: 10
    enter your second number: 20
    

    Addition: 30
    Subtraction: -10
    Multiplication: 200
    Division: 0.5
    


```python
#Write a program to find the remainder and quotient of two numbers.
a = int(input("enter your first number:"))
b = int(input("enter your second number:"))

remainder = a%b
quotient  = a//b

print("Remainder:",remainder)
print("Quotient:",quotient)

```

    enter your first number: 20
    enter your second number: 30
    

    Remainder: 20
    Quotient: 0
    


```python
#Write a program to calculate the square and cube of a number.
n = int(input("enter number:"))
square = n**2

print("Square:",square)

```

    enter number: 8
    

    Square: 64
    


```python
n = int(input("enter number :"))
cube = n**3
print("Cube:",cube)
```

    enter number : 9
    

    Cube: 729
    


```python
# Write a program to calculate the average of five subjects.
tamil = int(input("enter your Tamil:"))
english = int(input("enter your English:"))
statitics= int(input("enter your Statitics:"))
business  = int(input("enter your Business:"))
computer = int(input("enter your Computer:"))

total = tamil+english+statitics+business+computer
average = total / 5

print("total:",total)
print("Average:",average)
```

    enter your Tamil: 30
    enter your English: 40
    enter your Statitics: 50
    enter your Business: 60
    enter your Computer: 70
    

    total: 250
    Average: 50.0
    


```python
#Write a program to compare two numbers using all comparison operators
a = 10
b = 20

print(a==b)
print(a!=b)
print(a>b)
print(a<b)
print(a>=b)
print(a<=b)

```

    False
    True
    False
    True
    False
    True
    


```python
#Write a program to demonstrate and, or, and not operators.

a =5
b = 10


print(a>5 and b<10)
print(a>5 or b<10)
print(not(a>5))

```

    False
    False
    True
    


```python
#Write a program to demonstrate +=, -=, *=, and /= assignment operators.
a = 30
b = 50

print(a+=b)
print(a-=b)
print(a*=b)
print(a/=b)

```


      Cell In[51], line 5
        print(a+=b)
               ^
    SyntaxError: invalid syntax
    



```python
#Write a program to check whether a character is present in a string using membership operators.
name = "Archana" 

character = "a"

print(character in name)
print(character not in name)
```

    True
    False
    


```python
#Write a program to calculate simple interest.
p = 1000
r = 2
t = 3

si = (p+r+t)/100

print("simple interest:",si)

```

    simple interest: 10.05
    


```python
#Write a program to calculate the area and perimeter of a rectangle.
length = 10
breadth = 5

area = length * breadth
perimeter = 2 * (length + breadth)

print ("Area of rectangle:",area)
print ("Perimeter of rectangle:",perimeter)
```

    Area of rectangle: 50
    Perimeter of rectangle: 30
    


```python
#Write a program to demonstrate left-shift and right-shift operators.
a = 8
print ("right shift:",a << 2)
print ("left shift:",a >> 2)

```

    right shift: 32
    left shift: 2
    


```python
#Write a program to perform bitwise AND, OR and XOR operations on two numbers.
a = 5
b = 3

print("AND:",a & b)
print("OR:",a|b)
print("XOR:",a^b)
```

    AND: 1
    OR: 7
    XOR: 6
    


```python
#Write a program to demonstrate identity operators.
a =20
b =30
c =40

print(a is b)
print(a is not b)
```

    False
    True
    


```python
#Write a program to swap two numbers using arithmetic operators without a third variable.
a = 10
b = 20 

a = a + b
b = a - b 
a = a - b

print ("After swapping:")
print("a =",a)
print("b =",b)
```

    After swapping:
    a = 20
    b = 10
    


