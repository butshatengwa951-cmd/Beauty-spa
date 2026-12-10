<script setup lang="ts">
import { computed, ref } from 'vue'
import { ArrowUpRight, Check, Instagram, Menu, Plus, Sparkles, X } from 'lucide-vue-next'

type Treatment = {
  name: string
  category: string
  description: string
  duration: string
  price: string
  image: string
  note?: string
}

const menuOpen = ref(false)
const activeFilter = ref('All')
const selectedTreatment = ref('The Botanical Facial')
const guestName = ref('')
const guestEmail = ref('')
const preferredDate = ref('')
const preferredTime = ref('10:00')
const guestNote = ref('')
const requestPreview = ref(false)
const activeReview = ref(0)

const filters = ['All', 'Facials', 'Massage', 'Body', 'Beauty']

const treatments: Treatment[] = [
  {
    name: 'The Botanical Facial',
    category: 'Facials',
    description: 'A skin-first facial with a deep cleanse, gentle exfoliation and a nourishing mask chosen for your skin.',
    duration: '60 MIN',
    price: 'FROM R750',
    image: 'https://images.unsplash.com/photo-1570172619644-dfd03ed5d881?auto=format&fit=crop&w=1000&q=85',
    note: 'SIGNATURE TREATMENT',
  },
  {
    name: 'Deep Tissue Massage',
    category: 'Massage',
    description: 'Slow, focused pressure to ease stubborn tension and help you properly switch off.',
    duration: '60 / 90 MIN',
    price: 'FROM R850',
    image: 'https://images.unsplash.com/photo-1519823551278-64ac92734fb1?auto=format&fit=crop&w=1000&q=85',
  },
  {
    name: 'Aromatherapy Escape',
    category: 'Massage',
    description: 'A flowing full-body massage with aromatic oils and a pace that invites you to exhale.',
    duration: '75 MIN',
    price: 'FROM R950',
    image: 'https://images.unsplash.com/photo-1544161515-4ab6ce6db874?auto=format&fit=crop&w=1000&q=85',
    note: 'MOST LOVED',
  },
  {
    name: 'Salt & Sage Body Polish',
    category: 'Body',
    description: 'A full-body exfoliation to buff away dullness, followed by a rich, comforting body moisturiser.',
    duration: '50 MIN',
    price: 'FROM R680',
    image: 'https://images.unsplash.com/photo-1600334129128-685c5582fd35?auto=format&fit=crop&w=1000&q=85',
  },
  {
    name: 'Restore Foot Ritual',
    category: 'Beauty',
    description: 'A warm soak, exfoliation, nourishing care and a polished finish for wonderfully lighter feet.',
    duration: '45 MIN',
    price: 'FROM R520',
    image: 'https://images.unsplash.com/photo-1515377905703-c4788e51af15?auto=format&fit=crop&w=1000&q=85',
  },
  {
    name: 'The Clear Mind Facial',
    category: 'Facials',
    description: 'A calming, hydration-focused facial that leaves skin comfortable, fresh and replenished.',
    duration: '45 MIN',
    price: 'FROM R620',
    image: 'https://images.unsplash.com/photo-1608248543803-ba4f8c70ae0b?auto=format&fit=crop&w=1000&q=85',
  },
]

const filteredTreatments = computed(() =>
  activeFilter.value === 'All'
    ? treatments
    : treatments.filter((treatment) => treatment.category === activeFilter.value),
)

const packages = [
  {
    number: '01',
    name: 'The Half-Day Hideaway',
    description: 'A little of everything you need: a signature facial, a relaxing massage and time to linger.',
    duration: '3 HOURS',
    price: 'FROM R1 850',
    image: 'https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=900&q=85',
    tone: 'sand',
  },
  {
    number: '02',
    name: 'The Full Reset',
    description: 'Our unhurried escape: body polish, full-body massage and a replenishing facial.',
    duration: '4 HOURS',
    price: 'FROM R2 450',
    image: 'https://images.unsplash.com/photo-1544161515-4ab6ce6db874?auto=format&fit=crop&w=900&q=85',
    tone: 'sage',
  },
  {
    number: '03',
    name: 'Together, Unplugged',
    description: 'A shared spa moment for two, with side-by-side treatments and time to reconnect.',
    duration: '2 HOURS',
    price: 'FROM R2 100 / TWO',
    image: 'https://images.unsplash.com/photo-1519823551278-64ac92734fb1?auto=format&fit=crop&w=900&q=85',
    tone: 'clay',
  },
]

