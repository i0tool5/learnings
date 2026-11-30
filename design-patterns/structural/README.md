# Structural patterns

**Structural patterns** describe how classes and objects are combined into larger structures. Class-level patterns use inheritance to compose classes into a hierarchy, while object-level patterns use composition - connecting one object to another in order to organize more complex structures.

Structural patterns prove to be especially helpful when the construction needs to be changed without affecting client code: they allow replacing implementations, adding new responsibilities, or adapting existing interfaces without modifying source code of the wrapped classes.

---

***Class-level patterns*** compose classes and their subclasses. Such relationships are expressed through class inheritance and implementation. Here the base class defines the interface, and subclasses define the implementation.

> Only the class form of "*Adapter*" belongs to class-level patterns.

---

***Object-level patterns*** describe structural relations between objects. Such relations are expressed by connections - **association**, **aggregation** and **composition**: one object keeps a reference to another and delegates part of its work to it.

> All structural patterns are object-level patterns except the class form of "*Adapter*": *Adapter (object form)*, *Bridge*, *Composite*, *Decorator*, *Facade*, *Flyweight* and *Proxy* rely on the composition of objects rather than on inheritance.

## List of Structural patterns

- [**Adapter**](adapter.md)
- [**Bridge**](bridge.md)
- [**Composite**](composite.md)
- [**Decorator**](decorator.md)
- [**Facade**](facade.md)
- [**Flyweight**](flyweight.md)
- [**Proxy**](proxy.md)
