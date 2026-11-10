<script setup>
import { ref } from 'vue'

const menuOpen = ref(false)
const visitOpen = ref(false)
const visitSubmitted = ref(false)
const today = new Date()
  .toLocaleDateString('en-CA', { year: 'numeric', month: '2-digit', day: '2-digit' })

function openVisit() {
  visitSubmitted.value = false
  visitOpen.value = true
  menuOpen.value = false
}

function closeVisit() {
  visitOpen.value = false
}

function submitVisit() {
  visitSubmitted.value = true
}
</script>

<template>
  <main>
    <header class="site-header">
      <a class="wordmark" href="#home" aria-label="Soma Sanctuary home">
        <span class="brand-seal" aria-hidden="true">
          <svg viewBox="0 0 40 40" fill="none">
            <circle cx="20" cy="20" r="17.5" />
            <path d="M20 6.5c-1.6 5-5 8.6-10.2 10.7C15 18.5 18.4 22 20 27.5c1.6-5.5 5-9 10.2-10.3C25 15.1 21.6 11.5 20 6.5Z" />
            <path d="M20 23v10M14.4 29.5h11.2" />
          </svg>
        </span>
        <span class="brand-name">LY<span>SANCTUARY</span></span>
      </a>

      <button
        class="menu-toggle"
        type="button"
        :aria-expanded="menuOpen"
        aria-label="Toggle navigation"
        @click="menuOpen = !menuOpen"
      >
        <span></span><span></span>
      </button>

      <nav class="main-nav" :class="{ 'is-open': menuOpen }" aria-label="Main navigation">
        <a href="#sanctuary" @click="menuOpen = false">The sanctuary</a>
        <a href="/about.html" @click="menuOpen = false">Our story</a>
        <a href="#practices" @click="menuOpen = false">Daily practices</a>
        <a href="#visit" @click="menuOpen = false">Plan your visit</a>
        <button class="nav-visit" type="button" @click="openVisit">
          <span>Come find stillness</span><span aria-hidden="true">↗</span>
        </button>
      </nav>
    </header>

    <section id="home" class="hero">
      <div class="hero-copy">
        <p class="eyebrow"><span class="eyebrow-line"></span>A sanctuary for the present</p>
        <h1>Make room<br />for <em>the sacred.</em></h1>
        <p class="hero-intro">
          A contemporary temple shaped by ancient wisdom. Come as you are; leave a little
          lighter.
        </p>
        <div class="hero-actions">
          <button class="button button-dark" type="button" @click="openVisit">
            Plan your visit <span aria-hidden="true">↗</span>
          </button>
          <a class="text-link" href="#sanctuary">Discover Soma <span aria-hidden="true">↓</span></a>
        </div>
        <div class="hero-note">
          <span class="note-icon" aria-hidden="true">✳</span>
          <span>Open every day<br /><strong>Sunrise to 9 pm</strong></span>
        </div>
      </div>

      <div class="hero-visual">
        <img
          class="hero-image"
          src="https://images.unsplash.com/photo-1606293926075-69a00dbfde81?auto=format&fit=crop&w=1800&q=88"
          alt="An intricately carved temple framed by warm afternoon light"
        />
        <div class="image-wash"></div>
        <div class="image-caption">
          <span class="caption-rule"></span>
          <span>AN OPEN DOOR, A QUIETER MIND</span>
        </div>
        <div class="image-index"><span>01</span> / 03</div>
        <div class="image-stamp" aria-label="A place to return to yourself">
          <svg viewBox="0 0 100 100" aria-hidden="true">
            <defs>
              <path id="circlePath" d="M50,50 m-35,0 a35,35 0 1,1 70,0 a35,35 0 1,1 -70,0" />
            </defs>
            <text><textPath href="#circlePath">A PLACE TO RETURN TO YOURSELF · </textPath></text>
          </svg>
          <span aria-hidden="true">✳</span>
        </div>
      </div>
      <div class="hero-bottom">
        <span>18° 31' N &nbsp; 73° 51' E</span>
        <span class="bottom-center"><span></span> A living place for all</span>
        <a href="#sanctuary">SCROLL TO EXPLORE <span aria-hidden="true">↓</span></a>
      </div>
    </section>

    <section id="sanctuary" class="intro-section">
      <div class="section-kicker"><span>01</span> A different kind of temple</div>
      <div class="intro-content">
        <h2>Rooted in ritual.<br /><em>Open to everyone.</em></h2>
        <div class="intro-right">
          <p>
            SOMA is a place to pause in a world that rarely does. Inspired by the generous
            spirit of the temple, our doors are open to every path, every question, every
            quiet beginning.
          </p>
          <a class="text-link" href="/about.html">A little more about us <span aria-hidden="true">↗</span></a>
        </div>
      </div>
      <div class="values-row">
        <div><span class="value-number">01</span><span>Come as<br />you are</span></div>
        <div><span class="value-number">02</span><span>Take what<br />you need</span></div>
        <div><span class="value-number">03</span><span>Leave room<br />for wonder</span></div>
        <p>“A sanctuary is not somewhere you go.<br />It is something you carry with you.”</p>
      </div>
    </section>

    <section id="practices" class="practices-section">
      <div class="practice-image">
        <img
          src="https://images.unsplash.com/photo-1518005020951-eccb494ad742?auto=format&fit=crop&w=1400&q=85"
          alt="Sculptural contemporary architecture against an open sky"
          loading="lazy"
        />
        <span class="practice-image-label">SPACE TO BREATHE, SPACE TO BE</span>
      </div>
      <div class="practice-copy">
        <div class="section-kicker section-kicker-light"><span>02</span> Find your rhythm</div>
        <h2>A little ritual<br />goes a <em>long way.</em></h2>
        <p class="practice-intro">
          No experience needed. Just a few moments, and the willingness to meet them.
        </p>
        <div class="practice-list">
          <div class="practice-item">
            <span class="practice-time">07:00 <small>AM</small></span>
            <div><strong>Morning light</strong><span>Guided meditation · 20 min</span></div>
            <span class="practice-arrow" aria-hidden="true">↗</span>
          </div>
          <div class="practice-item">
            <span class="practice-time">12:30 <small>PM</small></span>
            <div><strong>The quiet hour</strong><span>Open silence · Drop in</span></div>
            <span class="practice-arrow" aria-hidden="true">↗</span>
          </div>
          <div class="practice-item">
            <span class="practice-time">06:00 <small>PM</small></span>
            <div><strong>Evening aarti</strong><span>Light offering · All welcome</span></div>
            <span class="practice-arrow" aria-hidden="true">↗</span>
          </div>
        </div>
        <button class="light-link" type="button" @click="openVisit">
          Explore the daily schedule <span aria-hidden="true">↗</span>
        </button>
      </div>
    </section>

    <section id="visit" class="visit-section">
      <div class="visit-flower" aria-hidden="true">✳</div>
      <div class="section-kicker"><span>03</span> Your first visit</div>
      <h2>Come with nothing.<br /><em>Leave with something.</em></h2>
      <p>Find us tucked among the trees. The kettle is always on, and there is always room.</p>
      <button class="button button-dark" type="button" @click="openVisit">
        Find your way here <span aria-hidden="true">↗</span>
      </button>
      <div class="visit-details">
        <div><span class="detail-label">FIND US</span><span>18 Shanti Grove, Pune<br />Maharashtra, India</span></div>
        <div><span class="detail-label">OPEN DAILY</span><span>Sunrise — 9:00 pm<br />Rituals throughout the day</span></div>
        <div><span class="detail-label">GOOD TO KNOW</span><span>All are welcome<br />No booking needed to enter</span></div>
      </div>
    </section>

    <footer class="site-footer">
      <a class="wordmark footer-wordmark" href="#home">
        <span class="brand-seal" aria-hidden="true">
          <svg viewBox="0 0 40 40" fill="none">
            <circle cx="20" cy="20" r="17.5" />
            <path d="M20 6.5c-1.6 5-5 8.6-10.2 10.7C15 18.5 18.4 22 20 27.5c1.6-5.5 5-9 10.2-10.3C25 15.1 21.6 11.5 20 6.5Z" />
            <path d="M20 23v10M14.4 29.5h11.2" />
          </svg>
        </span>
        <span class="brand-name">SOMA<span>SANCTUARY</span></span>
      </a>
      <span class="footer-note">Made for the moments in between.</span>
      <span class="footer-copyright">© SOMA SANCTUARY 2026</span>
    </footer>

    <Transition name="modal">
      <div v-if="visitOpen" class="modal-backdrop" @click.self="closeVisit" @keydown.esc="closeVisit">
        <section
          class="visit-modal"
          role="dialog"
          aria-modal="true"
          aria-labelledby="modal-title"
        >
          <button class="modal-close" type="button" aria-label="Close dialog" @click="closeVisit">
            ×
          </button>
          <template v-if="!visitSubmitted">
            <p class="eyebrow"><span class="eyebrow-line"></span>Your time at Soma</p>
            <h2 id="modal-title">Make a little<br /><em>space for you.</em></h2>
            <p class="modal-intro">Let us know when you’re coming. We’ll have the kettle on.</p>
            <form class="visit-form" @submit.prevent="submitVisit">
              <label>
                Your name
                <input type="text" name="name" autocomplete="name" placeholder="How should we welcome you?" required />
              </label>
              <label>
                Choose a day
                <input type="date" name="date" :min="today" required />
              </label>
              <label>
                Your email
                <input type="email" name="email" autocomplete="email" placeholder="you@example.com" required />
              </label>
              <button class="button button-dark" type="submit">
                Save my visit <span aria-hidden="true">↗</span>
              </button>
            </form>
            <p class="modal-footnote">Walk-ins are always welcome, too.</p>
          </template>
          <div v-else class="visit-success">
            <span class="success-mark" aria-hidden="true">✳</span>
            <p class="eyebrow"><span class="eyebrow-line"></span>There’s room for you</p>
            <h2 id="modal-title">We’ll be<br /><em>here.</em></h2>
            <p class="modal-intro">Your visit is noted. We look forward to welcoming you to Soma.</p>
            <button class="button button-dark" type="button" @click="closeVisit">Lovely, thank you</button>
          </div>
        </section>
      </div>
    </Transition>
  </main>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,400;0,500;0,600;1,400;1,500&display=swap');

