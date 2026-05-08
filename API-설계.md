# API 설계

## API Routes 목록

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET | `/api/companies` | 회사 목록 조회 |
| GET | `/api/activities` | 활동 데이터 목록 조회 (필터 지원) |
| POST | `/api/activities` | 활동 데이터 생성 + 배출량 계산 저장 (RPC 트랜잭션) |
| DELETE | `/api/activities/[id]` | 활동 데이터 삭제 (emission_results CASCADE 자동 삭제) |
| GET | `/api/factors` | 배출계수 목록 조회 |
| GET | `/api/emission-results` | 배출량 결과 조회 (회사/기간 필터) |
| GET | `/api/posts` | 공시 게시물 목록 조회 |
| POST | `/api/posts` | 공시 게시물 생성 |
| DELETE | `/api/posts/[id]` | 공시 게시물 삭제 |
| GET | `/api/docs` | OpenAPI 3.0 JSON spec (Zod 스키마에서 자동 생성, `force-static`) |

모든 Route에 지연 시뮬레이션 적용 (`200 + Math.random() * 600ms`).
POST/DELETE는 추가로 15% 확률 실패 시뮬레이션 (`src/app/api/_store.ts`).

> **구현 상태**: 전체 구현 완료 (PR #6)

---

## Supabase 스키마

### companies

| 컬럼 | 타입 | 설명 |
|------|------|------|
| id | uuid | PK |
| name | text | 회사명 |
| country | text | 국가 (기본값 'KR') |
| created_at | timestamptz | 생성일 |

### emission_factors

| 컬럼 | 타입 | 설명 |
|------|------|------|
| id | uuid | PK |
| category | text | 머신 키 (e.g. `electricity_kepco`) |
| name | text | 표시 레이블 (e.g. `전기 (한국전력 기본값)`) |
| activity_type | activity_type_enum | 활동 유형 |
| factor | numeric | 배출계수 (kgCO2e/단위) |
| unit | text | 단위 |
| scope | int | 1, 2, 3 |
| valid_from | text | 유효 시작 월 (YYYY-MM) |
| valid_to | text\|null | 유효 종료 월 (NULL = 현재 활성) |
| source | text | 출처 |
| created_at | timestamptz | 생성일 |

유니크 제약: `(category) WHERE valid_to IS NULL` — 카테고리당 활성 계수 1개만 허용.

`activity_type_enum` 값: `electricity` / `raw_material` / `transport` (과제 스펙 기준 3개).
초기 마이그레이션엔 `fuel`/`waste`가 포함되어 있었으나 스펙 정합성을 위해
`20260508000000_remove_fuel_waste_from_activity_type.sql` 에서 enum을 재생성하며 제거.
이때 enum 시그니처를 사용하는 `create_activity_with_emission` RPC를 명시적으로 drop 후 재생성한다.

### activities

| 컬럼 | 타입 | 설명 |
|------|------|------|
| id | uuid | PK |
| company_id | uuid | FK → companies |
| date | date | 활동일 (YYYY-MM-DD) |
| year_month | text | YYYY-MM (BEFORE INSERT 트리거로 자동 설정) |
| type | activity_type_enum | 활동 유형 |
| description | text | 활동 설명 |
| factor_category | text | 사용 배출계수 카테고리 |
| quantity | numeric | 활동량 |
| unit | text | 단위 |
| scope | int | 1, 2, 3 |
| created_at | timestamptz | 생성일 |

> `year_month`는 PostgreSQL GENERATED ALWAYS 대신 BEFORE INSERT/UPDATE 트리거로 구현.
> `to_char(date, 'YYYY-MM')` 함수가 STABLE(로케일 의존)이어서 IMMUTABLE 요건 불충족.

### emission_results

| 컬럼 | 타입 | 설명 |
|------|------|------|
| id | uuid | PK |
| activity_id | uuid | FK → activities |
| factor_id | uuid | FK → emission_factors |
| company_id | uuid | FK → companies |
| year_month | text | YYYY-MM |
| quantity | numeric | 활동량 |
| factor | numeric | 적용 배출계수 스냅샷 |
| emission_kg_co2e | numeric | 배출량 (kgCO2e) |
| scope | int | 1, 2, 3 |
| calculated_at | timestamptz | 계산 시각 |

활동 저장 시 함께 저장. 배출계수 변경 시 재계산 가능 (원본 `activities`는 불변).

### posts

| 컬럼 | 타입 | 설명 |
|------|------|------|
| id | uuid | PK |
| title | text | 게시물 제목 |
| resource_uid | uuid | FK → companies |
| date_time | text | YYYY-MM 형식 |
| content | text | 내용 |
| created_at | timestamptz | 생성일 |

---

## 배출계수 버전 관리

- 현재 유효 계수: `valid_to IS NULL`
- 과거 계수 조회: `valid_from <= yearMonth AND (valid_to IS NULL OR valid_to >= yearMonth)`
- 히스토리 유지: 구 계수는 `valid_to`를 설정하고, 신규 계수를 INSERT

---

## POST /api/activities — 트랜잭션 처리

`activities` + `emission_results` 저장은 `create_activity_with_emission` PostgreSQL 함수(RPC)로 처리.
중간 단계 실패 시 전체 롤백 보장. `scope`는 서버가 `emission_factors.scope`에서 자동 결정.

```ts
// 클라이언트 입력 — scope 불필요
const input: CreateActivityInput = {
  companyId, date, type, description, factorCategory, quantity, unit
};

// RPC 단일 호출로 트랜잭션 처리
await supabaseAdmin.rpc('create_activity_with_emission', {
  p_company_id: input.companyId,
  p_date: input.date,
  // ...
});
```

에러 코드:
- `FACTOR_NOT_FOUND` → 422 (배출계수 없음)
- 그 외 → 500

---

## supabase-js 타입 호환 주의사항

`database.ts`의 각 테이블 정의에 `Relationships: []` 필드가 필수다.
supabase-js v2의 `GenericTable` 타입이 이 필드를 요구하며, 없으면 `.insert()` 파라미터 타입이 `never[]`로 추론된다.

---

## API 클라이언트

`src/shared/lib/api.ts` — 브라우저용 fetch 래퍼.

```ts
import { api } from '@/shared/lib/api';

const companies = await api.getCompanies();
const activities = await api.getActivities({ companyId, yearMonth });
await api.createActivity(input);
```

모든 오류는 `ApiError` 클래스로 래핑 (`status`, `message` 포함).

---

## OpenAPI / Swagger

### 자동 생성 흐름

```
shared/types/*.ts (Zod 스키마)
  → shared/lib/openapi.ts (OpenAPIRegistry 등록 + OpenApiGeneratorV3)
    → /api/docs (force-static JSON spec)
      → /docs (swagger-ui-react 시각화)
```

`@asteasolutions/zod-to-openapi`의 `extendZodWithOpenApi(z)` 적용 후
스키마 10종(`Scope`, `ActivityType`, `Company`, `CreateActivityInput`, `Activity`,
`EmissionFactor`, `EmissionResult`, `GhgEmission`, `CreatePostInput`, `Post`)을
`registry.register()` 로 등록하고, 9개 엔드포인트를 `registry.registerPath()` 로 정의한다.

### 등록 위치 — 단일 진입점

각 `shared/types/*.ts` 파일에서 `.openapi()` 를 호출하지 않고, 모든 OpenAPI 메타데이터는
`shared/lib/openapi.ts` 한 곳에서 처리한다.

| 방식 | 장점 | 단점 |
| --- | --- | --- |
| 타입 파일에 분산 | 도메인 응집 | `extendZodWithOpenApi(z)` 호출 시점 강결합, 번들·테스트 부담 |
| **단일 진입점 (현재)** | 타입 파일은 순수 Zod 유지, OpenAPI는 한곳에서 관리 | 스키마-엔드포인트가 분리됨 |

### `/api/docs` — `force-static`

OpenAPI spec은 빌드 산출물의 일부로 처리한다. 매 요청마다 generate 하지 않고,
`export const dynamic = 'force-static'` 로 빌드 시 1회 prerender.
스키마가 바뀌면 재빌드 필요.

### `/docs` 페이지 — 서버 컴포넌트 + dynamic ssr:false

`app/docs/page.tsx` 는 서버 컴포넌트(CLAUDE.md 규칙 준수)로 유지하고,
`features/api-docs/container/SwaggerDocsContainer` 가 `next/dynamic` + `ssr: false` 로
`SwaggerDocsView` (`'use client'` + swagger-ui-react) 를 클라이언트 전용 로드한다.
swagger-ui-react 가 브라우저 DOM API에 의존하기 때문이다.

### 신규 스키마 추가 시 절차

1. `shared/types/*.ts` 에 Zod 스키마 작성 (메타데이터 추가 불필요)
2. `shared/lib/openapi.ts` 의 `registry.register('Name', Schema)` 에 추가
3. 새 엔드포인트라면 `registry.registerPath()` 로 path 정의
4. 빌드 → `/docs` 에서 자동 반영 확인

### `/docs` 페이지 레이아웃 분리

`/docs` 는 swagger-ui-react 의 라이트 테마와 사이드바(다크) 가 시각 충돌해서, `app/(app)/` route group 밖에 별도로 둔다. 자체 `app/docs/layout.tsx` 가 미니 헤더(HanaLoop 로고 + "대시보드로" 링크)만 들고 본문은 흰 배경 풀폭으로 렌더링한다. 자세한 책임 분리는 [아키텍처](아키텍처) 페이지의 "Route Group 분리" 섹션 참조.

---

## 공통 스키마 — `YearMonthSchema`

YYYY-MM 형식은 12군데 이상에서 쓰이므로 `shared/types/common.ts` 에 단일 출처를 두고 모든 곳에서 import 한다.

```ts
// shared/types/common.ts
export const YearMonthSchema = z
  .string()
  .regex(/^\d{4}-(0[1-9]|1[0-2])$/, 'YYYY-MM 형식이어야 합니다');
```

월 범위(01-12) 를 정규식으로 강제해 `2026-99` 같은 잘못된 입력을 거부한다. `activity / emission / factor / post` 스키마와 `openapi.ts` 의 query 검증이 모두 이 스키마를 사용한다.
