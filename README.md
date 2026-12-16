# DriveOS Official Website

A responsive, automotive-inspired static website for the DriveOS Android launcher project. It is configured for **MAPPS** and free hosting with GitHub Pages.

## 1. Create the website repository

Create a **public** GitHub repository named:

`DriveOS-Website`

Account: `https://github.com/MAPPS`

## 2. Upload the website files

Upload `index.html`, `style.css`, and `script.js` to the repository root. You can upload the `assets` folder too when you add your own images.

## 3. Publish with GitHub Pages

In the repository:

1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Choose branch `main` and folder `/ (root)`.
4. Click **Save**.

Your website URL will be:

`https://mapps.github.io/DriveOS-Website/`

It may take a few minutes for the first deployment.

## 4. Publish your APK

The website's download button points to this exact release asset URL:

`https://github.com/MAPPS/DriveOS-Website/releases/latest/download/DriveOS.apk`

To make it work:

1. Build a **signed release APK** in Android Studio.
2. In the `MAPPS/DriveOS-Website` repository, open **Releases → Create a new release**.
3. Create tag `v1.0.0` and title `DriveOS v1.0.0`.
4. Attach your APK and name the uploaded file exactly **DriveOS.apk**.
5. Publish the release.

The download button will then download the latest release asset. For future updates, publish a new release and attach the new APK using the same filename, `DriveOS.apk`.

## 5. Update website content

- Edit `index.html` for text, sections and links.
- Edit `style.css` for colours, layout and typography.
- Edit `script.js` for small interactive behaviours.
- Replace the illustrative dashboard visual with real DriveOS screenshots when available.

### Important

- GitHub Pages hosts the static website for free on a public repository.
- GitHub Releases stores the APK separately from the website source.
- The current APK link is preconfigured for the `MAPPS/DriveOS-Website` repository. If you choose a different repository name, update the release URLs in `index.html`.
- This package does not contain your APK; attach your own signed APK to the GitHub release.
- The car and dashboard artwork on the page is an original CSS/SVG illustration and a conceptual UI preview, not a screenshot of the current app.
- Clearly test the APK on your target Android head unit before recommending it for use in a vehicle. Never interact with the screen while driving.

## Files

```text
DriveOS-Official-Website/
├── index.html
├── style.css
├── script.js
├── assets/
└── README.md
```
