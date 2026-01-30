# Code Review Guide

### Best Practices & Coding Standards

**Review Date:** January 29, 2026  
**Document Version:** 2.1

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Code Review Principles](#code-review-principles)
3. [Coding Standards](#coding-standards)
4. [Architecture & Design Patterns](#architecture--design-patterns)
5. [Layer-Specific Guidelines](#layer-specific-guidelines)
6. [Security Best Practices](#security-best-practices)
7. [Performance Optimization](#performance-optimization)
8. [Testing Standards](#testing-standards)
9. [Code Review Process](#code-review-process)
10. [Common Issues & Solutions](#common-issues--solutions)

---

## Executive Summary

This comprehensive code review guide evaluates the CompanyName.ProductName solution against industry best practices and established coding standards. The review focuses on architecture quality, code maintainability, performance optimization, and adherence to .NET conventions.

### Key Objectives

- Ensure code quality and maintainability
- Enforce consistent coding standards across the team
- Identify potential bugs and security vulnerabilities early
- Improve application performance and scalability
- Facilitate knowledge sharing among developers

### Key Focus Areas

- Asynchronous programming patterns
- Exception handling and error management
- API response patterns and standardization
- Object mapping and AutoMapper implementation
- Resource disposal and memory management
- Code complexity and method structure
- Naming conventions and code style
- Security and vulnerability prevention
- Performance optimization techniques
- Null safety and object reference checks
- Primary constructors (C# 12+)
- IQueryable repository pattern with extension methods

---

## Code Review Principles

### 1. Purpose of Code Review

Code review serves multiple critical purposes:

- **Quality Assurance:** Catch bugs and issues before they reach production
- **Knowledge Transfer:** Share domain knowledge and technical approaches
- **Maintainability:** Ensure code is readable and maintainable
- **Consistency:** Enforce coding standards and conventions
- **Mentorship:** Provide learning opportunities for team members
- **Collaboration:** Foster team communication and shared ownership

### 2. Code Review Mindset

#### For Code Authors

- **Be Open to Feedback:** View reviews as learning opportunities, not criticism
- **Provide Context:** Explain your approach, especially for complex changes
- **Keep Changes Focused:** Submit smaller, focused pull requests
- **Self-Review First:** Review your own code before requesting review
- **Respond Promptly:** Address feedback quickly to maintain momentum

#### For Code Reviewers

- **Be Constructive:** Focus on the code, not the person
- **Ask Questions:** Seek to understand before criticizing
- **Be Specific:** Point to exact lines and provide clear suggestions
- **Prioritize Issues:** Distinguish between blocking issues and suggestions
- **Acknowledge Good Work:** Praise good solutions and improvements

### 3. Review Priorities

Focus on these areas in order of importance:

1. **Critical Issues:** Security vulnerabilities, data corruption, crashes
2. **Functional Correctness:** Does it work as intended?
3. **Design & Architecture:** Is it well-structured and maintainable?
4. **Performance:** Are there obvious performance issues?
5. **Standards Compliance:** Does it follow coding conventions?
6. **Style & Formatting:** Consistent formatting (lowest priority)

---

## Coding Standards

### 1. Asynchronous Programming (Async/Await)

#### Requirement

All I/O-bound operations (database queries, API calls, file operations) must use async/await pattern to improve scalability and responsiveness.

#### Implementation Checklist

- [ ] All controller actions return `Task<IActionResult>` or `Task<ActionResult<T>>`
- [ ] Service methods performing I/O are async and return `Task` or `Task<T>`
- [ ] Repository methods use async Entity Framework methods (`ToListAsync`, `FirstOrDefaultAsync`, etc.)
- [ ] Avoid `async void` except for event handlers
- [ ] Use `ConfigureAwait(false)` in library code to avoid deadlocks
- [ ] Don't use `.Result` or `.Wait()` - use `await` instead
- [ ] Don't mix async and sync code unnecessarily

#### Correct Implementation Examples

```csharp
// ✓ CORRECT - Async controller action
[HttpGet("{id}")]
public async Task<ActionResult<OrderResponse>> GetOrder(int id)
{
    var order = await _orderService.GetOrderByIdAsync(id);
    
    if (order == null)
    {
        return NotFound(new ApiResponse<object>
        {
            Success = false,
            Message = $"Order with ID {id} not found"
        });
    }
    
    return Ok(new ApiResponse<OrderResponse>
    {
        Success = true,
        Data = order,
        Message = "Order retrieved successfully"
    });
}

// ✓ CORRECT - Async service method
public async Task<OrderResponse> GetOrderByIdAsync(int orderId)
{
    var order = await _orderRepository.GetByIdAsync(orderId);
    
    if (order == null)
    {
        throw new OrderNotFoundException(orderId);
    }
    
    return _mapper.Map<OrderResponse>(order);
}

// ✓ CORRECT - Async repository method
public async Task<Order> GetByIdAsync(int id)
{
    return await _context.Orders
        .Include(o => o.OrderItems)
        .ThenInclude(oi => oi.Product)
        .FirstOrDefaultAsync(o => o.Id == id);
}

// ✓ CORRECT - Async method with ConfigureAwait
public async Task<string> GetConfigurationValueAsync(string key)
{
    var value = await _configService
        .GetValueAsync(key)
        .ConfigureAwait(false);
    
    return value;
}
```

#### Common Mistakes to Avoid

```csharp
// ✗ WRONG - Using .Result (can cause deadlocks)
public OrderResponse GetOrder(int id)
{
    var order = _orderService.GetOrderByIdAsync(id).Result;
    return order;
}

// ✗ WRONG - Using async void
public async void ProcessOrder(int orderId)
{
    // Exceptions will crash the application
    await _orderService.ProcessAsync(orderId);
}

// ✗ WRONG - Mixing sync and async
public async Task<Order> GetOrder(int id)
{
    var order = _context.Orders.FirstOrDefault(o => o.Id == id);
    return await Task.FromResult(order);
}

// ✓ CORRECT - Fully async
public async Task<Order> GetOrder(int id)
{
    return await _context.Orders.FirstOrDefaultAsync(o => o.Id == id);
}
```

#### When to Use Async/Await

**Use Async:**
- Database operations (Entity Framework queries)
- HTTP calls (HttpClient requests)
- File I/O operations
- External service calls
- Long-running computations (use Task.Run for CPU-bound work)

**Don't Use Async:**
- Simple property getters/setters
- Pure calculations without I/O
- Methods that only call synchronous code
- Constructor methods (constructors cannot be async)

---

### 2. Null Safety and Object Reference Checks

#### Requirement

All object references must be checked for null to prevent NullReferenceException. Use modern C# null safety features.

#### Implementation Checklist

- [ ] Enable nullable reference types in project file
- [ ] Check method parameters for null
- [ ] Use null-coalescing operators (`??`, `??=`)
- [ ] Use null-conditional operators (`?.`, `?[]`)
- [ ] Use pattern matching for null checks
- [ ] Return empty collections instead of null
- [ ] Use `ArgumentNullException.ThrowIfNull` (C# 11+)
- [ ] Properly annotate nullable types

#### Enable Nullable Reference Types

```xml
<!-- In .csproj file -->
<PropertyGroup>
  <Nullable>enable</Nullable>
  <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
</PropertyGroup>
```

#### Null Check Patterns

```csharp
// ✓ CORRECT - Parameter null check (C# 11+)
public OrderService(IOrderRepository orderRepository, IMapper mapper)
{
    _orderRepository = orderRepository ?? throw new ArgumentNullException(nameof(orderRepository));
    _mapper = mapper ?? throw new ArgumentNullException(nameof(mapper));
}

// ✓ CORRECT - Using ArgumentNullException.ThrowIfNull (C# 11+)
public OrderService(IOrderRepository orderRepository, IMapper mapper)
{
    ArgumentNullException.ThrowIfNull(orderRepository);
    ArgumentNullException.ThrowIfNull(mapper);
    
    _orderRepository = orderRepository;
    _mapper = mapper;
}

// ✓ CORRECT - Null-conditional operator
public string? GetCustomerEmail(Order? order)
{
    return order?.Customer?.Email;
}

// ✓ CORRECT - Null-coalescing operator
public string GetCustomerName(Order? order)
{
    return order?.Customer?.Name ?? "Unknown Customer";
}

// ✓ CORRECT - Null-coalescing assignment
public List<Order> GetOrders(Customer? customer)
{
    customer ??= GetDefaultCustomer();
    return customer.Orders ?? new List<Order>();
}

// ✓ CORRECT - Pattern matching for null check
public decimal CalculateDiscount(Order? order)
{
    if (order is null)
    {
        return 0;
    }
    
    return order.Total * 0.1m;
}

// ✓ CORRECT - Pattern matching with not null
public void ProcessOrder(Order? order)
{
    if (order is not null && order.Status == OrderStatus.Pending)
    {
        // Process order
    }
}

// ✓ CORRECT - Return empty collection instead of null
public List<Order> GetOrdersByCustomer(int customerId)
{
    var customer = _customerRepository.GetById(customerId);
    return customer?.Orders ?? new List<Order>();
    // Or: return customer?.Orders ?? Enumerable.Empty<Order>().ToList();
}

// ✓ CORRECT - Guard clause pattern
public void UpdateOrder(Order? order, decimal newTotal)
{
    if (order is null)
    {
        throw new ArgumentNullException(nameof(order));
    }
    
    if (newTotal <= 0)
    {
        throw new ArgumentException("Total must be positive", nameof(newTotal));
    }
    
    order.Total = newTotal;
}

// ✓ CORRECT - Nullable reference type annotations
public class OrderService
{
    public async Task<Order?> GetOrderByIdAsync(int orderId)
    {
        return await _orderRepository.GetByIdAsync(orderId);
    }
    
    public async Task<List<Order>> GetOrdersAsync(string? searchTerm = null)
    {
        if (searchTerm is null)
        {
            return await _orderRepository.GetAllAsync();
        }
        
        return await _orderRepository.SearchAsync(searchTerm);
    }
}

// ✗ WRONG - Not checking for null
public string GetCustomerFullName(Order order)
{
    return order.Customer.FirstName + " " + order.Customer.LastName;
    // NullReferenceException if order or Customer is null!
}

// ✗ WRONG - Returning null from collection methods
public List<Order>? GetOrders(int customerId)
{
    var customer = _customerRepository.GetById(customerId);
    return customer?.Orders; // Returns null if customer not found
}
```

#### Null-Forgiving Operator (Use Sparingly)

```csharp
// Use null-forgiving operator (!) only when you're certain the value is not null
public void ProcessOrder(Order order)
{
    // Only use ! when you're absolutely certain it's not null
    var customerName = order.Customer!.Name;
    
    // Better: Check for null first
    if (order.Customer is not null)
    {
        var name = order.Customer.Name;
    }
}
```

---

### 3. Primary Constructors (C# 12+)

#### Requirement

Use primary constructors for dependency injection in services and controllers to reduce boilerplate code.

#### Implementation Checklist

- [ ] Use primary constructors in services, controllers, and repositories
- [ ] Capture primary constructor parameters in private fields when needed
- [ ] Combine with dependency injection
- [ ] Use for simple initialization scenarios
- [ ] Add validation in constructor body when needed

#### Primary Constructor Examples

```csharp
// ✓ CORRECT - Primary constructor in service
public class OrderService(
    IOrderRepository orderRepository,
    ICustomerRepository customerRepository,
    IMapper mapper,
    ILogger<OrderService> logger) : IOrderService
{
    // No need to declare fields - parameters are automatically available
    public async Task<OrderResponse> GetOrderByIdAsync(int orderId)
    {
        var order = await orderRepository.GetByIdAsync(orderId);
        
        if (order == null)
        {
            logger.LogWarning("Order not found: {OrderId}", orderId);
            throw new OrderNotFoundException(orderId);
        }
        
        return mapper.Map<OrderResponse>(order);
    }
    
    public async Task<OrderResponse> CreateOrderAsync(CreateOrderRequest request)
    {
        var customer = await customerRepository.GetByIdAsync(request.CustomerId);
        if (customer == null)
        {
            throw new CustomerNotFoundException(request.CustomerId);
        }
        
        var order = mapper.Map<OrderEntity>(request);
        await orderRepository.AddAsync(order);
        
        logger.LogInformation("Order created: {OrderNumber}", order.OrderNumber);
        
        return mapper.Map<OrderResponse>(order);
    }
}

// ✓ CORRECT - Primary constructor in controller
[ApiController]
[Route("api/[controller]")]
public class OrdersController(
    IOrderService orderService,
    ILogger<OrdersController> logger) : ControllerBase
{
    [HttpGet("{id}")]
    public async Task<ActionResult<ApiResponse<OrderResponse>>> GetOrder(int id)
    {
        logger.LogInformation("Getting order with ID: {OrderId}", id);
        
        var order = await orderService.GetOrderByIdAsync(id);
        
        return Ok(ApiResponse<OrderResponse>.SuccessResponse(
            order,
            "Order retrieved successfully"));
    }
}

// ✓ CORRECT - Primary constructor in repository
public class OrderRepository(ApplicationDbContext context) 
    : Repository<OrderEntity>(context), IOrderRepository
{
    public async Task<OrderEntity?> GetOrderWithDetailsAsync(int orderId)
    {
        return await context.Orders
            .Include(o => o.Customer)
            .Include(o => o.OrderItems)
                .ThenInclude(oi => oi.Product)
            .FirstOrDefaultAsync(o => o.Id == orderId);
    }
}

// ✓ CORRECT - Primary constructor with validation
public class PaymentProcessor(
    IPaymentGateway paymentGateway,
    IConfiguration configuration)
{
    private readonly decimal _maxAmount = configuration.GetValue<decimal>("Payment:MaxAmount");
    
    public PaymentProcessor() : this(null!, null!)
    {
        throw new InvalidOperationException(
            "PaymentProcessor requires dependencies");
    }
    
    public async Task<PaymentResult> ProcessPaymentAsync(decimal amount)
    {
        if (amount > _maxAmount)
        {
            throw new InvalidOperationException(
                $"Amount {amount} exceeds maximum {_maxAmount}");
        }
        
        return await paymentGateway.ProcessAsync(amount);
    }
}

// ✓ CORRECT - Primary constructor with field capture
public class CachedOrderService(
    IOrderRepository orderRepository,
    IMemoryCache cache,
    ILogger<CachedOrderService> logger) : IOrderService
{
    private readonly TimeSpan _cacheExpiration = TimeSpan.FromMinutes(5);
    
    public async Task<Order?> GetOrderByIdAsync(int orderId)
    {
        var cacheKey = $"order_{orderId}";
        
        if (cache.TryGetValue(cacheKey, out Order? cachedOrder))
        {
            logger.LogDebug("Order {OrderId} found in cache", orderId);
            return cachedOrder;
        }
        
        var order = await orderRepository.GetByIdAsync(orderId);
        
        if (order != null)
        {
            cache.Set(cacheKey, order, _cacheExpiration);
            logger.LogDebug("Order {OrderId} cached", orderId);
        }
        
        return order;
    }
}

// Old style for comparison (still valid but more verbose)
public class OrderService : IOrderService
{
    private readonly IOrderRepository _orderRepository;
    private readonly IMapper _mapper;
    private readonly ILogger<OrderService> _logger;
    
    public OrderService(
        IOrderRepository orderRepository,
        IMapper mapper,
        ILogger<OrderService> logger)
    {
        _orderRepository = orderRepository;
        _mapper = mapper;
        _logger = logger;
    }
    
    public async Task<OrderResponse> GetOrderByIdAsync(int orderId)
    {
        var order = await _orderRepository.GetByIdAsync(orderId);
        
        if (order == null)
        {
            _logger.LogWarning("Order not found: {OrderId}", orderId);
            throw new OrderNotFoundException(orderId);
        }
        
        return _mapper.Map<OrderResponse>(order);
    }
}
```

---

### 4. Global Exception Handling

#### Requirement

Implement centralized exception handling using middleware. Controllers should not contain try-catch blocks for general exception handling.

#### Implementation Checklist

- [ ] Custom exception types created for business logic errors
- [ ] Global exception handling middleware implemented
- [ ] All exceptions logged with appropriate severity levels
- [ ] Consistent error response format returned
- [ ] Internal error details hidden in production environment
- [ ] Correlation IDs included for request tracking
- [ ] Different handling for different exception types

#### Custom Exception Examples

```csharp
// Base business exception
public abstract class BusinessException : Exception
{
    public string ErrorCode { get; }
    public int HttpStatusCode { get; }
    
    protected BusinessException(
        string message, 
        string errorCode, 
        int httpStatusCode = 400) 
        : base(message)
    {
        ErrorCode = errorCode;
        HttpStatusCode = httpStatusCode;
    }
}

// Specific business exceptions
public class OrderNotFoundException(int orderId)
    : BusinessException(
        $"Order with ID {orderId} not found.",
        "ORDER_NOT_FOUND",
        404)
{
    public int OrderId { get; } = orderId;
}

public class InsufficientInventoryException(
    string productCode,
    int requestedQuantity,
    int availableQuantity)
    : BusinessException(
        $"Insufficient inventory for product {productCode}. " +
        $"Requested: {requestedQuantity}, Available: {availableQuantity}",
        "INSUFFICIENT_INVENTORY",
        400)
{
    public string ProductCode { get; } = productCode;
    public int RequestedQuantity { get; } = requestedQuantity;
    public int AvailableQuantity { get; } = availableQuantity;
}

public class ValidationException(Dictionary<string, string[]> errors)
    : BusinessException("One or more validation errors occurred.", "VALIDATION_ERROR", 400)
{
    public Dictionary<string, string[]> ValidationErrors { get; } = errors;
}
```

#### Global Exception Middleware

```csharp
public class ExceptionHandlingMiddleware(
    RequestDelegate next,
    ILogger<ExceptionHandlingMiddleware> logger,
    IHostEnvironment environment)
{
    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await next(context);
        }
        catch (Exception ex)
        {
            await HandleExceptionAsync(context, ex);
        }
    }
    
    private async Task HandleExceptionAsync(HttpContext context, Exception exception)
    {
        var correlationId = context.TraceIdentifier;
        var response = context.Response;
        response.ContentType = "application/json";
        
        var errorResponse = new ApiResponse<object>
        {
            Success = false,
            CorrelationId = correlationId,
            Timestamp = DateTime.UtcNow
        };
        
        switch (exception)
        {
            case BusinessException businessEx:
                response.StatusCode = businessEx.HttpStatusCode;
                errorResponse.Message = businessEx.Message;
                errorResponse.Errors = new List<string> { businessEx.ErrorCode };
                
                logger.LogWarning(
                    exception,
                    "Business exception occurred. CorrelationId: {CorrelationId}, ErrorCode: {ErrorCode}",
                    correlationId,
                    businessEx.ErrorCode);
                break;
                
            case ValidationException validationEx:
                response.StatusCode = 400;
                errorResponse.Message = validationEx.Message;
                errorResponse.Errors = validationEx.ValidationErrors
                    .SelectMany(e => e.Value)
                    .ToList();
                
                logger.LogWarning(
                    exception,
                    "Validation exception occurred. CorrelationId: {CorrelationId}",
                    correlationId);
                break;
                
            case UnauthorizedAccessException:
                response.StatusCode = 401;
                errorResponse.Message = "Unauthorized access";
                
                logger.LogWarning(
                    exception,
                    "Unauthorized access attempt. CorrelationId: {CorrelationId}",
                    correlationId);
                break;
                
            default:
                response.StatusCode = 500;
                errorResponse.Message = environment.IsDevelopment()
                    ? exception.Message
                    : "An internal server error occurred";
                
                if (environment.IsDevelopment())
                {
                    errorResponse.Errors = new List<string> 
                    { 
                        exception.StackTrace ?? string.Empty
                    };
                }
                
                logger.LogError(
                    exception,
                    "Unhandled exception occurred. CorrelationId: {CorrelationId}",
                    correlationId);
                break;
        }
        
        await response.WriteAsync(
            JsonSerializer.Serialize(errorResponse, new JsonSerializerOptions
            {
                PropertyNamingPolicy = JsonNamingPolicy.CamelCase
            }));
    }
}

// Registration in Program.cs
app.UseMiddleware<ExceptionHandlingMiddleware>();
```

#### Controller Implementation (No Try-Catch Needed)

```csharp
// ✓ CORRECT - Let middleware handle exceptions
[HttpPost]
public async Task<ActionResult<ApiResponse<OrderResponse>>> CreateOrder(
    CreateOrderRequest request)
{
    // Validation happens via FluentValidation
    // Business exceptions thrown by service are caught by middleware
    var order = await _orderService.CreateOrderAsync(request);
    
    return CreatedAtAction(
        nameof(GetOrder),
        new { id = order.OrderId },
        new ApiResponse<OrderResponse>
        {
            Success = true,
            Data = order,
            Message = "Order created successfully"
        });
}

// ✗ WRONG - Don't add try-catch in controllers
[HttpPost]
public async Task<ActionResult<ApiResponse<OrderResponse>>> CreateOrder(
    CreateOrderRequest request)
{
    try
    {
        var order = await _orderService.CreateOrderAsync(request);
        return Ok(order);
    }
    catch (Exception ex)
    {
        // This defeats the purpose of global exception handling
        return StatusCode(500, ex.Message);
    }
}
```

---

### 5. Standardized API Response Pattern

#### Requirement

All API endpoints must return responses in a consistent format with success status, data, error messages, and metadata.

#### Implementation Checklist

- [ ] Generic `ApiResponse<T>` class created
- [ ] Include success flag, data, error details, and timestamp
- [ ] Use consistent HTTP status codes
- [ ] Include correlation IDs for request tracking
- [ ] Provide clear error messages for failed requests
- [ ] Support pagination metadata for list endpoints
- [ ] Include validation errors in structured format

#### ApiResponse Model

```csharp
public class ApiResponse<T>
{
    public bool Success { get; set; }
    public T? Data { get; set; }
    public string Message { get; set; } = string.Empty;
    public List<string> Errors { get; set; } = new();
    public DateTime Timestamp { get; set; }
    public string? CorrelationId { get; set; }
    public PaginationMetadata? Pagination { get; set; }
    
    public ApiResponse()
    {
        Timestamp = DateTime.UtcNow;
    }
    
    // Factory methods for common scenarios
    public static ApiResponse<T> SuccessResponse(T data, string? message = null)
    {
        return new ApiResponse<T>
        {
            Success = true,
            Data = data,
            Message = message ?? "Request completed successfully"
        };
    }
    
    public static ApiResponse<T> ErrorResponse(string message, List<string>? errors = null)
    {
        return new ApiResponse<T>
        {
            Success = false,
            Message = message,
            Errors = errors ?? new List<string>()
        };
    }
    
    public static ApiResponse<T> ValidationErrorResponse(
        Dictionary<string, string[]> validationErrors)
    {
        return new ApiResponse<T>
        {
            Success = false,
            Message = "Validation failed",
            Errors = validationErrors.SelectMany(e => e.Value).ToList()
        };
    }
}

public class PaginationMetadata
{
    public int CurrentPage { get; set; }
    public int PageSize { get; set; }
    public int TotalPages { get; set; }
    public int TotalCount { get; set; }
    public bool HasPrevious => CurrentPage > 1;
    public bool HasNext => CurrentPage < TotalPages;
}
```

#### Usage in Controllers

```csharp
// ✓ CORRECT - Single item response
[HttpGet("{id}")]
public async Task<ActionResult<ApiResponse<OrderResponse>>> GetOrder(int id)
{
    var order = await _orderService.GetOrderByIdAsync(id);
    
    return Ok(ApiResponse<OrderResponse>.SuccessResponse(
        order,
        "Order retrieved successfully"));
}

// ✓ CORRECT - List response with pagination
[HttpGet]
public async Task<ActionResult<ApiResponse<List<OrderResponse>>>> GetOrders(
    [FromQuery] int page = 1,
    [FromQuery] int pageSize = 10)
{
    var (orders, totalCount) = await _orderService.GetOrdersAsync(page, pageSize);
    
    var response = ApiResponse<List<OrderResponse>>.SuccessResponse(
        orders,
        "Orders retrieved successfully");
    
    response.Pagination = new PaginationMetadata
    {
        CurrentPage = page,
        PageSize = pageSize,
        TotalCount = totalCount,
        TotalPages = (int)Math.Ceiling(totalCount / (double)pageSize)
    };
    
    return Ok(response);
}

// ✓ CORRECT - Create response
[HttpPost]
public async Task<ActionResult<ApiResponse<OrderResponse>>> CreateOrder(
    CreateOrderRequest request)
{
    var order = await _orderService.CreateOrderAsync(request);
    
    return CreatedAtAction(
        nameof(GetOrder),
        new { id = order.OrderId },
        ApiResponse<OrderResponse>.SuccessResponse(
            order,
            "Order created successfully"));
}

// ✓ CORRECT - Delete response
[HttpDelete("{id}")]
public async Task<ActionResult<ApiResponse<object>>> DeleteOrder(int id)
{
    await _orderService.DeleteOrderAsync(id);
    
    return Ok(ApiResponse<object>.SuccessResponse(
        null,
        "Order deleted successfully"));
}
```

---

### 6. AutoMapper for Object Mapping

#### Requirement

Use AutoMapper for mapping between entities, DTOs, and domain models. Avoid manual property mapping.

#### Implementation Checklist

- [ ] Create mapping profiles for each domain area
- [ ] Register AutoMapper in dependency injection container
- [ ] Use `IMapper` interface in services
- [ ] Configure custom mappings for complex scenarios
- [ ] Use `ProjectTo` for queryable projections
- [ ] Avoid using AutoMapper for simple, single-property mappings
- [ ] Test complex mappings with unit tests

#### Mapping Profile Examples

```csharp
public class OrderProfile : Profile
{
    public OrderProfile()
    {
        // Simple mapping
        CreateMap<OrderEntity, OrderResponse>();
        CreateMap<CreateOrderRequest, OrderEntity>();
        
        // Custom mapping with ForMember
        CreateMap<OrderEntity, OrderDetailsResponse>()
            .ForMember(dest => dest.CustomerName,
                opt => opt.MapFrom(src => $"{src.Customer.FirstName} {src.Customer.LastName}"))
            .ForMember(dest => dest.TotalAmount,
                opt => opt.MapFrom(src => src.OrderItems.Sum(oi => oi.Quantity * oi.UnitPrice)))
            .ForMember(dest => dest.ItemCount,
                opt => opt.MapFrom(src => src.OrderItems.Count));
        
        // Flattening
        CreateMap<OrderEntity, OrderSummaryResponse>()
            .ForMember(dest => dest.CustomerEmail,
                opt => opt.MapFrom(src => src.Customer.Email))
            .ForMember(dest => dest.ShippingCity,
                opt => opt.MapFrom(src => src.ShippingAddress.City));
        
        // Reverse mapping
        CreateMap<UpdateOrderRequest, OrderEntity>()
            .ReverseMap();
        
        // Collection mapping
        CreateMap<OrderItemEntity, OrderItemResponse>();
        CreateMap<CreateOrderItemRequest, OrderItemEntity>();
    }
}

// Service Usage
public class OrderService(
    IOrderRepository orderRepository,
    IMapper mapper,
    IUnitOfWork unitOfWork) : IOrderService
{
    // ✓ CORRECT - Using AutoMapper
    public async Task<OrderResponse> GetOrderByIdAsync(int orderId)
    {
        var order = await orderRepository.GetByIdAsync(orderId);
        
        if (order == null)
        {
            throw new OrderNotFoundException(orderId);
        }
        
        return mapper.Map<OrderResponse>(order);
    }
    
    // ✓ CORRECT - Mapping collections
    public async Task<List<OrderResponse>> GetOrdersAsync()
    {
        var orders = await orderRepository.GetAllAsync();
        return mapper.Map<List<OrderResponse>>(orders);
    }
    
    // ✓ CORRECT - Using ProjectTo for queries
    public async Task<List<OrderSummaryResponse>> GetOrderSummariesAsync()
    {
        return await orderRepository
            .Get()
            .ProjectTo<OrderSummaryResponse>(mapper.ConfigurationProvider)
            .ToListAsync();
    }
}

// AutoMapper Registration in Program.cs
builder.Services.AddAutoMapper(typeof(Program).Assembly);
```

---

### 7. Proper Resource Disposal

#### Requirement

All disposable objects must be properly disposed to prevent memory leaks and resource exhaustion.

#### Implementation Checklist

- [ ] Use dependency injection for `DbContext` and `HttpClient`
- [ ] Use `using` statements for disposable resources
- [ ] Implement `IDisposable` for custom resource-holding classes
- [ ] Avoid manual disposal of DI-injected services
- [ ] Use `IAsyncDisposable` for async cleanup
- [ ] Never dispose of scoped services manually
- [ ] Use `HttpClientFactory` instead of creating HttpClient instances

#### Correct Patterns

```csharp
// ✓ CORRECT - Using statement for file operations
public async Task<string> ReadFileAsync(string filePath)
{
    using var stream = new FileStream(filePath, FileMode.Open, FileAccess.Read);
    using var reader = new StreamReader(stream);
    return await reader.ReadToEndAsync();
}

// ✓ CORRECT - Using HttpClientFactory (injected via DI)
public class ExternalApiService(IHttpClientFactory httpClientFactory)
{
    public async Task<string> GetDataAsync(string url)
    {
        var client = httpClientFactory.CreateClient("ExternalApi");
        var response = await client.GetAsync(url);
        response.EnsureSuccessStatusCode();
        return await response.Content.ReadAsStringAsync();
    }
}

// ✓ CORRECT - DbContext injected via DI (scoped lifetime)
public class OrderRepository(ApplicationDbContext context) : IOrderRepository
{
    // Will be disposed by DI container
    public async Task<Order?> GetByIdAsync(int id)
    {
        return await context.Orders.FindAsync(id);
    }
}

// ✓ CORRECT - Implementing IAsyncDisposable
public class AsyncResourceManager : IAsyncDisposable
{
    private readonly Stream _stream;
    private bool _disposed;
    
    public AsyncResourceManager(Stream stream)
    {
        _stream = stream;
    }
    
    public async ValueTask DisposeAsync()
    {
        if (!_disposed)
        {
            await _stream.DisposeAsync();
            _disposed = true;
        }
        
        GC.SuppressFinalize(this);
    }
}

// Usage with await using
public async Task ProcessAsync()
{
    await using var manager = new AsyncResourceManager(someStream);
    // Use manager
}

// ✗ WRONG - Creating DbContext manually
public async Task<Order> GetOrderAsync(int id)
{
    var context = new ApplicationDbContext();
    var order = await context.Orders.FindAsync(id);
    // Context is never disposed - MEMORY LEAK!
    return order;
}

// ✗ WRONG - Creating HttpClient directly
public async Task<string> CallApiAsync()
{
    var client = new HttpClient(); // Creates new connection every time
    var result = await client.GetStringAsync("https://api.example.com");
    client.Dispose();
    return result;
}
```

---

### 8. Method Length and Complexity

#### Requirement

Methods should not exceed 50 lines of code. Complex methods should be refactored into smaller, focused functions.

#### Implementation Checklist

- [ ] Keep methods focused on a single responsibility
- [ ] Extract complex logic into private helper methods
- [ ] Use meaningful method names that describe the operation
- [ ] Limit cyclomatic complexity (aim for complexity < 10)
- [ ] Reduce nesting depth (max 3-4 levels)
- [ ] Methods should fit on one screen without scrolling
- [ ] Each method should do one thing well

#### Refactoring Examples

```csharp
// ✓ CORRECT - Refactored into smaller, focused methods
public async Task<OrderResponse> ProcessOrder(CreateOrderRequest request)
{
    ValidateOrderRequest(request);
    
    var customer = await GetOrCreateCustomerAsync(request.CustomerEmail);
    await ValidateInventoryAsync(request.Items);
    
    var pricing = await CalculateOrderPricingAsync(request.Items, customer);
    var order = await CreateOrderEntityAsync(request, customer.Id, pricing);
    
    await _unitOfWork.SaveChangesAsync();
    
    return _mapper.Map<OrderResponse>(order);
}

private void ValidateOrderRequest(CreateOrderRequest request)
{
    ArgumentNullException.ThrowIfNull(request);
    
    if (string.IsNullOrEmpty(request.CustomerEmail))
        throw new ValidationException("Customer email is required");
    
    if (request.Items == null || request.Items.Count == 0)
        throw new ValidationException("Order must contain at least one item");
}

private async Task<Customer> GetOrCreateCustomerAsync(string email)
{
    var customer = await _customerRepository.GetByEmailAsync(email);
    
    if (customer == null)
    {
        customer = new Customer
        {
            Email = email,
            CreatedDate = DateTime.UtcNow
        };
        await _customerRepository.AddAsync(customer);
    }
    
    return customer;
}
```

---

### 9. Method Parameter Limits

#### Requirement

Methods should not have more than 5 parameters. Use parameter objects (POCOs) for methods requiring multiple inputs.

#### Implementation Checklist

- [ ] Create parameter objects for methods with many parameters
- [ ] Group related parameters into cohesive objects
- [ ] Use record types for immutable parameter objects
- [ ] Apply validation to parameter objects

#### Examples

```csharp
// ✗ WRONG - Too many parameters (8 parameters)
public async Task<Order> CreateOrder(
    int customerId,
    string productCode,
    int quantity,
    decimal price,
    string shippingAddress,
    string billingAddress,
    DateTime requestedDelivery,
    string specialInstructions)
{
    // Implementation
}

// ✓ CORRECT - Use record parameter object
public record CreateOrderParameters
{
    public required int CustomerId { get; init; }
    public required string ProductCode { get; init; }
    public required int Quantity { get; init; }
    public required decimal Price { get; init; }
    public required Address ShippingAddress { get; init; }
    public Address? BillingAddress { get; init; }
    public DateTime RequestedDelivery { get; init; }
    public string? SpecialInstructions { get; init; }
}

public async Task<Order> CreateOrder(CreateOrderParameters parameters)
{
    ArgumentNullException.ThrowIfNull(parameters);
    // Implementation
}

// ✓ CORRECT - Using request DTO
public class CreateOrderRequest
{
    [Required]
    public int CustomerId { get; set; }
    
    [Required]
    [MaxLength(50)]
    public string ProductCode { get; set; } = string.Empty;
    
    [Range(1, 1000)]
    public int Quantity { get; set; }
    
    [Range(0.01, 1000000)]
    public decimal Price { get; set; }
    
    [Required]
    public AddressRequest ShippingAddress { get; set; } = null!;
    
    public AddressRequest? BillingAddress { get; set; }
}

public async Task<OrderResponse> CreateOrder(CreateOrderRequest request)
{
    ArgumentNullException.ThrowIfNull(request);
    
    var order = _mapper.Map<OrderEntity>(request);
    await _orderRepository.AddAsync(order);
    await _unitOfWork.SaveChangesAsync();
    
    return _mapper.Map<OrderResponse>(order);
}
```

---

### 10. Naming Conventions

#### Requirement

Consistent naming conventions must be followed throughout the codebase for maintainability and readability.

#### Naming Convention Standards

| Element | Convention | Example | Notes |
|---------|-----------|---------|-------|
| Classes | PascalCase | `OrderService`, `CustomerRepository` | Descriptive, noun-based |
| Interfaces | PascalCase with I prefix | `IOrderService`, `IRepository<T>` | Start with 'I' |
| Methods | PascalCase | `GetOrderById`, `CreateCustomer` | Verb-based, action-oriented |
| Parameters | camelCase | `orderId`, `customerName`, `isActive` | Descriptive, lowercase first |
| Local Variables | camelCase | `totalAmount`, `itemCount` | Clear and concise |
| Private Fields | _camelCase | `_orderRepository`, `_mapper` | Prefix with underscore |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT`, `DEFAULT_TIMEOUT` | All caps, underscores |
| Properties | PascalCase | `OrderId`, `CustomerName`, `IsActive` | Descriptive, noun-based |
| Enums | PascalCase | `OrderStatus`, `PaymentMethod` | Singular noun |
| Enum Values | PascalCase | `Pending`, `Completed`, `Cancelled` | Descriptive |

#### Examples

```csharp
// ✓ CORRECT - Naming conventions
public class OrderService(
    IOrderRepository orderRepository,
    IMapper mapper,
    ILogger<OrderService> logger) : IOrderService
{
    private const int MAX_ITEMS_PER_ORDER = 100;
    
    public async Task<Order?> GetOrderByIdAsync(int orderId)
    {
        var order = await orderRepository.GetByIdAsync(orderId);
        
        if (order == null)
        {
            logger.LogWarning("Order not found: {OrderId}", orderId);
            return null;
        }
        
        return order;
    }
}

// Boolean naming
public bool IsActive { get; set; }
public bool HasDiscount { get; set; }
public bool CanProcess { get; set; }
public bool ShouldNotify { get; set; }

// Collection naming
public List<Order> Orders { get; set; } = new();
public IEnumerable<Customer> Customers { get; set; } = Enumerable.Empty<Customer>();
```

---
## Architecture & Design Patterns

### 1. Domain-Driven Design (DDD) Layered Architecture

#### Layer Structure
```
CompanyName.ProductName.API
CompanyName.ProductName.BusinessLogic
CompanyName.ProductName.Repository
CompanyName.ProductName.Models
CompanyName.ProductName.Common
```

#### Dependency Flow

Dependencies flow from outer layers to inner layers:
- **API Layer** → **BusinessLogic Layer**
- **BusinessLogic Layer** → **Repository Layer**
- **Repository Layer** → **Models Layer**
- **Common Layer** can be referenced by all layers

#### Layer Responsibilities

**API Layer:**
- Controllers and endpoints
- HTTP request/response handling
- API routing and versioning
- Input validation and model binding
- Authentication and authorization attributes

**BusinessLogic Layer:**
- Business rules and domain logic
- Service implementations (IOrderService, ICustomerService)
- Domain validations
- Business workflow orchestration
- Transaction coordination

**Repository Layer:**
- Data access implementations
- Entity Framework DbContext
- Repository pattern implementations
- Database query execution
- Extension methods for IQueryable
- Data persistence logic

**Models Layer:**
- Value objects
- DTOs (Data Transfer Objects)
- Request/Response models

**Common Layer:**
- Extension methods
- Utility classes
- Shared constants
- Helper functions
- Common interfaces
- Cross-cutting concerns

#### DDD Principles Applied

**Repository Pattern with IQueryable:**
- Repositories expose `IQueryable<T>` via `Get()` method
- Extension methods provide reusable query compositions
- Separates query construction from execution

**Dependency Injection:**
- All dependencies injected via constructors (or primary constructors)
- Interfaces defined in consuming layer
- Implementations in lower layers

**Separation of Concerns:**
- Each layer has a single, well-defined responsibility
- Business logic stays in BusinessLogic layer
- Data access stays in Repository layer

```csharp
// ✓ CORRECT - API depends on BusinessLogic
namespace CompanyName.ProductName.API.Controllers;

public class OrdersController(IOrderService orderService) : ControllerBase
{
    // Controller depends on service interface from BusinessLogic layer
}

// ✓ CORRECT - BusinessLogic depends on Repository interfaces
namespace CompanyName.ProductName.BusinessLogic.Services;

public class OrderService(
    IOrderRepository orderRepository,
    IUnitOfWork unitOfWork) : IOrderService
{
    // Service depends on repository interfaces, not implementations
}
```

---

### 2. Repository Pattern with IQueryable

#### Requirement

Repositories expose `IQueryable<T>` via a `Get()` method. Extension methods in the Data layer provide reusable query compositions.

#### Implementation Checklist

- [ ] Repository interface defines `IQueryable<T> Get()` method
- [ ] Extension methods created for each repository in Extensions folder
- [ ] Extension methods are composable and chainable
- [ ] Complex queries use extension methods for reusability
- [ ] Simple CRUD operations don't require IQueryable
- [ ] Extension methods handle null checks

#### Repository Interface Pattern

```csharp
// Generic repository interface
public interface IRepository<T> where T : class
{
    // IQueryable for flexible querying
    IQueryable<T> Get();
    
    // Simple CRUD operations
    Task<T?> GetByIdAsync(int id);
    Task AddAsync(T entity);
    Task AddRangeAsync(IEnumerable<T> entities);
    void Update(T entity);
    void Remove(T entity);
    void RemoveRange(IEnumerable<T> entities);
}

// Specific repository interface
public interface IOrderRepository : IRepository<OrderEntity>
{
    // Complex queries that don't benefit from IQueryable
    Task<OrderEntity?> GetOrderWithDetailsAsync(int orderId);
    Task<(IEnumerable<OrderEntity>, int)> GetPagedOrdersAsync(int page, int pageSize);
}

public interface IClientRepository : IRepository<Client>
{
    // IQueryable<Client> Get() inherited from IRepository<Client>
    // No additional methods needed if extension methods handle everything
}
```

#### Repository Implementation

```csharp
// Generic repository base class
public class Repository<T>(ApplicationDbContext context) : IRepository<T> 
    where T : class
{
    protected readonly DbSet<T> _dbSet = context.Set<T>();
    
    public virtual IQueryable<T> Get()
    {
        return _dbSet.AsQueryable();
    }
    
    public virtual async Task<T?> GetByIdAsync(int id)
    {
        return await _dbSet.FindAsync(id);
    }
    
    public virtual async Task AddAsync(T entity)
    {
        await _dbSet.AddAsync(entity);
    }
    
    public virtual async Task AddRangeAsync(IEnumerable<T> entities)
    {
        await _dbSet.AddRangeAsync(entities);
    }
    
    public virtual void Update(T entity)
    {
        _dbSet.Update(entity);
    }
    
    public virtual void Remove(T entity)
    {
        _dbSet.Remove(entity);
    }
    
    public virtual void RemoveRange(IEnumerable<T> entities)
    {
        _dbSet.RemoveRange(entities);
    }
}

// Specific repository implementation
public class OrderRepository(ApplicationDbContext context) 
    : Repository<OrderEntity>(context), IOrderRepository
{
    // Complex query that doesn't use IQueryable pattern
    public async Task<OrderEntity?> GetOrderWithDetailsAsync(int orderId)
    {
        return await _dbSet
            .Include(o => o.Customer)
            .Include(o => o.OrderItems)
                .ThenInclude(oi => oi.Product)
            .FirstOrDefaultAsync(o => o.Id == orderId);
    }
    
    public async Task<(IEnumerable<OrderEntity>, int)> GetPagedOrdersAsync(
        int page, 
        int pageSize)
    {
        var query = Get(); // Use IQueryable from base
        var totalCount = await query.CountAsync();
        
        var orders = await query
            .OrderByDescending(o => o.OrderDate)
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .ToListAsync();
        
        return (orders, totalCount);
    }
}

// Client repository (simple, uses only extension methods)
public class ClientRepository(ApplicationDbContext context) 
    : Repository<Client>(context), IClientRepository
{
    // No additional methods needed - all queries use extension methods
}
```

#### Extension Methods Pattern

```csharp
// File: CompanyName.ProductName.Repository/Extensions/ClientExtensions.cs
namespace CompanyName.ProductName.Repository.Extensions;

public static class ClientExtensions
{
    public static IQueryable<Client> WithId(this IQueryable<Client> query, int id)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Where(x => x.Id == id);
    }
    
    public static IQueryable<Client> WithEmail(this IQueryable<Client> query, string email)
    {
        ArgumentNullException.ThrowIfNull(query);
        
        if (string.IsNullOrWhiteSpace(email))
        {
            return query;
        }
        
        return query.Where(x => x.Email == email);
    }
    
    public static IQueryable<Client> WithActiveStatus(this IQueryable<Client> query)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Where(x => x.IsActive);
    }
    
    public static IQueryable<Client> CreatedInYear(this IQueryable<Client> query, int year)
    {
        ArgumentNullException.ThrowIfNull(query);
        
        var startDate = new DateTime(year, 1, 1);
        var endDate = new DateTime(year, 12, 31, 23, 59, 59);
        
        return query.Where(x => x.CreatedDate >= startDate && x.CreatedDate <= endDate);
    }
    
    public static IQueryable<Client> WithNameContaining(
        this IQueryable<Client> query, 
        string searchTerm)
    {
        ArgumentNullException.ThrowIfNull(query);
        
        if (string.IsNullOrWhiteSpace(searchTerm))
        {
            return query;
        }
        
        return query.Where(x => x.Name.Contains(searchTerm));
    }
    
    public static IQueryable<Client> OrderByName(this IQueryable<Client> query)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.OrderBy(x => x.Name);
    }
    
    public static IQueryable<Client> OrderByCreatedDate(
        this IQueryable<Client> query, 
        bool descending = false)
    {
        ArgumentNullException.ThrowIfNull(query);
        
        return descending 
            ? query.OrderByDescending(x => x.CreatedDate)
            : query.OrderBy(x => x.CreatedDate);
    }
    
    public static IQueryable<Client> IncludeOrders(this IQueryable<Client> query)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Include(x => x.Orders);
    }
    
    public static IQueryable<Client> IncludeFullDetails(this IQueryable<Client> query)
    {
        ArgumentNullException.ThrowIfNull(query);
        
        return query
            .Include(x => x.Orders)
                .ThenInclude(o => o.OrderItems)
            .Include(x => x.Address);
    }
}

// File: CompanyName.ProductName.Repository/Extensions/OrderExtensions.cs
namespace CompanyName.ProductName.Repository.Extensions;

public static class OrderExtensions
{
    public static IQueryable<OrderEntity> WithId(
        this IQueryable<OrderEntity> query, 
        int id)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Where(x => x.Id == id);
    }
    
    public static IQueryable<OrderEntity> WithOrderNumber(
        this IQueryable<OrderEntity> query, 
        string orderNumber)
    {
        ArgumentNullException.ThrowIfNull(query);
        
        if (string.IsNullOrWhiteSpace(orderNumber))
        {
            return query;
        }
        
        return query.Where(x => x.OrderNumber == orderNumber);
    }
    
    public static IQueryable<OrderEntity> WithCustomerId(
        this IQueryable<OrderEntity> query, 
        int customerId)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Where(x => x.CustomerId == customerId);
    }
    
    public static IQueryable<OrderEntity> WithStatus(
        this IQueryable<OrderEntity> query, 
        OrderStatus status)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Where(x => x.Status == status);
    }
    
    public static IQueryable<OrderEntity> CreatedBetween(
        this IQueryable<OrderEntity> query,
        DateTime startDate,
        DateTime endDate)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Where(x => x.OrderDate >= startDate && x.OrderDate <= endDate);
    }
    
    public static IQueryable<OrderEntity> CreatedInYear(
        this IQueryable<OrderEntity> query, 
        int year)
    {
        ArgumentNullException.ThrowIfNull(query);
        
        var startDate = new DateTime(year, 1, 1);
        var endDate = new DateTime(year, 12, 31, 23, 59, 59);
        
        return query.CreatedBetween(startDate, endDate);
    }
    
    public static IQueryable<OrderEntity> WithMinimumTotal(
        this IQueryable<OrderEntity> query, 
        decimal minimumTotal)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Where(x => x.Total >= minimumTotal);
    }
    
    public static IQueryable<OrderEntity> IncludeCustomer(
        this IQueryable<OrderEntity> query)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Include(x => x.Customer);
    }
    
    public static IQueryable<OrderEntity> IncludeItems(
        this IQueryable<OrderEntity> query)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Include(x => x.OrderItems);
    }
    
    public static IQueryable<OrderEntity> IncludeFullDetails(
        this IQueryable<OrderEntity> query)
    {
        ArgumentNullException.ThrowIfNull(query);
        
        return query
            .Include(x => x.Customer)
            .Include(x => x.OrderItems)
                .ThenInclude(oi => oi.Product);
    }
    
    public static IQueryable<OrderEntity> OrderByDateDescending(
        this IQueryable<OrderEntity> query)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.OrderByDescending(x => x.OrderDate);
    }
}
```

#### Service Layer Usage

```csharp
// Service using extension methods
public class ClientService(
    IClientRepository clientRepository,
    IMapper mapper,
    ILogger<ClientService> logger) : IClientService
{
    // Simple query with single extension method
    public async Task<Client?> GetClientByIdAsync(int id)
    {
        return await clientRepository
            .Get()
            .WithId(id)
            .FirstOrDefaultAsync();
    }
    
    // Complex query with multiple chained extension methods
    public async Task<List<ClientResponse>> GetActiveClientsCreatedInYearAsync(int year)
    {
        var clients = await clientRepository
            .Get()
            .WithActiveStatus()
            .CreatedInYear(year)
            .OrderByName()
            .ToListAsync();
        
        return mapper.Map<List<ClientResponse>>(clients);
    }
    
    // Query with eager loading
    public async Task<ClientDetailResponse?> GetClientWithOrdersAsync(int id)
    {
        var client = await clientRepository
            .Get()
            .WithId(id)
            .IncludeFullDetails()
            .FirstOrDefaultAsync();
        
        if (client == null)
        {
            logger.LogWarning("Client not found: {ClientId}", id);
            return null;
        }
        
        return mapper.Map<ClientDetailResponse>(client);
    }
    
    // Search with optional filter
    public async Task<List<ClientResponse>> SearchClientsAsync(string? searchTerm)
    {
        var query = clientRepository.Get();
        
        if (!string.IsNullOrWhiteSpace(searchTerm))
        {
            query = query.WithNameContaining(searchTerm);
        }
        
        var clients = await query
            .WithActiveStatus()
            .OrderByName()
            .ToListAsync();
        
        return mapper.Map<List<ClientResponse>>(clients);
    }
    
    // Pagination with extension methods
    public async Task<(List<ClientResponse>, int)> GetClientsPaginatedAsync(
        int page, 
        int pageSize)
    {
        var query = clientRepository
            .Get()
            .WithActiveStatus()
            .OrderByCreatedDate(descending: true);
        
        var totalCount = await query.CountAsync();
        
        var clients = await query
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .ToListAsync();
        
        var clientResponses = mapper.Map<List<ClientResponse>>(clients);
        
        return (clientResponses, totalCount);
    }
}

