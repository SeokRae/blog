---
layout: post
date: 2026-12-23
title: "인증 앱 코드는 어떤 공격을 막고 무엇을 남기나"
subtitle: "QR은 키를 한 번 옮기는 수단이었고, 방어의 대부분은 코드 주변에 있었습니다"
tags: [보안, 아키텍처, TOTP]
---

처음에는 이 작업을 "QR 로그인"이라고 불렀습니다. 화면에 QR이 나오고 휴대폰으로 찍으니 그렇게 보였어요. 그런데 로그인할 때는 QR을 찍지 않습니다. 비밀번호를 넣은 다음 인증 앱에 보이는 6자리 코드를 입력합니다. QR은 처음 한 번, 인증 앱에 비밀 키를 옮겨 담을 때만 씁니다.

흔히 말하는 QR 로그인은 다른 방식입니다. 로그인 화면의 QR을 이미 로그인한 휴대폰으로 찍어 세션을 엽니다. 세션은 서버가 로그인한 사람을 기억하는 상태입니다. 이 방식에는 공격자가 자기 QR을 피해자에게 찍게 만드는 QRLJacking이라는 별도의 공격이 있습니다.[^qrljacking] 제가 만든 것에는 그 흐름이 없습니다.

제가 만든 것은 TOTP(시간 기반 일회용 비밀번호)입니다. 서버와 인증 앱이 같은 비밀 키를 나눠 갖습니다. 양쪽은 그 키와 현재 시각으로 각자 코드를 계산합니다. 두 코드가 같으면 키를 가진 휴대폰이라고 판단합니다. 그래서 비밀번호가 유출돼도 비밀번호만으로는 로그인할 수 없습니다.

