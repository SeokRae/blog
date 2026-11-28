---
layout: post
date: 2026-11-28
title: "중첩 호출의 timeout, 누가 먼저 끊을지 정하기"
subtitle: "같은 값의 timeout이 서로 다른 시각에 끝나는 이유와, 기한 전달 없이 상수로 정한 규칙 두 개"
tags: [타임아웃, 결제, 아키텍처, 회고]
---

동기 호출이 세 겹으로 중첩된 결제 흐름에서 timeout 값을 다시 정한 적이 있습니다. 계기는 결과가 어긋난 거래 한 건이었습니다. 가장 안쪽 서버가 외부 파트너 조회를 두 번 timeout으로 실패하고 세 번째에 성공했습니다. 그동안 가장 바깥 서버가 먼저 기다리기를 멈추고 내부 승인을 취소했습니다. 안쪽 서버는 그 사실을 모른 채 외부 파트너에 승인을 확정했습니다. 결국 내부는 취소, 외부는 승인인 상태가 남았습니다.

timeout은 실패가 아니라 결과를 모르는 상태입니다. 바깥은 그 상태를 실패로 처리했고, 안쪽의 늦은 성공은 반대 방향으로 끝났습니다.

이 글은 사건 대응이 아니라 그 뒤의 timeout 재설계를 따라갑니다. 중심은 timeout 값 사이의 관계입니다. 검토한 선택지와, 그 선택지를 고르거나 버린 이유를 순서대로 적었습니다.

흐름에는 서버 셋과 외부 파트너가 있습니다. 사용자 요청을 받는 서버를 바깥, 그다음 서버를 가운데, 외부 파트너를 부르는 서버를 안쪽이라고 부르겠습니다.

