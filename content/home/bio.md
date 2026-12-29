---
widget: blank
headless: true
weight: 1
title: ""
subtitle: ""
design:
  columns: "1"
  background:
    image: hex82.jpg
    image_darken: 0.65
    image_size: cover
    image_position: center
    image_parallax: false
---

<div class="lab-hero">
  <div class="lab-hero-kicker">GEORGIA TECH · SRM-LAB</div>
  <h1>Soft Responsive<br>Materials Laboratory</h1>
  <p class="lab-hero-affiliation">School of Materials Science and Engineering<br>School of Physics</p>
  <p class="lab-hero-summary">We design responsive soft materials by connecting molecular interactions, phase behavior, and structural design.</p>
  <a class="lab-hero-button" href="/opportunity/">Join the Lab <svg class="lab-hero-arrow" viewBox="0 0 24 24" aria-hidden="true" focusable="false"><path d="M6 18 18 6M8 6h10v10" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg></a>
</div>

<style>
#bio.home-section { margin-top: -70px; padding-top: 70px; padding-bottom: 0; }
body #navbar-main { background-color: rgba(11, 18, 28, .88) !important; backdrop-filter: blur(10px); }
body #navbar-main .container-xl { border-bottom-color: transparent; }
#bio .home-section-bg::after { content: ""; position: absolute; inset: 0; background: linear-gradient(to bottom, #0b121c 0, #0b121c 70px, rgba(11, 18, 28, .7) 130px, rgba(11, 18, 28, 0) 250px), linear-gradient(90deg, rgba(7, 12, 20, .78) 0%, rgba(7, 12, 20, .5) 46%, rgba(7, 12, 20, .05) 100%); }
#bio .lab-hero { min-height: min(610px, 76vh); display: flex; flex-direction: column; justify-content: center; align-items: flex-start; max-width: 1050px; padding: 5rem 0; color: #fff; }
#bio .lab-hero-kicker { color: #e4d2a1; font-size: .76rem; letter-spacing: .14em; font-weight: 700; margin-bottom: 1.25rem; }
#bio .lab-hero h1 { max-width: 1050px; color: #fff; font-size: clamp(2.7rem, 5vw, 4.5rem); font-weight: 500; letter-spacing: -.044em; line-height: 1.14; margin: 0 0 1.35rem; }
#bio .lab-hero-affiliation { font-size: 1rem; line-height: 1.55; margin: 0 0 1.15rem; color: rgba(255,255,255,.9); }
#bio .lab-hero-summary { max-width: 580px; font-size: 1rem; line-height: 1.6; color: rgba(255,255,255,.85); margin: 0 0 1.6rem; }
#bio .lab-hero-button { display: inline-flex; align-items: center; gap: 1rem; background: #fff; color: #161616; border-radius: 100px; padding: .7rem 1.3rem; font-size: .88rem; font-weight: 650; text-decoration: none; }
#bio .lab-hero-arrow { display: block; flex: none; width: 1em; height: 1em; }
#bio .lab-hero-button:hover { background: #f3e8ce; }
@media (max-width: 767px) {
  #bio .lab-hero { min-height: 520px; padding: 4rem 0; }
  #bio .lab-hero h1 { font-size: clamp(2.3rem, 10vw, 3.8rem); }
}
</style>
