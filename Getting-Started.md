Getting started couldn't be more easy.

# Step 1
Install the latest [Nuget Package](https://www.nuget.org/packages?q=configuration.entityframework).

# Step 2
[Create a Repository](https://github.com/thinkabouthub/Configuration.EntityFramework/wiki/Creating-the-Repository) compatible with EntityFrameworkCore and the ConfigurationContext.

# Step 3
[Add configuration data](https://github.com/thinkabouthub/Configuration.EntityFramework/wiki/Adding-settings-to-the-Repository) to the repository.

# Step 4
Initialise Configuration.EntityFramework using **AddEntityFrameworkConfig**.

```C#
var config = new ConfigurationBuilder()
   .SetBasePath(Environment.CurrentDirectory)
   .AddJsonFile("appsettings.json", true, true)
   .AddEntityFrameworkConfig(builder => builder.UseSqlServer(@"Data Source=.;Initial Catalog=Configuration;Integrated Security=True"))
   .Build();
```     

# Step 5
Start accessing your settings.

## Quick start

Check Configuration Section Exists.
```C#            
var exists = config.SectionExists("SampleSection");
``` 

Get Configuration Section for complex type. Return null if section does not exist.
```C#   
var section = config.TryGetSection<ComplexType>("SampleSection");
``` 

Get Configuration Section for complex type. Return default value if section does not exist.
```C# 
var section = config.GetSection<ComplexType>("SampleSection");
``` 

Get Configuration Value for Key. 
```C# 
var setting = config.GetValue<string>("TestSetting");
``` 
