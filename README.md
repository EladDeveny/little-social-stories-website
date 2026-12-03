# Little Social Stories: website

The official site for the Little Social Stories iPhone app: home page, privacy policy and support. It is plain HTML and CSS: no JavaScript, no build step, no cookies and no external requests. It is hosted on GitHub Pages.

```
index.html     Home
privacy.html   Privacy Policy (App Store app, TestFlight builds, website, support email)
support.html   Support and FAQ
styles.css     All styles
assets/img     Logo and theme pictures (resized from the app's artwork)
assets/fonts   Fredoka (SIL Open Font License, see OFL.txt), self-hosted
.nojekyll      Serve files as-is on GitHub Pages
```

All paths are relative, so the site works at `https://<user>.github.io/little-social-stories-website/` and on a custom domain.

## Preview locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Before publishing

Search for `todo` (the yellow highlighted placeholders) and `PLACEHOLDER` comments and fill in every one:

- [x] Publisher: Elad Deveny.
- [x] Support and privacy email: littlesocialsstories@gmail.com.
- [x] No postal address. Email provider: Google (Gmail). Retention: "only as long as needed", no fixed period.
- [ ] Effective date: set only after the production archive audit and privacy review (replace the "Not yet in effect" note).
- [x] GitHub account: EladDeveny.
- [ ] Optional: simplified app icon for the header. Save it as `assets/img/app-icon.png` and uncomment the `<img>` in each page's header.
- [ ] Remove the "DRAFT FOR REVIEW" panel in `privacy.html`, only after the production archive audit and privacy review.
- [ ] Legal review of the privacy policy.
- [ ] Confirm the App Store app statements against the signed production build (see the release checks below).
- [ ] Confirm the offline answer by playing every story on an iPhone in Airplane Mode.
- [x] Usage rights for the logo and story artwork confirmed by the publisher.

## Deploy to GitHub Pages

Only after the checklist above is done and approved:

```bash
cd little-social-stories-website
git add -A
git commit -m "Little Social Stories website"
gh repo create little-social-stories-website --public --source=. --push
```

Then on GitHub: **Settings › Pages › Build and deployment › Source: Deploy from a branch**, choose `main` and `/ (root)`, and save. The site appears within a few minutes at:

- Home: `https://eladdeveny.github.io/little-social-stories-website/`
- Privacy Policy: `https://eladdeveny.github.io/little-social-stories-website/privacy.html`
- Support: `https://eladdeveny.github.io/little-social-stories-website/support.html`

Open all three in a private browser window to confirm they load before entering them in App Store Connect (**App Information › Privacy Policy URL**, and **Support URL** on the version page).

## Never add to this repository

App source code, 3D models, narration recordings, API keys, `.env` files, signing credentials, internal documents or analytics exports.
