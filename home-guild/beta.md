---
layout: app
app: home-guild
tab: beta
crumb: 베타 테스트
title: 우리집 길드 베타 테스터 모집
permalink: /home-guild/beta/
description: 우리집 길드를 정식 출시 전에 먼저 써 보고, 함께 다듬어 주실 가족을 찾습니다. 베타 기간 중 앱 사용과 의견 한 번이면 정식 출시 후 길드 플러스 1년 무료.
---
{% assign app = site.data.apps | where: "id", "home-guild" | first %}

# 우리집 길드를 먼저 써 보고, 함께 다듬어 주실 가족을 찾습니다

정식 출시 전에, 실제 가족의 저녁에서 앱이 어떻게 쓰이는지 보고 싶습니다. 베타 기간 동안 편하게 써 보시고, 불편한 점을 솔직하게 알려 주세요. 불편하다는 말이 가장 큰 도움입니다.

| 항목 | 내용 |
|---|---|
| 모집 | **15~20가족** (의견을 하나하나 읽고 답할 수 있는 숫자로 정했습니다. 신청 순서대로 모시되, 초등학생~중학생 자녀가 있는 가족을 먼저 모십니다) |
| 기간 | {% if app.beta_period != "" %}{{ app.beta_period }}{% else %}베타 테스트 기간은 정해지면 이곳과 메일로 알려 드려요{% endif %} |
| 대상 | 6~19세 자녀가 있는 가족 (권장: 초등학생~중학생) |
| 필요한 것 | 부모님 안드로이드 폰, Google 계정 메일. 아이가 쓸 기기 조건은 **안내 메일로 알려 드려요** |
| 하실 일 | 베타 테스트 기간 중 앱 사용 + 앱 안 **[의견 보내기] 1번** |

<div class="panel">
<h2 style="margin-top: 0">감사의 뜻</h2>
<p><strong>베타 테스트 기간(시작일~종료일) 중 앱 사용 + [의견 보내기] 1번</strong>을 해 주신 가족에게 <strong>정식 출시 후 길드 플러스 1년 무료</strong>를 드립니다.</p>
<ul>
<li>별점이나 스토어 리뷰는 조건이 <strong>아닙니다.</strong> 좋은 말이든 아쉬운 말이든 솔직한 의견이면 됩니다.</li>
<li>원하시는 가족은 정식 출시 때 홈페이지 <strong>"함께 만든 가족들"</strong>에 <strong>별명으로</strong> 감사 인사를 올려 드려요. 의견으로 바뀐 것은 소식으로 알려 드리고, 소식 받기에 동의하신 가족은 다음 앱 테스트에도 먼저 초대할게요.</li>
<li>혜택은 신청하신 가족 계정에 드리며, 다른 사람에게 넘길 수 없습니다.</li>
</ul>
</div>

## 신청 전에 알아 두세요

- 아이를 추가할 때 부모님 휴대폰으로 확인 문자를 보내 동의를 받습니다.
- 신청할 때 **아이의 이름·사진·학교는 받지 않습니다.**
- 신청할 때는 부모님 Google 계정 메일과 부르실 이름(별명 가능)만 받습니다. 받은 정보는 **1년 무료 혜택을 드린 뒤 1개월 안에 지웁니다.** 빼 달라고 하시면 바로 지웁니다: <a href="mailto:{{ site.contact_email }}">{{ site.contact_email }}</a>
- 모집 인원이 차면 이 칸은 "출시 알림 신청"으로 바뀝니다.

<div class="cta-row">
{% if app.beta_form_url != "" %}<a class="btn btn-app" href="{{ app.beta_form_url }}">베타 테스터 신청하기</a>{% else %}<span class="btn btn-wait">신청 폼 준비 중 — 곧 열려요</span>{% endif %}
{% if app.notify_form_url != "" %}<a class="btn btn-line" href="{{ app.notify_form_url }}">출시 알림만 받기</a>{% endif %}
</div>
