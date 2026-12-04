---
layout: about
title: about
permalink: /
subtitle: PhD Research Scholar · Computer Engineering

selected_papers: false
social: false

announcements:
  enabled: false
  scrollable: true
  limit: 3

latest_posts:
  enabled: false
---

<style>
  .post {
    max-width: 1040px;
    margin-inline: auto;
  }

  .scholar-profile {
    display: grid;
    grid-template-columns: 172px minmax(0, 1fr);
    align-items: center;
    gap: 1.5rem;
    max-width: 920px;
    margin: 0 auto 2rem;
    padding-bottom: 1.5rem;
    border-bottom: 1px solid var(--global-divider-color);
  }

  .scholar-profile__portrait {
    width: 172px;
    aspect-ratio: 4 / 5;
    overflow: hidden;
    border: 1px solid var(--global-divider-color);
    border-radius: 4px;
    background: var(--global-card-bg-color, #fff);
  }

  .scholar-profile__portrait img {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center 28%;
  }

  .scholar-profile__copy {
    min-width: 0;
  }

  .scholar-profile__copy p {
    margin: 0 0 0.9rem;
    line-height: 1.65;
    text-align: left;
  }

  .scholar-profile__links {
    display: flex;
    flex-wrap: wrap;
    gap: 0.35rem 0.75rem;
    font-size: 0.9rem;
  }

  @media (max-width: 640px) {
    .scholar-profile {
      grid-template-columns: 1fr;
      gap: 1rem;
      margin-bottom: 1.5rem;
    }

    .scholar-profile__portrait {
      width: 142px;
      margin: 0 auto;
    }
  }
</style>

<div class="scholar-profile">
  <div class="scholar-profile__portrait">
    <img src="{{ '/assets/img/prof_pic.jpeg' | relative_url }}" alt="Portrait of Sambou KONE" loading="eager">
  </div>
  <div class="scholar-profile__copy">
    <p>I am <strong>Sambou KONE</strong>, a PhD Research Scholar in Computer Engineering at Alliance University, School of Advanced Computing (ASAC), Bangalore. My research focuses on cyber-physical systems, embodied AI, and autonomous decision-making, with an emphasis on building intelligent systems that can perceive, reason, and act reliably in real-world environments under uncertainty. I am particularly interested in the integration of learning, perception, and control for robust deployment in dynamic and physically grounded settings.</p>
    <p class="scholar-profile__links"><a href="mailto:ksambouphd726@stu.alliance.edu.in">Email</a><a href="{{ '/docs/' | relative_url }}">Research</a><a href="{{ '/cv/' | relative_url }}">CV</a><a href="{{ '/publications/' | relative_url }}">Publications</a><a href="{{ '/projects/' | relative_url }}">Projects</a></p>
  </div>
</div>

## Research focus

Themes include cyber-physical systems, embodied AI, multimodal intelligence, edge and IoT, and autonomous systems in real-world settings. The full profile — organized by area, with links to publications and code — is on the <a href="{{ '/docs/' | relative_url }}">docs</a> page.

## Education

**PhD, Computer Engineering** — Alliance University, School of Advanced Computing (ASAC), Bangalore, 2026 to present

**B.Tech, Electronics & Communication Engineering** — Jain University × Texas Instruments, Bangalore, 2020–2024

**B.Eng., Computer & Telecom Engineering** — ENI-ABT, Bamako, 2016–2019

See <a href="{{ '/cv/' | relative_url }}">CV</a> for the full academic and professional background.

---

I am interested in collaborations on embodied perception, multimodal learning, and the real-world deployment of autonomous intelligent systems.

<h2><a href="{{ '/publications/' | relative_url }}" style="color: inherit">selected publications</a></h2>

{% include selected_papers.liquid %}

<div style="margin: 3rem 0 2rem; padding: 2rem 0; border-top: 1px solid var(--global-divider-color); text-align: center;">
  <a href="https://mapmyvisitors.com/web/1c9uh" title="Visit tracker" target="_blank" rel="noopener noreferrer">
    <img src="https://mapmyvisitors.com/map.png?d=vgMAX93l0ktqmgsxH8qcH3z3qDrLhSQ9t3jsXYu9J08&amp;cl=ffffff" alt="Visitor map showing visits around the world" loading="lazy" decoding="async" style="width: 60px; max-width: 100%; height: auto;">
  </a>
  <p style="margin: 0.75rem 0 0;"><a href="https://mapmyvisitors.com/web/1c9uh" title="Open visitor map and statistics" target="_blank" rel="noopener noreferrer">Open visitor map</a></p>
</div>
