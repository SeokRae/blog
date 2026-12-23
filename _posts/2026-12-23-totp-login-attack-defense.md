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

구현하면서 코드 계산은 가장 작은 일이라는 것을 알게 됐습니다. 공격이 노리는 곳은 코드의 앞과 뒤였어요. 그래서 이 글은 **키 등록**에서 시작해 **코드 확인**과 **로그인 이후**를 따라갑니다. 마지막에는 이 방식으로 막지 못하는 **피싱**을 봅니다. 지점마다 막는 방식과 남는 한계를 함께 적겠습니다.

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

승인에도 한계는 있습니다. 관리자가 번호를 묻지 않고 승인하면 이 방어는 사라집니다. 신청자가 직접 적은 이름이나 식별자는 본인 증명이 아닙니다. 첫 관리자는 승인해 줄 사람이 없어서, 신뢰를 어디서 시작할지 따로 정해야 합니다.

여기까지 제가 하려던 이야기는, 인증 앱 코드의 강도는 키를 누가 어떻게 가져가느냐에서 먼저 정해진다는 것입니다. 그러면 올바른 휴대폰에 키가 들어간 다음에는 서버가 코드를 어떻게 받아야 할까요?

## 코드 확인

코드를 검사하기 전에 정할 것이 있었습니다. 비밀번호만 통과한 사람을 어떤 상태로 둘지입니다. 저는 그 세션을 **로그인하지 않은 세션**으로 뒀습니다. 코드를 기다린다는 상태만 따로 저장하고 짧은 시간이 지나면 버립니다. 앞서 있던 로그인도 지웁니다.

이렇게 두면 화면과 API마다 "코드까지 통과했는가"를 따로 검사할 필요가 없습니다. 로그인하지 않은 요청을 거부하는 기존 규칙이 그대로 막아 줍니다. 코드를 통과하면 세션 식별자와 CSRF 토큰을 새로 바꿉니다. 다만 이 효과는 모든 로그인 경로가 같은 규칙을 지킬 때만 유지됩니다.

코드 검사는 시간의 폭을 정하는 일에서 시작합니다. 코드는 30초 단위의 시간 칸마다 바뀝니다. 휴대폰 시계와 전송 지연 때문에 지금 칸만 받으면 정상 입력도 자주 거부됩니다. RFC 6238은 지연 허용을 많아야 한 칸으로 권장합니다.[^rfc6238] 저는 지금 칸과 앞뒤 한 칸을 받습니다. 그 대가로 동시에 맞는 코드가 3개가 됩니다. 서버 시각이 크게 어긋나면 정상 코드도 거부합니다.

받는 폭이 넓으면 방금 쓴 코드도 잠시 더 유효합니다. 어깨너머로 본 코드를 뒤따라 입력할 수 있다는 뜻이에요. 그래서 통과한 코드의 시간 칸을 사람마다 기록합니다. 같은 칸이나 이전 칸의 코드는 다시 받지 않습니다. 로그인과 민감 화면이 같은 기록을 씁니다. 표준도 한 번 성공한 코드를 다시 받지 말라고 요구합니다.[^rfc6238][^nist-replay]

여기서 남는 선택은 기록의 위치입니다. 기록을 프로세스 메모리에 두는 설계라면 재기동이나 여러 서버 사이에서 기록이 이어지지 않습니다. 그때는 공유 저장소에 원자적으로 기록해야 합니다. 그리고 이 방어는 이미 **통과한** 코드만 막습니다. 사용자가 제출하기 전에 가로챈 코드는 막지 못합니다.

재사용을 막아도 처음부터 맞혀 보는 길이 남습니다. 6자리 코드는 경우의 수가 백만이라 시도 제한에 기대는 값입니다. RFC 4226도 서버가 무차별 대입을 탐지해 멈춰야 한다고 적었습니다.[^rfc4226] NIST는 이런 짧은 코드에 시도 제한을 필수로 둡니다.[^nist-replay]

저는 실패를 서버에서 세고, 정해진 횟수에 닿으면 일정 시간 코드를 받지 않게 했습니다. 이 횟수는 비밀번호 로그인 실패와 따로 셉니다. 잠기면 알림을 보냅니다.

GitLab 문서는 GitLab.com에서 2FA를 켠 계정이 10회 이상 실패하면 잠기고 10분 뒤 자동으로 풀린다고 안내합니다. 이 실패에는 일회용 코드 오답도 포함됩니다.[^gitlab-lock]

시도 제한은 "몇 번 틀리면 몇 분 잠금"이라는 숫자만으로는 판단하기 어렵습니다. 하루와 한 달의 총 시도 횟수로 바꿔 봐야 합니다. RFC 4226의 성공 확률 근사식은 `Sec = sv/10^Digit`입니다. `s`는 허용 창 크기, `v`는 시도 횟수입니다.[^rfc4226]

