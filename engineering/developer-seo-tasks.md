# Developer SEO Tasks — Softdrive.co (Svelte + TailwindCSS)

These are technical SEO tasks that need to be implemented in the codebase. Each section includes exact code to add and where to add it.

---

## 1. Add llms.txt

**What:** A plain-text Markdown file at the site root that helps AI models (ChatGPT, Perplexity, Claude, Gemini) understand the site structure. Think of it as "robots.txt for AI." ~844,000 websites have adopted this so far.

**Where:** Create a static file at `static/llms.txt` (SvelteKit serves files in `/static` at the root URL).

**File contents — copy exactly:**

```markdown
# Softdrive

> GPU-powered virtual desktop infrastructure (VDI) and Desktop-as-a-Service (DaaS) platform. Stream the fastest cloud desktops to any device with sub-15ms latency, 5X faster than traditional RDP.

## Company
- [About Softdrive](https://softdrive.co/about)
- [Contact](https://softdrive.co/contact)
- [Pricing](https://softdrive.co/pricing)

## Products
- [Softstream — Remote Desktop Software](https://softdrive.co/remote-desktop-software): Ultra-low 8ms latency streaming client with 60+ FPS, 4K, multi-monitor (up to 8 screens), TLS/SRTP encryption. Windows, macOS, iOS.
- [Softvirt — Cloud Virtualization](https://softdrive.co/cloud-virtualization): GPU-enabled VMs (NVIDIA A10/A40/A100) on Oracle Cloud Infrastructure. 3 Gbps speeds. SOC2 certified.
- [Softnet — Management Console](https://softdrive.co/vdi): Browser-based VM provisioning, golden template deployment, site-to-site VPN, Active Directory integration.

## Features
- [All Features](https://softdrive.co/features)

## Industries
- [Architecture](https://softdrive.co/vdi-for-architecture)
- [Engineering](https://softdrive.co/vdi-for-engineering)
- [Construction](https://softdrive.co/vdi-for-construction)
- [Finance](https://softdrive.co/vdi-for-finance)
- [Manufacturing](https://softdrive.co/vdi-for-manufacturing)

## Case Studies
- [Arcadis — Chose Oracle + Softdrive over Microsoft Azure](https://softdrive.co/case-studies/why-the-arcadis-visualization-team-chose-oracle-softdrive-over-microsoft-azure)
- [Hirani Group — Global Expansion](https://softdrive.co/case-studies/how-softdrive-powered-hirani-groups-global-expansion)
- [Bowen Engineering — Chose Softdrive over VMware](https://softdrive.co/case-studies/why-bowen-engineering-chose-softdrive-over-vmware)
- [Plus Group — Chose Softdrive over Traditional VDI](https://softdrive.co/case-studies/why-plus-group-chose-softdrive-over-traditional-vdi)
- [M+H Architects](https://softdrive.co/case-studies/how-m-h-architects-discovered-support-and-performance-with-softdrive)

## White Papers
- [Softdrive vs Citrix](https://softdrive.co/white-papers/softdrive-vs-citrix)
- [Softdrive vs VMware](https://softdrive.co/white-papers/softdrive-vs-vmware)
- [Softstream Benchmark](https://softdrive.co/white-papers/softstream-comparison-benchmark)
- [SD1 vs Azure NVadsA10 v5](https://softdrive.co/white-papers/white-paper-softdrive-sd1-vs-azure-nvadsa10-v5)
- [Sustainable IT & Cloud VDI](https://softdrive.co/white-papers/sustainable-it-how-companies-are-reducing-their-carbon-footprint-with-cloud-vdi)

## Resources
- [Blog](https://softdrive.co/blog)
- [FAQs](https://softdrive.co/faqs)
- [Error Guide](https://softdrive.co/error-guide)
- [Support](https://softdrive.co/support)
- [Download Softstream](https://softdrive.co/download)

## Actions
- [Book a Demo](https://softdrive.co/book-demo)
- [Contact Sales](https://softdrive.co/contact)
```

