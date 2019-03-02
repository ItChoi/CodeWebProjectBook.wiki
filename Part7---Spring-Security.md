# 코드로배우는 스프링 웹 프로젝트 (개정판) 시큐리티 적용 순서

1. pom.xml에서 시큐리티 관련 디펜던시 추가

-	<groupId>org.springframework.security</groupId>
-	<artifactId>spring-security-web</artifactId>
-	<version>5.0.6.RELEASE</version>
-------------------------------------------------------

-	<groupId>org.springframework.security</groupId>
-	<artifactId>spring-security-config</artifactId>
-	<version>5.0.6.RELEASE</version>
-------------------------------------------------------
		
-	<groupId>org.springframework.security</groupId>
-	<artifactId>spring-security-core</artifactId>
-	<version>5.0.6.RELEASE</version>
-------------------------------------------------------

<!-- https://mvnrepository.com/artifact/org.springframework.security/spring-security-taglibs -->
-	<groupId>org.springframework.security</groupId>
-	<artifactId>spring-security-taglibs</artifactId>
-	<version>5.0.6.RELEASE</version>
-------------------------------------------------------




2. security-context.xml 생성 (파일 생성시 xml 파일 대신 Spring Bean Configuration File 선택 후 생성하면 더 편하게 xml로 사용가능
 * 생성 후 Namespaces 에서 security 항목 체크
   - XML을 이용하여 스프링 시큐리티 설정할 때에는 STS 5.0 버전에서 에러가 발생한다. (4.2버전까지는 허용)
     따라서 beans 속성 수정 필요! 
     
     (as-is)   
     xmlns:security="http://www.springframework.org/schema/security"
     xsi:schemaLocation="http://www.springframework.org/schema/security 
 			 http://www.springframework.org/schema/security/spring-security-5.0.xsd
			 http://www.springframework.org/schema/beans 
                         http://www.springframework.org/schema/beans/spring-beans.xsd"
     
     (to-be)
     xmlns:security="http://www.springframework.org/schema/security"
     xmlns:schemaLocation="http://www.springframework.org/schema/security"



     
     


