---
layout: post
date: 2026-12-10
title: "CSP 위반 보고가 0건이어도 결제는 실패할 수 있다"
subtitle: "동일 출처 정책 위의 장치들을 한 지도에 놓고, 결제창 사례로 CSP와 SameSite를 가른다"
tags: [CSP, 보안, 브라우저, 결제, 아키텍처]
---

제가 확인한 한 사례에서는 가맹점 페이지에 외부 결제창을 붙이고 브라우저 보안 규칙을 엄격하게 걸었습니다. PC에서는 규칙 위반 없이 결제창 흐름이 끝났습니다. 모바일에서는 인증을 마치고 가맹점으로 돌아오는 요청에 세션 쿠키가 실리지 않았습니다. 이 실패는 그 규칙을 어긴 결과가 아니었습니다. 쿠키를 실을지 정하는 다른 장치의 일이었습니다. 그 판단은 규칙의 위반 보고에 나타나지 않습니다.

이 보안 규칙의 이름은 Content-Security-Policy, 줄여서 CSP입니다. CSP는 페이지가 가져오거나 실행할 수 있는 리소스를 제어합니다.[^csp3-abstract] CSP는 브라우저 보안 장치 가운데 하나일 뿐입니다. 증상이 어느 장치의 일인지 가르려면 장치들의 자리를 먼저 알아야 합니다.

**동일 출처 정책 위의 지도**에서는 CORS, CSP, SameSite 쿠키, Fetch Metadata를 어디서 선언하는지 한 표로 봅니다. **CSP 지시어와 Report-Only**는 결제창 사례에 비추어 읽습니다. **CSP 위반이 아닌 SameSite 현상**을 따라가며 같은 복귀 실패를 어떤 증거로 가르는지 정리합니다.

용어를 정해 둡니다. 가맹점 페이지는 상점이 운영하는 결제 시작 화면입니다. 결제 도메인은 결제창과 인증 화면을 내려 주는 쪽의 도메인입니다. 외부 결제창 SDK(이하 SDK)는 가맹점 페이지가 결제창을 부르려고 싣는 라이브러리입니다. 인증이 끝나면 결제 도메인 문서가 가맹점의 복귀 주소로 POST를 보내고, 이 요청을 복귀 요청이라고 부르겠습니다.

예시 도메인은 `merchant.example`(가맹점 페이지)과 `pay.example`(결제 도메인)입니다. `.example` 도메인은 모두 실제 도메인이 아닙니다.

명세와 MDN 같은 1차 출처는 각주로 밝힙니다. 이 출처는 모두 2026-12-10에 확인했습니다. "돌려 본 결과"는 제가 Chrome 158에서 로컬 두 출처 사이로 조건마다 한 번 실행한 관측만 가리킵니다. 출처가 아니라 관측이어서, 다른 브라우저와 버전에서도 같다는 보장이 없습니다.

## 동일 출처 정책 위의 지도는 선언하는 자리로 그린다

브라우저 보안 장치는 동일 출처 정책(same-origin policy) 위에 놓입니다. 이 정책은 출처가 다른 문서 사이에서 읽기를 대체로 막고 쓰기를 대체로 허용합니다. MDN은 쓰기를 이렇게 적습니다.[^mdn-sop]

> Cross-origin writes are typically allowed. Examples are links, redirects, and form submissions.

이 글에서 따라가는 결제 흐름은 대부분 쓰기입니다. 폼 제출과 리디렉션이 가맹점과 결제 도메인 사이를 오갑니다. 그러니 어디선가 막힌다면, 기본 규칙 위에 누가 무엇을 얹었는지 찾아야 합니다.

출처(origin)와 사이트(site)는 다른 단위입니다. 출처는 스킴, 포트, 호스트가 모두 같아야 같은 출처입니다.[^html-origin] 사이트는 스킴과 등록 가능한 도메인으로 가르며 포트를 보지 않습니다.[^html-site] `merchant.example`과 `pay.example`은 사이트도 다릅니다. 뒤에서 쿠키가 이 사이트 단위로 움직입니다.

아래 표는 동일 출처 정책 위에 얹힌 장치를 선언하는 자리와 함께 놓은 지도입니다. 이 글은 CSP, SameSite, Fetch Metadata만 깊게 다루고, 나머지는 자리만 표시합니다.

