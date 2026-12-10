# java-labsheet-4
java

# Q1. Student Class
class Student:
    count = 0

    def __init__(self, name, age):
        self.name = name
        self.age = age
        Student.count += 1

    def display(self):
        student_name = self.name
        student_age = self.age
        print("Name:", student_name)
        print("Age:", student_age)
        print("Total Students:", Student.count)

s1 = Student("Rahul", 20)
s2 = Student("Aman", 21)
s1.display()
s2.display()


# Q2. Rectangle Class
class Rectangle:
    shapeName = "Rectangle"

    def __init__(self, length, breadth):
        self.length = length
        self.breadth = breadth

    def area(self):
        l = self.length
        b = self.breadth
        result = l * b
        print("Shape:", Rectangle.shapeName)
        print("Area:", result)

r = Rectangle(10, 5)
r.area()


# Q3. Circle Class
class Circle:
    PI = 3.14

    def __init__(self, radius):
        self.radius = radius

    def calculate(self):
        r = self.radius
        area = Circle.PI * r * r
        circumference = 2 * Circle.PI * r
        print("Area:", area)
        print("Circumference:", circumference)

c = Circle(7)
c.calculate()


# Q4. Employee Class
class Employee:
    companyName = "TCS"

    def __init__(self, empId, salary):
        self.empId = empId
        self.salary = salary

    def display(self):
        employee_id = self.empId
        employee_salary = self.salary
        print("Employee ID:", employee_id)
        print("Salary:", employee_salary)
        print("Company:", Employee.companyName)

e = Employee(101, 30000)
e.display()


# Q5. Book Class
class Book:
    publisher = "ABC Publications"

    def __init__(self, title, author, price):
        self.title = title
        self.author = author
        self.price = price

    def display(self):
        book_title = self.title
        book_author = self.author
        book_price = self.price
        print("Title:", book_title)
        print("Author:", book_author)
        print("Price:", book_price)
        print("Publisher:", Book.publisher)

b = Book("Python", "Guido", 500)
b.display()


# Q6. Car Class
class Car:
    wheels = 4

    def __init__(self, brand, mileage):
        self.brand = brand
        self.mileage = mileage

    def display(self):
        car_brand = self.brand
        car_mileage = self.mileage
        print("Brand:", car_brand)
        print("Mileage:", car_mileage)
        print("Wheels:", Car.wheels)

c = Car("Toyota", 20)
c.display()


# Q7. BankAccount Class
class BankAccount:
    bankName = "SBI"

    def __init__(self, accountNumber, balance):
        self.accountNumber = accountNumber
        self.balance = balance

    def deposit(self, amount):
        deposit_amount = amount
        new_balance = self.balance + deposit_amount
        self.balance = new_balance
        print("Deposited:", deposit_amount)
        print("New Balance:", new_balance)

a = BankAccount(12345, 5000)
a.deposit(2000)


# Q8. Pen Class
class Pen:
    manufacturer = "Cello"

    def __init__(self, color, type):
        self.color = color
        self.type = type

    def display(self):
        pen_color = self.color
        pen_type = self.type
        print("Color:", pen_color)
        print("Type:", pen_type)
        print("Manufacturer:", Pen.manufacturer)

p = Pen("Blue", "Ball Pen")
p.display()


# Q9. Laptop Class
class Laptop:
    os = "Windows"

    def __init__(self, brand, RAM):
        self.brand = brand
        self.RAM = RAM

    def display(self):
        laptop_brand = self.brand
        laptop_ram = self.RAM
        print("Brand:", laptop_brand)
        print("RAM:", laptop_ram, "GB")
        print("Operating System:", Laptop.os)

l = Laptop("HP", 8)
l.display()


# Q10. Movie Class
class Movie:
    industry = "Bollywood"

    def __init__(self, name, genre, rating):
        self.name = name
        self.genre = genre
        self.rating = rating

    def display(self):
        movie_name = self.name
        movie_genre = self.genre
        movie_rating = self.rating
        print("Movie:", movie_name)
        print("Genre:", movie_genre)
        print("Rating:", movie_rating)
        print("Industry:", Movie.industry)

m = Movie("3 Idiots", "Comedy", 9)
m.display()


# Q11. Calculator Class
class Calculator:
    operationsCount = 0

    def add(self, a, b):
        result = a + b
        Calculator.operationsCount += 1
        print("Addition:", result)

    def subtract(self, a, b):
        result = a - b
        Calculator.operationsCount += 1
        print("Subtraction:", result)

    def multiply(self, a, b):
        result = a * b
        Calculator.operationsCount += 1
        print("Multiplication:", result)

    def divide(self, a, b):
        if b != 0:
            result = a / b
            Calculator.operationsCount += 1
            print("Division:", result)
        else:
            print("Cannot divide by zero")

    def displayCount(self):
        total = Calculator.operationsCount
        print("Total Operations:", total)

