# Android-APP-Privacy-Policies

Central repository for storing and maintaining privacy policies for my Android apps.

## App-specific privacy policies

- **PDF Protector** (`info.pulipuli.android.pdfprotector`) — [Privacy Policy (English / 繁體中文)](info.pulipuli.android.pdfprotector/privacy-policy.md) · [HTML version](info.pulipuli.android.pdfprotector/index.html)
- **Share to Clip** (`info.pulipuli.android.share_to_clip`) — [Privacy Policy](info.pulipuli.android.share_to_clip/privacy-policy.md)
- **Image Quick Cutout** (`info.pulipuli.android.image_quick_cutout_editor`) — [Privacy Policy](info.pulipuli.android.image_quick_cutout_editor/privacy-policy.md)
- **General policy** — [Shared Android policy](general/privacy-policy.md)

## Publishing PDF Protector policy to Google Play

A public, app-specific, browser-readable policy is required by Google Play. The repository includes a self-contained HTML page (no external scripts or tracking) intended for GitHub Pages:

`https://pulipulichen.github.io/Android-APP-Privacy-Policies/info.pulipuli.android.pdfprotector/`

**Before using the GitHub Pages URL in Play Console, enable GitHub Pages for this repository** in **Settings → Pages → Build and deployment → Deploy from a branch → main → /(root)**. Verify the resulting URL loads publicly (including in an incognito window). Pages may not yet be enabled.

The public GitHub-rendered Markdown source is available at:

https://github.com/pulipulichen/Android-APP-Privacy-Policies/blob/main/info.pulipuli.android.pdfprotector/privacy-policy.md

Make sure the policy URL used in **Play Console → App content → Privacy policy** is accessible without login, and add the same link inside the Android app. Keep the Markdown and HTML versions synchronized with changes to app data handling. The official Google Play policy requirements are at https://support.google.com/googleplay/android-developer/answer/10144311 .

## Maintenance

Update the effective date whenever data-handling practices materially change. Follow the repository's weekly changelog rule.
