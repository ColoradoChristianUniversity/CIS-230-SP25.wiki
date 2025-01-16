| **Keyword**            | **Formal Name**                 | **Example and Explanation**                                                                 |
|-------------------------|---------------------------------|---------------------------------------------------------------------------------------------|
| public                 | Access Modifier                | `public class MyClass {}` <br/> Class accessible from anywhere.                            |
| private                | Access Modifier                | `private class MyClass {}` <br/> Class accessible only within the containing class.        |
| protected              | Access Modifier                | `protected class MyClass {}` <br/> Class accessible in the containing class and derived classes. |
| internal               | Access Modifier                | `internal class MyClass {}` <br/> Class accessible within the same assembly.              |
| protected internal     | Access Modifier                | `protected internal class MyClass {}` <br/> Class accessible in derived classes or within the same assembly. |
| private protected      | Access Modifier                | `private protected class MyClass {}` <br/> Class accessible in derived classes within the same assembly. |
| file                   | Access Modifier                | `file class MyClass {}` <br/> Class accessible only within the file it's declared in.      |
| static                 | Modifier                      | `static class MyClass {}` <br/> Class cannot be instantiated and all members must be static. |
| abstract               | Modifier                      | `abstract class MyClass {}` <br/> Class cannot be instantiated and must be subclassed.    |
| sealed                 | Modifier                      | `sealed class MyClass {}` <br/> Class cannot be subclassed.                                |
| partial                | Modifier                      | `partial class MyClass {}` <br/> Class definition can be split across multiple files.      |
| unsafe                 | Modifier                      | `unsafe class MyClass {}` <br/> Allows the use of unsafe code within the class.            |
| record [struct]        | Type Declaration              | `record MyClass(int Id, string Name);` <br/> Declares a type with value semantics.         |
| class                  | Type Declaration              | `class MyClass {}` <br/> Declares a reference type.                                        |
| struct                 | Type Declaration              | `struct MyStruct {}` <br/> Declares a value type.                                          |
| generic type parameter | Generic Feature               | `class MyClass<T> {}` <br/> Allows the class to operate on a generic type.                 |
| where                  | Generic Constraint            | `class MyClass<T> where T : class {}` <br/> Constrains the generic type.                   |
| constructor            | Member                        | `MyClass() {}` <br/> Defines initialization logic for the class.                          |
| primary constructor    | Member                        | `record MyClass(int Id, string Name);` <br/> Declares immutable properties in records.     |
| deconstructor          | Member                        | `void Deconstruct(out int id, out string name) { id = Id; name = Name; }` <br/> Allows deconstruction of object properties. |
| finalizer              | Member                        | `~MyClass() {}` <br/> Executes cleanup logic when the object is garbage-collected.         |
| field                  | Member                        | `private int _field;` <br/> Declares a variable inside a class.                            |
| constant               | Member                        | `public const int Value = 1;` <br/> Declares an immutable static variable inside a class.                            |
| property               | Member                        | `int Property { get; set; }` <br/> Defines a value accessible through getters and setters. |
| method                 | Member                        | `void DoSomething() {}` <br/> Declares a reusable block of code.                           |
| event                  | Member                        | `event Action OnSomething;` <br/> Declares a notifier for changes or actions.              |

## Concepts

| **Keyword**            | **Example and Explanation**                                                                 |
|-------------------------|---------------------------------------------------------------------------------------------|
| **inherited**          | `class MyDerivedClass : MyBaseClass {}` <br/> Represents a class that derives from a base class, inheriting its members. The class cannot remove or alter the base class's `sealed` members. |
| **derived**            | `class MyDerivedClass : MyBaseClass {}` <br/> Represents a subclass extending another class, often adding or overriding functionality. The class cannot derive from more than one base class. |
| **concrete**           | `class MyConcreteClass {}` <br/> Represents a class that is **not abstract or static** and can be instantiated directly. The class cannot include the `abstract` or `static` modifiers. |
| **abstract**           | `abstract class MyAbstractClass {}` <br/> Represents a class that cannot be instantiated directly and may define unimplemented methods. The class cannot include the `sealed` modifier. |
| **implemented**        | `class MyClass : IMyInterface {}` <br/> Represents a class that fulfills a contract defined by an interface. The class must implement all members defined in the interface. |
| **multiple inheritance** | `class MyClass : Base1, Base2 {}` <br/> Not supported in C# for classes; multiple interfaces can be inherited, but not multiple base classes. |
| **generic**            | `class MyClass<T> {}` <br/> Represents a class that operates on a generic type parameter, allowing flexibility with different data types. The class must define the generic parameter(s) using angle brackets (`<T>`). |
| **disposable**         | `class MyClass : IDisposable { public void Dispose() { } }` <br/> Represents a class that implements the `IDisposable` interface to release unmanaged resources. The `Dispose` method must be properly implemented for cleanup. |

## Example

```csharp
interface IAnimal
{
    void Speak();
    string Name { get; set; }
}

abstract class Animal : IAnimal
{
    public abstract void Speak();
    public string Name { get; set; }
}

class Dog : Animal
{
    private readonly string _say;

    public Dog(string say)
    {
        _say = say;
    }

    public override void Speak()
    {
        Console.WriteLine(_say);
    }

    public void Wag()
    {
        Console.WriteLine("Wagging tail");
    }
}
```