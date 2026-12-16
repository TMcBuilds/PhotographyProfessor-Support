# Photography Professor: Support

The public support and privacy pages for **Photography Professor**, an iPhone photography coach for DSLR, mirrorless and iPhone shooters.

- [`index.html`](index.html): the support page (help, FAQ and how to get in touch)
- [`privacy.html`](privacy.html): the privacy policy

## Publishing the pages

These are plain static pages, so GitHub Pages can serve them for free:

1. Make sure this repository is **public**.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, then save.

After a minute or two the pages are live at:

- Support URL: `https://tmcbuilds.github.io/PhotographyProfessor-Support/`
- Privacy Policy URL: `https://tmcbuilds.github.io/PhotographyProfessor-Support/privacy.html`

Use those two addresses in App Store Connect and in the app's `AppLinks`.

## Keeping it in sync

The privacy policy here matches `AppStore/PrivacyPolicy.md` in the app repository. If the app's data handling ever changes, update both and the "Last updated" date.
