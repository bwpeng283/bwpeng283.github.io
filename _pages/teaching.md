---
layout: page
permalink: /teaching/
title: Teaching
description: University teaching, adult education, and international teacher training.
nav: true
nav_order: 2
calendar: false
---

{% include courses.liquid %}

<style>
  :root {
    --global-theme-color: #68ACE5;
    --global-hover-color: #68ACE5;
  }
    #navbar .navbar-brand,
  #navbar .navbar-brand span {
    font-weight: 700 !important;
  }
    .courses .year {
    color: #68ACE5;
    font-size: 1.6rem;
    font-weight: 700;
    border-bottom: 1px solid #68ACE5;
    padding-bottom: 8px;
    margin-top: 40px;
    margin-bottom: 22px;
  }

  .courses .course-item {
    border: 1px solid #e5e7eb;
    border-left: 4px solid #68ACE5;
    border-radius: 8px;
    padding: 22px;
    margin-bottom: 24px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.05);
    transition: box-shadow 0.2s ease;
  }

  .courses .course-item:hover {
    box-shadow: 0 4px 14px rgba(0,0,0,0.10);
  }

  .courses .course-title a {
    color: var(--global-text-color) !important;
    font-weight: 700 !important;
    font-size: 1.2rem;
  }

  .courses .course-meta {
    margin-top: 8px;
    margin-bottom: 12px;
  }

  .courses .course-instructor {
    color: #68ACE5;
    font-weight: 600;
  }

  .courses .course-description {
    line-height: 1.65;
  }
</style>

<script>
  document.querySelectorAll('#navbar a[href="/cv/"]').forEach(function(link) {
    link.href = "/assets/pdf/Baiwen_Peng_CV.pdf";
    link.setAttribute("download", "Baiwen_Peng_CV.pdf");
  });
</script>
