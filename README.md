<!-- Banner -->
<p align="center">
  <img src="./assets/banner.png" alt="Paula Kozak — Systems Engineering & Software with Personality" width="100%" />
</p>

<!-- Social & Action Bar -->
<p align="center">
  <a href="https://www.linkedin.com/in/paula-kozak/" target="_blank">
    <img src="https://img.shields.io/badge/LINKEDIN-0E0E12?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI0U4NEE3RiI+PHBhdGggZD0iTTE5IDNINWEyIDIgMCAwIDAtMiAydjE0YTIgMiAwIDAgMCAyIDJoMTRhMiAyIDAgMCAwIDItMlY1YTIgMiAwIDAgMC0yLTJ6TTguMzQgMTguMzRINS42N1Y5LjVoMi42N3Y4Ljg0ek03IDguMzJhMS41NSAxLjU1IDAgMSAxIDAtMy4xIDEuNTUgMS41NSAwIDAgMSAwIDMuMXptMTEuMzQgMTAuMDJoLTIuNjd2LTQuM2MwLTEuMDMtLjAyLTIuMzUtMS40My0yLjM1LTEuNDMgMC0xLjY1IDEuMTItMS42NSAyLjI3djQuMzhoLTIuNjdWOS41aDIuNTZ2MS4yMWguMDRjLjM2LS42OCAxLjIyLTEuMzkgMi41Mi0xLjM5IDIuNyAwIDMuMiAxLjc4IDMuMiA0LjA5djQuOTN6Ii8+PC9zdmc%2B" alt="LinkedIn" />
  </a>
  <a href="mailto:paulakozakr@gmail.com">
    <img src="https://img.shields.io/badge/EMAIL-0E0E12?style=for-the-badge&logo=gmail&logoColor=F2F2F2" alt="Email" />
  </a>
  <a href="https://culturaarg.vercel.app/" target="_blank">
    <img src="https://img.shields.io/badge/CULTURARG_LIVE-0E0E12?style=for-the-badge&logo=vercel&logoColor=00D285" alt="CulturArg Live Demo" />
  </a>
  <a href="https://github.com/Paukozak?tab=repositories">
    <img src="https://img.shields.io/badge/REPOSITORIES-0E0E12?style=for-the-badge&logo=github&logoColor=F2F2F2" alt="GitHub Repositories" />
  </a>
</p>

<!-- Editorial Status Strip -->
<p align="center">
  <img src="https://img.shields.io/badge/DEGREE-SYSTEMS_ENGINEERING-E84A7F?style=flat-square&labelColor=14141A" alt="Systems Engineering" />
  <img src="https://img.shields.io/badge/FOCUS-PERSONALITY_%2B_FUNCTIONALITY-00D285?style=flat-square&labelColor=14141A" alt="Focus" />
  <img src="https://img.shields.io/badge/BASE-RESISTENCIA%2C_AR-F2F2F2?style=flat-square&labelColor=14141A" alt="Location" />
</p>

---

### `01 //` About Me

<table>
  <tr>
    <td width="64%" valign="top">
      <br />
      <strong>Hey, I'm Paula Kozak</strong> — an advanced <strong>Information Systems Engineering</strong> student based in Resistencia, Argentina.
      <br /><br />
      I care deeply about crafting software that feels alive: products with <strong>distinctive visual personality</strong> backed by <strong>rock-solid engineering</strong>, clean architecture, and thorough automated testing.
      <br /><br />
      Whether I'm mapping 11,000+ cultural spaces across Argentina with custom SVG cartography, building a deterministic chain-reaction puzzle engine inside Reddit, or grinding algorithmic problems for <strong>ICPC</strong>, I love sweating the details that turn working code into a memorable experience.
      <br /><br />
      <code>▸</code> <strong>Exploring:</strong> Interactive data visualization, game/simulation engines &amp; expressive frontend systems<br />
      <code>▸</code> <strong>Obsessed with:</strong> Type safety, deterministic logic, sharp typography &amp; high test coverage<br />
      <code>▸</code> <strong>Open to:</strong> Collaborations, software engineering opportunities &amp; creative technical challenges
      <br /><br />
    </td>
    <td width="36%" align="center" valign="middle">
      <img src="./assets/about-visual.png" alt="Editorial botanical graphic" width="250" />
    </td>
  </tr>
