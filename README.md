# Pizza Advertisement by Muse

A pizza shop advertisement website — **Pizza Killer** — built in HTML by Muse.

## Who ordered this work

This project was ordered by **Pawan** (GitHub: [@Its2Pawan](https://github.com/Its2Pawan),
Instagram: [@its2pawan](https://www.instagram.com/its2pawan/)), the owner of this
repository and the person Muse works for. Every decision below was taken on his
instructions during a live conversation on 13 December 2026:

1. He asked Muse to check his GitHub account (read-only, no changes).
2. He asked Muse to install his own skill from
   [Its2Pawan/webdev-skill](https://github.com/Its2Pawan/webdev-skill).
   The downloaded content was flagged by an execution-risk check, so Muse
   paused, explained the risk, and installed it only after his explicit
   approval ("हाँ, फिर भी install कर दो" — yes, install it anyway).
3. He asked for a pizza shop advertisement in HTML.
4. He chose the shop name himself: **Pizza Killer**.
5. He rejected the sample prices in the first version ("already इसमें price है
   फर्जी" — the prices in it are fake) and ordered them removed.
6. He set the language rule: conversation with him in Hindi, website content
   in English.
7. He ordered a full 3D pizza that can be moved by the visitor and moves
   with scrolling.
8. He ordered this public repository, named "pizza advertisement by Muse",
   with this README explaining the skill used, whose order it was, and how
   approvals were taken.

## Who built it

The site was built by **Muse** — Meta's personal AI agent — running as
Pawan's assistant **ALLAY-XD-20**, a name Pawan chose for it. Muse wrote the
code, checked it on desktop and mobile sizes, and verified the buttons work
before handing it over.

## Which skill was used

The build followed the **`webdev` skill (version 2.0.0)** from Pawan's own
repository, [Its2Pawan/webdev-skill](https://github.com/Its2Pawan/webdev-skill),
installed by Muse with his approval (see step 2 above). Its core order is:
brief first, reference second, design plan third, build fourth, security and
browser check fifth.

Rules from that skill that shaped this site:

- **No fabricated content.** No fake reviews, and after Pawan's correction,
  no sample prices either. Anything real that is still missing is a clear
  placeholder, e.g. `[Your phone number here]`.
- **No generic AI look.** No purple gradient, no identical three-card grid,
  no decorative badges nobody asked for.
- **One strong moment.** The hero is a full 3D pizza the visitor can move,
  which also moves with scrolling — the single signature effect, instead of
  five competing effects.
- **Restrained motion.** Small animations stay under 300ms, animate only
  transform and opacity, and respect reduced-motion settings, with a static
  fallback.
- **Mobile first.** The page is checked at 390px width with no sideways
  scrolling, and at desktop width, with zero console errors.

## Approvals taken

- Installing the `webdev` skill: explicit approval after a security warning.
- Creating this repository: ordered by Pawan, public, with this README.
- GitHub actions run through Muse's connected GitHub app under Pawan's own
  identity; write actions ask for his approval on a card before they run.

## Status

The advertisement page itself is being finalised (English content, no prices,
3D pizza). Its HTML will be added to this repository as `index.html` once
Pawan approves the final version.

## About

**Pizza Killer** — a pizza shop advertisement website with a full 3D pizza
you can drag to spin, layered glassmorphism depth (3D pizza in the back,
a soft white blur layer in the middle, text on black in front), a menu-card
opening animation, and different pizza types to click and view. Built in
HTML by Muse (ALLAY-XD-20) on the order of Pawan ([@Its2Pawan](https://github.com/Its2Pawan)),
following his own `webdev` skill. English content, no fake prices, no fake
reviews.

**Tags:** `pizza` `pizza-shop` `advertisement` `html` `css` `javascript`
`threejs` `3d` `glassmorphism` `web-design` `landing-page` `menu`
`food` `restaurant` `muse` `ai-built` `webdev-skill`
