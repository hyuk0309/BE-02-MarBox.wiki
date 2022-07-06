- Test Method Name

testXXX ([참조](https://repo.yona.io/files/3974) p18)
<br/>
- 예외처리 

최대한 존재하는 예외 사용하기. 그 외 커스텀 예외 사용. <br/>
클래스 위치: ../domain/exception/custom <br/>

- 예외처리 핸들러 위치

클래스 위치: ../domain/exception/handler <br/>

- DTO Naming

[Request or Response] + [Create or Update or ...] + [Domain Name] <br/>
example: RequestCreateUser <br/>

- Converter

클래스 위치: ../domain/{domainName}/service/utils <br/>
example: domain/users/service/utils <br/>

컨버터 이름: {domainName}Converter <br/>
example: UserConverter <br/>

메서드 이름: convert + From + {before} + To + {after} <br/>
example: convertFromUserToResponseFindUser <br/>

선언 방식: 일반 클래스로 만들고 @Component로 Spring Context에 등록하기 <br/>

- 주석

Service Layer Class Method에 주석달기 <br/>
example: 
```
/**
* 로그인하는 메서드
* @param email
* @param password
* @return ResponseLoginUser
* @throws {Exception}
*/
```

- 패키지 구조

~~~
└── src
    ├── docs
    │   └── asciidoc                             // {domain_name}.adoc
    ├── main
    │   ├── java
    │   │   └── prgrms
    │   │       └── marco
    │   │           └── be02marbox
    │   │               ├── config
    │   │               └── domain
    │   │                   ├── exception
    │   │                   │   ├── custom       // custome exception                     
    │   │                   │   ├── dto                   
    │   │                   │   └── handler      // {domain_name}ExceptionHandler
    │   │                   ├── movie            // {domain_name}
    │   │                   │   ├── controller
    │   │                   │   ├── dto
    │   │                   │   ├── repository
    │   │                   │   └── service
    │   │                   │       └── utils    // converter 및 util 클래스


...

~~~



