<template>
  <div class="blog">
    <div class="reading-progress" :style="{ transform: `scaleX(${progress})` }"></div>
    <router-link to="/" class="blog__back">← All posts</router-link>
    <article class="blog__content">
      <router-view></router-view>
    </article>
    <script
      type="application/javascript"
      defer
      src="https://giscus.app/client.js"
      data-repo="austincunningham/myblog"
      data-repo-id="MDEwOlJlcG9zaXRvcnkxODA0NDcxMTA="
      data-category="General"
      data-category-id="DIC_kwDOCsFnhs4CPxav"
      data-mapping="pathname"
      data-reactions-enabled="1"
      data-emit-metadata="0"
      data-input-position="bottom"
      data-theme="dark_dimmed"
      data-lang="en"
      data-loading="lazy"
      crossorigin="anonymous"
      async
    ></script>
    <router-link to="/" class="blog__back blog__back--bottom">← All posts</router-link>
  </div>
</template>
<script>
import BLOGENTRIES from "../static/bloglist.json";

export default {
  name: "Blog",
  data() {
    return {
      progress: 0,
    };
  },
  mounted() {
    window.addEventListener("scroll", this.updateProgress, { passive: true });
    window.addEventListener("resize", this.updateProgress, { passive: true });
    this.updateProgress();
  },
  beforeDestroy() {
    window.removeEventListener("scroll", this.updateProgress);
    window.removeEventListener("resize", this.updateProgress);
  },
  methods: {
    updateProgress() {
      const el = document.documentElement;
      const scrollable = el.scrollHeight - el.clientHeight;
      this.progress = scrollable > 0
        ? Math.min(1, Math.max(0, el.scrollTop / scrollable))
        : 0;
    },
  },
  metaInfo() {
    const currentRoute = this.$route.name;
    const currentPath = this.$route.path;
    
    // Extract year and post ID from path like "/2025/ollama-python"
    const pathParts = currentPath.split('/').filter(part => part);
    const currentYear = pathParts[0];
    const postId = pathParts[1] || currentRoute;
    
    // Find the blog post in our data
    let blogPost = null;
    if (currentYear && BLOGENTRIES[currentYear]) {
      blogPost = BLOGENTRIES[currentYear].find(post => post.id === postId);
    }

    if (blogPost) {
      return {
        title: `${blogPost.title} | Austin Cunningham's Blog`,
        meta: [
          { name: 'description', content: blogPost.description },
          { name: 'keywords', content: `${blogPost.title.toLowerCase()}, kubernetes, openshift, devops, tutorial` },
          { property: 'og:title', content: blogPost.title },
          { property: 'og:description', content: blogPost.description },
          { property: 'og:image', content: `https://austincunningham.ddns.net/images/${blogPost.id}.png` },
          { property: 'og:url', content: `https://austincunningham.ddns.net/${currentYear}/${blogPost.id}` },
          { property: 'og:type', content: 'article' },
          { property: 'article:published_time', content: blogPost.date },
          { property: 'article:author', content: 'Austin Cunningham' },
          { name: 'twitter:card', content: 'summary_large_image' },
          { name: 'twitter:creator', content: '@auscunningham' },
          { name: 'twitter:title', content: blogPost.title },
          { name: 'twitter:description', content: blogPost.description },
          { name: 'twitter:image', content: `https://austincunningham.ddns.net/images/${blogPost.id}.png` }
        ],
        script: [
          {
            type: 'application/ld+json',
            json: {
              "@context": "https://schema.org",
              "@type": "BlogPosting",
              "headline": blogPost.title,
              "description": blogPost.description,
              "image": `https://austincunningham.ddns.net/images/${blogPost.id}.png`,
              "author": {
                "@type": "Person",
                "name": "Austin Cunningham",
                "url": "https://austincunningham.ddns.net",
                "sameAs": [
                  "https://github.com/austincunningham",
                  "https://twitter.com/auscunningham",
                  "https://www.linkedin.com/in/austin-cunningham-90365729/"
                ]
              },
              "publisher": {
                "@type": "Person",
                "name": "Austin Cunningham",
                "url": "https://austincunningham.ddns.net"
              },
              "datePublished": blogPost.date,
              "dateModified": blogPost.date,
              "mainEntityOfPage": {
                "@type": "WebPage",
                "@id": `https://austincunningham.ddns.net/${currentYear}/${blogPost.id}`
              },
              "keywords": `${blogPost.title.toLowerCase()}, kubernetes, openshift, devops, tutorial`
            }
          }
        ]
      };
    }
    
    return {
      title: 'Austin Cunningham\'s Blog - Tech Tutorials and Guides',
      meta: [
        { name: 'description', content: 'Technical blog covering Kubernetes, OpenShift, DevOps, and software development tutorials.' }
      ]
    };
  }
};
</script>



