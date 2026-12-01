---
layout: default
title: About Me
---

<section class="hero">
  <p class="links contact-row">
    <a class="btn sm c-mail" href="mailto:{{ site.author.email }}">✉ Email</a>
    <a class="btn sm c-github" href="https://github.com/{{ site.author.github }}" target="_blank" rel="noopener">GitHub ↗</a>
    <a class="btn sm c-linkedin" href="https://www.linkedin.com/in/%EB%8F%99%EA%B1%B4-%EC%9D%B4-5b73753a5/" target="_blank" rel="noopener">LinkedIn ↗</a>
  </p>
  <h1>안녕하세요,<br>이동건 (Ethan) 입니다.</h1>
  <p class="hero-sub">경상국립대학교 유통물류학 & 컴퓨터공학 복수전공</p>
  <p class="links">
    <a class="btn primary" href="{{ '/projects/' | relative_url }}">프로젝트 보기</a>
  </p>

</section>

<section class="section">
  <h2>소개</h2>
  <div class="prose">
    <p>유통물류학과 컴퓨터공학을 함께 공부하며 <b>"물류의 문제를 코드와 데이터로 푸는 사람"</b>이 되려고 합니다.</p>
    <p>소규모 식당의 재고를 지켜보고 발주 초안까지 만들어 주는 <a href="/projects/keeping/">Keeping</a>을 웹에서 모바일 앱까지 두 번 만들었습니다. 판단은 수요예측 모델이 하고 LLM은 설명만 하게 구조를 바꿔 비용과 안정성을 함께 잡았고, Purdue University 연구 프로그램에서는 예측을 최적화로 잇는 프로젝트를 했습니다.</p>
    <p>창업동아리 대표와 창업탐색팀 팀장으로 기획도 해 본 만큼, 현장의 언어와 개발자의 언어를 둘 다 쓰는 사람으로 재고 · 발주 · 수요예측 문제를 실제 서비스로 만들고 싶습니다.</p>
  </div>
</section>

<section class="section">
  <h2>관심 분야</h2>
  <p class="tags">
    <span class="tag lg">BigData</span><span class="tag lg">AI Agent</span><span class="tag lg">Computer Engineering</span><span class="tag lg">Distribution & Logistics</span>
  </p>
</section>

<section class="section">
  <h2>관심 직무</h2>
  <p class="tags">
    <span class="tag lg">물류 데이터 · AI 개발 (수요예측 · 최적화)</span><span class="tag lg">물류 시스템 개발 (WMS / ERP)</span><span class="tag lg">SCM · 수요기획 · 재고관리</span>
  </p>
</section>

<section class="section">
  <h2>기술 스택</h2>
  <dl class="skills">
    {% for g in site.data.skills %}
    <div><dt>{{ g.group }}</dt><dd>{% for s in g.items %}<span class="tag">{{ s }}</span>{% endfor %}</dd></div>
    {% endfor %}
  </dl>
</section>

<section class="section">
  <h2>최근 프로젝트</h2>
  <div class="grid-3">
    {% assign projects = site.projects | sort: "order" %}
    {% for p in projects limit: 3 %}{% include project-card.html p=p %}{% endfor %}
  </div>
  <p class="more"><a href="{{ '/projects/' | relative_url }}">전체 프로젝트 보기 →</a></p>
</section>
