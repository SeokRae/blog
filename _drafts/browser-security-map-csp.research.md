# 리서치: 브라우저 보안 지도와 CSP (동일 출처 정책 위의 장치들)

- slug: `browser-security-map-csp`
- 확인일: 2026-12-10 (아래 모든 행이 같다)
- 내부 근거: 이 저장소에 없다. 작성자 경험은 작업 지시에 담긴 작성자 관측 두 건뿐이다. 익명화한 서술만 `## 작성자 관측 서술`에 두고, 재현 로그는 이 노트에 없다.
- 판정 뜻: 확정은 1차 출처 원문이 주장을 뒷받침한다는 뜻이다. 출처 간 불일치는 출처끼리 다르게 말한다는 뜻이다. 대조 못 함은 1차 출처에서 확인하지 못했다는 뜻이다.
- 인용 표기: «...» 안은 원문 그대로다. 여러 조각은 `…`로 이었다. MDN은 마크다운 원본을 읽었기 때문에 `{{...}}` 템플릿 표기가 남은 곳이 있다. BCD 행의 인용은 JSON 값 조각이고, 기능 경로는 주장 칸에 적었다.
- 인용 대조 방법: 내려받은 원문 텍스트에 인용 조각이 들어 있는지 기계적으로 확인했다. 따옴표 종류, 백틱, 별표, 밑줄, 줄 끝 하이픈은 정규화했다.
- 실행 관측은 1차 출처가 아니다. `## 실행 관측` 표에 분리했다.

## 문서 상태 (확인일 2026-12-10)

| 문서 | 상태 | 출처 |
|---|---|---|
| CSP Level 3 | W3C Working Draft, 8 December 2026 | https://www.w3.org/TR/CSP3/ |
| Fetch Metadata | W3C Working Draft, 21 September 2026 | https://www.w3.org/TR/fetch-metadata/ |
| Permissions Policy | W3C Working Draft, 26 October 2026 | https://www.w3.org/TR/permissions-policy/ |
| Subresource Integrity | W3C Working Draft, 20 March 2026 (sri-2) | https://www.w3.org/TR/sri-2/ |
| Reporting API | W3C Working Draft, 11 June 2025 | https://www.w3.org/TR/reporting-1/ |
| Referrer Policy | /TR/ 판은 2017-01-26 Candidate Recommendation. Editor's Draft는 20 March 2026 | https://w3c.github.io/webappsec-referrer-policy/ |
| 쿠키 명세 (RFC 6265bis) | 아직 Internet-Draft. 아래 H5 참조 | https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/ |
| HSTS (RFC 6797) | Standards Track, November 2012 | https://www.rfc-editor.org/rfc/rfc6797 |
| HTML, Fetch | Living Standard. HTML은 9 December 2026, Fetch는 8 December 2026 판을 읽었다 | https://html.spec.whatwg.org/ , https://fetch.spec.whatwg.org/ |

## 근거 (1차 출처 대조)

열: ID, 주장, 1차 출처, 원문 인용, 확인일, 판정.

### A. 동일 출처 정책과 CORS

| ID | 주장 | 1차 출처 | 원문 인용 | 확인일 | 판정 |
|---|---|---|---|---|---|
| A1 | 같은 출처는 스킴, 포트, 호스트가 모두 같을 때다 | https://html.spec.whatwg.org/multipage/browsers.html#origin | «their schemes and ports are identical, and their hosts are equal» | 2026-12-10 | 확정 |
| A2 | 동일 출처 정책은 교차 출처 쓰기(링크, 리디렉션, 폼 제출)와 삽입을 대체로 허용하고 읽기를 대체로 막는다 | https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Same-origin_policy | «Cross-origin writes are typically allowed. Examples are links, redirects, and form submissions.» … «Cross-origin reads are typically disallowed» | 2026-12-10 | 확정 |
| A3 | CORS 프로토콜은 응답이 다른 출처와 공유될 수 있다고 선언하게 하는 선택 가입 장치다 | https://fetch.spec.whatwg.org/#http-cors-protocol | «allows responses to declare they can be shared with other origins. It needs to be an opt-in mechanism to prevent leaking data from responses behind a firewall (intranets).» | 2026-12-10 | 확정 |
| A4 | 서버는 폼 제출처럼 보이는 요청을 받기 위해 CORS에 가입할 필요가 없다. CSRF 방어는 CORS와 별개로 서버가 해야 한다 | https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS | «the server doesn't have to opt-in (by responding to a preflight request) to receive any request that looks like a form submission, since the threat of CSRF is no worse than that of form submission» | 2026-12-10 | 확정 |

A2와 A3을 합친 결론: CORS는 응답을 스크립트에 읽게 해 주는 허가다. 서버를 보호하지 않는다. 이 문장 자체를 그대로 쓴 출처는 없고, A2, A3, A4에서 내린 결론이다.

### B. CSP 정의와 fallback

| ID | 주장 | 1차 출처 | 원문 인용 | 확인일 | 판정 |
|---|---|---|---|---|---|
| B1 | CSP는 페이지가 가져오거나 실행할 수 있는 리소스를 제어하는 장치다 | https://www.w3.org/TR/CSP3/ (Abstract) | «control the resources which a particular page can fetch or execute» | 2026-12-10 | 확정 |
| B2 | default-src는 상속이 아니라 fallback이다. script-src가 명시되면 default-src는 스크립트 요청에 영향이 없다 | https://www.w3.org/TR/CSP3/ (§6.1) | «There is no inheritance. If a script-src directive is explicitly specified, for example, then the value of default-src has no influence on script requests.» | 2026-12-10 | 확정 |
| B3 | frame-src의 fallback 순서는 frame-src, child-src, default-src다 | https://www.w3.org/TR/CSP3/ (§6.8.3) | «"frame-src" Return << "frame-src", "child-src", "default-src" >>.» | 2026-12-10 | 확정 |
| B4 | script-src-elem과 style-src-elem은 각각 script-src, style-src를 거쳐 default-src로 fallback한다 | https://www.w3.org/TR/CSP3/ (§6.8.3) | «"script-src-elem" Return << "script-src-elem", "script-src", "default-src" >>.» … «"style-src-elem" Return << "style-src-elem", "style-src", "default-src" >>.» | 2026-12-10 | 확정 |
| B5 | fallback 목록은 fetch 지시어만 담는다. 목록에 없는 이름은 빈 목록을 받는다. form-action, base-uri는 목록에 없다 | https://www.w3.org/TR/CSP3/ (§6.8.3) | «"img-src" Return << "img-src", "default-src" >>. Return << >>.» | 2026-12-10 | 확정 |
| B6 | frame-ancestors는 default-src로 fallback하지 않는다. default-src 'none'이어도 누구나 임베드할 수 있다 | https://www.w3.org/TR/CSP3/ (§6.4.2) | «frame-ancestors will not fall back to the default-src directive's value if one is specified. That is, a policy that declares default-src 'none' will still allow the resource to be embedded by anyone.» | 2026-12-10 | 확정 |
| B7 | MDN 표는 form-action과 base-uri의 default-src fallback을 "No"로 적는다. 설정하지 않으면 무엇이든 허용한다 | https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/form-action , https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/base-uri | «No. Not setting this allows anything.» … «No. Not setting this allows any URL.» | 2026-12-10 | 확정 |
| B8 | default-src가 없는 정책은 유출을 막지 못한다. 정책의 유출 방어력은 가장 느슨한 지시어가 정한다 | https://www.w3.org/TR/CSP3/ (§8.6) | «a policy which lacks the default-src directive cannot mitigate exfiltration» … «A policy's exfiltration mitigation ability depends upon the least-restrictive directive allowlist» | 2026-12-10 | 확정 |
| B9 | 리디렉션 대상도 소스 목록과 대조된다. 이때 경로 부분은 무시한다 | https://www.w3.org/TR/CSP3/ (§7.6) | «the load would succeed, as the initial URL matches example.com, and the redirect target matches example.org/path if we ignore its path component» | 2026-12-10 | 확정 |

### C. script-src

| ID | 주장 | 1차 출처 | 원문 인용 | 확인일 | 판정 |
|---|---|---|---|---|---|
| C1 | nonce나 hash가 있으면 소스 목록은 모든 인라인을 허용하지 않는다. 'unsafe-inline'이 같이 있어도 마찬가지다 | https://www.w3.org/TR/CSP3/ (§6.7.3.2) | «Source lists that do not allow all inline behavior due to the presence of nonces and/or hashes, or absence of 'unsafe-inline'» | 2026-12-10 | 확정 |
| C2 | 지시어에 nonce나 hash가 있으면 브라우저는 'unsafe-inline'을 무시한다. 'unsafe-eval'은 이 경우에도 계속 동작한다 | https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP | «If a directive contains nonce or hash expressions, then the unsafe-inline keyword is ignored by browsers.» … «Unlike unsafe-inline, the unsafe-eval keyword does still work in a directive that contains nonce or hash expressions.» | 2026-12-10 | 확정 |
| C3 | eval(), Function(), 함수가 아닌 첫 인자를 받는 setTimeout과 setInterval은 'unsafe-eval' 대상이다. 막히면 EvalError를 던진다 | https://www.w3.org/TR/CSP3/ (§6.1.10, §4.4.1) | «The following JavaScript execution sinks are gated on the "unsafe-eval" and "trusted-types-eval" source expressions: eval() Function() setTimeout() with an initial argument which is not callable. setInterval() with an initial argument which is not callable.» … «throws an "EvalError" if not» | 2026-12-10 | 확정 |
| C4 | 'strict-dynamic'이 있으면 host-source, scheme-source, 'unsafe-inline', 'self'는 스크립트 로딩에서 무시된다. nonce와 hash는 유지되고, parser-inserted가 아닌 script 요소의 요청은 허용된다 | https://www.w3.org/TR/CSP3/ (§8.2) | «host-source and scheme-source expressions, as well as the "'unsafe-inline'" and "'self' keyword-sources will be ignored when loading script. hash-source and nonce-source expressions will be honored. Script requests which are triggered by non-"parser-inserted" script elements are allowed.» | 2026-12-10 | 확정 |
| C5 | 'wasm-unsafe-eval'은 WebAssembly 실행만 다룬다. 이 값이 없으면 WebAssembly가 막힌다 | https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src | «The 'wasm-unsafe-eval' source expression controls WebAssembly execution. If a page has a CSP header and 'wasm-unsafe-eval' isn't specified in the script-src directive, WebAssembly is blocked from loading and executing on the page.» | 2026-12-10 | 확정 |
| C6 | nonce는 인라인 script와 style 요소에만 적용된다. 이벤트 핸들러 같은 속성과 javascript: 탐색에는 적용되지 않는다 | https://www.w3.org/TR/CSP3/ (§6.7.3.3) | «Nonces only apply to inline script and inline style, not to attributes of either element or to javascript: navigations.» | 2026-12-10 | 확정 |

C6 보충(검증 단계): 이 인용은 CSP3 6.7.3.3절(인라인 검사) 안의 주석이다. 요청 검사(6.7.1.1절, 6.1.13.1절, 6.7.2.3절)에서는 request의 cryptographic nonce metadata가 정책의 nonce와 같으면 외부 script와 style 요청도 허용한다. 그래서 "nonce는 인라인에만 적용된다"를 단독 일반 명제로 쓰지 않고 "인라인 검사에서"를 붙인다 (V-26, V-29).

### D. style-src와 CSSOM

| ID | 주장 | 1차 출처 | 원문 인용 | 확인일 | 판정 |
|---|---|---|---|---|---|
| D1 | style 속성은 style-src-attr이 다루고, 이 지시어는 style-src, default-src로 fallback한다 | https://www.w3.org/TR/CSP3/ (§6.8.3) | «"style-src-attr" Return << "style-src-attr", "style-src", "default-src" >>.» | 2026-12-10 | 확정 |
| D2 | CSP3 본문은 CSSOM의 cssText setter와 insertRule을 'unsafe-eval' 대상이라고 적고, 바로 뒤에 "더 설명이 필요하다"는 이슈 표시를 단다 | https://www.w3.org/TR/CSP3/ (§6.1.13) | «The following CSS algorithms are gated on the unsafe-eval source expression» … «This would include, for example, all invocations of CSSOM's various cssText setters and insertRule methods» … «This needs to be better explained.» | 2026-12-10 | 출처 간 불일치 |
| D3 | MDN은 같은 메서드를 어느 브라우저도 막지 않는다고 적는다. D2와 반대다 | https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/style-src | «However no browser currently blocks these methods, so there is no need to apply unsafe-eval.» | 2026-12-10 | 출처 간 불일치 |
| D4 | MDN 같은 문서의 위반 예시는 style 속성 설정과 cssText 대입을 "막힌다"에 묶어 적는다. D3과도 어긋난다 | https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/style-src | «Inline style attributes are also blocked» … «As well as styles that are applied in JavaScript by setting the style attribute directly, or by setting» | 2026-12-10 | 출처 간 불일치 |

D4에서 인용이 끊긴 자리의 다음 토큰은 cssText 링크다. 실행 관측 O-16은 Chrome 158에서 cssText 대입이 막히지 않았음을 보였다.

### E. 삽입과 임베딩

| ID | 주장 | 1차 출처 | 원문 인용 | 확인일 | 판정 |
|---|---|---|---|---|---|
| E1 | frame-src는 문서가 불러올 iframe의 URL을 제한한다. frame-ancestors는 이 문서를 임베드할 수 있는 쪽을 제한한다 | https://www.w3.org/TR/CSP3/ (§6.1.5, §6.4.2) | «The frame-src directive restricts the URLs which may be loaded into child navigables.» … «The frame-ancestors directive restricts the URLs which can embed the resource using frame, iframe, object, or embed.» | 2026-12-10 | 확정 |
| E2 | iframe 요청의 목적지는 frame-src로 매핑된다 | https://www.w3.org/TR/CSP3/ (§6.8.1) | «"frame" "iframe" Return frame-src.» | 2026-12-10 | 확정 |
| E3 | frame-ancestors는 X-Frame-Options를 덮어쓴다. 'none'은 DENY, 'self'는 SAMEORIGIN에 가깝다 | https://www.w3.org/TR/CSP3/ (§6.4.2.2) | «The 'none' source expression is roughly equivalent to that header's DENY, and 'self' to that header's SAMEORIGIN.» … «the frame-ancestors directive overrides the X-Frame-Options header» | 2026-12-10 | 확정 |

### F. form-action

