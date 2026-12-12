---
layout: default
title: About Me
---

<section class="hero">
<div class="hero-text">
  <p class="links contact-row">
    <a class="btn sm c-mail" href="mailto:{{ site.author.email }}">✉ Email</a>
    <a class="btn sm c-github" href="https://github.com/{{ site.author.github }}" target="_blank" rel="noopener">GitHub ↗</a>
    <a class="btn sm c-linkedin" href="https://www.linkedin.com/in/%EB%8F%99%EA%B1%B4-%EC%9D%B4-5b73753a5/" target="_blank" rel="noopener">LinkedIn ↗</a>
  </p>
  <h1>안녕하세요,<br>이동건 (Ethan) 입니다.</h1>
  <p class="hero-sub">경상국립대학교 스마트유통물류학과 & 컴퓨터공학 복수전공</p>
  <p class="links">
    <a class="btn primary" href="{{ '/projects/' | relative_url }}">프로젝트 보기</a>
  </p>
</div>
<img class="hero-photo" src="{{ '/assets/img/profile.jpg' | relative_url }}" alt="이동건 증명사진" width="591" height="787">
</section>

<section class="section">
  <h2>소개</h2>
  <div class="prose">
    <p><b>현장의 비효율을 데이터와 최적화 시스템으로 풀어내는 사람</b>이 되고자 합니다.</p>
    <p>유통 · 물류 도메인 지식과 컴퓨터공학 역량을 결합해 데이터 예측을 실제 운영의 의사결정으로 연결하는 솔루션을 고민합니다. 소규모 식당 재고 · 발주 비서 <a href="/projects/keeping/">Keeping</a>을 개발하고, Purdue 연구 프로그램에서 예측과 수리적 최적화를 결합하는 방법론을 연구했습니다.</p>
  </div>
</section>

<section class="section">
  <h2>관심 분야</h2>
  <p class="tags">
    <span class="tag lg">Distribution & Logistics</span><span class="tag lg">Big Data</span><span class="tag lg">AI Agent</span><span class="tag lg">Optimization</span>
  </p>
</section>

<section class="section">
  <h2>관심 직무</h2>
  <div class="prose">
    <ul>
      <li>데이터 분석가 · 데이터 사이언티스트 (물류 수요예측 · 최적화)</li>
      <li>AI 엔지니어 (예측 · 추천 모델을 서비스 기능으로 구현)</li>
      <li>FDE (Forward Deployed Engineer) · 신규 서비스 개발 (현장 문제 정의부터 MVP 구축까지)</li>
      <li>물류 시스템 개발자 (WMS · ERP)</li>
      <li>SCM · 수요기획 (재고 · 발주 계획)</li>
    </ul>
  </div>
</section>

<section class="section">
  <h2>최근 프로젝트</h2>
  <div class="grid-3">
    {% assign projects = site.projects | sort: "order" %}
    {% for p in projects limit: 3 %}{% include project-card.html p=p %}{% endfor %}
  </div>
  <p class="more"><a href="{{ '/projects/' | relative_url }}">전체 프로젝트 보기 →</a></p>
</section>
