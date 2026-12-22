<!--
Author: Savio Aberneithie
Date: 22 December 2026
Topic: Encapsulation in Python
-->

# Encapsulation in Python

Encapsulation is one of the core concepts of object-oriented programming (OOP). In interviews, be ready to explain the definition and design classes that protect internal state, enforce business rules, reject invalid operations, and expose controlled behavior through methods.

## 1. What Is Encapsulation?

**Beginner definition:** Encapsulation combines data (attributes) and the methods that operate on that data within a single unit, such as a class, while controlling how the data can be accessed or modified.

In simple terms, encapsulation protects an object's internal data and lets other objects interact with it through controlled methods.

> **Interview takeaway:** A class should not expose internal state freely when that state must follow business rules.

## 2. How Encapsulation Helps

Encapsulation lets a class control access to its internal attributes and provide methods for modifying them. Python uses naming conventions and name mangling for this purpose:

| Style | Example | Meaning |
| --- | --- | --- |
| Public | `self.balance` | Intended for direct access. |
| Protected (convention) | `self._balance` | Intended for internal use and use by subclasses. |
| Private (name mangling) | `self.__balance` | Python changes the attribute name to reduce accidental access. |

> **Note:** Python does not enforce Java-style access modifiers. A double underscore triggers name mangling; it does not provide absolute privacy.

## 3. Public, Protected, and Private Attributes

### Public attributes

Public attributes can be accessed and modified directly. Use them when unrestricted access is acceptable.

```python
class Employee:
    def __init__(self, name):
        self.name = name


employee = Employee("David")
print(employee.name)  # David

employee.name = "John"
print(employee.name)  # John
```

### Protected attributes (`_`)

A single leading underscore indicates that an attribute is intended for internal use. This is a convention; Python does not prevent external code from accessing it.

```python
class Employee:
    def __init__(self, salary):
        self._salary = salary


employee = Employee(50_000)
print(employee._salary)  # Possible, but generally discouraged outside the class
```

### Private attributes (`__`)

A double leading underscore triggers name mangling.

```python
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance


account = BankAccount(1_000)
print(account.__balance)  # AttributeError
```

Python internally changes `self.__balance` to a name similar to `self._BankAccount__balance`. It can technically be accessed with that mangled name, but doing so is generally discouraged:

```python
print(account._BankAccount__balance)  # 1000
```

> **Interview point:** Double-underscore attributes help prevent accidental access; they do not provide strict security.

## 4. Practical Example: Encapsulated Bank Account

```python
class BankAccount:
    def __init__(self, account_holder, balance):
        if balance < 0:
            raise ValueError("Initial balance cannot be negative")

        self.account_holder = account_holder
        self.__balance = balance

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("Deposit amount must be positive")

        self.__balance += amount

    def withdraw(self, amount):
        if amount <= 0:
            raise ValueError("Withdrawal amount must be positive")
        if amount > self.__balance:
            raise ValueError("Insufficient balance")

        self.__balance -= amount

    def get_balance(self):
        return self.__balance


account = BankAccount("John", 1_000)
account.deposit(500)
account.withdraw(200)
print(account.get_balance())  # 1300
```

What each part does:

- `__balance` keeps the balance from being modified accidentally through the public interface.
- `deposit()` controls how money is added.
- `withdraw()` validates withdrawal requests.
- `get_balance()` provides controlled read access.
- `__init__()` ensures the initial balance is valid.

The balance is not exposed for direct modification. Callers use the operations provided by the class instead.

## 5. Using Python Properties (`@property`)

The `@property` decorator lets a method be accessed like an attribute. It is useful when you want to provide controlled read access or add logic without changing how callers read a value.

```python
class BankAccount:
    def __init__(self, account_holder, balance):
        if balance < 0:
            raise ValueError("Balance cannot be negative")

        self.account_holder = account_holder
        self.__balance = balance

    @property
    def balance(self):
        return self.__balance

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("Amount must be positive")

        self.__balance += amount


account = BankAccount("John", 1_000)
print(account.balance)  # 1000

account.deposit(500)
print(account.balance)  # 1500
```

### Why is `@property` useful?

If you first expose a value as an attribute, you can later add calculation or validation to its property without changing how callers read it: `account.balance`.

A property can also be made writable with `@balance.setter`. For a bank account, however, a deposit is a business transaction, not a simple assignment. A setter is useful when assigning a value is a legitimate operation; avoid using one to disguise a complex transaction as ordinary assignment.

## 6. Encapsulation and Data Integrity: Invariants

An **invariant** is a condition that must remain true for an object to be valid. A bank account might have these invariants:

1. The balance cannot be negative.
2. Deposits must be greater than zero.
3. Withdrawals must be greater than zero.
4. A withdrawal cannot exceed the available balance.

**Interview explanation:** I use encapsulation to maintain an object's invariants. Instead of exposing internal state for arbitrary changes, I provide business operations that validate input and preserve consistency.

## 7. Advanced Encapsulation: State Transitions

