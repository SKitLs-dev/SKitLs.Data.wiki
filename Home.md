# Contents

- [What is SKitLs.Data?](#What-is-SKitLsData)
  - [Key features and benefits](#Key-features-and-benefits)
- [Supported platforms and requirements](#Supported-platforms-and-requirements)


# What is SKitLs.Data?

SKitLs.Data is a modular library designed for managing data and streamlining I/O operations. It serves as a consolidated solution that unifies various functionalities for seamless data handling and transformations.

SKitLs.Data was created with the idea of decoupling the handling of local data from the format in which it is stored. The library provides an abstract implementation that serves as a mediator between in-memory data representation and physical storage formats such as JSON, SQL, Excel, or plain text. This abstraction enables developers to interact with data seamlessly within their code without needing to worry about its source.

The goal of this approach is to allow storage format considerations to be deferred until later stages of development. If a chosen format no longer meets the requirements, the architecture can be effortlessly restructured with minimal code changes, often in just a few lines. By acting as a bridge between physical storage and application logic, SKitLs.Data simplifies development workflows and enhances adaptability.

_[Back to contents](#Contents)_


## Key features and benefits

- **Unified abstractions** for consistent data management.

- **Native support** for JSON (via System.Text.Json) and basic Excel operations.

- **Modular design** with optional extensions for advanced use cases (e.g., Newtonsoft.Json for custom JSON handling).

- **High performance** and scalability for handling large datasets.

_[Back to contents](#Contents)_


# Supported platforms and requirements

- Platforms: .NET 6.0 and above.

- Dependencies: Minimal reliance on third-party libraries, ensuring lightweight implementation. The only dependency is another library by the same author, [SKitLs.Utils.Extensions](https://github.com/SKitLs-dev/SKitLs.Utils.Extensions), which provides helper extensions for functional programming and collection manipulation

- IDEs: Compatible with Visual Studio, JetBrains Rider, and other .NET-supporting environments.

_[Back to contents](#Contents)_