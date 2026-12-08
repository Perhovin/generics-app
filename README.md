# GenericsApp

A C# console application (.NET 10) that shows how generics let you write code once and use it with many types.

## What it covers

- `IEntity` interface: every stored type has an `Id`.
- `Student` and `Product` records that implement `IEntity`.
- Generic interface `IRepository<T>` with the constraint `where T : IEntity`.
- Generic class `InMemoryRepository<T>` that stores items in a `Dictionary<int, T>`.
- One repository class used for two unrelated types: `InMemoryRepository<Student>` and `InMemoryRepository<Product>`.

## Type safety

`InMemoryRepository<Student>` accepts only `Student`. This line does not compile:

```csharp
students.Add(new Product(9, "Mouse", 10m));
// error CS1503: Argument 1: cannot convert from 'GenericsApp.Models.Product' to 'GenericsApp.Models.Student'
```

With `object` instead of generics, the same mistake would only show up at runtime.

## Project structure

```
Models/IEntity.cs              Interface with Id
Models/Student.cs              Student record
Models/Product.cs              Product record
Data/IRepository.cs            Generic repository interface
Data/InMemoryRepository.cs     Generic in-memory repository
Program.cs                     Uses the repository with Student and Product
```

## How to run

Requires the [.NET 10 SDK](https://dotnet.microsoft.com/download).

```bash
git clone https://github.com/Perhovin/generics-app.git
cd generics-app
dotnet run
```

Output:

```text
Students: 3
Products: 2
```
