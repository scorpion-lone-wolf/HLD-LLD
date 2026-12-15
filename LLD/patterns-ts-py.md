# Design Patterns Reference: TypeScript & Python

> **Tutor:** this is the *answer key*. Show a snippet only **after** the learner has attempted the
> pattern (Gate G3) or explicitly asks after 3 hint levels. Then compare their version with this one.
> All snippets are minimal and runnable (TS strict mode; Python 3.11+).

Quick map: what changes → which pattern
| What varies / problem | Pattern |
|---|---|
| An algorithm (pricing, split, allocation) | Strategy |
| Behaviour depends on internal state | State |
| Many objects react to an event | Observer |
| Object creation by type/config | Factory / Registry |
| Many optional params, validated object | Builder |
| Incompatible third-party API | Adapter |
| Add responsibilities by wrapping | Decorator |
| Control access / lazy / cache | Proxy |
| Simple front door to subsystem | Facade |
| Request passes through handlers | Chain of Responsibility |
| Actions as objects, undo/queue | Command |
| Fixed algorithm skeleton, variable steps | Template Method |
| Tree of part-whole | Composite |

---

## 1. Strategy

**TypeScript**
```ts
interface PricingStrategy { price(hours: number): number; }

class HourlyPricing implements PricingStrategy {
  constructor(private readonly ratePerHour: number) {}
  price(hours: number): number { return Math.ceil(hours) * this.ratePerHour; }
}
class FlatPricing implements PricingStrategy {
  constructor(private readonly flat: number) {}
  price(_hours: number): number { return this.flat; }
}

class FeeCalculator {
  constructor(private strategy: PricingStrategy) {}
  setStrategy(s: PricingStrategy): void { this.strategy = s; }
  calculate(hours: number): number { return this.strategy.price(hours); }
}

const calc = new FeeCalculator(new HourlyPricing(40));
console.log(calc.calculate(2.5)); // 120
calc.setStrategy(new FlatPricing(100));
console.log(calc.calculate(2.5)); // 100
```

**Python**
```python
from typing import Protocol
import math

class PricingStrategy(Protocol):
    def price(self, hours: float) -> int: ...

class HourlyPricing:
    def __init__(self, rate_per_hour: int) -> None:
        self._rate = rate_per_hour
    def price(self, hours: float) -> int:
        return math.ceil(hours) * self._rate

class FlatPricing:
    def __init__(self, flat: int) -> None:
        self._flat = flat
    def price(self, hours: float) -> int:
        return self._flat

class FeeCalculator:
    def __init__(self, strategy: PricingStrategy) -> None:
        self._strategy = strategy
    def set_strategy(self, s: PricingStrategy) -> None:
        self._strategy = s
    def calculate(self, hours: float) -> int:
        return self._strategy.price(hours)

calc = FeeCalculator(HourlyPricing(40))
print(calc.calculate(2.5))  # 120
calc.set_strategy(FlatPricing(100))
print(calc.calculate(2.5))  # 100
```
*Idiom note:* Python can also pass a plain function as the strategy (`Callable[[float], int]`). Mention it.

---

## 2. Observer

**TypeScript**
```ts
type Listener<T> = (event: T) => void;

class EventBus<T> {
  private listeners = new Set<Listener<T>>();
  subscribe(l: Listener<T>): () => void {
    this.listeners.add(l);
    return () => { this.listeners.delete(l); }; // unsubscribe to avoid leaks
  }
  publish(event: T): void { for (const l of this.listeners) l(event); }
}

type SpotEvent = { floor: number; free: number };
const bus = new EventBus<SpotEvent>();
const unsubscribe = bus.subscribe(e => console.log(`Floor ${e.floor}: ${e.free} free`));
bus.publish({ floor: 1, free: 12 });
unsubscribe();
```

