# Actuarial Skills Hub

Practical knowledge, modelling techniques, and technical skills for actuarial work.

## Publishing

This site is currently a static HTML/CSS site. It can be published with GitHub Pages from:

- Branch: `main`
- Folder: `/root`

## URL Structure

Use directory-style URLs for future pages:

```text
/modelling/glms/
/pricing/pricing-foundations/
/applications/full-projects-list/
```

Avoid `.html` links in visible navigation.

## Future Page Framework

The site uses separated CSS files to avoid accidental cross-page design changes.

Current CSS structure:

```text
styles/
  global.css  # tokens, reset, body/font defaults only
  home.css    # homepage-only styles scoped under .home-page
```

The main risk to avoid is changing one page while unintentionally changing another. Do not put page-specific styles in `global.css`.

Recommended rules:

1. Keep `global.css` limited to color tokens, type defaults, reset rules, and body-level basics.
2. Give each page type its own body class, such as `home-page`, `topic-page`, `application-page`, or `credential-page`.
3. Scope page-specific CSS under that body class, for example `.topic-page .article-body`.
4. Avoid bare global selectors such as `section`, `h2`, `.card`, or `.link-list` for page design.
5. Put each page type in its own CSS file.
6. Keep reusable components small and intentionally named.
7. Use one directory per page with its own `index.html` until a static-site generator is introduced.

Suggested future structure:

```text
assets/
styles/
  global.css
  home.css
  topic.css
  application.css
  credential.css
concepts/
  insurance-fundamentals/
    index.html
modelling/
  glms/
    index.html
applications/
  full-projects-list/
    index.html
```

When the site has more than a few article pages, migrate to Astro or Eleventy so layouts, metadata, and directory data can be generated consistently.
