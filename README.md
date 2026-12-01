# tidalcharmstudios.github.io
# tcs-site-sandboxing

# Tidal Charm Studios // Production Site (`tidalcharmstudios-site`)
**Where the Psyche's Current Becomes Art**

Live Domain: [tidalcharmstudios.com](https://tidalcharmstudios.com/)

Static fine art photography portfolio and digital storefront for **Tidal Charm Studios**, built from the ground up with zero frameworks, zero trackers, and zero cloud bloat.

---

### 🏛️ Architecture & Stack
- **Core Languages:** Semantic HTML5 · Modern CSS3 (Grid / Flexbox) · Vanilla JavaScript
- **Typography:** Self-hosted WOFF2 font files (Cinzel, Playfair Display, Montserrat) — zero third-party font requests
- **Hosting & Edge:** GitHub Pages fronted by Cloudflare DNS & Web Application Firewall (WAF)
- **Editors & Tooling:** VSCodium · Notepad++ · PowerShell 7 · Git

---

### 🛡️ Stewardship & Asset Protection
This repository and its deployed assets enforce strict boundaries to safeguard original human-made photography and design:
- **Crawler & AI Governance:** Explicit `robots.txt` directives alongside page-level `noai`, `noimageai`, and `tdm-reservation="1"` metadata tags.
- **Metadata & Provenance:** Embedded IPTC/XMP copyright notices and local CUDA-accelerated image protection (**Mist V2**) applied prior to publication.
- **Privacy-First Delivery:** No third-party analytics scripts, external CDN tracking, or intrusive cookies.

---

### 📂 Repository Structure
```text
tidalcharmstudios-site/
├── index.html          # Threshold landing page
├── 404.html            # Custom fallback route
├── robots.txt          # Crawler and AI-agent directives
├── .well-known/
│   └── security.txt    # Security contact policy
├── assets/
│   ├── css/            # Modular stylesheets & custom palette tokens
│   ├── fonts/          # Self-hosted WOFF2 typography
│   └── img/            # Optimized portfolio & brand assets
└── README.md           # Project documentation
```

---

### © Copyright & Usage
All photography, custom SVG marks, layout code, and written copy within this repository are the original intellectual property of **Megan Simmons // Tidal Charm Studios**. Unauthorized scraping, model training, or reproduction is strictly prohibited.
