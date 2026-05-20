# 오딧 Odit

> **너랑 나랑 오딧?!**  
> 커플이 함께 다녀온 장소를 기록하고, 다음 데이트 장소를 함께 고르는 커플 데이트 지도 앱

---

## 1. 프로젝트 소개

**오딧(Odit)**은 커플이 함께 다녀온 장소를 사진, 날짜, 메모와 함께 지도 위에 기록하고, 앞으로 가고 싶은 장소까지 함께 모아볼 수 있는 커플 전용 데이트 지도 서비스입니다.

사용자는 커플 스페이스를 만들고 파트너를 초대해 둘만의 지도를 생성합니다.  
각 장소는 사진 스티커처럼 지도 위에 쌓이고, 서울·부산·제주 같은 도시 단위부터 연남·합정·성수·종로 같은 동네 단위까지 확대해서 볼 수 있습니다.

오딧은 단순한 사진 앨범이 아니라, **커플의 장소 기반 추억과 앞으로의 데이트 후보를 함께 관리하는 메모리 맵 서비스**입니다.

---

## 2. 백엔드 포트폴리오 핵심 어필 포인트

오딧은 감성적인 커플 서비스처럼 보이지만, 백엔드 관점에서는 아래의 기술적 주제를 다룰 수 있습니다.

| 주제 | 어필 포인트 |
|---|---|
| 커플 스페이스 권한 설계 | 커플 공간 단위 데이터 격리, 초대 코드, 역할 기반 접근 제어 |
| 지역 계층 구조 | 국가·도시·구·동네 단위 확장 가능한 Region 모델 |
| 공간 데이터 처리 | 위도/경도 기반 Bounding Box 조회, 반경 검색, Spatial Index/PostGIS 확장 |
| 지도 Summary API | 지역별 다녀온 장소 수, 가고픈 장소 수, 대표 이미지 집계 |
| 캐싱 및 무효화 | Redis 캐싱, 장소 추가/삭제/수정 시 캐시 갱신 전략 |
| 동시성 제어 | 같은 가고픈 장소를 동시에 수정/방문 전환할 때 Optimistic Lock 적용 |
| 이미지 업로드 | Presigned URL 기반 이미지 업로드와 메타데이터 관리 |
| 공유 링크 보안 | 토큰, 만료일, 비밀번호, 공개 범위 기반 읽기 전용 공유 |
| 검색/AI 확장성 | 외부 장소 데이터 수집, 검색 인덱싱, RAG 기반 데이트 장소 탐색 확장 |

---

## 3. 주요 기술적 고민

## 3.1 공간 데이터 처리 최적화

오딧은 지도 기반 서비스이기 때문에 장소 데이터의 위치 조회 성능이 중요합니다.

단순히 `latitude`, `longitude`를 숫자 컬럼으로 저장하고 전체 데이터를 조회하는 방식은 데이터가 많아질수록 비효율적입니다.  
따라서 MVP에서는 기본 범위 조회를 적용하고, 이후 Spatial Index 또는 PostGIS 기반 구조로 확장할 수 있도록 설계합니다.

### MVP 단계

초기에는 위도/경도 컬럼을 기반으로 지도 화면의 Bounding Box 내 데이터를 조회합니다.

```http
GET /api/couple-spaces/{spaceId}/map/odits
    ?minLat=37.5200
    &maxLat=37.5800
    &minLng=126.9000
    &maxLng=127.0500
```

조회 조건 예시:

```sql
WHERE latitude BETWEEN :minLat AND :maxLat
  AND longitude BETWEEN :minLng AND :maxLng
```

### 고도화 단계

데이터가 많아질 경우 아래 방식으로 확장합니다.

#### MySQL 사용 시

- `POINT` 타입 컬럼 추가
- `SRID 4326` 기반 좌표 저장
- `SPATIAL INDEX` 적용
- `ST_Contains`, `MBRContains`, `ST_Distance_Sphere` 활용

#### PostgreSQL 사용 시

- PostGIS 확장 적용
- `geometry(Point, 4326)` 또는 `geography(Point, 4326)` 사용
- GiST Index 적용
- `ST_DWithin`, `ST_Intersects`, `ST_MakeEnvelope` 활용

### 적용 가능한 쿼리

| 기능 | 설명 |
|---|---|
| Bounding Box 조회 | 지도 화면 이동 시 현재 화면 안의 장소만 조회 |
| 특정 반경 내 장소 조회 | 현재 위치 또는 특정 장소 기준 n km 이내 조회 |
| 지역별 장소 집계 | 동네/도시 단위 장소 개수 집계 |
| 가까운 장소 정렬 | 거리순 가고픈 오딧 추천 |

