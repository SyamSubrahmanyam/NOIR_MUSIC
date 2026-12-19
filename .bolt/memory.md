# Project memory

## Product intent & audience

- **NOIR MUSIC** — premium music streaming website demo, visually modeled on TIDAL's dark aesthetic.
- Strictly HTML5 + CSS3; no JavaScript, no frameworks, no backend. All interactive behavior (playback, search, auth) is a visual demonstration only and must not be claimed as functional.
- Target: showcase-quality frontend demo; first screen must impress, every section complete with no broken images or unfinished areas.

## Brand personality & voice

- Premium, sophisticated, dark-mode music culture; sleek and modern rather than playful.
- Copy tone: concise, confident, music-forward.

## Visual design & UX direction

- Palette: background `#09090B`, sidebar `#111114`, cards `#18181D`, accent `#A855F7` (purple), secondary accent `#22D3EE` (cyan), text `#FFFFFF`, muted `#A1A1AA`.
- Style: subtle gradients, soft shadows, glass effects, balanced spacing; avoid generic template look and excess empty space.
- Structure: sidebar nav (logo, Home/Discover/Explore/My Library/Favourites/Recently Played/Settings + Premium promo card), top nav (search, notifications, profile), gradient hero (Midnight City — M83), sticky bottom player bar with animated CSS equalizer, playlist, discovery rows, Up Next queue, lyrics panel with highlighted current line, artist spotlight, moods/genres, customer support section, footer.
- Support section (new): four contact cards — Live Chat, Email Us, Help Centre, Priority Line for premium members; email address shown as clickable `mailto:` link; footer has a pill-shaped highlighted email button with "Need a hand?" note; footer Support link anchors to the section; styled to match dark theme with hover effects.
- Motifs: spinning-vinyl loading screen, CSS visualizer, custom gradient scrollbar, glowing "now playing" row, hover effects, favourite heart indicators.
- Responsive: desktop multi-column dashboard → tablet grid → stacked mobile; no horizontal overflow.
- Accessibility: semantic HTML, contrast, descriptive alt text, visible focus rings, labeled navigation.

## Decisions, constraints & rationale

- CSS-only animations/transitions used for equalizer, visualizer, progress bar, hero zoom, loading screen.
- Real license-free photos used for artwork to guarantee no broken links.
- Footer openly states playback/search are visual demos (honesty requirement for no-JS build).
- Customer support + email contact added as pure HTML/CSS features; support email uses a placeholder-style domain pending the real address.
- **TECH PICTIONARY CHALLENGE** section exists with a reserved placeholder; the missing detail was intentionally not invented and must be filled when provided.

## Open questions & assumptions

- TECH PICTIONARY CHALLENGE placeholder content is pending from the user.
- Real support email address pending; placeholder domain currently in use.
- Fixed demo tracklist (Midnight City, Blinding Lights, Starboy, After Dark, Night Changes, Sweater Weather) treated as canonical catalog content.
- Assumes single-page layout; no routing possible without JS (in-page anchors used for navigation like footer → support section).