# CI/CD 파이프라인

cohi-chat 프로젝트의 CI/CD 파이프라인 구성 및 배포 프로세스 문서입니다.

## 개요

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           GitHub Actions                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   PR to main                    Push to main                            │
│       │                              │                                   │
│       ▼                              ▼                                   │
│   ┌───────┐                    ┌───────────┐                            │
│   │  CI   │                    │   Deploy  │                            │
│   └───┬───┘                    └─────┬─────┘                            │
│       │                              │                                   │
│       ▼                              ├──────────────────┐                │
│  ┌─────────┐                         │                  │                │
│  │ Backend │                         ▼                  ▼                │
│  │  Build  │                   ┌──────────┐      ┌──────────┐           │
│  │  Test   │                   │  Server  │      │  Client  │           │
│  └─────────┘                   │  Deploy  │      │  Deploy  │           │
│       +                        └────┬─────┘      └────┬─────┘           │
│  ┌──────────┐                       │                 │                  │
│  │ Frontend │                       ▼                 ▼                  │
│  │  Build   │                  ┌─────────────────────────┐              │
│  │  Lint    │                  │      AWS EC2            │              │
│  └──────────┘                  │  (Docker Compose)       │              │
│                                └─────────────────────────┘              │
└─────────────────────────────────────────────────────────────────────────┘
```

## 워크플로우

### 1. CI (Continuous Integration)

**파일**: `.github/workflows/ci.yml`
**트리거**: `main` 브랜치로의 Pull Request

| Job | 설명 | 주요 단계 |
|-----|------|-----------|
| `backend` | Backend 빌드 및 테스트 | Java 21 설정 → Gradle 빌드 → 테스트 → 결과 업로드 |
| `frontend` | Frontend 빌드 및 린트 | Node.js 18 설정 → pnpm 설치 → 린트 → 빌드 |

```yaml
# 트리거 조건
on:
  pull_request:
    branches: [main]
```

#### Backend Job
- **환경**: Ubuntu Latest, Java 21 (Temurin)
- **캐시**: Gradle 의존성 캐시
- **아티팩트**: 테스트 결과 (`backend/build/reports/tests/`)

#### Frontend Job
- **환경**: Ubuntu Latest, Node.js 18, pnpm 9
- **검증**: ESLint 검사 + 프로덕션 빌드

---

### 2. Server Deploy (Backend)

**파일**: `.github/workflows/server-deploy-prod.yml`
**트리거**: `main` 브랜치 push (backend 변경 시)

```yaml
on:
  push:
    branches: [main]
    paths:
      - 'backend/**'
      - 'docker-compose.prod.yml'
      - '.github/workflows/server-deploy-prod.yml'
  workflow_dispatch:  # 수동 실행 가능
```

#### 배포 흐름

```
1. Checkout & Build
   └─ Java 21 설정 → Gradle 빌드 (테스트 포함)

2. AWS 인증
   └─ AWS Credentials 설정 (ap-northeast-2)

3. EC2 배포 (SSH)
   ├─ Git pull (최신 코드)
   ├─ S3에서 .env 다운로드
   ├─ Docker 정리 (디스크 공간 확보)
   ├─ Docker 이미지 빌드
   └─ 컨테이너 시작 (redis + backend)
```

#### 주요 특징
- **Concurrency**: 동시 배포 방지 (`cancel-in-progress: true`)
- **Redis 데이터 보호**: `--volumes` 옵션 제거로 Redis 볼륨 유지
- **Health Check**: 30초 대기 후 상태 확인

---

### 3. Client Deploy (Frontend)

**파일**: `.github/workflows/client-deploy-prod.yml`
**트리거**: `main` 브랜치 push (frontend 변경 시)

```yaml
on:
  push:
    branches: [main]
    paths:
      - 'frontend/**'
      - 'docker-compose.prod.yml'
      - '.github/workflows/client-deploy-prod.yml'
  workflow_dispatch:  # 수동 실행 가능