### 포트폴리오 어필 문장

> 지도 화면 이동 시 필요한 데이터만 조회하도록 Bounding Box 기반 API를 설계했으며, 데이터 증가에 대비해 MySQL Spatial Index 또는 PostgreSQL PostGIS 기반 공간 쿼리로 확장 가능한 구조를 고려했습니다.

---

## 3.2 지도 Summary API와 캐싱 전략

오딧의 지도 화면에서는 지역별로 아래 데이터를 반복 조회합니다.

- 다녀온 오딧 개수
- 가고픈 오딧 개수
- 대표 사진
- 최근 기록 날짜
- 지역별 완성도

이 데이터는 홈 화면, 전체 지도, 도시 지도, 동네 상세 진입 시 반복적으로 사용되므로 Redis 캐싱 후보입니다.

### 캐시 Key 설계 예시

```text
map:summary:space:{spaceId}:region:{regionId}
map:summary:space:{spaceId}:city:{cityId}
map:summary:space:{spaceId}:all
```

### 캐시 대상

```json
{
  "regionId": 10,
  "regionName": "연남",
  "visitedCount": 7,
  "wishCount": 3,
  "representativeImageUrl": "https://...",
  "lastVisitedAt": "2026-05-20"
}
```

### 캐시 무효화 시나리오

#### 다녀온 오딧 생성

영향 범위:

- 해당 동네 summary
- 상위 구/도시 summary
- 전체 지도 summary

처리 방식:

```text
1. OditRecord 생성
2. 해당 regionId의 summary cache 삭제
3. parent region의 summary cache 삭제
4. 전체 summary cache 삭제
5. 다음 조회 시 DB에서 재집계 후 캐시 저장
```

#### 다녀온 오딧 삭제

- visitedCount 감소
- 대표 이미지가 삭제된 기록의 사진이라면 대표 이미지 재선정 필요
- 해당 지역 및 상위 지역 캐시 무효화

#### 가고픈 오딧 생성/삭제

- wishCount 변경
- 해당 지역 및 상위 지역 캐시 무효화

#### 사진 변경

- 대표 이미지가 바뀔 수 있으므로 summary cache 무효화

### 캐시 전략 선택

| 전략 | 장점 | 단점 | 적용 판단 |
|---|---|---|---|
| Cache Aside | 구현 단순, 일반적 | 무효화 직접 처리 필요 | MVP에 적합 |
| Write Through | 정합성 관리 용이 | 쓰기 지연 증가 | 초기에는 과함 |
| TTL 기반 | 구현 쉬움 | 최신성 보장 약함 | 보조 전략으로 사용 |
| Event 기반 무효화 | 확장성 좋음 | 구조 복잡 | 고도화 단계 |

### 포트폴리오 어필 문장

> 지도 Summary API는 조회 빈도가 높고 동일한 데이터가 반복 사용되므로 Redis Cache Aside 전략을 적용하고, 장소 생성·삭제·수정 이벤트 발생 시 해당 지역과 상위 지역의 캐시를 함께 무효화하는 구조를 설계했습니다.

---

## 3.3 동시성 제어

커플 스페이스는 두 명의 사용자가 동시에 접근하고 수정할 수 있는 공간입니다.

예를 들어 두 사용자가 동시에 같은 `가고픈 오딧`을 수정하거나, 동시에 `다녀온 오딧`으로 전환하려고 하면 데이터 정합성 문제가 발생할 수 있습니다.

### 발생 가능한 문제

| 상황 | 문제 |
|---|---|
| 두 사용자가 같은 WishPlace를 동시에 수정 | 마지막 요청이 이전 변경사항을 덮어씀 |
| 두 사용자가 동시에 VISITED 전환 | OditRecord가 중복 생성됨 |
| 한 명은 삭제, 한 명은 수정 | 삭제된 데이터에 대한 수정 요청 발생 |
| 사진 대표 이미지 동시 변경 | 대표 이미지가 2개 이상 설정될 가능성 |

### 해결 전략

#### JPA Optimistic Locking

`WishPlace`, `OditRecord` 등 동시 수정 가능성이 있는 엔티티에 `version` 컬럼을 둡니다.

```java
@Version
private Long version;
```

동시에 수정이 발생하면 먼저 커밋된 트랜잭션만 성공하고, 나중에 커밋하는 요청은 `OptimisticLockException`이 발생합니다.

### 적용 대상

| 엔티티 | 적용 이유 |
|---|---|
| WishPlace | 상태 변경, 내용 수정, 방문 전환 가능 |
| OditRecord | 제목/메모/기념일/태그 동시 수정 가능 |
| OditPhoto | 대표 이미지 변경, 순서 변경 가능 |
| CoupleSpace | 커플 정보 수정 가능 |

