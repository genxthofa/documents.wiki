<html>
<body>
<!--StartFragment--><html><head></head><body><h1>.NET Web API Coding Standards</h1>
<h2>Clean Architecture &amp; Domain-Driven Design (DDD)</h2>
<p><strong>Version:</strong> 1.0<br>
<strong>Last Updated:</strong> October 2025<br>
<strong>Framework:</strong> .NET 6/7/8+<br>
<strong>ORM:</strong> Entity Framework Core</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#introduction">Introduction</a></li>
<li><a href="https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#understanding-the-architectures">Understanding the Architectures</a></li>
<li><a href="https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#project-structure-options">Project Structure Options</a></li>
<li><a href="https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#naming-conventions">Naming Conventions</a></li>
<li><a href="https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#layer-responsibilities">Layer Responsibilities</a></li>
<li><a href="https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#domain-model-ddd">Domain Model (DDD)</a></li>
<li><a href="https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#repository-pattern">Repository Pattern</a></li>
<li><a href="https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#application-services">Application Services</a></li>
<li><a href="https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#dtos--mapping">DTOs &amp; Mapping</a></li>
<li><a href="https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#entity-framework-core">Entity Framework Core</a></li>
<li><a href="https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#validation">Validation</a></li>
<li><a href="https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#api-controllers">API Controllers</a></li>
<li><a href="https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#asynchronous-programming">Asynchronous Programming</a></li>
<li><a href="https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#exception-handling">Exception Handling</a></li>
<li><a href="https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#dependency-injection">Dependency Injection</a></li>
<li><a href="https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#logging">Logging</a></li>
<li><a href="https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#security">Security</a></li>
<li><a href="https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#testing">Testing</a></li>
<li><a href="https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#performance">Performance</a></li>
<li><a href="https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#code-review-checklist">Code Review Checklist</a></li>
</ol>
<hr>
<h2>1. Introduction</h2>
<p>This document provides coding standards for .NET Web APIs supporting <strong>two architectural approaches</strong>:</p>
<ol>
<li><strong>Clean Architecture</strong> - A layered architecture focused on dependency rules</li>
<li><strong>Domain-Driven Design (DDD)</strong> - A strategic approach focused on domain modeling</li>
</ol>
<h3>Key Differences</h3>

Aspect | Clean Architecture | Domain-Driven Design (DDD)
-- | -- | --
Focus | Layer separation & dependency flow | Business domain & ubiquitous language
Primary Goal | Testability & independence from frameworks | Complex business logic modeling
Layers | 4 distinct layers (API, Application, Domain, Infrastructure) | 3-5 layers depending on implementation
Entities | Simple data-focused entities | Rich domain entities with behavior
Best For | CRUD-heavy applications, clear separation | Complex business rules, strategic design


<hr>
<h2>17. Security</h2>
<h3>Authentication &amp; Authorization</h3>
<pre><code class="language-csharp">// Controller with authorization
[Authorize]
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    [HttpGet]
    [Authorize(Policy = "CanViewOrders")]
    public async Task&lt;IActionResult&gt; GetOrders()
    {
        // User can only see their own orders unless admin
        if (!User.IsInRole("Admin"))
        {
            var userId = GetCurrentUserId();
            // Filter by user
        }
        
        // Implementation...
    }
    
    [HttpPost]
    [Authorize(Roles = "Customer,Admin")]
    public async Task&lt;IActionResult&gt; Create([FromBody] CreateOrderRequest request)
    {
        // Ensure user can only create for themselves
        if (!User.IsInRole("Admin"))
        {
            request = request with { CustomerId = GetCurrentUserId() };
        }
        
        // Implementation...
    }
    
    private Guid GetCurrentUserId()
    {
        var userIdClaim = User.FindFirst(ClaimTypes.NameIdentifier);
        return Guid.Parse(userIdClaim?.Value ?? 
            throw new UnauthorizedAccessException("User ID not found"));
    }
}
</code></pre>
<hr>
<h2>18. Testing</h2>
<h3>Unit Test Example</h3>
<pre><code class="language-csharp">public class OrderServiceTests
{
    private readonly Mock&lt;IOrderRepository&gt; _orderRepositoryMock;
    private readonly Mock&lt;ICustomerRepository&gt; _customerRepositoryMock;
    private readonly Mock&lt;IMapper&gt; _mapperMock;
    private readonly Mock&lt;ILogger&lt;OrderService&gt;&gt; _loggerMock;
    private readonly OrderService _sut;
    
    public OrderServiceTests()
    {
        _orderRepositoryMock = new Mock&lt;IOrderRepository&gt;();
        _customerRepositoryMock = new Mock&lt;ICustomerRepository&gt;();
        _mapperMock = new Mock&lt;IMapper&gt;();
        _loggerMock = new Mock&lt;ILogger&lt;OrderService&gt;&gt;();
        
        _sut = new OrderService(
            _orderRepositoryMock.Object,
            _customerRepositoryMock.Object,
            _mapperMock.Object,
            _loggerMock.Object);
    }
    
    [Fact]
    public async Task CreateOrderAsync_WithValidRequest_ShouldReturnOrderDto()
    {
        // Arrange
        var customerId = Guid.NewGuid();
        var request = new CreateOrderRequest
        {
            CustomerId = customerId,
            Items = new List&lt;CreateOrderItemRequest&gt;
            {
                new() { ProductId = Guid.NewGuid(), Quantity = 2, UnitPrice = 10.50m }
            }
        };
        
        var customer = new Customer(customerId, "Test Customer");
        var expectedDto = new OrderDto 
        { 
            Id = Guid.NewGuid(), 
            CustomerId = customerId 
        };
        
        _customerRepositoryMock
            .Setup(x =&gt; x.GetByIdAsync(customerId, It.IsAny&lt;CancellationToken&gt;()))
            .ReturnsAsync(customer);
            
        _mapperMock
            .Setup(x =&gt; x.Map&lt;OrderDto&gt;(It.IsAny&lt;Order&gt;()))
            .Returns(expectedDto);
        
        // Act
        var result = await _sut.CreateOrderAsync(request, CancellationToken.None);
        
        // Assert
        Assert.NotNull(result);
        Assert.Equal(expectedDto.CustomerId, result.CustomerId);
        
        _orderRepositoryMock.Verify(
            x =&gt; x.AddAsync(It.IsAny&lt;Order&gt;(), It.IsAny&lt;CancellationToken&gt;()), 
            Times.Once);
        _orderRepositoryMock.Verify(
            x =&gt; x.SaveChangesAsync(It.IsAny&lt;CancellationToken&gt;()), 
            Times.Once);
    }
    
    [Fact]
    public async Task CreateOrderAsync_WithInvalidCustomerId_ShouldThrowNotFoundException()
    {
        // Arrange
        var request = new CreateOrderRequest
        {
            CustomerId = Guid.NewGuid(),
            Items = new List&lt;CreateOrderItemRequest&gt;
            {
                new() { ProductId = Guid.NewGuid(), Quantity = 1, UnitPrice = 10m }
            }
        };
        
        _customerRepositoryMock
            .Setup(x =&gt; x.GetByIdAsync(request.CustomerId, It.IsAny&lt;CancellationToken&gt;()))
            .ReturnsAsync((Customer?)null);
        
        // Act &amp; Assert
        await Assert.ThrowsAsync&lt;NotFoundException&gt;(() =&gt; 
            _sut.CreateOrderAsync(request, CancellationToken.None));
    }
}
</code></pre>
<h3>Domain Entity Tests</h3>
<pre><code class="language-csharp">public class OrderTests
{
    [Fact]
    public void Create_ShouldReturnNewOrder()
    {
        // Arrange
        var customerId = Guid.NewGuid();
        
        // Act
        var order = Order.Create(customerId);
        
        // Assert
        Assert.NotEqual(Guid.Empty, order.Id);
        Assert.Equal(customerId, order.CustomerId);
        Assert.Equal(OrderStatus.Draft, order.Status);
        Assert.Empty(order.Items);
    }
    
    [Fact]
    public void AddItem_WithValidData_ShouldAddItem()
    {
        // Arrange
        var order = Order.Create(Guid.NewGuid());
        var productId = Guid.NewGuid();
        
        // Act
        var result = order.AddItem(productId, 2, 10.50m);
        
        // Assert
        Assert.True(result.IsSuccess);
        Assert.Single(order.Items);
        Assert.Equal(productId, order.Items.First().ProductId);
    }
    
    [Fact]
    public void AddItem_WhenOrderConfirmed_ShouldFail()
    {
        // Arrange
        var order = Order.Create(Guid.NewGuid());
        order.AddItem(Guid.NewGuid(), 1, 10m);
        order.Confirm();
        
        // Act
        var result = order.AddItem(Guid.NewGuid(), 1, 10m);
        
        // Assert
        Assert.False(result.IsSuccess);
        Assert.Contains("Cannot modify non-draft order", result.Error);
    }
}
</code></pre>
<hr>
<h2>19. Performance</h2>
<h3>Database Optimization</h3>
<pre><code class="language-csharp">// ✅ GOOD - Select only needed fields
public async Task&lt;List&lt;OrderSummaryDto&gt;&gt; GetOrderSummariesAsync(Guid customerId)
{
    return await _context.Orders
        .Where(o =&gt; o.CustomerId == customerId)
        .Select(o =&gt; new OrderSummaryDto
        {
            Id = o.Id,
            OrderDate = o.CreatedDate,
            TotalAmount = o.Items.Sum(i =&gt; i.Quantity * i.UnitPrice),
            Status = o.Status.ToString()
        })
        .ToListAsync();
}

// ✅ GOOD - Use AsNoTracking for read-only
public async Task&lt;List&lt;OrderDto&gt;&gt; GetOrdersReadOnlyAsync()
{
    return await _context.Orders
        .AsNoTracking()
        .OrderByDescending(o =&gt; o.CreatedDate)
        .Take(100)
        .ToListAsync();
}

