
## 定义数据源的AOP切面

定义数据源的AOP切面，通过该Dao的方法名判断是应该走读库还是写库。

### DynamicDataSourceAspect.java

```java
package com.test.dlab.aop.core;

import org.apache.commons.lang3.StringUtils;
import org.apache.log4j.Logger;
import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.Aspect;

@Aspect
public class DynamicDataSourceAspect
{

    Logger log = Logger.getLogger(DynamicDataSourceAspect.class);
    
    private static final String[] slaveMethodPrefixList = new String[]
            { "quer", "find", "get", "check", "sum", "list", "is", "count", "load" };
    
    public void pointCut()
    {

    }

    public void before(JoinPoint jp)
    {
        String methodName = jp.getSignature().getName();
        
        log.info("当前方法名为 | MethodName: " + methodName);
        
        // dao方法查询走从库
        if(StringUtils.startsWithAny(methodName, slaveMethodPrefixList))
        //if (methodName.startsWith("query") || methodName.startsWith("get") || methodName.startsWith("count") || methodName.startsWith("list"))
        {
            log.info("设置sessionFactory：" + SqlSessionContentHolder.SESSION_FACTORY_SLAVE);
            SqlSessionContentHolder.setContextType(SqlSessionContentHolder.SESSION_FACTORY_SLAVE);
        }
        else
        {
            log.info("设置sessionFactory：" + SqlSessionContentHolder.SESSION_FACTORY_MASTER);
            SqlSessionContentHolder.setContextType(SqlSessionContentHolder.SESSION_FACTORY_MASTER);
        }
    }
}
```


## 修改配置文件

### 配置db.properties

在db.properties配置文件中增加主库和从库的信息，这里master为主库，slave为从库，具体内容如下：

```xml
jdbc.master.driver=com.mysql.jdbc.Driver
jdbc.master.url=jdbc:mysql://10.88.184.156:3306/resource_manage?useUnicode=true&characterEncoding=utf8&allowMultiQueries=true
jdbc.master.username=root
jdbc.master.password=test

jdbc.slave01.driver=com.mysql.jdbc.Driver
jdbc.slave01.url=jdbc:mysql://127.0.0.1:3306/resource_manage?useUnicode=true&characterEncoding=utf8&allowMultiQueries=true
jdbc.slave01.username=root
jdbc.slave01.password=123456
```


### 添加主从数据库连接池

修改applicationContext.xml，masterDataSource和slaveDataSource。

```xml
<!-- 主从数据库配置  part1 start -->
<!-- 配置连接池 -->
<bean id="masterDataSource" class="com.mchange.v2.c3p0.ComboPooledDataSource" destroy-method="close">
    <!-- 数据库驱动 -->
    <property name="driverClass" value="${jdbc.master.driver}" />
    <!-- 相应驱动的jdbcUrl -->
    <property name="jdbcUrl" value="${jdbc.master.url}" />
    <!-- 数据库的用户名 -->
    <property name="user" value="${jdbc.master.username}" />
    <!-- 数据库的密码 -->
    <property name="password" value="${jdbc.master.password}" />
    
    <!--初始化时获取三个连接，取值应在minPoolSize与maxPoolSize之间。Default: 3 -->
    <property name="initialPoolSize" value="${jdbc.initialPoolSize}"/>
    <!--连接池中保留的最大连接数。Default: 15 -->
    <property name="maxPoolSize" value="${jdbc.maxPoolSize}"/>
    <!--连接池中保留的最小连接数。 -->
    <property name="minPoolSize" value="${jdbc.minPoolSize}"/>
    <!--最大空闲时间,1800秒内未使用则连接被丢弃。若为0则永不丢弃。Default: 0 -->
    <property name="maxIdleTime" value="${jdbc.maxIdleTime}" />
    <!--当连接池中的连接耗尽的时候c3p0一次同时获取的连接数。Default: 3 -->
    <property name="acquireIncrement" value="${jdbc.acquireIncrement}" />
    <!--每0秒检查所有连接池中的空闲连接。Default: 0 -->
    <property name="idleConnectionTestPeriod" value="${jdbc.idleConnectionTestPeriod}" />
    <!--定义在从数据库获取新连接失败后重复尝试的次数。Default: 30 -->
    <property name="acquireRetryAttempts" value="${jdbc.acquireRetryAttempts}" />
    <!--如果设为true那么在取得连接的同时将校验连接的有效性。Default: false -->
    <property name="testConnectionOnCheckin" value="true"/>
    <property name="preferredTestQuery" value="SELECT CURRENT_DATE"/>
</bean>
<!-- 配置连接池 -->
<bean id="slaveDataSource" class="com.mchange.v2.c3p0.ComboPooledDataSource"  destroy-method="close">
    <!-- 数据库驱动 -->
    <property name="driverClass" value="${jdbc.slave01.driver}" />
    <!-- 相应驱动的jdbcUrl -->
    <property name="jdbcUrl" value="${jdbc.slave01.url}" />
    <!-- 数据库的用户名 -->
    <property name="user" value="${jdbc.slave01.username}" />
    <!-- 数据库的密码 -->
    <property name="password" value="${jdbc.slave01.password}" />
    
    <!--初始化时获取三个连接，取值应在minPoolSize与maxPoolSize之间。Default: 3 -->
    <property name="initialPoolSize" value="${jdbc.initialPoolSize}"/>
    <!--连接池中保留的最大连接数。Default: 15 -->
    <property name="maxPoolSize" value="${jdbc.maxPoolSize}"/>
    <!--连接池中保留的最小连接数。 -->
    <property name="minPoolSize" value="${jdbc.minPoolSize}"/>
    <!--最大空闲时间,1800秒内未使用则连接被丢弃。若为0则永不丢弃。Default: 0 -->
    <property name="maxIdleTime" value="${jdbc.maxIdleTime}" />
    <!--当连接池中的连接耗尽的时候c3p0一次同时获取的连接数。Default: 3 -->
    <property name="acquireIncrement" value="${jdbc.acquireIncrement}" />
    <!--每0秒检查所有连接池中的空闲连接。Default: 0 -->
    <property name="idleConnectionTestPeriod" value="${jdbc.idleConnectionTestPeriod}" />
    <!--定义在从数据库获取新连接失败后重复尝试的次数。Default: 30 -->
    <property name="acquireRetryAttempts" value="${jdbc.acquireRetryAttempts}" />
    <!--如果设为true那么在取得连接的同时将校验连接的有效性。Default: false -->
    <property name="testConnectionOnCheckin" value="true"/>
    <property name="preferredTestQuery" value="SELECT CURRENT_DATE"/>
</bean>
<!-- 主从数据库配置 part1 end -->
```