### 방문 전환 중복 방지

`WishPlace`를 `OditRecord`로 전환할 때는 아래 조건을 검증합니다.

```text
1. WishPlace 상태가 WISH 또는 PLANNED인지 확인
2. visitedRecordId가 null인지 확인
3. OditRecord 생성
4. WishPlace 상태를 VISITED로 변경
5. visitedRecordId 연결
```

동시 요청이 들어오면 Optimistic Lock을 통해 하나만 성공시키고, 실패한 요청에는 재조회 후 다시 시도하도록 안내합니다.

### 포트폴리오 어필 문장

> 커플 두 명이 같은 장소 후보를 동시에 수정하거나 방문 완료로 전환할 때 발생할 수 있는 Lost Update와 중복 전환 문제를 방지하기 위해 JPA Optimistic Locking을 적용했습니다.

---

## 3.4 이미지 업로드 구조

오딧은 사진 중심 서비스이므로 이미지 업로드가 핵심 기능입니다.

서버가 이미지를 직접 받으면 트래픽과 메모리 부담이 커지므로, Presigned URL 기반 업로드 구조를 사용합니다.

### 업로드 흐름

```text
1. 클라이언트가 서버에 업로드 URL 요청
2. 서버가 파일명, 확장자, 크기, 권한을 검증
3. 서버가 S3 Presigned URL 발급
4. 클라이언트가 S3에 직접 이미지 업로드
5. 클라이언트가 서버에 이미지 메타데이터 저장 요청
6. 서버가 OditRecord와 OditPhoto를 연결
```

### 관리 데이터

- 원본 이미지 URL
- 썸네일 URL
- 파일 크기
- MIME type
- 업로드 사용자
- 대표 이미지 여부
- 정렬 순서

### 포트폴리오 어필 문장

> Presigned URL 기반 업로드 방식을 적용하여 이미지 업로드 트래픽을 스토리지로 직접 분산하고, 애플리케이션 서버는 이미지 메타데이터와 권한 검증만 담당하도록 설계했습니다.

---

## 3.5 공유 링크 보안

오딧은 커플만의 사적인 기록을 다루므로 공유 링크 보안이 중요합니다.

### 공유 링크 속성

- 공유 토큰
- 공유 범위
- 만료일
- 비밀번호 해시
- 비활성화 여부
- 생성자
- 접근 로그

### 공유 범위

```text
ALL
REGION
ANNIVERSARY
RECORD
```

### 접근 검증 순서

```text
1. token 유효성 확인
2. disabled 여부 확인
3. expiredAt 만료 여부 확인
4. passwordHash 존재 시 비밀번호 검증
5. scopeType에 따라 조회 가능한 데이터 제한
```

### 포트폴리오 어필 문장

> 공유 링크에 공개 범위, 만료일, 비밀번호 검증을 적용하여 커플 지도 전체가 아닌 일부 기록만 안전하게 외부 공유할 수 있도록 설계했습니다.

---

## 3.6 외부 장소 데이터와 검색/AI 확장성

MVP에서는 사용자가 직접 장소를 입력하거나 지도 API 검색 결과를 저장하는 방식으로 시작합니다.

추후에는 외부 장소 데이터와 검색 기술을 활용해 더 정교한 데이트 장소 탐색 기능으로 확장할 수 있습니다.

### 확장 방향

| 기능 | 설명 |
|---|---|
| 외부 장소 데이터 수집 | 공공 데이터, 지도 API, 포털 장소 데이터 활용 |
| 장소 정규화 | 동일 장소 중복 제거, 카테고리 통합 |
| 검색 인덱싱 | OpenSearch/Elasticsearch 기반 장소 검색 |
| 개인화 추천 | 커플의 방문 기록, 선호 태그 기반 추천 |
| RAG 기반 탐색 | 장소 DB와 리뷰/메모를 검색해 맞춤형 데이트 후보 추천 |
| 자연어 검색 | “비 오는 날 연남동에서 갈 만한 조용한 카페” 같은 질의 처리 |

### RAG 확장 예시

```text
사용자 질문:
“이번 주말에 성수에서 사진 찍기 좋은 데이트 장소 추천해줘”

검색 대상:
- 저장된 가고픈 오딧
- 과거 다녀온 오딧
- 외부 장소 데이터
- 장소별 태그/리뷰/메모

응답:
커플의 기존 취향과 지역 데이터를 반영한 장소 후보 추천
```

### 포트폴리오 어필 문장