| 장치 | 선언하는 자리 | 푸는가, 조이는가 (동일 출처 정책 기준) | 한 줄 정의 |
|---|---|---|---|
| 동일 출처 정책 | 브라우저 기본값 | 기본 경계 | 쓰기는 대체로 허용하고 읽기는 대체로 막는다 |
| CORS | 서버 응답 | 푼다 | 응답을 다른 출처가 공유할 수 있다고 선언한다 |
| CSP | 응답 헤더, meta 요소 | 조인다 | 페이지가 가져오거나 실행할 리소스를 제어한다 |
| frame-ancestors | CSP 지시어 | 조인다 | 이 문서를 임베드할 수 있는 쪽을 제한한다 |
| SameSite | 쿠키 속성 | 조인다 | 쿠키가 실리는 요청의 범위를 정한다 |
| Fetch Metadata | 브라우저가 붙이는 요청 헤더 | 둘 다 아니다 | 요청이 만들어진 방식과 쓰일 맥락을 서버에 알린다 |
| HSTS | 서버 응답 헤더 | 조인다 | 보안 연결로만 통신하게 한다 |
| Referrer-Policy | 응답 헤더, meta 요소, referrerpolicy 속성 | 조인다 | Referer 정보의 범위를 정한다 |
| Permissions-Policy | 응답 헤더, iframe의 allow 속성 | 조인다 | 기능별 허용 출처를 정한다 |
| COOP, COEP | 서버 응답 헤더 | 조인다 | 함께 써야 교차 출처 격리가 된다 |
| SRI | script, link 요소의 integrity 속성 | 조인다 | 가져온 리소스가 바뀌지 않았는지 검증한다 |



표를 가르는 기준은 누가 어디서 선언하고 누가 시행하는가입니다. 선언한 쪽은 대체로 자기 쪽 동작을 바꿉니다. 가맹점 서버가 가맹점 문서에 선언한 CSP는 결제 도메인 문서의 동작을 바꾸지 않습니다. 이 두 문장은 표를 보고 제가 정리한 것이고, 인용이 아닙니다.

이 정리의 예외는 Permissions-Policy입니다. 임베드한 문서의 정책과 iframe의 allow 속성이 임베드된 문서의 기능에 영향을 줍니다.[^permpol]

가장 오해하기 쉬운 장치는 CORS입니다. CORS는 서버가 응답을 다른 출처와 공유할 수 있다고 선언하는 선택 가입(opt-in) 장치입니다.[^fetch-cors] 서버는 폼 제출처럼 보이는 요청을 받으려고 가입할 필요가 없습니다.[^mdn-cors] 그래서 폼 제출처럼 보이는 요청에서 CORS는 서버를 지키는 문이 아니라, 응답을 다른 출처의 스크립트가 읽게 해 주는 허가서입니다. 이 결론은 세 출처를 근거로 제가 내렸습니다. 어느 출처에도 그대로 적혀 있지 않습니다.

**장치를 만나면 먼저 "누가 선언하고 누구의 동작을 바꾸는가"를 묻습니다.**

**여기까지 정리하면** 제가 하려던 이야기는 이렇습니다. 동일 출처 정책은 다른 출처로 보내는 쓰기를 대체로 열어 두므로, 결제창 흐름의 제출은 기본 규칙에서 막히지 않습니다. 그 위에 얹힌 장치마다 선언하는 자리가 다릅니다. 선언한 쪽은 대체로 자기 쪽 동작을 바꿉니다. CORS도 폼 제출처럼 보이는 요청에서는 서버를 지키는 문이 아니라 읽기를 허락하는 선언이었습니다. 그렇다면 페이지가 불러오고 실행하는 것을 직접 고르는 CSP는 어디까지 덮고, 어디는 덮지 못합니까.

## CSP 지시어와 Report-Only는 덮는 범위부터 읽는다

CSP는 응답 헤더나 meta 요소로 전달하는 정책이고, 정책 안의 규칙 하나하나를 지시어(directive)라고 부릅니다.[^csp3-report-only] 지시어마다 덮는 동작이 다릅니다.

### `default-src 'none'`은 출발점이지만 전부를 덮지 않는다

아래는 설명용 예시이고, 제가 확인한 사례의 정책이 아닙니다.