// Order service using extension methods
public class OrderService(
    IOrderRepository orderRepository,
    IMapper mapper) : IOrderService
{
    public async Task<List<OrderResponse>> GetOrdersByCustomerInYearAsync(
        int customerId, 
        int year)
    {
        var orders = await orderRepository
            .Get()
            .WithCustomerId(customerId)
            .CreatedInYear(year)
            .WithStatus(OrderStatus.Completed)
            .IncludeItems()
            .OrderByDateDescending()
            .ToListAsync();
        
        return mapper.Map<List<OrderResponse>>(orders);
    }
    
    public async Task<OrderEntity?> GetOrderByNumberAsync(string orderNumber)
    {
        return await orderRepository
            .Get()
            .WithOrderNumber(orderNumber)
            .IncludeFullDetails()
            .FirstOrDefaultAsync();
    }
    
    public async Task<List<OrderEntity>> GetHighValueOrdersAsync(decimal minimumTotal)
    {
        return await orderRepository
            .Get()
            .WithMinimumTotal(minimumTotal)
            .WithStatus(OrderStatus.Pending)
            .IncludeCustomer()
            .OrderByDateDescending()
            .ToListAsync();
    }
}
```

#### Benefits of IQueryable with Extension Methods

1. **Composability:** Extension methods can be chained together
2. **Reusability:** Common query logic is centralized
3. **Testability:** Extension methods are easy to unit test
4. **Readability:** Queries read like natural language
5. **Performance:** Queries are executed on the database, not in memory
6. **Maintainability:** Changes to query logic are made in one place
7. **Type Safety:** Compile-time checking of queries

---

### 3. Unit of Work Pattern

```csharp
public interface IUnitOfWork : IDisposable
{
    IOrderRepository Orders { get; }
    ICustomerRepository Customers { get; }
    IProductRepository Products { get; }
    
