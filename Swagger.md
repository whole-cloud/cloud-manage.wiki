# Swagger

### 스웨거란?
- Rest API 서비스를 설계, 빌드, **문서화**할 수 있도록 도와주는 프로젝트
- 프로젝트에서 지정한 URL들을 HTML 화면으로 확인할 수 있게 해주는 프로젝트

### 사용법
<gradle인 경우>

1. dependency에 추가

    compile group: 'io.springfox', name: 'springfox-swagger2', version: '2.9.2'

    compile group: 'io.springfox', name: 'springfox-swagger-ui', version: '2.9.2'

 

2. Config 설정을 위한 [SwaggerConfig.java](http://swaggerconfig.java) 파일을 만든다.

```
@Bean
public Docket api(){
    return new Docket(DocumentationType.SWAGGER_2)
            .select()
            .apis(RequestHandlerSelectors.basePackage("com.example.wholecloud"))
            .paths(PathSelectors.any())
            .build();
}
```

⇒ .apis(): API 문서를 만들어줄 범위를 지정

(나는 com.example.wholecloud 하위 구조를 탐색하여 문서를 생성하도록 설정함)

⇒ .paths(): API의 URL 경로를 지정할 수 있다. 

(만약에 .paths(PathSelector.ant("api/v1/**"))로 설정한다면 [http://localhost/api/v1/](http://localhost/api/v1/) 하위 경로를 가지는 API에 대해 문서를 생성해줌)


### @ApiOperation

- 해당 **API에 대한 설명**을 추가할 수 있다.

ex> @ApiOperation (value = "어쩌구 저쩌구~")
### @ApiParam

- API에서 사용되는 **파라미터**에 대한 설명을 커스터마이즈 하기 위해 사용

ex> @ApiParam(value = "", required = true)

