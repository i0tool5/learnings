# Composite

Composite - is a structural design pattern that composes objects into tree structures to represent part-whole hierarchies. It lets clients treat individual objects and compositions of objects uniformly: a single part and a box of parts are accessed through the same interface, and a composite recursively delegates the work to its children. In the physical world this is a PC order: a graphics card is a single part, a bundle is a box of parts, and a box of boxes is still just "a box with a price".

This pattern is used when:
- it is necessary to represent a part-whole hierarchy of objects
- clients should be able to ignore the difference between single objects and their compositions, working with both through one interface
- the structure is naturally recursive or tree-shaped: UI widget trees, file systems, expression trees, menu hierarchies, document layouts, organization charts
- new kinds of components should be addable without changing the client code, since the client depends only on the `Component` interface.

The pattern operates with four entities:
1. **Component** - declares the interface for all objects in the composition and, optionally, default behavior common to all classes; may declare operations for accessing and managing children
2. **Leaf** - a primitive object without children; defines the behavior for the elementary case
3. **Composite** - stores child components and defines behavior for components that have children; implements child-related operations and recursion over the children
4. **Client** - manipulates the objects through the `Component` interface and never knows whether it deals with a leaf or with a composite.

## Structure diagram

Both the leaf and the composite implement the same interface, so the tree can be nested to any depth and traversed by a single recursive call.

```mermaid
classDiagram
    direction LR

    class Client

    class Hardware {
        <<interface>>
        +price() int
        +description() str
    }

    class GraphicsCard {
        +price() int
        +description() str
    }

    class Processor {
        +price() int
        +description() str
    }

    class Bundle {
        -name: str
        -items: list
        +add(item: Hardware) None
        +remove(item: Hardware) None
        +price() int
        +description() str
    }

    Client ..> Hardware : uses
    GraphicsCard ..|> Hardware : implements
    Processor ..|> Hardware : implements
    Bundle ..|> Hardware : implements
    Bundle o-- Hardware : contains
```

## Implementation examples

### Python

`Bundle` is both a `Hardware` and a container of `Hardware`, so bundles can be nested freely: the price and the description of the whole tree are computed by the same recursive calls.

```python
from abc import ABC, abstractmethod


class Hardware(ABC):
    '''Component: common interface for single parts and bundles.'''

    @abstractmethod
    def price(self) -> int:
        ...

    @abstractmethod
    def description(self) -> str:
        ...


class GraphicsCard(Hardware):
    '''Leaf.'''

    def __init__(self, model: str = 'GeForce RTX 5070', base_price: int = 899) -> None:
        self.model = model
        self.base_price = base_price

    def price(self) -> int:
        return self.base_price

    def description(self) -> str:
        return self.model


class Processor(Hardware):
    '''Leaf.'''

    def __init__(self, model: str = 'Ryzen 9 9950X', base_price: int = 549) -> None:
        self.model = model
        self.base_price = base_price

    def price(self) -> int:
        return self.base_price

    def description(self) -> str:
        return self.model


class Drive(Hardware):
    '''Leaf.'''

    def __init__(self, model: str = '990 PRO 4TB', base_price: int = 349) -> None:
        self.model = model
        self.base_price = base_price

    def price(self) -> int:
        return self.base_price

    def description(self) -> str:
        return self.model


class Bundle(Hardware):
    '''Composite: a group of parts and other bundles.'''

    def __init__(self, name: str) -> None:
        self.name = name
        self._items: list[Hardware] = []

    def add(self, item: Hardware) -> None:
        self._items.append(item)

    def remove(self, item: Hardware) -> None:
        self._items.remove(item)

    def price(self) -> int:
        return sum(item.price() for item in self._items)

    def description(self) -> str:
        inner = ', '.join(item.description() for item in self._items)
        return f'{self.name} ({inner})'


def main() -> None:
    performance = Bundle('Performance')
    performance.add(GraphicsCard())
    performance.add(Processor())

    storage = Bundle('Storage')
    storage.add(Drive())
    storage.add(Drive())

    pc = Bundle('Gaming PC')
    pc.add(performance)
    pc.add(storage)

    print(pc.description())
    print(f'Total: ${pc.price()}')


if __name__ == '__main__':
    main()
```

## Notes

- The client never distinguishes leaves from composites: `price()` and `description()` are called the same way on both, and the composite takes care of recursion. This is what GoF calls treating "individual objects and compositions uniformly".
- The child management operations (`add`/`remove`) sit on the `Composite` only, which is the safe variant. The alternative is to declare them on `Component` for full transparency - but then every leaf must implement empty or failing methods, and the client still has to be careful.
- The [Decorator](decorator.md) has the same recursive structure, but wraps exactly one child and enriches behavior, while the composite aggregates many children and computes a combined result; a decorator can be seen as a degenerate composite with a single child.
- In day-to-day coding the pattern appears wherever there is a tree: UI widget hierarchies, file systems (`File`/`Directory`), DOM nodes, arithmetic expressions (see the [Interpreter](../behavioral/interpreter.md)), menu items with submenus, and infrastructure definitions such as AWS CDK constructs.
- Guard against cycles and unintended duplicates when children are managed externally: adding a composite into itself makes every recursive operation loop forever.
