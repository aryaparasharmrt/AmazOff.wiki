### Overview

This wiki provides essential information about the Spring Boot project created using Spring Initializer. It serves as a comprehensive guide for developer and stakeholders to understand the project's structure, dependencies, configurations, and guidelines for development.

### Project Details

* Project Name: Amazoff
* Description: This project is a Spring Boot application that serves as Relation relationship between customers and their service for delivering food.

### Getting Started

### Prerequisitestttt

* Java Development Kit(JDK) installed (Java 8 or later recommended)
* Integrated Development Environment (IDE) such as IntelliJ IDEA, Eclipse, or Visual Studio Code.

## Setting up the Project Locally
To set up the project locally, follow these steps:

1. **Clone the repository:**
       - git clone [repository-url]
2. **Import the project into your IDE:**
     -> For Intellij IDEA:
      2.1. Open IntelliJ IDEA.
      2.2. Choose "File" > "Open" and select the cloned project directory.
      2.3. The IDE will automatically recognize the project as a Maven Project.
     -> For Eclipse:
      2.1. Open Eclipse.
      2.2. Choose "File">"Import">"Existing Maven Projects" and select the cloned project directory.
      2.3. Follow the prompts to import the project.
3. **Run the Application:**
     -> Execute the `main` method in the `Application` class.
     -> Access the application at `http://localhost:8080` by default.
 
## Project Structure

The project follows a typical structure for a Spring Boot application:

project-root
|
|---src/
|   |---main/
|   |   |---java/
|   |   |   |---com.example.project/
|   |   |   |   |---controller/
|   |   |   |   |   |--[Controller classes]
|   |   |   |   |---model/
|   |   |   |   |   |--[Entity classes]
|   |   |   |   |---repository/
|   |   |   |   |   |--[Repository interfaces]
|   |   |   |   |---service/
|   |   |   |   |   |--[Service classes]
|   |   |   |   |---Application.java
|   |   |
|   |   |---resources/
|   |       |---static/
|   |       |---templates/
|   |       |---application.properties
|   |
|   |---test/
|       |---java/
|           |---com.example.project/
|               |---[Test classes]
|
|---pom.xml
|---README.md

### Dependencies

The project has been initialized with a set of essential dependencies:

* Spring Web
* Spring Data JPA
* H2 Database(for local development, can be replaced with other database)
* Spring Boot DevTools
* Lombok(for reducing boilerplate code)

### Development Guidelines

**Coding Conventions:**
  * Follow the Java Coding Conventions.
  * Use meaningful variable and method names.
  * Utilize JavaDoc comments for documenting classes and methods.

**Version Control:**
  * Commit changes regularly with clear and concise commit messages.
  * Follow branching strategies for  feature development, bug fixes, etc.

**Testing:**
  * Write unit tests for critical functionalities using JUnit and Mockito.
  * Aim for high test coverage to ensure code reliability.

### Deployment
* The application can be deployed to various platforms like AWS, Heroku, or your preferred cloud platform-specific deployment guidlines for instructions.
 