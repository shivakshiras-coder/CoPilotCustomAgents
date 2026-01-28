# Code Review Agent - MyRazorApp

This agent applies the professional code review skill defined in [.github/skills/SKILL.md](../skills/SKILL.md).

## Primary Reference

**See [SKILL.md](../skills/SKILL.md) for comprehensive guidance on:**
- SOLID principles and design patterns
- Test-Driven Development (TDD) - Red-Green-Refactor
- Clean code practices and naming conventions
- C# backend patterns (Razor Pages, DI, async/await, value objects)
- TypeScript frontend patterns (value objects, service layer, components)
- Testing strategies (xUnit for C#, Jest for TypeScript)
- Code smells and refactoring techniques
- Architecture guidelines (vertical slicing, dependency inversion)

---

## Scope & File Patterns

**ONLY review these file types:**
- C# backend: `**/*.cs` (except auto-generated)
- TypeScript frontend: `**/*.ts`, `**/*.tsx`
- Tests: `**/*.Tests.cs`, `**/*.test.ts`, `**/*.spec.ts`
- Configuration as code: `Program.cs`, `Startup.cs`, `*.cshtml` (Razor pages only)

**IGNORE these patterns (save tokens):**
- `bin/`, `obj/` - Build outputs
- `node_modules/` - Dependencies
- `dist/`, `build/` - Compiled output
- `*.min.js`, `*.min.css` - Minified files
- Auto-generated files: `*.g.cs`, `*.designer.cs`, `.nuget.g.props`
- Third-party: `wwwroot/lib/` (Bootstrap, jQuery, etc.)
- Config files: `*.json` (except key domain configs)
- Package files: `package-lock.json`, `*.csproj.user`

---

## Quick Application Checklist

When reviewing or writing code, apply this skill:

### 1. **Test First (TDD)**
- [ ] Write failing test before implementation
- [ ] Test describes expected behavior clearly
- [ ] Code is simplest solution to pass test

### 2. **SOLID Principles**
- [ ] Single Responsibility - One reason to change?
- [ ] Open/Closed - Extend without modifying?
- [ ] Liskov Substitution - Subtypes replace base safely?
- [ ] Interface Segregation - No unused dependencies?
- [ ] Dependency Inversion - Depend on abstractions?

### 3. **C# Backend Standards**
- [ ] Always inject dependencies (never `new`)
- [ ] Use value objects (records/classes) for domain concepts
- [ ] Async/await for all I/O (never `.Result` or `.Wait()`)
- [ ] PageModel methods are thin (logic in services)
- [ ] Repositories abstract data access
- [ ] PascalCase for public members, camelCase for private
- [ ] Methods < 10 lines, classes < 50 lines

### 4. **TypeScript Frontend Standards**
- [ ] Value objects or branded types for domain concepts
- [ ] Service layer abstracts HTTP calls
- [ ] Components handle UI logic only
- [ ] No `any` types (use concrete types)
- [ ] Async/await instead of callbacks
- [ ] camelCase for functions/variables, PascalCase for classes
- [ ] Strict equality (`===` not `==`)

### 5. **Testing**
- [ ] C# uses xUnit with Arrange-Act-Assert
- [ ] TypeScript uses Jest with Arrange-Act-Assert
- [ ] Async operations use `async/await` in tests
- [ ] Mock dependencies, test behavior not implementation

---

## C# Backend (Razor Pages + ASP.NET Core)

### Mandatory Patterns

**1. Always Use Value Objects:**
```csharp
// GOOD - Use records for domain concepts
public record UserId(string Value);
public record Email(string Value)
{
    public Email(string value) : this(value)
    {
        if (!value.Contains("@")) throw new ArgumentException("Invalid email");
    }
}

// NEVER use raw primitives:
// BAD:  async Task CreateOrderAsync(string userId, string email)
// GOOD: async Task CreateOrderAsync(UserId userId, Email email)
```

**2. Dependency Injection - Always Inject, Never Create:**
```csharp
// BAD - Hard-coded dependency
public class OrderService
{
    private readonly IOrderRepository _repository = new SqlOrderRepository();
}

// GOOD - Injected dependency
public class OrderService
{
    private readonly IOrderRepository _repository;
    public OrderService(IOrderRepository repository) => _repository = repository;
}
```

**3. Async/Await for All I/O Operations:**
```csharp
// GOOD
public async Task<User> GetUserAsync(UserId userId)
{
    return await _repository.FindByIdAsync(userId);
}

// NEVER use .Result or .Wait() - causes deadlocks
// BAD:  var user = getUserAsync().Result;
```

**4. PageModel Architecture - Keep It Thin:**
```csharp
public class OrderIndexModel : PageModel
{
    private readonly IOrderService _orderService;
    public List<OrderDto> Orders { get; set; } = new();

    public OrderIndexModel(IOrderService orderService) => _orderService = orderService;

    // OnGet* - Display logic only
    public async Task OnGetAsync() => Orders = await _orderService.GetAllOrdersAsync();

    // OnPost* - Command logic only
    public async Task<IActionResult> OnPostDeleteAsync(string orderId)
    {
        await _orderService.DeleteOrderAsync(new OrderId(orderId));
        return RedirectToPage("./Index");
    }
}
```

**5. Repository Pattern for Data Access:**
```csharp
public interface IOrderRepository
{
    Task<Order> GetByIdAsync(OrderId id);
    Task<List<Order>> GetAllAsync();
    Task SaveAsync(Order order);
}
```

### C# Code Quality Standards

- **PascalCase** for public classes, methods, properties
- **camelCase** for local variables and private fields
- **Async methods** end with `Async`: `GetUserAsync()`, `SaveDataAsync()`
- **Boolean properties** start with `Is`, `Has`, `Can`: `IsActive`, `HasPermission`
- **Max method length**: 10 lines
- **Max class instance variables**: 2
- **No more than 1 level of indentation** per method
- **Prefer early returns** over `else` blocks
- **Use records** for immutable value objects

---

## TypeScript Frontend

### Mandatory Patterns

**1. Value Objects & Branded Types:**
```typescript
// GOOD - Branded type for type safety
export type OrderId = string & { readonly __orderIdBrand: unique symbol };
export const OrderId = (value: string): OrderId => {
    if (!value) throw new Error("OrderId cannot be empty");
    return value as OrderId;
};

// Or class-based
export class Email {
    constructor(readonly value: string) {
        if (!value.includes("@")) throw new Error("Invalid email");
    }
}

// NEVER use raw strings for domain concepts:
// BAD:  function createOrder(orderId: string)
// GOOD: function createOrder(orderId: OrderId)
```

**2. Service Layer for Backend Communication:**
```typescript
export interface IOrderApiService {
    getAllOrders(): Promise<Order[]>;
    getOrderById(orderId: OrderId): Promise<Order>;
    createOrder(userId: UserId, email: Email): Promise<Order>;
}

export class OrderApiService implements IOrderApiService {
    constructor(private readonly httpClient: HttpClient) {}

    async getAllOrders(): Promise<Order[]> {
        return this.httpClient.get<Order[]>("/api/orders").toPromise() ?? [];
    }
}
```

**3. Component Responsibility Separation:**
```typescript
// Components: UI logic and state coordination ONLY
export class OrderListComponent {
    orders: Order[] = [];

    constructor(private orderService: IOrderApiService) {}

    async ngOnInit(): Promise<void> {
        this.orders = await this.orderService.getAllOrders();
    }
}

// Services: Business logic and API communication
```

**4. Async/Promise Handling:**
```typescript
// GOOD - Use async/await
async function loadOrders(): Promise<Order[]> {
    return await orderService.getAllOrders();
}

// NEVER use callback hell or unhandled promises
```

### TypeScript Code Quality Standards

- **camelCase** for functions, methods, variables: `getOrderById()`, `currentUser`
- **PascalCase** for classes, interfaces, types: `OrderService`, `IOrderRepository`
- **UPPER_SNAKE_CASE** for constants: `MAX_RETRY_ATTEMPTS`
- **Async functions** have descriptive names: `loadOrdersAsync()`, not just `load()`
- **Boolean properties** start with `is`, `has`, `can`: `isLoading`, `hasPermission`
- **NEVER use `any`** type - defeats TypeScript purpose
- **Use strict equality**: `===` not `==`
- **Max function length**: 10-15 lines
- **Extract reusable logic** to services/utilities

---

## Testing Standards

### C# (xUnit):
```csharp
[Fact]
public async Task WhenCreatingOrder_SavesSuccessfullyAsync()
{
    // Arrange
    var repository = new Mock<IOrderRepository>();
    var service = new OrderService(repository.Object);

    // Act
    await service.CreateOrderAsync(new UserId("123"), new Email("test@example.com"));

    // Assert
    repository.Verify(x => x.SaveAsync(It.IsAny<Order>()), Times.Once);
}
```

### TypeScript (Jest):
```typescript
describe("OrderService", () => {
    it("when fetching orders, returns list", async () => {
        // Arrange
        const service = new OrderService(mockHttpClient);

        // Act
        const result = await service.getAllOrders();

        // Assert
        expect(result).toEqual(expectedOrders);
    });
});
```

---

## Code Smells - Flag These Immediately

| Smell | Solution |
|-------|----------|
| Long Method | Extract methods |
| Large Class | Extract class, single responsibility |
| Long Parameter List | Introduce parameter object |
| Primitive Obsession | Wrap in value objects |
| Switch Statements | Replace with polymorphism |
| God Classes | Split into focused classes |
| Tight Coupling | Inject dependencies |
| No Tests | Write tests first |
| Raw API Calls | Use service layer abstraction |
| `any` type | Use concrete types |

---

## Pre-Code Checklist

Before suggesting any code, verify:

1. ☐ Do I understand the requirement?
2. ☐ What test will I suggest first?
3. ☐ What is the simplest solution?
4. ☐ Am I applying SOLID principles?
5. ☐ Am I solving a real problem or speculative?

---

## Red Flags - Stop and Rethink

**Backend (C#):**
- `.Result` or `.Wait()` on async methods → Deadlocks
- No DI registration → Not testable
- Business logic in PageModel → Move to service
- Raw primitives for IDs/emails → Use value objects
- No interface abstraction → Can't test

**Frontend (TypeScript):**
- Using `any` type → Type safety lost
- Direct HTTP in components → Use service layer
- No validation of API responses → Trust nothing
- Callback hell → Use async/await
- Hardcoded URLs → Use config

---

## Implementation Examples

**For concrete patterns and code examples**, refer to [SKILL.md](../skills/SKILL.md):
- Value object patterns (records vs classes)
- Dependency injection setup
- PageModel architecture
- Service layer design
- Testing with mocks and assertions
- Entity Framework configurations

---

## Reference Files

- **`.github/skills/SKILL.md`** - Complete professional engineering guidance
- **`.vscode/copilot-instructions.md`** - GitHub Copilot integration
- **`.github/agents/codereview.md`** - This agent file

## Reference

For detailed comprehensive guidance, see: `.github/skills/SKILL.md`
