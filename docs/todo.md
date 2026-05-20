# Odit Backend TODO

README 기준 MVP를 구현하기 위한 작업 목록이다. 포트폴리오 관점에서 기술적 어필이 큰 기능을 먼저 보이도록 순서를 잡았다.

## Phase 0. Project Baseline

- [x] Gradle 기반 Spring Boot API 프로젝트 생성
- [x] 기본 application/test profile 설정
- [x] 도메인 패키지 경계 정의
- [x] 백엔드 기본 규격 문서 작성
- [x] Gradle Wrapper 생성
- [ ] Docker Compose로 MySQL, Redis 로컬 실행 환경 구성
- [ ] GitHub Actions 기본 CI 구성

## Phase 1. Common Foundation

- [ ] 공통 응답 포맷 정의
- [ ] 공통 예외 타입과 `@RestControllerAdvice` 구현
- [ ] BaseEntity 생성일/수정일 auditing 적용
- [ ] 인증 사용자 조회 helper 구현
- [ ] API validation 실패 응답 규격화
- [ ] Swagger/OpenAPI 문서화 도입 여부 결정

## Phase 2. Auth and User

- [ ] User entity 설계
- [ ] PasswordEncoder 설정
- [ ] 회원가입 API 구현
- [ ] 로그인 API 구현
- [ ] JWT access/refresh token 발급
- [ ] 토큰 재발급 API 구현
- [ ] 로그아웃과 refresh token 무효화 구현
- [ ] `GET /api/users/me` 구현

## Phase 3. Couple Space and Invite

- [ ] CoupleSpace entity 설계
- [ ] CoupleMember entity 설계
- [ ] 커플 스페이스 생성 API 구현
- [ ] 내 커플 스페이스 조회 API 구현
- [ ] 커플 스페이스 수정 API 구현
- [ ] 초대 코드 entity 또는 Redis 저장 방식 결정
- [ ] 초대 코드 발급 API 구현
- [ ] 초대 코드 참여 API 구현
- [ ] 멤버가 아닌 사용자의 접근 차단 테스트 작성

## Phase 4. Region

- [ ] Region entity 설계
- [ ] 지역 타입 enum 정의
- [ ] 초기 서울 주요 동네 seed 데이터 작성
- [ ] 지역 계층 조회 API 구현
- [ ] 지역명 검색 API 필요 여부 결정
- [ ] Region parent path 조회 쿼리 작성

## Phase 5. Odit Record and Photo

- [ ] OditRecord entity 설계
- [ ] OditPhoto entity 설계
- [ ] 다녀온 오딧 생성 API 구현
- [ ] 다녀온 오딧 상세 조회 API 구현
- [ ] 다녀온 오딧 수정 API 구현
- [ ] 다녀온 오딧 삭제 API 구현
- [ ] 대표 사진 하나만 유지하는 규칙 구현
- [ ] OditRecord `@Version` 동시성 컬럼 적용
- [ ] 사진 정렬 변경 API 구현

## Phase 6. Wish Place

- [ ] WishPlace entity 설계
- [ ] 후보 상태 enum 정의
- [ ] 가고픈 오딧 생성 API 구현
- [ ] 가고픈 오딧 목록 조회 API 구현
- [ ] 가고픈 오딧 수정 API 구현
- [ ] 가고픈 오딧 삭제 API 구현
- [ ] 가고픈 오딧을 다녀온 오딧으로 전환 API 구현
- [ ] 전환 중복 방지를 위한 optimistic locking 테스트 작성

## Phase 7. Map and Summary

- [ ] Bounding Box request validation 구현
- [ ] Bounding Box 내 다녀온 오딧 조회 API 구현
- [ ] 지역별 다녀온/가고픈 개수 집계 쿼리 작성
- [ ] 대표 이미지 선정 규칙 구현
- [ ] 지도 Summary API 구현
- [ ] Redis Cache Aside 적용
- [ ] OditRecord 생성/수정/삭제 시 summary cache 무효화
- [ ] WishPlace 생성/수정/삭제 시 summary cache 무효화

## Phase 8. Upload

- [ ] 업로드 요청 파일명, 확장자, MIME type 검증 규칙 정의
- [ ] S3 설정 프로퍼티 작성
- [ ] Presigned URL 발급 service 구현
- [ ] 사진 메타데이터 저장 API 구현
- [ ] 접근 권한 없는 기록에 사진 추가 불가 테스트 작성

## Phase 9. Anniversary and Share Link

- [ ] Anniversary entity 설계
- [ ] 기념일 CRUD API 구현
- [ ] OditRecord와 Anniversary 연결 구현
- [ ] ShareLink entity 설계
- [ ] 공유 링크 생성 API 구현
- [ ] 공유 링크 비활성화 API 구현
- [ ] 공유 범위별 읽기 전용 조회 API 구현
- [ ] 만료, 비밀번호, disabled 검증 테스트 작성

## Phase 10. Portfolio Hardening

- [ ] 주요 API request/response 예시 문서화
- [ ] ERD 이미지 또는 Mermaid 다이어그램 추가
- [ ] 캐시 무효화 흐름 다이어그램 추가
- [ ] 동시성 제어 트러블슈팅 문서 작성
- [ ] 공간 조회 고도화 전후 쿼리 비교 문서 작성
- [ ] README에 구현 완료 기능과 데모 캡처 추가
- [ ] 배포 환경 구성
- [ ] 포트폴리오용 아키텍처 다이어그램 작성