    Task<int> SaveChangesAsync();
    Task BeginTransactionAsync();
    Task CommitTransactionAsync();
    Task RollbackTransactionAsync();
}

public class UnitOfWork(
    ApplicationDbContext context,
    IOrderRepository orderRepository,
    ICustomerRepository customerRepository,
    IProductRepository productRepository) : IUnitOfWork
{
    private IDbContextTransaction? _transaction;
    
    public IOrderRepository Orders { get; } = orderRepository;
    public ICustomerRepository Customers { get; } = customerRepository;
    public IProductRepository Products { get; } = productRepository;
    
    public async Task<int> SaveChangesAsync()
    {
        return await context.SaveChangesAsync();
    }
    
    public async Task BeginTransactionAsync()
    {
        _transaction = await context.Database.BeginTransactionAsync();
    }
    
    public async Task CommitTransactionAsync()
    {
        if (_transaction == null)
        {
            throw new InvalidOperationException("Transaction not started");
        }
        
        try
        {
            await context.SaveChangesAsync();
            await _transaction.CommitAsync();
        }
        catch
        {
            await RollbackTransactionAsync();
            throw;
        }
        finally
        {
            await _transaction.DisposeAsync();
            _transaction = null;
        }
    }
    
    public async Task RollbackTransactionAsync()
    {
        if (_transaction != null)
        {
            await _transaction.RollbackAsync();
            await _transaction.DisposeAsync();
            _transaction = null;
        }
    }
    
    public void Dispose()
    {
        _transaction?.Dispose();
        context.Dispose();
    }
}

