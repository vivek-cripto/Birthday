# 🎂 Birthday — Interactive Digital Scrapbook

A creative, interactive birthday website designed to turn a birthday greeting into a digital scrapbook experience. It combines a vintage-inspired visual style with animated elements, photo-gallery styling, and a personalized birthday message.

The interface is built around a burgundy-and-cream theme, with scrapbook details such as envelopes, a binder notebook, Polaroid-style photographs, a film strip, and a layered postcard.

## ✨ Features

- **Interactive birthday cover:** An illustrated envelope acts as the entry point to the scrapbook.
- **Scrapbook-style layout:** A binder-inspired notebook, decorative paper elements, and layered postcard presentation create a personal keepsake feel.
- **Photo presentation:** Polaroid frames and a 35mm film-strip gallery provide a visual way to display memories.
- **Animated details:** Includes floating decorative elements, candle-flame animation, camera flash effects, and a confetti burst.
- **Personal birthday message:** A handwritten-style message is presented as part of the final postcard composition.
- **Cassette-style music interaction:** An animated cassette interface adds a music-themed detail to the experience.
- **Responsive styling:** The layout includes adaptations for smaller screens.
- **Customizable presentation:** The page includes customization-related controls, including postcard orientation.

## 🛠️ Built With

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and content |
| CSS3 | Styling, layouts, transitions, and animations |
| JavaScript | Interactive behaviour |
| Tailwind CSS | Utility-based styling, loaded through CDN |
| Google Fonts | Typography |

This project is implemented as a static front-end website. It does not require a backend or database to run.

## 📁 Project Structure

```text
Birthday/
│
├── index.html        # Main webpage and interactive experience
├── img/              # Image assets used by the project
├── download.png      # Image asset
├── postcard.png      # Postcard artwork
├── postcard12.png    # Additional postcard artwork
├── song.mp3          # Audio asset
└── README.md         # Project documentation
```

*The `img/` directory contains supporting visual assets. Keep the existing asset names and relative paths intact when moving or deploying the project.*

## 🚀 Getting Started

You can run the project locally without installing packages.

### 1. Clone the repository

```bash
git clone https://github.com/vivek-cripto/Birthday.git
```

### 2. Open the project folder

```bash
cd Birthday
```

### 3. Run the website

Open `index.html` directly in your browser.

Alternatively, use the **Live Server** extension in Visual Studio Code:

1. Open the project folder in VS Code.
2. Install the Live Server extension if it is not already installed.
3. Right-click `index.html`.
4. Select **Open with Live Server**.

## 🖼️ Screenshots

You can add screenshots of the website here to show the different sections of the experience.

Suggested organization:

```text
Birthday/
└── screenshots/
    ├── home.png
    ├── scrapbook.png
    ├── photo-gallery.png
    └── postcard.png
```

After adding the screenshots, embed them in this section:

```markdown
![Birthday Cover](screenshots/home.png)

![Scrapbook View](screenshots/scrapbook.png)

![Photo Gallery](screenshots/photo-gallery.png)

![Birthday Postcard](screenshots/postcard.png)
```

## 🎨 Customization

You can personalize the experience by editing the existing project files:

- **Birthday text:** Update the relevant text in `index.html`.
- **Images:** Replace the existing image assets while keeping their filenames and paths, or update the corresponding image references in the HTML.
- **Postcard design:** Replace the postcard artwork with your own image and adjust its orientation/layout if needed.
- **Colors and styling:** Modify the CSS variables and style rules in `index.html`.
- **Typography:** Change the Google Fonts import and the corresponding font-family declarations.
- **Music asset:** Replace `song.mp3` with an audio file you have permission to use, and preserve or update the audio file reference in the page.

## 🌐 Deployment

Since this is a static website, it can be hosted using GitHub Pages or another static-site hosting service.

### Deploy with GitHub Pages

1. Open the repository on GitHub.
2. Navigate to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and the `/ (root)` folder.
5. Save the settings.
6. Wait for GitHub Pages to publish the site.

Your website will be available at:

`https://vivek-cripto.github.io/Birthday/`

## 📌 Notes

- Keep the `img/` folder and referenced media files in the expected locations.
- If you rename or move an asset, update its path in `index.html`.
- Audio playback may require a user interaction depending on the browser's autoplay policy.
- Use images, fonts, and audio that you own or are licensed to use.

## 👨‍💻 Author

**Vivek Rawat**

- GitHub: [@vivek-cripto](https://github.com/vivek-cripto)
- Project: [Birthday](https://github.com/vivek-cripto/Birthday)

---

Made with ❤️ to make birthday wishes more memorable.
