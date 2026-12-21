<!--
Author: Savio Aberneithie
Date: 21 December 2026
Topic: Classes and Objects
-->

# Classes and Objects

A **class** is a blueprint that defines the data and behavior its objects can have. An **object** is a runtime instance of a class with its own current state.

Object-oriented programming (OOP) organizes software around objects. Each object owns data and provides behavior related to its responsibilities. Objects can collaborate to accomplish larger tasks.

## Example: A Bank Account

A bank account object might have the following state and behavior:

**State (data):**

- Account number
- Account holder's name
- Balance

**Behavior (operations):**

- `deposit()`
- `withdraw()`
- `get_balance()`

The object combines the information it owns with the operations it is responsible for.

### Interview definition of OOP

Object-oriented programming is a programming approach in which software is structured around objects that contain data (state) and methods (behavior). Objects collaborate with one another to accomplish tasks.

## What Is a Class?

A class is a blueprint or definition that describes the data and behavior its objects will have. The class defines their structure and behavior; objects are the actual instances created from that definition.

### Example: Defining a Class

```python
class Car:
    def __init__(self, brand, colour, speed=0):
        self.brand = brand
        self.colour = colour
        self.speed = speed

    def start(self):
        print("Car started")

    def accelerate(self):
        self.speed += 10

    def brake(self):
        self.speed = max(0, self.speed - 10)
```

The class describes what a car object stores and what it can do. The class itself does not represent a particular car.

In this example:

1. `class Car` defines the class.
2. `__init__()` initializes each new object.
3. `self` refers to the current object.
4. `brand`, `colour`, and `speed` are instance attributes.
5. `start()`, `accelerate()`, and `brake()` are instance methods.

## What Is an Object?

An object is a runtime instance of a class. It has its own state and supports the behavior defined by its class.

### Can Two Variables Refer to the Same Object?

Yes. Multiple variables (references) can point to the same object. Changing the object through one reference is visible through the others.

## Four Important Characteristics of an Object

1. State
2. Behavior
3. Identity
4. Lifecycle

### State: What Does the Object Know?

State is the data or properties currently stored in an object. Together, those values describe the object's current condition.

Remember:

- State is represented by fields or attributes.
- Operations can change an object's state.
- Different objects of the same class can have different states.

**Interview question: Can two objects of the same class have different states?**

Yes. Both objects follow the same class definition, but each can hold different values in its instance attributes.

### Behavior: What Can the Object Do?

Behavior is the set of operations an object can perform. In programming, behavior is usually implemented through methods.

A method should do something meaningful for the object or the system. For example, `withdraw()` should validate the amount and prevent an account from going below its permitted balance.

### Identity: Which Particular Object Is This?

Identity distinguishes one individual object from another.

#### Object identity in memory

Two separately created objects are distinct runtime objects, even when all their field values are identical.

#### Business identity

Real-world entities often have identifiers that distinguish them:

- Bank account: account number
- Employee: employee ID
- Customer: customer ID
- Order: order ID
- Book copy: barcode

In object-oriented design, objects with persistent identity are commonly called **entities**. Two objects may be loaded separately into memory yet represent the same business entity if they share the same persistent ID.

#### Java equality distinction

- `==` compares primitive values or, for object references, whether both references point to the same object.
- `.equals()` checks logical equality according to the method's implementation.

For example, two `String` objects can be different objects but contain the same text. Their `equals()` method compares the text. This distinction is useful when studying entity classes and value objects.

### Lifecycle: What Happens from Creation to Completion?

An object's lifecycle describes the stages it goes through. For an ordinary object, these may include:

1. **Creation:** The object is created, often with `new`, and its constructor runs.
2. **Initialization:** Its fields are assigned valid starting values.
3. **Usage:** Other objects interact with it by calling its methods.
4. **Becoming unreachable:** No reachable reference points to it, so it may become eligible for garbage collection.
5. **Memory reclamation:** The garbage collector may reclaim its memory.

An object's lifecycle is not only about memory. In business modeling, it is also important to understand the valid states and transitions of an entity.

## Object Collaboration

In real applications, an object rarely works entirely alone. Objects collaborate by invoking one another's methods and exchanging information.

For example, in an online shopping application, a customer places an order. The order may involve products, payment processing, and delivery. The application might contain these objects:

1. `Customer`
2. `Product`
3. `Order`
4. `OrderItem`
5. `Payment`
6. `PaymentService`
7. `DeliveryService`

Each object should have a focused responsibility rather than making one object responsible for everything.

### Why Use `BigDecimal` Instead of `double` for Money?

Floating-point types can introduce precision errors in decimal arithmetic. In Java, `BigDecimal` is generally a better choice for financial calculations.

## Relationships Between Objects

Three relationship concepts are useful to know:

1. **Association:** One object knows about or uses another.
2. **Aggregation:** A whole has parts that can exist independently of it.
3. **Composition:** A whole strongly owns its parts, and their lifecycles are typically tied together.

### Association

An association means that two objects are connected or interact. For example, a member participates in a loan.

### Aggregation

Aggregation is a whole-part relationship in which the parts can exist independently of the whole. For example, a player can still exist if a particular team is dissolved.

### Composition

Composition is a stronger whole-part relationship in which the whole typically owns the lifecycle of its parts. For example, an order may contain `OrderItem` objects that are created and managed as part of that order.

These relationships help guide how classes are structured. Also distinguish:

- **Is-a relationship:** A dog is an animal. This is commonly modeled with inheritance.
- **Has-a relationship:** A car has an engine. This is commonly modeled with composition or another association.

## Common Interview Questions

### 1. What is a class?

A class is a blueprint that defines the attributes and methods its objects will have.

### 2. What is an object?

An object is a runtime instance of a class with its own state and the behavior defined by that class.

### 3. What is the difference between a class and an object?

A class describes structure and behavior. An object is an actual instance created from that definition.

### 4. Can multiple objects be created from the same class?

Yes. They share the class definition but generally maintain separate instance state.

### 5. What are state, behavior, and identity?

- **State** describes an object's current data.
- **Behavior** describes what the object can do.
- **Identity** distinguishes one object from another.

### 6. What is an object's lifecycle?

It describes the stages of an object's existence, from creation and initialization through usage to becoming eligible for memory reclamation. In domain modeling, lifecycle also refers to an entity's business states and transitions.

## Intermediate Questions

### 7. What is the difference between an object and a reference?

An object is the actual instance. A reference variable refers to that instance.

### 8. Can two references point to the same object?

Yes. Assigning one reference variable to another can make both refer to the same object.

### 9. Can two objects have identical data but different identities?

Yes. Two separately created objects can have exactly the same field values and still be different objects.

### 10. Why should we use private fields?

Private fields help protect an object's internal state and ensure that changes follow the rules enforced by its methods.

### 11. What is object collaboration?

Object collaboration occurs when objects interact through method calls or other defined communication mechanisms to complete a task.

## Design-Focused Questions

### 12. How would you model a bank account?

Identify its properties, define operations such as deposit and withdrawal, protect its balance, enforce business rules, and give each account a distinct identity.

### 13. How would you model a library system?

Identify `Book`, `BookCopy`, `Member`, and `Loan`; define their responsibilities; represent their relationships; and model borrowing and returning operations.

### 14. Why should one class not perform every operation?

Giving one class too many responsibilities increases coupling and makes the code harder to understand, test, change, and maintain.
