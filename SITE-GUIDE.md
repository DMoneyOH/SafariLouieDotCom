# Safari Louie site guide (for maintainers)

Follow these rules every time you add or edit a page. They describe how the site already works.
Do not redesign it.

## Start here for maintainers

**Who does what (from 2026-12-01).**

- **Muse** does the routine upkeep: adding Louie's new Facebook posts as tours, and small fixes
  the owner asks for.
- **Maeve-main or Max** reviews Muse's work after each "Safari Louie" email that reports new posts
  (see "Review after Muse's updates"), and runs a full site check (see "Site check") when the owner
  asks for one.
- **The owner (the Director)** previews every change from anyone other than Muse and decides what
  goes live.

**How a change goes live: Muse.** The owner allowed Muse to publish directly (2026-12-01).

1. Commit straight to `main`. No branch, no pull request and no merge go from the owner are needed.
   `main` is the live site, so check every page you touched (step 15 of the checklist) before you
   push.
2. Add a dated entry to `CHANGES.md` in the same push: what changed and why.
3. Send the owner an email with "Safari Louie" in the subject that says which posts or fixes went
   live. That email starts the review.

**How a change goes live: everyone else.**

1. Make the change on a new branch, never on `main`.
2. Add a dated entry to `CHANGES.md`: what changed and why.
3. Open a pull request (PR) on GitHub for the branch.
4. The owner previews it. Nothing merges until he says so, in the form "merge commit PR N". Merge
   that PR with a merge commit (not squash, not rebase). GitHub Pages then publishes `main`.
   Exception: a fix made during a review after Muse's updates goes straight to `main` (see
   "Review after Muse's updates").

**The rules people trip on most.** Each one has a full section below.

- Existing tours are finished. Do not re-word, re-format or re-pick their photos (see "Read this
  first").
- Every photo comes from Louie's own Facebook post for that tour. No people in photos (see
  "Photos").
- Louie's own photos carry no credit line. Anyone else's photo carries a visible credit (see
  "Photos" and "Voice, credits, captions and the sitemap").
- No family first names anywhere on the site (see "Names and personal details").
- Tour text is Louie's words, fixed for grammar and spelling only (see "Voice, credits, captions
  and the sitemap").
- Facebook is read-only and slow: one test load, then 90 seconds or more between loads, and stop
  at any block page (see "Reading Louie's Facebook page").
- A tour that names a zoo goes under that zoo (see "Zoo categories").
- Lewis & Clark are at the Columbus Zoo, the species count reads "over 1,000", and the About
  section wording is approved as it is (see "Fixed facts and approved wording").

## Read this first: existing tours are finished

1. **Every tour page on the site today is finished.** The older tours were converted to the
   current format on 2026-11-28. Do not convert, rework, re-format or re-word any existing tour
   page. Leave each one as it is.
2. **Every tour has a tour summary.** The last one, `bear-ridge-and-sea-otter-coast`, got its
   summary and Louie's full post text on 2026-11-29, at the owner's request.
3. **Fiona the Hippo is done.** The owner's changes to it are made. Leave it as it is.
4. **Photo credits were checked on 2026-11-28.** Do not change an existing credit unless you have
   verified the real owner, as "Voice, credits, captions and the sitemap" describes.
5. **The one change you make to an existing tour page** is the older/newer links on the tours
   next to a new tour (see "Wayfinding links"). Change anything else on an existing page only
   when the owner asks for that change.
6. **Every new tour from now on uses the current format**, with all the design rules in this
   guide: the tour page template, the tour summary as a lead paragraph, photos shown whole with
   captions below, the share-preview tags, the wayfinding links, and the credit and first-person
   rules. Follow "Checklist: adding a new tour" below, step by step.
7. **The four-photo rule is applied to every existing tour.** On 2026-11-28, at the owner's
   request, every photo tour was given up to four of Louie's photos from its own post, picked by
   "Photos per tour: up to four" below. Do not re-pick or redo them. Every new tour follows the
   same rule. The one exception is `earth-day-with-lewis-the-tiger`, a video post, which shows
   Louie's reel instead of photos (see "Video posts").
8. **The Facebook import is complete.** Every tour-style post on the Safari Louie Facebook page
   through 2025 is on the site (157 tours as of 2026-11-30). The batch-by-batch record is at the
   end of this guide. From now on, each new post becomes a tour through "Checklist: adding a new
   tour".

## Names and personal details

- **No family first names on the site.** Write "my mom", "my uncle" or "my family", never a
  relative's first name, in tour text, captions, `alt` text and credits. When Louie's post names
  a relative, drop the name and keep the relationship.
- Friends, coworkers and pets may be named as Louie names them, for example Tyler in
  "Tyler's Request" and his dog Mandy in "My Beautiful Mandy".
- Louie's own name is fine everywhere.
- The About section says Louie is autistic. The owner decided to include it and approved the
  wording. Do not add other health or personal details.

## Reading Louie's Facebook page

Facebook temporarily blocked the page reader on 2026-11-29 for loading too fast. Every visit
follows these rules:

- **Read only.** Never post, comment, react, share, message, follow or change any setting.
- **One test load first.** Load one page and check that it shows normally before you load more.
- **Then go slowly:** at least 90 seconds between page loads, every time.
- **Stop at once** on any block page, checkpoint, "you're temporarily blocked" notice or
  unexpected login wall. Do not retry. Tell the owner, and wait for him before going back.

## Filing a tour: titles and zoo categories

### Titles

- A post with a "Photo Tours #N" title keeps it. A post without one takes a short page title from
  Louie's own words, and its `where` line has no tour number.
