<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Code Review Guide</h1>
<h3>Best Practices &amp; Coding Standards</h3>

Field | Value
-- | --
Document Version | 2.5
Created | January 15, 2025
Last Reviewed | January 29, 2026
Document Owner | Engineering Lead
Questions / Feedback | Open a discussion thread in the team repo or ping #dev-standards in Slack


<h4>Examples</h4>
<pre><code class="language-csharp">public class OrderService(
    IOrderRepository orderRepository,
    IMapper mapper,
    ILogger&lt;OrderService&gt; logger) : IOrderService
{
    // PascalCase constant — aligns with Microsoft guidelines
    private const int MaxItemsPerOrder = 100;

    public async Task&lt;Order?&gt; GetOrderByIdAsync(int orderId)
    {
        var order = await orderRepository.GetByIdAsync(orderId);

        if (order is null)
        {
            logger.LogWarning("Order not found: {OrderId}", orderId);
            return null;
        }

        return order;
    }
}

// Boolean naming — use Is/Has/Can/Should prefix
public bool IsActive { get; set; }
public bool HasDiscount { get; set; }
public bool CanProcess { get; set; }
public bool ShouldNotify { get; set; }

// Collections — plural noun
public List&lt;Order&gt; Orders { get; set; } = new();
public IEnumerable&lt;Customer&gt; Customers { get; set; } = Enumerable.Empty&lt;Customer&gt;();
</code></pre>
<hr>
<h2>Architecture &amp; Design Patterns</h2>
<h3>1. Layered Architecture</h3>
<blockquote>
<p><strong>Naming note:</strong> This architecture applies a clean layered approach inspired by DDD principles. It does not implement full DDD (aggregates, bounded contexts, domain events). Calling it "DDD" would be misleading — it is a <strong>Layered Architecture with repository and service patterns</strong>.</p>
</blockquote>
<h4>Layer Structure</h4>
<pre><code>Acme.OrderSystem.API
Acme.OrderSystem.BusinessLogic
Acme.OrderSystem.Repository
Acme.OrderSystem.Models
Acme.OrderSystem.Common
</code></pre>
<h4>Dependency Flow</h4>
<p>Dependencies flow from outer to inner layers only:</p>
<pre><code>API → BusinessLogic → Repository → Models
           ↓
         Common (accessible from all layers)
</code></pre>
<h4>Layer Responsibilities</h4>
<p><strong>API Layer</strong></p>
<ul>
<li>Controllers, routing, versioning</li>
<li>HTTP request/response handling</li>
<li>Model binding and input validation attributes</li>
<li>Authentication and authorisation attributes</li>
</ul>
<p><strong>BusinessLogic Layer</strong></p>
<ul>
<li>Business rules and domain logic</li>
<li>Service implementations (<code>IOrderService</code>, <code>ICustomerService</code>)</li>
<li>Domain validations and workflow orchestration</li>
<li>Transaction coordination</li>
</ul>
<p><strong>Repository Layer</strong></p>
<ul>
<li>Data access implementations</li>
<li>EF Core <code>DbContext</code></li>
<li>Repository pattern implementations</li>
<li>Extension methods for <code>IQueryable&lt;T&gt;</code></li>
<li>Data persistence logic</li>
</ul>
<p><strong>Models Layer</strong></p>
<ul>
<li>Value objects, DTOs</li>
<li>Request / Response models</li>
</ul>
<p><strong>Common Layer</strong></p>
<ul>
<li>Extension methods and utilities</li>
<li>Shared constants and helpers</li>
<li>Common interfaces</li>
<li>Cross-cutting concerns</li>
</ul>
<pre><code class="language-csharp">// ✓ API depends on BusinessLogic interface
namespace Acme.OrderSystem.API.Controllers;

public class OrdersController(IOrderService orderService) : ControllerBase { }

// ✓ BusinessLogic depends on Repository interface, not implementation
namespace Acme.OrderSystem.BusinessLogic.Services;

public class OrderService(
    IOrderRepository orderRepository,
    IUnitOfWork unitOfWork) : IOrderService { }
</code></pre>
<hr>
<h3>2. Repository Pattern with IQueryable</h3>
<h4>Requirement</h4>
<p>Repositories expose <code>IQueryable&lt;T&gt;</code> via a <code>Get()</code> method. Extension methods in the Repository layer provide reusable, composable query fragments.</p>
<blockquote>
<p><strong>Known architectural tradeoff:</strong> Exposing <code>IQueryable&lt;T&gt;</code> from a repository into the service layer means the service layer can construct arbitrary database queries. This leaks data-access concerns upward and makes it harder to swap the data access technology (e.g., EF Core to Dapper). Teams should weigh this against the significant productivity gains from composable queries. If a full abstraction boundary is required, consider a specification pattern instead.</p>
</blockquote>
<h4>Implementation Checklist</h4>
<ul>
<li>[ ] Repository interface exposes <code>IQueryable&lt;T&gt; Get()</code></li>
<li>[ ] Extension methods created per entity in a <code>Extensions/</code> folder</li>
<li>[ ] Extension methods are composable and chainable</li>
<li>[ ] Extension methods guard against null <code>query</code> arguments</li>
<li>[ ] Optional-filter extension methods return the unmodified query when input is null/empty — <strong>document this behaviour explicitly</strong></li>
<li>[ ] <code>AsNoTracking()</code> applied for all read-only queries</li>
</ul>
<h4>Repository Interface</h4>
<pre><code class="language-csharp">public interface IRepository&lt;T&gt; where T : class
{
    IQueryable&lt;T&gt; Get();
    Task&lt;T?&gt; GetByIdAsync(int id);
    Task AddAsync(T entity);
    Task AddRangeAsync(IEnumerable&lt;T&gt; entities);
    void Update(T entity);
    void Remove(T entity);
    void RemoveRange(IEnumerable&lt;T&gt; entities);
}

public interface IOrderRepository : IRepository&lt;OrderEntity&gt;
{
    Task&lt;OrderEntity?&gt; GetOrderWithDetailsAsync(int orderId);
    Task&lt;(IEnumerable&lt;OrderEntity&gt;, int)&gt; GetPagedOrdersAsync(int page, int pageSize);
}
</code></pre>
<h4>Repository Implementation</h4>
<pre><code class="language-csharp">public class Repository&lt;T&gt;(ApplicationDbContext context) : IRepository&lt;T&gt;
    where T : class
{
    protected readonly DbSet&lt;T&gt; _dbSet = context.Set&lt;T&gt;();

    public virtual IQueryable&lt;T&gt; Get() =&gt; _dbSet.AsQueryable();

    public virtual async Task&lt;T?&gt; GetByIdAsync(int id) =&gt; await _dbSet.FindAsync(id);
    public virtual async Task AddAsync(T entity) =&gt; await _dbSet.AddAsync(entity);
    public virtual async Task AddRangeAsync(IEnumerable&lt;T&gt; entities) =&gt; await _dbSet.AddRangeAsync(entities);
    public virtual void Update(T entity) =&gt; _dbSet.Update(entity);
    public virtual void Remove(T entity) =&gt; _dbSet.Remove(entity);
    public virtual void RemoveRange(IEnumerable&lt;T&gt; entities) =&gt; _dbSet.RemoveRange(entities);
}

public class OrderRepository(ApplicationDbContext context)
    : Repository&lt;OrderEntity&gt;(context), IOrderRepository
{
    public async Task&lt;OrderEntity?&gt; GetOrderWithDetailsAsync(int orderId)
    {
        return await _dbSet
            .Include(o =&gt; o.Customer)
            .Include(o =&gt; o.OrderItems)
                .ThenInclude(oi =&gt; oi.Product)
            .FirstOrDefaultAsync(o =&gt; o.Id == orderId);
    }

    public async Task&lt;(IEnumerable&lt;OrderEntity&gt;, int)&gt; GetPagedOrdersAsync(int page, int pageSize)
    {
        var query = Get().AsNoTracking();
        var totalCount = await query.CountAsync();

        var orders = await query
            .OrderByDescending(o =&gt; o.OrderDate)
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .ToListAsync();

        return (orders, totalCount);
    }
}

// Repositories that rely entirely on extension methods need no additional methods
public class ClientRepository(ApplicationDbContext context)
    : Repository&lt;Client&gt;(context), IClientRepository
{
    // No additional methods required here — all queries are composed from
    // extension methods in ClientExtensions and executed in the service layer.
}
</code></pre>
<h4>Extension Methods</h4>
<pre><code class="language-csharp">// File: Acme.OrderSystem.Repository/Extensions/ClientExtensions.cs
namespace Acme.OrderSystem.Repository.Extensions;

public static class ClientExtensions
{
    public static IQueryable&lt;Client&gt; WithId(this IQueryable&lt;Client&gt; query, int id)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Where(x =&gt; x.Id == id);
    }

    /// &lt;summary&gt;
    /// Filters by email. If &lt;paramref name="email"/&gt; is null or whitespace,
    /// returns the query unmodified — useful for optional API filters.
    /// &lt;/summary&gt;
    public static IQueryable&lt;Client&gt; WithEmail(this IQueryable&lt;Client&gt; query, string? email)
    {
        ArgumentNullException.ThrowIfNull(query);

        return string.IsNullOrWhiteSpace(email)
            ? query
            : query.Where(x =&gt; x.Email == email);
    }

    public static IQueryable&lt;Client&gt; WithActiveStatus(this IQueryable&lt;Client&gt; query)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Where(x =&gt; x.IsActive);
    }

    public static IQueryable&lt;Client&gt; CreatedInYear(this IQueryable&lt;Client&gt; query, int year)
    {
        ArgumentNullException.ThrowIfNull(query);
        var start = new DateTime(year, 1, 1);
        var end = new DateTime(year, 12, 31, 23, 59, 59);
        return query.Where(x =&gt; x.CreatedDate &gt;= start &amp;&amp; x.CreatedDate &lt;= end);
    }

    /// &lt;summary&gt;
    /// Filters by name substring. Returns query unmodified if searchTerm is null or whitespace.
    /// &lt;/summary&gt;
    public static IQueryable&lt;Client&gt; WithNameContaining(this IQueryable&lt;Client&gt; query, string? searchTerm)
    {
        ArgumentNullException.ThrowIfNull(query);

        return string.IsNullOrWhiteSpace(searchTerm)
            ? query
            : query.Where(x =&gt; x.Name.Contains(searchTerm));
    }

    public static IQueryable&lt;Client&gt; OrderByName(this IQueryable&lt;Client&gt; query)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.OrderBy(x =&gt; x.Name);
    }

    public static IQueryable&lt;Client&gt; OrderByCreatedDate(
        this IQueryable&lt;Client&gt; query,
        bool descending = false)
    {
        ArgumentNullException.ThrowIfNull(query);
        return descending
            ? query.OrderByDescending(x =&gt; x.CreatedDate)
            : query.OrderBy(x =&gt; x.CreatedDate);
    }

    public static IQueryable&lt;Client&gt; IncludeOrders(this IQueryable&lt;Client&gt; query)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Include(x =&gt; x.Orders);
    }

    public static IQueryable&lt;Client&gt; IncludeFullDetails(this IQueryable&lt;Client&gt; query)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query
            .Include(x =&gt; x.Orders)
                .ThenInclude(o =&gt; o.OrderItems)
            .Include(x =&gt; x.Address);
    }
}

