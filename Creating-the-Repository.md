The Configuration.EntityFramework provider requires a Repository compatible with EntityFrameworkCore and the [ConfigurationContext](https://github.com/thinkabouthub/Configuration.EntityFramework/blob/master/src/Configuration.EntityFramework/Context/ConfigurationContext.cs). 

The [Database Schema](https://github.com/thinkabouthub/Configuration.EntityFramework/wiki/Database-Schema) can be used to create the database. Alternatively, the [ConfigurationContext](https://github.com/thinkabouthub/Configuration.EntityFramework/blob/master/src/Configuration.EntityFramework/Context/ConfigurationContext.cs) can be used to programmatically create the database. If using ConfigurationContext Database EnsureCreated() then please refer to [Known Issues](https://github.com/thinkabouthub/Configuration.EntityFramework/wiki/Known-Issues) before starting.

## Sample Code

```C#
var options = new DbContextOptionsBuilder<ConfigurationContext>().UseSqlServer(
      @"Data Source=.;Initial Catalog=Configuration;Integrated Security=True").Options;

using (var context = new ConfigurationContext(options))
{
  context.Database.EnsureCreated();
}
```  