# 리서치: 인증 앱 코드(TOTP) 2차 인증은 무엇을 막고 무엇을 남기는가

내부 근거는 작성자의 비공개 업무 저장소입니다. 이 노트에는 I 라벨만 적습니다. 외부 근거는 E 라벨이고, 조회일은 2026-12-23입니다.

## 글의 전제: 이것은 "QR 로그인"이 아닙니다

- QR은 인증 앱에 비밀 키를 한 번 등록하는 수단입니다. QR 안에는 `otpauth://totp/...?secret=...` 형식의 URI가 들어갑니다. secret은 Base32로 인코딩한 키입니다. [E-4] [I-1]
- 로그인할 때는 QR을 찍지 않습니다. 비밀번호(와 계정 확인 정보) 다음에 인증 앱의 6자리 코드를 입력합니다. [I-2]
- "QR 로그인"은 보통 로그인 화면의 QR을 이미 로그인한 휴대폰으로 찍어 세션을 여는 방식을 가리킵니다. 이 방식에는 QRLJacking이라는 별도의 공격이 알려져 있습니다. 공격자가 자기 QR을 피해자에게 찍게 만드는 공격입니다. [E-6] 이 글의 구현에는 그 흐름이 없습니다.

## 근거의 종류

- **코드+테스트**: 코드를 읽었고, 대응하는 테스트가 있는 것을 확인했습니다. 이번 조사에서 테스트를 직접 실행하지는 않았습니다.
- **코드**: 코드만 읽었습니다.
- **문서**: 운영 문서, 이슈, 변경 요청 설명에만 있습니다.
- **표준**: 외부 1차 자료의 내용입니다.

## 근거

### 내부

| 라벨 | 내용 | 확인 |
|---|---|---|
| I-1 | 사람마다 표준이 권장하는 길이의 무작위 키를 따로 만든다. 표준의 최소 길이보다 짧은 키는 받지 않는다. 코드 계산은 HMAC-SHA1, 30초, 6자리이고 표준의 시험 벡터와 대조하는 테스트가 있다 | 코드+테스트 |
| I-2 | 비밀번호를 통과한 시점의 세션은 로그인하지 않은 세션으로 둔다. 코드 입력을 기다리는 상태만 따로 저장하고 짧은 시간이 지나면 버린다. 앞서 있던 로그인도 지운다. 코드를 통과하면 세션 식별자와 CSRF 토큰을 바꾼다 | 코드+테스트(토큰 교체는 코드) |
| I-3 | 코드는 현재 시간 칸과 앞뒤 한 칸까지 받는다. 비교는 상수 시간 비교를 쓴다 | 코드+테스트(상수 시간 비교는 코드) |
| I-4 | 통과한 코드의 시간 칸을 사람마다 기록하고, 같은 칸이나 이전 칸은 다시 받지 않는다. 확인 절차는 동기화되어 있다. 로그인과 민감 화면이 같은 기록을 쓴다 | 코드+테스트 |
| I-5 | 코드 실패가 정해진 횟수에 닿으면 일정 시간 코드를 받지 않는다. 이 잠금은 비밀번호 로그인 잠금과 따로 센다. 잠기면 알림을 보낸다 | 코드+테스트 |
| I-6 | 화면에서 만든 비밀 키는 등록 응답에 한 번만 싣고 캐시를 금지한다. 저장 파일에는 암호화해 두고 소유자만 읽게 한다. 저장 파일을 읽지 못하면 등록 키를 쓰지 않고 변경을 막는다 | 코드+테스트(캐시 금지는 코드) |
| I-7 | 터미널용 키 발급 도구는 QR을 대체 화면에 띄우고, 종료하면 지운다. 앱의 코드가 맞는 것을 확인한 뒤에야 암호화한 값을 출력한다 | 코드 |
| I-8 | 새 인증 앱은 관리자가 승인해야 쓸 수 있다. 신청 화면에 확인 번호가 나오고, 관리자가 본인에게 번호를 물어 대조한다. 번호는 관리자 알림에 싣지 않는다. 승인 전 키는 통하지 않는다. 신청은 일정 시간이 지나면 사라지고, 대기 신청 수에 상한이 있다 | 코드+테스트(번호를 묻는 절차는 문서) |
| I-9 | 로그인 상태 유지 쿠키는 코드를 통과한 뒤에만 발급한다. 2차 인증을 켜기 전에 받은 유지 쿠키는 거부한다 | 코드+테스트(발급 순서), 문서(이전 쿠키 거부) |
| I-10 | 민감한 화면은 로그인한 뒤에도 코드를 다시 묻는다. 인증은 짧은 시간 동안 유효하고 요청해도 늘어나지 않는다. 계정과 키 소유자에 묶이며, 재기동하면 사라진다 | 코드+테스트 |
| I-11 | 인증 키를 지우면 그 키로 로그인한 세션은 다음 요청에서 끝나고, 유지 쿠키도 거부한다 | 코드+테스트 |
| I-12 | 등록 신청 경로는 비밀번호를 통과한 세션에서만 열리고 CSRF 토큰을 요구한다 | 코드+테스트 |
| I-13 | 알림과 로그에 비밀 키와 코드를 싣지 않는다 | 문서(코드에서 알림 문구는 확인) |
| I-14 | 설계에서 고르지 않은 대안: 이메일 코드(보낼 수단이 없고 받는 주소를 확정하지 못함), 메신저 채널 코드(채널 참여자가 볼 수 있음), 비밀번호 재입력(비밀번호 유출을 막지 못함), 공용 키 하나(누가 인증했는지 구분하지 못하고 한 사람만 폐기할 수 없음), 패스키(구현 비용과 라이브러리 확인 문제), 승인 없는 등록(비밀번호를 훔친 사람이 자기 휴대폰을 등록할 수 있음) | 문서 |

### 외부

