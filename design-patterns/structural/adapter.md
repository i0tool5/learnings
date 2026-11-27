# Adapter

Adapter - is a structural design pattern that converts one interface into another interface that a client expects. It allows classes with incompatible interfaces to work together without changing their source code, just like a physical power adapter plugs a device from one country into an outlet of another.

There are two forms of the pattern:
- **Class adapter** uses multiple inheritance to adapt one interface to another.
- **Object adapter** uses composition of objects.

This pattern is used when:
- it is necessary to use existing class, but its interface does not meet requirements or is incompatible with client
- it is necessary to create a reusable class that must interact with classes—either unknown beforehand or unrelated—that have incompatible interfaces
- it is necessary to use several existing subclasses, but adapting their interfaces by creating new subclasses for each one is impractical. In this case, an object adapter can adapt the interface of their common parent class (applicable only to object adapters).

The pattern operates with four entities:
1. **Adapter** - adapts `Adaptee` interface to the `Target` interface
0. **Adaptee** - defines an existing interface that requires adaptation
0. **Target interface** - defines a domain-specific interface used by the Client
0. **Client** - interacts with objects that satisfy the Target interface.

## Structure diagram

Object adapter form (composition). For the class adapter form, `Adapter` inherits from both `Target` and `Adaptee` instead of holding a reference to `Adaptee`.

```mermaid
classDiagram
    direction LR

    class Client

    class Target {
        <<interface>>
        +install() None
        +run_diagnostics() bool
    }

    class Adapter {
        -adaptee: Adaptee
        +install() None
        +run_diagnostics() bool
    }

    class Adaptee {
        +plug_into_pci_slot() None
        +vram_check() int
    }

    Client ..> Target : uses
    Adapter ..|> Target : implements
    Adapter --> Adaptee : wraps
```

## Implementation examples

### Python

Object adapter form. The `Computer` (client) works only with the `Component` interface, while the third-party `GraphicsCard` and `NVMeDrive` classes have incompatible interfaces and are wrapped by adapters.

```python
from abc import ABC, abstractmethod


class Component(ABC):
    '''Target interface expected by the client.'''

    @abstractmethod
    def install(self) -> None:
        ...

    @abstractmethod
    def run_diagnostics(self) -> bool:
        ...


class GraphicsCard:
    '''Adaptee: existing third-party class with incompatible interface.'''

    def __init__(self, model: str, vram_mb: int) -> None:
        self.model = model
        self.vram_mb = vram_mb

    def plug_into_pci_slot(self) -> None:
        print(f'{self.model} is plugged into the PCI-E x16 slot')

    def vram_check(self) -> int:
        print(f'{self.model}: checking {self.vram_mb} MB of VRAM')
        return self.vram_mb


class NVMeDrive:
    '''Adaptee: another existing class that needs adaptation.'''

    def __init__(self, model: str) -> None:
        self.model = model

    def mount_to_m2_slot(self) -> None:
        print(f'{self.model} is mounted into the M.2 slot')

    def smart_status(self) -> bool:
        print(f'{self.model}: running SMART self-test')
        return True


class GraphicsCardAdapter(Component):
    '''Object adapter: wraps GraphicsCard via composition.'''

    def __init__(self, gpu: GraphicsCard) -> None:
        self._gpu = gpu

    def install(self) -> None:
        self._gpu.plug_into_pci_slot()

    def run_diagnostics(self) -> bool:
        return self._gpu.vram_check() > 0


class NVMeDriveAdapter(Component):
    '''Object adapter: wraps NVMeDrive via composition.'''

    def __init__(self, drive: NVMeDrive) -> None:
        self._drive = drive

    def install(self) -> None:
        self._drive.mount_to_m2_slot()

    def run_diagnostics(self) -> bool:
        return self._drive.smart_status()


class Computer:
    '''Client: depends only on the Target interface.'''

    def __init__(self) -> None:
        self.__components: list[Component] = []

    def add_component(self, component: Component) -> None:
        self.__components.append(component)

    def boot(self) -> None:
        for component in self.__components:
            component.install()
            if not component.run_diagnostics():
                raise RuntimeError('boot aborted: component diagnostics failed')
        print('All components passed diagnostics, boot successful')


def main() -> None:
    computer = Computer()

    gpu = GraphicsCard(model='GeForce RTX 5070', vram_mb=12288)
    drive = NVMeDrive(model='990 PRO')

    computer.add_component(GraphicsCardAdapter(gpu))
    computer.add_component(NVMeDriveAdapter(drive))

    computer.boot()


if __name__ == '__main__':
    main()
```

The same adaptation done through **multiple inheritance**: the adapter inherits both the `Adaptee` and the `Target` interface, so adaptee methods are reachable directly through `self`. Continuing the example above:

```python
class GraphicsCardClassAdapter(GraphicsCard, Component):
    '''Class adapter: adapts GraphicsCard using multiple inheritance.'''

    def install(self) -> None:
        self.plug_into_pci_slot()

    def run_diagnostics(self) -> bool:
        return self.vram_check() > 0


def main() -> None:
    computer = Computer()
    computer.add_component(GraphicsCardClassAdapter(model='GeForce RTX 5070', vram_mb=12288))
    computer.boot()


if __name__ == '__main__':
    main()
```

## Notes

- An object adapter can adapt a whole family of `Adaptee` subclasses, because it references the adaptee through the base class, while a class adapter is limited to the concrete class it inherits from.
- A class adapter can override parts of the adaptee behavior, an object adapter cannot - it has to delegate to the adaptee object.
- Python supports both forms, but the object adapter (composition) is the idiomatic choice, since it is more flexible and does not rely on multiple inheritance.
