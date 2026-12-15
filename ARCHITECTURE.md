# How torontorecoverystrategy.com works

## The big picture
The whole site is one page: `index.html`. There is no build step and no framework. GitHub Pages serves the files in this repo as they are, and the `CNAME` file points the domain torontorecoverystrategy.com at it (DNS is at Porkbun).

## Files
- `index.html`: the page. It holds the SEO tags, the design (CSS) and the small scripts (JavaScript).
- `toronto-skyline.png`: JoAnne's mint Toronto skyline with the CN Tower, shown at the bottom of the hero.
- `joanne-gomez-rn-toronto.jpg`: JoAnne's portrait, used on the page and in social share previews.
- `favicon*`, `apple-touch-icon.png`, `android-chrome-*`, `site.webmanifest`: browser and phone icons.
- `robots.txt` and `sitemap.xml`: tell search engines what to crawl.
- `joanne-gomez-rn-toronto.jpg.jpg`: an accidental duplicate of the portrait. Nothing uses it.

## Inside index.html, top to bottom
1. **Head**: title, description, Open Graph and Twitter tags, and one JSON-LD block (Person, ProRN Inc., Book, WebPage, Article, Breadcrumb, FAQ). The FAQ answers in the JSON-LD must match the visible answer panels word for word, so change both together.
2. **Fonts**: Google Fonts, one family only: Outfit, used for headings and text.
3. **CSS theme tokens** (`:root`): the "Mint" palette (white, two soft mint tints, deep green text, peach buttons and accents) and three body text sizes (`--text-heading`, `--text-body`, `--text-sm`). The hero headline and the menu brand name have their own larger sizes.
4. **Page sections**: menu, hero with the Toronto skyline image (`toronto-skyline.png`, mint on a transparent background) and a peach sun rising just right of the CN Tower, and a button to prorninc.com, About JoAnne, the mint book band, four Q&A sections (Burnout, Dining, Framework, Advocacy), Recovery Hub links, Medium posts, Connect, Contact form, footer.
5. **Scripts** at the bottom:
   - copyright year filled in from today's date
   - the open hamburger menu closes by itself if the visitor scrolls or taps outside it without picking a link
   - menu turns white once you scroll, plus the mobile menu toggle
   - the headline animation is CSS only: each word rises in one by one (turned off for people who set reduced motion)
   - fade-in on scroll (content stays visible if JavaScript is off or reduced motion is on)
   - the 170-character counter on the message box
   - the two latest Medium posts, pulled from the rss2json service
   - contact form sending through Web3Forms (the `access_key` field)

## Rules for edits
- Keep it to one file and simple changes.
- Page wording counts as AI-written: keep it in JoAnne's voice, with no banned words, no em dashes and no idioms.
- Every page must keep the footer with the dynamic copyright year.
- December 15, 2026: JoAnne's photo replaced with her black-blazer portrait on a white background (square crop). joanne-gomez-rn-toronto.jpg remade from it.