하루 1,000번을 허용하는 **가상의** 설계를 넣어 보겠습니다. 동시에 맞는 코드가 3개이므로 하루 성공 확률은 약 0.3%입니다. 시도를 서로 독립으로 보고 30일을 누적하면 약 8.6%가 됩니다. 하루 값만 보면 작아 보이던 위험이 한 달에는 다르게 읽힙니다.

잠금 시간이 고정돼 있으면 시도 횟수는 시간에 비례해 쌓입니다. 반대로 잠금을 강하게 걸면 남이 일부러 틀려서 본인을 막을 수 있어요. 선택지는 실패할수록 대기 시간을 늘리는 방식과, 총 실패 상한에 닿은 인증 수단을 비활성화하는 방식입니다. NIST는 유형별 별도 규정이 없으면 연속 실패 100회 이내에서 그 수단을 비활성화하라고 정합니다.[^nist-rate] 확인한 기기와 처음 보는 기기의 실패를 나눠 세는 방법도 있습니다. 이때도 계정 단위의 상한은 남겨야 합니다.

나눠 세는 방식을 설계한다면 지킬 원칙이 있습니다. 기기를 표시하는 쿠키는 서버만 아는 비밀 값으로 서명합니다. 그 사용자의 인증 앱 키처럼 사용자가 아는 값으로 서명하면 사용자가 표시를 위조할 수 있습니다.

실패는 표시마다 세지 않고, 표시를 받은 사람마다 셉니다. 표시마다 세면 표시를 여러 개 얻는 것만으로 시도 횟수가 늘어납니다. 그래서 한 사람이 표시를 여러 개 받아도 실패는 하나로 합칩니다. 공격 대상별로 세는 방법은 쓸 수 없습니다. 로그인할 때는 입력한 코드가 누구의 코드를 노린 것인지 서버가 알 수 없기 때문입니다.

여러 키 가운데 하나만 맞아도 통과하는 계정이라면, 통과가 실패 기록을 지우지 않게 합니다. 자기 코드로 통과해 남의 코드를 추측한 흔적을 지울 수 있기 때문입니다. 이런 기록은 일정 시간 실패가 없을 때 지웁니다. 대가도 있습니다. 정상 사용자의 오타가 더 오래 쌓이고, 한 사람이 쓰는 여러 브라우저가 함께 잠길 수 있습니다.

여기까지 제가 하려던 이야기는, 키를 옳은 사람에게 넘기는 것에 더해 코드를 받는 조건까지 좁혀야 한다는 것입니다. 통과 전에는 로그인이 아니고, 쓴 코드는 버리고, 틀릴 기회는 총량으로 셉니다. 그렇다면 한 번 통과한 뒤에는 무엇이 코드를 대신하고 있을까요?

## 로그인 이후

통과한 뒤에는 쿠키가 코드를 대신합니다. 특히 로그인 상태 유지 쿠키는 브라우저를 다시 열어도 로그인 상태를 만들어 줍니다. 이 쿠키를 비밀번호 단계에서 발급하면 2차 인증을 우회하는 길이 됩니다. 그래서 코드를 통과한 뒤에만 발급합니다. 2차 인증을 켜기 전에 받은 유지 쿠키는 거부합니다.

그래도 통과한 기기의 쿠키를 훔친 사람은 코드 없이 들어올 수 있습니다. 유지 기능을 끄거나 수명을 줄이는 것이 선택지입니다.

세션 하나가 모든 일을 할 수 있으면 그 세션이 곧 가장 큰 목표가 됩니다. 그래서 민감한 화면은 로그인한 뒤에도 코드를 다시 묻습니다. 이 인증은 짧은 시간 동안만 유효하고, 요청을 계속 보내도 늘어나지 않습니다. 계정과 키 소유자에 묶이며 서버를 재기동하면 사라집니다.

다른 곳에도 같은 발상이 있어요. GitHub는 민감한 작업 전에 다시 인증하는 sudo mode를 두고 2시간의 세션 제한 시간을 안내합니다.[^github-sudo] Cloudflare는 2FA 수단을 추가하거나 백업 코드를 만들기 전에 본인 확인을 요청합니다.[^cloudflare-2fa]

물론 인증이 유효한 동안 세션을 가로채면 그대로 쓸 수 있습니다. 이미 화면에 그려진 내용은 만료돼도 다음 요청 전까지 남습니다. 더 좁히려면 변경 동작마다 코드를 다시 물어야 합니다.

마지막으로 챙길 것은 끝내는 방법이었습니다. 휴대폰을 잃거나 회수해야 할 때 키만 지우면 충분해 보입니다. 하지만 이미 열린 세션과 유지 쿠키는 키를 다시 묻지 않습니다. 그래서 키를 지우면 그 키로 로그인한 세션이 다음 요청에서 끝나게 하고, 유지 쿠키도 거부합니다. 이 방어는 분실 사실이 제때 알려진다는 전제에 기댑니다. 재발급 절차 자체가 공격 경로가 될 수도 있습니다.[^owasp]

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
