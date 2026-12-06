# seancreighton.com — static site

Light, warm, friendly one-name site for **Sean Creighton, songwriter**.
Built as plain HTML/CSS, hosted free on **GitHub Pages**.

| Version | Date | What Changed | By Whom |
|---------|------------|------------------------------------------------|---------------------------|
| 1.5 | 2026-12-05 | iPad-friendly restructure: full pages duplicated at root (biography.html, performances.html, connect.html); /biography/, /performances/, /connect/ now redirect stubs; images moved to root. Public URLs unchanged. | Kimi |
| 1.4 | 2026-11-22 | Follower count corrected from 500,000 to 50,000 (Sean's correction). | Sean Creighton (correction) + Kimi |
| 1.3 | 2026-11-21 | Follower count confirmed and updated: &quot;over 500,000 followers&quot; added to Biography and Home hero. | Sean Creighton (confirmed) + Kimi |
| 1.2 | 2026-11-21 | Added "From the road" section on Home with Sean's red-rock van photo (images/road-canyon.jpg). | Sean Creighton + Kimi |
| 1.1 | 2026-11-21 | Audit against Instinct's old-site dump: credential wording corrected to &quot;former FDA Medical Device National Expert Investigator&quot;; stale three-song list and Google Knowledge Panel claim removed; 30,000-follower figure removed pending confirmation; old bio hero photo restored to Biography page and set as social share image. | Kimi (per Instinct flags) |
| 1.0 | 2026-11-21 | Initial static rebuild of the Webnode site: 4 pages kept (/ , /biography/, /performances/, /connect/), legacy /home redirect, self-updating YouTube uploads embed, cream &amp; wood design, historian signpost in footer. Content carried forward from the old site; stale Jan 2022 show dates replaced with the auto-updating video window. | Sean Creighton + Kimi |

## What's here
- `index.html` — hero, self-updating YouTube window, Listen buttons, follow links, email
- `biography/index.html` — full biography carried forward from the old site
- `performances/index.html` — auto-updating performances window + where streams happen
- `connect/index.html` — every link, plus mailto email button
- `home/index.html` — legacy `/home` path (263 lifetime views) redirects to `/`
- `404.html` — friendly not-found page
- `CNAME` — tells GitHub Pages this site answers to seancreighton.com

The YouTube window embeds the channel's uploads playlist
(`UUmeFtvlf_MUUJkSVC2puPGA`): **new uploads appear automatically —
no site edits needed when a video is posted.**

## Deploy on GitHub Pages (iPad, ~20 minutes)
1. Create a GitHub account (dedicated email is fine).
2. New repository, name it **your-username.github.io**, public.
3. Upload all files from this folder (keep the folder structure).
4. Repo &rarr; **Settings &rarr; Pages** &rarr; Source: Deploy from a branch &rarr; Branch: `main`, `/ (root)` &rarr; Save.
5. Wait a minute, then visit `https://your-username.github.io` and check all four pages.

## Point seancreighton.com at it (in Webnode, when ready)
1. Webnode &rarr; Administration &rarr; Domain management &rarr; seancreighton.com &rarr; **Manage DNS**.
2. Replace/keep A records for the apex (`@`) pointing to GitHub's four IPs:
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. Set a CNAME record: `www` &rarr; `your-username.github.io`
4. Repo &rarr; Settings &rarr; Pages &rarr; Custom domain: `seancreighton.com` &rarr; check **Enforce HTTPS**.
5. Wait for DNS (minutes to a few hours). Test `seancreighton.com`, `www.seancreighton.com`, and `/connect/`.

**Note:** if any seancreighton.com email addresses exist in Webnode
(Administration &rarr; Email accounts), their MX records must be left
untouched when editing DNS.

## After cutover
- Webnode Standard hosting lapses 2027-01-17 — nothing to renew, let it die.
- Domain registration is prepaid through 2033-01-13. Calendar reminder covers it.
- Post videos to YouTube as usual; both video windows update themselves.