- **E-1 RFC 6238 (TOTP)** https://www.rfc-editor.org/rfc/rfc6238
  - 5.1: "We also RECOMMEND storing the keys securely in the validation system, and, more specifically, encrypting them using tamper-resistant hardware encryption and exposing them only when required"
  - 5.2: "We RECOMMEND that at most one time step is allowed as the network delay." / "We RECOMMEND a default time-step size of 30 seconds."
  - 5.2: "The verifier MUST NOT accept the second attempt of the OTP after the successful validation has been issued for the first OTP"
- **E-2 RFC 4226 (HOTP)** https://www.rfc-editor.org/rfc/rfc4226
  - 4절 R6: 공유 비밀은 128비트 이상이어야 하고 160비트를 권장한다.
  - 6절: "Sec = sv/10^Digit" (s는 허용 창 크기, v는 시도 횟수)
  - 7.3: "Truncating the HMAC-SHA-1 value to a shorter value makes a brute force attack possible. Therefore, the authentication server needs to detect and stop brute force attacks." / "The delay or lockout schemes MUST be across login sessions to prevent attacks based on multiple parallel guessing techniques."
- **E-3 NIST SP 800-63B-4** https://pages.nist.gov/800-63-4/sp800-63b.html
  - 3.1.4.2: "Verifiers SHALL accept a given OTP only once while it is valid to provide replay resistance". 출력이 64비트 미만이면 시도 제한을 SHALL로 요구한다.
  - 3.2.2: 한 계정의 한 인증 수단에서 연속 실패는 100회를 넘기지 않게 그 수단을 비활성화한다(해당 유형에 다른 규정이 없을 때). 실패가 쌓일수록 대기 시간을 늘리는 보조 기법을 예로 든다.
  - 3.2.5: "Authenticators that involve the manual entry of an authenticator output (e.g., out-of-band and OTP authenticators) SHALL NOT be considered phishing-resistant"
- **E-4 Google Authenticator Key URI Format** https://github.com/google/google-authenticator/wiki/Key-Uri-Format
  - "Secret keys may be encoded in QR codes as a URI". `secret`은 필수이고 Base32다. 업계 표준 문서(RFC)가 아니라 한 구현의 형식 문서다.
- **E-5 OWASP Multifactor Authentication Cheat Sheet** https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html
  - TOTP는 서버가 긴 수명의 공유 키를 보관하므로 해시할 수 없고, 키를 얻은 사람은 새 키를 등록할 때까지 유효한 코드를 만들 수 있다.
  - 사용한 코드를 거부하는 것은 "does not stop a real-time phishing proxy that relays the code before the user submits it".
  - 2차 인증 수단의 재설정과 변경 절차는 계정 탈취 경로가 될 수 있다("Resetting MFA", "Changing MFA Factors" 절).
  - 본문은 GitHub의 원본 마크다운을 읽었다.
- **E-6 OWASP QRLJacking** https://owasp.org/www-community/attacks/Qrljacking
  - QR 로그인에서 피해자가 공격자의 QR을 찍게 해 세션을 가로채는 공격이다.

## 공격, 막는 방식, 남는 한계

| 번호 | 공격 | 막는 방식 | 남는 한계와 선택지 | 근거 |
|---|---|---|---|---|
| A1 | 비밀번호 유출, 재사용 | 인증 앱 코드를 두 번째 요소로 요구한다 | 두 요소를 모두 얻으면 통과한다. 대상 계정을 선택해 켜는 구조라면 켜지 않은 계정은 그대로다 | I-2 |
| A2 | 코드 단계 건너뛰기(비밀번호만 통과한 세션으로 다른 화면이나 API 호출) | 코드 통과 전에는 인증된 세션을 만들지 않는다. 화면마다 예외를 넣을 필요가 없이 기본 거부가 적용된다 | 다른 로그인 경로(유지 쿠키, 별도 인증 방식)가 있으면 그 경로도 같은 규칙을 지켜야 한다 | I-2, I-9 |
| A3 | 6자리 코드 추측 | 실패 횟수를 서버에서 세고 잠근다. 비밀번호 잠금과 따로 센다 | 6자리는 시도 제한에 기대는 값이다. 고정 시간 잠금은 시도 횟수가 시간에 비례해 쌓인다. 계정 단위 잠금은 남이 본인을 막는 데 쓸 수 있다. 선택지: 단계적 지연, 계정 단위 총량 상한과 수단 비활성화, 확인한 기기와 처음 보는 기기를 나눠 세기(계정 단위 상한은 남겨야 함) | I-5, E-2, E-3 |
| A4 | 본 코드 다시 쓰기(어깨너머, 로그에 남은 코드) | 통과한 시간 칸 이하는 다시 받지 않는다 | 사용자가 제출하기 전에 가로챈 코드는 막지 못한다. 기록을 메모리에 두면 재기동이나 다중 서버에서 기록이 이어지지 않는다. 선택지: 공유 저장소에 원자적으로 기록 | I-4, E-1, E-5 |
| A5 | 지난 코드의 긴 유효 시간 이용 | 허용 창을 앞뒤 한 칸으로 제한한다 | 동시에 맞는 코드가 3개다. 추측 확률이 그만큼 올라간다. 서버 시각이 어긋나면 정상 코드도 거부한다 | I-3, E-1, E-2 |
| A6 | 서버에서 비밀 키 읽기 | 저장할 때 암호화하고, 파일 권한을 제한하고, 응답과 로그에 싣지 않는다. 읽기에 실패하면 닫힌 쪽으로 동작한다 | 서버는 코드를 계산하려고 키를 복원할 수 있어야 한다. 저장 파일과 복호화 비밀을 함께 얻으면 코드를 만든다. 선택지: HSM이나 KMS, 공개키 방식(패스키) | I-6, I-13, E-1, E-5 |
| A7 | 등록 QR 복제(촬영, 화면 캡처, 기록에 남은 QR) | QR은 등록할 때 한 번만 보여 주고 다시 보기 기능을 두지 않는다. 캐시를 금지하고, 터미널에서는 대체 화면에 띄운다 | QR이 곧 키다. 여러 휴대폰이 찍어도 서버는 구분하지 못한다. 선택지: 유출이 의심되면 키를 폐기하고 다시 발급 | I-6, I-7, E-4 |
| A8 | 비밀번호를 훔친 사람이 자기 휴대폰을 등록 | 관리자 승인과 확인 번호 대조. 승인 전 키는 통하지 않고, 신청은 만료되고 수가 제한된다 | 관리자가 번호를 묻지 않고 승인하면 막지 못한다. 첫 관리자는 승인할 사람이 없어 신뢰를 어디서 시작할지 따로 정해야 한다(부트스트랩). 신청자가 직접 적은 식별자는 본인 증명이 아니다 | I-8, I-12, I-14 |
| A9 | 유지 쿠키로 2차 인증 우회 | 코드 통과 뒤에만 쿠키를 발급하고 이전 쿠키를 거부한다 | 코드를 통과한 기기의 쿠키를 훔치면 코드 없이 로그인한 세션이 생긴다. 선택지: 유지 기능을 끄기, 수명 줄이기, 민감 동작에서 다시 묻기 | I-9 |
| A10 | 열려 있거나 가로챈 세션으로 민감한 기능 실행 | 민감한 화면에서 코드를 다시 묻고 짧게 유지한다. 계정과 사람에 묶는다 | 유효 시간 안에 세션을 가로채면 그대로 쓸 수 있다. 이미 화면에 그려진 내용은 만료 뒤에도 다음 요청 전까지 남는다. 선택지: 변경 동작마다 다시 묻기 | I-10 |
| A11 | 분실하거나 회수한 기기 계속 쓰기 | 키를 지우면 그 키의 세션과 유지 쿠키를 함께 끊는다 | 누가 언제 분실을 알리느냐에 기댄다. 재발급 절차 자체가 공격 경로가 될 수 있다 | I-11, E-5 |
| A12 | 실시간 피싱 중계(가짜 화면에 입력한 코드를 즉시 전달) | **막지 못한다** | 사람이 옮겨 적는 코드는 접속 대상에 묶이지 않는다. 선택지: 패스키(WebAuthn) 같은 피싱 저항 수단 | E-3, E-5 |

