# CT Transit Pass 
Just for portfolio purposes. A single-page web clone of the CT Transit mobile pass, built for a class project.
Demonstrates a live, animated transit ticket UI that runs entirely in the browser —
no build step, no server, no dependencies.

## Live Demo

**[Open on your phone →](https://kadesmode.github.io/CT-transit/)**

Works in mobile Safari, Chrome, and any modern browser.

## What It Does

- **Passes list** — tap a pass to activate it
- **Bottom-sheet reveal** — the active pass slides up over a dimmed list
- **Live ticking clock** — proves the ticket is not a screenshot
- **Pulsing yellow ring** — outer disc grows and shrinks continuously around the logo,
  timing and geometry measured directly from the real CT Transit app
- **Dynamic expiration** — a 31-day pass computed as "today + 31 days" at page load,
  so the date is always fresh
- **Brightness boost** — requests the Screen Wake Lock and enters fullscreen on
  activation so the pass stays readable at max brightness

## File Structure

```
transit-ticket-app/
├── index.html      # the entire app, self-contained (HTML + CSS + JS + embedded logo)
├── pass-logo/
│   └── logo.png    # source logo (already embedded as base64 in index.html)
└── README.md
```

`index.html` has no external dependencies — the CT Transit logo is base64-embedded
inline, so the file works offline and hosts perfectly on GitHub Pages.

## Running Locally

Just open `index.html` in any browser. No install, no build.

```bash
open index.html
```

Or serve it with any static file server if you want the wake-lock / fullscreen APIs
to work (those require a proper origin):

```bash
python3 -m http.server 8000
# then visit http://localhost:8000


## Built With

Plain HTML, CSS, and JavaScript. No frameworks, no build tools.
