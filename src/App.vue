<script setup lang="ts">
import { computed, ref } from 'vue'
import { ArrowDownRight, ArrowRight, ArrowUpRight, Check, Instagram, Menu, Plus, Sparkles, X } from 'lucide-vue-next'

type Service = {
  name: string
  category: string
  description: string
  duration: string
  price: string
  image: string
  tag?: string
}

const menuOpen = ref(false)
const activeFilter = ref('All')
const selectedService = ref('The Skin Reset')
const selectedDate = ref('')
const selectedTime = ref('10:00')
const guestName = ref('')
const guestEmail = ref('')
const bookingSent = ref(false)
const activeReview = ref(0)

const filters = ['All', 'Skin', 'Face', 'Body', 'Brows']

const services: Service[] = [
  {
    name: 'The Skin Reset',
    category: 'Skin',
    description: 'A deep-cleansing, glow-giving facial that gets your skin back to feeling like itself.',
    duration: '60 MIN',
    price: 'FROM R680',
    image: 'https://images.unsplash.com/photo-1570172619644-dfd03ed5d881?auto=format&fit=crop&w=900&q=85',
    tag: 'THE CROWD FAVOURITE',
  },
  {
    name: 'Main Character Brows',
    category: 'Brows',
    description: 'Shape, sculpt and tint. The little detail that changes the whole plot.',
    duration: '35 MIN',
    price: 'FROM R320',
    image: 'https://images.unsplash.com/photo-1512496015851-a90fb38ba796?auto=format&fit=crop&w=900&q=85',
  },
  {
    name: 'The Soft Launch',
    category: 'Face',
    description: 'Fresh skin, considered colour and makeup that still looks like you.',
    duration: '50 MIN',
    price: 'FROM R550',
    image: 'https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?auto=format&fit=crop&w=900&q=85',
  },
  {
    name: 'Out of Office',
    category: 'Body',
    description: 'A slow, full-body reset for when your shoulders have been carrying the group chat.',
    duration: '75 MIN',
    price: 'FROM R820',
    image: 'https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=900&q=85',
    tag: 'SLOW DOWN',
  },
  {
    name: 'The Good Glow',
    category: 'Skin',
    description: 'A brightening ritual with gentle exfoliation and a seriously good finish.',
    duration: '45 MIN',
    price: 'FROM R590',
    image: 'https://images.unsplash.com/photo-1608248543803-ba4f8c70ae0b?auto=format&fit=crop&w=900&q=85',
  },
  {
    name: 'Barely There',
    category: 'Face',
    description: 'A polished, skin-first look for your everyday, your event or absolutely no reason.',
    duration: '40 MIN',
    price: 'FROM R480',
    image: 'https://images.unsplash.com/photo-1596704017254-9b121068fb31?auto=format&fit=crop&w=900&q=85',
  },
]

const filteredServices = computed(() =>
  activeFilter.value === 'All'
    ? services
    : services.filter((service) => service.category === activeFilter.value),
)

const reviews = [
  {
    quote: 'I came in needing a reset and left feeling like the most rested version of myself. The energy is unmatched.',
    name: 'THEA M.',
    detail: 'THE SKIN RESET',
  },
  {
    quote: 'Finally, a beauty space that feels like people, not a production line. The energy is warm, thoughtful and fun.',
    name: 'KAMO P.',
    detail: 'MAIN CHARACTER BROWS',
  },
  {
    quote: 'The treatment was incredible, but the atmosphere? I wanted to move in. Already booked my next visit.',
    name: 'JESS R.',
    detail: 'OUT OF OFFICE',
  },
]

function submitBooking() {
  bookingSent.value = true
}

function changeReview(direction: number) {
  activeReview.value = (activeReview.value + direction + reviews.length) % reviews.length
}

function closeMenu() {
  menuOpen.value = false
}

function chooseService(name: string) {
  selectedService.value = name
  document.getElementById('book')?.scrollIntoView({ behavior: 'smooth' })
}
</script>

