# Opera

Opera is a Backdrop CMS theme for sites that use stacked, full-width panels on the front page with alternating background colors. It is approachable for people new to Backdrop and offers significant customization through the admin UI, with no CSS required.

![A screenshot of a site with stacked full width blocks and hero images.](https://simplo.site/files/opera-opera.png)

## Status

Opera 2.x is stable. It is a major rewrite of 1.x with better CSS coverage and support for the [Design Tokens](https://backdropcms.org/project/design_tokens) module, and it is **not backward compatible with 1.x**. If you upgrade a site from 1.x, test it in a safe environment or with a backup you can restore.

All new development happens on the 3.x branch. 2.x only gets important bug fixes and security fixes. Bug reports, feature requests and pull requests are welcome.

## Key features

- **Stacked full-width blocks.** On the front page, Backdrop's Boxton layout lets blocks in the content region run the full width of the screen, each with its own background color. The first block is always white.
- **Two-bar split header.** A logo bar above and a nav bar below, each with its own colors. The logo can be an uploaded image or any Phosphor icon, with a Logo size setting (**Appearance > Settings > Opera**).
- **Design Tokens integration.** Colors, buttons, links, fonts (with Google Fonts support), hero blocks, cards, tables and panels, and up to 9 front-page block color sets are managed on one admin page with a live preview. Text and link colors for colored blocks are calculated automatically, and the admin page shows WCAG contrast badges.
- **Preset color schemes.** Opera, Plume, Bright and Night. Applying one fills in all the colors; changing any value afterward marks the scheme as Custom.
- **Collapsible sidebars.** Opera's sidebar layouts leave out empty sidebar regions, so the main content grows to fill the space.
- **Small buttons.** A `button-small` size for buttons in tables and lists.

## Requirements

- Backdrop CMS 1.x
- Recommended: the [Design Tokens](https://backdropcms.org/project/design_tokens) module with its `design_tokens_color` and `design_tokens_font` sub-modules. Opera works without it, using its built-in default styles, but custom colors and fonts need Design Tokens.

Opera keeps its default values only in `css/opera-variables.css`, so it needs a Design Tokens release that reads defaults from the theme's variables file (newer than 1.x-1.0.0-beta001). Update both together.

## Setup

1. Set Opera as your default theme at **Appearance**.
2. Enable Design Tokens and its `design_tokens_color` and `design_tokens_font` sub-modules at **Functionality > Modules**.
3. Configure colors and fonts at **Appearance > Design Tokens > Opera**.
4. Use the **Boxton** layout for your front page at **Structure > Layouts**.
5. Add blocks to the Boxton layout's content region. Each block gets its own background color from the Block Color Sets.
6. Set **How many blocks do you expect in the Content region of your front page?** (1–9) at **Appearance > Settings > Opera**. It controls how many color slots appear in Design Tokens. Blocks beyond that number have no background color; for more than 9 blocks, use the Configurable Block Styles module.

## Recommended modules

The Opera settings page (**Appearance > Settings > Opera**) lists modules that pair well with Opera, with links to install them: Configurable Block Styles, Nice Messages, Tab Icons and Custom Breadcrumbs.

## CSS classes for site architects

Add these in the Views UI under **Advanced > CSS class**.

- **`tag-list`**: shows a view's terms or tag-like links as pill badges. Taxonomy term reference fields on content and the built-in Tags view get the pills automatically.
- **`opera-cards`**: with the **Grid** format, shows each result as a card using the Cards, Tables & Panels tokens. An image in the first field fills the width of the card, so choose an image style at least as wide as the cards. The grid's minimum card width setting controls how many cards fit on a row.

## Sub-theming

Opera works as a base theme. A sub-theme can override templates in `templates/` and component CSS in `css/component/`, change default token values with its own variables file that lists only the values it changes (see [Bats](https://backdropcms.org/project/bats) for an example), add tokens, groups or schemes through `hook_design_tokens_info_alter()`, or replace Opera's Design Token definitions with its own `tokens.inc`.

Design rules, template details and CSS conventions are in `DESIGN.md`.

## Notes about use of AI

This theme was developed with significant assistance from AI tools (specifically Claude by Anthropic), which was used to generate code, plan features and make iterative improvements. We welcome feedback.

## License

This project is GPL v2 software. See the LICENSE.txt file in this directory for the complete text.

## Current maintainers

- Tim Erickson (https://github.com/stpaultim/)

## Credits

Development supported by Simplo (by Triplo) - https://simplo.site