```

#### 배포 흐름

```
1. Checkout & Build
   └─ Node.js 18 설정 → pnpm install → pnpm build

2. AWS 인증
   └─ AWS Credentials 설정 (ap-northeast-2)

3. EC2 배포 (SSH)
   ├─ Git pull (최신 코드)
   ├─ S3에서 .env 다운로드
   ├─ Docker 정리 (볼륨 포함)
   ├─ Docker 이미지 빌드 (--no-cache)
   └─ 컨테이너 시작 (frontend)
```

---

## 인프라 구성

### AWS 리소스

| 리소스 | 용도 |
|--------|------|
| EC2 | 애플리케이션 서버 (Docker 호스트) |
| S3 (`cohi-chat-config`) | 환경 변수 파일 저장 |

### Docker Compose (Production)

```
┌─────────────────────────────────────────┐
│              EC2 Instance               │
├─────────────────────────────────────────┤
│                                         │
│   ┌─────────┐    ┌─────────┐           │
│   │ Frontend│    │ Backend │           │
│   │  :80    │───▶│  :8080  │           │
│   │ (Nginx) │    │ (Spring)│           │
│   └─────────┘    └────┬────┘           │
│                       │                 │
│                       ▼                 │
│                  ┌─────────┐           │
│                  │  Redis  │           │
│                  │  :6379  │           │
│                  └─────────┘           │
│                                         │
│   Volumes:                              │
│   - sqlite-data (DB 영속화)            │
│   - redis-data (세션/캐시 영속화)       │
└─────────────────────────────────────────┘
```

### 서비스 구성

| 서비스 | 이미지 | 포트 | 설명 |
|--------|--------|------|------|
| `frontend` | Custom (Nginx) | 80 | React SPA 서빙, API 프록시 |
| `backend` | Custom (Java 21) | 8080 | Spring Boot API 서버 |
| `redis` | redis:7.2-alpine | 6379 | 세션 저장소, 토큰 블랙리스트 |

---

## Secrets 설정

GitHub Repository Settings → Secrets and variables → Actions에서 설정:

| Secret | 설명 |
|--------|------|
| `AWS_ACCESS_KEY_ID` | AWS IAM Access Key |
| `AWS_SECRET_ACCESS_KEY` | AWS IAM Secret Key |
| `EC2_HOST` | EC2 인스턴스 Public IP/Domain |
| `EC2_USER` | SSH 사용자명 (예: `ubuntu`) |
| `EC2_SSH_KEY` | EC2 SSH Private Key (PEM) |

---

## 환경 변수

### S3 저장 (.env)

```bash
# S3 버킷: cohi-chat-config
# 파일: .env

# Database
SPRING_DATASOURCE_URL=jdbc:sqlite:/app/data/local.db

# JWT
JWT_SECRET=your-jwt-secret

# Redis
REDIS_PASSWORD=your-redis-password

# Google Calendar API
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
```

---

## 수동 배포

GitHub Actions 탭에서 워크플로우 수동 실행 가능:

1. Actions 탭 이동
2. 원하는 워크플로우 선택 (`Server Deploy Production` 또는 `Client Deploy Production`)
3. "Run workflow" 버튼 클릭
4. 브랜치 선택 후 실행

---

## 트러블슈팅

### 디스크 공간 부족

배포 시 Docker 이미지 정리:
```bash
# 프로젝트 관련 이미지만 정리 (다른 프로젝트 영향 없음)
docker system prune -af --filter "label=com.docker.compose.project=cohi-chat"
```

### Redis 연결 실패

Backend 시작 전 Redis health check 확인:
```bash
docker-compose -f docker-compose.prod.yml logs redis
docker exec cohi-chat-redis redis-cli -a $REDIS_PASSWORD ping
```

### 배포 롤백

```bash
# EC2에서 직접 실행
cd ~/cohi-chat
git log --oneline -5  # 커밋 확인
git reset --hard <commit-hash>
docker-compose -f docker-compose.prod.yml up -d --build
```
