# cognio-drivers-public

Public repository for completed Cognio device drivers.

## Driver library website

`index.html` is a self-contained, dependency-free page that lists every
released driver and lets you filter by manufacturer, category, and validation
level. A short key under the Validation filter explains each level
(Spec-built, Hardware-verified, Field-validated). It reads `index.json`
(regenerated automatically by the release pipeline in the private
`cognio-drivers` repo) and links to each driver's `.cogdriver` download.

Once GitHub Pages is enabled (Settings → Pages → Deploy from a branch →
`main` / root), the library is published at:

**https://symetrix-audio.github.io/cognio-drivers-public/**

### Dark mode

The page has a dark theme that uses the Cognio DesignOps palette
(`primaryTheme.ts` in `fast-fish-react-app`) and layout, so it looks like the
app's manager tabs (e.g. Presets Manager) when DesignOps shows it as a tab.

- On the web the page follows the visitor's OS light/dark setting, and is
  light when the OS states no preference.
- `?theme=dark` forces dark. DesignOps should open the page with this.
- `?theme=light` forces light.

**Copy link** drops `?theme`, so a link copied inside DesignOps opens in
the recipient's own theme.

## Use inside Cognio DesignOps

DesignOps (`fast-fish-react-app`) shows this page in a tab of its own:
**Tools → Control Driver Library**. It loads the live site,
`https://drivers.symetrix.co/`, in a locked-down webview. Anything on this list
is a contract with DesignOps, so changing it needs a matching DesignOps change.

**Address.** DesignOps opens
`https://drivers.symetrix.co/?theme=dark&analytics=granted` (or
`&analytics=denied`):

- `theme=dark` gives the page the DesignOps look (see **Dark mode** above).
- `analytics` is the user's **Enable usage analytics** setting in DesignOps.
  The page uses it instead of its consent banner (see **Analytics and
  consent** below).

**Downloads are imported automatically.** Clicking **Download** saves the
`.cogdriver` to a temporary folder, imports it into the open site, and deletes
the folder. The driver then appears in the Site View toolkit under Managed
Devices, and the tab stays on the library.

- DesignOps imports only links under
  `https://raw.githubusercontent.com/symetrix-audio/cognio-drivers-public/main/`.
  Any other `.cogdriver` link is refused, so download links must keep that
  shape.
- Inside DesignOps the page adds `?version=<release>` to each download link.
  DesignOps records that version with the imported driver, which is what lets
  the page offer an **Update** later.

**Installed and Update buttons.** DesignOps tells the page which drivers are in
the open site's toolkit. It does this when the page loads, and again whenever
the toolkit changes: after an import, after removing a driver from the
toolkit, or after opening another site.

- It sets `window.cognioInstalledDrivers` to
  `{ "<cogdriverId>": "<library version>" | null }` and dispatches a
  `cognio:installed-drivers` event. `null` means the driver was imported from a
  file, so its version is unknown.
- The page matches those ids against each driver's `cogdriverId` in
  `index.json`, the id inside its `.cogdriver`. That id stays the same across
  releases of a driver.
- A driver in the toolkit shows **Installed**, with its version underneath. If
  the library has a newer release than the one installed, it shows **Update**
  instead.
- Removing a driver from the toolkit turns its card back to **Download**.
- The page swaps only the buttons, so open release notes and the scroll
  position are kept.
- In an ordinary browser `window.cognioInstalledDrivers` is never set, and every
  card shows **Download** with a plain link.

**Links that leave the library**, such as **Manufacturer product page**, open
in the user's browser rather than in the DesignOps tab.

## Analytics and consent

The page reports to Google Analytics 4 (measurement ID `G-99Z52XH46H`) using
Consent Mode v2:

- **EEA / UK / Switzerland:** analytics is off by default. No GA cookies are
  set until the visitor clicks **Accept** in the consent banner.
- **Everywhere else:** analytics is on by default. **Decline** opts out.
- Advertising features (ad storage, Google signals, ad personalization) are
  always off. GA cookies are host-only, so they're never shared with
  www.symetrix.co.
- The visitor's choice is saved in their browser. **Cookie settings** in the
  footer reopens the banner so they can change it.
