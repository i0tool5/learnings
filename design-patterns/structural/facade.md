# Facade

Facade - is a structural design pattern that provides a single unified interface to a set of interfaces in a subsystem. It hides the complexity of the subsystem behind one simple entry point, so the client does not have to know which classes must be called, in which order, and with which settings. In the physical world this is the "start" button of a computer: the user does not manually short the contacts on the motherboard, starting the processor and POST BIOS process, although the button does exactly that *under the hood*.

This pattern is used when:
- it is necessary to provide a simple interface to a complex subsystem: most designs, when applied, produce more and smaller classes, and a facade can offer a default view that is enough for the majority of clients, while sophisticated clients can still go beyond it
- there are many dependencies between clients and the implementation classes of an abstraction - a facade decouples the subsystem from the clients and from other subsystems, which improves independence and portability
- an entry point should be defined for each level of a layered architecture: subsystems communicate with each other only through their facades, which keeps the layers from leaking into each other
- a legacy or third-party subsystem needs to be hidden behind a stable interface of your own, so its internals can be replaced later without touching the client code.

The pattern operates with three entities:
1. **Facade** - knows which subsystem classes are responsible for a request and delegates the client calls to the appropriate subsystem objects; it does not add new functionality itself
2. **Subsystem classes** - implement the actual functionality and do the work assigned by the facade; they have no knowledge of the facade and keep no reference to it
3. **Client** - communicates with the subsystem through the facade only, so it neither knows nor depends on the subsystem's classes.

## Structure diagram

The facade is a one-way street: the client calls the facade, the facade calls the subsystem. Subsystem classes never reference the facade.

```mermaid
classDiagram
    direction LR

    class Client

    class BenchmarkFacade {
        +run() int
    }

    class PowerSupply {
        +enable() None
        +disable() None
    }

    class Motherboard {
        +post() None
        +mount_drive() None
    }

    class CoolingSystem {
        +start() None
        +stop() None
    }

    class GraphicsCard {
        +run_benchmark() int
    }

    Client ..> BenchmarkFacade : uses
    BenchmarkFacade --> PowerSupply : delegates to
    BenchmarkFacade --> Motherboard : delegates to
    BenchmarkFacade --> CoolingSystem : delegates to
    BenchmarkFacade --> GraphicsCard : delegates to
```

## Implementation examples

### Python

`BenchmarkFacade.run()` hides the whole boot-workload-shutdown sequence: the client gets one method instead of four subsystems that must be driven in the right order.

```python
class PowerSupply:
    '''Subsystem: manages the power rails.'''

    def enable(self) -> None:
        print('PSU: main rail enabled')

    def disable(self) -> None:
        print('PSU: main rail disabled')


class Motherboard:
    '''Subsystem: performs POST and wires up the storage.'''

    def post(self) -> None:
        print('Motherboard: POST passed, CPU and RAM detected')

    def mount_drive(self) -> None:
        print('Motherboard: NVMe drive mounted into the M.2 slot')


class CoolingSystem:
    '''Subsystem: runs the pumps and fans.'''

    def start(self) -> None:
        print('Cooling: pumps and fans started')

    def stop(self) -> None:
        print('Cooling: pumps and fans stopped')


class GraphicsCard:
    '''Subsystem: runs the actual workload.'''

    def __init__(self, model: str = 'GeForce RTX 5079') -> None:
        self.model = model

    def run_benchmark(self) -> int:
        print(f'{self.model}: rendering the benchmark scene')
        return 18432


class BenchmarkFacade:
    '''Facade: one call instead of the correct sequence of subsystem calls.'''

    def __init__(self) -> None:
        self._power = PowerSupply()
        self._motherboard = Motherboard()
        self._cooling = CoolingSystem()
        self._gpu = GraphicsCard()

    def run(self) -> int:
        self._power.enable()
        self._motherboard.post()
        self._motherboard.mount_drive()
        self._cooling.start()

        score = self._gpu.run_benchmark()

        self._cooling.stop()
        self._power.disable()
        return score


def main() -> None:
    facade = BenchmarkFacade()
    score = facade.run()
    print(f'benchmark score: {score}')


if __name__ == '__main__':
    main()
```

## Notes

- A facade defines a **new, simpler interface** over a whole subsystem, while the [Adapter](adapter.md) converts an existing interface into the one a client already expects, and the [Proxy](proxy.md) repeats the interface of a single object. A facade does not add functionality - it only wires existing calls together.
- Unlike the [Mediator](../behavioral/mediator.md), which centralizes communication between colleagues that know about it, the facade is one-way: subsystem classes never know about the facade, and the facade adds no behavior of its own.
- The facade does not forbid direct access to subsystem classes: it only provides a convenient default path for the common case. That is what allows incremental adoption when refactoring a legacy subsystem step by step.
- In day-to-day coding the pattern appears constantly as high-level APIs built over lower-level ones: a service class orchestrating several repositories and clients, an SDK that hides pagination/retries/signing, `subprocess.run()` in Python (and its equivalents in other languages) hiding `fork`/`exec`/`wait`, or a `logging` call that hides handlers, formatters and filters.
- A subsystem may have several facades, and one facade may serve several clients - the pattern scales in both directions.
