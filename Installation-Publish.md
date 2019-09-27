1、首先下载下来，目前主分支是netcore 2.2 ,下载指定SDK，F6 编译，是否成功，然后 F5 运行，是否正常加载 localhost:8081。

2、生成自己的数据库，过程省略，看这个Wiki [快速运行 ⚡](https://github.com/anjoy8/Blog.Core/wiki/Installation-Guide)。

3、打包发布，可以参考博客园文章 [多环境部署](https://www.cnblogs.com/laozhang-is-phi/p/beautifulPublish-mostBugs.html)。

4、如果部署失败，这里有几个注意点：
   * 缺少 Repository.dll 和 Service.dll ，手动拷贝，或者将这两层的输出路径指定到 api 层，然后再把dll文件，右键属性，始终复制；
   * 缺少 blog.core.xml 和 blog.core.model.xml 的swagger文档，自行找到手动拷贝，或者始终复制；
   * 没有安装指定版本的 Host 托管，所以找不到对应的 V2 模块；
   * 没有安装指定的 Runtime ，所以运行不起来。