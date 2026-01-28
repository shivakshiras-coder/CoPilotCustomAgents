# Code Smells & Anti-Patterns

## What Are Code Smells?

Indicators that something MAY be wrong. Not bugs, but design problems that make code hard to understand, change, or test.

## The Five Categories

### 1. Bloaters
Code that has grown too large.

| Smell | Symptom | Refactoring |
|-------|---------|-------------|
| **Long Method** | > 10 lines | Extract Method |
| **Large Class** | > 50 lines, multiple responsibilities | Extract Class |
| **Long Parameter List** | > 3 parameters | Introduce Parameter Object |
| **Data Clumps** | Same group of variables appear together | Extract Class |
| **Primitive Obsession** | Primitives instead of small objects | Wrap in Value Object |

### 2. Object-Orientation Abusers
Misuse of OO principles.

| Smell | Symptom | Refactoring |
|-------|---------|-------------|
| **Switch Statements** | Type checking, large switch/if-else | Replace with Polymorphism |
| **Parallel Inheritance** | Adding subclass requires adding another | Merge Hierarchies |
| **Refused Bequest** | Subclass doesn't use parent methods | Replace Inheritance with Delegation |
| **Alternative Classes** | Different interfaces, same concept | Rename, Extract Superclass |

### 3. Change Preventers
Code that makes changes difficult.

| Smell | Symptom | Refactoring |
|-------|---------|-------------|
| **Divergent Change** | One class changed for many reasons | Extract Class (SRP) |
| **Shotgun Surgery** | One change touches many classes | Move Method/Field together |
| **Parallel Inheritance** | (see above) | Merge Hierarchies |

### 4. Dispensables
Code that can be removed.

| Smell | Symptom | Refactoring |
|-------|---------|-------------|
| **Comments** | Explaining bad code | Rename, Extract Method |
| **Duplicate Code** | Copy-paste | Extract Method, Pull Up Method |
| **Dead Code** | Unreachable code | Delete |
| **Speculative Generality** | "Just in case" code | Delete (YAGNI) |
| **Lazy Class** | Class that does almost nothing | Inline Class |

### 5. Couplers
Excessive coupling between classes.

| Smell | Symptom | Refactoring |
|-------|---------|-------------|
| **Feature Envy** | Method uses another class's data extensively | Move Method |
| **Inappropriate Intimacy** | Classes know too much about each other | Move Method, Extract Class |
| **Message Chains** | `a.getB().getC().getD()` | Hide Delegate |
| **Middle Man** | Class only delegates | Inline Class |

---

## The Seven Most Common Code Smells

### 1. Long Method

**Symptom:** Method > 10 lines, doing multiple things.

