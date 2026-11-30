# Bridge

Bridge - is a structural design pattern that decouples an abstraction from its implementation so that the two can vary independently. It structures code into two parts — an abstraction layer and an implementation layer - so different implementations can be used without changing the abstraction. Instead of inheriting the implementation, the abstraction holds a reference to an implementor object, which allows both class hierarchies to grow separately.

This pattern is used when:
- it is necessary to avoid a permanent binding between an abstraction and its implementation
- both the abstractions and their implementations should be extensible by subclassing. In this case, the bridge pattern allows to combine different abstractions and implementations and modify them independently
- changes in the implementation of an abstraction should not affect clients, so their code should not have to be recompiled
- you have a proliferation of classes caused by a need to combine several independent dimensions (for example, a *type* and a *vendor*)

The pattern operates with four entities:
1. **Abstraction** - defines the abstraction's interface and stores a reference to an *Implementor*
2. **RefinedAbstraction** - extends the interface defined by *Abstraction*
3. **Implementor** - defines the interface for implementation classes; it does not have to match the *Abstraction* interface
4. **ConcreteImplementor** - implements the *Implementor* interface

## Structure diagram

The abstraction hierarchy and the implementation hierarchy are connected by a reference, so each can be extended independently.

```mermaid
classDiagram
    direction LR

    class Client

    class Abstraction {
        #implementor: Implementor
        +run_benchmark() None
        +show_power_draw() None
    }

    class RefinedAbstraction {
        +run_benchmark() None
    }

    class Implementor {
        <<interface>>
        +render_frame(scene: str) None
        +power_consumption() int
    }

    class ConcreteImplementor {
        +render_frame(scene: str) None
        +power_consumption() int
    }

    Client ..> Abstraction : uses
    RefinedAbstraction --|> Abstraction : extends
    Abstraction --> Implementor : delegates to
    ConcreteImplementor ..|> Implementor : implements
```

## Implementations

### Python

```python
from abc import ABC, abstractmethod


class GPU(ABC):
    '''Implementor: defines low-level graphics operations.'''

    @abstractmethod
    def render_frame(self, scene: str) -> None:
        ...

    @abstractmethod
    def power_consumption(self) -> int:
        ...


class NvidiaGPU(GPU):
    '''ConcreteImplementor.'''

    def render_frame(self, scene: str) -> None:
        print(f'NVIDIA GPU renders "{scene}" with DLSS')

    def power_consumption(self) -> int:
        return 250


class AMDGPU(GPU):
    '''ConcreteImplementor.'''

    def render_frame(self, scene: str) -> None:
        print(f'AMD GPU renders "{scene}" with FSR')

    def power_consumption(self) -> int:
        return 220


class Computer(ABC):
    '''Abstraction: holds a reference to an implementor.'''

    def __init__(self, gpu: GPU) -> None:
        self._gpu = gpu

    @abstractmethod
    def run_benchmark(self) -> None:
        ...

    def show_power_draw(self) -> None:
        print(f'GPU power draw: {self._gpu.power_consumption()} W')


class GamingPC(Computer):
    '''RefinedAbstraction.'''

    def run_benchmark(self) -> None:
        print('Gaming PC benchmark:')
        self._gpu.render_frame('open world')


class WorkstationPC(Computer):
    '''RefinedAbstraction.'''

    def run_benchmark(self) -> None:
        print('Workstation benchmark:')
        self._gpu.render_frame('3D scene')


def main() -> None:
    computers: list[Computer] = [
        GamingPC(NvidiaGPU()),
        GamingPC(AMDGPU()),
        WorkstationPC(NvidiaGPU()),
    ]

    for computer in computers:
        computer.run_benchmark()
        computer.show_power_draw()


if __name__ == '__main__':
    main()
```
