---
layout: page
permalink: /publications/
title: publications
description: 
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->


<div class="publications">

{% bibliography %}

</div>
<style>
  /* number before the title */
  .publications .title[data-number]::before {
    content: "[" attr(data-number) "] ";
    color: var(--global-theme-color);
  }

  /* hide the left badge/thumbnail column */
  .publications ol.bibliography > li > .row > div:not(:has(.title)) {
    display: none;
  }

  /* let the text use that space, leaving room for the year on the right */
  @media (min-width: 576px) {
    .publications ol.bibliography > li > .row > div:has(.title) {
      flex: 0 0 83.333%;
      max-width: 83.333%;
    }
  }
</style>

<script>
  document.addEventListener("DOMContentLoaded", () => {
    const items = document.querySelectorAll(".publications ol.bibliography > li");
    items.forEach((li, i) => {
      const title = li.querySelector(".title");
      if (title) title.setAttribute("data-number", items.length - i);
    });
  });
</script>