c = Calculator()
c.add(10, 5)
c.subtract(10, 5)
c.multiply(10, 5)
c.divide(10, 5)
c.displayCount()


# Q12. StudentMarks Class
class StudentMarks:
    universityName = "XYZ University"

    def __init__(self, marks1, marks2, marks3):
        self.marks1 = marks1
        self.marks2 = marks2
        self.marks3 = marks3

    def average(self):
        total = self.marks1 + self.marks2 + self.marks3
        avg = total / 3
        print("University:", StudentMarks.universityName)
        print("Total Marks:", total)
        print("Average:", avg)

s = StudentMarks(80, 90, 85)
s.average()


# Q13. Temperature Class
class Temperature:
    scale = "Celsius"

    def __init__(self, celsius):
        self.celsius = celsius

    def convert(self):
        c = self.celsius
        fahrenheit = (c * 9/5) + 32
        kelvin = c + 273.15
        print("Scale:", Temperature.scale)
        print("Fahrenheit:", fahrenheit)
        print("Kelvin:", kelvin)

t = Temperature(25)
t.convert()


# Q14. Person Class
class Person:
    country = "India"

    def __init__(self, name, age):
        self.name = name
        self.age = age

    def checkVoting(self):
        person_name = self.name
        person_age = self.age
        print("Name:", person_name)
        print("Country:", Person.country)

        if person_age >= 18:
            print("Eligible for voting")
        else:
            print("Not eligible for voting")

p = Person("Rahul", 20)
p.checkVoting()


# Q15. SimpleInterest Class
class SimpleInterest:
    bank = "SBI"

    def __init__(self, principal, rate, time):
        self.principal = principal
        self.rate = rate
        self.time = time

    def calculate(self):
        p = self.principal
        r = self.rate
        t = self.time
        interest = (p * r * t) / 100
        print("Bank:", SimpleInterest.bank)
        print("Simple Interest:", interest)

s = SimpleInterest(10000, 5, 2)
s.calculate()


# Q16. Triangle Class
class Triangle:
    type = "Scalene/Isosceles/Equilateral"

    def __init__(self, a, b, c):
        self.a = a
        self.b = b
        self.c = c

    def check(self):
        x = self.a
        y = self.b
        z = self.c

        if x <= 0 or y <= 0 or z <= 0:
            print("Invalid Triangle")
        elif x + y > z and y + z > x and x + z > y:
            if x == y == z:
                print("Equilateral Triangle")
            elif x == y or y == z or x == z:
                print("Isosceles Triangle")
            else:
                print("Scalene Triangle")
        else:
            print("Invalid Triangle")

t = Triangle(5, 5, 5)
t.check()


# Q17. StudentGrade Class
class StudentGrade:
    passingMarks = 40

    def __init__(self, name, marks):
        self.name = name
        self.marks = marks

    def calculateGrade(self):
        student_name = self.name
        student_marks = self.marks
        print("Name:", student_name)
        print("Marks:", student_marks)

        if student_marks >= 90:
            grade = "A"
        elif student_marks >= 75:
            grade = "B"
        elif student_marks >= 60:
            grade = "C"
        elif student_marks >= StudentGrade.passingMarks:
            grade = "D"
        else:
            grade = "Fail"

        print("Grade:", grade)

s = StudentGrade("Aman", 85)
s.calculateGrade()


# Q18. ElectricBill Class
class ElectricBill:
    fixedCharge = 100

    def __init__(self, units):
        self.units = units

    def calculateBill(self):
        units = self.units

        if units <= 100:
            amount = units * 5
        elif units <= 200:
            amount = (100 * 5) + ((units - 100) * 7)
        else:
            amount = (100 * 5) + (100 * 7) + ((units - 200) * 10)

        total_bill = amount + ElectricBill.fixedCharge
        print("Units:", units)
        print("Total Bill:", total_bill)

e = ElectricBill(250)
e.calculateBill()


# Q19. Product Class
class Product:
    discountRate = 10

    def __init__(self, id, name, price):
        self.id = id
        self.name = name
        self.price = price

    def calculatePrice(self):
        product_id = self.id
        product_name = self.name
        product_price = self.price
        discount = product_price * Product.discountRate / 100
        final_price = product_price - discount

        print("ID:", product_id)
        print("Name:", product_name)
        print("Original Price:", product_price)
        print("Discount:", discount)
        print("Final Price:", final_price)

