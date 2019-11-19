# Jsp:动态网页

是否随着时间、地点、用户操作的改变而改变

静态：

动态：（百度天气）

动态网页 需要使用到 服务端语言（Jsp）

架构

Client Server

（CS）不足：

1.软全部软件都必须升级；

2.维护麻烦：需要维护每一台 客户端软件；

3.每一台客户端 都需要安装 客户端软件；

BS:Broswer Server

客户端可以 通过网页 直接访问服务端

服务端（Tomcat）

Tomcat解压后目录：

bin：可执行文件(startup.bat  shutdown.bat)

conf:配置文件（server.xml）

lib:tomcat依赖的jar文件

log：日志文件（记录出错信息）

temp:临时文件

webapps:可执行项目（将开发的项目放在此目录中）

work:存放由jsp-> 翻译成的java文件-> 以及编辑成class文件

4.配置tomcat

> 配置java home  classpath path

> 配置 catalina home

tomcat端口号默认8080（常见，冲突，8888）；

修改端口号：

（问题1!!!!!!!!!!）

常见错误：

404：资源不存在

500：服务器内部错误（代码有误）

403：权限不足（如果访问a目录，但是a目录设置不可见）

200：一切正常

300/303:页面重定向（跳转）










