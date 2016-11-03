## 1 [Unique Constraint with nullable field](https://github.com/aspnet/EntityFramework/issues/6794)

## Issue Description
The [IX_Section_ApplicationName_SectionName_Aspect_Discriminator](https://github.com/thinkabouthub/Configuration.EntityFramework/wiki/Database-Schema) Index does not allow nullable Discriminator field when generated via the EntityFramework ConfigurationContext EnsureCreated() method. Unfortunately this is a known bug with EntityFramework. To track this issue please refer to [bug 6794](https://github.com/aspnet/EntityFramework/issues/6794). Related issue is [bug 6919](https://github.com/aspnet/EntityFramework/issues/6919)

## Workaround
### Option 1
Generate the Configuration database using the a [sql script](https://github.com/thinkabouthub/Configuration.EntityFramework/wiki/Database-Schema).

### Option 2
The absence of this constraint may not be an issue. If you're not using the [Discriminator](https://github.com/thinkabouthub/Configuration.EntityFramework/wiki/Categorization-of-Data) feature or can ensure the (ApplicationName, SectionName, Aspect and Discriminator) is always unique than no action is required.