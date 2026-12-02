# Redline Design and Sign website

Website redesign for **Redline Design and Sign**. This repo is separate from WI Shooting Hours.

> Fill in the TODOs below at the start of the first session. Every department reads this file first.

## The business
- What it makes and sells: custom apparel and hats (DTF prints, embroidery), signs and banners, yard signs, rear window perfs, vehicle and fleet graphics, race car/kart wraps, cornhole wraps, and online team/company stores (fundraisers). 54" latex vinyl printer and vinyl cutter in-house. Scottie and his family, since 2021.
- Pricing and order facts (owner-confirmed 2026-12-02): no setup fees; no advertised minimum (don't claim "no minimums"); rush orders are available for an extra charge; standard turnaround is 7–10 business days once there is a print-ready image. No customer reviews yet, so the site must not show review placeholders or invented ratings.
- Service area: downtown Augusta, WI and the Eau Claire area (Eau Claire, Fall Creek, Osseo, Fairchild, Eleva, Altoona, Strum).
- Contact facts the site must show: 113 W Lincoln St, Augusta, WI 54722 (next to Mulligan's Bar and Grill); phone (580) 339-3857 (the number published on the current site); redlinedesignandsign@gmail.com; facebook.com/redlinedesignandsign. Hours: TODO, waiting on the owner.
- Current site URL: https://redlinedesignandsign.com/ (Weebly)
- Brand: red "REDLINE" wordmark with white "Design & Sign" script (logo file is for dark backgrounds); red about #C8102E. Vector logo: TODO, waiting on the owner.
- Redesign mockup: `mockups/home.html`.

## The site (TODO)
- Stack / hosting / CMS: TODO
- Build and check commands: TODO
- Preview URL and live URL: TODO
- Deploy: TODO

## Stack and accounts (TODO)
Hosting, domain registrar and DNS, email, forms, analytics, and anything paid. FinOps and SecOps work from this list.

## How the work runs
- The project is run like a small company. Department agents live in `.claude/agents/`: engineering, qa, ui-ux, product-marketing, research, competitive-intel, business-strategy, finops and secops. The main session, acting as chief of staff, dispatches them with the `company-sprint` skill (`.claude/skills/`).
- Only engineering edits code. Private department notes go in the uncommitted `store/company/`.
- Kanban board artifact: TODO. The chief of staff creates it on the first sprint and puts its URL here.