<figure class="totp-qr-embed">
<style>
.totp-qr-embed{margin:2em 0;padding:1em 0.5em;border:1px solid rgba(31,111,208,0.18);border-radius:10px;background:#fbfcfe;--bg:#fbfcfe;--muted:#54667e;--accent:#1f6fd0;--surface:#ffffff;--border:rgba(28,60,110,0.28);--text:#1b2635;--warn:#b5460a;--warnfill:rgba(181,70,10,0.08);--okfill:rgba(31,111,208,0.10);}
[data-theme="dark"] .totp-qr-embed{background:#0c1524;border-color:rgba(153,186,255,0.14);--bg:#0c1524;--muted:#98abc9;--accent:#68b6ff;--surface:#16233b;--border:rgba(153,186,255,0.30);--text:#edf3ff;--warn:#ff9a5c;--warnfill:rgba(255,154,92,0.12);--okfill:rgba(104,182,255,0.14);}
.totp-qr-embed svg{display:block;width:100%;max-width:420px;height:auto;margin:0 auto;font-family:-apple-system,"Apple SD Gothic Neo","Noto Sans KR","Segoe UI",sans-serif;}
.totp-qr-embed text{text-anchor:middle;}
.totp-qr-embed text.l{text-anchor:start;}
.totp-qr-embed text.r{text-anchor:end;}
.totp-qr-embed .b{fill:var(--surface);stroke:var(--border);stroke-width:1.2;}
.totp-qr-embed .ok{fill:var(--okfill);stroke:var(--accent);stroke-width:1.4;}
.totp-qr-embed .life{stroke:var(--border);stroke-width:1.2;stroke-dasharray:4 4;}
.totp-qr-embed .a{stroke:var(--accent);stroke-width:2;fill:none;}
.totp-qr-embed .fa{fill:var(--accent);}
.totp-qr-embed .fx{fill:var(--text);}
.totp-qr-embed .tb{fill:var(--text);font-size:14px;font-weight:600;}
.totp-qr-embed .t{fill:var(--text);font-size:13.5px;}
.totp-qr-embed .s{fill:var(--muted);font-size:13px;}
.totp-qr-embed .k{fill:var(--accent);font-size:13px;font-weight:600;}
.totp-qr-embed figcaption{margin-top:0.75em;padding:0 0.5em;color:var(--muted);font-size:0.85em;text-align:center;}
</style>
<svg viewBox="0 0 340 418" role="img" aria-label="두 방식의 비교. 흔히 말하는 QR 로그인은 로그인할 때마다 로그인 화면의 QR을 이미 로그인한 휴대폰으로 찍어 세션을 엽니다. 이 글의 인증 앱 코드는 처음 한 번만 QR로 비밀 키를 인증 앱에 옮깁니다. 그 뒤 로그인할 때는 QR 없이 비밀번호와 인증 앱의 6자리 코드를 입력합니다.">
<defs><marker id="totp-qr-embed-a" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="userSpaceOnUse" markerWidth="10" markerHeight="10" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="fa"/></marker></defs>
<text class="tb l" x="8" y="18">흔히 말하는 QR 로그인</text>
<text class="s l" x="8" y="38">로그인할 때마다 QR을 찍는다</text>
<rect class="b" x="8" y="48" width="112" height="84" rx="7"/>
<path class="fx" d="M46,56h4v4h-4zM46,60h4v4h-4zM46,64h4v4h-4zM46,72h4v4h-4zM46,80h4v4h-4zM46,84h4v4h-4zM46,88h4v4h-4zM50,56h4v4h-4zM50,64h4v4h-4zM50,80h4v4h-4zM50,88h4v4h-4zM54,56h4v4h-4zM54,60h4v4h-4zM54,64h4v4h-4zM54,72h4v4h-4zM54,80h4v4h-4zM54,84h4v4h-4zM54,88h4v4h-4zM58,68h4v4h-4zM58,80h4v4h-4zM62,56h4v4h-4zM62,64h4v4h-4zM62,72h4v4h-4zM62,76h4v4h-4zM62,88h4v4h-4zM66,68h4v4h-4zM66,84h4v4h-4zM70,56h4v4h-4zM70,60h4v4h-4zM70,64h4v4h-4zM70,76h4v4h-4zM70,88h4v4h-4zM74,56h4v4h-4zM74,64h4v4h-4zM74,72h4v4h-4zM74,84h4v4h-4zM78,56h4v4h-4zM78,60h4v4h-4zM78,64h4v4h-4zM78,80h4v4h-4zM78,88h4v4h-4z"/>
<text class="t" x="64" y="112">로그인 화면</text>
<text class="s" x="64" y="127">(QR 표시)</text>
<rect class="b" x="228" y="48" width="104" height="84" rx="7"/>
<text class="t" x="280" y="84">이미 로그인한</text>
<text class="t" x="280" y="102">휴대폰</text>
<line class="a" x1="228" y1="90" x2="122" y2="90" marker-end="url(#totp-qr-embed-a)"/>
<text class="k" x="174" y="82">QR을 찍음</text>
<text class="k" x="64" y="154">→ 세션이 열림</text>
<line class="life" x1="0" y1="172" x2="340" y2="172"/>
<text class="tb l" x="8" y="198">이 글의 인증 앱 코드 (TOTP)</text>
<text class="s l" x="8" y="222">처음 한 번: QR로 키를 옮긴다</text>
<rect class="b" x="8" y="232" width="112" height="78" rx="7"/>
<path class="fx" d="M46,240h4v4h-4zM46,244h4v4h-4zM46,248h4v4h-4zM46,256h4v4h-4zM46,264h4v4h-4zM46,268h4v4h-4zM46,272h4v4h-4zM50,240h4v4h-4zM50,248h4v4h-4zM50,264h4v4h-4zM50,272h4v4h-4zM54,240h4v4h-4zM54,244h4v4h-4zM54,248h4v4h-4zM54,256h4v4h-4zM54,264h4v4h-4zM54,268h4v4h-4zM54,272h4v4h-4zM58,252h4v4h-4zM58,264h4v4h-4zM62,240h4v4h-4zM62,248h4v4h-4zM62,256h4v4h-4zM62,260h4v4h-4zM62,272h4v4h-4zM66,252h4v4h-4zM66,268h4v4h-4zM70,240h4v4h-4zM70,244h4v4h-4zM70,248h4v4h-4zM70,260h4v4h-4zM70,272h4v4h-4zM74,240h4v4h-4zM74,248h4v4h-4zM74,256h4v4h-4zM74,268h4v4h-4zM78,240h4v4h-4zM78,244h4v4h-4zM78,248h4v4h-4zM78,264h4v4h-4zM78,272h4v4h-4z"/>
<text class="t" x="64" y="298">서버의 QR</text>
<rect class="b" x="228" y="232" width="104" height="78" rx="7"/>
<text class="t" x="280" y="267">인증 앱</text>
<text class="s" x="280" y="285">키 저장</text>
<line class="a" x1="122" y1="271" x2="226" y2="271" marker-end="url(#totp-qr-embed-a)"/>
<text class="k" x="174" y="263">비밀 키</text>
<text class="s l" x="8" y="338">로그인할 때마다: QR 없이 두 가지를 넣는다</text>
<rect class="b" x="8" y="348" width="150" height="62" rx="7"/>
<text class="t" x="83" y="372">① 비밀번호</text>
<text class="t" x="83" y="397">● ● ● ● ● ●</text>
<rect class="ok" x="182" y="348" width="150" height="62" rx="7"/>
<text class="t" x="257" y="372">② 인증 앱의 코드</text>
<text class="tb" x="257" y="398">6자리 숫자</text>
<text class="tb" x="170" y="385">+</text>
</svg>
<figcaption>QR이 나오는 시점이 다릅니다. 인증 앱 코드에서 QR은 키를 옮길 때 한 번만 씁니다.</figcaption>
</figure>

구현하면서 코드 계산은 가장 작은 일이라는 것을 알게 됐습니다. 공격이 노리는 곳은 코드의 앞과 뒤였어요. 그래서 이 글은 **키 등록**에서 시작해 **코드 확인**과 **로그인 이후**를 따라갑니다. 마지막에는 이 방식으로 막지 못하는 **피싱**을 봅니다. 지점마다 막는 방식과 남는 한계를 함께 적겠습니다. 구현할 때 지킬 점검표는 글 끝에 있습니다.

<figure class="totp-map-embed">
<style>
.totp-map-embed{margin:2em 0;padding:1em 0.5em;border:1px solid rgba(31,111,208,0.18);border-radius:10px;background:#fbfcfe;--bg:#fbfcfe;--muted:#54667e;--accent:#1f6fd0;--surface:#ffffff;--border:rgba(28,60,110,0.28);--text:#1b2635;--warn:#b5460a;--warnfill:rgba(181,70,10,0.08);--okfill:rgba(31,111,208,0.10);}
[data-theme="dark"] .totp-map-embed{background:#0c1524;border-color:rgba(153,186,255,0.14);--bg:#0c1524;--muted:#98abc9;--accent:#68b6ff;--surface:#16233b;--border:rgba(153,186,255,0.30);--text:#edf3ff;--warn:#ff9a5c;--warnfill:rgba(255,154,92,0.12);--okfill:rgba(104,182,255,0.14);}
.totp-map-embed svg{display:block;width:100%;max-width:420px;height:auto;margin:0 auto;font-family:-apple-system,"Apple SD Gothic Neo","Noto Sans KR","Segoe UI",sans-serif;}
.totp-map-embed text{text-anchor:middle;}
.totp-map-embed text.l{text-anchor:start;}
.totp-map-embed text.r{text-anchor:end;}
.totp-map-embed .bw{fill:var(--warnfill);stroke:var(--warn);stroke-width:1.4;}
.totp-map-embed .ok{fill:var(--okfill);stroke:var(--accent);stroke-width:1.4;}
.totp-map-embed .life{stroke:var(--border);stroke-width:1.2;stroke-dasharray:4 4;}
.totp-map-embed .a{stroke:var(--accent);stroke-width:2;fill:none;}
.totp-map-embed .tb{fill:var(--text);font-size:14px;font-weight:600;}
.totp-map-embed .t{fill:var(--text);font-size:13.5px;}
.totp-map-embed .w{fill:var(--warn);font-size:13px;font-weight:600;}
.totp-map-embed .k{fill:var(--accent);font-size:13px;font-weight:600;}
.totp-map-embed figcaption{margin-top:0.75em;padding:0 0.5em;color:var(--muted);font-size:0.85em;text-align:center;}
</style>
<svg viewBox="0 0 340 492" role="img" aria-label="글 전체의 지도. 첫째 키 등록은 키를 다시 보는 것과 남의 휴대폰 등록을 막고, 화면을 찍은 사본과 번호를 묻지 않는 승인이 남습니다. 둘째 코드 확인은 코드 단계 건너뛰기, 반복 추측, 재사용을 막고, 사용자가 제출하기 전에 가로챈 코드가 남습니다. 셋째 로그인 이후는 코드 전에 생긴 유지 쿠키와 키를 지운 뒤의 세션을 막고, 훔친 쿠키와 가로챈 세션이 남습니다. 넷째 피싱은 코드를 입력하는 지점을 노립니다. 막는 방식이 없고 알림은 발견에만 도움이 됩니다.">
<line class="a" x1="20" y1="33" x2="20" y2="135"/>
<line class="a" x1="20" y1="161" x2="20" y2="259"/>
<line class="life" x1="20" y1="285" x2="20" y2="366"/>
<circle class="ok" cx="20" cy="20" r="13"/>
<text class="tb" x="20" y="25">1</text>
<text class="tb l" x="44" y="25">키 등록</text>
<rect class="ok" x="44" y="38" width="54" height="20" rx="10"/><text class="k" x="71" y="53">○ 막음</text>
<text class="t l" x="106" y="53">키 다시 보기,</text>
<text class="t l" x="106" y="71">남의 휴대폰 등록</text>
<rect class="bw" x="44" y="82" width="54" height="20" rx="10"/><text class="w" x="71" y="97">△ 남음</text>
<text class="t l" x="106" y="97">화면을 찍은 사본,</text>
<text class="t l" x="106" y="115">번호를 안 묻는 승인</text>
<circle class="ok" cx="20" cy="148" r="13"/>
<text class="tb" x="20" y="153">2</text>
<text class="tb l" x="44" y="153">코드 확인</text>
<rect class="ok" x="44" y="166" width="54" height="20" rx="10"/><text class="k" x="71" y="181">○ 막음</text>
<text class="t l" x="106" y="181">단계 건너뛰기,</text>
<text class="t l" x="106" y="199">반복 추측, 재사용</text>
<rect class="bw" x="44" y="210" width="54" height="20" rx="10"/><text class="w" x="71" y="225">△ 남음</text>
<text class="t l" x="106" y="225">제출 전에 가로챈 코드</text>
<text class="w r" x="332" y="153">◀ ④ 피싱이 노림</text>
<circle class="ok" cx="20" cy="272" r="13"/>
<text class="tb" x="20" y="277">3</text>
<text class="tb l" x="44" y="277">로그인 이후</text>
<rect class="ok" x="44" y="290" width="54" height="20" rx="10"/><text class="k" x="71" y="305">○ 막음</text>
<text class="t l" x="106" y="305">코드 전의 유지 쿠키,</text>
<text class="t l" x="106" y="323">키를 지운 뒤의 세션</text>
<rect class="bw" x="44" y="334" width="54" height="20" rx="10"/><text class="w" x="71" y="349">△ 남음</text>
<text class="t l" x="106" y="349">훔친 쿠키, 가로챈 세션</text>
<line class="life" x1="0" y1="368" x2="340" y2="368"/>
<circle class="bw" cx="20" cy="392" r="13"/>
<text class="tb" x="20" y="397">4</text>
<text class="tb l" x="44" y="397">피싱: 코드 입력을 노림</text>
<rect class="ok" x="44" y="410" width="54" height="20" rx="10"/><text class="k" x="71" y="425">○ 막음</text>
<text class="t l" x="106" y="425">없음 (알림은 발견용)</text>
<rect class="bw" x="44" y="436" width="54" height="20" rx="10"/><text class="w" x="71" y="451">△ 남음</text>
<text class="t l" x="106" y="451">가짜 화면에 넣은</text>
<text class="t l" x="106" y="469">코드의 실시간 전달</text>
</svg>
<figcaption>지점마다 막는 것과 남는 한계가 함께 있습니다. 피싱만 막는 방식이 없습니다.</figcaption>
</figure>

## 키 등록

QR 안에는 `otpauth://totp/...?secret=...` 형식의 주소가 들어 있습니다. `secret`이 바로 비밀 키입니다.[^keyuri] QR을 가진 사람은 키를 가진 것과 같습니다. 그래서 QR을 다루는 방식은 곧 키를 다루는 방식이었습니다.

이 기준을 세우니 지킬 일이 정해졌습니다. 화면에서 만든 키는 등록 응답에 한 번만 싣고, 그 응답은 캐시하지 못하게 합니다. 다시 보기 기능은 두지 않습니다. 다만 이렇게 해도 화면을 촬영하거나 캡처한 사본까지 지울 수는 없습니다.

여러 휴대폰이 같은 QR을 찍어도 서버는 구분하지 못합니다. 유출이 의심되면 키를 폐기하고 새로 발급해야 합니다.

화면에서 사라진 키는 서버에 남습니다. 비밀번호는 해시로 저장해 원문을 버릴 수 있지만, TOTP 키는 그럴 수 없습니다. 서버가 코드를 계산하려면 키를 되살려야 하기 때문입니다.[^owasp] 그래서 키를 암호화해 저장하고 파일은 소유자만 읽게 했습니다.

알림과 로그에는 키와 코드를 싣지 않습니다. 저장 파일을 읽지 못하면 등록된 키를 쓰지 않고 변경도 막습니다.

이 방어에도 한계는 있습니다. 저장 파일과 복호화에 쓰는 비밀을 함께 얻은 사람은 코드를 만들 수 있습니다. RFC 6238은 변조에 강한 하드웨어로 암호화하는 것까지 권장합니다.[^rfc6238] HSM이나 KMS 같은 키 보관 전용 장치와 서비스가 그 선택지입니다.

키를 잘 지켜도 등록하는 사람이 다르면 소용이 없습니다. 비밀번호만으로 새 인증 앱을 등록할 수 있다면, 비밀번호를 훔친 사람은 자기 휴대폰을 등록합니다. 두 번째 요소가 다시 비밀번호에 기대게 됩니다.

그래서 새 인증 앱은 원칙적으로 관리자가 승인해야 쓸 수 있게 했습니다. 신청 화면에는 확인 번호가 나옵니다. 관리자는 본인에게 그 번호를 물어 대조합니다. 번호는 관리자에게 가는 알림에 싣지 않습니다. 알림에 번호가 있으면 묻지 않고도 맞출 수 있기 때문입니다.

승인 전의 키는 통하지 않습니다. 신청은 일정 시간이 지나면 사라지고, 대기하는 신청 수에도 상한이 있습니다. 신청 경로는 비밀번호를 통과한 세션에서만 열립니다. 이 경로는 CSRF 토큰(요청이 우리 화면에서 왔는지 확인하는 값)도 요구합니다.

<figure class="totp-enroll-embed">
<style>
.totp-enroll-embed{margin:2em 0;padding:1em 0.5em;border:1px solid rgba(31,111,208,0.18);border-radius:10px;background:#fbfcfe;--bg:#fbfcfe;--muted:#54667e;--accent:#1f6fd0;--surface:#ffffff;--border:rgba(28,60,110,0.28);--text:#1b2635;--warn:#b5460a;--warnfill:rgba(181,70,10,0.08);--okfill:rgba(31,111,208,0.10);}
[data-theme="dark"] .totp-enroll-embed{background:#0c1524;border-color:rgba(153,186,255,0.14);--bg:#0c1524;--muted:#98abc9;--accent:#68b6ff;--surface:#16233b;--border:rgba(153,186,255,0.30);--text:#edf3ff;--warn:#ff9a5c;--warnfill:rgba(255,154,92,0.12);--okfill:rgba(104,182,255,0.14);}
.totp-enroll-embed svg{display:block;width:100%;max-width:420px;height:auto;margin:0 auto;font-family:-apple-system,"Apple SD Gothic Neo","Noto Sans KR","Segoe UI",sans-serif;}
.totp-enroll-embed text{text-anchor:middle;}
.totp-enroll-embed text.l{text-anchor:start;}
.totp-enroll-embed text.r{text-anchor:end;}
.totp-enroll-embed .b{fill:var(--surface);stroke:var(--border);stroke-width:1.2;}
.totp-enroll-embed .bw{fill:var(--warnfill);stroke:var(--warn);stroke-width:1.4;}
.totp-enroll-embed .ok{fill:var(--okfill);stroke:var(--accent);stroke-width:1.4;}
.totp-enroll-embed .life{stroke:var(--border);stroke-width:1.2;stroke-dasharray:4 4;}
.totp-enroll-embed .a{stroke:var(--accent);stroke-width:2;fill:none;}
.totp-enroll-embed .fa{fill:var(--accent);}
.totp-enroll-embed .tb{fill:var(--text);font-size:14px;font-weight:600;}
.totp-enroll-embed .t{fill:var(--text);font-size:13.5px;}
.totp-enroll-embed .s{fill:var(--muted);font-size:13px;}
.totp-enroll-embed .w{fill:var(--warn);font-size:13px;font-weight:600;}
.totp-enroll-embed .k{fill:var(--accent);font-size:13px;font-weight:600;}
.totp-enroll-embed text.h{paint-order:stroke;stroke:var(--bg);stroke-width:4px;stroke-linejoin:round;}
.totp-enroll-embed figcaption{margin-top:0.75em;padding:0 0.5em;color:var(--muted);font-size:0.85em;text-align:center;}
</style>
<svg viewBox="0 0 340 548" role="img" aria-label="새 인증 앱 승인 순서. 1. 비밀번호를 통과한 세션에서 신청자가 서버에 신청합니다. 2. 신청 화면에 확인 번호가 나옵니다. 3. 서버가 관리자에게 번호 없이 알립니다. 4. 관리자가 본인에게 번호를 묻습니다. 5. 본인이 번호를 답합니다. 6. 번호가 일치하면 관리자가 승인합니다. 신청부터 승인까지 키는 통하지 않습니다. 대기 신청은 일정 시간이 지나면 사라지고 수에 상한이 있습니다.">
<defs><marker id="totp-enroll-embed-a" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="userSpaceOnUse" markerWidth="10" markerHeight="10" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="fa"/></marker><pattern id="totp-enroll-embed-h" width="7" height="7" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><line x1="0" y1="0" x2="0" y2="7" style="stroke:var(--warn);stroke-width:1.5;opacity:0.35"/></pattern></defs>
<line class="life" x1="52" y1="50" x2="52" y2="404"/>
<line class="life" x1="170" y1="50" x2="170" y2="404"/>
<line class="life" x1="288" y1="50" x2="288" y2="404"/>
<rect class="bw" x="163" y="82" width="14" height="290" rx="3"/>
<rect x="163" y="82" width="14" height="290" rx="3" fill="url(#totp-enroll-embed-h)"/>
<rect class="ok" x="163" y="372" width="14" height="32" rx="3"/>
<rect class="b" x="4" y="6" width="96" height="44" rx="7"/>
<text class="tb" x="52" y="25">신청자</text>
<text class="s" x="52" y="42">새 인증 앱</text>
<rect class="b" x="122" y="6" width="96" height="44" rx="7"/>
<text class="tb" x="170" y="33">서버</text>
<rect class="b" x="240" y="6" width="96" height="44" rx="7"/>
<text class="tb" x="288" y="33">관리자</text>
<text class="t h" x="111" y="74">① 신청</text>
<line class="a" x1="52" y1="82" x2="161" y2="82" marker-end="url(#totp-enroll-embed-a)"/>
<text class="t h" x="111" y="114">② 번호 표시</text>
<line class="a" x1="163" y1="122" x2="54" y2="122" marker-end="url(#totp-enroll-embed-a)"/>
<text class="t h" x="233" y="148">③ 알림</text>
<text class="w h" x="233" y="165">(번호 없음)</text>
<line class="a" x1="177" y1="174" x2="286" y2="174" marker-end="url(#totp-enroll-embed-a)"/>
<text class="t" x="233" y="214">④ 번호 묻기</text>
<path class="a" d="M288,222 H182 A12,12 0 0 0 158,222 H54" marker-end="url(#totp-enroll-embed-a)"/>
<text class="t" x="108" y="262">⑤ 본인이 답함</text>
<path class="a" d="M52,270 H158 A12,12 0 0 1 182,270 H286" marker-end="url(#totp-enroll-embed-a)"/>
<text class="s" x="233" y="334">번호가 일치하면</text>
<text class="tb h" x="233" y="356">⑥ 승인</text>
<line class="a" x1="288" y1="364" x2="179" y2="364" marker-end="url(#totp-enroll-embed-a)"/>
<rect class="bw" x="8" y="416" width="324" height="46" rx="7"/>
<text class="w" x="170" y="435">① ~ ⑥ 승인 대기 (빗금)</text>
<text class="t" x="170" y="453">이 키로 만든 코드는 통하지 않음</text>
<rect class="ok" x="8" y="470" width="324" height="30" rx="7"/>
<text class="k" x="170" y="490">⑥ 뒤: 키를 쓸 수 있음</text>
<text class="s" x="170" y="522">① 신청은 비밀번호를 통과한 세션에서만</text>
<text class="s" x="170" y="541">대기 신청은 시간이 지나면 사라지고 수도 제한</text>
</svg>
<figcaption>알림에 번호가 없어서 관리자는 본인에게 직접 물어야 합니다. 원칙적으로 승인 뒤에만 키가 통합니다.</figcaption>
</figure>

승인에도 한계는 있습니다. 관리자가 번호를 묻지 않고 승인하면 이 방어는 사라집니다. 신청자가 직접 적은 이름이나 식별자는 본인 증명이 아닙니다. 첫 관리자는 승인해 줄 사람이 없어서, 신뢰를 어디서 시작할지 따로 정해야 합니다.

여기까지 제가 하려던 이야기는, 인증 앱 코드의 강도는 키를 누가 어떻게 가져가느냐에서 먼저 정해진다는 것입니다. 그러면 올바른 휴대폰에 키가 들어간 다음에는 서버가 코드를 어떻게 받아야 할까요?

## 코드 확인

코드를 검사하기 전에 정할 것이 있었습니다. 비밀번호만 통과한 사람을 어떤 상태로 둘지입니다. 저는 그 세션을 **로그인하지 않은 세션**으로 뒀습니다. 코드를 기다린다는 상태만 따로 저장하고 짧은 시간이 지나면 버립니다. 앞서 있던 로그인도 지웁니다.

이렇게 두면 화면과 API마다 "코드까지 통과했는가"를 따로 검사할 필요가 없습니다. 로그인하지 않은 요청을 거부하는 기존 규칙이 그대로 막아 줍니다. 코드를 통과하면 세션 식별자와 CSRF 토큰을 새로 바꿉니다. 다만 이 효과는 모든 로그인 경로가 같은 규칙을 지킬 때만 유지됩니다.

<figure class="totp-state-embed">
<style>
.totp-state-embed{margin:2em 0;padding:1em 0.5em;border:1px solid rgba(31,111,208,0.18);border-radius:10px;background:#fbfcfe;--bg:#fbfcfe;--muted:#54667e;--accent:#1f6fd0;--surface:#ffffff;--border:rgba(28,60,110,0.28);--text:#1b2635;--warn:#b5460a;--warnfill:rgba(181,70,10,0.08);--okfill:rgba(31,111,208,0.10);}
[data-theme="dark"] .totp-state-embed{background:#0c1524;border-color:rgba(153,186,255,0.14);--bg:#0c1524;--muted:#98abc9;--accent:#68b6ff;--surface:#16233b;--border:rgba(153,186,255,0.30);--text:#edf3ff;--warn:#ff9a5c;--warnfill:rgba(255,154,92,0.12);--okfill:rgba(104,182,255,0.14);}
.totp-state-embed svg{display:block;width:100%;max-width:420px;height:auto;margin:0 auto;font-family:-apple-system,"Apple SD Gothic Neo","Noto Sans KR","Segoe UI",sans-serif;}
.totp-state-embed text{text-anchor:middle;}
.totp-state-embed text.l{text-anchor:start;}
.totp-state-embed text.r{text-anchor:end;}
.totp-state-embed .b{fill:var(--surface);stroke:var(--border);stroke-width:1.2;}
.totp-state-embed .ok{fill:var(--okfill);stroke:var(--accent);stroke-width:1.4;}
.totp-state-embed .a{stroke:var(--accent);stroke-width:2;fill:none;}
.totp-state-embed .aw{stroke:var(--warn);stroke-width:2;fill:none;}
.totp-state-embed .fa{fill:var(--accent);}
.totp-state-embed .fw{fill:var(--warn);}
.totp-state-embed .tb{fill:var(--text);font-size:14px;font-weight:600;}
.totp-state-embed .t{fill:var(--text);font-size:13.5px;}
.totp-state-embed .s{fill:var(--muted);font-size:13px;}
.totp-state-embed .w{fill:var(--warn);font-size:13px;font-weight:600;}
.totp-state-embed text.h{paint-order:stroke;stroke:var(--bg);stroke-width:4px;stroke-linejoin:round;}
.totp-state-embed figcaption{margin-top:0.75em;padding:0 0.5em;color:var(--muted);font-size:0.85em;text-align:center;}
</style>
<svg viewBox="0 0 340 348" role="img" aria-label="로그인 상태 전이. 로그인 안 함 상태에서 비밀번호를 통과하면 이전 로그인을 지우고 코드를 기다립니다. 이 상태도 로그인 안 함이어서 화면과 API 요청을 거부합니다. 대기 시간이 지나면 이 상태를 버립니다. 코드를 통과해야 로그인 경계를 넘어 로그인됨이 되고, 세션 식별자와 CSRF 토큰을 새로 바꿉니다.">
<defs><marker id="totp-state-embed-a" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="userSpaceOnUse" markerWidth="10" markerHeight="10" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="fa"/></marker><marker id="totp-state-embed-w" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="userSpaceOnUse" markerWidth="10" markerHeight="10" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="fw"/></marker></defs>
<rect class="b" x="8" y="8" width="228" height="54" rx="7"/>
<text class="tb" x="122" y="31">로그인 안 함</text>
<text class="s" x="122" y="50">화면, API 요청 거부</text>
<line class="a" x1="60" y1="62" x2="60" y2="124" marker-end="url(#totp-state-embed-a)"/>
<text class="t l" x="72" y="87">비밀번호 통과</text>
<text class="s l" x="72" y="106">(이전 로그인은 지움)</text>
<rect class="b" x="8" y="126" width="228" height="72" rx="7"/>
<text class="tb" x="122" y="149">로그인 안 함</text>
<text class="t" x="122" y="168">+ 코드를 기다리는 중</text>
<text class="s" x="122" y="188">화면, API 요청 거부</text>
<path class="aw" d="M236,162 H256 V35 H238" marker-end="url(#totp-state-embed-w)"/>
<text class="w l" x="264" y="92">대기 시간</text>
<text class="w l" x="264" y="110">지나면</text>
<text class="w l" x="264" y="128">버림</text>
<line class="aw" x1="0" y1="228" x2="340" y2="228"/>
<text class="w r" x="332" y="222">로그인 경계</text>
<line class="a" x1="60" y1="198" x2="60" y2="266" marker-end="url(#totp-state-embed-a)"/>
<text class="tb l h" x="72" y="252">코드 통과</text>
<rect class="ok" x="8" y="268" width="324" height="72" rx="7"/>
<text class="tb" x="170" y="292">로그인됨</text>
<text class="t" x="170" y="311">화면, API 요청 허용</text>
<text class="s" x="170" y="330">세션 식별자와 CSRF 토큰을 새로 발급</text>
</svg>
<figcaption>비밀번호만 통과한 상태는 로그인 경계 위에 있습니다. 기존의 거부 규칙이 그대로 막습니다.</figcaption>
</figure>

코드 검사는 시간의 폭을 정하는 일에서 시작합니다. 코드는 30초 단위의 시간 칸마다 바뀝니다. 휴대폰 시계와 전송 지연 때문에 지금 칸만 받으면 정상 입력도 자주 거부됩니다. RFC 6238은 지연 허용을 많아야 한 칸으로 권장합니다.[^rfc6238] 저는 지금 칸과 앞뒤 한 칸을 받습니다. 그 대가로 동시에 맞는 코드가 3개가 됩니다. 서버 시각이 크게 어긋나면 정상 코드도 거부합니다.

받는 폭이 넓으면 방금 쓴 코드도 잠시 더 유효합니다. 어깨너머로 본 코드를 뒤따라 입력할 수 있다는 뜻이에요. 그래서 통과한 코드의 시간 칸을 사람마다 기록합니다. 같은 칸이나 이전 칸의 코드는 다시 받지 않습니다. 로그인과 민감 화면이 같은 기록을 씁니다. 표준도 한 번 성공한 코드를 다시 받지 말라고 요구합니다.[^rfc6238][^nist-replay]

<figure class="totp-window-embed">
<style>
.totp-window-embed{margin:2em 0;padding:1em 0.5em;border:1px solid rgba(31,111,208,0.18);border-radius:10px;background:#fbfcfe;--bg:#fbfcfe;--muted:#54667e;--accent:#1f6fd0;--surface:#ffffff;--border:rgba(28,60,110,0.28);--text:#1b2635;--warn:#b5460a;--warnfill:rgba(181,70,10,0.08);--okfill:rgba(31,111,208,0.10);}
[data-theme="dark"] .totp-window-embed{background:#0c1524;border-color:rgba(153,186,255,0.14);--bg:#0c1524;--muted:#98abc9;--accent:#68b6ff;--surface:#16233b;--border:rgba(153,186,255,0.30);--text:#edf3ff;--warn:#ff9a5c;--warnfill:rgba(255,154,92,0.12);--okfill:rgba(104,182,255,0.14);}
.totp-window-embed svg{display:block;width:100%;max-width:420px;height:auto;margin:0 auto;font-family:-apple-system,"Apple SD Gothic Neo","Noto Sans KR","Segoe UI",sans-serif;}
.totp-window-embed text{text-anchor:middle;}
.totp-window-embed text.l{text-anchor:start;}
.totp-window-embed text.r{text-anchor:end;}
.totp-window-embed .ok{fill:var(--okfill);stroke:var(--accent);stroke-width:1.4;}
.totp-window-embed .no{fill:var(--warnfill);stroke:var(--warn);stroke-width:1.2;stroke-dasharray:4 3;}
.totp-window-embed .ln{stroke:var(--border);stroke-width:1.2;fill:none;}
.totp-window-embed .a{stroke:var(--accent);stroke-width:2;fill:none;}
.totp-window-embed .tb{fill:var(--text);font-size:14px;font-weight:600;}
.totp-window-embed .s{fill:var(--muted);font-size:13px;}
.totp-window-embed .w{fill:var(--warn);font-size:13px;font-weight:600;}
.totp-window-embed .k{fill:var(--accent);font-size:13px;font-weight:600;}
.totp-window-embed figcaption{margin-top:0.75em;padding:0 0.5em;color:var(--muted);font-size:0.85em;text-align:center;}
</style>
<svg viewBox="0 0 340 330" role="img" aria-label="30초 시간 칸 다섯 개. 통과하기 전에는 지금 칸과 앞뒤 한 칸, 모두 3개의 코드를 받고 2칸 전과 2칸 뒤는 거부합니다. 지금 칸의 코드로 통과한 뒤에는 1칸 전과 지금 칸도 거부하고, 1칸 뒤의 코드만 받습니다.">
<text class="s" x="170" y="18">30초마다 바뀌는 시간 칸  (시간 →)</text>
<text class="tb" x="38" y="42">2칸 전</text>
<text class="tb" x="104" y="42">1칸 전</text>
<text class="tb" x="170" y="42">지금</text>
<text class="tb" x="236" y="42">1칸 뒤</text>
<text class="tb" x="302" y="42">2칸 뒤</text>
<line class="ln" x1="6" y1="52" x2="334" y2="52"/>
<text class="tb l" x="6" y="80">통과하기 전</text>
<rect class="no" x="6" y="92" width="64" height="58" rx="6"/>
<text class="w" x="38" y="116">✕</text>
<text class="w" x="38" y="138">창 밖</text>
<rect class="ok" x="72" y="92" width="64" height="58" rx="6"/>
<text class="k" x="104" y="116">✓</text>
<text class="k" x="104" y="138">받음</text>
<rect class="ok" x="138" y="92" width="64" height="58" rx="6"/>
<text class="k" x="170" y="116">✓</text>
<text class="k" x="170" y="138">받음</text>
<rect class="ok" x="204" y="92" width="64" height="58" rx="6"/>
<text class="k" x="236" y="116">✓</text>
<text class="k" x="236" y="138">받음</text>
<rect class="no" x="270" y="92" width="64" height="58" rx="6"/>
<text class="w" x="302" y="116">✕</text>
<text class="w" x="302" y="138">창 밖</text>
<path class="a" d="M74,158 v8 H266 v-8"/>
<text class="k" x="170" y="186">동시에 맞는 코드가 3개</text>
<text class="tb l" x="6" y="226">'지금' 칸의 코드로 통과한 뒤</text>
<rect class="no" x="6" y="238" width="64" height="58" rx="6"/>
<text class="w" x="38" y="262">✕</text>
<text class="w" x="38" y="284">창 밖</text>
<rect class="no" x="72" y="238" width="64" height="58" rx="6"/>
<text class="w" x="104" y="262">✕</text>
<text class="w" x="104" y="284">이전 칸</text>
<rect class="no" x="138" y="238" width="64" height="58" rx="6"/>
<text class="w" x="170" y="262">✕</text>
<text class="w" x="170" y="284">이미 씀</text>
<rect class="ok" x="204" y="238" width="64" height="58" rx="6"/>
<text class="k" x="236" y="262">✓</text>
<text class="k" x="236" y="284">받음</text>
<rect class="no" x="270" y="238" width="64" height="58" rx="6"/>
<text class="w" x="302" y="262">✕</text>
<text class="w" x="302" y="284">창 밖</text>
<text class="s" x="170" y="322">통과한 칸과 그 이전 칸은 다시 받지 않음</text>
</svg>
<figcaption>받는 폭은 3칸이고, 한 번 통과하면 그 칸까지는 닫힙니다.</figcaption>
</figure>

여기서 남는 선택은 기록의 위치입니다. 기록을 프로세스 메모리에 두는 설계라면 재기동이나 여러 서버 사이에서 기록이 이어지지 않습니다. 그때는 공유 저장소에 원자적으로 기록해야 합니다. 그리고 이 방어는 이미 **통과한** 코드만 막습니다. 사용자가 제출하기 전에 가로챈 코드는 막지 못합니다.

재사용을 막아도 처음부터 맞혀 보는 길이 남습니다. 6자리 코드는 경우의 수가 백만이라 시도 제한에 기대는 값입니다. RFC 4226도 서버가 무차별 대입을 탐지해 멈춰야 한다고 적었습니다.[^rfc4226] NIST는 이런 짧은 코드에 시도 제한을 필수로 둡니다.[^nist-replay]

저는 실패를 서버에서 세고, 정해진 횟수에 닿으면 일정 시간 코드를 받지 않게 했습니다. 이 횟수는 비밀번호 로그인 실패와 따로 셉니다. 잠기면 알림을 보냅니다.

GitLab 문서는 GitLab.com에서 2FA를 켠 계정이 10회 이상 실패하면 잠기고 10분 뒤 자동으로 풀린다고 안내합니다. 이 실패에는 일회용 코드 오답도 포함됩니다.[^gitlab-lock]

시도 제한은 "몇 번 틀리면 몇 분 잠금"이라는 숫자만으로는 판단하기 어렵습니다. 하루와 한 달의 총 시도 횟수로 바꿔 봐야 합니다. RFC 4226의 성공 확률 근사식은 `Sec = sv/10^Digit`입니다. `s`는 허용 창 크기, `v`는 시도 횟수입니다.[^rfc4226]

하루 1,000번을 허용하는 **가상의** 설계를 넣어 보겠습니다. 동시에 맞는 코드가 3개이므로 하루 성공 확률은 약 0.3%입니다. 시도를 서로 독립으로 보고 30일을 누적하면 약 8.6%가 됩니다. 하루 값만 보면 작아 보이던 위험이 한 달에는 다르게 읽힙니다.

<figure class="totp-risk-embed">
<style>
.totp-risk-embed{margin:2em 0;padding:1em 0.5em;border:1px solid rgba(31,111,208,0.18);border-radius:10px;background:#fbfcfe;--bg:#fbfcfe;--muted:#54667e;--accent:#1f6fd0;--surface:#ffffff;--border:rgba(28,60,110,0.28);--text:#1b2635;--warn:#b5460a;--warnfill:rgba(181,70,10,0.08);--okfill:rgba(31,111,208,0.10);}
[data-theme="dark"] .totp-risk-embed{background:#0c1524;border-color:rgba(153,186,255,0.14);--bg:#0c1524;--muted:#98abc9;--accent:#68b6ff;--surface:#16233b;--border:rgba(153,186,255,0.30);--text:#edf3ff;--warn:#ff9a5c;--warnfill:rgba(255,154,92,0.12);--okfill:rgba(104,182,255,0.14);}
.totp-risk-embed svg{display:block;width:100%;max-width:420px;height:auto;margin:0 auto;font-family:-apple-system,"Apple SD Gothic Neo","Noto Sans KR","Segoe UI",sans-serif;}
.totp-risk-embed text{text-anchor:middle;}
.totp-risk-embed text.l{text-anchor:start;}
.totp-risk-embed text.r{text-anchor:end;}
.totp-risk-embed .no{fill:var(--warnfill);stroke:var(--warn);stroke-width:1.2;stroke-dasharray:4 3;}
.totp-risk-embed .ld{stroke:var(--text);stroke-width:1.2;}
.totp-risk-embed .life{stroke:var(--border);stroke-width:1.2;stroke-dasharray:4 4;}
.totp-risk-embed .ln{stroke:var(--border);stroke-width:1.2;fill:none;}
.totp-risk-embed .fa{fill:var(--accent);}
.totp-risk-embed .tb{fill:var(--text);font-size:14px;font-weight:600;}
.totp-risk-embed .t{fill:var(--text);font-size:13.5px;}
.totp-risk-embed .s{fill:var(--muted);font-size:13px;}
.totp-risk-embed .w{fill:var(--warn);font-size:13px;font-weight:600;}
.totp-risk-embed text.h{paint-order:stroke;stroke:var(--bg);stroke-width:4px;stroke-linejoin:round;}
.totp-risk-embed figcaption{margin-top:0.75em;padding:0 0.5em;color:var(--muted);font-size:0.85em;text-align:center;}
</style>
<svg viewBox="0 0 340 336" role="img" aria-label="가상의 설계에서 누적 성공 확률 막대그래프. 하루 1,000번의 시도를 허용하고 동시에 맞는 코드가 3개라고 둡니다. 누적 확률은 1일 0.3%, 10일 3.0%, 20일 5.8%, 30일 8.6%로 커집니다. 시도를 서로 독립으로 본 근삿값입니다.">
<rect class="no" x="24" y="6" width="292" height="30" rx="7"/>
<text class="w" x="170" y="26">가상의 설계: 하루 1,000번 시도 허용</text>
<text class="s l" x="8" y="60">한 번이라도 맞힐 확률 (누적)</text>
<line class="ln" x1="34" y1="262.0" x2="332" y2="262.0"/>
<text class="s r" x="30" y="267.0">0%</text>
<line class="life" x1="34" y1="172.0" x2="332" y2="172.0"/>
<text class="s r" x="30" y="177.0">5%</text>
<line class="life" x1="34" y1="82.0" x2="332" y2="82.0"/>
<text class="s r" x="30" y="87.0">10%</text>
<rect class="fa" x="38.0" y="256.6" width="7" height="5.4"/>
<line class="ld" x1="41.5" y1="254.6" x2="41.5" y2="243.6"/>
<text class="tb h" x="41.5" y="239.6">0.3%</text>
<text class="s" x="41.5" y="280">1일</text>
<rect class="fa" x="47.8" y="251.2" width="7" height="10.8"/>
<rect class="fa" x="57.6" y="245.8" width="7" height="16.2"/>
<rect class="fa" x="67.4" y="240.5" width="7" height="21.5"/>
<rect class="fa" x="77.2" y="235.2" width="7" height="26.8"/>
<rect class="fa" x="87.0" y="229.8" width="7" height="32.2"/>
<rect class="fa" x="96.8" y="224.5" width="7" height="37.5"/>
<rect class="fa" x="106.6" y="219.3" width="7" height="42.7"/>
<rect class="fa" x="116.4" y="214.0" width="7" height="48.0"/>
<rect class="fa" x="126.2" y="208.7" width="7" height="53.3"/>
<line class="ld" x1="129.7" y1="206.7" x2="129.7" y2="195.7"/>
<text class="tb h" x="129.7" y="191.7">3.0%</text>
<text class="s" x="129.7" y="280">10일</text>
<rect class="fa" x="136.0" y="203.5" width="7" height="58.5"/>
<rect class="fa" x="145.8" y="198.3" width="7" height="63.7"/>
<rect class="fa" x="155.6" y="193.0" width="7" height="69.0"/>
<rect class="fa" x="165.4" y="187.9" width="7" height="74.1"/>
<rect class="fa" x="175.2" y="182.7" width="7" height="79.3"/>
<rect class="fa" x="185.0" y="177.5" width="7" height="84.5"/>
<rect class="fa" x="194.8" y="172.4" width="7" height="89.6"/>
<rect class="fa" x="204.6" y="167.2" width="7" height="94.8"/>
<rect class="fa" x="214.4" y="162.1" width="7" height="99.9"/>
<rect class="fa" x="224.2" y="157.0" width="7" height="105.0"/>
<line class="ld" x1="227.7" y1="155.0" x2="227.7" y2="144.0"/>
<text class="tb h" x="227.7" y="140.0">5.8%</text>
<text class="s" x="227.7" y="280">20일</text>
<rect class="fa" x="234.0" y="151.9" width="7" height="110.1"/>
<rect class="fa" x="243.8" y="146.9" width="7" height="115.1"/>
<rect class="fa" x="253.6" y="141.8" width="7" height="120.2"/>
<rect class="fa" x="263.4" y="136.8" width="7" height="125.2"/>
<rect class="fa" x="273.2" y="131.8" width="7" height="130.2"/>
<rect class="fa" x="283.0" y="126.7" width="7" height="135.3"/>
<rect class="fa" x="292.8" y="121.7" width="7" height="140.3"/>
<rect class="fa" x="302.6" y="116.8" width="7" height="145.2"/>
<rect class="fa" x="312.4" y="111.8" width="7" height="150.2"/>
<rect class="fa" x="322.2" y="106.9" width="7" height="155.1"/>
<text class="tb r h" x="330.2" y="99.9">8.6%</text>
<text class="s r" x="330.2" y="280">30일</text>
<text class="t" x="170" y="308">1 − (1 − 0.003)<tspan dy="-5" font-size="12">일수</tspan></text>
<text class="s" x="170" y="328">시도를 서로 독립으로 본 근삿값</text>
</svg>
<figcaption>가상의 설계입니다. 하루 0.3%는 30일이면 8.6%가 됩니다.</figcaption>
</figure>

잠금 시간이 고정돼 있으면 시도 횟수는 시간에 비례해 쌓입니다. 반대로 잠금을 강하게 걸면 남이 일부러 틀려서 본인을 막을 수 있어요. 선택지는 실패할수록 대기 시간을 늘리는 방식과, 총 실패 상한에 닿은 인증 수단을 비활성화하는 방식입니다. NIST는 유형별 별도 규정이 없으면 연속 실패 100회 이내에서 그 수단을 비활성화하라고 정합니다.[^nist-rate] 확인한 기기와 처음 보는 기기의 실패를 나눠 세는 방법도 있습니다. 이때도 계정 단위의 상한은 남겨야 합니다.

나눠 세는 방식을 설계한다면 지킬 원칙이 있습니다. 기기를 표시하는 쿠키는 서버만 아는 비밀 값으로 서명합니다. 그 사용자의 인증 앱 키처럼 사용자가 아는 값으로 서명하면 사용자가 표시를 위조할 수 있습니다.

실패는 표시마다 세지 않고, 표시를 받은 사람마다 셉니다. 표시마다 세면 표시를 여러 개 얻는 것만으로 시도 횟수가 늘어납니다. 그래서 한 사람이 표시를 여러 개 받아도 실패는 하나로 합칩니다. 공격 대상별로 세는 방법은 쓸 수 없습니다. 로그인할 때는 입력한 코드가 누구의 코드를 노린 것인지 서버가 알 수 없기 때문입니다.

<figure class="totp-count-embed">
<style>
.totp-count-embed{margin:2em 0;padding:1em 0.5em;border:1px solid rgba(31,111,208,0.18);border-radius:10px;background:#fbfcfe;--bg:#fbfcfe;--muted:#54667e;--accent:#1f6fd0;--surface:#ffffff;--border:rgba(28,60,110,0.28);--text:#1b2635;--warn:#b5460a;--warnfill:rgba(181,70,10,0.08);--okfill:rgba(31,111,208,0.10);}
[data-theme="dark"] .totp-count-embed{background:#0c1524;border-color:rgba(153,186,255,0.14);--bg:#0c1524;--muted:#98abc9;--accent:#68b6ff;--surface:#16233b;--border:rgba(153,186,255,0.30);--text:#edf3ff;--warn:#ff9a5c;--warnfill:rgba(255,154,92,0.12);--okfill:rgba(104,182,255,0.14);}
.totp-count-embed svg{display:block;width:100%;max-width:420px;height:auto;margin:0 auto;font-family:-apple-system,"Apple SD Gothic Neo","Noto Sans KR","Segoe UI",sans-serif;}
.totp-count-embed text{text-anchor:middle;}
.totp-count-embed text.l{text-anchor:start;}
.totp-count-embed text.r{text-anchor:end;}
.totp-count-embed .b{fill:var(--surface);stroke:var(--border);stroke-width:1.2;}
.totp-count-embed .bw{fill:var(--warnfill);stroke:var(--warn);stroke-width:1.4;}
.totp-count-embed .ok{fill:var(--okfill);stroke:var(--accent);stroke-width:1.4;}
.totp-count-embed .life{stroke:var(--border);stroke-width:1.2;stroke-dasharray:4 4;}
.totp-count-embed .a{stroke:var(--accent);stroke-width:2;fill:none;}
.totp-count-embed .aw{stroke:var(--warn);stroke-width:2;fill:none;}
.totp-count-embed .fa{fill:var(--accent);}
.totp-count-embed .fw{fill:var(--warn);}
.totp-count-embed .t{fill:var(--text);font-size:13.5px;}
.totp-count-embed .s{fill:var(--muted);font-size:13px;}
.totp-count-embed .w{fill:var(--warn);font-size:13px;font-weight:600;}
.totp-count-embed .k{fill:var(--accent);font-size:13px;font-weight:600;}
.totp-count-embed figcaption{margin-top:0.75em;padding:0 0.5em;color:var(--muted);font-size:0.85em;text-align:center;}
</style>
<svg viewBox="0 0 340 398" role="img" aria-label="실패를 세는 단위 비교. 한 사람이 기기 표시를 3개 받은 경우입니다. 표시마다 실패를 세면 한도도 3개가 되어 시도할 수 있는 횟수가 늘어납니다. 사람마다 세면 표시 3개의 실패가 하나로 합쳐져 한도가 1개로 유지됩니다.">
<defs><marker id="totp-count-embed-a" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="userSpaceOnUse" markerWidth="10" markerHeight="10" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="fa"/></marker><marker id="totp-count-embed-w" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="userSpaceOnUse" markerWidth="10" markerHeight="10" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="fw"/></marker></defs>
<text class="s" x="170" y="16">한 사람이 표시를 3개 받았다면</text>
<text class="w l" x="8" y="46">✕ 표시마다 세면</text>
<rect class="b" x="22" y="56" width="80" height="30" rx="7"/>
<text class="t" x="62" y="76">표시 A</text>
<rect class="b" x="130" y="56" width="80" height="30" rx="7"/>
<text class="t" x="170" y="76">표시 B</text>
<rect class="b" x="238" y="56" width="80" height="30" rx="7"/>
<text class="t" x="278" y="76">표시 C</text>
<line class="aw" x1="62" y1="86" x2="62" y2="112" marker-end="url(#totp-count-embed-w)"/>
<rect class="bw" x="16" y="114" width="92" height="40" rx="7"/>
<text class="t" x="62" y="131">실패 횟수</text>
<text class="s" x="62" y="147">한도 1개</text>
<line class="aw" x1="170" y1="86" x2="170" y2="112" marker-end="url(#totp-count-embed-w)"/>
<rect class="bw" x="124" y="114" width="92" height="40" rx="7"/>
<text class="t" x="170" y="131">실패 횟수</text>
<text class="s" x="170" y="147">한도 1개</text>
<line class="aw" x1="278" y1="86" x2="278" y2="112" marker-end="url(#totp-count-embed-w)"/>
<rect class="bw" x="232" y="114" width="92" height="40" rx="7"/>
<text class="t" x="278" y="131">실패 횟수</text>
<text class="s" x="278" y="147">한도 1개</text>
<text class="w" x="170" y="176">한도가 3개: 시도할 수 있는 횟수가 늘어남</text>
<line class="life" x1="0" y1="196" x2="340" y2="196"/>
<text class="k l" x="8" y="224">○ 사람마다 세면</text>
<rect class="b" x="22" y="234" width="80" height="30" rx="7"/>
<text class="t" x="62" y="254">표시 A</text>
<rect class="b" x="130" y="234" width="80" height="30" rx="7"/>
<text class="t" x="170" y="254">표시 B</text>
<rect class="b" x="238" y="234" width="80" height="30" rx="7"/>
<text class="t" x="278" y="254">표시 C</text>
<line class="a" x1="62" y1="264" x2="140" y2="298" marker-end="url(#totp-count-embed-a)"/>
<line class="a" x1="170" y1="264" x2="170" y2="298" marker-end="url(#totp-count-embed-a)"/>
<line class="a" x1="278" y1="264" x2="200" y2="298" marker-end="url(#totp-count-embed-a)"/>
<rect class="ok" x="124" y="300" width="92" height="40" rx="7"/>
<text class="t" x="170" y="317">실패 횟수</text>
<text class="s" x="170" y="333">한도 1개</text>
<text class="k" x="170" y="362">한도는 1개: 표시를 더 받아도 그대로</text>
<text class="s" x="170" y="390">표시: 확인한 기기를 구분하는 서명된 쿠키</text>
</svg>
<figcaption>나눠 세는 방식을 설계한다면, 실패는 표시가 아니라 표시를 받은 사람에게 모읍니다.</figcaption>
</figure>

여러 키 가운데 하나만 맞아도 통과하는 계정이라면, 통과가 실패 기록을 지우지 않게 합니다. 자기 코드로 통과해 남의 코드를 추측한 흔적을 지울 수 있기 때문입니다. 이런 기록은 일정 시간 실패가 없을 때 지웁니다. 대가도 있습니다. 정상 사용자의 오타가 더 오래 쌓이고, 한 사람이 쓰는 여러 브라우저가 함께 잠길 수 있습니다.

여기까지 제가 하려던 이야기는, 키를 옳은 사람에게 넘기는 것에 더해 코드를 받는 조건까지 좁혀야 한다는 것입니다. 통과 전에는 로그인이 아니고, 쓴 코드는 버리고, 틀릴 기회는 총량으로 셉니다. 그렇다면 한 번 통과한 뒤에는 무엇이 코드를 대신하고 있을까요?

## 로그인 이후

통과한 뒤에는 쿠키가 코드를 대신합니다. 특히 로그인 상태 유지 쿠키는 브라우저를 다시 열어도 로그인 상태를 만들어 줍니다. 이 쿠키를 비밀번호 단계에서 발급하면 2차 인증을 우회하는 길이 됩니다. 그래서 코드를 통과한 뒤에만 발급합니다. 2차 인증을 켜기 전에 받은 유지 쿠키는 거부합니다.

그래도 통과한 기기의 쿠키를 훔친 사람은 코드 없이 들어올 수 있습니다. 유지 기능을 끄거나 수명을 줄이는 것이 선택지입니다.

세션 하나가 모든 일을 할 수 있으면 그 세션이 곧 가장 큰 목표가 됩니다. 그래서 민감한 화면은 로그인한 뒤에도 코드를 다시 묻습니다. 이 인증은 짧은 시간 동안만 유효하고, 요청을 계속 보내도 늘어나지 않습니다. 계정과 키 소유자에 묶이며 서버를 재기동하면 사라집니다.

다른 곳에도 같은 발상이 있어요. GitHub는 민감한 작업 전에 다시 인증하는 sudo mode를 두고 2시간의 세션 제한 시간을 안내합니다.[^github-sudo] Cloudflare는 2FA 수단을 추가하거나 백업 코드를 만들기 전에 본인 확인을 요청합니다.[^cloudflare-2fa]

물론 인증이 유효한 동안 세션을 가로채면 그대로 쓸 수 있습니다. 이미 화면에 그려진 내용은 만료돼도 다음 요청 전까지 남습니다. 더 좁히려면 변경 동작마다 코드를 다시 물어야 합니다.

마지막으로 챙길 것은 끝내는 방법이었습니다. 휴대폰을 잃거나 회수해야 할 때 키만 지우면 충분해 보입니다. 하지만 이미 열린 세션과 유지 쿠키는 키를 다시 묻지 않습니다. 그래서 키를 지우면 그 키로 로그인한 세션이 다음 요청에서 끝나게 하고, 유지 쿠키도 거부합니다. 이 방어는 분실 사실이 제때 알려진다는 전제에 기댑니다. 재발급 절차 자체가 공격 경로가 될 수도 있습니다.[^owasp]

<figure class="totp-after-embed">
<style>
.totp-after-embed{margin:2em 0;padding:1em 0.5em;border:1px solid rgba(31,111,208,0.18);border-radius:10px;background:#fbfcfe;--bg:#fbfcfe;--muted:#54667e;--accent:#1f6fd0;--surface:#ffffff;--border:rgba(28,60,110,0.28);--text:#1b2635;--warn:#b5460a;--warnfill:rgba(181,70,10,0.08);--okfill:rgba(31,111,208,0.10);}
[data-theme="dark"] .totp-after-embed{background:#0c1524;border-color:rgba(153,186,255,0.14);--bg:#0c1524;--muted:#98abc9;--accent:#68b6ff;--surface:#16233b;--border:rgba(153,186,255,0.30);--text:#edf3ff;--warn:#ff9a5c;--warnfill:rgba(255,154,92,0.12);--okfill:rgba(104,182,255,0.14);}
.totp-after-embed svg{display:block;width:100%;max-width:420px;height:auto;margin:0 auto;font-family:-apple-system,"Apple SD Gothic Neo","Noto Sans KR","Segoe UI",sans-serif;}
.totp-after-embed text{text-anchor:middle;}
.totp-after-embed text.l{text-anchor:start;}
.totp-after-embed text.r{text-anchor:end;}
.totp-after-embed .ok{fill:var(--okfill);stroke:var(--accent);stroke-width:1.4;}
.totp-after-embed .life{stroke:var(--border);stroke-width:1.2;stroke-dasharray:4 4;}
.totp-after-embed .a{stroke:var(--accent);stroke-width:2;fill:none;}
.totp-after-embed .aw{stroke:var(--warn);stroke-width:2;fill:none;}
.totp-after-embed .fa{fill:var(--accent);}
.totp-after-embed .tb{fill:var(--text);font-size:14px;font-weight:600;}
.totp-after-embed .t{fill:var(--text);font-size:13.5px;}
.totp-after-embed .s{fill:var(--muted);font-size:13px;}
.totp-after-embed .w{fill:var(--warn);font-size:13px;font-weight:600;}
.totp-after-embed .k{fill:var(--accent);font-size:13px;font-weight:600;}
.totp-after-embed text.h{paint-order:stroke;stroke:var(--bg);stroke-width:4px;stroke-linejoin:round;}
.totp-after-embed figcaption{margin-top:0.75em;padding:0 0.5em;color:var(--muted);font-size:0.85em;text-align:center;}
</style>
<svg viewBox="0 0 340 460" role="img" aria-label="로그인 이후의 수명. 위에서 아래로 시간이 흐릅니다. 비밀번호만 통과하면 유지 쿠키를 발급하지 않습니다. 코드를 통과하면 세션과 유지 쿠키가 생깁니다. 브라우저를 다시 열면 유지 쿠키가 로그인 상태를 다시 만듭니다. 민감 화면은 코드를 다시 묻고, 이 인증은 짧게 유효하며 늘어나지 않고 서버를 재기동하면 사라집니다. 키를 지우면 세션은 다음 요청에서 끝나고 유지 쿠키도 거부합니다. 2차 인증을 켜기 전에 받은 유지 쿠키도 거부합니다.">
<defs><marker id="totp-after-embed-a" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="userSpaceOnUse" markerWidth="10" markerHeight="10" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="fa"/></marker></defs>
<text class="tb" x="130" y="18">세션</text>
<text class="tb" x="212" y="18">유지 쿠키</text>
<text class="tb" x="294" y="18">재확인</text>
<line class="life" x1="94" y1="54" x2="336" y2="54"/>
<text class="t l" x="4" y="51">비밀번호</text>
<text class="t l" x="4" y="68">통과</text>
<line class="life" x1="94" y1="104" x2="336" y2="104"/>
<text class="t l" x="4" y="109">코드 통과</text>
<line class="life" x1="94" y1="182" x2="336" y2="182"/>
<text class="t l" x="4" y="179">브라우저</text>
<text class="t l" x="4" y="196">다시 열기</text>
<line class="life" x1="94" y1="242" x2="336" y2="242"/>
<text class="t l" x="4" y="247">민감 화면</text>
<line class="aw" x1="94" y1="358" x2="336" y2="358"/>
<text class="w l" x="4" y="363">키 삭제</text>
<line class="aw" x1="94" y1="398" x2="336" y2="398"/>
<text class="w l" x="4" y="403">다음 요청</text>
<text class="w h" x="212" y="76">발급 안 함</text>
<rect class="ok" x="122" y="104" width="16" height="58" rx="4"/>
<rect class="ok" x="204" y="104" width="16" height="288" rx="4"/>
<line class="a" x1="203" y1="182" x2="141" y2="182" marker-end="url(#totp-after-embed-a)"/>
<text class="k h" x="171" y="174">다시 로그인</text>
<rect class="ok" x="122" y="182" width="16" height="214" rx="4"/>
<rect class="ok" x="286" y="242" width="16" height="46" rx="4"/>
<text class="k h" x="294" y="232">코드 다시</text>
<text class="s h" x="294" y="306">짧게 유효</text>
<text class="s h" x="294" y="323">연장 없음</text>
<text class="s h" x="294" y="340">재기동 소멸</text>
<text class="w" x="130" y="421">✕ 끝남</text>
<text class="w" x="212" y="421">✕ 거부</text>
<text class="s" x="170" y="452">2차 인증을 켜기 전에 받은 유지 쿠키도 거부</text>
</svg>
<figcaption>코드를 통과한 뒤에는 쿠키와 세션이 코드를 대신합니다. 키를 지우면 둘 다 끊깁니다.</figcaption>
</figure>

그래서 다른 서비스들도 분실 이후의 길을 따로 정해 둡니다. GitHub는 복구 코드로 다시 들어오는 방법을 안내합니다.[^github-recovery] AWS의 IAM 사용자는 관리자에게 장치 비활성화를 요청합니다.[^aws-lost] GitLab은 무료 계정의 2FA를 지원팀이 재설정하지 않는다고 적었습니다.[^gitlab-reset] 복구를 쉽게 열면 공격자도 그 문을 씁니다. 복구를 닫으면 본인이 계정을 잃습니다.

여기까지 제가 하려던 이야기는, 방어는 코드를 통과한 순간에 끝나지 않는다는 것입니다. 키를 넘기고 코드를 좁게 받은 뒤에도, 통과가 남긴 쿠키와 세션을 짧게 묶고 끊을 수 있어야 합니다. 그런데 이 모든 것을 지켜도 통하는 공격이 하나 남아 있지 않을까요?

## 피싱

남아 있습니다. 공격자가 진짜처럼 보이는 로그인 화면을 만듭니다. 사용자가 거기에 비밀번호와 코드를 넣으면, 공격자는 곧바로 진짜 화면에 전달합니다. 코드는 아직 시간 안이고 한 번도 쓰이지 않았습니다. 서버의 눈에는 정상 로그인입니다. 아래 그림이 이 흐름입니다.

<figure class="totp-relay-embed">
<style>
.totp-relay-embed{margin:2em 0;padding:1em 0.5em;border:1px solid rgba(31,111,208,0.18);border-radius:10px;background:#fbfcfe;--muted:#54667e;--accent:#1f6fd0;--surface:#ffffff;--border:rgba(28,60,110,0.28);--text:#1b2635;--warn:#b5460a;--warnfill:rgba(181,70,10,0.08);--okfill:rgba(31,111,208,0.10);}
[data-theme="dark"] .totp-relay-embed{background:#0c1524;border-color:rgba(153,186,255,0.14);--muted:#98abc9;--accent:#68b6ff;--surface:#16233b;--border:rgba(153,186,255,0.30);--text:#edf3ff;--warn:#ff9a5c;--warnfill:rgba(255,154,92,0.12);--okfill:rgba(104,182,255,0.14);}
.totp-relay-embed svg{display:block;width:100%;max-width:420px;height:auto;margin:0 auto;font-family:-apple-system,"Apple SD Gothic Neo","Noto Sans KR","Segoe UI",sans-serif;}
.totp-relay-embed text{text-anchor:middle;}
.totp-relay-embed .b{fill:var(--surface);stroke:var(--border);stroke-width:1.2;}
.totp-relay-embed .bw{fill:var(--warnfill);stroke:var(--warn);stroke-width:1.4;}
.totp-relay-embed .ok{fill:var(--okfill);stroke:var(--accent);stroke-width:1.4;}
.totp-relay-embed .life{stroke:var(--border);stroke-width:1.2;stroke-dasharray:4 4;}
.totp-relay-embed .a{stroke:var(--warn);stroke-width:2;fill:none;}
.totp-relay-embed .ah{fill:var(--warn);}
.totp-relay-embed .tb{fill:var(--text);font-size:14px;font-weight:600;}
.totp-relay-embed .t{fill:var(--text);font-size:13.5px;}
.totp-relay-embed .w{fill:var(--warn);font-size:13px;font-weight:600;}
.totp-relay-embed figcaption{margin-top:0.75em;padding:0 0.5em;color:var(--muted);font-size:0.85em;text-align:center;}
</style>
<svg viewBox="0 0 360 334" role="img" aria-label="실시간 피싱 중계 흐름. 위에서 아래로 진행합니다. 사용자가 공격자의 가짜 로그인 화면에 비밀번호와 6자리 코드를 입력합니다. 가짜 화면은 그 값을 곧바로 진짜 서버에 전달합니다. 서버에 도착한 코드는 아직 유효 시간 안이고 한 번도 쓰이지 않았습니다. 그래서 서버는 정상 로그인으로 판단합니다.">
<defs><marker id="totp-relay-ah" viewBox="0 0 10 10" refX="9" refY="5" markerUnits="userSpaceOnUse" markerWidth="10" markerHeight="10" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="ah"/></marker></defs>
<line class="life" x1="60" y1="54" x2="60" y2="326"/><line class="life" x1="180" y1="54" x2="180" y2="326"/><line class="life" x1="300" y1="54" x2="300" y2="326"/>
<rect class="b" x="8" y="8" width="104" height="46" rx="7"/><text class="tb" x="60" y="36">사용자</text><rect class="bw" x="128" y="8" width="104" height="46" rx="7"/><text class="tb" x="180" y="28">공격자의</text><text class="tb" x="180" y="45">가짜 화면</text><rect class="b" x="248" y="8" width="104" height="46" rx="7"/><text class="tb" x="300" y="36">진짜 서버</text>
<text class="t" x="120" y="84">① 비밀번호와</text><text class="t" x="120" y="101">6자리 코드 입력</text>
<line class="a" x1="60" y1="112" x2="178" y2="112" marker-end="url(#totp-relay-ah)"/>
<text class="t" x="240" y="144">② 받은 값을</text><text class="t" x="240" y="161">곧바로 전달</text>
<line class="a" x1="180" y1="172" x2="298" y2="172" marker-end="url(#totp-relay-ah)"/>
<rect class="b" x="128" y="194" width="224" height="62" rx="7"/>
<text class="w" x="240" y="214">③ 서버에 도착한 코드</text><text class="t" x="240" y="232">아직 유효 시간 안</text><text class="t" x="240" y="248">한 번도 쓰이지 않음</text>
<rect class="b" x="128" y="272" width="224" height="46" rx="7"/><rect class="ok" x="128" y="272" width="224" height="46" rx="7"/>
<text class="tb" x="240" y="291">④ 서버의 판단</text><text class="tb" x="240" y="309">정상 로그인</text>
</svg>
<figcaption>실시간 피싱 중계. 사용자가 가짜 화면에 넣은 코드가 진짜 서버에서 처음 쓰입니다.</figcaption>
</figure>

앞에서 만든 방어는 그림의 서버에 도착한 요청을 구분하지 못합니다. 코드 재사용 거부는 뒤늦게 온 두 번째 입력을 막을 뿐입니다. OWASP도 사용한 코드를 거부하는 것만으로는 실시간 피싱 중계를 막지 못한다고 적었습니다.[^owasp] 원인은 사람이 옮겨 적는 코드가 접속 대상에 묶여 있지 않다는 데 있습니다. 6자리 숫자에는 어느 사이트에 넣는 코드인지가 담겨 있지 않아요. 그래서 NIST는 사람이 직접 입력하는 일회용 코드를 피싱에 저항하는 수단으로 인정하지 않습니다.[^nist-phishing]

이 한계를 겨냥한 선택지가 패스키(WebAuthn) 같은 피싱 저항 수단입니다. 설계할 때 패스키도 후보였지만, 구현 비용과 라이브러리 확인 문제로 TOTP를 골랐습니다. 이메일 코드나 메신저 채널로 코드를 보내는 방식도 검토했습니다. 이메일은 당시 조건에서 쓰기 어려웠고, 채널의 코드는 참여자가 볼 수 있었습니다. TOTP를 고른 것은 유출된 비밀번호를 막기 위한 선택이었지, 피싱을 해결한 것은 아니었습니다.

코드 잠금, 새 등록, 인증 성공을 알림으로 보내는 장치는 여기서도 도움이 됩니다. 다만 알림은 막는 수단이 아니라 알아차리는 수단입니다.

## 구현할 때 지킬 것

아래 점검표는 이 글의 내용을 구현 순서로 추린 것입니다. 표준이 요구하는 항목의 목록은 아니며, 제 판단이 섞여 있습니다.

**키 등록**

- **QR은 한 번만 보여 주고 캐시하지 못하게 합니다.** 빠뜨리면 QR을 다시 본 사람이 같은 코드를 만듭니다.
- **키를 암호화해 저장하고, 로그와 알림에는 싣지 않습니다.** 빠뜨리면 파일이나 로그를 본 사람이 코드를 만듭니다.
- **비밀번호만으로 새 인증 앱을 등록하지 못하게 합니다.** 빠뜨리면 비밀번호를 훔친 사람이 자기 휴대폰을 등록합니다.

**코드 확인**

- **코드를 통과하기 전에는 로그인하지 않은 상태로 둡니다.** 빠뜨리면 2차 인증을 건너뛰고 들어옵니다.
- **한 번 통과한 코드는 다시 받지 않습니다.** 빠뜨리면 어깨너머로 본 코드가 다시 통합니다.
- **틀린 횟수는 서버에서 세고, 한도는 총 시도 횟수로 따져 정합니다.** 빠뜨리면 계속 넣어 보다가 맞힙니다.

**로그인 이후**

- **로그인 유지 쿠키는 코드를 통과한 뒤에만 발급합니다.** 빠뜨리면 쿠키가 2차 인증을 우회합니다.
- **키를 지우면 그 키로 로그인한 세션과 유지 쿠키도 끊습니다.** 빠뜨리면 잃어버린 휴대폰의 키로 연 로그인이 살아 있습니다.

상황에 따라 다음을 더합니다.

- 민감한 화면에서는 로그인한 뒤에도 코드를 다시 묻습니다.
- 코드 잠금과 새 등록은 알림으로 보냅니다. 알림은 막는 수단이 아니라 알아차리는 수단입니다.
- 휴대폰을 잃어버렸을 때의 복구 방법을 미리 정합니다.
- 피싱까지 막아야 하면 패스키를 검토합니다. 위 항목을 다 지켜도 피싱은 막지 못합니다.

## 그래서 무엇을 배웠나

처음에는 인증 앱 코드를 붙이면 로그인이 안전해진다고 생각하기 쉽습니다. 실제로 손이 간 곳은 코드 주변의 상태였습니다. 코드를 기다리는 세션, 승인을 기다리는 키, 이미 쓴 코드, 쌓인 실패, 유지 쿠키, 폐기된 키를 각각 정해야 했어요. 코드를 맞게 계산해도 이 상태 하나를 빠뜨리면 그 자리로 지나갈 수 있습니다.

또 하나 배운 것은 방어를 설명하는 방식입니다. "2차 인증을 적용했다"는 말은 무엇을 막는지 알려 주지 않습니다. 공격을 하나씩 놓고 막는 방식과 남는 한계를 같이 적어 보니, 다음에 할 일이 보였습니다. TOTP가 피싱을 막지 못한다고 먼저 적어야 패스키를 도입할 이유가 생깁니다. 인증을 추가하신다면 "무엇을 막나"와 함께 "무엇을 막지 않나"도 적어 보시길 권합니다.

[^qrljacking]: OWASP, [QRLJacking](https://owasp.org/www-community/attacks/Qrljacking).
[^keyuri]: Google Authenticator, [Key Uri Format](https://github.com/google/google-authenticator/wiki/Key-Uri-Format). 표준(RFC)이 아니라 한 구현의 형식 문서입니다.
[^owasp]: OWASP, [Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html).
[^rfc6238]: [RFC 6238, TOTP](https://www.rfc-editor.org/rfc/rfc6238) 5.1절, 5.2절.
[^rfc4226]: [RFC 4226, HOTP](https://www.rfc-editor.org/rfc/rfc4226) 6절, 7.3절.
[^nist-replay]: [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html) 3.1.4.2절. 일회용 코드는 유효한 동안 한 번만 받고, 출력이 64비트 미만이면 시도 제한을 요구합니다.
[^nist-rate]: [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html) 3.2.2절.
[^nist-phishing]: [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html) 3.2.5절.
[^gitlab-lock]: GitLab Docs, [Locked user accounts](https://docs.gitlab.com/security/unlock_user/). 2026-12-23 확인.
[^github-sudo]: GitHub Docs, [Sudo mode](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/sudo-mode). 2026-12-23 확인.
[^cloudflare-2fa]: Cloudflare Docs, [Two-factor authentication](https://developers.cloudflare.com/fundamentals/user-profiles/2fa/). 2026-12-23 확인.
[^github-recovery]: GitHub Docs, [Recovering your account if you lose your 2FA credentials](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/recovering-your-account-if-you-lose-your-2fa-credentials). 2026-12-23 확인.
[^aws-lost]: AWS IAM User Guide, [Recover an MFA protected identity in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa_lost-or-broken.html). 2026-12-23 확인.
[^gitlab-reset]: GitLab Docs, [Troubleshooting two-factor authentication](https://docs.gitlab.com/user/profile/account/two_factor_authentication_troubleshooting/). 2026-12-23 확인.
