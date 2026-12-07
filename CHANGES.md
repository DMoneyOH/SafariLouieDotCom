# Changes

Newest entry first. Add an entry for every change to the site: the date, what changed, and why.

## 2026-12-07: New tour: Merry Christmas from the Safari Family 2026

**What changed.**

- One of Louie's Facebook posts is now on the site, with its post text edited for grammar and
  punctuation in his voice, a tour summary from the post, and four of his photos from the post:
  - `merry-christmas-from-the-safari-family-2026`, Merry Christmas from the Safari Family 2026, Season's Greetings, 6 December 2026.
- Filing: the post names no zoo, so it is filed under Field notes & more as Season's Greetings,
  like the 2025 Christmas post. Its title adds the year because "Merry Christmas from the Safari
  Family" is already used by the 2025 tour.
- The post has 21 photos. The first is a greeting card, so it is not used. The four photos used
  are the first four labelled animal photos, one per species: Straw-Colored Fruit Bat (the lead),
  Malayan Flying Fox, Amur Tigers and Bumblebee Poison Dart Frog. The lead photo's largest copy
  is 960 pixels wide, so it is used as served.
- Home page: one new card, `blogPost` and `ItemList` entries, and the tour counts (158 in all,
  Field notes & more 61). `sitemap.xml` lists the new page. Fiona the Hippo, the tour before it,
  links forward to it as its newer tour.

**Why.** Louie posted it on 6 December 2026, and the weekly new-post check adds each new
tour-style post as a tour.

## 2026-12-01: Publishing and checklist match Muse's direct-to-main rule

**What changed.** `SITE-GUIDE.md` only. "Checklist: adding a new tour" and "Publishing" still
said never to change `main`. Both now say Muse commits straight to `main` and everyone else uses
a branch and a pull request.

**Why.** The two sections contradicted "Start here for maintainers", so a review applying the
guide literally would have flagged every one of Muse's commits.

## 2026-12-01: Guide and change log pushed with every review fix

**What changed.** `SITE-GUIDE.md` only. "Review after Muse's updates" now says the updated
`SITE-GUIDE.md` and `CHANGES.md` go to the repo in the same push as every fix.

**Why.** The owner asked for it, so Muse always reads the current rules from `main`.

## 2026-12-01: Muse publishes directly to main; review after her updates

**What changed.** `SITE-GUIDE.md` only. No page on the site changed.

- "Start here for maintainers": Muse now commits straight to `main` (no branch, pull request or
  merge go), adds a `CHANGES.md` entry in the same push, and sends the owner an email with "Safari
  Louie" in the subject saying what went live. Everyone else still uses a branch and a PR.
- New section "Review after Muse's updates": Maeve-main or Max reviews every commit on `main`
  since the last review, fixes anything broken straight on `main`, and adds a rule to this guide
  for every fix so the mistake does not repeat.

**Why.** The owner allowed Muse to publish without waiting for a merge go (2026-12-01), and asked
for a review after each of her updates.

## 2026-11-30: 12 tours per page

**What changed.** The home page shows 12 tours per page instead of 8 (`PER_PAGE` in the home
page script). The `?page=N` in every tour link in the home page JSON-LD (the `blogPost` and
`ItemList` entries) is recomputed for 12 per page, and the pager's starting text reads "Page 1
of 14". All tours: 14 pages. Columbus 5, Cincinnati 3, Field notes & more 5, every other zoo 1.

**Why.** The owner asked for it. The desktop grid is three cards wide, so 8 left a gap on every
page. 12 fills full rows at one, two and three columns.
## 2026-11-30: SITE-GUIDE.md ready for the maintainer handover

**What changed.** `SITE-GUIDE.md` only. No page on the site changed.

