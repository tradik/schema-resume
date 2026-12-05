# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed — site (#62)

- **The consent Pages Functions were never deployed.** ssg writes them to `output/functions`,
  but `wrangler pages deploy output` compiles Functions only from `./functions` in the working
  directory, so `/api/consent/geo` answered 404 and `/api/consent/log` 405. The banner still
  appeared, but only through its fail-safe, for every visitor worldwide, and no proof-of-consent
  record could be written. The deploy job now moves `output/functions` to `./functions` before
  publishing, so the banner is geo-gated to the EEA and the UK as configured.
- **No more `GTM-XXXXXXX` placeholder on every page.** The `gtm` variable is removed from
  `.ssg.yaml`; the theme renders the Tag Manager snippet only when a real container ID is set.

### Changed — site

- **gtag.js loads first-party through the Google tag gateway at `/1cyc/`** instead of from
  `www.googletagmanager.com` (new `variables.gtag_gateway`; the CV editor's page follows it).
  The tag is now also held back by the consent banner (`type="text/plain"`,
  `data-consent-category="analytics"`) until the visitor accepts. Before, gtag.js loaded on
  every page and Consent Mode sent cookieless pings (`gcs=G100`) to Google before any choice,
  contradicting the privacy policy's "nothing is sent to Google before you consent".
  `/1cyc/` is served by the Cloudflare zone, so it is listed in `check_links_ignore`.
- CI builds with **ssg 1.9.20** (was 1.9.8; `check_links_ignore` needs 1.9.9 or later) and
  deploys with **Wrangler 4.171.0** (was 4.126.0).

## [1.3.3] - 2026-11-14

Schema rules and package code unchanged; this release exists to publish to npm from CI again.

### Changed — release

- **npm is published with Trusted Publishing (OIDC) instead of a token.** npm now rejects
  tokens for this package, so the last two releases (1.3.1, 1.3.2) failed in CI with `EOTP`
  and were published by hand. The release job asks GitHub for an OIDC identity
  (`id-token: write`) and npm exchanges it for a short-lived publish credential; nothing is
  stored, the package keeps requiring 2FA, and every version gets a provenance statement.
  Runs on Node 24 with the latest npm (11.5.1 or later is required). The `NPM_TOKEN` secret is
  no longer used.

## [1.3.2] - 2026-11-14

Schema rules unchanged. The first release on Packagist and Maven Central.

### Fixed — packages

- **PHP: a resume passed as a PHP array failed validation.** `Validator::validate()` turned only
  the top level of the array into an object, so every nested object (`basics`, `work[0]`, …)
  failed with "Array value found, but an object is required" — including in the package's own
  `example.php`. Nested associative arrays now become objects and lists stay arrays; `[]` is still
  an empty resume. A JSON string or array that is a list, not an object, now raises
  `InvalidArgumentException` instead of a `TypeError`. PHPStan level max passes (it reported 8
  errors), and the package has PHPUnit tests for the first time (100% line coverage), run by the
  release job.

### Changed — packages

- **`composer.json` moved to the repository root**, where Packagist reads it; the package's
  code stays in `packages/php/`. Run Composer from the root (`composer install`,
  `vendor/bin/phpunit`, `php packages/php/example.php`). The first tag carrying it is the first
  version Packagist can list.
- **Maven Central publishing.** The release job publishes the Java package once the
  `MAVEN_CENTRAL_*` and `MAVEN_GPG_*` secrets exist (sources and javadoc jars, GPG-signed, via
  the Central Portal); until then it only builds, as before. Steps in
  `packages/java/MAVEN_CENTRAL_SETUP.md`, which the workflow referred to but which did not exist.

## [1.3.1] - 2026-11-14

A packaging release: the schema itself is unchanged from 1.3.0 (`/1.3/` keeps serving the
same documents), but three of the six validator packages could not be used as published.

### Changed — packages (breaking for Java 11)

- **The Java package needs Java 17.** Dependabot moved it to networknt json-schema-validator
  3.0.9 and JUnit 6.1.3, both built for Java 17, so `packages/java` stopped compiling on the
  Java 11 the release job used. `ResumeValidator` is ported to the 3.x API (`SchemaRegistry`,
  `Dialect`, `Error`); its public API is unchanged and still takes Jackson 2 `JsonNode`s
  (networknt 3.x is on Jackson 3, so documents reach it as JSON text). `ValidationError.getType()`
  is the failing keyword (`format`, `type`, …), as before. Stay on 1.3.0 for Java 11. The build
  now runs JaCoCo (`mvn verify`) and fails below 98% line coverage per class; it is at 100%.

### Fixed — packages

- **The Ruby gem shipped without its code.** A Python-style `lib/` pattern in `.gitignore`
  swallowed `packages/ruby/lib/`, so the gem built in CI contained only the README, the licence
  and the schemas — `require "schema_resume"` failed for every published version up to 1.3.0.
  `!packages/ruby/lib/` restores it; 1.3.1 is the first gem with `SchemaResume::Validator` in it.

- **The Go module could not be installed, under any name.** `packages/golang/go.mod` declared
  `github.com/tradik/schema-resume/validator`, but Go derives a module's path from where it lives
  in the repository, and the release tags (`packages/golang/vX.Y.Z`) point at
  `github.com/tradik/schema-resume/packages/golang`. The proxy rejected every version with
  "module declares its path as … but was required as …", and pkg.go.dev listed nothing. The
  module is now `github.com/tradik/schema-resume/packages/golang`; the package is still called
  `validator`, so code changes only its import path. The first installable release is
  `packages/golang/v1.3.1`. Every README, `data/packages.yaml` (the /packages page),
  `docs/UPGRADING.md` and the release notes template use the new path.
- **The Go package has tests** (it had none, so the release job's `go test` passed vacuously):
  100% statement coverage, plus a test that fails if `go.mod` ever declares a path other than
  the directory's again.

### Changed — site build

- **ssg 1.9.8** in CI (was 1.8.58). The site builds unchanged with every strict gate passing;
  nothing in `.ssg.yaml` or the theme needed changing.
- **Editor libraries upgraded**: `@tradik/xslt-processor` 1.3.5 (was 1.0.3 — Safari 15.4–16.3
  could not load the bundle before 1.3.5; Chrome-compatible sorting and HTML fragments since
  1.3.x), Mermaid 12.3.0 (was 11.17.2), Chart.js 4.6.1, lucide-static 1.73.0. Checked in
  headless Chromium with native XSLT disabled (what Chrome 158 ships): the career-timeline Gantt
  renders and the fallback XSLT processor transforms.
- **`npm audit` is clean.** `fast-json-patch` (prototype pollution, GHSA-8gh8-hqwg-xf34, pulled
  in by `ajv-cli`) is held at ^3.1.1 through `overrides`; npm's own fix would have downgraded
  `ajv-cli` to 0.6.0.

### Added — site build

- **Every page is published as Markdown as well as HTML**, at the same URL with a `.md` extension
  (`/json-ld.md`), linked from the page `<head>` as a `text/markdown` alternate, and indexed with
  a one-line summary each in a new **`/llms.txt`** ([llmstxt.org](https://llmstxt.org/)).
  `markdown_publish` in `.ssg.yaml`; static files, no runtime cost. This site documents a
  machine-readable specification and a growing share of its readers are assistants rather than
  browsers — serving the authored Markdown means an answer is built from the guide instead of
  from a guess about which `<div>` held the content.
- **`robots.txt` states an AI policy** instead of leaving it to the wildcard. Search and answer
  engines and training crawlers are named individually and allowed. An Ahrefs crawl reported an
  *inconsistent* policy — some AI bots allowed, others blocked — because the wildcard said one
  thing, Cloudflare's managed bot rules said another, and nothing in this repository stated an
  intent either way. Note that the Cloudflare **AI Scrapers and Crawlers** toggle overrides this
  at the edge and must be off for it to take effect.
- **`check_schema`** now validates the JSON-LD every page emits — previously unchecked, on a site
  whose entire subject is JSON-LD. Search engines reject structured data with missing required
  properties and report it nowhere the author can see.

### Changed — site build

- **The build's SEO and accessibility gates are strict**, as `.ssg.yaml` always said they should
  become. A dead internal link, a missing title or description, an image with no alt attribute, an
  orphan page, invalid structured data or a link that only resolves through a redirect now fails
  the build. All of them were already passing, so warn mode was buying nothing but the chance to
  ship a regression into a CI log nobody reads.
- **The CV editor's `<head>` was brought up to the rest of the site's standard**: canonical,
  OpenGraph, Twitter card, `robots`, apple-touch-icon and a description within the length limits.
  It is published verbatim by `static_sources`, so it gets none of the theme's head partial and
  had none of these — on the second most-linked page of the site (17 internal inlinks), which
  meant every share of the editor rendered as a bare URL.

### Fixed — site build

- **The `<!--email_off-->` guard shipped as nothing.** CI builds with
  `--minify-all`, whose minifier strips every HTML comment except `<!--[if`, so the guard was
  removed on the way to production: the fix verified clean locally with `make site` (which does
  not minify) and the live site went on serving `[email protected]` inside the JSON samples,
  unchanged. The markers are now wrapped in ssg's `htmlmin:ignore`, which lifts a block out
  before comments are stripped and restores it afterwards. **Verify this one with
  `make site-release`, never `make site`** — the two builds differ in exactly the way that hid it.
- **Cloudflare was corrupting the specification's own code samples.** Email Address Obfuscation
  rewrites anything that looks like an email address in the served HTML, so the example addresses
  inside the JSON and JSON-LD samples — `john@example.com`, `jane@example.com` — were being served
  as the literal text `[email protected]`: a reader copying a sample out of the documentation got a
  document that does not validate. The rewritten links also 404, which is how it surfaced (six
  pages linking to a broken `/cdn-cgi/l/email-protection` URL in an Ahrefs crawl). The theme now
  wraps the body of every page in Cloudflare's documented `<!--email_off-->` opt-out.
  **The dashboard toggle should be turned off as well** — the guard in the theme is a second line
  of defence, not a substitute.
- **The CV editor loaded Google Analytics with no consent call at all**, setting an analytics
  cookie on first paint while every other page on the same domain waited for the banner. It now
  uses the same Consent Mode v2 defaults as the theme (every storage type denied until the banner
  grants it) and ships the banner itself, with a config block matching `variables.cookie_consent`
  — the script's own defaults name a `/cookie-policy/` page this site does not have, show the
  banner in every country rather than only where consent is required, and offer a `marketing`
  category the site does not use.
- **`/setup` linked to a 404.** `docs/SETUP.md` sends the reader to the consent worker's README;
  `workers/` is deliberately not published, so the relative link resolved to
  `/workers/cookie-consent/README.md` on the live site. It now rewrites to the file on GitHub,
  alongside the existing rewrites for `../packages/`, `../tests/` and `../.github/`.
- **`/editor/` carries a `<lastmod>`** like every other sitemap entry. `static_sources` entries
  emitted a date only when git could answer, with no front-matter dates to fall back on as a page
  has — reported as [spagu/ssg#260](https://github.com/spagu/ssg/issues/260) and fixed in ssg
  1.8.58, which falls back to the file's modification time and says when git could not answer.
- **`/editor/` is in `sitemap.xml`.** It is published verbatim through `static_sources`, so it
  never became a page the sitemap generator could see — an Ahrefs crawl reported it as an
  indexable page missing from the sitemap, with 17 internal inlinks, the most-linked page on the
  site after the home page. Reported as
  [spagu/ssg#255](https://github.com/spagu/ssg/issues/255) and fixed in ssg 1.8.57, which adds
  `sitemap: true` to a `static_sources` entry; the editor is listed at priority 0.9.
- **`/category/documentation/` and `/category/legal/` are no longer in `sitemap.xml`.** Both were
  listed and both 404'd — the archives were never rendered. Fixed upstream in ssg 1.8.54 and
  1.8.56 ([#228](https://github.com/spagu/ssg/issues/228),
  [#243](https://github.com/spagu/ssg/issues/243)); this build picks it up.

### Known — site build

- **A local `make site` cannot produce git-derived `<lastmod>` values.** ssg is installed here as a
  strictly confined snap, which cannot see the host's `git`, so `lastmod_from_git` silently fell
  back to other dates — the site's own pages have `modified:` in their front matter and so looked
  correct, which is what hid it. ssg 1.8.58 now warns once per build when this happens. CI is
  unaffected: it installs the release tarball, `git` is on PATH, and the checkout uses
  `fetch-depth: 0` for exactly this reason — so the published sitemap carries real commit dates.
- Go's `html/template` strips HTML comments, so a theme cannot emit one directly and the first
  `<!--email_off-->` fix silently did nothing. `safeHTML` is the escape hatch, now used in
  `partials/chrome.html`. Reported as
  [spagu/ssg#256](https://github.com/spagu/ssg/issues/256) and **documented upstream in 1.8.57**.

### Fixed — site build (earlier)

- `deploy-pages.yml` creates the Pages project `schema-resume` if the account does not have
  one yet (`wrangler pages project create`, idempotent) — the first deploy failed with
  "The Pages project \"schema-resume\" does not exist".
- `deploy-pages.yml` uses `cloudflare/wrangler-action@v4` with Wrangler pinned to 4.126.0 (v3 of
  the action installed Wrangler 3.90.0). The first `main` deploy after 1.3.0 failed before this
  mattered: the `cloudflare-pages` environment has no `CLOUDFLARE_API_TOKEN` /
  `CLOUDFLARE_ACCOUNT_ID` secrets — see `docs/SETUP.md`.

## [1.3.0] - 2026-08-26

Additive. Every document valid under 1.2.0 is still valid — see the
[migration guide](docs/MIGRATION_v1.3.md).

### Changed — packages

- All six validator packages (npm, PyPI, Go, Maven, RubyGems, Packagist) are **1.3.0** and ship
  the 1.3.0 `schema.json`, `meta-schema.json`, `context.jsonld` and XSD (`tools/sync-schema-files.sh`).
  The XSD carries `version="1.3.0"` to match.
- **npm** no longer calls `ajv.addMetaSchema()` — `schema.json` declares draft-07, which Ajv
  ships with. `metaSchema` is still exported.
- **Ruby** validates again. The `json-schema` gem implements draft-06 at most and refuses any
  `$schema` it does not know — it rejected the old `https://schema-resume.org/meta-schema.json`
  IRI just as it rejects draft-07 — so `Validator` now pins `version: :draft6` and validates a
  copy of the schema without the `$schema` key. Draft-07 adds nothing this schema relies on beyond
  `$comment`, which the gem ignores. The gem constraint is widened to `>= 4.0, < 7`.
  Note: the gem does not enforce `format: email`; type and structure errors are reported.

### Security

- **Java: `jackson-databind` 2.15.2 → 2.22.2.** Closes Dependabot alerts #1–#5 (two high:
  PolymorphicTypeValidator bypass via generic type parameters, array-subtype allowlist bypass;
  three medium: `@JsonIgnore` bypass with a `PropertyNamingStrategy`, case-insensitive
  `@JsonIgnoreProperties` bypass, eager DNS resolution on `InetSocketAddress` deserialization).
  Supersedes Dependabot PR #15, which only went to 2.18.9.

### Fixed — site build

- **The Pages build failed with `open content/site/metadata.json: no such file`.**
  `.gitignore` carried a MkDocs-style `site/` pattern that also matched `content/site/`, so
  the tool and legal pages documented in `docs/SETUP.md` were never committed. The pattern is
  now anchored to the repository root and `content/site/` is tracked: `metadata.json` plus
  `validator`, `converter`, `packages` (metadata only — the markup is in the theme) and the
  legal pages `privacy`, `terms` and `cookies` that the footer and the consent banner link to.
- CI builds with ssg 1.8.51 (was 1.8.23).

### Changed — repository

- `.github/dependabot.yml` was the unedited GitHub template (empty `package-ecosystem`), which
  Dependabot rejects. It now covers GitHub Actions, npm (root, `editor/`, `packages/npm`), pip,
  Go modules, Maven, Bundler and Composer, with weekly grouped updates.

### Changed — Java package

- `json-schema-validator` 1.0.87 → 1.5.9, JUnit 5.10.0 → 5.14.4, `maven-compiler-plugin`
  3.15.0, `maven-surefire-plugin` 3.5.6, `maven-jar-plugin` 3.5.1. Java 11 remains the minimum.
- `ResumeValidator` registers `https://schema-resume.org/meta-schema.json` as a Draft-07 dialect
  with the validator factory, so the embedded schema is never resolved over the network
  (networknt 1.5 tries to fetch an unknown `$schema` IRI; 1.0 silently ignored it). The public
  API is unchanged; `ValidationError.getPath()` now returns the JSON Pointer of the failing
  instance location (`/basics/email` rather than `$.basics.email`).
- Added a JUnit suite (`ResumeValidatorTest`) covering schema loading, a valid minimal resume,
  the repository `example.json`, format and type errors.

### Added — specification

- **`basics.demographics`** now holds `age`, `dateOfBirth` and `gender`. These are protected
  characteristics: in the UK and most of the EU a CV should not carry them, employers are
  advised not to request them, and gender may be special-category data under GDPR Article 9.
  They are not removed, because a German or Japanese CV conventionally carries a date of birth
  — grouping them makes including them a deliberate act, and lets a processor drop the whole
  object in one step. The old field names still validate, are marked `deprecated`, and are
  scheduled for removal in 2.0.0.

### Changed — specification

- **`$schema` now names the JSON Schema draft-07 dialect** instead of pointing at this
  project's own `meta-schema.json`. The old value could not be resolved by any validator, so
  `ajv compile -s schema.json`, `check-jsonschema` and IDE validation all failed, and every
  consumer had to register the meta-schema by hand (the npm package still calls
  `ajv.addMetaSchema()` for exactly this reason). `meta-schema.json` is unchanged in purpose
  and still published — it simply stops claiming to be a dialect. `$id` still identifies the
  schema as `https://schema-resume.org/schema.json`.
- **Removed 27 `additionalItems: false` keywords.** Every one sat beside a schema-form `items`,
  where draft-07 ignores `additionalItems` outright. They validated nothing and are removed from
  the specification entirely in 2020-12.
- **Removed the embedded `@context` from `schema.json`.** It held 14 terms: it covered 9 of the
  102 in the canonical `context.jsonld`, defined 7 that do not exist there, and contradicted it
  on `address`. A document's JSON-LD context should point at `context.jsonld`, which is
  unaffected.
- **Removed the non-standard top-level `version` keyword** from `schema.json` and
  `meta-schema.json`. The version is in `title` and in the pinned URL. Together with the two
  changes above, both files now compile under **ajv strict mode with no flags** — `npm test` no
  longer passes `--strict=false`.

### Added — specification

- **Version-pinned URLs.** Every release is published at a permanent address —
  `https://schema-resume.org/1.3/schema.json`, `/1.2/schema.json` and the same for
  `meta-schema.json`, `context.jsonld`, the examples and the XSD — alongside the floating
  `/schema.json`. The XML side has had `/xml/1.0/` since v1.0; the JSON side had no versioned
  address at all, so a breaking release would have invalidated every document pinned to
  `/schema.json` at once. Pinned URLs are served from committed snapshots under `versions/`,
  never from the live files, so a pin cannot change underneath a document. See
  [docs/VERSIONING.md](docs/VERSIONING.md).
- **`example-minimal.json`** — a 30-line document showing the smallest useful resume. The
  validator's "Example" button now loads it instead of the 31 kB reference document.
- **`SECURITY.md` and `/.well-known/security.txt`** (RFC 9116): scope, safe harbour and a
  private reporting route.

### Fixed — specification and tooling

- `npm test` failed at the repository root, on `main`, with
  `no schema with key or ref "https://schema-resume.org/meta-schema.json"`. CI never caught it
  because the release workflow runs `npm test` inside `packages/npm`.
- `tools/compare-schemas.py` printed four field counts in a column (126 / 94 / 82 / 115) that
  are measured in four different units — dotted paths, context terms, top-level properties and
  XML element names. Read as a comparison, they suggest the JSON-LD context covers three
  quarters of the schema. It covers all of it. The tool now reports coverage in comparable
  units and names any field that would produce no RDF triple.
- `tools/lint-schemas.py` treated a self-referential `$schema` as correct and warned when it was
  not. It now requires a recognised dialect.
- 108 field labels across six editor locales were squashed camelCase — `dateOfBirth` rendered as
  "Dateofbirth". The Spanish, French, Hindi and Japanese files carried the mangled English
  strings unchanged, which is worth knowing separately: those fields were never translated.

### Changed — website

- **The site is now generated by [spagu/ssg](https://github.com/spagu/ssg)** instead of being
  four hand-maintained HTML files copied verbatim to the host. Header, footer, `<head>` and
  social metadata live in one place; the packages page is generated from `data/packages.yaml`;
  and `docs/*.md` is published as HTML through `content_sources` rather than only downloadable
  as raw Markdown.
- **Every third-party CDN is gone.** The pages loaded six libraries from three CDNs, one of them
  (`lucide@latest`) unpinned and one (`ajv@6.12.6`) four years stale. All are pinned in
  `package-lock.json` and served from our own origin:
  - Tailwind's browser compiler (~100 kB of JavaScript that built CSS on every page load) is
    replaced by a hand-written stylesheet;
  - the complete Lucide icon set is replaced by the 26 glyphs actually used, inlined at build
    time (4.1 kB);
  - Ajv 6.12.6 is replaced by a bundled Ajv 8 plus `ajv-formats`;
  - Chart.js, Mermaid and `@tradik/xslt-processor` are vendored into the editor and loaded on
    first use rather than on every page load, which removes ~3.7 MB from the editor's initial
    load;
  - Google Fonts is dropped from the editor in favour of the platform UI font.
- **Deployment moved to Cloudflare Pages**, with a real build step in CI instead of uploading
  the repository as-is.
- **The design system is unified on the blue palette** (`#2563eb`). The validator and converter
  previously used a separate dark-red identity while carrying the blue `theme-color`.

### Added — website

- Cookie consent banner backed by an ssg Pages Function: geo-gated to the EEA and the UK,
  Consent Mode v2 defaults of `denied`, "Reject" the same weight as "Accept", and a
  proof-of-consent record that stores the IP only as a salted hash.
- Privacy policy, cookie policy and terms of use (`/privacy.html`, `/cookies.html`,
  `/terms.html`).
- A social preview image. Every page had referenced `/og-image.png` since v1.0; the file had
  never existed, so shares rendered as bare links.
- Build-time SEO and accessibility gates: internal link checking, `<title>`/description
  presence and length, image `alt` attributes, and orphan-page detection.
- `Makefile` with the full build, validation and release workflow.

### Fixed — website

- `/validator.html` was about to be overwritten by `docs/VALIDATOR.md`, which claimed the same
  slug once the documentation was published as HTML.
- Documentation URLs use hyphens instead of underscores (`/project-summary.html`, not
  `/project_summary.html`).
- Every page carried the same `<h1>` ("Schema Resume"), so no page had a heading describing its
  own subject. The brand is now a link, and the `<h1>` is the page title.
- The CV editor's header rendered its title twice ("Resume Editor Resume Editor"): the i18n code
  wrote the translated title into the whitespace after the link rather than into the link.
- The CV editor loaded the schema cross-origin from production and fell back to
  `editor/schema.json`, a second copy that had already drifted — it was missing
  `basics.legalNote`. That copy is deleted; the editor reads the one `schema.json`.
- The sitemap's `<lastmod>` came from the build date, telling crawlers every page changed on
  every deploy. It now comes from each file's last commit.
- **Canonical URLs now match what the host serves.** Cloudflare Pages serves `/validator.html`
  at `/validator` and answers the `.html` form with a `308`, so every canonical, `og:url`,
  JSON-LD `url` and sitemap entry named a URL the host redirects — the one thing a canonical
  must not do, and invisible locally because resolving against the output directory is not how
  Pages answers. The `.html` URLs published since v1.0 keep working; they `308` to the
  canonical form, carrying their link equity with them.
- **The editor's lazily-loaded libraries 404'd in production only.** `--fingerprint` renames
  JS and rewrites the references it can see; it cannot see string literals inside JavaScript,
  so Chart.js, Mermaid and the XSLT processor were requested under names that no longer
  existed. They now resolve through the build's asset manifest, which also keeps development
  builds working unchanged. The timeline, the tools chart and the XSLT fallback were all
  affected — and the fallback is the whole reason the wrapper exists on Chrome 143+.
- The home page had a "Getting Started" section and a "Quick Start" section that opened with the
  same snippet. They are one section.
- The CV editor offered no visible way back to the site; the only link was the title itself.
- Development scripts moved from the repository root into `tools/`.
- `docs/STYLE_GUIDE.md` and `docs/SEO.md` are removed. The style guide declared a red palette the
  site had already abandoned while its own contrast table measured the blue one; the design
  tokens and their measured ratios now live in `templates/schema-resume/css/tokens.css`, next to
  the code that uses them. The SEO guidance is enforced by the build instead of described.
- `docs/ALIGNMENT-SUMMARY.md`, `docs/DOMAIN-MIGRATION-SUMMARY.md` and `docs/PROJECT_SUMMARY.md`
  stay in the repository but are no longer published: they are working notes, not documentation.

### Added
- **Official packages for multiple programming languages**:
  - **NPM Package** (schema-resume-validator): JavaScript/TypeScript validator with full TypeScript definitions
  - **Python Package** (schema-resume-validator): Python validator with pip installation support
  - **Go Package** (github.com/tradik/schema-resume/validator): Go module with embedded schemas
  - **Java Package** (org.schema-resume:schema-resume-validator): Maven/Gradle compatible Java library
  - **Ruby Gem** (schema-resume-validator): Ruby gem with RubyGems distribution
  - **PHP Package** (schema-resume/validator): Composer package for PHP 8.0+
  - All packages include schema.json, meta-schema.json, context.jsonld, and schema-resume.xsd
  - Each package has comprehensive documentation with usage examples and validation guides
  - Packages support validation from JSON strings, objects, and files
- **Automated release workflow**:
  - GitHub Actions workflow for multi-language package releases (`.github/workflows/release-packages.yml`)
  - Matrix build strategy for parallel package publishing
  - Automated tagging and version management
  - Release to NPM, PyPI, Go modules, Maven Central, RubyGems, and Packagist
  - Automated GitHub release creation with comprehensive release notes
  - Release status summary job that reports success/failure for each package
  - Proper error handling - workflow now fails on authentication or publishing errors
- **Package documentation**:
  - Individual README.md for each package with installation and usage instructions
  - Code examples demonstrating validation in each language
  - API reference documentation for all packages
  - Error handling and troubleshooting guides
  - TESTING.md with comprehensive local testing instructions
  - MAINTENANCE.md with package maintenance and release procedures
- **Package maintenance tools**:
  - `sync-schema-files.sh` script to copy schema files to all packages
  - `test-packages.sh` automated testing script for all packages
  - Schema files are now copies instead of symlinks for better compatibility
  - Updated .gitignore to track package schema files
- **Python package improvements**:
  - Added MANIFEST.in to ensure all schema files are included in distribution
  - Added `--skip-existing` flag to PyPI upload to handle version conflicts gracefully
  - Improved package metadata and file inclusion configuration
- **legalNote field implementation**:
  - Added `legalNote` object to basics section in schema.json with properties: text, country, type, and url
  - Added `LegalNoteType` complex type to XSD schema (schema-resume.xsd)
  - Added JSON-LD mapping for legalNote in context.jsonld
  - Added legalNote examples to both example.json and example-with-local-context.json
  - Supports legal disclaimers, GDPR consent statements, and data processing notes with optional country-specific context
- **Google Analytics tracking**:
  - Added Google Analytics (gtag.js) tracking code to all HTML pages
  - Tracking ID: G-NG0TH0GXV1
  - Implemented on index.html, validator.html, and converter.html

### Changed
- **Design system update:
  - Updated color scheme to red (#990000) from blue
  - Changed primary font to Verdana 
  - Updated all HTML pages (index.html, validator.html, converter.html) with new design
  - Modified button styles with 10px border-radius and bold fonts
  - Updated code blocks to use tan/beige background (#eeddcc)
  - Changed card backgrounds to light gray (#eeeeee)
  - Updated STYLE_GUIDE.md to reflect design system
  - Maintained WCAG 2.2 accessibility compliance
  - Added Tailwind CSS configuration for colors in validator and converter pages
- **Primary domain migration**:
  - Changed primary domain from `https://tradik.github.io/schema-resume/` to `https://schema-resume.org/`
  - Updated all HTML files (index.html, validator.html, converter.html) with new canonical URLs and Open Graph metadata
  - Updated schema.json and meta-schema.json to use new primary domain in $id, $schema, and @context
  - Updated example files (example.json, example-with-local-context.json) to reference new domain
  - Updated XML schema (schema-resume.xsd) and example (example.xml) to use new namespace `https://schema-resume.org/xml/1.0`
  - Updated sitemap.xml with new primary URLs and xhtml:link alternate references to GitHub Pages
  - Updated robots.txt to reference both domains (primary and alternate)
  - GitHub Pages domain (`https://tradik.github.io/schema-resume/`) maintained as alternate/secondary domain
  - All files include $comment or annotations noting both domains for backward compatibility
- **workAuthorization structure** in basics section:
  - Changed from object to array to support multiple countries
  - Each entry now includes: country, status, rightToWork flag, visaType, validFrom, validTo, and notes
  - Allows specifying work authorization details separately for each country
  - More flexible structure for complex immigration scenarios

### Added
- **XML Schema (XSD) support**:
  - Added comprehensive XSD schema definition at `xml/1.0/schema-resume.xsd`
  - Created XML example file at `xml/1.0/example.xml`
  - Full support for all resume sections in XML format
  - Proper namespace definition: `https://tradik.github.io/schema-resume/xml/1.0`
  - ISO 8601 date format validation in XSD
  - Enumerated types for work types, proficiency levels, and language fluency
  - Country code validation (ISO-3166-1 ALPHA-2)
  - Comprehensive documentation in README.md with validation examples
  - Support for xmllint, Python (lxml), Java, and online validators
- **Converter tool**:
  - Added converter.html - real-time JSON to JSON-LD/XML converter
  - Dual-panel editor with live conversion as you type
  - Support for remote schema reference or inline context
  - JSON-LD output with Schema.org context
  - XML output with proper structure and escaping
  - Real-time validation with error reporting
  - Character and line count statistics
  - Copy to clipboard functionality
  - Load example data feature
- **Schema.org validation support**:
  - Added `@type` field to all schema sections for validator.schema.org compatibility
  - `@type` property in basics (schema:Person)
  - `@type` property in location (schema:PostalAddress)
  - `@type` property in profiles[] (schema:ContactPoint)
  - `@type` property in nationalities[] (schema:Country)
  - `@type` property in work[] (schema:Organization)
  - `@type` property in volunteer[] (schema:Organization)
  - `@type` property in education[] (schema:EducationalOrganization)
  - `@type` property in awards[] (schema:Award)
  - `@type` property in certificates[] (schema:EducationalOccupationalCredential)
  - `@type` property in publications[] (schema:Article)
  - `@type` property in skills[] (schema:DefinedTerm)
  - `@type` property in tools[] (schema:SoftwareApplication)
  - `@type` property in projects[] (schema:SoftwareApplication or schema:Event)
  - `@type` property in languages[] (schema:Language)
  - `@type` property in interests[] (schema:Thing)
  - `@type` property in references[] (schema:Review)
  - `streetAddress` property in location for Schema.org compliance (address kept for backwards compatibility)
  - Document-level `@type` property (e.g., "DigitalDocument") for document classification
  - Document-level `additionalType` property for additional type information
- **Documentation enhancements**:
  - Added SCHEMA-ORG-VALIDATION.md guide with complete @type mapping
  - Added second example file (example-with-local-context.json) demonstrating local context definition
  - Updated JSON-LD.md with @type requirements and examples
  - Added @type support to context.jsonld and meta-schema.json
- **Basics section enhancements**:
  - `title` field for honorific title or prefix (e.g., Dr., Prof., Mr., Ms., Mx.)
  - `dateOfBirth` field for date of birth in ISO 8601 format
  - `age` field for current age in years (integer)
  - `placeOfBirth` object for birthplace location with city, county, state, province, region, country, and countryCode
  - `sex` field for biological sex or gender identity
  - `legalNote` object for legal disclaimers or notes with country-specific context
  - `keyAchievements` array for notable career achievements
  - `coreCompetencies` array for core professional competencies and areas of expertise
- **Education section enhancements**:
  - `school` field (alias for `institution`)
  - `degree` field (alias for `studyType`)
  - `description` field for additional educational details
  - `gpa` field (alias for `score`)
  - `location` field for institution's geographic location
  - `country` field for institution's country (ISO-3166-1 ALPHA-2)
- **Tools section enhancements**:
  - `group` field for categorizing tools (e.g., "Monitoring & Logging", "Web & Servers")
  - `category` field (alias for `group`)
  - `level` field for proficiency level with the tool
- **Work experience enhancements**:
  - `industry` field for industry sector or business domain (e.g., 'Financial Technology', 'Healthcare', 'E-commerce')
  - `location` object for structured workplace address with:
    - `address` - Street address
    - `city` - City name
    - `region` - State/province/region
    - `postalCode` - Postal/ZIP code
    - `countryCode` - ISO-3166-1 ALPHA-2 country code
    - `country` - Full country name (optional)
    - `@type` - Schema.org type (schema:PostalAddress)
  - `contactDetails` object for organization contact information with:
    - `email` - Organization contact email
    - `phone` - Organization contact phone
    - `fax` - Organization fax number (optional)
  - `workLocation` field retained for backward compatibility (use `location` object for structured data)
  - `workType` field for work arrangement type with multiple options:
    - Location: remote, hybrid, onsite
    - Employment: full-time, part-time, contract, freelance, internship, temporary
- **Meta section enhancements**:
  - `dateCreated` field for document creation timestamp in ISO 8601 format

### Planned
- TypeScript type definitions
- Resume builder web application
- Export to PDF functionality
- Resume comparison tools
- Multiple resume versions support

## [1.2.0] - 2026-07-15

### Added
- **`positions` array in the `work` section** ([#11](https://github.com/tradik/schema-resume/issues/11)):
  - Represent multiple roles held at the **same** organization over time (career progression / promotions) without repeating organization-level details such as `name`, `location`, `url`, and `industry`
  - Each position entry supports `@type` (`schema:EmployeeRole`), `position`, `workType`, `startDate`, `endDate`, `summary`, and `highlights`
  - Fully **additive and backwards compatible**: the singular top-level `position`, `startDate`, `endDate`, `summary`, and `highlights` fields remain valid for single-role entries
  - Mirrored across all schema representations: `schema.json`, `editor/schema.json`, `context.jsonld` (mapped to `schema:hasOccupation`), and the XSD (`PositionListType` / `PositionType`)
  - New examples in `example.json`, `example-with-local-context.json`, and `xml/1.0/example.xml`
- **Positions validation test suite** (`tests/positions/`) with valid and invalid fixtures and a runner script (`run-positions-tests.sh`)
- **Migration guide** `docs/MIGRATION_v1.2.md` describing how to adopt the `positions` array

### Fixed
- **XSD `LegalNoteType` was undefined**: the `legalNote` element in `BasicsType` referenced a `sr:LegalNoteType` complex type that did not exist, which prevented `schema-resume.xsd` from compiling as a valid XSD. Added the missing `LegalNoteType` definition so the XSD now compiles and validates cleanly.

### Changed
- Bumped schema version from **1.1.0 → 1.2.0** across `schema.json`, `meta-schema.json`, `editor/schema.json`, `xml/1.0/schema-resume.xsd`, `package.json`, `index.html`, `validator.html`, and `README.md`

## [1.1.1] - 2025-10-09

### Added
- **Online Validator/Linter** (`validator.html`)
  - Real-time JSON Schema validation against Schema Resume v1.1.0
  - JSON-LD compatibility checks for @context and Schema.org mapping
  - ISO 8601 date format validation
  - Detailed error messages with suggestions
  - Example CV loader for quick testing
  - JSON formatting tool
  - CV statistics display
  - Modern UI with TailwindCSS and Lucide icons
  - Responsive design for mobile and desktop
  - Hosted at: `https://tradik.github.io/schema-resume/validator.html`
- **Unified header across all pages**:
  - Updated validator.html and converter.html with same header design as index.html
  - Consistent red header with logo and navigation links
  - Active page highlighting in navigation
  - Page title section below header on all pages
  - Improved navigation consistency across the site
- **Unified footer across all pages**:
  - Updated validator.html and converter.html with same footer design as index.html
  - Consistent styling with red links (#990000)
  - Same link structure: GitHub, Issues, License, Validator, Converter
  - Verdana font and gray text (#737373)
  - Hover effects on footer links
  - Complete visual consistency across all pages

### Changed
- Updated README.md with online validator section
- Updated roadmap to mark JSON-LD context and validator as completed

## [1.1.0] - 2025-10-09

### Added
- **nationalities** field in basics section for citizenship information
  - Country code using ISO-3166-1 ALPHA-2
  - Born flag to indicate country of birth
- **workAuthorization** field in basics section
  - `rightToWork` array for countries with unrestricted work rights
  - `visas` array for active work visas and permits with expiration dates
- **yearsOfExperience** field in skills section
- **comment** field in skills section for additional context
- **tools** section for specific software and platforms
  - Tool name
  - Years of experience
  - Comment field for usage details
  - URL to tool documentation

### Changed
- Updated example.json with new fields and UK-focused data
- Enhanced skills section with experience tracking
- Improved documentation for work authorization scenarios

## [1.0.0] - 2025-10-09

### Added
- Initial release of Schema Resume
- Self-hosted JSON Schema with custom meta-schema (no external dependencies)
- JSON-LD context for semantic web integration
- Schema.org vocabulary mapping
- Original descriptions for all schema fields (no copied content)
- Comprehensive resume sections:
  - `basics`: Personal information and contact details
  - `work`: Work experience and employment history
  - `volunteer`: Volunteer work and community involvement
  - `education`: Academic background and qualifications
  - `awards`: Professional awards and recognitions
  - `certificates`: Professional certifications
  - `publications`: Published works and articles
  - `skills`: Technical and professional skills
  - `languages`: Language proficiencies
  - `interests`: Personal interests and hobbies
  - `references`: Professional references
  - `projects`: Personal and professional projects
  - `meta`: Schema metadata and versioning
- ISO 8601 date format with flexible precision (year, year-month, full date)
- Extensible schema with `additionalProperties: true`
- Comprehensive field descriptions and examples
- Example resume JSON file (`example.json`)
- JSON-LD context file (`context.jsonld`)
- Self-hosted meta-schema (`meta-schema.json`)
- README.md with usage instructions and integration examples
- GitHub Pages hosting configuration
- Schema URLs:
  - Main schema: `https://tradik.github.io/schema-resume/schema.json`
  - Meta schema: `https://tradik.github.io/schema-resume/meta-schema.json`
  - JSON-LD context: `https://tradik.github.io/schema-resume/context.jsonld`

### Documentation
- Complete README with usage examples
- Integration examples for Node.js, Python, and PHP
- Field descriptions table
- Validation instructions
- Contributing guidelines
- Roadmap and future plans

### Infrastructure
- GitHub repository setup
- GitHub Pages configuration
- MIT License
- Version tracking with CHANGELOG.md

## [0.1.0] - 2025-10-09

### Added
- Initial schema structure
- Basic field definitions
- Draft schema for internal review

---

## Version History Summary

- **1.0.0** (2025-10-09): Initial public release with complete schema and documentation
- **0.1.0** (2025-10-09): Initial draft version

## Migration Guides

### Migrating to 1.0.0

This is the first stable release. If you were using an earlier draft version:

1. Update your `$schema` reference to: `https://tradik.github.io/schema-resume/schema.json`
2. Ensure all dates follow ISO 8601 format (YYYY-MM-DD, YYYY-MM, or YYYY)
3. Review the example.json file for proper structure
4. Validate your resume JSON against the new schema

## Contributing

When contributing changes:

1. Update this CHANGELOG.md with your changes under the `[Unreleased]` section
2. Follow the format: `### Added/Changed/Deprecated/Removed/Fixed/Security`
3. Include the date when releasing a new version
4. Move items from `[Unreleased]` to the new version section
5. Update version numbers according to Semantic Versioning

### Version Numbering

- **MAJOR** version: Incompatible schema changes
- **MINOR** version: New fields or features in a backwards-compatible manner
- **PATCH** version: Backwards-compatible bug fixes or documentation updates

---

[Unreleased]: https://github.com/tradik/schema-resume/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/tradik/schema-resume/releases/tag/v1.0.0
[0.1.0]: https://github.com/tradik/schema-resume/releases/tag/v0.1.0
