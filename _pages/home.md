---
title: "Home"
layout: homelay
permalink: /
---

<h1 class="home-hero">{{ site.name }}</h1>
<p class="home-hero-sub">{{ site.title }}, {{ site.institution }}</p>

<!-- Animated line-art motif: a visual metaphor for connection and reconciliation. -->
<div class="hero-animation" aria-hidden="true">
  <svg class="hero-weave" viewBox="0 0 900 230" fill="none" xmlns="http://www.w3.org/2000/svg">
    <path class="weave-line weave-line-a" d="M92 116C166 14 282 14 356 116S546 218 620 116 764 14 838 116" />
    <path class="weave-line weave-line-b" d="M92 116C166 218 282 218 356 116S546 14 620 116 764 218 838 116" />
    <path class="weave-line weave-line-c" d="M92 116H808M356 116C356 65 397 35 450 35S544 65 544 116 503 197 450 197 356 167 356 116Z" />
    <circle class="weave-node node-a" cx="92" cy="116" r="7" />
    <circle class="weave-node node-b" cx="356" cy="116" r="7" />
    <circle class="weave-node node-c" cx="544" cy="116" r="7" />
    <circle class="weave-node node-d" cx="808" cy="116" r="7" />
  </svg>
</div>

<!-- Research-area chips (link to /projects) -->
<div class="chip-container" markdown="0">
<a href="{{ '/projects' | relative_url }}" class="chip">Social Psychology</a>
<a href="{{ '/projects' | relative_url }}" class="chip">Conflict and Reconciliation</a>
<a href="{{ '/projects' | relative_url }}" class="chip">Interventions</a>
<a href="{{ '/projects' | relative_url }}" class="chip">Group Dynamics</a>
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