- **No two tours share a title.** When the words repeat a yearly post (Christmas), add the year,
  for example "Merry Christmas 2023".
- Before adding a post, check it is not already on the site: search the tour pages for its
  Facebook link and its opening words. For example, the post that starts "From my return from the
  South" is already `international-tiger-day`.
- A throwback post keeps its Facebook date and is filed under the zoo it names.
- A post may offer only a smaller copy of a photo (about 1440 pixels wide). Use it as it is, and
  give `og:image:width` and `og:image:height` the lead photo's real size.
- A one-sentence post becomes the tour summary, and the body keeps only the extra photos and the
  Facebook line (see "The tour summary").

### Zoo categories

The zoo filter on the home page has seven zoos plus "Field notes & more". The zoo keys and names
are in "The zoo name" below.

- **A tour whose own post names one of the seven zoos goes under that zoo**, never under "Field
  notes & more" (the owner's rule, 2026-11-30). So does a post that names an area only one zoo
  has (Asia Quest is at the Columbus Zoo). Its `where` line starts with the zoo name as a link,
  its `alt` text names the zoo, and its home `blogPost` headline is the title, a dash and the zoo.
- **"Field notes & more"** (`data-zoo="more"`) keeps posts that name no zoo, year-in-review posts
  that list several zoos, and zoos without their own filter (Toledo, Cleveland, The Wilds,
  Detroit and others). For those zoos the `where` line is plain text, for example
  `Toledo Zoo &amp; Aquarium · Photo Tour #4`.
- **When the post names no zoo and its photos' labels do not settle it, do not guess:** the
  `where` line is `field notes`, the card uses `data-zoo="more"`, the `alt` text has no place
  ("Louie's photo of a Capybara"), and the home `blogPost` headline is the title alone.
- **Adding a zoo to the filter.** Akron Zoo and Indianapolis Zoo were added this way on
  2026-11-30. Add the new zoo everywhere in one change:
  1. the `<option>` in the zoo filter, with its count;
  2. the `ZOO_LABELS` entry in the home page script;
  3. a `zoo-card` in "Where should the safari go?";
  4. the table in "The zoo name" and the `data-zoo` list in "Home page patterns" (this guide);
  5. the moved tours' `data-zoo`, `where` line link, `alt` text and `blogPost` headline.
  Then fix the counts on "All tours", the zoos the tours left and "Field notes & more".
- **Every count in the filter matches the cards.** When a tour is added or moves, update "All
  tours (N)" and each zoo's count in the same change.

## Fixed facts and approved wording