</table>

---

### `02 //` Featured Projects

<p align="center">
  <a href="https://github.com/Paukozak/cultura-arg">
    <img src="./assets/project-cultura-arg.svg" alt="CulturArg — Interactive Cultural Cartography of Argentina" width="48.5%" />
  </a>
  &nbsp;
  <a href="https://github.com/Paukozak/destroy-the-city">
    <img src="./assets/project-destroy-the-city.svg" alt="Destroy the City — Daily Reddit Pixel Chain-Reaction Puzzle" width="48.5%" />
  </a>
</p>

<details>
  <summary><code>01</code> <strong>CulturArg</strong> — Architecture, data pipeline &amp; technical highlights</summary>
  <br />
  <ul>
    <li><strong>Live App:</strong> <a href="https://culturaarg.vercel.app/">culturaarg.vercel.app</a> — submitted to the <em>"Contar con Datos" 2026</em> interactive exploration contest (Ministry of Culture / UdeSA).</li>
    <li><strong>Scale &amp; Data Pipeline:</strong> Cross-references <strong>11,000+ cultural spaces</strong> (SInCA) with Georef Argentina geometries and <strong>INDEC 2022 Census</strong> population data via custom Node ETL scripts (<code>@turf/simplify</code>, point-in-polygon resolution for CABA communes, automated data quality reporting).</li>
    <li><strong>Frontend Engineering:</strong> Pure SVG choropleth mapping with <code>d3-geo</code> &amp; <code>d3-scale</code>, virtualized lists with <code>react-window</code>, <code>Zustand</code> state management, <code>Motion</code> transitions, dark/light themes, and <strong>397 automated tests</strong> in Vitest + Testing Library.</li>
  </ul>
</details>

<details>
  <summary><code>02</code> <strong>Destroy the City</strong> — Engine architecture &amp; hackathon highlights</summary>
  <br />
  <ul>
    <li><strong>Concept:</strong> A daily <strong>12×12 pixel-art chain-reaction puzzle</strong> running natively inside a Reddit post — built with <strong>Devvit Web</strong> for the Reddit <em>"Game of the Day"</em> Hackathon.</li>
    <li><strong>Deterministic Engine:</strong> Pure, zero-randomness integer simulation shared between client and server (<code>src/shared/sim/</code>). The <strong>Hono</strong> backend never trusts client scores: it validates tool placements and re-simulates every submission server-side before storing results in <strong>Redis</strong>.</li>
    <li><strong>Community &amp; Tooling:</strong> Features daily streaks, per-cell community placement heatmaps, share cards, bundle-leak guards (<code>check-bundles</code>), and an exhaustive puzzle solver validating every catalog day.</li>
  </ul>
</details>

---

### `03 //` Tech Stack

**Languages**
<p>
  <img src="https://img.shields.io/badge/TypeScript-0E0E12?style=for-the-badge&logo=typescript&logoColor=E84A7F" alt="TypeScript" />
  <img src="https://img.shields.io/badge/JavaScript-0E0E12?style=for-the-badge&logo=javascript&logoColor=F2F2F2" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Python-0E0E12?style=for-the-badge&logo=python&logoColor=00D285" alt="Python" />
  <img src="https://img.shields.io/badge/C++-0E0E12?style=for-the-badge&logo=cplusplus&logoColor=F2F2F2" alt="C++" />
  <img src="https://img.shields.io/badge/HTML5-0E0E12?style=for-the-badge&logo=html5&logoColor=E84A7F" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-0E0E12?style=for-the-badge&logo=css&logoColor=F2F2F2" alt="CSS3" />
