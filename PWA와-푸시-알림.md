본 글은 &lt;피드한줌&gt; 프로젝트에 PWA를 적용하고 푸시 알림 기능을 구현하면서 겪은 일을 기반으로, 관련해서 학습한 기술과 트러블 슈팅한 내용을 기록했습니다
# 목차
## PWA 적용 과정

1. [모바일 앱의 필요성](#1-모바일-앱의-필요성)<br>
1.1. [PWA란?](#11-PWA란)<br>
2. [VitePWA 도입](#2-VitePWA-도입)<br>
2.1. [일반 PWA vs VitePWA](#21-일반-PWA-vs-VitePWA)<br>
2.2. [실제 구현](#22-실제-구현)

## 푸시 알림 구현
1. [서비스워커 학습 및 구현](#1-서비스워커-학습-및-구현)<br>
1.1. [서비스워커란?](#11-서비스워커란)<br>
1.2. [서비스워커의 주요기능](#12-서비스워커의-주요기능)<br>
1.3. [서비스워커의 동작 상태](#13-서비스워커의-동작-상태)<br>
1.4. [실제 구현](#14-실제-구현)<br>
2. [이슈 발생과 트러블 슈팅](#2-이슈-발생과-트러블-슈팅)<br>
2.1. [증상과 원인 분석](#21-증상과-원인-분석)<br>
2.2. [해결 방안 모색](#22-해결-방안-모색)<br>
2.3. [해결](#23-해결)<br>
2.4. [완전한 해결](#24-완전한-해결)


***

<h1>PWA 적용 과정</h1>
<h2>1. 모바일 앱의 필요성</h2>
<p>저희 &lt;피드한줌&gt;은 기획 단계에서, 사용자가 일정을 등록하고 지속적으로 다른 이용자들에게 피드백을 주는 등 사용자의 재참여가 자주 필요하다는 점을 인지했습니다. 이를 위한 수단으로 푸시 알림을 이용하면 좋겠다는 의견도 존재했습니다.</p>
<p>이러한 점을 고려할때, 웹보다는 앱의 형태가 더 적절하다고 판단하였고, 웹을 앱처럼 사용할 수 있게 해주는 Progressive Web App, PWA를 도입하게 되었습니다.</p>
<h3>1.1. PWA란?</h3>
<p>웹 애플리케이션을 네이티브 앱처럼 사용할 수 있게 해주는 기술입니다. 사용자는 앱스토어에서 다운로드할 필요 없이, 웹사이트를 방문하고 바로 홈 화면에 추가하거나 오프라인에서도 사용할 수 있다는 특징이 있습니다.</p>
<h2>2. VitePWA 도입</h2>
<p>저희는 빌드 도구로 Vite를 사용하고 있었고, 직접 PWA manifest를 작성해서 구현하는것보다 VitePWA를 이용함으로써 얻는 이점이 많다고 판단하여, Vite를 기반으로 Progressive Web App (PWA) 기능을 손쉽게 추가할 수 있게 해주는 플러그인인 VitePWA로 PWA를 적용했습니다.</p>

> [VitePWA](https://vite-pwa-org.netlify.app/">https://vite-pwa-org.netlify.app)

<h3>2.1. 일반 PWA vs VitePWA</h3>

기능 | VitePWA | 일반 PWA
-- | -- | --
빠른 빌드 속도 | ✅ Vite의 빠른 빌드 활용 | ⚠️ 상대적으로 느림
Service Worker 자동화 | ✅ 자동 등록 및 업데이트 지원 | ❌ 수동 설정 필요
개발 환경에서 PWA 테스트 | ✅ devOptions로 가능 | ❌ 일반적으로 불가
정적 자산 자동 캐싱 | ✅ includeAssets로 간편 설정 | ❌ 별도 캐시 로직 필요
캐시 전략 커스터마이징 | ✅ Workbox와 통합 | ⚠️ 별도 Workbox 설정 필요
Manifest 자동 생성 | ✅ Vite 빌드 시 자동 생성 | ❌ 직접 작성 필요
푸시 알림 및 백그라운드 지원 | ✅ 기본 지원 | ⚠️ 별도 구현 필요


<h3>2.2. 실제 구현</h3>
<p>파일에 다음과 같이 설정을 추가함으로써 손쉽게 PWA를 적용하였습니다.</p>
<img src ="https://github.com/user-attachments/assets/d6098dd0-df80-436e-aa3b-27d6b217b59a" width="60%">
<img src ="https://github.com/user-attachments/assets/a8c977a8-72e2-40e0-b5d3-4fcbc254abaf" width="30%">



<h1>푸시 알림 구현</h1>
<p>PWA 적용이 끝나고 추가적으로 푸시 알림을 구현하기 위해서, 서비스 워커의 동작을 더 자세히 이해해야했습니다.</p>
<h2>1. 서비스워커 학습 및 구현</h2>

### 1.1. 서비스워커란?

<p>애플리케이션과 브라우저 사이에서 동작하는 프록시(proxy) 역할을 하는 스크립트입니다. 브라우저의 메인 스레드와 별도로 동작하는 백그라운드 스크립트로, 주로 오프라인 지원, 푸시 알림, 백그라운드 동기화 등 PWA (Progressive Web App)의 핵심 기능을 구현할 때 사용합니다.</p>

> [Service Worker API (MDN)](https://developer.mozilla.org/ko/docs/Web/API/Service_Worker_API">https://developer.mozilla.org/ko/docs/Web/API/Service_Worker_API)

<h3>1.2. 서비스워커의 주요기능</h3>
<ul>
<li>오프라인 캐싱 - 네트워크 연결 없어도 이용 가능하도록 지원</li>
<li>네트워크 요청 가로채기 - 요청을 가로채서 캐시된 데이터 제공 또는 네트워크로 전달</li>
<li>푸시 알림 - 웹 앱에 푸시 알림을 전송</li>
<li>백그라운드 동기화 - 사용자가 오프라인일 때 수행하지 못한 작업을 나중에 네트워크 연결 시 실행</li>
<li>자원 캐싱 전략 설정 - 이미지, JS, CSS 등의 정적 자원을 캐싱하여 성능 최적화</li>
</ul>
<h3>1.3. 서비스워커의 동작 상태</h3>
<ol>
<li>
<p>등록 (Register)</p>
<p>브라우저에 서비스 워커를 등록</p>
</li>
<li>
<p>설치 (Install)</p>
<p>초기 캐싱 작업을 수행하여 필요한 정적 파일들을 캐시에 저장</p>
</li>
<li>
<p>활성화 (Activate)</p>
<p>이전 캐시를 정리하고 새로운 서비스 워커가 제어권 획득</p>
</li>
</ol>
<h3>1.4. 실제 구현</h3>
<p>학습한 내용을 토대로, 푸시 알림을 처리하기 위한 service-worker.js 코드를 작성했습니다.</p>
<img src ="https://github.com/user-attachments/assets/30e50745-0476-40c0-a551-ae3a817a3a14" width="80%">

<p>메인쓰레드에서 일어나야하는 작업도 PushNotiManager라는 컴포넌트를 만들어 라우트보다 상위에 위치시키고 관련 작업을 처리하도록 했습니다.</p>

<img src ="https://github.com/user-attachments/assets/211da851-30ae-46c1-8216-278f1054b4f1" width="80%">
<img src ="https://github.com/user-attachments/assets/6a557423-1072-4771-a71c-c9406d5bbb42" width="60%">

<p>빌드 전 로컬 서버를 이용한 테스트 결과, 잘 동작하였고, develop 브랜치에 그대로 적용하였습니다.</p>
<img src ="https://github.com/user-attachments/assets/2bc47e1d-955c-4cc0-b4e0-6fa5768de48d" width="40%">


## 2. 이슈 발생과 트러블 슈팅

### 2.1. 증상과 원인 분석

테스트 시 정상 작동하던 서비스워커가 develop 브랜치에 merge된 후 배포하고 나니, 푸시 알림을 띄우지 못하는 상황이 발생했습니다.

개발자 도구의 Application - Service workers를 통해 확인해보니, 직접 만든 service-worker.js는 보이지 않고 sw.js만 동작 중이었고, sw.js 내부에 제가 짠 코드는 찾아볼 수 없었습니다. 검색을 통해, sw.js는 VitePWA가 자동으로 등록하는 서비스워커의 이름이라는 것을 알게 되었습니다. 이말은 즉, 제가 짠 서비스워커가 어떠한 이유에서 등록되지 않았거나, 혹은 VitePWA가 자동으로 등록하는 서비스 워커에 의해 덮어씌워졌다는 것을 의미했습니다.

### 2.2. 해결 방안 모색

이리 저리 탐색을 해보면서 vite.config.js의 VitePWA의 manifest를 수정해보았지만, 몇 번의 PR을 올리는 와중에도 해결될 기미가 보이지 않았고, 얼마 후 공식문서에서 다음과 같은 내용을 발견합니다.

> [VitePWA 커스텀 서비스워커 가이드](https://vite-pwa-org.netlify.app/guide/inject-manifest.html)

직접 만든 커스텀 서비스워커를 적용하려면 어떻게 해야하는지에 대한 가이드였습니다.

가이드를 통해 확인한 결과 본인이 만든 커스텀 서비스워커를 사용하려면,

아래의 두 속성을 manifest에 추가하고,

<img src ="https://github.com/user-attachments/assets/e6cb9241-a6d5-4fd2-89b0-06399f12148d" width="50%">

직접 만든 서비스워커 상단에 다음의 코드를 추가한 후,

<img src ="https://github.com/user-attachments/assets/eab77b5c-c607-4827-bbef-886a24d92c25" width="60%">

dev_dependency에 workbox-precaching까지 추가해줘야 동작한다는 것을 알게되었습니다.

<img src ="https://github.com/user-attachments/assets/22c409ce-d121-4d32-a1cc-99da06cd000e" width="50%">

### 2.3. 해결

앞서 나온 방식을 적용하면 VitePWA가 자동으로 커스텀 서비스워커에 프리캐싱된 데이터들을 주입하고 등록하므로, 기존 PushNotiManager 컴포넌트에서 서비스워커를 직접 등록하던 절차가 필요 없어졌고, 이에 따라 해당 내용을 삭제하였습니다.

추가적으로, iOS에서 알림권한과 관련하여 별개의 이슈*가 존재하여, PushNotiManager를 usePushNoti라는 훅으로 변형시켜 알림 권한 요청 및 구독 설정하는 부분을 함수로 재사용할 수 있도록 하였습니다.

<img src ="https://github.com/user-attachments/assets/74137051-8420-46ff-a301-638615f058d6" width="80%">

\* iOS 사파리에서는 반드시 웹앱을 바탕화면에 설치하고, 권한을 명시적으로 물어봐야한다고 강제하고 있습니다.

> [관련 링크 1 - 알림을 위해 사용자에게 문의하기 (Apple)](https://developer.apple.com/documentation/usernotifications/asking-permission-to-use-notifications)

> [관련 링크 2 - 웹앱과 브라우저에서 푸시 알림 보내기 (Apple)](https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers)

> [관련 링크 3 - Notification API (MDN)](https://developer.mozilla.org/ko/docs/Web/API/Notifications_API)

> [관련 링크 4 - Notification API 사용 (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API/Using_the_Notifications_API)

그렇게 푸시 알림을 띄우는데 성공하였습니다.

### 2.4. 완전한 해결

그렇게 잘 마무리지었나 싶었는데, 이번엔 개발중인 로컬서버에서 서비스워커를 지웠더니 재등록 되지 않는 이슈가 발생했습니다. 동시에, service-worker.js 파일의 첫줄에서 모듈 import 관련 에러가 발생하고 있었습니다.

공식문서를 다시 찾아본 결과, 로컬에서 VitePWA가 자동으로 서비스워커를 등록하게 하려면 devOptions 속성을 추가해줘야하고, ESM 방식을 쓰려면 그 안에 type: ‘module’까지 추가해야했습니다.

> [VitePWA 개발 가이드](https://vite-pwa-org.netlify.app/guide/development.html)

이건 푸시알림 기능을 추가하기 시작할때부터 알고 적용했어야 했는데, 이전 PushNotiManager에선 직접 서비스워커를 등록하고 사용했기에, 안된다는 사실조차 인지하지 못하고 있었고, 우연히 서비스워커를 삭제하고 나서야 재등록이 안되어 알게 되었습니다.

<img src ="https://github.com/user-attachments/assets/490ed79a-0a28-43e4-b76d-f6461e60ec3d" width="40%">

그렇게 속성을 추가하고 로컬서버에서 잘 동작하는 것을 확인 한 후, PWA 적용과 푸시알림 적용은 마무리되었습니다.