- **Lewis & Clark, the Amur tiger brothers, are at the Columbus Zoo and Aquarium.** They arrived
  in January 2026 (Louie's Asia Quest at 20 post), and every Lewis or Clark photo and tour on the
  site is from Columbus. Never label them, the Lewis hero or the Lewis & Clark feature as
  Cincinnati (corrected 2026-11-30 at the owner's request).
- **The species count reads "over 1,000"** everywhere the site speaks for itself: the header
  strip, the hero, the About Louie strip, the About section, the Lewis & Clark feature and the
  home page JSON-LD. Louie's own tour posts keep the numbers he wrote at the time ("850
  species", "1,500 species", "over 1,200 species"). Do not change those.
- **The About section wording was approved by the owner on 2026-11-30.** Do not re-word, reorder
  or add to it without his request. That includes the lede "the eye behind the lens", the
  paragraph about Louie being autistic, and the iPhone paragraph.
- The tour pages' header strip shows no tour or species counts (see "The tour page header").

## Site check

There is no site-check script in this repo. A site check is a review run by Maeve-main or Max,
only when the owner asks for one. It covers:

- every link and photo on the home page and the tour pages works, with no missing files;
- the older/newer chain reaches every tour once, in home-page order;
- every tour page's header block matches the others, and its main nav is a plain `<nav>` with
  "Photo Tours" first;
- every tour page has its share-preview tags once each, with the right image address and size;
- every JSON-LD block is valid, and the `blogPost` list, `ItemList` and `sitemap.xml` each list
  every tour once;
- the zoo filter counts match the cards, and each tour sits under the right zoo;
- no photo is pasted in as base64, and no photo shows a person;
- credits: Louie's own photos carry none, and every other photo carries a visible one;
- no family first names, and the fixed facts above are still true.

Maintainers do not need to run one. Do the page check in step 15 of the checklist instead.

## Review after Muse's updates

When an email with "Safari Louie" in the subject says new posts or fixes went live, Maeve-main or
Max reviews every commit on `main` since the last review against this guide: code, design,
format, photos, names, wording and the site-check list above. The email only starts the review.
The commits on `main` are what gets checked.

- **Anything broken is fixed straight on `main`**, with a `CHANGES.md` entry.
- **The updated `SITE-GUIDE.md` and `CHANGES.md` are pushed to the repo in the same push as every
  fix**, so Muse always reads the current rules from `main`.
- **Every fix also adds a rule to this guide**, saying plainly how to avoid that mistake next
  time. Add it to the section it belongs to, and to "The rules people trip on most" when it is
  likely to happen again.
- The owner is told what was broken and which rule was added.

## Folder layout

```
index.html                    home page: hero, tour cards, By Zoo, Lewis & Clark, About
tours/<tour-slug>/index.html  one page per photo tour
assets/theme.css              shared colours, fonts and header style for the tour pages
assets/images/                every photo on the site
sitemap.xml, robots.txt       search-engine files
CHANGES.md                    change log
```

`<tour-slug>` is the tour title in lowercase, punctuation dropped, words joined by hyphens. For
example, "Fiona the Hippo" is `fiona-the-hippo` and "Tyler's Request" starts `tylers-request`. The slug is the folder name, the home card's `id` and
the start of the photo's file name.

## Photos

- **Photo source rule (most important).** Every photo on this site must come from one of
  Louie's own Facebook posts on the Safari Louie page. A tour's photos come from that tour's
  own post (the post its Facebook line links to).
  - Do not use photos from zoo websites, news sites, stock photo sites (such as Pexels), Flickr,
    search results, other social accounts, or AI image generators.
  - Do not use a "better looking" photo of the same animal from anywhere else, even with a credit.
  - The only exception is when the site owner asks in so many words for a specific other photo.
  - If the post has no suitable photo for a spot, leave that spot without a photo. Never fill it
    from another source.
  - Louie does not caption or watermark every photo he takes. A photo with no label or mark still
    counts as his when it is in his post.
  - If Louie's post itself includes a photo he did not take (for example, he shares a zoo's
    photo or says someone else took it), the site may use it, with a credit naming the real
    owner as described under "Voice, credits, captions and the sitemap".
  - Louie's own photos carry no credit line on the site.
- **Never put a photo inside the HTML as base64** (`src="data:image/..."`). Every photo is a
  separate file in `assets/images/`.
- Save the photo as JPEG (`.jpg`) or WebP (`.webp`).
- Name it after the tour: `<tour-slug>.jpg` for the tour's lead photo, then
  `<tour-slug>-2.jpg`, `<tour-slug>-3.jpg` and `<tour-slug>-4.jpg` in the order they are picked.
- The home card and the share preview use the lead photo, `<tour-slug>.jpg`. Do not save a
  separate card or share copy.
- **Photo size, in the owner's words: "use largest copy for clarity, but size appropriately for
  site".** Always take the largest copy the post offers. Then resize it to about 1600 pixels on
  the long edge and save it as JPEG at about quality 85. Never enlarge a photo that is already
  smaller than that. Use the untouched file as Facebook serves it, and never save a smaller
  re-encoded copy of it.
- **Where the photo comes from.** Take each photo from the post's own photo viewer: open the
  photo and use the image the viewer shows. Never take "the largest image on the page", because
  that can pick up a photo from outside the post. Check every saved photo by eye against the post
  before it goes on the site.
- **The best version wins.** When the same photo exists at a larger size in another of Louie's
  posts, or in his saved originals, use the largest one, resized as above.
- **No people in photos.** Leave out any photo that shows a person, including a keeper's hand or
  a visitor behind the glass. Use another photo from the same post instead. If none is left, the
  tour has one photo fewer. The only exceptions are photos the owner has approved by name (the
  2006 Cincinnati collage of Louie as a child) and drawings in a credited third-party image.
- **Third-party images carry a visible credit.** A photo or drawing Louie did not make gets a
  `<p class="credit">` line under it (for example "Photo credit: my uncle" or "Image: North
  Carolina Zoo"), and its `alt` text never says "Louie's photo".
- Home-page photos that belong to no tour start with `home-`, for example `home-hero-lewis.jpg`.
- The home-page photos are checked (2026-11-30). `home-hero-redpanda.jpg` is the untouched
  2048-pixel file Facebook serves for the photo in the Asia Quest at 20 post; keep it as it is.
  The three Lewis images (`home-hero-lewis.jpg`, `home-hero-lewis-small.jpg`, `home-lewis.jpg`)
  are crops of one moment from Louie's Earth Day reel. No still photo of that moment was found
  in his posts or saved originals, so leave them as they are.
- The Lewis images are from the Columbus Zoo (see "Fixed facts and approved wording").
- Use lowercase letters, digits and hyphens only. No spaces. The site is case-sensitive, so
  `Fiona.JPG` and `fiona.jpg` are different files.
- Keep `alt` text on every photo, describing what the photo shows.

How to reference a photo depends on which page it is on:

| Page | Write the path like this |
| --- | --- |
| Home page (`index.html`) | `<img src="assets/images/fiona-the-hippo.jpg" alt="..." loading="lazy" />` |
| Tour page (`tours/fiona-the-hippo/index.html`) | `<img src="../../assets/images/fiona-the-hippo.jpg" alt="..." />` |

The tour page needs `../../` because it sits two folders down, the same way it links
`../../assets/theme.css`.

### How photos are shown

Louie's photos are the heart of the site, and they are shown whole. Many of them have his species
label burned in at the bottom left and his Safari Louie tiger mark at the bottom right, so a crop
that cuts a photo's edge can cut his name off it.

- **Never crop a photo so that his species label or tiger mark is cut off.** Do not add
  `object-fit: cover`, a fixed `aspect-ratio` or a fixed height to a tour-page photo.
- **Tour-page photos keep their own shape**, tall or wide. `figure.photo` in `assets/theme.css`
  already does this. Use `<figure class="photo">` and do not write a size on the `<img>`.
- **Home cards use a 16:9 frame, centred.** `.polaroid img` already does this. If a photo is
  tall, add an `object-position` to that card's `<img>` so the animal's face shows, for example
  `style="object-position:50% 75%"`. The second number is how far down the photo the frame sits.
  The Earth Day card (`earth-day-with-lewis-the-tiger`) is the one card that needs it today.
- **Captions sit below the photo, never over it.** Put the text in the `<figcaption>` and keep
  it short.
- **Use the full-size photo** from Louie's phone or his Facebook post, not a small thumbnail.
  A small photo shows at its real size, so a 240-pixel-wide photo looks small on the page.

### Photos per tour: up to four

Each tour page shows **up to four** of Louie's photos, all from that tour's own Facebook post,
then sends the reader to the post for the rest. Show fewer when the post has fewer suitable
photos. Never show more than four.

**Picking the photos**

1. Go through the post's photos in the order Louie posted them.
2. Take the photos that carry his species label or his tiger mark, **one per species**. Skip a
   second photo of a species already picked.
3. Only if fewer than four are picked, fill the set with his unlabelled animal photos, in post
   order.
4. At most **one** photo of a sign, entrance or building, and only to fill the set.
5. Never use a photo of a person, a family photo, or a photo from another post or album.

**The lead photo** is the first labelled animal photo, not the sign. It is the large photo under
the tour summary, the home card photo, the share-preview image (`og:image` and `twitter:image`)
and the `image` in the JSON-LD. If the post has no labelled animal, the lead is the first
suitable animal photo.

**Placing the other photos**

- Put each extra photo right after the first body paragraph that names its species.
- If no paragraph names it, put it just above the Facebook line.
- Use `<figure class="photo tilt-l">` and `tilt-r` in turn, and give each extra photo's `<img>`
  `loading="lazy"`. The lead photo has no `loading` attribute.

**Captions and `alt` text**

- The caption is the short species name from Louie's label, spelled correctly, for example
  "Southern Sea Otter". For an unlabelled photo, write a short plain description.
- The `alt` text starts "Louie's photo of" and says what the photo shows and where, for
  example "Louie's photo of a Red Panda, Akron Zoo".

**The Facebook line** says how many photos the post has, so readers know there is more:
`<p class="on-fb">I posted this on Facebook — <a href="<post address>" target="_blank"
rel="noopener">see all 20 photos there →</a></p>`. Use the post's real photo count. A tour
whose wording differs (for example "This tour lives on Facebook —") keeps its own wording before
the link; only the link text changes.

### Video posts

When a tour's Facebook post is a video (a reel), its page mimics a photo tour: the same template,
summary and wording rules. The video takes the place of the photos.

- Embed Louie's Facebook video with Facebook's own embed player. Do not download or re-host the
  video.
- The home card and the share preview use a still from his post. If the post has no still, the
  owner picks one.

- Put the player where the lead photo would go, in this shape (copy it from
  `tours/earth-day-with-lewis-the-tiger/index.html` and change the reel address, the `title` and
  the caption):
  `<figure class="photo video">`, then a `<div>` with a 16:9 shape, holding Facebook's `<iframe>`
  from
  `https://www.facebook.com/plugins/video.php?href=<the post's video address, URL-encoded>&show_text=false&width=560&height=315`,
  then the `<figcaption>`. The iframe's `title` describes the video the way `alt` text describes
  a photo.
- Match the frame to the video's real shape. Louie's Earth Day reel is wide (landscape), so it
  uses 16:9. For an upright video, use a 9:16 shape, 320 px wide at most and centred, with
  `width=320&height=568` in the address. Play the video before you choose: a reel is not
  always upright.
- The Facebook line says "I posted this reel on Facebook" and links to the post.
- Check the page at phone width: the video must play inside the page.

`earth-day-with-lewis-the-tiger` is the first video post in this format (2026-11-28).

## Tour page template

Copy a tour page that already has a `<p class="tour-summary">` (the current format, for example
`tours/kilimanjaro-safaris/index.html`) and change its content. Keep this structure:

1. `<head>`: title `<Tour title> | Safari Louie`, meta description, canonical and `og:` tags with
   the tour's own URL, the share-preview image tags (see "Share previews" below), the `Article`
   JSON-LD, the Google Fonts link, and `<link rel="stylesheet" href="../../assets/theme.css" />`.
2. `<header class="top">`: the same header as the home page, copied unchanged from an existing
   tour page (see "The tour page header" below).
3. `<main>`, in this order: `<p class="date">` with a `<time>`, `<h1>` title, `<p class="where">`
   with the zoo and tour number, `<p class="tour-summary">` (a short first-person summary), the
   main photo in `<figure class="photo">` with a handwritten `<figcaption>`, then
   `<div class="tour-body">` with the post text.
4. Extra photos inside the body use `<figure class="photo tilt-l">` or `tilt-r`. Put a
   `<p class="credit">` under any photo that is not Louie's.
5. End the body with `<p class="on-fb">` linking the original Facebook post, in the first
   person: `<p class="on-fb">I posted this on Facebook — <a href="<post address>" target="_blank"
   rel="noopener">see all N photos there →</a></p>`, where N is the post's real photo count
   (see "Photos per tour: up to four"). After the body,
   put the older/newer links (`<nav class="tour-nav">`), then `<p class="back">` linking back
   to all tours. See "Wayfinding links" below.
6. The same `<footer>` as every other tour page.

### The tour page header

Every tour page opens with the same header as the home page, and it must keep matching it: the
gold strip ("Zoo & aquarium photo tours", Facebook, About Louie), then Louie's logo badge, the
"Safari Louie / Animal Photos" wordmark and the main nav (Photo Tours, By Zoo, Lewis & Clark,
About Louie).

- Copy the whole `<header class="top">` block from an existing tour page. Every tour page has
  the same block, character for character. Do not change it for one tour.
- Its links use the site's full address, for example
  `https://dmoneyoh.github.io/SafariLouieDotCom/#by-zoo`. The logo is
  `../../assets/images/home-logo.jpg`.
- The main nav is a plain `<nav>` (no class), and "Photo Tours" is its first link. A site check
  looks for exactly that (see "Site check").
- The style lives in the `header.top` rules in `assets/theme.css`, copied from the home page's
  own header style in `index.html`. Never restyle the header inline in a page.
- If the home page header changes (its strip, logo, wordmark or nav links), change the tour
  header in the same change: the `header.top` rules in `assets/theme.css` and the block on every
  tour page.
- The home page's photo hero is not part of the header. Tour pages have no hero.
- The tour strip leaves out the home page's tour and species counts, because those numbers change
  with every new tour.
- The style for the phone menu, the strip links and anything else the two headers share is the
  same in both files: change it in `assets/theme.css` and in the home page's own style together.

#### The phone menu

The home page and every tour page have the same phone menu. Keep it whenever you copy or edit a
header.

- At 720 pixels wide and below, the main nav folds away behind a Menu button on the right
  of the wordmark. Tapping the button opens the four links as a list under it. Tapping it again,
  tapping a link or pressing Escape closes the list. Wider than 720 pixels, the nav shows as
  usual and the button is hidden.
- In the header block, the button sits directly before the main `<nav>`, and a short
  `<script>` sits directly after it. Keep all three together and in that order: the script
  finds the button and the nav by their place next to it.
- The button reads "Menu" on screens 400 pixels wide and wider. On narrower screens it shows only
  the three-line icon, and screen readers still hear "Menu".
- If the script does not run, the button stays hidden and the nav shows its links as before.
- The menu style lives in the "Phone menu" rules. The same rules are in `assets/theme.css` and in
  the home page's own style in `index.html`. Change both together.

### The tour summary

Every tour opens with a `<p class="tour-summary">` lead, directly under the `where` line.

**Content format**

- One to three sentences, first person ("I"), in the voice of the Facebook post.
- Build it from Louie's own words and facts in that post, often its opening sentence or two. Do
  not add facts the post does not have, and do not write marketing copy. Example: "Wolf Woods is
  surprisingly the least-visited area in the zoo, so come along and I'll tell you about it,
  starting at the sign."
- Say where I am and what I saw: the zoo, the area, and the animals or moments worth the visit.
  It is the hook, so keep it short.
- **The first body paragraph must not repeat or restate it.** The body picks up where the summary
  stops. If the summary is the post's opening sentence, move that sentence up out of the body
  rather than copying it. If the whole post is one sentence, the summary holds it and the body
  keeps only the Facebook line.
- The page's meta description, `og:description` and the `Article` JSON-LD `description` all
  carry the same text as the summary. Avoid the Glacier Run pattern, where the summary and the first body paragraph both open
  "Glacier Run at Louisville Zoo…".
- Plain text only: no links, photo credits or build notes.

**Design format**

- Bitter, 1.2rem (1.08rem on screens 480px wide or less), weight 500, line height 1.55, in the
  cream text colour.
- A 3px gold line (`var(--gold)`) on the left, 14px padding, 14px above and 20px below.
- The style lives in one rule in `assets/theme.css`. Never restyle it inline in a page. To change
  how every summary looks, change that one rule.

## Wayfinding links

Every tour page carries these links, so a visitor can move between tours without going back to
the top of the home page.

| Link | Where it is | Write it like this |
| --- | --- | --- |
| Header "Photo Tours" | `<header class="top">` | `<a href="https://dmoneyoh.github.io/SafariLouieDotCom/#tours">Photo Tours</a>` |
| Zoo name | inside `<p class="where">` | `<a href="../../?zoo=<zoo key>#tours"><zoo name></a>`, then the rest of the line as text |
| Older and newer tours | directly above `<p class="back">` | see below |
| "All photo tours" | `<p class="back">` | `<a href="https://dmoneyoh.github.io/SafariLouieDotCom/#tours">&larr; All photo tours</a>` |

`#tours` is the tour grid on the home page, below the hero.

### The zoo name

Link the zoo name only when the tour's home card has a real zoo as its `data-zoo`, and only when
the `where` line starts with that zoo's name. The home page reads `?zoo=` from the address and
shows that zoo's tours.

| `data-zoo` | Zoo name as written in the `where` line |
| --- | --- |
| `columbus` | `Columbus Zoo &amp; Aquarium` |
| `cincinnati` | `Cincinnati Zoo &amp; Botanical Garden` |
| `louisville` | `Louisville Zoo` |
| `disney` | `Disney&#x27;s Animal Kingdom` |
| `newport` | `Newport Aquarium` |
| `akron` | `Akron Zoo` |
| `indianapolis` | `Indianapolis Zoo` |

Example: `<p class="where"><a href="../../?zoo=columbus#tours">Columbus Zoo &amp; Aquarium</a> · Photo Tour #6</p>`.

Leave the `where` line as plain text when the card's `data-zoo` is `more` (Toledo, Detroit, The
Wilds, field notes and other places), or when the line does not start with the zoo's name (for
example "Newport, Kentucky").