// Usage in Service
public class OrderService(IUnitOfWork unitOfWork, IMapper mapper) : IOrderService
{
    public async Task<OrderResponse> CreateOrderAsync(CreateOrderRequest request)
    {
        try
        {
            await unitOfWork.BeginTransactionAsync();
            
            var customer = await unitOfWork.Customers.GetByIdAsync(request.CustomerId);
            if (customer == null)
            {
                throw new CustomerNotFoundException(request.CustomerId);
            }
            
            var order = mapper.Map<OrderEntity>(request);
            await unitOfWork.Orders.AddAsync(order);
            
            // Update inventory
            foreach (var item in request.Items)
            {
                await unitOfWork.Products.UpdateStockAsync(item.ProductId, -item.Quantity);
            }
            
            await unitOfWork.CommitTransactionAsync();
            
            return mapper.Map<OrderResponse>(order);
        }
        catch
        {
            await unitOfWork.RollbackTransactionAsync();
            throw;
        }
    }
}
```

---

## Layer-Specific Guidelines

### 1. API Layer (CompanyName.ProductName.API)

#### Controllers

```csharp
[ApiController]
[Route("api/[controller]")]
[Produces("application/json")]
public class OrdersController(
    IOrderService orderService,
    ILogger<OrdersController> logger) : ControllerBase
{
    /// <summary>
    /// Gets an order by ID
    /// </summary>
    /// <param name="id">The order ID</param>
    /// <returns>The order details</returns>
    /// <response code="200">Returns the order</response>
    /// <response code="404">If the order is not found</response>
    [HttpGet("{id}")]
    [ProducesResponseType(typeof(ApiResponse<OrderResponse>), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ApiResponse<object>), StatusCodes.Status404NotFound)]
    public async Task<ActionResult<ApiResponse<OrderResponse>>> GetOrder(int id)
    {
        logger.LogInformation("Getting order with ID: {OrderId}", id);
        
        var order = await orderService.GetOrderByIdAsync(id);
        
        return Ok(ApiResponse<OrderResponse>.SuccessResponse(
            order,
            "Order retrieved successfully"));
    }
    
    /// <summary>
    /// Gets all orders with pagination
    /// </summary>
    [HttpGet]
    public async Task<ActionResult<ApiResponse<List<OrderResponse>>>> GetOrders(
        [FromQuery] int page = 1,
        [FromQuery] int pageSize = 10)
    {
        var (orders, totalCount) = await orderService.GetOrdersAsync(page, pageSize);
        
        var response = ApiResponse<List<OrderResponse>>.SuccessResponse(
            orders,
            "Orders retrieved successfully");
        
        response.Pagination = new PaginationMetadata
        {
            CurrentPage = page,
            PageSize = pageSize,
            TotalCount = totalCount,
            TotalPages = (int)Math.Ceiling(totalCount / (double)pageSize)
        };
        
        return Ok(response);
    }
    
    /// <summary>
    /// Creates a new order
    /// </summary>
    [HttpPost]
    [ProducesResponseType(typeof(ApiResponse<OrderResponse>), StatusCodes.Status201Created)]
    [ProducesResponseType(typeof(ApiResponse<object>), StatusCodes.Status400BadRequest)]
    public async Task<ActionResult<ApiResponse<OrderResponse>>> CreateOrder(
        [FromBody] CreateOrderRequest request)
    {
        logger.LogInformation("Creating order for customer: {CustomerId}", request.CustomerId);
        
        var order = await orderService.CreateOrderAsync(request);
        
        return CreatedAtAction(
            nameof(GetOrder),
            new { id = order.OrderId },
            ApiResponse<OrderResponse>.SuccessResponse(
                order,
                "Order created successfully"));
    }
}
```

---

### 2. Business Logic Layer (CompanyName.ProductName.BusinessLogic)

#### Services

```csharp
public interface IOrderService
{
    Task<OrderResponse?> GetOrderByIdAsync(int orderId);
    Task<(List<OrderResponse>, int)> GetOrdersAsync(int page, int pageSize);
    Task<OrderResponse> CreateOrderAsync(CreateOrderRequest request);
    Task<OrderResponse> UpdateOrderAsync(int orderId, UpdateOrderRequest request);
    Task DeleteOrderAsync(int orderId);
}

