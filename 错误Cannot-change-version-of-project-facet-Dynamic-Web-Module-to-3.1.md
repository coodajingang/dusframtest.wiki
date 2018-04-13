错误Cannot change version of project facet Dynamic Web Module to 3.1 

下载导入dusframework-web工程， 启动，但是spring mvc 未正常加载， 后查看原因， 发现当前使用的servlet是2.3  ；

在项目右键属性的Project facts中把Dynamci Web Module设置为3.1，如果报错则直接修改项目文件：工程.settings目录下的org.eclipse.wst.common.project.facet.core.xml，同时把web.xml开头设置为：

    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_3_1.xsd">
然后执行项目右键Maven的Update Project...。