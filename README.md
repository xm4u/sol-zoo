# SolZoo

SolZoo is a Windows Forms application for managing a small zoo catalog without database persistence. It provides a simple CRUD workflow for registering zoos and animal species during the current application session.

## Features

- Register and manage zoo records.
- Register animal species associated with a zoo.
- Review zoo and species information through the reporting form.
- Use a desktop interface built with Windows Forms.
- Store data in memory while the application is running.

## Technology

- C#
- Windows Forms
- .NET Framework 4.7.2
- Visual Studio

## Requirements

- Windows
- Visual Studio with .NET Framework 4.7.2 support

## Getting Started

1. Open `SolZoo.sln` in Visual Studio.
2. Restore the project references if Visual Studio requests it.
3. Build the solution.
4. Run the `Zoo` project.

## Project Structure

```text
SolZoo/
├── Zoo/
│   ├── EspecieAnimal.cs
│   ├── Zoologico.cs
│   ├── Form1.cs
│   ├── RegistrarEspecie.cs
│   ├── RegistrarZoo.cs
│   └── Reportes.cs
└── SolZoo.sln
```

## Data Persistence

This version intentionally does not use a database or external storage. Records exist only for the duration of the application session and are cleared when the program closes.