- **Global Privacy Control (GPC)** is honoured. If the browser sends the GPC
  opt-out signal (`navigator.globalPrivacyControl`), the page treats it as
  **Decline**: analytics is off, the banner isn't shown, and any existing GA
  cookies are removed. The signal overrides an earlier Accept for as long as the
  browser sends it. **Cookie settings** then explains that GPC is on instead of
  offering a choice.
- Every **Download** click sends a `file_download` event with `driver_brand`,
  `driver_product` and `driver_version`. Register those three as event-scoped
  custom dimensions in GA Admin to report on them.
- Download counts are a **lower bound**. Left click, Ctrl/Cmd+click, Enter and
  middle-click are counted. Right-click → "Save link as…" can't be seen by the
  page, so those downloads are missed. Read the numbers as trends, not exact
  totals.
- Downloads also show up as **outbound clicks**, because the files are served
  from `raw.githubusercontent.com` and GA4's enhanced measurement logs clicks to
  other domains automatically. When reporting outbound clicks, filter out
  `link_domain = raw.githubusercontent.com` so each download isn't counted twice.
  Outbound clicks stay on so that "Manufacturer product page" clicks are still
  tracked.

**Inside Cognio DesignOps** the page is opened with `?analytics=granted` or
`?analytics=denied`, from the app's **Enable usage analytics** setting:

- The page uses that answer instead of asking. The banner and the **Cookie
  settings** link are hidden, because the setting is changed in DesignOps.
- With `denied`, the Google tag isn't loaded at all. Nothing is sent to Google,
  not even Consent Mode's cookieless pings, and any earlier GA cookies are
  removed.
- The answer isn't saved by the page, so a changed setting applies the next
  time the tab opens.
- GPC still overrides `granted`. Without the parameter, the page behaves as
  described above.

The banner and footer link to the Symetrix privacy policy, set by `PRIVACY_URL`
in `index.html`.

## Contents

- `index.html` — the driver library page (hand-written, no build step). Each
  card shows the driver's category, version, minimum supported Cognio Design Ops
  version (`Cognio <minVersion>+`), validation level, and author as badges. When a
  driver's `index.json` entry includes image URLs it shows the brand logo inline
  next to the brand name and the driver screenshot as a clickable thumbnail that
  opens full size in a lightbox.
- `index.json` — machine-readable catalog of released drivers, regenerated on
  each release. Starts empty until the first driver is released. Each entry
  carries the driver's `version` and `minVersion` (the minimum Cognio Design Ops
  version that supports it), `author` (`symetrix` | `manufacturer` |
  `community`; the page adds an Author filter once more than one kind is
  published), and optionally `brandLogoUrl` and `screenshotUrl`
  (with matching `brandLogoPath` / `screenshotPath`), present only when that
  image was shipped — so an imageless driver still renders cleanly. An entry may
  also carry `productUrl`, a link to the manufacturer's product page for the
  3rd-party device, present only when the driver author filled it in; the card
  renders it as a "Manufacturer product page" link.
  Each entry also carries `cogdriverId`, the id inside the driver's
  `.cogdriver`, which Cognio DesignOps uses to show **Installed** / **Update**
  (see **Use inside Cognio DesignOps**).
  Each entry also carries `releaseNotes` — the driver's version history,
  newest first, as `[{ "version": "1.0.1", "date": "2026-12-01", "notes": ["…"] }, …]`.
  The card shows it as a collapsible **Release notes** section with each
  version's publish date (the newest entry is tagged *Latest*); an entry without it renders no section.
- **Linking to a driver.** Every card has an anchor named after the driver's
  file slug, lowercased — e.g.
  `https://drivers.symetrix.co/#shure-ulxd4q` for
  `Drivers/Shure/ULXD4Q/Shure-ULXD4Q.cogdriver`. Opening that link scrolls to
  the card and briefly highlights it (clearing any filters that would hide it).
  Each card's **Copy link** button (shown when you hover over the card)
  puts that URL on the clipboard. The slug
  doesn't change between driver versions, so links stay valid across releases;
  a link to a driver that is no longer listed just opens the full catalog.
- `Drivers/<Brand>/<Product>/` — each released driver's `.cogdriver` bundle and
  `-Info.json` metadata, plus (when provided) the driver screenshot
  `<Slug>.png`. The shared brand logo lives one level up at
  `Drivers/<Brand>/<Brand>.png`. All created and maintained automatically by the
  release pipeline; do not edit by hand.
