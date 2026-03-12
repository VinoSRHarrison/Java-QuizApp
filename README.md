# Quiz Management System (Java Swing)

## Overview

The Quiz Management System is a desktop application developed using Java Swing.  
It allows teachers to manage quizzes and enables users to attempt quizzes through a graphical interface.  
The system stores quiz data, questions, user information, and scores using text files.

This project demonstrates concepts such as object-oriented programming, file handling, and GUI development using Java.

---

## Project Structure

```
src/
  models/
  services/
  ui/
    Main.java
  utils/

data/
  users.txt
  classes.txt
  scores.txt
  quizzes/
    quiz_QZ101.txt
    questions_QZ101.txt
    quiz_QZ102.txt
    questions_QZ102.txt
  attempts/
```

### Directory Description

**src/**  
Contains the source code of the application.

- **models/** – Data models used by the system  
- **services/** – Business logic and operations  
- **ui/** – Swing-based user interface components  
- **utils/** – Utility classes used across the application

**data/**  
Stores application data using text files.

- **users.txt** – User login information  
- **classes.txt** – Class-related data  
- **scores.txt** – Quiz scores of users  
- **quizzes/** – Quiz metadata and question files  
- **attempts/** – Records of quiz attempts

---

## Requirements

- Java 8 or higher
- No external libraries required
- Compilation using `javac`
- Execution using `java`

---

## Teacher Login Credentials

```
Username: admin
Password: admin-crt
```

---

## Compilation

From the project root directory (where this README file is located), run the following command:

```
javac -cp . -d out src/*.java src/models/*.java src/services/*.java src/ui/*.java
```

This compiles the source files and places the compiled `.class` files into the `out` directory while preserving the package structure.

---

## Running the Application

After successful compilation, run the application using:

```
java -cp out Main
```

---

## Features

- Quiz creation and management
- Question storage using text files
- User score tracking
- Teacher login system
- Swing-based graphical interface
- Structured project architecture

---

## Future Improvements

- Add student login and authentication
- Improve graphical interface design
- Add database integration instead of text files
- Implement detailed quiz analytics

---

## Author

Vino S R Harrison  
Computer Science Undergraduate

GitHub Profile: https://github.com/VinoSRHarrison