탐지 보조: 코드 잠금, 새 등록, 인증 성공을 알림으로 보낸다. 알림은 막는 수단이 아니라 알아차리는 수단이다. [I-5] [I-13]

## 계산 예시 (가상의 설정)

RFC 4226의 식 `Sec = sv/10^Digit`에 s=3(앞뒤 한 칸 허용), Digit=6을 넣습니다. [E-2] 하루 1,000번의 시도를 허용하는 **가상의** 설계라면 하루 성공 확률은 약 0.3%입니다. 30일 누적은 `1 - (1 - 3/10^6)^30000`으로 약 8.6%입니다. 코드가 시간마다 바뀌므로 시도를 독립 시행으로 본 근사값입니다. "몇 번 틀리면 몇 분 잠금"이라는 숫자만 보지 말고, 하루와 한 달의 총 시도 횟수로 바꿔 보라는 교훈에 씁니다.

## 배포와 운영 상태

- 이 노트의 내용은 코드와 문서를 읽은 결과입니다. 운영 서버에서 어느 시점의 코드가 동작하는지는 확인하지 않았습니다.
- A3의 "확인한 기기와 처음 보는 기기를 나눠 세기"와 단계적 잠금은 **선택지로만** 씁니다.

## 인사이트 후보

- QR은 로그인 수단이 아니라 비밀 키를 옮기는 수단이다. 그래서 QR을 다루는 방식이 곧 키를 다루는 방식이다. 근거: I-6, I-7, E-4
- "코드를 맞게 계산한다"는 가장 작은 일이다. 방어의 대부분은 코드 주변의 상태(미인증 세션, 사용한 코드, 실패 횟수, 유지 쿠키, 폐기)에 있다. 근거: I-2, I-4, I-5, I-9, I-11
- 두 번째 요소를 누가 어떻게 등록하느냐가 그 요소의 강도를 정한다. 비밀번호만으로 등록할 수 있으면 두 번째 요소는 비밀번호에 다시 기댄다. 근거: I-8, I-14
- 시도 제한은 추측을 막는 힘과 본인을 막는 위험을 함께 키운다. 근거: I-5, E-2, E-3
- TOTP는 유출된 비밀번호에는 강하지만 실시간 피싱에는 답이 아니다. 무엇을 막지 않는지를 먼저 적어야 다음 선택(패스키)의 이유가 생긴다. 근거: E-3, E-5

## 소주제 이름 후보

- 키 등록 : QR의 정체, 키 저장, QR 복제, 남의 휴대폰 등록 (A6, A7, A8)
- 코드 확인 : 건너뛰기, 추측, 재사용, 허용 창 (A2, A3, A4, A5)
- 로그인 이후 : 유지 쿠키, 민감 화면 재확인, 키 폐기 (A9, A10, A11)
- 피싱 : TOTP가 막지 못하는 것과 패스키 (A12)

A1은 도입부에서 전제로 다룹니다. 소주제를 셋으로 줄이려면 "피싱"을 맺음 절로 옮깁니다.

## 다른 사이트의 운영 방식 (확인일 2026-12-23)

사이트의 공식 문서를 열어 확인했습니다. 인용문 일부는 조회 도구의 요약 모델이 페이지에서 뽑은 것이므로, 본문에 직접 인용하기 전에 원문과 다시 대조합니다.

### 비교표

표의 `미확인`은 "공개 문서에서 확인하지 못함"이라는 뜻입니다. 조사에서 연 문서에 없었다는 뜻이며, 그 사이트에 기능이 없다는 뜻이 아닙니다.
대상의 성격이 다릅니다. 네이버 클라우드는 서브 계정, NHN Cloud는 조직 IAM 계정, AWS는 루트와 IAM 사용자가 대상입니다.