// ✅ GOOD - Use AsSplitQuery for multiple includes
public async Task&lt;Order?&gt; GetOrderWithDetailsAsync(Guid id)
{
    return await _context.Orders
        .Include(o =&gt; o.Items)
        .Include(o =&gt; o.Customer)
        .AsSplitQuery() // Prevents cartesian explosion
        .FirstOrDefaultAsync(o =&gt; o.Id == id);
}
</code></pre>
<h3>Caching</h3>
<pre><code class="language-csharp">public class OrderService : IOrderService
{
    private readonly IMemoryCache _cache;
    private readonly IOrderRepository _repository;
    
    public async Task&lt;OrderDto?&gt; GetByIdAsync(
        Guid id, 
        CancellationToken cancellationToken)
    {
        var cacheKey = $"order_{id}";
        
        if (_cache.TryGetValue(cacheKey, out OrderDto? cachedOrder))
        {
            return cachedOrder;
        }
        
        var order = await _repository.GetByIdAsync(id, cancellationToken);
        if (order == null) return null;
        
        var orderDto = _mapper.Map&lt;OrderDto&gt;(order);
        
        _cache.Set(
            cacheKey, 
            orderDto, 
            TimeSpan.FromMinutes(30));
        
        return orderDto;
    }
}
</code></pre>
<hr>
<h2>20. Code Review Checklist</h2>
<h3>Architecture &amp; Design</h3>
<p><strong>Clean Architecture:</strong></p>
<ul>
<li>[ ] Dependencies flow inward (no outer layer dependencies in inner layers)</li>
<li>[ ] Domain layer has no external dependencies</li>
<li>[ ] Infrastructure implements interfaces defined in domain</li>
<li>[ ] Application layer orchestrates but doesn't contain business logic</li>
</ul>
<p><strong>DDD:</strong></p>
<ul>
<li>[ ] Business logic encapsulated in domain entities</li>
<li>[ ] Aggregates properly defined with consistency boundaries</li>
<li>[ ] Value objects used for concepts without identity</li>
<li>[ ] Domain services used for multi-entity operations</li>
<li>[ ] Repository interfaces in domain, implementations in infrastructure</li>
</ul>
<h3>Code Quality</h3>
<ul>
<li>[ ] Single Responsibility Principle followed</li>
<li>[ ] Naming conventions consistent</li>
<li>[ ] Methods reasonably sized (&lt; 20 lines preferred)</li>
<li>[ ] No magic numbers (use constants)</li>
<li>[ ] Code is self-documenting with minimal comments</li>
</ul>
<h3>Error Handling</h3>
<ul>
<li>[ ] Exceptions handled at appropriate layers</li>
<li>[ ] Custom exceptions for domain errors</li>
<li>[ ] Global exception middleware configured</li>
<li>[ ] Error messages user-friendly</li>
<li>[ ] Sensitive data not exposed in errors</li>
</ul>
<h3>Performance</h3>
<ul>
<li>[ ] Async/await used for I/O operations</li>
<li>[ ] CancellationToken passed through</li>
<li>[ ] Database queries optimized (no N+1)</li>
<li>[ ] AsNoTracking used for read-only queries</li>
<li>[ ] Appropriate caching implemented</li>
</ul>
<h3>Security</h3>
<ul>
<li>[ ] Input validation implemented</li>
<li>[ ] Authorization checks in place</li>
<li>[ ] Parameterized queries used</li>
<li>[ ] Sensitive data protected</li>
<li>[ ] HTTPS enforced</li>
</ul>
<h3>Testing</h3>
<ul>
<li>[ ] Unit tests for domain logic</li>
<li>[ ] Application service tests</li>
<li>[ ] Integration tests for API</li>
<li>[ ] Test coverage adequate (&gt;80% for critical paths)</li>
<li>[ ] Tests independent and reliable</li>
</ul>
<hr>
<h2>Summary</h2>
<p>This document provides comprehensive standards for .NET Web APIs using <strong>Clean Architecture</strong> and <strong>Domain-Driven Design (DDD)</strong>.</p>
<h3>Key Takeaways</h3>
<p><strong>Clean Architecture:</strong></p>
<ul>
<li>Focus on layer separation and dependency rules</li>
<li>Inner layers never depend on outer layers</li>
<li>Best for maintaining testability and framework independence</li>
</ul>
<p><strong>Domain-Driven Design:</strong></p>
<ul>
<li>Focus on rich domain models with business logic</li>
<li>Use entities, value objects, aggregates, and domain services</li>
<li>Best for complex business domains</li>
</ul>
<p><strong>Combined Approach:</strong></p>
<ul>
<li>Use Clean Architecture for structure</li>
<li>Use DDD for domain modeling</li>
<li>Result: Maintainable, testable, business-focused applications</li>
</ul>
<h3>Project Structure Quick Reference</h3>
<p><strong>Simple/CRUD Projects:</strong></p>
<pre><code>API → Application → Domain (simple) → Infrastructure
</code></pre>
<p><strong>Complex Domain Projects:</strong></p>
<pre><code>API → Businesslogic (Domain + Services) → Repository → Models
</code></pre>
<p><strong>Enterprise Projects:</strong></p>
<pre><code>API → Application → Domain (rich DDD) → Infrastructure
</code></pre>
<h3>Final Guidelines</h3>
<ol>
<li><strong>Start simple</strong> - Don't over-engineer</li>
<li><strong>Evolve as needed</strong> - Add complexity when business requires it</li>
<li><strong>Be consistent</strong> - Pick patterns and stick to them</li>
<li><strong>Focus on business value</strong> - Architecture serves the business</li>
<li><strong>Test appropriately</strong> - Test business logic thoroughly</li>
<li><strong>Document decisions</strong> - Explain architectural choices</li>
</ol>
<hr>
<p><strong>Document Version:</strong> 1.0<br>
<strong>Last Updated:</strong> October 2025<br>
<strong>Save as:</strong> <code>dotnet-coding-standards-clean-ddd.md</code></p></body></html><!--EndFragment-->
</body>
</html># .NET Web API Coding Standards
## Clean Architecture & Domain-Driven Design (DDD)

**Version:** 1.0  
**Last Updated:** October 2025  
**Framework:** .NET 6/7/8+  
**ORM:** Entity Framework Core

---

## Table of Contents

