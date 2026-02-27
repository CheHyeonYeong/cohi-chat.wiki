## 1. 아키텍처 개요 (Overview)

본 문서는 **cohi-chat** 프로젝트의 보안 아키텍처와 구현 상세를 다룹니다.
우리는 현대적인 웹 서비스의 표준인 **JWT(JSON Web Token)** 기반 무상태(Stateless) 인증 아키텍처를 채택했습니다. 이로 인해 발생할 수 있는 보안 취약점을 **Redis 블랙리스트**와 **RTR(Refresh Token Rotation)** 전략으로 보완했습니다.

### 기술 스택

* **Backend**: Spring Boot, Spring Security, Redis
* **Frontend**: React (Vite), Fetch API (Custom HttpClient)
* **Protocol**: OAuth 2.0 (Google, Kakao), Local Auth

---

## 2. 세션(Session) vs JWT: 왜 JWT인가?

| 구분 | Session | JWT |
| --- | --- | --- |
| **저장소** | 서버 메모리/DB (Stateful) | 클라이언트 (Stateless) |
| **확장성** | 서버 간 세션 동기화 필요 (복잡함) | 서버 확장 용이 (단순함) |
| **보안성** | 서버에서 즉시 무효화 가능 | 만료 전 무효화 어려움 (블랙리스트 필요) |

### [결정 근거]

1. **확장성(Scalability)**: 트래픽 증가 시 서버를 수평적으로 확장(Scale-out)하는 데 제약이 없습니다.
2. **결합도 낮춤(Decoupling)**: 다양한 클라이언트(Web, Mobile)에 동일한 인증 로직을 제공합니다.
3. **구현 상세**: `SecurityConfig.java`에서 무상태성을 명시합니다.
```java
.sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))

```



---

## 3. 핵심 코드 동작 원리 분석 (Code Analysis)

### 3.1 필터 체인(Filter Chain) 내 JWT 검증 및 블랙리스트 제어

모든 API 요청은 `JwtAuthenticationFilter`를 거치며, 블랙리스트 확인이 가장 먼저 이루어집니다.

```java
// JwtAuthenticationFilter.java (주요 로직 추출)
@Override
protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain) {
    // 1. 요청 헤더에서 Bearer 토큰 추출
    String token = TokenUtil.resolveToken(request);

    // 2. 토큰 기본 검증 (변조 및 만료 여부)
    if (token != null && jwtTokenProvider.validateToken(token)) {
        try {
            // [결정 포인트] 블랙리스트(로그아웃된 토큰) 확인이 인증 객체 생성보다 먼저 수행됨
            if (isBlacklisted(token)) {
                SecurityContextHolder.clearContext(); // 블랙리스트 발견 시 즉시 인증 무효화
            } else {
                // 3. 유효한 토큰이면 SecurityContext에 인증 정보 저장
                Authentication auth = jwtTokenProvider.getAuthentication(token);
                SecurityContextHolder.getContext().setAuthentication(auth);
            }
        } catch (Exception e) {
            SecurityContextHolder.clearContext();
        }
    }
    chain.doFilter(request, response);
}

```

> **Proof**: 블랙리스트 확인(`isBlacklisted`)이 `getAuthentication`보다 앞서 수행되어, 이미 로그아웃된 토큰으로 불필요한 인증 객체를 생성하지 않도록 설계되었습니다.

### 3.2 원자적 토큰 재발급 로직 (RTR & Transactional)

Refresh Token 탈취를 방지하기 위해 **RTR(Refresh Token Rotation)** 전략을 사용하며, 정합성을 위해 데이터베이스 트랜잭션을 적용했습니다.

```java
// MemberService.java (refreshAccessToken 메서드)
@Transactional // [결정 포인트] RT 교체 과정의 원자성(Atomicity) 보장
public RefreshTokenResponseDTO refreshAccessToken(String refreshTokenValue) {
    // 1. 전달받은 RT 검증 및 사용자 식별
    String verifiedUsername = jwtTokenProvider.getUsernameFromToken(refreshTokenValue);

    // 2. 무차별 대입 공격 방지를 위한 Rate Limit 체크
    rateLimitService.checkRateLimit("refresh:" + verifiedUsername);

    // 3. RT Rotation 실행: 기존 RT 삭제 후 새 RT 발급
    refreshTokenRepository.deleteById(verifiedUsername); // [RTR Step 1] 기존 토큰 폐기

    String newRefreshTokenValue = jwtTokenProvider.createRefreshToken(verifiedUsername);
    RefreshToken newRefreshToken = RefreshToken.create(
        TokenHashUtil.hash(newRefreshTokenValue), verifiedUsername, ...
    );
    refreshTokenRepository.save(newRefreshToken); // [RTR Step 2] 새 토큰 저장

    // 4. 새로운 AT와 함께 반환
    return RefreshTokenResponseDTO.builder()
        .accessToken(jwtTokenProvider.createAccessToken(...))
        .refreshToken(newRefreshTokenValue)
        .build();
}

```

