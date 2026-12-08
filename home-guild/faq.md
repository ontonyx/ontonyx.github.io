---
layout: app
app: home-guild
tab: faq
crumb: 자주 묻는 질문
title: 우리집 길드 자주 묻는 질문
permalink: /home-guild/faq/
description: 우리집 길드 자주 묻는 질문 — 요금, 아이폰, 아이 정보, 데이터 삭제, 아이 기기 연결.
faq:
  - q: 무료인가요?
    a: 기본 기능은 무료로 쓸 수 있어요. 더 많은 기능이 필요한 가족을 위한 길드 플러스(유료 구독)가 있고, 언제든 해지할 수 있어요.
  - q: 아이폰에서도 쓸 수 있나요?
    a: 지금은 안드로이드로 먼저 준비하고 있어요. 아이폰 버전은 출시 후 반응을 보고 정할게요. 소식 받기를 신청하시면 알려 드려요.
  - q: 아이 정보는 어떻게 다루나요?
    a: 아이의 별명과 태어난 해처럼 앱에 꼭 필요한 정보만 부모가 입력해요. 아이에게서 직접 개인정보를 받지 않고, 만 14세 미만 아이는 부모님 휴대폰 확인 문자로 동의를 받은 뒤에만 저장해요.
  - q: 아이 화면에 광고나 결제가 나오나요?
    a: 아니요. 아이 화면에는 광고, 결제, 외부 링크가 없어요. 결제와 설정은 부모 기기에서만 해요.
  - q: 가족 데이터를 지우고 싶어요.
    a: 부모 기기에서 가족 탭의 계정·가족 관리로 들어가면 계정 탈퇴, 가족 삭제, 아이 정보 삭제를 바로 할 수 있어요. 앱을 쓸 수 없을 때는 메일로 요청해 주세요.
  - q: 보상으로 실제 돈을 주나요?
    a: 아니요. 앱은 실제 돈을 다루지 않아요. 포인트를 모아 가족이 함께 정한 상점에서 쿠폰으로 바꾸는 방식이에요.
---

# 자주 묻는 질문

<dl class="faq">
{% for f in page.faq %}<dt>{{ f.q }}</dt><dd>{{ f.a }}</dd>
{% endfor %}
</dl>

더 궁금한 점은 <a href="mailto:{{ site.contact_email }}">{{ site.contact_email }}</a>으로 물어봐 주세요.

<script type="application/ld+json">{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[{% for f in page.faq %}{"@type":"Question","name":{{ f.q | jsonify }},"acceptedAnswer":{"@type":"Answer","text":{{ f.a | jsonify }}}}{% unless forloop.last %},{% endunless %}{% endfor %}]}</script>