```csharp
// SMELL (C# / ASP.NET): one method validates, calculates, persists, and notifies.
public sealed class OrderService
{
    private readonly IOrderRepository _orders;
    private readonly ITaxService _tax;
    private readonly IEmailSender _email;

    public OrderService(IOrderRepository orders, ITaxService tax, IEmailSender email)
    {
        _orders = orders;
        _tax = tax;
        _email = email;
    }

    public async Task ProcessOrderAsync(Order order, CancellationToken ct)
    {
        // Validate
        if (order.Items.Count == 0) throw new InvalidOperationException("Empty order");
        if (order.Customer is null) throw new InvalidOperationException("Missing customer");

        // Calculate
        decimal total = 0m;
        foreach (var item in order.Items)
        {
            total += item.Price * item.Quantity;
            if (item.Discount is not null)
            {
                total -= item.Discount.Amount;
            }
        }

        // Apply tax
        var taxRate = await _tax.GetTaxRateAsync(order.Customer.State, ct);
        total *= 1 + taxRate;

        // Save
        await _orders.InsertAsync(order with { Total = total }, ct);

        // Notify
        await _email.SendAsync(order.Customer.Email, "Order confirmed", ct);
    }
}

// REFACTORED: orchestration only
public sealed class OrderServiceRefactored
{
    private readonly IOrderRepository _orders;
    private readonly ITaxService _tax;
    private readonly IEmailSender _email;

    public OrderServiceRefactored(IOrderRepository orders, ITaxService tax, IEmailSender email)
        => (_orders, _tax, _email) = (orders, tax, email);

    public async Task ProcessOrderAsync(Order order, CancellationToken ct)
    {
        Validate(order);
        var total = await CalculateTotalAsync(order, ct);
        await SaveAsync(order, total, ct);
        await NotifyAsync(order, ct);
    }

    private static void Validate(Order order)
    {
        if (order.Items.Count == 0) throw new InvalidOperationException("Empty order");
        if (order.Customer is null) throw new InvalidOperationException("Missing customer");
    }

    private async Task<decimal> CalculateTotalAsync(Order order, CancellationToken ct)
    {
        decimal subtotal = order.Items.Sum(i => i.Price * i.Quantity - (i.Discount?.Amount ?? 0m));
        var taxRate = await _tax.GetTaxRateAsync(order.Customer!.State, ct);
        return subtotal * (1 + taxRate);
    }

    private Task SaveAsync(Order order, decimal total, CancellationToken ct)
        => _orders.InsertAsync(order with { Total = total }, ct);

    private Task NotifyAsync(Order order, CancellationToken ct)
        => _email.SendAsync(order.Customer!.Email, "Order confirmed", ct);
}
```

### 2. Large Class

**Symptom:** Class with many responsibilities, > 50 lines.

```csharp
// SMELL: “God class” mixes entity + auth + notifications + billing.
public sealed class User
{
    // User data
    public required string Name { get; init; }
    public required string Email { get; init; }

    // Authentication
    public void Login() { /* ... */ }
    public void Logout() { /* ... */ }
    public void ResetPassword() { /* ... */ }

    // Preferences
    public void SetTheme(string theme) { /* ... */ }
    public void SetLanguage(string language) { /* ... */ }

    // Notifications
    public Task SendEmailAsync(string subject) => Task.CompletedTask;
    public Task SendSmsAsync(string message) => Task.CompletedTask;

    // Billing
    public Task ChargeAsync(decimal amount) => Task.CompletedTask;
    public Task RefundAsync(decimal amount) => Task.CompletedTask;
}

// REFACTORED: keep the entity small, move behavior to dedicated services.
public sealed record UserProfile(string Name, string Email);

public interface IAuthService
{
    Task LoginAsync(string email, string password, CancellationToken ct);
    Task LogoutAsync(CancellationToken ct);
    Task ResetPasswordAsync(string email, CancellationToken ct);
}

public interface IUserPreferencesService
{
    Task SetThemeAsync(Guid userId, string theme, CancellationToken ct);
    Task SetLanguageAsync(Guid userId, string language, CancellationToken ct);
}

public interface INotificationService
{
    Task SendEmailAsync(string to, string subject, CancellationToken ct);
    Task SendSmsAsync(string to, string message, CancellationToken ct);
}

public interface IBillingService
{
    Task ChargeAsync(Guid userId, decimal amount, CancellationToken ct);
    Task RefundAsync(Guid userId, decimal amount, CancellationToken ct);
}
```

### 3. Feature Envy

**Symptom:** Method uses another class's data more than its own.

```csharp
// SMELL: Order has lots of customer-specific logic.
public sealed class Order
{
    public required Customer Customer { get; init; }

    public decimal CalculateShipping(Customer customer)
    {
        if (customer.Country == "US")
        {
            if (customer.State == "CA") return 10m;
            return 15m;
        }
        return 25m;
    }
}

// REFACTORED: move the logic to where the data lives.
public sealed class Customer
{
    public required string Country { get; init; }
    public required string State { get; init; }

    public decimal GetShippingCost()
        => Country == "US"
            ? (State == "CA" ? 10m : 15m)
            : 25m;
}

public sealed class OrderRefactored
{
    public required Customer Customer { get; init; }
    public decimal CalculateShipping() => Customer.GetShippingCost();
}
```

