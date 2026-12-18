```python
# 1. E-commerce Discount Calculator

# Scenario: An online store offers discounts based on the purchase amount:

# 10% discount for purchases between $100 and $500

# 20% discount for purchases above $500

# No discount for purchases below $100

# Task: Write a program that takes the purchase amount as input and calculates the discount and final amount to be paid.


price = float(input("enter a price:"))

if(price>=100 and price<=500):
   discount = price*10/100
if(price>=500):
   discount = price*20/100
else:
   discount = 0

final_amount = price-discount

print("purchase amount",price)
print("Discount:",discount)
print("Final amount:",final_amount)
            


```

    enter a price: 350
    

    purchase amount 350.0
    Discount: 0
    Final amount: 350.0
    


```python
traffic light = ("enter a one of the colour:")
if(red):
    print("enter a colour is red",stop)
if(yellow):
    print("enter a colour is yellow",ready to move)
if(green):
    print("enter a colour is green",go)
else:
    print("not colour is invaild color")

    
    
```


      Cell In[15], line 4
        print("enter a colour is yellow",ready to move)
                                         ^
    SyntaxError: invalid syntax. Perhaps you forgot a comma?
    



```python
colour = input("Enter a traffic light colour: ")

if colour == "red":
    print("Red: Stop")

elif colour == "yellow":
    print("Yellow: Get Ready")

elif colour == "green":
    print("Green: Go")

else:
    print("Invalid colour")
```

    Enter a traffic light colour:  red
    

    Red: Stop
    


```python

# 3. Grade Evaluation System

# Scenario: A school uses the following grading system:

# Marks >= 90: Grade A

# Marks >= 75 and < 90: Grade B

# Marks >= 50 and < 75: Grade C

# Marks < 50: Fail


# Task: Write a program that accepts the student's marks and displays their grade.marks = int(input("enter a mark:"))

if marks>=90:
    print("90: A")
elif marks>=75 and marks<=90:
    print("75>90: B")
elif marks>=50 and marks<=75:
    print("50>75:C")
else:
    print("<50:Fail")



```

    enter a mark: 25
    

    <50:Fail
    


```python
num = int(input("enter a number :"))

if(num%2 ==0 ):
    print("add: num")
elif(num%5 == 0):
    print("odd: num")
else:
    print("divisible by 5:")
   
```

    enter a number : 10
    

    add: num
    


```python
# 8. Temperature Alert System

# Scenario: A weather monitoring system alerts based on the temperature:

# Below 0°C: "Freezing weather"

# 0°C to 20°C: "Cold weather"

# 21°C to 30°C: "Warm weather"

# Above 30°C: "Hot weather"
```


```python
temperature = int(input("enter a number:"))
if(temperature<=0):
     print("freezing weather")    
elif(temperature>=0 and temperature <=20):
     print("cold weather")  
elif(temperature>= 21 and temperature<= 30):
     print("warm weather")
else:
     print("hot weather")

   
```

    enter a number: 45
    

    hot weather
    


```python
# 7. Eligibility for Loan Approval

# Scenario: A bank approves loans based on these conditions:

# Age should be between 21 and 60

# Monthly income should be greater than or equal to $5000


# Task: Write a program to check whether a person is eligible for the loan based on their age and monthly income.
```


```python
age =int(input("enter a age:"))
monthly = int(input("enter a monthly income:"))
if(age==21<60):
    print("eligible for loan")
elif(monthly>=5000):
    print("not eligible for loan")
else:
    print("not eligible for loan")

```

    enter a age: 22
    enter a monthly income: 100000
    

    not eligible for loan
    


```python

# 5. Password Strength Checker

# Scenario: Write a program that checks the strength of a password based on these rules:

# Length >= 8 characters: Strong

# Length between 5 and 7 characters: Medium

# Length < 5 characters: Weak

```


```python
password = input("enter a your password:")
length = len("password")
if(length>=8):
    print("Password strength:strong")
elif(length==5 and 7):
    print("Password strength:medium")
else:
    print("Password strength:weak")
```

    enter a your password: 
    

    Password strength:strong
    


```python
# 6. Electricity Bill Calculator

# Scenario: An electricity company charges its customers as follows:

# First 100 units: $0.5 per unit

# Next 100 units (101-200): $0.75 per unit

# Above 200 units: $1 per unit


```