> MVP에서는 직접 입력 기반 장소 기록에 집중하되, 향후 외부 장소 데이터 수집 파이프라인과 검색 인덱스, RAG 기반 자연어 장소 탐색 기능으로 확장할 수 있도록 장소 도메인을 분리해 설계했습니다.

---

## 4. 핵심 기능

## 4.1 커플 스페이스

커플 둘만의 독립적인 공간입니다.

### 기능

- 커플 스페이스 생성
- 파트너 초대 코드 발급
- 초대 코드로 파트너 참여
- 커플 이름 설정
- 커플 시작일 설정
- 커플 스페이스 조회/수정/삭제

### 백엔드 포인트

- 커플 스페이스 단위 데이터 격리
- 사용자와 커플 스페이스의 관계 모델링
- 초대 코드 생성 및 만료 처리
- 커플 공간 접근 권한 검증

---

## 4.2 다녀온 오딧

실제로 함께 다녀온 장소 기록입니다.

### 입력 항목

- 장소명
- 지역
- 위도
- 경도
- 방문일
- 제목
- 메모
- 사진
- 감정 태그
- 기념일 연결 여부

### 예시

```text
장소명: 합정 어느 카페
지역: 서울 > 마포 > 합정
방문일: 2025-01-17
제목: 처음 만난 날
메모: 생각보다 어색하지 않았고, 집에 가는 길에 또 만나고 싶었다.
태그: 처음, 설렘
```

---

## 4.3 가고픈 오딧

앞으로 함께 가고 싶은 장소 후보입니다.

### 입력 항목

- 장소명
- 지역
- 카테고리
- 저장한 사람
- 메모
- 우선순위
- 후보 상태

### 후보 상태

```text
WISH
PLANNED
VISITED
ARCHIVED
```

### 다녀온 오딧으로 전환

가고픈 오딧으로 저장한 장소를 실제 방문하면, 해당 데이터를 기반으로 다녀온 오딧을 생성할 수 있습니다.

---

## 4.4 지역 기반 지도

오딧은 장소를 지역 단위로 묶어 보여줍니다.

### 지역 구조 예시

```text
대한민국
 └ 서울
    └ 마포
       ├ 연남
       ├ 합정
       ├ 망원
       └ 상수
```

### 초기 지역 후보

```text
연남
합정
망원
상수
홍대
성수
서울숲
종로
익선
북촌
을지로
명동
잠실
석촌
강남
신사
압구정
한남
이태원
용산
```

---

## 4.5 기념일

특정 오딧 기록을 커플 기념일과 연결할 수 있습니다.

### 기념일 예시

- 처음 만난 날
- 사귀기로 한 날
- 100일
- 생일
- 첫 여행
- 직접 추가한 기념일

---

## 4.6 공유 링크

오딧 지도 또는 특정 기록을 외부에 공유할 수 있습니다.

### 공유 범위

- 전체 커플 지도
- 특정 도시 지도
- 특정 동네 지도
- 특정 기념일
- 특정 오딧 기록

---

## 5. MVP 범위

초기 MVP는 **커플 데이트 지도**에 집중합니다.

### 5.1 1차 MVP 필수 기능

| 기능 | 설명 |
|---|---|
| 회원가입/로그인 | 사용자 인증 |
| 커플 스페이스 생성 | 둘만의 공간 생성 |
| 파트너 초대 | 초대 코드로 파트너 연결 |
| 다녀온 오딧 등록 | 장소, 사진, 날짜, 메모 기록 |
| 가고픈 오딧 등록 | 앞으로 가고 싶은 장소 저장 |
| 지역별 지도 보기 | 도시/동네 단위 기록 조회 |
| 사진 업로드 | Presigned URL 기반 이미지 업로드 |
| 지도 요약 API | 지역별 기록 개수와 대표 이미지 조회 |

### 5.2 2차 기능

| 기능 | 설명 |
|---|---|
| 공유 링크 | 읽기 전용 지도 공유 |
| 기념일 연결 | 특정 기록을 기념일과 연결 |
| 감정 태그 | 설렘, 맛있음, 처음, 특별한 날 등 |
| 연도별 아카이브 | 2025, 2026 등 연도별 지도 |
| 지도 완성도 | 지역별 방문률/기록률 |
| 장소 후보 상태 관리 | 가고픈 오딧 → 다녀온 오딧 전환 |

### 5.3 MVP에서 제외할 기능

- 실시간 채팅
- 실시간 공동 편집
- AI 장소 추천
- 결제
- 굿즈 제작
- SNS 피드
- 팔로우/팔로잉
- 좋아요/댓글
- 전국 모든 동네 데이터 구축
- 복잡한 지도 polygon 직접 제작
- 친구 모임 장소 조율

