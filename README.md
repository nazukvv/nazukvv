<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=28&duration=3000&pause=800&color=8B5CF6&center=true&vCenter=true&width=600&lines=%24+whoami;Nazarii+Kryvoi;Fullstack+%E2%86%92+DevOps;I+build+it.+I+ship+it.+I+keep+it+running." alt="Nazarii Kryvoi" />
  <p><b>Fullstack developer moving into DevOps · IT technician · Prague 🇨🇿</b></p>
  <p>
    <a href="https://www.linkedin.com/in/nazukvv"><img src="https://img.shields.io/badge/LinkedIn-nazukvv-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
    <a href="https://makefixit.cz"><img src="https://img.shields.io/badge/makefixit.cz-website-8B5CF6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" /></a>
    <a href="mailto:nazukvv@gmail.com"><img src="https://img.shields.io/badge/Email-contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  </p>
</div>
<hr />
<h2>👋 About me</h2>
<pre>
<b>name:</b>        Nazarii Kryvoi
<b>location:</b>    Prague, Czech Republic
<b>role:</b>        Fullstack Developer → DevOps Engineer
<b>currently:</b>
  - building and running production websites for real clients
  - fixing hardware, networks and Wi-Fi as a freelance IT technician (MakeFixIt)
  - automating everything that has to happen more than twice
<b>learning:</b>
<<<<<<< HEAD
  - Kubernetes (preparing for CKA)
=======
  - Docker, Kubernetes (preparing for CKA)
>>>>>>> cfd84c641ae68bc4f3776ff45b55e9c8c226fcac
  - Terraform, Ansible
  - Prometheus + Grafana
<b>looking_for:</b> DevOps / Platform / Linux SysAdmin roles
</pre>
<h2>🛠️ Stack</h2>
<p><b>Using in production</b></p>
<<<<<<< HEAD
<p><img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,nodejs,tailwind,python,postgres,prisma,wordpress,docker,githubactions,linux&perline=13" alt="Production stack" /></p>
<p><b>Learning now</b></p>
<p><img src="https://skillicons.dev/icons?i=kubernetes,terraform,ansible,cloudflare,prometheus,grafana,bash&perline=12" alt="Learning stack" /></p>
=======
<p><img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,nodejs,tailwind,python,postgres,prisma,wordpress,githubactions,linux&perline=12" alt="Production stack" /></p>
<p><b>Learning now</b></p>
<p><img src="https://skillicons.dev/icons?i=docker,kubernetes,terraform,ansible,nginx,prometheus,grafana,bash&perline=12" alt="Learning stack" /></p>
>>>>>>> cfd84c641ae68bc4f3776ff45b55e9c8c226fcac
<h2>🚀 Featured projects</h2>
<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📺 <a href="https://github.com/maisonprague/maisontv">maisontv</a></h3>
      <p>Automated IPTV playlist pipeline for a boutique apartment operator in Prague.</p>
      <ul>
        <li>Scheduled <b>GitHub Actions</b> pipeline: fetch → validate → test → deploy to Pages, daily</li>
        <li>Fail-safe: if upstream is down, existing playlists are never overwritten</li>
        <li>Config-driven (YAML), deterministic output, unit tests</li>
        <li>Serves <b>15 TiviMate devices</b> in real apartments</li>
      </ul>
      <p><code>Python</code> <code>GitHub Actions</code> <code>GitHub Pages</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>🔧 <a href="https://github.com/nazukvv/makefixit-next">makefixit-next</a></h3>
      <p>Full-featured site for my IT service business — <a href="https://makefixit.cz">makefixit.cz</a>.</p>
      <ul>
        <li>3 languages, lead form with photo uploads, moderated reviews, admin panel</li>
        <li>Anti-spam: honeypot, Cloudflare Turnstile, rate limiting</li>
        <li>Storage layer abstracted for a move from disk to S3 / R2</li>
<<<<<<< HEAD
        <li>Multi-stage Docker image, CI with lint/typecheck/tests, Trivy scan, publish to GHCR</li>
      </ul>
      <p><code>Next.js 16</code> <code>TypeScript</code> <code>PostgreSQL</code> <code>Prisma</code> <code>Docker</code> <code>GitHub Actions</code></p>
=======
        <li>Migrations applied on deploy, auto-deploy on push</li>
      </ul>
      <p><code>Next.js 16</code> <code>TypeScript</code> <code>PostgreSQL</code> <code>Prisma</code> <code>Auth.js</code></p>
>>>>>>> cfd84c641ae68bc4f3776ff45b55e9c8c226fcac
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🏛️ <a href="https://github.com/nazukvv/maison-prague">maison-prague</a></h3>
      <p>Minimal, premium website for a boutique apartment operator restoring historic Prague buildings.</p>
      <p><code>WordPress</code> <code>Accessibility</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>🏗️ <a href="https://github.com/nazukvv/cis-group-sro">cis-group-sro</a></h3>
      <p>Trilingual (CZ / EN / RU) landing page for a Czech construction company — <a href="https://cisgroup.cz">cisgroup.cz</a>.</p>
      <p><code>Landing page</code> <code>i18n</code></p>
    </td>
  </tr>
</table>
<h2>🧭 Roadmap</h2>
<<<<<<< HEAD

<p>
✅ Ship production sites for real clients<br />
✅ Automate recurring work with CI/CD pipelines<br />
✅ Containerize <a href="https://github.com/nazukvv/makefixit-next">makefixit-next</a>: multi-stage Docker, CI, Trivy scan, GHCR<br />
⬜ Homelab as code in <a href="https://github.com/nazukvv/infra">infra</a>: Terraform + Ansible, Cloudflare Tunnel<br />
=======
<p>
✅ Ship production sites for real clients<br />
✅ Automate recurring work with CI/CD pipelines<br />
⬜ Containerize all projects (Docker, multi-stage builds)<br />
⬜ Own infrastructure: VPS via Terraform + Ansible, Traefik, HTTPS<br />
>>>>>>> cfd84c641ae68bc4f3776ff45b55e9c8c226fcac
⬜ Monitoring &amp; alerting: Prometheus, Grafana, Uptime Kuma<br />
⬜ <b>CKA</b> — Certified Kubernetes Administrator
</p>
<h2>📊 Activity</h2>
<div align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com?user=nazukvv&theme=tokyonight&hide_border=true&background=0D1117" alt="GitHub streak" />
</div>
<hr />
<div align="center">
  <sub>💬 Open to DevOps / SysAdmin opportunities in Prague or remote — feel free to reach out.</sub>
</div>
