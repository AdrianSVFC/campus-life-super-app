# Campus Life Super App

A multi-page, responsive web app that brings everyday campus life into one place: live weather with a 5-day forecast, upcoming events, the dining hall menu and student clubs.

**Live site:** https://adriansvfc.github.io/campus-life-super-app/
**Repository:** https://github.com/AdrianSVFC/campus-life-super-app

> Status: **Final version (Unit 14)**.

## Purpose

Students usually check several places to plan their day: a weather app, flyers for events, the cafeteria board and club emails. This app puts all of that on one site that works on a phone between classes as well as on a laptop.

## Features and How to Use Them

| Page | What it does | How to use it |
|------|--------------|---------------|
| **Home** (`index.html`) | Greeting that changes with the time of day, live campus weather and a 5-day forecast from the Open-Meteo API, quick-access cards and a preview of the next event. | Click **Refresh** for new weather data. Click **°C / °F** to switch units (your choice is remembered). The "Next up" card shows if you already RSVP'd. |
| **Events** (`events.html`) | Event cards generated from JavaScript data, category filters and RSVP buttons with a counter. | Click **Sports, Academic, Social** or **Faith** to filter. Click **RSVP** to save an event; click **✓ Going** to remove it. RSVPs stay saved after you close the page. |
| **Dining** (`dining.html`) | Breakfast, lunch and dinner for each day, an hours table and an **Open / Closed** badge based on the current time. | Today's menu loads automatically. Pick another day in the **Day** menu. |
| **Clubs** (`clubs.html`) | Live search through the club directory, a join form with validation and a saved list of your requests. | Type in the search box to filter clubs. Fill in the form and click **Send request**. Your requests appear under **My requests**; asking for the same club twice shows a warning. |

## Technologies Used

- **HTML5**: semantic elements (`header`, `nav`, `main`, `section`, `article`, `footer`), ARIA labels, skip link
- **CSS3**: custom properties (color variables), Flexbox, media queries for phone, tablet and desktop, `prefers-reduced-motion`
- **[Bootstrap 5.3](https://getbootstrap.com/)** (from the jsDelivr CDN): grid, navbar with mobile menu, cards, forms, badges, alerts
- **JavaScript (ES6+)**: DOM manipulation, event listeners (`click`, `change`, `input`, `submit`), event delegation, `fetch` with `async/await`, `localStorage`
- **[Open-Meteo API](https://open-meteo.com/)**: current weather and daily forecast (free, no API key)
- **Git and GitHub**, deployed with **GitHub Pages**

## Project Structure

```
campus-life-super-app/
├── css/
│   └── style.css      # custom styles, loaded after Bootstrap
├── js/
│   └── script.js      # all JavaScript, shared by every page
├── images/
│   └── logo.svg       # app logo and favicon
├── index.html         # Home
├── events.html        # Events
├── dining.html        # Dining
├── clubs.html         # Clubs
└── README.md
```

## How the Code Works

- One `script.js` file serves all four pages. Each section checks whether its element exists (for example `#event-list`) before running, so each page only runs its own code.
- **API:** `loadWeather()` builds an Open-Meteo URL with the campus coordinates and the chosen unit, calls it with `fetch`, and renders today's weather and the next 5 days. If the request fails, a friendly error message is shown instead.
- **Saved data:** RSVPs, club requests and the temperature unit are stored in `localStorage` through two helper functions, `loadSaved()` and `saveData()`. They use `try/catch`, so the app still works when storage is blocked.
- **Security:** text typed by the user (name in the join form) is inserted with `textContent`, never `innerHTML`.

## Accessibility

- Skip-to-content link and visible focus outlines for keyboard users
- One `h1` per page and headings in order; sections linked to their headings with `aria-labelledby`
- `aria-live` regions so screen readers announce weather, RSVP and form updates
- `aria-pressed` on filter and RSVP buttons; the unit button has a descriptive `aria-label`
- Labels on every form field, a table caption and header scopes in the hours table
- Decorative emoji are hidden with `aria-hidden`; forecast icons have a text label
- Colors checked for WCAG AA contrast (4.5:1 for normal text)
- Respects `prefers-reduced-motion`

## Responsive Design

- Bootstrap grid columns change at the `sm`, `md` and `lg` breakpoints (for example 1 → 2 → 3 event cards per row).
- Custom media queries in `style.css`:
  - **Phones (< 576px):** smaller headings, full-width hero button, filter buttons that fill the row, forecast row that scrolls sideways
  - **Tablets (576–991px):** less hero padding, bigger tap targets in the menu
  - **Desktop (≥ 992px):** limited line length in the hero, underline on the active nav link
- Tested in Chrome DevTools device mode at 375px (iPhone SE), 768px (iPad Mini) and 1280px (laptop).

## Setup: Run It Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/AdrianSVFC/campus-life-super-app.git
   cd campus-life-super-app
   ```
2. Open the folder in VS Code.
3. Right-click `index.html` and choose **Open with Live Server** (or double-click `index.html` to open it in your browser).

There is nothing to install and no API key to set up. An internet connection is needed for Bootstrap (CDN) and the weather API.

## Deployment (GitHub Pages)

1. Push the code to the `main` branch on GitHub.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Source: Deploy from a branch**, branch **main**, folder **/ (root)**, and click **Save**.
4. After a minute the site is live at `https://<username>.github.io/campus-life-super-app/`.
5. Every new push to `main` updates the live site automatically.

All links and file paths are relative (`css/style.css`, `events.html`), so they work the same locally and on GitHub Pages.

## Future Improvements

- Load events, menus and clubs from a real campus API or a JSON file instead of arrays in `script.js`
- Send club requests to a backend or a form service (for example Formspree) instead of only saving them in the browser
- Add a campus map page with the locations of events (Leaflet + OpenStreetMap)
- Dark mode toggle using Bootstrap's `data-bs-theme`
- "Add to calendar" button for events (.ics file)
- Weather alerts on the home page when rain or storms are expected during an event

## Author

Adrian Perez, Computer Science student
