# Decorator

Decorator - is a structural design pattern that attaches additional responsibilities to an object dynamically. It provides a flexible alternative to subclassing for extending functionality: the object is wrapped into another object with the same interface, so responsibilities can be added and removed at run time, and the object can be wrapped into several decorators one over another, like a garment put on over a body.

This pattern is used when:
- it is necessary to add responsibilities dynamically and transparently to individual objects, without affecting any other objects (only the client that works with the decorated object notices the change)
- extension by inheritance is impractical: each combination of independent options would require a separate subclass, which leads to class explosion - for N independent options 2^N subclasses are needed, while the decorator approach produces N classes that can be freely stacked
- features should be removable or interchangeable at run time: the decorated object can be unwrapped back to the bare component, or restacked with other decorators
- a lot of functionality would otherwise be placed at the top of the class hierarchy and inherited by all subclasses, even the ones that do not need it - with decorators each subclass can get only the features it actually requires.

The pattern operates with four entities:
1. **Component** - defines the interface for objects to which additional responsibilities can be assigned
2. **ConcreteComponent** - the bare object the responsibilities are attached to; it has no knowledge of its decorators
3. **Decorator** - maintains a reference to the wrapped `Component` and defines an interface that matches the `Component` interface; forwards calls to the wrapped object by default
4. **ConcreteDecorator** - adds a particular responsibility: it forwards calls to the wrapped component and additionally supplements (or modifies) the resulting behavior.

## Structure diagram

Since every decorator itself implements the `Component` interface, decorators can be stacked in layers one over another - the wrapped object may be a bare component or an already decorated one.

```mermaid
classDiagram
    direction LR

    class Client

    class PCPart {
        <<interface>>
        +price() int
        +description() str
    }

    class GraphicsCard {
        +price() int
        +description() str
    }

    class PCPartDecorator {
        #part: PCPart
        +price() int
        +description() str
    }

    class LiquidCooling {
        -kit_price: int
        +price() int
        +description() str
    }

    class ExtendedWarranty {
        -years: int
        +price() int
        +description() str
    }

    Client ..> PCPart : uses
    GraphicsCard ..|> PCPart : implements
    PCPartDecorator --> PCPart : wraps
    LiquidCooling --|> PCPartDecorator : extends
    ExtendedWarranty --|> PCPartDecorator : extends
```

## Implementation examples

### Python

The options (decorations) are mixed at run time: only two "adding" classes exist, yet any combination of them is reachable, because every decorator wraps any `PCPart`.

```python
from abc import ABC, abstractmethod


class PCPart(ABC):
    '''Component: interface expected by the client.'''

    @abstractmethod
    def price(self) -> int:
        ...

    @abstractmethod
    def description(self) -> str:
        ...


class GraphicsCard(PCPart):
    '''ConcreteComponent.'''

    def __init__(self, model: str = 'GeForce RTX 5079', base_price: int = 899) -> None:
        self.model = model
        self.base_price = base_price

    def price(self) -> int:
        return self.base_price

    def description(self) -> str:
        return self.model


class Processor(PCPart):
    '''ConcreteComponent: the same decorators work for every part.'''

    def __init__(self, model: str = 'Ryzen 9 9950X', base_price: int = 549) -> None:
        self.model = model
        self.base_price = base_price

    def price(self) -> int:
        return self.base_price

    def description(self) -> str:
        return self.model


class PCPartDecorator(PCPart):
    '''Decorator: holds a reference to the wrapped part and forwards calls to it.'''

    def __init__(self, part: PCPart) -> None:
        self._part = part

    def price(self) -> int:
        return self._part.price()

    def description(self) -> str:
        return self._part.description()


class LiquidCooling(PCPartDecorator):
    '''ConcreteDecorator: adds a liquid cooling kit to the part.'''

    def __init__(self, part: PCPart) -> None:
        super().__init__(part)
        self._kit_price = 149

    def price(self) -> int:
        return self._part.price() + self._kit_price

    def description(self) -> str:
        return self._part.description() + ' with liquid cooling'


class ExtendedWarranty(PCPartDecorator):
    '''ConcreteDecorator: prolongs the warranty (adds a 10% surcharge to the price).'''

    def __init__(self, part: PCPart, years: int = 3) -> None:
        super().__init__(part)
        self._years = years

    def price(self) -> int:
        return round(self._part.price() * 1.1)

    def description(self) -> str:
        return self._part.description() + f' + {self._years} year extended warranty'


def main() -> None:
    order: list[PCPart] = [
        GraphicsCard(),
        LiquidCooling(GraphicsCard()),
        ExtendedWarranty(Processor()),
        ExtendedWarranty(LiquidCooling(GraphicsCard())),
    ]

    for part in order:
        print(f'{part.description()}: ${part.price()}')


if __name__ == '__main__':
    main()
```

Python offers an alternative shorthand: the [built-in function/property decorators](https://docs.python.org/3/glossary.html#term-decorator) use the same wrapping idea, but for code instead of objects.

## Notes

- A decorator keeps the interface of the component and enriches its behavior, unlike the [Adapter](adapter.md), which keeps the behavior of the adaptee and converts its interface; unlike the [Bridge](bridge.md), the decorator wraps in one direction (one-to-one) to modify behavior, while a bridge splits an abstraction and an implementation to let both vary independently.
- The order of stacking matters: in the example above the warranty surcharge is calculated from the already decorated price, so wrapping in a different order changes the result. Inheritance fixes a single combination at compile time, while decorators reorder freely.
- The client code never deals with concrete decorators - it only sees the `Component` interface, so new decorations can be added without touching existing code (the open/closed principle).
