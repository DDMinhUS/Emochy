# Emochy

Emochy website, downloads and module documentation, maintained by Emu.

Live website: https://emochy-emu.workspace-246577.chatgpt.site/

Android releases: https://github.com/DDMinhUS/Emochy-android/releases

Windows releases: https://github.com/DDMinhUS/Emochy-Desktop/releases

Static HTML/CSS/JS. Preview: `python -m http.server 8080`. Release assets come from DDMinhUS/Emochy-android and DDMinhUS/Emochy-Desktop. Only arm64 Android and x64 Windows are distributed.

The existing site is hosted with Sites. Vercel deployment is being configured directly from this repository's `main` branch; the import currently requires the account owner's email verification before the first deployment can finish. `vercel.json` declares a buildless static website served from the repository root. No application signing key or API secret is needed by this website.

After Vercel is connected, pushing website changes to `main` automatically redeploys the same production URL. New Android/Windows releases are read separately from GitHub Releases by the download pages, so publishing an app release does not require redeploying the website. The original Sites address stays available for links in already-installed apps.

Website derived from Mochy Music docs (realidkroo and contributors), GPL-3.0. See NOTICE, LICENSE.txt and legal.html. Changes prepared with AI assistance; validation is recorded in the delivery report.
