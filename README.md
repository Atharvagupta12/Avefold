# Atharva Gupta — Profile Card

A responsive, single-file profile page built with HTML, CSS, and JavaScript. It presents Atharva Gupta as a Full Stack Developer in Indore, India, with React, Node.js, and MongoDB skills.

## Features

- Mobile-first layout that adapts from narrow phones to desktop screens.
- Circular initials avatar, profile details, technical skill tags, and GitHub activity.
- Light and dark themes with CSS custom properties and a smooth transition.
- Accessible theme control with a sun/moon icon, keyboard focus styling, and an updated accessible label.
- Reduced-motion support, including disabling the GitHub loading shimmer.
- GitHub profile statistics and up to three recently updated public repositories, with loading skeletons and a friendly fallback on request failure.

## Run it

Open `index.html` directly in a modern browser, or serve this folder locally (for example, with `python -m http.server 8000`) and visit `http://localhost:8000`. An internet connection is needed for the GitHub API section. If a browser blocks API requests from a `file://` page, use the local server method.

## Theme behavior

A small inline script in the document head reads the saved `atharva-profile-theme` value from `localStorage` and sets the root theme before the browser renders the page. If there is no saved choice, it uses `prefers-color-scheme`. The visible toggle changes the root theme, updates the sun/moon icon and accessible label, and saves the choice for future visits. If storage is unavailable, the page still uses the system preference and the toggle still works for the current visit.

## GitHub behavior

The page calls the public GitHub REST API for `Atharvagupta12`: one request retrieves profile totals and another retrieves up to three owner repositories sorted by most recently updated. The UI starts with skeleton placeholders. When both requests succeed, it displays the public repository count, follower count, and repository links. If a request fails, is rate limited, or returns unusable data, it shows a friendly message. Repository links are restricted to HTTPS URLs on `github.com`.

## Verification

No automated test suite is configured or was run for this static page. The source was reviewed for keyboard focus visibility, semantic labels, contrast-conscious theme colors, reduced-motion handling, and API failure handling. Before presenting it, manually check both themes, tab through the controls and links, try a 320px viewport, and verify GitHub loading with an internet connection.

## Interview summary

“I built a responsive profile card as a single self-contained HTML file. CSS custom properties drive both themes, and a small head script applies the saved or system theme before first paint to prevent a flash. The toggle persists changes in localStorage and exposes its state accessibly. The GitHub section fetches public profile and repository data in parallel, shows skeletons while loading, validates outbound repository links, and provides a fallback if the API is unavailable. I also added keyboard focus styles and reduced-motion support.”
