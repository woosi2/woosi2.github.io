---
layout: page
title: Research
permalink: /research/
description: Research projects on lipid membranes and metallic glasses, connecting microscopic structure and dynamics to macroscopic behavior through molecular simulation.
nav: true
nav_order: 2
_styles: |
  .post:has(.research-projects) > .post-header .post-title { font-weight: 700; }
  .post:has(.research-projects) > .post-header .post-description { max-width: 78ch; line-height: 1.75; margin-top: 0.75rem; }
  .research-projects { --research-muted: color-mix(in srgb, var(--global-text-color) 68%, var(--global-bg-color)); --research-border: color-mix(in srgb, var(--global-text-color) 13%, var(--global-bg-color)); --research-surface: color-mix(in srgb, var(--global-text-color) 3%, var(--global-bg-color)); margin-top: 2.75rem; }
  .research-projects .research-project-group + .research-project-group { margin-top: 3.5rem; }
  .research-projects .research-project-group > h2 { font-size: 1.5rem; font-weight: 600; line-height: 1.35; margin: 0 0 1.25rem; }
  .research-projects .research-project-card { scroll-margin-top: 6rem; display: grid; grid-template-columns: var(--visual-width, 38%) minmax(0, 1fr); overflow: hidden; border: 1px solid var(--research-border); border-radius: 4px; background: var(--global-bg-color); margin-bottom: 1.5rem; }
  .research-projects .research-project-card--text { grid-template-columns: minmax(0, 1fr); }
  .research-projects .research-project-visual { display: flex; flex-direction: column; justify-content: space-between; gap: 1rem; min-width: 0; margin: 1.6rem 0 1.5rem 1.5rem; }
  .research-projects .research-visual-item { margin: 0; }
  .research-projects .research-visual-row { display: flex; gap: 0.5rem; align-items: flex-start; }
  .research-projects .research-visual-row img { display: block; min-width: 0; width: 0; height: auto; }
  .research-projects .research-visual-item figcaption { margin-top: 0.45rem; font-size: 0.8rem; line-height: 1.6; color: var(--research-muted); text-align: center; }
  .research-projects .research-project-content { display: flex; flex-direction: column; min-width: 0; padding: 1.6rem 1.75rem 1.5rem; }
  .research-projects .research-project-content h3 { font-size: 1.35rem; font-weight: 700; line-height: 1.3; letter-spacing: -0.015em; margin: 0 0 0.5rem; }
  .research-projects .research-project-meta { display: flex; flex-wrap: wrap; align-items: center; gap: 0.5rem; font-size: 0.8rem; line-height: 1.65; margin: 0 0 1rem; color: var(--research-muted); }
  .research-projects .research-status { padding: 0 0.55rem; border: 1px solid var(--global-theme-color); border-radius: 999px; color: var(--global-theme-color); font-size: 0.75rem; }
  .research-projects .research-question { font-size: 0.98rem; line-height: 1.7; font-style: italic; margin: 0 0 1rem; padding-left: 0.8rem; border-left: 2px solid var(--global-theme-color); }
  .research-projects .research-findings-label { font-size: 0.8rem; font-weight: 600; letter-spacing: 0.06em; text-transform: uppercase; color: var(--research-muted); margin: 0 0 0.4rem; }
  .research-projects .research-findings { margin: 0 0 1.1rem; padding-left: 1.15rem; font-size: 0.93rem; line-height: 1.65; }
  .research-projects .research-findings li + li { margin-top: 0.35rem; }
  .research-projects .research-tags { display: flex; flex-wrap: wrap; gap: 0.4rem; list-style: none; margin: 0; padding: 0; }
  .research-projects .research-tags li { padding: 0.1rem 0.6rem; border-radius: 999px; background: var(--research-surface); border: 1px solid var(--research-border); font-size: 0.75rem; line-height: 1.6; color: var(--research-muted); }
  .research-projects .research-paper { grid-column: 1 / -1; margin: 0 1.75rem 1.4rem 1.5rem; padding-top: 0.8rem; border-top: 1px solid var(--research-border); font-size: 0.82rem; line-height: 1.6; color: var(--research-muted); }
  .research-projects .research-paper strong { color: var(--global-text-color); }
  .research-projects .research-details-toggle { align-self: flex-start; margin-top: auto; padding-top: 1rem; padding-bottom: 0; padding-left: 0; padding-right: 0; border: 0; background: transparent; color: var(--global-theme-color); font-family: inherit; font-size: 0.85rem; line-height: 1.6; cursor: pointer; text-decoration: underline; text-decoration-color: color-mix(in srgb, var(--global-theme-color) 40%, transparent); text-underline-offset: 0.25em; }
  .research-projects .research-details-toggle:hover, .research-projects .research-details-toggle[aria-expanded='true'] { text-decoration-color: currentColor; }
  .research-projects .research-project-details { grid-column: 1 / -1; overflow: hidden; border-top: 1px solid var(--research-border); background: var(--research-surface); }
  .research-projects .research-project-details[hidden] { display: none; }
  .research-projects .research-details-inner { padding: 1.75rem; }
  .research-projects .research-details-inner > p { max-width: 80ch; font-size: 0.95rem; line-height: 1.8; margin: 0 0 0.9rem; }
  .research-projects .research-details-inner > p strong { font-weight: 600; }
  .research-projects .research-detail-figures { display: flex; gap: 1.25rem; margin: 1.25rem 0 0; align-items: stretch; }
  .research-projects .research-details-inner > p + .research-detail-figures { margin-top: 1.5rem; }
  .research-projects .research-detail-figures figure { min-width: 0; width: 0; margin: 0; padding: 0.75rem; background: var(--global-bg-color); border: 1px solid var(--research-border); border-radius: 4px; }
  .research-projects .research-detail-figures img { display: block; width: 100%; height: auto; }
  .research-projects .research-detail-figures figcaption { font-size: 0.8rem; line-height: 1.6; margin-top: 0.65rem; color: var(--research-muted); text-align: center; }
  .research-projects .research-project-group--additional > h2 { font-size: 1.35rem; }
  .research-projects .research-project-group--additional .research-project-content { padding: 1.4rem 1.5rem; }
  .research-projects .research-project-group--additional .research-project-content h3 { font-size: 1.15rem; line-height: 1.4; }
  .research-projects .research-project-group--additional .research-question { font-style: normal; border-left: none; padding-left: 0; margin-bottom: 0; font-size: 0.93rem; }
  @media (min-width: 768px) and (max-width: 899px) {
    .research-projects .research-project-visual { justify-content: flex-start; }
  }
  @media (max-width: 767px) {
    .research-projects { margin-top: 2rem; }
    .research-projects .research-project-card { grid-template-columns: minmax(0, 1fr); }
    .research-projects .research-project-visual { margin: 1.25rem 1.25rem 0; }
    .research-projects .research-project-group--featured .research-project-visual { max-width: 30rem; }
    .research-projects .research-project-content, .research-projects .research-project-group--additional .research-project-content { padding: 1.25rem; }
    .research-projects .research-project-content h3 { font-size: 1.2rem; line-height: 1.35; }
    .research-projects .research-paper { margin: 0 1.25rem 1.25rem; }
    .research-projects .research-details-inner { padding: 1.25rem; }
    .research-projects .research-detail-figures { flex-direction: column; }
    .research-projects .research-detail-figures figure { width: 100%; }
  }
