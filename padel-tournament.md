---
layout: splash
permalink: /padel-tournament/
title: ""
description: "The LSVZ × MAPZ Padel Tournament Vol. 2 is over. Thanks to everyone who played on 14 November 2026 at Unipadel Zurich!"
sitemap: false
---

{% comment %}
  The tournament is over: the live page is switched off.
  To bring it back for the next edition, put the line below back outside this comment
  (and uncomment "Padel 🏆" in _data/navigation.yml and "published" in score-entry.html):
  {% include padel-tournament.html %}
{% endcomment %}

<section class="padel-over">
  <div class="padel-over-card">
    <span class="padel-over-badge">Tournament over</span>
    <h1>LSVZ × MAPZ Padel Tournament <span>VOL.2</span></h1>
    <p>Thank you to everyone who came to Unipadel Zurich on 14 November 2026, and congrats to our champions! 🎾</p>
    <p>Photos and videos are on our Instagram. See you on court for the next edition.</p>
    <div class="padel-over-actions">
      <a class="padel-over-btn" href="/events/">See all our events</a>
      <a class="padel-over-btn padel-over-btn--ig" href="https://www.instagram.com/reel/DfxGfHMITj-/" target="_blank" rel="noopener">Watch the recap on Instagram</a>
    </div>
  </div>
</section>

<style>
.padel-over { display: flex; justify-content: center; padding: 4rem 1rem 5rem; }
.padel-over-card { max-width: 640px; text-align: center; background: #fff; border-radius: 18px; padding: 2.5rem 2rem; border: 1px solid rgba(150,28,32,.12); box-shadow: 0 8px 32px rgba(0,0,0,.08); }
.padel-over-badge { display: inline-block; background: linear-gradient(135deg, #caa64f, #9f8337); color: #fff; font-size: .72rem; font-weight: 700; text-transform: uppercase; letter-spacing: 1.5px; padding: 4px 14px; border-radius: 50px; }
.padel-over-card h1 { font-size: 1.9rem; font-weight: 800; color: #2a2825; margin: 1rem 0 .75rem; line-height: 1.2; }
.padel-over-card h1 span { color: #9f1319; }
.padel-over-card p { color: #555; font-size: 1.02rem; line-height: 1.7; margin: 0 0 .6rem; }
.padel-over-actions { display: flex; gap: .75rem; justify-content: center; flex-wrap: wrap; margin-top: 1.5rem; }
.padel-over-btn { display: inline-block; padding: .7rem 1.4rem; border-radius: 10px; font-weight: 700; font-size: .95rem; text-decoration: none !important; color: #fff !important; background: #9f1319; }
.padel-over-btn:hover { background: #c23a42; }
.padel-over-btn--ig { background: linear-gradient(135deg, #f09433, #e6683c, #dc2743, #cc2366, #bc1888); }
@media (max-width: 600px) { .padel-over { padding: 2rem 0 3rem; } .padel-over-card { padding: 2rem 1.25rem; } .padel-over-card h1 { font-size: 1.5rem; } }
</style>

<script>
// Highlight the current page in the site menu
document.addEventListener('DOMContentLoaded', function () {
  var path = window.location.pathname.replace(/\/$/, '') || '/';
  document.querySelectorAll('.visible-links a').forEach(function (link) {
    var href = (link.getAttribute('href') || '').replace(/\/$/, '') || '/';
    if (href === path) link.classList.add('active');
  });
});
</script>
