# [configuration.entityframework 1.0.1.29](https://www.nuget.org/packages/Configuration.EntityFramework/1.0.1.30)
Addition of the ['Descriminator'](https://github.com/thinkabouthub/Configuration.EntityFramework/wiki/Categorization-of-Data) field to the Section [table](https://github.com/thinkabouthub/Configuration.EntityFramework/wiki/Database-Schema). With the Descriminator field, a configuration section can be further categorized via a collection of Key-Value pairs defined using a Json formatted string.

If you are upgrading from an earlier version of configuration.entityframework, you will need to perform the following 2 steps

1. Add the ['Descriminator' column to the Section table](https://github.com/thinkabouthub/Configuration.EntityFramework/wiki/Database-Schema)

### Sample Code
Filter appSettings for 'Patrick'.
```C#
var config = new ConfigurationBuilder()
   .SetBasePath(Environment.CurrentDirectory)
   .AddJsonFile("appsettings.json", true, true)
   .AddEntityFrameworkConfig(builder => builder.UseSqlServer(@"Data Source=.;Initial Catalog=Configuration;Integrated Security=True"), "applicationname', "settings", @"{""Username"":""Patrick""})
   .Build();
```   

# [configuration.entityframework 1.0.1.29](https://www.nuget.org/packages/Configuration.EntityFramework/1.0.1.29)
Addition of the ['Aspect'](https://github.com/thinkabouthub/Configuration.EntityFramework/wiki/Categorization-of-Configuration-Data) field to the Section [table](https://github.com/thinkabouthub/Configuration.EntityFramework/wiki/Database-Schema). With the Aspect field, cross-cutting configuration data can be more effectively categorised.

If you are upgrading from an earlier version of configuration.entityframework, you will need to perform the following 2 steps

1. Add the ['Aspect' column to the Section table](https://github.com/thinkabouthub/Configuration.EntityFramework/wiki/Database-Schema)

2. Set the 'Aspect' field to 'settings' for any existing or new record created in the Section Table. Alternatively, pass null into the 'aspect' argument for the AddEntityFrameworkConfig extension method as in the following sample code.

### Sample Code
Scope EFConfigurationProvider data to "settings". Note, when calling the AddEntityFrameworkConfig method, the 'aspect' argument is optional and will default to "settings". 
```C#
var config = new ConfigurationBuilder()
   .SetBasePath(Environment.CurrentDirectory)
   .AddJsonFile("appsettings.json", true, true)
   .AddEntityFrameworkConfig(builder => builder.UseSqlServer(@"Data Source=.;Initial Catalog=Configuration;Integrated Security=True"), "applicationname', "settings")
   .Build();
```   

