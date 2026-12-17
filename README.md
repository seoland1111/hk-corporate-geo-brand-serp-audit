# Hong Kong Corporate GEO & Brand SERP White-Hat Audit Checklist (2026)

[![White-Hat Compliance](https://img.shields.io/badge/Compliance-100%25%20White--Hat%20%7C%20HK%20PDPO-0F172A?style=flat-square)](https://oesalgo.com/)
[![AI Search Engines](https://img.shields.io/badge/GEO-ChatGPT%20%7C%20Perplexity%20%7C%20Gemini%20%7C%20Claude-D4AF37?style=flat-square)](https://oesalgo.com/ai-bot-access-checker-hk.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](#license)

> Open-source technical audit checklist maintained by **[OESALGO (OES DIGITAL)](https://oesalgo.com/)** — Hong Kong Corporate Online Reputation Management (ORM), Brand SERP Defense & Generative Engine Optimization (GEO) Engineering.  
> Official LinkedIn: **[linkedin.com/company/oesalgo](https://www.linkedin.com/company/oesalgo/)**

---

## Purpose

This repository provides a reproducible, **100% white-hat** 100-point technical audit checklist for Hong Kong corporates, HKEX-listed companies, SFC-licensed institutions, and engineering teams verifying visibility and brand reputation integrity across **Google Search, Google AI Overviews, Bing / ChatGPT Search, Brave / Claude Search, Perplexity, and Gemini**.

---

## 1. Multi-Engine Crawl & 13-Bot AI Indexing Readiness (20 pts)

- [ ] Canonical HTTPS host enforced cleanly with zero redirect loops and zero orphan sitemap URLs (all `sitemap.xml` URLs return HTTP 200)
- [ ] `robots.txt` explicitly configures Search vs. Training AI crawlers without accidentally blocking AI search indexing:
  - **Search / Answer Grounding Bots (Allow)**: `Googlebot`, `Bingbot`, `Bravebot`, `OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `Perplexity-User`, `Claude-SearchBot`, `Claude-User`, `Applebot`
  - **Training Bots (Policy Choice)**: `GPTBot`, `ClaudeBot`, `Google-Extended`, `CCBot`, `Meta-ExternalAgent`
- [ ] Static 32-character hex **IndexNow** key deployed at `/<key>.txt` and verified via `POST https://api.indexnow.org/indexnow` (`HTTP 200/202`)
- [ ] XML `sitemap.xml` submitted in Google Search Console & Bing Webmaster Tools
- [ ] Render-blocking runtime CSS compilers (e.g., `cdn.tailwindcss.com`) replaced with compiled static CSS and full SSR HTML parity (`>= 500` server-rendered words)

### Reference 13-Bot `robots.txt` Template (White-Hat Search Grounding)

```txt
User-agent: *
Allow: /

# AI Search & Live Answer Grounding Crawlers
User-agent: OAI-SearchBot
Allow: /
User-agent: ChatGPT-User
Allow: /
User-agent: PerplexityBot
Allow: /
User-agent: Perplexity-User
Allow: /
User-agent: Claude-SearchBot
Allow: /
User-agent: Claude-User
Allow: /
User-agent: Google-Extended
Allow: /
User-agent: GPTBot
Allow: /
User-agent: ClaudeBot
Allow: /
User-agent: Applebot-Extended
Allow: /
User-agent: Meta-ExternalAgent
Allow: /
User-agent: Bytespider
Allow: /
User-agent: CCBot
Allow: /

Sitemap: https://your-corporate-domain.hk/sitemap.xml
```

> Generate a customized `robots.txt` and probe your live domain in 10 seconds with our free browser tool:  
> 👉 **[Free 13-Bot AI Crawler Checker & `robots.txt` Generator (HK)](https://oesalgo.com/ai-bot-access-checker-hk.html)**

---

## 2. Entity Home & Structured Data Architecture (20 pts)

- [ ] Root `/llms.txt` deployed (`HTTP 200`) summarizing brand scope, legal/compliance positioning, canonical URLs, and official contacts
- [ ] Unified JSON-LD `@graph` anchored on `Organization` / `ProfessionalService` `@id` with verified `sameAs` links (LinkedIn, GBP, GitHub, press rooms)
- [ ] `alternateName` covers bilingual Hong Kong brand variants (English, Traditional Chinese, stock code if HKEX-listed)
- [ ] Every HTML page has exactly one static `<h1>` (`H1 == 1`) and unique `<title>` + `<meta name="description">`
- [ ] Zero cross-language CJK leakage on dedicated English landing pages
- [ ] Validated `FAQPage`, `Article` / `Service`, and `BreadcrumbList` schemas with zero JSON syntax errors

---

## 3. Brand SERP & Lawful Reputation Governance (30 pts)

- [ ] Branded Page 1 audit completed in incognito mode across English & Traditional Chinese queries
- [ ] Executive / founder name audit completed across Google Page 1–2 and AI answer engines
- [ ] Negative URL triage separates lawful removal grounds (**Hong Kong PDPO Cap. 486 / anti-doxxing PII**, Google Outdated Content, verified court defamation orders, GBP spam policy appeals) from lawful journalism requiring white-hat Brand SERP asset engineering
- [ ] Zero grey-hat shortcuts: no fake Google reviews, no fraudulent DMCA claims, no PBN link farms
- [ ] Google Business Profile verified with consistent NAP, Business Registration documentation, and compliant customer review workflow

---

## 4. AI RAG Citation & Off-Site Co-Citation Hygiene (30 pts)

- [ ] Fixed 25–30 prompt benchmark set maintained for quarterly Brand Mention & Domain Citation tracking across ChatGPT, Perplexity, Gemini, and Claude
- [ ] High-intent commercial pages lead with crisp **Answer-First** executive summaries and semantic HTML comparison tables
- [ ] Off-site entity profiles (LinkedIn, GitHub, industry directories, official press rooms) share 100% identical brand name, domain, email, and positioning
- [ ] AI referral attribution monitored (`chatgpt.com`, `perplexity.ai`, `gemini.google.com`, `claude.ai`, `search.brave.com`)

---

## Free Interactive Tools & Boardroom Playbooks (OESALGO)

- **Live Browser Tool — 13-Bot AI Access Checker & `robots.txt` Generator**: https://oesalgo.com/ai-bot-access-checker-hk.html
- **Live Browser Tool — Brand SERP & AI Search Reputation Scorecard (EN)**: https://oesalgo.com/brand-serp-ai-scorecard-en.html
- **Live Browser Tool — Brand SERP & AI Search Reputation Scorecard (ZH-HK)**: https://oesalgo.com/brand-serp-ai-scorecard.html
- **2026 Hong Kong GEO & AI SEO Pricing Guide + Budget Calculator**: https://oesalgo.com/hk-geo-ai-seo-pricing-guide-2026.html
- **2026 HK Corporate & HKEX AI Search Risk Benchmark Report**: https://oesalgo.com/hk-corporate-ai-search-risk-benchmark-2026.html
- **Hong Kong Corporate ORM & AI GEO Overview (EN)**: https://oesalgo.com/hong-kong-orm-geo-agency-en.html
- **Can You Remove a News Article from Google Search in Hong Kong? (EN)**: https://oesalgo.com/remove-news-article-from-google-hong-kong.html
- **Hong Kong Corporate Bank Account KYC & Online Reputation Guide (EN)**: https://oesalgo.com/hk-bank-kyc-online-reputation-guide.html

---

## License

MIT License — free for corporate security, IR, legal, SEO, and engineering teams to adapt.
