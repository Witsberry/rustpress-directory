# Brisk: a RustPress theme for online shops

[![Downloads](https://img.shields.io/github/downloads/mzrikaz/brisk/total)](https://github.com/mzrikaz/brisk/releases)
[![Release](https://img.shields.io/github/v/release/mzrikaz/brisk)](https://github.com/mzrikaz/brisk/releases/latest)

Brisk is an editorial, fast [RustPress](https://rustpress.witsberry.com) theme for stores that run the RP Shop plugin: large product images, refined serif headings, quiet hairlines and generous space. Shoppers move between pages without full reloads, add products to a slide-out cart without leaving the page, and pay on a distraction-free checkout. It suits independent shops of any kind: home goods, fashion, stationery, crafts, gadgets.

![Home page](screenshot.webp)

## Features

- **Editorial look**: warm paper and ink colours with one accent, Fraunces headings with Figtree text, logo centred in the header.
- **Shop pages**: category chips, product count and sort on one line, large images with a second image on hover, quick add on every product, Sale and Sold out labels.
- **Product page**: large gallery (swipe on phones), a buy column that stays in view, quantity buttons, and Details, Shipping and Returns panels.
- **Distraction-free checkout**: only your logo, a secure checkout label and a link back to the cart; a slim footer for policy links.
- **App-like browsing**: pages change without a full reload (Hotwired Turbo, bundled). Everything still works with JavaScript turned off.
- **Cart drawer**: Add to cart stays on the page: the product picture flies to the cart icon and the count goes up. The cart icon opens a slide-out cart to change quantities or remove items, with the subtotal and checkout button always at the bottom. Optionally open the drawer on every add.
- **Sticky buy bar** on phones: price and Add to cart stay at the bottom of product pages.
- **Free-shipping progress**: tells shoppers how much more to spend for free shipping.
- **Trust badges** under the buy button, **announcement bar**, **related products**, **header search** that looks through your products.
- **Block editor ready**: every core block is styled, with wide and full-width alignments, plus seven ready-made sections (hero, category tiles, featured products, benefits row, FAQ, sign-up call to action, image with text).
- **Your brand**: accent colour, light, dark or automatic scheme, four font choices (all stored on your site, no outside requests), corner style.
- Phone first, keyboard and screen reader friendly (WCAG 2.2 AA), right-to-left languages supported.

![Shop page with product grid](screenshots/2.webp)

![Product page with the quantity stepper, the Add to cart button with its total, and the Details and Returns panels](screenshots/3.webp)

![Product with colour options](screenshots/4.webp)

## Requirements

- RustPress 0.1.36 or later.
- [RP Shop](https://github.com/mzrikaz/rp-shop) for the store pages: 0.24.9 or later for the live Add to cart total and for the cart and account links after a demo import. Without it Brisk works as a blog and pages theme.

## Installation

1. In your RustPress admin, open **Appearance › Themes › Add New**.
2. Find **Brisk**, click Install, then Activate.
3. Open **Appearance › Theme Options › Shop** and choose your Shop, Cart and Account pages.
4. Optional: in **Settings › Reading**, turn off "fetch pages ahead". Brisk fetches pages ahead on hover itself.

## Theme options

All under **Appearance › Theme Options**:

- **Brand**: Look (Editorial, Modern or Natural: colours, fonts and corners together), accent colour (light and dark; empty follows the Look), colour scheme, fonts, corners, app-like page changes on or off, a logo for dark mode. The main logo is set in Settings › General.
- **Header**: header style (Centred, Logo left or Minimal), announcement bar (text and link), sticky header, search, account link, one header button.
- **Shop**: Shop, Cart and Account pages, Shop page layout (Grid, Editorial list, Compact), Product page layout (Split, Stacked, Gallery grid), products per row, cart drawer, sticky buy bar, free-shipping progress and its amount, trust badges, related products, Shipping and Returns text for product pages.
- **Checkout**: the label beside the lock, and policy links for the slim checkout footer.
- **Footer**: footer style (Full, Compact or Minimal), sign-up band (heading, text, button), about text, three link columns, social links, payment method labels, copyright line.

## Demos

Want to start from a complete shop? Open **Appearance › Demos** and import one. Each is a whole shop: home page, shop pages, sample products, an About page, the main menu and its theme options. You can preview a demo first, and your own front page, menus and options stay unless you choose to replace them. Every demo needs RP Shop (you get an Install button if it is missing). Demos use the Shop, Cart, Checkout and My account pages RP Shop creates. Import on a fresh site for the cleanest result: a demo page whose address is already taken (an existing About page, for example) is added with "-2" after its address.

| Demo | Look | Header | Footer | Home design | Shop | Product page |
| --- | --- | --- | --- | --- | --- | --- |
| **Brisk boutique**: everyday objects, drawings | Editorial | Centred | Full | its own | Grid | Split |
| **Brisk home and living**: furniture, photos | Natural | Logo left | Full | Grid-first | Grid, 3 per row | Split |
| **Brisk sound studio**: headphones, photos | Modern | Minimal | Minimal | Minimal | Compact | Gallery grid |
| **Brisk paper and craft**: stationery, photos | Editorial, ink-blue accent | Centred | Compact | Story-led | Editorial list | Stacked |

![Brisk boutique demo](demos/boutique/screenshot.webp)
![Brisk home and living demo](demos/home-living/screenshot.webp)
![Brisk sound studio demo](demos/sound-studio/screenshot.webp)
![Brisk paper and craft demo](demos/paper-craft/screenshot.webp)

The photos in the three photo demos come from Unsplash, under the Unsplash License (free to use, not GPL); the photographers are credited in [PHOTO-CREDITS.md](PHOTO-CREDITS.md). Replace them with your own pictures. In Brisk boutique, the Wool Beanie has colour options that the demo cannot carry yet: after importing, add its colours in the product editor or remove it.

## Sections

Brisk's home page is an ordinary page made of blocks, so you edit every word and image in the block editor. Ready-made sections are in the editor's insert menu under **Sections**:

- **Hero with image**: label, large headline, text, two buttons and a big image.
- **Three tiles**: three tall image tiles for categories, collections or favourites.
- **Featured products**: four hand-picked products with image, name and a short line.
- **Benefits row**: four short promises (delivery, returns, payment, help) with icons.
- **Questions and answers**: questions that open to show their answer.
- **Story: image with text**: a large image beside your story.
- **Sign-up call to action**: a band with one button. Link it to your newsletter page or service; a theme cannot store email addresses.

Each section comes with placeholder drawings: replace them with your own photos from the media library.

Under **Home pages** there are four whole home page designs: **Editorial** (hero, tiles, products, story, questions), **Grid-first** (products first), **Story-led** (a wide image and your story first) and **Minimal** (a headline, four products and a promises row). Insert one on an empty page set as your home page, then edit it.

Mix a home design with any Look and any shop and product layout, so your shop looks like yours.

## FAQ

**Does Brisk work without RP Shop?**
Yes, as a theme for posts and pages. The shop parts appear when RP Shop is active.

**Will checkout work with JavaScript off?**
Yes. Checkout and account pages always load in full and use RP Shop's own forms.

**Is the free-shipping amount read from my shipping settings?**
No. Type the same amount you set for your free shipping method in Shop › Settings › Shipping. The bar is a hint; checkout decides.

**Does it load anything from other sites?**
No. Fonts, icons and scripts are part of the theme.

## Licence and credits

GPL-2.0-or-later. Made by [Witsberry](https://witsberry.com). Includes Hotwired Turbo (MIT), Lucide icons (ISC) and the fonts Figtree, Fraunces and Bricolage Grotesque (SIL Open Font License). Demo photos are from Unsplash under the Unsplash License, credited in PHOTO-CREDITS.md. See LICENSE.