---

## 6. 사용자 시나리오

## 6.1 첫 사용

1. 사용자가 회원가입한다.
2. 커플 스페이스를 만든다.
3. 커플 시작일을 입력한다.
4. 초대 코드를 생성한다.
5. 파트너가 초대 코드로 참여한다.
6. 둘만의 오딧 지도가 생성된다.

## 6.2 다녀온 오딧 기록

1. 사용자가 `다녀온 오딧 추가`를 누른다.
2. 장소명과 지역을 선택한다.
3. 방문 날짜를 입력한다.
4. 사진을 업로드한다.
5. 제목과 메모를 작성한다.
6. 저장하면 지도 위에 사진 스티커가 추가된다.

## 6.3 가고픈 오딧 저장

1. 사용자가 `가고픈 오딧 추가`를 누른다.
2. 장소를 검색하거나 직접 입력한다.
3. 지역과 카테고리를 선택한다.
4. 가고 싶은 이유를 작성한다.
5. 저장하면 후보 장소 목록에 추가된다.

## 6.4 가고픈 오딧을 다녀온 오딧으로 전환

1. 사용자가 가고픈 오딧 상세 화면에 들어간다.
2. `다녀왔어요` 버튼을 누른다.
3. 방문 날짜와 사진을 추가한다.
4. 기존 후보 장소가 다녀온 오딧으로 전환된다.

## 6.5 지도 탐색

1. 사용자가 전체 지도를 본다.
2. 서울에 붙은 스티커를 확인한다.
3. 서울을 클릭해 동네 지도로 확대한다.
4. 연남동을 클릭한다.
5. 연남동에서의 오딧 목록을 본다.

---

## 7. 화면 구성

## 7.1 홈

- 커플 이름
- 함께한 날짜
- 다녀온 오딧 개수
- 가고픈 오딧 개수
- 최근 기록
- 다가오는 기념일
- 대표 지도

## 7.2 우리 지도

- 전체 지도
- 도시별 스티커
- 지역별 기록 개수
- 대표 사진 썸네일
- 지도 확대/축소

## 7.3 지역 상세

- 지역명
- 다녀온 오딧 목록
- 가고픈 오딧 목록
- 날짜별 정렬
- 감정 태그 필터

## 7.4 오딧 상세

- 장소명
- 사진 갤러리
- 방문일 또는 저장일
- 메모
- 감정 태그
- 연결된 기념일
- 수정/삭제

## 7.5 오딧 작성

- 다녀온 오딧 / 가고픈 오딧 선택
- 장소 검색 또는 직접 입력
- 지역 선택
- 지도 좌표 선택
- 날짜 선택
- 사진 업로드
- 제목/메모 작성
- 태그 선택

## 7.6 공유 페이지

- 읽기 전용 지도
- 공유 제목
- 대표 문구
- 공개된 오딧 목록
- 비밀번호 접근 옵션

---

## 8. 백엔드 도메인 모델

## 8.1 주요 엔티티

```text
User
CoupleSpace
CoupleMember
Region
OditRecord
OditPhoto
WishPlace
Anniversary
ShareLink
```

## 8.2 엔티티 관계

```text
User 1:N CoupleMember
CoupleSpace 1:N CoupleMember
CoupleSpace 1:N OditRecord
CoupleSpace 1:N WishPlace
CoupleSpace 1:N Anniversary
CoupleSpace 1:N ShareLink
OditRecord 1:N OditPhoto
Region 1:N OditRecord
Region 1:N WishPlace
Region 1:N Region
Anniversary 1:N OditRecord
```

---

## 9. 테이블 설계 초안

## 9.1 users

| 컬럼 | 설명 |
|---|---|
| id | 사용자 ID |
| email | 이메일 |
| password | 암호화된 비밀번호 |
| nickname | 닉네임 |
| created_at | 생성일 |
| updated_at | 수정일 |

## 9.2 couple_spaces

| 컬럼 | 설명 |
|---|---|
| id | 커플 스페이스 ID |
| name | 커플 공간 이름 |
| started_at | 커플 시작일 |
| owner_id | 생성자 ID |
| created_at | 생성일 |
| updated_at | 수정일 |

## 9.3 couple_members

| 컬럼 | 설명 |
|---|---|
| id | 멤버 ID |
| couple_space_id | 커플 스페이스 ID |
| user_id | 사용자 ID |
| role | OWNER / PARTNER |
| joined_at | 참여일 |

## 9.4 regions