<style lang="scss" scoped>
.reading-progress {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 3px;
  z-index: 1000;
  background: var(--brand-gradient);
  transform: scaleX(0);
  transform-origin: left center;
  transition: transform 0.08s linear;
  will-change: transform;
}

.blog {
  max-width: 760px;
  margin: 2.5rem auto 0;
  padding: 0 1.25rem;

  &__back {
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    padding: 0.5rem 1rem;
    border-radius: 999px;
    font-weight: 600;
    font-size: 0.9rem;
    color: var(--primary);
    background: var(--surface-2);
    border: 1px solid var(--border);
    transition: transform 0.2s ease, border-color 0.2s ease, background 0.2s ease;

    &:hover {
      transform: translateX(-3px);
      border-color: var(--primary);
    }

    &--bottom {
      margin-top: 2.5rem;
    }
  }

  &__content {
    display: block;
    margin-top: 1.5rem;
  }

  /deep/ {
    h1 {
      font-family: var(--font-display);
      font-size: clamp(2rem, 5vw, 2.8rem);
      line-height: 1.15;
      margin: 0.5rem 0 0.4rem;
      color: var(--text);
    }
    h2 {
      font-family: var(--font-display);
      font-size: 1.7rem;
      margin: 2.5rem 0 0.75rem;
      padding-top: 0.5rem;
      color: var(--text);
    }
    h3 {
      font-family: var(--font-display);
      font-size: 1.3rem;
      margin: 2rem 0 0.5rem;
      color: var(--text);
    }
    h4 {
      margin: 0 0 2.5rem;
      font-weight: 600;
      color: var(--text-muted);
    }
    p,
    li {
      font-size: 1.05rem;
      line-height: 1.75;
      color: var(--text);
    }
    a {
      color: var(--primary);
      text-decoration: underline;
      text-underline-offset: 2px;
    }
    strong {
      color: var(--text);
    }

    blockquote {
      margin: 1.5rem 0;
      padding: 0.75rem 1.25rem;
      border-left: 4px solid var(--primary);
      background: var(--surface-2);
      border-radius: 0 var(--radius-sm) var(--radius-sm) 0;
      color: var(--text-muted);

      p {
        margin: 0;
      }
    }

    /* inline code */
    :not(pre) > code {
      font-family: 'SFMono-Regular', Consolas, 'Liberation Mono', monospace;
      font-size: 0.9em;
      background: var(--surface-2);
      border: 1px solid var(--border);
      color: var(--primary-strong);
      padding: 0.15em 0.4em;
      border-radius: 6px;
    }

    pre {
      overflow-x: auto;
      background-color: var(--code-bg);
      color: var(--code-text);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 1.1rem 1.25rem;
      font-size: 0.92rem;
      line-height: 1.55;
      margin: 1.5rem 0;

      code {
        background: none;
        border: none;
        padding: 0;
        color: inherit;
      }
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin: 1.5rem 0;
      font-size: 0.95rem;

      th,
      td {
        border: 1px solid var(--border);
        padding: 0.6rem 0.9rem;
        text-align: left;
      }
      th {
        background: var(--surface-2);
        font-weight: 600;
      }
    }

    hr {
      border: none;
      border-top: 1px solid var(--border);
      margin: 2.5rem 0;
    }

    img[src$="centerme"] {
      display: block;
      margin: 1.5rem auto;
    }
    img {
      max-width: 100%;
      height: auto;
      border-radius: var(--radius-sm);
    }
  }
}
</style>