### Older and newer tours

The tours form one chain in the same order as the home page grid, newest first. That order
follows each tour's date (the `<time datetime>` on the page). When two tours share a date, the
home page grid decides which comes first.

A tour in the middle of the chain carries both links:

```html
<nav class="tour-nav" aria-label="Older and newer tours"><a href="../<older tour slug>/">&larr; Older tour</a> &middot; <a href="../<newer tour slug>/">Newer tour &rarr;</a></nav>
```

The newest tour has only the older link, and the oldest tour has only the newer link. Leave out
the `&middot;` when there is only one link:

```html
<nav class="tour-nav" aria-label="Older and newer tours"><a href="../<older tour slug>/">&larr; Older tour</a></nav>
```

The style lives in `.tour-nav` in `assets/theme.css`. Do not restyle it in a page.

### When you add a tour

Adding a tour changes the links on its neighbours. This is the one change you make to an existing
tour page when you add a new one.

**A new newest tour** (the usual case, its card goes first on the home page):

1. The new tour gets only the older link, pointing at the tour that was newest before it.
2. On that previous newest tour, add the newer link pointing at the new tour, with the
   `&middot;` between the two links.

**A tour that goes between two existing tours** (a backfill of an older post, placed in the home
grid by its date):

1. The new tour gets both links: older to the tour just below its card in the home grid, newer
   to the tour just above it.
