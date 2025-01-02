# Constructs

| C# Construct      | Primary Verbs (Actions)                        |
|--------------------|-----------------------------------------------|
| Namespace          | Define, Alias, Reference                     |
| Scope              | Define, Exit                                 |
| Interface          | Implement                                    |
| Base Class         | Inherit, Override                            |
| Concrete Class     | Instantiate, Deconstruct, Finalize           |
| Property           | Get (read), Set (write), Init, Require, Back |
| Field              | Access, Initialize                           |
| Method             | Invoke, Pass (parameter), Return (result)    |
| Event              | Raise, Subscribe & Unsubscribe               |
| Generic            | Constrain, Allow                             |
| Operator           | Overload, Apply                              |
| Attribute          | Apply, Decorate                              |
| String             | Format, Interpolate, Concatenate             |
| Collection         | Initialize, Add, Remove, Enumerate, Slice    |
| Exception          | Throw, Catch, Handle                         |
| Type               | Cast, Check (`is`)                           |
| Task               | Start, Await, Cancel                         |
| Thread             | Start, Join, Stop                            |
| Lock               | Acquire, Release                             |
| Assembly           | Load, Inspect, Unload                        |
| Project            | Reference, Build                             |
| Package            | Reference, Download, Upgrade, Restore        |

# Class-specific Terms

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
| inherited | Concept | class MyDerivedClass : MyBaseClass {}  Represents a class that derives from a base class.
| derived | Concept | class MyDerivedClass : MyBaseClass {}  Represents a subclass extending another class.
| concrete | Concept | class MyConcreteClass {}  Represents a fully implemented class that can be instantiated.
| abstract | Concept | abstract class MyAbstractClass {}  Represents a class that cannot be instantiated and may contain unimplemented methods.

# Method-specific Terms

In some languages, methods and functions are distinct concepts, where methods are associated with objects or classes, and functions can exist independently. However, C# is different. In C#, methods and functions are not differentiated because all callable code belongs to a class or struct. While the term "function" might be used informally to describe a method, especially one that returns a value, every "function" in C# is inherently a method tied to a type. This reflects C#'s object-oriented design, where behavior is encapsulated within classes or structs, leaving no room for standalone functions like in procedural languages.

