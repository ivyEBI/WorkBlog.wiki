1
If you want to use the package in another package like dependency, delete the following in the pom file in the library pom.xml:

<plugin>

<groupId>org.springframework.boot</groupId>

<artifactId>spring-boot-maven-plugin</artifactId>

</plugin>

2 
For the jpa
fetchType.EAGER - All to-one relationship
get all elements of a relationship when selecting the root entity
fetchType.LAZY - All to-many relationship

3 @** tips
1 Circuit Breaker
You will build a micro service application that uses the Circuit Breaker pattern to gracefully degrade functionality when a method call fails. User of the Circuit Breaker pattern can allow a micro service to continue operating when a related service fails, preventing the failure from cascading and giving the failing service time to recover. 

2 Hystrix
在微服务架构中，微服务之间通过网络进行通信，存在相互依赖，当其中一个服务不可用时，有可能会造成雪崩效应。要防止这样的情况，必须要有容错机制来保护服务。 Hystrix是Netflix开源的一个延迟和容错库，它主要实现了以下几点：
包裹请求 使用HystrixCommand（或HystrixObservableCommand）包裹对依赖的调用逻辑，每个命令在独立线程中执行。
跳闸机制 当某服务的错误率超过一定阈值时，Hystrix可以自动或手动跳闸，停止请求该服务一段时间。
资源隔离 Hystrix为每个依赖都维护了一个小型的线程池（或信号量），如果该线程池已满，发往该依赖的请求就被立即拒绝。
监控 Hystrix可以近乎实时地监控运行指标和配置的变化。
回退机制 当请求失败、超时、被拒绝，或者当断路器打开时，执行回退逻辑。
自我修复 当断路器打开一段时间后，会自动进入“半打开”状态，允许一个请求访问依赖的服务，如果该请求成功，则关闭断路器，否则继续保持打开状态。


spring cloud 中 discovery service 有许多种实现（eureka, consul, zookeeper）
@EnableDiscoverClient 基于 spring-cloud-commons @enableEurekaClient 基于spring-cloud-netflix. 如果选用的注册中心是eureka， 用@enableeurekaclient， 如果用其他的注册中心， 用@enableDiscoveryClient.


Swagger 可以在不写单元测试的情况下生成在线的api页面， 并且可以直接在页面进行api调试。

lomok： 减少代码量， 使代码更佳整洁清晰
@getter, @Setter: if it is public level, put it at the top of class
                              Or @getter(AccessLevel.Public)
                                    @Setter(AccessLevel.private)

@AllArgsContructor
@NoArgsConstructor
@RequiredArgsConstructor
@ToString
@EqualsAndHashCode




@transcational
Only for public method
抛出异常的时候，自动滚回，数据不会插入到数据库。


@hystrixCommand 
此注解表示此方法是hystrix方法， 其中fallbackmethod定义回退方法的名称。


@RestController
返回json = @responsebody @controller

@RequestMapping 注解可以在控制器类的级别或者方法的级别上使用。
@responsebody 注解后，直接返回json数据。
@requestbody注解后，将请求体写入某个对象。

Spring kafka 分布式消息系统。 

spring cloud中discovery service有许多种实现（eureka、consul、zookeeper等等），@EnableDiscoveryClient基于spring-cloud-commons, @EnableEurekaClient基于spring-cloud-netflix。
其实用更简单的话来说，就是如果选用的注册中心是eureka，那么就推荐@EnableEurekaClient，如果是其他的注册中心，那么推荐使用@EnableDiscoveryClient。

Cache 接口为缓存的组件规范定义，包含缓存的各种操作集合。cache接口下spring提供了各种xxxcache的实现， 如rediscache，ehcachecache， concurrentmapcache。 每次调用需要缓存功能的方法时，spring会检查指定参数的指定目标方法是否已经被调用过，如果有就直接从缓存中获取方法调用后的结果，如果没有就调用方法并缓存结果后返回给用户。下次调用直接从缓存中获取。使用spring缓存抽象时我们需要关注以下两点。1确定方法需要被缓存以及他们的缓存策略。2从缓存中读取之前缓存存储的数据。 

@enableWebSecurity 注解激活了@Import注解中包含的配置类。 @import是spring boot提供的用于引入外部的配置的注解。

@enableCaching 
会触发一个post processor， 这会扫描每一个spring bean，查看是否已经存在注解对应的缓存，如果找到了，就会自动创建一个代理拦截方法调用，使用缓存的bean执行处理。

@loadBalanced 
is to modify @resttemplate的，让其拥有负载均衡的能力。