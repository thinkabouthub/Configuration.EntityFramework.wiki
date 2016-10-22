Getting started couldn't be more easy.

# Step 1
Install the latest [Nuget Package](https://www.nuget.org/packages?q=configuration.entityframework).

# Step 2
[Create a Repository](https://github.com/thinkabouthub/Configuration.EntityFramework/wiki/Creating-the-Repository) compatible with EntityFrameworkCore and the ConfigurationContext.

# Step 3
[Add your settings](https://github.com/thinkabouthub/Configuration.EntityFramework/wiki/Add-settings-to-the-Repository) to the repository.

# Step 4
Initialise Configuration.EntityFramework using the **AddEntityFrameworkConfig** method.

```json
{
  "ConnectionStrings": {
    "ConfigurationContext": "Data Source=.;Initial Catalog=Configuration.Samples;Integrated Security=True"
  }
}
``` 

```C#
var config = new ConfigurationBuilder()
   .SetBasePath(Environment.CurrentDirectory)
   .AddJsonFile("appsettings.json", true, true)
   .AddEntityFrameworkConfig(builder => builder.UseSqlServer(@"Data Source=.;Initial Catalog=Configuration;Integrated Security=True"))
   .Build();
```     

## Quick start

Having completed steps 1 - 4, you are now ready to start accessing your settings.

The following snippets provide sample code for retrieving your settings via the IConfiguration instance which is returned by the ConfigurationBuilder.Build() method.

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

## Configuring the ConnectionString
Note the connection string can be configured via the [DbContextOptionBuilder](https://docs.efproject.net/en/latest/miscellaneous/configuring-dbcontext.html) as in the following sample.

Alternatively, a ConnectionString can be added to the local config settings. In the case of an .xproj project, this would mean the appsettings.json file.
