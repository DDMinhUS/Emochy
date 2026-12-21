# Emochy

Website, trang tải xuống và tài liệu mô-đun Emochy do Emu duy trì.

Website sử dụng tiếng Việt, gồm nội dung hướng dẫn, nhãn giao diện, thông báo, ngày tháng và tìm kiếm không dấu. Các tên API, đoạn mã mẫu và tên sản phẩm được giữ đúng. Bố cục, hoạt ảnh và đường dẫn hiện có được giữ nguyên.

Live website: https://emochy.vercel.app/

Android releases: https://github.com/DDMinhUS/Emochy-android/releases

Windows releases: https://github.com/DDMinhUS/Emochy-Desktop/releases

Static HTML/CSS/JS. Preview: `python -m http.server 8080`. Release assets come from DDMinhUS/Emochy-android and DDMinhUS/Emochy-Desktop. Only arm64 Android and x64 Windows are distributed.

Production is hosted on **Vercel**, connected directly to `DDMinhUS/Emochy`, production branch `main`. Push website changes to `main` to automatically redeploy the same production URL. `vercel.json` declares a buildless static website served from the repository root. No application signing key or API secret is used by the website.

Android/Windows downloads read GitHub Releases separately. Publishing a new app release updates the download catalog without redeploying the website (browser catalog cache is approximately five minutes). Push app code to the corresponding app repository to run its release pipeline; pushing this website repository only updates the website.

Vercel project: https://vercel.com/ddminhus/emochy

The previous Sites address remains available for already-installed app links: https://emochy-emu.workspace-246577.chatgpt.site/

Website derived from Mochy Music docs (realidkroo and contributors), GPL-3.0. See NOTICE, LICENSE.txt and legal.html. Changes prepared with AI assistance; validation is recorded in the delivery report.
