# 源码分析 

首先, 需要明确一点, SpringBoot是基于Spring 4+的版本(SpringBoot 2.0基于Spring 5+版本, 需要JDK8). 本身并没有太多新鲜的东西, 而是Spring里面概念. 比如基于注解的Bean加载, 装配, 资源加载等等(@Configuration, @Bean, @ImportResource,@PropertySource )

![spring-boot-starter jar包依赖](attachment/img/spring-boot-hello.png)

从上图spring-boot-starter jar包依赖关系我们可以看出:
- spring-boot-starter主要依赖spring-boot(包括spring-core,spring-context等spring核心包),spring-boot-autoconfigure(这个是关键, 里面有很多默认bean创建的配置类),snakeyaml(springBoot支持yaml配置,对yaml文件解析用)和spring-boot-starter-logging(日志配置)

- spring-boot-web-starter 除了依赖spring-boot-starter外, 还主要依赖hibernate-validator(JSR 303 请求参数校验),spring-boot-starter-json(json处理类. 主要应该用于response json数据返回),spring-webmvc,spring-boot-starter-tomcat(默认使用tomcat作为Servlet容器)

### springBoot启动源码分析
[spring boot容器启动详解](https://www.cnblogs.com/dennyzhangdd/p/8028950.html "spring boot容器启动详解")  

上面这篇网文分析的很到位, 这里不再赘述了. 需要注意的几点是:
1. `META-INF/spring.factories`文件对于扩展点的定义. **<font color='red'>这个文件比较有趣, 并不是严格的定义接口及其实现类. 另外还有些注解及其适用类,典型的比如: `org.springframework.boot.autoconfigure.EnableAutoConfiguration`</font>**

2. springBoot启动过程中的几个发布事件

3. 对spring-boot-autoconfigure的解析, 这个绝对是精髓. 也是springBoot为什么能用很少的代码来完成一个基本的应用. 其默认会加载这些配置类并创建出默认的Bean

4. 容器refresh结束后的runner(ApplicationRunner和CommandLineRunner),可用于做些数据初始化的操作

### 基于注解的Bean加载和装配
严格的说, 这部分内容不属于SpringBoot,而是Spring的内容. 网上有比较详细的分析, 我就借鉴一下了.

[spring容器注解刷新](https://blog.csdn.net/jin5203344/article/details/78590111 "spring容器注解刷新") 

### spring-boot-web-starter之embeded tomcat源码分析
下面为网上找到的一篇关于内嵌tomcat的源码分析, springBoot2.0和1.x存在一定的差别, 但基本原理应该是相同的
[springboot内嵌tomcat分析(1.x版本)](https://blog.csdn.net/liaokailin/article/details/52269786 "springboot内嵌tomcat分析(1.x版本)") 