# Design direction

## Intent

This is a personal homepage with the quiet confidence of an independent engineering journal, an editorial publication, and an architecture studio. It should feel considered and individual, with typography and whitespace doing the visual work. Keep the page direct, warm, and easy to read. Do not turn it into a product landing page or a conventional resume.

## Typography

- Newsreader is the display serif for the name and section headings. It brings a literary, contemporary character without feeling ornamental.
- IBM Plex Sans is used for navigation, dates, roles, and body copy. Its clear forms keep dense information legible.
- Keep headings regular-weight and use careful size, line height, and tracking instead of decorative effects. Use tabular numerals for dates.
- Load only the weights in use and keep the type system small: display name, section headings, company names, roles, descriptions, and compact navigation/meta.
- Font stacks include system fallbacks. Avoid Inter, Space Grotesk, Instrument Serif, and Geist.

## Color palette

| Use | Color |
| --- | --- |
| Warm paper background | `#F7F6F2` |
| Primary text | `#20201E` |
| Secondary text | `#656560` |
| Deep navy accent | `#233B53` |
| Rules and dividers | `#D9D8D2` |

Use the navy sparingly for small navigational details and focus indication. Preserve strong text contrast. Do not introduce purple or lavender, gradients, colored shadows, or a permanent dark theme.

## Layout principles

- Keep the reading column around 900px wide on desktop and left aligned.
- Use one 12-column grid for the header, introduction, and content sections. The introduction balances a left aligned name and biography with a small, unframed portrait.
- Place section titles in a narrow left rail and align the content rows to the right rail on desktop. Stack headings above rows on mobile.
- Organize work as compact editorial rows. Put date and place in a quiet right-hand column on desktop, then place them beside the role on narrow screens.
- Use thin horizontal rules only between work entries, square edges, and generous but purposeful spacing.
- The portrait is a user-provided photograph. Serve a resized, metadata-free copy from `images/`; use the separate typographic share card for Open Graph previews. Do not restore a favicon.
- Keep company and university names as HTML text. Omit wordmarks unless authentic, permitted assets can be used without clutter.
- Let the start of experience appear in the initial desktop viewport. Keep the introduction compact and avoid a full-screen hero.
- Keep navigation and footer details minimal. Add links only when they have a real destination.
- Ensure the layout reflows cleanly on mobile, with readable text, visible focus, and no horizontal scrolling.

## Interaction and accessibility

Use subtle text link states and visible keyboard focus. Respect reduced-motion preferences. Keep semantic landmarks and heading order, and do not rely on color alone to convey meaning.

## Do not add

- Marketing copy, calls-to-action, contact forms, projects, skills, testimonials, or service sections.
- Cards, pills, badges, bento grids, repeated icon components, or all-caps section headings.
- Decorative grids, dot patterns, floating shapes, stock photography, or generated illustrations.
- Glows, gradients, glass effects, entrance animations, typing effects, simulated terminals, or custom cursors.
- Statistics banners, numbered feature sequences, animated counters, excessive navigation, or dashboard and SaaS template conventions.

When considering an element, keep it only when it improves reading, navigation, or access to meaningful information.
