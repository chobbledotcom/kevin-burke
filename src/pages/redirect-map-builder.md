---
title: "Redirect Map Builder for Website Moves | Free 301 Redirect Tool"
heading: "Redirect Map Builder"
description: "Moving to a new website or booking system? Paste your old and new URLs and this free tool matches them up and writes your 301 redirects for .htaccess, Nginx, Netlify or a CSV."
hide_related: true
---

<link rel="stylesheet" href="/assets/seo-tools.css">

When a hire business moves to a new website or booking system, the page addresses nearly always change. If the old addresses aren't redirected to the new ones, every link and every Google result that pointed at them leads to a dead end, and rankings built up over years can slip away. This tool matches your old pages to your new ones and writes the redirect list for you.

<div class="kb-tool" id="kb-rm-tool">
<div class="kb-row">
<div><label for="kb-rm-old">Old URLs, one per line</label><textarea id="kb-rm-old" class="kb-mono" rows="9" placeholder="/bouncy-castles.php&#10;/product/112/disco-dome-castle&#10;https://www.example.co.uk/contact-us.php"></textarea></div>
<div><label for="kb-rm-new">New URLs, one per line</label><textarea id="kb-rm-new" class="kb-mono" rows="9" placeholder="/bouncy-castles/&#10;/bouncy-castles/disco-dome/&#10;/contact/"></textarea></div>
</div>
<div class="kb-actions"><button type="button" id="kb-rm-go">Match URLs</button><button type="button" class="sec" id="kb-rm-eg">Try an example</button></div>
<div id="kb-rm-table"></div>
<div class="kb-row">
<div><label for="kb-rm-fmt">Output format</label><select id="kb-rm-fmt"><option value="htaccess">Apache .htaccess (most WordPress hosts)</option><option value="nginx">Nginx</option><option value="netlify">Netlify _redirects</option><option value="csv">CSV spreadsheet (for importing or sending to a developer)</option></select></div>
<div><label for="kb-rm-dom">New domain (only if your domain is changing)</label><input type="url" id="kb-rm-dom" placeholder="https://www.your-new-domain.co.uk"></div>
</div>
<div id="kb-rm-sum" aria-live="polite"></div>
<label for="kb-rm-out">Your redirects</label>
<textarea id="kb-rm-out" class="kb-mono" rows="10" readonly></textarea>
<div class="kb-actions"><button type="button" data-copy2="kb-rm-out">Copy</button><button type="button" class="sec" id="kb-rm-dl">Download</button></div>
</div>

<script src="/assets/seo-tools.js" defer></script>

## How to use it

1. **Get your old URLs.** Paste your old sitemap into the [sitemap to URL list tool](/sitemap-to-url-list/), or export the pages report from Google Search Console. Include old town pages, product pages and anything with links pointing at it.
2. **Get your new URLs** the same way, from the new site's sitemap or a list from your new provider.
3. **Press Match URLs.** The tool compares the words in each address, ignoring product numbers and endings like .php, and picks the closest new page. "Good match" rows are usually right; check every "Check this" row, and choose a page for anything marked "Choose".
4. **Copy or download the redirects** and add them to your new site, or send the CSV to whoever is building it.

Everything runs in your browser. Nothing you paste is sent anywhere.

## Rules worth sticking to

- **Use permanent (301) redirects.** Google recommends permanent redirects such as 301 or 308 when pages move.
- **Point each old page at its closest new page**, not your home page. Lots of redirects to the home page look like missing pages to Google.
- **Avoid chains.** Each old URL should go straight to its final page. The tool flattens chains for you.
- **Keep the redirects in place.** Google's advice is to keep them for as long as possible, and generally at least a year.

## Moving platform?

Read my [guide to switching your hire website without losing rankings](/hire-website-migration-guide/) for the full checklist, from what to ask a new provider to what to watch in the weeks after launch. If you'd rather hand it over, I spent four years at Booking Online (BCN) and work with hire websites on most platforms, so I know where the URLs and settings live. [Get in touch](/contact/) or ask for a [free website check](/free-website-check/).
