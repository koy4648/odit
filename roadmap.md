# Odit 개발 로드맵

목표:
커플 데이트 지도 서비스 MVP 출시

예상 기간:
6~8주

---

# Phase 0. 프로젝트 세팅 (1일)

목표:
개발 환경 구축

## Backend

- Spring Boot 3.x
- Java 21
- Gradle
- MySQL
- Redis
- Docker Compose

## Frontend

- Next.js
- TypeScript
- Tailwind

## Infra

- GitHub
- GitHub Actions
- AWS 계정 생성

---

완료 기준

- 프로젝트 실행 가능
- CI 동작
- Docker Compose 실행

---

# Phase 1. 인증 (2~3일)

목표:
회원가입 / 로그인

## 구현

User

- 회원가입
- 로그인
- JWT 발급
- Access Token
- Refresh Token

## API

POST /auth/signup

POST /auth/login

POST /auth/reissue

GET /users/me

## 테스트

- 로그인 성공
- 로그인 실패
- 토큰 재발급

---

완료 기준

로그인 후 JWT 인증 가능

---

# Phase 2. 커플 스페이스 (2~3일)

목표:
커플 연결

## 구현

CoupleSpace

CoupleMember

InviteCode

## 기능

- 커플 스페이스 생성
- 초대 코드 생성
- 초대 코드 참여

## API

POST /couple-spaces

POST /couple-spaces/{id}/invite

POST /couple-spaces/join

GET /couple-spaces/me

## 테스트

- 초대 성공
- 만료 초대 실패
- 중복 참여 방지

---

완료 기준

두 계정 연결 가능

---

# Phase 3. 지역 모델 (1일)

목표:
지도 기반 데이터 준비

## 구현

Region

COUNTRY
CITY
DISTRICT
NEIGHBORHOOD

## 작업

서울

- 연남
- 합정
- 망원
- 성수
- 잠실

더미 데이터 생성

---

완료 기준

Region 조회 가능

---

# Phase 4. 다녀온 오딧 (4~5일)

목표:
핵심 기능 구현

## 엔티티

OditRecord

## 기능

- 생성
- 수정
- 삭제
- 상세조회
- 목록조회

## API

POST /odits

GET /odits/{id}

PATCH /odits/{id}

DELETE /odits/{id}

## 테스트

- 권한 검사
- 커플 스페이스 검증

---

완료 기준

지도에 찍을 데이터 생성 가능

---

# Phase 5. 사진 업로드 (2~3일)

목표:
사진 저장

## 엔티티

OditPhoto

## 기능

- Presigned URL
- 메타데이터 저장
- 대표 사진 지정

## API

POST /photos/presigned-url

POST /photos

DELETE /photos/{id}

---

완료 기준

사진 등록 가능

---

# Phase 6. 가고픈 오딧 (3일)

목표:
Wish 기능

## 엔티티

WishPlace

## 기능

- 생성
- 수정
- 삭제
- 방문 완료 전환

## 상태

WISH

PLANNED

VISITED

ARCHIVED

## 테스트

Optimistic Lock

---

완료 기준

데이트 후보 저장 가능

---

# Phase 7. 지도 API (4~5일)

목표:
지도 화면 구현

## 기능

Bounding Box 조회

GET /map/odits

## 응답

위도

경도

대표사진

제목

## 추가

지역별 Summary API

---

완료 기준

지도에 마커 표시 가능

---

# Phase 8. Redis 캐시 (2일)

목표:
Summary 최적화

## 적용

Map Summary

## 캐시 전략

Cache Aside

## 무효화

- Odit 생성
- Odit 삭제
- Wish 생성
- Wish 삭제

---

완료 기준

캐시 동작 확인

---

# Phase 9. 프론트 연결 (5~7일)

목표:
실사용 가능 상태*

## 페이지

로그인

회원가입

홈

우리 지도

오딧 작성

오딧 상세

가고픈 오딧

## 지도

Kakao Map

또는

Naver Map

---

완료 기준

실제 서비스 사용 가능

---

# Phase 10. 배포 (1~2일)

목표:
서비스 공개

## Backend

EC2

Docker

MySQL

Redis

## Frontend

Vercel

## 저장소

S3

CloudFront

---

완료 기준

URL 공개

---

# Phase 11. 포트폴리오 정리 (2일)

## 작성

ERD

아키텍처

API 문서

트러블슈팅

성능 개선

Redis 캐싱

동시성 처리

---

완료 기준

GitHub README 작성

기술 블로그 작성
