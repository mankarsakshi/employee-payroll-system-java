Employee Payroll System – Java 

This Employee Payroll System is a simple Java console-based application designed to manage employee salary details using Object-Oriented Programming (OOP) concepts.

The system allows adding, removing, and displaying employees while automatically calculating their salaries based on their employment type.

Key Concepts Used

1. Abstraction
The Employee class is an abstract class that defines a common structure for all employees and declares the abstract method calculateSalary().

2. Inheritance
FullTimeEmployee and PartTimeEmployee inherit from the Employee class and provide their own implementation of the salary calculation.

3. Polymorphism
The calculateSalary() method behaves differently for full-time and part-time employees, demonstrating runtime polymorphism.

4. Encapsulation
Employee details like name and id are private and accessed using getter methods, ensuring data protection.

5. Collection Framework
An ArrayList is used in PayrollSystem to dynamically store and manage employee records.

Features of the System :-

1. Add employees to the payroll system

2. Remove employees using their ID

3. Display employee details

4. Automatically calculate salaries for:

5. Full-time employees (monthly salary)

6. Part-time employees (hours worked × hourly rate)