| ID | 주장 | 1차 출처 | 원문 인용 | 확인일 | 판정 |
|---|---|---|---|---|---|
| F1 | form-action은 "주어진 컨텍스트"에서 제출되는 폼의 목표 URL을 제한한다 | https://www.w3.org/TR/CSP3/ (§6.4.1) | «The form-action directive restricts the URLs which can be used as the target of a form submissions from a given context.» | 2026-12-10 | 확정 |
| F2 | 탐색 검사는 탐색 요청의 policy container가 가진 CSP 목록에서 정책을 고른다 | https://www.w3.org/TR/CSP3/ (§4.2.4) | «Let CSP list be navigation request's policy container's CSP list's policies.» | 2026-12-10 | 확정 |
| F3 | HTML의 탐색 알고리즘에서 탐색 요청의 policy container는 요청을 시작한 소스 문서의 policy container를 복제한 값이다. 수신 문서의 것이 아니다 | https://html.spec.whatwg.org/multipage/browsing-the-web.html#navigate | «sourceSnapshotParams's source policy container» … «a clone of sourceDocument's policy container» | 2026-12-10 | 확정 |
| F4 | F1부터 F3까지의 결론: form-action은 정책을 가진 문서가 시작하는 폼 제출에 적용된다. 결제 도메인 문서가 가맹점으로 보내는 복귀 POST는 가맹점의 form-action 대상이 아니다. 그 요청에는 결제 도메인 문서의 정책이 걸린다 | 위 F1, F2, F3의 조합 (명세 세 곳을 이은 해석) | 위 세 행의 인용 | 2026-12-10 | 확정 |
| F5 | CSP3의 form-action 절(6.4.1, 6.4.1.1)에는 redirect라는 낱말이 없다. 제출 뒤 리디렉션을 막는지는 이 절이 정하지 않는다 | https://www.w3.org/TR/CSP3/ (§6.4.1.1 검사 알고리즘 전문 읽기) | «If navigation type is "form-submission": If the result of executing § 6.7.2.5 Does request match source list? on request, this directive's value, and self-origin, is "Does Not Match", return "Blocked". Return "Allowed".» | 2026-12-10 | 확정 |
| F6 | 제출 뒤 리디렉션을 form-action이 막는지는 브라우저마다 다르다. MDN은 논쟁 중이고 구현이 일관되지 않다고 적는다. BCD는 Chrome 63 이하와 Safari 11.1 이하는 막고 Firefox는 막지 않는다고 적는다 | https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/form-action , https://github.com/mdn/browser-compat-data (http/headers/Content-Security-Policy.json 의 form-action.blocks_redirects) | «and browser implementations of this aspect are inconsistent (e.g., Firefox 57 doesn't block the redirects whereas Chrome 63 does).» … «"description": "Redirects are blocked after a form submission"» | 2026-12-10 | 확정 |

F4는 작업 지시의 전제와 갈린다. 아래 `## 작업 지시와 명세가 갈리는 지점`에 다시 적었다.

### G. Report-Only, meta, 위반 보고

| ID | 주장 | 1차 출처 | 원문 인용 | 확인일 | 판정 |
|---|---|---|---|---|---|
| G1 | Report-Only 헤더는 정책을 시행하지 않고 효과를 관찰하게 한다 | https://www.w3.org/TR/CSP3/ (§3.2) | «allows web developers to experiment with policies by monitoring (but not enforcing) their effects» | 2026-12-10 | 확정 |
| G2 | 정책이 여럿이면 각각 그 종류에 따라 시행하거나 보고한다. 시행 헤더와 Report-Only 헤더를 한 응답에 함께 보낼 수 있다 | https://www.w3.org/TR/CSP3/ (§8.1) , https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP | «when multiple policies are present, each must be enforced or reported, according to its type» … «header are present in the same response, both policies are honored.» | 2026-12-10 | 확정 |
| G3 | meta로 전달하는 정책은 Report-Only, report-uri, frame-ancestors, sandbox를 지원하지 않는다 | https://www.w3.org/TR/CSP3/ (§3.3) | «Note: The Content-Security-Policy-Report-Only header is not supported inside a meta element. Neither are the report-uri, frame-ancestors, and sandbox directives.» | 2026-12-10 | 확정 |
| G4 | MDN은 meta에서 지원하지 않는 지시어에 report-to도 올린다. CSP3 주석은 report-to를 나열하지 않는다 | https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/report-to | «This directive is not supported in the {{HTMLElement("meta")}} element.» | 2026-12-10 | 출처 간 불일치 |
| G5 | sandbox 지시어는 Report-Only 헤더나 meta로 오면 통째로 무시된다 | https://www.w3.org/TR/CSP3/ (§6.3.2) | «it will be ignored entirely when delivered in a Content-Security-Policy-Report-Only header, or within a meta element» | 2026-12-10 | 확정 |
| G6 | report-uri는 deprecated다. report-to가 있으면 report-uri는 무시된다 | https://www.w3.org/TR/CSP3/ (§6.5.1) | «The report-uri directive is deprecated. Please use the report-to directive instead. If the latter directive is present, this directive will be ignored.» | 2026-12-10 | 확정 |
| G7 | 구형 보고는 Content-Type이 application/csp-report인 POST다. 새 방식은 Reporting API가 application/reports+json으로 보낸다 | https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP , https://developer.mozilla.org/en-US/docs/Web/API/Reporting_API | «of application/csp-report. This approach is deprecated, but you should declare both until» … «of application/reports+json. They are serializations of the corresponding dictionary for each» | 2026-12-10 | 확정 |
| G8 | Reporting-Endpoints 헤더가 엔드포인트 이름과 URL을 잇는다. 보안 연결이 아닌 엔드포인트는 무시된다. Report-To를 대체한다 | https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Reporting-Endpoints | «non-secure endpoints are ignored» … «for declaring endpoints, and should be used in preference.» | 2026-12-10 | 확정 |
| G9 | 보고 전달은 보장되지 않는다. 사용자 에이전트가 이유 없이 보고를 버려도 된다 | https://www.w3.org/TR/reporting-1/ (§1) | «The delivery is not, however, guaranteed in any way, and reporting is not intended to be used as a reliable communications channel.» | 2026-12-10 | 확정 |
| G10 | 위반은 문서 안에서 securitypolicyviolation 이벤트로도 받을 수 있다 | https://www.w3.org/TR/CSP3/ (§5.5) | «fire an event named securitypolicyviolation that uses the SecurityPolicyViolationEvent interface at target» | 2026-12-10 | 확정 |
| G11 | 인라인 위반의 blocked 리소스는 "inline", 막힌 eval은 "eval"로 보고된다 | https://www.w3.org/TR/CSP3/ (§1.3) | «Violation reports generated from inline script or style will now report "inline" as the blocked resource. Likewise, blocked eval() execution will report "eval" as the blocked resource.» | 2026-12-10 | 확정 |
| G12 | 위반 샘플은 인라인 스크립트, 이벤트 핸들러, 스타일의 앞 40자다. 외부 파일 위반에는 샘플이 없다. 샘플은 'report-sample'이 있을 때 담긴다 | https://www.w3.org/TR/CSP3/ (§2.4, §1.3) | «A violation's sample will be populated with the first 40 characters of an inline script, event handler, or style that caused an violation. Violations which stem from an external file will not include a sample in the violation report.» … «Reports generated for inline violations will contain a sample attribute if the relevant directive contains the 'report-sample' expression.» | 2026-12-10 | 확정 |
| G13 | MDN 본문은 report-to가 아직 모든 브라우저에서 지원되지 않는다고 적는다 | https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy-Report-Only | «because report-to does not yet have full cross-browser support» | 2026-12-10 | 출처 간 불일치 |
| G14 | BCD는 report-to를 Chrome 70, Safari 16.4, Firefox 149부터로 적는다. G13의 본문 서술이 낡았다. 경로는 http.headers.Content-Security-Policy.report-to | https://github.com/mdn/browser-compat-data (http/headers/Content-Security-Policy.json) | «"version_added": "149"» | 2026-12-10 | 확정 |
| G15 | BCD 지원 시작 버전. Reporting-Endpoints는 Chrome 96, Firefox 130, Safari 16.4. SecurityPolicyViolationEvent는 Chrome 41, Firefox 63, Safari 10. report-sample은 Chrome 59, Firefox 63, Safari 15.4. strict-dynamic은 Chrome 52, Firefox 52, Safari 15.4. wasm-unsafe-eval은 Chrome 97, Firefox 102, Safari 16 | https://github.com/mdn/browser-compat-data (http/headers/Reporting-Endpoints.json, api/SecurityPolicyViolationEvent.json, http/headers/Content-Security-Policy.json) | «"version_added": "15.4"» | 2026-12-10 | 확정 |

### H. SameSite 쿠키

| ID | 주장 | 1차 출처 | 원문 인용 | 확인일 | 판정 |
|---|---|---|---|---|---|
| H1 | Lax 쿠키는 같은 사이트 요청과 교차 사이트 최상위 탐색에 실린다 | https://httpwg.org/http-extensions/draft-ietf-httpbis-rfc6265bis.html (§4.1.2.7) | «If the value is "Lax", the cookie will be sent with same-site requests, and with "cross-site" top-level navigations, as described in Section 5.6.7.1.» | 2026-12-10 | 확정 |
| H2 | Lax의 예외는 안전한 메서드를 쓰는 최상위 탐색에만 적용된다 | https://httpwg.org/http-extensions/draft-ietf-httpbis-rfc6265bis.html (§5.6.7.1) | «if and only if they are top-level navigations which use a "safe" (in the [HTTP] sense) HTTP method» | 2026-12-10 | 확정 |
| H3 | GET, HEAD, OPTIONS, TRACE가 안전한 메서드다. POST는 여기에 없다 | https://www.rfc-editor.org/rfc/rfc9110#name-safe-methods | «the GET, HEAD, OPTIONS, and TRACE methods are defined to be safe» | 2026-12-10 | 확정 |
| H4 | 리디렉션에서 메서드가 POST에서 GET으로 바뀌면 안전 여부는 현재 리디렉션 hop의 메서드로 정한다 | https://httpwg.org/http-extensions/draft-ietf-httpbis-rfc6265bis.html (§5.6.7.1) | «in these cases, a request's "safe"ness is determined based on the method of the current redirect hop» | 2026-12-10 | 확정 |
| H5 | 6265bis는 확인일에도 RFC가 아니라 Internet-Draft다. 편집자 사본은 "승인되면 6265를 대체"라고 적는다 | https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/ | «Active Internet-Draft» … «IESG state RFC Ed Queue» … «RFC Editor status blocked: Final Approval Pending» | 2026-12-10 | 확정 |
| H6 | 편집자 사본의 문서 표기 | https://httpwg.org/http-extensions/draft-ietf-httpbis-rfc6265bis.html | «Obsoletes: 6265 (if approved)» | 2026-12-10 | 확정 |
| H7 | SameSite 속성이 없으면 same-site-flag는 "Default"가 된다. 조회 단계는 "Lax"와 "Default"를 같게 다룬다 | https://httpwg.org/http-extensions/draft-ietf-httpbis-rfc6265bis.html (§5.6.7, §5.8.3) | «Let enforcement be "Default".» … «The same-site-flag is "Lax" or "Default".» | 2026-12-10 | 확정 |
| H8 | "Lax-allowing-unsafe"는 SameSite를 명시하지 않은 쿠키에만 적용할 수 있고, 만든 지 2분 이하로 제한하는 것이 합리적이다. 명세는 이 모드를 일시적 조치로 본다 | https://httpwg.org/http-extensions/draft-ietf-httpbis-rfc6265bis.html (§5.6.7.2, §8.8.6) | «user agents MAY apply "Lax-allowing-unsafe" enforcement only to cookies that did not explicitly specify a SameSite attribute» … «Deployment experience has shown a cookie age of 2 minutes or less to be a reasonable limit.» … «should be seen as a temporary, transitional measure to ease adoption of "Lax" enforcement by default» | 2026-12-10 | 확정 |
| H9 | 쿠키 요청이 같은 사이트인지는 현재 URL의 출처와 클라이언트의 site for cookies만 비교한다. 리디렉션 경로 전체를 훑지 않는다 | https://httpwg.org/http-extensions/draft-ietf-httpbis-rfc6265bis.html (§5.2) | «The request's current url's origin is same-site with the request's client's "site for cookies"» | 2026-12-10 | 확정 |
| H10 | 같은 사이트 판정은 스킴과 등록 가능 도메인으로 한다. 포트와 도메인 속성은 무시한다 | https://html.spec.whatwg.org/multipage/browsers.html#same-site | «Unlike the same origin and same origin-domain concepts, for schemelessly same site and same site, the port and domain components are ignored.» | 2026-12-10 | 확정 |
| H11 | Chromium 문서: "Lax + POST"는 SameSite를 명시하지 않은 쿠키가 만든 지 2분 이내일 때 교차 사이트 최상위 POST에 실리게 하는 조치다. 명시한 Lax 쿠키는 교차 사이트 POST에 실리지 않는다 | https://www.chromium.org/updates/same-site/ | «"Lax + POST" is an intervention for Lax-by-default cookies (cookies that don't specify a SameSite attribute) which allows these cookies to be sent on top-level cross-site POST requests if they are at most 2 minutes old.» … «"Normal" Lax cookies are not sent on cross-site POST requests (or any other cross-site requests with a non-idempotent HTTP method such as PUT).» | 2026-12-10 | 확정 |
| H12 | Chromium 테스트 안내: 최상위 교차 사이트 POST에 쿠키가 필요하면 SameSite=None; Secure가 있어야 한다. POST/Redirect/GET으로 그 요청에서 쿠키 필요를 없애는 방법이 있다. 2분 예외는 앞으로 없어질 예정이라고 적는다 | https://www.chromium.org/updates/same-site/test-debug/ | «if you are relying on top-level, cross-site POST requests with cookies then these will only be sent if they specify SameSite=None; Secure. Also consider the POST/Redirect/GET pattern as a way of removing the need for the cookie on that request.» … «This special exception for fresh cookies will be phased out in future Chrome releases.» | 2026-12-10 | 확정 |
| H13 | Chromium 테스트 안내는 POST 흐름을 2분보다 짧은 지연과 긴 지연으로 둘 다 시험하라고 권한다. 온라인 결제와 3-D Secure를 시험 대상으로 꼽는다 | https://www.chromium.org/updates/same-site/test-debug/ | «For any flows involving POST requests (such as some login flows), we recommend that you test with and without a long (> 2 minute) delay, due to the 2 minute threshold for Lax+POST behavior» … «Thoroughly test site functionality, with a focus on anything involving federated login flows, online payments, 3-D Secure verification» | 2026-12-10 | 확정 |
| H14 | MDN Set-Cookie는 기본 Lax를 "더 느슨한 버전"으로 설명한다. 설정 후 2분 이내의 POST에 쿠키가 실린다 | https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie | «as long as they were set no more than two minutes before the request was made» | 2026-12-10 | 확정 |
| H15 | 2026-12 시점의 Chrome이 2분 예외를 아직 유지하는지는 1차 출처로 확인하지 못했다. Chromium 두 문서의 갱신일은 2021-03-18이고, 예외를 없앤다는 공지는 찾지 못했다 | 찾아본 곳: Chromium same-site 문서 3종, 6265bis, MDN Set-Cookie, BCD Set-Cookie.json, WebSearch | 인용 없음 (Chromium 문서 표기: Last updated Mar 18, 2021) | 2026-12-10 | 대조 못 함 (검증 단계에서 소스 대조로 해소, V-46) |
| H16 | BCD: SameSite 기본 Lax(Lax_default)는 Chrome 80, Firefox 69(플래그), Safari 미지원. 스킴 구분(schemeful)은 Chrome 91, Firefox 79(플래그), Safari 미지원. None에 Secure 요구는 Chrome 80, Firefox 131, Safari 미지원. 경로는 http.headers.Set-Cookie.SameSite | https://github.com/mdn/browser-compat-data (http/headers/Set-Cookie.json) | «"version_added": "131"» | 2026-12-10 | 확정 |

