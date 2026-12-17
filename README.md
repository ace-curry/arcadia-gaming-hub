# Arcadia Gaming Hub

A responsive, multi-page gaming discovery site built for the web development capstone.

## Open the site

Open `index.html` in a modern browser. The pages use plain HTML, an external stylesheet, and a shared JavaScript file, so no build step is required.

## Pages

- `index.html` — landing page, featured games, news and community call to action
- `games.html` — game search, genre filters, sorting and detail dialogs
- `news.html` — article search and category filters
- `community.html` — local demo profile, feed posting, likes and weekly challenge
- `store.html` — product filters and a persistent demo cart
- `about.html` — mission and validated contact form

## Capstone criteria covered

Six linked HTML pages share a responsive navigation bar. Each page uses semantic landmarks, the shared external `styles.css`, and the shared `app.js`. Layouts use CSS Grid and Flexbox, include a mobile menu, and respect reduced-motion preferences. Interactive features include game and news filters, sorting, game detail dialogs, a local demo sign-in, community posts and likes, a local cart, and form validation.

## Demo behavior

The project is front-end only. Demo profile, posts, likes, and cart state are stored in the browser with `localStorage`. Contact messages are validated and acknowledged in the page but are not sent. Checkout is a demo and does not accept payment. Real accounts, shared community posts, email delivery, and payments need a secure backend and service credentials before launch.

## Publish

To put the static site online, upload the project files to a GitHub repository and connect that repository to GitHub Pages, Netlify, or Vercel. For GitHub Pages, use the repository's Pages settings and select the branch containing `index.html`.

