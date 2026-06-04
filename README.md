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

As the site grows, avoid sharing page-specific styles through one global stylesheet. The main risk is accidentally changing one page while designing another.

Recommended rules:

1. Keep global styles limited to typography, color tokens, spacing tokens, base layout, and reusable primitives.
2. Give each page type its own layout class, such as `topic-page`, `application-page`, `credential-page`, and `index-page`.
3. Scope page-specific CSS under that layout class.
4. Avoid styling bare elements globally beyond resets and typography defaults.
5. Keep reusable components small and intentionally named.
6. Use one directory per page with its own `index.html` until a static-site generator is introduced.

Suggested future structure:

```text
assets/
styles/
  global.css
  pages/
    index.css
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