### I. Fetch Metadata

| ID | 주장 | 1차 출처 | 원문 인용 | 확인일 | 판정 |
|---|---|---|---|---|---|
| I1 | Sec-Fetch-Site 값은 cross-site, same-origin, same-site, none이다 | https://www.w3.org/TR/fetch-metadata/ (§2.3) | «Valid Sec-Fetch-Site values include "cross-site", "same-origin", "same-site", and "none".» | 2026-12-10 | 확정 |
| I2 | 헤더 값은 요청의 url list 전체를 훑어 정한다. 목록에 교차 사이트 URL이 하나라도 있으면 cross-site다. 쿠키 쪽 H9와 판정 범위가 다르다 | https://www.w3.org/TR/fetch-metadata/ (§4.1) | «walks the request's entire url list, and will send cross-site if any URL in the list is cross-site to the request's current URL» | 2026-12-10 | 확정 |
| I3 | 링크, location 설정, 폼 제출은 "webby" 탐색이라 same-origin, same-site, cross-site 값을 받는다. 주소창과 북마크 같은 사용자 직접 탐색이 none을 받는다 | https://www.w3.org/TR/fetch-metadata/ (§4.3) | «links, the window.location setter, form submissions, etc.» … «The former will be delivered with a Sec-Fetch-Site header whose value is same-origin, same-site, or cross-site, as appropriate.» | 2026-12-10 | 확정 |
| I4 | 최상위 탐색의 Sec-Fetch-Dest는 document이고 iframe 탐색은 iframe이다 | https://www.w3.org/TR/fetch-metadata/ (§2.1) | «Top-level navigations' destinations are "document"» … «<iframe> navigations' destinations are "iframe"» | 2026-12-10 | 확정 |
| I5 | Sec-Fetch-User는 탐색 요청이고 값이 true일 때만 온다 | https://www.w3.org/TR/fetch-metadata/ (§2.4) | «The header is delivered only for navigation requests, and only when its value is true.» | 2026-12-10 | 확정 |
| I6 | 응답이 이 헤더 값에 달라지면 Vary 헤더를 넣어야 한다 | https://www.w3.org/TR/fetch-metadata/ (§5.1) | «If a given endpoint's response depends upon the values the client delivers in a Fetch metadata header, developers should be careful to include an appropriate Vary header» | 2026-12-10 | 확정 |
| I7 | "Resource Isolation Policy"는 명세 용어가 아니다. web.dev 가이드(2차 출처)의 서버 패턴이다. 교차 사이트 요청 중 단순한 최상위 GET 탐색만 열어 둔다 | https://web.dev/articles/fetch-metadata | «A Resource Isolation Policy prevents your resources from being requested by external websites.» … «To ensure that your site can still be linked from other sites, you have to allow simple (HTTP GET) top-level navigation.» | 2026-12-10 | 확정 |
| I8 | BCD: Sec-Fetch-Site는 Chrome 76, Firefox 90, Safari 16.4부터다. Sec-Fetch-User는 Safari 미지원이다 | https://github.com/mdn/browser-compat-data (http/headers/Sec-Fetch-Site.json, Sec-Fetch-User.json) | «"version_added": "90"» | 2026-12-10 | 확정 |

web.dev 문서의 갱신일은 2020-06-04다. I7은 명세가 아니라 가이드가 말하는 패턴이라는 뜻이고, 가맹점 서버가 이 패턴을 쓴다는 근거는 없다.

### J. 그 밖의 장치

| ID | 주장 | 1차 출처 | 원문 인용 | 확인일 | 판정 |
|---|---|---|---|---|---|
| J1 | HSTS는 서버가 보안 연결로 내려보내는 Strict-Transport-Security 응답 헤더로 선언하고, 브라우저가 그 호스트에 보안 연결로만 통신하게 한다 | https://www.rfc-editor.org/rfc/rfc6797 | «An HSTS Policy directs UAs to communicate with a Known HSTS Host only over secure transport» | 2026-12-10 | 확정 |
| J2 | Referrer Policy Editor's Draft(2026-03-20)는 기본 정책을 strict-origin-when-cross-origin으로 적는다 | https://w3c.github.io/webappsec-referrer-policy/ | «The default referrer policy is "strict-origin-when-cross-origin".» | 2026-12-10 | 출처 간 불일치 |
| J3 | /TR/ 판 Candidate Recommendation(2017-01-26)은 기본값을 no-referrer-when-downgrade로 적는다. J2와 반대다 | https://www.w3.org/TR/referrer-policy/ | «defaulting to "no-referrer-when-downgrade"» | 2026-12-10 | 출처 간 불일치 |
| J4 | Permissions Policy는 응답 헤더와 iframe의 allow 속성으로 전달한다 | https://www.w3.org/TR/permissions-policy/ (§6.1, §6.2) | «The Permissions-Policy HTTP header field can be used in the response (server to client) to communicate the permissions policy that should be enforced by the client.» … «iframe elements have an allow attribute, whose value must be a serialized permissions policy.» | 2026-12-10 | 확정 |
| J5 | payment 기능의 기본 allowlist는 self다. 결제창 SDK가 Payment Request API를 쓸 때만 관련된다. SDK 내부 구현은 이 노트의 범위 밖이다 | https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy/payment | «default allowlist for payment is self.» | 2026-12-10 | 확정 |
| J6 | COOP의 same-origin-allow-popups는 OAuth나 결제 같은 교차 출처 서비스를 열어야 하는 경우를 위해 있다 | https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Opener-Policy | «For example, when using a cross-origin service for OAuth or payments.» | 2026-12-10 | 확정 |
| J7 | 교차 출처 격리에는 COEP(require-corp 또는 credentialless)와 COOP same-origin이 둘 다 필요하다 | https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Embedder-Policy | «you will need to set the COEP header with a value of require-corp or credentialless, and the» … «header to same-origin» | 2026-12-10 | 확정 |
| J8 | SRI는 가져온 리소스가 예기치 않게 바뀌지 않았는지 검증하는 장치다 | https://www.w3.org/TR/sri-2/ (Abstract) | «a mechanism by which user agents may verify that a fetched resource has been delivered without unexpected manipulation» | 2026-12-10 | 확정 |
| J9 | 교차 출처 요청에 SRI를 쓰려면 서버가 CORS로 응답해야 한다 | https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Subresource_Integrity | «Cross-origin requests that use subresource integrity must use the» | 2026-12-10 | 확정 |

J9에서 이어지는 추정(내용이 바뀌는 외부 SDK 스크립트에는 SRI를 걸기 어렵다)은 출처가 없는 내 추정이다. 글에 쓰려면 `(확인 필요)`로 남긴다.

### K. CSP가 막는 것과 막지 않는 것, 결제창 흐름

| ID | 주장 | 1차 출처 | 원문 인용 | 확인일 | 판정 |
|---|---|---|---|---|---|
| K1 | CSP는 첫 방어선이 아니라 심층 방어다. 입력 검증과 출력 인코딩을 대체하지 않는다 | https://www.w3.org/TR/CSP3/ (§1) , https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP | «CSP is not intended as a first line of defense against content injection vulnerabilities. Instead, CSP is best used as defense-in-depth.» … «Setting a CSP is not an alternative to sanitizing input.» | 2026-12-10 | 확정 |
| K2 | "CSP는 서버 측 취약점을 막지 못한다"는 문장은 어느 출처에도 그대로 없다. K1이 가장 가까운 서술이다 | 찾아본 곳: CSP3 §1과 §8, MDN CSP 가이드 | 인용 없음 | 2026-12-10 | 대조 못 함 |
| K3 | CSP3 본문에 cookie라는 낱말이 한 번도 나오지 않는다. 쿠키 전달 규칙은 CSP의 일이 아니라는 부재 증거다 | https://www.w3.org/TR/CSP3/ (2026-12-08 판 전체 텍스트 검색, 0건) | 인용 없음 (검색 결과 0건) | 2026-12-10 | 확정 |
| K4 | 결제창이 iframe이면 frame-src가 적용되고, 없으면 child-src, default-src 순으로 내려간다. 리디렉션 hop도 소스 목록과 대조된다 | 위 B3, B9, E1, E2 | 위 행의 인용 | 2026-12-10 | 확정 |
| K5 | 결제창으로 가는 최상위 폼 제출은 form-action 대상이다 | 위 F1, F2, F3 | 위 행의 인용 | 2026-12-10 | 확정 |
| K6 | 현재 CSP3 본문에는 navigate-to 지시어가 없다 (전체 텍스트 검색 0건). MDN CSP 참조 본문과 CSP 가이드에도 navigate-to 언급이 없고, MDN의 navigate-to 개별 페이지 경로는 404였다 | https://www.w3.org/TR/CSP3/ (전체 텍스트 검색) | 인용 없음 (검색 결과 0건) | 2026-12-10 | 확정 |
| K7 | popup(window.open)과 최상위 location 이동의 목표 URL을 CSP가 제한하지 않는다는 주장은 부재 증명이라 대조하지 못했다. 명세 본문과 MDN 어디에도 그런 지시어가 없다는 것까지만 안다. 일반 검색 결과가 "navigate-to는 2022년에 제거됐고 출시된 적 없다"로 읽혔으나 1차 출처로 확인하지 못했다 | 찾아본 곳: CSP3 전체, MDN CSP 지시어 목록, WebSearch(2차) | 인용 없음 | 2026-12-10 | 대조 못 함 |
| K8 | CSP sandbox 지시어를 쓰면 allow-popups 없이는 popup 표시가 조용히 실패한다. 정책이 sandbox를 쓸 때만 해당한다 | https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/sandbox | «If this keyword is not used, popup display will silently fail.» | 2026-12-10 | 확정 |

## 실행 관측 (로컬 재현, 1차 출처 아님)

이 절은 내가 직접 돌린 관측이다. 1차 출처 대조가 아니고, 판정 집계에 넣지 않았다. 브라우저 한 종류, 조건마다 한 번 실행했다. 반복 측정이 아니다.

- 환경: Google Chrome 158.0.8127.108, headless, macOS. 실행마다 새 프로필을 만들고 지웠다.
- 두 출처: 가맹점 역할은 `http://localhost:8001`, 결제 도메인 역할은 `http://127.0.0.1:8002`다. 호스트 이름이 달라 Chrome이 서로 cross-site로 다룬다.
- 쿠키 4개를 가맹점 역할 서버가 내려준다: `lax`(SameSite=Lax), `dflt`(SameSite 속성 없음), `none`(SameSite=None; Secure), `strict`(SameSite=Strict). localhost는 http에서도 Secure 쿠키를 받는 점이 이 환경의 특성이다.
- 결제 도메인 역할 서버가 자동 제출 폼으로 가맹점 역할 서버의 복귀 경로에 POST한다. 가맹점 역할 서버는 Cookie와 Sec-Fetch-* 헤더를 기록한다.
- 서버 코드는 저장소에 두지 않는다. 다시 만들려면 위 설명이면 된다.

### 쿠키와 Sec-Fetch 헤더

| ID | 흐름 | 복귀 요청에 실린 쿠키 | Sec-Fetch 헤더 |
|---|---|---|---|
| O-1 | 쿠키를 받은 직후, 결제 도메인 문서가 가맹점으로 POST 폼 제출 | `dflt`, `none` (`lax`, `strict`는 안 실림) | Site: cross-site, Mode: navigate, Dest: document, User: 없음 |
| O-2 | O-1과 같되 쿠키를 받고 130.09초 뒤에 제출 | `none`만 (`dflt`도 안 실림) | O-1과 같음 |
| O-3 | O-1과 같되 Chrome을 `--enable-features=SameSiteDefaultChecksMethodRigorously`로 실행 | `none`만 (쿠키를 받은 직후인데도 `dflt`가 안 실림) | O-1과 같음 |
| O-4 | 결제 도메인 쪽 POST를 303으로 되돌려 가맹점이 GET으로 받음 | `lax`, `dflt`, `none` (`strict`는 안 실림) | Site: cross-site |
| O-5 | 같은 흐름을 307로 되돌려 POST가 유지됨 | `dflt`, `none` | Site: cross-site |
| O-6 | 가맹점 문서에서 결제 도메인의 302를 거쳐 다시 가맹점으로 GET 탐색 | 4개 모두 (`strict` 포함) | Site: cross-site |

- O-1과 O-2의 차이만 시간이다. `dflt`는 2분 안에는 실리고 130초 뒤에는 실리지 않았다. 이 환경에서 Chrome 158이 "Lax + POST" 예외를 아직 쓴다는 관측이다 (H11, H12, H13과 맞는다). H15의 1차 출처 대조를 대신하지는 않는다.
- O-3은 Chromium 테스트 안내(H12)가 말하는, 예외를 끈 동작이다. 예외가 사라지면 빠른 시험에서도 `dflt`가 실리지 않는다.
- O-4: 303 이후 GET은 `lax`가 실렸다. H4와 맞는다.
- O-6: 요청의 url list에 결제 도메인이 섞였는데도 Sec-Fetch-Site는 cross-site(I2)였고, `strict` 쿠키는 실렸다. 최종 URL과 시작 문서가 같은 사이트라서 쿠키 쪽은 같은 사이트로 본 것으로 읽힌다(H9). 같은 요청을 Fetch Metadata는 cross-site로, 쿠키 판단은 same-site로 다룬 셈이다. 한 번의 관측이다.

### CSP 지시어