<figure class="tb-fig">
<style>
.tb-fig{margin:2em 0;padding:1.25em;border:1px solid rgba(31,111,208,0.18);border-radius:10px;background:#fbfcfe;--muted:#54667e;--accent:#1f6fd0;--surface:#ffffff;--border:rgba(28,60,110,0.16);--text:#1b2635;--line:rgba(31,111,208,0.55);--fill:rgba(31,111,208,0.16);--warn:#b5460a;--ok:#1a7a4c;}
[data-theme="dark"] .tb-fig{background:#0c1524;border-color:rgba(153,186,255,0.14);--muted:#98abc9;--accent:#68b6ff;--surface:#16233b;--border:rgba(153,186,255,0.14);--text:#edf3ff;--line:rgba(104,182,255,0.75);--fill:rgba(104,182,255,0.16);--warn:#ff9a5c;--ok:#5cd696;}
.tb-fig svg{display:block;max-width:100%;height:auto;margin:0 auto;font-family:-apple-system,"Apple SD Gothic Neo","Noto Sans KR","Segoe UI",sans-serif;}
.tb-fig .b{fill:var(--surface);stroke:var(--border);stroke-width:1.2;}
.tb-fig .bk{fill:var(--fill);stroke:var(--line);stroke-width:1.2;}
.tb-fig .t{fill:var(--text);font-size:13px;}
.tb-fig .tb{fill:var(--text);font-size:13px;font-weight:600;}
.tb-fig .m{fill:var(--muted);font-size:11.5px;}
.tb-fig .a{stroke:var(--line);stroke-width:1.5;fill:none;}
.tb-fig .ah{fill:var(--line);}
.tb-fig .wt{fill:var(--warn);font-size:12px;font-weight:600;}
.tb-fig .okt{fill:var(--ok);font-size:12px;font-weight:600;}
.tb-fig .win{fill:var(--fill);}
.tb-fig .work{fill:var(--accent);fill-opacity:0.5;}
.tb-fig .over{fill:var(--warn);}
.tb-fig .gl{stroke:var(--border);stroke-width:1;}
.tb-fig .dw{stroke:var(--warn);stroke-width:1.6;stroke-dasharray:4 3;}
.tb-fig .da{stroke:var(--accent);stroke-width:1.6;stroke-dasharray:4 3;}
.tb-fig .at{fill:var(--accent);font-size:11.5px;font-weight:600;}
.tb-fig .bd{fill:none;stroke:var(--muted);stroke-width:1;stroke-dasharray:6 4;}
.tb-fig .fa{stroke:var(--warn);stroke-width:1.5;stroke-dasharray:5 4;fill:none;}
.tb-fig .wh{fill:var(--warn);}
.tb-fig .wl{fill:var(--warn);font-size:11.5px;}
.tb-fig .hl{stroke:var(--accent);stroke-width:2.6;fill:none;}
.tb-fig .ra{stroke:var(--accent);stroke-width:1.6;fill:none;}
.tb-fig .rh{fill:var(--accent);}
.tb-fig .cut{stroke:var(--warn);stroke-width:2.4;}
.tb-fig .pn{fill:none;stroke:var(--border);stroke-width:1;}
.tb-fig .sep{stroke:var(--border);stroke-width:1;}
.tb-fig figcaption{margin-top:0.75em;color:var(--muted);font-size:0.85em;text-align:center;}
</style>
<svg viewBox="0 0 680 318" role="img" aria-label="사용자, 바깥, 가운데, 안쪽, 내부 승인이 우리 시스템 경계 안에 있고 외부 파트너는 경계 밖에 있습니다. 바깥은 바깥 read 60초로 가운데를 부르고, 가운데는 먼저 내부 승인(앞 구간, 최대 20초)을 끝낸 뒤 가운데 read 60초로 안쪽을 부르며, 안쪽은 외부 파트너에 조회와 확정을 보냅니다. 바깥이 timeout이면 내부 승인을 취소하고 외부 파트너에 거절을 통지하고, 안쪽이 실패하면 내부 승인을 보상 취소합니다. 그래서 내부 승인과 외부 파트너는 각각 두 서버에게서 요청을 받습니다.">
<defs><marker id="tb-ah-a" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="userSpaceOnUse" markerWidth="9" markerHeight="9" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="ah"/></marker><marker id="tb-ah-w" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="userSpaceOnUse" markerWidth="9" markerHeight="9" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="wh"/></marker></defs>
<rect class="bd" x="96" y="12" width="404" height="296" rx="10"/><text class="m" x="108" y="30">우리 시스템</text>
<rect class="b" x="10" y="140" width="70" height="40" rx="6"/><text class="t" x="45" y="165" text-anchor="middle">사용자</text>
<rect class="bk" x="105" y="140" width="90" height="40" rx="6"/><text class="tb" x="150" y="165" text-anchor="middle">바깥</text>
<rect class="bk" x="290" y="140" width="90" height="40" rx="6"/><text class="tb" x="335" y="165" text-anchor="middle">가운데</text>
<rect class="b" x="385" y="46" width="100" height="40" rx="6"/><text class="t" x="435" y="71" text-anchor="middle">내부 승인</text>
<rect class="bk" x="385" y="234" width="100" height="40" rx="6"/><text class="tb" x="435" y="259" text-anchor="middle">안쪽</text>
<rect class="b" x="560" y="234" width="110" height="40" rx="6"/><text class="t" x="615" y="259" text-anchor="middle">외부 파트너</text>
<line class="a" x1="80" y1="160" x2="103" y2="160" marker-end="url(#tb-ah-a)"/>
<line class="a" x1="195" y1="160" x2="288" y2="160" marker-end="url(#tb-ah-a)"/><text class="m" x="242" y="152" text-anchor="middle">바깥 read 60초</text>
<path class="a" d="M335,140 L335,76 L383,76" marker-end="url(#tb-ah-a)"/><text class="m" x="327" y="112" text-anchor="end">① 앞 구간, 최대 20초</text>
<path class="a" d="M335,180 L335,254 L383,254" marker-end="url(#tb-ah-a)"/><text class="m" x="327" y="222" text-anchor="end">② 가운데 read 60초</text>
<line class="a" x1="485" y1="254" x2="558" y2="254" marker-end="url(#tb-ah-a)"/><text class="m" x="530" y="246" text-anchor="middle">조회, 확정</text><text class="m" x="530" y="270" text-anchor="middle">회당 8초</text>
<path class="fa" d="M150,140 L150,56 L383,56" marker-end="url(#tb-ah-w)"/><text class="wl" x="160" y="48">timeout이면 내부 승인 취소</text>
<path class="fa" d="M150,180 L150,296 L615,296 L615,276" marker-end="url(#tb-ah-w)"/><text class="wl" x="160" y="290">timeout이면 외부에 거절 통지</text>
<path class="fa" d="M455,232 L455,88" marker-end="url(#tb-ah-w)"/><text class="wl" x="447" y="156" text-anchor="end">실패하면</text><text class="wl" x="447" y="172" text-anchor="end">보상 취소</text>
</svg>
<figcaption>실선은 정상 경로와 그 호출에 걸린 timeout, 주황 점선은 timeout이나 실패 뒤의 동작입니다. 숫자는 최종 결정의 재구성 값입니다. 내부 승인과 외부 파트너는 각각 두 서버에게서 요청을 받고, 두 서버는 서로의 동작을 모릅니다.</figcaption>
</figure>

세 서버는 맡은 일과 실패했을 때 하는 일이 다릅니다.

- **바깥**은 가운데의 응답을 기다립니다. timeout이 나면 내부 승인을 취소하고, 외부 파트너에 거절을 통지합니다.
- **가운데**는 먼저 내부 승인을 끝냅니다. 이 구간을 앞 구간이라고 부르겠습니다. 앞 구간이 끝나면 가운데는 안쪽에 승인 확정을 요청합니다.
- **안쪽**은 외부 파트너 API로 거래를 조회하고 승인을 확정합니다. 조회가 timeout이면 바로 다시 조회합니다. 확정이 실패하면 안쪽이 스스로 내부 승인을 취소합니다. 이 취소를 보상 취소라고 부르겠습니다.

이 글의 숫자는 실제 값이 아닙니다. 값 사이의 관계(같다, 크다, 몇 초 차이로 깨진다)만 원본과 같게 맞춘 재구성 값입니다. 재구성 값으로 시뮬레이터를 다시 돌려, 판정이 원본과 같게 나오는 것을 확인했습니다.

1차 수정이 깨진 이유는 늦게 출발하는 시계에 있었습니다. 최종 결정에서는 그 성질을 거꾸로 이용해 누가 먼저 끊는가를 정했습니다. 그리고 기한 전달은 미룬 채, 상수로 버티는 동안 지킬 규칙과 남은 한계를 적어 두었습니다.

## 늦게 출발하는 시계

먼저 두 timeout에 이름을 붙이겠습니다. 바깥이 가운데를 부를 때 거는 read timeout을 **바깥 read**, 가운데가 안쪽을 부를 때 거는 read timeout을 **가운데 read**라고 부릅니다.

각 timeout은 자기가 요청을 보낸 시각부터 셉니다. 바깥 read는 바깥이 가운데를 부른 순간에 출발합니다. 가운데 read는 가운데가 안쪽을 부른 순간에 출발합니다. 그런데 가운데는 앞 구간을 끝낸 뒤에야 안쪽을 부릅니다. 그래서 바깥의 시계로 보면 가운데 read는 "앞 구간 시간 + 가운데 read"에 끝납니다. 두 값이 같아도, 앞 구간이 조금이라도 걸리면 바깥이 먼저 끝납니다.

처음에는 이 성질을 보지 못했습니다. 처음 방향은 바깥의 timeout을 그대로 두고 안쪽을 그 안에 맞추는 것이었습니다. 조회가 오래 걸린 이유가 timeout 값이 아니라 재시도 구조였기 때문입니다. 안쪽은 시도마다 connect와 read를 끝까지 쓴 뒤, 간격 없이 다음 시도로 넘어갔습니다. 그래서 처음 제안은 안쪽 조회를 1회로 줄이고, 가운데 read를 바깥 read보다 몇 초 짧게 두는 것이었습니다.

1차 수정에서 방향이 뒤집혔습니다. 안쪽 조회를 1회로 줄인 변경을 되돌려 조회 3회를 유지했습니다. 대신 바깥과 가운데를 안쪽의 최악 시간에 맞춰 늘렸습니다. 가운데 read를 바깥 read보다 짧게 두려던 계획도 바깥과 같은 값으로 바꿨습니다.

1차 수정의 값은 바깥 read 44초, 가운데 read 44초였습니다. 비교 대상인 안쪽 확정 최악은 40초였습니다. 외부 호출 한 번의 최대 시간(connect 2초 + read 6초 = 8초)에 호출 횟수(조회 3회, 확정 1회, 재조회 1회)를 곱한 값입니다.

다음 날 코드 리뷰에서 1차 수정의 누락이 드러났습니다. 1차 수정은 바깥 read를 안쪽 확정 최악에 맞췄습니다. 그런데 바깥이 기다리는 시간은 안쪽의 시간만이 아니었습니다. 가운데의 처리 시간은 앞 구간 시간에 안쪽 대기 시간을 더한 값입니다. 그래서 앞 구간이 4초(바깥 read 44초 − 안쪽 확정 최악 40초)만 넘어도, 확정 경로에서 바깥이 먼저 끊고 사건과 같은 상태(내부 취소, 외부 승인)를 남길 수 있었습니다. 1차 수정의 값은 운영에 반영되기 전에 최종 결정의 값으로 대체됐습니다.

<figure class="tb-fig">
<svg viewBox="0 0 680 310" role="img" aria-label="위: 바깥 read는 바깥이 가운데를 부른 0초에 출발하고, 가운데 read는 가운데가 앞 구간 5초를 끝내고 안쪽을 부른 5초에 출발합니다. 아래: 같은 44초라도 바깥 read는 44초에, 가운데 read는 49초에 끝납니다. 안쪽 확정 최악 40초는 45초에 끝나서 바깥이 44초에 먼저 끊습니다.">
<defs><marker id="tb-ah-b" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="userSpaceOnUse" markerWidth="9" markerHeight="9" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="ah"/></marker><marker id="tb-wh-b" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="userSpaceOnUse" markerWidth="9" markerHeight="9" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="wh"/></marker><marker id="tb-rh-b" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="userSpaceOnUse" markerWidth="9" markerHeight="9" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="rh"/></marker></defs>
<rect class="bk" x="100" y="46" width="84" height="32" rx="6"/><text class="tb" x="142" y="66.5" text-anchor="middle">바깥</text>
<rect class="bk" x="250" y="46" width="84" height="32" rx="6"/><text class="tb" x="292" y="66.5" text-anchor="middle">가운데</text>
<rect class="b" x="420" y="10" width="100" height="30" rx="6"/><text class="t" x="470" y="29.5" text-anchor="middle">내부 승인</text>
<rect class="bk" x="420" y="84" width="100" height="30" rx="6"/><text class="tb" x="470" y="103.5" text-anchor="middle">안쪽</text>
<line class="hl" x1="184" y1="62" x2="247" y2="62" marker-end="url(#tb-rh-b)"/><text class="m" x="216" y="50" text-anchor="middle">바깥 read</text><text class="at" x="216" y="96" text-anchor="middle">0초에 출발</text>
<path class="a" d="M334,55 L372,55 L372,25 L418,25" marker-end="url(#tb-ah-b)"/><text class="m" x="530" y="29">① 앞 구간 5초</text>
<path class="hl" d="M334,69 L372,69 L372,99 L417,99" marker-end="url(#tb-rh-b)"/><text class="m" x="530" y="95">② 가운데 read</text><text class="at" x="530" y="111">5초에 출발</text>
<line class="sep" x1="10" y1="126" x2="670" y2="126"/>
<line class="gl" x1="100" y1="144" x2="100" y2="278"/><text class="m" x="100" y="298" text-anchor="middle">0초</text><line class="gl" x1="200" y1="144" x2="200" y2="278"/><text class="m" x="200" y="298" text-anchor="middle">10초</text><line class="gl" x1="300" y1="144" x2="300" y2="278"/><text class="m" x="300" y="298" text-anchor="middle">20초</text><line class="gl" x1="400" y1="144" x2="400" y2="278"/><text class="m" x="400" y="298" text-anchor="middle">30초</text><line class="gl" x1="500" y1="144" x2="500" y2="278"/><text class="m" x="500" y="298" text-anchor="middle">40초</text><line class="gl" x1="600" y1="144" x2="600" y2="278"/><text class="m" x="600" y="298" text-anchor="middle">50초</text>
<text class="tb" x="10" y="170">바깥</text><text class="tb" x="10" y="215">가운데</text><text class="tb" x="10" y="260">안쪽</text>
<rect class="win" x="100" y="154" width="440" height="22" rx="3"/><text class="t" x="106" y="170">바깥 read 44초</text>
<rect class="work" x="100" y="199" width="50" height="22" rx="3"/><text class="t" x="105" y="215">앞 구간</text>
<rect class="win" x="150" y="199" width="440" height="22" rx="3"/><text class="t" x="156" y="215">가운데 read 44초</text>
<rect class="work" x="150" y="244" width="400" height="22" rx="3"/><text class="t" x="156" y="260">안쪽 확정 최악 40초</text>
<rect class="over" x="540" y="244" width="10" height="22"/>
<line class="dw" x1="540" y1="140" x2="540" y2="280"/><text class="wt" x="536" y="138" text-anchor="end">바깥 기한 44초</text>
<line class="da" x1="590" y1="140" x2="590" y2="280"/><text class="at" x="594" y="138">가운데 기한 49초</text>
</svg>
<figcaption>1차 수정 값(바깥 read 44초, 가운데 read 44초, 안쪽 확정 최악 40초)에서 앞 구간이 5초 걸린 경우. 위는 두 timeout이 시간을 세기 시작하는 간선이고, 아래는 같은 시간축에 놓은 두 timeout입니다. 가운데 read는 앞 구간 뒤에 출발해 49초에 끝나고, 안쪽이 45초에 끝나기 전에 바깥이 44초에 먼저 끊습니다.</figcaption>
</figure>

이 누락에서 배운 것은 비교의 시작점입니다. 1차 수정은 바깥 read와 안쪽 확정 최악을 나란히 놓고 비교했습니다. 하지만 두 값은 서로 다른 시각에 출발하는 시계였습니다. 비교하려면 먼저 시작점을 바깥의 시계로 맞춰야 했습니다. 시작점을 맞추면 최종 결정의 첫 규칙이 나옵니다.

> **규칙 1.** 바깥 read > 앞 구간 최대 + 가운데에서 안쪽으로의 연결 + 안쪽 확정 최악 + 여유

연결(재구성 4초)과 여유(재구성 2초)는 안전분으로 넣은 값입니다. 이 조건이 맞아야 확정 경로에서 바깥이 먼저 끊지 않습니다.

<figure class="timeout-budget-embed">
<style>
.timeout-budget-embed{margin:2em 0;--muted:#54667e;}
[data-theme="dark"] .timeout-budget-embed{--muted:#98abc9;}
.timeout-budget-embed figcaption{margin-top:0.75em;color:var(--muted);font-size:0.85em;text-align:center;}
</style>
<iframe src="{{ '/assets/flowcast/timeout-budget-simulator.html' | relative_url }}" title="중첩 호출의 timeout 값에 따라 어느 층이 먼저 끊고 최종 상태가 어떻게 남는지 계산하는 시뮬레이터" loading="lazy" style="display:block;width:100%;height:860px;border:0;"></iframe>
<figcaption>timeout 시뮬레이터. 값은 모두 재구성 값입니다. 층별 기한을 세로선으로, 바깥이 끊은 뒤에도 도는 작업을 빗금으로 표시합니다.</figcaption>
</figure>

시뮬레이터에서 이 차이를 직접 볼 수 있습니다. 「대표 경우」에서 「1차 수정, 확정 최악」을 고르고 「앞 구간」 슬라이더를 4초에 두면, 먼저 끊는 층이 없고 자금 판정은 "일치"입니다. 앞 구간을 5초로 올리면 바깥이 먼저 끊습니다. 자금 판정은 "어긋남 (내부 취소, 외부 승인)"으로 바뀝니다. 1초 차이로 사건과 같은 모양이 다시 나옵니다.

## 누가 먼저 끊는가

늦게 출발하는 시계는 1차 수정을 깨뜨린 성질입니다. 최종 결정에서는 같은 성질을 끊는 순서를 정하는 데 썼습니다. 그렇게 정한 것이 규칙 2입니다.

> **규칙 2.** 가운데 read ≥ 바깥 read

가운데 read는 앞 구간이 끝난 뒤에 출발합니다. 그래서 가운데 read를 바깥 read 이상으로 두면, 안쪽이 오래 걸릴 때 먼저 끊는 층은 바깥입니다. 규칙 1로 끊기지 않게 맞추는 데서 멈추지 않았습니다. 그래도 누군가 끊는다면 어느 층이 끊을지를 함께 정한 셈입니다.

바깥을 고른 기준은 후속 동작의 방향이었습니다. 끊는 층은 끊은 뒤에 무언가를 합니다. 그 동작이 안쪽의 실패 처리와 같은 방향이어야 최종 상태가 맞습니다. 안쪽이 오래 걸리다 실패하면 안쪽은 보상 취소를 합니다. 바깥이 끊으면 바깥의 후속 동작은 내부 승인 취소입니다. 두 동작 모두 취소 방향이므로 최종 상태가 어긋나지 않습니다.

이 기준으로 가운데 read만 줄이는 안을 버렸습니다. 이 안에서는 가운데가 바깥보다 먼저 끊습니다. 가운데는 결과를 모를 때 "성공 + 미확인" 응답을 돌려줍니다. 기다리던 바깥은 그 응답을 받아 사용자에게 성공을 보여 줍니다.

그사이 안쪽은 끊긴 줄 모르고 작업을 계속합니다. 조회가 끝내 실패하면 안쪽은 보상 취소를 합니다. 사용자는 성공을 봤는데 내부 승인은 취소된 상태가 남습니다. 끊은 층의 후속 동작(성공 응답)과 안쪽의 실패 처리(보상 취소)가 반대 방향이라 생긴 어긋남입니다.

<figure class="tb-fig">
<svg viewBox="0 0 680 412" role="img" aria-label="안쪽이 오래 걸리다 실패하는 같은 경로에서 먼저 끊는 층만 다른 두 설계입니다. 바깥이 먼저 끊으면 바깥이 내부 승인을 취소하고 사용자에게 실패를 돌려주며, 안쪽의 보상 취소와 같은 방향이라 일치합니다. 가운데가 먼저 끊으면 가운데가 성공 + 미확인을 돌려줘 사용자는 성공을 받지만, 안쪽의 보상 취소로 내부 승인은 취소되어 어긋납니다.">
<defs><marker id="tb-ah-c" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="userSpaceOnUse" markerWidth="9" markerHeight="9" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="ah"/></marker><marker id="tb-wh-c" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="userSpaceOnUse" markerWidth="9" markerHeight="9" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="wh"/></marker><marker id="tb-rh-c" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="userSpaceOnUse" markerWidth="9" markerHeight="9" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="rh"/></marker></defs>
<rect class="pn" x="4" y="4" width="672" height="196" rx="8"/><text class="tb" x="16" y="26">바깥이 먼저 끊음 (채택)</text>
<rect class="b" x="16" y="90" width="64" height="34" rx="6"/><text class="t" x="48" y="111.5" text-anchor="middle">사용자</text>
<rect class="bk" x="110" y="90" width="84" height="34" rx="6"/><text class="tb" x="152" y="111.5" text-anchor="middle">바깥</text>
<rect class="bk" x="270" y="90" width="84" height="34" rx="6"/><text class="tb" x="312" y="111.5" text-anchor="middle">가운데</text>
<rect class="b" x="420" y="40" width="100" height="34" rx="6"/><text class="t" x="470" y="61.5" text-anchor="middle">내부 승인</text>
<rect class="bk" x="420" y="144" width="100" height="34" rx="6"/><text class="tb" x="470" y="165.5" text-anchor="middle">안쪽</text>
<line class="a" x1="80" y1="101" x2="108" y2="101" marker-end="url(#tb-ah-c)"/>
<line class="a" x1="194" y1="101" x2="268" y2="101" marker-end="url(#tb-ah-c)"/><text class="m" x="231" y="93" text-anchor="middle">바깥 read</text>
<path class="a" d="M312,90 L312,64 L418,64" marker-end="url(#tb-ah-c)"/>
<path class="a" d="M312,124 L312,161 L418,161" marker-end="url(#tb-ah-c)"/><text class="m" x="320" y="152">가운데 read</text>
<path class="fa" d="M492,142 L492,76" marker-end="url(#tb-wh-c)"/><text class="wl" x="484" y="114" text-anchor="end">보상 취소</text>
<line class="cut" x1="225" y1="95" x2="237" y2="107"/><line class="cut" x1="225" y1="107" x2="237" y2="95"/><text class="wl" x="231" y="134" text-anchor="middle">바깥 read 만료</text>
<path class="fa" d="M152,90 L152,50 L418,50" marker-end="url(#tb-wh-c)"/><text class="wl" x="160" y="44">내부 승인 취소</text>
<path class="fa" d="M108,115 L82,115" marker-end="url(#tb-wh-c)"/>
<text class="m" x="48" y="144" text-anchor="middle">받은 응답</text><text class="wt" x="48" y="160" text-anchor="middle">실패</text>
<rect class="b" x="550" y="86" width="118" height="62" rx="6"/><text class="t" x="609" y="105" text-anchor="middle">응답 실패</text><text class="t" x="609" y="121" text-anchor="middle">내부 취소</text><text class="okt" x="609" y="139" text-anchor="middle">일치</text>
<rect class="pn" x="4" y="212" width="672" height="196" rx="8"/><text class="tb" x="16" y="234">가운데가 먼저 끊음 (기각한 안)</text>
<rect class="b" x="16" y="298" width="64" height="34" rx="6"/><text class="t" x="48" y="319.5" text-anchor="middle">사용자</text>
<rect class="bk" x="110" y="298" width="84" height="34" rx="6"/><text class="tb" x="152" y="319.5" text-anchor="middle">바깥</text>
<rect class="bk" x="270" y="298" width="84" height="34" rx="6"/><text class="tb" x="312" y="319.5" text-anchor="middle">가운데</text>
<rect class="b" x="420" y="248" width="100" height="34" rx="6"/><text class="t" x="470" y="269.5" text-anchor="middle">내부 승인</text>
<rect class="bk" x="420" y="352" width="100" height="34" rx="6"/><text class="tb" x="470" y="373.5" text-anchor="middle">안쪽</text>
<line class="a" x1="80" y1="309" x2="108" y2="309" marker-end="url(#tb-ah-c)"/>
<line class="a" x1="194" y1="309" x2="268" y2="309" marker-end="url(#tb-ah-c)"/><text class="m" x="231" y="301" text-anchor="middle">바깥 read</text>
<path class="a" d="M312,298 L312,272 L418,272" marker-end="url(#tb-ah-c)"/>
<path class="a" d="M312,332 L312,369 L418,369" marker-end="url(#tb-ah-c)"/><text class="m" x="320" y="360">가운데 read</text>
<path class="fa" d="M492,350 L492,284" marker-end="url(#tb-wh-c)"/><text class="wl" x="484" y="322" text-anchor="end">보상 취소</text>
<line class="cut" x1="359" y1="363" x2="371" y2="375"/><line class="cut" x1="359" y1="375" x2="371" y2="363"/><text class="wl" x="365" y="398" text-anchor="middle">가운데 read 만료</text>
<path class="ra" d="M268,323 L196,323" marker-end="url(#tb-rh-c)"/><path class="ra" d="M108,323 L82,323" marker-end="url(#tb-rh-c)"/><text class="at" x="231" y="342" text-anchor="middle">성공 + 미확인</text>
<text class="m" x="48" y="352" text-anchor="middle">받은 응답</text><text class="at" x="48" y="368" text-anchor="middle">성공</text>
<rect class="b" x="550" y="294" width="118" height="62" rx="6"/><text class="t" x="609" y="313" text-anchor="middle">응답 성공</text><text class="t" x="609" y="329" text-anchor="middle">내부 취소</text><text class="wt" x="609" y="347" text-anchor="middle">어긋남</text>
</svg>
<figcaption>안쪽이 오래 걸리다 실패하는 같은 경로에서, 먼저 끊는 층만 다른 두 설계입니다. 주황 점선은 취소와 실패 쪽 동작, 파랑 실선은 성공 응답입니다. 바깥이 끊으면 사용자 응답과 내부 승인이 같은 방향으로 끝나고, 가운데가 끊으면 사용자는 성공을 받는데 내부 승인은 취소됩니다.</figcaption>
</figure>

시뮬레이터의 「대표 경우」에서 「가운데 read만 줄임, 조회가 모두 timeout」을 고르면 이 경우가 나옵니다. 바깥 read는 60초, 가운데 read는 15초입니다. 먼저 끊는 층은 가운데이고, 사용자 응답은 "성공 + 미확인", 내부 승인은 취소로 남습니다. 자금 판정은 "자금은 맞음, 외부 보류 남음"이라 이 줄만 보면 문제가 없어 보입니다. 어긋남은 응답 판정 줄에 "어긋남 (사용자 응답 성공, 내부 취소)"로 따로 드러납니다.

이 안을 버리면서 놀란 점이 하나 있습니다. 사건 당일 처음 낸 재발 방지 제안이 바로 이 모양이었습니다. 가운데 read를 바깥 read보다 몇 초 짧게 두자는 제안이었습니다. 후속 동작의 방향으로 따져 보니, 처음의 직관이 기각할 안과 같았던 셈입니다.

다만 이 기준은 실패 경로에만 답합니다. 안쪽이 늦게 성공하는 경로에서는 방향을 맞춰도 어긋납니다. 바깥이 끊고 내부 승인을 취소한 뒤에 외부 승인이 확정되기 때문입니다. 그 경로는 규칙 1이 막습니다. 규칙 1은 확정 경로에서 바깥이 끊지 않게 하고, 규칙 2는 그래도 끊긴다면 끊는 층이 바깥이 되게 합니다. 두 규칙은 서로 다른 경로를 맡습니다.

<figure class="tb-fig">
<svg viewBox="0 0 680 432" role="img" aria-label="위: 안쪽이 늦게 성공하는 경로에서 규칙 1은 바깥 read 60초가 앞 구간 최대 20초, 연결 4초, 안쪽 확정 최악 32초, 여유 2초의 합 58초보다 크게 해 바깥이 끊지 않게 합니다. 아래: 안쪽이 늦게 실패하는 경로에서 규칙 2는 가운데 read를 바깥 read 이상으로 둬 바깥이 먼저 끊고, 바깥의 내부 승인 취소와 안쪽의 보상 취소가 같은 방향이 되게 합니다.">
<defs><marker id="tb-ah-d" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="userSpaceOnUse" markerWidth="9" markerHeight="9" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="ah"/></marker><marker id="tb-wh-d" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="userSpaceOnUse" markerWidth="9" markerHeight="9" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="wh"/></marker><marker id="tb-rh-d" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="userSpaceOnUse" markerWidth="9" markerHeight="9" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="rh"/></marker></defs>
<rect class="pn" x="4" y="4" width="672" height="206" rx="8"/><text class="tb" x="16" y="26">안쪽이 늦게 성공하는 경로</text>
<rect class="b" x="16" y="90" width="64" height="34" rx="6"/><text class="t" x="48" y="111.5" text-anchor="middle">사용자</text>
<rect class="bk" x="110" y="90" width="84" height="34" rx="6"/><text class="tb" x="152" y="111.5" text-anchor="middle">바깥</text>
<rect class="bk" x="270" y="90" width="84" height="34" rx="6"/><text class="tb" x="312" y="111.5" text-anchor="middle">가운데</text>
<rect class="b" x="420" y="40" width="100" height="34" rx="6"/><text class="t" x="470" y="61.5" text-anchor="middle">내부 승인</text>
<rect class="bk" x="420" y="144" width="100" height="34" rx="6"/><text class="tb" x="470" y="165.5" text-anchor="middle">안쪽</text>
<rect class="b" x="570" y="144" width="100" height="34" rx="6"/><text class="t" x="620" y="165.5" text-anchor="middle">외부 파트너</text>
<line class="a" x1="80" y1="101" x2="108" y2="101" marker-end="url(#tb-ah-d)"/>
<line class="hl" x1="194" y1="101" x2="267" y2="101" marker-end="url(#tb-rh-d)"/><text class="at" x="231" y="93" text-anchor="middle">바깥 read 60</text>
<path class="hl" d="M312,90 L312,64 L417,64" marker-end="url(#tb-rh-d)"/><text class="at" x="320" y="82">① 최대 20</text>
<path class="hl" d="M312,124 L312,161 L417,161" marker-end="url(#tb-rh-d)"/><text class="at" x="320" y="152">② 연결 4</text>
<line class="hl" x1="520" y1="161" x2="567" y2="161" marker-end="url(#tb-rh-d)"/><text class="at" x="545" y="194" text-anchor="middle">확정 최악 32</text>
<text class="t" x="420" y="26">규칙 1: 60 &gt; 20 + 4 + 32 + 여유 2 = 58</text>
<text class="okt" x="160" y="154" text-anchor="middle">바깥이 끊지 않음</text><text class="m" x="160" y="170" text-anchor="middle">외부 승인, 내부 승인</text>
<rect class="pn" x="4" y="222" width="672" height="206" rx="8"/><text class="tb" x="16" y="244">안쪽이 늦게 실패하는 경로</text>
<rect class="b" x="16" y="308" width="64" height="34" rx="6"/><text class="t" x="48" y="329.5" text-anchor="middle">사용자</text>
<rect class="bk" x="110" y="308" width="84" height="34" rx="6"/><text class="tb" x="152" y="329.5" text-anchor="middle">바깥</text>
<rect class="bk" x="270" y="308" width="84" height="34" rx="6"/><text class="tb" x="312" y="329.5" text-anchor="middle">가운데</text>
<rect class="b" x="420" y="258" width="100" height="34" rx="6"/><text class="t" x="470" y="279.5" text-anchor="middle">내부 승인</text>
<rect class="bk" x="420" y="362" width="100" height="34" rx="6"/><text class="tb" x="470" y="383.5" text-anchor="middle">안쪽</text>
<rect class="b" x="570" y="362" width="100" height="34" rx="6"/><text class="t" x="620" y="383.5" text-anchor="middle">외부 파트너</text>
<line class="a" x1="80" y1="319" x2="108" y2="319" marker-end="url(#tb-ah-d)"/>
<line class="hl" x1="194" y1="319" x2="267" y2="319" marker-end="url(#tb-rh-d)"/><text class="at" x="231" y="311" text-anchor="middle">바깥 read 60</text>
<line class="cut" x1="225" y1="313" x2="237" y2="325"/><line class="cut" x1="225" y1="325" x2="237" y2="313"/>
<path class="a" d="M312,308 L312,282 L418,282" marker-end="url(#tb-ah-d)"/>
<path class="hl" d="M312,342 L312,379 L417,379" marker-end="url(#tb-rh-d)"/><text class="at" x="320" y="370">② 가운데 read 60</text>
<line class="a" x1="520" y1="379" x2="568" y2="379" marker-end="url(#tb-ah-d)"/><text class="wl" x="545" y="412" text-anchor="middle">조회 실패</text>
<text class="t" x="420" y="244">규칙 2: ② 60 ≥ 바깥 read 60</text>
<path class="fa" d="M152,308 L152,268 L418,268" marker-end="url(#tb-wh-d)"/><text class="wl" x="160" y="262">바깥이 먼저 끊고 내부 승인 취소</text>
<path class="fa" d="M492,360 L492,294" marker-end="url(#tb-wh-d)"/><text class="wl" x="500" y="332">보상 취소</text>
<text class="okt" x="160" y="372" text-anchor="middle">두 취소가 같은 방향</text><text class="m" x="160" y="388" text-anchor="middle">최종 상태가 어긋나지 않음</text>
</svg>
<figcaption>두 규칙이 맡는 경로. 파랑 굵은 선은 그 규칙이 제약하는 간선이고, 숫자는 최종 결정의 재구성 값(초)입니다. 늦은 성공은 규칙 1이 바깥이 끊지 않게 막고, 늦은 실패는 규칙 2가 끊는 층을 바깥으로 정합니다.</figcaption>
</figure>

## 상수로 버티는 동안

늦게 출발하는 시계는 해법이 잘 알려진 문제입니다. Google SRE Book은 기한을 스택 위쪽에서 정하고, 한 요청에서 나간 호출 트리 전체가 같은 절대 기한을 갖게 하라고 설명합니다.[^sre] 예를 들어 프런트엔드가 30초 기한을 정하고 7초를 쓴 뒤 다음 서버를 부르면 23초를 넘깁니다. 그 서버가 4초를 쓴 뒤 그다음 서버를 부르면 19초를 넘깁니다.

gRPC 문서도 일부 구현이 들어온 기한을 나가는 호출에 자동으로 전파한다고 설명합니다.[^grpc] 이때 기한은 이미 지난 시간을 뺀 timeout으로 바뀌어 전달됩니다. 기한을 전달하면 시작점 맞추기가 저절로 됩니다.

기한 전달도 선택지로 검토했습니다. 가운데가 "바깥 예산 − 경과 시간 − 여유"를 안쪽에 넘기는 안이었습니다. 안쪽은 남은 시간이 모자라면 재시도를 멈추고 보류로 답합니다. 이 안은 추후 논의로 미뤘습니다. 이번에는 애플리케이션 안의 timeout 값만 정하기로 했습니다.

바깥이 timeout 뒤 바로 내부 승인을 취소하지 않고 가운데에 결과를 다시 묻는 안(바깥 재조회)도 미뤘습니다. 가운데에 결과 조회 경로가 새로 필요했기 때문입니다.

기한 전달 안을 적으면서 공개 자료와 다른 점이 하나 보였습니다. 공개 자료의 기한과 취소 전파는 기한이 지난 일을 하지 말라는 데 초점이 있습니다. SRE Book은 기한이 지난 뒤 서버가 하는 일을 "doing work for which no credit will be granted"라고 부릅니다.[^sre] 이 사례의 문제는 자원 낭비가 아니었습니다. 이미 외부로 나간 확정 요청은 멈춰도 되돌릴 수 없습니다. 그래서 기한 전달 안에도 "남은 시간이 모자라면 보류로 답한다"처럼, 멈춘 순간의 상태를 정하는 줄이 들어가야 했습니다.

기한을 전달해도 멈춘 순간의 상태를 무엇으로 볼지는 따로 정해야 합니다. 이 결론은 제 해석이고, 공개 자료가 이렇게 말하지는 않습니다.

상수로 버티려면 전제가 필요했습니다. 앞 구간 최대(재구성 20초)와 안쪽 최대를 값으로 고정했습니다. 두 값 모두 실측한 값이 아니라 전제로 정한 값입니다. 앞 구간 최대는 가운데가 앞 구간에 거는 read timeout과 같은 값입니다. 처음 목표였던 바깥 read 50초는 두 최대의 합(재구성 52초)보다 작아 성립하지 않았습니다. 그래서 바깥과 가운데를 늘리는 쪽으로 갔습니다.

검토한 안은 바깥을 얼마나 늘리고 안쪽을 얼마나 깎을지의 조합이었습니다. 판단 기준은 "감당하는 앞 구간"이고, 바깥 read에서 연결 4초, 안쪽 확정 최악, 여유 2초를 뺀 값입니다. 이 값이 앞 구간 최대 20초를 덮어야 규칙 1이 맞습니다.

| 안 | 바깥 read, 가운데 read | 안쪽 조회 횟수, 외부 호출 1회 | 안쪽 확정 최악 | 감당하는 앞 구간 | 판단 |
|---|---|---|---|---|---|
| 1차 수정 | 44, 44 | 3회, 8초 | 40초 | 없음 | 규칙 1 위반 |
| P1 | 44, 44 | 2회, 8초 | 32초 | 6초 | 전제(20초)에 못 미침 |
| P2 | 50, 50 | 3회, 7초 | 35초 | 9초 | 전제에 못 미침 |
| P3 | 54, 54 | 3회, 8초 | 40초 | 8초 | 전제에 못 미침 |
| **안 1** | **60, 60** | **2회, 8초** | **32초** | **22초** | **채택** |
| 안 2 | 68, 68 | 3회, 8초 | 40초 | 22초 | 전제를 덮지만 사용자 대기와 스레드 점유가 8초 더 김 |

P1부터 P3까지는 바깥을 덜 늘리고 안쪽을 깎는 조합이었습니다. 안쪽 재시도를 하나 줄이는 방법(P1)과 외부 호출 1회의 read를 줄이는 방법(P2)을 모두 예산 항목으로 다뤘습니다. 셋 다 앞 구간 전제에 못 미쳤습니다. 안 2는 전제를 덮었지만 바깥이 8초 더 길었습니다. 그래서 안 1을 골랐습니다. 바깥 read와 가운데 read를 60초로 늘리고, 안쪽 조회를 3회에서 2회로 줄인 안입니다.

재시도 횟수는 이 과정 내내 두 역할 사이에 놓여 있었습니다. 재시도는 외부가 잠깐 늦을 때 회복할 기회입니다. 동시에 재시도 하나하나가 예산 항목입니다.

처음 방향은 조회를 1회로 줄였고, 1차 수정은 3회로 되돌렸고, 최종 결정은 2회로 줄였습니다. 사건 때는 세 번째 조회가 성공했습니다. 조회가 줄면 늦은 성공이 보상 취소로 바뀌어 어긋남은 줄지만, 결제 실패는 늘 수 있습니다. 사건 당시의 패턴에 새 재시도 수를 넣으면 결과가 어떻게 됐을지는 계산하지 않았습니다.

안 1에는 그 밖의 비용도 있었습니다.

- **사용자 최악 대기가 길어집니다.** 바깥이 timeout으로 끝나면 내부 승인 취소와 거절 통지가 이어집니다. 바깥 read에 두 호출의 timeout(각 재구성 20초)을 더하면 재구성 값으로 60 + 20 + 20 = 100초입니다.
- **세 서버를 같은 날 함께 반영해야 합니다.** 안쪽만 빠지면 예산을 넘고, 가운데만 빠지면 규칙 2가 깨집니다.

그래서 긴 timeout의 적용 범위는 좁혔습니다. 바깥의 긴 값은 외부 파트너의 확정을 기다리는 거래의 승인 호출에만 걸었습니다. 다른 거래는 짧은 값을 그대로 썼습니다. 내부 승인 취소와 거절 통지 호출도 짧은 값으로 되돌렸습니다.

상수는 경로 하나의 최악을 담는 그릇입니다. 그래서 상수가 담지 못하는 경로는 남은 한계로 적어 두었습니다.

- **앞 구간을 두 번 부르는 경로**(정기결제 계열)는 예산을 넘습니다. 시뮬레이터의 「대표 경우」에서 「안 1, 앞 구간 2회 (19초 × 2)」를 고르면, 안 1의 값에서도 바깥이 먼저 끊습니다. 자금 판정은 "어긋남 (내부 취소, 외부 승인)"입니다.
- **외부 호출 한 번이 connect + read 합보다 길어질 수 있습니다.** 안쪽이 쓰는 JDK HTTP 클라이언트의 문서는 read timeout을 요청 전체의 상한으로 정하지 않고, 읽을 데이터가 생기기 전까지 기다리는 한도로 정합니다.[^jdk] 사건 때 관측된 초과는 한 번이고, 그 초과가 이 때문인지와 어느 단계가 시간을 썼는지는 확인하지 않았습니다.
- **바깥보다 앞에 있는 웹 서버 층의 timeout**이 새 바깥 read보다 짧을 수 있습니다. 저장소에 있는 설정 사본은 더 짧은 값이었습니다. 운영 값과, 긴 응답이 이 층에서 끊기지 않는지는 확인하지 않았습니다.

최종 결정의 값은 운영에 반영됐습니다. 반영 뒤의 효과는 아직 판별할 수 없습니다. 배포 뒤 확인할 항목은 적어 두었지만, 그 결과를 기록하지 않았습니다.

## 무엇을 배웠나

timeout 값은 숫자만으로 비교할 수 없습니다. 각 값은 자기가 요청을 보낸 시각부터 셉니다. 호출 사슬의 앞쪽에 다른 호출이 끼면, 같은 숫자도 서로 다른 시각에 끝납니다. 1차 수정은 시작점을 맞추지 않고 비교했고, 그 누락을 코드 리뷰가 잡았습니다.

끊기지 않게 맞추는 것으로 설계가 끝나지 않습니다. 누군가 끊는다면, 그 층의 후속 동작이 안쪽의 실패 처리와 같은 방향이어야 합니다. 이 기준으로 바깥을 골랐고, 처음의 직관이던, 가운데가 먼저 끊는 안을 버렸습니다.

기한 전달 없이 상수로 버티는 동안에는 규칙을 상수 사이의 부등식으로 적어 둬야 합니다. 이번에는 시작점을 맞춘 규칙 1과 끊는 순서를 정한 규칙 2를 적었습니다. 상수는 경로 하나의 최악만 담습니다. 그래서 담지 못한 경로도 함께 목록으로 남겼습니다. 그 목록이 이번 결정이 책임지지 않는 범위입니다.

[^sre]: Google, *Site Reliability Engineering*, "Addressing Cascading Failures"의 Deadline propagation, Missing deadlines 절. <https://sre.google/sre-book/addressing-cascading-failures/>
[^grpc]: gRPC 문서 "Deadlines". <https://grpc.io/docs/guides/deadlines/>
[^jdk]: Java SE 17 API 문서, `URLConnection.setReadTimeout(int)`. <https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/net/URLConnection.html#setReadTimeout(int)>
