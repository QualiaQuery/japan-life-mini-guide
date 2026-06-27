# Filipino Guide for Daily Life in Japan

A small static website for Filipino / Tagalog readers who need simple daily-life tips for travel, short stays, or a new life in Japan.

The first language is Filipino. Public descriptions mention both Filipino / Tagalog, while article body text uses Filipino / Tagalog with simple English in a clear, friendly Taglish style.

The site covers practical everyday topics such as konbini, 100 yen shops, trains, IC cards, coin laundry, ATMs, seasonal items, common signs, and useful Japanese words. It does not cover visa, legal, tax, or medical judgment topics.

## Technical policy

The current site uses static HTML, CSS, and minimal JavaScript only. It has no database, CMS, backend, login, form, or comments.

Keep this static HTML structure while the site is small. If the number of articles or languages grows, consider moving the content to Markdown or JSON and generating the site with a static site generator such as Astro.

## Structure

```text
/
├─ index.html
├─ fil/
│  ├─ index.html
│  └─ guides/
├─ assets/
│  ├─ css/style.css
│  ├─ js/main.js
│  └─ images/guides/
├─ robots.txt
├─ sitemap.xml
└─ README.md
```

The root `index.html` is the language selector. Filipino is the first available language and uses `/fil/`.

## Publish on GitHub Pages

1. Create a GitHub repository and add all files from this directory.
2. Push the files to the default branch, usually `main`.
3. Open the repository's `Settings` > `Pages`.
4. Select `Deploy from a branch`, choose `main`, and use the root folder `/`.
5. Save and wait for the GitHub Pages URL to become available.

Internal links use relative paths so the site can work under a project URL such as `https://username.github.io/repository-name/`.

## Add a Filipino article

1. Create `/fil/guides/slug.html` by following an existing article.
2. Add the article card to `/fil/index.html`.
3. Update Good first reads and Related guides when useful.
4. Add the article URL to `sitemap.xml`.
5. If an image is available, save it in `/assets/images/guides/slug/`.
6. Check all page, asset, anchor, and related-guide links.

Use this article section order:

1. Short summary
2. What is it?
3. When do you use it?
4. How to use / What to do
5. Tips
6. Quick Q&A
7. Useful Japanese words
8. Quick reminder

Each article should also include a title, meta description, basic OGP and Twitter Card tags, `lang="fil"`, breadcrumb, category and audience labels, Available languages, Related guides, and a Back to Filipino home link.

Quick Q&A should contain about three practical questions. Keep answers to two or three short sentences, avoid firm claims when details vary, and use wording such as `usually`, `depende sa branch`, `some stores`, or `kung accepted` when appropriate. Do not add FAQPage JSON-LD unless it is reviewed separately later.

Useful Japanese words should use this pattern:

```text
Romanized Japanese: Filipino explanation / simple English explanation.
```

## File name rules

- Use lowercase English letters, numbers, and hyphens only.
- Do not use spaces.
- Keep each slug short and descriptive, for example `coin-laundry.html`.
- Use the same slug for the same topic in every language.

```text
/fil/guides/coin-laundry.html
/vi/guides/coin-laundry.html
/id/guides/coin-laundry.html
```

## Add guide images

- Save images in `/assets/images/guides/article-slug/`.
- Use `main.webp` as the recommended main image file name.
- Insert article images with `<figure class="guide-figure">`.
- Add `alt`, `width`, `height`, and `loading="lazy"` to every `<img>`.
- Write useful alt text that describes the image's purpose.
- Do not show a public placeholder when an article has no image. Keep any future figure sample inside an HTML comment.
- Keep the existing `.guide-figure` CSS for future article images.

Example:

```html
<figure class="guide-figure">
  <img src="../../assets/images/guides/article-slug/main.webp" width="1200" height="675" loading="lazy" alt="Short description of the guide illustration">
  <figcaption>Short optional caption.</figcaption>
</figure>
```

## Add another language

Planned language directories are:

- `/vi/` Vietnamese
- `/id/` Indonesian
- `/pt/` Portuguese

When a translation is ready:

1. Create the language home page and its `/guides/` directory.
2. Use the same article slug as the Filipino version.
3. Add the real language link to each available article switcher.
4. Add matching `hreflang` tags to the page `<head>`.
5. Update the root language selector and `sitemap.xml`.

Never link to a translated page before that page exists.

## Public URL checklist

The current `sitemap.xml`, `robots.txt`, and article `og:url` values are placeholders or local relative values because the public URL is not decided yet.

After the final GitHub Pages URL is known:

1. Replace `https://example.com/` in `sitemap.xml` with the full public base URL.
2. Replace the placeholder sitemap URL in `robots.txt`.
3. Change each OGP URL to its absolute public URL.
4. Add absolute canonical URLs if canonical tags are introduced.
5. Recheck project-page paths such as `/repository-name/fil/`.

Canonical tags are intentionally omitted until the public URL is fixed.

## Editorial policy

- Write primarily in Filipino / Tagalog with simple English where useful.
- Keep the Taglish natural, practical, and easy for travelers and new residents.
- Use short sentences and avoid overly formal or overly casual social-media language.
- Do not make absolute claims about branches, machines, payment methods, or opening hours when they may vary.
- Do not provide visa, legal, tax, medical judgment, or official-procedure advice.
