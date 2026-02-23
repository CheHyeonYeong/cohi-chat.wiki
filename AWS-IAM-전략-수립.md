
  1. 기본 원칙

  최소 권한 원칙 (Least Privilege)

  - 작업에 필요한 최소한의 권한만 부여
  - 와일드카드(*) 사용 최소화

  루트 계정 보호

  - 루트 계정 MFA 필수 활성화
  - 루트 계정 일상 작업 사용 금지
  - 루트 액세스 키 삭제

  2. IAM 구성 요소
  ┌───────────┬─────────────────────────────────────────┐
  │ 구성 요소 │                  용도                   │
  ├───────────┼─────────────────────────────────────────┤
  │ Users     │ 개별 사용자 (개발자, 운영자)            │
  ├───────────┼─────────────────────────────────────────┤
  │ Groups    │ 역할별 사용자 그룹 (Developers, Admins) │
  ├───────────┼─────────────────────────────────────────┤
  │ Roles     │ 서비스/애플리케이션용 (EC2, Lambda 등)  │
  ├───────────┼─────────────────────────────────────────┤
  │ Policies  │ JSON 형식 권한 정의                     │
  └───────────┴─────────────────────────────────────────┘
  3. 권장 구조

  IAM Groups
  ├── Admins          → AdministratorAccess (제한적 인원)
  ├── Developers      → 개발 리소스 접근 권한
  ├── DevOps          → 배포/인프라 관리 권한
  └── ReadOnly        → 조회 전용

  4. 주요 설정 작업

  # AWS CLI로 확인할 수 있는 항목들
  aws iam get-account-summary                    # 계정 요약
  aws iam generate-credential-report             # 자격 증명 보고서
  aws iam list-users                             # 사용자 목록
  aws iam list-roles                             # 역할 목록

  5. 보안 강화 체크리스트

  - 모든 사용자 MFA 활성화
  - 90일 이상 미사용 자격 증명 비활성화
  - 액세스 키 주기적 로테이션 (90일 권장)
  - IAM Access Analyzer 활성화
  - CloudTrail로 IAM 활동 로깅
  - 서비스에는 User 대신 Role 사용

  6. cohi-chat 프로젝트 적용 시

  이 프로젝트를 AWS에 배포한다면:
  ┌──────────┬──────────────────────────────────────────────┐
  │  리소스  │                   IAM Role                   │
  ├──────────┼──────────────────────────────────────────────┤
  │ EC2/ECS  │ 애플리케이션 실행용 Role                     │
  ├──────────┼──────────────────────────────────────────────┤
  │ CI/CD    │ 배포 파이프라인용 Role (GitHub Actions OIDC) │
  ├──────────┼──────────────────────────────────────────────┤
  │ RDS 접근 │ Secrets Manager 연동                         │
  └──────────┴──────────────────────────────────────────────┘



  새 AWS 계정 + 2~5명 팀을 위한 IAM 설정 가이드

  📋 해야 할 일 체크리스트

  [ ] 1단계: 루트 계정 보호
  [ ] 2단계: IAM 사용자 그룹 생성
  [ ] 3단계: 팀원별 IAM 사용자 생성
  [ ] 4단계: CI/CD 전용 사용자 생성
  [ ] 5단계: GitHub Secrets 설정

  ---
  1단계: 루트 계정 보호 (필수)

  AWS 콘솔 → IAM → 보안 자격 증명

  - MFA 활성화 (Google Authenticator 등)
  - 루트 액세스 키 삭제 (있다면)
  - 이후 루트 계정은 결제/계정 설정 외 사용 금지

  ---
  2단계: IAM 그룹 생성

  IAM → 사용자 그룹 → 그룹 생성
  ┌────────────┬─────────────────────┬───────────────────────┐
  │   그룹명   │     연결할 정책     │         용도          │
  ├────────────┼─────────────────────┼───────────────────────┤
  │ Admins     │ AdministratorAccess │ 전체 관리자 (1~2명만) │
  ├────────────┼─────────────────────┼───────────────────────┤
  │ Developers │ 아래 커스텀 정책    │ 개발자                │
  └────────────┴─────────────────────┴───────────────────────┘
  Developers 그룹용 커스텀 정책

  IAM → 정책 → 정책 생성 → JSON 탭:

  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "EC2ReadAndConnect",
        "Effect": "Allow",
        "Action": [
          "ec2:Describe*",
          "ec2-instance-connect:SendSSHPublicKey"
        ],
        "Resource": "*"
      },
      {
        "Sid": "S3ConfigAccess",
        "Effect": "Allow",
        "Action": [
          "s3:GetObject",
          "s3:PutObject",
          "s3:ListBucket"
        ],
        "Resource": [
          "arn:aws:s3:::cohi-chat-config",
          "arn:aws:s3:::cohi-chat-config/*"
        ]
      },
      {
        "Sid": "CloudWatchLogs",
        "Effect": "Allow",
        "Action": [
          "logs:Describe*",
          "logs:Get*",
          "logs:FilterLogEvents"
        ],
        "Resource": "*"
      }
    ]
  }

  정책 이름: CoheChat-Developer-Policy

  ---
  3단계: 팀원 IAM 사용자 생성

  IAM → 사용자 → 사용자 생성

  각 팀원마다:
  1. 사용자 이름: 팀원이름 (예: hyeonyeong)
  2. AWS Management Console 액세스 체크
  3. 적절한 그룹에 추가 (Admins 또는 Developers)
  4. MFA 필수 설정 권장

  ---
  4단계: CI/CD 전용 사용자 생성 ⭐

  현재 가장 중요한 부분입니다.

  IAM → 사용자 → 사용자 생성

  1. 사용자 이름: github-actions-deployer
  2. 프로그래밍 방식 액세스만 (콘솔 액세스 불필요)
  3. 직접 정책 연결 → 새 정책 생성:

  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "S3ConfigRead",
        "Effect": "Allow",
        "Action": [
          "s3:GetObject"
        ],
        "Resource": "arn:aws:s3:::cohi-chat-config/*"
      }
    ]
  }

  정책 이름: CoheChat-CICD-Policy

  4. 액세스 키 생성 → AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY 저장

  ---
  5단계: GitHub Secrets 설정

  GitHub 레포 → Settings → Secrets and variables → Actions
  ┌───────────────────────┬──────────────────────────┐
  │      Secret 이름      │            값            │
  ├───────────────────────┼──────────────────────────┤
  │ AWS_ACCESS_KEY_ID     │ 4단계에서 생성한 키 ID   │
  ├───────────────────────┼──────────────────────────┤
  │ AWS_SECRET_ACCESS_KEY │ 4단계에서 생성한 비밀 키 │
  ├───────────────────────┼──────────────────────────┤
  │ EC2_HOST              │ EC2 퍼블릭 IP            │
  ├───────────────────────┼──────────────────────────┤
  │ EC2_USER              │ ubuntu 또는 ec2-user     │
  ├───────────────────────┼──────────────────────────┤
  │ EC2_SSH_KEY           │ EC2 SSH 프라이빗 키      │
  └───────────────────────┴──────────────────────────┘
  ---
  요약: 최종 구조

  AWS 계정
  ├── 루트 계정 (MFA 필수, 비상시만 사용)
  │
  ├── IAM 그룹
  │   ├── Admins → AdministratorAccess
  │   └── Developers → CoheChat-Developer-Policy
  │
  └── IAM 사용자
      ├── 팀원1 (Admins)
      ├── 팀원2 (Developers)
      ├── 팀원3 (Developers)
      └── github-actions-deployer (CI/CD 전용)




 1단계: 루트 계정 보호

  지금부터 하나씩 따라해 보세요.

  ---
  Step 1-1: AWS 콘솔 접속

  1. https://console.aws.amazon.com 접속
  2. 루트 사용자로 로그인 (이메일 주소로 로그인하는 계정)

  ---
  Step 1-2: IAM 대시보드 이동

  1. 상단 검색창에 IAM 입력
  2. IAM 클릭

  ---
  Step 1-3: MFA 활성화

  1. 왼쪽 메뉴에서 대시보드 클릭
  2. 보안 권장 사항 섹션 확인
  3. "루트 사용자에 MFA 추가" 클릭

  또는:
  1. 오른쪽 상단 계정 이름 클릭
  2. 보안 자격 증명 클릭
  3. MFA 할당 버튼 클릭

  ---
  Step 1-4: MFA 설정

  1. MFA 디바이스 선택 → 인증 관리자 앱 선택 (권장)
  2. 다음 클릭
  3. 디바이스 이름 입력 (예: root-mfa)
  4. QR 코드 표시 클릭
  5. 휴대폰에서 Google Authenticator 또는 Microsoft Authenticator 앱 실행
  6. QR 코드 스캔
  7. 앱에 표시된 6자리 코드 입력 → 30초 기다린 후 → 다음 코드 입력
  8. MFA 추가 클릭

  ---
  Step 1-5: 루트 액세스 키 확인 및 삭제

  1. 보안 자격 증명 페이지에서 스크롤
  2. 액세스 키 섹션 확인
  3. 액세스 키가 있다면 → 작업 → 삭제

  루트 액세스 키가 없으면 정상입니다. 넘어가세요.

  ---
  ✅ 1단계 완료 체크

  - 루트 계정 MFA 활성화됨
  - 루트 액세스 키 없음 (또는 삭제함)


