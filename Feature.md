- [logging support](#feature_1)
- [collect query metrics](#feature_2)
- [web application support](#feature_3)
- [spring-framework friendly](#feature_4)
- [inject custom logic before/after query execution](#feature_5)
- [query and parameter replacement (since 1.2)](#feature_6)

---
<a name="feature_1"/>
## logging support

provides logging listener classes for Commons Logging and SLF4J.

logs running query info(per query) and statistic data.

**Query Info Logging**
```
Time:2 Num:1 Query:{[select id, name from emp where id = ?][1]}
Time:1 Num:1 Query:{[insert into emp ( id, name ) values (?, ?);][2, bar]}
```

**JDBC call statistic Logging**
```
DataSource:MyDatasourceFoo ElapsedTime:13 Call:7 Query:7 (Select:3 Insert:2 Update:1 Delete:0 Other:1)
DataSource:MyDatasourceBar ElapsedTime:1 Call:1 Query:1 (Select:1 Insert:0 Update:0 Delete:0 Other:0)
```

---
<a name="feature_2"/>
## collect query metrics

provides query execution and statistic metrics:

Query info per execution:
- query and parameters (all parameters for batch statement)
- execution time
- num of parameter set

Statistical info per request:
- total query time
- num of database calls
- num of queries


In code, you can access this metrics stored in thread local:
```java
  QueryCountHolder.get("datasource_name");
```

---
<a name="feature_3"/>
## web application support


---
<a name="feature_4"/>
## spring-framework friendly

POJO based architecture.  
Support spring 2.5.x above. (works with 3.2.x)

spring-framework supported classes:
- net.ttddyy.dsproxy.support.BeanNameProxyDataSource
- net.ttddyy.dsproxy.support.DataSourceProxyNativeJdbcExtractor
- net.ttddyy.dsproxy.support.ProxyConnectionAdvice (AOP)

spring-mvc:
- net.ttddyy.dsproxy.support.CommonsQueryCountLoggingHandlerInterceptor
- net.ttddyy.dsproxy.support.QueryCounterClearHandlerInterceptor
- net.ttddyy.dsproxy.support.SLF4JQueryCountLoggingHandlerInterceptor

---
<a name="feature_5"/>
## inject custom logic before/after query execution


---
<a name="feature_6"/>
## query and parameter replacement (since 1.2)

Since version 1.2, **QueryTransformer** and **ParameterTransformer** allows you to modify executing query statement and/or parameters.
They can be injected to the ProxyDataSource.

- _"net.ttddyy.dsproxy.transform.QueryTransformer"_ interface
- _"net.ttddyy.dsproxy.transform.ParameterTransformer"_ interface

_[>> Please reference sample configuration.][replacement-config]_

---
[replacement-config]: https://github.com/ttddyy/datasource-proxy/wiki/Detailed-Configuration#wiki-setup_11