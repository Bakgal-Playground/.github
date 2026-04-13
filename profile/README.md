# 🔬 Production Engineering Series

> - 실무에서 발생하는 장애 패턴을 **직접 재현**하고, 코드/인프라 레벨에서 해결하는 실험 시리즈입니다.</br>
> - 이론 학습이 아닌 **재현 → 측정 → 해결 → 기록** 사이클을 통해 문제 해결 능력을 증명합니다.

**Tech Stack** : Kotlin · Spring Boot · Redis · Kafka · PostgreSQL · Docker Compose · k6 etc.

---

## 실험 목록

### 🗂 Category A. 캐시 & 성능

| 레포 | 핵심 문제 | 상태 | 블로그 |
|------|----------|------|--------|
| [pe-cache-stampede](https://github.com/Bakgal-Playground/pe-cache-stampede) | TTL 동시 만료 → DB 폭격 | ⬜ 예정 | - |
| [pe-cache-warming](https://github.com/Bakgal-Playground/pe-cache-warming) | 배포 직후 Cold Start 트래픽 | ⬜ 예정 | - |
| [pe-cache-inconsistency](https://github.com/Bakgal-Playground/pe-cache-inconsistency) | DB 업데이트 후 캐시 불일치 | ⬜ 예정 | - |

### 🗂 Category B. 데이터베이스

| 레포 | 핵심 문제 | 상태 | 블로그 |
|------|----------|------|--------|
| [pe-db-n-plus-one](https://github.com/Bakgal-Playground/pe-db-n-plus-one) | ORM Lazy Loading → 쿼리 폭발 | ⬜ 예정 | - |
| [pe-db-hot-row-lock](https://github.com/Bakgal-Playground/pe-db-hot-row-lock) | 동시 재고 차감 → 데드락 | ⬜ 예정 | - |
| [pe-db-connection-pool](https://github.com/Bakgal-Playground/pe-db-connection-pool) | Slow Query → 커넥션 풀 고갈 | ⬜ 예정 | - |
| [pe-db-zero-downtime-migration](https://github.com/Bakgal-Playground/pe-db-zero-downtime-migration) | 롤링 배포 중 스키마 변경 장애 | ⬜ 예정 | - |

### 🗂 Category C. 분산 시스템

| 레포 | 핵심 문제 | 상태 | 블로그 |
|------|----------|------|--------|
| [pe-distributed-idempotency](https://github.com/Bakgal-Playground/pe-distributed-idempotency) | 재시도로 인한 중복 결제 | ⬜ 예정 | - |
| [pe-distributed-lock](https://github.com/Bakgal-Playground/pe-distributed-lock) | 다중 인스턴스 동시성 충돌 | ⬜ 예정 | - |
| [pe-distributed-scheduler](https://github.com/Bakgal-Playground/pe-distributed-scheduler) | 배치 스케줄러 중복 실행 | ⬜ 예정 | - |
| [pe-distributed-event-ordering](https://github.com/Bakgal-Playground/pe-distributed-event-ordering) | Kafka 파티션 키 미설정 → 순서 역전 | ⬜ 예정 | - |

### 🗂 Category D. 장애 전파 & 회복

| 레포 | 핵심 문제 | 상태 | 블로그 |
|------|----------|------|--------|
| [pe-resilience-circuit-breaker](https://github.com/Bakgal-Playground/pe-resilience-circuit-breaker) | 외부 API 지연 → 스레드풀 고갈 | ⬜ 예정 | - |
| [pe-resilience-graceful-shutdown](https://github.com/Bakgal-Playground/pe-resilience-graceful-shutdown) | 배포 중 처리 중인 요청 유실 | ⬜ 예정 | - |
| [pe-resilience-retry-storm](https://github.com/Bakgal-Playground/pe-resilience-retry-storm) | 일제 재시도 → 복구 중인 서버 재폭격 | ⬜ 예정 | - |

### 🗂 Category E. 관찰가능성

| 레포 | 핵심 문제 | 상태 | 블로그 |
|------|----------|------|--------|
| [pe-observability-tracing](https://github.com/Bakgal-Playground/pe-observability-tracing) | MSA 환경 요청 추적 불가 | ⬜ 예정 | - |
| [pe-observability-alerting](https://github.com/Bakgal-Playground/pe-observability-alerting) | 장애 발생 후에야 감지 | ⬜ 예정 | - |

### 🗂 Category F. 운영 & 배포

| 레포 | 핵심 문제 | 상태 | 블로그 |
|------|----------|------|--------|
| [pe-ops-memory-leak](https://github.com/Bakgal-Playground/pe-ops-memory-leak) | ThreadLocal 미클리어 → 24시간 후 OOM | ⬜ 예정 | - |
| [pe-ops-timezone](https://github.com/Bakgal-Playground/pe-ops-timezone) | 서버 이전 후 시간 데이터 오염 | ⬜ 예정 | - |

---

## 진행 현황

![완료](https://img.shields.io/badge/완료-0%2F18-brightgreen)
![진행중](https://img.shields.io/badge/진행중-0%2F18-yellow)
![예정](https://img.shields.io/badge/예정-18%2F18-lightgrey)

---

## 실험 방식

모든 실험은 동일한 사이클로 진행됩니다.

```
1. 문제 정의  — 어떤 조건에서 어떤 장애가 발생하는가
2. 재현       — Docker Compose + k6로 로컬에서 직접 재현
3. 측정       — Before 수치 기록 (응답시간, 쿼리 수, 에러율)
4. 해결       — 코드/인프라 레벨 해결책 2~3가지 구현 및 비교
5. 검증       — After 수치 재측정
6. 기록       — README + 블로그 포스트
```

## 공통 실행 환경

각 레포는 독립적으로 실행 가능합니다.

```bash
git clone https://github.com/Bakgal-Playground/{repo-name}
cd {repo-name}
docker-compose up -d
./gradlew bootRun --args='--spring.profiles.active=problem'
```
