<h1 align="center">Subtle for YouTube</h1>

<p align="center"><strong>Minimal YouTube Subscriptions and Home feeds that feel native.</strong></p>

<p align="center">
  <a href="https://github.com/justintylerm/subtle-youtube/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/justintylerm/subtle-youtube?style=flat-square"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-2f3640?style=flat-square"></a>
  <img alt="Chrome Manifest V3" src="https://img.shields.io/badge/Chrome-Manifest%20V3-ef5f55?style=flat-square">
</p>

<p align="center">
  <img src="assets/grid-view.jpg" alt="Subtle for YouTube Grid view on the desktop YouTube Subscriptions feed, with two watched videos dimmed" width="100%">
</p>

Subtle for YouTube is a free, open-source Chrome extension for the **desktop YouTube Subscriptions and Home feeds**. It adds three views and a small set of focus controls inside YouTube's own interface. Subtle is released under the [MIT License](LICENSE).

Subtle works on [`youtube.com/feed/subscriptions`](https://www.youtube.com/feed/subscriptions) and on the [YouTube Home page](https://www.youtube.com/). The player, search, and channel pages stay unchanged.

## Three views

Subtle adds a view selector to YouTube's header. The view you choose applies to both feeds, and Subtle remembers it.

### Grid view

A three-column grid of recent uploads, shown in the screenshot at the top of this page. Grid view removes Shorts and other shelves, and it has its own [focus controls](#focus-controls).

### List view

A compact list with one video on each row. List view removes thumbnails and keeps the title, channel, upload date, and duration.

<p align="center">
  <img src="assets/list-view.jpg" alt="Subtle for YouTube List view on the desktop YouTube Subscriptions feed, with one video title on each row" width="100%">
</p>

### Default view

YouTube's own desktop layout. Switch back at any time without reloading the page.

<p align="center">
  <img src="assets/default-view.jpg" alt="Subtle for YouTube Default view, which shows the standard desktop YouTube Subscriptions feed" width="100%">
</p>

## The Home page

Subtle treats the YouTube Home page the same way as the Subscriptions feed. Home gets the same three views, the same focus controls, and grayscale mode.

In Grid view and List view, Subtle makes these changes to Home:

- Hides the row of topic chips under the header
- Hides Shorts and other shelves

Home still loads more videos as you scroll. Default view returns Home to YouTube's layout.

<p align="center">
  <img src="assets/home-default.jpg" alt="The desktop YouTube Home page in Default view, with the topic chips, avatars, and view counts that YouTube shows" width="49%">
  <img src="assets/home-grid.jpg" alt="The same YouTube Home page in Subtle for YouTube Grid view, without topic chips, avatars, or view counts" width="49%">
</p>

<p align="center"><em>Home in Default view, and the same page in Grid view.</em></p>

## Focus controls

Open Subtle from Chrome's toolbar to choose what Grid view shows. Every switch starts on, and a change applies without a reload.

<p align="center">
  <img src="assets/grid-settings.png" alt="Subtle for YouTube Grid settings, with switches for channel avatars, view counts, autoplay previews, multi-creator uploads, livestreams, verified badges, and watched videos" width="320">
</p>

- **Hide channel avatars** removes the channel picture beside each title.
- **Hide view counts** removes view counts and the view icon.
- **Disable autoplay previews** stops thumbnails from playing when you point at them.
- **Hide multi-creator uploads** hides collaborations that credit more than one channel.
- **Hide livestreams** hides live streams, and finished streams labeled "Streamed".
- **Hide verified badges** removes the check mark beside channel names.
- **Dim watched videos** fades a video after you have played 70% or more of it.

Grid view and List view also remove Shorts and mixed-content shelves. No switch controls that behavior.

### Grayscale mode

Use the half-tone circle in YouTube's header to remove color from the Subscriptions and Home pages. Grayscale mode applies to thumbnails and previews, and it works in every view.

<p align="center">
  <img src="assets/grayscale.jpg" alt="Subtle for YouTube Grid view with grayscale mode on, so every thumbnail is black and white" width="100%">
</p>

## Designed to disappear

Subtle places its view selector inside YouTube's existing desktop header and follows the site's spacing, typography, colors, menus, and light or dark theme. Changes apply instantly, with no separate dashboard. On narrow or mobile-sized windows, Subtle steps aside and restores YouTube's layout.

## Install

1. Download the ZIP from the [latest release](https://github.com/justintylerm/subtle-youtube/releases/latest).
2. Unzip it somewhere you plan to keep it.
3. Open `chrome://extensions` in Chrome.
4. Turn on **Developer mode**.
5. Choose **Load unpacked** and select the unzipped folder.
6. Open the [desktop YouTube Subscriptions feed](https://www.youtube.com/feed/subscriptions) or the [Home page](https://www.youtube.com/).

The header control switches views. Open Subtle from Chrome's toolbar to customize Grid view.

## Privacy

Subtle has no analytics, ads, trackers, account access, or remote services. It stores only your display preferences in Chrome's local extension storage.

Read the full [privacy policy](PRIVACY.md).

## Browser and page support

- Google Chrome and Chromium-based desktop browsers
- YouTube's desktop Subscriptions and Home pages only
- Chrome Manifest V3

YouTube changes its page structure regularly. If something looks wrong, open an [issue](https://github.com/justintylerm/subtle-youtube/issues) with your browser version and a screenshot.

## Contributing

Subtle has no build step or runtime dependencies. Bug reports and focused pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the local development workflow.

## Disclaimer

Subtle for YouTube is an independent, open-source project and is not affiliated with, endorsed by, or sponsored by YouTube or Google. YouTube is a trademark of Google LLC.

## License

Subtle for YouTube is open source under the [MIT License](LICENSE). You can use, copy, change, and share it, including in commercial work, if you keep the copyright and license notice.

Copyright (c) 2026 justintylerm
