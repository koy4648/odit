# Project Structure

기본 패키지는 `com.odit`이다. 도메인별로 나누되, 각 도메인 내부에서는 API, application, domain, infra 책임을 분리한다.

```text
src/main/java/com/odit
├── OditApiApplication.java
├── global
│   ├── config
│   ├── error
│   ├── security
│   ├── storage
│   └── support
└── domain
    ├── user
    │   ├── api
    │   ├── application
    │   ├── domain
    │   └── infra
    ├── couple
    ├── region
    ├── odit
    ├── photo
    ├── wish
    ├── map
    ├── upload
    ├── anniversary
    └── share
```

## Package Responsibility

| 패키지 | 책임 |
|---|---|
| `api` | Controller, request/response DTO, API validation |
| `application` | Use case service, transaction boundary, authorization orchestration |
| `domain` | Entity, value object, enum, domain rule |
| `infra` | JPA repository, external API adapter, cache adapter |
| `global.config` | Spring configuration |
| `global.error` | common exception, error response, exception handler |
| `global.security` | JWT, authentication filter, authorization helper |
| `global.storage` | S3 client, presigned URL support |
| `global.support` | clock, id generator, pagination, common utilities |

## Naming Rules

- Controller: `{Domain}Controller`
- Application service: `{UseCase}Service` 또는 `{Domain}Service`
- Request DTO: `{Action}{Domain}Request`
- Response DTO: `{Domain}Response`, `{Domain}SummaryResponse`
- Entity: 단수 명사 사용
- Repository interface: `{Entity}Repository`
- Enum: `{Domain}{Concept}` 또는 의미가 충분하면 단독 이름 사용

## Layer Rules

- Controller는 Entity를 직접 반환하지 않는다.
- Controller는 비즈니스 결정을 하지 않는다.
- Application service가 transaction boundary를 가진다.
- Domain 객체는 web, security, persistence 구현 세부사항에 의존하지 않는다.
- Infra 계층은 외부 시스템과 DB 접근 구현을 담당한다.
- 다른 도메인의 Entity를 직접 조작하기보다 ID 또는 application service를 통해 협력한다.

## Test Structure

```text
src/test/java/com/odit
├── domain
│   └── ...
├── support
└── OditApiApplicationTests.java
```

- API 권한 테스트는 `@SpringBootTest` 또는 `@WebMvcTest`로 작성한다.
- 순수 도메인 규칙은 Spring Context 없이 테스트한다.
- JPA 쿼리는 `@DataJpaTest`로 작성한다.
- 캐시, DB, Redis 통합 검증은 Testcontainers 도입 후 별도 integration profile로 분리한다.

