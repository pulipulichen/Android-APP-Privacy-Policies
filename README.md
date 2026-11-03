# Android-APP-Privacy-Policies

Central repository for storing and maintaining privacy policies for my Android apps.

## App-specific privacy policies

- **PDF Protector** (`info.pulipuli.android.pdfprotector`) — [Privacy Policy (English / 繁體中文)](info.pulipuli.android.pdfprotector/privacy-policy.md) · [HTML version](info.pulipuli.android.pdfprotector/index.html)
- **Share to Clip** (`info.pulipuli.android.share_to_clip`) — [Privacy Policy](info.pulipuli.android.share_to_clip/privacy-policy.md)
- **Image Quick Cutout** (`info.pulipuli.android.image_quick_cutout_editor`) — [Privacy Policy](info.pulipuli.android.image_quick_cutout_editor/privacy-policy.md)
- **Website Shortcut** (`info.pulipuli.app.websiteshortcut`) — [Privacy Policy (English / 繁體中文)](info.pulipuli.app.websiteshortcut/privacy-policy.md) · [HTML version](info.pulipuli.app.websiteshortcut/index.html)
- **General policy** — [Shared Android policy](general/privacy-policy.md)

## Google OAuth — Web Dashboard (WDB 20240106-1707)

- **Web Dashboard / Bill Records (Google Apps Script)** — [Homepage](web-dashboard/index.html) · [Privacy policy](web-dashboard/privacy-policy.html) · [Terms of service](web-dashboard/terms-of-service.html) · [Privacy source](web-dashboard/privacy-policy.md)

Public GitHub Pages URLs (verify before submitting to Google OAuth):

- Homepage: https://pulipulichen.github.io/Android-APP-Privacy-Policies/web-dashboard/
- Privacy: https://pulipulichen.github.io/Android-APP-Privacy-Policies/web-dashboard/privacy-policy.html
- Terms: https://pulipulichen.github.io/Android-APP-Privacy-Policies/web-dashboard/terms-of-service.html

**Important:** This site currently documents the known Bill Records–ErisStar–AppSheet workflow of the Web Dashboard OAuth project. Before OAuth verification, audit the complete Apps Script library and all other workflows using the same OAuth project, validate the precise Drive/Sheets scopes and data handling, and verify that the chosen website domain meets Google's domain-ownership requirements. A GitHub Pages `github.io` URL may not satisfy verification for an external production app; use a custom domain you control if required. Updating this site does not change OAuth publishing status.

## Publishing PDF Protector policy to Google Play

A public, app-specific, browser-readable policy is required by Google Play. The repository includes a self-contained HTML page (no external scripts or tracking) intended for GitHub Pages:

`https://pulipulichen.github.io/Android-APP-Privacy-Policies/info.pulipuli.android.pdfprotector/`

**Before using the GitHub Pages URL in Play Console, enable GitHub Pages for this repository** in **Settings → Pages → Build and deployment → Deploy from a branch → main → /(root)**. Verify the resulting URL loads publicly (including in an incognito window). Pages may not yet be enabled.

The public GitHub-rendered Markdown source is available at:

https://github.com/pulipulichen/Android-APP-Privacy-Policies/blob/main/info.pulipuli.android.pdfprotector/privacy-policy.md

Make sure the policy URL used in **Play Console → App content → Privacy policy** is accessible without login, and add the same link inside the Android app. Keep the Markdown and HTML versions synchronized with changes to app data handling. The official Google Play policy requirements are at https://support.google.com/googleplay/android-developer/answer/10144311 .

## Publishing Website Shortcut policy to Google Play

The public GitHub Pages URL is intended to be:

`https://pulipulichen.github.io/Android-APP-Privacy-Policies/info.pulipuli.app.websiteshortcut/`

The policy source is [`info.pulipuli.app.websiteshortcut/privacy-policy.md`](info.pulipuli.app.websiteshortcut/privacy-policy.md), and the standalone HTML page is [`info.pulipuli.app.websiteshortcut/index.html`](info.pulipuli.app.websiteshortcut/index.html). Before submitting the URL to Google Play, enable GitHub Pages for this repository using `main` and the repository root, then confirm the page loads publicly without sign-in. The app's Google Play metadata and About page use the same URL. Keep the Markdown and HTML versions synchronized with changes to app behavior.

## Maintenance

Update the effective date whenever data-handling practices materially change. Follow the repository's weekly changelog rule.
