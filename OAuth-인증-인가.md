<hr>
<h1>RCA + NestJS로 해본 간단한 로그인 테스트</h1>
<p><a href="https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/a449d66d-2e7d-494f-ab31-231abd0dd892/OAuth.mp4">OAuth.mp4</a></p>
<p><a href="https://github.com/do0ori/login-with-OAuth">GitHub - do0ori/login-with-OAuth</a></p>
<h2>Info</h2>
<ul>
<li>
<p>각 OAuth별 기초 셋업부터 auth logic을 정리한 diagram까지 <code>[README.md](&lt;https://github.com/do0ori/login-with-OAuth/blob/main/README.md&gt;)</code>에 정리</p>
</li>
<li>
<p>RCA 및 NestJS로 구현</p>
</li>
<li>
<p>Diagram 원본</p>
<p><a href="https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/d9ae2483-5149-4063-91f2-8663f3e1d1f4/Kakao-OAuth.drawio">Kakao-OAuth.drawio</a></p>
<p><a href="https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/9963fa00-f9af-4e44-ac86-45a0e3aed4a9/Naver-OAuth.drawio">Naver-OAuth.drawio</a></p>
<p><a href="https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/671aad0a-fb3a-405f-910f-eced22685441/Google-OAuth.drawio">Google-OAuth.drawio</a></p>
</li>
<li>
<p>프론트엔드쪽 로그인 버튼 디자인 가이드가 존재하니 추후 프로젝트에 적용할 때 사용하길 바람</p>
<p><a href="https://developers.kakao.com/docs/latest/ko/kakaologin/design-guide">Kakao Developers</a></p>
<p><a href="https://developers.naver.com/docs/login/bi/bi.md">로그인 버튼 사용 가이드 - LOGIN</a></p>
<p><a href="https://developers.google.com/identity/branding-guidelines?hl=ko">로그인 브랜드 가이드라인  |  Google ID 플랫폼  |  Google for Developers</a></p>
</li>
</ul>
<h1>Code Structure</h1>
<ul>
<li>
<p>처음 구상</p>
<pre><code>dangdang-walk/
└── backend/
    └── src/
        ├── common/
        │   ├── config
        │   ├── database
        │   └── logger
        ├── auth/
        │   ├── guards/
        │   │   └── auth.guard.ts     # user가 (db에) 존재하는지 검증해서 요청 resolve/reject
        │   ├── token/
        │   │   └── token.service.ts  # jwt 관련 service
        │   ├── auth.controller.ts    # kakao, naver, google에서 extends할 abstract controller class
        │   ├── auth.service.ts       # kakao, naver, google에서 extends할 abstract service class
        │   ├── kakao/
        │   │   ├── kakao.service.ts
        │   │   └── kakao.controller.ts    # api endpoint: /auth/kakao, /auth/kakao/callback
        │   ├── naver/
        │   │   ├── naver.service.ts
        │   │   └── naver.controller.ts    # api endpoint: /auth/naver, /auth/naver/callback
        │   ├── google/
        │   │   ├── google.service.ts
        │   │   └── google.controller.ts    # api endpoint: /auth/google, /auth/google/callback
        │   └── auth.module.ts
        └── users/
            ├── decorators/
            │   └── user.decorator.ts    # return req.user (그냥 편하게 쓰려고)
            ├── users.controller.ts
            ├── users.service.ts
            ├── users.entity.ts
            └── users.module.ts
</code></pre>
<ul>
<li>로그인만을 생각한 구조.. 로그인 외의 추가적인 auth api를 구현하게 되면서 비효율적인 구조임을 깨닫게 되어 구조를 바꿨다.</li>
<li>또한 login api도 처음에는 <code>/auth/google</code>,  <code>/auth/kakao</code>, <code>/auth/naver</code>로 나눴었는데 <code>/auth/login</code>으로 통합하고 provider 정보를 활용해 더 효율적으로 구현했다.</li>
</ul>
</li>
</ul>
<pre><code class="language-bash">dangdang-walk/
└── backend/
    └── src/
        ├── auth/
        │   ├── decorators/
        │   │   ├── oauthData.decorator.ts        # OauthDataGuard에서 req.oauthData에 담은 객체를 쉽게 가져오기 위한 decorator
        │   │   └── public.decorator.ts           # AuthGuard를 global로 사용하면 모든 endpoint의 요청에 대해 적용되기 때문에 AuthGuard를 적용하지 않을 api를 위한 SkipAuthGuard decorator
        │   ├── guards/
        │   │   ├── auth.guard.ts                 # Authorization header에 담긴 access token으로 회원인지 아닌지 검증해서 요청을 resolve/reject (global로 사용)
        │   │   ├── oauthData.guard.ts            # Cookie에 담긴 oauth data를 검증하고 req.oauthData에 담기 (회원가입에 사용됨)
        │   │   └── refreshToken.guard.ts         # Cookie에 담긴 refresh token으로 회원 인증 (토큰 재발급에 사용됨)
        │   ├── interceptors/
        │   │   └── cookie.interceptor.ts         # 응답 시 중복되는 cookie 설정을 interceptor에서 처리
        │   ├── token/
        │   │   └── token.service.ts              # jwt encode/decode 관련 service
        │   ├── oauth/
        │   │   ├── google.service.ts
        │   │   ├── kakao.service.ts
        │   │   ├── naver.service.ts
        │   │   ├── oauth.module.ts
        │   │   └── oauth.service.interface.ts    # google, kakao, naver service에서 implements할 interface
        │   ├── auth.controller.ts                # auth 관련 api
        │   ├── auth.service.ts
        │   └── auth.module.ts
        ├── users/
        │   ├── decorators/
        │   │   └── user.decorator.ts             # Guard에서 req.user에 담은 객체를 쉽게 가져오기 위한 decorator
        │   ├── users.controller.ts
        │   ├── users.service.ts
        │   ├── users.entity.ts
        │   └── users.module.ts
        └── utils/
            ├── hash.utils.ts                     # 회원가입 시 random한 nickname 부여를 위한 hash 함수
            ├── ms.utils.spec.ts                  # string 형식의 기한을 ms 단위로 변환해주는 parse 함수 기능 테스트
            └── ms.utils.ts                       # string 형식의 기한을 ms 단위로 변환해주는 parse 함수 (vercel/ms 변형)
</code></pre>
<h1>🤗로그인/회원가입 Flow</h1>
<h2>1차</h2>
<ul>
<li>모든 OAuth 관련 요청을 server에서 처리</li>
<li>OAuth와 관련된 환경 변수를 backend에서만 관리</li>
</ul>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/71a635e0-b3d5-4350-b190-8381d94200fd/OAuth-flow1.drawio.png" alt="OAuth-flow1.drawio.png"></p>
<h3>문제점</h3>
<p>cookie에 서버에서 발급한 access/refresh token을 담을 때 client에서 javascript를 통한 쿠키 탈취 문제(cross-site scripting XSS)를 예방하기 위해 httpOnly 속성을 사용한다.</p>
<p>하지만 access token의 경우 이후 보낼 요청의 Authorization header에 담아야 하기 때문에 client에서 접근 가능해야 하는데 httpOnly 속성 때문에 접근이 불가능하다. 따라서 access token은 response body에 담아 보내야 한다.</p>
<p>하지만 redirect 시 response 값(response body, cookie 등)이 유지되지 않는다. 결국 data를 유지하기 위해서는 url query string에 담아야 하는데 보안이 중요한 token들을 query 담는 것은 바람직하지 않다.</p>
<h2>2차</h2>
<ul>
<li>client에서 인가 코드(Authorization Code)까지 발급받기</li>
</ul>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/a6895c07-805d-42da-93f7-fb58255eb5f9/OAuth-flow2.drawio.png" alt="OAuth-flow2.drawio.png"></p>
<h3>문제점</h3>
<p>OAuth 계정 로그인 &amp; 동의하고 계속하기 이후에 이 사용자가 회원인지 아닌지 판단해서 회원이 아닌 경우 우리 서비스를 이용하기 위한 약관 동의 화면을 띄워줘야 하는 기능이 추가되었다.</p>
<p>일단 우리 서비스에 가입한 회원인지 아닌지를 알기 위해서는 사용자의 OAuth id가 필요하고 인가 코드(Authorization Code)가 필요하다.</p>
<p>하지만 서버에서 보내주는 인가 코드는 일회성으로 이후 우리 서버로 로그인 요청을 보냈을 때 재사용이 불가능하다.</p>
<h2>3차</h2>
<ul>
<li><code>/auth/is-user</code> api 추가</li>
<li>client에서 oauth access/refresh token까지 발급받기</li>
</ul>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/f0c090a8-d916-4d4e-9720-df4176c81966/OAuth-flow3.drawio.png" alt="OAuth-flow3.drawio.png"></p>
<p><a href="https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/b075f754-40b8-43fd-be25-31bcf837817b/OAuth-flow3.drawio">OAuth-flow3.drawio</a></p>
<h3>문제점</h3>
<ul>
<li>
<p>일부 OAuth server에서는 보안상의 이슈로 client side(javascript 환경)에서의 요청, CORS를 허용하지 않는다.</p>
<p><a href="https://velog.io/@iamminzzy/TIL-%EB%84%A4%EC%9D%B4%EB%B2%84-%EB%A1%9C%EA%B7%B8%EC%9D%B8-CORS-%EC%97%90%EB%9F%AC-%ED%95%B4%EA%B2%B0">[TIL] 네이버 로그인 | CORS 에러 해결</a></p>
<p><a href="https://developers.naver.com/forum/posts/6481">개발자 포럼 - NAVER Developers</a></p>
</li>
</ul>
<p>OAuth server로 API 요청을 보내는 것은 backend 서버에서 해야 한다.</p>
<p>Client에서 proxy를 사용해서 해결할 수 있지만 우리는 서버가 있으니 굳이 그렇게 할 필요는 없는 것 같다.</p>
<h2>4차</h2>
<ul>
<li><code>/auth/is-user</code> api 삭제</li>
<li><code>/auth/signup</code> api 추가</li>
<li>client에서 인가 코드(Authorization Code)까지 발급받기</li>
<li>로그인(회원인 경우)일 때에는 2차 flow와 동일</li>
<li>회원가입(회원이 아닌 경우)일 때에는 다음과 같은 flow를 따름</li>
</ul>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/7beb956a-03e8-4235-abf4-fedc8913cafa/OAuth-flow4.drawio.png" alt="OAuth-flow4.drawio.png"></p>
<h3>문제점</h3>
<p><a href="https://www.notion.so/587a32409fbc4200989a9e07d2928eb4?pvs=21">로그인 상태 관리 캐싱 문제</a> → cookie를 사용해서 isLoggedIn 상태 관리를 해보자.</p>
<p>처음에 로그인을 위해 인가 코드를 한번 요청하고, 회원이 아닌 경우 두번째 인가 코드 요청을 하게 되는데 이 때 계정 선택 화면을 띄우지 않고 앞선 OAuth 로그인으로 생성된 session을 이용해 자동 로그인을 시키려고 한다. google의 경우 계정 선택 화면 및 동의 화면을 띄우지 않기 위해서는 <code>prompt=none</code> option을 주어야 하는데 이 경우 oauthRefreshToken을 발급받을 수 없게 되어 문제가 된다.</p>
<h2>5차</h2>
<ul>
<li><a href="https://www.notion.so/google-281e5538b4cc477cade4cfdd23da24d0?pvs=21">google 로그인 방식</a> 3안 채택</li>
<li>OAuth App마다 등록 가능한 redirectURI 개수에 제한이 있는터라 그냥 <code>origin + /callback</code>으로 redirectURI를 고정</li>
<li>로그인 시 회원이면 cookie에 refreshToken, isLoggedIn, expiresIn 정보, body에 accessToken을 담아 반환</li>
<li>로그인 시 회원이 아닌 경우에는 다음과 같은 flow를 따름</li>
</ul>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/214f70a8-da77-4dd9-bfdf-466d35d4360e/OAuth-flow5.drawio.png" alt="OAuth-flow5.drawio.png"></p>
<h3>문제점</h3>
<p>배포 환경이 local 환경처럼 same-site가 아니라 cross-site이기 때문에 cookie 사용에 제약이 있다. <code>isLoggedIn</code>과 <code>expiresIn</code>의 경우 client에서 cookie 값을 가져와 사용해야 하는데 cookie의 domain 속성은 server의 domain name 또는 그 하위 경로만 가능하기 때문에 cross-site 환경에서는 사용할 수 없다.</p>
<pre><code class="language-jsx">This attempt to set a cookie via Set-Cookie header was blocked because its Domain attribute was invalid with regards to the current host url.
</code></pre>
<h2>✅6차 (최종)</h2>
<ul>
<li>기존에 client에서 뒤로가기 버튼을 눌렀을 때 bfcache로 인해 로그인 상태 관리에서 어려움을 겪었었는데, <a href="https://github.com/jihwooon/dangdang-walk/pull/382/files#diff-e56cb91573ddb6a97ecd071925fe26504bb5a65f921dc64c63e534162950e1ebR23-R30">뒤로가기 시 강제 새로고침</a>을 하도록 해서 이 문제를 해결했다. 그 결과 로그인 상태 관리를 client에서 문제없이 할 수 있게 돼 server에서 로그인 상태를 보내줄 필요가 없어졌다.</li>
<li>그래서 5차와 비교해 <code>isLoggedIn</code>을 cookie로 보내줄 필요가 없어졌고, <code>expiresIn</code>도 사실상 고정 값이기 때문에 따로 보내지 않는다.</li>
<li>사용자 정보를 OAuth server로부터 가져오기로 해서 OAuth 사용자 정보 조회 API를 사용하는 관계로 cookie에 oauthId도 따로 담지 않는다.</li>
</ul>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/774a45ab-48e9-4b10-889e-afb12fba4a13/OAuth-flow6.drawio.png" alt="OAuth-flow6.drawio.png"></p>
<h2><code>/auth/login</code> Logic</h2>
<ol>
<li>
<p>인가 코드로 oauthAccess/RefreshToken 얻기</p>

OAuth Provider | HTTP Method | URL | Header | Body
-- | -- | -- | -- | --
https://developers.google.com/identity/protocols/oauth2/web-server?hl=ko#exchange-authorization-code | POST | https://oauth2.googleapis.com/token | Content-type: application/x-www-form-urlencoded | {


<pre><code> client_id,
 client_secret,
 grant_type: ‘refresh_token’,
 refresh_token: ${OAUTH_REFRESH_TOKEN}
</code></pre>
<p>} |
| <a href="https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api#refresh-token">https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api#refresh-token</a> | POST | <a href="https://kauth.kakao.com/oauth/token">https://kauth.kakao.com/oauth/token</a> | Content-type: application/x-www-form-urlencoded;charset=utf-8 | {
grant_type: ‘refresh_token’,
client_id,
refresh_token: ${OAUTH_REFRESH_TOKEN},
client_secret
} |
| <a href="https://developers.naver.com/docs/login/api/api.md#4-3--%EC%A0%91%EA%B7%BC-%ED%86%A0%ED%81%B0-%EA%B0%B1%EC%8B%A0-%EC%9A%94%EC%B2%AD">https://developers.naver.com/docs/login/api/api.md#4-3--접근-토큰-갱신-요청</a> | GET/POST | <a href="https://nid.naver.com/oauth2.0/token?grant_type=refresh_token&amp;client_id=$%7BCLIENT_ID%7D&amp;client_secret=$%7BCLIENT_SECRET%7D&amp;refresh_token=$%7BOAUTH_REFRESH_TOKEN%7D">https://nid.naver.com/oauth2.0/token?grant_type=refresh_token&amp;client_id=${CLIENT_ID}&amp;client_secret=${CLIENT_SECRET}&amp;refresh_token=${OAUTH_REFRESH_TOKEN}</a> | x | x |</p>
</li>
<li>
<p>새로운 access token과 refresh token 발급 (RTR(Refresh Token Rotation) 기법 사용)</p>
</li>
<li>
<p>OAuth server로부터 받은 새로운 OAuthAccessToken과 OAuthRefreshToken(optional), 새로 발급한 refresToken으로 DB에 사용자 정보 업데이트</p>
</li>
<li>
<p>새로운 access token은 body에, 새로운 refresh token은 cookie에 담아 응답</p>
</li>
</ol>
<!-- notionvc: 917d64ae-5f54-4ab1-bd13-34a13a62fa96 -->---