| ID | 정책 | 관측 |
|---|---|---|
| O-7 | 결제 도메인 역할 문서에 `form-action 'none'`, 그 문서가 가맹점으로 POST | 가맹점에 요청이 도착하지 않았다. 송신 문서의 정책이 그 문서의 제출을 막았다 (F1, F4의 송신 쪽 절반) |
| O-8 | `default-src 'none'` 문서가 다른 출처로 폼 POST | 요청이 도착했다. default-src 'none'은 form-action을 덮지 않는다 (B5, B7) |
| O-9 | `default-src 'none'` 문서에 다른 출처 iframe | frame-src 위반이 보고됐고 요청은 가지 않았다 |
| O-10 | `default-src 'none'; child-src {결제 도메인}` 문서에 그 출처 iframe | iframe이 로드됐다 (B3: child-src로 내려간다). 요청의 Sec-Fetch-Dest는 iframe, Mode는 navigate, Site는 cross-site였다 (I4) |
| O-11 | `frame-src {결제 도메인}` 문서의 iframe이 결제 도메인의 302로 가맹점 경로를 가리킴 | 첫 hop은 결제 도메인에 도착했다. 두 번째 hop(가맹점 경로)은 frame-src 위반으로 막혔다 (B9) |
| O-12 | `form-action {결제 도메인}` 문서가 결제 도메인의 302로 가맹점 경로를 가리키는 폼 POST | 결제 도메인에는 도착했고 가맹점 경로에는 도착하지 않았다. form-action 위반 이벤트가 올라왔다. 이 위반 이벤트의 blockedURI는 리디렉션 목표가 아니라 첫 URL이었다. Chrome이 리디렉션을 막은 관측이다 (F6) |
| O-13 | `form-action 'none'` 문서가 다른 출처로 폼 POST | 요청이 도착하지 않았고 form-action 위반이 보고됐다 |
| O-14 | `script-src 'unsafe-inline' 'nonce-X'` | nonce를 단 인라인 스크립트는 실행됐다. nonce 없는 인라인 스크립트는 script-src-elem 위반(blocked inline)으로 막혔다. 같은 페이지를 `script-src 'unsafe-inline'`만으로 바꾸면 둘 다 실행됐다 (C1, C2, G11) |
| O-15 | `script-src 'nonce-X' 'strict-dynamic' {가맹점 출처}` | nonce 스크립트가 만든 script 요소는 실행됐다. 같은 가맹점 출처를 가리키는 parser-inserted `<script src>`는 소스 목록에 출처가 있는데도 script-src-elem 위반으로 막혔다 (C4) |
| O-16 | `style-src 'self'` (unsafe-eval 없음) | `el.style.color`, `style.setProperty`, `style.cssText` 대입, `new CSSStyleSheet().insertRule`은 위반 없이 적용됐다. `setAttribute('style', ...)`은 style-src-attr 위반이고 값이 적용되지 않았다. `<style>` 요소에 textContent를 넣으면 style-src-elem 위반이고 시트가 생기지 않았다 (D2 대 D3, D4) |
| O-17 | `script-src`에 'unsafe-eval' 없음 | `eval()`과 `Function()`은 EvalError를 던졌다. 문자열을 넘긴 `setTimeout`은 호출 시점에는 던지지 않았고, 위반 이벤트가 eval 세 건 올라왔다 (C3, G11) |
| O-18 | Report-Only 헤더 (`default-src 'none'` 기반) | 위반이 disposition report로 보고됐고 페이지는 계속 동작했다. 보고용으로 쓴 sendBeacon 요청도 서버에 도착했다 (G1) |
| O-19 | `default-src 'none'; connect-src {가맹점}; script-src 'nonce-X'`인 문서가 `location.href`로 결제 도메인으로 이동 | 이동 요청이 도착했고 위반은 없었다 (K6, K7의 실행 쪽 보조) |
| O-20 | 같은 정책의 문서가 `window.open`으로 결제 도메인을 열기 | 요청이 도착했고 위반은 없었다. 팝업 차단은 껐다 (K6, K7의 실행 쪽 보조) |

O-8에서 default-src 'none'만으로는 폼 전송이 막히지 않았다는 점, O-12에서 form-action 위반의 blockedURI가 첫 URL로 나온 점은 글에 쓰기 전에 사용자가 동의할 만한 관측인지 판단해야 한다. 한 번의 실행이다.

## 판정 집계

근거 88행 (A ~ K). 확정 78행, 출처 간 불일치 7행, 대조 못 함 3행이다. 실행 관측 표는 집계에 넣지 않았다.

- 출처 간 불일치: D2, D3, D4, G4, G13, J2, J3
- 대조 못 함: H15, K2, K7 (검증 단계에서 H15는 Chromium 소스로 해소했다. 남은 것은 K2, K7. 아래 `## 검증 기록` 참조)

## 점검 대상 13개와 근거 ID

| 작업 지시 항목 | 근거 ID | 결과 한 줄 |
|---|---|---|
| 1. 같은 출처, SOP, CORS | A1 ~ A4 | 확정. CORS는 읽기 허가이고 서버 보호 장치가 아니다 |
| 2. CSP 정의와 fallback | B1 ~ B9 | 확정. form-action, frame-ancestors, base-uri는 default-src로 내려가지 않는다 |
| 3. script-src 키워드 관계 | C1 ~ C6 | 확정. nonce가 'unsafe-inline'을 무력화하고, 'unsafe-eval'은 남는다 |
| 4. style-src와 CSSOM | D1 ~ D4 | 출처 간 불일치. 명세 본문, MDN 본문, MDN 예시가 서로 다르다 |
| 5. frame-src, frame-ancestors, XFO | E1 ~ E3 | 확정 |
| 6. form-action 범위와 리디렉션 | F1 ~ F6 | 확정. 작업 지시의 전제와 갈린다 (아래 1번) |
| 7. Report-Only, meta | G1 ~ G5 | 확정. meta는 Report-Only를 못 쓴다 |
| 8. 위반 보고 | G6 ~ G15 | 확정 대부분. MDN 본문의 지원 서술이 BCD와 어긋난다 |
| 9. SameSite | H1 ~ H16 | 확정 대부분. 현재 Chrome의 2분 예외 유지 여부는 대조 못 함 |
| 10. Fetch Metadata | I1 ~ I8 | 확정. Resource Isolation Policy는 명세가 아닌 2차 출처 |
| 11. HSTS, Referrer, Permissions, COOP/COEP, SRI | J1 ~ J9 | 확정. Referrer 기본값은 /TR/ 판과 Editor's Draft가 다르다 |
| 12. CSP가 막지 못하는 것 | K1 ~ K3 | 확정과 대조 못 함이 섞임. 문장 그대로의 출처는 없다 |
| 13. 결제창이 iframe, popup, redirect일 때 지시어 | K4 ~ K8 | iframe과 폼 제출은 확정. popup과 최상위 이동은 대조 못 함 |

## 작업 지시와 명세가 갈리는 지점

1. form-action의 범위 (F1 ~ F4, O-7). 작업 지시는 `form-action`을 결제 승인 뒤 복귀 POST의 관문으로 적는다. 명세는 이 지시어를 "주어진 컨텍스트에서 제출되는 폼"에 건다. 탐색 요청에는 요청을 시작한 문서의 policy container가 붙는다. 결제 도메인이 가맹점으로 보내는 복귀 POST에는 결제 도메인 문서의 정책이 걸리고, 가맹점의 `form-action`은 걸리지 않는다. 가맹점의 `form-action`이 막는 것은 가맹점 문서가 시작하는 폼 제출(예: 결제창으로 보내는 제출)과, 브라우저에 따라 그 제출 뒤의 리디렉션이다. 수신 쪽 정책이 걸린 문서가 외부 문서의 POST를 받는 경우는 직접 실행하지 못했다. 정책은 응답과 함께 도착하므로 그 요청 시점에는 수신 문서에 정책이 없다는 설명만 있다.
2. CSSOM 변경이 막히는가 (D2 ~ D4, O-16). 작업 지시의 후보는 "CSSOM 변경은 막히지 않는다"였다. CSP3 본문은 cssText setter와 insertRule을 'unsafe-eval' 대상이라고 쓰고, MDN 본문은 막는 브라우저가 없다고 쓴다. MDN 예시는 cssText 대입을 막히는 예로 든다. 실행 관측은 Chrome 158에서 cssText 대입과 insertRule이 막히지 않았음을 보였다. "막히지 않는다"는 구현 관측이고, 명세 본문과는 다르다.
3. report-to 지원 (G13, G14). MDN 본문 서술은 낡았고 BCD가 맞다. 글에 "아직 모든 브라우저가 지원하지 않는다"고 쓰면 틀린다.
4. report-to와 meta (G4). MDN은 report-to도 meta에서 지원하지 않는다고 적고, CSP3 주석은 나열하지 않는다. 작은 불일치다.
5. 쿠키와 Fetch Metadata의 "교차 사이트" 판정 범위 (H9, I2, O-6). 리디렉션을 거친 같은 요청이 Fetch Metadata에서는 cross-site이고 쿠키 판단에서는 같은 사이트로 다뤄질 수 있다. 작업 지시의 후보에는 이 차이가 없었다.
6. 작업 지시의 후보 "Chrome Lax+POST는 속성 없는 쿠키에만" (H8, H11)은 맞다. 다만 2026-12 시점의 현행 여부는 1차 출처로 확인하지 못했다 (H15).
7. Resource Isolation Policy (I7). 작업 지시가 Fetch Metadata 항목에 묶어 부른 이 정책은 명세가 아니라 web.dev 가이드의 패턴이다.

## 인사이트 후보

- CORS는 문이 아니라 읽기 허가서다. 서버는 폼 제출 같은 요청을 이미 받는다. CORS 응답 헤더는 "이 응답을 다른 출처 스크립트가 읽어도 된다"를 선언할 뿐이라, 서버를 지키는 장치로 읽으면 판단이 틀어진다. (근거: A2, A3, A4)
- 경계 장치는 "누가 어디서 선언하고 누가 시행하는가"로 가르면 한 장의 지도가 된다. 서버 응답 헤더, HTML 속성, 쿠키 속성, 브라우저가 붙이는 요청 헤더가 있다. 선언한 쪽은 자기 쪽 동작만 바꾼다. (근거: A, B, G, H, I, J 표 전체)
- 판단이 갈리는 곳: `default-src 'none'`은 안전한 출발점이지만 전부를 막지 않는다. fetch 지시어만 덮고 form-action, frame-ancestors, base-uri는 따로 적어야 한다. 출발점으로는 맞고(유출 방어는 default-src가 있어야 성립), 강도는 가장 느슨한 지시어가 정한다. (근거: B5, B6, B7, B8, O-8)
- 조용히 깨지는 조합: nonce를 추가하면 같은 지시어의 'unsafe-inline'이 무시된다. 'unsafe-eval'은 남는다. 'strict-dynamic'은 호스트 허용 목록을 무력화한다. 외부 SDK 스크립트가 기존에는 호스트 허용으로 로드됐다면, 이 조합에서 로드 방식이 바뀐다. (근거: C1, C2, C4, O-14, O-15)
- 인라인 이벤트 핸들러와 style 속성은 nonce로 못 연다. 외부 SDK가 이런 속성을 쓰면 nonce만으로 해결되지 않는다. (근거: C6, O-16)
- Report-Only의 한계. 위반 0건은 결제 흐름이 성공한다는 증거가 아니다. SameSite와 서버 쪽 판정은 CSP 보고에 나타나지 않는다. meta로는 Report-Only를 못 쓰고, 보고 전달은 보장되지 않는다. (근거: G1, G3, G9, K3)
- 같은 증상(복귀 실패), 서로 다른 세 층. (1) 송신 문서의 CSP form-action이 제출을 막는다. (2) 브라우저가 쿠키를 싣지 않는다(SameSite). (3) 가맹점 서버가 Fetch Metadata 기반 정책으로 교차 사이트 POST를 거절한다. 구분하는 질문은 셋이다. 콘솔이나 보고에 CSP 위반이 있는가. 복귀 요청에 Cookie 헤더가 실렸는가. Sec-Fetch-Site는 무엇인가. (근거: F4, H2, I2, I7, O-1, O-7)
- form-action은 받는 쪽을 지키지 않는다. 가맹점이 복귀 POST를 막으려고 form-action을 쓰면 효과가 없다. 반대로 결제창으로 보내는 제출과 그 뒤 리디렉션은 가맹점의 form-action이 통제한다. (근거: F1, F2, F3, F4, F6, O-7, O-12)
- 속성을 명시하지 않은 쿠키와 `SameSite=Lax`를 명시한 쿠키는 교차 사이트 POST에서 다르게 움직인다. 앞쪽은 2분 안이면 실리고 뒤쪽은 안 실린다. 빠른 시험은 통과하고 사용자가 느리게 인증하면 실패하는 구멍이 생긴다. Safari는 기본 Lax를 적용하지 않는다. (근거: H7, H8, H11, H13, H16, O-1, O-2, O-3)
- 해결 선택지 두 갈래. `SameSite=None; Secure`로 바꾸면 복귀 요청에 쿠키가 실리지만 교차 사이트 요청 전반에 쿠키가 실려 CSRF 방어 여지가 줄어든다. 복귀 요청에 쿠키 의존을 없애는 방법(POST/Redirect/GET, 결제 시작 때 발급한 상태 토큰으로 매칭)은 쿠키 노출은 늘리지 않지만 서버 흐름을 고쳐야 한다. 두 갈래의 얻는 것과 잃는 것은 이 글에서 작성자가 고른 쪽에 따라 쓴다. (근거: H12, H13, I7)
- 리디렉션 hop은 정책 경계를 넘는다. frame-src는 hop마다 검사하고(Chrome에서 확인), form-action은 제출 뒤 리디렉션을 브라우저마다 다르게 다룬다. (근거: B9, F5, F6, O-11, O-12)
- 같은 요청을 두 장치가 다르게 판정한다. Fetch Metadata는 리디렉션 경로 전체를 보고, 쿠키는 현재 URL만 본다. "교차 사이트"는 장치마다 정의가 다르다. (근거: H9, I2, O-6)
- SRI는 CORS가 필요하고 내용이 고정된 자원에만 맞는다. 업데이트가 잦은 외부 SDK 스크립트에는 맞지 않을 것이라는 추정은 출처가 없다. (근거: J8, J9 (추정 부분은 확인 필요))
- 작업 지시의 관측 (1)은 PC에서 한 번 본 결과다. 일반화하지 않는다. PC와 모바일의 차이는 결제창이 팝업이나 iframe으로 열리는지, 전체 화면 리디렉션인지에서 나왔을 수 있다는 가설뿐이고, 확인하지 않았다. (근거: 아래 `## 작성자 관측 서술`)

독자는 CSP를 처음 보는 웹 개발자다. 사용법과 옵션 목록으로 흐르지 않도록, 위 후보 중 글의 뼈대는 "경계 장치가 갈리는 기준", "default-src 'none'은 전부가 아니다", "같은 증상 다른 층" 셋이다.

## 소주제 이름 후보

- 동일 출처 정책 위의 지도 : 위 지도 인사이트 둘(CORS는 읽기 허가, 선언 위치로 가르는 지도)과 CORS가 서버를 지키지 않는다는 판단 (A, J)
  - 배울 점: 경계 장치는 누가 어디서 선언하고 누가 시행하는지로 갈린다. 선언한 쪽은 자기 쪽 동작만 바꾼다. CORS는 열쇠가 아니라 읽기 허가다.
  - 절 끝 요약 문장: "여기까지 제가 하려던 이야기는 장치마다 선언하는 자리와 시행하는 자리가 다르다는 것입니다."
  - 다음 절로 넘기는 질문: 그 가운데 페이지가 불러오는 것을 직접 고르는 CSP는 어떻게 읽습니까.
