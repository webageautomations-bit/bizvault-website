# BizVault website

Plain static files in `site/`, served by Vercel from `main`. There is no build step.

The files in `site/` are generated. The 3D models, the page code and the articles live in WebAge's site repo under
`concepts-src/bizvault/` (see its README). To update this site: change it there, run its `build.sh`, then
`python release.py path/to/bizvault-website https://the-address`, and commit the result here.

- `vercel.json`: clean addresses, and the old `/portfolio` and `/group` pages forward to `/services`.
- The inquiry form stores nothing. It opens WhatsApp or email with the answers filled in.
- When the address changes, run `release.py` with the new one: canonicals, sitemap and share pictures use it.
- The previous Astro site is in the git history, up to commit `99d2151`.