---

<!-- Content lives in _data/research.yml. -->
<div class="research-projects">
  {% assign groups = 'featured,additional' | split: ',' %}
  {% for group in groups %}
  {% assign projects = site.data.research.projects | where: 'group', group %}
  {% if projects.size > 0 %}
  <section class="research-project-group research-project-group--{{ group }}" aria-labelledby="{{ group }}-research-heading">
    <h2 id="{{ group }}-research-heading">{% if group == 'featured' %}Featured Research{% else %}Additional Research Projects{% endif %}</h2>
    {% for project in projects %}
    <article class="research-project-card{% unless project.visual %} research-project-card--text{% endunless %}" id="{{ project.id }}" aria-labelledby="{{ project.id }}-title"{% if project.visual_width %} style="--visual-width: {{ project.visual_width }}"{% endif %}>
      {% if project.visual %}
      <div class="research-project-visual">
        {% for row in project.visual %}
        <figure class="research-visual-item">
          <div class="research-visual-row">
            {% for img in row.images %}
            <img src="{{ img.src | relative_url }}" alt="{{ img.alt | escape }}" style="flex: {{ img.ratio }} 1 0%" loading="lazy" data-zoomable>
            {% endfor %}
          </div>
          {% if row.caption %}<figcaption>{{ row.caption }}</figcaption>{% endif %}
        </figure>
        {% endfor %}
      </div>
      {% endif %}
      <div class="research-project-content">
        <h3 id="{{ project.id }}-title">{{ project.title }}</h3>
        <p class="research-project-meta">
          <span>{{ project.period }}{% if project.funding %} · {{ project.funding }}{% endif %}</span>
          {% if project.status %}<span class="research-status">{{ project.status }}</span>{% endif %}
        </p>
        <p class="research-question">{{ project.question }}</p>
        {% if project.findings %}
        <p class="research-findings-label">Key findings</p>
        <ul class="research-findings">
          {% for finding in project.findings %}
          <li>{{ finding }}</li>
          {% endfor %}
        </ul>
        {% endif %}
        {% if project.methods %}
        <ul class="research-tags" aria-label="Methods">
          {% for method in project.methods %}
          <li>{{ method }}</li>
          {% endfor %}
        </ul>
        {% endif %}
        {% if project.details %}
        <button class="research-details-toggle" type="button" aria-expanded="false" aria-controls="{{ project.id }}-details">More details ↓</button>
        {% endif %}
      </div>
      {% if project.paper %}<p class="research-paper">{{ project.paper }}</p>{% endif %}
      {% if project.details %}
      <div class="research-project-details" id="{{ project.id }}-details" hidden>
        <div class="research-details-inner">
          {% for paragraph in project.details %}
          <p>{{ paragraph }}</p>
          {% endfor %}
          {% for row in project.figure_rows %}
          <div class="research-detail-figures">
            {% for figure in row %}
            <figure style="flex: {{ figure.ratio }} 1 0%"><img src="{{ figure.image | relative_url }}" alt="{{ figure.alt | escape }}" loading="lazy" data-zoomable>{% if figure.caption %}<figcaption>{{ figure.caption }}</figcaption>{% endif %}</figure>
            {% endfor %}
          </div>
          {% endfor %}
        </div>
      </div>
      {% endif %}
    </article>
    {% endfor %}
  </section>
  {% endif %}
  {% endfor %}
