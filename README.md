# Student Registration Management System

A robust, console-based CRUD (Create, Read, Update, Delete) application written in C++ for managing student records. This project demonstrates practical implementation of Object-Oriented Programming (OOP) and binary file handling to achieve persistent data storage without the need for an external database.

## Features

* **Add New Students:** Create records including roll number, name, and marks across five subjects. The system automatically calculates the student's average and assigns a letter grade.
* **View All Records:** Display a complete, formatted list of all registered students and their academic performance.
* **Search by Roll Number:** Quickly retrieve and display the details of a specific student using their unique roll number.
* **Modify Records:** Update existing student information in place. The system intelligently locates the binary record and overwrites it with new data.
* **Delete Records:** Safely remove a student from the system. (Implemented via reading to a temporary file and replacing the original data file).

## Technical Concepts Demonstrated

* **Language:** C++
* **Object-Oriented Programming:** Encapsulation of student data and behaviors within a `student` class.
* **Binary File I/O:** Uses `<fstream>` (`ifstream`, `ofstream`, `fstream`) to serialize and deserialize C++ objects directly to a `.dat` file using `reinterpret_cast`.
* **Memory Management:** Efficient reading and writing of specific object sizes (`sizeof(student)`) and utilizing file pointers (`seekp`, `seekg`) for in-place record modification.
* **Stream Manipulation:** Uses `<iomanip>` for formatting console output.