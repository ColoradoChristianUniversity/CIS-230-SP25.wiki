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
