# clinic-previews

Preview pages for dental clinics in Arish, prepared by Mohamed Esam. Each page is a self-contained
HTML file with its own design, its own cover image for link previews, and an Arabic/English toggle.
Every page is `noindex`.

| Page | File | Cover image |
| --- | --- | --- |
| White Smiles Dental Center | `white-smiles.html` | `cover.png` |
| Crystal Dental Clinic | `crystal.html` | `cover-crystal.png` |
| Al Masa Dental Clinic | `almasa.html` | `cover-almasa.png` |

## WhatsApp number is a stand-in

All three pages send WhatsApp messages to **+20 155 431 7640** (the developer's own number, Mohamed
Esam). It is **not** a clinic's number. It is there so the demo actually works end to end: the buttons
open a real chat and the booking forms hand a real prefilled message to WhatsApp.

Before a page goes live for a clinic, replace that number with the clinic's own WhatsApp number:

- `white-smiles.html`: `window.WA_NUMBER = '201554317640'` (one line, near the end of the file) and the
  static `https://wa.me/201554317640?text=...` links in the markup.
- `crystal.html` and `almasa.html`: `var WA='201554317640'` at the top of the script block, plus the
  visible `tel:+201554317640` links and the `data-ar` / `data-en` number labels.

Visible number formatting: Arabic pages show `0155 431 7640`, English pages show `+20 155 431 7640`.

## What is real and what is a placeholder

Real: the clinic names, the category (dentistry), the city (Arish, North Sinai).
Placeholder: everything a clinic has to supply - address, opening hours, landline, exam price,
insurance providers, emergency number, reviews, photos. Placeholders stay in `[square brackets]` in
both languages so they are easy to find and replace. The preview bar on every page says the page is a
sample prepared by Mohamed Esam.

## How the three designs differ

- **White Smiles** - teal and mint, Tajawal, centered hero with a booking card in it, sticky header with
  a mobile menu, fixed bottom action bar, inline booking form, before/after slider, review cards.
- **Crystal** - navy and cream, Fraunces with IBM Plex Sans Arabic, split hero with a date strip, tab
  navigation, expandable price list, weekly hours table, side-sheet booking wizard in three steps.
- **Al Masa** - dark charcoal and gold, Marcellus with Almarai, poster hero with a four-step journey
  strip, full-screen overlay menu, numbered service list, mosaic gallery, inline three-step booking form.

All three keep: a booking path, WhatsApp, opening hours, a map link, the AR/EN toggle, and a
`localStorage` (`clinic-lang`) that remembers the chosen language across pages.