| 사이트 | 1. 등록 (QR, 직접 입력) | 2. 코드 오답 제한 | 3. 통과한 기기 | 4. 휴대폰 분실 | 5. 중요 작업 재확인 | 6. 다른 수단 |
|---|---|---|---|---|---|---|
| GitHub | QR, 설정 키 | 공개 문서에서 확인하지 못함 | 공개 문서에서 확인하지 못함 | 복구 코드, 패스키, 보안 키, 대체 번호, 검증 이메일 절차 | sudo mode, 2시간 | TOTP 강력 권장, 보안 키는 백업, 패스키는 선택 |
| Google | 공개 문서에서 확인하지 못함 (QR은 기기 이전 안내만) | 공개 문서에서 확인하지 못함 | "다시 묻지 않음", 기간 미기재 | 백업 코드 10개 | 민감 작업 전 본인 확인, 7일 규칙 | 패스키 등록 권장 |
| Microsoft (개인) | QR, 코드 직접 입력 | 공개 문서에서 확인하지 못함 | "다시 묻지 않음", 기간 미기재 | 복구 코드(25자리), 다른 인증 수단, 약 한 달 걸릴 수 있음 | 신뢰 기기가 아니면 민감 정보 접근 때 코드 | 패스키가 가장 좋은 방법이라고 안내 |
| AWS | QR, 비밀 키 | 공개 문서에서 확인하지 못함 (여러 번 실패하면 재동기화 안내) | IAM Identity Center만 확인: 기기 신뢰, 로그인 맥락이 바뀌면 다시 | 루트는 이메일과 전화 확인, IAM 사용자는 관리자 | MFA 조건 정책으로 관리자가 설정 | 패스키, 보안 키 권장. 가상 MFA는 임시 |
| Dropbox | QR, 키 직접 입력 | 공개 문서에서 확인하지 못함 | 신뢰 기기, 일괄 해제, 기간 미기재 | 백업 코드 10개, 복구 이메일, 백업 전화, 로그인된 기기 알림 | 2FA를 켤 때 비밀번호 재입력. 그 밖은 미확인 | 패스키, 보안 키의 피싱 방어 설명. 권장 문구 미확인 |
| Cloudflare | QR, 수동 설정 | 공개 문서에서 확인하지 못함 | 공개 문서에서 확인하지 못함 | 백업 코드, 기기 쿠키 확인, 이메일과 결제 확인, 도메인 확인 | 2FA 추가와 백업 코드 생성 전 본인 확인 | 보안 키 여러 개 권장 |
| GitLab | QR, 직접 입력 | GitLab.com: 10회 이상 실패 시 10분 잠금 (OTP 오답 포함) | 공개 문서에서 확인하지 못함 | 복구 코드, SSH, 유료 요금제는 지원 요청. 무료는 지원팀 재설정 불가 | OTP 등록, 2FA 해제 때 현재 비밀번호 | 패스키가 추가되며 기본 2FA 선택지. 권장 문구 미확인 |
| 네이버 클라우드 (서브 계정) | Google OTP 방식 제공. QR, 키 절차는 미확인 | 공개 문서에서 확인하지 못함 (비밀번호 5회 오류 제한만 확인) | 공개 문서에서 확인하지 못함 | 메인 계정 사용자에게 문의 | 공개 문서에서 확인하지 못함 | 패스키 선택 가능. 권장 여부 미확인 |
| NHN Cloud (IAM) | Google OTP 방식 제공. QR, 키 절차는 미확인 | 로그인 실패 5회(기본) 시 2분 잠금. OTP 오답 포함 여부 미확인 | 신뢰 기기는 미확인. 예외 IP는 2차 인증 생략 | 공개 문서에서 확인하지 못함 | 공개 문서에서 확인하지 못함 | 공개 문서에서 확인하지 못함 |
| 코인원 | OTP 신규 발급 종료(2023-08-23). 등록 절차 미확인 | 공개 문서에서 확인하지 못함 | 공개 문서에서 확인하지 못함 | 로그인 화면의 대체 인증(휴대폰 또는 이메일) 후 OTP 자동 해제 | 가상자산 출금 때 OTP에 이메일 인증 추가 | 카카오 간편인증 등록 시 OTP 자동 해지. 권장 문구 미확인 |
| 넥슨 | 자체 OTP(넥슨플레이 앱). 표준 인증 앱 등록 안내는 미확인 | 공개 문서에서 확인하지 못함 | 지정 PC 최대 5대, 기간 미기재 | 보안센터 본인인증 후 해지, 어려우면 고객센터 | 공개 문서에서 확인하지 못함 | 공개 문서에서 확인하지 못함 |
| 카카오 | 안내된 수단은 카카오톡, 전화번호, 비상 이메일. 인증 앱 안내는 미확인 | 공개 문서에서 확인하지 못함 | "이 브라우저에서 2단계 인증 사용 안 함" | 비상 연락용 이메일 | 공개 문서에서 확인하지 못함 | 공개 문서에서 확인하지 못함 |

### 사이트별 출처 (모두 확인일 2026-12-23)

#### GitHub
- https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication
  - "If you can't scan the QR code, click setup key to see a code, the TOTP secret"
  - "We strongly recommend using a time-based one-time password (TOTP) application to configure 2FA"
  - "Otherwise, you will be prompted to perform 2FA in an existing GitHub session on the 28th day." (2FA 설정 뒤의 점검 안내입니다. 신뢰 기기 기간이 아닙니다.)
- https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/sudo-mode : "two-hour session timeout period"
- https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/recovering-your-account-if-you-lose-your-2fa-credentials : "Use one of your recovery codes to automatically regain entry into your account."
- https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/about-two-factor-authentication : "Optionally, you can add a passkey to your account."

#### Google
- https://support.google.com/accounts/answer/185839?hl=en : "Don't ask again on this computer", "Only check this box on devices you regularly use and don't share with anyone else."
- https://support.google.com/accounts/answer/1066447?hl=en : "Consider enrolling in passkeys for your Google Account." 등록 때의 QR, 설정 키 설명은 없었습니다.
- https://support.google.com/accounts/answer/1187538?hl=en : "Enter one of your 8-digit backup codes"
- https://support.google.com/accounts/answer/7162782?hl=en : "Google may not allow you to complete a sensitive action for 7 days." (본인 확인을 못 한 경우입니다.)