```http
Content-Security-Policy: default-src 'none'; script-src 'nonce-X'; style-src 'self'; frame-src https://pay.example; form-action https://pay.example
```

default-src는 값을 물려주지 않고, 해당 지시어가 없을 때 대신 쓰는 fallback입니다. CSP3은 "There is no inheritance."라고 적습니다.[^csp3-fallback] fallback 목록은 리소스를 가져오는 fetch 지시어만 담습니다. form-action과 base-uri는 목록에 없고, MDN 표도 두 지시어의 default-src fallback 칸에 No라고 적습니다.[^mdn-form-action] frame-ancestors도 같습니다. CSP3은 "a policy that declares default-src 'none' will still allow the resource to be embedded by anyone."라고 적습니다.[^csp3-ancestors]

돌려 본 결과도 같았습니다. `default-src 'none'`만 건 문서가 다른 출처로 폼을 POST하자 요청이 도착했습니다. 그래도 `default-src 'none'`은 좋은 출발점입니다. default-src가 없는 정책은 유출을 막지 못하고, 정책의 유출 방어력은 가장 느슨한 지시어가 정하기 때문입니다.[^csp3-exfil]

**`default-src 'none'`은 fetch 지시어만 덮습니다. form-action, frame-ancestors, base-uri는 따로 적어야 합니다.**

### 결제창 SDK가 있는 가맹점 페이지에서는 어디가 닿는가

SDK가 있는 가맹점 페이지에서 정책에 막힐 수 있는 곳 가운데 이 글은 script-src, style-src, frame-src, form-action을 봅니다. SDK 내부 구현은 이 글의 범위가 아닙니다. 아래는 SDK나 SDK가 부르는 스크립트가 그 동작을 쓴다면 어디서 막히는지를 적은 것입니다.

**script-src는 실행을 고릅니다.** `eval()`과 `Function()`은 `'unsafe-eval'` 없이는 막히고 EvalError를 던집니다.[^csp3-eval] 인라인 스크립트는 nonce로 엽니다. nonce는 정책에 적은 값과 script 요소의 nonce 속성값이 같을 때 그 요소를 허용하는 표지입니다.[^csp3-nonce]

같은 지시어에 nonce나 hash를 더하면 브라우저가 `'unsafe-inline'`을 무시합니다.[^mdn-csp] 돌려 본 결과 `script-src 'unsafe-inline' 'nonce-X'`에서는 nonce를 단 인라인 스크립트만 실행됐습니다. `script-src 'unsafe-inline'`만 걸면 둘 다 실행됐습니다. nonce 하나를 더했을 뿐인데 이미 있던 키워드의 뜻이 바뀝니다.

`'strict-dynamic'`을 더하면 브라우저는 스크립트 로딩에서 host-source와 `'self'`를 무시하고, nonce와 hash는 유지합니다.[^csp3-strict] 돌려 본 결과 nonce 스크립트가 만든 script 요소는 실행됐습니다. 소스 목록에 출처를 적었어도, nonce 없이 HTML에 직접 적힌 `<script src>` 요소는 막혔습니다. 호스트 허용 목록에 기대어 SDK를 불러오던 페이지라면 이 조합에서 로드 방식이 바뀝니다.

**style-src는 스타일 적용을 고릅니다.** style 요소는 style-src-elem이, style 속성은 style-src-attr이 맡고, 둘 다 style-src를 거쳐 default-src로 내려갑니다.[^csp3-fallback] 돌려 본 결과 `style-src 'self'`에서 `setAttribute('style', ...)`와 style 요소에 넣은 텍스트는 위반으로 막혔습니다. `el.style.color` 대입은 위반 없이 적용됐습니다. 인라인 검사에서 nonce는 style 요소에만 적용되고 style 속성에는 적용되지 않습니다.[^csp3-nonce] 그래서 외부 코드가 style 속성에 값을 넣는다면 nonce만으로는 열 수 없습니다.

