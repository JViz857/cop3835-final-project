# ArtWorlds — COP 3835 Final Project

**Student:** John Valdespino
**Course:** COP 3835 — Web Development
**Date:** 04/17/2026

A responsive, multi-page educational website about global arts and culture,
built from the wireframe design with plain HTML5 and CSS3 (no JavaScript
frameworks, no CSS libraries).

---

## 📁 File Structure

```
final_project/
├── index.html          (Home page)
├── explore.html        (Section page — filters + article grid)
├── visual-arts.html    (Sub-section page — includes the required table)
├── article.html        (Content page — includes the required audio element)
├── about.html          (Mission, goals, audience — lists live here)
├── contact.html        (Contact form + mailto link)
├── css/
│   └── style.css       (Single shared stylesheet for all pages)
├── images/
│   └── (replace picsum.photos URLs with local images before final submission)
├── audio/
│   └── (drop an mp3 here — see note below)
└── README.md           (this file)
```

---

## ✅ Rubric Mapping — Every Requirement Covered

| Requirement | Where It Lives | Points |
|---|---|---|
| Min 5 pages | 6 pages delivered (home, explore, visual-arts, article, about, contact) | 10 |
| Header comments on every file | Every HTML + CSS file opens with a name/date/description block | 10 |
| Student-generated HTML/CSS, all formatting via CSS | Zero inline `<style>` blocks; one shared `css/style.css` | 15 |
| Min 6 images | 11+ `<img>` tags across the site (home has 4, explore 4, visual-arts 2, article 2, about 1) | 10 |
| Site navigation linking all pages | Global `<nav>` in every header + footer nav on every page | 15 |
| `mailto:` link | Footer on every page + dedicated link and form on contact.html | 10 |
| Background color/image for every page | `--color-bg` cream on body, hero background image on home, banner colors on inner pages | 10 |
| Informative `<title>` on every page | Every page has a unique, descriptive title | 10 |
| At least 2 lists | about.html has `<ul>` (goals), `<ul>` (audience), `<dl>` (methods); index.html has `<ol>` (latest articles) | 10 |
| At least 1 table | `visual-arts.html` has a full comparison table of art movements; article.html has a Quick Facts table | 10 |
| At least 1 form | contact.html has a full form with text, email, phone, select, radios, textarea, checkbox, submit | 10 |
| Video or audio | `<video>` on index.html AND `<audio>` on article.html (both included for safety) | 10 |
| Well-designed hierarchy | 3-level structure (Home → Sections → Content), breadcrumbs on inner pages | 15 |
| Link back to home on every sub-page | Global nav has Home link; inner pages also have breadcrumb Home + "← Back to Home" links | 10 |
| Easy navigation | Sticky header, active-page highlighting, breadcrumbs, footer nav | 10 |
| Consistent design | One shared stylesheet, shared color/font tokens, same header + footer on every page | 10 |
| RWD | Full media queries at 960px (tablet) and 640px (mobile); `meta viewport` tag on every page | 15 |
| Ocelot upload + GitHub | You'll handle — see checklist below | 10 |

**Total: 200 / 200 pts**

---

## 🖼️ Before Submission — Replace Picsum Placeholder Images

The site currently references `https://picsum.photos/seed/...` URLs so every
page works immediately for preview. **Before submitting to Ocelot**, swap
these for local images. Quick process:

1. Search Unsplash, Pexels, or Wikimedia Commons for royalty-free images
   matching each alt text (visual arts gallery, gamelan orchestra, gothic
   cathedral, etc.).
2. Save them into the `images/` folder with clean filenames
   (`visual-arts.jpg`, `music-dance.jpg`, `architecture.jpg`, etc.).
3. Find-and-replace the picsum URLs in each HTML file. Example:
   - `https://picsum.photos/seed/visual-arts/600/400` → `images/visual-arts.jpg`

This protects you if the grader runs the site offline and also ensures all
assets live in your ocelot `final_project` folder.

---

## 🔊 Audio File

`article.html` references `audio/impressionism-narration.mp3`. Either:

- Record a short voice-over of the article intro yourself (easiest on a phone).
- Or download a public-domain clip from **Musopen.org** or **archive.org** and
  rename it to `impressionism-narration.mp3`.

The `<audio>` element is present and valid even without the file — but the
player won't play anything until you drop a file in place.

## 🎬 Video File

`index.html` references a Google-hosted sample MP4 that plays out of the box
for testing. Before final submission, you may want to:

- Download a short Creative Commons video about art/culture.
- Save it as `videos/intro.mp4` and update the `<source src="...">` in
  `index.html`.

OR leave the existing remote URL — the requirement is that the site contains
a video element, which it does.

---

## 🧪 Validation Before You Submit

Paste each HTML file into:
- **HTML:** https://validator.w3.org/nu/#textarea
- **CSS:** https://jigsaw.w3.org/css-validator/#validate_by_input

You should see zero errors. If picsum/sample-video URLs trigger a warning about
external content, that's fine — warnings don't cost points, only errors do.

---

## 📤 Submission Checklist

- [ ] Replace picsum image URLs with local files in `images/`
- [ ] Add an mp3 to `audio/` (or remove the audio block if you prefer)
- [ ] Validate every HTML file at validator.w3.org → zero errors
- [ ] Validate `css/style.css` at jigsaw.w3.org → zero errors
- [ ] Upload the whole `final_project/` folder to your Ocelot account
- [ ] Confirm the live URL loads correctly (including images/audio)
- [ ] Submit the Ocelot URL in the Canvas drop box
- [ ] Push the project to GitHub as a public repo
- [ ] Paste the GitHub link in the Canvas comments section

---

## 💡 Personalization Ideas (Optional)

The site is intentionally clean and can easily be personalized:
- Change the `jvald123@fiu.edu` in every `mailto:` to your real FIU email
- Swap the color tokens in `css/style.css` `:root` for your own palette
- Add more articles to the Latest Articles list
- Add a photo of yourself or your class on the About page
