
# 1、安装环境

#### 1、必须安装 .NetCore SDK 2.2.x 版本
#### 2、开发工具可以使用 VS2017+ 或者 VSCode


# 2、数据库生成

#### 对应的文章介绍：
<li><a id="post_title_link_10718755" href="https://www.cnblogs.com/laozhang-is-phi/p/10718755.html">42 ║ 支持多种数据库 &amp; 快速数据库生成</a></li>

&nbsp;



#### 初始项目

![操作流程](https://github.com/anjoy8/Blog.Core/blob/master/Blog.Core/wwwroot/operateFlow.gif)


*********************************************************
#### 修改数据库连接字符串

注意：目前支持 Sqlite、Sqlserver、Mysql、Oracle，如果想要开启指定的数据库，直接 Enabled 为 true 即可，且优先级上边的最高，比如你同时开启了两个，只有上边的起作用。

1、在Blog.Core层 appsettings.json 中，配置自己的字符串
```    
    "Sqlite": {
      "Enabled": false,
      "SqliteConnection": "Data Source=WMBlog.db"
    },
    "SqlServer": {
      "Enabled": false,
      "SqlServerConnection": "Server=.;Database=WMBlogDB;User ID=sa;Password=123;",
      "ProviderName": "System.Data.SqlClient"
    },
    "MySql": {
      "Enabled": true,
      "MySqlConnection": "Server=localhost; Port=3306;Stmt=; Database=wmblogdb; Uid=root; Pwd=456;"
    },
    "Oracle": {
      "Enabled": false,
      "OracleConnection": "Provider=OraOLEDB.Oracle; Data Source=WMBlogDB; User Id=sss; Password=789;",
      "OracleConnection_other1": "User ID=sss;Password=789;Data Source=(DESCRIPTION=(ADDRESS_LIST=(ADDRESS=(PROTOCOL=TCP)(HOST=192.168.8.65)(PORT=1521)))(CONNECT_DATA=(SERVICE_NAME = orcl)))"
    },
    "Date": "2018-08-28",
    "SeedDBEnabled": false,
    "Author": "Blog.Core"
```

# 3、生成自己的项目


具体请参考这个 wiki：[Temple-Nuget](https://github.com/anjoy8/Blog.Core/wiki/Temple-Nuget)