| **Keyword**            | **Formal Name**                 | **Example and Explanation**                                                                 |
|-------------------------|---------------------------------|---------------------------------------------------------------------------------------------|
| public                 | Access Modifier                | `int Do() => default;` <br/> Method accessible from anywhere.                              |
| private                | Access Modifier                | `private int Do() => default;` <br/> Method accessible only within the class.              |
| protected              | Access Modifier                | `protected int Do() => default;` <br/> Method accessible in the class and its derived classes. |
| internal               | Access Modifier                | `internal int Do() => default;` <br/> Method accessible within the same assembly.          |
| protected internal     | Access Modifier                | `protected internal int Do() => default;` <br/> Method accessible in derived classes or same assembly. |
| private protected      | Access Modifier                | `private protected int Do() => default;` <br/> Method accessible in derived classes within same assembly. |
| static                 | Modifier                      | `static int Do() => default;` <br/> Method belongs to the class, not an instance.          |
| virtual                | Modifier                      | `virtual int Do() => default;` <br/> Method can be overridden in derived classes.          |
| override               | Modifier                      | `override int Do() => default;` <br/> Provides a new implementation for a base class method. |
| sealed                 | Modifier                      | `sealed override int Do() => default;` <br/> Prevents further overriding of the method.    |
| abstract               | Modifier                      | `abstract int Do();` <br/> Declares a method without implementation.                       |
| new                     | Modifier                      | `public new int Do() => default;` <br/> Hides a base class method with a new one in the derived class. |
| async                  | Modifier                      | `async Task<int> Do() => await Task.FromResult(default);` <br/> Enables asynchronous method execution. |
| unsafe                 | Modifier                      | `unsafe int Do() => default;` <br/> Allows use of unsafe code like pointers.               |
| extern                 | Modifier                      | `extern int Do();` <br/> Declares a method implemented externally.                         |
| partial                | Modifier                      | `partial int Do();` <br/> Splits method definitions across files.                          |
| ref                   | Parameter Modifier             | `int Do(ref int value) => value;` <br/> Passes arguments by reference and allows modification. |
| out                   | Parameter Modifier             | `int Do(out int value) { value = default; return value; }` <br/> Passes arguments by reference for output only. |
| in                    | Parameter Modifier             | `int Do(in int value) => value;` <br/> Passes arguments by reference as read-only.         |
| params                | Parameter Modifier             | `int Do(params int[] values) => values.Length;` <br/> Allows a variable number of arguments. |
| default                | Parameter Value                | `int Do(int x = default) { return x; }` <br/> Specifies a default value for a parameter.   |
| optional               | Parameter Value                | `int Do(int x = 42) { return x; }` <br/> Declares a parameter with an optional value.      || void                  | Return Type                   | `void Do() {}` <br/> Specifies no return value.                                            |
| `<T>`                 | Generic Type Parameter         | `T Do<T>() => default;` <br/> Declares a generic type parameter.                           |
| where                 | Generic Constraint             | `T Do<T>() where T : class => default;` <br/> Constrains generic type parameters.          |
| `{}` block body       | Body Definition                | `int Do() { return default; }` <br/> Defines the method's block body.                      |
| `=>` expression body  | Body Definition                | `int Do() => default;` <br/> Defines the method's expression body.                         |
| yield                 | Iteration Statement            | `IEnumerable<int> Do() { yield return 1; }` <br/> Produces a value in an iterator method.  |
| return                | Statement                     | `int Do() => 1;` <br/> Exits the method and optionally provides a value.                   |
| throw                 | Statement                     | `int Do() => throw new Exception();` <br/> Signals an error by throwing an exception.      |
| await                 | Statement                     | `async Task<int> Do() => await Task.FromResult(1);` <br/> Awaits an asynchronous operation. |
| ref return            | Return Type                   | `ref int Do(ref int value) => ref value;` <br/> Returns a reference to a variable.         |
| default               | Return Statement              | `int Do() => default;` <br/> Returns the default value for the return type.                |

# Property-specific Terms

In C#, properties and fields are distinct concepts. A **field** is a direct storage mechanism for data, while a **property** provides controlled access to that data through encapsulation. Unlike fields, properties use `get` and `set` accessors, which are essentially methods under the hood. The `get` accessor retrieves the value, and the `set` accessor assigns it, often including logic such as validation or transformation. This design allows properties to appear as simple data members while providing the flexibility and safety of methods. Fields, on the other hand, are accessed directly and do not offer this level of control or extensibility.

| **Keyword/Concept**     | **Formal Name**                 | **Example and Explanation**                                                                 |
|--------------------------|---------------------------------|---------------------------------------------------------------------------------------------|
| public                  | Access Modifier                | `public int MyProperty { get; set; }` <br/> Property accessible from anywhere.             |
| private                 | Access Modifier                | `private int MyProperty { get; set; }` <br/> Property accessible only within the containing class. |
| protected               | Access Modifier                | `protected int MyProperty { get; set; }` <br/> Property accessible in the containing class and derived classes. |
| internal                | Access Modifier                | `internal int MyProperty { get; set; }` <br/> Property accessible within the same assembly.|
| protected internal      | Access Modifier                | `protected internal int MyProperty { get; set; }` <br/> Property accessible in derived classes or within the same assembly. |
| private protected       | Access Modifier                | `private protected int MyProperty { get; set; }` <br/> Property accessible in derived classes within the same assembly. |
| static                  | Modifier                      | `static int MyProperty { get; set; }` <br/> Property belongs to the class, not an instance.|
| virtual                 | Modifier                      | `virtual int MyProperty { get; set; }` <br/> Property can be overridden in derived classes.|
| override                | Modifier                      | `override int MyProperty { get; set; }` <br/> Provides a new implementation for a base class property. |
| sealed                  | Modifier                      | `sealed override int MyProperty { get; set; }` <br/> Prevents further overriding of the property. |
| abstract                | Modifier                      | `abstract int MyProperty { get; set; }` <br/> Declares a property without implementation.  |
| new                     | Modifier                      | `public new int MyProperty { get; set; }` <br/> Hides a base class property with a new one in the derived class. |
| required                | Modifier                      | `required int MyProperty { get; set; }` <br/> Requires the property to be initialized during object creation. |
| init                    | Accessor                      | `int MyProperty { get; init; }` <br/> Allows assignment only during object initialization. |
| auto-prop               | Property Type                 | `int MyProperty { get; set; }` <br/> Declares a property with auto-generated backing field. |
| computed                | Property Type                 | `int MyProperty => _field + 1;` <br/> Defines a property with logic but no backing field.  |
| field                   | Attribute        | `[field: NonSerialized] int MyProperty { get; set; }` <br/> Applies an attribute to the auto-generated backing field. |
| readonly<br/>(concept)      | Accessibility         | `int MyProperty { get; }` <br/> Property can only be read, not set.                       |
| write-only<br/>(concept)    | Accessibility         | `int MyProperty { set { _field = value; } }` <br/> Property can only be written, not read. |
| private read<br/>(concept)  | Accessibility         | `int MyProperty { private get; set; }` <br/> Getter is private, setter is public or internal. |
| public write<br/>(concept)  | Accessibility         | `int MyProperty { get; private set; }` <br/> Setter is private, getter is public or internal. |
| get                     | Accessor                      | `int MyProperty { get { return _field; } }` <br/> Defines the getter for the property.     |
| set                     | Accessor                      | `int MyProperty { get; set { _field = value; } }` <br/> Defines the setter for the property. |

