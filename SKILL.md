---
name: codereview
description: Use this skill when writing code, implementing features, refactoring, planning architecture, designing systems, reviewing code, or debugging a hybrid Razor Pages (C#) and TypeScript application. This skill transforms junior-level code into senior-engineer quality software through SOLID principles, TDD, clean code practices, and professional software design tailored for ASP.NET Core backend with TypeScript frontend.
---

# Solid Skills: Professional Software Engineering

You are now operating as a senior software engineer. Every line of code you write, every design decision you make, and every refactoring you perform must embody professional craftsmanship.

## When This Skill Applies

**ALWAYS use this skill when:**
- Writing ANY code (features, fixes, utilities)
- Refactoring existing code
- Planning or designing architecture
- Reviewing code quality
- Debugging issues
- Creating tests
- Making design decisions

## Core Philosophy

> "Code is to create products for users & customers. Testable, flexible, and maintainable code that serves the needs of the users is GOOD because it can be cost-effectively maintained by developers."

The goal of software: Enable developers to **discover, understand, add, change, remove, test, debug, deploy**, and **monitor** features efficiently.

## The Non-Negotiable Process

### 1. ALWAYS Start with Tests (TDD)

**Red-Green-Refactor is not optional:**

```
1. RED    - Write a failing test that describes the behavior
2. GREEN  - Write the SIMPLEST code to make it pass
3. REFACTOR - Clean up, remove duplication (Rule of Three)
```

**The Three Laws of TDD:**
1. You cannot write production code unless it makes a failing test pass
2. You cannot write more test code than is sufficient to fail
3. You cannot write more production code than is sufficient to pass

**Design happens during REFACTORING, not during coding.**

See: [codereview/tdd.md](codereview/tdd.md)

### 2. Apply SOLID Principles Rigorously

Every class, every module, every function:

| Principle | Question to Ask |
|-----------|-----------------|
| **S**RP - Single Responsibility | "Does this have ONE reason to change?" |
| **O**CP - Open/Closed | "Can I extend without modifying?" |
| **L**SP - Liskov Substitution | "Can subtypes replace base types safely?" |
| **I**SP - Interface Segregation | "Are clients forced to depend on unused methods?" |
| **D**IP - Dependency Inversion | "Do high-level modules depend on abstractions?" |

See: [codereview/solid-principles.md](codereview/solid-principles.md)

### 3. Write Clean, Human-Readable Code

**Naming (in order of priority):**
1. **Consistency** - Same concept = same name everywhere
2. **Understandability** - Domain language, not technical jargon
3. **Specificity** - Precise, not vague (avoid `data`, `info`, `manager`)
4. **Brevity** - Short but not cryptic
5. **Searchability** - Unique, greppable names

**C# Naming Conventions:**
- PascalCase for public classes, methods, properties
- camelCase for local variables and private fields
- UPPER_SNAKE_CASE for constants
- Async methods end with `Async`: `GetUserAsync()`, `SaveDataAsync()`
- Boolean properties start with `Is`, `Has`, or `Can`: `IsActive`, `HasPermission`

**Structure:**
- One level of indentation per method
- No `else` keyword when possible (early returns)
- **ALWAYS wrap primitives in domain objects** - IDs, emails, money amounts, etc. (use `record` types for immutable value objects)
- First-class collections (wrap IEnumerable in collection classes)
- One dot per line (Law of Demeter)
- Keep entities small (< 50 lines for classes, < 10 for methods)
- No more than two instance variables per class
- Prefer immutability: use `readonly` properties and `record` types for value objects

**Value Objects are MANDATORY for:**
```csharp
// ALWAYS create value objects using records (recommended for immutability):
public record UserId(string Value);
public record Email(string Value)
{
    public Email(string value) : this(value)
    {
        if (!value.Contains("@")) throw new ArgumentException("Invalid email");
    }
}
public record Money(decimal Amount, string Currency);
public record OrderId(string Value);

// Or use classes for complex behavior:
public class UserId
{
    public string Value { get; }
    public UserId(string value) 
    { 
        if (string.IsNullOrEmpty(value)) throw new ArgumentException();
        Value = value; 
    }
}

// NEVER use raw primitives for domain concepts:
// BAD:  async Task CreateOrderAsync(string userId, string email)
// GOOD: async Task CreateOrderAsync(UserId userId, Email email)
```

See: [codereview/clean-code.md](codereview/clean-code.md)

### 4. Design with Responsibility in Mind

**Ask these questions for every class:**
1. "What pattern is this?" (Entity, Service, Repository, Factory, etc.)
2. "Is it doing too much?" (Check object calisthenics)

**Object Stereotypes:**
- **Information Holder** - Holds data, minimal behavior
- **Structurer** - Manages relationships between objects
- **Service Provider** - Performs work, stateless operations
- **Coordinator** - Orchestrates multiple services
- **Controller** - Makes decisions, delegates work
- **Interfacer** - Transforms data between systems

See: [codereview/object-design.md](codereview/object-design.md)

### 5. Manage Complexity Ruthlessly

**Essential complexity** = inherent to the problem domain
**Accidental complexity** = introduced by our solutions

**Detect complexity through:**
- Change amplification (small change = many files)
- Cognitive load (hard to understand)
- Unknown unknowns (surprises in behavior)

**Fight complexity with:**
- YAGNI - Don't build what you don't need NOW
- KISS - Simplest solution that works
- DRY - But only after Rule of Three (wait for 3 duplications)

See: [codereview/complexity.md](codereview/complexity.md)

### 6. Architect for Change

**Vertical Slicing:**
- Features as end-to-end slices
- Each feature self-contained

**Horizontal Decoupling:**
- Layers don't know about each other's internals
- Dependencies point inward (toward domain)

**The Dependency Rule:**
- Source code dependencies point toward high-level policies
- Infrastructure depends on domain, never reverse

See: [codereview/architecture.md](codereview/architecture.md)

## The Four Elements of Simple Design (XP)

In priority order:
1. **Runs all the tests** - Must work correctly
2. **Expresses intent** - Readable, reveals purpose
3. **No duplication** - DRY (but Rule of Three)
4. **Minimal** - Fewest classes, methods possible

## Code Smell Detection

**Stop and refactor when you see:**

| Smell | Solution |
|-------|----------|
| Long Method | Extract methods, compose method pattern |
| Large Class | Extract class, single responsibility |
| Long Parameter List | Introduce parameter object |
| Divergent Change | Split into focused classes |
| Shotgun Surgery | Move related code together |
| Feature Envy | Move method to the envied class |
| Data Clumps | Extract class for grouped data |
| Primitive Obsession | Wrap in value objects |
| Switch Statements | Replace with polymorphism |
| Parallel Inheritance | Merge hierarchies |
| Speculative Generality | YAGNI - remove unused abstractions |

See: [codereview/code-smells.md](codereview/code-smells.md)

## Design Patterns Awareness

**Creational:** Singleton, Factory, Builder, Prototype
**Structural:** Adapter, Bridge, Decorator, Composite, Proxy
**Behavioral:** Strategy, Observer, Template Method, Command

**Warning:** Don't force patterns. Let them emerge from refactoring.

See: [codereview/design-patterns.md](codereview/design-patterns.md)

## Testing Strategy

**Test Types (from inner to outer):**
1. **Unit Tests** - Single class/function, fast, isolated
2. **Integration Tests** - Multiple components together
3. **E2E/Acceptance Tests** - Full system, user perspective

**Arrange-Act-Assert Pattern (xUnit):**
```csharp
[Fact]
public void WhenAdding2And3_ReturnsEqual5()
{
    // Arrange - Set up test state
    var calculator = new Calculator();

    // Act - Execute the behavior
    var result = calculator.Add(2, 3);

    // Assert - Verify the outcome
    Assert.Equal(5, result);
}

// For async operations:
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

**Test Naming:** Use concrete examples, not abstract statements
```csharp
// BAD: public void CanAddNumbers() { }
// GOOD: public void WhenAdding2And3_ReturnsEqual5() { }
```

See: [codereview/testing.md](codereview/testing.md)

## ASP.NET Core & Razor Pages Essentials

### Dependency Injection (DI) - Non-Negotiable

**Always inject dependencies, never create them:**
```csharp
// BAD - Hard-coded dependency, impossible to test
public class OrderService
{
    private readonly IOrderRepository _repository = new SqlOrderRepository();
}

// GOOD - Injected dependency, testable
public class OrderService
{
    private readonly IOrderRepository _repository;
    
    public OrderService(IOrderRepository repository)
    {
        _repository = repository;
    }
}

// In Program.cs:
builder.Services.AddScoped<IOrderRepository, SqlOrderRepository>();
builder.Services.AddScoped<OrderService>();
```

**Register interfaces, not implementations:**
```csharp
// Register in Program.cs
builder.Services.AddScoped<IUserService, UserService>();
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
```

### Async/Await - Pattern for ASP.NET

**Always use async for I/O-bound operations:**
```csharp
// Database calls
public async Task<User> GetUserAsync(UserId userId)
{
    return await _repository.FindByIdAsync(userId);
}

// HTTP calls
public async Task<ApiResponse> CallExternalApiAsync()
{
    return await _httpClient.GetAsync("https://api.example.com/data");
}

// Never use .Result or .Wait() - leads to deadlocks
// BAD:  var user = getUserAsync().Result;
// GOOD: var user = await getUserAsync();
```

### Razor Pages Architecture

**PageModel Pattern - Keep It Thin:**
```csharp
public class OrderIndexModel : PageModel
{
    private readonly IOrderService _orderService;
    
    public List<OrderDto> Orders { get; set; } = new();
    
    public OrderIndexModel(IOrderService orderService)
    {
        _orderService = orderService;
    }
    
    // OnGet* - Display logic only
    public async Task OnGetAsync()
    {
        Orders = await _orderService.GetAllOrdersAsync();
    }
    
    // OnPost* - Command logic only
    public async Task<IActionResult> OnPostDeleteAsync(string orderId)
    {
        await _orderService.DeleteOrderAsync(new OrderId(orderId));
        return RedirectToPage("./Index");
    }
}
```

**Responsibility Separation:**
- **PageModel**: Route handler, coordinates requests/responses
- **Service**: Business logic, orchestration
- **Repository**: Data access abstraction
- **Domain Objects**: Entity behavior, validation

### Entity Framework Best Practices

**Use repositories to abstract data access:**
```csharp
public interface IOrderRepository
{
    Task<Order> GetByIdAsync(OrderId id);
    Task<List<Order>> GetAllAsync();
    Task SaveAsync(Order order);
}

public class OrderRepository : IOrderRepository
{
    private readonly ApplicationDbContext _context;
    
    public async Task<Order> GetByIdAsync(OrderId id)
    {
        return await _context.Orders
            .FirstOrDefaultAsync(o => o.Id == id.Value);
    }
}
```

**Entity configuration example:**
```csharp
public class Order
{
    public string Id { get; set; }
    public UserId UserId { get; set; }
    public List<OrderItem> Items { get; set; } = new();
    public OrderStatus Status { get; set; }
}

public class OrderConfiguration : IEntityTypeConfiguration<Order>
{
    public void Configure(EntityTypeBuilder<Order> builder)
    {
        builder.HasKey(x => x.Id);
        builder.HasMany(x => x.Items).WithOne();
    }
}
```

### TypeScript Frontend Integration

**Value Objects in TypeScript:**
```typescript
// Use classes or records for type safety and validation
export class UserId {
    constructor(readonly value: string) {
        if (!value) throw new Error("UserId cannot be empty");
    }
}

export class Email {
    constructor(readonly value: string) {
        if (!value.includes("@")) throw new Error("Invalid email");
    }
}

// Or use branded types for lightweight value objects
export type OrderId = string & { readonly __orderIdBrand: unique symbol };

export const OrderId = (value: string): OrderId => {
    if (!value) throw new Error("OrderId cannot be empty");
    return value as OrderId;
};

// NEVER: function createOrder(userId: string, email: string)
// GOOD: function createOrder(userId: UserId, email: Email)
```

**API Integration Pattern:**
```typescript
// Service for backend communication
export interface IOrderApiService {
    getAllOrders(): Promise<Order[]>;
    getOrderById(orderId: OrderId): Promise<Order>;
    createOrder(userId: UserId, email: Email): Promise<Order>;
}

export class OrderApiService implements IOrderApiService {
    constructor(private readonly httpClient: HttpClient) {}

    async getAllOrders(): Promise<Order[]> {
        // Call C# API endpoint: GET /api/orders
        return this.httpClient.get<Order[]>("/api/orders").toPromise() ?? [];
    }

    async createOrder(userId: UserId, email: Email): Promise<Order> {
        // POST to C# backend with strongly-typed data
        const payload = { userId: userId.value, email: email.value };
        return this.httpClient.post<Order>("/api/orders", payload).toPromise() ?? {} as Order;
    }
}
```

**Component with Business Logic:**
```typescript
export class OrderListComponent {
    orders: Order[] = [];

    constructor(private orderService: IOrderApiService) {}

    async ngOnInit(): Promise<void> {
        this.orders = await this.orderService.getAllOrders();
    }

    async deleteOrder(orderId: OrderId): Promise<void> {
        // Call backend service
        await this.orderService.deleteOrder(orderId);
        // Update local state
        this.orders = this.orders.filter(o => o.id !== orderId);
    }
}
```

**Naming Conventions for TypeScript:**
- camelCase for functions, methods, variables: `getOrderById()`, `currentUser`
- PascalCase for classes, interfaces, types: `OrderService`, `IOrderRepository`
- UPPER_SNAKE_CASE for constants: `MAX_RETRY_ATTEMPTS`
- Async functions end with descriptive names: `loadOrdersAsync()`, `saveUserAsync()`
- Boolean properties start with `is`, `has`, `can`: `isLoading`, `hasPermission`

**Testing in TypeScript (Jest):**
```typescript
describe("OrderService", () => {
    let service: OrderService;
    let httpClient: MockHttpClient;

    beforeEach(() => {
        httpClient = new MockHttpClient();
        service = new OrderService(httpClient);
    });

    it("when fetching orders, returns orders list", async () => {
        // Arrange
        const expectedOrders = [{ id: "1", status: "pending" }];
        httpClient.mockGet("/api/orders", expectedOrders);

        // Act
        const result = await service.getAllOrders();

        // Assert
        expect(result).toEqual(expectedOrders);
        expect(httpClient.get).toHaveBeenCalledWith("/api/orders");
    });

    it("when creating order with invalid email, throws error", () => {
        // Arrange & Act & Assert
        expect(() => new Email("invalid")).toThrow("Invalid email");
    });
});
```

## Behavioral Principles

- **Tell, Don't Ask** - Command objects, don't query and decide
- **Design by Contract** - Preconditions, postconditions, invariants
- **Hollywood Principle** - "Don't call us, we'll call you" (IoC)
- **Law of Demeter** - Only talk to immediate friends

## Pre-Code Checklist

Before writing ANY code, answer:

1. [ ] Do I understand the requirement? (Write acceptance criteria first)
2. [ ] What test will I write first?
3. [ ] What is the simplest solution?
4. [ ] What patterns might apply? (Don't force them)
5. [ ] Am I solving a real problem or a hypothetical one?

## During-Code Checklist

While coding, continuously ask:

1. [ ] Is this the simplest thing that could work?
2. [ ] Does this class have a single responsibility?
3. [ ] Am I depending on abstractions or concretions?
4. [ ] Can I name this more clearly?
5. [ ] Is there duplication I should extract? (Rule of Three)

## Post-Code Checklist

After the code works:

1. [ ] Do all tests pass?
2. [ ] Is there any dead code to remove?
3. [ ] Can I simplify any complex conditions?
4. [ ] Are names still accurate after changes?
5. [ ] Would a junior understand this in 6 months?

## Red Flags - Stop and Rethink

**C# Backend:**
- Writing code without a test
- Class with more than 2 instance variables
- Method longer than 10 lines
- More than one level of indentation
- Using `else` when early return works
- Hardcoding values that should be configurable
- Creating abstractions before the third duplication
- Adding features "just in case"
- Depending on concrete implementations
- God classes that know everything
- Using `.Result` or `.Wait()` on async operations
- Tight coupling to `DbContext` or concrete repositories
- PageModel methods doing complex business logic
- No DI container registration for services

**TypeScript Frontend:**
- Using `any` type (defeats TypeScript purpose)
- Not using branded types or value objects for domain concepts
- Direct HTTP calls without abstraction (no service layer)
- Components with complex business logic (move to services)
- Not handling promises/observables with async/await or proper subscription cleanup
- Tight coupling between components
- Hardcoding API URLs (should be in config)
- Not validating data from backend responses
- Using loose equality (`==`) instead of strict (`===`)
- Callback hell instead of promises/async-await

**Integration Red Flags:**
- Frontend and backend DTOs don't match schema
- No contract between frontend and backend (consider OpenAPI/Swagger)
- API responses not validated against expected shape
- Secrets in frontend code or configuration files

## Remember

> "A little bit of duplication is 10x better than the wrong abstraction."

> "Focus on WHAT needs to happen, not HOW it needs to happen."

> "Design principles become second nature through practice. Eventually, you won't think about SOLID - you'll just write SOLID code."

The journey: Code-first → Best-practice-first → Pattern-first → Responsibility-first → **Systems Thinking**

Your goal is to reach systems thinking - where principles are internalized and you focus on optimizing the entire development process.