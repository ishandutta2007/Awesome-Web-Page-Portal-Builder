# Awesome-Web-Page-Portal-Builder

# Top Web Page & Portal Builder Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Visual Site Building, No-Code Portals & Drag-and-Drop Page Editors*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Web Page & Portal Builders**. These tools let users design, build, and publish websites, landing pages, and client portals through visual interfaces—drag-and-drop editors, AI-assisted generation, and component-based systems—without writing code from scratch.

**Examples** include Oracle Page Builder, Webflow, Wix Studio, Squarespace, Framer, Bubble, WordPress.com, Softr, Carrd, Unbounce, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This section is notably stronger than in some other categories, with several actively maintained projects that offer genuine visual editing, self-hosting, and no vendor lock-in. The open-source options range from full website builders with admin panels (Astropress, WordJS) to visual React component editors (Plasmic) and AI-assisted site generators (OpenPage, Puter). The main trade-off is that self-hosted builders typically require more technical setup than SaaS alternatives, and they rarely match the polish or ecosystem depth of Webflow or Framer.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Page Builder](https://www.oracle.com/)**  
  Enterprise page builder within Oracle's CX and content management ecosystem; targets marketing teams building landing pages and portals integrated with Oracle's broader customer experience stack. Pricing is quote-based and tied to Oracle platform licensing.

- **[Webflow](https://webflow.com/)**  
  The benchmark for visual web development, generating clean HTML/CSS/JS from a design canvas. Steeper learning curve than Wix or Squarespace, but far more powerful for professional sites. Pricing scales from free (staging only) to CMS and Business plans for production sites.

- **[Wix Studio](https://www.wix.com/studio)**  
  Wix's answer to Webflow and Framer, aimed at agencies and professional designers. Combines a visual canvas with responsive breakpoints, CSS grid, and reusable components, while retaining Wix's hosting and business features.

- **[Squarespace](https://www.squarespace.com/)**  
  Polished, template-driven website builder with strong typography and design defaults; less flexible than Webflow but faster for content-focused sites, portfolios, and small business pages. Pricing is subscription-based with commerce tiers.

- **[Framer](https://www.framer.com/)**  
  Design-first site builder that started as a prototyping tool; excels at animated, interactive marketing sites. Strong Figma-like canvas, AI-assisted generation, and built-in CMS. Pricing includes a free staging plan and paid production tiers.

- **[Bubble](https://bubble.io/)**  
  Full no-code application builder rather than a pure page builder; handles databases, user auth, workflows, and API connections. Suited for web apps and portals, not just marketing pages. Free plan available with paid tiers based on workload units.

- **[WordPress.com](https://wordpress.com/)**  
  Hosted version of WordPress with a visual editor and plugin ecosystem; the free tier is limited, and advanced builders often require paid plans or third-party plugins. The self-hosted WordPress.org equivalent is the foundation for many open-source page builders listed below.

- **[Softr](https://www.softr.io/)**  
  No-code portal and web app builder on top of Airtable and Google Sheets; strong for client portals, internal tools, and membership sites. Free plan available with paid tiers for custom domains and advanced features.

- **[Carrd](https://carrd.co/)**  
  Minimalist, single-page site builder focused on simplicity and speed; ideal for personal profiles, link-in-bio pages, and simple landing pages. Very affordable one-page pricing model.

- **[Unbounce](https://unbounce.com/)**  
  Landing page builder with AI copywriting, A/B testing, and conversion optimization features; aimed at marketers running paid campaigns rather than full website builds. Pricing is tiered by traffic and features.

## Open-Source GitHub Projects

- **[Astropress](https://github.com/astropress/astropress)**  
  Privacy-first, full-spectrum website builder with a built-in admin dashboard, pages, blog, media library, SEO tools, comments, redirects, user roles, and multilingual support. Supports both static sites (GitHub Pages, Netlify) and dynamic sites (Cloudflare, your own server), with WordPress/Wix import. Ships an MCP server and `llms.txt` for AI-assisted development. WCAG 2.2 AA compliant admin UI .

- **[OpenPage](https://github.com/buildingopen/openpage)**  
  Open-source AI website builder with a JSON-first architecture: every site is a single JSON document containing blocks and theme. Features visual drag-and-drop editor, AI generation via Gemini, 19 block types with 42 layout variants, 10 theme presets, and one-click export to standalone HTML. Built with React 19 and Tailwind CSS, MIT licensed .

- **[Plasmic](https://github.com/plasmicapp/plasmic)**  
  Visual builder for React codebases; drag and drop your own components, integrate with existing apps, and publish to any hosting provider. Supports content management (let marketing build pages with your design system), internal tools, and client portals. MIT licensed outside the `platform/` directory .

- **[WordJS](https://github.com/jaimemartinez/wordjs)**  
  "WordPress rebuilt for today" — drag-and-drop visual editor (Verso) built into core, 64 themes, 31 plugins, SEO-ready SSR, and SQLite by default (single process, no PHP/MySQL). Notable for OS-enforced plugin sandboxing: each plugin runs in an isolated process with default-deny permissions, a significant security improvement over traditional WordPress .

- **[Nitropage](https://www.npmjs.com/package/nitropage)**  
  Completely free, open-source, self-hostable alternative to Squarespace and Wix. Visual drag-and-drop editor with reusable presets, publishing workflow with revisions, multiple websites on one instance, image optimization, and automatic sitemap/Atom feeds. Custom building blocks via SolidJS .

- **[Webstudio](https://github.com/webstudio-is/webstudio)**  
  Open-source website builder positioned as a Webflow alternative; advanced visual builder that connects to any headless CMS, supports all CSS properties, and can be hosted anywhere. Actively developed with ~9k GitHub stars .

- **[Chai Builder](https://www.npmjs.com/package/@chaibuilder/sdk)**  
  Full open-source React website builder with drag-and-drop functionality, Tailwind CSS support, and Next.js 16 integration. Two modes: a core React component for embedding into any app, and a complete Next.js website builder with page types, collections, media manager, SEO/JSON-LD, and CMS integration. Extensible with custom blocks and panels .

- **[HAX](https://github.com/haxtheweb/webcomponents)**  
  Open web page builder built from plain text and web components; every block is a self-describing web component. Runs as a single site, multisite, or static files. Apache 2.0 licensed, WCAG accessibility built-in by default, interface in 100+ languages, and content imports from Word/PDF/other CMSs. Platform-agnostic (PHP, Node, or static) .

- **[source-coppy (bsystem's)](https://github.com/brunnojob/source-coppy)**  
  Open-source visual website editor with 376 templates across 47 use cases, editable multi-page projects, portable exports, and a self-hosted business API. The editor runs entirely on GitHub Pages with no backend required; projects are stored in IndexedDB locally. MIT licensed .

- **[Pivlu](https://packagist.org/packages/pivlu/pivlu)**  
  Open-source CMS and website builder written in PHP with Laravel, positioned as a WordPress alternative. Installable via Composer with an interactive artisan setup command .

- **[Puter AI Builder](https://itsfoss.com/puter-builder/)**  
  Open-source AI website/app builder from Puter; prompt-to-preview workflow with split-window editing, built-in version control, GitHub linking, and element-level editing. Apache 2.0 licensed. Self-hosting is possible but requires LLM setup (Ollama or cloud API key); free tier on puter.com includes 1000 monthly AI credits and 200 MB storage .

### Additional Strong Open-Source Options

- **Instatic** — Self-hosted visual CMS outputting clean static pages; positioned as an open-source alternative to Webflow, Framer, and WordPress. Built on Bun with users, roles, plugins, and content management .
- **Sidcraft Page Builder** — Free GPL-licensed visual page builder for WordPress with drag-and-drop canvas, CSS Grid, responsive controls, 50+ units, and clean HTML/CSS output. Paid Pro add-on available .

**Frameworks for building custom systems**: For a full self-hosted website with admin panel, **Astropress** or **WordJS** provide the most complete out-of-the-box experience (admin, content management, themes, and deployment flexibility). For embedding visual editing into an existing React app, **Plasmic** or **Chai Builder** are the strongest choices. For AI-assisted site generation with JSON-based output, **OpenPage** offers a clean, hackable foundation. For privacy-focused static output with a visual editor, **Nitropage** or **HAX** are good fits. **WordJS** stands out for its plugin sandboxing architecture if security is a primary concern.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Open-source website builders vary significantly in maturity: **Astropress**, **WordJS**, and **Plasmic** are actively developed with production-oriented features, while some smaller projects may be earlier-stage or have smaller maintainer teams.
- Self-hosted builders require you to manage hosting, updates, security patches, and backups; the "free" software still incurs infrastructure and operational costs.
- AI-assisted builders (OpenPage, Puter) depend on external LLM APIs unless self-hosted with local models; API costs and data privacy implications should be evaluated before production use .
- SaaS platforms listed have their own pricing, feature tiers, and terms of service—verify current offerings before committing to a plan.

---

**Made for developers, designers, agencies, and organizations evaluating visual site-building options with an emphasis on self-hosting and vendor neutrality.**  
Let's make web page and portal building more open, hackable, and user-controlled.
