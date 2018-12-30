# Custom resolvers

If you have a custom datatype, you can create your own resolver for that. 

``` csharp
internal class CustomResolver : ArgumentResolver<CustomType>
{
    public override bool CanResolve(ArgumentModel model) => true;

    public override CustomType Resolve(ArgumentModel model) 
       => model.HasValue ? new CustomType(model.Value) : null;
}
```

Now we can register the new resolver.

``` csharp
static void Main(string[] args)
{
    var parser = new CommandLineParser<Options>();

    parser.ArgumentResolverFactory.Register<CustomType, CustomResolver>();

    // further configuration and parsing..
}
```