```python
units = float(input("enter a number of units used:"))
if(units>=0 and units<=100):
    bill = units*0.5
elif(units>=101 and units<=200):
    bill = (100*0.5) + ((units-100)*0.75)
elif(units>200):
    bill = (100*0.5) + (100*0.75) + ((units-200)*1)
    
print("the total electricity bill amounts is:",bill)
```

    enter a number of units used: 380
    

    the total electricity bill amounts is: 305.0
    


```python
# 11. Leap Year Checker
# Accept a year. First check whether it is divisible by 4. 
# If yes, check whether it is divisible by 100. 
# If it is, check whether it is divisible by 400. 
# Display whether the year is a leap year.
```


```python

year = int(input("Enter a year: "))

if year % 400 == 0:
     print("Leap Year")
if year % 100 == 0:
     print("Not a Leap Year")
if year % 4 == 0:
      print("Leap Year")      
else:
    print("Not a Leap Year")

```

    Enter a year:  2020
    

    Leap Year
    


```python
#17. College Admission
#Accept marks in Mathematics, Physics, and Chemistry.
#If Mathematics is at least 60, check Physics.
#If Physics is at least 50, check Chemistry.
#If Chemistry is at least 50 and the total is at least 180, display "Eligible";
#otherwise, display "Not Eligible".
```


```python
marks = int(input("enter a marks:"))
total_marks = int(input("enter a total marks:"))
if(marks==60):
    print("enter a Mathemathics marks: mathemathics")
if(marks==50):
    print("enter a Physics marks: physics")
if(marks==50):
    print("enter a Chemistry marks: chemistry")
if(total_marks==180):
    print("enter a eligible")
else:
    print("not eligible for candinate")
    
   
```

    enter a marks: 45
    enter a total marks: 190
    

    not eligible for candinate
    


```python
Mathematics = int(input("etner a Mathematics:"))
Physics = int(input("etner a Physics:"))
Chemistry = int(input("etner a Chemistry:"))
total_marks = int(input("enter a total marks:"))

if(Mathematics>=60 and  Physics<=50):
     print("enter a Mathemathics marks: mathemathics")
if(Physics>=50 and Chemistry<=50):
    print("enter a Physics marks: physics")
if(Chemistry>=50 and total_marks<=180):
    print("enter a eligible")
else:
    print("not eligible for candinate")

```

    etner a Mathematics: 20
    etner a Physics: 50
    etner a Chemistry: 40
    enter a total marks: 180
    

    enter a Physics marks: physics
    not eligible for candinate
    


```python
Mathematics = int(input("Enter Mathematics marks: "))
Physics = int(input("Enter Physics marks: "))
Chemistry = int(input("Enter Chemistry marks: "))

total_marks = Mathematics + Physics + Chemistry

if (Mathematics >= 60 and Physics >= 50 and Chemistry >= 50 and total_marks >= 180):
    print("Eligible")
else:
    print("Not Eligible")
```

    Enter Mathematics marks:  90
    Enter Physics marks:  90
    Enter Chemistry marks:  90
    

    Eligible
    


```python
# 14. Password Strength Checker
# Accept a password.
# If its length is at least 8 characters,
# check whether it contains a digit. 
# If it does,check whether it contains an uppercase letter. 
# Classify it as strong or moderate based on these conditions. 
# Otherwise, classify it as weak.
```


```python
password = input("Enter your password: ")

if len(password) >= 8:
    if any(char.isdigit() for char in password):
        if any(char.isupper() for char in password):
            print("Strong Password")
        else:
            print("Moderate Password")
    else:
        print("Weak Password")
else:
    print("Weak Password")
```

    Enter your password:  Archana@30
    

    Strong Password
    


```python
# 13. Employee Bonus Calculator
# Accept years of experience and performance rating.
# If experience is at least 5 years, check the rating.
# Give a 20% bonus for an excellent rating and 10% for a good rating.
# If experience is below 5 years, give a 5% bonus only for an excellent rating.
```


```python
experience = int(input("Enter years of experience: "))
rating = input("Enter performance rating: ")

if experience >= 5:
    if rating == "excellent":
        print("Bonus: 20%")
    elif rating == "good":
        print("Bonus: 10%")
    else:
        print("No Bonus")

else:
    if rating == "excellent":
        print("Bonus: 5%")
    else:
        print("No Bonus")
```

    Enter years of experience:  50
    Enter performance rating:  5
    

    No Bonus
    


