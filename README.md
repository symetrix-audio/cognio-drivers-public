# Cognio Driver Library

Released Cognio managed device drivers from Symetrix, and the website that
lists them: **https://drivers.symetrix.co/**

## Using the library

Each driver has a card showing what it controls, its version, the minimum
Cognio DesignOps version it needs, who wrote it, and how it has been
validated. Click **Download** to get the driver as a `.cogdriver` file.

You can search, and filter by manufacturer, category and validation level:

- **Spec-built:** built from the manufacturer's published control protocol,
  but not yet tested on a real device.
- **Hardware-verified:** tested by the driver's author against the real device.
- **Field-validated:** confirmed in a live installation by a customer or the
  manufacturer.

Each card has release notes listing what changed in each version.

To share a driver, hover over its card and click **Copy link**. The link keeps
working when the driver is updated.

The page follows your system's light or dark setting.

## Use in Cognio DesignOps

Cognio DesignOps shows this library in a tab of its own (**Tools → Control
Driver Library**).

- **Downloads go straight into your site.** Clicking **Download** adds the
  driver to the open site's Toolkit, under Managed Devices.
- **Installed drivers are marked.** Drivers already in your site's Toolkit
  show **Installed**, or **Update** when a newer release is available. To do
  this, DesignOps tells the page which drivers the open site has and which
  release each came from. That information stays on your computer; the page
  doesn't send it anywhere.
- **Filter by what your site has.** An **In This Site** filter, above the
  others, shows only the drivers that are **Installed** or have an **Update
  available**. It only appears in DesignOps.
- **Analytics follow your DesignOps setting.** The page doesn't show a cookie
  banner in DesignOps. It uses your **Enable usage analytics** setting instead
  (see below).
- The page leaves out its own heading, since the DesignOps tab is already
  titled Control Driver Library.
- Links to other websites open in your web browser.

## Analytics and privacy

The library uses Google Analytics to count visits and driver downloads, so we
know which drivers matter most.

- **What's recorded:** page visits, and for each download, the driver's brand,
  product and version. Clicks on links to manufacturers' websites are recorded
  too.
- **No advertising.** Advertising features and Google signals are turned off,
  and the data is used only for analytics. Analytics cookies belong to this
  site alone and aren't shared with www.symetrix.co.
- **Your choice:**
  - In the EEA, the UK and Switzerland, analytics is off until you click
    **Accept** in the cookie banner.
  - Elsewhere it's on unless you click **Decline**.
  - Your choice is remembered in your browser. **Cookie settings** at the
    bottom of the page lets you change it.
- **Global Privacy Control** is honoured. If your browser sends it, analytics is
  off, you won't be asked, and any analytics cookies are removed.
- **In Cognio DesignOps** there is no banner. When **Enable usage analytics**
  is on, visits and downloads are counted as described above. When it's off,
  Google Analytics isn't loaded at all. Global Privacy Control still applies.

See the [Symetrix privacy policy](https://www.symetrix.co/symetrix-privacy-policy).

## What's in this repository

- `index.html`: the library page.
- `index.json`: the catalog of released drivers, which the page reads. It's
  updated with every release.
- `Drivers/<Brand>/<Product>/`: each driver's `.cogdriver` file and metadata,
  with a screenshot when there is one.

Drivers are published here by Symetrix's release process. Please don't edit
these files by hand.