public class OrderService(
    IOrderRepository orderRepository,
    ICustomerRepository customerRepository,
    IMapper mapper,
    ILogger<OrderService> logger,
    IUnitOfWork unitOfWork) : IOrderService
{
    public async Task<OrderResponse?> GetOrderByIdAsync(int orderId)
    {
        var order = await orderRepository
            .Get()
            .WithId(orderId)
            .IncludeFullDetails()
            .FirstOrDefaultAsync();
        
        if (order == null)
        {
            logger.LogWarning("Order not found: {OrderId}", orderId);
            return null;
        }
        
        return mapper.Map<OrderResponse>(order);
    }
    
    public async Task<(List<OrderResponse>, int)> GetOrdersAsync(int page, int pageSize)
    {
        var query = orderRepository.Get();
        var totalCount = await query.CountAsync();
        
        var orders = await query
            .OrderByDateDescending()
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .ToListAsync();
        
        var orderResponses = mapper.Map<List<OrderResponse>>(orders);
        
        return (orderResponses, totalCount);
    }
    
    public async Task<OrderResponse> CreateOrderAsync(CreateOrderRequest request)
    {
        ArgumentNullException.ThrowIfNull(request);
        
        // Validate customer exists
        var customer = await customerRepository
            .Get()
            .WithId(request.CustomerId)
            .FirstOrDefaultAsync();
        
        if (customer == null)
        {
            throw new CustomerNotFoundException(request.CustomerId);
        }
        
        try
        {
            await unitOfWork.BeginTransactionAsync();
            
            var order = mapper.Map<OrderEntity>(request);
            order.OrderDate = DateTime.UtcNow;
            order.OrderNumber = await GenerateOrderNumberAsync();
            
            await orderRepository.AddAsync(order);
            await unitOfWork.CommitTransactionAsync();
            
            logger.LogInformation("Order created: {OrderNumber}", order.OrderNumber);
            
            return mapper.Map<OrderResponse>(order);
        }
        catch
        {
            await unitOfWork.RollbackTransactionAsync();
            throw;
        }
    }
    
    private async Task<string> GenerateOrderNumberAsync()
    {
        var date = DateTime.UtcNow;
        var count = await orderRepository
            .Get()
            .CreatedInYear(date.Year)
            .CountAsync();
        
        return $"ORD-{date:yyyyMMdd}-{count + 1:D5}";
    }
}
```

---

### 3. Repository Layer (CompanyName.ProductName.Repository)

#### DbContext Configuration

```csharp
public class ApplicationDbContext(DbContextOptions<ApplicationDbContext> options) 
    : DbContext(options)
{
    public DbSet<OrderEntity> Orders { get; set; } = null!;
    public DbSet<CustomerEntity> Customers { get; set; } = null!;
    public DbSet<ProductEntity> Products { get; set; } = null!;
    
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);
        
        // Apply all configurations from assembly
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(ApplicationDbContext).Assembly);
        
        // Global query filters
        modelBuilder.Entity<OrderEntity>()
            .HasQueryFilter(o => !o.IsDeleted);
    }
    
    public override async Task<int> SaveChangesAsync(
        CancellationToken cancellationToken = default)
    {
        // Set audit fields
        var entries = ChangeTracker.Entries()
            .Where(e => e.Entity is BaseEntity && (
                e.State == EntityState.Added || 
                e.State == EntityState.Modified));
        
        foreach (var entry in entries)
        {
            var entity = (BaseEntity)entry.Entity;
            
            if (entry.State == EntityState.Added)
            {
                entity.CreatedDate = DateTime.UtcNow;
            }
            
            entity.ModifiedDate = DateTime.UtcNow;
        }
        
        return await base.SaveChangesAsync(cancellationToken);
    }
}

