# Future plans

Ideas that have been researched but not built yet. Each entry should be read together with `README.md` and `AGENTS.md`, and should be turned into code through the usual branch and pull request process.

Statements are labelled so the implementer knows what to check:

- **[Verified]**: checked against source code while writing this plan.
- **[Verify]**: believed correct but not checked. Confirm before relying on it.
- **[Guess]**: plausible but unconfirmed. Expect to adjust.

---

## 1. Fetch the full article

Status: not started.

### 1.1 Problem

Many feeds, for example BBC News, only publish a short summary, so KOFever shows a sentence or two instead of the article.

- The Fever API gives each item a single `html` field holding whatever FreshRSS stored from the feed. There is no separate full-text field and no request asking FreshRSS to fetch the full page. [Verified: FreshRSS `p/api/fever.php`, `getItems()` returns `id, feed_id, title, author, html, url, is_saved, is_read, created_on_time`.]
- Other apps work around this on the client. Capy Reader's "full content" action downloads the article's own web page (`ArticleContent.fetch(article.url)` with browser-like headers) and extracts the main text on the phone with a bundled Mercury parser (`MercuryParser.fetch`), adding the lead image. It does not go through FreshRSS. [Verified: `jocmp/capyreader`, `capy/src/main/java/com/jocmp/capy/Account.kt` and `capy/src/main/java/com/jocmp/capy/articles/`.]

### 1.2 Alternative that needs no code

FreshRSS can fetch full text itself, per feed, from a CSS selector for the article body on the original site, found in the feed's settings under the advanced options. [Verify: exact option name and location in the installed FreshRSS version.] FreshRSS then stores the full text and every client, KOFever included, receives it with no extra download on the Kindle. It generally only applies to articles fetched after it is switched on. [Guess.]

Document this in the README whatever happens with the plugin feature, since it is the better option when the user controls the FreshRSS server.

### 1.3 Proposed feature

A **Full article** button in the article viewer:

1. Shown on the viewer's button row when the article has a URL and its text is not already the full version.
2. Tapping it runs through `NetworkMgr:runWhenOnline`, downloads the article's URL, extracts the main text, converts it to plain text with the existing `kofever_html.lua`, and shows it in place of the summary.
3. The full text is saved to the cache, replacing the summary, so it stays readable offline. The article is flagged so the button changes to **Summary** (to switch back) or disappears.
4. On any failure (no URL, network error, HTTP error, nothing extractable) show a short message and keep the summary.

Possible later extension, not part of the first version: a per-feed "always fetch full article during sync" setting, capped per sync, for feeds the user always wants in full.

### 1.4 Design

Keep the boundaries from `AGENTS.md`:

- **HTTP**: add a generic page fetch to `kofever_client.lua` (or a small `kofever_web.lua` if the client should stay Fever-only), returning `true, html, final_url` or `false, err` with the existing error kinds. No UI.
  - GET with a browser-like `User-Agent`; some sites refuse unknown agents. [Guess.]
  - Do not send `Accept-Encoding: gzip`; LuaSocket does not decompress. [Verify.]
  - Follow redirects, including http to https. KOReader's News Downloader handles redirects itself in `getUrlContent` rather than trusting LuaSocket's built-in redirect handling. [Verified: `plugins/newsdownloader.koplugin/epubdownloadbackend.lua`.] Copy that approach and cap the number of hops.
  - URL-encode the path the way `getUrlContent` does (`util.urlEncode(path, "/%%")`). [Verified.]
  - Use `socketutil:set_timeout` and `socketutil.table_sink` as the Fever client does, with the file-download timeouts, and cap the body size (for example 2 MB) to protect the Kindle's memory. [Size is a Guess.]
  - Consider `Trapper:dismissableRunInSubprocess` so the user can cancel a slow download, as News Downloader does. [Verified: used in `EpubDownloadBackend:loadPage`.]
