Welcome to the t4t-cqrs wiki!

## Description

T4T.CQRS contains SOLID infrastructure and fluent extensions to get started using the CQRS pattern in your applications.  
The core package, `T4T.CQRS`, contains interfaces for QueryHandlers, CommandHandlers and factories as well as implementations for common concerns, e.g. logging, claims checking, etc.

Use `T4T.CQRS.Api` in your ASP.NET Core project to easily transform the output of your Handlers into well-formatted RESTful responses. It also enables you to keep your controllers thin.

Lastly, we aim to provide a set of provider packages to automatically wire up your Handlers and factories. Currently, we already support Autofac, in the package `T4T.CQRS.Autofac`.

