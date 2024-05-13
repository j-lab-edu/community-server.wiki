``Welcome to the community-server wiki!

# 블로그 주소
https://gamsayeon.tistory.com/category/Toy%20Project/Community-Server

# 이슈
## 1. [프로젝트 생성](https://gamsayeon.tistory.com/28)
## 2. [JDBC, MyBatis를 이용한 Mysql 연동](https://gamsayeon.tistory.com/32)
## 3. [로그인 AOP 적용](https://gamsayeon.tistory.com/29)
## 4. [게시글, 검색 API 개발 (REDIS) 개발중](https://gamsayeon.tistory.com/30)
## 5. [Log4j2 설정](https://gamsayeon.tistory.com/33)
## 6. [Junit5 테스트 코드 작성](https://gamsayeon.tistory.com/34)
## 7. [젠킨스 배포 자동](https://gamsayeon.tistory.com/35)
## 8. [성능테스트](https://gamsayeon.tistory.com/31)
## 9. [모니터링 & 트러블 슈팅](https://gamsayeon.tistory.com/36)
## 10. [예외 처리 추가](https://gamsayeon.tistory.com/37)
## 11. [Swagger 라이브러리를 사용하여 API 가이드 문서 작성](https://gamsayeon.tistory.com/45)
## 12. [게시글 랭킹 집계 로직 추가](https://gamsayeon.tistory.com/46)
## 14. [API 중 미비한 유효성 검사 추가](https://gamsayeon.tistory.com/47)
## 15. [도커 도입](https://gamsayeon.tistory.com/49)

***

# 코드 컨벤션
|ID|규칙|예시|
|------|---|---|
|클래스|PascalCase|public class UserController {}|
|인터페이스|PascalCase|public interface UserService {}|
|패키지 명|LowerCase|package com.communityserver.controller;|
|열거형|PascalCase|public static enum UserType {}|
|메소드|CamelCase|public int registre() {}|
|프로퍼티|LowerCase|spring.profiles.active = prod|
|전역변수|CamelCase|private String id;|
|지역변수|CamelCase|int userNumber;|
|상수|UpperCase, SnakeCase|private static final String LOGIN_MEMBER_ID;|

***
1. K&R 스타일로 중괄호 선언한다. 줄 마지막에 '{'를 사용하고 블럭을 종료할 때는 새줄을 삽입하고 '}'를 사용하여 종료한다.

ex)
``` java
if(idOverlapCheck(userDTO.getId())) {
    throw new DuplicateIdException("중복된 ID 입니다.");
}
```
2. 하나의 파일에 여러개의 다른 구조(기능, 등등)가 들어갈 경우 각각의 구조는 공백이나 주석을 통해서 구역이 구분되야 한다.
ex)
``` java
public void signUp(){
...
}

public void userLogin(){
...
}
```