As the software stack may be comprised of many parts, for example a Windows Service, Web Application, Web API, and Desktop Application, the ability to only retrieve setting for a specific application in necessary.

In following sample, an Application Scope "PayrollWebAPI" is provided. This will ensure only settings related to the Payroll Web API are be returned.

## Sample Code

```C#
var config = new ConfigurationBuilder()
   .SetBasePath(Environment.CurrentDirectory)
   .AddJsonFile("appsettings.json", true, true)
   .AddEntityFrameworkConfig(**"PayrollWebAPI"**, builder => builder.UseSqlServer(@"Data Source=.;Initial Catalog=Configuration;Integrated Security=True"))
   .Build();
```  