**Python**
```python
from dataclasses import dataclass
from typing import Callable, Generic, TypeVar

T = TypeVar("T")

class EventBus(Generic[T]):
    def __init__(self) -> None:
        self._listeners: list[Callable[[T], None]] = []
    def subscribe(self, listener: Callable[[T], None]) -> Callable[[], None]:
        self._listeners.append(listener)
        return lambda: self._listeners.remove(listener)
    def publish(self, event: T) -> None:
        for listener in list(self._listeners):
            listener(event)

@dataclass(frozen=True)
class SpotEvent:
    floor: int
    free: int

bus: EventBus[SpotEvent] = EventBus()
unsubscribe = bus.subscribe(lambda e: print(f"Floor {e.floor}: {e.free} free"))
bus.publish(SpotEvent(1, 12))
unsubscribe()
```

---

## 3. State (Vending machine)

**TypeScript**
```ts
interface VendingState {
  insertCoin(m: VendingMachine, amount: number): void;
  select(m: VendingMachine, price: number): void;
}

class IdleState implements VendingState {
  insertCoin(m: VendingMachine, amount: number) { m.balance += amount; m.setState(new HasMoneyState()); }
  select() { throw new Error("Insert money first"); }
}
class HasMoneyState implements VendingState {
  insertCoin(m: VendingMachine, amount: number) { m.balance += amount; }
  select(m: VendingMachine, price: number) {
    if (m.balance < price) throw new Error("Insufficient balance");
    const change = m.balance - price;
    m.balance = 0;
    console.log(`Dispensed. Change: ${change}`);
    m.setState(new IdleState());
  }
}

class VendingMachine {
  balance = 0;
  private state: VendingState = new IdleState();
  setState(s: VendingState) { this.state = s; }
  insertCoin(amount: number) { this.state.insertCoin(this, amount); }
  select(price: number) { this.state.select(this, price); }
}

const vm = new VendingMachine();
vm.insertCoin(50);
vm.select(30); // Dispensed. Change: 20
```

**Python**
```python
from abc import ABC, abstractmethod

class VendingState(ABC):
    @abstractmethod
    def insert_coin(self, m: "VendingMachine", amount: int) -> None: ...
    @abstractmethod
    def select(self, m: "VendingMachine", price: int) -> None: ...

class IdleState(VendingState):
    def insert_coin(self, m: "VendingMachine", amount: int) -> None:
        m.balance += amount
        m.state = HasMoneyState()
    def select(self, m: "VendingMachine", price: int) -> None:
        raise RuntimeError("Insert money first")

class HasMoneyState(VendingState):
    def insert_coin(self, m: "VendingMachine", amount: int) -> None:
        m.balance += amount
    def select(self, m: "VendingMachine", price: int) -> None:
        if m.balance < price:
            raise RuntimeError("Insufficient balance")
        change, m.balance = m.balance - price, 0
        print(f"Dispensed. Change: {change}")
        m.state = IdleState()

class VendingMachine:
    def __init__(self) -> None:
        self.balance = 0
        self.state: VendingState = IdleState()
    def insert_coin(self, amount: int) -> None:
        self.state.insert_coin(self, amount)
    def select(self, price: int) -> None:
        self.state.select(self, price)

vm = VendingMachine()
vm.insert_coin(50)
vm.select(30)  # Dispensed. Change: 20
```
*Strategy vs State:* in Strategy the **client** picks the algorithm; in State the **object itself** switches as it changes.

---

## 4. Factory with registry (Open/Closed friendly)

**TypeScript**
```ts
interface Vehicle { readonly wheels: number; describe(): string; }
class Car implements Vehicle { readonly wheels = 4; describe() { return "Car"; } }
class Bike implements Vehicle { readonly wheels = 2; describe() { return "Bike"; } }

class VehicleFactory {
  private static registry = new Map<string, () => Vehicle>();
  static register(type: string, creator: () => Vehicle) { this.registry.set(type, creator); }
  static create(type: string): Vehicle {
    const creator = this.registry.get(type);
    if (!creator) throw new Error(`Unknown vehicle type: ${type}`);
    return creator();
  }
}
VehicleFactory.register("CAR", () => new Car());
VehicleFactory.register("BIKE", () => new Bike());
console.log(VehicleFactory.create("CAR").describe());
```

