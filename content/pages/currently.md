---
title: "What Uncle Bike is up to right now"
date: "2026-12-23T00:00:00.000Z"
draft: false
description: "The Tyendinaga cycling signs are up: 111 signs on six loops. Here's that, and what else Uncle Bike is working on this winter."
---

<p class="currently-lead">The signs are in the ground. Here's how that turned out, and what's on the bench this winter.</p>

## The Tyendinaga signs are up

Tyendinaga Township now has **111 cycling signs on six colour-coded loops**, from a quick 14 km spin to a full-day 49 km ride. Every loop starts and finishes at the Township Rec Hall. No app, no data connection, no charged battery. Pick a colour and ride.

The routes are on the [Tyendinaga cycling guide](https://hastings.bike/tyendinaga/).

### The six loops

<div class="currently-map-trigger">
  <button type="button" id="ub-map-open" class="button button-primary">
    <span aria-hidden="true">🗺️</span> Open the interactive wayfinding map
  </button>
</div>

<div id="ub-map-overlay" role="dialog" aria-modal="true" aria-label="Tyendinaga wayfinding map" class="currently-map-overlay">
  <div class="currently-map-card">
    <button type="button" id="ub-map-close" aria-label="Close map" class="currently-map-close">&times;</button>
    <iframe
      id="ub-map-iframe"
      title="Tyendinaga cycling wayfinding interactive map"
      loading="lazy"
      class="currently-map-iframe"
      allowfullscreen></iframe>
  </div>
</div>

<style>
  .currently-lead {
    font-size: clamp(1.6rem, 1.3rem + 0.6vw, 1.9rem);
    line-height: 1.5;
    color: var(--secondary-text-color);
    text-wrap: pretty;
  }

  .currently-map-trigger {
    margin: 2.4rem 0;
  }

  .currently-funder {
    font-size: 1.3rem;
    color: var(--tertiary-text-color);
    line-height: 1.6;
    margin-top: 3rem;
  }

  .currently-map-overlay {
    position: fixed;
    inset: 0;
    z-index: 10010;
    display: none;
    align-items: center;
    justify-content: center;
    padding: 2vh 2vw;
    background: color-mix(in oklch, var(--background-base, #000) 82%, transparent);
    backdrop-filter: blur(6px);
    -webkit-backdrop-filter: blur(6px);
  }
  .currently-map-overlay.is-active { display: flex; }

  .currently-map-card {
    position: relative;
    width: 100%;
    height: 100%;
    max-width: 1400px;
    background: var(--background-color);
    border-radius: var(--radii-large, 14px);
    overflow: hidden;
    box-shadow: 0 24px 64px rgba(0, 0, 0, 0.5);
  }

  .currently-map-iframe {
    width: 100%;
    height: 100%;
    border: 0;
    display: block;
  }

  .currently-map-close {
    position: absolute;
    top: 1rem;
    right: 1rem;
    z-index: 2;
    width: 4.4rem;
    height: 4.4rem;
    border-radius: 50%;
    border: 0;
    background: color-mix(in oklch, var(--background-base, #000) 75%, transparent);
    color: var(--primary-text-color);
    font-size: 2.8rem;
    line-height: 1;
    cursor: pointer;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
    transition: background-color .15s ease;
  }
  .currently-map-close:hover,
  .currently-map-close:focus-visible {
    background: color-mix(in oklch, var(--brand-color) 40%, var(--background-base, #000));
  }
</style>

<script>
(function () {
  var openBtn = document.getElementById('ub-map-open');
  var overlay = document.getElementById('ub-map-overlay');
  var closeBtn = document.getElementById('ub-map-close');
  var iframe = document.getElementById('ub-map-iframe');
  var SRC = 'https://boq.bike/tyendinaga-project/wayfinding_map';
  function open() {
    if (!iframe.src) iframe.src = SRC;
    overlay.classList.add('is-active');
    document.body.classList.add('ub-modal-open');
    document.body.style.overflow = 'hidden';
  }
  function close() {
    overlay.classList.remove('is-active');
    document.body.classList.remove('ub-modal-open');
    document.body.style.overflow = '';
  }
  openBtn.addEventListener('click', open);
  closeBtn.addEventListener('click', close);
  overlay.addEventListener('click', function (e) { if (e.target === overlay) close(); });
  document.addEventListener('keydown', function (e) {
    if (e.key === 'Escape' && overlay.classList.contains('is-active')) close();
  });
})();
</script>

| Loop | Distance | Climb |
|---|---|---|
| Lonsdale Station | 14.1 km | 79 m |
| Weese | 20.9 km | 130 m |
| Lonsdale | 28.0 km | 198 m |
| Power | 30.6 km | 180 m |
| Whalen | 34.0 km | 195 m |
| Naphan | 49.1 km | 360 m |

## On the bench this winter

- **[BOQ.BIKE](https://bayofquinte.bike/):** planning the 2027 rides and races. The club is free, and members hear about them first.
- **[2000 Days](https://2000days.unclebike.xyz/):** a baby journal you talk to, thirty seconds at a time. It's on the App Store, and I'm still working on it most days.
- **[Album of Mine](https://albumofmine.com/):** albums released as their own app. The first one, from Ten Kills the Pack, is out now.
- **[Hexgen](https://hexgen.unclebike.xyz/):** a hexagon puzzle game. Free in your browser, with iPhone, iPad and Apple TV versions on the way.

## If you're looking to book

**New fitting and service bookings are still paused.** Leave your email in the "notify me" form and I'll tell you when they reopen.

**If we've worked together before**, I'd love to hear from you. Tap the sticker in the corner of any page for my text line.

---

<p class="currently-funder">The Tyendinaga wayfinding project is funded by an Ontario Trillium Foundation Seed Grant and delivered through Explore Hastings County in partnership with Tyendinaga Township. The Ontario Trillium Foundation is an agency of the Government of Ontario.</p>