**frame-src는 임베드를 고릅니다.** 결제창이 iframe으로 뜨면 iframe 요청의 목적지가 frame-src로 매핑되고, frame-src가 없으면 child-src, default-src 순으로 내려갑니다.[^csp3-frame] 리디렉션 대상도 소스 목록과 대조되고, 이때 경로 부분은 무시됩니다.[^csp3-frame] 돌려 본 결과 frame-src에 결제 도메인만 적은 문서에서 iframe이 결제 도메인의 302로 가맹점 경로를 향했습니다. 이때 첫 hop은 도착했고 두 번째 hop은 막혔습니다. frame-src의 소스 목록에는 결제창이 처음 여는 주소와 거쳐 가는 주소가 모두 필요합니다. frame-src는 자식 탐색에 로드되는 URL만 제한하므로,[^csp3-frame] 결제창이 팝업이나 전체 화면 이동이라면 frame-src의 제한이 닿지 않습니다.

**form-action은 폼 제출의 목표 URL을 고릅니다.** CSP3은 이 지시어가 "restricts the URLs which can be used as the target of a form submissions from a given context"라고 적습니다.[^csp3-form] 요점은 컨텍스트가 누구의 것이냐입니다. 탐색 요청의 정책은 요청을 시작한 소스 문서의 정책 묶음에서 옵니다.[^html-navigate] 그러니 가맹점의 form-action이 통제하는 것은 가맹점 문서가 시작하는 제출, 곧 결제창으로 보내는 제출입니다. 이 연결은 명세 세 곳을 이은 제 해석이고, 그대로 적은 문장은 없습니다.

제출 뒤의 리디렉션은 브라우저마다 다릅니다. CSP3의 form-action 절에는 redirect라는 낱말이 없습니다.[^csp3-form] MDN은 구현이 "inconsistent"하다고 적습니다.[^mdn-form-action] 돌려 본 결과 결제 도메인만 허용한 문서의 폼 POST는 결제 도메인에 도착했습니다. 그 302가 가리킨 가맹점 경로에는 도착하지 않았습니다. 복귀 실패가 나면 가맹점의 form-action부터 의심하기 쉽습니다. 그러나 이 지시어는 내 문서가 보내는 제출을 통제할 뿐, 받는 쪽을 지키지 않습니다.

**지시어를 읽을 때는 이름보다 "어느 동작을 누구의 문서가 시작하는가"를 봅니다.**

### enforce와 Report-Only는 같은 정책을 다른 강도로 건다

enforce는 정책을 어기는 동작을 막습니다. Report-Only는 막지 않고 효과를 관찰하게 합니다. CSP3은 이를 "monitoring (but not enforcing) their effects"라고 적습니다.[^csp3-report-only] 두 헤더는 한 응답에 함께 보낼 수 있지만, meta 요소로는 Report-Only를 전달할 수 없습니다.[^csp3-report-only] 돌려 본 결과 Report-Only 정책에서 위반은 보고됐고 페이지는 계속 동작했습니다.

이제 처음 사례의 PC 쪽입니다. 제가 확인한 한 사례에서는 PC 브라우저에 `default-src 'none'`을 바탕으로 한 엄격한 정책을 enforce로 걸었는데도 SDK 흐름이 위반 없이 끝났습니다. 한 번의 PC 관측이라서, 엄격한 정책과 SDK가 공존한다고 일반화하지 않습니다. 정책 전문과 허용 목록도 싣지 않습니다.

이 사례에서 가져갈 것은 다른 판단입니다. 위반 보고가 비어 있다는 것은 결제가 성공한다는 증거가 아닙니다. CSP3 본문(2026-12-08 판)을 전체 텍스트로 검색하면 cookie라는 낱말이 0건입니다. 쿠키를 실을지 정하는 일은 CSP3의 대상이 아니라고 읽습니다. Reporting API로 보내는 보고는 전달도 보장되지 않습니다. Reporting API 명세는 "reporting is not intended to be used as a reliable communications channel"이라고 적습니다.[^reporting]

### 위반 보고는 문서 안의 이벤트와 서버로 가는 보고로 받는다

위반은 문서 안에서 securitypolicyviolation 이벤트로 받고,[^csp3-violation] 서버로 보내는 보고로도 받습니다. report-to가 가리키는 이름은 Reporting-Endpoints 헤더가 URL과 잇고, 보안 연결이 아닌 엔드포인트는 무시됩니다.[^mdn-reporting]

인라인 위반의 blocked 리소스는 "inline"으로, 막힌 eval은 "eval"로 보고됩니다.[^csp3-violation] 이 보고는 CSP가 막은 곳을 알려 줍니다. CSP가 보지 않는 곳의 실패는 알려 주지 않습니다.