### 4. Primitive Obsession

**Symptom:** Using primitives for domain concepts.

```csharp
// SMELL: primitives make it easy to swap arguments and skip validation.
public static User CreateUser(string email, int age, string zipCode)
{
    if (!email.Contains('@')) throw new ArgumentException("Invalid email", nameof(email));
    if (age < 0) throw new ArgumentOutOfRangeException(nameof(age));
    // ...
    return new User(email, age, zipCode);
}

public sealed record User(string Email, int Age, string ZipCode);

// REFACTORED: small value objects encode invariants.
public readonly record struct EmailAddress
{
    public string Value { get; }

    public EmailAddress(string value)
    {
        if (string.IsNullOrWhiteSpace(value) || !value.Contains('@'))
            throw new ArgumentException("Invalid email address", nameof(value));
        Value = value;
    }

    public override string ToString() => Value;
}

public readonly record struct Age
{
    public int Value { get; }

    public Age(int value)
    {
        if (value is < 0 or > 150)
            throw new ArgumentOutOfRangeException(nameof(value), "Age out of range");
        Value = value;
    }
}

public sealed record UserRefactored(EmailAddress Email, Age Age, ZipCode ZipCode);

public readonly record struct ZipCode(string Value);

public static UserRefactored CreateUser(EmailAddress email, Age age, ZipCode zipCode)
    => new(email, age, zipCode);
```

### 5. Switch Statements

**Symptom:** Switching on type, repeated across codebase.

```csharp
// SMELL: switches on a discriminator tend to multiply across the codebase.
public enum ShapeType { Circle, Rectangle, Triangle }

public sealed record Shape(ShapeType Type, double Radius, double Width, double Height, double Base);

public static class Geometry
{
    public static double GetArea(Shape shape) => shape.Type switch
    {
        ShapeType.Circle => Math.PI * Math.Pow(shape.Radius, 2),
        ShapeType.Rectangle => shape.Width * shape.Height,
        ShapeType.Triangle => 0.5 * shape.Base * shape.Height,
        _ => throw new ArgumentOutOfRangeException(nameof(shape.Type))
    };

    public static double GetPerimeter(Shape shape) => shape.Type switch
    {
        ShapeType.Circle => 2 * Math.PI * shape.Radius,
        // ...
        _ => throw new ArgumentOutOfRangeException(nameof(shape.Type))
    };
}

// REFACTORED: polymorphism (or a strategy) keeps behavior with each type.
public interface IShape
{
    double GetArea();
    double GetPerimeter();
}

public sealed class Circle : IShape
{
    private readonly double _radius;
    public Circle(double radius) => _radius = radius;
    public double GetArea() => Math.PI * Math.Pow(_radius, 2);
    public double GetPerimeter() => 2 * Math.PI * _radius;
}
```

```typescript
// Same idea applies in client-side TypeScript: avoid repeated discriminated-union switches.
interface Shape { getArea(): number; getPerimeter(): number; }

export class Circle implements Shape {
  constructor(private readonly radius: number) {}
  getArea(): number { return Math.PI * this.radius ** 2; }
  getPerimeter(): number { return 2 * Math.PI * this.radius; }
}
```

### 6. Inappropriate Intimacy

**Symptom:** Classes know too much about each other's internals.

