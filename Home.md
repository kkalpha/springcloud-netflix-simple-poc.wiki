# tag 'v1-eureka-service-ribbon'
包含最简单的 eureka service 提供服务注册， 一个服务提供者，和一个服务消费者，用到了eureka 和ribbon。
## 1，启动两个服务注册
* java -jar service-discovery-eureka.jar ----spring.profiles.active=s1
* java -jar service-discovery-eureka.jar ----spring.profiles.active=s2
## 2, 启动两个服务提供者
* java -jar service-provider-eureka.jar ----spring.profiles.active=s1
* java -jar service-provider-eureka.jar ----spring.profiles.active=s2
## 3，启动服务消费者
* java -jar service-consumer-ribbon.jar

-------------------------------------------------------
# tag 'v1-eureka-service-ribbon-hystrix'
