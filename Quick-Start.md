# Quick Start

First of all you need to add the nuget package. 

``` powershell
PM> Install-Package MatthiWare.CommandLineParser
```

Now you can setup the command line parser. 

``` csharp
static int Main(string[] args)
{
   // create the parser
   var parser = new CommandLineParser<ServerOptions>();
   
   // configure the options using the Fluent API (can also be done using attributes)
   parser.Configure(options => options.Port)
      .Name("p", "port")
      .Description("The port of the server")
      .Required();

   // parse
   var result = parser.Parse(args);

   // check for parsing errors
   // By default errors and correct usage will be printed to the console
   // No need to print the errors ourselves 
   if (result.HasErrors)
   {
      Console.ReadKey();

      return -1;
   }

   Console.WriteLine($"Parsed port is {result.Result.Port}!");
}
```

Run command line

```shell
dotnet myapp --port 2551
```