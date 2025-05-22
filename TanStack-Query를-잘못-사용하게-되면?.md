# ☠ 1. 문제 상황
문제는 로그인 계정을 <u>다른 계정으로 전환</u>하면서 발생했다. 로그인을 하고 메인화면에 랜딩하자마자, 내 마음을 아프게 만든 그 단어...<br/><br/>
<img width="450" alt="image" src="https://github.com/user-attachments/assets/60cd1cbe-fb28-44fd-a24b-93767d6f6bb2" /> (선택 안됨...)
<br/><br/>위 사진처럼 헤더에 `선택 안됨` 단어가 등장하게 되는 경우는, 다음과 같이 두 가지다.
<br/>

1. 아무런 팀을 선택하지 않은 경우
2. 현재 선택한 팀이 팀 리스트에 없는 경우

<br/>

# 🤔 2. 어디가 문제지?
`선택한 팀`과 `팀 리스트`는 로컬스토리지에 저장된다. 로그인 전환을 한다면 이런 상황이 일어나는 게 이상하지 않은 일이라고 생각될 수 있지만, **다음 코드**를 보면 생각이 바뀔 수 있다.<br/><br/>
로그아웃 훅 | 메인화면 팀 선택 관련 코드
--- | ---
<img width="450" alt="image" src="https://github.com/user-attachments/assets/737191c5-11bb-451f-9829-5ec66820bfe2" /> | <img width="450" alt="image" src="https://github.com/user-attachments/assets/8b8ac4a2-3296-4263-bb43-d11e917a2035" />
<br/>

즉, 로그아웃 시에 로컬스토리지에 있는 `선택한 팀 아이디`과 `팀 리스트`는 `removeTeams` 함수에 의해 모두 제거된다. 그리고 `팀 리스트`는 메인화면에 랜딩했을 때 서버로부터 새로 받아오고 이를 기반으로 필요한 로직을 수행하게 되는데, 두 번째 사진의 `useEffect`가 그 예시가 되시겠다.<br/> 로그아웃 후에 로그인을 한 경우는, 로컬스토리지에 `선택한 팀 아이디`데이터는 삭제되어 존재하지 않으므로, 받아온 팀 리스트의 0번째 팀의 아이디를 로컬스토리지에 등록한다.
<br>
<br/>아 그리고 `팀 리스트`가 비어있을 때는, 헤더 자체가 아래와 같이 아예 다른 디자인을 띤다.<br>
<img width="430" alt="image" src="https://github.com/user-attachments/assets/d2b0c3a4-8e76-4289-b87d-3a022051a931" />


<br>
그래서 결국엔, <u>선택 안됨이라는 단어는 헤더에 등장해서는 안된다..</u>

그래서 당연하게 `팀 리스트`를 잘못 받아온 거라고 생각했.. 지만 아니었다. 팀은 분명 잘 받아오고 있었는데, 이게 웬걸 **팀 리스트에 없는 팀 아이디**가 로컬스토리지에 들어가있었다...
<br>
<img width="594" alt="image" src="https://github.com/user-attachments/assets/3c5871a9-fb5c-4973-bb42-665a1482ea3b" /> (팀 목록에 없는 45번 팀이 `selectedTeam`, 즉 `선택한 팀 아이디`에 들어가있는 것을 확인할 수 있다..)
<br><br>

# 💡 3. 왜 이런 버그가 발생했을까?
`선택한 팀 아이디`는 분명이 로그아웃 때 제거된 것을 확인했고, `팀 리스트` 요청에 대한 응답도 정상적인 것을 확인했다. 그런데, 45번팀은 어디서 온 걸까?...
<br><br><br>
**알고보니...**
<br><br><br>
<img width="439" alt="image" src="https://github.com/user-attachments/assets/536df499-0ddd-4950-975b-0868606569cb" />
<br>위 사진은 다른 계정, 정확히는 로그인 전환을 하기 이전 계정의 `팀 리스트`이다.
<br><br><br><br>결론적으로, <u>이전 계정에서 받아온 팀 리스트의 0번째 팀을 로컬스토리지에 저장 해놓고 있었던 것이다...</u>
<br><br><br><br><br>
`팀 리스트`는 TanStack Query의 `useQuery` 함수를 통해서, 서버로부터 가져온다.

<img width="439" alt="image" src="https://github.com/user-attachments/assets/2debe635-d98b-4f46-9012-6f99a8defd31" />

