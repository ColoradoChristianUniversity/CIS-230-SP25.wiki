Naming conventions in C# and other languages go beyond ensuring consistent and readable code; they provide critical context and meaning. By following conventions like PascalCase for public members or camelCase for private fields, developers can instantly identify the scope and visibility of a member, as well as its intended ownership. Prefixes like `I` for interfaces or `_` for private fields help convey type and usage at a glance, reducing ambiguity and improving maintainability. Naming conventions act as a shared language within a codebase, offering subtle cues about the role and behavior of code elements, making it easier to navigate, understand, and extend.

## Formats

| **Casing Type**  | **Description**                | **Example**                     |
|-------------------|--------------------------------|----------------------------------|
| **PascalCase**    | First letter of each word is capitalized. | `MyClass`, `MyProperty`, `DoSomething` |
| **camelCase**     | First letter is lowercase; subsequent words are capitalized. | `myField`, `localVar`, `myParam` |
| **snake_case**    | Words are separated by underscores and all lowercase. | `my_field`, `local_var`, `my_param` |
| **UPPER_CASE**    | All letters are uppercase, with words separated by underscores. | `MY_CONSTANT`, `MY_EVENT`       |
| **kebab-case**    | Words are lowercase and separated by hyphens (not common in C#). | `my-variable`                   |

## Applications

| **Type**         | **C#**                          | **Python**                      | **JavaScript**                 | **Java**                      | **C++**                      |
|-------------------|----------------------------------|----------------------------------|---------------------------------|--------------------------------|------------------------------|
| **Class**         | PascalCase <br/> `class MyClass { }` | snake_case <br/> `class my_class:` | PascalCase <br/> `class MyClass {}` | PascalCase <br/> `class MyClass {}` | PascalCase <br/> `class MyClass {}` |
| **Interface**     | PascalCase, `I` prefix <br/> `interface IMyInterface { }` | -                              | -                             | PascalCase <br/> `interface MyInterface {}` | PascalCase <br/> `class IMyInterface {}` |
| **Property**      | PascalCase <br/> `public int MyProperty { get; set; }` | snake_case <br/> `my_property = 1` | camelCase <br/> `myProperty = 1;` | camelCase <br/> `private int myProperty;` | camelCase <br/> `int myProperty;` |
| **Method**        | PascalCase <br/> `void DoSomething() { }` | snake_case <br/> `def do_something():` | camelCase <br/> `function doSomething() {}` | camelCase <br/> `void doSomething() { }` | camelCase <br/> `void doSomething() { }` |
| **Event**         | PascalCase <br/> `public event EventHandler MyEvent;` | snake_case <br/> `my_event = Event()` | camelCase <br/> `this.onMyEvent = handler;` | camelCase <br/> `private void myEventHandler() { }` | camelCase <br/> `void myEventHandler() { }` |
| **Field (public)** | PascalCase <br/> `public int MyField;` | snake_case <br/> `my_field = 1` | camelCase <br/> `this.myField = 1;` | camelCase <br/> `public int myField;` | camelCase <br/> `int myField;` |
| **Field (private)**| camelCase with `_` prefix <br/> `private int _myField;` | snake_case with `_` prefix <br/> `self._my_field = 1` | camelCase with `_` prefix <br/> `this._myField = 1;` | camelCase <br/> `private int myField;` | camelCase with `_` prefix <br/> `int _myField;` |
| **Parameter**     | camelCase <br/> `void DoSomething(int myParam) { }` | snake_case <br/> `def do_something(my_param):` | camelCase <br/> `function doSomething(myParam) {}` | camelCase <br/> `void doSomething(int myParam) { }` | camelCase <br/> `void doSomething(int myParam) { }` |
| **Local Variable**| camelCase <br/> `int localVar = 0;` | snake_case <br/> `local_var = 0` | camelCase <br/> `let localVar = 0;` | camelCase <br/> `int localVar = 0;` | camelCase <br/> `int localVar = 0;` |
| **Constant**      | PascalCase <br/> `const int MyConstant = 42;` | UPPER_CASE <br/> `MY_CONSTANT = 42` | UPPER_CASE <br/> `const MY_CONSTANT = 42;` | UPPER_CASE <br/> `static final int MY_CONSTANT = 42;` | UPPER_CASE <br/> `const int MY_CONSTANT = 42;` |
| **Enum**          | PascalCase <br/> `enum Color { Red, Green }` | snake_case or UPPER_CASE <br/> `class Color(Enum): RED = 1` | PascalCase or camelCase <br/> `const Color = { RED: 1, GREEN: 2 };` | PascalCase <br/> `enum Color { RED, GREEN }` | PascalCase <br/> `enum Color { RED, GREEN };` |