# Multilevel Inheritance Example in Python

This Python project demonstrates the concept of **Multilevel Inheritance** to collect and display the **name**, **age**, and **location** of a person.

## 🎯 Aim

To write a Python program that uses multilevel inheritance to get and display a person’s name, age, and location.

## 🧠 Algorithm

1. **Parent Class**  
   - `__init__(name)` initializes the `name` attribute.  
   - `getName()` returns the `name`.

2. **Child Class (inherits Parent)**  
   - `__init__(name, age)` initializes `name` using `super()` and adds `age`.  
   - `getAge()` returns the `age`.

3. **Grandchild Class (inherits Child)**  
   - `__init__(name, age, location)` initializes `name` and `age` using `super()` and adds `location`.  
   - `getLocation()` returns the `location`.

4. **Input & Output**  
   - Take user input for name, age, and location.  
   - Create an instance of `Grandchild`.  
   - Print all details using class methods.

## Program

<img width="559" height="763" alt="Screenshot 2026-12-10 111521" src="https://github.com/user-attachments/assets/b8d74f7d-9afe-440e-8af1-a64646b7094c" />

## Sample Output

<img width="531" height="160" alt="Screenshot 2026-12-10 111527" src="https://github.com/user-attachments/assets/9c32a5b0-253e-4ccf-9065-9f6aba536a76" />

## Result
Thus, the Python program to get and display a person's name, age and location using multilevel inheritance was written and executed successfully, and the output was verified.

