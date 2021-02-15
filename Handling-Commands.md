Commands are simple POCOs:

```csharp
public class MarkTodoItemAsDoneCommand
{
  public Int Id { get; set; }
}
```

Handlers should adhere to the single responsibility principle. In this case, our MarkTodoItemAsDoneCommand is concerned only with marking a TodoItem as done. Logging, ExceptionHandling, Auditing, ... should be considered separate responsibilities.

```sharp
public class MarkTodoItemAsDoneCommandHandler : ICommandHandler<MarkTodoItemAsDoneCommand>
{
  // Inject any dependencies you need here, e.g.:
  // private readonly IRepository<TodoItem> _repository;

  public Task<ExecutionResult> Handle(
    MarkTodoItemAsDoneCommand command, 
    CancellationToken cancellationToken = default)
  {
    // Handle your command here
    var item = await _repository.GetById(command.Id, cancellationToken);
    item.IsDone = true;
    await _repository.Save(item);

    // CommandHandlers return an ExecutionResult to tell consumers how handling the command went.
    var result = ExecutionResult.Succeeded();
    return Task.FromResult(result);

    // ExecutionResult exposes a set of factory methods, e.g.:
    // var result = ExecutionResult.Forbidden("You are not authorized to access this item.");
  }
}
```

```csharp
var command = new MarkTodoItemAsDoneCommand() { Id: 2 };
var executionResult = await _markTodoItemAsDoneCommand(command):
var succeeded = executionResult.Succeeded;
```