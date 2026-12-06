---
layout: post
date: 2026-12-06
title: "코드가 싸지면 아키텍처는 무엇을 지키나"
subtitle: "바꾸기 쉬워진 것은 아키텍처에서 빠진다. 그러면 무엇이 남는가"
tags: [아키텍처, 테스트, AI]
---

오래전 한 저자는 프로그램을 만들 때 나중에 바꾸기 어려운 결정을 따로 골라 신경 써야 한다고 썼습니다. 요즘은 AI가 코드를 빨리 써 줍니다. 그래서 안쪽 코드는 지우고 다시 만들어도 비용이 크게 들지 않습니다. 반면 다른 프로그램이 이미 기대고 있는 약속과 몇 년째 쌓인 데이터는 코드를 다시 만들어도 바뀌지 않아요. 그 약속을 지키는지 자동으로 확인하는 검사를 약속 바로 옆에 두면, 안쪽 코드를 다시 만들어도 그 검사로 판정할 수 있습니다. 다만 검사가 보지 못하는 결정은 안쪽 코드에만 남아 있어서, 다시 만들면 사라질 수 있습니다.

이 글은 이 줄거리를 아키텍처의 정의 하나에서 출발해 따라갑니다. 먼저 정의가 말하는 **번복하기 어려운 결정**이 코드가 싸진 뒤 어디로 옮겨 가는지 봅니다. 그다음 옮겨 간 자리에서 맞고 틀림을 판정하는 **경계에 박힌 오라클**을 봅니다. 마지막으로 그 판정이 닿지 않는 **코드에만 남은 결정**을 봅니다.

예제는 설명을 위해 꾸민 것입니다. 주문을 확정할 때 배송사에서 견적 목록을 받고, 고른 견적을 주문에 붙여 저장하는 서비스를 생각해 보겠습니다. 이 서비스는 포트와 어댑터 구조로 나뉘어 있습니다.

포트는 인프라가 할 수 있는 일을 정의한 인터페이스입니다. 어댑터는 포트의 구현체로, 데이터베이스나 웹 서비스와 통신합니다.[^aniche-port] 예제의 포트는 둘입니다. `ShippingQuotePort`는 배송사에 견적 목록을 묻고, `OrderRepository`는 주문을 `orders` 테이블에 저장합니다.

`ShippingQuotePort`의 어댑터도 둘입니다. 테스트용 `FakeShippingQuote`와, 실제 HTTP로 배송사를 부르는 `HttpShippingQuoteAdapter`입니다. `HttpShippingQuoteAdapter`에는 타임아웃 2초와 재시도 1회가 들어 있습니다. 이 숫자들도 꾸민 값입니다. 아래 코드 역시 실행한 코드가 아니라 구조를 보이기 위한 스케치입니다.

## 번복하기 어려운 결정

마틴 파울러는 『엔터프라이즈 애플리케이션 아키텍처 패턴』의 들어가며에서 아키텍처를 이렇게 정리합니다.

> "아키텍처"는 아주 많은 사람들이 정의하려고 하지만 의견이 분분한 용어다. 다만 두 가지 공통적 요소가 있는데, 하나는 시스템을 구성 요소로 나누는 최상위 수준의 분해를 의미하며, 다른 하나는 번복하기 어려운 결정을 의미한다.[^poeaa]

같은 절에서 파울러는 랄프 존슨의 말을 받아 이렇게 덧붙입니다.

> 주관성은 이 부분에도 작용한다. 어떤 것이 원래 생각했던 것보다 바꾸기 쉽다면 더 이상 아키텍처에 속하지 않기 때문이다.[^poeaa]

이 문장대로라면 아키텍처는 고정된 목록이 아닙니다. 무엇이 아키텍처인지는 그것을 바꾸는 비용이 정합니다. 비용이 내려가면 그 결정은 아키텍처 밖으로 나갑니다.

파울러는 이 일이 실제로 일어난 사례도 적었습니다. 2003년 IEEE Software 칼럼에서 그는 데이터베이스 스키마를 예로 듭니다. 스키마는 바꾸기 어렵다고 여겨졌습니다. 그런데 Pramod Sadalage가 스키마 변경과 데이터 이전을 쉽게 만드는 방법을 고안했습니다.

> By doing this, he made it so that the database schema was no longer architectural. I see this as an entirely good thing because it let us better handle change.
>
> (…)
>
> I think that one of an architect's most important tasks is to remove architecture by finding ways to eliminate irreversibility in software designs.[^ieee]

스키마를 바꾸는 비용이 내려가자 스키마는 아키텍처가 아니게 됐습니다. 파울러는 이것을 좋은 일로 봤고, 되돌릴 수 없음을 없애는 일을 아키텍트의 중요한 일로 꼽았습니다.

같은 논리를 지금에 옮겨 보겠습니다. 파울러가 AI를 두고 한 말이 아니므로, 여기부터는 제 해석입니다. AI가 경계 안의 구현을 다시 만드는 비용을 낮추면, 그 구현은 스키마처럼 아키텍처 밖으로 나갑니다.

여기서 경계는 내 구현과 그 구현을 쓰는 쪽이 만나는 자리입니다. API, 스키마, 모듈 인터페이스가 여기에 속하고, 포트도 모듈 인터페이스의 하나입니다.

구현이 아키텍처 밖으로 나가면 질문이 하나 남습니다. 코드를 쓰는 비용이 0에 가까워져도 내려가지 않는 비용은 무엇일까요. 『이펙티브 소프트웨어 테스팅』의 계약 변경 절에 실마리가 있습니다.

> 변경으로 인한 영향을 파악하는 가장 쉬운 방법은 변경 그 자체를 살펴보거나 변경이 일어난 클래스를 확인하는 게 아니라, 변경된 클래스를 사용하는 다른 모든 클래스(또는 의존성)를 살펴보는 것이다.[^aniche-contract]

