* log all queries using commons-logging(debug level)
* log query summary information at the end of each http request,
* clear query statistics information at end of each http request

## web.xml

```xml
  <filter>
    <filter-name>queryCountFilter</filter-name>
    <filter-class>net.ttddyy.dsproxy.support.CommonsQueryCountLoggingFilter</filter-class>
  </filter>

  <filter-mapping>
   <filter-name>queryCountFilter</filter-name>
   <url-pattern>*</url-pattern>
  </filter-mapping>
```


## applicationContext.xml

```xml
  <bean id="dataSource" class="net.ttddyy.dsproxy.support.BeanNameProxyDataSource">
    <property name="dataSource" ref="[ACTUAL_DATASOURCE_BEAN]"/>
    <property name="listener" ref="listeners"/>
  </bean>

  <bean id="listeners" class="net.ttddyy.dsproxy.listener.ChainListener">
    <property name="listeners">
      <list>
        <bean class="net.ttddyy.dsproxy.listener.CommonsQueryLoggingListener" />
        <bean class="net.ttddyy.dsproxy.listener.DataSourceQueryCountListener"/>
      </list>
    </property>
  </bean>
```

## taglib (optional)

```jsp
<%@ taglib prefix="dsp" uri="http://www.ttddyy.net/dsproxy/tags" %>
```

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

For specific datasource

```jsp
<dsp:metrics metric="select" dataSource="foo"/>
<dsp:metrics metric="elapsedTime" dataSource="bar"/>
```

*[>> more configurations](https://github.com/ttddyy/datasource-proxy/wiki/Detailed-Configuration)*
