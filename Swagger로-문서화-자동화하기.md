# Swagger로 문서화 자동화하기

* Swagger는 `yaml`, `json`을 직접 작성하여 문서를 만드는 방식이 있습니다. 이 방식은 [SwaggerHub](https://app.swaggerhub.com/welcome)에서 쉽게 체험해볼 수 있습니다.

* Spring에서 자동으로 통합해주는 방식도 있습니다. 이 글은 이 방법만을 다룹니다.

* 기반 환경은 Spring Boot입니다. Legacy는 `ResourceHandler`를 추가하는 과정을 한 번 더 거쳐야 합니다.

* 참고 자료: [Baeldung의 가이드](https://www.baeldung.com/swagger-2-documentation-for-spring-rest-api) 및 [공식 Wiki - 어노테이션 Doc](https://github.com/swagger-api/swagger-core/wiki/Annotations-1.5.X)
 
## 목차
* [Swagger 설치 및 기본 설정](#swagger-설치-및-기본-설정)
    * [Swagger Library 다운로드](#swagger-library-다운로드)
    * [Swagger 기본 설정](#swagger-기본-설정)
* [Swagger의 어노테이션 소개](#swagger의-어노테이션-소개)
    * [Controller 대상 어노테이션](#controller-대상-어노테이션)
    * [POJO 대상 어노테이션](#pojo-대상-어노테이션)

## Swagger 설치 및 기본 설정

* Swagger를 Spring에서 사용하기 위해 설치하고 설정합니다. 
* 크게 Maven 의존성 추가와 `@Configuration` 작성의 2단계가 있습니다.

### Swagger Library 다운로드

1. pom.xml에 아래의 내용을 추가합니다.

    ```xml
        <!-- Swagger2 -->
        <dependency>
            <groupId>io.springfox</groupId>
            <artifactId>springfox-swagger2</artifactId>
            <version>2.9.2</version>
        </dependency>
		
        <!-- Swagger-UI -->
        <dependency>
            <groupId>io.springfox</groupId>
            <artifactId>springfox-swagger-ui</artifactId>
            <version>2.9.2</version>
        </dependency>
    ```

### Swagger 기본 설정

1. `@Configuration`을 단 클래스를 새로 생성하거나, Boot의 경우 `XXXApplication` 클래스에 아래처럼 적용해도 됩니다. 아래는 각 Controller를 스캔해 자동으로 문서를 생성하는 것과 `ApiInfo`객체의 정보를 기반으로 문서를 만드는 기능을 수행합니다.

    ```java
    
    /**
     * Swagger 2 is enabled through the @EnableSwagger2 annotation.
     * 
     * This configuration is enough to integrate Swagger 2 into an existing Spring Boot project. 
     * 
     * For other Spring projects, some additional tuning is required.
     */
    @EnableSwagger2
    @SpringBootApplication
    public class SpoMatchApplication {
    
        public static void main(String[] args) { ... }
    
        /**
         * Docket: A builder which is intended to be the primary interface into the
         * Springfox framework.
         * 
         * Provides sensible defaults and convenience methods for configuration.
         */
        @Bean
        public Docket api() {
    
            DocumentationType documentationType = DocumentationType.SWAGGER_2;
    
            Docket d = new Docket(documentationType);
    
            Predicate<RequestHandler> requestHadlerSelector = RequestHandlerSelectors.any();
    
            Predicate<String> pathSelector = PathSelectors.any();
    
            /**
             * select() method returns an instance of ApiSelectorBuilder, 
             * which provides a way to control the endpoints exposed by Swagger.
             */
            return d.select()
                    .apis(requestHadlerSelector)
                    .paths(pathSelector)
                    .build()
                    .apiInfo(apiInfo());
        }
    
        private ApiInfo apiInfo() {
    
            String applicationName = "스포매치";
            String applicationUrl = "https://spomatch.com";
            
            String title = applicationName;
            String description = "스포츠 랭킹 앤 매칭";
            String version = "1.0.0";
            String termsOfServiceUrl = applicationUrl + "/terms";
            Contact contact = new Contact(applicationName, applicationUrl, "service@spomatch.com");
            String license = "Apache License 2.0";
            String licenseUrl = "https://www.apache.org/licenses/LICENSE-2.0";
    
            ApiInfo apiInfo = new ApiInfo(
                title, 
                description, 
                version, 
                termsOfServiceUrl, 
                contact, 
                license, 
                licenseUrl, 
                new ArrayList<>()
            );
            
            return apiInfo;
        }   
    }
    ```

## Swagger의 어노테이션 소개

Swagger를 Spring에서 사용하는 경우 어노테이션을 소개합니다. [Open API 3.0 스펙](https://github.com/OAI/OpenAPI-Specification)의 어노테이션인지 Swagger 자체 어노테이션인진 모르겠습니다. (패키지 자체는 `io.swagger.annotations`)

### Controller 대상 어노테이션

1. `@Api` - 사용할 수 있는 값이 거의 없어 사용하진 않았습니다. Controller 단위로 메타데이터를 표현할 때 사용합니다.

2. `@ApiOperation` - 하나의 엔드포인트 단위로 메타데이터를 표현할 때 사용합니다.
    1. `value` - 엔드포인트명
    2. `notes` - 설명
    3. ex: `@ApiOperation(value = "회원 가입", notes = "회원을 생성합니다.")`

3. `@ApiResponse(s)` - 엔드포인트에서 반환하는 HttpStatus와 Meessage를 표현할 때 사용합니다.
    ```java
    @ApiResponses({ 
        @ApiResponse(code = 200, message = "정상적으로 생성됨") 
    })
    ```

### POJO 대상 어노테이션

1. `@ApiModel` - 모델을 표현할 때 사용합니다.

    ex: `@ApiModel(description = "회원을 표현하는 도메인 모델이다.")`

2. `@ApiModelProperty` - 모델 내의 필드를 표현할 때 사용합니다.
    1. `@ApiModelProperty(value = "회원의 ID", accessMode = AccessMode.READ_ONLY)`
    2. `@ApiModelProperty(value = "플레이어 목록을 나타낸다. (Optional)", required = false, example = "[]")`