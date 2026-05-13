# LifeStory

A landing letter for **LifeStory** — an app about remembrance and introspection, intended as a living family knowledgebase across generations.

Live at **[lifestory.day](https://lifestory.day)** and **[lifestory.social](https://lifestory.social)**.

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

Edit `index.html` or `styles.css`. Save. That's the deploy — the folder is the docroot.

## Deploy

The folder is served by nginx via a symlink in the host's `/var/www/html/`. Two HTTPS domains (`lifestory.day`, `lifestory.social`) point at the same files. Certs are managed by Certbot. No CI, no Jekyll, no Pages.

`git push` here is for backup and history on GitHub — it does not affect the live site.

## License

Personal project. No license declared yet.
