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
