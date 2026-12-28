<div align="center">

# \`CIPHER PR / LIVE\`

### **LIVE PROJECTS · INTERACTIVE BUILDS · DIGITAL EXPERIENCES**

[![Website](https://img.shields.io/badge/OPEN-cipherpr.live-8fdca0?style=for-the-badge&logo=googlechrome&logoColor=111827)](https://cipherpr.live)
[![Frontend](https://img.shields.io/badge/BUILD-HTML%20%7C%20CSS%20%7C%20JS-111827?style=for-the-badge&logo=html5&logoColor=E34F26)](https://github.com/lord-saviord1/cipherpr-live)
[![Studio](https://img.shields.io/badge/STUDIO-CIPHER%20PR-111827?style=for-the-badge&logo=github&logoColor=white)](https://cipherpr.me)

**A directory of deployed projects and interactive experiences from Cipher PR.**

[Studio](https://cipherpr.me) · [Technology](https://cipherpr.tech) · [Portfolio](https://portfolio.cipherpr.me) · [Admin](https://admin.cipherpr.live)

</div>

---

<h2 align="center"><code>// OVERVIEW</code></h2>

Cipher PR Live is the network's project-discovery surface. It brings deployed products, experiments and interactive web experiences into one place, giving each project a route to its own destination.

The page combines a curated project presentation with content that can be supplied by the Cipher PR Admin public API.

<h2 align="center"><code>// EXPERIENCE SYSTEM</code></h2>

- Dark visual foundation with a green accent palette.
- Project cards and a sequential showcase treatment.
- Ambient network visuals in the hero.
- Floating visual details and interactive pointer effects.
- Responsive visual settings for smaller screens.
- Reduced-motion handling.
- Static project content available as a fallback when dynamic content is unavailable.

<h2 align="center"><code>// TECHNOLOGY STACK</code></h2>

| Layer | Implementation |
|---|---|
| Structure | HTML5 |
| Styling | CSS |
| Interaction | Vanilla JavaScript |
| 3D and ambient visuals | Three.js and Vanta |
| Additional visual treatments | Zdog and Vanilla Tilt |
| Icons | Lucide |
| Content | Cipher PR Admin public API |
| Delivery | Static-site hosting |

<h2 align="center"><code>// CONTENT FLOW</code></h2>

\`\`\`text
CIPHER PR ADMIN
      |
      |  published projects
      v
PUBLIC CONTENT API
      |
      v
CIPHER PR LIVE
      |
      +---- project cards
      +---- project destinations
      +---- curated fallback content
\`\`\`

Public content is served from:

\`\`\`text
https://admin.cipherpr.live/api/public/projects
\`\`\`

The public API only exposes content eligible for publication. The frontend should handle loading, empty and error states without leaving visitors with misleading sample entries.

<h2 align="center"><code>// LOCAL DEVELOPMENT</code></h2>

This is a static HTML/CSS/JavaScript frontend.

1. Clone the repository.
2. Serve the repository root with a static server.
3. Open \`index.html\`.
4. Test the project directory with the API available and unavailable.
5. Check the project-card destinations and responsive behaviour.
6. Test the reduced-motion experience and the showcase fallback.

<h2 align="center"><code>// DEPLOYMENT</code></h2>

Deploy the repository root to the configured static host and map it to:

**[https://cipherpr.live](https://cipherpr.live)**

The admin service is a separate application. Do not place admin credentials or private environment values in this public frontend repository.

<h2 align="center"><code>// PROJECT DIRECTORY CHECKLIST</code></h2>

- [ ] Project title, summary and destination are accurate.
- [ ] Only public, approved projects are displayed.
- [ ] No placeholder destinations are visible.
- [ ] API loading, empty and failure states are clear.
- [ ] Static fallback entries remain current.
- [ ] Project cards work with keyboard and touch input.
- [ ] Mobile layout is checked at narrow widths.
- [ ] Animation has a reduced-motion alternative.
- [ ] External visual libraries fail gracefully.

<div align="center">

**CIPHER PR / LIVE**  
*One network. Different projects. Distinct experiences.*

[Open cipherpr.live](https://cipherpr.live) · [Explore the studio](https://cipherpr.me)

</div>