변경의 비용은 바꾼 쪽이 아니라 의존하는 쪽에 생깁니다. 예제로 옮기면 이렇습니다. `orders` 테이블의 컬럼 이름 하나를 바꾸는 코드 수정은 AI가 금방 해 줍니다. 하지만 몇 년치 주문 데이터는 새 컬럼으로 옮겨야 합니다. 그 테이블을 읽는 다른 팀의 코드도 함께 바꿔야 합니다.

API도 같습니다. 『모던 API 아키텍처 설계 전략』은 필드 이름 `givenName`을 `firstName`으로 바꾸는 예를 듭니다. 이름 하나를 바꿨을 뿐인데 openapi-diff는 "API changes broke backward compatibility"를 냅니다. 책은 잘못된 필드 이름을 고치는 작은 수정도 호환성 문제를 일으킬 수 있다고 씁니다.[^mapi]

두 예는 모두 경계를 바꾼 경우입니다. 경계 안을 바꿀 때와 견주면 "바꾸기 어렵다"의 비용이 둘로 갈립니다. 경계 안을 바꾸는 비용은 코드를 쓰는 사람이 치르고, AI가 이 비용을 낮춥니다. 경계를 바꾸는 비용은 의존하는 쪽이 치릅니다. 의존하는 쪽은 소비자의 코드와 이미 저장된 데이터입니다. 내 쪽에서 코드를 쓰는 비용이 내려가도 이 비용은 그대로예요.

**그래서 어떤 결정이 아키텍처인지 물을 때는 "고치기 어려운가" 대신 "고치면 누가 따라 고쳐야 하는가"를 묻습니다.** 답에 내가 아닌 누군가가 나오면, 그 자리가 지킬 경계입니다.

