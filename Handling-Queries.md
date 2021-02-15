Queries and their results are simple POCOs, for example `GetTodoItemQuery`:

```csharp
public class GetTodoItemQuery
{
  public int TodoItemId { get; }

  public GetTodoItemQuery(int todoItemId)
  {
    TodoItemId = todoItemId;
  }
}

// All handlers, be it a QueryHandler or a CommandHandler, return an ExecutionResult
public class GetTodoItemQueryResult : ExecutionResult
{
  public TodoItem TodoItem { get; set; }
}
```

Handlers should adhere to the single responsibility principle. In this case, our `GetTodoItemQueryHandler` is concerned only with fetching a TodoItem. Logging, ExceptionHandling, Auditing, ... should be considered separate responsibilities.

```csharp
public class GetTodoItemQueryHandler : IQueryHandler<GetTodoItemQuery, GetTodoItemQueryResult>
{
  // Inject any dependencies you need here, e.g.:
  // private readonly IRepository<TodoItem> _repository;

  public Task<GetTodoItemQueryResult> Handle(
    GetTodoItemQuery query, 
    CancellationToken cancellationToken = default)
    {
      // Execute your actual query here, e.g.:
      // var item = await _repository.GetById(query.Id, cancellationToken);

      var item = new TodoItem();
      var result = new GetTodoItemQueryResult(item);

      // You also have access to all of ExecutionResult's factory methods, e.g.:
      // var foo = ExecutionResult
      //  .Forbidden("You are not authorized to access this item.") //T4T.CQRS.Api will return this message to the client
      //  .As<GetTodoItemQueryResult>();

      return Task.FromResult(result);
    }
}
```

```csharp
var query = new GetTodoItemQuery(2);
var queryResult = await _getTodoItemQueryHandler.Handle(query):
var todoItem = queryResult.TodoItem;
```