1. [[Introduction](https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#introduction)](#introduction)
2. [[Understanding the Architectures](https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#understanding-the-architectures)](#understanding-the-architectures)
3. [[Project Structure Options](https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#project-structure-options)](#project-structure-options)
4. [[Naming Conventions](https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#naming-conventions)](#naming-conventions)
5. [[Layer Responsibilities](https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#layer-responsibilities)](#layer-responsibilities)
6. [[Domain Model (DDD)](https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#domain-model-ddd)](#domain-model-ddd)
7. [[Repository Pattern](https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#repository-pattern)](#repository-pattern)
8. [[Application Services](https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#application-services)](#application-services)
9. [[DTOs & Mapping](https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#dtos--mapping)](#dtos--mapping)
10. [[Entity Framework Core](https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#entity-framework-core)](#entity-framework-core)
11. [[Validation](https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#validation)](#validation)
12. [[API Controllers](https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#api-controllers)](#api-controllers)
13. [[Asynchronous Programming](https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#asynchronous-programming)](#asynchronous-programming)
14. [[Exception Handling](https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#exception-handling)](#exception-handling)
15. [[Dependency Injection](https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#dependency-injection)](#dependency-injection)
16. [[Logging](https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#logging)](#logging)
17. [[Security](https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#security)](#security)
18. [[Testing](https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#testing)](#testing)
19. [[Performance](https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#performance)](#performance)
20. [[Code Review Checklist](https://claude.ai/chat/1dabf47d-a51b-45b0-b0fc-289543394b02#code-review-checklist)](#code-review-checklist)

---

## 1. Introduction

This document provides coding standards for .NET Web APIs supporting **two architectural approaches**:

1. **Clean Architecture** - A layered architecture focused on dependency rules
2. **Domain-Driven Design (DDD)** - A strategic approach focused on domain modeling

### Key Differences

| Aspect | Clean Architecture | Domain-Driven Design (DDD) |
|--------|-------------------|---------------------------|
| **Focus** | Layer separation & dependency flow | Business domain & ubiquitous language |
| **Primary Goal** | Testability & independence from frameworks | Complex business logic modeling |
| **Layers** | 4 distinct layers (API, Application, Domain, Infrastructure) | 3-5 layers depending on implementation |
| **Entities** | Simple data-focused entities | Rich domain entities with behavior |
| **Best For** | CRUD-heavy applications, clear separation | Complex business rules, strategic design |

### When to Use Which?

**Use Clean Architecture when:**
- You need clear separation of concerns
- Testing and maintainability are priorities
- Business logic is relatively simple
- Multiple UI or delivery mechanisms exist

**Use DDD when:**
- Business logic is complex
- Domain experts are available
- Long-term evolution of business rules expected
- Need for ubiquitous language

**Use Both when:**
- You have complex domain logic AND need architectural discipline
- This document shows how to combine both approaches

---

## 2. Understanding the Architectures

### Clean Architecture Overview

Clean Architecture organizes code in concentric circles with dependency rules:

```
┌─────────────────────────────────────────┐
│         External Interfaces              │ ← API, UI, External Services
│  ┌───────────────────────────────────┐  │
│  │     Infrastructure Layer           │  │ ← EF Core, External APIs
│  │  ┌─────────────────────────────┐  │  │
│  │  │   Application Layer          │  │  │ ← Use Cases, Services
│  │  │  ┌───────────────────────┐  │  │  │
│  │  │  │   Domain Layer         │  │  │  │ ← Entities, Business Rules
│  │  │  │   (Core)               │  │  │  │
│  │  │  └───────────────────────┘  │  │  │
│  │  └─────────────────────────────┘  │  │
│  └───────────────────────────────────┘  │
└─────────────────────────────────────────┘

Dependency Rule: Inner layers never depend on outer layers
```

### DDD Overview

DDD focuses on modeling the business domain:

```
Domain Model Components:
├── Entities (Identity-based objects)
├── Value Objects (Attribute-based, immutable)
├── Aggregates (Consistency boundaries)
├── Domain Services (Operations across entities)
├── Domain Events (Something happened)
├── Repositories (Persistence abstraction)
└── Specifications (Business rules as objects)
```

### How They Work Together

```
Clean Architecture + DDD Combined:

┌──────────────────────────────────────────────────┐
│ API Layer (Presentation)                          │
│ - Controllers, Middleware, Filters                │
└──────────────────────────────────────────────────┘
                      ↓ depends on
┌──────────────────────────────────────────────────┐
│ Application Layer (Use Cases)                     │
│ - Application Services                            │
│ - DTOs, Mappers, Validators                       │
│ - Interfaces (to Infrastructure)                  │
└──────────────────────────────────────────────────┘
                      ↓ depends on
┌──────────────────────────────────────────────────┐
│ Domain Layer (Business Logic - DDD Concepts)      │
│ - Entities (Rich domain models)                   │
│ - Value Objects                                   │
│ - Aggregates & Aggregate Roots                    │
│ - Domain Services                                 │
│ - Domain Events                                   │
│ - Repository Interfaces (contracts only)          │
│ - Specifications                                  │
└──────────────────────────────────────────────────┘
                      ↑ implemented by
┌──────────────────────────────────────────────────┐
│ Infrastructure Layer (External Concerns)          │
│ - Repository Implementations (EF Core)            │
│ - DbContext, Migrations                           │
│ - External Service Integrations                   │
│ - Framework-specific code                         │
└──────────────────────────────────────────────────┘
```

---

## 3. Project Structure Options

### Option 1: Clean Architecture (Simple Projects)

Use when: CRUD operations, simple business logic, rapid development

```
/src
  /CompanyName.ProductName.API                   # Presentation
    /Controllers
    /Middleware
    /Filters
    Program.cs
    
  /CompanyName.ProductName.Application           # Application Layer
    /Services
    /DTOs
    /Validators
    /Interfaces
    /Mapping
    
  /CompanyName.ProductName.Domain                # Domain Layer (Simple)
    /Entities                                    # Simple entities
    /Interfaces                                  # Repository contracts
    /Common                                      # Base classes
    
  /CompanyName.ProductName.Infrastructure        # Infrastructure
    /Data
      /Context
      /Configurations
      /Migrations
    /Repositories                                # Repository implementations
    /ExternalServices
    
  /CompanyName.ProductName.Shared                # Cross-cutting
    /Constants
    /Extensions
    /Utilities

/tests
  /UnitTests
  /IntegrationTests
```

### Option 2: DDD Focus (Complex Domain)

Use when: Complex business rules, domain expertise, strategic design

```
/src
  /CompanyName.ProductName.API                   # Presentation
    /Controllers
    /Middleware
    /Filters
    Program.cs
    
  /CompanyName.ProductName.Businesslogic         # Application + Domain
    /Entities                                    # Rich domain entities
    /ValueObjects                                # Immutable value objects
    /Aggregates                                  # Aggregate roots
    /DomainServices                              # Cross-entity operations
    /DomainEvents                                # Domain events
    /Specifications                              # Business rule objects
    /Services                                    # Application services
    /Interfaces                                  # All contracts
    
  /CompanyName.ProductName.Repository            # Infrastructure
    /Context
    /Entities                                    # EF Core configurations
    /Repositories                                # Repository implementations
    /Extensions                                  # Query extensions
    /Migrations
    /Seed
    
  /CompanyName.ProductName.Models                # Data Contracts
    /DTOs
      /Requests
      /Responses
    /AppSettings
    
  /CompanyName.ProductName.Common                # Shared
    /Extensions
    /Helpers
    /Logging

/tests
  /DomainTests                                   # Domain logic tests
  /ApplicationTests                              # Service tests
  /IntegrationTests                              # API tests
```

### Option 3: Full Clean Architecture + DDD (Enterprise)

Use when: Large teams, complex domain, long-term maintenance

```
/src
  /CompanyName.ProductName.API                   # Presentation Layer
    /Controllers
    /Middleware
    /Filters
    /ViewModels
    Program.cs
    
  /CompanyName.ProductName.Application           # Application Layer
    /Services                                    # Application services
    /UseCases                                    # CQRS Commands/Queries
    /DTOs
    /Validators
    /Interfaces                                  # Service contracts
    /Mapping
    /Behaviors                                   # Pipeline behaviors
    
  /CompanyName.ProductName.Domain                # Domain Layer (DDD)
    /Entities                                    # Rich domain entities
    /ValueObjects                                # Value objects
    /Aggregates                                  # Aggregate roots
    /DomainServices                              # Domain services
    /DomainEvents                                # Domain events
    /Repositories                                # Repository interfaces
    /Specifications                              # Specification pattern
    /Exceptions                                  # Domain exceptions
    
  /CompanyName.ProductName.Infrastructure        # Infrastructure Layer
    /Persistence
      /Context
      /Configurations                            # EF configurations
      /Repositories                              # Repository implementations
      /Migrations
    /Services                                    # External services
    /Identity                                    # Authentication/Authorization
    
  /CompanyName.ProductName.Shared                # Shared Kernel
    /Common
    /Constants
    /Extensions
    /Utilities

/tests
  /Domain.Tests                                  # Domain unit tests
  /Application.Tests                             # Application tests
  /Infrastructure.Tests                          # Infrastructure tests
  /API.Tests                                     # API integration tests
```

---

## 4. Naming Conventions

### Universal Naming Rules

| Element | Convention | Example | Notes |
|---------|-----------|---------|--------|
| **Projects** | PascalCase | `CompanyName.ProductName.Domain` | Company.Product.Layer format |
| **Namespaces** | Match folder structure | `CompanyName.ProductName.Domain.Entities` | Align with project structure |
| **Classes** | PascalCase | `Order`, `OrderService`, `CustomerRepository` | Descriptive nouns or noun phrases |
| **Interfaces** | PascalCase + `I` prefix | `IOrderRepository`, `IOrderService` | Always start with "I" |
| **Methods** | PascalCase | `GetByIdAsync`, `CalculateTotal` | Verb or verb phrase |
| **Properties** | PascalCase | `CustomerId`, `TotalAmount` | Noun or noun phrase |
| **Private Fields** | `_camelCase` | `_orderRepository`, `_logger` | Underscore prefix |
| **Parameters** | camelCase | `orderId`, `customerName` | Descriptive, no abbreviations |
| **Local Variables** | camelCase | `totalAmount`, `orderItem` | Clear and concise |
| **Constants** | UPPER_SNAKE_CASE | `MAX_ORDER_ITEMS`, `DEFAULT_PAGE_SIZE` | All caps with underscores |
| **Enums** | PascalCase | `OrderStatus`, `PaymentMethod` | Singular noun |
| **Enum Values** | PascalCase | `Pending`, `Completed`, `Cancelled` | Descriptive values |

### Architecture-Specific Naming

#### Clean Architecture Naming

| Component | Naming Pattern | Example |
|-----------|---------------|---------|
| Use Case | `{Action}{Entity}UseCase` | `CreateOrderUseCase` |
| Command | `{Action}{Entity}Command` | `CreateOrderCommand` |
| Query | `Get{Entity}Query` | `GetOrderByIdQuery` |
| Handler | `{Command/Query}Handler` | `CreateOrderCommandHandler` |

#### DDD Naming

| Component | Naming Pattern | Example |
|-----------|---------------|---------|
| Entity | `{BusinessConcept}` | `Order`, `Customer`, `Product` |
| Value Object | `{Concept}` | `Money`, `Address`, `EmailAddress` |
| Aggregate Root | `{AggregateRootName}` | `Order` (with OrderItems) |
| Domain Service | `{Domain}{Service}` | `PricingService`, `InventoryService` |
| Domain Event | `{Entity}{Event}Event` | `OrderCreatedEvent`, `PaymentProcessedEvent` |
| Specification | `{Purpose}Specification` | `HighValueOrderSpecification` |

### File Naming

- **One class per file** (except nested classes)
- **Filename matches class name**: `Order.cs`, `IOrderRepository.cs`
- **Folder structure matches namespace**

---

## 5. Layer Responsibilities

### API Layer (Presentation)

**Purpose:** Handle HTTP concerns, orchestrate application layer

**Responsibilities:**
- Receive HTTP requests
- Validate request format (not business rules)
- Call application services
- Map DTOs to/from domain models
- Return HTTP responses
- Handle authentication/authorization checks
- Apply API-level middleware

**Should NOT:**
- Contain business logic
- Access repositories directly
- Perform domain validations
- Make business decisions

**Example:**
```csharp
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly IOrderService _orderService;
    private readonly ILogger<OrdersController> _logger;
    
    public OrdersController(
        IOrderService orderService, 
        ILogger<OrdersController> logger)
    {
        _orderService = orderService;
        _logger = logger;
    }
    
    [HttpPost]
    [Authorize(Roles = "Customer")]
    public async Task<ActionResult<ApiResponse<OrderResponse>>> Create(
        [FromBody] CreateOrderRequest request,
        CancellationToken cancellationToken)
    {
        _logger.LogInformation("Creating order for customer {CustomerId}", 
            request.CustomerId);
        
        // Controller only orchestrates - no business logic
        var result = await _orderService.CreateOrderAsync(request, cancellationToken);
        
        return CreatedAtAction(
            nameof(GetById), 
            new { id = result.Id }, 
            ApiResponse<OrderResponse>.Ok(result));
    }
}
```

---

### Application Layer (Use Cases/Services)

**Purpose:** Orchestrate domain objects, implement use cases

**Responsibilities:**
- Implement use cases (application logic)
- Coordinate domain objects
- Manage transactions
- Transform domain models to DTOs
- Call repositories through interfaces
- Trigger domain events
- Apply application-level validation

**Should NOT:**
- Contain domain/business rules
- Know about HTTP, databases, or external frameworks
- Have direct dependencies on infrastructure

**Clean Architecture Example:**
```csharp
public class OrderService : IOrderService
{
    private readonly IOrderRepository _orderRepository;
    private readonly ICustomerRepository _customerRepository;
    private readonly IUnitOfWork _unitOfWork;
    private readonly IMapper _mapper;
    private readonly ILogger<OrderService> _logger;
    
    public async Task<OrderDto> CreateOrderAsync(
        CreateOrderRequest request, 
        CancellationToken cancellationToken)
    {
        // Application service orchestrates
        _logger.LogDebug("Validating customer {CustomerId}", request.CustomerId);
        
        var customer = await _customerRepository.GetByIdAsync(
            request.CustomerId, cancellationToken);
            
        if (customer == null)
            throw new NotFoundException($"Customer {request.CustomerId} not found");
        
        // Create domain entity (business rules inside entity)
        var order = new Order(customer.Id);
        
        foreach (var item in request.Items)
        {
            order.AddItem(item.ProductId, item.Quantity, item.UnitPrice);
        }
        
        // Persist
        await _orderRepository.AddAsync(order, cancellationToken);
        await _unitOfWork.SaveChangesAsync(cancellationToken);
        
        _logger.LogInformation("Order {OrderId} created successfully", order.Id);
        
        // Return DTO
        return _mapper.Map<OrderDto>(order);
    }
}
```

---

### Domain Layer (Business Logic)

**Purpose:** Encapsulate business rules and domain knowledge

**Responsibilities:**
- Define domain entities and their behavior
- Implement business rules and invariants
- Define value objects
- Define aggregates and consistency boundaries
- Specify domain services for cross-entity operations
- Define repository interfaces (contracts)
- Raise domain events

**Should NOT:**
- Know about persistence mechanisms
- Reference application or infrastructure layers
- Contain framework-specific code
- Handle HTTP or UI concerns

**Clean Architecture (Simple Entity):**
```csharp
public class Order
{
    public Guid Id { get; private set; }
    public Guid CustomerId { get; private set; }
    public DateTime CreatedDate { get; private set; }
    public OrderStatus Status { get; private set; }
    public List<OrderItem> Items { get; private set; } = new();
    
    public Order(Guid customerId)
    {
        Id = Guid.NewGuid();
        CustomerId = customerId;
        CreatedDate = DateTime.UtcNow;
        Status = OrderStatus.Draft;
    }
    
    // Business logic in entity
    public void AddItem(Guid productId, int quantity, decimal unitPrice)
    {
        if (Status != OrderStatus.Draft)
            throw new InvalidOperationException("Cannot modify confirmed order");
            
        if (quantity <= 0)
            throw new ArgumentException("Quantity must be positive");
            
        Items.Add(new OrderItem(productId, quantity, unitPrice));
    }
    
    public decimal GetTotal()
    {
        return Items.Sum(i => i.Quantity * i.UnitPrice);
    }
}
```

**DDD (Rich Domain Entity with Aggregate):**
```csharp
// Aggregate Root
public class Order : AggregateRoot
{
    private readonly List<OrderItem> _items = new();
    
    public Guid Id { get; private set; }
    public Guid CustomerId { get; private set; }
    public DateTime CreatedDate { get; private set; }
    public OrderStatus Status { get; private set; }
    public Money TotalAmount { get; private set; }
    
    // Expose items as read-only
    public IReadOnlyCollection<OrderItem> Items => _items.AsReadOnly();
    
    // Private constructor for EF Core
    private Order() { }
    
    // Factory method enforces creation rules
    public static Order Create(Guid customerId, string currency = "USD")
    {
        var order = new Order
        {
            Id = Guid.NewGuid(),
            CustomerId = customerId,
            CreatedDate = DateTime.UtcNow,
            Status = OrderStatus.Draft,
            TotalAmount = new Money(0, currency)
        };
        
        // Raise domain event
        order.AddDomainEvent(new OrderCreatedEvent(order.Id, order.CustomerId));
        
        return order;
    }
    
    // Business rule: adding items
    public Result AddItem(Guid productId, int quantity, decimal unitPrice)
    {
        // Validate business rules
        if (Status != OrderStatus.Draft)
            return Result.Fail("Cannot modify non-draft order");
            
        if (quantity <= 0)
            return Result.Fail("Quantity must be positive");
            
        if (_items.Count >= 100)
            return Result.Fail("Maximum 100 items per order");
        
        // Apply business logic
        var existingItem = _items.FirstOrDefault(x => x.ProductId == productId);
        if (existingItem != null)
        {
            existingItem.IncreaseQuantity(quantity);
        }
        else
        {
            _items.Add(OrderItem.Create(productId, quantity, unitPrice));
        }
        
        // Recalculate aggregate total
        RecalculateTotal();
        
        // Raise domain event
        AddDomainEvent(new OrderItemAddedEvent(Id, productId, quantity));
        
        return Result.Success();
    }
    
    // Business rule: confirm order
    public Result Confirm()
    {
        if (Status != OrderStatus.Draft)
            return Result.Fail("Order already confirmed");
            
        if (!_items.Any())
            return Result.Fail("Cannot confirm empty order");
            
        Status = OrderStatus.Confirmed;
        AddDomainEvent(new OrderConfirmedEvent(Id));
        
        return Result.Success();
    }
    
    private void RecalculateTotal()
    {
        var total = _items.Sum(i => i.TotalPrice.Amount);
        TotalAmount = new Money(total, TotalAmount.Currency);
    }
}

// Value Object
public class Money : ValueObject
{
    public decimal Amount { get; }
    public string Currency { get; }
    
    public Money(decimal amount, string currency)
    {
        if (amount < 0)
            throw new ArgumentException("Amount cannot be negative");
        if (string.IsNullOrWhiteSpace(currency))
            throw new ArgumentException("Currency is required");
            
        Amount = amount;
        Currency = currency.ToUpperInvariant();
    }
    
    protected override IEnumerable<object> GetEqualityComponents()
    {
        yield return Amount;
        yield return Currency;
    }
    
    public static Money operator +(Money a, Money b)
    {
        if (a.Currency != b.Currency)
            throw new InvalidOperationException("Cannot add different currencies");
            
        return new Money(a.Amount + b.Amount, a.Currency);
    }
}
```

---

### Infrastructure Layer (Persistence & External)

**Purpose:** Implement technical concerns and external dependencies

**Responsibilities:**
- Implement repository interfaces
- Configure EF Core and DbContext
- Handle database migrations
- Implement external service integrations
- Configure framework-specific code

**Should NOT:**
- Contain business logic
- Be referenced by domain layer
- Make business decisions

**Repository Implementation:**
```csharp
public class OrderRepository : IOrderRepository
{
    private readonly AppDbContext _context;
    private readonly ILogger<OrderRepository> _logger;
    
    public OrderRepository(AppDbContext context, ILogger<OrderRepository> logger)
    {
        _context = context;
        _logger = logger;
    }
    
    public IQueryable<Order> GetAll()
    {
        return _context.Orders.AsNoTracking();
    }
    
    public async Task<Order?> GetByIdAsync(
        Guid id, 
        CancellationToken cancellationToken = default)
    {
        return await _context.Orders
            .Include(o => o.Items)
            .FirstOrDefaultAsync(o => o.Id == id, cancellationToken);
    }
    
    public async Task<Order> AddAsync(
        Order order, 
        CancellationToken cancellationToken = default)
    {
        var entry = await _context.Orders.AddAsync(order, cancellationToken);
        return entry.Entity;
    }
    
    public async Task SaveChangesAsync(CancellationToken cancellationToken = default)
    {
        await _context.SaveChangesAsync(cancellationToken);
    }
}
```

---

## 6. Domain Model (DDD)

### Entities vs Value Objects

**Entity:**
- Has unique identity
- Mutable (can change over time)
- Identity-based equality

```csharp
public class Customer
{
    public Guid Id { get; private set; }
    public string Name { get; private set; }
    public EmailAddress Email { get; private set; }
    
    // Two customers are the same if IDs match
    public override bool Equals(object? obj)
    {
        return obj is Customer other && Id == other.Id;
    }
}
```

**Value Object:**
- No identity
- Immutable
- Attribute-based equality

```csharp
public class EmailAddress : ValueObject
{
    public string Value { get; }
    
    public EmailAddress(string value)
    {
        if (string.IsNullOrWhiteSpace(value))
            throw new ArgumentException("Email is required");
        if (!IsValidEmail(value))
            throw new ArgumentException("Invalid email format");
            
        Value = value.ToLowerInvariant();
    }
    
    protected override IEnumerable<object> GetEqualityComponents()
    {
        yield return Value;
    }
    
    private static bool IsValidEmail(string email)
    {
        return Regex.IsMatch(email, @"^[^@\s]+@[^@\s]+\.[^@\s]+$");
    }
}

public abstract class ValueObject
{
    protected abstract IEnumerable<object> GetEqualityComponents();
    
    public override bool Equals(object? obj)
    {
        if (obj == null || obj.GetType() != GetType())
            return false;
            
        var valueObject = (ValueObject)obj;
        
        return GetEqualityComponents()
            .SequenceEqual(valueObject.GetEqualityComponents());
    }
    
    public override int GetHashCode()
    {
        return GetEqualityComponents()
            .Aggregate(1, (current, obj) =>
            {
                unchecked
                {
                    return current * 23 + (obj?.GetHashCode() ?? 0);
                }
            });
    }
}
```

### Aggregates

**Definition:** A cluster of domain objects treated as a single unit for data changes.

**Rules:**
1. One entity is the aggregate root
2. External objects can only reference the root
3. Root enforces invariants for the entire aggregate
4. Changes are atomic within the aggregate

```csharp
// Aggregate Root
public class Order : AggregateRoot
{
    private readonly List<OrderItem> _items = new();
    
    public Guid Id { get; private set; }
    public Guid CustomerId { get; private set; }
    public IReadOnlyCollection<OrderItem> Items => _items.AsReadOnly();
    
    // Only the root can add items - enforces invariants
    public Result AddItem(Guid productId, int quantity, decimal unitPrice)
    {
        // Enforce aggregate invariants
        if (_items.Count >= 100)
            return Result.Fail("Maximum 100 items per order");
            
        var item = OrderItem.Create(Id, productId, quantity, unitPrice);
        _items.Add(item);
        
        return Result.Success();
    }
}

// Part of aggregate - not accessible from outside
public class OrderItem
{
    public Guid Id { get; private set; }
    public Guid OrderId { get; private set; }  // Reference to root
    public Guid ProductId { get; private set; }
    public int Quantity { get; private set; }
    public decimal UnitPrice { get; private set; }
    
    // Internal creation only
    internal static OrderItem Create(
        Guid orderId, 
        Guid productId, 
        int quantity, 
        decimal unitPrice)
    {
        return new OrderItem
        {
            Id = Guid.NewGuid(),
            OrderId = orderId,
            ProductId = productId,
            Quantity = quantity,
            UnitPrice = unitPrice
        };
    }
}
```

### Domain Services

Use when operation doesn't naturally belong to any entity.

```csharp
public interface IPricingService
{
    Money CalculateOrderTotal(Order order, Customer customer);
}

public class PricingService : IPricingService
{
    public Money CalculateOrderTotal(Order order, Customer customer)
    {
        var subtotal = order.Items.Sum(i => i.TotalPrice.Amount);
        
        // Apply customer discount
        var discount = customer.DiscountPercentage;
        var discountAmount = subtotal * (discount / 100m);
        
        var total = subtotal - discountAmount;
        
        return new Money(total, order.TotalAmount.Currency);
    }
}
```

### Domain Events

```csharp
public class OrderCreatedEvent : IDomainEvent
{
    public Guid OrderId { get; }
    public Guid CustomerId { get; }
    public DateTime OccurredOn { get; }
    
    public OrderCreatedEvent(Guid orderId, Guid customerId)
    {
        OrderId = orderId;
        CustomerId = customerId;
        OccurredOn = DateTime.UtcNow;
    }
}

// In aggregate root
public abstract class AggregateRoot
{
    private readonly List<IDomainEvent> _domainEvents = new();
    public IReadOnlyCollection<IDomainEvent> DomainEvents => _domainEvents.AsReadOnly();
    
    protected void AddDomainEvent(IDomainEvent eventItem)
    {
        _domainEvents.Add(eventItem);
    }
    
    public void ClearDomainEvents()
    {
        _domainEvents.Clear();
    }
}
```

---

## 7. Repository Pattern

### Repository Interface (Domain Layer)

```csharp
// Domain layer defines the contract
public interface IOrderRepository
{
    IQueryable<Order> GetAll();
    Task<Order?> GetByIdAsync(Guid id, CancellationToken cancellationToken = default);
    Task<Order> AddAsync(Order order, CancellationToken cancellationToken = default);
    Task UpdateAsync(Order order, CancellationToken cancellationToken = default);
    Task DeleteAsync(Order order, CancellationToken cancellationToken = default);
    Task SaveChangesAsync(CancellationToken cancellationToken = default);
}
```

### Repository Implementation (Infrastructure Layer)

```csharp
public class OrderRepository : IOrderRepository
{
    private readonly AppDbContext _context;
    private readonly ILogger<OrderRepository> _logger;
    
    public OrderRepository(AppDbContext context, ILogger<OrderRepository> logger)
    {
        _context = context ?? throw new ArgumentNullException(nameof(context));
        _logger = logger ?? throw new ArgumentNullException(nameof(logger));
    }
    
    public IQueryable<Order> GetAll()
    {
        return _context.Orders.AsNoTracking();
    }
    
    public async Task<Order?> GetByIdAsync(Guid id, CancellationToken cancellationToken = default)
    {
        _logger.LogDebug("Retrieving order {OrderId}", id);
        
        return await _context.Orders
            .Include(o => o.Items)
            .FirstOrDefaultAsync(o => o.Id == id, cancellationToken);
    }
    
    public async Task<Order> AddAsync(Order order, CancellationToken cancellationToken = default)
    {
        _logger.LogDebug("Adding order {OrderId}", order.Id);
        
        var entry = await _context.Orders.AddAsync(order, cancellationToken);
        return entry.Entity;
    }
    
    public async Task UpdateAsync(Order order, CancellationToken cancellationToken = default)
    {
        _logger.LogDebug("Updating order {OrderId}", order.Id);
        _context.Orders.Update(order);
    }
    
    public async Task DeleteAsync(Order order, CancellationToken cancellationToken = default)
    {
        _logger.LogDebug("Deleting order {OrderId}", order.Id);
        _context.Orders.Remove(order);
    }
    
    public async Task SaveChangesAsync(CancellationToken cancellationToken = default)
    {
        try
        {
            await _context.SaveChangesAsync(cancellationToken);
            _logger.LogDebug("Changes saved successfully");
        }
        catch (DbUpdateConcurrencyException ex)
        {
            _logger.LogError(ex, "Concurrency conflict occurred");
            throw;
        }
    }
}
```

### Query Extension Methods (Infrastructure Layer)

Create reusable query filters in `Extensions/` folder:

```csharp
// File: OrderQueryExtensions.cs
public static class OrderQueryExtensions
{
    public static IQueryable<Order> WithId(this IQueryable<Order> query, Guid id)
    {
        return query.Where(o => o.Id == id);
    }
    
    public static IQueryable<Order> WithCustomerId(this IQueryable<Order> query, Guid customerId)
    {
        return query.Where(o => o.CustomerId == customerId);
    }
    
    public static IQueryable<Order> WithStatus(this IQueryable<Order> query, OrderStatus status)
    {
        return query.Where(o => o.Status == status);
    }
    
    public static IQueryable<Order> CreatedAfter(this IQueryable<Order> query, DateTime date)
    {
        return query.Where(o => o.CreatedDate >= date);
    }
    
    public static IQueryable<Order> WithItems(this IQueryable<Order> query)
    {
        return query.Include(o => o.Items);
    }
    
    public static IQueryable<Order> WithCustomer(this IQueryable<Order> query)
    {
        return query.Include(o => o.Customer);
    }
    
    public static IQueryable<Order> OrderByCreatedDate(
        this IQueryable<Order> query, 
        bool descending = true)
    {
        return descending 
            ? query.OrderByDescending(o => o.CreatedDate)
            : query.OrderBy(o => o.CreatedDate);
    }
    
    public static IQueryable<Order> WithPagination(
        this IQueryable<Order> query, 
        int page, 
        int pageSize)
    {
        return query.Skip((page - 1) * pageSize).Take(pageSize);
    }
}
```

### Usage in Application Layer

```csharp
public class OrderService : IOrderService
{
    private readonly IOrderRepository _orderRepository;
    private readonly IMapper _mapper;
    
    public async Task<PagedResponse<OrderDto>> GetOrdersAsync(
        GetOrdersRequest request,
        CancellationToken cancellationToken)
    {
        var query = _orderRepository.GetAll();
        
        // Compose query using extensions
        if (request.CustomerId.HasValue)
            query = query.WithCustomerId(request.CustomerId.Value);
            
        if (request.Status.HasValue)
            query = query.WithStatus(request.Status.Value);
            
        if (request.FromDate.HasValue)
            query = query.CreatedAfter(request.FromDate.Value);
        
        // Get total count
        var totalCount = await query.CountAsync(cancellationToken);
        
        // Apply sorting and pagination
        var orders = await query
            .OrderByCreatedDate()
            .WithPagination(request.Page, request.PageSize)
            .WithItems()
            .ToListAsync(cancellationToken);
        
        var orderDtos = _mapper.Map<List<OrderDto>>(orders);
        
        return PagedResponse<OrderDto>.Create(
            orderDtos, 
            request.Page, 
            request.PageSize, 
            totalCount);
    }
}
```

---

## 8. Application Services

### Service Structure

```csharp
public interface IOrderService
{
    Task<OrderDto> GetByIdAsync(Guid id, CancellationToken cancellationToken = default);
    Task<PagedResponse<OrderDto>> GetOrdersAsync(GetOrdersRequest request, CancellationToken cancellationToken = default);
    Task<OrderDto> CreateOrderAsync(CreateOrderRequest request, CancellationToken cancellationToken = default);
    Task<OrderDto> UpdateOrderAsync(Guid id, UpdateOrderRequest request, CancellationToken cancellationToken = default);
    Task DeleteOrderAsync(Guid id, CancellationToken cancellationToken = default);
}

public class OrderService : IOrderService
{
    private readonly IOrderRepository _orderRepository;
    private readonly ICustomerRepository _customerRepository;
    private readonly IMapper _mapper;
    private readonly ILogger<OrderService> _logger;
    
    public OrderService(
        IOrderRepository orderRepository,
        ICustomerRepository customerRepository,
        IMapper mapper,
        ILogger<OrderService> logger)
    {
        _orderRepository = orderRepository ?? throw new ArgumentNullException(nameof(orderRepository));
        _customerRepository = customerRepository ?? throw new ArgumentNullException(nameof(customerRepository));
        _mapper = mapper ?? throw new ArgumentNullException(nameof(mapper));
        _logger = logger ?? throw new ArgumentNullException(nameof(logger));
    }
    
    public async Task<OrderDto> CreateOrderAsync(
        CreateOrderRequest request, 
        CancellationToken cancellationToken = default)
    {
        _logger.LogInformation(
            "Creating order for customer {CustomerId} with {ItemCount} items",
            request.CustomerId, 
            request.Items.Count);
        
        try
        {
            // Validate customer exists
            var customer = await _customerRepository.GetByIdAsync(
                request.CustomerId, 
                cancellationToken);
                
            if (customer == null)
            {
                throw new NotFoundException(
                    $"Customer with ID {request.CustomerId} not found");
            }
            
            // Create domain entity using factory method
            var order = Order.Create(request.CustomerId);
            
            // Apply business logic through domain entity
            foreach (var itemRequest in request.Items)
            {
                var result = order.AddItem(
                    itemRequest.ProductId,
                    itemRequest.Quantity,
                    itemRequest.UnitPrice);
                    
                if (!result.IsSuccess)
                {
                    throw new DomainException(result.Error);
                }
            }
            
            // Persist
            await _orderRepository.AddAsync(order, cancellationToken);
            await _orderRepository.SaveChangesAsync(cancellationToken);
            
            _logger.LogInformation(
                "Order {OrderId} created successfully", 
                order.Id);
            
            // Return DTO
            return _mapper.Map<OrderDto>(order);
        }
        catch (DomainException ex)
        {
            _logger.LogWarning(
                ex, 
                "Domain validation failed for customer {CustomerId}",
                request.CustomerId);
            throw;
        }
        catch (Exception ex)
        {
            _logger.LogError(
                ex, 
                "Error creating order for customer {CustomerId}",
                request.CustomerId);
            throw;
        }
    }
}
```

---

## 9. DTOs & Mapping

### Request DTOs

```csharp
// Use records for immutability
public record CreateOrderRequest
{
    public Guid CustomerId { get; init; }
    public List<CreateOrderItemRequest> Items { get; init; } = new();
}

public record CreateOrderItemRequest
{
    public Guid ProductId { get; init; }
    public int Quantity { get; init; }
    public decimal UnitPrice { get; init; }
}

public record UpdateOrderRequest
{
    public List<UpdateOrderItemRequest> Items { get; init; } = new();
}

public record GetOrdersRequest
{
    public Guid? CustomerId { get; init; }
    public OrderStatus? Status { get; init; }
    public DateTime? FromDate { get; init; }
    public DateTime? ToDate { get; init; }
    public int Page { get; init; } = 1;
    public int PageSize { get; init; } = 10;
}
```

### Response DTOs

```csharp
public record OrderDto
{
    public Guid Id { get; init; }
    public Guid CustomerId { get; init; }
    public DateTime CreatedDate { get; init; }
    public string Status { get; init; } = string.Empty;
    public decimal TotalAmount { get; init; }
    public List<OrderItemDto> Items { get; init; } = new();
}

public record OrderItemDto
{
    public Guid ProductId { get; init; }
    public string ProductName { get; init; } = string.Empty;
    public int Quantity { get; init; }
    public decimal UnitPrice { get; init; }
    public decimal TotalPrice { get; init; }
}
```

### AutoMapper Configuration

```csharp
public class OrderMappingProfile : Profile
{
    public OrderMappingProfile()
    {
        // Entity to DTO
        CreateMap<Order, OrderDto>()
            .ForMember(
                dest => dest.Status, 
                opt => opt.MapFrom(src => src.Status.ToString()))
            .ForMember(
                dest => dest.TotalAmount, 
                opt => opt.MapFrom(src => src.GetTotal()));
                
        CreateMap<OrderItem, OrderItemDto>()
            .ForMember(
                dest => dest.TotalPrice, 
                opt => opt.MapFrom(src => src.Quantity * src.UnitPrice));
    }
}
```

---

## 10. Entity Framework Core

### DbContext Configuration

```csharp
public class AppDbContext : DbContext
{
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<Customer> Customers => Set<Customer>();
    public DbSet<Product> Products => Set<Product>();
    
    public AppDbContext(DbContextOptions<AppDbContext> options) 
        : base(options)
    {
    }
    
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Apply all entity configurations from assembly
        modelBuilder.ApplyConfigurationsFromAssembly(
            typeof(AppDbContext).Assembly);
        
        // Global query filters
        modelBuilder.Entity<Order>()
            .HasQueryFilter(o => !o.IsDeleted);
            
        base.OnModelCreating(modelBuilder);
    }
    
    public override async Task<int> SaveChangesAsync(
        CancellationToken cancellationToken = default)
    {
        // Handle audit fields
        foreach (var entry in ChangeTracker.Entries<IAuditableEntity>())
        {
            switch (entry.State)
            {
                case EntityState.Added:
                    entry.Entity.CreatedDate = DateTime.UtcNow;
                    entry.Entity.CreatedBy = GetCurrentUser();
                    break;
                    
                case EntityState.Modified:
                    entry.Entity.ModifiedDate = DateTime.UtcNow;
                    entry.Entity.ModifiedBy = GetCurrentUser();
                    break;
            }
        }
        
        // Handle domain events
        var domainEntities = ChangeTracker.Entries<AggregateRoot>()
            .Where(x => x.Entity.DomainEvents.Any())
            .ToList();
            
        var domainEvents = domainEntities
            .SelectMany(x => x.Entity.DomainEvents)
            .ToList();
            
        domainEntities.ForEach(entity => entity.Entity.ClearDomainEvents());
        
        var result = await base.SaveChangesAsync(cancellationToken);
        
        // Publish domain events after successful save
        foreach (var domainEvent in domainEvents)
        {
            // Publish event (use MediatR or custom event dispatcher)
            await PublishDomainEvent(domainEvent);
        }
        
        return result;
    }
    
    private string GetCurrentUser()
    {
        // Get from HttpContext or other source
        return "system";
    }
    
    private async Task PublishDomainEvent(IDomainEvent domainEvent)
    {
        // Implementation depends on your event system
        // Could use MediatR, custom event bus, etc.
    }
}
```

### Entity Configuration

```csharp
public class OrderConfiguration : IEntityTypeConfiguration<Order>
{
    public void Configure(EntityTypeBuilder<Order> builder)
    {
        builder.HasKey(o => o.Id);
        
        builder.Property(o => o.Id)
            .ValueGeneratedNever(); // GUID generated in domain
            
        builder.Property(o => o.CustomerId)
            .IsRequired();
            
        builder.Property(o => o.CreatedDate)
            .IsRequired();
            
        builder.Property(o => o.Status)
            .IsRequired()
            .HasConversion<string>()
            .HasMaxLength(50);
        
        // Configure owned entities (aggregate members)
        builder.OwnsMany(o => o.Items, item =>
        {
            item.WithOwner().HasForeignKey("OrderId");
            item.Property<Guid>("Id");
            
            item.Property(i => i.ProductId).IsRequired();
            item.Property(i => i.Quantity).IsRequired();
            item.Property(i => i.UnitPrice)
                .IsRequired()
                .HasColumnType("decimal(18,2)");
        });
        
        // Indexes
        builder.HasIndex(o => o.CustomerId);
        builder.HasIndex(o => o.CreatedDate);
        builder.HasIndex(o => o.Status);
        
        // Table name
        builder.ToTable("Orders");
        
        // Ignore domain events (not persisted)
        builder.Ignore(o => o.DomainEvents);
    }
}
```

---

## 11. Validation

### FluentValidation

```csharp
public class CreateOrderRequestValidator : AbstractValidator<CreateOrderRequest>
{
    public CreateOrderRequestValidator()
    {
        RuleFor(x => x.CustomerId)
            .NotEmpty()
            .WithMessage("Customer ID is required");
            
        RuleFor(x => x.Items)
            .NotEmpty()
            .WithMessage("Order must contain at least one item")
            .Must(items => items.Count <= 100)
            .WithMessage("Order cannot exceed 100 items");
            
        RuleForEach(x => x.Items)
            .SetValidator(new CreateOrderItemRequestValidator());
    }
}

public class CreateOrderItemRequestValidator 
    : AbstractValidator<CreateOrderItemRequest>
{
    public CreateOrderItemRequestValidator()
    {
        RuleFor(x => x.ProductId)
            .NotEmpty()
            .WithMessage("Product ID is required");
            
        RuleFor(x => x.Quantity)
            .GreaterThan(0)
            .WithMessage("Quantity must be greater than 0")
            .LessThanOrEqualTo(1000)
            .WithMessage("Quantity cannot exceed 1000");
            
        RuleFor(x => x.UnitPrice)
            .GreaterThan(0)
            .WithMessage("Unit price must be greater than 0");
    }
}
```

### Validation Filter

```csharp
public class ValidationFilter : IAsyncActionFilter
{
    public async Task OnActionExecutionAsync(
        ActionExecutingContext context,
        ActionExecutionDelegate next)
    {
        if (!context.ModelState.IsValid)
        {
            var errors = context.ModelState.Values
                .SelectMany(v => v.Errors)
                .Select(e => e.ErrorMessage)
                .ToList();
                
            var response = ApiResponse<string>.Fail(
                errors, 
                "Validation failed");
                
            context.Result = new BadRequestObjectResult(response);
            return;
        }
        
        await next();
    }
}
```

---

## 12. API Controllers

### Controller Standards

```csharp
[ApiController]
[Route("api/[controller]")]
[Produces("application/json")]
public class OrdersController : ControllerBase
{
    private readonly IOrderService _orderService;
    private readonly ILogger<OrdersController> _logger;
    
    public OrdersController(
        IOrderService orderService,
        ILogger<OrdersController> logger)
    {
        _orderService = orderService ?? 
            throw new ArgumentNullException(nameof(orderService));
        _logger = logger ?? 
            throw new ArgumentNullException(nameof(logger));
    }
    
    /// <summary>
    /// Retrieves an order by ID
    /// </summary>
    /// <param name="id">Order unique identifier</param>
    /// <param name="cancellationToken">Cancellation token</param>
    /// <returns>Order details</returns>
    [HttpGet("{id:guid}")]
    [ProducesResponseType(typeof(ApiResponse<OrderDto>), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ApiResponse<string>), StatusCodes.Status404NotFound)]
    public async Task<ActionResult<ApiResponse<OrderDto>>> GetById(
        [FromRoute] Guid id,
        CancellationToken cancellationToken)
    {
        _logger.LogDebug("Getting order {OrderId}", id);
        
        var order = await _orderService.GetByIdAsync(id, cancellationToken);
        
        if (order == null)
        {
            return NotFound(ApiResponse<string>.Fail("Order not found"));
        }
        
        return Ok(ApiResponse<OrderDto>.Ok(order));
    }
    
    /// <summary>
    /// Creates a new order
    /// </summary>
    [HttpPost]
    [Authorize(Roles = "Customer,Admin")]
    [ProducesResponseType(typeof(ApiResponse<OrderDto>), StatusCodes.Status201Created)]
    [ProducesResponseType(typeof(ApiResponse<string>), StatusCodes.Status400BadRequest)]
    public async Task<ActionResult<ApiResponse<OrderDto>>> Create(
        [FromBody] CreateOrderRequest request,
        CancellationToken cancellationToken)
    {
        _logger.LogInformation(
            "Creating order for customer {CustomerId}",
            request.CustomerId);
        
        var order = await _orderService.CreateOrderAsync(
            request, 
            cancellationToken);
        
        return CreatedAtAction(
            nameof(GetById),
            new { id = order.Id },
            ApiResponse<OrderDto>.Ok(order, "Order created successfully"));
    }
}
```

### API Response Wrapper

```csharp
public class ApiResponse<T>
{
    public bool Success { get; set; }
    public string? Message { get; set; }
    public T? Data { get; set; }
    public List<string> Errors { get; set; } = new();
    public DateTime Timestamp { get; set; } = DateTime.UtcNow;
    
    public static ApiResponse<T> Ok(T data, string? message = null)
    {
        return new ApiResponse<T>
        {
            Success = true,
            Data = data,
            Message = message
        };
    }
    
    public static ApiResponse<T> Fail(string error, string? message = null)
    {
        return new ApiResponse<T>
        {
            Success = false,
            Message = message,
            Errors = new List<string> { error }
        };
    }
    
    public static ApiResponse<T> Fail(List<string> errors, string? message = null)
    {
        return new ApiResponse<T>
        {
            Success = false,
            Message = message,
            Errors = errors
        };
    }
}

public class PagedResponse<T> : ApiResponse<List<T>>
{
    public int Page { get; set; }
    public int PageSize { get; set; }
    public int TotalRecords { get; set; }
    public int TotalPages { get; set; }
    public bool HasNextPage { get; set; }
    public bool HasPreviousPage { get; set; }
    
    public static PagedResponse<T> Create(
        List<T> data,
        int page,
        int pageSize,
        int totalRecords)
    {
        var totalPages = (int)Math.Ceiling(totalRecords / (double)pageSize);
        
        return new PagedResponse<T>
        {
            Success = true,
            Data = data,
            Page = page,
            PageSize = pageSize,
            TotalRecords = totalRecords,
            TotalPages = totalPages,
            HasNextPage = page < totalPages,
            HasPreviousPage = page > 1
        };
    }
}
```

---

## 13. Asynchronous Programming

### Best Practices

**DO:**
- Use `async/await` for I/O operations
- Include `CancellationToken` parameters
- Return `Task` or `Task<T>`
- Use `Async` suffix in method names

**DON'T:**
- Use `.Result` or `.Wait()`
- Use `async void` (except event handlers)
- Create unnecessary async wrappers

```csharp
// ✅ GOOD
public async Task<OrderDto> GetByIdAsync(
    Guid id,
    CancellationToken cancellationToken = default)
{
    var order = await _repository.GetByIdAsync(id, cancellationToken);
    return _mapper.Map<OrderDto>(order);
}

// ❌ BAD - Blocking call
public OrderDto GetById(Guid id)
{
    var order = _repository.GetByIdAsync(id).Result; // Deadlock risk!
    return _mapper.Map<OrderDto>(order);
}

// ✅ GOOD - Parallel execution
public async Task<(OrderDto Order, CustomerDto Customer)> GetOrderWithCustomerAsync(
    Guid orderId)
{
    var orderTask = _orderRepository.GetByIdAsync(orderId);
    var customerTask = _customerRepository.GetByOrderIdAsync(orderId);
    
    await Task.WhenAll(orderTask, customerTask);
    
    return (
        _mapper.Map<OrderDto>(await orderTask),
        _mapper.Map<CustomerDto>(await customerTask)
    );
}
```

---

## 14. Exception Handling

### Global Exception Middleware

```csharp
public class GlobalExceptionHandlingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<GlobalExceptionHandlingMiddleware> _logger;
    private readonly IHostEnvironment _environment;
    
    public GlobalExceptionHandlingMiddleware(
        RequestDelegate next,
        ILogger<GlobalExceptionHandlingMiddleware> logger,
        IHostEnvironment environment)
    {
        _next = next;
        _logger = logger;
        _environment = environment;
    }
    
    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (Exception ex)
        {
            await HandleExceptionAsync(context, ex);
        }
    }
    
    private async Task HandleExceptionAsync(
        HttpContext context,
        Exception exception)
    {
        _logger.LogError(exception, "Unhandled exception occurred");
        
        context.Response.ContentType = "application/json";
        
        var (statusCode, response) = exception switch
        {
            DomainException domainEx => (
                StatusCodes.Status400BadRequest,
                ApiResponse<string>.Fail(domainEx.Message, "Business rule violation")
            ),
            ValidationException validationEx => (
                StatusCodes.Status400BadRequest,
                ApiResponse<string>.Fail(
                    validationEx.Errors.Select(e => e.ErrorMessage).ToList(),
                    "Validation failed")
            ),
            NotFoundException notFoundEx => (
                StatusCodes.Status404NotFound,
                ApiResponse<string>.Fail(notFoundEx.Message, "Resource not found")
            ),
            UnauthorizedAccessException => (
                StatusCodes.Status401Unauthorized,
                ApiResponse<string>.Fail("Unauthorized access")
            ),
            _ => (
                StatusCodes.Status500InternalServerError,
                ApiResponse<string>.Fail(
                    _environment.IsDevelopment() 
                        ? exception.Message 
                        : "An error occurred")
            )
        };
        
        context.Response.StatusCode = statusCode;
        
        await context.Response.WriteAsJsonAsync(response);
    }
}
```

### Custom Exceptions

```csharp
// Domain exceptions
public class DomainException : Exception
{
    public DomainException(string message) : base(message) { }
}

public class NotFoundException : Exception
{
    public NotFoundException(string message) : base(message) { }
    
    public NotFoundException(string entityName, object id)
        : base($"{entityName} with ID '{id}' not found") { }
}

// Result pattern (alternative to exceptions)
public class Result
{
    public bool IsSuccess { get; }
    public string Error { get; }
    
    protected Result(bool isSuccess, string error)
    {
        IsSuccess = isSuccess;
        Error = error;
    }
    
    public static Result Success() => new(true, string.Empty);
    public static Result Fail(string error) => new(false, error);
}

public class Result<T> : Result
{
    public T? Value { get; }
    
    private Result(bool isSuccess, T? value, string error)
        : base(isSuccess, error)
    {
        Value = value;
    }
    
    public static Result<T> Success(T value) => 
        new(true, value, string.Empty);
        
    public static new Result<T> Fail(string error) => 
        new(false, default, error);
}
```

---

## 15. Dependency Injection

### Service Registration

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

// Add services
builder.Services.AddApplicationServices();
builder.Services.AddInfrastructureServices(builder.Configuration);
builder.Services.AddControllers();

var app = builder.Build();
app.UseMiddleware<GlobalExceptionHandlingMiddleware>();
app.MapControllers();
app.Run();

// Extension methods
public static class ServiceCollectionExtensions
{
    public static IServiceCollection AddApplicationServices(
        this IServiceCollection services)
    {
        // Application services (Scoped - per request)
        services.AddScoped<IOrderService, OrderService>();
        services.AddScoped<ICustomerService, CustomerService>();
        
        // AutoMapper (Singleton - thread-safe)
        services.AddAutoMapper(typeof(OrderMappingProfile).Assembly);
        
        // FluentValidation (Singleton - stateless)
        services.AddValidatorsFromAssemblyContaining<CreateOrderRequestValidator>();
        services.AddFluentValidationAutoValidation();
        
        return services;
    }
    
    public static IServiceCollection AddInfrastructureServices(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        // DbContext (Scoped - per request)
        services.AddDbContext<AppDbContext>(options =>
        {
            options.UseSqlServer(
                configuration.GetConnectionString("DefaultConnection"));
        });
        
        // Repositories (Scoped - tied to DbContext)
        services.AddScoped<IOrderRepository, OrderRepository>();
        services.AddScoped<ICustomerRepository, CustomerRepository>();
        
        // External services
        services.AddHttpClient<IEmailService, EmailService>();
        
        return services;
    }
}
```

### Service Lifetimes

| Service Type | Lifetime | Reason |
|-------------|----------|---------|
| Controllers | Scoped | Per request |
| Application Services | Scoped | Per request, uses DbContext |
| Repositories | Scoped | Tied to DbContext |
| DbContext | Scoped | Per request |
| AutoMapper | Singleton | Thread-safe, stateless |
| Validators | Singleton | Thread-safe, stateless |
| Logger | Singleton | Built-in registration |

---

## 16. Logging

### Structured Logging

```csharp
public class OrderService : IOrderService
{
    private readonly ILogger<OrderService> _logger;
    
    public async Task<OrderDto> CreateOrderAsync(
        CreateOrderRequest request,
        CancellationToken cancellationToken)
    {
        // ✅ Structured logging with parameters
        _logger.LogInformation(
            "Creating order for customer {CustomerId} with {ItemCount} items",
            request.CustomerId,
            request.Items.Count);
        
        try
        {
            // Business logic...
            
            _logger.LogInformation(
                "Order {OrderId} created successfully for customer {CustomerId}",
                order.Id,
                request.CustomerId);
            
            return _mapper.Map<OrderDto>(order);
        }
        catch (DomainException ex)
        {
            _logger.LogWarning(
                ex,
                "Domain validation failed for customer {CustomerId}: {ErrorMessage}",
                request.CustomerId,
                ex.Message);
            throw;
        }
        catch (Exception ex)
        {
            _logger.LogError(
                ex,
                "Unexpected error creating order for customer {CustomerId}",
                request.CustomerId);
            throw;
        }
    }
}
```

### Log Levels

| Level | Usage |
|-------|-------|
| **Trace** | Very detailed debugging |
| **Debug** | Development debugging |
| **Information** | General flow tracking |
| **Warning** | Unusual but handled situations |
| **Error** | Errors and exceptions |
| **Critical** | Critical failures |

---

## 17. Security

### Authentication & Authorization

```csharp
// Controller with authorization
[Authorize]
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    [HttpGet]
    [Authorize(Policy = "CanViewOrders")]
    public async Task<IActionResult> GetOrders()
    {
        // User can only see their own orders unless admin
        if (!User.IsInRole("Admin"))
        {
            var userId = GetCurrentUserId();
            // Filter by user
        }
        
        // Implementation...
    }
    
    [HttpPost]
    [Authorize(Roles = "Customer,Admin")]
    public async Task<IActionResult> Create([FromBody] CreateOrderRequest request)
    {
        // Ensure user can only create for themselves
        if (!User.IsInRole("Admin"))
        {
            request = request with { CustomerId = GetCurrentUserId() };
        }
        
        // Implementation...
    }
    
    private Guid GetCurrentUserId()
    {
        var userIdClaim = User.FindFirst(ClaimTypes.NameIdentifier);
        return Guid.Parse(userIdClaim?.Value ?? 
            throw new UnauthorizedAccessException("User ID not found"));
    }
}
```

---

## 18. Testing

### Unit Test Example

```csharp
public class OrderServiceTests
{
    private readonly Mock<IOrderRepository> _orderRepositoryMock;
    private readonly Mock<ICustomerRepository> _customerRepositoryMock;
    private readonly Mock<IMapper> _mapperMock;
    private readonly Mock<ILogger<OrderService>> _loggerMock;
    private readonly OrderService _sut;
    
    public OrderServiceTests()
    {
        _orderRepositoryMock = new Mock<IOrderRepository>();
        _customerRepositoryMock = new Mock<ICustomerRepository>();
        _mapperMock = new Mock<IMapper>();
        _loggerMock = new Mock<ILogger<OrderService>>();
        
        _sut = new OrderService(
            _orderRepositoryMock.Object,
            _customerRepositoryMock.Object,
            _mapperMock.Object,
            _loggerMock.Object);
    }
    
    [Fact]
    public async Task CreateOrderAsync_WithValidRequest_ShouldReturnOrderDto()
    {
        // Arrange
        var customerId = Guid.NewGuid();
        var request = new CreateOrderRequest
        {
            CustomerId = customerId,
            Items = new List<CreateOrderItemRequest>
            {
                new() { ProductId = Guid.NewGuid(), Quantity = 2, UnitPrice = 10.50m }
            }
        };
        
        var customer = new Customer(customerId, "Test Customer");
        var expectedDto = new OrderDto 
        { 
            Id = Guid.NewGuid(), 
            CustomerId = customerId 
        };
        
        _customerRepositoryMock
            .Setup(x => x.GetByIdAsync(customerId, It.IsAny<CancellationToken>()))
            .ReturnsAsync(customer);
            
        _mapperMock
            .Setup(x => x.Map<OrderDto>(It.IsAny<Order>()))
            .Returns(expectedDto);
        
        // Act
        var result = await _sut.CreateOrderAsync(request, CancellationToken.None);
        
        // Assert
        Assert.NotNull(result);
        Assert.Equal(expectedDto.CustomerId, result.CustomerId);
        
        _orderRepositoryMock.Verify(
            x => x.AddAsync(It.IsAny<Order>(), It.IsAny<CancellationToken>()), 
            Times.Once);
        _orderRepositoryMock.Verify(
            x => x.SaveChangesAsync(It.IsAny<CancellationToken>()), 
            Times.Once);
    }
    
    [Fact]
    public async Task CreateOrderAsync_WithInvalidCustomerId_ShouldThrowNotFoundException()
    {
        // Arrange
        var request = new CreateOrderRequest
        {
            CustomerId = Guid.NewGuid(),
            Items = new List<CreateOrderItemRequest>
            {
                new() { ProductId = Guid.NewGuid(), Quantity = 1, UnitPrice = 10m }
            }
        };
        
        _customerRepositoryMock
            .Setup(x => x.GetByIdAsync(request.CustomerId, It.IsAny<CancellationToken>()))
            .ReturnsAsync((Customer?)null);
        
        // Act & Assert
        await Assert.ThrowsAsync<NotFoundException>(() => 
            _sut.CreateOrderAsync(request, CancellationToken.None));
    }
}
```

### Domain Entity Tests

```csharp
public class OrderTests
{
    [Fact]
    public void Create_ShouldReturnNewOrder()
    {
        // Arrange
        var customerId = Guid.NewGuid();
        
        // Act
        var order = Order.Create(customerId);
        
        // Assert
        Assert.NotEqual(Guid.Empty, order.Id);
        Assert.Equal(customerId, order.CustomerId);
        Assert.Equal(OrderStatus.Draft, order.Status);
        Assert.Empty(order.Items);
    }
    
    [Fact]
    public void AddItem_WithValidData_ShouldAddItem()
    {
        // Arrange
        var order = Order.Create(Guid.NewGuid());
        var productId = Guid.NewGuid();
        
        // Act
        var result = order.AddItem(productId, 2, 10.50m);
        
        // Assert
        Assert.True(result.IsSuccess);
        Assert.Single(order.Items);
        Assert.Equal(productId, order.Items.First().ProductId);
    }
    
    [Fact]
    public void AddItem_WhenOrderConfirmed_ShouldFail()
    {
        // Arrange
        var order = Order.Create(Guid.NewGuid());
        order.AddItem(Guid.NewGuid(), 1, 10m);
        order.Confirm();
        
        // Act
        var result = order.AddItem(Guid.NewGuid(), 1, 10m);
        
        // Assert
        Assert.False(result.IsSuccess);
        Assert.Contains("Cannot modify non-draft order", result.Error);
    }
}
```

---

## 19. Performance

### Database Optimization

```csharp
// ✅ GOOD - Select only needed fields
public async Task<List<OrderSummaryDto>> GetOrderSummariesAsync(Guid customerId)
{
    return await _context.Orders
        .Where(o => o.CustomerId == customerId)
        .Select(o => new OrderSummaryDto
        {
            Id = o.Id,
            OrderDate = o.CreatedDate,
            TotalAmount = o.Items.Sum(i => i.Quantity * i.UnitPrice),
            Status = o.Status.ToString()
        })
        .ToListAsync();
}

// ✅ GOOD - Use AsNoTracking for read-only
public async Task<List<OrderDto>> GetOrdersReadOnlyAsync()
{
    return await _context.Orders
        .AsNoTracking()
        .OrderByDescending(o => o.CreatedDate)
        .Take(100)
        .ToListAsync();
}

// ✅ GOOD - Use AsSplitQuery for multiple includes
public async Task<Order?> GetOrderWithDetailsAsync(Guid id)
{
    return await _context.Orders
        .Include(o => o.Items)
        .Include(o => o.Customer)
        .AsSplitQuery() // Prevents cartesian explosion
        .FirstOrDefaultAsync(o => o.Id == id);
}
```

### Caching

```csharp
public class OrderService : IOrderService
{
    private readonly IMemoryCache _cache;
    private readonly IOrderRepository _repository;
    
    public async Task<OrderDto?> GetByIdAsync(
        Guid id, 
        CancellationToken cancellationToken)
    {
        var cacheKey = $"order_{id}";
        
        if (_cache.TryGetValue(cacheKey, out OrderDto? cachedOrder))
        {
            return cachedOrder;
        }
        
        var order = await _repository.GetByIdAsync(id, cancellationToken);
        if (order == null) return null;
        
        var orderDto = _mapper.Map<OrderDto>(order);
        
        _cache.Set(
            cacheKey, 
            orderDto, 
            TimeSpan.FromMinutes(30));
        
        return orderDto;
    }
}
```

---

## 20. Code Review Checklist

### Architecture & Design

**Clean Architecture:**
- [ ] Dependencies flow inward (no outer layer dependencies in inner layers)
- [ ] Domain layer has no external dependencies
- [ ] Infrastructure implements interfaces defined in domain
- [ ] Application layer orchestrates but doesn't contain business logic

**DDD:**
- [ ] Business logic encapsulated in domain entities
- [ ] Aggregates properly defined with consistency boundaries
- [ ] Value objects used for concepts without identity
- [ ] Domain services used for multi-entity operations
- [ ] Repository interfaces in domain, implementations in infrastructure

### Code Quality

- [ ] Single Responsibility Principle followed
- [ ] Naming conventions consistent
- [ ] Methods reasonably sized (< 20 lines preferred)
- [ ] No magic numbers (use constants)
- [ ] Code is self-documenting with minimal comments

### Error Handling

- [ ] Exceptions handled at appropriate layers
- [ ] Custom exceptions for domain errors
- [ ] Global exception middleware configured
- [ ] Error messages user-friendly
- [ ] Sensitive data not exposed in errors

### Performance

- [ ] Async/await used for I/O operations
- [ ] CancellationToken passed through
- [ ] Database queries optimized (no N+1)
- [ ] AsNoTracking used for read-only queries
- [ ] Appropriate caching implemented

### Security

- [ ] Input validation implemented
- [ ] Authorization checks in place
- [ ] Parameterized queries used
- [ ] Sensitive data protected
- [ ] HTTPS enforced

### Testing

- [ ] Unit tests for domain logic
- [ ] Application service tests
- [ ] Integration tests for API
- [ ] Test coverage adequate (>80% for critical paths)
- [ ] Tests independent and reliable

---

## Summary

This document provides comprehensive standards for .NET Web APIs using **Clean Architecture** and **Domain-Driven Design (DDD)**.

### Key Takeaways

**Clean Architecture:**
- Focus on layer separation and dependency rules
- Inner layers never depend on outer layers
- Best for maintaining testability and framework independence

**Domain-Driven Design:**
- Focus on rich domain models with business logic
- Use entities, value objects, aggregates, and domain services
- Best for complex business domains

**Combined Approach:**
- Use Clean Architecture for structure
- Use DDD for domain modeling
- Result: Maintainable, testable, business-focused applications

### Project Structure Quick Reference

**Simple/CRUD Projects:**
```
API → Application → Domain (simple) → Infrastructure
```

**Complex Domain Projects:**
```
API → Businesslogic (Domain + Services) → Repository → Models
```

**Enterprise Projects:**
```
API → Application → Domain (rich DDD) → Infrastructure
```

### Final Guidelines

1. **Start simple** - Don't over-engineer
2. **Evolve as needed** - Add complexity when business requires it
3. **Be consistent** - Pick patterns and stick to them
4. **Focus on business value** - Architecture serves the business
5. **Test appropriately** - Test business logic thoroughly
6. **Document decisions** - Explain architectural choices

---

**Document Version:** 1.0  
**Last Updated:** October 2025  
**Save as:** `dotnet-coding-standards-clean-ddd.md`