#### Microsoft
- https://support.microsoft.com/en-us/authenticator/how-to-add-your-accounts-to-microsoft-authenticator : "If you can't use your camera to scan a QR Code, click I can't scan the bar code on your PC"
- https://support.microsoft.com/en-us/accounts-billing/manage/add-a-trusted-device-to-your-microsoft-account : "you won't need to enter a security code each time you try to access sensitive" "info, like credit card information"
- https://support.microsoft.com/en-us/account-billing/how-to-use-two-step-verification-with-your-microsoft-account-c7910146-672f-01e9-50a0-93b4585e7eb4 : "if you lose your contact method, your password alone won't get you back into your account" (복구에 약 한 달 걸릴 수 있다는 내용은 도구 요약으로 확인했고 원문 문장은 옮기지 못했습니다.)
- https://support.microsoft.com/en-us/account-billing/how-to-get-a-microsoft-account-recovery-code-2acc2f88-e37b-4b44-99d4-b4419f610013 : "A Microsoft account recovery code is a 25-digit code"
- https://support.microsoft.com/en-us/accounts-billing/manage/how-to-help-keep-your-microsoft-account-secure : "A passkey is the best way to sign in to your Microsoft account."

#### AWS
- https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa_enable_virtual.html : "AWS recommends that you use a passkey or security key for MFA to AWS, wherever possible." / "a QR code graphic ... \"secret configuration key\" that is available for manual entry"
- https://docs.aws.amazon.com/IAM/latest/UserGuide/console_sign-in-mfa.html : "If a user cannot sign in to the AWS Management Console after several tries, the user is prompted to synchronize the virtual MFA device."
- https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa_lost-or-broken.html : "IAM users must contact an administrator to deactivate the device."
- https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa_configure-api-require.html : "requiring users to authenticate with multi-factor authentication (MFA) before you allow them to perform particularly sensitive actions."
- https://docs.aws.amazon.com/singlesignon/latest/userguide/mfa-getting-started.html : "If the user's sign-in context changes, IAM Identity Center prompts the user for MFA"

#### Dropbox
- https://help.dropbox.com/account-access/enable-two-step-verification : "Each eight-digit code can be used once to access your Dropbox account in case of emergency." / "Re-enter your password and click Submit." / "Passkeys provide an additional level of security against phishing and SIM swap attacks."
- https://help.dropbox.com/account-access/issues-two-step-verification : "If you use the Dropbox desktop app, then your computer is a trusted device."
- https://help.dropbox.com/accounts-billing/security/issues-two-step-verification : "revoke trusted status from your devices"

#### Cloudflare
- https://developers.cloudflare.com/fundamentals/user-profiles/2fa/index.md : "Before you add a 2FA method or generate backup codes, the dashboard asks you to confirm your identity." / "Cloudflare recommends configuring multiple security keys."
- https://developers.cloudflare.com/fundamentals/user-profiles/account-recovery/index.md : "device-cookie verification", "email and billing verification", "domain verification"
- https://developers.cloudflare.com/fundamentals/user-profiles/login/ : 신뢰 기기, 실패 횟수 설명이 없었습니다.

#### GitLab
- https://docs.gitlab.com/user/profile/account/two_factor_authentication/ : "Scan the code displayed by GitLab with your device's camera" / "Enter the details provided to add the entry manually."
- https://docs.gitlab.com/security/unlock_user/ : "Incorrect one-time password (OTP) or passkey code during a two-factor authentication (2FA) challenge." / "10 or more failed attempts" / "automatically after 10 minutes"
- https://docs.gitlab.com/user/profile/account/two_factor_authentication_troubleshooting/ : "GitLab Support cannot reset 2FA for Free accounts."
- https://docs.gitlab.com/auth/passkeys/ : "passkeys become available as an additional and default 2FA option."

#### 네이버 클라우드
- https://guide.ncloud-docs.com/docs/subaccount-login : "OTP로 설정: Google OTP 인증 앱으로 인증 받는 방식" / "패스키: 사용자의 생체 정보/PIN/보안키 등으로 인증하는 방식" / "비밀번호를 5회 이상 잘못 입력할 경우 해당 서브 계정으로 로그인할 수 없습니다." / "서브 계정 로그인에 필요한 정보를 잊어버린 경우, 메인 계정 사용자에게 문의해 주십시오." (분실 전용 안내가 아니라 일반 안내입니다.)

#### NHN Cloud
- https://docs.nhncloud.com/ko/nhncloud/ko/console-guide/ : 2차 인증 선택지 "설정 안 함", "Google OTP", "이메일/휴대폰" / "정한 횟수만큼 로그인에 실패하면 정한 시간 동안 로그인을 막습니다." / 기본값 5회, 2분 (도구 요약으로 확인) / "2차 인증 없이 로그인할 IP 또는 IP 대역."

#### 코인원
- https://coinone.co.kr/info/notice/2416 : "OTP 인증화면에서 [OTP 인증을 할 수 없나요?] 버튼을 클릭해주세요. 대체 인증을 통해 본인확인이 완료되면 기존에 등록된 OTP는 해제됩니다."
- https://coinone.co.kr/info/notice/1414 : "추가 채널 인증(OTP 인증, GOOGLE OTP인증)을 설정한 고객이 가상자산을 출금할 때 해당하며, OTP 인증 외 이메일 인증을 추가로 진행합니다." (공지 연도는 페이지에서 확인하지 못했습니다. 현행 절차인지 확인이 필요합니다.)
- https://support.coinone.co.kr/support/solutions/articles/31000140770 (계정 잠금 해제) : "코인원에서는 2023.8.23부터 OTP 신규 발급 서비스를 지원하지 않습니다."
- https://support.coinone.co.kr/support/solutions/articles/31000177594 (카카오톡 간편인증) : "'카카오톡 간편인증 등록'시 기존에 등록된 OTP는 자동으로 해지됩니다." (수정일 2025-12-02)