2. On the tour just above it (the newer neighbour), change the older link to the new tour.
3. On the tour just below it (the older neighbour), change the newer link to the new tour.

Then check: following "Older tour" from the newest tour reaches every tour once, in home-page
order, and ends at the oldest tour.

## Home page patterns

- Each tour has one card: `<article id="<tour-slug>" class="tour" data-zoo="...">` holding
  `<a class="tour-link" href="tours/<tour-slug>/">`, a `polaroid` photo with a `hand` caption, and a
  `tour-body` with date, zoo and tour number, `<h3>` title, summary and "Read the full tour".
- The `hand` caption on the card describes the card's own photo, which is the tour's lead photo.
  Name the animal in the photo, in lower case except proper names, and add where it is when that
  helps, for example "a gray fox in Wolf Woods" or "a pygmy hippo, up close". Only say what the
  photo and its label show: never name an animal, a sign or a building that is not in the photo.
  When you change a tour's lead photo, rewrite its card's `hand` caption in the same change.
- The card's `summary` is the same text as the tour page's `<p class="tour-summary">`, in the
  first person, and the tour's `blogPost` `"description"` in the JSON-LD matches it.
- `data-zoo` is one of `columbus`, `cincinnati`, `louisville`, `newport`, `disney`, `akron`,
  `indianapolis` or `more`.
