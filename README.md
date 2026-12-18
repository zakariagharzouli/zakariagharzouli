<p align="center">
  <img src="./assets/profile/residual-labs-header.png" alt="Residual Labs — engineering, applied research and digital systems" width="100%" />
</p>


<h1 align="center">Zakaria Gharzouli</h1>


<p align="center">
  <strong>Founder &amp; Principal Engineer at <a href="https://residual-labs.fr/">Residual Labs</a></strong><br/>
  Systems · Verification · Applied AI
</p>


<p align="center">
  <a href="https://residual-labs.fr/"><img alt="Website" src="https://img.shields.io/badge/Website-0B0B0A?style=for-the-badge&amp;logo=vercel&amp;logoColor=FF6600"></a>
  <a href="https://github.com/zakariagharzouli/sparda"><img alt="SPARDA" src="https://img.shields.io/badge/SPARDA-0B0B0A?style=for-the-badge&amp;logo=github&amp;logoColor=FF6600"></a>
  <a href="https://www.linkedin.com/in/zakariagharzouli/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0B0B0A?style=for-the-badge&amp;logo=linkedin&amp;logoColor=FF6600"></a>
  <a href="mailto:contact@residual-labs.fr"><img alt="Contact" src="https://img.shields.io/badge/Contact-0B0B0A?style=for-the-badge&amp;logo=gmail&amp;logoColor=FF6600"></a>
</p>


## Residual Labs

I build open-source developer tools, run reproducible experiments, and design websites, automation, and custom software for small businesses from Moissy-Cramayel, France.

