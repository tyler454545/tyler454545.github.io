# seancreighton.com — static site

Light, warm, friendly one-name site for **Sean Creighton, songwriter**.
Built as plain HTML/CSS, hosted free on **GitHub Pages**.

| Version | Date | What Changed | By Whom |
|---------|------------|------------------------------------------------|---------------------------|
| 3.4 | 2026-12-06 | Last present-tense broadcast line corrected in biography (&quot;live-stream concerts during the pandemic drew people...&quot; — historical tense, geography kept). | Instinct (findings) + Kimi |
| 3.3 | 2026-12-06 | Final pre-DNS sweep (Instinct audit): current-tense broadcast claims reworded to live-songs language (home tagline, bio closing line, Connect YouTube button); pandemic history untouched. Stevie Ray Vaughan + B.B. King spelling; bio content links styled wood; external buttons open in new tab; 404 stamp synced. | Instinct (findings) + Kimi |
| 3.2 | 2026-12-05 | Performances copy corrected (no more live-streaming claims: "Live songs" positioning, 4 text fixes per Sean); homepage hero rebuilt as one bold brand block "Sean Creighton / Songwriter" same font, same weight; site background warmed (cream gradient); version stamps unified. | Sean Creighton (direction) + Kimi |
| 3.1 | 2026-12-05 | Instinct audit round: fixed nested anchors in connect.html (Instagram/Facebook, TikTok/RedNote buttons rendered as blobs — index.html rebuilt clean in v3.0); svg max-width safeguard added; bio credential line shortened to &quot;retired Commander, national expert investigator&quot;; &quot;52 United States&quot; corrected to 50; footer version stamp unified across all pages. Birthday date left as-is (intentional). | Instinct (findings) + Kimi |
| 3.0 | 2026-12-05 | Warm hub redesign after Sean's review: hero name enlarged (~6rem), tagline now just &quot;Songwriter&quot; (no &quot;American singer-songwriter&quot;), warm road-story sub-copy restored, &quot;short version&quot; story teaser back, buttons grouped under warm headings (Watch / Listen / Follow / Say hello). | Sean Creighton (direction) + Kimi |
| 2.7 | 2026-12-05 | Performances page: stream platforms corrected to Instagram, Facebook, YouTube only (volume.com and sessionslive.com removed — both defunct). | Instinct (findings) + Kimi |
| 2.6 | 2026-12-05 | Biography: added pandemic-era credential — paid performances on SessionsLive and Volume, and volume.com's dedicated live sound engineer for three sessions. Historical mention, no links (platforms defunct). | Sean Creighton (content) + Kimi |
| 2.5 | 2026-12-05 | RedNote (xiaohongshu) button added to hub and Connect — Sean's China platform profile. | Sean Creighton (link) + Kimi |
| 2.4 | 2026-12-05 | Volume button removed and biography scrubbed (Sean reports volume.com is also out of business; only Instagram, Facebook, YouTube, TikTok remain as live platforms). | Sean Creighton (report) + Kimi |
| 2.3 | 2026-12-05 | Facebook button restored: Sean confirms the seancreighton22 profile is his public music page (songs and travel only). | Sean Creighton (clarification) + Kimi |
| 2.2 | 2026-12-05 | Instinct audit fixes: LANDR button removed (no public artist page exists); Facebook button removed (link is a personal profile, not a Page); sessionslive.com references scrubbed from Biography (service shut down 2022). | Kimi + Instinct (findings) |
| 2.1 | 2026-12-05 | Links corrected to Sean's verified list: Instagram/Facebook are @seancreighton22 (not songwriter handle); YouTube uses @seancreightonsongwriter; Volume button added to hub and Connect. | Sean Creighton (links) + Kimi |
| 2.0 | 2026-12-05 | Homepage rebuilt as one-stop hub: big one-tap grid for YouTube, Spotify, Apple Music, TikTok, Instagram, Facebook, Snapchat, Linktree, LANDR (placeholder link pending Sean's URL), email. Shorts-focused copy on the self-updating window. /home stub now redirects to /. | Sean Creighton (direction) + Kimi |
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
