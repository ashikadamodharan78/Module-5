# Destructor in Python

This project demonstrates how to implement a **destructor** in Python using a simple class.

## 🚀 Overview

The program defines a class `Demo` with:

- A **constructor** `__init__` that initializes an instance variable and prints a message.
- A **destructor** `__del__` that prints a message when the object is destroyed.

## 🧠 Algorithm

1. Define a class named `Demo`.
2. Inside the class, define the `__init__` method:
   - Initialize an instance variable `status` with the value `"Alive"`.
   - Print the value of `status`.
3. Define the `__del__` method:
   - Print a message indicating the object is being destroyed.
4. Outside the class:
   - Create an instance of the `Demo` class.
   - Delete the object using the `del` keyword.
## Program
```
class Details:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def getName(self):
        return self.name

    def getAge(self):
        return self.age

class Employee(Details):
    def __init__(self, name, age, employee_id, department):
        super().__init__(name, age)
        self.employee_id = employee_id
        self.department = department

    def getEmployeeDetails(self):
        return f"Name: {self.getName()}, Age: {self.getAge()}, ID: {self.employee_id}, Dept: {self.department}"

class Patient(Details):
    def __init__(self, name, age, patient_id, disease):
        super().__init__(name, age)
        self.patient_id = patient_id
        self.disease = disease

    def getPatientDetails(self):
        return f"Name: {self.getName()}, Age: {self.getAge()}, ID: {self.patient_id}, Disease: {self.disease}"

emp = Employee(
    input("Employee Name: "),
    int(input("Employee Age: ")),
    input("Employee ID: "),
    input("Department: "),
)
pat = Patient(
    input("Patient Name: "),
    int(input("Patient Age: ")),
    input("Patient ID: "),
    input("Disease: "),
)

print("Employee -", emp.getEmployeeDetails())
print("Patient -", pat.getPatientDetails())
```

## 🧪 Output
<img width="675" height="418" alt="750239277-4b99f43e-fbb0-46a2-8a00-edffdd8d6c9d" src="https://github.com/user-attachments/assets/8b501e3c-ddae-4b97-9858-878c6aae9e4d" />

## Result
thus the program was executed successfully