#### 넥슨
- https://cs.nexon.com/helpboard/popuphelpview/18716 : "시리얼 번호는 알파벳 대문자와 숫자로 조합된 12자리 문자입니다." / "화면에 표시된 OTP 인증번호(4자리 숫자)를 넥슨플레이 화면에서 입력"
- https://cs.nexon.com/helpBoard/popuphelpview/10728 : "지정 PC는 최대 5대까지 등록할 수 있으며"
- https://cs.nexon.com/helpBoard/popuphelpview/15090 : "해지 절차에 따라서 계정 및 본인인증을 진행하시면 해지가 완료됩니다." / "본인확인이 완료된 후 고객센터에서 해지해 드릴 수 있습니다."

#### 카카오
- https://cs.kakao.com/helps_html/1073195564?locale=ko : "카카오톡이나 연락처 전화번호로 간편하게 설정할 수 있으며" / "2단계 인증을 설정할 때 등록한 비상 연락용 이메일로도 인증할 수 있습니다."
- https://cs.kakao.com/helps_html/1073195567?locale=ko : "'이 브라우저에서 2단계 인증 사용 안 함'을 선택해 주세요."
- https://talksafety.kakao.com/toolandguide/account/auth : 같은 수단을 안내합니다. OTP 설명은 없었습니다.

### 표에서 읽히는 공통점과 차이

공통점
- 해외 7곳 중 Google을 뺀 6곳은 QR과 직접 입력을 함께 문서에 적었습니다. 국내 5곳에서는 두 절차를 함께 확인한 곳이 없습니다.
- 휴대폰 분실 대비 수단은 일회용 복구(백업) 코드가 흔합니다. GitHub, Google, Microsoft, Dropbox, Cloudflare, GitLab 문서에서 확인했습니다.
- 코드 오답 제한의 수치는 대부분 공개 문서에서 확인하지 못했습니다. 수치를 확인한 곳은 GitLab(10회, 10분)입니다. NHN Cloud(5회, 2분)는 로그인 실패 기준이며 OTP 오답 포함 여부를 확인하지 못했습니다.
- 통과한 기기를 기억하는 곳에서도 유효 기간을 문서에 적은 곳은 확인하지 못했습니다.

차이
- 중요 작업 재확인 방식이 다릅니다. GitHub는 2시간짜리 sudo mode를 둡니다. Google은 민감 작업 전에 본인 확인을 합니다. Cloudflare는 2FA 설정 변경 전에 확인합니다. AWS는 관리자가 MFA 조건 정책을 작성합니다. 코인원은 출금에 이메일 인증을 더합니다.
- 복구 수단을 모두 잃은 경우가 다릅니다. GitLab 무료 계정은 지원팀이 재설정하지 않습니다. AWS IAM 사용자와 네이버 클라우드 서브 계정은 관리자 쪽에 요청합니다. Cloudflare, 코인원, 넥슨은 본인 확인 절차를 둡니다.
- 인증 앱 밖의 수단을 권장하는 강도가 다릅니다. AWS, Google, Microsoft는 패스키(AWS는 보안 키 포함)를 권장합니다. GitHub는 TOTP를 2FA로 강력 권장합니다. 국내 5곳에서는 패스키 권장 문구를 확인하지 못했습니다.

### 열지 못했거나 문서를 찾지 못한 곳

- 업비트: https://support.upbit.com/hc/ko/articles/900006142766 가 HTTP 403을 돌려줬습니다. 표에서 뺐습니다.
- 고팍스: help.gopax.co.kr의 분실 안내 문서와 2FA 폴더가 TLS handshake 오류로 열리지 않았습니다. 표에서 뺐습니다.
- NHN Cloud: /ko/nhncloud/ko/user-guide/ 와 /ko/Security/OTP/ko/api-guide/ 가 오류 페이지로 전환됐습니다. 등록 절차 칸은 비워 뒀습니다.
- 네이버(일반 계정): help.naver.com, nid.naver.com 대상 검색 결과가 없었습니다. 문서를 열지 못했습니다.
- 빗썸, 코빗: 검색 결과에서 OTP 운영 문서를 찾지 못했습니다. 표에서 뺐습니다.
- 토스, 쿠팡: 이번 조사에서 확인하지 않았습니다.

## 초안 방향 (2026-12-23 결정)

- 소주제 이름: 키 등록 | 코드 확인 | 로그인 이후 | 피싱
- 다른 사이트 사례는 표 전체를 싣지 않습니다. 복구, 중요 작업 재확인, 오답 제한에서만 짧게 인용합니다. 인용 문장은 원문 페이지를 직접 열어 대조합니다.
- 코드 추측 방어의 설계 원칙
  - 확인한 브라우저를 표시하는 값은 서버만 아는 비밀 값으로 서명합니다. 사용자가 아는 값으로 서명하면 사용자가 위조할 수 있습니다.
  - 실패는 표시마다 세지 않고 표시를 받은 사람마다 셉니다. 한 사람이 표시를 여러 개 받아도 하나로 합칩니다. 로그인할 때는 누구의 코드를 노린 입력인지 서버가 알 수 없어 공격 대상별로는 셀 수 없습니다.
  - 여러 키를 받는 계정에서는 통과가 실패 기록을 지우지 않게 하고, 일정 시간 실패가 없을 때 지웁니다.
  - 대가: 정상 사용자의 오타가 더 오래 쌓이고, 한 사람이 쓰는 여러 브라우저가 함께 잠길 수 있습니다.

## 미해결 질문

- 인증 앱 호환성은 조사 범위에 넣지 않았습니다. 앱 호환성을 확정하는 문장을 쓰지 않습니다.
- 테스트는 읽기만 했고 이번에 실행하지 않았습니다.
- 실행 환경(시각 동기화, 요청 제한, 알림 전달)은 조사 범위에 넣지 않았습니다.
- 패스키(WebAuthn)의 표준 원문은 이번에 열지 않았습니다. 피싱 저항의 근거는 NIST 문서까지입니다. 패스키의 동작 설명을 길게 쓰려면 verifier가 W3C 명세를 확인해야 합니다.
- NIST 문서의 절 번호는 본문의 상호 참조로 확인했습니다. verifier가 목차 번호를 한 번 더 대조합니다.

