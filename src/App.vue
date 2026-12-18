<template>
  <div id="app">
    <header class="site-header">
      <router-link to="/" class="site-header__brand">
        <img class="site-header__logo" src="./assets/me.png" alt="Austin Cunningham" />
        <span>Austin Cunningham</span>
      </router-link>
      <nav class="site-header__nav">
        <router-link to="/" class="site-header__link">Home</router-link>
        <a href="https://github.com/austincunningham" class="site-header__link" target="_blank" rel="noopener">GitHub</a>
        <button
          class="theme-toggle"
          @click="toggleTheme"
          :aria-label="theme === 'dark' ? 'Switch to light mode' : 'Switch to dark mode'"
          :title="theme === 'dark' ? 'Switch to light mode' : 'Switch to dark mode'"
        >
          <span v-if="theme === 'dark'">☀️</span>
          <span v-else>🌙</span>
        </button>
      </nav>
    </header>

    <main class="site-main">
      <router-view></router-view>
    </main>

    <footer class="site-footer">
      <p>© {{ year }} Austin Cunningham ·
        <router-link to="/privacy-policy">Privacy</router-link> ·
        <router-link to="/cookie-policy">Cookies</router-link>
      </p>
    </footer>

    <!-- GDPR Cookie Consent Banner -->
    <div class="cookie-banner" v-show="showCookieBanner">
      <div class="cookie-banner__header">🍪 Cookie Consent</div>
      <p class="cookie-banner__text">
        We use cookies to enhance your experience and analyze site traffic. You
        can choose which cookies to accept.
      </p>

      <div class="cookie-banner__categories">
        <div class="cookie-banner__row">
          <span class="cookie-banner__check">✓</span>
          <span><strong>Essential</strong> — Required for site functionality (always active)</span>
        </div>
        <label class="cookie-banner__row cookie-banner__row--toggle">
          <input type="checkbox" v-model="analyticsConsent">
          <span><strong>Analytics</strong> — Google Analytics for usage statistics</span>
        </label>
      </div>

      <div class="cookie-banner__actions">
        <button @click="acceptSelected" class="cookie-banner__btn cookie-banner__btn--ghost">Accept Selected</button>
        <button @click="acceptAll" class="cookie-banner__btn cookie-banner__btn--primary">Accept All</button>
        <button @click="rejectAll" class="cookie-banner__btn cookie-banner__btn--reject">Reject All</button>
      </div>

      <div class="cookie-banner__links">
        <router-link to="/privacy-policy">Privacy Policy</router-link> ·
        <router-link to="/cookie-policy">Cookie Policy</router-link>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'app',
  components: {},
  data() {
    return {
      showCookieBanner: false,
      analyticsConsent: true,
      theme: 'light',
      year: new Date().getFullYear(),
    }
  },
  mounted() {
    this.theme = document.documentElement.getAttribute('data-theme') || 'light';
    this.checkCookieConsent();
  },
  methods: {
    toggleTheme() {
      this.theme = this.theme === 'dark' ? 'light' : 'dark';
      document.documentElement.setAttribute('data-theme', this.theme);
      try { localStorage.setItem('theme', this.theme); } catch (e) { /* ignore */ }
    },

    checkCookieConsent() {
      const consent = localStorage.getItem('cookieConsent');
      if (!consent) {
        this.showCookieBanner = true;
      } else {
        const consentData = JSON.parse(consent);
        this.analyticsConsent = consentData.analytics || false;
        this.loadAnalyticsIfConsented();
      }
    },

    acceptAll() {
      this.analyticsConsent = true;
      this.saveConsent();
      this.loadGoogleAnalytics();
    },

    acceptSelected() {
      this.saveConsent();
      if (this.analyticsConsent) {
        this.loadGoogleAnalytics();
      }
    },

    rejectAll() {
      this.analyticsConsent = false;
      this.saveConsent();
    },

    saveConsent() {
      const consentData = {
        analytics: this.analyticsConsent,
        timestamp: new Date().toISOString(),
        version: '1.0'
      };
      localStorage.setItem('cookieConsent', JSON.stringify(consentData));
      this.showCookieBanner = false;
    },

    loadAnalyticsIfConsented() {
      if (this.analyticsConsent) {
        this.loadGoogleAnalytics();
      }
    },

    loadGoogleAnalytics() {
      if (!window.gtag) {
        const script1 = document.createElement('script');
        script1.async = true;
        script1.src = 'https://www.googletagmanager.com/gtag/js?id=UA-138297422-1';
        document.head.appendChild(script1);

        const script2 = document.createElement('script');
        script2.innerHTML = `
          window.dataLayer = window.dataLayer || [];
          function gtag(){dataLayer.push(arguments);}
          gtag('js', new Date());
          gtag('config', 'UA-138297422-1');
        `;
        document.head.appendChild(script2);
      }
    }
  }
}
</script>

<style>
#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.site-main {
  flex: 1;
}

/* ---------------------------------------------------------- Cookie banner */
.cookie-banner {
  position: fixed;
  bottom: 20px;
  right: 20px;
  max-width: 400px;
  width: calc(100vw - 40px);
  z-index: 1000;
  background: var(--surface);
  color: var(--text);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  box-shadow: var(--shadow-lg);
  padding: 1.25rem;
}
.cookie-banner__header {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 1.05rem;
  margin-bottom: 0.5rem;
}
.cookie-banner__text {
  font-size: 0.875rem;
  color: var(--text-muted);
  margin-bottom: 1rem;
}
.cookie-banner__categories {
  margin-bottom: 1rem;
  display: grid;
  gap: 0.5rem;
}
.cookie-banner__row {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.82rem;
}
.cookie-banner__row--toggle { cursor: pointer; }
.cookie-banner__check { color: var(--primary); font-weight: 700; }
.cookie-banner__actions {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}
.cookie-banner__btn {
  flex: 1;
  min-width: 100px;
  padding: 0.55rem 0.75rem;
  border-radius: 999px;
  font-weight: 600;
  font-size: 0.82rem;
  cursor: pointer;
  border: 1px solid var(--border);
  background: var(--surface-2);
  color: var(--text);
  transition: transform .15s ease, filter .15s ease;
}
.cookie-banner__btn:hover { transform: translateY(-1px); }
.cookie-banner__btn--primary {
  background: var(--brand-gradient);
  color: #fff;
  border: none;
}
.cookie-banner__btn--ghost {
  background: transparent;
  border-color: var(--primary);
  color: var(--primary);
}
.cookie-banner__btn--reject {
  background: transparent;
  border-color: #e05260;
  color: #e05260;
}
.cookie-banner__links {
  margin-top: 0.75rem;
  text-align: center;
  font-size: 0.78rem;
}
</style>