피드한줌은 session 기반의 인증, 인가 시스템을 사용하고 있다. 그리고 팀 리스트는 현재 로그인한 계정을 기준으로 가져와야하기 때문에, 쿠키에 담긴 session id를 사용하여 데이터를 받아오는 것으로 api가 설계되어있었다.
그리고 useQuery의 default staleTime은 0으로, query instance가 새로 생성될 때 마다. 즉, useQuery가 사용되는 컴포넌트가 마운트 될때 마다 queryFn을 실행하여 새로운 데이터를 가져온다.<br>그렇기 때문에, 새로운 계정에서 가져온 팀 리스트 데이터는 문제가 없었다.

<br>

서버로부터 받아온 최신 데이터는 정상적으로 받아왔는데, 상태가 이전 요청의 값을 참조하고 있다..? 바로바로 `캐시` 문제가 분명했다. 캐시가 교체되기 직전 찰나의 순간 뭔가가 이루어진 것이 분명했다.
<br><br>

# 💵 4. TanStack Query의 캐싱 정책
TanStack Query의 캐싱 정책은 기본적으로 **Stale-While-Revalidate(SWR)** 전략을 따른다. SWR은 캐시된 데이터를 우선 반환하면서, 동시에 백그라운드에서 최신 데이터를 가져와 업데이트하는 전략이다. 주요 개념을 정리하면 다음과 같다.

✅ staleTime (기본값: 0)
- 데이터가 "오래된(stale)" 상태로 간주되기까지의 시간
- 기본값은 0이므로, 데이터를 요청한 후 즉시 stale 상태가 됨
- staleTime: Infinity로 설정하면 데이터를 항상 fresh 상태로 유지하여, 다시 가져오지 않음

✅ gcTime (기본값: 5 * 60 * 1000 → 5분)
- 데이터가 캐시에 남아있는 시간 (stale 여부와 무관) <u>(useQuery가 쓰인 컴포넌트가 언마운트 된 시점부터 적용! 화면 켜놓고 백날천날 기다려도 캐시는 살아있음)</u>
- gcTime이 지나면 캐시에서 자동으로 삭제됨
- gcTime: Infinity로 설정하면 브라우저가 종료되거나 refresh 될때까지 캐시 유지
<br>

그리고 이를 기반으로 이번 에러가 발생하게 된 경위를 다음과 같이 정리할 수 있다.

✏️ 버그 발생 경위
1. 계정 전환을 하고 메인페이지 랜딩 시, useQuery 훅을 호출 하여 팀 리스트를 받아옴
2. 이때 **기존 캐시 데이터를 즉시 반환.** → session id를 기준으로 구분하는 api였기 때문에, queryKey를 따로 지정해주지 않음. 따라서 지난 계정에서 응답 받은 팀리스트를 반환 받음 (백그라운드에서 새로운 팀 리스트 가져오는 중)
3. 새로운 팀 리스트가 도착하기 전 찰나의 순간, 캐시된 데이터를 기준으로 0번째 팀을 선택.
4. 새로운 팀 리스트가 도착해서 useEffect의 콜백이 다시 호출 되지만, 이미 `선택된 팀`이 존재하기에 무효...
5. 결국 선택한 팀이 팀 리스트에 존재하지 않으므로, `선택 안됨`이 출력됨

<br><br>

# 🔑 5. 결론과 해결
결론적으로 이번 버그는, TanStack Query의 캐싱 정책에 대한 잘못된 이해였다.
TanStack Query는 Cache First나 NetWork First 기반이 아닌, SWR 기반이었다. 그리고 gcTime의 적용은 api call이 이뤄진 직후가 아닌, 해당 쿼리 인스턴스의 참조가 없어진 직후 (즉, garbage Collector에 의해 제거된 이후)부터 적용되는 것이었다. cache control 기반의 캐싱과는 캐싱 만료 정책이 다른 것이다. (cache control은 api 응답이 왔을 때부터 캐싱만료 타이머 설정)
그리고 이 내용은, TanStack Query v4에서 `cacheTime`이라고 불리던 것이 v5에서 `gcTime`으로 바뀌게 된 서사를 만들었다.
<img width="797" alt="image" src="https://github.com/user-attachments/assets/e756973e-0b58-4023-9b73-8c20a5f32c78" />

<br>

해결은 두가지 방법이 있겠다.
queryKey에 계정을 독립적으로 구분하는 ID같은 value를 전달한다던가, gcTime을 0으로 준다던가,,