**Python**
```python
from typing import Callable, Protocol

class Vehicle(Protocol):
    wheels: int
    def describe(self) -> str: ...

class Car:
    wheels = 4
    def describe(self) -> str: return "Car"

class Bike:
    wheels = 2
    def describe(self) -> str: return "Bike"

_registry: dict[str, Callable[[], Vehicle]] = {}

def register(vehicle_type: str, creator: Callable[[], Vehicle]) -> None:
    _registry[vehicle_type] = creator

def create(vehicle_type: str) -> Vehicle:
    try:
        return _registry[vehicle_type]()
    except KeyError:
        raise ValueError(f"Unknown vehicle type: {vehicle_type}") from None

register("CAR", Car)
register("BIKE", Bike)
print(create("CAR").describe())
```

---

## 5. Builder

**TypeScript**
```ts
class HttpRequest {
  constructor(
    readonly url: string, readonly method: string,
    readonly headers: Readonly<Record<string, string>>,
    readonly timeoutMs: number, readonly retries: number,
  ) {}
}

class HttpRequestBuilder {
  private method = "GET";
  private headers: Record<string, string> = {};
  private timeoutMs = 5000;
  private retries = 0;
  constructor(private readonly url: string) {}
  withMethod(m: string) { this.method = m; return this; }
  withHeader(k: string, v: string) { this.headers[k] = v; return this; }
  withTimeout(ms: number) { this.timeoutMs = ms; return this; }
  withRetries(n: number) { this.retries = n; return this; }
  build(): HttpRequest {
    if (this.retries < 0 || this.retries > 5) throw new Error("retries must be 0..5");
    return new HttpRequest(this.url, this.method, { ...this.headers }, this.timeoutMs, this.retries);
  }
}

const req = new HttpRequestBuilder("https://api.example.com")
  .withMethod("POST").withHeader("Idempotency-Key", "abc").withRetries(3).build();
console.log(req.method, req.retries);
```

**Python** (idiomatic: frozen dataclass + validation; a fluent builder is rarely needed thanks to keyword args)
```python
from dataclasses import dataclass, field

@dataclass(frozen=True)
class HttpRequest:
    url: str
    method: str = "GET"
    headers: dict[str, str] = field(default_factory=dict)
    timeout_ms: int = 5000
    retries: int = 0

    def __post_init__(self) -> None:
        if not 0 <= self.retries <= 5:
            raise ValueError("retries must be 0..5")

req = HttpRequest("https://api.example.com", method="POST",
                  headers={"Idempotency-Key": "abc"}, retries=3)
print(req.method, req.retries)
```
*Discussion point:* when *does* a Python builder still make sense? (step-by-step construction, many dependent validations, building from a parsed stream.)

---

## 6. Adapter

**TypeScript**
```ts
interface Notifier { send(to: string, message: string): Promise<void>; }

// Third-party SDK with a different shape (can't modify)
class LegacySmsSdk {
  async pushSms(payload: { phone: string; text: string; priority: number }) {
    console.log(`SMS to ${payload.phone}: ${payload.text}`);
  }
}

class SmsAdapter implements Notifier {
  constructor(private readonly sdk: LegacySmsSdk) {}
  async send(to: string, message: string) {
    await this.sdk.pushSms({ phone: to, text: message, priority: 1 });
  }
}

void new SmsAdapter(new LegacySmsSdk()).send("+91-9000000000", "Your OTP is 1234");
```

**Python**
```python
import asyncio
from typing import Protocol

class Notifier(Protocol):
    async def send(self, to: str, message: str) -> None: ...

class LegacySmsSdk:
    async def push_sms(self, payload: dict[str, object]) -> None:
        print(f"SMS to {payload['phone']}: {payload['text']}")

class SmsAdapter:
    def __init__(self, sdk: LegacySmsSdk) -> None:
        self._sdk = sdk
    async def send(self, to: str, message: str) -> None:
        await self._sdk.push_sms({"phone": to, "text": message, "priority": 1})

asyncio.run(SmsAdapter(LegacySmsSdk()).send("+91-9000000000", "Your OTP is 1234"))
```