**Verify:** After deploy, visit `https://softdrive.co/llms.txt` — it should render as plain text.

**Also update robots.txt** — add a reference. Change `static/robots.txt` to:

```
User-agent: *

Sitemap: https://softdrive.co/sitemap.xml
Llms-txt: https://softdrive.co/llms.txt
```

---

## 2. Configure 301 Redirects (Webflow → Svelte)

**What:** If any URLs changed between the old Webflow site and the new Svelte site, we need permanent (301) redirects so Google transfers SEO equity and visitors don't hit 404s.

**Where:** In your SvelteKit project, create or edit `src/hooks.server.js` (or `src/hooks.server.ts`).

**Code:**

```javascript
// src/hooks.server.js

const redirects = {
  // Add any old Webflow URLs that changed → new Svelte URLs
  // Format: '/old-path': '/new-path'

  // EXAMPLES (update these with actual URL changes):
  // '/old-blog-post-slug': '/blog/new-blog-post-slug',
  // '/resources': '/blog',
  // '/product': '/features',
  // '/get-started': '/book-demo',
};

/** @type {import('@sveltejs/kit').Handle} */
export async function handle({ event, resolve }) {
  const path = event.url.pathname;

  // Check for 301 redirect
  if (redirects[path]) {
    return new Response(null, {
      status: 301,
      headers: { 'Location': redirects[path] }
    });
  }

  // Also handle trailing slash variants
  const withoutTrailing = path.endsWith('/') && path !== '/' ? path.slice(0, -1) : null;
  if (withoutTrailing && redirects[withoutTrailing]) {
    return new Response(null, {
      status: 301,
      headers: { 'Location': redirects[withoutTrailing] }
    });
  }

  return resolve(event);
}
```

**Action required from developer:**

1. Compare the full list of old Webflow URLs against the new Svelte URLs
2. For any URL that changed, add an entry to the `redirects` object
3. The current sitemap has these URLs — confirm ALL of these exist on the new site with identical paths:

```
/                                    (homepage)
/about
/contact
/pricing
/features
/faqs
/download
/book-demo
/support
/brand
/thank-you
/vdi
/cloud-virtualization
/remote-desktop-software
/vdi-for-finance
/vdi-for-architecture
/vdi-for-engineering
/vdi-for-construction
/vdi-for-manufacturing
/case-studies
/blog
/error-guide
/release-notes
/blog/3-reasons-to-consider-daas
/blog/3-ways-daas-improves-your-organizations-security-posture
/blog/edge-computing-vs-cloud-computing
/blog/how-cloud-desktop-as-a-service-daas-improves-productivity-and-reduces-overall-euc-costs
/blog/softdrive-for-ios-macos-is-here
/blog/softdrive-unveils-the-portal-a-symbol-of-high-performance-freedom-and-a-better-world
/blog/the-history-of-virtual-desktop-infrastructure
/blog/what-is-cloud-virtual-desktop-infrastructure
/case-studies/how-m-h-architects-discovered-support-and-performance-with-softdrive
/case-studies/how-softdrive-powered-hirani-groups-global-expansion
/case-studies/why-bowen-engineering-chose-softdrive-over-vmware
/case-studies/why-plus-group-chose-softdrive-over-traditional-vdi
/case-studies/why-the-arcadis-visualization-team-chose-oracle-softdrive-over-microsoft-azure
/white-papers/softdrive-vs-citrix
/white-papers/softdrive-vs-vmware
/white-papers/softstream-comparison-benchmark
/white-papers/sustainable-it-how-companies-are-reducing-their-carbon-footprint-with-cloud-vdi
/white-papers/white-paper-softdrive-sd1-vs-azure-nvadsa10-v5
/release-notes/softdrive-update-for-june-3-2025
```