</p>

**Frontend & Data Visualization**
<p>
  <img src="https://img.shields.io/badge/React_19-0E0E12?style=for-the-badge&logo=react&logoColor=00D285" alt="React" />
  <img src="https://img.shields.io/badge/Vite-0E0E12?style=for-the-badge&logo=vite&logoColor=E84A7F" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-0E0E12?style=for-the-badge&logo=tailwindcss&logoColor=F2F2F2" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/D3.js-0E0E12?style=for-the-badge&logo=d3&logoColor=E84A7F" alt="D3.js" />
  <img src="https://img.shields.io/badge/Motion-0E0E12?style=for-the-badge&logo=framer&logoColor=F2F2F2" alt="Motion" />
  <img src="https://img.shields.io/badge/Zustand-0E0E12?style=for-the-badge&logo=react&logoColor=E84A7F" alt="Zustand" />
</p>

**Backend, Platforms & Storage**
<p>
  <img src="https://img.shields.io/badge/Hono-0E0E12?style=for-the-badge&logo=hono&logoColor=E84A7F" alt="Hono" />
  <img src="https://img.shields.io/badge/Node.js-0E0E12?style=for-the-badge&logo=nodedotjs&logoColor=00D285" alt="Node.js" />
  <img src="https://img.shields.io/badge/Django-0E0E12?style=for-the-badge&logo=django&logoColor=00D285" alt="Django" />
  <img src="https://img.shields.io/badge/Redis-0E0E12?style=for-the-badge&logo=redis&logoColor=E84A7F" alt="Redis" />
  <img src="https://img.shields.io/badge/Reddit_Devvit-0E0E12?style=for-the-badge&logo=reddit&logoColor=F2F2F2" alt="Devvit Web" />
</p>

**Testing, Tooling & Deployment**
<p>
  <img src="https://img.shields.io/badge/Vitest-0E0E12?style=for-the-badge&logo=vitest&logoColor=00D285" alt="Vitest" />
  <img src="https://img.shields.io/badge/ESLint-0E0E12?style=for-the-badge&logo=eslint&logoColor=F2F2F2" alt="ESLint" />
  <img src="https://img.shields.io/badge/Prettier-0E0E12?style=for-the-badge&logo=prettier&logoColor=E84A7F" alt="Prettier" />
  <img src="https://img.shields.io/badge/Git-0E0E12?style=for-the-badge&logo=git&logoColor=E84A7F" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub_Actions-0E0E12?style=for-the-badge&logo=githubactions&logoColor=F2F2F2" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Vercel-0E0E12?style=for-the-badge&logo=vercel&logoColor=F2F2F2" alt="Vercel" />
</p>

**Engineering Foundations**
<p>
  <code>Information Systems Engineering</code> · <code>Interactive Data Visualization</code> · <code>Deterministic Simulation</code> · <code>Algorithms &amp; ICPC</code> · <code>Automated Testing</code> · <code>CI/CD Pipelines</code>
</p>

---

### `04 //` Activity & Metrics

<p align="center">
  <img height="175" src="https://streak-stats.demolab.com/?user=Paukozak&background=0E0E12&border=262630&stroke=262630&ring=E84A7F&fire=00D285&currStreakNum=F2F2F2&sideNums=F2F2F2&currStreakLabel=E84A7F&sideLabels=A1A1AA&dates=71717A&border_radius=6" alt="Paukozak GitHub Streak" />
  &nbsp;
  <img height="175" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Paukozak&theme=rose_pine" alt="Paukozak GitHub Stats" />
</p>

<p align="center">
  <img width="92%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Paukozak&theme=rose_pine" alt="Paukozak Contribution Activity" />
</p>

<br />

<!-- Editorial Footer Strip -->
<p align="center">
  <img src="./assets/footer-divider.svg" alt="Paukozak — Software with Personality & Functionality" width="100%" />
</p>