**여기까지 정리하면** 처음부터 제가 하려던 이야기는 이렇습니다. 지도에서는 장치마다 선언하는 자리가 다르다는 것을 봤고, CSP에서는 지시어마다 덮는 동작이 다르다는 것을 봤습니다. `default-src 'none'`은 form-action이나 frame-ancestors를 덮지 않습니다. nonce 같은 키워드는 같은 지시어의 다른 키워드가 가진 뜻을 바꿉니다. 위반 보고는 CSP가 보는 동작만 알려 줍니다. 그러면 위반이 하나도 없는데 복귀가 실패하면 무엇부터 봐야 합니까.

## CSP 위반이 아닌 SameSite 현상은 요청에 남은 흔적으로 가른다

이제 모바일 사례로 돌아갑니다. 인증을 마친 뒤 결제 도메인이 가맹점 복귀 주소로 POST를 보냈습니다. 이 복귀 요청은 `Sec-Fetch-Site: cross-site`로 도착했습니다. 복귀 요청에 SameSite=Lax 세션 쿠키가 실리지 않았습니다. CSP 위반이 아니라 SameSite 현상이었습니다. PC와 모바일 사이에 차이가 난 원인은 확인하지 못했습니다.

복귀 요청이 cross-site인 이유는 명세로 설명할 수 있습니다. 링크, location 설정, 폼 제출 같은 탐색은 Sec-Fetch-Site에 same-origin, same-site, cross-site 중 하나를 받습니다.[^fetch-metadata] 결제 도메인 문서가 가맹점으로 제출하는 폼은 서로 다른 사이트 사이의 제출이어서 cross-site를 받습니다. 돌려 본 결과 로컬 복귀 요청도 Sec-Fetch-Site 값이 cross-site였습니다.

Lax 쿠키가 이 요청에 실리지 않는 이유도 명세에 있습니다. 쿠키 명세인 RFC 6265bis는 확인일(2026-12-10)에도 Internet-Draft입니다.[^rfc6265bis] 이 명세에서 Lax 쿠키는 같은 사이트 요청과 교차 사이트 최상위 탐색에 실립니다.[^rfc6265bis] 단 이 예외는 안전한 메서드를 쓰는 최상위 탐색에만 적용됩니다.[^rfc6265bis] 안전한 메서드는 GET, HEAD, OPTIONS, TRACE이고 POST는 여기에 없습니다.[^rfc9110]

리디렉션에서 메서드가 바뀌면 안전한 메서드인지는 현재 hop의 메서드로 정합니다.[^rfc6265bis] 돌려 본 결과 결제 도메인이 303으로 되돌려 가맹점이 GET으로 받는 흐름에서는 Lax 쿠키가 실렸습니다.

복귀 요청이 가맹점 서버에 닿기까지 지나는 관문을 세로로 그리면 이렇습니다. 관문마다 남는 흔적이 다릅니다.

```text
결제 도메인 문서가 복귀 주소로 POST를 시작한다
        ↓
[송신 문서의 CSP]  결제 도메인 문서의 form-action
        막히면: 요청이 가맹점에 도착하지 않는다
        남는 흔적: CSP 위반 이벤트나 보고
        ↓
[브라우저의 쿠키 판단]  SameSite
        막히면: 요청은 도착하고 쿠키만 빠진다
        남는 흔적: 요청의 Cookie 헤더에 해당 쿠키가 없다
        ↓
[가맹점 서버의 판정]  서버가 Sec-Fetch-Site를 보도록 만든 경우에만
        막히면: 서버가 요청을 거절한다
        남는 흔적: 요청의 Sec-Fetch-Site 값이 cross-site
```



송신 문서의 CSP는 그 문서가 시작하는 제출을 막습니다. 돌려 본 결과 결제 도메인 역할 문서에 `form-action 'none'`을 걸자 복귀 요청이 가맹점에 도착하지 않았습니다. 앞 절에서 본 대로 form-action은 요청을 시작한 문서의 정책입니다. 그러니 가맹점의 form-action은 복귀 요청에 걸리지 않습니다. 걸리는 쪽은 결제 도메인 문서의 정책입니다. 정책이 걸린 문서가 외부 POST를 받는 반대편 절반은 직접 돌려 보지 못했습니다.