If ANY of these paths are different on the new site, add the old path → new path to the redirects object.

**Test:** After deploy, visit any old URL and confirm your browser gets a 301 redirect (check in Network tab of DevTools — should show `301 Moved Permanently`, not `200` or `404`).

---

## 3. Schema Markup — Organization + SoftwareApplication

**What:** Structured data (JSON-LD) that tells search engines and AI what this site/product is. Enables rich snippets, Knowledge Panels, and AI citations.

**Where:** Add JSON-LD `<script>` blocks in the `<head>` of each page. In SvelteKit, you can do this via `<svelte:head>` in each page's `+page.svelte`, or centrally in `+layout.svelte` for the Organization schema.

### 3a. Organization Schema — Homepage only

**File:** `src/routes/+layout.svelte` (or `src/routes/+page.svelte` if you only want it on homepage)

Add inside `<svelte:head>`:

```html
<svelte:head>
  {@html `<script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Organization",
    "name": "Softdrive",
    "url": "https://softdrive.co",
    "logo": "https://softdrive.co/logo.png",
    "description": "GPU-powered virtual desktop infrastructure (VDI) and Desktop-as-a-Service (DaaS) platform. Stream cloud desktops to any device with sub-15ms latency.",
    "foundingDate": "2020",
    "numberOfEmployees": {
      "@type": "QuantitativeValue",
      "minValue": 10,
      "maxValue": 50
    },
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "30 Grand Trunk Crescent",
      "addressLocality": "Toronto",
      "addressRegion": "ON",
      "postalCode": "M5J 3A4",
      "addressCountry": "CA"
    },
    "contactPoint": {
      "@type": "ContactPoint",
      "contactType": "sales",
      "email": "info@softdrive.co"
    },
    "sameAs": [
      "https://www.linkedin.com/company/softdrive",
      "https://www.g2.com/products/softdrive-cloud-pc",
      "https://www.capterra.com/p/253929/Softdrive-Remote-Desktop/"
    ]
  }
  </script>`}
</svelte:head>
```

> **Note:** Replace `logo.png` with the actual logo filename/path. Update `numberOfEmployees` if different. Update `sameAs` with all actual social/review profile URLs.

### 3b. SoftwareApplication Schema — Product pages

Each product page gets its own schema. Here are all three:

**File: `src/routes/remote-desktop-software/+page.svelte`** (Softstream)

```html
<svelte:head>
  {@html `<script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "SoftwareApplication",
    "name": "Softstream",
    "applicationCategory": "BusinessApplication",
    "applicationSubCategory": "Remote Desktop Software",
    "operatingSystem": "Windows 10, Windows 11, macOS, iOS",
    "description": "Ultra-low 8ms latency remote desktop streaming software with 60+ FPS, 4K resolution, multi-monitor support (up to 8 screens), and TLS/SRTP encryption with AES 256-bit security.",
    "url": "https://softdrive.co/remote-desktop-software",
    "featureList": "60+ FPS streaming, 4K resolution, 8-screen multi-monitor, drag-and-drop file transfer, integrated video conferencing, H.264/H.265 encoding, TLS/SRTP encryption, SSO/MFA authentication",
    "screenshot": "https://softdrive.co/softstream-screenshot.png",
    "offers": {
      "@type": "Offer",
      "category": "Subscription",
      "priceCurrency": "USD"
    },
    "aggregateRating": {
      "@type": "AggregateRating",
      "ratingValue": "4.8",
      "ratingCount": "13",
      "bestRating": "5",
      "worstRating": "1"
    },
    "publisher": {
      "@type": "Organization",
      "name": "Softdrive",
      "url": "https://softdrive.co"
    }
  }
  </script>`}
</svelte:head>
```

**File: `src/routes/cloud-virtualization/+page.svelte`** (Softvirt)

