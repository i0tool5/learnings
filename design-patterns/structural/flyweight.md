# Flyweight

Flyweight - is a structural design pattern that uses sharing to support large numbers of fine-grained objects efficiently. The state of an object is split into two parts: the **intrinsic** state is constant, stored inside the shared flyweight and used by all of its clients; the **extrinsic** state depends on the context, is not stored in the flyweight, and is passed in by the client on every call.

This pattern is used when:
- an application uses a large number of objects
- memory costs are high because of the sheer quantity of objects
- most of the object state can be moved out of the object and computed or passed in from the outside
- many groups of objects can be replaced by a few shared objects once their extrinsic state is removed
- the application does not depend on object identity: shared flyweights are the same instance for the same key, so they cannot be used to distinguish one logical object from another.

The pattern operates with four entities:
1. **Flyweight** - the interface through which flyweights receive and act on extrinsic state
2. **ConcreteFlyweight** - implements the `Flyweight` interface and stores the intrinsic state; it must be shareable
3. **FlyweightFactory** - creates and manages flyweights, ensuring that they are shared: for each intrinsic state it returns an existing instance from the pool or creates a new one
4. **Client** - keeps references to flyweights and computes or stores the extrinsic state, passing it to the flyweight whenever an operation is invoked.

## Structure diagram

The factory is the only place where flyweights are created. Every server instance keeps just a reference to one of the few shared models, while its unique data (hostname, rack) stays outside.

```mermaid
classDiagram
    direction LR

    class Client

    class ServerModel {
        -name: str
        -cores: int
        -ram_gb: int
        +specs() str
    }

    class ServerModelFactory {
        -_models: dict
        +get_model(name: str, cores: int, ram_gb: int) ServerModel
        +created: int
    }

    class ServerInstance {
        -hostname: str
        -rack: str
        -model: ServerModel
        +describe() str
    }

    Client ..> ServerModelFactory : uses
    ServerModelFactory --> ServerModel : creates and shares
    ServerInstance --> ServerModel : refers to
```

## Implementation examples

### Python

Six servers are represented by only two shared `ServerModel` objects: the intrinsic state (cores, RAM) lives in the flyweight, while the extrinsic state (hostname, rack) is kept by the client objects.

```python
class ServerModel:
    '''ConcreteFlyweight: the shared, intrinsic state.'''

    def __init__(self, name: str, cores: int, ram_gb: int) -> None:
        self.name = name
        self.cores = cores
        self.ram_gb = ram_gb

    def specs(self) -> str:
        return f'{self.name}: {self.cores} cores, {self.ram_gb} GB RAM'


class ServerModelFactory:
    '''FlyweightFactory: one shared instance per model name.'''

    def __init__(self) -> None:
        self._models: dict[str, ServerModel] = {}

    def get_model(self, name: str, cores: int, ram_gb: int) -> ServerModel:
        if name not in self._models:
            self._models[name] = ServerModel(name, cores, ram_gb)
        return self._models[name]

    @property
    def created(self) -> int:
        return len(self._models)


class ServerInstance:
    '''Client-side object: extrinsic state plus a reference to the flyweight.'''

    def __init__(self, hostname: str, rack: str, model: ServerModel) -> None:
        self.hostname = hostname
        self.rack = rack
        self.model = model

    def describe(self) -> str:
        return f'{self.hostname} in {self.rack} -> {self.model.specs()}'


def main() -> None:
    factory = ServerModelFactory()
    servers: list[ServerInstance] = []

    for i in range(1, 5):
        model = factory.get_model('Dell R760', cores=32, ram_gb=512)
        servers.append(ServerInstance(hostname=f'web-{i}', rack='rack-a', model=model))

    for i in range(1, 3):
        model = factory.get_model('Dell R660', cores=16, ram_gb=256)
        servers.append(ServerInstance(hostname=f'db-{i}', rack='rack-b', model=model))

    for server in servers:
        print(server.describe())

    print(f'shared models created: {factory.created}, servers: {len(servers)}')


if __name__ == '__main__':
    main()
```

## Notes

- The split between intrinsic and extrinsic state is the whole point: the flyweight keeps only what is common to all logically distinct objects and must be immutable, while everything unique lives in the client-side objects.
- Client code must not compare flyweights by identity to tell logical objects apart - two different servers may share the exact same `ServerModel` instance. Identity is only useful for deduplication.
- The factory is essentially a cache keyed by the intrinsic state. In day-to-day code the same idea appears as shared immutable configuration objects, interned strings and small integers in Python, dictionaries of shared domain objects, and shared textures or meshes in games.
- A flyweight is not a [Singleton](../creational/singleton.md): a singleton restricts a class to exactly one instance, while a flyweight keeps one instance *per distinct intrinsic state* and allows many of them.
- GoF also allows *unshared concrete flyweights*: not every object in the hierarchy has to be shared, because the `Flyweight` interface enables sharing without forcing it (for example, the nodes of a document tree whose children differ per instance).
- The pattern pays off only when there are many objects and the intrinsic state dominates their memory footprint; otherwise the extra indirection and the factory lookup cost more than they save.
