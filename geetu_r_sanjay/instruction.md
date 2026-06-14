# WEB-001: PixelPlay Mini Arcade

**Category:** Web Development

---

# Context

PixelPlay Mini Arcade is a browser based gaming portal created for a fictional startup preparing to launch a curated collection of free online games. The website will be used as a public facing demonstration platform to showcase available games, encourage discovery through category browsing, and provide a simple way for users to save favorite titles.

This milestone focuses exclusively on the front end experience. The website must function entirely in the browser using a local dataset and must not rely on backend services, databases, user accounts, payment systems, or third party APIs.

---

# Project Information

| Field | Details |
|---|---|
| Project ID | WEB-001 |
| Category | Web Development |
| Project Type | Browser Gaming Portal |
| Client / Brand | PixelPlay Mini Arcade |
| Platform / Medium | Responsive Web |
| Deliverable Type | HTML, CSS, JavaScript, JSON |
| Primary Goal | Create a responsive gaming portal powered by a local dataset |

---

# Main Goal

Create a responsive browser gaming portal that allows visitors to discover games, browse categories, search titles, save favorites, and view detailed game information.

The website must contain the following pages:

1. Home Page
2. Games Catalog Page
3. Game Details Page
4. Contact Page

---

# About PixelPlay Mini Arcade

PixelPlay Mini Arcade is a fictional gaming platform focused on helping users discover browser based games through a curated catalog. The platform is currently in a pre launch phase and requires a public facing website that demonstrates the intended browsing experience.

**Brand Tone:** Energetic, modern, playful, technology focused

**Brand Line:** `Discover Your Next Game`

---

# Requirements

Build a fully responsive front end website using the supplied dataset and reference materials.

## Core Functionality

1. Display game information from the supplied dataset.
2. Allow users to search games by title.
3. Allow users to filter games by genre.
4. Allow users to save favorite games.
5. Persist favorite games using browser Local Storage.
6. Display game details using information from the dataset.
7. Navigate between all pages without broken links.

## Dataset Structure

The supplied `games.json` file contains approximately 30 game records.

Each game record contains:

```json
{
  "id": 1,
  "name": "Sky Sprint",
  "genre": "Racing",
  "description": "Race through floating islands in a high speed aerial challenge.",
  "featured": true,
  "trending": true
}
```

### Required Fields

- id
- name
- genre
- description
- featured
- trending

All game content displayed throughout the website must be sourced from these fields.

Game cards may use placeholder artwork because image paths are not included in the dataset.

---

## Home Page

**Reference Image:** `reference_image_1.png`

1. Display a navigation bar.
2. Display a hero banner section.
3. Display a Featured Games section.
4. Display a Trending Games section.
5. Display a Categories section.
6. Display a Newsletter section containing:
   - Email input field
   - Subscribe button
7. Display a footer section.

No storage, validation, or backend integration is required for the newsletter section.---

## Games Catalog Page

**Reference Image:** `reference_image_2.png`

1. Display all games contained in the dataset.
2. Display a search field.
3. Display category filters.
4. Display a game card for every game record.
5. Display a favorite control on each game card.
6. Display a Load More button that reveals additional games without reloading the page.

---

## Game Details Page

**Reference Image:** `reference_image_3.png`

1. Use a single reusable page template.
2. Display game title.
3. Display game genre.
4. Display game description.
5. Display game thumbnail.
6. Display a favorite control.
7. Display a Related Games section containing up to four games that share the same genre as the current game.

---

## Contact Page

**Reference Image:** `reference_image_4.png`

1. Display a contact form.
2. Display Name input.
3. Display Email input.
4. Display Subject input.
5. Display Message textarea.
6. Display an About PixelPlay section.
7. Display social media placeholders.
8. Display a footer section.

The contact form is visual only. No submission handling is required.

---

# Visual & Technical Specs

## Responsive Breakpoints

- Desktop: 1200px and above
- Tablet: 768px to 1199px
- Mobile: 767px and below

## Typography

### Headings

Modern sans serif font

### Body Text

Modern sans serif font

### Navigation

Modern sans serif font

### Not Allowed

- Decorative fonts
- Script fonts
- Handwritten fonts
- Comic style fonts

## Colors

| Purpose | Color | Hex |
|---|---|---|
| Primary Accent | Electric Blue | `#2563EB` |
| Secondary Accent | Bright Red | `#DC2626` |
| Background | Dark Navy | `#0F172A` |
| Card Background | Slate | `#1E293B` |
| Text | Off White | `#F8FAFC` |

### Color Rules

1. Blue must be the primary accent color.
2. Red must be the secondary accent color.
3. The website must use a dark theme.
4. Text must remain readable against all backgrounds.

---

# Technical Requirements

- **Framework:** Vanilla JavaScript
- **Language:** HTML5, CSS3, JavaScript ES6+
- **Platform:** Responsive Web
- **Storage:** Browser Local Storage
- **Browser Support:** Latest Chrome, Edge, Firefox
- **Code Quality:** Clean, commented, organized

## Allowed Tech Stack

1. HTML5
2. CSS3
3. Vanilla JavaScript

