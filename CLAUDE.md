# BizVault website: working rules

- `site/` is generated: read `README.md` before editing anything in it.
- WebAge's web dev & design playbook governs all work here (in WebAge's site repo: `.claude/skills/webage-web-playbook/playbook.md`).
- Never invent facts, reviews, numbers or reply times. Client quotes only after the client approves them.
- `main` is live: test before pushing to it.

## Launch QA checklist

- [ ] One focus, one headline, one primary button on the first screen
- [ ] Form: short steps, clear button, errors in words; WhatsApp and email open filled in
- [ ] Phone sizes checked: 320x568, 390x664, 750x342, 820x1100, then 1440 and 1920 wide
- [ ] Plain motion under prefers-reduced-motion; no endless motion once scrolling stops
- [ ] LCP 2.5 s or less, INP 200 ms or less, CLS 0.1 or less; inner pages 90+ on mobile Lighthouse
- [ ] axe-core has no serious issues; full keyboard pass; contrast 4.5:1; alt text and labels
- [ ] Titles, descriptions, canonicals, sitemap and robots.txt use the live address
- [ ] Old addresses still work or forward
- [ ] Dawood reviewed it on a phone