---

## 7. Decorator (object wrapping, not the language feature)

**TypeScript**
```ts
interface UserRepo { findName(id: string): Promise<string>; }

class DbUserRepo implements UserRepo {
  async findName(id: string) { console.log("DB hit"); return `user-${id}`; }
}

class CachingUserRepo implements UserRepo {
  private cache = new Map<string, string>();
  constructor(private readonly inner: UserRepo) {}
  async findName(id: string) {
    const hit = this.cache.get(id);
    if (hit !== undefined) return hit;
    const value = await this.inner.findName(id);
    this.cache.set(id, value);
    return value;
  }
}

class LoggingUserRepo implements UserRepo {
  constructor(private readonly inner: UserRepo) {}
  async findName(id: string) { console.log(`findName(${id})`); return this.inner.findName(id); }
}

const repo: UserRepo = new LoggingUserRepo(new CachingUserRepo(new DbUserRepo()));
void (async () => { await repo.findName("1"); await repo.findName("1"); })(); // "DB hit" once
```

**Python**
```python
from typing import Protocol

class UserRepo(Protocol):
    def find_name(self, user_id: str) -> str: ...

class DbUserRepo:
    def find_name(self, user_id: str) -> str:
        print("DB hit")
        return f"user-{user_id}"

class CachingUserRepo:
    def __init__(self, inner: UserRepo) -> None:
        self._inner = inner
        self._cache: dict[str, str] = {}
    def find_name(self, user_id: str) -> str:
        if user_id not in self._cache:
            self._cache[user_id] = self._inner.find_name(user_id)
        return self._cache[user_id]

class LoggingUserRepo:
    def __init__(self, inner: UserRepo) -> None:
        self._inner = inner
    def find_name(self, user_id: str) -> str:
        print(f"find_name({user_id})")
        return self._inner.find_name(user_id)

repo: UserRepo = LoggingUserRepo(CachingUserRepo(DbUserRepo()))
repo.find_name("1"); repo.find_name("1")  # "DB hit" once
```
*Idiom note:* Python's `@functools.cache` / function decorators wrap **functions**; the GoF Decorator wraps **objects behind an interface**. Learners often mix them up.

---

## 8. Command (with undo)

**TypeScript**
```ts
interface Command { execute(): void; undo(): void; }

class TextDoc { text = ""; }

class InsertCommand implements Command {
  constructor(private doc: TextDoc, private readonly chunk: string) {}
  execute() { this.doc.text += this.chunk; }
  undo() { this.doc.text = this.doc.text.slice(0, -this.chunk.length); }
}

class Editor {
  private undoStack: Command[] = [];
  private redoStack: Command[] = [];
  run(c: Command) { c.execute(); this.undoStack.push(c); this.redoStack = []; }
  undo() { const c = this.undoStack.pop(); if (c) { c.undo(); this.redoStack.push(c); } }
  redo() { const c = this.redoStack.pop(); if (c) { c.execute(); this.undoStack.push(c); } }
}

const doc = new TextDoc(); const ed = new Editor();
ed.run(new InsertCommand(doc, "Hello")); ed.run(new InsertCommand(doc, " World"));
ed.undo(); console.log(doc.text); // Hello
ed.redo(); console.log(doc.text); // Hello World
```

