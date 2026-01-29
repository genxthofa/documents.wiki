# Code Review Guide
## CompanyName.ProductName Solution

### Best Practices & Coding Standards

**Review Date:** January 29, 2026  
**Document Version:** 2.0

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
11. [Tools & Automation](#tools--automation)
12. [Appendix](#appendix)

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

### 2. Global Exception Handling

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
public class OrderNotFoundException : BusinessException
{
    public int OrderId { get; }
    
    public OrderNotFoundException(int orderId)
        : base(
            $"Order with ID {orderId} not found.",
            "ORDER_NOT_FOUND",
            404)
    {
        OrderId = orderId;
    }
}

public class InsufficientInventoryException : BusinessException
{
    public string ProductCode { get; }
    public int RequestedQuantity { get; }
    public int AvailableQuantity { get; }
    
    public InsufficientInventoryException(
        string productCode,
        int requestedQuantity,
        int availableQuantity)
        : base(
            $"Insufficient inventory for product {productCode}. " +
            $"Requested: {requestedQuantity}, Available: {availableQuantity}",
            "INSUFFICIENT_INVENTORY",
            400)
    {
        ProductCode = productCode;
        RequestedQuantity = requestedQuantity;
        AvailableQuantity = availableQuantity;
    }
}

public class ValidationException : BusinessException
{
    public Dictionary<string, string[]> ValidationErrors { get; }
    
    public ValidationException(Dictionary<string, string[]> errors)
        : base("One or more validation errors occurred.", "VALIDATION_ERROR", 400)
    {
        ValidationErrors = errors;
    }
}
```

#### Global Exception Middleware

```csharp
public class ExceptionHandlingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<ExceptionHandlingMiddleware> _logger;
    private readonly IHostEnvironment _environment;
    
    public ExceptionHandlingMiddleware(
        RequestDelegate next,
        ILogger<ExceptionHandlingMiddleware> logger,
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
                
                _logger.LogWarning(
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
                
                _logger.LogWarning(
                    exception,
                    "Validation exception occurred. CorrelationId: {CorrelationId}",
                    correlationId);
                break;
                
            case UnauthorizedAccessException:
                response.StatusCode = 401;
                errorResponse.Message = "Unauthorized access";
                
                _logger.LogWarning(
                    exception,
                    "Unauthorized access attempt. CorrelationId: {CorrelationId}",
                    correlationId);
                break;
                
            default:
                response.StatusCode = 500;
                errorResponse.Message = _environment.IsDevelopment()
                    ? exception.Message
                    : "An internal server error occurred";
                
                if (_environment.IsDevelopment())
                {
                    errorResponse.Errors = new List<string> 
                    { 
                        exception.StackTrace 
                    };
                }
                
                _logger.LogError(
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

#### When to Use Try-Catch in Controllers

Only use try-catch for specific cleanup or retry logic:

```csharp
// ✓ ACCEPTABLE - Specific retry logic
[HttpPost("retry")]
public async Task<ActionResult> ProcessWithRetry(ProcessRequest request)
{
    int retryCount = 0;
    const int maxRetries = 3;
    
    while (retryCount < maxRetries)
    {
        try
        {
            await _externalService.ProcessAsync(request);
            return Ok();
        }
        catch (TransientException ex)
        {
            retryCount++;
            if (retryCount >= maxRetries)
            {
                throw; // Let middleware handle final failure
            }
            
            await Task.Delay(TimeSpan.FromSeconds(Math.Pow(2, retryCount)));
        }
    }
    
    return StatusCode(500);
}
```

---

### 3. Standardized API Response Pattern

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
    public T Data { get; set; }
    public string Message { get; set; }
    public List<string> Errors { get; set; }
    public DateTime Timestamp { get; set; }
    public string CorrelationId { get; set; }
    public PaginationMetadata Pagination { get; set; }
    
    public ApiResponse()
    {
        Timestamp = DateTime.UtcNow;
        Errors = new List<string>();
    }
    
    // Factory methods for common scenarios
    public static ApiResponse<T> SuccessResponse(T data, string message = null)
    {
        return new ApiResponse<T>
        {
            Success = true,
            Data = data,
            Message = message ?? "Request completed successfully"
        };
    }
    
    public static ApiResponse<T> ErrorResponse(string message, List<string> errors = null)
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

// ✓ CORRECT - Update response
[HttpPut("{id}")]
public async Task<ActionResult<ApiResponse<OrderResponse>>> UpdateOrder(
    int id,
    UpdateOrderRequest request)
{
    var order = await _orderService.UpdateOrderAsync(id, request);
    
    return Ok(ApiResponse<OrderResponse>.SuccessResponse(
        order,
        "Order updated successfully"));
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

#### HTTP Status Codes Reference

Use appropriate HTTP status codes:

| Status Code | Meaning | When to Use |
|------------|---------|-------------|
| 200 OK | Success | GET, PUT, PATCH operations |
| 201 Created | Resource created | POST operations |
| 204 No Content | Success, no body | DELETE operations |
| 400 Bad Request | Validation error | Invalid input data |
| 401 Unauthorized | Not authenticated | Missing/invalid credentials |
| 403 Forbidden | Not authorized | Authenticated but insufficient permissions |
| 404 Not Found | Resource doesn't exist | ID not found in database |
| 409 Conflict | Resource conflict | Duplicate email, concurrent update |
| 422 Unprocessable Entity | Semantic error | Valid format but business rule violation |
| 500 Internal Server Error | Server error | Unexpected exceptions |
| 503 Service Unavailable | Service down | Temporary maintenance or overload |

---

### 4. AutoMapper for Object Mapping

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
        
        // Ignore properties
        CreateMap<OrderEntity, OrderResponse>()
            .ForMember(dest => dest.InternalNotes,
                opt => opt.Ignore());
        
        // Conditional mapping
        CreateMap<OrderEntity, OrderResponse>()
            .ForMember(dest => dest.DiscountAmount,
                opt => opt.Condition(src => src.DiscountPercentage > 0))
            .ForMember(dest => dest.DiscountAmount,
                opt => opt.MapFrom(src => src.TotalAmount * src.DiscountPercentage / 100));
        
        // Collection mapping
        CreateMap<OrderItemEntity, OrderItemResponse>();
        CreateMap<CreateOrderItemRequest, OrderItemEntity>();
    }
}

public class CustomerProfile : Profile
{
    public CustomerProfile()
    {
        CreateMap<CustomerEntity, CustomerResponse>();
        CreateMap<CreateCustomerRequest, CustomerEntity>();
        
        // Value object mapping
        CreateMap<AddressEntity, AddressResponse>();
        CreateMap<AddressRequest, AddressEntity>();
    }
}
```

#### Service Usage

```csharp
public class OrderService : IOrderService
{
    private readonly IOrderRepository _orderRepository;
    private readonly IMapper _mapper;
    private readonly IUnitOfWork _unitOfWork;
    
    public OrderService(
        IOrderRepository orderRepository,
        IMapper mapper,
        IUnitOfWork unitOfWork)
    {
        _orderRepository = orderRepository;
        _mapper = mapper;
        _unitOfWork = unitOfWork;
    }
    
    // ✓ CORRECT - Using AutoMapper
    public async Task<OrderResponse> GetOrderByIdAsync(int orderId)
    {
        var order = await _orderRepository.GetByIdAsync(orderId);
        
        if (order == null)
        {
            throw new OrderNotFoundException(orderId);
        }
        
        return _mapper.Map<OrderResponse>(order);
    }
    
    // ✓ CORRECT - Mapping collections
    public async Task<List<OrderResponse>> GetOrdersAsync()
    {
        var orders = await _orderRepository.GetAllAsync();
        return _mapper.Map<List<OrderResponse>>(orders);
    }
    
    // ✓ CORRECT - Mapping request to entity
    public async Task<OrderResponse> CreateOrderAsync(CreateOrderRequest request)
    {
        var order = _mapper.Map<OrderEntity>(request);
        
        // Additional business logic
        order.OrderDate = DateTime.UtcNow;
        order.OrderNumber = await GenerateOrderNumberAsync();
        
        await _orderRepository.AddAsync(order);
        await _unitOfWork.SaveChangesAsync();
        
        return _mapper.Map<OrderResponse>(order);
    }
    
    // ✓ CORRECT - Using ProjectTo for queries
    public async Task<List<OrderSummaryResponse>> GetOrderSummariesAsync()
    {
        return await _orderRepository
            .GetQueryable()
            .ProjectTo<OrderSummaryResponse>(_mapper.ConfigurationProvider)
            .ToListAsync();
    }
    
    // ✗ WRONG - Manual mapping
    public async Task<OrderResponse> GetOrderByIdAsync(int orderId)
    {
        var order = await _orderRepository.GetByIdAsync(orderId);
        
        // Don't do manual mapping!
        return new OrderResponse
        {
            OrderId = order.Id,
            OrderNumber = order.OrderNumber,
            CustomerName = order.Customer.Name,
            // ... 20 more properties
        };
    }
}
```

#### AutoMapper Registration

```csharp
// Program.cs
builder.Services.AddAutoMapper(typeof(Program).Assembly);

// Or specify assemblies explicitly
builder.Services.AddAutoMapper(
    typeof(OrderProfile).Assembly,
    typeof(CustomerProfile).Assembly);
```

#### Advanced AutoMapper Techniques

```csharp
// Custom value resolver
public class FullNameResolver : IValueResolver<CustomerEntity, CustomerResponse, string>
{
    public string Resolve(
        CustomerEntity source,
        CustomerResponse destination,
        string destMember,
        ResolutionContext context)
    {
        return $"{source.FirstName} {source.LastName}".Trim();
    }
}

// Usage in profile
CreateMap<CustomerEntity, CustomerResponse>()
    .ForMember(dest => dest.FullName,
        opt => opt.MapFrom<FullNameResolver>());

// Type converter
public class StringToAddressConverter : ITypeConverter<string, AddressEntity>
{
    public AddressEntity Convert(
        string source,
        AddressEntity destination,
        ResolutionContext context)
    {
        // Parse address string and create AddressEntity
        var parts = source.Split(',');
        return new AddressEntity
        {
            Street = parts[0].Trim(),
            City = parts.Length > 1 ? parts[1].Trim() : string.Empty,
            // ...
        };
    }
}

// Usage in profile
CreateMap<string, AddressEntity>()
    .ConvertUsing<StringToAddressConverter>();
```

---

### 5. Proper Resource Disposal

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

// ✓ CORRECT - Using statement with multiple disposables
public async Task ProcessFileAsync(string inputPath, string outputPath)
{
    using var inputStream = new FileStream(inputPath, FileMode.Open);
    using var outputStream = new FileStream(outputPath, FileMode.Create);
    using var reader = new StreamReader(inputStream);
    using var writer = new StreamWriter(outputStream);
    
    string line;
    while ((line = await reader.ReadLineAsync()) != null)
    {
        await writer.WriteLineAsync(line.ToUpper());
    }
}

// ✓ CORRECT - Using HttpClientFactory (injected via DI)
public class ExternalApiService
{
    private readonly IHttpClientFactory _httpClientFactory;
    
    public ExternalApiService(IHttpClientFactory httpClientFactory)
    {
        _httpClientFactory = httpClientFactory;
    }
    
    public async Task<string> GetDataAsync(string url)
    {
        var client = _httpClientFactory.CreateClient("ExternalApi");
        var response = await client.GetAsync(url);
        response.EnsureSuccessStatusCode();
        return await response.Content.ReadAsStringAsync();
    }
}

// ✓ CORRECT - DbContext injected via DI (scoped lifetime)
public class OrderRepository : IOrderRepository
{
    private readonly ApplicationDbContext _context;
    
    public OrderRepository(ApplicationDbContext context)
    {
        _context = context; // Will be disposed by DI container
    }
    
    public async Task<Order> GetByIdAsync(int id)
    {
        return await _context.Orders.FindAsync(id);
    }
}

// ✓ CORRECT - Implementing IDisposable
public class CustomResourceManager : IDisposable
{
    private readonly FileStream _fileStream;
    private bool _disposed = false;
    
    public CustomResourceManager(string filePath)
    {
        _fileStream = new FileStream(filePath, FileMode.OpenOrCreate);
    }
    
    protected virtual void Dispose(bool disposing)
    {
        if (!_disposed)
        {
            if (disposing)
            {
                // Dispose managed resources
                _fileStream?.Dispose();
            }
            
            // Free unmanaged resources here if any
            
            _disposed = true;
        }
    }
    
    public void Dispose()
    {
        Dispose(true);
        GC.SuppressFinalize(this);
    }
}

// ✓ CORRECT - Implementing IAsyncDisposable
public class AsyncResourceManager : IAsyncDisposable
{
    private readonly Stream _stream;
    private bool _disposed = false;
    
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
```

#### Common Mistakes to Avoid

```csharp
// ✗ WRONG - Creating DbContext manually
public class OrderService
{
    public async Task<Order> GetOrderAsync(int id)
    {
        var context = new ApplicationDbContext();
        var order = await context.Orders.FindAsync(id);
        // Context is never disposed - MEMORY LEAK!
        return order;
    }
}

// ✗ WRONG - Creating HttpClient directly
public async Task<string> CallApiAsync()
{
    var client = new HttpClient(); // Creates new connection every time
    var result = await client.GetStringAsync("https://api.example.com");
    client.Dispose();
    return result;
}

// ✗ WRONG - Disposing DI-injected services
public class OrderController : ControllerBase
{
    private readonly IOrderService _orderService;
    
    public OrderController(IOrderService orderService)
    {
        _orderService = orderService;
    }
    
    protected override void Dispose(bool disposing)
    {
        if (disposing)
        {
            (_orderService as IDisposable)?.Dispose(); // DON'T DO THIS!
        }
        base.Dispose(disposing);
    }
}

// ✗ WRONG - Not disposing FileStream
public void WriteFile(string path, string content)
{
    var stream = new FileStream(path, FileMode.Create);
    var writer = new StreamWriter(stream);
    writer.Write(content);
    // Stream and writer never disposed - FILE HANDLE LEAK!
}
```

#### HttpClientFactory Configuration

```csharp
// Program.cs
builder.Services.AddHttpClient("ExternalApi", client =>
{
    client.BaseAddress = new Uri("https://api.example.com");
    client.DefaultRequestHeaders.Add("Accept", "application/json");
    client.Timeout = TimeSpan.FromSeconds(30);
});

// With Polly for resilience
builder.Services.AddHttpClient("ResilientApi")
    .AddTransientHttpErrorPolicy(policy =>
        policy.WaitAndRetryAsync(3, retryAttempt =>
            TimeSpan.FromSeconds(Math.Pow(2, retryAttempt))));
```

---

### 6. Method Length and Complexity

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

#### Cyclomatic Complexity Reference

| Complexity | Risk Level | Recommendation |
|-----------|-----------|----------------|
| 1-10 | Low | Simple method, easy to test |
| 11-20 | Moderate | Consider refactoring |
| 21-50 | High | Definitely refactor |
| 50+ | Very High | Urgent refactoring needed |

#### Refactoring Examples

```csharp
// ✗ WRONG - Long, complex method (80+ lines)
public async Task<OrderResponse> ProcessOrder(CreateOrderRequest request)
{
    // Validation (15 lines)
    if (request == null)
        throw new ArgumentNullException(nameof(request));
    if (string.IsNullOrEmpty(request.CustomerEmail))
        throw new ValidationException("Customer email is required");
    // ... more validation
    
    // Customer lookup (10 lines)
    var customer = await _context.Customers
        .FirstOrDefaultAsync(c => c.Email == request.CustomerEmail);
    if (customer == null)
    {
        customer = new Customer
        {
            Email = request.CustomerEmail,
            // ... more properties
        };
        _context.Customers.Add(customer);
    }
    
    // Inventory check (15 lines)
    foreach (var item in request.Items)
    {
        var product = await _context.Products.FindAsync(item.ProductId);
        if (product == null)
            throw new ProductNotFoundException(item.ProductId);
        if (product.Stock < item.Quantity)
            throw new InsufficientInventoryException(product.Code, item.Quantity, product.Stock);
        // ... more checks
    }
    
    // Price calculation (20 lines)
    decimal subtotal = 0;
    foreach (var item in request.Items)
    {
        var product = await _context.Products.FindAsync(item.ProductId);
        subtotal += product.Price * item.Quantity;
    }
    var discount = CalculateDiscount(subtotal, customer);
    var tax = CalculateTax(subtotal - discount);
    var total = subtotal - discount + tax;
    
    // Order creation (15 lines)
    var order = new OrderEntity
    {
        CustomerId = customer.Id,
        OrderDate = DateTime.UtcNow,
        Subtotal = subtotal,
        Discount = discount,
        Tax = tax,
        Total = total,
        // ... more properties
    };
    
    // ... more code
    
    return _mapper.Map<OrderResponse>(order);
}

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
    if (request == null)
        throw new ArgumentNullException(nameof(request));
    
    if (string.IsNullOrEmpty(request.CustomerEmail))
        throw new ValidationException("Customer email is required");
    
    if (request.Items == null || !request.Items.Any())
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

private async Task ValidateInventoryAsync(List<OrderItemRequest> items)
{
    foreach (var item in items)
    {
        var product = await _productRepository.GetByIdAsync(item.ProductId);
        
        if (product == null)
            throw new ProductNotFoundException(item.ProductId);
        
        if (product.Stock < item.Quantity)
            throw new InsufficientInventoryException(
                product.Code,
                item.Quantity,
                product.Stock);
    }
}

private async Task<OrderPricing> CalculateOrderPricingAsync(
    List<OrderItemRequest> items,
    Customer customer)
{
    var subtotal = await CalculateSubtotalAsync(items);
    var discount = _pricingService.CalculateDiscount(subtotal, customer);
    var tax = _pricingService.CalculateTax(subtotal - discount);
    
    return new OrderPricing
    {
        Subtotal = subtotal,
        Discount = discount,
        Tax = tax,
        Total = subtotal - discount + tax
    };
}

private async Task<decimal> CalculateSubtotalAsync(List<OrderItemRequest> items)
{
    decimal subtotal = 0;
    
    foreach (var item in items)
    {
        var product = await _productRepository.GetByIdAsync(item.ProductId);
        subtotal += product.Price * item.Quantity;
    }
    
    return subtotal;
}

private async Task<OrderEntity> CreateOrderEntityAsync(
    CreateOrderRequest request,
    int customerId,
    OrderPricing pricing)
{
    var order = new OrderEntity
    {
        CustomerId = customerId,
        OrderDate = DateTime.UtcNow,
        OrderNumber = await _orderNumberGenerator.GenerateAsync(),
        Subtotal = pricing.Subtotal,
        Discount = pricing.Discount,
        Tax = pricing.Tax,
        Total = pricing.Total,
        Status = OrderStatus.Pending
    };
    
    foreach (var item in request.Items)
    {
        var product = await _productRepository.GetByIdAsync(item.ProductId);
        order.OrderItems.Add(new OrderItemEntity
        {
            ProductId = item.ProductId,
            Quantity = item.Quantity,
            UnitPrice = product.Price
        });
    }
    
    await _orderRepository.AddAsync(order);
    return order;
}
```

#### Benefits of Smaller Methods

1. **Easier to Test:** Each method can be tested independently
2. **Better Readability:** Code reads like a story
3. **Easier to Debug:** Smaller surface area for bugs
4. **Promotes Reuse:** Helper methods can be reused
5. **Lower Cognitive Load:** Easier to understand what code does
6. **Better Error Messages:** Stack traces are more informative

---

### 7. Method Parameter Limits

#### Requirement

Methods should not have more than 5 parameters. Use parameter objects (POCOs) for methods requiring multiple inputs.

#### Implementation Checklist

- [ ] Create parameter objects for methods with many parameters
- [ ] Group related parameters into cohesive objects
- [ ] Use builder pattern for complex object construction
- [ ] Consider using options pattern for configuration
- [ ] Use C# 9+ record types for immutable parameter objects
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

// ✓ CORRECT - Use parameter object
public record CreateOrderParameters
{
    public int CustomerId { get; init; }
    public string ProductCode { get; init; }
    public int Quantity { get; init; }
    public decimal Price { get; init; }
    public Address ShippingAddress { get; init; }
    public Address BillingAddress { get; init; }
    public DateTime RequestedDelivery { get; init; }
    public string SpecialInstructions { get; init; }
}

public async Task<Order> CreateOrder(CreateOrderParameters parameters)
{
    // Implementation
}

// ✓ CORRECT - Using request DTO
public class CreateOrderRequest
{
    [Required]
    public int CustomerId { get; set; }
    
    [Required]
    [MaxLength(50)]
    public string ProductCode { get; set; }
    
    [Range(1, 1000)]
    public int Quantity { get; set; }
    
    [Range(0.01, 1000000)]
    public decimal Price { get; set; }
    
    [Required]
    public AddressRequest ShippingAddress { get; set; }
    
    [Required]
    public AddressRequest BillingAddress { get; set; }
    
    public DateTime RequestedDelivery { get; set; }
    
    [MaxLength(500)]
    public string SpecialInstructions { get; set; }
}

public async Task<OrderResponse> CreateOrder(CreateOrderRequest request)
{
    // Validation happens via model binding
    var order = _mapper.Map<OrderEntity>(request);
    await _orderRepository.AddAsync(order);
    await _unitOfWork.SaveChangesAsync();
    return _mapper.Map<OrderResponse>(order);
}

// ✓ CORRECT - Builder pattern for complex objects
public class OrderBuilder
{
    private int _customerId;
    private List<OrderItem> _items = new();
    private Address _shippingAddress;
    private Address _billingAddress;
    private DateTime? _requestedDelivery;
    
    public OrderBuilder WithCustomer(int customerId)
    {
        _customerId = customerId;
        return this;
    }
    
    public OrderBuilder AddItem(string productCode, int quantity, decimal price)
    {
        _items.Add(new OrderItem(productCode, quantity, price));
        return this;
    }
    
    public OrderBuilder WithShippingAddress(Address address)
    {
        _shippingAddress = address;
        return this;
    }
    
    public OrderBuilder WithBillingAddress(Address address)
    {
        _billingAddress = address;
        return this;
    }
    
    public OrderBuilder WithRequestedDelivery(DateTime deliveryDate)
    {
        _requestedDelivery = deliveryDate;
        return this;
    }
    
    public Order Build()
    {
        if (_customerId == 0)
            throw new InvalidOperationException("Customer ID is required");
        if (!_items.Any())
            throw new InvalidOperationException("At least one item is required");
        
        return new Order
        {
            CustomerId = _customerId,
            Items = _items,
            ShippingAddress = _shippingAddress ?? throw new InvalidOperationException("Shipping address is required"),
            BillingAddress = _billingAddress ?? _shippingAddress,
            RequestedDelivery = _requestedDelivery ?? DateTime.UtcNow.AddDays(7)
        };
    }
}

// Usage
var order = new OrderBuilder()
    .WithCustomer(123)
    .AddItem("PROD-001", 2, 29.99m)
    .AddItem("PROD-002", 1, 49.99m)
    .WithShippingAddress(shippingAddress)
    .WithRequestedDelivery(DateTime.UtcNow.AddDays(3))
    .Build();

// ✓ CORRECT - Options pattern for configuration
public class EmailOptions
{
    public string SmtpServer { get; set; }
    public int SmtpPort { get; set; }
    public string Username { get; set; }
    public string Password { get; set; }
    public string FromAddress { get; set; }
    public bool EnableSsl { get; set; }
}

public class EmailService
{
    private readonly EmailOptions _options;
    
    public EmailService(IOptions<EmailOptions> options)
    {
        _options = options.Value;
    }
    
    public async Task SendEmailAsync(string to, string subject, string body)
    {
        // Use _options to configure SMTP client
    }
}

// Configuration in appsettings.json
{
  "EmailOptions": {
    "SmtpServer": "smtp.gmail.com",
    "SmtpPort": 587,
    "EnableSsl": true
  }
}

// Registration in Program.cs
builder.Services.Configure<EmailOptions>(
    builder.Configuration.GetSection("EmailOptions"));
```

---

### 8. Naming Conventions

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
| Events | PascalCase | `OrderCreated`, `PaymentProcessed` | Past tense for notifications |
| Namespaces | PascalCase | `CompanyName.ProductName.API` | Hierarchical structure |
| Enums | PascalCase | `OrderStatus`, `PaymentMethod` | Singular noun |
| Enum Values | PascalCase | `Pending`, `Completed`, `Cancelled` | Descriptive |

#### Detailed Examples

```csharp
// ✓ CORRECT - Classes
public class OrderService : IOrderService { }
public class CustomerRepository : ICustomerRepository { }
public class PaymentProcessor { }

// ✓ CORRECT - Interfaces
public interface IOrderService { }
public interface IRepository<T> where T : class { }
public interface IUnitOfWork { }

// ✓ CORRECT - Methods
public async Task<Order> GetOrderByIdAsync(int orderId) { }
public async Task<Customer> CreateCustomerAsync(CreateCustomerRequest request) { }
public decimal CalculateTotalAmount(List<OrderItem> items) { }
public bool IsEligibleForDiscount(Customer customer) { }

// ✓ CORRECT - Parameters
public async Task ProcessPayment(
    int orderId,
    decimal amount,
    string paymentMethod,
    bool sendConfirmation) { }

// ✓ CORRECT - Local Variables
public decimal CalculateTotal()
{
    var subtotal = CalculateSubtotal();
    var taxAmount = CalculateTax(subtotal);
    var discountAmount = CalculateDiscount(subtotal);
    return subtotal + taxAmount - discountAmount;
}

// ✓ CORRECT - Private Fields
public class OrderService
{
    private readonly IOrderRepository _orderRepository;
    private readonly IMapper _mapper;
    private readonly ILogger<OrderService> _logger;
    private readonly IUnitOfWork _unitOfWork;
}

// ✓ CORRECT - Constants
public class OrderConstants
{
    public const int MAX_ITEMS_PER_ORDER = 100;
    public const int DEFAULT_PAGE_SIZE = 20;
    public const string DEFAULT_CURRENCY = "USD";
    public const decimal TAX_RATE = 0.08m;
}

// ✓ CORRECT - Properties
public class Order
{
    public int OrderId { get; set; }
    public string OrderNumber { get; set; }
    public DateTime OrderDate { get; set; }
    public decimal TotalAmount { get; set; }
    public bool IsCompleted { get; set; }
}

// ✓ CORRECT - Events
public class OrderService
{
    public event EventHandler<OrderEventArgs> OrderCreated;
    public event EventHandler<OrderEventArgs> OrderCancelled;
    public event EventHandler<PaymentEventArgs> PaymentProcessed;
}

// ✓ CORRECT - Namespaces
namespace CompanyName.ProductName.API.Controllers { }
namespace CompanyName.ProductName.BusinessLogic.Services { }
namespace CompanyName.ProductName.Repository.Repositories { }
namespace CompanyName.ProductName.Models.DTOs { }

// ✓ CORRECT - Enums
public enum OrderStatus
{
    Pending,
    Processing,
    Shipped,
    Delivered,
    Cancelled,
    Refunded
}

public enum PaymentMethod
{
    CreditCard,
    DebitCard,
    PayPal,
    BankTransfer
}

// Boolean naming conventions
public bool IsActive { get; set; }
public bool HasDiscount { get; set; }
public bool CanProcess { get; set; }
public bool ShouldNotify { get; set; }

// Collection naming
public List<Order> Orders { get; set; }
public IEnumerable<Customer> Customers { get; set; }
public Dictionary<string, Product> ProductCatalog { get; set; }

// Async method naming
public async Task<Order> GetOrderAsync(int id) { }
public async Task<List<Order>> GetOrdersAsync() { }
public async Task CreateOrderAsync(Order order) { }
public async Task UpdateOrderAsync(Order order) { }
public async Task DeleteOrderAsync(int id) { }
```

#### Abbreviations and Acronyms

```csharp
// ✓ CORRECT - Common abbreviations
public class HttpClient { }
public class ApiController { }
public class UrlHelper { }
public class HtmlEncoder { }
public string CustomerId { get; set; }
public string EmailAddress { get; set; }

// ✗ WRONG - Inconsistent casing
public class HTTPClient { }
public class APIController { }
public string CustomerID { get; set; }

// ✓ CORRECT - Two-letter acronyms are PascalCase
public class IoService { }
public class DbContext { }

// ✓ CORRECT - Three+ letter acronyms follow normal rules
public class HtmlHelper { }
public class XmlParser { }
public class JsonConverter { }
```

#### Anti-patterns to Avoid

```csharp
// ✗ WRONG - Unclear names
public class Manager { } // Manager of what?
public class Helper { } // Helps with what?
public class Utility { } // Too generic

// ✓ CORRECT - Specific names
public class OrderManager { }
public class StringHelper { }
public class DateUtility { }

// ✗ WRONG - Redundant naming
public class OrderClass { }
public interface IOrderInterface { }
public enum OrderEnum { }

// ✓ CORRECT - Remove redundant suffixes
public class Order { }
public interface IOrderService { }
public enum OrderStatus { }

// ✗ WRONG - Hungarian notation
public string strCustomerName { get; set; }
public int intOrderId { get; set; }
public bool bIsActive { get; set; }

// ✓ CORRECT - Clean naming
public string CustomerName { get; set; }
public int OrderId { get; set; }
public bool IsActive { get; set; }
```

---

## Architecture & Design Patterns

### 1. Clean Architecture Principles

#### Layer Structure

```
CompanyName.ProductName.API           (Presentation Layer)
CompanyName.ProductName.BusinessLogic (Application Layer)
CompanyName.ProductName.Repository    (Infrastructure Layer)
CompanyName.ProductName.Models        (Domain Layer)
CompanyName.ProductName.Common        (Shared Layer)
```

#### Dependency Rule

Dependencies should point inward:
- Presentation → Application → Domain
- Infrastructure → Application → Domain
- Shared can be used by all layers

```csharp
// ✓ CORRECT - API depends on BusinessLogic
namespace CompanyName.ProductName.API.Controllers
{
    public class OrdersController : ControllerBase
    {
        private readonly IOrderService _orderService; // From BusinessLogic
        
        public OrdersController(IOrderService orderService)
        {
            _orderService = orderService;
        }
    }
}

// ✓ CORRECT - BusinessLogic depends on Repository interfaces
namespace CompanyName.ProductName.BusinessLogic.Services
{
    public class OrderService : IOrderService
    {
        private readonly IOrderRepository _orderRepository; // Interface
        private readonly IUnitOfWork _unitOfWork;
        
        public OrderService(
            IOrderRepository orderRepository,
            IUnitOfWork unitOfWork)
        {
            _orderRepository = orderRepository;
            _unitOfWork = unitOfWork;
        }
    }
}

// ✗ WRONG - BusinessLogic should NOT depend on Repository implementations
namespace CompanyName.ProductName.BusinessLogic.Services
{
    public class OrderService : IOrderService
    {
        private readonly OrderRepository _orderRepository; // Concrete class!
    }
}
```

### 2. Repository Pattern

#### Interface Definition

```csharp
public interface IRepository<T> where T : class
{
    Task<T> GetByIdAsync(int id);
    Task<IEnumerable<T>> GetAllAsync();
    Task<IEnumerable<T>> FindAsync(Expression<Func<T, bool>> predicate);
    Task AddAsync(T entity);
    Task AddRangeAsync(IEnumerable<T> entities);
    void Update(T entity);
    void Remove(T entity);
    void RemoveRange(IEnumerable<T> entities);
}

public interface IOrderRepository : IRepository<OrderEntity>
{
    Task<OrderEntity> GetOrderWithDetailsAsync(int orderId);
    Task<IEnumerable<OrderEntity>> GetOrdersByCustomerAsync(int customerId);
    Task<IEnumerable<OrderEntity>> GetOrdersByDateRangeAsync(
        DateTime startDate,
        DateTime endDate);
    Task<(IEnumerable<OrderEntity>, int)> GetPagedOrdersAsync(
        int page,
        int pageSize);
}
```

#### Implementation

```csharp
public class Repository<T> : IRepository<T> where T : class
{
    protected readonly ApplicationDbContext _context;
    protected readonly DbSet<T> _dbSet;
    
    public Repository(ApplicationDbContext context)
    {
        _context = context;
        _dbSet = context.Set<T>();
    }
    
    public virtual async Task<T> GetByIdAsync(int id)
    {
        return await _dbSet.FindAsync(id);
    }
    
    public virtual async Task<IEnumerable<T>> GetAllAsync()
    {
        return await _dbSet.ToListAsync();
    }
    
    public virtual async Task<IEnumerable<T>> FindAsync(
        Expression<Func<T, bool>> predicate)
    {
        return await _dbSet.Where(predicate).ToListAsync();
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

public class OrderRepository : Repository<OrderEntity>, IOrderRepository
{
    public OrderRepository(ApplicationDbContext context) : base(context)
    {
    }
    
    public async Task<OrderEntity> GetOrderWithDetailsAsync(int orderId)
    {
        return await _dbSet
            .Include(o => o.Customer)
            .Include(o => o.OrderItems)
                .ThenInclude(oi => oi.Product)
            .FirstOrDefaultAsync(o => o.Id == orderId);
    }
    
    public async Task<IEnumerable<OrderEntity>> GetOrdersByCustomerAsync(
        int customerId)
    {
        return await _dbSet
            .Where(o => o.CustomerId == customerId)
            .Include(o => o.OrderItems)
            .OrderByDescending(o => o.OrderDate)
            .ToListAsync();
    }
    
    public async Task<IEnumerable<OrderEntity>> GetOrdersByDateRangeAsync(
        DateTime startDate,
        DateTime endDate)
    {
        return await _dbSet
            .Where(o => o.OrderDate >= startDate && o.OrderDate <= endDate)
            .Include(o => o.Customer)
            .ToListAsync();
    }
    
    public async Task<(IEnumerable<OrderEntity>, int)> GetPagedOrdersAsync(
        int page,
        int pageSize)
    {
        var query = _dbSet.AsQueryable();
        var totalCount = await query.CountAsync();
        
        var orders = await query
            .OrderByDescending(o => o.OrderDate)
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .ToListAsync();
        
        return (orders, totalCount);
    }
}
```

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

public class UnitOfWork : IUnitOfWork
{
    private readonly ApplicationDbContext _context;
    private IDbContextTransaction _transaction;
    
    public IOrderRepository Orders { get; }
    public ICustomerRepository Customers { get; }
    public IProductRepository Products { get; }
    
    public UnitOfWork(
        ApplicationDbContext context,
        IOrderRepository orderRepository,
        ICustomerRepository customerRepository,
        IProductRepository productRepository)
    {
        _context = context;
        Orders = orderRepository;
        Customers = customerRepository;
        Products = productRepository;
    }
    
    public async Task<int> SaveChangesAsync()
    {
        return await _context.SaveChangesAsync();
    }
    
    public async Task BeginTransactionAsync()
    {
        _transaction = await _context.Database.BeginTransactionAsync();
    }
    
    public async Task CommitTransactionAsync()
    {
        try
        {
            await _context.SaveChangesAsync();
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
        _context.Dispose();
    }
}

// Usage in Service
public class OrderService : IOrderService
{
    private readonly IUnitOfWork _unitOfWork;
    
    public async Task<OrderResponse> CreateOrderAsync(CreateOrderRequest request)
    {
        try
        {
            await _unitOfWork.BeginTransactionAsync();
            
            var customer = await _unitOfWork.Customers.GetByIdAsync(request.CustomerId);
            var order = CreateOrderFromRequest(request);
            
            await _unitOfWork.Orders.AddAsync(order);
            await UpdateInventory(request.Items);
            
            await _unitOfWork.CommitTransactionAsync();
            
            return _mapper.Map<OrderResponse>(order);
        }
        catch
        {
            await _unitOfWork.RollbackTransactionAsync();
            throw;
        }
    }
}
```

### 4. CQRS Pattern (Command Query Responsibility Segregation)

```csharp
// Commands (Write operations)
public interface ICommand { }

public class CreateOrderCommand : ICommand
{
    public int CustomerId { get; set; }
    public List<OrderItemDto> Items { get; set; }
}

public interface ICommandHandler<TCommand> where TCommand : ICommand
{
    Task<CommandResult> HandleAsync(TCommand command);
}

public class CreateOrderCommandHandler 
    : ICommandHandler<CreateOrderCommand>
{
    private readonly IOrderRepository _orderRepository;
    private readonly IUnitOfWork _unitOfWork;
    
    public async Task<CommandResult> HandleAsync(CreateOrderCommand command)
    {
        var order = new OrderEntity
        {
            CustomerId = command.CustomerId,
            // ... map properties
        };
        
        await _orderRepository.AddAsync(order);
        await _unitOfWork.SaveChangesAsync();
        
        return CommandResult.Success(order.Id);
    }
}

// Queries (Read operations)
public interface IQuery<TResult> { }

public class GetOrderByIdQuery : IQuery<OrderResponse>
{
    public int OrderId { get; set; }
}

public interface IQueryHandler<TQuery, TResult> 
    where TQuery : IQuery<TResult>
{
    Task<TResult> HandleAsync(TQuery query);
}

public class GetOrderByIdQueryHandler 
    : IQueryHandler<GetOrderByIdQuery, OrderResponse>
{
    private readonly IOrderRepository _orderRepository;
    private readonly IMapper _mapper;
    
    public async Task<OrderResponse> HandleAsync(GetOrderByIdQuery query)
    {
        var order = await _orderRepository.GetByIdAsync(query.OrderId);
        return _mapper.Map<OrderResponse>(order);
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
        _logger.LogInformation("Getting order with ID: {OrderId}", id);
        
        var order = await _orderService.GetOrderByIdAsync(id);
        
        return Ok(ApiResponse<OrderResponse>.SuccessResponse(
            order,
            "Order retrieved successfully"));
    }
    
    /// <summary>
    /// Gets all orders with pagination
    /// </summary>
    /// <param name="page">Page number (default: 1)</param>
    /// <param name="pageSize">Page size (default: 10)</param>
    /// <returns>Paginated list of orders</returns>
    [HttpGet]
    [ProducesResponseType(typeof(ApiResponse<List<OrderResponse>>), StatusCodes.Status200OK)]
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
    
    /// <summary>
    /// Creates a new order
    /// </summary>
    /// <param name="request">The order creation request</param>
    /// <returns>The created order</returns>
    /// <response code="201">Returns the newly created order</response>
    /// <response code="400">If the request is invalid</response>
    [HttpPost]
    [ProducesResponseType(typeof(ApiResponse<OrderResponse>), StatusCodes.Status201Created)]
    [ProducesResponseType(typeof(ApiResponse<object>), StatusCodes.Status400BadRequest)]
    public async Task<ActionResult<ApiResponse<OrderResponse>>> CreateOrder(
        [FromBody] CreateOrderRequest request)
    {
        _logger.LogInformation("Creating order for customer: {CustomerId}", request.CustomerId);
        
        var order = await _orderService.CreateOrderAsync(request);
        
        return CreatedAtAction(
            nameof(GetOrder),
            new { id = order.OrderId },
            ApiResponse<OrderResponse>.SuccessResponse(
                order,
                "Order created successfully"));
    }
    
    /// <summary>
    /// Updates an existing order
    /// </summary>
    /// <param name="id">The order ID</param>
    /// <param name="request">The order update request</param>
    /// <returns>The updated order</returns>
    /// <response code="200">Returns the updated order</response>
    /// <response code="404">If the order is not found</response>
    [HttpPut("{id}")]
    [ProducesResponseType(typeof(ApiResponse<OrderResponse>), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ApiResponse<object>), StatusCodes.Status404NotFound)]
    public async Task<ActionResult<ApiResponse<OrderResponse>>> UpdateOrder(
        int id,
        [FromBody] UpdateOrderRequest request)
    {
        _logger.LogInformation("Updating order: {OrderId}", id);
        
        var order = await _orderService.UpdateOrderAsync(id, request);
        
        return Ok(ApiResponse<OrderResponse>.SuccessResponse(
            order,
            "Order updated successfully"));
    }
    
    /// <summary>
    /// Deletes an order
    /// </summary>
    /// <param name="id">The order ID</param>
    /// <returns>Success message</returns>
    /// <response code="200">If the order was deleted successfully</response>
    /// <response code="404">If the order is not found</response>
    [HttpDelete("{id}")]
    [ProducesResponseType(typeof(ApiResponse<object>), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ApiResponse<object>), StatusCodes.Status404NotFound)]
    public async Task<ActionResult<ApiResponse<object>>> DeleteOrder(int id)
    {
        _logger.LogInformation("Deleting order: {OrderId}", id);
        
        await _orderService.DeleteOrderAsync(id);
        
        return Ok(ApiResponse<object>.SuccessResponse(
            null,
            "Order deleted successfully"));
    }
}
```

#### Controller Checklist

- [ ] All actions are async and return `Task<IActionResult>` or `Task<ActionResult<T>>`
- [ ] Use attribute routing (`[HttpGet]`, `[HttpPost]`, etc.)
- [ ] Add XML documentation comments for Swagger
- [ ] Use `ProducesResponseType` attributes for API documentation
- [ ] Return standardized `ApiResponse<T>` format
- [ ] Use proper HTTP status codes
- [ ] Log important operations
- [ ] Validate input using model binding and data annotations
- [ ] Don't include business logic in controllers

### 2. Business Logic Layer (CompanyName.ProductName.BusinessLogic)

#### Services

```csharp
public interface IOrderService
{
    Task<OrderResponse> GetOrderByIdAsync(int orderId);
    Task<(List<OrderResponse>, int)> GetOrdersAsync(int page, int pageSize);
    Task<OrderResponse> CreateOrderAsync(CreateOrderRequest request);
    Task<OrderResponse> UpdateOrderAsync(int orderId, UpdateOrderRequest request);
    Task DeleteOrderAsync(int orderId);
}

public class OrderService : IOrderService
{
    private readonly IOrderRepository _orderRepository;
    private readonly ICustomerRepository _customerRepository;
    private readonly IProductRepository _productRepository;
    private readonly IMapper _mapper;
    private readonly ILogger<OrderService> _logger;
    private readonly IUnitOfWork _unitOfWork;
    
    public OrderService(
        IOrderRepository orderRepository,
        ICustomerRepository customerRepository,
        IProductRepository productRepository,
        IMapper mapper,
        ILogger<OrderService> logger,
        IUnitOfWork unitOfWork)
    {
        _orderRepository = orderRepository;
        _customerRepository = customerRepository;
        _productRepository = productRepository;
        _mapper = mapper;
        _logger = logger;
        _unitOfWork = unitOfWork;
    }
    
    public async Task<OrderResponse> GetOrderByIdAsync(int orderId)
    {
        var order = await _orderRepository.GetOrderWithDetailsAsync(orderId);
        
        if (order == null)
        {
            _logger.LogWarning("Order not found: {OrderId}", orderId);
            throw new OrderNotFoundException(orderId);
        }
        
        return _mapper.Map<OrderResponse>(order);
    }
    
    public async Task<(List<OrderResponse>, int)> GetOrdersAsync(int page, int pageSize)
    {
        var (orders, totalCount) = await _orderRepository.GetPagedOrdersAsync(page, pageSize);
        var orderResponses = _mapper.Map<List<OrderResponse>>(orders);
        
        return (orderResponses, totalCount);
    }
    
    public async Task<OrderResponse> CreateOrderAsync(CreateOrderRequest request)
    {
        // Validate customer exists
        var customer = await _customerRepository.GetByIdAsync(request.CustomerId);
        if (customer == null)
        {
            throw new CustomerNotFoundException(request.CustomerId);
        }
        
        // Validate products and inventory
        await ValidateOrderItemsAsync(request.Items);
        
        try
        {
            await _unitOfWork.BeginTransactionAsync();
            
            // Create order
            var order = _mapper.Map<OrderEntity>(request);
            order.OrderDate = DateTime.UtcNow;
            order.OrderNumber = await GenerateOrderNumberAsync();
            order.Status = OrderStatus.Pending;
            
            // Calculate totals
            await CalculateOrderTotalsAsync(order);
            
            // Save order
            await _orderRepository.AddAsync(order);
            
            // Update inventory
            await UpdateInventoryAsync(request.Items);
            
            await _unitOfWork.CommitTransactionAsync();
            
            _logger.LogInformation("Order created successfully: {OrderNumber}", order.OrderNumber);
            
            return _mapper.Map<OrderResponse>(order);
        }
        catch (Exception ex)
        {
            await _unitOfWork.RollbackTransactionAsync();
            _logger.LogError(ex, "Error creating order for customer: {CustomerId}", request.CustomerId);
            throw;
        }
    }
    
    public async Task<OrderResponse> UpdateOrderAsync(int orderId, UpdateOrderRequest request)
    {
        var order = await _orderRepository.GetByIdAsync(orderId);
        
        if (order == null)
        {
            throw new OrderNotFoundException(orderId);
        }
        
        // Map updates
        _mapper.Map(request, order);
        order.ModifiedDate = DateTime.UtcNow;
        
        _orderRepository.Update(order);
        await _unitOfWork.SaveChangesAsync();
        
        _logger.LogInformation("Order updated successfully: {OrderId}", orderId);
        
        return _mapper.Map<OrderResponse>(order);
    }
    
    public async Task DeleteOrderAsync(int orderId)
    {
        var order = await _orderRepository.GetByIdAsync(orderId);
        
        if (order == null)
        {
            throw new OrderNotFoundException(orderId);
        }
        
        _orderRepository.Remove(order);
        await _unitOfWork.SaveChangesAsync();
        
        _logger.LogInformation("Order deleted successfully: {OrderId}", orderId);
    }
    
    private async Task ValidateOrderItemsAsync(List<CreateOrderItemRequest> items)
    {
        foreach (var item in items)
        {
            var product = await _productRepository.GetByIdAsync(item.ProductId);
            
            if (product == null)
            {
                throw new ProductNotFoundException(item.ProductId);
            }
            
            if (product.Stock < item.Quantity)
            {
                throw new InsufficientInventoryException(
                    product.Code,
                    item.Quantity,
                    product.Stock);
            }
        }
    }
    
    private async Task<string> GenerateOrderNumberAsync()
    {
        var date = DateTime.UtcNow;
        var count = await _orderRepository.GetOrderCountForDateAsync(date);
        return $"ORD-{date:yyyyMMdd}-{count + 1:D5}";
    }
    
    private async Task CalculateOrderTotalsAsync(OrderEntity order)
    {
        decimal subtotal = 0;
        
        foreach (var item in order.OrderItems)
        {
            var product = await _productRepository.GetByIdAsync(item.ProductId);
            item.UnitPrice = product.Price;
            subtotal += item.Quantity * item.UnitPrice;
        }
        
        order.Subtotal = subtotal;
        order.Tax = subtotal * 0.08m; // 8% tax rate
        order.Total = order.Subtotal + order.Tax;
    }
    
    private async Task UpdateInventoryAsync(List<CreateOrderItemRequest> items)
    {
        foreach (var item in items)
        {
            await _productRepository.UpdateStockAsync(item.ProductId, -item.Quantity);
        }
    }
}
```

#### Service Checklist

- [ ] All methods are async
- [ ] Services depend on interfaces, not concrete implementations
- [ ] Use AutoMapper for all entity-to-DTO conversions
- [ ] Validate business rules and throw custom exceptions
- [ ] Keep methods focused (single responsibility)
- [ ] Use Unit of Work pattern for transaction management
- [ ] Log important operations and errors
- [ ] Don't expose entities directly - always return DTOs

### 3. Repository Layer (CompanyName.ProductName.Repository)

#### DbContext Configuration

```csharp
public class ApplicationDbContext : DbContext
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
        : base(options)
    {
    }
    
    public DbSet<OrderEntity> Orders { get; set; }
    public DbSet<OrderItemEntity> OrderItems { get; set; }
    public DbSet<CustomerEntity> Customers { get; set; }
    public DbSet<ProductEntity> Products { get; set; }
    
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);
        
        // Apply all configurations from assembly
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(ApplicationDbContext).Assembly);
        
        // Global query filters
        modelBuilder.Entity<OrderEntity>()
            .HasQueryFilter(o => !o.IsDeleted);
        
        modelBuilder.Entity<CustomerEntity>()
            .HasQueryFilter(c => !c.IsDeleted);
    }
    
    public override async Task<int> SaveChangesAsync(CancellationToken cancellationToken = default)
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
        
        builder.HasMany(o => o.OrderItems)
            .WithOne(oi => oi.Order)
            .HasForeignKey(oi => oi.OrderId)
            .OnDelete(DeleteBehavior.Cascade);
    }
}
```

#### Repository Best Practices

```csharp
public class OrderRepository : Repository<OrderEntity>, IOrderRepository
{
    public OrderRepository(ApplicationDbContext context) : base(context)
    {
    }
    
    // ✓ CORRECT - Use AsNoTracking for read-only queries
    public async Task<IEnumerable<OrderEntity>> GetOrdersReadOnlyAsync()
    {
        return await _dbSet
            .AsNoTracking()
            .Include(o => o.OrderItems)
            .ToListAsync();
    }
    
    // ✓ CORRECT - Use Include for eager loading
    public async Task<OrderEntity> GetOrderWithDetailsAsync(int orderId)
    {
        return await _dbSet
            .Include(o => o.Customer)
            .Include(o => o.OrderItems)
                .ThenInclude(oi => oi.Product)
            .FirstOrDefaultAsync(o => o.Id == orderId);
    }
    
    // ✓ CORRECT - Use ProjectTo for efficient queries
    public async Task<List<OrderSummaryDto>> GetOrderSummariesAsync()
    {
        return await _dbSet
            .AsNoTracking()
            .Select(o => new OrderSummaryDto
            {
                OrderId = o.Id,
                OrderNumber = o.OrderNumber,
                CustomerName = o.Customer.FirstName + " " + o.Customer.LastName,
                Total = o.Total,
                OrderDate = o.OrderDate
            })
            .ToListAsync();
    }
    
    // ✓ CORRECT - Avoid N+1 problems with Select
    public async Task<List<OrderWithItemsDto>> GetOrdersWithItemsAsync()
    {
        return await _dbSet
            .AsNoTracking()
            .Select(o => new OrderWithItemsDto
            {
                OrderId = o.Id,
                OrderNumber = o.OrderNumber,
                Items = o.OrderItems.Select(oi => new OrderItemDto
                {
                    ProductName = oi.Product.Name,
                    Quantity = oi.Quantity,
                    Price = oi.UnitPrice
                }).ToList()
            })
            .ToListAsync();
    }
    
    // ✓ CORRECT - Use pagination
    public async Task<(IEnumerable<OrderEntity>, int)> GetPagedOrdersAsync(
        int page,
        int pageSize)
    {
        var query = _dbSet.AsQueryable();
        var totalCount = await query.CountAsync();
        
        var orders = await query
            .OrderByDescending(o => o.OrderDate)
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .ToListAsync();
        
        return (orders, totalCount);
    }
    
    // ✓ CORRECT - Use raw SQL for complex queries
    public async Task<List<OrderStatistics>> GetOrderStatisticsAsync(int year)
    {
        return await _context.Database
            .SqlQuery<OrderStatistics>($@"
                SELECT 
                    MONTH(OrderDate) as Month,
                    COUNT(*) as OrderCount,
                    SUM(Total) as TotalRevenue
                FROM Orders
                WHERE YEAR(OrderDate) = {year}
                GROUP BY MONTH(OrderDate)")
            .ToListAsync();
    }
}
```

#### Repository Checklist

- [ ] All methods are async
- [ ] Use Entity Framework async methods
- [ ] Use `AsNoTracking()` for read-only queries
- [ ] Avoid N+1 query problems with `Include()` or projections
- [ ] Use pagination for list queries
- [ ] Never manually dispose DbContext
- [ ] Use query filters for soft deletes

### 4. Models Layer (CompanyName.ProductName.Models)

#### DTOs (Data Transfer Objects)

```csharp
// Request DTOs
public class CreateOrderRequest
{
    [Required(ErrorMessage = "Customer ID is required")]
    public int CustomerId { get; set; }
    
    [Required]
    [MinLength(1, ErrorMessage = "At least one item is required")]
    public List<CreateOrderItemRequest> Items { get; set; }
    
    [Required]
    [MaxLength(500)]
    public string ShippingAddress { get; set; }
    
    [MaxLength(500)]
    public string BillingAddress { get; set; }
    
    [MaxLength(1000)]
    public string Notes { get; set; }
}

public class CreateOrderItemRequest
{
    [Required]
    [Range(1, int.MaxValue)]
    public int ProductId { get; set; }
    
    [Required]
    [Range(1, 10000)]
    public int Quantity { get; set; }
}

public class UpdateOrderRequest
{
    [Required]
    public OrderStatus Status { get; set; }
    
    [MaxLength(1000)]
    public string Notes { get; set; }
}

// Response DTOs
public class OrderResponse
{
    public int OrderId { get; set; }
    public string OrderNumber { get; set; }
    public DateTime OrderDate { get; set; }
    public int CustomerId { get; set; }
    public string CustomerName { get; set; }
    public decimal Subtotal { get; set; }
    public decimal Tax { get; set; }
    public decimal Total { get; set; }
    public OrderStatus Status { get; set; }
    public List<OrderItemResponse> Items { get; set; }
}

public class OrderItemResponse
{
    public int OrderItemId { get; set; }
    public int ProductId { get; set; }
    public string ProductName { get; set; }
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
    public decimal Total { get; set; }
}

// Entity Models
public class OrderEntity : BaseEntity
{
    public int Id { get; set; }
    public string OrderNumber { get; set; }
    public DateTime OrderDate { get; set; }
    public int CustomerId { get; set; }
    public decimal Subtotal { get; set; }
    public decimal Tax { get; set; }
    public decimal Total { get; set; }
    public OrderStatus Status { get; set; }
    public string Notes { get; set; }
    
    // Navigation properties
    public CustomerEntity Customer { get; set; }
    public ICollection<OrderItemEntity> OrderItems { get; set; }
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
    Cancelled = 4,
    Refunded = 5
}
```

#### Models Checklist

- [ ] All DTOs use PascalCase for properties
- [ ] Data annotations added for validation
- [ ] Separate request and response DTOs
- [ ] XML documentation for API documentation
- [ ] DTOs are simple (data only, no logic)
- [ ] Entity models inherit from BaseEntity for auditing

### 5. Common Layer (CompanyName.ProductName.Common)

#### Extension Methods

```csharp
public static class StringExtensions
{
    /// <summary>
    /// Checks if a string is null or whitespace
    /// </summary>
    public static bool IsNullOrWhiteSpace(this string value)
    {
        return string.IsNullOrWhiteSpace(value);
    }
    
    /// <summary>
    /// Truncates a string to the specified length
    /// </summary>
    public static string Truncate(this string value, int maxLength)
    {
        if (string.IsNullOrEmpty(value)) return value;
        return value.Length <= maxLength ? value : value.Substring(0, maxLength);
    }
    
    /// <summary>
    /// Converts string to title case
    /// </summary>
    public static string ToTitleCase(this string value)
    {
        if (string.IsNullOrEmpty(value)) return value;
        return CultureInfo.CurrentCulture.TextInfo.ToTitleCase(value.ToLower());
    }
}

public static class DateTimeExtensions
{
    /// <summary>
    /// Checks if a date is in the past
    /// </summary>
    public static bool IsInPast(this DateTime date)
    {
        return date < DateTime.UtcNow;
    }
    
    /// <summary>
    /// Gets the start of day (00:00:00)
    /// </summary>
    public static DateTime StartOfDay(this DateTime date)
    {
        return date.Date;
    }
    
    /// <summary>
    /// Gets the end of day (23:59:59)
    /// </summary>
    public static DateTime EndOfDay(this DateTime date)
    {
        return date.Date.AddDays(1).AddTicks(-1);
    }
}

public static class QueryableExtensions
{
    /// <summary>
    /// Applies pagination to a queryable
    /// </summary>
    public static IQueryable<T> Paginate<T>(
        this IQueryable<T> query,
        int page,
        int pageSize)
    {
        return query.Skip((page - 1) * pageSize).Take(pageSize);
    }
    
    /// <summary>
    /// Applies conditional filtering
    /// </summary>
    public static IQueryable<T> WhereIf<T>(
        this IQueryable<T> query,
        bool condition,
        Expression<Func<T, bool>> predicate)
    {
        return condition ? query.Where(predicate) : query;
    }
}
```

#### Constants

```csharp
public static class OrderConstants
{
    public const int MAX_ITEMS_PER_ORDER = 100;
    public const int MIN_ORDER_AMOUNT = 10;
    public const int MAX_ORDER_AMOUNT = 100000;
    public const int DEFAULT_PAGE_SIZE = 20;
    public const int MAX_PAGE_SIZE = 100;
}

public static class ValidationMessages
{
    public const string REQUIRED_FIELD = "This field is required";
    public const string INVALID_EMAIL = "Please enter a valid email address";
    public const string INVALID_PHONE = "Please enter a valid phone number";
    public const string MIN_LENGTH = "Minimum length is {0} characters";
    public const string MAX_LENGTH = "Maximum length is {0} characters";
}

public static class ApiRoutes
{
    public const string API_BASE = "api";
    public const string ORDERS = API_BASE + "/orders";
    public const string CUSTOMERS = API_BASE + "/customers";
    public const string PRODUCTS = API_BASE + "/products";
}
```

#### Common Checklist

- [ ] Extension methods are static and in static classes
- [ ] Clear, descriptive names for helper methods
- [ ] XML documentation for all public methods
- [ ] Utility methods are pure (no side effects)
- [ ] Constants use UPPER_SNAKE_CASE naming

---

## Security Best Practices

### 1. Input Validation

```csharp
// ✓ CORRECT - Model validation with data annotations
public class CreateOrderRequest
{
    [Required(ErrorMessage = "Customer ID is required")]
    [Range(1, int.MaxValue, ErrorMessage = "Customer ID must be positive")]
    public int CustomerId { get; set; }
    
    [Required(ErrorMessage = "At least one item is required")]
    [MinLength(1, ErrorMessage = "Order must contain at least one item")]
    [MaxLength(100, ErrorMessage = "Order cannot contain more than 100 items")]
    public List<CreateOrderItemRequest> Items { get; set; }
    
    [Required]
    [EmailAddress(ErrorMessage = "Invalid email address")]
    [MaxLength(256)]
    public string CustomerEmail { get; set; }
    
    [Required]
    [StringLength(500, MinimumLength = 10, 
        ErrorMessage = "Shipping address must be between 10 and 500 characters")]
    public string ShippingAddress { get; set; }
    
    [Phone(ErrorMessage = "Invalid phone number")]
    public string PhoneNumber { get; set; }
    
    [Url(ErrorMessage = "Invalid URL")]
    public string WebsiteUrl { get; set; }
    
    [RegularExpression(@"^\d{5}(-\d{4})?$", 
        ErrorMessage = "Invalid ZIP code format")]
    public string ZipCode { get; set; }
}

// ✓ CORRECT - Custom validation attribute
public class FutureDateAttribute : ValidationAttribute
{
    protected override ValidationResult IsValid(
        object value, 
        ValidationContext validationContext)
    {
        if (value is DateTime dateTime)
        {
            if (dateTime <= DateTime.Now)
            {
                return new ValidationResult("Date must be in the future");
            }
        }
        
        return ValidationResult.Success;
    }
}

// Usage
public class CreateAppointmentRequest
{
    [Required]
    [FutureDate]
    public DateTime AppointmentDate { get; set; }
}

// ✓ CORRECT - FluentValidation (more complex scenarios)
public class CreateOrderRequestValidator : AbstractValidator<CreateOrderRequest>
{
    public CreateOrderRequestValidator()
    {
        RuleFor(x => x.CustomerId)
            .GreaterThan(0)
            .WithMessage("Customer ID must be positive");
        
        RuleFor(x => x.Items)
            .NotEmpty()
            .WithMessage("Order must contain at least one item")
            .Must(items => items.Count <= 100)
            .WithMessage("Order cannot contain more than 100 items");
        
        RuleFor(x => x.CustomerEmail)
            .NotEmpty()
            .EmailAddress()
            .MaximumLength(256);
        
        RuleForEach(x => x.Items)
            .SetValidator(new CreateOrderItemRequestValidator());
    }
}
```

### 2. Authentication & Authorization

```csharp
// JWT Configuration
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidAudience = builder.Configuration["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Key"]))
        };
    });

builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("AdminOnly", policy => 
        policy.RequireRole("Admin"));
    
    options.AddPolicy("CanManageOrders", policy =>
        policy.RequireClaim("Permission", "Orders.Manage"));
});

// Controller usage
[Authorize]
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    [HttpGet]
    [AllowAnonymous] // Public endpoint
    public async Task<ActionResult> GetPublicOrders() { }
    
    [HttpPost]
    [Authorize(Roles = "Customer,Admin")]
    public async Task<ActionResult> CreateOrder() { }
    
    [HttpDelete("{id}")]
    [Authorize(Policy = "AdminOnly")]
    public async Task<ActionResult> DeleteOrder(int id) { }
}
```

### 3. SQL Injection Prevention

```csharp
// ✓ CORRECT - Parameterized queries (EF Core handles this)
public async Task<Order> GetOrderAsync(int orderId)
{
    return await _context.Orders
        .FirstOrDefaultAsync(o => o.Id == orderId);
}

// ✓ CORRECT - Parameterized raw SQL
public async Task<List<Order>> SearchOrdersAsync(string searchTerm)
{
    return await _context.Orders
        .FromSqlRaw(
            "SELECT * FROM Orders WHERE OrderNumber LIKE {0} OR CustomerName LIKE {0}",
            $"%{searchTerm}%")
        .ToListAsync();
}

// ✗ WRONG - String concatenation (SQL injection vulnerability)
public async Task<List<Order>> SearchOrdersAsync(string searchTerm)
{
    var sql = $"SELECT * FROM Orders WHERE OrderNumber LIKE '%{searchTerm}%'";
    return await _context.Orders.FromSqlRaw(sql).ToListAsync();
}
```

### 4. Sensitive Data Protection

```csharp
// ✓ CORRECT - Don't log sensitive data
_logger.LogInformation("User {UserId} logged in", userId);

// ✗ WRONG - Logging sensitive data
_logger.LogInformation("User logged in with password: {Password}", password);

// ✓ CORRECT - Encrypt sensitive data
public class EncryptionService
{
    private readonly IDataProtector _protector;
    
    public EncryptionService(IDataProtectionProvider provider)
    {
        _protector = provider.CreateProtector("SensitiveData");
    }
    
    public string Encrypt(string plainText)
    {
        return _protector.Protect(plainText);
    }
    
    public string Decrypt(string cipherText)
    {
        return _protector.Unprotect(cipherText);
    }
}

// ✓ CORRECT - Hash passwords (use Identity framework)
public class PasswordHasher
{
    public string HashPassword(string password)
    {
        return BCrypt.Net.BCrypt.HashPassword(password);
    }
    
    public bool VerifyPassword(string password, string hash)
    {
        return BCrypt.Net.BCrypt.Verify(password, hash);
    }
}
```

### 5. CORS Configuration

```csharp
// Program.cs
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowSpecificOrigin", builder =>
    {
        builder.WithOrigins("https://example.com", "https://app.example.com")
            .AllowAnyMethod()
            .AllowAnyHeader()
            .AllowCredentials();
    });
    
    options.AddPolicy("DevelopmentPolicy", builder =>
    {
        builder.AllowAnyOrigin()
            .AllowAnyMethod()
            .AllowAnyHeader();
    });
});

// Use the appropriate policy
if (app.Environment.IsDevelopment())
{
    app.UseCors("DevelopmentPolicy");
}
else
{
    app.UseCors("AllowSpecificOrigin");
}
```

### 6. Rate Limiting

```csharp
// Program.cs (.NET 7+)
builder.Services.AddRateLimiter(options =>
{
    options.AddFixedWindowLimiter("fixed", options =>
    {
        options.PermitLimit = 100;
        options.Window = TimeSpan.FromMinutes(1);
        options.QueueProcessingOrder = QueueProcessingOrder.OldestFirst;
        options.QueueLimit = 5;
    });
    
    options.AddSlidingWindowLimiter("sliding", options =>
    {
        options.PermitLimit = 100;
        options.Window = TimeSpan.FromMinutes(1);
        options.SegmentsPerWindow = 6;
    });
});

app.UseRateLimiter();

// Controller usage
[ApiController]
[Route("api/[controller]")]
[EnableRateLimiting("fixed")]
public class OrdersController : ControllerBase
{
    [HttpPost]
    [EnableRateLimiting("sliding")]
    public async Task<ActionResult> CreateOrder() { }
}
```

---

## Performance Optimization

### 1. Database Query Optimization

```csharp
// ✓ CORRECT - Projection to reduce data transfer
public async Task<List<OrderSummaryDto>> GetOrderSummariesAsync()
{
    return await _context.Orders
        .AsNoTracking()
        .Select(o => new OrderSummaryDto
        {
            OrderId = o.Id,
            OrderNumber = o.OrderNumber,
            Total = o.Total
        })
        .ToListAsync();
}

// ✗ WRONG - Fetching entire entities
public async Task<List<OrderSummaryDto>> GetOrderSummariesAsync()
{
    var orders = await _context.Orders.ToListAsync();
    return orders.Select(o => new OrderSummaryDto
    {
        OrderId = o.Id,
        OrderNumber = o.OrderNumber,
        Total = o.Total
    }).ToList();
}

// ✓ CORRECT - Batch operations
public async Task UpdatePricesAsync(Dictionary<int, decimal> productPrices)
{
    var productIds = productPrices.Keys.ToList();
    var products = await _context.Products
        .Where(p => productIds.Contains(p.Id))
        .ToListAsync();
    
    foreach (var product in products)
    {
        product.Price = productPrices[product.Id];
    }
    
    await _context.SaveChangesAsync(); // Single database call
}

// ✗ WRONG - Individual updates
public async Task UpdatePricesAsync(Dictionary<int, decimal> productPrices)
{
    foreach (var kvp in productPrices)
    {
        var product = await _context.Products.FindAsync(kvp.Key);
        product.Price = kvp.Value;
        await _context.SaveChangesAsync(); // Multiple database calls
    }
}

// ✓ CORRECT - Use compiled queries for frequently executed queries
private static readonly Func<ApplicationDbContext, int, Task<Order>> _getOrderQuery =
    EF.CompileAsyncQuery((ApplicationDbContext context, int id) =>
        context.Orders.FirstOrDefault(o => o.Id == id));

public async Task<Order> GetOrderAsync(int id)
{
    return await _getOrderQuery(_context, id);
}
```

### 2. Caching

```csharp
// ✓ CORRECT - Memory caching
public class ProductService
{
    private readonly IMemoryCache _cache;
    private readonly IProductRepository _productRepository;
    
    public async Task<Product> GetProductAsync(int productId)
    {
        var cacheKey = $"product_{productId}";
        
        if (!_cache.TryGetValue(cacheKey, out Product product))
        {
            product = await _productRepository.GetByIdAsync(productId);
            
            var cacheOptions = new MemoryCacheEntryOptions()
                .SetSlidingExpiration(TimeSpan.FromMinutes(5))
                .SetAbsoluteExpiration(TimeSpan.FromHours(1))
                .SetPriority(CacheItemPriority.Normal);
            
            _cache.Set(cacheKey, product, cacheOptions);
        }
        
        return product;
    }
    
    public void InvalidateCache(int productId)
    {
        _cache.Remove($"product_{productId}");
    }
}

// ✓ CORRECT - Distributed caching (Redis)
public class CachedOrderService
{
    private readonly IDistributedCache _cache;
    private readonly IOrderRepository _orderRepository;
    private readonly JsonSerializerOptions _jsonOptions;
    
    public CachedOrderService(
        IDistributedCache cache,
        IOrderRepository orderRepository)
    {
        _cache = cache;
        _orderRepository = orderRepository;
        _jsonOptions = new JsonSerializerOptions
        {
            PropertyNamingPolicy = JsonNamingPolicy.CamelCase
        };
    }
    
    public async Task<Order> GetOrderAsync(int orderId)
    {
        var cacheKey = $"order_{orderId}";
        var cachedOrder = await _cache.GetStringAsync(cacheKey);
        
        if (cachedOrder != null)
        {
            return JsonSerializer.Deserialize<Order>(cachedOrder, _jsonOptions);
        }
        
        var order = await _orderRepository.GetByIdAsync(orderId);
        
        if (order != null)
        {
            await _cache.SetStringAsync(
                cacheKey,
                JsonSerializer.Serialize(order, _jsonOptions),
                new DistributedCacheEntryOptions
                {
                    AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10),
                    SlidingExpiration = TimeSpan.FromMinutes(5)
                });
        }
        
        return order;
    }
}

// Registration in Program.cs
builder.Services.AddMemoryCache();
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration.GetConnectionString("Redis");
    options.InstanceName = "ProductName_";
});
```

### 3. Async/Await Best Practices

```csharp
// ✓ CORRECT - Parallel execution when possible
public async Task<OrderDetailsDto> GetOrderDetailsAsync(int orderId)
{
    var orderTask = _orderRepository.GetByIdAsync(orderId);
    var customerTask = _customerRepository.GetByOrderIdAsync(orderId);
    var paymentsTask = _paymentRepository.GetByOrderIdAsync(orderId);
    
    await Task.WhenAll(orderTask, customerTask, paymentsTask);
    
    return new OrderDetailsDto
    {
        Order = await orderTask,
        Customer = await customerTask,
        Payments = await paymentsTask
    };
}

// ✗ WRONG - Sequential execution
public async Task<OrderDetailsDto> GetOrderDetailsAsync(int orderId)
{
    var order = await _orderRepository.GetByIdAsync(orderId);
    var customer = await _customerRepository.GetByOrderIdAsync(orderId);
    var payments = await _paymentRepository.GetByOrderIdAsync(orderId);
    
    return new OrderDetailsDto
    {
        Order = order,
        Customer = customer,
        Payments = payments
    };
}

// ✓ CORRECT - Use ValueTask for frequently called methods
public ValueTask<Product> GetProductFromCacheAsync(int productId)
{
    var cacheKey = $"product_{productId}";
    
    if (_cache.TryGetValue(cacheKey, out Product product))
    {
        return new ValueTask<Product>(product); // Synchronous completion
    }
    
    return new ValueTask<Product>(LoadProductAsync(productId));
}

private async Task<Product> LoadProductAsync(int productId)
{
    var product = await _productRepository.GetByIdAsync(productId);
    _cache.Set($"product_{productId}", product);
    return product;
}
```

### 4. Response Compression

```csharp
// Program.cs
builder.Services.AddResponseCompression(options =>
{
    options.EnableForHttps = true;
    options.Providers.Add<GzipCompressionProvider>();
    options.Providers.Add<BrotliCompressionProvider>();
    options.MimeTypes = ResponseCompressionDefaults.MimeTypes.Concat(
        new[] { "application/json" });
});

builder.Services.Configure<GzipCompressionProviderOptions>(options =>
{
    options.Level = System.IO.Compression.CompressionLevel.Fastest;
});

builder.Services.Configure<BrotliCompressionProviderOptions>(options =>
{
    options.Level = System.IO.Compression.CompressionLevel.Fastest;
});

app.UseResponseCompression();
```

### 5. Database Connection Pooling

```csharp
// Program.cs
builder.Services.AddDbContext<ApplicationDbContext>(options =>
{
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection"),
        sqlOptions =>
        {
            sqlOptions.EnableRetryOnFailure(
                maxRetryCount: 5,
                maxRetryDelay: TimeSpan.FromSeconds(30),
                errorNumbersToAdd: null);
            
            sqlOptions.CommandTimeout(30);
            sqlOptions.MigrationsAssembly("CompanyName.ProductName.Repository");
        });
    
    // Enable sensitive data logging in development only
    if (builder.Environment.IsDevelopment())
    {
        options.EnableSensitiveDataLogging();
        options.EnableDetailedErrors();
    }
});
```

---

## Testing Standards

### 1. Unit Testing

```csharp
public class OrderServiceTests
{
    private readonly Mock<IOrderRepository> _orderRepositoryMock;
    private readonly Mock<ICustomerRepository> _customerRepositoryMock;
    private readonly Mock<IProductRepository> _productRepositoryMock;
    private readonly Mock<IMapper> _mapperMock;
    private readonly Mock<ILogger<OrderService>> _loggerMock;
    private readonly Mock<IUnitOfWork> _unitOfWorkMock;
    private readonly OrderService _orderService;
    
    public OrderServiceTests()
    {
        _orderRepositoryMock = new Mock<IOrderRepository>();
        _customerRepositoryMock = new Mock<ICustomerRepository>();
        _productRepositoryMock = new Mock<IProductRepository>();
        _mapperMock = new Mock<IMapper>();
        _loggerMock = new Mock<ILogger<OrderService>>();
        _unitOfWorkMock = new Mock<IUnitOfWork>();
        
        _orderService = new OrderService(
            _orderRepositoryMock.Object,
            _customerRepositoryMock.Object,
            _productRepositoryMock.Object,
            _mapperMock.Object,
            _loggerMock.Object,
            _unitOfWorkMock.Object);
    }
    
    [Fact]
    public async Task GetOrderByIdAsync_ValidId_ReturnsOrder()
    {
        // Arrange
        var orderId = 1;
        var order = new OrderEntity 
        { 
            Id = orderId, 
            OrderNumber = "ORD-001",
            Total = 100.00m
        };
        var orderResponse = new OrderResponse 
        { 
            OrderId = orderId, 
            OrderNumber = "ORD-001",
            Total = 100.00m
        };
        
        _orderRepositoryMock
            .Setup(r => r.GetOrderWithDetailsAsync(orderId))
            .ReturnsAsync(order);
        
        _mapperMock
            .Setup(m => m.Map<OrderResponse>(order))
            .Returns(orderResponse);
        
        // Act
        var result = await _orderService.GetOrderByIdAsync(orderId);
        
        // Assert
        Assert.NotNull(result);
        Assert.Equal(orderId, result.OrderId);
        Assert.Equal("ORD-001", result.OrderNumber);
        Assert.Equal(100.00m, result.Total);
        
        _orderRepositoryMock.Verify(
            r => r.GetOrderWithDetailsAsync(orderId), 
            Times.Once);
        _mapperMock.Verify(
            m => m.Map<OrderResponse>(order), 
            Times.Once);
    }
    
    [Fact]
    public async Task GetOrderByIdAsync_InvalidId_ThrowsOrderNotFoundException()
    {
        // Arrange
        var orderId = 999;
        _orderRepositoryMock
            .Setup(r => r.GetOrderWithDetailsAsync(orderId))
            .ReturnsAsync((OrderEntity)null);
        
        // Act & Assert
        var exception = await Assert.ThrowsAsync<OrderNotFoundException>(
            () => _orderService.GetOrderByIdAsync(orderId));
        
        Assert.Equal(orderId, exception.OrderId);
        _loggerMock.Verify(
            x => x.Log(
                LogLevel.Warning,
                It.IsAny<EventId>(),
                It.Is<It.IsAnyType>((v, t) => v.ToString().Contains("Order not found")),
                It.IsAny<Exception>(),
                It.IsAny<Func<It.IsAnyType, Exception, string>>()),
            Times.Once);
    }
    
    [Theory]
    [InlineData(1, "ORD-001", 100.00)]
    [InlineData(2, "ORD-002", 200.00)]
    [InlineData(3, "ORD-003", 300.00)]
    public async Task GetOrderByIdAsync_MultipleIds_ReturnsCorrectOrder(
        int orderId,
        string orderNumber,
        decimal total)
    {
        // Arrange
        var order = new OrderEntity 
        { 
            Id = orderId, 
            OrderNumber = orderNumber,
            Total = total
        };
        var orderResponse = new OrderResponse 
        { 
            OrderId = orderId, 
            OrderNumber = orderNumber,
            Total = total
        };
        
        _orderRepositoryMock
            .Setup(r => r.GetOrderWithDetailsAsync(orderId))
            .ReturnsAsync(order);
        _mapperMock
            .Setup(m => m.Map<OrderResponse>(order))
            .Returns(orderResponse);
        
        // Act
        var result = await _orderService.GetOrderByIdAsync(orderId);
        
        // Assert
        Assert.Equal(orderNumber, result.OrderNumber);
        Assert.Equal(total, result.Total);
    }
    
    [Fact]
    public async Task CreateOrderAsync_ValidRequest_ReturnsCreatedOrder()
    {
        // Arrange
        var request = new CreateOrderRequest
        {
            CustomerId = 1,
            Items = new List<CreateOrderItemRequest>
            {
                new() { ProductId = 1, Quantity = 2 }
            }
        };
        
        var customer = new CustomerEntity { Id = 1, FirstName = "John" };
        var product = new ProductEntity { Id = 1, Price = 50.00m, Stock = 10 };
        var order = new OrderEntity { Id = 1, OrderNumber = "ORD-20260129-00001" };
        var orderResponse = new OrderResponse { OrderId = 1 };
        
        _customerRepositoryMock
            .Setup(r => r.GetByIdAsync(1))
            .ReturnsAsync(customer);
        
        _productRepositoryMock
            .Setup(r => r.GetByIdAsync(1))
            .ReturnsAsync(product);
        
        _mapperMock
            .Setup(m => m.Map<OrderEntity>(request))
            .Returns(order);
        
        _mapperMock
            .Setup(m => m.Map<OrderResponse>(order))
            .Returns(orderResponse);
        
        _orderRepositoryMock
            .Setup(r => r.GetOrderCountForDateAsync(It.IsAny<DateTime>()))
            .ReturnsAsync(0);
        
        // Act
        var result = await _orderService.CreateOrderAsync(request);
        
        // Assert
        Assert.NotNull(result);
        _unitOfWorkMock.Verify(u => u.BeginTransactionAsync(), Times.Once);
        _unitOfWorkMock.Verify(u => u.CommitTransactionAsync(), Times.Once);
        _orderRepositoryMock.Verify(r => r.AddAsync(order), Times.Once);
    }
    
    [Fact]
    public async Task CreateOrderAsync_CustomerNotFound_ThrowsCustomerNotFoundException()
    {
        // Arrange
        var request = new CreateOrderRequest { CustomerId = 999 };
        
        _customerRepositoryMock
            .Setup(r => r.GetByIdAsync(999))
            .ReturnsAsync((CustomerEntity)null);
        
        // Act & Assert
        await Assert.ThrowsAsync<CustomerNotFoundException>(
            () => _orderService.CreateOrderAsync(request));
        
        _unitOfWorkMock.Verify(u => u.BeginTransactionAsync(), Times.Never);
    }
}
```

### 2. Integration Testing

```csharp
public class OrdersControllerIntegrationTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly WebApplicationFactory<Program> _factory;
    private readonly HttpClient _client;
    
    public OrdersControllerIntegrationTests(WebApplicationFactory<Program> factory)
    {
        _factory = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                // Remove the app's ApplicationDbContext registration
                var descriptor = services.SingleOrDefault(
                    d => d.ServiceType == typeof(DbContextOptions<ApplicationDbContext>));
                
                if (descriptor != null)
                {
                    services.Remove(descriptor);
                }
                
                // Add ApplicationDbContext using in-memory database
                services.AddDbContext<ApplicationDbContext>(options =>
                {
                    options.UseInMemoryDatabase("TestDatabase");
                });
                
                // Ensure the database is created
                var sp = services.BuildServiceProvider();
                using var scope = sp.CreateScope();
                var db = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();
                db.Database.EnsureCreated();
                
                // Seed test data
                SeedTestData(db);
            });
        });
        
        _client = _factory.CreateClient();
    }
    
    private void SeedTestData(ApplicationDbContext context)
    {
        context.Customers.AddRange(
            new CustomerEntity { Id = 1, FirstName = "John", LastName = "Doe", Email = "john@example.com" },
            new CustomerEntity { Id = 2, FirstName = "Jane", LastName = "Smith", Email = "jane@example.com" }
        );
        
        context.Products.AddRange(
            new ProductEntity { Id = 1, Name = "Product 1", Price = 50.00m, Stock = 100 },
            new ProductEntity { Id = 2, Name = "Product 2", Price = 75.00m, Stock = 50 }
        );
        
        context.SaveChanges();
    }
    
    [Fact]
    public async Task GetOrders_ReturnsSuccessAndCorrectContentType()
    {
        // Act
        var response = await _client.GetAsync("/api/orders");
        
        // Assert
        response.EnsureSuccessStatusCode();
        Assert.Equal("application/json; charset=utf-8",
            response.Content.Headers.ContentType?.ToString());
    }
    
    [Fact]
    public async Task CreateOrder_ValidRequest_ReturnsCreated()
    {
        // Arrange
        var request = new CreateOrderRequest
        {
            CustomerId = 1,
            Items = new List<CreateOrderItemRequest>
            {
                new() { ProductId = 1, Quantity = 2 }
            },
            ShippingAddress = "123 Main St, City, State 12345"
        };
        
        var content = new StringContent(
            JsonSerializer.Serialize(request),
            Encoding.UTF8,
            "application/json");
        
        // Act
        var response = await _client.PostAsync("/api/orders", content);
        
        // Assert
        Assert.Equal(HttpStatusCode.Created, response.StatusCode);
        
        var responseString = await response.Content.ReadAsStringAsync();
        var apiResponse = JsonSerializer.Deserialize<ApiResponse<OrderResponse>>(
            responseString,
            new JsonSerializerOptions { PropertyNameCaseInsensitive = true });
        
        Assert.NotNull(apiResponse);
        Assert.True(apiResponse.Success);
        Assert.NotNull(apiResponse.Data);
        Assert.True(apiResponse.Data.OrderId > 0);
    }
    
    [Fact]
    public async Task CreateOrder_InvalidCustomer_ReturnsBadRequest()
    {
        // Arrange
        var request = new CreateOrderRequest
        {
            CustomerId = 999, // Non-existent customer
            Items = new List<CreateOrderItemRequest>
            {
                new() { ProductId = 1, Quantity = 2 }
            },
            ShippingAddress = "123 Main St"
        };
        
        var content = new StringContent(
            JsonSerializer.Serialize(request),
            Encoding.UTF8,
            "application/json");
        
        // Act
        var response = await _client.PostAsync("/api/orders", content);
        
        // Assert
        Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
    }
    
    [Fact]
    public async Task GetOrder_ExistingId_ReturnsOrder()
    {
        // Arrange - First create an order
        var createRequest = new CreateOrderRequest
        {
            CustomerId = 1,
            Items = new List<CreateOrderItemRequest>
            {
                new() { ProductId = 1, Quantity = 1 }
            },
            ShippingAddress = "123 Main St"
        };
        
        var createContent = new StringContent(
            JsonSerializer.Serialize(createRequest),
            Encoding.UTF8,
            "application/json");
        
        var createResponse = await _client.PostAsync("/api/orders", createContent);
        var createResponseString = await createResponse.Content.ReadAsStringAsync();
        var createApiResponse = JsonSerializer.Deserialize<ApiResponse<OrderResponse>>(
            createResponseString,
            new JsonSerializerOptions { PropertyNameCaseInsensitive = true });
        
        var orderId = createApiResponse.Data.OrderId;
        
        // Act - Get the created order
        var getResponse = await _client.GetAsync($"/api/orders/{orderId}");
        
        // Assert
        getResponse.EnsureSuccessStatusCode();
        
        var getResponseString = await getResponse.Content.ReadAsStringAsync();
        var getApiResponse = JsonSerializer.Deserialize<ApiResponse<OrderResponse>>(
            getResponseString,
            new JsonSerializerOptions { PropertyNameCaseInsensitive = true });
        
        Assert.NotNull(getApiResponse);
        Assert.True(getApiResponse.Success);
        Assert.Equal(orderId, getApiResponse.Data.OrderId);
    }
}
```

### 3. Test Data Builders

```csharp
public class OrderTestDataBuilder
{
    private int _id = 1;
    private string _orderNumber = "ORD-001";
    private DateTime _orderDate = DateTime.UtcNow;
    private int _customerId = 1;
    private decimal _subtotal = 100.00m;
    private decimal _tax = 8.00m;
    private decimal _total = 108.00m;
    private OrderStatus _status = OrderStatus.Pending;
    private List<OrderItemEntity> _items = new();
    
    public OrderTestDataBuilder WithId(int id)
    {
        _id = id;
        return this;
    }
    
    public OrderTestDataBuilder WithOrderNumber(string orderNumber)
    {
        _orderNumber = orderNumber;
        return this;
    }
    
    public OrderTestDataBuilder WithCustomerId(int customerId)
    {
        _customerId = customerId;
        return this;
    }
    
    public OrderTestDataBuilder WithTotal(decimal total)
    {
        _total = total;
        _subtotal = total / 1.08m; // Assuming 8% tax
        _tax = _total - _subtotal;
        return this;
    }
    
    public OrderTestDataBuilder WithStatus(OrderStatus status)
    {
        _status = status;
        return this;
    }
    
    public OrderTestDataBuilder AddItem(int productId, int quantity, decimal unitPrice)
    {
        _items.Add(new OrderItemEntity
        {
            ProductId = productId,
            Quantity = quantity,
            UnitPrice = unitPrice
        });
        return this;
    }
    
    public OrderTestDataBuilder WithOrderDate(DateTime orderDate)
    {
        _orderDate = orderDate;
        return this;
    }
    
    public OrderEntity Build()
    {
        return new OrderEntity
        {
            Id = _id,
            OrderNumber = _orderNumber,
            OrderDate = _orderDate,
            CustomerId = _customerId,
            Subtotal = _subtotal,
            Tax = _tax,
            Total = _total,
            Status = _status,
            OrderItems = _items
        };
    }
}

public class CustomerTestDataBuilder
{
    private int _id = 1;
    private string _firstName = "John";
    private string _lastName = "Doe";
    private string _email = "john.doe@example.com";
    private string _phone = "555-1234";
    
    public CustomerTestDataBuilder WithId(int id)
    {
        _id = id;
        return this;
    }
    
    public CustomerTestDataBuilder WithName(string firstName, string lastName)
    {
        _firstName = firstName;
        _lastName = lastName;
        return this;
    }
    
    public CustomerTestDataBuilder WithEmail(string email)
    {
        _email = email;
        return this;
    }
    
    public CustomerEntity Build()
    {
        return new CustomerEntity
        {
            Id = _id,
            FirstName = _firstName,
            LastName = _lastName,
            Email = _email,
            Phone = _phone
        };
    }
}

// Usage in tests
[Fact]
public async Task ProcessOrder_WithMultipleItems_CalculatesCorrectTotal()
{
    // Arrange
    var order = new OrderTestDataBuilder()
        .WithId(1)
        .WithOrderNumber("ORD-001")
        .WithCustomerId(1)
        .AddItem(productId: 1, quantity: 2, unitPrice: 25.00m)
        .AddItem(productId: 2, quantity: 1, unitPrice: 50.00m)
        .WithTotal(108.00m)
        .Build();
    
    var customer = new CustomerTestDataBuilder()
        .WithId(1)
        .WithName("John", "Doe")
        .WithEmail("john@example.com")
        .Build();
    
    // Act & Assert
    Assert.Equal(2, order.OrderItems.Count);
    Assert.Equal(108.00m, order.Total);
}
```

### 4. Testing Checklist

- [ ] Unit tests cover all business logic
- [ ] Integration tests cover critical API endpoints
- [ ] Test data builders used for complex object creation
- [ ] Tests follow AAA pattern (Arrange, Act, Assert)
- [ ] Tests are isolated and independent
- [ ] Mock external dependencies
- [ ] Test both success and failure scenarios
- [ ] Use meaningful test names that describe the scenario
- [ ] Aim for 80%+ code coverage
- [ ] Tests run fast (< 1 second per test)

---

## Code Review Process

### 1. Pre-Review Checklist (Author)

Before submitting code for review:

- [ ] Code compiles without errors or warnings
- [ ] All tests pass locally
- [ ] Code follows naming conventions and coding standards
- [ ] Added XML documentation for public methods
- [ ] Removed commented-out code and debug statements
- [ ] Added/updated unit tests for new functionality
- [ ] Checked for security vulnerabilities
- [ ] Verified no sensitive data is committed
- [ ] Reviewed own code diff before requesting review
- [ ] Pull request description is clear and complete
- [ ] Linked related issues/tickets
- [ ] Updated documentation if needed

### 2. Review Checklist (Reviewer)

#### Functionality
- [ ] Code works as intended
- [ ] Edge cases are handled
- [ ] Error handling is appropriate
- [ ] Business logic is correct
- [ ] No obvious bugs

#### Design & Architecture
- [ ] Code follows SOLID principles
- [ ] Appropriate design patterns used
- [ ] Dependencies are properly injected
- [ ] Separation of concerns is maintained
- [ ] Code is in the correct layer

#### Code Quality
- [ ] Methods are focused and not too long (< 50 lines)
- [ ] Methods have <= 5 parameters
- [ ] Naming is clear and consistent
- [ ] No code duplication
- [ ] Complex logic is documented
- [ ] Code is readable and maintainable

#### Performance
- [ ] No obvious performance issues
- [ ] Async/await used appropriately
- [ ] Database queries are optimized
- [ ] Caching used where appropriate
- [ ] No N+1 query problems

#### Security
- [ ] Input validation is present
- [ ] No SQL injection vulnerabilities
- [ ] No sensitive data exposure
- [ ] Authentication/authorization properly implemented
- [ ] CORS configured correctly

#### Testing
- [ ] Unit tests are present and meaningful
- [ ] Test coverage is adequate (aim for 80%+)
- [ ] Tests are well-named and easy to understand
- [ ] Integration tests for critical paths
- [ ] Tests are isolated and repeatable

### 3. Review Comment Guidelines

#### Good Review Comments

```
✓ GOOD: "Consider using a repository pattern here for better testability. 
         This will make it easier to mock the data access layer in unit tests."

✓ GOOD: "This method is doing too much. Consider extracting the validation 
         logic into a separate ValidateOrder() method to improve readability."

✓ GOOD: "Great use of LINQ here! This is much more readable than a foreach loop. 
         One suggestion: consider using .Any() instead of .Count() > 0 for 
         better performance."

✓ GOOD: "Question: Have you considered what happens if customerId is null? 
         Should we add a null check or validation?"

✓ GOOD: "Nit: Variable name 'temp' isn't very descriptive. Maybe 'orderTotal' 
         or 'calculatedAmount' would be clearer?"

✓ GOOD: "Security concern: This endpoint doesn't check user permissions. 
         Should we add an [Authorize] attribute?"

✓ GOOD: "This looks good! I like how you've structured the error handling. 
         Just one minor suggestion about the logging level..."
```

#### Poor Review Comments

```
✗ BAD: "This is wrong"
       (Not specific, doesn't explain what's wrong or how to fix it)

✗ BAD: "Why did you do it this way?"
       (Sounds accusatory, doesn't provide guidance)

✗ BAD: "I don't like this"
       (Personal preference without justification)

✗ BAD: "Fix this"
       (Not helpful, doesn't explain what needs fixing)

✗ BAD: "This is terrible code"
       (Unprofessional and demoralizing)

✗ BAD: "You should have used X instead of Y"
       (Better: "Consider using X instead of Y because...")
```

### 4. Pull Request Template

```markdown
## Description
[Provide a brief description of the changes in this PR]

## Type of Change
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update
- [ ] Refactoring (no functional changes)
- [ ] Performance improvement
- [ ] Code cleanup

## Related Issues
Closes #[issue number]
Related to #[issue number]

## Changes Made
- [List the key changes made in this PR]
- [Another change]
- [Another change]

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing performed
- [ ] All tests passing locally

## Screenshots (if applicable)
[Add screenshots here if UI changes were made]

## Checklist
- [ ] Code follows project coding standards
- [ ] Self-review completed
- [ ] Code commented where necessary
- [ ] XML documentation added for public APIs
- [ ] Documentation updated (README, wiki, etc.)
- [ ] No new warnings generated
- [ ] Tests pass locally
- [ ] No sensitive data committed
- [ ] Database migrations added (if applicable)
- [ ] API documentation updated (if applicable)

## Deployment Notes
[Any special deployment considerations or steps]

## Rollback Plan
[How to rollback this change if needed]

## Additional Notes
[Any additional information that reviewers should know]
```

### 5. Review Response Guidelines

#### For Authors Receiving Feedback

```
✓ GOOD: "Thanks for catching that! I'll add the null check."

✓ GOOD: "Good point about the performance. Let me refactor this to use 
         AsNoTracking() for the read-only query."

✓ GOOD: "I chose this approach because... but I can see your point about 
         maintainability. Let me refactor it."

✓ GOOD: "That's a great suggestion! I'll update the code to use the 
         repository pattern."

✗ BAD: "This is how I always do it"
       (Defensive, not open to learning)

✗ BAD: "It works fine, why change it?"
       (Dismissive of feedback)

✗ BAD: "You're wrong"
       (Confrontational, unprofessional)
```

---

## Common Issues & Solutions

### 1. N+1 Query Problem

**Problem:**
```csharp
// ✗ WRONG - N+1 queries (1 query for orders + N queries for customers)
public async Task<List<OrderDto>> GetOrdersAsync()
{
    var orders = await _context.Orders.ToListAsync(); // 1 query
    
    var orderDtos = new List<OrderDto>();
    foreach (var order in orders) // N queries
    {
        // Additional query for each order!
        var customer = await _context.Customers
            .FirstOrDefaultAsync(c => c.Id == order.CustomerId);
        
        orderDtos.Add(new OrderDto
        {
            OrderNumber = order.OrderNumber,
            CustomerName = customer.Name
        });
    }
    
    return orderDtos;
}
```

**Solution:**
```csharp
// ✓ CORRECT - Single query with Include
public async Task<List<OrderDto>> GetOrdersAsync()
{
    return await _context.Orders
        .Include(o => o.Customer) // Eager loading
        .Select(o => new OrderDto
        {
            OrderNumber = o.OrderNumber,
            CustomerName = o.Customer.Name
        })
        .ToListAsync(); // Single query with JOIN
}
```

### 2. Blocking Async Code

**Problem:**
```csharp
// ✗ WRONG - Blocking async code (can cause deadlocks)
public Order GetOrder(int id)
{
    return _orderRepository.GetByIdAsync(id).Result;
    // or
    return _orderRepository.GetByIdAsync(id).GetAwaiter().GetResult();
}

// ✗ WRONG - Mixing sync and async
public void ProcessOrders()
{
    var orders = GetOrdersAsync().Result;
    foreach (var order in orders)
    {
        ProcessOrder(order).Wait();
    }
}
```

**Solution:**
```csharp
// ✓ CORRECT - Async all the way
public async Task<Order> GetOrderAsync(int id)
{
    return await _orderRepository.GetByIdAsync(id);
}

// ✓ CORRECT - Fully async
public async Task ProcessOrdersAsync()
{
    var orders = await GetOrdersAsync();
    foreach (var order in orders)
    {
        await ProcessOrderAsync(order);
    }
}
```

### 3. Exception Swallowing

**Problem:**
```csharp
// ✗ WRONG - Swallowing exceptions (silent failure)
public async Task ProcessOrder(int orderId)
{
    try
    {
        await _orderService.ProcessAsync(orderId);
    }
    catch
    {
        // Silent failure - no logging, no re-throw
    }
}

// ✗ WRONG - Catching and doing nothing
public async Task SaveOrder(Order order)
{
    try
    {
        await _orderRepository.AddAsync(order);
        await _unitOfWork.SaveChangesAsync();
    }
    catch (Exception ex)
    {
        // Logged but not re-thrown - caller thinks it succeeded!
        _logger.LogError(ex, "Error saving order");
    }
}
```

**Solution:**
```csharp
// ✓ CORRECT - Log and re-throw or handle appropriately
public async Task ProcessOrder(int orderId)
{
    try
    {
        await _orderService.ProcessAsync(orderId);
    }
    catch (OrderNotFoundException ex)
    {
        _logger.LogWarning(ex, 
            "Order not found while processing: {OrderId}", orderId);
        throw; // Re-throw to let caller handle
    }
    catch (BusinessException ex)
    {
        _logger.LogWarning(ex, 
            "Business exception while processing order {OrderId}", orderId);
        throw; // Re-throw business exceptions
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, 
            "Unexpected error while processing order {OrderId}", orderId);
        throw; // Always re-throw unexpected exceptions
    }
}

// ✓ CORRECT - Specific exception handling
public async Task SaveOrder(Order order)
{
    try
    {
        await _orderRepository.AddAsync(order);
        await _unitOfWork.SaveChangesAsync();
    }
    catch (DbUpdateException ex)
    {
        _logger.LogError(ex, "Database error saving order");
        throw new DataAccessException("Failed to save order", ex);
    }
}
```

### 4. Memory Leaks from Undisposed Resources

**Problem:**
```csharp
// ✗ WRONG - Not disposing resources
public async Task ProcessFile(string path)
{
    var stream = new FileStream(path, FileMode.Open);
    var reader = new StreamReader(stream);
    var content = await reader.ReadToEndAsync();
    // Stream and reader never disposed - FILE HANDLE LEAK!
}

// ✗ WRONG - Creating DbContext manually
public async Task<Order> GetOrder(int id)
{
    var context = new ApplicationDbContext();
    var order = await context.Orders.FindAsync(id);
    return order;
    // Context never disposed - CONNECTION LEAK!
}

// ✗ WRONG - Creating HttpClient in method
public async Task<string> CallApi()
{
    var client = new HttpClient();
    var response = await client.GetStringAsync("https://api.example.com");
    client.Dispose();
    return response;
    // Socket exhaustion due to TIME_WAIT state!
}
```

**Solution:**
```csharp
// ✓ CORRECT - Using statement ensures disposal
public async Task ProcessFile(string path)
{
    using var stream = new FileStream(path, FileMode.Open);
    using var reader = new StreamReader(stream);
    var content = await reader.ReadToEndAsync();
    // Resources automatically disposed
}

// ✓ CORRECT - Inject DbContext via DI
public class OrderRepository
{
    private readonly ApplicationDbContext _context;
    
    public OrderRepository(ApplicationDbContext context)
    {
        _context = context; // DI container handles disposal
    }
    
    public async Task<Order> GetOrder(int id)
    {
        return await _context.Orders.FindAsync(id);
    }
}

// ✓ CORRECT - Use HttpClientFactory
public class ApiService
{
    private readonly IHttpClientFactory _httpClientFactory;
    
    public ApiService(IHttpClientFactory httpClientFactory)
    {
        _httpClientFactory = httpClientFactory;
    }
    
    public async Task<string> CallApi()
    {
        var client = _httpClientFactory.CreateClient();
        return await client.GetStringAsync("https://api.example.com");
        // HttpClient managed by factory
    }
}
```

### 5. Inefficient String Concatenation

**Problem:**
```csharp
// ✗ WRONG - Inefficient string concatenation in loop
public string BuildReport(List<Order> orders)
{
    string report = "";
    foreach (var order in orders)
    {
        report += $"Order: {order.OrderNumber}, Total: {order.Total}\n";
        // Creates new string object on each iteration!
    }
    return report;
}

// ✗ WRONG - Multiple concatenations
public string FormatAddress(Address address)
{
    var result = address.Street + ", ";
    result += address.City + ", ";
    result += address.State + " ";
    result += address.ZipCode;
    return result;
}
```

**Solution:**
```csharp
// ✓ CORRECT - Use StringBuilder for loops
public string BuildReport(List<Order> orders)
{
    var sb = new StringBuilder();
    foreach (var order in orders)
    {
        sb.AppendLine($"Order: {order.OrderNumber}, Total: {order.Total}");
    }
    return sb.ToString();
}

// ✓ CORRECT - String interpolation for simple cases
public string FormatAddress(Address address)
{
    return $"{address.Street}, {address.City}, {address.State} {address.ZipCode}";
}

// ✓ CORRECT - String.Join for collections
public string FormatOrderItems(List<string> items)
{
    return string.Join(", ", items);
}
```

### 6. Improper Null Handling

**Problem:**
```csharp
// ✗ WRONG - Not checking for null
public string GetCustomerFullName(Order order)
{
    return order.Customer.FirstName + " " + order.Customer.LastName;
    // NullReferenceException if order or Customer is null!
}

// ✗ WRONG - Returning null from collection methods
public List<Order> GetOrders(int customerId)
{
    var customer = _customerRepository.GetById(customerId);
    return customer?.Orders; // Returns null if customer not found
}
```

**Solution:**
```csharp
// ✓ CORRECT - Null checks with early return
public string GetCustomerFullName(Order order)
{
    if (order == null)
        throw new ArgumentNullException(nameof(order));
    
    if (order.Customer == null)
        return "Unknown Customer";
    
    return $"{order.Customer.FirstName} {order.Customer.LastName}".Trim();
}

// ✓ CORRECT - Null-coalescing operator
public string GetCustomerEmail(Order order)
{
    return order?.Customer?.Email ?? "no-email@example.com";
}

// ✓ CORRECT - Return empty collection instead of null
public List<Order> GetOrders(int customerId)
{
    var customer = _customerRepository.GetById(customerId);
    return customer?.Orders ?? new List<Order>();
    // Or: return customer?.Orders ?? Enumerable.Empty<Order>().ToList();
}

// ✓ CORRECT - Use C# 8+ nullable reference types
public string? GetCustomerNotes(int customerId)
{
    var customer = _customerRepository.GetById(customerId);
    return customer?.Notes; // Compiler knows this can be null
}
```

---

## Tools & Automation

### 1. Static Code Analysis

**Recommended Tools:**

1. **SonarQube/SonarCloud**
   - Comprehensive code quality and security analysis
   - Detects bugs, code smells, and security vulnerabilities
   - Tracks technical debt
   - Supports C# and .NET

2. **Roslyn Analyzers**
   - Built-in .NET code analysis
   - Real-time feedback in Visual Studio
   - Custom analyzers can be created

3. **StyleCop Analyzers**
   - Enforces coding style and conventions
   - Integrates with Roslyn
   - Customizable rules

4. **Security Code Scan**
   - Security vulnerability detection
   - Checks for common security issues
   - Integrates with build pipeline

**Configuration Example (.editorconfig):**

```ini
root = true

[*.cs]
# Indentation and spacing
indent_style = space
indent_size = 4
end_of_line = crlf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true

# Naming conventions
dotnet_naming_rule.interfaces_should_be_pascal_case_prefixed_with_i.severity = warning
dotnet_naming_rule.interfaces_should_be_pascal_case_prefixed_with_i.symbols = interface
dotnet_naming_rule.interfaces_should_be_pascal_case_prefixed_with_i.style = pascal_case_prefixed_with_i

dotnet_naming_symbols.interface.applicable_kinds = interface
dotnet_naming_symbols.interface.applicable_accessibilities = public, internal, private, protected, protected_internal, private_protected
dotnet_naming_symbols.interface.required_modifiers =

dotnet_naming_style.pascal_case_prefixed_with_i.required_prefix = I
dotnet_naming_style.pascal_case_prefixed_with_i.capitalization = pascal_case

# Code quality rules
dotnet_diagnostic.CA1816.severity = warning
dotnet_diagnostic.CA2007.severity = none
dotnet_diagnostic.CA1062.severity = warning
dotnet_diagnostic.CA2201.severity = warning

# Style rules
csharp_prefer_braces = true:warning
csharp_prefer_simple_using_statement = true:suggestion
csharp_style_namespace_declarations = file_scoped:warning

# Code style
csharp_new_line_before_open_brace = all
csharp_new_line_before_else = true
csharp_new_line_before_catch = true
csharp_new_line_before_finally = true
```

### 2. Code Coverage Tools

**Recommended Tools:**

1. **Coverlet** - Cross-platform code coverage tool
2. **dotnet-coverage** - Built-in coverage tool
3. **ReportGenerator** - Generate HTML coverage reports

**Usage:**

```bash
# Run tests with coverage
dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=opencover

# Generate HTML report
dotnet tool install -g dotnet-reportgenerator-globaltool
reportgenerator -reports:coverage.opencover.xml -targetdir:coveragereport -reporttypes:Html

# View coverage threshold
dotnet test /p:CollectCoverage=true /p:Threshold=80
```

**Coverage Configuration (in .csproj):**

```xml
<PropertyGroup>
  <CollectCoverage>true</CollectCoverage>
  <CoverletOutputFormat>opencover</CoverletOutputFormat>
  <Threshold>80</Threshold>
  <ThresholdType>line,branch,method</ThresholdType>
  <ExcludeByFile>**/Migrations/*.cs</ExcludeByFile>
</PropertyGroup>
```

### 3. CI/CD Pipeline Integration

**Example GitHub Actions Workflow:**

```yaml
name: .NET CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v3
    
    - name: Setup .NET
      uses: actions/setup-dotnet@v3
      with:
        dotnet-version: 8.0.x
    
    - name: Restore dependencies
      run: dotnet restore
    
    - name: Build
      run: dotnet build --no-restore --configuration Release
    
    - name: Run tests
      run: dotnet test --no-build --configuration Release --verbosity normal /p:CollectCoverage=true /p:CoverletOutputFormat=opencover
    
    - name: Code Coverage Report
      run: |
        dotnet tool install -g dotnet-reportgenerator-globaltool
        reportgenerator -reports:**/coverage.opencover.xml -targetdir:coverage -reporttypes:"Html;JsonSummary"
    
    - name: Upload coverage reports
      uses: actions/upload-artifact@v3
      with:
        name: coverage-report
        path: coverage/
    
    - name: SonarCloud Scan
      uses: SonarSource/sonarcloud-github-action@master
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
      with:
        args: >
          -Dsonar.organization=your-org
          -Dsonar.projectKey=your-project-key
          -Dsonar.cs.opencover.reportsPaths=**/coverage.opencover.xml
    
    - name: Check code coverage threshold
      run: |
        dotnet test /p:CollectCoverage=true /p:Threshold=80 /p:ThresholdType=line,branch
```

**Example Azure DevOps Pipeline:**

```yaml
trigger:
  branches:
    include:
    - main
    - develop

pool:
  vmImage: 'ubuntu-latest'

variables:
  buildConfiguration: 'Release'

steps:
- task: UseDotNet@2
  displayName: 'Install .NET SDK'
  inputs:
    version: '8.0.x'

- task: DotNetCoreCLI@2
  displayName: 'Restore NuGet packages'
  inputs:
    command: 'restore'
    projects: '**/*.csproj'

- task: DotNetCoreCLI@2
  displayName: 'Build solution'
  inputs:
    command: 'build'
    projects: '**/*.csproj'
    arguments: '--configuration $(buildConfiguration) --no-restore'

- task: DotNetCoreCLI@2
  displayName: 'Run tests with coverage'
  inputs:
    command: 'test'
    projects: '**/*Tests.csproj'
    arguments: '--configuration $(buildConfiguration) --no-build /p:CollectCoverage=true /p:CoverletOutputFormat=cobertura'
    publishTestResults: true

- task: PublishCodeCoverageResults@1
  displayName: 'Publish code coverage'
  inputs:
    codeCoverageTool: 'Cobertura'
    summaryFileLocation: '$(System.DefaultWorkingDirectory)/**/coverage.cobertura.xml'

- task: SonarCloudAnalyze@1
  displayName: 'Run SonarCloud analysis'
```

### 4. Pre-commit Hooks

**Example using Husky.NET:**

```bash
# Install Husky.NET
dotnet tool install husky -g

# Initialize Husky
husky install

# Add pre-commit hook
husky add pre-commit -c "dotnet format --verify-no-changes"
husky add pre-commit -c "dotnet build --no-restore"
husky add pre-commit -c "dotnet test --no-build"
```

### 5. Automated Code Formatting

**Using dotnet format:**

```bash
# Format entire solution
dotnet format

# Check formatting without making changes
dotnet format --verify-no-changes

# Format specific folder
dotnet format --include src/CompanyName.ProductName.API/
```

**.NET Format Configuration (in .editorconfig):**

```ini
[*.cs]
# Organize usings
dotnet_sort_system_directives_first = true
dotnet_separate_import_directive_groups = false

# this. preferences
dotnet_style_qualification_for_field = false:warning
dotnet_style_qualification_for_property = false:warning
dotnet_style_qualification_for_method = false:warning
dotnet_style_qualification_for_event = false:warning

# var preferences
csharp_style_var_for_built_in_types = true:suggestion
csharp_style_var_when_type_is_apparent = true:suggestion
csharp_style_var_elsewhere = true:suggestion

# Expression-bodied members
csharp_style_expression_bodied_methods = false:none
csharp_style_expression_bodied_constructors = false:none
csharp_style_expression_bodied_operators = false:none
csharp_style_expression_bodied_properties = true:suggestion
csharp_style_expression_bodied_indexers = true:suggestion
csharp_style_expression_bodied_accessors = true:suggestion
```

---

## Appendix

### A. Coding Standards Summary

| Standard | Requirement | Priority | Status |
|----------|-------------|----------|--------|
| Async/Await | All I/O operations must be asynchronous | Critical | ☐ |
| Exception Handling | Global middleware for exception handling | Critical | ☐ |
| Response Pattern | Standardized API response format | High | ☐ |
| AutoMapper | Use AutoMapper for object mapping | High | ☐ |
| IDisposable | Proper disposal of resources | High | ☐ |
| Method Length | Maximum 50 lines per method | Medium | ☐ |
| Method Parameters | Maximum 5 parameters per method | Medium | ☐ |
| Naming - Classes | PascalCase (OrderService) | High | ☐ |
| Naming - Parameters | camelCase (orderId, customerName) | High | ☐ |
| Naming - Constants | UPPER_SNAKE_CASE (MAX_RETRY_COUNT) | Medium | ☐ |
| Security | Input validation, SQL injection prevention | Critical | ☐ |
| Performance | Query optimization, caching | High | ☐ |
| Testing | 80%+ code coverage | High | ☐ |
| Documentation | XML comments for public APIs | Medium | ☐ |
| Logging | Structured logging with correlation IDs | High | ☐ |

### B. Quick Reference - Naming Conventions

| Element | Convention | Example | Notes |
|---------|-----------|---------|-------|
| Classes | PascalCase | `OrderService`, `CustomerRepository` | Descriptive, noun-based |
| Interfaces | I + PascalCase | `IOrderService`, `IRepository<T>` | Start with 'I' |
| Methods | PascalCase | `GetOrderById`, `CreateCustomer` | Verb-based, action-oriented |
| Async Methods | PascalCase + Async | `GetOrderByIdAsync`, `CreateOrderAsync` | End with 'Async' |
| Parameters | camelCase | `orderId`, `customerName`, `isActive` | Descriptive, lowercase first |
| Local Variables | camelCase | `totalAmount`, `itemCount` | Clear and concise |
| Private Fields | _camelCase | `_orderRepository`, `_mapper` | Prefix with underscore |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT`, `DEFAULT_TIMEOUT` | All caps, underscores |
| Properties | PascalCase | `OrderId`, `CustomerName`, `IsActive` | Descriptive, noun-based |
| Events | PascalCase | `OrderCreated`, `PaymentProcessed` | Past tense for notifications |
| Namespaces | PascalCase | `CompanyName.ProductName.API` | Hierarchical structure |
| Enums | PascalCase | `OrderStatus`, `PaymentMethod` | Singular noun |
| Enum Values | PascalCase | `Pending`, `Completed`, `Cancelled` | Descriptive |
| Boolean Properties | Is/Has/Can/Should | `IsActive`, `HasDiscount`, `CanProcess` | Prefix with verb |

### C. HTTP Status Codes Reference

| Code | Meaning | When to Use | Example Scenario |
|------|---------|-------------|------------------|
| 200 | OK | Successful GET, PUT, PATCH | Retrieved order details |
| 201 | Created | Successful POST creating resource | Created new order |
| 204 | No Content | Successful DELETE | Deleted order successfully |
| 400 | Bad Request | Invalid input/validation error | Missing required field |
| 401 | Unauthorized | Not authenticated | Missing or invalid token |
| 403 | Forbidden | Not authorized | User doesn't have permission |
| 404 | Not Found | Resource doesn't exist | Order ID not found |
| 409 | Conflict | Resource conflict | Duplicate order number |
| 422 | Unprocessable Entity | Semantic error | Valid format but business rule violation |
| 429 | Too Many Requests | Rate limit exceeded | API rate limit hit |
| 500 | Internal Server Error | Unexpected server error | Unhandled exception |
| 503 | Service Unavailable | Temporary unavailability | Database connection failed |

### D. Common Entity Framework Patterns

```csharp
// Read operations
var order = await _context.Orders.FindAsync(id);                    // By primary key
var order = await _context.Orders.FirstOrDefaultAsync(o => o.Id == id);  // By condition
var orders = await _context.Orders.Where(o => o.Status == OrderStatus.Pending).ToListAsync();
var count = await _context.Orders.CountAsync();
var exists = await _context.Orders.AnyAsync(o => o.Id == id);

// Eager loading
var order = await _context.Orders
    .Include(o => o.Customer)
    .Include(o => o.OrderItems)
        .ThenInclude(oi => oi.Product)
    .FirstOrDefaultAsync(o => o.Id == id);

// Projection
var orderDtos = await _context.Orders
    .Select(o => new OrderDto { OrderNumber = o.OrderNumber, Total = o.Total })
    .ToListAsync();

// Pagination
var orders = await _context.Orders
    .OrderByDescending(o => o.OrderDate)
    .Skip((page - 1) * pageSize)
    .Take(pageSize)
    .ToListAsync();

// Grouping
var ordersByCustomer = await _context.Orders
    .GroupBy(o => o.CustomerId)
    .Select(g => new { CustomerId = g.Key, OrderCount = g.Count() })
    .ToListAsync();

// Write operations
_context.Orders.Add(order);                           // Add single
_context.Orders.AddRange(orders);                     // Add multiple
_context.Orders.Update(order);                        // Update
_context.Orders.Remove(order);                        // Delete single
_context.Orders.RemoveRange(orders);                  // Delete multiple
await _context.SaveChangesAsync();                    // Persist changes

// Transactions
using var transaction = await _context.Database.BeginTransactionAsync();
try
{
    _context.Orders.Add(order);
    await _context.SaveChangesAsync();
    await transaction.CommitAsync();
}
catch
{
    await transaction.RollbackAsync();
    throw;
}

// Raw SQL
var orders = await _context.Orders
    .FromSqlRaw("SELECT * FROM Orders WHERE CustomerId = {0}", customerId)
    .ToListAsync();

// AsNoTracking for read-only queries
var orders = await _context.Orders
    .AsNoTracking()
    .ToListAsync();
```

### E. Useful Resources

**Official Documentation:**
- **Microsoft .NET Documentation:** https://docs.microsoft.com/en-us/dotnet/
- **C# Programming Guide:** https://docs.microsoft.com/en-us/dotnet/csharp/
- **ASP.NET Core Documentation:** https://docs.microsoft.com/en-us/aspnet/core/
- **Entity Framework Core:** https://docs.microsoft.com/en-us/ef/core/
- **C# Coding Conventions:** https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions

**Best Practices & Guidelines:**
- **REST API Guidelines:** https://github.com/microsoft/api-guidelines
- **SOLID Principles:** https://www.digitalocean.com/community/conceptual_articles/s-o-l-i-d-the-first-five-principles-of-object-oriented-design
- **Clean Code Principles:** https://github.com/thangchung/clean-code-dotnet

**Books:**
- **Clean Code** by Robert C. Martin
- **Design Patterns: Elements of Reusable Object-Oriented Software** by Gang of Four
- **Refactoring: Improving the Design of Existing Code** by Martin Fowler
- **Domain-Driven Design** by Eric Evans
- **C# in Depth** by Jon Skeet

**Community & Forums:**
- **Stack Overflow:** https://stackoverflow.com/questions/tagged/c%23
- **Reddit r/dotnet:** https://reddit.com/r/dotnet
- **.NET Foundation:** https://dotnetfoundation.org/

**Code Quality Tools:**
- **SonarQube:** https://www.sonarqube.org/
- **ReSharper:** https://www.jetbrains.com/resharper/
- **CodeMaid:** https://www.codemaid.net/

### F. Glossary

**API** - Application Programming Interface  
**CRUD** - Create, Read, Update, Delete  
**DTO** - Data Transfer Object  
**DI** - Dependency Injection  
**IoC** - Inversion of Control  
**SOLID** - Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion  
**CQRS** - Command Query Responsibility Segregation  
**ORM** - Object-Relational Mapping  
**REST** - Representational State Transfer  
**JWT** - JSON Web Token  
**CORS** - Cross-Origin Resource Sharing  
**CI/CD** - Continuous Integration/Continuous Deployment  
**TDD** - Test-Driven Development  
**BDD** - Behavior-Driven Development  
**AAA** - Arrange, Act, Assert (testing pattern)

---

## Document Revision History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 2.0 | January 29, 2026 | Comprehensive expansion with detailed examples, complete sections on security, performance, testing, tools, and common issues | Development Team |
| 1.0 | January 29, 2026 | Initial version with basic coding standards | Development Team |

---

**End of Document**

*This document is a living document and should be updated as coding standards evolve and new best practices emerge.*
