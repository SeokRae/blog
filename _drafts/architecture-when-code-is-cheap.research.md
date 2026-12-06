# 리서치: 코드가 싸지면 아키텍처는 무엇을 지키나

- slug: `architecture-when-code-is-cheap`
- 형식: 독립형. 파울러의 아키텍처 정의가 출발점이고, 정상혁 님 글은 참고 자료로만 씁니다. 그 글에 답하는 형식으로 쓰지 않습니다.
- 내부 근거의 성격: 이 주제는 작성자의 저장소 작업물보다 독서 노트에 근거가 있습니다. 독서 노트는 비공개 Vault에 있으므로 이 노트에는 **책의 서지와 쪽**으로만 적고, 원본 위치는 `architecture-when-code-is-cheap.sources-internal.md`에 따로 두었습니다. 공개 저장소의 근거는 sr-harness의 `dev-architecture` 스킬 하나와 이 블로그 저장소의 계약 테스트입니다.
- 사례: 실제 사례 없이 꾸민 예제(포트와 어댑터 구조)로 씁니다. 사내 자료는 쓰지 않았습니다.
- 가설: AI가 코드 생산 비용을 낮추면, 경계 안의 구현은 다시 만들 수 있는 영역이 된다. 경계(외부 계약, 데이터 스키마, 모듈 인터페이스)와 경계에 걸린 계약 테스트가 보존할 자산이 된다. 아래에는 가설을 지지하는 근거와 약하게 만드는 근거를 함께 모았습니다.

## 평이한 줄거리 후보

업계 용어 없이 쓴 다섯 문장입니다. writer가 도입부 줄거리를 세울 때 출발점으로 씁니다.

1. 오래전 한 저자는 프로그램을 만들 때 "나중에 바꾸기 어려운 결정"을 따로 골라 신경 써야 한다고 썼습니다.
2. 그런데 요즘은 AI가 코드를 빨리 써 주므로, 안쪽 코드는 지우고 다시 써도 비용이 크게 들지 않습니다.
3. 반면 다른 프로그램이 이미 기대고 있는 약속과 몇 년째 쌓인 데이터는 코드를 다시 쓴다고 바뀌지 않으므로, 여전히 바꾸기 어렵습니다.
4. 그래서 약속을 지키는지 자동으로 확인하는 검사를 약속 바로 옆에 두면, 안쪽 코드를 다시 만들어도 그 검사로 판정할 수 있습니다.
5. 다만 검사가 보지 못하는 결정(운영 중에 찾은 설정값, 아무도 약속하지 않았지만 남들이 기대게 된 동작)은 안쪽 코드에만 남아 있어서, 다시 만들면 사라질 수 있습니다.

## 용어와 정의 출처

처음 나오는 용어는 본문에서 한 번만 풀이합니다. 아래는 풀이의 근거입니다.

| 용어 | 정의 | 출처 |
|---|---|---|
| 아키텍처 | 공통 요소 둘: 최상위 분해, 번복하기 어려운 결정 | 파울러, 『엔터프라이즈 애플리케이션 아키텍처 패턴』 들어가며 (아래 근거 A-1) |
| 포트 | 인프라가 할 수 있는 일을 정의한 인터페이스. 도메인 쪽이 정의한다 | 아니시, 『이펙티브 소프트웨어 테스팅』 7.1절 (근거 B-3) |
| 어댑터 | 포트의 구현체. 데이터베이스나 웹 서비스와 통신한다 | 같은 곳 |
| 계약 | 사전 조건, 사후 조건, 불변식으로 클래스가 요구하는 것과 제공하는 것을 적은 약속 | 같은 책 4장 도입과 4.1-4.2절 (근거 C-1) |
| 테스트 오라클 | 테스트 대상 시스템의 올바른 동작과 잘못된 동작을 가르는 절차 | Barr 외, IEEE TSE 2015 (근거 C-4). 번역서에서는 "예언자"로 옮긴 자리가 있다 (근거 C-3) |
| 계약 테스트 | **이 블로그 글에서의 뜻과 업계의 두 용례가 다르다.** 아래 주의 참고 | 근거 C-5, C-6 |
| 암묵적 인터페이스 | 문서로 약속하지 않았지만 사용자가 기대게 된 관찰 가능한 동작 전체 | Hyrum's Law (근거 E-3) |

주의 (계약 테스트의 세 가지 뜻):

- 파울러의 bliki "ContractTest"(2011)는 **테스트 더블이 실제 외부 서비스와 같은 결과를 내는지** 확인하는 테스트를 말합니다. 빌드와 다른 주기로 돌린다고 씁니다.
- 『모던 API 아키텍처 설계 전략』은 **소비자와 생산자 사이의 상호작용 정의(계약)를 생산자가 지키는지** 확인하는 테스트를 말합니다. Pact 같은 도구를 듭니다.
- 이 글의 가설이 말하는 계약 테스트는 **포트 하나에 걸린 테스트 한 벌이 어느 어댑터 구현에도 똑같이 적용되는 것**입니다. writer는 처음 나올 때 이 뜻으로 한정해서 풀이해야 합니다. 업계 용어와 겹친다는 점을 한 줄로 밝히는 것을 권합니다.

## 근거

### A. 출발점: 아키텍처의 정의

- A-1 (내부, 책) 파울러는 아키텍처의 공통 요소를 둘로 정리합니다. 한국어판 원문입니다.
  > "아키텍처"는 아주 많은 사람들이 정의하려고 하지만 의견이 분분한 용어다. 다만 두 가지 공통적 요소가 있는데, 하나는 시스템을 구성 요소로 나누는 최상위 수준의 분해를 의미하며, 다른 하나는 번복하기 어려운 결정을 의미한다.
  - 출처: 마틴 파울러, 『엔터프라이즈 애플리케이션 아키텍처 패턴』, 위키북스, 2015(원서 Addison-Wesley, 2002), 들어가며 "아키텍처" 절. 쪽 번호 미확인. 작성자 독서 노트(OCR 전사본)에서 옮겼으므로 인쇄본 대조가 필요합니다.
- A-2 (내부, 책) 같은 절에서 랄프 존슨을 인용한 뒤 이렇게 씁니다.
  > 또한 결정에 대한 것이기도 한데, 이 결정은 번복하기 어렵다고 인식되므로 개발자들이 되도록 일찍, 그리고 올바르게 내리고 싶어하는 것이라고 했다.
  >
  > 주관성은 이 부분에도 작용한다. 어떤 것이 원래 생각했던 것보다 바꾸기 쉽다면 더 이상 아키텍처에 속하지 않기 때문이다. 아키텍처의 본질은 그것이 무엇이든 중요한 것으로 요약된다.
  - 출처: 위와 같은 절. 쪽 번호 미확인.
- A-3 (외부) 존슨의 원래 메일과 파울러의 해설은 IEEE Software 칼럼에 있습니다. 존슨은 "초기에 내려야 하는 결정"이라는 정의를 이렇게 고칩니다.
  > architecture is the decisions that you wish you could get right early in a project, but that you are not necessarily more likely to get them right than any other.
  - 파울러는 이를 받아 "things that people perceive as hard to change"로 다시 정의합니다.
  - 출처: Martin Fowler, "Who Needs an Architect?", IEEE Software, July/August 2003. <https://martinfowler.com/ieeeSoftware/whoNeedsArchitect.pdf> (PDF 원문 대조함. 학술지 권호와 쪽은 미확인)
- A-4 (외부) **같은 칼럼에 이 글의 논지와 정확히 겹치는 선례가 있습니다.** 데이터베이스 스키마는 바꾸기 어렵다고 여겨졌지만, Pramod Sadalage가 스키마 변경과 데이터 이전을 쉽게 만드는 방법을 고안했습니다.
  > By doing this, he made it so that the database schema was no longer architectural. I see this as an entirely good thing because it let us better handle change.
  >
  > I think that one of an architect's most important tasks is to remove architecture by finding ways to eliminate irreversibility in software designs.
  - 출처: 위 칼럼 PDF 3-4쪽(칼럼 내부 쪽 표기).
- A-5 (외부) 존슨의 두 번째 메일은 반론 재료입니다. 모든 것을 바꾸기 쉽게 만드는 데는 비용이 있다는 말입니다.
  > If you pick any one aspect of software then you can make it easy to change, but we don't know how to make everything easy to change. Making something easy to change makes the overall system a little more complex, and making everything easy to change makes the entire system very complex. Complexity is what makes software hard to change. That, and duplication.
  - 출처: 위 칼럼 PDF 4쪽.
- A-6 (외부) 파울러는 2019년 아키텍처 가이드에서 존슨의 결론을 "무엇이 중요한지 정하고, 그 요소를 좋은 상태로 유지하는 데 힘을 쓰는 것"으로 풀었습니다. 가제의 "무엇을 지키나"와 바로 이어지는 문장입니다.
  > It means that the heart of thinking architecturally about software is to decide what is important, (i.e. what is architectural), and then expend energy on keeping those architectural elements in good condition.
  - 출처: Martin Fowler, "Software Architecture Guide", 2019-08-01. <https://martinfowler.com/architecture/>

### B. 경계: 무엇을 숨기고 무엇을 드러내나

- B-1 (외부) Parnas의 1972년 논문은 "바뀔 가능성이 큰 결정"을 기준으로 모듈을 나누라고 했습니다. 경계 안쪽은 숨긴 결정이고, 인터페이스는 드러낸 가정이라는 구도의 원조입니다.
  > We propose instead that one begins with a list of difficult design decisions or design decisions which are likely to change. Each module is then designed to hide such a decision from the others.
  - 같은 논문에서 두 번째 분해의 모듈을 이렇게 설명합니다. "Its interface or definition was chosen to reveal as little as possible about its inner workings."
  - 출처: D. L. Parnas, "On the Criteria To Be Used in Decomposing Systems into Modules", Communications of the ACM 15(12), 1972, pp. 1053-1058. 인용 문장은 결론 절(1058쪽으로 보이나 PDF 텍스트 추출 기준이라 확인 필요). 원문 사본: <https://www.cse.sc.edu/~mgv/csce590f20/ParnasCriteria.pdf>
- B-2 (내부, 책) 파울러는 계층의 이점으로 "동일한 계층 서비스를 가진 대안 구현으로 계층을 대체할 수 있다"를 들고, 단점으로 "계층은 전체가 완벽하게 캡슐화되지 않는다"를 듭니다. 단점의 예가 경계를 가로지르는 변경입니다.
  > 계층형 엔터프라이즈 애플리케이션에서 볼 수 있는 전형적인 예는 UI에 표시해야 하는 필드가 데이터베이스에도 있어야 하므로 그 사이에 있는 모든 계층에 해당 필드를 추가해야 한다는 것이다.
  - 출처: 『엔터프라이즈 애플리케이션 아키텍처 패턴』 1장 계층화. 쪽 번호 미확인.
- B-3 (내부, 책) 같은 1장에 "무엇이 도메인 논리인지" 가르는 실용 판정법이 있습니다. 경계를 어디에 그을지 정할 때 쓸 수 있습니다.
  > 그래서 필자는 웹 애플리케이션에 명령줄 인터페이스를 추가하는 것과 같이 근본적으로 다른 계층을 애플리케이션에 추가한다고 가정해보곤 한다. 계층을 추가하기 위해 복제해야 하는 기능이 있다면 도메인 논리가 프레젠테이션으로 유출됐다는 신호다.
  - 출처: 같은 장. 쪽 번호 미확인.
- B-4 (내부, 책) 아니시는 포트와 어댑터를 이렇게 정의합니다.
  > **포트**는 인프라가 할 수 있는 일을 정의한 인터페이스다. 애플리케이션은 인터페이스를 통해 다른 대상과 정보를 주고받을 수 있다. 포트는 인프라의 구현과 완전히 분리되어 있다. 반면에 **어댑터**는 인프라에 매우 가까이 있다. 어댑터는 포트의 구현체로서 데이터베이스나 웹 서비스 등과 통신하는 일을 한다.
  - 같은 절은 콕번이 2005년에 이 패턴을 제안했다고 적습니다(콕번 원문은 열어 보지 않았음).
  - 출처: 마우리시오 아니시, 『이펙티브 소프트웨어 테스팅』, 한용재 옮김, 제이펍, 2023, 7.1절 "도메인 코드에서 인프라 코드를 분리하기". 쪽 번호 미확인(독서 노트에 7장 쪽 표기가 없음).
- B-5 (내부, 책) 같은 절의 실용주의 단서입니다. 모든 것에 포트를 만들지 않습니다. A-5와 함께 "무엇을 경계로 볼지"가 판단이라는 근거입니다.
  > 필자는 구현체가 두 개 이상이 되는 포트에 대해서는 인터페이스를 만든다.
  - 출처: 같은 절.
- B-6 (내부, 공개 저장소) 작성자의 개발 하네스는 포트와 어댑터를 체크리스트로 강제합니다. Outbound Port를 "도메인이 외부에 요청하는 계약"이라고 부르고, "Port를 Fake/Mock으로 교체할 수 있어야 한다"를 요구합니다.
  - 출처: `SeokRae/sr-harness` `skills/dev-architecture/SKILL.md:10-22` (blob `da31fa6`, 마지막 변경 커밋 `26db858`. 설치본 0.35.2와 원격 main이 같은 blob임을 확인)
