---
layout: page
permalink: /teaching/
title: Teaching
description: University teaching, and educational workshops.
nav: true
nav_order: 2
calendar: false
---

This page provides an overview of my teaching experience, including university courses, and educational workshops.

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
</style>

<script>
  document.querySelectorAll('#navbar a[href="/cv/"]').forEach(function(link) {
    link.href = "/assets/pdf/Baiwen_Peng_CV.pdf";
    link.setAttribute("download", "Baiwen_Peng_CV.pdf");
  });
</script>
