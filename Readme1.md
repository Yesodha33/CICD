# Python CI/CD & User Signup Pipeline

A Python project demonstrating automated CI/CD workflows with GitHub Actions, CLI user registration, SQL database integration, and Mermaid architecture diagrams.

## Tech Stack
* **Languages:** Python, SQL, Java, C, C++
* **Frameworks:** Flask, Django
* **Databases:** MySQL, MongoDB
* **DevOps:** Git, GitHub Actions

## Project Architecture
~~~mermaid
---
config:
  theme: base
  themeVariables:
    cScale0: '#1E3A8A'
    cScaleLabel0: '#FFFFFF'
    cScale1: '#DB2777'
    cScaleLabel1: '#FFFFFF'
    cScale2: '#EAB308'
    cScaleLabel2: '#000000'
    cScale3: '#16A34A'
    cScaleLabel3: '#FFFFFF'
    cScale4: '#7C3AED'
    cScaleLabel4: '#FFFFFF'
    cScale5: '#EA580C'
    cScaleLabel5: '#FFFFFF'
---
mindmap
    root((python project))
        Frontend
         HTML
         CSS
        Backend
         Flask
         Django
        Database
         Mysql
         MongoDB
        Features
         CRUD
         API
         Authentication
        Programming Language
         c
         c++
         java
~~~

## Quick Start

### 1. Run the Python Signup Script
~~~python
def signup():
    name = input("Enter your name: ")
    email = input("Enter your email: ")

    print("Name:", name)
    print("Email:", email)

signup()
~~~

### 2. Database Setup (SQL)
~~~sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE
);

INSERT INTO users (name, email) VALUES (%s, %s);
~~~

## Sample Student Results

| Name | Marks | Grade |
| :--- | :---: | ---: |
| Anu | 90 | A |
| Renu | 95 | A+ |
| Banu | 90 | A |

## Learning Resources
* [Python Full Course Tutorial (YouTube)](https://youtube.com)
* [Python Production-Level Coding Practices](https://medium.com)