**Python**
```python
from typing import Protocol

class Command(Protocol):
    def execute(self) -> None: ...
    def undo(self) -> None: ...

class TextDoc:
    def __init__(self) -> None:
        self.text = ""

class InsertCommand:
    def __init__(self, doc: TextDoc, chunk: str) -> None:
        self._doc, self._chunk = doc, chunk
    def execute(self) -> None:
        self._doc.text += self._chunk
    def undo(self) -> None:
        self._doc.text = self._doc.text[: -len(self._chunk)]

class Editor:
    def __init__(self) -> None:
        self._undo: list[Command] = []
        self._redo: list[Command] = []
    def run(self, c: Command) -> None:
        c.execute(); self._undo.append(c); self._redo.clear()
    def undo(self) -> None:
        if self._undo:
            c = self._undo.pop(); c.undo(); self._redo.append(c)
    def redo(self) -> None:
        if self._redo:
            c = self._redo.pop(); c.execute(); self._undo.append(c)

doc, ed = TextDoc(), Editor()
ed.run(InsertCommand(doc, "Hello")); ed.run(InsertCommand(doc, " World"))
ed.undo(); print(doc.text)  # Hello
ed.redo(); print(doc.text)  # Hello World
```

---

## 9. Chain of Responsibility (ATM dispenser)

**TypeScript**
```ts
abstract class NoteHandler {
  private next?: NoteHandler;
  constructor(protected readonly denomination: number) {}
  setNext(h: NoteHandler): NoteHandler { this.next = h; return h; }
  dispense(amount: number, out: Map<number, number>): void {
    const count = Math.floor(amount / this.denomination);
    if (count > 0) out.set(this.denomination, count);
    const rest = amount % this.denomination;
    if (rest === 0) return;
    if (!this.next) throw new Error(`Cannot dispense remaining ${rest}`);
    this.next.dispense(rest, out);
  }
}
class Note2000 extends NoteHandler { constructor() { super(2000); } }
class Note500 extends NoteHandler { constructor() { super(500); } }
class Note100 extends NoteHandler { constructor() { super(100); } }

const chain = new Note2000();
chain.setNext(new Note500()).setNext(new Note100());
const out = new Map<number, number>();
chain.dispense(4700, out);
console.log(out); // Map { 2000 => 2, 500 => 1, 100 => 2 }
```

**Python**
```python
from __future__ import annotations

class NoteHandler:
    def __init__(self, denomination: int) -> None:
        self._denomination = denomination
        self._next: NoteHandler | None = None
    def set_next(self, handler: NoteHandler) -> NoteHandler:
        self._next = handler
        return handler
    def dispense(self, amount: int, out: dict[int, int]) -> None:
        count, rest = divmod(amount, self._denomination)
        if count:
            out[self._denomination] = count
        if rest == 0:
            return
        if self._next is None:
            raise ValueError(f"Cannot dispense remaining {rest}")
        self._next.dispense(rest, out)

chain = NoteHandler(2000)
chain.set_next(NoteHandler(500)).set_next(NoteHandler(100))
out: dict[int, int] = {}
chain.dispense(4700, out)
print(out)  # {2000: 2, 500: 1, 100: 2}
```
*Twist to ask:* the ATM has only 1×2000 note left. (Handlers must track inventory and the chain must not commit partial dispense: compute first, then commit.)

---

## 10. Template Method

**TypeScript**
```ts
abstract class DataImporter {
  import(raw: string): number {           // the fixed skeleton
    const rows = this.parse(raw);
    const valid = rows.filter(r => this.validate(r));
    valid.forEach(r => this.save(r));
    return valid.length;
  }
  protected abstract parse(raw: string): Record<string, string>[];
  protected validate(row: Record<string, string>): boolean { return Object.keys(row).length > 0; } // hook
  protected save(row: Record<string, string>): void { console.log("saved", row); }
}
class CsvImporter extends DataImporter {
  protected parse(raw: string) {
    const [header, ...lines] = raw.trim().split("\n");
    const keys = header.split(",");
    return lines.map(l => Object.fromEntries(l.split(",").map((v, i) => [keys[i], v])));
  }
}
console.log(new CsvImporter().import("id,name\n1,Asha\n2,Ravi"));
```

