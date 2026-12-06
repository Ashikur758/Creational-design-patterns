# 🏭 Creational Design Patterns

A beginner-friendly guide and code collection for **Creational Design Patterns**: the patterns that deal with how objects are created, composed, and represented.

![Patterns](https://img.shields.io/badge/Patterns-5-blue)
![Category](https://img.shields.io/badge/Category-Design%20Patterns-orange)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Real-Life Example](#-real-life-example)
- [Types of Creational Patterns](#-types-of-creational-patterns)
  - [1. Singleton](#1-singleton-pattern)
  - [2. Abstract Factory](#2-abstract-factory-pattern)
  - [3. Factory Method](#3-factory-method-pattern)
  - [4. Prototype](#4-prototype-pattern)
  - [5. Builder](#5-builder-pattern)
- [How the Patterns Relate](#-how-the-patterns-relate)
- [Benefits](#-benefits)
- [Use Cases](#-use-cases)
- [Quick Code Example](#-quick-code-example)
- [Project Structure](#-project-structure)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🔍 Overview

Creational Design Patterns focus on the **process of object creation**. They help make a system independent of how its objects are created, composed, and represented, and they give you flexibility in **what** gets created, **who** creates it, and **how** it gets created.

There are two main themes:

1. They keep information about the specific classes used in the system **hidden**.
2. They hide the details of **how instances** of these classes are created and assembled.

---

## 🧸 Real-Life Example

Imagine a **toy factory**.

- We want to make different types of toys like a **Car**, **Doll**, or **Robot**.
- Instead of creating each toy yourself, you ask the factory to make it for you.
- Your main program doesn't care *how* the toy is made. It just gets the toy, ready to use.

---

## 🧩 Types of Creational Patterns

| # | Pattern | One-line Summary |
|---|---------|------------------|
| 1 | **Singleton** | Only one instance of a class, with a global access point |
| 2 | **Abstract Factory** | A "super-factory" that creates families of related factories/products |
| 3 | **Factory Method** | Let subclasses decide which object to create |
| 4 | **Prototype** | Create new objects by copying an existing one |
| 5 | **Builder** | Build complex objects step by step |

### 1. Singleton Pattern

Ensures a class has **only one instance** and provides a **global point of access** to it. It is one of the simplest design patterns.

**Use it when:**
- There must be exactly one instance of a class, accessible to clients from a well-known access point.
- The sole instance should be extensible by subclassing, and clients should be able to use an extended instance without modifying their code.

### 2. Abstract Factory Pattern

Similar to the Factory pattern, but adds **another layer of abstraction**. It works around a super-factory that creates other factories.

**Use it when:**
- A system should be independent of how its products are created, composed, and represented.
- A system should be configured with one of multiple families of products.
- A family of related product objects is designed to be used together, and you need to enforce this constraint.
- You want to provide a class library of products and reveal just their interfaces, not their implementations.

### 3. Factory Method Pattern

Separates the **construction of an object from its implementation**. Objects can be produced without defining the exact class of the object to be created.

**Use it when:**
- A class can't anticipate the class of objects it must create.
- A class wants its subclasses to specify the objects it creates.
- Classes delegate responsibility to one of several helper subclasses, and you want to localize the knowledge of which helper subclass is the delegate.

### 4. Prototype Pattern

Hides the complexity of making new instances from the client. The idea is to **copy an existing object** rather than creating a new one from scratch, which may involve costly operations.

**Use it when:**
- A system should be independent of how its products are created, composed, and represented.
- The classes to instantiate are specified at run-time, for example, by dynamic loading.
- You want to avoid building a class hierarchy of factories that parallels the class hierarchy of products.

### 5. Builder Pattern

**Separates the construction of a complex object from its representation**, so the same construction process can create different representations. The object is built step by step, and the final step returns it.

**Use it when:**
- The algorithm for creating a complex object should be independent of the parts that make up the object and how they're assembled.
- The construction process must allow different representations for the object that's constructed.

---

## 🔗 How the Patterns Relate

Sometimes creational patterns are **competitors**. For example, either *Prototype* or *Abstract Factory* could be used profitably in the same situation.

At other times they are **complementary**:
- *Builder* can use one of the other patterns to decide which components get built.
- *Prototype* can use *Singleton* in its implementation.

---

## ✅ Benefits

- **Flexibility:** Decoupling instantiation from the rest of the system lets you change the class being instantiated without affecting other components.
- **Encapsulation:** Object creation logic is encapsulated, which simplifies code management and keeps code cleaner and more organized.
- **Reusability:** Centralized creation logic can be reused across different parts of the application.
- **Manageable complexity:** Easier handling of configurations and dependencies, especially with many related classes.

---

## 🎯 Use Cases

Use creational patterns when:

- Object creation logic is **complex, repeated, or involves multiple steps**.
- You want to **reduce tight coupling** between classes and improve flexibility.
- The system needs to be **independent of how objects are created and configured**.

---

## 💻 Quick Code Example

A tiny **Factory Method**-style example using the toy factory idea (Python):

```python
from abc import ABC, abstractmethod


class Toy(ABC):
    @abstractmethod
    def play(self) -> str:
        ...


class Car(Toy):
    def play(self) -> str:
        return "Vroom vroom! 🚗"


class Doll(Toy):
    def play(self) -> str:
        return "Hello, let's play! 🪆"


class Robot(Toy):
    def play(self) -> str:
        return "Beep boop! 🤖"


class ToyFactory:
    @staticmethod
    def create_toy(kind: str) -> Toy:
        toys = {"car": Car, "doll": Doll, "robot": Robot}
        try:
            return toys[kind.lower()]()
        except KeyError:
            raise ValueError(f"Unknown toy type: {kind}")


if __name__ == "__main__":
    toy = ToyFactory.create_toy("robot")
    print(toy.play())  # Beep boop! 🤖
```

The client only asks the factory for a toy. It never needs to know *how* the toy is built.

---

## 📁 Project Structure

```
creational-design-patterns/
├── README.md
├── singleton/
├── abstract-factory/
├── factory-method/
├── prototype/
├── builder/
└── LICENSE
```

Each folder contains an explanation and example implementations of that pattern.

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a branch: `git checkout -b feature/add-pattern-example`
3. Commit your changes: `git commit -m "Add Builder example in Java"`
4. Push the branch: `git push origin feature/add-pattern-example`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

⭐ If you found this helpful, please give the repo a star!
