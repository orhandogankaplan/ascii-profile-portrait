<p align="center">
  <img src="./assets/demo.svg" width="100%" alt="Animated ASCII portrait that draws itself, with contribution stats underneath" />
</p>

<h1 align="center">ascii-profile-portrait</h1>

<p align="center">
  Turn your photo into an ASCII portrait that draws itself, dot by dot, every time someone opens your GitHub profile.<br>
  <a href="https://orhandogankaplan.github.io/ascii-profile-portrait/"><b>Open the generator</b></a> ·
  <a href="#step-by-step-guide">Step-by-step guide</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#troubleshooting">Troubleshooting</a>
</p>

---

The portrait above is a single SVG file. There is no server, no GitHub Action and no third-party image service behind it. GitHub loads the file like any other image, and a few lines of CSS inside the SVG make each group of characters fade in one after another.

The generator runs completely in your browser. Your photo is never uploaded anywhere.

## What you need

- A GitHub account.
- A photo of yourself. Your GitHub profile picture works fine.
- About five minutes.

## Step-by-step guide

### 1. Create your profile repository

GitHub shows a special README on your profile page. It comes from a public repository that has **exactly the same name as your username**.

1. Go to [github.com/new](https://github.com/new).
2. In **Repository name**, type your username. For user `octocat` that's `octocat`. GitHub shows a note saying this is a special repository.
3. Choose **Public**.
4. Tick **Add a README file**.
5. Click **Create repository**.

Already have this repository? Skip to step 2.

### 2. Generate your portrait

1. Open the [generator](https://orhandogankaplan.github.io/ascii-profile-portrait/).
2. Type your GitHub username and click **Load**, or drop a photo onto the upload area.
3. Adjust the settings until the face is easy to recognize. The [settings reference](#settings-reference) explains each one.
4. Click **Download portrait.svg**.

Tip: open the generator as `https://orhandogankaplan.github.io/ascii-profile-portrait/?user=YOUR-USERNAME` and your profile photo loads straight away.

### 3. Upload the SVG to your profile repository

1. Open your profile repository (`github.com/YOUR-USERNAME/YOUR-USERNAME`).
2. Click **Add file → Upload files**.
3. Drag `portrait.svg` into the page.
4. Click **Commit changes**.

The file now sits next to your `README.md`.

### 4. Show it in your README

Open `README.md`, click the pencil icon, and paste this at the very top. Replace `YOUR-USERNAME` in both places:

```html
<p align="center">
  <img src="https://raw.githubusercontent.com/YOUR-USERNAME/YOUR-USERNAME/main/portrait.svg?v=1" width="100%" alt="ASCII portrait of YOUR-USERNAME" />
</p>
```

Commit the change and open `github.com/YOUR-USERNAME`. The portrait draws itself on every page load.

> If your repository's default branch is `master` instead of `main`, change `main` in the link.

### 5. Updating the portrait later

GitHub caches images from READMEs for a while. When you upload a new `portrait.svg`, raise the number at the end of the link so visitors get the new file:

```diff
- .../portrait.svg?v=1
+ .../portrait.svg?v=2
```

## Settings reference

| Setting | What it does | Good starting point |
| --- | --- | --- |
| Detail | Number of characters per row. More detail shows more of the face but makes the file bigger. | 120–160 |
| Edge sharpening | Makes eyebrows, eyes, the mouth and the outline of your hair stand out. Too much looks noisy. | 1.5–2 |
| Brightness curve | Below 1 brightens dark areas, above 1 darkens them. | 0.8–0.9 |
| Background removal | **Smart** finds the color around the edges of your photo and removes everything close to it. **Oval crop only** keeps the photo but cuts it to an oval. **Keep everything** draws the full square. | Smart |
| Removal strength | How different a pixel has to be from the background to stay. Raise it if background shows up, lower it if parts of your face disappear. | 0.12–0.2 |
| Invert | Swaps light and dark. Use it for a dark subject on a light background. | Off |
| Character color | Grey matches GitHub's dark theme. Green and amber give a terminal look. Custom lets you pick any color. | Grey |
| Card background | GitHub dark, GitHub light, or transparent. | GitHub dark |
| Drawing order | Top to bottom, from the center outward, random dots, or no animation. | Top to bottom |
| Duration | How long the drawing takes, in seconds. | 4–6 |
| Stats | Optional numbers and a line chart under the portrait. | Off |

### Picking a good photo

- Face the camera, with your head and shoulders in the frame.
- A plain background in one color works best with **Smart** removal.
- Strong, even light on your face gives the clearest result. Shadows across half of the face turn into empty space.
- A square photo is ideal. Other shapes are cropped to the center square.

## How it works

1. **Sampling.** The photo is cropped to a square and drawn onto a small canvas, one pixel per character. Characters are taller than they are wide, so the canvas has fewer rows than columns (a 4.5 × 7.875 cell).
2. **Sharpening.** A blurred copy of the image is subtracted from the original (an unsharp mask). This is what makes facial features readable at such a low resolution.
3. **Background removal.** The generator averages the pixels along the border of the photo to estimate the background color. Pixels close to that color, or outside a centered oval, are dropped. The mask is softened so edges fade instead of cutting off hard.
4. **Character ramp.** Every remaining pixel's brightness picks a character from a 70-step ramp that goes from `.` and `'` up to `#`, `%`, `@` and `$`. Five shades of the chosen color add a second level of depth.
5. **SVG output.** Characters are grouped into short runs and written as `<text>` elements. `textLength` locks every run to the exact grid width, so the portrait lines up no matter which monospace font the viewer has.
6. **Animation.** Each run starts invisible and gets its own `animation-delay`. A CSS `@keyframes` rule fades it in with a short bright flash. GitHub allows CSS animations inside SVG images, but it does not allow JavaScript, which is why everything here is pure CSS.
7. **Reduced motion.** Viewers who turned on "reduce motion" in their operating system see the finished portrait right away.

## Troubleshooting

**The portrait does not appear, only a broken image icon.**
Open the link on its own in a browser tab. It should show the SVG. The usual causes are a typo in the username, a file name other than `portrait.svg`, or a branch called `master` instead of `main`.

**I uploaded a new version but still see the old one.**
That's GitHub's image cache. Raise the `?v=` number in the README link.

**The animation does not play.**
It plays once, when the image loads. Reload the page to see it again. It also stays off if your operating system has "reduce motion" turned on.

**Part of my face is missing.**
Lower **Removal strength**, or switch **Background removal** to **Oval crop only**. This happens when your skin or hair is close to the background color.

**There's noise around my head.**
Raise **Removal strength**, or use a photo with a plainer background.

**The file is very large.**
Lower **Detail**. Around 140 characters per row usually gives a file of 150–250 KB.

**Does this work with GitHub's light theme?**
Yes. Pick **GitHub light** as the card background and the characters switch to dark shades automatically. The default dark card also looks fine on the light theme, as a dark box.

## Run the generator locally

It's one HTML file with no build step:

```bash
git clone https://github.com/orhandogankaplan/ascii-profile-portrait.git
cd ascii-profile-portrait
python3 -m http.server 8000
# open http://localhost:8000
```

## Contributing

Issues and pull requests are welcome. Ideas that would make this better:

- A GitHub Action that regenerates the stats every day
- More drawing orders (spiral, left to right, face first)
- A color mode that keeps the photo's original colors

## License

[MIT](LICENSE). Use it, change it, ship it.

Made by [@orhandogankaplan](https://github.com/orhandogankaplan). If you put a portrait on your profile, a star helps other people find this.