- CSP 지시어와 Report-Only : default-src 'none'의 범위, nonce와 'unsafe-inline'의 충돌, Report-Only와 위반 보고의 한계 (B, C, D, E, G)
  - 배울 점: `default-src 'none'`은 fetch 지시어만 덮는다. form-action, frame-ancestors, base-uri는 따로 적는다. Report-Only로 먼저 관찰하고 시행으로 옮기되, 위반 0건이 성공은 아니다.
  - 절 끝 요약 문장: "여기까지 제가 하려던 이야기는 CSP를 켜는 일보다 어느 지시어가 어디까지 덮는지 아는 일이 먼저라는 것입니다."
  - 다음 절로 넘기는 질문: 위반이 하나도 없는데 결제가 실패하면 무엇을 봐야 합니까.
- CSP 위반이 아닌 SameSite 현상 : 같은 증상 다른 층, form-action이 받는 쪽을 지키지 않는다는 점, 속성 없는 쿠키와 명시한 Lax의 차이, 가맹점 서버의 Fetch Metadata 정책 (F, H, I, 작성자 관측 서술)
  - 배울 점: 복귀 실패라는 같은 증상이 CSP, SameSite, 서버 정책 세 층에서 나올 수 있다. 구분은 위반 보고 유무, Cookie 헤더 유무, Sec-Fetch-Site 값 세 질문으로 한다.
  - 절 끝 요약 문장: "여기까지 제가 하려던 이야기는 증상이 같아도 원인의 층은 다를 수 있고, 층은 위반 보고, Cookie 헤더, Sec-Fetch-Site 값으로 가를 수 있다는 것입니다."

3개로 잡았다. 이름이 셋을 넘으면 글 한 편에 담을 주제가 아니라는 신호라서 넷으로 나누지 않았다. 둘째 이름 안에서 "CSP 지시어와 fallback"과 "Report-Only와 위반 보고"를 나눌 수 있지만, 그러면 글의 분량이 사용법 나열 쪽으로 기운다. 분량이 걱정되면 1편(지도와 CSP)과 2편(결제창 사례와 SameSite)으로 나누는 쪽이 낫다. 이 결정은 사용자가 한다. 묶이지 않은 후보: SRI의 CORS 요구 (J9, 확인 필요)와 Permissions Policy, COOP/COEP는 지도 절의 한 줄 이상으로 늘리지 않는 편이 낫다.

## 그림 후보

그림을 넣을지는 사용자가 정한다. 후보만 적는다.

| 소주제 | 그림 한 장으로 되는가 | 위치 | 보여줄 관계 |
|---|---|---|---|
| 동일 출처 정책 위의 지도 | 된다. 세로 표나 인라인 SVG 한 장 | 지도 절 도입부 | 장치 이름, 선언하는 자리(서버 헤더, HTML 속성, 쿠키 속성, 브라우저가 붙이는 헤더), 느슨하게 하는지 조이는지. 가로 스크롤 스윔레인과 좁은 카드 그리드는 쓰지 않는다 |
| CSP 지시어와 Report-Only | 둘로 나눈다. (1) fallback 사슬 정적 SVG, (2) Report-Only에서 시행으로 가는 흐름 | (1) 지시어 절 앞쪽, (2) Report-Only 절 | (1) frame-src에서 child-src를 거쳐 default-src로 내려가는 화살표와, 내려가지 않는 form-action, frame-ancestors, base-uri. (2) 정책 배포, 위반 보고 수집, 시행 전환 순서 |
| CSP 위반이 아닌 SameSite 현상 | 된다. 시퀀스 한 장 | 사례 절 | 복귀 POST가 세 관문(송신 문서의 form-action, 브라우저의 쿠키 판단, 서버의 Fetch Metadata 정책)을 지나는 순서. 일반 이름만 쓴다(가맹점 페이지, 결제 도메인, 외부 결제창 SDK) |

보완 후보: 지시어 하나를 골라 fallback이 어디서 멈추는지 보여 주는 작은 시뮬레이터는 정적 그림이 부족할 때만 쓴다. 이 노트의 다른 표와 그림은 하네스의 그림 임베드 계약(`references/figure-embed.md`)을 따른다.

## 작성자 관측 서술

작업 지시에 담긴 실측 서술이다 (작성자 관측, 익명화). 재현 로그는 노트에 없다. 이 노트는 브라우저 규칙과만 대조했고, 작성자 관측 자체는 검증하지 않았다.

1. 관측 (1). PC에서 `default-src 'none'`을 바탕으로 한 엄격한 정책을 시행(enforce)하자 외부 결제창 SDK 흐름이 위반 없이 끝났다.
   - 대조한 브라우저 규칙: 시행 중이므로 SDK가 쓰는 fetch 지시어(script-src, style-src, frame-src 등)와 navigation 지시어(form-action)가 모두 허용 목록에 있었을 것이다. 정책이 `default-src 'none'`만 있고 form-action을 적지 않았다면 form-action은 열려 있었을 것이다 (B5, B7, O-8).
   - 한계: 한 번의 PC 관측이다. "위반 없음"을 어디서 봤는지(콘솔, 보고, Report-Only 여부)가 지시에 없다. 정책 전문과 허용 목록은 지시에 없다. 이 관측에서 "엄격한 정책이 SDK와 공존한다"는 일반 결론을 내지 않는다.
2. 관측 (2). 모바일에서 인증 뒤 결제 도메인이 가맹점 복귀 주소로 POST하는 요청이 `Sec-Fetch-Site: cross-site`로 도착했고, `SameSite=Lax` 세션 쿠키가 실리지 않았다. CSP 위반이 아니라 SameSite 현상이다.
   - 대조한 브라우저 규칙: 폼 제출은 webby 탐색이라 cross-site 값을 받는다 (I3, O-1). Lax는 교차 사이트 최상위 탐색 중 안전한 메서드에만 쿠키를 싣는다. POST는 안전하지 않다 (H2, H3). 명시한 Lax 쿠키는 이 POST에 실리지 않는다 (H11, O-1). 그 요청은 가맹점의 CSP 위반이 아니다 (F4, K3).
   - 관측만으로 판별되지 않는 것: 그 세션 쿠키가 `SameSite=Lax`를 명시한 쿠키였는지, 속성이 없는 쿠키였는지. 속성이 없었다면 Chrome에서는 2분 안에 도착하는 복귀 POST에 쿠키가 실릴 수 있다 (H8, H11, O-1, O-2). 복귀가 빠른 시험과 느린 사용자에서 다르게 나올 수 있다.
   - 관측되지 않은 것: PC와 모바일의 차이의 원인. 결제창이 열리는 방식(팝업, iframe, 전체 화면 리디렉션)이나 브라우저 엔진 차이일 수 있다는 가설만 있다. 이 노트는 원인을 정하지 않는다 (`(확인 필요)`).

## 대조하지 못한 것

- (해소됨, 검증 기록 V-46) 2026-12 시점의 Chrome이 "Lax + POST" 2분 예외를 유지하는지 (H15). 실행 관측 O-2는 유지됨을 보였고, 1차 출처 대조는 못 했다. 검증 단계에서 Chromium 소스(태그 158.0.8127.108과 main)로 대조했다. 소스의 기본값만 확인했고, 사용자 환경의 실행 설정은 소스로 알 수 없다.
- popup(window.open)과 최상위 이동의 목표 URL을 CSP가 제한하지 않는다는 주장 (K7). 부재 증명이다. 실행 관측 O-19와 O-20이 보조 근거다.
- "CSP는 서버 측 취약점을 막지 못한다"를 그대로 적은 출처 (K2).
- 수신 쪽 정책이 걸린 문서가 외부 문서의 POST를 받는 경우의 직접 실행. 송신 쪽 절반(O-7)만 관측했다.
- Safari, Firefox에서의 실행 관측. 로컬 재현은 Chrome 158 한 종류다. 브라우저별 차이는 BCD 기록으로만 안다 (H16, I8, F6).
- 쿠키 쪽 "같은 사이트" 판정이 실제 구현에서 리디렉션 경로를 보는지. 6265bis 본문(H9)은 현재 URL만 비교한다고 적고, Chrome 158의 O-6은 그와 맞았다. 다른 브라우저와 다른 버전은 확인하지 못했다.
- 외부 결제창 SDK의 내부 구현은 이 노트의 범위가 아니다. 메시지 출처 검사 같은 내부 관찰은 싣지 않았다.
- 작성자 관측 두 건의 원본 로그. 작업 지시에 따라 다른 저장소를 찾지 않았다.

## 미해결 질문

- writer가 `(확인 필요)`로 남길 것: 모바일에서 SameSite 쿠키가 안 실린 원인이 결제창의 열리는 방식 때문인지 엔진 차이 때문인지. 작성자 관측 (2)의 쿠키가 SameSite를 명시했는지.
- writer가 `(확인 필요)`로 남길 것: 외부 SDK 스크립트에 SRI를 걸기 어렵다는 추정 (J9 뒤의 추정).
- verifier가 검증할 것: H15(현행 Chrome의 2분 예외), K7(popup과 최상위 이동), D2 ~ D4(CSSOM 서술)와 O-16의 관계. D4 인용의 다음 토큰이 cssText 링크라는 점은 원문에서 이어 읽어야 한다.
  - H15: 해소 (V-46). Chromium 소스로 확인했다.
  - K7: 미해소. 부재 증명이라 1차 출처로 대조하지 못했다. 본문은 이 주장을 쓰지 않는다. 본문의 팝업과 전체 화면 이동 문장은 frame-src의 적용 범위(자식 탐색 대상만)를 말할 뿐이고, 근거는 V-30이다.
  - D2 ~ D4: 미해소(출처 간 불일치 그대로). D4 인용 뒤의 토큰은 원문에서 이어 읽었고 cssText 코드 표기였다. 해당 예시의 코드 블록에도 `style.cssText = ...` 대입이 막히는 예로 들어 있다(V-29). 본문은 D2 ~ D4의 cssText와 insertRule 서술을 쓰지 않고, O-16에서 `el.style.color` 대입, `setAttribute('style', ...)`, style 요소 텍스트 세 가지만 쓴다. `el.style.color` 대입이 막히지 않는다는 점은 MDN 같은 문서도 같게 적는다.
- 용어 확인: 이 노트는 "복귀 주소"로 적었다. 결제사 필드명(복귀 URL을 받는 파라미터 이름)이 글에 필요한지는 사용자가 정한다. 필드명은 싣지 않는다는 지시를 따랐다.
- 글 분량: 소주제 셋과 사례, 그림 후보를 한 편에 담으면 길어진다. 1편(지도와 CSP)과 2편(결제창 사례와 SameSite)으로 나눌지 사용자가 정한다.
- 글 목적: 이 노트는 "이해와 판단을 위한 입문과 인사이트"로 읽었다. 비평이 목적이면 다른 후보가 필요하다.
- 기존 글과의 관계: 이 저장소에 CSP, SameSite, CORS를 다룬 글은 없다. 가장 가까운 글은 보안 태그의 권한 누락 편과 결제 호출 체인을 다룬 timeout 편이다. 태그는 고유명사는 원 표기, 주제는 한국어(예: `CSP`, `보안`, `결제`, `아키텍처`)로 정한다.

## 검증 기록

검증일 2026-12-10. 대상은 `_drafts/browser-security-map-csp.md`다. 이 절은 초안의 `<!-- 검증: ... -->` 주석이 발행 때 지워져도 남도록 모든 결과(확정, 교정, 확인 불가)를 적는다. 초안 주석의 `V-n`은 아래 표의 ID다.

### 확인 방법 (공통)

- 근거 표(A~K)가 인용한 원문을 검증 단계에서 다시 내려받았다(HTTP GET). 텍스트로 바꾼 뒤, 근거 행 67개의 인용 조각 72개가 원문에 들어 있는지 공백을 무시한 문자열 포함으로 대조했다. 불일치는 0건이다. 이 대조는 인용이 원문에 있다는 뜻이다. 본문 문장이 인용의 범위를 넘는지는 아래 행마다 따로 읽었다.
- 문서 상태와 판 날짜를 원문 머리말에서 다시 읽어 `## 문서 상태`와 맞췄다. CSP3 8 December 2026, Fetch Metadata 21 September 2026, Reporting API 11 June 2025, Permissions Policy 26 October 2026, SRI 20 March 2026, HTML 9 December 2026, Fetch 8 December 2026. Chromium 문서 두 편의 갱신일은 2021-03-18, web.dev 문서는 2020-06-04다.
- 본문 각주의 CSP3 절 번호는 원문의 절 제목 목록으로 대조했다. HTML과 Fetch 앵커는 원문 HTML의 id 속성으로 대조했다.
- BCD는 mdn/browser-compat-data의 main 브랜치 JSON(http/headers/Set-Cookie.json, http/headers/Content-Security-Policy.json)을 읽었다.
- 실행 관측(O-*)은 재현하지 않았다. 본문이 관측을 쓴 문장만 `## 실행 관측` 표의 조건(Chrome 158.0.8127.108, 로컬 두 출처, 조건마다 한 번)과 대조했다. 관측 표 자체의 정확성은 이 검증의 대상이 아니다.

### 교정 요약

- 오류 교정 15건: 본문이 근거보다 강하거나 넓게 말한 문장(V-1, V-6, V-13, V-19, V-20, V-23, V-24, V-26, V-28, V-29, V-35, V-43, V-44, V-45, V-47). V-13은 지도 표의 Fetch Metadata 한 줄 정의를 명세 Abstract에 맞춘 것이다.
- 확정 33건: 나머지 항목. 이 중 `(확인 필요)` 표식이 있던 칸 둘(Referrer-Policy 선언 자리 V-15, SRI 선언 자리 V-18)은 1차 출처로 채워 표식을 지웠다. 노트의 H15는 Chromium 소스로 해소했다(V-46).
- `(확인 필요)` 표식 4건의 처리: V-15 확정, V-18 확정, V-26 교정(근거 행이 없던 nonce 일반 정의를 CSP3 알고리즘에 맞게 다시 씀), V-47 교정(근거 없는 문장을 지우고 RFC 6265bis 서술로 채움). 본문에 표식은 남지 않았다.
- 확인 불가 1건: V-49(지도 표의 분류 열, 근거 행이 없는 작성자 분류). 이 밖에 본문이 단정하지 않는 노트 항목 K2, K7, D2~D4가 미해소로 남는다(V-48).

### 항목별 기록

