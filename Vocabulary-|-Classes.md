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
| inherited              | `class MyDerivedClass : MyBaseClass {}` <br/> Represents a class that derives from a base class. |
| derived                | `class MyDerivedClass : MyBaseClass {}` <br/> Represents a subclass extending another class. |
| concrete               | `class MyConcreteClass {}` <br/> Represents a fully implemented class that can be instantiated. |
| abstract               | `abstract class MyAbstractClass {}` <br/> Represents a class that cannot be instantiated and may contain unimplemented methods. |
| implemented            | `class MyClass : IMyInterface {}` <br/> Represents a class that implements an interface. |
| multiple inheritance   | `class MyClass : Base1, Base2 {}` <br/> Not supported in C# for classes; only multiple-interfaces can be inherited. |
| generic                | `class MyClass<T> {}` <br/> Represents a class that operates on a generic type parameter. |
| disposable             | `class MyClass : IDisposable { public void Dispose() { } }` <br/> Represents a class that implements the `IDisposable` interface for resource cleanup. |