- **Extraction**: a new `kofever_extract.lua` that takes page HTML and returns the main article HTML, or nil. No HTTP, no UI.
  - KOReader ships an HTML parser with CSS selectors, `require("htmlparser")`, used by News Downloader's `reduceHTML`. [Verified.] Using it ties the module to KOReader; either stub it in tests or keep a plain-Lua fallback. Decide when implementing.
  - Heuristic, in order: a known per-site selector table (start small, e.g. BBC); `<article>`; `[itemprop=articleBody]`; `<main>` or `[role=main]`; otherwise the element whose direct `<p>` children hold the most text. Drop `script`, `style`, `nav`, `header`, `footer`, `aside`, `form`, `figure` captions and share or related-links blocks first.
  - Reject results shorter than the existing summary or below a minimum length (for example 500 characters) as a failed extraction. [Threshold is a Guess.]
  - Expect good results on mainstream news sites and weaker results on unusual layouts. [Guess; measure on real pages.]
  - Character sets: assume UTF-8. Pages declaring another charset (for example ISO-8859-1) need converting or should be rejected with a message. [Verify what KOReader offers for conversion.]
- **Store**: `kofever_store.lua` gains a way to replace an article's text and mark it full (for example an item field `full = true`).
  - If switching back to the summary is wanted, keep the original as a second file (for example `<id>.summary.txt`). `Store:load`'s orphan clean-up, `removeItem` and `clear` must then handle both files, to keep invariant 5 in `AGENTS.md`.
  - Full text is larger; the cache size setting counts articles, not bytes, so a large cache of full articles uses more storage. Note this in the README. [Guess at typical size: tens of KB of plain text per article.]
- **UI** (`main.lua`): the extra button in the viewer's `buttons_table`, a progress message while downloading (with `UIManager:forceRePaint()`), and re-opening the viewer on the same article with the new text. All user-visible strings wrapped in `_()`.

### 1.5 Tests

- Extraction: add HTML fixtures under `tests/fixtures/` (a saved BBC article page, a blog post, a page with no clear article, a page with only navigation) and check the extracted text in `tests/run_tests.lua`. Saved pages are third-party content; keep them small and trimmed, or write synthetic pages that mimic the structure.
- Fetch: extend the fake HTTP layer in the test harness to serve pages, redirects (including http to https), errors and oversized bodies.
- Store: replacing text, the `full` flag, switching back, and clean-up of any second file.

### 1.6 Open questions

- Should fetching mark anything on the server? It should not; the article is already marked read when opened. Keep invariant 3.
- Should images be kept? Not in this version; the plugin shows plain text only.
- Per-site selector table: hard-coded in the plugin, or user-editable? Start hard-coded.

### 1.7 Acceptance criteria

1. On a summary-only feed (for example BBC News), tapping **Full article** with Wi-Fi on replaces the summary with the full article text.
2. The full text stays available after closing the viewer, restarting KOReader and turning Wi-Fi off.
3. Failures leave the summary in place and show a short message; KOReader never crashes or shows a raw Lua error.
4. Invariants 1 to 6 in `AGENTS.md` still hold, and the new code paths have tests.
5. README documents the button and the FreshRSS per-feed alternative.

---

## 2. Star articles

Status: not started.

### 2.1 Idea

A **Star** button in the article viewer. Tapping it keeps the article on the device and stars it on FreshRSS, the same way reads are queued offline and sent at the next sync. A starred article stays cached after it is read, and is shown in a **Starred** entry in the category list.

### 2.2 What the servers offer

- **Fever**: [Verified: FreshRSS `p/api/fever.php`]
  - `mark=item&as=saved&id=<id>` stars an item and `as=unsaved` removes the star. FreshRSS also accepts `with_ids=<comma separated ids>` instead of `id` to do several at once. [Verified, but this is not in the Fever spec, so other servers may not support it.]
  - `?api&saved_item_ids` returns the IDs of all starred items.
  - Each item from `items` already carries `is_saved` (0 or 1). KOFever currently ignores it.