## 검증 기록

확인일은 모두 2026-12-23입니다. 외부 문서는 `curl`로 받은 페이지 원문(RFC는 `.txt`, 나머지는 HTML에서 태그를 뗀 본문)에서 문장을 확인했습니다. 조회 도구의 요약은 쓰지 않았습니다.

### 다른 사이트 사례

| 번호 | 본문 진술 | 주소와 문서 제목 | 원문 문장 | 정합성 |
|---|---|---|---|---|
| V-1 | GitLab의 10회 실패, 10분 잠금, OTP 오답 포함 | https://docs.gitlab.com/security/unlock_user/ , "Locked user accounts" | "On GitLab.com or GitLab instances that use account email verification: Accounts with 2FA or external identities (SAML, OAuth) lock after 10 or more failed attempts. These accounts unlock automatically after 10 minutes." / "Incorrect one-time password (OTP) or passkey code during a two-factor authentication (2FA) challenge." | **교정.** 원문은 2FA 또는 외부 인증 계정이라는 조건이 있습니다. 그 밖의 GitLab.com 계정은 24시간 안 3회 실패로 잠깁니다. 본문에 "2FA를 켠 계정"을 넣었습니다 |
| V-2 | GitHub sudo mode, 2시간 | https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/sudo-mode , "Sudo mode" | "GitHub has a two-hour session timeout period before prompting you for authentication again. During this time, any sensitive action that you perform will reset the timer." | 확정. 참고: 이 시간은 민감 작업을 할 때마다 다시 시작합니다. 본문의 연장 없는 인증과 다른 점이며, 본문은 이 차이를 주장하지 않습니다 |
| V-3 | Cloudflare, 2FA 추가와 백업 코드 생성 전 본인 확인 | https://developers.cloudflare.com/fundamentals/user-profiles/2fa/ , "Two-factor authentication" (디렉터리 주소가 canonical) | "Before you add a 2FA method or generate backup codes, the dashboard asks you to confirm your identity." | 확정 |
| V-4 | GitHub, 복구 코드로 다시 들어오기 | https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/recovering-your-account-if-you-lose-your-2fa-credentials , "Recovering your account if you lose your 2FA credentials" | "Use one of your recovery codes to automatically regain entry into your account." | 확정 |
| V-5 | AWS IAM 사용자는 관리자에게 비활성화 요청 | https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa_lost-or-broken.html , "Recover an MFA protected identity in IAM" | "IAM users must contact an administrator to deactivate the device." | 확정. 각주의 문서 제목에 빠진 "in IAM"을 넣었습니다 |
| V-6 | GitLab 무료 계정은 지원팀이 2FA를 재설정하지 않음 | https://docs.gitlab.com/user/profile/account/two_factor_authentication_troubleshooting/ , "Troubleshooting two-factor authentication" | "GitLab Support cannot reset 2FA for Free accounts." | 확정. 해당 절의 대상은 GitLab.com입니다 |

위 "다른 사이트의 운영 방식" 표에서 본문에 쓰지 않은 항목은 이번에 원문 대조를 하지 않았습니다. 본문에 새로 옮기면 그때 대조합니다.

### 표준과 외부 문서

| 번호 | 본문 진술 | 서지와 확인 방법 | 정합성 |
|---|---|---|---|
| V-7 | 지연 허용은 많아야 한 칸, 30초 | D. M'Raihi, S. Machani, M. Pei, J. Rydell, "TOTP: Time-Based One-Time Password Algorithm", RFC 6238, 2011-05, https://www.rfc-editor.org/rfc/rfc6238 5.2절: "We RECOMMEND that at most one time step is allowed as the network delay." | 확정. 권고 대상은 지연(과거 칸)입니다. 본문의 "앞뒤 한 칸"은 작성자의 선택으로 따로 적혀 있습니다 |
| V-8 | 변조에 강한 하드웨어 암호화 권장 | 같은 문서 5.1절: "encrypting them using tamper-resistant hardware encryption and exposing them only when required" | 확정 |
| V-9 | 성공한 코드를 다시 받지 않음 | 같은 문서 5.2절: "The verifier MUST NOT accept the second attempt of the OTP after the successful validation has been issued for the first OTP" | 확정 |
| V-10 | 무차별 대입 탐지, `Sec = sv/10^Digit`, s와 v의 뜻 | D. M'Raihi, M. Bellare, F. Hoornaert, D. Naccache, O. Ranen, "HOTP: An HMAC-Based One-Time Password Algorithm", RFC 4226, 2005-12, https://www.rfc-editor.org/rfc/rfc4226 6절, 7.3절: "the authentication server needs to detect and stop brute force attacks." / "s is the look-ahead synchronization window size" | 확정. 식은 HOTP의 식이며, TOTP의 앞뒤 한 칸에 s=3을 넣는 것은 본문의 적용입니다 |
| V-11 | 계산: 하루 0.3%, 30일 8.6% | 재계산. 3×1000/10^6 = 0.003. 1-(1-0.003)^30 = 8.62%, 1-(1-3×10^-6)^30000 = 8.61% | 확정 |
| V-12 | 일회용 코드는 한 번만, 64비트 미만이면 시도 제한 필수 | NIST SP 800-63B-4, https://pages.nist.gov/800-63-4/sp800-63b.html 3.1.4.2절. 절 번호는 문서 안 상호 참조(3.1.4, 3.1.4.1)와 제목 순서로 확인: "Verifiers SHALL accept a given OTP only once while it is valid" / "SHALL implement a rate-limiting mechanism" | 확정 |
| V-13 | 연속 실패 100회 이내에서 수단 비활성화 | 같은 문서 3.2.2절: "Unless otherwise specified in the description of a given authenticator, the verifier SHALL limit consecutive failed authentication attempts using a specific authenticator on a single subscriber account to no more than 100 by disabling that authenticator." 같은 절에 실패가 쌓일수록 대기 시간을 늘리는 기법도 있습니다 | 확정 |
| V-14 | 직접 입력하는 코드는 피싱 저항 수단이 아님 | 같은 문서 3.2.5절: "Authenticators that involve the manual entry of an authenticator output (e.g., out-of-band and OTP authenticators) SHALL NOT be considered phishing-resistant" | 확정 |
| V-15 | 키는 해시할 수 없음, 재발급 절차의 위험, 코드 거부로는 실시간 중계를 못 막음, 피싱 저항 수단 | OWASP, "Multifactor Authentication Cheat Sheet", https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html : "the seed can't be hashed" / "Processes implemented to allow users to bypass or reset MFA may be exploitable by attackers." / "it does not stop a real-time phishing proxy that relays the code before the user submits it" | 확정 |
| V-16 | QR 로그인의 정의와 QRLJacking | OWASP, "Qrljacking", https://owasp.org/www-community/attacks/Qrljacking (지금은 https://community.owasp.org/attacks/Qrljacking 로 이동). 피해자가 공격자의 QR을 찍어 세션이 탈취된다는 설명을 본문에서 확인 | 확정. 각주 링크는 이동 뒤에도 열립니다 |
| V-17 | `otpauth://totp/` 형식, `secret`이 키 | google/google-authenticator wiki, "Key Uri Format", https://github.com/google/google-authenticator/wiki/Key-Uri-Format : "Secret keys may be encoded in QR codes as a URI" / "REQUIRED: The secret parameter is an arbitrary key value encoded in Base32" | 확정 |
| V-18 | 대체 화면은 닫으면 이전 터미널 내용이 돌아옴 | XTerm Control Sequences, https://invisible-island.net/xterm/ctlseqs/ctlseqs.html 의 모드 1049(대체 화면 버퍼 전환, 일반 화면 복귀) | 확정. xterm 계열 터미널 기준입니다. 이후 본문에서 이 설명을 뺐습니다 |

