---
widget: blank
headless: true
weight: 40
title: News
subtitle: Recent updates and highlights
design:
  columns: "1"
---

{{< home-news >}}

<style>
.home-news-list { max-width: 900px; margin: .5rem auto 0; }
.home-news-item { display: flex; align-items: center; gap: 1.2rem; padding: 1rem 0; border-bottom: 1px solid #e4e4e4; }
.home-news-image { flex: 0 0 116px; width: 116px; height: 90px; border-radius: 4px; object-fit: cover; object-position: center 30%; }
.home-news-copy { min-width: 0; }
.home-news-date { display: block; margin-bottom: .2rem; color: #777; font-size: .78rem; }
.home-news-copy h3 { margin: 0 0 .25rem; font-size: 1.05rem; line-height: 1.3; }
.home-news-copy h3 a { color: inherit; text-decoration: none; }
.home-news-copy h3 a:hover { color: #e32b00; }
.home-news-copy p { margin: 0; color: #555; font-size: .87rem; line-height: 1.5; }
.home-news-more { display: inline-block; margin-top: 1.2rem; font-size: .9rem; font-weight: 650; }
@media (max-width: 600px) {
  .home-news-item { align-items: flex-start; gap: .8rem; }
  .home-news-image { flex-basis: 86px; width: 86px; height: 76px; }
}
</style>
