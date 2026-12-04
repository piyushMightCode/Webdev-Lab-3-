# Lab 3: Responsive Portfolio Website

**Course:** CSE103 | **Student:** Piyush Bindal

## Description
An enhanced version of the Lab 2 portfolio, rebuilt with modern CSS. It has the
sections Header, Hero, About, Skills, Projects, Contact and Footer.

**Features**
- Hero with a colour-changing animated "Full Stack Developer" text and profile image on the right
- Flexbox for the navigation bar and button rows; CSS Grid for the hero, about, skills and projects layouts
- Relative units (`rem`, `%`, `clamp()`, `min()`, `fr`) for fluid scaling
- Hover effects and smooth transitions on buttons, links and cards
- Fade-in, floating and gradient animations (disabled for users who prefer reduced motion)
- Expanded About, Skills and Projects content

## Files
- `index.html`: page structure
- `style.css`: all styling, commented by section
- `profile.jpg`: your photo (add it; an initials avatar shows until then)

## How to view responsive behaviour
1. Open `index.html` in a browser.
2. Press `F12` to open DevTools, then the device toolbar (`Ctrl+Shift+M`), or just resize the window.
3. Check the breakpoints below.

| Breakpoint | Behaviour |
| --- | --- |
| Desktop (above 900px) | Hero text left, image right; 3-column card grids |
| Tablet (max-width 900px) | About section stacks; cards reflow to 2 columns |
| Mobile (max-width 700px) | Hero text above image; hamburger menu; cards in 1 column |
| Small phone (max-width 400px) | Full-width buttons |

**Breakpoints tested:** 1440px, 900px, 700px, 400px.

## Submission
Push `index.html`, `style.css` and `README.md` to a GitHub repository and share the link with the faculty.