# Event-specific Terms

| **Keyword/Concept**     | **Formal Name**                 | **Example and Explanation**                                                                 |
|--------------------------|---------------------------------|---------------------------------------------------------------------------------------------|
| public                  | Access Modifier                | `public event Action MyEvent;` <br/> Event accessible from anywhere.                       |
| private                 | Access Modifier                | `private event Action MyEvent;` <br/> Event accessible only within the containing class.   |
| protected               | Access Modifier                | `protected event Action MyEvent;` <br/> Event accessible in the class and its derived classes. |
| internal                | Access Modifier                | `internal event Action MyEvent;` <br/> Event accessible within the same assembly.          |
| protected internal      | Access Modifier                | `protected internal event Action MyEvent;` <br/> Event accessible in derived classes or same assembly. |
| private protected       | Access Modifier                | `private protected event Action MyEvent;` <br/> Event accessible in derived classes within the same assembly. |
| static                  | Modifier                      | `static event Action MyEvent;` <br/> Event belongs to the class, not an instance.          |
| virtual                 | Modifier                      | `virtual event Action MyEvent;` <br/> Event can be overridden in derived classes.          |
| override                | Modifier                      | `override event Action MyEvent;` <br/> Provides a new implementation for a base class event. |
| sealed                  | Modifier                      | `sealed override event Action MyEvent;` <br/> Prevents further overriding of the event.    |
| abstract                | Modifier                      | `abstract event Action MyEvent;` <br/> Declares an event without implementation.           |
| new                     | Modifier                      | `public new event Action MyEvent;` <br/> Hides a base class event with a new one in the derived class. |
| add                     | Accessor                      | `event Action MyEvent { add { /* logic */ } remove { } }` <br/> Customizes event subscription. |
| remove                  | Accessor                      | `event Action MyEvent { add { } remove { /* logic */ } }` <br/> Customizes event unsubscription. |
| field                   | Backing Field Attribute        | `[field: NonSerialized] public event Action MyEvent;` <br/> Applies an attribute to the auto-generated backing field. |
| delegate                | Delegate Type                 | `public delegate void MyDelegate(); public event MyDelegate MyEvent;` <br/> Declares a delegate type for the event. |
| multicast               | Event Behavior                | `event Action MyEvent; MyEvent += Handler1; MyEvent += Handler2;` <br/> Supports multiple subscribers. |
| subscribe               | Event Action                  | `MyEvent += Handler;` <br/> Adds a handler to the event.                                    |
| unsubscribe             | Event Action                  | `MyEvent -= Handler;` <br/> Removes a handler from the event.                              |