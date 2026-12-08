# Changelog — planning-document-search

Design decisions per revision, newest first. See `../CLAUDE.md` for the format and the
house rules. The **_Why_** lines are the point: they record the rationale so a future
editor understands the intent.

## Unreleased

### Changed — Chesterfield: `routine` → `fragile`, volume throttle recorded

- **`difficulty` is now `fragile`, with a `volume-throttle-429` quirk.** A user-directed
  retrieval of one 41-document major application, paced at 3 s, downloaded 13 files (about
  140 MB) and then got HTTP 429. The 429 came as an HTML "unusual traffic" page saved under
  the `.pdf` name. _Why:_ the old `routine` rating rested on one 64 KB download, and the
  profile's own quirk said documents were untested. The recipe works as written. The
  throttle is the limit, and it trips on volume, which a single-file test cannot show. The
  schema's definition of `fragile` ("works intermittently (… rate limits)") fits. `status`
  stays `tested-ok` because downloads verify. The new verification entry is `partial`
  because that run did not finish.
- **The quirk's workaround is a handover, not a retry strategy.** It says to stop on the
  first 429 and hand over the documents-tab link, pointing to the portal's own bulk
  download (25 documents per archive). _Why:_ the 429 page says outright that it detected
  automated queries. The skill's rule is to back off and not escalate. A large EIA
  application will not complete in one automated pass, so the honest guidance is the
  browser route.
- **The robots.txt record is corrected** from "disallows the search path" to `Disallow: /`
  for all agents, with no Crawl-delay. _Why:_ the profile understated it. A reader deciding
  whether to tell the user should see the real position.
- **The reference format example is now `CHE/YY/NNNNN/TYPE`** (it was `26/00661/TPO`). The
  portal's summary tab shows the `CHE/` prefix, and a simple search by the full prefixed
  reference resolves. _Why:_ the old example dropped the prefix, so a reference normaliser
  would have produced strings the portal does not use.
- **The quirk now records the reset window and a slow pace that worked.** After an hour,
  the other 28 files (about 480 MB) downloaded at about one file per 1 min 50 s with no
  further 429. The workaround still defaults to handing over the browser link. It gives the
  slow pace only for when the user asks automated retrieval to continue. _Why:_ the
  measurement makes "stop" less than the whole story, because a user who wants the files
  can have them without the site being pushed. But the 429 page explicitly names automated
  traffic, so a slow resume is a user choice, not the recipe's default.
- **The "search confirmed, documents untested" quirk is replaced** by a `documents` quirk:
  documents are on the portal tab (no external DMS), and rows reconcile with links. Non-PDF
  attachments use `/files/{hex}/` without `/pdf/`.

### Added — the coverage gap is closed: every GB council area now has an entry (#68)

55 skeleton entries, one for each remaining council area with no row at all. **The gap is
now 0 areas / 0 people** (it was 110 areas / 18.2M when #68 was written, and 55 / 5.83M
after batch 4). Registry: 334 → **389 entries**.

A skeleton entry is **deliberately marked as one** rather than dressed up as coverage:

- `status: untested`, `scriptable: null` — which this schema already defines as *not tested,
  attempt it and record the result*, explicitly **not** unreachable.
- `difficulty` and `last_tested` are **omitted rather than filled**. _Why:_ the existing
  convention was to write `difficulty: "routine"` on untested rows, which asserts the recipe
  works unmodified on a portal nobody has run. Omitting it says "unknown", and the enum has
  no null.
- A **`skeleton-entry` quirk** on every one, stating what was established (portal URL, and
  the vendor where the landing-page markup was conclusive) and what was not (the search
  chain, the documents route, file-GET gating, pacing, whether any document can be retrieved
  at all).
- `SKILL.md` now has a **Skeleton entries** passage in the fast path, so an agent that lands
  on one treats the recipe as a hypothesis, says so to the user, and records the outcome.

What was actually done per council: resolve the portal (PlanIt, or a council-site scrape
where PlanIt had nothing), then **one landing-page GET** to fingerprint the vendor from
markup. No retrieval, no download — hence `untested`.

Vendors found: 31 Idox, 9 DEF Atrium, 2 Agile, 2 Arcus, 2 Planning Explorer, 1 Ocella,
1 StatMap, 1 Tascomi, 6 unknown. **`vendor_verified` is true on only 39 of 55** — it is set
only where the *markup* confirmed the vendor, never where a URL pattern alone suggested it,
because the skill already records that a `publicaccess.*` hostname is not evidence of Idox.
The other 16 carry a `vendor-unverified` quirk.

### Fixed — three faults in the first pass of that survey, caught before anything was written

Recorded because each would have put a false fact in the registry, and the first two are
mistakes this skill's own text warns about:

- **Every Idox site was flagged as having a CAPTCHA challenge.** The classifier matched
  `captcha` anywhere in the page, and Idox ships recaptcha markup on its comment and
  copy-request widgets. 34 of 55 councils were affected. SKILL.md is explicit that
  *"recaptcha markup ≠ CAPTCHA enforced"* — the tool fell for the exact trap the skill
  documents. After the fix, **zero** of the 55 show a real challenge signature, and the
  profiles record `recaptcha markup present, which is NOT evidence of enforcement`.
- **Two Agile portals were classified as StatMap**, because the rule order tested StatMap
  first and an Agile page references a map layer. _Why the fix is ordering plus evidence:_
  Agile is identified by its host and the "Citizen Portal Planning" title together.
- **A Northgate Planning Explorer portal was classified as Idox**, because the classifier
  read only the body and ignored the URL — `/Northgate/PlanningExplorer` in the path is the
  stronger signal.

### Fixed — PlanIt fuzzy-match and stale-record cases found while resolving 55 councils (#68)

The batch-4 lesson that `auths=` is a fuzzy match earned its place several times over, and
each case is recorded in the affected profile rather than only here:

- **Name mismatches adjudicated on the host, not the label:** PlanIt calls Perth and Kinross
  "Perth", Shetland Islands "Shetlands", Orkney Islands "Orkney", Isles of Scilly "Scilly
  Isles", Nuneaton and Bedworth "Nuneaton". Each was accepted only because the *host* named
  the right council.
- **Two shared services found via the mismatch:** "South Norfolk Broadland" covers South
  Norfolk and Broadland; "South West Devon" covers South Hams and West Devon. Both are
  recorded on each constituent row with a `covers` list.
- **Nuneaton and Bedworth's PlanIt record is wrong twice over** — the host does not resolve
  (DNS failure) and the "Tascomi" label looks wrong; the council's own page points at an
  Idox vendor-cloud host, which serves a *login shell* rather than a register, so the base
  path is still unestablished.
- **West Lindsey could not be resolved at all:** PlanIt's StatMap URL 404s, the host root is
  a default IIS page, and the council site exposes no register link. Recorded as an entry
  with a `portal-not-resolved` quirk — a row that says "not found here, and here is where I
  looked" is worth more than no row.
- **Three councils PlanIt had no record for** (Telford & Wrekin in batch 4, Neath Port
  Talbot, Newcastle-under-Lyme, plus Comhairle nan Eilean Siar and Stratford-on-Avon) were
  resolved by scraping the council website.
- **Monmouthshire and Shetland timed out** (curl exit 28) while all 52 other hosts answered
  in the same run, so it is recorded as a host-level fault rather than as a local or
  IP-reputation problem.
- **Comhairle nan Eilean Siar states that documents on some applications determined before
  its November 2023 cyber-attack are unavailable** — a genuine `coverage` gap, so a missing
  document on an older case there is not a retrieval failure.

### Added — the tail, batch 4: the ten biggest areas with no registry entry (#68)

#68 says to re-run the population match before each batch, and doing so changed the target.
Matching the registry against ONS 2025 mid-year estimates (Nomis `NM_2002_1`, 346 GB areas
with a 2025 figure) put the gap at **65 areas / 7.65M people**, not the 110 / 18.2M the issue
recorded on 26 September — partly batches 1–3 landing, and partly because **11 areas were
never missing at all**, only unmatchable (see the next entry).

The ten biggest genuinely-missing areas were then run one at a time at 5 s or slower, every
download verified on magic bytes, size **and** extracted text:

- **6 `tested-ok`:** Stockton-on-Tees, Richmond upon Thames, Renfrewshire, West Lothian,
  Thurrock, Warwick.
- **2 `partial`:** Newport (register scriptable, documents on a SignalR store) and Telford &
  Wrekin (detail pages reachable by reference, no document route established).
- **2 `browser-only`:** North Lincolnshire (a "Bot Verification" interstitial) and Preston (a
  CAPTCHA on the search form itself). Neither challenge was defeated.

Registry: 324 → **334 entries**, `tested-ok` 213 → 219. Gap now **55 areas / 5.83M people**.

Three of these are worth reading as findings rather than rows:

- **Newport's document store is the same product as Bury's**, found in batch 3 — same script
  set, same `RunThirdPartySearch` endpoint, same SignalR-driven listing — but under a
  different app path (`/PublicAccess_LIVE/` vs `/AniteIM.WebSearch/`), with the string
  "AniteIM" absent from the markup. _Why it matters:_ path-based detection of this store
  fails, and it is now two of ~334 councils, so it will recur. `FOLDER1_REF` also differs:
  Bury's is an internal folder id, Newport's is the planning reference, so Newport's store
  link is constructible without scraping.