// Entity Configuration
public class OrderConfiguration : IEntityTypeConfiguration<OrderEntity>
{
    public void Configure(EntityTypeBuilder<OrderEntity> builder)
    {
        builder.ToTable("Orders");
        
        builder.HasKey(o => o.Id);
        
        builder.Property(o => o.OrderNumber)
            .IsRequired()
            .HasMaxLength(50);
        
        builder.Property(o => o.Total)
            .HasColumnType("decimal(18,2)");
        
        builder.HasIndex(o => o.OrderNumber)
            .IsUnique();
        
        builder.HasOne(o => o.Customer)
            .WithMany(c => c.Orders)
            .HasForeignKey(o => o.CustomerId)
            .OnDelete(DeleteBehavior.Restrict);
    }
}
```

---

### 4. Models Layer (CompanyName.ProductName.Models)

#### DTOs and Entities

```csharp
// Request DTOs
public record CreateOrderRequest
{
    [Required]
    public int CustomerId { get; init; }
    
    [Required]
    [MinLength(1)]
    public List<CreateOrderItemRequest> Items { get; init; } = new();
    
    [Required]
    [MaxLength(500)]
    public string ShippingAddress { get; init; } = string.Empty;
}

// Response DTOs
public record OrderResponse
{
    public int OrderId { get; init; }
    public string OrderNumber { get; init; } = string.Empty;
    public DateTime OrderDate { get; init; }
    public decimal Total { get; init; }
    public OrderStatus Status { get; init; }
}

