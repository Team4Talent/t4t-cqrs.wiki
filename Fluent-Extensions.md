We advocate keeping your handlers small and scoped to a single responsibility. To enable you, the package exposes useful extensions methods to leverage the Decorator pattern inside your factories.

## Decorating your handlers

Say you want to add logging and exceptionhandling to your handler:

```csharp
public class MarkTodoItemAsDoneCommandHandlerFactory : ICommandHandlerFactory
{
  // get the actual CommandHandler from IoC
  private readonly ICommandHandler<MarkTodoItemAsDone> _actualCommandHandler;

  private readonly ILogger _logger;

  // ctor ommitted

  public ICommandHandler<T> CreateCommandHandler<T>() 
    where T : class
  {
     // now decorate it
     return _actualCommandHandler
       .WithLogging(_logger)
       .WithExceptionHandling();
  }
}
```
<sup>Don't actually create this factory, it's the default factory exposed by `T4T.CQRS.Autofac`.</sup>

The above `return` statement is the same as:

```csharp
var loggingCmdHandler = new LoggingCommandHandler(_actualCommandHandler, _logger);
var exceptionHandler = new ExceptionHandlingCommandHandler(loggingCmdHandler);
return exceptionHandler;
```

Invoking the `ICommandHandler<T>` return by the example above will execute the handlers in this order:
1. ExceptionHandlingCommandHandler (wrap everything in a try-catch statement)
2. LoggingCommandHandler (invoke the appropriate methods on your _logger)
3. your actual handler

## Other decorators
We aim to cover many common concerns by exposing handlers for them. Currently, we expose:
1. `WithExceptionHandling` (both Command and Query)
2. `WithAnyOfTheseClaims` (both Command and Query): fail if none the given claims are present on the given `IClaimsPrincipal`
3. `WithRequiredClaim` (both Command and Query): fail if the given claim is not present on the given `IClaimsPrincipal`
4. `WithLogging` (both Command and Query): add logging to your handlers
5. `WithUserId`(Query only): fail if a property value on the state fetched by the query doesn't match a given value. Useful to fail when you fetch a single resource and you want to check if it belongs to e.g. the signed in user. For example:

```csharp
public GetTodoItemQueryHandlerFactory : IQueryHandlerFactory
{
  private readonly IQueryHandler<GetTodoItemQuery, GetTodoItemQueryResult> _baseQueryHandler;
  private readonly IHttpContextAccessor _httpContextAccessor;

  // ...ctor ommitted

  public IQueryHandler<TQuery, TResult> CreateQueryHandler<TQuery, TResult>()
    where TQuery : class
    where TResult : ExecutionResult
  {
    // get the currently logged in user
    var principal = _httpContextAccessor.HttpContext.User;
    // get the claim that contains the user identifier, e.g. 'sub'
    var userId = principal.FindFirst(ClaimTypes.NameIdentifier).Value;

    return _baseQueryHandler
      .WithUserId(userId, result => result.TodoItem.Id)
      .WithExceptionHandling() as IQueryHandler<TQuery, TQueryResult>;
  }
}
```

The above factory ensures that the fetched TodoItem is always matched against your user id (e.g. make sure I can only fetch my own todo items), regardless of _how_ you fetch them (this is determined by the implementation of your baseQueryHandler).