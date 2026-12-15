---
layout: page
permalink: /publications/
title: Publications
description:
nav: true
nav_order: 1
---

<div class="publications">

<h2><strong><em>Comparative and International Education</em></strong></h2>

{% bibliography --query @*[category=cie] --group_by none %}

<h2><strong><em>Evaluation and Community-Based Research</em></strong></h2>

{% bibliography --query @*[category=evaluation] --group_by none %}

</div>

<style>
  :root {
    --global-theme-color: #68ACE5;
    --global-hover-color: #68ACE5;
  }

  .publications h2 {
    margin-top: 40px;
    margin-bottom: 25px;
  }

    @media (min-width: 576px) {
    .publications .bibliography .abbr {
      flex: 0 0 28% !important;
      max-width: 28% !important;
    }

    .publications .bibliography .abbr + div {
      flex: 1 !important;
      max-width: none !important;
      min-width: 0;
    }
  }

  .publications .bibliography .abbr .badge {
    white-space: nowrap !important;
    font-size: 11px !important;
    padding: 5px 6px;
    width: 100%;
  }
    .publications .author > em {
    font-weight: 700 !important;
    font-style: normal !important;
    border-bottom: none !important;
  }
  .publications .bibliography .title {
    font-weight: 800 !important;
    font-size: 1.08em !important;
    line-height: 1.4;
  }

  .publications .author em {
    font-weight: 700 !important;
    font-style: normal !important;
    border-bottom: none !important;
    text-decoration: none !important;
  }
    #navbar .navbar-brand,
  #navbar .navbar-brand span {
    font-weight: 700 !important;
  }
</style>

<script>
  document.querySelectorAll('#navbar a[href="/cv/"]').forEach(function(link) {
    link.href = "/assets/pdf/Baiwen_Peng_CV.pdf";
    link.setAttribute("download", "Baiwen_Peng_CV.pdf");
  });
</script>
