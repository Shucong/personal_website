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
<h3>Hydrogels &amp; Transport</h3>
<p>Water-rich polymer networks for controlled gas transport, water capture, and responsive swelling.</p>
<a class="stretched-link" href="/project/hydrogel-origami-for-awh/" aria-label="Explore this theme (Hydrogels &amp; Transport)">Explore this theme →</a>
</article>
<article class="research-theme-card">
<div class="research-theme-figure research-theme-video">
<img src="/media/research/soft-actuation.png" alt="">
<video autoplay muted loop playsinline preload="metadata" aria-label="A circular array of microposts followed by a single micropost in motion, with a 30 micrometre scale bar"><source src="/media/research/motion/microposts-sequence-short.mp4" type="video/mp4"></video>
<button class="research-video-play" type="button" aria-label="Play soft actuation video">Play</button>
</div>
<h3>Soft Actuation &amp; Robotics</h3>
<p>Molecular order and phase transitions translated into programmed motion and adaptive behavior.</p>
<a class="stretched-link" href="/project/spiropyran/" aria-label="Explore this theme (Soft Actuation &amp; Robotics)">Explore this theme →</a>
</article>
<article class="research-theme-card">
<div class="research-theme-figure research-theme-video">
<img src="/media/research/reconfigurable-architectures.png" alt="">
<video autoplay muted loop playsinline preload="metadata" aria-label="A responsive lattice changing shape"><source src="/media/research/motion/topology.mp4" type="video/mp4"></video>
<button class="research-video-play" type="button" aria-label="Play reconfigurable architecture video">Play</button>
</div>
<h3>Reconfigurable Architectures</h3>
<p>Responsive materials and geometry combined to create structures with programmable transformations.</p>
<a class="stretched-link" href="/project/cellular-metamaterials/" aria-label="Explore this theme (Reconfigurable Architectures)">Explore this theme →</a>
</article>
</div>

<style>
.research-theme-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: clamp(1rem, 1.8vw, 2.5rem);
  margin: 1.5rem 0 1.2rem;
}
.research-theme-card {
  --card-padding: clamp(1rem, 2vw, 2rem);
  position: relative;
  display: flex;
  flex-direction: column;
  padding-bottom: var(--card-padding);
  border: 1px solid #ddd;
  border-radius: 6px;
  overflow: hidden;
  background: #fff;
  font-size: clamp(1rem, .6rem + .6vw, 1.35rem);
}
.research-theme-card:hover, .research-theme-card:focus-within { box-shadow: 0 5px 18px rgba(0, 0, 0, .1); }
.research-theme-card:focus-within { outline: 3px solid #173f5f; outline-offset: 3px; }
@media (hover: hover) and (prefers-reduced-motion: no-preference) {
  .research-theme-card { transition: transform .2s ease, box-shadow .2s ease; }
  .research-theme-card:hover { transform: translateY(-4px); }
}
.research-theme-figure { position: relative; aspect-ratio: 16 / 9; background: #0d1014; overflow: hidden; }
.research-theme-figure img { position: absolute; inset: 0; display: block; width: 100%; height: 100%; object-fit: contain; }
.research-theme-video video { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: contain; }
.research-theme-figure.is-playing img { visibility: hidden; }
/* Keep the play button above the link covering the card. */
.research-video-play { position: absolute; z-index: 2; left: 50%; top: 50%; transform: translate(-50%, -50%); border: 1px solid #fff; border-radius: 4px; background: rgba(0, 0, 0, .75); color: #fff; padding: .45rem .9rem; cursor: pointer; }
.research-video-play[hidden] { display: none; }
.research-theme-card h3, .research-theme-card p, .research-theme-card a { margin-inline: var(--card-padding); }
.research-theme-card h3 { margin-top: var(--card-padding); margin-bottom: .5em; font-size: 1.2em; line-height: 1.25; text-wrap: balance; }
.research-theme-card p { margin-bottom: 1em; font-size: .94em; line-height: 1.5; text-wrap: pretty; }
.research-theme-card a { margin-top: auto; color: #173f5f; font-weight: 650; text-decoration: none; }
.research-theme-card a:hover, .research-theme-card a:focus-visible { text-decoration: underline; }
@media (max-width: 900px) {
  .research-theme-grid { grid-template-columns: minmax(0, 1fr); }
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
