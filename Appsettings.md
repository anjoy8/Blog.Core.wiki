> 这个是帮助更好的在解决方案中，使用配置文件 appsettings.json 

### 类文件

```
├─Blog.Core.Common
├──Helper
│   ├─Appsettings.cs

```

### 使用

两种都行

```
1、Appsettings.app(new string[] { "AppSettings", "Sqlite", "SqliteConnection" });

2、Appsettings.app("AppSettings", "Sqlite", "SqliteConnection");

```