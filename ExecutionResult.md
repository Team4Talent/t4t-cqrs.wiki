Every handler, be it a Command or a QueryHandler, returns an `ExecutionResult`. This type is meant to convey information about the act of handling the command or query. It should *never* be used to return state from a CommandHandler. Only QueryHandlers return state.

## Factory methods
The `ExecutionResult` type exposes factory methods to quickly set up a result in a given state. For example, when an exception occurred in your handler, you could use this snippet:

```csharp
var result = ExecutionResult.FromException(exception);
```

Based on the type of the exception, it will populate the ExecutionResult with an Error of an appropriate `ExecutionErrorType`(this type is used by the package `T4T.CQRS.Api` to determine the appropriate status code).

Other examples are:

```csharp
var succeeded = ExecutionResult.Succeeded(); // useful for handling commands
var forbidden = ExecutionResult.Forbidden("some useful message"):
...
```
Check the ExecutionResult type for all available methods.