- The newest tour card goes first.
- The hero slides at the top use the `home-hero-*` photos. When a hero photo changes, rewrite that
  slide's title, text and dot label so they describe the new photo.
- When you add a tour, also add it in three more places, copying the shape of the entries already
  there: the `blogPost` list and the `ItemList` (raise `numberOfItems` by one) in the JSON-LD near
  the top of `index.html`, and a `<url>` line for `tours/<tour-slug>/` in `sitemap.xml`. Then
  update the older/newer links on its neighbouring tours (see "Wayfinding links").
- The `"image"` in each `blogPost` entry is the same full URL as that tour page's `og:image`.

## Share previews (Facebook and other sites)

When someone shares a page on Facebook, Facebook reads tags in the page's `<head>` to build the
preview card: the title, the description and a photo. Without the photo tags the card has no
picture.

**Every tour page carries each of these tags exactly once**, in the `<head>`, next to the other
`og:` tags:

| Tag | What goes in it |
| --- | --- |
| `og:type` | `article` |
| `og:title` | the same text as the page's `<title>` |
| `og:description` | the same text as the page's meta description |
| `og:url` | the tour's full address, the same as the canonical link |
| `og:image` | the full address of the tour's lead photo (the first `<figure class="photo">`) |
| `og:image:width`, `og:image:height` | that photo's real size in pixels |
| `og:image:alt` | the same text as that photo's `alt` |
| `twitter:card` | `summary_large_image` |
| `twitter:image` | the same address as `og:image` |

Copy this block and change the parts in angle brackets. Keep the page's other tags, such as
`article:published_time` and `article:author`, where they are:

```html
<meta property="og:type" content="article" />
<meta property="og:title" content="<Tour title> | Safari Louie" />
<meta property="og:description" content="<the meta description>" />
<meta property="og:url" content="https://dmoneyoh.github.io/SafariLouieDotCom/tours/<tour-slug>/" />
<meta property="og:image" content="https://dmoneyoh.github.io/SafariLouieDotCom/assets/images/<tour-slug>.jpg" />
<meta property="og:image:width" content="<width in pixels>" />
<meta property="og:image:height" content="<height in pixels>" />
<meta property="og:image:alt" content="<the main photo's alt text>" />
<meta property="og:site_name" content="Safari Louie" />
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:image" content="https://dmoneyoh.github.io/SafariLouieDotCom/assets/images/<tour-slug>.jpg" />
```

Rules for the image address:

- Write the **full** address starting `https://`, never `../../assets/...`. Share previews
  need the full address.
- Match the file name exactly, including `.jpg` or `.webp` and lowercase letters. A wrong letter
  means no picture on Facebook.
- Facebook needs a photo at least 200 pixels wide **and** 200 pixels tall, and works best at
  1200 x 630 or larger. Every tour's lead photo today is at least 960 pixels wide. If a new
  tour's best lead is smaller than 200 x 200, pick another photo from the post as the lead; do
  not enlarge a photo or save a separate share copy.

The home page uses `assets/images/home-hero-lewis.jpg`, the Lewis photo that opens the hero, for
its `og:image` and `twitter:image`. Keep those pointing at a real file in `assets/images/`.

## Voice, credits, captions and the sitemap

- **The editing standard, in the owner's words:** write the posts so they are "grammatically and
  punctually correct, but keeping Louie's voice". Fix grammar, punctuation, casing, spacing and
  misspellings, and remove stray hashtags and Facebook clutter (such as "pictured in this post").
  Keep his voice, his facts and his phrasing, including "&", "lol", "!!" and his emoji. Where a
  phrase is garbled, use the most likely reading in his voice. If it really has two readings,
  leave it as it is. Do not add facts or descriptions, and do not write marketing copy.
- **Voice, in the owner's words: "only the tour posts need first person, all other site can be
  third person".** The tour posts (a tour page's own text: the summary, the post text and the
  Facebook line) are in Louie's first person: "I", never "Louie". Everything else on the site may be in the third
  person, including the home page About section, the Lewis & Clark feature, the footer and the
  copy around the tour cards. Do not rewrite existing text to change its person.
