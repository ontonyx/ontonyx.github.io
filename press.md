---
layout: page
title: 보도 자료실
permalink: /press/
kicker: 기자·블로거·크리에이터를 위한 자료
description: 온토닉스와 앱 소개 자료 — 로고, 회사 소개, 앱 소개와 화면.
---

# 보도 자료실

기사, 블로그 글, 영상에 자유롭게 쓰실 수 있는 자료입니다. 더 필요한 것이 있으면 <a href="mailto:{{ site.contact_email }}">{{ site.contact_email }}</a>으로 알려 주세요.

## 회사 소개 (한 단락)

> 온토닉스(Ontonyx)는 한 사람이 만드는 작은 앱 회사입니다. 아이를 키우는 아빠인 대표가 기획부터 개발, 문의 답장까지 직접 하며, 매일 겪는 작은 불편 하나를 분명하게 바꾸는 앱을 만듭니다.

## 로고

<div class="two">
  <div style="background: #FFFFFF; color: #111318; border-radius: 16px; padding: 28px; display: flex; align-items: center; gap: 12px">{% include logo.html size=56 %}<span class="wordmark" style="font-size: 30px">Ontonyx</span></div>
  <div style="background: #0B0D12; border: 1px solid #3A404D; color: #F4F3EF; border-radius: 16px; padding: 28px; display: flex; align-items: center; gap: 12px">{% include logo.html size=56 %}<span class="wordmark" style="font-size: 30px">Ontonyx</span></div>
</div>

- [밝은 바탕용 마크 (SVG)]({{ '/assets/brand/ontonyx-mark.svg' | relative_url }})
- [어두운 바탕용 마크 (SVG)]({{ '/assets/brand/ontonyx-mark-on-dark.svg' | relative_url }})
- 글자 "Ontonyx"는 Sora Bold 글꼴입니다. 로고의 모양과 비율은 바꾸지 말아 주세요.

## 앱

{% for app in site.data.apps %}{% unless app.status == "idea" %}
### {{ app.name_ko }} ({{ app.name_en }})

{{ app.tagline }} {{ app.summary }}

- 상태: {% include status-chip.html app=app %}
- 앱 소개: [{{ site.url }}/{{ app.id }}/]({{ '/' | append: app.id | append: '/' | relative_url }})
- [앱 아이콘]({{ app.icon | relative_url }}) · [대표 그림]({{ app.mascot | relative_url }}){% if app.screenshots.size > 0 %} · 화면: {% for s in app.screenshots %}[{{ forloop.index }}]({{ s | relative_url }}) {% endfor %}{% endif %}
{% endunless %}{% endfor %}

## 보도자료

출시 소식이 나오면 이곳에 올립니다.