- **Google Reader**: [Verified: FreshRSS `p/api/greader.php`]
  - `POST edit-tag` with `T`, `a=user/-/state/com.google/starred` (or `r=` to remove) and repeated `i` fields. This is the call `markReadMany` already uses, with a different tag, and it handles many items in one request.
  - `stream/items/ids?s=user/-/state/com.google/starred` lists starred item IDs, paged with the continuation token like the unread list.
  - Items from `stream/items/contents` list `user/-/state/com.google/starred` in `categories` when starred (`app/Models/Entry.php`, `toGReader`). [Verified]
- Other Google Reader servers (Miniflux, The Old Reader and others) probably behave the same way. [Guess]

### 2.3 Proposed behaviour

1. **Star button** in the viewer's `buttons_table`, showing **Star** or **Unstar** depending on the current state. The change is applied locally straight away and queued for the server.
2. **Offline queue**: a new `pending_stars` table in the cache index, mapping article ID to the wanted state (`true` or `false`). A later toggle of the same article replaces the earlier one, so only the final state is sent.
3. **Sync**: push `pending_stars` right after `pending_reads`. The clients get `markStarred(id, starred)` and an optional `markStarredMany(ids, starred)`, following the existing `markRead` and `markReadMany` pattern. Entries stay queued on failure.
4. **Pull stars from the server**: fetch the starred IDs at sync, download any starred article not yet cached, and update the `starred` flag on cached articles, so stars set in the FreshRSS web interface appear on the device. A local change still waiting in `pending_stars` wins over the server until it has been sent.
5. **Starred view**: a **Starred** entry in the category list, shown only when at least one article is starred, listing starred articles newest first. The usual viewer, Previous and Next buttons work from it.
6. **Cache rules**: starred articles are not removed by the cache limit or by pruning, even when read, and do not count toward the cache size. Unstarring makes the article ordinary again, so it is pruned at the next sync if it is read. Clear cache removes starred articles and pending stars too, with the confirmation text updated to say so.

### 2.4 Design

- Keep the client interface additive: `getStarredIds` (decimal ID strings), `markStarred`, optional `markStarredMany`. Update the interface list in `AGENTS.md`.
- Both clients must return an error rather than a partial starred list, as they must for unread IDs. Pruning of the starred flag depends on the list being complete.
- Store: an item field `starred`, `Store:setStarred(id, bool)`, and the `pending_stars` table. `Store:applyLimit` and the sync pruning step skip starred items. Add a new invariant to `AGENTS.md`: a star queued in `pending_stars` is never dropped until the server accepts it.
- Review invariant 4 in `AGENTS.md` (the cache limit drops read articles first): starred articles are now exempt.
- Fever `getItems` and the Google Reader item conversion fill in `is_starred` (Fever shape gains one field alongside `is_read`).
- No change to the rule that nothing is marked on the server except through the client for IDs in the pending tables.

### 2.5 Tests

- Fake Fever and Google Reader servers gain starred state, `saved_item_ids`, the starred stream and `edit-tag` with the starred tag.
- Star while offline, then sync: the server shows the star and the queue is empty.
- Star on the server, then sync: the article is downloaded and shown as starred.
- Failed push keeps the queue; a toggle replaces an earlier queued state.
- A starred article survives the cache limit and pruning; unstarring a read article lets the next sync prune it.
- Clear cache empties stars and the queue.

### 2.6 Open questions

- Should starred articles count toward the cache size? The plan says no, so a user who stars many articles can use more storage than the setting suggests. Reconsider if the starred set grows large. [Guess]
- Should stars fetched from the server be capped on the first sync? A large starred history would otherwise be downloaded in full. A separate cap, for example the newest 200 starred articles, is one option. [Guess]
- Fever servers other than FreshRSS may not accept `with_ids` for marking, so the Fever client should fall back to one request per item when the batched call fails. [Verify]