| 컬럼 | 설명 |
|---|---|
| id | 지역 ID |
| parent_id | 상위 지역 ID |
| name | 지역명 |
| type | COUNTRY / CITY / DISTRICT / NEIGHBORHOOD |
| display_order | 표시 순서 |
| map_key | 지도 표시용 키 |
| created_at | 생성일 |

## 9.5 odit_records

다녀온 오딧 기록입니다.

| 컬럼 | 설명 |
|---|---|
| id | 오딧 기록 ID |
| couple_space_id | 커플 스페이스 ID |
| region_id | 지역 ID |
| anniversary_id | 기념일 ID |
| place_name | 장소명 |
| latitude | 위도 |
| longitude | 경도 |
| location | 공간 좌표 타입 |
| visited_at | 방문일 |
| title | 제목 |
| content | 내용 |
| mood_tag | 감정 태그 |
| created_by | 작성자 ID |
| version | Optimistic Lock 버전 |
| created_at | 생성일 |
| updated_at | 수정일 |

## 9.6 odit_photos

| 컬럼 | 설명 |
|---|---|
| id | 사진 ID |
| odit_record_id | 오딧 기록 ID |
| image_url | 이미지 URL |
| thumbnail_url | 썸네일 URL |
| display_order | 표시 순서 |
| is_representative | 대표 사진 여부 |
| version | Optimistic Lock 버전 |
| created_at | 생성일 |

## 9.7 wish_places

가고픈 오딧 장소 후보입니다.

| 컬럼 | 설명 |
|---|---|
| id | 가고픈 오딧 ID |
| couple_space_id | 커플 스페이스 ID |
| region_id | 지역 ID |
| place_name | 장소명 |
| latitude | 위도 |
| longitude | 경도 |
| location | 공간 좌표 타입 |
| category | 카테고리 |
| memo | 메모 |
| status | WISH / PLANNED / VISITED / ARCHIVED |
| priority | 우선순위 |
| created_by | 저장한 사용자 ID |
| visited_record_id | 다녀온 오딧 전환 시 연결 ID |
| version | Optimistic Lock 버전 |
| created_at | 생성일 |
| updated_at | 수정일 |

## 9.8 anniversaries

| 컬럼 | 설명 |
|---|---|
| id | 기념일 ID |
| couple_space_id | 커플 스페이스 ID |
| title | 기념일명 |
| anniversary_date | 기념일 날짜 |
| type | FIRST_MEET / START_DATE / BIRTHDAY / CUSTOM |
| created_at | 생성일 |

## 9.9 share_links

| 컬럼 | 설명 |
|---|---|
| id | 공유 링크 ID |
| couple_space_id | 커플 스페이스 ID |
| token | 공유 토큰 |
| scope_type | ALL / REGION / ANNIVERSARY / RECORD |
| scope_id | 공유 대상 ID |
| password_hash | 비밀번호 해시 |
| expired_at | 만료일 |
| disabled | 비활성화 여부 |
| created_at | 생성일 |

---

## 10. 권한 정책

## 10.1 역할

| 역할 | 설명 |
|---|---|
| OWNER | 커플 스페이스 생성자 |
| PARTNER | 초대된 파트너 |
| GUEST_LINK | 공유 링크 접근자 |

## 10.2 권한 매트릭스

| 기능 | OWNER | PARTNER | GUEST_LINK |
|---|---:|---:|---:|
| 커플 스페이스 조회 | 가능 | 가능 | 제한 가능 |
| 커플 스페이스 수정 | 가능 | 가능 | 불가 |
| 커플 스페이스 삭제 | 가능 | 불가 또는 가능 | 불가 |
| 다녀온 오딧 작성 | 가능 | 가능 | 불가 |
| 다녀온 오딧 수정 | 가능 | 가능 | 불가 |
| 다녀온 오딧 삭제 | 가능 | 가능 | 불가 |
| 가고픈 오딧 작성 | 가능 | 가능 | 불가 |
| 사진 업로드 | 가능 | 가능 | 불가 |
| 공유 링크 생성 | 가능 | 가능 | 불가 |
| 공유 지도 조회 | 가능 | 가능 | 가능 |

---

## 11. API 설계 초안

## 11.1 Auth

```http
POST /api/auth/signup
POST /api/auth/login
POST /api/auth/reissue
POST /api/auth/logout
GET /api/users/me
```

## 11.2 Couple Space

```http
POST /api/couple-spaces
GET /api/couple-spaces/me
GET /api/couple-spaces/{spaceId}
PATCH /api/couple-spaces/{spaceId}
DELETE /api/couple-spaces/{spaceId}
```

## 11.3 Invite

```http
POST /api/couple-spaces/{spaceId}/invite-code
POST /api/couple-spaces/join
```

## 11.4 Map