## Not Allowed

- React
- Vue
- Angular
- Next.js
- Nuxt
- Svelte
- Backend servers
- Databases
- Authentication systems
- Third party APIs

---

# Design Direction

## Do

- Follow the provided reference layouts.
- Use a dark gaming aesthetic.
- Use blue and red accent colors.
- Maintain consistent spacing.
- Use rounded cards.
- Use subtle glow effects.
- Create a clean visual hierarchy.

## Do Not

- Copy existing gaming websites.
- Use copyrighted game artwork.
- Use bright white backgrounds.
- Use excessive animations.
- Use cluttered layouts.

---

# Reference Materials

| Asset | File |
|---|---|
| Game Dataset | `games.json` |
| Logo | `logo.png` |
| Home Page Reference | `reference_image_1.png` |
| Games Catalog Reference | `reference_image_2.png` |
| Game Details Reference | `reference_image_3.png` |
| Contact Page Reference | `reference_image_4.png` |

## How To Use These References

The reference images communicate layout direction, component placement, spacing, and visual hierarchy.

Exact duplication is not required.

Reasonable design adjustments are permitted provided the overall structure and visual style remain consistent with the references.

If a reference conflicts with a documented requirement, prioritize the documented requirement.

---

# Deliverables

1. Home Page (`index.html`)
2. Games Catalog Page (`games.html`)
3. Game Details Page (`game-details.html`)
4. Contact Page (`contact.html`)
5. CSS Stylesheet (`styles.css`)
6. JavaScript functionality files (`main.js`, `catalog.js`, `details.js`, `favorites.js`)
7. README.md
8. Complete Project Source Files

## Folder Structure

```text
pixelplay-mini-arcade/

├── index.html
├── games.html
├── game-details.html
├── contact.html

├── css/
│   └── styles.css

├── js/
│   ├── main.js
│   ├── catalog.js
│   ├── details.js
│   └── favorites.js

├── data/
│   └── games.json

├── assets/
│   ├── logo.png
│   └── generated-images/

└── README.md
```

---

# Scope Boundaries

## DO

- Build all four pages.
- Use the supplied dataset.
- Use Local Storage for favorites.
- Create responsive layouts.
- Create supporting visual assets if needed.

## DO NOT

- Build a backend.
- Build authentication.
- Build payment systems.
- Build multiplayer features.
- Build game hosting functionality.
- Add third party APIs.
- Add admin dashboards.

---

# Tool Requirements

## Required Tools

- Any code editor
- Modern web browser

## Acceptable Alternatives

- VS Code
- Cursor
- WebStorm
- Sublime Text

## Forbidden

- Paid templates
- Website builders
- Full frontend frameworks

---

# Quality Control / Pre-Submission Checklist

Before submitting, confirm all of the following:

- [ ] Home page is complete.
- [ ] Games catalog page is complete.
- [ ] Game details page is complete.
- [ ] Contact page is complete.
- [ ] Search works correctly.
- [ ] Category filtering works correctly.
- [ ] Favorites save correctly.
- [ ] Favorites persist after refresh.
- [ ] Navigation links work.
- [ ] No broken images exist.
- [ ] No missing assets exist.
- [ ] No console errors exist.
- [ ] Responsive layouts work on all required breakpoints.
- [ ] README file is included.

---

# Acceptance Checklist

- [ ] Home page contains all required sections.
- [ ] Games catalog page displays all dataset entries.
- [ ] Search filters games by title.
- [ ] Category filters update displayed games.
- [ ] Favorites are stored in Local Storage.
- [ ] Favorites remain available after page refresh.
- [ ] Game details page displays dataset information.
- [ ] Game name is displayed from dataset values.
- [ ] Game genre is displayed from dataset values.
- [ ] Game description is displayed from dataset values.
- [ ] Related Games section displays up to four games from the same genre.
- [ ] Newsletter section contains an email input field.
- [ ] Newsletter section contains a subscribe button.
- [ ] Load More button reveals additional game cards.
- [ ] Contact page contains all required fields.
- [ ] Website functions in Chrome.
- [ ] Website functions in Edge.
- [ ] Website functions in Firefox.
- [ ] Website is responsive on desktop.
- [ ] Website is responsive on tablet.
- [ ] Website is responsive on mobile.
- [ ] All source files are included.

---

# Evaluation Criteria

- Layout fidelity to reference images
- Correct implementation of search
- Correct implementation of category filtering
- Correct implementation of favorites
- Proper use of dataset content
- Responsive behavior
- Navigation consistency
- Visual consistency
- Code organization
- Completeness of deliverables

---

# Delivery Terms

- Revisions included: 1 round
- Allowed revision types: Layout adjustments, spacing adjustments, color adjustments, bug fixes
- Scope expansion is not included
- Delivery method: ZIP archive containing all project files

---

# Final Goal

The finished website should feel like a polished gaming discovery platform that allows visitors to browse games, filter content, save favorites, and view game information through a modern, responsive interface. A user should be able to navigate the entire website smoothly on desktop, tablet, and mobile devices without encountering missing content, broken functionality, or inconsistent design patterns.