가맹점 서버의 판정은 서버가 만들어 둔 경우에만 있습니다. web.dev 가이드는 교차 사이트 요청 중 단순한 최상위 GET 탐색만 열어 두는 서버 패턴을 Resource Isolation Policy라고 부릅니다.[^webdev] 이 이름은 명세 용어가 아니라 가이드(갱신일 2020-06-04)의 패턴 이름입니다. 사례의 서버가 썼다는 말도 아닙니다. 이 패턴이라면 GET이 아닌 복귀 요청은 열어 둔 범위 밖입니다.

브라우저의 쿠키 판단이 사례의 실패가 난 곳이라 길게 봅니다. 명세는 SameSite 속성이 없는 쿠키를 조회 단계에서 Lax와 같게 다룹니다.[^rfc6265bis] 그런데 명세에 예외가 있습니다. "Lax-allowing-unsafe"는 SameSite를 명시하지 않은 쿠키에만 적용할 수 있고, 만든 지 2분 이하로 제한하는 것이 합리적이라고 적습니다.[^rfc6265bis] Chromium 문서는 같은 예외를 "Lax + POST"라고 부르고, 명시한 Lax 쿠키는 교차 사이트 POST에 실리지 않는다고 적습니다.[^chromium-samesite]

로컬 서버가 속성이 다른 쿠키 넷을 내려 줬습니다. 결제 도메인 역할 문서가 쿠키를 받은 직후와 130초 뒤에 이 서버로 폼을 POST했습니다. 시점마다 한 번씩 돌려 본 결과입니다.

| 쿠키 | 받은 직후 복귀 요청 | 130초 뒤 복귀 요청 |
|---|---|---|
| SameSite=Lax 명시 | 안 실림 | 안 실림 |
| SameSite 속성 없음 | 실림 | 안 실림 |
| SameSite=None; Secure | 실림 | 실림 |
| SameSite=Strict 명시 | 안 실림 | 안 실림 |



Chrome에서 속성 없는 쿠키는 받은 지 2분 안에 복귀하는 빠른 시험을 통과합니다. 2분이 지난 뒤 복귀하는 사용자에게는 실리지 않습니다. Chromium 테스트 안내는 쿠키를 받고 POST하기까지 2분보다 짧은 지연과 긴 지연을 모두 시험하라고 권하고, 온라인 결제를 시험 대상으로 꼽습니다.[^chromium-test] 이 차이가 그 이유로 읽힙니다.

한계가 있습니다. Chromium 문서는 2021-03에 이 예외를 적었습니다(갱신일 2021-03-18). Chromium 소스의 158.0.8127.108 태그와 2026-12-10의 main 브랜치는 둘 다 속성 없는 쿠키를 만든 지 2분 이하일 때 이 예외로 다룹니다.[^chromium-src] 두 시점 모두 예외를 끄는 기능(`SameSiteDefaultChecksMethodRigorously`)이 기본으로 꺼져 있습니다.[^chromium-src] 이 상태는 소스의 기본값이고 실행 옵션으로 바뀝니다. 돌려 본 Chrome 158 한 대에서도 이 예외가 유지됐습니다.

Chromium 테스트 안내는 이 예외가 앞으로 없어질 것이라고도 적습니다.[^chromium-test] 예외를 끈 상태(`--enable-features=SameSiteDefaultChecksMethodRigorously`)에서는 쿠키를 받은 직후에도 속성 없는 쿠키가 실리지 않았습니다.

**속성을 적지 않은 쿠키와 Lax를 적은 쿠키는 같은 복귀 요청에서 다르게 실립니다. 내 쿠키가 어느 쪽인지 먼저 확인합니다.**

### 쿠키를 바꾸거나, 쿠키에 기대지 않거나

Chromium 테스트 안내는 쿠키를 바꾸는 방법과 쿠키에 기대지 않는 방법을 적습니다. 최상위 교차 사이트 POST에 쿠키가 필요하면 `SameSite=None; Secure`를 지정해야 합니다. 또는 POST/Redirect/GET 패턴으로 그 요청에서 쿠키가 필요한 일을 없앨 수 있습니다.[^chromium-test] 지금 상태는 복귀 요청에 쿠키가 실리지 않는 것입니다. 이 상태와 비교해 얻는 것과 잃는 것을 적습니다.