const reviews = [
  {
    quote: 'The kind of place where your shoulders drop the moment you walk in. I left feeling lighter in every way.',
    name: 'CLIENT NOTE 01',
    detail: 'MASSAGE EXPERIENCE',
  },
  {
    quote: 'Thoughtful from start to finish. The treatment felt personal, never rushed, and my skin was glowing afterwards.',
    name: 'CLIENT NOTE 02',
    detail: 'FACIAL EXPERIENCE',
  },
  {
    quote: 'A proper pause from the noise. Beautiful atmosphere, kind people and the most relaxing afternoon.',
    name: 'CLIENT NOTE 03',
    detail: 'SPA DAY EXPERIENCE',
  },
]

function chooseTreatment(name: string) {
  selectedTreatment.value = name
  requestPreview.value = false
  document.getElementById('book')?.scrollIntoView({ behavior: 'smooth' })
}

function changeReview(direction: number) {
  activeReview.value = (activeReview.value + direction + reviews.length) % reviews.length
}

function closeMenu() {
  menuOpen.value = false
}

function previewRequest() {
  requestPreview.value = true
}
</script>

<template>
  <div class="site-shell">
    <div class="announcement-bar">
      <div class="announcement-track">
        <span>TAKE A BREATH.</span><b>✳</b><span>STAY A LITTLE LONGER.</span><b>✳</b>
        <span>TAKE A BREATH.</span><b>✳</b><span>STAY A LITTLE LONGER.</span><b>✳</b>
      </div>
    </div>

    <header class="site-header">
      <a class="brand-lockup" href="#top" aria-label="SOMA Beauty Spa home" @click="closeMenu">
        <span class="brand-name">SŌMA<span>°</span></span>
        <span class="brand-caption">BEAUTY SPA / A PLACE TO RETURN TO YOU</span>
      </a>
      <button class="mobile-menu-button" type="button" :aria-expanded="menuOpen" aria-label="Toggle navigation" @click="menuOpen = !menuOpen">
        <X v-if="menuOpen" :size="22" />
        <Menu v-else :size="22" />
      </button>
      <nav class="main-nav" :class="{ 'nav-open': menuOpen }" aria-label="Main navigation">
        <a href="#treatments" @click="closeMenu">TREATMENTS</a>
        <a href="#the-spa" @click="closeMenu">THE SPA</a>
        <a href="#spa-days" @click="closeMenu">SPA DAYS</a>
        <a href="#contact" @click="closeMenu">FIND YOUR CALM</a>
        <a class="nav-book-link" href="#book" @click="closeMenu">BOOK A VISIT <ArrowUpRight :size="15" /></a>
      </nav>
    </header>

    <main id="top">
      <section class="hero-section">
        <div class="hero-copy">
          <div class="eyebrow"><span class="eyebrow-dot"></span> A BEAUTY SPA FOR THE SENSES</div>
          <h1>Come back<br />to <em>yourself.</em></h1>
          <p class="hero-description">A sanctuary for skin, body and mind. Step away from the everyday and into a slower, softer kind of beautiful.</p>
          <div class="hero-actions">
            <a href="#treatments" class="button button-dark">EXPLORE TREATMENTS <ArrowUpRight :size="17" /></a>
            <span class="hero-side-note">SLOW DOWN.<br />LET GO. FEEL GOOD.</span>
          </div>
          <div class="hero-handwritten">this moment<br />is yours <span>✳</span></div>
        </div>

        <div class="hero-art">
          <div class="hero-image-main">
            <img src="https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=1400&q=90" alt="Peaceful spa setting with water and warm natural light" />
            <div class="image-caption">01 / YOUR PAUSE STARTS HERE</div>
          </div>
          <div class="hero-image-small">
            <img src="https://images.unsplash.com/photo-1570172619644-dfd03ed5d881?auto=format&fit=crop&w=700&q=85" alt="Relaxing facial spa treatment" />
          </div>
          <div class="hero-sticker"><span>REST IS<br />A FORM OF<br /><em>RITUAL.</em></span><Sparkles :size="18" /></div>
          <div class="hero-orbit">SKIN / BODY / MIND / BALANCE</div>
          <span class="hero-art-index">A MOMENT TO EXHALE ↘</span>
        </div>

        <div class="hero-bottomline">
          <span>FACIALS / MASSAGE / BODY / BEAUTY</span>
          <span>YOUR WELLBEING, WITHOUT THE RUSH</span>
          <span>SCROLL TO UNWIND ↘</span>
        </div>
      </section>

      <div class="marquee-band" aria-hidden="true">
        <div class="marquee-track">
          <span>MAKE SPACE FOR STILLNESS.</span><b>✳</b><span>MAKE SPACE FOR STILLNESS.</span><b>✳</b>
          <span>MAKE SPACE FOR STILLNESS.</span><b>✳</b><span>MAKE SPACE FOR STILLNESS.</span><b>✳</b>
        </div>
      </div>

      <section id="the-spa" class="manifesto-section section-pad">
        <div class="section-kicker"><span>01 / THE SOMA PHILOSOPHY</span><span>WELLBEING IS NOT A LUXURY. IT'S A RETURN.</span></div>
        <div class="manifesto-grid">
          <div class="manifesto-heading">
            <span class="scribble-star">✳</span>
            <h2>An exhale<br /><em>for the senses.</em></h2>
          </div>
          <div class="manifesto-copy">
            <p class="manifesto-lead">Think of SOMA as your permission slip to pause.</p>
            <p>We bring together considered beauty treatments and restorative spa rituals in one welcoming space. From skin-loving facials to deeply relaxing massages, every visit is an invitation to slow down, settle in and leave feeling renewed.</p>
            <a href="#book" class="text-link">MAKE TIME FOR YOURSELF <ArrowUpRight :size="16" /></a>
          </div>
        </div>
        <div class="manifesto-stamp"><span>PAUSE.<br />BREATHE.<br />RESTORE.</span><b>✳</b></div>
      </section>

      <section id="treatments" class="treatments-section section-pad">
        <div class="section-kicker"><span>02 / THE TREATMENT MENU</span><span>CARE, WITH ROOM TO BREATHE.</span></div>
        <div class="treatments-heading-row">
          <div>
            <h2>Find your<br /><em>way to unwind.</em></h2>
            <p>From targeted skin treatments to head-to-toe relaxation.</p>
          </div>
          <div class="treatments-aside">A LITTLE UNSURE?<br /><a href="#book">TELL US WHAT YOU NEED ↗</a></div>
        </div>
        <div class="filter-row" aria-label="Filter spa treatments">
          <button v-for="filter in filters" :key="filter" type="button" class="filter-button" :class="{ 'filter-active': activeFilter === filter }" :aria-pressed="activeFilter === filter" @click="activeFilter = filter">{{ filter }}</button>
        </div>
        <div class="service-grid">
          <article v-for="(treatment, index) in filteredTreatments" :key="treatment.name" class="service-card">
            <div class="service-image">
              <img :src="treatment.image" :alt="treatment.name + ' spa treatment'" loading="lazy" />
              <span v-if="treatment.note" class="service-tag">{{ treatment.note }}</span>
              <span class="service-number">0{{ index + 1 }}</span>
            </div>
            <div class="service-info">
              <div class="service-topline"><span>{{ treatment.category }}</span><span>{{ treatment.duration }}</span></div>
              <div class="service-title-line">
                <h3>{{ treatment.name }}</h3>
                <button class="service-add" type="button" :aria-label="'Enquire about ' + treatment.name" @click="chooseTreatment(treatment.name)"><Plus :size="18" /></button>
              </div>
              <p>{{ treatment.description }}</p>
              <div class="service-bottomline"><span>{{ treatment.price }}</span><button type="button" @click="chooseTreatment(treatment.name)">ENQUIRE <ArrowUpRight :size="14" /></button></div>
            </div>
          </article>
        </div>
        <div class="service-footnote"><span>✳</span> SAMPLE MENU AND PRICING — FINAL TREATMENTS ARE CONFIRMED DURING CONSULTATION.</div>
      </section>

      <section class="feature-section">
        <div class="feature-visual">
          <img src="https://images.unsplash.com/photo-1519823551278-64ac92734fb1?auto=format&fit=crop&w=1200&q=85" alt="A calm massage treatment room" loading="lazy" />
          <div class="feature-image-note">LEAVE THE DAY<br />AT THE DOOR.</div>
          <div class="feature-asterisk">✳</div>
        </div>
        <div class="feature-copy">
          <div class="section-kicker"><span>03 / THE SOMA EXPERIENCE</span></div>
          <span class="feature-small-title">A LITTLE MORE THAN A TREATMENT</span>
          <h2>Arrive as you are.<br /><em>Leave restored.</em></h2>
          <p>Soft light, thoughtful details and time that belongs to you. We believe the experience begins before your treatment and stays with you long after you leave.</p>
          <div class="feature-perks">
            <div><span>01</span><p>A warm welcome<br />and time to settle in.</p></div>
            <div><span>02</span><p>Care chosen around<br />your needs.</p></div>
            <div><span>03</span><p>A quieter mind<br />and a lighter step.</p></div>
          </div>
          <a href="#spa-days" class="button button-light">EXPLORE SPA DAYS <ArrowUpRight :size="17" /></a>
        </div>
      </section>

      <section id="spa-days" class="packages-section section-pad">
        <div class="section-kicker"><span>04 / SPA DAYS & EXPERIENCES</span><span>MAKE A DAY OF IT.</span></div>
        <div class="packages-heading">
          <h2>Stay for<br /><em>the feeling.</em></h2>
          <p>For the days when one treatment simply isn't enough. Settle into a longer escape, on your own or with someone you love.</p>
        </div>
        <div class="package-grid">
          <article v-for="pack in packages" :key="pack.number" class="package-card" :class="'package-' + pack.tone">
            <div class="package-image"><img :src="pack.image" :alt="pack.name + ' spa day experience'" loading="lazy" /><span>{{ pack.number }}</span></div>
            <div class="package-info">
              <div class="package-meta"><span>{{ pack.duration }}</span><span>{{ pack.price }}</span></div>
              <h3>{{ pack.name }}</h3>
              <p>{{ pack.description }}</p>
              <button type="button" @click="chooseTreatment(pack.name)">ENQUIRE ABOUT THIS DAY <ArrowUpRight :size="14" /></button>
            </div>
          </article>
        </div>
        <p class="package-note">PACKAGE NAMES, INCLUSIONS AND PRICES ARE PLACEHOLDERS TO BE PERSONALISED FOR THE SPA.</p>
      </section>

      <section class="ritual-steps section-pad">
        <div class="section-kicker"><span>05 / YOUR VISIT, UNRUSHED</span><span>THREE LITTLE STEPS TO A RESET.</span></div>
        <h2>Let the outside<br /><em>world wait.</em></h2>
        <div class="steps-grid">
          <div class="step-card"><span class="step-number">01 / ARRIVE</span><div class="step-symbol">↘</div><h3>Settle in.</h3><p>Arrive a little early, take a breath and let us know what you need from your visit.</p></div>
          <div class="step-card"><span class="step-number">02 / UNWIND</span><div class="step-symbol">✳</div><h3>Let go for a while.</h3><p>Your therapist guides you through a considered treatment at a pace that feels right.</p></div>
          <div class="step-card"><span class="step-number">03 / RESTORE</span><div class="step-symbol">♡</div><h3>Take the calm with you.</h3><p>Ease back into the day with a little more space, softness and energy.</p></div>
        </div>
      </section>

      <section id="love-notes" class="love-section section-pad">
        <div class="section-kicker"><span>06 / KIND WORDS</span><span>THE FEELING SPEAKS FOR ITSELF.</span></div>
        <div class="love-layout">
          <div class="love-intro">
            <span class="quote-mark">“</span>
            <h2>Notes from<br /><em>the quiet.</em></h2>
            <p>A few words about what it feels like to take time for yourself.</p>
          </div>
          <div class="review-panel">
            <div class="review-stars" aria-label="Five decorative stars">★★★★★</div>
            <blockquote>“{{ reviews[activeReview].quote }}”</blockquote>
            <div class="review-byline">
              <div><strong>{{ reviews[activeReview].name }}</strong><span>{{ reviews[activeReview].detail }}</span></div>
              <div class="review-controls">
                <button type="button" aria-label="Previous review" @click="changeReview(-1)">←</button>
                <span>0{{ activeReview + 1 }} / 0{{ reviews.length }}</span>
                <button type="button" aria-label="Next review" @click="changeReview(1)">→</button>
              </div>
            </div>
            <p class="review-demo-note">PLACEHOLDER TESTIMONIALS — REPLACE WITH VERIFIED GUEST REVIEWS BEFORE LAUNCH.</p>
          </div>
        </div>
      </section>

      <section id="book" class="booking-section section-pad">
        <div class="booking-heading">
          <div class="section-kicker"><span>07 / YOUR TIME</span><span>YOUR LITTLE ESCAPE STARTS HERE.</span></div>
          <h2>Make space<br /><em>for yourself.</em></h2>
          <p>Tell us what you're looking for and when you'd like to visit. We'll use your enquiry to start planning your spa experience.</p>
          <div class="booking-doodle">A MOMENT OF<br />CALM LOOKS GOOD ON YOU <span>✳</span></div>
        </div>
        <form class="booking-form" @submit.prevent="previewRequest">
          <div class="form-topline"><span>PLAN YOUR SPA VISIT</span><span>ENQUIRY / 01</span></div>
          <label class="field-label" for="guest-name">YOUR NAME</label>
          <input id="guest-name" v-model="guestName" type="text" placeholder="How should we address you?" autocomplete="name" required @input="requestPreview = false" />
          <label class="field-label" for="guest-email">YOUR EMAIL</label>
          <input id="guest-email" v-model="guestEmail" type="email" placeholder="Where can we reach you?" autocomplete="email" required @input="requestPreview = false" />
          <label class="field-label" for="treatment-choice">WHAT WOULD YOU LIKE TO EXPERIENCE?</label>
          <select id="treatment-choice" v-model="selectedTreatment" required @change="requestPreview = false">
            <option v-for="treatment in [...treatments.map(t => t.name), ...packages.map(p => p.name)]" :key="treatment" :value="treatment">{{ treatment }}</option>
          </select>
          <div class="form-split">
            <div><label class="field-label" for="booking-date">PREFERRED DATE</label><input id="booking-date" v-model="preferredDate" type="date" required :min="new Date().toISOString().slice(0, 10)" @change="requestPreview = false" /></div>
            <div><label class="field-label" for="booking-time">PREFERRED TIME</label><select id="booking-time" v-model="preferredTime" @change="requestPreview = false"><option>09:00</option><option>10:00</option><option>11:00</option><option>12:00</option><option>13:00</option><option>14:00</option><option>15:00</option><option>16:00</option></select></div>
          </div>
          <label class="field-label" for="guest-note">ANYTHING ELSE WE SHOULD KNOW? (OPTIONAL)</label>
          <textarea id="guest-note" v-model="guestNote" rows="3" placeholder="A treatment preference, special occasion or question..." @input="requestPreview = false"></textarea>
          <button class="button button-dark booking-submit" type="submit">PREVIEW MY ENQUIRY <ArrowUpRight :size="17" /></button>
          <p class="form-disclaimer">THIS IS A STATIC DEMO FORM. IT DOES NOT SEND OR CONFIRM BOOKINGS. CONNECT A FORM SERVICE OR BOOKING PLATFORM BEFORE ACCEPTING REAL ENQUIRIES.</p>
          <div v-if="requestPreview" class="form-success" role="status">
            <Check :size="18" />
            <div><strong>Your enquiry is ready, {{ guestName }}.</strong><span>{{ selectedTreatment }} · {{ preferredDate }} · {{ preferredTime }}. This is a preview only; nothing has been sent.</span></div>
          </div>
        </form>
      </section>
    </main>

    <footer id="contact" class="site-footer">
      <div class="footer-top">
        <div class="footer-brand"><span class="footer-logo">SŌMA<span>°</span></span><p>BEAUTY SPA<br />A PLACE TO RETURN TO YOU.</p></div>
        <div class="footer-note"><span>LEAVE A LITTLE LIGHTER.</span><h2>Take the calm<br /><em>with you.</em></h2></div>
        <div class="footer-links"><span>EXPLORE SOMA</span><a href="#treatments">TREATMENTS ↗</a><a href="#the-spa">THE SPA ↗</a><a href="#spa-days">SPA DAYS ↗</a><a href="#book">ENQUIRE / BOOK ↗</a><a href="https://www.instagram.com/" target="_blank" rel="noreferrer">INSTAGRAM ↗</a></div>
      </div>
      <div class="footer-bottom"><span>© {{ new Date().getFullYear() }} SŌMA BEAUTY SPA</span><span>TAKE A BREATH. YOU'RE HERE.</span><a href="#top">BACK TO THE TOP ↑</a></div>
    </footer>
    <a class="instagram-float" href="https://www.instagram.com/" target="_blank" rel="noreferrer" aria-label="Instagram"><Instagram :size="19" /></a>
  </div>
</template>