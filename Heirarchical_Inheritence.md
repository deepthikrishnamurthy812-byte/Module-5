# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program

class Details:
    def __init__(self, name, age):
        self.name = name
        self.age = age

class Employee(Details):
    def __init__(self, name, age, emp_id):
        super().__init__(name, age)
        self.emp_id = emp_id

    def display(self):
        print("Employee Details")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Employee ID:", self.emp_id)

class Patient(Details):
    def __init__(self, name, age, disease):
        super().__init__(name, age)
        self.disease = disease

    def display(self):
        print("Patient Details")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Disease:", self.disease)

name = input()
age = int(input())
emp_id = input()

e = Employee(name, age, emp_id)
e.display()

name = input()
age = int(input())
disease = input()

p = Patient(name, age, disease)
p.display()

## Sample Output
<img width="242" height="301" alt="image" src="https://github.com/user-attachments/assets/1f403bc9-4feb-499c-b556-6fa1347bfd79" />

## RESULT
Thus, To write a Python program that uses Hierarchical Inheritance to input and display Employee and Patient details is done.
