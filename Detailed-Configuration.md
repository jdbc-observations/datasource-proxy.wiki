How to configure datasource-proxy.

- [Logging: jdbc call and query info](#setup_1)
- [Logging: jdbc statistics per web request](#setup_2)
- [Use multiple datasource](#setup_3)
- [Use multiple listeners](#setup_4)
- [Construct ProxyDataSource programmatically](#setup_5)
- [Use statistical information](#setup_6)
- [Clear statistical information at the end of the request](#setup_7)
- [Use spring bean name/id as datasource name](#setup_8)
- [Use custom tags](#setup_9)
- [Use JNDI](#setup_10)
- [Transform/Replace query statement and/or parameters](#setup_11)

---
<a name="setup_1"/>
# Logging: jdbc call and query info

Using Log4j or SLF4J, you can log query execution time and all database calls with real query parameters.

## setting
```xml
  <bean id="dataSource" class="net.ttddyy.dsproxy.support.ProxyDataSource">
    <property name="dataSource" ref="[ACTUAL DATASOURCE BEAN]"/>
    <property name="listener">
      <bean class="net.ttddyy.dsproxy.listener.CommonsQueryLoggingListener">
        <property name="logLevel" value="INFO"/> <!-- Default DEBUG -->
      </bean>
    </property>
  </bean>
```
_use "net.ttddyy.dsproxy.listener.SLF4JQueryLoggingListener"_ class for SLF4J

## log output
```
Time:2 Num:1 Query:{[select id, name from emp where id = ?][1]}
Time:1 Num:1 Query:{[insert into emp ( id, name ) values (?, ?);][2, bar]}
```
- Time : milliseconds to execute the database call
- Num : num of queries to the call. (batch statement will execute multiple queries at once)
- Query : query statement and parameters.
    When prepared statement is used, parameters bound to the query are displayed in subsequent brackets separated by comma.


---

<a name="setup_2"/>
# Logging: jdbc statistics per web request
log statistical data of all jdbc call during a http request-response lifecycle. (per datasource)

metrics:
- total database execution time
- number of database call
- number of queries per type(select, update, insert, delete, and other)

There are three types of support classes for each Log4j and SLF4J.
- [Servlet Filter](#setup_2_servlet-filter)
- [Servlet Request Listener](#setup_2_servlet-request-listener)
- [Spring HandlerInterceptor](#setup_2_spring-mvc)

Additionally, you can access this metrics information stored in thread local by:
```java
  QueryCountHolder.get("datasource_name");
```

## setting

common setting:
```xml
  <bean id="dataSource" class="net.ttddyy.dsproxy.support.ProxyDataSource">
    <property name="dataSource" ref="[ACTUAL DATASOURCE BEAN]"/>
    <property name="listener">
      <bean class="net.ttddyy.dsproxy.listener.DataSourceQueryCountListener"/>
    </property>
  </bean>
```
<a name="setup_2_servlet-filter"/>
### By Servlet Filter

web.xml
```xml
  <filter>
    <filter-name>queryCountFilter</filter-name>
    <filter-class>net.ttddyy.dsproxy.support.CommonsQueryCountLoggingFilter</filter-class>
    <init-param>  <!-- OPTIONAL -->
      <param-name>clearQueryCounter</param-name>
      <param-value>true</param-value>
    </init-param>
    <init-param>  <!-- OPTIONAL -->
      <param-name>logLevel</param-name>
      <param-value>INFO</param-value>
    </init-param>
  </filter>
```
_use "net.ttddyy.dsproxy.support.SLF4JQueryCountLoggingFilter"_ for SLF4J


<a name="setup_2_servlet-request-listener"/>
### By Servlet Request Listener

web.xml

```xml
  <context-param>  <!-- OPTIONAL -->
    <param-name>queryCountCommonsLogLevel</param-name>
    <param-value>INFO</param-value>
  </context-param>

  <listener>
    <listener-class>net.ttddyy.dsproxy.support.CommonsQueryCountLoggingRequestListener</listener-class>
  </listener>
```
_use "net.ttddyy.dsproxy.support.SLF4JQueryCountLoggingRequestListener"_ for SLF4J


<a name="setup_2_spring-mvc"/>
### By HandlerInterceptor (spring-mvc)

servlet-context.xml
```xml
  <bean id="urlMapping" class="org.springframework.web.servlet.handler.SimpleUrlHandlerMapping">
    <property name="urlMap">
      <map>
        <entry key="*" value-ref="someController"/>
      </map>
    </property>
    <property name="interceptors">
      <bean class="net.ttddyy.dsproxy.support.CommonsQueryCountLoggingHandlerInterceptor">
        <property name="clearQueryCounter" value="true"/> <!-- OPTIONAL -->
      </bean>
    </property>
  </bean>
```
_use "net.ttddyy.dsproxy.support.SLF4JQueryCountLoggingHandlerInterceptor"_ for SLF4J


## log output
```
ElapsedTime:12 Call:7 Query:7 (Select:3 Insert:2 Update:1 Delete:0 Other:1)
```
- ElapsedTime : total query execution time
- Call : number of database call
- Query : total number of queries and types

---

<a name="setup_3"/>
# Use multiple datasource

Set "dataSourceName" to each ProxyDataSource instance.

Statistics will be accumulated among same name ProxyDataSource instances.

## setting
```xml
  <bean id="dataSourceFoo" class="net.ttddyy.dsproxy.support.ProxyDataSource">
    <property name="dataSource" ref="[ACTUAL DATASOURCE BEAN]"/>
    <property name="dataSourceName" value="ds-foo"/>
    <property name="listener" ref="listener"/>
  </bean>

  <bean id="dataSourceBar" class="net.ttddyy.dsproxy.support.ProxyDataSource">
    <property name="dataSource" ref="[ANOTHER ACTUAL DATASOURCE BEAN]"/>
    <property name="dataSourceName" value="ds-bar"/>
    <property name="listener">
      <bean class="net.ttddyy.dsproxy.listener.DataSourceQueryCountListener"/>
    </property>
  </bean>
```

##log example
```
DataSource:ds-foo ElapsedTime:1 Call:1 Query:1 (Select:1 Insert:0 Update:0 Delete:0 Other:0)
DataSource:ds-bar ElapsedTime:12 Call:7 Query:7 (Select:3 Insert:2 Update:1 Delete:0 Other:1)
```

---


<a name="setup_4"/>
# Use multiple datasource

ChainListener implements QueryExecutionListener interface and delegates call to its child listeners.

## setting
```xml
  <bean id="dataSource" class="net.ttddyy.dsproxy.support.ProxyDataSource">
    <property name="dataSource" ref="[ACTUAL DATASOURCE BEAN]"/>
    <property name="listener" ref="listeners"/>
  </bean>

  <bean id="listeners" class="net.ttddyy.dsproxy.listener.ChainListener">
    <property name="listeners">
      <list>
        <bean class="net.ttddyy.dsproxy.listener.CommonsQueryLoggingListener"/>
        <bean class="net.ttddyy.dsproxy.listener.DataSourceQueryCountListener"/>
      </list>
    </property>
  </bean>
```

---


<a name="setup_5"/>
# Construct ProxyDataSource programmatically

"net.ttddyy.dsproxy.support.ProxyDataSource" is a POJO which implements "DataSource" interface.

## sample
```java
    // Retrieve real datasource such as looking up JNDI
    //   DataSource dataSource = (DataSource)((new InitialContext()).lookup("java:comp/env/ref/ds"));
    //

    // prepare multiple listeners
    CommonsQueryLoggingListener commonsQueryLoggingListener= new CommonsQueryLoggingListener();
    DataSourceQueryCountListener dataSourceQueryCountListener= new DataSourceQueryCountListener();

    // use ChainListener to execute multiple listeners
    ChainListener chainListener = new ChainListener();
    chainListener.addListener(commonsQueryLoggingListener);
    chainListener.addListener(dataSourceQueryCountListener);

    // craete proxy datasource
    ProxyDataSource proxyDS = new ProxyDataSource();
    proxyDS.setDataSource(dataSource);
    proxyDS.setListener(chainListener);
    proxyDS.setDataSourceName("MyDataSource");
```

---
<a name="setup_6"/>
# Use statistical information

## how to

jdbc statistics is stored in thread local variable. You can retrieve it by following method.

You may need to clean up thread local variable.

```java
QueryCountHolder.get()
```

---
<a name="setup_7"/>
# Clear statistical information at the end of the request

At the end of the request-response lifecycle, thread local statistics needs to be cleaned up since web container usually reuses thread. Without resetting thread local value, statistics information might be mixed up in future requests.

If "~QueryCountLogging~" classes are already configured to use, you don't need to add following configuration. "~QueryCountLogging~" classes clean up thread local variable by default.

## setting

To clean up statistics, you can use one of following classes.

- QueryCounterClearFilter (servlet-filter)
- QueryCounterClearHandlerInterceptor (spring-mvc)
- QueryCounterClearServletRequestListener (servlet-request-listener)

### QueryCounterClearFilter (servlet-filter)

web.xml

```xml
  <filter>
    <filter-name>queryCounterClearFilter</filter-name>
    <filter-class>net.ttddyy.dsproxy.support.QueryCounterClearFilter</filter-class>
  </filter>
  <filter-mapping>
    <filter-name>queryCounterClearFilter</filter-name>
    <servlet-name>....</servlet-name>
  </filter-mapping>
```

### QueryCounterClearHandlerInterceptor (spring-mvc)

servlet-context.xml

```xml
  <bean id="urlMapping" class="org.springframework.web.servlet.handler.SimpleUrlHandlerMapping">
    <property name="urlMap">
      <map>
        <entry key="*" value-ref="someController"/>
      </map>
    </property>
    <property name="interceptors">
      <bean class="net.ttddyy.dsproxy.support.QueryCounterClearHandlerInterceptor"/>
    </property>
  </bean>
```

### QueryCounterClearServletRequestListener (servlet-request-listener)

web.xml

```xml
  <listener>
    <listener-class>net.ttddyy.dsproxy.support.QueryCounterClearServletRequestListener</listener-class>
  </listener>
```

---

<a name="setup_8"/>
# Use spring bean name/id as datasource name

Use BeanNameProxyDataSource class. This class implements "org.springframework.beans.factory.BeanNameAware" interface and uses bean name/id to its datasourceName unless explicitly dataSourceName is specified.

## setting

```xml
  <bean id="dataSourceProxy" class="net.ttddyy.dsproxy.support.BeanNameProxyDataSource">
    <property name="dataSource" ref="[ACTUAL DATASOURCE BEAN]"/>
    <property name="listener" ref="listeners"/>
  </bean>
```

## log sample

```sql
 DataSource:dataSourceProxy ElapsedTime:12 Call:7 Query:7 (Select:3 Insert:2 Update:1 Delete:0 Other:1)
```

---

<a name="setup_9"/>
# Use custom tags

taglibs to display statistics data in jsp.

Declare custom tag:

```jsp
<%@ taglib prefix="dsp" uri="http://www.ttddyy.net/dsproxy/tags" %>
```

When datasource is not specfied, total number of each datasource will be displayed.

```jsp
 <dsp:metrics metric="select"/>
 <dsp:metrics metric="update"/>
 <dsp:metrics metric="insert"/>
 <dsp:metrics metric="delete"/>
 <dsp:metrics metric="other"/>
 <dsp:metrics metric="total"/>
 <dsp:metrics metric="call"/>
 <dsp:metrics metric="failure"/>
 <dsp:metrics metric="elapsedTime"/>
```

Specific datasource

```jsp
 <dsp:metrics metric="select" dataSource="FOO"/>
 <dsp:metrics metric="update" dataSource="FOO"/>
 <dsp:metrics metric="insert" dataSource="FOO"/>
 <dsp:metrics metric="delete" dataSource="FOO"/>
 <dsp:metrics metric="other" dataSource="FOO"/>
 <dsp:metrics metric="total" dataSource="FOO"/>
 <dsp:metrics metric="call" dataSource="FOO"/>
 <dsp:metrics metric="failure" dataSource="FOO"/>
 <dsp:metrics metric="elapsedTime" dataSource="FOO"/>
```

---

<a name="setup_10"/>
# Use JNDI

JNDI supports classes:

- net.ttddyy.dsproxy.support.jndi.JndiProxyDataSource
- net.ttddyy.dsproxy.support.jndi.JndiProxyDataSourceFactory

---

<a name="setup_11"/>
# Transform/Replace query statement and/or parameters

This feature is available since version 1.2.

- For transforming query statement, implement _"net.ttddyy.dsproxy.transform.QueryTransformer"_ interface.
- For transforming query parameters, implement _"net.ttddyy.dsproxy.transform.ParameterTransformer"_ interface.

## setting example
```xml
<bean id="dataSource" class="net.ttddyy.dsproxy.support.ProxyDataSource">
  <property name="dataSource" ref="[ACTUAL DATASOURCE BEAN]"/>
  <property name="interceptorHolder" ref="interceptorHolder"/>
</bean>

<bean id="interceptorHolder" class="net.ttddyy.dsproxy.proxy.InterceptorHolder">
  <property name="queryTransformer" ref="[YOUR QUERY TRANSFORMER IMPL BEAN]"/>  <!-- optional -->
  <property name="parameterTransformer" ref="[YOUR QUERY PARAMETER TRANSFORMER IMPL BEAN]"/>  <!-- optional -->
  <property name="listener" ref="[YOUR QUERY-EXECUTION-LISTENER IMPL BEAN]"/>  <!-- optional -->
</bean>
```


---
