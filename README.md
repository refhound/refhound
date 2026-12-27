# Refhound

**Refhound** is a skill for Claude that looks at real websites before building one. Ask for a website, a landing page or a single section, and Claude picks the right design galleries, studies a few strong references and turns them into one design direction before writing code.

## What you get

- **References that fit the task**: two or three for each important section, each with a link and a note on what works in it.
- **One design direction**: palette, fonts, grid, spacing, one memorable detail and motion rules.
- **A finished page** built in that direction, checked at phone and desktop widths, for contrast, keyboard focus and reduced motion.

## How to use it

Describe what you are building, for example: "Find references and design a pricing section for a budgeting app". The skill also starts on its own when you ask Claude to build or redesign a page. It answers in the language you write in.

## What it connects to

The skill is a single instruction file. It contains no scripts, hooks or servers, and stores nothing.

To find references, Claude opens public pages of these galleries with the browser or web tools you already have: motionsites.ai, navbar.gallery, unsection.com, bentogrids.com, cta.gallery, footer.design, 404s.design and 60fps.design. If you have already connected tools from Unsection, MotionSites or 60fps, Claude may use them, and your search request then goes to that service. None of these is required or included.

The galleries are independent projects, not affiliated with this plugin. The skill tells Claude to borrow principles, not to copy logos, text, images or whole pages, and not to bypass paid access.

## По-русски

**Refhound** — скилл, который сначала смотрит на реальные сайты, а потом верстает. Попросите сайт, лендинг или отдельную секцию: Claude выберет подходящие галереи, разберёт 2–3 референса на важную секцию и сведёт их в одно направление, а затем соберёт страницу. Скилл ничего не запускает на компьютере и ничего не хранит.

## License

MIT License.
