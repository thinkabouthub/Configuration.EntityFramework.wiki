The repository can be populated via a script, database tooling or even the EntityFrameworkCore ConfigurationContext.

# Categorization of Configuration Data
Before inserting data, it is important that you understand how to [categorize](https://github.com/thinkabouthub/Configuration.EntityFramework/wiki/Categorization-of-Configuration-Data) your data.

# To Add Settings Programatically using the ConfigurationContext

## Simple AppSetting
```C#
using (var context = new ConfigurationContext())
{
    var section = new SectionEntity() { ApplicationName = "Sample", SectionName = "appSettings", Aspect = "settings" };
    context.Sections.Add(section);
    context.SaveChanges();

    var setting = new SettingEntity() { SectionId = section.Id, Key = "TestSetting", Json = @"""Test Value""" };
    context.Settings.Add(setting);
    context.SaveChanges();
}
```  


## ComplexType
```C#
using (var context = new ConfigurationContext())
{
    var complex = new ComplexType()
    {
        Id = Guid.NewGuid(),
        Name = "ComplexTypeName"
    };

    var section = new SectionEntity() { ApplicationName = "SampleApplication", SectionName = "SampleComplexTypeSection" };
    context.Sections.Add(section);
    context.SaveChanges();

    var setting = new SettingEntity() { SectionId = section.Id, Key = "SampleComplexType" };
    setting.SetValue(complex);

    context.Settings.Add(setting);
    context.SaveChanges();
}
```  