// Entity Models
public class OrderEntity : BaseEntity
{
    public int Id { get; set; }
    public string OrderNumber { get; set; } = string.Empty;
    public DateTime OrderDate { get; set; }
    public int CustomerId { get; set; }
    public decimal Total { get; set; }
    public OrderStatus Status { get; set; }
    
    // Navigation properties
    public CustomerEntity Customer { get; set; } = null!;
    public ICollection<OrderItemEntity> OrderItems { get; set; } = new List<OrderItemEntity>();
}

public class BaseEntity
{
    public DateTime CreatedDate { get; set; }
    public DateTime? ModifiedDate { get; set; }
    public bool IsDeleted { get; set; }
}

// Enums
public enum OrderStatus
{
    Pending = 0,
    Processing = 1,
    Shipped = 2,
    Delivered = 3,
    Cancelled = 4
}
```

---

## Security Best Practices

### 1. Input Validation

```csharp
// ✓ CORRECT - Model validation with data annotations
public class CreateOrderRequest
{
    [Required(ErrorMessage = "Customer ID is required")]
    [Range(1, int.MaxValue)]
    public int CustomerId { get; set; }
    
    [Required]
    [EmailAddress]
    [MaxLength(256)]
    public string CustomerEmail { get; set; } = string.Empty;
    