- **쿠키를 `SameSite=None; Secure`로 바꿉니다.** 얻는 것은 복귀 요청에 쿠키가 실리는 것입니다. 돌려 본 결과 이 쿠키는 받은 직후에도 130초 뒤에도 실렸습니다. 잃는 것은 교차 사이트 POST를 막던 Lax의 제한입니다. RFC 6265bis는 Lax를 POST 같은 안전하지 않은 메서드에 기대는 CSRF 공격에 대한 심층 방어라고 적습니다.[^rfc6265bis] RFC 6265bis는 Lax가 CSRF 전반에 대한 견고한 방어는 아니라고도 적습니다.[^rfc6265bis]
- **복귀 요청이 쿠키를 필요로 하지 않게 흐름을 바꿉니다.** 얻는 것은 쿠키 속성을 건드리지 않고도 복귀 요청의 실패 원인이 사라지는 것입니다. 잃는 것은 가맹점 서버 흐름을 고쳐야 한다는 점입니다. 쿠키 없이 복귀 요청을 기존 세션과 어떻게 맞출지도 따로 설계해야 합니다.

어느 쪽이 맞는지는 가맹점의 사정이 정합니다. 기준은 고칠 수 있는 쪽이 쿠키를 발급하는 코드인지 복귀를 처리하는 서버 흐름인지입니다. 이 쿠키가 다른 교차 사이트 요청에 실려도 되는지도 따집니다. 지금 쿠키가 속성 없는 쿠키라면, 쿠키를 받고 복귀하기까지 2분보다 짧은 지연과 긴 지연으로 모두 시험했는지 확인합니다.

**여기까지 정리하면** 처음부터 제가 하려던 이야기는 이렇습니다. 지도 위에서 CSP는 페이지가 불러오고 실행하는 것만 덮었습니다. 복귀 요청의 실패는 CSP 위반이 아니라 쿠키를 싣는 브라우저의 판단에서 나왔습니다. 그 판단은 쿠키 속성에 달려서, 속성이 없는 쿠키와 Lax를 적은 쿠키가 같은 요청에서 다르게 실렸습니다. 해결은 쿠키를 바꾸는 쪽과 쿠키에 기대지 않는 쪽으로 갈렸습니다. 그러면 다음에 CSP를 걸 때는 무엇부터 해야 합니까.

## 다음에는 정책보다 표를 먼저 그린다

다시 한다면 정책을 쓰기 전에 표부터 그리겠습니다. 막으려는 동작이 어느 장치의 일인지 적어 두겠습니다. 그 장치를 선언하는 쪽이 가맹점인지 결제 도메인인지도 적어 두겠습니다. 이렇게 하면 실패했을 때 볼 증거가 미리 정해집니다. 확인하지 못한 것도 있습니다. PC와 모바일 사이에 차이가 난 원인과 Safari와 Firefox의 실행 결과입니다.

