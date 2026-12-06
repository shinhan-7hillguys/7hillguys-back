# Peoch Backend

사용자에게 맞춘 IPO·투자 정보를 제공하는 웹 서비스의 백엔드입니다.
신한 DS 금융 SW 아카데미 4기 팀 프로젝트(5인)입니다.

## 기술 스택

- Java 17, Spring Boot 3.4.3
- Spring Data JPA, Spring Security, OAuth2 Client
- Redis (Spring Data Redis, Spring Cache)
- JWT (jjwt 0.11.5)
- MySQL / MariaDB
- springdoc-openapi (Swagger UI)

## 주요 개선

- **투자 정보 조회 캐시** ([@dmlcksghd](https://github.com/dmlcksghd))
  여러 테이블을 JOIN하는 조회가 느려서, 자주 바뀌지 않는 데이터는 Redis 캐시에서 내려주도록 바꿨습니다. JMeter로 적용 전후를 측정해 평균 응답 시간이 234.3ms에서 3.1ms로 줄었습니다.
- **JWT 쿠키 전환** ([@dmlcksghd](https://github.com/dmlcksghd))
  토큰 저장 위치를 로컬 스토리지에서 쿠키로 옮기면서 Spring Security의 CORS 설정(allowed-origin, credentials)을 함께 정리했습니다.

## 관련 저장소

- 프론트엔드: [7hillguys-front](https://github.com/shinhan-7hillguys/7hillguys-front)