```http
GET /api/couple-spaces/{spaceId}/map
GET /api/couple-spaces/{spaceId}/regions/{regionId}/summary
GET /api/couple-spaces/{spaceId}/regions/{regionId}/odits
GET /api/couple-spaces/{spaceId}/map/odits?minLat=&maxLat=&minLng=&maxLng=
```

## 11.5 Odit Record

```http
POST /api/couple-spaces/{spaceId}/odits
GET /api/odits/{oditId}
PATCH /api/odits/{oditId}
DELETE /api/odits/{oditId}
```

## 11.6 Wish Place

```http
POST /api/couple-spaces/{spaceId}/wish-places
GET /api/couple-spaces/{spaceId}/wish-places
PATCH /api/wish-places/{wishPlaceId}
DELETE /api/wish-places/{wishPlaceId}
POST /api/wish-places/{wishPlaceId}/convert-to-odit
```

## 11.7 Photo

```http
POST /api/odits/{oditId}/photos/presigned-url
POST /api/odits/{oditId}/photos
PATCH /api/odits/{oditId}/photos/order
DELETE /api/odits/{oditId}/photos/{photoId}
```

## 11.8 Anniversary

```http
POST /api/couple-spaces/{spaceId}/anniversaries
GET /api/couple-spaces/{spaceId}/anniversaries
PATCH /api/anniversaries/{anniversaryId}
DELETE /api/anniversaries/{anniversaryId}
```

## 11.9 Share Link

```http
POST /api/couple-spaces/{spaceId}/share-links
GET /api/share/odit-maps/{token}
PATCH /api/share-links/{shareLinkId}/disable
DELETE /api/share-links/{shareLinkId}
```

---

## 12. 테스트 시나리오

## 12.1 권한 테스트

- 커플 스페이스 멤버가 아닌 사용자는 오딧 목록을 조회할 수 없다.
- GUEST_LINK 사용자는 오딧을 수정할 수 없다.
- OWNER와 PARTNER는 다녀온 오딧을 작성할 수 있다.
- 만료된 공유 링크로는 접근할 수 없다.

## 12.2 초대 코드 테스트

- 유효한 초대 코드로 파트너가 참여할 수 있다.
- 만료된 초대 코드로는 참여할 수 없다.
- 이미 커플 스페이스에 속한 사용자는 중복 참여할 수 없다.

## 12.3 다녀온 오딧 테스트

- 다녀온 오딧을 생성하면 해당 지역의 visitedCount가 증가한다.
- 다녀온 오딧 삭제 시 지도 summary에 반영된다.
- 대표 사진이 없는 경우 기본 이미지가 반환된다.

## 12.4 가고픈 오딧 테스트

- 가고픈 오딧을 생성하면 해당 지역의 wishCount가 증가한다.
- WISH 상태의 장소를 VISITED로 전환할 수 있다.
- 전환 시 OditRecord가 생성되고 WishPlace의 visitedRecordId가 연결된다.
- 동시에 두 사용자가 전환 요청을 보내도 OditRecord는 하나만 생성된다.

## 12.5 사진 업로드 테스트

- Presigned URL 발급 요청은 인증된 사용자만 가능하다.
- 해당 OditRecord에 접근 권한이 없는 사용자는 사진을 추가할 수 없다.
- 대표 사진은 하나만 설정될 수 있다.

## 12.6 공유 링크 테스트

- 공유 범위가 REGION이면 해당 지역의 오딧만 조회된다.
- 비밀번호가 설정된 링크는 올바른 비밀번호 입력 후 접근 가능하다.
- disabled 상태의 링크는 접근할 수 없다.

## 12.7 캐시 무효화 테스트

- OditRecord 생성 시 해당 지역 summary cache가 삭제된다.
- OditRecord 삭제 시 상위 지역 summary cache가 삭제된다.
- WishPlace 생성 시 wishCount가 갱신된다.
- 대표 사진 변경 시 지도 summary의 representativeImageUrl이 갱신된다.

## 12.8 공간 조회 테스트

- Bounding Box 내부의 오딧만 조회된다.
- Bounding Box 외부의 오딧은 조회되지 않는다.
- 특정 반경 내 장소 조회 시 거리 조건을 만족하는 데이터만 반환된다.

---

## 13. 기술 스택

## 13.1 Backend

- Java 17+
- Spring Boot
- Spring Security
- Spring Data JPA
- QueryDSL
- MySQL + Spatial Index 또는 PostgreSQL + PostGIS
- Redis
- AWS S3 또는 S3 호환 스토리지
- Docker
- GitHub Actions

## 13.2 Frontend