> **Proof**: `@Transactional` 어노테이션을 통해 토큰 삭제 후 저장 전 서버가 장애가 나더라도 데이터 정합성이 깨지지 않도록 보장합니다.

### 3.3 프런트엔드 Race Condition 해결 (Promise Locking)

비동기 환경에서 여러 API가 동시에 401 에러를 받을 때, 중복된 재발급 요청이 나가는 것을 방지하기 위해 **Promise Locking**을 구현했습니다.

```typescript
// httpClient.ts (클라이언트 요청 최적화)
let refreshPromise: Promise<string | null> | null = null; // [결정 포인트] 공유 Promise

async function doRequest<T>(url: string, options: HttpClientOptions, isRetry = false): Promise<T> {
    const response = await fetch(url, { ...options, headers, body });

    // 401 에러 발생 시 처리
    if (response.status === 401 && !isRetry) {
        // [결정 포인트] 이미 누군가 갱신을 시도 중이라면 그 Promise를 같이 기다림
        const newToken = await tryRefreshToken();

        if (newToken) {
            // 갱신 성공 시 새로운 토큰으로 원래 요청을 1회 재시도
            return doRequest<T>(url, options, true);
        }
        // 갱신 실패 시(RT 만료 등) 인증 정보 완전 삭제 및 로그인 페이지 유도
        clearAuthTokens();
        throw new Error('인증이 만료되었습니다.', { cause: 401 });
    }
    // ... 생략
}

function tryRefreshToken(): Promise<string | null> {
    if (!refreshPromise) {
        // 첫 번째 401 요청이 들어왔을 때만 실제 API 호출
        refreshPromise = performRefresh().finally(() => {
            refreshPromise = null; // 작업 완료 후 Lock 해제
        });
    }
    return refreshPromise;
}

```

> **Proof**: `tryRefreshToken`이 반환하는 것은 항상 동일한 `refreshPromise`이므로, 동시에 10개의 API가 실패하더라도 서버에는 단 1번의 `/refresh` 요청만 전달됩니다.

---

## 4. 보안 요약 (Security Highlights)

1. **Password Security**: BCryptPasswordEncoder를 사용하여 단방향 해시 암호화 적용.
2. **Storage Security**: 토큰 원문을 DB에 저장하지 않고 `TokenHashUtil`로 해싱하여 관리 (DB 탈취 시 대비).
3. **Role-Based Access**: `@PreAuthorize("hasRole('HOST')")` 등을 통한 메서드 레벨의 세밀한 인가 제어.
4. **CORS Policy**: 허용된 오리진 패턴과 자격 증명(Credentials)을 명시적으로 관리하여 CSRF 공격 방어 기반 마련.

---

## 5. 설계 고려사항 및 기술적 FAQ (Design Considerations)

### Q1: JWT의 무상태성을 유지하면서 블랙리스트를 쓰면 결국 서버가 상태를 갖는 것(Stateful) 아닌가요?

> "엄밀히 말하면 그렇습니다. 하지만 모든 사용자의 세션을 유지하는 방식과 달리, 로그아웃한 사용자의 만료되지 않은 토큰만 한시적으로 저장하기 때문에 서버 부하가 훨씬 적습니다. 특히 인메모리 DB인 Redis를 활용해 무상태성의 이점과 보안성을 절충한 설계입니다." (참고: [[RFC 7519 - JSON Web Token](https://tools.ietf.org/html/rfc7519)](https://tools.ietf.org/html/rfc7519))

### Q2: RTR 방식에서 공격자가 정상 사용자보다 먼저 토큰을 갱신해버리면 어떻게 되나요?

> "그 경우 정상 사용자가 갱신을 시도할 때 이미 폐기된 RT가 되어버려 실패하게 됩니다. 우리 시스템은 이 시나리오를 감지하여 해당 사용자의 모든 RT를 무효화하고 재로그인을 요구함으로써, 이상 징후를 즉시 차단하는 정책을 가질 수 있는 기반을 마련해 두었습니다."

### Q3: 프런트엔드에서 토큰을 어디에 저장하며 그 이유는 무엇인가요?

> "현재는 `localStorage`를 사용하고 있습니다. 이는 XSS 공격에 노출될 수 있는 위험이 있음을 인지하고 있습니다. 따라서 대안으로 `HttpOnly Cookie` 사용을 검토할 수 있으며, 현재 구조에서는 백엔드에서 `Rate Limit`과 RTR을 통해 토큰 탈취 시의 피해 범위를 최소화하고 있습니다." (참고: [[RFC 6750 - Bearer Token Usage](https://tools.ietf.org/html/rfc6750)](https://tools.ietf.org/html/rfc6750))