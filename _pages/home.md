---
title: "Home"
layout: homelay
permalink: /
---

<h1 class="home-hero">{{ site.name }}</h1>
<p class="home-hero-sub">{{ site.title }}, {{ site.institution }}</p>

<!-- Minimal animated mark: two circles gradually moving into connection. -->
<div class="hero-animation" aria-hidden="true">
  <svg class="hero-merge-logo" viewBox="0 0 320 120" xmlns="http://www.w3.org/2000/svg">
    <ellipse class="merge-overlap" cx="160" cy="60" rx="0" ry="38" />
    <circle class="merge-circle merge-circle-left" cx="90" cy="60" r="42" />
    <circle class="merge-circle merge-circle-right" cx="230" cy="60" r="42" />
    <ellipse class="merge-overlap merge-overlap-front" cx="160" cy="60" rx="0" ry="38" />
  </svg>
</div>

<!-- Research-area chips (link to /projects) -->
<div class="chip-container" markdown="0">
<a href="{{ '/projects' | relative_url }}" class="chip">Social Psychology</a>
<a href="{{ '/projects' | relative_url }}" class="chip">Conflict and Reconciliation</a>
<a href="{{ '/projects' | relative_url }}" class="chip">Interventions</a>
<a href="{{ '/projects' | relative_url }}" class="chip">Intergroup Relations</a>
<a href="{{ '/projects' | relative_url }}" class="chip">Social Identity</a>
</div>

<div class="research-intro" markdown="0" aria-labelledby="research-intro-title">
  <div class="research-intro-copy">
    <p class="research-intro-eyebrow">Our research · Social change</p>
    <h2 id="research-intro-title">We study how societies can move beyond conflict.</h2>
    <p class="research-intro-description">Our research aims to understand the psychological processes and mechanisms that improve intergroup relations in societies affected or threatened by conflict. Using experimental methods across different social contexts, we study attitudes and emotions to develop effective intergroup interventions that promote positive social change.</p>
    <div class="research-intro-actions">
      <a class="research-intro-primary" href="{{ '/projects' | relative_url }}">Explore our research <span aria-hidden="true">→</span></a>
      <a class="research-intro-secondary" href="{{ '/team' | relative_url }}">Meet the team <span aria-hidden="true">↗</span></a>
    </div>
  </div>
  <div class="research-intro-mark" aria-hidden="true">
    <span class="research-intro-mark-line"></span>
    <span class="research-intro-mark-label">Understanding relations.<br>Enabling change.</span>
  </div>
</div>


{% capture selected %}{% bibliography --query @*[selected=true] %}{% endcapture %}
{% if selected contains "pub-entry" %}
## Selected publications

<div class="section-card selected-pubs" markdown="0">
{{ selected }}
<p style="margin: var(--space-4) 0 0;"><a href="{{ '/publications' | relative_url }}">All publications &rarr;</a></p>
</div>
{% endif %}