### 2.7 Acceptance criteria

1. Starring an article offline shows it as starred on the device and on FreshRSS after the next sync.
2. A star added or removed in the FreshRSS web interface appears on the device after the next sync.
3. Starred articles survive reading, the cache limit and pruning until they are unstarred.
4. A failed or interrupted sync never loses a queued star.
5. Invariants 1 to 6 in `AGENTS.md` still hold, with the new star invariant added, and the new code paths have tests.
6. README documents the button, the Starred view and the cache behaviour.

---

## 3. Optional image support

Status: not started. Needs investigation first; the first step is a prototype on a real device, not a full build.

**This must be a user option, off by default.** Today KOFever is text only (images appear as `[Image: ...]`), and that must stay the behaviour for anyone who does not switch images on. A user who leaves the option off must see no extra downloads, no extra storage use and no change in sync time. Every part of this plan is conditional on that setting.

### 3.1 Why it is an option and not the default

- **Storage and time**: a typical article can carry several images, often hundreds of KB each. A cache of 3000 articles with images could be hundreds of MB, on flash storage that is already shared with books. [Guess at sizes; measure on real feeds.]
- **Sync time and data**: the first sync already downloads articles 50 at a time. Images multiply the number of requests and the bytes. On a slow Kindle Wi-Fi connection this could turn a minute into many minutes. [Guess]
- **Privacy**: article text comes from the user's own FreshRSS server, but images come from the publishers' servers, and from trackers and ad hosts. Downloading them tells those hosts the device's IP address and when it synced. Many users run FreshRSS precisely to avoid that, so they should opt in knowingly.
- **E-ink**: many images are photos that look poor in grayscale, and decorative images add nothing. Text-only is a sensible default on this hardware. [Judgement, not measured.]
- **Memory**: a large image decoded on a low-RAM device can be slow or fail. [Guess; measure.]

### 3.2 What the servers give us

- Both APIs return the article body as HTML in one field (Fever `html`, Google Reader `summary.content`), with `<img>` tags pointing at the publisher's own image URLs. [Verified for FreshRSS: `p/api/fever.php` and `app/Models/Entry.php`.] Neither API sends image data; the plugin must fetch each image itself.
- FreshRSS does not proxy or cache images by default. [Verify: there may be an image proxy extension, and some feeds put the image in an enclosure or a media tag instead of the body.]
- The URL in an `<img>` is often not the one to use: lazy-loading sites put the real URL in `data-src` or similar and a placeholder in `src`, and many give a `srcset` of sizes. [Guess about how common this is; check real feeds.] Tracking pixels (1x1 images) and relative URLs also occur.

### 3.3 What KOReader gives us

- **`ScrollHtmlWidget`** renders HTML with images from a local folder. It takes `html_body`, `css` and `html_resource_directory`, which is passed straight to MuPDF's `openDocumentFromText`, so relative `<img src>` values resolve against that folder. [Verified: `frontend/ui/widget/scrollhtmlwidget.lua` and `htmlboxwidget.lua`.]
- **QuickRSS** already does this. It downloads each image into an `images/` folder, names it from a hash of its URL, rewrites the `src` to the local file name, strips `width`, `height` and `style` so the CSS controls the layout, and shows the article in `ScrollHtmlWidget`. [Verified: `qewer33/quickrss.koplugin`, `modules/data/images.lua` and `modules/ui/article_reader.lua`.] This is the closest working example.
- **News Downloader** has a global "Never download images" setting and an include-images choice per feed, which is the same kind of option as this plan. It prefers the 2x image from `srcset` when there is one and recognises png, jpg, gif and svg by extension. [Verified: `plugins/newsdownloader.koplugin`.] It downloads up to 10 images at once. [Verified, `MAX_CONCURRENT_DOWNLOADS`; whether that is wise on a Kindle is a Guess.]
- **`ImageViewer`** shows a single image full screen with zoom. [Verified to exist in `frontend/ui/widget/imageviewer.lua`; whether it suits tapping an image inside an article is not checked.]
- **`TextViewer`**, which KOFever uses now, is plain text only and cannot show images. [Verified by its use: it takes text, not HTML.]
- Whether MuPDF in KOReader displays WebP, and how it handles animated GIF and SVG, is not checked. [Verify] Many sites serve WebP, so this decides how much of the web images work.

