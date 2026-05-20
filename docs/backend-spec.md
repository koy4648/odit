# Odit Backend Spec

이 문서는 README의 서비스 기획을 실제 Spring Boot 백엔드 프로젝트로 옮기기 위한 기본 규격이다. MVP는 커플 데이트 지도 API 서버에 집중한다.

## 1. 기술 기준

| 항목 | 기준 |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 3.5.x |
| Build | Gradle |
| Database | MySQL 우선, 공간 조회 고도화 시 Spatial Index 또는 PostGIS 검토 |
| Cache | Redis, Cache Aside |
| Auth | Spring Security + JWT |
| Upload | S3 Presigned URL |
| Test | JUnit 5, Spring Boot Test, H2, Testcontainers 단계적 도입 |

## 2. MVP 백엔드 범위

- 회원가입, 로그인, 토큰 재발급, 로그아웃
- 커플 스페이스 생성, 조회, 수정
- 초대 코드 발급, 파트너 참여
- 지역 계층 조회와 초기 지역 seed
- 다녀온 오딧 CRUD
- 가고픈 오딧 CRUD
- 가고픈 오딧에서 다녀온 오딧으로 전환
- 지도 Bounding Box 조회
- 지역별 지도 Summary API
- Presigned URL 발급과 사진 메타데이터 저장

## 3. 2차 범위

- 공유 링크 생성과 읽기 전용 공유 조회
- 기념일 CRUD와 오딧 연결
- 감정 태그, 연도별 아카이브
- Redis 캐시 무효화 고도화
- QueryDSL 기반 동적 조회
- Spatial Index 또는 PostGIS 적용

## 4. 도메인 경계

| 도메인 | 책임 |
|---|---|
| User | 계정, 인증, 내 정보 |
| Couple | 커플 스페이스, 멤버, 초대 코드 |
| Region | 국가, 도시, 구, 동네 계층 |
| Odit | 다녀온 장소 기록 |
| Photo | 사진 메타데이터, 대표 사진, 정렬 |
| Wish | 가고픈 장소 후보와 방문 전환 |
| Map | 지도 조회, Bounding Box, Summary 집계 |
| Upload | Presigned URL 발급 |
| Anniversary | 기념일 |
| Share | 공유 링크, 공개 범위, 접근 검증 |

## 5. API 규칙

- 기본 prefix는 `/api`를 사용한다.
- 커플 스페이스 하위 리소스는 `/api/couple-spaces/{spaceId}/...` 형태로 둔다.
- 단일 리소스 상세, 수정, 삭제는 `/api/odits/{oditId}`처럼 리소스 ID 중심으로 둔다.
- 인증 사용자는 Security Context에서 조회하고, 요청 body로 userId를 받지 않는다.
- 모든 쓰기 요청은 Bean Validation을 적용한다.
- 목록 조회는 MVP에서는 offset pagination, 고도화 시 cursor pagination을 검토한다.

## 6. 데이터 규칙

- 모든 커플 데이터는 `couple_space_id`로 격리한다.
- 동시 수정 가능 엔티티에는 `version` 컬럼을 둔다.
- MVP의 위치 조회는 `latitude`, `longitude` 범위 조건으로 시작한다.
- 공간 인덱스 적용 전까지는 Bounding Box 조건과 `couple_space_id` 조건을 함께 사용한다.
- 삭제 정책은 MVP에서 hard delete를 기본으로 두되, 공유 링크와 감사 로그가 필요한 영역은 soft delete를 검토한다.

## 7. 캐시 규칙

- 지도 Summary API는 Redis Cache Aside 전략을 사용한다.
- 캐시 키는 `map:summary:space:{spaceId}:region:{regionId}` 형태를 기본으로 한다.
- OditRecord, WishPlace, OditPhoto 변경 시 해당 지역, 상위 지역, 전체 summary 캐시를 무효화한다.
- MVP에서는 직접 무효화로 시작하고, 고도화 단계에서 domain event 기반 무효화를 검토한다.

## 8. 테스트 기준

- 권한 검증은 controller 또는 integration test로 확인한다.
- 비즈니스 규칙은 application service 단위 테스트로 확인한다.
- repository 쿼리는 `@DataJpaTest`로 검증한다.
- 동시성 전환 시나리오는 integration test로 하나의 OditRecord만 생성되는지 확인한다.
- 캐시 무효화는 Redis Testcontainers 도입 후 검증한다.

