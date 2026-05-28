# Design Patterns in Java

A comprehensive collection of Gang of Four (GoF) design pattern implementations in Java. Each pattern is implemented as a standalone module with a `Runner.java` entry point for demonstration.

## Architecture & Design

### Pattern Catalog Overview

```mermaid
graph TD
    subgraph Creational["Creational Patterns"]
        AF1[Abstract Factory v1]
        AF2[Abstract Factory v2]
        BU[Builder]
        FM[Factory Method]
        PR[Prototype]
        SI[Singleton]
    end

    subgraph Structural["Structural Patterns"]
        AD[Adapter]
        BR[Bridge]
        CO[Composite]
        DE[Decorator]
        FA[Facade]
        FW[FlyWeight]
        PX[Proxy]
    end

    subgraph Behavioral["Behavioral Patterns"]
        CH[Chain of Responsibility]
        CM[Command]
        ME[Mediator]
        MM[Memento]
    end
```

### Abstract Factory Pattern

```mermaid
classDiagram
    class ContinentFactory {
        <<interface>>
        +createHerbivore() Herbivore
        +createCarnivore() Carnivore
    }

    class AfricaFactory {
        +createHerbivore() Herbivore
        +createCarnivore() Carnivore
    }

    class AmericaFactory {
        +createHerbivore() Herbivore
        +createCarnivore() Carnivore
    }

    class Herbivore {
        <<abstract>>
    }

    class Carnivore {
        <<abstract>>
        +eat(Herbivore h)
    }

    class Wildebeest
    class Bison
    class Lion
    class Wolf

    class AnimalWorld {
        -Herbivore herbivore
        -Carnivore carnivore
        +AnimalWorld(ContinentFactory factory)
        +runFoodChain()
    }

    ContinentFactory <|.. AfricaFactory
    ContinentFactory <|.. AmericaFactory
    Herbivore <|-- Wildebeest
    Herbivore <|-- Bison
    Carnivore <|-- Lion
    Carnivore <|-- Wolf
    AnimalWorld --> ContinentFactory : uses
    AfricaFactory ..> Wildebeest : creates
    AfricaFactory ..> Lion : creates
    AmericaFactory ..> Bison : creates
    AmericaFactory ..> Wolf : creates
```

### Adapter Pattern

```mermaid
classDiagram
    class IEmployee {
        <<interface>>
        +getName() String
        +getSalary() double
    }

    class Employee {
        +getName() String
        +getSalary() double
    }

    class Consultant {
        +getCompanyName() String
        +getHourlyRate() double
        +getHoursWorked() int
    }

    class ConsultantToEmployeeAdapter {
        -Consultant consultant
        +getName() String
        +getSalary() double
    }

    IEmployee <|.. Employee
    IEmployee <|.. ConsultantToEmployeeAdapter
    ConsultantToEmployeeAdapter --> Consultant : wraps
```

### Builder Pattern

```mermaid
classDiagram
    class VehicleBuilder {
        <<abstract>>
        #Vehicle vehicle
        +buildFrame()
        +buildEngine()
        +buildWheels()
        +getVehicle() Vehicle
    }

    class MotorCycleBuilder {
        +buildFrame()
        +buildEngine()
        +buildWheels()
    }

    class Vehicle {
        -VehicleType type
        -Map~PartType, String~ parts
        +setPart(PartType, String)
        +display()
    }

    class Shop {
        +construct(VehicleBuilder builder) Vehicle
    }

    VehicleBuilder <|-- MotorCycleBuilder
    VehicleBuilder --> Vehicle : builds
    Shop --> VehicleBuilder : directs
```

### Chain of Responsibility Pattern

```mermaid
classDiagram
    class Approver {
        <<abstract>>
        #Approver successor
        +setSuccessor(Approver)
        +approvePurchase(Purchase)*
    }

    class Director {
        +approvePurchase(Purchase)
    }

    class VicePresident {
        +approvePurchase(Purchase)
    }

    class CEO {
        +approvePurchase(Purchase)
    }

    class Purchase {
        -double amount
        -String purpose
    }

    Approver <|-- Director
    Approver <|-- VicePresident
    Approver <|-- CEO
    Approver --> Approver : successor
    Director ..> Purchase : processes
    VicePresident ..> Purchase : processes
    CEO ..> Purchase : processes
```

### Command Pattern

```mermaid
classDiagram
    class ICommand {
        <<interface>>
        +execute()
        +unExecute()
    }

    class CalculatorCommand {
        -Calculator calculator
        -char operator
        -int operand
        +execute()
        +unExecute()
    }

    class Calculator {
        -int currentValue
        +operation(char op, int operand)
    }

    class User {
        -List~ICommand~ commands
        +compute(char op, int operand)
        +undo(int levels)
        +redo(int levels)
    }

    ICommand <|.. CalculatorCommand
    CalculatorCommand --> Calculator : receiver
    User --> ICommand : invoker
```

## Project Structure

```
DesignPatternJava/
├── AbstractFactory1/src/    # Abstract Factory (inheritance-based)
├── AbstractFactory2/src/    # Abstract Factory (interface-based)
├── Adapter/src/             # Adapter (object adapter)
├── Bridge/src/              # Bridge
├── Builder/src/             # Builder
├── ChainOfResponsibility/src/ # Chain of Responsibility
├── Command/src/             # Command with undo/redo
├── Composite/src/           # Composite
├── Decorator/src/           # Decorator
├── DesignPatternsExamples/src/ # Additional examples
├── Facade/src/              # Facade
├── FactoryMethod/src/       # Factory Method
├── FlyWeight/src/           # Flyweight
├── Mediator/src/            # Mediator
├── Memento/src/             # Memento
├── Prototype/src/           # Prototype
├── Proxy/src/               # Proxy
└── Singleton/src/           # Singleton
```

## Running Examples

Each pattern module has a `Runner.java` containing a `main` method. Compile and run individually:

```bash
cd AbstractFactory1/src
javac *.java
java Runner
```

## Pattern Descriptions

| Pattern | Category | Intent |
|---------|----------|--------|
| Abstract Factory | Creational | Provide an interface for creating families of related objects |
| Builder | Creational | Separate construction of a complex object from its representation |
| Factory Method | Creational | Define an interface for creating an object, letting subclasses decide |
| Prototype | Creational | Create new objects by copying an existing object |
| Singleton | Creational | Ensure a class has only one instance |
| Adapter | Structural | Convert the interface of a class into another interface clients expect |
| Bridge | Structural | Decouple an abstraction from its implementation |
| Composite | Structural | Compose objects into tree structures |
| Decorator | Structural | Attach additional responsibilities dynamically |
| Facade | Structural | Provide a unified interface to a set of interfaces |
| Flyweight | Structural | Use sharing to support large numbers of fine-grained objects |
| Proxy | Structural | Provide a surrogate or placeholder for another object |
| Chain of Responsibility | Behavioral | Avoid coupling sender to receiver by giving multiple objects a chance to handle |
| Command | Behavioral | Encapsulate a request as an object |
| Mediator | Behavioral | Define an object that encapsulates how objects interact |
| Memento | Behavioral | Capture and restore an object's internal state |
