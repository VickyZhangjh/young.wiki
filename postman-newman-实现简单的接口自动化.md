
newman 是一个nodejs写的命令行工具，用于执行postman的collection

1、安装postman 客户端，配置好环境变量

2、安装nodejs，配置好环境变量

3、在nodejs控制台 ，下载插件newman

命令：npm install -g newman

查看是否安装成功：newman -v

安装reporters包：npm install -r reporter

4、执行

先从postman导出环境和脚本

批量执行collection ：run newman run E:\postmanApiColl\企业版api.postman_collection.json

输出报告：newman run E:\postmanApiColl\\企业版api.postman_collection.json -r html, --reporter-html-export E:/postmanApiColl/result.html

5、总结：
postman做接口测试的利器，但如何在项目中发挥效率性作用呢？项目中有些接口是无需关联的接口，但是每次单个执行效率太慢，如果用jmeter确实是一个方法，但是在接口测试阶段一般都是用postman作为接口测试的必要工具和手段，如果在用jmeter做一遍不是更麻烦么，开发主要用的工具只有postman啊，所以当项目中有大量无关联性接口如list，详情接口，添加，提交等这样的接口时，最好的方式就是打包起来，用一条命令执行时最简便的。