// File: Acme.OrderSystem.Repository/Extensions/OrderExtensions.cs
public static class OrderExtensions
{
    public static IQueryable&lt;OrderEntity&gt; WithId(this IQueryable&lt;OrderEntity&gt; query, int id)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Where(x =&gt; x.Id == id);
    }

    /// &lt;summary&gt;
    /// Filters by order number. Returns query unmodified if orderNumber is null or whitespace.
    /// &lt;/summary&gt;
    public static IQueryable&lt;OrderEntity&gt; WithOrderNumber(
        this IQueryable&lt;OrderEntity&gt; query, string? orderNumber)
    {
        ArgumentNullException.ThrowIfNull(query);
        return string.IsNullOrWhiteSpace(orderNumber)
            ? query
            : query.Where(x =&gt; x.OrderNumber == orderNumber);
    }

    public static IQueryable&lt;OrderEntity&gt; WithCustomerId(this IQueryable&lt;OrderEntity&gt; query, int customerId)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Where(x =&gt; x.CustomerId == customerId);
    }

    public static IQueryable&lt;OrderEntity&gt; WithStatus(this IQueryable&lt;OrderEntity&gt; query, OrderStatus status)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Where(x =&gt; x.Status == status);
    }

    public static IQueryable&lt;OrderEntity&gt; CreatedBetween(
        this IQueryable&lt;OrderEntity&gt; query,
        DateTime startDate,
        DateTime endDate)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Where(x =&gt; x.OrderDate &gt;= startDate &amp;&amp; x.OrderDate &lt;= endDate);
    }

    public static IQueryable&lt;OrderEntity&gt; CreatedInYear(this IQueryable&lt;OrderEntity&gt; query, int year)
    {
        ArgumentNullException.ThrowIfNull(query);
        var start = new DateTime(year, 1, 1);
        var end = new DateTime(year, 12, 31, 23, 59, 59);
        return query.CreatedBetween(start, end);
    }

    public static IQueryable&lt;OrderEntity&gt; WithMinimumTotal(this IQueryable&lt;OrderEntity&gt; query, decimal min)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Where(x =&gt; x.Total &gt;= min);
    }

    public static IQueryable&lt;OrderEntity&gt; IncludeCustomer(this IQueryable&lt;OrderEntity&gt; query)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Include(x =&gt; x.Customer);
    }

    public static IQueryable&lt;OrderEntity&gt; IncludeItems(this IQueryable&lt;OrderEntity&gt; query)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Include(x =&gt; x.OrderItems);
    }

    public static IQueryable&lt;OrderEntity&gt; IncludeFullDetails(this IQueryable&lt;OrderEntity&gt; query)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query
            .Include(x =&gt; x.Customer)
            .Include(x =&gt; x.OrderItems)
                .ThenInclude(oi =&gt; oi.Product);
    }

    public static IQueryable&lt;OrderEntity&gt; OrderByDateDescending(this IQueryable&lt;OrderEntity&gt; query)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.OrderByDescending(x =&gt; x.OrderDate);
    }
}
</code></pre>
<h4>Service Layer Usage</h4>
<pre><code class="language-csharp">public class ClientService(
    IClientRepository clientRepository,
    IMapper mapper,
    ILogger&lt;ClientService&gt; logger) : IClientService
{
    public async Task&lt;ClientResponse?&gt; GetClientByIdAsync(int id)
    {
        var client = await clientRepository.Get().AsNoTracking().WithId(id).FirstOrDefaultAsync();
        return client is null ? null : mapper.Map&lt;ClientResponse&gt;(client);
    }

    public async Task&lt;List&lt;ClientResponse&gt;&gt; GetActiveClientsCreatedInYearAsync(int year)
    {
        var clients = await clientRepository
            .Get()
            .AsNoTracking()
            .WithActiveStatus()
            .CreatedInYear(year)
            .OrderByName()
            .ToListAsync();

        return mapper.Map&lt;List&lt;ClientResponse&gt;&gt;(clients);
    }

    public async Task&lt;ClientDetailResponse?&gt; GetClientWithOrdersAsync(int id)
    {
        var client = await clientRepository
            .Get()
            .AsNoTracking()
            .WithId(id)
            .IncludeFullDetails()
            .FirstOrDefaultAsync();

        if (client is null)
        {
            logger.LogWarning("Client not found: {ClientId}", id);
            return null;
        }

        return mapper.Map&lt;ClientDetailResponse&gt;(client);
    }

    public async Task&lt;(List&lt;ClientResponse&gt;, int)&gt; GetClientsPaginatedAsync(int page, int pageSize)
    {
        var query = clientRepository
            .Get()
            .AsNoTracking()
            .WithActiveStatus()
            .OrderByCreatedDate(descending: true);

        var totalCount = await query.CountAsync();

        var clients = await query
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .ToListAsync();

        return (mapper.Map&lt;List&lt;ClientResponse&gt;&gt;(clients), totalCount);
    }

    // Search with optional filter — query is built up conditionally
    public async Task&lt;List&lt;ClientResponse&gt;&gt; SearchClientsAsync(string? searchTerm)
    {
        var query = clientRepository.Get().AsNoTracking();

        if (!string.IsNullOrWhiteSpace(searchTerm))
        {
            query = query.WithNameContaining(searchTerm);
        }

        var clients = await query
            .WithActiveStatus()
            .OrderByName()
            .ToListAsync();

        return mapper.Map&lt;List&lt;ClientResponse&gt;&gt;(clients);
    }
}

// Order service — demonstrating cross-cutting extension method combinations
public class OrderService(
    IOrderRepository orderRepository,
    IMapper mapper) : IOrderService
{
    // Multiple filters chained — all translate to a single SQL query
    public async Task&lt;List&lt;OrderResponse&gt;&gt; GetOrdersByCustomerInYearAsync(
        int customerId,
        int year)
    {
        var orders = await orderRepository
            .Get()
            .AsNoTracking()
            .WithCustomerId(customerId)
            .CreatedInYear(year)
            .WithStatus(OrderStatus.Completed)
            .IncludeItems()
            .OrderByDateDescending()
            .ToListAsync();

        return mapper.Map&lt;List&lt;OrderResponse&gt;&gt;(orders);
    }

    // Single-filter lookup with full detail loading
    public async Task&lt;OrderResponse?&gt; GetOrderByNumberAsync(string orderNumber)
    {
        var order = await orderRepository
            .Get()
            .AsNoTracking()
            .WithOrderNumber(orderNumber)
            .IncludeFullDetails()
            .FirstOrDefaultAsync();

        return order is null ? null : mapper.Map&lt;OrderResponse&gt;(order);
    }

    // Threshold filter combined with status and eager loading
    public async Task&lt;List&lt;OrderResponse&gt;&gt; GetHighValueOrdersAsync(decimal minimumTotal)
    {
        var orders = await orderRepository
            .Get()
            .AsNoTracking()
            .WithMinimumTotal(minimumTotal)
            .WithStatus(OrderStatus.Pending)
            .IncludeCustomer()
            .OrderByDateDescending()
            .ToListAsync();

        return mapper.Map&lt;List&lt;OrderResponse&gt;&gt;(orders);
    }
}
</code></pre>
<h4>Benefits of IQueryable with Extension Methods</h4>
<ul>
<li><strong>Composability:</strong> Methods chain together naturally</li>
<li><strong>Reusability:</strong> Common query logic is centralised</li>
<li><strong>Testability:</strong> Extension methods are easy to unit test in isolation</li>
<li><strong>Readability:</strong> Queries read like natural language</li>
<li><strong>Performance:</strong> Queries execute on the database, not in memory</li>
<li><strong>Maintainability:</strong> Changes to query logic are made in one place</li>
<li><strong>Type Safety:</strong> Compile-time query validation</li>
</ul>
<hr>
<h3>3. Unit of Work Pattern</h3>
<pre><code class="language-csharp">public interface IUnitOfWork : IDisposable
{
    IOrderRepository Orders { get; }
    ICustomerRepository Customers { get; }
    IProductRepository Products { get; }

    Task&lt;int&gt; SaveChangesAsync();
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

    public async Task&lt;int&gt; SaveChangesAsync() =&gt; await context.SaveChangesAsync();

    public async Task BeginTransactionAsync()
    {
        _transaction = await context.Database.BeginTransactionAsync();
    }

    public async Task CommitTransactionAsync()
    {
        if (_transaction is null)
            throw new InvalidOperationException("Transaction not started");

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
        if (_transaction is not null)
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

// Usage in Service — multi-repository transaction coordinated through UoW
public class OrderService(IUnitOfWork unitOfWork, IMapper mapper) : IOrderService
{
    public async Task&lt;OrderResponse&gt; CreateOrderAsync(CreateOrderRequest request)
    {
        try
        {
            await unitOfWork.BeginTransactionAsync();

            // Read before the transaction write — use GetByIdAsync (point lookup, no tracking needed)
            var customer = await unitOfWork.Customers.GetByIdAsync(request.CustomerId);
            if (customer is null)
                throw new CustomerNotFoundException(request.CustomerId);

            var order = mapper.Map&lt;OrderEntity&gt;(request);
            await unitOfWork.Orders.AddAsync(order);

            // Update inventory for each line item within the same transaction
            foreach (var item in request.Items)
            {
                await unitOfWork.Products.UpdateStockAsync(item.ProductId, -item.Quantity);
            }

            await unitOfWork.CommitTransactionAsync();

            return mapper.Map&lt;OrderResponse&gt;(order);
        }
        catch
        {
            await unitOfWork.RollbackTransactionAsync();
            throw;
        }
    }
}
</code></pre>
<hr>
<h2>Layer-Specific Guidelines</h2>
<h3>1. API Layer</h3>
<pre><code class="language-csharp">[ApiController]
[Route("api/[controller]")]
[Produces("application/json")]
public class OrdersController(
    IOrderService orderService,
    ILogger&lt;OrdersController&gt; logger) : ControllerBase
{
    /// &lt;summary&gt;Gets an order by ID.&lt;/summary&gt;
    /// &lt;response code="200"&gt;Returns the order&lt;/response&gt;
    /// &lt;response code="404"&gt;Order not found&lt;/response&gt;
    [HttpGet("{id}")]
    [ProducesResponseType(typeof(ApiResponse&lt;OrderResponse&gt;), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ApiResponse&lt;object&gt;), StatusCodes.Status404NotFound)]
    public async Task&lt;ActionResult&lt;ApiResponse&lt;OrderResponse&gt;&gt;&gt; GetOrder(int id)
    {
        logger.LogInformation("Getting order with ID: {OrderId}", id);
        var order = await orderService.GetOrderByIdAsync(id);
        var response = ApiResponse&lt;OrderResponse&gt;.SuccessResponse(order, "Order retrieved successfully");
        response.CorrelationId = HttpContext.TraceIdentifier;
        return Ok(response);
    }

    /// &lt;summary&gt;Gets all orders with optional pagination.&lt;/summary&gt;
    /// &lt;param name="page"&gt;Page number (1-based)&lt;/param&gt;
    /// &lt;param name="pageSize"&gt;Number of items per page&lt;/param&gt;
    /// &lt;response code="200"&gt;Returns a paginated list of orders&lt;/response&gt;
    [HttpGet]
    [ProducesResponseType(typeof(ApiResponse&lt;List&lt;OrderResponse&gt;&gt;), StatusCodes.Status200OK)]
    public async Task&lt;ActionResult&lt;ApiResponse&lt;List&lt;OrderResponse&gt;&gt;&gt;&gt; GetOrders(
        [FromQuery] int page = 1,
        [FromQuery] int pageSize = 10)
    {
        var (orders, totalCount) = await orderService.GetOrdersAsync(page, pageSize);

        var response = ApiResponse&lt;List&lt;OrderResponse&gt;&gt;.SuccessResponse(orders, "Orders retrieved successfully");
        response.CorrelationId = HttpContext.TraceIdentifier;
        response.Pagination = new PaginationMetadata
        {
            CurrentPage = page,
            PageSize = pageSize,
            TotalCount = totalCount,
            TotalPages = (int)Math.Ceiling(totalCount / (double)pageSize)
        };

        return Ok(response);
    }

    /// &lt;summary&gt;Creates a new order.&lt;/summary&gt;
    /// &lt;param name="request"&gt;Order creation payload&lt;/param&gt;
    /// &lt;response code="201"&gt;Order created successfully&lt;/response&gt;
    /// &lt;response code="400"&gt;Validation error or bad request&lt;/response&gt;
    [HttpPost]
    [ProducesResponseType(typeof(ApiResponse&lt;OrderResponse&gt;), StatusCodes.Status201Created)]
    [ProducesResponseType(typeof(ApiResponse&lt;object&gt;), StatusCodes.Status400BadRequest)]
    public async Task&lt;ActionResult&lt;ApiResponse&lt;OrderResponse&gt;&gt;&gt; CreateOrder(
        [FromBody] CreateOrderRequest request)
    {
        logger.LogInformation("Creating order for customer: {CustomerId}", request.CustomerId);
        var order = await orderService.CreateOrderAsync(request);
        var response = ApiResponse&lt;OrderResponse&gt;.SuccessResponse(order, "Order created successfully");
        response.CorrelationId = HttpContext.TraceIdentifier;
        return CreatedAtAction(nameof(GetOrder), new { id = order.OrderId }, response);
    }
}
</code></pre>
<hr>
<h3>2. Business Logic Layer</h3>
<pre><code class="language-csharp">public interface IOrderService
{
    Task&lt;OrderResponse?&gt; GetOrderByIdAsync(int orderId);
    Task&lt;(List&lt;OrderResponse&gt;, int)&gt; GetOrdersAsync(int page, int pageSize);
    Task&lt;OrderResponse&gt; CreateOrderAsync(CreateOrderRequest request);
    Task&lt;OrderResponse&gt; UpdateOrderAsync(int orderId, UpdateOrderRequest request);
    Task DeleteOrderAsync(int orderId);
}

public class OrderService(
    IOrderRepository orderRepository,
    ICustomerRepository customerRepository,
    IMapper mapper,
    ILogger&lt;OrderService&gt; logger,
    IUnitOfWork unitOfWork) : IOrderService
{
    public async Task&lt;OrderResponse?&gt; GetOrderByIdAsync(int orderId)
    {
        var order = await orderRepository
            .Get()
            .AsNoTracking()
            .WithId(orderId)
            .IncludeFullDetails()
            .FirstOrDefaultAsync();

        if (order is null)
        {
            logger.LogWarning("Order not found: {OrderId}", orderId);
            return null;
        }

        return mapper.Map&lt;OrderResponse&gt;(order);
    }

    public async Task&lt;(List&lt;OrderResponse&gt;, int)&gt; GetOrdersAsync(int page, int pageSize)
    {
        var query = orderRepository.Get().AsNoTracking();
        var totalCount = await query.CountAsync();

        var orders = await query
            .OrderByDateDescending()
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .ToListAsync();

        return (mapper.Map&lt;List&lt;OrderResponse&gt;&gt;(orders), totalCount);
    }

    public async Task&lt;OrderResponse&gt; CreateOrderAsync(CreateOrderRequest request)
    {
        ArgumentNullException.ThrowIfNull(request);

        var customer = await customerRepository
            .Get()
            .AsNoTracking()
            .WithId(request.CustomerId)
            .FirstOrDefaultAsync()
            ?? throw new CustomerNotFoundException(request.CustomerId);

        try
        {
            await unitOfWork.BeginTransactionAsync();

            var order = mapper.Map&lt;OrderEntity&gt;(request);
            order.OrderDate = DateTime.UtcNow;
            order.OrderNumber = await GenerateOrderNumberAsync();

            await orderRepository.AddAsync(order);
            await unitOfWork.CommitTransactionAsync();

            logger.LogInformation("Order created: {OrderNumber}", order.OrderNumber);

            return mapper.Map&lt;OrderResponse&gt;(order);
        }
        catch
        {
            await unitOfWork.RollbackTransactionAsync();
            throw;
        }
    }

    private async Task&lt;string&gt; GenerateOrderNumberAsync()
    {
        var date = DateTime.UtcNow;
        var count = await orderRepository.Get().AsNoTracking().CreatedInYear(date.Year).CountAsync();
        return $"ORD-{date:yyyyMMdd}-{count + 1:D5}";
    }
}
</code></pre>
<hr>
<h3>3. Repository Layer — DbContext</h3>
<pre><code class="language-csharp">public class ApplicationDbContext(DbContextOptions&lt;ApplicationDbContext&gt; options)
    : DbContext(options)
{
    public DbSet&lt;OrderEntity&gt; Orders { get; set; } = null!;
    public DbSet&lt;CustomerEntity&gt; Customers { get; set; } = null!;
    public DbSet&lt;ProductEntity&gt; Products { get; set; } = null!;

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(ApplicationDbContext).Assembly);
        modelBuilder.Entity&lt;OrderEntity&gt;().HasQueryFilter(o =&gt; !o.IsDeleted);
    }

    public override async Task&lt;int&gt; SaveChangesAsync(CancellationToken cancellationToken = default)
    {
        var entries = ChangeTracker.Entries()
            .Where(e =&gt; e.Entity is BaseEntity &amp;&amp;
                (e.State == EntityState.Added || e.State == EntityState.Modified));

        foreach (var entry in entries)
        {
            var entity = (BaseEntity)entry.Entity;
            if (entry.State == EntityState.Added)
                entity.CreatedDate = DateTime.UtcNow;
            entity.ModifiedDate = DateTime.UtcNow;
        }

        return await base.SaveChangesAsync(cancellationToken);
    }
}

