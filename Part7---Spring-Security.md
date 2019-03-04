# 코드로배우는 스프링 웹 프로젝트 (개정판) 시큐리티 적용 순서

1. pom.xml에서 시큐리티 관련 디펜던시 추가
```
    <dependency>
	<groupId>org.springframework.security</groupId>
	<artifactId>spring-security-web</artifactId>
	<version>5.0.6.RELEASE</version>
    </dependency>
-------------------------------------------------------
    <dependency>
	<groupId>org.springframework.security</groupId>
	<artifactId>spring-security-config</artifactId>
	<version>5.0.6.RELEASE</version>
    </dependency>
-------------------------------------------------------
    <dependency>
	<groupId>org.springframework.security</groupId>
	<artifactId>spring-security-core</artifactId>
	<version>5.0.6.RELEASE</version>
    </dependency>
-------------------------------------------------------

<!-- https://mvnrepository.com/artifact/org.springframework.security/spring-security-taglibs -->
    <dependency>
	<groupId>org.springframework.security</groupId>
	<artifactId>spring-security-taglibs</artifactId>
	<version>5.0.6.RELEASE</version>
    </dependency>
-------------------------------------------------------
```



2. security-context.xml 생성 (파일 생성시 xml 파일 대신 Spring Bean Configuration File 선택 후 생성하면 더 편하게 xml로 사용가능
 * 생성 후 Namespaces 에서 security 항목 체크
   - XML을 이용하여 스프링 시큐리티 설정할 때에는 STS 5.0 버전에서 에러가 발생한다. (4.2버전까지는 허용)
     따라서 beans 속성 수정 필요! 

```     
     (as-is)   
     xmlns:security="http://www.springframework.org/schema/security"
     xsi:schemaLocation="http://www.springframework.org/schema/security
     http://www.springframework.org/schema/security/spring-security-5.0.xsd
     http://www.springframework.org/schema/beans
     http://www.springframework.org/schema/beans/spring-beans.xsd"
```     

```xml
     (to-be)
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:security="http://www.springframework.org/schema/security"
	xsi:schemaLocation="http://www.springframework.org/schema/security 
						http://www.springframework.org/schema/security/spring-security.xsd
						http://www.springframework.org/schema/beans 
						http://www.springframework.org/schema/beans/spring-beans.xsd">
```




3. web.xml 설정
```
  <filter>
  	<filter-name>springSecurityFilterChain</filter-name>
  	<filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
  </filter>
  <filter-mapping>
  	<filter-name>springSecurityFilterChain</filter-name>
  	<url-pattern>/*</url-pattern>
  </filter-mapping>
```
 * web.xml에 필터를 적용한 후 프로젝트 서버를 재실행하면 이와 같은 에러가 생겨난다.
   org.springframework.beans.factory.NoSuchBeanDefinitionException: No bean named 'springSecurityFilterChain' available
   - 이와 같이 나는 이유는 'springSecurityFilterCain'이라는 빈이 제대로 설정되지 않아서 발생한다고 나오는데, 이는 스프링 시큐리티의 설정 파일을 찾을 수 없기 떄문이다. 이에 대한 처리는 작성된 security-context.xml을 로딩하도록 설정하는 작업과 security-context.xml에 최소한의 설정이 필요하다.

 web.xml의 일부
```
 <context-param>
    <param-name>contextConfigLocation</param-name>
    <param-value>
    	/WEB-INF/spring/root-context.xml
    	/WEB-INF/spring/security-context.xml  // 생성한 시큐리티 파일을 등록
    </param-value>
  </context-param>
```
 security-context.xml의 일부
 ```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:security="http://www.springframework.org/schema/security"
	xsi:schemaLocation="http://www.springframework.org/schema/security 
						http://www.springframework.org/schema/security/spring-security.xsd
						http://www.springframework.org/schema/beans 
						http://www.springframework.org/schema/beans/spring-beans.xsd">

	<security:http>
		<security:form-login/>
	</security:http>
	
	<security:authentication-manager>
	
	</security:authentication-manager>


</beans>
```
스프링 시큐리티가 동작하기 위해서는 Authentication Manager라는 존재와 스프링 시큐리티의 시작지점이 필요하기 때문에 위와 같이 최소한의 설정을 지정하는 것이 필요하다.


4. 시큐리티가 필요한 URI 설계
 * /sample/all -> 로그인을 하지 않은 사용자도 접근 가능한 URI
 * /sample/member -> 로그인 한 사용자들만이 접근할 수 있는 URI
 * /sample/admin -> 로그인 한 사용자들 중에서 관리자 권한을 가진 사용자만이 접근할 수 있는 URI


     
     