    [Required]
    [StringLength(500, MinimumLength = 10)]
    public string ShippingAddress { get; set; } = string.Empty;
}

// ✓ CORRECT - FluentValidation for complex scenarios
public class CreateOrderRequestValidator : AbstractValidator<CreateOrderRequest>
{
    public CreateOrderRequestValidator()
    {
        RuleFor(x => x.CustomerId)
            .GreaterThan(0)
            .WithMessage("Customer ID must be positive");
        
        RuleFor(x => x.Items)
            .NotEmpty()
            .Must(items => items.Count <= 100)
            .WithMessage("Order cannot contain more than 100 items");
    }
}
```

---

### 2. SQL Injection Prevention

```csharp
// ✓ CORRECT - Parameterized queries (EF Core handles this)
public async Task<Order?> GetOrderAsync(int orderId)
{
    return await _context.Orders
        .FirstOrDefaultAsync(o => o.Id == orderId);
}

// ✗ WRONG - String concatenation (SQL injection vulnerability)
public async Task<List<Order>> SearchOrdersAsync(string searchTerm)
{
    var sql = $"SELECT * FROM Orders WHERE OrderNumber LIKE '%{searchTerm}%'";
    return await _context.Orders.FromSqlRaw(sql).ToListAsync();
}
```

---

## Performance Optimization

### 1. Database Query Optimization

```csharp
// ✓ CORRECT - Projection to reduce data transfer
public async Task<List<OrderSummaryDto>> GetOrderSummariesAsync()
{
    return await _orderRepository
        .Get()
        .AsNoTracking()
        .Select(o => new OrderSummaryDto
        {
            OrderId = o.Id,
            OrderNumber = o.OrderNumber,
            Total = o.Total
        })
        .ToListAsync();
}

// ✓ CORRECT - Use extension methods with AsNoTracking for read-only
public async Task<List<Client>> GetActiveClientsAsync()
{
    return await _clientRepository
        .Get()
        .AsNoTracking()
        .WithActiveStatus()
        .OrderByName()
        .ToListAsync();
}
```

---

### 2. Caching

```csharp
// ✓ CORRECT - Memory caching
public class ProductService(
    IProductRepository productRepository,
    IMemoryCache cache)
{
    public async Task<Product?> GetProductAsync(int productId)
    {
        var cacheKey = $"product_{productId}";
        
        if (!cache.TryGetValue(cacheKey, out Product? product))
        {
            product = await productRepository
                .Get()
                .WithId(productId)
                .FirstOrDefaultAsync();
            
            if (product != null)
            {
                var cacheOptions = new MemoryCacheEntryOptions()
                    .SetSlidingExpiration(TimeSpan.FromMinutes(5))
                    .SetAbsoluteExpiration(TimeSpan.FromHours(1));
                
                cache.Set(cacheKey, product, cacheOptions);
            }
        }
        
        return product;
    }
}
```

---

## Testing Standards

### 1. Unit Testing

```csharp
public class OrderServiceTests
{
    private readonly Mock<IOrderRepository> _orderRepositoryMock;
    private readonly Mock<IMapper> _mapperMock;
    private readonly Mock<ILogger<OrderService>> _loggerMock;
    private readonly Mock<IUnitOfWork> _unitOfWorkMock;
    private readonly OrderService _orderService;
    
    public OrderServiceTests()
    {
        _orderRepositoryMock = new Mock<IOrderRepository>();
        _mapperMock = new Mock<IMapper>();
        _loggerMock = new Mock<ILogger<OrderService>>();
        _unitOfWorkMock = new Mock<IUnitOfWork>();
        
        _orderService = new OrderService(
            _orderRepositoryMock.Object,
            Mock.Of<ICustomerRepository>(),
            _mapperMock.Object,
            _loggerMock.Object,
            _unitOfWorkMock.Object);
    }
    
    [Fact]
    public async Task GetOrderByIdAsync_ValidId_ReturnsOrder()
    {
        // Arrange
        var orderId = 1;
        var order = new OrderEntity { Id = orderId, OrderNumber = "ORD-001" };
        var orderResponse = new OrderResponse { OrderId = orderId, OrderNumber = "ORD-001" };
        
        var mockQueryable = new List<OrderEntity> { order }.AsQueryable();
        
        _orderRepositoryMock
            .Setup(r => r.Get())
            .Returns(mockQueryable);
        
        _mapperMock
            .Setup(m => m.Map<OrderResponse>(order))
            .Returns(orderResponse);
        
        // Act
        var result = await _orderService.GetOrderByIdAsync(orderId);
        
        // Assert
        Assert.NotNull(result);
        Assert.Equal(orderId, result.OrderId);
    }
}
```

---

## Code Review Process

### 1. Pre-Review Checklist (Author)

- [ ] Code compiles without errors or warnings
- [ ] All tests pass locally
- [ ] Code follows naming conventions
- [ ] Added XML documentation for public methods
- [ ] Removed commented-out code
- [ ] Added/updated unit tests
- [ ] Null checks added where appropriate
- [ ] Primary constructors used where applicable
- [ ] Extension methods created for repository queries
- [ ] No security vulnerabilities

---

### 2. Review Checklist (Reviewer)

#### Functionality
- [ ] Code works as intended
- [ ] Null references properly checked
- [ ] Extension methods used appropriately

#### Design & Architecture
- [ ] IQueryable pattern used correctly
- [ ] Extension methods are composable
- [ ] Dependencies properly injected via primary constructors

#### Code Quality
- [ ] Methods are focused (< 50 lines)
- [ ] Naming is clear and consistent
- [ ] Null safety features utilized

#### Performance
- [ ] Async/await used appropriately
- [ ] Database queries optimized with extension methods
- [ ] AsNoTracking used for read-only queries

---

## Common Issues & Solutions

### 1. N+1 Query Problem

**Problem:**
```csharp
// ✗ WRONG - N+1 queries
public async Task<List<OrderDto>> GetOrdersAsync()
{
    var orders = await _context.Orders.ToListAsync();
    
    var orderDtos = new List<OrderDto>();
    foreach (var order in orders)
    {
        var customer = await _context.Customers
            .FirstOrDefaultAsync(c => c.Id == order.CustomerId);
        
        orderDtos.Add(new OrderDto
        {
            OrderNumber = order.OrderNumber,
            CustomerName = customer?.Name
        });
    }
    
    return orderDtos;
}
```

**Solution:**
```csharp
// ✓ CORRECT - Single query with extension method
public async Task<List<OrderDto>> GetOrdersAsync()
{
    return await _orderRepository
        .Get()
        .IncludeCustomer()
        .Select(o => new OrderDto
        {
            OrderNumber = o.OrderNumber,
            CustomerName = o.Customer.Name
        })
        .ToListAsync();
}
```

---

### 2. Improper Null Handling

**Problem:**
```csharp
// ✗ WRONG - Not checking for null
public string GetCustomerFullName(Order order)
{
    return order.Customer.FirstName + " " + order.Customer.LastName;
    // NullReferenceException if order or Customer is null!
}
```

**Solution:**
```csharp
// ✓ CORRECT - Null checks with pattern matching
public string GetCustomerFullName(Order? order)
{
    if (order?.Customer is null)
    {
        return "Unknown Customer";
    }
    
    return $"{order.Customer.FirstName} {order.Customer.LastName}".Trim();
}

// ✓ CORRECT - Null-coalescing
public string GetCustomerEmail(Order? order)
{
    return order?.Customer?.Email ?? "no-email@example.com";
}
```

---

**End of Document**

*This document is a living document and should be updated as coding standards evolve.*