public class OrderConfiguration : IEntityTypeConfiguration&lt;OrderEntity&gt;
{
    public void Configure(EntityTypeBuilder&lt;OrderEntity&gt; builder)
    {
        builder.ToTable("Orders");
        builder.HasKey(o =&gt; o.Id);
        builder.Property(o =&gt; o.OrderNumber).IsRequired().HasMaxLength(50);
        builder.Property(o =&gt; o.Total).HasColumnType("decimal(18,2)");
        builder.HasIndex(o =&gt; o.OrderNumber).IsUnique();
        builder.HasOne(o =&gt; o.Customer)
            .WithMany(c =&gt; c.Orders)
            .HasForeignKey(o =&gt; o.CustomerId)
            .OnDelete(DeleteBehavior.Restrict);
    }
}
</code></pre>
<hr>
<h3>4. Models Layer</h3>
<pre><code class="language-csharp">// Request — immutable record with init-only setters
public record CreateOrderRequest
{
    [Required]
    public int CustomerId { get; init; }

    [Required]
    [MinLength(1)]
    public List&lt;CreateOrderItemRequest&gt; Items { get; init; } = new();

    [Required]
    [MaxLength(500)]
    public string ShippingAddress { get; init; } = string.Empty;
}

// Response — immutable record
public record OrderResponse
{
    public int OrderId { get; init; }
    public string OrderNumber { get; init; } = string.Empty;
    public DateTime OrderDate { get; init; }
    public decimal Total { get; init; }
    public OrderStatus Status { get; init; }
}

// Entity
public class OrderEntity : BaseEntity
{
    public int Id { get; set; }
    public string OrderNumber { get; set; } = string.Empty;
    public DateTime OrderDate { get; set; }
    public int CustomerId { get; set; }
    public decimal Total { get; set; }
    public OrderStatus Status { get; set; }

    public CustomerEntity Customer { get; set; } = null!;
    public ICollection&lt;OrderItemEntity&gt; OrderItems { get; set; } = new List&lt;OrderItemEntity&gt;();
}

public class BaseEntity
{
    public DateTime CreatedDate { get; set; }
    public DateTime? ModifiedDate { get; set; }
    public bool IsDeleted { get; set; }
}

public enum OrderStatus
{
    Pending = 0,
    Processing = 1,
    Shipped = 2,
    Delivered = 3,
    Cancelled = 4
}
</code></pre>
<hr>
<h2>Security Best Practices</h2>
<h3>1. Input Validation</h3>
<pre><code class="language-csharp">// Data annotations for simple rules — matches the Models layer definition
public record CreateOrderRequest
{
    [Required(ErrorMessage = "Customer ID is required")]
    [Range(1, int.MaxValue)]
    public int CustomerId { get; init; }

    [Required]
    [MinLength(1)]
    public List&lt;CreateOrderItemRequest&gt; Items { get; init; } = new();

    [Required]
    [MaxLength(500)]
    public string ShippingAddress { get; init; } = string.Empty;
}

// FluentValidation for complex rules
public class CreateOrderRequestValidator : AbstractValidator&lt;CreateOrderRequest&gt;
{
    public CreateOrderRequestValidator()
    {
        RuleFor(x =&gt; x.CustomerId).GreaterThan(0).WithMessage("Customer ID must be positive");
        RuleFor(x =&gt; x.Items)
            .NotEmpty()
            .Must(items =&gt; items.Count &lt;= 100)
            .WithMessage("Order cannot contain more than 100 items");
    }
}
</code></pre>
<hr>
<h3>2. SQL Injection Prevention</h3>
<p>Always use EF Core parameterised queries. When raw SQL is genuinely required, use parameterised overloads — never string interpolation.</p>
<pre><code class="language-csharp">// ✓ CORRECT — EF Core handles parameterisation automatically
public async Task&lt;Order?&gt; GetOrderAsync(int orderId)
{
    return await _context.Orders.FirstOrDefaultAsync(o =&gt; o.Id == orderId);
}

// ✓ CORRECT — Raw SQL with explicit parameters when unavoidable
public async Task&lt;List&lt;Order&gt;&gt; SearchOrdersAsync(string searchTerm)
{
    return await _context.Orders
        .FromSqlRaw("SELECT * FROM Orders WHERE OrderNumber LIKE {0}", $"%{searchTerm}%")
        .ToListAsync();
}

// ✗ WRONG — String interpolation in FromSqlRaw is a SQL injection vulnerability
public async Task&lt;List&lt;Order&gt;&gt; SearchOrdersAsync(string searchTerm)
{
    var sql = $"SELECT * FROM Orders WHERE OrderNumber LIKE '%{searchTerm}%'";
    return await _context.Orders.FromSqlRaw(sql).ToListAsync();
}
</code></pre>
<hr>
<h3>3. Authentication &amp; Authorisation</h3>
<blockquote>
<p>This section covers application-level patterns. Infrastructure-level concerns (TLS, network policies) are out of scope.</p>
</blockquote>
<pre><code class="language-csharp">// Protect endpoints with [Authorize]
[ApiController]
[Route("api/[controller]")]
[Produces("application/json")]
[Authorize] // Requires a valid JWT by default
public class OrdersController(IOrderService orderService) : ControllerBase
{
    [HttpGet("{id}")]
    [Authorize(Roles = "Admin,OrderManager")] // Role-based restriction
    public async Task&lt;ActionResult&lt;ApiResponse&lt;OrderResponse&gt;&gt;&gt; GetOrder(int id) { ... }

    [HttpPost]
    [Authorize(Policy = "CanCreateOrders")] // Policy-based restriction
    public async Task&lt;ActionResult&lt;ApiResponse&lt;OrderResponse&gt;&gt;&gt; CreateOrder(...) { ... }

    [HttpGet("public-summary")]
    [AllowAnonymous] // Explicitly permit unauthenticated access
    public async Task&lt;ActionResult&lt;ApiResponse&lt;object&gt;&gt;&gt; GetPublicSummary() { ... }
}

// JWT registration in Program.cs
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =&gt;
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
                Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Key"]!))
        };
    });

builder.Services.AddAuthorization(options =&gt;
{
    options.AddPolicy("CanCreateOrders",
        policy =&gt; policy.RequireClaim("permission", "orders:create"));
});
</code></pre>
<hr>
<h2>Performance Optimisation</h2>
<h3>1. Database Query Optimisation</h3>
<pre><code class="language-csharp">// ✓ Projection — only fetches required columns
public async Task&lt;List&lt;OrderSummaryDto&gt;&gt; GetOrderSummariesAsync()
{
    return await _orderRepository
        .Get()
        .AsNoTracking()
        .Select(o =&gt; new OrderSummaryDto
        {
            OrderId = o.Id,
            OrderNumber = o.OrderNumber,
            Total = o.Total
        })
        .ToListAsync();
}

