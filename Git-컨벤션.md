
# Git 컨벤션

## 1. 브랜치 전략

### 브랜치 네이밍
```
{개발자이름}_{이슈번호}
```

**예시**
- `chy_1` - 1번 이슈
- `khs_23` - 다른 개발자의 23번 이슈

### 브랜치 플로우
```
feature branch → qa branch → main branch
      (merge)         (PR + Review)
```

**작업 흐름**
1. **개발 시작**: 이슈별로 feature 브랜치 생성
2. **개발 완료**: qa 브랜치에 merge (상시 가능)
3. **리뷰 요청**: feature branch에서 main으로 PR 생성
4. **배포**: 리뷰 완료 후 main에 squash merge

---

## 2. 커밋 메시지 컨벤션

### 기본 형식
```
{type}: {제목}

- {상세 내용 1}
- {상세 내용 2}
```

### Type 종류

| Type | 설명 | 예시 |
|------|------|------|
| `feat` | 새로운 기능 추가 | 로그인 API 구현 |
| `fix` | 버그 수정 | NPE 오류 수정 |
| `refactor` | 코드 리팩토링 | 서비스 레이어 분리 |
| `docs` | 문서 수정 | README 업데이트 |
| `test` | 테스트 코드 | 유저 API 테스트 추가 |
| `chore` | 빌드, 설정 변경 | Gradle 의존성 추가 |
| `style` | 코드 포맷팅 | 불필요한 공백 제거 |

### 커밋 메시지 예시

#### 좋은 예시
```
feat: 데이터베이스 연결 설정 및 모델 관계 추가

- SQLAlchemy 비동기 엔진 및 세션 팩토리 설정 추가
- User 모델에 bookings 관계 추가 (게스트 예약)
- Calendar 모델에 TimeSlot 관계 주석 추가
```

```
fix: 예약 중복 생성 버그 수정

- 동일 시간대 중복 예약 체크 로직 추가
- 트랜잭션 격리 수준을 SERIALIZABLE로 변경
```

#### 나쁜 예시
```
수정
```
```
feat: 기능 추가
```

---

## 3. Pull Request 규칙

### PR 생성 시
- **대상**: feature branch → main 브랜치로 생성
- **제목**: (Type) : issue_num title
- **설명**: 변경 사항, 테스트 방법, 관련 이슈 번호 포함

### 코드 리뷰
- **필수**: 최소 1명 이상의 Approve
- **시간**: 리뷰는 24시간 이내 완료 권장
- **피드백**: 건설적이고 구체적으로

### 머지 방식
- **방법**: Squash merge만 사용
- **커밋 메시지**: PR 제목과 설명 활용
- **브랜치 삭제**: 머지 후 자동 삭제

---

## 4. GitHub 설정

### Pull Request 설정
```
Settings → Pull Requests
```


- ✅ **Allow squash merging**: 체크
- ✅ **Automatically delete head branches**

- ✅ **Always suggest updating pull request branches**
- ✅ **Allow auto-merge**: 편의성 향상

---

## 5. 작업 흐름 예시

### 일반적인 개발 플로우

```bash
# 1. 이슈 확인 및 브랜치 생성
git checkout -b chy_42

# 2. 개발 진행
# ... 코딩 ...

# 3. 커밋
git add .
git commit -m "feat: 유저 프로필 조회 API 구현

- GET /api/users/{id} 엔드포인트 추가
- UserDto 및 매퍼 구현
- 존재하지 않는 유저 예외 처리 추가"

# 4. qa 브랜치에 merge
git checkout qa
git merge chy_42
git push origin qa

# 5. GitHub에서 PR 생성 (qa → main)
# 6. 코드 리뷰 진행
# 7. Approve 후 Squash merge
```

---

## 참고 링크

- [[브랜치 전략 상세](https://claude.ai/chat/5ad68fee-310a-49e2-89b9-44ccd250e298#)](#)
- [[커밋 메시지 컨벤션](https://claude.ai/chat/5ad68fee-310a-49e2-89b9-44ccd250e298#)](#)
- [[PR 가이드](https://claude.ai/chat/5ad68fee-310a-49e2-89b9-44ccd250e298#)](#)
- [[GitHub 공식 문서](https://docs.github.com/)](https://docs.github.com/)

