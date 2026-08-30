# Desktop Licensing, 3D Compass Sync, & Upsell Funnels

## Overview
This document details the multi-funnel monetization architecture and interactive licensing system integrated into the **My YouMeOS Microverse Desktop** application.

---

## 1. The Three Sovereign Funnels

### Funnel 1: Local My COMPASS Software License (BYO Hardware)
* **Target Audience:** Local desktop users, developers, and bare-metal self-hosters.
* **Pricing Model:** Cloud Box Price minus dedicated compute/hardware allocation (e.g. $9.99/mo Quantum to $999.99/mo Palladium).
* **Scope:** Unlocks sovereign Sparks (PWAs), PHP plugin portals, and local database encryption while utilizing the user's local hardware.

### Funnel 2: DIY Cloud Box (Self-Managed w⁴ Hosting)
* **Target Audience:** Users requiring persistent 24/7 cloud presence without local machine reliance.
* **Pricing Model:** Dedicated cloud container hardware spec + pre-installed Compass Spark suite ($14.99/mo to $2,499/mo).
* **Scope:** Automated container deployment on the w⁴ Hub (`https://w4.youmeos.com`).

### Funnel 3: White Glove Service (Concierge Turnkey Deployment)
* **Target Audience:** High-ticket clients, businesses, law firms, clinics, and enterprises needing hands-off execution.
* **Pricing Model:** Cloud hosting + software license + dedicated monthly concierge consulting retainer hours ($149/mo to $4,999/mo).
* **Retainer Hours Scope:** 1 hour/mo (Quantum) up to 20 hours/mo (Palladium) of 1-on-1 systems engineering support, custom DNS/SSL mapping, security hardening, and ongoing optimization.

---

## 2. 3D Matrix Compass Visual Color Synchronization

The top layer of the 3D architecture stack represents **My COMPASS**. The visual dynamically reflects the user's active sovereignty tier in real time.

| Tier Key | Tier Name | Primary Hex | Accent Glow | Scope & Included Highlights (Literal Terms with Branding Subtext) |
| :--- | :--- | :--- | :--- | :--- |
| `black` / `quantum` | **Black / Quantum** | `#00f2fe` | `#62c9ff` | Personal WebTop (YouMeOS Nucleos), Focus Streaks (Bubblegum), Notes (Alphabet Soup), Audio (Beat Salad), Code Handbook (Enchiridion), Cookie Vault (Cookie Jar), Gamification (True North XP), QA Telemetry (Bug-Catching Net), Operations (Command Deck) |
| `bronze` | **Bronze** | `#cd7f32` | `#ffd599` | Customer Relationship Manager (Questbook CRM), Email Marketing & Drip Sequences (Bomb Bag News Drip), Automated Daily Safeguards |
| `silver` | **Silver** | `#c0c0c0` | `#ffffff` | Form & Workflow Automations (Magic Formula), Server Shell CLI (HoloShell), Live Telemetry (System Monitor), Marketing Funnels (Trajectory), WAF & Honeypot Defense (Castle Walls / Mirror Shield) |
| `silver-enhanced` | **Silver Enhanced**| `#e5e4e2` | `#ffffff` | Point-of-Sale & Storefront (Bazaar POS & WooCommerce), Visual Page Studio (Wizard's Tower & Magic Wand), Page Caching (Hummingbird), Image Optimization AI (Titan's Mitt & Smush Pro) |
| `gold` | **Gold** | `#ffd700` | `#fff0a0` | Multi-Domain Network Management (Logos Multiverse), Multimedia Studio (Helios Media Studio), A/B Split Testing (Silver Arrow), Search Crawler SEO (Pegasus Boots & SmartCrawl Pro) |
| `gold-enhanced` | **Gold Enhanced** | `#ffd700` | `#fff0a0` | AI Content Generation Pipeline (OpenAI/Anthropic/Google), Business Intelligence (Beehive Analytics), Audience Benchmarking (Enchanted Mirror & Golden Keywords), Database Migration Engine (Moving Castle) |
| `platinum` | **Platinum** | `#a0b2c6` | `#e0e8f0` | Autonomous Multi-Agent AI Network (Nexos Intelligence), Webhook Gateway (Magic Hookshot), Agency Client Hub (The Hub Client), Federated SSO & Virtual Passport (Omega Source) |
| `platinum-enhanced`| **Platinum Enhanced**| `#a0b2c6` | `#e0e8f0` | Collective Intelligence Commons (Noosphere Resonance), White-Label Branding Engine (Ultimate Branding), Quadratic Governance & Consensus (POLOS), Sovereign Equity Vault (Treasure Trove & Treasure Map) |
| `uranium` | **Uranium** | `#3dee98` | `#6ee7b7` | Enterprise Threat Defense (WP Defender Pro & Castle Walls), Regulatory Compliance (Cookie Jar Enterprise), Zero-Downtime Sandbox, Directory Citations Network (Yellow Links) |
| `titanium` | **Titanium** | `#00e5ff` | `#80deea` | Deep Kernel Diagnostics & Memory Profiler (BlackBOX Diagnostics), Automated Traffic Auto-Scaling Engine, Self-Healing High-Availability Infrastructure |
| `palladium` | **Palladium** | `#e6e6fa` | `#ffd700` | Omni-Sovereign Global Core Network API, Multi-Region Global Network Sync, 20h Monthly Dedicated Principal Systems Retainer (My Compass Consulting) |

---

## 3. User Interface & Interaction Touchpoints

1. **Splash Screen Floating Action Buttons (FABs):**
   * **`DIY Cloud Boxes` (Cyan):** Opens Tesseract Cloud Hub in DIY mode.
   * **`White Glove Concierge` (Gold):** Opens Tesseract Cloud Hub in White Glove mode with concierge retainer hours.
   * **`Active License Badge` (Cyan/Theme):** Opens My COMPASS License & Upsell HUD.
2. **Interactive 3D Layer Selection:**
   * Clicking the 3D Compass apex in the Three.js viewport triggers the My COMPASS License & Upsell HUD with synchronized preview lighting.
   * Clicking Event Horizon or Web Server opens the local gateway in the web browser.
3. **Dual-Panel HUD Modal Architecture (`LicenseModal.vue`):**
   * **Panel 1: My License & Key (`LicenseKeyPanel.vue`):**
     * Dedicated panel for active sovereignty tier verification and license key entry.
     * Displays active tier status, BYO hardware mode, active license key with 1-click clipboard copy, and input field for instant key activation.
   * **Panel 2: COMPASS Sovereignty Store (`UpsellStorePanel.vue`):**
     * Dedicated panel for exploring and purchasing tier upgrades.
     * Tier selector strip across all 8 primary tiers with glowing neon active state.
     * 5th-grader level value explainer highlighting tier superpowers in plain, easy-to-understand language.
     * Enlarged, prominent primary CTA button with Stripe checkout integration and instant license key delivery.
     * Collapsible software suite roster displaying unlocked Sparks and Portals for the selected tier.