### 3.4 Possible approaches

**A. Tap to load one image (smallest step).** Keep the plain-text viewer. Show `[Image: alt]` as today, and add an **Images** button that lists the article's image URLs and downloads and shows the chosen one in `ImageViewer`. Nothing is downloaded until the user asks, so cost and privacy impact are small. It needs Wi-Fi at reading time, so it does not help offline, unless the image is cached after first view.

**B. Download at sync, show in an HTML viewer.** Store the article as sanitised HTML, download its images during sync into a folder the viewer can use, and show it in `ScrollHtmlWidget`, as QuickRSS does. This is the full feature and the most costly. The viewer is a second code path to keep, and the Previous, Next, position and read-marking behaviour in `main.lua` would need to be rebuilt around it, since `TextViewer`'s button row would not be available. [Verify: whether `ScrollHtmlWidget` can sit inside the existing `TextViewer`-style button layout; QuickRSS wrote its own full reader of about 600 lines.]

**C. Build an EPUB or HTML file per article and open it in KOReader's reader**, as Wallabag and News Downloader do. [Verified: Wallabag downloads `export.epub` and News Downloader's `createEpub` builds one.] KOReader's own reader gives fonts, page turns and image zoom for free. It would break the article list flow (Previous and Next, the return to the list, marking read on open) unless those are hooked in, and each article becomes a file with its images. [Judgement]

A sensible order is to prototype B with a handful of articles on a Kindle, since it is the one with a working example, and decide from the measured size, speed and memory use whether A is a better fit. [Guess; this is a recommendation, not a finding.]

### 3.5 Proposed settings (all in the KOFever menu)

- **Show images**: checkbox, **off by default**. Everything below only applies when it is on.
- **When to download**: during sync, or only when an article is opened. [Only if approach B or C is chosen.]
- **Only on Wi-Fi**: skip images on a metered connection. [Verify: how KOReader reports connection type on Kindle; this may not be detectable.]
- **Image storage limit** in MB, separate from the article count. When it is reached the oldest images are removed first, and the article falls back to text.
- **Maximum images per article** and a minimum size, so a long gallery or a tracking pixel is skipped.
- Turning **Show images** off deletes the cached images straight away and returns to text only, with no effect on the articles themselves.

### 3.6 Design if built (approach B)

Keep the boundaries in `AGENTS.md`:

- **HTML conversion**: `kofever_html.lua` stays free of KOReader requires. It gains a second output mode that returns cleaned HTML plus the list of image URLs found, with `data-src`, `srcset`, relative URLs and tracking pixels dealt with. The existing plain-text conversion is unchanged and is used whenever images are off.
- **Image fetching**: a new `kofever_images.lua` (HTTP only, no UI) built on `kofever_http.lua`, returning `true, bytes, content_type` or `false, err` with the existing error kinds. It follows redirects with a cap, enforces a per-image size limit and uses the file-download timeouts. Never log image URLs together with credentials; image URLs are public, but follow the existing rule of logging only the method and URL.
- **Sync**: `kofever_sync.lua` must not do HTTP. It is given an image fetcher in `opts`, calls it after the article text is stored, reports progress through `opts.progress`, and treats any image failure as non-fatal. The article stays text-only and is retried at the next sync. A failed image never fails a sync and never removes cached articles or queued reads (invariants 1 and 2).
- **Store**: `kofever_store.lua` owns the image files, for example `kofever_images/<article id>/<n>.<ext>`. Removing an item removes its folder, `Store:load` deletes folders the index does not reference, and `Store:clear()` removes them all, so invariant 5 holds for images too. Turning the option off removes the folder tree. The index records only whether an article has images, to keep it small.
- **Cache limit**: the limit counts articles, so a separate byte budget is needed for images, as in 3.5.
- **UI** (`main.lua`): the new settings, the viewer path for HTML, and strings in `_()`. When images are off, the current `TextViewer` path is used and nothing changes.
- Update the data model and invariants sections of `AGENTS.md`, and the README, when built.