- B-7 (내부, 책) 외부 API의 이름 하나를 바꾸는 것도 경계 변경입니다. `givenName`을 `firstName`으로 바꾸면 openapi-diff가 "API changes broke backward compatibility"를 냅니다. 책은 "잘못된 필드 이름을 바꾸는 것 같은 소소한 버그 수정도 호환성에 문제를 일으킬 수 있다"고 씁니다.
  - 출처: 제임스 고프 외, 『모던 API 아키텍처 설계 전략』, 책만, 2026(원서 Mastering API Architecture, O'Reilly, 2023), 1장 "API 버저닝" 절(책 안의 상호 참조로는 65쪽). 쪽 번호는 인쇄본 확인 필요.

### C. 계약과 오라클

- C-1 (내부, 책) 계약을 바꿀 때 어느 방향이 안전한지 규칙이 있습니다. 경계 변경의 비용이 "변경된 쪽"이 아니라 "의존하는 쪽"에 생긴다는 근거입니다.
  > 변경으로 인한 영향을 파악하는 가장 쉬운 방법은 변경 그 자체를 살펴보거나 변경이 일어난 클래스를 확인하는 게 아니라, 변경된 클래스를 사용하는 다른 모든 클래스(또는 의존성)를 살펴보는 것이다.
  - 정리: 사전 조건을 강화하면 클라이언트가 깨지고, 약화하면 깨지지 않습니다. 사후 조건은 반대입니다.
  - 출처: 『이펙티브 소프트웨어 테스팅』 4.3절 "계약 변경과 리스코프 치환 법칙", 127-129쪽(독서 노트의 쪽 표기 기준).
- C-2 (내부, 책) 계약은 테스트 대상을 정해 줍니다. 4.4절의 둘째 이점입니다.
  > 둘째, 사전 조건, 사후 조건, 불변식은 개발자에게 테스트 대상을 제공한다.
  - 출처: 같은 책 4.4절, 131쪽.
- C-3 (내부, 책) 번역서에 "오라클"이 "예언자"로 옮겨진 자리가 있습니다. 계약(단언문)이 자동화 도구의 오라클 역할을 한다는 문장입니다.
  > 단언문의 또 다른 장점은 퍼징이나 지능적 테스트 과정에서 예언자 역할을 한다는 것이다.
  - 출처: 같은 책 4.4절 NOTE, 132쪽으로 보임(쪽 경계 확인 필요). 원서 표현이 "oracle"인지는 확인하지 못했습니다.
- C-4 (외부) 테스트 오라클의 정의와 "오라클 문제"입니다. 사람이 마지막 오라클로 남는다는 문장은 E-5와 이어집니다.
  > To this end, we need a test oracle, a procedure that distinguishes between the correct and incorrect behaviors of the System Under Test (SUT).
  >
  > When none of these is completely adequate, the final source of test oracle information remains the human, who may be aware of informal specifications, expectations, norms and domain specific information that provide informal oracle guidance.
  - 같은 논문은 "derived test oracle"의 예로 "a previous version of the system"을 듭니다. 이전 구현이 새 구현의 오라클이 될 수 있다는 뜻이고, D-3과 E-4의 근거입니다.
  - 출처: Earl T. Barr, Mark Harman, Phil McMinn, Muzammil Shahbaz, Shin Yoo, "The Oracle Problem in Software Testing: A Survey", IEEE Transactions on Software Engineering 41(5), 2015, pp. 507-525, DOI 10.1109/TSE.2014.2372785. 원문 사본: <https://web.eecs.umich.edu/~weimerw/2018-481/readings/testoracles.pdf> (초록과 1절, 4절 대조함)
- C-5 (외부) 파울러의 ContractTest 정의입니다. 용어 주의의 근거입니다.
  > These check that all the calls against your test doubles return the same results as a call to the external service would.
  - 출처: Martin Fowler, "ContractTest", 2011-01-12. <https://martinfowler.com/bliki/ContractTest.html>
- C-6 (내부, 책) 소비자와 생산자 사이의 계약 테스트입니다. 계약과 스키마를 구분하는 문장이 유용합니다.
  > 계약 테스트와 API 스키마를 준수하는 것과는 다르다는 점이 중요하다. 시스템이 스키마(예: OpenAPI 명세)와 호환성을 갖든 그렇지 않든 계약은 각 당사자 간의 상호작용에 대한 정의이며 예시를 제공한다.
  - 출처: 『모던 API 아키텍처 설계 전략』 2장 계약 테스트 절. 찾아보기 기준 87쪽 부근, 확인 필요.

### D. 가설을 지지하는 근거: 경계 안은 다시 만들 수 있다

- D-1 (외부) 스펙 주도 개발(SDD) 도구의 문서는 코드를 "계속 다시 생성되는 산출물"로 봅니다.
  > The entire development workflow reorganizes around specifications as the central source of truth, with implementation plans and code as the continuously regenerated output.
  - 출처: GitHub spec-kit, `spec-driven.md` (마지막 변경 커밋 `3cfc81f`, 2026-06-23). <https://github.com/github/spec-kit/blob/main/spec-driven.md>
- D-2 (외부) **같은 문서가 구현 전에 계약부터 만들게 합니다.** 파일 생성 순서가 `contracts/` 먼저, 테스트는 "contract → integration → e2e → unit" 순서, 소스는 마지막입니다. 재생성을 전제한 도구조차 경계와 계약 테스트를 먼저 고정한다는 관찰입니다.
  - 출처: 같은 문서 "Test-First Thinking" 절.
- D-3 (외부) Carlini의 C 컴파일러 실험은 구현을 에이전트가 쓰고 사람은 검증 장치를 설계한 사례입니다. 커널 단계에서는 GCC를 "known-good compiler oracle"로 썼습니다. 이미 있는 구현이 오라클이 된 경우입니다.
  > Claude will work autonomously to solve whatever problem I give it. So it's important that the task verifier is nearly perfect, otherwise Claude will solve the wrong problem.
  >
  > The fix was to use GCC as an online known-good compiler oracle to compare against.
  - 출처: Nicholas Carlini, "Building a C compiler with parallel Claudes", Anthropic. <https://www.anthropic.com/research/building-c-compiler> (페이지에서 게시일은 확인하지 못함. 참고 글은 2026년 2월로 적었음)
- D-4 (외부) 파울러 2003년 칼럼의 스키마 사례(A-4)는, 기법이 비용을 낮추면 그 대상이 "아키텍처가 아니게 된다"는 정의상의 귀결입니다. AI가 경계 안 구현의 변경 비용을 낮춘다면 같은 논리로 그 구현은 아키텍처 밖으로 나갑니다. 이것은 작성자의 해석입니다(파울러가 AI를 두고 한 말이 아닙니다).

### E. 가설을 약하게 하는 근거

- E-1 (외부) **재생성은 결정적이지 않습니다.** 같은 입력에서 같은 동작이 나온다는 보장이 없습니다.
  > When I wrote a Fortran function, I could compile it a hundred times, and the result still manifested the exact same bugs. Large Language Models introduce a non-deterministic abstraction, so I can't just store my prompts in git and know that I'll get the same behavior each time.
  - 출처: Martin Fowler, "LLMs bring new nature of abstraction", 2025-06-24. <https://martinfowler.com/articles/2025-nature-abstraction.html>
  - Böckeler는 파일 단위의 낮은 추상화 수준에서도 같은 스펙으로 여러 번 생성할 때 비결정성을 봤다고 씁니다. "Even at this low abstraction level I have seen the non-determinism in action though, when I generated code multiple times from the same spec." 출처: Birgitta Böckeler, "Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl", 2025-10-15. <https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html>
  - 같은 글은 spec-as-source가 MDD와 LLM의 단점을 함께 안을 수 있다고 우려합니다. "I wonder if spec-as-source, and even spec-anchoring, might end up with the downsides of both MDD and LLMs: Inflexibility and non-determinism."
- E-2 (외부) **재생성이 기존 기능을 깨는 일이 실제로 잦았습니다.** Carlini 실험에서 "New features and bugfixes frequently broke existing functionality." 대응으로 CI를 만들어 "new commits can't break existing code"가 되게 했습니다. 지지 근거로도 읽힙니다(경계에 걸린 회귀 테스트가 판정 기준이 됨). 다만 오라클이 있어도 재생성 자체가 공짜로 수렴하지 않는다는 근거이기도 합니다.
  - 출처: D-3과 같은 글.
- E-3 (외부) **경계는 명시한 계약보다 넓습니다.** 사용자가 많으면 관찰 가능한 동작 전부가 사실상의 계약이 됩니다. 구현을 다시 만들면 계약 테스트는 통과해도 암묵적 인터페이스가 깨질 수 있습니다.
  > With a sufficient number of users of an API, it does not matter what you promise in the contract: all observable behaviors of your system will be depended on by somebody.
  - 같은 글은 성능을 예로 듭니다. "an interface may make no guarantees about performance, yet consumers often come to expect a certain level of performance from its implementation." 그리고 "widespread, comprehensive, and automated testing can detect these new expectations but not ameliorate them."
  - 출처: Hyrum Wright, "Hyrum's Law". <https://www.hyrumslaw.com/>
- E-4 (외부) **경계 안에도 운영에서 찾은 결정이 남습니다.** 참고 글은 SQL 인덱스 hint와 외부 API 타임아웃, 재시도 값을 예로 듭니다.
  > 외부 API를 호출할 때의 타임아웃과 재시도 설정도 비슷합니다. 결제 대행사 API의 타임아웃을 3초로, 재시도를 1회로 설정한 값은 장애를 겪으며 찾아낸 결과일 수 있습니다. 스펙에 이 값을 명시하지 않으면 재생성한 코드가 라이브러리의 기본값이나 다른 값을 사용할 수 있습니다.
  >
  > 그리고 앞에서 본 인덱스 hint나 타임아웃 값처럼 테스트가 검사하지 않는 결정은 테스트만으로 되살릴 수 없습니다.
  - 이전 구현을 오라클로 삼아 테스트를 다시 만들면 버그도 정답으로 고정된다는 지적도 있습니다. "그러나 그렇게 만든 테스트는 운영에서 한 번도 실행되지 않은 조합의 결과와 아직 발견되지 않은 버그까지 맞는 결과로 고정합니다."
  - 출처: 정상혁, 「코드와 소프트웨어의 가치와 비용이 0원에 가까워진다는 주장에 대하여」, 2026-12-05. <https://blog.benelog.net/value-and-cost-of-code-and-software> ("구현 세부 사항을 담은 자연어 명세의 길이" 절, "테스트 코드의 가치" 절)
- E-5 (외부) **AI가 기대 결과까지 쓰면 자기 해석만 검증합니다.** 오라클을 누가 정하느냐의 문제입니다. C-4의 "the final source of test oracle information remains the human"과 같은 방향입니다.
  > 그런데 코드를 생성한 AI가 같은 스펙 해석으로 기대 결과까지 작성하면, 테스트는 그 해석이 맞는지가 아니라 코드가 그 해석을 따랐는지만 확인합니다.
  - 출처: 위 참고 글, "검증 비용" 절.
- E-6 (외부) **경계 자체도 AI가 바꿀 수 있다는 반론.** 이 반론을 직접 다룬 1차 자료는 찾지 못했습니다. 대신 A-4(Sadalage의 스키마 이전 기법)가 "도구가 경계 변경 비용을 낮추면 경계도 아키텍처에서 빠진다"는 선례입니다. 반면 C-1과 B-7은 경계 변경의 비용이 코드 작성이 아니라 **의존하는 쪽**(다른 팀의 클라이언트, 외부 소비자, 이미 저장된 데이터)에서 생긴다는 근거입니다. AI가 내 코드는 다시 써 줘도, 내가 통제하지 않는 소비자의 코드와 몇 년치 데이터는 다시 쓰지 못합니다. 이 구분은 작성자의 해석이고 외부 출처로 확인한 주장이 아닙니다.
  - 참고: 파울러 PoEAA 들어가며는 엔터프라이즈 데이터가 "데이터를 생성하는 데 이용한 하드웨어나 운영체제, 컴파일러보다 데이터가 오랫동안 유지된다"고 씁니다(같은 책 들어가며 "엔터프라이즈 애플리케이션" 절).
- E-7 (외부) **스펙이 짧아진 만큼 결정은 다른 보관 파일로 옮겨 갈 뿐입니다.** 참고 글은 스펙이 "설정 파일의 값"을 가리키게 하면 그 설정 파일은 다시 생성하지 않고 보관하는 산출물이라고 씁니다. "스펙이 짧아진 만큼의 결정은 사라진 것이 아니라 보관하는 다른 파일로 옮겨 갔습니다." 이 글의 논지로 옮기면, 경계 안의 결정 중 일부는 설정이라는 별도 경계로 끌어내야 보존된다는 근거입니다.
  - 출처: 위 참고 글, "구현 세부 사항을 담은 자연어 명세의 길이" 절.
- E-8 (내부, 책) **테스트 스위트가 볼 수 없는 범위가 있습니다.** 통합 테스트용 상호작용 기록은 "어느 한 시점의 스냅샷"이고 변화에 따라 수정되지 않는다고 씁니다(『모던 API 아키텍처 설계 전략』 2장 표, 쪽 미확인). 이 블로그의 테스트 기준 1편도 HTML 계약 테스트가 모두 통과하는 동안 한국어 검색이 0건이었던 일을 다뤘습니다(후보 인용, 아래 "이전 글" 참고).

### 참고 글에서 이어받은 지점 (원문 확인 결과)

브리프가 이어받을 수 있다고 한 네 대목을 원문에서 확인했습니다. 이 글은 응답 형식이 아니므로, 본문에서는 필요한 한두 곳만 각주로 인용하는 것을 권합니다.

| 브리프의 요약 | 원문 확인 | 원문 위치 |
|---|---|---|
| 자연어 스펙에는 모듈 경계가 없어 증분 재생성이 어렵다 | 확인. "자연어 스펙은 소스 코드의 패키지, 클래스, 함수와 같은 경계를 강제하지 않기 때문에 고친 부분의 영향 범위를 면밀하게 파악하는 최적화를 하기에도 한계가 있습니다." | "코드를 재생성하는 비용" 절 |
| 코드 가치의 무게가 구현 코드에서 테스트 코드로 옮겨 간다 | 확인. "그렇다면 코드의 가치는 0원이 되는 것이 아니라 구현 코드에서 테스트 코드로 비중이 옮겨 가는 것이라고 생각합니다." | "테스트 코드의 가치" 절 |
| 스펙에 담기지 않는 구현 세부(타임아웃, 인덱스 hint) | 확인. E-4 인용 | "구현 세부 사항을 담은 자연어 명세의 길이" 절 |
| AI가 기대 결과까지 쓰면 자기 해석만 검증한다 | 확인. E-5 인용 | "검증 비용" 절 |

참고 글이 인용한 외부 자료 중 이 노트에서 원 출처를 열어 대조한 것: Fowler "LLMs bring new nature of abstraction"(E-1), Böckeler SDD 글(E-1), Carlini C 컴파일러 글(D-3, E-2), spec-kit 문서(D-1, D-2), Fowler "Fragments: January 8"의 Kent Beck 인용(아래 미사용 근거). Fowler의 MDA bliki(2004, 2008)는 열지 않았습니다. 이 글에서 쓸 계획이 없기 때문입니다.

- (외부, 미사용 근거) Kent Beck 인용: "This encodes the (to me bizarre) assumption that you aren't going to learn anything during implementation that would change the specification." 출처: Martin Fowler, "Fragments: January 8", 2026. <https://martinfowler.com/fragments/2026-01-08.html> 쓸 경우 "구현하며 배운 것이 경계 안 결정으로 남는다"(인사이트 4)의 보조 근거가 됩니다.

**참고 글과 이 글의 차이(독립형 유지를 위한 메모):** 참고 글의 축은 "코드의 가치와 비용"이고 결론은 "가치의 비중이 구현에서 테스트로 옮겨 간다"입니다. 이 글의 축은 "아키텍처의 정의"이고 질문은 "바꾸기 쉬워진 것은 아키텍처에서 빠진다면, 무엇이 남는가"입니다. 참고 글이 다루지 않은 재료는 존슨과 파울러의 정의(A-1~A-6), Parnas의 정보 은닉(B-1), 계약 변경의 방향 규칙(C-1), Hyrum's Law(E-3), 오라클의 정의(C-4), spec-kit의 계약 우선 순서(D-2)입니다. writer는 이 재료로 뼈대를 세우고 참고 글은 E-4, E-5 자리에서만 쓰는 것을 권합니다.

## 인사이트 후보

판단이 갈리는 지점(무엇을 경계로 볼지, 무엇을 재생성에 맡길지)을 앞에 두었습니다.

1. **"바꾸기 어렵다"의 비용은 누가 치르는지로 갈립니다.** 구현 안쪽을 바꾸는 비용은 코드를 쓰는 사람이 치르고, AI가 이 비용을 낮춥니다. 경계를 바꾸는 비용은 의존하는 쪽(소비자의 코드, 저장된 데이터)이 치르고, 내 쪽의 코드 생산 비용이 낮아져도 그대로입니다. 근거: A-2, A-4, B-7, C-1, E-6.
   - 독자가 가져갈 것: 어떤 결정이 아키텍처인지 판단할 때 "고치기 어려운가" 대신 "고치면 누가 따라 고쳐야 하는가"를 물으면 경계가 보입니다.
2. **경계의 범위는 명시한 계약이 아니라 남들이 관찰하는 동작 전체입니다.** 포트의 메서드 시그니처만 경계로 보면, 다시 만든 어댑터가 계약 테스트를 통과하고도 응답 순서나 응답 시간에 기대던 소비자를 깨뜨릴 수 있습니다. 근거: E-3, B-2.
   - 독자가 가져갈 것: 경계를 그을 때 "무엇을 약속했나"와 함께 "남이 무엇에 기대고 있나"를 목록으로 적어야 합니다. 기대고 있는 것을 계약 테스트로 끌어올리거나, 깨질 수 있다고 알려야 합니다.
3. **계약 테스트는 경계에 박힌 오라클이라서, 구현을 다시 만들어도 판정 기준이 남습니다.** 포트 하나에 테스트 한 벌을 걸면, 가짜 어댑터와 기존 어댑터와 다시 만든 어댑터가 같은 기준으로 판정됩니다. spec-kit조차 `contracts/`와 계약 테스트를 소스보다 먼저 만들게 합니다. 근거: C-2, C-4, D-2, D-3, B-6.
   - 독자가 가져갈 것: AI에게 구현을 맡길 범위는 "그 범위를 판정할 오라클이 경계에 있는가"로 정합니다. 오라클이 없으면 재생성이 아니라 새로 짜는 것입니다.
4. **오라클의 기대값은 AI가 아니라 결정한 사람이 정해야 합니다.** 같은 해석으로 코드와 기대값을 함께 쓰면 테스트는 해석이 아니라 일관성만 확인합니다. 이전 구현을 오라클로 쓰면 버그도 정답이 됩니다. 근거: C-4(사람이 마지막 오라클), E-5, E-4.
   - 독자가 가져갈 것: 계약 테스트의 기대값 줄에는 "누가 이 값을 정했나"를 남기고, 그 줄은 재생성 대상에서 뺍니다.
5. **경계 안에도 운영에서 찾은 결정이 남고, 그 결정은 계약 테스트로 끌어올리거나 설정이라는 별도 경계로 빼야 보존됩니다.** 타임아웃 값, 재시도 횟수, 쿼리 힌트는 어댑터 안에 있지만 장애를 겪으며 정한 값입니다. 다시 만들면 기본값으로 돌아갑니다. 근거: E-4, E-7, 이 블로그 timeout 편의 "규칙을 상수 사이의 부등식으로 적어 둬야 합니다".
   - 독자가 가져갈 것: 구현을 다시 만들기 전에 "이 코드에서 운영이 정한 값은 무엇인가"를 먼저 뽑아 테스트나 설정으로 옮깁니다. 못 옮긴 것은 재생성 대상이 아닙니다.
6. **모든 것을 다시 만들 수 있게 하려는 설계는 그 자체로 비용입니다.** 존슨은 모든 것을 바꾸기 쉽게 하면 시스템 전체가 복잡해진다고 했고, 아니시는 구현이 둘 이상인 포트에만 인터페이스를 만든다고 했습니다. 근거: A-5, B-5.
   - 독자가 가져갈 것: 재생성을 위해 포트를 늘리기 전에, 그 자리를 실제로 다시 만들 일이 있는지 묻습니다.

다시 한다면 바꿀 것 (작성자 경험으로 채울 칸): 이 주제는 꾸민 예제로 쓰므로 작성자의 "다시 한다면"은 노트에 없습니다. writer나 사용자가 맺음말에서 채울 수 있습니다.

## 꾸민 예제 설계 제안 (포트와 어댑터)

실제 서비스명, 사내 코드 없이 쓸 수 있는 작은 구조입니다. 참고 글이 할인 계산을 예로 썼으므로 겹치지 않는 소재를 골랐습니다.

- 유스케이스: 주문 확정. 배송 견적을 받아 주문에 붙이고 저장합니다.
- 포트 두 개:
  - `ShippingQuotePort`: 배송사에 견적을 묻는 outbound 포트. 사전 조건(무게 > 0), 사후 조건(금액 ≥ 0, 통화 코드 있음)을 계약으로 둡니다.
  - `OrderRepository`: 주문 저장 포트. 뒤에 몇 년치 주문 데이터가 쌓인 테이블이 있습니다.
- 어댑터: `FakeShippingQuote`(테스트용), `HttpShippingQuoteAdapter`(실제 HTTP 호출, 타임아웃 2초와 재시도 1회가 들어 있음).
- 계약 테스트: `ShippingQuotePortContract`라는 추상 테스트 한 벌을 두 어댑터가 상속해 똑같이 통과합니다.
- 보여 줄 장면 네 개:
  1. AI에게 `HttpShippingQuoteAdapter`를 다시 만들게 하고 계약 테스트로 판정합니다. 통과합니다(인사이트 3).
  2. 다시 만든 어댑터의 타임아웃이 라이브러리 기본값으로 돌아가 있습니다. 계약 테스트는 이를 보지 못합니다(인사이트 5).
  3. 주문 화면이 견적 목록의 "가장 싼 것이 맨 앞" 순서에 기대고 있었는데, 계약에는 순서가 없었습니다. 다시 만든 어댑터는 순서를 바꿉니다(인사이트 2).
  4. `orders` 테이블의 컬럼 이름을 바꾸는 것은 AI가 코드 수정은 금방 해 줘도 저장된 데이터 이전과 다른 소비자 조율이 남습니다(인사이트 1).
- 숫자(타임아웃 2초 등)는 꾸민 값임을 본문에서 밝힙니다.

## 소주제 이름 후보

writer가 도입부 예고와 소제목에 이 표기를 그대로 씁니다.

- **번복하기 어려운 결정** : 인사이트 1, 6. 파울러 정의에서 출발해 "바꾸기 쉬워진 것은 아키텍처에서 빠진다"는 귀결과 경계 변경 비용이 누구에게 생기는지를 다룹니다. 반론(경계도 AI가 바꿀 수 있다)도 여기서 다룹니다.
- **경계에 박힌 오라클** : 인사이트 3, 4. 계약 테스트가 재생성의 판정 기준이 되는 구조와, 그 기대값을 누가 정해야 하는지를 다룹니다. "오라클"은 이 소제목이 처음 나오기 전에 풀이해야 합니다.
- **코드에만 남은 결정** : 인사이트 2, 5. 계약 테스트가 보지 못하는 것(암묵적 인터페이스, 운영에서 찾은 값)과 그것을 경계로 끌어올리는 방법을 다룹니다.

묶이지 않은 후보: 없음. 인사이트 6은 첫 소주제의 반론 문단으로 흡수했습니다.

### 소주제별 정적 그림 후보

| 소주제 | 보여 줄 관계 | 형태 제안 |
|---|---|---|
| 번복하기 어려운 결정 | 변경 비용이 "코드를 쓰는 비용"과 "의존하는 쪽이 따라 바꾸는 비용"으로 나뉘고, AI는 앞쪽만 줄인다 | 육각형 한 개. 안쪽 구현은 옅은 색(다시 만들 수 있음), 경계선은 굵게. 경계 밖에 소비자 두 개와 데이터 저장소를 두고, 화살표에 "따라 바꿔야 함"을 단다 |
| 경계에 박힌 오라클 | 포트 하나에 걸린 계약 테스트 한 벌이 세 어댑터(가짜, 기존, 다시 만든 것)를 같은 기준으로 판정한다. 기대값은 사람이 정한다 | 왼쪽에 계약 테스트 상자 하나, 오른쪽에 어댑터 세 개, 같은 화살표 세 줄. 계약 테스트 상자 위에 "기대값: 결정한 사람" 라벨 |
| 코드에만 남은 결정 | 명시한 계약 < 계약 테스트가 보는 범위 < 소비자가 실제로 기대는 범위(암묵적 인터페이스). 운영에서 찾은 값은 가장 바깥 띠에만 있다 | 동심원 세 겹. 안쪽부터 "명시한 계약", "계약 테스트가 판정하는 것", "남이 기대는 동작". 바깥 띠에 타임아웃, 응답 순서, 응답 시간을 점으로 찍는다 |

## 이전 글 인용 후보 (한 곳 이하)

- 1순위: 「중첩 호출의 timeout, 누가 먼저 끊을지 정하기」(`_posts/2026-11-28-timeout-budget-who-cuts-first.md`). "코드에만 남은 결정" 소주제에서 쓸 수 있습니다. 그 글은 서버 하나의 설정값처럼 보이는 timeout이 사실은 노드 사이의 관계였고, 그래서 "규칙을 상수 사이의 부등식으로 적어 둬야 합니다"(`## 무엇을 배웠나` 절, 313줄)라고 결론 냈습니다. 경계 안에 있는 값이 경계 결정이었다는 사례라서 인사이트 2와 5를 함께 받칩니다.
- 대안: 「가장 비싼 테스트가 가장 적게 검증하고 있었다」(`_posts/2026-08-11-test-standards-1-what-to-test.md`)의 "테스트 스위트의 경계가 곧 그 스위트가 볼 수 없는 결함의 범위입니다." "경계에 박힌 오라클"에서 오라클의 한계를 말할 때 쓸 수 있습니다.
- 둘 중 하나만 씁니다. 작성자의 판단이 필요합니다.
- 쓰지 않기를 권하는 내부 근거: 이 블로그의 `CLAUDE.md:26`("이 계약들은 `test/site_output_test.rb`에 잠겨 있다")은 테마를 바꿔도 계약 테스트가 남은 실제 사례입니다. 다만 브리프가 실제 사례 없이 쓰기로 했고, 이전 글 인용 한도와도 겹칩니다.

## 미해결 질문

- (verifier) PoEAA 한국어판의 정의 문장(A-1, A-2)과 계층화 인용(B-2, B-3)은 OCR 전사본에서 옮겼습니다. 인쇄본과 글자 대조, 그리고 쪽 번호가 필요합니다. 한국어판 서지(위키북스, 2015, ISBN 9791158390174)는 Goodreads 목록으로만 확인했고, 옮긴이 이름은 확인하지 못했습니다.
  - → 일부 해소(검증 기록 V-1~V-3). 서지는 알라딘에서 최민석 옮김, 2015-10-27, ISBN 9791158390174로 확인했습니다. 본문이 쓰는 A-1, A-2, 엔터프라이즈 데이터 문장은 전사본과 글자가 같습니다. 인쇄본 대조와 쪽 번호는 2차 검증에서 해소했습니다(10쪽, 11쪽, 12쪽). B-2, B-3은 본문에 쓰지 않아 보지 않았습니다.
- (verifier) PoEAA 원서의 해당 문장("if you find that something is easier to change than you once thought, then it's no longer architectural"로 기억하지만 원서로 확인하지 않음). 영어 원문을 병기할 경우에만 필요합니다.
  - → 미해소. 본문이 영어 원문을 병기하지 않아 확인하지 않았습니다.
- (verifier) 『이펙티브 소프트웨어 테스팅』 7장 인용(B-4, B-5)의 쪽 번호. 4장 쪽 번호(127-132쪽)는 독서 노트의 쪽 표기를 따랐으나 쪽 경계에 걸친 문장(C-3)은 확인이 필요합니다. C-3의 원서 단어가 "oracle"인지도 확인이 필요합니다.
  - → 일부 해소(V-7~V-9). 4장은 전사본의 쪽 꼬리말로 대조했습니다. C-1 인용은 127쪽, C-2는 131쪽, C-3 NOTE는 132쪽입니다. 7장 쪽 번호는 2차 검증에서 스캔 PDF로 해소했습니다(B-4는 214쪽, B-5는 221쪽). C-3의 원서 단어도 **미해소**이고, 본문에 쓰지 않았습니다.
- (verifier) "Who Needs an Architect?"의 IEEE Software 권호와 쪽. PDF는 칼럼 내부 쪽(2-4)만 보입니다.
  - → 해소(V-4). Crossref 기준 20권 5호, 11-13쪽, DOI 10.1109/MS.2003.1231144. PDF 꼬리말의 "July/August 2003"과 다릅니다.
- (verifier) Parnas 인용 문장의 쪽(1058쪽으로 보임).
  - → 미해소. 본문이 Parnas를 인용하지 않아 확인하지 않았습니다.
- (verifier) 『모던 API 아키텍처 설계 전략』의 쪽 번호(B-7, C-6, E-8). 출판사는 저작권 면 기준 책만(Onlybook), 2026으로 보이나 출간 연도를 다시 확인해야 합니다.
  - → 일부 해소(V-10, V-11). B-7은 목차 기준 65-68쪽, C-6은 87-94쪽(계약 테스트 절 범위), 연도는 저작권 면의 한국어판 © 2026과 원서 © 2023으로 확인했습니다. 옮긴이는 장현희입니다. E-8은 본문에 쓰지 않아 보지 않았습니다(미해소).
- (writer, 확인 필요) 콕번의 헥사고날 아키텍처 원문은 열지 않았습니다. 본문에서 콕번을 직접 인용하지 말고, 아니시의 서술("2005년에 ... 제안했다")로만 언급하기를 권합니다.
- (writer) Carlini 글의 게시일은 페이지에서 확인하지 못했습니다. 참고 글은 2026년 2월로 적었고, 페이지 제목은 "Building a C compiler with parallel Claudes"였습니다(참고 글 표기 "with a team of parallel Claudes"와 다름).
  - → 해소(V-15). 게시일은 2026-02-05입니다. 본문 제목(h1)은 "with a team of parallel Claudes"이고, HTML title 태그만 "with parallel Claudes"입니다.
- (작성자 판단) "경계도 AI가 바꿀 수 있다"는 반론(E-6)을 직접 다룬 1차 자료를 찾지 못했습니다. 본문에서 이 반론에 답하는 부분은 작성자의 해석으로 밝혀야 합니다. 특히 "내가 통제하는 소비자만 있으면 경계도 다시 만들 수 있다"(모노레포 안의 내부 인터페이스)는 예외를 인정할지 정해야 합니다. 인정하면 결론이 "경계"가 아니라 "내가 통제하지 않는 쪽과 맞닿은 경계"로 좁아집니다.
- (작성자 판단) 계약 테스트의 뜻이 업계 두 용례(C-5, C-6)와 다릅니다. 본문에서 "포트 계약 테스트"처럼 다른 이름을 쓸지, "계약 테스트"를 쓰고 처음에 한정할지 정해야 합니다. 소주제 이름 "경계에 박힌 오라클"은 어느 쪽이든 쓸 수 있게 지었습니다.

## 검증 기록

검증일 2026-12-06, blog-verifier. 결과는 확정, 오류 교정, 확인 불가 셋 중 하나입니다. "전사본"은 작성자의 비공개 독서 노트(책 PDF를 OCR로 옮긴 것)를 가리킵니다. "스캔 PDF"는 작성자가 보유한 책 스캔본입니다. 1차 검증 때는 내려받지 않은 상태라 열지 못했습니다. 사용자가 내려받기로 정한 뒤 2차 검증에서 PoEAA와 『이펙티브 소프트웨어 테스팅』 두 권을 열었습니다. 쪽 번호는 인쇄 쪽(쪽 꼬리말) 기준입니다. 이 PDF의 텍스트 층은 OCR 품질이 낮아서, 글자 대조는 쪽 이미지를 렌더링해 눈으로 했습니다.

- **V-1 PoEAA 아키텍처 정의 인용 (본문 22줄, 각주 `poeaa`)** | 확정 (1차 때 쪽 확인 불가였으나 2차에 해소)
  - 서지/출처: 마틴 파울러, 『엔터프라이즈 애플리케이션 아키텍처 패턴』, 최민석 옮김, 위키북스, 2015-10-27, ISBN 9791158390174 (원서 *Patterns of Enterprise Application Architecture*, Addison-Wesley, 2002), 들어가며 "아키텍처" 절
  - 확인 방법: 1차는 전사본의 들어가며 "아키텍처" 절과 글자 대조(일치). 서지는 알라딘 상품 페이지(`https://www.aladin.co.kr/shop/wproduct.aspx?ISBN=9791158390174`)의 지은이, 옮긴이, 출간일, ISBN 항목. 2차는 스캔 PDF의 들어가며 첫 쪽 이미지와 글자 대조(일치). 들어가며 첫 쪽에는 쪽 번호가 인쇄되지 않았다. 그래서 책 목차의 "아키텍처 10"과 다음 쪽 꼬리말 "들어가며 11"로 10쪽임을 정했다
  - 본문 대비 정합성: 인용은 인쇄본과 같다. 인쇄본은 "아키텍처"를 둥근 따옴표(“ ”)로 감싸고, 초안은 곧은 따옴표를 쓴다. 문장 부호 표기 차이이고 글자는 같다. 각주에 옮긴이와 쪽(10-11쪽, V-2 포함)을 넣었다
- **V-2 PoEAA 존슨 관련 "주관성은 이 부분에도 작용한다" 인용 (본문 24-26줄)** | 확정 (2차에 쪽 해소)
  - 서지/출처: V-1과 같은 절
  - 확인 방법: 1차는 전사본 대조. 2차는 스캔 PDF 11쪽(꼬리말 "들어가며 11") 이미지와 글자 대조(일치)
  - 본문 대비 정합성: 정확하다. 인쇄본에서 이 두 문장은 별도 문단이 아니다. 랄프 존슨의 메일링 리스트 글을 소개하는 문단 끝에 이어진다. 그래서 "랄프 존슨의 말을 받아"도 맞다. 블록 인용이 문단 중간에서 시작하지만 앞부분을 잘라 낸 것이라 뜻은 바뀌지 않는다
- **V-3 PoEAA 엔터프라이즈 데이터 인용 (본문 115줄, 각주 `poeaa-data`)** | 확정 (2차에 쪽 해소)
  - 서지/출처: 같은 책 들어가며 "엔터프라이즈 애플리케이션" 절, 12쪽(절은 11쪽에서 시작)
  - 확인 방법: 1차는 전사본 대조. 2차는 스캔 PDF 12쪽(머리말 "12 들어가며") 이미지와 글자 대조. "또한 데이터를 생성하는 데 이용한 하드웨어나 운영체제, 컴파일러보다 데이터가 오랫동안 유지된다."
  - 본문 대비 정합성: 정확하다
- **V-4 "Who Needs an Architect?" 서지 (각주 `ieee`)** | 오류 교정
  - 서지/출처: Martin Fowler, "Design - Who Needs an Architect?", *IEEE Software* 20(5), 2003, pp. 11-13, DOI 10.1109/MS.2003.1231144. 저자 사본 <https://martinfowler.com/ieeeSoftware/whoNeedsArchitect.pdf>
  - 확인 방법: Crossref API `https://api.crossref.org/works/10.1109/MS.2003.1231144` (volume 20, issue 5, page 11-13, published-print 2003-09). 같은 API로 파울러의 2003년 IEEE Software 기고 네 편을 나열해 대조했다. dblp는 봇 차단으로 열지 못했다
  - 본문 대비 정합성: 초안 각주는 PDF 꼬리말을 따라 "July/August 2003"이었다. Crossref의 발행 호는 9/10월호인 20권 5호다. 각주를 Crossref 기준으로 고쳤다. 본문의 "2003년 IEEE Software 칼럼"은 그대로 맞다
- **V-5 Sadalage 스키마 사례와 두 인용 (본문 30-38줄)** | 확정, 생략 표시 교정
  - 서지/출처: V-4와 같은 칼럼, PDF 3-4쪽(칼럼 내부 쪽)
  - 확인 방법: PDF를 pdftotext로 추출해 대조. "the database administrator, Pramod Sadalage, devised a system that let us change the database schema (and migrate the data) easily", 이어서 인용 두 문단이 글자 그대로 있다
  - 본문 대비 정합성: 서술과 인용 글자는 정확하다. 다만 둘째 인용("I think that one of an architect's...")은 원문에서 바로 이어지지 않는다. 사이에 Zaninotto의 XP 2002 발표를 소개하는 문단이 있고, 이 문장은 그 문단의 끝 문장이다. 초안은 두 문단을 생략 표시 없이 한 블록 인용에 붙여 연속된 글처럼 보였으므로, 두 문단 사이에 `(…)` 줄을 넣었다
- **V-6 존슨의 두 번째 메일 인용과 "파울러에게 보낸 메일" (본문 117-119줄)** | 확정
  - 서지/출처: V-4와 같은 칼럼, PDF 4쪽
  - 확인 방법: PDF 대조. "Here's Johnson again, this time in response to an email message I sent him"
  - 본문 대비 정합성: 존슨이 파울러의 메일에 답한 메일이므로 "파울러에게 보낸 메일"은 맞다. 인용 문장도 글자 그대로다
- **V-7 아니시 포트, 어댑터 정의와 "구현체가 두 개 이상" 인용 (본문 14줄, 121줄, 각주 `aniche-port`)** | 확정 (2차에 쪽 해소)
  - 서지/출처: 마우리시오 아니시, 『이펙티브 소프트웨어 테스팅』, 한용재 옮김, 제이펍, 2023, 7.1절 "도메인 코드에서 인프라 코드를 분리하기", 214쪽(포트와 어댑터 정의), 221쪽("구현체가 두 개 이상")
  - 확인 방법: 1차는 전사본 7장 대조. 전사본 7장에는 쪽 꼬리말이 남아 있지 않았다. 2차는 스캔 PDF에서 두 문장이 있는 쪽을 찾아 이미지와 글자 대조(일치). 쪽은 각 쪽 꼬리말("214 CHAPTER 7 테스트 가능성을 위한 설계", "7.1 도메인 코드에서 인프라 코드를 분리하기 221")로 정했다
  - 본문 대비 정합성: 정의 요약과 인용은 정확하다. 각주에 두 쪽을 넣었다
- **V-8 계약 변경 인용 (본문 46줄, 각주 `aniche-contract`)** | 오류 교정
  - 서지/출처: 같은 책 4.3절 "계약 변경과 리스코프 치환 법칙", 127쪽
  - 확인 방법: 전사본 4장의 쪽 꼬리말("4.3 계약 변경과 리스코프 치환 법칙 127")이 인용 문장 바로 뒤에 온다. 2차에 스캔 PDF로 교차 확인했다. 이 PDF는 인쇄 쪽과 PDF 쪽의 차이가 28로 일정하고(132쪽 꼬리말이 PDF 160쪽), 인용 문장은 인쇄 127쪽에 해당하는 PDF 쪽에 있다. 4.3절은 127쪽에서 시작해 130쪽까지 이어지고, 4.4절이 131쪽에서 시작한다
  - 본문 대비 정합성: 인용 글자는 정확하다. 각주의 "127-129쪽"은 인용 문장의 쪽도 절 범위도 아니어서 "127쪽"으로 고쳤다
- **V-9 "사전 조건, 사후 조건, 불변식은 개발자에게 테스트 대상을 제공한다" (본문 127줄, 각주 `aniche-c2`)** | 확정
  - 서지/출처: 같은 책 4.4절, 131쪽
  - 확인 방법: 전사본에서 문장 뒤에 "4.4 ... 131" 꼬리말이 온다. 2차에 스캔 PDF의 인쇄 131쪽에 해당하는 쪽에서도 문장을 찾았다(V-8과 같은 방법)
  - 본문 대비 정합성: 정확하다. 계약을 "요구하는 것과 제공하는 것을 적은 약속"으로 요약한 부분은 4장 도입과 4.1-4.2절의 요약이며, 각주는 131쪽 문장만 가리킨다
  - 2차 정정(근거 사슬 2회차, V-24): 위 "4장 도입과 4.1-4.2절의 요약"은 1차 때 리서치 노트 C-1 줄을 옮긴 것이고, 원문으로 확인하지 않은 범위였다. 원문을 보니 "요구와 제공" 정리는 4장 도입(118쪽) 한 문장에 있다. V-24에서 바로잡았다
- **V-10 `givenName` → `firstName`, openapi-diff 출력, "소소한 버그 수정" (본문 50줄, 각주 `mapi`)** | 확정, 쪽과 옮긴이 보완
  - 서지/출처: 제임스 고프, 대니얼 브라이언트, 매튜 어번, 『모던 API 아키텍처 설계 전략』, 장현희 옮김, 책만, 2026, ISBN 9791189909994 (원서 *Mastering API Architecture*, O'Reilly, ISBN 9781492090632, © 2023), 1장 "API 버저닝" 절, 65-68쪽
  - 확인 방법: 전사본 1장 대조. "소소한 버그 수정" 문장은 "API 버저닝" 절 본문, `givenName` 예와 "API changes broke backward compatibility" 출력은 그 아래 "OpenAPI 명세와 버저닝" 소절에 있다. 쪽은 책 목차(API 버저닝 65, OpenAPI 명세와 버저닝 67, 다음 절 gRPC 68)와 2장의 상호 참조 "65페이지 'API 버저닝' 절"로 정했다. 연도와 옮긴이는 저작권 면과 들어가며의 귀속 예시 문장
  - 본문 대비 정합성: 본문 진술은 정확하다. 쪽은 목차 기준 절 범위이고, 인용 문장이 몇 쪽에 있는지는 특정하지 못했다
- **V-11 소비자 주도 계약 테스트 서술 (본문 166줄, 각주 `mapi-ct`)** | 확정, 쪽 보완
  - 서지/출처: 같은 책 2장 "계약 테스트" 절, 87-94쪽
  - 확인 방법: 전사본 2장 대조. 계약은 "생산자와 소비자의 상호작용을 정의한 것"이고, 생산자는 "올바른 상호작용을 구현하는지 확인할 수 있는 테스트"를 가진다. Pact는 "계약 테스트 프레임워크" 소절에 있다. 쪽은 목차(계약 테스트 87, 다음 절 API 컴포넌트 테스트 94)
  - 본문 대비 정합성: 정확하다. 이 책은 소비자 주도 계약 말고 생산자 계약도 다루지만, 본문은 소비자 주도 계약 쪽만 말하므로 범위가 어긋나지 않는다
- **V-12 Barr 외 서베이: 오라클 정의, 이전 버전을 오라클로, "the final source ... remains the human" (본문 125줄, 212줄, 214줄, 각주 `barr`)** | 확정
  - 서지/출처: Earl T. Barr, Mark Harman, Phil McMinn, Muzammil Shahbaz, Shin Yoo, "The Oracle Problem in Software Testing: A Survey", *IEEE Transactions on Software Engineering* 41(5), 2015, pp. 507-525, DOI 10.1109/TSE.2014.2372785
  - 확인 방법: Crossref API `https://api.crossref.org/works/10.1109/TSE.2014.2372785`로 저자, 권호, 쪽 대조. 본문은 저자 사본 <https://web.eecs.umich.edu/~weimerw/2018-481/readings/testoracles.pdf>를 pdftotext로 추출해 대조(초록, 1절 정의, 1절의 derived test oracle "a previous version of the system")
  - 본문 대비 정합성: 정확하다. "다른 오라클이 모두 부족할 때"는 초록의 "When none of these is completely adequate"(앞 문장의 오라클 자동화 기법들)를 옮긴 것으로, 범위가 맞다
- **V-13 파울러 ContractTest 정의 (본문 166줄, 각주 `fowler-ct`)** | 확정
  - 서지/출처: Martin Fowler, "ContractTest", 2011-01-12, <https://martinfowler.com/bliki/ContractTest.html>
  - 확인 방법: 페이지 본문 대조. "These check that all the calls against your test doubles return the same results as a call to the external service would." 날짜 "12 January 2011"
  - 본문 대비 정합성: 정확하다
- **V-14 spec-kit의 재생성 관점과 contracts/ 우선 순서 (본문 198줄, 각주 `speckit`)** | 확정, 각주 절 표기 교정
  - 서지/출처: GitHub spec-kit, `spec-driven.md`, 마지막 변경 커밋 `3cfc81f`(2026-06-23), <https://github.com/github/spec-kit/blob/main/spec-driven.md>
  - 확인 방법: raw 파일을 받아 대조. GitHub API `repos/github/spec-kit/commits?path=spec-driven.md`로 마지막 커밋 확인. "implementation plans and code as the continuously regenerated output"는 "The Power Inversion" 절, "Create `contracts/`", "contract → integration → e2e → unit", "Create source files to make tests pass"는 "Test-First Thinking" 절에 있다
  - 본문 대비 정합성: 본문은 정확하다. 각주가 "Test-First Thinking" 절만 들어 재생성 문장의 위치가 빠져 있어 두 절을 함께 적었다
- **V-15 Carlini C 컴파일러 글 (본문 200-204줄, 212줄, 각주 `carlini`)** | 인용 확정, 서지 교정
  - 서지/출처: Nicholas Carlini, "Building a C compiler with a team of parallel Claudes", Anthropic, 2026-02-05, <https://www.anthropic.com/research/building-c-compiler>
  - 확인 방법: 페이지 HTML 대조. "Published Feb 5, 2026"과 JSON-LD `datePublished` 2026-02-05. 인용 "Claude will work autonomously ... solve the wrong problem."은 글자 그대로다. "known-good compiler oracle", 16개 에이전트, "New features and bugfixes frequently broke existing functionality", CI를 만들어 "new commits can't break existing code"가 되게 한 대목을 확인했다
  - 본문 대비 정합성: 본문은 정확하다. 각주 제목은 HTML title 태그("with parallel Claudes")를 따랐는데, 페이지의 본문 제목(h1)은 "with a team of parallel Claudes"라서 h1으로 고치고 게시일을 넣었다
- **V-16 정상혁 글 인용 네 곳 (본문 210줄, 212줄, 222줄, 283줄, 각주 `benelog`)** | 확정
  - 서지/출처: 정상혁, 「코드와 소프트웨어의 가치와 비용이 0원에 가까워진다는 주장에 대하여」, 개발수양록, 2026-12-05, <https://blog.benelog.net/value-and-cost-of-code-and-software>
  - 확인 방법: 페이지 HTML 대조. 저자는 `meta name="author"`, 날짜는 게시일 표기. "장애를 겪으며 찾아낸 결과일 수 있습니다", "사라진 것이 아니라 보관하는 다른 파일로 옮겨 갔습니다", E-5 인용은 글자 그대로다
  - 본문 대비 정합성: 212줄 "이전 구현을 정답으로 삼으면, 아직 발견되지 않은 버그까지 정답으로 고정됩니다"는 원문 "구현 코드의 현재 동작을 그대로 기대 결과로 삼아 ... 아직 발견되지 않은 버그까지 맞는 결과로 고정합니다"의 요약이고 범위가 맞다
- **V-17 Hyrum's Law 인용과 성능, 테스트 서술 (본문 228-230줄, 각주 `hyrum`)** | 인용 확정, 테스트 서술 교정
  - 서지/출처: Hyrum Wright, "Hyrum's Law", <https://www.hyrumslaw.com/>
  - 확인 방법: 페이지 본문 대조
  - 본문 대비 정합성: 인용과 성능 예는 정확하다. 테스트 문장은 원문 "With a bit of luck, widespread, comprehensive, and automated testing can detect these new expectations but not ameliorate them."보다 강했다. "운이 좋으면"이 빠졌고 "없애지는 못한다"는 ameliorate(완화하다)보다 강하다. "운이 좋으면 ... 완화하지는 못한다"로 고쳤다. 참고로 "implicit interface"(암묵적 인터페이스)는 원문이 쓰는 말이다. 1차 당시 본문은 "이 글에서는 ... 부르겠습니다"라고 썼다. 이후 writer가 사용자 결정으로 이 용어를 Hyrum에게 귀속하는 문장으로 고쳤다(V-22)
- **V-18 파울러 아키텍처 가이드 인용 (본문 295-297줄, 각주 `fowler-guide`)** | 확정
  - 서지/출처: Martin Fowler, "Software Architecture Guide", 2019-08-01, <https://martinfowler.com/architecture/>
  - 확인 방법: 페이지 본문 대조. 날짜 "1 Aug 2019". 인용 문장 바로 앞이 "His conclusion was that 'Architecture is about the important stuff. Whatever that is'"이고, His는 랄프 존슨이다
  - 본문 대비 정합성: "존슨의 결론을 이렇게 풀었습니다"는 정확하다
- **V-19 테스트 기준 1편 인용과 링크 (본문 216줄)** | 확정
  - 서지/출처: 이 블로그 `_posts/2026-08-11-test-standards-1-what-to-test.md:431`
  - 확인 방법: 파일에서 문장 대조. `_config.yml`에 permalink 설정이 없어 Jekyll 기본 날짜 경로가 되고, 다른 포스트도 같은 형식(`/2026/08/11/...html`)으로 링크한다
  - 본문 대비 정합성: 인용은 원문 그대로다(원문은 굵게 표시)
- **V-20 코드 스케치의 AssertJ API (본문 131-164줄, 264-271줄)** | 확정
  - 서지/출처: AssertJ Core 3.27.3 Javadoc, `AbstractListAssert.isSortedAccordingTo(Comparator)`, `AbstractIterableAssert.allSatisfy(Consumer)` (javadoc.io)
  - 확인 방법: Javadoc 페이지에서 메서드 시그니처 확인. `assertThatThrownBy(...).isInstanceOf`, `isNotBlank`, `isGreaterThanOrEqualTo`는 AssertJ의 기본 단언이다
  - 본문 대비 정합성: 본문이 "실행한 코드가 아니라 구조를 보이기 위한 스케치"라고 밝혔고, 쓰인 API는 실재한다
- **V-21 작성자 노트의 색 대비값 (초안 하단 작성자 노트)** | 확정
  - 확인 방법: WCAG 2 상대 휘도 공식으로 계산. #8a5f00 대 #fbfcfe는 5.50:1, #ffd072 대 #0c1524는 12.64:1
  - 본문 대비 정합성: 노트의 값과 같다. 발행 시 제거되는 주석이다
- **V-22 "암묵적 인터페이스(implicit interface)" 귀속 문장 (본문 230줄, writer 수정분, main 근거 사슬 1회차)** | 용어 확정, 정의 문장 교정
  - 서지/출처: Hyrum Wright, "Hyrum's Law", <https://www.hyrumslaw.com/>
  - 확인 방법: 페이지 본문 대조. 원문은 "implicit interface"를 여러 번 쓴다. 대표 문장은 "the explicitly documented interface, as well as the implicit interface captured by usage", "Not all consumers depend upon the same implicit interface, but given enough consumers, the implicit interface will eventually exactly match the implementation."이다
  - 본문 대비 정합성: 용어 표기와 귀속은 맞다. 다만 writer 수정분의 정의 문장 "문서로 약속하지 않았지만 소비자가 기대게 된, 관찰 가능한 동작 전체입니다"는 원문보다 강했다. 원문에서 암묵적 인터페이스는 사용으로 생긴 인터페이스이고, 소비자가 충분히 많을 때 비로소 구현 전체와 같아진다. 이 정의가 이제 Hyrum에게 귀속되어 읽히므로, 문장 하나를 "문서로 약속하지 않았지만 소비자가 쓰면서 기대게 된 동작이고, 소비자가 충분히 많으면 관찰 가능한 동작 전체로 넓어집니다"로 고쳤다. 첫 문장의 "명시한 계약보다 넓은 이 범위"는 바로 앞 인용(Hyrum's Law 본문, "With a sufficient number of users")을 가리키므로 그대로 두었다
- **V-23 "파울러의 스키마 사례도 한 프로젝트 안의 일이었습니다" (본문 112줄, writer 수정분, main 근거 사슬 2회차)** | 확정
  - 서지/출처: V-4와 같은 칼럼, PDF 3쪽(칼럼 내부 쪽)
  - 확인 방법: PDF 텍스트 대조. "It's commonly believed that if you are building an enterprise application, you must get the database schema right early on because it's hard to change the database schema—particularly once you have gone live. On one of our projects, the database administrator, Pramod Sadalage, devised a system that let us change the database schema (and migrate the data) easily"
  - 본문 대비 정합성: "한 프로젝트 안의 일"은 "On one of our projects"와 맞다. 다만 칼럼은 그 스키마를 다른 팀이나 다른 애플리케이션이 읽었는지 말하지 않는다. 그래서 이 사례가 "소비자가 전부 통제 아래 있던 경계"였는지는 판별할 수 없다. 본문은 앞 문장의 예와 나란히 놓았을 뿐 그렇게 주장하지 않는다. 바로 뒤 문장("스키마를 읽는 쪽이 다른 팀으로 넓어지면 ... 비용이 남습니다")은 "제 해석으로는"으로 해석임을 밝혔다. 윤문에서 이 문장을 "소비자가 한 팀뿐이었다"처럼 강하게 바꾸면 근거를 넘는다. 초안에 같은 취지의 검증 주석을 남겼다
- **V-24 각주 `aniche-c2`의 4.4절 제목, 131쪽, 덧붙인 범위 문장 (본문 126줄, 각주 309줄, writer 수정분, main 근거 사슬 2회차)** | 제목과 쪽 확정, 범위 문장 교정
  - 서지/출처: 마우리시오 아니시, 『이펙티브 소프트웨어 테스팅』, 한용재 옮김, 제이펍, 2023, 4.4절 "계약에 의한 설계가 테스트와 어떤 관련이 있는가?", 131쪽. 4장 도입, 118쪽
  - 확인 방법: 스캔 PDF의 인쇄 131쪽 이미지와 대조. 절 제목이 같은 쪽 위에 있고, 꼬리말은 "4.4 계약에 의한 설계가 테스트와 어떤 관련이 있는가? 131"이다. "둘째, 사전 조건, 사후 조건, 불변식은 개발자에게 테스트 대상을 제공한다." 문장도 같은 쪽에 있다. 범위 문장은 인쇄 118쪽 이미지와 대조했다(꼬리말 "118 CHAPTER 4 계약 설계", 4.1절 제목 바로 앞 문단)
  - 본문 대비 정합성: 제목과 쪽은 정확하다. 덧붙인 "4장 도입과 4.1-4.2절의 요약"은 1차 V-9의 서술을 옮긴 것인데, V-9 자체가 원문 확인 없이 노트를 옮긴 범위였다. 본문 126줄의 두 요소는 4장 도입 118쪽의 한 문장 "계약은 클래스가 사전 조건으로 무엇을 요구하는지, 클래스는 사후 조건으로 무엇을 제공하는지, 불변식은 클래스에 대해 항상 무엇을 유지하도록 하는지를 명확하게 설립한다"에 모두 있다. 두 요소는 요구와 제공의 정리, 그리고 형식이 사전 조건, 사후 조건, 불변식이라는 점이다. 4.1-4.2절은 세 요소를 따로 풀어 쓴 절이지 이 정리의 출처가 아니다. 각주를 "4장 도입(118쪽)의 요약"으로 고쳤다
- **V-25 출제기준의 주요항목과 세부항목 문구 (발행본 309줄, 각주 `qnet-std`, #151 근거 사슬)** | 노트 기준 확정 (1차 재확인 못 함)
  - 서지/출처: 한국산업인력공단 큐넷, 고객지원 > 자료실 > 출제기준, "정보관리기술사(2023.1.1~2026.12.31)"와 "정보관리기술사(2027.1.1~2030.12.31)", <https://www.q-net.or.kr/cst006.do?id=cst00601&code=1202&gSite=Q&gId=>
  - 확인 방법: 목록은 큐넷 목록 엔드포인트(`cst006.do?id=cst00601s01`, 글제목 검색)로 받아 두 판의 제목을 1차로 확인했다. 출제기준 본문은 보고서 뷰어(Crownix) 팝업으로만 열린다. 브라우저에서 뷰어를 열려 했으나 팝업 차단 경고만 뜨고 본문을 읽지 못했다. 그래서 문구는 리서치 노트 Q-3(researcher가 브라우저 화면 텍스트로 읽은 기록)과만 대조했다
  - 본문 대비 정합성: 본문의 "2. 소프트웨어 공학", "SW아키텍처 변경 관리", "IT테스트 관리 및 자동화"는 Q-3 기록과 글자가 같다. 본문은 주요항목 2의 표기 "아키텍처"를 쓰는데, Q-3에 따르면 주요항목 2는 "아키텍처", 주요항목 1은 "아키텍쳐"이므로 맞다. "같은 주요항목 아래"는 Q-3 기준으로 세부항목 2와 3이 둘 다 주요항목 2 아래에 있어 맞다. 1차 재확인은 남아 있다
- **V-26 각주 `qnet-std`의 두 판 적용 기간, 날짜, "다음 판도 문구가 같다" (각주 349줄)** | 제목과 날짜는 1차 재확인, 날짜 표기 교정. 문구 동일 서술은 노트 기준 확정
  - 서지/출처: V-25와 같은 목록
  - 확인 방법: 목록 엔드포인트 응답에서 "정보관리기술사(2027.1.1~2030.12.31)"의 2026.07.03과 "정보관리기술사(2023.1.1~2026.12.31)"의 2024.09.13을 확인했다. 두 날짜의 열 머리는 "최종수정일자"다. "다음 판도 이 항목들의 문구가 같다"는 뷰어를 열지 못해 Q-3 기록과만 대조했다
  - 본문 대비 정합성: 적용 기간은 제목과 같다. 초안은 두 날짜를 "게시"로 적었다. 목록이 보여 주는 값은 최종수정일이고 게시일 열은 없다. 그래서 각주를 "목록의 최종수정일 2024-09-13", "(최종수정일 2026-07-03)"으로 고쳤다. 노트 Q-2에도 정정 표시를 달았다
- **V-27 "제140회 문제지 2~4교시 18문항 중 N문항이 가, 나, 다 하위 항목" (발행본 315줄, 각주 `qnet-140`)** | 오류 교정
  - 서지/출처: 한국산업인력공단 큐넷, 고객지원 > 자료실 > 기출문제(기술사), "제140회 정보관리기술사 문제지"(등록일 2026.08.24, 첨부 PDF 7쪽), <https://www.q-net.or.kr/cst006.do?id=cst00601&code=1203&gSite=Q&gId=>
  - 확인 방법: 게시물 상세의 첨부 파일을 내려받아 pdftotext로 추출했다. 문항마다 하위 항목을 셌고, 3교시 둘째 쪽은 렌더링한 이미지로 다시 확인했다(쪽 머리 "3 교시"). 각 교시의 문항 지시문도 확인했다. 1교시는 "총 13문제 중 10문제를 선택하여 설명하시오. (각 10점)", 2~4교시는 "총 6문제 중 4문제를 선택하여 설명하시오. (각 25점)"다
  - 본문 대비 정합성: 초안의 17문항은 틀렸다. 하위 항목이 없는 문항이 2교시 5번(FIFO와 WFQ 비교)과 3교시 5번(블록, 파일, 오브젝트 스토리지 비교) 둘이다. 그래서 하위 항목이 있는 문항은 16개다. 본문을 "18문항 중 16문항이"로 고쳤다. 원인은 노트 Q-4가 3교시 5번을 놓친 것이고, Q-4에 정정 표시를 달았다. "답의 칸을 먼저 정해 준다"는 결론은 16/18에서도 그대로 성립한다
- **V-28 채점 기준과 기준답안 비공개 문구 (발행본 315줄, 각주 `qnet-140`)** | 1차 재확인 확정
  - 서지/출처: V-27과 같은 문제지
  - 확인 방법: PDF 7쪽 모두의 아래에 같은 문구가 있다. “채점기준 및 기준답안은 『공공기관의 정보공개에 관한 법률 제9조 제1항 제5호』에 의거 공개하지 않습니다”
  - 본문 대비 정합성: 정확하다. 본문의 "공식 기준에 맞는지는 판별할 수 없습니다"도 이 문구와 범위가 맞는다
- **V-29 42010:2022 3.2 정의 원문과 "2판(2022-11)" (발행본 321줄, 각주 `iso42010` 351줄)** | 1차 재확인 확정
  - 서지/출처: ISO/IEC/IEEE 42010:2022, *Software, systems and enterprise — Architecture description*, Second edition 2022-11. 공개 미리보기 <https://cdn.standards.iteh.ai/samples/74393/fc7b7f103d8446a4b87a3261e31370d3/ISO-IEC-IEEE-42010-2022.pdf>
  - 확인 방법: 미리보기 PDF를 내려받아 pdftotext로 추출했다. 표지에 "Second edition 2022-11"이 있다. 머리말에는 "This second edition cancels and replaces the first edition (ISO/IEC/IEEE 42010:2011)"이 있다. 3장 항목 3.2 "architecture"의 정의를 글자 단위로 대조했다
  - 본문 대비 정합성: 인용은 원문과 같다. 원문의 정의 아래에는 "[SOURCE: ISO/IEC/IEEE 42020:2019, 3.3, modified — The notes to entry have been removed.]"가 붙어 있다. 본문은 이 출처 줄을 생략했지만 정의 문장의 범위는 바뀌지 않는다. "3.2절"은 정확히는 3장 "Terms and definitions"의 용어 항목 3.2이고, 각주의 위치 표시로는 맞다
- **V-30 "괄호 안의 3.13은 표준 안의 용어 번호" (발행본 323줄)** | 1차 확정 (노트에 근거가 없던 항목)
  - 서지/출처: V-29와 같은 미리보기
  - 확인 방법: 같은 3장에 용어 항목 "3.13 environment"가 있고 정의는 "context of surrounding things, conditions, or influences upon an entity"다. 3장의 다른 정의도 같은 방식으로 괄호에 용어 번호를 단다. 예: 3.1의 "an architecture (3.2)", "an entity of interest (3.12)"
  - 본문 대비 정합성: 정확하다. 더 정밀하게 쓰면 "environment(환경)라는 용어의 항목 번호"다. 본문의 표현도 틀리지 않았다
- **V-31 "42010 정의 문장에는 바꾸는 비용이 나오지 않는다" (발행본 324줄)** | 1차 확정
  - 확인 방법: V-29의 정의 문장을 다시 읽었다. 비용(cost), 변경의 어려움(hard, difficult), 번복(irreversib-)에 해당하는 말이 없다. 진화(evolution)는 나오지만 "진화를 다스리는 원칙"이고 비용이 아니다
  - 본문 대비 정합성: 정확하다. 이 판단은 정의 문장 한 줄에 대한 것이다. 표준 전체에 비용 이야기가 없다는 뜻은 아니며, 본문도 "정의 문장에는"으로 범위를 한정했다. 바로 뒤의 "파울러 정의가 비용을 들여온다"는 해석으로 밝혀져 있다
- **V-32 필자 번역이 원문 뜻을 넘는지 (발행본 323줄)** | 확정
  - 확인 방법: 원문과 번역을 구 단위로 대조했다
    - "fundamental concepts or properties of an entity in its environment"는 "환경 안에 놓인 대상의 근본 개념이나 속성"이다
    - "governing principles for the realization and evolution of this entity and its related life cycle processes"는 "그 대상과 관련 생명주기 프로세스의 실현과 진화를 다스리는 원칙"이다
  - 본문 대비 정합성: 뜻을 넘지 않는다. 원문의 "and"가 두 덩어리(개념이나 속성, 그리고 원칙)를 잇는 구조를 번역도 "그리고"로 지켰다. "realization and evolution"이 "this entity and its related life cycle processes" 둘 다에 걸리는 구조도 유지했다. "its related"의 "its"(그 대상의)가 "관련"으로 줄었지만 앞의 "그 대상과"가 같은 대상을 가리켜 뜻은 같다. entity를 "대상"으로 옮긴 것은 용어 선택이다. 표준의 다른 곳은 "entity of interest"를 쓴다
- **해석으로 밝힌 문장 (본문 40줄, 111-115줄, 293줄)** | 검증 대상 아님
  - 파울러의 논리를 AI에 옮긴 대목, "경계도 AI가 바꿀 수 있다"는 반론의 답, "아키텍처가 새로 떠맡는 일"은 본문이 작성자 해석이라고 밝혔다. 근거로 든 인용(V-3, V-5)은 위에서 확인했다

## 응집 점검 기록

- 예고 사슬: 이름 {번복하기 어려운 결정 | 경계에 박힌 오라클 | 코드에만 남은 결정} → 도입부(10줄) 굵은 예고, 소제목 세 개 전부 일치. "그래서 무엇을 지키나"는 맺음이라 예고 밖에 둔 작성자 판단을 따름
- 세 항목 이상 나열: 42줄(외부 API, 데이터 스키마, 모듈 인터페이스)은 앞 문장의 "경계" 정의가 우산, 115줄(다른 팀의 클라이언트, 외부 소비자, 이미 저장된 데이터)은 "반론이 닿지 않는 경우도 있습니다"가 우산. 우산 문장 추가 필요한 곳 없음
- 손본 곳
  - 42줄: "경계" 정의와 다음 질문이 한 문단에 섞여 있었음 → 정의 문단(2문장)과 질문 문단으로 분리. 질문 두 문장을 44줄 "실마리가 있습니다" 앞으로 옮겨 질문에서 인용으로 이어지게 함
  - 127줄: 계약 정의 문장이 명사구를 길게 이어 구조가 여럿으로 읽혔음 → 두 문장으로 나눔. 그 결과 7문장이 되어, 예제의 사전/사후 조건 두 문장을 뒤 문단(129줄 "이 계약을 테스트 한 벌로 적고")과 합쳐 코드 블록으로 이어지는 연쇄로 만듦
  - 230줄(스크립트 플래그, 6문장): 암묵적 인터페이스 정의와 성능/테스트 이야기를 두 문단으로 나눔. 정의 문장은 주어가 없어 "암묵적 인터페이스는 ~ 동작입니다. 소비자가 충분히 많으면 이 범위는 ~ 넓어집니다"로 둘로 나눔. V-22에서 verifier가 고친 한정("소비자가 충분히 많으면")은 그대로 유지
  - 용어 통일: 경계 안 구현을 새로 짓는 일을 본문 대부분이 "다시 만들다"로 부르는데 8줄, 40줄, 그림 1 캡션, 198줄("재생성"), 301줄이 "다시 쓰다"로 섞였음 → "다시 만들다"로 통일. 그림 1 캡션의 "경계에 기대는 쪽"은 52줄 정의어 "의존하는 쪽"으로 맞춤
  - 문장 단위: 52줄 "코드 생산 비용" → "코드를 쓰는 비용"(44줄과 같은 말), 115줄 수동 "좁혀집니다" → "이 글은 ~ 좁힙니다", 198줄 "다시 만들어지는 산출물" → "다시 만드는 산출물", 232줄 "그리고" 접속 제거, 264줄 "그렇다면" → "그렇게 정하면", 277줄 "그래서" 문장을 앞 문장과 합침
- 손대지 않기로 한 곳
  - 8줄(6문장, 플래그): 브리프의 평이한 줄거리 문단이고 한도 6문장 안. 작성자 노트의 판단을 따름
  - 224줄(6문장, 플래그): 견적 순서 장면 하나가 연쇄로 이어짐(첫 항목 → 정렬 → 계약에 없음 → 다시 만든 어댑터 → 결과). 나누면 장면이 끊김
  - 22줄(개수 라벨 "두 가지" 플래그): 파울러 책 인용 원문이라 유지
  - 115줄 "다시 써 줘도 / 다시 쓰지 못합니다": 경계 안 구현이 아니라 소비자 코드를 고치는 일을 말하는 자리라 "다시 만들다"로 바꾸지 않음
  - 166줄(6문장): 정의, 업계 용어와의 구분(우산), 두 항목, 대비로 이어지는 우산 구조라 유지
  - 각 절의 굵은 결론 문장(54, 206, 214, 260, 287, 301줄): 작성자가 절마다 결론을 세운 장치라 유지
- 사람 결정 대기: 없음

### 사용자 결정 1회차 재점검 (독립 검토 16건 반영분)

위 1회차 기록의 줄번호는 1회차 당시 기준이다. 아래 줄번호는 이번 회차 기준이다.

- 예고 사슬: 소제목과 작성자 노트의 소주제 이름은 바뀌지 않음 → 다시 대조해 세 이름 모두 일치. 맺음 294줄도 "경계에 박힌 오라클" 표기를 그대로 씀
- 세 항목 이상 나열: 42줄(API, 스키마, 모듈 인터페이스)은 앞 문장의 경계 정의가 우산, 115줄(다른 팀의 코드, 외부 클라이언트, 이미 저장된 데이터)은 "반론이 닿지 않는 경우도 있습니다"가 우산. 115줄 항목 이름은 그림 1 라벨(주문 화면 "다른 팀의 코드", 외부 클라이언트, orders 테이블)과 맞음. 추가할 우산 문장 없음
- 손본 곳
  - 12줄: "배송사에 견적 목록을 받고" 조사 오류 → "배송사에서 견적 목록을 받고". 14줄 "배송사에 견적 목록을 묻고"는 맞는 조사라 유지
  - 168줄(새 문단) 마지막 문장: "그 약속"의 지시 대상이 직전 문장에 없음(직전은 "동작") → "그 동작이 지켜야 할 약속"
  - 214줄: "GCC를 ~로 비교 대상으로 쓴 것은"의 "~로 ~로" 겹침 → "GCC를 ~로 두고 비교한 것은"
  - 260줄 굵은 문장 다음: 굵은 문장이 두 문장으로 나뉘면서 "이 차이"가 가리킬 대비가 흐려짐 → "명시한 계약과 이 동작 사이에 놓인 결정이"
  - 294줄: "그 약속을 판정하는"의 "그 약속"이 지시 대상 없이 쓰임(앞은 "경계") → "그 경계에서 맺은 약속을 판정하는". 소주제 이름 "경계에 박힌 오라클"은 그대로 둠
- 손대지 않기로 한 곳
  - 52줄(6문장, 플래그): "두 예는 모두 경계를 바꾼 경우" → 경계 안과 견주어 비용이 둘로 갈림 → 각 비용 → 의존하는 쪽 정의 → 결론으로 연쇄가 이어짐. 한도 6문장 안
  - 112줄(스크립트 9문장, 본문 문장은 6개이고 나머지는 검증 주석): 내가 통제하는 경계 → 아키텍처에서 빠짐 → 파울러 스키마 사례도 한 프로젝트 안 → 읽는 쪽이 다른 팀으로 넓어지면 비용이 남음(해석)으로 이어져, 다음 문단 "반론이 닿지 않는 경우"로 넘어가는 고리가 됨. 리드 주의대로 "한 프로젝트 안의 일이었습니다"는 강도를 바꾸지 않음(V-23)
  - 226줄(6문장, 플래그): 1회차와 같은 장면 문단. "다른 팀이 만든 주문 화면은"이 더해졌을 뿐 연쇄는 그대로
  - 216줄 "세 근거를 모으면, 제 결론은 이렇습니다.": 결론을 해석으로 표시하는 작성자 문장이라 유지
  - 266줄 "포트 계약 테스트에 테스트 하나를 더합니다": "테스트"가 겹치지만 같은 대상을 다른 말로 바꾸지 않는 규칙에 따라 유지
  - 그림 1 라벨, 그림 3(두 겹), 코드 두 곳의 `isNotEmpty`, 각주 `aniche-c2`: 문장 문제 없음. 코드와 각주 내용은 손대지 않음
- 사람 결정 대기: 없음

### 사용자 결정 2회차 재점검 (절 끝 중간 요약, 맺음 축약)

사용자 원문: "나는 중간마다 요약을 해줬으면 좋겠어 지금까지 나는 무슨 이야기를 하려고 했다 이런식으로 검토하는 식으로". 줄번호는 이번 회차 기준이다.

- 예고 사슬: 소제목과 작성자 노트는 바뀌지 않음. 세 요약이 소주제 이름(번복하기 어려운 결정, 경계에 박힌 오라클, 코드에만 남은 결정)을 표기 그대로 절 이름으로 씀
- 요약이 본문 주장을 넘는지
  - 122줄: 파울러 정의, "제 해석"으로 표시한 AI 적용, 경계 좁히기, 포트 남발 경계를 본문 범위 안에서 되짚음. "조심해야 한다고 했습니다"는 본문 "먼저 물어야 합니다"보다 약간 느슨하지만 같은 방향이라 유지
  - 220줄: 기대값 문장은 본문처럼 "제 결론"으로 표시됨. 테스트 기준 1편 인용과 링크는 원문 그대로 둠
  - 294줄: 원래 "그 목록조차 전부 적을 수는 없습니다"의 "그 목록"은 요약 안에 가리킬 말이 없었음 → 본문 표현 "소비자가 기대는 동작을 전부 적을 수는 없습니다"로 바꿈. 새 사실 없음
  - 298줄 맺음: "코드에만 남은 결정"과 "아키텍처가 새로 떠맡는 일"은 "저는 봅니다"로 해석 표시가 유지됨
- 머리말 형식 맞춤: 1절 요약만 "이 절에서 제가 하려던 이야기는 이렇습니다."로 시작하고 2, 3절은 곧바로 내용으로 들어가 형식이 어긋났음 → 2, 3절 첫 문장으로 "처음부터 제가 하려던 이야기는 이렇습니다."를 넣음(누적 요약임을 밝히는 머리말이고, 사용자 원문의 "지금까지 나는 무슨 이야기를 하려고 했다"에 맞춤). 2, 3절 요약의 절 이름 받는 조사도 "~에서는"으로 맞춤
- 손본 곳
  - 122줄: "좁혔고, ~ 했습니다" 두 내용 한 문장 → 둘로 나눔(6문장)
  - 294줄: 머리말 추가와 함께 "사라질 수 있습니다. 지키려면 ~"을 한 문장으로 합쳐 6문장 유지
  - 298줄: "결정은 ~ 옮겨 갑니다" 다음에 "빠져나가는 것은 코드이지 결정이 아니어서"가 바로 이어져 앞 문장과 부딪혀 읽혔음 → 이전 판의 "경계 안에서 빠져나가는 것은 코드이지 결정이 아닙니다"로 주어 범위를 밝히고, "함께 옮겨 갑니다"는 지시 대상이 없어 "그 자리로 옮겨 갑니다"로 바꿈(6문장)
- 손대지 않기로 한 곳
  - 요약과 다음 절 첫 문장의 반복: 122줄 끝 "남은 질문은 경계 안을 실제로 다시 만든 뒤에 생깁니다"와 126줄 "경계 안을 다시 만들면 ~ 판정할까요", 220줄 끝 "그 경계 밖에 무엇이 있느냐"와 224줄 "포트 계약 테스트를 모두 통과했다고 해 보겠습니다". 앞은 질문을 예고하고 뒤는 질문을 던지는 연쇄 고리라 유지
  - 294줄 요약과 298줄 맺음의 반복: 둘 다 세 절을 되짚고 "끌어올려야"를 씀. 요약은 "무슨 이야기를 했나", 맺음은 "아키텍처의 정의가 어디로 옮겨 갔나"로 역할이 달라 유지. 더 줄이려면 294줄 둘째 문장(앞 두 절 되짚기)을 빼는 방법이 있지만, 누적 요약 형식을 정한 사용자 결정과 부딪혀 손대지 않음
  - 122, 294, 298줄(6문장 플래그): 각각 한도 안
- 사람 결정 대기: 없음

### #151 "답안으로 옮기면" 절 윤문과 응집 점검

대상은 발행본 `_posts/2026-12-06-architecture-when-code-is-cheap.md`(브랜치 feature/151-architecture-pe-lens)의 307-332줄과 각주 `qnet-std`, `qnet-140`, `iso42010`이다. 기존 절은 손대지 않았다. 사용자 방향: "관점이 아니라 기술사 준비를 위해 기술에 대한 접근법? 또는 시험 방식에 대한 접근법? 으로 하는거지".

- 예고 사슬: 기존 소주제 세 이름과 소제목은 바뀌지 않음. 새 절은 맺음 뒤의 덧붙임 절이라 도입부 예고 밖에 둠. 절 안에서는 315줄 "정의, 구성, 비교, 견해로 칸을 나누는 것"이 우산이고, 319-330줄 목록의 굵은 칸 이름이 같은 순서와 같은 표기로 이어짐
- 목차 나열로 읽히는지: 칸마다 "왜 이 칸에" 줄이 칸을 고른 이유를 댐. 정의 칸은 출발점과 비용 축, 구성 칸은 앞 요소가 뒤 요소를 정의하는 순서, 비교 칸은 영향이 반대 방향으로 나타나는 점, 견해 칸은 해석이 모이는 자리와 단서. 목차를 되읽는 줄은 없어 그대로 둠
- 본문 주장을 넘는지와 해석 표시: 정의 칸 비용 축(324줄 "제 해석입니다"), 비교 칸 범위 좁힘(327줄 "제 해석이라고 밝힙니다"), 마무리(332줄 "제 판단입니다")가 유지됨. 견해 칸은 맺음과 2, 3절 결론을 넘지 않고, 본문의 단서("위험을 줄이는 조건")까지 옮김. 구성 칸의 계약 정의는 본문의 "클래스가 요구하는 것과 제공하는 것"을 "그 자리에서"로 옮긴 것이라 범위 안으로 봄
- 맺음과의 흐름: 맺음의 굵은 결론 뒤에 새 절이 오지만, 309줄 첫 문장 "이 글의 내용을 정보관리기술사 답안으로 옮겨 보는 예시입니다"가 성격이 다른 덧붙임 절임을 밝혀 결론이 묻히지 않음. 견해 칸이 맺음과 겹치는 것은 칸에 주장을 옮기는 절의 목적상 생기는 반복이라 유지
- 손본 곳
  - 315줄 "필자의 방식", 323줄 "필자 번역": 본문 전체가 글쓴이를 "제"로 부르는데 이 두 곳만 "필자"였음 → "제 방식", "제 번역". 번역 문장 자체는 그대로(V-32 대상 문장 불변). 121줄 "필자는"은 아니시 인용 원문이라 유지
  - 327줄 비교 칸: "내 통제 안의 경계 / 통제 밖의 경계"가 본문 이름과 달랐음 → 본문 표현 "소비자가 전부 내 통제 아래 있는 경계", "내가 통제하지 않는 쪽과 맞닿은 경계"로 맞추고, 한 문장에 겹쳐 있던 범위 좁힘과 해석 표시를 세 문장으로 나눔. "저장된 데이터"는 본문 이름 "이미 저장된 데이터"로 맞춤
  - 329줄 견해 칸: "이 목록은"이 칸 안에서 가리킬 목록이 없었음 → "끌어올린 결정의 목록은"
- 손대지 않기로 한 곳
  - 309줄 "2. 소프트웨어 공학", 315줄 "18문항 중 16문항", 323줄 "파울러의 두 공통 요소": 개수, 번호 라벨처럼 보이지만 출제기준 항목명, 확인한 사실, 파울러 정의의 내용이라 유지
  - 315줄(6문장): 실제 문항 형식, 꾸민 문제와의 차이, 채점 기준 비공개, 판별 불가, 제 방식으로 이어지는 연쇄라 유지
  - em dash, 중간점: 새 절과 각주에 없음
- 사람 결정 대기: 없음

## 되돌림 기록

- 근거 사슬 1회차 | main → blog-verifier | 항목 2건 | 해소 2, 남음 0 | 각주 `poeaa`, `poeaa-data`, `aniche-port` 쪽 번호(확인 불가 3건 해소), 본문 230줄 Hyrum 귀속 문장(정의 문장 한 곳 교정, writer 되돌림 없음)
- 근거 사슬 2회차 | main → blog-verifier | 항목 2건 | 해소 2, 남음 0 | 본문 112줄 스키마 사례 문장(확정, V-23), 각주 `aniche-c2` 309줄(제목과 쪽 확정, 범위 문장 한 곳 교정, V-24). writer 되돌림 없음
- 사용자 결정 1회차 | main → blog-editor (재점검) | 항목 16건 반영분 점검 | 해소 5(문장 수정), 남음 0 | 12, 168, 214, 260, 294줄. writer 되돌림 없음
- 사용자 결정 2회차 | main → blog-editor (재점검) | 중간 요약 3문단과 맺음 1문단 점검 | 해소 4(문장 수정), 남음 0 | 122, 220, 294, 298줄. writer 되돌림 없음
- 윤문 #151 | main → blog-editor | 새 절 1개와 각주 3개 점검 | 해소 3(문장 수정), 남음 0 | 발행본 315, 323, 327, 329줄. writer 되돌림 없음
- 근거 사슬 #151 | main → blog-verifier | 항목 8건 | 해소 8, 남음 0 (V-25와 V-26의 문구 동일 서술은 1차 재확인 못 하고 노트 기준 확정) | 발행본 309, 315, 321, 323, 324줄, 각주 349-351줄. 교정은 315줄(17→16)과 349줄(게시→최종수정일) 두 곳이고 writer 되돌림 없음

## 시험 방식 접근법 절 근거 (#151)

조사일 2026-12-06, blog-researcher. 발행한 포스트에 "답안으로 옮기면" 절을 덧붙이기 위한 근거입니다. 처음에는 "정보관리기술사 관점 절"(토픽 대응표)로 시작했고, 조사 중에 사용자가 범위를 바꿨습니다. 사용자 원문은 "관점이 아니라 기술사 준비를 위해 기술에 대한 접근법? 또는 시험 방식에 대한 접근법? 으로 하는거지"이고, 선택지 중 "시험 방식 접근법"을 골랐습니다. 이 절의 줄번호는 발행본 `_posts/2026-12-06-architecture-when-code-is-cheap.md`(커밋 `70c296a`) 기준입니다.

표기: (1차)는 시행기관이나 표준 발행처가 낸 원문을 직접 읽은 것입니다. (2차)는 그 원문을 옮긴 공개 요약입니다. (해석)은 작성자 해석 후보이고 본문에 쓰면 해석으로 밝혀야 합니다.

### Q. 정보관리기술사 시험의 공식 정보

- Q-1 (1차) 종목 기본 정보. 시행기관은 한국산업인력공단, 관련부처는 과학기술정보통신부입니다. 출제기준 표지에는 직무분야 "정보통신", 중직무분야 "정보기술"로 적혀 있습니다.
  - 출처: 큐넷 종목 정보 페이지 <https://www.q-net.or.kr/crf005.do?id=crf00505&gSite=Q&gId=&jmCd=0601>
- Q-2 (1차) 출제기준은 두 판이 게시되어 있습니다. 포스트 발행일(2026-12-06)에 적용 중인 판과 다음 판입니다.
  - "정보관리기술사(2023.1.1~2026.12.31)", 큐넷 게시일 2024.09.13
  - "정보관리기술사(2027.1.1~2030.12.31)", 큐넷 게시일 2026.07.03
    - → 검증에서 정정(V-26): 두 날짜는 목록의 "최종수정일자" 열 값입니다. 게시일 열은 목록에 없습니다.
  - 두 판 모두 표지 칸이 같습니다. 검정방법 "단답형/주관식 논문형", 시험시간 "400분(1교시당 100분)", 필기과목명 "정보의 구조, 수집, 정리, 축적, 검색 등 정보시스템의 설계 및 수치계산, 그 밖에 정보의 분석, 관리 및 기본적인 응용에 관한 사항"
  - 출처: 큐넷 고객지원 > 자료실 > 출제기준 <https://www.q-net.or.kr/cst006.do?id=cst00601&code=1202&gSite=Q&gId=>. 게시물은 보고서 뷰어(Crownix)로만 열립니다. 그래서 브라우저로 열어 화면 텍스트를 읽었습니다. 2023판은 6쪽 중 1-2쪽, 2027판은 8쪽 중 1-2쪽만 읽었습니다
- Q-3 (1차) 아키텍처, 테스트, 품질이 출제기준의 어디에 있는지. 아래 세부항목 문구는 두 판이 같습니다(2023판은 뷰어에서 줄이 이어져 보이고, 2027판은 줄을 나눠 보입니다). 표기는 원문 그대로이고, 주요항목 1은 "아키텍쳐", 주요항목 2는 "아키텍처"로 적혀 있습니다.
  - 주요항목 "1. 정보 전략 및 관리" > 세부항목 "1. 정보전략": "정보기술 아키텍쳐 설계"
  - 주요항목 "2. 소프트웨어 공학" > 세부항목 "2. 소프트웨어 분석 및 설계": "SW아키텍처 설계 및 문서화", "SW아키텍처 이행", "SW아키텍처 변경 관리"
  - 같은 주요항목 > "3. 소프트웨어 구현 및 시험": "IT테스트 기획, 계획, 분석 및 설계 등", "IT테스트 결과 관리", "IT테스트 관리 및 자동화"
  - 같은 주요항목 > "4. 정보시스템 운영 및 유지보수": "애플리케이션 리팩토링"
  - 같은 주요항목 > "5. 소프트웨어 품질": "IT품질보증", "SW 안전"
  - 읽은 쪽 범위에서 "품질 속성", "품질 특성"이라는 말과 ISO 표준 번호는 나오지 않습니다. 출제기준은 영역 이름만 적고 표준을 지정하지 않습니다
  - 이 글과 닿는 자리: 본문의 "지킬 경계"와 "끌어올리기"는 "SW아키텍처 변경 관리"에, 오라클과 포트 계약 테스트는 "IT테스트 관리 및 자동화"에 가깝습니다. 이 대응은 (해석)입니다
- Q-4 (1차) 시험 형식. 제140회 정보관리기술사 문제지 기준입니다.
  - 교시마다 "시험시간: 100분"이고, 4개 교시입니다(쪽 머리의 교시 표시로 확인).
  - 1교시: "※ 총 13문제 중 10문제를 선택하여 설명하시오. (각 10점)"
  - 2, 3, 4교시: "※ 총 6문제 중 4문제를 선택하여 설명하시오. (각 25점)"
  - 2~4교시 18문항 중 17문항은 "다음을 설명하시오." 뒤에 가, 나, 다 같은 하위 항목을 둡니다. 예외는 2교시 5번("FIFO(First In First Out) 방식과 웨이티드 페어큐잉(Weighted Fair Queuing) 방식을 비교 설명하시오.")입니다.
    - → 검증에서 정정(V-27): 하위 항목이 없는 문항은 2교시 5번과 3교시 5번(블록, 파일, 오브젝트 스토리지 비교) 둘입니다. 하위 항목이 있는 문항은 16개입니다. 즉 서술형은 출제자가 답의 칸을 하위 항목으로 먼저 정해 주는 경우가 대부분입니다
  - 133회, 134회 문제지에서도 1교시 "총 13문제 중 10문제", 2~4교시 "총 6문제 중 4문제" 문구를 확인했습니다. 나머지 회차의 형식 문구는 따로 대조하지 않았습니다
  - 출처: 큐넷 고객지원 > 자료실 > 기출문제(기술사) <https://www.q-net.or.kr/cst006.do?id=cst00601&code=1203&gSite=Q&gId=>, 게시물 "제140회 정보관리기술사 문제지"(PDF 7쪽)
- Q-5 (1차) 채점 기준과 답안 구조. 문제지 모든 쪽 아래에 이 문구가 있습니다.
  > “채점기준 및 기준답안은 『공공기관의 정보공개에 관한 법률 제9조 제1항 제5호』에 의거 공개하지 않습니다”
  - 결론: 공식 채점 기준은 비공개입니다. 그래서 공식 기준이 답안 구조를 규정하는지는 **판별할 수 없습니다.** "규정이 없다"와는 다릅니다. 공개된 출제기준(Q-2, Q-3)과 문제지(Q-4)에는 답안 구조 규정이 없습니다. 문제지가 정하는 구조는 문항별 하위 항목(가, 나, 다)뿐입니다.
  - 정의, 구성, 비교, 견해 같은 골격이 수험 관행인지도 1차 출처로 확인하지 않았습니다. 본문에서는 "공식 기준이 아니라 필자의 방식"으로 밝히는 것을 권합니다.
- Q-6 (1차) 기출 대조. 큐넷에 올라온 131~140회 정보관리기술사 문제지 10회분을 텍스트로 뽑아 아키텍처, 테스트, 품질, 오라클, 정보은닉, API 키워드로 찾았습니다. **"소프트웨어 아키텍처의 정의"나 "AI 코드 생성이 아키텍처에 주는 영향"을 직접 묻는 문항은 없었습니다.** 그래서 절의 문제 예는 꾸민 문제로 표시해야 합니다. 가까운 문항은 아래와 같습니다(제목은 원문 그대로, 하위 항목은 줄임).
  - 140회 1교시 3번 "ATAM(Architecture Trade-off Analysis Method)"
  - 140회 1교시 5번 "ISO/IEC 25010의 주특성 및 부특성"
  - 140회 1교시 13번 "프롬프트 엔지니어링(Prompt Engineering)과 하네스 엔지니어링(Harness Engineering) 비교"
  - 140회 3교시 2번 "AI 기반 시스템의 신뢰성 확보를 위한 메타모픽 테스트(Metamorphic Test)에 대하여 다음을 설명하시오." 하위 항목 가는 "테스트 오라클(Test Oracle) 문제와 메타모픽 테스트의 등장 배경"입니다. 본문의 "경계에 박힌 오라클"과 같은 용어를 시험이 쓴 사례입니다
  - 131회 2교시 6번 "아키텍처 스타일과 디자인 패턴에 대하여 다음을 설명하시오." 하위 항목 가는 "아키텍처 스타일과 디자인 패턴의 차이점"
  - 131회 1교시 12번 "객체지향 방법론에서 캡슐화(Encapsulation)와 정보은닉(Information Hiding)", 134회 1교시 5번 "객체 간의 데이터 보호를 위한 정보은닉(Information Hiding)"
  - 139회 3교시 3번 "명확하지 않은 요구사항으로 인해 발생하는 소프트웨어 품질저하 문제를 아래의 관점에서 설명하시오." 하위 항목은 기술부채, 코드스멜, 리팩토링
  - 테스트 일반: 131회 3교시 3번(통합 테스트), 133회 1교시 2번(뮤테이션 테스트), 134회 2교시 2번, 137회 2교시 5번, 139회 3교시 4번(소프트웨어 테스트 기법)
  - 130회 이전은 보지 않았습니다.
- Q-7 (1차) 이용 조건. 큐넷 공지 "기술사 필기시험 기출문제 공공누리 적용 알림(제140회 부터)"(2026.08.24)는 "제140회 기술사 필기시험 기출문제부터 공공누리 제1유형 및 AI유형으로 적용(2026. 08. 24. 자)됨을 알려드립니다."라고 씁니다. 본문에서 140회 문항 제목을 인용하면 출처(회차, 종목, 교시, 번호, 큐넷)를 함께 적습니다. 139회 이전 문항은 이 공지의 대상이 아니므로, 인용한다면 제목 한 줄 수준으로 줄이는 것을 권합니다.

### S. "정의" 칸: ISO/IEC/IEEE 42010

- S-1 (1차) 현행 2판(2022)의 정의, 3.2절 원문입니다.
  > architecture
  > fundamental concepts or properties of an entity in its environment (3.13) and governing principles for the realization and evolution of this entity and its related life cycle processes
  > [SOURCE: ISO/IEC/IEEE 42020:2019, 3.3, modified — The notes to entry have been removed.]
  - 판: "Second edition 2022-11". 머리말은 "This second edition cancels and replaces the first edition (ISO/IEC/IEEE 42010:2011), which has been technically revised."라고 씁니다
  - 출처: ISO/IEC/IEEE 42010:2022, *Software, systems and enterprise — Architecture description*. 공개 미리보기 <https://cdn.standards.iteh.ai/samples/74393/fc7b7f103d8446a4b87a3261e31370d3/ISO-IEC-IEEE-42010-2022.pdf> (iTeh Standards, 15쪽. 표지부터 본문 7쪽까지 표준 원문이 그대로 실려 있음). ISO 페이지와 ISO Online Browsing Platform은 자동 요청을 403으로 막아 열지 못했습니다
- S-2 (2차) 1판(2011)의 정의입니다.
  > fundamental concepts or properties of a system in its environment embodied in its elements, relationships, and in the principles of its design and evolution
  - 출처: ISO/IEC/IEEE 42010 안내 사이트의 개념 모델 페이지 <http://www.iso-architecture.org/42010/cm/> ("In the Standard, the architecture of a system is defined as:" 다음 문장). 같은 사이트 FAQ <http://www.iso-architecture.org/ieee-1471/faq.html>에도 같은 문장이 있습니다. 표준 본문이 아니라 2차입니다. 2011판 원문은 열지 못했습니다
- S-3 (1차, 머리말 기준) 판 사이에 바뀐 것
  - 정의의 대상이 "system"에서 "entity"로 바뀌었습니다. 머리말의 첫 변경 항목이 "The term used to refer to the subject of an architecture description is changed from “system of interest” to “entity of interest” (EoI)"입니다
  - 정의 문장 자체도 바뀌었습니다. 2011판의 "embodied in its elements, relationships"(요소와 관계)가 2022판 정의에는 없습니다. 2022판은 "governing principles for the realization and evolution"(실현과 진화를 다스리는 원칙)을 둡니다. 2022판 정의는 42020:2019 3.3에서 가져왔다고 출처 줄에 적혀 있습니다
  - 판 비교는 S-1(1차)과 S-2(2차)를 나란히 놓고 한 것입니다
- S-4 (1차, 목차만) 2022판 목차에 "5.2.12 Architecture decisions and rationale"과 "6.10 Recording of architecture decisions and rationale"(6.10.1 Decision recording, 6.10.2 Rationale recording)가 있습니다. 해당 절 본문은 미리보기 범위 밖이라 읽지 못했습니다.
- S-5 한국어 번역 용어: KS 번역본(KS X ISO/IEC/IEEE 42010 같은 부합화 표준)이 있는지 확인하지 못했습니다. 본문에서는 영어 원문을 두고 "필자 번역"을 따로 붙이는 것을 권합니다.
- S-6 (해석) 정의 칸에서 42010과 파울러를 나란히 두는 근거 후보입니다. 42010:2022 정의 문장에는 바꾸는 비용이나 어려움이 나오지 않습니다(S-1 원문 기준, 확인 가능한 사실). 파울러 정의는 "번복하기 어려운 결정"을 요소로 둡니다(본문 23줄). 두 정의 모두 진화를 다루지만, 42010은 진화를 다스리는 "원칙"을 아키텍처에 넣고, 파울러는 진화를 가로막는 "어려움"으로 아키텍처를 가릅니다. 이 대비는 작성자 해석입니다.

### T. "비교" 칸 보조: ISO/IEC 25010 (선택)

본문에는 25010이 나오지 않습니다. 절에서 쓰면 새 근거가 됩니다. 140회 1교시 5번이 25010을 물었으므로(Q-6) 시험과의 연결 고리로는 쓸 만합니다.

- T-1 (2차) 2023판 유지보수성(maintainability)과 수정 가능성(modifiability) 정의입니다.
  > This characteristic represents the degree of effectiveness and efficiency with which a product or system can be modified to improve it, correct it or adapt it to changes in environment, and in requirements.
  >
  > Modifiability - Degree to which a product or system can be effectively and efficiently modified without introducing defects or degrading existing product quality.
  - 같은 페이지의 유지보수성 하위 특성은 Modularity, Reusability, Analysability, Modifiability, Testability 다섯입니다. 페이지는 품질 모델이 "nine quality characteristics"라고 쓰고 Flexibility와 Safety를 둡니다. 그래서 2023판을 옮긴 것으로 판단했습니다(페이지에 판 표기는 없음)
  - 출처: iso25000.com, "ISO/IEC 25010" 2쪽 <https://iso25000.com/index.php/en/iso-25000-standards/iso-25010?start=5>. 표준 본문이 아닙니다
- T-2 (1차) 2011판 서론은 9126-1과 비교한 변경으로 "The following subcharacteristics have been added: functional completeness, capacity, user error protection, accessibility, availability, modularity and reusability."라고 씁니다. 출처: ISO/IEC 25010:2011 공개 미리보기(표지, 목차, 머리말, 서론만 실림). 2011판 정의 문장은 미리보기에 없어 확인하지 못했습니다
- T-3 (2차) 2011판에서 2023판으로의 변경: 특성 수준에서 safety 추가, usability가 interaction capability로, portability가 flexibility로 이름이 바뀌었습니다. 출처: Gernot Starke, "ISO 25010 update 2023", arc42 Quality Model <https://quality.arc42.org/articles/iso-25010-update-2023>. 이 글은 유지보수성 하위 특성의 변경을 말하지 않습니다. **유지보수성의 정의 문장과 하위 특성이 2011판에서 바뀌었는지는 1차 출처로 확인하지 못했습니다.**
- T-4 한국어 번역 용어: KS 부합화 표준의 번호와 용어(수정성, 시험성 등)를 1차 출처로 확인하지 못했습니다.
- T-5 (해석) 쓴다면 자리는 비교 칸의 한 줄입니다. modifiability 정의의 "without introducing defects or degrading existing product quality"는 "고친 뒤에도 기존 품질이 유지되는가"를 묻습니다. 본문의 오라클(127줄, 211줄)이 그 판정 수단이라는 연결은 작성자 해석이고, 본문에 없는 새 연결입니다. 권고는 생략입니다.

### M. ADR (선택, 골격에 자리가 있을 때만)

- M-1 (내부, 책) 위치 정정: 『모던 API 아키텍처 설계 전략』의 ADR 대목은 1장이 아니라 **0장 "API 아키텍처 설계 여정을 시작하며"의 "ADR의 사용" 절(44-47쪽)**입니다. 작성자 독서 노트의 파일 이름이 1장처럼 붙어 있어 생긴 혼동입니다. 쪽은 작성자 보유 스캔 PDF의 쪽 꼬리말로 확인했습니다(44, 45, 46, 47).
  - 44쪽: "소프트웨어 아키텍처에도 우리가 우회해야 할 많은 제약이 있으므로 투명하게 의사결정을 하고 이를 기록하는 것이 중요하다. ADR은 소프트웨어 아키텍처에 대해 명확한 의사결정을 내리는 데 도움이 된다."
  - 45쪽, 나이가드 인용: "프로젝트가 살아있는 동안 추적하기 가장 어려운 것 중 하나는 어떤 의사결정이 내려진 동기다."
  - 45쪽: "ADR에는 상태, 컨텍스트, 결정사항, 결론이라는 4가지 핵심 섹션이 존재한다."
  - 47쪽 정리: "ADR은 의사결정에 대한 중요한 기록이며 프로젝트의 현재는 물론 과거에 대한 가치도 갖는다."
  - 94쪽 "ADR 가이드라인: 계약 테스트" 표 2-2의 권장사항: "API를 대규모 외부 소비자에게 공개한다면 생산자 계약을 사용하는 것이 중요하다." 같은 표의 논의사항에 "이 API를 우리 조직에서만 사용할 것인가?"가 있습니다
  - 서지: 각주 `mapi`와 같은 책(V-10)
- M-2 (외부) ADR의 원 글입니다. Michael Nygard, "Documenting Architecture Decisions", Cognitect, 2011-11-15 <https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions>
  - "One of the hardest things to track during the life of a project is the motivation behind certain decisions."
  - 기록 대상은 "architecturally significant" 결정이고, "those that affect the structure, non-functional characteristics, dependencies, interfaces, or construction techniques"로 정의합니다
  - "If a decision is reversed, we will keep the old one around, but mark it as superseded."
- M-3 연결 판단: 책과 나이가드는 결정의 **동기**를 기록하라고 합니다. 코드에만 남은 결정을 끌어올린다는 말이나, 기대값을 정한 사람을 남긴다는 말은 하지 않습니다. 본문 291줄은 끌어올릴 곳으로 포트 계약 테스트와 설정만 듭니다. 219줄은 기대값을 정한 사람을 "커밋 기록"으로 남긴다고 씁니다. ADR을 골격에 넣으면 "끌어올릴 곳에 ADR도 있다"는 새 주장이 됩니다. **권고: 이번 절에서는 생략합니다.** 넣는다면 작성자 해석으로 밝혀야 합니다.

### K. 골격 칸별 내용과 본문 근거

문제 예는 꾸민 문제입니다(Q-6). 각 칸의 내용은 본문에 이미 있는 주장에서만 뽑았습니다. 새 외부 근거는 정의 칸의 42010 하나입니다(S-1).

| 칸 | 넣을 내용 (본문 주장) | 본문 근거 줄 | 왜 이 칸에 이것을 쓰는가 (컨셉 충돌 완화용 한 줄 후보) |
|---|---|---|---|
| 정의 | 42010:2022 정의(S-1). 파울러의 두 공통 요소, 그리고 "바꾸기 쉬워지면 아키텍처에서 빠진다" | 23, 27, 29 | 표준 정의는 채점자와 같은 말로 출발하게 하고, 파울러 정의는 이 답이 세울 축(바꾸는 비용)을 들여온다. 표준 정의 문장에는 비용이 없다(S-6) |
| 구성 | 경계(내 구현과 쓰는 쪽이 만나는 자리), 계약(요구와 제공의 약속), 오라클(올바른 동작과 잘못된 동작을 가르는 절차), 포트 계약 테스트 | 43, 129, 127, 169 | 세 요소를 나란히 늘어놓지 않고 "경계 → 그 경계의 약속 → 약속을 판정하는 수단" 순서로 잇는다. 앞 요소가 있어야 뒤 요소가 정의된다 |
| 비교 | 경계 안을 바꾸는 비용은 코드를 쓰는 사람이 치르고 AI가 낮춘다. 경계를 바꾸는 비용은 의존하는 쪽이 치른다. 판별 질문 "고치면 누가 따라 고쳐야 하는가". 내 통제 안의 경계는 빠지고, 통제 밖의 경계는 남는다 | 53, 55, 113, 115 | 문제의 "AI 코드 생성이 주는 영향"이 경계 안과 경계에서 반대 방향으로 나타나므로, 영향을 답하는 칸이 비교 형식이 된다 |
| 견해 | 결정은 통제 밖 경계와 그 오라클로 옮겨 간다. AI에게 맡길 범위는 오라클이 경계에 있는지로 정한다. 기대값은 결정한 사람이 정한다. 다시 만들기 전에 코드에만 남은 결정을 끌어올린다. 다만 전부 적을 수는 없어 "위험을 줄이는 조건"이다 | 299, 305, 211, 219, 291, 293 | 견해 칸에 단서(293줄)까지 넣는다. 단서가 빠지면 견해가 본문보다 강해진다 |

- 사용자 미리보기의 견해 문구 "통제 밖 경계와 그 오라클을 지킨다"는 299줄("내가 통제하지 않는 쪽과 맞닿은 경계와 그 오라클로 옮겨 갑니다")과 305줄 굵은 결론의 요약이라 범위 안입니다.
- 꾸민 문제의 표기 형식 후보: 실제 2~4교시 문항은 대부분 출제자가 가, 나, 다로 칸을 정해 줍니다(Q-4). 그래서 꾸민 문제를 "소프트웨어 아키텍처의 정의와 AI 코드 생성이 아키텍처에 주는 영향에 대하여 다음을 설명하시오. 가. ... 나. ..." 형식으로 쓰면 실제 문항과 모양이 맞습니다. 다만 하위 항목을 넣으면 골격(정의, 구성, 비교, 견해)과 문제의 가, 나, 다가 겹쳐 보일 수 있습니다. 미리보기처럼 하위 항목 없는 한 줄 문제로 두고, "실제 문항은 하위 항목을 주는 경우가 많다"는 사실을 한 줄로 밝히는 쪽도 가능합니다. writer와 사용자가 정할 일입니다.

### C. 블로그 컨셉 충돌 메모

이 블로그는 절차와 목차 나열을 피합니다(CLAUDE.md 문단 응집 계약, 작성자 피드백 "장, 부 번호 나열 금지", "포스트는 배울 점이 있어야 한다"). 답안 골격은 그 자체가 번호 목록이라 충돌할 수 있습니다. 완화안입니다.

1. 칸마다 위 표 4열의 "왜 이 칸에 이것을" 한 줄을 붙입니다. 골격이 목차가 아니라 판단의 순서로 읽힙니다.
2. 절 머리에서 "공식 기준이 아니라 필자의 방식"임을 밝히고(Q-5), 그 이유를 한 줄로 둡니다. 예: 채점 기준이 비공개라 구조는 수험자가 정한다.
3. 절 끝에 이 절에서 배우는 것을 한 줄로 둡니다. 후보: "답안 칸에 옮겨 보면 본문의 주장 중 무엇이 정의이고 무엇이 견해인지 갈립니다." 이 문장은 본문에 없는 메타 진술이라 작성자 판단이 필요합니다.
4. "네 칸", "첫째" 같은 개수와 번호 라벨을 산문에 쓰지 않습니다. 골격 자체의 번호(1. 정의 ...)는 답안 모양을 보이는 예시라 유지할 수 있습니다.
5. 기출 문항을 여러 개 늘어놓지 않습니다. 쓴다면 140회 3교시 2번(테스트 오라클) 하나가 본문과 가장 가깝습니다.

### 미해결 질문 (#151)

- 출제기준 두 판의 3쪽 이후(컴퓨터 시스템, 보안 등 나머지 주요항목과 면접 기준)는 읽지 않았습니다. 이 절에 필요한 소프트웨어 공학 항목은 1-2쪽에 있습니다.
- 공식 채점 기준이 답안 구조를 규정하는지는 판별할 수 없습니다(비공개). 정의, 구성, 비교, 견해 골격이 수험 관행인지도 1차 출처로 확인하지 않았습니다.
- 42010:2011 정의는 2차(안내 사이트)로만 확인했습니다. 42010:2022의 5.2.12절과 6.10절 본문은 읽지 못했습니다.
- 25010: 2011판 정의 문장, 그리고 2023판에서 유지보수성 정의와 하위 특성이 바뀌었는지를 1차 출처로 확인하지 못했습니다.
- KS 부합화 표준(42010, 25010)의 번호와 한국어 용어를 확인하지 못했습니다.
- 기출은 131~140회만 봤습니다. 형식 문구는 133, 134, 140회에서만 대조했습니다.
