# DesignPatternsExample

## Java Design Patterns Implementation

A collection of Java programs demonstrating the implementation of important **Software Design Patterns**.  
This project contains examples of **Creational, Structural, and Behavioral Design Patterns** along with **MVC** and **Dependency Injection** concepts.

The purpose of this project is to understand how design patterns solve common software design problems and improve code maintainability, flexibility, and reusability.

---

# Technologies Used

- Java 17
- IntelliJ IDEA
- Object-Oriented Programming (OOP)
- Git & GitHub

---

# Project Structure

```
DesignPatternsExample
│
└── src
    │
    ├── singleton
    │     ├── Logger.java
    │     └── SingletonTest.java
    │
    ├── factory
    │     ├── Document.java
    │     ├── WordDocument.java
    │     ├── PdfDocument.java
    │     ├── ExcelDocument.java
    │     ├── DocumentFactory.java
    │     └── FactoryTest.java
    │
    ├── builder
    │     ├── Computer.java
    │     └── BuilderTest.java
    │
    ├── adapter
    │     ├── PaymentProcessor.java
    │     ├── PayPalGateway.java
    │     ├── PayPalAdapter.java
    │     └── AdapterTest.java
    │
    ├── decorator
    │     ├── Notifier.java
    │     ├── EmailNotifier.java
    │     ├── NotifierDecorator.java
    │     ├── SMSNotifierDecorator.java
    │     └── DecoratorTest.java
    │
    ├── proxy
    │     ├── Image.java
    │     ├── RealImage.java
    │     ├── ProxyImage.java
    │     └── ProxyTest.java
    │
    ├── observer
    │     ├── Observer.java
    │     ├── Stock.java
    │     ├── StockMarket.java
    │     └── ObserverTest.java
    │
    ├── strategy
    │     ├── PaymentStrategy.java
    │     ├── CreditCardPayment.java
    │     ├── PayPalPayment.java
    │     └── StrategyTest.java
    │
    ├── command
    │     ├── Command.java
    │     ├── Light.java
    │     ├── LightOnCommand.java
    │     └── CommandTest.java
    │
    ├── mvc
    │     ├── Student.java
    │     ├── StudentView.java
    │     ├── StudentController.java
    │     └── MVCTest.java
    │
    └── dependencyinjection
          ├── CustomerRepository.java
          ├── CustomerRepositoryImpl.java
          ├── CustomerService.java
          └── DependencyTest.java
```

---

# Implemented Design Patterns

## 1. Singleton Pattern

### Description

The Singleton Pattern ensures that only one instance of a class exists throughout the application lifecycle.

### Implementation

A Logger utility class is created with:

- Private constructor
- Static instance variable
- Public method to access the instance

### Package

```
singleton
```

---

# 2. Factory Method Pattern

### Description

The Factory Method Pattern provides an interface for creating objects while allowing subclasses to decide which object should be created.

### Example

Document management system supporting:

- Word Document
- PDF Document
- Excel Document

### Package

```
factory
```

---

# 3. Builder Pattern

### Description

The Builder Pattern is used to construct complex objects step-by-step.

### Example

Creating different computer configurations with:

- CPU
- RAM
- Storage
- Graphics Card

### Package

```
builder
```

---

# 4. Adapter Pattern

### Description

The Adapter Pattern allows incompatible interfaces to work together.

### Example

Integrating external payment gateways into a payment system.

### Package

```
adapter
```

---

# 5. Decorator Pattern

### Description

The Decorator Pattern dynamically adds additional responsibilities to objects without modifying their structure.

### Example

Notification system with multiple channels:

- Email
- SMS

### Package

```
decorator
```

---

# 6. Proxy Pattern

### Description

The Proxy Pattern provides a placeholder object that controls access to another object.

### Features Implemented

- Lazy initialization
- Object caching

### Example

Remote image loading system.

### Package

```
proxy
```

---

# 7. Observer Pattern

### Description

The Observer Pattern defines a one-to-many dependency where multiple objects are notified when an object's state changes.

### Example

Stock market monitoring system:

Observers:

- Mobile App
- Web App

### Package

```
observer
```

---

# 8. Strategy Pattern

### Description

The Strategy Pattern allows selecting an algorithm or behavior dynamically at runtime.

### Example

Payment methods:

- Credit Card
- PayPal

### Package

```
strategy
```

---

# 9. Command Pattern

### Description

The Command Pattern encapsulates requests as objects.

### Example

Home automation system:

Commands:

- Turn Light ON
- Turn Light OFF

### Package

```
command
```

---

# 10. MVC Pattern

### Description

MVC separates application responsibilities into three components:

## Model

Handles data.

## View

Displays information.

## Controller

Manages communication between Model and View.

### Example

Student record management system.

### Package

```
mvc
```

---

# 11. Dependency Injection

### Description

Dependency Injection provides required objects from outside instead of creating them inside a class.

### Example

Customer Management System:

- CustomerService
- CustomerRepository

### Package

```
dependencyinjection
```

---

# How to Run the Project

## Using IntelliJ IDEA

1. Install Java JDK 17 or higher.

2. Open the project:

```
File → Open → DesignPatternsExample
```

3. Navigate to any test class.

Example:

```
SingletonTest.java
FactoryTest.java
BuilderTest.java
```

4. Right-click the file.

5. Select:

```
Run 'ClassName.main()'
```

---

# Learning Objectives

This project demonstrates:

- Object-Oriented Programming principles
- Encapsulation
- Abstraction
- Interfaces
- Inheritance
- Composition
- Loose coupling
- Code reusability
- Software architecture concepts

---

# Future Improvements

Possible improvements:

- Add JUnit test cases
- Add Maven build support
- Add Spring Framework dependency injection examples
- Add UML diagrams
- Add database integration examples

---

# Author

**Ashwin Sekar**

---

# License

This project is created for educational and learning purposes.
