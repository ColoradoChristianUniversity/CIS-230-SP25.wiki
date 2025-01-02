In C#, an **interface** is used to define a contract that other types must implement. It specifies the methods, properties, events, and indexers that a class or struct must provide without dictating how they should be implemented. Interfaces are particularly useful for achieving polymorphism, as they allow multiple types to be used interchangeably if they share the same interface. A type can implement multiple interfaces, enabling flexible design patterns such as dependency injection and loose coupling. Additionally, interfaces support default implementations for methods, providing shared functionality while still allowing customization in implementing types. This makes interfaces a foundational tool for creating modular, extensible, and testable code in C#.

| **Keyword/Concept**     | **Formal Name**                 | **Example and Explanation**                                                                 |
|--------------------------|---------------------------------|---------------------------------------------------------------------------------------------|
| interface               | Type Declaration              | `interface IMyInterface { void DoSomething(); }` <br/> Declares a contract for implementing types. |
| public                  | Access Modifier                | `public interface IMyInterface {}` <br/> Interface accessible from anywhere.               |
| internal                | Access Modifier                | `internal interface IMyInterface {}` <br/> Interface accessible within the same assembly.  |
| private                 | Access Modifier (Nested)       | `private interface IMyInterface {}` <br/> Interface accessible only within the containing type. |
| abstract                | Implicit Modifier             | `interface IMyInterface {}` <br/> Interfaces are implicitly abstract and cannot be instantiated. |
| method                  | Member                        | `void DoSomething();` <br/> Declares a method to be implemented by the inheriting type.     |
| property                | Member                        | `int MyProperty { get; set; }` <br/> Declares a property to be implemented by the inheriting type. |
| event                   | Member                        | `event Action MyEvent;` <br/> Declares an event to be implemented by the inheriting type.   |
| indexer                 | Member                        | `int this[int index] { get; set; }` <br/> Declares an indexer to be implemented.            |
| default implementation  | Member Feature                | `void DoSomething() { Console.WriteLine("Default"); }` <br/> Provides a default implementation for a method. |
| inheritance             | Type Relationship             | `interface IDerived : IBase {}` <br/> Allows an interface to inherit from another interface. |
| multiple inheritance    | Type Relationship             | `interface ICombined : IOne, ITwo {}` <br/> Allows an interface to inherit from multiple interfaces. |
| explicit implementation | Implementation Feature         | `void IMyInterface.DoSomething() {}` <br/> Allows a class to implement an interface explicitly. |
| generic                 | Generic Type Support          | `interface IGeneric<T> { T DoSomething(); }` <br/> Declares a generic interface.            |
| where                  | Generic Constraint            | `interface IGeneric<T> where T : class {}` <br/> Constrains the generic type parameter.     |