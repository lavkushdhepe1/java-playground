# Java Playground

A static Java code runner website. The site is hosted as static files; Java compilation/execution is handled by the public Wandbox API.

## Publish free with GitHub Pages
1. Sign in to GitHub and create a **Public** repository, e.g. `java-playground`.
2. Extract this ZIP on your device.
3. Upload `index.html` to the **root** of the repository (Add file → Upload files → Commit changes).
4. Open repository **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then Save.
7. Wait for deployment. The website address will be `https://YOUR-USERNAME.github.io/java-playground/`.

GitHub's official guide: https://docs.github.com/en/pages/quickstart

## How the compiler works
- The browser requests the available compiler list from `https://wandbox.org/api/list.json`, selects a Java compiler, then sends the source and optional stdin to `https://wandbox.org/api/compile.json`.
- The website itself needs no paid hosting and has no backend server.
- Wandbox is a third-party public service. It has no SLA and may apply limits or become unavailable. Your website depends on its availability.
- Code is sent to Wandbox when a visitor clicks Run. Do not enter secrets, passwords, personal data or confidential source code.
- This is suitable for a small learning project / demo, not a high-traffic production compiler. For larger usage, arrange your own execution backend and budget for compute/security.
