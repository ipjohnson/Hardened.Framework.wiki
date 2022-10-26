### [ConfigurationModel]
Classes attribute with [ConfigurationModel] will be incorporated into the hardened configuration system. An interface will be generated and registered with the DI container

```
[ConfigurationModel]
public class ConfigurationClass 
{
  private string _someProperty = "defaultValue";
  [FromEnvironmentVariable("ENVIRONMENT_VARIABLE")]
  private string _otherPropery = "someValue";
}

public interface IConfigurationClass
{
  string SomeProperty { get; }

  string OtherProperty { get; }
}
```