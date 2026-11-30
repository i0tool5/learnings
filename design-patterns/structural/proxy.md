# Proxy

Proxy - is a structural design pattern that provides a substitute or placeholder for another object in order to control access to it. The proxy has the same interface as the real object, so the client cannot tell which one it is talking to; the proxy intercepts the calls and decides whether to forward them, create the real object, cache the result or deny access altogether.

This pattern is used when:
- a **remote proxy** should provide a local representative for an object that lives in a different address space (another process, machine or service)
- a **virtual proxy** should create an expensive object on demand, so the cost is paid only when the object is actually needed
- a **protection proxy** should control access to the object, allowing different clients different sets of operations
- a **smart reference** should replace a bare reference and perform additional actions on access: reference counting, locking, caching, loading from disk or copy-on-write.

The pattern operates with four entities:
1. **Subject** - defines a common interface for the `RealSubject` and the `Proxy`, so that a proxy can be used wherever the real subject is expected
2. **RealSubject** - the real object that the proxy represents and controls
3. **Proxy** - maintains a reference that lets it access the `RealSubject`, keeps the same interface as the subject, and adds a level of indirection: access control, lazy creation, caching, logging, and so on
4. **Client** - interacts with the subject; it works with the proxy exactly as it would work with the real object.

## Structure diagram

The client depends only on the `Subject` interface. The proxy implements the same interface and forwards the calls to the real subject, optionally creating it and checking permissions on the way.

```mermaid
classDiagram
    direction LR

    class Client

    class Drive {
        <<interface>>
        +read_block(index: int) str
        +write_block(index: int, data: str) None
    }

    class NVMeDrive {
        +read_block(index: int) str
        +write_block(index: int, data: str) None
    }

    class ProtectedDriveProxy {
        -user: str
        -admins: set
        -drive: NVMeDrive
        +read_block(index: int) str
        +write_block(index: int, data: str) None
    }

    Client ..> Drive : uses
    NVMeDrive ..|> Drive : implements
    ProtectedDriveProxy ..|> Drive : implements
    ProtectedDriveProxy --> NVMeDrive : controls access to
```

## Implementation examples

### Python

This example combines two proxy roles: the proxy checks permissions (**protection proxy**) and opens the real drive only on the first operation (**virtual proxy**).

```python
from abc import ABC, abstractmethod
from typing import Optional


class Drive(ABC):
    '''Subject: common interface of the real drive and its proxy.'''

    @abstractmethod
    def read_block(self, index: int) -> str:
        ...

    @abstractmethod
    def write_block(self, index: int, data: str) -> None:
        ...


class NVMeDrive(Drive):
    '''RealSubject: the real object the proxy stands in for.'''

    def __init__(self, model: str = '990 PRO') -> None:
        self.model = model
        self._blocks: dict[int, str] = {}

    def read_block(self, index: int) -> str:
        return self._blocks.get(index, '')

    def write_block(self, index: int, data: str) -> None:
        self._blocks[index] = data


class ProtectedDriveProxy(Drive):
    '''Protection + virtual proxy over NVMeDrive.'''

    def __init__(self, user: str, admins: set[str]) -> None:
        self._user = user
        self._admins = admins
        self._drive: Optional[NVMeDrive] = None

    def _check_access(self) -> None:
        if self._user not in self._admins:
            raise PermissionError(f'{self._user} is not allowed to access the drive')

    def _get_drive(self) -> NVMeDrive:
        if self._drive is None:
            print(f'{self._user}: connecting to the drive for the first time')
            self._drive = NVMeDrive()
        return self._drive

    def read_block(self, index: int) -> str:
        self._check_access()
        return self._get_drive().read_block(index)

    def write_block(self, index: int, data: str) -> None:
        self._check_access()
        self._get_drive().write_block(index, data)


def main() -> None:
    admins = {'root'}

    admin_drive = ProtectedDriveProxy(user='root', admins=admins)
    guest_drive = ProtectedDriveProxy(user='guest', admins=admins)

    admin_drive.write_block(0, 'bootloader')
    print(f'block 0: {admin_drive.read_block(0)}')

    try:
        guest_drive.read_block(0)
    except PermissionError as error:
        print(f'access denied: {error}')


if __name__ == '__main__':
    main()
```

## Notes

- A proxy keeps the same interface as the subject and interposes itself between the client and the real object, while the [Adapter](adapter.md) converts an incompatible interface and the [Decorator](decorator.md) extends behavior. A protection proxy can even be implemented exactly like a decorator - the difference is the intent: the decorator adds responsibilities, the proxy controls access, and it often creates and owns the real subject itself.
- Unlike the [Facade](facade.md), which simplifies a whole subsystem behind a new interface, a proxy repeats the interface of a single object and adds no new operations.
- In day-to-day coding the pattern hides inside infrastructure: reverse proxies such as nginx, CDNs, HTTP caches, VPNs, lazy loading of ORM relations, AOP-based transactional methods in Java, and memoization wrappers around expensive functions.
- Proxy variants differ only in the reason for the indirection - remote, virtual, protection and smart reference - so the same structure covers all of them.