```html
<svelte:head>
  {@html `<script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "SoftwareApplication",
    "name": "Softvirt",
    "applicationCategory": "BusinessApplication",
    "applicationSubCategory": "Cloud Virtualization Platform",
    "description": "Cloud virtualization platform with GPU-enabled virtual machines (NVIDIA A10, A40, A100) on Oracle Cloud Infrastructure. 3 Gbps speeds, Active Directory integration, SOC2 certified.",
    "url": "https://softdrive.co/cloud-virtualization",
    "featureList": "NVIDIA A10/A40/A100 GPUs, 3 Gbps download/upload, Active Directory integration, Oracle Cloud Infrastructure, biometric security, SOC2 compliance, roaming profiles",
    "offers": {
      "@type": "Offer",
      "category": "Subscription",
      "priceCurrency": "USD"
    },
    "aggregateRating": {
      "@type": "AggregateRating",
      "ratingValue": "4.8",
      "ratingCount": "13",
      "bestRating": "5",
      "worstRating": "1"
    },
    "publisher": {
      "@type": "Organization",
      "name": "Softdrive",
      "url": "https://softdrive.co"
    }
  }
  </script>`}
</svelte:head>
```

**File: `src/routes/vdi/+page.svelte`** (Softnet)

```html
<svelte:head>
  {@html `<script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "SoftwareApplication",
    "name": "Softnet",
    "applicationCategory": "BusinessApplication",
    "applicationSubCategory": "Virtual Desktop Management Console",
    "description": "Browser-based VDI management console for provisioning and administering virtual desktops globally. Golden template deployment, site-to-site VPN, Active Directory integration, Oracle Cloud hosted.",
    "url": "https://softdrive.co/vdi",
    "featureList": "Golden template deployment, browser-based setup, pooled VM management, site-to-site VPN, Oracle Fast Connect, Active Directory integration, power management, mandatory SSO/MFA",
    "offers": {
      "@type": "Offer",
      "category": "Subscription",
      "priceCurrency": "USD"
    },
    "aggregateRating": {
      "@type": "AggregateRating",
      "ratingValue": "4.8",
      "ratingCount": "13",
      "bestRating": "5",
      "worstRating": "1"
    },
    "publisher": {
      "@type": "Organization",
      "name": "Softdrive",
      "url": "https://softdrive.co"
    }
  }
  </script>`}
</svelte:head>
```

**File: `src/routes/features/+page.svelte`** — Add a combined WebApplication schema:

```html
<svelte:head>
  {@html `<script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "WebApplication",
    "name": "Softdrive",
    "applicationCategory": "BusinessApplication",
    "applicationSubCategory": "Virtual Desktop Infrastructure",
    "operatingSystem": "Windows 10, Windows 11, macOS, iOS, Linux (coming soon)",
    "description": "Complete VDI platform: Softstream (remote desktop client), Softvirt (cloud virtualization), and Softnet (management console). GPU-powered cloud desktops with sub-15ms latency, 5X faster than RDP.",
    "url": "https://softdrive.co/features",
    "featureList": "60+ FPS streaming, 4K resolution, 8-screen multi-monitor, NVIDIA A10/A40/A100 GPUs, 3 Gbps speeds, golden template deployment, Active Directory, Oracle Cloud, SOC2 certified, SSO/MFA, site-to-site VPN",
    "offers": {
      "@type": "Offer",
      "category": "Subscription",
      "priceCurrency": "USD"
    },
    "aggregateRating": {
      "@type": "AggregateRating",
      "ratingValue": "4.8",
      "ratingCount": "13",
      "bestRating": "5",
      "worstRating": "1"
    },
    "publisher": {
      "@type": "Organization",
      "name": "Softdrive",
      "url": "https://softdrive.co"
    }
  }
  </script>`}
</svelte:head>
```

> **Notes:**
> - Replace `screenshot` URLs with actual image paths
> - Update `ratingCount` as reviews grow (currently 13 on Capterra)
> - If pricing becomes public, add `"price": "XX.XX"` inside the Offer block

