---
widget: blank
headless: true
weight: 20

title: Research
subtitle: From molecular interactions and structural design to responsive soft materials and devices

design:
  columns: "1"

advanced:
  css_id: research
---

<div class="research-theme-grid">
<article class="research-theme-card">
<div class="research-theme-figure research-theme-video">
<img src="/media/research/hydrogels-transport.png" alt="">
<video autoplay muted loop playsinline preload="metadata" aria-label="Three-dimensional aerogel network and comparison of three hydrogels"><source src="/media/research/motion/air-permeable-preview.mp4" type="video/mp4"></video>
<button class="research-video-play" type="button" aria-label="Play hydrogel video">Play</button>
</div>
<div class="research-video-caption">Air transport in hydrogels</div>
<div class="research-theme-number">01</div>
<h3>Hydrogels &amp; Transport</h3>
<p>Water-rich polymer networks for controlled gas transport, water capture, and responsive swelling.</p>
<a href="/project/hydrogel-origami-for-awh/">Explore this theme →</a>
</article>
<article class="research-theme-card">
<div class="research-theme-figure research-theme-video">
<img src="/media/research/soft-actuation.png" alt="">
<video autoplay muted loop playsinline preload="metadata" aria-label="Microposts moving together in a circular array"><source src="/media/research/motion/microposts.mp4" type="video/mp4"></video>
<button class="research-video-play" type="button" aria-label="Play soft actuation video">Play</button>
</div>
<div class="research-video-caption">Light-guided motion in soft microstructures</div>
<div class="research-theme-number">02</div>
<h3>Soft Actuation &amp; Robotics</h3>
<p>Molecular order and phase transitions translated into programmed motion and adaptive behavior.</p>
<a href="/project/spiropyran/">Explore this theme →</a>
</article>
<article class="research-theme-card">
<div class="research-theme-figure research-theme-video">
<img src="/media/research/reconfigurable-architectures.png" alt="">
<video autoplay muted loop playsinline preload="metadata" aria-label="A responsive lattice changing shape"><source src="/media/research/motion/topology.mp4" type="video/mp4"></video>
<button class="research-video-play" type="button" aria-label="Play reconfigurable architecture video">Play</button>
</div>
<div class="research-video-caption">Reconfigurable cellular microstructures</div>
<div class="research-theme-number">03</div>
<h3>Reconfigurable Architectures</h3>
<p>Responsive materials and geometry combined to create structures with programmable transformations.</p>
<a href="/project/cellular-metamaterials/">Explore this theme →</a>
</article>
</div>

<style>
#project.home-section > .container { width: 94%; max-width: 1320px; }
.research-theme-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 1.25rem; max-width: 1200px; margin: 1.5rem auto 1.2rem; }
.research-theme-card { display: flex; flex-direction: column; padding: 0 0 1.4rem; border: 1px solid #ddd; border-radius: 6px; overflow: hidden; background: #fff; transition: transform .2s ease, box-shadow .2s ease; }
.research-theme-card:hover { transform: translateY(-3px); box-shadow: 0 5px 18px rgba(0, 0, 0, .08); }
.research-theme-figure { position: relative; aspect-ratio: 16 / 9; background: #0d1014; overflow: hidden; }
.research-theme-figure img { position: absolute; inset: 0; display: block; width: 100%; height: 100%; object-fit: contain; }
.research-theme-video video { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: contain; }
.research-theme-figure.is-playing img { visibility: hidden; }
.research-video-play { position: absolute; left: 50%; top: 50%; transform: translate(-50%, -50%); border: 1px solid #fff; border-radius: 4px; background: rgba(0, 0, 0, .75); color: #fff; padding: .45rem .9rem; cursor: pointer; }
.research-video-play[hidden] { display: none; }
.research-video-caption { color: #666; font-size: .73rem; line-height: 1.35; padding: .55rem 1.4rem 0; min-height: 3rem; }
.research-theme-number, .research-theme-card h3, .research-theme-card p, .research-theme-card a { margin-left: 1.4rem; margin-right: 1.4rem; }
.research-theme-number { margin-top: 1.2rem; margin-bottom: .35rem; color: #999; font-size: .78rem; font-weight: 700; letter-spacing: .08em; }
.research-theme-card h3 { margin-top: 0; margin-bottom: .6rem; font-size: 1.2rem; font-weight: 700; line-height: 1.25; }
.research-theme-card p { margin-bottom: 1rem; font-size: .94rem; line-height: 1.5; }
.research-theme-card a { margin-top: auto; font-weight: 650; text-decoration: none; }
.research-theme-card a:hover { text-decoration: underline; }
@media (max-width: 900px) {
.research-theme-grid { grid-template-columns: 1fr; }
}
</style>

<script>
document.querySelectorAll('.research-theme-figure').forEach(function (figure) {
  var video = figure.querySelector('video');
  var button = figure.querySelector('.research-video-play');
  var reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  video.addEventListener('playing', function () { figure.classList.add('is-playing'); button.hidden = true; });
  video.addEventListener('pause', function () { button.hidden = false; });
  button.addEventListener('click', function () { video.play().catch(function () {}); });
  if (reducedMotion) {
    video.pause();
  } else {
    video.play().catch(function () { button.hidden = false; });
  }
});
</script>
