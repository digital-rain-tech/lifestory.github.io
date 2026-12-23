# LifeStory

A landing letter for **LifeStory** — an app about remembrance and introspection, intended as a living family knowledgebase across generations.

This page is published at <https://digital-rain-tech.github.io/lifestory.github.io/>. The live site, [lifestory.day](https://lifestory.day), is served from a different repo (see [Deploy](#deploy)).

If you'd like to help bring this to life, the letter has an email at the bottom.

---

## What's in here

A single static page. No framework, no build step.

```
index.html      the letter
styles.css      Vellum-derived design (deep navy, italic Cormorant, dusty teal)
fonts/          legacy local fonts kept as fallbacks
```

Webfonts (Cormorant Garamond, DM Sans, Courier Prime, Noto Serif SC) load from Google Fonts.

## Editing

Edit `index.html` or `styles.css`, then open `index.html` in a browser to check the result.

## Deploy

GitHub Pages serves the root of `main`. A push to `main` publishes only to <https://digital-rain-tech.github.io/lifestory.github.io/>.

The live site, `lifestory.day`, is served by Vercel from the `digital-rain-tech/lifestory-project` repo. A push here does not change it.

## License

Personal project. No license declared yet.