# RCA + NestJS로 해본 간단한 로그인 테스트

[[OAuth.mp4](https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/a449d66d-2e7d-494f-ab31-231abd0dd892/OAuth.mp4)](https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/a449d66d-2e7d-494f-ab31-231abd0dd892/OAuth.mp4)

[[GitHub - do0ori/login-with-OAuth](https://github.com/do0ori/login-with-OAuth)](https://github.com/do0ori/login-with-OAuth)

## Info

- 각 OAuth별 기초 셋업부터 auth logic을 정리한 diagram까지 `[README.md](https://github.com/do0ori/login-with-OAuth/blob/main/README.md)`에 정리
- RCA 및 NestJS로 구현
- Diagram 원본
    
    [[Kakao-OAuth.drawio](https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/d9ae2483-5149-4063-91f2-8663f3e1d1f4/Kakao-OAuth.drawio)](https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/d9ae2483-5149-4063-91f2-8663f3e1d1f4/Kakao-OAuth.drawio)
    
    [[Naver-OAuth.drawio](https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/9963fa00-f9af-4e44-ac86-45a0e3aed4a9/Naver-OAuth.drawio)](https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/9963fa00-f9af-4e44-ac86-45a0e3aed4a9/Naver-OAuth.drawio)
    
    [[Google-OAuth.drawio](https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/671aad0a-fb3a-405f-910f-eced22685441/Google-OAuth.drawio)](https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/671aad0a-fb3a-405f-910f-eced22685441/Google-OAuth.drawio)
    
- 프론트엔드쪽 로그인 버튼 디자인 가이드가 존재하니 추후 프로젝트에 적용할 때 사용하길 바람
    
    [[Kakao Developers](https://developers.kakao.com/docs/latest/ko/kakaologin/design-guide)](https://developers.kakao.com/docs/latest/ko/kakaologin/design-guide)
    
    [[로그인 버튼 사용 가이드 - LOGIN](https://developers.naver.com/docs/login/bi/bi.md)](https://developers.naver.com/docs/login/bi/bi.md)
    
    [로그인 브랜드 가이드라인  |  Google ID 플랫폼  |  Google for Developers](https://developers.google.com/identity/branding-guidelines?hl=ko)
    

# Code Structure

- 처음 구상
    
    ```
    dangdang-walk/
    └── backend/
        └── src/
            ├── common/
            │   ├── config
            │   ├── database
            │   └── logger
            ├── auth/
            │   ├── guards/
            │   │   └── auth.guard.ts     # user가 (db에) 존재하는지 검증해서 요청 resolve/reject
            │   ├── token/
            │   │   └── token.service.ts  # jwt 관련 service
            │   ├── auth.controller.ts    # kakao, naver, google에서 extends할 abstract controller class
            │   ├── auth.service.ts       # kakao, naver, google에서 extends할 abstract service class
            │   ├── kakao/
            │   │   ├── kakao.service.ts
            │   │   └── kakao.controller.ts    # api endpoint: /auth/kakao, /auth/kakao/callback
            │   ├── naver/
            │   │   ├── naver.service.ts
            │   │   └── naver.controller.ts    # api endpoint: /auth/naver, /auth/naver/callback
            │   ├── google/
            │   │   ├── google.service.ts
            │   │   └── google.controller.ts    # api endpoint: /auth/google, /auth/google/callback
            │   └── auth.module.ts
            └── users/
                ├── decorators/
                │   └── user.decorator.ts    # return req.user (그냥 편하게 쓰려고)
                ├── users.controller.ts
                ├── users.service.ts
                ├── users.entity.ts
                └── users.module.ts
    ```
    
    - 로그인만을 생각한 구조.. 로그인 외의 추가적인 auth api를 구현하게 되면서 비효율적인 구조임을 깨닫게 되어 구조를 바꿨다.
    - 또한 login api도 처음에는 `/auth/google`,  `/auth/kakao`, `/auth/naver`로 나눴었는데 `/auth/login`으로 통합하고 provider 정보를 활용해 더 효율적으로 구현했다.

```bash
dangdang-walk/
└── backend/
    └── src/
        ├── auth/
        │   ├── decorators/
        │   │   ├── oauthData.decorator.ts        # OauthDataGuard에서 req.oauthData에 담은 객체를 쉽게 가져오기 위한 decorator
        │   │   └── public.decorator.ts           # AuthGuard를 global로 사용하면 모든 endpoint의 요청에 대해 적용되기 때문에 AuthGuard를 적용하지 않을 api를 위한 SkipAuthGuard decorator
        │   ├── guards/
        │   │   ├── auth.guard.ts                 # Authorization header에 담긴 access token으로 회원인지 아닌지 검증해서 요청을 resolve/reject (global로 사용)
        │   │   ├── oauthData.guard.ts            # Cookie에 담긴 oauth data를 검증하고 req.oauthData에 담기 (회원가입에 사용됨)
        │   │   └── refreshToken.guard.ts         # Cookie에 담긴 refresh token으로 회원 인증 (토큰 재발급에 사용됨)
        │   ├── interceptors/
        │   │   └── cookie.interceptor.ts         # 응답 시 중복되는 cookie 설정을 interceptor에서 처리
        │   ├── token/
        │   │   └── token.service.ts              # jwt encode/decode 관련 service
        │   ├── oauth/
        │   │   ├── google.service.ts
        │   │   ├── kakao.service.ts
        │   │   ├── naver.service.ts
        │   │   ├── oauth.module.ts
        │   │   └── oauth.service.interface.ts    # google, kakao, naver service에서 implements할 interface
        │   ├── auth.controller.ts                # auth 관련 api
        │   ├── auth.service.ts
        │   └── auth.module.ts
        ├── users/
        │   ├── decorators/
        │   │   └── user.decorator.ts             # Guard에서 req.user에 담은 객체를 쉽게 가져오기 위한 decorator
        │   ├── users.controller.ts
        │   ├── users.service.ts
        │   ├── users.entity.ts
        │   └── users.module.ts
        └── utils/
            ├── hash.utils.ts                     # 회원가입 시 random한 nickname 부여를 위한 hash 함수
            ├── ms.utils.spec.ts                  # string 형식의 기한을 ms 단위로 변환해주는 parse 함수 기능 테스트
            └── ms.utils.ts                       # string 형식의 기한을 ms 단위로 변환해주는 parse 함수 (vercel/ms 변형)
```

# 🤗로그인/회원가입 Flow

## 1차

- 모든 OAuth 관련 요청을 server에서 처리
- OAuth와 관련된 환경 변수를 backend에서만 관리

![OAuth-flow1.drawio.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/71a635e0-b3d5-4350-b190-8381d94200fd/OAuth-flow1.drawio.png)

### 문제점

cookie에 서버에서 발급한 access/refresh token을 담을 때 client에서 javascript를 통한 쿠키 탈취 문제(cross-site scripting XSS)를 예방하기 위해 httpOnly 속성을 사용한다.

하지만 access token의 경우 이후 보낼 요청의 Authorization header에 담아야 하기 때문에 client에서 접근 가능해야 하는데 httpOnly 속성 때문에 접근이 불가능하다. 따라서 access token은 response body에 담아 보내야 한다.

하지만 redirect 시 response 값(response body, cookie 등)이 유지되지 않는다. 결국 data를 유지하기 위해서는 url query string에 담아야 하는데 보안이 중요한 token들을 query 담는 것은 바람직하지 않다.

## 2차

- client에서 인가 코드(Authorization Code)까지 발급받기

![OAuth-flow2.drawio.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/a6895c07-805d-42da-93f7-fb58255eb5f9/OAuth-flow2.drawio.png)

### 문제점

OAuth 계정 로그인 & 동의하고 계속하기 이후에 이 사용자가 회원인지 아닌지 판단해서 회원이 아닌 경우 우리 서비스를 이용하기 위한 약관 동의 화면을 띄워줘야 하는 기능이 추가되었다.

일단 우리 서비스에 가입한 회원인지 아닌지를 알기 위해서는 사용자의 OAuth id가 필요하고 인가 코드(Authorization Code)가 필요하다.

하지만 서버에서 보내주는 인가 코드는 일회성으로 이후 우리 서버로 로그인 요청을 보냈을 때 재사용이 불가능하다.

## 3차

- `/auth/is-user` api 추가
- client에서 oauth access/refresh token까지 발급받기

![[OAuth-flow3.drawio](https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/b075f754-40b8-43fd-be25-31bcf837817b/OAuth-flow3.drawio).png](https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/f0c090a8-d916-4d4e-9720-df4176c81966/OAuth-flow3.drawio.png)

[OAuth-flow3.drawio](https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/b075f754-40b8-43fd-be25-31bcf837817b/OAuth-flow3.drawio)

### 문제점

- 일부 OAuth server에서는 보안상의 이슈로 client side(javascript 환경)에서의 요청, CORS를 허용하지 않는다.
    
    [[[TIL] 네이버 로그인 | CORS 에러 해결](https://velog.io/@iamminzzy/TIL-%EB%84%A4%EC%9D%B4%EB%B2%84-%EB%A1%9C%EA%B7%B8%EC%9D%B8-CORS-%EC%97%90%EB%9F%AC-%ED%95%B4%EA%B2%B0)](https://velog.io/@iamminzzy/TIL-네이버-로그인-CORS-에러-해결)
    
    [[개발자 포럼 - NAVER Developers](https://developers.naver.com/forum/posts/6481)](https://developers.naver.com/forum/posts/6481)
    

OAuth server로 API 요청을 보내는 것은 backend 서버에서 해야 한다.

Client에서 proxy를 사용해서 해결할 수 있지만 우리는 서버가 있으니 굳이 그렇게 할 필요는 없는 것 같다.

## 4차

- `/auth/is-user` api 삭제
- `/auth/signup` api 추가
- client에서 인가 코드(Authorization Code)까지 발급받기
- 로그인(회원인 경우)일 때에는 2차 flow와 동일
- 회원가입(회원이 아닌 경우)일 때에는 다음과 같은 flow를 따름

![OAuth-flow4.drawio.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/7beb956a-03e8-4235-abf4-fedc8913cafa/OAuth-flow4.drawio.png)

### 문제점

[[로그인 상태 관리 캐싱 문제](https://www.notion.so/587a32409fbc4200989a9e07d2928eb4?pvs=21)](https://www.notion.so/587a32409fbc4200989a9e07d2928eb4?pvs=21) → cookie를 사용해서 isLoggedIn 상태 관리를 해보자.

처음에 로그인을 위해 인가 코드를 한번 요청하고, 회원이 아닌 경우 두번째 인가 코드 요청을 하게 되는데 이 때 계정 선택 화면을 띄우지 않고 앞선 OAuth 로그인으로 생성된 session을 이용해 자동 로그인을 시키려고 한다. google의 경우 계정 선택 화면 및 동의 화면을 띄우지 않기 위해서는 `prompt=none` option을 주어야 하는데 이 경우 oauthRefreshToken을 발급받을 수 없게 되어 문제가 된다.

## 5차

- [[google 로그인 방식](https://www.notion.so/google-281e5538b4cc477cade4cfdd23da24d0?pvs=21)](https://www.notion.so/google-281e5538b4cc477cade4cfdd23da24d0?pvs=21) 3안 채택
- OAuth App마다 등록 가능한 redirectURI 개수에 제한이 있는터라 그냥 `origin + /callback`으로 redirectURI를 고정
- 로그인 시 회원이면 cookie에 refreshToken, isLoggedIn, expiresIn 정보, body에 accessToken을 담아 반환
- 로그인 시 회원이 아닌 경우에는 다음과 같은 flow를 따름

![OAuth-flow5.drawio.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/214f70a8-da77-4dd9-bfdf-466d35d4360e/OAuth-flow5.drawio.png)

### 문제점

배포 환경이 local 환경처럼 same-site가 아니라 cross-site이기 때문에 cookie 사용에 제약이 있다. `isLoggedIn`과 `expiresIn`의 경우 client에서 cookie 값을 가져와 사용해야 하는데 cookie의 domain 속성은 server의 domain name 또는 그 하위 경로만 가능하기 때문에 cross-site 환경에서는 사용할 수 없다.

```jsx
This attempt to set a cookie via Set-Cookie header was blocked because its Domain attribute was invalid with regards to the current host url.
```

## ✅6차 (최종)

- 기존에 client에서 뒤로가기 버튼을 눌렀을 때 bfcache로 인해 로그인 상태 관리에서 어려움을 겪었었는데, [[뒤로가기 시 강제 새로고침](https://github.com/jihwooon/dangdang-walk/pull/382/files#diff-e56cb91573ddb6a97ecd071925fe26504bb5a65f921dc64c63e534162950e1ebR23-R30)](https://github.com/jihwooon/dangdang-walk/pull/382/files#diff-e56cb91573ddb6a97ecd071925fe26504bb5a65f921dc64c63e534162950e1ebR23-R30)을 하도록 해서 이 문제를 해결했다. 그 결과 로그인 상태 관리를 client에서 문제없이 할 수 있게 돼 server에서 로그인 상태를 보내줄 필요가 없어졌다.
- 그래서 5차와 비교해 `isLoggedIn`을 cookie로 보내줄 필요가 없어졌고, `expiresIn`도 사실상 고정 값이기 때문에 따로 보내지 않는다.
- 사용자 정보를 OAuth server로부터 가져오기로 해서 OAuth 사용자 정보 조회 API를 사용하는 관계로 cookie에 oauthId도 따로 담지 않는다.

![OAuth-flow6.drawio.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/94307929-c5e3-48fa-b0fc-4859be48e042/774a45ab-48e9-4b10-889e-afb12fba4a13/OAuth-flow6.drawio.png)

## `/auth/login` Logic

1. 인가 코드로 oauthAccess/RefreshToken 얻기
    
    
    | OAuth Provider | HTTP Method | URL | Header | Body |
    | --- | --- | --- | --- | --- |
    | https://developers.google.com/identity/protocols/oauth2/web-server?hl=ko#exchange-authorization-code | POST | https://oauth2.googleapis.com/token | Content-type: application/x-www-form-urlencoded | {
        client_id,
        client_secret,
        code: ${AUTHORIZE_CODE},
        grant_type: ‘authorization_code’,
        redirect_uri: ${REDIRECT_URI}
    } |
    | https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api#request-token | POST | https://kauth.kakao.com/oauth/token | Content-type: application/x-www-form-urlencoded;charset=utf-8 | {
        grant_type: ‘authorization_code’,
        client_id,
        redirect_uri: ${REDIRECT_URI},
        code: ${AUTHORIZE_CODE}
        client_secret
    } |
    | https://developers.naver.com/docs/login/api/api.md#4-2--%EC%A0%91%EA%B7%BC-%ED%86%A0%ED%81%B0-%EB%B0%9C%EA%B8%89-%EC%9A%94%EC%B2%AD | GET/POST | [https://nid.naver.com/oauth2.0/token?grant_type=authorization_code&client_id=${CLIENT_ID}&client_secret=${CLIENT_SECRET}&code=${AUTHORIZE_CODE}&state=${STATE}](https://nid.naver.com/oauth2.0/token?grant_type=authorization_code&client_id=$%7BCLIENT_ID%7D&client_secret=$%7BCLIENT_SECRET%7D&code=$%7BAUTHORIZE_CODE%7D&state=$%7BSTATE%7D) | x | x |
2. oauthAccessToken으로 OAuth server로부터 oauthId 얻기 (사용자 정보 조회 API 사용)
    - token info
        
        
        | OAuth Provider | HTTP Method | URL | Header | Id field name |
        | --- | --- | --- | --- | --- |
        | https://cloud.google.com/docs/authentication/token-types?hl=ko | GET | [https://oauth2.googleapis.com/tokeninfo?access_token=${OAUTH_ACCESS_TOKEN}](https://oauth2.googleapis.com/tokeninfo?access_token=$%7BOAUTH_ACCESS_TOKEN%7D) | x | sub |
        | https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api#get-token-info | GET | https://kapi.kakao.com/v1/user/access_token_info | Authorization: Bearer ${OAUTH_ACCESS_TOKEN} | id |
    
    | OAuth Provider | HTTP Method | URL | Header |
    | --- | --- | --- | --- |
    | https://developers.google.com/identity/protocols/oauth2/web-server?hl=ko#callinganapi | GET | https://www.googleapis.com/oauth2/v2/userinfo | Authorization: Bearer ${OAUTH_ACCESS_TOKEN} |
    | https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api#req-user-info | GET | https://kapi.kakao.com/v2/user/me | Authorization: Bearer ${OAUTH_ACCESS_TOKEN}
    Content-type: application/x-www-form-urlencoded;charset=utf-8 |
    | https://developers.naver.com/docs/login/devguide/devguide.md#3-4-5-%EC%A0%91%EA%B7%BC-%ED%86%A0%ED%81%B0%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%98%EC%97%AC-%ED%94%84%EB%A1%9C%ED%95%84-api-%ED%98%B8%EC%B6%9C%ED%95%98%EA%B8%B0 | GET/POST | https://openapi.naver.com/v1/nid/me | Authorization: Bearer ${OAUTH_ACCESS_TOKEN} |
3. oauthId로 refresh token 발급
4. oauthId로 DB에서 사용자 조회
    - 사용자가 존재하지 않으면 oauthAccessToken, oauthRefreshToken, provider 정보를 cookie에 저장 & 404 에러
    - 사용자가 존재하면 로그인 (oauthAccessToken, oauthRefreshToken, refreshToken 업데이트)
5. 3에서 반환된 userId로 access token 발급
6. access token은 body에, refresh token은 cookie에 담아 응답

## `/auth/signup` Logic

1. cookie에 있는 oauthAccessToken, oauthRefreshToken, provider 정보 가져오기
2. oauthAccessToken으로 [[사용자 정보 조회](https://www.notion.so/OAuth-1eeda5bac0d84f2d9633969fee0276c5?pvs=21)](https://www.notion.so/OAuth-1eeda5bac0d84f2d9633969fee0276c5?pvs=21) → oauthId, oauthNickname, email, profileImage
3. oauthId로 DB에서 사용자 조회
    - 사용자가 존재하지 않으면 회원가입 (DB에 존재하는 nickname과 중복되지 않는 `oauthNickname#randomId` 형태의 닉네임, email, profileImage, oauthAccessToken, oauthRefreshToken, refreshToken)
    - 사용자가 존재하면 409 에러
4. 3에서 반환된 userId로 access token 발급
5. 사용한 oauth 관련 cookie 삭제 & access token은 body에, refresh token은 cookie에 담아 응답

## 🪙Token payload

- access token (`1h`: OAuth access token 최소 수명)
    
    ```tsx
    {
    	userId: number,    // DB에 저장된 회원 id
    	provider: 'google' | 'kakao' | 'naver'
    }
    ```
    
- refresh token (`14d`)
    
    ```tsx
    {
    	oauthId: string,    // OAuth server로부터 받은 회원 id
    	provider: 'google' | 'kakao' | 'naver'
    }
    ```
    
    <aside>
    💡 왜 refresh token에는 userId가 아니라 oauthId인가?
    
    DB에 refresh token을 저장해야 한다. 회원가입의 경우 새로운 row를 추가해야 하는데
    
    - refresh token에 userId를 넣으면 row를 추가한 후 생성된 userId를 가지고 refresh token을 만든 후 다시 해당 row를 업데이트해주어야 한다.
    - refresh token에 userId를 넣으면 row를 추가할 때 함께 저장 가능하다. 즉, query가 한 번 줄어든다.
    </aside>
    

### OAuth access/refresh token 수명

| OAuth Provider | Access Token 수명 | Refresh Token 수명 |
| --- | --- | --- |
| Google | 1시간 | https://cloud.google.com/docs/authentication/token-types?hl=ko#refresh |
| Kakao | 6시간 | 2달 (https://kakao-tam.tistory.com/86) |
| Naver | 1시간 | 1년 (https://developers.naver.com/forum/posts/34272) |

# 👋로그아웃 Flow

## `/auth/logout` Logic

1. Authorization header에 있는 access token의 payload로부터 userId, provider 꺼내기
2. userId로 DB에서 사용자를 찾아 oauthAccessToken 꺼내기
3. oauthAccessToken으로 OAuth server로 로그아웃/토큰 삭제(취소) 요청 보내기
    - [[Naver](https://developers.naver.com/docs/login/api/api.md#3-2--%EC%A0%91%EA%B7%BC-%ED%86%A0%ED%81%B0-%EB%B0%9C%EA%B8%89%EA%B0%B1%EC%8B%A0%EC%82%AD%EC%A0%9C-%EC%9A%94%EC%B2%AD)](https://developers.naver.com/docs/login/api/api.md#3-2--%EC%A0%91%EA%B7%BC-%ED%86%A0%ED%81%B0-%EB%B0%9C%EA%B8%89%EA%B0%B1%EC%8B%A0%EC%82%AD%EC%A0%9C-%EC%9A%94%EC%B2%AD)는 따로 로그아웃 api가 없다. 다음과 같은 방법이 존재한다.
        1. [http://nid.naver.com/nidlogin.logout으로](http://nid.naver.com/nidlogin.logout%EC%9C%BC%EB%A1%9C) 보내기 → redirect 필요
        2. [[재인증 API](https://developers.naver.com/docs/login/devguide/devguide.md#5-2-%EC%9E%AC%EC%9D%B8%EC%A6%9D)](https://developers.naver.com/docs/login/devguide/devguide.md#5-2-%EC%9E%AC%EC%9D%B8%EC%A6%9D)(기존 로그인 요청 URL에 `auth_type=reauthenticate` query 추가) → 간편 로그인 사용 불가능
        3. 토큰 만료 (회원탈퇴/연동해제 요청과 동일하게 처리) → 이 경우 재로그인 시 동의화면이 뜸
    - Google 또한 따로 로그아웃 api가 없다.
    
    | OAuth Provider | HTTP Method | URL | Header |
    | --- | --- | --- | --- |
    | https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api#logout | POST | https://kapi.kakao.com/v1/user/logout
    (https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api#logout-of-service-and-kakaoaccount api도 있는데 Logout Redirect URI를 등록해야 해서 그냥 로그아웃 api를 사용했다.) | Authorization: Bearer ${OAUTH_ACCESS_TOKEN} |
4. refresh token cookie 삭제하기

# 😢회원탈퇴 Flow

## `/auth/deactivate` Logic

1. Authorization header에 있는 access token의 payload로부터 userId, provider 꺼내기
2. userId로 DB에서 사용자를 찾아 oauthAccessToken 꺼내기
3. oauthAccessToken으로 OAuth server로 연결끊기/토큰 삭제(취소) 요청 보내기
    - [[Google](https://developers.google.com/identity/account-linking/unlinking?hl=ko)](https://developers.google.com/identity/account-linking/unlinking?hl=ko)과 [[Naver](https://developers.naver.com/docs/login/api/api.md#3-2--%EC%A0%91%EA%B7%BC-%ED%86%A0%ED%81%B0-%EB%B0%9C%EA%B8%89%EA%B0%B1%EC%8B%A0%EC%82%AD%EC%A0%9C-%EC%9A%94%EC%B2%AD)](https://developers.naver.com/docs/login/api/api.md#3-2--%EC%A0%91%EA%B7%BC-%ED%86%A0%ED%81%B0-%EB%B0%9C%EA%B8%89%EA%B0%B1%EC%8B%A0%EC%82%AD%EC%A0%9C-%EC%9A%94%EC%B2%AD)는 따로 연동 해제 api가 없다. 토큰 삭제(취소) api를 사용한다.
    
    | OAuth Provider | HTTP Method | URL | Header |
    | --- | --- | --- | --- |
    | https://developers.google.com/identity/protocols/oauth2/web-server?hl=ko#tokenrevoke | POST | [https://oauth2.googleapis.com/revoke?token=${OAUTH_ACCESS_TOKEN}](https://oauth2.googleapis.com/revoke?token=$%7BOAUTH_ACCESS_TOKEN%7D) | Content-type: application/x-www-form-urlencoded |
    | https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api#unlink | POST | https://kapi.kakao.com/v1/user/unlink | Authorization: Bearer ${OAUTH_ACCESS_TOKEN} |
    | https://developers.naver.com/docs/login/api/api.md#6-1-4--%EC%A0%91%EA%B7%BC-%ED%86%A0%ED%81%B0-%EC%82%AD%EC%A0%9C-%EC%9A%94%EC%B2%AD | GET/POST | [https://nid.naver.com/oauth2.0/token?grant_type=delete&client_id=${CLIENT_ID}&client_secret=${CLIENT_SECRET}&access_token=${OAUTH_ACCESS_TOKEN}&service_provider=NAVER](https://nid.naver.com/oauth2.0/token?grant_type=delete&client_id=$%7BCLIENT_ID%7D&client_secret=$%7BCLIENT_SECRET%7D&access_token=$%7BOAUTH_ACCESS_TOKEN%7D&service_provider=NAVER) | x |
4. DB에서 userId에 해당하는 사용자 삭제하기 ([[회원탈퇴(삭제)시 연관된 row들까지 삭제하도록 업데이트](https://www.notion.so/row-c7fd34272af549cb93a015cfa9dd016f?pvs=21)](https://www.notion.so/row-c7fd34272af549cb93a015cfa9dd016f?pvs=21) )
5. refresh token cookie 삭제하기

# 🔄토큰 재발급 Flow

## `/auth/token` Logic

1. cookie에 있는 refresh token의 payload로부터 oauthId, provider 꺼내기
2. oauthId로 DB에서 사용자를 찾아 userId와 oauthRefreshToken 꺼내기
3. oauthRefreshToken으로 OAuth server로 토큰 갱신 요청 보내기
    
    
    | OAuth Provider | HTTP Method | URL | Header | Body |
    | --- | --- | --- | --- | --- |
    | https://developers.google.com/identity/protocols/oauth2/web-server?hl=ko#offline | POST | https://oauth2.googleapis.com/token | Content-type: application/x-www-form-urlencoded | {
        client_id,
        client_secret,
        grant_type: ‘refresh_token’,
        refresh_token: ${OAUTH_REFRESH_TOKEN}
    } |
    | https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api#refresh-token | POST | https://kauth.kakao.com/oauth/token | Content-type: application/x-www-form-urlencoded;charset=utf-8 | {
        grant_type: ‘refresh_token’,
        client_id,
        refresh_token: ${OAUTH_REFRESH_TOKEN},
        client_secret
    } |
    | https://developers.naver.com/docs/login/api/api.md#4-3--%EC%A0%91%EA%B7%BC-%ED%86%A0%ED%81%B0-%EA%B0%B1%EC%8B%A0-%EC%9A%94%EC%B2%AD | GET/POST | [https://nid.naver.com/oauth2.0/token?grant_type=refresh_token&client_id=${CLIENT_ID}&client_secret=${CLIENT_SECRET}&refresh_token=${OAUTH_REFRESH_TOKEN}](https://nid.naver.com/oauth2.0/token?grant_type=refresh_token&client_id=$%7BCLIENT_ID%7D&client_secret=$%7BCLIENT_SECRET%7D&refresh_token=$%7BOAUTH_REFRESH_TOKEN%7D) | x | x |
4. 새로운 access token과 refresh token 발급 (RTR(Refresh Token Rotation) 기법 사용)
5. OAuth server로부터 받은 새로운 OAuthAccessToken과 OAuthRefreshToken(optional), 새로 발급한 refresToken으로 DB에 사용자 정보 업데이트
6. 새로운 access token은 body에, 새로운 refresh token은 cookie에 담아 응답