[^csp3-abstract]: W3C, "Content Security Policy Level 3", Abstract와 전체 텍스트. W3C Working Draft(2026-12-08 판). <https://www.w3.org/TR/CSP3/>
[^mdn-sop]: MDN, "Same-origin policy". <https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Same-origin_policy>
[^html-origin]: WHATWG, HTML Standard, "Origin" 절(2026-12-09 판). <https://html.spec.whatwg.org/multipage/browsers.html#origin>
[^html-site]: WHATWG, HTML Standard, "Site" 절. <https://html.spec.whatwg.org/multipage/browsers.html#same-site>
[^fetch-cors]: WHATWG, Fetch Standard, "CORS protocol" 절(3.3절, 앵커 http-cors-protocol)(2026-12-08 판). <https://fetch.spec.whatwg.org/#http-cors-protocol>
[^mdn-cors]: MDN, "Cross-Origin Resource Sharing (CORS)". 서버가 폼 제출처럼 보이는 요청을 받으려고 preflight에 응답해 가입할 필요가 없다는 서술이 있습니다. <https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS>
[^csp3-report-only]: CSP3, 2.2절(지시어), 3.1절(헤더), 3.2절(Report-Only), 3.3절(meta), 8.1절(정책이 여럿일 때). 같은 응답에 두 헤더가 있을 때의 설명은 MDN, "Content Security Policy (CSP)" 가이드에 있습니다. <https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP>
[^csp3-fallback]: CSP3, 6.1절(fallback 설명)과 6.8.3절(fallback 목록).
[^mdn-form-action]: MDN, CSP 지시어 form-action과 base-uri의 default-src fallback 칸, form-action의 리디렉션 설명. <https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/form-action>
[^csp3-ancestors]: CSP3, 6.4.2절(frame-ancestors).
[^csp3-exfil]: CSP3, 8.6절(유출 방어).
[^csp3-eval]: CSP3, 6.1.10절과 4.4.1절(eval 계열 호출).
[^mdn-csp]: MDN, "Content Security Policy (CSP)" 가이드. nonce나 hash가 있으면 `'unsafe-inline'`이 무시된다는 서술은 CSP3 6.7.3.2절에도 있습니다. <https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP>
[^csp3-strict]: CSP3, 8.2절(`'strict-dynamic'`).
[^csp3-nonce]: CSP3, 6.7.3.3절(인라인 검사에서 nonce는 인라인 script와 style 요소에만 적용), 6.7.1.1절과 6.7.2.3절(요청 검사).
[^csp3-frame]: CSP3, 6.1.5절(frame-src), 6.8.1절(목적지 매핑), 6.8.3절(fallback), 7.6절(리디렉션).
[^csp3-form]: CSP3, 6.4.1절(form-action), 4.2.4절(탐색 검사).
[^html-navigate]: WHATWG, HTML Standard, 탐색 요청의 policy container를 정하는 "Snapshotting source snapshot params"와 "Create navigation params by fetching" 알고리즘(2026-12-09 판). <https://html.spec.whatwg.org/multipage/browsing-the-web.html#snapshotting-source-snapshot-params>, <https://html.spec.whatwg.org/multipage/browsing-the-web.html#create-navigation-params-by-fetching>
[^reporting]: W3C, "Reporting API", 1.1절(Guarantees). W3C Working Draft(2025-06-11 판). <https://www.w3.org/TR/reporting-1/>
[^csp3-violation]: CSP3, 5.5절(securitypolicyviolation 이벤트), 1.3절(blocked 리소스 표기).
[^mdn-reporting]: MDN, "Reporting-Endpoints". <https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Reporting-Endpoints>
[^fetch-metadata]: W3C, "Fetch Metadata Request Headers", 2.3절, 4.3절. W3C Working Draft(2026-09-21 판). <https://www.w3.org/TR/fetch-metadata/>
[^rfc6265bis]: IETF, "Cookies: HTTP State Management Mechanism"(draft-ietf-httpbis-rfc6265bis), 4.1.2.7절, 5.6.7절, 5.6.7.1절, 5.6.7.2절, 5.8.3절. <https://httpwg.org/http-extensions/draft-ietf-httpbis-rfc6265bis.html>
[^rfc9110]: IETF, RFC 9110, "Safe Methods" 절. <https://www.rfc-editor.org/rfc/rfc9110#name-safe-methods>
[^chromium-samesite]: Chromium Projects, "SameSite Updates"(갱신일 2021-03-18). <https://www.chromium.org/updates/same-site/>
[^chromium-test]: Chromium Projects, "SameSite Updates: Test and Debug"(갱신일 2021-03-18). <https://www.chromium.org/updates/same-site/test-debug/>
[^chromium-src]: Chromium 소스 저장소의 net/cookies/cookie_base.cc(GetEffectiveSameSite), net/cookies/canonical_cookie.cc(GetLaxAllowUnsafeThresholdAge), net/cookies/cookie_constants.cc(kLaxAllowUnsafeMaxAge), net/base/features.cc(kSameSiteDefaultChecksMethodRigorously). 태그 158.0.8127.108과 main 브랜치(커밋 df416af, 2026-12-10)를 읽었습니다. <https://chromium.googlesource.com/chromium/src/+/refs/tags/158.0.8127.108/net/cookies/cookie_base.cc>
[^permpol]: W3C, "Permissions Policy", 4.3절(상속 정책), 4.5절(컨테이너 정책). W3C Working Draft(2026-10-26 판). <https://www.w3.org/TR/permissions-policy/>
[^webdev]: web.dev, "Protect your resources from web attacks with Fetch Metadata"(갱신일 2020-06-04). <https://web.dev/articles/fetch-metadata>