- **Louie's own photos carry no credit line on tour pages.** The one place "Photo by Louie"
  appears is the home page hero, under each hero photo. Never add "Photo by Louie" to a photo
  that is not his.
- A credit names the real photographer or owner of the photo. A zoo's photo says, for example,
  "Photo: Columbus Zoo and Aquarium"; Louie's uncle's photos say "Photo credit: my uncle".
- **Every photo not clearly Louie's gets a discovered, verified credit.** If a photo is not
  specifically attributed to Louie, or Louie says it was taken by someone else or came from
  somewhere else, find out who took it, verify it, and put that credit on the site under the
  photo. Do not publish the photo with a guessed or default credit.
  - Discover: look at the photo file's own details (many files name their photographer), any
    watermark, and where Louie got it.
  - Verify: find the same photo on its owner's own site or account. A watermark names the owner:
    a "©" mark in the corner belongs to that photographer, not to the zoo where the photo was
    taken. Never credit a zoo for a photo you have not seen on that zoo's own site or in its own
    files.
  - Credit: name the photographer when one is known, and the zoo or site that published it, for
    example "Gorilla photo: Amanda Carberry, Columbus Zoo and Aquarium."
  - If the owner cannot be verified, say so to the site owner before publishing.
- A borrowed photo needs the owner's permission, not only a credit. Under the photo source rule
  (see "Photos"), only photos that appear in Louie's own Facebook posts are used.
- Captions and credits are visitor copy. Never put design or build notes in them, such as "clean
  original", "no watermark" or "alternate hero".
- `sitemap.xml` lists only real pages: the home page and one `<url>` per tour page. Never add
  `?page=` URLs or other filter or paging addresses.

## Checklist: adding a new tour

