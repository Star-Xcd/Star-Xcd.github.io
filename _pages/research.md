---
title: "Research"
permalink: /research/
layout: single
author_profile: true
classes: wide compact-content hide-page-title
excerpt: "Publications and selected research projects by Chendong Xin."
---

<div class="research-list" data-research-list>
  <div class="research-filter" role="group" aria-label="Filter research items">
    <button class="research-filter__button is-active" type="button" data-filter="major" aria-pressed="true">Major</button>
    <button class="research-filter__button" type="button" data-filter="all" aria-pressed="false">Show all</button>
  </div>

  <article class="research-item" data-scope="major">
    <img class="research-item__teaser" src="{{ '/assets/images/cr-dagger-teaser.png' | relative_url }}" width="1431" height="495" alt="CR-DAgger overview showing human motion and force corrections, the residual policy update, and robot deployment for book and belt manipulation.">
    <div class="research-item__details">
      <h2><a href="https://compliant-residual-dagger.github.io/">Compliant Residual DAgger: Improving Real-World Contact-Rich Manipulation with Human Corrections</a></h2>
      <p class="research-item__authors"><a href="https://xxm19.github.io/">Xiaomeng Xu</a>*, <a href="https://yifan-hou.github.io/">Yifan Hou</a>*, <strong>Chendong Xin</strong>, <a href="https://lzylucy.github.io/">Zeyi Liu</a>, and <a href="https://shurans.github.io/">Shuran Song</a></p>
      <p class="research-item__venue"><strong>International Journal of Robotics Research, 2026</strong> · Human-to-Robot Workshop at CoRL 2025, Best Paper</p>
      <p class="research-item__links"><a href="https://compliant-residual-dagger.github.io/">Website</a><span>·</span><a href="https://arxiv.org/abs/2506.16685">Paper</a><span>·</span><a href="https://github.com/yifan-hou/cr-dagger">Code</a></p>
      <p class="research-item__tldr"><strong>TL;DR:</strong> A compliant intervention interface and residual policy enable robots to learn precise, contact-rich manipulation from minimal human correction data.</p>
    </div>
  </article>

  <article class="research-item" data-scope="major">
    <video class="research-item__teaser" autoplay controls muted loop playsinline aria-label="Dexterous retargeting pick-and-place demonstration at 5× speed">
      <source src="{{ '/assets/videos/retargeting-teaser-5x.mp4' | relative_url }}" type="video/mp4">
      <a href="{{ '/assets/videos/retargeting-teaser-5x.mp4' | relative_url }}">Watch the dexterous retargeting demonstration at 5× speed</a>
    </video>
    <div class="research-item__details">
      <h2><a href="https://mingrui-yu.github.io/retargeting/">Analyzing Key Objectives in Human-to-Robot Retargeting for Dexterous Manipulation</a></h2>
      <p class="research-item__authors"><strong>Chendong Xin*</strong>, <a href="https://mingrui-yu.github.io/">Mingrui Yu</a>*, <a href="https://director-of-g.github.io/">Yongpeng Jiang</a>, Zhefeng Zhang, and <a href="https://sites.google.com/view/homepageoflixiang/home">Xiang Li</a></p>
      <p class="research-item__venue"><strong>IEEE Robotics and Automation Practice, 2025</strong> · ICRA 2025 Workshop on Handy Moves</p>
      <p class="research-item__links"><a href="https://mingrui-yu.github.io/retargeting/">Website</a><span>·</span><a href="https://arxiv.org/pdf/2506.09384">Paper</a><span>·</span><a href="https://github.com/Mingrui-Yu/retargeting">Code</a></p>
      <p class="research-item__tldr"><strong>TL;DR:</strong> A unified formulation and real-world ablation study reveal which objectives matter most when retargeting human hand motion to robot hands.</p>
    </div>
  </article>

  <article class="research-item" data-scope="all" hidden>
    <img class="research-item__teaser" src="{{ '/assets/images/rgmc-figure-1.png' | relative_url }}" width="978" height="548" loading="lazy" alt="RGMC system overview showing the UR5 arm and its hybrid gripper, suction cup, and electromagnet picking objects from clutter.">
    <div class="research-item__details">
      <h2><a href="https://drive.google.com/file/d/1JeVUZnuA85vtoRfEPpvAHd7XtUSx0bg3/view">Hybrid Gripper and Adaptive Strategy for Robust Grasping in Clutter: RGMC Champion Solution</a></h2>
      <p class="research-item__authors">Shihefeng Wang*, <strong>Chendong Xin*</strong>, Zhefeng Zhang, Gongrui Ma, and <a href="https://sites.google.com/view/homepageoflixiang/home">Xiang Li</a></p>
      <p class="research-item__venue"><strong>1st Place, ICRA 2025 RGMC Picking-in-Clutter Track</strong> · IROS 2025 Workshop on Benchmarking via Competitions in Robotic Grasping and Manipulation</p>
      <p class="research-item__links"><a href="https://drive.google.com/file/d/1JeVUZnuA85vtoRfEPpvAHd7XtUSx0bg3/view">Workshop Paper</a><span>·</span><a href="https://sites.google.com/view/rgmc2025">Competition</a><span>·</span><a href="https://www.youtube.com/watch?v=1rdBf5m5xNQ">Video</a></p>
      <p class="research-item__tldr"><strong>TL;DR:</strong> A hybrid end effector and adaptive decluttering strategy form a robust perception-to-execution system for picking objects from dense clutter.</p>
    </div>
  </article>

  <p class="research-note">* Equal contribution.</p>
</div>

<script>
document.addEventListener("DOMContentLoaded", function () {
  var list = document.querySelector("[data-research-list]");
  if (!list) return;

  var buttons = list.querySelectorAll("[data-filter]");
  var items = list.querySelectorAll("[data-scope]");

  buttons.forEach(function (button) {
    button.addEventListener("click", function () {
      var filter = button.getAttribute("data-filter");

      buttons.forEach(function (candidate) {
        var active = candidate === button;
        candidate.classList.toggle("is-active", active);
        candidate.setAttribute("aria-pressed", active ? "true" : "false");
      });

      items.forEach(function (item) {
        item.hidden = filter === "major" && item.getAttribute("data-scope") === "all";
      });
    });
  });
});
</script>