<template>
  <div class="site-shell">
    <div class="announcement-bar" aria-label="Beauty without the rulebook">
      <div class="announcement-track">
        <span>GOOD SKIN. LOUD ENERGY.</span><b>✳</b>
        <span>BEAUTY ON YOUR TERMS.</span><b>✳</b>
        <span>GOOD SKIN. LOUD ENERGY.</span><b>✳</b>
        <span>BEAUTY ON YOUR TERMS.</span><b>✳</b>
      </div>
    </div>

    <header class="site-header">
      <a class="brand-lockup" href="#top" aria-label="OFFSCRIPT Beauty Club home" @click="closeMenu">
        <span class="brand-name">OFFSCRIPT<span>.</span></span>
        <span class="brand-caption">BEAUTY CLUB / EST. IN SELF-LOVE</span>
      </a>
      <button class="mobile-menu-button" type="button" :aria-expanded="menuOpen" aria-label="Toggle navigation" @click="menuOpen = !menuOpen">
        <X v-if="menuOpen" :size="22" />
        <Menu v-else :size="22" />
      </button>
      <nav class="main-nav" :class="{ 'nav-open': menuOpen }" aria-label="Main navigation">
        <a href="#rituals" @click="closeMenu">THE RITUALS</a>
        <a href="#about" @click="closeMenu">OUR POINT OF VIEW</a>
        <a href="#love-notes" @click="closeMenu">LOVE NOTES</a>
        <a class="nav-book-link" href="#book" @click="closeMenu">BOOK YOUR MOMENT <ArrowUpRight :size="15" /></a>
      </nav>
    </header>

    <main id="top">
      <section class="hero-section">
        <div class="hero-copy">
          <div class="eyebrow"><span class="eyebrow-dot"></span> NOT YOUR USUAL BEAUTY SPACE</div>
          <h1>Beauty<br />on your<br /><em>own terms.</em></h1>
          <p class="hero-description">A little self-care. A lot of self-expression. Come as you are, leave a little more <em>you.</em></p>
          <div class="hero-actions">
            <a href="#rituals" class="button button-dark">FIND YOUR RITUAL <ArrowUpRight :size="17" /></a>
            <span class="hero-side-note">NO RULES. NO RUSH.<br />JUST REALLY GOOD RITUALS.</span>
          </div>
          <div class="hero-handwritten">you look good<br />in your own skin <span>♡</span></div>
        </div>

        <div class="hero-art">
          <div class="hero-image-main">
            <img src="https://images.unsplash.com/photo-1524504388940-b1c1722653e1?auto=format&fit=crop&w=1200&q=90" alt="Expressive beauty portrait in warm natural light" />
            <div class="image-caption">01 / THE ART OF BEING YOU</div>
          </div>
          <div class="hero-image-small">
            <img src="https://images.unsplash.com/photo-1611930022073-b7a4ba5fcccd?auto=format&fit=crop&w=700&q=85" alt="Minimal skincare products arranged as a still life" />
          </div>
          <div class="hero-sticker"><span>FEEL<br />GOOD<br /><em>FIRST.</em></span><Sparkles :size="19" /></div>
          <div class="hero-orbit">A BEAUTY CLUB FOR THE BEAUTIFULLY UNFILTERED</div>
          <span class="hero-art-index">SCROLL TO FEEL SOMETHING <ArrowDownRight :size="13" /></span>
        </div>

        <div class="hero-bottomline">
          <span>SKIN / BODY / FACE / YOU</span>
          <span>MADE FOR YOUR KIND OF BEAUTIFUL</span>
          <span>SCROLL A LITTLE ↘</span>
        </div>
      </section>

      <div class="marquee-band" aria-hidden="true">
        <div class="marquee-track">
          <span>MORE YOU, LESS SHOULD.</span><b>✳</b><span>MORE YOU, LESS SHOULD.</span><b>✳</b><span>MORE YOU, LESS SHOULD.</span><b>✳</b><span>MORE YOU, LESS SHOULD.</span><b>✳</b>
        </div>
      </div>

      <section id="about" class="manifesto-section section-pad">
        <div class="section-kicker"><span>01 / OUR POINT OF VIEW</span><span>BEAUTY ISN'T A BOX TO FIT INTO.</span></div>
        <div class="manifesto-grid">
          <div class="manifesto-heading">
            <span class="scribble-star">✳</span>
            <h2>Less fixing.<br /><em>More feeling.</em></h2>
          </div>
          <div class="manifesto-copy">
            <p class="manifesto-lead">We're not here to give you a new face. We're here to give you an hour that feels like yours.</p>
            <p>OFFSCRIPT is a beauty club for real skin, changing moods and every version of you. We believe a treatment should feel as good as it looks — thoughtful, a little indulgent and entirely without judgement.</p>
            <a href="#book" class="text-link">A LITTLE TIME FOR YOURSELF <ArrowUpRight :size="16" /></a>
          </div>
        </div>
        <div class="manifesto-stamp"><span>YOUR FACE.<br />YOUR RULES.</span><b>✳</b></div>
      </section>

      <section id="rituals" class="rituals-section section-pad">
        <div class="section-kicker"><span>02 / THE GOOD STUFF</span><span>CONSIDER THIS YOUR MENU.</span></div>
        <div class="rituals-heading-row">
          <div>
            <h2>Pick your<br /><em>kind of magic.</em></h2>
            <p>Good things happen when you make time for you.</p>
          </div>
          <div class="rituals-aside">NOT SURE WHERE TO START?<br /><a href="#book">WE'LL FIGURE IT OUT TOGETHER ↗</a></div>
        </div>
        <div class="filter-row" aria-label="Filter treatments">
          <button v-for="filter in filters" :key="filter" type="button" class="filter-button" :class="{ 'filter-active': activeFilter === filter }" :aria-pressed="activeFilter === filter" @click="activeFilter = filter">{{ filter }}</button>
        </div>
        <div class="service-grid">
          <article v-for="(service, index) in filteredServices" :key="service.name" class="service-card">
            <div class="service-image">
              <img :src="service.image" :alt="service.name + ' treatment inspiration'" loading="lazy" />
              <span v-if="service.tag" class="service-tag">{{ service.tag }}</span>
              <span class="service-number">0{{ index + 1 }}</span>
            </div>
            <div class="service-info">
              <div class="service-topline"><span>{{ service.category }} RITUAL</span><span>{{ service.duration }}</span></div>
              <div class="service-title-line">
                <h3>{{ service.name }}</h3>
                <button class="service-add" type="button" :aria-label="'Choose ' + service.name" @click="chooseService(service.name)"><Plus :size="19" /></button>
              </div>
              <p>{{ service.description }}</p>
              <div class="service-bottomline"><span>{{ service.price }}</span><button type="button" @click="chooseService(service.name)">MAKE IT YOURS <ArrowUpRight :size="14" /></button></div>
            </div>
          </article>
        </div>
        <div class="service-footnote"><span>✳</span> EVERY RITUAL STARTS WITH A CONVERSATION. YOUR SKIN, YOUR PACE, YOUR CALL.</div>
      </section>

      <section class="feature-section">
        <div class="feature-visual">
          <img src="https://images.unsplash.com/photo-1596755389378-c31d21fd1273?auto=format&fit=crop&w=1200&q=85" alt="A beautifully lit self-care ritual" loading="lazy" />
          <div class="feature-image-note">A MOMENT<br />THAT'S ALL YOURS.</div>
          <div class="feature-asterisk">✳</div>
        </div>
        <div class="feature-copy">
          <div class="section-kicker"><span>03 / THE OFFSCRIPT FEELING</span></div>
          <span class="feature-small-title">A SOFTER KIND OF STATEMENT</span>
          <h2>It's not<br />just a glow.<br /><em>It's a whole mood.</em></h2>
          <p>Unplug for a minute. Let the outside world do its thing. Our space is made for switching off, tuning in and remembering that looking after yourself is never extra.</p>
          <div class="feature-perks">
            <div><span>01</span><p>Real conversations<br />before every treatment.</p></div>
            <div><span>02</span><p>Thoughtful rituals<br />for your actual skin.</p></div>
            <div><span>03</span><p>Zero pressure to be<br />anything but yourself.</p></div>
          </div>
          <a href="#book" class="button button-light">COME AS YOU ARE <ArrowUpRight :size="17" /></a>
        </div>
      </section>

      <section class="ritual-steps section-pad">
        <div class="section-kicker"><span>04 / HOW WE DO THINGS</span><span>NO COMPLICATED RULEBOOK HERE.</span></div>
        <h2>Easy does it.<br /><em>That's the ritual.</em></h2>
        <div class="steps-grid">
          <div class="step-card"><span class="step-number">01 / ARRIVE</span><div class="step-symbol">↘</div><h3>Take a breath.</h3><p>Leave the rush at the door. Tell us how you're feeling and what you need.</p></div>
          <div class="step-card"><span class="step-number">02 / UNWIND</span><div class="step-symbol">✳</div><h3>Let us take it from here.</h3><p>Your treatment is tailored around you. No one-size-fits-all anything.</p></div>
          <div class="step-card"><span class="step-number">03 / GLOW</span><div class="step-symbol">♡</div><h3>Back to being you.</h3><p>Walk out feeling lighter, brighter and very much in your own lane.</p></div>
        </div>
      </section>

      <section id="love-notes" class="love-section section-pad">
        <div class="section-kicker"><span>05 / LOVE NOTES</span><span>DON'T JUST TAKE OUR WORD FOR IT.</span></div>
        <div class="love-layout">
          <div class="love-intro">
            <span class="quote-mark">“</span>
            <h2>Word on<br />the <em>street.</em></h2>
            <p>Little notes from people who made a little room for themselves.</p>
          </div>
          <div class="review-panel">
            <div class="review-stars" aria-label="Five out of five stars">★★★★★</div>
            <blockquote>“{{ reviews[activeReview].quote }}”</blockquote>
            <div class="review-byline">
              <div><strong>{{ reviews[activeReview].name }}</strong><span>{{ reviews[activeReview].detail }}</span></div>
              <div class="review-controls">
                <button type="button" aria-label="Previous review" @click="changeReview(-1)">←</button>
                <span>0{{ activeReview + 1 }} / 0{{ reviews.length }}</span>
                <button type="button" aria-label="Next review" @click="changeReview(1)">→</button>
              </div>
            </div>
            <p class="review-demo-note">CONCEPT COPY — REPLACE WITH VERIFIED CLIENT REVIEWS BEFORE LAUNCH.</p>
          </div>
        </div>
      </section>

      <section id="book" class="booking-section section-pad">
        <div class="booking-heading">
          <div class="section-kicker"><span>06 / YOUR TIME</span><span>THE BEST PLAN IS THE ONE YOU MAKE FOR YOU.</span></div>
          <h2>Make a little<br /><em>room for you.</em></h2>
          <p>Choose your ritual, pick a moment and let the good part begin.</p>
          <div class="booking-doodle">YOU DESERVE<br />THE GOOD LIGHT <span>♡</span></div>
        </div>
        <form class="booking-form" @submit.prevent="submitBooking">
          <div class="form-topline"><span>LET'S GET YOU GLOWING.</span><span>01 — 04</span></div>
          <label class="field-label" for="guest-name">WHAT SHOULD WE CALL YOU?</label>
          <input id="guest-name" v-model="guestName" type="text" placeholder="Your name" autocomplete="name" required @input="bookingSent = false" />
          <label class="field-label" for="guest-email">WHERE CAN WE REACH YOU?</label>
          <input id="guest-email" v-model="guestEmail" type="email" placeholder="Your email address" autocomplete="email" required @input="bookingSent = false" />
          <label class="field-label" for="service-choice">WHAT ARE YOU IN THE MOOD FOR?</label>
          <select id="service-choice" v-model="selectedService" required @change="bookingSent = false">
            <option v-for="service in services" :key="service.name" :value="service.name">{{ service.name }}</option>
          </select>
          <div class="form-split">
            <div><label class="field-label" for="booking-date">PICK YOUR DAY</label><input id="booking-date" v-model="selectedDate" type="date" required :min="new Date().toISOString().slice(0, 10)" @change="bookingSent = false" /></div>
            <div><label class="field-label" for="booking-time">YOUR IDEAL TIME</label><select id="booking-time" v-model="selectedTime" @change="bookingSent = false"><option>09:00</option><option>10:00</option><option>11:00</option><option>12:00</option><option>13:00</option><option>14:00</option><option>15:00</option><option>16:00</option></select></div>
          </div>
          <button class="button button-dark booking-submit" type="submit">PREVIEW MY REQUEST <ArrowUpRight :size="17" /></button>
          <p class="form-disclaimer">DEMO FORM: it does not send or store an appointment yet. Connect a booking service or form inbox before accepting real bookings.</p>
          <p v-if="bookingSent" class="form-success" role="status"><Check :size="17" /> Request preview ready, {{ guestName }}. No appointment has been submitted.</p>
        </form>
      </section>
    </main>

    <footer class="site-footer">
      <div class="footer-top">
        <div class="footer-brand"><span class="footer-logo">OFFSCRIPT<span>.</span></span><p>BEAUTY, WITHOUT<br />THE RULEBOOK.</p></div>
        <div class="footer-note"><span>THE WORLD IS LOUD.</span><h2>Make time<br /><em>for your own noise.</em></h2></div>
        <div class="footer-links"><span>FIND YOUR WAY</span><a href="#rituals">THE RITUALS ↗</a><a href="#about">OUR POINT OF VIEW ↗</a><a href="#book">BOOK A MOMENT ↗</a><a href="https://www.instagram.com/" target="_blank" rel="noreferrer">SAY HELLO ↗</a></div>
      </div>
      <div class="footer-bottom"><span>© {{ new Date().getFullYear() }} OFFSCRIPT BEAUTY CLUB</span><span>MADE WITH FEELING, NOT FILTERS.</span><a href="#top">BACK TO TOP ↑</a></div>
    </footer>
    <a class="instagram-float" href="https://www.instagram.com/" target="_blank" rel="noreferrer" aria-label="Instagram"><Instagram :size="19" /></a>
  </div>
</template>