**Test:** After deploy, paste each URL into [https://search.google.com/test/rich-results](https://search.google.com/test/rich-results) — all should show as valid with zero errors.

---

## 4. FAQPage Schema — /faqs

**What:** Structured data that marks up the existing FAQ questions for search engines and AI. Even though Google deprecated FAQ rich snippets for most sites, pages with FAQPage schema are 3.2x more likely to appear in Google AI Overviews.

**Where:** `src/routes/faqs/+page.svelte`

Add inside `<svelte:head>`:

```html
<svelte:head>
  {@html `<script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "FAQPage",
    "mainEntity": [
      {
        "@type": "Question",
        "name": "What is Softdrive?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Softdrive is a GPU-powered virtual desktop infrastructure (VDI) platform that streams high-performance cloud desktops to any device. It consists of three products: Softstream (remote desktop client), Softvirt (cloud virtualization), and Softnet (management console)."
        }
      },
      {
        "@type": "Question",
        "name": "What devices can I use Softdrive on?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Softdrive is available on Windows 10/11, macOS (via App Store), and iOS (via App Store). Linux support is coming soon."
        }
      },
      {
        "@type": "Question",
        "name": "What type of hardware do I need to use Softdrive?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "REPLACE WITH ACTUAL ANSWER FROM THE FAQS PAGE"
        }
      },
      {
        "@type": "Question",
        "name": "What sort of Internet speeds do I need for Softdrive?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "REPLACE WITH ACTUAL ANSWER FROM THE FAQS PAGE"
        }
      },
      {
        "@type": "Question",
        "name": "What's the difference between a Cloud PC, DaaS, and VDI?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "REPLACE WITH ACTUAL ANSWER FROM THE FAQS PAGE"
        }
      },
      {
        "@type": "Question",
        "name": "How do I use Softdrive?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "REPLACE WITH ACTUAL ANSWER FROM THE FAQS PAGE"
        }
      },
      {
        "@type": "Question",
        "name": "How do I login?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "REPLACE WITH ACTUAL ANSWER FROM THE FAQS PAGE"
        }
      },
      {
        "@type": "Question",
        "name": "Is there a guide for using the software?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "REPLACE WITH ACTUAL ANSWER FROM THE FAQS PAGE"
        }
      },
      {
        "@type": "Question",
        "name": "I'm getting an indicator that the network conditions are suboptimal. What should I do?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "REPLACE WITH ACTUAL ANSWER FROM THE FAQS PAGE"
        }
      },
      {
        "@type": "Question",
        "name": "How do I provide feedback or report issues?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "REPLACE WITH ACTUAL ANSWER FROM THE FAQS PAGE"
        }
      },
      {
        "@type": "Question",
        "name": "Are Windows licenses included?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "REPLACE WITH ACTUAL ANSWER FROM THE FAQS PAGE"
        }
      },
      {
        "@type": "Question",
        "name": "How can I configure a standard Windows template for my team?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "REPLACE WITH ACTUAL ANSWER FROM THE FAQS PAGE"
        }
      },
      {
        "@type": "Question",
        "name": "How does login and authentication work with Softdrive?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "REPLACE WITH ACTUAL ANSWER FROM THE FAQS PAGE"
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to configure firewall / VPN settings?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "REPLACE WITH ACTUAL ANSWER FROM THE FAQS PAGE"
        }
      },
      {
        "@type": "Question",
        "name": "Can I use existing RMM tools to manage the Virtual desktops?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "REPLACE WITH ACTUAL ANSWER FROM THE FAQS PAGE"
        }
      },
      {
        "@type": "Question",
        "name": "How do I leverage our Active Directory, or how do I domain join?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "REPLACE WITH ACTUAL ANSWER FROM THE FAQS PAGE"
        }
      }
    ]
  }
  </script>`}
</svelte:head>
```

