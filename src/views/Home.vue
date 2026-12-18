<template>
  <div class="home">
    <!-- Hero -->
    <section class="hero">
      <div class="hero__banner">
        <img src="../assets/banner.jpg" alt="" aria-hidden="true" />
      </div>
      <div class="hero__inner">
        <img class="hero__avatar" src="../assets/me.png" alt="Austin Cunningham" />
        <h1 class="hero__name">Austin Cunningham</h1>
        <p class="hero__role">Software Engineer at Red Hat</p>
        <div class="hero__social">
          <a href="https://github.com/austincunningham" aria-label="GitHub"><i class="github icon"></i></a>
          <a href="https://twitter.com/auscunningham" aria-label="X (Twitter)">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/></svg>
          </a>
          <a href="https://www.linkedin.com/in/austin-cunningham-90365729/" aria-label="LinkedIn"><i class="linkedin icon"></i></a>
          <a href="https://medium.com/@auscunningham" aria-label="Medium"><i class="medium icon"></i></a>
          <a href="https://dev.to/austincunningham" aria-label="DEV Community">
            <svg viewBox="0 0 448 512" aria-hidden="true"><path d="M120.12 208.29c-3.88-2.9-7.77-4.35-11.65-4.35H91.03v104.47h17.45c3.88 0 7.77-1.45 11.65-4.35 3.88-2.9 5.82-7.25 5.82-13.06v-69.65c-.01-5.8-1.96-10.16-5.83-13.06zM404.1 32H43.9C19.7 32 .06 51.59 0 75.8v360.4C.06 460.41 19.7 480.01 43.9 480h360.2c24.21 0 43.84-19.59 43.9-43.8V75.8c-.06-24.21-19.7-43.8-43.9-43.8zM154.2 291.19c0 18.81-11.61 47.31-48.36 47.25h-46.4V172.98h47.38c35.44 0 47.36 28.46 47.37 47.28l.01 70.93zm100.68-88.66H201.6v38.42h32.57v29.57H201.6v38.41h53.29v29.57h-62.18c-11.16.29-20.44-8.53-20.72-19.69V193.7c-.27-11.15 8.56-20.41 19.71-20.69h63.19l-.01 29.52zm103.64 115.29c-13.2 30.75-36.85 24.63-47.44 0l-38.53-144.8h32.57l29.71 113.72 29.57-113.72h32.58l-38.46 144.8z"/></svg>
          </a>
        </div>
      </div>
    </section>

    <!-- Blog grid, grouped by year -->
    <div class="posts">
      <section
        v-for="section in sort(Object.keys(entries))"
        :key="section"
        class="year-group"
      >
        <h2 class="year-group__title">
          <span class="year-group__badge">{{ section }}</span>
          <span class="year-group__count">{{ entries[section].length }} posts</span>
        </h2>

        <div class="card-grid">
          <router-link
            v-for="entry in sort(entries[section])"
            :key="entry.id"
            :to="{ name: entry.id }"
            class="post-card"
          >
            <div class="post-card__thumb">
              <img
                v-bind:src="`/images/${entry.id}.png`"
                v-bind:alt="`${entry.title} - thumbnail`"
                loading="lazy"
              />
            </div>
            <div class="post-card__body">
              <span class="post-card__date">{{ entry.date }}</span>
              <h3 class="post-card__title">{{ entry.title }}</h3>
              <p class="post-card__desc">{{ entry.description }}</p>
              <span class="post-card__cta">Read post →</span>
            </div>
          </router-link>
        </div>
      </section>
    </div>
  </div>
</template>

<script>
import BLOGENTRIES from "../static/bloglist.json";

export default {
  name: "Home",
  metaInfo: {
    title: 'Austin Cunningham - DevOps Engineer & Technical Writer',
    meta: [
      { name: 'description', content: 'Technical blog by Austin Cunningham, Senior Software Engineer at Red Hat. Tutorials on Kubernetes, OpenShift, Keycloak, DevOps, and cloud-native technologies.' },
      { name: 'keywords', content: 'austin cunningham, kubernetes, openshift, devops, red hat, keycloak, golang, nodejs, cloud native, tutorials, software engineer' },
      { property: 'og:title', content: 'Austin Cunningham - DevOps Engineer & Technical Writer' },
      { property: 'og:description', content: 'Technical blog covering Kubernetes, OpenShift, DevOps, and software development tutorials by Red Hat Software Engineer Austin Cunningham.' },
      { property: 'og:image', content: 'https://austincunningham.ddns.net/social/social.png' },
      { property: 'og:url', content: 'https://austincunningham.ddns.net/' },
      { property: 'og:type', content: 'website' },
      { name: 'twitter:card', content: 'summary_large_image' },
      { name: 'twitter:creator', content: '@auscunningham' },
      { name: 'twitter:title', content: 'Austin Cunningham - DevOps Engineer & Technical Writer' },
      { name: 'twitter:description', content: 'Technical blog covering Kubernetes, OpenShift, DevOps, and software development tutorials.' },
      { name: 'twitter:image', content: 'https://austincunningham.ddns.net/social/social.png' }
    ]
  },
  computed: {
    entries() {
      return BLOGENTRIES;
    },
  },
  methods: {
    sort: function (arr) {
      return arr.slice().reverse();
    },
  },
};
</script>

