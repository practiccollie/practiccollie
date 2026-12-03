<h1 align="center">Or Amar</h1>
<p align="center"><b>Independent Security Researcher · AI, Application &amp; Supply-Chain Security</b></p>

<p align="center">
  <a href="mailto:practiccollie@gmail.com"><img src="https://img.shields.io/badge/contact-practiccollie%40gmail.com-informational?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://x.com/practiccollie"><img src="https://img.shields.io/badge/X-%40practiccollie-black?style=flat-square&logo=x" alt="X"></a>
  <img src="https://img.shields.io/badge/disclosure-coordinated-success?style=flat-square" alt="Coordinated disclosure">
  <img src="https://img.shields.io/badge/PGP-on%20request-informational?style=flat-square" alt="PGP on request">
</p>

---

I find and responsibly disclose security vulnerabilities - in software, services, and the systems organizations rely on - from AI and developer tooling to web applications, cloud platforms, and the open-source supply chain. My work focuses on the places where a single request, a single file, or a single default setting quietly breaks a trust boundary that everyone downstream assumed was holding.

I work with anyone who owns the risk: individual maintainers, open-source projects, startups, and enterprises alike. Every report I send is a real, reproduced issue with a clear attack path and a concrete fix - not a scanner result or a hypothetical.

### Research focus

- **AI & agentic tooling** *(primary focus)* - the security of AI coding agents, agentic developer tools, and the model-facing surfaces they expose: prompt-driven action, tool and context poisoning, and the gap between what a model is allowed to do and what it can be made to do.
- **Web & application security** - SSRF, origin isolation and sandbox escape, authentication and authorization flaws, and injection in the components that hold a product's trust boundary.
- **Secrets & supply chain** - credential exposure, CI/CD pipeline abuse, and open-source package and build-system security.

### How I work

- **Depth over breadth.** I trace a bug end to end - root cause in the code, a working proof of concept, and the real-world blast radius - before I report it.
- **Safe by construction.** Every proof of concept uses fictional, canary-only data against infrastructure I control. I never touch real user data, and I stay within the documented surface of whatever I'm testing.
- **Fix-oriented.** I include a concrete, backward-compatible remediation with each report, so the finding is actionable the day it lands.
- **Quiet until it's fixed.** Details stay private throughout the process.

### What to expect if you receive a report from me

A clear write-up: what the issue is and where, the attack scenario and impact, exact reproduction steps with evidence, and a suggested fix. I keep the issue embargoed, work with you on a realistic timeline, and I'm happy to coordinate CVE assignment or a joint advisory when the fix ships.

### Coordinated disclosure

I report privately first - directly to the affected vendor, or through the appropriate coordinator or CVE Numbering Authority - and keep details under embargo until a fix ships or 90 days pass, whichever comes first. I work with maintainers to get issues fixed and CVEs assigned, and I keep all proof-of-concept material private and canary-only.

### Contact

- **Email:** practiccollie@gmail.com - PGP key available on request for encrypted reports
- **X:** [@practiccollie](https://x.com/practiccollie)
- Have a security issue in your project? A private report (Security Advisory / Private Vulnerability Reporting) is always welcome.

---

<p align="center"><i>Credited advisories and CVEs will be listed here as coordinated-disclosure embargoes lift.</i></p>