| ID | 본문 위치 | 서지/출처 | 확인 방법 | 본문 대비 정합성 | 결과 |
|---|---|---|---|---|---|
| V-1 | 도입 첫 문단 | 작성자 서술(작업 지시)과 `## 작성자 관측 서술` 1번, 2번. 외부 인용 없음 | 사용자 서술과 본문 수식어 대조 | "결제 흐름이 끝났다"는 서술의 "결제창 SDK 흐름이 위반 없이 끝났다"보다 넓어서 "결제창 흐름"으로 줄였다. "로그인 세션 쿠키"의 "로그인"은 서술에 없어서 "세션 쿠키"로 고쳤다. "새로 건 규칙"의 "새로"도 서술에 없어서 "그 규칙"으로 고쳤다. "그 판단은 위반 보고에 나타나지 않는다"는 V-35의 부재 증거(CSP3에 cookie 0건, RFC 6265bis에 CSP 0건)가 받친다 | 교정 |
| V-2 | 도입 둘째 문단 | W3C, "Content Security Policy Level 3", W3C Working Draft, 8 December 2026, Abstract. https://www.w3.org/TR/CSP3/ | 원문 내려받아 B1 조각 대조 | "페이지가 가져오거나 실행할 수 있는 리소스를 제어한다"가 Abstract "control the resources which a particular page can fetch or execute"와 같다 | 확정 |
| V-3 | 용어 문단 | D. Eastlake 3rd, A. Panitz, "Reserved Top Level DNS Names", RFC 2606 (BCP 32), IETF, June 1999, 2절. https://www.rfc-editor.org/rfc/rfc2606 . S. Cheshire, M. Krochmal, "Special-Use Domain Names", RFC 6761, IETF, February 2013, 6.5절(example.) | RFC 2606 본문에서 `.example`이 예약된 최상위 이름 넷(.test .example .invalid .localhost) 중 하나이고 문서와 예제용이라는 문장을 확인. RFC 6761의 6.5절이 `example.`을 특수 용도 이름으로 등록하는 것도 확인 | "`.example` 도메인은 모두 실제 도메인이 아니다"는 문서와 예제용으로 예약된 이름이라는 뜻과 맞다. 본문은 이 사실에 각주를 달지 않았다 | 확정 |
| V-4 | 용어 문단 다음 문단 | 해당 없음(본문 서술 대 노트 대조) | 본문 "조건마다 한 번 실행한 관측", "Chrome 158", "로컬 두 출처"를 `## 실행 관측`의 환경 서술(Chrome 158.0.8127.108, localhost와 127.0.0.1, 조건마다 한 번)과 대조. 각주 날짜를 위 공통 확인으로 대조 | 일치. "모두 2026-12-10에 확인"은 이 검증이 같은 날 원문을 다시 읽은 것으로 뒷받침된다. 단 "1차 출처"에는 web.dev 가이드(2차)와 Chromium 문서도 들어 있다. 서버 판정 문단이 web.dev가 가이드라고 따로 밝힌다 | 확정 |
| V-5 | 지도 절 첫 문단과 인용 블록 | MDN contributors, "Same-origin policy", MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Same-origin_policy | A2 조각 대조. 블록 인용 "Cross-origin writes are typically allowed. Examples are links, redirects, and form submissions."이 원문과 글자 단위로 같다 | "읽기를 대체로 막고 쓰기를 대체로 허용"이 "typically disallowed"와 "typically allowed"와 같다 | 확정 |
| V-6 | 지도 절 둘째 문단 | 출처 없음(작성자 판단) | 원문 근거가 없는 일반 명제("결제 흐름은 대부분 쓰기")로 판단 | 어느 출처도 결제 흐름 일반을 서술하지 않는다. 이 글이 따라가는 흐름(폼 제출과 리디렉션)으로 한정했다 | 교정 |
| V-7 | 출처와 사이트 문단 | WHATWG, HTML Standard, Living Standard(2026-12-09 판), 7.1.1 Origins의 same origin 정의와 7.1.1.1 Sites. https://html.spec.whatwg.org/multipage/browsers.html#origin , #same-site | A1, H10 조각 대조. Sites 절에서 "A site is an opaque origin or a scheme-and-host", 호스트의 registrable domain으로 사이트를 구하는 절차, "the port and domain components are ignored"를 읽음 | "출처는 스킴, 포트, 호스트가 모두 같아야 같다"와 "사이트는 스킴과 등록 가능한 도메인으로 가르며 포트를 보지 않는다"가 정의와 같다. `merchant.example`과 `pay.example`이 다른 사이트인 것은 등록 가능한 도메인이 달라서 성립한다 | 확정 |
| V-8 | 지도 표 동일 출처 정책 행 | V-5와 같다 | V-5 | 같다 | 확정 |
| V-9 | 지도 표 CORS 행 | WHATWG, Fetch Standard, Living Standard(2026-12-08 판), 3.3 CORS protocol(앵커 http-cors-protocol). https://fetch.spec.whatwg.org/#http-cors-protocol | A3 조각 대조. 같은 절에서 Access-Control-Allow-Origin 응답 헤더 정의를 확인 | "서버 응답에서 선언"과 "응답을 다른 출처가 공유할 수 있다고 선언"이 절의 서술과 같다. 각주의 절 제목은 "HTTP CORS protocol"이 아니라 "CORS protocol"이라서 각주를 고쳤다 | 확정 |
| V-10 | 지도 표 CSP 행 | CSP3(V-2와 같음) 3.1절 헤더, 3.3절 meta | 절 제목 확인, G3 조각 대조 | "응답 헤더, meta 요소"가 3.1절과 3.3절과 같다 | 확정 |
| V-11 | 지도 표 frame-ancestors 행 | CSP3 6.4.2절 | E1 조각 대조. 같은 절에서 "MUST be ignored when contained in a policy declared via a meta element"도 읽음 | 한 줄 정의가 "restricts the URLs which can embed the resource"와 같다 | 확정 |
| V-12 | 지도 표 SameSite 행 | S. Bingler, M. West, J. Wilander (Eds.), "Cookies: HTTP State Management Mechanism", draft-ietf-httpbis-rfc6265bis, HTTP Working Group Internet-Draft, 편집자 사본 2026-11-23, 4.1.2.7절. https://httpwg.org/http-extensions/draft-ietf-httpbis-rfc6265bis.html | 4.1.2.7절을 읽음: "limits the scope of the cookie such that it will only be attached to requests if those requests are same-site" | "쿠키가 실리는 요청의 범위를 정한다"와 같다 | 확정 |
| V-13 | 지도 표 Fetch Metadata 행 | W3C, "Fetch Metadata Request Headers", W3C Working Draft, 21 September 2026, Abstract. https://www.w3.org/TR/fetch-metadata/ | Abstract를 읽음: 서버가 요청이 만들어진 방식과 쓰일 맥락을 보고 요청을 처리할지 미리 판단하게 하는 헤더 | 원래 한 줄 정의 "요청의 출신을 서버에 알린다"는 Sec-Fetch-Site 하나만 덮는다. Abstract의 "the way it was made, and the context in which it will be used"에 맞춰 "요청이 만들어진 방식과 쓰일 맥락을 서버에 알린다"로 고쳤다. "브라우저가 붙이는 요청 헤더"는 헤더 이름의 Sec- 접두사 정의와 맞다 | 교정 |
| V-14 | 지도 표 HSTS 행 | J. Hodges, C. Jackson, A. Barth, "HTTP Strict Transport Security (HSTS)", RFC 6797, IETF, November 2012, DOI 10.17487/RFC6797. https://www.rfc-editor.org/rfc/rfc6797 | J1 조각 대조. 본문 서문에서 "Strict-Transport-Security HTTP response header field" 확인 | "서버 응답 헤더"와 "보안 연결로만 통신하게 한다"가 정의와 같다 | 확정 |
| V-15 | 지도 표 Referrer-Policy 행 | W3C, "Referrer Policy", Editor's Draft 2026-03-20, 4절(delivery). https://w3c.github.io/webappsec-referrer-policy/ . W3C Candidate Recommendation 26 January 2017, 4절. https://www.w3.org/TR/referrer-policy/ | 두 판의 4절을 읽음. 편집자 초안 4절은 전달 방법 다섯 가지(Referrer-Policy 헤더, name이 referrer인 meta 요소, a, area, img, iframe, link, script 요소의 referrerpolicy 속성, noreferrer 링크 관계, 상속)를 적는다. 2017판은 헤더, meta, referrerpolicy 속성(a, area, img, iframe, link)을 적는다 | 선언 자리를 "응답 헤더, meta 요소, referrerpolicy 속성"으로 채웠다. 두 판에 공통인 세 가지이고 본문이 말하는 것보다 좁다. 한 줄 정의 "Referer 정보의 범위를 정한다"는 두 판의 Abstract와 맞다. 분류 열의 "조인다"는 이 출처가 서술하지 않는 작성자 해석이다(V-49) | 확정 |
| V-16 | 지도 표 Permissions-Policy 행 | W3C, "Permissions Policy", W3C Working Draft, 26 October 2026, 4.4절, 4.5절, 6절. https://www.w3.org/TR/permissions-policy/ | J4 조각 대조. 4.3절에서 자식 문서의 inherited policy가 부모 문서의 permissions policy와 자식 navigable의 container policy에 기대고, 4.5절에서 container policy가 iframe의 allow 속성으로 정해짐을 읽음 | "응답 헤더, iframe의 allow 속성"과 "기능별 허용 출처를 정한다"가 서술과 같다. Abstract는 "selectively enable and disable"이라 분류 열의 "조인다"는 이 출처가 서술하지 않는 작성자 해석이다(V-49) | 확정 |
| V-17 | 지도 표 COOP, COEP 행 | MDN contributors, "Cross-Origin-Embedder-Policy (COEP)", MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Embedder-Policy | J7 조각 대조: COEP를 require-corp 또는 credentialless로, Cross-Origin-Opener-Policy를 same-origin으로 둬야 교차 출처 격리 기능을 쓴다 | "함께 써야 교차 출처 격리가 된다"와 같다 | 확정 |
| V-18 | 지도 표 SRI 행 | W3C, "Subresource Integrity", W3C Working Draft, 20 March 2026, 3.4절, 3.5절, Abstract. https://www.w3.org/TR/sri-2/ | J8 조각 대조. 3.4절에서 "a new integrity attribute is added to the list of content attributes for the link and script elements" 확인. 3.8절은 Integrity-Policy 응답 헤더를 따로 정의한다 | 선언 자리를 "script, link 요소의 integrity 속성"으로 채웠다. Integrity-Policy 헤더는 리소스의 integrity를 요구하는 정책 쪽이어서 한 줄 정의("바뀌지 않았는지 검증한다")의 선언 자리로 쓰지 않았다 | 확정 |
| V-19 | 지도 표 아래 첫 문단 | CSP3 7.8절(CSP Inheriting to avoid bypasses): 로컬 스킴 문서만 소스 문서의 정책 사본을 상속. W3C, "Permissions Policy" 4.3절과 4.5절 | 7.8절 본문과 4.3, 4.5절 본문을 읽음 | 원문 "선언한 쪽은 자기 쪽 동작만 바꾼다"와 "가맹점이 가맹점 문서에 선언한 규칙은 결제 도메인 문서의 동작을 바꾸지 않는다"는 같은 표의 Permissions-Policy(부모의 정책과 iframe allow 속성이 자식 문서의 기능에 영향)와 어긋난다. "대체로"로 낮추고, 두 번째 문장을 CSP로 한정했다. CSP는 https 문서(결제 도메인)에 상속되지 않는다. 예외 문장과 각주(permpol)를 추가했다. 두 문장이 작성자 해석이라는 본문 표시는 유지했다 | 교정 |
| V-20 | CORS 문단 | MDN, "Cross-Origin Resource Sharing (CORS)". https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS | A4 조각 대조. 같은 문서에서 부작용이 있는 메서드는 브라우저가 preflight를 하고 서버가 승인해야 실제 요청을 보낸다는 서술(Preflighted requests 절)을 읽음 | opt-in과 "폼 제출처럼 보이는 요청을 받으려고 가입할 필요가 없다"는 인용과 같다. 그러나 "CORS는 서버를 지키는 문이 아니다"는 preflight가 필요한 요청에서는 성립하지 않는다. "폼 제출처럼 보이는 요청에서"로 한정했고 절 끝 요약 문장도 같게 고쳤다 | 교정 |
| V-21 | CSP 절 첫 문단 | CSP3 2.2절(Policies: directive set), 3.1절, 3.3절. MDN, "Content Security Policy (CSP)" 가이드. https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP | 2.2절의 "directive set"과 지시어 정의, 3.1절, 3.3절 읽음. G1, G3 조각 대조 | "응답 헤더나 meta 요소로 전달"과 "정책 안의 규칙 하나하나를 지시어라고 부른다"가 같다. 각주에 2.2절, 3.1절을 추가했다 | 확정 |
| V-22 | default-src 소절 | CSP3 6.1절, 6.4.2절, 6.8.3절. MDN, "form-action", "base-uri" 지시어 문서. https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/form-action , .../base-uri | B2, B5, B6, B7 조각 대조. 6.8.3절의 fallback 목록 전체를 읽음: script-src-elem, script-src-attr, style-src-elem, style-src-attr, worker-src, connect-src, manifest-src, object-src, frame-src, media-src, font-src, img-src만 있고 나머지는 빈 목록 | "fallback 목록은 fetch 지시어만 담는다. form-action과 base-uri는 목록에 없다"가 목록과 같다. MDN 표의 "default-src fallback" 칸이 두 문서 모두 "No."다. frame-ancestors 인용이 6.4.2절 주석과 글자 단위로 같다. 실행 관측 O-8과 같다(관측만 쓴 문장에 "돌려 본 결과"가 붙어 있고 인용과 섞이지 않았다) | 확정 |
| V-23 | default-src 'none' 문단 | CSP3 8.6절(Exfiltration) | B8 조각 대조. 8.6절 본문에서 default-src 'none'을 더하면 "improve the page's robustness against this kind of attack"라고 적은 문장도 읽음 | "default-src가 없는 정책은 유출을 막지 못한다"는 "cannot mitigate exfiltration"과 같다. "정책의 방어력은 가장 느슨한 지시어가 정한다"는 원문이 "exfiltration mitigation ability"라고 한정한 문장이어서 "유출 방어력"으로 고쳤다 | 교정 |
| V-24 | SDK 소절 첫 문단 | 출처 없음(작성자 판단) | 근거 표 K4, K5와 노트의 범위 서술("외부 결제창 SDK의 내부 구현은 범위 밖")과 대조 | "정책이 깨질 수 있는 곳은 A, B, C, D입니다"는 SDK가 닿는 지시어 전체를 단정한다. 근거가 없고 connect-src 등 다른 지시어를 배제할 수 없어서 "이 글이 보는 지시어"로 한정했다 | 교정 |
| V-25 | script-src 문단 eval | CSP3 6.1.10절, 4.4.1절 | C3 조각 대조. 6.1.10절 본문에서 eval(), Function(), 호출할 수 없는 첫 인자를 받는 setTimeout, setInterval이 "unsafe-eval" 대상임을 읽음 | "eval()과 Function()은 'unsafe-eval' 없이는 막히고 EvalError를 던진다"가 같다. 본문은 setTimeout 문자열 호출을 말하지 않았다(O-17에서 호출 시점에 던지지 않아서) | 확정 |
| V-26 | script-src 문단 nonce 정의 | CSP3 6.7.3.3절(인라인 검사), 6.7.1.1절(Script directives pre-request check), 6.7.2.3절(Does nonce match source list?) | 세 절의 알고리즘을 읽음. 인라인 검사는 nonce-source 값과 요소의 nonce 속성값이 같고 요소가 nonceable이면 Matches다. 요청 검사는 request의 cryptographic nonce metadata가 정책의 nonce와 같으면 Allowed다 | `(확인 필요)` 성격의 "근거 행 없음" 문장이었다. 원문 "정책과 인라인 요소가 같은 값을 가질 때만 그 인라인을 허용"은 "때만"이 틀리고(해시와 'unsafe-inline'도 있다) "인라인"이 좁다(nonce가 붙은 외부 script 요청도 허용한다). "정책에 적은 값과 script 요소의 nonce 속성값이 같을 때 그 요소를 허용하는 표지"로 고쳤다 | 교정 |
| V-27 | nonce와 'unsafe-inline' 문단 | MDN, "Content Security Policy (CSP)" 가이드. CSP3 6.7.3.2절 | C1, C2 조각 대조. 6.7.3.2절 알고리즘을 읽음: nonce-source나 hash-source가 있으면 "Does Not Allow"를 돌려주고, 같은 절의 예시 `http://example.com 'unsafe-inline' 'nonce-abc'`가 모든 인라인을 허용하지 않는 목록으로 적혀 있다. O-14와 맞는지 대조 | 각주의 "CSP3 6.7.3.2절에도 있다"는 알고리즘과 예시로 성립한다. 실행 관측 서술이 O-14와 같다. 'unsafe-eval'은 이 규칙에 영향을 받지 않는다는 MDN 서술을 본문이 쓰지 않았다 | 확정 |
| V-28 | 'strict-dynamic' 문단 | CSP3 8.2절, 6.7.1.1절 | C4 조각 대조. 6.7.1.1절에서 'strict-dynamic'이 있으면 parser-inserted 요청은 nonce나 integrity 일치가 없을 때 Blocked임을 읽음 | "host-source와 'self'는 무시되고 nonce와 hash는 유지"가 같다. 실행 관측 O-15는 nonce 없는 parser-inserted `<script src>`에 대한 것인데, 본문이 "HTML에 직접 적힌 script 요소"로 넓게 썼다. "nonce 없이 HTML에 직접 적힌 `<script src>` 요소"로 고쳤다 | 교정 |
| V-29 | style-src 문단 | CSP3 6.8.3절, 6.7.3.3절, 6.1.13.1절. MDN, "style-src" 지시어 문서. https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/style-src | B4, D1, C6 조각 대조. 6.1.13.1절 pre-request 검사에서 nonce가 맞으면 Allowed임을 읽음. MDN 문서의 해당 구절을 읽음: 위반 예시가 setAttribute와 cssText 대입을 막힌다고 묶지만 "styles properties that are set directly on the element's style property will not be blocked"도 적는다 | "style 요소는 style-src-elem이, style 속성은 style-src-attr이 맡는다"와 fallback이 같다. nonce 문장은 6.7.3.3절의 주석("Nonces only apply to inline script and inline style")을 옮긴 것인데, 이 주석은 인라인 검사 안에 있고 요청 검사의 nonce(link 요소 등)는 따로 있다. "인라인 검사에서"를 붙였다. D2~D4의 cssText와 insertRule 서술은 본문에 쓰이지 않았다. 본문이 쓴 관측 O-16의 세 가지(`el.style.color`, `setAttribute('style', ...)`, style 요소 텍스트)는 MDN의 같은 문서와 어긋나지 않는다 | 교정 |
| V-30 | frame-src 문단 | CSP3 6.1.5절, 6.8.1절, 6.8.3절, 7.6절. WHATWG, HTML Standard, 7.3.1.2절(Top-level traversables), 7.3.1.3절(Child navigables), 7.3.2절(Browsing contexts)(2026-12-09 판). https://html.spec.whatwg.org/multipage/document-sequences.html | B3, B9, E1, E2 조각 대조. 7.6절 본문에서 리디렉션 결과 리소스는 소스 표현의 경로 부분을 무시한다고 읽음. HTML에서 "A top-level traversable is a traversable navigable with a null parent", child navigable은 부모가 null이 아닌 navigable, "Auxiliary browsing contexts are always top-level browsing contexts"를 확인 | 목적지 매핑, fallback 순서가 같다. "리디렉션 대상도 소스 목록과 대조되고 경로 부분은 무시"는 7.6절과 같다. "팝업이나 전체 화면 이동이라면 frame-src가 닿지 않는다"는 frame-src가 child navigable에만 걸리고 팝업과 최상위 탐색은 child navigable이 아니라는 두 정의로 성립한다. 이는 K7(popup과 최상위 이동을 CSP가 제한하는지)과 다른 주장이고, 본문은 K7을 쓰지 않았다. 실행 관측 O-11과 같다 | 확정 |
| V-31 | form-action 문단 | CSP3 6.4.1절, 4.2.4절. WHATWG, HTML Standard, browsing-the-web 절의 "Snapshotting source snapshot params"와 "Create navigation params by fetching"(2026-12-09 판). https://html.spec.whatwg.org/multipage/browsing-the-web.html#snapshotting-source-snapshot-params , #create-navigation-params-by-fetching | F1, F2, F3 조각 대조. 탐색 요청을 만드는 알고리즘에서 policy container가 sourceSnapshotParams의 source policy container이고, 이 값이 sourceDocument의 policy container 복제본임을 읽음. 각주가 가리키던 `#navigate` 알고리즘은 javascript: 분기만 같은 값을 쓰고 일반 탐색 요청은 하위 알고리즘이 만든다. 각주를 하위 알고리즘 둘로 고쳤다 | "탐색 요청의 정책은 요청을 시작한 소스 문서의 정책 묶음에서 온다"가 같다. "가맹점의 form-action이 통제하는 것은 가맹점 문서가 시작하는 제출"은 F1~F3을 이은 해석이며 본문이 "명세 세 곳을 이은 제 해석이고, 그대로 적은 문장은 없습니다"라고 밝힌다 | 확정 |
| V-32 | form-action 리디렉션 문단 | CSP3 6.4.1절, 6.4.1.1절. MDN, form-action 지시어 문서. mdn/browser-compat-data, http/headers/Content-Security-Policy.json의 form-action.blocks_redirects | F5, F6 조각 대조. 6.4.1절과 6.4.1.1절 본문을 읽고 redirect라는 낱말이 없음을 확인. MDN은 "browser implementations of this aspect are inconsistent (e.g., Firefox 57 doesn't block the redirects whereas Chrome 63 does)". BCD 값: Chrome ≤63, Safari ≤11.1은 막고 Firefox는 false(안 막음) | "브라우저마다 다르다"가 MDN과 BCD와 같다. 실행 관측 O-12와 같다. 본문 마지막 두 문장("받는 쪽을 지키지 않는다")은 F4의 해석이고 반대편 절반(정책이 걸린 문서가 외부 POST를 받는 경우)은 본문이 직접 돌려 보지 못했다고 밝힌다 | 확정 |
| V-33 | Report-Only 문단 | CSP3 3.2절, 8.1절. MDN CSP 가이드 | G1, G2, G3 조각 대조 | "시행하지 않고 관찰", "한 응답에 두 헤더", "meta로는 Report-Only 못 씀"이 같다. 실행 관측 O-18과 같다 | 확정 |
| V-34 | 사례 PC 쪽 문단 | 작성자 서술(작업 지시)과 `## 작성자 관측 서술` 1번 | 서술과 본문 대조 | 본문이 "제가 확인한 한 사례", "한 번의 PC 관측이라서 일반화하지 않는다", "정책 전문과 허용 목록도 싣지 않는다"로 서술의 한계를 그대로 옮겼다 | 확정 |
| V-35 | 위반 보고가 비어 있다는 문단 | CSP3 전체 텍스트(2026-12-08 판) 검색. RFC 6265bis 편집자 사본 전체 텍스트 검색. W3C, "Reporting API", W3C Working Draft, 11 June 2025, 1.1절(Guarantees). https://www.w3.org/TR/reporting-1/ | K3: CSP3에서 cookie(대소문자 무시)를 찾아 0건(원문 HTML 포함). 반대쪽도 RFC 6265bis에서 "content security policy", "content-security-policy", "CSP" 0건. G9 조각 대조 | 첫 문장 "위반 보고가 비어 있다는 것은 결제가 성공한다는 증거가 아니다"는 작성자 판단이다. "쿠키 결정은 이 명세의 대상이 아니라고 읽는다"는 부재 증거를 "읽는다"로 낮춰 쓴 표현이어서 K3보다 강하지 않다. "보고 전달도 보장되지 않는다"는 인용이 Reporting API 한정이라서 "Reporting API로 보내는 보고는"으로 한정했다. 인용은 1.1절에 있다 | 교정 |
| V-36 | 위반 보고 소절 첫 문단 | CSP3 5.5절. MDN contributors, "Reporting-Endpoints", MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Reporting-Endpoints | G10, G8 조각 대조. MDN 문서에서 CSP의 report-to 지시어가 Reporting-Endpoints의 엔드포인트 이름을 쓴다는 서술 확인 | 같다 | 확정 |
| V-37 | 위반 보고 소절 둘째 문단 | CSP3 1.3절(Changes from Level 2) | G11 조각 대조 | "인라인 위반은 inline, eval은 eval"이 같다. 이 서술은 Level 2에서 바뀐 점을 나열한 절의 문장이다. 본문 현재형과 어긋나지 않는다(O-14가 blocked inline을 보였다) | 확정 |
| V-38 | 사례 모바일 쪽 문단 | 작성자 서술(작업 지시)과 `## 작성자 관측 서술` 2번 | 서술과 본문 대조 | "SameSite=Lax 세션 쿠키가 실리지 않았다", "Sec-Fetch-Site: cross-site로 도착", "CSP 위반이 아니라 SameSite 쪽 현상"이 서술과 같다. "PC와 모바일 차이의 원인은 확인하지 못했다"도 서술의 한계와 같다. 쿠키가 SameSite를 명시했는지는 서술에 없고 본문도 단정하지 않는다(속성 없는 쿠키도 같이 다룬다) | 확정 |
| V-39 | Sec-Fetch-Site 문단 | W3C, "Fetch Metadata Request Headers", 2.3절, 4.3절. 서지는 V-13과 같다 | I1, I3 조각 대조. 4.3절에서 링크, location 설정, 폼 제출이 "webby" 탐색이고 same-origin, same-site, cross-site 중 하나를 받는다는 문장 확인 | 같다. "서로 다른 사이트 사이의 제출이어서 cross-site"는 V-7의 사이트 정의로 성립한다. 실행 관측 O-1과 같다 | 확정 |
| V-40 | Lax 쿠키 문단 | 6265bis(V-12와 같은 서지) 4.1.2.7절, 5.6.7.1절, 5.8.3절. datatracker 문서 상태 https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/ . R. Fielding, M. Nottingham, J. Reschke (Eds.), "HTTP Semantics", RFC 9110, STD 97, IETF, June 2022, 9.2.1절(Safe Methods), DOI 10.17487/RFC9110. https://www.rfc-editor.org/rfc/rfc9110#name-safe-methods | H1~H5 조각 대조. datatracker에서 "Active Internet-Draft", "IESG state RFC Ed Queue", "RFC Editor status blocked: Final Approval Pending", 최신 개정 2025-12-01, 마지막 갱신 2026-10-19를 읽음. 편집자 사본 머리말은 "Internet-Draft", "Obsoletes: 6265 (if approved)" | "확인일에도 Internet-Draft"가 같다. Lax 쿠키, 안전한 메서드, 현재 hop의 메서드가 인용과 같다. 실행 관측 O-4와 같다. 편집자 사본(2026-11-23)이 datatracker의 제출본(2025-12-01)보다 새로워서 본문 서술은 각주가 가리키는 편집자 사본 기준이다 | 확정 |
| V-41 | 관문 세로 그림(코드 블록) | F4, H2, I7, O-1, O-7의 조합 | 각 관문의 "막히면"과 "남는 흔적"을 근거 행과 대조: 송신 문서 form-action(F4, O-7, O-13에서 위반 보고), 쿠키 판단(H2, O-1), 서버 판정(I1, I3, O-1) | 세 관문의 순서(탐색 요청 CSP 검사, 쿠키 부착, 서버 처리)는 CSP3 4.2.4절과 RFC 6265bis 5.8.3절의 단계 순서와 어긋나지 않는다. 남는 흔적은 관측과 같다 | 확정 |
| V-42 | 서버 판정 문단 | web.dev, "Protect your resources from web attacks with Fetch Metadata", 갱신일 2020-06-04. https://web.dev/articles/fetch-metadata | I7 조각 대조. 같은 문서에서 정책이 "all resource requests coming from your own application as well as direct navigations (via an HTTP GET request)"를 허용하고 CORS 엔드포인트는 예외로 뺄 수 있다는 서술, 예제 코드 "Allow simple top-level navigations except <object> and <embed>", "Reject all other requests that are cross-site and not navigational" 확인 | "교차 사이트 요청 중 단순한 최상위 GET 탐색만 열어 두는 서버 패턴"이 기본 정책과 같다. 이름이 명세 용어가 아니라는 본문 서술도 맞다(2차 출처). "사례의 서버가 썼다는 말은 아니다"도 근거가 없다는 노트와 같다 | 확정 |
| V-43 | 쿠키 판단 문단 | 6265bis 5.6.7절, 5.8.3절, 5.6.7.2절, 8.8.6절. Chromium Projects, "SameSite Updates", 갱신일 2021-03-18. https://www.chromium.org/updates/same-site/ . mdn/browser-compat-data, http/headers/Set-Cookie.json의 SameSite.Lax_default | H7, H8, H11 조각 대조. BCD의 Lax_default: Chrome 80, Firefox 69(플래그 network.cookie.sameSite.laxByDefault), Safari는 false. Chromium 소스 cookie_constants.h 주석이 "lax-allowing-unsafe" 또는 "Lax+POST"를 같은 예외로 부른다 | "Chromium 문서는 같은 예외를 Lax + POST라고 부른다"가 소스 주석과 같다. 원문 "SameSite 속성이 없는 쿠키는 조회 단계에서 Lax와 같게 다뤄진다"는 6265bis 서술인데 Safari와 Firefox(기본값)는 이 기본을 구현하지 않는다고 BCD가 적는다. "명세에서"를 붙여 명세 서술로 한정했다 | 교정 |
| V-44 | 쿠키 4종 표와 앞 문장 | `## 실행 관측` O-1, O-2 | 표 칸과 O-1, O-2를 칸 단위로 대조 | 표 8칸(4종 곱하기 2시점)이 O-1, O-2와 같다. "쿠키마다 한 번씩 돌려 본 결과"는 관측 조건(시점마다 한 번, 쿠키 넷이 같은 요청에서 확인됨)과 달라서 "시점마다 한 번씩"으로 고쳤다. None 쿠키는 localhost가 http에서도 Secure 쿠키를 받는 환경에서 관측했다. 본문은 이 환경 특성을 적지 않았다. 표 칸의 일반 진술이 아니라 관측으로 쓰였으므로 정합 | 교정 |
| V-45 | 표 아래 문단과 복귀 안내 | Chromium Projects, "SameSite Updates: Test and Debug", 갱신일 2021-03-18. https://www.chromium.org/updates/same-site/test-debug/ . 6265bis 5.6.7.2절. Chromium 소스 net/cookies/cookie_base.cc의 IsRecentlyCreated, GetEffectiveSameSite | H13 조각 대조. 테스트 안내 "We recommend that you test with both a short (< 2 min) and long (> 2 min) delay between setting the cookie and making the POST request"를 읽음. RFC 5.6.7.2절은 "the amount of time elapsed since the cookie's creation-time". 소스는 `base::Time::Now() - creation_date_`가 임계값 이하인지 비교 | 2분은 인증에 걸린 시간이 아니라 쿠키를 받은 뒤 경과 시간이다. 원문 "느리게 인증하는 사용자는 실패합니다"는 기준 시점이 없고 Chrome 한정도 아니었다. "Chrome에서 ... 받은 지 2분 안에 복귀하는 빠른 시험은 통과하고, 2분이 지난 뒤 복귀하는 사용자에게는 실리지 않습니다"로 고쳤고, 시험 권고 문장과 마지막 점검 문장에도 "쿠키를 받고"를 넣었다 | 교정 |
| V-46 | 한계 문단(H15) | Chromium 소스 저장소(chromium.googlesource.com/chromium/src)의 태그 158.0.8127.108과 main 브랜치(커밋 df416af, 2026-12-10)의 net/cookies/cookie_base.cc, net/cookies/canonical_cookie.cc, net/cookies/cookie_constants.cc, net/cookies/cookie_constants.h, net/base/features.cc. https://chromium.googlesource.com/chromium/src/+/refs/tags/158.0.8127.108/net/cookies/cookie_base.cc | 태그와 main의 파일을 내려받아 읽음. cookie_base.cc의 GetEffectiveSameSite는 SameSite가 UNSPECIFIED이고 접근 의미가 LEGACY가 아니면 쿠키가 임계값 이하로 새로우면 LAX_MODE_ALLOW_UNSAFE, 아니면 LAX_MODE를 돌려준다. canonical_cookie.cc의 GetLaxAllowUnsafeThresholdAge는 kSameSiteDefaultChecksMethodRigorously가 켜지면 TimeDelta::Min()(예외 없음), 아니면 kShortLaxAllowUnsafeThreshold가 켜졌을 때 10초, 아니면 kLaxAllowUnsafeMaxAge. cookie_constants.cc는 kLaxAllowUnsafeMaxAge = base::Minutes(2). features.cc에서 kSameSiteDefaultChecksMethodRigorously와 kShortLaxAllowUnsafeThreshold는 둘 다 FEATURE_DISABLED_BY_DEFAULT(태그와 main 모두) | H15를 해소했다. 소스의 기본값은 2분 예외 적용이고 이를 끄는 기능이 꺼져 있다. 한계: 소스의 기본값이어서, 사용자 환경에서 실행 옵션이나 서버 쪽 설정으로 켜졌는지는 소스로 알 수 없다. 본문은 "소스의 기본값이고 실행 옵션으로 바뀝니다"로 한정해 적었다. 실행 옵션으로 바뀐다는 것은 O-3이 보였다. 본문 한계 문단과 마지막 문단에서 "지금 Chrome의 2분 예외 유지 여부"를 확인하지 못한 항목에서 뺐다. 이 항목의 본문 변경은 추가 문장과 각주(chromium-src)다 | 확정 |
| V-47 | 해결 선택지 소절 | Chromium Projects, "SameSite Updates: Test and Debug"(V-45와 같은 서지). 6265bis 4.1.2.7절, 5.6.7.1절 | H12 조각 대조. 5.6.7.1절에서 "Lax enforcement provides reasonable defense in depth against CSRF attacks that rely on unsafe HTTP methods (like POST), but does not offer a robust defense against CSRF as a general category of attack"를 확인. 4.1.2.7절에서 "None"이면 same-site와 cross-site 요청에 쿠키가 실린다는 서술 확인 | 표식이 있던 문장("이 제한이 사라질 때 가맹점의 다른 방어에 생기는 영향은 근거를 찾지 못했습니다. (확인 필요)")은 가맹점별 사정이라 어느 출처에도 없다. 그 문장을 지우고 5.6.7.1절의 서술로 채웠다. Chromium 안내 두 방법(SameSite=None; Secure, POST/Redirect/GET)이 원문과 같다. 관측 O-1, O-2와 같다 | 교정 |
| V-48 | 맺음 문단 | `## 대조하지 못한 것`, `## 미해결 질문` | 본문에서 K2, K7, D2~D4, H15를 단정한 문장을 찾음(전체 텍스트 검색: "서버 측 취약점", "navigate-to", "cssText", "insertRule", "popup 제한" 없음) | K2(CSP는 서버 측 취약점을 막지 못한다)와 K7(popup과 최상위 이동을 CSP가 제한하지 않는다)과 D2~D4는 본문에 쓰이지 않았다. H15는 V-46으로 해소했다. 마지막 문단의 "확인하지 못한 것"에서 H15 항목을 지웠고, 나머지(PC와 모바일 차이의 원인, Safari와 Firefox의 실행 결과)는 노트의 `## 대조하지 못한 것`과 같다 | 확정 |
| V-49 | 지도 표 "푼다, 조이는가" 열 | 출처 없음(작성자 분류) | 열 값을 근거 행과 대조: 대응하는 근거 행이 없다. Referrer Policy의 값 목록(no-referrer부터 unsafe-url까지)과 Permissions Policy Abstract("selectively enable and disable")는 두 방향을 모두 허용한다 | 열 값은 동일 출처 정책을 기준선으로 본 작성자 분류로 읽으면 일관된다(CORS만 읽기 제한을 푼다). 열 머리말이 기준선을 밝히지 않는다. 사실 오류로 보지 않아 본문을 고치지 않았다. 리드 판단 사항으로 보고한다 | 확인 불가 (분류는 대조 대상 아님) |