- React 또는 Next.js
- TypeScript
- 지도 라이브러리
- 이미지 업로드 UI
- 모바일 우선 반응형 UI

## 13.3 Infra

- AWS EC2 / ECS / Render / Fly.io 중 선택
- RDS
- S3
- CloudFront
- GitHub Actions CI/CD
- Docker Compose

---

## 14. 향후 개선 사항

## 14.1 검색 및 추천

- 장소 검색 자동완성
- 지역/카테고리/태그 기반 검색
- OpenSearch 또는 Elasticsearch 기반 장소 검색
- 커플의 방문 기록 기반 개인화 추천
- “비 오는 날 갈 만한 성수 카페” 같은 자연어 검색

## 14.2 AI/RAG 확장

- 외부 장소 데이터 수집 파이프라인 구축
- 장소 설명, 리뷰, 태그, 사용자 메모 임베딩
- RAG 기반 맞춤형 데이트 장소 탐색
- 커플 취향을 반영한 데이트 후보 추천
- 기념일 문구 자동 생성
- 커플 연말 리포트 자동 생성

## 14.3 공간 데이터 고도화

- PostGIS 기반 반경 검색
- 지도 줌 레벨별 클러스터링
- 행정구역 polygon 기반 지역 자동 매핑
- 사용자 현재 위치 기반 가까운 가고픈 오딧 추천

## 14.4 수익화 확장

- 고화질 지도 이미지 export
- PDF 커플북 export
- 기념일 공유 페이지
- 프리미엄 테마
- 스티커팩
- 커플 연말 리포트
- 커플 지도 포스터
- 기념일 카드
- 폴라로이드 앨범

## 14.5 모딧 Modit 확장

친구들 모임 장소 조율 앱은 오딧에 섞지 않고, 별도 서비스인 **모딧(Modit)**으로 확장합니다.

> 우리 모두 오딧?  
> 여러 사람의 위치, 시간, 취향을 기반으로 약속 장소를 조율하는 모임 장소 추천 앱

| 구분 | 오딧 Odit | 모딧 Modit |
|---|---|---|
| 대상 | 커플 | 친구/모임 |
| 핵심 가치 | 추억 기록과 데이트 장소 저장 | 약속 장소 조율 |
| 주요 기능 | 지도 기록, 사진, 기념일, 공유 | 위치 계산, 시간 조율, 투표, 후보 추천 |
| 감성 | 러블리, 기록형 | 실용적, 조율형 |
| MVP 여부 | 우선 개발 | 보류/확장 |

---

## 15. GitHub 운영 전략

수익화를 고려한다면 실제 코드는 private으로 관리하고, 포트폴리오용 README는 public으로 분리하는 것을 추천합니다.

## 15.1 추천 레포 구조

```text
Private
- odit-api
- odit-web
- odit-infra

Public
- odit-portfolio
```

## 15.2 Public 포트폴리오 레포에 포함할 것

- 서비스 소개
- 핵심 기능
- ERD 요약
- API 설계 요약
- 아키텍처 다이어그램
- 화면 캡처
- 데모 영상/GIF
- 기술적 의사결정
- 트러블슈팅
- 테스트 전략
- 배포 링크

## 15.3 공개하지 않을 것

- 전체 소스코드
- 운영 DB 구조 전체
- API Key
- 환경변수
- 배포 스크립트 상세
- 결제 연동 코드
- 관리자 기능 코드
- 실제 사용자 데이터
- 비즈니스 지표

---

## 16. 최종 정리

오딧은 단순한 커플 앨범이 아니라, **커플의 장소 기반 추억과 다음 데이트 후보를 지도 위에 쌓아가는 커플 데이트 지도 앱**입니다.

백엔드 포트폴리오 관점에서는 아래 역량을 보여줄 수 있습니다.

1. 커플 스페이스 기반 멀티 사용자 권한 설계
2. 지역 계층 구조 모델링
3. 다녀온 장소와 가고픈 장소의 상태 모델링
4. 지도 Summary 집계 API
5. Spatial Index/PostGIS 기반 공간 데이터 처리 확장성
6. Redis 캐싱과 캐시 무효화 전략
7. JPA Optimistic Locking 기반 동시성 제어
8. Presigned URL 기반 이미지 업로드
9. 공유 링크와 만료/비밀번호 접근 제어
10. 검색 인덱스 및 RAG 기반 장소 탐색 확장성

---

## 17. 개발 착수 문서

Spring Boot 백엔드 구현은 아래 문서를 기준으로 시작합니다.

- [백엔드 기본 규격](docs/backend-spec.md)
- [프로젝트 구조](docs/project-structure.md)
- [TODO 리스트](docs/todo.md)