### 구현 진술

작성자의 비공개 업무 저장소의 기본 브랜치 코드와 그 저장소 이슈 본문을 읽어 대조했습니다. 테스트는 실행하지 않았고, 운영 서버의 동작은 확인하지 않았습니다.

| 번호 | 본문 진술 | 결과 |
|---|---|---|
| V-19 | 미인증 세션, 짧은 대기 시간, 이전 로그인 제거, 통과 뒤 세션 식별자와 CSRF 토큰 교체 | 확정 |
| V-20 | 앞뒤 한 칸, 사용한 시간 칸 거부(사람 단위), 로그인과 민감 화면이 같은 기록 | 확정 |
| V-21 | 실패를 서버에서 세고 일정 시간 거부, 비밀번호 실패와 별도, 잠금 알림 | 확정 |
| V-22 | 등록 응답 한 번, 캐시 금지, 암호화 저장, 소유자만 접근, 읽기 실패 때 닫힘, 터미널 대체 화면 | 확정 |
| V-23 | 관리자 승인과 확인 번호 대조, 알림에 번호 없음, 신청 만료, 신청 수 상한, CSRF 토큰 | **교정.** 승인 문장에 "원칙적으로"를 넣었습니다(첫 관리자 문단과 연결). 나머지는 확정 |
| V-24 | 유지 쿠키는 통과 뒤 발급, 2차 인증 전 쿠키 거부, 키 삭제 때 세션과 유지 쿠키 종료 | 확정 |
| V-25 | 민감 화면의 짧은 유효 시간, 연장 없음, 계정과 키 소유자에 묶임, 재기동 때 사라짐 | 확정 |
| V-26 | 코드 잠금, 새 등록, 인증 성공 알림 | 확정 |
| V-27 | 패스키, 이메일 코드, 메신저 채널 코드를 고르지 않은 이유 | 확정(이슈 본문) |
| V-28 | "처음에는 이 작업을 QR 로그인이라고 불렀습니다" | 작성자의 경험 서술입니다. 저장소 자료로 대조할 대상이 없었습니다 |

"미해결 질문" 가운데 NIST 절 번호 대조는 해소했습니다(V-12~V-14). 패스키의 W3C 명세는 열지 않았고, 본문은 NIST와 OWASP 범위를 넘는 패스키 동작을 설명하지 않습니다. 나머지 항목은 미해소입니다.

## 응집 점검 기록

- 예고 사슬: 이름 {키 등록 | 코드 확인 | 로그인 이후 | 피싱} → 도입부, 소제목 전부 일치. "그래서 무엇을 배웠나"는 맺음 절이라 이름 목록 밖입니다.
- 손본 곳: "코드 확인" 절의 잠금 문단을 GitLab 사례 앞에서 두 문단으로 나눴습니다. 본문 안의 검증 주석 두 곳은 지웠습니다(내용은 V-1, V-23에 있고, 주석은 렌더된 HTML에 남습니다). 표현은 네 곳을 고쳤습니다(지점마다, 한계, 거부됩니다, 이 한계를).
- 손대지 않기로 한 곳:
  - "키 등록"의 화면 키 문단 6문장: 첫 문장이 우산 문장이고 항목이 모두 키 노출 방지라 유지합니다.
  - 확인 번호 문단, 시간 칸 문단, 재사용 거부 문단, 키 폐기 문단: 5문장 안팎의 연쇄가 이어져 유지합니다.
  - 복구 사례 문단: 첫 문장이 우산 문장이고 마지막 두 문장이 고리를 닫아 유지합니다.
  - 재사용 거부의 남는 선택 문단: 기록 위치와 가로챈 코드가 모두 한계라 나누지 않았습니다. 나누면 "이 방어"의 지시 대상이 모호해집니다.
  - 확인한 기기를 나눠 세는 원칙 세 문단: "지킬 원칙"이 우산 문장이라 유지합니다.
- 사람 결정 대기: 없음