Consider an order-processing system with a defined set of valid status transitions:

```python
from enum import Enum


class OrderStatus(Enum):
    CREATED = "CREATED"
    CONFIRMED = "CONFIRMED"
    SHIPPED = "SHIPPED"
    DELIVERED = "DELIVERED"
    CANCELLED = "CANCELLED"


class Order:
    ALLOWED_TRANSITIONS = {
        OrderStatus.CREATED: {
            OrderStatus.CONFIRMED,
            OrderStatus.CANCELLED,
        },
        OrderStatus.CONFIRMED: {
            OrderStatus.SHIPPED,
            OrderStatus.CANCELLED,
        },
        OrderStatus.SHIPPED: {OrderStatus.DELIVERED},
        OrderStatus.DELIVERED: set(),
        OrderStatus.CANCELLED: set(),
    }

    def __init__(self, order_id, amount):
        if amount <= 0:
            raise ValueError("Amount must be positive")

        self.order_id = order_id
        self.__amount = amount
        self.__status = OrderStatus.CREATED

    @property
    def status(self):
        return self.__status

    @property
    def amount(self):
        return self.__amount

    def transition_to(self, new_status):
        allowed = self.ALLOWED_TRANSITIONS[self.__status]
        if new_status not in allowed:
            raise ValueError(
                f"Cannot transition from {self.__status.value} "
                f"to {new_status.value}"
            )

        self.__status = new_status


order = Order(101, 5_000)
order.transition_to(OrderStatus.CONFIRMED)
order.transition_to(OrderStatus.SHIPPED)
order.transition_to(OrderStatus.DELIVERED)
print(order.status.value)  # DELIVERED
```

This approach is useful for payment workflows, order processing, ticketing, booking platforms, and other systems with lifecycle constraints.

## 8. Advanced Encapsulation: Immutability

An **immutable object** is an object whose state cannot be changed after creation.

A frozen dataclass can help create immutable objects:

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Point:
    x: int
    y: int
```

`frozen=True` provides shallow immutability. If a frozen dataclass contains a mutable value, such as a list, that value can still be changed.

## 9. Advanced Encapsulation: Thread Safety and Concurrency

Encapsulation and thread safety are related, but they are not the same:

1. **Encapsulation** controls access to internal state.
2. **Validation** rejects invalid operations.
3. **Locking** coordinates concurrent access.
4. **Atomicity** ensures an operation happens completely or not at all.
5. **Transactions** maintain consistency across multiple operations.

A Python lock protects shared state only among threads that use that lock in the relevant process. It does not protect against concurrent requests handled by multiple processes or servers.

A real banking system may need database transactions, row locking, atomic conditional updates, or another distributed concurrency-control strategy.

## 10. Encapsulation vs. Abstraction

| Encapsulation | Abstraction |
| --- | --- |
| Protects internal state. | Hides unnecessary implementation complexity. |
| Focuses on controlling access and changes. | Focuses on exposing essential functionality. |
| Uses classes, properties, and controlled methods. | Uses interfaces, abstract classes, and contracts. |
| Helps prevent invalid state changes. | Reduces complexity for users of a component. |

**Interview explanation:** Encapsulation protects an object's internal state and ensures that changes happen through controlled operations. Abstraction exposes essential functionality while hiding implementation complexity. They complement each other but solve different problems.

> **Interview takeaway:** Encapsulation also requires thinking about mutable references, collections, nested objects, and ownership—not only private attribute names.

## 11. Real-World Applications

- Banking systems
- E-commerce systems
- Payment systems
- Booking systems

## 12. Interview Questions and Answers

### 1. What is encapsulation in OOP?

Encapsulation bundles data and the methods that operate on it within a class while controlling access to its internal state. It helps maintain data integrity, enforce business rules, and reduce unintended modifications.

### 2. Why do we need encapsulation?

Encapsulation helps to:

- Protect an object's internal state.
- Enforce business invariants.
- Prevent invalid or unintended modifications through the intended API.
- Reduce coupling between classes.
- Make code easier to maintain and test.

### 3. What is the difference between private and protected attributes in Python?

A single leading underscore (`_variable`) indicates that an attribute is intended for internal use. A double leading underscore (`__variable`) triggers name mangling. Python does not enforce strict private or protected access modifiers.

### 4. Is encapsulation possible without private variables?

Yes. Encapsulation is about controlling how state is accessed and modified; it does not require private variables.

### 5. How does encapsulation help in large-scale applications?

Encapsulation establishes clear boundaries around object state and behavior. Developers can change internal implementations without forcing changes in every component that depends on those objects. It also centralizes validation and helps maintain business invariants.

### 6. What is the relationship between encapsulation and SOLID principles?

Encapsulation supports several SOLID principles:

1. **Single Responsibility Principle:** A class can own and maintain the consistency of its state.
2. **Open/Closed Principle:** An implementation can evolve behind a stable interface.
3. **Dependency Inversion Principle:** Components can depend on exposed abstractions instead of implementation details.
