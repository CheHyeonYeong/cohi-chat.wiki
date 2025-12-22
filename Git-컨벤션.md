# Git 컨벤션

## 브랜치 전략

### 브랜치 네이밍
- **형식**: `이름_issuenum`
- **예시**: `chy_1`, `khs_23`

### 브랜치 플로우
```
feature branch → qa branch → main branch
```

1. 이슈별로 브랜치 생성
2. 개발 완료 후 qa branch에 merge (상시)
3. 코드리뷰 완료 후 main에 PR

## 커밋 메시지 컨벤션

### 형식
```
(깃모지) type : 제목

- 상세 내용 1
- 상세 내용 2
```

### Type 종류
- `feat` : 새로운 기능 추가
- `fix` : 버그 수정
- `refactor` : 코드 리팩토링
- `docs` : 문서 수정
- `test` : 테스트 코드
- `chore` : 빌드, 설정 변경
- `style` : 코드 포맷팅

### 예시
```
✨ feat : 데이터베이스 연결 설정 및 모델 관계 추가

- SQLAlchemy 비동기 엔진 및 세션 팩토리 설정 추가
- User 모델에 bookings 관계 추가 (게스트 예약)
- Calendar 모델에 TimeSlot 관계 주석 추가
```

## 코드리뷰

- PR에서 코드리뷰 진행
- 최소 1명 이상의 Approve 필요
- 리뷰 완료 후 merge

## 참고
- [브랜치 전략 상세](브랜치-전략)
- [커밋 메시지 상세](커밋-메시지-컨벤션)
- [PR 가이드](PR-가이드)