- **North Lincolnshire's challenge is invisible to a status-code check** — a 1.7 KB page
  titled "Bot Verification" under HTTP 200, no WAF string and no 403. Nothing of the portal
  is served behind it, so the vendor could not be fingerprinted at all.
- **Telford & Wrekin has no PlanIt `areas` record**, which is why it had no registry entry.
  Its `applics` records do exist and carry the detail-page pattern, which is the only reason
  it was resolvable.

### Fixed — the registry's ONS codes, which made the gap look bigger than it is (#68)

The coverage match is keyed on `ons_code`, and **11 areas counted as gaps while being fully
covered**: 10 rows carried no `ons_code` and Fife's was stale (`S12000015`; the current code
is `S12000047`). Glasgow, Cardiff and Swansea are all `tested-ok` and all read as missing.

- **Five single-authority codes corrected** from Nomis: Glasgow `S12000049`, Cardiff
  `W06000015`, Swansea `W06000011`, Pembrokeshire `W06000009`, Fife `S12000047`.
- **Five shared-service rows gained a `covers` list** (Adur/Worthing, Babergh/Mid Suffolk,
  Bromsgrove/Redditch, Greater Cambridge, Chiltern/South Bucks). _Why `covers` rather than a
  code:_ one `ons_code` field cannot hold two codes, so blank is correct on those rows and the
  constituent authorities need naming instead. Six areas still show as code-unmatched for
  exactly this reason, and that is now by design rather than a defect.

_Why this is filed as a fix rather than housekeeping:_ the wrong number was about to drive the
work. Without it, batch 4 would have started with Glasgow and Cardiff — two councils already
tested — and the issue's "110 areas / 18.2M people" would have kept being quoted.

### Fixed — PlanIt resolution lessons from batch 4 (#68)

- **`auths=` is a fuzzy name match that returns neighbouring councils.** `auths=Renfrewshire`
  also returned **East Renfrewshire's building standards** register, and `auths=Warwick` also
  returned **North Warwickshire** on a different product. _Why this is the dangerous kind of
  error:_ taking the first row puts you on the wrong authority's register and retrieval then
  succeeds perfectly, handing back the wrong universe of applications. The skill already warned
  about landing on the wrong *register*; it now warns about the wrong *council*.
- **An empty `areas` result is not evidence there is no portal — try `applics`.** Telford &
  Wrekin returned no areas record while applics gave both the host and a reference-keyed
  detail pattern.
- **A challenge can be a plain HTTP 200 page with an innocuous title**, so check the title and
  body size of the first response, not just the status code.

### Changed — `aniteim-websearch` widened after a second sighting (#68)

Renamed, coverage note updated to say the app path is per-install, and detection rewritten
around the script set and endpoint with an explicit "NOT detectable by app path" cue. _Why:_
the entry was written from one install and its headline detection cue was the path, which does
not appear at the second.

### Known, not fixed — two duplicate authority rows

`City of Edinburgh Council` / `Edinburgh City Council` and `The Highland Council` /
`Highland Council` are duplicate pairs: same portal URL, both `tested-ok`, each with its own
verification history and quirks. They inflate the entry count by two and a lookup can land on
either. _Why not merged here:_ merging means choosing which record survives and consolidating
two sets of quirks and verifications, which is a judgement call that does not belong inside a
coverage batch. Filed as a follow-up.

### Added — large authorities, batch 3: the survey's nine "returned nothing" records (#68)

The 2026-09-16 survey recorded eleven councils as "advanced search returned nothing". Two
(East Riding, Leicester) were resolved in batch 2; the other nine were re-run one at a time
at 5 s or slower, every download verified on magic bytes, size **and** extracted text.

**Every one of the survey's "returned nothing" records was wrong about the cause**, and the
causes were four different things:

- **5 `tested-ok`:** Carlisle, Exeter, Greenwich, Hammersmith & Fulham and **Dorset** — the
  one batch 2 could not reach because its site was down.
- **2 `partial`:** Blackpool and Bury. Both registers are fully scriptable; neither will
  give up a document.
- **1 `blocked`:** Exmoor National Park.
- **1 stays `untested`:** Lewisham, whose whole install returned HTTP 503.

Underscore keyVals (`_BLCKP_…`, `_BURY_…`, `_CARLI_…`, `_GRNW_…`) were the cause at four of
them, as #66/#67 predicted. Registry totals: `tested-ok` 208 → 213, `untested` 65 → 57.

The three that are not a simple pass are the interesting ones, because in each case
**something returned HTTP 200 and looked healthy while holding nothing**:

- **Blackpool `partial` — a third case of "no documents", distinct from the two the skill
  already documents.** No documents tab and no `externalDocuments` tab on any of four
  applications checked, and no link out anywhere on the detail page. Not an external store,
  not a permission denial: the documents are simply not published. _Why four applications:_
  one application legitimately having no documents looks identical, so a single check cannot
  tell "this case has none" from "this install has none".
- **Bury `partial` — the store's listing is not in the HTML.** Documents are on a separate
  AniteIM host whose rows arrive over a **SignalR hub** and render client-side, so
  `RunThirdPartySearch` returns 200 and a real page ("Documents for reference 73380") with
  zero rows to a plain client. _Why not reverse-engineer the hub:_ the skill's posture is to
  hand over a browser link rather than build something fragile against a real-time
  transport, and the ids needed for `Document/ViewDocument` exist nowhere else.
- **Exmoor `blocked`, with the cause honestly unresolved.** The disclaimer gate was cleared,
  but `/Search/Results` reported "Search Results (0)" under every combination tried — both
  date formats, three windows, with and without `AdvancedSearch`, no filter at all, and the
  homepage QuickSearch — and the weekly list rendered nothing either. The count is
  server-rendered, so the server is reporting zero. `Recaptcha.Key` is empty, so reCAPTCHA
  is configured but not enforced and is ruled out. _Why `blocked` rather than
  `browser-only`:_ nothing refused the client. Recorded with everything tried, so the next
  run starts from the end of this one rather than repeating it.

### Fixed — five silent-failure lessons from batch 3 (#68)

Each of these returned a clean HTTP 200 while being wrong, which is the class this skill
exists to catch.

- **Recipe C: read the tab list off the summary page; never construct the documents-tab
  URL.** On an install with no documents tab, `activeTab=documents` returns **HTTP 500**
  while the summary page 200s. _Why:_ a 500 on a constructed URL reads as a portal fault,
  and the actual finding — that tab does not exist here — is invisible. Following the site's
  own navigation makes the branch explicit.