### 配置两个sessionFactory

两个sessionFactory内容大致一样，唯一不同的就是dataSource数据源。

```xml
<!-- 配置 mybatis 的 sqlsession 的工厂 ， 设置mapper location-->
<bean id="masterSqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">  
    <property name="configLocation" value="classpath:config/mybatis.xml" />  
    <property name="dataSource" ref="masterDataSource" />  
    
    <property name="mapperLocations">
        <list>
            <value>classpath:com/test/dlab/mappers/***/*Mapper.xml</value>
            <value>classpath:com/test/dlab/mappers/***/***/*Mapper.xml</value>
        </list>
    </property>
    <property name="typeAliasesPackage" value="com.test.dlab.entity" />
    <!-- PageHelper 分页插件 -->
    <property name="plugins">
        <array>
          <bean class="com.github.pagehelper.PageHelper">
            <property name="properties">
              <value>
                dialect=mysql
                pageSizeZero=true
                reasonable=false
                <!-- supportMethodsArguments=false -->
                returnPageInfo=always 
              </value>
            </property>
          </bean>
        </array>            
    </property>
</bean>  

<bean id="slaveSqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">  
    <property name="configLocation" value="classpath:config/mybatis.xml" />  
    <property name="dataSource" ref="slaveDataSource" />  
    
    <property name="mapperLocations">
        <list>
            <value>classpath:com/test/dlab/mappers/***/*Mapper.xml</value>
            <value>classpath:com/test/dlab/mappers/***/***/*Mapper.xml</value>
        </list>
    </property>
    <property name="typeAliasesPackage" value="com.test.dlab.entity" />
    <!-- PageHelper 分页插件 -->
    <property name="plugins">
        <array>
          <bean class="com.github.pagehelper.PageHelper">
            <property name="properties">
              <value>
                dialect=mysql
                pageSizeZero=true
                reasonable=false
                <!-- supportMethodsArguments=false -->
                returnPageInfo=always 
              </value>
            </property>
          </bean>
        </array>            
    </property>
</bean>  
    
<!-- 两个SqlSessionFactory使用同一个SqlSessionTemplate配置 -->
<bean id="MasterAndSlaveSqlSessionTemplate" class="com.test.dlab.aop.core.DynamicSqlSessionTemplate">
    <constructor-arg index="0" ref="masterSqlSessionFactory" />
    <property name="targetSqlSessionFactorys">
        <map>  
            <entry value-ref="masterSqlSessionFactory" key="master"/>  
            <entry value-ref="slaveSqlSessionFactory" key="slave"/>  
        </map>  
    </property>
</bean>
```


### 配置mapper

这里采用sqlSessionTemplateBeanName进行mapper的配置，与之前sqlSessionFactoryBeanName有点区别。

```xml
 <!-- 一次性配置所有Mapper,替代MapperScannerConfigurer,指定要扫描包： 多个包用逗号隔开   -->
<bean class="org.mybatis.spring.mapper.MapperScannerConfigurer">
    <property name="basePackage" value="com.test.dlab.dao" />
    <property name="sqlSessionTemplateBeanName" value="MasterAndSlaveSqlSessionTemplate" />
</bean>
```


### 引入jta/atomikos实现分布式事务管理