- New "Start here for maintainers" section at the top: who does what from 2026-12-01 (Muse does
  routine upkeep; Maeve-main or Max run a site check only when the owner asks), how a change goes
  live (branch, `CHANGES.md`, pull request, the owner's "merge commit PR N"), and the rules people
  trip on most.
- New sections: "Names and personal details" (no family first names; friends and pets are fine),
  "Reading Louie's Facebook page" (read only, one test load, 90 seconds or more between loads,
  stop at any block page), "Filing a tour: titles and zoo categories" (unique titles, the zoo
  rule, Field notes, and the add-a-zoo checklist), "Fixed facts and approved wording" (Lewis &
  Clark at Columbus, "over 1,000" species, the About wording approved on 2026-11-30) and "Site
  check" (no script exists; what a check covers).
- Fixed: the "site check" wording, which implied a script; the credit rules, which still said
  Louie's tour photos carry "Photo by Louie" (they carry no credit; only the home hero says it);
  the plain-text `where` line example that still listed Akron; the checklist's "All tours (64)"
  example; and the checklist's page check.
- "Publishing" now describes the pull request and merge-commit flow.
- The batch-by-batch Facebook import list moved from the top to a record section at the end.

**Why.** From 2026-12-01 Muse takes over routine upkeep, so the guide has to stand on its own for
someone who only has the repo.

## 2026-11-30: Lewis & Clark are at the Columbus Zoo, not Cincinnati

**What changed.**

- The Lewis hero slide (kicker, text and photo credit, in the page and in the slide script) now
  says Columbus Zoo.
- The Lewis & Clark feature: the story runs in order (settling in at Columbus, his birthday
  weekend, Earth Day) and the fact list says "photographed by Louie at the Columbus Zoo".
- Two tours moved from Cincinnati to Columbus: Earth Day with Lewis the Tiger and Tyler's
  Request: A HomeTown Safari. Their home cards, `where` lines and zoo links, photo `alt` text,
  share-preview `alt` text and JSON-LD headlines changed to match.
- Zoo filter counts: Columbus Zoo 54 to 56, Cincinnati Zoo 30 to 28.
- `SITE-GUIDE.md`: a note that Lewis & Clark are at Columbus.

**Why.** The owner pointed out that Lewis & Clark and their posts and photos are Columbus, not
Cincinnati. Louie's own Asia Quest at 20 post says they arrived in January 2026, and both moved
tours were posted after that (Tyler's on 30 March 2026, Earth Day on 22 April 2026) and show the
brothers.

## 2026-11-30: Akron Zoo and Indianapolis Zoo get their own filter

**What changed.**

- Seven tours moved out of "Field notes & more" to their zoo. Akron Zoo (5): Wild Asia, Akron
  Zoo; Grizzly Ridge, Akron Zoo; Akron Zoo; A Blazing Hot Day in Akron; An Adventure at the
  Akron Zoo. Indianapolis Zoo (2): Deserts, Indianapolis Zoo; A Wet Sunday at the Indianapolis
  Zoo. Each one names its zoo in its own title and `where` line.
- The zoo filter has two new options, "Akron Zoo (5)" and "Indianapolis Zoo (2)". "Field notes
  & more" drops from 67 to 60. "All tours" stays at 157.
- "Where should the safari go?" has an Akron Zoo card and an Indianapolis Zoo card. The card
  grid is now four across on wide screens (two rows of four) and two across below 900 pixels.
- The seven tour pages link the zoo name in their `where` line, like the other zoo tours.
- `SITE-GUIDE.md`: Akron and Indianapolis added to "The zoo name" and the `data-zoo` list, and
  a new rule: a tour whose post names one of the seven zoos goes under that zoo.

**Why.** The owner asked for tours that name a zoo to be filed by that zoo, not under field notes.

**Left in "Field notes & more".** Year-in-review posts that list Akron among several zoos (2025:
A Year That Was Wild, 2024: A Wild Year, My Wild 2023 Year). Field-notes tours that only link to
an Akron or Indianapolis tour as their older or newer neighbour (Carnivores Posing for Me, A
Nice, Calm, Peaceful Walk, Six Hours and 30,000 Steps): their posts do not name either zoo.
## 2026-11-30: Species count reads "over 1,000" across the home page

**What changed.** Every "1,062 species" on the home page now says "over 1,000 species", to match
the About section: the home page JSON-LD description, the gold header strip, both copies of the
Lewis hero slide text, the About Louie strip and the Lewis & Clark fact list. The fact list line
also changed from "Two of the" to "One of", because Lewis and Clark are one species.

**Left as they are.** Louie's own tour posts keep the totals he wrote at the time: "850 species"
(Earth Day with Lewis the Tiger), "over 1,000 species" (My Wild 2023 Year), "1,500 species"
(2024: A Wild Year) and "over 1,200 species" (How I Started).

**Why.** The owner asked for the site's headers to say "over 1,000 species".

## 2026-11-30: About Safari Louie: background and his iPhone photos

**What changed.** The home page "About Safari Louie" section is rewritten and reordered so a
reader learns who Louie is before the list of zoos: what the site is and the species count, who
Louie is, his iPhone photos, his regular stops, then a new "Exploring the Site" heading over how
to find tours. The owner reviewed an outside AI rewrite and chose which of its lines to keep.

- Lede: "Louie Eigensee, the eye behind the lens" (was "the man behind the camera").
- Background: Louie is autistic (the owner's decision to include it: "simple and factual").
  Autism is part of what drives his deep, constant passion for animals, a lifelong fascination
  with wildlife, and for Louie it has meant stepping out of the limiting stereotype of autism
  (the owner's framing and phrase). He watches animal videos, reads and researches species
  online, and on zoo visits observes the exhibits with rare patience and focus and a sharp eye
  for subtle behaviors. He works at the Columbus Zoo and Aquarium, where he spends his days close
  to the animals. Every one of these lines was confirmed by the owner.
- His gear: "What surprises most visitors is how he captures it all": Louie takes his photos
  with an iPhone, has upgraded it over the years and sometimes adds a clip-on lens (the owner's
  sentence).
- The species count reads "over 1,000" (the owner's choice: it fits both 1,062 and the "over
  1,200" in his How I Started post).
- Smaller edits: the em dashes in the species sentence and the last paragraph became commas,
  "Regular stops" became "His regular stops", and the zoo-filter sentence was smoothed. A new
  `.about-view h3` style matches the section's heading font.

**Why.** The owner asked for background on Louie, and for visitors to know the photos come from
everyday gear. Only facts the owner gave or confirmed are used. The gear line says "takes his
photos", not "every photo", because some throwback tours (2006) have photos from before the
iPhone existed.

## 2026-11-30: Photo audit follow-up: Tiger Taiga lead photo and red panda hero

**What changed.**

- Tiger Taiga and Snow Leopard Pass: the lead photo is now the post's other "Amur Tiger & Cub"
  photo, which has no people in it. The old one showed a person behind the glass. It is a
  1600 x 900 copy at quality 85 of Facebook's 2048-pixel file, so the share-preview size, the
  caption and the alt text are unchanged.
- `home-hero-redpanda.jpg` is now the untouched 2048 x 1152 file Facebook serves for that photo,
  in place of a re-saved copy. It is the same photo with the same framing, and it is smaller
  (134 KB, was 193 KB).

**Left as they are.** The three Lewis home-page images are crops of one moment from Louie's
Earth Day reel. No still photo of that moment was found, so they are unchanged.

**Why.** These were the two fixes the 2026-11-29 photo audit could not finish while Facebook
was blocking page loads.

## 2026-11-29: Photo audit: every tour photo checked against its post; best versions in place

**What changed.**

- Every photo on all 156 photo tours was checked against Louie's own Facebook post, by image
  fingerprint and by eye. All of them are from the right post. The one video tour has no photos
  to check.
- 245 photos on 68 tours had been saved as re-encoded copies at the same size as Facebook's
  file. Each one is now the untouched file Facebook serves (from Louie's saved originals). The
  sizes on the page did not change. These are the 2020 to 2023 posts, which Facebook keeps at
  1440 pixels or smaller.
- `halloween-at-the-zoo-2.jpg` (pileated gibbon) was 960 pixels wide. The same photo is in
  Louie's Boo post at 2048 pixels, so it is now a 1600-pixel copy of that one, with the same
  framing.
- Why I Love Working at the Zoo: the short-beaked echidna photo is gone because a keeper's hand
  and a person are in it. The post's only other photo, a penguin, also shows a keeper's hands,
  so the tour now has three photos. The rhinoceros and tiger files are renumbered `-2` and `-3`.
- `SITE-GUIDE.md`, "Photos": new rules on where photos come from (the post's photo viewer),
  using the untouched and largest version, no people in photos, and visible credits for
  third-party images.

**Not changed yet (waiting on Facebook).**

- Tiger Taiga and Snow Leopard Pass: the lead photo shows a person behind the glass. Its
  replacement is the post's other "Amur Tiger & Cub" photo, which is not saved locally yet.
- `home-hero-redpanda.jpg` is a re-saved copy of Facebook's 2048-pixel photo. A clean copy is
  still to come.

**Left as they are.**

- `wildlights-2020-2.jpg` has a tiny, dark crowd silhouette along the bottom edge. Every other
  Wildlights light photo has people in it, and the post's two animal photos have no clear
  species, so it stays.
- The Lewis home-page images (`home-hero-lewis.jpg`, `home-hero-lewis-small.jpg`,
  `home-lewis.jpg`) are custom crops from the original site build. Their Facebook source was
  not found, so they are unchanged.

**Why.** The owner asked for the best quality photos the posts offer, with nothing on the site
that did not come from the post.

**What changed.**

- Two of Louie's Facebook posts that earlier batches had set aside are now on the site, each
  with its post text edited for grammar and punctuation in his voice:
  - `seventeen-years-since-my-first-cincinnati-trip`, 17 Years Since My First Cincinnati Trip,
    Cincinnati Zoo, 25 January 2023: his one photo, a collage from his 2006 trip with him at 6;
  - `north-carolina-zoo-asia-plans`, The North Carolina Zoo's New Asia Area, North Carolina Zoo,
    28 March 2022: four of the post's five pictures, which are the zoo's own concept art, slide
    and site plan. Each carries the line "Image: North Carolina Zoo", and the alt text names the
    zoo, not Louie.
- The Cincinnati post is a different post from `first-trip-to-the-cincinnati-zoo-2006` (2021),
  so it has its own title.
- Home page: two new cards, `blogPost` and `ItemList` entries, and the tour counts (157 in all,
  Columbus Zoo 54, Cincinnati Zoo 30, Field notes & more 67). `sitemap.xml` lists the two pages.
- `SITE-GUIDE.md`, "Read this first", item 8: batch 14.

**Why.** The owner asked for both throwback posts to be on the site, the zoo's pictures with
credit.

## 2026-11-29: Older tours, batch 13: the last set-aside posts; the import is complete

**What changed.**

- Seven more of Louie's set-aside Facebook posts are now on the site, at the owner's request.
  Each has its post text edited for grammar and punctuation in his voice, a tour summary from
  the post, and up to four photos from the post:
  - `the-southern-bald-ibis`, The Southern Bald Ibis, field notes, 24 April 2025;
  - `omahas-henry-doorly-zoo`, My Uncle's Trip to Omaha, Omaha's Henry Doorly Zoo, 18 May
    2024. The photos are his uncle's, as the post says. Each carries the credit line "Photo
    credit: my uncle", and their `alt` text says they are by Louie's uncle, at the owner's
    direction ("you can include the omaha photos as long as credit is given, but the post is
    louies");
  - `a-scope-for-my-phone`, A Scope for My Phone, Columbus Zoo, 5 June 2022;
  - `how-i-started`, How I Started, Columbus Zoo, 1 June 2022 (Jupiter, his very first
    picture);
  - `one-year-of-safari-louie`, One Year of Safari Louie, field notes, 27 September 2021;
  - `new-species-the-ringtail`, New Species: The Ringtail, Cincinnati Zoo, 23 July 2021;
  - `the-new-baby-koala`, The New Baby Koala, Columbus Zoo, 17 March 2021.
- Privacy: in One Year of Safari Louie, family members' names are replaced with "my stepdad",
  "my cousin" and "my momma", under the owner's rule that no family member's first name goes on
  the site.
- Not on the site, with the reason: the serval post (a video with keepers in it), Introducing
  Photo Tours (one promotional collage with visitors in it), the "In 2 Weeks" tiger cub post
  (a promotional picture, not his photo) and the YouTube thumbnails post (thumbnail montages and
  a channel link, no zoo photos).
- Photos with people in them are left out, and links are left off.
- Home page: seven new cards, `blogPost` and `ItemList` entries, and the tour counts (155 in
  all, Columbus Zoo 54, Cincinnati Zoo 29, Field notes & more 66). `sitemap.xml` lists the seven
  pages.
- `SITE-GUIDE.md`, "Read this first", item 8: batch 13, and the import is complete.
- The Southern Bald Ibis: the post's three encyclopedia-style fact paragraphs are replaced by one
  short summary in Louie's voice that opens "Here's some info I found about these birds", at the
  owner's direction. His own closing paragraph is unchanged.

**Why.** The owner asked for the set-aside posts to be on the site too.

## 2026-11-29: Older tours, batch 12: six posts the import had set aside

**What changed.**

- Six of Louie's 2021 and 2022 Facebook posts that the first passes set aside as not plain zoo
  walks are now on the site, at the owner's request. Each has its post text edited for grammar
  and punctuation in his voice, a tour summary from the post, and up to four of his photos:
  - `international-tiger-day-2022`, International Tiger Day 2022, Columbus Zoo, 29 July 2022;
  - `three-pallass-cat-kittens`, Three Pallas's Cat Kittens, Columbus Zoo, 3 June 2022;
  - `seven-years-since-san-diego`, Seven Years Since San Diego, San Diego Zoo and SeaWorld San
    Diego, 7 May 2021 (looks back to his first trip there);
  - `a-pangolin-at-memphis`, A Pangolin at Memphis, Memphis Zoo, 19 April 2021 (photos from
    August 2020);
  - `my-beautiful-mandy`, My Beautiful Mandy, field notes, 19 March 2021 (a tribute to his dog);
  - `first-trip-to-the-cincinnati-zoo-2006`, My First Cincinnati Zoo Trip, 2006, Cincinnati
    Zoo, 18 February 2021 (photos from 2006).
- Filing: the two Columbus posts are checked in there; the throwbacks are filed under the zoo
  they name; the Mandy post is field notes.
- Privacy: in the Mandy post, a family member's first name is replaced with "my sister", at the
  owner's direction. No other change to his words.
- Photos with people in them are left out. Three set-aside posts are not on the site: the
  January 2023 Cincinnati throwback (its one photo is a collage with Louie in it), the North
  Carolina Zoo post (its pictures are the zoo's plans, not his photos) and the Easter 2023 post
  (its pictures are not his).
- Home page: six new cards, `blogPost` and `ItemList` entries, and the tour counts (148 in
  all, Columbus Zoo 51, Cincinnati Zoo 28, Field notes & more 63). `sitemap.xml` lists the six
  pages.
- `SITE-GUIDE.md`, "Read this first", item 8: batch 12.

**Why.** The owner asked for the set-aside posts to be on the site too.

## 2026-11-29: Older tours, batch 11: seven posts from November 2020 to September 2021

**What changed.**

- Seven of Louie's 2020 and 2021 Facebook posts are now on the site, each with its post text
  edited for grammar and punctuation in his voice, a tour summary from the post, and up to four
  of his photos from the post:
  - `an-amazing-day-at-the-wilds`, An Amazing Day at The Wilds, The Wilds, 12 September 2021;
  - `a-wild-weekend-in-pittsburgh`, A Wild Weekend in Pittsburgh, field notes, 8 August 2021;
  - `international-tiger-day-2021`, International Tiger Day 2021, Columbus Zoo, 29 July 2021;
  - `a-nice-trip-to-the-zoo`, A Nice Trip to the Zoo, Columbus Zoo, 9 May 2021;
  - `earth-day-2021`, Earth Day 2021, Columbus Zoo, 22 April 2021;
  - `wildlights-2020`, Wildlights 2020, Columbus Zoo, 28 November 2020;
  - `two-baby-giraffes`, Two Baby Giraffes, Columbus Zoo, 6 November 2020.
- Filing: The Wilds, A Nice Trip to the Zoo, Earth Day 2021 and Two Baby Giraffes are checked
  in on Facebook; the tiger day post names the Columbus Zoo's tigers; the Wildlights post's
  first photo is the Columbus Zoo Wildlights sign. The Pittsburgh post names no zoo, so it is
  field notes.
- These posts list no species, so each caption names only an animal that can be seen in the
  photo. The Pittsburgh photos are collages; most show people, so the tour uses the two that
  do not.
- The Wildlights post's pointer to a YouTube channel is not tour text and is not on the page.
- Titles: the yearly posts take the year (International Tiger Day 2021, Earth Day 2021,
  Wildlights 2020), so no title repeats an existing tour's.
- They are the oldest tours: We Have the Guts now links to An Amazing Day at The Wilds as its
  older tour, and Two Baby Giraffes is the oldest tour.
- Home page: seven new cards, `blogPost` and `ItemList` entries, and the tour counts (142 in
  all, Columbus Zoo 49, Field notes & more 60). `sitemap.xml` lists the seven pages.
- `SITE-GUIDE.md`, "Read this first", item 8: batch 11.

**Why.** The owner asked for all of Louie's older tours to be on the site.

## 2026-11-29: Older tours, batch 10: seven posts from January to September 2022

**What changed.**

- Seven of Louie's 2022 Facebook posts are now on the site, each with its post text edited for
  grammar and punctuation in his voice, a tour summary from the post, and up to four of his
  photos from the post, captioned with the species he listed:
  - `worth-a-walk`, Worth a Walk, Columbus Zoo, 1 September 2022;
  - `after-a-tough-week`, After a Tough Week, Columbus Zoo, 29 August 2022;
  - `smithsonians-national-zoo`, Smithsonian's National Zoo, Finally, Smithsonian's National
    Zoo, 17 August 2022;
  - `a-wild-weekend-in-two-places`, A Wild Weekend in Two Places, The Wilds and Columbus Zoo,
    31 July 2022;
  - `a-little-bit-of-a-wet-week`, A Little Bit of a Wet Week, Columbus Zoo, 28 July 2022;
  - `a-wild-morning-at-the-wilds`, A Wild Morning at The Wilds, The Wilds, 3 July 2022;
  - `we-have-the-guts`, We Have the Guts, Columbus Zoo, 15 January 2022.
- Filing: four posts are tagged or checked in at the Columbus Zoo and Aquarium; the National
  Zoo and The Wilds posts are checked in there and use `data-zoo="more"`; the wild weekend post
  is tagged at both The Wilds and the Columbus Zoo, so it is under Field notes & more, and its
  photo descriptions name no place.
- The National Zoo post's first two photos and the cold-day post's first photo show people, so
  they are not used. The cold-day post has six photos and the tough-week post eight.
- The tough-week and National Zoo posts end with a merchandise link, which is not tour text and
  is not on the page.
- The National Zoo tour is titled "Smithsonian's National Zoo, Finally" so it does not repeat the
  Asia Trail tour's place name as a title.
- They are the oldest tours so far: A Calm Friday at the Toledo Zoo now links to Worth a Walk as
  its older tour, and We Have the Guts is the oldest tour.
- Home page: seven new cards, `blogPost` and `ItemList` entries, and the tour counts (135 in
  all, Columbus Zoo 44, Field notes & more 58). `sitemap.xml` lists the seven pages.
- `SITE-GUIDE.md`, "Read this first", item 8: batch 10.

**Why.** The owner asked for all of Louie's older tours to be on the site.

## 2026-11-29: Christmas tours: one title each

**What changed.**

- The two tours titled "Merry Christmas, Everyone" are now "Merry Christmas 2022" and
  "Merry Christmas 2023": page titles, headings, social titles, JSON-LD headlines, home cards
  and `ItemList` names. Their addresses do not change.
- `SITE-GUIDE.md`: no two tours share a title; a yearly post takes its year.

**Why.** The owner asked for the two titles to be different.

## 2026-11-29: Older tours, batch 9: eight posts from September to December 2022

**What changed.**

- Eight of Louie's 2022 Facebook posts are now on the site, each with its post text edited for
  grammar and punctuation in his voice, a tour summary from the post, and up to four of his
  photos from the post, captioned with the species he listed:
  - `merry-christmas-everyone-2022`, Merry Christmas, Everyone, 24 December 2022;
  - `just-what-i-needed`, Just What I Needed, 3 November 2022;
  - `two-hours-after-work`, Two Hours After Work, Columbus Zoo, 1 November 2022;
  - `first-day-of-autumn`, First Day of Autumn, Columbus Zoo, 22 September 2022;
  - `six-hours-and-30000-steps`, Six Hours and 30,000 Steps, 15 September 2022;
  - `a-wet-sunday-at-the-indianapolis-zoo`, A Wet Sunday at the Indianapolis Zoo,
    Indianapolis Zoo, 11 September 2022;
  - `fort-wayne-childrens-zoo`, Fort Wayne Children's Zoo, Fort Wayne Children's Zoo,
    11 September 2022;
  - `a-calm-friday-at-the-toledo-zoo`, A Calm Friday at the Toledo Zoo, Toledo Zoo,
    11 September 2022.
- Filing: the after-work post names the Columbus Zoo, Congo Expedition and Asia Quest; the
  autumn post is checked in at the Columbus Zoo and Aquarium; the Indianapolis, Fort Wayne and
  Toledo posts are checked in at those zoos and use `data-zoo="more"`; the Christmas, calm walk
  and 30,000 steps posts name no zoo and are field notes.
- The Christmas post's first image is a greeting card with people in it, so it is not used.
  The post has nine photos and the after-work post six; the autumn post has seven, all of the
  new giraffe calf.
- The 30,000 steps post ends with a merchandise link, which is not tour text and is not on the
  page.
- They are the oldest tours so far: A 6-Hour Walk on a Cold Sunday now links to Merry
  Christmas, Everyone (2022) as its older tour, and A Calm Friday at the Toledo Zoo is the oldest
  tour.
- Home page: eight new cards, `blogPost` and `ItemList` entries, and the tour counts (128 in
  all, Columbus Zoo 40, Field notes & more 55). `sitemap.xml` lists the eight pages.
- `SITE-GUIDE.md`, "Read this first", item 8: batch 9.

**Why.** The owner asked for all of Louie's older tours to be on the site.

## 2026-11-29: Gorilla hero slide: text matches Louie's photo

**What changed.**

- The gorilla hero slide's title, text and dot label now describe the photo it shows: a
  western lowland gorilla silverback seen through the mesh at Gorilla Forest. The old text
  described a gorilla with a baby on her back, from the borrowed photo replaced on 28 November.
- `assets/images/home-hero-gorilla.jpg` is now the untouched Facebook download (2048 by 1152),
  in place of a re-saved, smaller copy of the same photo.
- `SITE-GUIDE.md`: a changed hero photo needs its slide text rewritten.

**Why.** The owner saw there is no baby in the photo.

## 2026-11-29: Older tours, batch 8: seven posts from January to April 2023

**What changed.**

- Seven of Louie's 2023 Facebook posts are now on the site, each with its post text edited for
  grammar and punctuation in his voice, a tour summary from the post, and up to four of his
  photos from the post, captioned with the species he listed:
  - `a-few-hours-before-my-shift`, A Few Hours Before My Shift, Columbus Zoo, 30 April 2023;
  - `a-really-cold-day-in-asia-quest`, A Really Cold Day in Asia Quest, Columbus Zoo,
    18 March 2023;
  - `my-birthday-safari`, My Birthday Safari, Columbus Zoo, 9 March 2023;
  - `after-a-3-hour-orientation`, After a 3-Hour Orientation, Columbus Zoo, 27 February 2023;
  - `a-cloudy-quiet-sunday`, A Cloudy, Quiet Sunday, 5 February 2023;
  - `back-to-cincinnati-after-17-years`, Back to Cincinnati After 17 Years, Cincinnati Zoo,
    28 January 2023;
  - `a-6-hour-walk-on-a-cold-sunday`, A 6-Hour Walk on a Cold Sunday, Columbus Zoo,
    15 January 2023.
- Filing: five posts are checked in at the Columbus Zoo and Aquarium on Facebook (one also
  names Asia Quest); the Cincinnati post names the zoo; the cloudy Sunday post names no zoo and
  is field notes.
- After a 3-Hour Orientation has three photos: the post has three.
- They are the oldest tours so far: Practice Shots Before the Queen City now links to A Few
  Hours Before My Shift as its older tour, and A 6-Hour Walk on a Cold Sunday is the oldest tour.
- Home page: seven new cards, `blogPost` and `ItemList` entries, and the tour counts (120 in
  all, Columbus Zoo 38, Cincinnati Zoo 27, Field notes & more 49). `sitemap.xml` lists the
  seven pages.
- `SITE-GUIDE.md`, "Read this first", item 8: batch 8.

**Why.** The owner asked for all of Louie's older tours to be on the site.

## 2026-11-29: Older tours, batch 7: eight posts from May to July 2023

**What changed.**

- Eight of Louie's 2023 Facebook posts are now on the site, each with its post text edited for
  grammar and punctuation in his voice, a tour summary from the post, and four of his photos
  from the post, captioned with the species he listed:
  - `open-arms-wings-and-even-paws`, Open Arms, Wings and Even Paws, Columbus Zoo, 24 July 2023;
  - `the-georgia-aquarium`, The Georgia Aquarium, Georgia Aquarium, 15 July 2023;
  - `zoo-atlanta`, Zoo Atlanta, Zoo Atlanta, 15 July 2023;
  - `a-trip-with-my-coworkers`, A Trip with My Coworkers, Cincinnati Zoo, 27 June 2023;
  - `a-really-hot-day`, A Really Hot Day, Columbus Zoo, 2 June 2023;
  - `my-all-time-favorite-cincy-visit`, My All-Time Favorite Cincy Visit, Cincinnati Zoo,
    20 May 2023;
  - `after-60-school-groups`, After 60 School Groups, 12 May 2023;
  - `practice-shots-before-the-queen-city`, Practice Shots Before the Queen City, 10 May 2023.
- Filing: the two posts that name "the residents in Columbus" and "Columbus's residents" go under
  the Columbus Zoo; the two Cincinnati posts name the zoo; the Georgia Aquarium and Zoo Atlanta
  are named in their posts (plain text, `more`); the other two name no zoo and are field notes
  (the practice-shots post carries only a "Powell" place tag).
- Zoo Atlanta: its first two photos (the entrance sign and a family photo) are not used.
- The Georgia Aquarium was posted after Zoo Atlanta on the same day, so it sits above Zoo
  Atlanta in the home grid.
- They are the oldest tours so far: The True King of the Jungle now links to Open Arms, Wings
  and Even Paws as its older tour, and Practice Shots Before the Queen City is the oldest tour.
- Home page: eight new cards, `blogPost` and `ItemList` entries, and the tour counts (113 in
  all, Columbus Zoo 33, Cincinnati Zoo 26, Field notes & more 48). `sitemap.xml` lists the
  eight pages.
- `SITE-GUIDE.md`, "Read this first", item 8: batch 7.

**Why.** The owner asked for all of Louie's older tours to be on the site.

## 2026-11-29: Older tours, batch 6: eight posts from July to October 2023

**What changed.**

- Eight of Louie's 2023 Facebook posts are now on the site, each with its post text edited for
  grammar and punctuation in his voice, a tour summary from the post, and up to four of his
  labelled photos from the post:
  - `a-wet-return-to-the-toledo-zoo`, A Wet Return to the Toledo Zoo, Toledo Zoo,
    22 October 2023;
  - `trying-out-my-new-tripod`, Trying Out My New Tripod, Columbus Zoo, 18 October 2023;
  - `why-i-love-working-at-the-zoo`, Why I Love Working at the Zoo, 26 September 2023;
  - `a-walk-through-the-cleveland-metroparks-zoo`, A Walk Through the Cleveland Metroparks Zoo,
    Cleveland Metroparks Zoo, 11 September 2023;
  - `an-adventure-at-the-akron-zoo`, An Adventure at the Akron Zoo, Akron Zoo,
    10 September 2023;
  - `a-nice-calm-peaceful-walk`, A Nice, Calm, Peaceful Walk, 8 September 2023;
  - `my-international-tiger-day-2023`, My International Tiger Day Walk, 30 July 2023;
  - `the-true-king-of-the-jungle`, The True King of the Jungle, 29 July 2023 (his 2023
    International Tiger Day post, a different post from the 2024 one).
- Filing: the tripod post is tagged at the Columbus Zoo and names "the residents of Columbus";
  Toledo, Cleveland and Akron are filed under those zoos (plain text, `more`); the other four
  name no zoo and are field notes.
- Why I Love Working at the Zoo has five photos on Facebook; the page shows four of them.
- The True King of the Jungle has three photos: its photos are of three tiger species, and the
  four-photo rule takes one per species.
- They are the oldest tours so far: A Last-Minute Trip to the Toledo Zoo now links to A Wet
  Return to the Toledo Zoo as its older tour, and The True King of the Jungle is the oldest tour.
- Home page: eight new cards, `blogPost` and `ItemList` entries, and the tour counts (105 in
  all, Columbus Zoo 31, Field notes & more 44). `sitemap.xml` lists the eight pages.
- `SITE-GUIDE.md`, "Read this first", item 8: batch 6.

**Why.** The owner asked for all of Louie's older tours to be on the site.

## 2026-11-29: Older tours, batch 5: eight posts from November 2023 to April 2024

**What changed.**

- Eight of Louie's Facebook posts are now on the site, each with its post text edited for
  grammar and punctuation in his voice, a tour summary from the post, and four of his labelled
  photos from the post:
  - `why-i-photograph-endangered-species`, Why I Photograph Endangered Species, 29 April 2024;
  - `a-trip-back-to-cincy`, A Trip Back to Cincy, Cincinnati Zoo, 28 April 2024;
  - `my-second-time-for-unextinct`, My Second Time for UNEXTINCT, Columbus Zoo, 7 April 2024;
  - `i-finally-went-to-see-unextinct`, I Finally Went to See UNEXTINCT, Columbus Zoo,
    7 April 2024;
  - `first-wildlife-adventure-of-2024`, First Wildlife Adventure of 2024, Columbus Zoo,
    23 January 2024;
  - `my-wild-2023-year`, My Wild 2023 Year, 28 December 2023 (his year review);
  - `merry-christmas-everyone-2023`, Merry Christmas, Everyone, 23 December 2023;
  - `a-last-minute-trip-to-the-toledo-zoo`, A Last-Minute Trip to the Toledo Zoo, Toledo Zoo,
    4 November 2023.
- Filing: "Cincy" is the Cincinnati Zoo; the first UNEXTINCT post names it as a night event at
  the Columbus Zoo and Aquarium, so both UNEXTINCT posts go under the Columbus Zoo (an event
  unique to one zoo files there); the January post names "the residents of Columbus"; Toledo is
  filed under that zoo (plain text, `more`); the other three name no zoo and are field notes.
- The UNEXTINCT photos are of its glowing light displays; their alt text says so.
- The second UNEXTINCT post was posted after the first on the same day, so it sits above it in
  the home grid.
- They are the oldest tours so far: A Nice Sunday Morning in Asia Quest now links to Why I
  Photograph Endangered Species as its older tour, and A Last-Minute Trip to the Toledo Zoo is
  the oldest tour.
- Home page: eight new cards, `blogPost` and `ItemList` entries, and the tour counts (97 in all,
  Columbus Zoo 30, Cincinnati Zoo 24, Field notes & more 37). `sitemap.xml` lists the eight
  pages.
- `SITE-GUIDE.md`, "Read this first", item 8: batch 5.

**Why.** The owner asked for all of Louie's older tours to be on the site.

## 2026-11-29: Older tours, batch 4: eight posts from May to July 2024

**What changed.**

- Eight of Louie's 2024 Facebook posts are now on the site, each with its post text edited for
  grammar and punctuation in his voice, a tour summary from the post, and up to four of his
  labelled photos from the post:
  - `my-favorite-animal-the-amur-tiger`, My Favorite Animal, the Amur Tiger, 29 July 2024 (his
    International Tiger Day post);
  - `my-return-from-texas-and-missouri`, My Return from Texas and Missouri, Columbus Zoo,
    12 July 2024;
  - `a-stop-at-the-saint-louis-zoo`, A Stop at the Saint Louis Zoo, Saint Louis Zoo, 6 July 2024;
  - `deep-in-the-heart-of-texas`, Deep in the Heart of Texas, Dallas Zoo, 6 July 2024;
  - `happy-4th-of-july`, Happy 4th of July, 4 July 2024;
  - `a-20000-step-walk`, A 20,000-Step Walk, Columbus Zoo, 15 June 2024;
  - `after-a-long-weekend-at-work`, After a Long Weekend at Work, 2 June 2024;
  - `a-nice-sunday-morning-in-asia-quest`, A Nice Sunday Morning in Asia Quest, Columbus Zoo,
    19 May 2024.
- Filing: the two Asia Quest posts and the walk that names "the residents of Columbus" go under
  the Columbus Zoo; Saint Louis and Dallas are filed under those zoos (plain text, `more`); the
  other three name no zoo and are field notes.
- The Amur tiger post has one photo: every photo in it is an Amur tiger, and the four-photo rule
  takes one per species.
- Happy 4th of July: its first photo (a scarlet macaw) shows part of a person, so the set starts
  with the second photo; its massasauga photo is offered only at 960 pixels wide and is shown at
  that size.
- Saint Louis was posted after Dallas on the same day, so it sits above Dallas in the home grid.
- They are the oldest tours so far: International Cat Day now links to My Favorite Animal, the
  Amur Tiger as its older tour, and A Nice Sunday Morning in Asia Quest is the oldest tour.
- Home page: eight new cards, `blogPost` and `ItemList` entries, and the tour counts (89 in all,
  Columbus Zoo 27, Field notes & more 33). `sitemap.xml` lists the eight pages.
- `SITE-GUIDE.md`, "Read this first", item 8: batch 4.

**Why.** The owner asked for all of Louie's older tours to be on the site.

## 2026-11-29: Older tours, batch 3: seven 2024 posts

**What changed.**

- Seven of Louie's 2024 Facebook posts are now on the site, each with its post text edited for
  grammar and punctuation in his voice, a tour summary from the post, and four of his labelled
  photos from the post:
  - `2024-a-wild-year`, 2024: A Wild Year, 30 December 2024 (his year in review);
  - `happy-holidays-2024`, Happy Holidays, 2024, 10 December 2024;
  - `a-calm-day-at-the-zoo`, A Calm Day at the Zoo, 2 November 2024;
  - `pallas-cat-kittens-in-asia-quest`, Pallas's Cat Kittens in Asia Quest, Columbus Zoo,
    11 September 2024;
  - `a-blazing-hot-day-in-akron`, A Blazing Hot Day in Akron, Akron Zoo, 24 August 2024;
  - `carnivores-posing-for-me`, Carnivores Posing for Me, 17 August 2024;
  - `international-cat-day`, International Cat Day, 8 August 2024.
- Filing: the Asia Quest post goes under the Columbus Zoo (Asia Quest is a Columbus Zoo area) and
  the Akron post under Akron Zoo; the other five name no zoo and are field notes.
- The Akron post offers its photos only at 1440 pixels wide, so those four are 1440 x 810 and the
  page's share-preview size says so.
- They are the oldest tours so far: Back for the 2025 Season now links to 2024: A Wild Year as its
  older tour, and International Cat Day is the oldest tour.
- Home page: seven new cards, `blogPost` and `ItemList` entries, and the tour counts (81 in all,
  Columbus Zoo 24, Field notes & more 28). `sitemap.xml` lists the seven pages.
- `SITE-GUIDE.md`, "Read this first", item 8: batch 3, how a post naming a zoo area is filed, and
  what to do with a smaller photo.

**Why.** The owner asked for all of Louie's older tours to be on the site.

## 2026-11-29: Older tours, batch 2: six unnumbered 2025 posts

**What changed.**

- Six more of Louie's 2025 Facebook posts are now on the site, each with its post text edited for
  grammar and punctuation in his voice, a tour summary from the post, and four of his labelled
  photos from the post:
  - `another-busy-wet-week`, Another Long, Busy and Wet Week, 31 May 2025;
  - `a-really-wet-day`, A Really Wet Day, 14 May 2025;
  - `what-i-do-for-earth-day`, What I Do for Earth Day, 27 April 2025;
  - `celebrating-earth-day-weekend`, Celebrating Earth Day Weekend, 26 April 2025;
  - `after-a-long-wet-week`, After a Long, Wet Week, 6 April 2025;
  - `back-for-the-2025-season`, Back for the 2025 Season, 21 March 2025.
- None of these posts names its zoo, so each is filed as field notes (`data-zoo="more"`) with no
  place in its `alt` text.
- They sit among the batch 1 tours by date. The older and newer links changed on Polar Frontier,
  The Rainforest, African Journey and Night Hunters. Back for the 2025 Season is now the oldest
  tour.
- Home page: six new cards, `blogPost` and `ItemList` entries (later positions and page numbers
  move up), and the tour counts (74 in all, Field notes & more 22). `sitemap.xml` lists the six
  pages.
- `SITE-GUIDE.md`, "Read this first", item 8: titles for unnumbered posts, how a post with no
  named zoo is filed, and how a one-sentence post is laid out.

**Why.** The owner asked for all of Louie's older tours to be on the site.

## 2026-11-29: Older tours, batch 1: Photo Tours #2 to #5

**What changed.**

- Four of Louie's 2025 Facebook tours are now on the site, each with its post text edited for
  grammar and punctuation in his voice, a tour summary from the post, and four of his labelled
  photos from the post:
  - `night-hunters`, Photo Tour #2, Cincinnati Zoo, 10 May 2025;
  - `african-journey`, Photo Tour #3, Fort Wayne Zoo, Indiana, 17 May 2025;
  - `museum-of-science`, Photo Tour #4, Toledo Zoo & Aquarium, 24 May 2025;
  - `the-rainforest`, Photo Tour #5, Cleveland Metroparks Zoo, 30 May 2025.
- They are the oldest tours on the site, so they sit at the end of the home grid, and Polar
  Frontier (Photo Tour #6) now links to The Rainforest as its older tour.
- Home page: four new cards, `blogPost` and `ItemList` entries, and the tour counts (68 in all,
  Cincinnati 23, Field notes & more 16). `sitemap.xml` lists the four pages.
- `SITE-GUIDE.md`, "Read this first", item 8: the older posts are being added in batches, how to
  check a post is not already on the site, and how a zoo outside the five is written.

**Why.** The owner asked for all of Louie's older tours to be on the site.

**Left as is.** The post that starts "From my return from the South" is already on the site as
`international-tiger-day`, so it was not added again.

## 2026-11-29: Bear Ridge & Sea Otter Coast gets Louie's post and a summary

**What changed.**

- `tours/bear-ridge-and-sea-otter-coast/` now carries Louie's full Facebook post text, edited for
  grammar and punctuation in his voice, in five paragraphs: the hill's history, the black bear
  sisters Juniper and Hazel, the sea otters Kevin and Chloe, the striped skunk, and the old and new
  habitats. Before, the page had only one line that was not from his post.
- It now opens with a tour summary built from the post. The same text is in the meta description,
  `og:description`, the page's JSON-LD, the home card and the home page's `blogPost` entry.
- The three extra photos now sit after the paragraph that names their animal, with alternating
  tilts. No photo was added or changed.
- `SITE-GUIDE.md`: the "every tour has a summary" note no longer names Bear Ridge as the exception.

**Why.** It was the one tour without Louie's words or a summary.

## 2026-11-28: Phone menu on the home page and tour pages

**What changed.**

- At 720 pixels wide and below, the main nav (Photo Tours, By Zoo, Lewis & Clark, About Louie)
  now folds behind a Menu button beside the wordmark, on the home page and on all 64 tour
  pages. Tapping the button opens the links as a list under it. Tapping it again, tapping a link
  or pressing Escape closes it. On wider screens the nav is the same as before.
- The button shows the word "Menu" on screens 400 pixels wide and wider, and only the icon on
  narrower ones. Screen readers hear "Menu" and whether the list is open or closed.
- A short script after the nav opens and closes the menu. Without it, the nav shows as before.
- The gold strip's Facebook and About Louie links now stay on one line each on the home page
  too, as they already did on the tour pages. Before, they broke onto two lines at phone widths
  and at some narrow desktop widths. Below 360 pixels the two links move under the "Zoo &
  aquarium photo tours" tag instead of breaking.
- `SITE-GUIDE.md`, "The tour page header", has a new part, "The phone menu", so new tours keep it.

**Why.** On a phone, the nav wrapped onto two rows with "About Louie" alone on the second. The
owner asked for a phone menu.

**Left as is.** Louie's tour text, photos, captions, `alt` text, share tags and wayfinding links,
and the logo, wordmark and nav at desktop widths.

## 2026-11-28: Tour page header matches the home page

**What changed.**

- Every tour page (all 64) now has the home page's header: the gold strip with "Zoo & aquarium
  photo tours", Facebook and About Louie, then Louie's logo badge, the "Safari Louie / Animal
  Photos" wordmark and the main nav (Photo Tours, By Zoo, Lewis & Clark, About Louie). It
  replaces the plain dark bar with three text links.
- The header style is in `assets/theme.css`, copied from the home page's own header style. The
  home page is unchanged.
- The tour strip leaves out the home page's tour and species counts, which change with every new
  tour. On phones, the strip's Facebook and About Louie links each stay on one line.
- `SITE-GUIDE.md` has a new section, "The tour page header", and the template step for the
  header points to it.

**Why.** The owner asked for the tour pages' header to match the home page.

**Left as is.** Louie's tour text, photos, captions, `alt` text, share tags and wayfinding links,
and the home page itself.

## 2026-11-28: Lewis's Earth Day reel plays on its tour page

**What changed.**

- `tours/earth-day-with-lewis-the-tiger/` now plays Louie's Earth Day reel in Facebook's own
  embed player, where the cover photo was. The video is not downloaded or re-hosted.
- The home card and the share preview keep the reel's cover still.
- `SITE-GUIDE.md`, "Video posts", now gives the player's exact shape so new video posts match.
- The player's frame matches the video's real shape. The Earth Day reel is wide, so its frame is
  16:9; it was first built as an upright 9:16 frame, which did not fit the video. The guide now
  says to play a video before choosing its frame, because a reel is not always upright.

**Why.** The owner asked for video posts to show the video, like a photo tour shows photos.

## 2026-11-28: Home card captions match their photos

**What changed.**

- 24 handwritten captions on the home page cards were rewritten to describe the card's photo.
  After the four-photo change, many cards still described the old lead photo (for example, "the
  red panda" over a tufted deer, or "the Wolf Woods sign" over a gray fox).
- Two captions had broken characters where a dash was; both now read cleanly.
- `SITE-GUIDE.md`, "Home page patterns", now says the `hand` caption describes the card's own
  photo, and that changing a lead photo means rewriting its caption in the same change.

**Why.** A caption that names an animal the photo does not show confuses visitors.

**Left as is.** Louie's own tour text. Where it mentions a photo, such as Gorilla Forest's
"looking straight at the camera", the photo it means is still on the tour page.

## 2026-11-28: Up to four of Louie's photos on every tour page

**What changed.**

- Every photo tour (63 of 64) now shows up to four of Louie's photos, all from that tour's own
  Facebook post, picked by the new rule in `SITE-GUIDE.md` ("Photos per tour: up to four"):
  labelled animals first, one per species, then unlabelled animals to fill, and at most one sign.
- The lead photo is the first labelled animal, not the entrance sign. The home card, the share
  preview and the home page's JSON-LD use it.
- Extra photos sit after the first paragraph that names their species, otherwise above the
  Facebook line, and load lazily. Each has a short caption below it and `alt` text that starts
  "Louie's photo of".
- The Facebook line's link now reads "see all N photos there →" with the post's real photo count.
- Photos were taken from the largest copy each post offers and resized to 1600 pixels on the long
  edge. The old `-card`, `-share` and `.webp` copies are removed.
- Morning Safari at The Wilds no longer leads with The Wilds' logo, so its "Logo: The Wilds."
  credit is gone.
- Gorilla Forest: the summary no longer says the gorilla is "looking straight at the camera",
  because the photo changed.
- `figure.photo` has more space below it, so a caption no longer crowds the next paragraph.
- `earth-day-with-lewis-the-tiger` is a video post and was left as it is.

**Owner rules added to `SITE-GUIDE.md`:** video posts (a reel tour mimics a photo tour, with
Facebook's own video player in place of the photos), photo size (largest copy, resized for the
site), and voice (only the tour posts need first person; the rest of the site can be third
person). No page text was changed for the voice rule.

**Why.** The owner asked for one main photo per tour on the home page and up to four photos on
each tour page, then a link to the rest on Facebook, applied to all existing tours and every new
one.

## 2026-11-28: Every photo now comes from Louie's Facebook posts

**What changed.** Every photo on the site was checked against the tour's own Facebook post. Photos
with Louie's tiger mark or species label are his. Every unmarked photo was found in its tour's post,
except the borrowed photos below, which were replaced with Louie's own photo of the same animal from
the same post. Their borrowed credit lines are gone, and captions, `alt` text and share-preview
sizes were updated to match.

- **Asia Quest at 20:** red panda (was credited to the Columbus Zoo and Aquarium).
- **Bear Ridge & Sea Otter Coast:** Asiatic black bear (was a Pexels photo) and sea otter (was
  credited to Cincy Zoo Guide).
- **Gorilla Forest:** western lowland gorilla (was a Columbus Zoo photo) and pygmy hippo (was
  credited to the Metro Richmond Zoo).
- **Heart of Africa:** giraffe (was a Columbus Zoo photo).
- **Lemur Lookout & Dragons:** ring-tailed lemur (was a Cincinnati Zoo photo).
- **Shores & Aquarium:** Florida manatee (was credited to the Columbus Zoo and Aquarium).
- **The New Elephant Trek:** Asian elephant (was a DJJAM Photo picture from Flickr).
- **The Whole Newport Aquarium:** shark ray (was credited to the Newport Aquarium).
- **Home page:** the gorilla and red panda hero slides now show Louie's photos from the same posts,
  and the gorilla slide's credit reads "Photo by Louie".
- **Footer, every page:** the "Animal portraits: Columbus Zoo and Aquarium, …" sentence is gone,
  because no zoo portraits remain.
- **Morning Safari at The Wilds:** the lead image is The Wilds' logo, which Louie included in his
  post. It now carries the credit "Logo: The Wilds." and its `alt` text no longer calls it Louie's
  photo.

**Why.** The site owner's rule (see "Photos" in `SITE-GUIDE.md`): only photos from Louie's own
Facebook posts are used, and anything in his post that he did not take is credited to its owner.

## 2026-11-28: Adventure Cove shows Louie's own sea lion

**What changed.**

- **Adventure Cove:** the sea lion photo is now Louie's own, from his Photo Tours #32 Facebook
  post, with his species label and Safari Louie mark. It replaces a borrowed photo that was
  credited to the Columbus Zoo and Aquarium but was not in Louie's post and could not be found
  on the zoo's site. The borrowed credit line is gone, as on every tour showing Louie's photos.
- The caption, `alt` text and share-preview size were updated to match the new photo. The home
  page card uses the same file, so it shows Louie's photo too.

**Why.** The site is Louie's photos. Where his post has his own photo of the animal, use it.

## 2026-11-28: Photo credits checked and corrected

**What changed.**

- **Elephant Trek:** the elephant photo was credited to the Cincinnati Zoo, but it carries a
  "©DJJAM Photo" watermark and comes from that photographer's Flickr account. The credit now
  reads "Elephant photo: DJJAM Photo (Flickr)."
- **Gorilla Forest:** the gorilla photo's own file names its photographer, Amanda Carberry, for
  the Columbus Zoo and Aquarium. The credit now names her.
- **Heart of Africa:** the giraffe photo's own file names its photographer, Grahm S. Jones, for
  the Columbus Zoo and Aquarium. The credit now names him.
- **Site guide:** every photo that is not clearly Louie's, or that Louie says came from
  someone else, gets its credit discovered, verified and shown on the site; how to do each step;
  and that a credit is not permission.

**Why.** A credit has to name the real owner. The elephant credit named the wrong one.

**Still unverified.** The sources of the sea lion, red panda, manatee, pygmy hippo, bear, sea
otter and shark ray photos could not be confirmed, so their credits are unchanged.

## 2026-11-28: Older tours edited for grammar, every tour gets a summary, home cards match

**What changed.**

- **Editing standard:** the owner asked for posts that are "grammatically and punctually correct,
  but keeping Louie's voice". The older tours that carried Louie's raw Facebook text now have
  their grammar and punctuation corrected, with his voice, facts and phrasing kept. Garbled
  phrases use the most likely reading, for example "musty list" became "must-see list", "in toll"
  became "in tow" and "tigers in gibbons" became "tigers and gibbons". "(pictured in this post)"
  was removed from Wild Asia, because it pointed at a Facebook photo.
- **Summaries:** the 15 tours that had no summary now have one, made from their own post's words
  and facts. Every tour now has a summary, except Bear Ridge & Sea Otter Coast, which stays as it
  is for now. Each new summary is also the page's description.
- **Fiona the Hippo:** the paragraph that described the photo now reads "I shared this photo of
  her with the news." Nothing else on the page changed.
- **Home page cards:** the card text for the 44 converted tours is now the tour's summary, so it
  is first person and correctly written. The card for Fiona says "I shared this photo", not
  "Louie shared". The search-engine copy of each card's text (the `blogPost` description) matches.
- **Not changed:** the footer stays in the third person ("Follow him there", "thanks for walking
  with Louie"), by the owner's choice. No photo credit changed on any page, because the owner is
  reviewing them as a separate step.

**Why.** The owner wants every post written correctly in Louie's voice, and every tour opening
with a summary.

**What it means for future edits.** `SITE-GUIDE.md` records the editing standard in the owner's
words, says the footer stays in the third person, says every tour has a summary and that the home
card text matches it, and says not to change photo credits.

## 2026-11-28: Older tours converted to the current format

**What changed.**

- **44 older tour pages** that still carried raw Facebook text now follow the current format.
  43 changed. The Whole Newport Aquarium needed no change.
- **Tour summary:** 29 of them now open with a tour summary. Each one is the post's own opening
  sentence or two, moved up from the body, so the body does not repeat it. The page's
  descriptions now carry the same text, as on the tours converted before.
- **15 have no summary on purpose**, because the post does not open with a first-person
  sentence that can lead the page. They are listed in `SITE-GUIDE.md` under "Read this first".
- **Post text:** tidied only. Casing, spacing, run-together sentences ended with a full stop,
  paragraphs joined or split at sentence ends (a sentence split across two paragraphs is one
  again), and 22 obvious misspellings (for
  example "Jospeh" to "Joseph" and "witb" to "with"). Louie's own words stay, including "&",
  "lol", "!!" and his emoji. Nothing was added.
- **First person:** "Louie posted this on Facebook" now reads "I posted this on Facebook".
- Credits, captions, `alt` text, photos, share-preview tags and the home page are unchanged.
- Fiona the Hippo and Bear Ridge & Sea Otter Coast are unchanged. They wait on the owner's
  decisions.

**Why.** Two formats sat side by side on the site: 19 tours with a summary and tidy first-person
text, and 45 with raw Facebook text.

**What it means for future edits.** `SITE-GUIDE.md` now opens with "Read this first": every
existing tour is finished, so do not convert, rework or re-format any existing tour page. Every
new tour uses the current format with all the design rules (photos shown whole, captions below,
the summary as a lead, share previews, the older/newer links, credits and first person). The
guide has a new step-by-step "Checklist: adding a new tour", and a record of this conversion,
marked as done and not to be repeated.

## 2026-11-28: Tour pages link to older and newer tours

**What changed.**

- **Older and newer tours:** every tour page now has an "← Older tour · Newer tour →" pair
  above "All photo tours". The links follow the home page order, newest first, which follows each
  tour's date. The newest tour (Fiona the Hippo) has only the older link, and the oldest (Polar
  Frontier) has only the newer link.
- **"All photo tours" and the header's "Photo Tours"** now go to the tour grid on the home page
  (`#tours`). Before, they went to the top of the home page, where the hero fills the screen.
- **Zoo name:** on 50 tour pages, the zoo name under the title now links to the home page
  filtered to that zoo's tours (for example `?zoo=columbus#tours`). The other 14 stay plain text:
  13 are filed under "Field notes & more" (Akron, Detroit, The Wilds and other places), and The
  Whole Newport Aquarium's line reads "Newport, Kentucky", which is not the zoo's name.
- Two small style rules in `assets/theme.css` (`.tour-nav` and `.where a`) use the existing
  colours. No post text changed.

**Why.** A tour ended with one link back to the top of the home page, so there was no easy way to
read the next tour.

**What it means for future edits.** Adding a tour now also means updating the older/newer links
on its neighbouring tours. `SITE-GUIDE.md` has a new "Wayfinding links" part with the markup and
the steps, for a new newest tour and for a backfill.

## 2026-11-28: Tour summary styled as a lead paragraph

**What changed.**

- **Tour pages:** the `tour-summary` paragraph under each tour's title now reads as a lead. It is
  set in Bitter at 1.2rem, a little heavier than the body text, with a gold line down its left
  edge. Before, it looked the same as the body text (Lora, 15.5px). On narrow phones (480px wide
  or less) it drops to 1.08rem so it does not crowd the screen.
- Changed in `assets/theme.css` only. No page text changed, and the home page does not use this
  style.

**Why.** The summary is the hook for each tour, so it should stand apart from the post text.

**What it means for future edits.** `SITE-GUIDE.md` has a new "The tour summary" part: one to
three first-person sentences, and the first body paragraph must not repeat them. Do not restyle
the summary inline in a page.

## 2026-11-27: Photo framing: Louie's photos shown whole, captions below the photo

**What changed.**

- **Tour pages:** each photo now shows whole, in its own shape. Before, every photo was cut to a
  wide 16:9 frame, so a tall photo such as Lewis the tiger on the Earth Day page showed only his
  forehead and eyes. Wide photos still fill the page width. Tall photos are limited to 80% of the
  window height, so they never run off the screen.
- **Captions:** the caption now sits below the photo. Before, it sat in a fixed strip, so on a
  phone a long caption (for example on the Akron Zoo page) wrapped up over the photo.
- **Home cards:** the photo frame is now 16:9, centred, instead of 4:3 cut from near the top. Most
  photos are 16:9, so the sides are no longer cut off. The old frame turned Louie's labels into
  "non Hippopotamus", "r Tiger" and "ted Gibbon". The Earth Day card has its own setting so
  Lewis's face shows in the frame.
- Small photos now show at their real size instead of stretched. The Africa and Wolf Woods photos
  are 240 pixels wide, so they look small on their pages. The fix for that is a bigger photo.
- Changed in `assets/theme.css` and in the home page's inline copy of the same rules. A second
  photo inside the post text is now centred like the first.

Only photo and caption framing changed. Colours, fonts, wording and the tape strip and tilt are
the same.

**Why.** Louie burns a species label and his tiger mark into his photos, and the old crops cut
them off.

**What it means for future edits.** `SITE-GUIDE.md` has a new "How photos are shown" part under
"Photos". New posts need no extra markup: use `<figure class="photo">` and a `polaroid` card as
before. A tall photo on a home card needs an `object-position` on its `<img>`.

## 2026-11-27: Text cleanup: photo credit, build notes, sitemap

**What changed.**

- The home-page gorilla slide said "Photo by Louie". The photo's own details credit Columbus Zoo
  and Aquarium, so the credit now says "Photo: Columbus Zoo and Aquarium".
- Removed build notes that showed to visitors: "Clean original: no title or watermark on the
  photo itself." under the Lewis hero photo, "Alternate hero, one tap away, the landing view is
  always Lewis." under the red panda and gorilla slides, and "No title across the bottom, no
  watermark. Just the tiger." in the Animal of the Month text.
- `sitemap.xml` no longer lists the seven `?page=` addresses. They show the same page as the
  home page. It now has the home page and the 64 tour pages.
- Removed the old copy of the sitemap hidden in the home page's `<head>`. Search engines ignore
  it and it was out of date.

Only wording and the sitemap changed. The layout and design did not.

**Why.** Visitors were reading notes meant for the builder, one photo credit was wrong, and the
sitemap pointed search engines at duplicate addresses.

**What it means for future edits.** `SITE-GUIDE.md` has new rules under "Voice, credits, captions
and the sitemap". New posts are written in the first person ("I", not "Louie"), following the voice
of Louie's own Facebook posts. Older pages that still say "Louie posted" are not changed in this
entry and will be converted separately.

## 2026-11-27: Share previews now show a photo

**What changed.**

- Every tour page now tells Facebook (and other sites) which photo to show when the page is
  shared: its main photo, with the photo's size and description. The preview card is now the
  large-photo kind.
- The home page used to point its share photo at `assets/logo.jpg`, a file that never existed.
  It now uses `assets/images/home-hero-lewis.jpg`, the Lewis photo that opens the home page.
- The list of tours hidden in the home page for search engines (the JSON-LD) pointed at 65
  photo files that never existed. Each one now points at the real photo in `assets/images/`.
- Two tours, Africa and Wolf Woods, only have a photo 240 pixels wide and about 135 tall. That is
  below Facebook's 200 x 200 minimum, so each got an enlarged copy used only for sharing:
  `africa-share.jpg` and `wolf-woods-share.jpg`. The photos on the pages did not change.

Only hidden tags in each page's `<head>` changed. Nothing you see on any page changed.

**Why.** Facebook is where every tour gets posted, and until now a shared tour showed up as a
text-only card with no photo.

**What it means for future edits.** Every new tour page needs the share-preview tags. The rule
and a block to copy are in `SITE-GUIDE.md` under "Share previews".

## 2026-11-27: Photos moved out of the HTML into image files

**What changed.** Every photo used to sit inside the HTML pages as base64 text
(`src="data:image/..."`). Each one is now a normal image file in `assets/images/`, and the
pages point to it. 138 embedded photos became 90 files, because the 48 photos that appear on
both a home card and its tour page are now stored once. The files are the original photos, byte
for byte: nothing was resized or recompressed. No wording, layout, styling or class changed.

**Why.** The home page was 19.1 MB, almost all of it photo data, so it loaded slowly and the
browser could not reuse a photo between the home page and a tour page. It is now 0.23 MB.
Real image files are also what share previews and search results need, which later fixes
depend on.

**What it means for future edits.**

- Add every new photo as a file in `assets/images/`. Never paste a photo into the HTML as
  base64.
- From the home page, reference a photo as `assets/images/<name>.jpg`. From a tour page,
  reference it as `../../assets/images/<name>.jpg`.
- File naming and the rest of the conventions are in `SITE-GUIDE.md`.