- **Recipe C: the external store can be on the council's own website, with file URLs in
  `onclick` rather than hrefs.** Exeter's chain is register → `related-documents?appref=<HUMAN
  REF>` on `exeter.gov.uk` → files on `planningdocs.exeter.gov.uk`. _Why it matters twice
  over:_ the usual external-DMS tell is an unfamiliar vendor host, so a council-domain link
  reads as site chrome, and a filter that drops council links misses the store; and an href
  grep finds nothing because the URLs sit in `window.open(...)` calls.
- **Recipe C: vary the date window in BOTH directions before concluding anything.** The
  result set is capped, so one window is wrong at both ends: a month is "Too many results"
  at a large authority and empty at a small one. And at Hammersmith & Fulham three windows
  in the most recent quarter returned "No results found" while one fifteen months earlier
  returned a full page, documents and a verified download. _Why:_ an empty recent window is
  the most plausible-looking evidence that a portal is broken, and here it was nothing of
  the kind.
- **Recipe A: two generations ship under DEF Software and share no endpoints.** Dorset is
  the older ASP.NET WebForms build — `disclaimer.aspx` postback → `advsearch.aspx` (Telerik
  dates as field *pairs*) → `searchresults.aspx` → `plandisp.aspx?recno=` — and **its
  documents have no URLs at all**: each is a grid postback whose response body *is* the
  file. _Why this one bites hardest:_ every documented detection cue for this vendor is an
  MVC endpoint, and an href-shaped search for documents concludes there are none.
- **Recipe A: two more silent traps in newer MVC builds.** The gate can be
  `/Disclaimer/AcceptDisclaimer` (a plain form POST) while the documented
  `/Disclaimer/Accept` **404s**; and date inputs can be `type="date"`, which a browser
  submits as `yyyy-mm-dd` despite a `DD/MM/YYYY` placeholder — the wrong format is accepted
  and ignored, giving a clean zero.

### Added — `aniteim-websearch` vendor, and `def-atrium` widened (#68)

New document-host vendor entry for AniteIM WebSearch, alongside `idox-publisher-docs`, with
the SignalR problem recorded as its headline specialization. `def-atrium` is renamed and
extended to cover both generations. _Why:_ Bury's profile referenced a vendor id that did
not exist, and `def-atrium`'s description said "ASP.NET MVC" while a profile now points at a
WebForms install — a reader checking the vendor row would have been told the wrong thing.

### Changed — large authorities, batch 2: the ten large untested councils (#68)

Each council's vendor was re-fingerprinted and run end to end, one at a time. robots.txt
was recorded but did not gate testing. Every stop below was for an actual block.

- **5 `tested-ok`:**
  - Kirklees, Leicester and East Riding.
  - Brent, which has an underscore keyVal and uses the `|` separator.
  - Doncaster, whose documents are on an NEC store, `FileSystemId=DP`.
- **3 `browser-only`:**
  - Bradford: a Cloudflare block page on the first request.
  - Bristol: an Azure WAF 403 on the search POST.
  - Tower Hamlets: reCAPTCHA v3 on search and downloads.
- **Central Bedfordshire is `partial`.** Its document list comes from an open JSON API,
  but every file link asks for a Microsoft sign-in.
- **Dorset stays `untested`.** Its site was down for maintenance throughout the run, so it
  needs a fresh fingerprint when it is back.
- **Kirklees was mislabelled** Planning Explorer on the strength of `__VIEWSTATE`. It is
  a council-built WebForms register, and the vendor and recipe are corrected.
- **The survey's "returned nothing" records are all explained.** Brent and Tower Hamlets
  were the underscore keyVal. Doncaster was the external document store. Leicester was
  the path-form Atrium link. Kirklees's "Cloudflare" was a `cdnjs.cloudflare.com` script
  include.

### Fixed — lessons from batch 2 (#68)

- **Recipe C: the metadata separator varies (`·` or `|`), so split on the divider
  element.** _Why:_ batch 1's claim that `·` is universal was wrong on the next two
  installs checked (Brent 52 of 52 rows, Doncaster 36 of 36). A fixed-character rule in
  either direction fails silently at some installs.
- **Recipe C: read the advanced search's date fields from the form.** Bristol has no
  received-date field. _Why:_ an unknown field is ignored, not rejected.
- **Recipe C: reCAPTCHA v3 can be enforcing.** This is the exception to "recaptcha markup
  ≠ CAPTCHA enforced". _Why:_ at Tower Hamlets the documents tab still lists files while
  search and downloads are refused. A run that trusted the old rule would keep retrying
  a site that is refusing it.
- **Detection: `__VIEWSTATE` alone is not Planning Explorer.** Checklist: a
  `cdnjs.cloudflare.com` include is not a Cloudflare WAF. _Why:_ both produced wrong
  survey records (Kirklees).

### Added — large authorities, batch 1: 24 of the biggest missing councils (#68)

The 24 largest areas in Great Britain with no registry entry, by ONS 2025 mid-year
population, from Wiltshire (526k) to Warrington (215k). Each was run one at a time at 5 s
or slower, and every download was verified on magic bytes, size and extracted text.
robots.txt was recorded but did not gate testing: that was the user's decision for
registry runs. Bot challenges still stopped a run.

- **14 `tested-ok`, 9 `browser-only`, 1 `untested`.**
  - Browser-only: five Tascomi councils (Wirral, Newcastle, Waltham Forest,
    Stoke-on-Trent, Warrington), all behind an AWS WAF challenge, and three Arcus
    councils (Wiltshire, Salford, Rochdale).
  - Solihull stays `untested`: its portal host refused every connection, which looks
    like an outage.
- **The new unitaries.** West Northamptonshire and Westmorland & Furness each run one
  classic Atrium register. Westmorland & Furness covers the former Eden and South Lakeland
  areas, but not Barrow, which still uses its own planning hub. Cumberland still routes
  by former district, so its profile records the routing and verifies the Copeland-area
  register only. The legacy Allerdale, Carlisle, Copeland and Barrow profiles still point
  at live systems but are thin: untested, or with an unverified vendor. They are left
  for batch 3.
- **Committee systems** are recorded where found: Modern.gov at 19 councils, and CMIS
  hosts (id not established) at Walsall and Sunderland.

### Changed — vendor lessons from batch 1 (#68)

- **Recipe C: the result-metadata separator.** Batch 1 found `·` (U+00B7) at every Idox
  install it checked and wrote it in as the product's format. Batch 2 disproved that,
  and the recipe was corrected before release (see below).
- **Recipe D1 (SwiftLG): the `showImage` stub is what creates the MediaTemp file**, so it
  can't be skipped. The base path can also be `/swift/`. _Why:_ a constructed MediaTemp
  URL returns a sub-1 KB HTML page named `.pdf`, which is exactly the false download the
  size check exists to catch.
- **Recipe A (classic Atrium): links in `data-disabled-link`, duplicate listings, and a
  disclaimer cookie that arrives already expired.** _Why:_ each one makes a run look
  empty or short without any error.
- **Recipe G (Agile): ignore `DMS_URL` when `DMS` is SharePoint or local.**
- **Tascomi row:** the enforcing challenge was met at every install tested, which now
  includes several large metropolitan councils. _Why:_ Tascomi is where the biggest
  browser-only gaps now sit, and the vendor row should say so.

### Added — South East coverage: 21 new authorities, 8 untested resolved (#67)

Each council was run end to end, one at a time, at 5 s or slower. A download counted as
verified only on magic bytes, size and extracted text together (the #63 rule). Where a
committee system could be found in a request or two, it is recorded in
`portal.committee_papers`. No committee document was downloaded, so every `verified` there
is null.

- **21 new profiles and index rows.** 15 are `tested-ok`. 5 are `browser-only`:
  - Folkestone & Hythe, Milton Keynes and Reading run Arcus.
  - Rother has an AWS WAF challenge.
  - Portsmouth has an Azure WAF challenge.

  Reigate & Banstead stays `untested` because its host refused every connection.
- **The 8 untested profiles are resolved.** Crawley, Elmbridge, Fareham, Gravesham,
  Hastings and West Oxfordshire are now `tested-ok`. Brighton & Hove (Incapsula challenge)
  and Eastleigh (a Salesforce register) are now `browser-only`.
  - **Fareham was mislabelled** `def-atrium`. It is a bespoke ASP.NET register with a Case
    Tracker documents module. The vendor and portal URL are corrected.
  - **Three of the survey's failures were retrieval bugs, not portal facts.** Hastings
    was "returned nothing" because of the underscore keyVal, Crawley was "empty" because
    of path-form Atrium links, and Brighton was "no date field" because of an
    Incapsula challenge.
  - Stale quirks that a verified download now contradicts are dropped. Each verification
    note names what was dropped.
- **Elmbridge's robots.txt disallows the register to a named list of AI agents,
  ClaudeBot and anthropic-ai among them.** It is recorded in `robots` and in a quirk that
  tells the user before documents are handed over. _Why record it rather than skip the
  council:_ the skill's position is that a user-directed retrieval is not crawling, but
  that position requires telling the user. A named exclusion is a stronger signal than a
  default disallow, and a reader should not have to rediscover it.
- **Lewes no longer claims to cover Eastbourne.** Eastbourne applications are on their own
  Civica register (`APPPlanCase`, reference-keyed, API on a separate host), and a week of
  the Lewes Idox held only Lewes references. _Why:_ with both rows claiming Eastbourne, a
  lookup could land on a portal that does not hold the case and report it absent.
- **Sevenoaks index row re-derived.** #65 changed the profile (`fragile`, tested
  2026-09-20) but not its row. The index is derived from the profiles, so the row is
  brought into line.

### Changed — vendor lessons from the South East run (#67)

- **Recipe A: a newer DEF Atrium build.** It runs on ASP.NET Core with a disclaimer form
  and reCAPTCHA on search, and serves files base64-encoded from
  `POST /Document/GetFileBinary`. It was seen at Vale of White Horse and South
  Oxfordshire. _Why:_ Recipe A as written finds no `/Document/Download` links there and
  reports no documents, which is a silent failure. The recipe says not to script the
  reCAPTCHA search, and to reach the detail page from a known reference instead.
- **Recipe A: path-form detail links** (`/Planning/Display/<REF>`). _Why:_ they caused
  Crawley's false "empty".
- **Recipe B: the honoured search field goes with the `refType`**, and the page script
  names it. Lewes and Eastbourne are separated in the keying-scheme notes. _Why:_ the
  earlier text treated them as one install, which the Eastbourne run disproved.
- **Recipe C: underscore keyVals are a pattern, not a one-off.** They were found at
  Hastings and New Forest as well as Guildford.
- **Recipe G: Agile's `DMS` setting can be `LOCAL`**, which behaves like `SHAREPOINT`.
- **Checklist: a TLS error from a missing intermediate certificate is fixed with the OS
  trust store, never by turning verification off.** _Why:_ Woking omits its intermediate
  certificate. Disabling verification is the quick fix, and it is the wrong one.

### Added — committee papers are a second source, handled once (#66, #67)

- **A "Committee papers" section in `SKILL.md`, with a generic Modern.gov route.** Meeting
  list (`ieListMeetings`) → agenda (`ieListDocuments`) → `documents/s<N>/` item papers and
  `documents/g<N>/` meeting papers, plus the `mgWebService.asmx/GetCommittees` call for
  finding a committee id. Checked against Kingston, Mid Sussex, Surrey Heath, Guildford and
  Adur & Worthing, with one document downloaded and verified by magic bytes. _Why:_ at six
  South East and London authorities the committee report, update sheet or minutes are on
  the committee system and not on the portal. The route is the same product each time, so
  it belongs in the skill once (rule 2), with only the host and committee ids per profile.
- **An optional `portal.committee_papers` object in the profile schema** (`vendor`, `url`,
  `committees[]`, `on_portal`, `verified`, `note`). _Why:_ the Kingston change had to put
  the host and committee id in a quirk's free-text `detail`, which no tool can read.
  `committees` is an array because authorities split planning committees (Mid Sussex has
  two current; Adur & Worthing has one per council). It sits beside `document_host`
  because it is the same kind of fact: another system that holds part of the record.
- **Checklist: don't record a committee report as missing until the committee system has
  been checked.** Resolve, then load, step 3 now points at `portal.committee_papers`.
  _Why:_ this is the silent failure both issues describe. The retrieval looks complete and
  reports "no officer report".
- **Profiles now carrying `committee_papers`:** Kingston (moved out of the quirk text),
  Mid Sussex, Surrey Heath, Guildford, Adur & Worthing. Ealing is named in #67 but no host
  or committee id was recorded, so it is left for a run that checks it.

### Fixed — searches that report nothing when something is there

- **Recipe C's keyVal grep missed a whole install.** Step 3 matched `keyVal=[A-Z0-9]+`.
  Guildford's keyVals look like `_GUILD_DCAPR_214647`, so a search returning 42 results
  read as returning none. That is why the 2026-09-16 survey recorded Guildford as "returned
  nothing". The grep now matches up to the next separator, and the gotcha is recorded.
  _Why it matters beyond Guildford:_ 12 other profiles carry the same survey result, and
  some may be the same false negative. They need re-running, which is out of scope here.
- **Recipe C: a single "No results found" is not evidence of absence.** On two installs an
  advanced search returned a normal empty page that a fresh session corrected. The recipe
  and checklist now say to retry once on a fresh session and run a date-only control
  search first. _Why:_ this generalises the Mid Sussex stale-`_csrf` quirk. The cause was
  not isolated at the other two installs, so the fix is procedural (fresh session plus a
  control search) rather than a check on one cause.
- **Recipe C: slow pacing can outlast the server's keep-alive.** At Guildford, a Python
  session reusing one connection at 5 s spacing failed twice with "Remote end closed
  connection". With `Connection: close` the same run completed. _Why record it:_ the
  error reads like a block, and the natural response of slowing down makes it worse.
  Horsham reports the same error (#67), but a 7 s run there worked either way. So the
  Horsham profile mentions this as a thing to try, not as the cause.
- **Checklist: RTF.** Committee reports can be RTF (Chichester). The magic-byte item now
  says to read text from every format received. _Why:_ PDF-only extraction records such a
  report as unreadable.

### Changed — South East profiles, from use in September 2026 (#67)

Recorded from repeated paced retrievals reported in #67. Where a fact was re-checked for
this change, the verification entry says so. Where it was not, the entry says it was
reported and not re-run.

- **Chichester: pacing 6 s → 10 s.** It returned 429 at 6 s after about a dozen requests
  on two separate days, and ran clean at 10 s. Also added quirks for RTF committee
  reports, the "copy of original decision notice" on discharge tabs (an `identity` trap
  for description-based classifiers), and a false-empty advanced search.
- **Adur & Worthing: document and committee hosts recorded.** `docs.adur-worthing.gov.uk`
  was confirmed live (80 rows for a sample reference). `democracy.adur-worthing.gov.uk`
  has Adur (139) and Worthing (168) planning committees. The `<dms-host>` placeholders in
  the endpoints are replaced. Added a 3 s pacing block, a quirk for deemed-discharge
  letters filed as "Decision Notice", and a false-empty-search quirk.
- **Horsham: search-host connection drops, and month-first dates in the document store.**
  Pacing is raised from 5 s to 7 s for searches.
- **Mid Sussex: committee ids.** There are two current committees: District Planning
  Committee 138 and Planning Committee 285. A quirk records that store copies of committee
  reports are often image-only while the committee system has text-layer copies.
- **Surrey Heath: committee papers off-portal** (Planning Applications Committee 129).
  `difficulty` is now `quirky`. The stale "documents untested" quirk is dropped, since its
  own log records a verified download.
- **Guildford: `untested` → `tested-ok`.** Verified end to end with a PDF download. Added
  quirks for the keyVal format, the keep-alive drop and the committee papers.
- **Dropped the generic `documents-tab-empty` quirk at Adur & Worthing, Horsham and Mid
  Sussex.** _Why:_ each profile already has an `external-dms` quirk that explains the empty
  tab, and each has a verified download from the store. The generic quirk was the survey
  misreading the external-DMS variant as missing documents. Kept alongside the specific
  explanation, it contradicted it.

### Changed — Royal Borough of Kingston upon Thames profile

- **Added the `committee-papers-off-portal` quirk (`silent: true`), with the Modern.gov
  route.** Committee reports, late material and minutes are not on the Idox documents tab.
  They are on the committee system, Planning Committee `CId=138`. _Why:_ a retrieval that
  stops at the Idox tab records "no officer report" for a committee-determined major
  application when one exists. That is a silent coverage failure, and it skews any analysis
  that relies on what the decision-maker was told. The route is authority data (host,
  committee id), so it goes in the profile. A generic Modern.gov recipe would belong in
  `SKILL.md` and is left for a separate change.
- **Added the `rate-limit-at-3s` quirk and a `pacing` block (5 s minimum), and raised
  `difficulty` from `routine` to `quirky`.** _Why:_ consecutive application-detail requests
  at 3 s spacing drew repeated 429s, while 5 s was stable across some 40 applications'
  documents tabs and downloads. A profile reading `routine` with no pacing note
  under-describes what a run meets. The WAF was already recorded, but only as passive.
- **Dropped the stale `search-confirmed-documents-untested` quirk.** _Why:_ the profile's
  own verification log already recorded a verified download, and a further run downloaded
  documents for about 40 applications. As with the Sevenoaks change, a quirk saying
  "untested" next to logged successful downloads trains the reader to discount quirks. The
  index row's `difficulty` and `last_tested` are updated to match the profile.

### Fixed — magic bytes verify the container, not the content (#63)

An Idox install under load was observed returning its "Too Many Requests" page **as a
valid PDF**: 21 consecutive file GETs produced an identical 1,164-byte `%PDF-` file
holding the rate-limit notice. HTTP status, content type and magic bytes were all
indistinguishable from a real download, so **the verification the skill recommended
actively passed on 21 files containing no document**. It was caught only by noticing the
identical byte-size — luck, not method.

This is a worse failure than the HTML-under-a-`.pdf`-name case already documented, because
there the check fires. A run that stopped at magic bytes would have reported a successful
retrieval of documents it did not have — a silent failure, the class this skill takes most
seriously.

The checklist now adds three cheap checks alongside magic bytes: **size** (under ~5KB on a
major application is suspicious; identical sizes across different documents is
near-conclusive), **extracted text** greped for rate-limit and error strings, and
**reconciliation of count *and* total bytes** against the documents tab's row count. The
two passages that recommended magic bytes in isolation now say they are necessary but not
sufficient and point here. _Why:_ the three checks are close to free and each fails
independently of the others; the underlying lesson — a file on disk is not evidence you
have the document — is stated so it generalises past this one vendor.

### Added — concurrency includes your own background jobs (#63)

The one-connection-per-host rule now says explicitly that a background download batch
running alongside interactive requests is a breach. _Why:_ the rule was already stated and
was still broken in the run above, because each half looked compliant on its own. That is
how an agentic run will typically breach it, so the rule has to name the case.

### Changed — Sevenoaks District Council profile (#63)

Added the `rate-limit-served-as-pdf` quirk (`silent: true`), raised `difficulty` from
`routine` to `fragile`, and recorded the 2026-09-20 run. Dropped the stale
`search-confirmed-documents-untested` quirk, which the profile's own verification log had
already contradicted with a verified download. _Why:_ a profile reading `tested-ok` /
`routine` with no rate-limiting note under-describes what a run will actually meet, and a
quirk that says "untested" next to a logged successful download trains the reader to
discount the quirks.

### Fixed — `scriptable` is tri-state: `null` (untested) is not `false` (unreachable)

The harvest set `scriptable: false` on all 81 untested authorities, and the skill said
*"if `false`, do not start an automated run"*. **The skill would therefore have refused to
attempt 81 councils it had simply never tested**, treating *unknown* as *known to fail* —
the exact conflation the rest of this revision exists to prevent, introduced by the
revision itself.

`scriptable` now has three states: `true` verified, `false` tried and could not,
**`null` not tested — attempt it and record what happens**. The validator enforces the
pairing with `status`, so it cannot regress silently, and the skill is told to **say** it
is attempting an untested council, so an odd result reads as "first attempt here" rather
than "the tool is broken". _Why it matters:_ most authorities are `null`, and flattening
that into `false` turns a registry of what works into a list of reasons not to try.

### Fixed — a hostname is not a vendor, and a working download is not the right register

- **Two authorities on `publicaccess.<council>.gov.uk` hostnames were labelled Idox and
  are not**: one is **Arcus** (`…/s/register-view?c__r=Arcus_BE_Public_Register`), one is
  **Tascomi** (`…/index.html?fa=search`). The survey's fingerprint matched the *hostname*.
  _Why this is worth a rule rather than a fix:_ councils migrate portal products and keep
  the host, so any detection pattern that can match a hostname will quietly assign the
  wrong recipe — and a wrong recipe fails in the way that looks like a portal fault.
  Recipe C now says so, and both profiles carry the finding.
- **One authority's recorded Idox URL is its building standards register.** Retrieval
  worked perfectly and returned the wrong universe of applications. Flagged, and Recipe C
  now warns that a successful download is not proof you are on the planning register.
- **Idox base paths: six known variants become eleven**, including `/online/`, `/Online/`
  (paths can be case-sensitive), `/newplanningaccess/` and `/publicaccess-live/`, five of
  them on authorities verified end to end. The list is now stated as open.

### Verified — the skill retrieves real documents for known applications

Three applications, two vendors, three retrieval shapes, following the skill as written —
index lookup, then profile, then recipe:

| Application | Route | Result |
|---|---|---|
| A Mid Sussex major | Idox → **external DMS** (`FileSystemId=DM`) | 127 documents listed, PDF verified |
| A Blaby outline | Idox standard (Recipe C) | 11 documents, docx verified |
| A Welwyn Hatfield change of use | Atrium (Recipe A) | 51 documents, PDF verified |

The Mid Sussex case is the one worth noting: the profile's `silent: true` quirk says there
is **no documents tab**, so the run went straight to the external DMS with the right
`FileSystemId` and never touched the tab that returns "Permission Denied" under a 200.
That is the whole point of the restructure working as intended — the recipe supplied the
method, the profile supplied the one fact that would otherwise have produced a clean-looking
run with zero files.

### Changed — the non-Idox estate: 23 ruled out from evidence, 22 Atrium tested

- **23 authorities settled without sending a single request.** The landing-page survey had
  already measured what was needed. **13 Tascomi installs answer HTTP 202 with AWS WAF
  challenge headers** — 13 of the 14 surveyed — so they are `browser-only` with
  `bot_protection` recording the challenge and a browser route. **11 Arcus installs all
  answer 200** and are `browser-only` for a different reason: the 200 is a Lightning shell
  with no anonymous API behind it. _Why the distinction matters:_ Arcus carries
  `bot_protection: null` deliberately. Nothing is challenging the client, and recording a
  block there would imply a workaround exists. One is refusal; the other is architecture.

- **Atrium (Recipe A) tested end to end: 8 of 22 verified.** A much lower rate than Idox's
  76%, and the failures name their own causes: **6 installs are not mounted at the site
  root**, so Recipe A's root-relative `/Search/Results` 404s or the anti-forgery token is
  absent; 4 applications carried no document links; 3 July windows were empty; 1 refused.
  The mount path is a per-install fact and is recorded as an open question rather than
  guessed at.

- **Recipe A's required-field trap answered generally.** The `/Search/Results` POST
  validates a per-council `[Required]` field set and 500s if one is missing. Rather than
  enumerate them, the check reads the search form and **echoes back every field it
  contains**, overriding only the dates — which is what a browser does and is
  install-agnostic.

### Fixed — recipe and vendor had drifted apart on 16 profiles

Correcting a vendor from the survey's fingerprint left the **old recipe** in place, so 16
profiles pointed at the wrong call chain — one `def-atrium` install carried Recipe D2
(Northgate Planning Explorer), another Recipe C (Idox). _Why it matters:_ a wrong recipe
fails in exactly the way that looks like a portal fault, which is the failure this whole
restructure exists to make visible. Corrected, and **the validator now enforces
vendor→recipe consistency**, so it cannot drift again.

### Fixed — 24 Atrium portal URLs pointed at a disclaimer or a search form

PlanIt indexes whichever page it found — a `/Disclaimer?returnUrl=…` gate, a
`/Search/Advanced/` form — and Recipe A addresses `/Search/Results`,
`/Disclaimer/Accept` and `/Document/Download` **from the site root**. The earlier URL
normalisation only understood Struts `*.do` paths and left these untouched. This is the
second distinct instance of the same underlying fault in this revision: **`portal.url`
must be the base the recipes append to, and a directory's idea of a "planning URL" is
not that.** Worth stating as a rule rather than fixing twice.

### Added — 134 authorities verified end to end

A one-off exercise: for every Idox authority, an advanced search over **1–31 July 2026**,
the first result, its documents tab, and **one file downloaded and checked by magic
bytes**. Four requests per authority, 2 s apart. The files were discarded — the point was
to prove the path, not to collect documents.

**176 checked, 134 verified (76%).** `tested-ok` now stands at **158 of 279 profiles**,
139 of them carrying `verified_download: true`.

- **The advanced search's date field varies per install, and this is the single most
  reusable finding.** 135 offer `date(applicationReceived…)`; **25 offer only
  `date(applicationValidated…)`** — roughly one in six. Posting a field the form does not
  have returns **HTTP 500**, which reads as a portal fault rather than a bad parameter,
  and would cost anyone building on Recipe C an afternoon per council. Now recorded on
  every authority as `endpoints.params.advanced_search_date_field`, with a named quirk
  where `applicationReceived` is absent. _Why it belongs in the profile:_ the call is
  vendor-level, the field name is not.

- **Failures are recorded as what they were, not flattened into "broken".** 18 documents
  tabs empty, 11 errors, 10 empty July windows, 3 session failures — four different facts
  with four different fixes. _Why:_ an empty search window is not a retrieval failure at
  all, and calling it one would put a working portal on a do-not-use list. Each carries a
  quirk saying one application was sampled, so it is a signal rather than a verdict.

- **File types vindicate a warning already in Recipe C.** 126 PDFs, but also 3 docx, 3
  JPEGs, an RTF and a PNG. The recipe already says non-PDF attachments omit the `/pdf/`
  path segment and that magic bytes must be checked per file; 7 of 134 downloads would
  have caught out anyone who assumed PDF.

### Fixed — 54 stored portal URLs were search pages, not register bases

PlanIt publishes `…/search.do?action=advanced` as its `planning_url`, and the landing-page
survey's redirect-following compounded it. The recipes **append** paths to `portal.url`,
so every one of those produced `…/search.do?action=advanced/search.do?…` and a 500.

_Why this is worth its own entry:_ it is the same failure shape as everything else in this
revision — **a stored value that looked entirely reasonable and silently broke a
downstream step**. It would have made a large slice of the registry quietly useless, and
it surfaced only because something finally tried to *use* the data rather than read it.
Struts-family URLs are now normalised to the register base.

### Changed — every portal surveyed once: 279 profiles, 248 vendors fingerprinted

A one-off survey, one GET per authority at 2 s spacing, identifying itself as a survey
with a contact address. It establishes what a landing page honestly can — the portal is
reachable, at which final URL, behind what if anything, running which product — and
nothing it cannot. **No profile became `tested-ok`**: that means a document downloaded
and checked by magic bytes, and this survey downloaded none.

- **248 of 279 vendors are now established by fingerprint** rather than by a directory
  label, and **19 were wrong and are corrected**. _Why:_ PlanIt's `scraper_type` is a
  hint this skill already records as stale at one authority and wrong at another; the
  survey put numbers on it. A wrong vendor means the wrong recipe, which fails in a way
  that looks like a portal problem.
- **31 portal URLs corrected** from redirects — migrations and wrong base paths, the
  commonest cause of a failed run and invisible without knocking on the door.
- **A vendor-level finding: 13 of the 14 portals answering `202` are Tascomi**, all
  serving an AWS WAF managed challenge. _Why it matters:_ that had been recorded as a
  per-council fact at one authority. It is a property of the product, so it belongs in
  the vendor entry, and a caller meeting a `202` from a Tascomi install should read it as
  the challenge rather than as an empty result.
- **108 portals show WAF signals while serving the landing page normally.** Recorded as
  quirks, **not** as `bot_protection`. _Why:_ that field means *stop*, and nothing
  refused us. Conflating "a WAF exists" with "we were blocked" would tell callers to
  abandon portals that work.
- **Only 3 of 28 non-serving portals recovered with a browser User-Agent.** _Why it is
  worth recording:_ the cheap explanation for a 403 is UA-fussiness, and it was wrong in
  25 of 28 cases. `ua_sensitive` is kept as its own fact so nobody re-litigates it.
- **Three authorities do not resolve because they no longer exist** — abolished in local
  government reorganisation in 2020 and 2023, their functions transferred. They are
  recorded as `broken` with an `authority-abolished` quirk naming the successor, and
  kept rather than deleted: directories including PlanIt still list them, and people type
  historic names. _Why this shape:_ "the council was abolished, go to X" is a complete
  answer; "unreachable" is not.
- **A fingerprint never overwrites researched material.** Where the survey disagreed with
  a vendor established by hand, the recorded value was kept and the disagreement logged
  for a human. _Why:_ the survey's patterns are deliberately broad and can false-positive
  on a common word — one did, against a carefully researched profile. A crude regex does
  not get to overrule a person.
- **Three duplicate profiles removed**, all authorities already covered by a shared-portal
  profile. The dedup had matched on `covers[]` but PlanIt's short area names normalise
  differently. No duplicate ONS codes, which is the check that would have mattered more.

**Coverage after the survey:** 279 profiles covering 291 distinct authorities — 241
England, 20 Scotland, 17 Wales, and one register serving all 11 Northern Ireland
authorities. 258 carry an ONS/GSS code. **Idox is 179 of 279 (64%)**, which is the first
measured figure this skill has had for a share it previously cited as "commonly ~60%+".

### Added — national coverage: 43 profiles to 282

- **239 authorities harvested from data already collected, with no portal traffic at
  all.** Two joins: 106 Idox portals confirmed by an earlier national probe, and 133 more
  from PlanIt's planning-areas directory. _Why:_ the skill's commonest failure is not
  "could not download" but "did not know the council", and that half is fixable from
  existing data. Coverage of *identity* — name, aliases, ONS/GSS code, portal URL, a
  vendor hint and the applicable recipe — now spans most of the UK.

- **Everything harvested is `status: untested` with `scriptable: false`.** _Why:_ this is
  the whole discipline of the exercise. A portal URL is not a tested retrieval, and 282
  rows that *looked* verified while 239 were joins would be exactly the false-coverage
  failure this repo takes seriously elsewhere. The honest claim is "we know where this
  council's register is", and that is what the data says.

- **`portal.vendor_verified` and `portal.vendor_source` added.** _Why:_ a fingerprinted
  vendor and a guessed one are different claims, and at 282 rows the difference decides
  whether a run starts with the right recipe. The 106 Idox rows are `true` — a probe
  confirmed the advanced-search form. The 133 PlanIt rows are `false`, because PlanIt's
  `scraper_type` is a hint this skill already records as stale at one authority and wrong
  at another; each carries a `silent: true` quirk saying so, since choosing a recipe from
  an unverified label fails in a way that looks like a portal problem rather than a
  wrong-recipe problem.

- **The search-confirmed councils say what was and was not tested.** The 106 Idox rows
  carry a quirk recording that the survey exercised the advanced search successfully and
  **downloaded no documents at all** — so the documents tab, any external DMS and the
  file-GET gating are unverified there. _Why:_ "the search worked" and "retrieval works"
  are different findings, and conflating them is how a registry starts lying.

- **`retrieval.robots` populated where known** — for the Idox set, from a survey that
  read all 116 `robots.txt` files. Eight in ten disallow the search path.

### Known gaps at this revision
- **PlanIt holds 421 planning areas; 210 were fetched.** The remainder stopped at a `429`.
  The cause was ours: a first attempt paginated with a parameter PlanIt silently ignores,
  so 22 requests all returned page one and spent the budget for nothing. The correct
  parameter is `page=N`. Recorded here rather than quietly retried, because it is the
  second time this workspace has rate-limited a volunteer-run service by going too fast,
  and because a filter silently ignored is precisely the failure class this skill warns
  about everywhere else.
- **Tested coverage is unchanged at 43.** Validating the other 239 end-to-end needs the
  search path, which most portals' `robots.txt` disallows — and a systematic sweep across
  authorities is crawling by this skill's own test, whoever benefits from it. That is a
  decision to take deliberately, not a gap to close quietly.

### Changed — responsible use: `robots.txt` scoped to enumeration

- **`robots.txt` is honoured for enumeration and sweeps; a retrieval a person has
  directed is treated as that person's own access, not as crawling.** _Why:_ the skill
  previously said only "respect each portal's `robots.txt`", and that sentence could not
  survive contact with the data — **105 of the 116 Idox portals surveyed disallow the
  search path** for an identifying user-agent. Read absolutely, the skill could not
  retrieve a document from most of the country's planning registers on behalf of the
  person entitled to inspect them, while a human doing the identical thing by hand two
  minutes later would be unremarkable. `robots.txt` is a convention addressed to
  **crawlers and indexers** — systems traversing a site on their own initiative — and an
  AI-assisted human is still a human exercising a right of public inspection. The fact
  that a tool formats the HTTP request is not what the convention is about.

  **The test recorded in the skill is initiative, not technology**: one named application
  for one person, now, is human-directed; enumeration, sweeps, monitoring, whole-register
  harvests and cross-authority dataset building are crawling however they were invoked,
  and `robots.txt` governs them in full, `Crawl-delay` included. The line is drawn at
  *who decided to make the request*, because that is the only line that does not collapse
  under restatement.

  This was a deliberate decision, recorded here rather than left to drift, and it is
  bounded by four things that did **not** change:
  - **It is not a volume allowance.** Pacing binds as before, and is now stated in
    numbers rather than left to judgement (below).
  - **The bot-challenge rule is untouched and absolute.** A challenge is the site
    actively refusing this client; stop and hand over a browser link.
  - **Terms of use outrank `robots.txt`.** Where a portal's terms expressly prohibit
    automated access, that is specific and deliberate in a way a default `robots.txt`
    often is not, and it is honoured.
  - **"User-directed" means what the user asked for** — that application and its chain,
    not the register around it.

- **The user is told, and can say no.** Where a portal's `robots.txt` asks automated
  clients off the path, the skill now says so when handing the documents over, explains
  why it proceeded, and offers the browser link instead. _Why:_ this is a judgement made
  in someone else's name, on a public record that carries that name — so it is not a
  decision to take silently on their behalf. A person who would rather click the link
  themselves is entitled to that choice, and the skill stops if they ask it to.

- **Rate limits stated in numbers.** At least 2 s between requests to one host and 5 s
  where a portal has shown strain; one connection at a time; **`Crawl-delay` honoured even
  on a user-directed fetch** where it exceeds that; a second `429` is a full stop; and
  PlanIt, being volunteer-run, keeps its own slower pace with a `429` as a hard stop.
  _Why:_ the pacing is what makes "one member of the public" true rather than rhetorical.
  A person does not issue forty requests a second, and a claim to be acting as one is only
  as good as the behaviour behind it. "Be a good citizen" was doing too much work as a
  principle with no numbers attached.

- **`retrieval.robots` added to the profile schema**, and backfilled on the ten
  authorities where a survey had already established it. _Why:_ the position should be
  visible in the data rather than inferred at run time, both because it is what the
  disclosure above is based on and because a reader should be able to see that most
  planning portals disallow the search path without going and re-fetching 116
  `robots.txt` files. `allowed: null` is distinct from `false` — not determined is not
  the same as permitted.

### Changed — the registry is now an index plus 43 per-authority profiles (#41)

`planning-portal-registry.json` had grown to 84 KB across 42 authorities, of which 31 KB
was per-council prose, and every edit rewrote a shared file. It is now three things.

- **`planning-portal-registry.json` is the index** — one small row per authority: name,
  aliases, region, ONS code, portal URL, vendor, recipe, status, `scriptable`,
  `difficulty`, `last_tested`, and a `detail` path. **84 KB → 30 KB.** _Why:_ resolution
  is the hot path and runs on every request, while per-council detail is needed only for
  the one council in play. Loading forty councils' quirks to answer a question about one
  was the cost the old shape imposed on every call.

- **`authorities/<slug>.json` is the profile** — endpoints, parameters, headers, quirks,
  pacing, bot protection, browser routes, cohort scope, verification log. Read only for
  the authority in play. _Why:_ the issue's alternative was a skill per council, and
  **skills load into context as instructions** — hundreds of them would either compete for
  context or need a discovery mechanism fighting the skill system. The registry worked
  precisely because it was *data fetched on demand*; the split preserves that property
  rather than trading it away.

- **JSON, not the markdown the issue proposed.** _Why:_ the profiles are meant to be usable
  outside this skill — by other tooling, and by a person deciding whether a portal is worth
  the effort. `authorities/_schema.json` is a published contract any consumer can validate
  against, which a prose file could not be.

- **`vendors.json` split out too** — 28 KB of detection signatures, which is nearly half of
  what remained. _Why:_ it is needed only to identify an **unknown** portal. On the fast
  path the index row already names the vendor, so it was being loaded every time to serve a
  minority of calls.

- **The index is derived from the profiles**, not maintained independently of them.
  _Why:_ with hundreds of authorities the two would drift, and the index is what every
  lookup reads first. A profile is the source of truth for its authority; where the two
  disagree, the profile is right. The README states the consistency rules a contributor
  must hold to.

- **The migration was lossless.** All 32,882 characters of the original prose are carried
  verbatim into each profile's `source_notes`, and every agent that structured a batch
  verified it byte-identical afterwards. _Why:_ house rule 3. The structured fields are a
  reading of the prose, and a reading can be wrong; keeping the source means no fact
  depends on my having parsed it correctly. `source_notes` stays until everything in it is
  represented structurally.

### Added — the fields that make the data usable on its own

- **`retrieval.scriptable`** — can documents be downloaded by a plain HTTP client? _Why:_
  the single most useful fact about a portal was previously buried in prose, so the only
  way to discover a portal was unreachable was to try it. A caller now branches on one
  boolean. Currently `false` for four authorities: St Albans, Merton, Manchester and
  Pembrokeshire County.

- **`retrieval.difficulty`** — `routine` / `quirky` / `fragile` / `browser-only` /
  `blocked`, separate from `status`. _Why:_ `status` conflates "does it work" with "what
  does it cost". A portal can be `tested-ok` and still `fragile`, and a caller planning a
  cohort run needs to know which. Present spread: 21 routine, 16 quirky, 3 fragile, 2
  browser-only, 1 blocked.

- **`retrieval.quirks[].silent`** — true where the failure **reports success**. _Why:_ this
  is the most valuable flag in the schema and the one the source research kept paying for.
  The migration surfaced a dozen: a Civica search issued as a GET returns 200 and hands
  back the entire 109,440-row register with the filter silently dropped; an Idox documents
  tab that 200s with "Permission Denied" so a recipe-as-written run finds zero files and
  reports no error; a register that never publishes third-party comments, so a "complete"
  fetch quietly omits every objection; a PlanIt authority handle that resolves to a
  *different* council and returns its applications as though the query succeeded; an
  unpadded reference serial that returns zero hits, indistinguishable from "does not
  exist". None of these announces itself.

- **`retrieval.bot_protection`**, and what it means. _Why:_ house rule 4. Its presence
  **means stop** — that is the whole point of the field, and a caller may act on it without
  reading anything else. It records what the obstacle *is* so a tool stops cleanly and
  hands over a browser link; it records **nothing about defeating one**. The schema now
  says so explicitly, because a field describing a challenge is exactly where
  work-around detail would accumulate if nobody had written the rule down.
  - **`applies_to`** was added mid-migration on real evidence: one install runs an
    *enforcing* WAF on its register host and a *passive* one on its document host, so
    search is unreachable while documents retrieve normally. Protection is a property of a
    **host**, not of an authority, and the first cut of the schema got that wrong.
  - Where a WAF exists but clean alternate endpoints avoid it, that is **not** this field —
    it is a quirk with a workaround. Using `bot_protection` for a routable obstacle would
    tell callers to abandon portals that work. (A route that avoids triggering a challenge
    is not defeating one; solving or replaying a challenge is, and belongs nowhere.)

- **`retrieval.browser_route`** — the deep link to hand a person where automation cannot go,
  with a `<REF>` placeholder. _Why:_ "blocked" describes the automated route, not the
  documents: they are published and a human can download them. A profile that says stop
  without saying where to go leaves the user worse off than before. It is one of the
  invariants listed in the README, and the maintainers' validator fails a non-scriptable
  authority that lacks one.

- **`ons_code`** on every profile — the GSS code joining a profile to the LPA datasets and
  `planning.data.gov.uk`. 32 of 43 matched; the 11 nulls are correct, being Welsh, Scottish
  and NI authorities, national parks and joint planning services that the English dataset
  does not code.

- **`cohort_scope`**, quarantined. _Why:_ reviewing the prose confirmed the issue's
  diagnosis — a third of it was not retrieval at all but judgement about **which
  applications count as an authority's own decisions**: reference prefixes in and out, type
  suffixes, adjoining-authority consultations decided elsewhere, application-type
  taxonomies. Left in `retrieval`, a consumer would either act on it as if it were a
  retrieval fact or lose it. It sits in its own key, which retrieval ignores, pending the
  cohort-build skill that should own it. Seven authorities have one.

- **The consistency rules are written down in the README**, and a validator that enforces
  them lives in the companion `uk-advanced-planning-skills` repo
  (`tools/build_portal_index.py`). _Why:_ a JSON Schema cannot express the contradictions
  that actually matter — `scriptable` disagreeing with `status`, whole-authority
  `bot_protection` coexisting with `scriptable: true`, a non-scriptable authority with
  nowhere to send the user, a slug that does not match its filename. Those are the errors
  that would ship a profile telling a tool to stop without saying where to go. **This repo
  stays documentation and data with no scripts**, which is worth preserving, so it carries
  the rules and the companion repo carries the tool: a contributor without that repo can
  still meet the contract by hand, they just cannot have it checked automatically.

### Changed — SKILL.md

- **Resolve-then-load replaces a single registry read**, with `scriptable` checked before a
  run is planned rather than discovered by failing.
- **A three-way test for where a fact belongs** — vendor-level to a recipe, authority-level
  to a profile, cohort-scoping to `cohort_scope`. _Why:_ this is the rule the whole split
  depends on, and it was implicit before.
- **A note at the head of the recipes** saying that a council named in a recipe is an
  exemplar, not a specification, and that the authoritative per-install record is the
  profile. _Why:_ the recipes carry named per-council detail for good reason — it makes an
  abstract step concrete — but a reader could reasonably take it as universal.
- **Recipe C gains the external-DMS variant**, which was missing entirely. _Why:_ it
  affects four of the five Sussex Idox installs, and `PublicAccess_LIVE` appeared in this
  file only once, in the Northgate section, described as "**not** Idox". A recipe silent on
  the variant produces a run that 200s, enumerates nothing and reports no error. Base-path
  variants also corrected from five to six.
- **Recipe B corrected on two points found by reading the profiles against it.** `PBDC` was
  recorded as a legacy St-Albans-only `refType`; it is in live use at Lewes/Eastbourne, so
  the claim was simply wrong. And the two keying schemes are three — an empty-`KeyText`
  variant exists. Both now say that `refType` is per-install with no default and must be
  read from the page config. The POST-vs-GET trap is promoted to a warning, because it
  fails silently.

### Sourcing and method

The 43 profiles were structured from the existing registry prose by four parallel readers,
each given the schema, the relevant recipes and the house rules, and each instructed not to
invent: a field absent is honest, a field guessed is a trap. Every one reported back the
facts it could **not** structure and why, and six files were deliberately left with no
structured retrieval fields at all because everything in their prose was vendor-level and
already in a recipe — which is the correct outcome and the clearest evidence the split is
drawn in the right place.

Two claims in SKILL.md were found wrong only because the profiles and the recipes were read
against each other, which is an argument for doing this periodically rather than once.


### Added — amendment chains and authority coverage
- **Registry: Blaby District Council** (Idox Public Access, `status: tested-ok`,
  2026-08-31), recorded with three per-council facts worth having before a run. _Why:_
  the retrieval itself was textbook Recipe C and needs no new method, but the portal's
  **comment posture** does not match the Idox norm the skill's users will expect —
  third-party representations are never published (counts only, "Comments ARE NOT
  available for viewing online"), so a retrieval that returns the document set has not
  returned the objections and cannot be assumed to have. The other two are silent-error
  traps: the documents tab's "select up to 25 documents" line is a bulk-download cap, not
  a page size, so reading it as a result count invents a pagination step that does not
  exist; and once consultation closes the `makeComment` tab drops the form entirely rather
  than erroring, which is a legible signal about a case's stage if you look for it.

- **Checklist item: "An amendment application is not a self-contained retrieval — fetch the
  whole chain" (#42)**, listing what to deliver alongside a s.96A or s.73 application (the
  parent decision notice with its approved-plans condition, the parent drawings, the officer
  report, the s.106 and any deed of variation, and every earlier amendment) and how to find
  it — the parent reference from the description, then searches on **both** the parent
  reference and the address. The reference-suffix list gains `NMA/NMC`, `VAR/S73/MMA/MFA`
  and a note that an amendment suffix widens the retrieval. _Why:_ the downstream skills
  cannot assess an amendment from its own documents, so a retrieval that returns only the
  named reference silently hands them an unassessable set — the failure looks like a
  successful download. Both searches are needed because portal related-application panels are
  routinely incomplete, and a chain member filed under a different suffix does not surface
  from the detail page alone. The *why it matters* stays in the router's
  `references/amendment-applications.md`; this skill carries only the retrieval mechanics
  (house rule 2).
- **Registry: Wealden District Council — tested-ok, `def-atrium` (Recipe A).** Validated
  end-to-end 2026-08-19 (disclaimer gate → token-pair search on `WD/2025/1176` → detail
  page with 20 documents → magic-byte-verified download). Two quirks recorded in the
  entry: the Somerset-style disclaimer-cookie gate (`POST /Disclaimer/Accept`,
  `Content-Length: 0`), and a **path-style** detail URL
  (`/Planning/Display/WD/2025/1176/F`) where other Atrium sites use
  `?applicationNumber=`. _Why:_ resolved on request; PlanIt was not consulted-to-answer
  here — the vendor was fingerprinted directly (`/Search/Results` +
  `__RequestVerificationToken` + `/Content/def/`), and a first-glance "NEC" string match
  was a false lead worth remembering: fingerprint by endpoints, not substrings.
  Two further generalizable Atrium lessons are recorded in the entry: the
  `/Search/Results` POST validates a **per-council** `[Required]` field set (Wealden
  adds `SearchBuildingControl` and `Outstanding`; omitting one 500s), and the
  anti-forgery cookie is only issued on the **post-disclaimer** session, so a form
  token captured beforehand 500s with "could not be decrypted". _Why:_ Recipe A
  hardcodes Welwyn's four search flags and ties the disclaimer gate to a "Somerset
  variant"; both framings mispredicted Wealden, so the gate is a recurring Atrium
  option rather than a one-off.
- **Cheltenham Borough Council registry entry (idox-public-access, tested-ok), plus three
  vendor-level Idox findings it produced.** (1) The advanced **address** search silently
  returns "No results found" unless `caseAddressType=Application` is posted alongside a
  valid `_csrf`. _Why:_ the changelog already records the stale-`_csrf` silent zero; this
  is a second, independent cause of the same symptom, and without both written down a zero
  on an address search reads as "this street has no applications" when the query was simply
  malformed. Isolated by alternating with/without on fresh cookie jars, so it is the
  parameter and not session state. (2) An application can be **withdrawn from public view
  while its `keyVal` still resolves** — HTTP 200 carrying "This application is no longer
  available for viewing", and gone from simple search, advanced search and the weekly lists
  together. _Why:_ Recipe C had no branch for this, and a 200 with a human-readable notice
  is exactly the shape that gets mis-recorded as a scraping bug; the checklist now makes
  "removed from the register" a reportable finding in its own right rather than a partial
  retrieval. (3) The **weekly/monthly lists** carry EIA screening cases, not just
  applications, so they are a usable independent check that a case is genuinely absent.
  Cheltenham's own file-GET gating is recorded per-council: session-gated, Referer
  irrelevant (verified both ways), which places it with Glasgow/Leeds/Stockport/Highland.
- **Five Sussex registry entries and the Idox external-DMS variant.** Mid Sussex, Horsham,
  Lewes/Eastbourne, Chichester and Adur/Worthing all added as `tested-ok` — every document
  chain verified end to end, not just the search. The generalizable finding is recorded at vendor
  level: a minority of Idox installs serve **no documents tab** — `activeTab=documents`
  returns a 200 page reading "Permission Denied" and the summary tab lists
  `externalDocuments` instead, pointing at a separate `<host>/PublicAccess_Live` DMS keyed by
  `FileSystemId` + the human reference, with the document list as inline JSON rows.
  _Why:_ that "Permission Denied" reads as bot-blocking and would reasonably be recorded as
  `blocked`; it is not, and Recipe C step 4 has no branch for it. Confirmed at two independent
  councils (Mid Sussex `DM`, Horsham `DH`). Two further traps recorded per-council: Idox
  advanced search fails **silently** on a stale `_csrf` (returns "No results found", so a
  date-only control search is needed before trusting any zero), and a short probe window is not
  a safe test of whether a council populates `developmentType` — a 3-month Horsham probe
  returned zero where the full 2-year window returns 25/47/13/46.
- **Three document routes across five nominally-Idox Sussex installs**, recorded per council
  because the vendor name does not predict the route. Mid Sussex, Horsham and Adur/Worthing
  use the `PublicAccess_Live` DMS (`FileSystemId` **DM**, **DH**, **DA** respectively);
  Lewes/Eastbourne uses a Civica Town document API; Chichester alone has a standard Idox
  documents tab. _Why:_ four of the five report `vendor: idox-public-access`, so a caller
  that branches on vendor gets the document chain wrong four times out of five. The route
  belongs in the per-council entry, and the two external-DMS flavours belong at vendor level
  so a new install can be recognised rather than rediscovered.
- **Civica Town document API: `keyobject/pagedsearch` must be POSTed with a JSON body.**
  _Why:_ the same query as a GET returns HTTP 200 and **silently ignores the filter**,
  handing back the entire register — six figures of rows presented as a successful lookup.
  There is no error to catch, so a corpus built that way is quietly wrong. Recorded with the
  guard: assert on the returned row count and fail loudly when a single-reference lookup
  returns more than a handful.
- **Recipe J — Idox "Publisher" document host** (+ vendor entry `idox-publisher-docs` and a
  tested-ok registry entry for Colchester). A *documents module* that pairs with a bespoke
  register: `listDocuments?identifier=<module>&ref=<key>` establishes a session-bound
  document context, `getDocumentList` returns JSON rows, and `/publisher/docs/…` downloads
  are session-gated (a cold GET 404s under the `.pdf` name). At Colchester the human
  reference is the key everywhere (wampd detail id and Publisher ref alike), so no search
  step is needed. _Why:_ retrieval failed at Colchester because its bespoke
  register+Publisher combination matched no recipe; validated end-to-end (magic-byte
  verified) before recording, per the contributing rules. Documented as a docs-host
  pattern, not a Colchester one-off, because Publisher may recur at other Idox-EDRMS
  councils — same pattern class as PE's per-council doc modules.
- **Checklist: flag consultee responses as their own document class, and pass on the site's
  planning history** (related applications listed on portal detail pages) when the retrieval
  feeds a triage or representation. _Why:_ the downstream skills now systematically read
  consultee responses first and check planning history (reviewer feedback); the retrieval
  skill is where both are cheapest to surface.

## 0.1.1 — 2026-08-16

### Added
- **Fail-fast rule: "If retrieval struggles, stop and suggest a manual download"** (scope
  section + checklist). After the vendor recipe plus at most a couple of documented
  corrections (re-resolve vendor, re-check base path/registry quirks), the skill stops,
  reports what was and wasn't retrieved, and hands the user a browser link to download
  manually — explicitly ruling out improvised scraping, headless browsers, and retry
  loops. _Why:_ the existing posture covered bot challenges but not plain recipe failure;
  in practice a model that "struggles" tends to escalate with novel approaches, which is
  both unreliable and discourteous to small council servers. A clean handover to manual
  download is defined as a successful outcome so the skill isn't incentivised to persist.

## 0.1.0 — 2026-08-14 — Initial release

First public-ready version: a per-vendor document-retrieval recipe set (Idox, Northgate
SwiftLG & Planning Explorer, NEC Assure, Civica, Ocella, StatMap, Agile, TerraQuest, DEF
Atrium, Tascomi, Arcus) plus a council → portal → vendor registry, and PlanIt-based
resolution. Key design decisions made while preparing it:

### Added
- **Scope & responsible-use section, front and centre.** _Why:_ the skill is a scraping
  cookbook; published without an explicit frame it reads as an anti-bot-evasion guide.
  The posture — public records only, targeted (not bulk) retrieval, **never defeat a bot
  challenge** (stop and hand the user a browser link), identify + pace + honour rate
  limits, treat downloads as untrusted, handle personal data minimally — is a condition
  of use, not advice.
- **Frontmatter, README, LICENSE (MIT), `.gitignore`.** _Why:_ packaging for a public
  repo; the `name`/`description` frontmatter is what makes it discoverable as a skill.
- **Not-legal-advice / no-warranty note in scope.** _Why:_ honesty and parity across the
  repo — it's a retrieval aid provided "as is", and what it returns should be verified.

### Changed
- **PlanIt demoted from front door to optional resolver.** A "known council" fast path
  runs the recipe from reference + council alone; PlanIt is only needed to resolve a
  *novel* council's portal + vendor. _Why:_ reference + council is sufficient once a
  council is in the registry, and leaning less on one volunteer-run third-party service
  is both more robust and more considerate.
- **Completeness cross-check reads the portal's own document count, not PlanIt's
  `n_documents`.** _Why:_ removes a PlanIt dependency from the safety net that catches
  silent partial downloads; PlanIt's count is kept only as a secondary signal.
- **Coverage figures softened to estimates.** _Why:_ they were never audited; stating
  them as fact overclaims.

### Fixed
- **Idox file-grep no longer requires the `/pdf/` path segment.** _Why:_ non-PDF
  attachments (e.g. JPG plans) live at `/files/{hex}/{name}.ext` with no `/pdf/`; the old
  pattern silently dropped them. Reconciling against the on-page count is what surfaced it.
- **Idox downloads documented as possibly session-gated (not just Referer-gated).** _Why:_
  a cold file GET can return an HTML 404 named `.pdf`; the recipe now always carries the
  session and the Referer, and never shortcuts the search step.

### Removed / Security
- **Arcus reverse-engineering guidance removed.** The registry and SKILL.md no longer
  describe deobfuscating the managed-package Apex signatures; Arcus is documented as
  browser-only with a user deep-link. _Why:_ that passage read as offensive-security
  research and is out of step with the "never defeat protection" posture; the honest,
  responsible answer for Arcus is to defer to a real browser.
- **Development/testing history stripped from the skill body.** Removed the "Validation
  status" section (worked examples, Round 1/2/3 tables), the "✅ validated ×N (councils)"
  annotations, and the per-entry test evidence (opaque keyVals / internal ids, PDF
  byte-sizes, one-off tested counts, embedded test dates, and testing-narrative `notes`).
  Kept each council's `status` and `last_tested` as freshness/confidence signals, and all
  functional how-to. _Why:_ a public reference tool should read as a clean method + data
  cache, not as a diary of how it was built and tested. ("Trim the log, keep the signals.")
