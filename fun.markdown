---
layout: single
title: Fun
permalink: /fun/
classes: wide slab-home-page slab-fun-page
author_profile: false
---

<section class="slab-fun" aria-labelledby="slab-fun-title">
  <aside class="slab-rail" aria-label="Site navigation">
    <nav class="slab-index" aria-label="Site sections">
      <a href="/" aria-label="Home" data-label="Home">
        <span class="slab-index__icon slab-index__icon--home"><img src="/logos/home-logo/1.png" alt="" aria-hidden="true" data-random-home-icon></span>
        <strong>Home</strong>
      </a>
      <a href="/group/" aria-label="Group" data-label="Group">
        <span class="slab-index__icon slab-index__icon--group"><img src="/logos/group-logo.svg" alt="" aria-hidden="true"></span>
        <strong>Group</strong>
      </a>
      <a href="/publications/" aria-label="Publications" data-label="Publications">
        <span class="slab-index__icon slab-index__icon--publications"><img src="/logos/pub-logo.png" alt="" aria-hidden="true"></span>
        <strong>Publications</strong>
      </a>
      <a href="/teaching" aria-label="Teaching" data-label="Teaching">
        <span class="slab-index__icon slab-index__icon--teaching"><img src="/logos/teaching-logo.png" alt="" aria-hidden="true"></span>
        <strong>Teaching</strong>
      </a>
      <a href="/talks/" aria-label="Talks" data-label="Talks">
        <span class="slab-index__icon slab-index__icon--talks"><img src="/logos/talk-logo.svg" alt="" aria-hidden="true"></span>
        <strong>Talks</strong>
      </a>
      <a href="/fun/" aria-label="Fun" data-label="Fun" aria-current="page">
        <span class="slab-index__icon slab-index__icon--fun"><img src="/logos/fun-logo.png" alt="" aria-hidden="true"></span>
        <strong>Fun</strong>
      </a>
    </nav>
  </aside>

  <main class="fun-workspace">
    <header class="fun-hero">
      <p class="slab-page-kicker">Side Projects &amp; Detours</p>
      <h1 id="slab-fun-title">Fun</h1>
      <p>Playful side projects, little experiments, and hidden corners of this site.</p>
    </header>

    <div class="fun-list">
      <article class="fun-item" data-old-added="2026-12-01">
        <div class="fun-item__label">2026</div>
        <div class="fun-item__body">
          <h2><a href="https://research-wrapped-2026.fly.dev/" target="_blank" rel="noopener">Research Wrapped</a></h2>
          <p class="fun-item__description">
            Think Spotify Wrapped, but for academia. Type in your name and it prints out a personalized annual issue recapping your year in research.
          </p>
          <div class="fun-item__links" aria-label="Research Wrapped links">
            <a href="https://research-wrapped-2026.fly.dev/" target="_blank" rel="noopener">try it</a>
          </div>
        </div>
      </article>

      <article class="fun-item fun-item--modern-only" data-old-added="2026-11-25">
        <div class="fun-item__label">1996</div>
        <div class="fun-item__body">
          <h2><a href="/?theme=old">The 1996 Theme</a></h2>
          <p class="fun-item__description">
            A time-machine version of this homepage, styled like a late-90s CS professor's site in Netscape Navigator 3.0. Comes with a scrolling news ticker, an opt-in Bach MIDI synth, an odometer hit counter, and a real guestbook&mdash;click the switcher button at the bottom right whenever you're ready to come back to 2026.
          </p>
          <div class="fun-item__links" aria-label="1996 Theme links">
            <a href="/?theme=old">visit 1996</a>
          </div>
        </div>
      </article>

      <article class="fun-item fun-item--old-only" data-old-added="2026-11-25">
        <div class="fun-item__label">NOW</div>
        <div class="fun-item__body">
          <h2><a href="/fun/?theme=paper">The &ldquo;1996 Theme&rdquo;</a></h2>
          <p class="fun-item__description">
            Wait&mdash;what do you mean &ldquo;1996 theme&rdquo;? This is just a cutting-edge HTML 3.2 homepage: scrolling marquee, Bach MIDI, blinking NEW! GIFs, and not a rounded corner in sight. (If you're visiting from the future, you can return to the suspiciously flat 2026 version.)
          </p>
          <div class="fun-item__links" aria-label="Return to 2026 theme links">
            <a href="/fun/?theme=paper">return to 2026</a>
          </div>
        </div>
      </article>
    </div>
  </main>
</section>

<script>
  (function () {
    var homeIcons = [
      {% assign home_icon_files = site.static_files | sort: "path" %}
      {% for file in home_icon_files %}
      {% if file.path contains "/logos/home-logo/" and file.extname == ".png" %}
      "{{ file.path }}"{% unless forloop.last %},{% endunless %}
      {% endif %}
      {% endfor %}
    ].filter(Boolean);
    if (!homeIcons.length) return;
    var homeIconScales = {
      {% assign home_logo_scales = site.data.logo_scales.home %}
      {% for file in home_icon_files %}
      {% if file.path contains "/logos/home-logo/" and file.extname == ".png" %}
      {% assign home_logo_settings = home_logo_scales[file.path] %}
      "{{ file.path }}": {{ home_logo_settings.scale | default: home_logo_settings | default: 100 | times: 0.01 }},
      {% endif %}
      {% endfor %}
    };
    var homeIconOffsets = {
      {% for file in home_icon_files %}
      {% if file.path contains "/logos/home-logo/" and file.extname == ".png" %}
      {% assign home_logo_settings = home_logo_scales[file.path] %}
      "{{ file.path }}": {{ home_logo_settings.y_offset | default: 0 }},
      {% endif %}
      {% endfor %}
    };
    var chosen = window.slabHomeIcon || homeIcons[Math.floor(Math.random() * homeIcons.length)];
    document.querySelectorAll("[data-random-home-icon]").forEach(function (icon) {
      icon.setAttribute("src", chosen);
      icon.style.setProperty("--slab-icon-scale", homeIconScales[chosen] || 1);
      icon.style.setProperty("--slab-icon-y-offset", (homeIconOffsets[chosen] || 0) + "px");
    });
  }());
</script>
