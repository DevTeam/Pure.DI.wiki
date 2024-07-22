[![NuGet](https://buildstats.info/nuget/Pure.DI.Templates)](https://www.nuget.org/packages/Pure.DI.Templates)

Pure.DI provides project templates to set up your DI-based project easily. The template exists for the C# language.

## How to install the templates

The templates require the [.NET SDK](https://dotnet.microsoft.com/download). Run the following command to install [Pure.DI templates](https://www.nuget.org/packages/Pure.DI.Templates) for _dotnet new_:

```dotnet new install Pure.DI.Templates```

If you want to uninstall templates:

```dotnet new uninstall Pure.DI.Templates```

## Basic usage

To create a new C# DI-based console project from the template, run:

```dotnet new di```

After that, you can run the created application:

```dotnet run```

## Project template specific options

By default, a console application project targeting net5.0 is created. You can specify _-f_ or _--framework_ to change a targeting framework:

```dotnet new di -f netcoreapp3.1```

The option _--classlib_ creates a class library app project targeting _netstandard2.0_ by default:

```dotnet new di --classlib```

The option _-c_ or _--composerName_ sets the name of the "composer" class:

```dotnet new di -c ClockDomain```

By default, a create projects resolve to the highest acceptable stable version of Pure.DI. You can specify this version manually by the option _-v or _--version_:

```dotnet new di -v 1.1.27```

Use the _-h_ or _--help_ option to display all possible arguments with a description and the default values:

```dotnet new di --help```

## Templates list

- _di_ - creates a simple console application
- _dilib_ - creates a class library using _Pure.DI_, which can be used as a binary dependency from the NuGet package or as a source code dependency as a reference to a project