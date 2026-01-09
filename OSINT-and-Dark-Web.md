# 🕶️ OSINT & Dark Web Knowledge Base

Resources for Open Source Intelligence gathering, Dark Web monitoring, and digital footprint analysis.

---
## 🛰️ Attack Surface & IoT Search Engines
* **[FOFA.so](https://fofa.info/)** – A powerful cyberspace mapping engine. Known for its massive fingerprint library that identifies over 350,000 different types of software and hardware.
* **[Shodan.io](https://shodan.io)** – The original search engine for the "Internet of Things." Best for finding industrial control systems (ICS) and open ports.
* **[Netlas.io](https://netlas.io)** – Specialized in domain-centric OSINT and discovering web technologies through certificates and subdomains.
* **[ZoomEye](https://www.zoomeye.org/)** – A deep-scanning engine that excels at mapping the application layer and identifying specific software frameworks.



### ⌨️ FOFA "Cheat Sheet" for the Wiki
FOFA uses a unique `==` syntax. Here are some essential queries:
* `app="Jenkins"` – Finds all Jenkins automation servers.
* `protocol=="rdp" && country=="US"` – Finds RDP servers in the United States.
* `body="dashboard"` – Search for assets with "dashboard" in the HTML.
* `cert="target_name"` – Finds assets using a specific SSL certificate.



### 💡 Pro-Tip: Shodan Dorks for the Wiki
Keep a "Cheat Sheet" block on this page for quick copying:
* `port:27017 -authentication` – Finds open MongoDB instances.
* `title:"webcam"` – Finds exposed camera dashboards.
* `org:"TargetName"` – Finds all assets registered to a specific company.

## 🕵️ Social Media & Manual Investigation
* **[Twitter Standard Search API](https://developer.twitter.com/en/docs/tweets/search/api-reference/get-search-tweets.html)** – API reference for automated profile and tweet analysis.
* **[IBM Watson Tone Analyzer](https://ibm.com/watson/services/tone-analyzer/)** – Useful for sentiment analysis on bot networks or influence campaigns.
* **[vx-underground Intelligence](https://x.com/vxunderground/status/1835141032121389477)** – Latest malware and threat actor intelligence feed.

### 💡 Investigation Tips: Spotting Fake Accounts
1. **Timing & Clustering:** Monitor account activity for simultaneous posting patterns (common in bot farms).
2. **Source Metadata:** Identify the client used (Android/iOS vs. commercial automation tools).
3. **Image Verification:** Use reverse image search, though be wary of modern AI-generated (GAN) profile pictures.
4. **Interaction Analysis:** Look for "too clean" interaction patterns; authentic accounts usually show random interests and "shitposting."

---

## 🌐 Dark Web Monitoring & Scraping
* **[Dark Web OSINT Tools](https://github.com/apurvsinghgautam/dark-web-osint-tools)** – Python scripts for researching and crawling .onion sites.
* **[OWASP TorBot](https://owasp.org/www-project-torbot/)** – An automated onion crawler for Dark Web reconnaissance.
* **[Cracking the Dark Web](https://www.osintteam.com/osint-tools-for-the-dark-web/)** – Comprehensive guide on investigator toolkits and methodologies.
* **[Webz.io Monitoring Tools](https://webz.io/dwp/top-open-source-tools-for-dark-web-monitoring/)** – Comparison of top open-source Dark Web monitoring solutions.

---
## 🌐 Automated Web Analysis
* **[Web-Check.xyz](https://web-check.xyz/)** – All-in-one OSINT tool for analyzing any website. Reveal inner workings, attack vectors, and server configurations in one click.
    * **Source Code:** [Lissy93/web-check](https://github.com/Lissy93/web-check) (MIT Licensed)
    * **Self-Hosting:** Available via Docker for private investigations.

---


## 💬 Secure Communications
* **[VeilidChat](https://veilid.chat/)** – Peer-to-peer, private mobile communication.
    * *Note: See private notes for specific Contact Invite strings and fingerprints.*

---

## 🛠️ General OSINT Utilities
* **[Subdomain Finder](https://subdomainfinder.c99.nl/)** – High-speed domain and subdomain scanner for infrastructure mapping.
* **[Draw.io](https://app.diagrams.net/)** – Online diagramming for visual link analysis and network mapping.