### 3.7 Tests

- HTML conversion: fixtures for plain `src`, `data-src`, `srcset`, relative URLs, a 1x1 tracking pixel, an `<img>` with no `src`, and an article with no images.
- Images off: sync makes no image requests at all and writes no image files (the key behaviour to protect).
- Images on: the fake server serves images, redirects, errors, an oversized body and a wrong content type; failures leave the text article intact.
- Store: image folders removed with the article, orphans removed on load, everything removed by Clear cache and by switching the option off, and the byte budget evicting oldest first.
- Sync interruption: a sync stopped halfway through images leaves a valid cache.

### 3.8 Open questions

- Which of A, B or C? Decide after the prototype in 3.4.
- Does WebP display? If not, how many articles lose their images, and is it worth converting or requesting another format? [Verify]
- Does hotlink protection (some hosts refuse requests without a matching referrer) break many images? A browser-like referrer header may help. [Guess; measure on real feeds.]
- Should the Starred articles in entry 2 keep their images even when the budget would remove them? [Guess: probably yes, once both exist.]
- How should images interact with the full-article feature in entry 1? Full articles carry more images, so the two will need to be designed together if both are built. [Guess]

### 3.9 Acceptance criteria

1. With **Show images** off (the default), behaviour, storage use and sync time are identical to today.
2. With it on, an article with images shows them offline, after restarting KOReader and with Wi-Fi off.
3. Image storage never exceeds the user's limit, and turning the option off removes all cached images.
4. A failed or interrupted image download never fails a sync, loses an article or loses a queued read.
5. Invariants 1 to 6 in `AGENTS.md` still hold, with images covered by invariant 5, and the new code paths have tests.
6. README documents the option, what it downloads, and the privacy and storage cost.

---

## 4. Generate newspaper

Status: not started.

### 4.1 Idea

A **Generate newspaper** menu item that turns the cached articles into one EPUB laid out like a daily newspaper, so a day's reading can be done in KOReader's own reader (fonts, page turns, progress, highlights) instead of article by article in the list. It mixes articles from the categories the user picks, carries a title and the date, and only includes articles from that date, with an option to reach back a day or two.

This is an optional extra. Nothing changes for users who never use it, and it adds no downloads: it is built only from articles already in the cache.

### 4.2 The result