Muse commits straight to `main`; everyone else works on a new branch (see "Start here for
maintainers"). Then, in order:

1. **Slug.** Make the slug from the tour title (see "Folder layout").
2. **Photos.** Pick up to four photos from the tour's own post, by "Photos per tour: up to
   four". Save each from the largest copy the post offers, resized to about 1600 pixels on the
   long edge (see "Photos"), in `assets/images/` as `<tour-slug>.jpg` (the lead),
   `<tour-slug>-2.jpg`, `-3` and `-4`. Never paste a photo as base64. For a video post, see
   "Video posts".
3. **Page.** Copy a current tour page (one with a `<p class="tour-summary">`, for example
   `tours/kilimanjaro-safaris/index.html`) to `tours/<tour-slug>/index.html`. Follow "Tour page
   template" for the order of the parts.
4. **Date.** Set the `<time datetime>`, the date text, `article:published_time` and the JSON-LD
   `datePublished` to the post's date.
5. **Where line.** Write the zoo and tour number. If the zoo is one of the seven in "The zoo
   name", link the zoo name (see "Wayfinding links").
6. **Summary.** Write the `<p class="tour-summary">` from the post's own words: one to three
   first-person sentences (see "The tour summary"). Put the same text in the meta description,
   `og:description` and the JSON-LD `description`.
7. **Post text.** Put Louie's post in `<div class="tour-body">`, edited to the standard in
   "Voice, credits, captions and the sitemap", in the first person. The first paragraph must not repeat
   the summary.
8. **Photos on the page.** Put the lead photo in `<figure class="photo">` under the summary, and
   each extra photo after the first paragraph that names its species (otherwise above the
   Facebook line), with `loading="lazy"`. Give each a short caption in the `<figcaption>`, below
   the photo, and `alt` text starting "Louie's photo of". Write no size or crop on the `<img>`.
9. **Credits.** Put a `<p class="credit">` under any photo that is not Louie's, naming the real
   owner, discovered and verified as "Voice, credits, captions and the sitemap" describes.
   Louie's own photos get no credit line.
10. **Facebook line.** End the body with `<p class="on-fb">I posted this on Facebook — …</p>`,
    its link reading "see all N photos there →" with the post's real photo count.
11. **Share previews.** Fill in the share-preview tags once each (see "Share previews"), with the
    main photo's full address and real size.
12. **Wayfinding.** Add the older/newer links to the new page, and update them on the
    neighbouring tours (see "When you add a tour").
13. **Home page.** Add the tour card (newest first, or by date for a backfill), with the tour
    summary as its card text, the `blogPost` entry and the `ItemList` entry. Raise `numberOfItems` and every tour count the home page
    shows, for example "All tours (157)" and that zoo's count in the filter.
14. **Sitemap.** Add a `<url>` for `tours/<tour-slug>/` in `sitemap.xml`.
15. **Check.** Open the new page and the home page in a browser. Every link and photo works,
    the summary sits under the `where` line, the photo is whole, "Older tour" and "Newer tour" go
    to the right pages, and the new tour shows under the right zoo in the filter. This page check
    is yours. A full site check is separate (see "Site check").
16. **Change log.** Add a dated entry to `CHANGES.md`.

## Older tours: converted on 2026-11-28 (record only, do not repeat)

The older tours that still had raw Facebook text were converted to the current format once, on
2026-11-28. This is a record of what that pass did. **It is finished. Do not run it again, and do
not convert, re-tidy or re-word any existing tour page.**

- Every converted tour got a tour summary built from its own post: the opening sentence or two
  where that was a first-person lead, otherwise one or two sentences made from the post's own
  words and facts. The descriptions and the home card text were set to the same text.
- The post text was edited to the standard under "Voice, credits, captions and the sitemap".
  Nothing was added.
- "Louie posted this on Facebook" became "I posted this on Facebook".
- Credits, captions, `alt` text, photos and share-preview tags were left exactly as they were.
  (The photos, captions, `alt` text and share-preview tags were then redone for every tour by the
  four-photo pass, also on 2026-11-28. See "Photos per tour: up to four".)

## Colours and fonts

They live in `assets/theme.css` (the home page carries its own copy inline; keep the two in step).
Night-safari palette: background `#14213d`, text `#f5f0e1`, soft text `#c9c0a3`, lines `#35507f`,
gold accent `#fca311`, green accent `#8ac926`, polaroid paper `#f5f0e1`, footer `#0c1526`.
Fonts: Lora (body), Bitter (headings), Public Sans (labels and navigation), Caveat (handwritten
captions and dates).

## Publishing

- GitHub Pages publishes the `main` branch to https://dmoneyoh.github.io/SafariLouieDotCom/.
  Anything on `main` is live.
- Muse commits straight to `main`, then sends the owner a "Safari Louie" email saying what went
  live. Fixes from a review after her updates also go straight to `main`.
- Everyone else never changes `main` directly: make the change on a new branch and open a pull
  request (PR). The owner previews it before anything is merged.
- A PR merges only when the owner says so, in the form "merge commit PR N". Merge it with a merge
  commit, not squash or rebase.
- Add an entry to `CHANGES.md` for every change: the date, what changed, and why.

## Facebook import, 2026-11-29 (record only, do not repeat)

Louie's older Facebook tours were added in batches at the owner's request. This is a record of
what was added. It is finished.

Batch 1 added Photo Tours #2 to #5 (Night Hunters,
African Journey, Museum of Science, The Rainforest). Batch 2 added six unnumbered 2025 posts
(Back for the 2025 Season, After a Long, Wet Week, Celebrating Earth Day Weekend, What I Do
for Earth Day, A Really Wet Day, Another Long, Busy and Wet Week), placed among them by date.
Batch 3 added seven 2024 posts (2024: A Wild Year, Happy Holidays, 2024, A Calm Day at the
Zoo, Pallas's Cat Kittens in Asia Quest, A Blazing Hot Day in Akron, Carnivores Posing for Me,
International Cat Day). Batch 4 added eight posts from May to July 2024 (My Favorite Animal,
the Amur Tiger, My Return from Texas and Missouri, A Stop at the Saint Louis Zoo, Deep in the
Heart of Texas, Happy 4th of July, A 20,000-Step Walk, After a Long Weekend at Work, A Nice
Sunday Morning in Asia Quest). Batch 5 added eight posts from November 2023 to April 2024 (Why
I Photograph Endangered Species, A Trip Back to Cincy, My Second Time for UNEXTINCT, I Finally
Went to See UNEXTINCT, First Wildlife Adventure of 2024, My Wild 2023 Year, Merry Christmas,
Everyone, A Last-Minute Trip to the Toledo Zoo). Batch 6 added eight posts from July to
October 2023 (A Wet Return to the Toledo Zoo, Trying Out My New Tripod, Why I Love Working at
the Zoo, A Walk Through the Cleveland Metroparks Zoo, An Adventure at the Akron Zoo, A Nice,
Calm, Peaceful Walk, My International Tiger Day Walk, The True King of the Jungle). Batch 7 added eight posts from May to July 2023 (Open Arms, Wings
and Even Paws, The Georgia Aquarium, Zoo Atlanta, A Trip with My Coworkers, A Really Hot Day,
My All-Time Favorite Cincy Visit, After 60 School Groups, Practice Shots Before the Queen
City). Batch 8 added seven posts from January to April 2023 (A Few Hours Before My Shift,
A Really Cold Day in Asia Quest, My Birthday Safari, After a 3-Hour Orientation, A Cloudy,
Quiet Sunday, Back to Cincinnati After 17 Years, A 6-Hour Walk on a Cold Sunday). Batch 9
added eight posts from September to December 2022 (Merry Christmas 2022, Just What I
Needed, Two Hours After Work, First Day of Autumn, Six Hours and 30,000 Steps, A Wet Sunday
at the Indianapolis Zoo, Fort Wayne Children's Zoo, A Calm Friday at the Toledo Zoo). Batch
10 added seven posts from January to September 2022 (Worth a Walk, After a Tough Week,
Smithsonian's National Zoo, Finally, A Wild Weekend in Two Places, A Little Bit of a Wet
Week, A Wild Morning at The Wilds, We Have the Guts). Batch 11 added seven posts from
November 2020 to September 2021 (An Amazing Day at The Wilds, A Wild Weekend in Pittsburgh,
International Tiger Day 2021, A Nice Trip to the Zoo, Earth Day 2021, Wildlights 2020, Two
Baby Giraffes). Batch 12 added six posts the first passes had set aside (International
Tiger Day 2022, Three Pallas's Cat Kittens, Seven Years Since San Diego, A Pangolin at
Memphis, My Beautiful Mandy, My First Cincinnati Zoo Trip, 2006). A throwback post keeps its
Facebook date and is filed under the zoo it names. Batch 13 added the last set-aside posts (The
Southern Bald Ibis, My Uncle's Trip to Omaha, A Scope for My Phone, How I Started, One Year
of Safari Louie, New Species: The Ringtail, The New Baby Koala). Batch 14 added two throwback
posts (17 Years Since My First Cincinnati Trip, The North Carolina Zoo's New Asia Area; the
second uses the zoo's own pictures, each credited "Image: North Carolina Zoo"). Every tour-style post on the
Safari Louie Facebook page through 2025 is now on the site. Not imported, on purpose: the
single-species profile posts of 2020 and 2021, short videos, and posts with no photo of his
(or, credited, his uncle's or the zoo's) that can be used. A later post becomes a tour through the
checklist as usual.
