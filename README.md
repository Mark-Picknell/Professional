# Professional engineering portfolio

Independent software engineering projects, reference implementations, application templates and technical experiments. This repository contains personal work outside client projects.

## DatabaseXmlManager

[Explore the project](DatabaseXmlManager/)

A Windows desktop application scaffold for XML processing and Microsoft SQL Server record management, built with C# and WPF.

| Component | Responsibility |
| --- | --- |
| App | WPF shell, MVVM and dependency injection |
| Core | Domain models and application contracts |
| SqlServer | Connection factory and repository implementations |
| Xml | LINQ to XML processing |
| Tests | MSTest coverage for core and XML layers |

The solution targets .NET 10. Planned capabilities include XML validation and editing, database record operations and environment selection. Production and BCP writes are disabled by default according to the project documentation.

See the [project README](DatabaseXmlManager/README.md) for prerequisites and configuration. Use a non-production database for development and testing; replace placeholder configuration with your own approved environment details.

## Engineering approach

- Separate presentation, domain logic and infrastructure.
- Make application dependencies explicit.
- Favor testable components and clear operational boundaries.
- Document current behavior and distinguish implementation from planned capabilities.

## Status

This is a development portfolio, not a production-ready product or a collection of client code. Build and test results should be verified against the current revision before use.

## Contact

[Mark Picknell — GitHub profile](https://github.com/Mark-Picknell) · [Consulting services](https://www.linkedin.com/services/page/b158313494053a1a16)
