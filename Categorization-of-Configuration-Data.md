The Configuration.EntityFramework provider supports the following categorization of data

# 1. Application  
   Configuration data can be [associated](https://github.com/thinkabouthub/Configuration.EntityFramework/wiki/Add-settings-to-the-Repository) with a particular application. When accessing settings via the .NET Core Configuration System, you can nominate to only retrieve settings for the [current application](https://github.com/thinkabouthub/Configuration.EntityFramework/wiki/Get-Settings-for-an-Application).

# 2. Section   
   The Configuration Section allows settings to be grouped based on a common responsibility such as 'connectionStrings'. A section may also represent a complex type which has been serialized into a Json formatted string.

# 3. Aspect 
In addition to 'Application' and 'Section' you can now categorize data based on 'Aspect'. An aspect represents a cross-cutting concern within an application such as Culture related strings. If you're using the Configuration database to store such data, it should be returned via the [IStringLocalizer](https://docs.asp.net/en/latest/fundamentals/localization.html) and not the ConfigurationProvider. While .NET Core comes with a IStringLocalizer for ResourceFiles, Configuration.EntityFramework.Localization provides a custom IStringLocalizer called [EFStringLocalizer](https://github.com/thinkabouthub/Configuration.EntityFramework/wiki/Localization-and-EFStringLocalizer) which will retrieve Culture related strings from the Configuration Database.

So that the ConfigurationProvider does not retrieve data related to the localization aspect, by default, it will only return data where the Aspect is set to 'settings'.

Likewise, the [EFStringLocalizer](https://github.com/thinkabouthub/Configuration.EntityFramework/wiki/Localization-and-EFStringLocalizer) will only retrieve string values where the Aspect is set to 'localization'.

## Sample Configuration

***


| ApplicationName        | Aspect           | Section           |
| ---------------------- |:----------------:| -----------------:|
| PayrollWebAPI          | settings         | appSettings       |
| PayrollWebAPI          | settings         | connectionStrings |
| PayrollWebAPI          | localization     | en-AU             |
| PayrollWebAPI          | localization     | fr-FR             |


***

# In Summary
* By default, the [Configuration.EntityFramework] (https://www.nuget.org/packages?q=configuration.entityframework) provider will retrieve data where the Aspect is set to 'settings'.
* The EFStringLocalizer located in Configuration.EntityFramework.Localization will retrieve string values where the Aspect is set to 'localization'.