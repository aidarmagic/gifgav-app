<h1 align="center">GIFGAV</h1>

<p align="center"><b>Free countdown timer GIF generator for emails, websites and more.<br>Everything renders in your browser: no sign-up, no uploads.</b></p>

<p align="center">
  <a href="https://aidarmagic.github.io/gifgav-app/"><img src="https://img.shields.io/badge/open-gifgav-7B61FF" alt="Open GIFGAV"></a>
  <img src="https://img.shields.io/badge/languages-17-10091a" alt="17 languages">
  <img src="https://img.shields.io/badge/price-free-2ea44f" alt="Free">
  <img src="https://img.shields.io/github/license/aidarmagic/gifgav-app" alt="License: MIT">
</p>

<p align="center"><a href="README.ru.md">Русская версия</a></p>

<p align="center"><img src="docs/demo.webp" width="800" alt="Countdown timer GIFs in different styles and languages made with GIFGAV"></p>

<p align="center">
  <a href="https://boosty.to/aidarmagic/donate"><img src="docs/boosty-en.svg" height="44" alt="Support on Boosty"></a>&nbsp;
  <a href="https://ko-fi.com/aidarmagic"><img src="docs/kofi-en.svg" height="44" alt="Support on Ko-fi"></a>
</p>

## Why

A countdown timer in an email has to be a GIF: email clients do not run scripts. Most timer services want an account, a subscription or your traffic. GIFGAV makes the GIF right in your browser in about a minute, for free.

## What it can do

- **Two modes.** Count down to an exact date or for a set duration.
- **Any segments.** Days : Hours : Minutes : Seconds, Hours : Minutes : Seconds or Minutes : Seconds, with a colon, a space or nothing in between.
- **Five styles.** Text, text in blocks, flip cards, circles and a digital display, with a standard or slide animation.
- **Your brand.** Any colors for the background, digits, labels and blocks, or a transparent background. Fonts from Google Fonts or the ones installed on your computer.
- **17 languages.** Pick several languages and get a timer for each one, bundled into a single ZIP.
- **Sharp on any screen.** True 1x, 2x and 3x rendering, no upscaling.
- **Size control.** FPS, GIF length and looping: play forever or exactly once.

## How to use

<p align="center"><img src="docs/app-en.png" width="800" alt="GIFGAV generator: settings on the left, preview on the right"></p>

1. Open **[aidarmagic.github.io/gifgav-app](https://aidarmagic.github.io/gifgav-app/)** and click **Try it**. The RU / EN switch is in the top right corner.
2. **Settings.** Pick the mode: **Duration** or **To date**. Set the segments, separator, FPS and GIF length. Turn **Loop** off if the timer should play only once.
3. **Styles.** Choose the look, the animation and the colors. Turn on **No background** for dark or colored email templates.
4. **Localization.** Pick one or more languages for the labels.
5. **Fonts.** Choose a font, its size and weight. **Allow access** shows the fonts installed on your computer (Chrome and Edge).
6. Click **Generate GIF**, choose the scale (1x, 2x or 3x) and click **Download**. With several languages, **Download all** saves one ZIP.

### Adding the timer to an email

1. Upload the GIF to any hosting your email tool can reach: your ESP's file manager, S3, Cloudinary or a CDN.
2. Insert it as an image: `<img src="https://your-host/timer.gif" width="..." alt="Sale ends soon">`. For a 2x GIF set `width` to half of its real width.
3. Send a test email before the campaign.

Good to know:

- A GIF cannot change after it is made. A **To date** timer shows the time left at the moment you generate it, so generate it right before sending.
- Most email clients play animated GIFs. Classic Outlook for Windows (2007 and later) shows only the first frame.
- More FPS and a longer GIF mean a bigger file. For emails, keep the GIF small.

## Privacy

The timer is drawn on a canvas and encoded into a GIF in your browser. Your settings and GIFs are not sent anywhere, and there are no accounts or analytics. The page loads the [gif.js](https://github.com/jnordberg/gif.js) and [JSZip](https://github.com/Stuk/jszip) libraries and the fonts from public CDNs (jsDelivr, Google Fonts).

## Run it yourself

GIFGAV is a static site with no build step. Clone the repository and serve the folder with any web server, for example:

```
git clone https://github.com/aidarmagic/gifgav-app.git
cd gifgav-app
npx serve .
```

Then open the address it prints. `index.html` is the landing page, `app.html` is the generator. Opening the files directly from disk may not work, because the GIF encoder runs in a web worker.

## Contributing

Bug reports and ideas are welcome in [Issues](https://github.com/aidarmagic/gifgav-app/issues). Please include your browser and the settings you used.

## License

The code is under the [MIT](LICENSE) license. The SF Pro Display fonts in `assets/fonts` belong to Apple and are not covered by it.
