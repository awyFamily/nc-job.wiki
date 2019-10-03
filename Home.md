Welcome to the nc-job wiki!
当前项目为业余时间开发，基于开源框架xxl-job的思路（膜拜大佬），实现基于SpringCloud,服务注册中心进行任务调度的思路。
想要了解分布式调度更多的信息请关注： https://github.com/xuxueli/xxl-job

一、分布式任务管理中心部署：
1.新建数据库ncjob，执行初始化文件（resource/init/init.sql）
2.如果是基于eurake,则在pom文件中引用eurake client依赖，yml加入eurake配置【nacos同理】
3.更改yml文件中数据库配置信息
4.运行启动类
5.添加测试任务（需要先启动example项目）
6.立即执行测试
执行测试类，或请求url:  localhost:9999/jobInfo/running/1
响应：被立即执行了

7.日志记录



二、执行器任务快速开始：

详细说明:https://blog.csdn.net/qq_36669747/article/details/102031571