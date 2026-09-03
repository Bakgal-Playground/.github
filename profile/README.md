# 🔬 Production Engineering Series

> - 실무에서 발생할 수 있는 백엔드 장애 패턴을 **직접 재현**하고 해결하는 실험 시리즈입니다.
> - 기술 사용 자체가 아닌 **재현 → 측정 → 원인 분석 → 해결 → 검증**을 통해 문제 해결 과정을 기록합니다.

**Tech Stack** : Kotlin · Spring Boot · PostgreSQL · Redis · Kafka · Docker Compose · k6 etc.

---

## 실험 목록

### 🗂 Category A. 캐시 & 성능

| 레포 | 핵심 문제 | 상태 | 블로그 |
|------|----------|------|--------|
| [pe-cache-stampede](https://github.com/Bakgal-Playground/pe-cache-stampede) | 동시 Cache Miss → DB 부하 집중 | 🟨 진행중 | - |

### 🗂 Category B. 데이터베이스 & 동시성

| 레포 | 핵심 문제 | 상태 | 블로그 |
|------|----------|------|--------|
| [pe-db-hot-row-lock](https://github.com/Bakgal-Playground/pe-db-hot-row-lock) | 동일 Row 동시 갱신 → Lock Contention | ⬜ 예정 | - |

### 🗂 Category C. 데이터 정합성 & 메시징

| 레포 | 핵심 문제 | 상태 | 블로그 |
|------|----------|------|--------|
| [pe-distributed-idempotency](https://github.com/Bakgal-Playground/pe-distributed-idempotency) | 재시도·중복 메시지 → 중복 처리 | ⬜ 예정 | - |
| [pe-transactional-outbox](https://github.com/Bakgal-Playground/pe-transactional-outbox) | DB 변경 + 메시지 발행 → Dual Write 정합성 문제 | ⬜ 예정 | - |

### 🗂 Category D. 장애 전파 & 시스템 보호

| 레포 | 핵심 문제 | 상태 | 블로그 |
|------|----------|------|--------|
| [pe-resilience-circuit-breaker](https://github.com/Bakgal-Playground/pe-resilience-circuit-breaker) | 외부 API 지연 → 내부 자원 고갈 및 장애 전파 | ⬜ 예정 | - |
| [pe-resilience-retry-storm](https://github.com/Bakgal-Playground/pe-resilience-retry-storm) | 일제 Retry → 장애 시스템 부하 증폭 | ⬜ 예정 | - |
| [pe-overload-protection](https://github.com/Bakgal-Playground/pe-overload-protection) | 처리 한계 이상의 요청 → 시스템 전체 성능 저하 | ⬜ 예정 | - |

### 🗂 Category E. 배치 & 운영

| 레포 | 핵심 문제 | 상태 | 블로그 |
|------|----------|------|--------|
| [pe-large-batch-processing](https://github.com/Bakgal-Playground/pe-large-batch-processing) | 대량 데이터 일괄 처리 → 메모리·장기 Transaction·재처리 문제 | ⬜ 예정 | - |
| [pe-distributed-scheduler](https://github.com/Bakgal-Playground/pe-distributed-scheduler) | 다중 인스턴스 → 배치 중복 실행 | ⬜ 예정 | - |

---

## 진행 현황

![완료](https://img.shields.io/badge/완료-0%2F9-brightgreen)
![진행중](https://img.shields.io/badge/진행중-1%2F9-yellow)
![예정](https://img.shields.io/badge/예정-8%2F9-lightgrey)

---

## 실험 방식

모든 실험은 동일한 사이클로 진행합니다.

```text
문제 정의 → 재현 → 측정 → 원인 분석 → 해결 → 검증 → 기록
```

각 실험에서는 가능한 경우 **TPS · p95/p99 Latency · Error Rate · Query · Connection · Lock · JVM/Infrastructure Metric** 등을 측정하여 해결 전후를 비교합니다.

측정하지 않은 결과나 직접 검증하지 않은 내용은 성과로 기록하지 않습니다.

---

## 진행 순서

```text
Cache Stampede
      ↓
DB Hot Row / Concurrency
      ↓
Idempotency
      ↓
Transactional Outbox
      ↓
External API Failure
      ↓
Retry Storm
      ↓
Large Batch Processing
      ↓
Distributed Scheduler
      ↓
Overload Protection
```

새로운 기술을 먼저 선택하지 않습니다.

```text
문제 → 재현 → 원인 → 대안 비교 → 기술 선택 → 검증
```

---

## 공통 실행 환경

각 레포는 독립적으로 실행할 수 있습니다.

```bash
git clone https://github.com/Bakgal-Playground/{repo-name}
cd {repo-name}
docker-compose up -d
./gradlew bootRun --args='--spring.profiles.active=problem'
```