**Python**
```python
from abc import ABC, abstractmethod

class DataImporter(ABC):
    def import_data(self, raw: str) -> int:  # fixed skeleton
        rows = self.parse(raw)
        valid = [r for r in rows if self.validate(r)]
        for r in valid:
            self.save(r)
        return len(valid)
    @abstractmethod
    def parse(self, raw: str) -> list[dict[str, str]]: ...
    def validate(self, row: dict[str, str]) -> bool:  # hook
        return bool(row)
    def save(self, row: dict[str, str]) -> None:
        print("saved", row)

class CsvImporter(DataImporter):
    def parse(self, raw: str) -> list[dict[str, str]]:
        header, *lines = raw.strip().split("\n")
        keys = header.split(",")
        return [dict(zip(keys, line.split(","))) for line in lines]

print(CsvImporter().import_data("id,name\n1,Asha\n2,Ravi"))
```

---

## 11. Singleton (and the better alternative)

**TypeScript**: module scope is already a singleton:
```ts
// config.ts
class Config { constructor(readonly env: string) {} }
export const config = new Config(process.env.NODE_ENV ?? "dev");
// Prefer: create once in main() and inject where needed (testable).
```

**Python**: module-level instance; thread-safe lazy version if truly needed:
```python
import threading

class Config:
    _instance: "Config | None" = None
    _lock = threading.Lock()

    def __init__(self, env: str) -> None:
        self.env = env

    @classmethod
    def instance(cls) -> "Config":
        if cls._instance is None:
            with cls._lock:
                if cls._instance is None:  # double-checked locking
                    cls._instance = cls("dev")
        return cls._instance

assert Config.instance() is Config.instance()
```

---

## 12. Composite

**TypeScript**
```ts
interface FsNode { name: string; size(): number; }
class FileNode implements FsNode { constructor(public name: string, private bytes: number) {} size() { return this.bytes; } }
class DirNode implements FsNode {
  private children: FsNode[] = [];
  constructor(public name: string) {}
  add(n: FsNode) { this.children.push(n); return this; }
  size(): number { return this.children.reduce((s, c) => s + c.size(), 0); }
}
const root = new DirNode("root").add(new FileNode("a.txt", 100)).add(new DirNode("src").add(new FileNode("x.ts", 50)));
console.log(root.size()); // 150
```

**Python**
```python
from __future__ import annotations
from typing import Protocol

class FsNode(Protocol):
    name: str
    def size(self) -> int: ...

class FileNode:
    def __init__(self, name: str, size: int) -> None:
        self.name, self._size = name, size
    def size(self) -> int:
        return self._size

class DirNode:
    def __init__(self, name: str) -> None:
        self.name = name
        self._children: list[FsNode] = []
    def add(self, node: FsNode) -> DirNode:
        self._children.append(node)
        return self
    def size(self) -> int:
        return sum(c.size() for c in self._children)

root = DirNode("root").add(FileNode("a.txt", 100)).add(DirNode("src").add(FileNode("x.py", 50)))
print(root.size())  # 150
```

---

## Patterns described only (learner implements from scratch, no answer key on purpose)
- **Abstract Factory:** `PaymentProviderFactory` → `createGateway()`, `createRefunder()`, `createWebhookVerifier()` per country.
- **Prototype:** clone a configured `Report` template; deep vs shallow copy pitfalls (`structuredClone`, `copy.deepcopy`).
- **Facade:** `CheckoutFacade.placeOrder(cart)` hiding Inventory, Pricing, Payment, Shipping.
- **Proxy:** lazy-loading `ImageProxy`, access-control `AdminOnlyReportProxy`.
- **Bridge:** `Notification` (Alert/Reminder) × `Channel` (Email/SMS): two axes vary independently.
- **Flyweight:** chess piece types shared; only position is extrinsic.
- **Iterator:** paginated API iterator (`async *[Symbol.asyncIterator]` / `async def __aiter__`).
- **Mediator:** `ChatRoom` routes messages between `User`s.
- **Memento:** `Editor.save()` → `Snapshot`, `restore(snapshot)`.
- **Visitor:** `TaxVisitor` over `Book`, `Food`, `Electronics` cart items.