:root {
  font-family: 'DM Sans', sans-serif;
  color: #242a21;
  background: #f5f3ed;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  font-optical-sizing: auto;
  font-weight: 400;
  --paper: #f5f3ed;
  --ink: #242a21;
  --forest: #283c32;
  --moss: #7d8562;
  --muted: #818176;
  --line: rgba(36, 42, 33, 0.17);
  --serif: 'Playfair Display', Georgia, serif;
}

* { box-sizing: border-box; }
html { scroll-behavior: smooth; scroll-padding-top: 85px; }
body { margin: 0; min-width: 320px; }
button, input { font: inherit; }
button, a { -webkit-tap-highlight-color: transparent; }
button { color: inherit; }
a { color: inherit; text-decoration: none; }
::selection { color: #f5f3ed; background: #53644b; }

.site-header {
  height: 88px;
  padding: 0 6.1%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid var(--line);
  position: relative;
  z-index: 5;
  background: var(--paper);
}
.wordmark { display: inline-flex; align-items: center; gap: 11px; }
.brand-seal { width: 39px; height: 39px; color: var(--forest); }
.brand-seal svg { display: block; width: 100%; height: 100%; stroke: currentColor; stroke-width: 1.15; stroke-linecap: round; stroke-linejoin: round; }
.brand-name { font-size: 15px; letter-spacing: .19em; font-weight: 600; line-height: 1.1; }
.brand-name span { display: block; font-size: 8px; letter-spacing: .26em; margin-top: 5px; font-weight: 500; }
.main-nav { display: flex; align-items: center; gap: 38px; font-size: 11px; letter-spacing: .03em; }
.main-nav > a { color: #66695e; transition: color .2s; }
.main-nav > a:hover, .text-link:hover { color: #899171; }
.nav-visit { border: 0; background: var(--forest); color: #fff; padding: 13px 17px; display: flex; gap: 21px; align-items: center; font-size: 10px; cursor: pointer; transition: background .2s; }
.nav-visit:hover, .button-dark:hover { background: #465847; }
.nav-visit span:last-child { font-size: 14px; }
.menu-toggle { display: none; }

.hero { position: relative; min-height: 655px; height: min(760px, calc(100svh - 88px)); max-height: 820px; display: grid; grid-template-columns: 47% 53%; padding: 0 6.1%; }
.hero-copy { position: relative; z-index: 1; align-self: center; padding: 0 7% 3% 0; }
.eyebrow, .section-kicker { color: var(--moss); font-size: 9px; font-weight: 600; letter-spacing: .18em; text-transform: uppercase; }
.eyebrow { display: flex; align-items: center; gap: 11px; margin: 0 0 28px; }
.eyebrow-line { display: inline-block; height: 1px; width: 27px; background: currentColor; }
h1, h2 { font-family: var(--serif); font-weight: 400; letter-spacing: -.045em; }
.hero h1 { font-size: clamp(56px, 6.8vw, 94px); line-height: .99; margin: 0; }
h1 em, h2 em { color: #788066; font-weight: 400; }
.hero-intro { max-width: 355px; color: #727369; font-size: 13px; line-height: 1.9; margin: 28px 0 27px; }
.hero-actions { display: flex; align-items: center; gap: 29px; }
.button { border: 0; cursor: pointer; display: inline-flex; justify-content: space-between; align-items: center; gap: 32px; padding: 16px 19px; font-size: 10px; letter-spacing: .025em; transition: background .2s, transform .2s; }
.button:hover { transform: translateY(-2px); }
.button-dark { color: #fff; background: var(--forest); }
.button-dark span { font-size: 14px; }
.text-link { font-size: 10px; border-bottom: 1px solid #aeb09f; padding: 0 0 5px; transition: color .2s; }
.text-link span { margin-left: 9px; }
.hero-note { display: flex; align-items: center; gap: 13px; margin-top: 66px; color: #8a8b7e; font-size: 9px; line-height: 1.7; letter-spacing: .02em; }
.hero-note strong { color: var(--ink); font-size: 10px; font-weight: 500; }
.note-icon { color: #959879; font-size: 23px; }
.hero-visual { position: relative; align-self: stretch; margin: 27px 0 58px; overflow: hidden; background: #a7a48e; }
.hero-image { width: 100%; height: 100%; display: block; object-fit: cover; object-position: center; filter: saturate(.72); }
.image-wash { position: absolute; inset: 0; background: linear-gradient(180deg, rgba(28, 38, 28, .04) 50%, rgba(19, 28, 22, .47) 100%); pointer-events: none; }
.image-caption { position: absolute; left: 28px; bottom: 26px; display: flex; gap: 11px; align-items: center; color: #fff; font-size: 8px; letter-spacing: .16em; }
.caption-rule { width: 25px; height: 1px; background: #e7e3d7; }
.image-index { position: absolute; top: 24px; right: 24px; color: rgba(255,255,255,.75); font-size: 9px; letter-spacing: .12em; }
.image-index span { color: white; }
.image-stamp { position: absolute; top: 23%; right: -40px; width: 116px; height: 116px; border-radius: 50%; display: grid; place-items: center; background: #e8e4d7; color: var(--forest); }
.image-stamp svg { position: absolute; width: 100%; height: 100%; animation: rotate 28s linear infinite; fill: currentColor; font-size: 7.9px; letter-spacing: 1.25px; }
.image-stamp > span { font-size: 24px; }
@keyframes rotate { to { transform: rotate(360deg); } }
.hero-bottom { position: absolute; bottom: 20px; left: 6.1%; right: 6.1%; display: flex; justify-content: space-between; align-items: center; color: #87877b; font-size: 8px; letter-spacing: .13em; }
.bottom-center { display: inline-flex; align-items: center; gap: 9px; letter-spacing: .04em; }
.bottom-center span { display: block; width: 5px; height: 5px; background: #8c9772; border-radius: 50%; }
.hero-bottom a { color: #5d6457; }
.hero-bottom a span { margin-left: 6px; }

.intro-section { padding: 112px 10.5% 90px; background: #eeece4; }
.section-kicker { display: flex; align-items: center; gap: 14px; color: #888b75; }
.section-kicker span { color: #b0ad9e; font-size: 8px; }
.intro-content { margin: 37px 0 75px; display: grid; grid-template-columns: 1.1fr .9fr; gap: 8%; align-items: end; }
.intro-content h2, .practice-copy h2, .visit-section h2, .visit-modal h2 { font-size: clamp(40px, 5vw, 66px); line-height: 1.1; margin: 0; }
.intro-right { max-width: 390px; padding-bottom: 4px; }
.intro-right p, .visit-section > p { font-size: 12px; line-height: 1.9; color: #77786d; margin: 0 0 22px; }
.values-row { display: grid; grid-template-columns: 1fr 1fr 1fr 1.8fr; border-top: 1px solid var(--line); padding-top: 23px; gap: 10px; }
.values-row > div { display: flex; align-items: flex-start; gap: 15px; color: #4a4c40; font-family: var(--serif); font-size: 17px; line-height: 1.25; }
.value-number { font-family: 'DM Sans', sans-serif; color: #999b83; font-size: 8px; margin-top: 4px; }
.values-row > p { justify-self: end; color: #858779; font-family: var(--serif); font-size: 13px; font-style: italic; line-height: 1.7; margin: 0; }

.practices-section { display: grid; grid-template-columns: 1fr 1fr; min-height: 610px; background: var(--forest); color: #f5f3ed; }
.practice-image { position: relative; min-height: 610px; overflow: hidden; background: #7c806d; }
.practice-image img { width: 100%; height: 100%; min-height: 610px; position: absolute; inset: 0; object-fit: cover; filter: saturate(.55) brightness(.77); }
.practice-image-label { position: absolute; bottom: 27px; left: 34px; font-size: 8px; color: rgba(255,255,255,.8); letter-spacing: .17em; }
.practice-copy { padding: 76px 10.5% 65px; align-self: center; }
.section-kicker-light { color: #b1b396; }
.section-kicker-light span { color: #8e987d; }
.practice-copy h2 { margin: 32px 0 16px; }
.practice-copy h2 em { color: #c4c6a9; }
.practice-intro { max-width: 350px; margin: 0; color: #bdc3b9; font-size: 11px; line-height: 1.8; }
.practice-list { margin-top: 38px; border-top: 1px solid rgba(241,241,226,.2); }
.practice-item { min-height: 69px; display: grid; grid-template-columns: 71px 1fr 20px; gap: 14px; align-items: center; border-bottom: 1px solid rgba(241,241,226,.2); }
.practice-time { font-size: 11px; color: #f3f0e5; }
.practice-time small { font-size: 7px; color: #aeb5a5; }
.practice-item > div { display: flex; flex-direction: column; gap: 4px; }
.practice-item strong { font-weight: 500; font-size: 11px; }
.practice-item > div span { color: #aeb7ad; font-size: 9px; }
.practice-arrow { color: #b9c0ad; font-size: 13px; }
.light-link { margin-top: 25px; padding: 0 0 6px; border: 0; border-bottom: 1px solid rgba(237,239,222,.45); background: transparent; color: #f4f1e7; font-size: 9px; cursor: pointer; }
.light-link span { margin-left: 11px; }

.visit-section { text-align: center; padding: 100px 8% 77px; position: relative; overflow: hidden; }
.visit-flower { position: absolute; right: 10%; top: 55px; font-size: 61px; color: #dedfd1; }
.visit-section .section-kicker { justify-content: center; }
.visit-section h2 { margin-top: 30px; }
.visit-section > p { max-width: 390px; margin: 20px auto 23px; }
.visit-section .button { margin: 0 auto; }
.visit-details { border-top: 1px solid var(--line); margin: 78px auto 0; padding-top: 24px; max-width: 950px; display: grid; grid-template-columns: repeat(3, 1fr); text-align: left; }
.visit-details > div { display: flex; flex-direction: column; gap: 12px; padding-left: 13%; border-right: 1px solid var(--line); color: #64665c; font-size: 10px; line-height: 1.8; }
.visit-details > div:first-child { padding-left: 0; }
.visit-details > div:last-child { border: 0; }
.detail-label { color: #9a9b8a; font-size: 8px; letter-spacing: .15em; }

.site-footer { min-height: 95px; background: #eae8df; border-top: 1px solid var(--line); padding: 20px 6.1%; display: flex; align-items: center; justify-content: space-between; }
.footer-wordmark .brand-seal { width: 32px; height: 32px; }
.footer-wordmark .brand-name { font-size: 12px; }
.footer-wordmark .brand-name span { font-size: 7px; }
.footer-note, .footer-copyright { color: #828377; font-size: 9px; }
.footer-note { font-family: var(--serif); font-style: italic; font-size: 12px; }
.footer-copyright { letter-spacing: .1em; }

.modal-backdrop { position: fixed; inset: 0; z-index: 20; display: grid; place-items: center; padding: 20px; background: rgba(25, 32, 26, .62); backdrop-filter: blur(5px); }
.visit-modal { position: relative; width: min(100%, 490px); max-height: min(92svh, 760px); overflow-y: auto; padding: 52px 55px 42px; background: var(--paper); box-shadow: 0 20px 80px rgba(0,0,0,.2); }
.modal-close { position: absolute; top: 15px; right: 19px; padding: 4px 8px; border: 0; background: transparent; color: #76796d; font-size: 25px; cursor: pointer; }
.visit-modal .eyebrow { margin-bottom: 20px; }
.visit-modal h2 { font-size: 48px; }
.modal-intro { color: #76776c; font-size: 11px; line-height: 1.8; margin: 15px 0 24px; }
.visit-form { display: grid; gap: 15px; }
.visit-form label { display: grid; gap: 7px; color: #686a5f; font-size: 9px; letter-spacing: .05em; }
.visit-form input { width: 100%; border: 1px solid #d5d4ca; background: #fbfaf6; color: var(--ink); padding: 12px; font-size: 11px; outline: none; }
.visit-form input:focus { border-color: #79826c; box-shadow: 0 0 0 2px rgba(121,130,108,.12); }
.visit-form .button { margin-top: 4px; }
.modal-footnote { color: #929286; font-size: 9px; text-align: center; margin: 17px 0 0; }
.visit-success { text-align: center; padding: 14px 0 5px; }
.visit-success .eyebrow { justify-content: center; }
.visit-success h2 { font-size: 56px; }
.success-mark { display: block; color: #929a79; font-size: 30px; margin-bottom: 19px; }
.visit-success .button { margin-top: 6px; }
.modal-enter-active, .modal-leave-active { transition: opacity .22s ease; }
.modal-enter-active .visit-modal, .modal-leave-active .visit-modal { transition: transform .22s ease; }
.modal-enter-from, .modal-leave-to { opacity: 0; }
.modal-enter-from .visit-modal, .modal-leave-to .visit-modal { transform: translateY(12px); }

@media (min-width: 1500px) {
  .site-header, .hero { padding-left: max(6.1%, calc((100% - 1400px) / 2)); padding-right: max(6.1%, calc((100% - 1400px) / 2)); }
  .hero-bottom { left: max(6.1%, calc((100% - 1400px) / 2)); right: max(6.1%, calc((100% - 1400px) / 2)); }
}
@media (max-width: 900px) {
  .site-header { padding: 0 5%; height: 76px; }
  .main-nav { gap: 20px; }
  .hero { padding: 0 5%; min-height: 590px; height: min(680px, calc(100svh - 76px)); grid-template-columns: 48% 52%; }
  .hero h1 { font-size: clamp(54px, 7.5vw, 72px); }
  .hero-bottom { left: 5%; right: 5%; }
  .intro-section { padding: 85px 7%; }
  .practice-copy { padding: 62px 8%; }
  .practice-copy h2 { font-size: 48px; }
  .visit-details > div { padding-left: 9%; }
}
@media (max-width: 650px) {
  html { scroll-padding-top: 70px; }
  .site-header { height: 70px; padding: 0 21px; }
  .brand-seal { width: 34px; height: 34px; }
  .brand-name { font-size: 13px; }
  .menu-toggle { width: 40px; height: 40px; display: flex; flex-direction: column; justify-content: center; align-items: center; gap: 6px; border: 1px solid var(--line); background: transparent; cursor: pointer; }
  .menu-toggle span { display: block; width: 15px; height: 1px; background: var(--ink); }
  .main-nav { position: absolute; top: 69px; left: 0; right: 0; padding: 14px 21px 23px; display: none; flex-direction: column; align-items: stretch; gap: 0; background: var(--paper); border-bottom: 1px solid var(--line); box-shadow: 0 15px 25px rgba(28,34,26,.07); }
  .main-nav.is-open { display: flex; }
  .main-nav > a { padding: 14px 0; border-bottom: 1px solid var(--line); }
  .nav-visit { margin-top: 16px; justify-content: space-between; }
  .hero { display: flex; flex-direction: column; height: auto; min-height: 0; padding: 45px 21px 63px; }
  .hero-copy { padding: 0; }
  .eyebrow { margin-bottom: 22px; }
  .hero h1 { font-size: clamp(54px, 14vw, 76px); }
  .hero-intro { max-width: 315px; font-size: 12px; margin: 22px 0; }
  .hero-actions { gap: 22px; }
  .button { padding: 15px; }
  .hero-note { margin-top: 25px; }
  .hero-visual { height: 390px; margin: 31px 0 0; }
  .image-stamp { width: 95px; height: 95px; top: 20%; right: -30px; }
  .image-caption { left: 17px; bottom: 19px; font-size: 7px; }
  .image-index { top: 18px; right: 18px; }
  .hero-bottom { bottom: 17px; left: 21px; right: 21px; font-size: 7px; }
  .bottom-center { display: none; }
  .intro-section { padding: 68px 23px 57px; }
  .intro-content { margin: 28px 0 42px; grid-template-columns: 1fr; gap: 21px; }
  .intro-content h2, .visit-section h2 { font-size: 45px; }
  .intro-right p { font-size: 11px; }
  .values-row { grid-template-columns: 1fr 1fr 1fr; gap: 5px; padding-top: 19px; }
  .values-row > div { gap: 8px; font-size: 13px; }
  .values-row > p { grid-column: 1 / -1; justify-self: start; margin-top: 24px; font-size: 12px; }
  .practices-section { grid-template-columns: 1fr; }
  .practice-image { min-height: 330px; }
  .practice-image img { min-height: 330px; }
  .practice-image-label { left: 20px; bottom: 19px; }
  .practice-copy { padding: 54px 23px 55px; }
  .practice-copy h2 { font-size: 46px; }
  .practice-list { margin-top: 27px; }
  .visit-section { padding: 72px 22px 55px; }
  .visit-flower { top: 32px; right: 7%; font-size: 42px; }
  .visit-section h2 { margin-top: 26px; }
  .visit-section > p { font-size: 11px; }
  .visit-details { margin-top: 48px; grid-template-columns: 1fr; gap: 0; padding-top: 4px; }
  .visit-details > div, .visit-details > div:first-child { padding: 17px 0; border-right: 0; border-bottom: 1px solid var(--line); gap: 6px; }
  .visit-details > div:last-child { border-bottom: 0; }
  .site-footer { padding: 20px 21px; min-height: 82px; }
  .footer-note { display: none; }
  .footer-copyright { font-size: 7px; }
  .visit-modal { padding: 47px 25px 31px; }
}
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { scroll-behavior: auto !important; animation-duration: .01ms !important; animation-iteration-count: 1 !important; transition-duration: .01ms !important; }
}
</style>
