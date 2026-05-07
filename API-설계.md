# API 설계

## API Routes 목록

| 메서드 | 경로 | 설명 |
|--------|------|------|
| GET | `/api/activities` | 활동 데이터 목록 조회 (필터 지원) |
| POST | `/api/activities` | 활동 데이터 생성 + 배출량 계산 저장 |
| DELETE | `/api/activities/[id]` | 활동 데이터 삭제 |
| GET | `/api/emission-factors` | 배출계수 목록 조회 |
| GET | `/api/dashboard` | 대시보드 집계 데이터 |

---

## Supabase 스키마

### companies

| 컬럼 | 타입 | 설명 |
|------|------|------|
| id | uuid | PK |
| name | text | 회사명 |
| created_at | timestamptz | 생성일 |

### activities

| 컬럼 | 타입 | 설명 |
|------|------|------|
| id | uuid | PK |
| company_id | uuid | FK → companies |
| year_month | text | YYYY-MM 형식 |
| type | text | 활동 유형 |
| description | text | 활동 설명 |
| quantity | numeric | 활동량 |
| unit | text | 단위 |
| scope | int | 1, 2, 3 |
| created_at | timestamptz | 생성일 |

### emission_factors

| 컬럼 | 타입 | 설명 |
|------|------|------|
| id | uuid | PK |
| activity_type | text | 활동 유형 |
| factor | numeric | 배출계수 (kgCO2e/단위) |
| valid_from | text | 유효 시작 월 |
| valid_to | text | 유효 종료 월 (NULL = 현재) |

### emission_results

| 컬럼 | 타입 | 설명 |
|------|------|------|
| id | uuid | PK |
| activity_id | uuid | FK → activities |
| factor_id | uuid | FK → emission_factors |
| emission_kg | numeric | 배출량 (kgCO2e) |
| calculated_at | timestamptz | 계산 시각 |

---

## 배출계수 버전 관리

- 현재 유효 계수: `valid_to IS NULL`
- 과거 계수 조회: `valid_from <= yearMonth AND (valid_to IS NULL OR valid_to >= yearMonth)`

---

## OpenAPI / Swagger

- `zod-to-openapi`로 Zod 스키마에서 자동 생성
- `/docs` 경로에서 swagger-ui-react로 확인
- 새 스키마 추가 시 `shared/lib/openapi.ts`에 등록 필수
