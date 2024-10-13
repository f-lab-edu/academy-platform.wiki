# Stack

> [!NOTE]
>
> - Java Version : 21
> - Build : gradle
> - DB : mariaDB, redis
> - 형상관리 : github
> - CI/CD : github action , docker
> - FrameWork : Spring boot 3.0, Spring security 
> - Security : jwt
> - ORM : JPA
> - Cloude Server : Naver clould platform




#### Java version : 21 

- 신규 기능인 Vitual Thread 를 사용해보기 위함.
- LTS 버전이 2031년까지 지원합니다.
- 스프링 부트 3.x.x 버전은 java 17 이상을 사용해야함.



#### Gradle

- 빌드 성능
  -  Gradle 공식 문서에 따르면 거의 모든 시나리오에서 빌드 시간이 Maven보다 최소 2배 이상 빠릅니다

![1](https://github.com/user-attachments/assets/be5665bd-3ae8-4fe9-8074-fcaed6aab0fe)


- 동일한 빌드 스크립트를 만들때 코드의 양이 maven이 훨씬 많습니다.

  - maven

    ```
    <project xmlns="http://maven.apache.org/POM/4.0.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
    
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.programming.mitra</groupId>
    <artifactId>java-build-tools</artifactId>
    <packaging>jar</packaging>
    <version>1.0</version>
    
    <dependencies>
    <dependency>
    <groupId>junit</groupId>
    <artifactId>junit</artifactId>
    <version>4.11</version>
    </dependency>
    </dependencies>
    
    <build>
    <plugins>
    <plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>2.3.2</version>
    </plugin>
    </plugins>
    </build>
    </project>
    ```

    

  - gradle

    ```
    apply plugin:'java'
    apply plugin:'checkstyle'
    apply plugin:'findbugs'
    apply plugin:'pmd'
    
    version ='1.0'
    
    repositories {
        mavenCentral()
    }
    
    dependencies {
        testCompile group:'junit', name:'junit', version:'4.11'
    }
    ```



#### JPA 

- **객체중심의 개발이 가능하여 생산성과 유지보수성이 Mybatis에 비해서 높습니다.**
- **반복적인 CRUD 문을 간편하게 처리할 수 있습니다**
- **다른 DB로의 마이그레이션이 발생하였을때 변경 비용이 작습니다**.
- QueryDsl을 사용하면 복잡한 쿼리문에 처리부분에 대한 문제도 일부 해결이 가능합니다.



#### Spring boot 3. version 

- **최신 JDK 및 Jakarta EE 지원**
  - 최신 JDK 17 이상 및 Jakarta EE 표준을 기반으로 하므로 최신 기술 스택에 맞게 애플리케이션을 최적화할 수 있습니다.
  - Jakarta EE는 Java EE보다 좀 더 자주 릴리스하여 커뮤니티 중심의 오픈 소스 모델을 제공하며, 이를 통해 최신 애플리케이션의 요구사항을 처리하도록 더욱 신속하게 변경될 수 있습니다.
- **GraalVM 네이티브 이미지** 
  - 빠른 애플리케이션 시작 속도와 더 적은 메모리 사용으로 클라우드 환경에 적합합니다.

- **다양한 성능 개선과 메모리 관리 기능을 제공합니다.**
  - **네이티브 이미지 지원(GraalVM)**, **AOT 컴파일링**, **최신 GC 방식(ZGC, Shenandoah)**, **컨테이너 및 클라우드 친화적 최적화** 이러한 기능들은 더 나은 성능, 더 적은 메모리 소비, 빠른 애플리케이션 시작 속도를 보장하며, 특히 클라우드 환경이나 대규모 시스템에서 유리합니다.



#### Spring Security

- **강력한 인증 및 인가 기능**, **최신 보안 표준 지원(OAuth2, JWT 등)**, **자동화된 보안 보호(CSRF 방어, 세션 관리 등)**, 그리고 **유연한 커스터마이징 기능**을 제공하여 애플리케이션의 보안요구사항을 쉽게 적용할 수 있습니다.

#### Mysql vs MariaDB

- MariaDB는 MySQL의 오픈 소스 철학을 유지하기 위해 개발된 포크로, 오픈 소스 중심의 빠른 업데이트와 추가 기능을 제공합니다.
- MySQL은 Oracle이 소유하며, 상업용 라이선스가 필요한 경우도 있지만 안정성 있는 RDBMS로 널리 사용됩니다.
- 두 시스템은 대부분의 기능에서 유사합니다 하지만 스토리지 엔진과 성능 최적화 측면에서 MariaDB가 더 다양한 기능을 제공하기에 마리아db를 선택하였습니다.








