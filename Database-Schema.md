# Section Table
The section table allows settings to be grouped and categorised.

```sql
GO
CREATE TABLE [Configuration].[Section]
(
    [Id] [int] IDENTITY(1,1) NOT NULL,
    [ApplicationName] [nvarchar](50) NOT NULL,
    [Modified] [datetime2](7) NULL,
    [ModifiedUser] [nvarchar](50) NULL,
    [SectionName] [nvarchar](50) NOT NULL,
    [Timestamp] [timestamp] NOT NULL,      
    CONSTRAINT [PK_Section] PRIMARY KEY CLUSTERED 
    (
        [Id] ASC
    ) 
    WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
)
ON [PRIMARY]
```  

# Setting Table
The settings table contains key\value for settings. Settings are grouped by SectionId.

```sql
GO
CREATE TABLE [Configuration].[Setting]
(
    [Id] [int] IDENTITY(1,1) NOT NULL,
    [SectionId] [int] NOT NULL,
    [DefaultValue] [nvarchar](max) NULL,
    [Value] [nvarchar](max) NULL,
    [Key] [nvarchar](50) NOT NULL,
    [Modified] [datetime2](7) NULL,
    [ModifiedUser] [nvarchar](50) NULL,
    [Timestamp] [timestamp] NOT NULL,
    [ValueType] [nvarchar](max) NULL,
    CONSTRAINT [PK_Setting] PRIMARY KEY CLUSTERED 
    (
        [Id] ASC
    )
    WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) 
ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]

GO
ALTER TABLE [Configuration].[Setting]  WITH CHECK ADD  CONSTRAINT [FK_Setting_Section_SectionId] FOREIGN KEY([SectionId])
REFERENCES [Configuration].[Section] ([Id])
ON DELETE CASCADE
GO
ALTER TABLE [Configuration].[Setting] CHECK CONSTRAINT [FK_Setting_Section_SectionId]
GO
```  

# Diagram
<img src="https://github.com/thinkabouthub/Configuration.EntityFramework/blob/master/database_schema.png" width="500">
