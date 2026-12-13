---
layout: about
title: About
permalink: /
subtitle: Master's Student in Physical Chemistry

profile:
  align: right
  image: prof_pic.jpeg
  image_circular: false
  more_info: >
    <p>Department of Chemistry</p>
    <p>Sogang University</p>
    <p>Seoul, Republic of Korea</p>
    <p class="profile-advisor"><span class="profile-metadata-label">Advisor:</span> Bong June Sung</p>

selected_papers: true
social: true

announcements:
  enabled: true
  scrollable: true
  limit: 3

latest_posts:
  enabled: false
  scrollable: true
  limit: 3
---

I am a Master's student in the Department of Chemistry at Sogang University.

My research interests lie in **soft matter**, **statistical mechanics**, and **molecular simulation (MD/MC)**. I am particularly interested in understanding the structural and dynamical behavior of complex systems, such as lipid membranes, polymers, electrolytes, and metallic glasses. This is why I am drawn to molecular simulation and fascinated by statistical mechanics, which allow me to explore the microstates of these systems and connect them to macroscopic structural and dynamical properties.

<style>
  .research details {
    margin: 0.6rem 0;
    border: 1px solid var(--global-divider-color);
    border-left: 4px solid var(--global-theme-color);
    border-radius: 6px;
  }
  .research summary {
    position: relative;
    padding: 0.6rem 6rem 0.6rem 0.9rem;
    cursor: pointer;
    list-style: none;
  }
  .research summary::-webkit-details-marker {
    display: none;
  }
  .research summary::before {
    content: "▸";
    display: inline-block;
    margin-right: 0.5rem;
    color: var(--global-theme-color);
    transition: transform 0.2s;
  }
  .research details[open] summary::before {
    transform: rotate(90deg);
  }
  .research summary::after {
    content: "Read more";
    position: absolute;
    top: 0.75rem;
    right: 0.9rem;
    font-size: 0.85em;
    color: var(--global-theme-color);
  }
  .research details[open] summary::after {
    content: "Show less";
  }
  .research summary .sub {
    display: block;
    padding-left: 1.1rem;
    color: var(--global-text-color-light);
  }
  .post > article > h2 {
    margin-top: 2.5rem;
  }
  .research summary:hover {
    background-color: var(--global-divider-color);
  }
  .research details > p {
    padding: 0 0.9rem 0.6rem;
    margin: 0;
  }
  .research details > p.research-links {
    font-size: 0.9rem;
    text-align: right;
  }
  @media (min-width: 576px) {
    .post > article > .profile {
      width: 26.25%;
    }
    .post > article > .profile img {
      width: 87.5%; /* advisor line ends level with the bottom of the second research box */
    }
    .post > article > *:not(.profile) {
      margin-right: calc(26.25% + 3rem);
    }
    .post > article > .more-link,
    .post > article > h2:has(+ .news),
    .post > article > .news,
    .post > article > h2:has(+ .publications),
    .post > article > .publications {
      margin-right: 0;
    }
  }
  .news th {
    width: 1% !important;
    white-space: nowrap;
    padding-right: 1.5rem;
  }
  .profile .more-info {
    font-family: inherit;
    font-size: 0.9rem;
    font-weight: 400;
    line-height: 1.55;
    margin-top: 0.75rem;
  }
  .profile .more-info p {
    display: block;
  }
  .profile .more-info .profile-metadata-label {
    font-weight: 500;
  }
  .profile .more-info .profile-advisor {
    margin-top: 0.65rem;
  }
  .post > .post-header .post-title {
    font-weight: 700;
  }
  .post > .post-header {
    padding-bottom: 0.75rem;
    margin-bottom: 1.25rem;
    border-bottom: 1px solid var(--global-divider-color);
  }
  .post > article > p:first-of-type {
    margin-top: 0;
  }
  .publications .abbr {
    display: none;
  }
  .publications .col-sm-8 {
    flex: 0 0 100%;
    max-width: 100%;
  }
  .post > article > h2 {
    text-transform: capitalize;
  }
  .more-link {
    margin-top: 0.25rem;
    text-align: right;
    font-size: 0.9rem;
  }
</style>

<script>
  // "more" links under the news and selected publications sections, which the layout renders after this content.
  document.addEventListener("DOMContentLoaded", () => {
    const more = (sel, href, text) =>
      document.querySelector(sel)?.insertAdjacentHTML("afterend", `<p class="more-link"><a href="${href}">${text} &rarr;</a></p>`);
    more(".post > article > .news", "{{ '/news/' | relative_url }}", "All news");
    more(".post > article > .publications", "{{ '/publications/' | relative_url }}", "All publications");
  });
</script>

Currently, my research follows two directions:

<div class="research" markdown="1">

<details markdown="1">
<summary><b>Lipid vesicles</b><span class="sub">curvature-induced leaflet asymmetry and vesicle equilibration</span></summary>

I study how membrane curvature induces asymmetry in cholesterol flip-flop dynamics and phase behavior in DPPC/cholesterol vesicles. Building on the asymmetry found in binary vesicles, I am extending my research to more complex ternary vesicles known to form raft-like domains. To investigate phase behavior in these systems under well-defined equilibrium conditions, I am currently developing a vesicle equilibration methodology based on hybrid Monte Carlo–molecular dynamics.

<p class="research-links">Details: <a href="{{ '/research/' | relative_url }}#vesicle-leaflet-asymmetry">leaflet asymmetry</a>, <a href="{{ '/research/' | relative_url }}#vesicle-equilibration">vesicle equilibration</a></p>

</details>

<details markdown="1">
<summary><b>Metallic glasses</b><span class="sub">fatigue behavior with machine-learning interatomic potentials</span></summary>

The general mechanism underlying the low fatigue limit of metallic glasses remains unclear. To investigate this problem across a broad range of compositions, I developed a machine-learning interatomic potential (MLIP) trained on DFT data. I am now studying the relationship between local atomic structure and atomic rearrangements to uncover the microscopic mechanisms of fatigue in metallic glasses.

<p class="research-links"><a href="{{ '/research/' | relative_url }}#metallic-glass-fatigue">Details</a></p>

</details>

</div>