// ✓ AsNoTracking for read-only queries — avoids change-tracking overhead
public async Task&lt;List&lt;ClientResponse&gt;&gt; GetActiveClientsAsync()
{
    var clients = await _clientRepository
        .Get()
        .AsNoTracking()
        .WithActiveStatus()
        .OrderByName()
        .ToListAsync();

    return _mapper.Map&lt;List&lt;ClientResponse&gt;&gt;(clients);
}
</code></pre>
<hr>
<h3>2. Caching</h3>
<pre><code class="language-csharp">public class ProductService(
    IProductRepository productRepository,
    IMemoryCache cache)
{
    public async Task&lt;Product?&gt; GetProductAsync(int productId)
    {
        var cacheKey = $"product_{productId}";

        if (!cache.TryGetValue(cacheKey, out Product? product))
        {
            product = await productRepository.Get().AsNoTracking().WithId(productId).FirstOrDefaultAsync();

            if (product is not null)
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
</code></pre>
<hr>
<h2>Testing Standards</h2>
<h3>1. Unit Testing</h3>
<blockquote>
<p><strong>Important — Async mocking:</strong> Mocking <code>IQueryable</code> with <code>List&lt;T&gt;.AsQueryable()</code> does <strong>not</strong> support EF Core's async extension methods (<code>FirstOrDefaultAsync</code>, <code>ToListAsync</code>, etc.). These will throw at runtime. Use one of the following approaches:</p>
<ul>
<li><strong><code>MockQueryable</code></strong> NuGet package (<code>MockQueryable.Moq</code>) — wraps an in-memory list as an async-compatible <code>IQueryable</code>.</li>
<li><strong>EF Core In-Memory provider</strong> (<code>Microsoft.EntityFrameworkCore.InMemory</code>) — a real <code>DbContext</code> backed by in-memory storage.</li>
<li><strong>Repository abstraction</strong> — mock the repository method directly rather than mocking <code>Get()</code> when async execution is involved.</li>
</ul>
</blockquote>
<pre><code class="language-csharp">public class OrderServiceTests
{
    private readonly Mock&lt;IOrderRepository&gt; _orderRepositoryMock = new();
    private readonly Mock&lt;IMapper&gt; _mapperMock = new();
    private readonly Mock&lt;ILogger&lt;OrderService&gt;&gt; _loggerMock = new();
    private readonly Mock&lt;IUnitOfWork&gt; _unitOfWorkMock = new();
    private readonly OrderService _orderService;

    public OrderServiceTests()
    {
        _orderService = new OrderService(
            _orderRepositoryMock.Object,
            Mock.Of&lt;ICustomerRepository&gt;(),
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

        // Use MockQueryable for async-compatible IQueryable
        var mockQueryable = new List&lt;OrderEntity&gt; { order }.AsQueryable().BuildMock();

        _orderRepositoryMock.Setup(r =&gt; r.Get()).Returns(mockQueryable);
        _mapperMock.Setup(m =&gt; m.Map&lt;OrderResponse&gt;(order)).Returns(orderResponse);

        // Act
        var result = await _orderService.GetOrderByIdAsync(orderId);

        // Assert
        Assert.NotNull(result);
        Assert.Equal(orderId, result.OrderId);
    }
}
</code></pre>
<hr>
<h2>Code Review Process</h2>
<h3>1. Pre-Review Checklist (Author)</h3>
<ul>
<li>[ ] Code compiles without errors or warnings</li>
<li>[ ] All tests pass locally</li>
<li>[ ] Naming conventions followed throughout</li>
<li>[ ] XML documentation added for all public methods</li>
<li>[ ] Commented-out code removed</li>
<li>[ ] Unit tests added or updated</li>
<li>[ ] Null checks added where appropriate</li>
<li>[ ] Primary constructors used where applicable (C# 12+)</li>
<li>[ ] Extension methods used for repository queries</li>
<li>[ ] No security vulnerabilities introduced</li>
<li>[ ] <code>CorrelationId</code> populated on all <code>ApiResponse</code> instances</li>
</ul>
<hr>
<h3>2. Review Checklist (Reviewer)</h3>
<h4>Functionality</h4>
<ul>
<li>[ ] Code works as intended</li>
<li>[ ] Null references properly handled</li>
<li>[ ] Extension methods used appropriately and documented where they return unmodified queries</li>
</ul>
<h4>Design &amp; Architecture</h4>
<ul>
<li>[ ] <code>IQueryable</code> pattern used correctly; tradeoffs understood</li>
<li>[ ] Extension methods are composable</li>
<li>[ ] Dependencies injected via primary constructors or traditional constructors with guards</li>
<li>[ ] Exception switch cases ordered specific-before-general</li>
</ul>
<h4>Code Quality</h4>
<ul>
<li>[ ] Methods are focused (50 lines is a review trigger, not a hard limit)</li>
<li>[ ] Naming is clear, consistent, and follows the convention table</li>
<li>[ ] Null safety features utilised; nullable reference types enabled</li>
</ul>
<h4>Performance</h4>
<ul>
<li>[ ] Async/await used correctly for I/O; no blocking calls</li>
<li>[ ] <code>AsNoTracking()</code> applied for read-only queries</li>
<li>[ ] <code>ProjectTo&lt;T&gt;</code> used for projections where applicable</li>
<li>[ ] No N+1 query patterns introduced</li>
</ul>
<h4>Security</h4>
<ul>
<li>[ ] No raw SQL string concatenation</li>
<li>[ ] Appropriate <code>[Authorize]</code> / <code>[AllowAnonymous]</code> attributes present</li>
<li>[ ] No secrets or connection strings in code</li>
</ul>
<hr>
<h2>Common Issues &amp; Solutions</h2>
<h3>1. N+1 Query Problem</h3>
<pre><code class="language-csharp">// ✗ WRONG — 1 query for orders + N queries for customers
public async Task&lt;List&lt;OrderDto&gt;&gt; GetOrdersAsync()
{
    var orders = await _context.Orders.ToListAsync();
    var dtos = new List&lt;OrderDto&gt;();

    foreach (var order in orders)
    {
        var customer = await _context.Customers.FirstOrDefaultAsync(c =&gt; c.Id == order.CustomerId);
        dtos.Add(new OrderDto { OrderNumber = order.OrderNumber, CustomerName = customer?.Name });
    }

    return dtos;
}

// ✓ CORRECT — Single query with eager loading via extension method
public async Task&lt;List&lt;OrderDto&gt;&gt; GetOrdersAsync()
{
    return await _orderRepository
        .Get()
        .AsNoTracking()
        .IncludeCustomer()
        .Select(o =&gt; new OrderDto
        {
            OrderNumber = o.OrderNumber,
            CustomerName = o.Customer.Name
        })
        .ToListAsync();
}
</code></pre>
<hr>
<h3>2. Improper Null Handling</h3>
<pre><code class="language-csharp">// ✗ WRONG — NullReferenceException waiting to happen
public string GetCustomerFullName(Order order)
{
    return order.Customer.FirstName + " " + order.Customer.LastName;
}

// ✓ CORRECT — Null-conditional with fallback
public string GetCustomerFullName(Order? order)
{
    if (order?.Customer is null)
        return "Unknown Customer";

    return $"{order.Customer.FirstName} {order.Customer.LastName}".Trim();
}

// ✓ CORRECT — Null-coalescing for single values
public string GetCustomerEmail(Order? order)
{
    return order?.Customer?.Email ?? "no-email@example.com";
}
</code></pre>
<hr>
<p><em>This is a living document. Submit proposed changes via a pull request to the <code>docs/</code> folder and request review from the Engineering Lead.</em></p></body></html><!--EndFragment-->
</body>
</html># Code Review Guide
### Best Practices & Coding Standards

| Field | Value |
|---|---|
| **Document Version** | 2.5 |
| **Created** | January 15, 2025 |
| **Last Reviewed** | January 29, 2026 |
| **Document Owner** | Engineering Lead |
| **Questions / Feedback** | Open a discussion thread in the team repo or ping `#dev-standards` in Slack |

> **How to use this document**
> - **New developers:** Read start-to-finish during onboarding week.
> - **During PR review:** Use the checklists in the [[Code Review Process](https://claude.ai/chat/4568eed3-0728-479b-a560-a0fcba80518c#code-review-process)](#code-review-process) section.
> - **Spot reference:** Use the Table of Contents to jump to a specific topic.
>
> These standards are enforced via `dotnet-format`, the `.editorconfig` in the repo root, and the Roslyn analyzer ruleset (`/.roslyn-analyzers.json`). CI will fail on violations flagged as errors.

---

## Changelog

| Version | Date | Summary of Changes |
|---|---|---|
| 2.5 | Jan 29, 2026 | Final consistency pass: fixed async CORRECT controller return type to `ApiResponse<T>`, added factory method and `CorrelationId`; fixed async repository `GetByIdAsync` return to `Task<Order?>`; fixed parameter-limits `CreateOrder` to return `OrderResponse`; fixed `GetClientByIdAsync` to return `ClientResponse?` via mapper; added missing `AsNoTracking()` to `GetClientByIdAsync`, `GenerateOrderNumberAsync`, N+1 CORRECT example, and `ProjectTo` example; unified `CreateOrderRequest` definition across Models and Security sections (removed conflicting `CustomerEmail` field); added `[Produces("application/json")]` to Auth section controller; fixed ToC "Optimization" → "Optimisation". |
| 2.4 | Jan 29, 2026 | Fixed all code-snippet discrepancies: replaced all `== null`/`!= null` with `is null`/`is not null` throughout; fixed `ValidationException` constructor calls to use `Dictionary<string, string[]>`; added missing `CorrelationId` to all CORRECT controller examples; replaced raw object initializer with factory method in exception-handling controller example; replaced `GetAllAsync()` with `Get().ToListAsync()`; changed service methods returning `OrderEntity` to return DTOs; added `AsNoTracking()` to all read-only queries; made null-check style consistent in `CreateOrderAsync`; added missing XML docs and `[ProducesResponseType]` on `GetOrders` and `CreateOrder`; added `[Produces("application/json")]` to primary-constructor controller; clarified `protected` field naming convention. |
| 2.3 | Jan 29, 2026 | Restored all content dropped in v2.2: `is not null` pattern-matching example, nullable type annotations class, `SearchClientsAsync` optional-filter example, `OrderService` IQueryable usage (`GetOrdersByCustomerInYearAsync`, `GetOrderByNumberAsync`, `GetHighValueOrdersAsync`), `ClientRepository` empty-body note, and UnitOfWork usage-in-service example. |
| 2.2 | Jan 29, 2026 | Added enforcement tooling note, changelog, ConfigureAwait explanation, socket exhaustion note, async mock guidance, IQueryable tradeoff disclosure, auth section, switch-case ordering fix in middleware, CorrelationId guidance, PascalCase constants, s_/t_ field prefixes, DDD → Layered Architecture rename, optional-filter XML docs, SQL injection parameterised example, and consistency fixes throughout. |
| 2.1 | Sep 10, 2025 | Added primary constructors (C# 12+), IQueryable repository pattern with extension methods, Unit of Work pattern. |
| 2.0 | Mar 3, 2025 | Full rewrite. Added AutoMapper section, standardised API response pattern, added FluentValidation examples. |
| 1.0 | Jul 1, 2024 | Initial document. |

---

## Table of Contents

1. [[Code Review Principles](https://claude.ai/chat/4568eed3-0728-479b-a560-a0fcba80518c#code-review-principles)](#code-review-principles)
2. [[Coding Standards](https://claude.ai/chat/4568eed3-0728-479b-a560-a0fcba80518c#coding-standards)](#coding-standards)
3. [[Architecture & Design Patterns](https://claude.ai/chat/4568eed3-0728-479b-a560-a0fcba80518c#architecture--design-patterns)](#architecture--design-patterns)
4. [[Layer-Specific Guidelines](https://claude.ai/chat/4568eed3-0728-479b-a560-a0fcba80518c#layer-specific-guidelines)](#layer-specific-guidelines)
5. [[Security Best Practices](https://claude.ai/chat/4568eed3-0728-479b-a560-a0fcba80518c#security-best-practices)](#security-best-practices)
6. [[Performance Optimisation](https://claude.ai/chat/4568eed3-0728-479b-a560-a0fcba80518c#performance-optimisation)](#performance-optimisation)
7. [[Testing Standards](https://claude.ai/chat/4568eed3-0728-479b-a560-a0fcba80518c#testing-standards)](#testing-standards)
8. [[Code Review Process](https://claude.ai/chat/4568eed3-0728-479b-a560-a0fcba80518c#code-review-process)](#code-review-process)
9. [[Common Issues & Solutions](https://claude.ai/chat/4568eed3-0728-479b-a560-a0fcba80518c#common-issues--solutions)](#common-issues--solutions)

---

## Executive Summary

This guide defines coding standards, architectural patterns, and review practices for the `Acme.OrderSystem` solution.

> **Note on namespace placeholders:** All namespaces use `Acme.OrderSystem` as a representative name. Replace with your actual company and product namespace throughout.

### Key Objectives

- Ensure code quality and maintainability
- Enforce consistent coding standards across the team
- Identify potential bugs and security vulnerabilities early
- Improve application performance and scalability
- Facilitate knowledge sharing among developers

### Key Focus Areas

**Runtime correctness**
- Asynchronous programming patterns
- Resource disposal and memory management
- Null safety and object reference checks

**Design quality**
- Exception handling and error management
- API response patterns and standardisation
- Code complexity and method structure
- Object mapping and AutoMapper implementation

**Developer experience**
- Naming conventions and code style
- Primary constructors (C# 12+)
- IQueryable repository pattern with extension methods

**Cross-cutting**
- Security and vulnerability prevention
- Performance optimisation techniques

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
- **Ask Questions:** Seek to understand before criticising
- **Be Specific:** Point to exact lines and provide clear suggestions
- **Prioritise Issues:** Distinguish between blocking issues and suggestions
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

All I/O-bound operations (database queries, API calls, file operations) must use async/await to improve scalability and responsiveness.

#### Implementation Checklist

- [ ] All controller actions return `Task<IActionResult>` or `Task<ActionResult<T>>`
- [ ] Service methods performing I/O are async and return `Task` or `Task<T>`
- [ ] Repository methods use async EF Core methods (`ToListAsync`, `FirstOrDefaultAsync`, etc.)
- [ ] Avoid `async void` except for event handlers
- [ ] Use `ConfigureAwait(false)` in library/utility code (see note below)
- [ ] Never use `.Result` or `.Wait()` — always `await`
- [ ] Don't mix sync and async code unnecessarily
- [ ] Don't wrap CPU-bound work in `Task.Run` inside ASP.NET Core controllers (see note below)

> **ConfigureAwait(false) — why it matters**
> In classic ASP.NET, awaiting a task captures the current `SynchronizationContext` and resumes on the same thread. In ASP.NET Core there is no `SynchronizationContext`, so deadlocks are less likely, but `ConfigureAwait(false)` should still be used in **library and utility code** to signal intent and remain framework-agnostic. In application-level code (controllers, services) it's optional but not harmful.

> **Task.Run in ASP.NET Core**
> Wrapping CPU-bound work in `Task.Run` inside a controller or service does **not** improve scalability — it simply moves the work to a different thread pool thread, consuming the same pool that handles HTTP requests. Use `Task.Run` only when calling synchronous library code that you cannot change, and document why.

#### Correct Implementation Examples

```csharp
// ✓ CORRECT — Async controller action
[HttpGet("{id}")]
public async Task<ActionResult<ApiResponse<OrderResponse>>> GetOrder(int id)
{
    var order = await _orderService.GetOrderByIdAsync(id);

    if (order is null)
    {
        var notFound = ApiResponse<object>.ErrorResponse($"Order with ID {id} not found");
        notFound.CorrelationId = HttpContext.TraceIdentifier;
        return NotFound(notFound);
    }

    var response = ApiResponse<OrderResponse>.SuccessResponse(order, "Order retrieved successfully");
    response.CorrelationId = HttpContext.TraceIdentifier;
    return Ok(response);
}

// ✓ CORRECT — Async service method
public async Task<OrderResponse> GetOrderByIdAsync(int orderId)
{
    var order = await _orderRepository.GetByIdAsync(orderId);

    if (order is null)
    {
        throw new OrderNotFoundException(orderId);
    }

    return _mapper.Map<OrderResponse>(order);
}

// ✓ CORRECT — Async repository method
public async Task<Order?> GetByIdAsync(int id)
{
    return await _context.Orders
        .Include(o => o.OrderItems)
        .ThenInclude(oi => oi.Product)
        .FirstOrDefaultAsync(o => o.Id == id);
}

// ✓ CORRECT — ConfigureAwait in library/utility code
public async Task<string> GetConfigurationValueAsync(string key)
{
    // ConfigureAwait(false) signals this code doesn't need to resume
    // on the original synchronization context — safe for library use.
    var value = await _configService
        .GetValueAsync(key)
        .ConfigureAwait(false);

    return value;
}
```

#### Common Mistakes to Avoid

```csharp
// ✗ WRONG — .Result blocks the thread and can cause deadlocks
public OrderResponse GetOrder(int id)
{
    var order = _orderService.GetOrderByIdAsync(id).Result;
    return order;
}

// ✗ WRONG — async void swallows exceptions and crashes the process
public async void ProcessOrder(int orderId)
{
    await _orderService.ProcessAsync(orderId);
}

// ✗ WRONG — Task.FromResult wrapping a synchronous EF call
// Note: Task.FromResult itself is not wrong — the problem here is calling
// the synchronous FirstOrDefault instead of the async FirstOrDefaultAsync.
public async Task<Order> GetOrder(int id)
{
    var order = _context.Orders.FirstOrDefault(o => o.Id == id);
    return await Task.FromResult(order); // Should use FirstOrDefaultAsync instead
}

// ✓ CORRECT — fully async
public async Task<Order> GetOrder(int id)
{
    return await _context.Orders.FirstOrDefaultAsync(o => o.Id == id);
}
```

#### When to Use Async/Await

**Use async for:**
- Database operations (Entity Framework queries)
- HTTP calls (HttpClient requests)
- File I/O operations
- External service calls

**Do not use async for:**
- Simple property getters/setters
- Pure calculations without I/O
- Methods that only call synchronous code
- Constructor methods (constructors cannot be async)

---

### 2. Null Safety and Object Reference Checks

#### Requirement

All object references must be checked for null to prevent `NullReferenceException`. Use modern C# null safety features.

#### Implementation Checklist

- [ ] Enable nullable reference types in project file
- [ ] Check method parameters for null
- [ ] Use null-coalescing operators (`??`, `??=`)
- [ ] Use null-conditional operators (`?.`, `?[]`)
- [ ] Use pattern matching for null checks
- [ ] Return empty collections instead of null
- [ ] Use `ArgumentNullException.ThrowIfNull` (C# 11+)
- [ ] Annotate nullable types explicitly

#### Enable Nullable Reference Types

```xml
<!-- In .csproj -->
<PropertyGroup>
  <Nullable>enable</Nullable>
  <!-- On existing codebases, target only nullable warnings to avoid breaking the build: -->
  <!-- <WarningsAsErrors>Nullable</WarningsAsErrors> -->
  <!-- On greenfield projects, promote all warnings to errors: -->
  <!-- <TreatWarningsAsErrors>true</TreatWarningsAsErrors> -->
</PropertyGroup>
```

> **Adopting on an existing codebase:** Enabling `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>` on a large existing project will break the build immediately. Use `<WarningsAsErrors>Nullable</WarningsAsErrors>` to target only nullable warnings, and resolve them incrementally file by file.

#### Null Check Patterns

```csharp
// ✓ CORRECT — ArgumentNullException.ThrowIfNull (C# 11+)
public OrderService(IOrderRepository orderRepository, IMapper mapper)
{
    ArgumentNullException.ThrowIfNull(orderRepository);
    ArgumentNullException.ThrowIfNull(mapper);

    _orderRepository = orderRepository;
    _mapper = mapper;
}

// ✓ CORRECT — Null-conditional operator
public string? GetCustomerEmail(Order? order)
{
    return order?.Customer?.Email;
}

// ✓ CORRECT — Null-coalescing operator
public string GetCustomerName(Order? order)
{
    return order?.Customer?.Name ?? "Unknown Customer";
}

// ✓ CORRECT — Null-coalescing assignment
public List<Order> GetOrders(Customer? customer)
{
    customer ??= GetDefaultCustomer();
    return customer.Orders ?? new List<Order>();
}

// ✓ CORRECT — Pattern matching
public decimal CalculateDiscount(Order? order)
{
    if (order is null)
    {
        return 0;
    }

    return order.Total * 0.1m;
}

// ✓ CORRECT — Pattern matching with not null
public void ProcessOrder(Order? order)
{
    if (order is not null && order.Status == OrderStatus.Pending)
    {
        // Safe to access — compiler knows order is not null here
    }
}

// ✓ CORRECT — Return empty collection, never null
public List<Order> GetOrdersByCustomer(int customerId)
{
    var customer = _customerRepository.GetById(customerId);
    return customer?.Orders ?? new List<Order>();
}

// ✓ CORRECT — Guard clause pattern
public void UpdateOrder(Order? order, decimal newTotal)
{
    if (order is null)
        throw new ArgumentNullException(nameof(order));

    if (newTotal <= 0)
        throw new ArgumentException("Total must be positive", nameof(newTotal));

    order.Total = newTotal;
}

// ✓ CORRECT — Nullable reference type annotations on return types and parameters
public class OrderService
{
    // Task<Order?> signals callers that null is a valid result (order not found)
    public async Task<Order?> GetOrderByIdAsync(int orderId)
    {
        return await _orderRepository.GetByIdAsync(orderId);
    }

    // string? marks searchTerm as optional; List<OrderResponse> (non-nullable) means never return null
    public async Task<List<OrderResponse>> GetOrdersAsync(string? searchTerm = null)
    {
        if (searchTerm is null)
        {
            var all = await _orderRepository.Get().AsNoTracking().ToListAsync();
            return _mapper.Map<List<OrderResponse>>(all);
        }

        var filtered = await _orderRepository.SearchAsync(searchTerm);
        return _mapper.Map<List<OrderResponse>>(filtered);
    }
}

// ✗ WRONG — No null checks; will throw NullReferenceException
public string GetCustomerFullName(Order order)
{
    return order.Customer.FirstName + " " + order.Customer.LastName;
}

// ✗ WRONG — Returning null from a collection method
public List<Order>? GetOrders(int customerId)
{
    var customer = _customerRepository.GetById(customerId);
    return customer?.Orders; // null if customer not found — callers must always check
}
```

#### Null-Forgiving Operator (Use Sparingly)

```csharp
// Use null-forgiving (!) only when you are certain the compiler's null analysis
// is wrong and the value cannot be null at runtime.
// Example: an EF navigation property loaded via Include() that the compiler
// cannot prove is non-null.
public void ProcessOrder(Order order)
{
    // Only safe here because we loaded Customer via .Include() before this call.
    var customerName = order.Customer!.Name;

    // Preferred: remove the ambiguity by checking explicitly.
    if (order.Customer is not null)
    {
        var name = order.Customer.Name;
    }
}
```

---

### 3. Primary Constructors (C# 12+)

> **Requires:** C# 12 / .NET 8 SDK or later.

#### Requirement

Use primary constructors for dependency injection in services and controllers to reduce boilerplate.

#### Implementation Checklist

- [ ] Use primary constructors in services, controllers, and repositories
- [ ] Capture primary constructor parameters in private fields only when you need to apply `readonly` or additional initialisation
- [ ] Add validation logic in a static factory or `init`-time check when needed
- [ ] Do not use primary constructors when the constructor body needs to throw conditionally — use a traditional constructor with a guard clause instead

#### Primary Constructor Examples

```csharp
// ✓ CORRECT — Primary constructor in a service
public class OrderService(
    IOrderRepository orderRepository,
    ICustomerRepository customerRepository,
    IMapper mapper,
    ILogger<OrderService> logger) : IOrderService
{
    public async Task<OrderResponse> GetOrderByIdAsync(int orderId)
    {
        var order = await orderRepository.GetByIdAsync(orderId);

        if (order is null)
        {
            logger.LogWarning("Order not found: {OrderId}", orderId);
            throw new OrderNotFoundException(orderId);
        }

        return mapper.Map<OrderResponse>(order);
    }

    public async Task<OrderResponse> CreateOrderAsync(CreateOrderRequest request)
    {
        var customer = await customerRepository.GetByIdAsync(request.CustomerId);
        if (customer is null)
            throw new CustomerNotFoundException(request.CustomerId);

        var order = mapper.Map<OrderEntity>(request);
        await orderRepository.AddAsync(order);

        logger.LogInformation("Order created: {OrderNumber}", order.OrderNumber);

        return mapper.Map<OrderResponse>(order);
    }
}

// ✓ CORRECT — Primary constructor in a controller
[ApiController]
[Route("api/[controller]")]
[Produces("application/json")]
public class OrdersController(
    IOrderService orderService,
    ILogger<OrdersController> logger) : ControllerBase
{
    [HttpGet("{id}")]
    public async Task<ActionResult<ApiResponse<OrderResponse>>> GetOrder(int id)
    {
        logger.LogInformation("Getting order with ID: {OrderId}", id);
        var order = await orderService.GetOrderByIdAsync(id);
        var response = ApiResponse<OrderResponse>.SuccessResponse(order, "Order retrieved successfully");
        response.CorrelationId = HttpContext.TraceIdentifier;
        return Ok(response);
    }
}

// ✓ CORRECT — Primary constructor with a computed field
public class CachedOrderService(
    IOrderRepository orderRepository,
    IMemoryCache cache,
    ILogger<CachedOrderService> logger) : IOrderService
{
    // Additional fields computed from injected dependencies are fine.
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

        if (order is not null)
        {
            cache.Set(cacheKey, order, _cacheExpiration);
        }

        return order;
    }
}

// Old-style constructor — still valid; use when you need complex guard logic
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
        ArgumentNullException.ThrowIfNull(orderRepository);
        ArgumentNullException.ThrowIfNull(mapper);
        ArgumentNullException.ThrowIfNull(logger);

        _orderRepository = orderRepository;
        _mapper = mapper;
        _logger = logger;
    }
}
```

---

### 4. Global Exception Handling

#### Requirement

Implement centralised exception handling via middleware. Controllers must not contain try-catch blocks for general exceptions.

#### Why Middleware Over Filters?
`IExceptionFilter` and `IActionFilter` only intercept exceptions within the MVC pipeline. Middleware catches exceptions from anywhere in the request pipeline — including other middleware — making it the correct place for global handling.

#### Implementation Checklist

- [ ] Custom exception types created for business logic errors
- [ ] Global exception middleware registered before all other middleware
- [ ] All exceptions logged with appropriate severity
- [ ] Consistent error response format returned
- [ ] Internal error details hidden in production
- [ ] Correlation IDs included for request tracking
- [ ] **Most-specific exception cases handled before more-general ones** (see note below)

> **Switch-case ordering matters:** `ValidationException` inherits from `BusinessException` in this guide. In a `switch` statement, C# matches the *first* compatible arm. Always put more-specific subtypes **before** their base types, otherwise they will never be reached.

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

// Specific exceptions — order: most specific first
public class ValidationException(Dictionary<string, string[]> errors)
    : BusinessException("One or more validation errors occurred.", "VALIDATION_ERROR", 400)
{
    public Dictionary<string, string[]> ValidationErrors { get; } = errors;
}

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

        // IMPORTANT: More-specific types (ValidationException) must appear BEFORE
        // their base types (BusinessException), otherwise they are never matched.
        switch (exception)
        {
            case ValidationException validationEx:
                response.StatusCode = 400;
                errorResponse.Message = validationEx.Message;
                errorResponse.Errors = validationEx.ValidationErrors
                    .SelectMany(e => e.Value)
                    .ToList();

                logger.LogWarning(
                    exception,
                    "Validation exception. CorrelationId: {CorrelationId}",
                    correlationId);
                break;

            case BusinessException businessEx:
                response.StatusCode = businessEx.HttpStatusCode;
                errorResponse.Message = businessEx.Message;
                errorResponse.Errors = new List<string> { businessEx.ErrorCode };

                logger.LogWarning(
                    exception,
                    "Business exception. CorrelationId: {CorrelationId}, ErrorCode: {ErrorCode}",
                    correlationId,
                    businessEx.ErrorCode);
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
                    // StackTrace can be null; coalesce to empty string.
                    errorResponse.Errors = new List<string>
                    {
                        exception.StackTrace ?? string.Empty
                    };
                }

                logger.LogError(
                    exception,
                    "Unhandled exception. CorrelationId: {CorrelationId}",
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

// Registration in Program.cs — register before all other middleware
app.UseMiddleware<ExceptionHandlingMiddleware>();
```

#### Controller Implementation (No Try-Catch Required)

```csharp
// ✓ CORRECT — Let middleware handle exceptions; controllers stay clean
[HttpPost]
public async Task<ActionResult<ApiResponse<OrderResponse>>> CreateOrder(
    CreateOrderRequest request)
{
    var order = await _orderService.CreateOrderAsync(request);
    var response = ApiResponse<OrderResponse>.SuccessResponse(order, "Order created successfully");
    response.CorrelationId = HttpContext.TraceIdentifier;
    return CreatedAtAction(nameof(GetOrder), new { id = order.OrderId }, response);
}

// ✗ WRONG — try-catch in controllers defeats global exception handling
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
        return StatusCode(500, ex.Message); // Bypasses middleware, loses correlation ID
    }
}
```

---

### 5. Standardised API Response Pattern

#### Requirement

All endpoints must return responses in a consistent format with success status, data, error messages, and metadata.

#### Implementation Checklist

- [ ] Generic `ApiResponse<T>` class created
- [ ] Include success flag, data, errors, timestamp, and correlation ID
- [ ] Use consistent HTTP status codes
- [ ] **Always populate `CorrelationId`** — either via factory methods or middleware enrichment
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

    /// <summary>
    /// Populated from HttpContext.TraceIdentifier.
    /// Always set this — either via the factory methods or in middleware.
    /// Leaving it null makes incident investigation significantly harder.
    /// </summary>
    public string? CorrelationId { get; set; }

    public PaginationMetadata? Pagination { get; set; }

    public ApiResponse()
    {
        Timestamp = DateTime.UtcNow;
    }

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

    /// <summary>
    /// Use for FluentValidation or ModelState failures.
    /// For simple single-message errors, prefer ErrorResponse().
    /// </summary>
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

    // Computed properties — serialised correctly by System.Text.Json.
    // If using a custom serialiser, verify computed properties are included.
    public bool HasPrevious => CurrentPage > 1;
    public bool HasNext => CurrentPage < TotalPages;
}
```

#### Usage in Controllers

```csharp
// ✓ Single item
[HttpGet("{id}")]
public async Task<ActionResult<ApiResponse<OrderResponse>>> GetOrder(int id)
{
    var order = await _orderService.GetOrderByIdAsync(id);
    var response = ApiResponse<OrderResponse>.SuccessResponse(order, "Order retrieved successfully");
    response.CorrelationId = HttpContext.TraceIdentifier;
    return Ok(response);
}

// ✓ Paginated list
[HttpGet]
public async Task<ActionResult<ApiResponse<List<OrderResponse>>>> GetOrders(
    [FromQuery] int page = 1,
    [FromQuery] int pageSize = 10)
{
    var (orders, totalCount) = await _orderService.GetOrdersAsync(page, pageSize);

    var response = ApiResponse<List<OrderResponse>>.SuccessResponse(orders, "Orders retrieved successfully");
    response.CorrelationId = HttpContext.TraceIdentifier;
    response.Pagination = new PaginationMetadata
    {
        CurrentPage = page,
        PageSize = pageSize,
        TotalCount = totalCount,
        TotalPages = (int)Math.Ceiling(totalCount / (double)pageSize)
    };

    return Ok(response);
}

// ✓ Create
[HttpPost]
public async Task<ActionResult<ApiResponse<OrderResponse>>> CreateOrder(
    [FromBody] CreateOrderRequest request)
{
    var order = await _orderService.CreateOrderAsync(request);
    var response = ApiResponse<OrderResponse>.SuccessResponse(order, "Order created successfully");
    response.CorrelationId = HttpContext.TraceIdentifier;
    return CreatedAtAction(nameof(GetOrder), new { id = order.OrderId }, response);
}

// ✓ Delete
[HttpDelete("{id}")]
public async Task<ActionResult<ApiResponse<object>>> DeleteOrder(int id)
{
    await _orderService.DeleteOrderAsync(id);
    var response = ApiResponse<object>.SuccessResponse(null, "Order deleted successfully");
    response.CorrelationId = HttpContext.TraceIdentifier;
    return Ok(response);
}
```

---

### 6. AutoMapper for Object Mapping

#### Requirement

Use AutoMapper for mapping between entities, DTOs, and domain models.

#### Implementation Checklist

- [ ] Create mapping profiles for each domain area
- [ ] Register AutoMapper in the DI container
- [ ] Use `IMapper` interface in services
- [ ] Configure custom mappings for complex scenarios
- [ ] **Use `ProjectTo<T>` for queryable projections** — it translates directly to SQL and avoids loading unnecessary columns
- [ ] Avoid AutoMapper for trivial one-liner mappings (e.g., a record constructor that's two lines) where AutoMapper adds overhead with no readability benefit
- [ ] Test all non-trivial mapping profiles with unit tests

#### Mapping Profile Examples

```csharp
public class OrderProfile : Profile
{
    public OrderProfile()
    {
        CreateMap<OrderEntity, OrderResponse>();
        CreateMap<CreateOrderRequest, OrderEntity>();

        CreateMap<OrderEntity, OrderDetailsResponse>()
            .ForMember(dest => dest.CustomerName,
                opt => opt.MapFrom(src => $"{src.Customer.FirstName} {src.Customer.LastName}"))
            .ForMember(dest => dest.TotalAmount,
                opt => opt.MapFrom(src => src.OrderItems.Sum(oi => oi.Quantity * oi.UnitPrice)))
            .ForMember(dest => dest.ItemCount,
                opt => opt.MapFrom(src => src.OrderItems.Count));

        CreateMap<OrderEntity, OrderSummaryResponse>()
            .ForMember(dest => dest.CustomerEmail,
                opt => opt.MapFrom(src => src.Customer.Email))
            .ForMember(dest => dest.ShippingCity,
                opt => opt.MapFrom(src => src.ShippingAddress.City));

        CreateMap<UpdateOrderRequest, OrderEntity>().ReverseMap();
        CreateMap<OrderItemEntity, OrderItemResponse>();
        CreateMap<CreateOrderItemRequest, OrderItemEntity>();
    }
}

public class OrderService(
    IOrderRepository orderRepository,
    IMapper mapper,
    IUnitOfWork unitOfWork) : IOrderService
{
    // ✓ Standard mapping
    public async Task<OrderResponse> GetOrderByIdAsync(int orderId)
    {
        var order = await orderRepository.GetByIdAsync(orderId)
            ?? throw new OrderNotFoundException(orderId);

        return mapper.Map<OrderResponse>(order);
    }

    // ✓ Collection mapping
    public async Task<List<OrderResponse>> GetOrdersAsync()
    {
        var orders = await orderRepository.Get().AsNoTracking().ToListAsync();
        return mapper.Map<List<OrderResponse>>(orders);
    }

    // ✓ ProjectTo — translates to SQL projection, only fetches required columns.
    //   Significantly more efficient than fetching full entities and mapping in memory.
    public async Task<List<OrderSummaryResponse>> GetOrderSummariesAsync()
    {
        return await orderRepository
            .Get()
            .AsNoTracking()
            .ProjectTo<OrderSummaryResponse>(mapper.ConfigurationProvider)
            .ToListAsync();
    }
}

// Registration
builder.Services.AddAutoMapper(typeof(Program).Assembly);
```

---

### 7. Proper Resource Disposal

#### Requirement

All disposable objects must be properly disposed to prevent memory leaks and resource exhaustion.

#### Implementation Checklist

- [ ] Use DI for `DbContext` and `HttpClient` — never instantiate them manually
- [ ] Use `using` statements for locally-scoped disposable resources
- [ ] Implement `IDisposable` / `IAsyncDisposable` for custom resource-holding classes
- [ ] Use `IHttpClientFactory` instead of `new HttpClient()`
- [ ] Never manually dispose DI-scoped services

> **Why not `new HttpClient()`?**
> Disposing an `HttpClient` instance does **not** immediately release the underlying TCP socket. The socket enters a `TIME_WAIT` state for up to ~240 seconds. Under load, creating and disposing `HttpClient` instances will exhaust available sockets (`SocketException: address already in use`). `IHttpClientFactory` manages a pool of `HttpMessageHandler` instances that are reused safely across requests.

#### Correct Patterns

```csharp
// ✓ CORRECT — using for locally-scoped file resources
public async Task<string> ReadFileAsync(string filePath)
{
    using var stream = new FileStream(filePath, FileMode.Open, FileAccess.Read);
    using var reader = new StreamReader(stream);
    return await reader.ReadToEndAsync();
}

// ✓ CORRECT — IHttpClientFactory (injected; handles socket pooling)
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

// ✓ CORRECT — DbContext injected via DI (scoped lifetime — disposed by container)
public class OrderRepository(ApplicationDbContext context) : IOrderRepository
{
    public async Task<Order?> GetByIdAsync(int id)
    {
        return await context.Orders.FindAsync(id);
    }
}

// ✓ CORRECT — IAsyncDisposable for async cleanup
public class AsyncResourceManager : IAsyncDisposable
{
    private readonly Stream _stream;
    private bool _disposed;

    public AsyncResourceManager(Stream stream) => _stream = stream;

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

// Usage
await using var manager = new AsyncResourceManager(someStream);

// ✗ WRONG — DbContext created manually, never disposed → MEMORY LEAK
public async Task<Order> GetOrderAsync(int id)
{
    var context = new ApplicationDbContext();
    return await context.Orders.FindAsync(id);
    // context is never disposed
}

// ✗ WRONG — new HttpClient() → socket exhaustion under load
public async Task<string> CallApiAsync()
{
    var client = new HttpClient();
    var result = await client.GetStringAsync("https://api.example.com");
    client.Dispose(); // Socket still in TIME_WAIT — does not help
    return result;
}
```

---

### 8. Method Length and Complexity

#### Requirement

Methods should generally not exceed 50 lines. Treat this as a **trigger for review**, not an absolute rule — a clear 60-line method is better than a 30-line method split into poorly-named helpers. The goal is readability, not line-count compliance.

#### Implementation Checklist

- [ ] Methods are focused on a single responsibility
- [ ] Complex logic extracted into private helpers with meaningful names
- [ ] Cyclomatic complexity targeted below 10 (measure with `dotnet-roslyn-analyzers` or Visual Studio's Code Metrics tool: Analyze → Calculate Code Metrics)
- [ ] Nesting depth kept to 3–4 levels maximum
- [ ] Each method does one thing well

#### Refactoring Example

```csharp
// ✓ CORRECT — Orchestration method broken into focused helpers
public async Task<OrderResponse> ProcessOrder(CreateOrderRequest request)
{
    ValidateOrderRequest(request);

    var customer = await GetOrCreateCustomerAsync(request.CustomerId);
    await ValidateInventoryAsync(request.Items);

    var pricing = await CalculateOrderPricingAsync(request.Items, customer);
    var order = await CreateOrderEntityAsync(request, customer.Id, pricing);

    await _unitOfWork.SaveChangesAsync();

    return _mapper.Map<OrderResponse>(order);
}

private void ValidateOrderRequest(CreateOrderRequest request)
{
    ArgumentNullException.ThrowIfNull(request);

    if (string.IsNullOrEmpty(request.ShippingAddress))
        throw new ValidationException(new Dictionary<string, string[]>
        {
            { nameof(request.ShippingAddress), new[] { "Shipping address is required" } }
        });

    if (request.Items is null || request.Items.Count == 0)
        throw new ValidationException(new Dictionary<string, string[]>
        {
            { nameof(request.Items), new[] { "Order must contain at least one item" } }
        });
}

private async Task<Customer> GetOrCreateCustomerAsync(int customerId)
{
    var customer = await _customerRepository.GetByIdAsync(customerId);

    if (customer is null)
        throw new CustomerNotFoundException(customerId);

    return customer;
}
```

---

### 9. Method Parameter Limits

#### Requirement

Methods must not have more than 5 parameters. Use parameter objects for methods requiring multiple inputs.

#### Implementation Checklist

- [ ] Create parameter objects for methods with many parameters
- [ ] Prefer `record` types with `init`-only setters for immutability
- [ ] Apply validation to parameter objects
- [ ] Keep request DTOs and parameter records consistent — if one uses `init`, both should

#### Examples

```csharp
// ✗ WRONG — 8 parameters
public async Task<Order> CreateOrder(
    int customerId,
    string productCode,
    int quantity,
    decimal price,
    string shippingAddress,
    string billingAddress,
    DateTime requestedDelivery,
    string specialInstructions) { }

// ✓ CORRECT — Parameter object using record with init-only setters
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

public async Task<OrderResponse> CreateOrder(CreateOrderParameters parameters)
{
    ArgumentNullException.ThrowIfNull(parameters);
    // Implementation
}

// ✓ CORRECT — Request DTO (also uses init-only for consistency)
public record CreateOrderRequest
{
    [Required]
    public int CustomerId { get; init; }

    [Required]
    [MaxLength(50)]
    public string ProductCode { get; init; } = string.Empty;

    [Range(1, 1000)]
    public int Quantity { get; init; }

    [Range(0.01, 1000000)]
    public decimal Price { get; init; }

    [Required]
    public AddressRequest ShippingAddress { get; init; } = null!;

    public AddressRequest? BillingAddress { get; init; }
}
```

---

### 10. Naming Conventions

#### Standard

| Element | Convention | Example | Notes |
|---|---|---|---|
| Classes | PascalCase | `OrderService`, `CustomerRepository` | Descriptive noun |
| Interfaces | `I` + PascalCase | `IOrderService`, `IRepository<T>` | Always prefix with `I` |
| Methods | PascalCase | `GetOrderById`, `CreateCustomer` | Verb-based |
| Parameters | camelCase | `orderId`, `customerName` | Descriptive |
| Local Variables | camelCase | `totalAmount`, `itemCount` | Clear and concise |
| Private Fields | `_camelCase` | `_orderRepository`, `_mapper` | Underscore prefix |
| Protected Fields | `_camelCase` | `_dbSet`, `_context` | Same underscore convention as private; consider a protected property accessor if a strict boundary is needed |
| Static Fields | `s_camelCase` | `s_defaultTimeout` | `s_` prefix per .NET runtime conventions |
| Thread-static Fields | `t_camelCase` | `t_currentContext` | `t_` prefix per .NET runtime conventions |
| Constants | PascalCase | `MaxRetryCount`, `DefaultTimeout` | **PascalCase per Microsoft guidelines.** `UPPER_SNAKE_CASE` is a Java convention and should be avoided in C# codebases. |
| Properties | PascalCase | `OrderId`, `CustomerName`, `IsActive` | Descriptive noun |
| Enums | PascalCase | `OrderStatus`, `PaymentMethod` | Singular noun |
| Enum Values | PascalCase | `Pending`, `Completed`, `Cancelled` | Descriptive |

#### Examples

```csharp
public class OrderService(
    IOrderRepository orderRepository,
    IMapper mapper,
    ILogger<OrderService> logger) : IOrderService
{
    // PascalCase constant — aligns with Microsoft guidelines
    private const int MaxItemsPerOrder = 100;

    public async Task<Order?> GetOrderByIdAsync(int orderId)
    {
        var order = await orderRepository.GetByIdAsync(orderId);

        if (order is null)
        {
            logger.LogWarning("Order not found: {OrderId}", orderId);
            return null;
        }

        return order;
    }
}

// Boolean naming — use Is/Has/Can/Should prefix
public bool IsActive { get; set; }
public bool HasDiscount { get; set; }
public bool CanProcess { get; set; }
public bool ShouldNotify { get; set; }

// Collections — plural noun
public List<Order> Orders { get; set; } = new();
public IEnumerable<Customer> Customers { get; set; } = Enumerable.Empty<Customer>();
```

---

## Architecture & Design Patterns

### 1. Layered Architecture

> **Naming note:** This architecture applies a clean layered approach inspired by DDD principles. It does not implement full DDD (aggregates, bounded contexts, domain events). Calling it "DDD" would be misleading — it is a **Layered Architecture with repository and service patterns**.

#### Layer Structure

```
Acme.OrderSystem.API
Acme.OrderSystem.BusinessLogic
Acme.OrderSystem.Repository
Acme.OrderSystem.Models
Acme.OrderSystem.Common
```

#### Dependency Flow

Dependencies flow from outer to inner layers only:

```
API → BusinessLogic → Repository → Models
           ↓
         Common (accessible from all layers)
```

#### Layer Responsibilities

**API Layer**
- Controllers, routing, versioning
- HTTP request/response handling
- Model binding and input validation attributes
- Authentication and authorisation attributes

**BusinessLogic Layer**
- Business rules and domain logic
- Service implementations (`IOrderService`, `ICustomerService`)
- Domain validations and workflow orchestration
- Transaction coordination

**Repository Layer**
- Data access implementations
- EF Core `DbContext`
- Repository pattern implementations
- Extension methods for `IQueryable<T>`
- Data persistence logic

**Models Layer**
- Value objects, DTOs
- Request / Response models

**Common Layer**
- Extension methods and utilities
- Shared constants and helpers
- Common interfaces
- Cross-cutting concerns

```csharp
// ✓ API depends on BusinessLogic interface
namespace Acme.OrderSystem.API.Controllers;

public class OrdersController(IOrderService orderService) : ControllerBase { }

// ✓ BusinessLogic depends on Repository interface, not implementation
namespace Acme.OrderSystem.BusinessLogic.Services;

public class OrderService(
    IOrderRepository orderRepository,
    IUnitOfWork unitOfWork) : IOrderService { }
```

---

### 2. Repository Pattern with IQueryable

#### Requirement

Repositories expose `IQueryable<T>` via a `Get()` method. Extension methods in the Repository layer provide reusable, composable query fragments.

> **Known architectural tradeoff:** Exposing `IQueryable<T>` from a repository into the service layer means the service layer can construct arbitrary database queries. This leaks data-access concerns upward and makes it harder to swap the data access technology (e.g., EF Core to Dapper). Teams should weigh this against the significant productivity gains from composable queries. If a full abstraction boundary is required, consider a specification pattern instead.

#### Implementation Checklist

- [ ] Repository interface exposes `IQueryable<T> Get()`
- [ ] Extension methods created per entity in a `Extensions/` folder
- [ ] Extension methods are composable and chainable
- [ ] Extension methods guard against null `query` arguments
- [ ] Optional-filter extension methods return the unmodified query when input is null/empty — **document this behaviour explicitly**
- [ ] `AsNoTracking()` applied for all read-only queries

#### Repository Interface

```csharp
public interface IRepository<T> where T : class
{
    IQueryable<T> Get();
    Task<T?> GetByIdAsync(int id);
    Task AddAsync(T entity);
    Task AddRangeAsync(IEnumerable<T> entities);
    void Update(T entity);
    void Remove(T entity);
    void RemoveRange(IEnumerable<T> entities);
}

public interface IOrderRepository : IRepository<OrderEntity>
{
    Task<OrderEntity?> GetOrderWithDetailsAsync(int orderId);
    Task<(IEnumerable<OrderEntity>, int)> GetPagedOrdersAsync(int page, int pageSize);
}
```

#### Repository Implementation

```csharp
public class Repository<T>(ApplicationDbContext context) : IRepository<T>
    where T : class
{
    protected readonly DbSet<T> _dbSet = context.Set<T>();

    public virtual IQueryable<T> Get() => _dbSet.AsQueryable();

    public virtual async Task<T?> GetByIdAsync(int id) => await _dbSet.FindAsync(id);
    public virtual async Task AddAsync(T entity) => await _dbSet.AddAsync(entity);
    public virtual async Task AddRangeAsync(IEnumerable<T> entities) => await _dbSet.AddRangeAsync(entities);
    public virtual void Update(T entity) => _dbSet.Update(entity);
    public virtual void Remove(T entity) => _dbSet.Remove(entity);
    public virtual void RemoveRange(IEnumerable<T> entities) => _dbSet.RemoveRange(entities);
}

public class OrderRepository(ApplicationDbContext context)
    : Repository<OrderEntity>(context), IOrderRepository
{
    public async Task<OrderEntity?> GetOrderWithDetailsAsync(int orderId)
    {
        return await _dbSet
            .Include(o => o.Customer)
            .Include(o => o.OrderItems)
                .ThenInclude(oi => oi.Product)
            .FirstOrDefaultAsync(o => o.Id == orderId);
    }

    public async Task<(IEnumerable<OrderEntity>, int)> GetPagedOrdersAsync(int page, int pageSize)
    {
        var query = Get().AsNoTracking();
        var totalCount = await query.CountAsync();

        var orders = await query
            .OrderByDescending(o => o.OrderDate)
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .ToListAsync();

        return (orders, totalCount);
    }
}

// Repositories that rely entirely on extension methods need no additional methods
public class ClientRepository(ApplicationDbContext context)
    : Repository<Client>(context), IClientRepository
{
    // No additional methods required here — all queries are composed from
    // extension methods in ClientExtensions and executed in the service layer.
}
```

#### Extension Methods

```csharp
// File: Acme.OrderSystem.Repository/Extensions/ClientExtensions.cs
namespace Acme.OrderSystem.Repository.Extensions;

public static class ClientExtensions
{
    public static IQueryable<Client> WithId(this IQueryable<Client> query, int id)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Where(x => x.Id == id);
    }

    /// <summary>
    /// Filters by email. If <paramref name="email"/> is null or whitespace,
    /// returns the query unmodified — useful for optional API filters.
    /// </summary>
    public static IQueryable<Client> WithEmail(this IQueryable<Client> query, string? email)
    {
        ArgumentNullException.ThrowIfNull(query);

        return string.IsNullOrWhiteSpace(email)
            ? query
            : query.Where(x => x.Email == email);
    }

    public static IQueryable<Client> WithActiveStatus(this IQueryable<Client> query)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Where(x => x.IsActive);
    }

    public static IQueryable<Client> CreatedInYear(this IQueryable<Client> query, int year)
    {
        ArgumentNullException.ThrowIfNull(query);
        var start = new DateTime(year, 1, 1);
        var end = new DateTime(year, 12, 31, 23, 59, 59);
        return query.Where(x => x.CreatedDate >= start && x.CreatedDate <= end);
    }

    /// <summary>
    /// Filters by name substring. Returns query unmodified if searchTerm is null or whitespace.
    /// </summary>
    public static IQueryable<Client> WithNameContaining(this IQueryable<Client> query, string? searchTerm)
    {
        ArgumentNullException.ThrowIfNull(query);

        return string.IsNullOrWhiteSpace(searchTerm)
            ? query
            : query.Where(x => x.Name.Contains(searchTerm));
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

// File: Acme.OrderSystem.Repository/Extensions/OrderExtensions.cs
public static class OrderExtensions
{
    public static IQueryable<OrderEntity> WithId(this IQueryable<OrderEntity> query, int id)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Where(x => x.Id == id);
    }

    /// <summary>
    /// Filters by order number. Returns query unmodified if orderNumber is null or whitespace.
    /// </summary>
    public static IQueryable<OrderEntity> WithOrderNumber(
        this IQueryable<OrderEntity> query, string? orderNumber)
    {
        ArgumentNullException.ThrowIfNull(query);
        return string.IsNullOrWhiteSpace(orderNumber)
            ? query
            : query.Where(x => x.OrderNumber == orderNumber);
    }

    public static IQueryable<OrderEntity> WithCustomerId(this IQueryable<OrderEntity> query, int customerId)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Where(x => x.CustomerId == customerId);
    }

    public static IQueryable<OrderEntity> WithStatus(this IQueryable<OrderEntity> query, OrderStatus status)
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

    public static IQueryable<OrderEntity> CreatedInYear(this IQueryable<OrderEntity> query, int year)
    {
        ArgumentNullException.ThrowIfNull(query);
        var start = new DateTime(year, 1, 1);
        var end = new DateTime(year, 12, 31, 23, 59, 59);
        return query.CreatedBetween(start, end);
    }

    public static IQueryable<OrderEntity> WithMinimumTotal(this IQueryable<OrderEntity> query, decimal min)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Where(x => x.Total >= min);
    }

    public static IQueryable<OrderEntity> IncludeCustomer(this IQueryable<OrderEntity> query)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Include(x => x.Customer);
    }

    public static IQueryable<OrderEntity> IncludeItems(this IQueryable<OrderEntity> query)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.Include(x => x.OrderItems);
    }

    public static IQueryable<OrderEntity> IncludeFullDetails(this IQueryable<OrderEntity> query)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query
            .Include(x => x.Customer)
            .Include(x => x.OrderItems)
                .ThenInclude(oi => oi.Product);
    }

    public static IQueryable<OrderEntity> OrderByDateDescending(this IQueryable<OrderEntity> query)
    {
        ArgumentNullException.ThrowIfNull(query);
        return query.OrderByDescending(x => x.OrderDate);
    }
}
```

#### Service Layer Usage

```csharp
public class ClientService(
    IClientRepository clientRepository,
    IMapper mapper,
    ILogger<ClientService> logger) : IClientService
{
    public async Task<ClientResponse?> GetClientByIdAsync(int id)
    {
        var client = await clientRepository.Get().AsNoTracking().WithId(id).FirstOrDefaultAsync();
        return client is null ? null : mapper.Map<ClientResponse>(client);
    }

    public async Task<List<ClientResponse>> GetActiveClientsCreatedInYearAsync(int year)
    {
        var clients = await clientRepository
            .Get()
            .AsNoTracking()
            .WithActiveStatus()
            .CreatedInYear(year)
            .OrderByName()
            .ToListAsync();

        return mapper.Map<List<ClientResponse>>(clients);
    }

    public async Task<ClientDetailResponse?> GetClientWithOrdersAsync(int id)
    {
        var client = await clientRepository
            .Get()
            .AsNoTracking()
            .WithId(id)
            .IncludeFullDetails()
            .FirstOrDefaultAsync();

        if (client is null)
        {
            logger.LogWarning("Client not found: {ClientId}", id);
            return null;
        }

        return mapper.Map<ClientDetailResponse>(client);
    }

    public async Task<(List<ClientResponse>, int)> GetClientsPaginatedAsync(int page, int pageSize)
    {
        var query = clientRepository
            .Get()
            .AsNoTracking()
            .WithActiveStatus()
            .OrderByCreatedDate(descending: true);

        var totalCount = await query.CountAsync();

        var clients = await query
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .ToListAsync();

        return (mapper.Map<List<ClientResponse>>(clients), totalCount);
    }

    // Search with optional filter — query is built up conditionally
    public async Task<List<ClientResponse>> SearchClientsAsync(string? searchTerm)
    {
        var query = clientRepository.Get().AsNoTracking();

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
}

// Order service — demonstrating cross-cutting extension method combinations
public class OrderService(
    IOrderRepository orderRepository,
    IMapper mapper) : IOrderService
{
    // Multiple filters chained — all translate to a single SQL query
    public async Task<List<OrderResponse>> GetOrdersByCustomerInYearAsync(
        int customerId,
        int year)
    {
        var orders = await orderRepository
            .Get()
            .AsNoTracking()
            .WithCustomerId(customerId)
            .CreatedInYear(year)
            .WithStatus(OrderStatus.Completed)
            .IncludeItems()
            .OrderByDateDescending()
            .ToListAsync();

        return mapper.Map<List<OrderResponse>>(orders);
    }

    // Single-filter lookup with full detail loading
    public async Task<OrderResponse?> GetOrderByNumberAsync(string orderNumber)
    {
        var order = await orderRepository
            .Get()
            .AsNoTracking()
            .WithOrderNumber(orderNumber)
            .IncludeFullDetails()
            .FirstOrDefaultAsync();

        return order is null ? null : mapper.Map<OrderResponse>(order);
    }

    // Threshold filter combined with status and eager loading
    public async Task<List<OrderResponse>> GetHighValueOrdersAsync(decimal minimumTotal)
    {
        var orders = await orderRepository
            .Get()
            .AsNoTracking()
            .WithMinimumTotal(minimumTotal)
            .WithStatus(OrderStatus.Pending)
            .IncludeCustomer()
            .OrderByDateDescending()
            .ToListAsync();

        return mapper.Map<List<OrderResponse>>(orders);
    }
}
```

#### Benefits of IQueryable with Extension Methods

- **Composability:** Methods chain together naturally
- **Reusability:** Common query logic is centralised
- **Testability:** Extension methods are easy to unit test in isolation
- **Readability:** Queries read like natural language
- **Performance:** Queries execute on the database, not in memory
- **Maintainability:** Changes to query logic are made in one place
- **Type Safety:** Compile-time query validation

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

    public async Task<int> SaveChangesAsync() => await context.SaveChangesAsync();

    public async Task BeginTransactionAsync()
    {
        _transaction = await context.Database.BeginTransactionAsync();
    }

    public async Task CommitTransactionAsync()
    {
        if (_transaction is null)
            throw new InvalidOperationException("Transaction not started");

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
        if (_transaction is not null)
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

// Usage in Service — multi-repository transaction coordinated through UoW
public class OrderService(IUnitOfWork unitOfWork, IMapper mapper) : IOrderService
{
    public async Task<OrderResponse> CreateOrderAsync(CreateOrderRequest request)
    {
        try
        {
            await unitOfWork.BeginTransactionAsync();

            // Read before the transaction write — use GetByIdAsync (point lookup, no tracking needed)
            var customer = await unitOfWork.Customers.GetByIdAsync(request.CustomerId);
            if (customer is null)
                throw new CustomerNotFoundException(request.CustomerId);

            var order = mapper.Map<OrderEntity>(request);
            await unitOfWork.Orders.AddAsync(order);

            // Update inventory for each line item within the same transaction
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

### 1. API Layer

```csharp
[ApiController]
[Route("api/[controller]")]
[Produces("application/json")]
public class OrdersController(
    IOrderService orderService,
    ILogger<OrdersController> logger) : ControllerBase
{
    /// <summary>Gets an order by ID.</summary>
    /// <response code="200">Returns the order</response>
    /// <response code="404">Order not found</response>
    [HttpGet("{id}")]
    [ProducesResponseType(typeof(ApiResponse<OrderResponse>), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ApiResponse<object>), StatusCodes.Status404NotFound)]
    public async Task<ActionResult<ApiResponse<OrderResponse>>> GetOrder(int id)
    {
        logger.LogInformation("Getting order with ID: {OrderId}", id);
        var order = await orderService.GetOrderByIdAsync(id);
        var response = ApiResponse<OrderResponse>.SuccessResponse(order, "Order retrieved successfully");
        response.CorrelationId = HttpContext.TraceIdentifier;
        return Ok(response);
    }

    /// <summary>Gets all orders with optional pagination.</summary>
    /// <param name="page">Page number (1-based)</param>
    /// <param name="pageSize">Number of items per page</param>
    /// <response code="200">Returns a paginated list of orders</response>
    [HttpGet]
    [ProducesResponseType(typeof(ApiResponse<List<OrderResponse>>), StatusCodes.Status200OK)]
    public async Task<ActionResult<ApiResponse<List<OrderResponse>>>> GetOrders(
        [FromQuery] int page = 1,
        [FromQuery] int pageSize = 10)
    {
        var (orders, totalCount) = await orderService.GetOrdersAsync(page, pageSize);

        var response = ApiResponse<List<OrderResponse>>.SuccessResponse(orders, "Orders retrieved successfully");
        response.CorrelationId = HttpContext.TraceIdentifier;
        response.Pagination = new PaginationMetadata
        {
            CurrentPage = page,
            PageSize = pageSize,
            TotalCount = totalCount,
            TotalPages = (int)Math.Ceiling(totalCount / (double)pageSize)
        };

        return Ok(response);
    }

    /// <summary>Creates a new order.</summary>
    /// <param name="request">Order creation payload</param>
    /// <response code="201">Order created successfully</response>
    /// <response code="400">Validation error or bad request</response>
    [HttpPost]
    [ProducesResponseType(typeof(ApiResponse<OrderResponse>), StatusCodes.Status201Created)]
    [ProducesResponseType(typeof(ApiResponse<object>), StatusCodes.Status400BadRequest)]
    public async Task<ActionResult<ApiResponse<OrderResponse>>> CreateOrder(
        [FromBody] CreateOrderRequest request)
    {
        logger.LogInformation("Creating order for customer: {CustomerId}", request.CustomerId);
        var order = await orderService.CreateOrderAsync(request);
        var response = ApiResponse<OrderResponse>.SuccessResponse(order, "Order created successfully");
        response.CorrelationId = HttpContext.TraceIdentifier;
        return CreatedAtAction(nameof(GetOrder), new { id = order.OrderId }, response);
    }
}
```

---

### 2. Business Logic Layer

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
            .AsNoTracking()
            .WithId(orderId)
            .IncludeFullDetails()
            .FirstOrDefaultAsync();

        if (order is null)
        {
            logger.LogWarning("Order not found: {OrderId}", orderId);
            return null;
        }

        return mapper.Map<OrderResponse>(order);
    }

    public async Task<(List<OrderResponse>, int)> GetOrdersAsync(int page, int pageSize)
    {
        var query = orderRepository.Get().AsNoTracking();
        var totalCount = await query.CountAsync();

        var orders = await query
            .OrderByDateDescending()
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .ToListAsync();

        return (mapper.Map<List<OrderResponse>>(orders), totalCount);
    }

    public async Task<OrderResponse> CreateOrderAsync(CreateOrderRequest request)
    {
        ArgumentNullException.ThrowIfNull(request);

        var customer = await customerRepository
            .Get()
            .AsNoTracking()
            .WithId(request.CustomerId)
            .FirstOrDefaultAsync()
            ?? throw new CustomerNotFoundException(request.CustomerId);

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
        var count = await orderRepository.Get().AsNoTracking().CreatedInYear(date.Year).CountAsync();
        return $"ORD-{date:yyyyMMdd}-{count + 1:D5}";
    }
}
```

---

### 3. Repository Layer — DbContext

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
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(ApplicationDbContext).Assembly);
        modelBuilder.Entity<OrderEntity>().HasQueryFilter(o => !o.IsDeleted);
    }

    public override async Task<int> SaveChangesAsync(CancellationToken cancellationToken = default)
    {
        var entries = ChangeTracker.Entries()
            .Where(e => e.Entity is BaseEntity &&
                (e.State == EntityState.Added || e.State == EntityState.Modified));

        foreach (var entry in entries)
        {
            var entity = (BaseEntity)entry.Entity;
            if (entry.State == EntityState.Added)
                entity.CreatedDate = DateTime.UtcNow;
            entity.ModifiedDate = DateTime.UtcNow;
        }

        return await base.SaveChangesAsync(cancellationToken);
    }
}

public class OrderConfiguration : IEntityTypeConfiguration<OrderEntity>
{
    public void Configure(EntityTypeBuilder<OrderEntity> builder)
    {
        builder.ToTable("Orders");
        builder.HasKey(o => o.Id);
        builder.Property(o => o.OrderNumber).IsRequired().HasMaxLength(50);
        builder.Property(o => o.Total).HasColumnType("decimal(18,2)");
        builder.HasIndex(o => o.OrderNumber).IsUnique();
        builder.HasOne(o => o.Customer)
            .WithMany(c => c.Orders)
            .HasForeignKey(o => o.CustomerId)
            .OnDelete(DeleteBehavior.Restrict);
    }
}
```

---

### 4. Models Layer

```csharp
// Request — immutable record with init-only setters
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

// Response — immutable record
public record OrderResponse
{
    public int OrderId { get; init; }
    public string OrderNumber { get; init; } = string.Empty;
    public DateTime OrderDate { get; init; }
    public decimal Total { get; init; }
    public OrderStatus Status { get; init; }
}

// Entity
public class OrderEntity : BaseEntity
{
    public int Id { get; set; }
    public string OrderNumber { get; set; } = string.Empty;
    public DateTime OrderDate { get; set; }
    public int CustomerId { get; set; }
    public decimal Total { get; set; }
    public OrderStatus Status { get; set; }

    public CustomerEntity Customer { get; set; } = null!;
    public ICollection<OrderItemEntity> OrderItems { get; set; } = new List<OrderItemEntity>();
}

public class BaseEntity
{
    public DateTime CreatedDate { get; set; }
    public DateTime? ModifiedDate { get; set; }
    public bool IsDeleted { get; set; }
}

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
// Data annotations for simple rules — matches the Models layer definition
public record CreateOrderRequest
{
    [Required(ErrorMessage = "Customer ID is required")]
    [Range(1, int.MaxValue)]
    public int CustomerId { get; init; }

    [Required]
    [MinLength(1)]
    public List<CreateOrderItemRequest> Items { get; init; } = new();

    [Required]
    [MaxLength(500)]
    public string ShippingAddress { get; init; } = string.Empty;
}

// FluentValidation for complex rules
public class CreateOrderRequestValidator : AbstractValidator<CreateOrderRequest>
{
    public CreateOrderRequestValidator()
    {
        RuleFor(x => x.CustomerId).GreaterThan(0).WithMessage("Customer ID must be positive");
        RuleFor(x => x.Items)
            .NotEmpty()
            .Must(items => items.Count <= 100)
            .WithMessage("Order cannot contain more than 100 items");
    }
}
```

---

### 2. SQL Injection Prevention

Always use EF Core parameterised queries. When raw SQL is genuinely required, use parameterised overloads — never string interpolation.

```csharp
// ✓ CORRECT — EF Core handles parameterisation automatically
public async Task<Order?> GetOrderAsync(int orderId)
{
    return await _context.Orders.FirstOrDefaultAsync(o => o.Id == orderId);
}

// ✓ CORRECT — Raw SQL with explicit parameters when unavoidable
public async Task<List<Order>> SearchOrdersAsync(string searchTerm)
{
    return await _context.Orders
        .FromSqlRaw("SELECT * FROM Orders WHERE OrderNumber LIKE {0}", $"%{searchTerm}%")
        .ToListAsync();
}

// ✗ WRONG — String interpolation in FromSqlRaw is a SQL injection vulnerability
public async Task<List<Order>> SearchOrdersAsync(string searchTerm)
{
    var sql = $"SELECT * FROM Orders WHERE OrderNumber LIKE '%{searchTerm}%'";
    return await _context.Orders.FromSqlRaw(sql).ToListAsync();
}
```

---

### 3. Authentication & Authorisation

> This section covers application-level patterns. Infrastructure-level concerns (TLS, network policies) are out of scope.

```csharp
// Protect endpoints with [Authorize]
[ApiController]
[Route("api/[controller]")]
[Produces("application/json")]
[Authorize] // Requires a valid JWT by default
public class OrdersController(IOrderService orderService) : ControllerBase
{
    [HttpGet("{id}")]
    [Authorize(Roles = "Admin,OrderManager")] // Role-based restriction
    public async Task<ActionResult<ApiResponse<OrderResponse>>> GetOrder(int id) { ... }

    [HttpPost]
    [Authorize(Policy = "CanCreateOrders")] // Policy-based restriction
    public async Task<ActionResult<ApiResponse<OrderResponse>>> CreateOrder(...) { ... }

    [HttpGet("public-summary")]
    [AllowAnonymous] // Explicitly permit unauthenticated access
    public async Task<ActionResult<ApiResponse<object>>> GetPublicSummary() { ... }
}

// JWT registration in Program.cs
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
                Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Key"]!))
        };
    });

builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("CanCreateOrders",
        policy => policy.RequireClaim("permission", "orders:create"));
});
```

---

## Performance Optimisation

### 1. Database Query Optimisation

```csharp
// ✓ Projection — only fetches required columns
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

// ✓ AsNoTracking for read-only queries — avoids change-tracking overhead
public async Task<List<ClientResponse>> GetActiveClientsAsync()
{
    var clients = await _clientRepository
        .Get()
        .AsNoTracking()
        .WithActiveStatus()
        .OrderByName()
        .ToListAsync();

    return _mapper.Map<List<ClientResponse>>(clients);
}
```

---

### 2. Caching

```csharp
public class ProductService(
    IProductRepository productRepository,
    IMemoryCache cache)
{
    public async Task<Product?> GetProductAsync(int productId)
    {
        var cacheKey = $"product_{productId}";

        if (!cache.TryGetValue(cacheKey, out Product? product))
        {
            product = await productRepository.Get().AsNoTracking().WithId(productId).FirstOrDefaultAsync();

            if (product is not null)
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

> **Important — Async mocking:** Mocking `IQueryable` with `List<T>.AsQueryable()` does **not** support EF Core's async extension methods (`FirstOrDefaultAsync`, `ToListAsync`, etc.). These will throw at runtime. Use one of the following approaches:
>
> - **`MockQueryable`** NuGet package (`MockQueryable.Moq`) — wraps an in-memory list as an async-compatible `IQueryable`.
> - **EF Core In-Memory provider** (`Microsoft.EntityFrameworkCore.InMemory`) — a real `DbContext` backed by in-memory storage.
> - **Repository abstraction** — mock the repository method directly rather than mocking `Get()` when async execution is involved.

```csharp
public class OrderServiceTests
{
    private readonly Mock<IOrderRepository> _orderRepositoryMock = new();
    private readonly Mock<IMapper> _mapperMock = new();
    private readonly Mock<ILogger<OrderService>> _loggerMock = new();
    private readonly Mock<IUnitOfWork> _unitOfWorkMock = new();
    private readonly OrderService _orderService;

    public OrderServiceTests()
    {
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

        // Use MockQueryable for async-compatible IQueryable
        var mockQueryable = new List<OrderEntity> { order }.AsQueryable().BuildMock();

        _orderRepositoryMock.Setup(r => r.Get()).Returns(mockQueryable);
        _mapperMock.Setup(m => m.Map<OrderResponse>(order)).Returns(orderResponse);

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
- [ ] Naming conventions followed throughout
- [ ] XML documentation added for all public methods
- [ ] Commented-out code removed
- [ ] Unit tests added or updated
- [ ] Null checks added where appropriate
- [ ] Primary constructors used where applicable (C# 12+)
- [ ] Extension methods used for repository queries
- [ ] No security vulnerabilities introduced
- [ ] `CorrelationId` populated on all `ApiResponse` instances

---

### 2. Review Checklist (Reviewer)

#### Functionality
- [ ] Code works as intended
- [ ] Null references properly handled
- [ ] Extension methods used appropriately and documented where they return unmodified queries

#### Design & Architecture
- [ ] `IQueryable` pattern used correctly; tradeoffs understood
- [ ] Extension methods are composable
- [ ] Dependencies injected via primary constructors or traditional constructors with guards
- [ ] Exception switch cases ordered specific-before-general

#### Code Quality
- [ ] Methods are focused (50 lines is a review trigger, not a hard limit)
- [ ] Naming is clear, consistent, and follows the convention table
- [ ] Null safety features utilised; nullable reference types enabled

#### Performance
- [ ] Async/await used correctly for I/O; no blocking calls
- [ ] `AsNoTracking()` applied for read-only queries
- [ ] `ProjectTo<T>` used for projections where applicable
- [ ] No N+1 query patterns introduced

#### Security
- [ ] No raw SQL string concatenation
- [ ] Appropriate `[Authorize]` / `[AllowAnonymous]` attributes present
- [ ] No secrets or connection strings in code

---

## Common Issues & Solutions

### 1. N+1 Query Problem

```csharp
// ✗ WRONG — 1 query for orders + N queries for customers
public async Task<List<OrderDto>> GetOrdersAsync()
{
    var orders = await _context.Orders.ToListAsync();
    var dtos = new List<OrderDto>();

    foreach (var order in orders)
    {
        var customer = await _context.Customers.FirstOrDefaultAsync(c => c.Id == order.CustomerId);
        dtos.Add(new OrderDto { OrderNumber = order.OrderNumber, CustomerName = customer?.Name });
    }

    return dtos;
}

// ✓ CORRECT — Single query with eager loading via extension method
public async Task<List<OrderDto>> GetOrdersAsync()
{
    return await _orderRepository
        .Get()
        .AsNoTracking()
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

```csharp
// ✗ WRONG — NullReferenceException waiting to happen
public string GetCustomerFullName(Order order)
{
    return order.Customer.FirstName + " " + order.Customer.LastName;
}

// ✓ CORRECT — Null-conditional with fallback
public string GetCustomerFullName(Order? order)
{
    if (order?.Customer is null)
        return "Unknown Customer";

    return $"{order.Customer.FirstName} {order.Customer.LastName}".Trim();
}

// ✓ CORRECT — Null-coalescing for single values
public string GetCustomerEmail(Order? order)
{
    return order?.Customer?.Email ?? "no-email@example.com";
}
```

---

*This is a living document. Submit proposed changes via a pull request to the `docs/` folder and request review from the Engineering Lead.*