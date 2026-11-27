# yinanw-rpi.com

Personal academic website of Yinan Wang, built with [Hugo](https://gohugo.io/) and the [Hugo Blox Kit](https://github.com/HugoBlox/kit) (Tailwind CSS v4) and deployed by Netlify from the `master` branch.

## Where things live

- `content/_index.md`: the home page, as a list of blocks (biography, news, selected publications, group, awards, talks, teaching, experience, sponsors).
- `content/allnews/`, `content/allpublications/`, `content/allawards/`, `content/alltalks/`, `content/previousstudents/`: the full lists linked from the home page. New items go into both the home section and the matching full list.
- `data/authors/*.yaml` with photos in `assets/media/authors/`: Yinan's profile (`me.yaml`) and the students shown in the Group section. `weight` sets the order; `user_groups` sets the heading.
- `assets/media/sponsors/`: sponsor logos (PNG wrapped in SVG so the theme shows them uncropped).
- `assets/media/icon.png`: the site icon.
- `assets/css/custom.css`: small style adjustments.
- `layouts/_partials/hooks/footer-start/visitor-map.html`: the visitor map in the footer.
- `layouts/_partials/hbx/blocks/resume-biography-3/block.html`: theme block copied with one change, so education is shown only in the Experience timeline.

## Local preview

Requires Hugo 0.165.0 (extended), Go, Node.js and pnpm.

```bash
pnpm install
hugo server
```

## Production build

Netlify runs the same steps (see `netlify.toml`):

```bash
pnpm install --no-frozen-lockfile && hugo --gc --minify && pnpm run pagefind
```