### 확인 불가와 미대조

- K2: "CSP는 서버 측 취약점을 막지 못한다"를 그대로 적은 출처가 없다. 본문에 쓰이지 않았다.
- K7: popup과 최상위 이동의 목표 URL을 CSP가 제한하지 않는다는 주장은 부재 증명이라 1차 출처로 대조하지 못했다. 본문에 쓰이지 않았다. 본문의 팝업, 전체 화면 이동 문장은 frame-src의 적용 범위만 말한다(V-30).
- D2~D4: 출처 간 불일치 그대로다. 본문에 쓰이지 않았다.
- 수신 쪽 정책이 걸린 문서가 외부 문서의 POST를 받는 경우는 직접 실행하지 못했다. 본문이 같은 한계를 밝힌다(V-32, V-41).
- V-49: 지도 표 분류 열은 근거 행이 없는 작성자 분류다.
- 실행 관측(O-*)은 재현하지 않았다. 브라우저는 Chrome 158 한 종류이고, Safari와 Firefox의 실행 결과는 없다.

## 되돌림 기록

- 사실 교정 0회차 | blog-verifier → blog-writer | 항목 0건 | 해소 0, 남음 0 | 보낸 줄 없음. 교정 15건은 모두 문장 하나 안에서 끝나 verifier가 직접 고쳤다(검증 기록 교정 요약 참조). 문장 하나로 못 고친 주장은 없다.