```python
# 18. Online Food Delivery
# Accept order amount, distance, and whether the customer has a membership. 
# If the order amount is at least ₹500, check whether the distance is within 5 km. 
# Apply free delivery if within 5 km; otherwise, charge ₹40. 
# If the order is below ₹500, check membership status and calculate delivery charges accordingly.
```


```python
19. Insurance Premium Category
Accept age, smoking status, and annual income.
If the applicant is under 30, check smoking status to determine the risk category.
If age is 30 or above, check income and smoking status to classify the applicant as low, medium, or high risk.
Define your own clear rules for each category.

```


```python
age= int(input("enter a your age:"))
smoking_status=input("enter a your status:")
annual_income=int(input("enter a your annual income"))

if(smoking_status <30):
    print("smoking status:risk category")
if age >30==annual_income and smoking_status:
    print("applicant:low,medium,high risk")
else:
    print("your own for each category")

          
    
```

    enter a your age: 19
    enter a your status: risk
    enter a your annual income 25000
    


    ---------------------------------------------------------------------------

    TypeError                                 Traceback (most recent call last)

    Cell In[23], line 5
          1 age= int(input("enter a your age:"))
          2 smoking_status=input("enter a your status:")
          3 annual_income=int(input("enter a your annual income"))
          4 
    ----> 5 if(smoking_status <30):
          6     print("smoking status:risk category")
          7 if age >30==annual_income and smoking_status:
          8     print("applicant:low,medium,high risk")
    

    TypeError: '<' not supported between instances of 'str' and 'int'



```python

age = int(input("Enter your age: "))
smoking_status = input("Are you a smoker? (yes/no): ").lower()
annual_income = int(input("Enter your annual income: "))

if age < 30:
    if smoking_status == "yes":
        print("Medium Risk")
    else:
        print("Low Risk")

else:
    if annual_income < 300000 and smoking_status == "yes":
        print("High Risk")
    elif smoking_status == "yes" or annual_income < 500000:
        print("Medium Risk")
    else:
        print("Low Risk")

```


```python
20. Mini Banking System
Accept account type, account balance, and transaction type (deposit or withdrawal). 
If the account type is savings, check the transaction type.
For withdrawals, check minimum balance requirements; for deposits, validate the deposit amount. 
If the account type is current, apply a different minimum balance rule.
```


```python
15. Hospital Consultation Priority
Accept a patient's temperature and oxygen saturation. 
If oxygen saturation is below 90%, classify as high priority. 
Otherwise, check whether the temperature is at least 39°C. If so, classify as urgent; otherwise, classify as normal priority. 
(Simplified programming exercise, not a medical triage tool.)

```


```python
temperature = int(input("enter a temperature:"))
oxygen_saturation = int(input("enter a oxygen saturation:"))
                        
if(oxygen_saturation <= 90):
   print("90:high priority")
if(temperature >=39):
   print("39:normal priority")
else:
   print("classify as urgent; otherwise")
    
```

    enter a temperature: 0
    enter a oxygen saturation: 60
    

    90:high priority
    classify as urgent; otherwise
    


```python
16. Income Tax Slab Calculator
Accept annual taxable income. 
If income is up to ₹3 lakh, tax is 0%. Otherwise, 
check whether it is up to ₹7 lakh and apply a 5% rate to income above ₹3 lakh.
For income above ₹7 lakh, apply progressive slabs of 0%, 5%, and 10% to the respective portions. 
Calculate the total tax.
```


```python

12. Triangle Classification
Accept three side lengths.
First check whether they can form a valid triangle. 
If valid, check whether all three sides are equal, exactly two sides are equal, or all sides are different.

```


```python
a = int(input("enter a side:"))
b = int(input("enter a side:"))
c = int(input("enter a side:"))

if a>0 and b>0 and c>0:
    print("valid triangle")
if a==b and b==c:
    print("they are all equal")
elif a==b or b==c or a==c:
    print("two side are equal")
else:
    print("all side are different")
```

    enter a side: 9
    enter a side: 9
    enter a side: 8
    

    valid triangle
    two side are equal
    


```python

```
