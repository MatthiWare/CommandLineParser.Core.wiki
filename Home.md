# Welcome to the CommandLineParser.Core wiki!
A simple, light-weight and strongly typed command line parser written in .NET Standard 2.0

## [Quick Start](https://github.com/MatthiWare/CommandLineParser.Core/wiki/Quick-Start)

See the quick start wiki page. 

## What does CommandLineParser.Core support

* [Configure options using attributes and/or Fluent API](https://github.com/MatthiWare/CommandLineParser.Core/wiki/Configuration)
* [Commands with their own options](https://github.com/MatthiWare/CommandLineParser.Core/wiki/Commands)
* Nested commands
* Command discovery
* [Support for any DI/IoC container](https://github.com/MatthiWare/CommandLineParser.Core/wiki/Dependency-Injection)
* [FluentValidation Extension](https://github.com/MatthiWare/CommandLineParser.Core/wiki/Add-FluentValidation-to-validate-the-parsed-options)

### Support for the following option types

* Bool
* Double
* Int
* Enum
* String
* Any type that has a string constructor or contains the correct TryParse/Parse pattern methods. 
* [Custom Types](https://github.com/MatthiWare/CommandLineParser.Core/wiki/Use-custom-model-datatype)