## 응집 점검 기록

점검 도구는 하네스의 `cohesion_check.py`다. 줄 번호는 윤문 뒤 초안 기준이다. 윤문 전후로 검증 주석 72개, 각주 정의, 코드 블록, 표, 인용문이 그대로인지 대조했다. 각주 참조는 문장을 나눈 두 곳에서 같은 각주를 두 번 붙여 2개 늘었다(RFC 6265bis 한 곳, Chromium 소스 한 곳).

- 예고 사슬: 이름 {동일 출처 정책 위의 지도 | CSP 지시어와 Report-Only | CSP 위반이 아닌 SameSite 현상} → 도입부 L13의 굵은 이름 셋과 `##` 소제목 셋이 모두 일치. `###` 다섯 개와 마지막 `##` 맺음 절은 작성자 노트대로 이름 목록 밖이다. 본문 L115의 "SameSite 쪽 현상"은 이름과 달라 "SameSite 현상"으로 통일했다(본문 쪽이 흔들린 것으로 봄).
- 예고 문장: L13의 "먼저/다음으로/마지막으로"를 걷어냈다. 개수 라벨은 아니지만 번호 라벨 역할을 해서 AI 나열 문투로 읽혔다. 이름 셋과 예고 구조는 그대로다. L170의 "두 방법"은 개수 라벨이라 두 방법의 내용("쿠키를 바꾸는 방법과 쿠키에 기대지 않는 방법")으로 풀었다.
- 손본 곳 (배열)
  - L15~L17 용어 문단: 예시 도메인 두 문장을 따로 떼어 정의 문단(우산 "용어를 정해 둡니다" + 항목)이 5문장이 되게 함
  - L49~L51 표 뒤 문단: 6문장 문단을 둘로 나눔. 앞 문단은 "선언한 쪽 → 자기 쪽 동작 → 가맹점 서버 예 → 제가 정리한 것", 뒤 문단은 예외(Permissions-Policy). 예외 문장이 직전 정리의 예외임을 알도록 "이 정리의 예외는"으로 시작
  - L119~L121 쿠키 문단: 7문장을 둘로 나눔. 앞은 "Lax가 안 실리는 이유(명세 상태, Lax 범위, 안전한 메서드)", 뒤는 "리디렉션과 303 관측". 뒤 문단 첫 문장의 빠진 목적어를 검증 기록 H4의 "안전 여부"로 채움("안전한 메서드인지는")
  - L147~L149 SameSite 속성 없는 쿠키 문단: 7문장을 둘로 나눔. 앞은 명세 예외와 Chromium의 이름, 뒤는 로컬 서버 실험 설정(표로 이어짐)
  - L162~L164 한계 문단: 7문장을 둘로 나눔. 앞은 "문서는 낡았고 소스는 지금도 유지", 뒤는 "예외가 없어질 때(끈 상태 관측)". 뒤 문단의 "같은 안내"는 직전 문단이 "Chromium 문서"라 지시가 갈려 "Chromium 테스트 안내"로 고침
- 손본 곳 (연쇄와 지시)
  - L103 "이 명세"가 CSP3(쿠키 낱말 0건)와 Reporting API(전달 보장 없음) 둘을 가리켜 각각 "CSP3", "Reporting API 명세"로 고침
  - L115, L117 "복귀 요청" 이름 고정("요청은" → "이 복귀 요청은", "Site가" → "Sec-Fetch-Site 값이"), L173 "이 요청" → "복귀 요청"
  - L89 같은 문단 안의 "소스 목록"과 "허용 목록"을 "frame-src의 소스 목록"으로 통일(L85의 "호스트 허용 목록"은 관행을 가리키는 말이라 유지)
  - L160 쿠키 문단 말미: "이 차이는 ~ 읽힙니다" 한 문장(28어절)을 안내 서술과 해석("이 차이가 그 이유로 읽힙니다")으로 나눔. 각주는 안내 서술 쪽에 둠
- 손본 곳 (표현)
  - 접속사: L11 "그러나", L83 "그런데" 제거. 인과와 반전이 문장 내용으로 읽혀서 접속사가 필요 없었다. L27 "그러니", L91 "그러니", L93 "그러나", L143 "그러니"는 논리 연결이라 유지
  - 구어 비유를 동사로: "정책이 깨질 수 있는 곳" → "정책에 막힐 수 있는 곳"(L79), "다르게 움직입니다" → "다르게 실립니다"(L177 요약 포함), "비춥니다" → "알려 줍니다"(L111)
  - 능동형: "선언하게 하는" → "서버가 ... 선언하는"(L53), "무시되고 ... 유지됩니다" → "브라우저는 ... 무시하고 ... 유지합니다"(L85), "다뤄집니다" → "다룹니다"(L147, "명세는"으로 주어를 세워 "명세에서" 한정 유지)
  - 문장 분리: 28어절이던 문장 포함 14곳 안팎. 21어절 이상 문장은 이제 영어 인용이 든 form-action 도입 문장 하나와 불릿 하나뿐
- 손대지 않기로 한 곳 (스크립트 플래그 8개 문단 중 요약 포함 전부)
  - L9 첫 문단: 검증 주석이 문장으로 세어진 결과이고 실제 5문장
  - L57, L111, L177 요약 문단: 우산("처음부터 제가 하려던 이야기는 이렇습니다") 뒤에 항목이 나열되는 구조이고 6문장 이내. 문장을 더 나누면 7문장이 되어 오히려 길어짐
  - L103: 6문장이지만 주장 하나("위반 보고가 비어 있어도 성공의 증거는 아니다")에 근거 둘(CSP3의 쿠키 0건, Reporting API의 전달 비보장)이 붙은 구조. 주제열이 "위반 보고가 → CSP3 본문 → 쿠키를 → Reporting API로 → Reporting API 명세는"으로 이어져 연쇄가 끊기지 않음. 나누면 근거가 주장에서 떨어짐
  - L115: 6문장이고 모바일 사례의 사실을 한 지점("복귀 요청")에 정박해 쌓는 문단. 정박 4문장 한도 초과처럼 보이나 문장마다 새 사실(도착 방식, 쿠키 미탑재, 분류, 미확인)을 더해 정체가 아님
  - L143: 6문장. 주장, 관측, 근거(앞 절), 결론 둘, 미관측 한계의 연쇄이고 한계 문장이 관측의 보완이라 떼지 않음
  - L181 맺음 문단: 6문장 + 검증 주석. 회고 판단과 미확인 목록이 한 문단이라 유지
  - L73의 "default-src가 없는 정책은 유출을 막지 못하고, 정책의 유출 방어력은 가장 느슨한 지시어가 정하기 때문입니다": "좋은 출발점"의 근거 둘을 한 문장에 묶은 구조. 나누면 둘째 문장이 근거 자격을 잃으므로 유지
  - L71 "frame-ancestors도 같습니다": 직전 두 문장(form-action, base-uri는 fallback 목록에 없음)을 받는 지시라 유지
  - L93 "내 문서": 정책을 건 문서를 일반 지칭하는 말이라 "가맹점 문서"로 바꾸지 않음
  - 인사이트 점검: L107~L109(보고 수신 경로)는 참조 서술이지만 마지막 두 문장("CSP가 막은 곳을 알려 줍니다. CSP가 보지 않는 곳의 실패는 알려 주지 않습니다.")이 교훈을 맡고 L111 요약이 받아서 편집자 노트를 남기지 않음
- 사람 결정 대기: 없음. 편집자 노트 0건. 우산 문장이 문단 안 정보로 못 쓰이는 곳이 없어 writer에게 보낸 배열 건도 0건.
- 참고 (verifier가 이미 리드 판단 사항으로 보고한 것): 지도 표 "푼다, 조이는가" 열은 근거 행이 없는 작성자 분류(V-49). editor는 표를 건드리지 않았다.
