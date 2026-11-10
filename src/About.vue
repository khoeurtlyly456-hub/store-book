<script setup>
import { ref } from 'vue'

const menuOpen = ref(false)
</script>

<template>
  <main class="about-page">
    <header class="about-header">
      <a class="wordmark" href="/index.html" aria-label="Soma Sanctuary home">
        <span class="brand-seal" aria-hidden="true">
          <svg viewBox="0 0 40 40" fill="none">
            <circle cx="20" cy="20" r="17.5" />
            <path d="M20 6.5c-1.6 5-5 8.6-10.2 10.7C15 18.5 18.4 22 20 27.5c1.6-5.5 5-9 10.2-10.3C25 15.1 21.6 11.5 20 6.5Z" />
            <path d="M20 23v10M14.4 29.5h11.2" />
          </svg>
        </span>
        <span class="brand-name">SOMA<span>SANCTUARY</span></span>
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
        <a href="/index.html#sanctuary" @click="menuOpen = false">The sanctuary</a>
        <a href="/index.html#practices" @click="menuOpen = false">Daily practices</a>
        <a href="/index.html#visit" @click="menuOpen = false">Plan your visit</a>
        <a class="nav-visit" href="/index.html#visit" @click="menuOpen = false">
          <span>Come find stillness</span><span aria-hidden="true">↗</span>
        </a>
      </nav>
    </header>

    <section class="about-hero">
      <img
        class="about-hero-image"
        src="https://images.unsplash.com/photo-1606293926075-69a00dbfde81?auto=format&fit=crop&w=2000&q=88"
        alt="A welcoming temple, framed in warm afternoon light"
      />
      <div class="hero-overlay"></div>
      <div class="about-hero-content">
        <p class="eyebrow"><span></span>A little about us</p>
        <h1>A place to pause.<br /><em>A space to belong.</em></h1>
        <p>
          We believe the sacred isn’t far away. Sometimes it’s as close as a deep breath,
          a shared silence, or an open door.
        </p>
      </div>
      <span class="hero-caption">SOMA SANCTUARY · PUNE, INDIA</span>
      <span class="hero-index">OUR STORY &nbsp; / &nbsp; 01</span>
    </section>

    <section class="story-section">
      <div class="section-kicker"><span>01</span> Why we’re here</div>
      <div class="story-grid">
        <h2>Ancient wisdom.<br /><em>Everyday welcome.</em></h2>
        <div class="story-copy">
          <p>
            SOMA began with a simple thought: what if a temple could feel like a deep
            breath? A place that holds space for stillness and reflection, while welcoming
            you exactly as you are.
          </p>
          <p>
            We draw inspiration from the rituals, rhythms, and generous spirit of sacred
            spaces. Here, tradition meets the everyday—not as something to get right, but
            as an invitation to slow down, notice, and reconnect.
          </p>
        </div>
      </div>
      <div class="story-quote">
        <span class="quote-mark" aria-hidden="true">“</span>
        <p>Come as you are.<br /><em>There is room for you here.</em></p>
        <span class="quote-caption">THE HEART OF SOMA</span>
      </div>
    </section>

    <section class="values-section">
      <div class="values-photo">
        <img
          src="https://images.unsplash.com/photo-1518005020951-eccb494ad742?auto=format&fit=crop&w=1400&q=85"
          alt="Thoughtful architecture opens up to the sky"
          loading="lazy"
        />
        <span>BUILT FOR STILLNESS, OPEN TO LIFE</span>
      </div>
      <div class="values-copy">
        <div class="section-kicker section-kicker-light"><span>02</span> What matters here</div>
        <h2>Less to prove.<br /><em>More room to be.</em></h2>
        <div class="value-list">
          <article>
            <span>01</span>
            <div><h3>Come as you are</h3><p>No dress code for the heart. Every path and every person is welcome.</p></div>
          </article>
          <article>
            <span>02</span>
            <div><h3>Make space for quiet</h3><p>A moment of stillness can be its own kind of beginning.</p></div>
          </article>
          <article>
            <span>03</span>
            <div><h3>Carry it with you</h3><p>The most meaningful rituals are the ones that find their way into daily life.</p></div>
          </article>
        </div>
      </div>
    </section>

    <section class="about-visit">
      <div class="visit-flower" aria-hidden="true">✳</div>
      <div class="section-kicker"><span>03</span> There’s a place for you</div>
      <h2>Our doors are open.<br /><em>So is the kettle.</em></h2>
      <p>Come by for a few quiet minutes, a daily practice, or simply to see where the day takes you.</p>
      <a class="button button-dark" href="/index.html#visit">
        Find your way to Soma <span aria-hidden="true">↗</span>
      </a>
    </section>

    <footer class="about-footer">
      <a class="wordmark" href="/index.html" aria-label="Soma Sanctuary home">
        <span class="brand-seal" aria-hidden="true">
          <svg viewBox="0 0 40 40" fill="none">
            <circle cx="20" cy="20" r="17.5" />
            <path d="M20 6.5c-1.6 5-5 8.6-10.2 10.7C15 18.5 18.4 22 20 27.5c1.6-5.5 5-9 10.2-10.3C25 15.1 21.6 11.5 20 6.5Z" />
            <path d="M20 23v10M14.4 29.5h11.2" />
          </svg>
        </span>
        <span class="brand-name">SOMA<span>SANCTUARY</span></span>
      </a>
      <a href="/index.html">Back to home <span aria-hidden="true">↗</span></a>
      <span class="copyright">© SOMA SANCTUARY 2026</span>
    </footer>
  </main>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,400;0,500;0,600;1,400;1,500&display=swap');