<style scoped>
.home {
  padding-bottom: 1rem;
}

/* ------------------------------------------------------------------- Hero */
.hero {
  position: relative;
  margin: clamp(1rem, 3vw, 1.75rem) auto 0;
  max-width: 1100px;
  padding: 0 1.5rem clamp(1.25rem, 3vw, 1.75rem);
  border-radius: 20px;
  background: var(--brand-gradient);
  color: var(--text-onbrand);
  overflow: hidden;
  box-shadow: var(--shadow-lg);
}
.hero__banner {
  position: relative;
  margin: 0 -1.5rem;
  height: clamp(96px, 13vw, 150px);
  overflow: hidden;
}
.hero__banner img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center 40%;
  display: block;
}
/* Soft fade from the photo into the brand gradient below */
.hero__banner::after {
  content: "";
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  height: 55%;
  background: linear-gradient(to bottom,
    transparent,
    color-mix(in srgb, var(--primary-strong) 55%, transparent));
  pointer-events: none;
}
.hero__inner {
  position: relative;
  text-align: center;
  max-width: 640px;
  margin: 0 auto;
}
.hero__avatar {
  width: 84px;
  height: 84px;
  margin-top: -46px;
  position: relative;
  z-index: 1;
  border-radius: 50%;
  object-fit: cover;
  border: 3px solid #fff;
  box-shadow: var(--shadow-lg);
}
.hero__name {
  color: #fff;
  font-size: clamp(1.45rem, 3.5vw, 2rem);
  margin: 0.55rem 0 0.15rem;
}
.hero__role {
  font-weight: 600;
  font-size: 0.95rem;
  margin: 0;
  opacity: 0.95;
}
.hero__social {
  margin-top: 0.9rem;
  display: flex;
  justify-content: center;
  gap: 0.5rem;
}
.hero__social a {
  display: inline-grid;
  place-items: center;
  width: 40px;
  height: 40px;
  border-radius: 11px;
  background: rgba(255, 255, 255, .15);
  color: #fff;
  transition: transform .2s ease, background .2s ease;
}
.hero__social a:hover {
  transform: translateY(-3px);
  background: rgba(255, 255, 255, .28);
}
.hero__social i { margin: 0; }
.hero__social svg {
  width: 15px;
  height: 15px;
  fill: currentColor;
  display: block;
  /* Font-icon glyphs render ~4px low; nudge SVGs to match their optical center */
  transform: translateY(4px);
}

/* ------------------------------------------------------------------ Posts */
.posts {
  max-width: 1100px;
  margin: 0 auto;
  padding: 0 1.5rem;
}

.year-group {
  margin-top: clamp(2rem, 5vw, 3.5rem);
}
.year-group__title {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 1.25rem;
}
.year-group__badge {
  font-size: 1.5rem;
  font-weight: 700;
  background: var(--brand-gradient);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}
.year-group__count {
  font-size: 0.8rem;
  font-weight: 500;
  color: var(--text-muted);
  background: var(--surface-2);
  border: 1px solid var(--border);
  padding: 0.2rem 0.6rem;
  border-radius: 999px;
}

.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 1.5rem;
}

.post-card {
  display: flex;
  flex-direction: column;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  overflow: hidden;
  box-shadow: var(--shadow-sm);
  color: inherit;
  transition: transform .25s ease, box-shadow .25s ease, border-color .25s ease;
}
.post-card:hover {
  transform: translateY(-6px);
  box-shadow: var(--shadow-lg);
  border-color: var(--primary);
  color: inherit;
}
.post-card__thumb {
  aspect-ratio: 16 / 9;
  overflow: hidden;
  background: var(--surface-2);
  border-bottom: 1px solid var(--border);
  display: grid;
  place-items: center;
  padding: 0.75rem;
}
.post-card__thumb img {
  width: 100%;
  height: 100%;
  object-fit: contain;
  background: #fff;
  border-radius: var(--radius-sm);
  transition: transform .4s ease;
}
.post-card:hover .post-card__thumb img {
  transform: scale(1.06);
}
.post-card__body {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  padding: 1.1rem 1.25rem 1.3rem;
  flex: 1;
}
.post-card__date {
  font-size: 0.78rem;
  font-weight: 600;
  letter-spacing: 0.02em;
  text-transform: uppercase;
  color: var(--primary);
}
.post-card__title {
  font-size: 1.15rem;
  line-height: 1.3;
  margin: 0;
}
.post-card__desc {
  font-size: 0.9rem;
  color: var(--text-muted);
  margin: 0;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.post-card__cta {
  margin-top: auto;
  padding-top: 0.5rem;
  font-weight: 600;
  font-size: 0.9rem;
  color: var(--primary);
}

@media (max-width: 500px) {
  .card-grid { grid-template-columns: 1fr; }
}
</style>
