### [ConfigurationModel]
Classes attribute with [ConfigurationModel] will be incorporated into the hardened configuration system. An interface will be generated and registered with the DI container

```
[ConfigurationModel]
public partial class ConfigurationClass 
{
  private string _someProperty = "defaultValue";
  [FromEnvironmentVariable("ENVIRONMENT_VARIABLE")]
  private string _otherPropery = "someValue";
}

// generated
public partial class Configuration : IConfigurationClass
{
  public string SomeProperty
  {
    get => _someProperty;
    set => _someProperty = value;
  }

  // this property will be assigned value from env. 
  public string OtherProperty
  {
    get => _otherProperty;
    set => _otherProperty = value;
  }
}

public interface IConfigurationClass
{
  string SomeProperty { get; }

  string OtherProperty { get; }
}
```