</div>

<script>
  // "More details" panels: expand and collapse with a short height animation.
  (() => {
    const animations = new WeakMap();
    function setExpanded(button, expanded) {
      const panel = document.getElementById(button.getAttribute("aria-controls"));
      animations.get(panel)?.cancel();
      button.setAttribute("aria-expanded", String(expanded));
      button.textContent = expanded ? "Less ↑" : "More details ↓";
      panel.hidden = false;
      if (window.matchMedia("(prefers-reduced-motion: reduce)").matches) {
        panel.hidden = !expanded;
        return;
      }
      const height = panel.scrollHeight;
      const animation = panel.animate([{ height: expanded ? "0px" : `${height}px` }, { height: expanded ? `${height}px` : "0px" }], {
        duration: 200,
        easing: "ease-out",
      });
      animations.set(panel, animation);
      animation.onfinish = () => {
        panel.hidden = !expanded;
        animations.delete(panel);
      };
    }
    document.querySelectorAll(".research-details-toggle").forEach((button) => {
      button.addEventListener("click", () => setExpanded(button, button.getAttribute("aria-expanded") !== "true"));
    });
    // Arriving from a link such as /research/#vesicle-equilibration opens that card's details.
    const target = location.hash && document.getElementById(location.hash.slice(1));
    const toggle = target && target.querySelector(".research-details-toggle");
    if (toggle) {
      setExpanded(toggle, true);
      // Scroll after the page's own load handlers, leaving room for the fixed navbar.
      window.addEventListener("load", () => setTimeout(() => window.scrollTo({ top: target.getBoundingClientRect().top + window.scrollY - 80 }), 50));
    }
  })();
</script>