p = Product(101, "Laptop", 50000)
p.calculatePrice()


# Q20. BankAccount Class
class BankAccount:
    bankCode = "SBI001"

    def __init__(self, balance):
        self.balance = balance

    def withdraw(self, amount):
        withdrawal = amount
        current_balance = self.balance

        if withdrawal <= 0:
            print("Invalid withdrawal amount")
        elif withdrawal <= current_balance:
            remaining = current_balance - withdrawal
            self.balance = remaining
            print("Withdrawal Successful")
            print("Remaining Balance:", remaining)
        else:
            print("Insufficient Balance")

b = BankAccount(10000)
b.withdraw(3000)


# Q21. Palindrome Class
class Palindrome:
    countChecks = 0

    def check(self, num):
        original = num
        reverse = 0
        Palindrome.countChecks += 1

        while num > 0:
            digit = num % 10
            reverse = reverse * 10 + digit
            num = num // 10

        if original == reverse:
            print("Palindrome Number")
        else:
            print("Not Palindrome")

        print("Total Checks:", Palindrome.countChecks)

p = Palindrome()
p.check(121)
p.check(123)


# Q22. Armstrong Class
class Armstrong:
    totalChecks = 0

    def check(self, num):
        original = num
        temp = num
        digits = len(str(num))
        total = 0
        Armstrong.totalChecks += 1

        while temp > 0:
            digit = temp % 10
            total = total + digit ** digits
            temp = temp // 10

        if total == original:
            print("Armstrong Number")
        else:
            print("Not Armstrong")

        print("Total Checks:", Armstrong.totalChecks)

a = Armstrong()
a.check(153)
a.check(123)


# Q23. PrimeChecker Class
class PrimeChecker:
    totalPrimeChecks = 0

    def check(self, num):
        PrimeChecker.totalPrimeChecks += 1
        is_prime = True

        if num <= 1:
            is_prime = False
        else:
            for i in range(2, int(num ** 0.5) + 1):
                if num % i == 0:
                    is_prime = False
                    break

        if is_prime:
            print("Prime Number")
        else:
            print("Not Prime")

        print("Total Checks:", PrimeChecker.totalPrimeChecks)

p = PrimeChecker()
p.check(7)
p.check(10)


# Q24. Fibonacci Class
class Fibonacci:
    seriesCount = 0

    def display(self, n):
        first = 0
        second = 1
        Fibonacci.seriesCount += 1

        for i in range(n):
            print(first, end=" ")
            next_num = first + second
            first = second
            second = next_num

        print()
        print("Total Series:", Fibonacci.seriesCount)

f = Fibonacci()
f.display(7)


# Q25. Factorial Class
class Factorial:
    totalCalls = 0

    def calculate(self, num):
        Factorial.totalCalls += 1
        number = num
        result = 1

        if number < 0:
            print("Factorial not defined for negative numbers")
            return

        for i in range(1, number + 1):
            result = result * i

        print("Factorial:", result)
        print("Total Calls:", Factorial.totalCalls)

f = Factorial()
f.calculate(5)
f.calculate(4)


# Q26. Matrix Class
class Matrix:
    matrixType = "2x2 Matrix"

    def __init__(self, a, b, c, d):
        self.a = a
        self.b = b
        self.c = c
        self.d = d

    def add(self, m):
        x = self.a + m.a
        y = self.b + m.b
        z = self.c + m.c
        w = self.d + m.d

        print("Addition:")
        print(x, y)
        print(z, w)

    def subtract(self, m):
        x = self.a - m.a
        y = self.b - m.b
        z = self.c - m.c
        w = self.d - m.d

        print("Subtraction:")
        print(x, y)
        print(z, w)

m1 = Matrix(1, 2, 3, 4)
m2 = Matrix(5, 6, 7, 8)
print(Matrix.matrixType)
m1.add(m2)
m1.subtract(m2)


# Q27. StringReverse Class
class StringReverse:
    totalReversals = 0

    def reverse(self, text):
        original = text
        reversed_string = ""
        StringReverse.totalReversals += 1

        for char in original:
            reversed_string = char + reversed_string

        print("Original String:", original)
        print("Reversed String:", reversed_string)
        print("Total Reversals:", StringReverse.totalReversals)

s = StringReverse()
s.reverse("Python")
s.reverse("Hello")


# Q28. WordCounter Class
class WordCounter:
    language = "English"

    def countWords(self, sentence):
        text = sentence
        words = text.split()
        total_words = len(words)

        print("Language:", WordCounter.language)
        print("Sentence:", text)
        print("Total Words:", total_words)

w = WordCounter()
w.countWords("Python is an easy programming language")
