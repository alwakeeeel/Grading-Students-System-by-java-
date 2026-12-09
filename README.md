Student Grade Manager 🎓

A beginner Java challenge project designed to practice core object-oriented and procedural programming concepts, including classes, objects, variables, methods, parameters, arguments, loops, break, and continue.

🎯 Mission

Create a Java program that manages a student's grades across two separate Java files (Student.java and Main.java).

📋 Requirements

1. Student Class (Student.java)

Create a Student class containing the following instance variables:

String variable for the student's name

int variable for the student's age

int variable for the student's grade

2. Methods

Inside the Student class, implement the following methods:

displayInfo() — prints the student's information (name, age, and grade).

isPassed() — returns true if the grade is 50 or higher, otherwise returns false.

introduce(String message) — prints the student's name alongside the passed message.

3. Main Class (Main.java)

Inside the main method:

Instantiate a Student object.

Assign values to its variables.

Call all three methods (displayInfo(), isPassed(), and introduce(...)).

Use an if/else statement to display whether the student passed based on isPassed().

⭐ Bonus Challenge

Use a for loop in Main.java to simulate checking 5 students' grades:

Skip any grade that is -1 using continue.

Stop checking immediately if a grade is 100 using break.

📏 Rules & Constraints

Use two separate Java files: Student.java and Main.java.

Do not define methods inside the main method.

Follow camelCase naming conventions for all method and variable names.

Stick strictly to foundational Java concepts (classes, objects, variables, methods, conditionals, and loops).

🚀 How to Run

Compile both Java files:

javac Student.java Main.java


Run the Main class:

java Main


📁 Project Structure

student-grade-manager/
├── Student.java    # Student class definition, attributes, and methods
├── Main.java       # Main entry point, object instantiation, and bonus loop
└── README.md       # Project documentation
