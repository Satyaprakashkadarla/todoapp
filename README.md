# Todo App

A modern and responsive Todo List web application built using Spring Boot, Thymeleaf, MySQL, HTML, CSS, and Bootstrap.

## Features

* Add new tasks
* Mark tasks as completed
* Delete tasks
* Responsive user interface
* MySQL database integration
* Clean and simple design

## Tech Stack

* Java
* Spring Boot
* Spring Data JPA
* Thymeleaf
* MySQL
* HTML5
* CSS3
* Bootstrap 5

## Project Structure

```text
todoapp
│
├── src
│   ├── main
│   │   ├── java
│   │   │   └── in
│   │   │       └── satyaprakash
│   │   │           └── todoapp
│   │   │               ├── controller
│   │   │               │   └── TodoController.java
│   │   │               ├── entity
│   │   │               │   └── TodoEntity.java
│   │   │               ├── repository
│   │   │               │   └── TodoRepository.java
│   │   │               └── TodoappApplication.java
│   │   │
│   │   └── resources
│   │       ├── static
│   │       │   └── css
│   │       │       └── style.css
│   │       ├── templates
│   │       │   └── index.html
│   │       └── application.properties
│   │
│   └── test
│
├── pom.xml
├── mvnw
├── mvnw.cmd
└── README.md
```

## Installation

### Clone the repository

```bash
git clone https://github.com/Satyaprakashkadarla/todoapp.git
```

### Navigate to the project

```bash
cd todoapp
```

### Configure Database

Update the MySQL configuration in `application.properties`.

### Run the application

```bash
mvn spring-boot:run
```

### Open in Browser

```text
http://localhost:8080
```

## Future Enhancements

* Edit tasks
* Task priorities
* Due dates
* User authentication
* Search and filtering