- **Masthead**: the newspaper title (default for example "The Daily KOFever", user-editable), a date line such as "Tuesday 1 December 2026", and the number of articles. If the window reaches back more than one day, the date line shows the range.
- **Front page**: the lead story (opening text of the chosen top article) and a short list of the other headlines by section.
- **Sections**: one per selected category, in the order the user chose, each with a heading and its articles. An alternative **Mixed** layout interleaves articles across categories by time, with the category shown on each headline. [Decide when prototyping.]
- **Articles**: headline, a byline line giving the feed name and time, then the text. Long articles can be cut after a set length with a note that the rest is in KOFever. [Optional, off by default.]
- **Table of contents**: the EPUB navigation lists sections and articles, so KOReader's contents button jumps straight to a story.
- **Look**: serif body, large headline, thin rules between stories, small-caps section headings. Real multi-column newspaper layout is probably not possible. [Guess: KOReader's rendering engine does not do CSS columns; verify before promising it.] A single column that reads well on a small e-ink screen is the realistic target, and the "newspaper" feel comes from the masthead, sections, rules and typography.
- **Cover**: an EPUB without a cover image shows a generic icon in the file browser. A simple generated cover (title and date) would help but needs image drawing code. [Guess: possible through KOReader's drawing widgets; verify. Leave out of the first version.]

### 4.3 Which articles go in

- **Date window**: by default only articles published on the edition date, from local midnight to midnight. A setting **Include previous days** takes 0 to 3, so 1 means yesterday and today. The user suggested "a day or two"; the cap is a Guess and can be raised.
- The date used is the article's published time (`created`, from Fever's `created_on_time` and the Google Reader item time), already stored in the cache index. [Verified: AGENTS.md data model.] This is when the article was published, not when it was synced.
- **Time zones**: servers give Unix times and the window must use the device's local zone. [Verify that KOReader on Kindle has the right zone set; a wrong zone would shift the day boundary.]
- **Only cached articles**: the newspaper can only contain what the cache still holds. Read articles are removed at sync unless **Show read articles** is on, and the cache limit can drop older ones. So a newspaper generated after reading the day's articles may be short. Say so in the README, and show the article count before generating.
- **Categories**: a checklist like the one proposed for downloading, with **Uncategorised**, all ticked by default on first use and remembered. These are for the newspaper only and do not change what is synced.
- **Limits**: a maximum total and a maximum per section, so a busy feed cannot fill the whole paper. [Guess at defaults, for example 60 and 15.]
- **Empty edition**: if nothing matches, show a short message and write no file.

### 4.4 Output and files

The newspaper is written as an ordinary EPUB in a normal book folder, outside the plugin's own storage, so it can be opened, added to a collection or found in history directly from KOReader's file browser without going through KOFever.

- **Location**: a visible folder the user can pick with KOReader's folder chooser. The default is a `KOFever` (or `Newspapers`) folder inside KOReader's home folder, so the file browser lists it with the user's books. [Verify how to read the home folder setting, and what it is on a Kindle.] It is never written inside the settings directory (where `kofever_cache.lua` and `kofever_articles/` live) or the plugin folder, because those are not browsable and the plugin folder is replaced on update.
- **Independent of the cache**: once written, the file is a normal book. Clear cache, a server change and a plugin update do not touch it. Deleting newspapers is the user's choice, done in the file browser or by the old-edition setting below.
- **File**: `<title> - <YYYY-MM-DD>.epub`. Characters unsafe in file names are removed. Re-generating the same day replaces that file rather than adding a copy.
- **Old editions**: an option to keep only the last N newspapers and delete older ones made by KOFever. [Guess at default, for example 7; off is also reasonable.] Only files KOFever itself wrote are ever deleted, identified by a marker in the file's metadata or by name within its own folder, never by guessing, and never anything outside that folder.
- **Opening**: after generating, offer **Open now**, which opens the file in KOReader's reader. [Verify: the call used by other plugins, probably `ReaderUI:showReader(path)`.] The user can equally close KOFever and open the file later from the file browser, history or a collection.
- **Folder problems**: if the folder cannot be created or written to (read-only, full, missing after being deleted), show a short message naming the folder and write nothing. A half-written file is removed.

### 4.5 Reading state

Reading a generated EPUB gives KOFever no signal that an article was read, so by default **nothing is marked read**, which keeps invariant 3 in `AGENTS.md`. An option **Mark included articles as read** (off by default, with a confirmation naming how many) would set them read through the store, so the reads are queued and pushed at the next sync like any other. [Decide whether it is worth the risk of marking articles the user never reached.]

### 4.6 Building the EPUB

- KOReader already writes EPUBs from plugin code: News Downloader builds one with `ffi/archiver` (`Archiver.Writer`), adding `mimetype` first and uncompressed, then `META-INF/container.xml`, `OEBPS/content.opf` and `toc.ncx`, with a spine and a navigation point per page. [Verified: `plugins/newsdownloader.koplugin/epubdownloadbackend.lua`.] Copy that structure instead of inventing one.
- **Content**: KOFever stores plain text, so each article becomes paragraphs of escaped text. [Verify that paragraph breaks survive in the cached text.] HTML special characters must be escaped, and the full-width `& < >` substitution FreshRSS uses should be mapped back as `displayTitle` does for titles.
- **Metadata**: `dc:title` the newspaper title, `dc:date` the edition date, `dc:language`, and a creator of "KOFever". Setting the same series name on every edition would let KOReader group them. [Guess; verify the metadata key it reads.]
- **Validation**: check the output with an EPUB validator such as epubcheck on a desktop during development. [Verify: not part of CI.]

### 4.7 Design

Keep the boundaries in `AGENTS.md`:

- **`kofever_newspaper.lua`** (new): takes a list of article records (id, title, feed name, category, time, text) and an options table, and returns the EPUB's files as a table of path to content. No UI, no HTTP, no file I/O, and no KOReader requires, so it runs under plain LuaJIT in the tests.
- **Store**: `kofever_store.lua` owns the file reads. It gains a method that returns the articles in a time window with their text, optionally filtered by category. Other modules do not read `store.items` or the text files directly.
- **Writing the file**: a small piece in `main.lua` (or a thin helper) feeds the returned table to `Archiver.Writer` and writes it to the chosen output folder, not the settings directory. This is the only KOReader-dependent part.
- **UI** (`main.lua`): a **Newspaper** submenu with **Generate now**, **Title**, **Categories**, **Include previous days**, **Folder** and **Keep last N**, plus the opening and mark-read options above. Strings wrapped in `_()`. Never show a raw Lua error: wrap generation in `pcall`, log the detail, show a short message.
- **Settings**: a `newspaper` table in `kofever_settings.lua`. Update the data model section of `AGENTS.md` and the README when built.
- It must not run during or alter sync, and must not touch the cache apart from the optional mark-read.
- It works with the cache as it is today and benefits later from the other plans: full articles (entry 1) make better newspapers, stars (entry 2) could be an extra section, and images (entry 3) could be embedded. None is required.

### 4.8 Tests

- Date window: articles just inside and outside midnight, a window of one and two extra days, and a different local time zone.
- Selection: category filter, order of sections, per-section and total limits, an empty result.
- Output: the file set (mimetype, container, package, navigation, one page per section), escaping of special characters in titles and text, the full-width character mapping, and file name cleaning.
- Store: the window query returns text and skips articles whose text file is missing.
- Mark-read option: only queues reads through the store, and leaves queued reads intact.

### 4.9 Open questions

- Sections or mixed layout as the default? Try both on a device and look.
- How long should the lead story be, and how is it chosen: newest, longest, or from the first selected category? [Guess: longest recent article.]
- Should the title and masthead styling be user-editable beyond the title, for example a tagline?
- Should generation be offered automatically after a sync, for a morning edition? It would be a convenience, but it must stay opt-in. [Judgement]

### 4.10 Acceptance criteria

1. **Generate newspaper** produces an EPUB with the chosen title and the date, opens in KOReader, and has a working table of contents.
2. It contains only articles from the edition date, plus the previous days the user chose, from the selected categories.
3. It works fully offline, from the cache alone, and the EPUB opens from KOReader's file browser in its own folder with no need for KOFever.
4. Clear cache, a server change and a plugin update leave generated newspapers in place. By default generating changes nothing in the cache and marks nothing read on the server.
5. An empty edition or any failure shows a short message and never a raw Lua error.
6. Invariants 1 to 6 in `AGENTS.md` still hold and the new code paths have tests.
7. README documents the feature, its dependence on what is cached, and the date window.