```csharp
// SMELL: Order reaches into Inventory internals (tight coupling).
public sealed class Inventory
{
    // Public mutable state is a big red flag.
    public Dictionary<string, StockLevel> StockLevels { get; } = new();
}

public sealed record StockLevel(int Quantity);
public sealed record OrderItem(string Sku, int Quantity);

public sealed class Order
{
    public required List<OrderItem> Items { get; init; }

    public void Process(Inventory inventory)
    {
        foreach (var item in Items)
        {
            var stock = inventory.StockLevels[item.Sku];
            if (stock.Quantity < item.Quantity)
                throw new InvalidOperationException("Out of stock");

            inventory.StockLevels[item.Sku] = stock with { Quantity = stock.Quantity - item.Quantity };
        }
    }
}

// REFACTORED: “Tell, don’t ask” (Inventory owns its invariants).
public sealed class InventoryRefactored
{
    private readonly Dictionary<string, int> _stockBySku = new();

    public ReserveResult TryReserve(IEnumerable<OrderItem> items)
    {
        foreach (var item in items)
        {
            if (!_stockBySku.TryGetValue(item.Sku, out var available) || available < item.Quantity)
                return ReserveResult.OutOfStock(item.Sku);
        }

        foreach (var item in items)
            _stockBySku[item.Sku] -= item.Quantity;

        return ReserveResult.Success();
    }
}

public sealed record ReserveResult(bool IsSuccess, string? FailedSku)
{
    public static ReserveResult Success() => new(true, null);
    public static ReserveResult OutOfStock(string sku) => new(false, sku);
}

public sealed class OrderRefactored2
{
    public required List<OrderItem> Items { get; init; }

    public void Process(InventoryRefactored inventory)
    {
        var result = inventory.TryReserve(Items);
        if (!result.IsSuccess)
            throw new InvalidOperationException($"Out of stock: {result.FailedSku}");
    }
}
```

### 7. Speculative Generality

**Symptom:** "Just in case" abstractions that aren't used.

```csharp
// SMELL: wide interface created for hypothetical future requirements.
public interface IPaymentProcessor
{
    Task ProcessAsync(PaymentRequest request, CancellationToken ct);
    Task RollbackAsync(Guid paymentId, CancellationToken ct);
    Task AuditAsync(Guid paymentId, CancellationToken ct);
    Task<string> GenerateReportAsync(DateOnly day, CancellationToken ct);
    Task ScheduleRecurringAsync(RecurringPayment plan, CancellationToken ct);
}

public sealed class StripeProcessor : IPaymentProcessor
{
    public Task ProcessAsync(PaymentRequest request, CancellationToken ct)
        => Task.CompletedTask; // actual code

    public Task RollbackAsync(Guid paymentId, CancellationToken ct)
        => throw new NotImplementedException();

    public Task AuditAsync(Guid paymentId, CancellationToken ct)
        => throw new NotImplementedException();

    public Task<string> GenerateReportAsync(DateOnly day, CancellationToken ct)
        => throw new NotImplementedException();

    public Task ScheduleRecurringAsync(RecurringPayment plan, CancellationToken ct)
        => throw new NotImplementedException();
}

// REFACTORED: start small (YAGNI) and grow when there’s a real use-case.
public interface IPaymentProcessorRefactored
{
    Task ProcessAsync(PaymentRequest request, CancellationToken ct);
}

public sealed class StripeProcessorRefactored : IPaymentProcessorRefactored
{
    public Task ProcessAsync(PaymentRequest request, CancellationToken ct)
        => Task.CompletedTask; // actual code
}
```

---

## Prevention Strategies

1. **Follow Object Calisthenics** - Rules prevent most smells
2. **Practice TDD** - Tests reveal design problems early
3. **Review in pairs** - Fresh eyes catch smells
4. **Refactor continuously** - Don't let smells accumulate
5. **Apply SOLID** - Prevents structural smells
6. **Use static analysis** - Tools catch common issues
   - **C#/.NET**: Roslyn analyzers, `dotnet format`, StyleCop, SonarAnalyzer, ReSharper
   - **TypeScript**: ESLint + TypeScript compiler checks (`tsc --noEmit`)

---

## When You Find a Smell

1. **Confirm it's a problem** - Not all smells need fixing
2. **Ensure test coverage** - Before refactoring
3. **Refactor in small steps** - Keep tests passing
4. **Commit frequently** - Easy to revert if needed