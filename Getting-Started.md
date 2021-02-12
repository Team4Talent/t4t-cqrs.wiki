You decide how much of the provided functionality you incorporate in your package.
To incrementally adopt the package, you can follow these steps:

1. Use the `IQueryHandler<TQuery, TQueryResult>` and `ICommandHandler<TCommand>` interfaces to write your handlers.
2. To control the flow of your handlers, use the `IQueryHandlerFactory` and `ICommandHandlerFactory` interfaces which produce Handlers.
It is highly recommended that you use the decorator pattern in these factories, we also provide a fluent syntax to compose this.
3. In an API-context, use the `T4T.CQRS.Api` package's extensions to tranform the result of your handlers, which is always an `ExecutionResult`, into well-formatted RESTful responses.
4. Decouple your API's controllers from your factories using the Abstract Factory pattern. This allows you to introduce new factories for your handlers without impacting your controllers.
5. Lastly, when you use [Autofac](https://autofac.org) as your IoC provider, `T4T.CQRS.Autofac` can help you to wire up handlers and factories. We aim to create more providers in the future.

## Sample

The [sample project](https://github.com/Team4Talent/t4t-cqrs/tree/main/samples) incorporates all the features of the different packages and is a great place to discover the packages.
It contains ample comments in code to explain features, design choices, ...

## Installation

T4T.CQRS is available on [NuGet](https://www.nuget.org/profiles/Team4Talent):

```shell
dotnet add package T4T.CQRS
dotnet add package T4T.CQRS.Api
dotnet add package T4T.CQRS.Autofac
```
