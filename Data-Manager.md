# Contents
- [IDataManager](#IDataManager-interface)
  - [Properties](#Properties-IDM)
  - [Methods](#Methods-IDM)
- [DataManager](#DataManager-class)
  - [Properties](#Properties-DM)
  - [Methods](#Methods-DM)


# IDataManager Interface

## Overview

The `IDataManager` interface represents a contract for managing various data banks within the application. It defines core functionalities for handling data folders and retrieving metadata about managed data banks.

## Properties (IDM)

<details>
  <summary><code>string DataFolderPath { get; }</code></summary>
  <blockquote>
    <p>Represents the path to the folder where data is stored.</p>
  </blockquote>
</details>

## Methods (IDM)

### GetNotations
<details>
  <summary><code>IReadOnlyCollection&lt;DataBankInfo&gt; GetNotations()</code></summary>
  <blockquote>
    <p>Retrieves a list of notations for all registered data banks.</p>
    <p>Returns: A readonly collection of <code><a href="">DataBankInfo</a></code> objects representing metadata for each data bank.</p>
  </blockquote>
</details>

### Declare
<details>
  <summary><code>void Declare&lt;TId, TData&gt;(IDataBank&lt;TId, TData&gt;)</code></summary>
  <blockquote>
    <p>Declares a new data bank to the manager.</p>
    <p><b>Constraints:</b>
    <ul>
      <li><code>TId : notnull, IEquatable&lt;TId&gt;, IComparable&lt;TId&gt;</code></li>
      <li><code>TData : ModelDso&lt;TId&gt;</code></li>
    </ul></p>
  </blockquote>
</details>

### GetBanks
<details>
  <summary><code>IEnumerable&lt;IDataBank&gt; GetBanks()</code></summary>
  <blockquote>
    <p>Retrieves all registered data banks.</p>
    <p>Returns: A collection of `[IDataBank]()` objects representing all <a href="#Declare">declared data banks</a>.</p>
  </blockquote>
</details>

### ResolveBank
<details>
  <summary><code>IDataBank ResolveBank(Type)</code></summary>
  <blockquote>
    <p>Resolves and returns a data bank of the specified type.</p>
    <p>Returns: [IDataBank]() - The resolved data bank instance.</p>
  </blockquote>
</details>

<details>
  <summary><code>IDataBank ResolveBank&lt;TId, TData&gt;()</code></summary>
  <blockquote>
    <p>Resolves and returns a data bank by the type of its ID and the type of data it holds.</p>
    <p>Returns: IDataBank&lt;TId, TData&gt; - The resolved data bank instance.</p>
    <p><b>Constraints:</b>
    <ul>
      <li><code>TId : notnull, IEquatable&lt;TId&gt;, IComparable&lt;TId&gt;</code></li>
      <li><code>TData : ModelDso&lt;TId&gt;</code></li>
    </ul></p>
  </blockquote>
</details>

<details>
  <summary><code>TBank Resolve&lt;TBank&gt;()</code></summary>
  <blockquote>
    <p>Resolves a specific data bank of the given type from the collection of available banks. This method iterates through the available data banks and casts the matching bank to the specified type.</p>
    <p>Returns: <code>TBank</code> - The resolved data bank instance.</p>
    <p><b>Constraints:</b>
    <ul>
      <li><code>TBank : class, [IDataBank]()</code></li>
    </ul></p>
  </blockquote>
</details>


# DataManager Class

## Properties (DM)

## Methods (DM)