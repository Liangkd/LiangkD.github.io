---
layout: page
permalink: /publications/
title: publications
description: Grouped by authorship and listed in reverse chronological order. My name is underlined.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

See also my <a href="https://scholar.google.com/citations?user=Ocz9h0sAAAAJ&hl=en">Google Scholar</a> profile.

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

<h2 style="margin-top: 2.5rem; color: var(--global-theme-color);">First-author publications</h2>

{% bibliography --query @*[firstauthor=true] %}

<h2 style="margin-top: 4rem; color: var(--global-theme-color);">Co-authored publications</h2>

{% bibliography --query @*[firstauthor=false] %}

</div>