由于Service层的事务不能更改，所以当我们引入多个库的时候，需要引入atomikos来进行分布式事务管理。

首先引入以下六个jar包

- atomikos-util-4.0.4.jar
- jta-1.1.jar 
- transactions-4.0.4.jar
- transactions-api-4.0.4.jar
- transactions-jdbc-4.0.4.jar
- transactions-jta-4.0.4.jar

然后配置全局的事务管理，并声明注解事务即可。

```java
<!-- 配置事务管理器bean -->
<bean id="atomikosTransactionManager" class="com.atomikos.icatch.jta.UserTransactionManager" init-method="init" destroy-method="close">  
    <property name="forceShutdown">  
        <value>true</value>  
    </property>  
</bean>  

<bean id="atomikosUserTransaction" class="com.atomikos.icatch.jta.UserTransactionImp">  
    <property name="transactionTimeout" value="300" />  
</bean>  
<!-- spring 事务管理器 -->    
<bean id="springTransactionManager" class="org.springframework.transaction.jta.JtaTransactionManager">  
    <property name="transactionManager" ref="atomikosTransactionManager" />  
    <property name="userTransaction" ref="atomikosUserTransaction" />  
    <!-- 必须设置，否则程序出现异常 JtaTransactionManager does not support custom isolation levels by default -->  
    <property name="allowCustomIsolationLevels" value="true"/>   
</bean>  
<!-- 声明注解事务 -->
<tx:annotation-driven transaction-manager="springTransactionManager"/>
```
    

### 配置事务属性

```xml
<!-- 配置事务属性 -->
<tx:advice id="txAdvice" transaction-manager="springTransactionManager">
    <tx:attributes>
        <!-- 增删改查方法  配置事务 -->        
        <tx:method name="save*" propagation="REQUIRED" rollback-for="java.lang.Exception"/>
        <tx:method name="add*" propagation="REQUIRED" rollback-for="java.lang.Exception"/>
        <tx:method name="create*" propagation="REQUIRED" rollback-for="java.lang.Exception"/>
        <tx:method name="insert*" propagation="REQUIRED" rollback-for="java.lang.Exception"/>
        <tx:method name="update*" propagation="REQUIRED" rollback-for="java.lang.Exception"/>
        <tx:method name="merge*" propagation="REQUIRED" rollback-for="java.lang.Exception"/>
        <tx:method name="del*" propagation="REQUIRED" rollback-for="java.lang.Exception"/>
        <tx:method name="remove*" propagation="REQUIRED" rollback-for="java.lang.Exception"/>
        <tx:method name="put*" propagation="REQUIRED" rollback-for="java.lang.Exception"/>
        <tx:method name="use*" propagation="REQUIRED" rollback-for="java.lang.Exception"/>
        <tx:method name="batch*" propagation="REQUIRED" rollback-for="java.lang.Exception"/>
        <tx:method name="bind*" propagation="REQUIRED" rollback-for="java.lang.Exception"/> 

        <!-- 查询方法 配置只读属性 -->
        <tx:method name="get*" propagation="REQUIRED" read-only="true"/>
        <tx:method name="count*" propagation="REQUIRED" read-only="true" />
        <tx:method name="find*" propagation="REQUIRED" read-only="true" />
        <tx:method name="list*" propagation="REQUIRED" read-only="true" />    
        <tx:method name="*" propagation="REQUIRED" />    
    </tx:attributes>    
</tx:advice>   

```

### 配置事务切面

为了让之前配置的Aspect作用域Dao方法上，我们需要在Dao层面加入一些配置，使数据源分库功能作用于Dao方法上，实现动态的读写分离。

```xml
<!-- 配置数据库注解aop -->
<!--     <bean id="dynamicDataSourceAspect" class="com.test.dlab.aop.spring.DynamicDataSourceAspect" />
<bean class="com.test.dlab.aop.aspect.DataSourceAspect2" id="dynamicDataSourceAspect" /> -->

<bean class="com.test.dlab.aop.core.DynamicDataSourceAspect" id="dynamicDataSourceAspect" />
<aop:config >
    <aop:pointcut id="txPointcut" expression="execution(* com.test.dlab.service..*.*(..))" />
    <aop:advisor advice-ref="txAdvice" pointcut-ref="txPointcut"/>
    
    <!-- 将切面应用到自定义的切面处理器上，-9999保证该切面优先级最高执行 -->
     <aop:aspect ref="dynamicDataSourceAspect" order="-9999">
        <aop:pointcut id="tx" expression="execution(* com.test.dlab.dao..*.*(..))"/>
        <aop:before method="before" pointcut-ref="tx" />
    </aop:aspect> 
</aop:config>   
```

OK，启动项目，访问一切ok！


## 参考文献

1. [关于Spring3 + Mybatis3整合时，多数据源动态切换的问题](http://blog.csdn.net/zl3450341/article/details/20150687)
2. [Spring + Mybatis 项目实现动态切换数据源](https://www.cnblogs.com/FlyHeLanMan/p/6744171.html)