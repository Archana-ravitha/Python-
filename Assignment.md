```python
print("archana")
```

    archana
    
NAME:
AGE:
QUALIFICATION:
COLLEGE:
COURSE:
LANGUAGE:

```python
name = input("enter your name:")
age = input("enter your age:")
qualification = input("enter your qualification:")
college =  input("enter your college:")
course = input("enter your course:")
language = input("enter your language:")
```

    enter your name: archana
    enter your age: 21
    enter your qualification: BBA
    enter your college: BISHOP HEBER COLLEGE
    enter your course: DATA SCIENCE
    enter your language: TAMIL
    


```python
a = 30
b = 60
print(a+b)
```

    90
    


```python

side = float(input("Enter the side of the square: "))

area = side * side

print("Area of the square is:", area)

```

    Enter the side of the square:  4
    

    Area of the square is: 16.0
    


```python
side = float(input("enter the side of the rectangle:"))
area = side * side
print("Area of the square is :",area)
```

    enter the side of the rectangle: 4
    

    Area of the square is : 16.0
    


```python
a = int(input("enter first number:"))
b = int(input("enter second number:"))
c = int(input("enter third number:"))

average = (a + b + c)/3
print("average =",average)
```

    enter first number: 3
    enter second number: 4
    enter third number: 5
    

    average = 4.0
    


```python
read employee name,id,phone number,email,basic salary rhen calculate DA 8.5% of bs,HRA 12% of bs 
with DA,TA 15% of bs, PF 10% of bs and tax 25% of bs.
--------------------EMPLOYEE DETAILS-------------------
EID:
ENAME:
EMAIL:
BASIC SALARY:
DAILY ALLOWENCE:
HOUSE RENT ALLOWANCE:
TRAVEL ALLOWANCE:
PROVIDENT FUND:
TAX:
NET SALARY:
GROSS SALARY:
---------------------THANK YOU--------------------------
```


```python
id = input("enter you employee id:")
name = input("enter you employee name:")
phone =input("enter you phone number:")
email = input("enter you employee email:")
bs = float(input("enter your basic salary:"))
da = bs*0.085
hra = (bs+da)*0.12
ta = bs*0.15
pf = bs*0.1
tax = bs*0.25
nets = bs+da+hra+ta
gros = nets+pf+tax
```

    enter you employee id: 235118203
    enter you employee name: archana
    enter you phone number: 9043863181
    enter you employee email: archanaravithaarchana@gmail.com
    enter your basic salary: 140000
    


```python
print("----------------EMPLOYEE DETAILS----------------")
print(f"EID:{id}\nENAME:{name}\nEmail:{email}\nBASIC SALARY:{bs:.2f}\nDAILY ALLOWENCE:{da:.2f}\nHOUSE RENT ALLOWNECE:{hra:.2f}\nTRAVEL ALLOWENCE:{ta:.2f}")
print(f"PROVIENT FUND:{pf:.2f}\nTAX:{tax:.2f}\nNET SALARY:{bs+da+hra+ta:.2f}\nGROSS SALARY:{gros:.2f}")
print(18*"-","THANK YOU",18*"-")
```

    ----------------EMPLOYEE DETAILS----------------
    EID:235118203
    ENAME:archana
    Email:archanaravithaarchana@gmail.com
    BASIC SALARY:140000.00
    DAILY ALLOWENCE:11900.00
    HOUSE RENT ALLOWNECE:18228.00
    TRAVEL ALLOWENCE:21000.00
    PROVIENT FUND:14000.00
    TAX:35000.00
    NET SALARY:191128.00
    GROSS SALARY:240128.00
    ------------------ THANK YOU ------------------
    


```python

```