<figure class="arch-cheap-embed">
<style>
.arch-cheap-embed{margin:2em 0;padding:1.25em;border:1px solid rgba(31,111,208,0.18);border-radius:10px;background:#fbfcfe;--muted:#54667e;--accent:#1f6fd0;--text:#1b2635;--surface:#ffffff;--line:rgba(31,111,208,0.42);--line-soft:rgba(31,111,208,0.30);--zone-bg:rgba(31,111,208,0.07);--zone-bd:rgba(31,111,208,0.30);--note-bg:rgba(181,126,10,0.07);--note-bd:rgba(181,126,10,0.42);--warn:#8a5f00;--font:-apple-system,"Apple SD Gothic Neo","Noto Sans KR","Segoe UI",sans-serif;--mono:ui-monospace,"JetBrains Mono",Menlo,monospace;}
[data-theme="dark"] .arch-cheap-embed{background:#0c1524;border-color:rgba(153,186,255,0.14);--muted:#98abc9;--accent:#68b6ff;--text:#edf3ff;--surface:#16233b;--line:rgba(104,182,255,0.75);--line-soft:rgba(140,166,205,0.55);--zone-bg:rgba(104,182,255,0.08);--zone-bd:rgba(104,182,255,0.32);--note-bg:rgba(255,208,114,0.06);--note-bd:rgba(255,208,114,0.38);--warn:#ffd072;}
.arch-cheap-embed svg{display:block;max-width:100%;height:auto;margin:0 auto;}
.arch-cheap-embed text{font-family:var(--font);}
.arch-cheap-embed .ac-name{fill:var(--text);font-size:13px;font-weight:700;}
.arch-cheap-embed .ac-code{fill:var(--text);font-family:var(--mono);font-size:12px;font-weight:700;}
.arch-cheap-embed .ac-tx{fill:var(--text);font-size:12.5px;}
.arch-cheap-embed .ac-sub{fill:var(--muted);font-size:11.5px;}
.arch-cheap-embed .ac-acc{fill:var(--accent);font-size:12px;font-weight:700;}
.arch-cheap-embed .ac-warn{fill:var(--warn);font-size:11.5px;font-weight:600;}
.arch-cheap-embed .ac-box{fill:var(--surface);stroke:var(--line-soft);stroke-width:1.2;}
.arch-cheap-embed .ac-box-new{fill:var(--surface);stroke:var(--line-soft);stroke-width:1.2;stroke-dasharray:5,4;}
.arch-cheap-embed .ac-inner{fill:var(--surface);stroke:var(--line-soft);stroke-width:1;stroke-dasharray:5,4;}
.arch-cheap-embed .ac-bound{fill:var(--zone-bg);stroke:var(--accent);stroke-width:3.5;}
.arch-cheap-embed .ac-note{fill:var(--note-bg);stroke:var(--note-bd);stroke-width:1.2;}
.arch-cheap-embed .ac-edge{fill:none;stroke:var(--line);stroke-width:1.6;}
.arch-cheap-embed .ac-link{fill:none;stroke:var(--note-bd);stroke-width:1.2;stroke-dasharray:3,3;}
.arch-cheap-embed .ac-mk{fill:var(--line);}
.arch-cheap-embed .ac-ring-in{fill:var(--zone-bg);stroke:var(--accent);stroke-width:2.5;}
.arch-cheap-embed .ac-ring-out{fill:var(--note-bg);stroke:var(--note-bd);stroke-width:1.4;stroke-dasharray:6,4;}
.arch-cheap-embed .ac-dot{fill:var(--warn);}
.arch-cheap-embed .ac-leader{fill:none;stroke:var(--warn);stroke-width:1;stroke-dasharray:3,3;}
.arch-cheap-embed figcaption{margin-top:0.75em;color:var(--muted);font-size:0.85em;text-align:center;}
</style>
<svg viewBox="0 0 720 380" role="img" aria-label="경계 안의 구현을 다시 만드는 비용은 AI가 낮추지만, 경계를 바꾸면 경계 밖의 주문 화면, 외부 클라이언트, orders 테이블이 따라 바뀌어야 한다">
<defs><marker id="ac-ar1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ac-mk" d="M0,0 L10,5 L0,10 z"/></marker></defs>
<text class="ac-acc" x="380" y="62" text-anchor="middle">경계 (API, 스키마, 모듈 인터페이스)</text>
<polygon class="ac-bound" points="505,185 442.5,293.3 317.5,293.3 255,185 317.5,76.7 442.5,76.7"/>
<rect class="ac-inner" x="300" y="140" width="160" height="86" rx="8"/>
<text class="ac-name" x="380" y="168" text-anchor="middle">경계 안의 구현</text>
<text class="ac-sub" x="380" y="190" text-anchor="middle">다시 만드는 비용</text>
<text class="ac-acc" x="380" y="210" text-anchor="middle">AI가 낮춤</text>
<rect class="ac-box" x="20" y="50" width="170" height="70" rx="8"/>
<text class="ac-name" x="105" y="74" text-anchor="middle">주문 화면</text>
<text class="ac-sub" x="105" y="93" text-anchor="middle">다른 팀의 코드</text>
<text class="ac-warn" x="105" y="111" text-anchor="middle">경계가 바뀌면 따라 바꿈</text>
<rect class="ac-box" x="20" y="250" width="170" height="70" rx="8"/>
<text class="ac-name" x="105" y="274" text-anchor="middle">외부 클라이언트</text>
<text class="ac-sub" x="105" y="293" text-anchor="middle">내가 통제하지 않음</text>
<text class="ac-warn" x="105" y="311" text-anchor="middle">경계가 바뀌면 따라 바꿈</text>
<rect class="ac-box" x="550" y="150" width="155" height="70" rx="8"/>
<text class="ac-name" x="627" y="174" text-anchor="middle">orders 테이블</text>
<text class="ac-sub" x="627" y="193" text-anchor="middle">몇 년치 데이터</text>
<text class="ac-warn" x="627" y="211" text-anchor="middle">경계가 바뀌면 옮김</text>
<path class="ac-edge" d="M190,90 L282,133" marker-end="url(#ac-ar1)"/>
<path class="ac-edge" d="M190,280 L282,237" marker-end="url(#ac-ar1)"/>
<path class="ac-edge" d="M550,185 L509,185" marker-end="url(#ac-ar1)"/>
<text class="ac-sub" x="360" y="350" text-anchor="middle">코드를 쓰는 비용은 경계 안에서, 따라 바꾸는 비용은 경계 밖에서 생긴다</text>
</svg>
<figcaption>그림 1. AI가 낮추는 것은 경계 안의 구현을 다시 만드는 비용입니다. 경계를 바꾸는 비용은 경계에 의존하는 쪽이 치릅니다.</figcaption>
</figure>

여기에는 반론이 있습니다. 경계도 결국 코드이니, AI가 소비자 쪽 코드까지 함께 고치면 되지 않느냐는 것입니다. 이 반론을 직접 다룬 1차 자료는 찾지 못했습니다. 아래 답은 제 해석입니다.

반론이 맞는 경우가 있습니다. 소비자가 전부 내 통제 아래 있는 경계입니다. 한 저장소 안의 모듈 인터페이스라면, AI가 인터페이스와 호출하는 쪽을 한 커밋에서 함께 바꿀 수 있습니다. 이런 경계는 다시 만들 수 있고, 파울러의 기준으로는 아키텍처에서 빠집니다. 파울러의 스키마 사례도 한 프로젝트 안의 일이었습니다. 제 해석으로는, 스키마를 읽는 쪽이 다른 팀으로 넓어지면 같은 기법으로도 따라 바꾸는 비용이 남습니다.

반론이 닿지 않는 경우도 있습니다. 다른 팀의 코드, 외부 클라이언트, 이미 저장된 데이터입니다. AI가 내 코드는 다시 써 줘도, 내가 통제하지 않는 코드는 다시 쓰지 못합니다. 데이터는 코드보다 오래 남습니다. 파울러도 엔터프라이즈 데이터를 두고 "데이터를 생성하는 데 이용한 하드웨어나 운영체제, 컴파일러보다 데이터가 오랫동안 유지된다"고 썼습니다.[^poeaa-data] 그래서 이 글은 지킬 대상을 경계 전체가 아니라 **내가 통제하지 않는 쪽과 맞닿은 경계**로 좁힙니다.

반대 방향의 함정도 있습니다. 경계 안을 다시 만들기 쉽게 하려고 모든 곳에 포트를 세우는 것입니다. 존슨은 파울러에게 보낸 메일에서 모든 것을 바꾸기 쉽게 만드는 데 드는 값을 이렇게 적었습니다.

> Making something easy to change makes the overall system a little more complex, and making everything easy to change makes the entire system very complex.[^ieee]

『이펙티브 소프트웨어 테스팅』의 아니시도 같은 쪽에 섭니다. "필자는 구현체가 두 개 이상이 되는 포트에 대해서는 인터페이스를 만든다."[^aniche-port] 포트를 하나 더 세우기 전에, 그 자리를 실제로 다시 만들 일이 있는지 먼저 물어야 합니다.

**여기까지 정리하면** 이 절에서 제가 하려던 이야기는 이렇습니다. 파울러의 정의에서 아키텍처는 번복하기 어려운 결정이고, 바꾸는 비용이 내려가면 아키텍처에서 빠집니다. 이 논리를 AI에 옮기면 경계 안의 구현은 빠지고, 고칠 때 남이 따라 고쳐야 하는 경계는 남는다는 것이 제 해석입니다. 반론이 맞는 경우를 인정해 그 경계를 내가 통제하지 않는 쪽과 맞닿은 곳으로 좁혔습니다. 다시 만들기 쉽게 하려고 포트를 늘리는 일은 조심해야 한다고도 했습니다. 남은 질문은 경계 안을 실제로 다시 만든 뒤에 생깁니다.

## 경계에 박힌 오라클

경계 안을 다시 만들면, 다시 만든 코드가 맞는지는 무엇으로 판정할까요. 테스트 분야에서는 이 판정 수단을 테스트 오라클이라고 부릅니다. Barr 외의 2015년 서베이는 오라클을 테스트 대상 시스템의 올바른 동작과 잘못된 동작을 가르는 절차로 정의합니다.[^barr] 시험에 빗대면 오라클은 답안이 아니라 채점 기준표입니다. 답안은 몇 번이고 다시 쓸 수 있지만, 채점 기준이 없으면 어느 답안이 맞는지 정할 수 없습니다.

경계에서 오라클 노릇을 하는 것은 계약입니다. 아니시는 계약을 클래스가 요구하는 것과 제공하는 것을 적은 약속으로 다룹니다. 약속을 적는 형식은 사전 조건, 사후 조건, 불변식입니다. 그는 이 계약이 개발자에게 테스트 대상을 제공한다고도 씁니다.[^aniche-c2]

`ShippingQuotePort`의 사전 조건은 무게가 0보다 크다는 것입니다. 사후 조건은 견적 금액이 0 이상이고 통화 코드가 있다는 것입니다. 이 계약을 테스트 한 벌로 적고, 포트의 모든 어댑터에 똑같이 돌립니다.

```java
abstract class ShippingQuotePortContract {

    protected abstract ShippingQuotePort port();

    @Test
    void 무게가_0_이하이면_견적을_거절한다() {
        assertThatThrownBy(() -> port().quote(new Parcel(0)))
            .isInstanceOf(IllegalArgumentException.class);
    }

    @Test
    void 견적_금액은_0_이상이고_통화_코드가_있다() {
        List<Quote> quotes = port().quote(new Parcel(1_200));

        assertThat(quotes).isNotEmpty();
        assertThat(quotes).allSatisfy(quote -> {
            assertThat(quote.amount()).isGreaterThanOrEqualTo(0);
            assertThat(quote.currency()).isNotBlank();
        });
    }
}

class FakeShippingQuoteTest extends ShippingQuotePortContract {
    protected ShippingQuotePort port() {
        return new FakeShippingQuote();
    }
}

class HttpShippingQuoteAdapterTest extends ShippingQuotePortContract {
    protected ShippingQuotePort port() {
        return new HttpShippingQuoteAdapter(StubCarrier.url());
    }
}
```

이 글은 이 구조를 **포트 계약 테스트**라고 부르겠습니다. 포트 하나에 테스트 한 벌을 걸고, 그 포트의 모든 어댑터가 같은 한 벌을 통과해야 하는 테스트입니다. 업계에서 쓰는 "계약 테스트"와는 뜻이 다릅니다. 파울러의 ContractTest는 테스트 더블이 실제 외부 서비스와 같은 결과를 내는지 확인합니다.[^fowler-ct] 흔히 소비자 주도 계약 테스트라고 부르는 쪽은 소비자와 생산자가 정한 상호작용을 생산자가 지키는지 확인합니다.[^mapi-ct] 포트 계약 테스트는 외부 서비스나 다른 팀이 아니라, 내 포트의 구현들을 같은 기준에 세웁니다.

`ShippingQuotePort`는 내 저장소 안의 인터페이스라서, 포트 자체는 다시 만들 수 있습니다. 다만 이 포트를 지나는 동작은 내가 통제하지 않는 배송사와 다른 팀의 주문 화면까지 닿습니다. 포트 계약 테스트는 그 동작이 지켜야 할 약속을 구현 가까이에서 판정하는 자리입니다.

이제 AI에게 `HttpShippingQuoteAdapter`를 다시 만들게 해 보겠습니다. 다시 만든 어댑터의 테스트도 `ShippingQuotePortContract`를 상속하면, 판정 기준은 기존 어댑터와 같습니다. 통과하면 적어도 계약 안에서는 기존 어댑터와 바꿔 끼울 수 있습니다. 실패하면 어느 약속을 어겼는지 테스트 이름이 알려 줘요.

<figure class="arch-cheap-embed">
<svg viewBox="0 0 720 310" role="img" aria-label="포트 계약 테스트 한 벌이 가짜 어댑터, 기존 어댑터, 다시 만든 어댑터를 같은 기준으로 판정하고, 그 기대값은 결정한 사람이 정한다">
<defs><marker id="ac-ar2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ac-mk" d="M0,0 L10,5 L0,10 z"/></marker></defs>
<rect class="ac-note" x="35" y="30" width="200" height="38" rx="8"/>
<text class="ac-warn" x="135" y="54" text-anchor="middle">기대값: 결정한 사람이 정함</text>
<path class="ac-link" d="M135,68 L135,105"/>
<rect class="ac-box" x="20" y="105" width="230" height="100" rx="8"/>
<text class="ac-code" x="135" y="140" text-anchor="middle">ShippingQuotePortContract</text>
<text class="ac-sub" x="135" y="164" text-anchor="middle">포트 계약 테스트 한 벌</text>
<text class="ac-sub" x="135" y="184" text-anchor="middle">사전 조건, 사후 조건</text>
<rect class="ac-box" x="470" y="30" width="230" height="60" rx="8"/>
<text class="ac-code" x="585" y="56" text-anchor="middle">FakeShippingQuote</text>
<text class="ac-sub" x="585" y="76" text-anchor="middle">가짜 어댑터</text>
<rect class="ac-box" x="470" y="125" width="230" height="60" rx="8"/>
<text class="ac-code" x="585" y="151" text-anchor="middle">HttpShippingQuoteAdapter</text>
<text class="ac-sub" x="585" y="171" text-anchor="middle">기존 어댑터</text>
<rect class="ac-box-new" x="470" y="220" width="230" height="60" rx="8"/>
<text class="ac-name" x="585" y="246" text-anchor="middle">다시 만든 어댑터</text>
<text class="ac-sub" x="585" y="266" text-anchor="middle">AI가 작성</text>
<path class="ac-edge" d="M250,140 L466,62" marker-end="url(#ac-ar2)"/>
<path class="ac-edge" d="M250,155 L466,155" marker-end="url(#ac-ar2)"/>
<path class="ac-edge" d="M250,170 L466,248" marker-end="url(#ac-ar2)"/>
<text class="ac-acc" x="358" y="146" text-anchor="middle">같은 기준으로 판정</text>
<text class="ac-sub" x="360" y="302" text-anchor="middle">통과한 어댑터끼리는 계약 안에서 서로 바꿔 끼울 수 있다</text>
</svg>
<figcaption>그림 2. 포트 계약 테스트는 경계에 박힌 오라클입니다. 구현을 몇 번 다시 만들어도 판정 기준은 그대로 남습니다.</figcaption>
</figure>

다시 만들기를 전제로 한 도구도 같은 순서를 택합니다. GitHub spec-kit 문서는 구현 계획과 코드를 계속 다시 만드는 산출물로 봅니다. 그런데 같은 문서는 구현보다 `contracts/`를 먼저 만들게 합니다. 테스트는 계약, 통합, e2e, 단위 순서로 쓰고, 소스는 마지막입니다.[^speckit] spec-kit의 계약이 이 글의 포트와 같은 뜻인지는 따지지 않았습니다. 그래도 구현보다 경계와 그 검사를 먼저 고정한다는 순서는 같습니다.

Nicholas Carlini의 C 컴파일러 실험은 구현을 여러 Claude 에이전트에게 맡긴 사례입니다. 그는 검증 장치를 이렇게 강조합니다.

> Claude will work autonomously to solve whatever problem I give it. So it's important that the task verifier is nearly perfect, otherwise Claude will solve the wrong problem.[^carlini]

같은 글에는 새 기능과 버그 수정이 기존 기능을 자주 깨뜨렸다는 기록도 있습니다. 그는 CI를 만들어 새 커밋이 기존 코드를 깨지 못하게 했습니다.[^carlini] 오라클이 있어도 다시 만들기는 공짜로 끝나지 않습니다. 다만 무엇이 깨졌는지는 오라클이 있어야 알 수 있습니다.

**AI에게 구현을 맡길 범위는 그 범위를 판정할 오라클이 경계에 있는지로 정합니다.** 오라클 없이 다시 만들면, 그것은 기존 구현을 대체하는 일이 아니라 새로 짜는 일입니다.

오라클에는 기대값이 들어갑니다. 위 코드에서는 "금액은 0 이상"과 "통화 코드가 있다"가 기대값입니다. 그 기대값을 누가 정하느냐가 다음 문제입니다. 이 글을 쓰며 참고한 정상혁 님의 글이 이 지점을 정확히 짚습니다.

> 그런데 코드를 생성한 AI가 같은 스펙 해석으로 기대 결과까지 작성하면, 테스트는 그 해석이 맞는지가 아니라 코드가 그 해석을 따랐는지만 확인합니다.[^benelog]

기존 구현을 오라클로 쓰는 길도 있습니다. Barr 외는 이전 버전의 시스템을 오라클로 쓰는 경우를 듭니다.[^barr] Carlini가 GCC를 "known-good compiler oracle"로 두고 비교한 것은 이미 있는 다른 구현을 기준으로 삼은 경우입니다.[^carlini] 하지만 이전 구현을 정답으로 삼으면, 아직 발견되지 않은 버그까지 정답으로 고정됩니다.[^benelog]

Barr 외의 서베이는 다른 오라클이 모두 부족할 때 "the final source of test oracle information remains the human"이라고 씁니다.[^barr] 세 근거를 모으면, 제 결론은 이렇습니다. **기대값은 AI가 아니라 그 값을 결정한 사람이 정해야 합니다.** 포트 계약 테스트의 기대값 줄에는 누가 그 값을 정했는지 커밋 기록으로 남기고, 그 줄은 다시 만들 대상에서 뺍니다.

**여기까지 정리하면** 처음부터 제가 하려던 이야기는 이렇습니다. 번복하기 어려운 결정에서는 지킬 것을 내가 통제하지 않는 쪽과 맞닿은 경계로 좁혔습니다. 경계에 박힌 오라클은 그 경계에 포트 계약 테스트를 걸면, 구현을 몇 번 다시 만들어도 같은 기준으로 판정할 수 있다는 이야기였습니다. 그리고 그 기준의 기대값은 AI가 아니라 값을 결정한 사람이 정해야 한다는 것이 제 결론이었습니다. 다만 이 블로그의 [테스트 기준 1편]({{ site.baseurl }}/2026/08/11/test-standards-1-what-to-test.html)에 쓴 대로 "테스트 스위트의 경계가 곧 그 스위트가 볼 수 없는 결함의 범위입니다." 포트 계약 테스트도 테스트 스위트이니, 남는 질문은 그 경계 밖에 무엇이 있느냐입니다.

## 코드에만 남은 결정

다시 만든 `HttpShippingQuoteAdapter`가 포트 계약 테스트를 모두 통과했다고 해 보겠습니다. 그런데 이 어댑터에서는 타임아웃과 견적 순서가 바뀌었습니다.

먼저 타임아웃입니다. 기존 어댑터의 타임아웃 2초와 재시도 1회가 사라지고, 다시 만든 코드는 HTTP 라이브러리의 기본값을 씁니다. 포트 계약 테스트는 이 변화를 보지 못합니다. 계약에 타임아웃이 없고, 가짜 어댑터에는 타임아웃이라는 개념조차 없기 때문입니다. 참고한 글은 이런 값을 두고 "장애를 겪으며 찾아낸 결과일 수 있습니다"라고 씁니다.[^benelog] 값은 어댑터 코드 안에 있지만, 그 결정은 운영이 내린 것입니다.

다음은 견적 순서입니다. 다른 팀이 만든 주문 화면은 견적 목록의 첫 항목을 기본 선택으로 보여 줍니다. 기존 어댑터는 배송사 응답을 금액이 낮은 순서로 정렬해 돌려줬고, 화면은 그 순서에 기대고 있었습니다. 하지만 계약에는 순서가 없었습니다. 다시 만든 어댑터는 배송사가 보낸 순서 그대로 돌려줍니다. 테스트는 통과하고, 화면의 기본 선택은 가장 비싼 견적이 될 수도 있어요.

견적 순서 장면에는 이름이 붙어 있습니다. Hyrum's Law입니다.

> With a sufficient number of users of an API, it does not matter what you promise in the contract: all observable behaviors of your system will be depended on by somebody.[^hyrum]

Hyrum Wright는 명시한 계약보다 넓은 이 범위를 암묵적 인터페이스(implicit interface)라고 부릅니다. 암묵적 인터페이스는 문서로 약속하지 않았지만 소비자가 쓰면서 기대게 된 동작입니다. 소비자가 충분히 많으면 이 범위는 관찰 가능한 동작 전체로 넓어집니다.

그는 성능도 예로 듭니다. 인터페이스가 성능을 보장하지 않아도, 소비자는 구현이 내던 성능을 기대하게 된다는 것입니다. 또 운이 좋으면 넓고 자동화된 테스트가 이런 새 기대를 감지할 수는 있어도 완화하지는 못한다고 씁니다.[^hyrum]

<figure class="arch-cheap-embed">
<svg viewBox="0 0 720 380" role="img" aria-label="안쪽 원은 포트 계약 테스트가 판정하는 명시한 계약이고, 바깥 띠는 코드에만 남은 결정이다. 타임아웃 값, 견적 순서, 응답 시간은 바깥 띠에만 있다">
<circle class="ac-ring-out" cx="210" cy="190" r="170"/>
<circle class="ac-ring-in" cx="210" cy="190" r="100"/>
<text class="ac-name" x="210" y="172" text-anchor="middle">명시한 계약</text>
<text class="ac-sub" x="210" y="194" text-anchor="middle">사전 조건, 사후 조건</text>
<text class="ac-sub" x="210" y="214" text-anchor="middle">포트 계약 테스트가 판정</text>
<text class="ac-warn" x="210" y="56" text-anchor="middle">코드에만 남은 결정</text>
<circle class="ac-dot" cx="327" cy="123" r="6"/>
<circle class="ac-dot" cx="345" cy="190" r="6"/>
<circle class="ac-dot" cx="327" cy="257" r="6"/>
<path class="ac-leader" d="M333,120 L414,98"/>
<path class="ac-leader" d="M351,190 L414,190"/>
<path class="ac-leader" d="M333,260 L414,282"/>
<text class="ac-tx" x="422" y="96">타임아웃 2초, 재시도 1회</text>
<text class="ac-sub" x="422" y="114">운영에서 찾은 값</text>
<text class="ac-tx" x="422" y="188">가장 싼 견적이 맨 앞</text>
<text class="ac-sub" x="422" y="206">소비자가 기대는 순서</text>
<text class="ac-tx" x="422" y="280">응답 시간</text>
<text class="ac-sub" x="422" y="298">소비자가 익숙해진 성능</text>
</svg>
<figcaption>그림 3. 포트 계약 테스트가 판정하는 범위 밖에도 소비자가 기대는 동작과 운영에서 찾은 값이 있습니다. 이 결정들은 어댑터 코드에만 남아 있습니다.</figcaption>
</figure>

**경계의 범위는 명시한 계약에서 끝나지 않습니다. 남이 관찰하고 기대게 된 동작까지가 경계입니다.** 명시한 계약과 이 동작 사이에 놓인 결정이 코드에만 남은 결정입니다. 코드를 다시 만들면 이 결정은 코드와 함께 사라질 수 있습니다.

코드에만 남은 결정을 지키려면 그 결정을 경계로 끌어올려야 합니다. 어느 경계로 끌어올릴지는 그 결정이 누구의 것인지가 정합니다.

견적 순서는 모든 어댑터가 지킬 약속으로 정할 수 있습니다. 그렇게 정하면 포트의 계약에 순서를 넣고, 포트 계약 테스트에 테스트 하나를 더합니다.

```java
@Test
void 견적은_금액이_낮은_순서로_온다() {
    List<Quote> quotes = port().quote(new Parcel(1_200));

    assertThat(quotes).isNotEmpty();
    assertThat(quotes).isSortedAccordingTo(comparing(Quote::amount));
}
```

이제 가짜 어댑터도, 다시 만든 어댑터도 이 순서를 지켜야 통과합니다. 반대로 순서를 약속하지 않기로 정할 수도 있습니다. 그때는 주문 화면 쪽에 순서가 바뀔 수 있다고 알리고, 화면이 직접 정렬하게 합니다. 어느 쪽이든 순서는 더 이상 어댑터 코드 안에만 있지 않습니다.

타임아웃은 사정이 다릅니다. 이 값은 포트를 쓰는 쪽과 한 약속이 아니라, 운영이 HTTP 호출에 정한 값입니다. 그래서 포트 계약 테스트가 아니라 설정이라는 별도 경계로 뺍니다.

```yaml
shipping-quote:
  timeout: 2s
  max-retries: 1
```

설정 파일은 다시 만들지 않고 보관하는 파일입니다. 참고한 글도 스펙이 짧아진 만큼의 결정은 "사라진 것이 아니라 보관하는 다른 파일로 옮겨 갔습니다"라고 씁니다.[^benelog] 어댑터를 다시 만들 때는 이 설정을 읽으라는 요구만 남깁니다. 설정을 읽는지는 HTTP 어댑터 전용 테스트로 확인할 수 있습니다. 응답이 설정한 시간을 넘으면 호출을 끊는지 보는 테스트입니다.

**구현을 다시 만들기 전에, 그 코드에서 운영이 정한 값과 소비자가 기대는 동작부터 뽑아야 합니다.** 뽑은 것은 포트 계약 테스트나 설정으로 옮깁니다. 뽑아 놓고도 옮기지 못한 결정이 남아 있으면, 그 코드는 아직 다시 만들 대상이 아닙니다.

다만 소비자가 기대는 동작을 전부 적을 수는 없습니다. Hyrum's Law가 말하듯 소비자가 많으면, 누가 무엇에 기대는지 다 알 수 없어요. 적은 목록 밖에 무엇이 남았는지는 판별할 수 없습니다. 그래서 이 목록은 다시 만들기를 안전하게 만드는 조건이 아니라, 위험을 줄이는 조건입니다.

**여기까지 정리하면** 처음부터 제가 하려던 이야기는 이렇습니다. 번복하기 어려운 결정에서는 지킬 경계를 좁혔고, 경계에 박힌 오라클에서는 그 경계의 판정 기준을 세웠습니다. 코드에만 남은 결정은 그 판정이 닿지 않는 자리의 이야기였습니다. 타임아웃 값과 견적 순서는 포트 계약 테스트를 통과한 구현에서도 사라질 수 있어서, 다시 만들기 전에 포트 계약 테스트나 설정으로 끌어올려야 합니다. 다만 소비자가 기대는 동작을 전부 적을 수는 없습니다. 이제 이 이야기를 처음의 정의로 되돌려 보겠습니다.

## 그래서 무엇을 지키나

아키텍처의 정의는 바뀌지 않았습니다. 아키텍처는 여전히 번복하기 어려운 결정이고, 바뀐 것은 그 결정이 놓인 자리입니다. 코드가 싸지면 결정은 경계 안의 구현을 떠나, 내가 통제하지 않는 쪽과 맞닿은 경계와 그 오라클로 옮겨 갑니다. 다만 경계 안에서 빠져나가는 것은 코드이지 결정이 아닙니다. 코드에만 남은 결정은 경계로 끌어올려야 그 자리로 옮겨 갑니다. 이 끌어올리는 일이 코드가 싸진 뒤 아키텍처가 새로 떠맡는 일이라고 저는 봅니다.

파울러는 2019년 아키텍처 가이드에서 존슨의 결론을 이렇게 풀었습니다.

> It means that the heart of thinking architecturally about software is to decide what is important, (i.e. what is architectural), and then expend energy on keeping those architectural elements in good condition.[^fowler-guide]

코드가 싸진 뒤에도 이 문장은 그대로입니다. 달라지는 것은 "무엇이 중요한가"의 답입니다. **다시 만들 수 있는 코드보다, 다시 만들 수 없는 쪽과 맺은 약속과 그 약속을 판정하는 테스트를 지켜야 합니다.**

## 답안으로 옮기면

이 절은 이 글의 내용을 정보관리기술사 답안으로 옮겨 보는 예시입니다. 큐넷의 정보관리기술사 출제기준에서 SW아키텍처와 테스트는 같은 주요항목 "2. 소프트웨어 공학" 아래에 있습니다. 그 아래에 "SW아키텍처 변경 관리"와 "IT테스트 관리 및 자동화" 같은 항목이 함께 적혀 있습니다.[^qnet-std]

문제는 제가 꾸민 것이고, 실제 기출 문항이 아닙니다.

> 소프트웨어 아키텍처의 정의와 AI 코드 생성이 주는 영향에 대하여 설명하시오.

실제 문항과는 모양이 다릅니다. 제140회 정보관리기술사 문제지를 보면, 2~4교시 18문항 중 16문항이 가, 나, 다 같은 하위 항목으로 답의 칸을 먼저 정해 줍니다.[^qnet-140] 이 꾸민 문제는 하위 항목이 없어서, 답의 칸을 수험자가 정해야 합니다. 같은 문제지에는 채점 기준과 기준답안을 공개하지 않는다는 문구가 있습니다.[^qnet-140] 그래서 아래 골격이 공식 기준에 맞는지는 판별할 수 없습니다. 정의, 구성, 비교, 견해로 칸을 나누는 것은 제 방식입니다.

정의 칸에 쓸 표준 정의부터 옮겨 둡니다. ISO/IEC/IEEE 42010:2022는 3.2절에서 architecture를 이렇게 정의합니다.[^iso42010]

> fundamental concepts or properties of an entity in its environment (3.13) and governing principles for the realization and evolution of this entity and its related life cycle processes

제 번역은 "환경 안에 놓인 대상의 근본 개념이나 속성, 그리고 그 대상과 관련 생명주기 프로세스의 실현과 진화를 다스리는 원칙"입니다. 괄호 안의 3.13은 표준 안의 용어 번호입니다.

칸마다 이 글의 어느 주장을 옮기는지, 그리고 왜 그 칸에 두는지를 함께 적었습니다.

- **정의**: 표준 정의와 파울러 정의를 함께 씁니다. 위 42010 정의에 파울러의 두 공통 요소(최상위 분해, 번복하기 어려운 결정)와, 바꾸기 쉬워지면 아키텍처에서 빠진다는 귀결을 붙입니다.
  - 왜 이 칸에: 표준 정의는 누구나 원문을 확인할 수 있는 출발점입니다. 42010 정의 문장에는 바꾸는 비용이 나오지 않습니다. 파울러 정의가 이 답의 축인 비용을 들여온다고 보는 것은 제 해석입니다.
- **구성**: 경계, 계약, 오라클, 포트 계약 테스트를 씁니다. 경계는 내 구현과 그 구현을 쓰는 쪽이 만나는 자리입니다. 계약은 그 자리에서 요구하는 것과 제공하는 것을 적은 약속입니다. 오라클은 올바른 동작과 잘못된 동작을 가르는 절차이고, 포트 계약 테스트는 포트 하나의 계약을 모든 어댑터에 똑같이 거는 오라클입니다.
  - 왜 이 칸에: 요소를 나란히 늘어놓지 않고, 경계에서 약속으로, 약속에서 판정 수단으로 잇습니다. 앞 요소가 있어야 뒤 요소를 정의할 수 있기 때문입니다.
- **비교**: 경계 안을 바꾸는 비용과 경계를 바꾸는 비용을 견줍니다. 앞의 비용은 코드를 쓰는 사람이 치르고, AI가 낮춥니다. 뒤의 비용은 다른 팀의 코드, 외부 클라이언트, 이미 저장된 데이터처럼 의존하는 쪽이 치르고, 그대로 남습니다. 판별 질문은 "고치면 누가 따라 고쳐야 하는가"입니다. 범위 좁힘도 이 칸에 둡니다. 소비자가 전부 내 통제 아래 있는 경계는 다시 만들 수 있고, 내가 통제하지 않는 쪽과 맞닿은 경계는 남는다는 것입니다. 이 범위 좁힘은 제 해석이라고 밝힙니다.
  - 왜 이 칸에: 문제가 묻는 "AI 코드 생성이 주는 영향"은 경계 안과 경계에서 반대 방향으로 나타납니다. 그래서 영향을 답하는 칸이 비교의 모양이 됩니다.
- **견해**: 결정은 내가 통제하지 않는 쪽과 맞닿은 경계와 그 오라클로 옮겨 간다고 씁니다. AI에게 구현을 맡길 범위는 그 범위를 판정할 오라클이 경계에 있는지로 정하고, 기대값은 그 값을 결정한 사람이 정합니다. 다시 만들기 전에는 코드에만 남은 결정을 포트 계약 테스트나 설정으로 끌어올립니다. 다만 소비자가 기대는 동작을 전부 적을 수는 없으므로, 끌어올린 결정의 목록은 위험을 줄이는 조건일 뿐이라는 단서를 함께 씁니다.
  - 왜 이 칸에: 견해는 본문에서 제 해석과 결론으로 밝힌 주장이 모이는 칸입니다. 단서가 빠지면 견해가 본문보다 강해지므로, 단서까지 이 칸에 넣습니다.

칸을 나눠 보면 이 글의 주장 중 어느 것이 출처에서 나오고 어느 것이 제 해석인지가 칸마다 갈립니다. 답안으로 옮기는 일의 쓸모가 거기에 있다는 것은 제 판단입니다.

[^aniche-port]: 마우리시오 아니시, 『이펙티브 소프트웨어 테스팅』, 한용재 옮김, 제이펍, 2023, 7.1절 "도메인 코드에서 인프라 코드를 분리하기", 214쪽, 221쪽
[^poeaa]: 마틴 파울러, 『엔터프라이즈 애플리케이션 아키텍처 패턴』, 최민석 옮김, 위키북스, 2015(원서 *Patterns of Enterprise Application Architecture*, Addison-Wesley, 2002), 들어가며 "아키텍처" 절, 10-11쪽
[^poeaa-data]: 같은 책, 들어가며 "엔터프라이즈 애플리케이션" 절, 12쪽
[^ieee]: Martin Fowler, "Who Needs an Architect?", *IEEE Software* 20(5), 2003, pp. 11-13. DOI 10.1109/MS.2003.1231144. <https://martinfowler.com/ieeeSoftware/whoNeedsArchitect.pdf>
[^aniche-contract]: 『이펙티브 소프트웨어 테스팅』 4.3절 "계약 변경과 리스코프 치환 법칙", 127쪽
[^aniche-c2]: 『이펙티브 소프트웨어 테스팅』 4.4절 "계약에 의한 설계가 테스트와 어떤 관련이 있는가?", 131쪽. 계약을 요구와 제공의 약속으로 정리한 앞 문장은 같은 책 4장 도입(118쪽)의 요약입니다.
[^mapi]: 제임스 고프 외, 『모던 API 아키텍처 설계 전략』, 장현희 옮김, 책만, 2026(원서 *Mastering API Architecture*, O'Reilly, 2023), 1장 "API 버저닝" 절, 65-68쪽
[^mapi-ct]: 같은 책 2장 "계약 테스트" 절, 87-94쪽. 이 책은 Pact 같은 도구를 예로 듭니다.
[^barr]: Earl T. Barr, Mark Harman, Phil McMinn, Muzammil Shahbaz, Shin Yoo, "The Oracle Problem in Software Testing: A Survey", *IEEE Transactions on Software Engineering* 41(5), 2015, pp. 507-525. DOI 10.1109/TSE.2014.2372785
[^fowler-ct]: Martin Fowler, "ContractTest", 2011-01-12. <https://martinfowler.com/bliki/ContractTest.html>
[^speckit]: GitHub spec-kit, `spec-driven.md`의 "The Power Inversion" 절과 "Test-First Thinking" 절. <https://github.com/github/spec-kit/blob/main/spec-driven.md>
[^carlini]: Nicholas Carlini, "Building a C compiler with a team of parallel Claudes", Anthropic, 2026-02-05. <https://www.anthropic.com/research/building-c-compiler>
[^benelog]: 정상혁, 「코드와 소프트웨어의 가치와 비용이 0원에 가까워진다는 주장에 대하여」, 2026-12-05. <https://blog.benelog.net/value-and-cost-of-code-and-software>
[^hyrum]: Hyrum Wright, "Hyrum's Law". <https://www.hyrumslaw.com/>
[^fowler-guide]: Martin Fowler, "Software Architecture Guide", 2019-08-01. <https://martinfowler.com/architecture/>
[^qnet-std]: 한국산업인력공단 큐넷, 출제기준 "정보관리기술사(2023.1.1~2026.12.31)", 목록의 최종수정일 2024-09-13. 다음 판 "정보관리기술사(2027.1.1~2030.12.31)"(최종수정일 2026-07-03)도 이 항목들의 문구가 같습니다. 큐넷 고객지원 > 자료실 > 출제기준. <https://www.q-net.or.kr/cst006.do?id=cst00601&code=1202&gSite=Q&gId=>
[^qnet-140]: 한국산업인력공단 큐넷, "제140회 정보관리기술사 문제지". 큐넷 고객지원 > 자료실 > 기출문제(기술사). <https://www.q-net.or.kr/cst006.do?id=cst00601&code=1203&gSite=Q&gId=>
[^iso42010]: ISO/IEC/IEEE 42010:2022, 2판(2022-11), 3.2절 "architecture". 공개 미리보기 <https://cdn.standards.iteh.ai/samples/74393/fc7b7f103d8446a4b87a3261e31370d3/ISO-IEC-IEEE-42010-2022.pdf>
