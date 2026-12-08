---
layout: page
title: 소식 받기
permalink: /subscribe/
kicker: 온토닉스 소식
description: 온토닉스의 새 앱 테스트 모집과 출시 소식을 메일로 받아 보세요.
---

# 새 앱 소식 받기

새 앱의 테스트 모집과 출시 소식을 메일로 알려 드려요.

- **받는 정보:** 메일 주소 하나
- **보내는 것:** 새 앱 테스트 모집, 새 앱 출시와 혜택 소식 (광고성 정보)
- **보내는 시간:** 아침 8시 ~ 밤 9시 사이에만
- **그만 받기:** 모든 메일 아래 "수신 거부" 또는 <a href="mailto:{{ site.contact_email }}">{{ site.contact_email }}</a>으로 언제든

{% if site.forms.subscribe != "" %}<a class="btn btn-light" href="{{ site.forms.subscribe }}">소식 받기 신청</a>{% else %}<span class="btn btn-wait">신청 폼 준비 중 — 곧 열려요</span>{% endif %}

## 앱별 신청

{% for app in site.data.apps %}{% if app.status == "building" or app.status == "beta_recruit" or app.status == "beta" %}
- **{{ app.name_ko }}** — {% if app.status == "beta_recruit" %}[베타 테스터 신청]({{ '/' | append: app.id | append: '/beta/' | relative_url }}){% if app.notify_form_url != "" %} · {% endif %}{% endif %}{% if app.notify_form_url != "" %}[출시 알림 신청]({{ app.notify_form_url }}){% elsif app.status != "beta_recruit" %}출시 알림 신청 곧 열려요{% endif %}
{% endif %}{% endfor %}

신청하신 정보는 회사 계정의 비공개 문서에만 보관하고, 이 홈페이지나 다른 곳에 공개하지 않습니다.