.about-page {
  --paper: #f5f3ed;
  --ink: #242a21;
  --forest: #283c32;
  --moss: #7d8562;
  --line: rgba(36, 42, 33, .17);
  --serif: 'Playfair Display', Georgia, serif;
  min-width: 320px;
  color: var(--ink);
  background: var(--paper);
  font-family: 'DM Sans', sans-serif;
  -webkit-font-smoothing: antialiased;
}
.about-page *, .about-page *::before, .about-page *::after { box-sizing: border-box; }
.about-page a { color: inherit; text-decoration: none; }
.about-page button { font: inherit; }
.about-page ::selection { color: var(--paper); background: #53644b; }
.about-header {
  position: relative; z-index: 3; display: flex; height: 88px; align-items: center;
  justify-content: space-between; padding: 0 6.1%; border-bottom: 1px solid var(--line);
  background: var(--paper);
}
.wordmark { display: inline-flex; align-items: center; gap: 11px; }
.brand-seal { width: 39px; height: 39px; color: var(--forest); }
.brand-seal svg { display: block; width: 100%; height: 100%; stroke: currentColor; stroke-width: 1.15; stroke-linecap: round; stroke-linejoin: round; }
.brand-name { font-size: 15px; letter-spacing: .19em; font-weight: 600; line-height: 1.1; }
.brand-name span { display: block; margin-top: 5px; font-size: 8px; letter-spacing: .26em; font-weight: 500; }
.main-nav { display: flex; align-items: center; gap: 38px; font-size: 11px; letter-spacing: .03em; }
.main-nav > a:not(.nav-visit) { color: #66695e; transition: color .2s; }
.main-nav > a:not(.nav-visit):hover { color: #899171; }
.nav-visit { display: flex; align-items: center; justify-content: space-between; gap: 21px; padding: 13px 17px; color: #fff !important; background: var(--forest); font-size: 10px; transition: background .2s; }
.nav-visit:hover, .button-dark:hover { background: #465847; }
.nav-visit span:last-child { font-size: 14px; }
.menu-toggle { display: none; }
.about-hero { position: relative; height: min(670px, 72vw); min-height: 480px; max-height: 760px; display: flex; align-items: center; overflow: hidden; background: #777966; color: #fff; }
.about-hero-image { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; object-position: center 48%; filter: saturate(.65); }
.hero-overlay { position: absolute; inset: 0; background: linear-gradient(90deg, rgba(24,33,25,.75) 0%, rgba(24,33,25,.43) 52%, rgba(24,33,25,.04) 100%), linear-gradient(0deg, rgba(24,33,25,.25), transparent 40%); }
.about-hero-content { position: relative; z-index: 1; width: min(650px, 80%); margin-left: 12.5%; padding-bottom: 10px; }
.eyebrow, .section-kicker { color: #b6bd9a; font-size: 9px; font-weight: 600; letter-spacing: .18em; text-transform: uppercase; }
.eyebrow { display: flex; align-items: center; gap: 11px; margin: 0 0 27px; }
.eyebrow span { width: 27px; height: 1px; background: currentColor; }
.about-page h1, .about-page h2 { font-family: var(--serif); font-weight: 400; letter-spacing: -.045em; }
.about-hero h1 { margin: 0; font-size: clamp(56px, 7.3vw, 94px); line-height: 1.02; }
.about-hero h1 em { color: #d3d4b8; font-weight: 400; }
.about-hero-content > p:last-child { max-width: 390px; margin: 24px 0 0; color: rgba(255,255,255,.82); font-size: 12px; line-height: 1.9; }
.hero-caption, .hero-index { position: absolute; bottom: 26px; z-index: 1; color: rgba(255,255,255,.82); font-size: 8px; letter-spacing: .16em; }
.hero-caption { left: 6.1%; }
.hero-index { right: 6.1%; }
.story-section { padding: 104px 12.5% 88px; background: #eeece4; }
.section-kicker { display: flex; align-items: center; gap: 14px; color: #888b75; }
.section-kicker > span { color: #b0ad9e; font-size: 8px; }
.story-grid { display: grid; grid-template-columns: 1fr .85fr; gap: 9%; align-items: start; margin: 36px 0 66px; }
.story-grid h2, .values-copy h2, .about-visit h2 { margin: 0; font-size: clamp(42px, 5vw, 67px); line-height: 1.1; }
.story-grid h2 em, .about-visit h2 em { color: #788066; font-weight: 400; }
.story-copy { max-width: 420px; }
.story-copy p { margin: 0 0 16px; color: #73746a; font-size: 11px; line-height: 2; }
.story-quote { position: relative; display: flex; align-items: center; justify-content: center; min-height: 175px; padding: 32px; border-top: 1px solid var(--line); border-bottom: 1px solid var(--line); text-align: center; }
.quote-mark { position: absolute; top: 21px; left: 3px; color: #c9c8b7; font-family: var(--serif); font-size: 56px; line-height: 1; }
.story-quote p { margin: 0; color: #45483c; font-family: var(--serif); font-size: clamp(22px, 3vw, 32px); line-height: 1.4; }
.story-quote p em { color: #85896e; font-weight: 400; }
.quote-caption { position: absolute; right: 0; bottom: 18px; color: #97988b; font-size: 7px; letter-spacing: .15em; }
.values-section { display: grid; grid-template-columns: 1fr 1fr; min-height: 610px; color: #f5f3ed; background: var(--forest); }
.values-photo { position: relative; min-height: 610px; overflow: hidden; background: #777b69; }
.values-photo img { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; filter: saturate(.5) brightness(.72); }
.values-photo > span { position: absolute; bottom: 27px; left: 34px; color: rgba(255,255,255,.8); font-size: 8px; letter-spacing: .17em; }
.values-copy { align-self: center; padding: 70px 11%; }
.section-kicker-light { color: #b1b396; }
.section-kicker-light > span { color: #8e987d; }
.values-copy h2 { margin: 32px 0 34px; }
.values-copy h2 em { color: #c4c6a9; font-weight: 400; }
.value-list { border-top: 1px solid rgba(241,241,226,.2); }
.value-list article { display: grid; grid-template-columns: 27px 1fr; gap: 11px; padding: 20px 0; border-bottom: 1px solid rgba(241,241,226,.2); }
.value-list article > span { padding-top: 2px; color: #aeb396; font-size: 8px; }
.value-list h3 { margin: 0 0 6px; font-size: 11px; font-weight: 500; }
.value-list p { max-width: 340px; margin: 0; color: #bdc3b9; font-size: 10px; line-height: 1.8; }
.about-visit { position: relative; overflow: hidden; padding: 99px 8% 83px; text-align: center; }
.visit-flower { position: absolute; top: 52px; right: 10%; color: #dedfd1; font-size: 61px; }
.about-visit .section-kicker { justify-content: center; }
.about-visit h2 { margin-top: 30px; }
.about-visit > p { max-width: 410px; margin: 19px auto 24px; color: #77786d; font-size: 11px; line-height: 1.9; }
.button { display: inline-flex; align-items: center; justify-content: space-between; gap: 28px; padding: 16px 19px; font-size: 10px; transition: background .2s, transform .2s; }
.button:hover { transform: translateY(-2px); }
.button-dark { color: #fff !important; background: var(--forest); }
.button-dark span { font-size: 14px; }
.about-footer { min-height: 95px; display: flex; align-items: center; justify-content: space-between; padding: 20px 6.1%; border-top: 1px solid var(--line); background: #eae8df; }
.about-footer > a:not(.wordmark), .copyright { color: #828377; font-size: 9px; }
.about-footer > a:not(.wordmark) span { margin-left: 7px; }
.about-footer .brand-seal { width: 32px; height: 32px; }
.about-footer .brand-name { font-size: 12px; }
.about-footer .brand-name span { font-size: 7px; }
.copyright { letter-spacing: .1em; }
@media (min-width: 1500px) { .about-header, .about-footer { padding-right: max(6.1%, calc((100% - 1400px) / 2)); padding-left: max(6.1%, calc((100% - 1400px) / 2)); } }
@media (max-width: 900px) {
  .about-header { height: 76px; padding: 0 5%; }
  .main-nav { gap: 19px; }
  .about-hero { height: 610px; }
  .about-hero-content { margin-left: 8%; }
  .story-section { padding: 82px 8% 70px; }
  .values-copy { padding: 58px 8%; }
  .values-copy h2 { font-size: 48px; }
}
@media (max-width: 650px) {
  .about-header { height: 70px; padding: 0 21px; }
  .brand-seal { width: 34px; height: 34px; }
  .brand-name { font-size: 13px; }
  .menu-toggle { width: 40px; height: 40px; display: flex; flex-direction: column; justify-content: center; align-items: center; gap: 6px; border: 1px solid var(--line); background: transparent; cursor: pointer; }
  .menu-toggle span { display: block; width: 15px; height: 1px; background: var(--ink); }
  .main-nav { position: absolute; top: 69px; left: 0; right: 0; display: none; flex-direction: column; align-items: stretch; gap: 0; padding: 14px 21px 23px; border-bottom: 1px solid var(--line); background: var(--paper); box-shadow: 0 15px 25px rgba(28,34,26,.07); }
  .main-nav.is-open { display: flex; }
  .main-nav > a:not(.nav-visit) { padding: 14px 0; border-bottom: 1px solid var(--line); }
  .nav-visit { margin-top: 16px; }
  .about-hero { min-height: 540px; height: 72svh; max-height: 690px; }
  .about-hero-image { object-position: 55% center; }
  .hero-overlay { background: linear-gradient(90deg, rgba(24,33,25,.73), rgba(24,33,25,.26)), linear-gradient(0deg, rgba(24,33,25,.32), transparent 50%); }
  .about-hero-content { width: auto; margin: 0 23px; }
  .about-hero h1 { font-size: clamp(48px, 12vw, 68px); }
  .about-hero-content > p:last-child { max-width: 330px; font-size: 11px; }
  .hero-caption { left: 21px; bottom: 20px; font-size: 7px; }
  .hero-index { right: 21px; bottom: 20px; font-size: 7px; }
  .story-section { padding: 65px 23px 57px; }
  .story-grid { grid-template-columns: 1fr; gap: 20px; margin: 27px 0 39px; }
  .story-grid h2, .about-visit h2 { font-size: 43px; }
  .story-copy p { font-size: 11px; }
  .story-quote { min-height: 155px; padding: 28px 20px; }
  .quote-mark { top: 17px; }
  .quote-caption { right: 0; bottom: 14px; font-size: 6px; }
  .values-section { grid-template-columns: 1fr; }
  .values-photo { min-height: 330px; }
  .values-photo > span { left: 20px; bottom: 19px; }
  .values-copy { padding: 53px 23px 56px; }
  .values-copy h2 { margin: 26px 0 27px; font-size: 44px; }
  .about-visit { padding: 69px 22px 57px; }
  .visit-flower { top: 29px; right: 7%; font-size: 42px; }
  .about-visit h2 { margin-top: 27px; }
  .about-visit > p { font-size: 11px; }
  .about-footer { min-height: 82px; padding: 18px 21px; }
  .about-footer > a:not(.wordmark) { display: none; }
  .copyright { font-size: 7px; }
}
@media (prefers-reduced-motion: reduce) {
  .about-page *, .about-page *::before, .about-page *::after { scroll-behavior: auto !important; animation-duration: .01ms !important; transition-duration: .01ms !important; }
}
</style>
