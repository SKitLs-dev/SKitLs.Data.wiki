# Contents
- [Overview of namespaces](#Overview-of-namespaces)
- [Abstractions for data handling](#Abstractions-for-data-handling)
- [I/O operations](#IO-operations)


# Overview of namespaces

This library is divided into several namespaces, each responsible for specific functionalities:

- Banks: Contains abstractions and implementations for managing collections of data items, including CRUD operations and structured storage.
- IdGenerator: Provides tools to generate unique identifiers. Basic implementations provides GUID and sequential number-based systems.
- IO: Facilitates reading and writing of data to various formats such as JSON and Excel, with extendable mechanisms for custom formats.
- _View **(WIP)**: Focuses on filtering, sorting, and presenting data collections with robust query options._

_[Back to contents](#Contents)_


# Abstractions for data handling

The core library offers several abstractions to simplify working with data. Examples include:

- `IDataBank<T>`: A generic interface for storing and retrieving data entities.
- `IIdGenerator<T>`: Abstracts the generation of unique IDs for consistent data operations.

These abstractions ensure that components remain loosely coupled, enabling flexibility and scalability.

_[Back to contents](#Contents)_


# I/O operations

SKitLs.Data supports efficient data serialization and deserialization. Key features include:

- JSON handling through `JsonIOBase` for basic operations.
- Excel integration for data export and import using `TableIOBase`, supporting common use cases such as tabular reporting.

Extensible interfaces for custom file types and stream handling, allowing developers to adapt the library to specific needs. Detailed information could be found [here](https://github.com/SKitLs-dev/SKitLs.Data/wiki/Advanced-Topics#custom-serialization).

_[Back to contents](#Contents)_