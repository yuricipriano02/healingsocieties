---
title: "Home"
layout: homelay
permalink: /
---

<h1 class="home-hero">{{ site.name }}</h1>
<p class="home-hero-sub">{{ site.title }}</p>

<!-- Minimal animated mark: two circles gradually moving into connection. -->
<div class="hero-animation" aria-hidden="true">
  <svg class="hero-merge-logo" viewBox="0 0 320 120" xmlns="http://www.w3.org/2000/svg">
    <circle class="merge-circle merge-circle-left" cx="90" cy="60" r="42" />
    <circle class="merge-circle merge-circle-right" cx="230" cy="60" r="42" />
    <ellipse class="merge-overlap merge-overlap-front" cx="160" cy="60" rx="0" ry="38" />
  </svg>
</div>

<div class="research-intro research-intro-split" markdown="0" aria-label="Who we are and what we do">
  <section class="research-intro-section" aria-labelledby="who-we-are-title">
    <p class="research-intro-eyebrow">The group · Our identity</p>
    <h2 id="who-we-are-title">Who we are</h2>
    <p class="research-intro-description">We are the Intergroup Relations and Social Change research group. We bring together researchers interested in understanding how people relate across group boundaries, and how these relations can change in societies affected or threatened by conflict.</p>
    <a class="research-intro-secondary" href="{{ '/team' | relative_url }}">Meet the team <span aria-hidden="true">↗</span></a>
  </section>
  <section class="research-intro-section" aria-labelledby="what-we-do-title">
    <p class="research-intro-eyebrow">Our work · Social change</p>
    <h2 id="what-we-do-title">What we do</h2>
    <p class="research-intro-description">We investigate the psychological processes and mechanisms that shape intergroup relations. Using experimental methods across social contexts, we study attitudes and emotions and develop evidence-based interventions that can promote more constructive relations and positive social change.</p>
    <a class="research-intro-primary" href="{{ '/projects' | relative_url }}">Explore our research <span aria-hidden="true">→</span></a>
  </section>
</div>

{% capture selected %}{% bibliography --query @*[selected=true] %}{% endcapture %}
{% if selected contains "pub-entry" %}
## Selected publications

<div class="section-card selected-pubs" markdown="0">
{{ selected }}
<p style="margin: var(--space-4) 0 0;"><a href="{{ '/publications' | relative_url }}">All publications &rarr;</a></p>
</div>
{% endif %}