[Residual Labs website](https://residual-labs.fr/) · [About](https://residual-labs.fr/about) · [Research publications](https://residual-labs.fr/publications) · [ORCID](https://orcid.org/0009-0005-7604-4709)

## Projects

### SPARDA

<a href="https://residual-labs.fr/sparda"><img src="https://raw.githubusercontent.com/zakariagharzouli/sparda/main/assets/technical-series/01-overview.png" alt="SPARDA workflow for compiling backend behavior, evaluating obligations and detecting regressions" width="720"></a>

SPARDA compiles declared backend routes, guards, state, and effects into a deterministic behavior graph. It checks verification obligations and can flag changes such as a removed authorization guard. Results are scoped to the behavior the tool can analyze.

[SPARDA on Residual Labs](https://residual-labs.fr/sparda) · [Source code](https://github.com/zakariagharzouli/sparda) · [npm package](https://www.npmjs.com/package/sparda-mcp)

### Ghostframe Replay

<a href="https://github.com/zakariagharzouli/project-ghostframe"><img src="https://raw.githubusercontent.com/zakariagharzouli/project-ghostframe/main/docs/media/01-presentation.png" alt="Ghostframe Replay illustration of a screenshot with annotated steps" width="720"></a>

Create a screenshot with timed steps, click markers, and notes. Ghostframe Replay stores the sequence in a visible GFS2 pixel strip in a JPEG. Its browser reader reconstructs and plays the steps when the strip remains readable.

[Source and reproducible experiments](https://github.com/zakariagharzouli/project-ghostframe) · [npm](https://www.npmjs.com/package/@residual-labs/ghostframe-replay) · [GFS2 preprint and results](https://residual-labs.fr/publications/ghostframe-gfs2) · [Zenodo archive](https://zenodo.org/records/24490921)

### Elsehold

<a href="https://elsehold.residual-labs.fr/"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/brands/elsehold-dark.png">
  <img src="./assets/brands/elsehold-light.png" alt="Elsehold" width="360">
</picture></a>

Split a file into three data fragments and one XOR parity fragment. Elsehold restores the file from any three intact, distinct fragments from the same set and verifies the result with SHA-256. The browser app also helps you test loss scenarios before relying on a backup.

[Elsehold browser app](https://elsehold.residual-labs.fr/) · [Source code](https://github.com/zakariagharzouli/elsehold-restoration-hub) · [Python CLI on PyPI](https://pypi.org/project/elsehold/)

### Page &amp; Pace

<a href="https://page-and-pace.residual-labs.fr/"><img src="./assets/page-and-pace/notebook.png" alt="Page and Pace notebook with drawing tools and typed notes" width="720"></a>

A notebook and progress dashboard with handwriting, typed notes, PDF export, goals, and a check-in calendar. The public demo runs in the browser with example data and stores changes locally.

[Try the free demo](https://page-and-pace.residual-labs.fr/)

### Residual Audit

<a href="https://audit.residual-labs.fr/"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/brands/audit-dark.png">
  <img src="./assets/brands/audit-light.png" alt="Residual Audit" width="360">
</picture></a>

Residual Audit checks a website's performance, search visibility, and publicly observable security signals. It reports the findings so teams can prioritize fixes.

<a href="https://audit.residual-labs.fr/"><img src="./assets/audit/hero.jpg" alt="Residual Audit home page: enter a website address and get a free score without an account" width="720"></a>

Enter a website address. Residual Audit queries public sources in parallel and returns a score for each area, a prioritized action plan, and a draft email you can send to the site owner.

<a href="https://audit.residual-labs.fr/"><img src="./assets/audit/report.jpg" alt="Interactive report example for a fictional café, with an overall score and scores for security, performance, SEO, experience and brand" width="720"></a>

<sub>The report above uses a fictional example site.</sub>

Free tools check one area without an account: SPF and DMARC email records, whether AI crawlers can read a site, and HTTP security headers. The same checks are available to AI assistants through a public MCP server listed in the official MCP Registry.

<a href="https://audit.residual-labs.fr/outils"><img src="./assets/audit/tools.jpg" alt="Free tools: SPF and DMARC, AI robots, HTTP security headers and MCP server" width="720"></a>

[Residual Audit](https://audit.residual-labs.fr/) · [Free tools](https://audit.residual-labs.fr/outils) · [MCP server](https://audit.residual-labs.fr/outils/mcp) · [API documentation](https://audit.residual-labs.fr/docs)

### Residual QR

<a href="https://qr.residual-labs.fr/"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/brands/qr-dark.png">
  <img src="./assets/brands/qr-light.png" alt="Residual QR" width="360">
</picture></a>

Residual QR creates dynamic QR codes. The printed code stays the same, and you can change where it leads at any time. Each scan is counted, and a code can have a password, an expiry date, or a scan limit.

It supports ten content types: links, contact cards (vCard), Wi-Fi access, WhatsApp, SMS, phone calls, plain text, email, events, and locations. A free checker reads a QR code before you open it and flags suspicious destinations.

**3D scenes.** Every Residual QR design is a small animated 3D scene built on a real QR code: koi swimming across a pond, a rocket taking off, a hive with its bees, a spinning record. Tap the scene and it flattens into the code, ready to scan.

<table>
  <tr>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/3d/residual.webp" alt="Residual animated 3D QR scene" width="150"></a><br><sub>Residual</sub></td>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/3d/hanami.webp" alt="Hanami animated 3D QR scene" width="150"></a><br><sub>Hanami</sub></td>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/3d/cosmos.webp" alt="Cosmos animated 3D QR scene" width="150"></a><br><sub>Cosmos</sub></td>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/3d/koi.webp" alt="Koi animated 3D QR scene" width="150"></a><br><sub>Koi</sub></td>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/3d/luna.webp" alt="Luna animated 3D QR scene" width="150"></a><br><sub>Luna</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/3d/metro.webp" alt="Metro animated 3D QR scene" width="150"></a><br><sub>Metro</sub></td>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/3d/nectar.webp" alt="Nectar animated 3D QR scene" width="150"></a><br><sub>Nectar</sub></td>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/3d/recif.webp" alt="Récif animated 3D QR scene" width="150"></a><br><sub>Récif</sub></td>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/3d/flore.webp" alt="Flore animated 3D QR scene" width="150"></a><br><sub>Flore</sub></td>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/3d/vinyle.webp" alt="Vinyle animated 3D QR scene" width="150"></a><br><sub>Vinyle</sub></td>
  </tr>
</table>

**Atlas collection.** 480 more scenes of monuments, landscapes, wonders, and flags from around the world.

<table>
  <tr>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/3d/eiffel.webp" alt="Tour Eiffel animated 3D QR scene from the Atlas collection" width="150"></a><br><sub>Tour Eiffel</sub></td>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/3d/colisee.webp" alt="Colosseum animated 3D QR scene from the Atlas collection" width="150"></a><br><sub>Colosseum</sub></td>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/3d/liberty.webp" alt="Statue of Liberty animated 3D QR scene from the Atlas collection" width="150"></a><br><sub>Statue of Liberty</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/3d/taj.webp" alt="Taj Mahal animated 3D QR scene from the Atlas collection" width="150"></a><br><sub>Taj Mahal</sub></td>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/3d/fuji.webp" alt="Mount Fuji animated 3D QR scene from the Atlas collection" width="150"></a><br><sub>Mount Fuji</sub></td>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/3d/mont-saint-michel.webp" alt="Mont-Saint-Michel animated 3D QR scene from the Atlas collection" width="150"></a><br><sub>Mont-Saint-Michel</sub></td>
  </tr>
</table>

**Scan view.** The same ten designs, flattened. Each one is a real code that opens [qr.residual-labs.fr](https://qr.residual-labs.fr/).

<table>
  <tr>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/residual.png" alt="Residual scene QR code" width="96"></a><br><sub>Residual</sub></td>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/hanami.png" alt="Hanami scene QR code" width="96"></a><br><sub>Hanami</sub></td>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/cosmos.png" alt="Cosmos scene QR code" width="96"></a><br><sub>Cosmos</sub></td>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/koi.png" alt="Koi scene QR code" width="96"></a><br><sub>Koi</sub></td>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/luna.png" alt="Luna scene QR code" width="96"></a><br><sub>Luna</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/metro.png" alt="Metro scene QR code" width="96"></a><br><sub>Metro</sub></td>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/nectar.png" alt="Nectar scene QR code" width="96"></a><br><sub>Nectar</sub></td>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/recif.png" alt="Récif scene QR code" width="96"></a><br><sub>Récif</sub></td>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/flore.png" alt="Flore scene QR code" width="96"></a><br><sub>Flore</sub></td>
    <td align="center"><a href="https://qr.residual-labs.fr/"><img src="./assets/qr/vinyle.png" alt="Vinyle scene QR code" width="96"></a><br><sub>Vinyle</sub></td>
  </tr>
</table>

AI assistants can check a QR code, generate an SVG, and manage dynamic codes through the Residual QR MCP server, listed in the official MCP Registry. Account tools require an API key.

[Residual QR](https://qr.residual-labs.fr/) · [Developer documentation](https://qr.residual-labs.fr/developpeurs)

### Residual Reach

<a href="https://reach.residual-labs.fr/"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/brands/reach-dark.png">
  <img src="./assets/brands/reach-light.png" alt="Residual Reach" width="360">
</picture></a>

Residual Reach helps teams find local B2B prospects and prepare tailored outreach drafts using technical website audit findings. Teams can review the drafts before sending.

[Residual Reach](https://reach.residual-labs.fr/) · [Residual Labs tools](https://residual-labs.fr/outils)

## Recherche et ingénierie

Residual Labs publie le code, les protocoles de reproduction et les limites des expériences avec les projets concernés. Le catalogue de publications rassemble les prépublications, les textes intégraux et les DOI.

[Publications de Residual Labs](https://residual-labs.fr/publications) · [Site du laboratoire](https://residual-labs.fr/) · [LinkedIn](https://www.linkedin.com/in/zakariagharzouli/) · [Contact](mailto:contact@residual-labs.fr)