> **IMPORTANT:** Developer must replace every `"REPLACE WITH ACTUAL ANSWER FROM THE FAQS PAGE"` with the real answer text from the page. The answer should be plain text (no HTML). Keep answers concise — 1-3 sentences each. I filled in the first two as examples.

**Test:** Paste `https://softdrive.co/faqs` into [https://search.google.com/test/rich-results](https://search.google.com/test/rich-results) — should show "FAQPage" detected with 16 items and zero errors.

---

## 5. XML Sitemap Auto-Generation + robots.txt

**What:** The sitemap tells search engines which pages exist and when they were last updated. Currently it's a static file. It needs to auto-generate whenever pages are added/removed.

### 5a. Install the SvelteKit sitemap package

```bash
npm install svelte-sitemap --save-dev
```

Or use the manual approach (more control):

### 5b. Manual sitemap generation (recommended)

**Create file: `src/routes/sitemap.xml/+server.js`**

```javascript
// src/routes/sitemap.xml/+server.js

const SITE_URL = 'https://softdrive.co';

const staticPages = [
  '',
  '/about',
  '/contact',
  '/pricing',
  '/features',
  '/faqs',
  '/download',
  '/book-demo',
  '/support',
  '/brand',
  '/vdi',
  '/cloud-virtualization',
  '/remote-desktop-software',
  '/vdi-for-finance',
  '/vdi-for-architecture',
  '/vdi-for-engineering',
  '/vdi-for-construction',
  '/vdi-for-manufacturing',
  '/case-studies',
  '/blog',
  '/error-guide',
  '/release-notes',
];

// Add blog posts, case studies, white papers here
// If these come from a CMS later, fetch them dynamically
const dynamicPages = [
  '/blog/3-reasons-to-consider-daas',
  '/blog/3-ways-daas-improves-your-organizations-security-posture',
  '/blog/edge-computing-vs-cloud-computing',
  '/blog/how-cloud-desktop-as-a-service-daas-improves-productivity-and-reduces-overall-euc-costs',
  '/blog/softdrive-for-ios-macos-is-here',
  '/blog/softdrive-unveils-the-portal-a-symbol-of-high-performance-freedom-and-a-better-world',
  '/blog/the-history-of-virtual-desktop-infrastructure',
  '/blog/what-is-cloud-virtual-desktop-infrastructure',
  '/case-studies/how-m-h-architects-discovered-support-and-performance-with-softdrive',
  '/case-studies/how-softdrive-powered-hirani-groups-global-expansion',
  '/case-studies/why-bowen-engineering-chose-softdrive-over-vmware',
  '/case-studies/why-plus-group-chose-softdrive-over-traditional-vdi',
  '/case-studies/why-the-arcadis-visualization-team-chose-oracle-softdrive-over-microsoft-azure',
  '/white-papers/softdrive-vs-citrix',
  '/white-papers/softdrive-vs-vmware',
  '/white-papers/softstream-comparison-benchmark',
  '/white-papers/sustainable-it-how-companies-are-reducing-their-carbon-footprint-with-cloud-vdi',
  '/white-papers/white-paper-softdrive-sd1-vs-azure-nvadsa10-v5',
  '/release-notes/softdrive-update-for-june-3-2025',
];

// Priority mapping
function getPriority(path) {
  if (path === '') return '1.0';                           // homepage
  if (path === '/book-demo') return '0.9';                 // main conversion
  if (path === '/pricing' || path === '/features') return '0.9';
  if (path.startsWith('/vdi') || path === '/cloud-virtualization' || path === '/remote-desktop-software') return '0.8';
  if (path.startsWith('/case-studies/')) return '0.7';
  if (path.startsWith('/blog/')) return '0.6';
  if (path.startsWith('/white-papers/')) return '0.6';
  return '0.5';
}

function getChangefreq(path) {
  if (path === '' || path === '/blog') return 'weekly';
  if (path.startsWith('/blog/') || path.startsWith('/release-notes/')) return 'monthly';
  return 'monthly';
}

/** @type {import('@sveltejs/kit').RequestHandler} */
export async function GET() {
  const allPages = [...staticPages, ...dynamicPages];
  const today = new Date().toISOString().split('T')[0];

  const xml = `<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
${allPages.map(path => `  <url>
    <loc>${SITE_URL}${path}</loc>
    <lastmod>${today}</lastmod>
    <changefreq>${getChangefreq(path)}</changefreq>
    <priority>${getPriority(path)}</priority>
  </url>`).join('\n')}
</urlset>`;

  return new Response(xml, {
    headers: {
      'Content-Type': 'application/xml',
      'Cache-Control': 'max-age=3600'
    }
  });
}
```

### 5c. robots.txt

**File: `static/robots.txt`** — replace current contents with:

```
User-agent: *
Allow: /

Sitemap: https://softdrive.co/sitemap.xml
Llms-txt: https://softdrive.co/llms.txt
```

### 5d. Exclude pages that shouldn't be indexed

The `/thank-you` page and `/brand` page probably shouldn't be indexed. Add `noindex` meta tags to those pages:

**File: `src/routes/thank-you/+page.svelte`**
```html
<svelte:head>
  <meta name="robots" content="noindex, nofollow" />
</svelte:head>
```

**File: `src/routes/brand/+page.svelte`**
```html
<svelte:head>
  <meta name="robots" content="noindex, nofollow" />
</svelte:head>
```

Also remove `/thank-you` and `/brand` from the `staticPages` array in the sitemap generator above (I already excluded them).

### 5e. Submit to Google Search Console

This is NOT a developer task — the SEO team will:
1. Go to [Google Search Console](https://search.google.com/search-console)
2. Navigate to Sitemaps (left sidebar)
3. Enter `https://softdrive.co/sitemap.xml`
4. Click Submit

But the developer needs to confirm the sitemap URL returns valid XML first.

**Test:**
1. Visit `https://softdrive.co/sitemap.xml` — should render XML with all URLs
2. Visit `https://softdrive.co/robots.txt` — should show updated contents
3. Visit `https://softdrive.co/llms.txt` — should show markdown content
4. Paste sitemap URL into [https://www.xml-sitemaps.com/validate-xml-sitemap.html](https://www.xml-sitemaps.com/validate-xml-sitemap.html) — should validate with zero errors

---

## Checklist Summary

| # | Task | Files to Create/Edit | Test URL |
|---|---|---|---|
| 1 | llms.txt | `static/llms.txt` | softdrive.co/llms.txt |
| 2 | 301 Redirects | `src/hooks.server.js` | Visit old URLs → should redirect |
| 3a | Organization schema | `src/routes/+layout.svelte` or `+page.svelte` | Rich Results Test |
| 3b | SoftwareApplication schema (Softstream) | `src/routes/remote-desktop-software/+page.svelte` | Rich Results Test |
| 3b | SoftwareApplication schema (Softvirt) | `src/routes/cloud-virtualization/+page.svelte` | Rich Results Test |
| 3b | SoftwareApplication schema (Softnet) | `src/routes/vdi/+page.svelte` | Rich Results Test |
| 3b | WebApplication schema (Features) | `src/routes/features/+page.svelte` | Rich Results Test |
| 4 | FAQPage schema | `src/routes/faqs/+page.svelte` | Rich Results Test |
| 5a | Sitemap generator | `src/routes/sitemap.xml/+server.js` | softdrive.co/sitemap.xml |
| 5b | robots.txt update | `static/robots.txt` | softdrive.co/robots.txt |
| 5c | noindex on thank-you/brand | `src/routes/thank-you/+page.svelte`, `src/routes/brand/+page.svelte` | View source → meta robots |
